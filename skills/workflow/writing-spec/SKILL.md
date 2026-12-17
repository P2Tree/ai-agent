---
name: writing-spec
description: Turn settled discussion, research, or prototype findings into a spec or PRD, then save it locally or publish/update it on the issue tracker. Use when the user asks to write a spec, 写 spec, 整理成 spec, write or update a PRD, or update an issue with requirements. Only use when key decisions are settled; if open questions remain, recommend grill-me first.
---

# Writing Spec

Turn decisions that are already settled into a durable spec: synthesize what is known, confirm testing seams, write one spec with the shared template, self-review it, and save or publish it. This is a synthesis step, **not** an interview — decisions come from the conversation, codebase, research, and prototypes. If a new open decision appears while writing, stop and recommend **grill-me** rather than inventing an answer.

## Pre-flight

- Read `docs/agents/glossary.md` / `docs/adr/` if they exist; use the project's terms and respect settled decisions. If only the legacy `GLOSSARY.md` exists, read it and tell the user to migrate to `docs/agents/glossary.md`.
- Reuse existing docs: read relevant `docs/architecture.md`, `docs/research/`, and existing `docs/specs/` for context and prior decisions. Read only the sections that bear on this feature, and reuse anything already loaded in this conversation.
- Choose the destination:
  - **Default — local spec:** `docs/specs/YYYY-MM-DD-<kebab-case-name>.md` (user preference overrides).
  - **External requirements document:** if the user requests one, or the work clearly needs one for a team/stakeholder/tracker, detect the tracker from `git remote -v` (GitHub `gh` or GitLab `glab`) and ask whether to publish a new PRD/issue from the template or update an existing issue. If neither tracker is detected, ask where to publish.
- Explore the repo to understand the current state of the codebase if you haven't already.

## 1. Size the Work

Once you understand what is being specified, say how big the work is in plain words; the user can override it.

- **A small change** — a short spec: what you already covered together, written down.
- **A project** — the full template below.

If it grows mid-task, stop, say so, and step up a size. If it is really several independent projects, say so, agree on an order, and specify them one at a time.

## 2. Confirm Testing Seams

Sketch out the seams at which you will test the feature. Existing seams are preferred to new ones; use the highest seam possible. If a new seam is needed, propose it at the highest point you can. Fewer seams across the codebase is better — the ideal is one.

Check with the user that these seams match their expectations.

## 3. Write the Spec

Use the unified template below. Add `**Status:** draft | approved | implemented | superseded` and `**Date:** YYYY-MM-DD`; old specs are historical records, not living truth. Add `**Sources:**` linking the relevant `docs/research/` files, prototype branch, ADRs, or prior specs this spec builds on. **Language:** if the conversation and source materials are entirely English, write in English; otherwise follow the source language.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective: why it matters, who it is for, and why now. Include goals, non-goals, and anti-goals where they shape the solution.

## Solution

The solution from the user's perspective, including the chosen approach and why the alternatives were rejected.

## User Stories

A LONG, numbered list of user stories. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

This list of user stories should be extremely extensive and cover all aspects of the feature.

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Approaches considered, which one was picked, and what is left to the builder
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions
- Constraints

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts — not a working demo, just the important bits.

## Testing Decisions

A list of testing decisions that were made. Include:

- A description of what makes a good test (only test external behavior, not implementation details)
- Which modules will be tested, and the seams chosen for them
- Prior art for the tests (i.e. similar types of tests in the codebase)

## Out of Scope

A description of the things that are out of scope for this spec, including non-goals and anti-goals.

## Further Notes

Any further notes about the feature, including constraints or open points left to the builder.

</spec-template>

## 4. Builder Check (Project-Scale Only)

Ask first whether to use a fresh subagent or self-review. If approved, give it the spec path, product context, and suggested focus areas, and let it read the repo as needed. Use the [builder check prompt](references/builder-check-prompt.md) as a starting point. Ask for questions, why each matters, and what answer would change; do not cap the count. Sort the result into:

- **answered already** — put the answer in the document;
- **minor** — settle yourself and mark it as your call;
- **theirs** — only the user can answer.

If it runs long, tell the user and ask whether to keep waiting or cancel and self-review; never cancel on your own. Without a subagent, read it as that builder yourself.

## 5. Self-Review

Review the spec for placeholders, contradictions, ambiguity, and scope using [spec review](references/spec-review.md), fixing issues inline.

## 6. Save or Publish

- **Local spec:** save to `docs/specs/YYYY-MM-DD-<kebab-case-name>.md` (user preference overrides) and commit. Report the path.
- **New PRD/issue:** publish to the project issue tracker using the template. Apply the `ready-for-agent` triage label only if the tracker already has one; otherwise ask before creating it unless instructed otherwise.
- **Update existing issue:** update the issue body with the spec content, preserving useful context/comments, and apply any requested label/status changes.

Then ask the user to review the written spec before proceeding. If they request changes, make them and re-run the self-review.

<HARD-GATE>
Nothing gets built until the user approves the spec. Building includes product code, scaffolding, installing dependencies, creating projects, and invoking an implementation skill. Reading and exploring are fine. If the user asks to change the spec, update it and wait for approval again.
</HARD-GATE>

## Next

- **writing-plans** — turn the approved spec into an implementation plan.
- **implement** — for a small, well-understood change, implement directly from the approved spec once the user approves it.

## Red Flags

- Interviewing the user about requirements instead of synthesizing what is already known.
- Writing the spec while the decision frontier still has open branches — recommend **grill-me** first.
- Including file paths or code snippets that will go stale; only decision-rich prototype snippets are exempt.
- Starting implementation before the user approves the spec.
