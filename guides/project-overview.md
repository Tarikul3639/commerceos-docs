# CommerceOS — Project Overview

## Purpose

CommerceOS is a full-stack ecommerce and retail-operations platform delivered as three coordinated applications: a customer storefront, a staff Admin dashboard and a centralized NestJS API. The backend owns commerce rules, authorization, inventory, checkout, payments, messaging and persistence.

## Repository layout

```text
CommerceOS/
├── backend/          NestJS API, Prisma schema, migrations and seeds
├── admin/            Next.js staff dashboard
├── storefront/       Next.js customer storefront
├── docs/             Product, architecture, user and engineering documentation
├── product-assets/   Product media source assets
└── docker-compose.yml
```

## Technology stack

| Layer | Technologies |
|---|---|
| Backend | NestJS 11, TypeScript, Prisma 7, PostgreSQL |
| Admin | Next.js 16, React 19, Redux Toolkit, RTK Query, shadcn/ui |
| Storefront | Next.js 16, React 19, TanStack Query, Zustand |
| Validation | class-validator, class-transformer, Zod, React Hook Form |
| Media | Cloudinary |
| Background work | Redis, BullMQ |
| Payments | Provider-neutral strategy with implemented Stripe hosted-checkout adapter; COD/manual paths |
| AI | OpenAI, Google Gemini, Anthropic Claude and Meta provider adapters; Vercel AI SDK streaming |
| Messaging | SMTP email, Meta WhatsApp Cloud API, staff-facing System notifications |
| Documents | Puppeteer and Handlebars |
| Deployment | Docker Compose for local services; Vercel frontend deployments |

## Main application areas

### Storefront

Public discovery includes home, products, product details, categories, brands and search. Shopping includes cart and checkout. Customer features include authentication, profile, addresses, orders, returns, payment history, wishlist, notifications and account settings. A storefront AI assistant provides conversational product/store help and customer-scoped tools.

### Admin

Staff operations include dashboard and analytics, catalog management, orders, checkouts, customers, carts, returns, payment transactions, gateway balances, stock, stock reservations, purchases, suppliers, employees, permissions, activity logs, documents, notifications and system settings. The Admin includes an AI assistant and configuration for AI access, messaging channels and event routing.

### Backend

The modular NestJS API contains feature modules for authentication, catalog, customers, cart, orders, checkout, inventory, payments, returns, purchases, suppliers, analytics, dashboard, documents, messaging, AI and configuration.

## AI assistant

The storefront and Admin assistants share the backend AI module. Provider adapters support OpenAI, Gemini, Claude and Meta's OpenAI-compatible Model API. Responses stream through the Vercel AI SDK. Request-scoped tools expose product/store discovery, customer-owned profile/order/cart operations and permission-gated staff dashboard context. Guest access is read-only; customer data is ownership-scoped; staff access is permission-checked on the backend. Redis-backed throttling and scoped knowledge resolution provide additional controls. See [AI assistant architecture](../architecture/ai-assistant.md).

## Messaging and operational notifications

The messaging module routes lifecycle and commerce events to SMTP email, approved Meta WhatsApp templates and staff-facing System notifications. Configurable event routing covers orders, payment outcomes, returns/refunds, account lifecycle, low-stock alerts, new orders and stock depletion. Messages are persisted before Redis/BullMQ dispatch; attempts and retry outcomes are recorded. See [messaging architecture](../architecture/messaging-architecture.md).

## Local services

Docker Compose defines PostgreSQL, Redis, backend, Admin and storefront services. Common configured host ports are PostgreSQL 5433, Redis 6380, backend 5000, Admin 4000 and storefront 3000. Check the current Compose and environment files before relying on these defaults.

## Live applications

- Storefront: https://commerceos-storefront.vercel.app/
- Admin: https://commerceos-admin-beryl.vercel.app/

## Documentation map

Start with [the docs index](../README.md), then read the [user guide](user-guide.md), [architecture guide](architecture.md), [AI assistant architecture](../architecture/ai-assistant.md) and [messaging architecture](../architecture/messaging-architecture.md). API, database, deployment and analysis references are maintained in their respective directories.
