# Payment Strategy Architecture

> Supplement to \`CHECKOUT_ARCHITECTURE.md\`. This document defines the Clean Architecture boundary for payment providers.

## Layer ownership

- \`modules/payments/strategies\` is the application layer. It owns provider-neutral ports, DTO-like contracts, strategy selection and the injection token. It does not import provider SDKs or infrastructure implementations.
- \`infrastructure/payment-gateways/<provider>\` is the adapter layer. It owns SDK clients, provider request/response mapping, webhook signature verification and translation from provider payloads into application-owned events.
- \`modules/checkouts\` owns checkout business rules: reservations, checkout state, coupon holds, order/payment creation, idempotency, expiry and reconciliation. It consumes normalized payment events and provider-neutral strategy ports.
- \`modules/settings\` owns gateway configuration CRUD and public enabled-provider options. Secrets stay in server environment/configuration, never in public settings.
- \`modules/payments/services\` owns payment/refund record operations and payment reporting. A pending refund request is not considered a provider-settled refund.

## Current structure

\`\`\`text
src/
├── infrastructure/
│   └── payment-gateways/
│       └── stripe/
│           ├── stripe.client.ts
│           ├── stripe.client.spec.ts
│           ├── stripe.mapper.ts
│           ├── stripe-payment-gateway.adapter.ts
│           └── stripe-gateway.module.ts
│
└── modules/
    ├── payments/
    │   ├── strategies/
    │   │   ├── payment-strategy.interface.ts
    │   │   ├── payment-strategy.tokens.ts
    │   │   └── payment-strategy.factory.ts
    │   ├── utils/
    │   │   └── money.util.ts
    │   ├── controllers/
    │   ├── services/
    │   └── payment.module.ts
    │
    └── checkouts/
        ├── controllers/
        │   └── stripe-checkout-webhook.controller.ts
        ├── services/
        │   ├── checkout.service.ts
        │   ├── checkout-expiry.service.ts
        │   ├── checkout-reconciliation.service.ts
        │   └── handle-checkout-payment-event.service.ts
        └── checkouts.module.ts
\`\`\`

## Application port and adapter

\`PaymentStrategy\` is an application-owned port. Its public contract contains only provider-neutral values:

- provider identity and configuration readiness;
- hosted checkout session creation;
- retrieval of checkout URL and normalized session snapshot/state;
- hosted session expiry;
- verified webhook event normalization;
- captured-payment refund using a provider reference and stable idempotency key.

\`StripePaymentGatewayAdapter\` implements this port. Stripe SDK types, raw Stripe Event/Session payloads, signature construction and PaymentIntent refund calls are confined to \`infrastructure/payment-gateways/stripe\`. The adapter converts Stripe payloads into \`CheckoutPaymentEvent\` / \`CheckoutPaymentSession\` contracts before they enter Checkout application services.

The application factory receives a registered strategy collection through \`PAYMENT_STRATEGIES\`. Adding a provider means registering another adapter; the factory itself does not need a provider-specific switch or import.

## Dependency direction

The dependency direction is inward:

- Application contracts do not import infrastructure.
- Infrastructure adapters may import and implement application-owned ports.
- Feature modules depend on application ports/factories, not concrete SDK clients.
- The composition root (\`PaymentModule\`) imports the Stripe infrastructure module and registers its adapter against the strategy collection token.
- Infrastructure never imports Checkout services, Prisma models, or other business workflows.

This is Dependency Inversion: the adapter depends on the application contract, while application orchestration remains independent of the provider SDK.

## Checkout webhook flow

1. The provider-specific HTTP controller validates the required headers/raw body and reads the configured webhook secret.
2. It asks the registered provider strategy to verify the signature and normalize the event.
3. Invalid signatures are rejected; verified but unsupported provider event types are acknowledged without invoking settlement.
4. Checkout application service validates the normalized Checkout/session identity, payment status, amount and currency.
5. One idempotent transaction creates Order/OrderItems/Payment, consumes stock/coupon reservations, completes Checkout, clears the cart and records activity.
6. Late captured payments that cannot be honored use the same provider port to request a stable-key refund; they never create an invalid Order.

The public route \`POST /payments/webhooks/stripe\` remains unchanged.

## Provider availability

Only Stripe currently has a complete hosted-checkout adapter. MANUAL/COD is handled by Checkout orchestration and is not a hosted-session strategy. SSLCommerz, bKash, Nagad and Rocket are not marked available merely because their enum/configuration records exist. Their empty placeholder source files were removed to avoid implying that integrations are implemented.

When another provider is built, add its client/config/protocol mapper and adapter together, then add signature/session/refund tests and explicitly mark it available only after its complete lifecycle is verified.

## Gateway balance reporting

Gateway account balances are a separate read capability from hosted checkout/payment processing. The application-owned balance port lives in `modules/payments/contracts/gateway-balance-provider.interface.ts`; Stripe's SDK call and minor-unit normalization live in `infrastructure/payment-gateways/stripe/stripe-balance.adapter.ts`. `PaymentModule` registers balance adapters independently through `GATEWAY_BALANCE_PROVIDERS`; do not add balance methods to `PaymentStrategy`.

The Admin Balance overview is `/dashboard/payments/balances`; a provider detail page is `/dashboard/payments/balances/[gatewayId]`. The existing `/dashboard/payments` page remains the customer/order payment ledger. Balance endpoints require `SETTING_READ`.

The API fetches live provider balances on demand and stores one snapshot per currency. A scheduled processor repeats synchronization every 15 minutes. Amounts are never aggregated across currencies. Disabled providers are reported as disabled, and configured providers without a balance adapter are reported as unsupported. A provider error is not represented as a zero balance.

Snapshot storage is defined by `PaymentGatewayBalanceSnapshot` and migration `20261129140000_add_payment_gateway_balance_snapshots`. The migration is created but must be applied through the normal reviewed database migration process. Stripe is currently the only implemented balance adapter.

## Rules

- Never place secrets in database settings, DTOs, browser responses, logs or source control.
- Do not trust browser-supplied amounts, currency, checkout identity or payment status.
- Provider network operations must happen outside long-running database transactions.
- Persist provider event idempotency and Checkout business changes atomically.
- Keep provider event normalization separate from order/stock/coupon settlement.
- Keep COD/MANUAL outside the hosted-payment strategy contract.
- Do not create an Order or Payment row for an unpaid online attempt.
