# Blueprint: Info Product Landing

A regenerable DNA for the public-facing landing of an info product:
self-paced course, cohort program, book, paid newsletter, workshop
series. Single page, conversion-oriented, optimized for "explain →
prove → enroll".

## What the regenerated product produces

- **Single-page landing** with a deliberate sequence:
  hero → who it's for → curriculum → outcomes → instructor →
  testimonials → pricing → FAQ → final CTA.
- **Above-the-fold clarity** about what the product is, who it's for,
  and what enrolling costs.
- **Curriculum/syllabus rendering** from structured YAML (modules,
  lessons, optional length per module).
- **Outcomes section** — what the student will be able to DO after
  completing the product (verbs, not adjectives).
- **Instructor/author bio** with credibility markers.
- **Testimonials section** — central to info products. Renders only
  what is declared, never invented.
- **FAQ section** as a primary navigation aid (not an afterthought).
- **Pricing** with up to 2 tiers, optional early-bird pricing with
  countdown.
- **Checkout link-out** — to Stripe, Gumroad, Lemon Squeezy, Podia, or
  custom — never embedded in v0.1.
- **OG image** auto-generated.
- **JSON-LD `Course` schema** (or `Book`/`Product` depending on
  product type) for rich results.

## What it does NOT include

- **No multi-product catalog** — one info product per landing. A
  catalog needs a different blueprint.
- **No on-page checkout** — link out to a hosted checkout.
- **No login/account area** — students access the product elsewhere
  (Podia, Circle, Maven, Gumroad, etc.).
- **No blog** — content marketing is out of scope; tag the landing as
  a single asset.
- **No affiliate program page** — out of scope.
- **No "Bonus modules" countdown popups** — manipulative anti-pattern,
  forbidden by the species.
- **No video sales letter (VSL)** with auto-play — the landing is
  text-and-screenshot first; if a video exists, it is opt-in playback.

## Stack

Astro 4+ static. Tailwind 3. TypeScript strict. Same backbone.

## Default integrations

- **Checkout / enrollment**: external URL (Stripe Checkout, Gumroad,
  Lemon Squeezy, Podia, Maven, custom). Link-out always.
- **Analytics**: Plausible (cookieless) by default.
- **Optional video**: Vimeo or YouTube as link-out, OR consent-gated
  iframe embed. No autoplay ever.

## How to use

```bash
cd blueprints/info-product-landing
cp -r instance.example instance
# Edit instance/, run agent.
```

## Reference instance

`instance.example/` is **Writing for Engineers** — a fictional
self-paced course on technical writing for software engineers.
Single instructor, ~6 hours of material, lifetime access, two
tiers (self-paced + cohort). Built to exercise the species' rules
around honest social proof and curriculum clarity.

## Status

**v0.1.** Ported from the framework conventions of other blueprints.
Not validated by a real regeneration end-to-end yet.

## License

MIT.
