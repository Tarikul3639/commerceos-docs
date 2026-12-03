# Database Design

## Overview

CommerceOS uses PostgreSQL with Prisma 7. The Prisma schema is split into model files under backend/prisma/models; backend/prisma/schema.prisma configures the PostgreSQL datasource and generated client.

The database is the durable source of truth for commerce state. Money, stock, reservations, order snapshots and payment settlement are managed by backend use cases and transactions.

## Design conventions

| Concern | Convention |
|---|---|
| Primary keys | UUID strings |
| Model names | PascalCase |
| Application fields | camelCase |
| Database tables | Explicit snake_case mappings where defined |
| Money | Prisma Decimal; avoid floating-point arithmetic |
| Timestamps | createdAt / updatedAt where applicable |
| Schema evolution | Reviewed Prisma migrations |
| Soft deletion | deletedAt on selected entities |
| Referential integrity | Prisma relations and explicit delete policies |

## Domain model groups

| Domain | Principal models |
|---|---|
| Identity/access | User, RolePermission, UserRefreshToken, UserPasswordResetToken, UserEmailVerificationToken |
| Customers | Customer and customer-owned session/token records |
| Catalog | Category, Brand, Product, ProductImage, ProductOption, ProductVariant, SizeGuide |
| Shopping | Cart, CartItem, Wishlist, WishlistItem |
| Checkout | Checkout, WebhookEvent, StockReservation, StockReservationItem |
| Orders/returns | Order, OrderItem, OrderReturn, OrderReturnItem |
| Payments | Payment, PaymentGateway, PaymentGatewayBalanceSnapshot |
| Discounts | Discount, DiscountCustomer, DiscountUsage, ProductDiscount |
| Procurement | Supplier, Purchase, PurchaseItem, PurchaseReturn, PurchaseReturnItem |
| Operations/content | Banner, Announcement/settings, ActivityLog, Message, Notification, Document |

The exact model and field inventory is defined by the current Prisma schema, not this summary.

## Important relationships

- A staff User has role-based permission grants and may create or update operational records.
- A Customer owns carts, wishlists, checkouts and orders.
- A Category contains Products; a Product owns media, options and variants.
- An Order contains OrderItems, Payments, returns and generated Documents.
- A Checkout belongs to a Customer and reserves inventory; successful settlement may create one Order.
- A Payment belongs to an Order; refund Payment records can reference an original Payment.
- A Discount can be reserved against a Checkout and consumed by an Order.
- A Supplier has Purchases; a Purchase has PurchaseItems and PurchaseReturns.
- A StockReservation owns reservation items that refer to product variants.

## Transactional invariants

### Orders and checkout
- Online checkout does not create a final order before verified settlement.
- Successful verified payment settlement creates the order, order items and paid payment in one transaction.
- Checkout and webhook processing must be idempotent.
- COD uses its dedicated immediate order path.

### Inventory
- ProductVariant is the stock-tracking unit.
- Stock adjustments are performed through the Stock module, not product/variant CRUD.
- Reservations hold stock during checkout and are consumed or released by checkout lifecycle services.
- A reservation must not decrement stock twice.
- Order cancellation restores stock once and only after the refund workflow allows cancellation.

### Payments
- Use Decimal values and currency-aware comparisons.
- A refund is a separate Payment record linked to its original payment.
- Pending/failed refunds do not complete refund-and-cancel.
- Provider credentials are not stored in PaymentGateway settings JSON.

### Procurement constraint

PurchaseItem currently references Product rather than ProductVariant. Purchase receiving is therefore blocked from safely increasing variant-level stock. This is a known model/workflow gap, not an implemented stock receipt path.

## Migrations and seed data

- Migrations live in backend/prisma/migrations.
- Seed scripts live in backend/prisma/seed.
- Permission grants and baseline system records are operational dependencies.
- A migration file existing in the repository does not mean it has been applied to a database.
- Never apply, reset or modify a database without required approval and a verified backup/target.

## Indexes and constraints

The schema defines unique constraints for identifiers such as staff email, product SKU, barcode, order number, checkout session and provider event identity. Query indexes are added for common ownership, status, relation and time filters. Consult each model file for the authoritative constraint set.

## Data protection

Passwords and token values must never be stored or logged in plaintext. Customer data, payment references and generated documents are sensitive. Document downloads require ownership checks. Provider secrets belong in environment variables or a secret manager, not database JSON or frontend bundles.
