# Capabilities

What a SaaS landing page **must** be able to do. Each capability has
verifiable acceptance criteria. MUST is non-negotiable; SHOULD is
strongly recommended with deviation justified in the regeneration
report.

---

## C1. Five-second clarity (MUST)

In the first viewport (above the fold on a 1440×900 desktop and on
mobile 390×844), a first-time visitor must be able to answer three
questions:

- **What is this product?** (a short concrete description, not a tagline)
- **Who is it for?** (the target user/team is named or strongly implied)
- **What action can I take?** (a primary CTA is visible and obvious)

**Acceptance:**

- The hero contains an `<h1>` with the product name (or product name +
  one-sentence positioning).
- A subheading or intro paragraph (≤ 160 characters) names the
  audience and the outcome.
- A primary CTA button is visible above the fold on both desktop and
  mobile. Button text is action-oriented, not generic ("Start free
  trial", "Book a demo" — not "Get started", "Learn more").
- Optional: a secondary CTA, lower visual weight, for the not-ready-yet
  visitor (e.g., "See how it works" anchoring to the next section).

---

## C2. Section sequence (MUST)

The landing follows a specific sequence. Sections may be reordered only
if `instance/overrides.md` justifies it. Adding sections requires
override.

1. **Hero** — name, tagline, primary CTA.
2. **Problem** — the pain the product addresses, in the voice of the
   target user.
3. **Solution** — how the product addresses the pain, in 2-3 sentences
   plus visual.
4. **How it works** — 2-4 steps or a simple visual flow.
5. **Key features** — 3-6 features, each with a one-line outcome
   (not a feature description).
6. **Pricing** — see C5.
7. **Social proof** — see C6.
8. **Final CTA** — repeats the primary CTA with a renewed framing.

**Acceptance:**

- Every required section is present and rendered from
  `instance/content/`.
- Sections are anchor-linked (`#problem`, `#solution`, etc.) to support
  in-page navigation if a nav is rendered.

---

## C3. Conversion path (MUST)

The visitor must always know how to convert.

**Acceptance:**

- The primary CTA appears at minimum 3 times: hero, after features,
  final CTA section.
- All CTA instances point to the same destination
  (`instance/config/integrations.yaml` → `signup.url` or `demo.url`).
- A persistent header CTA appears on scroll past the hero (sticky or
  reveal-on-scroll), unless `instance/overrides.md` opts out.
- No CTA opens a modal that traps the user. CTA always navigates or
  links externally.

---

## C4. Voice match to target audience (MUST)

The landing's copy must match the brand voice declared in
`instance/brand.md`. If the audience is technical (engineers, ops,
data), the copy uses precise technical language. If it's product
managers or founders, it uses outcome language. Do not mix registers.

**Acceptance:**

- The copy avoids the forbidden phrases listed in `quality.md` →
  "SaaS landing copy red flags".
- Technical claims are specific (numbers, named technologies,
  concrete behaviors) rather than abstract ("fast", "powerful",
  "intuitive").
- The primary headline does not contain the word "platform" unless
  the product is genuinely a platform with multiple distinct
  capabilities.

---

## C5. Pricing transparency (MUST)

Pricing is rendered if the instance declares it. Hiding pricing
("Contact us") is allowed only if `instance/content/pricing.yaml` is
empty or marks every plan as `contact_only: true`.

**Acceptance:**

- Each plan from `instance/content/pricing.yaml` is rendered with:
  name, price, billing period, key features, CTA.
- A recommended/default plan is visually emphasized (one and only one).
- Annual/monthly toggle is supported if the data declares both.
  Otherwise it is omitted, not faked.
- Currency is explicit in every price.
- A free tier or free trial is rendered as such (not disguised as
  "Starter").

---

## C6. Social proof, honest only (MUST)

Social proof is rendered if and only if the instance declares it.

**Acceptance:**

- A "trusted by" / customer logo band appears only if
  `instance/content/social-proof.yaml` declares logos. If empty, the
  section is omitted (not filled with placeholder logos).
- Quotes/testimonials appear only if declared with author name, role,
  and (preferably) company. Anonymous quotes are not rendered.
- Numerical claims ("10,000+ teams") appear only if declared and
  truthful in `social-proof.yaml`. Round numbers without source are
  not invented.
- "As seen in" press logos appear only if declared with article URLs.

This capability is partly meta-rule: the site fails C6 if it invents
proof.

---

## C7. Accessibility (MUST)

WCAG 2.1 AA as floor.

**Acceptance:**

- Color contrast 4.5:1 body / 3:1 large.
- All CTAs are `<button>` or `<a>`, keyboard-focusable, visible focus.
- Headings monotonic (no skipped levels).
- Images have alt text; decorative images use `alt=""`.
- Skip-to-content link present.
- Sticky header maintains AA contrast against the worst-case backdrop
  it overlaps (see `quality.md` persistent UI legibility rule).

---

## C8. Performance (MUST)

Lighthouse Performance ≥ 95 mobile (stricter than restaurant blueprint
because landing pages have less excuse).

**Acceptance:**

- LCP ≤ 2.0s mobile.
- CLS ≤ 0.05.
- INP ≤ 200ms.
- Total first-party JS shipped ≤ 50 KB gzipped (no carousels, no
  animation libraries).
- Hero images served WebP/AVIF with explicit dimensions.
- Web fonts: maximum 2 family loads, `font-display: swap`, primary
  display font preloaded.
- No render-blocking third-party scripts. Analytics and demo widgets
  load deferred.

---

## C9. SEO basics (MUST)

This is a marketing landing. Findability matters.

**Acceptance:**

- Unique `<title>` and `<meta description>` per page (the landing
  itself, plus `/privacy`, `/terms`).
- Canonical URL derived from `instance/config/site.yaml` → `site_url`.
- Open Graph tags: og:title, og:description, og:image, og:url,
  og:type, og:locale.
- Twitter card meta tags (summary_large_image).
- `schema.org/SoftwareApplication` JSON-LD on the landing page,
  including: name, description, applicationCategory, offers (mapped
  from pricing), operatingSystem if relevant.
- `sitemap.xml` and `robots.txt`.

---

## C10. Privacy and consent (MUST)

GDPR-compliant baseline.

**Acceptance:**

- No third-party scripts before consent, except analytics if the
  configured analytics provider is cookieless and self-hosted on the
  same domain (Plausible, Umami self-hosted) — these may load without
  consent.
- A `/privacy` page exists with controller, contact, processing
  basis, rights, list of processors.
- A consent banner appears only if at least one configured integration
  requires consent. If only cookieless analytics is configured, no
  banner is shown.
- A "Cookies" link in the footer reopens the banner (or opens a no-op
  notice if no consent is required).

---

## C11. Pricing schema validity (SHOULD)

If pricing is rendered, the JSON-LD `Offer` schema for each plan must
validate against schema.org. This helps Google show pricing in search
snippets.

---

## C12. 404 (SHOULD)

A branded 404 page that links back to the landing and to the signup
CTA. Single locale only — most SaaS landings are EN-only by default;
if the instance declares multi-locale, follow the same convention as
`restaurant-website/` C13.
