## Decision: Build macOS on `aarch64-apple-darwin`, not `x86_64-apple-darwin`

The macOS leg of the `build` matrix runs on `macos-26` (Apple Silicon)
instead of `macos-15-intel`. The matrix stays at five targets.

## Context: Robin wants no CI jobs that target Intel Macs

The only macOS leg left after the 2026-11-19 decision was the Intel one.
Removing it without a replacement would leave the macOS `#[cfg]` arms
built by no CI job, which the "Cross-platform code" criterion in
`quality/criteria.md` forbids.

## Alternatives considered:

- **Run the leg on pushes to `main` only.** Fewer runner requests, but
  macOS breakage would show up after merge.
- **Cross-compile from Linux.** Needs no Mac runner, but cannot run the
  tests, and the 2026-09-13 decision rejected cross-compilation.
- **No macOS leg.** Leaves macOS to whatever is built on the dev host.

## Reasoning:

The platform code is selected by `target_os` or `unix`, never by
`target_arch`, so the arm64 leg compiles and lints the same macOS arms the
Intel leg did. It also runs the test suite on the architecture the dev
host uses.

## Trade-offs accepted:

- **More failed runs.** The runner shortage behind the 2026-11-19 decision
  has not cleared. In a sample taken on 2026-12-29 of recent arm64 macOS
  jobs in four other repositories, 14 of 59 were cancelled after about 15
  minutes without running. The Intel leg here lost 1 of 12. The build legs
  are not required checks, so this does not block merging; re-run the job.
- **No CI build for `x86_64-apple-darwin`.** go-udap still ships that
  target. Release packaging (OQ-3) must decide whether `udapcfg` does.

## Supersedes: `decisions/2026-11-19-drop-aarch64-apple-darwin-ci-leg.md`

Also replaces the `macos-15-intel` runner named in
`decisions/2026-09-13-native-runners-over-cross-compilation.md`. The rest
of that decision stands.
