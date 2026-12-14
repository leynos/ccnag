# Developer Guide

This guide explains the contributor workflow for the generated ccnag project.

## Local Workflow

Cognitive complexity is not gated by Clippy. Clippy's `cognitive_complexity`
scores code after macro expansion, so it counts branching a macro generated,
and neither `Cargo.toml` nor `clippy.toml` enables it. Whitaker's experimental
`macro_aware_cognitive_complexity` gates it at `max_complexity = 9`,
CodeScene's ceiling. `dylint.toml` opts in with
`experimental = ["macro_aware_cognitive_complexity"]` in its `[whitaker]`
table. Fix a finding by extracting named helpers, never by raising the
threshold. A Whitaker suite installed before the lint existed (v0.2.12 or
earlier) does not register it and silently leaves the gate inactive, so rerun
`whitaker-installer` to refresh the suite after updating a checkout.

Use `make all` as the public entrypoint for formatting, linting, and tests.
`make lint` runs `make interrogate`, rustdoc, Clippy, and Whitaker. The
`interrogate` target runs interrogate 1.7.0 through the vendored
`scripts/uv_gate.py` helper (`uv_gate tool`) and requires a docstring on every
definition under `scripts` and `tests` (an `INTERROGATE_TARGETS` entry per
Python directory), printing every definition and failing on any `MISSED` row
because interrogate rounds its percentage to one decimal.
`tests/workflow_contracts/interrogate_gate_test.py` asserts that wiring and
runs the target against a stub tool. `make test` prefers `cargo nextest run`
and falls back to `cargo test` when cargo-nextest is not available.
`make check-fmt` verifies Rust formatting with `cargo fmt --all -- --check`, and
`make fmt` formats Rust sources with nightly `rustfmt` and Markdown with
`mdformat`. `make typecheck` type-checks without building via `cargo check`.
`make audit` derives the Rust workspace root with `cargo metadata`, logs
workspace member manifests, and runs `cargo audit` once from the workspace
root. PR CI skips `make audit` and the audit-only setup when `github.actor` is
`dependabot[bot]`; that keeps whole-lockfile advisories from blocking unrelated
Dependabot PRs while human PRs retain the audit gate. The compensating control
is `.github/workflows/audit.yml`, which runs weekly and can also be triggered
manually. `make coverage` uses `cargo llvm-cov` with `lld`.

The test suite runs once per pull request, in `ci.yml`'s coverage step. That
step runs the same tests `make test` runs except the doctests, which
`build-test` runs in a step of its own with
`cargo test --doc --workspace --all-features`. The repository used to carry an
`act-validation.yml` workflow that ran `make test WITH_ACT=1`, but nothing reads
`WITH_ACT` and no test is gated on Act, so that workflow ran the whole suite a
second time and was removed. The crate declares no features, so `make test`'s
`--all-features` selects the same tests as the coverage run's default.

`tests/workflow_contracts/suite_runs_once_test.py` holds the split. It reads
commands through `tests/workflow_contracts/suite_commands.py`, which splits a
command the way the shell does and decides whether it runs the suite. That
module belongs to the suite-once contract alone: no other test calls it, and no
production code depends on it. Callers pass the Makefile's default goal in, so
a bare `make` counts as a suite run only where that goal runs the suite. Extend
the reader by adding a spelling case to the contract, and prove it with a
mutation of `ci.yml` that the previous reader missed.

