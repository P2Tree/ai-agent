---
name: health-check
description: "Audit and repair the project's agent environment—docs, config, scripts, conventions—for conflicts, stale paths, context bloat, and hallucination risks. Use when asked for an environment health check or document consistency audit."
disable-model-invocation: true
---

# Health Check

Audit and repair the project's **agent environment** (docs, configs, scripts, conventions). This is maintenance, **not initialization**: missing optional docs are not defects, and it never scaffolds a repo to look complete.

Use when adopting ai-agent skills, after doc/file migrations, when docs such as `GLOSSARY.md` and `domain.md` conflict, or periodically to keep docs lean. Not a session retro (**retro**), code architecture review (**improve-architecture**), or issue/PR flow.

## Principles

- Explore read-only first; wait for user confirmation before remediating.
- Cite evidence (`file:line` or path) for every finding; verify against filesystem/git/config; mark uncertain claims **needs confirmation**.
- Reuse before adding: one canonical source per fact; link docs, delete no-ops and stale layers.
- Minimize context load: read only needed docs/sections; reuse docs already in conversation; inspect headings/grep before full reads.
- Never create optional docs, edit application code, change tracker labels, or create branches/PRs.

## Process

1. **Inventory (read-only)** — inspect `CLAUDE.md`/`AGENTS.md` (existence, size, pointers, stale blocks), actual `docs/` and `docs/agents/` trees, legacy paths (`GLOSSARY.md`, `GLOSSARY-MAP.md`, `CONTEXT*.md`, `docs/agents/domain.md`, `.out-of-scope/`, old root-level teach files), cross-links/commands, `git remote`/tracker/label hints, scripts/configs referenced by docs (never print sensitive values), and split-out `docs/agents/` notes.
2. **Check** — run relevant checks from [checks](references/checks.md): structure/paths; content conflicts (glossary/ADR/spec/plan/review/architecture); scripts/config availability; context minimization/hallucination risk; legacy setup/domain/tracker conventions. Skip missing optional concepts; never flag absent optional docs.
3. **Report** — conversation only (no report file by default), ordered by severity:
   `[Critical|Important|Minor] [category] path:line — problem; impact; proposed fix`.
   Include checked areas with no findings and a **needs confirmation** list; concise and evidence-based, no speculation.
4. **Confirm and remediate** — after user confirmation, make minimal edits: fix stale refs/pointers; align conflicting docs to one canonical source (ask when it's a domain decision); migrate legacy paths only with confirmation, preserving content/history; split oversized `CLAUDE.md`/`AGENTS.md` detail into `docs/agents/` with pointers; remove no-ops/duplicates using writing-for-agents principles in `create-skill` references when available; repair cross-doc metadata/links (spec `Sources`, plan `Spec`/`Related docs`, review spec/plan/standards links, architecture ADR links). Never touch application code, tracker labels, issues, branches, or PRs.
5. **Re-check** — rerun affected checks, confirm conflicts/links resolved and context reduced; report a concise change summary.

## Boundaries and Next

- **retro** — session-driven improvement after a painful session; hand repo-wide doc structure/consistency here.
- **improve-architecture** / **arch-doc** — code architecture friction / aligning `docs/architecture.md` with code.
- **triage** — tracker labels, triage state, issue/PR operations.
- **finish-work** — commit, PR, branch/worktree, issue finalization.
- **grill-me** — resolve a conflict needing a domain decision.
