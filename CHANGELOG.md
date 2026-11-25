# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- The report has a **Not reported** section. It counts the candidates the verification removed, by reason, and names each dropped P0 to P2 candidate with its location and reason. `--show-dropped` lists all of them. Dropped items in `findings.json` carry a `drop_reason`.
- The report's `local://` references are Markdown links, which omp makes clickable in terminals with hyperlink support. The `Bundle:` line also prints the bundle's directory on disk, for use outside omp and in later sessions.
- The review writes the printed report to `report.md` in the bundle.
- The review saves the files the fix step needs to `.git/branch-review/<short-head>/`, with a `run.json`. Git does not track them, and every worktree shares them. The 20 newest copies are kept.
- `branch-review-fix` runs in a new session. It takes a short head (`/skill:branch-review-fix 4f2a91c F1`), a bundle directory, or no argument, and then finds the newest review of the current branch. The report's `Fix:` line uses the short head.
- Every reported finding has an ID (`F1`, `F2`, ...) and every simplification opportunity one as well (`S1`, ...). `findings.json` stores it as `report_id`. The report ends with the fix command for its P0 and P1 findings.
- `branch-review-fix` takes report IDs: `F1 F3 S2`, a range `F1-F4`, or `--skip F2`. An unknown ID stops the run.
- `br-dataflow`, a new reviewer. It follows each value the change adds or alters from every writer to every reader. It reports readers that expect another form, old data that the new code mishandles, checks that guard another value than the one used, changed errors that alter what a consumer returns, and facts stored twice.
- `br-architecture`, a new reviewer. It checks the change against the project's binding rules, accepted decisions, declared boundaries, and existing concepts and mechanisms, and reports documentation and comments the change made false. `br-correctness` no longer judges architectural fit.
- `br-correctness` reads the branch history first and probes inputs that almost match a new condition.
- `br-security` reports weakened lint rules, scanner rules, guard tests, and shared redaction or validation helpers.

### Changed

- Reviews no longer depend on your everyday `default` role or its effort. Correctness, Spec, Data flow and Architecture ask for the new `review_primary` role first, then `default`, and no longer `slow`. Every config in `docs/models.md` sets `review_primary` with a fixed effort (recommended: GPT 6.2 Sol `:medium`) and no longer sets `default` or `slow`. Auto reasoning lets the effort change on every call, so two reviews, or a review and an eval run, could not be compared. If you use the recommended config, add `review_primary` with the model you had on `default`. The same role name serves speckit-review.
- New model guidance, with one source in `docs/models.md`. `review_primary` is the workhorse (recommended: GPT 6.2 Sol `:medium`) and Claude Opus 5.5 `:high` the exception, used only by the verifier (`review_verify`) and the security reviewer (`review_security`). Claude Sonnet 5.5 serves `review_alt` and Gemini 4 Hydrogen `review_fast`. The variations are High stakes, Fastest, Open weights, Local judge and One provider only, and each one also serves speckit-review. Open weights puts every seat on a downloadable model through OpenRouter: DeepSeek V4.1 Flash 1017 for `review_primary`, Kimi K3.1 Pro for `review_verify` and `review_security`, GLM-5.3 for `review_alt` and GLM-5.3 Flash for `review_fast`, and the local winnow:e4b as `judge`. TypeSafe Jev 1.14 is the recommended `judge`, with Gemini Decision 1 and GPT 6 Luna Decisions as fallbacks, and the local judge is winnow:e4b through Ollaya. The guide compares all four. The README no longer repeats model picks. Every config on the page sets every role, including `review_verify` and `review_security`, so no seat depends on a fallback.
- Model roles now share one scheme with speckit-review. The custom `review` role is gone. The verifier uses `review_verify`, then `slow`, and no longer `plan`. `security` is renamed to `review_security`. `review_alt`, `review_verify` and `review_fast` keep their names. If you set `review` or `security` in `modelRoles`, move those models to `review_primary` and `review_security`.
- A review in which `Security` did not finish can no longer end in APPROVE.
- `br-verifier` no longer refutes a candidate on a protected subject only because the behavior is deliberate. The author gets it as a question.
- Failed reviewers are retried one at a time.
- A full review now runs up to eight reviewers. The two new ones use the `review_primary` role, so a run costs more. `--depth quick` is unchanged.
- The Spec Kit extension moved from `spec-kit/branch-review/` to `extension/`, and its command file to `commands/run.md`. Reinstall it with `specify extension add --dev <path to the clone>/extension`. The command name `/speckit.branch-review.run` stays.
- README and docs follow the structure shared with speckit-review. New pages: `docs/installation.md` and `AGENTS.md`.
- The repository moved to the `janbrennenstuhl` organization. Links and the clone URL point to `janbrennenstuhl/omp-branch-review`. GitHub redirects the old `jbspeakr/omp-branch-review` URLs.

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

[Unreleased]: https://github.com/janbrennenstuhl/omp-branch-review/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/janbrennenstuhl/omp-branch-review/releases/tag/v2.0.0
