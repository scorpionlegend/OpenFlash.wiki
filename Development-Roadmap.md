> [[Home]] · [[Project Overview]] · [[Architecture]] · [[Runtime Components]] · **Development Roadmap** · [[Testing and Compatibility]] · [[Development Guidelines]]

# Development Roadmap

This roadmap describes how OpenFlash is built from the first commit to broad
Flash compatibility: a modular Rust runtime, SWF parsing, rendering, timeline,
ActionScript 1/2 and 3, audio, video, runtime APIs, Windows ActiveX hosting,
IncrediMail compatibility and finally general Flash compatibility.

Phases are ordered by dependency, but some work runs in parallel once the SWF
engine can feed data to other components. **Checklists are the tracking
mechanism**: tasks are checked off in this wiki as they land in the
repository.

## Guiding principles

- Pure Rust, built from scratch - no Ruffle, Lightspark or Adobe Flash Player
  underneath.
- Compatibility is measured, never assumed.
- The core stays platform-independent; Windows code is isolated.
- One project, one repository, one wiki.
- Untrusted content is parsed and executed defensively.
- Documentation reports what actually exists.

## Status legend

- `[ ]` not done
- `[x]` done and verified
- A phase is complete only when all of its completion criteria are met.

## Milestone overview

| Phase | Theme | Key deliverable | Depends on |
| --- | --- | --- | --- |
| 1 | Project foundations | Buildable workspace, interfaces, standards, CI | - |
| 2 | SWF engine | Validated SWF parsing | 1 |
| 3 | Graphics engine | Static SWF rendering | 2 |
| 4 | Timeline engine | Animated playback | 2, 3 |
| 5 | ActionScript 1 and 2 | AVM1 execution | 2, 4 |
| 6 | Audio engine | Flash audio playback | 2, 4 |
| 7 | ActionScript 3 | AVM2 execution | 3, 4, 5 |
| 8 | Video engine | FLV video playback with A/V sync | 3, 6 |
| 9 | Flash runtime APIs | Full API surface and sandbox | 4, 5, 7 |
| 10 | Windows compatibility | ActiveX/COM hosting | 3, 4, 9 |
| 11 | IncrediMail compatibility | Real application validation | 5, 10 |
| 12 | General Flash compatibility | Broad content compatibility | all |

Phases do not map one-to-one onto releases. Releases will be declared in the
repository when a meaningful, tested subset is ready.

---

## Phase 1 - Project Foundations

**Status:** Complete. All checklist items and completion criteria are met.

### Objectives

- Initialize the Rust project and repository.
- Establish the modular architecture.
- Define core runtime interfaces.
- Establish coding standards.
- Set up automated testing.

### Features and functionality

- A Cargo workspace with one crate per runtime concern.
- A shared core crate for errors, status reporting, versions and interfaces.
- CI that builds and tests on Windows and Linux.
- Documentation for architecture, components, testing and contribution.

### Technical implementation requirements

- Stable Rust, edition 2024, MSRV declared in `Cargo.toml`.
- `rustfmt` formatting and clippy with `-D warnings`.
- Interface traits for the host, renderer, audio output, clock and storage -
  designed and documented in `openflash-core`.
- No dependency from core to component crates; no platform code outside
  `openflash-windows`.
- Dependency and license auditing (`cargo deny` or equivalent).

### Dependencies

- None. This phase is the prerequisite for everything else.

### Testing requirements

- CI runs format, clippy, build and test on every push and pull request.
- Unit tests for core types.
- The workspace builds on Windows and Linux.

### Completion criteria

- All component crates exist and build.
- Core interface traits are documented and covered by tests.
- Coding standards and tooling are enforced by CI.
- The wiki documents architecture, components, guidelines and this roadmap.

### Potential challenges

- Interface churn: early abstractions may need revisions once real SWF data
  arrives.
- Over-engineering before any content runs.
- Keeping stubs honest as the project grows.

### Checklist

- [x] Create the public GitHub repository
- [x] Initialize the Cargo workspace
- [x] Create the component crate skeleton
- [x] Add the MIT license
- [x] Add README and `.gitignore`
- [x] Add CI (format, clippy, build, test) on Windows and Linux
- [x] Publish the wiki structure and this roadmap
- [x] Define core runtime interface traits (host, renderer, audio output, clock, storage)
- [x] Document interface contracts in rustdoc
- [x] Adopt and document the MSRV policy
- [x] Add dependency/license auditing to CI
- [x] Add issue and pull request templates
- [x] Establish the versioning and release process
- [x] Establish a benchmark harness

