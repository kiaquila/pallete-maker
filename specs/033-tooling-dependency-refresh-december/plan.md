# Plan — 033

1. Preserve the Dependabot-generated package and lockfile updates.
2. Merge the current protected base so the branch includes the preceding
   dependency refresh.
3. Update the dependency ledger and add complete feature memory for the
   tooling-only refresh.
4. Install from the updated frozen lockfile and run the complete local CI suite.
5. Push the Dependabot branch, request a Codex review for the final head, and
   wait for every required check to pass.
