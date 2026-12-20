---
name: testing
description: Use to verify changes: type check, build, and (when added) lint/tests.
---
# Testing

- There is no test runner or linter yet (task T-006). Do not invent `pnpm test`/`pnpm lint`.
- Run from `frontend/`: `pnpm exec tsc --noEmit` always for code changes; `pnpm build` is the authoritative route/export check (run only when asked or when changing routes/data).
- Both need `node_modules`; if missing, tell the user to run `pnpm install` — do not install.
- Note `ignoreBuildErrors: true` means `pnpm build` will NOT catch type errors; rely on `tsc` (task T-004).
- For copy-only changes, also check en/bn JSON parity by reading both files.
- When tests are added, place them beside the code (`*.test.ts`) and cover pure functions first (`getLocalePath`, `getPageKey`, timezone maths).
- Report real results; if a check was not run, say so.
