---
name: decomposing-issues
description: Break a plan, spec, or PRD into independently-grabbable issues on the project issue tracker using tracer-bullet vertical slices. Use when user wants to convert a plan into issues, create implementation tickets, or break down work into issues.
---

# To Issues

Break a plan into independently-grabbable issues using vertical slices (tracer bullets).

## Pre-flight

- Detect the tracker from `git remote -v`: GitHub (`gh`) or GitLab (`glab`). If neither, ask where to publish the issues.
- Read `docs/agents/glossary.md` / `docs/adr/` if they exist; use the project's terms and respect settled decisions. If only the legacy `GLOSSARY.md` exists, read it and tell the user to migrate to `docs/agents/glossary.md`.
- Read the source spec from `docs/specs/` when available and reference its path in each issue so tickets trace back to the spec; read only relevant sections and reuse docs already loaded in this conversation.
- Apply a `ready-for-agent` / `ready-for-human` label only if the tracker already has one; otherwise ask before creating it.

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes an issue reference (issue number, URL, or path) as an argument, fetch it from the issue tracker and read its full body and comments.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code.

### 3. Draft vertical slices

Break the plan into **tracer bullet** issues. Each issue is a thin vertical slice that cuts through ALL integration layers end-to-end, NOT a horizontal slice of one layer.

Slices may be 'HITL' or 'AFK'. HITL slices require human interaction, such as an architectural decision or a design review. AFK slices can be implemented and merged without human interaction. Prefer AFK over HITL where possible.

<vertical-slice-rules>
- Each slice delivers a narrow but COMPLETE path through every layer (schema, API, UI, tests)
- A completed slice is demoable or verifiable on its own
- Prefer thin slices when each is independently valuable; a small spec may legitimately produce **one** issue
- Do not split a small change just to produce multiple tickets
</vertical-slice-rules>

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each slice, show:

- **Title**: short descriptive name
- **Type**: HITL / AFK
- **Blocked by**: which other slices (if any) must complete first
- **User stories covered**: which user stories this addresses (if the source material has them)

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the dependency relationships correct?
- Should any slices be merged or split further?
- Are the correct slices marked as HITL and AFK?

Iterate until the user approves the breakdown.

### 5. Publish the issues to the issue tracker

For each approved slice, publish a new issue to the issue tracker. **Language:** if the source plan/spec/PRD is entirely in English, write the issues in English; otherwise, follow the language used in the source materials. Use the issue body template below. These issues are considered ready for AFK agents, so publish them with the correct triage label unless instructed otherwise.

Publish issues in dependency order (blockers first) so you can reference real issue identifiers in the "Blocked by" field.

- **GitHub/GitLab**: use native blocking links when available; otherwise put `Blocked by: #<n>` at the top of the issue body.
- Only GitHub/GitLab trackers are supported. If neither is detected, ask the user before falling back to any other mechanism.

<issue-template>
## Parent (optional)

The parent issue's title followed by its reference on the tracker (omit when there is no parent).

## What to build

A concise description of this vertical slice. Describe the end-to-end behavior, not layer-by-layer implementation.

Avoid specific file paths or code snippets — they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it here and note briefly that it came from a prototype. Trim to the decision-rich parts — not a working demo, just the important bits.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

## Blocked by

- A reference to the blocking ticket (if any)

Or "None - can start immediately" if no blockers.

</issue-template>

Do NOT close or modify any parent issue.

## Next Steps

- **writing-plans** — for parallel/multi-person work, one plan per issue; for a single agent working sequentially, one plan for the whole spec with tasks mapped to issue IDs.
- **implement** — once plans are written, execute them with verification gates.
