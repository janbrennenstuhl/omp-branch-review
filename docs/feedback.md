# Feedback

[← Back to README](../README.md)

`branch-review-feedback` records what you think of single findings. The records grow the eval corpus: a finding you call wrong becomes a labelled false positive, and a problem you say the review missed becomes an expected item.

## Give feedback

Refer to findings by the IDs in the report.

```text
/skill:branch-review-feedback F2 wrong: guarded by the middleware at auth.go:40
/skill:branch-review-feedback F1 useful, F4 noise, F5 dup F1
/skill:branch-review-feedback missed: no test sends a refresh after revocation
/skill:branch-review-feedback local://branch-review/4f2a91c/ F1-F3 useful
```

Without a bundle path, it uses the last review of the session. You can call it as often as you like. A new label for the same ID replaces the old one.

| Label | Use it when |
|---|---|
| `useful` | The finding is real and worth raising. |
| `wrong` | The finding is not real. Add why, so the label can be checked. |
| `noise` | The finding is real, but not worth a reviewer's attention. |
| `dup F<n>` | The finding says the same as another one. |
| `missed: <what>` | The review did not report a real problem. Add `at path:line` if you know it. |

## What it writes

`feedback.json` in the review bundle, in the format `review-feedback@1`. Each entry holds the ID, the label, your note, and a copy of the finding's title, priority, lens, and location. It holds no code. The file stays on your machine.

## How it reaches the evals

The eval harness in `omp-review-evals` is to import a bundle's `feedback.json` and `dispositions.json` into a case: `useful` and `missed` entries become expected items, and `wrong` entries become labelled false positives. If you fixed findings with [branch-review-fix](fixing-findings.md) and gave no feedback on them, `accept` counts as valid and `reject` as invalid. Your feedback wins over a disposition.

Only repositories that the maintainer has cleared for mining become cases. Feedback on any other repository stays local.
