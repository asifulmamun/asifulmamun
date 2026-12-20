# T-002: Stop tracking tsconfig.tsbuildinfo

- Status: todo
- Priority: Low
- Source: [project-analysis.md](../project-analysis.md)

## Goal
Stop tracking tsconfig.tsbuildinfo.

## Context
Generated file is tracked in git.

## Steps
1. Add `*.tsbuildinfo` to `frontend/.gitignore`.
2. Owner runs `git rm --cached frontend/tsconfig.tsbuildinfo`.

## Acceptance criteria
- File is untracked and ignored.

## Related files
- `frontend/.gitignore`, `frontend/tsconfig.tsbuildinfo`
