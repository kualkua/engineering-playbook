# Scripts Architecture

Use this rule to decide whether code belongs in scripts, public command entrypoints, or production source.

## scripts

Scripts are for developer and maintenance utilities only.

Allowed examples:

- seed development data
- reset local data
- run a smoke check
- create test data

Scripts may call public APIs from production source, but they must not duplicate domain or application logic. If a script needs business behavior, move that behavior into production source and call it from the script.

Scripts must be safe for local and development usage. They must not contain real credentials, secrets, or production-only values.

Scripts should not be exported as public package APIs.

## bin

Use public command entrypoints for user-facing CLIs.

CLI entrypoints should be thin wrappers around production code. Keep argument parsing and process output in command entrypoints; keep behavior in production source.

## src

Production source is for domain logic, application workflows, ports, adapters, and composition roots.

## Published Package Contents

Published packages should include only necessary runtime files. Do not include local-only scripts unless there is an explicit package reason.
