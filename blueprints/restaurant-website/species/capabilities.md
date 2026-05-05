# Capabilities

What a restaurant website **must** be able to do. Each capability has
acceptance criteria that are objectively verifiable. If a criterion is not
verifiable, it does not belong here — it belongs in `quality.md` or
`rationale.md`.

The agent must satisfy every capability marked **MUST**. Capabilities marked
**SHOULD** are strongly recommended; deviation requires justification in
the regeneration report.

---

## C1. Identity recognition (MUST)

A first-time visitor must understand within 10 seconds:

- The name of the restaurant.
- What kind of restaurant it is (cuisine + format: bistro / fine dining /
  casual / etc.).
- The general atmosphere or positioning.

**Acceptance criteria:**

- `<title>` and `<h1>` of the home page contain the restaurant name.
- Above the fold of the home page, there is a tagline or hero text that
  communicates cuisine + format.
- The hero section has at least one visual element (image or strong
  typographic treatment) that conveys atmosphere consistent with
  `instance/brand.md`.

---

## C2. Practical information access (MUST)

Location, hours, phone, and email must be reachable in **at most 2 clicks**
from any page.

**Acceptance criteria:**

- A persistent footer or header contains, at minimum: address (or short
  form), phone, link to a "Contact" or "Visit us" page.
- A dedicated page (`/contact`, `/visit`, or equivalent) contains: full
  address, phone, email, hours of operation by day of week, and an
  **interactive map** (see `species/integrations/maps.md`).
- "Interactive map" means an actual Leaflet (or equivalent) tile map
  rendering after consent — not a text address with an "Open in OSM"
  link as the post-consent state. Pre-consent fallback to the textual
  block is acceptable; post-consent fallback to the textual block is a
  failure of this criterion.
- Hours must distinguish service shifts (lunch / dinner) when applicable.
- Closed days must be visually distinct, not just absent.

---

## C3. Menu consultation (MUST)

The visitor must be able to see what the restaurant serves before deciding
to visit.

**Acceptance criteria:**

- A `/menu` page (or equivalent) lists all dishes from
  `instance/content/menu.yaml`.
- Each dish displays: name, description (if present), price, allergens
  (if present).
- Dishes are grouped by the categories declared in the data.
- Allergens use a recognizable visual notation (icons + tooltip, or a
  legend at the top of the menu).
- If the menu data marks a dish as `availability: seasonal` or
  `availability: rotating`, the UI surfaces this state.

---

## C4. Reservation (MUST)

A visitor must be able to start a reservation flow from any page in the
site.

**Acceptance criteria:**

- A "Reserve" / "Reservar" CTA is present in the persistent header on
  every page.
- The CTA leads to the integration declared in
  `instance/config/integrations.yaml` under `reservations`.
- The integration is implemented per `species/integrations/reservations.md`,
  including the consent gate and the fallback to phone reservation.
- The fallback (phone number, with `tel:` link) is reachable even if the
  integration fails to load within 5 seconds.

---

## C5. Direct contact for non-reservation queries (MUST)

For events, group bookings, allergy concerns, press, or partnerships, the
visitor must be able to send a message without using the reservation flow.

**Acceptance criteria:**

- A `/contact` page (or section) contains the form integration declared
  in `instance/config/integrations.yaml` under `forms`.
- The integration is implemented per `species/integrations/forms.md`.
- The page also exposes email and phone as alternative channels.

---

## C6. Organic findability (MUST)

The site must be discoverable via search engines for relevant local
queries.

**Acceptance criteria:**

- Every page has a unique, descriptive `<title>` and `<meta name="description">`.
- Every page emits a `<link rel="canonical">` whose URL is derived from
  `instance/config/site.yaml` → `site_url` plus the page path. Agents
  must read `site_url` from that file and not hardcode example domains
  in templates.
- The home page emits a valid `schema.org/Restaurant` JSON-LD block
  containing: name, address (PostalAddress), telephone, openingHoursSpecification,
  servesCuisine, priceRange, image, url. The `url` and `image` fields
  derive from `site_url`.
- Every menu category page (or the menu page itself) emits a valid
  `schema.org/Menu` JSON-LD block.
- Open Graph meta tags are present on every page (`og:title`,
  `og:description`, `og:image`, `og:url`, `og:type`, `og:locale`).
  `og:url` and `og:image` derive from `site_url`.
