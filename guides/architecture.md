# CommerceOS — Architecture Guide

## System context

```mermaid
flowchart LR
  Customer[Customer Browser] --> Storefront[Next.js Storefront]
  Staff[Staff Browser] --> Admin[Next.js Admin]
  Storefront --> API[NestJS API]
  Admin --> API
  API --> DB[(PostgreSQL / Prisma)]
  API --> Redis[(Redis / BullMQ)]
  API --> Media[Cloudinary]
  API --> Payment[Stripe Adapter]
  API --> AI[AI provider adapters]
  API --> Messaging[SMTP / WhatsApp / System]
  API --> Documents[Puppeteer PDF generation]
```

## Responsibilities

- **Backend API:** business rules, identity, catalog, carts, checkout, orders, inventory, payments, documents and integrations.
- **Admin:** staff-facing operational UI.
- **Storefront:** customer-facing discovery, shopping, checkout and account UI.
- **PostgreSQL:** primary relational persistence through Prisma.
- **Redis/BullMQ:** asynchronous processing infrastructure.
- **Cloudinary:** media storage and delivery.
- **Stripe adapter:** provider-specific hosted checkout, verified webhook settlement, refund and balance integration.
- **AI module:** shared provider orchestration, streaming, registered tools and actor-aware authorization for Admin and Storefront.
- **Messaging:** durable outbox and Redis/BullMQ dispatch to SMTP email, Meta WhatsApp and staff-facing System notifications.
- **Documents:** private PDF generation using Puppeteer and Handlebars.

## Authentication and authorization

Staff and customer identities are separate. Staff APIs use staff JWT authentication and permission checks for protected operations. Private customer APIs use customer JWT authentication. Public product discovery and public order tracking are intentionally accessible without a customer session; inspect each controller for exact access rules.

## Checkout lifecycle

```mermaid
flowchart TD
  Start[Customer starts checkout] --> Method{Payment method}
  Method -->|COD| COD[Create order immediately]
  COD --> Done[Complete checkout]
  Method -->|Online| Checkout[Create checkout and reserve stock]
  Checkout --> Session[Create payment session]
  Session --> Webhook[Receive verified provider event]
  Webhook --> Result{Settlement}
  Result -->|Paid| Create[Create order, items and paid payment atomically]
  Result -->|Failed or expired| Release[Release reserved inventory]
```

Important invariants:
- Starting an online checkout does not itself create a final Order or Payment record.
- A verified, idempotent settlement creates the Order, OrderItems and PAID Payment atomically.
- COD creates the order immediately with the initial pending order status.
- Stock reservation lifecycle owns held inventory; consuming a reservation must not decrement stock twice.
- Checkout settlement is owned by the Checkouts module. Provider SDK and webhook signature verification stay in the gateway infrastructure adapter.

## Payments and refunds

Payment application contracts and orchestration are provider-neutral; Stripe-specific SDK work belongs in the infrastructure adapter. Refund-and-cancel flows must not mark an order cancelled or restore stock until all captured payments have fully settled their refunds. Failed or pending refunds do not complete cancellation. Do not describe other provider enum values as operational integrations unless their adapters are implemented and configured.

## Documents

The Documents module renders PDFs using Puppeteer and Handlebars from immutable order/payment snapshots. Document storage is private backend storage and should be persisted through the configured Docker volume. Customer downloads must be restricted to documents belonging to the authenticated customer/order.

## API prefix and documentation

The backend bootstrap configures the `/api` global prefix and URI versioning. Controller paths are therefore exposed under the configured version (commonly `/api/v1`). Swagger is available at `/api/docs` when enabled by the runtime configuration. Check the live backend configuration for exact deployed URLs.

## Deployment

Docker Compose defines PostgreSQL, Redis, Backend, Admin and Storefront services. Internal containers use Compose service networking; browser-facing API URLs and CORS origins must be configured for the deployment environment. Never put real environment secrets into documentation or commit them to source control.

## Related references

- [Checkout architecture at repository root](../../CHECKOUT_ARCHITECTURE.md)
- [Project architecture at repository root](../../PROJECT_ARCHITECTURE.md)
- Existing technical notes in `../architecture/` and `../database/`
