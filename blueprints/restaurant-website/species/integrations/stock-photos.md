# Integration: Stock photos (Pixabay)

For v1 the restaurant is fictional, so there are no real photographs.
Visual material comes from Pixabay (free, CC-zero-equivalent license) with
explicit selection criteria and a manifest that records every choice for
auditability.

## Capability satisfied

C12 (Gallery) and supports C1 (Identity recognition) and C11 (Story).

## Provider: Pixabay

- Vendor site: https://pixabay.com
- API: https://pixabay.com/api/docs/
- License: Pixabay Content License (very permissive; no attribution
  legally required, but we attribute anyway in the manifest as good
  practice).
- API key required (free tier: 100 req/min, 20k req/month — more than
  enough for our volume).

API key is provided via environment variable `PIXABAY_API_KEY`. It is NOT
checked into the repo.

## Operating model

The agent does NOT call the Pixabay API at site-render time. Instead:

1. **First run (cold):** the agent identifies the slots that need images
   (hero, story, menu category illustrations, etc.), composes search
   queries grounded in `instance/brand.md` and `instance/content/`, calls
   the Pixabay API, downloads selected images to
   `instance/.generated/gallery/`, and writes
   `instance/.generated/gallery/manifest.yaml`.
2. **Subsequent runs (warm):** the agent reads the existing manifest,
   reuses the cached images, and only fetches new ones for slots not
   present in the manifest.
3. **Forced refresh:** the operator deletes the gallery folder; treated
   as cold.

Built site references the cached files via local paths — no runtime
Pixabay calls from the browser.

## Search query construction

The agent must derive queries from the brand description, NOT from
generic restaurant vocabulary. The whole point is coherence with Mòs's
identity, not "stock photo of a restaurant".

For each slot, compose 2-4 candidate queries, each combining:

