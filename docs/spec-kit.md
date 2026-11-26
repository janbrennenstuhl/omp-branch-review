# Spec Kit

[← Back to README](../README.md)

In a [Spec Kit](https://github.com/github/spec-kit) project, the feature's spec becomes the intent of the review. The reviewers judge the code that your branch built against what the spec, the plan, and the constitution say.

No setup is needed. If the repository has a `.specify/` directory, the review picks the feature up on its own.

## branch-review and `/speckit.converge`

Spec Kit already has a command that compares code with the spec: `/speckit.converge`. branch-review does not compete with it. The two answer different questions, and they run one after the other.

| | `/speckit.converge` | branch-review |
|---|---|---|
| **Question** | Is the feature built completely? | Is what was built safe to merge? |
| **Looks at** | The present state of the code against spec, plan, and tasks. No Git, no diff, no history. | The diff of the branch against its merge-base, with the surrounding code. |
| **Finds** | Work that is not built yet: `missing`, `partial`, `unrequested`. | Defects in code that exists: bugs, vulnerabilities, weak tests, contract breaks, needless code. |
| **Evidence** | One assessment pass. | Up to eight reviewers, then a verifier that tries to refute every claim. |
| **Writes** | Appends a `Convergence` phase with new tasks to `tasks.md`. | Nothing in your repository. A local report. |
| **Result** | `converged` or `tasks_appended`. | APPROVE, DISCUSS, or REQUEST CHANGES. |
| **Next step** | `/speckit.implement`, then converge again. | Merge, or [branch-review-fix](fixing-findings.md). |

The rule that follows from this:

- **Not built yet belongs to converge.** branch-review prints no conformance table, no coverage count, and no task lines for a Spec Kit feature. It does not edit `tasks.md`.
- **Built wrong belongs to the review.** Code that contradicts a requirement, a contract, or a constitution `MUST` is a finding, with the requirement ID attached.

The order in a Spec Kit project. Converge comes in the middle, the review at the end, before the PR:

```text
specify → plan → tasks → analyze → implement → converge → implement → branch-review → PR
```

Converge can report `converged` for code that has an injection flaw, a race, or tests that assert nothing. Finding that is the job of the review. The review, in turn, is no completeness check: it flags unbuilt work when it sees it, but only converge produces the full inventory.

### If the feature is not converged

The review does not need a converged feature, and it does not stay silent when it sees unbuilt work. It reports that fact once and hands it over:

```markdown
- P1 | completeness | confidence: 0.9 | `specs/012-token-refresh/tasks.md` | FR-007, US2/AC3, T014 | sources: Spec
  **Problem:** Feature is not converged. Three items have no implementing code.
  **Evidence:** FR-007: no rate limit on `/refresh`. US2/AC3: no revocation path. T014: marked done, `Revoke` is never called.
  **Smallest fix:** Run `/speckit.converge`, then `/speckit.implement`, then review again.
```

This is one finding, never a list. It makes the verdict REQUEST CHANGES. Converge then produces the real inventory and the tasks, with its own IDs and phase. `US2/AC3` means acceptance scenario 3 of user story 2, the same key that converge uses.

## What the review reads

| Artifact | How the review uses it |
|---|---|
| `spec.md` | User stories, acceptance scenarios, `FR-###`, `SC-###`, edge cases. The intent that the code is judged against. |
| `plan.md` | The chosen structure and technical decisions the code should follow. |
| `tasks.md` | Which files each task names. A checked box is a claim, not evidence. |
| `contracts/`, `data-model.md` | Interface and entity definitions. A mismatch with the code is a finding. |
| `.specify/memory/constitution.md` | Every `MUST` and `MUST NOT` that applies to the changed paths. A broken one is at least P1. |

The constitution is read from the base branch. If the branch changes it, that change is reviewed and does not justify itself.

## Which feature is reviewed

The first of these that yields a directory with a `spec.md`:

1. `--spec <dir>`
2. `feature_directory` in `.specify/feature.json`
3. The `SPECIFY_FEATURE_DIRECTORY` environment variable
4. `specs/<current-branch-name>/`

The review confirms that the directory belongs to the branch. If it is ambiguous, it asks you. Use `--no-spec` to review without the spec.

## After the review

- **Feature is not converged:** run `/speckit.converge`, then `/speckit.implement`, then review again.
- **Defects:** hand them to [branch-review-fix](fixing-findings.md). It fixes defects with regression tests. It does not build missing requirements and does not edit `spec.md`, `plan.md`, or `tasks.md`.

## Run it automatically after `/speckit.implement`

The package ships a Spec Kit extension that offers the review as an optional `after_implement` hook:

```sh
specify extension add --dev <path to the clone>/extension
```

After each implementation run, Spec Kit then asks: *"Review the branch for defects before you open a PR? Run /speckit.converge first if remaining work is still open."* The hook is optional. Decline it after the first implementation run, when converge is still to come, and accept it after the last one. The extension requires Spec Kit 0.11.7 or later, the first release with the omp integration. `/speckit.converge` exists since Spec Kit 0.11.2.

You can also start it yourself at any time with `/speckit.branch-review.run`. Use `--scope worktree` when the implementation run has not committed yet.
