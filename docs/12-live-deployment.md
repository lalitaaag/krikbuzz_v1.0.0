# 12 — Live Tester Deployment (Vercel + Railway)

**Project**: Krikbuzz Live  
**Audience**: Operators deploying a public tester environment

Vercel hosts the Next.js frontend (`apps/web`). Railway hosts the always-on NestJS API (REST + native `WS /ws`), the background worker, PostgreSQL, and Redis. Vercel serverless cannot run the WebSocket server, worker timers, or Redis Pub/Sub.

```mermaid
flowchart LR
  Testers["Testers on HTTPS"] --> Vercel["Vercel: apps/web"]
  Vercel -->|"HTTPS REST"| Api["Railway API"]
  Vercel -->|"WSS /ws"| Api
  Api --> Pg["Railway PostgreSQL"]
  Api --> Redis["Railway Redis"]
  Worker["Railway Worker"] --> Pg
  Worker --> Redis
```

## 1. Required production code behavior

- API listen port: Railway injects `PORT`. `parseEnv()` maps `PORT` onto `API_PORT`.
- CORS: set `CORS_ORIGINS` to the exact Vercel production origin. Current tester origin: `https://krikbuzz-web-phi.vercel.app`. Keep credentialed CORS enabled.
- Session restore: `GET /api/auth/me` returns `{ user }` for a Bearer JWT so `/admin` and Match Centre survive a page reload.
- Frontend URLs: Vercel builds fail unless `NEXT_PUBLIC_API_URL` is `https://...` and `NEXT_PUBLIC_WS_URL` is `wss://...`.
- AI: tester environment uses `AI_PROVIDER=mock`.
- Demo: worker `AUTO_START_DEMO=true` starts the seeded `demo` match on boot.

## 2. Railway services

| Service | Source | Public | Notes |
| :--- | :--- | :--- | :--- |
| PostgreSQL | Railway plugin | No | Provides `DATABASE_URL` |
| Redis | Railway plugin | No | Provides `REDIS_URL` |
| `api` | `infrastructure/docker/api.Dockerfile` | Yes | Healthcheck `GET /api/health` |
| `worker` | `infrastructure/docker/worker.Dockerfile` | No | Simulator, outbox, commentary, scorer, summary |

### Railway API / Worker variables

| Variable | API | Worker | Value |
| :--- | :--- | :--- | :--- |
| `NODE_ENV` | Yes | Yes | `production` |
| `DATABASE_URL` | Yes | Yes | Railway Postgres plugin |
| `REDIS_URL` | Yes | Yes | Railway Redis plugin |
| `JWT_SECRET` | Yes | No | Newly generated, `>= 32` chars |
| `JWT_EXPIRES_IN` | Yes | No | `7d` |
| `CORS_ORIGINS` | Yes | No | `https://<vercel-production-domain>` |
| `INSTANCE_ID` | Yes | No | `api-1` |
| `AI_PROVIDER` | Yes | Yes | `mock` |
| `AUTO_START_DEMO` | No | Yes | `true` |
| `SIMULATOR_INTERVAL_MS` | No | Yes | `2000` |
| `SEED_ADMIN_EMAIL` | Yes | Yes | `admin@krikbuzz.live` |
| `SEED_ADMIN_PASSWORD` | Yes | Yes | `Admin@12345` |
| `EXPOSE_DEV_RESET_CODE` | Yes | No | `true` on the live tester (no email). Keep `false` when reset mail is available |

Do not commit real `JWT_SECRET`, database passwords, or Railway tokens.

## 3. Vercel project settings

| Setting | Value |
| :--- | :--- |
| Framework | Next.js |
| Root Directory | `apps/web` |
| Install Command | `cd ../.. && corepack enable && pnpm install --frozen-lockfile` |
| Build Command | `cd ../.. && pnpm --filter @krikbuzz/shared-types build && pnpm --filter @krikbuzz/api-contracts build && pnpm --filter @krikbuzz/web build` |
| Output | `.next` |
| Node.js | 20.x |

Enable **Include source files outside of the Root Directory** so the `apps/web` project can install and build the monorepo packages.

### Vercel variables

| Variable | Value |
| :--- | :--- |
| `NEXT_PUBLIC_API_URL` | `https://<railway-api-domain>` |
| `NEXT_PUBLIC_WS_URL` | `wss://<railway-api-domain>/ws` |

These values are inlined at build time. Set them before the production build.

## 4. Migrate and seed

After the API can reach Postgres:

```bash
pnpm prisma:migrate:deploy
pnpm db:seed
```

Seed is idempotent. It creates:

- Admin: `admin@krikbuzz.live` / `Admin@12345`
- Fan: `fan@krikbuzz.live` / `Fan@12345`
- India vs Australia XIs
- Match slug `demo`

## 5. Deploy sequence

1. Deploy Railway Postgres, Redis, API, and Worker.
2. Confirm `GET https://<railway-api>/api/health` returns `{ "status": "ok" }`.
3. Run migrate + seed.
4. Confirm the worker starts `demo`.
5. Deploy Vercel with production `NEXT_PUBLIC_*` URLs.
6. Set Railway `CORS_ORIGINS` to the Vercel production URL and redeploy API.

## 6. Current live tester URLs

- Web: `https://krikbuzz-web-phi.vercel.app`
- API: `https://api-production-3dfd1791.up.railway.app`
- Demo Match Centre: `https://krikbuzz-web-phi.vercel.app/matches/demo`
- Admin: `https://krikbuzz-web-phi.vercel.app/admin`

## 7. Tester smoke checklist

- Vercel `/` lists fixtures, including `demo`
- Railway `/api/health` is `ok` with `database: up` and `redis: up`
- Fan login, open `/matches/demo`, confirm live score and ball feed over WSS
- Reconnect still replays from `lastProcessedSeq`
- Admin login can start/stop simulation at `/admin`
- Live tester password-reset returns `devResetCode` when `EXPOSE_DEV_RESET_CODE=true`, because this environment has no email delivery

## 8. Out of scope

- Multi-instance API / Nginx
- Groq live commentary
- Custom domains
- Email delivery for forgot-password
