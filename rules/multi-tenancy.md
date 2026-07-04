# Multi-Tenancy

When a system serves multiple independent tenants (clients, brands, organizations) from
one deployment, tenant isolation is mandatory and cannot be an afterthought.

## Tenant Boundary

- Choose one primary tenant boundary entity (for example `Organization`) and name it
  consistently across the domain.
- Every business entity belongs to a tenant directly or through a parent entity.

## Rules

- Every business operation executes within the context of a tenant id.
- No operation may read or write data belonging to another tenant.
- The tenant id is required on every tenant-scoped record.
- Every tenant-scoped query is filtered by tenant id.
- Unique indexes for business identifiers include the tenant id, unless the identifier
  is globally unique by design.
- Never return data across the tenant boundary.

## Testing

Isolation is a security property, so it is tested explicitly:

- a request in tenant A's context must not be able to read or mutate tenant B's data;
- a cross-tenant access attempt returns not-found / forbidden, never another tenant's
  record.

## Related

- [Architecture Principles](architecture-principles.md)
- [Persistence and Data](persistence-and-data.md)
