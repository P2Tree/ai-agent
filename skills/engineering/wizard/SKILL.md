---
name: wizard
description: Generate an interactive bash wizard for human-only steps—provisioning, credentials, CI values, third-party dashboards, or a one-off migration/cutover. Use when the agent cannot perform the step itself.
---

# Wizard

A **wizard** is a bash script that walks a human through a manual procedure: opens each URL, says exactly what to click/copy, captures values, writes them to `.env` or CI values, confirms at each stage, and shows progress. Use only for steps the human genuinely must perform.

The UX is solved by [template.sh](template.sh): stage progress, confirmation gates, cross-platform URL opening (WSL included), hidden input, idempotent `.env` upserts, CI value helpers (`set_ci_credential`/`set_ci_variable`), and a closing summary. **Your job is only to scope the procedure and author its stages.** Never hand-edit the library above the `STAGES` marker.

A wizard is ephemeral by default: saved to a scratch or `scripts/` path and deleted after use. Commit it only when the user wants a repeatable setup path in the repo.

## Process

### 1. Scope the Procedure

Work out every manual step and captured value. Read the repo first, don't ask cold:
- Setup: `.env`, `.env.example`, `.env.*`, `README`, `docker-compose*`, framework config, `.github/workflows/*` (every external CI value the wizard must produce).
- Migration/transition: current state, target state, irreversible actions between.

Show the ordered stages and values each produces; let the user add, drop, or reorder.

**Done when:** every stage is ordered and each captured value has (a) where the human gets it, (b) where it is written (`.env`, CI value, both, or nowhere—some stages are pure actions), and (c) whether it is sensitive (hidden entry) or public.

### 2. Map Each Stage's Journey

Write the precise human path: URL to open, what to do, where the value shows, which variable it fills (e.g. "Dashboard → Developers → credentials page → Reveal test value → copy"). If you don't know the current UI or exact command, say so and ask the user or check docs; never invent steps.

**Done when:** every stage traces to concrete instructions a stranger could follow.

### 3. Author the Wizard

Copy `template.sh` to the target path; replace the example with one `stage` per step in dependency order. Use helpers `stage`, `say`/`step`, `open_url`, `ask`/`ask_hidden`, `write_env`, `set_ci_credential`/`set_ci_variable`, `pause`/`confirm`; set `TOTAL_STAGES` to the stage count.

Hold the template bar: open the URL before asking for its value; use `ask_hidden` for sensitive values; `write_env` every persisted value; `set_ci_credential` only values CI needs; `confirm` before irreversible actions. Keep each stage to one focused task (screens clear between stages); don't touch the library.

### 4. Verify and Hand Off

- `bash -n <script>`; `shellcheck` if available; `chmod +x <script>`.
- Don't run it end-to-end (opens browsers, blocks on human input). Trace statically: every value from step 1 is captured and lands where stated; every `set_ci_credential` name matches a CI value reference.
- Tell the user how to run it; if repeatable, commit and link from README so people run the script instead of asking an AI.
