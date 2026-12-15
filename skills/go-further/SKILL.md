---
name: go-further
description: >
  Solve open-ended improvement requests such as "make this better", "this feels
  slow", "simplify this", or "is there a better way?" when the user leaves the
  approach open. Find the underlying problem, test ambitious alternatives, and
  deliver a verified result. Skip routine edits and fully specified changes.
---

# Go further

A short request is enough. Use the current task, selected material, or most recent
relevant request. Ask one focused question if you cannot identify the target or
if plausible interpretations would lead to materially different outcomes.

Do the work the user requested. For advice, give a recommendation. For a prompt
rewrite, return a ready-to-use prompt in the user's voice. For an implementation,
choose an approach and carry it through verification. Skip the intermediate
prompt, strategy menu, and routine confirmation. Use the checks below to make
the decision. Show the evidence that matters to the user without narrating
the whole process.

## Define the outcome like a specialist

Identify who needs the result and what they struggle with. Separate an offered
solution from a firm requirement. Honor explicit constraints, permissions, and
the requested deliverable. Keep the scope fixed.

For a substantial task, answer four questions before committing to a solution.

1. Which field owns the decision? Identify two or three checks an experienced practitioner would add.
2. Where is the least processed evidence? Start with original records, traces, source files, or observed behavior.
3. Which specific method and tool could reveal a mistaken assumption? Use them on the available material.
4. What independent result would confirm or overturn the recommendation? Define a pass and a failure before testing.

For decisions under uncertainty, vary the assumption most likely to change
the answer. Calculate the break-even point and show the result across the
plausible range when data permit. Check whether totals hide differences
between groups. Show the group rates behind a weighted estimate so the
reader can check it. Distinguish observed patterns from causal evidence.

If a standard change fully solves a narrow problem, use it. Check the affected
behavior and consider one upstream safeguard. Skip the broader search for a
mandatory protocol fix or a settled design.

## Set a target that changes the approach

Estimate what the obvious tweak could achieve. Identify what would still limit
the outcome even if that tweak cost nothing. Consider a metric leap, removing
work, preventing a whole class of failures, or proving a property.

Pick one target that matters to the user. Pair it with something that must stay
true and a check that could disprove success. Examples include the following.

- Cut runtime by 10× or 100× on the same workload. Compare complete outputs and peak memory.
- Remove half the manual steps. Replay the workflow with every required approval intact.
- Prevent every known instance of a recurring bug in the affected path. Replay historical failures against the fix.
- Try to break a stated rule with boundary cases or generated inputs. Report a counterexample or the limits of the search. Reserve proof claims for actual proofs.
- Make a decision memo usable on first reading. Check whether the opening gives the decision, cost, and key uncertainty. Trace each claim to the records.

## Look beyond the first fix

For an open design problem, identify two or three assumptions behind the
user's proposal and the strongest conventional alternatives. Keep the best
direct solution as a benchmark. Set the obvious answers aside during the
search. Try one concrete candidate per question below. Skip an axis only
when a fixed constraint rules it out.

- **When** could the work happen once instead of repeatedly?
- **What form** would make the expensive operation unnecessary?
- **Who** already has the information or control to solve it at the source?
- **Which boundary** creates duplicate work? Can it go away while preserving the contract?
- **What other field** solves the same constraint? For example, could reconciliation catch missing records?

Discard renamed versions of the obvious answers. Drop alternatives that
shift costs out of sight, violate a requirement, or offer no material gain.
Favor ideas whose central claim can be tested in a day or less.

Compare the direct fix, an upstream change that removes the cause, and the
strongest distinct alternative that survives. For each, identify the mechanism,
assumption, expected gain, sharpest failure, and cheapest test. Prefer the
simpler option when results are close. Never force a novel winner.

For advice, include the strongest competing option and when it would win.
Quantify the tradeoff under typical and adverse conditions where possible.
Explain which measured bottleneck the proposal would change. Include the
cost of setup or a first use when a gain depends on reuse. Give a concrete
test for the most damaging failure, even in a short answer.

## Search for the hidden gain

Use this question internally, even when the user gives no target or the work
already looks polished.

> Suppose an expert spotted a way to make this ten times faster, but left no
> hints. Where could that much time be hiding? What measurement would settle it?

Keep the outcome fixed and let the method vary. For other goals, ask what an
expert could eliminate or prevent entirely. Never cite the imagined
reviewer as evidence.

For speed, divide the original runtime by ten. That is the budget for the
whole operation. Measure which stages consume it. If a stage takes only 5%
of runtime, even removing it leaves 95% of the work. Look for a change that
can bypass several stages or eliminate repeated work.

When a hard limit rules out the original goal, prove the bound. Set a
challenging target for the work that remains under your control. Allocate
a numeric budget to each remaining phase where practical. Name a structural change that might
meet it and a measurement that would disprove it. Label targets as estimates
until verified.

Test the most promising explanation. Measure again after the first win, even
if it is substantial. Continue while a specific, affordable experiment could
materially improve the result. Stop when the evidence rules out the remaining
options or the next step exceeds scope. Report the best verified result, even
when it falls short.

### Verify the result

Apply the best supported approach within scope. Repeat the original check under
comparable conditions. Test the protected behavior separately. For performance
work, compare complete results against the original on representative inputs
and adversarial edge cases. Repeat timings and check resource costs. Include
a workload where the proposed improvement could lose.

For example, if an export still takes two seconds after falling from twelve,
measure where those two seconds go. If required transfer time alone takes
1.6 seconds, the 1.2-second target is out of reach on that connection.
Report the 6× gain and the measured limit. If you lack that evidence, leave
the ceiling open.

Lead with the result. Give the strongest evidence and any important tradeoff
or unverified assumption. If verification was blocked, say what remains unknown
and which check would resolve it.

## Write plainly from the first reply

Use a light version of ASD-STE100 Simplified Technical English in all replies
while this skill is active, starting with the first update. Aim for about 80%
adherence. Favor clarity when the rules get in the way.

- Keep instructions within 20 words and descriptions within 25 words per sentence.
- Start each instruction with a verb. Give one instruction per sentence.
- Use active voice, simple tenses, and one consistent term for each concept.
- Preserve commands, process names, paths, and other technical identifiers exactly.
- Follow the user's requested voice and format for the deliverable.

[Agent interface metadata](agents/openai.yaml)
