---
name: dx-pillar-metrics-alerts
description: >-
  Builds a Jira-only DX Pillar health scorecard for Vikings, Apollo, CRM, and
  Outreach. Use for scheduled DX Pillar digests or on-demand previews of GA
  blockers, CFDs, and unassigned BD/Wiz. Posts to DX-Notifications
  through GCHAT_DX_PILLAR_WEBHOOK only when explicitly asked to notify.
argument-hint: "[--notify] [--dry-notify]"
disable-model-invocation: true
---

# DX Pillar Metrics Alerts

Run once per trigger. Read Jira; never write to Jira or GitHub. Do not query
GitHub for digest data. Produce one compact scorecard, with team actions first
and no individual issues, Vikings detail, stale PRs, or vertical team cards.

- Default or `--dry-notify`: build and show the message in the current chat.
  Do not read the webhook secret or call Google Chat. Dry run wins if both
  flags are given.
- `--notify`: build the same message and make at most one webhook POST to
  DX-Notifications (`spaces/AAQAHDVltd8`). See Delivery.

## Team order and IDs

Use this order in the scorecard, attention list, and team asks:

- Vikings: `28b3c281-879b-404e-9bc0-3d69aed6d0ce`
- Apollo: `23a69833-ac75-4e96-978e-a14b11b1b2a0`
- CRM: `de143438-e080-4bed-ab6c-666190145843`
- Outreach: `6dd899bc-a333-4c95-864f-4f4ce1ae7032`

Resolve the Jira Team field and group by UUID, never by display name. Fetch
all pages before counting. Count distinct issue keys. A successful query with
no matching issues is zero; an incomplete query or unavailable required field
is a data failure, not zero. A confirmed empty Team value is not a data failure.

## Jira queries

### GA blockers

```jql
filter = 140957
AND Team in (
  28b3c281-879b-404e-9bc0-3d69aed6d0ce,
  23a69833-ac75-4e96-978e-a14b11b1b2a0,
  de143438-e080-4bed-ab6c-666190145843,
  6dd899bc-a333-4c95-864f-4f4ce1ae7032
)
```

Fetch key and Team. Use the saved filter as the source of truth.

### Customer-found defects (CFDs)

Run both queries. Fetch key, Team, assignee, and priority; union and deduplicate
by key before grouping.

```jql
parent = AXP-38285
AND issuetype = Bug
AND status NOT IN (Closed, Resolved, Done, Cancelled)
```

Leave the first query unrestricted by Team so unclassified and out-of-scope
issues under the epic can be counted separately.

```jql
project = AXP
AND issuetype = Bug
AND "Work Classification[Dropdown]" = "Maintenance - Customer Found Defects"
AND Team in (
  28b3c281-879b-404e-9bc0-3d69aed6d0ce,
  23a69833-ac75-4e96-978e-a14b11b1b2a0,
  de143438-e080-4bed-ab6c-666190145843,
  6dd899bc-a333-4c95-864f-4f4ce1ae7032
)
AND (parent is EMPTY OR parent != AXP-38285)
AND status NOT IN (Closed, Resolved, Done, Cancelled)
```

For each named team compute:

- **Unassigned CFDs:** assignee is empty.
- **Open P1 CFDs:** priority is `P1 - Resolve Immediately`, regardless of assignee.
- **Total open CFDs:** every distinct issue in the team's CFD set.
- **Unassigned Open P1 CFDs:** intersection of unassigned and open P1;
  for escalation and team asks only, not a row.

Count CFDs with no Team or a UUID outside the four named teams separately.
Don't include them in the four team counts or create a fifth column. Mention
their count only in Escalation if it is at least 3.

### Unassigned BD/Wiz

Use the Vikings filter as-is:

```jql
filter = 134741 AND assignee is EMPTY
```

For Apollo, CRM, and Outreach, run this once per team with the corresponding
UUID. Use the given BlackDuck criteria; do not infer other security scopes.

```jql
project = AXP AND Team = <uuid>
AND (
  component = BlackDuck
  OR labels in ("BlackDuck:Security:Critical", "BlackDuck:Security:High", "BlackDuck:Security:Medium")
)
AND status NOT IN (Closed, Resolved, Done, Cancelled)
AND assignee is EMPTY
```

Only the Vikings count appears in the BD/Wiz scorecard row. For other teams,
the scorecard shows `-`. Include their positive counts in Needs attention even
when another metric takes precedence in Team asks.

## Attention, asks, and escalation

A named team needs attention if GA blockers ≥ 1, Open P1 CFDs ≥ 1, Unassigned
CFDs ≥ 3, or Unassigned BD/Wiz ≥ 1. Total open CFDs alone never triggers
attention. In Needs attention, use one bullet per flagged team with its positive
attention-related counts (not the total CFD backlog). Separate metrics with
semicolons; don't double-count unassigned P1s as another attention metric.

