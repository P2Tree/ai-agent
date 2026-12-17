---
name: diagnose
description: Disciplined diagnosis loop for hard bugs and performance regressions. Use when the user says "diagnose"/"debug this", reports a bug or something broken/failing/slow, or describes a performance regression.
---

# Diagnose

A discipline for hard bugs. Skip phases only when explicitly justified.

**Iron law:** no fix before root-cause investigation. After three failed fix attempts, stop and question the architecture.

## Pre-flight

- Redact every credential before showing commands, output, or artifacts (`<REDACTED>`); build loops against environment variables; quote only signal lines from captured headers. If redaction blocks diagnosis, say so and ask the user.
- Read `docs/agents/glossary.md` and relevant `docs/adr/` if present (legacy `GLOSSARY.md`: read and tell the user to migrate to `docs/agents/glossary.md`); use project terms and let ADRs constrain expected behavior.
- If a GitHub/GitLab remote exists and the bug has an issue, read it for reproduction hints or prior investigation.
- If the agent can't run commands in the bug's environment, use the HITL loop: prepare exact commands and expected output for the user to run and paste back.

## Phase 1 — Build a feedback loop

**This is the skill.** A fast, deterministic, agent-runnable pass/fail signal for the bug makes finding the cause mechanical; without one, reading code won't save you. Spend disproportionate effort here.

Construct one in roughly this order: failing test at any seam reaching the bug; curl/HTTP script against a dev server; CLI invocation with fixture input diffed against a known-good snapshot; headless browser script (Playwright/Puppeteer) asserting DOM/console/network; replay a captured request/payload/event log in isolation; throwaway harness exercising the bug path in one call; property/fuzz loop for "sometimes wrong"; bisection harness for a regression between two known states (`git bisect run`); differential loop comparing old vs new or two configs; HITL bash script (`scripts/hitl-loop.template.sh`) as a last resort.

Treat the loop as a product: make it faster (cache setup, narrow scope), sharper (assert the exact symptom), and more deterministic (pin time, seed RNG, isolate filesystem/network). For non-deterministic bugs, raise the reproduction rate (loop/parallelize/stress/timing injection) until it is debuggable. If you genuinely cannot build a loop, stop, list what you tried, and ask for environment access, a captured artifact, or permission to add temporary instrumentation. Never hypothesize without a loop.

**Done when** one command you already ran (show its redacted output) is **red-capable** (drives the actual bug path and asserts the user's symptom), **deterministic** (or high-reproduction-rate flake), **fast** (seconds), and **agent-runnable** (human-only via HITL script). No red-capable command, no Phase 2.

## Phase 2 — Reproduce + minimise

Run the loop and confirm it reproduces the **user's** failure (wrong bug = wrong fix), is repeatable or high-rate, and captures the exact symptom for later verification.

Shrink the repro to the smallest scenario that still goes red: cut inputs, callers, config, data, and steps one at a time, re-running after each cut, keeping only what is load-bearing. Done when removing any remaining element makes the loop green. The minimal repro becomes the regression test.

## Phase 3 — Hypothesise

Generate **3–5 ranked, falsifiable hypotheses** before testing: "If X is the cause, then <changing Y> makes the bug disappear / <changing Z> makes it worse." If you can't state the prediction, discard or sharpen it. Show the ranked list to the user before testing—domain knowledge often re-ranks instantly—but proceed with your ranking if they're AFK.

## Phase 4 — Instrument

Each probe maps to a specific prediction; change one variable at a time. Prefer debugger/REPL inspection, then targeted logs at hypothesis boundaries; never "log everything and grep". Prefix every debug log with a unique tag (e.g. `[DEBUG-a4f2]`) so cleanup is one grep.

**Perf branch:** logs mislead; establish a baseline (timing harness, profiler, query plan) and bisect measurements. Measure first, fix second.

## Phase 5 — Fix + regression test

Write the regression test **before the fix**, only if a **correct seam** exists—one that exercises the real bug pattern as it occurs at the call site. A too-shallow seam gives false confidence. If no correct seam exists, say so (that is the finding), describe the gap with **codebase-design** vocabulary, and flag it for the post-mortem.

Then: turn the minimised repro into a failing test; watch it fail (if you forced the red by mutation, `diff` against a pristine copy to prove it); apply the fix; watch it pass; re-run the original Phase 1 loop.

**Test quality:** assert behavior via the public interface, not internals; expected values come from the spec or a known-good literal, never recomputed the way the code computes them (tautological test); boundary mocks match real dependency behavior (recorded response, docs/types, contract test)—no mock drift. If the fix needs multiple new behaviors or seams, switch to **writing-plans** / **implement**.

## Phase 6 — Cleanup + post-mortem

- [ ] Original repro no longer reproduces; regression test passes (or missing seam documented)
- [ ] All `[DEBUG-...]` instrumentation removed (`grep` the prefix)
- [ ] Throwaway prototypes deleted or moved to a clearly marked debug location
- [ ] The confirmed hypothesis is stated in the commit/PR message

Then ask what would have prevented the bug. If the answer is architectural (no good seam, tangled callers, hidden coupling), recommend `/improve-architecture` **after** the fix with specifics. Next: **code-review** with a fresh agent; **finish-work** to commit/PR/update issue.
