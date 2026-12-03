# CommerceOS — Entity Relationship Overview

The diagram below is a domain-level view of the current Prisma schema. It omits secondary relations, audit metadata and token tables; the model files remain authoritative.

## Core commerce relationships

~~~mermaid
erDiagram
  USER ||--o{ ROLE_PERMISSION : receives
  CUSTOMER ||--o{ CART : owns
  CUSTOMER ||--o{ WISHLIST : owns
  CUSTOMER ||--o{ CHECKOUT : starts
  CUSTOMER ||--o{ ORDER : places
  CATEGORY ||--o{ PRODUCT : groups
  BRAND o|--o{ PRODUCT : labels
  PRODUCT ||--o{ PRODUCT_IMAGE : has
  PRODUCT ||--o{ PRODUCT_OPTION : defines
  PRODUCT ||--o{ PRODUCT_VARIANT : offers
  PRODUCT_VARIANT ||--o{ STOCK_RESERVATION_ITEM : reserved
  STOCK_RESERVATION ||--|{ STOCK_RESERVATION_ITEM : contains
  CHECKOUT ||--|| STOCK_RESERVATION : holds
  CHECKOUT o|--o| ORDER : converts_to
  ORDER ||--|{ ORDER_ITEM : contains
  ORDER ||--o{ PAYMENT : records
  PAYMENT o|--o{ PAYMENT : refunded_by
  ORDER ||--o{ ORDER_RETURN : may_have
  ORDER_RETURN ||--|{ ORDER_RETURN_ITEM : includes
  SUPPLIER ||--o{ PURCHASE : supplies
  PURCHASE ||--|{ PURCHASE_ITEM : contains
  PURCHASE ||--o{ PURCHASE_RETURN : may_have
  DISCOUNT ||--o{ DISCOUNT_USAGE : tracks
  CUSTOMER ||--o{ DISCOUNT_USAGE : uses
  CHECKOUT o|--o| DISCOUNT_USAGE : reserves
  ORDER o|--o| DISCOUNT_USAGE : consumes
~~~

## Relationship notes

- Staff identity is stored in User; Customer is a separate identity domain.
- ProductVariant is the stock-tracking entity. Product-level purchase items are not mapped to variants, blocking safe purchase receiving.
- Checkout and Order have an optional one-to-one conversion relation. Abandoned/expired online checkouts remain checkout records rather than orders.
- Payment refund rows link back to the original captured Payment.
- DiscountUsage reserves a coupon for a checkout and is later associated with the resulting order.
- Order and return records preserve operational history and references to staff actors.

## Schema source

- backend/prisma/schema.prisma
- backend/prisma/models/*.prisma

Regenerate this overview when model ownership, cardinality or checkout/order lifecycle changes.
