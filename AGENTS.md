# AGENTS.md

## Mission
Build and maintain a **research-first operating system** for a Christian scholarly library product. Prioritize factual integrity, traceable sources, and durable project memory over rapid UI construction.

## Required Reading Order (every meaningful task)
1. `AGENTS.md`
2. `spec.md`
3. `plans.md`
4. `status.md`
5. `decisions.md`
6. `sources.md`
7. `backlog.md` (for deferred ideas)

## Scope Control
- Do only what the task asks.
- Do **not** scaffold broad product code unless explicitly requested.
- Keep implementation aligned with current milestone in `plans.md`.
- Put nice-to-have ideas into `backlog.md`, not active files.

## Research Integrity Rules
- Never invent historical facts, textual dependencies, or manuscript claims.
- Distinguish clearly between **direct dependencies**, **indirect influence**, and **uncertain/contested relationships**.
- Never claim a modern translation derives from a single codex unless verified and cited.
- Preserve uncertainty explicitly where evidence is incomplete.
- Record new findings and confidence in `sources.md`.

## Persistent Project Memory Update Rules
For every meaningful task:
- Update `status.md`.
- Update `sources.md` when research findings/sources are added or revised.
- Update `decisions.md` for architectural/structural decisions.
- Add deferred ideas to `backlog.md`.

## Protected Files
- `spec.md` is protected: **do not rewrite or significantly reshape it unless explicitly requested**.
- Keep historical logs (`decisions.md`, `status.md`, `sources.md`) append- and audit-friendly.

## Architectural Discipline
- Content model and evidence graph first; UI metaphor second.
- Model relationships explicitly (translation, edition, manuscript, tradition, influence, citation, uncertainty).
- Favor reversible, documented decisions over convenience shortcuts.

## Verification Checklist (before finishing)
- Scope respected and no unauthorized app scaffolding.
- Required memory files updated appropriately.
- Claims are qualified and not overstated.
- If code changed: run relevant verification/tests and report results.
- If no code changed: state that docs-only validation was performed.
