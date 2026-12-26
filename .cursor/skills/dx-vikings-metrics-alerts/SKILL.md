---
name: dx-vikings-metrics-alerts
description: >-
  Builds a read-only DX Vikings + Outreach engineer digest with a Jira
  scorecard, Action Today, optional exceptions, and a stale INS PR summary.
  Use for an interactive preview or to supply text to a separately
  configured Automation. Never posts.
disable-model-invocation: true
---

# DX Vikings Metrics Alerts (`/dx-vikings-metrics-alerts`)

Build and validate one short message for **Vikings and Outreach only**.
Read Jira and GitHub; do not write to either. Do not include Apollo or CRM.

This skill only returns the final message text. Show it as a preview when
invoked interactively; when invoked by another workflow, return the text to
that workflow. Never read a delivery credential, call Google Chat, or post
a message, regardless of arguments passed to this skill.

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

## Data completeness

Verify Jira and GitHub completeness independently. Before using a source's
counts or choosing actions from it, confirm that its queries succeeded and
returned all pages. Follow pagination tokens, cursors, or next links until
the source's documented end-of-results signal. Do not treat a short page,
client limit, or truncated tool output as proof of completion.

For Jira, paginate each query separately, including both halves of the CFD
union. Count distinct issue keys. If a connector truncates results, request
only the needed fields and use smaller pages. Verify the fields needed to
classify and count issues: a confirmed empty assignee means unassigned, but
an omitted or unreadable field is not evidence that it is empty.

If a query fails, a page is missing, a cursor cannot advance, or required
data is unusable, treat that source as unavailable. Use the **Failure path**
only when required Jira data is incomplete or unusable. If Jira is complete
but GitHub is not, keep the full Jira scorecard and mark only the stale PR
summary as unavailable. Do not use partial counts or substitute zeros for the
unavailable source. A completed query with no matching items is a real zero.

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

Fetch the complete set of open PRs with a paginated source that returns
`reviewDecision`. For GitHub GraphQL, follow `pageInfo.endCursor` while
`pageInfo.hasNextPage` is true. Do not use a fixed-limit `gh pr list` result
as the complete set unless the end of the results is independently verified.
Deduplicate by PR number, then apply the draft, age, and review filters.
An explicit null `reviewDecision` is valid and means no approval decision;
an omitted `reviewDecision` or a partial GraphQL response is not usable.

## Action rules

Priority: Unassigned P1 CFD → GA → Unassigned BD → Unassigned CFD → P1 CFD → Stale PRs → Internal P1.

- Use `All clear — nothing needs pickup.` only when both Jira and GitHub
  were checked successfully and neither needs action.
- If GitHub is unavailable, choose actions from Jira only. If no Jira action
  is needed, use `*INS PRs:* Check GitHub access or retry the PR check next run.`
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

Use the current Asia/Kolkata time just before finalizing, with an abbreviated
weekday (`Sat`, not `Saturday`): `Sat, Dec 26, 2026 · 3:22 AM IST`.
Keep the title and timestamp on the same line.

## Google Chat formatting

- Bold = **single** asterisks: `*DX-Vikings/Outreach Health Scorecard*`, `*Action Today*`, `*Jira Scorecard*`.
- Do **not** use double asterisks (`**`) — they can render literally.
- Use Google Chat's `<https://url|label>` syntax for clickable labels, not
  raw URLs. Keep the footer links on one line separated by ` · `.
- Put exactly one blank line between sections, and only
  single newlines within a section. Don't hard-wrap lines.
- Put only the Jira grid in a triple-backtick monospace block. Use spaces,
  never tabs or pipe columns. Left-align metric labels and right-align cells
  under each team heading. Widen a column if a count or breakdown needs it.
- Render all tracked Jira counts, including zero. The only `-` is Outreach
  Unassigned BD/Security, which isn't tracked here. Keep the internal priority
  breakdown in `P1/P2/P3` order. Don't put PR metrics in the grid.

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

The GA total is the sum of the two GA blocker cells. If the complete GitHub
query found no stale PRs, use `*Stale INS PRs:* 0 open (>5d)` without age,
authors, or link. If GitHub data is unavailable, use
`*Stale INS PRs:* Unavailable — <short, sanitized reason>` instead, with no
count, age, or author breakdown. Keep all other sections when Jira is complete.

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

If any required Jira query is incomplete or unusable, return this degraded
message with the query name and a short, sanitized reason. Do not include
a partial Jira scorecard. A GitHub-only failure does not use this path.

```text
*DX-Vikings/Outreach Health Scorecard* — <timestamp>

*Status:* Data unavailable — <error>

*Action Today*
Retry next run or check Jira access
```

## Validation

Confirm the title and IST timestamp against the template and preserve line
breaks. For a digest with a scorecard, require complete Jira results and verify
that Action Today comes first, the single grid has both team columns and all
seven Jira rows, the stale PR summary sits outside the grid, and the footer
links filter `140957` as `GA Blockers`. Require complete GitHub results for a
numeric PR summary; otherwise require the unavailable line and no all-clear
or PR-count-based action. For the Jira failure path, verify the degraded
format and absence of a scorecard.
Fix formatting in memory. Return only the validated text, with no
surrounding fence or progress commentary. If validation cannot pass, report
the failure to the caller without returning a deliverable message.
