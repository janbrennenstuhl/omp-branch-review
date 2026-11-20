# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- The Spec Kit extension moved from `spec-kit/branch-review/` to `extension/`, and its command file to `commands/run.md`. Reinstall it with `specify extension add --dev <path to the clone>/extension`. The command name `/speckit.branch-review.run` stays.
- README and docs follow the structure shared with speckit-review. New pages: `docs/installation.md` and `AGENTS.md`.
- Links point to the `jbspeakr/omp-branch-review` repository.

## [2.0.0] - 2026-11-20

First public release.

### Added

- `branch-review` skill: reviews the current branch, uncommitted work, or a pull request in an isolated worktree, and prints a local report with one verdict.
- Six read-only reviewer agents (`br-correctness`, `br-spec`, `br-security`, `br-tests`, `br-simplicity`, `br-fresh-eyes`) and the `br-verifier` agent, which tries to refute every candidate.
- `branch-review-rubric` skill with the shared evidence and priority rules.
- `branch-review-fix` skill: triages the findings, fixes the real ones with regression tests, and commits.
- Role-based model selection with fallbacks to the standard `omp` roles, and optional `judge` triage for large changes.
- Project checks: runs the test, build, and lint commands that the project documents.
- Spec Kit support: spec, plan, contracts, and constitution as review intent, plus a Spec Kit extension with an optional `after_implement` hook.
- User documentation under `docs/`.

### Changed

- Replaces the single-skill 1.x version, which was not published.
- The review complements `/speckit.converge`: it hands unbuilt work over instead of listing it.

[Unreleased]: https://github.com/jbspeakr/omp-branch-review/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/jbspeakr/omp-branch-review/releases/tag/v2.0.0
