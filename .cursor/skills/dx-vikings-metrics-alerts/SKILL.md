---
name: dx-vikings-metrics-alerts
description: >-
  DX Vikings + Outreach engineer digest for Google Chat via webhook
  GCHAT_VIKINGS_WEBHOOK (space AAQAzmnTBMY). Score strips, Action Today,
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
- Always include Status lines for **both** Vikings and Outreach.
- Omit empty exception blocks only (never print "none").
- Jira exception lists: max 3 then "+k more" + link.
- Stale PRs: ONE summary line + URL (never list individual PRs).
- Action Today: 1–2 concrete lines.
- Internal defects: counts in Status only.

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

Counts: open, P1, P2, P3. **Never list children.**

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

- All clear → Action Today: All clear — nothing needs pickup.
- Else 1–2 concrete lines (owner/pattern + next step). Outreach internal P1s may name up to 3 keys with assignee/status on the Action line.

## Timestamp

`Day, Mon DD, YYYY · h:mm AM/PM IST` (Asia/Kolkata).

## Google Chat formatting (incoming webhook — MARKUP_SYNTAX_CHAT)

- Bold = **single** asterisks: `*DX Vikings*` `*Status*` `*Vikings:*`
- Do **not** use double asterisks (`**`) — webhooks print them literally.
- Links: raw `https://` URLs (or `<https://url|label>`).
- Blank line between every major section (`\n\n` in JSON).
- No pipe tables. Prefer plain `{"text":"..."}` (not cardsV2) for this classic layout.

## Output shape

```text
*DX Vikings* — Day, Mon DD, YYYY · h:mm AM/PM IST

*GA Blockers:* n (Vikings n · Outreach n)

*Status*
*Vikings:* Unassigned CFD n | P1 CFD n | Open CFD n | Internal n (P1 n / P2 n / P3 n) | Unassigned BD n | Stale PRs n
*Outreach:* Unassigned CFD n | P1 CFD n | Open CFD n | Internal n (P1 n / P2 n / P3 n)

*Action Today*
<line 1>
<line 2 optional>

*Stale INS PRs:* n open (>5d, oldest Nd · author1 k, author2 m) — FILTERED_GITHUB_URL
(omit this whole block if n = 0)

*Links*
GA: https://avaya.atlassian.net/issues?filter=140957
CFD: https://avaya.atlassian.net/browse/AXP-38285
BD: https://avaya.atlassian.net/issues/?filter=134741
Vikings Internal: https://avaya.atlassian.net/browse/AXP-39249
Outreach Internal: https://avaya.atlassian.net/browse/AXP-105033
```

Optional (only if count > 0; after Action Today, before Stale INS PRs; max 3 items each):

```text
*GA Blockers* (n)
- KEY (Team · status · owner/Unassigned · Nd) — short title — https://avaya.atlassian.net/browse/KEY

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
{"text":"*DX Vikings* — <timestamp>\n\n*Status:* Data unavailable — <error>\n\n*Action Today*\nRetry next run or check Jira/GitHub access"}
```

Then stop. No zero-filled digest. No second post.

## Delivery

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
