# AutoMabug — Product Specification

## 1. Product vision

AutoMabug is a local-first research workbench that reduces the manual overhead of bug bounty research and authorized security auditing.

Its purpose is not to promise automatic rewards or to autonomously exploit systems. Its purpose is to help a researcher select eligible targets, understand the rules, inspect available source code, prioritize plausible vulnerabilities, validate findings safely, and prepare evidence that demonstrates impact.

## 2. Product decisions

| Decision | V1 direction |
|---|---|
| Ecosystems | Web2 and Web3 |
| Execution | Local-first |
| Research objectives | Authorized bounty programs and assets owned by or explicitly authorized for the operator |
| First provider | Immunefi |
| Primary interface | CLI first; UI can follow |
| Persistence | Local SQLite database and local evidence directory |
| Network behavior | User-initiated, read-only retrieval of public program metadata and explicitly selected source repositories |
| Active target testing | Disabled in the first release |
| Report submission | Manual by the researcher |

“Both” objectives does not mean that any public internet target may be tested. Every target must have a documented authorization basis and an explicit scope decision.

## 3. Intended users

- An independent researcher working on bug bounty programs.
- A developer auditing their own application or smart contracts.
- A small security team that needs a repeatable local workflow.

The first version should work for one operator on one workstation. Multi-user collaboration, cloud synchronization, and hosted execution are out of scope.

## 4. Core workflow

### 4.1 Discover and shortlist programs

The operator browses or imports a program URL. AutoMabug stores a source snapshot and extracts, when available:

- Provider and program identity.
- Program status and source URL.
- Assets explicitly in scope.
- Out-of-scope assets and activity restrictions.
- Eligible impacts and severity definitions.
- Reward tiers and payout currency.
- Proof-of-concept requirements.
- KYC and disclosure requirements.
- Links to codebases, documentation, audits, and known issues.

The product must distinguish facts extracted from the provider page from values inferred by a parser. It must show missing or ambiguous fields rather than silently filling them in.

### 4.2 Evaluate eligibility

Before code analysis, the operator reviews a scope summary. Each asset receives one of these states:

- **IN_SCOPE_CONFIRMED** — explicitly listed and matched to the selected asset.
- **OUT_OF_SCOPE** — explicitly excluded or contradicted by the rules.
- **NEEDS_REVIEW** — ambiguous, missing, stale, or conflicting information.
- **USER_OWNED_AUTHORIZED** — the operator records that they own the asset or have explicit written authorization, with a local note or reference.

Only confirmed, applicable rules can unlock the next research workflow. Unknown rules must fail closed.

### 4.3 Inspect selected code locally

The operator points AutoMabug to a local repository or explicitly selects a source repository for read-only retrieval.

The analysis pipeline records the commit identifier, file inventory, detected languages/frameworks, tool versions, and configuration. It must not run project scripts, install project dependencies, deploy contracts, or execute downloaded code by default.

### 4.4 Analyze and prioritize

Findings from static rules or optional local analysis tools are candidate hypotheses. The product should group duplicates, show the source location, explain the suspected issue, list required preconditions, and identify which program impact might apply.

Prioritization must consider more than the maximum advertised bounty:

- Confirmed asset and impact eligibility.
- Plausibility of the vulnerability and its preconditions.
- Availability and quality of source code.
- PoC requirements and allowed validation methods.
- Known issues, prior audits, and duplicate risk.
- Severity and reward terms.
- Research effort and confidence.

A high maximum reward is not evidence that a finding exists or will be accepted.

### 4.5 Validate and prepare a report

A researcher must manually review every candidate. Evidence should be minimal, reproducible, and non-destructive. The report builder should include:

- Summary and affected in-scope asset.
- Vulnerability class and affected code location.
- Preconditions and attacker capabilities.
- Reproduction steps or a local-only PoC where allowed.
- Demonstrated impact and affected users/funds/data.
- Severity rationale tied to the program's accepted impacts.
- Limitations, assumptions, and environmental details.

For Immunefi, report drafts should be in English and satisfy the selected program's PoC requirements. The tool must not submit reports automatically.

## 5. Functional requirements

### Must have for the first working milestone

1. A Python package and CLI with a stable command structure.
2. A local SQLite database with schema versioning.
3. Program import from a local fixture/normalized file and a user-supplied public Immunefi URL.
4. A provider adapter boundary so later platforms do not leak provider-specific fields into the core model.
5. A normalized program, asset, rule, reward, and source-snapshot model.
6. A scope summary that clearly reports confirmed, excluded, and unknown items.
7. A policy gate that blocks analysis when scope is missing, ambiguous, stale, or contradictory.
8. Deterministic automated tests using fixtures; tests must not contact live program targets.

### Later requirements

- Local repository inventory and language detection.
- Static analysis integrations for Web2 and Web3.
- Finding deduplication and confidence tracking.
- Local test harnesses and isolated validation environments.
- Evidence store with hashing and redaction.
- Report generation templates.
- Additional provider adapters such as HackerOne and Bugcrowd, after their current policies and data access methods are separately reviewed.

## 6. Non-functional requirements

- Local-first, with no mandatory account, cloud service, telemetry, or paid API.
- No secrets or private keys stored in the application database.
- Reproducible analysis runs tied to source commit and tool versions.
- Clear errors and explicit unknown states; no silent assumptions.
- Safe handling of untrusted HTML, repositories, filenames, and tool output.
- Unit and integration tests that use synthetic fixtures.
- Logging that avoids secrets and sensitive evidence.
- English report output where the provider requires it; UI/documentation may be multilingual later.

## 7. Explicit non-goals

- Autonomous exploitation or transaction submission.
- Scanning arbitrary domains or IP ranges.
- High-volume crawling, fuzzing, brute force, stress testing, or denial-of-service testing.
- Testing mainnet or public-testnet deployed smart contracts.
- Using leaked credentials, private keys, or access tokens.
- Phishing, social engineering, malware, persistence, or exfiltration.
- Automatically rescuing, moving, or withdrawing funds.
- Automatically submitting reports or negotiating rewards.
- Claiming that AI output is a confirmed vulnerability.
- Guaranteeing a bounty, payout, severity, or acceptance.

## 8. Success criteria

The first release is successful when an operator can import a program, inspect the normalized scope and rules, see why an asset is allowed or blocked, store the program locally, and reproduce the result with automated tests.

A later analysis release is successful when it can inspect a selected local repository and produce a small, explainable set of candidate findings with file/line evidence and no network activity against the program's assets.
