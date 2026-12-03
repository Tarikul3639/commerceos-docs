# Coding Standards

These standards describe conventions used by the current CommerceOS repositories. Follow nearby code where a feature has an established pattern; do not introduce competing abstractions without a reason.

## Naming

| Item | Convention | Example |
|---|---|---|
| Folder / file | kebab-case | product-management / product-card.tsx |
| React component / class | PascalCase | ProductCard / CreateProductDto |
| Interface / type | PascalCase | Product / ApiResponse |
| Variable / function | camelCase | productName / createProduct |
| Constant | UPPER_SNAKE_CASE | MAX_FILE_SIZE |
| Enum | PascalCase; values UPPER_SNAKE_CASE | UserRole.SUPER_ADMIN |

## TypeScript and validation

- Use strict types; avoid unbounded any.
- Use classes for NestJS DTOs and interfaces/types for application contracts as appropriate.
- Backend request validation uses class-validator/class-transformer and the global strict ValidationPipe.
- Frontend forms use React Hook Form and Zod where appropriate.
- Use generated Prisma types from the configured generated-client path.
- Use Decimal for money; do not use floating-point arithmetic for financial totals.

## Backend conventions

- NestJS feature modules own cohesive business domains.
- Controllers are inbound HTTP/webhook adapters: validate transport concerns and delegate.
- Application services coordinate business rules and transactions.
- Provider SDKs, mail transports, storage and queue implementations belong in infrastructure adapters.
- Keep provider-neutral contracts application-owned.
- Use explicit staff/customer authentication and permission/ownership checks.
- Make payment webhook, stock reservation and retryable state transitions idempotent.
- Do not introduce empty provider placeholders that look like working integrations.

## Frontend conventions

- Use Next.js App Router and keep route entry points thin.
- Keep feature-specific API, components, schemas, types and helpers inside the feature folder.
- Shared components belong in shared UI/component areas only when genuinely reusable.
- Admin uses Redux Toolkit and RTK Query for its API/cache and UI state patterns.
- Storefront uses TanStack Query for server state and Zustand for client interaction state.
- Preserve server rendering for SEO-sensitive storefront content.
- Use established shadcn/ui primitives, design tokens and responsive patterns.
- Split large screens into cohesive sections; avoid both giant components and needless one-use fragments.

## File organization

Backend feature modules commonly use controllers, DTOs, services, processors and module composition. Frontend features commonly use api, components, schemas, types, constants, hooks and utils. Not every feature needs every folder.

## Imports and formatting

Follow the import ordering, aliases, formatting and lint rules already configured in the relevant submodule. Do not apply one app's lint or formatting assumptions to another app without checking its configuration.

## Git workflow

Recommended branch names:
- feature/product-management
- fix/customer-session
- refactor/payment-adapter
- docs/architecture-guide
- chore/dependency-updates

Use descriptive commit messages such as:
- feat: add product variant filters
- fix: prevent duplicate checkout settlement
- refactor: isolate Stripe adapter
- docs: update checkout architecture
- test: cover refund settlement
- chore: update dependencies

## Security and quality

- Preserve unrelated working-tree changes.
- Never commit secrets or real environment values.
- Do not run destructive database operations or apply migrations without approval.
- Add/update tests for behavior changes.
- Run relevant lint, typecheck, build and tests; report exactly what was run.
- Update product, API, architecture and database docs when behavior or contracts change.
