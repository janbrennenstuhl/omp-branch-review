# Models

[← Back to README](../README.md)

branch-review never names a model. Each agent names **roles**, and you decide which model serves each role. It works out of the box with the standard `omp` roles: with nothing configured, every reviewer runs on your standard `slow`, `plan` or `default` model.

The main reviewers have no custom role. They use `slow`, the model you already chose for hard reasoning. Custom roles exist only for the seats that should differ from it on purpose. All of them start with `review_`, and [speckit-review](https://github.com/jbspeakr/omp-speckit-review) uses the same names for the same seats, so one config serves both skills.

## The roles

| Role | Used by | What the job needs |
|---|---|---|
| `slow` (standard) | Correctness, Spec, Data flow, Architecture | The deepest reasoning you accept for review cost. Traces callers, contracts, and requirements across files. |
| `review_alt` | Fresh eyes | A model from a **different family** than `slow`. It sees only the diff and the code, to catch what the main reviewers share as a blind spot. |
| `review_verify` | Verifier | Skeptical, precise reading. This model decides which candidates survive, so it sets the precision of the whole review. |
| `review_fast` | Tests, Simplicity | A cheaper model. Both lanes are narrow and well bounded. |
| `review_security` | Security | A model tuned or approved for vulnerability work. Falls back to `slow`. |
| `judge` (standard) | Orchestrator, large changes only | Fast bulk classification. No tools, no file access. See [the judge role](#the-judge-role). |

### Fallbacks

A role that is not configured is skipped, and the next entry applies.

| Agent | Resolution order |
|---|---|
| Correctness, Spec, Data flow, Architecture | `slow` → `default` |
| Security | `review_security` → `slow` → `default` |
| Fresh eyes | `review_alt` → `default` |
| Verifier | `review_verify` → `plan` → `slow` |
| Tests, Simplicity | `review_fast` → `default` |

If your `default` role is a small, fast model, set at least `slow`, `review_alt` and `review_fast`. Otherwise most of the reviewers run on it.

## Recommended models

These picks are reasoned from the OpenRouter catalog and public benchmarks as of November 2026: Artificial Analysis, Terminal-Bench 4.1, and the code review boards CodePanel, CodeReviewBench and cross-review. They have not been measured on this skill. Adjust them to your budget and to what you see in `findings.json`.

| Role | First choice | Alternative | Why |
|---|---|---|---|
| `slow` | **GPT 6.2 Sol** `:high` | Claude Opus 5.5 `:high` | Four agents run on this role, so it carries most of the cost. On public review benchmarks GPT 6.1 Sol is level with Opus 5.5 (89% against 90% of bugs caught on CodePanel) with fewer false alarms, and Sol costs about a tenth as much per agentic task. |
| `review_alt` | **Claude Opus 5.5** `:high` | GPT 6.2 Sol, if `slow` is Opus | Only the family difference matters. Pick the strongest model from the family that `slow` is *not*. |
| `review_verify` | **Claude Opus 5.5** `:high` | GPT 6.2 Astra `:xhigh` | The verifier is one agent, so a strong model costs little here. Published cross-model studies found Claude the better checker of OpenAI output than the reverse. |
| `review_security` | A security-tuned model, if you have one | GPT 6.2 Astra `:xhigh` | Leave it unset to reuse `slow`. Astra has the highest cyber score in the catalog data. |
| `review_fast` | **Gemini 4 Hydrogen** `:high` | Claude Haiku 5.5 `:high` | Test gaps and simplifications are bounded searches. Hydrogen is fast and capable; Haiku is the cheapest model that still catches most bugs in review benchmarks. |
| `judge` | **GPT 6 Luna Decisions** | winnow:34b (local) | A native decision model returns probabilities. A local model keeps diffs on your machine. |

Two rules matter more than any single pick:

1. **Use two families.** `slow` and `review_alt` must differ. Making `review_verify` differ from `slow` as well is the cheapest way to raise precision.
2. **Do not save on the verifier.** A weak verifier either waves false positives through or drops real findings. Save on `review_fast` instead.

Set an explicit effort on every role. A small model at its default effort can reason too little to find anything: GPT 6 Luna found 6.6% of the bugs on CodeReviewBench that way.

## Profiles

Copy one into `~/.omp/agent/config.yml`. Model IDs follow the `omp` catalog. Check yours with `omp models`. The `slow` and `default` lines set omp's standard roles, which other omp work uses too. Leave them out if those models already fit. The same profiles serve [speckit-review](https://github.com/jbspeakr/omp-speckit-review), which uses `default` for claim extraction; branch-review uses it only as a fallback.

| Role | Balanced | Best results | Fastest | Budget |
|---|---|---|---|---|
| `slow` | GPT 6.2 Sol `:high` | Claude Fable 5.2 `:high` | GPT 6.2 Sol `:medium` | GPT 6.2 Sol `:medium` |
| `review_alt` | Claude Opus 5.5 `:high` | Gemini 4 Carbon `:high` | Claude Sonnet 5.5 `:medium` | Gemini 4 Hydrogen `:medium` |
| `review_verify` | Claude Opus 5.5 `:high` | GPT 6.2 Astra `:xhigh` | Claude Opus 5.5 `:medium` | GPT 6.2 Sol `:high` |
| `review_fast` | Gemini 4 Hydrogen `:high` | Claude Opus 5.5 `:high` | Claude Haiku 5.5 `:medium` | Claude Haiku 5.5 `:high` |
| `review_security` | unset | GPT 6.2 Astra `:xhigh` | unset | unset |
| `default` | Claude Sonnet 5.5 `:medium` | Claude Opus 5.5 `:medium` | Claude Haiku 5.5 `:medium` | Claude Haiku 5.5 `:high` |

### Balanced (recommended)

```yaml
modelRoles:
  slow: openrouter/openai/gpt-6.2-sol:high
  review_alt: openrouter/anthropic/claude-opus-5.5:high
  review_verify: openrouter/anthropic/claude-opus-5.5:high
  review_fast: openrouter/google/gemini-4-hydrogen:high
  default: openrouter/anthropic/claude-sonnet-5.5:medium
  judge: openrouter/openai/gpt-6-luna-decisions
```

### Best results

For security-sensitive or high-risk changes, when cost and a long wait are acceptable. Three families: Fable reviews, Gemini gives the outside view, Astra verifies.

```yaml
modelRoles:
  slow: openrouter/anthropic/claude-fable-5.2:high
  review_alt: openrouter/google/gemini-4-carbon:high
  review_verify: openrouter/openai/gpt-6.2-astra:xhigh
  review_fast: openrouter/anthropic/claude-opus-5.5:high
  review_security: openrouter/openai/gpt-6.2-astra:xhigh
  default: openrouter/anthropic/claude-opus-5.5:medium
  judge: openrouter/openai/gpt-6-luna-decisions
```

Fable 5.2 costs several times as much as Opus 5.5 per task. If that is too much, use `claude-opus-5.5:xhigh` for `slow`. Gemini 4 Carbon is at an introductory price that is reported to double in December 2026.

### Fastest

For review inside an edit loop. The reviewers run in parallel, so the wait is the slowest reviewer plus the verifier. Lower effort saves more time than a smaller model.

```yaml
modelRoles:
  slow: openrouter/openai/gpt-6.2-sol:medium
  review_alt: openrouter/anthropic/claude-sonnet-5.5:medium
  review_verify: openrouter/anthropic/claude-opus-5.5:medium
  review_fast: openrouter/anthropic/claude-haiku-5.5:medium
  default: openrouter/anthropic/claude-haiku-5.5:medium
  judge: openrouter/openai/gpt-6-luna-decisions
```

### Budget

The lowest spend that still keeps a second family and a capable verifier. The verifier shares a family with `slow` here; a fresh session still catches most of what another family would.

```yaml
modelRoles:
  slow: openrouter/openai/gpt-6.2-sol:medium
  review_alt: openrouter/google/gemini-4-hydrogen:medium
  review_verify: openrouter/openai/gpt-6.2-sol:high
  review_fast: openrouter/anthropic/claude-haiku-5.5:high
  default: openrouter/anthropic/claude-haiku-5.5:high
  judge: ollama/winnow:34b
```

### Local-leaning

Keeps the cheap, high-volume work on your machine. winnow:34b serves the judge and the narrow lanes. The reviewers return structured output and use file tools, so try a local model on `review_fast` first and check `candidates/` in the bundle before you rely on it. Keep the main lanes and the verifier on a frontier model.

```yaml
modelRoles:
  slow: openrouter/openai/gpt-6.2-sol:high
  review_alt: openrouter/anthropic/claude-opus-5.5:high
  review_verify: openrouter/anthropic/claude-opus-5.5:high
  review_fast: ollama/winnow:34b
  judge: ollama/winnow:34b
```

### Pin a single agent

To change one agent without touching a role, use `task.agentModelOverrides`:

```yaml
task:
  agentModelOverrides:
    br-security: openrouter/anthropic/claude-opus-5.5:xhigh
```

The agents are `br-correctness`, `br-dataflow`, `br-architecture`, `br-spec`, `br-security`, `br-tests`, `br-simplicity`, `br-fresh-eyes`, and `br-verifier`.

## The judge role

On large changes the orchestrator uses the `judge` role for two bulk tasks:

- **File triage**, from 20 changed files: does each file's change serve the stated intent, and what kind of change is it?
- **Duplicate detection**, above 12 candidates: would one fix resolve both findings?

The judge only gives routing hints and merge proposals. It never drops a finding, sets a priority, or decides the verdict. The review works without it: pass `--no-judge`.

List what your catalog offers:

```sh
omp models --kind judge
```

```yaml
modelRoles:
  judge: openrouter/openai/gpt-6-luna-decisions   # remote, native probabilities
  # judge: openrouter/typesafe/jev-1.14           # remote, native probabilities
  # judge: ollama/winnow:34b                      # local chat model, prompted, one-hot answers
retry:
  fallbackChains:
    judge: ["openrouter/typesafe/jev-1.14"]
judgment:
  attemptTimeoutMs: 10000   # default 3000; applies to native judges with a fallback
```

Things to know:

- **Native judges fall back only to native judges.** A failed native judge never falls through to a prompted chat model or a local model. Do not plan a local model as the fallback of a remote one.
- **Local and prompted judges give one-hot answers**, not probabilities. The questions carry an explicit `unsure` label for that reason, so a local judge works fine.
- **Local judges are slower.** The review sends one batch with concurrency 4 and a 3-minute budget. What has not settled by then counts as `unsure`.
- **With no `judge` role set**, `omp` uses TypeSafe Jev when credentialed, then `tiny`, `smol`, `default`.

### Native or local?

| | GPT 6 Luna Decisions | winnow:34b |
|---|---|---|
| Answers | Probabilities | One-hot |
| Speed on 100+ files | Fast | Bounded by your hardware |
| Diffs leave your machine | Yes | No |
| Cost | Per call | Free |

Choose the native judge for speed on big changes. Choose the local one when diffs must stay local for this step. Note that the reviewers still send code to their own models.
