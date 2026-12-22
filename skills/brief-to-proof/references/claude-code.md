# Claude Code

Checked against the official docs and Claude Code 2.1.354 on 2026-12-22. If
something fails, trust `claude --help` and the linked page. The person types most
commands that start with `/`, so give them the finished text.

## Model and effort

`medium` is the default on Opus 5.6 and Sonnet 5.6. Use `low` for small, clear edits
and a higher level for a part that failed. Keep what the person chose.

- `/effort <level>` saves a level. `/effort auto` clears it. The levels are
  `low`, `medium`, `high`, `xhigh` and `max`.
- `/model opusplan` plans with Opus and builds with Sonnet.
- Levels saved for Opus 5.5 or Sonnet 5.5 don't carry over to 5.6.
- `/autocompact <size>` sets when a long chat is summarized, for example
  `500k`. `auto` restores the default.

**Why a task cost so much.** `/usage` shows the session's tokens and an estimated
cost, which isn't the bill on a paid plan. Usual causes are high effort, several
agents, a long chat and large outputs.

[Model configuration](https://code.claude.com/docs/en/model-config) ·
[Costs](https://code.claude.com/docs/en/costs)

## Plan and long runs

- `/plan <task>` writes a plan before any edits.
- `/goal <condition>` starts work and continues until the condition holds. A
  small model judges it from the chat alone. It can't run commands or read
  files, so print the proof in the chat on each turn.
- Give the condition one measurable end state, the check, the limits and
  "or stop after 20 turns". A goal that ends at that limit may be unfinished.
- `/goal` shows the status and `/goal clear` ends it. The changelog for 2.1.354
  allows 8,000 characters, but the docs page still says 4,000. Stay under 4,000.
- A goal doesn't change permissions. Unattended work needs auto mode. The
  status bar shows the mode and Shift+Tab changes it.
- From a script: `claude -p "/goal <condition>" --permission-mode auto`.
- `claude --cloud "<task>"` runs in the cloud and counts toward usage limits.
  It usually clones the branch from GitHub, so push local commits first.

[Goals](https://code.claude.com/docs/en/goal) ·
[Permission modes](https://code.claude.com/docs/en/permission-modes) ·
[Cloud](https://code.claude.com/docs/en/claude-code-on-the-web)

## Review

- `/code-review` checks the current branch and uncommitted changes to tracked
  files. Add a pull request number, path or range to change the target. `--fix`
  applies findings and `--comment` posts them, so use those only on request.
- `/security-review` checks the branch for vulnerabilities. It needs an
  `origin` remote.
- `/code-review ultra` runs in the cloud and can cost extra. Only the person
  can start it.
- Put review-only rules in `REVIEW.md`.

[Local review](https://code.claude.com/docs/en/code-review-local)

## Parallel agents

- Custom agents live in `.claude/agents/<name>.md` or `~/.claude/agents/`.
  Restrict `tools` for a reviewer that must not edit.
- `isolation: worktree` gives an agent its own checkout. `claude --worktree`
  does the same for a session.
- The word `ultracode` in a prompt starts a workflow with many agents. Use it
  for a broad search or audit only when the person agrees to the cost. Try one
  folder first. On Pro, turn on Dynamic workflows in `/config`.

```text
ultracode: find every <problem> in <folder>. Work in rounds. Give each finding
to a fresh agent whose only job is to prove it wrong. Stop when two rounds in a
row find nothing new. Don't edit files. Finish with a table: problem, exact
place, proof.
```

[Subagents](https://code.claude.com/docs/en/sub-agents) ·
[Workflows](https://code.claude.com/docs/en/workflows)

## Permissions

- **Block secrets.** Deny rules in settings stop the file tools:

  ```json
  { "permissions": { "deny": ["Read(.env)", "Read(./secrets/**)"] } }
  ```

- **Limit shell commands.** `/sandbox` restricts where commands write and
  connect. By default they can still read most files, so also deny credentials
  in the sandbox settings.
- **Know the gaps.** Hooks, local MCP servers and the file tools run outside
  that sandbox. Anthropic says it isn't a security boundary. For untrusted code,
  use a container or virtual machine.
- **Ask before risky commands.** Add `ask` rules, such as `Bash(git push *)`.
  They still prompt in auto mode.
- **Enforce a rule.** A `PreToolUse` hook that exits with code 2 blocks the
  call. A `Stop` hook can block finishing until a check passes.

[Permissions](https://code.claude.com/docs/en/permissions) ·
[Sandboxing](https://code.claude.com/docs/en/sandboxing) ·
[Hooks](https://code.claude.com/docs/en/hooks-guide)

## Instructions, skills and evals

- Claude Code reads `AGENTS.md` only when there is no `CLAUDE.md` in the folder
  or above it. To use both, put `@AGENTS.md` in `CLAUDE.md`.
- Keep each file under 200 lines. Move rules for one part of the code to
  `.claude/rules/`.
- `/doctor prompt-audit` finds old, conflicting or broken instructions. It
  changes nothing until the person agrees.
- Test a rule or skill in a clean copy with
  `claude -p "<prompt>" --output-format stream-json --verbose`.

[Memory and instructions](https://code.claude.com/docs/en/memory)
