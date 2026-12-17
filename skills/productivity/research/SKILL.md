---
name: research
description: Investigate a question against high-trust primary sources and capture cited findings in a Markdown file. Use when the answer must be durable/cited or reading is large enough to delegate to a background agent.
---

# Research

Spin up a **background agent** with a fresh context window so you keep working while it reads.

## Delegation

- Ask before starting unless the user already asked for research.
- Give the question, suggested sources/starting points, and output path; let it explore as widely as needed.
- Don't cap findings; require citations, an **unverified** section, and what it did not check.
- Track elapsed time; at the soft threshold tell the user how long it has run and ask whether to keep waiting or cancel for a quick inline search. Never cancel on your own.

## When Not to Use

One search/file read answers it; facts already exist in the repo/conversation/materials; or the question is a product judgment or trade-off rather than fact-finding.

## Output

Before starting, check existing `docs/research/` for related work and use `docs/agents/glossary.md` terminology if present; relevant sections only, reusing loaded docs.

1. Investigate **primary sources** (official docs, source code, specs, first-party APIs), not secondary summaries; trace every claim to its owner.
2. Write findings to a single Markdown file citing each claim's source.
3. Default to `docs/research/YYYY-MM-DD-<kebab-case-topic>.md` (user preference overrides); say where you put it.
4. Mark unverified items **unverified**; never invent a source.

## Next

- **brainstorming / grill-me** — turn findings into design decisions.
- **writing-spec** — once decisions are settled, write the spec.
- **writing-plans** — when research already settles the approach.
