# Blueprint: Restaurant Website

A regenerable DNA for the public-facing website of a single-location
restaurant. Produces a static, multi-language, accessibility-first site
with menu, story, reservations, contact, and SEO.

## What the regenerated product includes

- **Home page** with brand-consistent hero, identity recognition under
  10 seconds.
- **Menu page** rendering all dishes from a structured YAML, with
  categories, allergens (EU 14), pricing variants, seasonal/rotating
  states, vegan/GF tags.
- **Story page** for brand narrative.
- **Contact page** with email/phone fallbacks plus a third-party form
  integration (Tally by default, swappable).
- **Reservation page** with consent-gated third-party widget
  (CoverManager by default, swappable) and phone fallback.
- **Privacy page** with RGPD/LSSI basics for EU operations.
- **404 page** branded, in every active locale.
- **Multi-language support** with full content parity (default: ES + EN;
  configurable).
- **SEO basics** — JSON-LD Restaurant + Menu schemas, OG tags, sitemap,
  robots.txt, hreflang, canonical URLs derived from `site_url`.
- **WCAG 2.1 AA** accessibility floor, keyboard navigation, skip links,
  semantic markup.
- **Performance budget** — Lighthouse Performance ≥ 90 on mobile,
  LCP ≤ 2.5s, first-party JS ≤ 100KB gzipped.
- **Privacy-first** — no third-party scripts before consent. Granular
  consent banner.

## What it does NOT include

These are deliberate scope choices for v0.1:

- **No online ordering** — restaurants that need delivery should fork
  this blueprint and add it.
- **No multi-location** — one restaurant per instance. A chain would
  need a different blueprint.
- **No backend** — the site is fully static. Reservations and forms
  go through third-party providers.
- **No e-commerce** — no gift cards, no merchandise.
- **No newsletter signup** — out of scope for v0.1.
- **No team/chef profiles** — to discourage stock photo of a "chef in
  white toque" cliché.
- **No customer testimonials/reviews** — no source of real ones; fake
  ones erode trust.
- **No press/awards section** — same reason.

## Stack

Fixed for v0.1:

- **Framework:** Astro 4+ (static output).
- **Styling:** Tailwind CSS 3.
- **Language:** TypeScript strict.
- **Data validation:** Zod schemas mirroring the JSON Schemas in
  `species/contracts/`.
- **Deploy target:** any static host (Cloudflare Pages, Vercel,
  Netlify, GitHub Pages, S3...).

See `stack/technical.md` for full constraints.

## Default integrations

Swappable but pre-configured:

- **Reservations:** CoverManager (popular in Spain/Iberia).
- **Forms:** Tally (free tier sufficient for most cases).
- **Maps:** OpenStreetMap with Carto tiles via Leaflet (free, no
  Google).
- **Stock photography:** Pixabay API (free tier sufficient).

To swap any integration, you'd need to add a parallel file under
`species/integrations/` and update `instance/config/integrations.yaml`.
Contributions welcome.

## How to use

```bash
# From the repo root:
cd blueprints/restaurant-website
cp -r instance.example instance

# Edit instance/ — see instance/README.md for guidance.

# Run your agent against this directory.
# Output goes into generated/ (created by the agent).
```

See [`../../docs/runbook.md`](../../docs/runbook.md) for the full
end-to-end flow.

## Reference instance: Mòs

`instance.example/` is **Mòs**, a fictional Mediterranean bistro in
Ruzafa (Valencia). The brand is fully fleshed out — atmosphere,
sourcing, voice, what it isn't — to demonstrate what a serious
instance looks like. Use it as both reference and starting point.

Mòs is intentionally fictional so that anyone can use it without
liability concerns. If you want to see real-world regenerations of this
blueprint, look at `examples/restaurant-website/`.

## What's expected to break in v0.1

Run-1 and run-2 of the experiment that produced this blueprint
identified some patterns the agent tends to fall into:

- **Silent simplification.** The agent may downgrade a MUST to its
  closest acceptable fallback (e.g., text address instead of an actual
  Leaflet map) and document it honestly in `dna-gaps.md` while passing
  the binary checklist. The current species pushes back on this for the
  map and the modal-vs-page reservation; other simplifications might
  surface in your domain.
- **Generic photography fallback.** Without a Pixabay API key, the
  agent generates abstract placeholders. They're brand-coherent but not
  food-photography. Real photos beat placeholders for production.
- **Placeholder integration IDs.** `instance.example` ships with
  `mos-demo` IDs that render but don't function. This is by design for
  the example. Real instances must replace them.

These are documented in the blueprint's history and continue to inform
species improvements.

## Status

**v0.1.** Two regenerations completed end-to-end with Codex (GPT-5).
Lighthouse passes thresholds in both runs. Outstanding: validate with
Claude Code and Aider for inter-agent variance signal.

## License

MIT, same as the parent repo.
