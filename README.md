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

### [brief-to-proof](./skills/brief-to-proof/SKILL.md)

Set up work that runs without you, and the agent that does it. For ordinary coding, reviews and questions, just ask your agent. It doesn't need this skill.

| You want to | Type this in Codex (use `/` in Claude Code) |
| --- | --- |
| Leave a task running overnight | `$brief-to-proof write an overnight goal that ends when the tests pass` |
| Finish a list while you're away | `$brief-to-proof work through TODO.md, I'm offline until tomorrow` |
| Improve one number, such as build time | `$brief-to-proof get the build time down overnight` |
| Split work across agents | `$brief-to-proof split this audit across three agents` |
| Keep secrets away from the agent | `$brief-to-proof stop Codex from reading .env files` |
| Approve risky commands first | `$brief-to-proof ask me before every git push` |
| Clean up old rules | `$brief-to-proof clean up my AGENTS.md` |
| Check whether a rule or skill helps | `$brief-to-proof test whether this skill changes anything` |
| Move an app to a newer model | `$brief-to-proof move this app to claude-opus-5-6` |

### [go-further](./skills/go-further/SKILL.md)

Give the agent a goal in your own words. It checks the available context, states minor assumptions, and asks before making a choice that changes the goal, scope, or permissions.

- `$go-further Why is this export slow?` checks the cause and suggests a fix without editing.
- `$go-further Should we simplify this flow?` compares options and explains when the recommendation changes.
- `$go-further Speed up this export.` looks for a 10× gain, makes the change, checks the output and reports measured results.

### [state-prototyping](./skills/state-prototyping/SKILL.md)

Use `$state-prototyping` to review current UI, build a proposal, compare both, or choose between several versions of a screen. It also tests designs with worst-case data and can polish one design in rounds, keeping the best until something beats it. The skill contains instructions and references. The separate `state-prototyping` CLI provides the local viewer, annotations, validation and lock checks.

Install the [CLI release](https://github.com/Kevin-Umali/state-prototyping/releases/tag/v0.2.1) with Node.js 22.13 or later before using the skill.

```sh
npm install -g https://github.com/Kevin-Umali/state-prototyping/releases/download/v0.2.1/kevin-umali-state-prototyping-0.2.1.tgz
state-prototyping --version
```

The viewer discovers `.state-prototype/<flow>` and `.state-prototype/<folder>/<flow>` inside your app. Run `state-prototyping dev .` there. The plugin hook invokes the installed CLI after edits when available.

### [replay-failures](./skills/replay-failures/SKILL.md)

Turn mistakes that agents keep making in your project into cases you can run again. Then change the rules, skills or tools until the mistakes stop, with a score before and after.

| You want to | Type this in Codex (use `/` in Claude Code) |
| --- | --- |
| Turn past mistakes into an eval | `$replay-failures look at my past sessions here` |
| Stop one habit | `$replay-failures agents keep translating texts themselves` |
| Check a rule or skill change | `$replay-failures did my AGENTS.md change help?` |
| Check a new model | `$replay-failures run our cases on the new model` |

Each case gives Claude Code, Codex or another agent the same task in a clean copy of a small project, and a short check judges the files it left behind. Your personal rules and skills stay out of the runs. Real runs use your subscription or API credit, so the skill says what they will cost first.

### [worth-fixing](./skills/worth-fixing/SKILL.md)

Find the problem most worth fixing in a codebase, fix it and prove it. Every lead has to survive an attempt to prove it wrong. Ask a question to get a report. Ask for a fix to get a change, left uncommitted.

- `$worth-fixing what should I fix here?`
- `$worth-fixing clean this up before merge`
- `$worth-fixing would our tests catch a real mistake?`

You can also say what to look for. Words combine, and you can add a path: `$worth-fixing src/export speed cost`.

| Type | It looks for |
| --- | --- |
| `bugs` | Wrong results, edge cases, failures halfway |
| `hotspots` | Files that keep getting fixed, and the cause nobody removed |
| `docs` | Examples, options and promises that the code doesn't keep |
| `security` | Outside data that reaches something risky, missing permission checks |
| `cleanup` | Code nobody needs, and one change that needs edits in many places (`slop` works too) |
| `speed` | What people, builds and CI wait for |
| `cost` | Queries, tokens, traffic and jobs that cost money |
| `setup` | What stops a new person or agent from getting the project to run |
| `tests` | Mistakes your tests would miss, and tests that only cost time |
| `rules` | Project rules that agents keep breaking |
| `history` | What slowed agents down in this project's past sessions, with any agent that saves them |

Then say how far to go: `$worth-fixing bugs report-only`.

| Type | What happens |
| --- | --- |
| nothing | Fixes the best leads, one at a time |
| `quick` | Fixes one thing, then stops |
| `report-only` | Changes nothing (`audit` works too) |
| `everything` | Lists every problem it can prove, which costs more (`deep` works too) |
| `10x` | Aims for ten times better and reports the measured gain |

To prove a fix, it puts the old code back in a temporary copy and checks that the new test fails there. It tests your tests the same way, with one planted mistake at a time.

## Develop

```bash
npm run check-frontmatter
npm run check-plugin
```

Each skill is a folder under `skills/` with a `SKILL.md`. Conventions for editing are in [AGENTS.md](./AGENTS.md). Changes are listed in [CHANGELOG.md](./CHANGELOG.md).

## License

[MIT](./LICENSE)
