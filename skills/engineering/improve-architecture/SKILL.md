---
name: improve-architecture
description: Scan a codebase for deepening/refactoring opportunities using domain language and ADRs. Use for codebase-wide architecture reviews, refactoring opportunities, coupling consolidation, or testability; use codebase-design for one module.
---

# Improve Codebase Architecture

Surface architectural friction and propose **deepening opportunities**—refactors that turn shallow modules deep—for testability and AI-navigability.

## Design Vocabulary and Docs

Call **codebase-design** before naming candidates; use its module/interface/depth/seam/adapter/leverage/locality vocabulary exactly (not "component", "service", "API", "boundary"), including the deletion test, "the interface is the test surface", and "one adapter = hypothetical seam, two = real".

The domain language names good seams; ADRs record decisions not to re-litigate.

Pre-flight:
- Read `docs/agents/glossary.md` and relevant `docs/adr/` if present (legacy `GLOSSARY.md`: read and tell user to migrate); read `docs/architecture.md` if present for the current module map—relevant sections only; reuse loaded docs.
- If a GitHub/GitLab remote exists and a candidate should be recorded, create an issue with `gh`/`glab`.
- Use when you don't know where to refactor; with a specific target, go straight to brainstorming, writing-spec, or writing-plans.

## Process

### 1. Explore

**Scope before scanning: YAGNI.** Weight recently changed areas: take the user's named direction, or walk back `git log --oneline` for hot spots; widen if changes are scattered. Read the glossary and area ADRs first.

Spawn a fresh-context subagent to walk the codebase organically and note friction:
- understanding one concept requires bouncing between many small modules?
- modules **shallow**—interface nearly as complex as implementation?
- pure functions extracted for testability but real bugs hide in how they're called (no **locality**)?
- tightly-coupled modules leaking across seams?
- untested or hard-to-test areas?

Apply the **deletion test**: would deleting it concentrate complexity, or just move it? "Concentrates" is the signal.

### 2. Present Candidates

Numbered list; for each: **Files**, **Problem** (why friction), **Solution** (plain English change), **Benefits** (locality, leverage, tests), **Recommendation strength** (`Strong` / `Worth exploring` / `Speculative`). End with **Top recommendation** and why. For a visual report, write self-contained HTML to OS temp dir and open it.

Use `docs/agents/glossary.md` vocabulary for the domain and codebase-design vocabulary for architecture. If a candidate contradicts an ADR, surface it only when friction warrants reopening ADRs; mark clearly. Don't propose interfaces yet—ask: "Which of these would you like to explore?"

### 3. Grilling Loop

After the user picks a candidate, load **grill-me**'s domain-model conventions (`docs/agents/glossary.md` + `docs/adr/` plus its reference when installed) and walk the design tree: constraints, dependencies, deepened module shape, what sits behind the seam, surviving tests.

As decisions crystallize, update `docs/agents/glossary.md` inline (one term per line, create lazily); offer ADRs only when hard to reverse, surprising without context, and a real trade-off (e.g., user rejects with a load-bearing reason—skip ephemeral/self-evident reasons). For alternative interfaces, use codebase-design's design-it-twice.

## Next Steps

- **brainstorming → grill-me → writing-spec → writing-plans** — turn the approved candidate into settled decisions, spec, and plan.
- **implement** — implement the refactor test-first.
- **arch-doc** — update/create architecture docs if the change is significant.
