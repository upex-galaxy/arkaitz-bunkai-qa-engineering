# Project Configuration

> Project: arkaitz-bunkai-qa-engineering (QA repo for the Bunkai app, Jira key BK)
> Generated: 2026-11-12 (project-discovery Phase 1, Project Connection)

Target repo surveyed READ-ONLY at branch `staging`. Its own docs (`.context/PRD`, `.context/SRS`, `.context/business`, ADRs) were used as input and verified against `supabase/migrations/` and code where cited.

## Repositories

| Repository | URL | Branch | Purpose |
|------------|-----|--------|---------|
| upex-bunkai-tms (app under test) | https://github.com/upex-galaxy/upex-bunkai-tms | staging (local checkout `../upex-bunkai-tms`) | Single Next.js app: UI and REST API (`app/api/v1`) in one repo |
| arkaitz-bunkai-qa-engineering (this repo) | n/a (local) | main | QA repo: KATA framework, Playwright, discovery context |

No separate backend or frontend repo: `backend_repo` and `frontend_repo` in `.agents/project.yaml` stay `null` on purpose (one monolith).

## Tech Stack

Single application (not a monorepo). Sources: `package.json`, `next.config.ts`, `tsconfig.json`, `vercel.json`.

### Frontend
- Framework: Next.js `^15` (App Router, `typedRoutes: true`, `reactStrictMode`), React `^19`
- Language: TypeScript `^5.9` (`strict: true`)
- Styling: Tailwind CSS `^3.4` + Radix UI primitives, `class-variance-authority`, `lucide-react`, `sonner` toasts, `cmdk` command palette
- State / data: React state and server components, `@tanstack/react-table`, `@dnd-kit` (reordering), `@monaco-editor/react`, `react-markdown`; Supabase Realtime for runs and chat (ADR-0010)

### Backend
- Framework: Next.js Route Handlers under `app/api/v1/*` (no separate service)
- Language: TypeScript, Zod `^4` + `@asteasolutions/zod-to-openapi` for the contract
- Data access: `@supabase/supabase-js` and `@supabase/ssr`; business rules mostly in Postgres RPC functions (migrations `supabase/migrations/*`), no ORM
- Integrations (from `package.json`): Stripe (billing), Resend (email), Jira Cloud (import and one-way bug sync)

### Database
- Type: PostgreSQL (Supabase)
- Provider: Supabase (123 forward migration files `0001`..`0124`, RLS on, SECURITY DEFINER RPCs)
- Access: `dbhub` MCP via `dbhub.toml` (DB MCP name per environment is not recorded in `.agents/project.yaml`, see gaps); connection values live in `.env` under the key NAMES `POSTGRES_URL`, `POSTGRES_URL_NON_POOLING`, `SUPABASE_SECRET_KEY` (see `.env.example`)

### Infrastructure
- Cloud: Vercel (`vercel.json` declares two crons: `/api/v1/admin/send-digest` daily 08:00 and `/api/v1/admin/storage-cleanup` daily 03:00)
- CI/CD: no `.github/workflows/` in the app repo; only local Husky hooks (`pre-commit` lint-staged + framework gates, `commit-msg`, `pre-push`) and Vercel Git deploys (assumed, see gaps)
- Monitoring: none found in `package.json` (no Sentry/PostHog dependency)

### Auth model (from ADRs, not re-verified in code)
- Supabase Auth: password + email OTP (ADR-0007), OAuth with CSRF state (ADR-0008)
- Machine access: Personal Access Tokens with scopes `atc:read`, `atc:write`, `run:execute`, `workspace:admin` (ADR-0001, ADR-0005, ADR-0006); PATs act as the issuing member

### API contract source
- OpenAPI 3 spec at `api/openapi.json` in the app repo, GENERATED from Zod route definitions (`app/api/v1/**/route.openapi.ts`) by `bun run openapi:gen`, drift-checked by `bun run openapi:check`; TS types in `api/openapi-types.ts`. The hand-written `.context/SRS/api-contracts.yaml` also exists and may lag the generated one (gap). The `openapi` MCP server failed to connect this session.

## Environments

| Environment | URL | Purpose | Access |
|-------------|-----|---------|--------|
| Local | http://localhost:3000 | Dev | Direct (`next dev`) |
| Staging | https://staging-upexbunkai.vercel.app | Pre-prod testing (default test env, `testing.default_env`) | Login with a test account; credentials only by `.env` key name (key NAMES `QA_E2E_USER_EMAIL` and `QA_E2E_USER_PASSWORD` in the app's `.env.example`; values never read) |

`webapp_domain` is `upexbunkai.vercel.app` (production host); production `web_url` is `null` in `.agents/project.yaml` and out of scope for this discovery.

## Tools and Access

- Issue tracker: Jira Cloud at https://upexgalaxy74.atlassian.net, resolved via [ISSUE_TRACKER_TOOL] (`acli`); `issue_tracker` and `issue_tracker_cli` are still `null` in `.agents/project.yaml`
- Project key: BK
- Test management: `testing.tms_cli` is `null` (Xray vs Jira-native not decided in config), see gaps
- Database: resolved via [DB_TOOL] (`dbhub`); MCP failed to connect in this session
- Docs: in-repo `.context/` of the app (`PRD`, `SRS`, `business`, `ADR`); no Confluence found

## Access Checklist

- [x] Repository read access (app repo cloned locally, read-only)
- [ ] Database access (MCP `dbhub` CONNECTION_CLOSED this session; schema read from migration files instead)
- [ ] Issue tracker access (not exercised in Phase 1; Jira catalogs committed in the QA repo)
- [ ] Staging environment reachable (not probed in Phase 1)
- [ ] CI/CD visibility (no workflows; Vercel dashboard access unknown)

## Discovery Gaps

- [ ] `.agents/project.yaml` leaves `issue_tracker`, `issue_tracker_cli`, `tms_cli`, `db_type`, `frontend_*`, `backend_*` and every `api_url` / `db_mcp` / `api_mcp` as `null`. Owner: human (QA lead). Suggested: db_type PostgreSQL, api_url = staging web_url + `/api/v1`.
- [ ] MCP servers `dbhub`, `openapi`, `slack-aurora` failed to connect (CONNECTION_CLOSED); live DB and contract checks are pending a restart with env loaded.
- [ ] Whether Vercel deploys run per push on `staging`/`main` and which branch maps to https://staging-upexbunkai.vercel.app: not recorded in the repo.
- [ ] Production URL and whether production is in QA scope.
- [ ] Hand-written `.context/SRS/api-contracts.yaml` versus generated `api/openapi.json`: which is authoritative for QA (generated is assumed).
- [ ] Monitoring and error tracking: none found in code; confirm with the team.
- [ ] Authentication flows in code (Google OAuth provider, OTP delivery) taken from ADRs only.
- [ ] Which test accounts and roles exist on staging (key names only; ask the human to confirm `.env` has them, never paste values).
