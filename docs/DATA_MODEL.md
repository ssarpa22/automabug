# AutoMabug — Data Model

The canonical domain model must be independent of provider HTML and CLI presentation. SQLite is the initial persistence layer.

## 1. Entities

### Program

Represents a bounty or authorized audit program.

Suggested fields:
- id: UUID or stable local identifier.
- provider: provider key such as immunefi.
- provider_program_id: optional provider identifier.
- slug and name.
- canonical_url.
- status: active, paused, closed, unknown.
- description.
- last_fetched_at.
- source_snapshot_id.
- rules_reviewed_at.
- parser_version.
- created_at and updated_at.

Do not treat a program status or reward value as proof of authorization.

### SourceSnapshot

An immutable record of the public page or normalized import used to build a Program.

Suggested fields:
- id.
- program_id.
- source_url.
- retrieved_at.
- content_hash (SHA-256).
- parser_version.
- extraction_status.
- local_storage_path, when raw content is retained.
- warnings.

Retain prior snapshots so changes in program scope can be reviewed.

### Asset

A specific target explicitly mentioned by a program or supplied by the operator.

Suggested fields:
- id and program_id.
- asset_type: domain, application, API, repository, contract, package, infrastructure, other.
- canonical_identifier.
- network or chain, when relevant.
- scope_status: confirmed, excluded, needs_review, user_owned_authorized.
- source_reference.
- inclusion_evidence.
- exclusion_reason.
- operator_authorization_note, if applicable.

A repository reference is not automatically an in-scope deployed asset, and a contract address is not automatically interchangeable across chains.

### ScopeRule

A normalized requirement, permission, prohibition, or condition.

Suggested fields:
- id and program_id.
- optional asset_id.
- category: allowed_activity, prohibited_activity, eligible_impact, excluded_impact, requirement, disclosure, other.
- normalized_code.
- human_readable_text.
- source_reference.
- applies_to: web2, web3, both, unknown.
- confidence: confirmed, inferred, ambiguous.
- effective_from and reviewed_at, if available.

Keep the original wording or a faithful source excerpt alongside the normalized code. A parser must not discard context.

### RewardTier

Suggested fields:
- id and program_id.
- severity.
- minimum_amount and maximum_amount.
- currency.
- payout_notes.
- source_reference.

Amounts are descriptive program data, not an expected value or income forecast.

### Codebase

A source tree selected by the operator.

Suggested fields:
- id.
- operator-provided local_path.
- repository_url, only if explicitly supplied.
- commit_sha or source_version.
- detected_languages.
- inventory_hash.
- imported_at.
- authorization_basis.
- status.

Do not store credentials embedded in repository URLs.

### AnalysisRun

One reproducible local analysis execution.

Suggested fields:
- id and codebase_id.
- optional program_id and asset_id.
- started_at and completed_at.
- analyzer_names and versions.
- configuration_hash.
- source_commit_sha.
- status and exit_summary.
- policy_decision_id.
- output_hash.

### Finding

A candidate vulnerability or manually verified issue.

Suggested fields:
- id and analysis_run_id.
- optional program_id and asset_id.
- title and vulnerability_class.
- severity_hypothesis.
- confidence.
- status: candidate, needs_validation, validated, rejected, duplicate, report_ready.
- affected_file and line range.
- description.
- preconditions.
- attacker_capabilities.
- impact_hypothesis.
- eligible_impact_code, if mapped.
- duplicate_fingerprint.
- human_review_notes.
- created_at and updated_at.

Severity, confidence, and validation status must remain separate fields.

### Evidence

A reference to supporting material.

Suggested fields:
- id and finding_id.
- evidence_type: code_excerpt, test_output, trace, screenshot, note, other.
- local_path.
- content_hash.
- redaction_status.
- created_at.
- description.

Evidence should be minimal and must not contain real secrets, private keys, unnecessary personal data, or data belonging to unrelated users.

### ReportDraft

A local, unsent report.

Suggested fields:
- id and finding_id.
- provider.
- language.
- template_version.
- title.
- summary.
- affected_asset.
- reproduction_steps.
- impact.
- severity_rationale.
- evidence_references.
- eligibility_checklist.
- generated_at.
- human_approved_at.

There is intentionally no automatic submission state or provider submission token in the first version.

## 2. Relationships

- One Program has many SourceSnapshots, Assets, ScopeRules, and RewardTiers.
- One Asset may be associated with many ScopeRules.
- One Codebase may have many AnalysisRuns.
- One AnalysisRun may produce many Findings.
- One Finding may reference many Evidence records and have multiple ReportDraft revisions.
- A Finding can be associated with a Program and Asset only when the operator has reviewed that mapping.

## 3. Persistence and privacy

- Use SQLite with explicit migrations and foreign-key constraints.
- Store large raw snapshots and evidence in a local application data directory.
- Store hashes and metadata in SQLite.
- Use restrictive local file permissions where supported.
- Never persist API secrets, passwords, cookies, session tokens, seed phrases, or wallet private keys.
- Provide a way to delete local evidence and program records.
- Do not add telemetry or cloud synchronization by default.

## 4. Import validation

- Limit response and file sizes.
- Validate URL schemes and reject credentials in URLs.
- Normalize hostnames and blockchain addresses without losing the original representation.
- Preserve source provenance and parsing warnings.
- Reject unknown enum values unless they are stored as an explicit unknown value.
- Treat source text as untrusted; never evaluate it or run embedded code.
