# Project Roadmap

This roadmap tracks issue status, recommended order, and dependencies.

## Completed

1. [Issue 001 - Scaffold Package](completed/001-scaffold-package.md)
2. [Issue 002 - Define Public API](completed/002-define-public-api.md)

## In Progress

1. [Issue 003 - Add Settings Store](in-progress/003-add-settings-store.md)

## Planned By Recommended Sequence

### Phase 1 - Persistence

- [Issue 004 - Add Audit Log Store](planned/004-add-audit-log-store.md)

### Phase 2 - Local Infrastructure And Test Harness

- [Issue 005 - Enable Integration Tests](planned/005-enable-integration-tests.md)

### Phase 3 - Documentation And Readiness

- [Issue 006 - Document Current Architecture](planned/006-document-current-architecture.md)

## Recommended Next Issue

[Issue 004 - Add Audit Log Store](planned/004-add-audit-log-store.md)

The settings store is active. The audit log store is the next persistence component required before complete workflow tests.

## Dependencies

- Issue 004 depends on issue 003.
- Issue 005 should run after local infrastructure is documented.
- Issue 006 should be updated after persistence contracts stabilize.
