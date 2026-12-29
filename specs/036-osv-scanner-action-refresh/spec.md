# 036 — OSV Scanner Action maintenance

Dependabot PR #75 updates the pinned OSV Scanner Action from 2.7.1 to 2.8.0.
Keep the existing scan triggers, permissions, and lockfile scan arguments.
Record the new pin in the dependency ledger.

## Acceptance criteria

- The workflow pins the upstream 2.8.0 commit and retains its scan configuration.
- The OSV scan, required GitHub checks, and Vercel preview pass.
- Codex Review completes on the final commit and all review threads are resolved.
