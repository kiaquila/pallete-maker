# Plan — 029

1. Preserve the Dependabot-generated immutable SHA updates in the two affected
   workflow files.
2. Add complete feature memory and a dependency-ledger entry for the
   infrastructure-only update.
3. Run repository validation and the static build locally.
4. Push the Dependabot branch, request a Codex review for the final head, and
   wait for every required check to pass.
