# Bonded Labs Website

## Overview
Marketing/landing site for Bonded Labs LLC, an independent product studio. Hosted on GitHub Pages with custom domain `bondedlabs.org`.

Audiences: payment-processor / app-store business verification, and potential investors. Not a "hire me" page.

## Brand
- Stays a brand: no founder name, photo, or bio.
- Thesis: software people actually want, built to bring people together. "Bonded" + the knot are the story.
- Tone: warm and human, deliberately not AI-forward.
- Look: "Sunny & Rounded" — Nunito (Google Fonts), cream background, rounded cards, soft peach/sky blobs in the hero.
- Colors live as CSS custom properties at the top of `css/style.css`. Logo is teal `#35a7c8` + charcoal `#2a2f38` only; coral `#f2734f` is a site accent (use `#c4502c` for small coral text, for contrast).
- Logo: flat knot (two hooked ropes) in `img/logo-mark.svg`, paired with a live-text "bonded labs" wordmark. It's a placeholder-quality mark meant to be refined by a designer later; swapping it is a one-file change.
- Avoid in copy: "no ads" promises (owner explicitly removed it).

## Tech Stack
- Plain HTML + CSS, no build step, no JavaScript
- Hosted via GitHub Pages (deploy from `main` branch, root)
- `_config.yml` excludes `CLAUDE.md`, `README.md`, and `docs/` from the published site
- Custom domain configured via `CNAME` file + Namecheap DNS
- SSL via GitHub/Let's Encrypt

## Structure
- `index.html` — homepage: hero, products, "What we believe", footer
- `privacy.html`, `terms.html` — legal pages, sharing the homepage header/footer
- `css/style.css` — single stylesheet
- `img/` — `logo-mark.svg`, `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `og-image.png` (1200×630 social preview)
- `docs/superpowers/` — design spec and build plan for the 2026-12 redesign

## Key Details
- Contact email: `support@bondedlabs.org`
- Current projects: wHub (WNBA fantasy app, "w" pronounced "dub"; launching spring 2027), Honore HQ (home management app; coming late 2027)
- Refund policy defers to individual product sites
- All asset paths are root-relative (`/css/...`, `/img/...`)
- PNG assets were rendered from SVG/HTML with headless Chrome; regenerate them if the logo changes
