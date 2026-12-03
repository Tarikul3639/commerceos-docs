# Payment Strategy Architecture

Supplement to the workspace root CHECKOUT_ARCHITECTURE.md. This document defines provider boundaries and current support.

## Layer ownership

- **Payments application layer:** provider-neutral strategy contracts, selection and payment/refund record use cases.
- **Payment infrastructure:** SDK clients, provider request/response mapping, webhook signature verification and normalized event adapters.
- **Checkouts module:** checkout state, stock/coupon reservations, settlement, idempotency, expiry and reconciliation.
- **Settings module:** gateway configuration and public enabled-provider options. Provider secrets remain server-side.
- **Payment services:** payment/refund records and reporting. A pending refund is not a settled refund.

## Current structure

~~~text
backend/src/
├── infrastructure/payment-gateways/stripe/
│   ├── stripe.client.ts
│   ├── stripe.mapper.ts
│   ├── stripe-payment-gateway.adapter.ts
│   └── stripe-balance.adapter.ts
└── modules/
    ├── payments/
    │   ├── contracts/
    │   ├── strategies/
    │   ├── services/
    │   └── payments.module.ts
    └── checkouts/
        ├── controllers/checkout-webhook.controller.ts
        ├── services/
        └── processors/
~~~

## Application port and adapter

PaymentStrategy is an application-owned port. It exposes provider-neutral operations such as hosted session creation/retrieval/expiry, normalized webhook event verification and captured-payment refunds with stable idempotency keys.

StripePaymentGatewayAdapter implements the port. Stripe SDK types, raw event/session payloads, signature construction and provider API calls remain under infrastructure/payment-gateways/stripe. The adapter translates provider payloads into application-owned checkout event/session contracts.

The strategy factory receives registered adapters through dependency injection. Adding a provider requires a complete adapter and registration; it should not require provider SDK imports in checkout business services.

## Dependency direction

- Application contracts do not import infrastructure.
- Infrastructure adapters implement application-owned contracts.
- Feature modules depend on application ports/factories, not concrete SDK clients.
- PaymentModule composes the Stripe adapter and payment application services.
- Infrastructure adapters do not import checkout business services.

## Stripe webhook and settlement

The inbound controller is backend/src/modules/checkouts/controllers/checkout-webhook.controller.ts and is mounted under the payments/webhooks route group. The application bootstrap adds the global /api prefix and URI versioning, so the effective route includes the configured API version.

1. The controller requires the Stripe signature header and raw request body.
2. The Stripe adapter verifies the signature and normalizes supported events.
3. Invalid signatures are rejected.
4. Checkout settlement validates checkout/session identity, payment status, amount and currency.
5. An idempotent transaction creates Order, OrderItems and PAID Payment, consumes reservations, completes Checkout, clears the cart and records activity.
6. Refund events are verified and update refund settlement through the payment refund workflow.

A scheduled reconciliation processor also checks expired pending sessions in bounded batches and reuses the same idempotent settlement service. This is not a second order-creation path.

## Provider availability

Stripe is the implemented hosted-checkout adapter. MANUAL/COD is handled by checkout orchestration and is not a hosted-session strategy. bKash, Nagad, Rocket and SSLCommerz are not operational hosted-checkout integrations. Do not expose them as available until a complete adapter, configuration, webhook/session/refund lifecycle and tests exist.

## Gateway balance reporting

Gateway balances are a separate read capability from hosted checkout/payment processing. The application-owned balance port is in payments/contracts; Stripe SDK calls live in infrastructure. Admin Balance pages are separate from the customer payment transaction ledger.

Balance snapshots are created by explicit Admin refresh. Scheduled balance synchronization is disabled. Stripe is the only implemented balance adapter. See [gateway balance architecture](payment-gateway-balances.md).

## Rules

- Never place secrets in database settings, DTOs, browser responses, logs or source control.
- Do not trust browser-supplied totals, currency, checkout identity or payment status.
- Provider network operations must happen outside long-running database transactions.
- Persist provider event idempotency and checkout business changes atomically.
- Keep provider event normalization separate from order/stock/coupon settlement.
- Keep COD/MANUAL outside the hosted-payment strategy contract.
- Do not create a final Order or Payment row for an unpaid online attempt.
