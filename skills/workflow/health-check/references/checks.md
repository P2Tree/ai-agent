# Health Check — Detailed Checks

Check only what exists and is relevant. Cite `file:line` or path evidence; mark ambiguous findings as **needs confirmation**.

## 1. Structure and path conventions

- **Root steering files:** among agent docs, only `CLAUDE.md` / `AGENTS.md` live at the repo root. If both exist, check whether one is a stale duplicate or they contradict each other; don't create one when the other exists.
- **Directory split:** user-facing docs live under `docs/` (`architecture.md`, `adr/`, `contexts/<context>/adr/`, `specs/`, `plans/`, `research/`, `review/`, `out-of-scope/`, `teach/`); agent-only reference docs live under `docs/agents/` (`glossary.md`, `glossary-map.md`, `contexts/<context>/glossary.md`, split-out module notes).
- **Naming:** lowercase kebab-case names; date-prefixed files `YYYY-MM-DD-<kebab-case-name>.md`; ADRs `NNNN-<kebab-case-name>.md`; out-of-scope files `<kebab-case-name>.md`.
- **Legacy paths:** detect `GLOSSARY.md`, `GLOSSARY-MAP.md`, `CONTEXT.md`, `CONTEXT-MAP.md`, `docs/agents/domain.md`, `docs/agents/issue-tracker.md`, `docs/agents/triage-labels.md`, `.out-of-scope/`, and root-level teach files (`MISSION.md`, `RESOURCES.md`, `NOTES.md`, `lessons/`, `reference/`, `learning-records/`, `assets/`). Report conflicts with canonical docs and propose migration only after confirmation.
- **Broken references:** every relative link, path, and cross-document pointer in agent docs resolves to a real file/section; point out orphan docs that no skill or steering file can reach.
- **Cross-document links:** specs link `Sources` (research/prototype/ADR); plans link `Spec` and `Related docs`; reviews link spec/plan/standards; architecture links related ADRs and module sources.

## 2. Content consistency and conflicts

- **Glossary conflicts:** compare `docs/agents/glossary.md`, `docs/agents/glossary-map.md`, `docs/agents/contexts/*/glossary.md`, and any legacy `GLOSSARY.md`/`domain.md`/`CONTEXT.md`. Report duplicate terms with conflicting definitions, map entries pointing at missing files, contexts not matching the glossary map, and glossary terms that contradict ADRs or code-facing docs.
- **Glossary hygiene:** definitions stay short and domain-specific; bold cross-referenced terms; no implementation details/specs mixed into the glossary; avoid vague or contradictory `_Avoid_` lists.
- **ADR consistency:** ADR numbers are unique and sequential; no duplicate or conflicting decisions; ADRs and glossary/spec/plan/architecture statements do not contradict each other; superseded/deleted decision rules are followed.
- **Single source of truth:** the same path, command, keyword, convention, or rule stated in `CLAUDE.md`/`AGENTS.md`, README, docs, and scripts should agree. Report duplicated copies that have drifted; link to one canonical location instead of repeating.
- **Code-change records:** specs have coherent `Status`/`Date`/`Sources`; plans point to an existing spec; review reports point to existing diff/commit ranges and spec/plan paths; statuses and dates are internally consistent and not stale relative to later docs.
- **Tracker and triage conventions:** if docs mention an issue tracker or triage labels, compare them with `git remote` and the referenced tracker/label docs; report mismatches without changing the tracker.
- **Legacy `## Agent skills` blocks** in `CLAUDE.md`/`AGENTS.md`: compare their summaries with the docs actually present; update stale pointers or propose removal after confirmation.

## 3. Scripts and configuration availability

- Paths, scripts, commands, and tool names referenced by docs exist and are spelled correctly (`package.json` scripts, Makefile/Taskfile targets, CI workflows, hooks, build/test commands, config paths).
- Documented test/check commands agree with the repo's actual scripts and CI/pre-commit configuration; report missing or name-mismatched commands.
- Referenced `.env`/config/CI files exist; check existence and usage only, never display sensitive values.
- Optional configuration (issue tracker, triage labels, teach workspace, review directory) is required only when a doc/skill actually uses it; do not report it missing preemptively.

## 4. Context minimization and hallucination risk

- **Steering-file bloat:** `CLAUDE.md` / `AGENTS.md` contain only concise, high-value instructions and pointers; module-level detail should move to `docs/agents/` with pointers left behind.
- **Duplication:** the same meaning is not copied across steering files, docs, and registers; report copies that can drift and point to the canonical source.
- **No-ops and stale layers:** instructions that do not change behavior, prohibitions that can be stated positively, and stale sediment from earlier conventions.
- **Unverifiable claims:** docs should not assert facts without evidence: nonexistent paths/commands, guessed APIs, placeholder/TODO text in normative docs, unsupported claims about code or history. Verify against files/git; mark unknowns **needs confirmation** instead of inventing answers.
- **Missing pointers:** important docs that agents should reach have a clear pointer from `CLAUDE.md`/`AGENTS.md` or a parent doc; pointers front-load the leading word and describe when to reach the material.

## 5. Legacy setup/domain/tracker conventions

Inspired by the old `init-agent-environment` / `setup-matt-pocock-skills` model — inspect and reconcile, **never initialize**:

- **Domain layout:** single-context repos use `docs/agents/glossary.md` + `docs/adr/`; multi-context repos use `docs/agents/glossary-map.md` + `docs/agents/contexts/<context>/glossary.md` + `docs/contexts/<context>/adr/`. Check that the declared layout matches actual files and repo signals (multiple bounded contexts/monorepo packages).
- **Old domain files:** `docs/agents/domain.md`, `GLOSSARY.md`, `GLOSSARY-MAP.md`, `CONTEXT.md`, `CONTEXT-MAP.md` may conflict with the current glossary/ADR structure; report the conflict and propose merging into canonical paths with user confirmation.
- **Issue tracker:** if a legacy `docs/agents/issue-tracker.md` exists or steering files describe tracker conventions, verify they match the actual `git remote` / tracker workflow; stale descriptions are findings, not a reason to recreate configuration files.
- **Triage labels:** if triage label mappings are documented, verify the label names against the tracker when accessible and check that they match `triage` expectations; report mismatches for `triage`/user action instead of changing labels here.
- **No scaffolding:** do not create `## Agent skills` blocks, tracker/label files, or empty domain docs just to match old setup patterns. Only fix documented inconsistencies that actually exist.

## Remediation checklist

- [ ] User confirmed the findings to fix
- [ ] Edits are minimal and preserve unrelated user content/history
- [ ] Canonical paths and single-source-of-truth conventions followed
- [ ] Broken links and stale pointers resolved
- [ ] Context load reduced or not increased
- [ ] Legacy migrations only after confirmation; no unsolicited initialization
- [ ] No application code, tracker labels, issues, branches, or PRs modified
- [ ] Affected checks re-run and reported
