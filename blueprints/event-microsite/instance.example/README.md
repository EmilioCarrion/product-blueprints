# Personalize for your event

This folder is **NorthLatitude 2027**, a fictional one-day single-track
conference in Reykjavík. It exists as reference and starting template.

## Don't edit this folder

```bash
cp -r instance.example instance
```

The agent reads `instance/` if it exists; falls back to
`instance.example/`.

## What to edit and in what order

For your own `instance/`, edit in this order. Twenty minutes for a
working version; an hour for a careful one with all sessions filled in.

### 1. `brand.md` — identity (highest leverage)

The agent derives visual tokens from this. Use NorthLatitude as
reference for structure. Useful sections: name, what the event is, who
it's for, voice (with do/don't lists), what it is NOT, visual
references, suggested palette and typography, the brand test.

### 2. `content/event.yaml` — the core event metadata

Validated against `species/contracts/event.schema.json`.

The most consequential file alongside `brand.md`. Includes:

- `name`, optional `edition`, `tagline`.
- `format` (conference / workshop / meetup / wedding / retreat /
  summit / hackathon / festival).
- `attendance_mode` (in-person / online / hybrid).
- `dates` — **the timezone matters**. Use IANA names ("Europe/Madrid",
  "America/New_York"). The .ics file and all rendered times derive
  from this.
- `location` — full address with `geo.lat`/`geo.lon` (look up your
  venue in OpenStreetMap and copy the coordinates).
- `organizer` — your collective/company.
- `registration` — status (`open` / `waitlist` / `closed` / `sold_out`
  / `invite_only`), URL, optional waitlist URL.
- `archive` — leave empty pre-event. Fill in after the event when
  recordings/photos are ready, then regenerate to switch the page to
  archive mode.

Three places people get stuck:

- **Wrong timezone.** Copy/pasting an ISO datetime with the wrong
  offset is the most common bug. Use a tool like timeanddate.com to
  verify.
- **Sloppy address.** The map and JSON-LD `Event` schema both consume
  the address. Test the lat/lon by pasting into Google Maps before
  trusting it.
- **Vague tagline.** "An unforgettable experience" is not a tagline;
  it is filler. Be concrete.

### 3. `content/agenda.yaml` — the schedule

Validated against `species/contracts/agenda.schema.json`.

Each session has: `id`, `type`, `title`, `start_at`, `end_at`,
optional `description`, `speakers` (array of speaker IDs), `track` (if
multi-track), `room`.

Session types: `talk`, `workshop`, `panel`, `keynote`, `break`,
`lunch`, `networking`, `registration`, `other`. The species styles
breaks differently than talks.

For multi-track events, declare `tracks` with IDs and assign each
session a `track`.

For events whose agenda isn't finalized: still declare structure with
TBD titles; the species would rather see "TBD" than nothing.

### 4. `content/speakers.yaml` — the speakers

Optional. Empty array = section omitted.

Required per speaker: `id`, `name`, `bio`. Strongly recommended:
`role`, `company`, `photo`, `social` links.

The `featured: true` flag is optional and lightly used — the species
does NOT require a separate "Featured speakers" section, and prefers
a uniform grid. Use `featured` only if your event has a clear keynote
distinction.

### 5. `content/faq.yaml` — optional

If declared, render as expand/collapse. Max 10 questions in v0.1.

If your event has fewer than 5 FAQs to write, the section is probably
not needed — fold the answers into the appropriate section instead.

### 6. `config/site.yaml` — domain

Your production URL. All canonicals derive from it.

### 7. `config/i18n.yaml` — languages

Most events are single-locale. NorthLatitude is EN-only. To add a
locale, list it in `locales` and switch `url_strategy` to `prefix`.

### 8. `config/integrations.yaml` — third parties

- **Registration** — link-out by default. Provider-aware (Tito,
  Eventbrite, Luma, Tally, custom). For embed mode, see
  `species/integrations/registration.md`.
- **Maps** — same OSM+Carto setup as the restaurant blueprint.
  Consent-gated.
- **Analytics** — Plausible by default.

### 9. `overrides.md` — only if needed

Document divergences from the species. Empty by default.

## What NOT to touch

- `.generated/` — agent's territory.
- `species/`, `stack/` — these are NOT the instance.

## Switching from pre-event to archive mode

After your event, fill in:

```yaml
archive:
  thank_you_message:
    en: "Thank you to everyone who came..."
  recordings_url: "https://..."
  photos_url: "https://..."
```

Then regenerate. The agent detects the date is past and renders the
archive view automatically. Speaker cards and agenda items gain
"Watch recording" links if `recording_url` is filled per session in
`agenda.yaml`.

## Quick validation before launch

1. Brand voice in `brand.md` — concrete, not generic?
2. `event.yaml` timezone correct? Lat/lon verified?
3. Every agenda session has start/end times in the same timezone?
4. Every session referencing a speaker uses an ID that exists in
   `speakers.yaml`?
5. Registration `status` matches reality (don't ship "open" if it's
   actually a waitlist)?
6. `site_url` is your real domain (or knowingly placeholder)?

If yes to all, run the agent.
