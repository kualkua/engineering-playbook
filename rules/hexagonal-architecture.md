# Hexagonal Architecture

Use hexagonal (ports and adapters) architecture inside domain modules where it improves
boundaries and testability. It is language-agnostic — the same layering applies to a Go
package layout or a Node.js module.

## Rules

- Delivery entry points (HTTP controllers, message/queue handlers, CLI commands) must
  not contain business logic.
- Business workflows belong in application services / use cases.
- Domain logic must not depend on web frameworks, DI containers, ORMs, or other
  infrastructure libraries.
- Repositories, external API clients, queues, SDK clients, and storage implementations
  are **adapters**.
- The application layer depends on **ports** (interfaces), not on concrete
  infrastructure.
- Validation of the transport payload happens at the delivery boundary; business
  invariants are enforced in the domain. See [Domain Layer Purity](domain-layer-purity.md).
- Keep persistence mapping (storage row ↔ domain model) inside adapters, out of
  business decisions.

## Ports

A **port** is an interface owned by the inside (application/domain) and implemented by
the outside (adapter).

- **Driven ports** (outbound): repository, clock, id generator, event publisher,
  external client. Named by the application, implemented by an adapter.
- **Driving ports** (inbound): the use-case interface the delivery layer calls.

Ports are expressed in whatever the language offers — a Go `interface`, a TypeScript
`interface` or abstract class, etc. The rule is the same: the application names the
contract, the adapter fulfills it.

## Where To Apply

Apply hexagonal boundaries firmly to the core, high-value, high-change parts of the
system. Do not over-engineer trivial CRUD.

Protect with clear boundaries:

- the transactional core of the product;
- money / accounting flows;
- anything integrated with external systems (webhooks, postbacks, SDK-facing flows);
- anything where correctness under concurrency matters.

## Module Zoning (optional, larger systems)

When one domain module is consumed by multiple delivery audiences (for example a
partner API, an internal cabinet, and a backoffice), keep a thin per-audience delivery
layer on top of the shared domain core and enforce:

- **Domain ⊥ delivery:** the domain core must never import from a delivery zone.
- **Zone isolation:** delivery zones must not import from each other; each is
  self-contained.
- **Public surface only:** delivery reaches the domain only through its published
  surface (the module barrel, `application`, `domain`, `dto`, `ports`, and the zonal
  security guards) — never through internal repositories, queries, or infrastructure.

Enforce these with a CI boundary check, not by convention alone.

## Related

- [Architecture Principles](architecture-principles.md)
- [Domain Layer Purity](domain-layer-purity.md)
- [Repository Ports](repository-ports.md)
