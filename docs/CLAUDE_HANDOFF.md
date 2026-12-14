# Claude Code Handoff — AutoMabug Phase 1

Copy the task below into Claude Code after opening the AutoMabug repository locally.

---

## Implementation task

You are implementing **AutoMabug**, a local-first bug bounty research workbench for Web2 and Web3. Read these repository documents before changing code:

- README.md
- docs/PRODUCT_SPEC.md
- docs/ARCHITECTURE.md
- docs/SECURITY_AND_AUTHORIZATION.md
- docs/DATA_MODEL.md
- docs/ROADMAP.md

The repository is currently a documentation-only foundation. Implement **Phase 1 — Program Intelligence** from the roadmap. Do not attempt to build every future feature in one pass.

### Non-negotiable constraints

1. Work on a new feature branch. Never push directly to main.
2. Do not merge, deploy, publish a release, or submit anything to a bounty platform.
3. Keep execution local-first. Do not introduce a mandatory cloud service, account, telemetry, paid API, or LLM key.
4. The only provider in this milestone is Immunefi.
5. Network access is limited to a user-initiated, read-only fetch of a public Immunefi program page. No crawling, probing, scanning, or requests to program assets.
6. Never test mainnet or public-testnet contracts.
7. Unknown, stale, ambiguous, or conflicting scope must fail closed as NEEDS_REVIEW or BLOCKED.
8. Never treat scanner/AI output as a confirmed vulnerability. This milestone does not need to implement vulnerability scanning.
9. Do not execute code, scripts, package hooks, build steps, or binaries from imported program content or repositories.
10. Do not store passwords, cookies, API secrets, wallet private keys, or seed phrases.

### Required Phase 1 deliverables

- A Python 3.12+ project with a usable CLI.
- A small, maintainable package structure consistent with docs/ARCHITECTURE.md.
- A provider-neutral domain model for Program, Asset, ScopeRule, RewardTier, and SourceSnapshot.
- A provider adapter interface and an Immunefi adapter.
- A local SQLite database with schema versioning/migrations.
- Import from a local normalized JSON fixture/file.
- Explicit URL import for a public Immunefi program page.
- Commands to list and show imported programs.
- A scope summary that lists confirmed assets, exclusions, requirements, prohibited activities, missing fields, and parser warnings.
- A policy check command that returns a conservative decision and actionable reasons.
- Deterministic fixture-based unit and integration tests.
- README usage instructions and updated documentation if implementation details differ from the design.

### Suggested CLI behavior

Use a consistent command structure; exact naming may be refined if documented.

- automabug program import-file PATH
- automabug program import-url URL
- automabug program list
- automabug program show PROGRAM_ID
- automabug scope show PROGRAM_ID
- automabug scope check PROGRAM_ID --asset ASSET_IDENTIFIER --operation local-static-analysis

The scope check is not permission to perform active testing. It only reports whether local static analysis of the selected source is eligible under the stored rules and operator-provided authorization basis.

### Parser requirements

- Parse only the requested public program page.
- Do not follow links discovered in the HTML.
- Validate that the URL uses HTTPS and the expected Immunefi host.
- Add timeouts, bounded redirects, response-size limits, and redirect destination validation.
- Reject loopback, private, link-local, reserved, and other non-public destinations.
- Preserve source URL, retrieval timestamp, content hash, parser version, and warnings.
- Parse only fields that are actually present. Missing values remain unknown.
- Store extraction confidence and source references where possible.
- If page markup changes or required scope sections cannot be confidently extracted, import what can be safely represented and mark the program NEEDS_REVIEW. Never infer that an asset is in scope.
- Provide normalized JSON import so parsing failures do not block local use.

### Policy requirements

- Keep the policy engine separate from provider parsing and CLI code.
- Apply the strictest rule.
- An explicitly excluded asset is blocked.
- An asset absent from the explicit in-scope list is not automatically in scope.
- A stale snapshot requires review.
- Conflicting or ambiguous rules require review.
- The only operation in this milestone is local static analysis of operator-selected source.
- All target-interactive operations must be blocked as not implemented.

### Quality requirements

- Use type hints and clear domain boundaries.
- Prefer straightforward code over speculative abstractions.
- Add tests for normal, malformed, missing, stale, ambiguous, conflicting, excluded, and blocked cases.
- Mock network calls; CI tests must not contact Immunefi or any target.
- Test redirect-to-private-address and oversized-response defenses.
- Add Ruff, mypy, and pytest configuration if appropriate.
- Aim for strong coverage of the domain and policy engine; do not weaken tests to satisfy a percentage.
- Ensure commands return useful non-zero exit codes for invalid input and blocked operations.
- Make errors actionable and avoid printing sensitive content.

### Workflow

1. Inspect the repository and summarize its initial state.
2. Create the feature branch.
3. Implement Phase 1 as a focused, reviewable change.
4. Run formatting/lint, typing, and all tests.
5. Inspect the diff for policy regressions and accidental network behavior.
6. Update README and docs to match the implementation.
7. Commit and push the feature branch.
8. Open a pull request into main; do not merge it.
9. In the final response, report the branch, PR link, implemented commands, test results, limitations, and any remaining work.

Do not silently expand the scope into active scanning, exploit development, report submission, or a web dashboard.

---

## Reviewer checklist

Before approving the implementation, verify:

- [ ] URL import is explicit and read-only.
- [ ] No arbitrary page links are crawled.
- [ ] Private/loopback destinations and unsafe redirects are blocked.
- [ ] Unknown or absent assets do not become in-scope.
- [ ] Program-specific restrictions are preserved.
- [ ] Stale snapshots require review.
- [ ] No test contacts live targets.
- [ ] No external code is executed.
- [ ] No secrets are persisted or printed.
- [ ] CLI and policy outcomes are covered by deterministic tests.
