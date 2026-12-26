# DX-Vikings-Metrics-Alerts

Repo for the **DX Vikings + Outreach** engineer digest and **DX Pillar**
health scorecard. Each can be reused by separate Cursor Automations for
different Google Chat destinations.

> [!IMPORTANT]
> Both skills are build-only. Use the same [Agent instructions template](#cursor-automation)
> for each Automation. Configure its expected Chat space and webhook secret
> separately from the skill.

## Cursor Automation

1. Select `naik62/DX-Vikings-Metrics-Alerts` on `main` and enable Jira MCP
   for read-only issue searches. Set the repository selection by scorecard:
   - **DX-Vikings:** In the repository picker, use **Select Multiple** to
     attach this repo and `Solutions-and-Technology/infinity-notification-service`
     (INS). Run the skill-fetch commands from the **metrics repo checkout**.
     The cloud agent reads PRs via `gh`; GitHub MCP is not required.
   - **DX Pillar:** Attach only the metrics repo. The scorecard reads Jira
     and does not query GitHub for metrics.
2. Choose the `<SKILL_FOLDER>`:
   - [`dx-vikings-metrics-alerts`](.cursor/skills/dx-vikings-metrics-alerts/SKILL.md):
     Vikings and Outreach, with a stale INS PR summary.
   - [`dx-pillar-metrics-alerts`](.cursor/skills/dx-pillar-metrics-alerts/SKILL.md):
     Vikings, Apollo, CRM, and Outreach; Jira only.
   Changing the Chat destination does not change the Jira team scope.
3. Use an incoming webhook for the intended Chat space. Store its full URL
   as a Cursor **Runtime Secret**. Keep the existing secret when migrating
   an Automation; for a different space use a separate webhook and secret.
4. Replace any previous `--notify` instructions with the template below. Set
   `<SKILL_FOLDER>` to the chosen folder, `<EXPECTED_SPACE_ID>` to the ID from
   the regular Chat space link, and
   `<TEAM_WEBHOOK_SECRET>` with the secret's **name**, never its value.
5. Run the Automation once and confirm one message appears in the intended
   space. Keep the existing schedule when migrating an Automation.

```text
Run once per trigger. Expected destination: spaces/<EXPECTED_SPACE_ID>.
Read only the webhook environment variable named <TEAM_WEBHOOK_SECRET>.
Without printing its value, verify that it is an HTTPS URL on
chat.googleapis.com on the default HTTPS port, with the exact path
/v1/spaces/<EXPECTED_SPACE_ID>/messages and nonempty key and token parameters.
Stop if a placeholder is unchanged, the secret is missing, or the URL does
not match the expected space. Do not use any other webhook as a fallback.

In the naik62/DX-Vikings-Metrics-Alerts checkout, fetch main:
git fetch --no-tags origin refs/heads/main
git rev-parse --verify FETCH_HEAD

Log the resulting SHA and substitute it in this command:
git show <SHA>:.cursor/skills/<SKILL_FOLDER>/SKILL.md
Stop if any Git command fails.

Use the fetched build-only skill once. Use its validated normal or degraded
message as the body; if it cannot validate either, stop without posting.

POST the validated text once as UTF-8 JSON {"text":"..."} to the verified
webhook with Content-Type: application/json. Preserve line breaks. Do not use
Google Chat MCP, post progress, retry, or follow redirects. Claim success only
with HTTP 200 and a message ID under spaces/<EXPECTED_SPACE_ID>/messages/.
Otherwise report a sanitized error or unconfirmed delivery. Never log the
webhook URL. Then stop.
```

### Schedule examples

For a trigger that uses UTC:

- `30 4,10 * * *` runs daily at **10:00 AM and 4:00 PM IST** in one trigger.
- `30 4 * * *` runs at 10:00 AM IST; `0 10 * * *` runs at 3:30 PM IST.
  Use separate triggers for these two times because their UTC minutes differ.

Check the saved trigger’s next-run preview to confirm the schedule.

### Troubleshoot stale PR access

If GitHub access fails, the Vikings digest keeps the Jira scorecard and marks
**Stale INS PRs** unavailable. Check that both repos are attached and test
from the Automation’s cloud runtime, where the `gh` credentials may differ
from your local session:

```sh
gh pr list --repo Solutions-and-Technology/infinity-notification-service --state open --limit 1 --json number,reviewDecision
```

This checks access only. The skill still needs complete, paginated PR data
to calculate the metric.

## Interactive

Preview in Cursor with this repo open:

```text
/dx-vikings-metrics-alerts
/dx-pillar-metrics-alerts
```

## DX Pillar Automation

Use [the shared template](#cursor-automation) with `dx-pillar-metrics-alerts`.
Replace any older prompt that delegated delivery to `--notify` or pointed
to a separate builder path.

## Reuse DX Pillar for another Chat space

Use the [shared template](#cursor-automation) with a different expected
space ID and a separate webhook secret. The same skill builds the scorecard
for DX-Notifications, DX-Leads, or any other configured destination.
