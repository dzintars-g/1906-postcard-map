# Postcard Vantage Map — Workflow Notes

## Uploading new cards
Name each image file: `NN_sectioncode.jpg` (an optional descriptive word after
the code is fine, e.g. `07_fire_nobhill.jpg` — only the number and the code
before the first underscore matter).

- **NN** — two-digit exhibit sequence number (01, 02, 03…). This becomes the
  pin number on the map *and* its position in the "Exhibit Sequence" strip.
  Number straight through across all sections in the order you want the
  story to read.
- **sectioncode** — one of six fixed codes, which also sets the pin/cone color:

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
    └── 01_quake.jpg, 02_quake.jpg, ...
```

## Adding a card
1. Drop the image in `/images` using the filename convention above.
2. Copy the block from `data.example.json` into `data.json`, fill in the
   real values, and remove the "Example:" text.
3. Commit both changes on GitHub — no code changes needed.

If a card's story position should differ from its exhibit number, just say
so — `order` in the data file can be changed independently of the `id`/pin
number.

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