---

## Phase 2 - SWF Engine

**Status:** In progress. See [[SWF Engine]].

### Objectives

- Parse SWF files into a validated, structured movie.
- Support header/version detection, compression, tags, assets and validation.

### Features and functionality

- SWF file parsing.
- SWF version detection.
- Compressed and uncompressed file support (`FWS`, `CWS`, `ZWS`).
- Tag parsing.
- Asset extraction (shapes, bitmaps, sounds, fonts, video, bytecode).
- File validation with precise error reporting.

### Technical implementation requirements

- A bounded reader with explicit resource limits (decompressed size, tag
  count, nesting depth).
- Typed tag representation and a character dictionary.
- Errors with byte offsets and context; no panics on malformed input.
- Fuzzing targets for the parser.
- Supporting compression crates only - no Flash runtime dependency.

### Dependencies

- Phase 1 (workspace and core types).

### Testing requirements

- Header and malformed-header unit tests.
- Fixture tests per tag and compression format.
- A real-world SWF corpus.
- Continuous fuzzing with no panics or unbounded memory.

### Completion criteria

- A representative corpus parses without panics.
- Both zlib and LZMA compression work.
- Corrupt files fail with clear errors.
- Tag coverage is documented in this wiki.

### Potential challenges

- Undocumented and version-specific tag quirks.
- Corrupted files from two decades of real-world content.
- Decompression bombs and memory abuse.
- Keeping the parser zero-copy without unsafe code.

### Checklist

- [x] Implement SWF header and stage metadata parsing
- [x] Implement zlib body decompression
- [x] Implement LZMA body decompression
- [x] Define the typed tag model
- [x] Parse definition tags (shapes, bitmaps, sounds, fonts, video) - typed metadata, with complex records kept as spans
- [x] Parse control tags (place/remove, show frame, labels)
- [x] Route action tags to the VM interface - action tags dispatch through `openflash_core::ScriptRunner`; AVM implementations come in later phases
- [x] Build the character dictionary and asset extraction - dictionary by character ID, zero-copy payload spans and typed metadata
- [x] Add validation with offset-aware errors
- [x] Add fuzz targets
- [ ] Assemble and document the SWF test corpus

---

## Phase 3 - Graphics Engine

**Status:** Not started. See [[Graphics Engine]].

### Objectives

- Draw SWF shapes, bitmaps and text into a frame buffer.
- Provide a deterministic headless renderer for tests.

### Features and functionality

- Vector graphics.
- Shapes and paths.
- Bitmap rendering.
- Text rendering.
- Gradients.
- Transparency.
- Transformations.
- Clipping and masks.

### Technical implementation requirements

- Shape-record interpretation and path building (lines, quadratic curves).
- Tessellation into fillable geometry with anti-aliasing.
- Software rasterizer first; a backend trait for future GPU renderers.
- Premultiplied-alpha compositing with Flash color transforms.
- Matrix transforms, clipping depths and layer masks.
- Embedded-font glyph rendering and text layout; device fonts later.
- Shape and bitmap caches keyed by character ID.

### Dependencies

- Phase 2 (shape, bitmap and font data).

### Testing requirements

- Golden-image tests for every feature (fills, strokes, gradients, text,
  masks, transforms).
- Malformed-shape stress tests that must not panic.
- Rendering benchmarks for representative scenes.

### Completion criteria

- Static SWF scenes render correctly for all documented features.
- Golden tests run headless in CI.
- No panics on malformed geometry.

### Potential challenges

- Matching Flash's exact anti-aliasing and gradient interpolation.
- Font metrics and text layout differences.
- Performance of a software rasterizer.
- Mask semantics interacting with the display list.

### Checklist

- [x] Implement shape record decoding and path building
- [x] Implement solid fills and strokes
- [x] Implement linear, radial and focal gradients
- [ ] Implement bitmap fills and bitmap drawing
- [ ] Implement color transforms and alpha compositing
- [ ] Implement matrix transformations
- [ ] Implement clipping depths and layer masks
- [ ] Implement embedded-font text rendering
- [ ] Implement a headless snapshot backend
- [ ] Add golden-image tests
- [ ] Add rendering benchmarks

