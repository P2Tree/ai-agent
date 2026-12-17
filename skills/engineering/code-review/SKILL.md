---
name: code-review
description: Accurate, high-signal code review with calibrated confidence, severity labels, Standards/Spec axes, and a saved report. Use when reviewing code, diffs, uncommitted changes, or PRs.
---

# Code Review

## Author/Reviewer Separation

If you wrote the code, don't review it yourself. Agree on the mode first: fresh subagent, separate session, or inline (low-risk only, labeled self-review). If using a subagent, follow [subagent review](references/subagent-review.md): it may read surrounding code, findings are not capped, and the user decides on timeout. Same context means the same blind spots.

## Core Principle: Confident Only Where Evidence Exists

A review's value is proportional to epistemic honesty. Overstating confidence in unfamiliar territory generates noise, erodes trust, and forces the author to disprove non-issues while real findings drown.

## Rule 1: Diff Discovery, Ask Don't Assert

The highest-value findings come from **comparing old vs new code** and detecting actual behavioral changes. When a change involves semantics you cannot verify, flag it as a question, not a verdict: "If I cannot point to documentation proving the claim, I am guessing." Behavioral changes (different values, offsets, signatures, timing) are the strongest signal—state them as "old vs new" observations and ask whether they're intentional.

| Instead of | Say |
|---|---|
| "This is a bug — the value is overwritten" | "Does step X preserve the state set by the prior call? If not, data may be lost." |
| "The layout is incompatible — consumers will break" | "The field offset changed from A to B. Is the consumer updated?" |

## Rule 2: Calibrate Severity to Confidence

| Confidence | Source | Label |
|---|---|---|
| **High** | Diff shows clear behavioral change, obvious logic error, standard bug pattern | Finding with severity |
| **Medium** | Looks wrong but depends on domain semantics | "Needs confirmation" at suspected severity |
| **Low** | Inferred from unfamiliar APIs/conventions | Question, not finding |

Mixing high- and low-confidence findings at the same severity makes the whole review unreliable.

## Rule 3: Cross-Check What You Can Verify Independently

- **Same-file inconsistencies:** analogous paths using different constants/conventions — ask about intent.
- **Test coverage gaps:** changed paths without tests.
- **Coupled changes:** one module changes and a consumer may need updating.
- **Doc-code drift:** signatures, return types, or field names changed; docs/architecture may be stale (high-confidence).
- **Fallback semantics:** a fallback bypassing stricter validation layers — intentional or a gap?
- **Redundant loop work:** recomputing full payloads for filtering and again downstream — cite the call chain.
- **Responsibility erosion:** methods moved onto a data-only type — design question, not bug.

## Review Process

Four stages; details in [review-process](references/review-process.md).

1. **Context** — Read the PR description and check CI; find the originating spec under `docs/specs/` and load relevant `docs/architecture.md` / `docs/adr/` context (relevant sections only; reuse loaded docs). If the PR is too large to review well, say so.
2. **High-level** — Architecture/design, file organization, test strategy.
3. **Line-by-line** — Logic/correctness, security, performance, maintainability. For tests: behavior rather than mocks/tautologies, no mock drift, edge cases covered. For interface/seam changes use **codebase-design** vocabulary. For web UI changes run the [Web UI review](references/web-ui-review.md) and, if installed, `web-design-guidelines`.
4. **Summary & verdict** — Synthesize findings and strengths; give Approve / Comment / Request Changes. Write the full report to `docs/review/YYYY-MM-DD-<kebab-case-name>.md` (create lazily; user preference overrides), and reply with only a concise review report: verdict, key findings, saved path.

### Two axes: Standards and Spec

Report **Standards** (repo conventions plus the [smell baseline](references/review-process.md#smell-baseline); repo standards override smells, which are always judgement calls) and **Spec** separately so one axis cannot mask the other. The spec is a vision document, not a contract: spec silence is not permission—judge uncovered behavior by what a reasonable user expects and grade by impact. List every deliberately unjudged behavior under **Declined to judge** with the reason.

### Read-only review

Do not modify the code under review, index, or HEAD. Writing the report to `docs/review/` is the only allowed file write. For another version, use a temporary `git worktree` outside the repo. Reviewers do not spawn subagents.

### Leave to tools

Formatting, import order, lint, and simple spelling belong to the toolchain.

## Feedback Rules

Details in [feedback-patterns](references/feedback-patterns.md).

- **Specific and actionable:** "this causes X, consider Y", not "this is wrong".
- **Praise good work** (🎉) and **comment on code, not the author**.
- **Severity labels:** 🔴 blocking · 🟡 important · 🟢 nit · 💡 suggestion · 📚 learning · 🎉 praise.
- **Difficult feedback:** context + specific issue + helpful solution; disagreements: understand → acknowledge → data → escalate → know when to let go.
- **Receiving feedback:** READ → UNDERSTAND → VERIFY → EVALUATE → RESPOND → IMPLEMENT. No performative agreement; clarify unclear items before changing code; verify external claims; YAGNI check; fix blocking → simple → complex; on GitHub reply in the thread.

## Common Pitfalls

Perfectionism, scope creep, rubber stamping, bike shedding, delayed reviews.

## Checklist

- [ ] Critical findings backed by evidence; low-confidence claims framed as questions
- [ ] Behavioral changes identified (old vs new); severity calibrated
- [ ] Tests check behavior, not mocks/tautologies; no mock drift
- [ ] Living docs (README, CLAUDE.md/AGENTS.md, architecture, user guide) checked for drift
- [ ] Four-stage process followed; live docs/fallback/redundant-work checks done
- [ ] Findings labeled with severity and include positive observations
- [ ] Explicit verdict; unjudged behavior under "Declined to judge"
- [ ] Review stayed read-only for code; reviewer had fresh context
- [ ] Full report saved under `docs/review/`; concise reply only

## Next Steps

- **finish-work** — when the review passes, commit, create a PR, and update the issue.
- **diagnose** — when a finding needs deeper investigation rather than a direct fix.
