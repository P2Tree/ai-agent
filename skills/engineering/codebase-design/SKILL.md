---
name: codebase-design
description: Shared vocabulary and discipline for deep modules. Use when designing or improving a module interface/seam, making code testable, deepening a shallow module, comparing alternative interfaces, or when other skills need deep-module vocabulary. 触发词：接口设计、seam 位置、模块可测试性、模块加深、接口方案对比。
---

# Codebase Design

Design **deep modules**: much behavior behind a small interface, at a clean seam, testable through that interface. Aim for leverage for callers, locality for maintainers, testability for everyone.

This is a **reference**, not a workflow; consult it when an interface/seam decision is made, not as a separate stage or for pure implementation tasks. When designing an interface, consult `docs/architecture.md`, relevant `docs/adr/`, and `docs/agents/glossary.md` if present—relevant sections only; reuse docs already loaded.

## When Other Skills Call It

- **writing-plans**: before an Interfaces block when the task defines/changes an interface or seam.
- **implement**: before Task 1 if the plan's Interfaces block is missing/vague.
- **diagnose**: when no correct regression-test seam exists; use the vocabulary to describe the gap.
- **improve-architecture**: when naming candidates and before design-it-twice on the chosen candidate.
- **code-review**: when the diff changes a public interface or seam; judge depth and seam placement.

## Glossary

Use these terms exactly; don't substitute "component", "service", "API", or "boundary".

- **Module**: anything with an interface and implementation—function, class, package, or tier-spanning slice. _Avoid_: unit, component, service.
- **Interface**: everything a caller must know: type signature plus invariants, ordering, error modes, configuration, performance. _Avoid_: API, signature (too narrow).
- **Implementation**: what's inside the module. Distinct from **Adapter** (which describes role at a seam, not substance). Reach for "adapter" when the seam is the topic; "implementation" otherwise.
- **Depth**: leverage at the interface—behavior a caller/test gets per unit of interface learned. **Deep** = lots behind a small interface; **shallow** = interface nearly as complex as implementation.
- **Seam** _(Michael Feathers)_: a place where behavior can change without editing there; where a module's interface lives. Where to put the seam is a separate design decision. _Avoid_: boundary (overloaded with DDD's bounded context).
- **Adapter**: a concrete thing satisfying an interface at a seam.
- **Leverage**: what callers get from depth—capability per interface learned; one implementation pays back across N call sites and M tests.
- **Locality**: what maintainers get—change, bugs, knowledge, verification concentrate in one place.

## Principles

- **Depth is a property of the interface, not the implementation.** Internally a deep module may have small mockable parts and internal seams; they aren't part of the interface.
- **The deletion test.** Delete the module: if complexity vanishes it was a pass-through; if complexity reappears across N callers it earned its keep.
- **The interface is the test surface.** Callers and tests cross the same seam; needing to test past the interface signals the wrong shape.
- **One adapter = hypothetical seam; two = real.** Don't add a seam unless something varies across it.
- **Designing for testability:** accept dependencies instead of creating them, return results instead of side effects, and keep the surface small (fewer methods/params).

**Relationships:** a Module has one Interface; Depth is measured against that Interface; a Seam is where the Interface lives; an Adapter satisfies the Interface at a Seam; Depth produces Leverage for callers and Locality for maintainers.

**Rejected framings:** depth as implementation-lines/interface-lines (rewards padding—use depth-as-leverage); "interface" as a TS `interface` keyword or public methods (too narrow); "boundary" (overloaded—say seam or interface).

## Going Deeper

- **Deepening a cluster given its dependencies**: [deepening.md](references/deepening.md) — dependency categories, seam discipline, replace-don't-layer testing.
- **Exploring alternative interfaces**: [design-it-twice.md](references/design-it-twice.md) — parallel subagents design several radically different interfaces, then compare depth, locality, and seam placement.
