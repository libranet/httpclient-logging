# Changelog

All notable changes to this project will be documented in this file.

## 1.1 (2026-12-01)

First release since 1.0 (2023-03-30).

### Breaking changes

- Remove `httpclient_logging.patch.cancel()`; use `httpclient_logging.patch.undo()`, or the cancel-support built into
  `sitecustomize-entrypoints >= 1.1.0`.

- Rename the keyword argument of `set_httpclient_debuglevel()` from `debug_level` to `debuglevel`, matching
  `http.client.HTTPConnection.debuglevel`.

- Remove `httpclient_logging.__copyright__`.

### Changes

- `set_httpclient_debuglevel(0)` now sets the debuglevel to `0`. Before, `0` was treated like "not given" and the
  level was read from `DEBUGLEVEL_HTTPCONNECTION` instead.

- Add `__author__` and `__license__` (the SPDX expression `"MIT"`), and read `__version__` from the installed
  package metadata instead of a hard-coded string (new module `httpclient_logging.about`).

- Add type hints and ship a `py.typed` marker, so type checkers use them.

- Depend on `sitecustomize-entrypoints >= 1.1.0` (was `>= 0.1.0`), plus `importlib-metadata >= 7.0` on Python < 3.10.

- Declare `requires-python = ">=3.8"` without an upper bound; CI tests CPython 3.9 to 3.14.

### Packaging

- Switch the build backend from poetry to hatchling, with standard `[project]` metadata managed by uv.

- Fix the package description, use an SPDX `license = "MIT"` expression with `license-files`, and correct the
  readme: usage, the registered entrypoint and the supported Python versions.

### Development and release tooling

- Publish via a trusted-publishing release workflow (`.github/workflows/releasing.yaml`): builds the sdist and wheel,
  signs build provenance, publishes every push to `main` to TestPyPI, and publishes to PyPI via OIDC Trusted
  Publishing when a GitHub Release is published. No PyPI token is stored anymore.

- `just release` now also creates the GitHub Release (which triggers the PyPI publish) and bumps `main` to the next
  dev-version afterwards; add `bump-stable-version` / `bump-dev-version` recipes. Fix the recipes reading
  `tool.poetry.version` (a poetry-to-uv leftover) instead of `project.version`.

- Add a `zizmor` workflow and `.just/zizmor.justfile` to lint the GitHub Actions workflows for security issues.

- Harden the linting and testing workflows: pass `matrix.python-version` through `env` instead of expanding it
  inline in `run:` (template injection), and pin `just`, `uv` and every action by version or commit SHA.

- Move from poetry to uv for dependency management (`uv.lock`, dependency-groups) and from the makefile to
  justfiles, one per tool; remove `docs/requirements` and the other old-style requirement files.

- Let ruff handle formatting and drop black, isort and flake8; drop tox and nox; add ty, pyroma and mdformat checks
  next to mypy, pylint and pre-commit.

- Add example scripts under `examples/`.

- Fix the tests that relied on `example.com`.

## 1.0 (2023-03-30)

- Refactored and renamed entrypoint into `autoread_dotenv.entrypoint`.

- Add boilerplate-files to comply with Github's [_Community Standards_](https://github.com/libranet/httpclient-logging/community)

- Test releasing via `poetry-release`.

- Convert docs from restructured text to markdown.

- Update project-description in pyproject.toml. [WouterVH]

- Add `readthedocs.yaml`.

- Package created by \[Wouter Vanden Hove <wouter@libranet.eu>\]
