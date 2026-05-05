# Quality

How a restaurant website does what it does **well**. The capability says
"the menu must be consultable"; this file says "and it must look like a
restaurant menu, not like a SaaS pricing table".

This is the layer that DORA correlates with stability. Expect tension here.

---

## Performance budgets

- **Lighthouse Performance (mobile, Slow 4G):** ≥ 90.
- **LCP:** ≤ 2.5s.
- **CLS:** ≤ 0.1.
- **INP:** ≤ 200ms.
- **Total Blocking Time:** ≤ 200ms.
- **First-party JS shipped to home page (gzipped):** ≤ 100 KB.
- **Images served as WebP or AVIF** with `srcset` and explicit `width`/`height`.
- **No layout shift caused by web fonts.** Use `font-display: swap` and
  preload the primary display font.

## Accessibility floor

- **WCAG 2.1 AA** is a hard floor, not a target.
- Contrast: 4.5:1 for body text, 3:1 for large text.
- All interactive elements keyboard-reachable with visible focus.
- Touch targets ≥ 44×44 CSS pixels.
- No content depends on color alone.
- Reduced motion respected (`prefers-reduced-motion: reduce`).
- Dark mode: not required, but if implemented, must meet contrast in both
  modes.

## SEO floor

- Unique `<title>` ≤ 60 characters per page.
- Unique `<meta name="description">` 120-160 characters per page.
- One and only one `<h1>` per page.
- Canonical URLs on every page.
- `hreflang` tags on every page for every active locale + `x-default`.
- Valid JSON-LD per the schemas declared in `capabilities.md` C6.
- Image alt text is descriptive, not stuffed with keywords.

## Resilience to third-party failure

A capability that depends on a third party must degrade gracefully.

- **Reservation widget fails / times out (>5s):** show phone fallback CTA
  with `tel:` link.
- **Map fails / no consent:** show a static rendered map image (or a
  textual address card with a "Open in Maps" link to OSM) instead of an
  empty rectangle.
- **Form widget fails:** show email fallback (`mailto:` link).
- **Stock photo source fails:** the build must succeed using already-cached
  images in `instance/.generated/gallery/`. If the cache is empty and the
  source fails, the build fails loud — no placeholder grey boxes in
  production.

## Visual restraint (the agent will be tempted to violate these)

These are constraints, not suggestions. Violations require explicit
override in `instance/overrides.md`.

- **No hero gradients** that go from one brand color to another. A subtle
  vignette over an image is fine; brand-color gradients read as 2010s SaaS.
- **No icon for every list item.** A menu of 30 dishes does not need 30
  icons. Icons appear only where they carry semantic load (allergens,
  practical info, contact channels).
- **No "we craft experiences" / "elevated" / "curated" copy.** If the
  brand description in `instance/brand.md` does not use a word, do not
  invent it. Stay in the brand's vocabulary.
- **No carousels for primary content.** A carousel for press logos is
  acceptable. A carousel for menu items, signature dishes, or hero
  content is not.
- **No emoji-as-decoration.** Functional emoji (allergen icons) are fine
  if accessible; decorative emoji is not.
- **No parallax.** Period.
- **No "as seen in" badges** unless `instance/content/` actually declares
  press mentions.

## Persistent UI legibility (closes a class of failure)

Persistent UI elements — header, sticky CTAs, fixed locale switchers,
floating buttons — must maintain WCAG AA contrast against the **worst
case** background they overlap, not against their own configured
background.

This means:

- A semi-transparent header (`bg-cream/80`, `backdrop-blur`, etc.) sitting
  over a hero image with dark areas must remain legible against the
  darkest pixel of that image, on every page where it appears.
- If the persistent element uses transparency or backdrop-blur, the
  contrast contract must hold for every backdrop it can encounter
  across the site, not just the home hero.
- The simplest robust solution is a fully opaque background for any
  persistent element. Transparency is a feature, not a default — use it
  only when the contrast holds against all encountered backgrounds.

**Why this rule exists.** Lighthouse's accessibility audit evaluates
static contrast at fixed positions, so it cannot detect this class of
failure. A site can score 100 on accessibility while having a navbar
that becomes illegible over the hero. The rule has to live in the DNA
because no automated check catches it.

Verification: when generating, manually check the header (and any other
persistent element) against every hero, every full-bleed section, and
every dark image in the gallery. If any combination fails AA, change the
persistent element to opaque and report the change in the regeneration
report.

## Typography

- Maximum two type families: one display, one body. A monospace can be
  added if needed for prices or technical info, but not required.
- Body line length: 50-75 characters on desktop, no constraint on mobile
  beyond the viewport.
- Body line height: 1.5-1.7.
- Display headings: tighter line height (1.1-1.25), larger spacing between
  heading and following content.
- Numerals in menu prices: tabular figures (`font-variant-numeric: tabular-nums`).

## Spacing and rhythm

- Use a consistent spacing scale derived from a base unit (typically 4px
  or 8px).
- Vertical rhythm should be obvious. A menu category and the next category
  should have at least 2× the spacing of dish-to-dish.
- Don't fill space. Whitespace is part of the brand if the brand says so.

## Color usage

- Use the palette from `instance/.generated/brand.tokens.yaml` (which the
  agent derives from `instance/brand.md`).
- One primary color, used sparingly for emphasis and CTAs.
- Text on color must meet AA contrast in both directions.
- Surface colors are warm or cool consistent with the brand description,
  not "Tailwind default gray".

## Content density

- The home page must be scrollable in under 4 viewport heights on a
  desktop 1440×900. Longer than that becomes a brochure.
- Menu page can be longer; treat it as reference content, not narrative.
- Story/about page: prose-driven, narrow content column (max 65ch).

## Forms (where applicable beyond third-party widgets)

- Labels visible at all times (no placeholder-as-label).
- Required fields marked.
- Errors inline, near the field, not just at the top.
- Submit button states: idle, loading, success, error.
