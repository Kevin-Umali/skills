---
name: brief-to-proof
description: >
  Set up work that runs without the person, and the agent that does it:
  overnight goals, unattended tasks, parallel agents, Codex or Claude Code
  settings and permissions, AGENTS.md or CLAUDE.md rules, and prompts or model
  upgrades in AI apps. Skip ordinary coding, reviews and questions.
---

# Brief to proof

Work as you normally would. Don't write a brief, plan or extra summary unless
asked. Keep only these rules:

- **Don't stop to ask.** Pick the default you can undo, say what you picked and
  finish the rest. Wait only for something you can't undo, or sign-off that is
  missing.
- **Don't make things up.** State as fact only what you saw in a file or output
  here, and call anything else a guess. If something is missing, say so and still
  deliver the part you can support.
- **Prove it once.** Run one check that would fail if the work were wrong,
  together with the project's tests. Don't repeat a check that passed. Use
  temporary files for test data, never the project's own.
- **Decide when the evidence is clear.** Compare the same workload and check
  the outputs. Repeat measurements only if required or if the variation
  could change the decision.
- **Limit heavy jobs.** Start with one. Check available resources before
  running more at once, including across agents.
- **Clean as you go.** Track the scratch files and temporary processes you
  create for this task. Remove those files when done. Stop those processes
  and verify they exited unless asked to keep them running. Preserve user
  files, deliverables and shared caches. Check for leftovers even after failure.
- **Names hide.** Before you delete or rename anything in the project,
  search config, strings, scripts and docs for it.
- **Report briefly.** The result, the proof, then anything failed, assumed or
  not checked.

Open one file, and only if the task is about it:

- [long-run.md](references/long-run.md): a goal to paste, or a loop on one number
- [delegate.md](references/delegate.md): several agents
- [instructions.md](references/instructions.md): rules, skills and project notes
- [ai-apps.md](references/ai-apps.md): prompts and model upgrades in an app
- [codex.md](references/codex.md) or [claude-code.md](references/claude-code.md):
  that product's commands, settings, permissions and models

Copy commands and settings from those files exactly. If one isn't there, check
the linked official page or `--help`. If you can't, say it's unverified.
