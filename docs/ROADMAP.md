# Numou Messaging Roadmap

This roadmap defines an incremental path. A checked architecture item means the target boundary is documented, not that runtime implementation exists.

## M0 — Repository and ownership foundation
- [x] Initialize repository mission and ownership.
- [x] Define explicit non-ownership of Notification, Identity, Tenancy, Security, Event/Reliability and Storage.
- [x] Add contributor/agent architecture and security guardrails.
- [x] Define initial domain architecture and optional capability boundaries.
- [ ] Register Messaging in Numou Core capability catalog and ownership matrix.
- [ ] Inventory any existing Messaging-related source/contracts in Numou Core and other repositories before extraction.

## M1 — Domain model and public application contracts
- [ ] Define conversation types and lifecycle invariants.
- [ ] Define participant membership, roles and authorization inputs.
- [ ] Define message identity, sequence/order, idempotency and revision/tombstone semantics.
- [ ] Define read cursors and receipt semantics, including multi-device behavior.
- [ ] Define attachment reference contract and storage adapter boundary.
- [ ] Add framework-neutral domain/application contracts and invariant tests.

## M2 — Durable persistence and event reliability
- [ ] Select persistence adapter based on Numou Core conventions and host requirements.
- [ ] Implement tenant-scoped conversation, participant, message and cursor persistence.
- [ ] Implement stable per-conversation ordering and cursor pagination.
- [ ] Integrate canonical Numou Reliability outbox/inbox contracts.
- [ ] Verify message commit and required event append atomicity.
- [ ] Test idempotency, concurrent creation, transaction rollback, tenant isolation and restart recovery.

## M3 — APIs and security integration
- [ ] Define versioned conversation/message APIs and error contracts.
- [ ] Integrate verified Numou Security principal/authorization context.
- [ ] Enforce membership and resource-level authorization for every operation.
- [ ] Add abuse controls, rate limits, payload limits and safe pagination.
- [ ] Test unauthorized, cross-tenant, removed-member and stale-membership scenarios.

## M4 — Realtime and multi-device synchronization
- [ ] Define transport-neutral realtime event contracts.
- [ ] Implement optional WebSocket adapter and/or SSE adapter based on host needs.
- [ ] Implement reconnect and durable cursor catch-up.
- [ ] Add bounded fan-out, backpressure, connection lifecycle and subscription authorization.
- [ ] Add optional presence/typing with expiry and privacy controls.
- [ ] Test duplicate, delayed, lost and out-of-order realtime events.

## M5 — Attachments, search and moderation extensions
- [ ] Integrate host-managed storage through opaque authorized references.
- [ ] Define scanning, size/type validation, retention and deletion behavior.
- [ ] Add optional search/indexing with authorization-aware query filtering.
- [ ] Add optional moderation/report/blocking contracts.
- [ ] Document search/moderation trade-offs if end-to-end encryption is later introduced.

## M6 — Notification integration
- [ ] Agree versioned Messaging-owned events with Numou Notification.
- [ ] Publish privacy-minimized message/conversation event contracts through Numou Reliability.
- [ ] Define safe preview policy and recipient-resolution behavior.
- [ ] Add optional Notification adapter/consumer contract tests.
- [ ] Verify Messaging works with Notification absent and Notification works with Messaging absent.

## M7 — Operations and production readiness
- [ ] Add metrics/tracing with content-safe, low-cardinality attributes.
- [ ] Define retention, export, deletion, legal-hold and backup/PITR runbooks.
- [ ] Add load, concurrency, abuse and failure-injection suites.
- [ ] Validate Java 21 / Quarkus 4 compatibility and independent Maven reactor build.
- [ ] Add CI, dependency/security scanning, release and compatibility policy.
- [ ] Record observed build/test evidence; do not infer readiness from documentation.

## Deferred until justified
- End-to-end encryption and multi-device key management.
- AI translation, summarization and assistant features.
- Federation/interoperability protocols.
- Large-scale broadcast/community channels.
- Advanced search, analytics and retention automation.
