---
name: implement
description: Implement a plan, spec, PRD, issue description, or described requirement end-to-end with test-first execution and code review. Use when the user asks to implement a feature, execute a plan, carry out a spec/PRD/issue, fix an implementation task, or says "帮我实现这个功能", "start implementing", or "implement this". If the request is still an undeveloped idea, use brainstorming or grill-me first; if it needs a formal task plan, use writing-plans.
---

# Implement

Execute settled work from any usable input — a plan document, spec, PRD, issue description, or requirements stated in the conversation — through test-first implementation, verification, commits, and code review.

Three modes: **inline** (one context), **subagent-driven** (fresh implementer + reviewer per task), and **parallel** (independent domains concurrently; optional only, never the default).

**Continuous execution:** execute every task without pausing to ask "should I continue?". **Rulings, not stalls:** decide conflicts and ambiguities yourself, record them as `Ruling: <decision> — <why> — <cost if wrong>`, and keep going. Only four things stop you: an irreversible/destructive operation, a security-sensitive action, a side effect outside the current branch/project that norms require asking about, and an input so broken that every path is a guess.

## Identify the Input

Before setup, resolve what to implement:

1. **Explicit wins.** If the user names a plan, spec, PRD, or issue/ticket (path, URL, number, or title), use it. For an issue/ticket reference, fetch its body and any linked spec, and state the title before starting. If the reference is ambiguous, ask.
2. **Infer from context when unspecified.** Prefer the most recent confirmed artifact, in this order: a plan document in the conversation or `docs/plans/`; a spec or PRD in the conversation, `docs/specs/`, or the issue tracker; an issue/ticket description; current branch, recent commits, or PR context; requirements stated in the user's message or conversation.
3. **Follow linked artifacts.** A plan points to its spec; a spec/PRD may point to issues; an issue may link to its spec. Read what is needed for requirements and constraints.
4. **State the inferred input** in one line before starting: what you are implementing and where it came from (path, issue, or "from this conversation"). Let the user correct it.
5. **Ask only when it changes the work:** multiple plausible candidates conflict, the reference cannot be resolved, or no actionable input exists.

**Authority when sources disagree:** current explicit user instruction > spec/PRD requirements > issue/ticket acceptance scope > plan task order > conversation notes. Record a `Ruling:` for a reconciled conflict; stop if the conflict is irreversible or unresolvable.

**No plan yet:** for a small, clear task, derive a short task list/ledger directly from the spec, PRD, issue, or conversation. If requirements or scope are still fuzzy, or the work needs design decisions or a formal task breakdown, stop and recommend **brainstorming** / **grill-me** / **writing-plans** instead of guessing.

## Choose Execution Mode

Present the modes with a recommendation; the user decides. State the inputs behind the recommendation: task independence, task count/context pressure, and whether per-task review is needed.

1. **Inline** — one context, one final review. Best for coupled tasks, a plan that fits in context, and a mid-tier session model.
2. **Subagent-Driven** — fresh implementer and reviewer per task. Best for independent tasks, long plans that may hit context limits, and per-task review gates.
3. **Parallel** — optional; one agent per independent domain. Best for 3+ unrelated failures with no shared state. Do not use parallel orchestration unless the user chooses it.

## Shared Setup

