# Krikbuzz Live architecture

[Setup and required contract](README.md) · [System design](docs/02-system-design.md) · [Data model](docs/04-database-design.md) · [Prisma schema](prisma/schema.prisma)

## Request and event flow

Local Compose and the scale profile run Nginx, Next.js, one or two NestJS API nodes, a dedicated worker, PostgreSQL, and Redis. The live tester splits the same processes: Vercel hosts `apps/web`; Railway hosts the API, worker, PostgreSQL, and Redis.

```mermaid
flowchart TB
  Fan["Fans / private window / k6"] --> Web["Next.js Match Centre"]
  Web -->|"HTTPS REST"| Api["NestJS API + Native WS"]
  Web -->|"WSS /ws after JWT"| Api
  Api --> Pg["PostgreSQL source of truth"]
  Api --> Redis["Redis Pub/Sub, Lua rate limit, cache"]
  Worker["Worker: simulator, outbox, commentary, scoring, summaries"] --> Pg
  Worker -->|"PUBLISH match:<id>:events"| Redis
  Redis --> Api
```

Live tester URLs:

- Web: `https://krikbuzz-web-phi.vercel.app`
- API: `https://api-production-3dfd1791.up.railway.app`
- Demo: `https://krikbuzz-web-phi.vercel.app/matches/demo`

## Follow one delivery

1. The worker simulator produces the next T20 delivery for an active match.
2. One PostgreSQL transaction locks the `matches` row (`SELECT ... FOR UPDATE`), allocates the next monotonic `seq`, inserts `balls`, updates `match_innings`, updates `matches.last_seq`, and writes `outbox_events`. `seq` never resets between innings.
3. After commit, the outbox publisher sends the ball to Redis. API nodes fan the event out over native WebSockets.
4. Commentary, prediction scoring, and innings summaries run asynchronously. An LLM outage cannot roll back a persisted ball.

Wides and no-balls increment `seq` and never increment `legalBalls`. Six legal deliveries complete an over. `CRR` is `0` when `legalBalls === 0`.

## Reconnect replay

Signed-in fans connect to `WS /ws?matchId=<id>&since=<seq>` with a JWT in `Authorization: Bearer` or `?token=<jwt>`. The hub registers the socket and buffers live Redis events **before** reading PostgreSQL `seq > since`, then sends `replay_complete` and drains the buffer deduplicated by `lastSentSeq`.

Guests in a private window hydrate from public REST (`GET /api/matches/:id/state` and `GET /api/matches/:id/balls?since=<seq>`) and poll those snapshots so the score continues to move without a stored session.

## Data model

The Prisma schema in [`prisma/schema.prisma`](prisma/schema.prisma) is the implemented model. Full column notes live in [`docs/04-database-design.md`](docs/04-database-design.md).

```mermaid
erDiagram
  USERS ||--o{ PREDICTIONS : submits
  USERS ||--o{ CHAT_MESSAGES : sends
  TEAMS ||--o{ PLAYERS : rosters
  TEAMS ||--o{ MATCHES : plays_home
  TEAMS ||--o{ MATCHES : plays_away
  MATCHES ||--o{ MATCH_INNINGS : contains
  MATCHES ||--o{ BALLS : records
  MATCHES ||--o{ PREDICTIONS : accepts
  MATCHES ||--o{ CHAT_MESSAGES : hosts
  MATCHES ||--o{ OUTBOX_EVENTS : emits
  MATCHES ||--o{ INNINGS_SUMMARIES : summarizes
  MATCH_INNINGS ||--o{ BALLS : comprises
  BALLS ||--o| COMMENTARIES : generates
  PREDICTIONS ||--o| PREDICTION_RESULTS : scores
```

| Records | Invariant |
| :--- | :--- |
| `users` | Unique email, Argon2id password hash, server-assigned `FAN` or `ADMIN`. |
| `teams`, `players` | Unique team code; unique `(team_id, batting_order)`; optional captain and vice-captain. |
| `matches`, `match_innings` | Unique slug; unique `(match_id, innings_number)`; `last_seq` is the monotonic head. |
| `balls` | Unique `(match_id, seq)`. Every delivery, including extras, consumes one sequence number. |
| `commentaries` | Unique `ball_id`. |
| `predictions` | Unique `(user_id, match_id, innings, over_number)`. The first recorded delivery of that over locks new picks. |
| `prediction_results` | Unique `prediction_id`. Scoring is idempotent. |
| `chat_messages` | Match-scoped, persisted only after rate limit and fail-closed moderation. |
| `outbox_events` | Durable publish queue written in the same transaction as the ball. |
| `innings_summaries` | Unique `(match_id, innings)`. |

## Ask tool reference

The brief uses the tool names below. They describe the read-only operations inside [`apps/api/src/modules/ai/ask-match.service.ts`](apps/api/src/modules/ai/ask-match.service.ts). The HTTP path stays `POST /api/matches/:id/ask`. These names are the reviewer mapping; they are not extra public endpoints.

| Brief tool | Implementation |
| :--- | :--- |
| `top_scorer` | Highest batter total in the match, with balls faced. |
| `top_wicket_taker` | Bowler with the most credited wickets. |
| `team_score` | Current innings runs, wickets, overs, and target when present. |
| `wickets_fallen` | Wickets lost in the current innings. |
| `run_rate` | Current run rate from legal deliveries. |
| `over_runs(n)` | Runs and wickets in a completed or in-progress over. |
| `last_n_balls(k)` | Most recent recorded deliveries, including extras. The UI catalog currently answers the last ball. |
| `boundary_count` | Count of fours and sixes off the bat. |
| `player_stats(name)` | Roster-matched batting or bowling figures. |
| `refuse` | Returns `I don't have enough match data to answer that question accurately.` |

Classification is regex-only against the roster and catalog. The model never generates SQL. Numeric grounding rejects any verbalizer output whose numbers are absent from the verified query result.

## Trade-offs and failure modes

| Decision | Benefit | Cost and response |
| :--- | :--- | :--- |
| Persist-before-broadcast outbox | No phantom or lost balls if Redis or an API node fails after commit. | Extra write and publish hop. PostgreSQL remains the replay authority. |
| JWT on native WebSockets | Signed-in fans get zero-gap replay; anonymous sockets cannot subscribe to the live hub. | Guests poll public REST snapshots instead of receiving sub-second WS frames. |
| Modular monolith API + dedicated worker | Simulation and LLM retries stay off the request event loop. | Two processes to deploy. The live tester runs one API instance. |
| SQL-first Ask, LLM-second verbalizer | Match numbers stay auditable. | Questions outside the catalog are refused. |
| Fail-closed chat moderation | Unmoderated messages never persist or broadcast. | Provider timeout returns `503` and the fan must retry. |
| Live tester `AI_PROVIDER=mock` | Public demo stays available without a committed Groq key. | Live commentary and Ask wording are deterministic mock output until a production key is configured. |
| Guest REST polling | Private-window visitors can watch `demo` without signing in. | Guest updates arrive on a ~2.5s poll rather than the WS path. |

### What breaks first at 100,000 fans?

A single Node WebSocket process saturates first on file descriptors, per-socket memory, and outbound bandwidth. At ~1 KB per ball and one ball every 3 seconds, 100,000 fans need about 33 MB/s before TLS, commentary, and chat. A reconnect wave then stresses PostgreSQL `seq > since` reads.

Scale stateless API nodes behind a load balancer, keep Redis Pub/Sub for cross-instance fan-out, cache recent replay windows, isolate inference from simulation, and keep PostgreSQL as the source of truth. See [`docs/02-system-design.md`](docs/02-system-design.md).
