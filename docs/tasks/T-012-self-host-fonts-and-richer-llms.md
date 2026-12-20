# T-012: Self-host fonts and improve llms.txt

- Status: todo
- Priority: Low
- Source: [project-analysis.md](../project-analysis.md)

## Goal
Self-host fonts and improve llms.txt.

## Context
Fonts load from Google; `llms.txt` is a 3-line English stub.

## Steps
1. Use `next/font` or local files (owner installs packages).
2. Generate llms.txt from locale JSON or expand it manually.

## Acceptance criteria
- No runtime request to fonts.googleapis.com; llms.txt lists pages.

## Related files
- `frontend/src/app/globals.css`, `frontend/src/app/llms.txt/route.ts`
