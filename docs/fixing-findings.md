# Fixing findings

[← Back to README](../README.md)

The review is read-only. `branch-review-fix` is the separate step that acts on it: it triages the findings, fixes the real ones with regression tests, and groups the fixes into commits.

> [!NOTE]
> Unlike the review, this skill edits code and creates commits. It never pushes and never amends commits that existed before.

## Start it

```text
/skill:branch-review-fix                       # the newest review of this branch
/skill:branch-review-fix 4f2a91c               # the review of commit 4f2a91c
/skill:branch-review-fix 4f2a91c F1 F3 S2      # only these findings
/skill:branch-review-fix 4f2a91c --skip F2     # all findings except F2
/skill:branch-review-fix <directory>           # a bundle directory, saved or local://
/skill:branch-review-fix <pasted findings>     # findings from any reviewer
/skill:branch-review --fix                                 # review, then fix, in one go
```

Every finding in the report has an ID: `F1`, `F2`, ... for findings and `S1`, `S2`, ... for simplification opportunities. The report ends with the fix command for its P0 and P1 findings, ready to copy. An ID that does not exist in the bundle stops the run with the list of valid IDs.

**Run it in a new session.** A review of a large change can fill most of the context window, so start the fix step in a fresh omp session. The review saved its bundle under `.git/branch-review/`, so the fix step finds it from any session and any worktree of the repository. Without an argument it takes the newest review of the current branch whose commit is `HEAD` or an ancestor of it. If two reviews fit equally well, it asks. To stay in the same session, `/clear` first. That empties the context and keeps the session's `local://`.

Pasted findings from a human or another tool work too. They are treated as unverified and checked first.

## What it does

1. **Groups** findings that one fix would resolve.
2. **Investigates** each one by reading the cited code. A finding is a claim with evidence, not an order.
3. **Decides** a disposition per finding:

   | Disposition | Meaning |
   |---|---|
   | `accept` | The defect is real and this branch should fix it. |
   | `partial` | Part of it is real. |
   | `reject` | The code is correct or the behavior is deliberate, with the line that shows it. |
   | `defer` | Real, but out of scope for this branch, with a reason you can check. |

4. **Plans** before the first edit: root cause, approach, files, regression test, and planned commits.
5. **Fixes** with the smallest change, adding a focused regression test for each behavior change.
6. **Commits** in coherent groups that follow your project's conventions.
7. **Re-checks** the fix commits once if a P0 or P1 was fixed.

## When it stops and asks

It proceeds on its own when every fix is local and obvious. It shows you the plan and waits when:

- two reasonable fixes exist, or a fix changes public behavior, a schema, or an architectural rule,
- it wants to reject or defer a P0 or P1,
- more than about ten files would be touched,
- the checkout has moved away from the reviewed revision in a cited file.

P2 questions to the author are put to you, not "fixed".

## What you get back

```markdown
| Finding | Priority | Disposition | Evidence | Commit |
|---|---|---|---|---|
| F2: Reject expired tokens | P1 | accept | `refresh.go:88` skips the expiry check | `a1b2c3d` |
```

Below the table: changed files, the verification that ran with its results, the commits, and open questions.

## Good to know

- **Simplification opportunities are optional.** They are applied only when you ask for them, for example by naming `S1`.
- **Spec Kit projects:** work that is not built yet is unfinished implementation, not a defect. It is deferred to `/speckit.converge` and `/speckit.implement`. Spec, plan, and tasks are never edited to make a finding disappear.
- **Records:** `remediation.md` and `dispositions.json` are written to the review bundle, so you can see later what was decided and why.
