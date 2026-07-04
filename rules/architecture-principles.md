# Architecture Principles

These principles define the default architecture this playbook recommends. They are
**language- and framework-agnostic**: they hold the same for a Go service, a Node.js
service, or any other stack. The concrete way to satisfy them on a given stack lives
in an [overlay](../README.md#overlays).

Adopt these first, then add the overlay for your stack.

## Core Principles

- **Modular Monolith First.** Start as a single deployable with clear internal module
  boundaries, not as microservices. Split a module into a separate service only when a
  concrete scaling, ownership, or deployment-isolation need appears — and record it as
  an [architecture decision](architecture-decision-rules.md).
- **Hexagonal inside modules.** Each significant domain module uses ports and adapters.
  See [Hexagonal Architecture](hexagonal-architecture.md).
- **Relational database is the source of truth.** Business-critical state lives in a
  durable, transactional store (PostgreSQL by default). See
  [Persistence and Data](persistence-and-data.md).
- **The cache/lock store is not a source of truth.** Redis (or an equivalent) is used
  only for cache, locks, rate limits, and temporary state — never as the only home for
  business-critical records.
- **API First.** Every key workflow is available through a documented API contract
  alongside (or before) any UI.
- **SDK / Integration First.** Integration must be fast for an external developer
  without lengthy support.
- **Explicit boundaries over convenience.** Prefer clear module and layer boundaries
  even when a shortcut is cheaper in the short term.

## Dependency Direction

Dependencies point inward, toward the domain:

```text
delivery (controllers / handlers / CLI)
        │  depends on
        ▼
application (use cases)
        │  depends on
        ▼
domain (entities, value objects, invariants)
        ▲
        │  implemented by
adapters (db, http clients, queues, storage) ── depend on ports, not the reverse
```

- The domain depends on nothing outside itself.
- The application depends on the domain and on **ports** (interfaces), never on
  concrete infrastructure.
- Adapters depend on ports and on the outside world (frameworks, drivers, SDKs).

## Layer Responsibilities

- **Delivery** (HTTP controllers, message handlers, CLI): translate transport ↔
  application calls. No business logic.
- **Application** (use cases / services): orchestrate business flow, coordinate ports.
  No transport or persistence detail.
- **Domain** (entities, value objects, domain services): business rules and invariants.
  No framework, ORM, or transport dependency. See
  [Domain Layer Purity](domain-layer-purity.md).
- **Adapters** (repositories, external clients, queues, storage): implement ports; own
  all framework/driver/SQL detail.

## When To Change Architecture

Architecture changes are never made silently inside a feature issue. They require a
dedicated decision — see [Architecture Decision Rules](architecture-decision-rules.md).

## Related

- [Hexagonal Architecture](hexagonal-architecture.md)
- [Domain Layer Purity](domain-layer-purity.md)
- [Repository Ports](repository-ports.md)
- [Multi-Tenancy](multi-tenancy.md)
- [Money Representation](money-representation.md)
- [Persistence and Data](persistence-and-data.md)
