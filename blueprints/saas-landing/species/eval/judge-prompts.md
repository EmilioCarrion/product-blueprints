# Judge prompts

LLM-as-a-judge qualitative evaluations. Run after regeneration with a
vision-capable LLM. Scores below 7 are flagged "needs human review".

## Prompt 1: Five-second test

> You are a senior IC at a 20-person SaaS company. You're evaluating
> tools to bring to your team. You have 5 seconds.
>
> Look at the screenshot of the hero section above the fold. Then close
> the screenshot.
>
> Without re-opening the screenshot, answer:
> - What does this product do?
> - Who is it for?
> - What's the primary action available?
>
> Now compare your answers to the truth (provided separately by the
> operator).
>
> Score 1-10. 10 = correctly answered all three with confidence. 1 =
> couldn't answer any without re-checking.

## Prompt 2: Voice match

> You are evaluating whether the landing page's copy matches the brand
> voice description.
>
> Read `instance/brand.md` (provided). Then read the screenshots of
> hero, problem, solution, features, pricing, final CTA.
>
> Score 1-10:
> - Does the copy use the words and patterns the brand declares as "do
>   use"?
> - Does the copy avoid the words the brand declares as "do not use"?
> - Does the copy avoid the species' forbidden phrases (powerful,
>   intuitive, seamless, transform, AI-powered without specifics, etc.)?
> - Does the technical specificity match the audience (technical
>   audiences get technical claims; non-technical audiences get outcome
>   claims)?
>
> Cite specific phrases as evidence.

## Prompt 3: SaaS aesthetic gravity

> You are evaluating whether the landing has fallen into the
> homogeneous SaaS landing visual template.
>
> Score 1-10 (10 = no signs of falling into the template).
>
> Failure modes to detect:
> - Hero gradient mesh / aurora background (-3)
> - Tilted product screenshot with dropshadow (-2)
> - Glassmorphism cards (-2)
> - Three-icon feature row with one-word features (-3)
> - Animated gradient borders on CTAs (-2)
> - Particle backgrounds (-2)
> - Auto-playing background video (-3)
> - Counter animations on metrics (-1)
> - Logo carousel for "trusted by" (-2)
> - Generic stock photo of "diverse team" (-3)
>
> Start at 10, deduct, floor at 1. Cite each deduction with screenshot
> reference.

## Prompt 4: Calibration honesty

> You are evaluating whether the landing helps a qualified visitor make
> an accurate decision about whether to sign up.
>
> Score 1-10:
> - After reading the page, can you confidently say WHO this product is
>   for? (Specific roles/teams, not "modern teams".)
> - Can you confidently say WHO this product is NOT for?
> - Are technical claims specific enough to verify (named integrations,
>   stack details, concrete numbers)?
> - Does the page oversell, calibrate, or undersell?
>
> Penalize: vague positioning that could apply to ten competitors,
> hidden pricing without justification, inflated metrics.
>
> Reward: specificity, restraint, willingness to disqualify wrong-fit
> visitors.

## Prompt 5: Pricing readability

> Score 1-10:
> - Can you compare two plans within 10 seconds, scanning vertically?
> - Is the price the largest type within each plan card?
> - Is the recommended plan emphasized through a single mechanism, not
>   three?
> - Is the currency clear in every price?
> - If there's an annual/monthly toggle, does it switch all plans
>   simultaneously? Does the URL reflect state?
> - Are "Contact us" plans clearly differentiated from priced plans?

## Prompt 6: Conversion path coherence

> Trace the path from any point on the landing to a conversion event
> (signup, demo booking).
>
> Score 1-10:
> - Is the primary CTA always within 1 viewport-scroll of any position
>   on the page (sticky header or section CTA)?
> - Do all CTA instances lead to the same destination (or to the
>   semantically intended one — primary vs demo)?
> - If the secondary CTA exists (e.g., demo booking), is it clearly
>   visually subordinate to the primary?
> - Is there friction between intention to convert and the action
>   (modal traps, scroll hijacking, sticky popups)?

## Prompt 7: Overall fitness

> Final composite. Score 1-10 with 100-200 words on:
>
> - The single thing the landing does best.
> - The single thing it does worst.
> - One specific change that would most improve overall fitness.
>
> Would you, as a senior IC, share this URL with your team? Why or why
> not?

## Aggregation

The regeneration report records each score. Composite is simple
average. The prompt 1 (five-second test) and prompt 4 (calibration) are
the most diagnostic; weight them more in your reading.
