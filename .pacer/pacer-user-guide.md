# Pacer — How to Use

Human-facing reference. Read this if you're driving a ticket through `/pacer`.

---

## 1. What pacer is

A bounded, AC-traceable AI lifecycle for shipping tickets through code:

```
plan → (planreview if opt-in) → execute → livereview → testeval → DONE
```

with a single appeal step (negotiation + arbiter ruling) on any gate failure. State lives entirely on disk under `pace-ai-runs/<run-id>/<ticket>/`. The orchestrator is a state machine; the six specialist agents do the actual work; you read the artifacts to audit what happened.

---

## 2. Prerequisites checklist

Before invoking `/pacer`, confirm:
- `CLAUDE.md` is present at the project root (and per-side if monorepo). If not, run Claude's `/init` first.
- `/pacer-init` has been run once on this project. It produced:
  - `.pacer/info.md` (codebase map)
  - `.pacer/project.yml` (stack, commands, ports, lifecycle gates)
  - `.pacer/tests-plan.md` (test-infra decisions)
  - `review-user-guide.md` (creds + env allowlist)
  - `<folder>/info.md` files at the right tiers
- For **Jira mode**: Atlassian MCP is reachable.
- `AGENT_STOP` file does NOT exist at the project root.

---

## 3. Two ways to invoke

### Jira mode (default)

```
/pacer tickets:[{name:"SCRUM-7"}]
```

With options:
```
/pacer tickets:[{name:"SCRUM-7", review_plan:true, side:"backend"}]
/pacer tickets:[
  {name:"SCRUM-7", side:"backend"},
  {name:"SCRUM-8", review_plan:true, related_files:"backend/src/controllers/user.controller.ts,backend/src/services/user.service.ts"},
  {name:"SCRUM-9", notes:"Passwords must NEVER appear in API response payloads — exclude password fields from all DTOs."}
]
```

### Markdown-file mode

For when Jira isn't available or the source of truth lives in the repo:

```
/pacer ticket_files:[{file:"docs/tickets/export-csv.md"}]
/pacer ticket_files:[{file:"docs/tickets/export-csv.md", review_plan:true, notes:"Reuse CSV streaming util in backend/src/utils/csv.util.ts"}]
```

The markdown file's frontmatter `acceptance_criteria` becomes the authoritative AC list. The orchestrator tells every spawned agent: "source of truth is this file; do NOT call Jira." A run cannot mix both modes — pick one per invocation.

#### Markdown ticket file format

```yaml
---
id: TKT-001
title: "Add export-to-CSV"
acceptance_criteria:
  - "AC1: User can click Export and download a CSV with all visible rows."
  - "AC2: CSV header row matches the visible column labels."
  - "AC3: Export is gated by the 'reports.export' permission; 403 otherwise."
side: backend              # optional
---

# Description / context (free-form)

Background, links to designs, notes from PM call, etc. Agents read this as context.
```

---

## 4. Ticket spec fields (full reference)

Per-ticket fields:

| Field | Required | Type | Meaning |
|---|---|---|---|
| `name` | yes (Jira mode) | string | Jira key, e.g. `SCRUM-7` |
| `file` | yes (MD mode) | path | `.md` file with AC frontmatter |
| `review_plan` | no (default false) | bool | Run planreviewer at R1 before executing |
| `side` | no | `backend` \| `frontend` \| `both` | Override side inference |
| `related_files` | no | comma-separated paths | Extra files the planner should treat as context |
| `notes` | no | free text | Developer hint passed to planner (e.g., "passwords must never be sent to frontend") |
| `eval_loop` | no (default = project) | `true` \| `false` \| `"unit-only"` | Override `lifecycle.eval` for this ticket. `false` skips eval entirely (saves tokens on small fixes); `"unit-only"` runs unit tests only. Logged in `DONE_<ticket>.md` for audit trail. |

Invocation-level flags (apply to all tickets in the run):

```
/pacer tickets:[...]                       # use project.yml defaults
/pacer tickets:[...] eval_loop:false       # disable eval for ALL tickets in this run
/pacer tickets:[...] eval_loop:"unit-only" # all tickets run unit tests only
```

Precedence: per-ticket `eval_loop:` > invocation flag > `project.yml` default. When an override differs from `project.yml`, the orchestrator prints a one-line warning at start and writes `eval_skipped: true` + reason into `DONE_<ticket>.md`.

---

## 5. The lifecycle in one diagram

```
plan ──► (planreviewer if opt-in) ──► execute ──► livereview ──► testeval ──► DONE
   ▲                  │                  │             │             │
   │                  │                  │             │             │
   │              [FAIL: planner agrees] [FAIL]        [FAIL]        [FAIL]
   │                  │                  ▼             ▼             ▼
   │                  │              [planner: agree or push back]
   │                  │                  │
   │                  │              [if push back ⇒ negotiation ⇒ arbiter rules]
   │                  ▼                  │
   │              REPLAN ◄───────────────┤  (PLAN_REVISION → r+1)
   └──────────────────┘                  │
                                     [TEST_AMENDMENT / VERDICT_AMENDED → same r, gate re-runs in amend mode]
                                     [BLOCKED → terminate ticket]
```

---

## 6. The six agents — one line each

