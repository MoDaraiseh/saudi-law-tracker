---
name: refresh-status
description: Re-check every saudi-law-tracker source live and update the dated "Current status" table and example output in README.md (and the known-down list) from that run. Use when asked to update the README status, after a scraper fix, or when the status table is more than a few weeks old.
---

# Refresh the status table

Every row in the table comes from a real run on the date it states. Never edit a count or a
status by hand.

1. From a network that can reach the sites (usually the user's machine):
   ```bash
   saudi-law-tracker scrape --dry-run      # per-source found= counts, errors
   saudi-law-tracker status
   ```
   Keep the full output.
2. Update README "Current status (<date>)": one row per source, `working` with the documents
   found, or the failure in plain words (unreachable from this network / site down / selectors
   broken). Keep the date of the last successful scrape for failing sources.
3. If `status` or `query --json` output is quoted under "Example output", replace it with the new
   real output and update its date.
4. Mention the latest weekly live smoke test result (`gh run list --workflow live.yml`) if it
   ran since the last update.
5. Keep `SLT_LIVE_KNOWN_DOWN` in `.github/workflows/live.yml` in step with the table.
6. CHANGELOG.md "Unreleased": one line. Then run the `verify` skill.

If this environment cannot reach the sites, do not run the scrape here and do not fill the table
from memory: ask the user to run step 1 and paste the output.
