<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.png">
  <img alt="branch-review: A review panel for your branch, before a human ever opens the PR." src=".github/assets/banner-light.png" width="100%">
</picture>

Eight specialist reviewers read your change in parallel. An independent verifier tries to refute every claim.<br>
Only what survives reaches you, with a `path:line`, the evidence, and the smallest fix.

[![version](https://img.shields.io/badge/version-2.0.0-a5435a?style=flat-square&labelColor=212529)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-565b62?style=flat-square&labelColor=212529)](LICENSE.md)
[![omp plugin](https://img.shields.io/badge/omp-plugin-376479?style=flat-square&labelColor=212529)](docs/installation.md#1-the-omp-plugin)
[![Spec Kit extension](https://img.shields.io/badge/Spec%20Kit-extension-376479?style=flat-square&labelColor=212529)](docs/installation.md#3-the-spec-kit-extension-optional)
[![read-only](https://img.shields.io/badge/review-read--only-3b694c?style=flat-square&labelColor=212529)](docs/how-it-works.md#safety)
[![models](https://img.shields.io/badge/models-any%2C%20via%20roles-565b62?style=flat-square&labelColor=212529)](docs/models.md)

[Quick start](#quick-start) ·
[How it works](docs/how-it-works.md) ·
[Models](docs/models.md) ·
[Usage](docs/usage.md) ·
[Spec Kit](docs/spec-kit.md)

<sub>By [Jan Brennenstuhl](https://www.janbrennenstuhl.eu) · Sibling skill: [speckit-review](https://github.com/janbrennenstuhl/omp-speckit-review)</sub>

</div>

---

## Where it fits

Two read-only review gates for [Spec Kit](https://github.com/github/spec-kit) on [oh-my-pi](https://github.com/can1357/oh-my-pi) (omp). [speckit-review](https://github.com/janbrennenstuhl/omp-speckit-review) checks the plan before you build. **branch-review checks the build before you merge.**

```mermaid
flowchart LR
    S[specify] --> P[plan] --> T[tasks] --> SR[speckit-review] --> I[implement] --> C[converge] --> BR[branch-review] --> PR[pull request]
    classDef here fill:#f3e3e7,stroke:#a5435a,stroke-width:2.5px,color:#1c2024
    classDef gate stroke:#82878c,stroke-dasharray:5 5
    class BR here
    class SR gate
```

It works without Spec Kit too. Then the intent comes from the PR description or the commits.

## Why

AI reviewers are cheap to run and expensive to read. Most of them bury two real bugs under twenty "consider renaming this" remarks. branch-review is built the other way around:

- **Evidence or silence.** A finding needs a traced trigger, a traced effect, and a specific fix. Below 0.7 confidence it is not reported.
- **Every claim is cross-examined.** A separate verifier agent tries to refute each candidate against the code. Refuted and pre-existing issues are dropped.
- **Judged against intent.** The change is checked against what it was meant to do: your Spec Kit feature, the PR description, or the commits. Not against a reviewer's taste.
- **Read-only.** The review never edits, commits, pushes, installs, or comments on GitHub. Fixing is a separate step that you start.

## Quick start

**1. Install the omp plugin**

```sh
git clone https://github.com/janbrennenstuhl/omp-branch-review
omp plugin link ./omp-branch-review
```

The plugin is called `omp-branch-review`. The skill it provides is `branch-review`, so you invoke it as `/skill:branch-review`.

**2. Choose your models.** It works with the models you already have configured. For better results, [assign models to the review roles](docs/models.md).

**3. Review a branch.** On any feature branch:

```text
/skill:branch-review
```

**Optional: hook it into Spec Kit.** In the project:

```sh
specify extension add --dev <path to the clone>/extension
```

Now `/speckit.implement` ends by offering the review. You decide each time.

Full steps and removal: [Installation](docs/installation.md).

## What you get

A local report with one verdict: **APPROVE**, **DISCUSS**, or **REQUEST CHANGES**.

```markdown
## Branch Review: feat/token-refresh @ 4f2a91c → main

**Scope:** branch mode, merge-base 9d01e7b, 14 files, +612 −88, base drift 3 commits
**Intent:** spec-kit feature specs/012-token-refresh (9 requirements)
**Verdict:** REQUEST CHANGES
**Reviewers:** Correctness, Spec, Security, Tests, Simplicity, FreshEyes. Verified 2 of 11 candidates.
**Checks:** `go build ./...` pass, `go test ./...` fail (2 of 31)

### Findings
- **F1** · P1 | correctness | confidence: 0.85 | `internal/auth/refresh.go:88` | FR-003 | sources: Spec, FreshEyes
  **Problem:** Expired refresh tokens are accepted.
  **Evidence:** `Refresh` reads `tok.ExpiresAt` but never compares it. No test sends an expired token.
  **Smallest fix:** Return `ErrTokenExpired` when `tok.ExpiresAt` is before `now`.

### Simplification opportunities
- **S1** · `internal/auth/query.go:42` | `stdlib`: 27-line parser. Use `url.ParseQuery` instead.

net: -26 lines possible.
```

*Illustrative example of the report format.*

Nine of the eleven candidates did not survive verification. You never see them, but they stay in `findings.json` for audit.

| | |
|---|---|
| **Eight specialist reviewers** | Correctness, data flow, architecture, spec, security, tests, simplicity, and a context-free second opinion from a different model family. |
| **Adversarial verification** | An independent verifier confirms, refutes, or marks each candidate as pre-existing before anything is reported. |
| **Spec Kit aware** | Uses spec, plan, contracts, and constitution as the intent. Reports code that contradicts them. Complements `/speckit.converge` and does not replace it. |
| **Real check results** | Runs the test, build, and lint commands your project already documents. Tells failures your branch caused from ones that were there before. |
| **Simplification pass** | Lists code you could delete or replace with the standard library, with the net line count. Never affects the verdict. |
| **Branches and PRs** | Review the current branch, uncommitted work, or any PR by number or URL in an isolated worktree. |
| **Optional fix step** | `branch-review-fix` triages the findings, fixes the real ones with regression tests, and commits. Pass report IDs to fix only some. |
| **Feedback per finding** | `branch-review-feedback` records useful, wrong, noise, or missed per finding, for the eval corpus. |

## How it works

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

More: [How it works](docs/how-it-works.md), including the safety guarantees.

## Usage

```text
/skill:branch-review                      # review the current branch against its base
/skill:branch-review #128                 # review a pull request
/skill:branch-review --scope worktree     # include uncommitted changes
/skill:branch-review --depth quick        # three reviewers, faster and cheaper
/skill:branch-review --fix                # review, then continue into the fix step
/skill:branch-review-fix                  # fix the findings of the last review
/skill:branch-review-fix F1 F3            # fix only F1 and F3
/skill:branch-review-feedback F2 wrong: guarded at auth.go:40
```

All flags and defaults: [Usage](docs/usage.md).

## Recommended models

branch-review runs on whatever your omp roles resolve to. The main lanes use your standard `slow` role, so nothing needs configuring. A good setup uses a strong, cost-efficient reasoning model for `slow`, a **different model family** for the second opinion and the verifier, and a cheaper model for the narrow lanes:

```yaml
# ~/.omp/agent/config.yml
modelRoles:
  slow: openrouter/openai/gpt-6.2-sol:high
  review_alt: openrouter/anthropic/claude-opus-5.5:high
  review_verify: openrouter/anthropic/claude-opus-5.5:high
  review_fast: openrouter/google/gemini-4-hydrogen:high
  judge: openrouter/typesafe/jev-1.14
```

Per-role reasons and the Best results, Fastest, Budget and local profiles: [Models](docs/models.md).

## Status

**Version 2.0.0**, the first public release. Changes per release are in the [changelog](CHANGELOG.md).

## Documentation

| Page | Read it to |
|---|---|
| [Installation](docs/installation.md) | Install the plugin and the Spec Kit extension |
| [Models](docs/models.md) | Choose a model for each role, use a ready-made profile, tune the judge |
| [Usage](docs/usage.md) | Use every mode and flag, read the report and the verdict |
| [How it works](docs/how-it-works.md) | Understand the pipeline, the reviewers, the evidence rules and the safety guarantees |
| [Spec Kit](docs/spec-kit.md) | Use the spec as review intent, and see the boundary to `/speckit.converge` |
| [Fixing findings](docs/fixing-findings.md) | Triage, fix, test and commit with `branch-review-fix` |
| [Feedback](docs/feedback.md) | Tell the review which findings were useful, wrong, or missing |

## FAQ

<details>
<summary><b>Does it change my repository?</b></summary>

No. The review never edits, commits, pushes, installs, or comments on GitHub. Only the separate fix step, `branch-review-fix`, edits code and commits, and only when you start it.

</details>

<details>
<summary><b>Does it replace <code>/speckit.converge</code>?</b></summary>

No. Converge asks whether the feature is built completely. branch-review asks whether what was built is safe to merge. Run converge first, then the review. Details: [Spec Kit](docs/spec-kit.md).

</details>

<details>
<summary><b>Can I use it without omp?</b></summary>

No. It is an omp plugin and relies on omp's agents and model roles.

</details>

## Sibling skill

**[speckit-review](https://github.com/janbrennenstuhl/omp-speckit-review)** checks a Spec Kit feature's spec, plan and tasks against the repository they will change, before anyone writes the code. Run it after `/speckit.tasks`.

## Contributing

Bug reports, false-positive reports, and pull requests are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Report security problems in private, as described in [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE.md) © Jan Brennenstuhl
