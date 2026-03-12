# Review Request Prompt Template

## Review Scope
Specify what to review:
- Files or modules
- Type of review (accuracy, architecture, consistency, quality)

## Mandatory Instructions for Codex
1. Read first: `AGENTS.md`, `spec.md`, `plans.md`, `status.md`, `decisions.md`, `sources.md`.
2. Review for scope alignment and architectural discipline.
3. Flag oversimplified lineage/dependency claims.
4. Keep `spec.md` unchanged unless explicitly requested.
5. If review triggers architecture changes, update `decisions.md`.
6. If review uncovers source integrity issues, update `sources.md`.
7. Record review outcome in `status.md`.

## Output Format
- Findings by severity
- Required fixes vs optional improvements
- File-level recommendations
- Project memory updates made
