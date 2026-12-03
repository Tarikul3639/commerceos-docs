# CommerceOS — User Guide

## Customer storefront

### Browse and select products
1. Open the [Storefront](https://commerceos-storefront.vercel.app/).
2. Browse the home page, catalogue, categories or brands.
3. Search or filter the catalogue where available.
4. Open a product, review its media and details, then select the required options/variant.
5. Add the item to the cart and review quantities and totals.

### Checkout
1. Sign in to a customer account.
2. Confirm cart items and shipping information.
3. Select an available payment method.
4. For online payment, complete the hosted payment page. The final order is created only after the backend verifies successful payment settlement.
5. For Cash on Delivery, the backend creates the order through its dedicated COD flow.

An online checkout attempt is not an order. If payment is pending or the session expires, check the account/order history before attempting payment again.

### Account and order support
The account route group includes profile, addresses, orders, order details, returns, payments, wishlist, notifications and settings. Availability of each action depends on the current deployment and customer session.

Public order tracking is available from the Track Order page using the order number supplied by the store. Contact and FAQ pages provide support information configured for the deployment.

## Admin operations

Admin is for authenticated staff. Protected actions are controlled by backend permission grants.

| Area | Typical tasks |
|---|---|
| Dashboard / Analytics | Review store activity and product performance |
| Catalog | Manage products, media, variants, categories, brands and size guides |
| Sales | Review orders, returns, abandoned checkouts and generated documents |
| Payments | Review transactions, supported refunds and gateway balances |
| Inventory | Review stock and reservations; perform authorized stock adjustments |
| Purchasing | Manage suppliers, purchases and purchase returns |
| Customers | Review customer records, active carts and wishlists |
| Marketing | Manage discounts, banners and announcements |
| Communication | Review messages, email delivery records and notifications |
| People and access | Manage staff accounts, employees and permission grants |
| Settings | Manage general, payment, shipping, messaging, AI and security configuration |

## Operational cautions

- Do not share passwords, JWTs, API keys or payment credentials.
- Treat customer, order and payment information as confidential.
- Only staff with the required permission should perform refunds, stock changes or configuration updates.
- Change stock through the Stock workflow, not product variant editing.
- Do not treat an online checkout as a completed order until payment settlement is verified.
- Purchase receiving is currently constrained by the product-to-variant stock model; do not assume that creating a purchase increases variant stock.
- A configured gateway is not necessarily an operational payment integration.

## Visual references

See [Storefront screenshots](../README.md#screenshots) and [Admin screenshots](../README.md#screenshots). The [portfolio case study](../portfolio.md) presents selected screens and engineering highlights.
