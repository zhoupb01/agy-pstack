# Set up pstack

Install agy-pstack v0.16.0 in Google Antigravity, pick which models pstack uses, and run your first task.

## Install the plugin

Run these commands in a terminal with Git, Bun and `agy` on your path.

```bash
git clone https://github.com/zhoupb01/agy-pstack.git ~/.gemini/config/plugins/pstack
(cd ~/.gemini/config/plugins/pstack/skills/poteto-mode/scripts && bun install)
(cd ~/.gemini/config/plugins/pstack/skills/statechart/scripts && bun install)
agy plugin validate --strict ~/.gemini/config/plugins/pstack
```

Look for 60 skills, two agents, zero rules and `Validation passed`. Open the project you want to work on in Antigravity.

## Pick your models

Run:

```text
/setup-pstack
```

[`/setup-pstack`](../../skills/setup-pstack/SKILL.md) reads the `Model` options from `invoke_subagent` in your session. It uses `ask_question` to ask for a budget and confirm your choices. It writes `~/.gemini/config/plugins/pstack/pstack-models.md`, a plain text file with a `# budget: large` comment and one `role: value` per line. Skills use `read_file` to load it on demand.

By default each role inherits your active session model. `inherit` and `auto` both mean `Model: "inherit"`. You can also choose `pro`, `flash`, `flash_lite` or any exact model name on the list.

For names with reasoning tiers, `large` starts at the highest available tier, `medium` goes down one and `small` goes down two. For example, a full set of Gemini Neon tiers gives you `Gemini Neon (XHigh)`, `Gemini Neon (High)` and `Gemini Neon (Medium)` respectively. The budget leaves aliases alone.

Arena runners and Interrogate reviewers each start with three inherited seats. Each entry runs one agent. Pick different models for different perspectives. Arena looks for one judge from another vendor in a separate ordered list, initially `pro, inherit`. The `swarm workers` line sets the model for each worker unless a race names one for each arm.

## Accept the verification offers, or don't

At the end of setup, `/setup-pstack` looks for a way to prove app behavior in your project, either a `verify-*` skill or an existing harness. If it finds neither, it offers once to generate one with [`/create-verification-skill`](../../skills/create-verification-skill/SKILL.md).

Say yes and it writes `.agents/skills/verify-<app>/`, a project-local skill that teaches agents to drive your app the way a user does. It proves the skill works once before handing it over. Say no and setup moves on. You can run `/create-verification-skill` yourself any time. [Verify and ship](./06-verify-and-ship.md#create-a-project-verification-skill) covers it in depth.

If you're new to pstack, say yes. An agent that can check its own work keeps going until the check passes. An agent that can't hands every result back to you to check by hand. Of everything in this guide, the verification skill pays off the most.

Then setup offers once to generate a formal verification skill with [`/create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.md), unless the project already has one. Tests check the cases someone thought to write. A formal verification skill checks one key property of your code, such as "a job never runs twice at once", in every case within a stated scope. Say yes when your code has concurrency, retries, a state machine, or a parser, where a bug is costly and tests rarely reach the case that breaks. Otherwise say no, and run it later if that changes. [Verify and ship](./06-verify-and-ship.md#prove-a-property-with-a-formal-verification-skill) covers it.

Run `/setup-pstack` again to change your choices. The next skill run reads the new file.

## Keep the cost in check

pstack spends extra tokens on subagents and review panels. That's the price of the rigor. To spend fewer:

- Rerun `/setup-pstack` and pick a smaller reasoning budget or cheaper models. A strong model in the main chat with cheaper, faster models in the code roles is a good split.
- Set a role to `auto` or `inherit` so it runs on the chat's own model.
- Shorten a panel list. Each entry runs one subagent.
- Save `/poteto-mode` for work that needs rigor. A small, obvious edit doesn't.

## Run your first task

Pick something real but small, and describe it the way you'd describe it to a colleague:

```text
/poteto-mode add a --json flag to this command. text output stays byte-identical. verify both.
```

Watch the todo list. Its first items are the matched playbook's steps copied in, the Feature playbook for this prompt.

From here you can type normal follow-ups. Start each new task with `/poteto-mode`.

Next: [Route work through `/poteto-mode`](./02-poteto-mode.md).
