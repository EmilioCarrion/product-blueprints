# AGENTS.md

DNA to instantiate a public-facing site for a single event.

## Repository layout

- DNA: `species/`, `stack/`, `instance/` (or `instance.example/`).
- Output: `generated/`. Agent creates the entire Astro project there.

## Which instance

`instance/` if exists, else `instance.example/`.

## What you must do

1. Read this file.
2. Read `species/`, `stack/`, the active instance.
3. Generate site in `generated/`.
4. Run evaluations from `species/eval/`.
5. Produce three deliverables.

## Hard constraints

- One-shot. No retries on failure.
- No backend. Registration goes to external URL declared in
  `instance/config/integrations.yaml`.
- Stack is fixed. No alternatives.
- Species is law except where `instance/overrides.md` justifies
  divergence.
- **Date awareness is mandatory.** The agent checks `instance/content/event.yaml`
  → `dates.start_at` against current build time. If the event has
  passed, render the **archive view** (recordings, photos, post-event
  message) instead of registration CTAs. The current build time is
  available via `new Date()` at build; record it in the regeneration
  report so the operator can verify.
- **Single page.** The site is one long-scroll page. The only
  additional pages are `/privacy`, optional `/code-of-conduct`, and
  `/404`.

## Required deliverables

1. Site at `generated/dist/`. Dev server starts without errors.
2. `instance/.generated/regeneration-report.md` — agent, model,
   timestamp, must-have results, judge scores, Lighthouse, capability
   statuses, **build mode** (pre-event vs archive).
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

`instance/.generated/` artifacts persist across runs. Operator deletes
for fresh.

Derived artifacts:

1. `brand.tokens.yaml` from `brand.md`.
2. `og-image.png` (1200×630) from event name + date + venue + brand
   tokens.
3. `event.ics` — downloadable calendar file generated from
   `event.yaml`.

## Communication

Reports via the two markdown files. No mid-run questions.
