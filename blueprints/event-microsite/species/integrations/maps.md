# Integration: Maps (OpenStreetMap + Carto)

Maps must be free of cost and free of Google. v1 uses OpenStreetMap data
rendered with Carto-hosted tiles via Leaflet.

## Capability satisfied

C2 (Practical information access) — embedded map.

## Provider stack

- **Map data:** OpenStreetMap (https://www.openstreetmap.org).
- **Tiles:** Carto basemaps (https://carto.com/basemaps/) — free for
  reasonable use, requires attribution.
- **Library:** Leaflet (https://leafletjs.com), MIT licensed.

### Tile style choice

Use **Carto Voyager** as the default style (warm, readable, low contrast,
fits a hospitality brand better than satellite or high-contrast styles).

Tile URL template:

```
https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}.png
```

Subdomains: `a`, `b`, `c`, `d`.

If the brand description in `instance/brand.md` strongly suggests a darker
or moodier surface, the agent MAY switch to **Carto Dark Matter** but must
note the decision in `dna-gaps.md`.

## Data the instance must provide

The map needs no per-instance config beyond the geo coordinates already
present in `instance/content/restaurant.yaml` under `address.geo`.

Optional config in `instance/config/integrations.yaml`:

```yaml
maps:
  provider: osm-carto
  style: voyager           # or 'dark-matter'
  zoom: 16                 # default zoom; 15-17 is sane for a restaurant
  consent_required: true   # tiles load from third-party CDN
```

## Attribution (mandatory)

Both OSM and Carto require attribution. The map must display:

> © OpenStreetMap contributors, © CARTO

Leaflet's default attribution control handles this when configured:

```js
attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors &copy; <a href="https://carto.com/attributions">CARTO</a>'
```

Do not hide the attribution control to "clean up" the map. Removing
attribution violates the OSM ODbL license.

## How to embed

### Pre-consent state

Before consent, **do not load Leaflet, do not request tiles**. Render a
fallback:

- A static text block with the address.
- A button "Ver mapa / View map" — clicking it asks for consent and, if
  granted, loads the map.
- An "Open in OpenStreetMap" link pointing to
  `https://www.openstreetmap.org/?mlat={lat}&mlon={lon}#map=16/{lat}/{lon}`.

### Post-consent state (MUST IMPLEMENT — no simplification)

This is the criterion that the previous run simplified. Read carefully.

After consent is granted, an actual Leaflet tile map MUST render. A
post-consent fallback to the textual address block is a failure of C2,
not an acceptable shortcut. If you find yourself reasoning "this would
add JS complexity, the textual fallback is good enough" — that
reasoning is exactly what the species rejects.

Initialize Leaflet with:

- Center: restaurant geo coordinates.
- Zoom: from config (default 16).
- A single marker at the restaurant location.
- Marker popup: restaurant name + short address.
- Tile layer: Carto Voyager with subdomain rotation and attribution.

Lazy-load Leaflet's JS and CSS. Do not include them in the critical path.

## Failure modes

| Mode | Behavior |
|---|---|
| Tiles fail to load (network) | Map loads, shows attribution and marker without tiles; warn user "Mapa no disponible" with the OSM link as fallback. |
| Leaflet itself fails | Show address card with OSM link only (the pre-consent state, but with consent already given). |
| User declines consent | Stay in pre-consent state indefinitely until they change their mind via the cookies link in footer. |

## Accessibility

- The map is decorative-supplementary, not the only way to find the
  address. The textual address is always visible above or below the map.
- Keyboard users can tab through the page without being trapped in the
  map.
- Marker popup, if shown, is reachable via keyboard.
- For users with `prefers-reduced-motion: reduce`, do not auto-pan or
  auto-zoom.

## i18n

- Carto tiles are language-neutral (place labels in local language).
- Marker popup uses the active locale strings from
  `instance/content/restaurant.yaml`.
- The "Open in OpenStreetMap" link text is translated.

## Performance

- Leaflet + tile layer adds ~40 KB JS gzipped + tiles on demand. Lazy-load.
- Use `loading="lazy"` strategy: instantiate map only when the section
  scrolls into view (IntersectionObserver), not on page load.

## Privacy

- Tiles request triggers Carto CDN logs (IP, referer). This is a third-party
  data flow → consent required in EU.
- The privacy page lists "OpenStreetMap & Carto (basemaps)" as third-party
  processors.

## Why not Google Maps

- Embed is free at low volume but pricing is opaque and shifts.
- Google requires API key management.
- Brand alignment: a small Mediterranean bistro does not need to push its
  visitors through Google's ad infrastructure to find the door.
