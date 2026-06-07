<!--
REFERENCE — for /pacer-init's prompt only. Not read at runtime by agents.

Lesson: this is a canonical LAYER-tier info.md.
Pattern demonstrated:
  - Folder contains repeating sibling files of one shape (*.service.ts) following a 5-file pattern
  - ONE info.md sits at the layer; no info.md inside any sibling
  - Provenance frontmatter (exemplar / derived_from / generated_at) so drift is detectable on re-run
  - Sections: Purpose / When to add a file here / Naming convention / Pattern (POINTER to a live
    exemplar + a minimal skeleton, NOT a full pasted file) / Rules (MUST language) /
    Error codes convention / Related folders
  - The Rules section uses MUST-class language (the agents enforce these literally) — this is the
    DURABLE contract that survives code edits
  - The Pattern section does NOT freeze a whole file. It names the live `exemplar` and shows only the
    skeleton (signatures + the lines that carry a rule). The live exemplar is the runtime source of
    truth; on conflict, live code wins. Pasting a whole file is the #1 cause of info.md drift.

When /pacer-init scans a new project and finds a similar repeating-sibling shape (e.g.,
Python *.py service classes, Java *Service.java, Go service.go files), it should write the
equivalent layer-tier info.md in the TARGET stack's syntax, preserving these section names,
the provenance frontmatter, and the MUST-language style. The CONTENT (AppError, Sequelize)
changes per stack; the SHAPE stays.
-->

---
exemplar: src/services/user.service.ts
exemplar_rev: 9f2c1ab          # git SHA of the exemplar at generation; the robust drift key
derived_from: [src/services/user.service.ts, src/services/product.service.ts]
generated_at: 2026-06-07
doc_kind: descriptive          # documents existing code (vs prescriptive for greenfield)
---

# services/

> **Live exemplar:** [`src/services/user.service.ts`](../services/user.service.ts) — complete service showing DTO interfaces, paginated list with search, getById with 404, create with duplicate-email check + bcrypt hashing, update with email-conflict guard, and soft-safe destroy.
>
> _The skeleton below is illustrative and may drift. If it disagrees with the live exemplar or sibling `*.service.ts` files, **the live code wins** — follow the live code and flag the drift._

## Purpose
All business logic and database access. Services are the only layer that touches models. They validate business rules (e.g. "email must be unique"), orchestrate multi-step operations, and throw `AppError` when something goes wrong.

## When to add a file here
One file per resource (e.g. `product.service.ts`).

## Naming convention
`<resource>.service.ts` — exports a class with static methods.

## Pattern
Skeleton only — read the `exemplar` for a full, current implementation.

```typescript
// src/services/<resource>.service.ts
import { <Resource> } from '@/models/<resource>.model';
import { AppError, ErrorCodes } from '@/utils/errors.util';

export interface Create<Resource>Dto { /* ...fields... */ }

export class <Resource>Service {
  static async create(dto: Create<Resource>Dto): Promise<<Resource>> {
    // business-rule guard → throw new AppError(code, message, statusCode)
    // then persist
  }

  static async getById(id: string): Promise<<Resource>> {
    // not-found → throw new AppError(ErrorCodes.NOT_FOUND, '<Resource> not found', 404)
  }
}
```

## Rules
- Always throw `new AppError(code, message, statusCode)` — never return error responses
- Keep methods small and focused — one responsibility per method
- Use transactions for multi-table writes
- Define DTO interfaces (CreateXxxDto, UpdateXxxDto) in the same file

## Error codes convention
Add resource-specific codes to `utils/errors.util.ts` `ErrorCodes` object:
```typescript
PRODUCT_NOT_FOUND: 'PRODUCT_NOT_FOUND',
PRODUCT_ALREADY_EXISTS: 'PRODUCT_ALREADY_EXISTS',
```

## Related folders
- `models/` — Sequelize models used here
- `controllers/` — calls these methods
- `utils/errors.util.ts` — `AppError` + `ErrorCodes`
