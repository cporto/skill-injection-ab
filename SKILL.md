---
name: skill-injection-ab
description: "Re-test skills after a model change: cold vs skilled A/B."
version: 1.0.0
author: Hermes Agent
license: MIT
tags: [ab-testing, skill-engineering, benchmark, llm-evaluation, mechanical]
platforms: [macos, linux]
metadata:
  hermes:
    tags: [ab-testing, skill-engineering, benchmark, mechanical]
    related_skills: [coder-bakeoff, mechanical-llm-benchmarking, harness-optimization-loop]
---

# Skill-Injection A/B (does a skill still help this model?)

## When to Use

- After upgrading or switching a model: skills tuned for the old model may be dead weight or actively harmful for the new one (Randal Olson, "The Superpowers plugin is probably making your AI coding agent worse", 2026-12-12: process skills slowed and worsened frontier models).
- Before building new process skills: check whether the model already does the thing cold.
- Whenever someone proposes making a skill always-on: measure the token premium first.
- Test the target the user names, not a stand-in: if they ask whether Superpowers (or any named plugin/skill set) is worth keeping, run THAT block through the lanes. A proxy result does not answer their question.

## Core method

Same model, same temperature, same specs, same mechanical gates. The ONLY variable between lanes is the skill block:

- **Lane A (cold):** spec sent alone.
- **Lane B (skilled):** skill block injected into the same message, before the spec.

Each lane builds the same spec N times (N=2 minimum for a verdict; N=1 is a smoke test). Score every build with a deterministic gate: exit 0 = pass. No LLM judge. Report pass counts, tokens, and cost per lane; flag deltas for human review, never auto-conclude.

## Hard rules (each one was learned by breaking it)

1. **Prove the gate discriminates before spending tokens.** Run the gate on a known-good and a known-bad fixture first; if the good one fails or the bad one passes, the gate or environment drifted. Fix before benchmarking.
2. **A gate crash is not a lane loss.** Non-zero exit with ZERO FAIL lines = instrumentation miss. Flag it, fix the harness, re-run.
3. **Both lanes scoring zero means the harness is suspect, not the model.** Inspect raw output and the gate tail before believing a verdict.
4. **One run is not a verdict.** A single-run regression can be a small-N architecture artifact. Diff the actual builds before crediting or blaming the skill. The Oct 2026 case: one missing line ("redo must replay post-change state") fully reversed an apparent regression.
5. **Skills that tell the model HOW it must work are the ones that go stale.** Skills that state the contract (hooks, keys, invariants a gate asserts) age better. When a skill regresses, the first suspects are the imperative how-to lines.
6. **Pin the interpreter.** The subprocess that runs gates may resolve a different python than the session's (missing browser deps). Probe for the dependency explicitly; never assume PATH.
7. **Match the skill block to the task.** Testing a greenfield one-shot build with a git-PR-workflow skill measures nothing. Use the skill subset a real session of that shape would actually load; note the subset in the run record.

## Existing implementation (reuse, do not rewrite)

A complete, verified harness lives in the coder-bakeoff ecosystem:

- **Runner:** `~/.hermes/skills/mlops/model-config-research/scripts/skills_ab.py` — runs both lanes, self-checks gates against known-good refs before any spend, pins a playwright-capable interpreter for gates, writes `result.json` + `summary.txt` per run to `~/.hermes/benchmarks/skills-ab/<date>/`.
- **Builder:** `pv_build.py` in the same dir — sends the spec, records live-priced tokens/cost, `--skill-file` flag injects the block before the spec.
- **Gates + specs + refs:** `gates/`, `specs/`, `refs/` there — greenfield single-file app builds with `data-testid` contract hooks; refs prove discrimination.
- **Recurring:** monthly cron (`skills-ab-monthly.py`) runs the A/B against the current daily-coder model automatically.
- **Source repo:** github.com/cporto/greenfield-ab (private).

Usage:

```bash
# smoke test (1 run/lane)
python3 skills_ab.py --specs todo
# verdict-grade run against a custom skill block
python3 skills_ab.py --runs 2 --skill path/to/block.md --note "why"
# verdict against a specific model
python3 skills_ab.py --runs 2 --model <id> --skill skills/superpowers_block.md
```

## Interpreting results

- **Quality flat + token cost up** = dead-weight process skill for that task; keep it out of always-on injection, keep it available on demand.
- **Quality down in skilled lane** = the skill is mis-tuned for this model class (Olson's finding). Diff builds; if the delta traces to specific skill lines, retire or rewrite those lines as WHAT/contract statements instead of HOW/process.
- **Quality up** = the skill earns its cost; check the token premium is proportionate to the value.
- **Flip-flopping across legs at N=1..2** = noise; raise N before concluding anything.

Record every run's verdict (and any correction of a previous verdict) in the bench's results doc; a stale or wrong recorded number is worse than none.
