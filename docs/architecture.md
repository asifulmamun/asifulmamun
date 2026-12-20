# Architecture

Summary only. The detailed, maintained reference is
[`../frontend/ARCHITECTURE.md`](../frontend/ARCHITECTURE.md); update that file first when behaviour changes.

## Components and directories

```text
/                               GitHub profile repo (asifulmamun/asifulmamun)
├── README.md                   public profile README — keep it short and clean
├── AGENTS.md / CLAUDE.md       agent entry points (CLAUDE imports AGENTS)
├── .github/                    copilot-instructions.md, cloudflare-pages-ssg.yml (commented out)
├── .claude/skills/             project skills
├── docs/                       this documentation, tasks/, log/
├── 00-git-push.bat, 01-git-deploy-cloudflare.bat   owner's git helper scripts (inspect before running)
└── frontend/                   the only application (Next.js, static export)
    ├── src/app/(en)/           English routes, no URL prefix (route group)
    ├── src/app/[lang]/         non-default locale routes (currently /bn)
    ├── src/app/{sitemap,robots}.ts, llms.txt/route.ts, icon.png, globals.css
    ├── src/components/global/  header, footer, icons, site-layout
    ├── src/components/pages/   page components (+ about/, contact/, home/, affiliate/, shared/)
    ├── src/data/               languages.ts, locale-content.ts, common/footer registries,
    │                           site-metadata.ts, services.json, en/*.json, bn/*.json
    ├── src/assets/images/      logo and banner imported by components
    └── public/                 CNAME, ads.txt
```

Routes (English / Bengali): `/`, `/about`, `/portfolio`, `/service` (nav label "Pricing"),
`/contact`, `/affiliate`, `/faq`, `/terms`, `/privacy-policy`, each also under `/bn/…`.

## Request / data flow

1. `pnpm build` runs Next.js with `output: 'export'`; every route is pre-rendered to `frontend/out/`.
2. `(en)/layout.tsx` and `[lang]/layout.tsx` export metadata and render `SiteLayout` with the right `html lang`.
3. A route file validates the locale (`isLocale`, `notFound()`), exports `generateStaticParams()`
   (`getLocalizedStaticParams()`) and `generateMetadata()` (`createPageMetadata(locale, page)`), and renders a page component.
4. The page component reads text from `localeContent[locale][page]` (JSON). No database or API.
5. In the browser: `header.tsx` handles theme (`localStorage: navbar-theme`, `data-theme` on `<html>`)
   and language (`localStorage: site-language`, redirect from English route to the saved locale).
   `contact/schedule.tsx` calls `get.geojs.io` then `ipapi.co` to detect the visitor timezone, falling back to the browser's.

## Environments

| Env | How | Notes |
| --- | --- | --- |
| Local | `cd frontend && pnpm dev` | started by the user, never by an agent |
| Static preview | `pnpm build && pnpm start` | serves `out/` |
| Production | Cloudflare Pages, domain `asifulmamun.info.bd` | branch `prod-frontend`; automation currently disabled — see [deployment.md](deployment.md) |

Only environment variable used by code: `NEXT_PUBLIC_BASE_URL` (`frontend/src/data/site-metadata.ts`).
