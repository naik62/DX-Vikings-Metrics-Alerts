# DX-Vikings-Metrics-Alerts

Repo for the **DX Vikings + Outreach** engineer digest and **DX Pillar**
health scorecard, with separate Cursor Automations and Google Chat destinations.

> [!IMPORTANT]
> The existing `--notify` instructions below are for the DX-Vikings and
> DX-Pillar deployments only. If you're setting up a new destination, start
> with [the reuse template](#reuse-dx-pillar-for-another-chat-space). It uses
> the build-only skill and keeps delivery in your Automation.

## Reuse DX Pillar for another Chat space

1. Select this repo and `main` for the new Automation. Enable read-only Jira
   access. The [build-only skill](.cursor/skills/dx-pillar-scorecard/SKILL.md)
   reports on Vikings, Apollo, CRM, and Outreach; changing the Chat
   destination does not change the Jira team scope.
2. Create an incoming webhook in the intended Chat space. Store its full URL
   as a new Cursor **Runtime Secret**. Do not copy the existing DX secrets.
3. Paste the template below into the new Automation only. Replace
   `<EXPECTED_SPACE_ID>` with the ID from the regular Chat space link and
   `<TEAM_WEBHOOK_SECRET>` with the secret's **name**, never its value.
4. Run the new Automation once and confirm it posts only to the intended
   space before enabling its schedule.

```text
Run once per trigger. Expected destination: spaces/<EXPECTED_SPACE_ID>.
Read only the webhook environment variable named <TEAM_WEBHOOK_SECRET>.
Without printing its value, verify that it is an HTTPS URL on
chat.googleapis.com with the exact path /v1/spaces/<EXPECTED_SPACE_ID>/messages.
Stop if a placeholder is unchanged, the secret is missing, or the URL does
not match the expected space. Do not use any other webhook as a fallback.

In the automation repo, fetch main:
git fetch --no-tags origin refs/heads/main
git rev-parse --verify FETCH_HEAD

Log the resulting SHA and substitute it in this command:
git show <SHA>:.cursor/skills/dx-pillar-scorecard/SKILL.md
Stop if any Git command fails.

Use the fetched build-only skill once. Use its validated normal or degraded
message as the body; if it cannot validate either, stop without posting.

POST the validated text once as JSON {"text":"..."} using the verified webhook.
Preserve the line breaks. Do not use Google Chat MCP, retry, or follow redirects.
Claim success only with HTTP 200 and a message ID under
spaces/<EXPECTED_SPACE_ID>/messages/. Then stop.
```

## Skill

`.cursor/skills/dx-vikings-metrics-alerts/`

- Posts one Google Chat message via webhook secret `GCHAT_VIKINGS_WEBHOOK` (space `AAQAzmnTBMY`).
- Read-only Jira + GitHub (stale INS PRs).

## Cursor Automation

This configuration is for the existing DX-Vikings Chat destination.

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

Preview in Cursor with this repo open:

```text
/dx-vikings-metrics-alerts --dry-notify
```

## DX Pillar Automation

This configuration is for the existing **DX-Notifications** destination.
For another space, use [the reuse template](#reuse-dx-pillar-for-another-chat-space).

The [DX Pillar delivery skill](.cursor/skills/dx-pillar-metrics-alerts/SKILL.md)
loads the [build-only skill](.cursor/skills/dx-pillar-scorecard/SKILL.md) from
the same commit and posts to the existing space. The saved Agent instructions
below still use the same delivery entry point.

1. Name: `DX-Pillar-Metrics-Alerts`.
2. Repo: `naik62/DX-Vikings-Metrics-Alerts` (branch `main`).
3. Tools: Jira MCP. No GitHub or Google Chat MCP needed.
4. Secret: `GCHAT_DX_PILLAR_WEBHOOK`, created in **DX-Notifications**
   (`spaces/AAQAHDVltd8`). Do not reuse `GCHAT_VIKINGS_WEBHOOK`.
5. Paste this into **Agent instructions**:

```text
In the automation repo, fetch main:
git fetch --no-tags origin refs/heads/main
git rev-parse --verify FETCH_HEAD

Log the resulting commit SHA and read the DX Pillar skill at that exact SHA:
git show <SHA>:.cursor/skills/dx-pillar-metrics-alerts/SKILL.md
Replace <SHA> with the value returned above. If any Git command fails, stop
without posting. Do not use the checked-out copy or invoke a local slash command.

Follow the fetched skill once in --notify mode, including its output validation
and failure path. Do not hardcode a title or scorecard format here. Read Jira
only; do not query GitHub through its API or use Google Chat MCP. Make at most
one POST via GCHAT_DX_PILLAR_WEBHOOK to spaces/AAQAHDVltd8. Claim success only
with HTTP 200 and a message ID for that space. Then stop.
```

6. Choose the DX Pillar schedule separately. For a preview without a Chat post,
   run `/dx-pillar-scorecard` in Cursor.
