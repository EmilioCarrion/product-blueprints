# Stack: Conventions

## Repository layout

```
blueprints/event-microsite/
├── README.md
├── AGENTS.md
├── species/
├── stack/
├── instance/
│   ├── README.md
│   ├── brand.md
│   ├── content/
│   │   ├── event.yaml
│   │   ├── agenda.yaml
│   │   ├── speakers.yaml
│   │   └── faq.yaml         # optional
│   ├── photos/              # speaker photos
│   ├── config/
│   │   ├── site.yaml
│   │   ├── i18n.yaml
│   │   └── integrations.yaml
│   ├── overrides.md
│   └── .generated/
│       ├── brand.tokens.yaml
│       ├── og-image.png
│       ├── regeneration-report.md
│       └── dna-gaps.md
├── instance.example/        # reference: NorthLatitude 2027
└── generated/
    ├── src/
    │   ├── components/
    │   │   ├── Header.astro
    │   │   ├── Hero.astro
    │   │   ├── Countdown.astro
    │   │   ├── About.astro
    │   │   ├── Agenda.astro
    │   │   ├── Speakers.astro
    │   │   ├── Venue.astro
    │   │   ├── FAQ.astro
    │   │   ├── Registration.astro
    │   │   ├── ArchiveBanner.astro
    │   │   ├── Footer.astro
    │   │   └── ConsentBanner.astro
    │   ├── layouts/
    │   │   └── BaseLayout.astro
    │   ├── pages/
    │   │   ├── index.astro
    │   │   ├── privacy.astro
    │   │   ├── code-of-conduct.astro    # optional
    │   │   └── 404.astro
    │   ├── content/
    │   │   └── config.ts
    │   ├── lib/
    │   │   ├── consent.ts
    │   │   ├── jsonld.ts            # Event schema
    │   │   ├── ics.ts               # .ics generation
    │   │   ├── time.ts              # timezone helpers
    │   │   └── og-image.ts
    │   └── styles/
    │       └── global.css
    ├── public/
    │   ├── og-image.png
    │   ├── event.ics
    │   ├── speakers/                # generated WebP versions
    │   ├── favicon.ico
    │   ├── robots.txt
    │   └── sitemap.xml
    ├── dist/
    └── package.json + configs
```

## Component naming

PascalCase, one per file, top-level under `components/`.

## Image conventions

- Speaker photos under `instance/photos/` get processed at build time
  to WebP + width variants and copied to `generated/public/speakers/`.
- Each photo: width/height attributes on `<img>` to prevent CLS.

## Content rendering pattern

Standard pattern: YAML → Astro Collection (Zod-validated) → component
templates → translation helper for i18nString fields.

## Special: build-mode detection

`src/lib/buildMode.ts` exports a function that reads
`event.dates.end_at` (with timezone) and returns:

```
'pre-event' | 'event-day' | 'archive'
```

Components use this to render the right variant. The mode is also
written to the regeneration report.

## Testing surface

- Build smoke test
- Schema validation
- Lighthouse run
- .ics file validity check (parse-back test)
- Time element validity (every `<time>` has parseable datetime)
