# Numou Messaging

Numou Messaging is the reusable, domain-neutral conversation and messaging capability for Numou applications.

## Mission

Own durable conversations and messages across direct, group, and system-mediated communication use cases. Support embedded, modular-monolith, and independently deployed compositions through stable public contracts.

Messaging is not a notification delivery engine. It owns conversation and message semantics; Numou Notification may optionally alert participants about new messages through push, email, SMS, in-app notification, or other channels.

## Ownership

Messaging owns:
- conversation and participant lifecycle;
- direct and group conversation semantics;
- message creation and durable message history;
- message edits, deletion/tombstone policy and moderation state;
- message-level attachments and references;
- threading, replies and reactions;
- message delivery/read receipts within conversations;
- conversation-level mute/archive/pin preferences where these are conversation semantics;
- presence and typing indicators as optional capabilities;
- message search/indexing contracts, subject to authorization and retention policy.

Messaging does not own:
- canonical person, organization, tenant or principal identity;
- authentication, authorization policy, credentials or secret management;
- notification inbox, push/email/SMS delivery orchestration or notification preferences;
- the platform event bus or generic broker;
- business workflows, CRM activity, support ticket lifecycle or marketing campaigns;
- arbitrary file/blob storage infrastructure (it owns attachment metadata and access contracts, while storage is supplied by a platform capability).

## Integration boundaries

- Numou Identity supplies canonical subject references.
- Numou Tenancy supplies tenant context and isolation contracts.
- Numou Security supplies authentication and authorization decisions.
- Numou Document/Storage capabilities may provide attachment storage where available.
- Numou Event/Reliability supplies durable event publication and consumption contracts.
- Numou Notification is an optional downstream consumer of Messaging events. Messaging must remain functional without Notification.

Do not depend on Notification's internal classes, persistence tables, provider adapters or database. Do not duplicate its inbox or delivery lifecycle.

## Platform baseline

- Target Java 21 and Quarkus 4.0.2, aligned with Numou Core.
- Inherit the canonical tech.kayys.numou:numou-parent:0.1.0-SNAPSHOT from Numou Core; do not create a competing parent or independently pin the Quarkus BOM.
- Keep domain and application contracts framework-neutral.
- Confirm current Numou Core contracts and actual repository build conventions before adding dependencies or source modules.

## Architecture and contributor guidance

- [Architecture](docs/ARCHITECTURE.md)
- [Roadmap](docs/ROADMAP.md)
- [Contributor and agent rules](AGENTS.md)

## Status

This repository is being initialized. The documents describe the intended ownership and target architecture; they do not claim source migration, working APIs, successful builds, or production readiness.
