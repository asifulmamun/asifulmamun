# T-007: Unify page slug lists

- Status: todo
- Priority: Low
- Source: [project-analysis.md](../project-analysis.md)

## Goal
Unify page slug lists.

## Context
`sitemap.ts` hard-codes 9 slugs; `locale-content.ts` knows 5 page keys; footer pages use `footer-pages.ts`.

## Steps
1. Define one exported slug list.
2. Derive sitemap from it.
3. Update ARCHITECTURE.md 'Add a page'.

## Acceptance criteria
- Adding a page needs one registry edit; sitemap unchanged.

## Related files
- `frontend/src/app/sitemap.ts`, `frontend/src/data/locale-content.ts`, `frontend/src/data/footer-pages.ts`
