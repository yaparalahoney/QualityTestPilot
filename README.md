# QualityPilot

**Evidence-driven Application Intelligence and Change Impact Engine**

QualityPilot helps QA and engineering teams reconstruct application knowledge from technical and functional evidence, identify contradictions and unknowns, and explain the potential impact of software changes.

> Product thesis: QualityPilot does not merely map software dependencies. It reconciles what a system is believed to do with what available evidence shows.

## Product direction

- **Users:** QA engineers, QA leads, developers, and engineering managers.
- **Vision:** A real multi-tenant SaaS product.
- **Initial AI provider:** OpenAI, behind an application-level provider abstraction.
- **Validation applications:** A deliberately synthetic e-commerce application and a suitable open-source application.
- **Differentiation hypothesis:** Evidence-first cross-artifact reconciliation, explicit uncertainty, and traceable change-impact reasoning.

## MVP evidence inputs

1. TypeScript/JavaScript source code
2. OpenAPI specifications
3. PostgreSQL DDL/schema artifacts
4. Requirements and acceptance criteria
5. Playwright tests

The first proof of concept will build a provenance-aware application model, identify seeded cross-source inconsistencies, distinguish unknowns from contradictions, and explain dependency paths for a proposed change.

## Product principles

- Evidence before conclusions.
- Unknown means unknown; do not invent certainty.
- Every material finding links to its source and location where available.
- Separate deterministic parsing/graph analysis from probabilistic AI reasoning.
- Human review for consequential conclusions.
- Tenant isolation, secure artifact handling, and auditable processing.

## Documentation

- [Product requirements](docs/product/product-requirements.md)
- [System architecture](docs/architecture/system-architecture.md)
- [Architecture decisions](docs/architecture/architecture-decisions.md)
- [Experiment 001](docs/experiments/experiment-001.md)
- [Development backlog](docs/project/backlog.md)

## Status

**Foundation / discovery stage.** This repository currently captures product direction and implementation plan. No production functionality is claimed yet.

## Development

The application scaffold will be added after verifying the local Node.js/npm environment and selecting compatible dependency versions.

Never commit API keys, access tokens, production data, or customer source code. Use `.env.local` for local secrets and keep it out of version control.
