# Judge prompts

LLM-as-a-judge qualitative evaluations.

## Prompt 1: Five-second test

> You're a senior practitioner. Someone shared this product link with
> you. You have 5 seconds.
>
> Look at the hero screenshot. Then close it.
>
> Without re-opening:
> - What is this product? (course, book, cohort, etc.)
> - What's the subject?
> - Who is it for?
>
> Score 1-10. 10 = answered all three with confidence.

## Prompt 2: Decision support

> You are a senior practitioner considering enrolling. The price is
> meaningful but not life-changing.
>
> Read the page. Score 1-10:
> - Can you decide whether to enroll within 5-10 minutes of reading?
> - Are outcomes specific enough to know what you'll be able to do
>   after?
> - Is the curriculum specific enough to know what you'll cover?
> - Is the instructor's credibility clear?
> - Are pricing and refund terms clear?
> - Does the page help you disqualify yourself if you're not the
>   audience?

## Prompt 3: Voice match

> Read `instance/brand.md`. Compare to rendered copy on the page.
>
> Score 1-10:
> - Does the copy use the words declared as "do use"?
> - Does it avoid words declared as "do not use"?
> - Does it avoid the species' forbidden patterns (mastery, secrets,
>   blueprints, transformative, unleash, etc.)?
> - Does the technical specificity match the audience?

## Prompt 4: Info product anti-pattern check

> Score 1-10 (10 = no anti-patterns).
>
> Detect and deduct:
> - Hero with gradient background and centered "BUY NOW" button (-3)
> - Tilted laptop mockup with "PLAY" overlay that doesn't play (-2)
> - Animated counter for "students enrolled" (-2)
> - Three-color gradient on instructor name (-1)
> - "As Seen On" logo bar without source links (-3)
> - Star rating widget without source (-2)
> - Countdown that resets on reload (-3)
> - Exit-intent popup (-3)
> - Sticky "X people enrolled in last hour" widget (-3)
> - ALL CAPS CTA buttons with emoji (-2)
> - Fake "limited spots" without declared cap (-2)

## Prompt 5: Curriculum specificity

> Read the curriculum section.
>
> Score 1-10:
> - Are module titles specific or generic?
> - Are module summaries informative?
> - For long curricula (> 6 modules), is collapse used?
> - Could a knowledgeable visitor predict what they'd learn from each
>   module by the title alone?

## Prompt 6: Honest social proof

> Examine the testimonials, student counts, and press mentions.
>
> Score 1-10:
> - Are testimonials attributed (name + context)?
> - Are testimonials linked to verify (LinkedIn, X)?
> - Is any student count backed by an as_of date?
> - Are press mentions linked to actual articles?
> - Does the page resist inflating its credibility?
>
> Penalize aggressively for any whiff of fabrication.

## Prompt 7: Pricing readability

> Score 1-10:
> - Is the price the most prominent element in each tier card?
> - Currency explicit?
> - If early-bird: regular price, current price, deadline all visible?
> - Money-back terms (if any) clear?
> - Payment plans (if any) shown alongside one-time price?

## Prompt 8: FAQ quality

> Score 1-10:
> - Does FAQ address the real friction points before checkout?
> - Are answers specific and useful, or evasive?
> - Are common topics covered: who-it's-for, delivery format, access
>   duration, refund policy, time commitment?
> - Are FAQ items keyboard-accessible (test by tabbing)?

## Prompt 9: Overall fitness

> Score 1-10. 100-200 words on:
> - Best thing the page does.
> - Worst thing it does.
> - One change that would most improve fitness.
>
> Would you, as a thoughtful buyer, enroll? Why or why not?

## Aggregation

Composite is simple average. Prompts 1, 2, 4, and 6 are most
diagnostic; weight them more in your reading.
