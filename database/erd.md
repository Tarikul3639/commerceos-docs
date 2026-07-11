# Entity Relationship Diagram (ERD)

## Overview

This document describes the relationships between the core database models used in CommerceOS.

---

# Entity Relationship Diagram

```text
                        ┌────────────────────┐
                        │ BusinessSettings   │
                        └────────────────────┘


                        ┌──────────────┐
                        │     Role     │
                        └──────┬───────┘
                               │
                          One → Many
                               │
                               ▼
                        ┌──────────────┐
                        │     User     │
                        └──────┬───────┘
                               │
                     One → One (Optional)
                               │
                               ▼
                        ┌──────────────┐
                        │   Employee   │
                        └──────────────┘


                        ┌──────────────┐
                        │   Category   │
                        └──────┬───────┘
                               │
                          One → Many
                               │
                               ▼
                        ┌──────────────┐
                        │   Product    │
                        └──┬─────┬─────┘
                           │     │
          One → Many       │     │ One → Many
                           │     ▼
                           │ ProductImage
                           │
                           ▼
                     StockMovement


Supplier
    │
    │ One → Many
    ▼
Purchase
    │
    │ One → Many
    ▼
PurchaseItem
    ▲
    │
    │ One → Many
    │
 Product


Customer
    │
    │ One → Many
    ▼
 Order
 ┌──┴───────────┐
 │              │
 ▼              ▼
Payment     OrderItem
                ▲
                │
                │ One → Many
                │
             Product
```

---

# Relationship Summary

| Parent   | Child         | Relationship           |
| -------- | ------------- | ---------------------- |
| Role     | User          | One → Many             |
| User     | Employee      | One → One *(Optional)* |
| Category | Product       | One → Many             |
| Product  | ProductImage  | One → Many             |
| Product  | StockMovement | One → Many             |
| Supplier | Purchase      | One → Many             |
| Purchase | PurchaseItem  | One → Many             |
| Product  | PurchaseItem  | One → Many             |
| Customer | Order         | One → Many             |
| Order    | OrderItem     | One → Many             |
| Product  | OrderItem     | One → Many             |
| Order    | Payment       | One → Many             |

---

# Entity Summary

| Entity           | Description            |
| ---------------- | ---------------------- |
| BusinessSettings | Business configuration |
| Role             | User roles             |
| User             | Authentication         |
| Employee         | Employee information   |
| Category         | Product categories     |
| Product          | Product information    |
| ProductImage     | Product images         |
| Customer         | Customer information   |
| Order            | Sales orders           |
| OrderItem        | Ordered products       |
| Payment          | Payment records        |
| Supplier         | Supplier information   |
| Purchase         | Product purchases      |
| PurchaseItem     | Purchased products     |
| StockMovement    | Inventory history      |
| Expense          | Business expenses      |
| AuditLog         | Activity logs          |
| Notification     | System notifications   |

---

# Cardinality

| Relationship            | Cardinality        |
| ----------------------- | ------------------ |
| Role → User             | 1 : N              |
| User → Employee         | 1 : 1 *(Optional)* |
| Category → Product      | 1 : N              |
| Product → ProductImage  | 1 : N              |
| Product → StockMovement | 1 : N              |
| Supplier → Purchase     | 1 : N              |
| Purchase → PurchaseItem | 1 : N              |
| Product → PurchaseItem  | 1 : N              |
| Customer → Order        | 1 : N              |
| Order → OrderItem       | 1 : N              |
| Product → OrderItem     | 1 : N              |
| Order → Payment         | 1 : N              |

---

# Future Relationships

```text
MultiBranch
      │
      ▼
Warehouse
      │
      ▼
StockTransfer


Order
      │
      ▼
Invoice


Notification
      │
      ▼
User
```