- A descriptor from `instance/brand.md` (e.g. "candlelight", "wooden
  table", "ceramic bowl").
- A subject grounded in the slot (e.g. "interior", "rice dish", "olive
  oil").
- An aesthetic constraint (e.g. "warm tone", "low light", "natural
  light", "intimate", "rustic").

Avoid queries like "elegant restaurant", "fine dining", "luxury",
"gourmet" — these return generic stock that violates the brand.

## Selection criteria (in order of priority)

For each slot, score returned candidates and pick the highest:

1. **Coherence with `brand.md`.** Read the brand description; reject
   images that contradict it (a bright fluorescent kitchen rejected for
   a "penumbra cálida" brand, even if it is a beautiful photo).
2. **Coherence with the existing gallery.** All chosen images should feel
   like they could be from the same restaurant on the same evening. If
   the hero is warm tungsten, do not pick cold daylight food shots.
3. **Resolution.** Prefer ≥ 2000px on the long side for hero images,
   ≥ 1200px for secondary.
4. **Composition.** Avoid centered subjects with copy space at the edges
   if the slot will have text overlay; prefer images with natural
   negative space where the design will land.
5. **Cliche avoidance.** No "chef in white toque", no "wine glass clink",
   no "perfectly arranged plate from above with herbs sprinkled". These
   are stock cliches that read as fake.

If after 3 query iterations no acceptable image is found for a slot, the
agent records the failure in `dna-gaps.md` ("Pixabay failed to provide a
coherent image for slot X; the brand vocabulary may be too specific —
suggest sourcing real photography or relaxing slot Y") and uses a
brand-coherent placeholder per the rules below.

## Placeholder art direction (when API key absent or selection fails)

For v1 with a fictional restaurant, real photography may be impractical.
Placeholders are an acceptable production path **if and only if they
follow this art direction**:

- **Format:** abstract, low-information compositions — no faces, no
  recognizable objects, no text. The placeholder must read as
  "atmospheric texture", not as "missing content".
- **Color:** derived directly from `instance/.generated/brand.tokens.yaml`
  (surface, primary, accent). Solid blocks of `surface.base` are
  acceptable but boring; a gentle warm gradient or noise texture in
  brand colors is preferred.
- **Tone:** must read coherent with the brand description in
  `instance/brand.md`. For a "penumbra cálida" brand, placeholders
  lean dark amber and brown. For a bright Mediterranean café brand,
  they would lean cream and terracotta. Read brand.md before generating.
- **Variation across slots:** the hero placeholder, story placeholder
  and menu placeholder should not be identical. Vary tone, texture, or
  composition slightly so the gallery does not feel like one repeated
  block.
- **Honesty:** every placeholder is marked `placeholder: true` in
  `manifest.yaml` with a one-line note explaining why (no API key, no
  match found, etc.).
- **Footer credit:** if all gallery images are placeholders, the
  `/credits` page (or footer link) states "Imágenes de marcador
  generadas para esta versión / Placeholder imagery generated for this
  version" instead of fake attribution.

A site shipped with placeholders is a legitimate v1; a site shipped with
gray boxes is not. The difference is brand coherence under absence of
real photography.

## Manifest format

`instance/.generated/gallery/manifest.yaml`:

```yaml
version: 1
generated_at: <iso8601>
generated_by:
  agent: <string>
  model: <string>
slots:
  hero-home:
    file: hero-home.webp
    source: pixabay
    pixabay_id: 1234567
    pixabay_url: https://pixabay.com/photos/.../1234567/
    photographer: <string>
    photographer_url: <string>
    license: pixabay-content-license
    queries_tried:
      - "candlelight bistro interior wooden tables"
      - "warm low light intimate restaurant"
    chosen_query: "warm low light intimate restaurant"
    score_reasoning: "Tungsten warmth matches brand; wooden tables visible; low light avoids commercial sheen."
    sha256: <hash>
    width: 2400
    height: 1600
    format: webp
    placeholder: false
  story-sourcing:
    ...
```

The manifest is the canonical record. The website uses the `file` field
to reference images via local paths (e.g.
`/gallery/hero-home.webp`).

## Image processing

After download:

- Convert to WebP (and optionally AVIF) with quality ~80.
- Generate responsive variants: 800w, 1200w, 1800w, 2400w.
- Store dimensions in the manifest for `<img width height>` to prevent CLS.
- Strip EXIF (privacy + size).

## Slots needed for v1 (minimum)

- `hero-home`: home page hero, 16:9 or 21:9, atmospheric.
- `hero-menu`: menu page hero, 16:9, food-leaning but not a single dish.
- `hero-about`: story page hero, 4:3 or 16:9, can be the space or
  ingredients sourcing.
- `story-1`, `story-2`: 2-3 supporting images on the story page.
- One representative image per menu category (optional in v1; allowed to
  skip with note in `dna-gaps.md`).

## License compliance

- Pixabay Content License does not require attribution but DOES prohibit:
  - Suggesting endorsement by recognizable people/brands.
  - Selling unaltered copies.
  - Use in defamatory contexts.
- We attribute in the manifest for transparency and to make later
  replacement traceable.
- The privacy/legal page does NOT need to mention Pixabay, but the
  `/credits` page (or footer "Image credits" link) lists images and
  photographers as a courtesy.

## Quality acceptance for the gallery as a whole

When the agent finishes selecting all images, it performs a final
coherence check:

> "Imagine these images displayed together on a single mood board. Do
> they feel like one restaurant on one evening, or like a stock photo
> sampler? If the latter, swap the worst-fitting image and re-check."

This self-check is documented in the regeneration report as
`gallery_coherence_check` with the agent's reasoning.

## Why not generate images with diffusion models

- Output quality for "restaurant interior with wooden tables and warm
  light" via current open models is inconsistent and often introduces
  weird artifacts (wrong number of fingers, impossible architecture).
- Pixabay images depict real spaces, which is the point: regeneration
  should produce a believable restaurant, not an AI-rendered fantasy.
- Considered for v3+ once gen-image quality is more reliable for
  hospitality contexts.
