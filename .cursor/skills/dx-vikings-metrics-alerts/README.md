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
5. Copy **Agent instructions** from the [repo README](../../../README.md#cursor-automation).
   They fetch `main` and validate against the fetched skill on every run.
6. Schedule: one cron per automation (e.g. `30 4 * * *` UTC = 10:00 IST).
