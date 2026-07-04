# Domain Layer Purity

The domain layer holds business rules and invariants. It must stay independent of
frameworks, transport, and persistence so the same rules survive a framework or
database change and remain trivially testable.

This is language-agnostic; the framework and library names differ per stack (see the
overlays), the rule does not.

## The Domain Must Not Depend On

- web frameworks and their decorators/annotations;
- DI containers;
- ORMs or database drivers;
- transport/serialization libraries;
- schema/validation libraries used for transport input (for example `class-validator`,
  `class-transformer`, `zod`, or their equivalents in other languages).

If a domain type imports any of the above, that is an architecture violation.

## Validation Lives In Three Places

- **Delivery boundary** — validates *input shape*: required fields, types, length,
  format, and transformation of the request payload. Use the stack's transport
  validation tools here (see the overlay).
- **Domain** — validates *business invariants* via value objects and domain errors.
  This is authoritative and must not rely on boundary validation alone.
- **Persistence** — enforces only *infrastructure constraints*: uniqueness, foreign
  keys, nullability, indexes. These do not replace domain validation.

Mixing these roles — business rules in DTOs, or relying on database constraints for
invariants — is an architecture violation.

## Value Objects And Invariants

- Model domain concepts as value objects that protect their own invariants at
  construction.
- An invalid value must produce an explicit domain error, not silent normalization
  (unless a business rule defines that normalization).
- Entities enforce invariants across their fields; they are not anemic bags of setters.

Illustrative (pseudocode; the shape is the same in Go or TypeScript):

```text
OrganizationSlug.create(value):
    if not SLUG_REGEX.matches(value):
        raise InvalidOrganizationSlugError(value)
    return OrganizationSlug(value)
```

Anti-pattern: attaching transport-validation annotations to a value object, or letting
a raw unvalidated string flow through the system as if it were a domain value.

## Related

- [Architecture Principles](architecture-principles.md)
- [Hexagonal Architecture](hexagonal-architecture.md)
- [Repository Ports](repository-ports.md)
- The overlay for your stack (framework-specific validation tooling)
