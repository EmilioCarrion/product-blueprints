# Personalize for your info product

This folder is **Writing for Engineers**, a fictional self-paced
course. It exists as reference and starting template.

## Don't edit this folder

```bash
cp -r instance.example instance
```

The agent reads `instance/` if it exists; falls back to
`instance.example/`.

## What to edit and in what order

Once you have your own `instance/`, edit it in this order. Twenty
minutes for a working version; an hour if you take it seriously.

### 1. `brand.md` — identity (highest leverage)

Same role as in other blueprints. The agent derives visual tokens from
this. Generic prose produces a generic landing.

Useful sections to write: name, what it is, who it's for, who it's
NOT for, voice (with do/don't word lists), what it is NOT, visual
references, suggested palette and typography, the brand test.

### 2. `content/product.yaml` — positioning, audience, outcomes

Validated against `species/contracts/product.schema.json`.

Required:
- `name`, `tagline`.
- `format` — pick from the enum (self-paced-course, cohort-course,
  book, paid-newsletter, workshop-series, membership). The agent uses
  this to choose the JSON-LD schema.
- `audience.fit` — who this is FOR (specific).
- `audience.not_fit` — who this is NOT for. Strongly recommended; this
  is your disqualification half on the landing.
- `outcomes` — 3-7 verbs-led outcomes. Each describes what the student
  will be able to DO.
- `instructor` — name, photo path, bio with concrete credibility
  markers.
- `primary_cta` — label and destination.
- Optional: `format_details`, `preview_video`, `money_back`.

Three places people get stuck:

- **Outcomes that aren't verbs.** "Become a better writer" is a
  feeling, not an outcome. "Cut your draft length by 30-50% without
  losing substance" is an outcome.
- **Audience too broad.** "Modern professionals" is not an audience.
  "Engineers with 4+ years of experience who write design docs
  regularly" is.
- **Instructor bio too generic.** Specific company names, specific
  publications, specific years beat "industry leader" every time.

### 3. `content/curriculum.yaml` — what's inside

Validated against `species/contracts/curriculum.schema.json`.

Each module has: `id`, `title`, `summary`, optional `duration`,
optional `lessons`.

Concrete titles. "Module 3: Writing the design doc" beats "Module 3:
Going Deeper".

For curricula with > 6 modules, the agent will collapse them by
default — so the visitor sees the structure and expands what
interests them.

### 4. `content/pricing.yaml` — tiers

Validated against `species/contracts/pricing.schema.json`.

1-2 tiers. More requires `overrides.md` justification.

If you offer early-bird pricing, declare:
- `early_bird.active: true`
- `early_bird.deadline` — ISO 8601 with timezone.
- `early_bird.applies_to` — list of tier IDs.
- A `regular` price on each affected tier so the page can show
  "was X / now Y".

The countdown the page shows reflects the real deadline. The species
explicitly forbids reset-on-reload countdowns.

If you offer payment plans, declare them per tier under
`price.payment_plan`. Both one-time and installment prices show in the
tier card.

### 5. `content/social-proof.yaml` — what's true

Validated against `species/contracts/social-proof.schema.json`.

**Render only what you actually have.** All three arrays are optional.
Empty arrays mean the corresponding sub-section is omitted.

- Testimonials require at minimum: quote + author name + context (role
  / cohort / company). `verify_url` recommended.
- Student counts require an `as_of` date.
- Press mentions require an article URL.

Anonymous testimonials are not rendered. Inflated counts are forbidden.

### 6. `content/faq.yaml` — friction points

Validated against `species/contracts/faq.schema.json`.

5-12 questions ideal. The species expects these topics covered (add
them if missing): who-it's-for, time commitment, delivery format,
access duration, refund policy, payment options.

Answers should be specific, not evasive. "Email us" is not an answer
— it's a deflection.

### 7. `config/site.yaml` — domain

Your production URL.

### 8. `config/i18n.yaml` — languages

Most info products are EN-only. Default. Add locales if needed.

### 9. `config/integrations.yaml` — third parties

- **Checkout** — destinations per tier ID. Default link-out.
  Stripe, Gumroad, Lemon Squeezy, Podia, Maven, custom URL.
- **Analytics** — Plausible by default.

### 10. `overrides.md`

Empty unless you have a deliberate divergence to document.

## What NOT to touch

- `.generated/` — agent's territory.
- `species/`, `stack/` — these are NOT the instance.

## Quick validation before launch

1. Brand voice in `brand.md` concrete and opinionated?
2. `audience.fit` and `audience.not_fit` both filled in?
3. Outcomes are verb-led and specific?
4. Instructor bio includes specific credibility markers?
5. Curriculum module titles describe what's covered, not generic?
6. If early-bird active: deadline is real, applied_to is correct?
7. Testimonials have at minimum name + context?
8. FAQ covers the top 5-7 friction points before checkout?
9. `site_url` is your real domain (or knowingly placeholder)?

If yes to all, run the agent.
