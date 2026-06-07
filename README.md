# pacer-harness

A bounded, auditable AI lifecycle that ships tickets through code — **plan → execute → live behavioural review → tests → done** — with a single appeal step on any failure. Stack-agnostic. Drop it into any codebase.

---

## What it is

Pacer turns a ticket (Jira issue or a markdown file with acceptance criteria) into shipped, reviewed, tested code — without you babysitting each step.

You hand it a ticket. It plans the change, writes the code, **runs your app and verifies the behaviour against the acceptance criteria** (curl + Playwright, real screenshots), writes tests from the AC text, and only then marks the ticket done. If any gate fails, the planner gets exactly one appeal; an arbiter rules; the loop either revises or blocks. Everything it does lands on disk as readable artifacts you can audit after the fact.

**Why it's different from "let the agent code":**
- **Bounded** — hard revision budget (3) and a single negotiation per failure. It can't spin forever or quietly drift off-scope.
- **AC-traceable** — every acceptance criterion maps to a file in the plan and a verdict in the review. Nothing ships unmapped.
- **Behaviourally verified** — the reviewer hits the *running app*, not just the source. Tests are written from the AC, not from the implementation, so they stay adversarial.
- **Stack-agnostic** — nothing is hard-coded to a framework. A one-time `/pacer-init` detects your stack and writes per-project config; the same six agents then drive Python, Go, Java, TS, or anything else.

Under the hood it's an orchestrator (a state machine) that spawns **six fixed specialist agents**. The orchestrator coordinates; the agents do the work; you read the artifacts.

---

## Install & setup

Pacer isn't a package you install — it's two folders (`.claude/` and `.pacer/`) that live in your repo. Adoption is a file copy plus a one-time init.

### 1. Pull the two folders into your project

Both are dot-folders, so a normal `cp *` will skip them — copy them explicitly. Pick whichever fits:

```bash
cd /path/to/your-project

# Option A — clone to a temp dir, copy the two folders, discard the clone (works everywhere)
git clone --depth 1 https://github.com/nihalk476/Pacer.git /tmp/pacer-harness \
  && cp -r /tmp/pacer-harness/.claude /tmp/pacer-harness/.pacer . \
  && rm -rf /tmp/pacer-harness

# Option B — degit, no git history (needs Node)
npx degit nihalk476/Pacer/.claude .claude
npx degit nihalk476/Pacer/.pacer  .pacer

# Option C — tarball, extract only the two folders (no clone)
curl -L https://github.com/nihalk476/Pacer/archive/refs/heads/main.tar.gz \
  | tar -xz --strip-components=1 '*/.claude' '*/.pacer'
```

> If your project already has a `.claude/`, the copy merges in `commands/pacer.md` and `commands/pacer-init.md` without touching your existing commands.

### 2. Scaffold per-project config (run once)

In Claude Code, from your project root:

```
/pacer-init
```

This detects your stack and writes everything stack-specific:

| File | What it holds |
|---|---|
| `.pacer/info.md` | codebase map |
| `.pacer/project.yml` | stack, build/test/dev commands, ports, lifecycle gates, per-agent models |
| `.pacer/tests-plan.md` | test-infra decisions |
| `review-user-guide.md` | credentials + env allowlist for live testing (gitignored) |
| `<folder>/info.md` | per-folder conventions, placed at the right tiers |

`info.md` files are written to stay correct *without* re-running init. Instead of freezing a copy of a real file (which rots), each one (a) **mines the practices** that hold across a folder's siblings — "every service wraps multi-table writes in a transaction", tagged `[universal]`/`[common]` — (b) shows a **generic skeleton** with placeholder names, and (c) **points at a live `exemplar`** file. The mined practices describe the code's habits, so one file changing can't falsify them; the precedence rule every agent follows is **live code wins** — info.md guides new code and flags drift, it never overrides what the code currently does. `/pacer-init` is still idempotent and does a coarse staleness check on re-run, but that's a safety net, not the mechanism.

### Prerequisites

- A `CLAUDE.md` at your project root — run Claude's `/init` first if you don't have one.
- Claude Code installed.
- **Jira mode** only: Atlassian MCP wired up.
- Build/test commands, ports, framework: detected or asked during `/pacer-init`.

---

## How to use it

Two ways to feed pacer a ticket. **Pick one mode per run — you can't mix them.**

### Jira mode (default)

```
/pacer tickets:[{name:"SCRUM-7"}]
```

With per-ticket options:

```
/pacer tickets:[
  {name:"SCRUM-7", side:"backend"},
  {name:"SCRUM-8", review_plan:true, related_files:"backend/src/services/user.service.ts"},
  {name:"SCRUM-9", notes:"Passwords must NEVER appear in API response payloads."}
]
```

