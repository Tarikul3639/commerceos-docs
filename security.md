# Security Overview

This document records platform security boundaries and operational expectations. It is not a penetration-test report or certification.

## Identity and access

- Staff and customers are separate identity domains with separate JWT strategies/guards.
- Protected staff endpoints require explicit staff authentication and permission checks.
- Customer-owned resources must be checked against the authenticated customer identity.
- Frontend navigation and disabled buttons are usability controls, not API security.
- Role permissions and bootstrap grants must be present in the target database.

## Credential and token handling

- Passwords are hashed; reset, verification and refresh tokens are stored as hashes.
- Never commit or expose environment values, API keys, webhook secrets, passwords or tokens.
- Provider credentials must remain server-side in environment variables or a secret manager.
- Do not store gateway secrets in public settings JSON or expose them in API responses.
- Avoid logging authorization headers, raw tokens, password fields or sensitive customer details.

## Input and output safety

- Backend DTO validation uses a strict global validation pipe.
- Validate identifiers, ownership, quantities, amounts, state transitions and file metadata server-side.
- Use Handlebars escaping for document templates; do not render untrusted values with unescaped interpolation.
- Restrict generated document access to the owning customer/order or authorized staff.
- Validate upload folder permissions and media type/size constraints.

## Financial and inventory safety

- Never trust client-submitted totals, discounts, payment status or stock values.
- Use Decimal values for money.
- Verify webhook signatures against the raw request body.
- Make payment settlement and refund processing idempotent.
- Do not cancel paid orders or restore stock until refund settlement is complete.
- Use transactions/conditional updates for stock, checkout and financial state changes.

## Operational security checklist

- [ ] HTTPS and secure cookie settings are enabled in production.
- [ ] CORS allows only intended application origins.
- [ ] Secrets are stored in a secret manager or protected environment.
- [ ] Database and Redis are not publicly exposed without a deliberate network/security design.
- [ ] Backups are encrypted, access-controlled and restore-tested.
- [ ] Admin roles are reviewed and least-privilege grants are seeded.
- [ ] Dependencies and container images are scanned and patched.
- [ ] Authentication, authorization, webhook and upload paths are covered by tests.
- [ ] Logs avoid credentials and unnecessary personal data.
- [ ] Security incidents have an owner and response process.

## Known verification boundary

Explicit guard and permission patterns exist, but a written policy does not prove every route is protected. Review the current route audit, test representative roles and run security testing before production release.
