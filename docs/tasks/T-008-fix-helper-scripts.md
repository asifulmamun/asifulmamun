# T-008: Fix branch names in the git helper scripts

- Status: todo
- Priority: Low
- Source: [project-analysis.md](../project-analysis.md)

## Goal
Fix branch names in the git helper scripts.

## Context
`01-git-deploy-cloudflare.bat` uses branch `prod`; remote has `prod-frontend`. `00-git-push.bat` uses `git add .` and `git push --all`.

## Steps
1. Owner confirms the intended branch flow.
2. Update names; avoid `reset --hard` and `push --all` if possible.

## Acceptance criteria
- Scripts match real branches.

## Related files
- `00-git-push.bat`, `01-git-deploy-cloudflare.bat`
