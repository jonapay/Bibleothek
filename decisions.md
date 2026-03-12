# Architecture Decision Records (ADRs)

Use this lightweight ADR format for all significant architecture/data decisions.

## ADR Template
- **ADR ID**: ADR-XXXX
- **Date**: YYYY-MM-DD
- **Status**: Proposed | Accepted | Superseded
- **Context**: What problem or pressure exists?
- **Decision**: What is decided?
- **Consequences**:
  - Positive
  - Negative / Trade-offs
- **Alternatives Considered**
- **Follow-up Actions**

---

## ADR-0001 — Research-First Before Implementation
- **Date**: 2026-03-12
- **Status**: Accepted
- **Context**: The domain includes contested textual histories and easy-to-overstate lineage claims.
- **Decision**: Prioritize source curation, verification, and uncertainty capture before substantial product implementation.
- **Consequences**:
  - Positive: Reduces factual errors and rework in downstream modeling/UI.
  - Negative / Trade-offs: Slower visible feature velocity early on.
- **Alternatives Considered**:
  - UI-first prototype followed by research backfill.
- **Follow-up Actions**:
  - Establish source normalization workflow in Milestone 1.

## ADR-0002 — Explicit Relationship Modeling Over Simplified Lineage
- **Date**: 2026-03-12
- **Status**: Accepted
- **Context**: Translation and manuscript histories are multi-source, layered, and sometimes disputed.
- **Decision**: Model direct dependency, indirect influence, editorial tradition, and uncertainty as separate relationship categories.
- **Consequences**:
  - Positive: Preserves historical nuance and supports scholarly use.
  - Negative / Trade-offs: Higher model complexity and curation effort.
- **Alternatives Considered**:
  - Single parent-child lineage graph.
- **Follow-up Actions**:
  - Define relationship edge taxonomy in Milestone 2.

## ADR-0003 — Content System Before Immersive Interface
- **Date**: 2026-03-12
- **Status**: Accepted
- **Context**: A 3D library metaphor is appealing but risks masking unresolved data quality/model issues.
- **Decision**: Build a robust content and relationship system first; treat immersive UI as optional later enhancement.
- **Consequences**:
  - Positive: Keeps UX grounded in verified, reusable data structures.
  - Negative / Trade-offs: Delays highly visual differentiation.
- **Alternatives Considered**:
  - Immediate 3D-first product exploration.
- **Follow-up Actions**:
  - Keep Milestone 5 explicitly optional and model-dependent.
