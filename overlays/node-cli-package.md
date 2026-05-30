# Node CLI Package Overlay

Use this overlay for Node.js packages that expose command-line tools.

## bin

- Put public command entrypoints in `bin/`.
- Keep command entrypoints thin.
- Delegate behavior to production source modules.

## scripts

- Put local development and maintenance tools in `scripts/`.
- Do not publish local-only scripts unless intentionally part of the package.
- Keep scripts safe for development usage.

## CLI Commands

- Document command names, arguments, exit codes, and examples.
- Keep output stable when other tools consume it.
- Avoid real production side effects by default in examples and smoke checks.

## Local Dev Tools

- Provide safe local commands for smoke checks and setup.
- Keep credentials out of scripts and examples.
- Prefer explicit environment variables over hidden configuration.
