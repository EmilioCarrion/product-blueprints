# Quality

How a SaaS landing does what it does *well*. This file pushes hard
against the genre's worst defaults — the conventions most SaaS landings
already follow that produce homogeneous, forgettable pages. The species
exists to escape that gravity.

---

## Performance budgets

- Lighthouse Performance ≥ 95 mobile (Slow 4G).
- LCP ≤ 2.0s, FCP ≤ 1.5s, CLS ≤ 0.05, INP ≤ 200ms, TBT ≤ 100ms.
- First-party JS ≤ 50 KB gzipped.
- First-party CSS ≤ 20 KB gzipped.
- Hero image (LCP candidate) ≤ 150 KB.
- Web fonts: max 2 families, `font-display: swap`, primary preloaded.
- No animation libraries (Framer Motion, GSAP, etc.). Use CSS
  transitions for micro-interactions only.

## Accessibility floor

WCAG 2.1 AA. Same baseline as `restaurant-website/`. Specific to this
genre:

- The CTA button on the hero is the most tested affordance on the page
  — its focus state must be visually distinct, not subtle.
- If the hero has a complex animated background, ensure
  `prefers-reduced-motion: reduce` disables it.

## SEO floor

Same baseline. Specific to SaaS:

- The `<h1>` should contain the product name AND a clue to what it does.
  "Loomspark" alone is bad SEO. "Loomspark — incident response for
  on-call engineers" is good.
- Avoid keyword stuffing in headings; the agent should resist the urge
  to repeat the product category three times.

## Persistent UI legibility

Same rule as `restaurant-website/`. Sticky headers must maintain AA
contrast against the worst-case background they overlap. Translucent
headers over hero gradients are a classic SaaS landing failure.

## SaaS landing copy red flags (forbidden patterns)

The agent must not generate copy that uses these phrases or patterns
unless the brand explicitly justifies them:

- **"Powerful"** as a feature adjective. Powerful is what bad copy says
  when good copy would say something specific.
- **"Intuitive"** without an example. Same problem.
- **"Seamless"** anywhere. Almost always replaceable with nothing.
- **"Best-in-class"**, **"world-class"**, **"enterprise-grade"** as
  unqualified self-praise.
- **"Built for the modern team"** / **"the future of X"** / **"reimagine
  Y"** — these are decorative phrases with no information content.
- **"Transform your workflow"** or any sentence using "transform" as
  verb. Suspect by default.
- **"AI-powered"** unless the product is materially AI-driven AND the
  reader can ask "AI-powered how?" and get a concrete answer in the
  copy.
- **"All-in-one"** unless the product genuinely covers a defined set of
  competing categories (rare).
- **"Solution"** as a noun replacing "product", "tool", "service".
- The phrase **"we believe that..."** in any positioning context.
- Stacking three adjectives before any noun ("a fast, intuitive,
  beautiful interface").

If the brand voice in `instance/brand.md` rejects these, the agent
follows the brand. If the brand is silent, the species rejects them by
default.

## Visual restraint

These produce the homogeneous "Stripe-clone aesthetic" that signals
nothing. Forbidden by default:

- **Hero gradient mesh / aurora backgrounds.** Especially anything with
  three or more brand colors blending. This is the single most-cloned
  visual pattern in 2024-2026 SaaS landings; using it makes the page
  invisible.
- **Floating product screenshot tilted at 15° with dropshadow.** Cliché.
  Use a flat screenshot, framed cleanly, with negative space.
- **Glassmorphism/frosted-glass cards.** Tied era of design.
- **Animated gradient borders on CTA buttons.** No.
- **"Trusted by" with grayscale logos at 50% opacity** when the company
  has no real logos to show. See C6 in capabilities.
- **Three icons in a horizontal row** with one-word features beneath
  each ("Fast / Secure / Reliable"). This is feature theater.
- **Background video autoplay**, even muted. Bandwidth and battery cost
  for zero proven conversion benefit.
- **Particles/canvas backgrounds** behind the hero.
- **Counter animations** on landing ("10,000+ users" ticking up). The
  numbers are not load-bearing entertainment.

## Hero specifically

- Real product UI > illustration > abstract render. If the instance has
  a real product screenshot, use it. If not, plain typography hero is
  better than fake illustration.
- Maximum 2 lines of headline. If the headline doesn't fit in 2 lines on
  desktop, it's too long.
- Subheadline is a sentence, not a list of clauses.
- Maximum 2 CTAs (primary + secondary). Three is one too many.
- No hero carousel. None. Ever.

## Pricing section specifically

- Tabular layout. Three columns for three plans is fine; cards with
  different heights for "emphasis" are gimmicky.
- The recommended plan is emphasized through one mechanism only (border,
  background, or label) — not three at once.
- Each plan lists features as a checked list, with consistent feature
  ordering across plans (so visitors can scan vertically).
- Price is shown in the largest type in the plan card. Annual/monthly
  toggle, if present, switches all plans simultaneously and the URL
  hash reflects state for sharing.
- "Contact sales" plans show no price but list the inclusive features
  and the criteria that suggest a visitor should choose this plan.

## Typography

- Maximum 2 type families.
- Headlines tighter line-height (1.05-1.2), generous letter-spacing
  freedom (the brand decides).
- Body 1.5-1.65 line-height.
- Tabular figures for prices.
- One condensed/display family is fine for the hero headline if it
  matches the brand. Avoid for body — readability suffers.

## Conversion microcopy

- Button text is verb-led: "Start free trial", "Book a 15-min demo",
  "See live pricing". Not: "Get started", "Learn more", "Click here".
- Form labels (when forms exist on linked auth pages) describe the
  outcome, not the field type. "Where should we send the trial?"
  beats "Email".
- Confirmation/error states are specific, not generic. "We couldn't
  reach Stripe — try again in a few seconds" beats "Something went
  wrong".

## Length discipline

The total scroll length of the landing should be ≤ 5 viewport heights
on a 1440×900 desktop. If it doesn't fit, the agent has invented
sections that aren't justified by `instance/content/`.
