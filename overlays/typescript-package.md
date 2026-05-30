# TypeScript Package Overlay

Use this overlay for npm packages written in TypeScript.

## Package Boundaries

- Keep package exports intentional and documented.
- Avoid exporting internals by default.
- Keep generated build output separate from source.

## Build Output

- Exclude tests, fixtures, and local helpers from published output.
- Verify declaration files match intended public contracts.
- Run package dry-run checks before publishing when available.

## Configuration

- Document required environment variables.
- Provide safe example values when configuration is needed.
- Never publish real credentials or local machine files.

## Validation

- Run typecheck.
- Run tests.
- Run build.
- Review package contents before release.
