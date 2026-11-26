# Contributing to branch-review

Thank you for helping. Bug reports, false-positive reports, documentation fixes, and prompt improvements are all welcome.

By taking part you agree to the [Code of Conduct](CODE_OF_CONDUCT.md). Security problems go through [SECURITY.md](SECURITY.md), not through public issues.

## What is in this repository

[AGENTS.md](AGENTS.md) has the layout and the rules in short form, for people and coding agents alike.

branch-review is an [oh-my-pi](https://github.com/can1357/oh-my-pi) (`omp`) plugin. It has no build step and no runtime code. Everything is Markdown and YAML:

| Path | Content |
|---|---|
| `skills/branch-review/` | The orchestrator skill and its references. |
| `skills/branch-review-rubric/` | The evidence and priority rules that every reviewer loads. |
| `skills/branch-review-fix/` | The optional fix step. |
| `agents/br-*.md` | The eight reviewers and the verifier. |
| `extension/` | The Spec Kit extension. |
| `docs/` | User documentation. |

## Set up

```sh
git clone https://github.com/janbrennenstuhl/omp-branch-review.git
cd omp-branch-review
omp plugin link .
```

The link is a symlink, so your edits apply to the next `omp` session without a reinstall.

## Report a problem

Open an issue with the matching template. The most useful reports contain:

- the `omp` version (`omp --version`) and the branch-review version,
- the command you ran, with its flags,
- the models behind your review roles (see [docs/models.md](docs/models.md)),
- the relevant part of the report, and of `findings.json` from the review bundle.

**Remove private code and secrets before you post.** A report and a bundle quote the code under review.

A false positive (a finding that is wrong) and a false negative (a real defect that the review missed) are both bugs. For either one, a small public reproduction is worth more than a description.

## Change a prompt, an agent, or a skill

There is no test suite, so the evidence for a change is a review run.

1. Find or build a branch that shows the problem.
2. Run the review before and after your change, with the same models and flags.
3. Put both results in the pull request: what was reported before, what is reported now.

Rules that keep the plugin coherent:

- **Reviewers stay read-only.** A `br-*` agent gets no tool that edits files or reaches the network. Some agents have `bash`, and their prompts limit it to read-only Git commands (`git show`, `git log`, `git blame`, `git diff`). Do not give `bash` to an agent that does not need the Git history. The review never edits, commits, pushes, installs, or comments on GitHub. See [docs/how-it-works.md](docs/how-it-works.md#safety).
- **Agents name roles, not models.** Use `@role` selectors in `model:` and end every chain with a standard `omp` role, so that the plugin works without extra configuration. Every agent asks for a review role first, so a review does not depend on the user's everyday `default` role or its effort. The main reviewers use `review_primary`, then `default`. Put an agent on the strongest model (`review_verify`, `review_security`, then `slow`) only if one wrong call there changes the verdict. Name a new role `review_<seat>`, reuse the name speckit-review has for the same seat, and document it in [docs/models.md](docs/models.md) with a fixed effort.
- **Evidence rules live in one place.** Change `skills/branch-review-rubric/SKILL.md` instead of repeating a rule in each agent.
- **The boundary to `/speckit.converge` stays.** The review does not list unbuilt work and does not write `tasks.md`. See [docs/spec-kit.md](docs/spec-kit.md).
- **Keep prompts short.** Add an instruction only when a run shows that it changes the result.

## Change the documentation

Write short, plain sentences. Update the README and the guide under `docs/` together when a flag, a role, or a default changes. Check that relative links and anchors still resolve.

## Commits and pull requests

- Use [Conventional Commits](https://www.conventionalcommits.org/): `fix: ...`, `feat: ...`, `docs: ...`, `chore: ...`.
- Sign off every commit with `git commit -s`. The sign-off certifies the [Developer Certificate of Origin](https://developercertificate.org/).
- Keep one topic per pull request.
- Add a line to the `Unreleased` section of [CHANGELOG.md](CHANGELOG.md) for every change a user can notice.
- Do not change version numbers. The maintainer sets them at release, in `package.json`, `extension/extension.yml`, and the README badge.

## Releases

The maintainer releases. The steps:

1. Set the version in `package.json`, `extension/extension.yml`, and the README badge.
2. Move the `Unreleased` lines in [CHANGELOG.md](CHANGELOG.md) to a new entry for that version.
3. On GitHub, open **Actions**, select **Release**, and run it on `main`.

The workflow checks the version and the changelog entry. Then it creates the tag and publishes the release with the changelog entry as notes.

## License

Your contribution is licensed under the [MIT License](LICENSE.md) of this project.
