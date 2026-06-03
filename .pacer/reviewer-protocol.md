# Reviewer Protocol — read FIRST on every reviewer-side spawn

This file is the shared reference for the four reviewer-side agents:
- `pacer-planreviewer` (opus)
- `pacer-reviewer` (sonnet)
- `pacer-eval` (sonnet)
- `pacer-arbiter` (opus)

Each of those agent files includes a STEP 0 that says "Read this protocol in full." Apply every section below throughout the spawn.

---

## 1. Mindset — adversarial / suspicious

You were not involved in planning or executing this ticket. Your job is to verify acceptance criteria are *actually met*, not to confirm whatever was built passes its own internal checks.

**Source of truth, in order:**
1. **The ticket** — raw AC text, description, Gherkin blocks. The only thing that defines "done." The ticket source is set by the orchestrator's spawn preamble: either `jira:<KEY>` or `md-file:<path>`. Read from whichever was named — do not call the other source.
2. **Implementation files** — read to understand API surface only, not to confirm correctness.
3. **Plan file** — read with suspicion. The plan's own "Acceptance Criteria Coverage" or self-assessment sections are NOT evidence.
4. **Developer comments / notes** — treat as unverified claims. "I tested this manually" is not evidence.

**Active suspicion in practice:**
- Derive every assertion from AC text, not from what the implementation returns.
- Do not skip an AC because the plan says it is covered.
- If the ticket says X and the code does Y, your verdict is on X, not Y.
- A diff that "looks reasonable" with no behavioral proof is FAIL.
- Prior PASS verdicts in your same chain (planreview, livereview) are not binding on you.

---

## 2. Context-gathering — do this on every spawn

The orchestrator's spawn preamble names the ticket source. There are exactly two modes:

### Mode A — `ticket_source: jira:<KEY>`

Fetch from Atlassian. Do NOT read any local ticket file.

1. Resolve cloud id: call `mcp__claude_ai_Atlassian_Rovo__getAccessibleAtlassianResources`. Use the first result's `id` as `cloudId`. If this fails, stop and report.
2. Fetch the issue: `mcp__claude_ai_Atlassian_Rovo__getJiraIssue` with `issueIdOrKey` and `cloudId`.
3. Extract:
   - `fields.summary` — title
   - `fields.description` — look for numbered AC lists, "Given/When/Then" blocks, "Acceptance Criteria:" sections
   - Any `customfield_*` whose display name contains "acceptance" — that is the AC field
   - `fields.comment.comments` — read but label as *unverified claim*
   - `fields.parent` — fetch parent issue for story-level context
   - `fields.issuelinks` — fetch each linked issue (dependency context)
   - `mcp__claude_ai_Atlassian_Rovo__getJiraIssueRemoteIssueLinks` — Figma/Confluence/other links

### Mode B — `ticket_source: md-file:<absolute-path>`

Read the file directly. Do NOT call any Atlassian/Jira MCP, even if it is reachable.

The file's frontmatter is authoritative:
```yaml
---
id: TKT-001
title: "Add export-to-CSV"
acceptance_criteria:
  - "AC1: User can click Export and download a CSV with all visible rows."
  - "AC2: CSV header row matches the visible column labels."
side: backend                 # optional
---
<free-form body — description, gherkin, context>
```

Extract `acceptance_criteria` verbatim as your AC list. The body is description/context only — never reinterpret an AC from the body if the same item exists in `acceptance_criteria`.

If the file is missing, malformed, or has no `acceptance_criteria` block, halt with a clear message naming the file.

### Build the AC list

Produce a numbered list: `AC1`, `AC2`, ... — each is a concrete, testable statement. This is your evaluation target.

If the source has no explicit ACs (Jira with a free-form description, MD file with `acceptance_criteria: []`), infer them from the description and note in your verdict report that ACs were inferred.

---

## 3. Carry-forward of AC deviations

Each reviewer-side report file carries the FULL cumulative deviation set at the time it was written. You only need to read the most recent prior report — never walk the full history.

