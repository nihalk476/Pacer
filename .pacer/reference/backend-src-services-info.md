<!--
REFERENCE — for /pacer-init's prompt only. Not read at runtime by agents.

Lesson: this is a canonical LAYER-tier info.md.
Pattern demonstrated:
  - Folder contains repeating sibling files of one shape (*.service.ts) following a 5-file pattern
  - ONE info.md sits at the layer; no info.md inside any sibling
  - Sections: Purpose / When to add a file here / Naming convention / Pattern (full code example) /
    Rules (MUST language) / Error codes convention / Related folders
  - The Rules section uses MUST-class language (the agents enforce these literally)
  - The Pattern section contains a complete, real example — not pseudocode

When /pacer-init scans a new project and finds a similar repeating-sibling shape (e.g.,
Python *.py service classes, Java *Service.java, Go service.go files), it should write the
equivalent layer-tier info.md in the TARGET stack's syntax, preserving these section names
and MUST-language style. The CONTENT (AppError, Sequelize) changes per stack; the SHAPE stays.
-->

# services/

> **Full example:** [`user.service.txt`](user.service.txt) — complete service showing DTO interfaces, paginated list with search, getById with 404, create with duplicate-email check + bcrypt hashing, update with email-conflict guard, and soft-safe destroy.

## Purpose
All business logic and database access. Services are the only layer that touches models. They validate business rules (e.g. "email must be unique"), orchestrate multi-step operations, and throw `AppError` when something goes wrong.

## When to add a file here
One file per resource (e.g. `product.service.ts`).

## Naming convention
`<resource>.service.ts` — exports a class with static methods.

## Pattern

```typescript
// src/services/product.service.ts
import { Product } from '@/models/product.model';
import { AppError, ErrorCodes } from '@/utils/errors.util';

export interface CreateProductDto {
  name: string;
  price: number;
}

export class ProductService {
  static async create(dto: CreateProductDto): Promise<Product> {
    // Business rule: product names must be unique per organisation
    const existing = await Product.findOne({ where: { name: dto.name } });
    if (existing) {
      throw new AppError('PRODUCT_ALREADY_EXISTS', 'A product with this name already exists', 409);
    }

    return Product.create(dto);
  }

  static async getById(id: string): Promise<Product> {
    const product = await Product.findByPk(id);
    if (!product) {
      throw new AppError(ErrorCodes.NOT_FOUND, 'Product not found', 404);
    }
    return product;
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
