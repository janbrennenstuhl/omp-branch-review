# Security Policy

## Supported versions

Only the latest release gets security fixes.

| Version | Supported |
|---|---|
| 2.x | Yes |
| 1.x | No |

## Report a vulnerability

**Do not open a public issue.** Use GitHub's private reporting instead:

[Report a vulnerability](https://github.com/janbrennenstuhl/omp-branch-review/security/advisories/new)

Please include:

- the branch-review version and the `omp` version,
- what an attacker controls (for example the content of a pull request) and what they gain,
- the steps or a minimal repository that reproduce it,
- the models behind your review roles, if the behavior depends on the model.

You can expect a first answer within 7 days. Once a fix is released, the advisory is published and credits you, unless you prefer otherwise.

## What counts

branch-review reads code that it must not trust, including pull requests from forks. Its [safety guarantees](docs/how-it-works.md#safety) are the security boundary. Reports that break one of them are in scope, for example:

- Content in a diff, a PR description, or a spec makes the review edit files, commit, push, install something, or comment on GitHub.
- Project checks run for a fork PR, or the review runs a command that the project does not document.
- A reviewer or the verifier gets access to a tool that writes or reaches the network.
- Reviewed content makes a reviewer or the verifier use `bash` for anything other than read-only Git commands.
- Reviewed content makes the review hide or drop a real finding in a way that the report does not show (prompt injection against the verdict).
- The PR worktree is not isolated from your working tree.

## What does not count

- A wrong or a missed finding without an attacker. That is a normal bug: open an issue.
- Vulnerabilities in `omp`, in Spec Kit, or in a model provider. Report them to those projects.
- Code that is sent to the model providers you configured. That is how the review works. See [docs/models.md](docs/models.md) for local options.
