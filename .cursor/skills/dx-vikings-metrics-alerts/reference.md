# DX Vikings Metrics Alerts — reference

## Team UUIDs (required for JQL)

| Name | UUID |
|------|------|
| DX-Vikings | `28b3c281-879b-404e-9bc0-3d69aed6d0ce` |
| Dx-Apollo | `23a69833-ac75-4e96-978e-a14b11b1b2a0` |
| DX-CRM | `de143438-e080-4bed-ab6c-666190145843` |
| Outreach | `6dd899bc-a333-4c95-864f-4f4ce1ae7032` (confirm via Team name `Outreach` if drift) |

```jql
Team in (
  28b3c281-879b-404e-9bc0-3d69aed6d0ce,
  23a69833-ac75-4e96-978e-a14b11b1b2a0,
  de143438-e080-4bed-ab6c-666190145843
  /* + Outreach UUID once resolved */
)
```

Do **not** use `"Team[Team]" = "DX-CRM"` / `"Outreach"` — name match often
returns 0 even when the Team field is set. Prefer UUIDs.

Scorecard columns: **Vikings | Apollo | CRM | Outreach**. No Detail section.

## 1) Teamwise GA blockers

Canonical filter: [140957](https://avaya.atlassian.net/issues?filter=140957)
(26.4_End Launch Gating — `Blocks[Dropdown]` / `26.4_End_LaunchGating`).

```jql
filter = 140957
AND Team in (
  28b3c281-879b-404e-9bc0-3d69aed6d0ce,
  23a69833-ac75-4e96-978e-a14b11b1b2a0,
  de143438-e080-4bed-ab6c-666190145843
  /* + Outreach UUID */
)
ORDER BY priority DESC, updated DESC
```

Group into scorecard columns (Vikings / Apollo / CRM / Outreach). No hits → **0**.

### Filter expanded JQL (context)

```jql
project IN ("Avaya Experience Platform")
and ("AXP Product Family[Dropdown]" IN ("AXP Evolution", CCI)
or "AXP Product Family[Dropdown]" = empty)
and (labels = 26.4_End_LaunchGating or "Blocks[Dropdown]" = "Launch (GA) Approved (Gate)")
and status NOT IN (Closed, Resolved, Done, Cancelled)
```

## 2–3) CFD queries

**DX CFD parent Feature:** [AXP-38285](https://avaya.atlassian.net/browse/AXP-38285)
(`CFD: Developer Experience (DX) Pillar`). Children are the DX CFD backlog;
**Team is often empty** until a lead assigns a squad — do **not** require Team
UUIDs for the CFD universe.

**CFD marker (when present):** `"Work Classification[Dropdown]" = "Maintenance - Customer Found Defects"`  
Some children use nearby values (e.g. `Customer Found Defect`) or lack the
marker; **parent = AXP-38285** is the authoritative DX CFD scope.

### All open DX CFDs (primary — parent Feature)

```jql
parent = AXP-38285
AND issuetype = Bug
AND status NOT IN (Closed, Resolved, Done, Cancelled)
ORDER BY priority ASC, updated DESC
```

Group by Team display name into scorecard columns. **Outreach** is a first-class
column. Bucket **No Team** when `Team is EMPTY` — fold No-Team / Other into Ask
only if material (do not add extra columns).

### Team-scoped CFD (optional cross-check)

Bugs with Work Classification CFD on Vikings/Apollo/CRM/Outreach but **not** yet
under AXP-38285 (mis-parented). Union into the open set if any:

```jql
project = AXP
AND issuetype = Bug
AND "Work Classification[Dropdown]" = "Maintenance - Customer Found Defects"
AND Team in (
  28b3c281-879b-404e-9bc0-3d69aed6d0ce,
  23a69833-ac75-4e96-978e-a14b11b1b2a0,
  de143438-e080-4bed-ab6c-666190145843
  /* + Outreach UUID */
)
AND (parent is EMPTY OR parent != AXP-38285)
AND status NOT IN (Closed, Resolved, Done, Cancelled)
```

### Unassigned CFDs (assignee)

```jql
parent = AXP-38285
AND issuetype = Bug
AND status NOT IN (Closed, Resolved, Done, Cancelled)
AND assignee is EMPTY
ORDER BY priority ASC, updated DESC
```

### No-Team CFDs (triage gap — report separately)

```jql
parent = AXP-38285
AND issuetype = Bug
AND status NOT IN (Closed, Resolved, Done, Cancelled)
AND Team is EMPTY
ORDER BY priority ASC, updated DESC
```

Leadership: include **No-Team CFD** count in headline when useful.  
Team Brief: list No-Team rows next to Unassigned (assignee).

### P1 / P2 CFDs

```jql
parent = AXP-38285
AND issuetype = Bug
AND status NOT IN (Closed, Resolved, Done, Cancelled)
AND priority in ("P1 - Resolve Immediately", "P2 - Give High Attention")
ORDER BY priority ASC, updated DESC
```

Priority names on AXP (not bare `P1`/`P2`):

| Short | Exact priority name |
|-------|---------------------|
| P1 | `P1 - Resolve Immediately` |
| P2 | `P2 - Give High Attention` |
| P3 | `P3 - Normal Queue` |

## 4) Unassigned BlackDuck / Security

### DX-Vikings — canonical filter 134741

[AXP_Backlog_SecurityIssues](https://avaya.atlassian.net/issues/?filter=134741)

```jql
filter = 134741
AND assignee is EMPTY
```

Underlying filter JQL (context):

```jql
reporter in (
  "712020:68775434-0f28-49fe-93d4-8f9cd11939e5",
  712020:6a8571de-09a3-429e-8427-c56dfc1e842a
)
AND labels in ("infinity-notification-service", "core-extensibility-framework")
AND status not in (closed, done, resolved)
```

### Dx-Apollo / DX-CRM / Outreach — until dedicated filters exist

```jql
project = AXP
AND Team = <team-uuid>
AND (
  component = BlackDuck
  OR labels in (
    BlackDuck:Security:Critical,
    BlackDuck:Security:High,
    BlackDuck:Security:Medium
  )
)
AND status NOT IN (Closed, Resolved, Done, Cancelled)
AND assignee is EMPTY
```

Replace with saved filter IDs when teams publish them (same pattern as 134741).

## 5) Stale PRs — infinity-notification-service (Detail space only)

Repo: `Solutions-and-Technology/infinity-notification-service`

```bash
gh pr list --repo Solutions-and-Technology/infinity-notification-service \
  --state open \
  --json number,title,createdAt,url,reviewDecision,isDraft,author \
  --limit 50
```

Count where: `isDraft = false`, `createdAt` < now−5d, `reviewDecision ≠ APPROVED`.  
Include **author**. Post only to **DX-Vikings-Detail** (`spaces/AAQAzmnTBMY`), never in the scorecard.

## Fields

| Concept | Field |
|---------|--------|
| DX CFD parent | `parent = AXP-38285` / Epic Link `AXP-38285` |
| Team | `customfield_10001` / `Team` (UUID in JQL; often empty on new CFDs) |
| Pillar | `customfield_12373` / `"Pillar[Dropdown]"` |
| Work Classification | `customfield_11633` |
| Found By | `customfield_11196` (cascade; optional secondary signal) |
| Customer Ticket | `customfield_11220` |
| GA Blocks | `"Blocks[Dropdown]"` |
| Gating label | `26.4_End_LaunchGating` |
| BlackDuck (Vikings) | filter `134741` |

## Chat spaces

| Body | Space | Id |
|------|--------|-----|
| Scorecard | **DX-Vikings-Notifications** | `spaces/AAQAHDVltd8` |
| DX-Vikings Detail | **DX-Vikings-Detail** | `spaces/AAQAzmnTBMY` |
| Not default | Core-Vikings `spaces/AAQA6AeJIH0` — MCP elicitation blocks this client |

## Notify shape — two spaces

On `--notify`, **two** `send_message` calls:

1. Scorecard → `spaces/AAQAHDVltd8` (DX-Vikings-Notifications)  
2. Detail → `spaces/AAQAzmnTBMY` (DX-Vikings-Detail)

### Scorecard body

```markdown
**DX Health** (YYYY-MM-DD)
_DX Pillar_

| Metric | Vikings | Apollo | CRM | Outreach |
| --- | --- | --- | --- | --- |
| GA blockers | n | n | n | n |
| Unassigned CFDs | n | n | n | n |
| Open P1 CFDs | n | n | n | n |
| Total open CFDs | n | n | n | n |
| Unassigned BD/Security | n | n | n | n |

**Ask:** <one line> | No escalations

GA / CFD / BD links
```

### Detail body (Vikings + Outreach)

Vikings: full drill-downs + stale INS PRs with author (see SKILL.md).

Outreach ContactSPACE defects under **AXP-105033** (`27.1 - Defects Backlog/GA Bug Fixes - ContactSPACE`):
```jql
parent = AXP-105033 AND status NOT IN (Closed, Resolved, Done, Cancelled)
```
Report **counts only** (total open + by priority P1/P2/P3) + link to the parent — **never** dump the child list in Chat.

## MCP / CLI

1. Jira: `searchJiraIssuesUsingJql` (`view: "evidence"`); paginate.  
2. PRs (Detail only): `gh pr list` or GitHub MCP.  
3. `--notify` → scorecard to `AAQAHDVltd8`, Detail to `AAQAzmnTBMY`.

## Probe notes (2026-12-24)

- DX CFD Feature **AXP-38285**; open Bug children include AXP-83115 (P2 Vikings),
  AXP-81818 (P3 Vikings), AXP-93426 (P3 Outreach).
- Team-only CFD JQL **misses** parent children with empty/non-DX Team — prefer
  `parent = AXP-38285` ∪ DX-team cross-check.
- Filter 134741 + assignee empty → e.g. AXP-111218 (CEF BlackDuck).
- Stale INS PRs (>5d, not draft, not APPROVED) probed ≈ 10 on 2026-12-24.
- Team **name** JQL returned false negatives; UUIDs required for team filters.
