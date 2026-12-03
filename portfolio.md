# CommerceOS — Portfolio Case Study

<sub>Full-stack ecommerce platform · Product engineering · Modular architecture</sub>

![CommerceOS storefront homepage](screenshots/storefront/homepage.png)

## Overview

CommerceOS is an end-to-end ecommerce platform designed to connect the customer shopping experience with the operational tools a store team needs to run its business.

It is delivered as three independent applications: a customer storefront, a staff Admin dashboard and a NestJS backend API. The backend owns the commerce lifecycle and provides a shared source of truth for both frontends.

**Project type:** Full-stack web application  
**Architecture:** Multi-application, modular backend  
**Business model:** One business per deployment  
**Primary fit:** Product-based retail and ecommerce operations

## Product experience

### Customer storefront

The storefront focuses on product discovery and customer self-service: browsing, categories, product details, cart, account access and order tracking.

| Product catalogue | Product detail | Cart |
|---|---|---|
| ![Catalogue](screenshots/storefront/products.png) | ![Product detail](screenshots/storefront/product-detail.png) | ![Cart](screenshots/storefront/cart.png) |

### Operations dashboard

The Admin application gives staff a central workspace for managing products, orders, payments, customers, stock, suppliers, purchasing, communication and system configuration.

| Dashboard | Orders | Product management |
|---|---|---|
| ![Admin dashboard](screenshots/admin/dashboard.png) | ![Orders](screenshots/admin/orders.png) | ![Products](screenshots/admin/products.png) |

## Selected engineering work

### Transaction-safe checkout

Online checkout attempts are modeled separately from final orders. The platform reserves inventory and coupon usage, creates a hosted payment session, verifies provider webhooks and settles successful payment into an order using an idempotent transaction. COD follows its own immediate-order path.

### Payment architecture

Payment orchestration uses provider-neutral contracts. The Stripe SDK is isolated in an infrastructure adapter. Refund settlement is linked to the original payment; an order is not cancelled and stock is not restored until all captured payments are fully refunded.

### Inventory control

Variant stock is managed through dedicated stock operations. Checkout reservations hold inventory during payment attempts and are consumed or released through the checkout lifecycle. Product editing is not allowed to silently change stock.

### Staff access and auditability

Staff and customer identities are separate. Backend permission guards protect staff operations. Activity logging attributes important mutations to the acting staff user.

### Extensible platform services

The backend includes Cloudinary media handling, Redis/BullMQ messaging infrastructure, email and WhatsApp strategies, AI provider strategies with request throttling, analytics and private PDF generation using Handlebars and Puppeteer.

## Technology

| Area | Stack |
|---|---|
| Backend | NestJS 11, TypeScript, Prisma 7, PostgreSQL |
| Admin | Next.js 16, React 19, Redux Toolkit, RTK Query |
| Storefront | Next.js 16, React 19, TanStack Query, Zustand |
| UI | Tailwind CSS 4, shadcn/ui |
| Infrastructure | Docker Compose, Redis 7, BullMQ |
| Integrations | Cloudinary, Stripe, Nodemailer, Puppeteer |

## Architecture at a glance

~~~mermaid
flowchart TB
  Store[Customer Storefront] --> API[NestJS API]
  Dashboard[Admin Dashboard] --> API
  API --> Postgres[(PostgreSQL)]
  API --> Redis[(Redis / BullMQ)]
  API --> Media[Cloudinary]
  API --> Gateway[Stripe adapter]
  API --> Mail[Email transport]
~~~

## Current maturity and honest limitations

CommerceOS is an actively developed product, not a claim that every planned capability is production complete.

- Stripe is the implemented hosted-checkout adapter; bKash, Nagad, Rocket and SSLCommerz are not currently supported as complete hosted-checkout integrations.
- Purchase receiving needs a product-variant mapping design before it can safely increase stock.
- Database migrations, permission seed state and DB-backed checkout acceptance tests must be verified per environment.
- Feature-level build/test status can change; consult the current roadmap and run checks before release claims.

## Links

- [Live storefront](https://commerceos-storefront.vercel.app/)
- [Live Admin](https://commerceos-admins.vercel.app/)
- [Admin repository](https://github.com/Tarikul3639/commerceos-admin)
- [Backend repository](https://github.com/Tarikul3639/commerceos-backend)
- [Storefront repository](https://github.com/Tarikul3639/commerceos-storefront)
- [Documentation repository](https://github.com/Tarikul3639/commerceos-docs)
- [Technical documentation](README.md)

## Project credits

See [CREDITS.md](CREDITS.md) for technology and third-party acknowledgements. See [LICENSE.md](LICENSE.md) for current usage and redistribution status.
