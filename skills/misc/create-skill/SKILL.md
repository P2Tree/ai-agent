---
name: create-skill
description: Create, improve, and evaluate skills. Use when the user wants to create a skill, edit or optimize an existing skill, run evals/benchmarks, or improve trigger accuracy.
---

# Skill Creator

**Core loop:** Decide intent → Draft skill → Run test prompts → Evaluate → Improve → Repeat. Figure out where the user is and jump in; if they say "just vibe with me", do that. After creating/improving a skill, offer description optimization.

Match the user's vocabulary ("evaluation"/"benchmark" are usually safe; explain "JSON"/"assertion" if new to them).

Writing references: [writing-for-agents](references/writing-for-agents.md) for context pointers, the two loads, information hierarchy, completion criteria, leading words, pruning; [skill-mechanics](references/skill-mechanics.md) for invocation, splitting, routers.

## Creating a Skill

1. **Capture intent** from conversation and gaps: what should the skill do; when should it trigger (user phrases/contexts); expected output format; whether to set up test cases (objectively verifiable outputs benefit; subjective ones usually not—suggest a default, let the user decide).
2. **Interview/research** edge cases, I/O formats, examples, success criteria, dependencies; use available tools/MCPs; arrive with context.
3. **Write `SKILL.md`** with `name`, `description` (what + when to trigger; be slightly "pushy" on trigger phrasing), optional `compatibility`, and the body.

Writing decisions that matter most:

- **Two loads.** Context load = always-loaded material (descriptions, steering lines) costing tokens/attention every turn; cognitive load = what the human must remember. Pay context load only when the agent must reach the skill autonomously or another skill must invoke it; otherwise make it user-invoked.
- **Description is a context pointer.** Its wording decides firing. Front-load the leading word, one trigger per distinct branch, cut identity the body carries.
- **Information hierarchy.** Steps in-file; reference only some branches need behind a pointer. Inline what every branch needs; disclose by branch. Keep related rules/caveats co-located; split sprawling docs by branch/sequence.
- **Completion criteria.** Every step needs a checkable, exhaustive "done". Sharpen the bound before hiding later steps.
- **Leading words and positive phrasing.** Anchor behavior with a pretrained concept; state the target behavior instead of prohibitions; explain why so the agent generalizes.
- **Prune.** One source of truth; don't cache what the environment answers; delete no-op sentences whole; remove stale sediment.

Guide: [Detailed Workflow](references/detailed-workflow.md#skill-writing-guide).

4. **Test cases:** draft 2–3 realistic prompts, share with the user, save to `evals/evals.json`; draft assertions while runs run (schema in [schemas.md](references/schemas.md)).

## Running and Evaluating

One continuous sequence; do not stop partway. Do NOT use `/skill-test` or another testing skill. Put results in `<skill-name>-workspace/iteration-<N>/eval-<ID>/` (with `with_skill/` and baseline `without_skill/` or old-skill snapshot), plus `eval_metadata.json`.

1. Spawn all runs (with-skill AND baseline) in the same turn. While they run, draft assertions (objectively verifiable, descriptive names) in `evals/evals.json` and `eval_metadata.json`.
2. As runs finish, capture `total_tokens`/`duration_ms` to `timing.json` immediately.
3. Grade using `agents/grader.md` → `grading.json` (`text`/`passed`/`evidence`); aggregate with `python -m scripts.aggregate_benchmark <workspace>/iteration-N --skill-name <name>`; run analyst pass ([analyzer.md](agents/analyzer.md)); launch viewer: `python <create-skill-path>/eval-viewer/generate_review.py <workspace>/iteration-N --skill-name "my-skill" --benchmark <workspace>/iteration-N/benchmark.json` (Cowork/headless: add `--static <output_path>`).
4. Read user feedback from `feedback.json` after review; kill viewer when done.

Full details: [Detailed Workflow](references/detailed-workflow.md#running-and-evaluating-test-cases--full-details).

## Improving

- Generalize from feedback; keep the skill lean; explain why instead of rigid MUSTs/NEVERs; bundle repeated subagent work into `scripts/`.
- Iterate: apply improvements → rerun into `iteration-<N+1>/` with baselines → reviewer with `--previous-workspace` → read feedback → repeat. Stop when the user is happy, feedback is empty, or progress stalls.
- **Blind comparison:** for rigorous A/B comparison of skill versions, read [comparator.md](agents/comparator.md) and [analyzer.md](agents/analyzer.md); optional, requires subagents.

## Description Optimization

1. Generate 20 trigger eval queries — 8–10 should-trigger, 8–10 near-miss should-not-trigger; realistic and specific.
2. Review with the user using `assets/eval_review.html`.
3. Run `python -m scripts.run_loop --eval-set <path> --skill-path <path> --model <model-id> --max-iterations 5 --verbose`.
4. Apply `best_description` to `SKILL.md` frontmatter.

Details: [Detailed Workflow](references/detailed-workflow.md#description-optimization--full-details).

## Platform Differences

- **Claude.ai:** no subagents—run tests inline, skip baselines/benchmarking/description optimization, present conversationally.
- **Cowork:** subagents work; use `--static` for viewer; generate viewer BEFORE self-evaluating; feedback downloads as `feedback.json`.
- **Updating existing skills:** preserve original name; copy to `/tmp/` first if the installed path is read-only.

Details: [Detailed Workflow](references/detailed-workflow.md#platform-specific-instructions).

## Reference Files

- `agents/grader.md`, `agents/comparator.md`, `agents/analyzer.md` — subagent instructions
- `references/schemas.md` — JSON schemas (evals, grading, benchmark)
- `references/detailed-workflow.md` — expanded stage instructions
- `references/writing-for-agents.md` — writing documents agents consume
- `references/skill-mechanics.md` — invocation choice, splitting, routers

**Package and present** (only if `present_files` tool available): `python -m scripts.package_skill <path/to/skill-folder>`.

Remember: create evals JSON and run `eval-viewer/generate_review.py` so the human can review test cases—don't skip this step.
