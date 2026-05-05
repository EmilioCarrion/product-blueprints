# Integration: Demo booking (optional)

If the product offers a "Book a demo" path alongside or instead of
self-serve signup, this integration handles the booking flow. Default
provider: Cal.com.

## Capability supported

C3 (Conversion path) — provides the demo destination when the
secondary CTA is "Book a demo".

## Provider: Cal.com

- Vendor site: https://cal.com
- Open source, free tier supports the use case.
- Embed mechanism: link out to a hosted booking page (preferred) or
  iframe embed.

## Data the instance must provide

In `instance/config/integrations.yaml`:

```yaml
demo_booking:
  enabled: true                        # false if no demo path
  provider: cal-com                    # or 'savvycal', 'calendly', 'link'
  destination: https://cal.com/<user>/<event>
  embed_mode: link                     # 'link' (recommended) or 'iframe'
  consent_required: false              # true if iframe and provider sets cookies
```

`embed_mode: link` is preferred — visitor clicks the CTA and lands on
Cal.com's booking page in a new tab. No third-party JS, no consent
issue.

`embed_mode: iframe` embeds Cal.com on the landing page itself. Only
use this if the conversion data justifies the JS weight. Iframe loads
behind consent gate.

## Embedding rules

### `embed_mode: link` (default)

- The CTA button is a regular `<a target="_blank" rel="noopener">`.
- No third-party script loads on the landing page.
- No consent UI needed for this integration.

### `embed_mode: iframe`

- Pre-consent: show the CTA button as a fallback that opens the
  external Cal.com link in a new tab.
- Post-consent: clicking the CTA reveals the embedded iframe inline,
  or opens it in a focus-trapped modal.
- Lazy-load: iframe only inserts when CTA is clicked or scrolled into
  view, never at page load.

## Failure modes

| Mode | Behavior |
|---|---|
| `enabled: false` | No demo CTA renders. Pricing CTAs and primary CTA still work. |
| Provider URL is broken | The button is still rendered as a link; the user lands on a 404 at the provider. Operator's responsibility to test the URL. |
| iframe fails to load (3rd party down) | Fall back to opening the link in a new tab. |

## Privacy

- `embed_mode: link`: no privacy impact on the landing page itself.
  The privacy page does not need to list Cal.com.
- `embed_mode: iframe`: Cal.com sets cookies. List as a processor on
  the privacy page. Consent required.
