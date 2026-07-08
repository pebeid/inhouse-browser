# In-House Browser — Architecture & Design Spec

A browser-only presentation platform that sits between PowerPoint and Canva. It
adds two things neither of them has: **content-driven slides that auto-reflow
into as many pages as the text needs**, and **non-linear flow control** where a
viewer's clicks route the show down different paths. Everything runs 100%
client-side, including on mobile browsers. No server at runtime. (Animations are
explicitly out of scope for v1.)

---

## 1. The three pieces

The system is deliberately split so that heavy code ships once and lightweight
content ships many times.

| Piece | What it is | How it travels | How often |
| --- | --- | --- | --- |
| **Player** (render app) | A static web app that opens a deck file and runs the show. Interprets layouts, runs the reflow engine, handles flow control and viewer clicks. | A URL or a saved offline web app (PWA / saved page). | Once per person. |
| **Editor** (authoring app) | A static web app to design templates, author content, wire up flow, and export deck files. | A URL or saved web app. | Once per author. |
| **Deck file** (`.deck`) | A single self-contained JSON document: layouts, content, flow graph, fonts, and **base64-embedded images**. Opens and runs in the Player with zero network. | Emailed / shared as a file. | Many times. |

**Why this split.** A `.deck` file is pure data. The code that knows how to
render it lives in the Player. So a recipient installs the Player once, then can
open any number of `.deck` files people email them — each file is small(ish) and
carries its own images and layout, but not a copy of the runtime.

```
  AUTHOR                          RECIPIENT
  ┌──────────┐   export   ┌──────────┐   email   ┌──────────┐   open   ┌──────────┐
  │  Editor  │ ─────────▶ │  .deck   │ ────────▶ │  .deck   │ ───────▶ │  Player  │
  │  (once)  │            │  (JSON)  │           │  (JSON)  │          │  (once)  │
  └──────────┘            └──────────┘           └──────────┘          └──────────┘
```

Both apps share one core library (`@core`) so the Editor previews exactly what
the Player will render — the reflow and layout code is identical in both.

---

## 2. Shared core library (`@core`)

The single source of truth, imported by both apps. Contains no UI chrome.

- **Schema & types** — the `.deck` data model and validation.
- **Layout engine** — turns a layout + content into positioned, sized boxes in
  the logical coordinate space.
- **Reflow / pagination engine** — measures text and splits it across slides
  (Section 5).
- **Flow runtime** — resolves "what slide comes next" given the flow graph and a
  viewer action (Section 6).
- **Renderer** — draws a resolved slide into a DOM subtree. Used live by the
  Player and for thumbnails/preview by the Editor.
- **Serializer** — read/write/validate `.deck` files, including image embedding.

---

## 3. Coordinate system & mobile strategy

Everything is authored in a **fixed logical canvas** (default `1280×720`, aspect
ratio configurable per deck). All positions and sizes are stored in logical
units, never device pixels.

At runtime the Player scales the whole canvas to fit the viewport with a single
CSS `transform: scale()` (letterboxing to preserve aspect ratio). One transform,
computed from `viewportSize / logicalSize`, applied to the slide root.

This is what makes mobile "just work": layout is resolution-independent, so a
phone renders the identical layout, merely scaled down. Text that was measured
and paginated in logical units stays paginated the same way regardless of screen
size — **critical**, because it means a deck paginates identically on the
author's laptop and the viewer's phone. No reflow surprises across devices.

- Positioning: everything absolute within the logical canvas.
- Fonts: embedded in the deck (Section 7) so text metrics are identical
  everywhere; no dependence on device-installed fonts.
- Input: click and tap are treated the same. Hotspots are sized for touch.
- No animations in v1, so no per-frame work — trivial for low-end mobile.

---

## 4. Data model (the `.deck` schema)

A `.deck` file is one JSON object. Sketch (final field names TBD during build):

