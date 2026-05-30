# Issue 004 - Add Audit Log Store

Status: Planned
Priority: Medium
Created At: 2026-01-01
Completed At: N/A

## Context

The application needs durable audit records so important operations can be reviewed later.

## Scope

- Add an audit log store.
- Persist actor, action, target, timestamp, and metadata.
- Support lookup by target id.

## Acceptance Criteria

- Audit records can be created.
- Audit records can be queried by target id.
- Records are stored with stable timestamps.
- Tests cover creation and lookup behavior.

## Implementation Notes

- Keep business decisions outside the persistence adapter.
- Use parameterized queries for database writes.
- Keep metadata serialization explicit.

## Test Expectations

- Add unit tests for mapping behavior.
- Add integration tests if a real database adapter is implemented.

## Additional Constraints

- Do not change unrelated public APIs.
- Do not introduce unrelated refactoring.

## Validation

```text
npm run typecheck
npm run test
npm run build
```

## Expected Deliverables

- implementation
- tests
- documentation updates if usage changes

## Affected Files

N/A

## Completion Summary

N/A
