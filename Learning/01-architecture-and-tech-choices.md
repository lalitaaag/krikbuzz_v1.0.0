# 01 — Architecture & Tech Choices (Plain-English Guide)

This guide explains **how Krikbuzz Live fits together** and **why we chose each tool** over common alternatives, so you can defend every architectural decision to the hackathon judges.

---

## Current status (27 Dec 2026)

Phases 0–9 are complete. The public tester is live:

- Web: [https://krikbuzz-web-phi.vercel.app](https://krikbuzz-web-phi.vercel.app)
- API health: [https://api-production-3dfd1791.up.railway.app/api/health](https://api-production-3dfd1791.up.railway.app/api/health)
- Demo Match Centre: [https://krikbuzz-web-phi.vercel.app/matches/demo](https://krikbuzz-web-phi.vercel.app/matches/demo)

The live tester runs one Railway API instance, one worker, Postgres, and Redis. `AI_PROVIDER=mock` keeps commentary and Ask deterministic. Signed-in fans stream over JWT WebSockets. Guests hydrate public REST snapshots; the local Match Centre polls those snapshots every 2.5s so a private window can keep watching. Full live topology is in [`ARCHITECTURE.md`](../ARCHITECTURE.md) and [`docs/12-live-deployment.md`](../docs/12-live-deployment.md).

---

## 1. The 30-Second Mental Model

Think of Krikbuzz Live as **three cooperating processes** sharing **two data stores**:

1. **`apps/worker` (The Producer & Background Brain)**
   - Generates live cricket balls for the `demo` match every `<= 3s`.
   - Writes each ball atomically to PostgreSQL along with an **Outbox Event**.
   - Publishes outbox events to Redis Pub/Sub.
   - Runs slow/async tasks in the background: **AI Ball Commentary**, **Prediction Scoring**, and **AI Innings Summaries**.
2. **`apps/api` (The Stateless Gateway & Realtime Fan-Out)**
   - Handles REST APIs (Auth, Matches, Predictions, Leaderboard, Chat, Ask AI, Admin Simulate).
   - Holds open **Native WebSocket** connections (`WS /ws?matchId=demo&since=...`).
   - Subscribes to Redis Pub/Sub so even if you run 2 or 10 API instances behind Nginx, every connected fan receives every ball.
3. **`apps/web` (The Mobile-First Sports Product & PWA)**
   - Next.js App Router frontend that hydrates from REST (`/state`).
   - Signed-in fans then stream live updates over WebSocket while tracking `lastProcessedSeq`.
   - Guests keep polling public REST (`/state`, `/balls?since=`) every 2.5s.
   - Never guesses or optimistically fakes the official scoreboard.

**Data Stores**:
- **PostgreSQL (Source of Truth)**: Stores every user, match, ball (`seq`), prediction, score, chat message, commentary, and outbox event. If anything crashes or disconnects, PostgreSQL is how we recover with zero data loss.
- **Redis (Speed & Coordination)**: Carries live pub/sub broadcasts across API instances, enforces distributed `5 messages / 10s` chat rate limits via Lua, caches hot leaderboards, and stores hashed password-reset codes for 15 minutes.

---

## 2. Why Each Technology Was Chosen (And What We Rejected)

| Choice | Why We Chose It | Alternative We Rejected & Why |
| :--- | :--- | :--- |
| **Native WebSockets (`ws` via `@nestjs/platform-ws`)** | 100% compatible with standard `WS /ws?matchId=demo&since=125`, raw `k6/ws` load tests, and automated evaluator scripts; tiny frame overhead for 50+ clients `< 1s`. | **Socket.IO**: Adds custom handshake paths (`/socket.io/?EIO=4`) and framing that break raw WebSocket evaluator tests and `k6/ws`. |
| **Modular Monolith (`apps/api`) + Dedicated Worker (`apps/worker`)** | Clean module boundaries (`auth`, `matches`, `predictions`, `chat`, `ai`, `realtime`) with zero network-hop overhead between modules, while keeping ball simulation and LLM retries off the API event loop. | **Microservices + Kafka**: Massive ops/debugging overhead for a hackathon without solving any bottleneck at 50–1,000 clients. |
| **PostgreSQL + Prisma + Transactional Outbox** | ACID transactions let us lock `matches` (`FOR UPDATE`), allocate monotonic `seq`, insert `Ball`, update `MatchInnings`, and write `OutboxEvent` in **one atomic commit**. | **MongoDB or Direct Redis Publish**: Without transactional outbox, a crash between DB write and Redis publish causes phantom or lost balls. |
| **Pure `packages/cricket-engine` TypeScript Package** | Cricket scoring (wides, no-balls, byes, strike rotation, `0` legal balls CRR, `10/3/0` predictions) is pure math. Keeping it framework-free lets API, Worker, Frontend, and Jest share one bug-free source of truth. | **Scoring inside NestJS Services**: Tightly couples cricket rules to DB/HTTP, making edge cases slow and painful to unit test. |
| **Redis Pub/Sub + Lua Sliding Window** | Lets multiple `apps/api` instances behind Nginx broadcast to all fans (G1), and a single atomic Lua script enforces `5 msgs / 10s` accurately across all instances. | **In-Memory `Map` Rate Limiter / EventEmitter**: Breaks immediately as soon as you run 2 API instances (`api-1` and `api-2`). |
| **Groq (`llama-3.1-8b-instant` & `llama-3.3-70b-versatile`) behind `AiProvider`** | Ultra-low latency (~150–300ms) is critical because Chat Moderation runs **synchronously** before persisting/broadcasting. Behind `AiProvider`, we can swap to Gemini or `MockAiProvider` (for CI) via one env var. | **Hardcoding OpenAI/Gemini SDK everywhere**: Slows down synchronous moderation and makes automated CI tests flaky and expensive. |
| **Argon2id + JWT** | Argon2id is the modern OWASP memory-hard password hashing standard; stateless JWTs work cleanly for both REST `Authorization: Bearer` and WebSocket upgrades. | **Plain bcrypt / Server Sessions**: Sessions add DB/Redis lookups on every WS upgrade; Argon2id resists GPU cracking better than bcrypt. |
| **Next.js 15 App Router + Tailwind + PWA** | Fast mobile-first UI development, clean feature-sliced structure, and straightforward Service Worker + `IndexedDB`/`localStorage` offline scorecard for Bonus points. | **Plain SPA without offline support**: Misses easy Bonus PWA offline scorecard points and clean SSR/routing ergonomics. |
| **JWT WebSockets + guest REST polling** | Signed-in fans get zero-gap replay. Private-window visitors can still watch `demo` from public REST without opening anonymous sockets. | **Public unauthenticated WebSockets**: Would weaken the required JWT handshake and make reconnect replay harder to bound. |
| **Vercel frontend + Railway API/worker** | Vercel hosts Next.js. Railway keeps the always-on API, worker timers, Postgres, and Redis. | **Vercel-only hosting**: Serverless cannot hold native `/ws` sockets or run the ball simulator. |

Live tester choices that stay intentional: `AI_PROVIDER=mock`, one Railway API instance, and password-reset codes stored in Redis without email delivery. Local `pnpm dev` (`NODE_ENV=development`) returns `devResetCode` on the login page.
