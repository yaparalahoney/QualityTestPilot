# QualityPilot Product Requirements

**Version:** 1.0 draft  
**Status:** Baseline for MVP discovery  
**Date:** 2026-12-29

## 1. Vision

QualityPilot is an evidence-driven Application Intelligence and Change Impact Engine. It builds a traceable model of an application from heterogeneous technical and functional artifacts, then helps teams understand inconsistencies, missing context, dependencies, and the potential impact of change.

## 2. Problem

Application knowledge is scattered across source code, API contracts, database schemas, requirements, automated tests, architecture documents, defect reports, and incident history. These artifacts can disagree, become stale, or leave critical behaviours undocumented. Teams spend substantial time reconstructing context before changing software.

## 3. Target users

- QA engineers and QA leads
- Developers and technical leads
- Engineering managers
- Teams taking ownership of legacy or poorly documented applications
- Teams modernising applications or managing frequent releases

## 4. Product principles

1. **Evidence-first:** Every material finding must cite supporting evidence.
2. **Explicit uncertainty:** Distinguish facts, inferences, conflicts, and unknowns.
3. **Explainability:** Impact results must show dependency paths and reasoning.
4. **Human oversight:** Users can review, confirm, dismiss, or request investigation.
5. **Version awareness:** Evidence and findings retain source/version history.
6. **Security:** Workspace data is isolated; model-provider data flows are explicit.

## 5. MVP evidence families

| Evidence family | Initial format/scope | Priority |
|---|---|---|
| Source code | TypeScript/JavaScript; imports, symbols, supported calls | P0 |
| API contracts | OpenAPI JSON/YAML | P0 |
| Database schemas | PostgreSQL DDL: tables, columns, constraints, foreign keys | P0 |
| Requirements | Markdown, JSON, CSV user stories and acceptance criteria | P0 |
| Automation tests | Playwright TypeScript tests | P1 |

Later adapters may include GitHub/GitLab, Jira/Azure DevOps, runtime traces, logs, CI history, production incidents, and additional languages/databases.

## 6. Functional requirements

### QP-001 — Workspace and application management (P0)
The system shall allow a user to create and manage an isolated workspace containing one or more applications.

### QP-002 — Evidence ingestion (P0)
The system shall accept supported evidence files, validate file type and size, calculate a content hash, record source metadata, and report ingestion status. Failed ingestion must not corrupt previously ingested evidence.

### QP-003 — Source-code extraction (P0)
The system shall parse supported MVP languages and extract symbols and dependency relationships. Unsupported syntax must be reported rather than silently ignored.

### QP-004 — OpenAPI extraction (P0)
The system shall extract endpoints, HTTP methods, parameters, request/response schemas, and declared constraints from supported OpenAPI documents.

### QP-005 — Database schema extraction (P0)
The system shall extract supported PostgreSQL tables, columns, nullability, uniqueness, primary keys, foreign keys, and constraints from DDL.

### QP-006 — Requirement extraction (P0)
The system shall extract user stories, requirement statements, acceptance criteria, identifiers, and supplied metadata from supported formats.

### QP-007 — Playwright evidence extraction (P1)
The system shall identify test names, referenced pages/APIs, assertions, and other supported signals from Playwright TypeScript test files.

### QP-008 — Knowledge model (P0)
The system shall represent application entities and typed relationships. Nodes and edges must be traceable to one or more evidence items or explicitly marked as inferred.

### QP-009 — Cross-source reconciliation (P0)
The system shall identify potentially incompatible claims across relevant evidence sources and preserve the claims and citations used to derive each finding.

### QP-010 — Unknown and coverage-gap detection (P0)
The system shall identify material questions that cannot be answered from available evidence. Absence of evidence must not automatically be reported as proof of absence.

### QP-011 — Change impact analysis (P0)
The system shall accept a proposed change or changed entity, traverse supported relationships, and produce a ranked set of potentially affected entities with explainable paths.

### QP-012 — Investigation report (P0)
The system shall create a report containing findings, risk rationale, supporting evidence, uncertainty, affected entities, and suggested investigation steps.

### QP-013 — Human review (P0)
Users shall be able to mark findings as confirmed, dismissed, or requiring investigation, with reviewer and timestamp recorded.

## 7. Finding taxonomy

- **Contradiction:** Two or more evidence-backed claims are incompatible under a defined comparison rule.
- **Potential inconsistency:** Evidence appears misaligned but needs context or semantic review.
- **Unknown:** Available evidence cannot establish an answer.
- **Staleness:** Evidence is older or superseded relative to a newer source/version.
- **Dependency impact:** An entity is reachable from the changed entity through supported relationships.
- **Unsupported inference:** A candidate relationship or claim lacks support and must not be stated as fact.

## 8. Non-functional requirements

- Workspace/tenant isolation enforced server-side.
- File size/type validation and safe handling of untrusted artifacts.
- No secrets committed to source control.
- No arbitrary execution of uploaded source code in the MVP.
- Provenance includes source, version/hash, location where available, parser/version, and extraction timestamp.
- Deterministic extraction and graph traversal remain separate from LLM reasoning.
- Model calls use minimum necessary context and log model/version, purpose, and token/cost metadata without exposing secrets.
- Ingestion is observable, retryable where safe, and idempotent for identical source/version inputs.
- Material findings are explainable and reviewable.

## 9. MVP acceptance criteria

The benchmark must include known true relationships, seeded contradictions, consistent controls, and deliberately missing information.

The MVP is acceptable for a technical demonstration only when:

1. Supported artifacts can be ingested with source metadata and hashes.
2. Extracted facts retain source references where available.
3. The system builds a graph from supported facts and relationships.
4. Seeded contradictions are detected and presented with both sides of evidence.
5. Consistent control cases are not incorrectly reported as contradictions.
6. Unknowns are presented as questions or gaps, not factual claims.
7. A proposed change yields impacted entities with inspectable paths.
8. A reviewer can confirm, dismiss, or request investigation.
9. Automated tests cover parsers, reconciliation rules, graph traversal, and core APIs.

Initial quantitative targets to measure (not assumed results): at least 90% recall on seeded contradictions, 100% evidence citation coverage for material findings, and zero unsupported relationships presented as confirmed facts. Precision and false-positive rate must be reported alongside recall.

## 10. Out of scope for the first MVP

- Replacing Jira, GitHub, CI systems, or test automation platforms
- Autonomous code changes or production actions
- Arbitrary execution of uploaded repositories
- Full enterprise SSO, billing, and organization administration
- Broad language/database support before benchmark validation
- Claims of complete application understanding

## 11. Open product questions

- Which source formats produce the highest customer value in discovery interviews?
- How should conflicting evidence be prioritised when sources have different authority?
- What minimum evidence is required before assigning a risk level?
- Which integrations are essential for a first paid pilot?
- What hosting and data-retention model will target customers accept?
