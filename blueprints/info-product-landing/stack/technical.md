# Stack: Technical

Same backbone as other blueprints.

## Framework

Astro 4+ static. Output → `generated/dist/`.

## Styling

Tailwind v3. Tokens from `instance/.generated/brand.tokens.yaml`.

## Language

TypeScript strict.

## Content collections

- `product` — single entry from `instance/content/product.yaml`.
- `curriculum` — single entry from `instance/content/curriculum.yaml`.
- `pricing` — single entry from `instance/content/pricing.yaml`.
- `social_proof` — single entry from `instance/content/social-proof.yaml`.
- `faq` — optional single entry from `instance/content/faq.yaml`.

## i18n

Most info product landings are single-locale. Multi-locale supported
via the same prefix-routing pattern.

## Build target

Static, deployable anywhere.

## Special: JSON-LD schema selection

Based on `product.format`:

- `self-paced-course` or `cohort-course` → `Course` schema
- `book` → `Book` schema
- `paid-newsletter`, `workshop-series`, `membership` → `Product`
  schema with `category: "Service"`

The agent generates the appropriate schema from the same source data.

## Special: optional preview video

If `product.preview_video` is declared:

- Render a thumbnail with a play button overlay.
- Click loads the video iframe (consent-gated if Vimeo/YouTube).
- No autoplay. No autoloading. The visitor must opt in.
- If `provider: link`, the play button is a link to the video URL in
  a new tab — no embed at all.

## Special: countdown for early-bird

If `pricing.early_bird.active: true`:

- Render countdown to `pricing.early_bird.deadline`.
- After deadline passes (build time check), regenerate or use
  client-side fallback to revert to regular pricing.
- Countdown is informational, not the dominant element.
- ≤ 5 KB JS for the countdown.

## OG image generation

`satori` + `@resvg/resvg-js`. Composition: product name, tagline,
brand accent.

## Required dependencies

- `astro`, `@astrojs/tailwind`, `tailwindcss`, `typescript`, `zod`
- `satori`, `@resvg/resvg-js` for OG
- Optional: `date-fns` if early-bird countdown active

## Forbidden

- React/Vue/Svelte (Astro islands enough)
- Animation libraries
- Carousel libraries
- Backend
- Headless CMS
- Google Fonts directly
- Any "live enrollment" or "spots remaining" pseudo-real-time JS
- Exit-intent libraries
