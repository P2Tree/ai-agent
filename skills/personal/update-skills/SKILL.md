---
name: update-skills
description: Check third-party upstream skills and decide whether to sync, adapt, merge, deprecate, introduce, or recommend upstream. Use when maintaining skill freshness or evolving the skill system.
disable-model-invocation: true
---

# Update Skills

Compare local skills against upstream, then decide what the system should look like. Never copy blindly: upstream change is an input to a decision, not an instruction. Full framework, procedures, and examples: [evolution playbook](references/evolution-playbook.md).

## Philosophy

- A skill earns its place only with a **decision**, distinct capability, or reusable discipline.
- Keep the smallest decision-carrying set: merge one-paragraph rules into existing skills; recommend heavy upstream skills rather than bundling.
- Adapt to repo conventions: platform-agnostic, ≤150 lines, `Use when` description, references for depth, no `license` frontmatter.
- Record removals/merges in `skills/deprecated/README.md`; add `参考：` to the destination bucket README.
- Update the whole system, not just `SKILL.md`: READMEs, registries, playbook, architecture doc, evolution record.
- Verify with `validate-skill.sh`, `ci-validate-skills.sh`, link checks, and registry consistency.

## Decision Tests

For keeping, adding, merging, or removing a skill:
1. What decision does it carry?
2. Distinct trigger?
3. Rule or multi-step process?
4. Needs independent context?
5. Works in single-agent, cross-environment, multi-session reality?
6. Artifact lifecycle?
7. Duplicates upstream?
8. Would removing it lose decision capability?

## Classification

| Situation | Action |
|---|---|
| Existing skill has upstream content updates | **Sync / adapt** |
| New upstream skill overlaps a local skill | **Merge** into local; move upstream-only copy to `deprecated/` |
| New upstream skill has distinct trigger/capability | **Introduce** via `skills/draft/` |
| Local skill no longer earns its place | **Deprecate / remove** |
| Large, fast-changing official skill | **Recommend upstream** |
| Pure wording/format drift | **Skip** |

## Process

1. **Locate sources** — read `## References` in root READMEs for `source-key → repo-url`; include sources in bucket READMEs.
2. **Prepare repos** — `/tmp/ai-agent-upstream/<owner-repo>/`: pull if present, else clone `--depth 1`; mark unavailable on failure.
3. **Map local → upstream** — scan bucket READMEs for `参考：`; include `draft/`; merged skills map to multiple upstreams; missing/renamed sources are findings.
4. **Compare** both `SKILL.md` files in full: line counts/headings; substantive changes (steps, rules, gotchas, verification); references/scripts/license; trigger changes. Ignore wording/whitespace. Classify **MAJOR / MINOR / NONE**; note unrepresented upstream skills and disappeared local upstreams.
5. **Report** using [drift-detection.md](references/drift-detection.md) or inline: only MAJOR/MINOR; drift and key changes; additions worth considering; merge/removal candidates with decision-test reason; unavailable sources.
6. **Confirm and apply** (all MAJOR, MAJOR+MINOR, individually, or none):
   - **Sync/adapt** — rewrite to repo conventions; update references.
   - **Merge** — move upstream-only skill to `skills/deprecated/<name>/`, document reason/destination there, add `参考` to destination bucket README, add explicit call points in destination skill.
   - **Introduce** — create in `skills/draft/`, validate, move to a bucket.
   - **Deprecate/remove** — move to `deprecated/` (or delete if no value); document why.
   - **Recommend upstream** — add to `docs/external-skills.md`, `manage-skills/references/recommended-upstream.md`, root README; don't register.
7. **Update system** — `README.md`/`README.zh.md`, destination bucket README, `.claude-plugin/plugin.json`, `.agents/skills.json`, `docs/skill-playbook.md`, `docs/architecture_design.md` (inventory changed), `docs/system-evolution.md`, `skills/deprecated/README.md` (removals/merges), `docs/external-skills.md` (recommendations).
8. **Verify** — `scripts/validate-skill.sh <skill>`, `bash scripts/ci-validate-skills.sh all`, ≤150 lines, `Use when` description, no `license` frontmatter, no platform tool names/cross-skill file paths, links resolve, registry matches formal skills, test 3–5 trigger prompts if description changed.

## Notes

- Never auto-update; user confirmation required.
- Compare merged skills against all upstreams; upstream cache in `/tmp/ai-agent-upstream/`.
- Do not push or commit unless asked; compatible with bash and zsh.

## References

- [Evolution playbook](references/evolution-playbook.md) — decision tests, merge/introduce/recommend procedures, examples, anti-patterns
- [Drift detection](references/drift-detection.md) — comparison algorithm
