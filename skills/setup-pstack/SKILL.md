---
name: setup-pstack
description: Configure models and a reasoning budget per role for /setup-pstack, "configure pstack models", "pstack budget", or changing pstack's model choices.
---

# Setup pstack

Write `~/.gemini/config/plugins/pstack/pstack-models.md`. Skills read it on demand.

## Steps

### 1. Detect available models

Enumerate the `Model` values in this session's `invoke_subagent` schema. Offer `inherit`, `auto`, `pro`, `flash`, `flash_lite` and the exact display names in that enum. Both `inherit` and `auto` mean `Model: "inherit"`.

### 2. Load current state

Use `read_file` on `~/.gemini/config/plugins/pstack/pstack-models.md` if present. Start with the table in step 5 and overlay the saved `# budget` and role lines. Split each role at the colon, then split only the value on commas. Each panel entry gets its own agent, even when all three inherit. Keep at least two arena runners. Offer distinct models from the enum for independent perspectives. The cross-judge pool is an ordered list for one judge from another vendor.

### 3. Budget, map, and confirm

Ask with `ask_question` for `large`, `medium` or `small`. Show the current budget, initially `large`.

For tiered display names, order the family's available tiers from `(XHigh)` through `(High)`, `(Medium)` and `(Low)`. Choose the highest for `large`, the next for `medium` and two steps down for `small`, stopping at the lowest available tier. Work from the family's top each time. For example, `Gemini Neon (XHigh)` becomes `Gemini Neon (High)` on `medium` when both are available. Leave aliases and untiered names unchanged.

Show each role and its proposed model or list. Use `ask_question` to confirm or change specific assignments, including panel sizes and judge preference order.

### 4. Validate

Check each choice against step 1. Ask again for any unavailable model.

### 5. Write the configuration

Overwrite `~/.gemini/config/plugins/pstack/pstack-models.md` with the confirmed budget and assignments in this plain format.

```text
# pstack models
# budget: large
feature, refactoring: inherit
bug-fix: inherit
perf-issue: inherit
hillclimb: inherit
judgment and prose: inherit
arena runners: inherit, inherit, inherit
arena cross-judge pool: pro, inherit
swarm workers: inherit
interrogate reviewers: inherit, inherit, inherit
```

### 6. Confirm

Tell the user where you wrote the file. The next skill run reads it. Rerun `/setup-pstack` to update it.

### 7. Offer a verification skill (optional)

Check whether the project has a way to drive the real app for proof (a `.agents/skills/verify-<app>/` skill, or an existing harness). If not, offer once: "want a project-local verification skill, so agents can drive the app the way a user does and prove changes work? I can generate one with /create-verification-skill." On yes, invoke `/create-verification-skill` (resolves wherever pstack is installed: workspace, user, or plugin). On no, move on without pushing.

### 8. Offer a formal verification skill (optional)

Check whether the project already has a formal verification skill (a project skill that runs a model checker, a proof, or another verifier against the code). If not, offer once: "want a formal verification skill, so agents can prove a key property of your code holds in every case in scope, not only the cases tests reach? I can generate one with /create-formal-verification-skill." On yes, invoke `/create-formal-verification-skill` (resolves wherever pstack is installed: workspace, user, or plugin). On no, move on without pushing.
