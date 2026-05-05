# Stack: Conventions

## Repository layout

```
blueprints/info-product-landing/
├── README.md
├── AGENTS.md
├── species/
├── stack/
├── instance/
│   ├── README.md
│   ├── brand.md
│   ├── content/
│   │   ├── product.yaml
│   │   ├── curriculum.yaml
│   │   ├── pricing.yaml
│   │   ├── social-proof.yaml
│   │   └── faq.yaml
│   ├── photos/                  # instructor + testimonial photos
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
├── instance.example/            # reference: Writing for Engineers
└── generated/
    ├── src/
    │   ├── components/
    │   │   ├── Header.astro
    │   │   ├── Hero.astro
    │   │   ├── Audience.astro
    │   │   ├── Curriculum.astro
    │   │   ├── Outcomes.astro
    │   │   ├── Instructor.astro
    │   │   ├── Testimonials.astro
    │   │   ├── Pricing.astro
    │   │   ├── EarlyBirdCountdown.astro
    │   │   ├── FAQ.astro
    │   │   ├── FinalCTA.astro
    │   │   ├── Footer.astro
    │   │   └── ConsentBanner.astro
    │   ├── layouts/
    │   │   └── BaseLayout.astro
    │   ├── pages/
    │   │   ├── index.astro
    │   │   ├── privacy.astro
    │   │   ├── terms.astro
    │   │   ├── refund-policy.astro    # if money_back offered
    │   │   └── 404.astro
    │   ├── content/
    │   │   └── config.ts
    │   ├── lib/
    │   │   ├── consent.ts
    │   │   ├── jsonld.ts        # Course / Book / Product
    │   │   └── og-image.ts
    │   └── styles/
    │       └── global.css
    ├── public/
    │   ├── og-image.png
    │   ├── instructor/          # processed photos
    │   ├── favicon.ico
    │   ├── robots.txt
    │   └── sitemap.xml
    ├── dist/
    └── package.json + configs
```

## Component naming

PascalCase, one per file, top-level under `components/`.

## Image conventions

- Instructor photo and testimonial photos under `instance/photos/`
  processed at build time to WebP + width variants.
- All images get explicit width/height attributes.
- Instructor photo loads eager (above the fold candidate); others lazy.

## Content rendering pattern

Standard YAML → Zod → component pattern. Translation helper for
i18nString fields.

## JSON-LD schema selection

`src/lib/jsonld.ts` exports a function that picks the right schema
based on `product.format`:

```typescript
function buildJsonLd(product: Product, pricing: Pricing): unknown {
  switch (product.format) {
    case "self-paced-course":
    case "cohort-course":
      return buildCourseSchema(product, pricing);
    case "book":
      return buildBookSchema(product, pricing);
    default:
      return buildProductSchema(product, pricing);
  }
}
```

## Testing surface

- Build smoke test
- Schema validation
- Lighthouse run
- Forbidden-phrase grep against rendered HTML
- JSON-LD validation against schema.org reference (light validation
  in v0.1: required fields present, types correct)
