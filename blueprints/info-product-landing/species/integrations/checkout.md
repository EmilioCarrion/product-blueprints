# Integration: Checkout

External checkout for enrollment/purchase. Default: link-out.
Supported providers: Stripe Checkout, Gumroad, Lemon Squeezy, Podia,
Maven, ConvertKit Commerce, custom URL.

## Capability supported

C3 (Conversion path), C8 (Pricing transparency).

## Embedding rules

The blueprint defaults to **link-out** for all providers. CTAs are
regular `<a>` elements opening the provider's hosted checkout in a new
tab.

Why link-out:
- Zero third-party JS on the landing.
- No consent gate needed.
- Provider handles compliance (PCI for Stripe, EU VAT for Lemon
  Squeezy, etc.).
- Failures are visible (link is broken) rather than silent.

## Data the instance must provide

In `instance/config/integrations.yaml`:

```yaml
checkout:
  provider: stripe                    # 'stripe', 'gumroad', 'lemon-squeezy', 'podia', 'maven', 'convertkit', 'link'
  destinations:                       # one URL per pricing tier ID
    self-paced: https://buy.stripe.com/....
    cohort: https://buy.stripe.com/....
  consent_required: false             # link-out = false; iframe embed = true (rare)
```

Each tier in `instance/content/pricing.yaml` references a destination
in this map by tier ID.

## Embed mode (rare)

Some providers support iframe embeds (Lemon Squeezy overlay, Stripe
Pricing Table). The species allows iframe ONLY if:

- The provider's iframe is consent-gated.
- The iframe lazy-loads (insertion at click time, not page load).
- The fallback to link-out works if the iframe fails.

Default: do not embed. The cost in JS weight and consent friction is
not justified for v0.1.

## Failure modes

| Mode | Behavior |
|---|---|
| Destination URL broken | Link still renders; user lands on provider's 404. |
| `provider: link` with no destination | Build fails. |
| Provider's checkout flow rejects payment | Provider handles it. The landing has no responsibility past the click. |

## Privacy

Link-out: no privacy impact on the landing.
Iframe: provider sets cookies, listed as processor on `/privacy`.
