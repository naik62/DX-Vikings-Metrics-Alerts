---
name: dx-vikings-metrics-alerts
description: >-
  DX Vikings + Outreach engineer digest for Google Chat via webhook
  GCHAT_VIKINGS_WEBHOOK (space AAQAzmnTBMY). Jira scorecard, Action Today,
  optional exception lines, stale INS PR summary. Read-only. Use --notify
  to post; scheduled Cursor Automations should follow this skill from repo.
argument-hint: "[--notify] [--dry-notify]"
disable-model-invocation: true
---

# DX Vikings Metrics Alerts (`/dx-vikings-metrics-alerts`)

Build exactly **ONE** short Google Chat message for Vikings engineers
(**Vikings + Outreach only**). On `--notify` (or when a Cursor Automation
instructs you to notify), post **once** via incoming webhook secret
`GCHAT_VIKINGS_WEBHOOK`.

**Do not** use Google Chat MCP / `send_message` for delivery.
**Do not** include Apollo or CRM. **Do not** post to `AAQAHDVltd8` or `AAQA6AeJIH0`.

Claim success only with **HTTP 200** from the webhook. Then stop.

## Length budget

- Keep the OUTPUT SHAPE section structure (do not invent extra sections).
- Always include the **Vikings** and **Outreach** columns in the Jira scorecard.
- Omit empty Jira exception blocks (never print "none" for them).
- Jira exception lists: max 3 then "+k more" + link.
- Stale PRs: ONE summary line below the scorecard, even when the count is zero.
  Add a labeled link when there are stale PRs; never list individual PRs.
- Action Today: 1–2 concrete lines.
  Put it above the Jira scorecard.
- Internal defects: counts in the scorecard; up to three linked Outreach P1s only
  when selected for Action Today. No internal-defect detail block.

## Teams (UUIDs)

| Name | UUID |
|------|------|
| DX-Vikings | `28b3c281-879b-404e-9bc0-3d69aed6d0ce` |
| Outreach | `6dd899bc-a333-4c95-864f-4f4ce1ae7032` |

Never rely on Team name match alone in JQL.

## Queries

### 1) GA blockers

```jql
filter = 140957
AND Team in (
  28b3c281-879b-404e-9bc0-3d69aed6d0ce,
  6dd899bc-a333-4c95-864f-4f4ce1ae7032
)
```

Split by Team UUID. Fetch key, summary, status, assignee, created.

### 2) CFD universe = UNION A∪B, dedupe by key, split by team

**A)**

```jql
parent = AXP-38285
AND issuetype = Bug
AND Team in (
  28b3c281-879b-404e-9bc0-3d69aed6d0ce,
  6dd899bc-a333-4c95-864f-4f4ce1ae7032
)
AND status NOT IN (Closed, Resolved, Done, Cancelled)
```

**B)**

```jql
project = AXP
AND issuetype = Bug
AND "Work Classification[Dropdown]" = "Maintenance - Customer Found Defects"
AND Team in (
  28b3c281-879b-404e-9bc0-3d69aed6d0ce,
  6dd899bc-a333-4c95-864f-4f4ce1ae7032
)
AND (parent is EMPTY OR parent != AXP-38285)
AND status NOT IN (Closed, Resolved, Done, Cancelled)
```

Per team: total open, unassigned, P1, unassigned P1. Fetch key, summary, status, priority, assignee, created.

### 3) Vikings internal (COUNTS ONLY)

```jql
project = AXP AND issuetype = Bug
AND Team = 28b3c281-879b-404e-9bc0-3d69aed6d0ce
AND status NOT IN (Closed, Resolved, Done, Cancelled)
AND (parent is EMPTY OR parent NOT IN (AXP-38285, AXP-35146, AXP-81298, AXP-105033))
AND ("Work Classification[Dropdown]" is EMPTY OR "Work Classification[Dropdown]" NOT IN ("Maintenance - Customer Found Defects", "Customer Found Defect"))
AND (component is EMPTY OR component != BlackDuck)
AND (labels is EMPTY OR labels NOT IN (BlackDuck:Security:Critical, BlackDuck:Security:High, BlackDuck:Security:Medium))
```

Counts: open, P1, P2, P3.

### 4) Outreach ContactSPACE internal (COUNTS ONLY)

```jql
parent = AXP-105033
AND issuetype = Bug
AND status NOT IN (Closed, Resolved, Done, Cancelled)
```

Counts: open, P1, P2, P3. **Never list children as a detail section.**
If Outreach internal P1s are selected for Action Today, use the key, assignee,
and status of up to three P1s in that action line only.

### 5) Vikings Unassigned BD/Security

```jql
filter = 134741 AND assignee is EMPTY
```

Count + key/summary/status/created when needed for Action.

### 6) Stale INS PRs (summary line only)

Repo: `Solutions-and-Technology/infinity-notification-service`  
Open, not draft, created > 5 calendar days (IST), `reviewDecision` ≠ `APPROVED`.  
Compute total, oldest Nd, top authors with counts, dominant review state.  
Build filtered GitHub URL. Never list individual PRs.

## Action rules

Priority: Unassigned P1 CFD → GA → Unassigned BD → Unassigned CFD → P1 CFD → Stale PRs → Internal P1.

- If all clear, put `All clear — nothing needs pickup.` under Action Today.
- Otherwise use 1–2 short lines, one per distinct action area. Start each
  with a short bold label, then say who acts and what they should do next.
