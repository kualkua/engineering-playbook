# Persistence and Data

Rules for durable state. Database-agnostic in spirit; PostgreSQL is the default source
of truth.

## Source Of Truth

- A durable, transactional relational store is the source of truth (PostgreSQL by
  default).
- A cache/lock store (for example Redis) must never be the only home for
  business-critical records.

## Schema Changes

- All schema changes go through migrations.
- Avoid destructive migrations without explicit approval.
- Keep migrations forward-only in production unless a rollback path is designed.

## Indexes

- Add indexes for the lookup paths used by critical flows (hot reads, foreign keys,
  filters, date-range reporting).
- Composite / unique indexes for tenant-scoped identifiers include the tenant id — see
  [Multi-Tenancy](multi-tenancy.md).

## Idempotency

- Writes that can be retried (for example conversion, payment, or webhook ingestion)
  must be idempotent.
- Enforce idempotency with a durable unique constraint over the correct scope (for
  example tenant + provider + external event id), not with an in-memory check.

## Money

Monetary columns are integers in minor units with an accompanying currency and scale —
see [Money Representation](money-representation.md).

## Auditing

Important admin or system actions that affect money, tenants, credentials, keys, or
external delivery should be auditable.

## Related

- [Architecture Principles](architecture-principles.md)
- [Repository Ports](repository-ports.md)
- [Multi-Tenancy](multi-tenancy.md)
- [Money Representation](money-representation.md)
