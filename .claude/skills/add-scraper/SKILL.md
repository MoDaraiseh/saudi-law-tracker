---
name: add-scraper
description: Checklist for adding a new Saudi regulatory source, or turning a generic-harvester source into a tuned scraper, so it matches the existing scrapers' registration, verified-row rules, real-snapshot tests and docs. Use when asked to track a new government site, write or rewrite a scraper, or fix a scraper's selectors.
---

# Add or tune a scraper

Follow the existing modules in `src/saudi_law_tracker/scrapers/` (`zatca.py` for a JSON API,
`umm_al_qura.py` / `mhrsd.py` for HTML listings, `bureau_of_experts.py` for detail-page
enrichment).

## Register it

1. A block in `config/sources.yaml`: `key`, `name`, `name_ar`, `scraper`, `enabled`, `base_url`,
   `start_paths`, `categories`, and any per-source limits (`max_pages`, `max_items`).
2. A module with `@register("<scraper>")` on a `BaseScraper` subclass. Start from
   `GenericListingScraper` (it snapshots HTML and harvests links, `verified=False`) and override
   `discover()` with real selectors once the markup is known.
3. While a scraper is untuned, set `min_expected_docs: 0` for it. Once it emits `verified=True`
   rows, remove that override so finding nothing becomes a `zero_rows` error.

## Find the real markup first

- Fetch the live page or endpoint and save it; write what you learn (endpoints, selectors, date
  formats, quirks) in the module docstring, dated. Leave `TODO(selectors)` notes for gaps.
- Respect robots.txt and the request delay; do not hammer a site to find its API.
- Dates are usually Hijri: convert with `utils/dates.py`; keep `last_modified` separate from
  publication dates.

## Tests (`tests/test_scrapers_<source>.py`)

- Fixtures are hand-reduced copies of real responses, with a comment saying where and when they
  were fetched. Never invent markup.
- Cover: rows parsed with title, URL, dates and `verified=True`; a page without the expected
  element; Arabic-Indic digits and Hijri dates if the source uses them.
- `tests/test_scrapers_registry.py` must still pass (every enabled source has a registered scraper, tuned scrapers emit
  `verified=True`, and `SLT_LIVE_KNOWN_DOWN` names real sources).

## Everywhere else

- `pytest -m live tests/test_live_smoke.py -k <key>` once, from a network that can reach the site.
- README: "Sources tracked" table and the dated "Current status" table (`refresh-status` skill).
- CHANGELOG.md "Unreleased", and docs/ASSESSMENT_LOG.md if it closes or opens a finding.
- If the source is known down, add it to `SLT_LIVE_KNOWN_DOWN` in `.github/workflows/live.yml`.
- Then run the `verify` skill.
