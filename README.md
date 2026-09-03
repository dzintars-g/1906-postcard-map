# Postcard Vantage Map — Workflow Notes

## Uploading new cards
Name each image file: `NN_sectioncode.jpg` (an optional descriptive word after
the code is fine, e.g. `07_fire_nobhill.jpg` — only the number and the code
before the first underscore matter).

- **NN** — the card's position *within its own chapter* (01, 02, 03…). This
  number restarts at 01 for each chapter — there's a "01" in every section,
  and that's expected. It becomes the number shown inside that card's dot on
  the map and in the Exhibit Sequence strip.
- **sectioncode** — one of six fixed codes, which also sets the pin/cone color
  *and* determines where the card falls in the overall Exhibit Sequence.
  Cards are always ordered chapter-by-chapter in this fixed sequence, then by
  NN within each chapter — regardless of the order you upload them in:

| Code       | Chapter title              |
|------------|-----------------------------|
| `quake`    | The Shaking                 |
| `fire`     | Fire in the Streets          |
| `toll`     | Lives Upended                |
| `ruins`    | A City in Ruins              |
| `abroad`   | Word Reaches the World       |
| `rebuild`  | San Francisco Rises          |

### Including the back of the card
Front-side is required; back-side scans are optional and use the same
`NN_sectioncode` prefix so they pair up automatically:

| Filename pattern              | What happens with it |
|--------------------------------|-----------------------|
| `NN_sectioncode.jpg`            | Front — required, appears on map/timeline |
| `NN_sectioncode_back.jpg`       | Back — read for deltiological detail (postmark, printer's imprint, back style, series number) but **not** published to the site |
| `NN_sectioncode_back-pub.jpg`   | Back — read for the same detail **and** shown to mobile viewers via a "see reverse" toggle in the popup |

Only append `-pub` for the cards you've decided should show their reverse
side publicly. No need to flag it separately in chat — the filename handles
it, and only those cards get a "see reverse" toggle in the popup.

## Where things live
```
site/
├── index.html          ← the page itself, no need to touch this
├── data.json            ← one entry per card — this is what you edit/grow
├── data.example.json    ← reference only, shows every field, not read by the page
└── images/
    ├── map.jpg
    └── 01_quake.jpg, 02_quake.jpg, 01_toll.jpg, ...
```

## Adding a card
1. Drop the image in `/images` using the filename convention above.
2. Copy a block from `data.example.json` into `data.json`, fill in the real
   values, and remove the "Example:" text. Note that `id` only needs to be
   unique *within its section* — "01" already exists in several chapters,
   and that's fine, since the page tracks each card by section + id together.
3. Commit both changes on GitHub — no code changes needed.

There's no manual ordering field to maintain — the page always sorts cards
by chapter first (in the fixed sequence above), then by `id` within that
chapter. Inserting a new "fire" card, for instance, will automatically slot
in between "quake" and "toll" on its own.

Cards with no real depicted scene (a comic illustration, or a plain letter
with no photograph) should have `"pin": null` — they'll still appear in the
Exhibit Sequence timeline, just without a map marker.

## Word document (exhibit review copy)
Alongside `data.json`, each batch of cards also gets a Word doc for review,
one entry per card:
- English-only translation of the handwritten message (ready to copy/paste)
- Language of the original message
- Printer/publisher, if printed on the card
- Printing method (e.g. real photo postcard, halftone, collotype,
  chromolithograph) — a visual best-read, flagged if ambiguous
- Any other deltiological detail available from the image side (series
  number, back style if visible, notable rarity/publisher history)
- Illegible words or uncertain translations flagged explicitly rather than
  guessed silently

Front-side only — postal side (stamps, postmarks, addresses) stays out of
scope for both the map and the document.
