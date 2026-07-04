# NestJS Service Overlay

Use this overlay for NestJS applications and services. It layers NestJS-specific
guidance on top of the language-agnostic core rules — read those first:
[Architecture Principles](../rules/architecture-principles.md),
[Hexagonal Architecture](../rules/hexagonal-architecture.md),
[Domain Layer Purity](../rules/domain-layer-purity.md),
[Repository Ports](../rules/repository-ports.md).

See also [TypeScript Style](../rules/typescript-style.md).

## Modules

- Keep modules organized by feature or boundary.
- Keep module imports explicit.
- Avoid hiding cross-boundary behavior in global modules.

## Providers

- Keep injectable classes focused on one responsibility.
- Keep framework decorators out of pure domain code (see Domain Layer Purity).
- Use interfaces or injection tokens where they clarify boundaries.

## DI Container Boundaries

- Keep container wiring in module files (the composition root).
- Keep business logic independent from bootstrap details.
- Avoid service locator patterns.

## Ports And Adapters In Nest

- Declare repository/client ports as an `interface` plus an injection token
  (`Symbol` / `const`).
- Bind the token to a concrete adapter in the module `providers`.
- Use cases receive the port via `@Inject(TOKEN)`, never the concrete class:

```ts
constructor(
  @Inject(ORGANIZATION_REPOSITORY)
  private readonly organizationRepository: OrganizationRepository,
) {}
```

## Validation

Transport-boundary validation only (see Domain Layer Purity for the three-place rule):

- Use `class-validator` / `class-transformer` / `ValidationPipe` **only** in `dto/` and
  `controllers/`.
- Never place these decorators on entities or value objects.
- Domain invariants are enforced by value objects and domain errors, not DTO decorators.

## Persistence (Prisma / TypeORM)

- Prisma / TypeORM live only in repository adapters.
- The application layer never imports `PrismaService`, the Prisma client, or raw SQL —
  see [Repository Ports](../rules/repository-ports.md).
- ORM constraints (unique, foreign key, nullability, indexes) are infrastructure only;
  they do not replace domain validation.

## Money

- Represent money as native `bigint` in minor units; carry currency and decimals. See
  [Money Representation](../rules/money-representation.md).

## Application Bootstrap

- Keep bootstrap code small.
- Configure logging, validation, and lifecycle hooks explicitly.
- Keep environment loading documented and testable.

## Validation Commands

```text
npm run typecheck
npm run test
npm run build
```
