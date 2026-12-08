# 031 — December tooling dependency refresh

## Problem

Dependabot PR #70 updates the HTML validation development dependency, but the
repository guard requires package and lockfile changes to include durable
documentation and complete feature memory. Without that record, the maintenance
update cannot pass `guard`.

## Solution

Accept the Dependabot-generated dependency and lockfile updates without changing
application behavior:

- update `html-validate` from 11.21.1 to 11.24.0
- accept the generated transitive `fast-uri` update from 4.2.3 to 4.2.4
- preserve the existing scripts, configuration, and runtime dependencies
- record the reviewed version in the dependency update ledger
- record the maintenance intent in this feature-memory folder

## Acceptance criteria

- the PR diff contains only the Dependabot-proposed version updates, the
  dependency ledger entry, and this feature memory
- `pnpm install --frozen-lockfile` succeeds
- `pnpm run ci` passes with the updated validator
- required GitHub checks and the Vercel preview are green
- Codex review has no unresolved blocking findings on the final head
