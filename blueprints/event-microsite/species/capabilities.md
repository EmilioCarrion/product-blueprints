# Capabilities

What an event microsite **must** be able to do.

---

## C1. Five-second comprehension (MUST)

Above the fold, a visitor must answer three questions:

- **What is the event?** (name + format: conference / workshop /
  meetup / wedding / retreat).
- **When and where?** (date and city/venue).
- **What action can I take?** (Register / RSVP / Get tickets).

**Acceptance:**

- Hero contains event name as `<h1>`.
- Date and location visible above the fold (desktop and mobile).
- Primary CTA visible above the fold.
- If the event is in the future and registration is open, CTA leads to
  registration. If the event is past, CTA shows recordings/photos or
  is replaced by an archive notice.

---

## C2. Date and timezone correctness (MUST)

Events live in time. Wrong dates kill events.

**Acceptance:**

- Every date/time on the page renders with the event's declared
  timezone visible (e.g., "Sat 12 Sep 2026, 09:00 GMT" not just
  "09:00").
- The hero shows day-of-week, full date, and timezone — not abbreviated.
- A `<time datetime="...">` element wraps every date/time for machine
  readability.
- Calendar download (.ics) reflects the same timezone correctly.
- If the event is in multiple timezones (online events), the agent
  renders the primary timezone with a note like "Times shown in CET;
  attendee times may vary".

---

## C3. Registration path (MUST)

The path to register is unmissable.

**Acceptance:**

- Primary CTA appears at minimum 3 times: hero, after agenda, final
  CTA section.
- All registration CTAs link to `instance/config/integrations.yaml` →
  `registration.url`.
- If `registration.status` is `closed` or `sold_out`, the CTA is
  replaced with the appropriate notice (and a waitlist link if
  declared).
- Pre-event countdown (if `instance/config/event.yaml` declares
  `show_countdown: true`) renders in JS-free CSS or minimal JS,
  ≤ 1 KB shipped.

---

## C4. Agenda rendering (MUST)

If `instance/content/agenda.yaml` declares sessions, they render with
hierarchy and time.

**Acceptance:**

- Sessions grouped by day (if multi-day).
- Each session shows: start/end time, title, speakers (linked to
  speakers section), track/room (if multi-track).
- Multi-track agenda renders columns (desktop) or stacked tabs (mobile)
  per track.
- Lunch breaks, coffee breaks, networking blocks render as session
  items but visually distinct.
- If the event is past, the agenda still renders (historical record),
  with optional links to recordings per session.

---

## C5. Speakers (SHOULD)

If declared, render with photo, name, role/company, bio, optional
social links.

**Acceptance:**

- Speakers rendered in a grid or list per `stack/components.md`.
- Each speaker has alt text on photo describing person + role.
- If `instance/content/speakers.yaml` is empty, the speakers section
  is omitted (not filled with placeholders).

---

## C6. Venue and location (MUST for in-person events)

For in-person events, the venue is critical.

**Acceptance:**

- Venue section shows: full address, map (post-consent Leaflet, see
  integrations/maps.md), getting-there guidance (transit, parking, "X
  minutes from Y").
- For online events, the venue section is replaced with a "Joining
  the event" section explaining when/how the link will be sent.
- For hybrid events, both sections render.

---

## C7. Accessibility (MUST)

WCAG 2.1 AA. Same baseline.

---

## C8. Performance (MUST)

Lighthouse Performance ≥ 95 mobile. Same as SaaS landing — single page
should be fast.

**Acceptance:**

- LCP ≤ 2.0s mobile.
- First-party JS ≤ 50 KB gzipped (countdown excluded; if countdown is
  enabled, +5 KB allowance).
- Speaker photos served WebP/AVIF with width/height.

---

## C9. SEO + Event schema (MUST)

Google rich results for events depend on JSON-LD `Event` schema.

**Acceptance:**

- `<script type="application/ld+json">` with valid `Event` schema
  containing: name, startDate, endDate, location (PostalAddress for
  in-person, virtualLocation for online), organizer, image, offers
  (ticket info), eventStatus, eventAttendanceMode.
- OG tags with event name, date, venue.
- Twitter card.
- Canonical URL from `site.yaml` → `site_url`.

---

## C10. Privacy (MUST)

Same baseline as SaaS landing.

- No third-party scripts before consent (except cookieless analytics).
- `/privacy` page exists.
- Map and registration iframes (if used) are consent-gated.

---

## C11. Calendar download (SHOULD)

`.ics` file linked from the hero or the venue section.

**Acceptance:**

- File generated at build time (no runtime calls).
- Includes correct timezone.
- File size ≤ 5 KB.

---

## C12. FAQ (SHOULD)

If `instance/content/faq.yaml` declares questions, they render in an
expand/collapse pattern that's also keyboard-accessible.

---

## C13. Post-event archive mode (SHOULD)

When the event has passed (current build time > `event.dates.end_at`):

- Hero replaces registration CTA with "This event has ended" + link to
  recordings/photos if declared.
- Agenda gains "Watch recording" links per session if declared.
- A new "Thank you" section appears at top of page.

---

## C14. 404 (SHOULD)

Branded 404 with link back to event home and to registration (or
archive if past).
