> [[Home]] · [[Project Overview]] · [[Architecture]] · [[Runtime Components]] · [[Development Roadmap]] · [[Testing and Compatibility]] · [[Development Guidelines]]

# Windows Compatibility

Component page for the `openflash-windows` crate - the isolated layer that lets
legacy Windows applications host OpenFlash as if it were the Flash Player
ActiveX control.

## Purpose

Applications such as IncrediMail did not open SWF files in a player. They
embedded the Flash Player ActiveX control in their own windows, configured it
through COM properties and methods, and exchanged data with it through script
and host callbacks.

OpenFlash must reproduce that hosting model closely enough for these
applications to keep working.

## Planned scope

- **COM integration** - an in-process COM server implemented in Rust.
- **ActiveX compatibility** - an embeddable control that supports the
  standard OLE embedding interfaces expected by host applications.
- **Flash Player control interfaces** - the `IShockwaveFlash` property and
  method surface used by legacy hosts.
- **Windows rendering integration** - painting into the host window, handling
  resize, focus, DPI and windowless vs windowed embedding.
- **Legacy application communication** - `fscommand`, `ExternalInterface`,
  events dispatched to the host.
- **Compatibility with applications expecting Adobe Flash ActiveX** -
  including registration and discovery behavior, which must be researched
  carefully.

## Technical direction

- Use the official `windows` / `windows-core` Rust bindings for Win32 and COM.
- Keep **all** `unsafe` code and COM plumbing in this crate; the core runtime
  stays safe and portable.
- The control embeds `openflash-runtime` through a host abstraction, not by
  linking to internal engine details.
- Support **32-bit (`i686-pc-windows-msvc`) builds**, because the target
  applications are 32-bit.
- Registration must be testable and reversible; never overwrite an existing
  Flash installation silently.
- Research open questions first: which CLSID and interface versions the host
  applications actually request, and how they react when the real Flash
  control is absent.

## Current status

**Planned.** The crate contains a placeholder for the ActiveX layer and
`IS_WINDOWS` detection. No COM object exists and nothing is registered.

## Testing requirements

- A minimal Rust host application that embeds the control and exercises its
  property/method surface.
- COM interface tests on Windows (32-bit and 64-bit).
- Painting and input tests with screenshots.
- Registration/unregistration tests.
- Later: the real applications (see [[IncrediMail Compatibility]]).

## Dependencies

- `openflash-runtime` for playback.
- `openflash-api` for `ExternalInterface` plumbing.
- Windows COM/Win32 supporting crates.

## Related pages

- [[IncrediMail Compatibility]] - the first real host application
- [[Flash Runtime APIs]] - the API surface exposed to content
- [[Architecture]] - platform isolation rules
- [[Development Roadmap]] - Phase 10
