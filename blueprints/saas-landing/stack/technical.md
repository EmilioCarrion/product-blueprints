# Stack: Technical

Fixed for v0.1. Same backbone as `restaurant-website/`, simpler in scope
because the SaaS landing is a single page with no reservations or galleries.

## Framework: Astro

- Version: latest stable major (≥ 4.x).
- Output: `static`.
- Reasoning: a SaaS landing is essentially a static document with
  isolated interactive islands. Astro's zero-JS-by-default model is the
  right fit. No SSR needed.

## Styling: Tailwind CSS

- Tailwind v3.x via `@astrojs/tailwind`.
- Tokens from `instance/.generated/brand.tokens.yaml` exposed as both
  CSS custom properties on `:root` AND mapped into `tailwind.config.ts`
  `theme.extend`.
- No CSS-in-JS, no styled-components, no CSS modules.

## Language: TypeScript

- TS strict mode.
- `.astro` files with `<script lang="ts">` where logic is needed.
- No interactive islands required for v0.1 — sticky header behavior,
  CTA reveal-on-scroll, and consent banner can be implemented in vanilla
  TS without React/Vue/Svelte.

## Content collections

Content lives in `src/content/` using Astro Content Collections, with
Zod schemas mirroring the JSON Schemas in `species/contracts/`.

Collections:
- `product` — single entry from `instance/content/product.yaml`.
- `pricing` — single entry from `instance/content/pricing.yaml`.
- `social_proof` — single entry from `instance/content/social-proof.yaml`.

The mapping from `instance/content/*.yaml` to `src/content/` is done via
a build-time copy or content loader.

## i18n (lightweight)

For v0.1, most SaaS landings are English-only. Astro's i18n is configured
but optional:

- If `instance/config/i18n.yaml` declares only one locale, the URL
  strategy is no-prefix (`/`, `/privacy`, `/terms`).
- If multiple locales, prefix routing (`/es/`, `/en/`) as in restaurant
  blueprint.

Rendering is locale-aware regardless: every translatable string flows
through `t(field, locale)`.

## Build target

- Static output (`astro build`) → `generated/dist/`.
- Deploy target: any static host. No runtime dependencies.

## Package management

- npm with lockfile.
- Node ≥ 20 LTS.
- Required dependencies:
  - `astro`, `@astrojs/tailwind`, `tailwindcss`, `typescript`, `zod`.
- For OG image generation: `satori` + `@resvg/resvg-js` (build-time SVG
  → PNG). The agent generates a deterministic OG card from brand tokens
  + product name + tagline at build time. No external API calls.
- For consent banner: vanilla TS, ≤ 100 lines.

## Forbidden in v0.1

- React, Vue, Svelte components (Astro islands allowed but not needed).
- Animation libraries (Framer Motion, GSAP, AutoAnimate, etc.).
- Carousel libraries (Swiper, Embla, Splide).
- Chart libraries on the landing itself.
- Backend frameworks.
- Headless CMS.
- Analytics beyond what `species/integrations/analytics.md` specifies.
- Web fonts loaded directly from Google Fonts (self-host).

## Error budget

If the stack cannot satisfy a capability:

1. Document in `instance/.generated/dna-gaps.md` with `stack-conflict`
   tag.
2. Implement closest approximation.
3. Do NOT change the stack.
