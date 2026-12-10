---
name: diagnose-source
description: Work out why a saudi-law-tracker source shows status error, zero_rows, or STALE — selector drift (a scraper bug to fix) or the site being down or unreachable (record it, don't "fix" it). Use when status or the live smoke test flags a source, a scrape finds 0 documents, or the user asks why a source stopped working.
---

# Diagnose a failing source

There are two different causes, and the fix differs. Do not guess which one it is.

1. **Read the history first.** README "Current status", docs/ASSESSMENT_LOG.md and the scraper
   module's docstring. `sama.py` documents a site-side outage investigated to a root cause:
   re-check it rather than re-diagnosing from scratch.
2. **Reproduce:**
   ```bash
   saudi-law-tracker status --max-age-hours 36
   saudi-law-tracker scrape -s <key> --dry-run
   pytest -m live tests/test_live_smoke.py -k <key> -v
   ```
   Check `logs/` for the run's errors (connection failures, HTTP status, `robots.disallowed`).
3. **Classify:**
   - *Unreachable* (connection errors, DNS, timeouts): may be the site, or this network. Errors
     on several unrelated domains within the same second point at the local network. If
     possible, compare with the weekly GitHub Actions live run, which uses a different network.
   - *Site down or changed content* (error pages, a shell page on every path, an endpoint that
     no longer returns data): confirm on more than one path. This is not a scraper bug.
   - *Selector drift* (the page loads with real content, but the selectors find nothing): fetch
     the page, compare with the test fixture, and fix the scraper with the `add-scraper` skill.
4. **Record what you found**, with the date and the evidence: README status table
   (`refresh-status` skill), docs/ASSESSMENT_LOG.md, and `SLT_LIVE_KNOWN_DOWN` in
   `.github/workflows/live.yml` (add a key that is down; remove one that works again).

Never lower `min_expected_docs` or skip the smoke test to make a broken source look healthy.

This cloud environment may not reach the Saudi sites at all; if requests are refused by the
network, say so and ask the user to run the commands from their own machine.
