# Investigation: Tholos issue 84

Checked on 2026-12-26 against `main` at `df467d9` (version 0.4.0).

## Problem

The README said CI runs "1,092 tests" and its BibTeX entry said version 0.1.3. Both were out of date.

## Root cause

- The test count was typed by hand. The suite had 1,191 tests in the morning and 1,199 after that day's merges, so any fixed number goes stale.
- `pyproject.toml` holds the authoritative version. release-please updates it together with `tholos/__init__.py`, `CITATION.cff`, `tests/test_package.py` and `uv.lock`. `README.md` is not in its file list, and no test compares the README with the package version.

Version 0.4.0 was released while this fix was being prepared, which changed the correct value from 0.3.0 to 0.4.0. The BibTeX version will go stale again at the next release. A lasting fix means changing the release configuration, which the contributing guide says needs a maintainer's approval first.

## Fix

Two lines in `README.md`:

- "CI runs all [1,092 tests](tests/)" becomes "CI runs all [tests](tests/)"
- `version = {0.1.3}` becomes `version = {0.4.0}`

## Test results

Linux, Python 3.13 only. Python 3.11 and 3.12 were not tested locally.

| Check | Result |
|---|---|
| `uv run pytest -q tests/test_package.py tests/test_release.py` | 5 passed |
| Full pytest suite, run as four separate groups | 1,199 passed |
| `uv run ruff check` | Passed |
| `rg -n '1,092\|version = \{0\.1\.3\}' README.md` | No matches |
| `git diff --check` | Clean |

There is one Starlette deprecation warning, which also appears without the change.

## Architecture

- `tholos/cli.py` starts the server in `web.py`. `telegram.py` is an optional second interface.
- `web.py` starts `worker.py`, which queues due schedules, claims runs and passes them to `runner.py`.
- `runner.py` builds the prompt, calls the model, checks `rules.py` and runs tools through `tools.py`.
- `workspace.py` stores data in SQLite through `db.py`.

[GitDiagram's overview](https://gitdiagram.com/mertkayacs/tholos) has the right file paths, but differs from the source here:

| Diagram | Source |
|---|---|
| The prompt builder calls the model | `runner.py` calls the model |
| No link from worker to runner | `worker.py` calls `runner.run_one`, the main execution path |
| The web server starts runs in the runner | `web.py` only sends approvals and answers there |
| The CLI and Telegram connect to nothing | The CLI starts the web app; Telegram calls the runner and wakes the worker |
