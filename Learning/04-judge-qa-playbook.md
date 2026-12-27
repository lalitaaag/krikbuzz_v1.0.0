# 04 — Hackathon Judge Q&A Playbook

Keep this open right before your demo. Each answer has a **30-second crisp response** plus **deep-dive proof** pointing to our actual implementation.

**Current demo URLs:** [live web](https://krikbuzz-web-phi.vercel.app) · [demo Match Centre](https://krikbuzz-web-phi.vercel.app/matches/demo) · [API health](https://api-production-3dfd1791.up.railway.app/api/health). Seeded logins: admin `admin@krikbuzz.live` / `Admin@12345`, fan `fan@krikbuzz.live` / `Fan@12345`. If `demo` is `COMPLETED`, sign in as admin, open `/admin`, **Reset**, then **Start**.

---

## Part A: The 3 Guaranteed Walkthrough Questions

### Q1: "How does a reconnecting fan receive missed balls without gaps or duplicates?"
- **30-second answer**:
  > "Every ball is persisted in PostgreSQL with a strictly monotonic per-match `seq` that never resets across innings. When a fan reconnects to `WS /ws?matchId=demo&since=102`, the server registers the socket and buffers incoming live events *first*, queries PostgreSQL for `seq > 102` ascending, streams the missed balls plus `replay_complete`, and then drains the live buffer deduplicating against `lastSentSeq`. On the client, we track `lastProcessedSeq` and drop any `seq <= lastProcessedSeq`."
- **Where to show it**: `apps/api/src/modules/realtime/match-hub.service.ts` + `apps/web/hooks/useMatchWebSocket.ts` + `tests/load/ws-50-clients.js` reconnect proof.

### Q2: "How do you prevent AI from hallucinating match statistics?"
- **30-second answer**:
  > "We use a strict SQL-first, LLM-second pipeline. The LLM never calculates scores and never writes arbitrary SQL. We classify the fan's question, including brief tool names such as `top_scorer` and `run_rate`, into predefined intents, run parameterized read-only SQL/Prisma aggregations against persisted `balls` and `match_innings`, and pass only that verified JSON to the `AiProvider` to verbalize. We also verify that no ungrounded numbers were introduced, and for unsupported questions, missing data, or prompt injections we deterministically return `'I don't have enough match data to answer that question accurately.'` The public tester currently uses `AI_PROVIDER=mock`."
- **Where to show it**: `apps/api/src/modules/ai/ask-match.service.ts` + `tests/integration/ai.spec.ts`.

### Q3: "What breaks first at 100,000 concurrent fans, and how do you scale it?"
- **30-second answer**:
  > "100,000 fans don't mean 100,000 DB queries/sec because live balls are pushed from memory. What breaks first is a single WebSocket node's open-socket/event-loop capacity and outbound network bandwidth: `100,000 / 3s × 1 KB ≈ 33,333 frames/sec ≈ 267 Mbps` before protocol overhead and chat. Second is a reconnect thundering herd hitting PostgreSQL if an ISP drops. We solve this by horizontally scaling stateless WS instances behind Nginx with Redis Pub/Sub (already working in our `scale` Docker profile), pre-serializing JSON once per broadcast, caching hot ball logs in Redis ZSETs with PostgreSQL fallback, and caching `/ask` answers by `(matchId, intent, lastSeq)`."
- **Where to show it**: `docs/02-system-design.md` Section 7 + live 2-instance Docker Compose (`api-1` & `api-2`) Redis Pub/Sub test.

---

## Part B: Tough Judge Curveball Questions

### Q4: "Why Native WebSockets (`ws`) instead of Socket.IO?"
> "The contract requires `WS /ws?matchId=demo&since=125`. Socket.IO uses a custom handshake and framing protocol that breaks raw WebSocket clients and `k6/ws`. Native `ws` via `@nestjs/platform-ws` is 100% standards-compliant, lighter on memory/bandwidth, and lets us implement the exact subscribe-buffer-replay-drain state machine explicitly."

### Q5: "Redis Pub/Sub isn't durable — what if Redis drops or an API instance reconnects?"
> "Exactly — we never treat Redis Pub/Sub as the source of truth. PostgreSQL + the transactional outbox is our durable source of truth. If an API instance's Redis subscriber disconnects and reconnects, it closes affected local sockets with code `1012 Service Restart`, which triggers client exponential-backoff reconnect with `?since=<lastProcessedSeq>` so PostgreSQL replay heals any missed deliveries with zero data loss."

### Q6: "Why didn't you use Kafka or microservices?"
> "For a modular monolith with a dedicated worker process, PostgreSQL transactional outbox + `LISTEN/NOTIFY` + Redis Pub/Sub gives us strict per-match ordering, zero dual-writes, and `< 50ms` fan-out without Kafka's operational complexity. Because event publishing is already decoupled behind the outbox, swapping Redis Pub/Sub for Kafka/NATS at 100k+ fans is a localized infrastructure change."

### Q7: "What if a malicious user sends `role: 'admin'` during signup?"
> "Our Zod signup schema strips unknown fields and `AuthService.signup()` unconditionally hardcodes `Role.FAN`. Admin accounts can only be provisioned via trusted DB seed/migrations, and `POST /api/matches/:id/simulate` is enforced server-side by `JwtAuthGuard` + `RolesGuard(@Roles(Role.ADMIN))` — verified in `tests/integration/auth.spec.ts`."

### Q8: "What if two worker containers start at the same time — won't you get duplicate balls?"
> "No. `SimulatorCoordinator` acquires a PostgreSQL session advisory lock (`pg_try_advisory_lock`) per match, and even at the schema level `UNIQUE(match_id, seq)` + `SELECT ... FOR UPDATE` on `matches` prevents duplicate sequence allocation."

### Q9: "What happens if Groq goes down or takes 10 seconds during the match?"
> "Live scoring and WebSocket broadcasts are completely unaffected because commentary runs asynchronously in `apps/worker` with 3 retries and a deterministic rule-based fallback. For fan chat, we intentionally **fail closed** (HTTP `503`, nothing persisted or broadcast) after a `2500ms` timeout so abusive content can never bypass moderation during an outage."

### Q10: "What if an over ends early because the 10th wicket falls on ball 3 — what happens to predictions?"
> "Predictions lock on the **first recorded delivery** of that over (even a wide or no-ball). When the innings ends mid-over, `PredictionScorer` scores all predictions for that over immediately using the actual runs scored up to that final delivery, idempotently via `ON CONFLICT (prediction_id) DO NOTHING`."

### Q11: "How did you prove the 50-client `< 1 second` requirement?"
> "We wrote a `k6` load test (`tests/load/ws-50-clients.js`) that opens 50 real WebSocket connections simultaneously, measures `Date.now() - Date.parse(event.timestamp)` on the **receiving clients** (not just server publish time), disconnects 10 clients mid-match to verify `?since=` replay, and enforces `p99 < 1000ms`, `sequence_gaps == 0`, and `replay_missing_events == 0`."

### Q12: "Can a judge watch the live demo in a private window without signing in?"
> "Yes. The Match Centre hydrates from public REST (`GET /api/matches/demo/state` and `/balls`). Signed-in fans then use JWT WebSockets for zero-gap replay. Guests stay read-only for predictions, chat send, and Ask. Locally, guests poll REST every 2.5s so the score keeps moving."

### Q13: "Why does the live tester use mock AI instead of Groq?"
> "CI and the public Railway tester set `AI_PROVIDER=mock` so commentary, Ask, and moderation stay deterministic and no Groq key is committed. The same `AiProvider` interface can switch to Groq with `GROQ_API_KEY` when a live model is required."

### Q14: "How does Forgot Password work?"
> "The login page calls `POST /api/auth/forgot-password`, which always returns the same message. If the account exists, a 6-digit code is hashed into Redis for 15 minutes. Local development shows `devResetCode` on the page. Production withholds that code and does not send email yet, so testers use the seeded passwords."
