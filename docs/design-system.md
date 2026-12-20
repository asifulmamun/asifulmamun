# Design system (extracted from existing code)

This is a copy of what exists, not a new design. Source: `frontend/src/app/globals.css`,
`frontend/src/components/**`.

## Colour tokens (`@theme` in `globals.css`)

| Token | Value | Tailwind use |
| --- | --- | --- |
| `--color-base` | `#20985c` (green) | `text-base`-style via `text-[color:var(--color-base)]`, `bg-base` |
| `--color-accent` | `#e65a4f` (coral red) | `text-accent`, `bg-accent`, `bg-accent/8`, `border-accent/20`, `selection:bg-accent` |
| `--color-optional` | `#f5f5f5` | optional light surface |

Neutral palette is Tailwind `slate-*`. Body: `bg-white text-slate-900` / dark `bg-slate-950 text-slate-100`
(`site-layout.tsx`). Secondary text `text-slate-600 dark:text-slate-300`; cards `border-slate-200/80 bg-slate-50/70`
/ dark `dark:border-white/10`. Browser `theme-color`: `#ffffff` light, `#020617` dark.

## Typography

Fonts (Google Fonts import, `globals.css`): IBM Plex Sans (+ IBM Plex Sans Bengali fallback), IBM Plex Mono.
`--font-serif`, `--font-sans`, `--font-noto-sans` all resolve to IBM Plex Sans; `--font-mono` to IBM Plex Mono.
Patterns: page title `font-serif text-5xl font-semibold sm:text-7xl`; section title `font-serif text-2xl|3xl|4xl font-semibold`;
eyebrow `text-xs font-semibold uppercase tracking-[0.28em] text-accent` (also `0.24em`, `0.22em`, `0.18em`);
body `text-sm|base leading-7|8`.

## Spacing, radius, shadow, width

- Page container: `mx-auto max-w-6xl px-6 py-16 sm:py-24` (also `max-w-5xl`, `max-w-4xl` for text pages).
- Radius: `rounded-full` (buttons/pills, most common), `rounded-[28px]`/`[24px]`/`[22px]` (cards), `rounded-2xl`, `rounded-3xl`.
- Shadows: `shadow-lg`, `shadow-xl`, `shadow-slate-900/5`.
- Motion: `.tech-float` (+ `-delay-1/2/3`) keyframe animation, disabled under `prefers-reduced-motion`.

## Breakpoints

Tailwind 4 defaults, mobile-first, used as `sm:` (most), `md:`, `lg:`. No custom breakpoints.

## Dark mode

`@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *))`. `header.tsx` sets
`document.documentElement.dataset.theme` (`light` default regardless of OS preference) and stores it in
`localStorage['navbar-theme']`. Every new surface needs matching `dark:` classes.

## Layout patterns

Shell: `SiteLayout` → `Header` (sticky) → page `<main>` → `Footer`. Page `<main>` is
`bg-white font-sans text-slate-900 dark:bg-slate-950 dark:text-slate-100`. Sections use grids such as
`grid grid-cols-1 gap-8 lg:grid-cols-2` (banner) and `grid gap-5 md:grid-cols-2` (cards). Full-width bands use
`border-y border-slate-200 bg-slate-50 px-6 py-16 dark:border-white/10 dark:bg-slate-900/40`.

## Components

| Component | Path | Props / notes |
| --- | --- | --- |
| `SiteLayout` | `components/global/site-layout.tsx` | `{ children, lang }`; owns `<html>/<head>/<body>`, insertion points for shared scripts |
| `Header` | `components/global/header.tsx` | no props; nav from `commonContent`, theme toggle (Sun/Moon), language select, mobile menu (Menu/X) |
| `Footer` | `components/global/footer.tsx` | `{ lang }`; contact, socials, footer page links from `footer-content` / `footer-pages` |
| `SocialIcon` | `components/global/icons.tsx` | `{ name }` (e.g. `linkedin`, `facebook`) inline SVG, `text-accent` |
| `InfoPage` | `components/pages/info-page.tsx` | `{ content: { title, intro, sections[] } }` text/legal pages |
| `EmptyPage` | `components/pages/empty-page.tsx` | `{ title }` placeholder |
| `HomePage`, `AboutPage`, `PortfolioPage`, `ServicePage`, `ContactPage`, `AffiliatePage` | `components/pages/*-page.tsx` | take `lang` or `content` from locale JSON |
| `Banner` | `components/pages/home/banner.tsx` | `{ content }`; floating chips use `.tech-float` |
| `ExperienceTimeline` | `components/pages/home/experience-timeline.tsx` | home timeline |
| `ConsultationTimeline` | `components/pages/shared/consultation-timeline.tsx` | `{ eyebrow, title, subtitle, items[{step,title,description}] }`; used on home and service |
| About sections | `components/pages/about/{profile-summary,skills,experience,education,portfolio}.tsx` | |
| Contact sections | `components/pages/contact/{contact-details,schedule}.tsx` | `schedule` = availability window + countdown |
| `AffiliateOffers` | `components/pages/affiliate/affiliate-offers.tsx` | hard-coded offer cards |

## Icons

`lucide-react` (e.g. `ArrowUpRight`, `Menu`, `Moon`, `Sun`, `X`, `Globe`, `Mail`, `ShoppingCart`) plus inline
SVGs in `icons.tsx` and the banner. Icon colour is usually `text-accent`, size `h-4 w-4` / `h-5 w-5`.

## Assets

`src/assets/images/` (`asifulmamun-logo.png`, `asifulmamun-al-mamun.png|jpg`) imported by components;
`src/app/icon.png` is the favicon; `public/` holds only `CNAME` and `ads.txt`.
