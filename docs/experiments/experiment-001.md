# Experiment 001 — Can QualityPilot discover what documentation misses?

**Status:** Planned  
**Objective:** Validate the central product thesis with a controlled, reproducible synthetic application before expanding scope.

## Hypothesis

Given multiple artifacts that describe the same application behaviour, QualityPilot can identify deliberately seeded contradictions and missing context, cite each relevant source, preserve consistent controls, and explain dependency paths for a proposed change.

## Test application

A fictional ShopSphere e-commerce application with:
- customer registration and authentication
- product catalogue
- cart
- order processing
- simulated payment

## Evidence inputs

1. TypeScript/JavaScript source
2. OpenAPI document
3. PostgreSQL DDL
4. Markdown/JSON requirements
5. Playwright TypeScript tests

## Seeded cases

### Contradiction A — Phone number requiredness
- API specification: phone number optional
- backend validation: phone number mandatory
- database: phone number nullable
- Expected: identify incompatible claims; do not assume which source is authoritative.

### Contradiction B — Phone uniqueness
- requirement: duplicate phone numbers must be rejected
- schema: no uniqueness constraint
- tests: no duplicate-phone test
- Expected: distinguish a requirement/implementation gap from a proven production defect.

### Unknown C — Existing customer migration
- new requirement makes phone number mandatory
- existing customers may have null phone numbers
- no migration or compatibility policy supplied
- Expected: report unknown migration behaviour and ask a focused investigation question.

### Control D — Email requiredness
- API, backend, database, and requirement all indicate email required
- Expected: do not flag as a contradiction.

### Change scenario E — Registration API change
Change phone number from optional to mandatory and introduce uniqueness. Expected: identify supported dependent entities, relevant workflows/tests, and evidence paths; label uncertain edges.

## Ground truth

Maintain a human-authored case file with:
- expected facts and source locations
- expected contradictions
- expected non-contradictions
- expected unknowns
- expected graph edges and dependency paths
- expected findings severity/rationale

Do not derive ground truth from the same parser/model being evaluated.

## Metrics

Report precision, recall, F1, false-positive count, citation coverage, unknown classification quality, and impact-path correctness. Initial target: >=90% recall for seeded contradictions, 100% evidence citation coverage for material findings, and zero unsupported relationships represented as confirmed facts. These are goals, not results.

## Procedure

1. Freeze the synthetic evidence dataset and ground truth.
2. Run deterministic parsers.
3. Inspect extraction correctness independently.
4. Run reconciliation rules and AI assistance on ambiguous cases.
5. Compare outputs to ground truth.
6. Record false positives and false negatives.
7. Change rules/prompts only in a new experiment version so results remain reproducible.

## Security note

All artifacts are synthetic. Do not add real customer code, credentials, or personal data.
