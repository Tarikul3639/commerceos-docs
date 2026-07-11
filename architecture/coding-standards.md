# Coding Standards

## Overview

These standards ensure consistency, readability, and maintainability across the CommerceOS codebase.

---

# Naming Convention

| Item            | Convention         | Example              |
| --------------- | ------------------ | -------------------- |
| Folder          | `kebab-case`       | `product-management` |
| File            | `kebab-case`       | `product-card.tsx`   |
| React Component | `PascalCase`       | `ProductCard`        |
| Class           | `PascalCase`       | `CreateProductDto`   |
| Interface       | `PascalCase`       | `Product`            |
| Type            | `PascalCase`       | `ApiResponse`        |
| Enum            | `PascalCase`       | `UserRole`           |
| Enum Value      | `UPPER_SNAKE_CASE` | `SUPER_ADMIN`        |
| Variable        | `camelCase`        | `productName`        |
| Function        | `camelCase`        | `createProduct()`    |
| Constant        | `UPPER_SNAKE_CASE` | `MAX_FILE_SIZE`      |

---

# TypeScript Standards

| Item            | Standard                                  |
| --------------- | ----------------------------------------- |
| DTO             | Class                                     |
| Object Contract | Interface                                 |
| Union Type      | Type                                      |
| Utility Type    | Type                                      |
| Prisma Models   | Prisma Generated Types                    |
| Validation      | Zod (Frontend), class-validator (Backend) |

---

# Backend Standards

| Item               | Standard            |
| ------------------ | ------------------- |
| Framework          | NestJS              |
| Database Access    | Prisma Service      |
| Repository Pattern | ❌ Not Used          |
| Controller         | HTTP Only           |
| Service            | Business Logic      |
| DTO                | Validation          |
| Authentication     | JWT + Refresh Token |
| Authorization      | RBAC                |

---

# Frontend Standards

| Item          | Standard             |
| ------------- | -------------------- |
| Framework     | Next.js (App Router) |
| Styling       | Tailwind CSS         |
| UI Components | shadcn/ui            |
| Forms         | React Hook Form      |
| Validation    | Zod                  |
| Server State  | RTK Query            |
| Client State  | Redux Toolkit        |

---

# Import Order

```text
1. Node Modules

2. Internal Absolute Imports (@/)

3. Relative Imports

4. Styles

5. Assets
```

---

# Folder Rules

| Rule            | Standard                                      |
| --------------- | --------------------------------------------- |
| One Module      | One Business Feature                          |
| One Component   | One Responsibility                            |
| Shared Code     | `shared/`                                     |
| Reusable UI     | `components/`                                 |
| Business Logic  | `services/` (Backend), `features/` (Frontend) |
| Configuration   | `config/`                                     |
| Database Schema | `prisma/`                                     |

---

# File Naming

| File       | Example                    |
| ---------- | -------------------------- |
| Controller | `product.controller.ts`    |
| Service    | `product.service.ts`       |
| DTO        | `create-product.dto.ts`    |
| Type       | `product.types.ts`         |
| Constant   | `product.constants.ts`     |
| Schema     | `create-product.schema.ts` |
| Hook       | `use-product.ts`           |
| Component  | `product-card.tsx`         |

---

# Git Branch Naming

| Type     | Example                     |
| -------- | --------------------------- |
| Feature  | `feature/product`           |
| Fix      | `fix/login`                 |
| Refactor | `refactor/auth`             |
| Docs     | `docs/folder-structure`     |
| Chore    | `chore/update-dependencies` |

---

# Commit Convention

| Type     | Example                           |
| -------- | --------------------------------- |
| feat     | `feat: add product module`        |
| fix      | `fix: resolve login issue`        |
| refactor | `refactor: simplify auth service` |
| docs     | `docs: update architecture`       |
| style    | `style: format product page`      |
| test     | `test: add auth tests`            |
| chore    | `chore: update dependencies`      |

---

# General Rules

| Rule                                           | Standard |
| ---------------------------------------------- | -------- |
| Keep functions small                           | ✅        |
| Avoid duplicate code                           | ✅        |
| Use meaningful names                           | ✅        |
| Keep controllers thin                          | ✅        |
| Keep pages thin                                | ✅        |
| Prefer reusable components                     | ✅        |
| Keep modules independent                       | ✅        |
| Never commit secrets                           | ✅        |
| Update documentation when architecture changes | ✅        |

---

# CommerceOS Principles

| Principle          | Description                                 |
| ------------------ | ------------------------------------------- |
| Simplicity         | Avoid unnecessary complexity                |
| Consistency        | Follow one standard everywhere              |
| Readability        | Code should explain itself                  |
| Reusability        | Reuse before rewriting                      |
| Maintainability    | Easy to modify and extend                   |
| Scalability        | Design for future growth                    |
| Performance        | Optimize only when necessary                |
| Security           | Never expose sensitive information          |
| Clean Architecture | Separate responsibilities clearly           |
| Production Ready   | Write code that can be deployed confidently |
