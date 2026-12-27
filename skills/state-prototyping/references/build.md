# Build

## Inventory

Use one directory per journey. The CLI reads `states.js`, `notes.js`, `spec.js` and the selected frames. For a payment card example, pass this inventory to `--states`.

```json
[
  {"id":"edit","area":"card","label":"Edit card","description":"Review the draft","transitions":[{"action":"Save","to":"saving"}]},
  {"id":"saving","area":"card","label":"Saving","description":"Bank response pending","kind":"pending","transitions":[{"action":"Accept","to":"saved","afterMs":1500},{"action":"Decline","to":"declined"}]},
  {"id":"saved","area":"card","label":"Card saved","description":"Payment method updated","kind":"success"},
  {"id":"declined","area":"card","label":"Card declined","description":"Draft kept","kind":"error","transitions":[{"action":"Retry","to":"edit"}]}
]
```

Fill each state's `owner`, `boundary`, `limits` and `fixture` in the generated registry. Optional exports `title` and `entry` override the directory label and first state.

Frames read `state`, `theme` and `reset` query parameters. Use the frame template's state-selection message for interactive transitions. Run `state-prototyping dev .` from the project. Use the canvas to check the journey. From v0.2.1, a large journey opens on its current state. Choose Fit to view to see every state. Double-click a state or choose Expand to interact with it.

Run flow starts at the entry state and waits for input. Use the prototype's own controls. Full screen gives the app the entire browser viewport. Press Escape to restore the toolbar. Open the state name to rewind. Before submitting, choose Next result to simulate an error. The choice applies once after the usual loading delay. Retry uses the default unless you choose again. Actions still lets you follow an immediate transition. Play starts an optional walkthrough of single paths. Review pauses the run and opens the inspection tools.

Keep the app mounted across transitions. Preserve the template's `data-live-states` marker and `prototype:render-state` listener. Use the event's `detail` as the next state ID. Update the existing view without changing its root key. Wire the real controls to `parent.postMessage({ type: 'prototype:select-state', id }, location.origin)` with a declared destination. Frames without the marker reload on each transition and show “Page preview”.

Model delayed results explicitly. For example, Save enters Saving. Give one outgoing transition from Saving `"afterMs": 1500` to show the result after 1.5 seconds. Leave the other transitions untimed. Use fixture data for the response. Test the draft, scroll position, loading indicator, failure and retry in the running app.

Review Before, After, Split and Slider there when comparison is enabled. Check screen widths and measured changes. Choose Annotate to add feedback on either visible side, then Done. Use Copy preview link to preserve the selected state, view, width and divider. Verify each saved annotation against the side, state, width and theme it records.

Skip the Before section for After-only work. Skip After and measurement for Before-only reviews.

## Before

Import the production view unchanged and pass it fixture data. If the view calls its own data hook, map that hook to a fixture module in `STUBS` in `vite.config.mjs`; nothing else changes. Without Vite, use a prototype-only adapter. Never mock APIs globally.

## After: production code in mirror/

Start each changed file with `state-prototyping mirror` (`--new` for a file production doesn't have); it prints the move for `spec.js`.

- **Project conventions.** Its styling system, tokens, scale, shared controls and folder names. If the project writes `text-sm`, write `text-sm`, not `font-size: 14px`.
- **No patches.** No source rewrites, override CSS, `!important`, variant selectors, or checks for which frame is showing. `state-prototyping validate` errors on them.
- **Production imports.** `import { Button } from '@/components/Button'`, never a path into the prototype. The mirror plugin resolves imports from mirror files to the mirror copy when one exists, else production. If an unchanged module imports a mirrored one and the After needs the new version through it, mirror that module too.
- **Data as props.** Views take a view model and callbacks, with no fetching. To split a view that fetches, keep its file as the container (a `container` move with its `hook`, so callers don't change) and move the markup to a new view file. Frames never render containers.
- **Pairing.** Keep ids and structure from Before so elements pair in the highlights and parity.
- **Foundations first.** A new token or shared component goes in the mirror copy of its file before views use it.
- **Tooling.** If the styling system scans sources, add `mirror/` in After-only CSS (Tailwind v4: `@source "../mirror";`). To type-check, use a prototype tsconfig whose `paths` list the mirror first (`"@/*": ["<dir>/mirror/src/*", "src/*"]`).

## spec.js

| Export | Entry |
| --- | --- |
| `values` | `{ area, selector, expected: { property: value }, states?, themes? }`. What the After must render. |
| `differences` | `{ selector, props?, why }`. What production keeps different after shipping. |
| `moves` | `{ from: 'mirror/<path>', to: '<path>', kind, base?, hook? }`. `kind` is `token`, `shared`, `view` or `container`. |

Write values as rendered CSS (`14px`, `600`, `#21201c`), not token names, so a wrong class or missing font fails. Prefer ids over positional selectors. Colors usually need `themes`.

## Measure

- `--mode values`: the After renders every matching value and its fonts load. Reading class names is not enough.
- `--mode parity`: Before and After differ only where `differences` allows. Failures are grouped per element.


## Test the live journey

1. Check `state-prototyping list . --json` for the expected flow, entry and destinations. Resolve any catalog error before sharing a link. Confirm that every required frame renders the actual view. Static hosting cannot execute a React starter’s `frame.tsx`.
2. Open the link in a fresh tab. Check that visible canvas cards show their actual previews before touching zoom. Resize once and check again. Start Run flow. Wait for `window.flowSnapshot?.()?.ready` on the expected state. If it stalls, inspect the frame and server errors before restarting. Restarting clears the draft. Check `live`. A false value means the frame reloads between steps. Restore the live listener if the journey needs to preserve drafts or scroll position.
3. Use the app’s own controls to run the default path. Check the pending view and result. A toolbar transition alone does not prove the app button works.
4. When a timed response has alternatives, choose **Next result** before clicking the submit button. Check the error, retained draft and retry. Confirm the default outcome returns on the next attempt. For an untimed branch, follow each requested action explicitly.
5. For a timed step, open Flow history and dismiss it without choosing a step. Verify the expected result still arrives. Repeat with an explicit pause and verify it stays paused until resumed.
6. Try the narrowest supported width and full screen. Check the keyboard and overflow. Enter a distinctive draft, open Review, switch themes and return. Check the same field still holds the draft. Report any state loss and any external behavior the fixture cannot prove.

For a static collection of independent screens, review each state directly. Do not invent transitions to enable playback.

## Inspect the viewer with UI SDK

Use the viewer's WebMCP tools or `window.agent.snapshot()` in the viewer page to discover named controls. Use `window.agent.query({text: 'Locate'})` to narrow the list. Send `press` or `setValue` steps to `window.agent.act({steps})` using the returned refs. Read the result and refresh refs after navigation.

In Expand, read `window.reviewSnapshot?.()` for the active state, comparison mode, viewport and transitions. For tracked comparisons wait for measurements on the expected state. Check the recorded values, additions, removals and errors before reaching for screenshots. From v0.2.1, `Next: <state>` appears after the user marks a state reviewed. It opens the closest state that still needs a review and stays hidden while a flow runs. Use the prototype frame's accessible controls for project interactions. Inspect rendered pixels when checking appearance or overlap. Never accept a confirmation on the user's behalf.
