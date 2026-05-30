# Issue Classification

Use these categories to set issue scope, deliverables, and validation expectations.

## Implementation

Examples:

- Add a database-backed store
- Add an API endpoint
- Add a command handler

Expected deliverables:

- production implementation
- tests for changed behavior
- documentation updates when contracts or usage change

Expected validation:

- typecheck
- unit tests
- build
- integration or end-to-end tests when infrastructure or complete flows are affected

Expected scope:

- one clear behavior or adapter change
- no unrelated refactoring
- no silent architecture changes

## Research

Examples:

- Observability Strategy
- Retention Strategy

Expected deliverables:

- findings
- recommendation
- open questions
- follow-up implementation issues when needed

Expected validation:

- manual review of referenced docs and assumptions
- no runtime tests unless executable examples or code are changed

Expected scope:

- discovery and decision support
- no production implementation unless explicitly included

## Architecture

Examples:

- Registry design
- Transaction support

Expected deliverables:

- documented decision
- affected boundaries and contracts
- migration or rollout plan
- follow-up implementation issues

Expected validation:

- review against architecture docs
- update decisions log when the decision is accepted
- typecheck or tests only if interface stubs or code are changed

Expected scope:

- architecture decision and planning
- no production implementation unless explicitly requested

## Documentation

Examples:

- README
- Architecture docs

Expected deliverables:

- documentation updates
- updated links and examples

Expected validation:

- manual link and path review
- typecheck only when code examples require it

Expected scope:

- docs only
- no product behavior changes

## Maintenance

Examples:

- Dependency updates
- CI improvements

Expected deliverables:

- maintenance change
- validation proving the maintenance change works
- documentation updates when workflows change

Expected validation:

- affected CI or package command
- typecheck
- tests
- build when package output can be affected

Expected scope:

- repository health and tooling
- no feature work
- no unrelated architecture changes
