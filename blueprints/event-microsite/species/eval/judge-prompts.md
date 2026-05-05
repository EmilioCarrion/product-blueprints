# Judge prompts

LLM-as-a-judge qualitative evaluations.

## Prompt 1: Five-second test

> You are someone who got the link to this event from a colleague's
> Slack message. You have 5 seconds before deciding to read more or
> close the tab.
>
> Look at the screenshot of the hero. Without scrolling.
>
> Answer:
> - What is this event?
> - When and where?
> - What can I do here?
>
> Score 1-10 based on confidence and correctness.

## Prompt 2: Decision support

> You are a senior engineer considering whether to attend. Cost: 2
> days plus a flight. Read the page (screenshots provided).
>
> Score 1-10:
> - Can you decide whether to attend within 2-3 minutes of reading?
> - Are speaker bios concrete enough to evaluate quality?
> - Is the agenda specific enough to know what you'd learn?
> - Is the venue clear, with logistics info?
> - Are practical details (price, dates, registration deadline)
>   visible without searching?

## Prompt 3: Date and time correctness

> Compare every date/time on the page against the source data in
> `instance/content/event.yaml` and `agenda.yaml`.
>
> Score 1-10:
> - All times include timezone explicitly?
> - All dates render in human-readable format?
> - Multi-day events show date range correctly?
> - Past events use past tense?
> - .ics file (download) has correct dates and timezone?
>
> Any mismatch counts -1. Floor at 1.

## Prompt 4: Anti-pattern check

> Score 1-10 (10 = no anti-patterns).
>
> Detect and deduct:
> - Save-the-date hero with no concrete date (-3)
> - Countdown as dominant hero element (-2)
> - Auto-playing background video (-3)
> - Sponsor logos rendered before agenda (-2)
> - Stock "diverse audience clapping" photo (-3)
> - Modal popup on first visit (-3)
> - Speaker carousel (-2)
> - "Featured speakers" section above the rest of the speakers (-1)
> - Hashtag as hero element (-1)

## Prompt 5: Brand voice

> Read `instance/brand.md`. Compare the tone, vocabulary, and visual
> direction to the rendered page.
>
> Score 1-10. Cite specific copy or visual choices that match or
> mismatch.

## Prompt 6: Registration friction

> Trace the path from any point on the page to "I have submitted my
> registration".
>
> Score 1-10:
> - Can you reach the registration provider in 1 click from any
>   position on the page?
> - Is the CTA destination working?
> - Does CTA label match `registration.label` in the instance?
> - For non-open status (waitlist/closed/sold_out/invite_only), is
>   the messaging clear?

## Prompt 7: Overall fitness

> Score 1-10. 100-200 words on:
> - Single thing the page does best.
> - Single thing it does worst.
> - One change that would most improve fitness.
>
> Would you, as a busy professional, register based on this page?

## Aggregation

Composite is simple average. Prompts 1, 2, 3 are most diagnostic.
