# Instructions for coding agents

Read AI_POLICY.md, CONTRIBUTING.md and the README before changing files. Follow applicable project documentation.

- Keep changes scoped and preserve existing behavior unless explicitly requested.
- Inspect existing tests and run relevant checks; report failures and checks not run.
- Never invent results or conceal errors.
- Never access or expose secrets, bypass security, deploy to production or perform destructive operations or transactions without explicit approval.
- Do not change licensing or add dependencies without checking compatibility and explaining the need.
- Describe changes, AI involvement and verification in the pull request. Human review is required before acceptance.

## Project-specific constraints
Preserve realm compatibility and distinguish live on-chain data from demo data. Never submit on-chain transactions without approval.

## AI governance and scope
Follow the [AI contribution policy](AI_POLICY.md). Human authorization, review and validation are required. Stay within approved scope.
## Build and test commands
No browser build step. Run `node --test test/js/*.test.mjs` and `(cd realm && gno test .)`. Preserve existing CI. Never submit live transactions without approval.
