# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `br-correctness` reads the branch history first, probes inputs that almost match a new condition, follows changed errors to the final outcome in their consumers, reports documentation and comments the change made false, and checks the change against the project rules in `rules.md`.
- `br-security` compares the value each check reads with the value the protected step uses, and reports weakened lint rules, scanner rules, guard tests, and shared redaction or validation helpers.

### Changed

- A review in which `Security` did not finish can no longer end in APPROVE.
- `br-verifier` no longer refutes a candidate on a protected subject only because the behavior is deliberate. The author gets it as a question.
- Failed reviewers are retried one at a time.

## [2.0.0] - 2026-11-20

First public release.

### Added

- `branch-review` skill: reviews the current branch, uncommitted work, or a pull request in an isolated worktree, and prints a local report with one verdict.
- Six read-only reviewer agents (`br-correctness`, `br-spec`, `br-security`, `br-tests`, `br-simplicity`, `br-fresh-eyes`) and the `br-verifier` agent, which tries to refute every candidate.
- `branch-review-rubric` skill with the shared evidence and priority rules.
- `branch-review-fix` skill: triages the findings, fixes the real ones with regression tests, and commits.
- Role-based model selection with fallbacks to the standard `omp` roles, and optional `judge` triage for large changes.
- Project checks: runs the test, build, and lint commands that the project documents.
- Spec-kit support: spec, plan, contracts, and constitution as review intent, plus a spec-kit extension with an optional `after_implement` hook.
- User documentation under `docs/`.

### Changed

- Replaces the single-skill 1.x version, which was not published.
- The review complements `/speckit.converge`: it hands unbuilt work over instead of listing it.

[Unreleased]: https://github.com/jbspeakr/branch-review/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/jbspeakr/branch-review/releases/tag/v2.0.0
