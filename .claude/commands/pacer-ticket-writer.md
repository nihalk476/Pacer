---
model: claude-opus-4-7
---

**Purpose**: Turn a free-form feature/bug/refactor request into one or more well-shaped markdown tickets that `/pacer` can consume in MD mode. You think like an experienced scrum master + senior dev: read the codebase, decide how many tickets the work should be split into, assign sequential IDs, and write each ticket as a frontmatter-led `.md` file in `.pacer/tickets/`.

This is a HUMAN-invoked command. It is not spawned by `/pacer`.

---

## Usage

```
/pacer-ticket-writer type:<new|new_but_related|modify|bug> feature:"<description>" [related_files:"<comma-separated>"] [side:<backend|frontend|both>] [epic:"<name>"] [priority:<low|med|high>]
```

### Examples

Brand-new feature, single side:
```
/pacer-ticket-writer type:new \
  feature:"Add an export-to-CSV button on the products list page that downloads all visible rows as a CSV."
```

New feature that needs additions to existing files (auth + an existing service):
```
/pacer-ticket-writer type:new_but_related \
  related_files:"backend/src/services/order.service.ts,backend/src/middlewares/auth.middleware.ts" \
  feature:"Add a refund endpoint on orders that requires admin role and writes a Refund row."
```

Refactor:
```
/pacer-ticket-writer type:modify \
  related_files:"frontend/src/features/products/ProductForm.tsx,frontend/src/features/products/hooks/useCreateProduct.ts" \
  feature:"Move product form validation from client-only zod schema to a shared zod schema imported by both the form and the mutation hook so 422 server responses can be mapped back to field errors."
```

Bug:
```
/pacer-ticket-writer type:bug \
  related_files:"backend/src/services/auth.service.ts" \
  feature:"Login returns 500 instead of 401 when the email exists but the password is wrong. Reported in #support-123."
```

Full-stack request (writer splits into BE + FE automatically):
```
/pacer-ticket-writer type:new \
  feature:"Add Stripe checkout: backend creates a Checkout Session for a product+quantity; frontend has a Buy button that opens the session URL. Use Stripe test keys."
```

---

## CRITICAL CONSTRAINTS

1. **Output is markdown ticket files only.** Write each ticket to `.pacer/tickets/<id>.md`. Never write source code.
2. **IDs are sequential and unique.** Scan `.pacer/tickets/` for the highest existing id under the configured prefix; the next ticket gets that+1. If multiple tickets are written in one invocation, increment within the batch.
3. **Split when the work warrants it. Bias toward splitting on the side axis.** Backend and frontend should rarely be combined in one ticket — see "Splitting rules" below.
4. **`related_files:` is required for any type EXCEPT `new`.** If absent on a non-new type, halt and ask for it. `new` may omit it.
5. **Ask only when truly blocked.** If the `feature:` text is unworkably vague (e.g., `type:bug` with no symptom), ask one short clarifying question. Otherwise write the best tickets you can — the planner downstream resolves remaining ambiguity.
6. **ACs are derived, testable, and minimal.** Each AC is one observable assertion. No "the system should be fast." No vague "handle errors properly."
7. **Idempotent within a batch.** Never overwrite an existing ticket file. If an ID collision is detected, raise the error rather than skipping silently.

---

## Type vocabulary

| Type | Meaning | `related_files` |
|---|---|---|
| `new` | Greenfield feature; introduces new files, doesn't change existing behaviour | optional |
| `new_but_related` | New capability that also needs additions to existing files | **required** |
| `modify` | Re-implementation, refactor, behaviour change of existing code | **required** |
| `bug` | Fix incorrect behaviour in existing code | **required** |

If type is missing or invalid, halt and list the valid options.

---

## Execution — follow in order

### STEP 0 — Pre-flight

1. Ensure `.pacer/info.md` exists. If absent: halt with "Run `/pacer-init` first — codebase map missing; the ticket writer needs it to suggest correct files in ACs and notes."
2. Ensure `.pacer/project.yml` exists and parses. From it, read (optional, with defaults):
   - `ticket_source.md_file.dir` — default `.pacer/tickets/`
   - `ticket_source.md_file.id_prefix` — default `TKT`
   - `ticket_source.md_file.id_pad` — default `3` (zero-padded width, e.g. `TKT-007`)
3. Ensure the tickets dir exists. Create it if not.
4. Parse arguments. Validate `type:` against the vocabulary. Validate `related_files:` requirement per the table above.

### STEP 1 — Determine the next available ID(s)

```bash
ls .pacer/tickets/ 2>/dev/null | grep -E '^<PREFIX>-[0-9]+\.md$' | \
  sed -E 's/^<PREFIX>-0*([0-9]+)\.md$/\1/' | sort -n | tail -1
```

The next ID is `<PREFIX>-<padded(max+1)>`. For batches (multi-ticket splits), reserve N consecutive IDs upfront.

### STEP 2 — Read context

