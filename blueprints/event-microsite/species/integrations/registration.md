# Integration: Registration

External registration provider. Default: link-out (no embed). Supported
providers: Tito, Eventbrite, Luma, Tally, custom URL.

## Capability supported

C3 (Registration path).

## Embedding rules

The blueprint defaults to **link-out** for all providers. The CTA is a
regular `<a>` that opens the provider's hosted registration page in a
new tab.

Why link-out by default:
- Zero third-party JS on the microsite.
- No consent gate needed for the registration CTA.
- Provider's UX is what they invest in; embedding it usually degrades it.
- Failures are visible (the link is broken) rather than silent (the
  iframe is white).

## Data the instance must provide

In `instance/config/integrations.yaml`:

```yaml
registration:
  provider: tito             # or 'eventbrite', 'luma', 'tally', 'link'
  url: https://ti.to/<org>/<event>
  embed_mode: link           # 'link' (recommended) or 'iframe'
  consent_required: false    # true only for iframe mode
```

## Status-aware rendering

The species (C3) requires the agent to render different CTAs based on
`instance/content/event.yaml` → `registration.status`:

- `open` → primary CTA shows registration label, links to `url`.
- `waitlist` → CTA changes to "Join waitlist", links to `waitlist_url`
  if declared, else `url`.
- `closed` → CTA disabled, replaced with "Registration closed" notice.
- `sold_out` → CTA replaced with "Sold out" notice + waitlist link if
  declared.
- `invite_only` → CTA replaced with "By invitation only" notice.

## Failure modes

| Mode | Behavior |
|---|---|
| `url` is broken | Page shows the link as rendered; user lands on provider's 404. Operator's responsibility to test. |
| `embed_mode: iframe` and provider down | Fall back to opening `url` in new tab. |
| `provider: link` with no `url` | Build fails. |

## Privacy

Link-out: no privacy impact on the microsite.
Iframe: provider sets cookies; consent gate required; provider listed
as processor on `/privacy`.
