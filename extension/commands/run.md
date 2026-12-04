---
description: "Review the implemented feature branch with the branch-review skill"
---

# Review the Implemented Feature

Review the current feature branch with its spec-kit feature as the intent. The review runs the project's documented test and lint commands and changes no source files.

This command does not repeat `/speckit.converge`. Converge finds work that is not built yet and appends it to `tasks.md`. This review finds defects in the code that was built and gives a merge verdict. It never writes tasks.

## User Input

```text
$ARGUMENTS
```

Pass any user input through as extra arguments of the skill.

## Execution

1. Read `.specify/feature.json` and take `feature_directory`. If the file or the directory is missing, ask the user for the feature directory. Do not run a spec-kit script to find it.
2. Run `git status --short`.
   - Clean tree: use `--scope head`.
   - Uncommitted changes: use `--scope worktree`, so that the review covers the implementation as it is now.
3. Load the `branch-review` skill and follow it with the arguments `--spec <feature_directory> --scope <scope>` plus the user input. In oh-my-pi, read `skill://branch-review`. In another agent, invoke its `branch-review` skill.
4. If the `branch-review` skill is not available, say so and stop. Do not improvise a review.

## After the review

Print the report unchanged. Then, depending on its verdict:

- The report has the finding **Feature is not converged**: say that `/speckit.converge` and then `/speckit.implement` come first, and that the review should run again afterwards. Do not append tasks to `tasks.md` yourself.
- **REQUEST CHANGES** or **DISCUSS** with other findings: offer the `branch-review-fix` command that the report prints on its `Fix:` line. Edit files only after the user agrees.
- **APPROVE**: say that the branch is ready for the user's merge or PR step.
