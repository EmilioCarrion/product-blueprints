# Stack: Components

Canonical patterns. Intent specs.

## BaseLayout

Standard. Skip-link, head, header, slot, footer, consent banner.

## Header

- Product name on left, primary CTA on right.
- Sticky after hero. Opaque on sticky.
- The persistent CTA may be either the primary checkout link OR
  "See pricing" anchor when multiple tiers exist.

## Hero

- Product name `<h1>`.
- Subhead: format + audience + outcome in one sentence.
- Primary CTA.
- Optional preview video thumbnail (with click-to-play).
- Optional product imagery (book cover, course screenshot, sample
  page).

NOT: glowing CTA button. NOT: tilted laptop mockup.

## Audience

The "Who this is for / not for" section. Two columns on desktop:

- LEFT: "This is for you if..." — concrete signals.
- RIGHT: "This isn't for you if..." — disqualification signals.

Disqualification half is critical for info products. Render as
checkmarks (left) and × marks (right) for visual differentiation.

If `instance/content/product.yaml` → `audience.not_fit` is empty, only
the "for you" half renders.

## Curriculum

Per `species/capabilities.md` C4. List of modules with:
- Module number (auto)
- Title
- Brief summary
- Optional duration
- Optional lessons (collapsed by default if module has > 3 lessons)

For curricula with > 6 modules total, the entire module list is
rendered with collapsed module bodies — visitor expands modules of
interest.

For books: same component, just rebranded as "Table of contents",
modules are chapters.

## Outcomes

Simple list. 3-7 items. Each starts with an action verb. Visual:
checkmarks or arrows, no decorative icons.

## Instructor

Single block (one instructor in v0.1):
- Photo (left or top), 200×200 minimum.
- Name (display font).
- Role / company.
- Bio (2-4 sentences).
- Optional personal note in italics or quote block.
- Optional social links (icons, no labels).

NOT: a "team" grid even if multiple people are involved. v0.1 is
single instructor only. For multi-instructor products, override with
justification.

## Testimonials

Conditional: renders only if `social-proof.yaml` has testimonials.

Layout: 2-3 column grid desktop, single column mobile. Maximum 8
testimonials.

Each testimonial card: quote, author photo (if declared), author name,
context (role, cohort, company).

NO: star ratings on individual testimonials. NO: "Verified" badges
without source. NO: aggregate "average rating".

If `verify_url` is present, the author name is a link.

## Pricing

Tabular layout, 1-2 columns based on tier count.

Each tier card:
- Name (display font).
- Tagline (one line).
- Price (largest type; tabular numerals).
- If early-bird active: regular price crossed-out, current price
  emphasized, deadline stated below.
- Payment plan (if declared) shown as "or X × $Y" beneath one-time
  price.
- Feature list (consistent ordering across tiers).
- CTA button.
- Money-back note (if offered): "30-day money-back guarantee" below
  CTA.

If `pricing.early_bird.active: true`, an EarlyBirdCountdown appears
above the pricing grid showing time until deadline.

## EarlyBirdCountdown

CSS-driven where possible, ≤ 5 KB JS otherwise. Updates daily/hourly
client-side.

NOT: page-load countdown that resets. NOT: dominant visual element —
it's a notice strip above pricing.

After deadline (build-time or client-time), the countdown is replaced
with "Early-bird ended" notice and pricing reverts to regular.

## FAQ

Per C9. Expand/collapse, all questions visible (collapsed) by default.
First question may be expanded by default if instance flags it.

`<details>` / `<summary>` is acceptable; manually controlled
`aria-expanded` buttons also fine.

## FinalCTA

Bottom of page. Reframes value in 1-2 sentences. Repeats primary CTA.
Often: stronger headline + larger CTA than hero.

## Footer

- Product name, copyright.
- Links: privacy, terms, optional refund-policy.
- Optional: instructor/seller social links.
- Cookies preferences link.

## ConsentBanner

Same pattern. Renders only if any integration requires consent.

## What NOT to render

- Star rating widgets.
- Animated student counter.
- "X people enrolled today" sticky widget.
- Exit-intent popup.
- Sticky CTA bar at bottom of viewport (different from header sticky).
- "Bonus modules!" sections that don't correspond to declared
  bonus_content.
- Newsletter signup as primary CTA (this is an info product landing,
  not a lead magnet).
- A "team" / "about us" section.
- Press logo bar without sources.
