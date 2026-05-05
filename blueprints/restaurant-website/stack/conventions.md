# Stack: Conventions

Project structure and naming conventions. The agent generates the
implementation following these conventions exactly.

## Repository layout (after generation)

The blueprint folder is split in two regions: the DNA (human-edited
input — `species/`, `stack/`, `instance/`) and `generated/` (agent-
written output). Paths below reflect this.

```
blueprints/restaurant-website/
├── README.md
├── AGENTS.md
├── species/                          # invariant
├── stack/                            # fixed technical decisions
├── instance/                         # this restaurant's data (your copy)
│   ├── README.md                     # how to personalize
│   ├── brand.md
│   ├── content/
│   ├── config/
│   ├── overrides.md
│   └── .generated/                   # agent-derived artifacts
│       ├── brand.tokens.yaml
│       ├── gallery/
│       │   ├── manifest.yaml
│       │   └── *.webp
│       ├── regeneration-report.md
│       └── dna-gaps.md
├── instance.example/                 # reference instance — Mòs
│   └── ...                           # do not edit; copy to instance/
└── generated/                        # output — agent writes here
    ├── src/
    │   ├── components/
    │   ├── layouts/
    │   ├── pages/
    │   │   ├── index.astro           # redirects to /{default-locale}/
    │   │   ├── [...locale]/
    │   │   │   ├── index.astro       # home
    │   │   │   ├── menu.astro
    │   │   │   ├── reservar.astro    # ES
    │   │   │   ├── book.astro        # EN
    │   │   │   ├── contacto.astro    # ES
    │   │   │   ├── contact.astro     # EN
    │   │   │   ├── historia.astro    # ES (about/story)
    │   │   │   └── about.astro       # EN
    │   │   └── 404.astro
    │   ├── content/
    │   │   ├── config.ts             # Zod schemas mirroring contracts
    │   │   └── ...
    │   ├── i18n/
    │   │   ├── ui.json               # static UI strings (button labels)
    │   │   └── helpers.ts
    │   ├── lib/
    │   │   ├── consent.ts
    │   │   ├── jsonld.ts
    │   │   └── ...
    │   └── styles/
    │       └── global.css
    ├── public/
    │   ├── gallery/                  # copied from instance/.generated/gallery/
    │   ├── fonts/
    │   ├── favicon.ico
    │   ├── robots.txt
    │   └── sitemap.xml               # generated
    ├── dist/                         # build output
    ├── astro.config.mjs
    ├── tailwind.config.ts
    ├── tsconfig.json
    ├── package.json
    └── package-lock.json
```

The agent's working directory for build commands is `generated/`. All
references in this document to `src/`, `public/`, `dist/`,
`package.json` etc. resolve under `generated/`. References to
`species/`, `stack/`, `instance/` resolve at the blueprint root.

Note: ES and EN page slugs differ. The locale switcher uses a slug map
(see below).

## Slug mapping for locale-aware URLs

Some pages have language-specific slugs. The agent must implement and
maintain a slug map:

```ts
// src/i18n/slugs.ts
export const slugMap = {
  home:        { es: "",          en: ""        },
  menu:        { es: "menu",      en: "menu"    },
  reservation: { es: "reservar",  en: "book"    },
  contact:     { es: "contacto",  en: "contact" },
  story:       { es: "historia",  en: "about"   },
  privacy:     { es: "privacidad", en: "privacy" },
  notfound:    { es: "404",       en: "404"     },
};
```

The locale switcher uses this map to translate the current page slug to
the target locale's slug. URL-not-found in target locale: fall back to
locale home (`/en/`).

## Component naming

- `PascalCase` for component file names: `MenuCategory.astro`, `Hero.astro`.
- One component per file.
- Layout components in `src/layouts/`: `BaseLayout.astro`,
  `PageLayout.astro`.
- Page components in `src/pages/` correspond 1:1 to URLs.
- Components used in only one page can live next to it
  (`pages/menu/_components/Dish.astro` — the `_` prefix tells Astro not
  to route them).

## Style conventions

- Each `.astro` component has its styles in its own `<style>` block when
  not expressible cleanly in Tailwind classes; Tailwind is preferred.
- No global utility classes beyond Tailwind's. Do not invent
  `.btn-primary` etc. as global classes; either use Tailwind's
  `@apply` in a component-scoped style or compose Tailwind classes in
  templates.
- Color tokens: always reference via CSS custom properties or Tailwind
  config keys. Never hardcode hex values in components.

## Image conventions

- Use Astro's `<Image>` (or `<Picture>` for art-directed) component.
- Always specify `width` and `height` (taken from `manifest.yaml`).
- Always provide `alt`. Decorative: `alt=""`.
- Default loading: `lazy`, except for above-the-fold hero images
  (`loading="eager"` and `fetchpriority="high"`).

## Content rendering pattern

Content goes through this flow:

1. `instance/content/*.yaml` — source.
2. Astro Content Collection loader copies/reads into `src/content/`.
3. Zod schema validates (mirrors `species/contracts/`).
4. Page templates iterate the validated content via
   `getCollection(...)` / `getEntry(...)`.
5. Translatable strings are rendered through the `t(field, locale)`
   helper.

## i18n string source split

Two sources of localized strings:

1. **Content strings** (menu items, story, restaurant info): live in
   `instance/content/*.yaml` as i18n objects.
2. **UI strings** (button labels, "Open in Maps", "Load form", error
   messages, allergen names, day names): live in
   `src/i18n/ui.json` keyed by locale, e.g.:

```json
{
  "es": {
    "nav.menu": "Carta",
    "nav.book": "Reservar",
    "nav.contact": "Contacto",
    "consent.accept": "Aceptar",
    "consent.reject": "Rechazar",
    ...
  },
  "en": {
    "nav.menu": "Menu",
    "nav.book": "Book",
    ...
  }
}
```

The agent populates `ui.json` exhaustively. Any missing key is a build
error.

## Consent module

`src/lib/consent.ts`:

- `getConsent(): 'granted' | 'denied' | 'unknown'`
- `setConsent(value): void` — persists to localStorage
- `onConsentChange(cb): unsubscribe`
- React-free, vanilla.

Components that wrap third-party widgets check consent on mount,
subscribe to changes, and toggle between pre-consent and post-consent
states reactively (without page reload).

## JSON-LD module

`src/lib/jsonld.ts`:

- `restaurantJsonLd(data, locale)` → string
- `menuJsonLd(data, locale)` → string
- `breadcrumbJsonLd(items)` → string

Each page injects the relevant JSON-LD script in its layout via
`<script type="application/ld+json">`.

## Testing surface (v1 minimum)

- **Build smoke test**: `npm run build` exits 0 and produces non-empty
  `dist/`.
- **Schema validation**: at build time, content fails fast on any schema
  violation.
- **i18n parity test**: a script asserts every translatable field has
  every active locale.
- **Lighthouse run**: scripted, results captured into the regeneration
  report.

Full Playwright e2e is out of scope for v1; record as planned for v2.
