# Design review — holes in ARCHITECTURE.md

Review of `docs/ARCHITECTURE.md` before code exists. Ordered by cost-of-being-wrong,
not by how obviously wrong it is. Everything here is either (a) a load-bearing claim
that doesn't hold as written, (b) a format/schema decision that gets expensive to
change after decks are in the wild, or (c) something genuinely missing that is cheap
now and painful later.

This document does **not** amend ARCHITECTURE.md. It's a list of things to resolve
and fold in.

---

## Tier 1 — claims the architecture rests on that don't hold

### 1. Pagination is not deterministic across browsers, and embedded fonts don't make it so

§3, §5 and §11 all lean on: *fixed logical canvas + embedded fonts ⇒ identical
pagination on every device*. The premise is right that those are **necessary**; the
error is treating them as **sufficient**. The same font at the same size in the same
box does not produce the same line breaks in Chrome, Safari and Firefox:

- **Line-breaking implementations differ.** Break opportunities around punctuation,
  slashes, em dashes, non-breaking spaces, and CJK/Thai segmentation are engine
  behaviour, not font behaviour. WebKit and Blink genuinely disagree on some of these.
- **Advance-width accumulation and rounding differ.** Sub-pixel text measurement is
  rounded differently per engine, so a line that fits at 1040 logical px in one
  engine wraps in another. You need ~one word of slack per line for this to matter,
  and over a 400px-tall box it compounds into a different page count.
- **`text-wrap` defaults are moving.** `pretty` / `balance` are shipping at different
  times with different heuristics. A browser update can silently re-paginate every
  deck in existence.
- **Font fallback re-enters through the subset.** §7 subsets fonts to glyphs used at
  export. Any glyph outside the subset — a curly quote pasted from Word, an em dash,
  a Greek or Hebrew word in a scripture deck, an emoji — falls back to a *device*
  font. Now widths are device-dependent, which is precisely the thing the whole design
  was built to prevent, and it fails silently rather than loudly.

**Consequence:** the deck looks different on the author's laptop and the viewer's
phone in the exact scenario §3 calls "critical". Worse, it's intermittent and
un-debuggable from a bug report.

**Fix, and it needs deciding now because it's a file-format change.** §5 says page
counts "can be computed lazily on open, or the page counts pre-computed and cached in
the file; either way the result is stable." It is not either way. Only one of those is
stable:

- Compute breaks **at export time in Edit mode** and store the actual break points
  (word/character offsets per page) in the `.deck`, not just the count.
- Present mode **never measures text**. It renders stored breaks. Measurement becomes
  an Edit-mode-only capability, which also shrinks the Present bundle.
- Add a render-time **overflow guard**: if a stored page overflows its box on this
  device (because of a fallback or a rounding delta), clip or shrink-to-fit that page.
  Never re-break. Wrong-by-a-few-pixels is recoverable; different-page-count is not.
- Set `font-synthesis: none` (a synthesized bold has different metrics than a real
  one), `text-size-adjust: none`, and pin `text-wrap` explicitly rather than
  inheriting a default that will change.
- Have the validator **fail the export** when text contains glyphs missing from the
  embedded subset, and say which character. This is the single highest-value
  validation rule in the product.

### 2. Base64-in-JSON is a memory cliff on exactly the target device

§4 embeds images and fonts as base64 inside one JSON document. The tax is worse than
the familiar +33%:

- Base64 inflation, then JSON string escaping on top.
- To open the file you hold the **whole thing as a JS string**, then `JSON.parse`
  produces a second full copy as parsed strings, then each image is base64-decoded to
  bytes, then decoded to a bitmap. Peak resident memory is a multiple of file size,
  and it's all live at once because parse is atomic.
- A deck with 30 photos is not exotic for this use case. At ~25–30 MB on disk you are
  in the range where mobile Safari discards the tab. The failure mode is "I emailed
  Mum the deck and it won't open on her iPhone" — a crash, with no diagnostic.

There's no streaming escape hatch: you cannot parse half a JSON document, and you
cannot lazily decode an image you have already materialized as a base64 string in
memory.

**Fix — decide the container now, not at milestone 5.** Make `.deck` a **zip**
containing `deck.json` plus binary `assets/`. It is still one self-contained file,
still emailable, still zero-network, still offline. What it buys:

- No base64 tax and no double-copy; deflate also compresses the JSON text itself,
  which is large for sermon-length content.
- Assets are read **on demand** and handed straight to `URL.createObjectURL` — decode
  the images for the current slide, not all 30 on open.
- ~8 KB of inflate code (fflate) is the entire dependency cost.
- It's what PPTX, ODP and EPUB all do, for this reason.

The cost is that the file stops being human-readable/diffable. That's worth naming as
a real loss, but a debug "export as raw JSON" affordance recovers it for development.