---

## Phase 4 - Timeline Engine

**Status:** Not started. See [[Timeline Engine]].

### Objectives

- Execute the display list over time with correct frame semantics.
- Provide the playback clock and event ordering used by all other engines.

### Features and functionality

- Frame management.
- Movie clips.
- Sprites.
- Animation playback.
- Frame navigation.
- Timeline events.

### Technical implementation requirements

- A display-object tree with depth slots, parents and cached transforms.
- Application of frame commands (place, replace, remove, show frame).
- Per-clip playheads for nested timelines.
- A deterministic clock abstraction (manual in tests, platform timer in the
  runtime).
- Defined ordering of frame events, frame scripts and rendering.
- Recursion and depth limits for hostile content.

### Dependencies

- Phase 2 (timeline tags).
- Phase 3 (drawing the result).

### Testing requirements

- Deterministic frame-by-frame tests with a manual clock.
- Fixture movies with nested clips, labels and `goto` calls.
- Event-ordering tests.

### Completion criteria

- Animated fixture movies play deterministically.
- Play/stop/goto and labels behave correctly.
- Nested movie clips and sprites animate independently.
- No unbounded recursion on malformed timelines.

### Potential challenges

- Exact ordering semantics between frame changes, scripts and events.
- Nested clip recursion and object lifetimes.
- Timing accuracy and catch-up behavior on slow hosts.

### Checklist

- [ ] Define display-object and display-list types
- [ ] Implement frame command application
- [ ] Implement per-clip playheads
- [ ] Implement play/stop/goto/next/prev and labels
- [ ] Implement the deterministic clock
- [ ] Implement timeline event dispatch and ordering
- [ ] Add recursion and depth limits
- [ ] Add deterministic playback tests
- [ ] Add nested-clip and navigation fixtures

---

## Phase 5 - ActionScript 1 and 2

**Status:** In progress. See [[ActionScript Virtual Machines]].

### Objectives

- Execute AVM1 bytecode faithfully for Flash 4-8 era content.
- Provide the object model, functions and events that legacy content needs.

### Features and functionality

- AVM1 implementation.
- ActionScript bytecode interpretation.
- Execution environment.
- Variables and objects.
- Functions and events.
- Built-in APIs.

### Technical implementation requirements

- A stack-based interpreter with a tagged value representation.
- Prototype-based object model with Flash-compatible coercion rules.
- Scope chain per movie clip and a global object.
- Garbage collection for ActionScript objects.
- Integration with the display list through handles.
- Instruction budgets to stop infinite loops from freezing the runtime.
- Built-in classes implemented incrementally (`MovieClip`, `String`,
  `Array`, `Math`, `Date`, `XML`, `Sound`, `Key`, `Mouse`...).

### Dependencies

- Phase 2 (action tags).
- Phase 4 (display list and movie clip objects).

### Testing requirements

- Opcode-level unit tests.
- ActionScript conformance scripts with expected outputs.
- Real-content tests from the corpus.
- Differential tests against documented Flash behavior.
- Fuzzing of bytecode streams.

### Completion criteria

- Common AVM1 content (animations, menus, simple games) runs correctly.
- Built-in API coverage is documented.
- No interpreter panic on malformed bytecode.
- Infinite content loops are bounded.

### Potential challenges

- Flash's quirky type coercion and undocumented behavior.
- Prototype semantics and `this` binding edge cases.
- Garbage collection interacting with the display list.
- Performance of a pure interpreter.

### Checklist

- [x] Define AVM1 values and object representation
- [ ] Implement the bytecode reader and interpreter loop - action decoding and the computational subset are done; timeline, function and object actions are pending
- [ ] Implement variables, scopes and the global object
- [ ] Implement functions, calls and events
- [ ] Implement prototype-based inheritance
- [ ] Implement garbage collection
- [ ] Implement `MovieClip` integration
- [ ] Implement core built-in classes
- [ ] Implement instruction budgets
- [ ] Add opcode and conformance tests
- [ ] Document the built-in coverage matrix

---

## Phase 6 - Audio Engine

**Status:** Not started. See [[Audio and Video]].

### Objectives

- Decode and play Flash audio in sync with the timeline.

### Features and functionality

- Flash audio decoding.
- Audio playback.
- Sound effects.
- Streaming audio.
- Audio synchronization.

### Technical implementation requirements

