# Codex

Checked against the official docs and Codex CLI 0.179.0 on 2026-12-22. If
something fails, trust `codex --help` and the linked page. The person types
commands that start with `/`, so give them the finished text.

## Model, effort and speed

`gpt-6.2-sol` suits everyday work. `gpt-6.3-astra` at `medium` suits hard debugging
and work that is hard to check by eye. Keep the model and effort the person chose.

Set `model` and `model_reasoning_effort` in `config.toml`, or use `codex -m <model>`.
Put a reusable set in `$CODEX_HOME/<name>.config.toml` and start `codex -p <name>`.
Fast mode costs more credits. [Models](https://learn.chatgpt.com/docs/models)

**Why a task cost so much.** `/status` shows the session's tokens and `/usage` the
account's. Usual causes are high effort, Fast or Persistent mode, several agents, a
long chat and large outputs.

## Plan and long runs

- `/plan` proposes a plan before any edits.
- `/goal <objective>` sets a goal. `/goal` shows it. `/goal edit`, `pause`,
  `resume` and `clear` manage it. If the text is sent as an ordinary message,
  send `/goal` alone first, then the task.
- On models that support it, `/goal` and `/persistent` both turn on Persistent
  mode. It can use many more tokens, and effort is fixed while it is on.
- A goal keeps the current sandbox and approvals. It pauses when it needs a
  decision, so settle permissions before an unattended run.
- A time or token limit in the prompt is only a request.
- Work that must continue while the computer sleeps belongs in Codex Cloud:
  `codex exec --cloud "<task>"`.

[Long-running work](https://learn.chatgpt.com/docs/long-running-work) ·
[Commands](https://learn.chatgpt.com/docs/developer-commands)

## Review

- `/review` reviews a base branch, uncommitted changes or one commit, without
  editing. From a script, give a scope: `codex review --uncommitted`,
  `--base <branch>` or `--commit <sha>`. `review_model` sets its model.
- Security scan: `npx @openai/codex-security scan .` downloads a package, so ask
  first.

[Code review](https://learn.chatgpt.com/docs/code-review)

## Parallel agents

- Ask in plain words. `/subagents` switches between them.
- `/worktree` moves a chat to its own checkout. Scripts use
  `codex exec --worktree "<task>"`.
- In the desktop app, list ignored files that new worktrees need, such as
  `.env`, in `.worktreeinclude`. Worktrees you make with Git don't use it.
- Custom agents live in `.codex/agents/<name>.toml` or `~/.codex/agents/`. They
  need `name`, `description` and `developer_instructions`.
- Cap them with `max_concurrent_threads_per_session` under `[agents]`.

[Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) ·
[Worktrees](https://learn.chatgpt.com/docs/environments/git-worktrees)

## Permissions

**Block secrets.** Permission profiles are in beta. They don't combine with
`sandbox_mode` or `--sandbox`, so use one system or the other.

```toml
default_permissions = "dev"

[permissions.dev]
extends = ":workspace"

[permissions.dev.filesystem.":workspace_roots"]
"**/*.env" = "deny"
"secrets" = "deny"
```

An app that reads `.env` inside the sandbox stops working under this profile.

**Sandbox a local MCP server.** Codex doesn't sandbox the command that starts
one. Make a profile with only the folders it needs and the network off, then
start the server through it: command `codex`, arguments
`sandbox --permission-profile <profile> -- <original command>`. With the
network off, install the server's package beforehand.

**Ask before risky commands.** Put rules in `~/.codex/rules/default.rules`:

```python
prefix_rule(
    pattern = ["git", "push"],
    decision = "prompt",
    justification = "Pushing publishes work",
)
```

Test it, then restart Codex:
`codex execpolicy check --pretty --rules ~/.codex/rules/default.rules -- git push`.
The rule matches only that prefix. A script or `git -C <folder> push` gets past
it, so keep the sandbox and branch protection on.

**Choose who approves.** With `approval_policy = "on-request"`,
`approvals_reviewer = "auto_review"` sends requests to a reviewer model and
`"user"` sends them to the person. The reviewer can make mistakes, so keep the
sandbox on. With `approval_policy = "never"`, nothing reaches it. A custom
review policy replaces the default one, so copy the full default before editing.

[Permissions](https://learn.chatgpt.com/docs/permissions) ·
[Rules](https://learn.chatgpt.com/docs/agent-configuration/rules) ·
[Auto-review](https://learn.chatgpt.com/docs/sandboxing/auto-review)

## Instructions, skills and evals

- Codex joins `AGENTS.md` files from the project root down to the current
  folder. Closer files win. `AGENTS.override.md` replaces the file beside it.
- It stops adding files at `project_doc_max_bytes`, 32 KiB by default.
- By default the model sees skill names without descriptions. Call a skill by
  name, `$brief-to-proof <task>`, or name it in `AGENTS.md`.
- Test a rule or skill with
  `codex exec --worktree --sandbox workspace-write --json "<prompt>"`.

[AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

## Video

Plugins from `/plugins`: `hyperframes` (HTML video), `remotion` (React video) and
`game-studio` (games, canvas, WebGL). Ask before you install one.
