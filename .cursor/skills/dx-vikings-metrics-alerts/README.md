# dx-vikings-metrics-alerts

Builds the DX Vikings + Outreach engineer digest. This skill never posts
to Chat; the Automation handles delivery separately.

## Interactive

```text
/dx-vikings-metrics-alerts
```

## Cursor Automation (repo-backed)

1. This skill lives on `main` in `naik62/DX-Vikings-Metrics-Alerts`.
2. Automation **must** select repo `naik62/DX-Vikings-Metrics-Alerts`.
3. Tools: Jira MCP (+ GitHub MCP optional for INS stale PRs). **No** Google Chat MCP.
4. Copy the [shared Agent instructions](../../../README.md#cursor-automation).
   Set the skill folder, expected Chat space ID, and runtime secret name in
   the Automation. The prompt fetches `main`, uses the build-only skill,
   and verifies the destination before sending.
5. Schedule: one cron per automation (e.g. `30 4 * * *` UTC = 10:00 IST).
