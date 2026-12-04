# CommerceOS — Portfolio Case Study

<sub>Full-stack ecommerce platform · AI-assisted commerce · Operational automation</sub>

![CommerceOS storefront homepage](screenshots/storefront/homepage.png)

## Overview

CommerceOS is an end-to-end ecommerce platform that connects the customer shopping experience with the operational systems required to run a retail business. It is delivered as three coordinated applications: a customer storefront, a staff Admin dashboard and a modular NestJS backend API. PostgreSQL is the transactional source of truth.

**Project type:** Full-stack web application  
**Architecture:** Three applications with a modular API
**Business model:** One business per deployment  
**Primary fit:** Product-based retail and ecommerce operations
**My role:** Product design and full-stack engineering

## Product experience

### Customer storefront

The storefront supports product discovery, categories, product details and variants, search, cart, wishlist, checkout, customer accounts and order tracking. Customers can also use an AI assistant for conversational store/product help and supported customer-scoped tasks.

| Product catalogue | Product detail | Cart |
|---|---|---|
| ![Catalogue](screenshots/storefront/products.png) | ![Product detail](screenshots/storefront/product-detail.png) | ![Cart](screenshots/storefront/cart.png) |

### Staff operations dashboard

The Admin application centralizes catalog, orders, checkout, payments, customers, returns, inventory, reservations, purchasing, suppliers, staff access, analytics, documents and configuration. It also includes an AI assistant for permission-aware operational context and configurable AI access.

| Dashboard | Orders | Product management |
|---|---|---|
| ![Admin dashboard](screenshots/admin/dashboard.png) | ![Orders](screenshots/admin/orders.png) | ![Products](screenshots/admin/products.png) |

## Selected engineering work

### Transaction-aware checkout and payment lifecycle

Online checkout attempts are modeled separately from final orders. Inventory and coupon usage are reserved during the payment attempt. The Stripe hosted-checkout adapter is isolated behind provider-neutral payment contracts; verified webhook processing settles successful payment through idempotent transactions. COD/manual checkout follows a separate path. Coupon eligibility and usage limits are enforced through atomic usage reservations that are consumed on successful order creation or released when checkout is cancelled/expires. Stripe refunds are submitted through the payment adapter and asynchronous outcomes are reconciled; order cancellation and stock restoration follow full refund settlement.

### Inventory and stock operations

Variant stock is managed through dedicated stock operations rather than incidental product edits. Checkout reservations hold stock while payment is pending and are consumed or released through the checkout lifecycle. Low-stock and stock-depletion events feed the notification system.

### AI assistants in both customer and staff experiences

The storefront and Admin each provide an AI chat experience backed by a shared server-side AI module. Provider adapters support OpenAI, Google Gemini, Anthropic Claude and Meta's OpenAI-compatible Model API, with streamed responses. Provider-neutral AI orchestration lives in `backend/src/modules/ai`; concrete adapters live in `backend/src/infrastructure/ai/providers/`. A request-scoped tool registry exposes product/store discovery, customer-owned order/profile/cart operations and permission-gated staff dashboard context. Guest tools are read-only, customer tools are ownership-scoped and staff tools enforce backend permissions. Redis-backed throttling and scoped knowledge resolution add operational controls. This is a bounded assistant—not an unrestricted agent with arbitrary refund, order-status or stock mutation powers.

### Event-driven email and WhatsApp notifications

Commerce and account events can be routed to email, WhatsApp or staff-facing System notifications. Events include order lifecycle changes, payment outcomes, returns/refunds, account lifecycle, low-stock alerts, new orders and stock depletion. Email uses the configured SMTP transport and registered Handlebars templates. WhatsApp uses Meta WhatsApp Cloud API approved templates with explicit template-name, language and parameter mappings.

### Durable asynchronous message delivery

The Message database model acts as a durable outbox. Messages are validated and persisted before Redis/BullMQ dispatch. A poller enqueues due messages, workers dispatch through channel strategies, and MessageAttempt records provider references, attempt outcomes and errors. Transient errors use bounded exponential backoff. Persisted messages remain recoverable if Redis is temporarily unavailable. Provider acceptance should not be confused with confirmed recipient delivery.

### Staff access and auditability

Customer and staff identities are separate. Backend permission guards protect staff operations, and activity logging attributes important mutations to the acting staff user. AI tool access follows the same server-side authorization boundaries.

## Technology

| Area | Stack |
|---|---|
| Backend | NestJS 11, TypeScript, Prisma 7, PostgreSQL |
| Admin | Next.js 16, React 19, Redux Toolkit, RTK Query |
| Storefront | Next.js 16, React 19, TanStack Query, Zustand |
| UI | Tailwind CSS 4, shadcn/ui |
| Infrastructure | Docker Compose, Redis, BullMQ |
| AI | OpenAI, Google Gemini, Anthropic Claude, Meta provider adapters, Vercel AI SDK |
| Messaging | SMTP email, Meta WhatsApp Cloud API, Handlebars templates |
| Integrations | Cloudinary, Stripe, Puppeteer |

## Architecture at a glance

~~~mermaid
flowchart TB
  Store[Customer Storefront] --> API[NestJS API]
  Admin[Staff Admin] --> API
  Store --> AI[Shared AI module]
  Admin --> AI
  AI --> Providers[LLM provider adapters]
  API --> DB[(PostgreSQL)]
  API --> Redis[(Redis / BullMQ)]
  API --> Media[Cloudinary]
  API --> Stripe[Stripe adapter]
  API --> Events[Domain events]
  Events --> Messaging[Messaging outbox and workers]
  Messaging --> SMTP[SMTP email]
  Messaging --> WhatsApp[Meta WhatsApp Cloud API]
  Messaging --> System[Staff System notifications]
~~~

## Honest implementation boundaries

- Stripe is the implemented hosted-checkout adapter. bKash, Nagad, Rocket and SSLCommerz are not complete hosted-checkout integrations.
- WhatsApp delivery requires Meta Cloud API credentials and approved template configuration; it does not send arbitrary free-form messages.
- SMTP is the active wired email transport. A provider implementation existing in source does not by itself mean it is the active transport.
- System notifications are staff-facing; a customer in-app inbox is not currently supported.
- SMS and Telegram are not active delivery channels.
- AI capabilities are limited to registered tools and actor permissions; do not assume arbitrary administrative mutations.
- Feature-level build/test and deployment status can change; run current checks before making release-readiness claims.

## Links

- [Live storefront](https://commerceos-storefront.vercel.app/)
- [Live Admin](https://commerceos-admin-beryl.vercel.app/)
- [Admin repository](https://github.com/Tarikul3639/commerceos-admin)
- [Backend repository](https://github.com/Tarikul3639/commerceos-backend)
- [Storefront repository](https://github.com/Tarikul3639/commerceos-storefront)
- [Documentation repository](https://github.com/Tarikul3639/commerceos-docs)
- [Technical documentation](README.md)

See [CREDITS.md](CREDITS.md) for third-party acknowledgements and [LICENSE.md](LICENSE.md) for current usage terms.
