# 06 — Codebase and Feature Workflows (Simple Guide)

This file is a beginner-friendly map of **Krikbuzz Live**: how the system works, how each feature is implemented, and which files to open.

Krikbuzz Live is a live cricket Match Centre. PostgreSQL is the source of truth. The worker writes every ball. The API serves pages, sockets, and fan actions. The website never invents the official score.

Live tester:

- Web: [https://krikbuzz-web-phi.vercel.app](https://krikbuzz-web-phi.vercel.app)
- Match Centre: [https://krikbuzz-web-phi.vercel.app/matches/demo](https://krikbuzz-web-phi.vercel.app/matches/demo)
- API health: [https://api-production-3dfd1791.up.railway.app/api/health](https://api-production-3dfd1791.up.railway.app/api/health)

Seeded logins: fan `fan@krikbuzz.live` / `Fan@12345`, admin `admin@krikbuzz.live` / `Admin@12345`.

---

## 1. The whole system in one picture

Think of three programs and two stores:

| Piece | Job |
| :--- | :--- |
| `apps/web` | What fans and admins see |
| `apps/api` | REST + live WebSockets |
| `apps/worker` | Creates balls, publishes events, commentary, scoring |
| PostgreSQL | Permanent match history |
| Redis | Fast live broadcast, chat rate limit, short caches |

```mermaid
flowchart LR
  Fan["Fan / Guest / Admin"] --> Web["apps/web Next.js"]
  Web -->|"HTTPS REST"| Api["apps/api NestJS"]
  Web -->|"WSS /ws after login"| Api
  Admin["Admin Start/Stop"] --> Api
  Api --> Pg["PostgreSQL"]
  Api --> Redis["Redis"]
  Worker["apps/worker"] --> Pg
  Worker -->|"publish live events"| Redis
  Redis --> Api
```

On the live tester, Vercel hosts the website. Railway hosts API, worker, Postgres, and Redis.

The golden rule: **save the ball in PostgreSQL first, then broadcast it**. If Redis fails, the ball is still in the database and can be replayed.

---

## 2. How the repo is laid out

```mermaid
flowchart TB
  subgraph apps
    WebApp["apps/web  pages and Match Centre"]
    ApiApp["apps/api  REST and /ws"]
    WorkerApp["apps/worker  simulator and background jobs"]
  end
  subgraph packages
    Engine["packages/cricket-engine  scoring rules"]
    Types["packages/shared-types"]
    Valid["packages/validation  Zod"]
    Contracts["packages/api-contracts"]
    AI["packages/ai-provider  Groq / mock"]
  end
  WebApp --> Types
  ApiApp --> Engine
  WorkerApp --> Engine
  ApiApp --> Valid
  WorkerApp --> AI
```

Open these first:

| Path | What it is |
| :--- | :--- |
| `apps/web/app/page.tsx` | Fixture list |
| `apps/web/app/matches/[id]/page.tsx` | Match Centre |
| `apps/web/hooks/useMatchWebSocket.ts` | Live score + reconnect |
| `apps/api/src/app.module.ts` | All API modules |
| `apps/api/src/modules/realtime/match-hub.service.ts` | WebSocket replay |
| `apps/worker/src/simulator/ball-persistence.service.ts` | One ball saved |
| `packages/cricket-engine/src/scoring.ts` | Cricket maths |
| `prisma/schema.prisma` | Database tables |

`packages/cricket-engine` has no NestJS, Prisma, or Redis. Scoring rules live there so API and worker cannot disagree.

API modules in `apps/api/src/app.module.ts`:

- `health` — `GET /api/health`
- `auth` — signup, login, JWT, RBAC
- `teams` / `matches` / `balls` — fixtures, score, ball history
- `realtime` — native WebSocket hub and replay
- `predictions` / `leaderboard`
- `chat` — rate limit + fail-closed moderation
- `ai` — Ask the Match
- `metrics` — admin-only metrics

Worker jobs in `apps/worker/src/app.module.ts`:

- Simulator coordinator + ball persistence
- Outbox publisher
- Commentary worker
- Prediction scorer
- Innings summary worker

---

## 3. Database, in simple terms

```mermaid
erDiagram
  USERS ||--o{ PREDICTIONS : submits
  USERS ||--o{ CHAT_MESSAGES : sends
  TEAMS ||--o{ PLAYERS : has
  MATCHES ||--o{ MATCH_INNINGS : has
  MATCHES ||--o{ BALLS : records
  BALLS ||--o| COMMENTARIES : gets
  PREDICTIONS ||--o| PREDICTION_RESULTS : scored
  MATCHES ||--o{ OUTBOX_EVENTS : queues
```

| Records | Rule to remember |
| :--- | :--- |
| `users` | Unique email. Password stored as Argon2id hash. Role is `FAN` or `ADMIN`. |
| `teams`, `players` | Unique team code. Unique batting order. Optional captain and vice-captain. |
| `matches`, `match_innings` | Unique slug such as `demo`. `last_seq` is the latest delivery number. |
| `balls` | Unique `(match_id, seq)`. Every delivery, including extras, uses one sequence number. |
| `commentaries` | One commentary row per ball. |
| `predictions` | One pick per user, match, innings, and over. First delivery of that over locks new picks. |
| `prediction_results` | One result per prediction. Scoring is idempotent. |
| `chat_messages` | Saved only after rate limit and moderation succeed. |
| `outbox_events` | Written in the same transaction as the ball, then published. |
| `innings_summaries` | One summary per match innings. |

The most important number is **`seq`**. Every delivery, including a wide, gets the next `seq`. It never resets when innings 2 starts. Reconnect uses that number: “send me everything after seq 42”.

---

## 4. Feature workflows

### A. Sign up, login, roles

```mermaid
sequenceDiagram
  participant UI as Login / Signup page
  participant API as AuthService
  participant DB as PostgreSQL
  UI->>API: POST /api/auth/signup or /login
  API->>API: Hash password with Argon2id
  API->>DB: Create or find user
  Note over API: Signup always stores role FAN
  API-->>UI: JWT + user
  UI->>UI: Save token, call GET /api/auth/me later
```

What happens:

- Signup ignores any client `role`. Public users always become fans.
- Admin exists only from seed: `admin@krikbuzz.live`.
- Protected APIs check `Authorization: Bearer <token>`.
- Admin-only: `POST /api/matches/:id/simulate` and `GET /api/metrics`. A fan token gets `403`.
- Forgot password stores a hashed reset code in Redis. The live tester can return `devResetCode` when `EXPOSE_DEV_RESET_CODE=true`.

Code: `apps/web/features/auth/auth-context.tsx`, `apps/web/app/login/page.tsx`, `apps/api/src/modules/auth/auth.service.ts`, `apps/api/src/modules/auth/guards/roles.guard.ts`.

### B. One live ball, from simulator to screen

This is the core workflow.

```mermaid
sequenceDiagram
  participant Admin as Admin / AUTO_START_DEMO
  participant Worker as Worker simulator
  participant Engine as cricket-engine
  participant DB as PostgreSQL
  participant Outbox as Outbox publisher
  participant Redis as Redis
  participant API as API WebSocket hub
  participant UI as Match Centre

  Admin->>API: POST /simulate start
  API->>Redis: simulator control message
  Worker->>DB: lock match row FOR UPDATE
  Worker->>Engine: generate + apply delivery
  Worker->>DB: Ball + innings + lastSeq + OutboxEvent
  Note over DB: commit first
  Outbox->>DB: read pending outbox
  Outbox->>Redis: publish ball event
  Redis->>API: fan-out
  API->>UI: WS ball event
  Worker->>Worker: commentary, scoring, summary later
```

Step by step:

1. Admin starts simulation, or worker auto-starts `demo` when `AUTO_START_DEMO=true`.
2. Worker takes a PostgreSQL advisory lock so two workers cannot bowl the same match.
3. `cricket-engine` decides the delivery and updates runs, wickets, overs, strike.
4. One transaction writes the ball, score, next `seq`, pending commentary, and an outbox row.
5. Outbox publisher wakes on PostgreSQL `NOTIFY`, with a 100ms fallback poll, and sends that event to Redis only after commit.
6. API sockets receive it and the signed-in Match Centre updates.
7. Commentary and prediction scoring run in the background. Slow AI cannot delay the ball.

Cricket rules you must remember:

- Wide / no-ball increase `seq` and runs, but do **not** count as a legal ball.
- Six legal balls finish an over.
- If no legal ball has been bowled, CRR is `0`, never NaN.

Code: `apps/worker/src/simulator/simulator-coordinator.service.ts`, `apps/worker/src/simulator/ball-persistence.service.ts`, `apps/worker/src/outbox/outbox-publisher.service.ts`, `packages/cricket-engine/src/scoring.ts`, `packages/cricket-engine/src/transitions.ts`.

### C. Guest vs signed-in Match Centre

```mermaid
flowchart TD
  Open["Open /matches/demo"] --> Hydrate["REST hydrate /state and /balls"]
  Hydrate --> Auth{"Logged in?"}
  Auth -->|No guest| Poll["Poll public REST every 2.5s"]
  Auth -->|Yes fan| WS["Open WS /ws?matchId=demo&since=lastSeq"]
  WS --> Live["Receive live ball / commentary / chat"]
  Poll --> Score["Update score from server snapshots"]
  Live --> Score
```

The official scoreboard updates only from server events. The UI may show “submitting” for chat or a prediction, but it does not fake runs or wickets.

Guests can watch score, scorecard, and commentary. They cannot use predictions, chat, or Ask the Match.

Match Centre tabs: Commentary, Scorecard, Squad, Summary. Side panels cover predictions, Ask the Match, chat, and leaderboard.

Code: `apps/web/hooks/useMatchWebSocket.ts`, `apps/web/hooks/match-stream.reducer.ts`, `apps/web/app/matches/[id]/page.tsx`, `apps/web/lib/api-client.ts`.

### D. Reconnect without missing a ball

```mermaid
sequenceDiagram
  participant UI as Fan browser
  participant Hub as MatchHub
  participant Redis as Redis
  participant DB as PostgreSQL

  UI->>Hub: WS since=42 + JWT
  Hub->>Hub: register socket and buffer live events
  Hub->>DB: read balls where seq > 42
  Hub-->>UI: missed balls in order
  Hub-->>UI: replay_complete
  Hub->>Hub: drain buffer, skip seq already sent
  Hub-->>UI: new live balls
```

Why buffer first: a new ball could arrive while the database replay is running. If the socket waited until after the query, that ball could be lost.

The browser stores `lastProcessedSeq`. On reconnect it asks from that number. Duplicate `seq` values are dropped.

WebSocket auth is strict. The JWT must be in `Authorization: Bearer <token>` or `?token=<jwt>`. Guests do not open this socket.

Code: `apps/api/src/modules/realtime/match-ws.gateway.ts` checks JWT. `apps/api/src/modules/realtime/match-hub.service.ts` does register → buffer → replay → drain. REST fallback: `GET /api/matches/:id/balls?since=:seq`.

### E. Over predictions and leaderboard

```mermaid
flowchart TD
  Fan["Fan picks 0-5 / 6-10 / 11+"] --> API["POST /predictions"]
  API --> Lock{"First ball of that over already stored?"}
  Lock -->|Yes| Reject["409 locked"]
  Lock -->|No| Save["Save unique prediction"]
  Save --> OverEnd["Over completes"]
  OverEnd --> Score["Worker scores 10 / 3 / 0"]
  Score --> Board["GET /leaderboard"]
```

Rules:

- One pick per user, match, innings, over.
- The over locks on the **first recorded delivery**, including a wide.
- Exact bucket = 10, neighbouring bucket = 3, opposite = 0.
- Scoring is idempotent: the same prediction is not scored twice.
- Leaderboard is derived from stored `prediction_results`.

Code: `apps/api/src/modules/predictions/predictions.service.ts`, `packages/cricket-engine/src/predictions.ts`, `apps/worker/src/prediction-scorer/prediction-scorer.service.ts`, `apps/api/src/modules/leaderboard/leaderboard.service.ts`, `apps/web/features/predictions/predictions-panel.tsx`.

### F. Fan chat

```mermaid
flowchart TD
  Msg["POST /chat"] --> Rate["Redis: max 5 messages / 10 seconds"]
  Rate -->|too many| R429["429"]
  Rate -->|ok| Mod["AI moderation now"]
  Mod -->|abusive| R422["422, not saved"]
  Mod -->|provider down| R503["503 fail closed"]
  Mod -->|allowed| Save["Save chat"]
  Save --> Pub["Publish to Redis"]
  Pub --> Fans["Other fans see it live"]
```

Chat is fail-closed. If moderation times out, the message is not stored and not broadcast.

Code: `apps/api/src/modules/chat/chat.service.ts`, `apps/api/src/modules/chat/chat-rate-limiter.service.ts`, `apps/api/src/modules/chat/chat-moderation.service.ts`, `apps/web/features/chat/fan-chat-panel.tsx`.

### G. Ask the Match

```mermaid
flowchart TD
  Q["Fan question"] --> Class["Regex classifier"]
  Class -->|unknown or injection| Refuse["I don't have enough match data..."]
  Class -->|known intent| SQL["Read-only Prisma / SQL"]
  SQL --> Facts["Verified numbers"]
  Facts --> Words["Model may only rephrase facts"]
  Words --> Check{"Any invented number?"}
  Check -->|Yes| Refuse
  Check -->|No| Answer["Return answer"]
```

The model never writes SQL and never calculates the score. HTTP path stays `POST /api/matches/:id/ask`. Brief tool names are:

| Tool | Meaning |
| :--- | :--- |
| `top_scorer` | Highest batter total |
| `top_wicket_taker` | Most credited wickets |
| `team_score` | Current runs, wickets, overs |
| `wickets_fallen` | Wickets lost this innings |
| `run_rate` | Current run rate |
| `over_runs(n)` | Runs and wickets in over `n` |
| `last_n_balls(k)` | Most recent deliveries |
| `boundary_count` | Fours and sixes |
| `player_stats(name)` | One player's figures |
| `refuse` | Unsupported question |

Known gap: a question like “How many runs were scored in 5th over?” may still be refused if the classifier does not recognise that numbered-over wording. “How many runs were scored in the last over?” is the catalog version.

Live tester uses `AI_PROVIDER=mock`, so answers are deterministic.

Code: `apps/api/src/modules/ai/ask-match.classifier.ts`, `apps/api/src/modules/ai/ask-match.service.ts`, `apps/web/features/ask-match/ask-match-panel.tsx`.

### H. Commentary and innings summary

After a ball is saved, commentary is still `PENDING`. The worker later:

1. Calls the AI provider with only that ball’s facts.
2. Retries up to 3 times.
3. Falls back to a simple factual sentence if AI fails.
4. Writes `commentaries` and publishes `COMMENTARY_UPDATED`.

When an innings ends, the summary worker computes stats, asks for three highlights, and stores `innings_summaries`.

Code: `apps/worker/src/commentary/commentary.worker.ts`, `apps/worker/src/commentary/commentary-fallback.ts`, `apps/worker/src/summary/innings-summary.worker.ts`.

### I. Admin console

```mermaid
flowchart LR
  AdminUI["/admin"] --> SimAPI["POST /api/matches/:id/simulate"]
  SimAPI --> Guard["JWT + ADMIN role"]
  Guard --> DB["Set simulationActive"]
  DB --> Redis["Publish start / stop / reset"]
  Redis --> Worker["Worker loop"]
```

Admin can start, stop, reset, change cadence, manage teams, and view health/metrics. Reset clears balls and sets `seq` back to 0 for that match. Starting a completed match also resets it first.

If `demo` has finished, sign in as admin, open `/admin`, then **Reset** and **Start**.

Code: `apps/web/app/admin/page.tsx`, `apps/web/features/matches/admin-simulator-panel.tsx`, `apps/api/src/modules/matches/matches.controller.ts`.

### J. Bonus product features

- **PWA offline scorecard**: Match Centre saves a snapshot so a brief disconnect can still show the last known score.
- **Wicket notifications**: opt-in browser notifications when a wicket falls.
- **Voice Ask**: browser speech input for Ask the Match. Device permission still applies.

Code: `apps/web/hooks/useOfflineScorecard.ts`, `apps/web/lib/offline-store.ts`, `apps/web/hooks/useWicketNotification.ts`.

---

## 5. Required REST and WebSocket contract

Use `demo` as `:id`. Authenticated requests use `Authorization: Bearer <token>`.

| Method and path | Who | Purpose |
| :--- | :--- | :--- |
| `GET /api/health` | Public | API, database, Redis status |
| `POST /api/auth/signup` | Public | Always creates a fan |
| `POST /api/auth/login` | Public | Returns JWT + user |
| `GET /api/matches` | Public | Fixture list, including `demo` |
| `GET /api/matches/:id/balls?since=<seq>` | Public | Replay / guest poll |
| `WS /ws?matchId=<id>&since=<seq>` | JWT | Live signed-in stream |
| `POST /api/matches/:id/predictions` | Signed in | Over bucket pick |
| `GET /api/matches/:id/leaderboard` | Public | Points table |
| `POST /api/matches/:id/chat` | Signed in | Moderated chat |
| `POST /api/matches/:id/ask` | Signed in | Grounded Ask the Match |
| `POST /api/matches/:id/simulate` | Admin | Start / stop / reset |

Every `/api/matches/:id/...` and `WS /ws?matchId=:id` handler accepts both UUID and slug `"demo"`.

---

## 6. A 2-minute walkthrough you can do yourself

1. Open [https://krikbuzz-web-phi.vercel.app](https://krikbuzz-web-phi.vercel.app) as a guest. You should see `demo` moving.
2. Sign in as `fan@krikbuzz.live` / `Fan@12345`. Open `/matches/demo`. Score should update over WebSocket.
3. Predict the next over, send a chat, ask “What is the current run rate?”
4. Ask “Who won the 1999 World Cup?” You should get the refusal sentence.
5. Sign in as admin, open `/admin`, Stop, then Start.
6. In DevTools, disconnect network for a few seconds, reconnect, and confirm the feed continues from the last `seq`.

---

## 7. How to study the code without getting lost

Read in this order:

1. [`ARCHITECTURE.md`](../ARCHITECTURE.md) — whole picture.
2. [`prisma/schema.prisma`](../prisma/schema.prisma) — tables and uniqueness rules.
3. `packages/cricket-engine` — scoring, extras, predictions.
4. `ball-persistence.service.ts` + `outbox-publisher.service.ts` — one ball’s life.
5. `match-hub.service.ts` + `useMatchWebSocket.ts` — live view and reconnect.
6. Then one fan feature at a time: auth → predictions → chat → ask.

If a judge asks “where is X?”, use this map:

| Feature | Main files |
| :--- | :--- |
| Auth / RBAC | `apps/api/src/modules/auth/auth.service.ts`, `guards/roles.guard.ts` |
| Live ball | `apps/worker/src/simulator/ball-persistence.service.ts`, `packages/cricket-engine/src/scoring.ts` |
| Broadcast | `apps/worker/src/outbox/outbox-publisher.service.ts`, `apps/api/src/modules/realtime/match-hub.service.ts` |
| Replay | `match-hub.service.ts`, `apps/web/hooks/useMatchWebSocket.ts` |
| Predictions | `predictions.service.ts`, `packages/cricket-engine/src/predictions.ts` |
| Chat | `apps/api/src/modules/chat/chat.service.ts` |
| Ask | `apps/api/src/modules/ai/ask-match.service.ts` |
| Admin | `matches.controller.ts`, `apps/web/app/admin/page.tsx` |

Related Learning files:

- [`01-architecture-and-tech-choices.md`](./01-architecture-and-tech-choices.md)
- [`02-end-to-end-workflows.md`](./02-end-to-end-workflows.md)
- [`03-hard-pain-points-and-solutions.md`](./03-hard-pain-points-and-solutions.md)
- [`04-judge-qa-playbook.md`](./04-judge-qa-playbook.md)
- [`05-phase-changelog.md`](./05-phase-changelog.md)

The one sentence to remember: **the worker writes the truth, Redis carries the news, the API delivers it, and the website only displays what the server already saved.**