### Markdown-file mode

For when Jira isn't available or the source of truth lives in the repo:

```
/pacer ticket_files:[{file:"docs/tickets/export-csv.md"}]
/pacer ticket_files:[{file:"docs/tickets/export-csv.md", review_plan:true, notes:"Reuse the CSV util in backend/src/utils/csv.util.ts"}]
```

The file's frontmatter `acceptance_criteria` becomes the authoritative AC list:

```yaml
---
id: TKT-001
title: "Add export-to-CSV"
acceptance_criteria:
  - "AC1: User can click Export and download a CSV with all visible rows."
  - "AC2: CSV header row matches the visible column labels."
  - "AC3: Export is gated by the 'reports.export' permission; 403 otherwise."
side: backend            # optional
---

# Description / context (free-form)
Background, design links, notes from the PM call — agents read this as context.
```

### Generating tickets from a free-form request — `/pacer-ticket-writer` *(experimental)*

> **Recommendation:** for day-to-day use, drive `/pacer` from **Jira mode** — a Jira issue is your reviewed, agreed source of truth and keeps the AC list out of the model's hands. `/pacer-ticket-writer` is a convenience for when you don't have a ticket written yet. Treat its output as a *draft*: skim the generated ACs before feeding them to `/pacer`.

Don't want to hand-write the markdown above? `/pacer-ticket-writer` turns a one-line request into one or more well-shaped `.md` tickets in `.pacer/tickets/`. It reads your codebase, decides how to split the work (biasing toward separate backend/frontend tickets), assigns sequential IDs, and derives testable acceptance criteria — thinking like a scrum master + senior dev.

```
/pacer-ticket-writer type:<new|new_but_related|modify|bug> feature:"<description>" \
  [related_files:"<comma-separated>"] [side:<backend|frontend|both>] [epic:"<name>"] [priority:<low|med|high>]
```

`related_files:` is **required** for every type except `new`. Examples:

```
# brand-new feature
/pacer-ticket-writer type:new \
  feature:"Add an export-to-CSV button on the products list that downloads all visible rows."

# bug fix against an existing file
/pacer-ticket-writer type:bug related_files:"backend/src/services/auth.service.ts" \
  feature:"Login returns 500 instead of 401 when the email exists but the password is wrong."

# full-stack request — writer auto-splits into a BE ticket and a FE ticket (FE depends on BE)
/pacer-ticket-writer type:new \
  feature:"Add Stripe checkout: backend creates a Checkout Session; frontend Buy button opens the session URL."
```

It prints the next step for you — the `/pacer ticket_files:[...]` invocation wired to the files it just wrote:

```
Wrote 2 ticket(s) to .pacer/tickets/:
  TKT-007  [backend, new]   Add Stripe checkout session endpoint
  TKT-008  [frontend, new]  Add Stripe Checkout Buy button (depends on TKT-007)

Next step:
  /pacer ticket_files:[{file:".pacer/tickets/TKT-007.md"}, {file:".pacer/tickets/TKT-008.md"}]
```

It's human-invoked (never spawned by `/pacer`), writes ticket files only — never source code — and requires `/pacer-init` to have run first so it can cite real files in the ACs.

### Ticket fields

Per-ticket:

| Field | Required | Type | Meaning |
|---|---|---|---|
| `name` | Jira mode | string | Jira key, e.g. `SCRUM-7` |
| `file` | MD mode | path | `.md` file with AC frontmatter |
| `review_plan` | no (default false) | bool | Run the plan reviewer before any code is written |
| `side` | no | `backend` \| `frontend` \| `both` | Override side inference |
| `related_files` | no | comma-separated paths | Extra files the planner treats as context |
| `notes` | no | free text | Hint passed to the planner |
| `eval_loop` | no | `true` \| `false` \| `"unit-only"` | Override test phase for this ticket. `false` skips tests (cheap for small fixes); `"unit-only"` runs unit tests only |

Run-level flags (apply to every ticket in the invocation):

```
/pacer tickets:[...] eval_loop:false        # disable tests for all tickets this run
/pacer tickets:[...] eval_loop:"unit-only"  # unit tests only
```

**Precedence:** per-ticket `eval_loop` > run flag > `project.yml` default. Any override is logged in `DONE_<ticket>.md` so audits show exactly what shipped without coverage.

### Reading the results

Each ticket gets a run directory you can read top to bottom:

