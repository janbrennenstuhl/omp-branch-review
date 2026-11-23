# Usage

[← Back to README](../README.md)

```text
/skill:branch-review [#N | PR URL] [--base ref] [--spec dir | --no-spec]
                     [--scope head|worktree] [--depth quick]
                     [--checks | --no-checks] [--no-judge] [--show-dropped] [--fix]
```

All arguments are optional.

## Two modes

| | Branch mode | PR mode |
|---|---|---|
| Start with | `/skill:branch-review` | `/skill:branch-review #128` or a PR URL |
| Reviews | The current branch against its base. | The PR head against the PR base. |
| Where | Your checkout, or a snapshot worktree if it is dirty. | A dedicated worktree. Your working tree is not used. |
| Project checks | On by default. | Off by default. Never run for fork PRs. |
| Intent comes from | Spec Kit feature, your request, commits, a committed plan. | Spec Kit feature, PR body, linked issues, commits. |

In branch mode the base is taken from `--base`, then `origin/HEAD`, then `main`, then `master`. You need to be on a named branch that is not the base.

## Flags

| Flag | Effect |
|---|---|
| `<N>`, `#<N>`, PR URL | Review that pull request. |
| `--base <ref>` | Override the base branch. |
| `--spec <dir>` | Review against this Spec Kit feature directory. |
| `--no-spec` | Ignore Spec Kit artifacts. |
| `--scope head` | Default. Review committed `HEAD` only. Uncommitted changes are ignored and reported as such. |
| `--scope worktree` | Branch mode only. Also review staged, unstaged, and untracked changes. Use it right after an implementation run that has not committed yet. |
| `--depth quick` | Correctness, tests, and simplicity only. No security, data flow, or architecture reviewer, no second opinion, no separate verifier agent. |
| `--checks` / `--no-checks` | Run or skip the project's test, build, and lint commands. |
| `--no-judge` | Do not use the `judge` role on large changes. See [Models](models.md#the-judge-role). |
| `--show-dropped` | List every candidate the verification removed under **Not reported**, not only the P0 to P2 ones. |
| `--fix` | Branch mode only. After the report, continue with [branch-review-fix](fixing-findings.md). |

## Recipes

```text
/skill:branch-review                         # before you open a PR
/skill:branch-review --scope worktree        # review work you have not committed
/skill:branch-review --depth quick           # fast pass while iterating
/skill:branch-review #128 --checks           # a teammate's PR, with tests
/skill:branch-review --base release/2.4      # branch cut from a release line
/skill:branch-review --spec specs/012-token-refresh
/skill:branch-review --fix                   # review and fix in one go
```

## Project checks

The review runs the commands your project already documents: CI workflows, `Makefile`, `justfile`, `package.json` scripts, and project instructions. It reads them from the **base** revision, so a branch cannot introduce its own commands.

- Order: build or type-check, then tests, then lint.
- It never installs dependencies, never uses the network, and never starts services or containers. A check that needs them is recorded as `not run` with the reason.
- Each command has a 10-minute limit.
- No documented command means no check. It does not guess.

A failing check becomes a finding only when your branch causes it. If the same test also fails on the merge-base, it is listed under **Coverage gaps** as pre-existing.

| Check failure | Reported as |
|---|---|
| Build or type-check | P0 |
| Test | P1 |
| Lint | P3, grouped into one finding |

A green suite proves only what its tests assert. The report never says a behavior works because the checks passed.

## Reading the report

**Header.** Scope, the intent source, the verdict, which reviewers ran on which models, how many candidates survived verification, and the check results.

**Findings.** Each one starts with an ID (`F1`, `F2`, ...) that you can quote or pass to the fix step. Each one carries a priority, a lens, a confidence value, the `path:line` where the fix belongs, and the reviewers that found it.

| Priority | Meaning |
|---|---|
| **P0** | Data loss, exploitable security flaw, or a definite merge blocker. |
| **P1** | Likely correctness regression, or a required behavior that is missing or contradicted. |
| **P2** | Concrete lower-impact defect, or an evidenced design or scope question. |
| **P3** | Informational. |

| Lens | Question |
|---|---|
| `necessity` | Does each part need to exist for the stated intent? |
| `simplicity` | Could the necessary parts be done with less code or fewer concepts? |
| `completeness` | Does the branch deliver the whole intent, with tests? |
| `correctness` | Does it work, including failure paths, contracts, and security? |

**Confidence** is the probability that the finding survives a skeptical maintainer reading the same code. 0.9 and above means trigger and effect were traced end to end. Nothing below 0.7 is reported.

**Requirement coverage.** Appears when the intent has requirement IDs, for example acceptance criteria in a linked issue. It does not appear for a Spec Kit feature: there the gap inventory belongs to `/speckit.converge`. See [Spec Kit](spec-kit.md).

**Simplification opportunities.** Numbered `S1`, `S2`, .... Code that could be deleted, shrunk, or replaced by the standard library or an existing mechanism. Optional work that never changes the verdict.

**Coverage gaps.** Appears only when something was not reviewed: a reviewer failed, a check could not run, or a check also fails on the base.

**Not reported.** What the verification removed. One line counts the candidates by reason: refuted, pre-existing, unproven, merged as duplicates, below 0.7 confidence. Then each dropped P0 to P2 candidate gets one line with its candidate ID, location, and the reason, at most ten. A pre-existing defect is real, only not caused by this branch, so you may want to file it. These items never change the verdict. Pass `--show-dropped` to list all of them.

## Verdicts

| Verdict | When |
|---|---|
| **REQUEST CHANGES** | At least one verified P0 or P1. |
| **DISCUSS** | Only P2 findings, a design or scope question, or a coverage gap in correctness or spec review. |
| **APPROVE** | Nothing above P3 and no such coverage gap. |

## The review bundle

Every review writes its inputs and results to `local://branch-review/<short-head>/`, omp's scratch space for the session. When it finishes, it saves the files the fix step needs to `.git/branch-review/<short-head>/` in your repository. The report ends with these lines:

```text
Bundle: local://branch-review/4f2a91c/ · saved: `/home/you/src/app/.git/branch-review/4f2a91c/`
Report: report.md · Audit: findings.json
Fix: `/skill:branch-review-fix 4f2a91c F1 F2`
```

**Two places, two lifetimes.**

- `local://` holds everything, the diff and each reviewer's raw output included. It belongs to one omp session. `/clear` and `omp --resume` keep it. A new session gets its own, empty `local://`.
- The saved copy holds `report.md`, `findings.json`, `intent.md`, `rules.md`, `checks.md`, and `run.json`. Git never tracks its own directory, so the copy does not appear in `git status`, and every worktree of the repository shares it. The review keeps the 20 newest copies. Delete `.git/branch-review/` at any time to remove them all.

**Opening the files.**

- **Click.** `Report:` and `Audit:` are links. In a terminal with hyperlink support, Ctrl+click or Cmd+click opens them.
- **Inside omp.** `/local branch-review/4f2a91c/findings.json` opens a `local://` file in `$EDITOR`. `/local` alone, or Alt+G, shows a picker.
- **Outside omp.** Use the `saved:` path.

| File | Content |
|---|---|
| `report.md` | The report as printed. |
| `run.json` | Saved copy only: repository, branch, head, base, merge-base, and time of the review. The fix step uses it to find the review. |
| `findings.json` | Every candidate with its sources, the verifier's verdict, and whether it was reported or dropped, with the reason. Reported items carry their report ID as `report_id`. |
| `intent.md` | The goal the change was judged against, as numbered requirements. |
| `checks.md`, `checks/` | Check results and full logs. |
| `diff.patch`, `files.txt` | The reviewed diff. |
| `candidates/` | Raw output of each reviewer. |

Open `findings.json` for the full reasoning behind every item under **Not reported**. Run the `Fix:` command, in this session or a new one, to act on the findings with [branch-review-fix](fixing-findings.md).

## Small and large changes

- **Trivial changes** (docs, comments, formatting, typos) are reviewed directly without dispatching the panel. Changes to configuration, CI, infrastructure, secrets handling, or agent instructions are never treated as trivial.
- **Large changes** (above about 3,000 changed lines or 40 files) get the correctness review split by package. From 20 files on, the [judge](models.md#the-judge-role) pre-sorts the files.
