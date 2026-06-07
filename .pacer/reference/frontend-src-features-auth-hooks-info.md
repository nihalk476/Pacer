<!--
REFERENCE — for /pacer-init's prompt only. Not read at runtime by agents.

Lesson: this is a canonical SUB-DEVIATION info.md (a child of a deviation that ITSELF deviates further).
Pattern demonstrated:
  - features/auth/hooks/ would normally follow features/<x>/hooks/ standard (TanStack Query + apiClient)
  - useLogin uses RAW axios specifically because apiClient's interceptor strips HTTP status
  - This deviation is small enough that it fits in a tiny info.md (≤20 lines)
  - Sections: Purpose / Files (table) / Pattern (the one-sentence deviation, NOT a pasted hook body) / Anti-patterns
  - Even a tiny info.md carries provenance frontmatter so drift is detectable on re-run

When /pacer-init scans a target project, sub-deviation info.md should be written ONLY when a
sub-folder has a one-line "why this is different" reason. If the sub-folder follows the parent's
pattern, write nothing. If it deviates, capture the deviation tersely and explain WHY in one line.

Length matters: the smaller and more focused the deviation, the smaller this file should be.
A bloated sub-deviation info.md is a signal that the deviation is too broad — maybe the parent
template itself should change.
-->

---
exemplar: src/features/auth/hooks/useLogin.ts
exemplar_rev: a1b2c3d
derived_from: [src/features/auth/hooks/useLogin.ts]
generated_at: 2026-06-07
doc_kind: descriptive
---

# features/auth/hooks/

## Purpose
TanStack Query hooks for auth-related server operations.

## Files
| File | Purpose |
|------|---------|
| `useLogin.ts` | `useMutation` wrapping POST `/auth/login`. Returns `LoginResponseData` on success; throws `LoginError` on failure with HTTP status preserved. |

## Pattern
Hooks follow the same TanStack Query `useMutation` pattern used in `features/users/hooks/useUsers.ts`.
The login hook uses a raw `axios` call (not `apiClient`) to preserve the HTTP status code before the
`apiClient` response interceptor normalises errors — see Decision #2 in the plan.

## Anti-patterns
- Do NOT use `apiClient` in `useLogin` — the interceptor strips the status code.
- Do NOT catch errors in the hook and swallow them — throw `LoginError` so the UI can branch.
