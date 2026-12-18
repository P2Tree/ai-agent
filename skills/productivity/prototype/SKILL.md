---
name: prototype
description: Build a throwaway prototype to flush out a design question—logic/state model or UI options. Use when the user wants to prototype, sanity-check a design, mock up a UI, explore options, or says "prototype this".
---

# Prototype

A prototype is **throwaway code that answers a question**. The question decides the shape.

## Pick a Branch

- **"Does this logic/state model feel right?"** → one shareable HTML file (free-play buttons + tabbed guided walkthroughs) pushing the state machine through hard cases a non-developer can drive.
- **"What should this look like?"** → several radically different UI variations on one route, switchable via URL search param and a floating bottom bar.

If ambiguous and the user is unreachable, default to the branch matching surrounding code (backend → logic; page/component → UI) and state the assumption.

Before building, read relevant `docs/agents/glossary.md`, `docs/adr/`, and `docs/research/` when present to ground names/constraints; relevant sections only, reusing loaded docs.

## Rules

1. **Throwaway from day one, marked.** Put prototype code near where it will be used but visibly named as a prototype; for UI routes follow the project routing convention, no new top-level structure.
2. **Trivial to run.** UI prototype: one project task-runner command; logic demo: one HTML file.
3. **No persistence by default.** In-memory state; if a database is the question, use a scratch DB/file clearly named "PROTOTYPE — wipe me".
4. **Skip polish.** No tests, error handling beyond runnable, or abstractions.
5. **Surface state.** After each action (logic) or variant switch (UI), render all relevant state so the user sees what changed.
6. **Capture it.** Fold the validated decision into real code; keep the prototype as **primary source** on a throwaway branch (not main), with a context pointer on the implementation issue or future `docs/specs/` spec.

## When Done

Only the **answer** belongs on main: capture the verdict and question in the issue or commit, with a pointer to the throwaway branch. Branch details: [logic prototype](references/logic-prototype.md), [UI prototype](references/ui-prototype.md).

## Next Steps

- **grill-me** — if the prototype raised new decisions.
- **writing-spec** — turn the validated answer into a spec or PRD.
- **writing-plans** — if the design is validated and ready to plan.
- **frontend-design** — if a UI direction was chosen.
