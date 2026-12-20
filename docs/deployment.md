# Deployment

## Build output

`cd frontend && pnpm build` → static site in `frontend/out/` (`output: 'export'`, unoptimized images).
No Node server is needed in production.

## Branches (remote `origin`)

| Branch | Content |
| --- | --- |
| `dev` | active Next.js development line |
| `prod-frontend` | same commit as `dev` at analysis time (`588377f`); intended production branch per the workflow |
| `main` (default), `v1.0.0`, `v1.0.0-old` | legacy 2023 static HTML/jQuery site (`af8b4f0`) |

Which branch becomes `main` is the owner's decision (open task [T-009](tasks/T-009-promote-dev-to-main.md)).

## Cloudflare Pages

`.github/workflows/cloudflare-pages-ssg.yml` would build with Node 22 + pnpm 11 and publish `frontend/out`
with `cloudflare/pages-action@v1`, but every line is commented out, and it still names another project
(`usedfurniturebuyermadinah`) — see [T-003](tasks/T-003-fix-or-remove-deploy-workflow.md).
Secrets it expects: `NEXT_PUBLIC_BASE_URL`, `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` (GitHub environment `prod-frontend`).
The custom domain file is `frontend/public/CNAME` (`asifulmamun.info.bd`).

## Helper scripts (owner's, Windows batch)

- `00-git-push.bat`: `git add .`, commits "feat: update", pulls `dev`, rebases `main` onto `dev`, then `git push --all`.
- `01-git-deploy-cloudflare.bat`: checks out `prod`, `git reset --hard`, rebases onto `main`, `git push --all`.

Agents must not run these; they commit, reset and push.
