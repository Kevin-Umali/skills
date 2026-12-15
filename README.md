# skills

My personal agent skills, in the `SKILL.md` format that Claude Code, Codex and other agents read.

## Install

```bash
npx skills add Kevin-Umali/skills
```

It lists the skills, then asks which agents to install them to. Useful options:

```bash
npx skills add Kevin-Umali/skills --list                      # see what is available
npx skills add Kevin-Umali/skills --skill state-prototyping   # one skill
npx skills add Kevin-Umali/skills -g                          # user-level instead of project-level
npx skills update                                             # pull the latest
npx skills remove state-prototyping
```

Or install everything as a plugin, which also adds the state-prototyping edit check as a hook:

```bash
claude plugin marketplace add Kevin-Umali/skills && claude plugin install kevin-umali-skills@kevin-umali
```

```bash
codex plugin marketplace add Kevin-Umali/skills && codex plugin add kevin-umali-skills@kevin-umali
```

Codex asks you to review the plugin's hook in `/hooks` before it runs.

Prefer no tooling? Clone the repo and symlink a skill into your agent's skills folder, so `git pull` keeps it current:

```bash
ln -s "$PWD/skills/state-prototyping" ~/.claude/skills/state-prototyping
```

## Skills

### [go-further](./skills/go-further/SKILL.md)

Give the agent a goal in your own words. It checks the available context, states minor assumptions, and asks before making a choice that changes the goal, scope, or permissions.

- `$go-further Why is this export slow?` checks the cause and suggests a fix without editing.
- `$go-further Should we simplify this flow?` compares options and explains when the recommendation changes.
- `$go-further Speed up this export.` looks for a 10× gain, makes the change, checks the output and reports measured results.

### [state-prototyping](./skills/state-prototyping/SKILL.md)

Prototype a screen or flow with realistic states (loading, empty, error, success) to review before building it. Changes are written as real project code, so the approved prototype moves into the codebase instead of being rebuilt. Invoke it with `/state-prototyping` in Claude Code or `$state-prototyping` in Codex.

- Real states from fictional fixtures, with no live calls.
- A review shell: searchable states, width and theme switching, and the current screen beside the proposed one.
- Optional highlights that outline what changed, list each change as `height 48px → 36px`, and give the reason.
- Proposed changes are copies of the project's own files, kept in the prototype until approval and written in its styling, tokens and components.
- The numbers each change must render live in one `spec.js` and are measured in the page, not read from class names.
- On approval the files move into the project, and a parity check confirms the shipped screen matches the prototype.
- Starters for plain HTML and React on one shared core, scripts to set up, check and measure a prototype, and an optional Vite plugin.
- It asks first: design references, helper skills and MCP servers, a side-by-side comparison, and highlights.
- A hook checks the prototype after each edit and reports problems to the agent: in Claude Code once the skill is used, in Codex when installed as the plugin.

## Develop

```bash
npm run check-frontmatter
npm run check-plugin
```

Each skill is a folder under `skills/` with a `SKILL.md`. Conventions for editing are in [AGENTS.md](./AGENTS.md). Changes are listed in [CHANGELOG.md](./CHANGELOG.md).

## License

[MIT](./LICENSE)