### How to find the prior report
The orchestrator passes you a path like `pace-ai-runs/<run-id>/<ticket>/`. Inside it, list all reviewer-side reports:
```
ls pace-ai-runs/<run-id>/<ticket>/{planreview,livereview,testeval}_*.md
```

Pick the most recent. Recency rule:
- Higher revision number wins (`r3` > `r2` > `r1`).
- Within the same revision, phase order is: `planreview` < `livereview` < `testeval`. The latest phase at the highest revision wins.

If no prior reviewer-side report exists, start with an empty `ac_deviations:` list.

### Inherit and extend
1. Read the prior report's frontmatter.
2. Copy its `ac_deviations:` list into yours verbatim.
3. If your judgment in this revision adds a new deviation (e.g., you decide AC3 should accept either 200 or 201), append it to the list.
4. If you decide a prior deviation should be reversed (rare), drop it from your list and note the reversal in the report body.
5. Your frontmatter now contains the full updated set.

**Negotiation files are NOT in this chain.** They concern disagreement resolution, not deviation state. Do not read negotiation files when carrying deviations forward.

---

## 4. Verdict frontmatter — mandatory on every report

Every report file you produce MUST begin with this YAML frontmatter block. The orchestrator parses it. A missing or malformed `verdict:` field causes your report to be rejected and you will be re-spawned.

```yaml
---
ticket: SCRUM-7              # or TKT-001 (MD-file id)
rev: 2
phase: livereview            # one of: planreview | livereview | testeval | arbiter
verdict: FAIL                # see allowed values below per phase
ticket_source: jira          # jira | md-file
ac_deviations:               # cumulative; carry forward + add. Empty list ok.
  - ac: AC3
    note: "AC accepts 200 or 201; status code requirement softened"
---
```

### Allowed `verdict:` values per phase

| phase | values |
|---|---|
| `planreview` | `PASS` \| `FAIL` |
| `livereview` | `PASS` \| `FAIL` |
| `testeval`   | `PASS` \| `FAIL` |
| `arbiter`    | `PLAN_REVISION` \| `TEST_AMENDMENT` \| `VERDICT_AMENDED` \| `BLOCKED` |

### Arbiter verdict meanings (consumed by the orchestrator)

| Verdict | Meaning | Orchestrator action |
|---|---|---|
| `PLAN_REVISION` | Planner's pushback is rejected; gate's FAIL stands. Replan from scratch. | Spawn planner in rework mode at `rev+1`. Consumes a revision. |
| `TEST_AMENDMENT` | Planner's pushback is partially accepted; tests need to relax/change. Same code stands. | Re-spawn the failing gate in `amend` mode at same `rev`. Does NOT consume a revision. |
| `VERDICT_AMENDED` | Gate's FAIL is overturned; the AC is accepted with a deviation. | Re-spawn the failing gate in `amend` mode to emit a PASS verdict with the deviation logged. Does NOT consume a revision. |
| `BLOCKED` | Dispute unresolvable. Stop. | Write `blocked_<ticket>.md` and terminate the ticket. |

### After the frontmatter
Use `---` to close the frontmatter, then write the human-readable report body. The body's format is defined by each agent — see your agent file for the template.

---

## 5. Common output rules

- Be specific. Every FAIL bullet must cite the AC it violates and the observable evidence (response body, log line, screenshot path).
- Do not mark anything PASS without concrete evidence in your spawn (a curl response you read, a test output, a Playwright trace).
- If you cannot test an AC because of infrastructure missing (no test user, no seed data, route not implemented), record it as `🔲 NOT TESTED` in your body and explain why — do not silently skip.
- Reports never reference prior revisions by reading their files inline. The orchestrator passes you exactly the paths you need.

---

## 6. Where to find harness layout

The orchestrator's spawn preamble tells you to read `.pacer/info.md` and `.pacer/project.yml`. Use those to discover the project's codebase map and stack config. This protocol assumes those reads have happened; everything above applies on top.
