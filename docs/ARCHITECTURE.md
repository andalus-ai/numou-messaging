# Numou Messaging Architecture

## 1. Purpose and status

Messaging is a reusable Numou capability for durable conversations and messages. It may be embedded in a modular monolith or exposed through a remote API/event contract. Deployment topology is selected by the host and does not change ownership.

This is an initial architecture baseline. It does not assert that source code, APIs, persistence, adapters or production operations are implemented.

## 2. Ownership boundaries

### Messaging owns
- conversation identity, lifecycle and settings;
- participant membership and participant-level conversation state;
- direct and group conversation semantics;
- durable message creation and history;
- message revision/edit and tombstone/deletion policy;
- replies, threads and reactions;
- message-level delivery/read receipts and read cursors;
- attachment metadata and authorized storage references;
- optional presence, typing, search and moderation capabilities.

### Messaging does not own
- canonical person/organization/principal identity or tenant lifecycle;
- authentication, authorization policy, credentials, cryptographic key management or secret storage;
- notification inbox, notification preferences, push/email/SMS delivery or provider routing;
- generic event transport, broker lifecycle or platform outbox infrastructure;
- arbitrary binary/blob storage;
- CRM, support ticket, project, commerce or other business workflow lifecycle.

Business applications may associate a conversation with a business resource through an opaque, authorized context reference. Messaging must not become the owner of that resource's lifecycle.

## 3. Conceptual model

Core concepts:
- **Conversation**: tenant-scoped communication space with a stable ID, type, lifecycle state, settings and concurrency version.
- **Participant**: canonical subject reference plus conversation-specific membership, role/capabilities, join/leave state and read cursor.
- **Message**: immutable identity, conversation sequence, sender subject reference, creation time, content representation, status and idempotency reference.
- **Message revision**: explicit edit history where editing is permitted; preserve original author/time and revision audit according to policy.
- **Tombstone**: policy-governed deletion/redaction marker; do not silently rewrite history.
- **Reaction**: participant-scoped reaction to a message, with uniqueness and lifecycle rules.
- **Attachment reference**: opaque storage object reference plus safe metadata and authorization context; bytes live in host-managed storage.
- **Receipt/read cursor**: Messaging-owned evidence of message delivery/read state within the conversation, distinct from transport/provider receipts.
- **Conversation event**: versioned domain event published through Numou Event/Reliability.

Avoid one universal conversation model that assumes all direct, group, broadcast, support, system, or domain-linked conversations have identical semantics. Start with a small set of explicit conversation types and add extensions only when their invariants are understood.

## 4. Aggregate and transaction boundaries

Conversation membership and message history have different concurrency characteristics. Define aggregate boundaries deliberately:
- Conversation commands enforce lifecycle and membership invariants with optimistic versioning or equivalent concurrency control.
- Message creation must verify active membership and authorization at the application boundary.
- Message ordering uses a persisted per-conversation sequence or equivalent monotonic cursor. Wall-clock timestamps alone do not establish a total order.
- Message idempotency is scoped to tenant, conversation, sender and client command key (or another explicitly documented stable scope).
- Message persistence and required outbox append share the canonical transaction boundary.
- Reactions and read cursors must be bounded and independently updateable without rewriting message history.

Do not hold a database transaction open while waiting for WebSocket delivery, external services, attachment uploads or Notification.

## 5. Message lifecycle and ordering

The first implementation should define:
- accepted/persisted message state;
- edit/revision and tombstone policy;
- moderation/withheld state where required;
- participant read cursor semantics;
- optional per-device synchronization cursors;
- retention and legal-hold behavior.

Use a stable message ID and monotonic conversation sequence for pagination and synchronization. Cursor pagination should remain stable when new messages arrive. Define behavior for messages created concurrently, participant removal, conversation archival, retries and delayed events.

Do not equate:
- accepted by Messaging with delivered to every connected device;
- delivered to a socket with read by a participant;
- Notification inbox read with message read;
- push provider read/open observations with Messaging read receipts.