```jsonc
{
  "format": "inhouse-deck",
  "version": 1,
  "meta": { "title": "...", "author": "...", "created": "...", "aspectRatio": "16:9" },

  "assets": {
    // Deduplicated, content-addressed. Referenced by id everywhere else.
    "images": {
      "img_a1b2": { "mime": "image/webp", "data": "base64…", "w": 1600, "h": 900 }
    },
    "fonts": {
      "font_serif": { "family": "Noto Serif", "weight": 400, "data": "base64woff2…" }
    }
  },

  "layouts": {
    // Reusable slide templates. A layout is a set of typed slots.
    "layout_passage": {
      "name": "Scripture passage",
      "background": { "type": "color", "value": "#111" },
      "slots": [
        { "id": "title",  "type": "text",  "rect": [80,60,1120,120],
          "style": { "font": "font_serif", "size": 48, "align": "center", "color": "#fff" } },
        { "id": "body",   "type": "text",  "rect": [120,220,1040,420], "overflow": "paginate",
          "style": { "font": "font_serif", "size": 40, "lineHeight": 1.4, "color": "#eee" } },
        { "id": "art",    "type": "image", "rect": [0,0,1280,720], "fit": "cover", "z": -1 }
      ]
    }
  },

  "nodes": {
    // The building blocks of the show. Two kinds:

    // (a) Hardcoded slide — fixed content, authored by hand.
    "node_welcome": {
      "kind": "slide",
      "layout": "layout_title",
      "content": { "title": "Sunday Service", "art": "img_a1b2" },
      "flow": { "onNext": "node_menu" }
    },

    // (b) Template/content node — pours content into a paginating layout.
    //     Expands to 1..N slides at runtime via the reflow engine.
    "node_psalm23": {
      "kind": "template",
      "layout": "layout_passage",
      "content": {
        "title": "Psalm 23",
        "body": "The Lord is my shepherd; I shall not want… (long text)"
      },
      "flow": { "onNext": "node_menu" }   // applies after the LAST auto-page
    }
  },

  "flow": {
    "start": "node_welcome",
    // Branching lives here (Section 6). Buttons/hotspots reference targets.
    "routes": {
      "node_menu": {
        "hotspots": [
          { "rect": [200,300,880,120], "label": "Readings", "target": "node_psalm23" },
          { "rect": [200,440,880,120], "label": "Sermon",   "target": "node_sermon" }
        ]
      }
    }
  }
}
```

Key modeling decisions:

- **Assets are embedded and deduped.** Images/fonts stored once under `assets`,
  referenced by id. Base64 as you chose. Images are downscaled + re-encoded to
  WebP on import to keep files email-friendly (a full-res photo becomes tens of
  KB, not several MB).
- **Layout ≠ Node.** A *layout* is a reusable template (slots + styling). A
  *node* binds content to a layout. Change a layout once, every node using it
  updates.
- **A node is not necessarily one slide.** Hardcoded nodes are exactly one
  slide. Template nodes expand to however many the text requires. The rest of the
  deck references the *node*, not the individual auto-generated pages, so
  pagination never breaks the flow wiring.

---

## 5. The reflow / auto-pagination engine

The headline feature. Design a slot as `overflow: "paginate"`, pour in a long
passage, and the node expands to as many slides as needed for the chosen font
and size.

**Algorithm (measure-and-break):**

1. The paginating slot has a fixed rect (width, height), font, size, line
   height — all in logical units.
2. Render candidate text into an **offscreen measuring element** styled with the
   exact same font/size/width, using the embedded font so metrics match the
   Player precisely.
3. Add content unit by unit (word, or verse for scripture) until the rendered
   height would exceed the slot height. That's page 1. Start page 2 from the
   overflow. Repeat until content is exhausted.
4. Each page becomes one generated slide, all sharing the layout; only the
   paginating slot's text differs. Non-paginating slots (title, background
   image) repeat on every page (configurable: e.g. title only on first page).

**Why offscreen DOM measurement.** Browsers already do professional line-breaking
and shaping. We measure real rendered height rather than estimating from
character counts — accurate across scripts and fonts, and identical in Editor and
Player because both use `@core` with the same embedded font.

**Determinism.** Because logical units + embedded fonts are fixed, pagination is
computed once and is identical on every device. We can pre-compute page counts at
export time and store them, or compute lazily on open — either way the result is
stable.