If base64-JSON stays, the mitigations are mandatory rather than optional: lazy image
decode, `URL.revokeObjectURL` on slide exit, a decoded-pixel budget, and a size
warning at export tuned to mobile memory rather than to email limits.

### 3. The file cannot reliably get from an email into the app on a phone

§1 and §8 treat "emailed / shared as a file" as the distribution model. This is the
least-examined assumption in the document, and it's load-bearing.

- **A custom `.deck` extension is hostile to mail.** Corporate gateways and consumer
  providers routinely quarantine or strip unknown attachment types. Renaming to
  `.json` or `.zip` trades one filter problem for another.
- **iOS has no PWA file-handling.** The `file_handlers` manifest entry is Chromium-
  desktop only. On iPhone there is no way to make a home-screen web app the handler
  for an attachment. The recipient taps the attachment and nothing useful happens.
  Web Share Target is Android/Chromium only too.
- So the honest iOS flow is: save attachment to Files → open the app → file picker →
  navigate to it. That's four steps and a concept ("Files") that a lot of the intended
  audience does not have.

**This is a product-shaping constraint, not a detail.** It deserves an explicit
section. Options, roughly in order of realism:

- Design the **file-picker path as the primary flow** on mobile and make it good
  (big "Open a deck" target, recent decks in IndexedDB, drag-and-drop on desktop).
- Register `file_handlers` + Web Share Target where they exist, as a nice-to-have on
  top rather than as the plan.
- Accept an **optional URL-hosted deck** (a static link to a `.deck` the app fetches
  once and caches). This does not violate "no server at runtime" — it's the same
  static host the app itself ships from, and the deck is cached offline after first
  open. It sidesteps every mail-gateway and file-association problem, and it is
  probably how most decks will actually be shared once people hit the friction.
  Keeping the file path as the guaranteed-offline fallback preserves the invariant.

---

## Tier 2 — schema decisions that get expensive after decks exist in the wild

### 4. The text content model can't express a paragraph

`content.body` is a plain string, and §5 says pagination "ignores verse/paragraph
structure". But there is no way to *express* paragraph structure in the first place.
For the stated use case — scripture passages and sermons — that means no paragraph
breaks, no emphasis, no verse numbers, no stanza structure. Paste from Word and you
get one undifferentiated wall of text.

`\n` handling is also unspecified, which means it will be decided accidentally by
whatever the renderer does with `white-space`.

Retrofitting rich text into the reflow engine later is a rewrite of the engine, not an
extension: break opportunities, per-run measurement, and split-across-page semantics
for an inline run are all different problems from splitting a flat string.

**Decide now, even if the decision is "plain text".** A defensible v1: plain text
where `\n\n` is a paragraph and `\n` is a line break, stored as a `string[]` of
paragraphs rather than one string. That alone makes "don't split a paragraph across
pages" and post-v1 verse-awareness reachable without a schema migration, and it costs
nothing today.

### 5. Flow data lives in two places keyed by the same id

`nodes[id].flow.onNext` and `flow.routes[id].hotspots` describe the same edge set for
the same node from two different parts of the document. They will drift; every editor
operation (delete node, duplicate node, rename id) has to touch both; and validation
has to reconcile them.

Put both under the node (`node.flow = { onNext, hotspots }`) and keep top-level `flow`
for graph-global data only (`start`). One-line change now, a migration later.

Related and unspecified: for a **template** node, hotspots are node-scoped, so they'd
presumably render on all N pages. That's very likely not what an author means. Either
say so explicitly or scope hotspots to a page index.

### 6. `nodes` is an unordered object, and Edit mode needs an order

An object gives you no slide order. The editor's central UI is a thumbnail rail, which
requires one. Relying on JSON key insertion order is fragile and semantically wrong,
and it breaks the moment anything round-trips the document through a tool that
reorders keys.

Use an array of nodes with an `id` field, or keep the map and add an explicit
`order: [nodeId, ...]`. Array is simpler; the map's only advantage is O(1) lookup,
which you can build at load.

### 7. Template pages have no stable address

§4 says the rest of the deck references the node, never the generated pages — right
call for flow wiring, and it's the reason pagination doesn't break the graph. But it
also means nothing can address "page 7 of the sermon": no deep link, no resume, no
jump-to-slide, no bookmark, no presenter-view slide list. And page indices shift
whenever the text is edited.

Not necessarily a v1 feature, but note the constraint explicitly so it isn't
discovered while building presenter view. A stable-ish addressing scheme
(`nodeId#pageIndex`, invalidated on re-pagination) is enough.

### 8. Version compatibility is specified in the wrong direction

§11: "newer app builds migrate older `.deck` files on open." That's the easy case, and
it's not the case this distribution model produces.

