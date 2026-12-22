# 035 — December tooling dependency refresh

## Problem

Dependabot PR #74 updates two development dependencies, but the repository
guard requires package and lockfile changes to include durable documentation
and complete feature memory. Without that record, the maintenance update cannot
pass `guard`.

## Solution

Accept the Dependabot-generated package and lockfile updates without changing
application behavior:

- update `html-validate` from 11.27.0 to 11.29.0
- update `prettier` from 3.10.2 to 3.10.3
- preserve the existing scripts, configuration, and runtime dependencies
- record the reviewed versions in the dependency update ledger
- record the maintenance intent in this feature-memory folder

## Acceptance criteria

- the PR diff contains only the Dependabot-proposed version updates, the
  dependency ledger entries, and this feature memory
- `pnpm install --frozen-lockfile` succeeds
- `pnpm run ci` passes with the updated validator and formatter
- required GitHub checks and the Vercel preview are green
- Codex review has no unresolved blocking findings on the final head
