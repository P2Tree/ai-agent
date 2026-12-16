# Execution Details

Supporting detail for `implement`. Read the relevant section when the SKILL points here.

## Input resolution

- Prefer explicit input from the user over inference. If a ticket/issue reference is given, fetch the issue body, comments, and any linked spec; state its title before starting. If the reference matches more than one issue, ask.
- If the input is a plan, read its referenced spec too. If it is a spec/PRD or issue, use its acceptance criteria to derive tasks when no plan exists.
- Record the resolved input in the ledger's first line (`# SDD ledger — input: <path/issue/description>`) and state it to the user in one line.
- When the input is a bare conversation description with unclear scope or missing acceptance criteria, recommend **brainstorming**, **grill-me**, or **writing-plans** instead of inventing requirements.

## Ledger

Each run owns a runtime workspace **outside the repository**:

`<cache>/ai-agent/sdd/<repo-basename>/<input-slug>/`

`<cache>` is `$XDG_CACHE_HOME` or `~/.cache` on Unix, `%LOCALAPPDATA%` on Windows. The ledger is scratch, not project content: never put it in the repo and never commit it.

- First line: `# SDD ledger — input: <path/issue/description>`
- A ledger whose first line names a different input belongs to that input: leave it and start your own.
- One line per task, written in the same message as the commit:
  - `Task <N>: complete (commits <base7>..<head7>, tests: <command> → <result>)`
  - `Task <N>: Ruling: <finding> — <decision and why>`
- After compaction, trust the ledger and `git log` over recollection.
- If the cache is cleared, recover from `git log`; deleting the workspace after final review is fine.
- Older runs stored this at `<repo>/.superpowers/sdd/`. That is runtime scratch too: delete it, or add `.superpowers/` to `.gitignore` if it may reappear.

## Context pointers and exploration

- Brief subagents with pointers to artifacts (spec/PRD path, issue reference, plan path, research notes, prior commits) rather than pasting their contents.
- For a large input, an optional exploration subagent may read the codebase or external docs and save notes in a directory outside the repo. Implementer subagents can then read those notes instead of re-exploring.
- Keep communication sparse: implementers return status, commits, a one-line test summary, and concerns; reviewers return verdicts and file:line evidence.

## Waiting on subagents

- If the harness runs subagents asynchronously, do local work while waiting: ledger updates, the next review package, living-docs checks.
- If the call blocks synchronously, say so instead of pretending to work.
- Track elapsed time. At the soft threshold (about 5–10 minutes), tell the user how long it has run and ask whether to keep waiting or cancel and fall back. The user may choose to wait indefinitely.
- Never cancel a subagent on your own. If the user cancels, do the work inline and label it **self-review**, not independent review.

## Handling implementer reports

- **DONE** — create the review package for `BASE..HEAD` and dispatch the task reviewer.
- **DONE_WITH_CONCERNS** — read the concerns. Correctness concerns must be resolved before review; observations go in the ledger.
- **NEEDS_CONTEXT** — provide the missing context and re-dispatch.
- **BLOCKED** — assess the blocker: add context, upgrade the model, or split the task. Do not retry unchanged.

If the implementer asks questions, answer completely before it starts or continues.

## Fix loop

Triggers on spec ❌, any Critical/Important finding, or a confirmed ⚠️ gap.

- Each round: resume the same implementer agent for rounds 1–3; from round 4, use a model at least one tier higher.
- Scope every round to the findings. New issues outside the fix diff are ledgered for the final review, not added to the loop.
- Each round ends with a scoped re-review of the fix diff only.
- The loop is capped at 4–5 rounds. Past the cap, stop, adjudicate each open finding with a ruling, record it, and move on.
- Never silently discard a finding. "Obviously wrong" findings still get a ruling.

## Final review grading

- Use **code-review** with a fresh agent on all commits made in this session, from the session base commit to `HEAD`. Commit fixes on top.
- The reviewer's severity labels are advice; re-grade by what a reasonable user gets if the change ships.
- Spec silence does not downgrade a finding.
- Critical/Important → one fix pass, each fix RED→GREEN, whole suite green.
- Minor → `Final: minor (deferred): <one-liner>` in the ledger and under "Deferred minors" in the final message. Never fix minors unasked.
- A finding you decline to fix is a ruling, not a silent drop.
- Finish-work owns the PR, ticket updates, and branch/worktree cleanup after the review passes.

## Common rationalizations

| Excuse | Reality |
|--------|---------|
| "I remember what Task N says" | You remember a summary. Read the brief. |
| "Skip watching the test fail" | A test you never saw fail proves nothing. |
| "I'll run the full suite at the end" | Per-step runs show which step broke it; the final run is the contract. |
| "The plan is wrong, I'll just do the right thing" | Do it and ledger the ruling. Unledgered deviation is a decision made in secret. |
| "I'll write the ledger lines later" | Compaction does not wait. One line per task. |
| "Let me check in before the next task" | They chose execution, not progress prompts. Only the four stops stop you. |
| "I reviewed my own diff" | Same author, same blind spots. The final reviewer is the fresh context. |
| "The reviewer said Minor" | The label may have graded the spec's silence. Grade the effect. |
| "The fix is obvious, no failing test needed" | The failing test is the only proof the finding was real and is gone. |
| "I'll fix the minors too" | Every minor is unasked work. Ledger them; the user decides. |
