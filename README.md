# Git Template

The Git template for cloned repos

## What's this now?

Git hooks, in Bash, that git copies into every repo you clone or `git init`.

* **Pre-Commit Runner** (`pre-commit`) - Runs every executable `pre-commit-*` hook, and
  fails if any of them fails
* **Branch Checker** (`pre-commit-check-branch`) - Asks before you commit to a
  _protected_ branch (main, master, production, release, development)
* **Tag Checker** (`pre-commit-tagmatch`) - Asks before you commit added lines that
  match a pattern
* **Linter** (`pre-push`) - In repos with Python, runs ruff, mypy, isort, black, and
  pylint before a push. It skips any that aren't installed. `LINTCONFIG` sets the config
  file, which defaults to `~/pyproject.toml`

Set `GIT_NO_VERIFY=1` to skip the pre-commit hooks, or use `git push --no-verify` to
skip the linting.

## Setup

1. Clone this repo

    ```bash
    git clone <this_repo> ~/.gittemplate
    ```

1. Set it as the global template

    ```bash
    git config --global init.templatedir '~/.gittemplate'
    ```

1. Set the pattern the tag checker looks for

    ```bash
    git config --global hooks.tagmatchpattern 'jweir|todo'
    ```

1. Clone your repositories. Git copies the hooks into each new clone.

Git doesn't overwrite hooks a repo already has. To update an existing repo, copy the
hooks into its `.git/hooks` directory.
