# Run without the person

Give two things: the setting to switch on first, and one finished text to paste that
starts with `/goal` and has nothing left in brackets.

- **Claude Code:** switch to auto mode first (Shift+Tab). Without it, the run stops
  at the first approval. [More](claude-code.md)
- **Codex:** a goal keeps the current sandbox and approvals, so settle those first.
  [More](codex.md)

```md
/goal <what is true at the end>
Don't change: <files, behavior, systems>
Proof: <command, with its output printed in the chat each turn>
If a decision comes up: take the option you can undo, log it, continue.
Get approval before pushing, deploying, spending or deleting anything except this run's scratch files.
Check available resources before running heavy jobs in parallel.
Remove this run's scratch files as you go. Stop its temporary processes unless asked to keep them running.
Verify that the processes you stopped have exited.
Check for leftovers before finishing, even after failure.
Stop when: the proof passes, or after <turns or time>
Report: what changed, what you decided, what is left
```

Use it only if a command can prove the result. Keep it away from production,
real money and other people's data. Say that it can use many tokens, and that a
limit written in the prompt may not be enforced.

## Improve one number

Agree on the command that prints the number, which direction is better, the files
you may change and the time per try. Work on a new branch from a clean tree.
Don't edit the measuring script, tests or data.

1. Measure the unchanged code. Use the same workload for each comparison.
   Repeat measurements only if required or if noise could change the decision.
2. Commit one idea, measure it and log it in an untracked `results.tsv`.
3. Keep it if the number improved. If not, check for unrelated changes, then
   `git reset --keep` to the last good commit.
4. Repeat until the budget ends. Then run the full tests on the best commit.

Report the start, the best result and its commit, and what helped. Don't push or
merge.
