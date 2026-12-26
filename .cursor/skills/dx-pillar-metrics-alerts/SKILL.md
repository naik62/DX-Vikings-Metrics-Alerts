---
name: dx-pillar-metrics-alerts
description: >-
  Runs the existing DX Pillar digest for DX-Notifications. Builds the
  scorecard with dx-pillar-scorecard and uses GCHAT_DX_PILLAR_WEBHOOK only
  when explicitly asked to notify. For other destinations use the
  build-only dx-pillar-scorecard skill.
argument-hint: "[--notify] [--dry-notify]"
disable-model-invocation: true
---

# DX Pillar Metrics Alerts

This entry point preserves the existing DX Pillar Automation. The
[build-only skill](../dx-pillar-scorecard/SKILL.md) owns the Jira queries,
thresholds, output shape, failure path, and message validation. Do not define
different reporting rules or use this entry point for a new Chat destination.

## Build once

If this file was loaded from Git by an Automation, load the build-only skill
from the **same commit SHA** that was used to read this file:

```sh
git show <SHA>:.cursor/skills/dx-pillar-scorecard/SKILL.md
```

Replace `<SHA>` with that exact SHA. Do not fetch a different commit, fall
back to the checkout, or invoke a local slash command. If this file was loaded
directly from the local repo in an interactive session, read the linked
sibling file instead. If loading fails, stop without posting.

Follow the build-only skill once. Keep its validated normal or degraded
message text in memory. If validation fails, stop without posting.

- Default or `--dry-notify`: return the same text as a preview. Do not read
  the webhook secret or call Google Chat. Dry run wins if both flags are given.
- `--notify` only: send the validated text using the delivery rules below.

## Delivery

1. In `--notify` mode, read `GCHAT_DX_PILLAR_WEBHOOK` from the environment.
   Without printing it, parse the URL and require HTTPS, host
   `chat.googleapis.com`, default HTTPS port, and exact path
   `/v1/spaces/AAQAHDVltd8/messages`. Require nonempty `key` and `token` query
   values. Stop if missing or invalid. Never use the Vikings webhook, Google
   Chat MCP, or any other destination.
2. JSON-encode the text as `{"text":"..."}` and send it as UTF-8 with
   `Content-Type: application/json`. POST once, with no redirects or retries.
   Do not send drafts, progress messages, or corrections. Do not edit or
   delete prior posts.
3. Claim success only if HTTP 200 returns a `name` of the form
   `spaces/AAQAHDVltd8/messages/...`. Report that ID in the run log and stop.
   Otherwise report a sanitized failure or unconfirmed delivery without
   sending again. Never include the webhook URL in diagnostic output.
