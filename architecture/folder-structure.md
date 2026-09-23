# Folder Structure

## Overview

CommerceOS follows a **Feature-Based Architecture**.

The project is divided into two independent applications:

* **Backend** (NestJS)
* **Frontend** (Next.js)

Each application has its own responsibility and folder structure.

---

# Project Structure

```text
CommerceOS/
│
├── backend/
│
├── frontend/
│
├── docs/
│   ├── analysis/
│   ├── architecture/
│   ├── database/
│   └── api/
│
├── .gitignore
├── LICENSE
└── README.md
```

---

# Backend Structure

```text
backend/
│
├── prisma/
│   ├── migrations/
│   ├── schema.prisma
│   └── seed.ts
│
├── src/
│   │
│   ├── common/
│   │   ├── decorators/
│   │   ├── exceptions/
│   │   ├── filters/
│   │   ├── guards/
│   │   ├── interceptors/
│   │   ├── middleware/
│   │   ├── pipes/
│   │   ├── serializers/
│   │   └── transformers/
│   │
│   ├── config/
│   │   ├── app/
│   │   ├── auth/
│   │   ├── cloudinary/
│   │   ├── cors/
│   │   ├── database/
│   │   ├── env/
│   │   └── swagger/
│   │
│   ├── modules/
│   │   ├── auth/
│   │   ├── role/
│   │   ├── user/
│   │   ├── employee/
│   │   ├── settings/
│   │   ├── category/
│   │   ├── product/
│   │   ├── customer/
│   │   ├── order/
│   │   ├── report/
│   │   └── dashboard/
│   │
│   ├── shared/
│   │   ├── constants/
│   │   ├── enums/
│   │   ├── errors/
│   │   ├── helpers/
│   │   ├── interfaces/
│   │   ├── types/
│   │   ├── utils/
│   │   └── validators/
│   │
│   ├── app.module.ts
│   └── main.ts
│
├── test/
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── .env
├── .env.example
├── .gitignore
├── nest-cli.json
├── package.json
├── tsconfig.json
├── tsconfig.build.json
└── README.md
```

---

# Frontend Structure

```text
frontend/
│
├── public/
│   ├── fonts/
│   ├── icons/
│   ├── images/
│   └── favicon.ico
│
├── src/
│   │
│   ├── app/
│   │   ├── (auth)/
│   │   ├── (dashboard)/
│   │   ├── (store)/
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   ├── loading.tsx
│   │   ├── error.tsx
│   │   ├── not-found.tsx
│   │   └── page.tsx
│   │
│   ├── components/
│   │   ├── common/
│   │   ├── forms/
│   │   ├── layout/
│   │   ├── tables/
│   │   └── ui/
│   │
│   ├── features/
│   │   ├── auth/
│   │   ├── role/
│   │   ├── user/
│   │   ├── employee/
│   │   ├── settings/
│   │   ├── category/
│   │   ├── product/
│   │   ├── customer/
│   │   ├── order/
│   │   ├── report/
│   │   └── dashboard/
│   │
│   ├── hooks/
│   │
│   ├── lib/
│   │
│   ├── providers/
│   │
│   ├── store/
│   │   ├── api/
│   │   │   ├── endpoints/
│   │   │   ├── base-api.ts
│   │   │   └── tag-types.ts
│   │   │
│   │   ├── hooks/
│   │   ├── middleware/
│   │   ├── slices/
│   │   ├── index.ts
│   │   └── store.ts
│   │
│   ├── shared/
│   │   ├── constants/
│   │   ├── enums/
│   │   ├── interfaces/
│   │   ├── types/
│   │   ├── utils/
│   │   └── validators/
│   │
│   ├── styles/
│   │
│   └── middleware.ts
│
├── .env.local
├── .env.example
├── .gitignore
├── components.json
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── postcss.config.mjs
├── tsconfig.json
└── README.md
```

---

# Project Layers

| Layer               | Backend     | Frontend      |
| ------------------- | ----------- | ------------- |
| Routing             | Controllers | App Router    |
| Business Logic      | Services    | Features      |
| Validation          | DTO         | Zod           |
| Database            | Prisma      | RTK Query     |
| State Management    | —           | Redux Toolkit |
| Shared Code         | `shared/`   | `shared/`     |
| Reusable Components | `common/`   | `components/` |

---

# Folder Responsibilities

| Folder        | Purpose                               |
| ------------- | ------------------------------------- |
| `common/`     | Reusable backend infrastructure       |
| `config/`     | Application configuration             |
| `modules/`    | Business features                     |
| `shared/`     | Shared utilities, types and constants |
| `components/` | Reusable UI components                |
| `features/`   | Feature-specific frontend logic       |
| `store/`      | Redux Toolkit & RTK Query             |
| `docs/`       | Project documentation                 |

---

# Shared vs Common

| Aspect | `common/` | `shared/` |
| ------ | --------- | --------- |
| Purpose | Reusable NestJS framework components | Reusable project-wide resources |
| Depends on NestJS | ✅ Yes | ❌ No |
| Framework Specific | ✅ Yes | ❌ No |
| Business Logic | ❌ No | ❌ No |
| Used By | Multiple modules | Entire project |
| Can be reused outside NestJS | ❌ No | ✅ Yes |
| Contains | Decorators, Guards, Pipes, Filters, Interceptors, Middleware, Serializers, Transformers | Constants, Enums, Types, Interfaces, Helpers, Utils, Validators, Errors |
| Examples | `roles.guard.ts`, `validation.pipe.ts`, `response.interceptor.ts`, `current-user.decorator.ts` | `user-role.enum.ts`, `pagination.type.ts`, `generate-sku.ts`, `slugify.ts` |
| Rule | Contains reusable NestJS-specific infrastructure | Contains reusable framework-independent code |

# Architecture Principles

| Principle          | Description               |
| ------------------ | ------------------------- |
| Architecture       | Feature-Based             |
| Backend            | Modular NestJS            |
| Frontend           | Next.js App Router        |
| API                | REST API                  |
| ORM                | Prisma                    |
| Database           | PostgreSQL                |
| State Management   | Redux Toolkit + RTK Query |
| Styling            | Tailwind CSS + shadcn/ui  |
| Validation         | class-validator + Zod     |
| Authentication     | JWT + Refresh Token       |
| Authorization      | RBAC                      |
| Repository Pattern | ❌ Not Used                |
| Database Access    | Prisma Service            |
| Primary Key        | UUID                      |
| Documentation      | Markdown                  |

```