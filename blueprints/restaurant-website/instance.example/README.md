# Personalize for your restaurant

This folder contains an example instance — **Mòs**, a fictional
Mediterranean bistro in Valencia. It exists to show what a fully
fleshed-out instance looks like and to give you a working starting point.

## Don't edit this folder

`instance.example/` stays untouched as reference. To create your own
instance:

```bash
# From the blueprint root:
cp -r instance.example instance
```

Now `instance/` is yours. Edit it, commit it (or don't, it's your repo).
The agent reads `instance/` if it exists; otherwise it falls back to
`instance.example/`.

## What to edit and in what order

Once you have your own `instance/`, edit it in this order. Fifteen
minutes for a functional version; thirty for a careful one.

### 1. `brand.md` — the identity (the most important file)

**Start here. The result depends on this more than anything else.**

It's prose, not tokens. Describe the restaurant to someone who has
never been: name, what it is, atmosphere, cooking, voice, what it
isn't. The agent derives visual tokens (palette, typography) from
this; if `brand.md` is generic, the site will be generic.

Read the Mòs version as reference. Imitate the structure, not the
content. Useful sections:

- **Name** — what it means, why you chose it.
- **What it is** — category without pretension (bistro, tavern, etc.).
- **Who likes it** — the real customer profile, not the aspirational one.
- **Atmosphere** — what the five senses feel when crossing the door.
- **Cooking** — ingredients, suppliers, what's always there, what
  rotates.
- **Voice** — words you do NOT use, words you do. With examples.
- **What it is NOT** — the genres you'd be confused with if you told
  it badly.
- **Visual references** — useful comparisons for the agent.
- **Suggested palette and typography** — optional; if the agent decides
  poorly, you decide here.

**If writing this bores you, the result will bore the visitor.** This
is the least automatable piece of the entire instance.

### 2. `content/restaurant.yaml` — practical data

Operational information, not narrative. Validated against
`species/contracts/restaurant.schema.json`.

Edit:

- `name`, `tagline` (in each active locale).
- `cuisine`, `format`, `price_range`.
- `address` — including `geo.lat` and `geo.lon` (look up your address
  in OpenStreetMap, copy the coordinates).
- `contact` — phone in E.164 format (`+34...`), email, social.
- `hours` — lunch and dinner shifts per day. Days without an entry are
  closed.
- `closed_dates` — vacations, planned holidays.
- `capacity` — seats in the dining room, terrace, private room.
- `amenities` — from the closed list in the schema.

Strings marked as `i18nString` in the schema require a value per active
locale:

```yaml
tagline:
  es: "Bistró mediterráneo en Ruzafa."
  en: "Mediterranean bistro in Ruzafa."
```

### 3. `content/menu.yaml` — the menu

Validated against `species/contracts/menu.schema.json`.

Structure: `categories` → `dishes`. Each dish has `id`, `name`,
`description`, `price`, optionally `allergens`, `tags`, `availability`,
`pairing`.

Three places where people get stuck:

- **Local names.** Dishes like "Esgarraet" or "Arròs al forn" don't
  translate — use the same name in `es` and `en`. The schema allows
  this. Translation happens in the `description`.
- **Variable prices.** For rices for two people, market price, or half
  portions, use the object form:
  ```yaml
  price:
    amount: 38
    unit:
      es: "para 2 personas"
      en: "for 2 people"
  ```
- **Allergens.** The list in the schema is the EU 14. Don't invent
  values outside that list or the build fails.

If your menu has **fixed menus** (tasting, executive, group), add them
in the `menus` section (not `categories`).

### 4. `content/story.yaml` — the story page

Prose per locale. Structure:

- `title` — page header.
- `intro` — first paragraph, the hook.
- `sections` — thematic blocks (the name, the cooking, the dining
  room, the neighborhood...). Each with `id`, `heading`, `body`.
- `closing_cta` — text of the button at the end of the page.

**Write it in first person plural ("we"), without overselling.** If
`brand.md` says "we don't use *gastronomic experience*", don't use it
here either.

### 5. `config/site.yaml` — canonical URL

One line: your production domain. All canonical URLs, OG, sitemap and
JSON-LD derive from this.

```yaml
site_url: "https://yourrestaurant.com"
```

If you don't have a domain yet, leave a `*.example` and the agent will
know it's a placeholder.

### 6. `config/i18n.yaml` — languages

Defines which languages you activate and how they're routed.

- `locales` — list of codes (`es`, `en`, `ca`, `fr`...).
- `default` — the one served at `/`.
- `url_strategy` — `prefix` (recommended: `/es/...`, `/en/...`).

If you only want one language, `locales: [es]` and nothing else. The
multi-language system disables itself.

### 7. `config/integrations.yaml` — third parties

IDs of external services:

- `reservations.restaurant_id` — your CoverManager ID (or whatever your
  provider uses).
- `forms.contact.form_id` — your Tally ID.
- `maps.style` — `voyager` (light) or `dark-matter` (dark). Coherent
  with the atmosphere of `brand.md`.
- `stock_photos` — Pixabay by default. If you have real photos, you'll
  change this later (v0.2+).

**To start testing** without real accounts, leave the placeholder IDs.
Integrations will render but not respond — that exercises the mechanics
(consent gate, fallbacks) without needing to configure anything.

### 8. `overrides.md` — only if the species pinches

Document where you **deliberately** diverge from `species/` rules. For
example: "the species says max two typefaces, but our restaurant uses
three because...".

If you never need it, better. The default rule: if you fight the
species, first ask whether the species is wrong. If after thinking you
still need the divergence, document it here with justification.

## What NOT to touch

- **`.generated/`** — the agent writes there: derived tokens, gallery
  manifest, regeneration reports. If you edit it by hand, it's lost on
  the next run.
- **`species/`** and **`stack/`** — these are NOT the instance. If you
  think something in `species/` should change, edit it deliberately
  and document it in your repo's CHANGELOG. But that's not what you
  do when instantiating for a new restaurant.

## Quick validation before launching

Before handing the repo to the agent:

1. Did you fill in `brand.md` with your own voice, not generic prose?
2. Does each `i18nString` in the schema have an entry in each active
   locale?
3. Is `site_url` consistent?
4. Are integration IDs placeholder or real? (both are valid — just be
   conscious.)
5. Does the description in `instance/brand.md` and the data in
   `restaurant.yaml` belong to the **same restaurant**? (it's absurd
   but it happens: instance copied from Mòs and data changed halfway.)

If all that's right, launch the agent. If something isn't, the
resulting site will tell you.
