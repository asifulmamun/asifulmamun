---
name: task-log-manage
description: Use to create, update, finish or archive tasks and work logs under docs/tasks and docs/log.
---
# Tasks and logs

## Tasks
- Index: `docs/tasks/index.md` table: ID, title, status (`todo`/`doing`/`done`), priority, link.
- File per task: `docs/tasks/T-XXX-slug.md` with Goal, Context, Steps, Acceptance criteria, Related files. IDs increase monotonically (next free number).
- Set `doing` when you start, `done` only when acceptance criteria are met (and update both file and index).

## Logs
- Index: `docs/log/index.md` table (date, link, summary). File: `docs/log/YYYY-MM-DD-slug.md` with What was done, Files changed, Result, Open issues.
- Completed tasks are recorded in a log entry; link the task ID.
- Create a log after a meaningful work session, not for trivial edits.

## Archive
- More than 20 `done` tasks: move the oldest to `docs/tasks/archive/` with an `archive/index.md`, link it from `docs/tasks/index.md`. Same for `docs/log/archive/` when over 20 logs.
- New problems or risks found while working become tasks; don't fix them unasked.
