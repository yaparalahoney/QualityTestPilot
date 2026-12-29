# QualityPilot System Architecture

**Version:** 0.1  
**Status:** Proposed MVP architecture

## 1. Architectural style

Start as a modular monolith with explicit module boundaries. Do not introduce microservices or a dedicated graph database until measured product needs justify them.

## 2. High-level flow

1. User creates an application workspace.
2. User uploads supported artifacts.
3. Ingestion validates type, size, and workspace ownership; calculates content hash; stores source metadata.
4. A typed adapter/parser extracts claims and relationships.
5. Normalised evidence items retain artifact identity, version, location, parser version, and extraction metadata.
6. The knowledge service persists entities and typed edges, each linked to supporting evidence.
7. Deterministic reconciliation rules compare normalised claims where semantic comparison is safe.
8. AI reasoning may explain ambiguous cases, suggest investigation questions, and summarise evidence; it cannot convert unsupported inference into confirmed fact.
9. Change-impact analysis traverses graph relationships and returns explainable paths.
10. The UI displays findings, source citations, uncertainty, and review actions.

## 3. Logical modules

### Workspace
Owns workspace/application lifecycle and authorisation boundaries.

### Evidence ingestion
Owns upload validation, file classification, hashing, storage metadata, ingestion jobs, and error reporting.

### Parsers/adapters
Owns format-specific extraction. Initial adapters: TypeScript/JavaScript, OpenAPI, PostgreSQL DDL, Markdown/JSON/CSV requirements. Playwright test parsing follows as P1.

### Evidence model
Owns normalised claims, source locations, source versions, extraction metadata, and provenance.

### Knowledge graph
Owns entity identity, typed edges, evidence links, graph queries, and graph versioning.

### Reconciliation
Owns deterministic comparison rules, conflict classification, uncertainty handling, and reviewer workflow.

### Change impact
Owns proposed-change representation, bounded graph traversal, impact paths, and risk rationale.

### AI reasoning
Owns optional LLM-backed interpretation and narrative generation through an OpenAI provider interface. Structured outputs must be validated. The model receives only necessary evidence snippets, not unrestricted repository contents.

### Reporting and audit
Owns reports, review decisions, audit events, and observability.

## 4. Proposed technology stack

| Concern | MVP choice | Notes |
|---|---|---|
| Web application | Next.js App Router + React | UI and initial API boundary |
| Language | TypeScript | Shared types and validation |
| Database | PostgreSQL | Primary system of record |
| ORM/migrations | Prisma | Verify stable compatible versions during setup |
| Graph representation | Relational node/edge tables in PostgreSQL | Start with bounded recursive queries |
| AI | OpenAI API | Encapsulated behind an application interface |
| Code parsing | Tree-sitter or language-specific AST tooling | Compare coverage before choosing |
| API parsing | OpenAPI parser | Validate supported OpenAPI versions |
| SQL parsing | PostgreSQL DDL parser | Document syntax limitations |
| Tests | Unit/integration runner plus Playwright E2E | Select a consistent toolchain during scaffold |
| CI | GitHub Actions | Lint, typecheck, unit tests, build |

Use a supported active Node.js LTS release and verify current compatibility when scaffolding.

## 5. Data model (conceptual)

- Workspace
- WorkspaceMember
- Application
- EvidenceSource
- EvidenceVersion
- EvidenceItem / Claim
- KnowledgeNode
- KnowledgeEdge
- NodeEvidence
- Finding
- FindingEvidence
- ChangeAnalysis
- ReviewDecision
- AuditEvent

Every tenant-owned record must carry a workspace/application ownership path, and every read/write must enforce it server-side.

### Evidence provenance minimum

- evidence item ID
- workspace and application ID
- source ID and source type
- artifact path/name
- content hash
- source/version identifier
- source location (line/JSON pointer/table/column) where available
- parser and parser version
- extraction timestamp
- claim payload and normalisation version

### Knowledge graph minimum

A node represents an application entity such as service, endpoint, table, column, function, UI route, requirement, or test.

An edge represents a typed relationship such as CALLS, EXPOSES, READS, WRITES, IMPLEMENTS, TESTS, DEPENDS_ON, or REFERENCES.

Each edge carries supporting evidence references and an origin classification: directly extracted, rule-derived, or AI-suggested/unverified.

## 6. Trust boundaries and safety

- Uploaded artifacts are untrusted input.
- Never execute uploaded code in the web process.
- Do not follow symlinks or allow path traversal during archive/file processing.
- Enforce file size, type, and decompression limits.
- Use isolated, ephemeral workers if later analysis requires execution.
- Secrets are never included in prompts or logs.
- Model-provider calls are explicit, minimised, and auditable.
- LLM findings remain proposed until validated against evidence/rules or reviewed by a human.
- Enforce tenant scoping at database/service boundaries, not just in the UI.

## 7. Key quality attributes

- Idempotent ingestion using source/version/content hashes.
- Reproducible extraction with parser version tracking.
- Explainable graph paths for change impact.
- Versioned findings and review history.
- Structured error handling for partial parser support.
- Cost and latency observability for LLM calls.
- Graceful operation when AI is unavailable: deterministic evidence and graph features still work.

## 8. Deployment evolution

MVP: one Next.js application, PostgreSQL, object-storage abstraction, and asynchronous-job abstraction (initially may run synchronously for small safe artifacts).

Later: dedicated ingestion workers, queue, object storage, graph database only if proven necessary, and enterprise identity/integration services.
