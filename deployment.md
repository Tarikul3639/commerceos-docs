# Deployment and Operations

## Deployment topology

The workspace supports a local Docker Compose stack with five services:

| Service | Container port | Default host port |
|---|---:|---:|
| PostgreSQL | 5432 | 5433 |
| Redis | 6379 | 6380 |
| Backend | 5000 | 5000 |
| Admin | 4000 | 4000 |
| Storefront | 3000 | 3000 |

The frontend applications may also be deployed independently; the current public deployments use Vercel:

- Storefront: https://commerceos-storefront.vercel.app/
- Admin: https://commerceos-admin-beryl.vercel.app/

The Backend hosting and production database/Redis locations are environment-specific. The URLs above are documentation references, not a live availability check.

## Local startup

1. Install Docker Engine/Desktop and Compose.
2. Configure environment variables using each app's example/configuration documentation. Never copy real secrets into docs or source control.
3. Start the stack from the workspace root:

~~~bash
docker compose up --build
~~~

4. Check container health and application logs.
5. Verify database connectivity, API readiness, frontend-to-API connectivity and CORS origins.

Stop services with docker compose down. Persistent named volumes are retained unless explicitly removed. Do not use volume deletion or database reset commands on a valuable environment.

## Environment configuration

At minimum, deployment configuration must provide:
- PostgreSQL connection details and credentials.
- Redis host, port and optional authentication/database.
- Backend port, API prefix/version, allowed CORS origins and public app URLs.
- JWT/authentication and password hashing configuration.
- Cloudinary credentials.
- Email transport credentials and sender configuration.
- Stripe API and webhook secrets when Stripe checkout/refunds are enabled.
- AI provider credentials for the selected provider when AI features are enabled.
- WhatsApp/Meta credentials and webhook verification configuration when WhatsApp is enabled.

Use the actual environment validation schema and each app's environment example as the source of truth. Never expose private values through NEXT_PUBLIC variables.

## Database release procedure

1. Identify the exact target database and environment.
2. Review migration SQL and current migration history.
3. Take and verify a backup.
4. Confirm seed/bootstrap and permission requirements.
5. Apply migrations only with explicit operational approval.
6. Run workflow-specific smoke tests.
7. Verify rollback/recovery options before declaring release complete.

A migration file in Git does not prove that a database has been migrated.

## Frontend/API configuration

Inside Compose, containers use service DNS names such as backend. Browser requests use browser-reachable API URLs, not internal container hostnames. Configure server-side backend URLs, public API URLs and CORS origins separately for local and production deployments.

## Persistence

Compose declares named volumes for PostgreSQL, Redis and backend document storage. Confirm volume paths, backup schedules and restore procedures for production. Cloudinary media is managed outside the local database volume.

## Release checklist

- [ ] All application builds pass for the target commit.
- [ ] Required environment variables are present and validated.
- [ ] Database migrations and permission seeds are reviewed and applied.
- [ ] Checkout, payment webhook, refund, stock and customer ownership smoke tests pass.
- [ ] CORS, cookies, HTTPS and public URLs are correct.
- [ ] Provider secrets are stored server-side only.
- [ ] Logs, health checks, backups and alerting are configured.
- [ ] Storefront SEO metadata and canonical URLs are correct.
- [ ] Admin permissions are verified with representative staff roles.
