---
name: implement
description: Implement a plan, spec, PRD, issue, or stated requirement with test-first execution and code review. Use when asked to implement a feature, execute a plan, or carry out a spec/PRD/issue (e.g. 帮我实现这个功能).
---

# Implement

Execute settled work from a plan, spec, PRD, issue, or conversation requirement through test-first implementation, verification, commits, and code review.

Modes: **inline** (one context), **subagent-driven** (fresh implementer + reviewer per task), **parallel** (independent domains; optional, never default).

**Continuous execution:** run every task without asking "should I continue?". Decide conflicts yourself and ledger them as `Ruling: <decision> — <why> — <cost if wrong>`. Stop only for an irreversible/destructive action, a security-sensitive action, a side effect outside the branch/project norms require asking about, or an input where every path is a guess.

## Identify the Input

1. **Explicit wins.** Use a named plan/spec/PRD/issue (path, URL, number, title). For an issue, fetch its body and linked spec, and state its title first; ask if ambiguous.
2. **Otherwise infer** the latest confirmed artifact in order: plan in conversation or `docs/plans/`; spec/PRD in conversation, `docs/specs/`, or tracker; issue description; branch/recent commits/PR context; stated requirement. Follow linked artifacts (plan → spec, issue → spec).
3. **State the inferred input** in one line (what, source path/issue/conversation) before starting; let the user correct it.
4. **Ask only when it changes the work:** plausible candidates conflict, the reference won't resolve, or no actionable input exists.

**Authority on conflict:** current user instruction > spec/PRD requirements > issue acceptance scope > plan task order > conversation notes. Record a `Ruling:` for reconciled conflicts; stop if irreversible or unresolvable.

**No plan:** for a small clear task, derive a short task list/ledger from the spec/PRD/issue/conversation. If scope or requirements are fuzzy, or design decisions/formal breakdown are needed, recommend **brainstorming** / **grill-me** / **writing-plans** instead of guessing.

## Choose Mode and Set Up

Present inline, subagent-driven, or optional parallel with a recommendation based on task independence, size/context pressure, and review needs; the user decides.

1. **Workspace.** Stay in the user's existing worktree; don't create branches/worktrees. Never implement on main/master without explicit consent. PRs, ticket updates, branch/worktree cleanup belong to **finish-work**.
2. **Ledger.** Keep a runtime ledger outside the repo at `<cache>/ai-agent/sdd/<repo-basename>/<input>/progress.md` (`<cache>`: `$XDG_CACHE_HOME` or `~/.cache`, `%LOCALAPPDATA%` on Windows). First line `# SDD ledger — input: <path/issue/description>`; append progress there, never commit it.
3. **Read the input and project docs.** Spec/PRD is binding for requirements, plan is its argument, issue defines scope/acceptance; note Global Constraints. Also load relevant `docs/agents/glossary.md`, `docs/adr/`, and `docs/architecture.md` when present—relevant sections only, reusing docs already in context. Note in the ledger when no spec is reachable (rulings provisional).
4. **Task graph.** Respect blocking edges and work the **frontier** in dependency order; if no breakdown exists, derive one and ledger it.
5. **Interfaces.** Pre-flight scan for producer/consumer conflicts and ledger rulings (or `Pre-flight: no shared interfaces`). If an Interfaces block is missing/vague, invoke **codebase-design** and amend the plan before Task 1.
6. **Resume** at the first task without `Task <N>: complete` in the ledger; trust the ledger and `git log` over memory.

Details: [execution details](references/execution-details.md).

## Test-First Execution

- Test only at **pre-agreed seams**; confirm them before Task 1 if missing.
- Each task: write the failing test, watch it fail, implement minimally, watch it pass. Never write all tests first (horizontal slicing).
- Expected values come from the spec or a known-good literal, never recomputed the way the code computes them (tautological test). Boundary mocks match the real dependency (recorded response, docs/types, contract test)—no invented mock behavior (mock drift).
- Run typechecking and the relevant test file regularly; run the full suite after each task and once at the end, naming pre-existing failures.
- Refactoring belongs to **code-review**.

## Execution Modes

### Inline

For each task: record `BASE` (`git rev-parse HEAD`); work steps in order and compare real output to every `Expected:`; use **diagnose** for wrong code, and ledger a ruling for a wrong plan. Commit as the plan says (`BASE` is the review range, not `HEAD~1`).

**Completion contract:** every named test exists and ran this session (you read the output); final test run passed now; every `Expected:` matched real output; every deviation has a `Ruling:`; living docs updated or flagged. Append `Task <N>: complete (commits <base7>..<head7>, tests: <cmd> → <result>)`. A failing run records nothing.

### Subagent-Driven

For each task: write a task brief file (where it fits, brief path, earlier interfaces, rulings, report path—no prior-task history). Brief with **context pointers** to spec/ticket/research/commits; delegate all hands-on work including debugging; every subagent starts fresh.

The implementer works, tests, commits, writes a full report file, and returns only status, commits, test summary, and concerns; it never spawns a reviewer. On `DONE`, create a `BASE..HEAD` review package and dispatch the task reviewer with brief, report, package paths, and Global Constraints verbatim. Handle `DONE_WITH_CONCERNS` / `NEEDS_CONTEXT` / `BLOCKED` per [execution details](references/execution-details.md). Fix spec failures and Critical/Important findings in capped rounds ending with a scoped re-review; past the cap, park with a ruling. Append `Task <N>: complete (...)` or `... <K> parked`.

Never dispatch multiple implementer subagents in parallel. Reviewers never spawn subagents. The mode choice is consent; an inline choice means no subagents. Let subagents explore surrounding code freely; don't cap findings. Optional exploration subagent notes live outside the repo. Soft timeout: report elapsed time and ask whether to wait or cancel; never cancel on your own.

**Model tiers:** mechanical (1–2 files, clear spec) → cheapest; integration/debugging → standard; architecture/final review/fix rounds 4–5 → most capable. Specify the model on every dispatch; turn count beats token price.

Templates: [implementer](references/implementer-prompt.md), [task reviewer](references/task-reviewer-prompt.md), [re-review](references/re-review-prompt.md).

### Parallel (Optional)

Only when the user chooses it, for 3+ independent failures with no shared state. Create one focused task per domain and dispatch them in the same response; review summaries, check conflicts, run the full suite, and spot-check claims.

## Final Review

Review the whole session range from a file-based package (commit list, stat, full diff), not by reloading the diff.

1. Commit all work and record the session base; run **code-review** with a fresh agent over **all session commits** (or a labeled separate self-review pass). Use the most capable model.
2. Re-grade findings by user-visible effect, not the reviewer's label or spec silence.
3. Critical/Important → one fix pass (each fix red→green, suite green, commit on top). Minor → ledger under `Deferred minors`; don't fix unasked. `Declined to judge` becomes recorded rulings.
4. Check living docs for drift. Delete the run workspace when clean, then use **finish-work** for PR/tickets/branch cleanup and pass the latest `docs/review/` report path.

## Red Flags

- Inferring input silently or overlooking a linked spec/ticket.
- Acting on fuzzy requirements instead of recommending brainstorming/grill-me/writing-plans.
- Skipping reviews/verification, moving on with open Critical/Important issues, or unledgered deviation.
- Fixing minors unasked or accepting "close enough" on spec compliance.
- Creating PRs, updating tickets, or managing branches/worktrees here.
- Implementing on main/master without explicit consent.

## Next Steps

- **code-review** — fresh agent that did not write the code.
- **finish-work** — verify tests, commit, create PR, update/resolve tickets, clean branches/worktrees.
