# Stack: Technical

Same backbone as `saas-landing/`. Specifics for event microsite:

## Framework

Astro 4+ static. Output → `generated/dist/`.

## Styling

Tailwind v3 via `@astrojs/tailwind`. Tokens from
`instance/.generated/brand.tokens.yaml`.

## Language

TypeScript strict.

## Content collections

- `event` — single entry from `instance/content/event.yaml`.
- `agenda` — single entry from `instance/content/agenda.yaml`.
- `speakers` — single entry from `instance/content/speakers.yaml`.
- `faq` — optional single entry from `instance/content/faq.yaml`.

## i18n

Most events are single-locale. Multi-locale supported per
`saas-landing/` rules.

## Build target

Static, deployable anywhere.

## Special: time and timezone handling

Events live in time. The agent must:

- Use `date-fns` + `date-fns-tz` (or equivalent timezone-aware
  library) at build time to render times in the event's declared
  timezone.
- Generate the .ics file using a library like `ics` (npm) at build
  time. The output is a static file in `public/event.ics`.
- Render `<time datetime="ISO-8601">human-readable</time>` everywhere.
- Compare current build time (`new Date()`) against `event.dates.end_at`
  to determine pre-event vs archive mode.

The build mode (pre-event vs archive) is recorded in the regeneration
report.

## OG image generation

Same as `saas-landing/` — `satori` + `@resvg/resvg-js`. Composition:
event name (display), date range (body), venue/city (body), brand
accent.

## Required dependencies

- `astro`, `@astrojs/tailwind`, `tailwindcss`, `typescript`, `zod`
- `date-fns`, `date-fns-tz` for timezone math
- `ics` for .ics generation
- `leaflet` for the venue map (lazy-loaded)
- `satori`, `@resvg/resvg-js` for OG image

## Forbidden

- React/Vue/Svelte (Astro islands enough)
- Animation libraries
- Carousel libraries
- Backend
- Headless CMS
- Google Fonts directly (self-host)
