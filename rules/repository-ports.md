# Repository Ports

Persistence is reached only through repository ports. This keeps the application
independent of the database and ORM and preserves hexagonal boundaries.

## Rule

Application use cases access persistence **only** through a repository port (interface):

```text
application  →  repository port  →  (adapter)  →  database
```

The use case knows the contract, not the implementation.

## Forbidden In The Application Layer

Direct use of, or imports of:

- the ORM client / query builder;
- raw SQL;
- database-specific access APIs;
- database connection or session objects.

```text
application → orm         (forbidden)
application → sql         (forbidden)
application → database    (forbidden)
```

Any database access outside an adapter is an architecture violation. There are no
exceptions; if you think you need one, it is an
[architecture decision](architecture-decision-rules.md), not a feature.

## Responsibilities

**Repository (adapter)** does only:

- persistence and data access;
- mapping between the persistence model and the module's contracts.

It must not contain business logic, contain transport logic, perform business
validation, or make business decisions in place of a use case.

**Use case** does:

- business flow and rules orchestration;
- coordinating several ports;
- reacting to business errors.

It must not know which database or ORM is used, or how the adapter is implemented.

## Contract At The Boundary

- The application depends on the port/interface.
- The adapter depends on the ORM/driver and database.
- Repositories return module-contract types (domain objects or defined structures), not
  ORM-specific rows leaking outward.

## Wiring

Each use case receives its repository ports through explicit construction / dependency
injection — never by importing a concrete adapter.

## Related

- [Hexagonal Architecture](hexagonal-architecture.md)
- [Architecture Principles](architecture-principles.md)
- [Persistence and Data](persistence-and-data.md)
