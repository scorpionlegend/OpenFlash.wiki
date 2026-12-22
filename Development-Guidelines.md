> [[Home]] · [[Project Overview]] · [[Architecture]] · [[Runtime Components]] · [[Development Roadmap]] · [[Testing and Compatibility]] · **Development Guidelines**

# Development Guidelines

Rules for contributing to OpenFlash. They exist to keep the runtime correct,
secure, portable and honest.

## Toolchain

- Stable Rust, edition 2024. The minimum supported Rust version is declared in
  the workspace `Cargo.toml`; see the [MSRV policy](#msrv-policy) below.
- `rustfmt` and `clippy` are required; CI enforces both.

## MSRV policy

OpenFlash declares a Minimum Supported Rust Version (MSRV) in the workspace
`Cargo.toml` (`[workspace.package] rust-version`), and every crate inherits it.
The current MSRV is **1.85**, the first Rust release with edition 2024 support.

Rules:

- The MSRV is an intentional floor: the code must build with it. A dedicated
  CI job runs `cargo check --workspace --all-targets` with the exact MSRV
  toolchain.
- `rust-toolchain.toml` pins the **development** toolchain to stable. It does
  not define the MSRV; the CI job overrides it with `cargo +<version>`.
- Raising the MSRV requires a concrete reason: a language feature, a crate
  edition, or a dependency that needs it. It happens deliberately in a
  dedicated commit that updates `Cargo.toml`, the CI job, the README and this
  page.
- The MSRV is never raised routinely just because a new stable release exists.
- New dependencies must build with the MSRV. Prefer versions that declare a
  compatible `rust-version`; a dependency that forces a bump is a reason to
  discuss the bump first.
- MSRV regressions are bugs: fix the code or revert the change, never silently
  raise the floor.

## Style

- Run `cargo fmt --all` before committing.
- Clippy must pass with `-D warnings`.
- Public items get rustdoc comments explaining behavior, not restating names.
- Prefer clear names and small modules over clever abstractions.
- Keep crate boundaries meaningful: if code does not belong to a component,
  do not put it there.

## Error handling

- Fallible APIs return `openflash_core::Result<T>`.
- Errors carry context: what failed, and where (tag offset, frame number,
  opcode) when possible.
- **No panics on untrusted input.** `unwrap`/`expect`/indexing are only
  acceptable where an invariant is proven locally or in tests.
- `NotYetImplemented` is an honest error for unimplemented features - it is
  better than a fake success.

## Safety and platform isolation

- The core crates must stay portable and free of `cfg(windows)` logic.
- Windows/COM code belongs in `openflash-windows`, behind `cfg(windows)`.
- `unsafe` requires a `// SAFETY:` comment explaining the invariant. Prefer
  safe wrappers from the `windows` crate over raw FFI.
- Never link the runtime against another Flash implementation.

## Dependencies

Third-party supporting libraries are allowed when they clearly help and are
not another Flash runtime. Before adding one:

1. Check the license is compatible with MIT.
2. Check it is maintained and reasonably small.
3. Document why it is needed in the pull request.
4. Prefer the standard library first.

CI enforces this with `cargo deny check` (configuration in `deny.toml`):
RustSec advisories, an MIT-compatible license allowlist, duplicate-version
and wildcard bans, and crates.io-only sources.

## Testing

- Every change includes tests, or explains why it cannot.
- Bug fixes start with a failing regression test.
- Parsers need malformed-input tests; VMs need conformance tests; graphics
  need golden images.
- CI must be green before merging.

## Documentation and honesty

- The wiki is the design source of truth; rustdoc is the code source of
  truth.
- Update the wiki page and component `STATUS` when behavior changes.
- **Never claim functionality that is not implemented.** Stubs say so.

## Architecture rules

- Dependencies point from components to `openflash-core`, never the reverse.
- `openflash-runtime` is the composition root.
- `openflash-windows` depends on the runtime, never the other way around.
- One project, one repository: runtime components live in this workspace,
  documentation lives in this wiki.

## Commits and pull requests

- Keep commits focused and messages imperative ("Add SWF header parser").
- Fill in the pull request template: what changed, why, and how it was tested.
- Link the relevant roadmap checklist item or issue.
- Do not mix unrelated refactors with behavior changes.

## Licensing

OpenFlash is MIT-licensed. By contributing you agree that your contributions
are licensed under the same terms. Only submit code and assets you have the
right to use.

## Related pages

- [[Testing and Compatibility]] - the test strategy
- [[Architecture]] - the crate layout these rules protect
- [[Development Roadmap]] - what to work on next
