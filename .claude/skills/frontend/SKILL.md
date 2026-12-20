---
name: frontend
description: Use when adding or editing pages, components, styling or data in frontend/ (Next.js App Router, static export).
---
# Frontend conventions

- Work from `frontend/`. Source in `src/`. App must stay buildable with `output: 'export'` — no runtime server features (no API routes, no `cookies()`, no on-demand revalidation).
- Routes: English in `src/app/(en)/<slug>/page.tsx`; other locales in `src/app/[lang]/<slug>/page.tsx` (copy an existing pair, e.g. `service`). Localized pages validate `isLocale(lang)`, export `generateStaticParams()` via `getLocalizedStaticParams()` and `generateMetadata()` via `createPageMetadata()`.
- Page UI in `src/components/pages/`; shared chrome in `src/components/global/`. Shared `<html>/<head>/<body>` only in `site-layout.tsx`.
- Copy and SEO in `src/data/<locale>/*.json`; never hard-code translatable text in components.
- Data fetching: none (static JSON). Only client fetches are the timezone lookups in `contact/schedule.tsx`.
- State: local `useState/useEffect` in client components (`'use client'`); theme/lang in `localStorage` (`navbar-theme`, `site-language`).
- Imports use `@/src/...`.
- Styling: Tailwind utility classes only, tokens from `globals.css`, always add `dark:` variants. See `design-system` skill.
- Do: reuse existing components; keep server components by default. Don't: add `/en` routes, hand-edit `out/`, duplicate layout markup, rename `/service`.
- Adding a page: follow "Add a page" in `frontend/ARCHITECTURE.md` (JSON for all locales, both route files, `locale-content.ts`, nav label, `sitemap.ts`).
