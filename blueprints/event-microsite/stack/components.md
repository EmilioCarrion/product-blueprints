# Stack: Components

Canonical patterns. Intent specs.

## BaseLayout

Standard. Skip-link, head, header, slot, footer, consent banner.

## Header

- Event name on left, primary CTA on right.
- Sticky after hero scrolls. Opaque background when sticky.
- No nav menu — single-page, anchors only.

## Hero

- Event name `<h1>`.
- Date range and location (city) as subhead.
- Primary CTA (Register / Join waitlist / Sold out / depends on
  status).
- Optional: Countdown component if `event.dates.show_countdown: true`.
- Optional: hero image (venue, prior edition) — single image, no
  gallery, no video.

NOT: countdown as the dominant element. The event identity comes first.

## Countdown

CSS-driven where possible. If JS is needed, ≤ 5 KB. Updates every
second client-side. Renders only pre-event mode. Hidden in archive
mode.

## About

Markdown body from `instance/content/event.yaml` → tagline + an
optional longer description. 2-4 paragraphs maximum.

## Agenda

Per `species/capabilities.md` C4. Multi-day → grouped by day. Multi-
track → columns desktop, tabs mobile. Time + title + speaker chips +
room.

Sessions with `type: break|lunch|networking|registration` rendered
differently — lighter weight, no speakers expected.

In archive mode: each session shows "Watch recording" link if
`recording_url` declared.

## Speakers

Conditional: renders only if `speakers.yaml` has entries.

Grid layout. Each card: photo, name, role + company, short bio (3
sentences max), social icons.

If `featured: true` flagged on some speakers, the agent MAY render a
keynote/featured row above the rest. But the species explicitly does
NOT require this — single uniform grid is also acceptable, and is
preferred when all speakers are roughly equal.

## Venue

For in-person: address card + Leaflet map (consent-gated, post-consent)
+ getting-there notes + .ics download link.
For online: "How to join" with virtual_url and timing.
For hybrid: both.

## Registration

Section repeating the primary CTA with renewed framing. Status-aware
(see C3).

## ArchiveBanner

Renders ABOVE the hero in archive mode. Brief thank-you message +
links to recordings/photos.

## FAQ

Conditional: renders only if `faq.yaml` has entries. Expand/collapse
pattern, keyboard-accessible, max 10 questions.

## Footer

- Event name, edition, copyright.
- Organizer name + link.
- Privacy, optional code-of-conduct.
- Optional social handles for the event itself.
- Cookies preferences link.

## ConsentBanner

Same pattern as other blueprints. Renders only if any integration
requires consent.

## What NOT to render

- Sponsor wall above content. Sponsors come AFTER agenda.
- Press logos.
- Newsletter signup.
- "Past speakers" carousel from prior editions.
- Photos of "diverse audience clapping".
- "Featured speakers" giant section above regular speaker list.
- Social wall / Twitter feed embed.
