# CommerceOS Documentation

CommerceOS is a three-application commerce platform: customer storefront, staff operations dashboard and a centralized API. This documentation covers product workflows, implementation architecture, operational setup and engineering decisions.

![CommerceOS storefront](screenshots/storefront/homepage.png)

## Project

| Application | Responsibility | Technology |
|---|---|---|
| Storefront | Customer discovery, shopping, account and AI assistant experience | Next.js, React, TypeScript |
| Admin | Store operations, staff access, analytics, AI and messaging configuration | Next.js, React, TypeScript |
| Backend | Commerce rules, authorization, persistence, AI orchestration and integrations | NestJS, Prisma, PostgreSQL |

## Documentation

### Product and project
- [Project analysis](analysis/project-analysis.md) — purpose, scope, architecture and delivery model
- [Feature catalogue](analysis/feature-analysis.md) — capabilities and implementation status
- [Business analysis](analysis/business-analysis.md) — business model and operating workflows
- [User and access analysis](analysis/user-analysis.md) — actors, authentication and authorization
- [Portfolio case study](portfolio.md) — project presentation, screenshots and technical highlights

### Engineering
- [Technology stack](tech-stack.md)
- [Architecture guide](guides/architecture.md)
- [Project overview](guides/project-overview.md)
- [AI assistant architecture](architecture/ai-assistant.md)
- [Messaging architecture](architecture/messaging-architecture.md)
- [API design](api/api-design.md)
- [Database design](database/database-design.md)
- [Entity relationships](database/erd.md)
- [Folder structure](architecture/folder-structure.md)
- [Module blueprint](architecture/module-blueprint.md)
- [Payment strategy](architecture/payment-strategy.md)
- [Gateway balances](architecture/payment-gateway-balances.md)
- [AI throttling](architecture/ai-throttling.md)
- [PDF generation](architecture/document-generation.md)
- [Coding standards](architecture/coding-standards.md)

### Operations and governance
- [User guide](guides/user-guide.md)
- [Contributing guide](CONTRIBUTING.md)
- [Deployment guide](deployment.md)
- [Testing strategy](testing.md)
- [Security policy](security.md)
- [Credits and acknowledgements](CREDITS.md)
- [License and usage](LICENSE.md)

## Screenshots

### Customer storefront

| Home | Product catalogue | Product details |
|---|---|---|
| ![Storefront home](screenshots/storefront/homepage.png) | ![Product catalogue](screenshots/storefront/products.png) | ![Product details](screenshots/storefront/product-detail.png) |

| Categories | Cart | Order tracking |
|---|---|---|
| ![Categories](screenshots/storefront/categories.png) | ![Cart](screenshots/storefront/cart.png) | ![Order tracking](screenshots/storefront/track-order.png) |

### Admin dashboard

| Dashboard | Orders | Products |
|---|---|---|
| ![Dashboard](screenshots/admin/dashboard.png) | ![Orders](screenshots/admin/orders.png) | ![Products](screenshots/admin/products.png) |

| Order details | AI settings | Messaging settings |
|---|---|---|
| ![Order details](screenshots/admin/order-details.png) | ![AI settings](screenshots/admin/settings-ai.png) | ![Messaging settings](screenshots/admin/settings-messaging.png) |

## Related repository documents

The workspace root also contains [PROJECT_ARCHITECTURE.md](../PROJECT_ARCHITECTURE.md), [CHECKOUT_ARCHITECTURE.md](../CHECKOUT_ARCHITECTURE.md), [ROADMAP_NEXT.md](../ROADMAP_NEXT.md) and [AGENTS.md](../AGENTS.md). These are engineering handoff documents and should be read alongside this reference when implementing changes.

## Environments

- Storefront: https://commerceos-storefront.vercel.app/
- Admin: https://commerceos-admin-beryl.vercel.app/
- API: deployment-specific; use the configured Swagger endpoint when enabled.

**Primary maintainer:** Tarikul Islam  
**Documentation review:** 4 December 2026
