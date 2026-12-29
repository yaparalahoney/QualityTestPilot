# Architecture Decision Records

## ADR-001: Start with a modular monolith

**Status:** Accepted  
**Decision:** Build the MVP as a modular monolith with explicit boundaries for workspace, ingestion, parsers, evidence, graph, reconciliation, change impact, AI reasoning, and reporting.

**Context:** A solo-built MVP does not benefit from microservice deployment and operational overhead before domain boundaries and workloads are understood.

**Consequences:** Easier local development and end-to-end debugging. Modules must avoid tight coupling so they can be extracted later if needed.

## ADR-002: PostgreSQL is the initial system of record

**Status:** Accepted  
**Decision:** Use PostgreSQL for structured records, JSON evidence payloads, relationships, audit history, and initial node/edge graph storage.

**Context:** The early product needs transactional integrity, structured queries, versioned evidence, and graph-like traversal without operating multiple databases.

**Consequences:** Use relational node/edge tables and recursive queries for bounded traversal. Re-evaluate a graph database only after real query/scale limitations are measured.

## ADR-003: Separate deterministic analysis from LLM reasoning

**Status:** Accepted  
**Decision:** Use deterministic parsers and rules for extraction, supported comparisons, and graph traversal. Use OpenAI for bounded semantic interpretation, explanation, and investigation-question generation.

**Context:** Probabilistic model output is not a reliable source of truth for syntax, declared constraints, or graph reachability.

**Consequences:** Every LLM output is schema-validated and linked to evidence. AI unavailability must not disable deterministic capabilities.

## ADR-004: Preserve evidence provenance as a first-class model

**Status:** Accepted  
**Decision:** Store source identity, content hash/version, artifact location, parser version, and extraction timestamp for each evidence item.

**Context:** The product's trust proposition depends on being able to show why a finding exists and whether the evidence changed.

**Consequences:** Provenance fields are designed into ingestion and data models from the beginning.

## ADR-005: OpenAI first, provider abstraction at application boundary

**Status:** Accepted  
**Decision:** Use OpenAI for the first AI implementation, called through an internal interface rather than directly throughout business modules.

**Context:** OpenAI is selected for the first implementation while avoiding irreversible coupling to one SDK or response format.

**Consequences:** Model IDs, structured-output schemas, retries, token usage, and provider errors are centralised.

## ADR-006: Do not execute untrusted uploaded source code in the MVP

**Status:** Accepted  
**Decision:** Parse static artifacts only. Do not run uploaded repositories, scripts, migrations, or binaries.

**Context:** Arbitrary execution creates unacceptable security risk for an early SaaS prototype.

**Consequences:** Runtime evidence and execution-based behaviour discovery are later capabilities requiring isolated, ephemeral execution environments and explicit consent.
