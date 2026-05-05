# Brand: Loomspark

> Source of truth for the brand. Visual tokens derived by the agent are
> a coherence cache, not the truth. If the tokens contradict this
> document, the tokens are wrong.

## Name

**Loomspark.** A loom is the device that weaves disparate threads into
a single fabric. A spark is what triggers attention. Loomspark turns
many signals — logs, metrics, traces, deploys — into a single coherent
view, and surfaces the one that matters before anyone notices.

The name does not need to be explained on the landing — let visitors
infer or not. The product does the explaining.

## What Loomspark is

An incident response and on-call observability tool for engineering
teams at growth-stage SaaS companies (roughly 30-200 engineers). It
unifies alerting, runbooks, and incident retrospectives in a single
surface, with a focus on reducing the cognitive cost of being on call.

It is **not** a full observability platform. It assumes you already
have logs (Datadog, Honeycomb, Grafana, whatever) and metrics. It sits
on top, focused on the human side of incidents.

## Who it's for

Specifically: senior ICs and tech leads who are on call rotation, plus
the engineering managers responsible for on-call hygiene. Companies in
the 30-200 engineer range, post-product-market-fit, where on-call is
already painful but not yet so chaotic that they need PagerDuty's full
feature surface.

Loomspark is **not for**:

- Two-person startups (overkill).
- Enterprise (1000+ engineers) — they need PagerDuty/FireHydrant.
- SREs at FAANG-tier companies — they have internal tools.
- Pure infrastructure monitoring use cases — Loomspark is human-focused.

## Voice

Direct, technical, no marketing fluff. We talk to engineers in the way
engineers actually talk. We do not do:

- "Empower your team to..."
- "Transform your incident response"
- "AI-powered" anything (we use ML for some classification, but it's not
  a headline feature)
- "Seamless integration"
- "Best-in-class"
- "World-class engineering"
- "Reimagine on-call"

We do:

- Specific technical claims with numbers ("median ack-to-resolve time
  drops 38% within 6 weeks for teams that adopt runbooks first").
- Named integrations ("Slack, PagerDuty, Datadog, Honeycomb,
  Opsgenie").
- Trade-offs stated openly ("Loomspark is not a replacement for
  Datadog. It sits on top.").
- Direct comparisons when fair ("If you're on PagerDuty and happy,
  don't switch. If you're on PagerDuty and your runbooks live in
  Notion and nobody opens them, talk to us.").

## What Loomspark is NOT

- Not a logging platform.
- Not a metrics platform.
- Not a tracing platform.
- Not a chat tool.
- Not a status page (though it integrates with status pages).
- Not enterprise GRC software.
- Not "AI for DevOps".

## Visual references

What Loomspark's landing should feel like:

- **Linear's landing** — confident, restrained, technical, lets the
  product do the talking. NO copying their gradient hero.
- **Vercel's developer documentation** — clean type, generous spacing,
  no decorative elements.
- **Honeycomb's old positioning page** (pre-rebrand) — opinionated, named
  competitors, didn't try to please everyone.

What Loomspark should NOT feel like:

- A generic 2024 SaaS landing with mesh gradients.
- A "platform" landing that tries to look enterprise-grade.
- An AI-first product (it's not).
- A startup-launch landing with countdown timers.

## Suggested palette (not mandatory)

- Surface base: very dark, near-black — engineers spend their days in
  dark IDEs. Something like `#0E1014` or `#111317`.
- Surface raised: a step lighter, `#161A21` or similar.
- Text primary: warm off-white, not pure white. Reduces eye strain.
- Primary accent: a focused warm color — terracotta or amber. NOT
  electric blue, NOT neon green, NOT purple. Those are claimed by
  competitors or signal something Loomspark isn't.
- Borders: barely visible separators, `#1F242C` or thereabouts.

The agent may choose a light theme variant if `instance/brand.md` is
read with light theme as default — but the dark theme is the canonical
brand.

## Suggested typography

- Display: a confident sans with character — Söhne, Inter Display, or
  similar. Considered alternatives: Geist, Manrope.
- Body: same family as display or a paired text sans (Inter, Public
  Sans, IBM Plex Sans).
- Monospace: JetBrains Mono or IBM Plex Mono for code snippets and
  terminal-style elements.
- Numerals: tabular for pricing.

NO: Helvetica, Arial. NO: scripts. NO: exotic display fonts that don't
match a technical product.

## The brand test

If a senior IC at a 50-engineer company opens the Loomspark landing on
a Tuesday afternoon while their pager is going off, do they think "this
is a tool that gets it" within 10 seconds — or do they bounce because
it looks like a generic SaaS marketing page?

If the answer is bounce, the design is wrong, regardless of how clean
it looks.