1. **Respect the branch workspace.** If the user already works in an isolated worktree, stay there; don't create worktrees or branches for them. Never implement on main/master without explicit consent. Branch finalization, PR creation, ticket updates, and worktree cleanup belong to **finish-work**.
2. **Create a ledger**, not just todos. Conversation memory does not survive compaction; the ledger and `git log` do. Keep it **outside the repository** at `<cache>/ai-agent/sdd/<repo-basename>/<input>/progress.md`, where `<cache>` is `$XDG_CACHE_HOME` or `~/.cache` on Unix, `%LOCALAPPDATA%` on Windows. First line: `# SDD ledger — input: <path/issue/description>`. It is runtime scratch; never commit it.
3. **Read the resolved input.** The spec/PRD is the binding authority for requirements; a plan is its argument, and an issue/ticket defines scope and acceptance. Note Global Constraints if present. If no spec is reachable, note that in the ledger — rulings are provisional. Also load `docs/agents/glossary.md`, relevant `docs/adr/`, and `docs/architecture.md` when present for terms, constraints, and module map; read only relevant sections and reuse docs already loaded in this conversation.
4. **Order tasks as a task graph.** When the input has multiple tickets or tasks, respect blocking edges and work the **frontier** (tasks whose blockers are done) in dependency order. If there is no task breakdown, derive one from the input and record it in the ledger.
5. **Pre-flight interface scan.** For every task consuming an earlier task's output, add a ledger row: producer, consumer, what was found. Record a ruling for each conflict. If tasks share nothing, write `Pre-flight: no shared interfaces`.
6. **Check for an existing ledger** and resume at the first task without a `Task <N>: complete` line. Trust the ledger and `git log` over recollection.
7. **Check the plan's interfaces.** Before Task 1, if an Interfaces block is missing or vague, invoke **codebase-design** and amend the plan before coding.

Details: [execution details](references/execution-details.md).

## Test-First Execution

- Test only at **pre-agreed seams**. If the input doesn't list them, list and confirm them before Task 1.
- For each task: write the failing test, run it and watch it fail, write the minimum implementation, run it and watch it pass.
- Never write all tests first; that is horizontal slicing.
- Expected values come from the spec, a known-good literal, or a worked example — never recomputed the way the code computes them (tautological test).
- Boundary mocks must match what the real dependency does — take their behaviour from a recorded response, docs or types, or a contract test; invented mock behaviour hides bugs (mock drift).
- Run typechecking and the relevant single test file regularly while working; run the full project suite after each task and once at the end, reporting pre-existing failures by name.
- Refactoring belongs to **code-review**, not the red-green loop.

## Mode 1: Inline Execution

For each task:

1. Read the task brief and record `BASE` (`git rev-parse HEAD`).
2. Work the steps in order. For every command with an `Expected:` line, run it and compare real output.
3. If code is wrong, use **diagnose**; never patch the symptom. If the plan is wrong, rule on the smallest change satisfying the spec and ledger it.
4. Commit as the plan says. `BASE` is the review range, never `HEAD~1`.
5. **Completion contract** (all must be true before marking complete):
   - every named test exists and ran in this session, and you read the output;
   - the task's final test run passed — the command you just ran, not an earlier run or "should pass";
   - every `Expected:` was compared against real output;
   - every deviation has a `Ruling:` line;
   - affected living docs (README, CLAUDE.md/AGENTS.md, architecture doc, user guide) are updated or explicitly flagged.
6. Append `Task <N>: complete (commits <base7>..<head7>, tests: <cmd> → <result>)` and mark the todo complete. A failing run records nothing.

## Mode 2: Subagent-Driven Development

For each task:

1. Record `BASE`. Write the task brief to a file; the dispatch gives the brief path, not the whole input. Include only: where the task fits, the brief path, interfaces from earlier tasks, your ambiguity rulings, and the report-file path. Never paste accumulated prior-task history.
2. Brief with **context pointers**: point at the spec/PRD, ticket, research notes, and earlier commits instead of duplicating them. Delegate all hands-on work, including debugging, to the implementer; each subagent starts with a fresh context window.
3. The implementer works, tests, commits, and writes a full report file, returning only status, commits, a one-line test summary, and concerns. The implementer must not spawn its own reviewer.
4. On `DONE`, create a review package file for the `BASE..HEAD` range and dispatch the task reviewer with the brief, report, and package paths plus the Global Constraints verbatim.
5. On `DONE_WITH_CONCERNS`, `NEEDS_CONTEXT`, or `BLOCKED`, handle per [execution details](references/execution-details.md).
6. **Fix loop** on spec failure or any Critical/Important finding. Each round ends with a scoped re-review. Rounds are capped; past the cap, adjudicate and park with a ruling instead of looping forever.
7. Append `Task <N>: complete (commits <base7>..<head7>, review clean)` or `... <K> parked`, then move on.

