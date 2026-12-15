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

Install the skills as a plugin to enable the CLI edit check when the executable is on your PATH.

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

Use `$state-prototyping` to review current UI, build a proposal, or compare both. The skill contains instructions and references. The separate `state-prototyping` CLI provides the local viewer, annotations, validation and lock checks.

Install the [CLI release](https://github.com/Kevin-Umali/state-prototyping/releases/tag/v0.2.0) with Node.js 22.13 or later before using the skill.

```sh
npm install -g https://github.com/Kevin-Umali/state-prototyping/releases/download/v0.2.0/kevin-umali-state-prototyping-0.2.0.tgz
state-prototyping --version
```

The viewer discovers `.state-prototype/<flow>` and `.state-prototype/<folder>/<flow>` inside your app. Run `state-prototyping dev .` there. The plugin hook invokes the installed CLI after edits when available.

## Develop

```bash
npm run check-frontmatter
npm run check-plugin
```

Each skill is a folder under `skills/` with a `SKILL.md`. Conventions for editing are in [AGENTS.md](./AGENTS.md). Changes are listed in [CHANGELOG.md](./CHANGELOG.md).

## License

[MIT](./LICENSE)
