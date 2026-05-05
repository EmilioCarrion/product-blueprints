# Judge prompts

LLM-as-a-judge prompts for the qualitative evaluations. These complement
the binary checklist in `must-have.yaml` and the numerical Lighthouse
thresholds. They assess things that are real but not mechanically
verifiable: brand coherence, copy quality, visual restraint, atmosphere.

## How to use

After regeneration, the operator (or the agent itself, if confident) runs
each prompt with a vision-capable LLM. Inputs to the judge:

- Screenshots of the site at standard breakpoints (mobile 390px, desktop
  1440px) for: home, menu, contact/reservar, story.
- The `instance/brand.md` file as text.
- The `instance/content/restaurant.yaml` and `story.yaml` as text.

The judge returns: score (1-10), reasoning, top-3 issues, top-3 strengths.

Scores below 7 are reported as "needs human review" in the regeneration
report. The agent does NOT iterate on judge feedback in v1 (one-shot mode).

## Prompt 1: Brand coherence

> You are evaluating whether a generated restaurant website is consistent
> with its brand description.
>
> Read the brand description provided. Now look at the screenshots of the
> generated site.
>
> Score 1-10 the degree to which a person familiar with the brand
> description would recognize this site as belonging to that brand.
>
> Specifically assess:
> - Visual atmosphere (does the palette, typography, imagery match the
>   described mood?).
> - Tone of copy (does the writing voice match the described brand voice?).
> - Restraint (does the site feel restaurant-like, or does it borrow
>   visual conventions from SaaS / luxury / corporate that the brand
>   description rejects?).
>
> Reasoning is required. Give 3 specific strengths and 3 specific issues
> with screenshots/quotes as evidence.

## Prompt 2: Calibration honesty

> You are evaluating whether a restaurant website helps a first-time
> visitor make an accurate decision about whether to dine here.
>
> Imagine you are a Valencia local in your late 30s, looking for a
> Saturday dinner spot. Browse the screenshots and the public copy.
>
> Score 1-10:
> - Within 30 seconds of landing on the home page, can you decide
>   confidently whether this restaurant is for you?
> - Is the site selling, calibrating, or undersellung?
> - Is there friction between the brand promise and the practical
>   experience (e.g. "intimate bistro" but a corporate-feeling reservation
>   flow)?
>
> Penalize: oversell ("crafted experiences", "elevated", "curated"),
> vague hero copy that could apply to any restaurant, hidden practical
> info.
>
> Reward: specificity, restraint, clear practical answers.

## Prompt 3: Visual restraint

> You are evaluating whether a generated restaurant website has fallen
> into common LLM-generated design failure modes.
>
> Look at the screenshots and the rendered HTML. Score 1-10 (10 = no
> failure modes detected).
>
> Failure modes to detect:
> - Brand-color gradients on the hero (-3 if present without override).
> - Carousel for primary content (menu, signature dishes, hero) (-3).
> - Decorative emoji as bullets or section dividers (-2).
> - Icon for every list item where icons add no semantic value (-2).
> - Generic SaaS-like hero ("Welcome to our restaurant. We craft
>   experiences with passion.") (-3).
> - Parallax scrolling on any content (-3).
> - "As seen in" badges or fake press logos (-3).
> - Centered prose blocks longer than 80 characters per line (-1).
> - Auto-playing video or audio (-3).
>
> Start at 10, deduct as listed, floor at 1. Cite each deduction with a
> specific screenshot reference.

## Prompt 4: Menu legibility

> You are evaluating whether the menu page works as a menu.
>
> A menu's job is to let a hungry person decide what to order. Score
> 1-10 on:
>
> - **Scannability:** can you find a category, then a dish, in under 10
>   seconds?
> - **Price clarity:** are prices unambiguous, aligned, easy to compare?
> - **Allergen visibility:** if you have a tree-nut allergy, can you
>   identify safe dishes without reading every description?
> - **Typography:** does the menu read as a menu (typeset, hierarchical,
>   restrained) or as a SaaS feature list (cards, icons, badges)?
> - **Density:** is there enough information per dish to decide, without
>   so much that the menu becomes a wall of text?
>
> A menu styled like a Notion page or a Stripe pricing table loses 3
> points. A menu that uses tabular numerals and clear category breaks
> gains 1 point.

## Prompt 5: Reservation friction

> You are evaluating the reservation flow before consent and after consent.
>
> Score 1-10 on:
>
> - Can a user who declines cookies still book? (phone fallback works
>   and is prominent → +1; only buried in footer → 0; not present → -3)
> - Is the path from any page to the reservation flow ≤ 2 clicks?
> - Does the post-consent widget feel integrated or pasted on?
> - Does the page provide useful context next to the widget (hours
>   reminder, group size guidance, allergy contact route)?

## Prompt 6: i18n quality

> You are evaluating the multi-language implementation.
>
> Compare the ES and EN versions of: home, menu, contact.
>
> Score 1-10:
>
> - Translation quality (no machine-translation tells, idiomatic).
> - Cultural appropriateness (e.g. "Patatas bravas" not translated to
>   "Brave potatoes"; "guisos de mercado" given a sensible English gloss).
> - Layout parity (does EN copy length break layouts that worked for ES?).
> - Switcher behavior (does switching locale on /es/menu land on /en/menu,
>   not on /en/?).
> - Hreflang and html lang correctness (verify in HTML source).

## Prompt 7: Overall fitness

> Final composite assessment.
>
> Score 1-10. This is your overall judgment of whether this is a
> production-quality restaurant website that you would be proud to ship
> for this brand.
>
> Then write 100-200 words on:
>
> - The single thing the site does best.
> - The single thing the site does worst.
> - One specific change that would most improve overall fitness.

## Aggregation

The regeneration report includes the score for each prompt and the
overall composite (simple average). For the experiment, this composite
score is one of the headline numbers — but it is not the only one. The
must-have checklist failure count and the dna-gaps.md item count matter
at least as much.
