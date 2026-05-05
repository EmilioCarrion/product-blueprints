# Quality

How an event microsite does what it does well.

---

## Performance budgets

Same baseline as SaaS landing.

- Lighthouse Performance ≥ 95 mobile.
- LCP ≤ 2.0s, CLS ≤ 0.05.
- First-party JS ≤ 50 KB gzipped (60 KB if countdown enabled).
- Speaker photos: max 200 KB per image, WebP/AVIF.
- Hero image: max 250 KB.

## Accessibility floor

WCAG 2.1 AA. Specific to events:

- Speaker photos must have meaningful alt text — name + role, not just
  "speaker photo".
- Agenda time elements use proper `<time datetime="...">`.
- Multi-track agenda tabs are keyboard-navigable.
- Map fallback (pre-consent) must include the textual address.

## SEO floor

- Event JSON-LD valid against Google's structured data testing tool.
- Canonical URL with event name and year in slug pattern (e.g.,
  `/northlatitude-2027` if multi-event subdomain, or just `/` if
  per-domain).

## Persistent UI legibility

Same rule. Sticky headers must maintain AA contrast against worst-case
backdrop.

## Anti-patterns (forbidden defaults)

Common event website mistakes the agent must avoid:

- **"Save the date" hero with no concrete date.** If the date is set,
  show it. If not, the page shouldn't be live yet.
- **Countdown as the dominant hero element** — countdowns are
  supplementary, not the headline. The visitor wants to know what the
  event IS first, when second.
- **Auto-playing background video of last year's event** — bandwidth
  cost, hostile on mobile, frequently inaccessible.
- **Sponsor logos as the third section.** Sponsors come late on the
  page (after agenda, before footer), not early. Putting sponsors
  above content reads as "this event is for sponsors, not for me".
- **"Featured speakers"** with three star names that buries the rest
  of the speakers. If you have keynote vs other distinction, render it
  as agenda metadata, not as a separate hierarchy section.
- **Modal overlay on first visit** asking to subscribe to a newsletter
  before the visitor has seen anything. Hostile.
- **Stock photos of "diverse audience clapping"** as section
  backgrounds.
- **"#hashtag everywhere"** branding without context. The hashtag goes
  in the footer or social section, not as a hero element.

## Visual restraint

- No carousels for speakers, sessions, or sponsors.
- No tilted/floating event card mockups.
- No glassmorphism cards.
- No animated gradient text.
- No particle/canvas backgrounds.
- No counter animations on attendee counts.
- Maximum 2 type families.

## Date and time presentation

- Always render full date in human format ("Saturday 12 September
  2026"), not abbreviated for the headline.
- Always include timezone when showing time of day.
- For multi-day events, the date range is "12-14 September 2026", not
  "12/09 - 14/09".
- Past events: tense changes everywhere. "We met in Reykjavík" not
  "Join us in Reykjavík".

## Length discipline

The total scroll length should be ≤ 6 viewport heights desktop. Events
with very long agendas can be longer if the agenda is the main
content; otherwise the page is bloated.

## Content density

- Speaker bios: max 3 sentences. Longer bios go in linked individual
  pages, but v0.1 doesn't generate those.
- Session descriptions: 1-3 sentences. Longer = abstracts page (out of
  scope v0.1).
- FAQ: max 10 questions. More than that suggests the structure of the
  page is wrong.
