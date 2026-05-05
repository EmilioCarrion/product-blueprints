# Integration: Reservations (CoverManager)

CoverManager is the third-party reservation widget for v1. The contract
below is the **complete** specification: what data the instance must
provide, how to embed, how to handle consent, how to handle failure, and
how to respect i18n.

## Capability satisfied

C4 (Reservation) from `species/capabilities.md`.

## Provider: CoverManager

- Vendor site: https://www.covermanager.com
- Embed mechanism: hosted widget loaded via iframe or script tag.
- Each restaurant has a unique `restaurant_id` configured in their account.

## Data the instance must provide

In `instance/config/integrations.yaml` under `reservations`:

```yaml
reservations:
  provider: covermanager
  restaurant_id: <string>          # required; provided by CoverManager
  default_locale: <string>         # one of the active locales
  locales_supported: [<string>]    # subset of active locales the widget supports
  consent_required: true           # do not change for EU
```

If `locales_supported` is missing, treat as supporting only `default_locale`.

## How to embed

### Pre-consent state

Before the user has accepted third-party cookies, **do not load the widget**.
Render the pre-consent fallback:

- A button labeled "Reservar mesa" (ES) / "Book a table" (EN).
- Below or adjacent: a phone CTA showing the phone from
  `instance/content/restaurant.yaml` as a `tel:` link.
- A short note: "Para reservar online aceptamos cookies de CoverManager. /
  To book online we accept CoverManager cookies." with a button to grant
  consent.

Clicking the "Reservar mesa" button before consent triggers the consent
prompt; on accept, the widget loads.

### Post-consent state

Load CoverManager via their official embed snippet. Pass the active locale
if it is in `locales_supported`. If not, pass `default_locale` and show a
small notice that the booking flow is in that language.

The widget should appear inline on a dedicated `/reservar` (ES) /
`/book` (EN) page. This page is required and must be indexable and
linkable.

The persistent header CTA may either:

- **Navigate** to the dedicated reservation page (acceptable, simplest,
  one less moving part), OR
- **Open the widget as a modal** that does not navigate away from the
  current page. If implemented as modal: focus must be trapped inside
  while open, Escape must close, and focus must return to the CTA on
  close. Failed focus trap is worse than no modal.

Either path satisfies C4. The modal is a UX convenience, not a hard
requirement; previous DNA versions over-specified it. Pick whichever you
can implement correctly within the one-shot constraint.

### Page placement

A dedicated reservation page must exist in every locale, indexable and
linkable.

## Failure modes

| Mode | Behavior |
|---|---|
| Widget script fails to load (network) | Show fallback: phone CTA prominent, email as secondary. |
| Widget loads but >5s to first interactive | Same as above; do not block the page. |
| `restaurant_id` missing | Build fails. Do not deploy a site without working reservations. |
| Locale not supported | Use `default_locale` and show a small `aria-live` notice. |

## Performance constraints

- The CoverManager script must NOT block initial render.
- Load it on intent: when the user opens the modal, scrolls to the inline
  embed, or navigates to the reservation page. Lazy load.
- The script must not be in the critical path of the home page.

## Accessibility

- The CTA button is keyboard-focusable.
- The modal traps focus and returns it to the CTA on close.
- The widget itself is third-party; we do not control its internal a11y,
  but we must not make it worse with our wrapper.

## SEO / structured data

- The reservation page emits `schema.org/Reservation` capability via the
  `Restaurant.acceptsReservations: true` and `Restaurant.reservationUrl`
  pointing to the page URL.
- No need to expose the embed iframe to crawlers; it is interactive UI.

## Privacy / consent

- CoverManager sets cookies and may load further third parties. This is a
  consent-required integration in EU.
- Until consent: no script, no iframe, no preconnect, no DNS prefetch to
  CoverManager domains.
- After consent: full embed.
- The privacy page (`/privacy` or `/privacidad`) lists CoverManager as a
  third-party processor.

## Testing hooks

- The reservation CTA must be reachable from the home page header.
- A Playwright/Vitest test should verify: pre-consent state shows phone
  fallback; post-consent state attempts to load the script; both paths
  expose the phone number as `tel:` link.
