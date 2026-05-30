# AI Implementation Rules

## Scope Control

AI agents must:

- implement only the requested issue
- avoid unrelated refactoring
- avoid opportunistic improvements
- avoid modifying unrelated files

## Architecture Control

AI agents must not:

- introduce architectural changes
- introduce new design patterns
- introduce new abstractions
- introduce new dependencies

unless explicitly requested by the issue.

## Public API Protection

AI agents must not:

- change public contracts
- change exported APIs
- change DTOs

unless acceptance criteria explicitly require it.

## Dependency Rules

AI agents must not introduce:

- NestJS
- Prisma
- TypeORM
- dependency injection containers

unless explicitly requested.

## Testing Rules

If behavior changes:

- update tests
- keep existing tests passing

## Documentation Rules

If contracts change:

- update documentation
- update examples

## Ambiguity Handling

If issue requirements are unclear:

- stop implementation
- document ambiguity
- request clarification

## Preferred Strategy

Prefer:

- minimal scope
- smallest possible change
- smallest possible risk
