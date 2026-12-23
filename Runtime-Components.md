> [[Home]] · [[Project Overview]] · [[Architecture]] · **Runtime Components** · [[Development Roadmap]] · [[Testing and Compatibility]] · [[Development Guidelines]]

# Runtime Components

OpenFlash is a single repository containing one crate per runtime concern.
This page is the index of components and their honest current status.

## Status legend

Statuses come from `openflash_core::ComponentStatus`:

| Status | Meaning |
| --- | --- |
| **Planned** | Designed on the roadmap, no implementation yet |
| **In progress** | Being implemented right now |
| **Experimental** | Implemented, compatibility not validated |
| **Complete** | Implemented and covered by compatibility tests |

No component is currently able to play Flash content.

## Components

| Component | Crate | Responsibility | Documentation | Status |
| --- | --- | --- | --- | --- |
| Core interfaces | `openflash-core` | Errors, status, shared types, runtime traits | [[Architecture]] | **In progress** |
| SWF engine | `openflash-swf` | SWF container, tags, assets, validation | [[SWF Engine]] | **In progress** |
| Graphics engine | `openflash-gfx` | Shapes, bitmaps, text, gradients, masks | [[Graphics Engine]] | Planned |
| Timeline engine | `openflash-timeline` | Frames, clips, sprites, playback events | [[Timeline Engine]] | Planned |
| AVM1 | `openflash-avm1` | ActionScript 1/2 execution | [[ActionScript Virtual Machines]] | **In progress** |
| AVM2 | `openflash-avm2` | ActionScript 3 execution and memory | [[ActionScript Virtual Machines]] | Planned |
| Audio engine | `openflash-audio` | Flash audio decoding, mixing, playback | [[Audio and Video]] | Planned |
| Video engine | `openflash-video` | FLV support, video decoding, A/V sync | [[Audio and Video]] | Planned |
| Runtime APIs | `openflash-api` | Display, events, input, storage, network, security | [[Flash Runtime APIs]] | Planned |
| Windows layer | `openflash-windows` | COM, ActiveX, HWND hosting, legacy apps | [[Windows Compatibility]] | Planned |
| Runtime | `openflash-runtime` | Composition root and `openflash` binary | [[Architecture]] | Planned |

## What exists today

- The Cargo workspace with all eleven crates, building on Windows and Linux.
- `openflash-core`: error type, component status type, version constants.
- `openflash-gfx`: basic `Color` and `Rect` types, SWF shape/bitmap asset
  ingestion, lossless bitmap decoding, shape-record path parsing and a software
  rasterizer for anti-aliased solid fills/strokes, linear/radial gradient
  fills and bitmap fills.
- `openflash-audio`: SWF sound asset ingestion, uncompressed PCM, ADPCM and
  MP3 decoding, a stereo mixer with resampling and a silent output backend.
- `openflash-video`: SWF video stream and frame ingestion, plus FLV demuxing.
- `openflash-swf`: SWF container parsing - header, `FWS`/`CWS`/`ZWS`
  decompression with resource limits, typed tags, nested sprites and the
  character dictionary. Deeper tag records are still being implemented.
- `openflash-timeline`: a validated `FrameRate` type.
- `openflash-avm1`: AVM1 action decoding and a bounded interpreter for the
  computational action subset.
- `openflash-runtime`: a `run()` entry point that reports "not implemented",
  plus a `ScriptRouter` that routes SWF scripts to the AVM1/AVM2 stubs.
- CI running format, clippy, build and tests.

Everything else is a stub with documentation.

## Related pages

- [[Architecture]] - how the components fit together
- [[Development Roadmap]] - when each component is planned
- [[Testing and Compatibility]] - how components are verified
