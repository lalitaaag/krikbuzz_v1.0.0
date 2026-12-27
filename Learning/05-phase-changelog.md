# 05 — Phase-by-Phase Story of Krikbuzz Live (Beginner-Friendly Guide)

> **What is this document?**  
> Think of this as the plain-English story of how Krikbuzz Live was built, one building block at a time (Phases 0–9), plus the current live-product status after that audit. Each phase explains **what problem we solved**, **how it works in simple terms**, **which files to open during a demo**, and **what tricky bugs or lessons we learned along the way**.

---

## Current application status — 27 Dec 2026

| Check | Status |
| :--- | :--- |
| Phases 0–9 / `CHK-01`–`CHK-35` | Complete |
| Public GitHub repo | [lalitaaag/krikbuzz_v1.0.0](https://github.com/lalitaaag/krikbuzz_v1.0.0) |
| Live web | [https://krikbuzz-web-phi.vercel.app](https://krikbuzz-web-phi.vercel.app) |
| Live API | [https://api-production-3dfd1791.up.railway.app/api/health](https://api-production-3dfd1791.up.railway.app/api/health) (`status: ok`, Postgres and Redis up) |
| Live tester AI | `AI_PROVIDER=mock` |
| Required REST/WS contract | Unchanged. Extra routes (`/state`, `/scorecard`, `/squad`, `/metrics`, forgot/reset password) stay additive |
| Ask the Match | Local catalog now includes 21 intents plus brief tool names (`top_scorer`, `run_rate`, `over_runs(n)`, `last_n_balls(k)`, `player_stats(name)`, `refuse`) |
| Guest viewing | Public REST hydrate and 2.5s polling work on the live Lalita Vercel site |
| Forgot password | Works locally with `devResetCode`. The live tester returns the same code when `EXPOSE_DEV_RESET_CODE=true` because Railway has no email delivery |
| Open gaps | Live Groq, reset email, multi-instance Railway API |

The Lalita tester stack is live at the URLs above. `demo` auto-starts while it is not `COMPLETED`. If a judge needs a fresh innings, sign in as admin, open `/admin`, then **Reset** and **Start**.

---

## Blueprint Phase — Planning Before Writing Code
- **Status**: Completed
- **The goal**: Agree on every cricket rule, database table, API URL, WebSocket format, and AI safety rule *before* writing code so nothing conflicts later.
- **What we decided in plain English**:
  - Put all apps (`apps/web` website, `apps/api` backend server, `apps/worker` background processor) and shared libraries (`packages/cricket-engine`, `packages/validation`, etc.) in one organized repository called a **monorepo** (managed by `pnpm` and `Turborepo`).
  - Use **Native WebSockets** (`/ws?matchId=:id&since=:seq`) instead of heavy wrappers so any browser or load-testing tool can connect directly, protected by a JWT login token.
  - Put AI behind a swappable plug (`AiProvider`) so we can use **Groq** by default, **Gemini** as an alternative, or a **Mock** (instant, predictable) AI during automated tests.
- **Key files to open**: `AGENTS.md`, `docs/01-srs.md` through `docs/09-implementation-plan.md`.

---

## Phase 0 — Setting Up the Foundation & Databases
- **Status**: Completed
- **The goal**: Build the empty "house frame" and turn on the electricity (database + cache) before furnishing any rooms.
- **What we built in plain English**:
  - **Shared packages**: Small reusable folders for TypeScript types (`@krikbuzz/shared-types`), API paths & error codes (`@krikbuzz/api-contracts`), and input/environment checking (`@krikbuzz/validation`).
  - **Three apps**:
    1. `apps/api` (NestJS 11): The main backend server that handles logins, scoreboards, predictions, chat, and WebSockets, plus a global error handler so every error returns the same clean JSON format (`{ statusCode, code, message, timestamp, path }`).
    2. `apps/worker`: A separate background program that runs the match simulator and slow AI jobs so the main website stays fast.
    3. `apps/web` (Next.js 15 + React 19 + Tailwind CSS): The website fans open in their browser.
  - **Databases via Docker (`docker-compose.yml`)**:
    - **PostgreSQL 16** (port `5439`): Our permanent filing cabinet storing all 12 tables (users, teams, players, matches, innings, balls, commentaries, outbox events, predictions, prediction results, chat messages, and innings summaries).
    - **Redis 7** (port `6380`): Our super-fast memory board for live message broadcasting, chat speed limits, and short-term caching.
  - **Health Check (`GET /api/health`)**: A simple "are you alive?" endpoint that verifies both PostgreSQL and Redis are reachable.
- **Key files to show judges**: `prisma/schema.prisma`, `docker-compose.yml`, `apps/api/src/main.ts`, `apps/api/src/common/filters/all-exceptions.filter.ts`, `apps/api/src/modules/health/health.controller.ts`.
- **Lessons learned**:
  - We mapped Docker Postgres/Redis to ports `5439` and `6380` so they never collide with databases already running on standard ports (`5432`/`6379`).
  - Keeping `@krikbuzz/validation` free of Node's `process.env` global ensures it stays safe to import in browser code too.

---

## Phase 1 — Accounts, Logins & Permissions (Who Can Do What)
- **Status**: Completed
- **The goal**: Let fans sign up and log in safely, and make sure regular fans can never trigger Admin-only actions (like starting, stopping, or resetting a match).
- **What we built in plain English**:
  - **Safe Passwords**: We scramble passwords using **Argon2id** before saving them, so even if someone saw the database, they could never read anyone's password.
  - **Digital ID Cards (JWT)**: When you sign up (`POST /api/auth/signup`) or log in (`POST /api/auth/login`), the server hands you a signed HS256 token (like a stadium wristband) that proves who you are on future requests.
  - **Strict Role Security (RBAC)**: Even if someone tampers with the signup request and sends `"role": "admin"`, the server ignores it and **always** creates a `"fan"`. Admin endpoints like `POST /api/matches/:id/simulate` check your token and role on the server, blocking fans with `403 Forbidden`.
  - **Flexible Match Lookup**: Every match URL works whether you pass the friendly slug (`"demo"`) or the full database UUID.
  - **Starter Data (`prisma/seed.ts`)**: Safe to run repeatedly; automatically creates the Admin (`admin@krikbuzz.live`), Demo Fan (`fan@krikbuzz.live`), India & Australia squads (22 players), and the `demo` T20 match.
  - **Tests (`tests/integration/auth.spec.ts`)**: 8/8 integration tests verifying signup, login, duplicate emails (`409`), and role blocking (`403`).
- **Key files to show judges**: `apps/api/src/modules/auth/auth.service.ts`, `apps/api/src/modules/auth/guards/roles.guard.ts`, `apps/api/src/modules/matches/matches.controller.ts`, `prisma/seed.ts`, `tests/integration/auth.spec.ts`.
- **Lessons learned**:
  - On failed login, we return the exact same `401 INVALID_CREDENTIALS` message whether the email exists or not, so attackers cannot probe for registered emails.
  - NestJS dependency injection relies on TypeScript decorator metadata, so our Vitest integration config uses `unplugin-swc` to preserve that metadata during tests.

---

## Phase 2 — The Pure Cricket Brain & Read APIs
- **Status**: Completed
- **The goal**: Write all the math and rules of cricket once, cleanly, with zero database or web framework code mixed in.
- **What we built in plain English**:
  - **Cricket Engine (`packages/cricket-engine`)**: A pure TypeScript calculator that understands cricket:
    - Wides and no-balls add runs to the score, but **never** count as one of the 6 legal balls in an over.
    - Current Run Rate (`CRR`) safely returns `0` before the first legal ball is bowled (preventing divide-by-zero crashes).
    - Tracks who is on strike, rotates strike on odd runs and end of overs, brings in the next batter when a wicket falls, and detects when an innings or match ends.
    - Scores over predictions (`10` points for exact bucket, `3` for adjacent bucket, `0` otherwise) and includes a seedable T20 ball simulator.
  - **Unit Tests**: 19/19 tests passing, covering all **6 Golden Test Vectors**, all 9 prediction bucket combinations, and deterministic full-innings simulation.
  - **Read Endpoints**:
    - `GET /api/matches` & `GET /api/matches/:id`: Match list and full match details.
    - `GET /api/matches/:id/state` & `/scorecard`: Live score, batting card, and bowling card built directly from saved balls.
    - `GET /api/matches/:id/balls?since=:seq`: Returns every ball after sequence number `since` in strict ascending order, without silently cutting off results.
- **Key files to show judges**: `packages/cricket-engine/src/scoring.ts`, `packages/cricket-engine/src/transitions.ts`, `packages/cricket-engine/src/__tests__/golden-vectors.spec.ts`, `apps/api/src/modules/balls/balls.service.ts`.
- **Lessons learned**:
  - Keeping cricket rules in a pure framework-free package makes testing 19 tricky cricket edge cases instant and rock-solid.

---

## Phase 3 — Live Ball Simulator & "Save Before Broadcast"
- **Status**: Completed
- **The goal**: Automatically bowl a realistic ball every 0.5–3 seconds and guarantee that fans **never** see a "phantom ball" that wasn't permanently saved to PostgreSQL first.
- **What we built in plain English**:
  - **Ball Simulator (`apps/worker`)**: A background loop controlled by Admin via `POST /api/matches/:id/simulate` (`start`, `stop`, `reset`, `status`). It acquires a PostgreSQL advisory lock (`pg_try_advisory_lock`) so even if two workers accidentally start up, they never double-bowl the same match.
  - **Monotonic Sequence Numbers (`seq`)**: Every ball gets a strictly increasing number (`1, 2, 3, ...`) by locking the match row (`SELECT ... FOR UPDATE`) during the save. Importantly, `seq` **never resets** when Innings 2 starts.
  - **Transactional Outbox Pattern**: Think of this like updating your accounting ledger and placing a notification letter in your "outbox" tray in the exact same atomic step. Inside **one** PostgreSQL transaction, we save:
    1. The new `Ball`
    2. The updated `MatchInnings` score
    3. A `PENDING` row for async AI commentary
    4. An `OutboxEvent` row (plus a `pg_notify` wake-up ping)
  - **Outbox Publisher**: Listens for `pg_notify` (with a 100ms safety poll), claims `PENDING` outbox rows with `FOR UPDATE SKIP LOCKED`, publishes the ball event to **Redis Pub/Sub**, and marks the row `PUBLISHED`.
- **Key files to show judges**: `apps/worker/src/simulator/ball-persistence.service.ts`, `apps/worker/src/simulator/simulator-coordinator.service.ts`, `apps/worker/src/outbox/outbox-publisher.service.ts`, `tests/integration/simulator-outbox.spec.ts`.
- **Lessons learned**:
  - Dedicated `pg.Client` connections (separate from Prisma's connection pool) are essential for session-level `LISTEN` and advisory locks so connections don't get recycled mid-session.
  - Saving to PostgreSQL *before* broadcasting to Redis guarantees fans never drift out of sync with the database even if a server crashes mid-delivery.

---

## Phase 4 — Live WebSockets, Zero-Gap Reconnect & 50-Fan Load Test
- **Status**: Completed
- **The goal**: Deliver live balls to fans in under 1 second—and if a fan's phone loses signal for 10 seconds, seamlessly catch them up with **zero skipped balls and zero duplicates**.
- **What we built in plain English**:
  - **Native WebSocket Gateway (`/ws?matchId=demo&since=seq`)**: Checks the user's JWT token (`Authorization: Bearer` header or `?token=` query param) before letting them subscribe, rejecting invalid tokens with close code `1008`.
  - **Zero-Gap Catch-Up ("Subscribe → Buffer → Replay → Drain")**:
    1. When a fan reconnects saying *"I last saw ball #10"*, the server **first** subscribes them to live Redis events and holds any brand-new balls (#15, #16) in a temporary waiting buffer.
    2. Next, it fetches missed balls (#11–#14) from PostgreSQL and sends them in order, followed by a `replay_complete` signal.
    3. Finally, it drains the waiting buffer (#15, #16), skipping anything with `seq <= lastSentSeq` so there are **no gaps and no duplicates**.
  - **Heartbeats & Safety**: Sends `30s` `ping/pong` heartbeats to detect dead connections and closes overwhelmed clients cleanly (`1013`) so one slow phone never stalls other fans.
  - **50-Fan `k6` Load Test (`tests/load/ws-50-clients.js`)**: Ran 50 simultaneous WebSocket fans for 45 seconds, intentionally disconnecting 10 of them for 7 seconds mid-match and reconnecting them with `?since=<lastSeq>`.
    - **Verified Results**: Median latency **`30ms`**, `p95` **`182ms`**, `p99` **`216.9ms`**, max **`220ms`** (well under the `1000ms` SLA), with **`1,407`** live balls + **`43`** replayed balls and **`0`** gaps, out-of-order frames, duplicates, or connect failures.
- **Key files to show judges**: `apps/api/src/modules/realtime/match-hub.service.ts`, `apps/api/src/modules/realtime/match-ws.gateway.ts`, `apps/api/src/modules/realtime/replay-buffer.ts`, `tests/e2e/ws-replay.spec.ts`, `tests/load/results/latest-summary.json`.
- **Lessons learned**:
  - If you query PostgreSQL *before* subscribing to live events, a ball bowled during that tiny millisecond window would be lost forever. Subscribing and buffering first closes that race condition completely.

---

## Phase 5 — Over Predictions & Live Leaderboard
- **Status**: Completed
- **The goal**: Let fans predict how many runs will be scored in an upcoming over (`0-5`, `6-10`, or `11+`), lock predictions fairly, and update a live match leaderboard automatically.
- **What we built in plain English**:
  - **Fair Instant Locking**: As soon as the **first recorded delivery** of an over is saved (including wides or no-balls!), predictions for that over immediately lock (`409 PREDICTION_OVER_LOCKED`).
  - **One Guess Per Over**: PostgreSQL enforces `UNIQUE (user_id, match_id, innings, over_number)`. Even if a user fires 5 concurrent requests at the exact same millisecond, exactly 1 succeeds (`201`) and 4 get `409 PREDICTION_ALREADY_EXISTS`.
  - **Automatic Idempotent Scoring (`apps/worker`)**: When an over completes (or an innings finishes mid-over), the worker sums the actual runs in that over, awards **`10` points** (exact), **`3` points** (adjacent bucket), or **`0` points**, and inserts results with `ON CONFLICT (prediction_id) DO NOTHING` so double-running the scorer never awards duplicate points.
  - **Live Leaderboard (`GET /api/matches/:id/leaderboard`)**: Ranked by `totalPoints DESC`, then `exactPredictions DESC`, then earliest `scoredAt ASC`. Cached in Redis for 15 seconds and cleared immediately whenever an over is scored or a match is reset.
- **Key files to show judges**: `apps/api/src/modules/predictions/predictions.service.ts`, `apps/api/src/modules/leaderboard/leaderboard.service.ts`, `apps/worker/src/prediction-scorer/prediction-scorer.service.ts`, `tests/integration/predictions.spec.ts`.
- **Lessons learned**:
  - Using `SELECT ... FOR SHARE` on the match row during prediction submission lets hundreds of fans submit guesses simultaneously while still waiting safely if the simulator is actively writing ball #1 of that over.

---

## Phase 6 — Live Fan Chat, Speed Limits & Fail-Closed AI Safety Filter
- **Status**: Completed
- **The goal**: Let fans chat live during a match while blocking spam and abusive messages *before* anyone else can see them.
- **What we built in plain English**:
  - **Pluggable AI Package (`packages/ai-provider`)**: Zero-SDK `fetch`-based wrapper supporting **Groq** (fast 8B model for chat/commentary, smart 70B model for Q&A/summaries), **Gemini**, and **Mock** (for deterministic tests).
  - **Distributed Speed Limit (Rate Limiter)**: An atomic Redis Lua sliding-window script allows at most **5 messages per 10 seconds** per user. The 6th message is blocked with `429 Too Many Requests` + a `Retry-After` header. Because it lives in Redis, it enforces the same limit across multiple API servers.
  - **Fail-Closed AI Moderation**: Every chat message is checked by AI synchronously *before* saving or broadcasting:
    - Safe message → saved to PostgreSQL and broadcast live over Redis/WebSockets (`201`).
    - Abusive/toxic message → rejected with `422 MODERATION_REJECTED`, never saved, never broadcast.
    - AI timeout, outage, or garbled JSON → **fails closed** with `503 MODERATION_UNAVAILABLE`, so unmoderated content never slips through.
  - **Duplicate Protection**: Supports an `Idempotency-Key` header (cached in Redis for 30s) so double-clicking Send doesn't post the same message twice.
- **Key files to show judges**: `packages/ai-provider/src/groq.provider.ts`, `apps/api/src/modules/chat/chat-rate-limiter.service.ts`, `apps/api/src/modules/chat/chat-moderation.service.ts`, `apps/api/src/modules/chat/chat.service.ts`, `tests/integration/chat.spec.ts`.
- **Lessons learned**:
  - Sharing `@krikbuzz/ai-provider` across both `apps/api` and `apps/worker` keeps timeouts, JSON parsing, and provider switching consistent everywhere.

---

## Phase 7 — AI Commentary, "Ask the Match" & Innings Summaries
- **Status**: Completed
- **The goal**: Add genuinely useful AI features that **never slow down live scores** and **never make up fake cricket statistics**.
- **What we built in plain English**:
  - **Async Ball Commentary (`apps/worker`)**: Balls go live to fans *immediately*. In the background, `CommentaryWorkerService` polls `PENDING` rows every 500ms, asks the AI for one factual sentence (retrying up to 3 times with backoff if AI fails), and broadcasts a `commentary_update` to patch the ball in place. If all 3 retries fail, a deterministic template writes a clean fallback line so no ball is ever left blank.
  - **SQL-First "Ask the Match" (`POST /api/matches/:id/ask`)**: We **never** let the AI write SQL or invent numbers. Instead:
    1. A deterministic classifier maps the fan's question to one of 11 safe, pre-written SQL queries (e.g., top scorer, current run rate, best bowler, last over runs, extras, partnerships).
    2. PostgreSQL computes the exact verified numbers.
    3. The AI turns those verified numbers into a natural sentence, and a **numeric grounding guard** double-checks that every number matches the database (overriding the AI if it hallucinates).
    4. Off-topic questions, missing stats, or prompt-injection attempts return the exact refusal: *"I don't have enough match data to answer that question accurately."*
  - **Innings Summaries (`apps/worker`)**: Automatically generates a structured innings recap (totals, CRR, top 2 batters, top 2 bowlers, powerplay & death-over stats) when an innings ends, with 3 retries and deterministic fallback.
- **Key files to show judges**: `apps/worker/src/commentary/commentary.worker.ts`, `apps/worker/src/summary/innings-summary.worker.ts`, `apps/api/src/modules/ai/ask-match.classifier.ts`, `apps/api/src/modules/ai/ask-match.service.ts`, `tests/integration/ai.spec.ts`.
- **Lessons learned**:
  - Separating fast ball persistence from slower AI commentary guarantees that even a full LLM outage never delays live scores or WebSocket delivery.
  - Current local Ask coverage is wider than the original 11-intent catalog. See the post-Phase 9 section below.

---

## Phase 8 — Mobile-First Website, Accessibility & Offline PWA
- **Status**: Completed
- **The goal**: Build a fast, broadcast-style dark-mode cricket interface that feels great on phones and desktops, works with keyboards and screen readers, and shows your last saved scorecard even when offline.
- **What we built in plain English**:
  - **Pages**: Match Home (`/`), Live Match Centre (`/matches/demo`), Login (`/login`), Signup (`/signup` — intentionally no role selector), and Admin Control Panel (`/admin`).
  - **Zero-Drift Live Hook (`useMatchWebSocket`)**: Loads the current match snapshot first, opens `/ws?since=<lastSeq>`, reconnects automatically with jittered backoff if Wi-Fi drops, patches in async commentary without reloading, and **never** fakes official runs on the client—every score update comes strictly from the server.
  - **Responsive Layout**: On phones (`< 1024px`), a sticky scoreboard stays pinned at the top above a 6-tab bar (Live Feed, Scorecard, Predictions, Leaderboard, Chat, Ask AI). On desktops (`>= 1024px`), it expands into a 2-column broadcast layout.
  - **Accessibility & Bonus Features**: Full keyboard tab navigation (`ArrowLeft`/`ArrowRight`/`Home`/`End`), screen-reader score announcements (`aria-live="polite"`), loading skeletons, inline `422`/`429`/`503` chat feedback, an offline PWA service worker (`public/sw.js`) syncing snapshots to `localStorage`, plus optional Voice Ask and wicket notifications.
- **Key files to show judges**: `apps/web/hooks/useMatchWebSocket.ts`, `apps/web/hooks/match-stream.reducer.ts`, `apps/web/app/matches/[id]/page.tsx`, `apps/web/features/scoreboard/sticky-scoreboard.tsx`, `apps/web/features/chat/fan-chat-panel.tsx`, `apps/web/public/sw.js`.
- **Lessons learned**:
  - Routing all official scoreboard and ball updates through one pure reducer (`matchStreamReducer`) guarantees the UI never shows stale or conflicting scores.
  - The Match Centre later moved to Commentary / Scorecard / Squad / Summary tabs, Periwinkle light and dark themes, chase/RRR, and a login Forgot Password flow. Those land in the post-Phase 9 section.

---

## Phase 9 — Multi-Server Scaling, Metrics, CI & Final Audit
- **Status**: Completed
- **The goal**: Prove the app scales horizontally across multiple API servers behind a load balancer, add Admin observability, automate CI checks, and complete the final 35/35 acceptance audit.
- **What we built in plain English**:
  - **Admin Metrics (`GET /api/metrics`)**: Admin-only monitoring endpoint showing active WebSocket connections per match, delivery latency percentiles, chat moderation outcomes (`approved`/`rejected`/`unavailable`), AI response times, and live PostgreSQL queue counts (`ballGenerationTotal`, `commentaryQueueBacklog`, `outboxPendingCount`).
  - **Multi-Instance Docker + Nginx Stack (`docker compose --profile scale up --build -d`)**:
    - Builds lean, non-root (`USER node`) multi-stage Docker images for `api`, `worker`, and `web`.
    - Launches **two** API servers (`api-1` and `api-2`) behind **Nginx** using `least_conn` load balancing and HTTP/1.1 WebSocket upgrades (`/ws`).
    - Because both API servers subscribe to **Redis Pub/Sub**, a fan on `api-1` and a fan on `api-2` receive identical live balls and chat messages in real time.
  - **Multi-Instance E2E Test (`tests/e2e/multi-instance-redis.spec.ts`)**: Automated test booting two live API instances + worker and proving cross-instance ball delivery, cross-instance chat fan-out, and shared 5/10s Redis rate limiting.
  - **GitHub Actions CI & Docs**: Added `.github/workflows/ci.yml` (runs migrate, seed, typecheck, lint, unit, integration, E2E, and build on every push/PR), a complete root `README.md` with benchmark tables and 100k-fan scaling analysis, and checked off all **35/35** items (`CHK-01`–`CHK-35`) in `docs/01-srs.md`.
- **Key files to show judges**: `apps/api/src/modules/metrics/metrics.controller.ts`, `tests/e2e/multi-instance-redis.spec.ts`, `infrastructure/nginx/nginx.conf`, `docker-compose.yml`, `.github/workflows/ci.yml`, `README.md`.
- **Lessons learned**:
  - Keeping the `pnpm` workspace directory layout intact inside multi-stage Alpine Docker images preserves symlinks and native `argon2`/Prisma binaries cleanly under non-root `USER node`.
  - Gating background commentary polling (`DISABLE_COMMENTARY_POLL=true`) in isolated replay/simulator tests keeps assertions 100% deterministic without racing background workers.

---

## After Phase 9 — Live tester, product polish, and submission pass

- **Status**: In the current working tree; live URLs are already public. Some local work (guest REST polling, expanded Ask catalog, README/ARCHITECTURE submission text) is still uncommitted and not yet on the deployed Vercel/Railway builds.
- **The goal**: Put the finished platform on a public tester URL, keep the required contract exact, and make the Match Centre usable for guests, admins, and judges.

### Live deployment
- Vercel hosts `apps/web`. Railway hosts the NestJS API, worker, PostgreSQL, and Redis.
- Live URLs: `https://krikbuzz-web-phi.vercel.app`, `https://krikbuzz-web-phi.vercel.app/matches/demo`, `https://api-production-3dfd1791.up.railway.app/api/health`.
- Tester env: `AI_PROVIDER=mock`, `AUTO_START_DEMO=true` on the worker, CORS locked to the Vercel origin.
- Runbook: [`docs/12-live-deployment.md`](../docs/12-live-deployment.md). Architecture summary: [`ARCHITECTURE.md`](../ARCHITECTURE.md).

### Auth and accounts
- `GET /api/auth/me` restores a session from the stored JWT after reload.
- `/login` now includes Forgot Password: `POST /api/auth/forgot-password` then `POST /api/auth/reset-password`.
- Local `NODE_ENV=development` returns `devResetCode`. Production does not. Email delivery is still out of scope.
- Signup still ignores any client `role` and always creates a fan.

### Match Centre and admin
- Signed-in fans keep native JWT WebSockets and `lastProcessedSeq` replay.
- Guests can open `/matches/demo` without a token. Local code polls public REST every 2.5s.
- UI: Periwinkle light/dark theme, chase/RRR on the sticky scoreboard, Commentary / Scorecard / Squad / Summary tabs, innings summaries, PWA offline snapshot, voice Ask, optional wicket notifications.
- `/admin` has Matches (create / simulate / reset), Teams (squads, captain, vice-captain), and Health/metrics tabs.
- Admin APIs: `POST/PATCH/DELETE /api/matches`, `POST/PUT /api/teams` and squad updates, public `GET /api/matches/:id/squad`.

### Ask the Match
- HTTP path stays `POST /api/matches/:id/ask`.
- Brief tool names map onto catalog intents: `top_scorer`, `top_wicket_taker`, `team_score`, `wickets_fallen`, `run_rate`, `over_runs(n)`, `last_n_balls(k)`, `boundary_count`, `player_stats(name)`, `refuse`.
- Extra catalog intents now include current bowler, required run rate, chase status, partnership, extras, last ball, current over, yet to bat, last wicket, and match status.

### Submission docs
- Root [`README.md`](../README.md) lists the live URL, `.env.example`, seeded logins, feature status, AI usage log, and the exact required contract.
- Root [`ARCHITECTURE.md`](../ARCHITECTURE.md) covers the diagram, data model, Ask tool map, and trade-offs.
- `credentials.md` is gitignored. Only `.env.example` placeholder secrets belong in Git.

### Key files to show judges
- `README.md`, `ARCHITECTURE.md`, `docs/12-live-deployment.md`
- `apps/web/hooks/useMatchWebSocket.ts`, `apps/web/app/login/page.tsx`, `apps/web/app/admin/page.tsx`
- `apps/api/src/modules/auth/auth.service.ts`, `apps/api/src/modules/ai/ask-match.classifier.ts`

### Lessons learned
- A public tester needs a guest read path. JWT WebSockets stay required for signed-in replay; guests can watch from REST without weakening that handshake.
- Password reset can be correct and still incomplete for production until the code is delivered out of band. Local `devResetCode` is a development aid, not a production channel.
- Live `demo` will complete. Judges need an admin Reset/Start step, because `AUTO_START_DEMO` does not restart a finished match.
