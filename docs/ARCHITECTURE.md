# AutoMabug — Architecture

## 1. Architectural principles

1. Local-first: the operator's workstation is the execution and persistence boundary.
2. Provider-neutral core: Immunefi-specific HTML and terminology stay inside the Immunefi adapter.
3. Fail closed: missing, stale, or ambiguous authorization data blocks testing workflows.
4. Passive before active: public metadata intake and local source analysis come before any test execution.
5. Human-controlled: no model, parser, scanner, or finding can authorize an action.
6. Reproducible: program snapshots, source commits, tool versions, and run configuration are recorded.
7. Minimal dependencies: prefer a small, testable Python application over a distributed system.

## 2. Proposed technology baseline

- Python 3.12 or newer.
- Typer for the command-line interface.
- Pydantic for validated domain and import models where useful.
- SQLite for local persistence.
- httpx for explicit, read-only public metadata retrieval.
- BeautifulSoup or equivalent HTML parser for provider pages.
- pytest, Ruff, and mypy for quality checks.

Keep dependencies replaceable. Do not introduce a web server, cloud database, queue, Kubernetes, or mandatory LLM provider in the first milestone.

## 3. Logical components

### CLI

Responsible for parsing commands, presenting summaries, and requesting explicit operator choices. It should not contain business rules.

Initial command families:

- program import, list, show, refresh
- scope show, check
- database status
- later: repo inspect, analyze, findings list/show, report draft

### Provider adapters

A provider adapter converts an external provider's public representation into the provider-neutral domain model.

Initial adapter: Immunefi.

Responsibilities:
- Fetch only user-requested public program pages.
- Preserve the source URL, retrieval timestamp, and content hash.
- Extract program metadata and scope sections conservatively.
- Mark parser uncertainty and missing sections.
- Never interpret a broad project association as proof that an asset is in scope.

The adapter must not reverse-engineer private endpoints, bypass access controls, use authenticated researcher sessions, or submit reports.

### Domain and policy engine

Contains the canonical models and authorization decisions. It must not depend on HTML parsing or CLI frameworks.

The policy engine evaluates:
- Program-level rules.
- Asset-level inclusion and exclusion.
- Activity-level restrictions.
- Required PoC and disclosure conditions.
- Freshness and completeness of the source snapshot.
- The operator's recorded ownership/authorization basis.

The strictest applicable restriction wins. An unknown or conflicting rule produces BLOCKED or NEEDS_REVIEW, never ALLOWED.

### Ingestion

Accepts:
- Public program metadata from provider adapters.
- Normalized JSON/YAML imports.
- Local directories and source repositories explicitly selected by the operator (later milestone).

Treat all imported content as untrusted data. Validate types, sizes, URLs, and paths.

### Analysis engine

Runs local analyzers against a selected local source tree. It should use a registry of explicit analyzer adapters, not arbitrary commands supplied by a program page or model output.

For each analyzer, record name, version, configuration, exit status, duration, and output hash.

The first program-intake milestone does not need to implement vulnerability scanners. It establishes the interfaces and policy boundary for them.

### Findings and evidence

Stores candidate findings, code locations, confidence, severity hypotheses, applicable program impacts, and evidence references.

A finding remains a candidate until a human verifies the vulnerability and impact. Duplicate candidates should be grouped by a deterministic fingerprint without destroying their provenance.

### Report builder

Builds a local Markdown draft from verified finding fields. It must not call provider submission endpoints or publish evidence.

### Persistence

Use SQLite with explicit schema migrations. Store large source snapshots and evidence as files under an application data directory; store paths, hashes, and metadata in SQLite.

Never store wallet private keys, passwords, API secrets, session cookies, or raw credentials.

## 4. Suggested repository layout

    pyproject.toml
    README.md
    src/automabug/
      __init__.py
      cli.py
      config.py
      domain/
        models.py
        enums.py
        policy.py
      providers/
        base.py
        immunefi/
          adapter.py
          parser.py
      ingestion/
        program_import.py
      storage/
        database.py
        migrations/
        repositories.py
      analysis/
        base.py
        registry.py
      findings/
        service.py
      reports/
        builder.py
    tests/
      fixtures/
        immunefi/
      unit/
      integration/
    docs/

The implementation may refine the layout, but keep provider parsing, domain policy, storage, and CLI concerns separated.

## 5. Data flow

1. Operator supplies a public program URL or local normalized file.
2. Provider adapter fetches only the public program page, when URL import is requested.
3. Raw response metadata and a content hash are retained; secrets and unnecessary personal data are not collected.
4. Parser creates normalized program, asset, rule, and reward objects with extraction confidence.
5. Domain validation checks the imported model.
6. Policy engine produces a decision with explicit reasons.
7. Operator reviews the decision and confirms the selected asset and authorization basis.
8. Only local source analysis is available in the first release.
9. Candidate findings are stored with source provenance.
10. A human verifies impact and creates a report draft.

## 6. Network boundaries

Allowed in the first milestone:
- A single, user-initiated GET workflow to a public Immunefi program page.
- A user-initiated read-only retrieval of a source repository, only when a later milestone implements it and the operator explicitly selects it.

Not allowed in the first milestone:
- Requests to program assets, target domains, APIs, nodes, or deployed contracts.
- Crawling links discovered in program pages.
- Port scanning, endpoint enumeration, fuzzing, exploit payloads, transactions, or load testing.
- Uploading source code or evidence to third-party AI services.

Use timeouts, response-size limits, redirect limits, strict URL scheme checks, and safe parsing. Avoid SSRF by rejecting loopback, private, link-local, and reserved network destinations for public-page fetches after DNS resolution, and by revalidating redirect destinations. Do not follow arbitrary URLs found in page content.

## 7. Reliability and observability

- Persist schema version and migration state.
- Give every import and analysis run a stable ID.
- Make imports idempotent where possible.
- Preserve prior snapshots instead of silently overwriting evidence.
- Log structured events without secrets.
- Make parser failures visible and actionable.
- Never convert a parser failure into a permissive scope decision.

## 8. Testing strategy

- Unit-test domain models and policy decisions without network access.
- Test provider parsers against sanitized, fixed HTML fixtures.
- Test the HTTP layer with mocked responses, redirect chains, oversized responses, malformed HTML, and blocked addresses.
- Test persistence and migrations against temporary SQLite databases.
- Test CLI output and exit codes.
- Keep live network tests out of CI.
- Include negative tests proving unknown and excluded assets remain blocked.
