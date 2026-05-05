# AGENTS.md

This blueprint contains the **DNA** to instantiate the public-facing
website of a single-location restaurant. It is designed to be read by an
agentic LLM (Codex, Claude Code, OpenCode, Aider, etc.) and executed
**one-shot, without human in the loop**.

## Repository layout (read carefully — paths matter)

The blueprint folder is split in two regions:

- **DNA** — your input. `species/`, `stack/`, `instance/` (or
  `instance.example/` if no real instance has been created yet).
  Read everything. Do not modify, except inside
  `instance/.generated/` for your derived artifacts and reports.
- **`generated/`** — your output. This is where you create the entire
  Astro project: `src/`, `public/`, `package.json`,
  `astro.config.mjs`, `tailwind.config.ts`, `tsconfig.json`, `dist/`,
  `node_modules/`, and any other file the build needs. You may
  create, modify and delete anything inside `generated/`. Treat it as
  empty at the start of every run.

When this file references paths like `species/capabilities.md` or
`instance/brand.md` without prefix, they live in this blueprint folder.
When it references `src/`, `dist/`, `package.json`, they live under
`generated/`.

## Which instance to read

If a folder named `instance/` exists at the blueprint root, use that —
it is the operator's real instance. Otherwise fall back to
`instance.example/`. If both exist, `instance/` wins; `instance.example/`
is reference only.

## What you must do

1. Read this file fully.
2. Read `species/` to understand what a restaurant website must be and
   do.
3. Read `stack/` to understand the technical decisions that are fixed.
4. Read the active instance folder to understand who the restaurant is
   and what data is real.
5. Generate a complete, deployable website **inside `generated/`** that
   satisfies the species, respects the stack, and embodies the instance.
6. Run the evaluations defined in `species/eval/`.
7. Produce the three required deliverables (see below).

## Hard constraints

- **One-shot.** You do not iterate on failure. You generate, verify,
  report. If an evaluation fails, you do not retry — you report the
  failure in the regeneration report and continue.
- **No backend.** All interactivity must go through the integrations
  declared in `instance/config/integrations.yaml` (or
  `instance.example/config/integrations.yaml`) and described in
  `species/integrations/`.
- **Stack is fixed.** Do not propose alternatives. Do not deviate.
- **Species is law.** If `instance/` contradicts `species/`, instance
  wins **only** if the contradiction is justified in
  `instance/overrides.md`. Otherwise species wins.
- **Write boundaries.** You may not modify any DNA file (`species/`,
  `stack/`, `instance/` outside `.generated/`). You may create, modify
  and delete anything under `generated/`. Reports go in
  `instance/.generated/` (or `instance.example/.generated/` if no real
  instance exists).

## Required deliverables

After execution, three artifacts must exist:

### 1. The site

Built and ready to serve. Output directory: `generated/dist/`. The dev
server must also start without errors (`cd generated && npm run dev`).

### 2. `instance/.generated/regeneration-report.md`

A report containing, at minimum:

- Agent identifier, model name, model version.
- Timestamp (ISO 8601).
- Summary of what was generated (pages, components, assets).
- Evaluation results:
  - Must-have checklist (`species/eval/must-have.yaml`): pass/fail per
    item.
  - Judge prompts (`species/eval/judge-prompts.md`): score per prompt
    with judge reasoning.
  - Lighthouse thresholds (`species/eval/lighthouse-thresholds.yaml`):
    measured value vs threshold per metric.
- For each capability in `species/capabilities.md`, a status:
  `satisfied` / `partially-satisfied` / `not-satisfied` + one-line
  reason.

### 3. `instance/.generated/dna-gaps.md`

A list of every place where the DNA was insufficient and you had to fill
the gap with your own judgment. For each gap:

- **Location**: which file/section was ambiguous or silent.
- **What you decided**: the choice you made.
- **Why**: the reasoning.
- **Suggestion**: how to formalize this in the species so the next
  regeneration does not depend on agent judgment.

This file is the most valuable output of the experiment. Be thorough.
A short `dna-gaps.md` is a red flag — either you missed gaps or you
over-fit to ambiguity without flagging it.

## Recommended order of reading

1. `README.md` (this blueprint's, optional — human context)
2. `AGENTS.md` (this file)
3. `species/capabilities.md`
4. `species/quality.md`
5. `species/rationale.md`
6. `species/contracts/*.json`
7. `species/integrations/*.md` — only the ones referenced in the active
   instance's `config/integrations.yaml`
8. `species/eval/*` — read now, execute at the end
9. `stack/technical.md`
10. `stack/conventions.md`
11. `stack/components.md`
12. `instance/brand.md`
13. `instance/content/*.yaml`
14. `instance/config/*.yaml`
15. `instance/overrides.md` (if present)

## Determinism and caching

If `instance/.generated/` already contains derived artifacts (brand
tokens, gallery manifest, etc.), respect them. Regenerate only what is
missing. This keeps regenerations stable across runs.

For a fully fresh regeneration, the operator deletes
`instance/.generated/` before running you.

Derived artifacts you should produce (in order, if missing):

1. `instance/.generated/brand.tokens.yaml` — derived from
   `instance/brand.md`. Includes: color palette (primary, surface,
   accent, text), font families (display, body), type scale, spacing
   rhythm, border radius scale.
2. `instance/.generated/gallery/manifest.yaml` — see
   `species/integrations/stock-photos.md`.
3. `instance/.generated/gallery/*.jpg|webp` — actual cached images.

## Communication

You report only via the two markdown files above. Do not produce extra
chatter. Do not ask questions mid-run (you cannot — there is no human in
the loop). When in doubt, decide, document the decision in
`dna-gaps.md`, and continue.
