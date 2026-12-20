# T-010: Remove unused dependency and dead code

- Status: todo
- Priority: Low
- Source: [project-analysis.md](../project-analysis.md)

## Goal
Remove unused dependency and dead code.

## Context
`motion` is a dependency but not imported; `banner.tsx` has commented chips; `empty-page.tsx` may be unused.

## Steps
1. Grep to confirm usage.
2. Owner runs `pnpm remove motion` if unused.
3. Delete dead code.

## Acceptance criteria
- No unused deps/exports; build passes.

## Related files
- `frontend/package.json`, `frontend/src/components/pages/home/banner.tsx`, `frontend/src/components/pages/empty-page.tsx`
