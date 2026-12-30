---
name: swarm
description: "Fan out N parallel workers, drain them, and return one report. Use for pstack’s swarm skill, 'swarm this', or parallel coverage, races, gauntlets, and exploration."
disable-model-invocation: true
---

# Swarm

Antigravity's `/swarm` opens its built-in swarm board, while asking for pstack's `swarm` skill directly or through `/poteto-mode` runs `skills/swarm/SKILL.md`.

## Start

Use `update_steps` to open a checklist with one entry per phase before launching anything.

1. Frame
2. Fan out
3. Aggregate
4. Report

## Phase A: Frame

1. State the done predicate and the artifact or report the swarm must return.
2. Choose the shape. Partition into slices, race N workers on identical briefs, or mix both. For a race or mixed shape, declare `first pass`, `rank all`, or `best-of` before spawning.
3. Use `read_file` on `~/.gemini/config/plugins/pstack/pstack-models.md` if present and select `swarm workers`. Use `pro`, `flash`, `flash_lite` or an exact display name in the active `invoke_subagent` `Model` enum. For `inherit`, `auto` or a missing file or role, omit `Model` or pass `Model: "inherit"`. For a model race, name each arm's model up front. Pick each subagent's reasoning level for the job, per the Subagents section of the **poteto-mode** skill.
4. Give each worker its own writable output when it writes. When workers verify or measure commits, each brief names the exact SHAs. A measurement brief also names the method (sample count, what one sample is, order). The worker records both in its result.

## Phase B: Fan out

Call `invoke_subagent` for all N workers in one message with `TypeName: "self"`, a 2–5 word `Role` and the step 3 `Model`. For isolated checkouts set `Workspace: "share"`. Give the base branch or commit to check out and exact absolute paths in `Prompt`. Omit `Workspace` when the worker needs the inherited workspace.

Every brief stands alone. Include the goal, scope, exact slice or race arm, how to verify, and what to report. Reports use `PASS`, `ISSUES`, or `BLOCKED` with evidence. A worker that can prove a defect reports `ISSUES` and lists every issue it can prove, not only the first.

If a worker drops out, proceed with N-1 and note it.

## Phase C: Aggregate

Read the terminal results. Drop a result that does not record the SHAs and method its brief names, and respawn that worker once. After a second miss, record a gap. A gap does not count as a pass. For coverage, every required slice needs a result. For a race, apply the selection rule declared up front. Use first pass, rank all, or best-of. Do not paste raw worker dumps.

## Phase D: Report

Return one consolidated in-chat report with a result table, issue one-liners, gaps or dropouts, and the race rule when used.
