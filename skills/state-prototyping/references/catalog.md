# Optional catalog: skills and MCP servers

Offer the few that fit; the user picks or chooses none. Load nothing by default, except the design skill [versions](versions.md#direction) asks for. User-named helpers get the same treatment. Confirm a helper is installed or connected, and read it, before relying on it.

| Name | Use for |
| --- | --- |
| `tactile-design` | A complete look: layered, quiet product UI in light and dark. Only when the user wants that look |
| `interaction-design` | Microinteractions, feedback states |
| `better-interface` | Polishing the chosen design. Ranked whole-interface review; then one domain each: `better-accessibility`, `better-colors`, `better-layout`, `better-typography`, `better-ui` (surfaces, icons), `better-motion` (motion), `better-writing` (labels, errors, empty states) |
| `emil-design-eng`, `animate`, `animate-expo` (React Native), `animation-vocabulary`, `find-animation-opportunities`, `improve-animations`, `review-animations` | Motion craft, naming, audits |
| `break-ui` | A deeper pass on [worst-case data](explore-and-verify.md#worst-case-data) |
| `prototype`, `pick-ui-library` | Started by the user only: alternatives for one component behind its own picker, or a UI library choice. For screens and journeys use [versions](versions.md) |
| `transitions-dev`, `transitions-polish`, `transitions-ui-generation` | Ready-made web transitions, tuning, explicit generation-style reveals |
| `shadcn` | Projects already on shadcn |
| `ui-review` | Critique of a screen, flow or prototype |
| `unslop-ui` | Finding a direction before [versions](versions.md) when the project has none, and removing generic AI patterns from the chosen one (name may differ from upstream `unslop`) |
| MCP `devlibs` | Search and read open-source UI components, install plans per library (`search_components`, `get_component`, `get_install_plan`, `get_library_setup`, `list_libraries`) |
| MCP `ruixen-mcp` | Ruixen UI registry (`searchRegistryItems`, `listRegistryItems`, `getRegistryItem`) |

MCP components belong to the prototype: keep each licence with its code and follow the server's setup. Never swap an existing product's own components for them, and a lookup does not authorize a redesign.

## Using helpers together

Helpers disagree on details such as icon sets, font weights and shadows. Follow the user's request first, then the project's design system and brand, then the agreed direction, then the helper. Between two helpers, the one that specializes in the question wins. Use at most one that brings its own look. Report an accessibility failure even when the project's style causes it.

A helper's edits go in `mirror/`, even when its own steps say to edit the project.

## Sources (read only when installing)

As last checked, not an endorsement. Confirm current setup at the publisher before connecting.

- `tactile-design`: [kosta4a/tactile-design](https://github.com/kosta4a/tactile-design)
- `interaction-design`: [wshobson/agents](https://github.com/wshobson/agents) (`plugins/ui-design/skills/interaction-design`)
- `better-*`: [jakubkrehel/skills](https://github.com/jakubkrehel/skills)
- `emil-design-eng`, animation skills, `break-ui`, `prototype`, `pick-ui-library`: [emilkowalski/skills](https://github.com/emilkowalski/skills)
- `transitions-*`: [transitions.dev](https://transitions.dev), [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev)
- `shadcn`: [ui.shadcn.com](https://ui.shadcn.com), [shadcn-ui/ui](https://github.com/shadcn-ui/ui)
- `ui-review`: [design.how](https://design.how)
- `unslop-ui`: [heydamir/unslop](https://github.com/heydamir/unslop)
- `devlibs`: [devlibraries.com](https://devlibraries.com), endpoint `https://mcp.devlibraries.com/mcp`
- `ruixen-mcp`: [ruixen.com](https://ruixen.com), [ruixenui/mcp.ruixen.com](https://github.com/ruixenui/mcp.ruixen.com), npm `@ruixen/mcp`

## Missing helpers

Explain its role and ask before adding it. Adding a skill or connecting an MCP changes the user's configuration, so never do either silently and never invent a source, package or command. Verify the upstream and its instructions first; if you cannot, say so and ask for a trusted source. A missing helper never blocks the work.
