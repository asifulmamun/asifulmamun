# T-009: Make dev the default/main line

- Status: todo
- Priority: High
- Source: [project-analysis.md](../project-analysis.md)

## Goal
Make dev the default/main line.

## Context
`main` (default) holds the legacy 2023 site; the active app lives on `dev`/`prod-frontend`. Owner decided legacy is `v1.0.0(-old)`.

## Steps
1. Owner merges or fast-forwards `dev` into `main` (agents do not push).
2. Optionally tag legacy as `v1.0.0` (exists) and delete `v1.0.0-old` duplicates.
3. Verify GitHub default branch and profile README render.

## Acceptance criteria
- `origin/main` contains the Next.js app and docs; legacy remains reachable via tag/branch.

## Related files
- git branches, `docs/deployment.md`