A bare `make` runs the Makefile's default goal, so the reader takes that goal
from the Makefile (`default_goal` in `suite_commands.py`). It applies the
`.DEFAULT_GOAL` assignments in order, as GNU make does (manual, "Other Special
Variables"). `=` and `:=` replace the value, so the last one wins. `?=` changes
nothing, because make defines `.DEFAULT_GOAL` itself, empty, before it reads a
makefile. `+=` appends a word, and an empty `+=` keeps the current value. An
empty `=` or `:=` assignment clears the value. A value of several words, which
make refuses, is not read, and the reader falls back to the first rule that is
not a special or pattern target. A tab-indented line is recipe text, not an
assignment.

`test_the_reader_agrees_with_gnu_make` pins this to make itself and not to a
reading of its manual. It runs `make -f -` with the print-database and dry-run
options on each fixture and compares the goal make settles on (the
`.DEFAULT_GOAL` line of the variable database) with the reader's. It needs GNU
make and skips, printing the reason, on a host where `make` is absent or is not
GNU make; the shared `gnu_make` fixture in
`tests/workflow_contracts/conftest.py` makes that check.

A scheduled `.github/workflows/mutation-testing.yml` workflow also runs
`cargo-mutants` via the shared reusable workflow, daily and on manual dispatch.
It is informational and does not gate pull requests. Dependabot keeps its
pinned reusable-workflow SHA current. See the user guide's "Scheduled Mutation
Testing" section for behaviour, and promote surviving mutants into new tests.

## Tooling

### Polonius borrow checker

This project compiles with the Polonius alpha analysis, the default borrow
checker on the dated nightly pinned in `rust-toolchain.toml`, so no flag
selects it. Makefile recipes and workflows that set `RUSTFLAGS` must state
every flag they need, because the environment value overrides Cargo
configuration: development recipes re-state `-D warnings` and the
build-standard flags, coverage states `-D warnings` and the `lld` link flag,
and the release workflow sets only `-Zthreads=8`. See
[the Polonius policy](polonius.md) for the borrow-centric API and audit-tag
conventions.

Generated CI and coverage workflows, plus the release workflow rendered for
applications, take their base `RUSTFLAGS` from the shared `setup-rust` action,
whose default is `-D warnings`; the release workflow sets its own `rustflags`
input, because an inherited value shadows the Linux `mold` link flag in
`.cargo/config.toml`. Library renders do not include `release.yml`. Coverage
overrides must repeat `-D warnings` alongside their `lld` linker flag. Contract
tests should assert these inputs and combined flags.

Development builds use LLVM, the default codegen backend. On Linux targets,
`.cargo/config.toml` configures clang to link with `mold` so debug builds link
quickly. Coverage generation uses `lld` because LLVM coverage tooling expects
LLVM-compatible linker behaviour.

Install `clang`, `lld`, `mold`, `python3`, and `cargo-audit` before running the
full generated workflow locally on Linux.

### Release builds

`release.yml` runs on a `v*.*.*` tag push and on `workflow_dispatch`, and
builds six targets in one matrix, each leg with a `builder`.

- **Native macOS.** `x86_64-apple-darwin` builds on `macos-15-intel` and
  `aarch64-apple-darwin` on `macos-latest`, with
  `cargo build --release --target <target>` on the nightly that
  `rust-toolchain.toml` pins. `cross` has no Docker image for Apple targets; on
  a Linux runner it falls back to host cargo, which lacks the target and stops
  with E0463, so those legs could never build there.
- **Cross for the rest.** The Linux (`x86_64`, `aarch64`), Windows GNU and
  FreeBSD legs run `cross build --release --target <target>` on
  `ubuntu-latest`, taking the nightly from `rust-toolchain.toml`: cross
  composes a malformed toolchain name (the date repeated before the host
  triple) from an explicit dated `+toolchain`.
- **Linker for the x86_64 Linux leg.** `.cargo/config.toml` names `clang` as
  that triple's linker for the development build (with mold). The `cross` image
  has gcc and no clang, so the cross step sets
  `CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_LINKER=cc`. An environment value beats
  the configuration file and `cross` forwards `CARGO_*` variables into its
  container. The development configuration is untouched.
- **No cancellation.** `fail-fast` is off, so one failing leg cannot hide
  whether the others build.
- **Dry run.** A `workflow_dispatch` builds every leg and uploads the
  artefacts, then stops: the `release` job runs only for a tag push, or for a
  dispatch on a tag ref that sets `dry-run` to `false`. A branch dispatch
  therefore never publishes. Run the dispatch on a branch before tagging; it is
  the proof that every leg builds.

`tests/workflow_contracts/release_workflow_test.py` holds these clauses: each
is proved by a mutation of a copy of the real workflow that the contract must
refuse.

### Compiler cache (sccache)

The shared `setup-rust` action gives sccache a local-disk directory under
`runner.temp` on a GitHub-hosted runner. The directory is restored with
`actions/cache` on every event and saved only on a push to `main`, so a pull
request reads the cache and never writes one.

- **One shared lane.** `ci.yml`'s `build-test` and `coverage-main.yml`'s
  `coverage-upload` both set `sccache-cache-discriminator: coverage`. The
  action's default discriminator is the job ID, which would give the two jobs
  different lanes and leave the pull-request lane without a writer. Only
  `coverage-upload` runs on a push to `main`, so it is the writer and
  `build-test` is the reader. Keep the two values equal.
- **What it warms.** The lane holds the artefacts of the coverage build, so the
  coverage step of `build-test` restores from it. The lint step compiles a
  different graph and gains almost nothing from it; measured on frankie, lint
  hit 2.5 % and the coverage step hit 100 %.
- **`expect-cache: any`.** A GitHub-hosted job accepts whichever cache backend
  the runner offers, so the input is set explicitly.
- **`release.yml` disables it.** The release job builds with `cross` inside a
  container that receives neither `RUSTC_WRAPPER` nor `SCCACHE_PATH`, so
  sccache is switched off there with `use-sccache: 'false'`. The contract
  `tests/workflow_contracts/sccache_lane_test.py` holds all three clauses
  (`expect-cache`, the shared discriminator, and the release switch) by action
  name and inputs, never by a revision.

## Spelling policy

Markdown uses en-GB-oxendict spelling enforced by `make spelling`, which runs
the `typos-config-builder` gate pinned in the `Makefile`. The gate regenerates
`typos.toml` from the live estate-wide shared dictionary and the narrow
repository overlay in `typos.local.toml` on every run, then checks maintained
Markdown prose. The tracked `typos.toml` is a build artefact: it is never
drift-checked in CI, so a shared-dictionary update lands on the next run
without a follow-up commit here. Add narrow repository exceptions to
`typos.local.toml` and re-run `make spelling`.

The builder requires Python 3.14, so the `Makefile` runs it with
`uv tool run --python 3.14`, whatever interpreter the rest of the repository
uses. `uv` downloads Python 3.14 when it is missing. Contributors who disable
interpreter downloads must install Python 3.14 before running `make spelling`.
The `interrogate` target, by contrast, passes no `--python` option, because the
repository does not select an interpreter for it.

### Security audit ignores

Security audit jobs may set `CARGO_AUDIT_IGNORES` for narrowly scoped RustSec
advisories that affect unused or tooling-only dependency paths. Keep each
ignore tied to a documented runtime impact analysis, and remove it when the
affected dependency leaves the graph or the project starts using the advised
runtime path.

## Workflow pins and Dependabot

Dependabot owns the upgrade of GitHub Actions and reusable workflows, including
calls into `leynos/shared-actions`. Contract tests that assert a caller's exact
commit SHA create a lockstep dependency: every time Dependabot opens a bump PR,
the test fails until a human edits the pinned constant to match. That defeats
the purpose of automated dependency updates and turns a routine bump into a
manual chore.

The narrow `RUSTFLAGS_PASSTHROUGH_REVISION` exception applies only while no
independent capability probe can establish that the shared `setup-rust` action
accepts the required `rustflags` input. In that case, assert the first revision
that provides the capability and document this boundary beside the test. Remove
the literal revision assertion once an independent capability probe is
available.

Contract tests may still verify the *shape* of a reusable-workflow caller. They
must not verify the specific SHA value.

- Do assert the workflow references the correct reusable workflow path.
- Do assert the ref is pinned to a full 40-character commit SHA, not a
  mutable branch such as `main` or `rolling`.
- Do assert the expected `on:` triggers, least-privilege `permissions:`, and
  the inputs the caller relies on.
- Do not hard-code the current SHA value as an expected string. Match it with
  a pattern instead.
- Do not fail a test purely because Dependabot bumped the pinned SHA.

```python
import re

SHA_RE = re.compile(r"^[0-9a-f]{40}$")

def test_uses_pinned_full_sha(caller_step):
    ref = caller_step["uses"].split("@")[-1]
    assert SHA_RE.match(ref), f"expected a 40-hex commit SHA, got {ref!r}"
```

If a workflow's behaviour genuinely depends on a feature only present from a
particular commit onwards, express that as a comment or a changelog note, not
as a test assertion on the SHA string. The sole exception is the
`RUSTFLAGS_PASSTHROUGH_REVISION` boundary above: until an independent probe can
confirm that `setup-rust` supports `rustflags`, document and assert the first
capable revision. Remove that literal revision assertion once the probe exists.

## Workflow contracts

`make test-workflow-contracts` runs the tests under
`tests/workflow_contracts/`, which parse the GitHub workflow files and assert
the mechanisms they must contain (for example, that no workflow runs the suite
outside the coverage step and that `build-test` runs the doctests). The target
needs `uv` and `python3` on `PATH`, because it runs the contract tests through
the vendored `scripts/uv_gate.py` helper, offline first, with at most one
online attempt when the tools are not cached yet:

```sh
python3 scripts/uv_gate.py tool --python 3.13 --from 'pytest==9.2.0' \
  --with 'pyyaml==6.0.3' -- pytest tests/workflow_contracts -q
```

The Makefile pins `pytest` and `pyyaml` (`PYTEST_VERSION`, `PYYAML_VERSION`).
The helper needs `python3` 3.9 or newer on `PATH` and finds `uv` there; the
Makefile has no `UV` override. No project environment or extra install is
required. Run it after editing anything under `.github/workflows/`; CI runs it
in `build-test` after the spelling check, and the contract fails the build if a
workflow loses a mechanism it depends on.

## The build standard

Development, test, lint, and typecheck builds use the parallel `rustc` frontend
(`-Zthreads=8`) and, on Linux, the `mold` linker (`-Clink-arg=-fuse-ld=mold`).
These are defaults in `.cargo/config.toml`, which Cargo discovers on its own,
so a bare `cargo build` gets them. `mold` ships for Linux only, so the linker
flag lives in a Linux-only table and macOS and Windows keep their platform
linker. Cargo selects one `rustflags` source rather than merging them, so every
source repeats the same flags apart from the linker.

An assigned `RUSTFLAGS` replaces the configuration's flags, so the Makefile
recipes that set it compose the standard's flags onto any inherited value (CI's
`setup-rust` exports one). Two builds are deliberately excluded: coverage
assigns `RUSTFLAGS` without the fast flags, because a measurement should not
depend on them, and the release recipe and workflow keep the platform linker,
because they assign `RUSTFLAGS` (even an empty value displaces the
configuration). Cargo has no per-profile `rustflags`, so a direct
`cargo build --release` takes the configuration's flags unless `RUSTFLAGS` is
assigned too.

