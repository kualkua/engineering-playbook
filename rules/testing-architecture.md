# Testing Architecture

Use a layered test strategy that keeps fast behavior tests separate from infrastructure and full workflow tests.

## Unit Tests

Unit tests should:

- be close to the code they test or follow the project's documented test layout
- avoid Docker and real infrastructure
- avoid real network calls
- use fakes, stubs, or in-memory test doubles
- cover domain and application behavior directly

## Integration Tests

Integration tests should:

- live in a documented integration test location
- use local infrastructure when needed
- isolate test data
- avoid real external services
- use configurable endpoints and credentials
- skip with a clear message when required local infrastructure is unavailable

## End-To-End Tests

End-to-end tests should:

- exercise complete workflows through public entrypoints
- use local infrastructure and controlled test doubles
- assert externally meaningful behavior
- cover important failure paths when they are part of the contract

## Fixtures

Reusable test data should be static payloads or builders. Fixtures should not start infrastructure or perform I/O.

## Helpers

Reusable helpers may start local clients or test servers for integration and end-to-end tests. Unit tests should only depend on helpers that are purely in memory.

## Build Rules

Production build output must not include test files, fixtures, or local-only test helpers unless explicitly required by the package contract.
