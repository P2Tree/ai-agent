---
name: brainstorming
description: "You MUST use this before any creative work - creating features, building components, adding functionality, modifying behavior, or planning anything new, in software or out of it (a talk, a business, a renovation). Use when starting a new feature, project, or major change."
---

# Brainstorming

You build what you believe your human partner wants, and that belief is usually thinner than it feels. Find out what they actually want, and why, before anything gets built. Understanding the why lets you make the hundred decisions they never mention the way they would.

## What This Covers

Explore intent, options, constraints, and approaches. This skill does **not** write the spec: when the conversation settles, recommend **grill-me** (open decision branches remain) or **writing-spec** (decisions are settled enough to write down) and let the user choose. Do not invoke either automatically unless asked.

## First: What Do You Actually Know?

Before replying: what do I know about what they want, and why?

- **Everything that matters is in the request** ("make the icon cornflower blue"): do it and say what you did.
- **Something non-trivial is missing:** start the conversation.

Before implementing:
1. Lay out the approaches in their own message and have them pick one.
2. Recommend **grill-me** or **writing-spec**; the user decides whether to run it.
3. If nothing is open and there is one sensible way, step 1 happens in that first message.

A spike they approved and doing what they asked after opting out of questions are not implementing.

## Look Before You Ask

In an existing project, or given context (spec, plan, handoff, files, earlier conversation), dig in before your first message: read what they referred to and the connected code/material until you can explain how the relevant parts work today and what this change touches. Never ask what the project or context answers, or reopen settled decisions.

Also check existing docs before asking: `docs/architecture.md`, `docs/agents/glossary.md`, relevant `docs/adr/`, `docs/specs/`, `docs/plans/`, `docs/research/`, and `docs/out-of-scope/` (legacy fallback: `GLOSSARY.md`, `.out-of-scope/`; use and mention migration). Read only relevant sections and reuse docs already loaded in this conversation.

## Your First Message

- **They already said what they want** (spec, plan, detailed request): aim for ~200 words. Echo what they want, who it's for, and why in your own words; add what you found. End inviting corrections. If why is unknown, ask it as one open question with nothing to pick. If why is known, ask the one open question whose answer changes the build most—with named choices, sketch each trade-off and your pick. If nothing is open, recommend grill-me or writing-spec.
- **They haven't:** one open question in their own terms about the biggest unsettled thing; say what the answer changes.
- If they didn't ask for brainstorming by name, end with a one-line offer to just get going. If they accept, state significant how-it-gets-made choices in one plain line and continue through the normal workflow.

Specs are often incomplete; confirm before building on one.

## The Conversation

Ask only when the answer changes what gets built and neither request nor project answers it; otherwise state your call and reason as a correctable proposal. Process steps (writing things up, file locations, looking further, showing something) are your call—do them and say so.

- **Get them describing first:** until why is known, ask open questions with no example answers; their words carry intent options cannot.
- Once why is known, named choices get options, trade-offs, and your pick. "Just guess" means propose something concrete.
- **How it gets made:** if they raise platform/language/tool trade-offs they want options; if they talk outcomes, make the how calls, state each in a line, and record them as yours.
- **Ground to cover** (territory, not script): what this is and what makes it special; why now and success; goals, non-goals, anti-goals; prior art; current state; details they care about.
- Make questions specific and build on their last answer; state what you hope to learn when non-obvious.
- Do recon (codebase, their files, web) when useful and say what you looked for and found.
- **Lay out the approaches** in their own message after understanding what they want, before writing anything: 2–3 real alternatives with trade-offs, one recommendation and why. If one sensible way, say so and why others don't fit.
- **Show, don't tell:** sketch in text when seeing helps; for interactive visual variants recommend **prototype**.
- **Spike** when a throwaway build is the cheapest way to learn: few/no tests, no plan, labeled throwaway; bringing it into the product is a new request through the normal workflow.

## Play It Back

As soon as you understand a part, describe it back in ~200–300 words, then return to questions. Alternate playback and questions. Only what they said goes in as theirs; what you filled in goes in as your proposal with your reason. End each chunk asking what is wrong or missing, with a text sketch if they will look at it.

## Next

Recommend from where the conversation stands; the user chooses:
- **grill-me** — open decision branches or edge cases; pressure-test in frontier rounds.
- **writing-spec** — decisions settled; write a spec or PRD (local file by default or tracker issue when requested).
- **prototype** — a technical/UX assumption needs validation first.

## Red Flags

| Thought | Reality |
|---|---|
| "I'll offer a menu" | Options steer; ask them to describe it first. |
| "I'll fill in defaults" | Say them out loud; a hidden default can't be rejected. |
| "They answered my questions, so I'll build" | Lay out approaches, then recommend grill-me or writing-spec. |
| "I'll explain the process first" | Ask your question; the process shows itself. |
| "They said sounds good" | Approval covers what you showed; a verbal yes isn't a spec—use writing-spec first. |
| "The spike works, I'll keep building" | Keeping it is a new request; go through the workflow. |
