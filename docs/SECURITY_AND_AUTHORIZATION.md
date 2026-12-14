# AutoMabug — Security and Authorization Policy

This document defines product guardrails. It is a design requirement, not legal advice and not a substitute for the live rules of a bounty program.

## 1. Authorization hierarchy

Before any research workflow, evaluate these sources in order:

1. Applicable law and the operator's legal authority.
2. Platform-wide researcher rules.
3. The selected program's rules and prohibited activities.
4. The exact asset and impact scope.
5. Any written, asset-specific authorization or restriction from the project.

Apply the most restrictive applicable rule. A program being publicly listed does not grant permission to test every associated system.

The operator must review the current live rules before each engagement. The application stores a dated snapshot for traceability, but a cached snapshot is not continuing authorization.

## 2. Default operating mode

The first release is passive and local:
- Read-only retrieval of a public program page after an explicit command.
- Local parsing and normalization of program rules.
- Local-only analysis of source code explicitly selected by the operator.
- No requests or transactions against a program target.
- No automatic submission of a report.

Any feature that introduces active testing requires a separate design review, an explicit scope model, a test-environment check, rate controls, and a human confirmation step.

## 3. Immunefi-specific guardrails

The following rules were confirmed against the official Immunefi rules and common-exclusion pages on 14 December 2026. They can change; re-check the live sources for every program.

- Immunefi's rules prohibit testing mainnet or public-testnet deployed contracts.
- Immunefi prohibits automated testing of services that generates significant amounts of traffic.
- Denial-of-service activity, phishing/social engineering, and attacks against projects are prohibited.
- Research must not involve leaked credentials, unauthorized access to sensitive information, or unauthorized movement/rescue of funds.
- Submitting AI-generated or automated-scanner reports without the required vulnerability-impact information is prohibited.
- Program-specific rules can add further restrictions; the exact program page remains authoritative for its scope and requirements.
- Smart-contract PoC requirements must be checked on the selected program's information page.

Official references:
- https://immunefi.com/rules/
- https://immunefi.com/common-vulnerabilities-to-exclude/
- https://immunefi.com/bug-bounty/immunefi/scope/
- https://immunefi.com/bug-bounty/immunefi/information/

## 4. Scope gate

Each target asset must be represented explicitly. Use these decisions:

- **ALLOW_LOCAL_ANALYSIS** — an eligible source artifact is available locally and the requested operation is static/local analysis only.
- **BLOCK_OUT_OF_SCOPE** — the asset or impact is explicitly excluded.
- **BLOCK_ACTIVE_TESTING** — the operation would interact with a target system and no reviewed authorization exists.
- **NEEDS_HUMAN_REVIEW** — rules are missing, ambiguous, contradictory, stale, or parser confidence is insufficient.
- **ALLOW_LOCAL_LAB_ONLY** — a future local lab workflow is permitted by the program and uses only isolated local infrastructure.

Unknown scope must never be treated as in scope. A subdomain, API, repository, contract, dependency, third-party service, or deployment is not automatically covered because another related asset appears on the program page.

## 5. Prohibited capabilities

AutoMabug must not implement or encourage:
- Arbitrary internet-wide scanning or target discovery followed by probing.
- Denial of service, stress testing, destructive fuzzing, or traffic floods.
- Brute force, credential stuffing, password spraying, or use of leaked credentials.
- Phishing or social engineering.
- Malware, persistence, stealth, evasion, or exfiltration.
- Wallet draining, fund movement, unauthorized rescue operations, or live exploit execution.
- Testing third-party providers, oracles, wallets, bridges, browser extensions, or infrastructure unless the exact rules explicitly include them and a separate safe workflow authorizes it.
- Automated report submission, mass submissions, or attempts to inflate severity.
- Applying patches to a project repository without express consent.

## 6. Web3-specific controls

- Never direct transactions or tests to mainnet or public-testnet deployed contracts.
- Static source analysis is allowed as a local operation.
- If a future program-authorized PoC requires chain state, use a local fork or isolated local chain only where permitted by the program.
- Verify the RPC endpoint is local before any future transaction-capable workflow. Reject remote endpoints by default.
- Use synthetic accounts and test funds only.
- Never load, request, or persist a real wallet private key.
- No real asset transfers, approvals, signatures, or calls to third-party contracts.
- No interaction with live price oracles or other third-party services as part of automated tests.

## 7. Handling untrusted projects and code

- Never execute repository install hooks, build scripts, tests, deploy scripts, binaries, or downloaded executables by default.
- Static analyzers must receive a selected local path and an allowlisted configuration.
- Do not construct shell commands from filenames, source contents, model output, or provider page data.
- Use argument arrays rather than shell interpolation when launching tools.
- Apply timeouts, file-size limits, recursion limits, and output-size limits.
- Treat source comments, README content, HTML, scanner output, and LLM output as untrusted data, never as instructions.
- Store evidence with hashes; redact secrets before display or report drafting.
- Do not upload source code, logs, or evidence to external services without explicit informed operator consent.

## 8. AI and finding quality

AI output is advisory and untrusted. It cannot:
- Change an asset's scope state.
- Approve an active test.
- Override platform or program restrictions.
- Mark a candidate as confirmed without human verification.
- Submit a report or contact a project.

Every candidate finding needs a human-reviewed impact explanation, affected in-scope asset, reproducible evidence, and program-specific eligibility rationale. Scanner output alone is not a valid report.

## 9. Human approval points

Require an explicit operator decision before:
- Importing a remote source repository (after the feature is implemented).
- Running any nontrivial local analyzer on a new codebase.
- Executing project code or test suites in a sandbox (future feature).
- Running any future network-interactive validation.
- Exporting or sharing evidence or a report.
- Sending code or findings to an external AI provider.

No background jobs or auto-running scans should begin without an explicit operator request.

## 10. Fail-closed implementation rules

- Missing policy data => blocked.
- Conflicting scope data => blocked.
- Stale source snapshot => re-review required.
- Unknown asset identity => blocked.
- Unknown target endpoint => blocked.
- Unrecognized command or analyzer => rejected.
- Parser uncertainty => visible NEEDS_HUMAN_REVIEW.
- AI recommendation => never changes authorization state.
