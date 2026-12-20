---
name: run-local
description: Use when the user wants to run, preview or set up the site locally.
---
# Run locally (the user starts servers)

1. `cd frontend`
2. Optional env: copy `env.example` to `.env.local` (only `NEXT_PUBLIC_BASE_URL` is read by code; leave Cloudflare values empty locally).
3. User runs `pnpm install` (agents give the command, never run it), then `pnpm dev` — Next.js default http://localhost:3000. **Ask the user for the actual URL/port** if you need to verify anything.
4. Preview of the production export: `pnpm build && pnpm start` (serves `out/`).
5. Phone testing over LAN needs the PC's IP in `allowedDevOrigins` (`next.config.ts`).
6. Stale routes after adding files: user restarts `pnpm dev`.
Details: `frontend/README.md`, `docs/deployment.md`.
