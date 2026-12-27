# What is wrong today?

**`bugs`.** Try both sides of every limit: zero, one, exactly full, one more, the last item. Try
missing and empty values, the same call twice, older requests that finish last, rounding in
totals, and a failure halfway through a write. Try a huge account, a slow network and a lost
connection. Then read line by line, as below.

**`hotspots`.** Use `git log` to find files that keep getting fixed and fixes that came back. Ask
what each fix left open. A file with three fixes for the same symptom has a cause that nobody
removed. Look for the same mistake in sibling functions and other callers.

**`docs`.** Run every example and command in the docs. Check each option, default, type, comment
and error message they mention against the code. Use tests, callers and history to find out
which side is right. If you can't tell, give both readings and who each one affects. Don't
choose for the person.

**`security`.** List the places where outside data comes in: requests, files, webhooks, links,
arguments. Follow each one to a query, a shell command, a path, a page or a redirect. For each
action ask who is calling and whether the thing is theirs. Prove it locally with something
harmless, such as another user's id, `../` or a quote, never against a live system. If you find
a secret, give its place and not its value. Removing it from the code isn't enough, because it
is still in the history, so tell the person to replace it.

## Read and prove

Read line by line, and ask of each line which input makes it wrong. Most misses hide where the
code looks boring:

- **Tables and constants:** check every entry, not the pattern.
- **Siblings:** compare functions that should mirror each other, such as add and subtract, read
  and write, next and previous. An odd difference is a lead.
- **State:** what a call leaves behind in a cache, a shared object or the caller's own input.
- **Hidden behind another bug:** a crash early in a path hides what follows. Read on.

To show it, get the right answer from the docs, a round trip, a sibling function or a sum you
can do by hand, never from the code you test. For a fix, write the test first and see it fail
with the wrong value. Fix the first place the value goes wrong, not the place that shows it.
