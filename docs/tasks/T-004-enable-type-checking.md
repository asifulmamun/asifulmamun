# T-004: Make type errors fail the build

- Status: todo
- Priority: Medium
- Source: [project-analysis.md](../project-analysis.md)

## Goal
Make type errors fail the build.

## Context
`typescript.ignoreBuildErrors: true` and `strict: false` hide errors.

## Steps
1. Run `pnpm exec tsc --noEmit` and list current errors.
2. Fix them; remove `ignoreBuildErrors`.
3. Consider `strict: true` in a follow-up.

## Acceptance criteria
- `pnpm build` fails on a deliberate type error.

## Related files
- `frontend/next.config.ts`, `frontend/tsconfig.json`