- For stale PRs, direct PRs awaiting review to reviewers and PRs with changes
  requested to authors. Use the `INS PRs` label and name the batch to pick up
  first if the data supports it. Name reviewers only when confirmed by review
  requests; otherwise say `Reviewers`. Keep totals, oldest age, and author
  counts in the PR summary.
- For Outreach internal P1s, distinguish work that needs triage from work
  already in progress: ask for triage or owner pickup on open items and a
  progress or blocker check on in-progress items. Keep up to three linked
  Jira keys on the same `Outreach P1s` action line. Group tickets by next step
  and show the assignee and status once per ticket, immediately after the key.
  Don't repeat assignee names in an introductory list. Show `Unassigned` when
  appropriate; don't guess owners or statuses.
  Example: `*Outreach P1s:* Triage <https://avaya.atlassian.net/browse/KEY1|KEY1> (assignee · Open); check blockers on <https://avaya.atlassian.net/browse/KEY2|KEY2> (assignee · In Progress).`

## Timestamp

Use the current Asia/Kolkata time just before posting, with an abbreviated
weekday (`Sat`, not `Saturday`): `Sat, Dec 26, 2026 · 3:22 AM IST`.
Keep the title and timestamp on the same line.

## Google Chat formatting (incoming webhook — MARKUP_SYNTAX_CHAT)

- Bold = **single** asterisks: `*DX-Vikings/Outreach Health Scorecard*`, `*Action Today*`, `*Jira Scorecard*`.
- Do **not** use double asterisks (`**`) — webhooks print them literally.
- Use Google Chat's `<https://url|label>` syntax for clickable labels, not
  raw URLs. Keep the footer links on one line separated by ` · `.
- Put exactly one blank line between sections (`\n\n` in JSON), and only
  single newlines within a section. Don't hard-wrap lines.
- Put only the Jira grid in a triple-backtick monospace block. Use spaces,
  never tabs or pipe columns. Left-align metric labels and right-align cells
  under each team heading. Widen a column if a count or breakdown needs it.
- Render all tracked counts, including zero. The only `-` is Outreach
  Unassigned BD/Security, which isn't tracked here. Keep the internal priority
  breakdown in `P1/P2/P3` order. Don't put PR metrics in the grid.
- Use plain `{"text":"..."}` (not cardsV2).

## Output shape

````text
*DX-Vikings/Outreach Health Scorecard* — Ddd, Mon DD, YYYY · h:mm AM/PM IST

*Action Today*
*<action area>:* <next step>
*<second action area>:* <next step, only if needed>

*Jira Scorecard* — n GA blockers total
```
Metric                 Vikings Outreach
GA blockers                  n        n
Open CFDs                    n        n
Unassigned CFDs              n        n
Open P1 CFDs                 n        n
Open internal defects        n        n
Internal (P1/P2/P3)      n/n/n    n/n/n
Unassigned BD/Security       n        -
```

*Stale INS PRs:* n open (>5d, oldest Nd · author1 k, author2 m) — <FILTERED_GITHUB_URL|View stale PRs>

*Links:* <https://avaya.atlassian.net/issues?filter=140957|GA Blockers> · <https://avaya.atlassian.net/browse/AXP-38285|CFDs> · <https://avaya.atlassian.net/issues/?filter=134741|BlackDuck> · <https://avaya.atlassian.net/browse/AXP-39249|Vikings Internal> · <https://avaya.atlassian.net/browse/AXP-105033|ContactSPACE>
````

The GA total is the sum of the two GA blocker cells. If no PRs are stale, use
`*Stale INS PRs:* 0 open (>5d)` without age, authors, or link.

Insert optional Jira exceptions after Stale INS PRs and before Links.
Show a block only if its count is positive; show at most three issues per block:

```text
*GA Blockers* (n)
- <https://avaya.atlassian.net/browse/KEY|KEY> (Team · status · owner/Unassigned · Nd) — short title

*Open P1 CFDs* (n)
- KEY (...) — ...

*Unassigned CFDs* (n)
- KEY (...) — ...

*Unassigned BD/Security* (n)
- KEY (...) — ...
```

## Failure path

POST:

```json
{"text":"*DX-Vikings/Outreach Health Scorecard* — <timestamp>\n\n*Status:* Data unavailable — <error>\n\n*Action Today*\nRetry next run or check Jira/GitHub access"}
```

Then stop. No zero-filled digest. No second post.

## Delivery

Before previewing or posting a normal digest, verify that Action Today comes
first, the single grid has both team columns and all seven Jira rows, and the
stale PR summary sits on its own line outside the grid. For the failure path,
verify the degraded format instead; it does not include a scorecard.

1. Build the full message string with real newlines.  
2. POST once: `{"text":"<message>"}` to `$GCHAT_VIKINGS_WEBHOOK`.  
3. Escape JSON (`\n`, `\"`).  
4. Prefer: `curl -sS -X POST -H "Content-Type: application/json" --data-binary @- "$GCHAT_VIKINGS_WEBHOOK"`.  
5. No Chat MCP. Success = HTTP 200. Stop.

## Inputs

| Arg | Meaning |
|-----|---------|
| `--notify` | Query + POST webhook |
| `--dry-notify` | Build body; do not POST |

Default (interactive): show body in Cursor chat; post only with `--notify`.

## Examples

```text
/dx-vikings-metrics-alerts
/dx-vikings-metrics-alerts --notify
/dx-vikings-metrics-alerts --dry-notify
```