- A mixer with resampling and a ring buffer.
- An `AudioOutput` trait with a silent/null backend for CI.
- Decoders for the formats used by target content (MP3, ADPCM, Nellymoser,
  Speex, AAC as required).
- Timeline-driven streaming sound blocks with drift correction.
- Volume, pan and envelope support.

### Dependencies

- Phase 2 (sound tags).
- Phase 4 (timeline clock).

### Testing requirements

- Golden PCM tests for decoders.
- Synchronization tests against a synthetic clock.
- Long-stream stability tests.
- Silent CI runs with the null backend.

### Completion criteria

- Event sounds and streaming audio play correctly in fixtures.
- Audio stays synchronized with the timeline within documented tolerance.
- All audio tests run headless.

### Potential challenges

- Codec licensing and integration.
- Output latency and clock drift.
- Platform audio backend differences.

### Checklist

- [x] Define the audio output abstraction and null backend
- [x] Implement the mixer and resampler
- [x] Implement MP3 decoding
- [x] Implement ADPCM decoding
- [ ] Implement Nellymoser/Speex decoding as needed
- [ ] Implement event sound playback and envelopes
- [ ] Implement streaming sound synchronization
- [ ] Add golden PCM tests
- [ ] Add synchronization tests

---

## Phase 7 - ActionScript 3

**Status:** Not started. See [[ActionScript Virtual Machines]].

### Objectives

- Execute AVM2 bytecode and the class-based ActionScript 3 object model.

### Features and functionality

- AVM2 implementation.
- ActionScript bytecode execution.
- Object model.
- Memory management.
- Runtime APIs.

### Technical implementation requirements

- ABC parsing and verification.
- AVM2 interpreter with scope chains, traits, namespaces and exceptions.
- Class registry and native method binding.
- Tracing garbage collector with correct lifetime handling.
- Exception semantics that never unwind into Rust panics.
- Resource limits for hostile bytecode.

### Dependencies

- Phase 3 (display objects).
- Phase 4 (timeline).
- Phase 5 (shared value/GC/event infrastructure where practical).
- Parts of Phase 9 (runtime APIs).

### Testing requirements

- ABC fixtures and opcode tests.
- ActionScript 3 conformance scripts.
- GC stress tests.
- Corpus content tests.
- Bytecode fuzzing.

### Completion criteria

- Representative AS3 content runs correctly.
- GC stress and memory tests pass.
- No panic on malformed ABC.

### Potential challenges

- AVM2's sheer complexity (traits, namespaces, verifier).
- Performance without a JIT.
- The enormous built-in API surface.
- GC correctness with host objects.

### Checklist

- [ ] Implement ABC parsing
- [ ] Implement the AVM2 bytecode interpreter
- [ ] Implement traits, classes and namespaces
- [ ] Implement exception handling
- [ ] Implement the garbage collector
- [ ] Implement native method registration
- [ ] Implement core `flash.*` classes for AVM2
- [ ] Add opcode and conformance tests
- [ ] Add GC stress tests
- [ ] Add bytecode fuzzing

---

## Phase 8 - Video Engine

**Status:** Not started. See [[Audio and Video]].

### Objectives

- Play FLV and embedded video with correct timing and audio synchronization.

### Features and functionality

- FLV support.
- Video decoding.
- Playback controls.
- Audio and video synchronization.

### Technical implementation requirements

- FLV demuxer for audio, video and script tags.
- A `VideoDecoder` trait with pluggable backends.
- Codec support for legacy content (Sorenson H.263, VP6, H.264 as needed).
- YUV-to-RGB conversion and scaling in the graphics pipeline.
- Presentation timestamps shared with the audio clock.
- Buffering, frame dropping and seek behavior.

### Dependencies

- Phase 3 (presentation).
- Phase 6 (audio clock).

### Testing requirements

- FLV fixture demuxing tests.
- Decoded frame checksum tests.
- A/V sync tests with synthetic timestamps.
- Seek and long-play stability tests.

### Completion criteria

- FLV video with audio plays in sync.
- Playback controls work.
- Headless decode tests pass.

### Potential challenges

- Codec availability and licensing.
- Decoding performance on legacy codecs.
- Precise seeking and timestamp handling.

### Checklist

- [x] Implement the FLV demuxer
- [ ] Define the video decoder abstraction
- [ ] Integrate codec backends
- [ ] Implement YUV-to-RGB and scaling
- [ ] Implement playback controls
- [ ] Implement A/V synchronization
- [ ] Add frame checksum tests
- [ ] Add synchronization and seek tests

