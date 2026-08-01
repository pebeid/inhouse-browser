# Project: In-House Browser — presentation platform

A browser-only presentation app (a mix of PowerPoint and Canva) that runs 100%
client-side, including on mobile browsers. No server at runtime.

**The full design is in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — treat it
as the source of truth. Read it before making design or code changes.**

## What it is (one-paragraph summary)

A **single unified app** with two modes — **Present** (open a `.deck` and run the
show) and **Edit** (design layouts, author content, wire flow, export). The app
ships once per person; **`.deck` files** (self-contained JSON with base64-embedded
images and fonts) are emailed around and travel many times. Two features make it
special: **auto-reflow template slides** (pour in a long passage, it paginates
across as many slides as the font/size needs) and **non-linear flow control**
(viewer clicks route the show down different branches).

## Settled decisions (see ARCHITECTURE.md §11)

- **Unified app**, not separate Player/Editor. Present mode by default; Edit mode
  behind a toggle; lazily code-split so viewers don't pay for authoring UI.
- **Fixed logical canvas** (default 16:9 / 1280×720), scaled to the viewport with
  one CSS transform. This is what makes mobile work and pagination deterministic.
- **Aspect ratio is Edit-mode only** — never changes at playback. Present mode
  only scales/letterboxes.
- **Word-level pagination** for v1 (verse-aware is post-v1).
- **Images/fonts embedded** (base64); images re-encoded to WebP + downscaled. No
  hard file-size cap. Fonts embedded + subsetted so text metrics are identical
  everywhere.
- **Animations out of scope** for v1.
- **Schema `version` is authoritative**; newer builds migrate older `.deck` files.

## Planned repo layout (see ARCHITECTURE.md §9)

```
packages/core/   ← @core engine: schema, layout, reflow, flow, renderer, serializer
apps/app/        ← the single unified app (Present + Edit)
examples/        ← sample .deck files
docs/            ← ARCHITECTURE.md and other design docs
```

## Build order (milestones — see ARCHITECTURE.md §10)

0. **Spec** — architecture doc (done).
1. **`@core` schema + renderer** — render one slide in the logical canvas w/ scaling.
2. **Present mode MVP** — open a `.deck`, linear `onNext` nav, tap/click/keyboard.
3. **Reflow engine** — paginating text slot; template node expands to N slides.
4. **Flow control** — hotspots, branching, history/back.
5. **Asset embedding** — base64 image import (WebP/downscale), font embed + subset.
6. **Edit mode MVP** — build layouts, bind content, wire flow, export `.deck`.

## Workflow conventions

- **One branch per phase/milestone.** Do not pile multiple milestones onto one
  branch. Suggested naming: `claude/phase-<n>-<slug>` (e.g.
  `claude/phase-1-core-schema-renderer`). The spec/planning work lives on
  `claude/browser-presentation-automation-d8113u`.
- Keep commits scoped and descriptive.
- Each milestone should be **independently demoable in a browser** before moving on.
- Everything runs client-side — no backend, no runtime network dependency. Guard
  this invariant when adding dependencies.

## Note for Claude Code on the web

Each web session is pinned to a **designated push branch**. To truly get one
branch per milestone, the cleanest path is a **new session per milestone**
configured with that milestone's branch. Within a single session you can still
create milestone branches locally, but confirm the intended push target before
pushing.
