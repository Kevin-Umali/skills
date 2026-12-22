# Apps that call a model API

Use this for the person's own app or agent, not for Claude Code or Codex
themselves. Checked against the official guides on 2026-12-22. Open the linked
guide for exact wording, prices, limits and anything that fails.

Change one thing at a time. Reproduce the problem on three to five real tasks, cut old
rules first, add one instruction, then rerun. Enforce hard limits in code.

## Fix a behavior

| Problem | Try |
| --- | --- |
| Shallow or wasteful answers | Start at `medium` effort, then test one level each way |
| Output is cut off or empty | Raise the output limit, because thinking counts toward it. Stream long replies |
| Reads or searches too much | Ask for narrow searches and small outputs, and to stop when each part has a good source |
| Silent for a long time | Ask for the plan first, then an update at each new stage |
| Asks too often | Tell it to choose sensible defaults, say what it chose and ask only before risky steps |
| Changes things nobody asked for | Ask for the smallest full change, and to suggest anything else |
| Goes over a length limit | Set the target at about 70% of the hard limit |
| Repeats actions after a restart | Save each change and its returned ID before the next call |
| Forgets early details or file paths | Use compaction with a summary prompt that keeps paths, decisions and preferences word for word |
| Calls a tool you removed | Say that tools missing from the list are gone |
| Drops a rule when a user argues | Say the rules hold for the whole conversation |
| A safety refusal | Read the stop reason and tell the user plainly. Don't guess the cause or retry the same content |

For exact text, open the official guide:
[Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6) ·
[Sonnet 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6) ·
[GPT-6.3 Astra](https://developers.openai.com/api/docs/guides/latest-model/gpt-6.3-astra)

In Claude Code, `/claude-api prompt-audit` checks prompts, `harness-audit`
checks an agent's loop and `cost-optimize` looks for savings.

## Move to a newer model

Record results on the old model first. Change only the model and required settings,
rerun the same tasks, then fix what got worse.

**To Claude Opus 5.6 or Sonnet 5.6**, these can return an error: turning
thinking off, thinking budgets, sampling settings, a prefilled assistant reply,
forced tool use, and editing earlier turns. The default effort is `medium`.
Structured output can stop before it matches the schema, so check the stop
reason before parsing. Opus 5.6 has a data retention requirement. Confirm it
with the person before moving traffic. Paste into Claude Code:

```text
/claude-api list what breaks moving to claude-opus-5-6. Don't edit code.
/claude-api migrate this project to claude-opus-5-6
```

[Opus guide](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide) ·
[Sonnet guide](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide)

**To GPT-6.3 Astra**, remove `reasoning.mode: "pro"` and replace the
`ultrafast` service tier. Most settings from 6.2 stay the same. Persistent
reasoning is in beta: set its deadline to `"24h"`, include the `clock` tool and
leave effort unset. Paste into Codex:

```text
$openai-docs migrate this project to gpt-6.3-astra
```

[Persistent reasoning](https://developers.openai.com/api/docs/guides/persistent-reasoning)
