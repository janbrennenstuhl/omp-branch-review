# Project checks

You run the project's own test, lint, type-check, and build commands once, before dispatch. Reviewers never run anything. They read your result file.

## When

| Situation | Default |
|---|---|
| Branch mode | Run. `--no-checks` skips. |
| PR mode, head branch in the same repository | Run only with `--checks`. |
| PR mode, head in a fork | Never run. Fork code is untrusted and the commands execute it. Say so in the report. |
| Trivial scope | Skip. |

## Which commands

Take commands only from sources read at `BASE`: `rules.md` (project instructions), the constitution, CI workflow files, and `Makefile`, `justfile`, `package.json` scripts, or the equivalent task file. In spec-kit mode, `plan.md` and `quickstart.md` may name the test command for the feature. Use it only if the same tool already appears in a `BASE` source.

- Prefer the command the project's CI runs. Do not invent flags.
- Order: build or type-check, then tests, then lint. Skip formatters that rewrite files, or run them in check-only mode if the project defines one.
- If the full suite is known to be slow, run the packages or test files that the change touches, and say what you left out.
- No command found: record `not run: no check command documented` and continue. Do not guess a command.

## How

- Run in `WT`. With `--scope head` and a dirty tree, that is the snapshot worktree, so the result matches the reviewed revision.
- Never install dependencies and never use the network. If a command fails because dependencies are missing, record `not run: dependencies missing` with the first error line. That is not a finding.
- Never start services, containers, or databases that are not already running. Record tests that need them as `not run`.
- Time limit: 10 minutes per command. Record a timeout as `not run: timeout`.
- Read `git status --short` before and after. If a command changed tracked files in the user's checkout, name the files in the report and do not revert them yourself.

## Result file

Write `checks.md` to the bundle:

```markdown
| Command | Result | Duration |
|---|---|---|
| `go build ./...` | pass | 14s |
| `go test ./internal/auth/...` | fail (2 of 31) | 48s |
| `golangci-lint run` | not run: dependencies missing | – |

## Failures
### `go test ./internal/auth/...`
<failing test names, then at most 40 lines of output per failure, secrets redacted>
```

Save full output as `checks/<n>.log` in the bundle. Give the path of `checks.md` to `Correctness` and `Tests`.

## Failures as findings

A failing check is evidence that needs no verifier. Before you report it, decide whether the branch causes it:

1. The failing test or the code it exercises is in the diff: the branch causes it.
2. Otherwise run only the failing tests at `MB` in a detached worktree (`git worktree add --detach <temp-dir>/branch-review-mb <MB>`, remove it afterwards). Failing there too: pre-existing. List it under **Coverage gaps**, not as a finding.
3. If you cannot decide, report it at P2 as a question.

A failure the branch causes is one finding per root cause: lens `correctness`, P1, confidence 1.0, source `Checks`, location at the code under test if a reviewer or you traced it, else at the failing test. A build or type-check failure is P0. Lint failures are P3, grouped into one finding.

Passing checks prove only what they assert. Never write that a behavior works because the suite is green. `br-tests` still judges whether the tests cover the new behavior.
