# T-001: Audit and rotate anything exposed by the committed .env-local

- Status: todo
- Priority: High
- Source: [project-analysis.md](../project-analysis.md)

## Goal
Audit and rotate anything exposed by the committed .env-local.

## Context
`frontend/.env-local` was committed in history (466dbc5, 5f97ce4, 7f22743, 273b74e) and deleted in 30cec06; origin branches still contain it.

## Steps
1. Owner opens the old file in history locally (agents must not print values).
2. Rotate every real credential found (Cloudflare token/key, any API keys).
3. Decide whether to rewrite history (`git filter-repo`) — destructive, owner only.

## Acceptance criteria
- No live credential from that file remains valid.

## Related files
- `frontend/.env-local` (history), `frontend/env.example`
