# OpenFlash Wiki

Welcome to the central documentation and development-planning wiki for
**OpenFlash**, an independently developed, Flash-compatible runtime written
from scratch in Rust.

> **Project status: foundations stage.** The repository, Rust workspace,
> architecture and documentation are in place. No SWF playback, ActionScript
> execution, rendering, audio or Windows integration is implemented yet.

## Quick links

| Page | What it covers |
| --- | --- |
| [[Project Overview]] | What OpenFlash is, why it exists, goals and principles |
| [[Architecture]] | System design, crate layout and data flow |
| [[Runtime Components]] | Every runtime component and its current status |
| [[Development Roadmap]] | The phased plan from foundations to broad Flash compatibility |
| [[SWF Engine]] | SWF container parsing |
| [[Graphics Engine]] | Vector, bitmap and text rendering |
| [[Timeline Engine]] | Frames, movie clips and playback |
| [[ActionScript Virtual Machines]] | AVM1 and AVM2 |
| [[Audio and Video]] | Sound and video playback |
| [[Flash Runtime APIs]] | The API surface exposed to content |
| [[Windows Compatibility]] | COM/ActiveX and legacy Windows hosting |
| [[IncrediMail Compatibility]] | The first real-world compatibility target |
| [[Testing and Compatibility]] | How correctness and compatibility are measured |
| [[Development Guidelines]] | Coding standards and contribution rules |

## Source code

- Repository: <https://github.com/scorpionlegend/OpenFlash>
- License: MIT

## Ground rules

- Pure Rust implementation, built from scratch.
- No Ruffle, Lightspark or Adobe Flash Player underneath.
- The core runtime stays platform-independent; Windows integration is isolated.
- Status claims must match reality: nothing is marked working until it is
  implemented and tested.
