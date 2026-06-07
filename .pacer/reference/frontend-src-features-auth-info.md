<!--
REFERENCE — for /pacer-init's prompt only. Not read at runtime by agents.

Lesson: this is a canonical DEVIATION-tier info.md (feature with unique flow).
Pattern demonstrated:
  - features/ has ONE layer-tier info.md describing the standard feature template
  - features/auth/ gets its OWN info.md because auth deviates from the template:
      raw axios usage (not the global apiClient), typed error class with status preservation,
      role-tab UX that doesn't apply to other features, auth context lives outside the folder
  - Sections: Purpose / Structure (tree) / <Domain-specific> flow / <Domain-specific> behavior / Related-but-elsewhere notes
  - Does NOT re-state rules that the parent features/info.md already covers — only deviations + domain context
  - Carries provenance frontmatter (exemplar / derived_from / generated_at) like every generated info.md
  - Describes behavior in prose, not by freezing a code body — prose drifts far slower than a pasted snippet
  - A DEVIATION doc is intentionally prose-based: it documents one unique feature's flow, so it has no
    tiered "mined practices" Rules section like a LAYER doc — there are no repeating siblings to mine.
    That difference from the services reference is by design, not an omission.

When /pacer-init scans a target project, it should write per-feature info.md ONLY when a feature
deviates from the parent template. A vanilla CRUD feature (e.g., features/products/) following
the standard pattern needs nothing here. Default placement is one info.md at the layer parent.

Equivalent in other stacks:
  - Angular: feature module that deviates from the standard NgModule template
  - Django: app whose views/urls/models deviate from the standard pattern
  - Spring: package whose @Controller/@Service triplet deviates from the standard
-->

---
exemplar: src/features/auth/LoginForm.tsx
derived_from: [src/features/auth/LoginForm.tsx, src/features/auth/LoginError.ts]
generated_at: 2026-06-07
---

# features/auth/

## Purpose
Authentication feature: login page UI, auth mutation hook, typed error class, and auth context hook.

## Structure
```
features/auth/
├── info.md                — this file
├── LoginForm.tsx          — Role-tab login form (Customer / Employee / Admin tabs)
├── LoginError.ts          — Typed error class carrying HTTP status + server error code
└── hooks/
    ├── info.md            — hooks sub-folder docs (sub-deviation: raw axios)
    └── useLogin.ts        — TanStack Query mutation for POST /auth/login
```

## Login flow
1. `LoginForm` renders tabs, form (RHF + zod), and error `Alert`.
2. On submit, calls `useLogin().mutateAsync({ email, password })`.
3. `useLogin` uses a raw axios call (not apiClient) so the HTTP status is preserved.
4. On success: `useAuth().login(accessToken, user)` persists to localStorage, then navigate to `ROLE_HOME[user.role]`.
5. On error: `LoginError.status === 401` → server message; `429` → static copy; other → generic fallback.

## Role tab behaviour
- Tabs are UX-only: Customer (default), Employee, Admin.
- Active tab drives: demo hint copy, Sign-in button accent colour.
- Role is NOT sent to the backend — server determines role from the user record.

## Auth context
Global auth state lives in `src/hooks/useAuth.tsx` (not in this folder) so it is accessible app-wide.
