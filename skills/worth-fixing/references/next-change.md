# What makes the next change risky?

**`cleanup`.** Take one real past change from `git log` and count the places it had to touch.
The goal is fewer places and fewer decisions. A lower line count alone proves nothing.

- **Look for** wrappers that only pass a call on, comments that repeat the code, options
  nobody sets, unused imports, support for a version that can't occur, a `catch` that only
  throws again, checks for impossible values, and the same logic in several places. Copies
  that have drifted apart often hide a bug.
- **Before you delete,** search exports, config, strings, templates, scripts and schedules
  for the name. Run `git log -S<name>` to learn why it exists. A public entry point with no
  search hits can still have users.
- **Before you merge near-copies,** list every difference. Each one is a bug or a requirement.
- **Save outputs first,** including the case that explains the odd-looking code. Replay them
  after the change. They must be identical. Report bugs you find, and fix them separately.

**`tests`.** Pick the behavior that would hurt most if it broke. Plant four to eight
mistakes a tired person could make: lose the last item, flip a comparison, skip a permission
check, swallow an error, return before saving, turn missing into empty. For each one
the tests miss, assert what a user would see. Extend an existing test if one fits. Run the same list again.

- **Useless tests.** Delete a test that can't fail, tests its own mock, tests the language or
  framework, repeats what the types prove, or checks that a removed feature is still gone. If
  it was meant to protect something real, write the test it should have been. Keep any test
  that caught a real mistake in CI or in past work.
- **Flaky tests.** Run the suspect alone, repeatedly and in another order. Record failures out
  of attempts, and the seed. Fix the cause: the clock, shared state, order or the network. A
  retry or a longer wait hides it. A test that failed 1 time in 10 still passes 30 in a row 4%
  of the time.
- **Slow tests.** Remove real waits and repeated setup first. Before you remove or merge a
  test, plant the same mistakes before and after. The rest must catch every one that was
  caught before.

**`rules`.** A rule in `AGENTS.md`, `CLAUDE.md` or a skill is a request. A check is enforced.

1. **Find a real violation,** now or in history. If nobody breaks the rule, leave it.
2. **Sort the rules.** A machine can check order, names, imports and formats. Keep as text
   anything that needs judgment, someone's approval, or to be known before a command runs.
   Always keep rules on safety, privacy and money.
3. **Use a check that already runs:** a type, a lint rule or a test. Connect a new one to CI
   or the test command.
4. **Write the rule and the fix in the failure message.** The agent reads that instead.
5. **Plant one violation per rule.** Each must be caught for the right reason, and a valid
   example must still pass. Then remove the text that the check replaces, and show the diff.

If a script can't check the rule, use the `replay-failures` skill if it is installed.
