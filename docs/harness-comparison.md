# Pacer vs. other AI coding harnesses

A comparison of Pacer against four other file-based "harnesses" that wrap a
coding agent in process so it can run longer without drifting:

- **cwc-long-running-agents** — Anthropic's "Code with Claude 2026" demo config
  ([anthropics/cwc-long-running-agents](https://github.com/anthropics/cwc-long-running-agents/tree/main/claude-code-config/.claude))
- **Spec Kit** — GitHub's spec-driven development toolkit ([github/spec-kit](https://github.com/github/spec-kit))
- **BMAD-METHOD** — Breakthrough Method of Agile AI-Driven Development ([bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD))
- **GSD** — "Get Shit Done" ([open-gsd/gsd-core](https://github.com/open-gsd/gsd-core))

## Two families

All five attack the same root problem — agents drift and "lie" about being done
over long runs — but split into two families:

- **Spec-quality harnesses** (Spec Kit, BMAD): get the *intent* right before code
  — heavy planning, document lineage, human gates.
- **Execution-trust harnesses** (cwc, GSD, **Pacer**): keep a long *autonomous*
  run honest — fresh contexts, evidence, bounded loops.

Pacer sits in the second camp, but it is the only one that makes **adversarial
behavioural verification against a running app** the load-bearing gate rather
than an afterthought.

## At a glance

| Axis | **Pacer** | cwc-long-running-agents | Spec Kit | BMAD-METHOD | GSD |
|---|---|---|---|---|---|
| Origin | nihalk476 | Anthropic (CwC 2026 demo) | GitHub | bmad-code-org | open-gsd |
| Weight | Medium | Light | Medium | **Heavy** | Light |
| Unit of work | **Ticket (AC list)** | Feature in `PROGRESS.md` | Feature spec | Sharded story | Phase |
| Core insight | Verify behaviour, not source | Agents lie about "done" → enforce with hooks | Specs are the durable artifact | Simulate an agile team | Don't let one context do everything |
| Truth source | The **ticket's ACs** (Jira/MD) | spec + opened evidence | the spec.md | PRD/architecture | REQUIREMENTS.md |
| Verification | **Live app: curl + Playwright + screenshots** | Live app + Read-gated evidence | None (static analyze, human review) | QA agent reviews *code* | Manual acceptance test |
| Independent reviewer | **Yes — 4 adversarial agents** | Yes — 1 evaluator | No (human) | Yes — QA persona | Yes — verifier subagent |
| Tests | **Written from AC, not impl** | contract `passes:false` | TDD *ordering* only, doesn't run | QA writes/refactors | Verifier-driven |
| Bounded iteration | **Hard: 3 revisions + 1 appeal** | Outer loop until `passes:true` | **None** (runs once) | Stop after 3 fails/task | Loops, soft |
| Roles | 6 fixed specialists | 1 builder + 1 evaluator | 1 agent, many commands | **10+ personas** | Anon functional subagents |
| Human gate | Optional plan review | Steer/kill files | **Heavy** (every phase) | **Heavy** (approve each story) | Optional |
| Conflict resolution | **Arbiter ruling (4 verdicts)** | None | None | QA gate | None |
| State | `pace-ai-runs/` artifacts | PROGRESS.md + git + json | `specs/NNN/` docs | `docs/stories/` | `.planning/` |

## One-line characterization

- **cwc-long-running-agents** — Anthropic's *teaching example* of "plausibility ≠
  correctness." Minimal: one builder, one powerless fresh-context evaluator, and
  PreToolUse hooks that mechanically block marking a result "pass" until you've
  opened the evidence file with Read. Honest that its hooks are "not a security
  boundary."
- **Spec Kit** — spec-first toolkit. `/constitution → /specify → /clarify →
  /plan → /tasks → /implement`. The machinery is *templates + a read-only
  analyzer + human review gates*. It does not run your app, run tests, or bound
  iteration — discipline comes from documents and the human.
- **BMAD-METHOD** — an entire AI agile org (Analyst, PM, Architect, UX, PO,
  Scrum Master, Dev, QA). Its trick is **hyper-detailed story files** the SM
  front-loads so the Dev never re-reads the PRD. Heavy, document-centric, gated
  QA. Good for large/enterprise specs.
- **GSD** — "Lean Orchestrator." Keep the main session at ~30% context, farm each
  phase to a fresh-context subagent, persist a few `.planning/*.md` memory files.
  Lightweight, ship-fast, beats "context rot."
- **Pacer** — turns a *ticket* into shipped, AC-traceable, behaviourally-verified
  code with a bounded appeal loop. A state-machine orchestrator spawns 6 fixed
  specialists; every gate is adversarial; failures get exactly one negotiation
  that an arbiter rules on.

## Where they genuinely differ

**1. What counts as "truth."** Spec Kit and BMAD treat the spec/PRD as truth and
check code against the documents. cwc, GSD, and Pacer treat observed behaviour as
truth. Pacer is the most rigid: the reviewer protocol reads the implementation
"to understand API surface only, not to confirm correctness," prior PASS verdicts
"are not binding," and "a diff that looks reasonable with no behavioral proof is
FAIL." Pacer also externalizes truth hardest — ACs come from Jira or a frozen MD
frontmatter, deliberately out of the model's hands.

**2. How verification is enforced.** Three strategies:
- *Hooks* (cwc): a PreToolUse gate blocks writing `test-results.json` until an
  evidence file was Read; the log truncates per write so each pass needs fresh
  proof. Elegant but bypassable.
- *Documents/human* (Spec Kit, BMAD): checklists, constitution "Phase -1" gates,
  human approval.
- *Independent adversarial agents* (Pacer): four reviewer-side agents
  (planreviewer, reviewer, eval, arbiter) that never saw the build, share a
  written `reviewer-protocol.md`, and must cite observable evidence per AC. Pacer
  is the only one with two independent verification axes at once — a live
  behavioural review (curl/Playwright) AND adversarial tests written from the AC
  text rather than the implementation.

**3. Bounded vs. unbounded iteration.** Spec Kit runs the task list once — no
retry loop. cwc and GSD loop until a contract passes (soft, can churn). BMAD
stops after 3 failures on a task. Pacer is the only one with a formal hardcoded
budget AND a conflict-resolution protocol: 3 revisions, 1 appeal per failure, and
an arbiter that issues one of four typed verdicts (`PLAN_REVISION` /
`TEST_AMENDMENT` / `VERDICT_AMENDED` / `BLOCKED`), where only a true replan
consumes the budget. Nothing else here lets the builder *disagree* with the
reviewer and get a ruling.

**4. Roles.** A spectrum: BMAD (10+ personas) → Pacer (6 fixed specialists) → cwc
(2) → GSD (anonymous functional subagents) → Spec Kit (1 agent driving commands).
Pacer's middle ground is deliberate: enough separation to keep the reviewer
adversarial and route models by cost (opus for plan/arbiter, sonnet for
execute/review/eval), without BMAD's ceremony.

**5. Human-in-the-loop.** Spec Kit and BMAD gate on a human at every phase. Pacer,
cwc, and GSD are built to run unattended and report artifacts after. Pacer makes
the human gate optional (`review_plan:true`) and replaces continuous human review
with the arbiter + kill-switch (`AGENT_STOP`).

**6. State persistence.** Everyone puts state on disk to survive compaction — but
Pacer and cwc go furthest in making the orchestrator hold no state: Pacer derives
the next action purely from `ls` + frontmatter parsing of the run directory, so
it's restartable from the filesystem alone.

## Pacer's distinctive niche

What Pacer combines that none of the other four do:

1. **Behavioural verification is the primary gate, not optional.** cwc encourages
   it; Spec Kit/BMAD never run the app. Pacer's reviewer must hit the running app
   with real creds and screenshots.
2. **Tests written from the AC, not the implementation** — structurally
   adversarial. BMAD's QA writes tests but it built the code; Spec Kit only
   *orders* TDD tasks and never runs them.
3. **A typed negotiation/arbiter protocol** — a real appeals court for
   builder-vs-reviewer disputes with budget accounting.
4. **A credential safety contract** (`review-user-guide.md`, allowlist-only,
   gitignored, refusals logged) — a consequence of being the only harness that
   actually runs the app with auth.
5. **Ticket-native, stack-agnostic** — Jira/MD in, audit trail out, with a
   one-time `/pacer-init` instead of BMAD's persona apparatus.

## Pacer's costs / where others win

- **No spec-authoring depth.** Spec Kit's `/clarify` + constitution and BMAD's
  Analyst→PM→Architect chain are far richer at turning a fuzzy idea into a good
  spec. Pacer assumes a decent ticket already exists (`pacer-ticket-writer` is
  explicitly experimental). If your problem is "we don't know what to build,"
  Spec Kit/BMAD win.
- **Heavier per ticket** than GSD/cwc — running servers, Playwright, dual
  verification, opus planners cost tokens and setup. For pure greenfield
  throughput, GSD's lean loop is cheaper.
- **No multi-feature roadmap concept.** BMAD/GSD/Spec Kit model
  epics→stories→phases. Pacer batches independent tickets but has no native epic
  decomposition.
- **Honesty caveat shared with cwc:** Pacer's gates rest on agent cooperation +
  independent reviewers, not tamper-proof hooks. The backstop is the fresh-context
  adversarial reviewer, same as cwc's evaluator.

## When to reach for which

- **Fuzzy idea, need rigorous specs / enterprise traceability →** BMAD.
- **Want spec-first discipline with light tooling, human at each gate →** Spec Kit.
- **Ship greenfield fast, just beat context rot →** GSD.
- **Learning the verification philosophy / want minimal hooks →** cwc-long-running-agents.
- **You have tickets with ACs and want them shipped *and proven against the
  running app*, unattended, with an audit trail →** **Pacer.**

**In one sentence:** Spec Kit and BMAD make the agent *plan* better; cwc and GSD
make it *run* longer; Pacer makes it *prove the running software actually meets
the ticket* — and gives the loser of a build-vs-review dispute exactly one appeal
before a hard budget cuts it off.

---

# Rating: fit for a company-wide, fixed-harness SDLC accelerator

The goal here is specific and different from "raw capability": a **single, fixed,
version-controlled harness that every developer in the org uses to speed up the
SDLC** — predictable, auditable, governable. Under this goal, **adaptability is a
non-goal and arguably an anti-goal**: a harness that rewrites itself per task (the
dynamic-workflows model) trades away the standardization, reproducibility, and
one-time auditability an org standard exists to provide.

So this section deliberately does **not** reward "writes a bespoke harness on the
fly." It rewards determinism, enforced gates, cost predictability, SDLC
integration, persistent project knowledge, and central maintainability.

## Rubric and scores (org-weighted)

| Axis | **Pacer** | Dynamic WF | cwc | Spec Kit | BMAD | GSD |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| Standardization / determinism | **9** | 2 | 6 | 7 | 7 | 5 |
| Auditability / compliance | **9** | 6 | 6 | 8 | 7 | 6 |
| Enforced quality gates | **9** | 6 | 7 | 4 | 7 | 5 |
| Verification rigor (proves it works) | **9** | 7 | 7 | 3 | 6 | 5 |
| Cost predictability | **8** | 3 | 7 | 8 | 5 | 6 |
| SDLC / ticket integration (Jira, ACs) | **9** | 3 | 3 | 6 | 6 | 4 |
| Knowledge seeding (`init`) | **9** | 2 | 4 | 5 | 6 | 5 |
| Maintainability / central governance | **9** | 4 | 6 | 7 | 6 | 6 |
| Onboarding for all devs | 6 | 5 | 6 | 6 | 4 | 6 |
| **Overall fit for company-wide SDLC** | **8.6** | 3.9 | 5.8 | 6.0 | 6.0 | 5.3 |

## Ranked verdict

1. **Pacer — 8.6.** Best-fit by design. Its choices read like an enterprise
   requirements list: externalized truth (Jira/frozen ACs), a hard revision
   budget (predictable spend), fixed adversarial gates everyone passes through,
   `/pacer-init` seeding durable per-folder knowledge, and a single
   version-controlled definition you improve centrally. The "static" property that
   scored low on a capability/adaptivity rubric is exactly what you want here.
2. **Spec Kit — 6.0** / **BMAD — 6.0.** Both are opinionated *standard processes*,
   which suits an org. Spec Kit is well-audited and light to adopt but never
   verifies behaviour or runs tests. BMAD has real gates and rich artifacts but is
   heavy to roll out org-wide (10+ personas, sharding ceremony).
3. **cwc — 5.8.** The right verification philosophy, but it's a minimal teaching
   demo: one evaluator, no model routing, no ticket integration, no dispute
   protocol. A starting point, not a company standard.
4. **GSD — 5.3.** Great at beating context rot and shipping fast, but light on
   enforced verification and audit trail — "done" leans on a manual pass.
5. **Dynamic Workflows — 3.9.** Lowest *for this goal*, precisely because its
   headline strength (a bespoke, regenerated-per-task harness) is the variance an
   SDLC standard is built to eliminate. It is the wrong tool to *be* the standard
   — but the right *engine* to run a standard on (see below).

## The two things worth borrowing from the dynamic runtime

Keeping a fixed harness does **not** mean ignoring the dynamic-workflow runtime.
Two of its properties survive the enterprise lens and are worth pulling in
*without* adopting adaptability:

1. **Background + resumable execution** — so a dev fires a ticket and keeps
   working instead of blocking their session.
2. **Bounded cross-ticket parallelism** — process independent tickets in parallel
   (safe, since they're independent), without the open-ended fan-out.

Both are "run the *fixed* harness on a better engine," not "make the harness
adaptive." The recommended endgame is Pacer's existing lifecycle — unchanged —
packaged to run in the background with bounded parallelism.

## Bottom line

For a fixed, company-wide harness to accelerate the SDLC, **Pacer is the
best-fit architecture in this set.** Its determinism, enforced adversarial
verification, externalized truth, predictable cost, persistent `init`-seeded
knowledge, and central maintainability are precisely the properties an
org-standard needs — and the one capability it "lacks," adaptability, is one you
explicitly do not want. The only upgrade worth making is execution (background,
resumable, bounded-parallel), not orchestration.
