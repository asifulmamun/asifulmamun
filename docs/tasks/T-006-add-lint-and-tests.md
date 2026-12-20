# T-006: Add ESLint and a minimal test suite

- Status: todo
- Priority: Medium
- Source: [project-analysis.md](../project-analysis.md)

## Goal
Add ESLint and a minimal test suite.

## Context
No lint, no tests, no CI check.

## Steps
1. Owner approves adding eslint/vitest (agents give the install command, do not install).
2. Test `getLocalePath`, `getPageKey`, en/bn JSON key parity, timezone maths in `schedule.tsx`.
3. Add `lint` and `test` scripts and document them in the testing skill.

## Acceptance criteria
- `pnpm lint` and `pnpm test` pass locally.

## Related files
- `frontend/package.json`, `frontend/src/data/`, `frontend/src/components/pages/contact/schedule.tsx`
