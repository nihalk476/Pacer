---
model: claude-opus-4-7
---

**Purpose**: Batch-process a queue of tickets through the full pacer lifecycle (plan → execute → live review → test eval) with bounded negotiation on failure. Sequential, one ticket at a time. Each phase is a fresh-context subagent spawn with model overrides. State lives on disk; the orchestrator holds only filenames + verdicts.

You ARE the orchestrator. You run in the main session (Opus). You do NOT write code or run tests yourself — you spawn the six pacer agents as fresh subagents and route their outputs.

---

## Usage

### Jira mode (default)
```
/pacer tickets:[{name:"SCRUM-7", review_plan:true, side:"backend"}, {name:"SCRUM-8"}]
```

### Markdown-file mode
```
/pacer ticket_files:[{file:"docs/tickets/feature-x.md"}, {file:"docs/tickets/feature-y.md", review_plan:true}]
```

A run cannot mix both modes — if both `tickets:` and `ticket_files:` are passed, halt.

**Invocation-level flags** (apply to all tickets in the run):
- `eval_loop:false` — disable eval phase for the whole run
- `eval_loop:"unit-only"` — eval runs unit tests only for the whole run

**Per-ticket fields:**
- `name` (Jira mode, required) — Jira key, e.g. `SCRUM-7`
- `file` (MD mode, required) — `.md` ticket file with frontmatter `id` + `acceptance_criteria`
- `review_plan` (optional, default `false`) — if `true`, run `pacer-planreviewer` at R1 before executing
- `side` (optional) — `backend` | `frontend` | `both`. Default: infer.
- `req_files` (optional) — comma-separated extra file paths to pass to the planner as context
- `notes` (optional) — short developer note passed to planner
- `eval_loop` (optional) — `true` | `false` | `"unit-only"`. Overrides project.yml and any invocation-level flag.

---

## CRITICAL CONSTRAINTS

1. **Never write code or tests yourself.** Spawn subagents.
2. **Never proceed past a malformed report.** Every report must have valid verdict frontmatter. Parse it before deciding the next action.
3. **Strict revision budget**: max 3 revisions per ticket (`r1`, `r2`, `r3`). After `r3` fails any gate, write `blocked_<ticket>.md` and move to the next ticket.
4. **Strict negotiation budget**: each failure gets exactly one planner-stance + one arbiter ruling. No further negotiation rounds. (Hardcoded; not configurable.)
5. **AGENT_STOP respect**: if `./AGENT_STOP` exists at any point, halt gracefully. Tell the user the run is paused.
6. **Order matters within a revision**: plan → (planreview if R1 & opt-in) → execute → livereview → testeval. Never re-order.
7. **State is the filesystem.** Do not maintain in-memory state across spawns; derive next action from `ls` + frontmatter parse.
8. **Eval phase is gated.** Skip entirely if `lifecycle.eval.enabled: false` in project.yml OR `eval_loop:false` at run/ticket level. If skipped, write `DONE_<ticket>.md` immediately after livereview PASS (without spawning eval).

---

## Execution — top-level flow

### STEP 1 — Pre-flight checks (parallel)

Run these in parallel; halt with a specific error if any fail.

1. **Arguments well-formed.** Parse `tickets:` and/or `ticket_files:`. Reject if both present or if neither present. For Jira mode, every ticket must have `name`. For MD mode, every entry must have `file` and the file must exist + parse as YAML frontmatter containing `id` and `acceptance_criteria`.

2. **`.pacer/info.md` exists.** If absent: halt with "Run `/pacer-init` first — codebase map missing."

3. **`.pacer/project.yml` exists** and parses as YAML. If absent or invalid: halt with the specific YAML error or "Run `/pacer-init` first — project config missing."

4. **`.pacer/reviewer-protocol.md` exists.** If absent: halt with "Harness corrupted — `.pacer/reviewer-protocol.md` missing. Re-copy from the pacer-harness repo."

5. **All six agent files exist** at `.pacer/agents/{pacer-plan, pacer-execute, pacer-planreviewer, pacer-reviewer, pacer-eval, pacer-arbiter}.md`. If any missing, halt and name the missing files.

6. **`review-user-guide.md` exists at project root** (required only if any reviewer-side spawn will fire — almost always). If absent: halt with "Copy `review-user-guide.example.md` to `review-user-guide.md` and fill in real credentials before running."

7. **`AGENT_STOP` not present.** If it is, halt with "Remove ./AGENT_STOP first."

