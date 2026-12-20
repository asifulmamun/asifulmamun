---
name: design-system
description: Use when building or restyling UI so it only uses the site's existing tokens, patterns and components.
---
# Design system

Reference: `docs/design-system.md` (extracted from code). Summary:

- Tokens: `--color-base #20985c`, `--color-accent #e65a4f`, `--color-optional #f5f5f5` in `src/app/globals.css`; neutrals are Tailwind `slate-*`.
- Font: IBM Plex Sans (+ Bengali), mono IBM Plex Mono; headings `font-serif` (same family).
- Container `mx-auto max-w-6xl px-6 py-16 sm:py-24`; cards `rounded-[28px] border border-slate-200/80 bg-slate-50/70 dark:border-white/10`; pills/buttons `rounded-full`.
- Eyebrow: `text-xs font-semibold uppercase tracking-[0.28em] text-accent`.
- Every surface needs a `dark:` variant (dark = `data-theme="dark"`).
- Icons: `lucide-react` or `components/global/icons.tsx`.
- Don't introduce new colours, fonts or breakpoints; if a token is missing, add a task.
