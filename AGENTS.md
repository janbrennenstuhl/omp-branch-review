# omp-branch-review: agent context

This repository is an oh-my-pi (omp) plugin: three skills and nine omp agent
definitions. It also holds a Spec Kit extension that triggers the review.
Read `README.md` for what it does and `docs/how-it-works.md` for how.

## Layout

| Path | Content | Rule |
|---|---|---|
| `package.json` | omp plugin manifest | Keep the `omp` field. Same version as `extension/extension.yml` and the README badge |
| `skills/branch-review/` | The orchestrator skill and its `references/` | Keep `SKILL.md` short; detail belongs in `references/` |
| `skills/branch-review-rubric/` | Evidence and priority rules for every reviewer | The single place for these rules |
| `skills/branch-review-fix/` | The optional fix step | The only part that edits code |
| `agents/br-*.md` | The eight reviewers and the verifier | Read-only. Roles, not models |
| `extension/` | Spec Kit extension: `extension.yml`, `commands/run.md` | The hook stays optional |
| `README.md`, `docs/` | User documentation | Written for users. Contributor notes go in `CONTRIBUTING.md` and here |

## Rules

1. **Reviewers stay read-only.** A `br-*` agent gets no tool that edits files
   or reaches the network. Some agents have `bash`, and their prompts limit it
   to read-only Git commands (`git show`, `git log`, `git blame`, `git diff`).
   Do not give `bash` to an agent that does not need the Git history.
2. **Roles, not models.** Agents use `@role` selectors and end every chain
   with a standard omp role. Only the user docs name models, as
   recommendations, in `docs/models.md` only. Every agent asks for a review
   role first, named `review_<seat>`, so a review never depends on the
   user's everyday `default` role or its effort. The main reviewers use
   `review_primary`, the workhorse. The strongest model is the exception, for
   `review_verify` and `review_security` only. Review roles keep the same name
   and meaning as in omp-speckit-review. Every config in the docs sets each
   review role with a fixed effort, never auto.
3. **Evidence rules live in one place:** `skills/branch-review-rubric/SKILL.md`.
4. **The boundary to `/speckit.converge` stays.** The review does not list
   unbuilt work and does not write `tasks.md`.
5. Write documentation in plain, short sentences. Write "Spec Kit" and
   "oh-my-pi (omp)" in prose; keep ids such as `spec-kit` as they are.
6. Do not change version numbers. The maintainer sets them at release.

## Checks

There is no test suite. The evidence for a change to a prompt, an agent, or a
skill is a review run before and after the change. See `CONTRIBUTING.md`.
