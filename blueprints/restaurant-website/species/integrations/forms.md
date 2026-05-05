# Integration: Forms (Tally)

Tally is the third-party form provider for v1. Used for the non-reservation
contact form (events, group bookings, allergies, press, etc.).

## Capability satisfied

C5 (Direct contact for non-reservation queries).

## Provider: Tally

- Vendor site: https://tally.so
- Free tier supports unlimited forms and submissions.
- Embed mechanism: `<iframe>` or popup script.

## Data the instance must provide

In `instance/config/integrations.yaml` under `forms.contact`:

```yaml
forms:
  contact:
    provider: tally
    form_id: <string>          # required; the slug from the Tally URL
    height_px: 600             # iframe height; tune to form length
    consent_required: true
```

The form itself is configured inside Tally (fields, labels, validation).
This is a deliberate trade-off: less control, less code, no backend.

## Required fields in the Tally form (operator must configure)

The form should ask, at minimum:

- Name (required)
- Email (required, validated)
- Phone (optional)
- Subject / category (dropdown: event, group, allergy, press, other)
- Message (required, textarea)
- Date of visit (optional, only relevant for some subjects)
- Number of diners (optional, only relevant for group/event)

If multi-language Tally forms are not feasible in the operator's plan,
create one form per locale and reference each by its `form_id` keyed by
locale:

```yaml
forms:
  contact:
    provider: tally
    form_id:
      es: <string>
      en: <string>
```

The agent must support both shapes (single string or per-locale map).

## How to embed

### Pre-consent state

- Show the contact page with title, intro text, and the alternative
  channels (email + phone) as `mailto:` and `tel:` links.
- A button "Cargar formulario / Load form" that triggers consent and loads
  the iframe on accept.

### Post-consent state

Embed via Tally's official `<iframe>` snippet. Pass `transparentBackground=1`
and the appropriate locale URL parameter if Tally supports it.

The form lives on a dedicated `/contacto` (ES) / `/contact` (EN) page.
A short intro paragraph above the form explains what kinds of inquiries
are expected here vs reservations (which go through CoverManager).

### Page placement

- Dedicated page only. No modal — contact forms are intentional flows,
  not impulse interactions.
- Linked from footer and from the reservation page footer ("¿Eres un
  grupo de más de 8 / dudas sobre alergias? Escríbenos.").

## Failure modes

| Mode | Behavior |
|---|---|
| Tally script/iframe fails | Show email + phone fallback prominently. |
| Form takes >5s to load | Show fallback inline with the iframe still trying. |
| `form_id` missing for active locale | Fall back to default locale form, show notice. |
| User declines consent | Pre-consent state persists; email + phone remain functional. |

## Accessibility

- The page wrapping the iframe must have proper heading structure.
- The "Load form" button is keyboard-focusable with visible focus.
- Tally's own form a11y is their responsibility; we do not embed if they
  release a known broken version (validate quarterly — out of scope for
  v1).

## i18n

- Tally supports per-form language. If the operator has set up separate
  forms per locale, route accordingly.
- Surrounding page chrome (intro, fallback, headings) is fully translated
  via the regular content pipeline.

## Performance

- Iframe is heavy on first paint of Tally's domain. Lazy load: only insert
  the `<iframe>` element after the user clicks "Load form" or when the
  iframe scrolls into view (IntersectionObserver, threshold 0.1).
- No Tally script in the critical path of any other page.

## Privacy

- Tally is a third-party processor; consent required in EU.
- Privacy page lists Tally with link to their DPA and processing terms.
- Form submissions are stored on Tally's infrastructure; the privacy page
  states this explicitly.
