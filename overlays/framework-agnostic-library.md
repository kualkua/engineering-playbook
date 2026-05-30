# Framework-Agnostic Library Overlay

Use this overlay for libraries that must remain independent from application frameworks.

## Core Rules

- Do not require framework dependencies in core code.
- Keep lifecycle ownership outside the library.
- Expose explicit public APIs.
- Keep framework wiring in composition roots or adapters.

## Architecture

- Use ports and adapters for infrastructure boundaries.
- Keep domain and application logic independent from transport, storage, and framework details.
- Keep public API boundaries stable and documented.

## Validation

- Build package output.
- Verify public exports.
- Ensure framework packages are not pulled into core runtime dependencies.
