# dx-vikings-metrics-alerts

DX Vikings + Outreach engineer digest → Google Chat via webhook.

## Interactive

```text
/dx-vikings-metrics-alerts --notify
```

Requires secret/env `GCHAT_VIKINGS_WEBHOOK` (incoming webhook for space `AAQAzmnTBMY`).

## Cursor Automation (repo-backed)

1. This skill lives on `main` in `naik62/DX-Vikings-Metrics-Alerts`.
2. Automation **must** select repo `naik62/DX-Vikings-Metrics-Alerts`.
3. Tools: Jira MCP (+ GitHub MCP optional for INS stale PRs). **No** Google Chat MCP.
4. Secret: `GCHAT_VIKINGS_WEBHOOK`.
5. Agent instructions — short pointer only:

```text
Follow the repo skill at .cursor/skills/dx-vikings-metrics-alerts/SKILL.md.
Run /dx-vikings-metrics-alerts --notify once.
Post only via webhook secret GCHAT_VIKINGS_WEBHOOK.
Do not use Google Chat MCP. Claim success only with HTTP 200.
```

6. Schedule: one cron per automation (e.g. `30 4 * * *` UTC = 10:00 IST).
