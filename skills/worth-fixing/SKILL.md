---
name: worth-fixing
description: >
  Find what is most worth fixing in an existing codebase, fix it and prove it.
  Use for "what should I fix here?", "audit this repo", "clean this up before
  merge", "would our tests catch a real mistake?", useless, flaky or slow tests,
  too many queries, one change that needs edits in many places, files that keep
  breaking, docs that don't match the code, a security check, a project that is
  hard to set up, project rules that agents keep breaking, and tool calls that
  slow agents down. Skip new features, a bug that is already pinned down, and
  visual or copy polish.
---

# Worth fixing

Find leads, try to knock each one down, and fix only what survives. A question gets a report
and leaves the project as it was. A request to fix gets a change, left uncommitted.

## Choose what to look for

The person can use their own words or type a word from this table, with a path if they like:
`src/export speed cost`. With neither, take one lead from each question and compare them. Open
only the file for the question you follow.

| Question | Word | Look for |
| --- | --- | --- |
| [What is wrong today?](references/wrong-today.md) | `bugs` | Wrong results, edge cases, failures halfway |
| | `hotspots` | Files that keep getting fixed, and the cause nobody removed |
| | `docs` | Examples, options and promises that the code doesn't keep |
| | `security` | Outside data that reaches something risky, missing permission checks |
| [What wastes time and money?](references/waste.md) | `speed` | What people, builds and CI wait for |
| | `cost` | Queries, tokens, traffic and jobs that cost money |
| | `setup` | What stops a new person or agent from getting the project to run |
| | `history` | What slowed agents down in past sessions |
| [What makes the next change risky?](references/next-change.md) | `cleanup`, also `slop` | Code nobody needs, one change that needs many edits |
| | `tests` | Mistakes the tests would miss, tests that only cost time |
| | `rules` | Project rules that agents keep breaking |

How far to go:

- `report-only`, also `audit`: change nothing, whatever else they typed.
- `quick`: fix the best lead, then stop.
- `everything`, also `deep`: read every file in scope in full and list every problem you can
  prove, grouped by type, with the lines that can go and the risk.
- `10x`: aim for ten times better. Work out what limits the current design, and test the
  change that removes that limit first. Report the gain you measured.

## Work fast

Most of the time goes into reasoning, writing and waiting for checks. Reading is cheap.

- **Read everything once.** In your first two messages open the file for the question, the
  project's rules and all code in scope, side by side. Long output gets cut off and has to be
  read again, so read at most 600 lines per call.
- **Let a script decide.** Note a lead as soon as a line looks odd, and read on. Don't work out
  by hand whether you are right. Put all leads in one script in a temporary folder that prints
  expected and actual for each, and run it once. Repeat only the leads that stayed unclear.
- **Do it yourself.** Extra agents read the same code again, cost two to four times as much and
  find no more.
- **Prove with the smallest example.** Leave out fuzzing, a second implementation and a second
  reviewer, unless a lead can't be settled without one. Give every command a time limit of 30
  seconds.

## From lead to fix

1. **Get three to five leads** before you fix one, unless they asked for `everything`. The first
   thing you notice is the most visible, seldom the worst.
2. **Rank them** by who is hurt, how often and how badly. Each lead needs a failing example
   or a number. Without one it is a guess, so label it.
3. **Try to knock it down.** Look for the caller, config value, string lookup or past commit
   that makes the current code right. If you find it, take the next lead.
4. **Fix the cause** with the smallest change. Then look for an input that the old code
   handled and yours doesn't: an odd type, a duplicate, an empty or missing value. If you
   find one, the fix isn't done.
5. **Prove it,** then run the project's wider checks once.
6. **Take the next lead** only if its proof is as strong and the diff stays easy to review.

Ask before you spend money, reach a live system, delete data, or change a public contract,
permissions or a migration.

## Prove it

A check counts only if it fails when the code is wrong. Find out in a temporary copy of the
project, never in the project itself. That is safe for reports and next to uncommitted work.

1. **Run the check in the copy first.** It must pass. Use the narrowest one that covers the
   file. Read its command before you run it, because the copy includes `.env`, so a check
   that reaches a live service still does.
2. **After a fix, put the old code back** in the copy, one fixed file at a time. Your new test
   must fail each time.
3. **To test the tests, plant one mistake per copy** and run all copies side by side, each with
   only the test file that covers it.
4. **Read why it failed.** It must be the wrong result, not a crash or a syntax error.
5. **If nothing fails,** make the file throw on its first line. If the check still passes, it
   never loads your copy of that file, and the result means nothing.

## Report

Lead with the result, or "nothing worth fixing found". Give each problem one line of at most 30
words: the place as `file:line`, what goes wrong, and an input with the wrong and the right
result. For a fix, add the command that proves it and what it costs. End with one or two
sentences on what you didn't check. Leave out how you worked.

[Agent interface](agents/openai.yaml)
