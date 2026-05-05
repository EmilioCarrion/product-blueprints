# Integration: Analytics

Privacy-friendly, cookieless analytics. Default: Plausible.

## Capability supported

C9 (SEO basics) indirectly — analytics inform what to optimize. Not a
hard capability; analytics is optional.

## Provider: Plausible

- Vendor site: https://plausible.io
- Self-hostable, also offered as paid SaaS.
- Cookieless, no consent banner required in EU when using a privacy-
  preserving setup (no IP storage, no cross-site tracking).

## Data the instance must provide

In `instance/config/integrations.yaml`:

```yaml
analytics:
  provider: plausible            # or 'umami', 'none'
  domain: <string>               # the domain Plausible should track
  script_src: <string>           # plausible.io/js/script.js or your self-hosted URL
  consent_required: false        # plausible default; true if your setup uses cookies
```

If `analytics.provider: none`, no analytics script is included and no
consent UI for analytics is shown.

## Embedding rules

- Script loads with `defer` attribute.
- Script loads on every page (landing, privacy, terms, 404).
- If `consent_required: false`, the script loads on first paint without
  user action. This is the privacy benefit of cookieless analytics.
- If `consent_required: true` (custom setup, paid plans with extra
  features), the script loads only after consent, behind the standard
  consent gate.

## Failure modes

| Mode | Behavior |
|---|---|
| Script fails to load | Site continues working. No analytics, no error to user. |
| `domain` not declared | Analytics block emits nothing. Operator gets a one-line warning in the regeneration report. |
| `provider: none` | No analytics script. No consent UI. Clean. |

## Privacy

- Plausible default setup: no cookies, no localStorage, IP anonymized,
  no cross-site fingerprinting. The privacy page lists "Plausible
  Analytics (cookieless web analytics)" as a processor for transparency,
  even though no consent is technically required.
- The privacy page links to Plausible's data policy:
  https://plausible.io/data-policy
