# AGENTS.md

DNA to instantiate a public-facing landing for a single info product:
course, cohort, book, paid newsletter, or workshop series.

## Repository layout

- DNA: `species/`, `stack/`, `instance/` (or `instance.example/`).
- Output: `generated/`. Agent creates the entire Astro project there.

## Which instance

`instance/` if exists, else `instance.example/`.

## What you must do

1. Read this file.
2. Read `species/`, `stack/`, the active instance.
3. Generate the site in `generated/`.
4. Run evaluations from `species/eval/`.
5. Produce the three required deliverables.

## Hard constraints

- One-shot. No retries on failure.
- No backend. Checkout goes to external URL declared in
  `instance/config/integrations.yaml`.
- Stack is fixed. No alternatives.
- Species is law except where `instance/overrides.md` justifies
  divergence.
- **Single page** plus `/privacy`, `/terms`, optional `/refund-policy`,
  and `/404`. No multi-page tree.
- **Honest social proof** is a hard rule. The agent never invents
  testimonials, never fakes student counts, never adds "as seen in"
  badges without a declared source.
- **No manipulative urgency.** Genuine deadlines (cohort start date,
  early-bird pricing expiry) are allowed. Fake countdowns, "only 3
  spots left" fabrications, and exit-intent popups are forbidden.

## Required deliverables

1. Site at `generated/dist/`. Dev server starts without errors.
2. `instance/.generated/regeneration-report.md` — agent identifier,
   model, timestamp, must-have results, judge scores, Lighthouse,
   capability statuses.
3. `instance/.generated/dna-gaps.md` — every gap where you used
   judgment.

## Reading order

1. `README.md` (optional)
2. `AGENTS.md` (this)
3. `species/capabilities.md`
4. `species/quality.md`
5. `species/rationale.md`
6. `species/contracts/*.json`
7. `species/integrations/*.md`
8. `species/eval/*` — read now, run at end
9. `stack/technical.md`, `conventions.md`, `components.md`
10. `instance/brand.md`
11. `instance/content/*.yaml`
12. `instance/config/*.yaml`
13. `instance/overrides.md`

## Determinism

`instance/.generated/` artifacts persist across runs.

Derived artifacts:

1. `brand.tokens.yaml` from `brand.md`.
2. `og-image.png` (1200×630) from product name + tagline + brand
   tokens.

## Communication

Reports via the two markdown files. No mid-run questions.
