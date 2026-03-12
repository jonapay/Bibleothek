# Product Specification (v0/v1)

## 1) Purpose
This repository defines a structured Christian research library foundation, not a generic devotional app. The system should support careful study of Bible translations, textual traditions, manuscripts, and church literature with transparent relationship mapping and scholarly caution.

## 2) Target Users
- Theology students and researchers
- Pastors and teachers doing source-aware preparation
- Historically interested lay users needing guided, reliable structure
- Future content curators and maintainers of the knowledge graph

## 3) Core Knowledge Domains
v0/v1 must support robust modeling and navigation for:
1. German Bible translations (initial focus):
   - Elberfelder
   - Schlachter
   - Hoffnung für alle
   - Luther
   - Zürcher
2. Textual traditions and text-critical foundations:
   - Masoretic Text, Septuagint, Textus Receptus, Byzantine/Majority, Nestle-Aland, UBS, Biblia Hebraica, Vulgate, Peshitta
3. Manuscripts and textual witnesses:
   - Dead Sea Scrolls, Aleppo Codex, Leningrad Codex
   - Major NT codices and papyri
4. Church literature worlds:
   - Church Fathers
   - Apocrypha/deuterocanonical corpora
   - Councils
   - Orthodox, Catholic, Protestant groupings
5. Dependency and influence relationships:
   - Direct source usage
   - Indirect textual influence
   - Editorial/ecclesial tradition pathways

## 4) Non-Goals (for now)
- No full production app scaffold.
- No immersive 3D implementation.
- No shallow “one-lineage” claims that collapse complex textual histories.
- No claims beyond evidence captured in `sources.md`.

## 5) Future UI Metaphor: The Library Room
Future UX should feel like entering a scholarly Christian library room:
- Librarian desk as orientation hub
- Shelves for major domains
- Click-through from shelf to structured research views
- Clear visual understanding of chronology and dependency relationships

This metaphor is a **future interaction layer**, not the primary implementation target for v0.

## 6) Content Model vs Visual Metaphor
- **Content model**: authoritative internal structure for entities, attributes, relationships, provenance, uncertainty.
- **Visual metaphor**: a presentation strategy (2D now, optional 3D later).

The content model must remain valid independent of UI style.

## 7) First Implementation Philosophy
1. Research-first
2. Data-model-first
3. UI-second

Practical implication: evidence quality, relationship fidelity, and source traceability gate interface expansion.

## 8) Quality Standards
- Traceable source references for non-trivial claims
- Explicit uncertainty and confidence notes
- Clear distinction between historical witness, printed edition, and modern translation
- Reproducible documentation updates in project memory files
- Terminology consistency across specs, plans, and sources

## 9) Constraints Against Oversimplification
- Do not flatten manuscript/tradition relationships into a single chain.
- Represent competing or parallel textual traditions where needed.
- Distinguish Hebrew/Greek/Latin/Syriac witness streams.
- Avoid deterministic language unless well supported.
- Prefer “influenced by / based on editorial tradition including …” when direct dependence is not established.
