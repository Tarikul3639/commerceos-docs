# Repository and Folder Structure

## Workspace

The CommerceOS workspace is a Git-submodule based multi-application repository:

~~~text
CommerceOS/
├── backend/                 # NestJS API (separate Git repository)
├── admin/                   # Next.js staff dashboard (separate Git repository)
├── storefront/              # Next.js customer application (separate Git repository)
├── docs/                    # Product and engineering documentation (separate Git repository)
├── product-assets/          # Source product media
├── docker-compose.yml       # Local multi-service environment
├── AGENTS.md                # Developer workflow
├── PROJECT_ARCHITECTURE.md  # Codebase map and audit findings
├── CHECKOUT_ARCHITECTURE.md # Checkout source of truth
└── ROADMAP_NEXT.md          # Current engineering priorities
~~~

Each application and the docs folder has its own package/repository lifecycle. The root workspace coordinates the submodules.

## Backend

~~~text
backend/
├── prisma/
│   ├── models/               # Split Prisma model files
│   ├── migrations/           # Reviewed database migrations
│   ├── seed/                 # Seed/bootstrap scripts
│   └── schema.prisma         # Datasource and generated client config
└── src/
    ├── common/               # Guards, decorators, interceptors and audit
    ├── config/               # Validated runtime configuration
    ├── infrastructure/       # Database, storage, payment and messaging adapters
    └── modules/              # Business feature modules
~~~

Backend modules generally contain controllers, DTOs, services and a Nest module. Actual subfolder layout varies by domain.

## Admin and Storefront

Both frontend apps use Next.js App Router and feature-first organization:

~~~text
app/                          # Route entry points and layouts
features/<feature>/           # Feature API, UI, schemas and types
components/                   # Shared UI and layout components
config/                        # Application configuration and navigation
providers/                     # React providers
lib/                           # Shared application clients/utilities
~~~

Admin uses Redux Toolkit and RTK Query. Storefront uses TanStack Query for server state and Zustand for client state. Inspect each app's actual tree before adding a new convention.

## Documentation

~~~text
docs/
├── analysis/                 # Product, business, feature and user analysis
├── api/                      # API conventions and domain catalogue
├── architecture/             # Engineering decisions and subsystem design
├── database/                 # Data model and ERD
├── guides/                   # Project, architecture and user guides
├── screenshots/              # Reviewed application screenshots
├── portfolio.md              # Project case study
├── CREDITS.md                # Third-party and project acknowledgements
└── LICENSE.md                # Current licensing status
~~~

## Principles

- Keep route entry points thin and feature logic near its domain.
- Keep business rules in backend application services, not controllers or UI components.
- Keep external SDKs behind infrastructure adapters.
- Put cross-cutting backend behavior in common/infrastructure only when genuinely shared.
- Update relevant docs when a domain boundary, model or workflow changes.
