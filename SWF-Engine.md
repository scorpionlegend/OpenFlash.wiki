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

## Planned responsibilities

### File header

- Detect the signature: `FWS` (uncompressed), `CWS` (zlib), `ZWS` (LZMA).
- Read the format version and declared file length.
- Parse the stage rectangle (twips), frame rate and frame count.
- Handle SWF versions from the earliest legacy content through the versions
  used by the target applications.

### Decompression

- zlib streams for `CWS`.
- LZMA bodies for `ZWS`.
- Enforce a maximum decompressed size to prevent decompression bombs.

### Tag parsing

- Definition tags: shapes, bitmaps, sounds, fonts, text, sprites, movie
  clips, video streams, binary data.
- Control tags: place/remove objects, show frame, background color, frame
  labels, sound stream blocks.
- Action tags: `DoAction`, `DoInitAction`, `DoABC`, `SymbolClass` and related
  tags routed to the correct VM.
- Unknown tags: preserved or skipped according to the SWF specification,
  never treated as fatal by default.

### Asset extraction

- Build a dictionary keyed by character ID.
- Expose embedded assets to the engine that consumes them (bitmap data to
  graphics, sound data to audio, bytecode to the VMs).

### Validation

- Section and tag lengths must be consistent.
- No out-of-bounds reads, no unbounded allocations.
- Errors carry the byte offset and a description of what failed.
- Corrupt files fail cleanly; they never panic.

## Technical direction

- A bounded `Reader` over the decompressed byte stream, shared by all parsers.
- Zero-copy slices for asset payloads where ownership allows it.
- A typed `Tag` representation rather than stringly-typed parsing.
- Fuzzing (`cargo-fuzz`) with a corpus of real and mutated SWFs as soon as
  parsing exists.
- Explicit resource limits: maximum decompressed size, maximum tag count,
  maximum nesting depth.

## Current status

**Planned.** The crate currently defines SWF signature and header types, and
`parse_header` returns `NotYetImplemented`. Nothing can parse an SWF file
yet.

## Testing requirements

- Unit tests for header variants and malformed headers.
- Fixture tests for individual tags and compression formats.
- A corpus of real SWFs covering multiple versions.
- Fuzz targets that must never panic.
- Round-trip style checks where meaningful (parse → inspect expected fields).

## Dependencies

- `openflash-core` for error types.
- Supporting compression crates (zlib/LZMA) are permitted when implemented.
- The timeline, graphics, audio, video and VM engines consume its output.

## Related pages

- [[Timeline Engine]] - consumes parsed timeline tags
- [[Graphics Engine]] - consumes shape and bitmap tags
- [[ActionScript Virtual Machines]] - consumes action tags
- [[Testing and Compatibility]] - the corpus and fuzzing strategy
