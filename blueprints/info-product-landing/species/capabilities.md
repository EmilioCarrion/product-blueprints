# Capabilities

What an info product landing **must** be able to do.

---

## C1. Five-second clarity (MUST)

Above the fold, the visitor must answer:

- **What is this product?** (course / cohort / book / newsletter /
  workshop) — and what's its specific subject.
- **Who is it for?** (the target student is named or strongly implied)
- **What does it cost?** (or where to find out — pricing visible above
  the fold OR a clear CTA "See pricing" anchoring to the section)

**Acceptance:**

- Hero contains an `<h1>` with the product name.
- Subheading or intro names the audience and the outcome.
- Format is implicit or explicit ("8-week cohort", "self-paced course",
  "240-page book").
- Primary CTA above the fold. CTA leads to the pricing section
  (anchor) OR directly to checkout if there is only one tier.

---

## C2. Section sequence (MUST)

The landing follows this sequence. Reordering requires
`instance/overrides.md` justification.

1. **Hero** — name, tagline, primary CTA, optional preview image.
2. **Who it's for** — explicit audience statement, including who it's
   NOT for.
3. **Curriculum / what's inside** — modules or chapters with brief
   descriptions.
4. **Outcomes** — what the student will be able to DO after.
5. **Instructor / author** — bio + credibility markers.
6. **Testimonials** — social proof (only if declared).
7. **Pricing** — tiers, early-bird if active, money-back if any.
8. **FAQ** — addressing the friction points before checkout.
9. **Final CTA** — repeats the primary CTA.

**Acceptance:**

- Every required section is present and rendered from
  `instance/content/`.
- Sections anchor-linked (`#curriculum`, `#pricing`, `#faq`, etc.).

---

## C3. Conversion path (MUST)

The path to enrollment must be obvious.

**Acceptance:**

- Primary CTA appears at minimum 4 times: hero, after curriculum,
  pricing, final CTA. (One more than SaaS landing because info
  product visitors decide later in the page.)
- All CTAs lead to the same destination
  (`instance/config/integrations.yaml` → `checkout.url`) OR to the
  pricing section anchor for landings with multiple tiers.
- A persistent header CTA appears on scroll past the hero.
- "Pricing" anchor link in the header is acceptable as the persistent
  CTA when multiple tiers exist.

---

## C4. Curriculum specificity (MUST)

The curriculum is the most-scanned section. Vagueness here kills
conversions.

**Acceptance:**

- Each module has: title, brief description (1-2 sentences), optional
  duration, optional lesson list.
- Module titles describe what's covered, not generic ("Module 3:
  Writing the design doc" beats "Module 3: Going Deeper").
- For courses with > 6 modules, modules are collapsible (expand to see
  details).
- For books, render the table of contents — chapter titles plus
  optional one-line summaries.

---

## C5. Outcomes are verbs, not adjectives (MUST)

Outcomes describe what the student will be able to DO, in concrete
terms, not how they will feel.

**Acceptance:**

- Each outcome starts with an action verb ("Write a 1-page design doc
  that an engineering team will read", not "Become a confident
  technical writer").
- Outcomes are specific enough that the student can self-assess
  whether they achieved them.
- 3-7 outcomes total. More than 7 dilutes; fewer than 3 looks thin.

---

## C6. Honest social proof (MUST)

Same rule as `saas-landing/` C6, but more critical here — info products
live on testimonials.

**Acceptance:**

- Testimonials appear only if `instance/content/social-proof.yaml`
  declares them with author name, role, and (preferably) a way to
  verify (LinkedIn, X handle, company).
- Anonymous testimonials are not rendered.
- Student count claims ("Over 2,000 students") render only if declared
  with `as_of` date.
- "As featured in" press mentions render only with article URL.
- No fake star-rating displays without a verifiable source.
- No fake "live enrollment counter" widgets ("12 people enrolled
  today!"). Forbidden.

---

## C7. Instructor / author credibility (MUST)

The "who is teaching me?" section is decisive for info products.

**Acceptance:**

- Section includes: instructor name, photo, role/title, 2-4 sentence
  bio, optional credibility markers (years of experience, where
  they've worked, what they've published).
- Photo has meaningful alt text (name + role, not "instructor").
- Credibility claims are specific and verifiable (named companies,
  specific publications), not generic ("industry leader").
- Optional: a "Why I made this" personal note from the instructor in
  first person, 2-3 sentences.

---

## C8. Pricing transparency (MUST)

**Acceptance:**

- Pricing is visible somewhere on the landing — never "contact for
  pricing" for info products in v0.1 (that's a B2B sales motion, not
  a landing).
- Up to 2 tiers (more is overkill for v0.1; if your product needs 3+,
  override with justification).
- Currency is explicit.
- If early-bird pricing is active, show: regular price, current price,
  countdown deadline, what changes after.
- If a money-back guarantee is offered, it's stated clearly with terms.
- Recurring payment plans (e.g., 3 × $99) are shown alongside one-time
  pricing if both available.

---

## C9. FAQ as primary section (MUST)

Unlike SaaS landings where FAQ is optional, info product landings
benefit from FAQ as a structural element. It addresses the questions
that block enrollment.

**Acceptance:**

- FAQ section renders if `instance/content/faq.yaml` has entries.
- Expand/collapse pattern, keyboard-accessible, all questions visible
  by default on mobile (not folded).
- 5-12 questions ideal; fewer than 5 suggests insufficient FAQ work,
  more than 12 suggests the page itself isn't doing its job.
- Common questions to cover by default if not yet present in the
  instance: "Who is this for / not for?", "How is it delivered?",
  "How long do I have access?", "What if I don't like it?",
  "Can I expense this?", "When does the next cohort start?" (if
  cohort), "What's the time commitment?".

---

## C10. Accessibility (MUST)

WCAG 2.1 AA. Same baseline.

---

## C11. Performance (MUST)

Lighthouse Performance ≥ 95 mobile.

**Acceptance:**

- LCP ≤ 2.0s, CLS ≤ 0.05.
- First-party JS ≤ 50 KB gzipped.
- If a hero/promo video is included, it loads on click (no autoplay).
- Instructor photo and curriculum imagery served WebP/AVIF with
  explicit dimensions.

---

## C12. SEO (MUST)

**Acceptance:**

- Unique `<title>` and `<meta description>`.
- Canonical URL from `site.yaml` → `site_url`.
- OG tags + Twitter card.
- JSON-LD `Course` schema (for courses), `Book` schema (for books), or
  `Product` schema (for newsletters/workshop series). Whichever the
  instance declares.
- `sitemap.xml`, `robots.txt`.

---

## C13. Privacy and consent (MUST)

Same baseline as SaaS landing.

---

## C14. 404 (SHOULD)

Branded 404 with link to landing and primary CTA.