The app ships **once per person** and then sits in a service worker cache. Deck files
travel constantly and are produced by whoever has the newest build. So the common
mismatch is **old app, new deck** — and the spec has no answer for it. The old app
either fails opaquely or, worse, renders the deck wrong by ignoring fields it doesn't
know.

Needs:
- A `minReader` / capability field in the deck, so an old app can say *"this deck needs
  a newer version of the app"* instead of mis-rendering it.
- A stated rule for unknown fields (ignore vs. refuse) per field class.
- A **service-worker update strategy**, so "installed once" doesn't mean "frozen at
  the build they first opened". Without this, `version` migration is theatre — the
  population of readers never advances.

---

## Tier 3 — overlooked, cheap now, painful later

### 9. The pagination algorithm as written is O(words) forced layouts

§5 step 3: add words one at a time until height is exceeded. Each iteration is a DOM
write followed by a height read, i.e. a forced synchronous layout. A 5,000-word sermon
is 5,000 forced layouts on a growing element — seconds of main-thread jank on a
low-end phone, and it's on the open path.

Two better algorithms, both straightforward:
- **Binary search** the split point: O(log n) layouts per page.
- Better: lay out the *entire* remaining text in the slot width **once**, then use
  `Range.getClientRects()` to find the line box that crosses the height boundary and
  the text offset at that point. One layout per page instead of one per word.

Worth fixing at design time because the naive version will appear to work fine on the
dev machine with a short test passage.

### 10. Image import has three well-known failure modes, none mentioned

§4 re-encodes to WebP and downscales on import. What that step must also handle:

- **EXIF orientation.** Phone photos carry rotation in metadata. Draw to canvas and
  re-encode and the metadata is dropped — the picture comes out sideways. Extremely
  common, extremely visible.
- **iOS canvas limits.** Safari caps canvas area (historically around 16.7 MP, lower
  on older devices). A modern 48 MP phone photo drawn at full size returns blank or
  black. Downscale in steps, or use `createImageBitmap` with `resizeWidth` where
  available, rather than drawing the source at natural size.
- **Colour profile.** Wide-gamut (Display P3) photos re-encoded through a default
  canvas come out desaturated or shifted. At minimum, know it and decide.

Also: animated GIFs become a single still frame unless explicitly handled, and
"content-addressed" dedupe (§4) won't dedupe if the id hashes the *re-encoded* bytes —
lossy re-encode isn't reproducible across browsers or versions. Hash the source bytes.

### 11. Client-side font subsetting is a bigger dependency than it reads

§7 says "subset fonts to the glyphs actually used at export time". With no server,
that's harfbuzz-via-wasm or equivalent in the browser — hundreds of KB and a
non-trivial integration, in an app whose selling point is a tiny Present bundle. It
must be in the Edit-only chunk.

Two further hazards:
- Subsetting can **change metrics** if kerning/ligature/contextual-alternate tables are
  dropped or rewritten. That breaks the determinism guarantee from the inside. Verify
  metrics survive the subset, and prefer a subsetter that keeps the layout tables for
  retained glyphs.
- **Licensing.** Embedding a commercial font in a file that gets emailed around is a
  license violation under a lot of foundry EULAs. The app should ship a curated set of
  OFL/Apache-licensed fonts as the default path, and warn on custom uploads. This is a
  real exposure for an organisation, and it costs one dialog to handle.

### 12. Nothing in the spec is about actually presenting

The document is about rendering a deck. Presenting it needs:

- **Screen wake lock** (`navigator.wakeLock`). Without it, the presenting device dims
  and locks mid-sermon. Two lines of code; invisible until it happens live.
- **Remote clicker keys.** Clickers send PageUp/PageDown, arrows, sometimes F5/Esc and
  `.` (blank screen). §6 mentions only "tap/click/→". Cheap to map, and clickers are
  standard equipment in the implied environment.
- **Blank/black screen key** — universally used mid-talk.
- **Fullscreen.** Requires a user gesture, and element fullscreen has historically been
  unavailable on iPhone Safari (iPad has it). So on iPhone you present with browser
  chrome unless installed as a PWA. Worth verifying current status and stating the
  answer.
- **Speaker notes and presenter view.** Nearly table stakes for the sermon use case.
  Notes are a schema field — add it now, it costs nothing. Presenter view needs a
  second window over `BroadcastChannel`; the state in §6 (`currentNodeId`,
  `currentPageIndex`, `history[]`) is already serializable, so this stays cheap *if*
  nothing device-local sneaks into runtime state.

### 13. Edit mode has no save, no autosave, no undo, no recovery

Milestone 6 says "export `.deck`". That's the only persistence in the entire document.
Implications as specified: a tab crash loses the work; there is no Ctrl+S; every
session ends in a download, so the user accumulates `deck (3).deck` in Downloads and
has to reason about which is current.

