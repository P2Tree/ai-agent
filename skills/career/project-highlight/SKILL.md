---
name: project-highlight
description: "Extract key contributions from a repository as project highlights—resume bullets, interview talking points, review summaries, or intros. Use when asked for 项目经验、简历项目、面试描述、述职描述、project highlight."
argument-hint: [repository-path]
allowed-tools: [Read, Glob, Grep, Bash]
---

# Project Highlight Generator

Extract key contributions from a git repository and format them as scenario-specific highlights.

## Flow

1. **Identify target** → 2. **Select scenario** → 3. **Collect data** → 4. **Confirm** → 5. **Generate & iterate**.

## Step 1: Identify Target

Use the argument repo path or current directory. Detect git user (`git config user.name` or authors from `git log`); ask to confirm if multiple authors/ambiguous. Verify repo is accessible and has commits.

## Step 2: Clarify Scenario

| Scenario | Key | Focus | Length |
|----------|-----|-------|--------|
| Resume | 简历 | Concise, action-oriented, quantified | 3–5 bullets |
| Interview | 面试 | STAR narrative, conversational | 2–3 min spoken |
| Performance review | 述职 | Impact + metrics + comparison | Structured sections |
| General intro | 通用介绍 | Balanced overview | 1–2 paragraphs |

Templates/style: [scenario-templates.md](references/scenario-templates.md), [style-guide.md](references/style-guide.md).

Boundary: this skill extracts contribution data from a codebase. For structured corporate reports (日报/周报/月报/季报/年度总结), use **work-report**; its 述职 is project-level, while work-report covers broader periodic reporting.

## Step 3: Collect Data

Run scenario-based git analyses (commands in [data-collection.md](references/data-collection.md)):

- **All:** commit stats, date range, module map
- **Resume/Interview:** also feature commits, key fixes, quantified impact
- **Performance review:** also scope analysis, cross-module contributions, keyword clustering
- **General intro:** basic commit stats and module overview only
- **Document evidence:** when present, read relevant sections of `docs/architecture.md`, `docs/specs/`, `docs/adr/`, and `docs/review/` for scope, decisions, and review quality; reuse loaded docs and confirm interpretations with the user.

After collection, present findings and ask the user to confirm/supplement: primary modules (does this match?); contributions not in git (design docs, reviews, mentoring); achievements to highlight.

## Step 4: Generate

Follow the scenario template. Every claim traces to git history or user confirmation; quantify when possible (commits, line changes, modules, time span); active voice for resume, narrative for interview; default Chinese (match user preference); no fabricated data—mark uncertain items "待确认".

## Step 5: Iterate

Present the draft; ask if emphasis/tone needs adjustment; offer another scenario or follow-up format.

## Self-Check

- [ ] Claims traceable to git data or user input; no fabricated metrics/achievements
- [ ] Output matches scenario style rules; technical terms accurate
- [ ] Language appropriate (Chinese default unless English requested)

## References

- [data-collection.md](references/data-collection.md) — git analysis commands/heuristics
- [scenario-templates.md](references/scenario-templates.md) — output templates
- [style-guide.md](references/style-guide.md) — style rules per scenario
