# Engineering Playbook

Reusable engineering standards for human and AI-assisted software delivery.

This repository contains generic rules, templates, examples, and project-type overlays. Projects should adopt the generic rules first, then add overlays that match their architecture and delivery model.

The architecture rules are **language- and framework-agnostic** — the same principles
(modular monolith, hexagonal boundaries, domain purity, repository ports, money as
integers, tenant isolation) apply whether the service is written in Go, Node.js, or
another stack. Stack-specific detail lives in [overlays](#overlays).

## Structure

```text
engineering-playbook/
  rules/
  templates/
  examples/
  overlays/
  README.md
```

## Rules

### Architecture (language-agnostic)

- [Architecture Principles](rules/architecture-principles.md)
- [Hexagonal Architecture](rules/hexagonal-architecture.md)
- [Domain Layer Purity](rules/domain-layer-purity.md)
- [Repository Ports](rules/repository-ports.md)
- [Multi-Tenancy](rules/multi-tenancy.md)
- [Money Representation](rules/money-representation.md)
- [Persistence and Data](rules/persistence-and-data.md)

### Workflow & Governance

- [AI Implementation Rules](rules/ai-implementation-rules.md)
- [Issue Management](rules/issue-management.md)
- [Implementation Workflow](rules/implementation-workflow.md)
- [Architecture Decision Rules](rules/architecture-decision-rules.md)
- [Issue Classification](rules/issue-classification.md)

### Engineering Practices

- [Testing Architecture](rules/testing-architecture.md)
- [Scripts Architecture](rules/scripts-architecture.md)

### Language-Specific

- [Comments](rules/comments.md) — Go-style comment conventions (TypeScript)
- [TypeScript Style](rules/typescript-style.md) — applies to TypeScript / Node.js projects

## Templates

- [Implementation Issue Template](templates/implementation-issue-template.md)
- [Architecture Issue Template](templates/architecture-issue-template.md)
- [Research Issue Template](templates/research-issue-template.md)
- [ADR Template](templates/adr-template.md)

## Examples

- [Roadmap Example](examples/roadmap-example.md)
- [Issue Example](examples/issue-example.md)
- [Research Issue Example](examples/research-issue-example.md)
- [ADR Example](examples/adr-example.md)

## Overlays

Overlays add project-type-specific rules on top of the generic playbook.

- [Framework-Agnostic Library](overlays/framework-agnostic-library.md)
- [TypeScript Package](overlays/typescript-package.md)
- [NestJS Service](overlays/nestjs-service.md)
- [Node CLI Package](overlays/node-cli-package.md)
- [Go Service](overlays/go-service.md)

## Adoption

1. Copy or link the relevant rules into a project.
2. Choose one or more overlays.
3. Add project-specific local rules for domain constraints.
4. Keep local exceptions explicit and documented.
5. Update the project roadmap when rule adoption changes delivery workflow.
