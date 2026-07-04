# Implementation Workflow

Follow this workflow when implementing work tracked in issues.

Related governance:

- [AI Implementation Rules](ai-implementation-rules.md)
- [Architecture Decision Rules](architecture-decision-rules.md)
- [Issue Classification](issue-classification.md)

## How To Create A New Issue

- Choose the issue category using issue classification.
- Use the implementation issue template for implementation work.
- Keep one issue focused on one clear problem.
- Preserve immutable issue numbering.
- Put future work in the planned area.
- Update the roadmap with status, ordering, and dependencies.

## How AI Agents Should Execute Issues

- Read AI implementation rules before making changes.
- Confirm the issue has required template sections before implementation.
- Implement only the requested issue.
- Stop and request clarification if the issue is ambiguous.
- Do not introduce architecture changes unless the issue explicitly requests them and follows architecture decision rules.

## Before Starting Work

- Read the issue file.
- Validate that the scope is clear and still matches repository state.
- Confirm that implementation issues use the required template.
- Move the issue to the active status area.
- Set status to in progress.
- Update the roadmap.

## During Implementation

- Follow AI implementation rules.
- Update the issue if scope changes.
- Add or update tests for changed behavior.
- Follow project overlays and local rules.
- Follow the issue's additional constraints.

## Before Completion

Run the validation commands defined by the issue and project overlay. Each overlay
defines its own commands — for example:

```text
# Node.js:  npm run typecheck && npm run test && npm run build
# Go:       go vet ./... && go test ./... && go build ./...
```

Run integration or end-to-end tests when persistence, infrastructure, external integrations, migrations, or complete workflows are affected.

## Completing Work

- Set status to completed.
- Fill completed date.
- Fill completion summary.
- List affected files.
- Move the issue to completed status.
- Update the roadmap.

## If Blocked

- Keep the issue in the active status area.
- Set status to blocked.
- Document the blocker and next action in the issue file.
- Update the roadmap so the blocked state is visible.
