> [[Home]] · [[Project Overview]] · [[Architecture]] · [[Runtime Components]] · [[Development Roadmap]] · [[Testing and Compatibility]] · [[Development Guidelines]]

# Graphics Engine

Component page for the `openflash-gfx` crate - everything that turns movie
data into pixels.

## Purpose

The graphics engine draws the display list: vector shapes with fills and
strokes, bitmaps, text, gradients, transparency, transformations, clipping and
masks. It must reproduce Flash's visual behavior closely enough that legacy
content looks right, while staying fast enough to be usable.

## Planned scope

- **Vector graphics** - shape records, edges, fills and strokes.
- **Shapes and paths** - line segments and quadratic curves, tessellated into
  renderable geometry.
- **Bitmap rendering** - embedded JPEG/PNG/GIF lossless bitmaps and bitmap fills.
- **Text rendering** - embedded font glyphs, device fonts and text layout.
- **Gradients** - linear, radial and focal gradients with Flash-compatible
  interpolation.
- **Transparency** - alpha blending and color transforms.
- **Transformations** - the 2D matrix model used throughout SWF.
- **Clipping and masks** - layer masks and clipping depth semantics.

## Planned pipeline

```
SWF shape records
   │  build paths
   ▼
Path geometry (lines, quadratic curves)
   │  tessellate
   ▼
Fill / stroke geometry
   │  rasterize with anti-aliasing
   ▼
Surface (premultiplied RGBA)
   │  composite with color transform
   ▼
Frame output → host window / test snapshot
```

## Technical direction

- A renderer abstraction so backends can be swapped: a **software renderer
  first** (deterministic, testable, headless), GPU acceleration later.
- Flash's coordinate space is defined in twips (1/20 pixel) with a Y-down
  axis; conversion happens explicitly at the boundary.
- Premultiplied alpha internally to avoid double-multiply artifacts.
- Headless snapshot output for golden-image tests in CI.
- Bitmap and shape caches keyed by character ID.

## Current status

**Planned.** The crate contains `Color` and `Rect` types plus an
asset-ingestion boundary (`assets::GraphicsAssets`) that collects SWF shape,
text and bitmap definitions with typed metadata and zero-copy payload views.
Lossless bitmaps (formats 3, 4 and 5, with or without alpha) are decoded into
RGBA through `assets::decode_bitmap`, `shape::Shape::parse` turns
`DefineShape`/`2`/`3`/`4` records into fill/line styles and line/quadratic path
segments (bounded by an edge limit), and `render::Canvas` rasterizes solid
fills and strokes with even-odd or non-zero winding and coverage-based
anti-aliasing. Linear and radial gradient fills are shaded per pixel and
bitmap fills sample decoded bitmaps; the focal-gradient offset is not
implemented yet.

## Testing requirements

- Golden-image tests per feature (fills, strokes, gradients, masks, text).
- Visual comparison against reference renders where legally possible.
- Fuzz-like stress tests with malformed shape records.
- Performance benchmarks for representative scenes.

## Dependencies

- `openflash-core` for errors and status.
- `openflash-swf` for shape and bitmap data (once parsing exists).
- `openflash-timeline` for display-list traversal (once it exists).
- Image and font supporting crates are permitted where appropriate.

## Related pages

- [[SWF Engine]] - provides shape and bitmap data
- [[Timeline Engine]] - provides the display list to draw
- [[Flash Runtime APIs]] - display API behavior
- [[Testing and Compatibility]] - golden-image testing