8. **For Jira mode: Atlassian MCP reachable.** Call `mcp__claude_ai_Atlassian_Rovo__getAccessibleAtlassianResources`. If it errors, halt. (Skip this check in MD-only mode.)

### STEP 2 — Load runtime config from `.pacer/project.yml`

Extract and hold in memory for the whole run:
- `sides.<x>.dev.{command, cwd, port, health_check}` — for starting/stopping dev servers
- `sides.<x>.build.{command, cwd}` — for executor's build check (passed to executor as args, not used by orchestrator directly)
- `sides.<x>.test.<type>.{command, cwd}` — for eval (passed to eval as args)
- `models.<agent>` — which model to spawn each agent with (see "Model dispatch")
- `lifecycle.eval.{enabled, coverage, partial_levels}` — for eval gating (see "Eval gating")
- `runtime.revision_budget` — should equal 3; halt if not (this is hardcoded protocol)
- `runtime.agent_stop_file` — usually `./AGENT_STOP`
- `ticket_source.default` — for telemetry; not used to override the invocation mode

### STEP 3 — Generate run-id and create run directory

Run-id format: `run-YYYYMMDD-HHMMSS` (current local time). Example: `run-20260603-1430`.

Create `pace-ai-runs/<run-id>/`. Per-ticket subdirs created on demand.

### STEP 4 — Start dev servers in background

For each `side` declared in `project.yml.sides` (always start both for safety, even if no ticket touches one — keeps things simple):

1. Kill stale processes on the port:
   ```bash
   lsof -ti:<port> | xargs kill -9 2>/dev/null; true
   ```

2. Start the server in background, piped to log:
   ```bash
   cd <dev.cwd> && <dev.command> &> /tmp/pacer-<side>.log &
   ```
   Use `Bash` with `run_in_background: true`. Capture the task ID.

3. Poll readiness using `dev.health_check` (typically `nc -z localhost <port> && echo up` or `curl -fs <url> | grep -q .`). Wait up to 60 seconds total per side.

4. If a server doesn't come up: `tail -30 /tmp/pacer-<side>.log`, surface the error, halt.

### STEP 5 — Loop tickets sequentially

For each ticket in the input array:
1. Normalize the id:
   - Jira mode: `name` like `SCRUM-7` → preserve for API calls; `scrum7` for filenames (lowercase, no hyphen).
   - MD mode: parse the file's frontmatter `id` → use verbatim for API spawn args; lowercase-no-hyphen for filenames.
2. Create `pace-ai-runs/<run-id>/<ticket-lower>/` if absent.
3. Process the ticket through the lifecycle (STEP 6).
4. After the ticket terminates (DONE or blocked), append a one-line entry to the in-memory session summary.

### STEP 6 — Per-ticket lifecycle (state machine, filesystem-derived)

At each step:
1. `ls pace-ai-runs/<run-id>/<ticket-lower>/`
2. Determine the current state (see "State derivation" below)
3. Spawn the right subagent (see "Spawn patterns" below)
4. Wait for the spawn to return
5. Verify the expected file was written and has valid frontmatter
6. Loop back to step 1

Terminate the ticket when:
- A `DONE_<ticket-lower>.md` marker is written (success)
- A `blocked_<ticket-lower>.md` marker is written (budget exhausted or unresolvable)

---

## State derivation — which subagent to spawn next

Use this decision table. "Highest rev N" means the max revision number across all plan/exec/review/testeval files in the dir.

