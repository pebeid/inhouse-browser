# In-House Browser — Architecture & Design Spec

A browser-only presentation platform that sits between PowerPoint and Canva. It
adds two things neither of them has: **content-driven slides that auto-reflow
into as many pages as the text needs**, and **non-linear flow control** where a
viewer's clicks route the show down different paths. Everything runs 100%
client-side, including on mobile browsers. No server at runtime. (Animations are
explicitly out of scope for v1.)

---

## 1. Two pieces: one app, one file

There is a **single unified app** with two modes, and the **`.deck` file** it
reads and writes. The app ships once per person; the files travel many times.

| Piece | What it is | How it travels | How often |
| --- | --- | --- | --- |
| **The app** | One static web app with two modes: **Present** (open a deck and run the show — reflow, flow control, viewer clicks) and **Edit** (design layouts, author content, wire flow, export). Same renderer drives both. | A URL or a saved offline web app (PWA). | Once per person. |
| **Deck file** (`.deck`) | A single self-contained JSON document: layouts, content, flow graph, fonts, and **base64-embedded images**. Opens, runs, *and* edits in the app with zero network. | Emailed / shared as a file. | Many times. |

**Why unify.** Editor and Player were previously split so the runtime could ship
separately from content. But the runtime is *already* shipped once and content
already travels as a separate `.deck` file — the split bought nothing and cost a
duplicated renderer. Unifying means:

- **Preview is the show.** Edit mode renders through the exact same code path as
  Present mode, so what you author is pixel-for-pixel what viewers see. No "it
  looked different in the player" class of bug.
- **One thing to install.** A recipient installs the app once and can both *view*
  decks people email them and *edit/author* their own. Distribution is one URL /
  one PWA.
- **No duplicated code.** The reflow, layout, and flow engines exist once and are
  exercised by both modes.

The app opens in **Present mode by default** when handed a `.deck` (so a recipient
who just wants to watch isn't dropped into an editor), with a control to switch to
**Edit mode**. A deck may be flagged **view-only** to hide editing for a given
file (Section 4).

```
  ┌──────────────────────────┐   export   ┌──────────┐   email   ┌──────────┐   open   ┌──────────────────────────┐
  │   The app  ·  EDIT mode   │ ─────────▶ │  .deck   │ ────────▶ │  .deck   │ ───────▶ │  The app  · PRESENT mode  │
  │      (installed once)     │            │  (JSON)  │           │  (JSON)  │          │      (installed once)     │
  └──────────────────────────┘            └──────────┘           └──────────┘          └──────────────────────────┘
        ▲  same renderer, same @core, one codebase — Edit and Present are two modes of one app  ▲
```

---

## 2. Core library (`@core`)

The single source of truth — the rendering/logic layer beneath the app's UI.
Both modes call into it; it contains no UI chrome, so Present and Edit cannot
drift apart.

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

Everything is authored in a **logical canvas** whose aspect ratio has a
**per-deck default set at design time** (`meta.aspectRatio`, default `16:9` →
`1280×720`). All positions and sizes are stored in logical units, never device
pixels.

At runtime the app scales the whole canvas to fit the viewport with a single
CSS `transform: scale()` (letterboxing to preserve aspect ratio). One transform,
computed from `viewportSize / logicalSize`, applied to the slide root.

**Playback aspect override.** In Present mode the viewer may switch the aspect
ratio away from the deck's default (e.g. show a 16:9 deck at 4:3). This changes
the *logical canvas dimensions*, not just the letterboxing — so the layout is
re-solved and paginating text is recomputed for the new box sizes (Section 5).
Because layout + reflow are pure functions of the canvas size and are fast, this
is a cheap live recompute. Slots are absolutely positioned, so v1 simply
rescales/letterboxes into the new ratio; smarter cross-ratio slot anchoring is a
post-v1 refinement.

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
  "meta": { "title": "...", "author": "...", "created": "...",
            "aspectRatio": "16:9",  // design-time DEFAULT; viewer may override at playback
            "viewOnly": false },    // viewOnly hides Edit mode for this file (courtesy lock)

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
  referenced by id. Base64 as you chose. Images are re-encoded to **WebP and
  downscaled to a max dimension** on import to keep files reasonable (a full-res
  photo becomes tens of KB, not several MB). No hard size cap is enforced.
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
3. Add content **word by word** until the rendered height would exceed the slot
   height. That's page 1. Start page 2 from the overflow. Repeat until content is
   exhausted. (v1 breaks at word boundaries only; it does not try to keep verses
   or paragraphs intact — see nice-to-haves below.)
4. Each page becomes one generated slide, all sharing the layout; only the
   paginating slot's text differs. Non-paginating slots (title, background
   image) repeat on every page (configurable: e.g. title only on first page).