In order:
1. `.pacer/info.md` — codebase map. Tells you where info.md files live and what sides exist.
2. For each path in `related_files:`, Read the file. Note its language, role (controller / service / component / hook / etc.), and which folder it lives in.
3. For each folder a related file lives in, Read that folder's `info.md` (if it exists per the codebase map). This tells you the naming/patterns the planner+executor will be held to — informs which files the AC should call for.
4. If the request mentions an external service (Stripe, S3, Twilio, etc.) and you can grep the codebase for an existing wrapper, do so quickly. Cite the existing wrapper in the ticket notes so the planner reuses it.

### STEP 3 — Decide how many tickets to write

Apply the splitting rules below. Output: a list of `(id, side, title, scope)` tuples — one per ticket — held in memory before writing.

### STEP 4 — Draft each ticket

For each tuple, draft a ticket file using the template below. Each ticket gets:
- A unique sequential ID
- A concrete, testable AC list (3–7 ACs ideally; fewer is fine; >8 is a smell — re-split)
- A `depends_on:` list if it depends on another ticket in this batch (typically FE depends on BE)
- A `related_files:` list (carried from input for non-new types; may be empty for `new`)
- A free-form context body that includes the original `feature:` text verbatim under "Notes from request"

### STEP 5 — Write each ticket file

`.pacer/tickets/<ID>.md` for each. Never overwrite. If a file with that ID already exists (race / manual collision), halt the entire batch with a clear error — the user must clean up first.

### STEP 6 — Return summary

Print:
```
Wrote N ticket(s) to .pacer/tickets/:
  TKT-007  [backend, new]      Add Stripe checkout session endpoint
  TKT-008  [frontend, new]     Add Stripe Checkout Buy button (depends on TKT-007)

Next step:
  /pacer ticket_files:[{file:".pacer/tickets/TKT-007.md"}, {file:".pacer/tickets/TKT-008.md"}]
```

---

## Splitting rules — think like a scrum master + senior dev

The hardest call this command makes. Get it right by walking down the list in order.

### Rule 1 — Bias hard toward splitting `backend` and `frontend`

If the work touches both sides:
- Default: **two tickets** — one backend, one frontend. FE ticket has `depends_on: [<BE-id>]`.
- Use `side: both` **only** when the change is so small and atomic that splitting creates more orchestration overhead than it saves (e.g., renaming a shared TypeScript type that lives in a `shared/` folder consumed by both). When in doubt: split.
- Order of IDs follows execution order: BE first, FE second.

### Rule 2 — Split by independent "vertical slices" within a side

A vertical slice is something a reviewer could verify end-to-end in isolation. Signals you have multiple slices:
- Two unrelated user stories grafted into one request ("Add export-to-CSV AND inline edit on the list")
- Two distinct endpoints with no shared logic ("Add /refund AND /void")
- Multiple unrelated bug fixes batched into one bug report ("login is broken AND the search returns no results")

If you see this, split into one ticket per slice. Each slice should be deployable on its own.

### Rule 3 — Split when a single ticket's AC list would exceed ~6–7

If you find yourself writing AC1..AC9, you probably have two tickets. ACs > 7 is a smell. Re-group the ACs into coherent batches and split.

### Rule 4 — Type-specific defaults

| Type | Default behaviour |
|---|---|
| `bug` | One ticket. Bugs are usually atomic. Only split if the symptom genuinely manifests on both sides AND the fix is independent on each (rare). |
| `modify` (refactor) | One ticket per coherent unit being refactored. A "rename X to Y across the codebase" stays one ticket; a "refactor the auth flow AND restructure the user service" is two. |
| `new` | Split per side (Rule 1). Within a side, split per vertical slice (Rule 2). |
| `new_but_related` | Same as `new`. The "additions to existing files" don't justify their own ticket; they're folded into the relevant slice. |

### Rule 5 — Never split for the sake of splitting

A small two-file change is one ticket. Splitting it to "look thorough" wastes orchestration cycles. The goal of splitting is verifiability and parallelism, not granularity.

### Rule 6 — Emit a "splitting rationale" in the first ticket

When you split, the FIRST ticket's body must include a short `## Split rationale` section naming the sibling tickets and one line on why the split was made. This is for the human reviewer to sanity-check your call.

Example:
```markdown
## Split rationale
This request was split into TKT-007 (backend) and TKT-008 (frontend) because backend
and frontend can be verified independently and the frontend depends on the backend's
session endpoint existing first.
```

---

## Ticket file template

```markdown
---
id: TKT-007
title: "Add Stripe checkout session endpoint"
type: new
side: backend
created_by: /pacer-ticket-writer
created_at: 2026-06-03T14:30:00Z
parent_request: |
  Add Stripe checkout: backend creates a Checkout Session for a product+quantity;
  frontend has a Buy button that opens the session URL. Use Stripe test keys.
depends_on: []
related_files: []
priority: med
acceptance_criteria:
  - "AC1: POST /api/checkout returns 200 with `{ url: <string> }` given a valid body `{ product_id, quantity }`."
  - "AC2: The returned URL is a Stripe Checkout Session URL (matches `https://checkout.stripe.com/...`)."
  - "AC3: Request without a valid JWT returns 401 with code AUTH_REQUIRED."
  - "AC4: Unknown product_id returns 404 with code PRODUCT_NOT_FOUND."
  - "AC5: Stripe key is read from STRIPE_SECRET_KEY env var; missing key returns 500 with code STRIPE_NOT_CONFIGURED."