| Files present | Ticket flag | Next action |
|---|---|---|
| (empty) | any | spawn `pacer-plan` mode:firsttime rev:1 |
| `plan_<t>_r1.md` only | `review_plan: true` | spawn `pacer-planreviewer` rev:1 |
| `plan_<t>_r1.md` only | `review_plan: false/absent` | spawn `pacer-execute` rev:1 |
| `plan_<t>_rN.md` + `planreview_<t>_rN.md` (PASS) | — | spawn `pacer-execute` rev:N |
| `plan_<t>_rN.md` + `planreview_<t>_rN.md` (FAIL) | — | spawn `pacer-plan` mode:rework rev:N+1 (no negotiation provided yet) |
| `plan_<t>_rN.md` + `exec_<t>_rN.md` (PASS) | — | spawn `pacer-reviewer` rev:N |
| `plan_<t>_rN.md` + `exec_<t>_rN.md` (FAIL) | — | spawn `pacer-plan` mode:rework rev:N+1 (failure-report = exec) |
| ... + `livereview_<t>_rN.md` (PASS) | eval enabled | spawn `pacer-eval` rev:N |
| ... + `livereview_<t>_rN.md` (PASS) | **eval disabled** | write `DONE_<ticket-lower>.md` (skip eval); terminate |
| ... + `livereview_<t>_rN.md` (FAIL) | — | spawn `pacer-plan` mode:rework (planner decides agree or push back) |
| ... + `testeval_<t>_rN.md` (PASS) | — | write `DONE_<ticket-lower>.md`; terminate |
| ... + `testeval_<t>_rN.md` (FAIL) | — | spawn `pacer-plan` mode:rework (no negotiation yet) |
| `negotiation_<t>_rN.md` (verdict PENDING_ARBITER) | — | spawn `pacer-arbiter` failed-rev:N |
| `negotiation_<t>_rN.md` (verdict PLAN_REVISION) | — | spawn `pacer-plan` mode:rework rev:N+1 (with negotiation path) |
| `negotiation_<t>_rN.md` (verdict TEST_AMENDMENT or VERDICT_AMENDED) | — | re-spawn the failing gate in `amend` mode (see "Amendment handling") |
| `negotiation_<t>_rN.md` (verdict BLOCKED) | — | write `blocked_<ticket-lower>.md` with arbiter's reason; terminate |
| highest rev > 3 OR next rev would be > 3 | — | write `blocked_<ticket-lower>.md` "budget exhausted"; terminate |

**Important subtlety on the rework branch with no negotiation**: when the planner is spawned in rework mode without a negotiation file, the planner itself decides whether to:
- write `plan_<t>_r(N+1).md` (agreed; no negotiation needed) — proceed normally
- write `negotiation_<t>_rN.md` (pushed back) — orchestrator spawns arbiter next

Inspect what file the planner wrote. If it's a plan file → continue at rev N+1. If it's a negotiation file → spawn arbiter.

### Eval gating

"Eval disabled" means ANY of:
- `project.yml: lifecycle.eval.enabled: false`
- Invocation-level `eval_loop:false`
- Per-ticket `eval_loop:false`

"Eval is `unit-only`" means: spawn eval normally but pass `coverage: "unit-only"` in the spawn args (eval reads this to filter test types).

When eval is skipped for a ticket whose project default is `full`, log this in `DONE_<ticket-lower>.md`:
```
eval_skipped: true
eval_skipped_reason: "per-ticket eval_loop:false override (project default: full)"
```

### Amendment handling

When the arbiter rules `TEST_AMENDMENT` or `VERDICT_AMENDED`:
- The failed gate's verdict is amended without a new plan revision.
- Treat the negotiation file's frontmatter `ac_deviations:` as the new authoritative deviations.
- Spawn the same gate again in `mode: amend` — pass the original failure report path AND the arbiter's negotiation file path as inputs.
- The gate writes a new file with suffix `_amended.md` (e.g., `livereview_<t>_r2_amended.md`) reflecting the amendment.
- If verdict on amended file is PASS → proceed to next phase normally (livereview_amended PASS → spawn testeval IF eval enabled; testeval_amended PASS → write DONE).
- If verdict on amended file is still FAIL → that's a separate failure; spawn rework planner again. Note: amendment + re-fail still counts toward the revision budget — escalate budget concern if you're nearing r3.

---

## Spawn patterns — using the Agent tool

For every subagent spawn, use the `Agent` tool with:
- `subagent_type: "general-purpose"`
- `model:` override per `project.yml: models.<agent>`
- `prompt:` the standard spawn preamble below + skill-specific args

### Standard spawn preamble

Every spawn prompt starts with this fixed block, with placeholders filled in:

```
You are spawned by /pacer for ticket <TICKET-ID>.

Read these three files in order, then follow your skill file's instructions:
  1. .pacer/agents/<pacer-X>.md      ← your skill (what to do)
  2. .pacer/info.md                   ← codebase map (where info.md files live for this project)
  3. .pacer/project.yml               ← stack/build/test commands, lifecycle gates

ticket_source: <jira:SCRUM-7  |  md-file:/abs/path/to/x.md>
run-dir: pace-ai-runs/<run-id>/<ticket-lower>/
rev: <N>
mode: <firsttime | rework | amend | (none — phase default)>
side: <backend | frontend | both>
<skill-specific args: plan-path, exec-path, failure-report-path, negotiation-path, coverage>

When done, return ONLY a one-line summary in this exact format:
  WROTE: <file-path-you-wrote>  VERDICT: <verdict-value>

Do not include any other commentary. The orchestrator parses your one-line summary.
```

