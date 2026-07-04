# Go Service Overlay

Apply the language-agnostic core rules — especially
[Architecture Principles](../rules/architecture-principles.md),
[Hexagonal Architecture](../rules/hexagonal-architecture.md),
[Domain Layer Purity](../rules/domain-layer-purity.md), and
[Repository Ports](../rules/repository-ports.md) — in a Go service as follows.

## Package Layout

A hexagonal module maps naturally onto Go packages:

```text
internal/<module>/
  domain/        entities, value objects, domain errors — standard library only
  app/           use cases; depend on domain and on port interfaces
  ports/         interface definitions (repositories, clients, clock, ids)
  adapters/
    postgres/    repository implementations (pgx / sqlc / database/sql)
    http/        external client adapters
  delivery/
    http/        handlers (net/http, chi, echo, gin) — no business logic
cmd/<app>/       composition root: wire adapters to ports, start the server
```

## Ports And Adapters

- Ports are Go `interface`s. Following Go's "accept interfaces, return structs"
  convention, declare a port next to the use case that consumes it.
- Adapters are concrete structs that implement those interfaces; they own all
  `pgx` / `database/sql` / driver detail.
- Wire concrete adapters to ports only in `cmd/` (the composition root). No package-level
  singletons reaching into the database.

## Domain Purity

- `domain/` imports only the standard library and small pure helpers — no web framework,
  no ORM, no `pgx`, no JSON/DB struct tags on domain types.
- Keep JSON tags and column mapping on delivery/adapter DTO structs, not on domain types.
- Transport input validation (for example `go-playground/validator`, or explicit checks)
  lives at the HTTP boundary; business invariants live in the domain via constructors
  that return `error`. See [Domain Layer Purity](../rules/domain-layer-purity.md).

## Money

- Represent money as `int64` in minor units (or `math/big.Int` for assets exceeding the
  `int64` range) — never `float64`.
- Carry `Currency` and `Decimals` alongside the amount. See
  [Money Representation](../rules/money-representation.md).

## Persistence

- Migrations via a tool such as `goose` or `golang-migrate`; forward-only in production.
- Repository methods return domain types / defined structs, not raw driver rows.
- Redis only for cache, locks, rate limits, and temporary state.

## Validation Commands

Typical pre-completion checks (adapt per repo):

```text
go build ./...
go vet ./...
go test ./...
```

## Related

- [Repository Ports](../rules/repository-ports.md)
- [Multi-Tenancy](../rules/multi-tenancy.md)
- [Persistence and Data](../rules/persistence-and-data.md)
