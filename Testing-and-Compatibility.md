> [[Home]] · [[Project Overview]] · [[Architecture]] · [[Runtime Components]] · [[Development Roadmap]] · **Testing and Compatibility** · [[Development Guidelines]]

# Testing and Compatibility

How OpenFlash decides whether something actually works.

## Philosophy

Compatibility with Flash cannot be assumed - it must be measured. A feature
is only "working" when a test demonstrates it, and a component only becomes
`Experimental` or `Complete` when the evidence exists. This wiki and the code
follow the same rule.

## Test levels

| Level | What it checks | Where it runs |
| --- | --- | --- |
| **Unit tests** | Individual parsers, types, opcodes, geometry | `cargo test`, every crate |
| **Integration tests** | Component-to-component behavior | Workspace tests |
| **Golden images** | Rendered frames match stored references | Headless renderer |
| **Golden media** | Decoded PCM samples and video frame checksums | Headless decoders |
| **Conformance tests** | ActionScript behavior against expected results | VM test harness |
| **Fuzzing** | Malformed SWF/ABC/media never panics or hangs | `cargo-fuzz` targets |
| **Real-world tests** | Actual applications and content run correctly | Windows VMs / corpus runs |

## The SWF corpus

Compatibility work needs content. The corpus will be organized by:

- SWF version and compression type.
- Feature coverage (shapes, text, masks, audio, video, AVM1, AVM2).
- Origin and license/usage permission for every file.

Only content that may legally be used for testing is accepted. Each entry is
hashed and catalogued with its expected result, so runs are reproducible.

## Compatibility matrix

A living matrix tracks:

- **Runtime feature** (for example "AVM1 `gotoAndPlay`", "radial gradient",
  "MP3 event sound") with a status and the test that proves it.
- **Application** (IncrediMail 2.0/2.5 and later general Flash applications)
  with version, environment and pass/fail/known-issue results.

The matrix is the single source of truth for compatibility claims in the
README and wiki.

## Current CI

The GitHub Actions workflow in `.github/workflows/ci.yml` runs on Windows and
Ubuntu for every push and pull request:

- `cargo fmt --all -- --check`
- `cargo clippy --workspace --all-targets -- -D warnings`
- `cargo build --workspace`
- `cargo test --workspace`

Three further jobs enforce project policy:

- **MSRV** - builds with the declared minimum Rust version (see
  [[Development Guidelines]] for the MSRV policy).
- **Dependency and license audit** - `cargo deny check` against the RustSec
  advisory database, the license allowlist, duplicate/wildcard bans and
  trusted sources, configured in `deny.toml`.
- **Benchmark compilation** - `cargo bench --no-run` keeps the criterion
  harness building; benchmark results are compared locally.

Planned additions: fuzzing jobs, benchmark result tracking, golden-image
comparisons and compatibility corpus runs.

## Reporting compatibility bugs

A good report contains:

1. The smallest content that reproduces it.
2. What OpenFlash did and what Flash did instead.
3. SWF version, ActionScript version and relevant APIs.
4. Logs with offsets or frame numbers where possible.

## Current status

CI is set up and green on the scaffold. The SWF parser has unit, integration
and mutation tests plus a `cargo-fuzz` harness, but there is still no
real-world SWF corpus, golden-image testing or compatibility matrix data.

## Related pages

- [[Development Roadmap]] - testing requirements per phase
- [[Development Guidelines]] - what a change must include
- [[Runtime Components]] - per-component status
