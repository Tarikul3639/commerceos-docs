# User and Access Analysis

## Identity domains

CommerceOS separates customer identity from staff identity. Customer sessions are used by storefront account and shopping APIs. Staff sessions are used by Admin and protected operational APIs. A customer identifier must never be treated as a staff user identifier.

## Actors

| Actor | System role | Typical responsibilities |
|---|---|---|
| Store customer | Customer account | Browse, cart, checkout, orders, returns and profile |
| Super administrator | SUPER_ADMIN | Full platform administration and protected account management |
| Administrator | ADMIN | Store configuration and broad operational management within grants |
| Manager | MANAGER | Assigned day-to-day operations |
| Employee | EMPLOYEE | Limited operational tasks |

Role names are data-model roles, not a promise that every deployment grants identical permissions. RolePermission records and backend guards define effective access.

## Authentication

- Staff and customer authentication flows are distinct.
- JWT access and refresh sessions are managed by the backend.
- Refresh tokens are stored as hashes with expiry/revocation metadata.
- Password reset and email verification use single-use, expiring token records.
- Account status is checked by authentication flows.
- Browser UI state is not an authorization boundary.

## Authorization

Protected staff controllers explicitly apply staff JWT authentication and permission guards. The API root does not install a global authentication guard, so every protected controller/action must be reviewed for explicit guard coverage.

Permission areas include catalog, sales, inventory, purchasing, suppliers, system settings, permissions, activity logs, messaging and analytics.

Public storefront catalog reads and public order tracking are intentional exceptions. Private customer APIs must validate ownership and customer identity.

## Security principles

1. Enforce permissions in the backend for every protected action.
2. Check resource ownership for customer orders, documents and account data.
3. Never expose password hashes, refresh-token hashes, reset tokens or provider secrets.
4. Revoke sessions when account security requires it.
5. Record sensitive staff operations in the audit/activity trail.
6. Treat permission changes and seed grants as deployment-critical data.

## Verification boundary

The role/permission audit and role-by-role end-to-end verification have evolved over time. Consult the current root [architecture audit](../../PROJECT_ARCHITECTURE.md) and [roadmap](../../ROADMAP_NEXT.md) before asserting every route and role is fully verified.
