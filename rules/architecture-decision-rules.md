# Architecture Decision Rules

Architecture changes must not be introduced inside ordinary implementation issues.

Examples:

- registry or plugin systems
- lock strategy
- retention strategy
- multi-tenant support
- transaction model
- observability strategy

These require a dedicated architecture decision.

Recommended process:

```text
Architecture Decision
↓
Documentation
↓
Implementation Issue
↓
Code
```

Rules:

- Implementation issues must not silently change architecture.
- If implementation requires architecture changes:
  - create an architecture issue
  - document the decision
  - update the roadmap
