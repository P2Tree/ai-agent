---
name: finish-work
description: "Finish a completed task: verify tests, summarize, commit, optionally create/update a PR, resolve issues, and clean up branches/worktrees. Use when committing, opening a PR, closing an issue, or handing off."
---

# Finish Work

Turn finished work into a clean commit, an optional PR, and updated issues. Every step is confirmable and skippable; the user keeps control.

## Pre-flight

- Detect GitHub (`gh`) or GitLab (`glab`) from `git remote -v`; if neither, skip issue steps and say so.
- Read `docs/agents/glossary.md` / `docs/adr/` only if present and the change touches those decisions (legacy `GLOSSARY.md`: read and tell user to migrate). Check `docs/architecture.md` for drift and the latest `docs/review/` report as evidence; read relevant sections only, reusing loaded docs.
- Find the originating issue from the task brief, branch, commits, or user; if none, skip issue updates.

## Step 1: Verify Tests

Run the project's documented test commands (find them in README, `CLAUDE.md`/`AGENTS.md`, `package.json`, build tool, or CI config; don't guess). Rerun if code changed after the last full run; reuse verified recent evidence and say where it came from. A green suite means a command just run (or verified recent run), not "should pass". Fix failures before committing.

## Step 2: Summarize

Write a PR-body-style summary; never print the diff:

- **Summary** — what changed, why, user-visible behavior; use the smallest clarifying visual when prose isn't enough (pseudocode, call tree, file tree, compact diff, Mermaid). Brief prose, project domain vocabulary.
- **Evidence** — concrete before/after proof: screenshots for visual changes, failing/passing tests or command output for behavior changes.
- **Merge danger** — one-way/two-way door + blast radius (layout, consumers, data, rollouts), risks, rollout notes, rollback.
- **Links** — issue/PR references plus relevant `docs/specs/`, `docs/plans/`, `docs/adr/`, `docs/review/` paths.

If architecture changed, update `docs/architecture.md` or recommend **arch-doc**. Show the summary and let the user edit it.

## Step 3: Commit

1. Inspect `git status` and staged/unstaged changes.
2. Stage only intended files; never unrelated work or generated junk.
3. Detect style with `git log --oneline -20` (Conventional Commits or existing convention).
4. Generate the message and **wait for approval**; use user edits.
5. Commit. If the user prefers manual commit, skip to Step 4.

## Step 4: Create/Update PR (Optional)

Ask whether to create/update a PR; if yes:

- Confirm the base branch if unclear.
- Follow the repo PR template (`.github/PULL_REQUEST_TEMPLATE.md`, `.gitlab/merge_request_templates/`, or project convention); keep its headings and fold Summary/Evidence/Merge danger into matching sections.
- Match repo language (English when source issue/spec entirely English; else source).
- Reuse the Step 2 summary as body. If a draft PR exists, keep closing references, update body to the final summary, and mark ready when the user agrees.
- Attach code-review reports as a short summary/link comment, not raw logs.
- Create the PR before updating issues so comments can link it; invoke any PR guidance skill; report URL.

## Step 5: Update Originating Issue(s)

Use the forge CLI: comment with commit/PR link; apply/update triage label; if work spans multiple tickets (e.g. a spec and its tickets), resolve each way the tracker closes work, leaving the parent/spec open unless asked to close; close the issue if done, otherwise leave open. If no issue, skip and say so.

## Step 6: Clean Up (If Applicable)

Normal repo: nothing. Linked worktree: remove/prune only if this workflow created it or the user asks; otherwise leave it. Delete temporary branches only with explicit confirmation. Never delete branches/worktrees without confirmation.

## Manual Overrides

At any step the user may say "I'll do this myself": skip, report what remains, don't retry.

## Red Flags

- Committing with failing tests or unverified changes; staging unrelated files/credentials.
- Creating a PR before the summary/commit is settled; assuming base is main.
- Force-pushing or deleting branches/worktrees without explicit confirmation.

## Next Steps

- If review hasn't happened: **code-review** with a fresh agent.
- If a follow-up bug/regression appears: **diagnose**.
