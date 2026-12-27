# Krikbuzz Live

A real-time, AI-powered live cricket match platform engineered with **zero-gap WebSocket reconnect replay**, **persist-before-broadcast transactional outbox**, **pure domain scoring**, **SQL-grounded Ask the Match**, **fail-closed AI chat moderation**, **over-by-over predictions**, and **horizontal multi-instance Redis Pub/Sub scaling**.

**Live demo:** [https://krikbuzz-web-phi.vercel.app](https://krikbuzz-web-phi.vercel.app) · **Match Centre:** [https://krikbuzz-web-phi.vercel.app/matches/demo](https://krikbuzz-web-phi.vercel.app/matches/demo) · **API health:** [https://api-production-3dfd1791.up.railway.app/api/health](https://api-production-3dfd1791.up.railway.app/api/health) · **Architecture:** [ARCHITECTURE.md](./ARCHITECTURE.md)

Open the live link in a private / incognito window. Guests can watch the score, scorecard, and commentary from public REST snapshots. Sign in for WebSocket streaming, predictions, chat, and Ask the Match.

GitHub records this public repository as created on **2026-12-26T08:05:15Z**. Changing visibility later does not change that creation timestamp.

---

## Architecture Overview

```mermaid
flowchart LR
    Fans["Fans / Browser / k6"] --> Nginx["Nginx (:80)<br/>least_conn + /ws Upgrade"]
    Nginx -->|"/* "| Web["Next.js 15 App Router<br/>apps/web (:3000) + PWA"]
    Nginx -->|"/api/* & /ws"| Api1["NestJS API Node 1<br/>apps/api (:4000)"]
    Nginx -->|"/api/* & /ws"| Api2["NestJS API Node 2<br/>apps/api (:4000)"]
    Api1 <--> Redis["Redis 7<br/>Pub/Sub · Lua Rate Limit · Cache"]
    Api2 <--> Redis
    Worker["Background Worker<br/>Simulator · Outbox · AI Commentary ·<br/>Prediction Scorer · Innings Summary"] --> PG["PostgreSQL 16<br/>Prisma + Row Locks + Unique Constraints"]
    Worker -->|"PUBLISH match:<id>:events"| Redis
    Api1 --> PG
    Api2 --> PG
```

### Key Engineering Invariants
1. **Persist Before Broadcast (Transactional Outbox)**: Every delivery commits `Ball`, updated `MatchInnings`, monotonic `Match.lastSeq` (under `SELECT ... FOR UPDATE`), and `OutboxEvent` inside a single PostgreSQL transaction before publishing to Redis/WebSockets.
2. **Zero-Gap Native WebSocket Replay**: `WS /ws?matchId=:id&since=:seq` authenticates JWT strictly, subscribes and buffers live Redis events **before** reading PostgreSQL `seq > since`, emits `replay_complete`, and drains deduplicated live events in strict ascending `seq` order.
3. **Pure Cricket Domain Engine (`@krikbuzz/cricket-engine`)**: Zero framework/DB dependencies. Handles legal deliveries, wides, no-balls (never incrementing `legalBalls`), byes/leg-byes, wickets, strike & bowler rotation, `CRR = 0` when `legalBalls === 0`, and `10 / 3 / 0` prediction scoring.
4. **Non-Blocking Async AI Commentary**: Never blocks ball persistence or WebSocket delivery; runs in `apps/worker` with 3 retries and deterministic cricket commentary fallback.
5. **SQL-First, LLM-Second Ask the Match**: Parameterized read-only Prisma/SQL templates ground all answers; unsupported intents, missing data, or prompt injections return `"I don't have enough match data to answer that question accurately."`.
6. **Fail-Closed Chat Moderation & Distributed Rate Limiting**: Redis Lua sliding window enforces `5 messages / 10s` (`429` + `Retry-After`) across all API nodes; synchronous AI moderation rejects abusive content (`422`) and fails closed (`503`) on provider timeout/outage without writing or broadcasting.

---

## Monorepo Layout

```text
Krikbuzz/
├── apps/
│   ├── api/                 # NestJS 11 REST API + Native WebSocket (/ws) + Admin Metrics
│   ├── worker/              # T20 Simulator, Outbox Publisher, AI Commentary, Prediction Scorer, Innings Summary
│   └── web/                 # Next.js 15 App Router Match Centre, Admin Dashboard & Offline PWA
├── packages/
│   ├── cricket-engine/      # Pure TypeScript cricket rules, scoring & prediction engine
│   ├── ai-provider/         # Pluggable AiProvider (Groq default, Gemini, deterministic Mock)
│   ├── shared-types/        # Canonical REST & WebSocket DTO types
│   ├── api-contracts/       # Endpoint constants, error codes & Redis channel helpers
│   └── validation/          # Zod schemas for env, auth, chat, predictions & Ask the Match
├── prisma/                  # PostgreSQL schema, migrations & deterministic seed
├── infrastructure/
│   ├── docker/              # Multi-stage Dockerfiles (api, worker, web)
│   └── nginx/               # Nginx least_conn + HTTP/1.1 WebSocket upgrade proxy
├── tests/
│   ├── integration/         # Auth, Matches, Simulator/Outbox, Predictions, Chat, AI, Metrics
│   ├── e2e/                 # Zero-gap WS replay & Multi-instance Redis Pub/Sub E2E
│   └── load/                # k6 & Node 50-client WS load + chaos reconnect harness
└── docs/                    # Authoritative engineering blueprint suite (01-srs .. 09-plan)
```

---

## Quick Start (Local Development)

### Prerequisites
- Node.js `>= 20`
- `pnpm@9.15.0` (`corepack enable && corepack prepare pnpm@9.15.0 --activate`)
- Docker Desktop (for PostgreSQL 16 and Redis 7)

### 1. Start PostgreSQL & Redis
```bash
cp .env.example .env
# Optional: set GROQ_API_KEY in .env (or set AI_PROVIDER=mock for offline deterministic AI)
docker compose up -d
```

Copy [`.env.example`](./.env.example) to `.env`. Never commit `.env`, production `JWT_SECRET`, `GROQ_API_KEY`, database passwords, or platform tokens.

### 2. Install Dependencies, Migrate & Seed
```bash
pnpm install
pnpm prisma:generate
pnpm prisma:migrate:deploy
pnpm db:seed
```

### Test logins

| Role | Email | Password | What to check |
| :--- | :--- | :--- | :--- |
| Admin | `admin@krikbuzz.live` | `Admin@12345` | `/admin` simulator controls and `GET /api/metrics`. Fans receive `403` on `POST /api/matches/:id/simulate`. |
| Fan | `fan@krikbuzz.live` | `Fan@12345` | Match Centre, predictions, chat, and Ask the Match. |
| Guest | none | none | Open the live link in a private window and watch `demo` without signing in. |

Public `POST /api/auth/signup` always assigns `role: "fan"` and ignores any client-supplied `role`.

### 3. Run API, Worker & Web
```bash
pnpm dev
```
- **Web App**: `http://localhost:3000` (Match Centre: `http://localhost:3000/matches/demo`, Admin: `http://localhost:3000/admin`)
- **REST API**: `http://localhost:4000/api/health`
- **Native WebSocket**: `ws://localhost:4000/ws?matchId=demo&since=0`

---

## Multi-Instance Production Stack (`--profile scale`)

Launch the full horizontally scaled stack behind Nginx (`nginx` -> `api-1` + `api-2` + `web`, plus `worker`, `postgres`, `redis`, and one-shot `migrate`):

```bash
docker compose --profile scale up --build -d
```
- Access the unified platform through Nginx on **`http://localhost`** (or override with `NGINX_PORT=8080`).
- REST requests (`/api/*`) and Native WebSocket upgrades (`/ws`) are load-balanced across `api-1` and `api-2` via `least_conn`, while `worker` publishes live balls/commentary/scores over Redis Pub/Sub to both nodes.
- Tear down scale services cleanly:
  ```bash
  docker compose --profile scale down
  ```

---

## Required contract

Use `demo` as `:id`. Send JSON. Authenticated requests use `Authorization: Bearer <token>`. Signup and login return `{ token, user }`.

| Method and path | Access and request |
| :--- | :--- |
| `GET /api/health` | Public. Returns `{ "status": "ok" }` when PostgreSQL and Redis are up. |
| `POST /api/auth/signup` | Public. `{ email, password, name }` → `{ token, user }` with `role: "fan"`. |
| `POST /api/auth/login` | Public. `{ email, password }` → `{ token, user }`. |
| `GET /api/matches` | Public. Includes `demo`. |
| `GET /api/matches/:id/balls?since=<seq>` | Public. `{ balls: [...] }` every delivery with `seq > since`, never silently truncated. |
| `WS /ws?matchId=<id>&since=<seq>` | JWT via `Authorization: Bearer` or `?token=<jwt>`. Ball frames carry `"type":"ball"` and integer `seq`. |
| `POST /api/matches/:id/predictions` | Signed in. `{ innings, over, bucket }` with `0-5`, `6-10`, or `11+`. `overNumber` is accepted as an alias for `over`. |
| `GET /api/matches/:id/leaderboard` | Public. |
| `POST /api/matches/:id/chat` | Signed in. `{ text }`. Rate limit `429`; moderation reject `422`. |
| `POST /api/matches/:id/ask` | Signed in. `{ question }` → grounded `{ answer }`. Unsupported questions return `"I don't have enough match data to answer that question accurately."` |
| `POST /api/matches/:id/simulate` | Admin only. `{ action?: "start" \| "stop" \| "status" \| "reset", intervalMs?: number }`. |

Ask tools keep the brief names: `top_scorer`, `top_wicket_taker`, `team_score`, `wickets_fallen`, `run_rate`, `over_runs(n)`, `last_n_balls(k)`, `boundary_count`, `player_stats(name)`, and `refuse`. See [ARCHITECTURE.md](./ARCHITECTURE.md#ask-tool-reference).

Additional product routes such as `GET /api/auth/me`, `GET /api/matches/:id`, `GET /api/matches/:id/state`, `GET /api/matches/:id/scorecard`, `GET /api/matches/:id/chat`, and `GET /api/metrics` remain available and do not replace the required paths above.

---

## Feature status

| Area | Status | Notes |
| :--- | :--- | :--- |
| M1 · Auth and roles | Implemented | Signup always creates a fan. Admin is seeded. Server-side RBAC blocks fans from `/simulate`. |
| M2 · Live feed and data model | Implemented | Persist-before-broadcast, monotonic `seq`, legal-ball scoring, extras, CRR. |
| M3 · Realtime and replay | Implemented | Native WS + `since` replay for signed-in fans. Guests poll public REST so a private window still sees the score advance. |
| M4 · Predictions and leaderboard | Implemented | Buckets `0-5` / `6-10` / `11+`, lock on first delivery, `10` / `3` / `0` scoring. |
| M5 · Fan chat | Implemented | `5` messages / `10s`, fail-closed moderation (`422` / `503`). |
| M6 · AI commentary and Ask | Implemented | Async commentary with deterministic fallback. SQL-first Ask. Live tester uses `AI_PROVIDER=mock`. |
| M7 · Product experience | Implemented | Mobile-first Match Centre, loading/empty/error states, keyboard and ARIA support. |
| G1 · Redis Pub/Sub | Implemented locally | Multi-instance fan-out is verified with Docker Compose + Nginx. The live tester runs one Railway API instance. |
| G2 · Innings summary | Implemented | Three verified highlights persisted per completed innings. |
| Bonus · PWA, wickets, voice | Implemented | Offline scorecard snapshot, opt-in wicket notifications, and browser voice Ask. Device permissions still apply. |

---

## AI usage log

| Work | AI involvement | Checks and limits |
| :--- | :--- | :--- |
| Design and implementation | Cursor / Grok Build assisted with planning, code generation, UI revisions, backend services, tests, deployment troubleshooting, and documentation. | Specs in `docs/` and `AGENTS.md` remain the source of truth. Tests, typecheck, and live tester checks validate the generated work. |
| Runtime provider | Default `AiProvider` is Groq (`llama-3.1-8b-instant`, `llama-3.3-70b-versatile`). Gemini is optional. CI and the live tester use `AI_PROVIDER=mock`. | No Groq key is committed. Mock keeps CI and the public tester deterministic. |
| Ball commentary | Worker generates one line per delivery after the ball is committed. | 3 retries, then deterministic fallback. Commentary never blocks persistence or WS broadcast. |
| Ask the Match | Regex classifier maps the question onto a brief tool / catalog intent, then runs predefined read-only SQL/Prisma. The model may only verbalize verified facts. | The model cannot generate or execute SQL. Unsupported, missing, or injected questions return the exact refusal string. |
| Chat moderation | Synchronous AI moderation runs before persist/broadcast. | Policy violations return `422`. Provider timeout/outage fails closed with `503`. |
| Innings summary | Worker computes verified stats, then asks the model for three highlights. | Fallback template is used if the provider fails. Numbers come from stored deliveries. |

---

## Testing & Verification Commands

```bash
pnpm typecheck            # TypeScript strict check across all 8 workspace packages
pnpm lint                 # Workspace lint checks
pnpm test                 # Unit tests (Cricket Engine Golden Vectors + API + Web)
pnpm test:integration     # Integration tests (Auth, Matches, Simulator, Predictions, Chat, AI, Metrics)
pnpm test:e2e             # Zero-gap WS replay E2E + Multi-instance api-1/api-2 Redis Pub/Sub E2E
pnpm build                # Full production build (packages + api + worker + web)
```

### Verified 50-Client Realtime Load & Chaos Reconnect Benchmark
Recorded from `tests/load/results/latest-summary.json` (`50` concurrent WebSocket fans, `10` mid-stream chaos-disconnect VUs sleeping `7s` and replaying via `since=<lastProcessedSeq>`, `45s` run at `1500ms` ball cadence):

| Metric | Target SLA | Measured Result | Status |
| :--- | :--- | :--- | :--- |
| Live Ball Delivery Latency (`p50`) | — | **`30.0 ms`** | Pass |
| Live Ball Delivery Latency (`p95`) | `< 500 ms` | **`182.0 ms`** | Pass |
| Live Ball Delivery Latency (`p99`) | `< 1000 ms` | **`216.9 ms`** | Pass |
| Live Ball Delivery Latency (`max`) | `< 1500 ms` | **`220.0 ms`** | Pass |
| Live / Replayed Balls Verified | All ordered | **`1,407` live + `43` replayed** | Pass |
| Sequence Gaps / Out-of-Order / Duplicates | `0` | **`0` / `0` / `0`** | Pass |
| WS Connect Failures / Missing Replays | `0` | **`0` / `0`** | Pass |

Run the load harness yourself (with `apps/api` and `apps/worker` running):
```bash
# With k6 installed:
k6 run tests/load/ws-50-clients.js

# Or with the zero-dependency Node runner:
npx tsx tests/load/run-50-clients-node.ts
```

---

## Scaling to 100,000 Concurrent Fans (Bottleneck Analysis)

1. **WebSocket Connection Fan-Out**: Single Node.js `ws` instance comfortably handles `15k–25k` concurrent sockets; horizontal scaling via `5–8` stateless `apps/api` nodes behind L4/Nginx load balancer + Redis Pub/Sub (or Redis Cluster / NATS JetStream for >100k fan-out) distributes TCP file descriptors and memory linearly.
2. **Reconnect Replay Thundering Herd**: When thousands of mobile fans reconnect simultaneously after a stadium signal drop, PostgreSQL `GET seq > since` queries are protected by a Redis ZSET hot-replay cache (`match:<id>:balls` keyed by `seq`) with PostgreSQL read-replica fallback and jittered client backoff.
3. **Database Write Contention**: Per-match `SELECT ... FOR UPDATE` serializes only ball writes for one match (~0.5 writes/sec), while high-volume prediction/chat writes scale independently via connection pooling (`PgBouncer`), partitioned `balls`/`chat_messages` tables, and batched `INSERT ... ON CONFLICT DO NOTHING` scoring.
4. **LLM Cost & Latency Isolation**: Commentary and innings summaries execute asynchronously in worker queues with deterministic fallback; chat moderation runs on fast 8B models with circuit-breaking and fail-closed safety (`503`); `Ask the Match` caches frequent read-only SQL templates in Redis.

See [docs/02-system-design.md](./docs/02-system-design.md) for the complete architecture deep-dive.

---

## Evaluator Walkthrough (2-Minute Demo Script)

1. **Start Stack**: Run `docker compose --profile scale up --build -d` (or local `pnpm dev`).
2. **Admin Simulation**: Log in at `/login` as `admin@krikbuzz.live` / `Admin@12345`, open `/admin`, set cadence to `1500ms`, click **Start** on `demo`, and inspect live `GET /api/metrics`.
3. **Live Match Centre**: Open `/matches/demo` in a second browser window as `fan@krikbuzz.live` / `Fan@12345` — watch real-time scoreboard, ball timeline, and async AI commentary arrive without page refresh.
4. **Zero-Gap Reconnect**: Toggle browser offline for 8 seconds, then back online — observe offline PWA snapshot banner followed by seamless `?since=<lastProcessedSeq>` catch-up with zero skipped balls.
5. **Predictions, Chat & Ask the Match**: Lock an over bucket prediction (`0-5`, `6-10`, `11+`), test chat moderation (try abusive message -> `422` rejected, 6 rapid messages -> `429` rate-limited), and ask `"What is the current run rate?"` vs `"Who won the 1999 World Cup?"` (refusal guard).
