# Testing Strategy

## Goals

Tests should protect commerce invariants, authorization boundaries and integration contracts—not merely prove that code compiles.

## Test layers

| Layer | What to verify |
|---|---|
| Unit | Pure calculations, DTO/domain validation, service decisions and state transitions |
| Integration | Prisma transactions, repositories/adapters, Redis queue behavior and provider mapping |
| API/E2E | Authentication, permission guards, ownership, request validation and response behavior |
| Frontend | Critical form behavior, loading/empty/error states and permission-gated actions |
| Smoke | Real database checkout, payment webhook, stock reservation, refunds and document generation |

## Critical scenarios

### Authentication and authorization
- Staff and customer tokens cannot be used interchangeably.
- Inactive/suspended/deleted accounts cannot continue protected sessions.
- Each protected Admin endpoint enforces its required permission.
- Customer endpoints reject cross-customer order/document access.
- Permission changes and session revocation take effect as designed.

### Checkout and payments
- COD creates one order with the expected pending payment/order state.
- Online checkout reserves stock and coupon usage without creating a final order.
- Valid Stripe success creates one order, its items and one paid payment atomically.
- Duplicate webhook delivery does not duplicate settlement.
- Invalid signatures, amount/currency mismatch and wrong checkout/customer references are rejected.
- Failure/expiry releases reservations.
- Late captured payment follows the configured recovery/refund path.
- Refund initiation, pending, failure and success do not prematurely cancel orders or restore stock.

### Inventory and procurement
- Concurrent reservations cannot oversell variant stock.
- Reservation consume/release is idempotent.
- Stock adjustment cannot produce a negative balance.
- Product/variant deletion respects stock constraints.
- Purchase receiving remains blocked until purchase items can map safely to variants.

### Messaging and documents
- Email delivery attempts create accurate delivery records.
- Queue retries do not send duplicate or unsafe messages.
- WhatsApp webhook and provider errors are handled safely.
- Generated PDFs escape untrusted values and enforce customer ownership.

## Local commands

Run commands from the relevant submodule:

~~~bash
# Admin / Storefront
pnpm lint
pnpm typecheck
pnpm build

# Backend
pnpm lint
pnpm build
pnpm test
pnpm test:e2e
~~~

The backend package currently uses Vitest scripts; inspect the actual package manifest for exact test options.

## Reporting rules

- Report the exact command and package directory.
- Distinguish unit tests from integration/E2E tests.
- Do not call a build a test.
- Do not reuse historical passing results as current verification.
- Record skipped tests and environmental blockers.
- Update the roadmap after a meaningful verification milestone.