- A `sitemap.xml` is generated, including alternate language versions.
  All URLs in the sitemap derive from `site_url`.
- A `robots.txt` allows indexing of the public site and references the
  sitemap (whose URL also derives from `site_url`).

---

## C7. Multi-language with parity (MUST)

The site must serve every page in every active locale declared in
`instance/config/i18n.yaml` with full content parity (no missing strings,
no orphan pages).

**Acceptance criteria:**

- For every page in the default locale, an equivalent page exists in every
  other active locale.
- URL strategy follows `instance/config/i18n.yaml` (default: `prefix`,
  e.g. `/es/menu`, `/en/menu`).
- Every page emits `<link rel="alternate" hreflang="...">` for every
  active locale plus `x-default`.
- Every page emits `<html lang="...">` matching the active locale.
- A locale switcher is present in the persistent header or footer,
  visible without interaction (no hidden menus on desktop).
- The switcher preserves the current page when switching locale (e.g.
  `/es/menu` ↔ `/en/menu`, not `/es/menu` → `/en/`).
- Third-party widgets are configured in the active locale where the
  integration supports it (see `species/integrations/`).
- Build fails (or evaluation fails) if any translatable string is missing
  in any active locale.

---

## C8. Accessibility (MUST)

WCAG 2.1 AA as a hard floor.

**Acceptance criteria:**

- Color contrast meets WCAG AA for all text.
- Every interactive element is keyboard-reachable and has a visible
  focus state.
- Every image has an `alt` attribute (decorative images: `alt=""`).
- Form fields have associated labels.
- Heading hierarchy is monotonic (no `<h3>` without an `<h2>` ancestor).
- The locale switcher is operable with keyboard.
- Skip-to-content link present at the top of the page.
- No content depends on color alone (e.g. allergens use icons + text,
  not red dots).

---

## C9. Performance (MUST)

Core Web Vitals in the green for the home page on a simulated mid-tier
mobile + Slow 4G connection. Specific thresholds in
`species/eval/lighthouse-thresholds.yaml`.

**Acceptance criteria:**

- Lighthouse Performance ≥ 90 (mobile, default settings).
- LCP ≤ 2.5s.
- CLS ≤ 0.1.
- INP ≤ 200ms.
- Total JS shipped on the home page (excluding deferred third-party
  widgets): ≤ 100 KB gzipped.
- Images served in modern formats (WebP or AVIF) with appropriate
  dimensions.

---

## C10. Privacy and consent (MUST)

No third-party JavaScript loads before the user explicitly consents.

**Acceptance criteria:**

- On first visit, no requests to third-party domains beyond what is
  necessary for the page itself (own domain + same-origin assets).
- A consent banner is shown on first visit, with at minimum: accept,
  reject, granular options.
- Until consent is granted, third-party widgets (reservations, maps,
  forms, analytics) display a pre-consent fallback (see each integration
  file).
- Consent state is persisted (localStorage or cookie).
- A "Cookies" / "Privacy" link in the footer reopens the consent panel.
- A `/privacy` page exists with the legally required information for
  the operating jurisdiction (Spain → LSSI + RGPD basics).

---

## C11. Story / brand expression (SHOULD)

A page or section dedicated to the brand story, philosophy, team, or
sourcing.

**Acceptance criteria:**

- Either a dedicated `/about` (or `/historia`, `/nosotros`) page exists,
  or the home page has a substantial brand section below the fold.
- The content is sourced from `instance/content/story.yaml`.
- The visual treatment is consistent with the brand description in
  `instance/brand.md`.

---

## C12. Gallery (SHOULD)

Visual representation of the space, food, and atmosphere.

**Acceptance criteria:**

- At minimum, hero images on home + about pages, and one image per menu
  category (or one composite image for the menu page).
- Images are sourced via `species/integrations/stock-photos.md`.
- Image selection respects coherence rules in that file.
- Alt text describes the image content, not just "Mòs interior".

---

## C13. 404 and error states (SHOULD)

A custom 404 page that stays on-brand.

**Acceptance criteria:**

- `/404` page exists, branded, with at minimum: link to home, link to
  reservations, link to menu.
- The 404 page is available in every active locale.
