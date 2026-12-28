# AGENTS.md — Numou Messaging

## Mission and ownership
Build a reusable, domain-neutral conversation and messaging capability. Messaging owns conversations, participants, durable messages, message-level lifecycle/receipts, and optional conversation features. It does not own notification delivery, canonical identity, tenant lifecycle, authentication/authorization policy, blob storage infrastructure, or the platform event bus.

## Before changing code
1. Read README.md, docs/ARCHITECTURE.md, docs/ROADMAP.md, and the relevant Numou Core ownership/contract documents.
2. Inspect actual Numou Core public APIs, Maven reactor conventions, and existing capability implementations before adding dependencies or artifacts.
3. Inventory any source being extracted or reused; do not assume a similarly named module or API exists.
4. Keep each milestone cohesive and update architecture/roadmap documentation when public contracts or ownership change.

## Architecture rules
- Treat a capability as a business boundary, not automatically a microservice or deployment unit.
- Keep domain/application code framework-, database-, broker-, transport-, serialization- and vendor-neutral.
- Preserve inward dependency direction: domain -> application contracts/ports; adapters and persistence depend inward.
- Use canonical Numou Identity, Tenancy, Security, Event/Reliability, Document/Storage and Foundation contracts. Do not duplicate identity, tenant context, authorization, event bus, shared primitives or blob storage.
- Never depend on Notification internals or persistence. Notification is an optional downstream consumer of Messaging events.
- Do not make message creation synchronously depend on push/email/SMS or any Notification provider.
- Keep conversation/message state canonical in Messaging. Realtime delivery is an acceleration path, not durable history.
- Enforce tenant scope and authorization on every conversation/message read and mutation. A conversation/message ID is not authorization.
- Use stable idempotency scopes for message creation and participant commands. Define ordering and cursor semantics explicitly; do not assume wall-clock timestamps provide total order.
- Use durable outbox/inbox or canonical Numou Reliability contracts for externally visible events. State changes and outbox append must share the required transaction boundary.
- Design for at-least-once event delivery and idempotent consumers; never claim exactly-once network delivery.
- Treat edits, deletion, retention, moderation and legal hold as explicit lifecycle policies. Do not silently mutate history or promise irreversible erasure where backups/retention constraints prevent it.
- Model attachments as authorized references to host-managed storage. Do not store arbitrary binary content in conversation tables.
- Keep presence and typing ephemeral/best-effort and separate from durable message history.
- Do not assume end-to-end encryption, server-side search, moderation, previews or AI processing can all be enabled together. Document explicit capability and privacy trade-offs before implementing them.

## Notification integration
- Publish versioned, privacy-minimized Messaging-owned events through canonical Numou Event/Reliability contracts.
- Notification adapter/dependency is optional and one-way by default.
- Do not copy full message bodies or attachment bytes into notification events.
- Do not equate Notification inbox read state or provider delivery/read receipts with Messaging message read state.
- Agree event schema, recipient-resolution and safe-preview policy with Notification before publishing a stable contract.

## Quarkus and Java baseline
- Target Java 21 and Quarkus 4.0.2, aligned with Numou Core's shared numou-parent.
- Inherit tech.kayys.numou:numou-parent:0.1.0-SNAPSHOT; do not inherit the Core reactor aggregator or create a competing BOM/parent.
- Audit Quarkus 4, Jakarta, Jackson, Vert.x, JDBC and observability compatibility before changing APIs.
- Keep Quarkus/CDI/REST types out of domain/application contracts.
- Never claim a build/test passed unless the command was executed and the result observed.

## Security and privacy
- Resolve tenant and principal context from verified host Security/Tenancy contracts, not caller-supplied IDs or unverified headers.
- Delegate authorization decisions to Numou Security; do not create a Messaging-local role/permission system.
- Check membership and resource-level permissions on every operation, including attachment access, search, exports and event consumption.
- Minimize message content in logs, traces, metrics and events. Never log credentials, access tokens, private attachment URLs or encryption keys.
- Define retention, export, deletion, legal hold, moderation and data-residency policies before production claims.
- Treat provider/websocket connections as untrusted; authenticate, authorize, rate-limit and validate every command.

## Reliability and concurrency
- Persist message state before emitting realtime hints or external events.
- Use stable message IDs, per-conversation ordering/cursors and idempotency keys.
- Handle duplicate, delayed and out-of-order events.
- Use optimistic concurrency/version checks for conversation membership and mutable message metadata.
- Bound fan-out, pagination, payload sizes, attachment counts and retry behavior.
- Define recovery and operator-visible failure handling for durable delivery work.

## Tests and quality gates
- Domain tests cover conversation invariants, membership, ordering, idempotency, edits/tombstones, read cursors and authorization inputs.
- Persistence integration tests cover tenant isolation, concurrent message creation, cursor stability, transaction/outbox atomicity and restart recovery.
- Adapter tests cover authentication, authorization, payload validation, rate limits, duplicate events and connection lifecycle.
- Contract tests cover versioned event compatibility and optional Notification integration.
- Use deterministic fakes in CI; live external services and credentials must be separately gated.
- Test the relevant Maven reactor on Java 21 and Quarkus 4.0.2. Record exact commands and results.

## Documentation
Keep README concise. Put architecture decisions, contracts, security/privacy decisions, operations and milestone details under docs/. Update the Numou Core capability catalog and ownership matrix through a separate reviewed change when this capability is formally registered.
