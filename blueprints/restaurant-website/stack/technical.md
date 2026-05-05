# Stack: Technical

Decisions that are fixed for v1. Do not propose alternatives.

## Framework: Astro

- Version: latest stable major (≥ 4.x).
- Output: `static` (pre-rendered to HTML at build).
- Reasoning: a restaurant site is 95% static content with isolated islands
  of interactivity (third-party widgets via iframe). Astro's island
  architecture is the optimal fit. Ships zero JS by default.

## Styling: Tailwind CSS

- Tailwind v3.x via the official `@astrojs/tailwind` integration.
- All design tokens derived from `instance/.generated/brand.tokens.yaml`
  must be exposed as CSS custom properties on `:root` and ALSO mapped into
  `tailwind.config.{ts,js}` `theme.extend`.
- Use Tailwind's `@apply` sparingly; prefer composing classes in templates.
- No CSS-in-JS. No styled-components. No CSS modules.

## Language: TypeScript

- TS strict mode on (`"strict": true` in `tsconfig.json`).
- Astro components: `.astro` files with `<script lang="ts">` where logic
  is needed.
- Frontend interactive islands (rare): TS only, no plain JS.
- Content collections use Zod schemas mirroring the JSON Schemas in
  `species/contracts/`.

## Content collections (Astro)

All content lives in `src/content/` using Astro Content Collections, with
Zod schemas validating against the contracts in `species/contracts/`.

Collections:

- `restaurant` — single entry, sourced from `instance/content/restaurant.yaml`.
- `menu` — sourced from `instance/content/menu.yaml`.
- `story` — sourced from `instance/content/story.yaml`.

The mapping between `instance/content/*.yaml` and `src/content/` is done
via a build-time copy or a content loader (Astro 5+ Content Layer API
preferred).

## i18n

- Use Astro's built-in i18n routing, configured per
  `instance/config/i18n.yaml`.
- URL strategy: `prefix` by default (`/es/...`, `/en/...`).
- Default locale: `es` (declared in instance config; do not hardcode).
- The root URL `/` redirects to `/es/` (or to the locale detected from
  `Accept-Language`, if redirect strategy is configured for that — for
  v1, redirect to default locale unconditionally; smart detection is v2).
- Every translatable string in content is rendered from the i18n object
  pattern (`{ es: "...", en: "..." }`) via a typed helper:

```ts
function t(field: I18nString, locale: Locale): string {
  return field[locale] ?? field[DEFAULT_LOCALE] ?? Object.values(field)[0];
}
```

- Build fails if any required translatable field is missing the active
  locale (validated via Zod and a custom check).

## Build target and deployment

- Static output (`astro build`) produces `dist/`.
- Deployment target: Cloudflare Pages or Vercel — the build is portable.
  Do not introduce runtime dependencies on either provider for v1
  (no Edge functions, no KV, no incremental).
- The site must serve correctly from `file://` for local validation
  (this is a stretch goal; relax if it breaks Astro routing).

## Package management

- `npm` (lockfile: `package-lock.json`).
- Node version: ≥ 20 LTS.
- Dependencies kept minimal. Required:
  - `astro`
  - `@astrojs/tailwind`
  - `tailwindcss`
  - `typescript`
  - `zod` (for content schemas)
- For maps: `leaflet` (vanilla, lazy-loaded — do not use a React/Vue
  wrapper).
- For consent banner: roll a small component, do not pull in Cookiebot or
  similar. ~50 lines of TS is enough.
- For Pixabay fetching at build time: a lightweight script using `fetch`,
  no third-party SDK.

## Forbidden in v1

- React, Vue, Svelte components (Astro islands ARE allowed but no
  framework needed for v1's interactivity — vanilla TS suffices).
- Backend frameworks (no Next.js, no SvelteKit server, no Remix).
- Headless CMS (Sanity, Contentful, Strapi). Content lives in the repo.
- Custom analytics. If analytics are added (out of scope v1), it is
  Plausible or Umami via the integrations pattern.
- Web fonts loaded from `fonts.googleapis.com` directly. Self-host fonts
  for performance and privacy (use `@fontsource` packages or local files).

## Error budget

If the chosen stack cannot satisfy a capability:

1. Document the conflict in `instance/.generated/dna-gaps.md` with
   "stack-conflict" tag.
2. Implement the closest possible approximation.
3. Do NOT change the stack.

The agent does not have permission to introduce new dependencies beyond
the canonical list above without flagging the addition in `dna-gaps.md`.
