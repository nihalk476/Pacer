<!--
REFERENCE — for /pacer-init's prompt only. Not read at runtime by agents.

Lesson: this is a canonical LAYER-tier info.md.
Pattern demonstrated:
  - Folder contains repeating sibling files of one shape (*.service.ts) following a 5-file pattern
  - ONE info.md sits at the layer; no info.md inside any sibling
  - Provenance frontmatter (exemplar / derived_from / generated_at) — a light pointer, not a
    versioning system; `exemplar: none` would mean a prescriptive (greenfield) doc
  - Sections: Purpose / When to add a file here / Naming convention / Pattern (POINTER to a live
    exemplar + a GENERIC skeleton, NOT a full pasted file) / Rules (mined practices, tiered) /
    Error codes convention / Related folders
  - The Rules section is PRACTICES MINED ACROSS ALL SIBLINGS, each tagged by a qualitative tier
    ([universal] / [common] / [occasional]) — NOT a literal fraction (fractions miscount and their
    denominator rots as files are added). An aggregate fact ("every service uses a transaction") is
    durable context; the tier says how strong a default it is. Precedence: live code always wins over
    a mined rule — the rule guides new code and flags drift, it never overrides current code.
    Mine the whole folder; don't document one file.
  - The Pattern section does NOT freeze a whole file. It shows a GENERIC skeleton with placeholder
    names (`<Resource>`) and names the live `exemplar`. A generic skeleton + mined practices is
    timeless by construction; pasting a real file is the #1 cause of info.md drift.

When /pacer-init scans a new project and finds a similar repeating-sibling shape (e.g.,
Python *.py service classes, Java *Service.java, Go service.go files), it should write the
equivalent layer-tier info.md in the TARGET stack's syntax, preserving these section names,
the provenance frontmatter, and the MUST-language style. The CONTENT (AppError, Sequelize)
changes per stack; the SHAPE stays.
-->

---
exemplar: src/services/user.service.ts
derived_from: [src/services/user.service.ts, src/services/product.service.ts]
generated_at: 2026-06-07
---

# services/

> **Live exemplar:** [`src/services/user.service.ts`](../services/user.service.ts) — a representative service (CRUD + paginated list + business-rule guards). Read it for the current shape; this doc deliberately does NOT enumerate its methods, because that list would rot.
>
> _The skeleton below is illustrative and generic. If it disagrees with the live exemplar or sibling `*.service.ts` files, **the live code wins** — follow the live code and flag the drift._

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

## Rules (practices mined across the folder)
Tier = how widely it holds: `[universal]` every sibling · `[common]` most · `[occasional]` some. Tiers are strong defaults, not vetoes — if the live code diverges, the live code wins.
- `[universal]` MUST throw `new AppError(code, message, statusCode)` — never return error responses
- `[universal]` MUST wrap multi-table writes in a transaction (`sequelize.transaction`)
- `[universal]` methods are `static` on the exported class
- `[universal]` one responsibility per method; keep them small
- `[common]` DTO interfaces (`CreateXxxDto`, `UpdateXxxDto`) defined in the same file (a few resources keep them in a separate `*.types.ts`)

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
