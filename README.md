<div align="center">

# 🔍 branch-review

**A review panel for your branch, before a human ever opens the PR.**

Eight specialist reviewers read your change in parallel. An independent verifier tries to refute every claim.<br>
Only what survives reaches you, with a `path:line`, the evidence, and the smallest fix.

[![Version](https://img.shields.io/badge/version-2.0.0-2563eb?style=flat-square)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-16a34a?style=flat-square)](LICENSE.md)
[![oh-my-pi plugin](https://img.shields.io/badge/oh--my--pi-plugin-7c3aed?style=flat-square)](https://github.com/can1357/oh-my-pi)
[![spec-kit ready](https://img.shields.io/badge/spec--kit-ready-f59e0b?style=flat-square)](docs/spec-kit.md)
[![Read-only by design](https://img.shields.io/badge/review-read--only-0d9488?style=flat-square)](docs/how-it-works.md#safety)
[![Model agnostic](https://img.shields.io/badge/models-bring%20your%20own-64748b?style=flat-square)](docs/models.md)

[Quick start](#-quick-start) •
[What you get](#-what-you-get) •
[How it works](#-how-it-works) •
[vs. speckit.converge](#-branch-review-and-speckitconverge) •
[Models](docs/models.md) •
[Docs](#-documentation)

</div>

---

## ✨ Why branch-review

AI reviewers are cheap to run and expensive to read. Most of them bury two real bugs under twenty "consider renaming this" remarks. branch-review is built the other way around:

- **Evidence or silence.** A finding needs a traced trigger, a traced effect, and a specific fix. Below 0.7 confidence it is not reported.
- **Every claim is cross-examined.** A separate verifier agent tries to refute each candidate against the code. Refuted and pre-existing issues are dropped.
- **Judged against intent.** The change is checked against what it was meant to do: your spec-kit feature, the PR description, or the commits. Not against a reviewer's taste.
- **It cannot touch your code.** The review never edits, commits, pushes, installs, or comments on GitHub. Fixing is a separate step that you start.

## 🚀 Quick start

branch-review is a plugin for [oh-my-pi](https://github.com/can1357/oh-my-pi) (`omp`).

```sh
git clone https://github.com/jbspeakr/omp-branch-review.git
omp plugin link ./omp-branch-review
```

Then, on any feature branch:

```text
/skill:branch-review
```

That is all. It works with the models you already have configured. For better results, [assign models to the review roles](docs/models.md).

## 📋 What you get

A local report with one verdict: **APPROVE**, **DISCUSS**, or **REQUEST CHANGES**.

```markdown
## Branch Review: feat/token-refresh @ 4f2a91c → main

**Scope:** branch mode, merge-base 9d01e7b, 14 files, +612 −88, base drift 3 commits
**Intent:** spec-kit feature specs/012-token-refresh (9 requirements)
**Verdict:** REQUEST CHANGES
**Reviewers:** Correctness, Spec, Security, Tests, Simplicity, FreshEyes. Verified 2 of 11 candidates.
**Checks:** `go build ./...` pass, `go test ./...` fail (2 of 31)

### Findings
- P1 | correctness | confidence: 0.85 | `internal/auth/refresh.go:88` | FR-003 | sources: Spec, FreshEyes
  **Problem:** Expired refresh tokens are accepted.
  **Evidence:** `Refresh` reads `tok.ExpiresAt` but never compares it. No test sends an expired token.
  **Smallest fix:** Return `ErrTokenExpired` when `tok.ExpiresAt` is before `now`.

### Simplification opportunities
- `internal/auth/query.go:42` | `stdlib`: 27-line parser. Use `url.ParseQuery` instead.

net: -26 lines possible.
```

*Illustrative example of the report format.*

Nine of the eleven candidates did not survive verification. You never see them, but they stay in `findings.json` for audit.

## 🎯 Features

| | |
|---|---|
| 🧑‍⚖️ **Eight specialist reviewers** | Correctness, data flow, architecture, spec, security, tests, simplicity, and a context-free second opinion from a different model family. |
| 🛡️ **Adversarial verification** | An independent verifier confirms, refutes, or marks each candidate as pre-existing before anything is reported. |
| 📐 **Spec-kit aware** | Uses spec, plan, contracts, and constitution as the intent. Reports code that contradicts them. [Complements `/speckit.converge`](#-branch-review-and-speckitconverge) and does not replace it. |
| 🧪 **Real check results** | Runs the test, build, and lint commands your project already documents. Tells failures your branch caused from ones that were there before. |
| ✂️ **Simplification pass** | Lists code you could delete or replace with the standard library, with the net line count. Never affects the verdict. |
| 🔀 **Branches and PRs** | Review the current branch, uncommitted work, or any PR by number or URL in an isolated worktree. |
| 🧩 **Bring your own models** | Agents name roles, not models. Mix providers, add a second model family, or run parts locally. |
| 🔧 **Optional fix step** | `branch-review-fix` triages the findings, fixes the real ones with regression tests, and commits. |

## 💡 Usage

```text
/skill:branch-review                      # review the current branch against its base
/skill:branch-review #128                 # review a pull request
/skill:branch-review --scope worktree     # include uncommitted changes
/skill:branch-review --depth quick        # three reviewers, faster and cheaper
/skill:branch-review --fix                # review, then continue into the fix step
/skill:branch-review-fix                  # fix the findings of the last review
```

All flags and defaults: [docs/usage.md](docs/usage.md).

## ⚙️ How it works

```mermaid
flowchart LR
    A[Branch or PR] --> B[Scope and intent]
    B --> C[Project checks]
    C --> D{{Eight reviewers<br>in parallel}}
    D --> E[Deduplicate]
    E --> F{{Verifier<br>tries to refute}}
    F --> G[Report and verdict]
    G -.-> H[branch-review-fix]
```

1. **Scope and intent.** Resolves the merge-base and establishes what the change is meant to do.
2. **Checks.** Runs your project's documented test, build, and lint commands once.
3. **Review.** Each reviewer searches its own lane and must prove what it finds.
4. **Verify.** The verifier re-reads the code for every candidate. Agreement between reviewers is not evidence.
5. **Report.** Findings ordered by priority and confidence, plus the verdict.

Details and safety guarantees: [docs/how-it-works.md](docs/how-it-works.md).

## 🤝 branch-review and `/speckit.converge`

[Spec-kit](https://github.com/github/spec-kit) has its own command that compares code with the spec. branch-review does not compete with it. The two answer different questions:

| | `/speckit.converge` | branch-review |
|---|---|---|
| **Question** | Is the feature built completely? | Is what was built safe to merge? |
| **Looks at** | The present state of the code against spec, plan, and tasks. No Git, no diff. | The diff of the branch against its merge-base, with the surrounding code. |
| **Finds** | Work that is **not built yet**: `missing`, `partial`, `unrequested`. | Code that is **built wrong**: bugs, vulnerabilities, weak tests, contract breaks, needless code. |
| **Evidence** | One assessment pass. | Up to eight reviewers, then a verifier that tries to refute every claim. |
| **Writes** | Appends new tasks to `tasks.md`. | Nothing in your repository. A local report. |
| **Result** | `converged` or `tasks_appended`. | APPROVE, DISCUSS, or REQUEST CHANGES. |

So in a spec-kit project, branch-review:

- **prints no conformance table, no coverage count, and no task lines,** and never edits `tasks.md`. The inventory of remaining work belongs to converge.
- **uses the spec as intent.** Code that contradicts a requirement, a contract, or a constitution `MUST` is a finding with the requirement ID.
- **hands unbuilt work over.** If it sees requirements without code, it reports one finding, *Feature is not converged*, and points you to `/speckit.converge`. It does not list or plan the gaps.

Converge comes in the middle of the flow, the review at its end, before the PR:

```text
specify → plan → tasks → analyze → implement → converge → implement → branch-review → PR
```

A feature can be `converged` and still have an injection flaw, a race, or tests that assert nothing. That is what the review is for. Details and the optional `after_implement` hook: [docs/spec-kit.md](docs/spec-kit.md).

## 🤖 Models

branch-review runs on whatever your `omp` roles resolve to. A good setup uses a strong reasoning model for the main lanes, a **different model family** for the second opinion and the verifier, and a cheaper model for the narrow lanes:

```yaml
# ~/.omp/agent/config.yml
modelRoles:
  review: openrouter/anthropic/claude-opus-5.5:high
  review_alt: openrouter/openai/gpt-6.2-sol:high
  review_verify: openrouter/openai/gpt-6.2-sol:high
  review_fast: openrouter/anthropic/claude-sonnet-5.5:medium
  judge: openrouter/openai/gpt-6-luna-decisions
```

Per-role recommendations, budget and local profiles: [docs/models.md](docs/models.md).

## 📚 Documentation

| Guide | What it covers |
|---|---|
| [Usage](docs/usage.md) | Modes, flags, project checks, reading the report, verdicts, the review bundle. |
| [Models](docs/models.md) | The model roles, which model to use for which role, ready-made profiles, the judge. |
| [How it works](docs/how-it-works.md) | The pipeline, the reviewers, the evidence rules, and what the review will never do. |
| [Spec-kit](docs/spec-kit.md) | The spec as review intent, the boundary to `/speckit.converge`, and the `after_implement` hook. |
| [Fixing findings](docs/fixing-findings.md) | Triage, fix, test, and commit with `branch-review-fix`. |

## 🙌 Contributing

Bug reports, false-positive reports, and pull requests are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Report security problems in private, as described in [SECURITY.md](SECURITY.md). Changes per release are in the [changelog](CHANGELOG.md).

## 📄 License

[MIT](LICENSE.md) © Jan Brennenstuhl