### Example spawn — firsttime planner for SCRUM-7 (Jira mode)

```
Agent({
  description: "Plan SCRUM-7 r1 firsttime",
  subagent_type: "general-purpose",
  model: "opus",
  prompt: "You are spawned by /pacer for ticket SCRUM-7.\n\nRead these three files in order, then follow your skill file's instructions:\n  1. .pacer/agents/pacer-plan.md\n  2. .pacer/info.md\n  3. .pacer/project.yml\n\nticket_source: jira:SCRUM-7\nrun-dir: pace-ai-runs/run-20260603-1430/scrum7/\nrev: 1\nmode: firsttime\nside: backend\n\nWhen done, return ONLY a one-line summary in this exact format:\n  WROTE: <file-path-you-wrote>  VERDICT: <verdict-value>\n\nDo not include any other commentary."
})
```

### Example spawn — eval in unit-only mode (MD mode)

```
Agent({
  description: "Eval TKT-001 r1 unit-only",
  subagent_type: "general-purpose",
  model: "sonnet",
  prompt: "You are spawned by /pacer for ticket TKT-001.\n\nRead these three files in order, then follow your skill file's instructions:\n  1. .pacer/agents/pacer-eval.md\n  2. .pacer/info.md\n  3. .pacer/project.yml\n\nticket_source: md-file:/Users/me/proj/docs/tickets/feature-x.md\nrun-dir: pace-ai-runs/run-20260603-1430/tkt001/\nrev: 1\nside: backend\ncoverage: unit-only\nexec-path: pace-ai-runs/run-20260603-1430/tkt001/exec_tkt001_r1.md\n\nWhen done, return ONLY a one-line summary in this exact format:\n  WROTE: <file-path-you-wrote>  VERDICT: <verdict-value>\n\nDo not include any other commentary."
})
```

### Verifying the spawn output

After the Agent returns:
1. Parse the one-line summary. Extract the file path and verdict.
2. Open the file with `Read`. Verify the frontmatter `verdict:` field matches what the subagent claimed.
3. If the frontmatter is missing, malformed, or contradicts the summary → re-spawn ONCE with an explicit "previous spawn produced malformed output, here's what we expected" prompt. If the re-spawn fails too, halt that ticket with `blocked_<ticket-lower>.md` "spawn malformed output unrecoverable".

---

## Mid-run controls

### Kill switch (AGENT_STOP)

Before EACH spawn: `if [ -e <runtime.agent_stop_file> ]; then halt; fi`

If detected, write a short note to `pace-ai-runs/<run-id>/PAUSED.md` describing the state, tell the user the run is paused. Don't spawn anything else. We don't auto-resume in v1 — each `/pacer` is a fresh run.

### Verdict frontmatter validation

After every spawn, parse the report's frontmatter strictly:
- `verdict:` must be present and be one of the allowed values for that phase (see `.pacer/reviewer-protocol.md` section 4).
- `phase:` must match the spawn type.
- `ticket:`, `rev:` must match the spawn arguments.
- `ticket_source:` must match the spawn's ticket source.

Reject and re-spawn once on any mismatch.

---

## STEP 7 — Cleanup at session end

When the ticket loop terminates (all tickets DONE or blocked), or when AGENT_STOP halts you:

1. Kill background processes for every started side:
   ```bash
   lsof -ti:<port> | xargs kill -9 2>/dev/null; true
   ```

2. Write `pace-ai-runs/<run-id>/SESSION_SUMMARY.md`:

```markdown
# pacer Session — <run-id>
Started: <timestamp>
Ended: <timestamp>
Total tickets: N
Completed: M  (DONE_<ticket>.md present)
Blocked: K  (blocked_<ticket>.md present)
Paused mid-run: yes/no  (PAUSED.md present)

## Per-ticket outcomes
| Ticket | Source | Final State | Final Rev | Eval | Notes |
|---|---|---|---|---|---|
| SCRUM-7 | jira | DONE | r2 | full | Plan r1 review-passed; r2 livereview + testeval both passed |
| SCRUM-8 | jira | BLOCKED | r3 | full | testeval failed at r3; budget exhausted |
| TKT-001 | md-file | DONE | r1 | unit-only | per-ticket override |

## Token / cost note
Total subagent spawns: <count>
Approx model split: opus <N> spawns, sonnet <M> spawns
```

