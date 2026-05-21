# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static HTML/CSS/JavaScript landing page for a premium gym (Vortex Fitness). No build tools, framework, or backend — open `index.html` directly in a browser to run.

## Running the Project

No build step. Serve locally with any static server:

```
npx serve .
# or
python -m http.server 8080
```

## Architecture

Four files contain everything:

- [index.html](index.html) — Full page (~612 lines). Sections in order: nav, hero, brand strip, services, gallery, pricing, testimonials, CTA, footer.
- [css/styles.css](css/styles.css) — All styles. Starts with CSS custom properties (design tokens), then section-specific styles, then responsive overrides.
- [css/fonts.css](css/fonts.css) — Self-hosted `@font-face` declarations for Bebas Neue and DM Sans, pointing to woff2 files in `assets/fonts/`.
- [js/main.js](js/main.js) — All JavaScript (~62 lines). Loaded as an external script at the bottom of `index.html`.

External CDN dependencies (loaded in `index.html`):
- **Swiper.js** (cdn.jsdelivr.net) — Powers the testimonials carousel. Loaded with SRI integrity hashes.

Fonts are **self-hosted** in `assets/fonts/` (no Google Fonts network requests).

## Design Tokens

All colors, spacing, and typography are defined as CSS variables at the top of [css/styles.css](css/styles.css):

- `--color-primary` (#080a0c) — near-black background
- `--color-accent` (#ff5e14) — atomic orange, used for CTAs and highlights
- `--color-surface-*` — charcoal card/section backgrounds
- `--font-display` / `--font-body` — Bebas Neue / DM Sans
- `--radius-md` (12px) — standard border radius

## Key JavaScript Patterns

All JS is in [js/main.js](js/main.js):

1. **Nav scroll** — adds `.scrolled` class to `#navbar` after 60px scroll (passive listener)
2. **Mobile nav toggle** — hamburger menu toggled via inline styles on `.nav-links`
3. **Marquee duplication** — JS clones children of `#marquee` with `aria-hidden="true"` to enable a seamless CSS infinite scroll loop
4. **Scroll reveal** — `IntersectionObserver` adds `.visible` class to `.reveal` elements; CSS handles the transition. Threshold: 0.12, rootMargin: `0px 0px -40px 0px`. Unobserves after first trigger.
5. **Swiper init** — testimonials carousel with autoplay (5200ms), breakpoints: 640px → 2 slides, 1024px → 3 slides

## Responsive Breakpoints

Defined in [css/styles.css](css/styles.css):
- `768px` — primary mobile breakpoint (nav collapses, single-column layouts)
- `900px` — mid-size adjustments (pricing cards, gallery)
- `520px` / `600px` — small mobile tweaks

## Pricing Data

Three tiers hardcoded in HTML: Basic (€39/mo), Elite (€79/mo, `.featured`), Beast (€149/mo). The `.featured` class applies the accent-colored highlight treatment.

## Deployment

Three server configs ship with the project, all applying the same security headers (CSP, HSTS, X-Frame-Options, etc.):

- [vercel.json](vercel.json) — Vercel hosting
- [_headers](_headers) — Netlify hosting
- [.htaccess](.htaccess) — Apache hosting (also forces HTTPS redirect, disables directory listing, sets cache headers for static assets)

The CSP allows scripts only from `'self'` and `cdn.jsdelivr.net` (Swiper). If adding new external scripts or fonts, update all three config files.
