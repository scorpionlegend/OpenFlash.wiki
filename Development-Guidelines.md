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

## Performance and benchmarks

- Performance changes need numbers: run or add a benchmark before optimizing.
- Benchmarks live in each crate's `benches/` directory and use `criterion`
  (`cargo bench -p <crate>`).
- CI compiles benchmarks (`cargo bench --no-run`) but does not run them;
  results are compared locally against criterion baselines.
- A benchmark must measure a real path (a parser, a VM opcode, a rasterizer
  primitive, a per-frame operation) with representative inputs, plus
  pathological inputs for parsers.
- Record before/after numbers in the pull request when a change claims to
  affect performance.
- Never present a performance claim without a measurement.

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

## Versioning

OpenFlash follows [Semantic Versioning 2.0.0](https://semver.org/). All crates
share one version, declared once in `[workspace.package] version`, and are
released together in lockstep.

- Pre-1.0 (`0.y.z`): a minor bump (`0.y`) may contain breaking changes; a
  patch bump (`0.y.z`) contains only fixes and backwards-compatible changes.
- From 1.0 on: strict SemVer - major for breaking changes, minor for features,
  patch for fixes.
- Pre-releases use identifiers such as `0.2.0-alpha.1`, `-beta.1`, `-rc.1`.
- The OpenFlash version is not a Flash Player version and says nothing about
  Flash compatibility; that is tracked separately in the compatibility
  matrix.
- Path dependencies pin the same version
  (`openflash-core = { version = "0.1.0", path = ... }`) and are bumped
  together with the workspace version.
- Every release is recorded in `CHANGELOG.md` (Keep a Changelog format).
- Released versions are immutable: never re-tag or edit a published release;
  publish a new patch instead.

## Release process

1. Make sure `main` is green in CI (format, clippy, tests, MSRV, cargo-deny).
2. Update `CHANGELOG.md`: move `Unreleased` entries into a new version section
   with the release date.
3. Bump `[workspace.package] version` and the `[workspace.dependencies]` path
   requirements, then run `cargo check` to refresh `Cargo.lock`.
4. Update anything that reports status or versions (README, wiki).
5. Commit the release preparation, open a pull request and merge it.
6. Tag the merge commit and push the tag:
   `git tag -a v0.2.0 -m "OpenFlash 0.2.0"` then `git push origin v0.2.0`.
7. The Release workflow tests the tag and creates a **draft** GitHub Release
   with the Windows x64 artifact.
8. Review the generated notes against `CHANGELOG.md`, then publish the draft.

No crate is published to crates.io as part of a release; the workspace crates
ship as part of the runtime binary. If that changes, it gets its own
documented process.

## Licensing

OpenFlash is MIT-licensed. By contributing you agree that your contributions
are licensed under the same terms. Only submit code and assets you have the
right to use.

## Related pages

- [[Testing and Compatibility]] - the test strategy
- [[Architecture]] - the crate layout these rules protect
- [[Development Roadmap]] - what to work on next
