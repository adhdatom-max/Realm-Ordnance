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

## Scope boundaries

Work only on approved files. Ask the owner before expanding scope or changing sensitive areas including realm ownership, snapshot publication, RPC endpoints, CI or GitHub Pages. Never commit keys or wallet data. Treat generated files such as snapshot exports as derived data. Verify the source chain, block range and plot counts before proposing a regenerated snapshot. Never edit generated output to hide a mismatch. Tests do not authorise signing transactions, calling AddPlots or publishing a snapshot on a live chain.

## Build and test commands

**Build:** The static client in `web/index.html` needs no build step.

**Tests:** Run both commands from the repository root before submission. The [CI workflow](.github/workflows/test.yml) uses Node.js 22 and Gno v1.8.0.

```sh
node --test test/js/*.test.mjs
(cd realm && gno test .)
```

**Lint and type checking:** CI defines no separate lint or type-check command. Report each test suite separately and record skipped or failing checks.

## Generated output

A human contributor must verify all AI-generated output before submission. Inspect the diff, check data claims against source evidence and record actual test results in the pull request.
