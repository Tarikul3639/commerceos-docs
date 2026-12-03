# Contributing to CommerceOS

## Repository model

CommerceOS is coordinated from a workspace root, but backend, Admin, Storefront and documentation are separate Git submodules. Make changes in the repository that owns the affected code or document. Do not assume a root-level commit includes submodule contents.

## Before making a change

1. Read the workspace AGENTS.md and current project context.
2. Check PROJECT_ARCHITECTURE.md and ROADMAP_NEXT.md for existing boundaries and known gaps.
3. Inspect the affected app's README, package manifest and neighboring feature implementation.
4. Check git status inside the affected submodule and preserve existing user changes.
5. Confirm database, provider and security implications before editing.

## Implementation principles

- Keep backend business rules in application services/use cases.
- Keep controllers thin and provider SDK details in infrastructure adapters.
- Enforce staff permissions and customer ownership in the backend.
- Keep Admin and Storefront feature-first and reuse established UI patterns.
- Use Decimal for money and transactions/conditional writes for financial and stock changes.
- Do not add placeholder integrations that appear operational.
- Never commit secrets or real environment values.

## Verification

Run the narrowest relevant checks first, then broader checks where appropriate.

~~~bash
# Admin or Storefront
pnpm lint
pnpm typecheck
pnpm build

# Backend
pnpm lint
pnpm build
pnpm test
pnpm test:e2e
~~~

For checkout, payment, inventory and permissions changes, include focused tests for idempotency, concurrency, authorization and ownership. A successful build is not a substitute for tests or database-backed smoke verification.

## Documentation expectations

Update the relevant feature, architecture, API, database and user documentation when behavior changes. Record limitations and migration requirements. Do not document planned behavior as delivered behavior.

## Pull requests and releases

- Keep changes scoped and explain the user-visible or architectural impact.
- Include migration notes and environment variable names (never values).
- Report tests and checks with exact commands and outcomes.
- Include screenshots for material UI changes.
- Do not deploy, apply migrations, reset databases or release provider changes without the required approval.
- Preserve the independent repository history of each submodule.
