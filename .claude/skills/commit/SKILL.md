---
name: commit
description: Use when work is finished and a commit message is needed. Produces the message only; never commits.
---
# Commit message (never run git commit/push)

The owner manages git (`AGENTS.md`). Print this and stop:

```
<type>: <short title>     (feat|fix|docs|chore|refactor|test)

- Target: <what this change aims for>
- Done: <list of what was done>
- Stuck: <incomplete/blocked and why, or "none">
- Tests: <what was run and the result>
```

Base it on `git status` / `git diff` (read-only). State honestly which checks were not run.
