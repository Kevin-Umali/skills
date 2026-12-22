# Several agents

Use them when the person asks, or when parts don't depend on each other. One
agent is cheaper for small or step-by-step work. Start with two to four. Give each
file one writer, or give writers separate worktrees.

```md
Goal: <one result>
Read: <paths>
Edit: <paths, or "read only">
Others are working here. Don't touch anything else or start other agents.
Return: at most 15 lines. Findings with file and line, the command you ran and
its result.
Done when: <observable condition>
```

Don't repeat an agent's work while it runs. Check the evidence for each claim
before you pass it on. Run the project's tests once on the merged result.

**Find every case of a problem.** Work in rounds. Have a fresh agent try to prove
each finding wrong. Stop after two rounds with nothing new. End with the
problem, exact place and proof. Try one folder first and warn about the cost.
