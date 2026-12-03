# AI Assistant Architecture

## Overview

CommerceOS provides AI-assisted experiences in both the customer storefront and the staff Admin application. Both clients use the backend AI module; provider credentials and authorization remain server-side.

## Provider layer

Provider adapters are selected through persisted AI settings. The implemented adapters cover OpenAI, Google Gemini, Anthropic Claude and Meta's OpenAI-compatible Model API. The streaming chat service uses the Vercel AI SDK to stream assistant responses to the clients. Credentials are configured on the server and must never be exposed to browser bundles.

Relevant implementation:
- `backend/src/modules/ai/providers/ai-provider.factory.ts`
- `backend/src/modules/ai/providers/implementations/`
- `backend/src/modules/ai/services/stream-chat.service.ts`
- `backend/src/modules/ai/controllers/ai-settings.controller.ts`

## Client experiences

- Storefront assistant: `storefront/src/features/ai-assistant/components/storefront-ai-assistant.tsx`
- Admin assistant: `admin/src/features/ai-assistant/components/assistant.tsx`
- Admin AI access configuration: `admin/src/features/settings/components/ai/ai-access-settings.tsx`

The backend is the shared orchestration and policy boundary. The two clients do not independently connect to model providers.

## Tool architecture

Tools are registered through a request-scoped registry/factory and receive trusted actor context. Implemented tool groups include:

- Store information and product discovery/details
- Product search
- Customer profile, addresses and order lookup
- Cart read and customer-authorized cart operations
- Order tracking
- Staff dashboard metrics and pending-work summaries

Tool availability depends on the actor. Guest tools are public and read-only. Authenticated customer operations are scoped to the signed-in customer; they can access their own profile-related data and manage their own cart. Staff dashboard tools require staff authentication and the relevant permissions. Record searches are permission-filtered.

The AI authorization service and backend guards are authoritative. Hiding a tool in a client is not a security boundary.

Relevant implementation:
- `backend/src/modules/ai/tools/registry/ai-tool.factory.ts`
- `backend/src/modules/ai/tools/`
- `backend/src/modules/ai/security/ai-authorization.service.ts`
- `backend/src/modules/ai/knowledge/services/ai-knowledge-resolver.service.ts`

## Safety, knowledge and operational controls

AI access can be configured for guest/customer access and staff roles. Redis-backed throttling limits request pressure. Knowledge resolution is scoped to the requesting actor and the data they are permitted to access. Keep tool schemas narrow, validate all inputs, and enforce ownership/permission checks inside backend services.

The current tool set is not an unrestricted operations agent: do not describe it as able to issue refunds, arbitrarily change order status, or directly edit stock unless those capabilities are implemented and authorized separately.

## Configuration and verification

1. Configure the selected provider and its server-side credentials.
2. Select the provider/model in AI settings.
3. Configure which customer and staff roles may use the assistant.
4. Verify Redis and backend availability for throttling and streaming.
5. Test guest, customer and staff access independently, including cross-customer data isolation and staff permission boundaries.
6. Verify provider errors, throttling and stream interruption behavior.

Provider availability, model names and credential requirements depend on the configured provider. Never commit secrets.