Add exactly one ask per flagged team. Pick the first matching case below.
Use singular wording when the count is one. Don't ask for reassignment of an
already assigned P1; ask the current owner to confirm the next step.

1. Unassigned Open P1 CFDs ≥ 1: `Assign {n} unassigned Open P1 CFDs by EOD`.
2. GA blockers ≥ 1: `Triage {n} GA blockers today`.
3. Unassigned BD/Wiz ≥ 1: `Assign {n} unassigned BD/Wiz issues by EOD`.
4. Unassigned CFDs ≥ 3: `Assign {n} unassigned CFDs by EOD`.
5. Open P1 CFDs ≥ 1: `Confirm the next step on {n} Open P1 CFDs today`.

Escalate if any team has an unassigned Open P1 CFD, any single team has ≥ 5
GA blockers, or there are ≥ 3 unknown-team CFDs. Put all triggered reasons
on one line, naming teams and counts where applicable. Otherwise render
`*Escalation:* No escalations`. Don't sum GA counts across teams to test the
per-team threshold.

## Output shape

Use the current Asia/Kolkata time just before posting or previewing:
`YYYY-MM-DD (Ddd) h:mm AM/PM IST`, with 12-hour time, e.g. `2026-12-25 (Fri) 3:30 PM IST`.
Use Google Chat text markup: single asterisks for bold, `<URL|label>` for
links, a blank line between sections, and real newlines inside sections.
Use spaces to pad the one monospace grid, never tabs or pipe columns. Keep one
space between fields, left-align metric labels, and right-align numeric cells
under the right edge of their headers. Widen a column if a count exceeds its
header width. Keep `-` right-aligned in the non-Vikings BD/Wiz cells.

The only code fence in the Chat message is the scorecard. Omit placeholders
and instructional text. When no named teams need attention, omit both Needs
attention and Team asks. Use `All clear` if there is also no escalation; if
an unknown-team escalation is the only issue, use `No named teams need attention`.

````text
*DX Pillar Health Scorecard* — YYYY-MM-DD (Ddd) h:mm AM/PM IST

*Pillar pulse:* {N teams need attention — names; use "1 team" for one}

*Needs attention*
- *{Team}:* {positive attention-related counts}

*Team asks*
- *{Team}:* {one prioritized ask}

*Scorecard*
```
Metric             Vikings Apollo CRM Outreach
GA blockers              n      n   n        n
Unassigned CFDs          n      n   n        n
Open P1 CFDs             n      n   n        n
Total open CFDs          n      n   n        n
Unassigned BD/Wiz        n      -   -        -
```

*Escalation:* {No escalations or summary of triggered reasons}

*Links:* <https://avaya.atlassian.net/issues?filter=140957|GA Blockers> / <https://avaya.atlassian.net/browse/AXP-38285|CFDs> / <https://avaya.atlassian.net/issues/?filter=134741|BD/Wiz (Vikings)>
````

## Failure path

If any required Jira query fails, pagination is incomplete, or data isn't
usable, omit all numbers and use the following message. Name the failing query
and a short, sanitized reason; don't paste raw errors or credentials. In
`--notify` mode this is the one message for the run, not a second attempt.

```text
*DX Pillar Health Scorecard* — YYYY-MM-DD (Ddd) h:mm AM/PM IST

*Pillar pulse:* Data unavailable
*Error:* {query and short reason}
*Escalation:* Digest failed — retry next run or check Jira access
```

## Delivery

1. Build the final text in memory. Confirm the IST header and line breaks.
   For a normal digest, verify the single fence, team order, exactly five
   metric rows, and real counts (or the three BD/Wiz dashes). For a degraded
   digest, verify the Failure path format and no scorecard. Fix formatting in
   memory before delivery; stop without posting if validation can't pass.
2. In `--notify` mode, read `GCHAT_DX_PILLAR_WEBHOOK` from the environment.
   Without printing it, parse the URL and require HTTPS, host
   `chat.googleapis.com`, default HTTPS port, and exact path
   `/v1/spaces/AAQAHDVltd8/messages`. Require nonempty `key` and `token` query
   values. Stop if missing or invalid. Never use the Vikings webhook, Google
   Chat MCP, or any other destination.
3. JSON-encode the text as `{"text":"..."}` and send it as UTF-8 with
   `Content-Type: application/json`. POST once, with no redirects or retries.
   Do not send drafts, progress messages, or corrections. Do not edit or
   delete prior posts.
4. Claim success only if HTTP 200 returns a `name` of the form
   `spaces/AAQAHDVltd8/messages/...`. Report that ID in the run log and stop.
   Otherwise report a sanitized failure or unconfirmed delivery without
   sending again. Never include the webhook URL in diagnostic output.
