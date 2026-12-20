---
name: project-safety
description: Use before any change in this repo, and whenever a command touches git, installs, servers, secrets or generated folders.
---
# Project safety

## Hard rules
1. Never run `git commit`, `git push`, `git reset --hard`, or the `.bat` scripts. The owner manages git (root `AGENTS.md`). Print a commit message instead (see `commit` skill).
2. Never start `pnpm dev`, `pnpm start` or any watcher/background process. Ask the user for the URL/port.
3. Never install packages (`pnpm add/install`). Give the exact command; the user runs it.
4. Allowed: `pnpm exec tsc --noEmit`, `pnpm build` (only when asked), read-only git commands.
5. Do not read `.env*` values into replies or commit credentials; use `frontend/env.example` as reference.
6. Edit `frontend/src/`, never `frontend/out/` or `frontend/.next/`.
7. Record bugs as tasks in `docs/tasks/`; do not fix unrelated issues.
8. All agent config stays at the repo root (`AGENTS.md`, `CLAUDE.md`, `.claude/`, `docs/`); `frontend/AGENTS.md` is the existing frontend addendum.
9. Keep `/service` page identity; "Pricing" is only the nav label.
10. Root `README.md` is the public GitHub profile — keep it short, no app docs.

## Pre-change checklist
- Confirm the branch (`dev` is active; `main`/`v1.0.0*` are legacy until T-009).
- Read `frontend/AGENTS.md`; read `frontend/ARCHITECTURE.md` for routes/i18n/SEO/theme/layout changes.
- Both `en` and `bn` data updated together.
- Docs updated if architecture changed.
