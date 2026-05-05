# Quality

How an info product landing does what it does well.

This file pushes hard against the "info product industrial complex"
aesthetic — the genre's worst defaults that produce indistinguishable
landings selling everything from coding bootcamps to manifestation
courses.

---

## Performance budgets

Same as SaaS landing.

- Lighthouse Performance ≥ 95 mobile.
- LCP ≤ 2.0s, CLS ≤ 0.05.
- First-party JS ≤ 50 KB gzipped.
- No autoplay video. Promo video, if any, is opt-in playback.

## Accessibility floor

WCAG 2.1 AA. Specific to info products:

- FAQ expand/collapse uses proper `<button aria-expanded>` semantics.
- Curriculum module collapse uses the same pattern.
- Testimonial photos have meaningful alt text (name + context).

## SEO floor

- The `<h1>` should describe the product clearly. "Become a Better
  Engineer" is bad — "Writing for Engineers: a self-paced course on
  technical writing" is good.
- Use `Course`/`Book`/`Product` JSON-LD as appropriate.

## Persistent UI legibility

Same rule. Sticky header AA contrast.

## Info product landing copy red flags (forbidden patterns)

These are the phrases that make info product landings indistinguishable:

- **"Unlock your potential"**, **"unleash your X"** — hollow.
- **"Game-changer"**, **"life-changing"**, **"transformational"**.
- **"Secrets"** — "the secrets of...", "5 secrets to..."
- **"Mastery"** as suffix — "X mastery" for everything.
- **"Step-by-step blueprint"** — every info product has one. Useless.
- **"Proven framework"** — proven by whom?
- **"Insider"** — "insider tips", "insider knowledge".
- **"Ultimate guide"** — by whose measure.
- **"What if I told you..."** as opener — manipulative.
- **"Are you struggling with...?"** as opener — same.
- **"Here's the thing nobody tells you about X"** — same.
- **"This isn't another X course / book / newsletter"** — protests too
  much.
- **"You'll be amazed"**, **"You won't believe"** — never.
- **"Limited spots"** without an actual cap — fake scarcity.
- **"This price won't last"** without an actual deadline — fake urgency.

If the brand voice in `instance/brand.md` declares these acceptable
(rare and usually a smell), the agent follows the brand. Otherwise the
species rejects them.

## Visual restraint (info product specifics)

The info product genre has its own homogeneous aesthetic. Forbidden by
default:

- **Hero with a gradient background and centered "BUY NOW" CTA in a
  glowing button.** The dominant 2024-2026 info product look. Reads
  as "scammy" to qualified visitors.
- **Floating product mockup of a laptop showing a video frame**, often
  tilted, often with a "PLAY" overlay button that doesn't actually
  play.
- **Animated count-up of "students enrolled" or "lives changed"**.
- **Three-color gradient on the instructor's name** — common in
  coaching landings.
- **"As Seen On" logo bar with grayed-out logos** (Forbes, Entrepreneur,
  Huffington Post) when the only "feature" was a paid contributor
  article. Forbidden unless real and source-linked.
- **Star rating widget** with 4.9/5 and no source.
- **Countdown timer that resets when the page reloads**. Manipulative
  fake urgency. Forbidden absolutely.
- **Exit-intent popup** offering a discount. Anti-pattern.
- **Sticky "12 people enrolled in the last hour" widget**. Often
  fabricated. Forbidden.
- **Gigantic CTA buttons** with ALL CAPS, exclamation marks, and
  emoji. Overheated.

## Hero specifically

- Real screenshot of the product (a slide from the course, the book
  cover, a newsletter sample) > illustration > abstract render.
- Maximum 2 lines of headline.
- Subhead is a sentence, not three clauses.
- One primary CTA, optionally one secondary anchor link to syllabus.
- No tilted laptop mockup. No glowing buttons.

## Pricing section specifically

- Same tabular layout as SaaS landing.
- Maximum 2 tiers in v0.1 (more is overkill for info products of this
  scale).
- Early-bird pricing rendered honestly: regular price visible,
  current discounted price visible, deadline visible, what changes
  after deadline visible.
- Money-back guarantee, if offered, stated with the actual terms (X
  days, what counts as a refund request).
- Payment plans rendered alongside one-time price if both available.

## Testimonials specifically

- Maximum 8 testimonials displayed; more is overkill and triggers
  skepticism.
- Each testimonial: quote, author name, author role (or relevant
  context — "took the course in cohort 3"), optional photo, optional
  link to verify (LinkedIn, X, company).
- No fake video testimonials with stock-actor people.
- No "5 stars" graphics over each testimonial — implies an average
  rating that doesn't exist.

## Typography

- Maximum 2 type families.
- The body type is comfortable to read for long sections (info product
  landings are read more than scanned, especially the curriculum and
  FAQ sections).
- Tabular figures for prices.

## Length discipline

The total scroll length should be ≤ 8 viewport heights desktop. Longer
than SaaS landing (info products legitimately have more to explain),
but not infinitely long. Pages over 10 viewports usually have padding,
not content.
