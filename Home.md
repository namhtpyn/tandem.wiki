<!-- MIRROR of the tandem-ops skill (source of truth). The owner wiki edits win: the loop diffs and merges them back into the skill. -->

# Tandem — process wiki

Published mirror of the autonomous SDLC loop's process docs. **Source of truth lives in the agent's ops skill**; this wiki publishes it. Owner edits here win and are merged back into the skill.

| Page | Contents |
|---|---|
| [[Watchlist]] | watchdog invariants checked against PROD every 10 min |
| [[Runbooks]] | ship chain: gates → PR → merge → release → bump → verify, incl. pre-flight + rollback |
| [[Process changelog]] | every process improvement the loop applies to itself |

- Repo: https://github.com/namhtpyn/tandem · Prod: https://work.ultranomic.net
- Loop: probe (10m, no-LLM) → build pass (hourly, 24/7) → critic (2×/day, dead-man's switch + adversarial diff review + retro)
