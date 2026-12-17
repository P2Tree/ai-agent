---
name: retro
description: "Retrospective on a coding session: suggest improvements to the agent environment (navigation, checks, standards, steering files, tooling). Use when the user asks for a retro or environment improvement."
disable-model-invocation: true
---

# Retro

Suggest improvements to the coding agent's **environment** after a session.

## When to Run

After a session where one or more happened: the same mistake class repeated; the agent hunted for files or reread code; tool calls/time were unusually expensive; review caught what an automated check could catch; `CLAUDE.md`/`AGENTS.md` grew and instructions feel ignored; the task stalled for missing information/access. Not after every session—use after a painful one or periodically (e.g., monthly).

## Steps

1. For steering-file changes, use the writing-for-agents principles in `create-skill`'s `references/writing-for-agents.md` when available: context pointers (front-loaded leading word, when to reach), the two loads (always-loaded cost vs human index), positive phrasing, and pruning (one source of truth, delete no-ops whole).
2. Read the session's primary sources (session logs if needed; default current session). When available, also read recent `docs/review/` reports for that session/period (relevant sections only; reuse loaded docs) to spot repeated findings.
3. Find candidates in these categories:
   - **Navigation** — hard-to-find files/dependencies; add or sharpen a navigation pointer (encode the trigger branch, front-load the leading word).
   - **Automated checks** — read the repo's actual lint/typecheck/test command and CI/hooks first; an existing unwired/broken check is the finding, not a new tool. A repo with no guardrail (no pre-commit hook or CI running checks) is itself a finding.
   - **Coding standards** — mechanical violations (fixed pattern, banned API, import shape, file location) get a deterministic linter/hook/CI check; only genuine judgement calls go to the project's reviewer-facing standards location, discovered from `CLAUDE.md`/`AGENTS.md` or existing docs. Don't assume a fixed filename; if none exists, ask whether and where to create one.
   - **Global AGENTS.md** — move steering rules to standards/checks; when `CLAUDE.md`/`AGENTS.md` grows too long, split module descriptions into `docs/agents/` and leave navigation pointers.
   - **Tool economy** — expensive/redundant tool calls; token-inefficient CLIs/MCPs.
   - **No-ops** — instructions that don't change behavior. Delete a no-op whole rather than trimming; prefer positive targets over prohibitions; collapse restatements into a leading word; remove stale **sediment**.
   - **Information access** — logs, read-only third-party access, or a better tool where information was missing.
4. Present candidates ordered by severity.

## Turn Findings into Changes

1. **Automatable** → add/wire lint, typecheck, test, CI, or pre-commit check.
2. **Navigation** → add a pointer from `CLAUDE.md`/`AGENTS.md`.
3. **Judgement call** → add to the reviewer checklist or the project's coding-standards location (discover from `CLAUDE.md`/`AGENTS.md`; if none, ask user where/if to create one).
4. **No-op** → delete the instruction whole; keep one source of truth, don't copy rules around.
5. **Information access** → add logs, read-only access, or a better tool.

Implement highest severity first; re-run retro after a few sessions.

## Notes

- `CLAUDE.md`/`AGENTS.md` enter every working context—use sparingly as **navigation pointers**; split module detail into `docs/agents/`.
- Coding standards are project-specific; discover the reviewer-facing standards doc from `CLAUDE.md`/`AGENTS.md` pointers or existing docs; add pointers if it grows past ~1,000 lines.
- Implementation has high context pressure; the review agent (which only needs a diff) should enforce coding standards.
- Use existing docs before writing new ones; skills are docs whose description stays in context, or user-invoked commands.

## Next

- Apply accepted changes to `CLAUDE.md`/`AGENTS.md`, checks, or the reviewer-standards location.
- **health-check** — for repo-wide document structure, path, or consistency problems beyond this session's steering files.
- Re-run **retro** after a few sessions to check whether changes helped.
