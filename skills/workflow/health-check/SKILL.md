---
name: health-check
description: "Audit and repair the current project's agent environment — docs, config, scripts, and conventions — for contradictions, stale paths, context bloat, and hallucination risks. Use when the user asks for an agent environment health check, a document consistency audit, or cleanup of agent docs/configs."
disable-model-invocation: true
---

# Health Check

Audit and repair the current project's **agent environment**: the docs, configs, scripts, and conventions that ai-agent skills rely on. This is a maintenance skill, **not an initializer**: missing optional docs are not defects, and it never scaffolds a repo just to make it look complete.

Run it when adopting ai-agent skills in an existing repo, after doc conventions or files are migrated, when docs such as `GLOSSARY.md` and `domain.md` conflict, or periodically to keep agent docs lean. Do not use it as a session retro (use **retro**), a code architecture review (use **improve-architecture**), or an issue/PR management flow.

## Principles

- Explore first; stay read-only until the user confirms remediation.
- Cite evidence (`file:line` or path) for every finding; verify against the filesystem, git, and config; mark uncertain claims **needs confirmation**.
- Reuse before adding: one canonical source per fact; link existing docs instead of copying content; delete no-ops and stale layers.
- Minimize context load: read only the docs/sections a check needs; reuse docs already loaded in this conversation; inspect headings/grep before full reads.
- Do not create optional docs, edit application code, change tracker labels, or create branches/PRs.

## Process

### 1. Inventory (read-only)

Inspect existing state without assuming:

- `CLAUDE.md` / `AGENTS.md`: which exists, size, pointers, duplicated or stale blocks.
- `docs/` and `docs/agents/`: actual tree, filenames, and document roles.
- Legacy paths: `GLOSSARY.md`, `GLOSSARY-MAP.md`, `CONTEXT.md`, `CONTEXT-MAP.md`, `docs/agents/domain.md`, `.out-of-scope/`, old root-level teach files, etc.
- References: relative links, paths, commands, and cross-document links (spec ↔ research/prototype/ADR, plan ↔ spec, review ↔ spec/plan, architecture ↔ ADR/source).
- Repo/tracker state relevant to docs: `git remote`, documented tracker/label conventions, bounded-context signals.
- Scripts/configs referenced by docs: `package.json` scripts, CI workflows, hooks, build/tool commands, config paths; never print sensitive values.
- Existing agent-only docs split out of `CLAUDE.md`/`AGENTS.md` into `docs/agents/` and the pointers to them.

### 2. Check

Run the relevant checks in [checks](references/checks.md), grouped into:

1. Structure and path conventions
2. Content consistency and conflicts
3. Scripts and configuration availability
4. Context minimization and hallucination risk
5. Legacy setup/domain/tracker conventions

Skip checks for files or concepts that do not exist; never flag absent optional docs as failures.

### 3. Report

Output findings **in the conversation only** (no report file by default), ordered by severity:

```text
[Critical|Important|Minor] [category] path:line — problem; impact; proposed fix
```

Include checked areas with no findings, and a separate **needs confirmation** list for ambiguous or domain-dependent decisions. Be concise and evidence-based; do not speculate.

### 4. Confirm and remediate

Wait for the user to confirm which findings to fix unless they already asked to fix all. Apply minimal edits:

- Fix broken/stale references and pointers; align duplicate or conflicting docs to one canonical source; ask the user when the correct version is a domain decision.
- Migrate legacy paths only with confirmation; preserve user content and history; do not create optional docs to fill gaps.
- Split oversized `CLAUDE.md`/`AGENTS.md` module detail into `docs/agents/` with pointers; remove no-ops and duplicates using the writing-for-agents principles in `create-skill`'s references when available.
- Repair cross-document metadata/links (spec `Sources`, plan `Spec`/`Related docs`, review spec/plan/standards links, architecture ADR links) as needed.

Never touch application code, tracker labels, issues, branches, or PRs here.

### 5. Re-check

Re-run the affected checks, confirm conflicts and links are resolved and context load is reduced, and report a concise change summary.

## Boundaries and Next

- **retro** — session-driven improvement after a painful session; hand repo-wide document structure or consistency problems here instead.
- **improve-architecture** — code architecture friction; **arch-doc** regenerates or aligns `docs/architecture.md` when it conflicts with the code.
- **triage** — issue tracker labels, triage state, and issue/PR operations.
- **finish-work** — commit, PR, branch/worktree, and issue finalization.
- **grill-me** — resolve a conflict that needs a domain decision rather than document cleanup.
