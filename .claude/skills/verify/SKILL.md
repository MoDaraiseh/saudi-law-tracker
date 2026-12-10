---
name: verify
description: Run the full local validation for saudi-law-tracker exactly as CI does (ruff lint, ruff format check, strict mypy, offline pytest) and report the results. Use after any code, config or docs change in this repo, before committing, or when asked to check, validate or test the project.
---

# Verify a change

Run from the repo root, in this order, and stop to fix the first failure before moving on. Use
`.venv\Scripts\python -m ...` on Windows, `.venv/bin/python -m ...` elsewhere.

1. Lint: `ruff check .` (`ruff check --fix .` fixes import order and most issues).
2. Format: `ruff format --check src tests` (`ruff format src tests` to apply).
3. Types: `mypy src` (strict, with the pydantic plugin).
4. Tests: `pytest -q`. Offline only: `live` tests are excluded by `addopts`, and HTTP is mocked
   with `pytest-httpx` and hand-reduced real snapshots.

Report: each command, pass/fail, the test count, and for failures the first error with its file
and line. Say plainly when everything passed.

## What this does not check

- Whether the real sites still match the selectors. That is `pytest -m live
  tests/test_live_smoke.py` (network; see the `diagnose-source` skill), run by `scrape.cmd` daily
  and by `.github/workflows/live.yml` weekly.
- CI also runs on Windows and Python 3.13. For path handling or date code, think about both.

## After pushing

```bash
id=$(gh run list --workflow ci.yml --limit 1 --json databaseId -q '.[0].databaseId')
gh run watch "$id" --exit-status
```
