# Module Blueprint

## Overview

Every feature in CommerceOS follows the same structure.

This keeps the project consistent, scalable, and easy to maintain.

---

# Backend Module Blueprint

```text
module-name/
│
├── controllers/
│
├── services/
│
├── dto/
│   ├── requests/
│   └── responses/
│
├── constants/
│
├── types/
│
├── module-name.module.ts
│
└── index.ts
```

---

## Backend Responsibilities

| Folder/File             | Responsibility                         |
| ----------------------- | -------------------------------------- |
| `controllers/`          | Handle HTTP requests and responses     |
| `services/`             | Business logic and database operations |
| `dto/requests/`         | Request validation DTOs                |
| `dto/responses/`        | Response DTOs                          |
| `constants/`            | Module-specific constants              |
| `types/`                | Module-specific interfaces and types   |
| `module-name.module.ts` | NestJS module configuration            |
| `index.ts`              | Barrel exports                         |

---

## Backend Rules

| Rule                    | Standard       |
| ----------------------- | -------------- |
| Controller              | Thin           |
| Service                 | Business Logic |
| Database Access         | Prisma         |
| Repository Pattern      | ❌ Not Used     |
| Validation              | DTO            |
| Shared Code             | `shared/`      |
| Reusable Infrastructure | `common/`      |

---

# Frontend Module Blueprint

```text
module-name/
│
├── components/
│
├── hooks/
│
├── schemas/
│
├── constants/
│
├── types/
│
├── utils/
│
├── index.ts
│
└── README.md
```

---

## Frontend Responsibilities

| Folder        | Responsibility                     |
| ------------- | ---------------------------------- |
| `components/` | Feature UI components              |
| `hooks/`      | Feature-specific hooks             |
| `schemas/`    | Zod validation schemas             |
| `constants/`  | Feature constants                  |
| `types/`      | Feature interfaces and types       |
| `utils/`      | Feature helper functions           |
| `index.ts`    | Barrel exports                     |
| `README.md`   | Feature documentation *(Optional)* |

---

## Frontend Rules

| Rule           | Standard                |
| -------------- | ----------------------- |
| Business Logic | Feature                 |
| UI             | Components              |
| Validation     | Zod                     |
| API            | RTK Query (`store/api`) |
| Client State   | Redux Slice             |
| Server State   | RTK Query               |
| Shared Code    | `shared/`               |

---

# Example Backend Module

```text
product/
│
├── controllers/
│   └── product.controller.ts
│
├── services/
│   └── product.service.ts
│
├── dto/
│   ├── requests/
│   │   ├── create-product.dto.ts
│   │   └── update-product.dto.ts
│   │
│   └── responses/
│       └── product-response.dto.ts
│
├── constants/
│   └── product.constants.ts
│
├── types/
│   └── product.types.ts
│
├── product.module.ts
│
└── index.ts
```

---

# Example Frontend Module

```text
product/
│
├── components/
│   ├── product-card.tsx
│   ├── product-form.tsx
│   ├── product-table.tsx
│   └── delete-product-dialog.tsx
│
├── hooks/
│   └── use-product.ts
│
├── schemas/
│   ├── create-product.schema.ts
│   └── update-product.schema.ts
│
├── constants/
│   └── product.constants.ts
│
├── types/
│   └── product.types.ts
│
├── utils/
│   └── product.utils.ts
│
├── index.ts
│
└── README.md
```

---

# Module Principles

| Principle       | Description                             |
| --------------- | --------------------------------------- |
| One Module      | One Business Feature                    |
| High Cohesion   | Related code stays together             |
| Low Coupling    | Modules remain independent              |
| Reusability     | Shared code goes to `shared/`           |
| Consistency     | Every module follows the same structure |
| Scalability     | Easy to add new features                |
| Maintainability | Predictable project structure           |
