# NestJS Service Overlay

Use this overlay for NestJS applications and services.

## Modules

- Keep modules organized by feature or boundary.
- Keep module imports explicit.
- Avoid hiding cross-boundary behavior in global modules.

## Providers

- Keep injectable classes focused on one responsibility.
- Keep framework decorators out of pure domain code when possible.
- Use interfaces or tokens where they clarify boundaries.

## DI Container Boundaries

- Keep container wiring in module files.
- Keep business logic independent from bootstrap details.
- Avoid service locator patterns.

## Application Bootstrap

- Keep bootstrap code small.
- Configure logging, validation, and lifecycle hooks explicitly.
- Keep environment loading documented and testable.
