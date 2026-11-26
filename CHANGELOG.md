# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.0] - 2026-11-26

First public release. It replaces the single-skill 1.x version, which was not published.

### Added

- `branch-review` skill: reviews the current branch, uncommitted work, or a pull request in an isolated worktree, and prints a local report with one verdict.
- Eight reviewer agents: `br-correctness`, `br-dataflow`, `br-architecture`, `br-spec`, `br-security`, `br-tests`, `br-simplicity` and `br-fresh-eyes`. None of them can edit files. `--depth quick` runs fewer of them.
- `br-verifier`, which tries to refute every candidate against the code. A candidate that it refutes is not reported.
- `branch-review-rubric` skill with the shared evidence and priority rules.
- The report: every finding has an ID (`F1`, `F2`, ...) and every simplification opportunity one as well (`S1`, ...). A **Not reported** section counts the candidates the verification removed, by reason, and `--show-dropped` lists all of them. Nothing is dropped silently.
- The review bundle: `findings.json`, `report.md` and the raw reviewer output. A copy of the files the fix step needs is saved to `.git/branch-review/<short-head>/`, which Git does not track.
- `branch-review-fix` skill: runs in a new session, triages the findings, fixes the real ones with regression tests, and commits. It takes report IDs (`F1 F3 S2`), a range (`F1-F4`), or `--skip F2`.
- Model roles: every agent asks for a review role first (`review_primary`, `review_verify`, `review_security`, `review_alt`, `review_fast`) and falls back to a standard `omp` role. `judge` triages large changes. The roles have the same names and meaning as in omp-speckit-review, so one config serves both.
- Model guidance in `docs/models.md`: a recommended config and the variations High stakes, Fastest, Open weights, Local judge and One provider only.
- Project checks: runs the test, build, and lint commands that the project documents.
- Spec Kit support: spec, plan, contracts, and constitution as review intent, plus a Spec Kit extension in `extension/` with an optional `after_implement` hook. The review complements `/speckit.converge`: it hands unbuilt work over instead of listing it.
- User documentation under `docs/`.

[Unreleased]: https://github.com/janbrennenstuhl/omp-branch-review/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/janbrennenstuhl/omp-branch-review/releases/tag/v2.0.0