| Agent | What it does | Model (default) |
|---|---|---|
| `pacer-plan` | Reads ticket + project conventions + relevant `info.md`s; writes `plan_<t>_r<N>.md` with files-to-create manifest and AC→file mapping. | opus |
| `pacer-planreviewer` | (Opt-in, R1 only) Reads the plan; verifies every AC is covered with explicit file mapping. Cheapest gate — catches errors before any code is written. | opus |
| `pacer-execute` | Reads plan + `info.md` for each touched folder; writes the files; runs the build; reports clean/fail. | sonnet |
| `pacer-reviewer` | Hits the **running app** with curl + Playwright; verifies behaviour against ACs using credentials from `review-user-guide.md`; takes screenshots. | sonnet |
| `pacer-eval` | Writes unit / integration / e2e tests **from AC text** (not from the implementation, to stay adversarial); runs them; reports pass/fail per AC. | sonnet |
| `pacer-arbiter` | When the planner pushes back on a gate's FAIL verdict, the arbiter rules. Outputs one of: `PLAN_REVISION`, `TEST_AMENDMENT`, `VERDICT_AMENDED`, `BLOCKED`. | opus |

Models are configurable per agent in `.pacer/project.yml` under the `models:` block. Budget-conscious teams can drop planner/planreviewer to sonnet for ~3× cost savings at the cost of some planning quality.

---

## 7. Reading a run directory

```
pace-ai-runs/run-20260603-1430/scrum7/
├── plan_scrum7_r1.md           ← plan, revision 1
├── exec_scrum7_r1.md           ← what was actually written
├── livereview_scrum7_r1.md     ← behavioural verdict (curl + screenshots)
├── testeval_scrum7_r1.md       ← test verdict
├── negotiation_scrum7_r1.md    ← only if planner pushed back
├── evidence/                   ← screenshots + console logs (flat across all revs)
└── DONE_scrum7.md              ← success marker; final verdict summary
```

If `blocked_scrum7.md` is present instead of `DONE_*`, the ticket terminated unresolved (likely budget exhausted at r3 or arbiter ruled `BLOCKED`).

A `SESSION_SUMMARY.md` lives at the run root with per-ticket outcomes and total spawn counts.

---

## 8. Mid-run controls

- **Pause:** `touch AGENT_STOP` at the project root. The kill-switch hook blocks the next tool call; the orchestrator notices, writes `PAUSED.md`, and exits cleanly.
- **Resume:** in v1 there's no automatic resume — `rm AGENT_STOP` and re-invoke `/pacer` with the same tickets. State on disk means it picks up where it left off.

---

## 9. Revision vs negotiation (the bit people get wrong)

- **Revision budget = 3** (ticket-level). A revision is a full replan + reexecute.
- **Negotiation = 1 per failure** (within a revision). When a gate fails, planner appeals once, arbiter rules once. Arbiter's `PLAN_REVISION` consumes a revision; `TEST_AMENDMENT` / `VERDICT_AMENDED` does not.
- If r3 still fails any gate, ticket is `blocked` — open a ticket with the run-dir attached.

---

## 10. Turning off eval to save tokens

Writing tests is the most expensive phase per token. For small fixes (typos, copy changes, one-line bug fixes), eval is wasteful.

- **Project default** lives in `.pacer/project.yml` → `lifecycle.eval.enabled` and `lifecycle.eval.coverage`.
- **Per-ticket override:** `/pacer tickets:[{name:"SCRUM-7", eval_loop:false}]`
- **Per-run override:** `/pacer tickets:[...] eval_loop:false`
- Every override is logged in `DONE_<ticket>.md` so audits can see exactly which tickets shipped without test coverage.

Arbiter is independent of eval — it still fires for planreview or livereview failures.

---

## 11. `review-user-guide.md` safety contract

- Lives gitignored. Only `review-user-guide.example.md` (scrubbed) is committed.
- Env access is **allowlist-only** (files + var names). Reviewer refuses to read anything off-list and logs the refusal in every livereview report.
- **Never put production secrets here.** Test accounts only. Local DBs only. Sandbox API keys only.

If you ever need to debug what reviewer is doing with creds, check the "Env allowlist" block at the top of any `livereview_*.md` — it echoes the allowlist used.

---

## 12. Common failures + remedies

- **"Dev server not up at <url>"** → run the server manually, check `tail -30 /tmp/pacer-<side>.log`. The orchestrator started the server per `.pacer/project.yml` — verify `dev.command` and `dev.port` are correct.
- **"Plan keeps failing planreview"** → likely an AC is ambiguous in the ticket — clarify in Jira/MD file and retry.
- **"Eval writes flaky integration tests"** → missing test-infra setup. Re-run `/pacer-init` and answer the Test/* questions to scaffold helpers.
- **"Reviewer reports `env access denied`"** → expand the allowlist in `review-user-guide.md` (carefully — only local-only values).
- **"Ticket marked blocked at r3"** → read the most recent failure report + arbiter rulings under `pace-ai-runs/<run-id>/<ticket>/`. Often the underlying ambiguity needs human resolution before pacer can succeed.
- **"Spawn returned malformed output"** → orchestrator re-spawns once. If second spawn also malformed, ticket goes `blocked` with "spawn malformed output unrecoverable" — file a bug against the relevant agent.

---

## 13. Where things live

| Want to | Path |
|---|---|
| Tweak the orchestrator | `.claude/commands/pacer.md` |
| Tweak an agent's behavior | `.pacer/agents/pacer-<name>.md` |
| Change verdict types or amendment rules | `.pacer/reviewer-protocol.md` |
| Change build/test/dev commands or ports | `.pacer/project.yml` |
| Document a folder's conventions | `<folder>/info.md` |
| Update the codebase map after restructuring | re-run `/pacer-init` (idempotent) |
| Change test-infra strategy | re-run `/pacer-init`, answer Test/* questions differently |
| Add/rotate credentials for live testing | `review-user-guide.md` (and the committed `review-user-guide.example.md`) |
