---
name: decomposing-issues
description: Break a plan, spec, or PRD into independently grabbable tracer-bullet issues on the tracker. Use when converting a plan into issues or creating implementation tickets.
---

# To Issues

Break a plan into independently-grabbable issues using vertical slices (tracer bullets).

## Pre-flight

- Detect GitHub (`gh`) or GitLab (`glab`) from `git remote -v`; if neither, ask where to publish.
- Read `docs/agents/glossary.md` / `docs/adr/` if present (legacy `GLOSSARY.md`: read and tell user to migrate); use project terms and settled decisions.
- Read the source spec from `docs/specs/` when available and reference its path in each issue; relevant sections only, reusing loaded docs.
- Apply `ready-for-agent` / `ready-for-human` only if the tracker already has the label; else ask before creating it.

## Process

1. **Gather context.** Work from conversation context; if the user passes an issue reference (number, URL, path), fetch it and read full body/comments.
2. **Explore (optional).** Explore the codebase if not already done.
3. **Draft vertical slices.** Each issue is a thin vertical slice cutting through ALL integration layers (schema, API, UI, tests), NOT one horizontal layer. Slices may be **HITL** (needs human decision/review) or **AFK** (implementable/mergeable without a human); prefer AFK.

<vertical-slice-rules>
- Each slice delivers a narrow but COMPLETE path through every layer; demoable or verifiable alone
- Prefer thin slices when each is independently valuable; a small spec may produce **one** issue
- Do not split a small change just to produce multiple tickets
</vertical-slice-rules>

4. **Quiz the user.** Present a numbered list with **Title**, **Type** (HITL/AFK), **Blocked by**, **User stories covered** (if any). Ask whether granularity is right, dependencies correct, slices should merge/split, HITL/AFK marks correct. Iterate until approved.
5. **Publish in dependency order** (blockers first so identifiers exist). Language: English if the source plan/spec/PRD is entirely English; otherwise follow the source. Label ready for AFK agents unless instructed otherwise. Use native blocking links when available; otherwise put `Blocked by: #<n>` at the top. Only GitHub/GitLab are supported; if neither, ask before another mechanism.

<issue-template>
## Parent (optional)

The parent issue's title followed by its reference on the tracker (omit when none).

## What to build

A concise end-to-end behavior description, not layer-by-layer implementation. Avoid file paths/code snippets—they go stale. Exception: a prototype snippet encoding a decision (state machine, reducer, schema, type shape) may be inlined and noted as from a prototype; keep only decision-rich parts.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

## Blocked by

- A reference to each blocking ticket, or "None - can start immediately" if no blockers.

</issue-template>

Do NOT close or modify any parent issue.

## Next Steps

- **writing-plans** — parallel/multi-person work: one plan per issue; single-agent sequential work: one plan for the whole spec with tasks mapped to issue IDs.
- **implement** — execute once plans are written, with verification gates.
