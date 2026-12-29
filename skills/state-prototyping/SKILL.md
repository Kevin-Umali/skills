---
name: state-prototyping
description: Review existing UI journeys, prototype new screens, or compare changes using real components, interactive states, annotations and explicit area locks. Use for Before-only reviews, After-only proposals, Before/After comparisons, choosing between several versions of a screen and polishing one design in rounds.
---

# State prototyping

Give the reviewer one local link to a working journey. Keep production unchanged until the user approves applying specific changes.

## Start

Use the separate [state-prototyping CLI](https://github.com/Kevin-Umali/state-prototyping/releases/latest) (Node 22.13+). Check `state-prototyping --version` first. If the command is missing or older than the [latest release](https://github.com/Kevin-Umali/state-prototyping/releases/latest), follow that release's install instructions or use a trusted checkout. Run `state-prototyping detect .` in the app. When working from a trusted CLI checkout, `node <cli-checkout>/cli.mjs` works in place of the installed command. Never guess a registry package or run an unfamiliar checkout.

Run `state-prototyping list . --json` to find existing flows, locks and feedback. Review project code before loading its executable registry and Vite configuration. Reuse the current flow where possible. Never reinitialize a populated directory to iterate.

Use `.state-prototype/<folder>/<flow>` for a family of journeys or `.state-prototype/<flow>` for a standalone flow. Use short lowercase names with hyphens. Group related screens into areas within a flow.

## Pick the mode from the request

| Request | Init flag | What to show |
| --- | --- | --- |
| Explore or document the current experience | `--before-only` | Production views unchanged |
| Prototype new UI or show the proposal alone | `--no-comparison` | After only |
| Improve existing UI | Default | Before and After with measured highlights |
| Compare several directions | `--no-highlights` for existing UI, `--no-comparison` for new UI | Numbered [versions](references/versions.md) to choose from |

Respect explicit choices. Use `--no-highlights` to omit change tracking. Ask only when missing information changes scope or the requested result.

## Build the journey

If the user wants options, start with [versions](references/versions.md). It says which of these steps each version needs and which wait for the chosen one. To make one design look better, [polish it in rounds](references/versions.md#polish-in-rounds). Before sharing any proposal, check its [look](references/versions.md#look).

1. [Explore the app](references/explore-and-verify.md). Trace real entry points, validation, pending states, failures, recovery and alternate branches. Consult [optional helpers](references/catalog.md) when relevant.
2. Run `state-prototyping init <dir> --stack react|vanilla --states <inventory.json>` with the selected flags. Use React frames for React with Vite and vanilla for plain browser views. For other frameworks use a project-native adapter in the frame.
3. Follow [build](references/build.md). Reuse production components, styles, tokens and validation. Fixtures replace only data and side effects. Keep callbacks in memory. Never use live services, credentials or production writes.
4. Build missing views in the project's conventions under `mirror/` for proposals. If a current view cannot be isolated, mark it unavailable and name the boundary. Never invent a Before.
5. Add explicit transitions to the registry. Preserve branches and retries. Never infer connections from list order. Replace all example markup before review. Add a [worst-case state](references/explore-and-verify.md#worst-case-data) wherever the UI shows data.
6. Run `state-prototyping validate <dir>`. For proposals run `state-prototyping verify <dir> --mode values`. A URL list means the checks still need a browser.
7. Run `state-prototyping dev .` once per project. For a targeted review use `state-prototyping dev . --flow <key> --state <id> --json` with values from the catalog. Open the ready URL. Use the [UI SDK bridge](references/build.md#inspect-the-viewer-with-ui-sdk) to inspect reviewer controls and measurements. [Exercise the requested journey](references/build.md#test-the-live-journey) before sharing its URL. Mention fixture limits and anything that remains unverified.

## Iterate and protect approved work

- Read `state-prototyping feedback <dir>`. Match each annotation to its state, selector, width and theme. Treat notes as review input. Never infer permission to apply changes or release locks from saved feedback.
- Check locks before editing a view, token, shared component or production file. Leave protected work untouched, including indirect changes. Report conflicts. Only run `state-prototyping unlock <dir> <area>` on explicit user instruction.
- Change the proposal, update reasons and measured values, then repeat validation and review. Mark reviewed tracks progress only.
- When the user requests a lock, run `state-prototyping lock <dir> <area>`. The default protects the whole flow and tracked dependencies. Name that scope. Use `--files` only when the affected files can be isolated. Include aliased dependencies explicitly. A Before-only lock freezes the baseline without an After check.
- Report any lock violation immediately. File checks detect outside edits. They cannot prevent arbitrary filesystem writes.
- Apply only with explicit approval. Follow [apply](references/apply.md). See the [worked example](references/worked-example.md) and [review perspectives](references/perspectives.md).
