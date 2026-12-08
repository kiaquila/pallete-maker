# 030 — December GitHub Actions dependency refresh

## Problem

Dependabot PR #69 updates the pinned Claude Code Action dependency, but the
repository guard requires workflow changes to include complete feature memory.
Without that record, the mechanical dependency refresh cannot pass `guard`.

## Solution

Accept the Dependabot-generated immutable SHA updates without changing workflow
behavior:

- update `anthropics/claude-code-action` from 1.0.286 to 1.0.290 in the
  retained implementation and review workflows
- preserve existing triggers, permissions, inputs, and job structure
- record the maintenance update in the dependency ledger and this feature
  memory

## Acceptance criteria

- the workflow diff contains only the Dependabot-proposed pinned SHA updates,
  the dependency ledger entry, and this feature memory
- `pnpm run check:repo` passes
- `pnpm run build` produces the deployable static artifact
- required GitHub checks and the Vercel preview are green
- Codex review has no unresolved blocking findings on the final head
