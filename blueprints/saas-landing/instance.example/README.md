# Personalize for your SaaS product

This folder is **Loomspark**, a fictional incident response tool. It
exists to show what a fully fleshed-out instance looks like and to
serve as a starting template.

## Don't edit this folder

`instance.example/` stays as reference. Create your own:

```bash
cp -r instance.example instance
```

The agent reads `instance/` if it exists; falls back to `instance.example/`.

## What to edit and in what order

For your own `instance/`, edit in this order. Fifteen minutes for a
working version; thirty for a careful one.

### 1. `brand.md` — identity (highest leverage)

The agent derives visual tokens from this. If `brand.md` is generic, the
landing will be generic. Use Loomspark as reference for structure.
Useful sections: name, what the product is, who it's for, voice (with
do/don't lists), what it is NOT, visual references, suggested palette
and typography, the brand test.

**The brand test** is the single most important sentence in the whole
instance. Write a concrete scenario where a real visitor opens the
landing and decides in under 10 seconds. If that scenario isn't crisp,
the page won't convert.

### 2. `content/product.yaml` — positioning

Validated against `species/contracts/product.schema.json`.

Required:
- `name`, `tagline`, `category`, `audience.primary`.
- `problem` and `value_proposition` (headline + body each).
- `how_it_works` (2-4 steps).
- `features` (3-6 items, each with title + outcome).
- `primary_cta` (label + destination URL).

Three places people get stuck:

- **Audience specificity.** "Modern teams" and "growing companies" are
  not audiences. "Senior engineers on call at SaaS companies between
  30 and 200 engineers" is. The species enforces this in C4.
- **Feature outcomes.** The `outcome` field is the user's benefit, not
  the feature's mechanics. "Cut alert noise by 40%" beats "Real-time
  alert deduplication".
- **CTA labels.** Verb-led actions only. "Start free trial", "Book a
  demo", "See live pricing". Not "Get started" or "Learn more".

### 3. `content/pricing.yaml` — pricing

Validated against `species/contracts/pricing.schema.json`.

Each plan has: `id`, `name`, `tagline`, `price` (or `free: true` or
`contact_only: true`), `features`, `cta`.

- At most one plan can be marked `recommended: true`.
- Annual/monthly toggle is optional. If you want it, declare both
  `monthly` and `annual_monthly_equivalent`.
- Free plans use `free: true`. Don't disguise them as "Starter" with a
  $0 price.
- Enterprise/contact plans use `contact_only: true`. Don't write fake
  prices.

If you don't want to show pricing, leave `plans: []`. The pricing
section is omitted entirely.

### 4. `content/social-proof.yaml` — what's true

Validated against `species/contracts/social-proof.schema.json`.

**Render only what you actually have.** All four arrays are optional.
Empty arrays mean the corresponding sub-section is omitted, NOT
filled with fake content. The species enforces this in C6.

If you have real customer logos: declare them.
If you don't: leave `customer_logos: []`. Do not inflate.

### 5. `config/site.yaml` — domain

```yaml
site_url: "https://yourproduct.com"
```

If you don't have a domain yet, leave a `*.example` and the agent will
flag it as placeholder in the regeneration report.

### 6. `config/i18n.yaml` — languages

Most SaaS landings are EN-only. The default. If you want multi-locale,
add to `locales` and switch `url_strategy` to `prefix`.

### 7. `config/integrations.yaml` — third parties

- **Analytics:** Plausible by default. If using a different provider,
  see `species/integrations/analytics.md`. To disable analytics
  entirely: `provider: none`.
- **Demo booking:** Optional. If you don't offer demos, leave
  `enabled: false`.

### 8. `overrides.md`

Empty by default. Document divergences from the species here when you
genuinely need them.

## What NOT to touch

- `.generated/` — agent's output area.
- `species/`, `stack/` — these are NOT the instance.

## Quick validation before launch

1. Is `brand.md` written in your voice, with do/don't word lists?
2. Is `audience.primary` specific (named role, named team size)?
3. Are feature `outcome` fields written in user benefit language?
4. Are CTA labels verb-led actions?
5. Does `social-proof.yaml` contain only true claims?
6. Is `site_url` your actual domain (or knowingly placeholder)?

If yes to all, run the agent.
