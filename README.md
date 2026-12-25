# DX-Vikings-Metrics-Alerts

Repo for the **DX Vikings + Outreach** engineer digest skill and Cursor Automations.

## Skill

`.cursor/skills/dx-vikings-metrics-alerts/`

- Posts one Google Chat message via webhook secret `GCHAT_VIKINGS_WEBHOOK` (space `AAQAzmnTBMY`).
- Read-only Jira + GitHub (stale INS PRs).

## Cursor Automation

1. Repo: `naik62/DX-Vikings-Metrics-Alerts` (branch `main`).
2. Tools: Jira MCP (+ GitHub MCP optional). **No** Google Chat MCP.
3. Secret: `GCHAT_VIKINGS_WEBHOOK` = incoming webhook URL for DX-Vikings Chat.
4. Paste this into **Agent instructions**:

```text
In the automation repo, fetch main before collecting any digest data:
git fetch --no-tags origin refs/heads/main
git rev-parse --verify FETCH_HEAD

Log the resulting commit SHA. Read the skill at that exact SHA with:
git show <SHA>:.cursor/skills/dx-vikings-metrics-alerts/SKILL.md
Replace <SHA> with the value returned above. If any Git command fails, stop
without posting. Do not use the checked-out skill, slash command, or reference.md.

Follow the fetched skill once in --notify mode. Keep Jira and GitHub read-only.
Before sending, validate the built message against that same fetched skill:
- Normal digest: use the title and GA-filter link label from Output shape.
- Degraded digest: use the Failure path format; no Links footer is required.
Do not hardcode a title or link label in these Agent instructions.

Make at most one webhook POST via GCHAT_VIKINGS_WEBHOOK. Do not use Google Chat MCP.
Claim success only with HTTP 200. Then stop.
```

5. Schedule (UTC), one cron per automation:
   - 10:00 IST → `30 4 * * *`
   - 15:30 IST → `0 10 * * *`

## Interactive

In Cursor with this repo open:

```text
/dx-vikings-metrics-alerts --notify
```
