# T-011: Review third-party IP lookups on the contact page

- Status: todo
- Priority: Low
- Source: [project-analysis.md](../project-analysis.md)

## Goal
Review third-party IP lookups on the contact page.

## Context
Visitor IP is sent to geojs.io and ipapi.co without notice.

## Steps
1. Decide: keep, mention in privacy policy, or use browser timezone only.
2. Update privacy-policy JSON in both locales if kept.

## Acceptance criteria
- Behaviour and privacy policy agree.

## Related files
- `frontend/src/components/pages/contact/schedule.tsx`, `frontend/src/data/*/footer-pages.json`
