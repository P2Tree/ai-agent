---
name: find-skills
description: Discover and install agent skills from the open ecosystem. Use when the user asks "how do I do X", "find a skill for X", or current skills don't cover the need.
---

# Find Skills

When a need falls outside local coverage, search the open skills ecosystem.

## When to Trigger

User asks "how do I do X" where a skill might exist; asks to find a skill; local skills don't address the problem; or the user wants to extend capabilities in a domain.

## Skills CLI

`npx skills` is the ecosystem package manager: `npx skills find [query] [--owner <owner>]` searches; `npx skills add <package>` installs; `npx skills update` updates installed skills. Leaderboard: <https://skills.sh/>.

## Process

1. **Clarify** the domain (e.g. React, testing, deployment) and task. If a local skill covers it, recommend that first.
2. **Check the leaderboard** at <https://skills.sh/> before CLI search; it ranks by installs. Top sources: `vercel-labs/agent-skills` (React, Next.js, web design; 100K+ installs) and `anthropics/skills` (frontend design, documents; 100K+).
3. **Search** if uncovered: `npx skills find [query] [--owner <owner>]`. Use specific keywords (e.g. "react performance" for "how do I make my React app faster?", "pr review", "changelog"); try synonyms if no results ("deploy" → "deployment"/"ci-cd").
4. **Verify before recommending**—never rely on search results alone: install count (prefer 1K+, cautious under 100); source reputation (`anthropics`, `vercel-labs`, `microsoft` > unknown); GitHub stars (treat <100 with skepticism).
5. **Present options:** skill name and what it does; install count and source; install command; link.
   ```
   The "react-best-practices" skill provides React/Next.js performance guidelines from Vercel Engineering (185K installs).
   Install: npx skills add vercel-labs/agent-skills@react-best-practices
   More: https://skills.sh/vercel-labs/agent-skills/react-best-practices
   ```
6. **Install if requested:** `npx skills add <owner/repo@skill> -g -y` (`-g` global, `-y` yes).
7. **If nothing found:** say so, offer to help directly, and suggest creating a custom skill with `npx skills init <my-skill>`.

## Search Categories

Web Development (react, nextjs, typescript, css, tailwind); Testing (testing, jest, playwright, e2e); DevOps (deploy, docker, kubernetes, ci-cd); Documentation (docs, readme, changelog, api-docs); Code Quality (review, lint, refactor, best-practices); Design (ui, ux, design-system, accessibility); Productivity (workflow, automation, git).

## Notes

- Always prefer local skills when they cover the need.
- For PDF/Office work prefer official `anthropics/skills` versions (not bundled).
- The registry is community-run—verify quality before recommending.
- Repeated needs may be worth absorbing into the local repo.

Reference: vercel-labs/skills:find-skills
