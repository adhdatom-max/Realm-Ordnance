# AI contribution policy

This ArtemisInk policy applies to human contributors using AI tools and autonomous coding agents in adhdatom-max/Realm-Ordnance.

## Permission and scope
AI-assisted contributions are welcome, including code, documentation, tests, debugging and research. AI-only submissions are not exempt from review.

## Disclosure
Disclose substantial AI assistance in pull requests, naming tools and describing their role. Identify unverified outputs and limitations. Do not disclose private prompts or secrets.

## Accountability and review
A human contributor must take responsibility for each submission. Maintainers must review changes before acceptance. Review generated code for correctness, security and maintainability; run relevant tests and report actual results, including failures and tests not run.

## Privacy and security
Never expose credentials, private keys, personal data or confidential information to AI tools. Do not bypass safeguards or execute production deployments, destructive operations or financial transactions without explicit maintainer approval.

## Licensing and provenance
Respect repository licensing, third-party rights and attribution requirements. Verify the provenance and compatibility of generated code and dependencies. This policy does not grant additional licensing rights.

## Project integrity
Preserve realm compatibility and distinguish live on-chain data from demo data. Never submit on-chain transactions without approval.
Never fabricate evidence, sources, benchmarks or test results.

## Enforcement
Maintainers may reject or request correction of noncompliant contributions. Report suspected security issues privately to maintainers. See CONTRIBUTING.md and AGENTS.md.

## Mandatory AI-use disclosure
Contributors must disclose material AI assistance in every affected pull request. Use the AI assistance section of the pull request template to identify tools, affected changes and verification performed.

## Human responsibility and human review
Human contributors are responsible for all AI-generated code and content. Contributors must understand and be able to explain every submitted change. Before submission, a human contributor must review every AI-assisted change. A human maintainer must approve each change before merge. Agents must never approve or merge their own submissions.

## Validation and security-sensitive changes
Contributors must verify all AI-generated output against source evidence and run the [JavaScript and Gno tests](AGENTS.md#build-and-test-commands) before submission. Record the actual results and explain any failed or skipped checks. Security-sensitive changes require explicit maintainer approval and additional review, including authentication, secrets, permissions and project-specific sensitive operations.

## Allowed AI use and scope boundaries
AI use is allowed for code, tests, documentation, research and debugging within the approved task scope. Autonomous agents may prepare changes and draft pull requests only with human authorization. Stop and ask before expanding scope, modifying production, accessing private data or performing irreversible actions. Unsolicited bulk AI contributions, automated spam and repetitive low-quality submissions are prohibited.

## Policy ownership, maintenance and exceptions
Policy owner: @adhdatom-max. Policy version 1.2, updated 2026-12-21. The maintainer should review this policy when tooling or project risks change and at least annually. Raise non-sensitive questions or exception requests through a GitHub issue before proceeding. Exceptions require explicit maintainer approval. Report sensitive concerns privately; see SECURITY.md.
