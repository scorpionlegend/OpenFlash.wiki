> [[Home]] · [[Project Overview]] · **Architecture** · [[Runtime Components]] · [[Development Roadmap]] · [[Testing and Compatibility]] · [[Development Guidelines]]

# Architecture

## Design goals

- A **portable core** that runs on Windows and non-Windows platforms.
- **Isolated platform integration**, so COM/ActiveX code never leaks into the
  runtime.
- **Testable components** with small, documented interfaces.
- **Untrusted-input safety**: malformed SWF files must produce errors, never
  panics or unbounded allocations.

## Layered view

```
┌───────────────────────────────────────────────────────────────┐
│ Host integration                                              │
│   openflash-windows  (COM / ActiveX / HWND hosting)           │
│   openflash-runtime  (CLI binary, embedding API)               │
├───────────────────────────────────────────────────────────────┤
│ Runtime APIs                        openflash-api              │
│   display · events · input · timers · storage · networking     │
│   XML · ExternalInterface · security / sandboxing              │
├───────────────────────────────────────────────────────────────┤
│ Execution engines                                             │
│   openflash-avm1 · openflash-avm2 · openflash-timeline         │
├───────────────────────────────────────────────────────────────┤
│ Media engines                                                 │
│   openflash-gfx (rendering) · openflash-audio · openflash-video│
├───────────────────────────────────────────────────────────────┤
│ Content loading                     openflash-swf              │
│   SWF container · tags · embedded assets                       │
├───────────────────────────────────────────────────────────────┤
│ Foundation                          openflash-core             │
│   errors · status · shared types · runtime interfaces          │
└───────────────────────────────────────────────────────────────┘
```

The arrows of dependency point downward. In the current workspace every
component crate depends only on `openflash-core`; the runtime crate wires
components together as they become functional.

## Crate map

| Crate | Layer | Responsibility |
| --- | --- | --- |
| `openflash-core` | Foundation | Shared errors, status reporting, version, future interface traits |
| `openflash-swf` | Content | SWF header, compression, tags, assets, validation |
| `openflash-gfx` | Media | Shape tessellation, rasterization, text, bitmaps, masks |
| `openflash-timeline` | Execution | Display list, frames, movie clips, playback clock |
| `openflash-avm1` | Execution | ActionScript 1/2 bytecode and object model |
| `openflash-avm2` | Execution | ActionScript 3 bytecode, object model, memory |
| `openflash-audio` | Media | Audio decoding, mixing and output |
| `openflash-video` | Media | FLV demuxing, video decoding, A/V sync |
| `openflash-api` | API | Flash runtime API surface and security model |
| `openflash-windows` | Host | COM/ActiveX control, window hosting, legacy integration |
| `openflash-runtime` | Host | Player orchestration and the `openflash` binary |

## Dependency rules

1. `openflash-core` depends on no other workspace crate.
2. Component crates may depend on `openflash-core` and, when justified, on
   other component crates in the same or a lower layer (never on
   `openflash-windows`).
3. `openflash-runtime` is the composition root and may depend on every
   component.
4. `openflash-windows` depends on `openflash-runtime`; the dependency never
   points the other way.
5. Windows-specific code is behind `cfg(windows)` and confined to
   `openflash-windows`.

## Runtime data flow

1. **Load** - bytes arrive from a file, network stream or host application.
2. **Parse** (`openflash-swf`) - validate the header, decompress the body,
   read tags and build the movie dictionary.
3. **Initialize** - construct the root display list, register embedded assets
   and prepare the ActionScript environments.
4. **Tick** (`openflash-timeline`) - advance the playback clock, process frame
   commands and execute frame scripts in the VM.
5. **Execute** (`openflash-avm1` / `openflash-avm2`) - run ActionScript,
   calling into `openflash-api` for display, input, storage and networking.
6. **Render** (`openflash-gfx`) - traverse the display list and draw the
   frame.
7. **Present & sync** - push audio/video to their backends and keep them
   synchronized with the timeline clock.
8. **Host events** - mouse, keyboard, window messages and COM calls enter
   through the host layer and are dispatched as Flash events.

## Platform strategy

- The core runtime targets both Windows and non-Windows platforms; CI builds
  the workspace on Windows and Linux.
- Legacy hosting needs 32-bit Windows builds (`i686-pc-windows-msvc`), because
  applications such as IncrediMail are 32-bit.
- Rendering, audio output and window creation are abstracted behind traits so
  headless test backends can run in CI.

## Security boundaries

- SWF files, embedded assets, network responses and host calls are all
  untrusted input.
- Parsers use bounded readers and explicit length limits.
- The ActionScript sandbox policy is modeled explicitly in `openflash-api`
  rather than assumed from the host.
- COM integration validates every pointer and argument crossing the boundary.

## Status model

Every component crate exports a `STATUS` constant using
`openflash_core::ComponentStatus` (`Planned`, `InProgress`, `Experimental`,
`Complete`). This keeps the documentation honest: a component only becomes
`Experimental` or `Complete` when it has real behavior and tests.

## Current status

The workspace skeleton exists and is documented. The core interface traits
(renderer, audio output, host, storage, clock) are **not designed yet**; that
is a Phase 1 roadmap task.
