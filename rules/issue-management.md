# Issue Management

Use Markdown issues as a lightweight project management system.

## Directory Structure

Recommended structure:

```text
docs/issues/
  README.md
  planned/
  in-progress/
  completed/
```

Projects may use another path, but the path must be documented.

## Naming

Issue filenames should use this format:

```text
NNN-short-kebab-case-title.md
```

Keep issue titles short and action-oriented. One issue should describe one clear goal.

## Numbering

- Issue numbers are immutable.
- Never reuse issue numbers.
- Never renumber completed issues.
- New issues must use the next available number.
- Preserve historical numbering even when issue order changes.
- If an issue is canceled, keep its number reserved and document the reason.

## Status Directories

- Planned issues describe future work.
- In-progress issues describe active or blocked work.
- Completed issues describe finished work.
- Keep active work limited so the roadmap remains readable.

Move issue files between status directories when their status changes. Do not change the issue number when moving a file.

## Status Audit

Determine issue status from repository state, not assumptions.

- Use completed only when acceptance criteria are implemented or the issue was documentation-only and the requested documentation exists.
- Use in-progress for active work or partially completed work that is blocked.
- Use planned for future work that has not been implemented.
- If an issue is blocked, keep it in the active status and make the blocker visible.

## Template Use

Implementation issues must use [Implementation Issue Template](../templates/implementation-issue-template.md).

Missing required sections must be added before implementation starts.

## Roadmap Maintenance

The issue README or roadmap should list work by status and include dependencies. Update it whenever an issue is created, moved, completed, blocked, or canceled.