```
pace-ai-runs/run-20260603-1430/scrum7/
├── plan_scrum7_r1.md          ← the plan (revision 1) with AC→file mapping
├── exec_scrum7_r1.md          ← what was actually written + build result
├── livereview_scrum7_r1.md    ← behavioural verdict (curl + screenshots)
├── testeval_scrum7_r1.md      ← test verdict, per AC
├── negotiation_scrum7_r1.md   ← only if the planner appealed
├── evidence/                  ← screenshots + console logs
└── DONE_scrum7.md             ← success marker + final verdict summary
```

A `blocked_scrum7.md` instead of `DONE_*` means the ticket terminated unresolved (budget exhausted or arbiter ruled `BLOCKED`). `SESSION_SUMMARY.md` at the run root has per-ticket outcomes and spawn counts.

### Mid-run controls

- **Pause:** `touch AGENT_STOP` at the project root. The kill-switch blocks the next tool call; the orchestrator writes `PAUSED.md` and exits cleanly.
- **Resume:** `rm AGENT_STOP` and re-invoke `/pacer` with the same tickets — state on disk lets it pick up where it left off.

---

## How it works

### The lifecycle

```
plan ──► (plan review if opt-in) ──► execute ──► live review ──► test eval ──► DONE
   ▲                │                    │             │             │
   │            [FAIL]                [FAIL]        [FAIL]        [FAIL]
   │                │                    └──────┬──────┴─────────────┘
   │                │                           ▼
   │                │              planner appeals once → arbiter rules:
   │                │                  PLAN_REVISION  → replan (r+1)
   │                ▼                  TEST_AMENDMENT / VERDICT_AMENDED → re-run gate, same r
   └──────────── REPLAN                BLOCKED → terminate ticket
```

State lives entirely on disk under `pace-ai-runs/<run-id>/<ticket>/`. The orchestrator is the state machine; the agents do the work; you audit the artifacts.

### The six agents

| Agent | What it does | Default model |
|---|---|---|
| `pacer-plan` | Reads the ticket + conventions + relevant `info.md`s; writes a plan with a files-to-create manifest and AC→file mapping. | opus |
| `pacer-planreviewer` | *(opt-in, before any code)* Verifies every AC is covered with an explicit file mapping. The cheapest gate — catches errors before a line is written. | opus |
| `pacer-execute` | Reads the plan + folder `info.md`s; writes the files; runs the build; reports clean/fail. | sonnet |
| `pacer-reviewer` | Hits the **running app** with curl + Playwright; verifies behaviour against the ACs using creds from `review-user-guide.md`; takes screenshots. | sonnet |
| `pacer-eval` | Writes unit / integration / e2e tests **from the AC text** (not the implementation, to stay adversarial); runs them; reports pass/fail per AC. | sonnet |
| `pacer-arbiter` | When the planner appeals a FAIL, rules one of `PLAN_REVISION`, `TEST_AMENDMENT`, `VERDICT_AMENDED`, `BLOCKED`. | opus |

Models are configurable per agent in `.pacer/project.yml` under `models:`. Budget-conscious teams can drop the planner to sonnet for ~3× savings at some planning-quality cost.

### Revisions vs negotiation (the bit people get wrong)

- **Revision budget = 3** per ticket. A revision is a full replan + re-execute.
- **Negotiation = 1 per failure** within a revision: the planner appeals once, the arbiter rules once. A `PLAN_REVISION` ruling consumes a revision; `TEST_AMENDMENT` / `VERDICT_AMENDED` does not.
- If revision 3 still fails any gate, the ticket is `blocked` — read the latest failure report + arbiter rulings in the run dir; the underlying ambiguity usually needs a human.

### The `review-user-guide.md` safety contract

- Gitignored — only a scrubbed `review-user-guide.example.md` is committed.
- Env access is **allowlist-only** (files + var names). The reviewer refuses anything off-list and logs the refusal in every live-review report.
- **Test accounts, local DBs, sandbox keys only. Never production secrets.**

---

## Where things live

| Want to | Path |
|---|---|
| Tweak the orchestrator | `.claude/commands/pacer.md` |
| Tweak an agent's behaviour | `.pacer/agents/pacer-<name>.md` |
| Change verdict types / amendment rules | `.pacer/reviewer-protocol.md` |
| Change build/test/dev commands or ports | `.pacer/project.yml` |
| Document a folder's conventions | `<folder>/info.md` |
| Update the codebase map after restructuring | re-run `/pacer-init` (idempotent) |
| Add/rotate live-testing credentials | `review-user-guide.md` |

Full human-facing reference (common failures, troubleshooting, every field): [`.pacer/pacer-user-guide.md`](.pacer/pacer-user-guide.md).

---

## License

[Choose your license.]