**Nice-to-haves (post-v1):** keep-with-next (don't orphan a heading), break only
at verse boundaries for scripture, hyphenation toggle, "balance last page."

---

## 6. Flow control (non-linear navigation)

The show is a **directed graph of nodes**, not a linear array.

- **Default edge:** every node has an `onNext` target. Tap/click/→ advances
  along it. This alone gives you a normal linear deck.
- **Branches:** a node can define **hotspots** — touch-friendly regions with a
  label and a `target` node. Tapping one routes there. This is your "flows down
  different routes depending on what the user clicks."
- **Template node internals:** a template node that expands to N pages behaves as
  a linear sub-sequence internally (page 1→2→…→N); its `onNext`/branches apply
  after the last page. The graph sees the node as a single unit.
- **Back:** the runtime keeps a navigation history stack so "back" returns along
  the actual path taken, not graph order.
- **Optional later:** conditional edges (variables/state), "return to caller"
  (menu → item → back to menu automatically), loops.

Runtime state the Player holds: `currentNodeId`, `currentPageIndex` (within a
template node's expansion), and a `history[]` stack. That's the whole engine.

```
        ┌── Readings ──▶ [ Psalm 23 : pages 1..N ] ──┐
 menu ──┤                                             ├──▶ closing
        └── Sermon   ──▶ [ Sermon : pages 1..M ] ─────┘
```

---

## 7. Fonts & offline guarantee

Because pagination depends on exact text metrics, **fonts are embedded** (woff2,
base64, under `assets.fonts`) and loaded via `FontFace` before first render. This
guarantees:

- Identical line-breaking/pagination on every device.
- No dependency on what fonts the viewer has installed.
- True offline: open the `.deck` on a plane, on a phone, with no network, and it
  renders pixel-consistently.

Trade-off: embedding a font adds ~tens–hundreds of KB. Mitigation: subset fonts
to the glyphs actually used at export time, and dedupe.

---

## 8. Technology choices (proposed)

- **Language:** TypeScript throughout.
- **Rendering:** DOM + CSS in the logical canvas, scaled by one transform.
  (DOM over `<canvas>` because we get the browser's text layout engine for free —
  essential for the reflow engine — and crisp text at any scale.)
- **UI framework:** lightweight (Preact/Svelte/vanilla) — the Player especially
  should be tiny and fast on mobile. Editor can be heavier.
- **Packaging:**
  - Player and Editor build to static assets; deployable to any static host or
    saved as an offline PWA.
  - `.deck` files are the interchange format — emailed, opened via file picker or
    OS "open with," or fetched by URL.
- **Build:** a small monorepo — `packages/core`, `apps/player`, `apps/editor`.
- **No backend.** Optional convenience hosting later, never required.

---

## 9. Proposed repository layout

```
inhouse-browser/
├── docs/
│   └── ARCHITECTURE.md          ← this file
├── packages/
│   └── core/                    ← @core: schema, layout, reflow, flow, renderer, serializer
├── apps/
│   ├── player/                  ← the render app (ships once)
│   └── editor/                  ← the authoring app (ships once)
└── examples/
    └── sunday-service.deck      ← sample content file
```

---

## 10. Suggested build order (milestones)

1. **`@core` schema + renderer** — define the `.deck` model; render a single
   hardcoded slide in the logical canvas with viewport scaling. *Proves the
   coordinate system and mobile scaling.*
2. **Player MVP** — open a `.deck`, render hardcoded nodes, linear `onNext`
   navigation, tap/click/keyboard. *Proves the "email a file, open in Player"
   loop.*
3. **Reflow engine** — paginating text slot; a template node expands to N
   slides. *Proves the headline auto-duplication feature.*
4. **Flow control** — hotspots and branching; history/back. *Proves non-linear
   routing.*
5. **Asset embedding** — base64 image import with downscale/WebP; font
   embedding + subsetting. *Proves self-contained, offline, email-friendly
   files.*
6. **Editor MVP** — build layouts, bind content, wire flow, live preview via
   `@core`, export `.deck`. *Closes the loop.*

Each milestone is independently demoable in a browser.

---

## 11. Open questions / decisions still to make

- **Aspect ratio:** fixed 16:9, or author-selectable per deck (and how the
  Player letterboxes on odd phone ratios)?
- **Pagination granularity for scripture:** break at words, or keep whole verses
  together and show verse numbers?
- **Editor hosting vs. Player hosting:** same origin or separate? Affects how a
  recipient "installs once."
- **`.deck` size ceiling for email:** target a soft cap (e.g. keep typical decks
  under ~5–10 MB) — drives how aggressively we downscale images.
- **Deck integrity:** do we need versioning/migration when the schema evolves so
  old `.deck` files keep opening in newer Players? (Recommend: yes, `version`
  field already reserved.)
```
