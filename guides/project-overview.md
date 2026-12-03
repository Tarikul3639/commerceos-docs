# CommerceOS — Project Overview

## Purpose

CommerceOS is an ecommerce platform composed of a customer storefront, staff Admin dashboard and a centralized backend API. The backend owns commerce rules, authentication, inventory, checkout, payments and persistence.

## Repository layout

```text
CommerceOS/
├── backend/          NestJS API, Prisma schema, migrations and seeds
├── admin/            Next.js staff dashboard
├── storefront/       Next.js customer storefront
├── docs/             Project, architecture, user and technical documentation
├── product-assets/   Product media source assets
└── docker-compose.yml
```

## Technology stack

| Layer | Technologies |
|---|---|
| Backend | NestJS 11, TypeScript, Prisma 7, PostgreSQL |
| Admin | Next.js 16, React 19, TypeScript, Redux Toolkit / RTK Query, shadcn/ui |
| Storefront | Next.js 16, React 19, TypeScript, TanStack Query, Zustand |
| Validation | class-validator / class-transformer; Zod and React Hook Form |
| Media | Cloudinary |
| Background work | Redis, BullMQ |
| Payments | Provider-neutral payment strategy with Stripe adapter |
| Documents | Puppeteer and Handlebars |
| Deployment | Docker Compose for local stack; Vercel deployments |

## Main application areas

### Storefront

Public discovery includes home, products, product detail, categories, brands and search. Shopping includes cart and checkout. Customer features include authentication, profile, addresses, orders, returns, payment history, wishlist, notifications and account settings. Support pages include About, Contact, FAQ, order tracking, privacy and terms.

### Admin

Staff operations include dashboard and analytics, catalog management, orders, checkouts, customers, carts, returns, payment transactions, gateway balances, stock, stock reservations, purchases, suppliers, employees, permissions, activity logs, documents, notifications and system settings.

### Backend

The NestJS API is organized into feature modules for authentication, catalog, customers, cart, orders, checkout, inventory, payments, returns, purchases, suppliers, analytics, dashboard, documents, messaging, AI and configuration.

## Local services

Docker Compose defines PostgreSQL, Redis, backend, Admin and storefront services. Common default host ports in the project configuration are PostgreSQL 5433, Redis 6380, backend 5000, Admin 4000 and storefront 3000. Check the current Compose and environment files before relying on these defaults.

## Live applications

- Storefront: https://commerceos-storefront.vercel.app/
- Admin: https://commerceos-admins.vercel.app/

## Documentation map

Start with [the docs index](../README.md), then read the [user guide](user-guide.md) and [architecture guide](architecture.md). Existing deeper technical references remain in the `api/`, `architecture/`, `database/` and `analysis/` directories.
