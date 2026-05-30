# TypeScript Style

## General Style

- Write straightforward TypeScript with explicit names, small functions, early returns, and minimal hidden behavior.
- Prefer clear control flow over clever abstractions.
- Keep interfaces close to the code that consumes them.
- Keep core domain and application code independent from runtime frameworks unless the project overlay says otherwise.
- Return explicit status objects when an operation can be skipped without being exceptional.
- Throw typed errors when invalid input or infrastructure failures must stop the operation.
- Avoid broad refactors unless they directly support the task.

## Naming

- Use names that describe business behavior, not implementation trivia.
- Keep exported names stable and clear.
- Use explicit status strings or enums when state is part of the contract.

## Dependencies

- Add runtime dependencies only when the issue requires them.
- Prefer existing project dependencies and standard platform APIs.
- Document new dependencies in the issue completion summary.
