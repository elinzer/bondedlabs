# Site Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Rebuild bondedlabs.org in direction B ("Sunny & Rounded") with the new flat knot logo, new copy, and hidden repo docs.

**Architecture:** Static HTML and one stylesheet, served by GitHub Pages. Three pages share a header, a footer, and `css/style.css`. The logo is a standalone SVG file.

**Tech Stack:** HTML, CSS, SVG, and Google Fonts (Nunito). macOS `qlmanage` and `sips` are used to rasterize the PNG assets.

**Spec:** `docs/superpowers/specs/2026-12-05-site-redesign-design.md`

## Global Constraints
- No JavaScript and no build step.
- Colors: cream `#fff8f0`, charcoal `#2a2f38`, secondary text `#5d6270`, teal `#35a7c8`, coral `#f2734f`, dark coral (for small text) `#c4502c`, peach `#ffd9c2`, light teal `#c4e9f2`.
- Font: Nunito at weights 400, 600, 700, and 800.
- All copy must be verbatim from the spec's "Homepage content" section.
- Privacy and terms page text must not change.

## Review Focus
- **Narrow phones (360px wide):** no horizontal scrolling; cards and principles stack into one column; the nav collapses to the logo plus Contact.
- **Fonts fail to load:** the page stays readable using the system rounded or sans-serif fallback.
- **Dark-band links:** footer links stay legible on charcoal.
- **Relative paths:** privacy and terms use root-relative paths (`/css/...`, `/img/...`) so assets load from any page.
- **Old asset references:** nothing still points to `bondedlabs_transparent.png` or `favicon.ico`.

---

### Task 1: Logo, favicon, and social image assets
**Files:**
- Create: `img/logo-mark.svg` (the knot from the approved sketch, teal and charcoal, transparent background with the cutouts drawn using a mask so it works on any background)
- Create: `img/favicon.svg`, `img/favicon-32.png`, `img/apple-touch-icon.png` (180×180, on cream)
- Create: `img/og-image.png` (1200×630)
- Delete: `img/bondedlabs_transparent.png`, `img/favicon.ico`

- [ ] Write the SVGs, then rasterize the PNGs.
- [ ] Verify by viewing each PNG: the knot is clear, both crossings show over/under, and nothing is clipped.

### Task 2: Stylesheet and homepage
**Files:**
- Rewrite: `css/style.css`
- Rewrite: `index.html`

- [ ] Build sections 1–5 of the homepage exactly as described in the spec.
- [ ] Verify with a local server: the page returns 200, every heading and pill text from the spec is present, and screenshots at 1280px and 375px match the approved mockup with no overflow.

### Task 3: Legal pages, metadata, and housekeeping
**Files:**
- Modify: `privacy.html`, `terms.html` (new header and footer, new favicon links; body text unchanged)
- Create: `_config.yml` containing `exclude: [CLAUDE.md, README.md, docs]`
- Modify: `CLAUDE.md`

- [ ] Verify: `git diff` shows no changes to the legal text itself; a search for `bondedlabs_transparent|favicon.ico` finds nothing; all three pages load locally with their styling.
- [ ] Commit.
