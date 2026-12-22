> [[Home]] · [[Project Overview]] · [[Architecture]] · [[Runtime Components]] · [[Development Roadmap]] · [[Testing and Compatibility]] · [[Development Guidelines]]

# Flash Runtime APIs

Component page for the `openflash-api` crate - the API surface that ActionScript and host applications see.

## Purpose

Flash content does not run in a vacuum. It calls the player's runtime APIs:
creating display objects, listening for events, reading input, starting
timers, storing data, making network requests, parsing XML and talking to the
host application. This crate models that surface and its security rules.

## Planned scope

- **Display APIs** - the display list, stage, clips, text fields and related
  classes.
- **Event APIs** - event dispatch, listeners, phases and the event queue.
- **Keyboard and mouse input** - focus, key state, mouse position and button
  states.
- **Timers** - frame-driven and wall-clock timers with deterministic test
  support.
- **Local storage** - `SharedObject`-style persistence with explicit paths
  and quotas.
- **Networking** - URL loading, request/response objects, sockets and
  cross-domain behavior.
- **XML support** - the XML/XMLList APIs used by older content.
- **External interface** - the bridge between ActionScript and the host
  application (`ExternalInterface`, `fscommand`).
- **Security and sandboxing** - local vs network sandboxes, permission
  prompts, cross-domain policy checks.

## Technical direction

- The API is the only bridge between the VMs and the engines; native methods
  are thin and delegate to Rust services.
- Every capability that touches the outside world (files, network, host)
  goes through an explicit policy object, so tests can run locked down and
  hosts can grant or deny capabilities.
- Host applications talk to the runtime through a `HostApplication` trait,
  implemented by the CLI now and by the Windows ActiveX layer later.
- Deterministic time and randomness are injected, never read from the
  environment inside the core.

## Current status

**Planned.** The crate is a documentation stub reporting `Planned`.
No API classes exist.

## Testing requirements

- Per-API conformance tests with ActionScript test scripts.
- Network tests against a local test server.
- Security tests: sandbox violations must be denied, not silently allowed.
- Event ordering and timer determinism tests.

## Related pages

- [[ActionScript Virtual Machines]] - callers of these APIs
- [[Windows Compatibility]] - host bridge implementation
- [[Timeline Engine]] - event ordering with frames
- [[Development Roadmap]] - Phase 9
