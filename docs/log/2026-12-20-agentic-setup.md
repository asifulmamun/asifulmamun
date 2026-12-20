# 2026-12-20 — Agentic setup

## What was done
- Inventoried the repo; discovered the checkout was on legacy `v1.0.0-old` and switched to `dev` (owner confirmed `dev` is the active line, `v1.0.0*` is legacy).
- Wrote `docs/` (analysis, architecture, design system, deployment), tasks T-001…T-012 from the analysis, this log.
- Created `.claude/skills/` (project-safety, frontend, design-system, i18n-content, run-local, testing, task-log-manage, commit).
- Updated `AGENTS.md` (head index, removed the incorrect "two implementations" claim) and `CLAUDE.md` (imports `@AGENTS.md`).
- Rewrote root `README.md` as a clean GitHub profile README; moved project/run details into `frontend/README.md`.
- Added root `.gitignore` (`.claude/settings.local.json`).

## Files changed
`README.md`, `AGENTS.md`, `CLAUDE.md`, `.gitignore`, `frontend/README.md`, `docs/**`, `.claude/skills/**`.

## Result
Docs and skills ready. No application code touched. Type check/build not run: `frontend/node_modules` is absent and installing is not allowed in this workflow.

## Open issues
See [tasks/index.md](../tasks/index.md). Most important: T-001 (leaked `.env-local` in history), T-009 (promote `dev` to `main`).