On Linux, install `mold` before building: the configuration names it, so a
build without it fails at link time. CI installs it through `setup-rust`'s
`install-mold` input. `tests/build_standard_contract.rs` holds the standard. It
reads the configuration sources, the commands `make -n` prints for each
development target on a Linux host and a macOS host (each keeping the caller's
own `RUSTFLAGS`) and for each coverage and release target on a Linux host, and
the `setup-rust` steps of the CI workflows (each must pass `install-mold`), so
a flag lost through a recipe or workflow edit fails there.
`tests/workflow_contracts/build_standard_test.py` reads the same workflows as
YAML, so a `setup-rust` step is judged by its own mapping: the action must be
named whole at a commit SHA and `install-mold: 'true'` must sit under `with:`
(a key beside `uses:` does not count). The release workflow ships from the
platform linker and is left out.
`tests/workflow_contracts/coverage_backend_test.py` reads `make -n coverage`
and requires the `cargo llvm-cov` command to assign
`CARGO_PROFILE_DEV_CODEGEN_BACKEND=llvm`. Run both with
`make test-workflow-contracts`. The decision is recorded in
[ADR 001](adrs/adr-0001-rust-build-standard.md).

CI also installs `clang` and `lld` through `setup-rust`'s `install-clang-lld`
input, which installs both on Linux and fails the job unless `clang` and
`ld.lld` resolve on `PATH`; the workflows carry no hand-rolled `apt-get` step.
Both inputs skip with a notice on other platforms and set no linker flag, so
`.cargo/config.toml` and the coverage step's environment still choose which
linker runs. `tests/linker_provisioning_contract.rs` reads the parsed
`setup-rust` step of each CI workflow and asserts both inputs are `'true'` and
that no step installs a linker by hand.

