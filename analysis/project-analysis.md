# CommerceOS — Project Analysis

## Executive summary

CommerceOS is a modular, single-business-per-deployment ecommerce platform. It combines a customer-facing storefront, a staff-facing Admin application and a NestJS API. The API is the source of truth for catalog, identity, inventory, checkout, orders, payments and operational workflows.

The workspace contains four Git submodules: backend, admin, storefront and docs. Each application has its own package manifest and release/deployment lifecycle.

## Product problem

Commerce businesses need more than a product listing and checkout page. They need connected workflows for catalog operations, inventory, customer management, order processing, payment reconciliation, communication and staff access control.

CommerceOS brings these workflows together while keeping customer experience, internal operations and business rules in separate applications.

## Product goals

1. Provide a responsive customer journey from discovery to order tracking.
2. Give staff one dashboard for daily commerce operations.
3. Keep inventory and money-changing operations controlled by backend rules.
4. Support extensible integrations through provider-neutral contracts.
5. Preserve auditability, authorization and predictable data ownership.
6. Maintain a feature-oriented codebase that can be extended incrementally.

## Users and actors

- **Customers:** browse, search, register, manage a cart, checkout and view their own orders.
- **Store operators:** manage products, orders, customers, stock, purchasing and store settings.
- **Administrators:** manage staff, permissions, configuration and operational oversight.
- **External providers:** payment, media, email and messaging services integrated through backend adapters.

Staff roles in the data model are SUPER_ADMIN, ADMIN, MANAGER and EMPLOYEE. Effective access is determined by database-backed permission grants and backend guards, not UI navigation alone.

## System boundaries

| Component | Owns |
|---|---|
| Storefront | Public shopping UX, customer-facing pages and account UI |
| Admin | Staff workflows, reporting, catalog and operational controls |
| Backend | Authentication, authorization, business rules, REST API and integration orchestration |
| PostgreSQL | Durable relational data and transactional state |
| Redis | Queue infrastructure and shared throttling counters |
| Cloudinary | Product and configured media assets |
| Payment gateway | Hosted payment, webhook events and balance data |

## Business and deployment model

- One deployed CommerceOS instance represents one store/business.
- Store data is persisted in that deployment's database.
- The current architecture is not a shared-database multi-tenant SaaS design.
- Multi-branch, multi-warehouse and tenant isolation are future product decisions, not current guarantees.

## Core domains

Catalog, customers, identity/access, carts, wishlists, checkout, orders, payments/refunds, inventory/reservations, purchasing, suppliers, returns, discounts, shipping, banners, announcements, analytics, messaging, notifications, documents, AI and system settings.

## Quality attributes

- **Security:** separate staff/customer identities, permission guards, validated inputs, protected provider credentials and private document storage.
- **Consistency:** transactional stock and checkout operations, idempotent payment event handling and immutable order snapshots.
- **Maintainability:** NestJS feature modules, application contracts, infrastructure adapters and feature-first frontend organization.
- **Performance:** server rendering for public storefront content, query caching, Redis-backed background processing and bounded list APIs.
- **Observability:** activity logs, message delivery records, backend logging and operational status views.

## Current implementation position

Feature presence must not be confused with end-to-end production readiness.

| Area | Current position |
|---|---|
| Catalog and Admin operations | Broad implementation across products, variants, categories, brands, customers and staff workflows |
| Checkout | Dedicated lifecycle with Stripe hosted sessions, webhook settlement, reservations and reconciliation; database-backed acceptance checks remain a release gate |
| Payments | Provider-neutral application boundary; Stripe is the implemented hosted-checkout, automatic refund and balance adapter |
| Other online gateways | Not operational merely because provider enum/configuration names exist |
| Inventory | Variant-level stock adjustment and checkout reservation; purchasing receipt is blocked by product-level purchase-item mapping |
| Discounts | Coupon management plus checkout eligibility and atomic usage reservation/consumption/release; verify migrations and database-backed limits |
| Messaging | Email, system notifications and WhatsApp strategy; live delivery depends on provider credentials, webhook and template configuration |
| Storefront | Customer discovery, shopping, account, order, return, tracking and AI-assistant feature areas exist; confirm current build and route-level completion before release claims |
| Security and tests | Guard coverage and focused tests have evolved; full role-by-role and production-like integration verification remains necessary |

See the workspace root [development roadmap](../../ROADMAP_NEXT.md) and [architecture audit](../../PROJECT_ARCHITECTURE.md) for task-level status.

## Success measures

- Customers complete the shopping journey without inconsistent order or payment state.
- Staff perform authorized operational tasks with auditable outcomes.
- Stock cannot be oversold through concurrent checkout or manual updates.
- Payment events can be retried without duplicate orders or payments.
- Critical flows have automated tests and repeatable database-backed smoke checks.
- Each deployable application can be built and released independently.

## Out of scope unless approved

Shared-database multi-tenancy, POS, native mobile apps, multi-warehouse inventory and integrations without implemented adapters.
