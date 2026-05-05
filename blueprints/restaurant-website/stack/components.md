# Stack: Components

Canonical component patterns. The agent SHOULD use these as reference
shapes; deviation is allowed where the brand or content makes a different
shape clearly better, with the deviation noted in the regeneration report.

These are not implementation specs — they are intent specs.

---

## Layout: BaseLayout

Every page extends a base layout that provides:

- `<html lang>` set to current locale.
- `<head>` with: title, description, canonical, hreflang for all locales,
  Open Graph, JSON-LD slot, favicon, font preload.
- Skip-to-content link.
- Persistent header (see Header).
- Slot for page content.
- Persistent footer (see Footer).
- Consent banner (see ConsentBanner).

## Component: Header

Persistent across all pages. Mobile and desktop responsive.

Contents:
- Restaurant name as a link to `/{locale}/`.
- Primary nav: Menu, Story, Contact (each routed via slug map).
- Secondary CTA: **Reservar / Book** — visually emphasized; this is the
  conversion target.
- Locale switcher.

Mobile: collapsible nav behind a button; CTA always visible.

## Component: Hero (home)

Full-bleed image background or large image side-by-side with copy.

- Restaurant name (or logo if provided).
- Tagline (from `restaurant.tagline`).
- Two CTAs: primary "Reservar / Book", secondary "Ver carta / View menu".
- Subtle text shadow or scrim if text is over an image (contrast AA).

NOT: gradient hero. NOT: animated backgrounds. NOT: video autoplay.

## Component: PracticalInfoStrip

A focused band, often beneath the hero or in the footer, showing:
- Address (short form).
- Hours summary ("Mar-Sáb: comidas y cenas. Lunes y dom: cerrado.").
- Phone (tel: link).

## Component: MenuPage

The menu is the dense reference page. Layout:

- Page title and short intro (1 sentence from
  `menu.notes` or brand-derived).
- Allergen legend at the top.
- Categories rendered in document order from `menu.yaml`.
  - Category name (display font).
  - Category description (if present).
  - Dishes listed:
    - Name (body font, larger).
    - Description below in muted color.
    - Price right-aligned, tabular numerals.
    - Allergens as inline icons after the name (with tooltip and
      visible-on-focus label).
    - Tags (vegan, gf, signature) as small chips after the name.
    - Pairing suggestion (if any) as a subtle italic line below
      description.

NOT: cards with shadows. NOT: hover-lift animations. NOT: prices in
buttons. NOT: a CTA per dish.

## Component: ReservationPage

- Page title.
- Brief context (1-2 sentences: "Reservas online a través de
  CoverManager. Para grupos de más de 8 o eventos privados,
  escríbenos." with a link to /contact).
- Hours reminder (small).
- The reservation widget (CoverManager) — wrapped in `<ConsentGated>`.
- Phone fallback always visible.

## Component: ContactPage

- Page title.
- Intro: 1-2 sentences distinguishing from reservations.
- Email and phone as primary fallbacks (always visible).
- The Tally form — wrapped in `<ConsentGated>`.

## Component: StoryPage

The most prose-heavy page. Layout:

- Hero image.
- Centered narrow column (max 65ch).
- Long-form copy from `story.yaml`.
- 1-3 supporting images interspersed.
- A closing CTA ("Reserva tu mesa / Book a table").

## Component: ConsentGated (wrapper)

Wraps any third-party embed:

- Reads consent state from `src/lib/consent.ts`.
- If `granted`: renders children (the iframe / widget script tag).
- If `unknown` or `denied`: renders the slot's `fallback` content.
- Subscribes to changes; updates without page reload on consent change.

## Component: ConsentBanner

Bottom-of-viewport banner shown on first visit.

- Message: brief, plain-language explanation of which third parties may
  load (CoverManager, Tally, Carto basemaps) and why.
- Buttons: "Aceptar todo / Accept all", "Rechazar / Reject", "Personalizar /
  Customize".
- Close button does NOT count as consent.
- Persists to localStorage as `consent.v1: { reservations, maps, forms,
  analytics }`.

## Component: LocaleSwitcher

- Visible in header (desktop) and footer (mobile fallback).
- Shows current locale + clickable alternates.
- On click, computes target URL using slug map, preserves any anchor.
- aria-label and aria-current on items.

## Component: Footer

- Address full.
- Hours full (compact table).
- Contact (email, phone, social links).
- Nav links (mirror of header).
- Locale switcher (mobile redundancy).
- Legal: Privacy/Cookies link.
- Image credits link (if Pixabay used).
- Copyright.

## Component: AllergenIcon

- Small SVG, semantic label.
- Tooltip on hover/focus showing the allergen name in active locale.
- Accessible: visible label on focus.

---

## Page-level invariants

Every page must:
- Render in <2 seconds on desktop, <3s on mobile.
- Have a single `<main>` wrapping the content slot.
- Have heading hierarchy starting at `<h1>` once and only once.
- Have a JSON-LD block appropriate to its type.

## Visual rhythm

Spacing between major sections on a page should follow a 1.5x or 2x
ratio (e.g., section padding 4rem on desktop becomes hero-to-section gap
of 6rem). Avoid uniform spacing — it reads as a wireframe.

---

## What the agent should NOT generate

- A blog. (Out of scope v1; restaurant blogs age badly without curation.)
- A "Reserve & Order" combined CTA. We don't have ordering.
- A newsletter signup. (Not configured; out of scope v1.)
- A team / chef profile page with photos. (We have stock photos; faces
  would be misleading.)
- Customer testimonials or reviews. (No source of real ones.)
- A press page with logos. (No press to cite.)
