---
name: pre-view
description: Simulate multi-round job interviews with diverse personas, virtual company, JD, and final objective report. Use when preparing/practicing interviews or 模拟面试、面试练习、面试准备、mock interview.
---

# Pre-view

Simulate realistic multi-round interviews: generate a virtual company and negotiate a JD, run 3 rounds with persona interviewers, produce stage documents, then a final summary subagent delivers an objective evaluation.

## Pre-interview

1. **Materials:** resume is mandatory (path or pasted content; stop if absent). Ask for optional repos, blog posts, technical docs. Read and digest all; tell the user what you understood (name, background, key interview info).
2. **Company profile:** generate a virtual company from resume-inferred industry, stack, seniority: name, industry, employee count, revenue, stage, business lines, culture, founder. Stage/scale shapes interview style (startup → hands-on versatility; large company → depth/process). Rules: [company-profile.md](references/company-profile.md).
3. **JD negotiation:** present company background; ask the target role and a basic description; generate a JD and iterate until satisfied; confirm company + final JD before interviews.
4. **Interviewer personas:** select one persona per round from the pool ([interviewer-pool.md](references/interviewer-pool.md)); never reveal it during the interview—it shows through question style, tone, and focus. Reveal personas in the final report.

## Interview Rounds

- 50–70% of questions revolve around the JD; the rest probe breadth/depth. Difficulty adapts (junior → fundamentals/hands-on; senior → architecture/tradeoffs/domain depth).
- Language follows the resume for dialogue and documents.
- Each round runs in a subagent adopting the persona.
- **Handoff:** after each round the main agent extracts a 1–2 sentence **brief impression** from the stage document; Round 2 receives Round 1's impression; Round 3 receives both. Pass impressions via the prompt parameter, never write them into stage documents.
- **After each round:** subagent writes the stage document to the current directory; ask continue or end. If end, the summary subagent produces a partial report from completed rounds only. No pause/resume across sessions.
- Rounds: [Round 1 technical](references/round1-technical.md) (Q&A ~10 questions, probing limit 3–4, plus blind coding if applicable per JD); [Round 2 managerial](references/round2-managerial.md) (project deep-dive, domain familiarity); [Round 3 leadership](references/round3-leadership.md) (career/values, stress test, soft skills).

## Final Report

A separate summary subagent reads all stage documents, company profile, and JD and evaluates from a **third-party objective perspective**, not the company's standpoint; output to the current directory using [report-template.md](references/report-template.md). Naming: stage docs `interview-round{N}-YYYY-MM-DD.md`; final report `interview-report-YYYY-MM-DD.md`.

## Notes and Anti-Patterns

- Language follows the resume (auto-detect); difficulty scales with education, experience, and seniority.
- Stress testing may challenge viewpoints and logic but **never** personal privacy (family, health, finances).
- Never reveal interviewer personas during interviews.
- Suggest ~20 minutes for blind coding but don't hard-time it.
- Never pause/resume across sessions—only continue or end.
- Never pass full stage documents between rounds; only brief impressions.
- Ask one question per message; save follow-up angles for probing.
