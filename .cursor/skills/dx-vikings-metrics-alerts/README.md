# dx-vikings-metrics-alerts

Builds the DX Vikings + Outreach engineer digest. This skill never posts
to Chat; the Automation handles delivery separately.

## Interactive

```text
/dx-vikings-metrics-alerts
```

## Cursor Automation (repo-backed)

1. This skill lives on `main` in `naik62/DX-Vikings-Metrics-Alerts`.
2. In the Automation repository picker, use **Select Multiple** to attach
   `naik62/DX-Vikings-Metrics-Alerts` and
   `Solutions-and-Technology/infinity-notification-service`. Fetch the skill
   from the metrics repo checkout.
3. Enable Jira MCP for issue reads. The cloud agent reads INS PRs through
   `gh`; GitHub MCP is not required. Delivery uses a webhook, so leave
   Google Chat MCP off.
4. Copy the [shared Agent instructions](../../../README.md#cursor-automation).
   Set the skill folder, expected Chat space ID, and runtime secret name in
   the Automation. The prompt fetches `main`, uses the build-only skill,
   and verifies the destination before sending.
5. Set the trigger using the [UTC schedule examples](../../../README.md#schedule-examples).
