# API Design

## Overview

CommerceOS exposes a versioned REST API from the NestJS backend. Admin and Storefront consume the API. The backend is the authority for authentication, permissions, pricing, stock, checkout and order state.

## Base path

The bootstrap configures a global prefix and URI versioning. The current application configuration uses the route pattern:

~~~text
/api/v1
~~~

The host is environment-specific. Swagger is mounted at /api/docs when enabled. Use the generated Swagger document as the authoritative endpoint/DTO reference; this guide describes API conventions and domains, not an exhaustive endpoint list.

## API domains

| Domain | Purpose |
|---|---|
| Auth | Staff and customer registration/login/session/password flows |
| Users / Permissions | Staff accounts, roles and permission grants |
| Customers | Customer records and account operations |
| Catalog | Products, images, options, variants, categories, brands and public store reads |
| Size Guides | Product sizing reference data |
| Carts / Wishlists | Customer shopping state and authorized Admin read views |
| Checkouts | Customer checkout, shipping/coupon calculation and Stripe webhook settlement; Admin abandoned-checkout operations |
| Orders | Order lifecycle, details, cancellation and returns |
| Payments | Transactions, Stripe refund submission/reconciliation and gateway balance snapshots |
| Inventory / Reservations | Stock read/adjustment and held inventory |
| Purchases / Suppliers | Procurement and supplier records |
| Discounts | Product promotions and coupon management |
| Settings | Shipping and system configuration |
| Banners / Announcements | Storefront content |
| Messaging / Notifications | Email, WhatsApp strategy, message logs and notification inbox |
| Documents | Generated invoice, packing, receipt and return PDFs |
| Dashboard / Analytics | Operational metrics |
| AI | Public/customer/staff assistant, streaming chat and generation endpoints; tool access is actor/permission scoped |

## HTTP conventions

| Method | Typical use |
|---|---|
| GET | Read a resource or collection |
| POST | Create a resource or execute an action |
| PATCH | Partially update a resource or transition state |
| DELETE | Delete or soft-delete where defined |

Actual method, DTO and response are defined by the relevant controller. Do not infer endpoint availability from this table.

## Validation and errors

The global Nest validation pipe uses whitelist, transform and forbidNonWhitelisted. Unknown request fields are rejected. DTOs and configuration schemas are the source of truth for validation.

| Code | Meaning |
|---|---|
| 200 | Successful read/update/action |
| 201 | Resource created |
| 400 | Invalid request |
| 401 | Missing/invalid authentication |
| 403 | Authenticated but not authorized |
| 404 | Resource not found |
| 409 | State or uniqueness conflict |
| 422 | Domain validation, where explicitly used |
| 429 | Rate limit exceeded |
| 500 | Unexpected server error |
| 503 | Required dependency unavailable |

The exact response envelope is defined by backend interceptors, exception filters and response DTOs. Inspect the current implementation rather than relying on old generic examples.

## Authentication and authorization

- Staff and customer JWT authentication are separate.
- Protected staff endpoints use staff JWT guards and permission checks.
- Customer endpoints use customer identity and resource ownership checks.
- Public catalog reads and public order tracking are intentional public surfaces.
- Admin navigation visibility is not an authorization control.

Use the auth contract configured for the target environment. Never place access tokens, refresh tokens or provider credentials in URLs or public frontend environment variables.

## Pagination, filtering and sorting

List endpoints define their own query DTOs. Common patterns include page/limit, search, status filters, date ranges and sort options, but parameter names and defaults are endpoint-specific. Consult Swagger and the relevant DTO.

## Webhooks and idempotency

Payment webhook endpoints are inbound provider adapters. Stripe verifies signatures against the raw request body and normalizes events before checkout settlement and refund reconciliation. Checkout settlement and refund status transitions are idempotent; provider event identifiers and transaction constraints protect against duplicate processing. Webhook handlers must not accept client-supplied payment status as proof of settlement.

## API documentation and change control

1. Update request/response DTOs and Swagger decorators with code changes.
2. Verify authorization and ownership on each route.
3. Add tests for success, validation, forbidden access and duplicate/retry behavior.
4. Update this domain summary when a module or API boundary changes.
5. Use runtime Swagger for exact endpoint paths and schemas.
