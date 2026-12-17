# Review Process

Four-stage review process. Each stage has a specific focus — don't skip ahead.

## Scope the diff

Establish what you are reviewing before reading code:

- **Committed work:** compare the fixed point (commit, branch, tag, or default branch) to `HEAD` using the merge base (`git diff <fixed-point>...HEAD`) and list the commits (`git log <fixed-point>..HEAD --oneline`).
- **Uncommitted work:** include staged and unstaged tracked changes **plus untracked files** (`git ls-files --others --exclude-standard`). Untracked files are invisible to a plain `git diff`.
- Confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff is non-empty. A bad ref or empty diff should fail before deeper review.

## Two axes: Standards and Spec

Review changes on two axes and report them separately:

- **Standards:** does the code follow this repo's documented coding standards? Discover standards sources by exploring the repo (`CLAUDE.md`/`AGENTS.md` pointers, `README`, `CONTRIBUTING`, style guides, docs) instead of assuming a fixed filename; anything tooling already enforces is skipped. Where the repo documents nothing, use the smell baseline below as labelled judgement calls. A documented repo standard always overrides a smell, and smells are always judgement calls.
- **Spec:** does the code match the originating issue or spec? Report missing or partial requirements, unrequested scope creep, and requirements that look implemented but wrong; quote the spec line for each finding.

The axes are deliberately independent: code can follow every standard while implementing the wrong thing, or do exactly what the spec asked while breaking repo conventions. Report under `## Standards` and `## Spec` without merging or reranking findings across them. End with one line per axis: finding count and worst issue within that axis.

### Smell baseline

A fixed set of Fowler code smells (_Refactoring_, ch. 3) that applies even when a repo documents nothing. Match against the diff:

- **Mysterious Name**: a name that doesn't reveal what it does or holds. → rename it.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file. → extract one shared shape.
- **Feature Envy**: a method reaching into another object's data more than its own. → move it to the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together. → bundle them into one type.
- **Primitive Obsession**: a primitive standing in for a domain concept. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if` cascade on the same type recurs. → use polymorphism or one shared map.
- **Shotgun Surgery**: one logical change forces scattered edits across many files. → gather what changes together.
- **Divergent Change**: one module is edited for several unrelated reasons. → split so each changes for one reason.
- **Speculative Generality**: abstraction or hooks for needs the spec doesn't have. → delete until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method.
- **Middle Man**: a class or function that mostly just delegates. → call the real target directly.
- **Refused Bequest**: a subclass ignoring most of what it inherits. → drop the inheritance, use composition.

## Phase 1: Context Gathering

Before reading any code:

- Read `docs/agents/glossary.md` and relevant `docs/adr/` if they exist (legacy fallback for glossary: `GLOSSARY.md`; use legacy and tell the user to migrate to `docs/agents/glossary.md`).
- Read relevant `docs/architecture.md` sections and the originating spec under `docs/specs/` (or linked plan) when present; read only what is relevant and reuse anything already loaded in this conversation.
- Read the PR description. What problem does it solve? What approach does it take?
- Check the PR size. If it touches more than ~400 lines of meaningful logic, consider requesting a split. Large PRs get shallow reviews — that's a fact, not a preference.
- Check CI status. Are tests passing? Do you need to understand failures before reviewing?
- Understand the business need. If the "why" is unclear, ask before reviewing the "how."
- Identify the risk surface. Which modules are affected? Who are the consumers?

**Decision point:** If the PR is too large or lacks context, stop and request clarification or a split. Don't review something you can't understand.

## Phase 2: High-Level Review

Read for design and architecture before details:

- **Architecture & design.** Does the change fit the existing architecture? Does it introduce new coupling? Does it follow established patterns or break them?
- **File organization.** Are new files in sensible locations? Are responsibilities well-separated?
- **Test strategy.** Are the right things tested? Do tests cover the stated behavior change, or just the implementation? Are edge cases addressed? Do boundary mocks match what the real dependency does (no mock drift), or do they invent responses that make the test pass?
- **API design.** If the change introduces or modifies a public API, is the interface clean, consistent, and hard to misuse?

**Decision point:** If the design is fundamentally flawed, raise this now. Don't spend time on line-level feedback for a design that needs rethinking.

## Phase 3: Line-by-Line Review

Now read for correctness and quality:

- **Logic & correctness.** Do the conditions cover all cases? Are there off-by-one errors? Does the control flow match the intent?
- **Security.** Input validation, injection risks, auth checks, data exposure.
- **Performance.** Unnecessary allocations, redundant computation, O(n²) where O(n) suffices. Flag with evidence of the call chain.
- **Error handling.** Are errors propagated correctly? Are there silent failures? Does cleanup happen on error paths?
- **Maintainability.** Can a future reader understand this code? Are names clear? Is there implicit coupling?

**Apply Rule 1 & Rule 2 from SKILL.md:** Frame uncertain findings as questions. Calibrate severity to confidence.

## Phase 4: Summary & Verdict

Synthesize and decide:

- **Summarize key concerns** in priority order. Don't make the author reconstruct the important bits from a wall of comments.
- **Highlight strengths.** What did the author do well? Good design, clever solutions, thorough tests — acknowledge them.
- **Give an explicit verdict.** One of:
  - **Approve** — No blocking issues. Suggestions are optional.
  - **Comment** — No blocking issues, but there are suggestions worth considering.
  - **Request Changes** — There are blocking issues that must be addressed before merge.
- **If Requesting Changes:** Be specific about what needs to change and why. Don't leave the author guessing.

## Review Output

- **Default file:** write the full review report to `docs/review/YYYY-MM-DD-<kebab-case-name>.md` (create the directory lazily; derive `<kebab-case-name>` from the PR, branch, or change topic; user preference overrides the path).
- **Full report contents:** verdict, `## Standards` and `## Spec` sections, findings with severity and `file:line` evidence, strengths, `Declined to judge` items with reasons, the reviewed diff/commit range, and links to the spec/plan/standards sources.
- **Direct reply:** only a concise, clear review report — verdict, one-line summary per axis, blocking/important findings with `file:line`, and the saved report path. Do not dump the diff, long evidence, or process narration in the chat reply.
- If the review is read-only, saving this report under `docs/review/` is the only file write; do not modify the code under review.
