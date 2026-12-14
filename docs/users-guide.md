# User Guide

This guide explains how to use the generated ccnag project after rendering it
from the template.

## Generated Tooling

Generated projects use Rust 2024, a pinned nightly toolchain, strict lint
settings, and documented starter code. Library projects render `src/lib.rs`.
Application projects render `src/main.rs`, `src/lib.rs`, release automation, and
`[package.metadata.binstall]` metadata for binary installation.

This project uses the Polonius alpha borrow checker, the default on its dated
nightly toolchain, so no flag selects it. Wherever the Makefile and workflows
override `RUSTFLAGS`, development recipes re-state `-D warnings` and the
build-standard flags, coverage states `-D warnings` and the `lld` link flag,
and the release workflow sets only `-Zthreads=8`. See the
[Polonius policy](polonius.md) before changing the toolchain or borrow-centric
APIs.

Development builds use LLVM, the default codegen backend. On Linux targets,
`.cargo/config.toml` configures clang to link with `mold` so local debug builds
link quickly. Coverage generation uses `lld` instead because LLVM coverage
tools expect LLVM-compatible linker behaviour.

### Build standard

Development builds (`make test`, `make lint`, `make typecheck` and the debug
build) use the parallel `rustc` frontend (`-Zthreads=8`), and on Linux the
`mold` linker. Install `mold` and `clang` before building on Linux: the
configuration names them, so a build without them fails at link time.

The flags live in `.cargo/config.toml`, but Cargo applies exactly one
`rustflags` source and an assigned `RUSTFLAGS` replaces every configuration
source. The Makefile therefore restates the flags in each recipe and keeps any
`RUSTFLAGS` you set, appending the standard flags after yours. Two builds are
held out on purpose:

- `make coverage` assigns its own flags, links with `lld` and selects the LLVM
  backend (`CARGO_PROFILE_DEV_CODEGEN_BACKEND=llvm`), because Cranelift cannot
  instrument code and a measurement should not depend on the fast flags.
- `make release` keeps your `RUSTFLAGS` and adds only the warning deny, so a
  shipped artefact links with the platform linker. A bare
  `cargo build --release` is different: it takes the configuration's flags
  unless you assign `RUSTFLAGS` yourself, for example
  `RUSTFLAGS="" cargo build --release`.

See [ADR 001](adrs/adr-0001-rust-build-standard.md) for the reasoning.

### Development build footprint

Development builds keep no incremental compilation state and no debug
information by default: `Cargo.toml` sets `incremental = false` and `debug = 0`
in `[profile.dev]`, so `target/` stays small. `.cargo/config.toml` also sets
`[unstable] embed-metadata = false`, the native Cargo key that makes Cargo
coordinate metadata output itself on dated nightlies from 2026-07-31.

A debugger sees no source-level debug information in a default build. To debug,
run Cargo with `CARGO_PROFILE_DEV_DEBUG=true`; to rebuild incrementally, set
`CARGO_INCREMENTAL=1`.

## Validation and Environment Policy

This project denies `unknown_lints`, `renamed_and_removed_lints`,
`unsafe_code`, and `missing_docs`. Rustdoc denies `missing_crate_level_docs`,
`broken_intra_doc_links`, `private_intra_doc_links`, `bare_urls`,
`invalid_html_tags`, `invalid_codeblock_attributes`, and `unescaped_backticks`.
Clippy denies `missing_assert_message` and uses `disallowed_methods` to reject
direct calls to process-environment readers, iterators, and mutation functions.
Warnings are validation failures; these policies are not advisory.

Code that depends on environment variables must receive `mockable::Env` (or a
narrow equivalent closure) as a dependency. The production composition root
constructs `mockable::DefaultEnv`, while tests use `mockable::MockEnv`.
In-process tests must not mutate the process environment or serialize mutation
behind `Mutex`, `OnceLock`, or `serial_test`. The only mutation exception is an
end-to-end test using `assert_cmd`: `Command::env` and `Command::env_clear`
configure the isolated child process, not the test harness.

`make lint` first runs `make interrogate`, which needs `uv` and requires a
docstring on every Python definition under `tests`, then builds documentation
with Rustdoc warnings denied before running Clippy and Whitaker. `make test`
exports warning-denial flags to the selected test runner and separately runs
all-feature workspace doctests with Rustdoc warnings denied. A warning from
normal tests, the documentation build, or a doctest therefore fails the command.

### Migrate an Existing Project

1. Copy the current `[lints.clippy]`, `[lints.rust]`, and `[lints.rustdoc]`
   policy into each package manifest, or opt every workspace member into
   equivalent workspace lints.
2. Add the current `disallowed-methods` entries to the workspace-root
   `clippy.toml`.
3. Update the Makefile so `make lint` passes mandatory `RUSTDOCFLAGS` to
   `cargo doc` and `make test` passes them to workspace doctests. Preserve
   mandatory flags when appending inherited flags.
4. Declare the current `mockable` dependency, refactor direct `std::env` reads
   behind an injected `mockable::Env`, and replace in-process environment
   mutation with `mockable::MockEnv`. Wire the environment adapter at the
   composition root and construct `mockable::DefaultEnv` only in production.
