# asifulmamun.info.bd — personal portfolio site

Bilingual (English / Bengali) static portfolio and services site for Asiful Mamun,
built with Next.js (App Router, static export), React, TypeScript and Tailwind CSS 4.

> **Scope:** Local setup, project facts and a quick locale-add checklist. Agent rules:
> [`AGENTS.md`](AGENTS.md). Detailed architecture: [`ARCHITECTURE.md`](ARCHITECTURE.md).
> Repo-wide docs: [`../docs/index.md`](../docs/index.md).

## Project details

| | |
| --- | --- |
| Owner / author | Asiful Mamun (git author `asifulmamun`) |
| Live site | <https://asifulmamun.info.bd> |
| Repository | `asifulmamun/asifulmamun` (also the GitHub profile repo; root `README.md` is the public profile) |
| History | Static HTML/jQuery site first committed 2023-09-14 (branches `v1.0.0`, `v1.0.0-old`); rewritten as Next.js in the `dev` line (rewrite commit `30cec06`, active Nov 2026) |
| Stack | Next.js `^16.2.9`, React `^19.0.1`, TypeScript `~5.8.2`, Tailwind CSS 4, `lucide-react`, `motion` |
| Package manager | pnpm (`packageManager` field in `package.json`) |
| Output | Static export (`output: 'export'`) into `out/` |
| Deployment | Cloudflare Pages (workflow in `.github/workflows/cloudflare-pages-ssg.yml` is currently fully commented out) |

## Repository layout

This is a single-app repository (not a multi-package monorepo):

```text
.                 profile README, agent files, docs/, .claude/skills/
├── frontend/     the Next.js app (this folder) — all app commands run here
├── docs/         analysis, architecture, design system, tasks, logs
└── .github/      Copilot instructions + (disabled) Cloudflare workflow
```

## Open and run locally

**Prerequisites:** Node.js (the commented CI workflow uses Node 22) and pnpm.

```bash
cd frontend
cp env.example .env.local     # optional; NEXT_PUBLIC_BASE_URL defaults to the production origin
pnpm install
pnpm dev                      # development server (Next.js default http://localhost:3000)
```

Other commands (from `frontend/`):

```bash
pnpm exec tsc --noEmit        # type check
pnpm build                    # static export into out/ (authoritative route check)
pnpm start                    # serves out/ via `npx serve@latest out`
```

Never put real Cloudflare credentials in `env.example` or commit `.env*` files.

## Add a language

English uses the unprefixed routes (`/`, `/about`); other languages use a locale
prefix (for example, `/bn` and `/bn/about`). To add a locale:

1. Copy `src/data/en` to a new folder such as `src/data/fr` and translate the
   same JSON files (`common`, `home`, `about`, `portfolio`, `service`, `contact`,
   `affiliate`, `footer`, `footer-pages`), including each page's `seo.title` and
   `seo.description`.
2. Add the locale code, display label, HTML language, and Open Graph locale to
   `src/data/languages.ts`.
3. Register the new JSON imports in `src/data/common-content.ts` and
   `src/data/locale-content.ts` (and the footer data files).
4. Run `pnpm build`.

The language selector, static routes, page content, SEO metadata, canonical and
alternate-language links, and sitemap are generated from these registries. The
selector remembers the choice in `localStorage`; opening an English route later
redirects to its equivalent in the saved language.
