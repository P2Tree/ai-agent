---
name: manage-skills
description: Browse, install, audit, remove, and sync installed agent skills from any source. Use when checking installed skills, installing including recommended upstream, auditing health, or syncing upstream.
disable-model-invocation: true
---

# Skill Manager

Browse, audit, and manage installed agent skills—any source, not just ai-agent.

Generalize buckets from SKILL.md descriptions: engineering (软件开发), productivity (效率提升), composition (内容生成), workflow (工作流), misc (杂项), custom (自定义).

## 1. Ask Intent

Use AskUserQuestion ("What would you like to do?", single-select): browse installed; install skills (incl. recommended upstream); audit & health check; remove skills. Then follow the matching section.

## 2. Browse Installed

Scan `~/.claude/skills/`, `~/.agents/skills/`, and project `.claude/skills/`, `.agents/skills/`. Read each SKILL.md frontmatter (name, description), classify into buckets, mark source (ai-agent / third-party / unknown), show descriptions, and report counts per source.

## 3. Install & Sync

### Source Choice

Ask: ai-agent skills; recommended upstream skills ([list](references/recommended-upstream.md)); or search the ecosystem (via find-skills).

### 3a. Install an ai-agent Skill

1. Check find-skills availability: if installed proceed; otherwise recommend installing it (if declined, search ai-agent only).
2. `npx skills add p2tree/ai-agent --list` to find matches; show descriptions.
3. If find-skills is available, delegate external ecosystem search to it.
4. Present choices with `[ai-agent]` / `[external]` source, install command, or single match directly.
5. Install: ensure `~/.agents/skills` exists (`mkdir -p`); ai-agent → `npx skills add p2tree/ai-agent --skill <name>`; external → `npx skills add <owner/repo> --skill <name>`. All installs use `npx`—no local clone assumed.
6. If the target exists, offer Replace / Keep existing / View both.

### 3b. Sync Check

Fetch the remote skill list from `https://raw.githubusercontent.com/p2tree/ai-agent/main/.agents/skills.json` (fallback `gh api`, degraded timestamp-only mode if unreachable). Identify ai-agent source via skill-lock.json `source` → symlink target → name match. Compute uninstalled (remote minus local) with descriptions. Outdated check: compare local SKILL.md SHA256 directly against the remote raw SKILL.md (authoritative—do not use lock hashes for freshness). Offer install missing (`npx skills add`), update outdated (`npx skills update`), or skip. Details: [sync-check.md](references/sync-check.md).

### 3c. Recommended Upstream

Read [recommended-upstream.md](references/recommended-upstream.md); present a multi-select of skills to install; for selected ones ask update/replace/skip if installed, else run `npx` directly or show manual commands and run after confirmation. Verify installs via directory check or browse flow; report installed/skipped/failed.

## 4. Audit & Health Check

Detect source per skill: skill-lock.json `source` → symlink target path → unknown. Check broken symlinks, moved targets, ghost lock entries, duplicate global/project scope, orphaned skills (no lock/symlink/known source). Ask "Run health analysis? (y/n)" then run [health-analysis.md](references/health-analysis.md): structural validation (frontmatter, line count, sensitive data, triggers), broken symlinks/stale copies, description overlap, staleness for npx-installed skills.

## 5. Remove Skills

Detect install type: npx-installed → `npx skills remove <name>`; symlink → remove symlink; copied/unknown → remove directory. Always confirm before removal, showing target and detected source.

## Notes

- All install/update operations use `npx`; no local clone needed.
- No agent-specific tool names; compatible with bash and zsh.
- find-skills is optional—the install flow degrades gracefully.
- Document skills (`pdf`, `docx`, `pptx`, `xlsx`) are recommended upstream, not bundled.
- References: [health-analysis.md](references/health-analysis.md), [recommended-upstream.md](references/recommended-upstream.md).
