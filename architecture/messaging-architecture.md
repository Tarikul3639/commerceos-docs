# Messaging and Notification Architecture

## Overview

CommerceOS routes operational and customer lifecycle notifications through a shared messaging module. Email and WhatsApp are external delivery channels; System messages support staff-facing in-app notifications. Event handlers translate domain events into configured notification messages.

## Channels

### Email

The active email transport uses SMTP through the Nest mailer provider and `EmailStrategy`. Messages render registered Handlebars templates. A Resend provider implementation exists in the codebase, but SMTP is the active wired transport; do not describe Resend as the active production transport without verifying deployment configuration.

### WhatsApp

`WhatsAppStrategy` delegates to the Meta WhatsApp Cloud API provider. WhatsApp delivery uses approved Meta message templates, not arbitrary free-form text. Each internal template key must map to the exact approved Meta template name, language and ordered parameter mapping. A valid E.164 recipient phone, access token, phone-number ID and configured Graph API version are required.

### System

System notifications are staff-facing. The current implementation does not provide a customer in-app notification inbox. SMS and Telegram are not active delivery transports.

## Events and routing

Event handlers cover account lifecycle, commerce and operational events, including:
- Welcome, email verification and password reset
- Order placed, processing, shipped, delivered and cancelled
- Successful and failed payment outcomes
- Return and refund events
- Low-stock alerts
- New-order staff notifications
- Stock-out staff notifications

Low-stock notification templates are registered for Email and WhatsApp. Stock-out events are emitted from inventory adjustment and stock-reservation flows when available stock is depleted; staff notification routing is configured separately. Event-to-channel routing and global channel readiness are managed in Admin Messaging Settings.

Relevant implementation:
- `backend/src/modules/messaging/events/messaging-event.listener.ts`
- `backend/src/modules/messaging/events/handlers/`
- `backend/src/modules/messaging/management/services/notification-event-settings.service.ts`
- `admin/src/features/settings/components/messaging/messaging-settings-content.tsx`
- `backend/src/modules/inventory/stocks/services/adjust-stock.service.ts`
- `backend/src/modules/stock-reservations/services/stock-reservation.service.ts`

## Durable dispatch pipeline

The Message database model acts as the durable outbox. The lifecycle is:

1. A domain event is received by a messaging event handler.
2. The message creation service validates the event, recipient, user preferences, channel readiness and idempotency constraints.
3. The message is persisted before queue dispatch.
4. A poller finds due pending, queued or retrying Email, WhatsApp and System messages and enqueues their IDs into Redis/BullMQ.
5. A worker loads the persisted message and dispatches it through the strategy factory.
6. Each attempt is recorded in MessageAttempt with attempt number, provider reference/result, timestamps and error details.

Transient failures use bounded exponential backoff. Permanent failures and exhausted retries remain recorded for operational inspection. If Redis is temporarily unavailable, the persisted message is not lost; a later poller run can enqueue it again.

A provider accepting a request does not prove that the recipient received or read it. Delivery status depends on the provider callbacks/status integration available in the deployment.

## Operational setup

- Enable Email and/or WhatsApp globally in Messaging Settings.
- Configure SMTP for email delivery.
- Configure Meta WhatsApp Cloud API credentials and approved template mappings for WhatsApp.
- Confirm each event is routed to the intended channel and the channel is ready.
- Verify recipients have valid contact details and preferences.
- Inspect message attempts and worker/poller health when diagnosing failures.

Do not assume that adding a channel enum or template makes a transport operational. SMS and Telegram are not currently active channels.
