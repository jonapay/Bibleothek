# Roadmap (Milestone-Based)

## Milestone 0 — Project Operating System
**Objective**
Establish durable project governance and memory structure for Codex-assisted work.

**Deliverables**
- Core operating docs (`AGENTS.md`, `spec.md`, `plans.md`, `status.md`, `decisions.md`, `sources.md`, `backlog.md`, `README.md`)
- Reusable prompt templates under `prompts/`

**Acceptance Criteria**
- Reading order and update rules are explicit
- Project scope and non-goals are documented
- Initial ADRs and source register template exist

**Out of Scope**
- Product feature code
- Full application scaffold

---

## Milestone 1 — Deep Research Ingestion & Source Normalization
**Objective**
Collect and normalize high-quality source references for translations, traditions, manuscripts, and church literature.

**Deliverables**
- Curated source registry entries with provenance and confidence
- Normalized naming conventions and identifier strategy
- Initial uncertainty flags for contested claims

**Acceptance Criteria**
- Every key domain has documented primary/secondary source paths
- “To verify” entries are progressively resolved with notes
- No unsupported lineage claims remain unqualified

**Out of Scope**
- Advanced UI
- Automated parsing pipelines unless explicitly requested

---

## Milestone 2 — Data Model Foundation
**Objective**
Define a rigorous content schema for entities and relationship edges.

**Deliverables**
- Model for: translations, editions, manuscripts, works, authors, traditions
- Relationship edge taxonomy (direct dependency, indirect influence, citation, uncertainty)
- Validation rules and example records

**Acceptance Criteria**
- Schema can represent parallel and contested textual histories
- Distinctions among witness/edition/translation are enforceable
- Model supports future visualization without redesign

**Out of Scope**
- Highly polished frontend
- Immersive/3D metaphors

---

## Milestone 3 — First Static UI Slice
**Objective**
Provide a minimal, static exploration surface for the core content model.

**Deliverables**
- Simple browse view of major domains
- Static relationship view examples
- Clear labels for confidence and uncertainty

**Acceptance Criteria**
- Users can navigate the main knowledge domains
- At least one relationship chain is shown with evidence references
- UI does not distort model semantics

**Out of Scope**
- Full interaction system
- Performance optimization for large datasets

---

## Milestone 4 — Richer Browsing & Relationship Views
**Objective**
Enable practical research flows across interconnected domains.

**Deliverables**
- Multi-entity filtering and cross-link traversal
- Timeline and dependency-oriented views (2D)
- Improved provenance display and comparison aids

**Acceptance Criteria**
- Users can trace relationships across traditions/manuscripts/translations
- Uncertainty and competing views remain visible
- Research workflow is viable without immersive UI

**Out of Scope**
- Production-grade 3D environment

---

## Milestone 5 — Optional 3D Library Room Metaphor
**Objective**
Evaluate and optionally prototype a 3D room interface as an enhancement layer.

**Deliverables**
- UX concept and technical feasibility notes
- Optional prototype mapping shelves/desk metaphor to real data views

**Acceptance Criteria**
- 3D layer remains faithful to underlying content model
- No loss of research clarity or source traceability
- 2D experience remains first-class fallback

**Out of Scope**
- Mandatory 3D adoption
- Replacing core research workflows with visual spectacle
