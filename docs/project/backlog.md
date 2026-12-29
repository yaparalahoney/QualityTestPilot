# QualityPilot Implementation Backlog

Priorities: P0 = required for first proof of concept; P1 = next increment.

## Epic 0 — Foundation

- [ ] QP-DEV-001 Scaffold Next.js + TypeScript application.
- [ ] QP-DEV-002 Configure formatting, lint, typecheck, and test scripts.
- [ ] QP-DEV-003 Add CI workflow for lint, typecheck, tests, and build.
- [ ] QP-DEV-004 Add configuration validation and safe environment-variable example.
- [ ] QP-DEV-005 Add initial product shell and workspace navigation.
- [ ] QP-DEV-006 Add architecture and contribution documentation.

## Epic 1 — Workspace and evidence

- [ ] QP-DEV-010 Define workspace/application domain types.
- [ ] QP-DEV-011 Design PostgreSQL schema and tenant scoping.
- [ ] QP-DEV-012 Add Prisma schema and initial migration.
- [ ] QP-DEV-013 Implement evidence upload validation and storage abstraction.
- [ ] QP-DEV-014 Implement content hashing and idempotent ingestion records.
- [ ] QP-DEV-015 Implement ingestion status/error reporting.

## Epic 2 — Parsers

- [ ] QP-DEV-020 Define normalised claim and provenance contracts.
- [ ] QP-DEV-021 Implement requirements Markdown/JSON parser.
- [ ] QP-DEV-022 Implement OpenAPI parser adapter.
- [ ] QP-DEV-023 Implement PostgreSQL DDL parser adapter.
- [ ] QP-DEV-024 Evaluate and implement TypeScript/JavaScript AST extraction.
- [ ] QP-DEV-025 Implement Playwright test parser (P1).
- [ ] QP-DEV-026 Add parser fixtures, unit tests, and unsupported syntax reports.

## Epic 3 — Knowledge model

- [ ] QP-DEV-030 Define knowledge node/edge types and evidence links.
- [ ] QP-DEV-031 Persist nodes and edges with tenant constraints.
- [ ] QP-DEV-032 Implement graph query and bounded traversal service.
- [ ] QP-DEV-033 Build first evidence explorer/graph UI.

## Epic 4 — Reconciliation

- [ ] QP-DEV-040 Define contradiction, inconsistency, unknown, and staleness taxonomy.
- [ ] QP-DEV-041 Implement deterministic requiredness/nullability comparison.
- [ ] QP-DEV-042 Implement uniqueness/constraint comparison.
- [ ] QP-DEV-043 Implement evidence-linked finding persistence.
- [ ] QP-DEV-044 Add human finding review workflow.
- [ ] QP-DEV-045 Add OpenAI provider boundary and validated structured outputs.
- [ ] QP-DEV-046 Add bounded AI explanations and investigation questions.

## Epic 5 — Change impact

- [ ] QP-DEV-050 Define proposed change input model.
- [ ] QP-DEV-051 Implement dependency traversal and impacted entity paths.
- [ ] QP-DEV-052 Implement explainable risk factors (avoid opaque scores).
- [ ] QP-DEV-053 Generate evidence-backed change impact report.

## Epic 6 — Validation and release

- [ ] QP-DEV-060 Create synthetic ShopSphere application artifacts.
- [ ] QP-DEV-061 Create independent benchmark ground truth.
- [ ] QP-DEV-062 Measure parser accuracy and reconciliation precision/recall.
- [ ] QP-DEV-063 Validate on selected open-source application.
- [ ] QP-DEV-064 Add Playwright product E2E tests.
- [ ] QP-DEV-065 Document limitations, demo flow, and deployment instructions.

## Definition of Done

A backlog item is complete only when:
- Acceptance criteria are met.
- Relevant automated tests pass.
- Errors and unsupported cases are handled.
- Security/privacy implications are reviewed.
- Documentation is updated where behaviour or architecture changes.
- Changes are committed with a meaningful message.
