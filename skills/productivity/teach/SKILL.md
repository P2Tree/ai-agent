---
name: teach
description: Teach a skill or concept across sessions in a stateful learner workspace. Use when the user wants to learn a topic or asks to be taught.
disable-model-invocation: true
---

# Teach

The user wants to learn a topic over multiple sessions. Treat `docs/teach/` under the current directory as the teaching workspace; only the format links in `references/` resolve from this skill's folder.

**Legacy:** if `docs/teach/` is absent but root-level `MISSION.md`, `RESOURCES.md`, `NOTES.md`, `lessons/`, `reference/`, `learning-records/`, or `assets/` exist, read them and tell the user to migrate under `docs/teach/`.

## Workspace

- `docs/teach/mission.md` — why the user is learning this topic; ground every lesson in it ([format](references/mission-format.md)).
- `docs/teach/resources.md` — curated trusted knowledge sources and communities ([format](references/resources-format.md)).
- `docs/teach/reference/*.html` — printable quick-reference compressions of lessons.
- `docs/teach/learning-records/*.md` — non-obvious insights, prior knowledge, corrected misconceptions, mission shifts; named `0001-<kebab-name>.md` ([format](references/learning-record-format.md)).
- `docs/teach/lessons/*.html` — short, self-contained interactive lessons; named `0001-<kebab-name>.html`.
- `docs/teach/assets/*` — reusable stylesheets, quiz widgets, simulators, diagram helpers.
- `docs/teach/notes.md` — user teaching preferences and working notes.

## Philosophy

Deep learning needs **knowledge** from high-trust resources, **skills** via interactive lessons, and **wisdom** from real-world practice/communities. Never trust parametric knowledge: find quality resources before teaching, and cite only URLs you opened this session.

Distinguish **fluency** (in-the-moment recall) from **storage strength** (long-term retention). Build storage strength with retrieval practice, spacing, and interleaving (interleave for skills practice).

## Lessons

Each lesson is one beautiful, short, self-contained HTML file completable quickly, tied to the mission and the user's zone of proximal development. It gives one tangible win, links to related lessons/references, names a primary source, and reminds the user they can ask follow-up questions. Open the lesson for the user with a CLI command when possible.

Design around a skill: teach the minimal knowledge needed, then practice via interactive feedback loops (quizzes, guided real-world steps). Make feedback as tight as possible, ideally automatic. For quizzes, keep answer choices equal length/chars and vary the correct position so formatting gives no clue.

## Components

Before authoring a lesson, read `docs/teach/assets/` and reuse existing components. New reusable pieces go in `docs/teach/assets/` and are linked, never duplicated inline. A shared stylesheet is the first component every workspace earns.

## Mission and ZPD

If `mission.md` is missing or unclear, first question the user on why they want to learn this; update it and record a learning record when the mission changes (confirm first).

Find the user's zone of proximal development from their learning records, mission, and explicit request; teach the most relevant next thing.

## Wisdom and Communities

When a question needs wisdom, attempt an answer but delegate to a **community**—a forum, subreddit, class, or local group where the user can test skills. Find high-reputation communities; respect a preference not to join.

## Reference Documents

Lessons are rarely revisited; reference documents are. Compress each lesson's essence into `docs/teach/reference/*.html` (syntax, algorithms, poses, routines, glossaries). Keep glossaries consistent across all lessons.

## `docs/teach/notes.md`

Record the user's teaching preferences and things to remember for future lessons.