Needed, and it's a chunk of milestone 6 that isn't budgeted:
- IndexedDB autosave of the working document + a recovery/recent-decks list.
- An undo/redo stack (this shapes how edits are applied — decide before writing the
  editor, not after).
- `showSaveFilePicker` for real save-in-place on Chromium desktop, with the download
  fallback elsewhere, and a visible dirty/saved indicator so the two models don't
  confuse people.

### 14. A `.deck` from email is an untrusted document, and the renderer trusts it

The threat model is unstated. Concretely:

- **CSS injection.** Style values from the deck (`"#111"`, font sizes, alignment) get
  interpolated into styles. A crafted value like `#111; background-image: url(https://…)`
  turns into an outbound request — which both **breaks the no-network invariant** and
  silently reports to a third party that this deck was opened, and from what IP.
  Validate style values against types/whitelists; never string-concatenate deck data
  into CSS.
- **`innerHTML`.** Not needed today, but it's the obvious shortcut the moment rich text
  arrives. In a PWA that keeps *other people's decks* in IndexedDB, that's cross-deck
  data theft. Rule it out in writing now.
- **Remote references.** The validator must reject any image/font that isn't embedded.
  Otherwise a deck can phone home by construction, no injection required.

The clean enforcement is a strict **CSP** shipped with the app:
`default-src 'self'; img-src 'self' data: blob:; connect-src 'none'; object-src 'none'`.
`connect-src 'none'` turns "no runtime network" from a design intention into something
the browser enforces — which is a nice fit for a project that states the invariant as a
core property.

### 15. Accessibility is absent, and one decision in it is load-bearing

An absolutely-positioned, transform-scaled canvas is a screen-reader dead zone by
default, and §6's hotspots as `rect`s are not focusable or announceable.

Mostly cheap:
- Hotspots must be real `<button>`s with labels (`label` is already in the schema) —
  this also gives keyboard nav and focus rings for free.
- DOM order should be reading order, independent of visual position.
- Announce slide changes (`aria-live`), and expose the paginating slot's text as text.

The load-bearing one: **don't suppress pinch-zoom.** The instinct with a letterboxed
fixed canvas is `user-scalable=no`. For low-vision viewers the fixed canvas is already
a hard ceiling on text size — taking away pinch-zoom on top of that leaves them with
nothing.

### 16. No plan to detect the regression that matters most

The project's central claim is cross-device pixel and pagination identity. Nothing in
the spec says how a violation would be *noticed*. A Safari update changing a break
rule, or a `text-wrap` default landing, silently re-paginates every deck, and you'd
find out from a user.

Minimum viable answer: a fixture suite of decks (long prose, mixed scripts,
punctuation-heavy, edge-of-box cases) with expected page counts and break offsets, run
under Playwright across Chromium/WebKit/Firefox in CI, plus screenshot diffs of a few
representative slides. Build it alongside milestone 3, not after.

---

## Milestone ordering

Two changes worth making to §10:

- **Font embedding must move before or into milestone 3.** Reflow's entire correctness
  claim depends on embedded fonts, but font embedding is milestone 5. Building the
  reflow engine against system fonts means milestone 3 demos the feature while proving
  nothing about the guarantee, and it gets re-tuned after milestone 5. Split milestone
  5: fonts early (they're a correctness dependency), images later (they're a size
  optimization).
- **Exercise the real file path in milestone 2, on a real phone.** Milestone 2 is
  "open a `.deck`" — that's where issues 2 and 3 (memory, and getting the file into the
  app) actually surface, and both can invalidate the container-format decision. Test
  with a deliberately fat deck on a mid-range Android and an older iPhone, not with a
  20 KB fixture on a laptop.

---

## What's right and shouldn't get "simplified" later

Worth recording so a future refactor doesn't undo it:

- **Fixed logical canvas + one `transform: scale()`** is correct, and the reason is
  subtler than the doc states. The tempting alternative — CSS `zoom`, now broadly
  supported — *re-runs layout at the scaled size*, which changes line breaking, which
  changes pagination. `transform` scales the rendered result without re-laying-out,
  which is exactly what determinism requires. Write that down, or someone will
  "improve" it.
- **Flow addresses nodes, never generated pages.** This is what keeps pagination from
  breaking the graph. Keep it.
- **Layout ≠ Node.** Correct separation.
- **Aspect ratio fixed at playback.** Correct, and it's what makes stored page breaks
  viable.
- **Unifying Editor and Player.** The stated reason (no duplicated renderer) is good;
  the stronger one is that a split guarantees drift between what the author sees and
  what viewers get, and no amount of shared-library discipline prevents it.
