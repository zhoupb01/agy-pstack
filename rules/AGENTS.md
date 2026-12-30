# pstack Antigravity Harness Adapter

Apply this mapping **only** when running a `pstack` skill or subagent (from `~/.gemini/config/plugins/pstack/` or the installed `pstack` plugin directory). Ignore it during normal turns that do not use `pstack`.

- **`<pstack>` root**: `~/.gemini/config/plugins/pstack` (or the directory containing `skills/setup-pstack/SKILL.md` in your Available skills list). Read local files under `<pstack>/` instead of fetching `github.com/cursor/plugins/.../pstack/` over the web.
- **Bundled skill calls**: When a `pstack` skill or playbook invokes another `pstack` skill (`/name` or "the **name** skill", including `swarm`), call `read_file` on `<pstack>/skills/<name>/SKILL.md` and follow it. (Note: typing `/swarm` in chat triggers Antigravity's built-in swarm; inside `pstack`, read `<pstack>/skills/swarm/SKILL.md`.)
- **Tool mapping**:
  - `Task` → `invoke_subagent`:
    - `poteto-agent` / `comment-sicko` → `TypeName: "poteto-agent"` / `"comment-sicko"`.
    - `subagent_type: generalPurpose` with `readonly: true` → `TypeName: "research"`.
    - `subagent_type: generalPurpose` with `readonly: false` (or omitted) → `TypeName: "self"`.
    - `environment: "cloud"` → `Workspace: "share"` (and tell the worker which branch/commit to check out if `cloud_base_branch` is set); `environment: "local"` → omit `Workspace`.
    - `resume` → `send_message` with the existing subagent `conversationId`.
    - `file_attachments` → pass exact absolute file paths in `Prompt`.
  - `AskQuestion` → `ask_question`.
  - Todolist tool → `update_steps`.
  - `Read` / `Grep` / `Glob` → `read_file` / `grep_search` / `find_by_name` (or `run_command` with `rg`).
- **Model mapping**:
  - Model override file: `<pstack>/pstack-models.md` (replaces `~/.cursor/rules/pstack-models.mdc`).
  - Default every subagent `Model` to `"inherit"` (omit `Model` or pass `"inherit"`) unless `pstack-models.md` explicitly assigns a valid Antigravity `invoke_subagent` `Model` option (`"inherit"`, `"pro"`, `"flash"`, `"flash_lite"`, or an exact supported display name). Never pass Cursor slugs such as `claude-opus-5-5-xhigh-fast` to `invoke_subagent`.
- **Path mapping** (never read, create, or write `~/.cursor/` or `.cursor/`):
  - `.cursor/skills/` → `.agents/skills/`
  - `~/.cursor/skills/` → `~/.agents/skills/`
  - `~/.cursor/plugins/` → `~/.gemini/config/plugins/`
  - `~/.cursor/projects/.../agent-transcripts/` → `~/.gemini/antigravity/brain/<conversation-id>/.system_generated/logs/transcript.jsonl`
- **Cursor-only features**: Antigravity has no Cursor Automations, Bugbot triggers, Cursor Cloud Agent dashboard, built-in PR tool, or `cursor-team-kit` (`/deslop`, `control-ui`, `control-cli`). Use `gh pr` commands for GitHub PR steps; skip other Cursor-only steps with one line (`Skipped in Antigravity: <step> (Cursor-only).`) and continue without blocking.
