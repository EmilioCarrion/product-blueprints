# Anatomy of a blueprint

Every blueprint in this library follows the same structural model. Once
you know it, you can navigate any blueprint quickly.

## Folder structure

```
blueprints/<blueprint-name>/
├── README.md                   # what this blueprint produces, how to use
├── AGENTS.md                   # protocol for the agent: what to do, in what order
│
├── species/                    # invariant: what defines this kind of product
│   ├── capabilities.md         # what the product MUST be able to do
│   ├── quality.md              # how well — performance, a11y, restraint rules
│   ├── rationale.md            # why — short, intentionally underspecified
│   ├── contracts/              # JSON Schemas for instance data
│   │   └── *.schema.json
│   ├── integrations/           # contracts with third-party services
│   │   └── *.md
│   └── eval/
│       ├── must-have.yaml      # binary checklist
│       ├── judge-prompts.md    # LLM-as-a-judge qualitative evaluations
│       └── lighthouse-thresholds.yaml
│
├── stack/                      # fixed technical decisions
│   ├── technical.md            # framework, language, deploy target
│   ├── conventions.md          # repo layout, naming, file organization
│   └── components.md           # canonical component patterns
│
└── instance.example/           # variable: example data for a concrete product
    ├── README.md               # how to personalize step by step
    ├── brand.md                # prose description of the brand
    ├── content/                # data: products, info, copy
    │   └── *.yaml
    ├── config/                 # site-level config
    │   └── *.yaml
    ├── overrides.md            # documented divergences from species (rare)
    └── .generated/             # agent-derived artifacts (gitignored typically)
```

## What each piece is for

### `README.md`

Human-facing: what this blueprint produces, who it's for, how to instantiate
it. The first thing a fork-er reads.

### `AGENTS.md`

Agent-facing: the operational protocol. What the agent must do, in what
order, what to deliver. Hard constraints (no backend, stack is fixed,
species is law). The two required output documents:
`regeneration-report.md` and `dna-gaps.md`.

### `species/capabilities.md`

The list of things the product MUST or SHOULD be able to do, with
**verifiable acceptance criteria**. If a criterion can't be verified
mechanically or by a judge, it doesn't belong here — it goes in
`quality.md` or `rationale.md`.

This is the first place a contributor should look when iterating on the
species.

### `species/quality.md`

How the product does what it does *well*. Performance budgets,
accessibility floor, visual restraint rules ("no SaaS gradients", "no
parallax", "no carousels for primary content"), typography, content
density.

This is where the species teaches the agent what *good* looks like
beyond mere correctness.

### `species/rationale.md`

Deliberately short. The "why" of the product genre — who the visitor is,
what tension the agent has to navigate, what the test of "good" is in
one sentence. It is *intentionally underspecified*. If the agent fills in
gaps from this document with judgment, that's the species working as
designed.

### `species/contracts/`

JSON Schemas validating the structure of `instance.example/content/*.yaml`.
The instance is data, validated at build time; the contracts make
malformed instances fail loud instead of silently producing broken sites.

### `species/integrations/`

One file per third-party integration the blueprint supports
(reservations, forms, maps, analytics, payments...). Each file describes:
what data the instance provides, how to embed, pre-consent vs post-consent
states, failure modes, accessibility, i18n, privacy.

Adding a new integration option to a blueprint is one of the highest-value
contributions.

### `species/eval/`

How a regeneration is judged.

- **`must-have.yaml`** — binary checklist (pass/fail per item). Cheap to
  run automatically.
- **`judge-prompts.md`** — qualitative LLM-as-a-judge prompts. More
  expensive, more informative.
- **`lighthouse-thresholds.yaml`** — measured numerical thresholds.

A regeneration is reported against these three. Fails are documented but
do not trigger retries (one-shot mode).

### `stack/technical.md`

The fixed framework choice (Astro for restaurant-website), language (TypeScript
strict), deploy target (static), and the canonical dependency list.
Constraints, not menus. The agent does not propose alternatives.

### `stack/conventions.md`

Repo layout the agent generates, naming, file organization. The slug
mapping for locale-aware URLs (e.g., `/es/reservar` ↔ `/en/book`) lives
here.

### `stack/components.md`

Canonical component patterns: BaseLayout, Header, Hero, MenuPage,
ConsentBanner, etc. These are intent specs, not implementation specs.
The agent decides the implementation; the species describes the shape.

### `instance.example/`

A complete, working instance of the blueprint that a fork-er can use as
both a reference and a template. For `restaurant-website/` this is **Mòs**,
a fictional Mediterranean bistro in Valencia.

The fork-er copies `instance.example/` to `instance/` and edits it for
their own product. The example stays in the repo as documentation.

### `instance.example/README.md`

A step-by-step personalization guide. What to edit first, what to edit
later, what not to edit at all. Should take a new user 15-30 minutes to
adapt the blueprint to their own product.

## What's NOT in a blueprint

- **No source code.** The whole point: the source code is generated, not
  preserved. If you find yourself wanting to commit `src/` to the
  blueprint, the species is missing something.
- **No `package.json`.** Same reason. The agent generates it.
- **No build artifacts.** No `dist/`, no `node_modules/`.
- **No secrets.** API keys live in env vars, never in `instance.example/`.

## The relationship between species and stack

The species says *what* must happen ("the menu must be consultable in
under 2 clicks from any page"). The stack says *with what tools*. The
two are deliberately separate because the species should outlive the
stack.

A v2 of `restaurant-website/` might switch from Astro to whatever framework
exists in 2028. The species — capabilities, contracts, integrations,
quality bars — should mostly survive that transition. That's the test of
whether the layers are actually decoupled.

## When you find an ambiguity

Run the blueprint, observe what the agent does in the ambiguous place,
and decide:

- **Ambiguity intentional** (rationale.md territory): leave it.
- **Ambiguity accidental** (the species *should* have said): tighten it.

The `dna-gaps.md` file the agent produces is your map of accidental
ambiguities. Read it for every regeneration. Most blueprint improvements
come from there.
