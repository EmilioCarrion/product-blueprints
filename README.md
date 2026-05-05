# Product Blueprints

> A library of regenerable DNAs for digital products.

A **blueprint** is the genetic information needed to instantiate a complete
digital product — capabilities, contracts, constraints, and identity —
written in a form an agentic LLM can read and execute one-shot, with no
human in the loop.

Fork a blueprint, fill in its instance, hand it to an agent, get back a
working product. When the stack ages or the agent improves, regenerate —
the blueprint persists, the code is disposable.

This idea comes from
["When LLMs generate thousands of tokens per second, what matters won't be
the code"](https://emiliocarrion.com/blog/codigo-desechable-adn-software).
The library is the open-source companion.

## Available blueprints

| Blueprint | What it produces | Status |
|---|---|---|
| [`restaurant-website`](./blueprints/restaurant-website) | Public-facing website for a single-location restaurant: home, menu, story, reservations, contact, multi-language, SEO, accessibility, performance | v0.1 |
| [`saas-landing`](./blueprints/saas-landing) | Single-page landing for early-stage B2B SaaS: hero, problem, solution, features, pricing, signup or demo CTA | v0.1 |
| [`event-microsite`](./blueprints/event-microsite) | One-shot site for a conference, workshop, meetup, or wedding: agenda, speakers, venue, registration, archive mode after the event | v0.1 |
| [`info-product-landing`](./blueprints/info-product-landing) | Single-page landing for a course, cohort, book, paid newsletter, or workshop: curriculum, outcomes, instructor, testimonials, pricing, FAQ | v0.1 |

All four blueprints are at v0.1. They are structurally complete and ready
to fork, but have not yet been validated end-to-end with real
regenerations across multiple agents. Expect rough edges in the first
runs and expect those rough edges to inform v0.2.

## See it built

The [`product-blueprints-examples`](https://github.com/EmilioCarrion/product-blueprints-examples) repo collects real regenerations from this library, hosted on GitHub Pages.

- **[Mòs](https://emiliocarrion.github.io/product-blueprints-examples/restaurant-website/mos/dist/)** — a fictional Mediterranean bistro in Valencia. From the [`restaurant-website`](./blueprints/restaurant-website) blueprint. Codex CLI + GPT-5, run #2.

If you regenerate a blueprint and want to share the result, the gallery repo accepts PRs.

### Coming soon

| Blueprint | What it produces |
|---|---|
| `personal-portfolio` | Developer portfolio with project case studies, blog, contact |
| `local-service-business` | Single-page site for plumbers, electricians, dentists |
| `small-shop` | Tiny e-commerce — one to a few products, pre-orders, no full inventory system |

If you want to contribute a blueprint, see [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## How to use a blueprint

```bash
# 1. Clone the repo
git clone https://github.com/EmilioCarrion/product-blueprints.git my-product
cd my-product/blueprints/restaurant-website

# 2. Copy the example instance to a real instance
cp -r instance.example instance

# 3. Edit instance/ for your business
#    Read instance/README.md for step-by-step guidance

# 4. Run an agent against the blueprint
#    Point it at AGENTS.md (read it first to know what to expect)
#    e.g. with Codex CLI, Claude Code, Aider...

# 5. The agent generates the site under generated/
cd ../../generated && npm install && npm run dev
```

The whole flow takes 30 minutes the first time, faster after that. The
result is a deployable static site you own — no platform lock-in, no
subscription, just code.

## Anatomy of a blueprint

Every blueprint shares the same three-layer structure:

- **`species/`** — what makes this kind of product *this* kind. Capabilities,
  quality bars, contracts, evaluation criteria. Invariant across instances.
- **`stack/`** — fixed technical decisions for v1 of this blueprint
  (framework, language, deploy target). Constrained on purpose, so the
  agent doesn't invent.
- **`instance.example/`** — concrete data: brand, content, configuration.
  Variable. You replace this with your own.

Read [`docs/anatomy.md`](./docs/anatomy.md) for the full conceptual model.

## Why blueprints, not templates

A template gives you scaffolding to fill in. A blueprint gives an agent
**enough context to recreate the entire scaffolding when the underlying
technology changes**. When a better framework appears in 18 months, you
don't migrate code — you regenerate from the same blueprint with the new
stack.

Templates age. Blueprints regenerate.

## Status

This is **v0.1**. One blueprint, one example. The library will grow as
contributors add genres. The conceptual framework will iterate as more
blueprints reveal what species/stack/instance actually means in
different domains.

If something is broken, unclear, or missing, open an issue. If you've used
a blueprint and want to share what your agent did with it, open a
discussion.

## License

MIT. Use it, fork it, adapt it. Attribution appreciated, not required.

## Author

Emilio Carrión — [emiliocarrion.com](https://emiliocarrion.com).
