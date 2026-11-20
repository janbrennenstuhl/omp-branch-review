# Report format

## Prose

If a skill named `simple-english` is available, read `skill://simple-english` and apply it in pragmatic mode to all report prose, including its self-check. Otherwise: short sentences, one fact per sentence, active voice, no filler.

- Write **Problem** and **Evidence** as descriptive text and **Smallest fix** as an instruction.
- Leave code, paths, identifiers, requirement IDs, lens and simplification tags, priorities, and verdict words exact.
- Never change facts, confidence values, or line references to shorten the text.

## Template

```markdown
## Branch Review: <PR #N: title | branch> @ <HEAD label> → <BASE>

**Scope:** <mode, merge-base, file count, changed lines, base drift, ignored local changes>
**Intent:** <source: spec-kit feature <dir> | PR body and issues | commits> (<n> requirements)
**Verdict:** APPROVE / DISCUSS / REQUEST CHANGES
**Reviewers:** <name (model), ...>. Verified <k> of <c> candidates.
**Checks:** <`go test ./...` fail (2 of 31), `go build ./...` pass | not run: <reason>>
**Judge:** <model, n files triaged, m duplicate pairs merged | not used>

### Findings
- P1 | completeness | confidence: 0.85 | `path/to/file:line` | FR-003 | sources: Spec, FreshEyes
  **Problem:** ...
  **Evidence:** ...
  **Smallest fix:** ...

### Spec conformance
<covered> of <total> requirements covered. Tasks: <done> of <total> done, <phantom> done without code.

| ID | Status | Code | Test | Note |
|---|---|---|---|---|
| FR-003 | missing | – | – | see finding 1 |
| US2/AC1 | partial | `path:line` | – | no test asserts the 409 response |
| SC-002 | unverifiable | | | needs a load measurement |

Follow-up tasks:
- [ ] Reject expired tokens in `internal/auth/refresh.go`, per FR-003 (missing)

### Simplification opportunities
- `path/to/file:42` | `stdlib`: 27-line parser. Use `URLSearchParams` instead.

net: -26 lines possible.

### Coverage gaps
- Security did not finish after one retry. Security was not reviewed.
```

## Rules

- Order findings by priority, then confidence.
- **Spec conformance** appears only with a spec-kit feature or an intent with requirement IDs. The table lists only rows that are not `covered`. If every row is covered, print the count line alone.
- **Checks** lists every command from `checks.md` with its result. A finding from a failing check has the source `Checks`. Never describe a behavior as working because checks passed. Omit the **Judge** line when the judge was not used.
- **Coverage gaps** appears only when a reviewer failed, a planned reviewer was skipped, a part of the diff was not reviewed, a check could not run, or a check fails on the merge-base as well. With a gap in `Correctness` or `Spec`, the verdict cannot be APPROVE.
- For a mixed branch, split **Findings** into named subsections: the primary feature first, then each material adjacent change. Label the verdict as branch-wide and say which subsection drives it. Group simplification opportunities the same way when they span more than one change.
- Empty sections read `No verified findings.` or `No verified simplification opportunities.`
- Simplification tags are only `delete`, `stdlib`, `native`, `yagni`, or `shrink`. Keep correctness, security, performance, testing, validation, and accessibility concerns out of that section.
- No praise, no scores beyond the conformance count, no generic action plans, no list of dropped suspicions. Dropped candidates are in `findings.json`.
- End with the bundle path, so the reader can open `findings.json`.