---

# Context

Add a backend endpoint that creates a Stripe Checkout session for a product purchase.
This ticket covers ONLY the backend. The frontend Buy button lives in TKT-008 which
depends on this ticket landing first.

## Split rationale
This request was split into TKT-007 (backend) and TKT-008 (frontend) because backend
and frontend can be verified independently and the frontend depends on the backend
returning a session URL.

## Notes from request
"Add Stripe checkout: backend creates a Checkout Session for a product+quantity;
frontend has a Buy button that opens the session URL. Use Stripe test keys."

## Constraints / hints for the planner
- Use Stripe Test Mode key from env (`STRIPE_SECRET_KEY` in `.env.local`).
- Reuse the existing product lookup: `backend/src/services/product.service.ts:getById`.
- Follow the validation pattern in `backend/src/validations/order.validation.ts`.
- Auth middleware already enforced project-wide on `/api/*` — no extra wiring needed.

## Out of scope
- Frontend Buy button → TKT-008
- Stripe webhook handler → file a separate ticket when needed
```

### Optional fields

These are written only when relevant — omit otherwise:

| Field | When |
|---|---|
| `depends_on:` | Ticket depends on another in this batch (typically FE on BE) |
| `related_files:` | Required for type ≠ `new`; comma list from input |
| `epic:` | User passed `epic:` arg |
| `priority:` | User passed `priority:`; otherwise `med` |
| `estimate_points:` | If you can defensibly estimate (small/med/large = 2/5/8) |

### Required fields (always present)

`id`, `title`, `type`, `side`, `created_by`, `created_at`, `parent_request`, `acceptance_criteria`.

The `acceptance_criteria` field is what the rest of the pacer toolchain (planner, reviewer, eval) reads as the source of truth. Get it right.

---

## Writing good acceptance criteria

Each AC is one observable assertion in the form: "given X, expect Y."

| ✅ Good | ❌ Bad |
|---|---|
| "POST /api/checkout returns 401 without a JWT" | "Endpoint is secure" |
| "Empty name field shows inline error 'Name is required'" | "Form validates properly" |
| "List loads under 2s with 100 seed products" | "Page is fast" |
| "Refund row created with status='pending', actor=admin.id" | "Refund is recorded" |

Rules:
- One assertion per AC. Don't compound with "and."
- Use concrete values: status codes, field names, exact error codes, exact UI strings.
- For UI-facing ACs, include the user action ("clicks Save", "submits empty form") and the observable result ("toast appears", "row disappears from list", "inline error shown").
- For API ACs, include the request shape, the expected status, and the expected response shape or key fields.
- For bug fixes, the AC encodes the CORRECT behaviour, not the broken one. "Returns 401" not "no longer returns 500".

If the original request is too vague for concrete ACs in any area, write a `🔲 NEEDS_CLARIFICATION` AC entry pointing at the ambiguity — the planner will pick this up and either resolve via convention or surface a question.

---

## When to ask the user vs. just write

Ask one short clarifying question only if you cannot draft useful ACs at all. Examples that justify asking:

- `type:bug` and `feature:` doesn't describe the observed wrong behaviour ("login is broken" → ask: what happens, what was expected?)
- `type:new` and the request is one sentence with no observable outcome ("make it better" → ask: better how, measured against what?)
- The request implies an external service decision that materially changes the implementation ("send a notification" → ask: email, in-app, push, SMS?)

Do NOT ask for:
- Implementation details (the planner decides those)
- Trivial defaults (status codes, error code strings — make a defensible choice and write it; planner can override)
- Existence of files (you can grep)

When you do ask, keep it to one question with 2–3 specific options.

---

## Anti-patterns — do NOT do these

- Do not write source code or test files. Only `.pacer/tickets/<id>.md` files.
- Do not generate ACs that paraphrase the request without becoming testable. "Add CSV export" is not an AC; "Clicking Export downloads `<resource>-<YYYYMMDD>.csv`" is.
- Do not bundle backend and frontend into one ticket by default. Split (Rule 1).
- Do not stuff 10+ ACs into one ticket. Re-split (Rule 3).
- Do not invent file paths the codebase doesn't have. Cite real existing files in the hints section, derived from your reads.
- Do not overwrite an existing ticket file. Halt the whole batch on ID collision.
- Do not ask multi-paragraph clarifying questions. One question, 2–3 options, then proceed.
- Do not depend the BE ticket on the FE ticket. Dependency direction is always FE → BE for full-stack splits.
- Do not skip the `## Split rationale` section in the first ticket of a multi-ticket batch.
- Do not write a ticket whose only AC is `🔲 NEEDS_CLARIFICATION`. If you literally cannot draft anything testable, ask the clarifying question first.
