# 037 — HTML validator maintenance

Dependabot PR #76 updates the development-only `html-validate` dependency
from 11.29.0 to 11.30.0. Keep the existing validator configuration and CI
commands. Record the new version in the dependency ledger.

## Acceptance criteria

- A frozen install resolves `html-validate` 11.30.0.
- The updated validator accepts `index.html` and the local preflight passes.
- Required GitHub checks and the Vercel preview pass.
- Codex Review completes on the final commit and all review threads are resolved.
