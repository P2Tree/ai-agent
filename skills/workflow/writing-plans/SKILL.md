---
name: writing-plans
description: Write comprehensive implementation plans with bite-sized tasks. Use when you have a spec or requirements for a multi-step task, before touching code.
---

# Writing Plans

Write for an engineer who has not seen this codebase or spec. They can make idiomatic choices once they know the exact interface and test; document what they cannot know: files, names/signatures, spec values, and the test proving each task. Bite-sized tasks. DRY. YAGNI. TDD. Frequent commits.

## Pre-flight

- Read `docs/agents/glossary.md` and relevant `docs/adr/` (legacy `GLOSSARY.md`: read and tell the user to migrate to `docs/agents/glossary.md`); check `docs/architecture.md` for module boundaries and relevant `docs/research/` when findings matter (relevant sections only; reuse loaded docs). Use their terms and flag tasks contradicting an ADR.
- Read the source spec; only the latest relevant spec is authoritative. Record issue IDs and whether this plan covers one issue or the whole spec.
- Add `**Status:** draft | approved | implemented | superseded` and `**Date:** YYYY-MM-DD`.
- If the task changes an interface or seam, invoke **codebase-design** before the Interfaces block.

**Source spec:** `docs/specs/YYYY-MM-DD-<kebab-case-name>.md` · **Save plans to:** `docs/plans/YYYY-MM-DD-<kebab-case-name>.md` · **Language:** match an entirely-English source spec/PRD; otherwise follow the source.

## Scope, Files, and Tasks

- If the spec covers independent subsystems, suggest one plan per subsystem; each plan produces working, testable software on its own.
- Map files before tasks: one clear responsibility per file; files that change together stay together; follow existing patterns; split only files you are already touching.
- A task is the smallest unit with its own test cycle and a fresh reviewer's gate; fold setup, config, scaffolding, and docs into the task that needs them. Split only where a reviewer could reject one task while approving its neighbor.
- Each step is one action with a checkable result: write failing test → watch it fail → minimal code → watch it pass → commit.

**Test-first plan:**
- Test only at **pre-agreed seams**; list what each catches/misses and confirm with the user. Fewer, higher seams are better—ideally one.
- Each task is a **vertical slice**: one test → minimal implementation → repeat; never write all tests first (horizontal slicing).
- Each test step names the test and assertions, with expected values from the spec, a known-good literal, or a worked example—never recomputed the way the code computes them (tautological test). Boundary mocks match the real dependency via recorded response, docs/types, or contract test—never invented responses (mock drift).
- The implementer must **watch the test fail, then pass**; expected output is real output, not "should pass".
- Refactoring is not part of red-green; put it in review/cleanup or **code-review**.

## Plan Header

```markdown
# [Feature Name] Implementation Plan

> Use implement to implement this plan task-by-task.

**Spec:** `docs/specs/YYYY-MM-DD-<kebab-case-name>.md`
**Related docs:** [relevant `docs/adr/` / `docs/research/` paths]
**Goal:** [One sentence]
**Architecture:** [2-3 sentences]
**Tech Stack:** [Key technologies]
## Global Constraints

[Project-wide requirements from the spec—version floors, dependency limits, naming/copy rules, platform requirements—one line each, exact values verbatim. Inherited by every task.]

## Review Focus

[Up to five input classes or failure modes the spec implies but no task tests, most likely first: name the input/condition and expected behavior, and add the test to its owning task. Spec silence is not permission to break the program.]
---
```

## Task Structure

````markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py:123-145`
- Test: `tests/exact/path/to/test.py`
**Interfaces:**
- Consumes: [exact signatures from earlier tasks]
- Produces: [exact names/params/returns later tasks rely on]

- [ ] **Step 1: Write the failing test**
```python
def test_specific_behavior():
    result = function(input)
    assert result == expected
```
- [ ] **Step 2: Run test to verify it fails**
Run: `pytest tests/path/test.py::test_name -v` · Expected: FAIL "function not defined"
- [ ] **Step 3: Implement `function(input: InputType) -> ResultType` in `exact/path/to/file.py`**
One line on the approach when signature and test leave a choice; code block only for algorithms they don't determine.
- [ ] **Step 4: Run test to verify it passes**
Run: `pytest tests/path/test.py::test_name -v` · Expected: PASS
- [ ] **Step 5: Commit**
```bash
git add tests/path/test.py src/path/file.py
git commit -m "feat: add specific feature"
```
````

A step is done when the implementer can write exactly one reasonable thing from it: a test step gives the test code and spec values; a code step gives exact signature, file, and pinned values (body only for non-obvious algorithms or fixed copy); a verification step gives command + passing output; a reference to another task uses its Interfaces block. Placeholders like "TBD", "handle edge cases", "add appropriate validation" decide nothing—if a plan is longer than the code it describes, replace bodies with signatures and test names.

## Self-Review

Check against the spec yourself (no subagent):
1. **Spec coverage:** a task exists for every requirement.
2. **Step scan:** each step permits exactly one reasonable implementation; no deciding-nothing gaps or transcribed bodies.
3. **Consistency:** types, signatures, property names match; ADR contradictions flagged; glossary terms used; codebase-design consulted for interface changes.
4. **Review Focus:** each listed failure mode has a test in its owning task; empty means checked and none.
5. **Proportion:** replace code blocks with signatures/test names if code dominates.

Fix inline; add a task for any uncovered requirement.

## Execution Handoff

After saving and self-reviewing, link the plan and ask the user to review it. If they already chose an execution method, confirm the plan captures what they want and wait for review before implementing; otherwise recommend one with a sentence (task independence, task size/context pressure, cost of a shipped mistake):

- **Subagent-driven** — fresh implementer + fresh reviewer per task, then whole-branch review; most thorough, costs context per task.
- **Inline** — one session implements all tasks, then one fresh whole-branch review; fastest, review only at the end.

Then use **implement**.
