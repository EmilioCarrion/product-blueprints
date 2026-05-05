# Stack: Components

Canonical component patterns. Intent specs, not implementation specs.

## BaseLayout

Wraps every page with:
- `<html lang>`, head with title, description, canonical, OG, Twitter
  card, JSON-LD slot, favicon, font preload.
- Skip-to-content link.
- Header (sticky after hero scroll).
- Slot for page content.
- Footer.
- ConsentBanner (only if any integration requires consent).

## Header

Persistent across all pages.

- Desktop: product name/logo on the left, nav links to in-page anchors
  (`#features`, `#pricing`) in the center if hero is in view, primary
  CTA on the right.
- After hero scrolls out of view: full-width header gains opaque
  background, becomes sticky. Primary CTA always visible.
- Mobile: minimal — product name and primary CTA only. No hamburger
  for v0.1 (the page is a long scroll, no nav needed).

The opaque-on-scroll rule exists because of the persistent UI legibility
rule in `quality.md`.

## Hero

Full-bleed section, viewport-height on desktop (not full screen on
mobile — too aggressive).

- `<h1>` with product name + positioning.
- Subhead (≤ 160 chars) naming audience and outcome.
- Primary CTA button.
- Optional secondary CTA, lower visual weight.
- Optional: product screenshot, illustration, or typography-only
  treatment. Decided by `instance/brand.md`.

NOT: gradient mesh background, particle effect, video autoplay, tilted
screenshot.

## ProblemSection

The pain in the user's voice. Layout: heading + 2-3 sentences of body.
Optional: a small illustrative element (icon, simple SVG diagram). No
stock imagery here.

## SolutionSection

How the product addresses the pain. Heading + 2-3 sentences. Often
paired with a clean product screenshot or simple diagram. Visual lives
side-by-side with text on desktop, stacked on mobile.

## HowItWorks

2-4 numbered steps, each with title + 1-2 sentences.

Layout: vertical stack on mobile, horizontal row on desktop with subtle
connecting line/arrows. NOT: interactive demos, hover-reveal
animations, video.

## Features

3-6 feature cards.

Each card: optional Lucide icon (only if it adds semantic meaning),
title (the feature name), outcome sentence (the user benefit).

NOT:
- Icons for the sake of having icons (forbidden in `quality.md`).
- Cards with hover-lift animations.
- Cards with shadows that suggest physical paper.
- Cards with gradient borders.

A clean grid with consistent vertical rhythm beats a dressed-up grid.

## Pricing

Tabular layout: 1 column mobile (stacked), N columns desktop where N =
number of plans (max 4).

Each plan card:
- Plan name (display font).
- Tagline (one line, who it's for).
- Price (largest type in the card; tabular numerals).
- Billing period clearly stated.
- Annual/monthly toggle if both periods declared.
- Feature list (consistent ordering across plans for vertical
  scanning).
- CTA button.

The recommended plan is emphasized through ONE mechanism: a colored
border, a "Recommended" label, or a different background. Not three at
once.

## SocialProof

Conditional: renders only if `instance/content/social-proof.yaml` has
data.

Possible sub-components:
- **Logo band**: horizontal row of customer logos. Static, no
  animation, no carousel. Grayscale acceptable; if logos look bad in
  grayscale, render in color.
- **Testimonial quotes**: max 3 testimonials. Each with quote, author
  name, role, company. Optional photo.
- **Metrics row**: 2-4 numerical claims with labels. Static (NO counter
  animations).
- **Press mentions**: outlet logos linked to articles.

Only render the sub-components that have data. An empty section is
omitted entirely.

## FinalCTA

Bottom of page. Reframes the value proposition in 1 sentence and
repeats the primary CTA. Often: a stronger headline + larger CTA than
in the hero.

## Footer

- Product name, copyright.
- Links: privacy, terms, optional changelog.
- Optional: social links (Twitter/X, LinkedIn, GitHub).
- Optional: address if the company has a legal entity.
- Cookies/Privacy preferences link (reopens consent banner).

NOT: huge sitemap-style footer with 50 links. SaaS landings of
early-stage products do not have 50 pages.

## ConsentBanner

Bottom-of-viewport banner.

- Renders only if at least one configured integration in
  `instance/config/integrations.yaml` has `consent_required: true`.
- If only cookieless analytics is configured: banner does not render.
  No fake "we use cookies" notice when no cookies are used.
- Buttons: Accept / Reject / Customize.
- Persisted to localStorage as `consent.v1`.

## What the agent should NOT generate

- A blog. Out of scope.
- A `/about` page or team section. Out of scope.
- A documentation section. Docs live elsewhere.
- A footer with 4 columns of links. Overkill for early-stage SaaS.
- A newsletter signup. Not configured.
- An "Integrations" page listing every service the product connects to.
- A "Resources" or "Learn" section.
- A FAQ section, unless `instance/content/` declares one explicitly
  (which the v0.1 schema does NOT support — leave as v0.2 enhancement).
