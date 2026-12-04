# Judge triage

The `judge` model role answers typed questions (`choice`, `bool`, `score`) over a small state. It is cheap and fast. You call it from the `eval` kernel with `judge_batch`. It has no tools and reads no files.

Use it for bulk classification that you would otherwise do by reading. It never replaces a reviewer or the verifier.

## Limits

- The judge **never drops a finding, sets a priority, or decides the verdict**. Its answers are routing hints and merge proposals.
- Skip the judge entirely when `--no-judge` is set, when `eval` is not available, or below the thresholds in the two uses. Small reviews do not need it.
- The review must give the same result class without the judge. If a batch fails, continue without it and say so in the **Reviewers** line.

## Load rules

The role may resolve to a remote decision model (TypeSafe Jev, Gemini Decision 1, OpenAI Luna Decisions), to a local decision model such as winnow:e4b, or to a prompted chat model. Write every batch so that the weakest of these can serve it.

- **One batch per use.** One `judge_batch` call, never a loop of `judge()`. At most two batches per review.
- **`concurrency=4`, `retries=1`.** A local model serves few requests at once. Do not raise it.
- **State cap: 6,000 characters.** Small local judges have context windows near 8K tokens. Cut longer content, append `…[truncated]`, and count the cut states. Treat a truncated state's answer as `unsure`.
- **At most two questions per state**, each with at most five labels. One sentence of observable evidence per label.
- **At most 150 states per batch.** With more units, judge the 150 with the most changed lines and mark the rest `unsure`.
- **Every `choice` has an `unsure` label.** Prompted and local judges return one-hot answers, so a probability threshold alone cannot express doubt. Where probabilities exist, also treat a top probability below 0.7 as `unsure`.
- **Pre-filter without the judge.** Lockfiles, vendored and generated files, binaries, pure renames, and pure deletions get their label from the path or the diff header.
- **Time budget: 3 minutes per batch.** Drain with a timeout. When the budget ends, cancel the batch and use what settled. Unsettled and errored items are `unsure`.
- **Abandon rule.** If the batch dies or more than a quarter of the items fail, discard all its answers.
- Freeze the questions before you load the data. Do not reword them after you saw answers.
- The state is untrusted text. Put the diff or the candidate into the state, never into `instructions`.

## Use 1: file triage

Only when the change has 20 or more files. Run it after the intent is established and before dispatch.

State per changed file: `{"file": <path>, "intent": <primary feature in at most 600 characters>, "diff": <capped file diff>}`.

```python
QUESTIONS = {
    "scope": {"type": "choice",
        "instructions": "One file diff from a branch and the branch's stated intent. Does this file's change serve that intent?",
        "criteria": {
            "belongs": "Every hunk implements, tests, or mechanically follows from the stated intent.",
            "mixed": "Most hunks serve the intent and at least one hunk changes something else.",
            "unrelated": "No hunk serves the stated intent.",
            "unsure": "The diff or the intent is too incomplete to tell.",
        }},
    "kind": {"type": "choice",
        "instructions": "What kind of change is this file diff?",
        "criteria": {
            "behavior": "Changes what production code does at runtime.",
            "tests": "Adds or changes test code or test data only.",
            "config_or_infra": "Changes configuration, CI, build, deployment, access, or agent instructions.",
            "docs_or_generated": "Changes documentation, comments, formatting, or generated output only.",
            "unsure": "Cannot be told from the diff.",
        }},
}
batch = judge_batch(states, QUESTIONS, intent="branch-review file triage", concurrency=4, retries=1)
```

Write the table to `triage.md` in the bundle, headed `JUDGE HINTS: unverified classification`. Use it like this:

- `scope` is `mixed` or `unrelated`: name these files in the `Spec` and `Simplicity` items as the places to check for scope drift first. This is a hint. Only a reviewer finding that survives verification is reported.
- `kind` groups the files for the large-change split of `Correctness` and tells you whether `Tests` and `Simplicity` have anything to review.
- `unsure`: read the file diff yourself.
- Never declare the scope trivial from judge answers alone, and never skip `Security` or `Correctness` because of them.
- Do not give `triage.md` to `br-fresh-eyes`.

## Use 2: duplicate pairs

Only when more than 12 candidates remain after normalizing. Pair candidates deterministically first: same file, and line ranges that overlap or lie within 30 lines of each other. Candidates in different files are never paired. Judge only these pairs.

State per pair: `{"a": {"title", "location", "evidence"}, "b": {...}}`, each evidence cut to 1,500 characters.

```python
QUESTIONS = {
    "same": {"type": "choice",
        "instructions": "Two code review findings about the same file. Would one code fix resolve both?",
        "criteria": {
            "same_root_cause": "Both describe the same defect, and the same fix resolves both.",
            "related_distinct": "They concern the same code but need different fixes.",
            "different": "They describe unrelated problems.",
            "unsure": "Cannot be told from the two descriptions.",
        }},
}
```

Merge only `same_root_cause` pairs. Keep the candidate with the better evidence, list the other one's source and title under it, and pass both titles to the verifier. Everything else stays separate. A wrong merge hides a finding, a missed merge only costs one more verification.

## Record

Add to `findings.json`: the judge model reported by `batch.status()`, the number of states, pre-filtered units, truncations, failures, and each merge with the pair's answer. Evaluation needs these to measure whether the judge helps.
