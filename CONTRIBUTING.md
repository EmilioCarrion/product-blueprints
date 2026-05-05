# Contributing

Thanks for considering contributing to `product-blueprints`. The library
grows by people adding new blueprints, refining existing species, and
sharing their regeneration outputs as evidence.

## Three ways to contribute

1. **Add a new blueprint** — propose a new genre of product (portfolio,
   landing page, event microsite...).
2. **Improve an existing blueprint** — refine a species, add a missing
   integration, fix a contract, sharpen a quality rule.
3. **Submit a regeneration as example** — show us what your agent built
   from a blueprint. This is the most valuable contribution: real evidence.

## Adding a new blueprint

Before opening a PR, **open an issue first** describing:

- What product genre the blueprint produces.
- Why it deserves to be a blueprint and not a template (what regenerates?).
- Who would use it.

This avoids two people writing the same blueprint in parallel and lets
the maintainer push back early if the genre is too narrow or too broad.

A blueprint should follow the structure documented in
[`docs/anatomy.md`](./docs/anatomy.md):

```
blueprints/<your-blueprint>/
├── README.md
├── AGENTS.md
├── species/
│   ├── capabilities.md
│   ├── quality.md
│   ├── rationale.md
│   ├── contracts/*.json
│   ├── integrations/*.md
│   └── eval/
│       ├── must-have.yaml
│       ├── judge-prompts.md
│       └── lighthouse-thresholds.yaml
├── stack/
│   ├── technical.md
│   ├── conventions.md
│   └── components.md
└── instance.example/
    ├── README.md
    ├── brand.md
    ├── content/
    ├── config/
    └── overrides.md
```

The species is the hard part. The stack and instance.example follow.
Look at `restaurant-website/` as the reference implementation; copy the
structure, fill in the meaning.

## Quality bar for new blueprints

A blueprint is mergeable when:

- It has been used to regenerate at least one real product (or a serious
  fictional one — see Mòs in `restaurant-website/instance.example/`).
- The regeneration was run by at least one agent end-to-end and produced
  a deployable result.
- The species enumerates capabilities with verifiable acceptance criteria,
  not just prose.
- The contracts are valid JSON Schemas.
- The eval folder includes a working must-have checklist.
- A real example regeneration is in `examples/` showing the output.

If your blueprint is at v0 and you want feedback before reaching that
bar, open it as a draft PR.

## Improving an existing blueprint

Fair game:

- Tightening a quality rule that the agent violated in a real run.
- Adding an integration option (alternative reservation system,
  alternative analytics).
- Fixing a contract error.
- Translating an instance.example to another locale.

Out of scope without prior discussion:

- Changing the stack (those are deliberate fixed decisions per blueprint).
- Restructuring the three-layer model.

If you ran a regeneration and found a gap in the species, **describe the
gap** in the issue or PR — the gap is the value, not just the fix.

## Submitting a regeneration example

In `examples/` we collect actual outputs from blueprint regenerations.
This is what convinces newcomers that the system works.

To submit one:

1. Fork the repo, instance the blueprint, run an agent.
2. Add a folder under `examples/<blueprint>/<your-instance-name>/`.
3. Include: the built site (or a hosted link), the
   `regeneration-report.md`, the `dna-gaps.md`, and which agent + model
   you used.
4. Write a short README with: name, agent used, time taken, anything
   surprising that happened.

You don't need permission to do this; just open the PR.

## Style

- English for blueprints' species/stack and the repo's docs (audience is
  global).
- The `instance.example` of a blueprint can be in any language (Mòs is
  bilingual ES/EN).
- Markdown for prose. YAML for data. JSON Schema for contracts.
- Don't ship `node_modules/`, build artifacts, or secrets.

## Code of conduct

Be helpful and direct. Disagreement on technical choices is welcome;
contempt is not. The goal of this project is for more people to be able
to instantiate working software with less friction.

If something feels off, email the maintainer at
[emiliocarrion.com](https://emiliocarrion.com) rather than escalating
publicly.
