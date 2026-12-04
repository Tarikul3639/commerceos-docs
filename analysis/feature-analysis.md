# CommerceOS — Feature Catalogue

This catalogue describes the product surface visible in the current source tree and separates implemented workflows from partial or deferred capabilities. A navigation item, database enum or configuration record alone is not proof that an end-to-end integration is operational.

## Customer storefront

| Domain | Capabilities |
|---|---|
| Discovery | Home, product listing/detail, categories, brands, search and product sections |
| Product information | Product media, video URLs, options, variants, SKU and availability |
| Shopping | Cart, quantity changes, wishlist and checkout |
| Customer identity | Registration, login, profile and account security |
| Orders | Order history, order detail, payment history, returns and public tracking |
| Support/content | About, contact, FAQ, privacy and terms |
| Experience | Responsive layouts, theme provider and SEO-oriented Next.js rendering |

## Admin dashboard

| Domain | Capabilities |
|---|---|
| Overview | Dashboard, analytics and product performance |
| Sales | Orders, order returns, abandoned checkouts, documents and payment transactions |
| Catalog | Products, product images/media, options, variants, categories, brands and size guides |
| Inventory | Stock, stock reservations and stock adjustment |
| Purchasing | Purchases, purchase returns and suppliers |
| Customer operations | Customer directory, active carts and wishlists |
| Marketing | Discounts/coupons, banners and announcements |
| Communication | Messages, delivery logs and notifications |
| People and access | Users, employees, roles and permission grants |
| System | Activity logs, general, payment, shipping, messaging, AI and security settings |

## Backend domains

| Module | Responsibility |
|---|---|
| Auth / Users / Customers / Permissions | Separate staff and customer identity, sessions and access |
| Catalog / Size Guides | Product data, options, variants, media, categories, brands and size guides |
| Carts / Wishlists | Customer shopping state and staff read-only operational views |
| Checkouts | Checkout lifecycle, payment events, settlement, expiry and reconciliation |
| Orders | Order lifecycle, cancellation and order returns |
| Payments | Payment/refund records, provider contracts and gateway balances |
| Inventory / Reservations | Variant stock and held inventory |
| Purchases / Purchase Returns / Suppliers | Supplier procurement and return records |
| Discounts | Product promotions and coupon configuration/usage |
| Settings | Shipping and system configuration |
| Dashboard / Analytics | Operational summaries and reporting |
| Messaging | Email, WhatsApp and system notification strategies, templates and queues |
| Documents | Private PDF generation and access |
| AI | Assistant services, provider strategies, context/tools and request throttling |
| Banners / Announcements / Activity Logs | Store content and operational audit trail |

## Capability status and constraints

| Capability | Status | Notes |
|---|---|---|
| Product and variant management | Implemented | Stock changes are separate from variant CRUD |
| Cloudinary media | Implemented | Upload authorization is permission/folder controlled |
| Staff/customer auth | Implemented | Separate JWT identities; protected routes require explicit guards |
| RBAC | Implemented, audit ongoing | Backend permissions are authoritative |
| Cart and wishlist | Implemented | Customer-owned APIs; Admin cart view is read-only |
| Online checkout | Implemented with release gates | Stripe session/webhook lifecycle; verify migration and DB-backed smoke tests |
| Cash on Delivery | Implemented path | COD order is created immediately with pending order/payment state |
| Stripe refunds | Implemented workflow | Staff refund requests submit through Stripe and reconcile provider status; order cancellation/stock restoration waits for full captured-payment refunds |
| Other online gateways | Not implemented | Do not claim bKash, Nagad, Rocket or SSLCommerz hosted checkout support |
| Stock reservation | Implemented | Checkout reserves and releases inventory through dedicated lifecycle |
| Order returns | Implemented lifecycle | Refund execution is separate/deferred |
| Coupon configuration and checkout redemption | Implemented in source | Eligibility, atomic usage-capacity reservation, consume-on-order and release-on-cancel/expiry are handled by checkout services; verify target DB migrations and acceptance tests |
| Purchase receiving | Blocked | PurchaseItem points to Product, not ProductVariant; safe variant stock receipt is unresolved |
| Purchase returns | Partial / constrained | Depends on a received purchase; normal receive path is blocked |
| Shipping rates | Implemented in code | Checkout calculates destination-zone fees and applies the configured free-shipping threshold; verify DB-backed behavior and migration status |
| Gateway balances | Partial | Stripe adapter; manual refresh snapshots, no scheduled sync |
| Email | Implemented | Delivery logging and templates; retry depends on retained safe replay payload |
| WhatsApp | Strategy present | Live operation depends on Meta credentials, webhook and approved templates/configuration |
| AI assistant | Implemented surface | Providers, tools and throttling depend on environment configuration |
| PDF documents | Implemented | Puppeteer + Handlebars; private storage and ownership checks |
| Automated testing | In progress | Never infer coverage from a passing build |

## Release gates

Before calling a workflow production-ready, verify:
1. Required Prisma migrations are applied in the target environment.
2. Permissions and seed/bootstrap data are present.
3. Success, validation failure, authorization failure and concurrency cases are tested.
4. External webhook signatures and duplicate events are handled.
5. UI loading, empty, error and permission states are covered.
6. Logs and user-visible statuses match persisted state.
7. The production build and deployment configuration pass.
