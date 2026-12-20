# Project analysis

Analysed branch: `dev` (commit `588377f`, same as `prod-frontend`). Date: 2026-12-20.
The `v1.0.0` / `v1.0.0-old` / `main` branches hold the legacy 2023 static site and are
out of scope except where noted. Nothing was built or installed (no `node_modules`).

## Stack summary

| Area | Detail | Source |
| --- | --- | --- |
| Framework | Next.js `^16.2.9`, App Router, `output: 'export'` | `frontend/package.json`, `frontend/next.config.ts` |
| UI | React `^19.0.1`, Tailwind CSS 4 (`@tailwindcss/postcss`), `lucide-react`, `motion` (dependency; no usage found in `src/`) | `frontend/package.json` |
| Language | TypeScript `~5.8.2`, `strict: false` | `frontend/tsconfig.json` |
| Package manager | pnpm `11.7.0` | `packageManager` field |
| Content | Per-locale JSON (`en`, `bn`) under `src/data/` | `frontend/src/data/` |
| Hosting | Cloudflare Pages (workflow commented out); domain via `public/CNAME` | `.github/workflows/cloudflare-pages-ssg.yml` |
| Backend / DB / API | none | — |
| Tests / lint | none configured (no test script, no eslint config) | `package.json` |

## Architecture overview

Single static front-end. English routes live in `src/app/(en)/` (unprefixed), other
locales in `src/app/[lang]/`. Both root layouts delegate to
`src/components/global/site-layout.tsx`. Page text and SEO come from locale JSON through
`src/data/locale-content.ts` and `createPageMetadata()`. The only runtime network calls
are client-side timezone lookups on the contact page. Full detail:
[architecture.md](architecture.md) and [`frontend/ARCHITECTURE.md`](../frontend/ARCHITECTURE.md).

## Strengths

- Clear single-source rules for content, SEO, theme and layout (`frontend/AGENTS.md`).
- Fully static output; no server runtime attack surface.
- Locale registry drives routes, hreflang, sitemap and selector.
- Dark mode and theme tokens are centralised (`globals.css`, `data-theme`).
- Existing agent docs (AGENTS/CLAUDE/Copilot/ARCHITECTURE) are consistent with the code.

## Problems and tech debt

| # | Problem | Evidence |
| --- | --- | --- |
| P1 | Type errors can never fail a build: `typescript.ignoreBuildErrors: true` together with `strict: false` | `frontend/next.config.ts`, `frontend/tsconfig.json` |
| P2 | `tsconfig.tsbuildinfo` (generated) is tracked in git | `git ls-files frontend/tsconfig.tsbuildinfo` |
| P3 | CI/CD workflow is 100 % commented out; its project name `usedfurniturebuyermadinah` is copied from another project; it sets the env var on the repo root, not `frontend/` | `.github/workflows/cloudflare-pages-ssg.yml` |
| P4 | `pnpm-workspace.yaml` contains placeholder values (`'@google/genai': set this to true or false`, `protobufjs: ...`) for packages that are not dependencies | `frontend/pnpm-workspace.yaml` |
| P5 | No automated tests, no lint, no CI type-check | `frontend/package.json` |
| P6 | `sitemap.ts` lists `privacy-policy`, `faq`, `terms`, `affiliate` but `PageKey`/`pageSlugs` in `locale-content.ts` only know five pages; footer pages use a separate data path (`footer-pages.ts`) — two registries to keep in sync | `frontend/src/app/sitemap.ts`, `frontend/src/data/locale-content.ts` |
| P7 | `public/` and `src/assets/images/` both hold images; logo/banner are imported from `src/assets` only | `frontend/src/components/global/header.tsx` |
| P8 | `allowedDevOrigins` hard-codes two LAN IPs; `ARCHITECTURE.md` names one of them | `frontend/next.config.ts` |
| P9 | `@/*` alias maps to `./*`, so imports read `@/src/...` (unusual but consistent) | `frontend/tsconfig.json` |
| P10 | `llms.txt` is hand-written, English-only and minimal | `frontend/src/app/llms.txt/route.ts` |
| P11 | `00-git-push.bat` runs `git add .`, commits "feat: update", rebases `main` on `dev`, and `git push --all`; `01-git-deploy-cloudflare.bat` does `git reset --hard` on `prod` (a branch that does not exist; remote has `prod-frontend`) | `00-git-push.bat`, `01-git-deploy-cloudflare.bat` |
| P12 | Root `AGENTS.md` said the repo has "two frontend implementations", but the legacy site exists only on other branches | `AGENTS.md` (fixed in this setup) |
| P13 | Root `README.md` was broken (dead image host, defunct Heroku stats service, hit counters, half commented-out template) | fixed in this setup |
| P14 | Unused/commented code: floating-skill entries in `banner.tsx`, `empty-page.tsx` | `frontend/src/components/pages/home/banner.tsx` |
| P15 | Page components are large with long inline Tailwind strings; `schedule.tsx` is 337 lines mixing timezone maths and UI | `frontend/src/components/pages/contact/schedule.tsx` |

## Missing tests

No unit, component or e2e tests exist. Highest-value candidates: timezone/availability
maths in `contact/schedule.tsx`, `getLocalePath`/`getPageKey`, locale JSON key parity
between `en` and `bn`, and a sitemap/hreflang snapshot.

## Security risks

| Sev | Risk | File / evidence |
| --- | --- | --- |
| **High** | `frontend/.env-local` (up to 92 lines) was committed in history (`466dbc5`, `5f97ce4`, `7f22743`, `273b74e`) and removed in `30cec06`. Contents were not inspected; treat any credentials in it as exposed. Old history is still on `origin` branches. | `git log --all -- frontend/.env-local` |
| Medium | `env.example` has empty `CLOUDFLARE_GLOBAL_API_KEY`/`CLOUDFLARE_API_TOKEN` slots, which invites putting a global API key into a frontend env file. Only `NEXT_PUBLIC_BASE_URL` is used by code. | `frontend/env.example` |
| Low | `frontend/.gitignore` now ignores `.env*` (verified for `.env-local`, `.env.local`), but the leak above happened before that rule. Root had no `.gitignore`; `.claude/settings.local.json` is now ignored. | `frontend/.gitignore`, `.gitignore` |
| Low | `dangerouslySetInnerHTML` on `content.intro/name/description` from trusted local JSON. Safe today; unsafe if content ever becomes user/remote controlled. | `frontend/src/components/pages/home/banner.tsx:35-42` |
| Low | Affiliate offers are hard-coded JSX with third-party affiliate links (`AffiliateOffer.html` type exists but is unused). | `frontend/src/components/pages/affiliate/affiliate-offers.tsx` |
| Low | Contact page sends the visitor's IP to third parties (`get.geojs.io`, `ipapi.co`) for timezone detection, no consent notice; ipapi.co is rate limited. | `frontend/src/components/pages/contact/schedule.tsx:90-110` |
| Low | Third-party fonts from `fonts.googleapis.com` (privacy/GDPR, no self-hosting). | `frontend/src/app/globals.css:1` |
| Info | Public phone, e-mail and AdSense publisher id are intentionally public (`public/ads.txt`, footer). | `frontend/public/ads.txt` |
| Info | No CORS, auth, SQL or mass-assignment surface (no backend). `APP_DEBUG`-style flags n/a. | — |

## Follow-up tasks

Tracked in [tasks/index.md](tasks/index.md) (T-001 … T-012).
