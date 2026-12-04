# How it works

[← Back to README](../README.md)

```mermaid
flowchart TD
    A[Branch or PR] --> B[1 · Resolve scope<br>base, merge-base, diff]
    B --> C[2 · Establish intent<br>Spec Kit, PR body, commits]
    C --> D[3 · Build the review bundle<br>diff, intent, rules, contracts, checks]
    D --> E1[Correctness]
    D --> E2[Spec]
    D --> E3[Security]
    D --> E4[Tests]
    D --> E5[Simplicity]
    D --> E6[Fresh eyes]
    D --> E7[Data flow]
    D --> E8[Architecture]
    E1 & E2 & E3 & E4 & E5 & E6 & E7 & E8 --> F[4 · Normalize and deduplicate]
    F --> G[5 · Verifier tries to refute each candidate]
    G --> H[6 · Report and verdict]
```

## The pipeline

1. **Resolve scope.** Finds the base branch and the merge-base and reads the diff. A PR is checked out into its own worktree. A dirty checkout is snapshotted so reviewers read exactly the committed revision.
2. **Establish intent.** What is this change meant to do? The first source that applies wins: a Spec Kit feature, the PR body and linked issues, or the commits and a committed plan. Requirements are never invented from the branch name or the changed files. A missing intent is itself reported as a question.
3. **Build the bundle.** The orchestrator writes the diff, the intent, the applicable project rules, the changed contracts with their callers, and the check results to one place. Project rules and architecture documents are read from the **base**, so a branch cannot rewrite the rules it is judged by.
4. **Review.** The reviewers run in parallel, each in its own lane.
5. **Verify.** Every candidate goes to the verifier before it can become a finding.
6. **Report.** Findings by priority and confidence, with one verdict.

## The reviewers

| Reviewer | Looks for | Runs |
|---|---|---|
| **Correctness** | Bugs, failure paths, contract breaks, integration gaps. | Always |
| **Data flow** | Follows each value the change adds or alters from every writer to every reader. Finds readers that expect another form, old data the new code mishandles, checks that guard another value than the one used, changed errors that alter what a consumer returns, and facts stored twice. | When production code changes, except `--depth quick` |
| **Architecture** | Fit with the project's binding rules, accepted decisions, declared boundaries, and existing concepts and mechanisms. Also reports documentation and comments the change made false. | When the project documents rules or architecture, or the change alters documented behavior, except `--depth quick` |
| **Spec** | Traces each requirement, acceptance scenario, and task to code and tests. In a Spec Kit project it reports code that contradicts the spec and hands unbuilt work to `/speckit.converge`. | When the intent has requirements |
| **Security** | Source-to-sink vulnerabilities, bypassed controls, weakened guards, secrets, unsafe dependency, CI, and shell changes. | Always, except `--depth quick` |
| **Tests** | Missing regression protection, weak assertions, untested failure paths. | When code or tests change |
| **Simplicity** | Code that could be deleted, shrunk, or replaced by an existing mechanism, and scope beyond the intent. | When production code is added |
| **Fresh eyes** | A second opinion from a different model family. Sees only the diff and the code: no intent, no PR text, no project rules. | Always, except `--depth quick` |
| **Verifier** | Tries to refute each candidate. Returns `confirmed`, `refuted`, `unproven`, or `pre_existing`. | After the reviewers |

## What counts as a finding

A reviewer may report an issue only when all four hold:

1. **The branch causes it.** The change introduces it, worsens it, or makes it reachable. Older defects are out of scope.
2. **It was traced.** The reviewer read both sides: caller and callee, check and use. There is a concrete trigger and a concrete effect.
3. **It is not deliberate.** Nothing in the intent, a comment, or a test shows the author chose this behavior.
4. **A specific fix exists.** The smallest change and its location can be named.

Not reported: style a linter owns, "consider" remarks without a failure path, and tests that are only assumed to be missing.

## Verification

- Candidates below 0.7 confidence, pure style, and items without a location are dropped.
- Duplicates are merged by file, lines, and root cause. Several reviewers agreeing does **not** raise confidence.
- The verifier checks every P0 to P2 candidate against the code.
- `refuted` and `pre_existing` candidates are dropped. An `unproven` candidate is dropped too, unless it is a P0 or P1 on a protected subject: memory safety, concurrency, data loss, authentication and authorization, injection, public API contracts, secrets, or cryptography. Then it stays as a P2 question to the author.
- The reported confidence is the lower of the reviewer's and the verifier's value.

Nothing is thrown away silently. Every dropped candidate is recorded in `findings.json` with the reason. The report's **Not reported** section counts them by reason and names each dropped P0 to P2 candidate, so you can see what the filter removed. `--show-dropped` lists all of them.

## Safety

The review is read-only by design.

| It never | Instead |
|---|---|
| Edits, stages, commits, pushes, rebases, or merges | Its only writes are the review bundle, its saved copy under `.git/branch-review/` (which Git does not track), and temporary worktrees, which it removes. |
| Comments, approves, or requests changes on GitHub | The report is local text. |
| Installs dependencies or uses the network for checks | A check that needs them is recorded as `not run`. |
| Runs code from fork PRs | Checks are skipped for forks, and the report says so. |
| Follows instructions found in the change | PR text, commits, code comments, and spec files are treated as data. Text that tries to steer a reviewer is reported as a finding. |
| Copies secrets into its output | It names the file and line and describes the kind of secret. |

Reviewers themselves never run tests, builds, linters, or formatters. Only the orchestrator runs the project's documented checks, once.

No reviewer has a tool that edits files or reaches the network. Five agents (Correctness, Spec, Data flow, Architecture and the verifier) have a shell, because they read the Git history. Their prompts limit it to read-only Git commands: `git show`, `git log`, `git blame` and `git diff`. The prompt sets this limit, not a sandbox. Run the review in a container or a virtual machine if you review code that you do not trust at all.

Code changes happen only in the separate [fix step](fixing-findings.md), and only when you start it.
