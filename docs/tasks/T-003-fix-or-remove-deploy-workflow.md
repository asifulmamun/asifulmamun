# T-003: Repair or remove the commented-out Cloudflare workflow

- Status: todo
- Priority: Medium
- Source: [project-analysis.md](../project-analysis.md)

## Goal
Repair or remove the commented-out Cloudflare workflow.

## Context
Workflow is fully commented, names project `usedfurniturebuyermadinah`, writes `.env.production` at repo root instead of `frontend/`.

## Steps
1. Confirm real Cloudflare Pages project name and branch (`prod-frontend`).
2. Uncomment, fix project name and env file location, add a `tsc`/build step.
3. Or delete the file and document manual deploys in docs/deployment.md.

## Acceptance criteria
- Pushing the production branch builds and deploys, or the file is gone and docs say so.

## Related files
- .github/workflows/cloudflare-pages-ssg.yml, docs/deployment.md