5. Update contributor guidance in `AGENTS.md` to document the injection
   boundary and the `assert_cmd` child-process exception.
6. Add diagnostic messages to assertions and crate/module/public-item
   documentation where the denied lints require it.
7. Run `make check-fmt`, `make lint`, `make typecheck`, and `make test`. Fix
   every warning rather than suppressing or downgrading it.

## Makefile Targets

The generated `Makefile` exposes these public targets:

- `make all` runs formatting checks, linting, tests, and spelling checks.
- `make check-fmt` verifies Rust formatting.
- `make fmt` formats Rust and Markdown sources.
- `make lint` checks Python docstring coverage with `make interrogate` (it needs
  `uv`; the run fails on any undocumented definition), builds documentation,
  then runs Clippy and Whitaker, with every warning denied.
- `make typecheck` type-checks the workspace without building.
- `make test` runs `cargo nextest run` when cargo-nextest is installed and
  falls back to `cargo test` otherwise. It denies warnings in normal tests and
  in the separate all-feature workspace doctest run.
- `make build` builds the debug target.
- `make release` builds the release target.
- `make coverage` writes `lcov.info` using `cargo llvm-cov` and `lld`.
- `make audit` derives the Rust workspace root with `cargo metadata` and runs
  `cargo audit` once from that root. In PR CI, Dependabot runs skip
  `make audit` and the audit-only setup when `github.actor` is
  `dependabot[bot]`, so whole-lockfile advisories do not block unrelated
  dependency updates. Human PRs still retain the audit gate, and
  `.github/workflows/audit.yml` runs weekly and can also be triggered manually
  as the compensating control.
- `make markdownlint` checks Markdown files and also runs `make spelling`.
- `make spelling` runs the pinned `typos-config-builder` gate. It regenerates
  `typos.toml` from the live shared dictionary and the `typos.local.toml`
  overlay, then checks Markdown prose. The tracked `typos.toml` is never
  drift-checked in CI. The builder needs Python 3.14, so the target runs it with
  `uv tool run --python 3.14`; `uv` downloads that interpreter when it is
  missing, and environments that forbid downloads must provide Python 3.14.
- `make nixie` validates Mermaid diagrams.

Install `clang`, `lld`, `mold`, `python3`, and `cargo-audit` before running the
full generated workflow locally on Linux.

## Scheduled Mutation Testing

Generated projects include `.github/workflows/mutation-testing.yml`, a
scheduled GitHub Actions workflow that runs mutation testing with
`cargo-mutants`. It is a thin caller of the shared `leynos/shared-actions`
`mutation-cargo` reusable workflow.

Mutation testing measures test-suite quality. It introduces small changes
(mutants) into the source and confirms the tests fail in response. A surviving
mutant marks a code path the tests do not meaningfully exercise, so promote it
into a new test rather than ignoring it.

The workflow runs on a daily schedule (09:15 UTC by default) and can also be
started manually from the **Actions** tab with **Run workflow**. Scheduled runs
mutate only files changed within the detection window, so routine runs stay
fast; a manual dispatch mutates the whole crate, fanned out across shards.
Because the runs are scheduled rather than gating pull requests, they surface
coverage gaps without slowing day-to-day CI, and they do not block merges.

When adopting the workflow in a new repository, stagger the cron slot: pick an
unclaimed daily time to avoid concurrent runs across related repositories. The
`mutation` job runs with a least-privilege token (`contents: read` plus
`id-token: write` for workflow-source resolution).

Results land in the run's job summary: a final job posts per-target outcome
counts and a table of surviving mutants, and each shard uploads its
`mutants.out/` directory as a `mutation-report-*` artefact. When nothing
relevant changed, the run writes a skip message and finishes in seconds.
Surviving mutants and timeouts are informational and leave the run green, so a
red run means something actually broke — a usage error, an already-failing test
baseline, or an internal error. Watch for those through GitHub's notifications
for failed scheduled runs.

## CodeScene Coverage

`.github/workflows/coverage-main.yml` measures coverage on every push to
`main`, advances the coverage ratchet baseline that pull requests compare
against, and uploads the report to CodeScene. It can also be started from the
**Actions** tab with **Run workflow**; that is how a merge made by the
Dependabot automerge workflow gets measured, since such a merge fires no push
event.

The upload runs only when both hold:

- the repository has a `CS_ACCESS_TOKEN` secret. A
  `Check CodeScene token availability` step reports whether it exists, and
  without it the upload step is skipped rather than failing the run;
- the run is on `refs/heads/main`. A dispatch from any other branch measures
  coverage but uploads nothing, because CodeScene analyses `main` alone.

The token is passed to the upload action as its `access-token` input. The
action binds it to `CS_ACCESS_TOKEN` in the environment of its upload step
alone and never writes it to `$GITHUB_ENV`, so later steps do not receive it.
The uploader pins its own CLI, so no checksum variable is read. Pull requests
never contact CodeScene.
