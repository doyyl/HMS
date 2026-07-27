# AGENTS.md

## Cursor Cloud specific instructions

Hotel Management System (HMS): npm-workspaces monorepo — `server` (Express + TypeScript API) and `web` (React + Vite SPA), backed by PostgreSQL. Standard commands live in `README.md` and the root/`server`/`web` `package.json` scripts; only the non-obvious cloud caveats are below.

### Database (local Postgres instead of Supabase)
- Dev/seed run against a **local PostgreSQL 16** cluster (Supabase is only used in prod). It is installed but is **not auto-started** on a fresh VM — start it each session:
  - `sudo pg_ctlcluster 16 main start`
- Connection used by dev: DB `hms`, role `postgres` / password `postgres` on `127.0.0.1:5432`. `server/.env` (gitignored) holds `DATABASE_URL=postgres://postgres:postgres@127.0.0.1:5432/hms`. If `server/.env` is missing, recreate it from `server/.env.example` with that `DATABASE_URL` and any `JWT_SECRET` (≥16 chars).
- Seed once (idempotent; needs Postgres running): `npm run seed` — creates 20 rooms and users `manager/manager123`, `staff/staff123`.

### Run / test
- Dev stack: `npm run dev` (server on `:4000`, web on `:5173` proxying `/api`). Health: `GET http://localhost:4000/api/health`.
- Tests: `npm test` uses in-process PGlite — **no Postgres or `server/.env` required**. Playwright E2E (`cd web && npm run test:e2e`) needs the dev stack running + `npx playwright install` first.
- The server forces `TZ=Asia/Bangkok` via its npm scripts; pricing/time logic depends on it — don't override.
