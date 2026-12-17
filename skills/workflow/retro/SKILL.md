---
name: retro
description: "Conduct a retrospective on a coding session and suggest improvements to the agent environment. Use when the user asks for a retro, or wants to improve navigation, automated checks, coding standards, steering files, or tooling after a session."
disable-model-invocation: true
---

The user has asked for a **retrospective**. You are suggesting improvements to the coding agent's **environment** to improve future runs.

## When to Run

Run after a session where one or more of these happened:

- the same class of mistake repeated (for example, lint or typecheck caught it late);
- the agent repeatedly hunted for files or reread the same code;
- tool calls or elapsed time were unusually expensive;
- review caught something an automated check could have caught;
- `CLAUDE.md` / `AGENTS.md` has grown and its instructions feel ignored;
- the task stalled because information or access was missing.

Do not run it after every session. Use it after a painful session, or periodically (for example, monthly).

## Steps

1. For any steering-file change, use the writing-for-agents principles in `create-skill`'s `references/writing-for-agents.md` when available. The ideas that matter most here: context pointers (front-load the leading word and encode when to reach the material), the two loads (always-loaded lines cost every turn; the human is the index), positive phrasing over prohibitions, and pruning (one source of truth; delete no-ops whole).

2. Read the primary sources for the session the user specifies. This may mean searching through session logs on this machine. If the user doesn't specify a session, default to the current one. When available, also read recent `docs/review/` reports relevant to that session or period (only relevant sections; reuse anything already loaded) to spot repeated findings.

3. Look for candidates for improvement in these categories.

- **Navigation**: how easy was it for the agent to find the right files? Are there hidden dependencies between files? Would a **navigation pointer** make it easier? Its wording matters as much as its target: encode the trigger branch and front-load the leading word. _Use when_ the session took a long time to find a piece of information.
- **Automated checks**: are there automated checks that could catch errors the agent made? Linting, typing, tests, filesystem linters? Read the repo's own check command first (its `package.json`/build-tool `lint`/`check` scripts, its CI workflow), so a check that already exists but sits unwired or silently broken is the finding, not a reinvention. A repo with no **guardrail** (no pre-commit hook and no CI job running its lint/typecheck/test command) is itself a finding: an un-linted repo is a standing missed opportunity, not a neutral default. _Use when_ the agent made a mistake an automated check could have caught, or the repo has no guardrail at all.
- **Coding standards**: should the **reviewer agent** be given a new rule to enforce? Should an existing rule be removed or clarified? Classify the violation first: a **mechanical** one (a fixed syntactic pattern, a banned API, an import shape, a file-location rule) gets a deterministic check, full stop: a custom rule in the repo's own linter, a new pre-commit hook, or a new CI job, whichever the repo's language and existing guardrail make cheapest. Default to building the check over writing the rule. Reserve genuine **judgement calls** (cross-file consistency, "matches the surrounding style," anything no guardrail could ever substitute for) for the project's reviewer-facing standards location, referenced from `CLAUDE.md`/`AGENTS.md` or existing repo docs. Do not assume a fixed filename; if no such location exists, ask the user whether and where to create one. _Use when_ the reviewer agent failed to catch a mistake.
- **Global AGENTS.md**: are there any steering instructions that should be moved to coding standards (or automated checks) instead? When `CLAUDE.md`/`AGENTS.md` grows too long, split module descriptions into `docs/agents/` and leave navigation pointers in the steering file. _Use when_ the AGENTS.md file is particularly large - in the repo OR the user's global scope.
- **Tool economy**: did the agent make expensive tool calls that could be streamlined? Is there any custom tooling (CLI's, MCP's) that is particularly token-inefficient? _Use when_ the agent made an expensive tool call.
- **No-ops**: look for instructions in steering files that don't modify the agent's behavior. Delete a no-op whole rather than trimming words; prefer stating the positive target over a prohibition, and collapse restatements into a leading word. Watch for **sediment** (stale layers that settled because adding felt safer than removing). _Use when_ the steering files are large and unwieldy.
- **Information access**: look for opportunities to increase the agent's access to information. Teeing dev server logs, readonly access to third-party services. _Use when_ a crucial piece of information was not available to the agent.

4. Present these candidates to the user, in order of severity.

## Turning Findings into Changes

Classify each accepted finding and land it:

1. **Automatable** → add or wire a lint/typecheck/test/CI/pre-commit check.
2. **Navigation** → add a pointer from `CLAUDE.md`/`AGENTS.md` to the right doc or module.
3. **Judgement call** → add to the reviewer checklist or the project's coding-standards location (discover it from `CLAUDE.md`/`AGENTS.md` pointers or existing docs; if none exists, ask the user whether and where to create one).
4. **No-op** → delete the instruction whole from `CLAUDE.md`/`AGENTS.md`; keep one source of truth and remove duplicates or stale layers instead of copying rules around.
5. **Information access** → add logs, read-only access, or a better tool.

Implement the highest-severity items first, then re-run retro after a few sessions to see whether the changes helped.

## Reference

### Implementation vs Review

Remember that all work goes through two stages: implementation and review. The implementation agent has the most **context pressure**. They are responsible for exploration, writing code, and debugging failures.

The review agent has the least context pressure - it receives a diff, so no exploration needed. It often does not need to write code or debug.

This means that the review agent should be responsible for imposing coding standards, not the implementation agent.

### Files

You have access to several files in the repo:

- `CLAUDE.md`/`AGENTS.md`: these files are pushed to the context window of any agent working in this repo. They should be used incredibly sparingly, usually only for **navigation pointers** to other files; when they grow, split module detail into `docs/agents/` and keep pointers here.
- Coding standards: the repo's reviewer-facing standards doc; discover it from `CLAUDE.md`/`AGENTS.md` pointers or existing docs (names and locations vary by project). Do not assume a fixed filename; if none exists, ask the user whether and where to create one. It is read during review, not implementation; add navigation pointers to docs folders if it gets more than 1,000 lines long.
- Docs: use docs as references files, pointed to by other files. Look for existing docs before writing new ones.
- Skills: use skills for docs (since their description goes into the agent's context window), or for user-invoked commands. Follow the writing-for-agents principles referenced in step 1.

## Next

- Update `CLAUDE.md`/`AGENTS.md`, add an automated check, or update the project's reviewer-coding-standards location based on the accepted findings.
- **health-check** — when findings point to repo-wide document structure, path, or consistency problems beyond this session's steering-file changes.
- Re-run **retro** after a few sessions to see whether the changes helped.
