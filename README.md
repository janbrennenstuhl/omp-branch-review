# omp-branch-review

Read-only branch and PR review for [oh-my-pi](https://github.com/can1357/oh-my-pi), with spec-kit conformance review.

| Path | Content |
|---|---|
| `skills/branch-review/` | The orchestrating skill. Invoke with `/skill:branch-review [#N] [--base ref] [--spec dir] [--scope head\|worktree] [--depth quick] [--checks\|--no-checks] [--no-judge]`. |
| `skills/branch-review-rubric/` | Hidden skill with the shared evidence rules. The agents autoload it. |
| `skills/branch-review-fix/` | Triage and fix the findings of a review, with tests and commits. Invoke with `/skill:branch-review-fix <bundle path \| pasted findings>`. |
| `agents/br-*.md` | Seven read-only task agents with structured output. |
| `spec-kit/branch-review/` | Spec-kit extension that offers the review as an `after_implement` hook. |
| `archive/` | The skill before the rework. |

## Install

```sh
omp plugin link /path/to/this/directory
```

In a spec-kit project, optionally:

```sh
specify extension add --dev /path/to/this/directory/spec-kit/branch-review
```

## Model roles

The agents name roles, never models. A role that is not configured is skipped, and the next entry applies.

| Agent | `model` | Purpose of the optional role |
|---|---|---|
| `br-correctness`, `br-spec` | `@review`, `@slow` | `review`: the strongest reasoning model you accept for review cost. |
| `br-security` | `@security`, `@review`, `@slow` | `security`: a model tuned or approved for vulnerability work. |
| `br-tests`, `br-simplicity` | `@review_fast`, `@default` | `review_fast`: a cheaper model for the two narrow lanes. |
| `br-fresh-eyes` | `@review_alt`, `@default` | `review_alt`: a model from a different family than `review`. |
| `br-verifier` | `@review_verify`, `@plan`, `@slow` | `review_verify`: the model that decides which candidates survive. |

Set roles in `~/.omp/agent/config.yml` under `modelRoles`, or pin one agent with `task.agentModelOverrides`.

## Judge role

On large changes the orchestrator uses the `judge` role through `judge_batch` in the `eval` kernel: to classify file diffs (20 or more files) and to propose duplicate merges (more than 12 candidates). The judge never drops a finding or sets the verdict, and the review works without it (`--no-judge`). `skills/branch-review/references/judge.md` holds the questions and the load limits: one batch per use, concurrency 4, 6,000 characters per state, two questions per state, a 3-minute budget.

Any of these can serve the role. List what your catalog offers with `omp models --kind judge`.

```yaml
modelRoles:
   judge: typesafe/jev-1.14.0                      # remote, native probabilities
   # judge: openrouter/openai/gpt-6-luna-decisions # remote, native
   # judge: ollama/winnow:e4b                      # local chat model, prompted, one-hot answers
retry:
   fallbackChains:
      judge: ["openrouter/openai/gpt-6-luna-decisions"]
judgment:
   attemptTimeoutMs: 10000                         # default 3000; applies to native judges with a fallback
```

- A failed native judge falls through only to another native judge, never to a prompted chat or local model. Do not rely on a local model as the fallback of a remote one.
- A local or prompted judge returns one-hot answers. The questions therefore carry an explicit `unsure` label instead of relying on probability thresholds.
- With no `judge` role set, omp uses TypeSafe Jev when credentialed, then `@tiny`, `@smol`, `@default`.

## Checks

In branch mode the orchestrator runs the test, build, and lint commands that the project documents at the base revision (`references/checks.md`). It never installs dependencies. PR mode needs `--checks`, and fork PRs are never executed.
