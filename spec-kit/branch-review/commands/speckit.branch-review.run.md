---
description: "Review the implemented feature branch with the branch-review skill"
---

# Review the Implemented Feature

Review the current feature branch against its spec-kit feature. The review runs the project's documented test and lint commands and changes no source files.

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

- **REQUEST CHANGES** or **DISCUSS**: offer two ways forward. Edit files only after the user chooses.
  - Fix directly: load the `branch-review-fix` skill with the bundle path that the report prints.
  - Through spec-kit: append the report's follow-up task lines to `tasks.md` in the feature directory, then run `/speckit.implement`.
- **APPROVE**: say that the branch is ready for the user's merge or PR step.
