# Payment Gateway Balance Architecture

## Purpose

The Admin Balance page reports funds held by configured external payment gateway accounts. It is separate from the existing Payments page, which remains the customer/order payment transaction ledger.

## Admin routes

- `/dashboard/payments` — existing customer payment and refund records.
- `/dashboard/payments/balances` — overview of all configured non-manual gateways.
- `/dashboard/payments/balances/[gatewayId]` — one gateway's currency breakdown and recent snapshots.
- Gateway credentials and enablement remain under Settings → Payments.

The Balance navigation item and API require `SETTING_READ`; the existing transaction page continues to use `ORDER_READ`.

## Backend boundaries

- `modules/payments/contracts/gateway-balance-provider.interface.ts` defines the provider-neutral balance port and normalized currency amounts.
- `modules/payments/services/gateway-balance-sync.service.ts` selects an adapter, normalizes the result, and persists snapshots.
- `modules/payments/services/get-gateway-balances.service.ts` returns the overview.
- `modules/payments/services/get-gateway-balance-details.service.ts` returns one gateway's current balance and snapshot history.
- `modules/payments/controllers/gateway-balance.controller.ts` exposes authenticated Admin endpoints.
- `infrastructure/payment-gateways/<provider>/` owns each provider SDK call and conversion into the application contract.
- `PaymentModule` registers provider adapters through `GATEWAY_BALANCE_PROVIDERS`; balance reporting remains separate from the checkout/payment-processing `PaymentStrategy`.

## API

- `GET /payments/gateways/balances` — latest stored balance for each configured non-manual gateway; does not call provider APIs or create snapshots.
- `GET /payments/gateways/:gatewayId/balance` — stored balance plus the most recent 30 days of snapshots (up to 300 rows); read-only.
- `POST /payments/gateways/:gatewayId/balance/refresh` — fetches the provider's current balance and records a new snapshot. Admin's Refresh button invokes this endpoint.

Disabled gateways are shown as disabled. A configured provider without a balance adapter is shown as unsupported. Provider errors do not get represented as zero balances; the response reports an error and can include the last successful snapshot.

## Snapshot history

`PaymentGatewayBalanceSnapshot` stores one row per currency and sync time, with available and pending amounts in major currency units. Snapshots are captured only when an Admin explicitly refreshes a gateway balance. The 15-minute scheduled synchronization is disabled; its `@Cron` decorator is retained as a comment for possible future use. Opening pages and normal GET requests do not create snapshots. Currency amounts are never added across currencies.

Migration `20261129140000_add_payment_gateway_balance_snapshots` creates the snapshot table. It has been created but not applied; apply it through the normal reviewed database migration process before using these endpoints in an environment.

## Current provider support

Stripe is the first implemented balance adapter and calls Stripe's Balance API using the server-side Stripe client. SSLCommerz, bKash, Nagad and Rocket do not yet have balance adapters; their configured records appear as unsupported rather than displaying fabricated values. Add a provider only after implementing and verifying its real API adapter.
