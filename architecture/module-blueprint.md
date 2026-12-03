# Module Blueprint

CommerceOS uses feature-oriented modules, but folder layouts are intentionally adapted to each domain. This document describes preferred responsibilities rather than imposing empty folders or mandatory barrel files.

## Backend module

Typical structure:

~~~text
feature/
├── controllers/              # HTTP and webhook inbound adapters
├── dto/                      # Request and response contracts
├── services/                 # Use cases and application orchestration
├── interfaces/               # Feature-owned contracts when needed
├── processors/               # Scheduled/queue processing when needed
└── feature.module.ts         # Nest dependency composition
~~~

Not every module needs every directory. Keep DTOs, services and supporting types cohesive. Do not move provider SDK code into business modules.

## Frontend feature

Typical structure:

~~~text
features/feature/
├── api/                      # Endpoint definitions and data hooks
├── components/               # Feature UI
├── schemas/                  # Zod schemas where forms need them
├── types/                    # Feature-specific contracts
├── constants/                # Reused feature metadata
├── hooks/                    # Feature-specific orchestration
└── utils/                    # Pure feature helpers
~~~

The existing feature may use only a subset. Avoid one giant page component and avoid splitting tiny one-use elements into needless files.

## Responsibility boundaries

| Layer | Responsibility |
|---|---|
| Controller | Parse/validate transport input and delegate |
| DTO | Validate and describe transport contracts |
| Application service | Coordinate business use cases |
| Infrastructure adapter | Implement database/provider/queue/storage details |
| Frontend API layer | Call backend and manage server-state cache |
| Feature component | Present UI and coordinate interaction |
| Shared component | Reusable presentation without feature-specific business rules |

## Architecture rules

- Controllers and webhook handlers stay thin.
- Business invariants belong in application services and transactions.
- Provider SDKs implement application-owned contracts in infrastructure.
- Backend authorization is enforced by guards and permission checks.
- Frontend permission gating is a UX aid, never the security boundary.
- Add tests around business rules, concurrency, authorization and retry/idempotency behavior.
