# Versions

For a request for options, or when the user rejects the direction rather than a detail. When the design is settled, build one proposal instead. To make one design look better, go to [Polish in rounds](#polish-in-rounds).

## Direction

Write two or three lines:

- what the screen is for and what people need from it first;
- the look: whose it is and what it is.

**The user's design comes first.** Keep the project's colors, type, spacing and components exactly as they are. A choice the project or the user made on purpose stays, even when a check below or a design skill calls it generic. Say so once if it hurts, and leave the decision to them.

Change the look only when the user complains about it ("dated", "bland", "generic") or the project has none. Then it is part of the brief: put new tokens and shared components in `mirror/`, say which ones changed, and keep any real brand color, logo or typeface. A new typeface needs a license that allows it, kept with the font files in `mirror/`. Take the new look from the product, its users and its material, never from an example or another project.

Read one design skill before planning and apply it to every version: the one the user named, otherwise `unslop-ui` if it is installed. Use its judgment and its checks. Its own steps, limits and questions to the user don't apply here, and the project's design and the agreed direction outrank it. The [Look](#look) checks apply either way.

Then look for the same problem already solved, first elsewhere in this product, then in products its users know. Start each version from a pattern people know, and depart from it for a reason.

## Plan

List every version before building any: a number, a short name, the pattern it starts from and what sets it apart. Make as many as the user asks for, otherwise five.

Versions differ in layout, in what comes first, in how the data is shown or in how people act on it. Two that differ only in color, copy or spacing are one version, so replace one. Every version uses the project's tokens and components. When the look is part of the brief, let the versions differ in look as well, so the user has a real choice.

Show the direction and the list, then build without waiting. The versions are how the user chooses, including the look when the project has none.

## Build

Give each version its own flow in one folder:

```text
.state-prototype/members/
  fixtures.js    shared data
  v1/  v2/  v3/  one flow each
```

- The CLI finds flows at most two folders deep and ignores folders inside a flow. If `members` is already a flow, use `members-versions/v1`. For `billing/card`, use `billing-card-versions/v1`.
- Run `init` for each version with the same inventory, plus any state its own interaction needs. Use `--no-highlights` for existing UI, since marking every change in a redesign tells people nothing, and `--no-comparison` for new UI. Export a `title` such as `'3. Grouped by role'` from its `states.js`, or the viewer shows only "V3".
- Import fixtures from `../fixtures.js` in every version, so people compare designs and not data. Include ordinary variety, such as two people in one role, because it exposes wrong wording and logic. Never import from another version, because most will be deleted. Copy new shared tokens or components into each version's `mirror/`.
- Build the default state and whatever the main interaction needs, following [build](build.md), then run `validate`. The rest waits for the chosen version: other states, worst-case data, `spec.js` values, `verify`, motion and any width beyond the two in [Look](#look).
- When agents share the work, plan the versions first, then give each agent its numbers and folders. Only the coordinating agent edits `fixtures.js`.

One `state-prototyping dev .` serves them all. Open every version and try its main interaction, then share a numbered list: a full link each (`<viewer>/?flow=members/v3`), what sets it apart, and which one you recommend and why. Keep the viewer running while the user decides. Its port changes on restart, so send new links if you restart it. Each opened version keeps its own Vite server, so restart when a large set slows the machine.

## Look

Working is not enough to show someone. Take a screenshot of each version at desktop and phone width (the preview frame's own address, `/.state-prototype/<flow>/after/frame.html?state=<id>`, shows the page without the viewer), look at it as a picture, and fix what fails before sharing. Apply these to what you added or were asked to restyle, not to the rest of the user's design:

- **First glance.** The eye lands on what the screen is for. If everything has the same weight, nothing does.
- **Delete first.** Remove text that repeats what the screen already shows, small labels above headings, badges and counts nobody acts on, and boxes around every group.
- **Stock parts.** Rows of filter pills, initials in circles, grids of identical cards, colored side stripes, and arrows or dots typed as text are what any generated page has. Keep one only when it does a job here that nothing simpler does.
- **Hierarchy.** Use two or three text sizes and a lighter color before more bold. Bold marks one level, not every row.
- **Color.** Every color has a job: the main action, a selection, a status or a group. When you choose the palette, name where in the product it comes from. If you can't, it is a default, such as cream with dark green or terracotta, purple to blue, or near-black with one neon accent.
- **Space.** Related things sit close and columns fit their content. Wide gaps inside a row and a large empty area beside the content are layout problems.
- **This product.** With the name covered, could it belong to any other product? Find the one thing people come here for and give it the care.

If a version still looks generic after this, replace it or leave it out, and say so.

## Choose

The user chooses. Read `state-prototyping feedback` for every version first.

- Combining parts makes a new version with the next free number. Never reuse or overwrite a number, so "version 3" always means the same design.
- Once there is a winner, name the folders you would delete, with any saved feedback or locks in them, and delete them when the user agrees. They may not be in git. If the winner is a combination the user has not seen, keep the versions it came from until they have, unless they already told you to delete them. Rejected versions left behind get mistaken for the design later.
- Leave the winner in its folder. Moving it breaks its link, and a different depth breaks `projectRoot` in `spec.js`.

Choosing is done when `state-prototyping list . --json` shows one version in the folder. Then finish what waited, adding to the winner's `states.js` by hand: remaining states, [worst-case data](explore-and-verify.md#worst-case-data), values, `verify`, narrow widths, themes and motion. Leave highlights off unless the user asks for them. Choosing a version does not approve applying it.

## Polish in rounds

For the chosen version, or any single design the user wants to look better. It works in the prototype. Run it when asked, or offer it once a version is chosen, and say that every round pays for a separate judge.

Follow [Direction](#direction) first, including whose design it is and which design skill to read.

1. **Set the comparison.** Round 0 is the design as it stands. Choose what to capture and keep it the same every round, usually the main state with typical data and the worst case, at desktop and phone width. Add a state only when a round changes it.
2. **Try one idea** on the best design so far. Start with what changes the picture most: layout, then hierarchy and type, then spacing, color and details. Keep the features, the content and the user's design system, unless they asked for a new look. Then use the main interaction at both widths, because a screenshot hides what breaks after a click.
3. **Judge blind.** Give a fresh agent only the two sets of screenshots, as A and B in random order, what the screen is for, and the [Look](#look) checks. Don't say which is newer. It names a winner, why, and whether it is sure. The new design wins only when the judge picks it and is sure.
4. **Save it.** Keep every round in the flow's `rounds/<number>/`, won or lost: its screenshots, `mirror/`, `after/`, `states.js` and `spec.js`, so the user can bring any of them back. Add one line to `rounds/log.md` with the idea, the result and the reason. After a loss, restore the last winner. Don't repeat a losing idea as it was. One that nearly won may return as part of a different idea.
5. **Stop** at the user's limit, otherwise 30 rounds, or after 5 rounds in a row without a winner.
6. **Final.** Have two fresh agents compare the best with round 0, with A and B swapped between them. Unless both pick the best, the original wins and is restored.

Without other agents, judge the screenshots yourself and tell the user the result is weaker for it.

Update the `spec.js` values and run `validate` and `verify` on the result. Then show the user the original and the best side by side, the ideas that won, the ones that nearly did, and anything that moved or changed beyond looks. Their eye overrides the judges. Delete `rounds/` only when they agree.
