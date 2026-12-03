# Payment Gateway Balance Architecture

## Purpose

The Admin Balance pages report funds held in configured external gateway accounts. They are separate from the Payments transaction ledger, which records customer/order payments and refunds.

## Admin routes

- /dashboard/payments — customer payment and refund records.
- /dashboard/payments/balances — overview of configured non-manual gateways.
- /dashboard/payments/balances/[gatewayId] — one gateway's currency breakdown and snapshot history.
- Gateway enablement and non-secret settings remain under Settings → Payments.

The Balance navigation and API require SETTING_READ. The transaction page uses ORDER_READ.

## Backend boundaries

- The application-owned balance contract defines provider-neutral currency amounts.
- Payment services select an adapter, normalize provider results and persist snapshots.
- Provider SDK calls live in infrastructure/payment-gateways/<provider>.
- PaymentModule registers balance adapters independently from hosted-checkout strategies.
- Balance reporting is not a payment settlement or payout operation.

## API behavior

- GET /payments/gateways/balances returns stored latest snapshots; it does not call provider APIs.
- GET /payments/gateways/:gatewayId/balance returns stored balance and recent snapshot history.
- POST /payments/gateways/:gatewayId/balance/refresh fetches the provider balance and records a new snapshot.

Disabled gateways are shown as disabled. A configured provider without a balance adapter is unsupported. Provider errors are not represented as zero balances; the response can include the last successful snapshot.

## Snapshot history

PaymentGatewayBalanceSnapshot stores one row per currency and sync time, with available and pending amounts. Snapshots are created when an Admin explicitly refreshes a gateway balance. Scheduled 15-minute synchronization is disabled; the Cron decorator is commented out. Opening pages and normal GET requests do not create snapshots. Currency amounts are never added across currencies.

Migration 20261129140000_add_payment_gateway_balance_snapshots was applied to the local commerceos PostgreSQL database according to the project engineering record. This does not establish that the migration is applied in staging or production; verify each environment's migration history independently.

## Current provider support

Stripe is the implemented balance adapter and calls Stripe's Balance API using the server-side Stripe client. SSLCommerz, bKash, Nagad and Rocket do not have balance adapters. Add a provider only after implementing and verifying its real API adapter.
