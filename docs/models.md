# Models

[← Back to README](../README.md)

This page is the single source for model guidance. The README and the agent files only point here. [speckit-review](https://github.com/janbrennenstuhl/omp-speckit-review) follows the same scheme, so one config serves both skills.

branch-review never names a model. Each agent names **roles**, and you decide which model serves each role. It works out of the box with omp's standard roles.

## The scheme

Every reviewer asks for a review role first. Review roles are named `review_<seat>` and mean the same seat in speckit-review.

- **`review_primary` is the workhorse.** Correctness, Spec, Data flow and Architecture run on it. It must be good at reading code, and cheap enough to run many times per review. Recommended: GPT 6.2 Sol at `:medium`.
- **`review_verify` and `review_security` are the exception.** Only the seats where one mistake decides what you read get your strongest model: the **verifier**, which decides which candidates survive and so sets the precision of the whole review, and **security**, where a missed finding costs the most. They may be expensive, because they run rarely. Recommended: Claude Opus 5.5 at `:high`.
- **`review_alt` and `review_fast`** serve the second opinion and the two narrow lanes.

omp's standard roles `default` and `slow` are only fallbacks. When every review role is set, the review does not read them, so you can tune them for other omp work and the review stays the same.

The two recommended models come from two families. That is on purpose: the verifier checks the work of the main reviewers, and a checker from another family does not share their blind spots.

### Why reviews do not run on `default`

Many people run omp's `default` role with auto reasoning for everyday work. Auto lets omp choose the effort for each call. That suits a chat, but not a review:

- Two runs of the same review can reason at different depths, so their findings differ for a reason you cannot see.
- A lane can get a low effort on a hard change and find little.
- Two reviews are only comparable when both run on the same model at the same effort. Auto changes the effort on every call, so you cannot compare a review with the one from last week, or measure what a change to your config did.

So the main reviewers ask for `review_primary` first, and every config on this page sets it with a fixed effort. Keep `default` as it suits your everyday work, auto included. Set a fixed effort on every review role, and never auto.

## The roles

| Role | Used by | What the job needs | Recommended |
|---|---|---|---|
| `review_primary` | Correctness, Spec, Data flow, Architecture | Traces callers, contracts, and requirements across files. Runs four times per review, so cost per run matters. Needs a fixed effort. | GPT 6.2 Sol `:medium` |
| `review_alt` | Fresh eyes | A model from a **different family** than `review_primary`. It sees only the diff and the code, to catch what the main reviewers share as a blind spot. | Claude Sonnet 5.5 `:medium` |
| `review_fast` | Tests, Simplicity | A cheaper model. Both lanes are narrow and well bounded. | Gemini 4 Hydrogen `:high` |
| `review_verify` | Verifier | The model that decides which candidates survive. The strongest judgment you have. | Claude Opus 5.5 `:high` |
| `review_security` | Security | The model for the lane where a miss costs the most. Your strongest model, or a security-tuned one. | Claude Opus 5.5 `:high` |
| `judge` (standard) | Orchestrator, large changes only | Fast bulk classification. No tools, no file access. See [the judge role](#the-judge-role). | TypeSafe Jev 1.14 |
| `default`, `slow` (standard) | Fallbacks only | Used only for a review role you did not set. See [Fallbacks](#fallbacks). | Leave them as they are |

Why these picks:

- **`review_primary`: GPT 6.2 Sol `:medium`.** Four reviewers run on this role, so it carries most of the cost. On public review benchmarks GPT 6.1 Sol is level with Opus 5.5 (89% against 90% of bugs caught on CodePanel) with fewer false alarms, and Sol costs about a tenth as much per agentic task. `:medium` keeps the four lanes fast. Raise it to `:high` before you move a lane to a stronger model.
- **`review_verify` and `review_security`: Claude Opus 5.5 `:high`.** Published cross-model studies found Claude the better checker of OpenAI output than the reverse. The verifier is one agent, and security is one more, so a strong model costs little here.
- **`review_alt`: Claude Sonnet 5.5 `:medium`.** Only the family difference from `review_primary` matters. Sonnet reads code well at half the price of Opus, so the second opinion does not become a third expensive seat. `:medium` keeps it that way: in speckit-review, which shares this role, Sonnet at `:high` took most of the time and cost of a run.
- **`review_fast`: Gemini 4 Hydrogen `:high`.** Test gaps and simplifications are bounded searches. Hydrogen is fast and capable. Claude Haiku 5.5 `:high` is the cheapest model that still catches most bugs in review benchmarks.

These picks are reasoned from the OpenRouter catalog and public benchmarks as of November 2026: Artificial Analysis, Terminal-Bench 4.1, and the code review boards CodePanel, CodeReviewBench and cross-review. **No pairing has been measured on this skill.** Adjust them to your budget and to what you see in `findings.json`.

### Fallbacks

A role that is not configured is skipped, and the next entry applies.

| Agent | Resolution order |
|---|---|
| Correctness, Spec, Data flow, Architecture | `review_primary` → `default` |
| Security | `review_security` → `slow` → `default` |
| Verifier | `review_verify` → `slow` |
| Fresh eyes | `review_alt` → `default` |
| Tests, Simplicity | `review_fast` → `default` |

With nothing configured, every agent runs on your standard `default` or `slow` model, at whatever effort those roles have. If `default` runs with auto reasoning, so do the main reviewers then, and their results vary from run to run. If `review_alt` is unset, Fresh eyes shares the family of the main reviewers and loses most of its value.

Every agent lists more than one role on purpose. omp reads a lone `@default` as "use the lead's model" and drops the effort you set on the role. In a list, `@default` keeps its effort.

## Recommended config

```yaml
# ~/.omp/agent/config.yml
# Check the exact model IDs with `omp models`.
modelRoles:
  review_primary: openrouter/openai/gpt-6.2-sol:medium        # workhorse, fixed effort
  review_verify: openrouter/anthropic/claude-opus-5.5:high    # verifier
  review_security: openrouter/anthropic/claude-opus-5.5:high  # security
  review_alt: openrouter/anthropic/claude-sonnet-5.5:medium   # fresh eyes, other family
  review_fast: openrouter/google/gemini-4-hydrogen:high       # tests, simplicity
  judge: openrouter/typesafe/jev-1.14
```

Every review role is set with a fixed effort, so each seat runs on the model and effort you see here and nothing depends on a fallback. The config does not set `default` or `slow`. Those are omp's standard roles and change your other omp work, so keep them as they suit that work, auto reasoning included. To change one agent only, pin it (see [Pin a single agent](#pin-a-single-agent)).

Three rules matter more than any single pick:

1. **Keep the strong model rare.** Do not move a lane to your strongest model to get more findings. Raise the effort of `review_primary` first. A lane belongs on the strongest model only if one wrong call there changes the verdict.
2. **Use two families.** `review_alt` and `review_verify` must differ from `review_primary`.
3. **Do not save on the verifier.** A weak verifier either waves false positives through or drops real findings. Save on `review_fast` instead.

Set a fixed effort on every review role, never auto. A small model at its default effort can reason too little to find anything: GPT 6 Luna found 6.6% of the bugs on CodeReviewBench that way.

## Variations

Every variation keeps the scheme. It changes efforts and the cheap seats first, and touches the verifier and security last. Each one sets every review role with a fixed effort.

| Role | Recommended | High stakes | Fastest | Open weights |
|---|---|---|---|---|
| `review_primary` | GPT 6.2 Sol `:medium` | GPT 6.2 Sol `:high` | GPT 6.2 Sol `:low` | DeepSeek V4.1 Flash 1017 `:high` |
| `review_alt` | Claude Sonnet 5.5 `:medium` | Gemini 4 Carbon `:high` | Claude Sonnet 5.5 `:medium` | GLM-5.3 `:high` |
| `review_fast` | Gemini 4 Hydrogen `:high` | Claude Sonnet 5.5 `:medium` | Claude Haiku 5.5 `:medium` | GLM-5.3 Flash `:high` |
| `review_verify` | Claude Opus 5.5 `:high` | Claude Opus 5.5 `:xhigh` | Claude Opus 5.5 `:medium` | Kimi K3.1 Pro `:high` |
| `review_security` | Claude Opus 5.5 `:high` | GPT 6.2 Astra `:xhigh` | Claude Opus 5.5 `:medium` | Kimi K3.1 Pro `:high` |
| `judge` | TypeSafe Jev 1.14 | TypeSafe Jev 1.14 | TypeSafe Jev 1.14 | winnow:e4b, local |

### High stakes

For security-sensitive or high-risk changes, when cost and a long wait are acceptable. The workhorse reasons deeper, the verifier gets more effort, and the second opinion, security and the narrow lanes each get another model, so five models from three families check the change.

```yaml
modelRoles:
  review_primary: openrouter/openai/gpt-6.2-sol:high
  review_verify: openrouter/anthropic/claude-opus-5.5:xhigh
  review_security: openrouter/openai/gpt-6.2-astra:xhigh
  review_alt: openrouter/google/gemini-4-carbon:high
  review_fast: openrouter/anthropic/claude-sonnet-5.5:medium
  judge: openrouter/typesafe/jev-1.14
```

Tests and Simplicity get Sonnet 5.5 `:medium`: the same price as Sol, but another family, and `:medium` is enough for bounded searches. Astra has the highest cyber score in the catalog data. Security moves off Opus here, so the verifier is the only seat on Opus. Gemini 4 Carbon is at an introductory price that is reported to double in December 2026. Claude Fable 5.2 `:high` is a stronger verifier, at several times the cost of Opus 5.5 per task.

### Fastest

For review inside an edit loop. The reviewers run in parallel, so the wait is the slowest reviewer plus the verifier. Lower effort saves more time than a smaller model. `--depth quick` saves more still: it runs only Correctness, Tests and Simplicity, with no verifier and no security agent, so Opus is not used at all.

```yaml
modelRoles:
  review_primary: openrouter/openai/gpt-6.2-sol:low
  review_verify: openrouter/anthropic/claude-opus-5.5:medium
  review_security: openrouter/anthropic/claude-opus-5.5:medium
  review_alt: openrouter/anthropic/claude-sonnet-5.5:medium
  review_fast: openrouter/anthropic/claude-haiku-5.5:medium
  judge: openrouter/typesafe/jev-1.14
```

### Open weights

Every seat on a model whose weights you can download: the reviewers through OpenRouter, the judge on your machine. Use it when you want to self-host later, avoid closed-model terms, or spend far less. The scheme stays: a cheap workhorse, the strongest model only on the verifier and security, and three families, so `review_alt` and `review_verify` both differ from `review_primary`.

```yaml
modelRoles:
  review_primary: openrouter/deepseek/deepseek-v4.1-flash-1017:high  # workhorse, DeepSeek
  review_verify: openrouter/moonshotai/kimi-k3.1-pro:high            # verifier, Moonshot
  review_security: openrouter/moonshotai/kimi-k3.1-pro:high          # security, Moonshot
  review_alt: openrouter/z-ai/glm-5.3:high                           # fresh eyes, Z.ai
  review_fast: openrouter/z-ai/glm-5.3-flash:high                    # tests, simplicity
  judge: <local-provider>/winnow:e4b                                 # local, Apache 2.0
retry:
  fallbackChains:
    judge: []
```

Why these picks:

- **`review_primary`: DeepSeek V4.1 Flash 1017 `:high`.** The best value among open models for review. On CodeReviewBench it found 40.5% of the bugs at $0.13 per PR, level with GLM-5.3 (41.3%) at about a ninth of the cost, and 52.9% in the multi-agent mode, more than Opus 5.5 there (49.6%). Bito's independent coding sessions rank it the best open-weight model in every column. It is MIT licensed, fast (165 tokens/s on Artificial Analysis) and cheap enough to run four lanes at `:high`.
- **`review_verify` and `review_security`: Kimi K3.1 Pro `:high`.** The strongest open model: 47 on the Artificial Analysis Intelligence Index, against 32 for the next DeepSeek and GLM entries, and 65.7 on Terminal-Bench 4.0, within a point of Opus 5.5 in Moonshot's table. On CodeReviewBench it found the most bugs of all 13 models, open or closed (68.6%), and 42 of 52 high-severity bugs against 28 for Opus 5.5, which is what the security seat needs. It is also the most talkative reviewer there (49% precision), which is one more reason to keep it on two seats that check rather than generate the bulk of the findings.
- **`review_alt`: GLM-5.3 `:high`.** Only the family difference matters, and GLM-5.3 shares the best open-model score on CodePanel (61% of bugs caught) and is the closest open model to GPT and Claude on CodeReviewBench. Z.ai reports the top CyberGym score (84.5). Reasoning is always on, with efforts `low`, `high` and `max`.
- **`review_fast`: GLM-5.3 Flash `:high`.** It tied for first among seven open models on CodePanel's real-bug run at $0.0036 per review, and has the lowest cost per bug found among the open models on CodeReviewBench ($0.069). Tests and Simplicity are bounded searches, so a Flash model fits.

Things to know:

- **`judge`: winnow:e4b, local.** Every decision model on OpenRouter is closed: TypeSafe Jev, Gemini Decision 1 and GPT 6 Luna Decisions. winnow:e4b is a Gemma 4 E4B fine-tune under Apache 2.0, and its calibration is close to Jev's (see [Which judge?](#which-judge)). It needs a GPU with about 9 GB for large changes. Replace `<local-provider>` with your Ollaya provider in omp, and keep the fallback chain empty, so no judge call goes to a closed model. Without a local server, pass `--no-judge` instead: with no `judge` role set, omp still uses Jev if you have a TypeSafe key.
- **Kimi is the expensive seat.** Moonshot charges $2 / $10 per million tokens, and in long sessions with a huge context Kimi used far more tokens than other models (Bito measured more than three times the cost of Opus 5.5 over 20 turns). The verifier and security run once each, so this stays bounded. If cost spikes, set `review_security` to GLM-5.3 `:high` first.
- **Cheap OpenRouter endpoints often serve fp4 weights.** The benchmarks above ran on the labs' own APIs or fp8 hosts. If findings look weak, restrict providers or quantizations in your OpenRouter settings before you change a model.
- **These are weaker than the recommended config on long agentic work.** On LiveBench's long-horizon agentic board the best open models score about 39, against 83 for Claude Fable 5.2. A review run is shorter than those tasks, but compare a few reviews against the recommended config before you rely on this one.

Sources, checked 24 November 2026: [OpenRouter catalog](https://openrouter.ai/models), [Artificial Analysis open-weights comparison](https://artificialanalysis.ai/models/open-source), [CodeReviewBench](https://www.codereviewbench.com/leaderboard), [CodePanel open-model run](https://codepanel.ai/blog/open-models-benchmark-results), [Bito open-weight coding sessions](https://bito.ai/blog/best-open-weight-model-for-coding-kimi-k3-1-pro-glm-5-3-deepseek/), [DeepInfra summary of LiveBench 2.0](https://deepinfra.com/blog/best-open-source-models-for-coding), [Z.ai pricing](https://docs.z.ai/guides/overview/pricing). Most agentic scores are the labs' own, each run in its own harness.

### Local judge

Keeps the judge on your machine. winnow:e4b is a decision model, not a chat model: it answers typed questions and cannot run a reviewer, which needs file tools and long context. Keep every reviewer on the recommended models. Replace `<local-provider>` with the name of your Ollaya provider in omp.

```yaml
modelRoles:
  review_primary: openrouter/openai/gpt-6.2-sol:medium
  review_verify: openrouter/anthropic/claude-opus-5.5:high
  review_security: openrouter/anthropic/claude-opus-5.5:high
  review_alt: openrouter/anthropic/claude-sonnet-5.5:medium
  review_fast: openrouter/google/gemini-4-hydrogen:high
  judge: <local-provider>/winnow:e4b
retry:
  fallbackChains:
    judge: []
```

### One provider only

Keep the split between workhorse and exception inside one provider. You still get a second independent read, but not a second family. The report says so.

OpenAI only:

```yaml
modelRoles:
  review_primary: openrouter/openai/gpt-6.2-sol:medium
  review_verify: openrouter/openai/gpt-6.2-astra:high
  review_security: openrouter/openai/gpt-6.2-astra:high
  review_alt: openrouter/openai/gpt-6.2-astra:medium
  review_fast: openrouter/openai/gpt-6.2-sol:low
  judge: openrouter/typesafe/jev-1.14
```

Anthropic only:

```yaml
modelRoles:
  review_primary: openrouter/anthropic/claude-sonnet-5.5:medium
  review_verify: openrouter/anthropic/claude-opus-5.5:high
  review_security: openrouter/anthropic/claude-opus-5.5:high
  review_alt: openrouter/anthropic/claude-opus-5.5:medium
  review_fast: openrouter/anthropic/claude-haiku-5.5:high
  judge: openrouter/typesafe/jev-1.14
```

Both keep Jev as the judge. OpenAI's own decision model, GPT 6 Luna Decisions, is the worst calibrated of the judges (see [Which judge?](#which-judge)). For a judge that stays on your machine, see [Local judge](#local-judge).

### Pin a single agent

To change one agent without touching a role, use `task.agentModelOverrides`:

```yaml
task:
  agentModelOverrides:
    br-correctness: openrouter/anthropic/claude-opus-5.5:high
```

Use it sparingly: every agent you pin to your strongest model makes it less of an exception. The agents are `br-correctness`, `br-dataflow`, `br-architecture`, `br-spec`, `br-security`, `br-tests`, `br-simplicity`, `br-fresh-eyes`, and `br-verifier`.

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

Choose Jev for the remote judge: it is the best calibrated, the cheapest, and the most accurate at routing (95% against 81% for Luna Decisions in LiteLLM's benchmark). Gemini Decision 1 is the better calibrated fallback. Luna Decisions is the fastest, but on BoolQ it gave 100% on 287 of 396 answers and was wrong on 17 of them. Choose winnow:e4b when diffs must stay local for this step and you have a GPU. Its scores are close to Jev's (0.724 against 0.738 on a typed-decision set, and 80.5% against 85.7% for Jev 1.13 on JevBench), but no independent study has checked them yet. Do not use winnow:12b: its calibration is much worse (ECE 0.141). Note that the reviewers still send code to their own models.

Sources: [OpenRouter model endpoints](https://openrouter.ai/api/v1/models/typesafe/jev-1.14/endpoints), [vikawork calibration study](https://github.com/vikawork/decision-models-calibration) (latency, cost, BoolQ), [Orden, Zenodo](https://doi.org/10.5281/zenodo.24243016) (ECE on math items), [LiteLLM decisions benchmark](https://docs.litellm.ai/docs/decisions/benchmark), [Ollaya bench for winnow:e4b](https://bench.ollaya.dev/models/winnow:e4b), [winnow on Ollaya](https://ollaya.dev/library/winnow).
