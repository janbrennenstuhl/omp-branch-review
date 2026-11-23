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
- **F1** · P1 | completeness | confidence: 0.85 | `path/to/file:line` | FR-003 | sources: Spec, FreshEyes
  **Problem:** ...
  **Evidence:** ...
  **Smallest fix:** ...

### Requirement coverage
<covered> of <total> requirements covered.

| ID | Status | Code | Test | Note |
|---|---|---|---|---|
| AC-2 | missing | – | – | see F1 |
| AC-4 | partial | `path:line` | – | no test asserts the 409 response |
| AC-5 | unverifiable | | | needs a load measurement |

### Simplification opportunities
- **S1** · `path/to/file:42` | `stdlib`: 27-line parser. Use `URLSearchParams` instead.

net: -26 lines possible.

### Coverage gaps
- Security did not finish after one retry. Security was not reviewed.

Bundle: `local://branch-review/<short-head>/`
Fix: `/skill:branch-review-fix local://branch-review/<short-head>/ F1 F2` (or no IDs for all findings)
```

## Rules

- Order findings by priority, then confidence.
- **IDs.** Number findings `F1`, `F2`, ... and simplification opportunities `S1`, `S2`, ... in report order. For a mixed branch, keep one sequence across all subsections. Each item starts with its ID. Refer to a finding by its ID everywhere else in the report, for example `see F2` in the coverage table. An ID is unique within one bundle; outside the session, a finding is `<short-head>/F2`. Write the same ID into `findings.json` as `report_id`.
- **Requirement coverage** appears only when the intent has requirement IDs and is not a spec-kit feature. The table lists only rows that are not `covered`. If every row is covered, print the count line alone.
- **Spec-kit feature:** never print a coverage section, a conformance count, or task lines. The inventory of unbuilt work belongs to `/speckit.converge`. Unbuilt work appears once, as the finding **Feature is not converged** from `references/spec-kit.md`, in this form:

  ```markdown
  - **F1** · P1 | completeness | confidence: 0.9 | `specs/012-token-refresh/tasks.md` | FR-007, US2/AC3, T014 | sources: Spec
    **Problem:** Feature is not converged. Three items have no implementing code.
    **Evidence:** FR-007: no rate limit on `/refresh`. US2/AC3: no revocation path. T014: marked done, `Revoke` is never called.
    **Smallest fix:** Run `/speckit.converge`, then `/speckit.implement`, then review again.
  ```
- **Checks** lists every command from `checks.md` with its result. A finding from a failing check has the source `Checks`. Never describe a behavior as working because checks passed. Omit the **Judge** line when the judge was not used.
- **Coverage gaps** appears only when a reviewer failed, a planned reviewer was skipped, a part of the diff was not reviewed, a check could not run, or a check fails on the merge-base as well. With a gap in `Correctness`, `Spec`, or `Security`, the verdict cannot be APPROVE.
- For a mixed branch, split **Findings** into named subsections: the primary feature first, then each material adjacent change. Label the verdict as branch-wide and say which subsection drives it. Group simplification opportunities the same way when they span more than one change.
- Empty sections read `No verified findings.` or `No verified simplification opportunities.`
- Simplification tags are only `delete`, `stdlib`, `native`, `yagni`, or `shrink`. Keep correctness, security, performance, testing, validation, and accessibility concerns out of that section.
- No praise, no scores beyond the coverage count, no generic action plans, no list of dropped suspicions. Dropped candidates are in `findings.json`.
- End with the bundle path, so the reader can open `findings.json`. When the report has findings or simplification opportunities, add the fix command with the IDs of the P0 and P1 findings filled in, or of all findings when there is none above P2. Then add the feedback command: `/skill:branch-review-feedback local://branch-review/<short-head>/ F<n> <label>: <note>`.
