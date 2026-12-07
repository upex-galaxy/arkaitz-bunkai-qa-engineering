---
id: project
title: 'Project-specific instructions'
load_when: 'anything specific to this project: its own conventions, guardrails, environments or vocabulary not covered by another section'
triggers: []
paths: []
---

# Project-specific instructions

> Project-owned overlay. The boilerplate delivers this file once and never overwrites it; every other file in this folder is synced from upstream. Write this project's own rules here, one heading per topic, instead of editing `AGENTS.md` or a synced section. Knowledge about the system under test belongs in a project context skill (`<aspect>-context`), not here.

Add `triggers:` regex sources to the frontmatter above when a rule here should be routed by keyword (the hook reads them), and keep every `NEVER` / `MUST` line reachable: cite `Rule #N`, binding: `/<skill>`, or enforced: `bun run <script>` (checked by `bun run instructions:check`).

## Project context skills

One row per skill this project authored: the `<aspect>-context` skills `project-context` mode `context-skill` creates, and any other skill the project added. The skill router in `agent-skills-and-mcps.md` is synced, so `bun sync` overwrites a row written there; this file is never overwritten. Add each skill's trigger phrases to `triggers:` above as regex sources too, so the hook routes this file when a prompt names them. `bun run instructions:check` fails a row whose `.agents/skills/<slug>/SKILL.md` does not exist.

| Skill | Trigger | Purpose |
|---|---|---|

## Project Assessment (Phase 1)

Assessment Date: 2026-11-12

Target: `upex-bunkai-tms` (branch `staging`), read-only survey. Evidence paths are relative to that repo.

### Testing Maturity: 2/4
- Current state: Moderate (unit and integration style tests, no E2E automation in the app repo)
- Test files: 429 (`*.test.*`: `lib` 260, `app` 61, `cli` 56, `components` 27, `scripts` 22)
- Frameworks: `bun test` with `@happy-dom/global-registrator` (`package.json` scripts `test`, `test:guarded`); no Playwright/Cypress config in the app
- Coverage: unknown (no coverage script or report found)

### Documentation State: Good
- README: yes (boilerplate-flavoured; it does not describe the Bunkai product, see `.context/business/`)
- API docs: yes (`api/openapi.json` generated from Zod, plus `.context/SRS/api-contracts.yaml`)
- Architecture: yes (`.context/SRS/architecture-specs.md`, about 50 ADRs in `.context/ADR/`)
- Setup guide: yes (`docs/setup/`, `INSTALLER.md`)

### Code Quality
- [x] ESLint: configured (`eslint.config.js`, `eslint.config.base.js`)
- [x] Prettier: configured (`.prettierrc`)
- [x] TypeScript: strict (`tsconfig.json`, `"strict": true`)
- [x] Pre-commit hooks: configured (`.husky/pre-commit` runs lint-staged and framework gates; `commit-msg`, `pre-push`)

### CI/CD Maturity: Basic
- No `.github/workflows/` and no CI test job. `vercel.json` declares two crons and Vercel deploys the app (deploy trigger assumed, not verified). Quality gates run only locally through Husky and `bun run repo:check`.

### Identified Risks

| Risk | Severity | Evidence (path only) | Mitigation |
|------|----------|----------------------|------------|
| No CI pipeline: 429 test files never run on push or PR | MEDIUM | `.github/` (absent), `.husky/pre-push` | Add a CI test job, or record who runs `bun test` before each deploy |
| No E2E automation in the app; UI and journeys covered only manually | MEDIUM | `app/` (no e2e dir, no Playwright config) | This QA repo owns E2E (`/test-automation` after ROI) |
| Security-critical logic sits in SECURITY DEFINER Postgres RPCs and RLS (about 123 migrations) | MEDIUM | `supabase/migrations/` | Prioritise auth, role and RLS cases in the MTP; verify through the DB MCP once it connects |
| Hardcoded-secret sweep: only fake test fixtures found, no real secret hit; no `.env` tracked (only `.env.schema`, `.env.core.schema`, `.env.example`) | LOW | `app/api/v1/billing/webhook/route.test.ts`, `lib/billing/checkout.test.ts` | None; keep sweep in release checks |
| `dbhub`, `openapi`, `slack-aurora` MCP servers failed to connect | MEDIUM | `.mcp.json` | Restart the session after confirming `.env` values by name |

No HIGH risks.

### Phase Prioritization

- Phase 1: Normal -- single app, rich in-repo docs to cross-check
- Phase 2: Extended -- logic lives in Postgres RPCs, RLS and PAT scopes, so architecture needs the schema read
- Phase 3: Normal -- infra is Vercel plus Supabase; no CI to document beyond local hooks
- Phase 4: Extended -- contract is generated OpenAPI, and the hand-written SRS may disagree

### Blockers
- [ ] DB, OpenAPI and Slack MCP servers did not connect: restart session after the human confirms `.env` values by name
- [ ] `.agents/project.yaml` has `issue_tracker`, `tms_cli` and `api_url` unset: human to decide
