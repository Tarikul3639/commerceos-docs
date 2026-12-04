# Technology Stack

Versions below are based on application package manifests and current source configuration. Admin and Storefront are independently versioned; check each manifest and lockfile when upgrading.

## Applications

| Layer | Technology | Usage |
|---|---|---|
| Backend framework | NestJS 11 | Modular REST API |
| Backend language | TypeScript | Application and infrastructure code |
| ORM | Prisma 7 | Schema, migrations and typed database access |
| Database | PostgreSQL 18 (Compose image) | Primary relational data store |
| Admin | Next.js 16 / React 19 | Staff dashboard |
| Admin state/API | Redux Toolkit / RTK Query | API cache and UI state |
| Storefront | Next.js 16 / React 19 | Customer storefront |
| Storefront server state | TanStack Query | API data fetching and caching |
| Storefront client state | Zustand | Local interaction state |
| UI | Tailwind CSS 4, shadcn/ui | Styling and UI primitives |
| Forms | React Hook Form, Zod, class-validator | Form and backend validation |
| Tables/charts | TanStack Table, Recharts | Admin data presentation |

## Backend infrastructure and integrations

| Technology | Responsibility |
|---|---|
| PostgreSQL adapter for Prisma | Database connectivity |
| Redis 7 / ioredis | Shared counters and queue infrastructure |
| BullMQ / Nest BullMQ | Durable asynchronous messaging and background processing |
| Passport / JWT / bcrypt | Authentication and password hashing |
| Cloudinary SDK | Media storage and delivery |
| Stripe SDK | Implemented hosted-checkout, refund and balance adapter |
| Nodemailer / Nest Mailer | Email transport |
| Handlebars | Email and PDF HTML templates |
| Puppeteer | PDF rendering through Chromium |
| Joi | Environment configuration validation |
| Swagger / OpenAPI | API documentation when enabled |

## Runtime and delivery

- **Local orchestration:** Docker Compose for PostgreSQL, Redis, backend, Admin and Storefront.
- **Frontend hosting:** current public Admin and Storefront deployments are linked in the documentation index.
- **Backend hosting:** environment-specific; do not assume a provider or URL from local Compose.
- **Media:** Cloudinary.
- **Database tooling:** Prisma CLI and Prisma Studio; external PostgreSQL GUI tools may also be used.

## Package management

The root workspace coordinates submodules and does not define one root application package manifest. Admin, backend and Storefront each contain their own package.json and lockfile. Follow the scripts and package manager used by the affected application.

## AI and messaging

| Technology | Responsibility |
|---|---|
| Vercel AI SDK | Streaming chat and structured generation across configured AI providers |
| OpenAI, Google, Anthropic, Meta adapters | Server-side AI provider integrations; model availability depends on credentials/configuration |
| SMTP / Nodemailer | Email delivery |
| Meta WhatsApp Cloud API | Approved-template WhatsApp delivery |
| Handlebars | Email and PDF templates |

The messaging module also has a staff-facing System notification strategy. SMS and Telegram are not currently registered delivery strategies.

## Not confirmed as delivered integrations

Do not list these as operational solely because a name or enum exists: bKash hosted checkout, Nagad hosted checkout, Rocket hosted checkout, SSLCommerz checkout, Elasticsearch, Sentry, OpenTelemetry or GitHub Actions CI/CD. Treat them as future work unless a concrete adapter/configuration and verified workflow are added.

## Architecture choices

- Feature-first NestJS modules with application services and infrastructure adapters.
- Separate Admin and Storefront applications.
- Backend owns business rules and persistent state.
- Provider-neutral payment contracts isolate gateway SDKs.
- Server rendering is retained for SEO-sensitive storefront pages.
- Redis is shared infrastructure, but BullMQ and AI throttling may use separate Redis connections for different lifecycle requirements.
