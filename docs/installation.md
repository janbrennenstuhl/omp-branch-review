# Installation

[← Back to README](../README.md)

You need [oh-my-pi](https://github.com/can1357/oh-my-pi) (`omp`) and git.

There are two parts:

| Part | What it gives you | Install |
|---|---|---|
| **omp plugin** | The `branch-review`, `branch-review-fix`, and `branch-review-feedback` skills and the reviewer agents | Once per user |
| **Spec Kit extension** | A `/speckit.branch-review.run` command and an optional hook after `/speckit.implement` | Once per project, optional |

## 1. The omp plugin

```sh
git clone https://github.com/janbrennenstuhl/omp-branch-review
omp plugin link ./omp-branch-review
```

`omp plugin link` links the clone into omp's plugin directory. omp loads the
skills and the agents from it, and `git pull` in the clone updates them.

Check it:

```sh
omp plugin list
```

Remove it:

```sh
omp plugin uninstall omp-branch-review
```

## 2. Model roles

The review works with the models you already have configured. For better
results, set a model for each review role in `~/.omp/agent/config.yml`. See
[Models](models.md) for what each role needs and which models to start with.

## 3. The Spec Kit extension (optional)

In a Spec Kit project:

```sh
specify extension add --dev <path to the clone>/extension
```

This needs Spec Kit 0.2.0 or later. It adds two things:

- the command `/speckit.branch-review.run`, which starts the review;
- an **optional** `after_implement` hook. When `/speckit.implement` finishes,
  Spec Kit offers the review and you decide.

When to accept the hook, and how the review works with `/speckit.converge`:
[Spec Kit](spec-kit.md).

Remove it:

```sh
specify extension remove branch-review
```
