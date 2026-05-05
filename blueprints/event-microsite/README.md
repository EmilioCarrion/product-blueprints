# Blueprint: Event Microsite

A regenerable DNA for a single-event website: conference, workshop,
meetup, wedding, retreat. Time-bounded — the site has a date, a
location, an agenda, and a registration. After the event, the same
blueprint can regenerate an "archive" version with recordings/photos.

## What the regenerated product produces

- **Single-page event site** with: hero (event name, date, location,
  primary CTA), about, agenda, speakers/hosts, location/venue,
  registration, FAQ, footer.
- **Date and time handling** with timezone-aware rendering, calendar
  download (.ics), and "event has X days/hours left" countdown if
  configured.
- **Registration flow** via configured provider (Tito, Eventbrite,
  Luma, Tally, or external link).
- **Map** with venue location (consent-gated, OSM tiles).
- **Speakers** with photos, bios, optional social links.
- **Agenda** rendered from structured data with sessions, times,
  speakers per session, room assignment if multi-track.
- **OG image** auto-generated with event name + date + venue.
- **JSON-LD `Event` schema** for Google search rich results.
- **404 + post-event mode** — when the date has passed, the agent
  renders an archive view instead of registration CTAs.

## What it does NOT include

- **No multi-event support** — one event per site. A series of events
  needs a different blueprint.
- **No ticketing engine** — registration goes to a third-party.
- **No livestream embed** in v0.1 (out of scope; can be added in v0.2).
- **No sponsor management** — sponsor logos render only if declared.
- **No CFP / call for proposals page** — separate concern.

## Stack

Astro 4+ static. Tailwind 3. TypeScript strict. Same as other
blueprints.

## Default integrations

- **Registration**: external URL (Tito event page, Luma event, Tally
  form, Eventbrite). Link-out, no embed by default.
- **Map**: OSM + Carto tiles via Leaflet (same as restaurant).
- **Calendar**: client-side .ics generation (no third-party).

## How to use

```bash
cd blueprints/event-microsite
cp -r instance.example instance
# Edit instance/, run agent.
```

## Reference instance

`instance.example/` is **NorthLatitude 2027**, a fictional one-day
remote-work and engineering culture conference in Reykjavík. Single
day, single track, ~150 attendees. Designed to be an unambitious but
carefully detailed instance.

## Status

**v0.1.** Ported from the framework conventions of other blueprints,
not yet validated end-to-end.

## License

MIT.
