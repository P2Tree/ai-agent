---
name: grill-me
description: Grill the user relentlessly about a plan, decision, or idea in frontier rounds until shared understanding. Use when stress-testing a plan or design, or when the user says "grill me".
---

# Grill Me

Interview the user relentlessly until reaching shared understanding. Map it as a **design tree**: every decision branches into dependent decisions.

## Work in Rounds

The **frontier** is every decision whose prerequisites are settled—the questions you can ask now without guessing at unanswered decisions. Ask the whole frontier in one round, numbered, each with your recommended answer; wait for answers before the next round. Word each question so "yes" accepts your recommendation.

```
❓ **Q1** - **<question title>**: <question body, possibly multiple paragraphs/choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body>

➡️ <your recommended answer>
```

Answers reshape the tree: settled decisions push the frontier outward and unblock dependent questions. Recompute the frontier each round; a question depending on another still-open question belongs to a *later* round.

## Facts vs Decisions

Finding **facts** is your job, never the user's. When a frontier question needs an environment fact (filesystem, tools, codebase), dispatch a sub-agent with a fresh context window; don't ask what you can look up. Give the question and suggested modules/files; don't cap its report. Wait for the sub-agent's facts before asking questions that depend on them. If it runs long, tell the user how long and ask whether to wait or proceed without it; never cancel on your own. **Decisions** are the user's: put each to them and wait.

## Finish

Done when the frontier is empty: every branch visited, every fact looked up, nothing silently assumed. Don't act on the plan until the user confirms shared understanding.

When a decision settles a domain term or architectural choice, record it: update `docs/agents/glossary.md` (create lazily) or offer an ADR when hard to reverse, confusing out of context, and a real trade-off. Legacy `GLOSSARY.md`: read and tell the user to migrate to `docs/agents/glossary.md`. Location, formats, and ownership: [domain-model.md](references/domain-model.md).

## Next

- **writing-spec** — frontier empty and decisions ready to become a spec or PRD.
- **writing-plans** — plan exists and only its complexity needs stress-testing.