Never dispatch multiple implementation subagents in parallel. Reviewers never spawn subagents.

### Subagent Contract

- The mode choice is the consent: if the user chose inline, do not dispatch subagents.
- Brief: goal, required inputs, suggested files/interfaces, and real constraints. Let the implementer or reviewer read surrounding code; do not artificially limit exploration.
- For large inputs, optionally dispatch an exploration subagent to save notes outside the repo and point implementers at those notes.
- Reviewers may read beyond the diff to verify a concrete risk; require checked files, unverified items, and findings with evidence. Do not cap findings.
- Soft timeout: at the threshold, tell the user how long it has run and ask whether to keep waiting or cancel and fall back. Never cancel on your own.
- Default to no nested subagents.

### Model Selection

- **Mechanical** (1–2 files, complete spec): cheapest tier.
- **Integration / debugging**: standard tier.
- **Architecture, final review, fix rounds 4–5**: most capable available tier.
- Specify the model explicitly on every dispatch; an omitted model inherits the session's.
- Turn count beats token price: cheap models often take 2–3× the turns.

Templates: [implementer](references/implementer-prompt.md), [task reviewer](references/task-reviewer-prompt.md), [re-review](references/re-review-prompt.md).

## Mode 3: Parallel Agent Dispatch (Optional)

Use only when the user chooses it, for multiple independent failures in different subsystems with no shared state. Do not use when failures are related, need full-system context, or agents would interfere.

1. **Identify independent domains** by what is broken.
2. **Create focused tasks**: one domain, self-contained context, specific output.
3. **Dispatch in the same response.** Multiple dispatches in one assistant turn run concurrently; dispatching one per turn runs them serially. 3+ independent failing files is the usual trigger.
4. **Review and integrate**: read summaries, check conflicts, run the full suite, and spot-check at least one agent's claims.

## Final Review

After all tasks, review the whole session range from a file-based package (commit list, stat, full diff) rather than reloading the diff into context.

1. **Commit before review.** Ensure all work is committed; record the session base commit so the review covers **all commits made in this session**, not just the last task. Run **code-review** with a fresh agent (or perform a separate self-review pass if no subagent is available and say so).
2. Use the most capable model for the review; specify it explicitly.
3. **Re-grade every finding by effect**, not by the reviewer's label or the spec's silence. Grade what a reasonable user gets if it ships.
4. **Critical/Important → one fix pass.** Each fix starts with a failing test, then passes, then the whole suite is green. Commit the fixes on top.
5. **Minor → ledger only** under `Deferred minors`. Do not fix minors in the same pass.
6. Reviewer "Declined to judge" items become your rulings, recorded in the ledger.
7. Check living docs for drift; update or flag outdated README, CLAUDE.md/AGENTS.md, architecture, or user-guide content.
8. Delete this run's workspace when clean, then use **finish-work** for PR creation, ticket updates, and branch/worktree cleanup; pass the latest `docs/review/` report path along.

## Red Flags

- Inferring the wrong input without stating it, or overlooking a linked spec/ticket.
- Acting on fuzzy requirements instead of recommending brainstorming, grill-me, or writing-plans.
- Skipping reviews, verifications, or the final review.
- Making a subagent read the whole input instead of a task brief.
- Starting quality review before spec compliance passes.
- Moving to the next task with open Critical/Important issues.
- Unledgered deviation from the plan.
- Fixing minors unasked, or accepting "close enough" on spec compliance.
- Creating PRs, updating tickets, or managing branches/worktrees here instead of finish-work.
- Starting implementation on main/master without explicit consent.

## Next Steps

- **code-review** — dispatch a fresh agent that did not write the code.
- **finish-work** — verify tests, commit, create a PR, update/resolve tickets, and clean up branches/worktrees.
