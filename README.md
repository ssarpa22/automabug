# AutoMabug

**A local-first bug bounty research and security audit workbench for Web2 and Web3.**

AutoMabug is intended to help an independent security researcher move from program discovery to a well-supported vulnerability report. It combines program intelligence, scope and policy analysis, local code review, evidence management, and report drafting.

It is a research assistant, not an autonomous exploitation bot. A scanner alert is only a hypothesis: a human must validate the affected asset, attack preconditions, real-world impact, and program eligibility before anything is submitted.

## Product decisions

- **Ecosystems:** both Web2 (web applications, APIs, and supporting code) and Web3 (smart contracts and protocol code).
- **Execution:** local-first. Source code, findings, evidence, and the database stay on the researcher's machine by default.
- **Objectives:** both authorized bug bounty research and audits of assets the operator owns or is explicitly authorized to assess.
- **First platform integration:** Immunefi.
- **Default operating mode:** passive program/repository intake and local analysis. No active testing against a target is enabled by the first release.

## What it is expected to do

1. Discover and organize public bounty programs.
2. Normalize program scope, eligible assets, impacts, rewards, PoC requirements, and prohibited activities.
3. Help the operator decide whether a program and asset are eligible for research.
4. Analyze source code that the operator has explicitly selected and made available locally.
5. Turn potential issues into reproducible, evidence-backed findings.
6. Draft a clear report in the language and format required by the selected program.

## Safety baseline

- A program page is not blanket permission to test every related domain, contract, repository, or third-party service.
- Unknown or ambiguous scope means **blocked pending human review**.
- The initial release does not send probes, fuzz requests, exploit payloads, transactions, or other active tests to program assets.
- Web3 testing must not target deployed mainnet or public-testnet contracts. Any future execution workflow must use a local environment and comply with the exact program rules.
- No denial of service, phishing, social engineering, credential abuse, fund movement, persistence, or destructive actions.
- Reports are drafts only. The researcher submits them manually through the platform.

Read [SECURITY_AND_AUTHORIZATION.md](docs/SECURITY_AND_AUTHORIZATION.md) before using or extending the tool.

## Documentation

- [Product specification](docs/PRODUCT_SPEC.md) — users, workflows, requirements, and non-goals.
- [Architecture](docs/ARCHITECTURE.md) — components, boundaries, CLI, and data flow.
- [Security and authorization](docs/SECURITY_AND_AUTHORIZATION.md) — scope gates and prohibited behavior.
- [Data model](docs/DATA_MODEL.md) — local records and evidence lifecycle.
- [Roadmap](docs/ROADMAP.md) — phased implementation plan.
- [Claude Code handoff](docs/CLAUDE_HANDOFF.md) — implementation prompt for the first working milestone.

## Current status

**Documentation and product foundation only.** The repository does not yet contain an implemented application. The next step is the first working vertical slice described in the Claude Code handoff.

## Official policy references

Platform rules can change. Re-check the live program page and platform rules before each research engagement; cached program data is not authorization.

- [Immunefi Rules](https://immunefi.com/rules/)
- [Immunefi Common Vulnerabilities to Exclude](https://immunefi.com/common-vulnerabilities-to-exclude/)
- [Example Immunefi program scope page](https://immunefi.com/bug-bounty/immunefi/scope/)
- [Example Immunefi program information page](https://immunefi.com/bug-bounty/immunefi/information/)

Last reviewed for the initial product design: 14 December 2026.
