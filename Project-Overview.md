> [[Home]] · **Project Overview** · [[Architecture]] · [[Runtime Components]] · [[Development Roadmap]] · [[Testing and Compatibility]] · [[Development Guidelines]]

# Project Overview

## What OpenFlash is

OpenFlash is an independently developed, Flash-compatible runtime written
from scratch in Rust. It is intended to run legacy content originally built
for Adobe Flash Player: SWF animations, games, interactive applications and
desktop software that embedded the Flash Player ActiveX control.

OpenFlash is not a fork of, wrapper around, or front-end for another Flash
runtime. It does not embed Adobe Flash Player, Ruffle or Lightspark.

## Why the project exists

Flash Player reached end of life at the end of 2020 and its content has been
losing the platform it was built for ever since. Much of that content is not
entertainment: it includes business applications, kiosk software, educational
material and desktop application interfaces.

Desktop Windows applications are a particularly difficult case, because they
did not merely play an SWF file - they embedded the Flash ActiveX control,
scripted it through COM, and depended on its exact behavior. OpenFlash exists
to provide an independent runtime for those applications as well.

## Long-term objectives

1. Correctly execute SWF content across a broad range of Flash versions.
2. Provide compatible AVM1 and AVM2 ActionScript virtual machines.
3. Render vector graphics, bitmaps, text, video and audio faithfully.
4. Expose a faithful Flash runtime API surface, including security behavior.
5. Host legacy Windows applications through a compatible ActiveX/COM control.
6. Keep the runtime portable, secure, testable and maintainable.

## Initial compatibility target

The first concrete target is **IncrediMail 2.0 and 2.5**, the legacy Windows
email client whose interface, notifications, animated characters and
stationery used Flash content. It is a demanding target because it requires
both a working runtime and faithful Windows hosting.

The exact Flash version, ActiveX interface surface and API usage of
IncrediMail have **not** been determined yet; researching them is an explicit
roadmap task (see [[IncrediMail Compatibility]]).

## Development approach

- **Pure Rust.** All runtime components are written in Rust.
- **From scratch.** Behavior is implemented from public specifications,
  observed content and tests - not by wrapping another runtime.
- **Third-party supporting libraries are permitted** where appropriate
  (compression, codecs, windowing, COM bindings), as long as they are not
  another Flash runtime.
- **Modular workspace.** Each runtime concern lives in its own crate.
- **Platform split.** The core is platform-independent; Windows integration
  lives in `openflash-windows`.

## Scope and non-goals

In scope:

- SWF playback (up to the versions needed by target content).
- ActionScript 1/2 (AVM1) and ActionScript 3 (AVM2).
- Graphics, timeline, audio, video and runtime APIs.
- Windows ActiveX/COM hosting for legacy applications.
- IncrediMail compatibility, then broader Flash compatibility.

Not in scope:

- Reimplementing the Adobe authoring tools.
- Supporting Flash content that depends on DRM servers that no longer exist
  (beyond returning clean errors).
- Wrapping or redistributing Adobe binaries.
- Multiple repositories per runtime component.

## Principles

- Compatibility first, but measured - not assumed.
- Security matters: SWF files are untrusted input.
- Reliability: no panics on malformed content.
- Maintainability: clear module boundaries and documented interfaces.
- Honesty: documentation reports what is actually implemented.

## Current status

Foundations only. See [[Development Roadmap]] for the phase plan and
[[Runtime Components]] for per-component status.

## License

MIT. See the [LICENSE](https://github.com/scorpionlegend/OpenFlash/blob/main/LICENSE)
in the repository.
