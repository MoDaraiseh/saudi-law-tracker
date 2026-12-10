# CLAUDE.md — saudi-law-tracker

Never add Co-Authored-By trailers, 'Generated with Claude Code' lines, or session links to commits, PR descriptions or tags.

Scrapes regulatory publications from six Saudi government sources (Bureau of Experts, SAMA,
ZATCA, CST/CITC, MHRSD, Umm Al-Qura gazette), stores them in SQLite, diffs each run so only new
or changed documents are reported, and backs the `saudi-law-agent` subagent
(`.claude/agents/saudi-law-agent.md`), which answers questions only from verified stored rows.

## Rules that always apply

- Never invent a legal citation, date, number or status. Every figure in README.md, CHANGELOG.md,
  docs/ASSESSMENT_LOG.md and evals/agent/README.md comes from a real run, with its date.
- A source that is down site-side is reported as down, not "fixed" by loosening a check. Keep
  `min_expected_docs` / `zero_rows` strict for tuned scrapers.
- Only tuned scrapers set `verified=True`; the generic harvester's rows stay `verified=False`.
- Be polite to the government sites: keep the request delay, User-Agent and robots.txt handling.
- Commit in small, focused steps, authored as the repository owner. Push only when asked.

## Commands (repo root; `.venv\Scripts\python` on Windows, `.venv/bin/python` elsewhere)

```bash
pip install -e ".[dev]"                          # once / after dependency changes
ruff check . && ruff format --check src tests    # lint + format
mypy src                                         # strict types
pytest -q                                        # offline tests (live ones excluded by default)
pytest -m live tests/test_live_smoke.py          # hits the real sites
saudi-law-tracker sources | scrape [--dry-run] [-s KEY] | status [--max-age-hours 36] | query ... | export KEY
python evals/agent/run_evals.py --self-test      # agent-eval scorer, offline
```

## Skills (`.claude/skills/`)

- `verify`: lint, format, mypy and offline tests, as CI runs them; before every commit.
- `add-scraper`: add or tune a source scraper with real-snapshot fixtures and tests.
- `diagnose-source`: a source shows `error` / `zero_rows` / STALE: selector drift or site down?
- `refresh-status`: re-check every source live and update the dated status table.
- `run-agent-evals`: run the saudi-law-agent evals (cited QA, refusal, hallucination).

## Layout

- `config/sources.yaml`: source registry (`key`, `scraper`, `enabled`, `base_url`,
  `start_paths`, `min_expected_docs`, ...).
- `src/saudi_law_tracker/`: `config.py` (settings from `.env`, `SLT_*`), `models.py`
  (`RegulatoryDocument`, `ScrapeResult`), `http.py` (polite retrying async client, robots.txt),
  `storage.py` (SQLite `regulations` table, raw snapshots, `data/state/runs.json`), `pipeline.py`
  (scrape → persist → diff → notify; `zero_rows` check), `notify.py`, `cli.py` (Typer).
- `scrapers/base.py` (`BaseScraper`, `@register`), `scrapers/_common.py`
  (`GenericListingScraper`), one module per source; each module's docstring records what is
  known about that portal.
- `utils/dates.py` (Hijri ↔ Gregorian, Arabic-Indic digits), `utils/text.py` (Arabic
  normalisation for dedupe; display text kept as-is).
- `tests/`: offline tests with hand-reduced real snapshots; `test_live_smoke.py` is `-m live`.
- `evals/agent/`: agent eval suites, runner, `latest_report.json`.
- `docs/`: `ASSESSMENT_LOG.md` (findings and how each was verified), `SCHEDULING.md`.
- `scrape.cmd` + `.github/workflows/live.yml`: daily scheduled job and weekly live smoke test
  (`SLT_LIVE_KNOWN_DOWN`).

## Conventions

- Python ≥ 3.11, mypy strict, ruff line length 100. CI runs Ubuntu and Windows, 3.11 and 3.13.
- A document's identity is source + URL + publication date; `last_modified` never feeds the uid.
- CHANGELOG.md: newest first, an "Unreleased" section; assessment findings go in
  docs/ASSESSMENT_LOG.md instead.
