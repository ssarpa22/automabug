# AutoMabug — Roadmap

The roadmap prioritizes a reliable and safe vertical slice over a large collection of shallow scanners.

## Phase 0 — Product foundation

**Status: documented**

- Define Web2 + Web3 support.
- Define local-first execution.
- Define bounty and user-owned/authorized objectives.
- Define authorization and scope gates.
- Define provider-neutral domain model.
- Prepare the implementation handoff.

## Phase 1 — Program intelligence (first implementation)

**Goal:** Import an Immunefi program and produce a trustworthy, reviewable local scope summary.

Deliverables:
- Python package and CLI.
- Local SQLite database and migrations.
- Provider adapter interface.
- Immunefi public-page importer.
- Normalized Program, Asset, ScopeRule, RewardTier, and SourceSnapshot records.
- Manual normalized JSON import fallback.
- Program list/show commands.
- Scope summary and policy check commands.
- Explicit NEEDS_REVIEW / BLOCKED states for missing or ambiguous data.
- Fixture-driven tests with no live network dependency in CI.

Acceptance criteria:
1. A program can be imported from a local fixture without internet access.
2. A public Immunefi URL can be fetched only after the operator runs an explicit import command.
3. The importer does not crawl target assets or follow arbitrary links from page content.
4. The scope summary distinguishes explicitly included assets, excluded assets, and unknowns.
5. Unknown, stale, or contradictory information cannot produce an ALLOW decision.
6. Re-importing a program preserves prior source snapshots.
7. Tests cover parser failure, malformed input, redirects, URL validation, size limits, and scope conflicts.

## Phase 2 — Local repository intelligence

**Goal:** Understand selected source code without executing it.

Deliverables:
- Local directory/repository intake.
- Commit and file inventory.
- Language/framework detection.
- Secret-pattern detection with redacted output.
- Static-analysis adapter interface.
- Optional local integrations for suitable Web2 and Web3 analyzers.
- Finding normalization, deduplication, confidence, and provenance.
- JSON and Markdown exports.

Acceptance criteria:
- Analysis is local and reproducible.
- No project scripts, build commands, dependency installers, or binaries run by default.
- Every candidate references source evidence.
- Scanner alerts are not marked validated automatically.
- No network requests are made to program assets.

## Phase 3 — Local validation lab

**Goal:** Reproduce candidate issues in a controlled environment.

Potential deliverables:
- Isolated local test harness.
- Local EVM fork support where program rules permit.
- Local mocks for APIs and dependencies.
- Test-case templates and evidence capture.
- Explicit environment checks that prevent accidental mainnet/public-testnet interaction.
- Per-run resource and time limits.

This phase requires a separate threat-model and authorization review before implementation. No live target testing is implied.

## Phase 4 — Report workbench

**Goal:** Turn validated findings into clear, eligible reports.

Deliverables:
- Provider-specific report templates.
- Impact and asset eligibility checklist.
- Reproduction steps and evidence references.
- English report drafting for providers that require it.
- Secret and personal-data redaction.
- Manual review and export.

No automatic report submission.

## Phase 5 — Additional providers and workflow improvements

Potential providers:
- HackerOne.
- Bugcrowd.
- Other platforms with documented, permitted public metadata access.

Each provider needs an independent adapter and policy review. Do not assume that Immunefi rules, APIs, or scope semantics apply to other platforms.

## Quality gates for every phase

- Tests use synthetic fixtures and do not probe live targets.
- Linting, typing, and tests run locally and in CI.
- Security boundaries are tested, not just documented.
- No automatic merges, releases, deployments, or report submissions.
- New active capabilities require explicit design approval.