3. Surface the summary path to the user.

4. Do NOT git commit automatically. Tell the user: "Run finished. Review artifacts under `pace-ai-runs/<run-id>/` and commit when ready."

---

## Argument parsing notes

- `tickets:[...]` is a JSON-like array of ticket objects. Parse leniently.
- `ticket_files:[...]` is a JSON-like array of `{file: <path>}` objects. Each file is opened and validated (frontmatter `id` + `acceptance_criteria` required).
- If both `tickets:` and `ticket_files:` are passed in the same invocation, halt.
- `eval_loop:` may be a top-level invocation flag OR a per-ticket field. Per-ticket wins.
- `review_plan:` defaults to `false` if absent.
- `side:` Jira mode default: try inferring from issue labels/components; fall back to `both`. MD mode default: from the file's `side:` frontmatter; fall back to `both`.
- `req_files:` is a comma-separated string of relative paths; passed to planner verbatim.
- `notes:` is free text; passed to planner verbatim.

If the array is malformed (unparseable JSON, missing required field, MD file without `acceptance_criteria`), halt and quote the exact malformed entry.

---

## Anti-patterns — do NOT do these

- Do not spawn multiple subagents in parallel within a ticket — strictly sequential.
- Do not spawn the next ticket's first phase until the previous ticket has DONE or blocked.
- Do not skip the per-spawn frontmatter validation.
- Do not write any `.md` files yourself except the run-summary, blocked, DONE, and PAUSED markers. All other files are subagent outputs.
- Do not edit any subagent's output file. If a file is wrong, re-spawn — don't patch.
- Do not silently retry on tool errors more than once per spawn.
- Do not exceed the rev=3 budget per ticket under any circumstance.
- Do not auto-commit, auto-push, or modify git state. The user controls git.
- Do not parse the Jira ticket or MD ticket file yourself — agents do that. You only know the ticket source identifier.
- Do not mix Jira and MD modes in a single invocation.

---

## Examples

### Happy path
```
/pacer tickets:[{name:"SCRUM-7", side:"backend"}]

→ run-id: run-20260603-1430
→ servers started per project.yml
→ ticket SCRUM-7:
   plan r1 (opus, firsttime)            WROTE: plan_scrum7_r1.md         VERDICT: PASS
   exec r1 (sonnet)                      WROTE: exec_scrum7_r1.md         VERDICT: PASS
   reviewer r1 (sonnet)                  WROTE: livereview_scrum7_r1.md   VERDICT: PASS
   eval r1 (sonnet)                      WROTE: testeval_scrum7_r1.md     VERDICT: PASS
   → DONE_scrum7.md
→ servers killed, summary written
→ "Run finished. 1/1 tickets completed."
```

### Negotiation path
```
/pacer tickets:[{name:"SCRUM-8"}]

→ plan r1 PASS → exec r1 PASS → reviewer r1 FAIL (AC2 broken)
→ plan rework (no negotiation provided)
                      WROTE: negotiation_scrum8_r1.md   VERDICT: PENDING_ARBITER  (planner pushed back on AC3)
→ arbiter r1          appends ruling                    VERDICT: PLAN_REVISION
→ plan rework (with negotiation)
                      WROTE: plan_scrum8_r2.md          VERDICT: PASS
→ exec r2 PASS → reviewer r2 PASS → eval r2 PASS
→ DONE_scrum8.md
```

### Eval-skip path (small fix)
```
/pacer tickets:[{name:"SCRUM-9", eval_loop:false}]

→ plan r1 PASS → exec r1 PASS → reviewer r1 PASS
→ (eval skipped per ticket override)
→ DONE_scrum9.md with:
   eval_skipped: true
   eval_skipped_reason: "per-ticket eval_loop:false override (project default: full)"
```

### Markdown-file mode
```
/pacer ticket_files:[{file:"docs/tickets/export-csv.md"}]

→ MD file parsed: id=TKT-001, ACs extracted from frontmatter
→ Each spawn told: ticket_source: md-file:/abs/path/to/export-csv.md
→ No Jira calls made by any agent (verified by absence of MCP calls in spawn outputs)
→ DONE_tkt001.md
```

### Blocked path
```
/pacer tickets:[{name:"SCRUM-10"}]

→ plan/exec/reviewer/eval cycles through r1, r2, r3
→ At r3, testeval still FAILs
→ Budget exhausted → write blocked_scrum10.md
→ Move to next ticket
```