---

## Phase 9 - Flash Runtime APIs

**Status:** Not started. See [[Flash Runtime APIs]].

### Objectives

- Provide the API surface Flash content expects, with an explicit security model.

### Features and functionality

- Display APIs.
- Event APIs.
- Keyboard and mouse input.
- Timers.
- Local storage.
- Networking.
- XML support.
- External interface functionality.
- Security and sandboxing.

### Technical implementation requirements

- Native class/method registry shared by AVM1 and AVM2.
- A `HostApplication` trait for embedding hosts (CLI, ActiveX).
- A capability/policy object for files, network, host calls and storage.
- Deterministic time and randomness injection for tests.
- Cross-domain policy handling for networking.
- Explicit paths and quotas for local storage.

### Dependencies

- Phase 4 (timeline/events).
- Phase 5 (AVM1 callers).
- Phase 7 (AVM2 callers).

### Testing requirements

- Conformance tests per API.
- Network tests against a local test server.
- Security tests: unauthorized operations are denied.
- Timer and event determinism tests.

### Completion criteria

- The API matrix required by target content is implemented and tested.
- Sandbox violations are denied and covered by tests.
- Hosts can grant or deny capabilities explicitly.

### Potential challenges

- Legacy API semantics and undocumented behavior.
- Security mistakes that expose the host.
- Cross-platform I/O differences.

### Checklist

- [ ] Define the host and capability model
- [ ] Implement display and stage APIs
- [ ] Implement the event system
- [ ] Implement keyboard and mouse input
- [ ] Implement timers
- [ ] Implement local storage
- [ ] Implement networking with policy checks
- [ ] Implement XML support
- [ ] Implement ExternalInterface
- [ ] Implement sandbox enforcement
- [ ] Add API conformance and security tests

---

## Phase 10 - Windows Compatibility

**Status:** Not started. See [[Windows Compatibility]].

### Objectives

- Host OpenFlash inside legacy Windows applications as an ActiveX/COM control.

### Features and functionality

- COM integration.
- ActiveX compatibility.
- Flash Player control interfaces.
- Windows rendering integration.
- Legacy application communication.
- Compatibility with applications expecting Adobe Flash ActiveX.

### Technical implementation requirements

- In-process COM server built with the `windows` crate.
- Embeddable OLE control: in-place activation, windowed and windowless
  rendering, input, focus, resizing and DPI.
- The `IShockwaveFlash` property and method surface used by legacy hosts.
- Event dispatch and `ExternalInterface`/`fscommand` bridging.
- Registration tooling that is reversible and never silently replaces an
  existing Flash installation.
- 32-bit (`i686-pc-windows-msvc`) and 64-bit builds.
- All `unsafe` and COM code confined to `openflash-windows`.

### Dependencies

- Phase 3 and 4 (rendering the display list).
- Phase 9 (runtime APIs and host bridge).

### Testing requirements

- A minimal Rust host application embedding the control.
- COM interface tests on 32-bit and 64-bit Windows.
- Painting and input tests with screenshots.
- Registration and unregistration tests.
- Real application smoke tests.

### Completion criteria

- A sample Windows host can embed the control and play an SWF.
- The documented control interface surface works on 32-bit Windows.
- IncrediMail can load and drive the control (see Phase 11).

### Potential challenges

- Undocumented ActiveX behavior and version-dependent interfaces.
- CLSID registration expectations of legacy apps.
- STA threading and message-loop integration.
- Windows XP-era assumptions (DPI, paths, permissions).

### Checklist

- [ ] Research the ActiveX surface legacy apps actually use
- [ ] Create the COM control skeleton and registration
- [ ] Implement OLE embedding and window hosting
- [ ] Implement rendering into the host window
- [ ] Implement input, focus and resize handling
- [ ] Implement `IShockwaveFlash` properties and methods
- [ ] Implement host communication (`fscommand`, ExternalInterface)
- [ ] Provide a sample host application
- [ ] Add 32-bit build and tests
- [ ] Validate against an unmodified legacy app

---

## Phase 11 - IncrediMail Compatibility

**Status:** Not started. See [[IncrediMail Compatibility]].

### Objectives

- Make IncrediMail 2.0 and 2.5 Flash content work with OpenFlash.

