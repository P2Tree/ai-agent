---
name: writing-spec
description: Turn settled decisions into a spec or PRD, saved locally or published/updated on the tracker. Use when asked to write a spec, PRD, or update an issue (写 spec/整理成 spec). If decisions are open, use grill-me first.
---

# Writing Spec

Turn settled decisions into a durable spec: synthesize what is known, confirm testing seams, write one spec with the shared template, self-review it, and save or publish it. This is synthesis, **not** an interview. If a new open decision appears, stop and recommend **grill-me** rather than inventing an answer.

## Pre-flight

- Read `docs/agents/glossary.md` and relevant `docs/adr/` (legacy `GLOSSARY.md`: read and tell the user to migrate to `docs/agents/glossary.md`); reuse their terms and settled decisions.
- Read relevant `docs/architecture.md`, `docs/research/`, and existing `docs/specs/` for context and prior decisions; relevant sections only, reusing docs already in context.
- Choose the destination:
  - **Local spec (default):** `docs/specs/YYYY-MM-DD-<kebab-case-name>.md` (user preference overrides).
  - **External requirements document:** if requested or clearly needed for a team/stakeholder/tracker, detect GitHub `gh` / GitLab `glab` from `git remote -v` and ask whether to publish a new PRD/issue from the template or update an existing issue. If neither tracker is detected, ask where to publish.
- Explore the repo if not already explored.

## 1. Size the Work

Say how big the work is in plain words; the user can override. A small change → short spec (what you covered together, written down). A project → full template below. If it grows, stop and step up a size; if several independent projects, agree an order and specify them one at a time.

## 2. Confirm Testing Seams

Sketch where you will test: prefer existing seams, use the highest seam possible, propose new seams at the highest point, and keep the count minimal—ideally one. Check with the user that these match expectations.

## 3. Write the Spec

Use the unified template. Add `**Status:** draft | approved | implemented | superseded`, `**Date:** YYYY-MM-DD`, and `**Sources:**` linking relevant `docs/research/` files, prototype branch, ADRs, or prior specs. Old specs are historical, not living truth. **Language:** English if the conversation and sources are entirely English; otherwise follow the source.

<spec-template>

## Problem Statement

The user-facing problem: why it matters, who it is for, why now. Include goals, non-goals, and anti-goals where they shape the solution.

## Solution

The user-facing solution, chosen approach, and why alternatives were rejected.

## User Stories

A LONG, numbered list in the format `As an <actor>, I want a <feature>, so that <benefit>`. Cover every aspect of the feature (e.g. "As a mobile bank customer, I want to see account balances, so that I can make better spending decisions").

## Implementation Decisions

- Modules built/modified and their interfaces
- Approaches considered, chosen approach, and what is left to the builder
- Technical clarifications, architectural decisions, schema changes, API contracts, interactions, constraints

No specific file paths or code snippets (they go stale). Exception: a prototype snippet that encodes a decision more precisely than prose (state machine, reducer, schema, type shape)—inline the decision-rich parts and note it came from a prototype.

## Testing Decisions

- What makes a good test (external behavior only, not implementation details)
- Modules to test and the seams chosen for them
- Prior art from similar tests in the codebase

## Out of Scope

Non-goals, anti-goals, and excluded work.

## Further Notes

Any remaining constraints or open points left to the builder.

</spec-template>

## 4. Builder Check (Project-Scale Only)

Ask whether to use a fresh subagent or self-review. If approved, give it the spec path, product context, and suggested focus areas; let it read the repo as needed, using [builder check prompt](references/builder-check-prompt.md) as a start. Ask for questions, why each matters, and what answer would change; no finding cap. Sort results into **answered already** (put in doc), **minor** (settle and mark as your call), **theirs** (only user can answer). If it runs long, tell the user and ask whether to wait or cancel and self-review; never cancel on your own. Without a subagent, read as that builder yourself.

## 5. Self-Review

Review for placeholders, contradictions, ambiguity, and scope using [spec review](references/spec-review.md); fix inline.

## 6. Save, Publish, and Approve

- **Local spec:** save to `docs/specs/YYYY-MM-DD-<kebab-case-name>.md` (user preference overrides), commit, and report the path.
- **New PRD/issue:** publish to the tracker using the template. Apply `ready-for-agent` only if the tracker already has it; otherwise ask before creating labels unless instructed.
- **Update existing issue:** update the issue body with the spec, preserving useful context/comments, and apply requested label/status changes.

Ask the user to review; incorporate requested changes and re-run self-review.

<HARD-GATE>
Nothing gets built until the user approves the spec. Building includes product code, scaffolding, dependencies, projects, and invoking an implementation skill; reading and exploring are fine. If the user asks for changes, update and wait for approval again.
</HARD-GATE>

## Next

- **writing-plans** — turn the approved spec into an implementation plan.
- **implement** — for a small, well-understood change, implement directly from the approved spec.

## Red Flags

- Interviewing about requirements instead of synthesizing what is known.
- Writing while the decision frontier still has open branches — recommend **grill-me**.
- Including stale file paths/code snippets (except decision-rich prototype snippets).
- Starting implementation before user approval.
