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
4. Agent instructions:

```text
Follow the repo skill at .cursor/skills/dx-vikings-metrics-alerts/SKILL.md.
Run /dx-vikings-metrics-alerts --notify exactly once.
Post only via webhook secret GCHAT_VIKINGS_WEBHOOK.
Do not use Google Chat MCP.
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