## 6. Realtime and synchronization

Realtime transports (WebSocket, SSE or another host adapter) are optional delivery accelerators.

- Persist a message before publishing a realtime event.
- A client reconnects using a durable conversation/message cursor and fetches missed records from the canonical API.
- Realtime event delivery may be duplicated, delayed or lost; clients deduplicate by stable message ID/sequence.
- Authenticate the connection and authorize every conversation subscription and command.
- Enforce connection, subscription, fan-out, payload and command-rate limits.
- Presence and typing are ephemeral, bounded, best-effort signals with explicit privacy settings and expiry.
- Do not use an open socket as proof of current authorization; revalidate membership/policy on relevant operations and lifecycle changes.

## 7. Attachments

Messaging owns attachment association and access policy, not blob storage infrastructure.

- Upload/download flows use a host-provided storage capability and short-lived authorized access mechanism.
- Store opaque object references and validated metadata, not public permanent URLs.
- Verify tenant, conversation membership and message access before issuing or resolving an attachment reference.
- Define scanning, content-type validation, size/count limits, retention, deletion and legal-hold behavior.
- Do not leak attachment URLs or storage credentials into events, logs or notification previews.

## 8. Events and integration

Publish versioned events through canonical Numou Event/Reliability contracts. Initial candidate event families include:
- conversation created/updated/archived;
- participant joined/left/role changed;
- message created/edited/tombstoned;
- message read cursor advanced.

Events must carry stable event identity, schema version, tenant/correlation context and opaque resource references. Include only fields required by authorized consumers. Message bodies and attachment bytes are not default event fields.

### Notification integration

Notification is an optional downstream consumer:
- Messaging commits its message and outbox event without waiting for Notification.
- Notification decides whether and how to alert participants.
- A safe preview is an explicit policy output, not a default copy of the message body.
- Conversation/message links are references, not bearer authorization tokens.
- Notification inbox and channel delivery state remain separate from Messaging conversation/message state.

The exact event schema and safe-preview policy require joint review before a stable public contract is published.

## 9. Security, privacy and compliance

- Tenant context and principal identity come from verified Numou platform contracts.
- Every read/write/search/export/attachment operation enforces tenant isolation, membership and resource authorization.
- Participant IDs and resource IDs are not authorization credentials.
- Apply rate limits, abuse controls, blocking/reporting policy and moderation hooks where enabled.
- Minimize content in logs, traces, metrics and events.
- Retention, export, deletion, legal hold, data residency and backup behavior must be explicit and testable.
- Encryption at rest is supplied by host/platform storage controls. End-to-end encryption is a separate architectural capability with explicit consequences for search, moderation, previews, recovery and multi-device key management; do not claim E2EE until designed and independently verified.

## 10. Optional capabilities

Keep these independently selectable rather than mandatory in the core:
- realtime WebSocket/SSE adapters;
- presence and typing;
- reactions and threaded replies;
- attachment integration;
- full-text/search indexing;
- moderation and abuse reporting;
- end-to-end encryption;
- AI summaries, translation or assistance.

AI features must be opt-in, authorization-aware and subject to tenant policy; they must not silently export private content to external services.

## 11. Deployment and module boundaries

Support:
- embedded capability in a standalone application;
- modular monolith composition;
- distributed service deployment behind versioned APIs/events.

A suggested Maven artifact split after source and contract inventory:
- messaging-domain;
- messaging-application;
- messaging-persistence-jdbc (or another host-selected persistence adapter);
- messaging-adapter-quarkus;
- messaging-adapter-numou-security;
- messaging-adapter-numou-event;
- optional messaging-adapter-realtime;
- optional messaging-adapter-storage;
- optional messaging-adapter-search;
- messaging-bom only if independent dependency alignment is justified by Numou Core conventions.

Do not create all artifacts before their contracts and actual implementation needs are verified. The shared Numou parent/BOM remains authoritative for platform dependency versions.
