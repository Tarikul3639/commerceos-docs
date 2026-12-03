# Business Analysis

## Business model

CommerceOS is currently designed for **one business per deployment**. A business can run its own backend, Admin, storefront and database. It is not currently a shared-database multi-tenant SaaS platform.

## Business stakeholders

| Stakeholder | Primary needs |
|---|---|
| Store owner | Business visibility, configuration and operational control |
| Administrator | Staff access, settings, catalog and daily operations |
| Operations manager | Orders, stock, purchasing, suppliers and returns |
| Customer | Product discovery, reliable checkout, order visibility and support |
| Service providers | Well-defined API and webhook integration boundaries |

## Operating domains

1. **Merchandising:** categories, brands, products, media, options, variants and size guides.
2. **Sales:** customer carts, checkout, orders, payments and returns.
3. **Inventory:** variant stock, stock adjustments, reservations and availability.
4. **Procurement:** suppliers, purchase records and purchase returns.
5. **Growth:** product promotions, coupons, banners and announcements.
6. **Customer engagement:** email, WhatsApp strategy, notifications and support content.
7. **Governance:** staff accounts, permissions, activity logs and system settings.
8. **Insight:** dashboard summaries and analytics.

## Core workflows

### Catalog to sale

~~~text
Create product → Configure options/variants → Add media
      → Publish product → Customer discovers product
      → Add to cart → Checkout
~~~

### Online checkout

~~~text
Customer checkout → Server calculates totals
      → Reserve stock/coupon → Create hosted payment session
      → Verify provider webhook → Settle once
      → Create order + order items + payment atomically
~~~

A pending or abandoned online checkout is not a completed order. Failed/expired checkouts release reservations according to the checkout lifecycle.

### Cash on Delivery

COD follows a distinct path: checkout creates the order immediately with pending order/payment state. Fulfilment and payment status are advanced through authorized operations.

### Refund and cancellation

Refund initiation records a durable cancellation intent and reason. The order is cancelled and inventory restored only after every captured payment has a fully settled refund. Pending or failed refunds do not complete cancellation.

### Inventory

Stock changes are owned by the Stock workflow. Checkout holds inventory through reservations and consumes/releases those reservations as the checkout resolves. Product variant CRUD must not silently mutate stock.

## Business rules and constraints

- Product variants are the stock-tracking unit.
- Order items preserve product/variant descriptors and price snapshots.
- Checkout totals are calculated on the server; client totals are not authoritative.
- Payment settlement must be verified, idempotent and tied to the correct checkout/customer.
- Staff actions require backend permission checks and should be attributable in activity logs.
- Purchase receiving is constrained because purchase items reference products rather than variants; do not model purchase receipt as a safe stock increase until that design is resolved.

## Commercial positioning

CommerceOS provides an integrated commerce operations toolkit for product-based businesses. It can be deployed for fashion, electronics, grocery and other catalog-driven stores, but business-specific workflows (tax rules, shipping, payment providers and inventory structure) must be configured and verified rather than assumed universal.

## Future business capabilities

Multi-branch and multi-warehouse stock, POS, advanced tax/fiscal workflows, marketplace integrations and shared multi-tenant SaaS are potential future directions, not current delivered commitments.
