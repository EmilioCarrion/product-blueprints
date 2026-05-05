# Blueprint: SaaS Landing

A regenerable DNA for the public-facing landing page of an early-stage
B2B SaaS product. Single page, conversion-oriented, designed to take a
qualified visitor from "what is this?" to "I'm signing up" or "I want a
demo" without scrolling through marketing fluff.

## What the regenerated product produces

- **One long-scroll landing page** with a deliberate sequence:
  hero → problem → solution → how-it-works → key features →
  pricing → social proof → final CTA.
- **Above-the-fold clarity**: in 5 seconds a visitor knows what the
  product does, who it's for, and what action to take.
- **Pricing section** rendered from a structured YAML, with feature
  comparison and a clear default plan.
- **Signup or demo CTA**, repeated at sane intervals (hero, after
  features, final), all leading to the same configured destination.
- **Lightweight pages**: `/privacy`, `/terms`, `/changelog` (optional),
  `/404`. No blog, no resources, no team page in v0.1.
- **Open Graph for sharing** with custom card per page.
- **Analytics-ready** (Plausible by default, swappable).
- **Performance-first**: Lighthouse ≥ 95 mobile, no carousel, no
  hero video by default.

## What it does NOT include

These are deliberate v0.1 scope choices:

- **No blog** — early-stage SaaS landings should not pretend to be
  content marketing engines they don't have headcount for.
- **No multi-page marketing site** (no /features/X, /use-cases/Y) —
  a single deep page outperforms a thin tree at this stage.
- **No documentation** — docs live elsewhere (link out).
- **No login/signup forms on-page** — link out to your auth provider
  or a dedicated /signup hosted by your app.
- **No customer logo carousel** — if you have logos, they're a static
  band; if you don't, don't fake it.
- **No pricing calculator** — early SaaS pricing is rarely complex
  enough to justify the JS weight.
- **No interactive product demo embed** — link to a Loom, a Storylane,
  or your live app.

## Stack

Same as `restaurant-website/`: Astro 4+ static, Tailwind 3, TypeScript
strict. Fully static deploy.

## Default integrations

- **Signup destination**: external URL (your app's signup page,
  Stripe Checkout, Cal.com booking, Tally form, etc.). The blueprint
  doesn't host signup itself.
- **Analytics**: Plausible (privacy-friendly, no cookie banner needed
  if self-hosted on your domain). Swappable to Umami or none.
- **Demo booking** (optional): Cal.com or SavvyCal embed, consent-gated.

## How to use

```bash
cd blueprints/saas-landing
cp -r instance.example instance
# Edit instance/, then run an agent against this folder.
```

See [`../../docs/runbook.md`](../../docs/runbook.md) for end-to-end flow.

## Reference instance

`instance.example/` is **Loomspark**, a fictional B2B observability
SaaS for engineering teams. Built specifically to exercise the
species' anti-patterns: pricing with three plans, "trusted by"-style
band, technical product positioning. Not a real company, fully
fictional, safe to use as a template.

## Status

**v0.1.** Ported from the framework conventions of `restaurant-website/`
but not yet validated end-to-end with a real regeneration. First-run
gaps will inform v0.2.

## License

MIT.
