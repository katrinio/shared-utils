# Repository Guidelines

## Project Structure & Module Organization

This repository publishes reusable pre-commit hooks for Poetry-based Python projects.

- `.pre-commit-hooks.yaml` is the public hook manifest. Keep hook IDs stable because consumer repositories reference them directly.
- `hooks/` contains executable hook implementations. `hooks/check-git-identity` validates the effective Git author and committer.
- `.github/workflows/python-quality.yml` is the reusable workflow with Ruff, MyPy and pytest. Consumers pin it to a tag: keep the inputs and their defaults compatible. Check it with `actionlint`.
- `.github/workflows/release.yml` defines semantic-release rules and `v<version>` tags.
- `.github/workflows/release.yml` creates draft GitHub releases after pushes to `main`.
- `README.md` documents consumer setup and required environment variables.

There is no application source tree, build output, or asset directory.

## Development and Validation Commands

No build step is required. Validate changes from the repository root:

```sh
pre-commit validate-manifest .pre-commit-hooks.yaml
git diff --check
GIT_EXPECTED_NAME="$(git config user.name)" \
  GIT_EXPECTED_EMAIL="$(git config user.email)" \
  hooks/check-git-identity
pre-commit try-repo . check-git-identity --all-files
```

`try-repo` requires the repository to have a committed `HEAD`. Ruff, MyPy, and Poetry hooks run in consumer projects, where those tools must be available through Poetry.

## Coding Style & Naming Conventions

Write hook scripts as portable POSIX shell (`#!/bin/sh`) with `set -eu`. Use two-space indentation in YAML and JSON, lowercase kebab-case hook IDs, and descriptive executable names under `hooks/`. Avoid dependencies unless a hook genuinely cannot use Git, shell, Poetry, or existing project tools.

When adding or renaming a hook, update both `.pre-commit-hooks.yaml` and `README.md`. Preserve executable permissions on shell hooks.

## Testing Guidelines

There is currently no automated test suite. Every change must pass manifest validation and `git diff --check`. Exercise changed scripts directly and use `pre-commit try-repo` for integration behavior. For non-trivial parsing or branching, add a focused regression test rather than a broad test framework.

## Commit & Pull Request Guidelines

Use Conventional Commits, as required by semantic-release: `feat:` creates a minor release, `fix:` creates a patch, `chore(deps):` (an updated runtime dependency) also creates a patch, and a breaking change creates a major release. Types such as `docs:`, `refactor:`, `test:`, and `ci:` do not publish a release.

Pull requests should explain the consumer-visible behavior, list validation commands run, and show the updated configuration snippet when the public hook interface changes. Link relevant issues; screenshots are unnecessary for this repository.

## Security & Configuration

Never commit expected names, email addresses, tokens, or secret-manager output. Identity values must enter through `GIT_EXPECTED_NAME` and `GIT_EXPECTED_EMAIL`. Keep workflow permissions minimal and pin third-party actions to reviewed versions.
