---
name: run-agent-evals
description: Run the saudi-law-agent evals (evals/agent/run_evals.py — citation validity, refusal correctness, hallucination rate) safely, from the free self-test to a full paid run, and update the published results only from that run. Use when asked to evaluate the agent, after editing .claude/agents/saudi-law-agent.md, or when the database was re-scraped.
---

# Run the agent evals

The runner drives the `saudi-law-agent` subagent through the `claude` CLI, so every real run
spends the user's Claude usage. Ask before anything beyond steps 1–2.

1. Scorer self-test, offline: `python evals/agent/run_evals.py --self-test`.
2. Preview what would be sent, without spending anything: `--dry-run`.
3. Check the fixtures still match the database. `cited_qa.yaml` was built from a live dump of
   `data/regulations.db`; if the database was re-scraped or the Bureau of Experts selectors
   changed, compare the expected titles and URLs first (query in evals/agent/README.md).
4. Pilot: `--suite cited_qa --limit 3`.
5. Full run: `--out report.json`, and `--judge` for the LLM-graded hallucination pass.
   `--agent-mode native-flag` uses `claude --agent saudi-law-agent` where the installed CLI
   supports it.

## Reading and publishing results

- Before trusting a hallucination flag, read the answer: the regex scorer cannot tell a fabrication
  from a disclosed live check, which the agent is allowed to do. Check each judge reclassification
  against the answer text too.
- A refusal miss may be a correct refusal in new wording: add the phrasing to the scorer's list
  only after reading it, and say so.
- To publish: save the run as `evals/agent/latest_report.json` (earlier reports stay in git
  history) and update the results table in evals/agent/README.md with the run's date. Never
  round up, merge runs, or quote a number that is not in the report.
