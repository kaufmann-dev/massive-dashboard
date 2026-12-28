# Massive Dashboard

[Quick Start](#quick-start) · [Environment](#environment) · [Commands](#commands) · [Authentication Setup](#authentication-setup) · [Coolify Deployment](#coolify-deployment) · [Agent Instructions][agents]

Admin-only SvelteKit dashboard for Massive.com Stocks and Economy APIs, protected by confidential OpenID Connect authentication and PostgreSQL-backed sessions. Covers market status, movers, snapshots, tickers, SEC filings, fundamentals, corporate actions, news, and macro economy indicators.

## Quick Start

Requires Node `26.x`, `pnpm`, Podman (or another PostgreSQL 18 instance), a Massive.com API key, and a confidential OIDC client.

1. Install dependencies and create `.env` from `.env.example`:

   ```bash
   pnpm install
   cp .env.example .env
   ```

2. Fill in `.env` (see [Environment](#environment)), then start the local PostgreSQL container:

   ```bash
   podman run \
     --name massive-dashboard-postgres \
     --env-file .env \
     --publish 5438:5432 \
     --volume massive-dashboard-postgres-data:/var/lib/postgresql \
     --detach \
     postgres:18-alpine
   ```

3. Apply database migrations and start the development server:

   ```bash
   pnpm db:migrate
   pnpm dev
   ```

## Environment

All six variables below are required; there are no optional environment variables.

| Variable             | Required | Description                                           | Example                                                         |
| -------------------- | -------- | ----------------------------------------------------- | --------------------------------------------------------------- |
| `DATABASE_URL`       | Yes      | PostgreSQL connection string                          | `postgres://user:password@host:5432/db-name`                    |
| `MASSIVE_API_KEY`    | Yes      | Massive.com API key                                   | `your-massive-api-key`                                          |
| `ORIGIN`             | Yes      | Public HTTPS origin (`http://localhost:5173` locally) | `https://stocks.example.com`                                    |
| `OIDC_ISSUER`        | Yes      | OIDC issuer URL for provider discovery                | `https://identity.example.com/application/o/massive-dashboard/` |
| `OIDC_CLIENT_ID`     | Yes      | Confidential OIDC client identifier                   | `massive-dashboard`                                             |
| `OIDC_CLIENT_SECRET` | Yes      | Provider-issued OIDC client secret                    | `provider-issued-client-secret`                                 |

## Commands

| Command            | Purpose                                                            |
| ------------------ | ------------------------------------------------------------------ |
| `pnpm dev`         | Start the Vite development server                                  |
| `pnpm check`       | Compile Paraglide messages, sync SvelteKit, and run `svelte-check` |
| `pnpm lint`        | Run Prettier check and ESLint                                      |
| `pnpm format`      | Format files with Prettier                                         |
| `pnpm test`        | Run Vitest unit tests                                              |
| `pnpm build`       | Build the production Node server into `build/`                     |
| `pnpm preview`     | Preview the production build locally                               |
| `pnpm db:generate` | Generate Drizzle schema migrations                                 |
| `pnpm db:migrate`  | Apply Drizzle migrations                                           |
| `pnpm db:push`     | Push schema directly to PostgreSQL                                 |
| `pnpm db:studio`   | Open Drizzle Studio                                                |

## Authentication Setup

Massive Dashboard shows its own sign-in screen and initiates an OIDC Authorization Code flow with PKCE `S256` when the user continues.

| Setting                | Value                                                           |
| ---------------------- | --------------------------------------------------------------- |
| Public Client          | Off (confidential web client)                                   |
| Grant / PKCE           | Authorization Code with PKCE `S256`                             |
| Scope                  | `openid` only (no `offline_access` or refresh requests)         |
| Callback URL           | `<ORIGIN>/auth/callback`                                        |
| Logout Callback URL    | `<ORIGIN>/auth/logged-out`                                      |
| Auth env vars required | `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `ORIGIN` |
| Auth env vars optional | None                                                            |

- Provider discovery must advertise PKCE `S256` and `end_session_endpoint`. Back-channel logout is not implemented.
- Enforce administrator-only access in the OIDC provider's policy; do not replicate access rules with application claims.
- Access and refresh tokens are discarded after code exchange. PostgreSQL stores a hashed opaque session token and the raw ID token (used only as `id_token_hint` on logout).
- Sessions have a 24-hour sliding idle timeout (extended only by trusted same-origin pointer, keyboard, or click activity) and a fixed 7-day absolute lifetime.

## Coolify Deployment

- **Build Pack**: Railpack (`railpack.json` sets `node build`; `engines.node` and `packageManager` in `package.json` pin Node `26.x` and pnpm `12.31.0`). Do **not** set `RAILPACK_NODE_VERSION` in Coolify.
- **Base Directory**: `/` (leave install, build, start, and publish directories empty in Coolify).
- **Database**: Provision PostgreSQL separately and ensure it is reachable from the app container. The server startup hook runs Drizzle migrations automatically before handling requests (`pnpm db:migrate` is also idempotent).
- **Environment Variables**: Set all six required variables (`DATABASE_URL`, `MASSIVE_API_KEY`, `ORIGIN`, `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`) in Coolify; no optional variables exist. Keep `ORIGIN` available at build time so SvelteKit embeds it as `paths.origin` for CSRF checks.
- **Standalone Node**: Outside Coolify, build with `pnpm build` and run with `node build`.

[agents]: AGENTS.md
