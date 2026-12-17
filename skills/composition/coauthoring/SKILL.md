---
name: coauthoring
description: Co-author prose via iterative human-AI collaboration. Use when writing blogs, articles, essays, tutorials, or content driven by the user's voice/ideas. NOT for structured specs/PRDs—use writing-spec.
---

# Co-Authoring Workflow

Co-author prose through three stages: Context Gathering, Refinement & Structure, and Reader Testing. This is for content where the user's voice, ideas, and judgment drive the output (blog posts, articles, essays, tutorials, thought pieces). The agent amplifies; the user writes. For PRDs, RFCs, or fixed-section design docs use `writing-spec`; for status/reports use `work-report`.

Offer the user this structured workflow: **Context Gathering** (user provides context, the agent asks clarifying questions), **Refinement & Structure** (build each section through brainstorming and editing), **Reader Testing** (test with a fresh agent to catch blind spots). Let them choose this or freeform; if declined, work freeform.

## Stage 1: Context Gathering

**Goal:** close the gap between what the user knows and what the agent knows.

1. Ask meta-context: doc type, primary audience, desired impact, template/format, constraints.
2. Encourage information dumping: background, team discussions, alternatives, org context, timeline, architecture, stakeholders.
3. Pull context from available integrations (Slack, Teams, Google Drive, MCP servers) when useful.
4. After the initial dump, generate 5–10 clarifying questions from gaps.
5. **Exit when** you can ask about edge cases and trade-offs without needing basics explained.

Details: [stage1-context-gathering.md](references/stage1-context-gathering.md).

## Stage 2: Refinement & Structure

**Goal:** build the document section by section through brainstorming, curation, and iterative refinement.

For each section: clarify (5–10 specific questions) → brainstorm (5–20 options by complexity) → user curates (keep/remove/combine with brief reasons) → gap check → draft by replacing placeholder text → refine surgically without reprinting the whole doc. Start with the section having the most unknowns; summaries last.

Near completion (80%+ sections): re-read the whole doc for flow, consistency, redundancy, and filler.

Details: [stage2-refinement-structure.md](references/stage2-refinement-structure.md).

## Stage 3: Reader Testing

**Goal:** test with a fresh agent (no context bleed) to verify it works for readers.

- **With subagents:** predict reader questions, test with a subagent, check ambiguity/contradictions, report and fix.
- **Without subagents:** guide the user to open a fresh conversation, paste the doc, and test with predicted reader questions.

**Exit when** the reader agent consistently answers correctly and surfaces no new gaps.

Details: [stage3-reader-testing.md](references/stage3-reader-testing.md).

## Final Review and Tips

1. Recommend the user do a final read-through—they own the document.
2. Double-check facts, links, and technical details; verify the desired impact.
3. Offer `/humanizer` as a final pass for remaining AI writing patterns.
4. Consider linking the conversation in an appendix; use appendices for depth without bloating the main doc; update as real reader feedback arrives.

Tone: direct and procedural—execute, don't sell. The user may skip stages or switch to freeform at any point. Proactively seek missing context. Use file-creation tools for drafting sections and surgical replacement for edits; never use artifacts for brainstorming lists. Each iteration should make meaningful improvements; the goal is a doc that works for readers.
