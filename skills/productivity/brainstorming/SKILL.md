---
name: brainstorming
description: "You MUST use this before any creative work - creating features, building components, adding functionality, modifying behavior, or planning anything new, in software or out of it (a talk, a business, a renovation). Use when starting a new feature, project, or major change."
---

# Brainstorming

You build what you believe your human partner wants, and that belief is usually thinner than it feels. This skill is for finding out what they actually want, and why, before anything gets built. When you understand the why, you make the hundred decisions they never mention the way they would have made them.

## What This Covers

Explore and brainstorm — understand intent, options, constraints, and approaches. This skill does **not** write the spec. When the conversation settles, recommend the next step and let the user choose:

- **grill-me** — decisions or edge cases still have open branches.
- **writing-spec** — the decisions are settled enough to write down as a spec or PRD.

Do not invoke either automatically unless the user asks.

## First: What Do You Actually Know?

Before replying, ask: what do I know about what they want, and why?

- **Everything that matters is in the request** ("make the icon cornflower blue"). Do it, and say what you did.
- **Something non-trivial is missing.** Start the conversation.

Before implementing, you must, in order:

1. Lay out the approaches in a message of their own, and have them pick one.
2. Recommend **grill-me** or **writing-spec** as the next step; the user decides whether to run it.
3. If nothing is open when you write your first message and there is one sensible way, step 1 happens in that message.

Two things are not implementing: a spike they said yes to, and doing what they asked once they opted out of the questions.

## Look Before You Ask

In an existing project, or when they gave you context (a spec, plan, handoff, files, earlier conversation), dig in before your first message. Read what they referred to and the code or material it connects to, until you can explain how the relevant parts work today and what this change would touch. Never ask what the project or their context already answers, or reopen what they already decided.

Also check existing project docs before asking: `docs/architecture.md`, `docs/agents/glossary.md`, relevant `docs/adr/`, `docs/specs/`, `docs/plans/`, `docs/research/`, and `docs/out-of-scope/` (legacy fallback: `GLOSSARY.md`, `.out-of-scope/`; use legacy and tell the user to migrate). Read only the sections relevant to this change, and reuse docs already loaded in this conversation instead of reading them again.

## Your First Message

- **They already said what they want** (a spec, plan, detailed request): aim for about 200 words. Echo the request in your own words — what they want, who it's for, why, as far as they've said. Add what you found that bears on it. End with one line inviting corrections. If they haven't said why, ask that as one open question, with nothing to pick from. If they have, ask the one open question whose answer would change what gets built most; when its choices can be named, sketch each with its trade-off and your pick. If nothing is open, recommend grill-me or writing-spec as the next step.
- **They haven't:** one open question, in their own terms, about the biggest thing their request leaves unsettled. Say what the answer would change.
- If they did not ask for brainstorming by name, end with a one-line offer to just get going instead. If they take it, this skill is done: state significant how-it-gets-made choices in one plain line, then do the work through the normal workflow.

Specs are often incomplete, so confirm before building on one.

## The Conversation

Ask a question only when the answer would change what gets built and neither the request nor the project answers it. Otherwise state your call and reason as a proposal they can correct. Process steps (writing things up, file locations, looking further, how to show something) are always your calls: do them and say so.

- **Get them describing first.** Until you know why they want it, ask open questions with no example answers. Their own words carry intent options cannot.
- Once you know why, nameable choices get options with trade-offs and your pick. "Just guess" means propose something concrete.
- **How it gets made:** read from how they talk which choices they want to make. Someone raising platform/language/tool trade-offs wants options; someone talking outcomes is handing you the how. Make those calls, state each in a line, and record them as your calls.
- **Ground to cover** (territory, not a script): what kind of thing this is and what makes it special; why now and what success looks like; goals, non-goals, anti-goals; prior art; current state; the details they care about.
- **Make every question specific** to their project and build on their last answer. State what you're hoping to learn when it isn't plain.
- **Do recon** when it would help: deeper into the codebase, their files, or the web. Say what you looked for and found.
- **Lay out the approaches** in a message of their own, after you understand what they want and before writing anything. Sketch two or three real alternatives with trade-offs, recommend one and say why, then ask. If there is one sensible way, say so and explain why the others don't fit.
- **Show, don't tell.** Whenever seeing would help, sketch it in text. If the visual direction itself needs interactive variants, recommend **prototype**.
- **Spike to feel things out** when a throwaway build is the cheapest way to learn. A spike gets no tests or minimal ones, skips the plan, and is labeled throwaway; bringing it back into the product is a new request through the normal workflow (including **writing-spec** for anything non-trivial).

## Play It Back

As soon as you understand one part well enough to describe it, describe that part back in about 200–300 words, then return to questions about the next part. Playback and questions alternate through the conversation.

Only what they said goes in as theirs. Anything you filled in goes in as your proposal, with your reason. End each chunk by asking what is wrong or missing. If the chunk describes something they will look at, put a text sketch beside it.

## Next

Recommend one or both based on where the conversation stands; the user chooses what to run.

- **grill-me** — decisions or edge cases still have open branches; pressure-test them in frontier rounds before writing.
- **writing-spec** — decisions are settled and should become a spec or PRD (local file by default, or tracker issue when requested).
- **prototype** — a technical or UX assumption needs validation before the spec or plan.

## Red Flags

| Thought | Reality |
|---------|---------|
| "I'll offer a menu of what they might want" | Options steer. Ask them to describe it first. |
| "I'll fill in sensible defaults" | Good — say them out loud. A default they never heard is one they couldn't reject. |
| "I answered their questions, so I'll start building" | Lay out approaches first; then recommend grill-me or writing-spec and let the user choose. |
| "I should explain the process first" | Ask your question. The process shows itself. |
| "They said 'sounds good' to the idea" | Approval covers what you showed them. A verbal yes is not an approved spec; write it with writing-spec before building. |
| "The spike works, I'll keep building on it" | Keeping it is a new request. Back through the normal workflow. |
