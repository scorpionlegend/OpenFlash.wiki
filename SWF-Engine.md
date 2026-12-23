> [[Home]] · [[Project Overview]] · [[Architecture]] · [[Runtime Components]] · [[Development Roadmap]] · [[Testing and Compatibility]] · [[Development Guidelines]]

# SWF Engine

Component page for the `openflash-swf` crate - the entry point that turns SWF
bytes into a validated movie the rest of the runtime can execute.

## Purpose

An SWF file is a compressed container holding a header, a stage description,
a frame rate, and a stream of tags that define assets (shapes, sounds,
bitmaps, fonts, video) and control the timeline (place/remove objects, show
frames, run ActionScript).

The SWF engine's job is to read that container **safely and completely** and
hand structured data to the timeline, graphics, audio, video and VM engines.

## Current status

**In progress.** The container layer is implemented: `FWS`, `CWS` and `ZWS`
files are decompressed with explicit limits, the stage header is parsed, and
the tag stream is walked into typed tags. The character dictionary and
span-based asset extraction exist.

Deeper per-tag decoding (shape records, fonts, text, buttons) and a corpus of
real-world SWFs are still pending. The crate's
`openflash_core::ComponentStatus` is `InProgress`; it should only become
`Experimental` once real content has been validated.

Legend: ✅ done · 🟡 partial · ⬜ not done

## Responsibilities and status

### File header

- ✅ Detect the signature: `FWS` (uncompressed), `CWS` (zlib), `ZWS` (LZMA).
- ✅ Read the format version and declared file length.
- ✅ Parse the stage rectangle (twips), frame rate (8.8 fixed point) and frame
  count.
- ✅ Handle SWF versions from the earliest legacy content through the versions
  used by the target applications. Any nonzero version is accepted; tests
  cover versions 1 through 255, and unknown tags are preserved rather than
  rejected.

### Decompression

- ✅ zlib streams for `CWS`.
- ✅ LZMA bodies for `ZWS`.
- ✅ Enforce a maximum decompressed size to prevent decompression bombs
  (256 MiB by default, configurable through `SwfLimits`).

### Tag parsing

- ✅ Definition tags: shapes, bitmaps, sounds, fonts, text, sprites, movie
  clips, video streams, binary data. Character IDs, bounds and sound/video
  metadata are typed; complex records keep their payload available as spans.
- ✅ Control tags: `PlaceObject`, `PlaceObject2`, `PlaceObject3`,
  `RemoveObject`, `RemoveObject2`, show frame, background color and frame
  labels.
- ✅ Action tags: `DoAction`, `DoInitAction`, `DoABC`, `DoABC2`,
  `SymbolClass` and `ExportAssets` are typed and expose bytecode spans.
  `Movie::run_actions` dispatches them through
  `openflash_core::ScriptRunner`; the AVM crates implement that interface as
  explicit `NotYetImplemented` stubs until interpreters exist, and the
  runtime's `ScriptRouter` selects the matching VM.
- ✅ Unknown tags: preserved in full, skipped according to the SWF
  specification and never treated as fatal by default.

### Asset extraction

- ✅ Build a dictionary keyed by character ID, including definitions nested
  inside sprites.
- ✅ Expose embedded assets to the engines that consume them: payloads are
  available zero-copy as spans with typed metadata (`Character::payload`,
  `Movie::tag_payload`, `Movie::character_payload`), and script/symbol assets
  are dispatched through `ScriptRunner`.
- 🟡 Consume the assets in the graphics, audio, video and VM engines:
  scripts and symbols are routed to the AVM1/AVM2 stubs through
  `ScriptRouter`; AVM1 executes its computational action subset, AVM2 is
  still a stub; the graphics engine decodes lossless RGBA bitmaps, parses
  shape records into styles and paths, and rasterizes anti-aliased solid fills
  and strokes with linear/radial/focal gradient shading and bitmap fills; the
  audio engine decodes uncompressed PCM, ADPCM and MP3 and can mix decoded
  sounds into an `AudioOutput`; the video engine ingests SWF streams/frames and
  demuxes FLV. Nellymoser/AAC/Speex audio, video codec decoding and platform
  playback backends are not implemented yet.

### Validation

- ✅ Section and tag lengths must be consistent.
- ✅ No out-of-bounds reads, no unbounded allocations.
- ✅ Errors carry the byte offset and a description of what failed.
- ✅ Corrupt files fail cleanly; they never panic.

## What is not implemented yet

- Shape record decoding (fills, lines, curves) and bitmap decoding.
- Font glyph tables and text records.
- Button records and button sounds.
- `SoundStreamHead`/`SoundStreamBlock` and `StartSound` sound info.
- `VideoFrame` payloads and video codec data.
- `ImportAssets`, debugger, protection and telemetry tags (preserved as
  unknown tags).
- A corpus of real SWFs and compatibility runs against it.
- Wiring parsed output into the timeline, graphics, audio, video and VM
  crates.

## Technical direction

- ✅ A bounded `Reader` over the decompressed byte stream, shared by all
  parsers (byte and MSB-first bit reads, absolute offsets).
- ✅ Zero-copy slices for asset payloads where ownership allows it:
  uncompressed input is borrowed, compressed input is decompressed once, and
  tags refer to payloads by span.
- ✅ A typed `Tag` representation rather than stringly-typed parsing.
- 🟡 Fuzzing (`cargo-fuzz`): the target exists at
  `crates/openflash-swf/fuzz/fuzz_targets/parse.rs`; a corpus of real and
  mutated SWFs still needs to be assembled.
- ✅ Explicit resource limits: maximum decompressed size, maximum tag count,
  maximum nesting depth.

## Testing

- ✅ Unit tests for header variants and malformed headers.
- ✅ Fixture tests for individual tags and compression formats.
- ⬜ A corpus of real SWFs covering multiple versions.
- ✅ Fuzz targets that must never panic (the harness exists; it has not yet
  been run against a real corpus).
- ✅ Round-trip style checks where meaningful (parse → inspect expected
  fields), plus a mutation/truncation sweep that must never panic.

## Dependencies

- ✅ `openflash-core` for error types.
- ✅ Supporting compression crates: `flate2` for zlib and `lzma-rs` for raw
  LZMA.
- 🟡 The timeline, graphics, audio, video and VM engines consume its output
  (the interface is not wired yet).

## Related pages

- [[Timeline Engine]] - consumes parsed timeline tags
- [[Graphics Engine]] - consumes shape and bitmap tags
- [[ActionScript Virtual Machines]] - consumes action tags
- [[Testing and Compatibility]] - the corpus and fuzzing strategy
