# Bonded Labs site redesign

## Why
The site was first built to pass payment-processor and app-store business checks. It now also needs to work for potential investors: someone deciding whether to back the studio or its products. With no shipped products yet, the site has to carry the studio's identity and point of view, so early-stage products read as "in progress" rather than "empty."

## Identity
- Bonded Labs is an independent product studio. It stays a brand: no founder name, photo, or bio.
- The thesis: **software people actually want, built to bring people together.** "Bonded" and the knot are the story.
- Tone is warm and human, deliberately not AI-forward. This is a response to the industry trend.

## Goals
- Look polished and intentional to an investor on first view.
- Communicate the "bring people together" point of view clearly.
- Present wHub and Honore HQ honestly, with real timelines.
- Keep everything compliance reviewers need: legal entity name, contact email, privacy policy, terms, and products that match.

## Non-goals
- Not a "hire me" or services page.
- No per-product pages yet. Add them when wHub has real screens.
- No blog, CMS, or build step.

## Anti-goals
- Hype, AI buzzwords, or startup-landing-page clichés.
- Overpromising: no fake metrics, testimonials, or features that don't exist.

## Approach
Considered:
1. **Rebuild in place with plain HTML and CSS (chosen).** It matches the current stack, has no build step, stays on GitHub Pages, and needs nothing new to maintain.
2. **A site builder or framework** (Astro, Next.js, Framer, Squarespace). Rejected because it adds dependencies, a build step, or a monthly fee to a single-page site.
3. **Separate pages for each product.** Deferred because without screenshots those pages would be thin.

## Visual design (direction B, "Sunny & Rounded")
- **Font:** Nunito, from Google Fonts, in weights 400, 600, 700, and 800. Headings are 800 with slightly tight letter-spacing.
- **Colors:**
  - Background: cream `#fff8f0`, with white cards.
  - Text: charcoal `#2a2f38`. Secondary text: `#5d6270`.
  - Brand teal: `#35a7c8`.
  - Warm accent: coral `#f2734f` *(my call: kept from B for warmth; the logo itself is teal and charcoal only)*. Small coral text uses the darker `#c4502c` so it meets WCAG AA contrast.
- **Shapes:** large rounded corners (cards 24px, pills fully rounded) and soft colored shadows. In the hero, two soft blurred-edge circles (peach `#ffd9c2` and light teal `#c4e9f2`) sit behind the top right.
- **Logo:** the new flat knot. Two hooked ropes, teal and charcoal, each passing over once and under once. It is saved as `img/logo-mark.svg` and paired with a live-text wordmark, "bonded labs," set in lowercase Nunito 800. Swapping in a designer-refined logo later should only require replacing that file.
- **Favicon:** regenerated from the knot as `img/favicon.svg`, plus a PNG fallback and an Apple touch icon.
- **Old logo:** `img/bondedlabs_transparent.png` is deleted, along with the old `favicon.ico`, which is replaced.
- **Mobile:** the product cards stack into one column, the principles stack, and the nav collapses to just the logo plus a "Contact" link.

## Homepage content (`index.html`)
1. **Header:** the knot and "bonded labs" wordmark on the left. On the right: Products, What we believe, and Contact. Products and What we believe are anchor links; Contact is a `mailto:` link.
2. **Hero:**
   - Headline: "We make apps that bring people **together.**" (with "together." in coral)
   - Subhead: "Bonded Labs is an independent studio building things people actually want to use: for friends, fans, and families."
   - Button: "See what we're building ↓", which jumps to the Products section.
3. **Products:** the eyebrow "Products," the heading "What we're working on," and two cards. Each card has a colored letter tile, a status pill, a name, and a description.
   - **wHub** (coral tile, "W"), status "Launching spring 2027": "Fantasy basketball built for WNBA fans. Draft with your friends, follow your players all season, and keep the group chat lively."
   - **Honore HQ** (teal tile, "H"), status "Coming late 2027": "A shared home base for your household. Chores, upkeep, and everything in between, so everyone's on the same page."
4. **What we believe:** a charcoal band with a rounded top edge.
   - Heading: "Technology should pull people closer, not replace them."
   - **Built for everyone:** "From your league to your household, we make software anyone can pick up and share with the people around them."
   - **Things people want:** "We only build what we'd use ourselves, and we listen to the people using it."
   - **People first:** "Your data stays yours. We don't sell it, and we don't play growth-hack games."
5. **Footer** (on the same charcoal background): "© 2026 Bonded Labs LLC · Chicago, IL", followed by links to Privacy, Terms, and support@bondedlabs.org.

## Privacy and terms pages
Their text stays the same. They get the new header and footer, a cream background, and readable body styling. Because the content doesn't change, the "Last updated" date stays the same too.

## Metadata
- Page title: "Bonded Labs: Software that brings people together"
- Meta description updated to match the hero.
- Open Graph and Twitter tags, plus a 1200×630 social preview image (`img/og-image.png`) showing the knot, the wordmark, and the tagline on cream.

## Housekeeping
- **Problem found:** GitHub Pages currently serves `CLAUDE.md` publicly (bondedlabs.org/CLAUDE.md returns 200). The fix is to add `_config.yml` with `exclude: [CLAUDE.md, README.md, docs]`, which hides it, the README, and this spec.
- Update `CLAUDE.md` to describe the new structure and brand decisions.

## Left to the builder
- Exact spacing and type sizes, within the look of the approved mockup.
- Small motion details, such as hover lift on cards. Keep them subtle.
- How to generate the PNG favicon and social preview image from the SVG, using local tools.
