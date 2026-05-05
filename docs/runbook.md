# Runbook

How to actually run a blueprint regeneration from start to finish. This
document is agent-agnostic — it works for Codex, Claude Code, Aider,
OpenCode, or any agentic LLM with file system and shell access.

## Prerequisites

- **Node.js ≥ 20** — required by all current blueprints' stacks.
- **An agentic LLM** — Codex CLI, Claude Code, Aider, or equivalent.
  The agent needs file system access and the ability to run shell
  commands (npm install, npm run build, etc.).
- **Git** — for version control of your fork.
- **Optional but recommended:** a Pixabay API key (`PIXABAY_API_KEY`)
  if the blueprint pulls stock photography. Without one, the agent
  generates brand-coherent placeholders.

## Step 1 — Fork and pick a blueprint

```bash
git clone https://github.com/EmilioCarrion/product-blueprints.git my-product
cd my-product/blueprints/restaurant-website
ls
```

You should see `species/`, `stack/`, `instance.example/`, plus
`README.md` and `AGENTS.md`.

Read the blueprint's `README.md` first. It tells you what kind of product
this blueprint produces and what it does NOT cover. If it's not the
right blueprint for you, stop here.

## Step 2 — Create your instance

```bash
cp -r instance.example instance
```

Now `instance/` is yours to edit. The example stays untouched as
reference.

Read `instance/README.md`. It walks you through which files to edit and
in what order. For a restaurant, that's roughly:

1. `brand.md` — voice and identity (the most important file)
2. `content/restaurant.yaml` — practical data (address, hours, contact)
3. `content/menu.yaml` — your menu
4. `content/story.yaml` — about/history page copy
5. `config/site.yaml` — your domain
6. `config/i18n.yaml` — languages you want
7. `config/integrations.yaml` — third-party service IDs

Allow yourself 30-60 minutes for a careful first pass. The brand
description is the single highest-leverage file in the entire
instance — generic prose produces a generic site.

## Step 3 — Run your agent

The blueprint expects to live at the root of a working directory, with
the agent generating code into a sibling `generated/` folder. Layout
during a run:

```
my-product/
└── blueprints/restaurant-website/
    ├── species/                ← agent reads
    ├── stack/                  ← agent reads
    ├── instance/               ← agent reads (your copy)
    ├── instance.example/       ← agent ignores
    └── generated/              ← agent writes the site here
```

The exact invocation depends on your agent. The prompt is essentially
the same in all cases:

> Read `AGENTS.md` in this directory and execute the protocol described
> there. Operate one-shot without asking questions; when in doubt, decide
> and document the decision in `instance/.generated/dna-gaps.md`. Produce
> all three required deliverables.

That's it. The blueprint's `AGENTS.md` does the rest of the instruction
work.

While the agent runs, **don't read its output stream**. It contaminates
the post-run analysis. Only intervene if there's a fatal error stopping
execution.

## Step 4 — Inspect the output

When the agent finishes, you have three deliverables:

1. **`generated/dist/`** — the built site. Run `cd generated && npm run dev`
   to view it locally, or `npm run build` to produce a static bundle.
2. **`instance/.generated/regeneration-report.md`** — what the agent did,
   how the must-have checklist scored, Lighthouse numbers, judge scores.
3. **`instance/.generated/dna-gaps.md`** — every place the blueprint
   was ambiguous and the agent had to decide. The most valuable file.

**Open the site BEFORE reading the reports.** Navigate it for two minutes:
home, main pages, change language, click around. Notice what feels off,
what surprises you. Those first impressions are signal you cannot
recover after reading the agent's self-assessment.

## Step 5 — Decide what to do with the regeneration

Three honest possibilities:

### "It's good enough"

Deploy it. The reports become your reference. Replace placeholder
integration IDs (CoverManager, Tally, etc.) with real ones, swap
`https://yoursite.example` for your real domain in
`instance/config/site.yaml`, and ship.

### "It's mostly right but X is wrong"

Look at `dna-gaps.md` first. Did the agent flag X as a gap? Then the
fix is in the blueprint, not in editing generated code. Tighten the
species, regenerate.

If the agent didn't flag X, then either the blueprint was clear and the
agent ignored it (a regression to report) or X is something the
blueprint doesn't cover at all (a contribution opportunity).

### "It's not what I wanted"

Don't edit `generated/` to fix it. That defeats the point of
regeneration. Either:

- **The instance was wrong** — your `brand.md` was generic, your content
  was thin. Fix the instance, regenerate.
- **The blueprint was wrong** — the species didn't say what you needed.
  Either fork the blueprint and modify the species for your purposes,
  or open an issue/PR upstream.

## Step 6 — Deploy

The blueprint produces a static site. Deploy it anywhere that serves
static files: Cloudflare Pages, Vercel, Netlify, GitHub Pages, an S3
bucket, your own server.

Replace `site_url` in `instance/config/site.yaml` with your real
domain before deploying — placeholder domains break canonical URLs and
SEO.

## Re-running the regeneration later

When the framework upgrades, the agent improves, or you want to change
something fundamental:

```bash
rm -rf generated/* generated/.[!.]* 2>/dev/null
rm -rf instance/.generated/*
# (run the agent again)
```

Your instance survives. The code is rewritten. That's the whole point.

## What you don't need to do

- You don't need to learn the framework deeply. The agent handles it.
- You don't need to touch generated code unless you genuinely want to
  customize beyond what the blueprint allows.
- You don't need to maintain dependencies — when you regenerate, the
  agent uses current versions.

## Troubleshooting

**The agent says it can't find a file.** Confirm you ran it from the
blueprint root (`blueprints/<name>/`), not from the repo root. The
working directory matters.

**The build fails.** Read the regeneration report — the agent should have
caught it. If not, the issue is either an agent bug (try a different
model) or a stack-environment mismatch (Node version, OS-specific
packages).

**The site looks generic.** Almost always, the brand.md is generic.
Re-read it from the visitor's perspective: would someone who'd never
heard of this place feel a specific atmosphere? If not, the brand
description needs more voice.

**The agent simplified silently** (e.g., made a CTA navigate when the
species asked for a modal). This is real and well-documented; tighten
the relevant species rule, regenerate. The `dna-gaps.md` file usually
flags it openly.

## Going further

- Submit your regeneration as an `examples/` contribution.
- If you found a recurring gap, propose tightening the species via PR.
- If you regenerated with a different agent and got different results,
  share that. Inter-agent variance is the most informative signal in
  this whole project.