**Why offscreen DOM measurement.** Browsers already do professional line-breaking
and shaping. We measure real rendered height rather than estimating from
character counts — accurate across scripts and fonts, and identical in Editor and
Player because both use `@core` with the same embedded font.

**Determinism (per canvas size).** For a *given* logical canvas size + embedded
font, pagination is deterministic and identical on every device. It is therefore
recomputed whenever the canvas size changes — notably when the viewer overrides
the aspect ratio at playback (Section 3). Because it's fast, computing lazily on
open (and on aspect change) is fine; page counts can also be cached for the
default ratio. **Pagination is not permanently baked into the file**, precisely
because playback can change the box dimensions.

**Nice-to-haves (post-v1):** verse-aware breaking (don't split a verse) with
optional verse numbers, keep-with-next (don't orphan a heading), hyphenation
toggle, "balance last page."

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
- **UI framework:** lightweight (Preact/Svelte/vanilla). Present mode must stay
  tiny and fast on mobile; Edit-mode UI is loaded lazily (code-split) so a viewer
  who never edits doesn't pay for the authoring UI on first paint.
- **Packaging:**
  - One app builds to static assets; deployable to any static host or saved as an
    offline PWA. Edit-mode chrome is a lazily loaded chunk.
  - `.deck` files are the interchange format — emailed, opened via file picker or
    OS "open with," or fetched by URL. Opens in Present mode by default.
- **Build:** a small monorepo — `packages/core` (engine) and `apps/app` (the
  single unified app).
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
│   └── app/                     ← the single unified app (Present + Edit modes; ships once)
└── examples/
    └── sunday-service.deck      ← sample content file
```

---

## 10. Suggested build order (milestones)

1. **`@core` schema + renderer** — define the `.deck` model; render a single
   hardcoded slide in the logical canvas with viewport scaling. *Proves the
   coordinate system and mobile scaling.*
2. **Present mode MVP** — open a `.deck`, render hardcoded nodes, linear `onNext`
   navigation, tap/click/keyboard. *Proves the "email a file, open and watch"
   loop.*
3. **Reflow engine** — paginating text slot; a template node expands to N
   slides. *Proves the headline auto-duplication feature.*
4. **Flow control** — hotspots and branching; history/back. *Proves non-linear
   routing.*
5. **Asset embedding** — base64 image import with downscale/WebP; font
   embedding + subsetting. *Proves self-contained, offline, email-friendly
   files.*
6. **Edit mode MVP** — build layouts, bind content, wire flow, live preview
   (which is literally Present mode via `@core`), export `.deck`; mode toggle.
   *Closes the loop within the one app.*

Each milestone is independently demoable in a browser.

---

## 11. Decisions (resolved)

- **Aspect ratio — design default, overridable at playback.** The author sets a
  **default aspect ratio** per deck in Edit mode (`meta.aspectRatio`). In Present
  mode the viewer can **override** it (e.g. present a 16:9-designed deck on a 4:3
  projector). Overriding changes the logical canvas dimensions, so the renderer
  recomputes layout and re-paginates for the new size (see Section 3 and the
  reflow coupling in Section 5). *Implication to handle:* slots are absolutely
  positioned, so a layout designed for one ratio won't automatically look ideal
  at another — v1 scales/letterboxes gracefully; slot anchoring rules for
  cross-ratio layouts are a post-v1 refinement.
- **Pagination — plain word-level breaks.** The reflow engine fills each box and
  breaks at **word boundaries**, ignoring verse/paragraph structure. Simple and
  works for any prose. (Verse-aware "don't split a verse" breaking and verse
  numbering are noted as post-v1 nice-to-haves in Section 5, not v1.)
- **File size — no hard cap, compress sensibly.** On import, images are converted
  to **WebP and downscaled to a max dimension**, but we don't chase a byte target.
  Keeps files reasonable for email without a rigid ceiling. (A soft warning when a
  deck gets very large is an easy later add.)
- **View-only enforcement — courtesy lock (v1).** `meta.viewOnly` hides Edit mode
  but, since everything is client-side, it is a courtesy lock, not DRM. Accepted
  for v1.
- **Schema versioning — yes.** The `version` field is authoritative; newer app
  builds migrate older `.deck` files on open so decks keep working as the schema
  evolves.
```