### Features and functionality

- Research IncrediMail 2.0 and 2.5 Flash integration.
- Identify required Flash APIs and interfaces.
- Test animated interface components.
- Test notifications.
- Test animated characters.
- Test stationery and visual content.
- Validate compatibility with the original applications.

### Technical implementation requirements

- Clean Windows VMs for both versions.
- Instrumentation: COM call logging, API traces and SWF capture.
- A compatibility matrix per feature.
- Targeted fixes in the runtime, APIs or Windows layer - never app-specific
  hacks inside the core runtime.

### Dependencies

- Phase 10 (ActiveX hosting).
- Phase 5 (AVM1) and Phase 9 (runtime APIs).

### Testing requirements

- Documented manual test scripts per feature.
- Regression runs after every relevant change.
- Crash/hang monitoring.
- Validation in both IncrediMail 2.0 and 2.5.

### Completion criteria

- The defined Flash-dependent feature set passes in both versions.
- Known limitations are documented.
- No crash or hang attributable to OpenFlash in normal use.

### Potential challenges

- Obtaining legal IncrediMail installers and content.
- Reproducing old Windows environments.
- Content that depends on dead Adobe servers.
- Undocumented host behavior.

### Checklist

- [ ] Prepare IncrediMail 2.0 and 2.5 test environments
- [ ] Instrument the host and capture COM/API usage
- [ ] Collect and catalogue the SWF content
- [ ] Document required Flash APIs and interfaces
- [ ] Validate animated interface components
- [ ] Validate notifications
- [ ] Validate animated characters
- [ ] Validate stationery and visual content
- [ ] Run the full compatibility matrix on both versions

---

## Phase 12 - General Flash Compatibility

**Status:** Not started.

### Objectives

- Broaden compatibility from incrementally-tested targets to a wide range of
  legacy Flash content.

### Features and functionality

- Test legacy Flash games.
- Test Flash animations.
- Test educational applications.
- Test interactive content.
- Improve ActionScript compatibility.
- Improve runtime performance.
- Address compatibility issues discovered through testing.

### Technical implementation requirements

- A scalable corpus and automated test harness (screenshots, event traces,
  error logs).
- A compatibility scoring system per content item.
- Profiling and performance budgets for the runtime.
- A triage process that turns failures into minimal reproductions and tests.
- A documented list of known limitations.

### Dependencies

- All previous phases.

### Testing requirements

- Large corpus runs with automated comparison.
- Regression suite for every fixed compatibility bug.
- Performance benchmarks tracked over time.

### Completion criteria

- A documented compatibility level across the public corpus.
- No known crash regressions in released builds.
- Performance is usable for representative content.

### Potential challenges

- Sourcing legally usable content.
- The long tail of quirks - each fix risks another behavior.
- Performance in a pure interpreter.
- Scope management as the corpus grows.

### Checklist

- [ ] Build the general test corpus and harness
- [ ] Add automated screenshot and trace comparison
- [ ] Add performance tracking
- [ ] Triage and fix game compatibility issues
- [ ] Triage and fix animation compatibility issues
- [ ] Triage and fix educational/interactive content issues
- [ ] Document known limitations and compatibility levels

---

## Cross-cutting workstreams

These run through every phase:

- **Security** - bounds checking, resource limits, fuzzing, sandbox policy,
  COM boundary validation.
- **Performance** - benchmarks from the first renderer onward, profiling
  before optimizing, budgets per component.
- **Corpus and compatibility data** - legal content collection, hashing,
  expected results and the compatibility matrix.
- **Documentation** - this wiki stays current; rustdoc covers every public
  interface; status constants stay honest.
- **Release engineering** - versioned releases, changelog, reproducible builds
  and Windows artifacts.

## How progress is tracked

1. Tasks are checked off in the phase checklists on this page.
2. Component status is updated on [[Runtime Components]] (`Planned` →
   `InProgress` → `Experimental` → `Complete`).
3. Repository issues and pull requests reference the roadmap phase they
   belong to.
4. Compatibility claims are backed by entries in the matrix described in
   [[Testing and Compatibility]].

## Related pages

- [[Project Overview]] - goals and scope
- [[Architecture]] - the design the phases build
- [[Runtime Components]] - current per-component status
- [[Testing and Compatibility]] - how completion is proven
- [[Development Guidelines]] - how changes are made
