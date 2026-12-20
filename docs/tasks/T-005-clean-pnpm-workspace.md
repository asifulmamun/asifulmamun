# T-005: Remove placeholder entries from pnpm-workspace.yaml

- Status: todo
- Priority: Low
- Source: [project-analysis.md](../project-analysis.md)

## Goal
Remove placeholder entries from pnpm-workspace.yaml.

## Context
File lists `@google/genai` and `protobufjs` with 'set this to true or false' placeholders; neither is a dependency.

## Steps
1. Remove unused entries, keep `sharp` if still needed.
2. Owner runs `pnpm install` to confirm.

## Acceptance criteria
- No placeholder text; install succeeds.

## Related files
- `frontend/pnpm-workspace.yaml`
