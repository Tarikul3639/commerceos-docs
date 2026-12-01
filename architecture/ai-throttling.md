# AI request throttling

## Purpose

Protect every AI inference endpoint from excessive request volume without introducing database-backed rate-limit configuration, usage accounting, token metering, or cost tracking.

## Implementation

- Module: `backend/src/modules/ai/throttling/`
- `config/ai-throttling.config.ts`: code-managed per-actor fixed-window policies.
- `services/ai-throttling.service.ts`: atomic Redis counter and quota calculation.
- `guards/ai-throttling.guard.ts`: resolves the trusted actor and rejects requests over quota.
- Shared Redis infrastructure: `backend/src/infrastructure/redis/`.
- `config/redis.config.ts` is the single source for `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`, and `REDIS_DB`.
- `providers/redis.provider.ts` creates dedicated ioredis clients or returns connection options from that shared configuration.
- `RedisModule` is consumed by both AI throttling and BullMQ messaging queue infrastructure.
- AI throttling creates a dedicated client with `lazyConnect: true` and `maxRetriesPerRequest: 1`; BullMQ receives connection options with `maxRetriesPerRequest: null`, as required by BullMQ.
- Separate client connections are intentional because BullMQ manages its own connection lifecycle; the configuration is centralized rather than duplicated.
- No Prisma model or migration is involved.

## Default policy

All limits use a 60-second window and are applied per authenticated identity (not as one shared quota for an entire role):

| Actor | Requests / minute |
| --- | ---: |
| SUPER_ADMIN | 30 |
| ADMIN | 20 |
| MANAGER | 10 |
| EMPLOYEE | 5 |
| CUSTOMER | 5 |
| GUEST | 3 |

Change values in `AI_THROTTLING_LIMITS` to adjust policy.

## Enforcement

- Staff: authenticated user ID; role selects the request limit.
- Customer: authenticated customer ID.
- Guest: request IP.
- One Redis key namespace is shared by staff chat, staff text/object generation, customer chat, and public chat, so one actor cannot multiply its allowance by switching endpoints.
- Redis server time and a Lua script perform the fixed-window increment atomically across backend instances.
- Response headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset`.
- Exceeded requests return HTTP 429 and `Retry-After`.
- Redis errors fail closed with HTTP 503 rather than silently disabling protection.
- Redis keys expire at the end of their window; identities are SHA-256 hashed before being included in key names.

## Operational notes

Both messaging queues and AI throttling use the same backend Redis environment settings through the shared infrastructure module. This does not mean they share one live Redis connection: separate clients/options are retained where their lifecycle and retry requirements differ. Redis must be available for both capabilities. This is request throttling only; it does not count model tokens, estimate cost, or persist analytics.