### Development build footprint

The development profile sets `incremental = false` and `debug = 0` in
`Cargo.toml`, so a dev build keeps no incremental state or debug information
and the target directory stays small. To debug, set
`CARGO_PROFILE_DEV_DEBUG=true`; to rebuild incrementally, set
`CARGO_INCREMENTAL=1`. `.cargo/config.toml` also sets
`[unstable] embed-metadata = false`, the native Cargo key for nightlies from
2026-07-31, so Cargo coordinates metadata output itself. No raw rustc metadata
flags are used, and the pin is not moved to suit the key.
`tests/workflow_contracts/build_footprint_test.py` holds all three settings.

### Cranelift

LLVM is the default codegen backend: the estate standard dropped Cranelift,
with review due 14 May 2027 (see the
[concordat decision record](https://github.com/leynos/concordat/blob/main/docs/adrs/adr-0004-cranelift-is-not-part-of-the-rust-build-standard.md)).
The Cranelift selection in `.cargo/config.toml` is commented out. To opt in,
pass `--config 'profile.dev.codegen-backend="cranelift"'`; Cranelift does not
unwind, so no test may rely on a caught panic under it. An inherited
`CARGO_PROFILE_*_CODEGEN_BACKEND` can still select it. Coverage selects LLVM
explicitly (`CARGO_PROFILE_DEV_CODEGEN_BACKEND=llvm`), because instrumentation
needs it, and release builds use the release profile.

## YAML lint

`make lint` runs `make yamllint` and `make actionlint` as prerequisites.
`make yamllint` runs `yamllint --strict` over every tracked `.yml` and `.yaml`
file, reading `.yamllint.yml`, which extends the estate base
`.yamllint-estate.yml` (a verbatim copy of the estate canon; do not edit it).
The base ignores Helm chart templates (`**/charts/**/templates/`), so a tracked
file there is passed to yamllint but not checked, and a local `ignore` in
`.yamllint.yml` replaces that entry rather than adding to it. Run it from the
repository root, because yamllint resolves `extends` against the current
directory. `make actionlint` checks the GitHub Actions workflows, accepting the
runner labels in `.github/actionlint.yaml`, and runs ShellCheck over their Bash
and `sh` `run:` scripts when it is on `PATH` (it skips PowerShell steps).

Install the tools locally at the versions CI uses:
`uv tool install yamllint==1.38.0`, and the `actionlint` 1.7.12 and
`shellcheck` 0.11.0 release binaries (a package manager's builds can differ and
change what the lint reports). CI installs the same pinned versions with the
`install-yaml-lint` action of `leynos/shared-actions` before it runs
`make lint`. The `YAMLLINT` and `ACTIONLINT` variables name the commands when
they are not on `PATH`.
