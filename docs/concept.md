# The concept

> The premise: when LLMs generate thousands of tokens per second, the
> bottleneck stops being the code. It starts being whatever ensures the
> generated code embodies what we wanted.

This library is built on a single bet: **the artifact worth preserving
is no longer the source code, it's the genetic information that lets us
regenerate the code on demand.**

## Three layers of DNA

When you describe a digital product to an agent in a way that produces
predictable, regenerable output, you end up describing it in three
distinct layers:

### 1. Species — what it is and does

The capabilities, contracts, quality bars, evaluation criteria that
define a *kind* of product. A restaurant website's species says: there
must be a menu page, dishes have prices and allergens, hours
distinguish lunch from dinner, the reservation flow has a phone fallback,
the site is keyboard-navigable. None of this is specific to *which*
restaurant.

This layer is invariant across instances. It is also the layer with the
most concentrated leverage: a clarification here improves every future
regeneration of every instance.

### 2. Stack — how it is built

The fixed technical decisions: framework, language, deploy target,
component patterns. The stack is constrained on purpose, so the agent
doesn't reinvent. A blueprint's stack is one out of many possible —
it's the one this version commits to.

The stack is the layer that ages fastest. In two years, this blueprint's
Astro+Tailwind stack might be obsolete. The species and instance won't be.
That's why we separate them.

### 3. Instance — who it is for

The variable data: brand identity, content, configuration. This is what
distinguishes Mòs from any other Mediterranean bistro. When you fork a
blueprint to instantiate it for your business, this is what you change.

Crucially, the instance is **prose-first** for the brand description.
Visual tokens (colors, typography) are derived by the agent from the
prose; the prose is the source of truth. This lets the brand description
tell stories, not just declare hex codes.

## Why this works

Three properties make this approach useful:

**Stability under regeneration.** When you regenerate from the same
blueprint with the same instance, you should get the same product —
modulo the variance the agent introduces in places the species was
silent. Those silent places, when discovered, become opportunities to
tighten the species.

**Substrate independence.** The blueprint doesn't care which agent reads
it. Same blueprint, different agents → variance tells you whether the
problem is in the DNA or in the model. Same agent, different model
versions → you can re-run the past as the technology improves.

**Cumulative knowledge.** A blueprint gets better over time as people
fork it, run it, find gaps, contribute back. The code that was generated
yesterday may be obsolete tomorrow; the species improvements compound.

## What's not included

This is not a no-code platform. Each regeneration produces real code
that you own. There is no runtime SaaS, no platform fees, no lock-in.
The only thing the library asks of you is to read the blueprint and run
an agent.

This is also not magic. A blueprint encodes constraints; the agent fills
in everything the constraints don't specify. Where the constraints are
loose, the agent's judgment determines the result. Improving a blueprint
means tightening the constraints in the right places, not all of them.

## Where to go next

- [`anatomy.md`](./anatomy.md) — the structural model in detail
- [`runbook.md`](./runbook.md) — how to actually run a regeneration
- [`../blueprints/restaurant-website/`](../blueprints/restaurant-website/) — the first reference implementation
