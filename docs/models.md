# Models

[← Back to README](../README.md)

branch-review never names a model. Each agent names **roles**, and you decide which model serves each role. It works out of the box with the standard `omp` roles: with nothing configured, every reviewer runs on your standard `slow`, `plan` or `default` model.

The main reviewers have no custom role. They use `slow`, the model you already chose for hard reasoning. Custom roles exist only for the seats that should differ from it on purpose. All of them start with `review_`, and [speckit-review](https://github.com/janbrennenstuhl/omp-speckit-review) uses the same names for the same seats, so one config serves both skills.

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
| `judge` | **TypeSafe Jev 1.14** | winnow:e4b (local, through Ollaya) | Jev is the best calibrated and the cheapest of the three decision models on OpenRouter. winnow:e4b keeps diffs on your machine and is almost as accurate. See [the judge role](#the-judge-role). |

Two rules matter more than any single pick:

1. **Use two families.** `slow` and `review_alt` must differ. Making `review_verify` differ from `slow` as well is the cheapest way to raise precision.
2. **Do not save on the verifier.** A weak verifier either waves false positives through or drops real findings. Save on `review_fast` instead.

Set an explicit effort on every role. A small model at its default effort can reason too little to find anything: GPT 6 Luna found 6.6% of the bugs on CodeReviewBench that way.

## Profiles

Copy one into `~/.omp/agent/config.yml`. Model IDs follow the `omp` catalog. Check yours with `omp models`. The `slow` and `default` lines set omp's standard roles, which other omp work uses too. Leave them out if those models already fit. The same profiles serve [speckit-review](https://github.com/janbrennenstuhl/omp-speckit-review), which uses `default` for claim extraction; branch-review uses it only as a fallback.

| Role | Balanced | Best results | Fastest | Budget |
|---|---|---|---|---|
| `slow` | GPT 6.2 Sol `:high` | Claude Fable 5.2 `:high` | GPT 6.2 Sol `:medium` | GPT 6.2 Sol `:medium` |
| `review_alt` | Claude Opus 5.5 `:high` | Gemini 4 Carbon `:high` | Claude Sonnet 5.5 `:medium` | Gemini 4 Hydrogen `:medium` |
| `review_verify` | Claude Opus 5.5 `:high` | GPT 6.2 Astra `:xhigh` | Claude Opus 5.5 `:medium` | GPT 6.2 Sol `:high` |
| `review_fast` | Gemini 4 Hydrogen `:high` | Claude Opus 5.5 `:high` | Claude Haiku 5.5 `:medium` | Claude Haiku 5.5 `:high` |
| `review_security` | unset | GPT 6.2 Astra `:xhigh` | unset | unset |
| `default` | Claude Sonnet 5.5 `:medium` | Claude Opus 5.5 `:medium` | Claude Haiku 5.5 `:medium` | Claude Haiku 5.5 `:high` |
| `judge` | TypeSafe Jev 1.14 | TypeSafe Jev 1.14 | TypeSafe Jev 1.14 | TypeSafe Jev 1.14 |

### Balanced (recommended)

```yaml
modelRoles:
  slow: openrouter/openai/gpt-6.2-sol:high
  review_alt: openrouter/anthropic/claude-opus-5.5:high
  review_verify: openrouter/anthropic/claude-opus-5.5:high
  review_fast: openrouter/google/gemini-4-hydrogen:high
  default: openrouter/anthropic/claude-sonnet-5.5:medium
  judge: openrouter/typesafe/jev-1.14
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
  judge: openrouter/typesafe/jev-1.14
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
  judge: openrouter/typesafe/jev-1.14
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
  judge: openrouter/typesafe/jev-1.14   # about $0.07 per 1,000 decisions
```

### Local-leaning

Keeps the judge on your machine. winnow:e4b is a decision model, not a chat model: it answers typed questions and cannot run a reviewer, which needs file tools and long context. Keep every reviewer lane on a frontier model, and save on `review_fast` with Haiku. Replace `<local-provider>` with the name of your Ollaya provider in omp.

```yaml
modelRoles:
  slow: openrouter/openai/gpt-6.2-sol:high
  review_alt: openrouter/anthropic/claude-opus-5.5:high
  review_verify: openrouter/anthropic/claude-opus-5.5:high
  review_fast: openrouter/anthropic/claude-haiku-5.5:high
  judge: <local-provider>/winnow:e4b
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
  judge: openrouter/typesafe/jev-1.14                 # remote, best calibrated, cheapest
  # judge: openrouter/google/gemini-decision-1        # remote, well calibrated, slowest
  # judge: openrouter/openai/gpt-6-luna-decisions     # remote, fastest, overconfident
  # judge: <local-provider>/winnow:e4b                # local through Ollaya, needs a GPU
retry:
  fallbackChains:
    judge: ["openrouter/google/gemini-decision-1", "openrouter/openai/gpt-6-luna-decisions"]
judgment:
  attemptTimeoutMs: 10000   # default 3000; applies to native judges with a fallback
```

Things to know:

- **Native judges fall back only to native judges.** A failed native judge never falls through to a prompted chat model.
- **Calibration matters more than accuracy here.** The judge's probabilities decide which merge proposals and routing hints the orchestrator trusts. A judge that says 100% when it is wrong skips the check that would catch it.
- **A local judge is slower without a GPU.** The review sends one batch with concurrency 4 and a 3-minute budget. What has not settled by then counts as `unsure`. With a local judge, leave `retry.fallbackChains.judge` empty, so `attemptTimeoutMs` does not cut its answers short.
- **winnow:e4b has an 8,192-token context.** One duplicate pair or one file's triage state fits; the orchestrator already caps the state at 6,000 characters for this reason.
- **With no `judge` role set**, `omp` uses TypeSafe Jev when credentialed, then `tiny`, `smol`, `default`.

### Which judge?

All four return probabilities, not one-hot answers. The numbers come from public reports, not from runs of this skill.

| | TypeSafe Jev 1.14 | Gemini Decision 1 | GPT 6 Luna Decisions | winnow:e4b |
|---|---|---|---|---|
| Where | OpenRouter | OpenRouter | OpenRouter | Local, through Ollaya |
| Price | $0.042/M input | $0.10/M input | $0.10/M input, output free | Free |
| Cost per 1,000 decisions | $0.071 | $0.110 | $0.099 | Your hardware |
| Median latency | 262 ms | 637 ms | 118 ms | 113 ms on an RTX 5090, about 4 s on a CPU |
| Calibration (ECE, lower is better) | 0.057 | 0.136 | 0.242 | 0.020 to 0.071 |
| Context | 262K | 262K | 1.05M | 8K |
| Diffs leave your machine | Yes | Yes | Yes | No |
| Watch out for | — | Safety filters return HTTP 400 on some content; probabilities clamped to 0.01–0.99 | Rounds to 100% on most yes/no answers, and is wrong on some of them | Needs a GPU for large changes |

Choose Jev for the remote judge: it is the best calibrated, the cheapest, and the most accurate at routing (95% against 81% for Luna Decisions in LiteLLM's benchmark). Gemini Decision 1 is the better calibrated fallback. Jev is cheap enough for the Budget profile too. Luna Decisions is the fastest, but on BoolQ it gave 100% on 287 of 396 answers and was wrong on 17 of them. Choose winnow:e4b when diffs must stay local for this step and you have a GPU. Its scores are close to Jev's (0.724 against 0.738 on a typed-decision set, and 80.5% against 85.7% for Jev 1.13 on JevBench), but no independent study has checked them yet. Do not use winnow:12b: its calibration is much worse (ECE 0.141). Note that the reviewers still send code to their own models.

Sources: [OpenRouter model endpoints](https://openrouter.ai/api/v1/models/typesafe/jev-1.14/endpoints), [vikawork calibration study](https://github.com/vikawork/decision-models-calibration) (latency, cost, BoolQ), [Orden, Zenodo](https://doi.org/10.5281/zenodo.24243016) (ECE on math items), [LiteLLM decisions benchmark](https://docs.litellm.ai/docs/decisions/benchmark), [Ollaya bench for winnow:e4b](https://bench.ollaya.dev/models/winnow:e4b), [winnow on Ollaya](https://ollaya.dev/library/winnow).
