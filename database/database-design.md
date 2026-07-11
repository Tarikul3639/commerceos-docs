# Database Design

## Overview

CommerceOS uses **PostgreSQL** with **Prisma ORM**.

The database is designed for a **production-ready, single-business deployment** with scalability for future expansion.

---

# Database Information

| Item              | Value          |
| ----------------- | -------------- |
| Database          | PostgreSQL     |
| ORM               | Prisma ORM     |
| Primary Key       | UUID           |
| Naming Convention | camelCase      |
| Model Naming      | PascalCase     |
| Migration         | Prisma Migrate |

---

# Database Architecture

```text
Database
│
├── BusinessSettings
├── Role
├── User
├── Employee
├── Category
├── Product
├── ProductImage
├── Customer
├── Order
├── OrderItem
├── Payment
├── Supplier
├── Purchase
├── PurchaseItem
├── StockMovement
├── Expense
├── AuditLog
├── Notification
└── Reports (Generated)
```

---

# Core Models

| Model            | Purpose                |
| ---------------- | ---------------------- |
| BusinessSettings | Business configuration |
| Role             | User roles             |
| User             | Authentication         |
| Employee         | Employee information   |
| Category         | Product categories     |
| Product          | Product management     |
| ProductImage     | Product images         |
| Customer         | Customer management    |
| Order            | Sales orders           |
| OrderItem        | Ordered products       |
| Payment          | Payment tracking       |
| Supplier         | Supplier management    |
| Purchase         | Purchase records       |
| PurchaseItem     | Purchased products     |
| StockMovement    | Inventory history      |
| Expense          | Business expenses      |
| AuditLog         | Activity tracking      |
| Notification     | System notifications   |
| Reports          | Generated reports      |

---

# Model Relationships

| Parent   | Child         | Relationship           |
| -------- | ------------- | ---------------------- |
| Role     | User          | One → Many             |
| User     | Employee      | One → One *(Optional)* |
| Category | Product       | One → Many             |
| Product  | ProductImage  | One → Many             |
| Customer | Order         | One → Many             |
| Order    | OrderItem     | One → Many             |
| Product  | OrderItem     | One → Many             |
| Order    | Payment       | One → Many             |
| Supplier | Purchase      | One → Many             |
| Purchase | PurchaseItem  | One → Many             |
| Product  | PurchaseItem  | One → Many             |
| Product  | StockMovement | One → Many             |
| User     | AuditLog      | One → Many             |

---

# Common Fields

| Field     | Type     |
| --------- | -------- |
| id        | UUID     |
| createdAt | DateTime |
| updatedAt | DateTime |

---

# Index Strategy

| Field      | Index       |
| ---------- | ----------- |
| id         | Primary Key |
| email      | Unique      |
| sku        | Unique      |
| barcode    | Unique      |
| roleId     | Index       |
| categoryId | Index       |
| customerId | Index       |
| supplierId | Index       |
| productId  | Index       |
| orderId    | Index       |
| purchaseId | Index       |
| createdAt  | Index       |

---

# Constraints

| Rule            | Description                  |
| --------------- | ---------------------------- |
| UUID            | Every table uses UUID        |
| Foreign Keys    | Prisma Relations             |
| Email           | Must be unique               |
| SKU             | Must be unique               |
| Barcode         | Must be unique *(Optional)*  |
| Password        | Store as Hash                |
| Duplicate Data  | Avoid duplication            |
| Nullable Fields | Keep minimum nullable fields |

---

# Transactions

```text
Purchase
      │
      ▼
Create Purchase
      │
      ▼
Create Purchase Items
      │
      ▼
Increase Product Stock
      │
      ▼
Create Stock Movement
      │
      ▼
Commit Transaction
```

```text
Create Order
      │
      ▼
Create Order Items
      │
      ▼
Create Payment
      │
      ▼
Decrease Product Stock
      │
      ▼
Create Stock Movement
      │
      ▼
Commit Transaction
```

---

# Database Rules

| Rule               | Status |
| ------------------ | ------ |
| UUID Primary Key   | ✅      |
| Prisma Relations   | ✅      |
| Transactions       | ✅      |
| Foreign Keys       | ✅      |
| Soft Delete        | ❌      |
| Repository Pattern | ❌      |
| Prisma Service     | ✅      |

---

# Development Priority

| Phase   | Models                                 |
| ------- | -------------------------------------- |
| Phase 1 | BusinessSettings, Role, User, Employee |
| Phase 2 | Category, Product, ProductImage        |
| Phase 3 | Customer, Order, OrderItem, Payment    |
| Phase 4 | Supplier, Purchase, PurchaseItem       |
| Phase 5 | StockMovement, Expense                 |
| Phase 6 | AuditLog, Notification, Reports        |

---

# Future Expansion

| Feature            | Status |
| ------------------ | ------ |
| Multi-Branch       | Future |
| Multi-Warehouse    | Future |
| Barcode Scanner    | Future |
| POS System         | Future |
| Online Store       | Future |
| Payment Gateway    | Future |
| Mobile Application | Future |
| Multi-Tenant SaaS  | Future |

---

# Design Principles

| Principle        | Description                    |
| ---------------- | ------------------------------ |
| Simplicity       | Keep models focused            |
| Normalization    | Avoid duplicate data           |
| Data Integrity   | Maintain proper relationships  |
| Scalability      | Support future growth          |
| Maintainability  | Keep models independent        |
| Performance      | Optimize with indexes          |
| Security         | Protect sensitive data         |
| Consistency      | Follow common conventions      |
| Production Ready | Design for real-world business |
