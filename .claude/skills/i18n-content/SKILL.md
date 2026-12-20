---
name: i18n-content
description: Use when editing page copy, SEO text, services/pricing data, footer/legal pages, or adding a language or page.
---
# Locale content (en / bn)

- Registry: `src/data/languages.ts` (`en` default unprefixed, `bn`). Content map: `src/data/locale-content.ts`. Common/header: `common-content.ts`. Footer: `footer-content.ts`, `footer-pages.ts`.
- Every JSON in `src/data/en/` must have a twin in `src/data/bn/` with the same keys, including `seo.title` and `seo.description`. Services: `src/data/services.json` (en) and `src/data/bn/services.json`.
- Business email setup lives in both service data files.
- Add a language / page: follow `frontend/README.md` "Add a language" and `frontend/ARCHITECTURE.md` "Add a page". New slugs must also go into `src/app/sitemap.ts`.
- HTML strings (`intro`, `name`, `description` on the home banner) are rendered with `dangerouslySetInnerHTML`: keep them trusted, minimal markup.
- Nav label "Pricing"/"প্রাইসিং" belongs to `common.json` only.
