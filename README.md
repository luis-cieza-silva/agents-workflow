# agents-workflow

[Leer en español](README.es.md)

A skill that writes your project's `AGENTS.md` or `CLAUDE.md` with **your way of working**:
whether you plan before coding, what goes on a branch, how pull requests are opened, what is
checked before merging and where decisions are kept.

`/init` reads your code and describes the project. This skill adds what the code does not
say: your working rules. It reads the repository first and only asks what it cannot deduce.

## What it does

1. Reads the repository: stack, scripts, CI, deployment, commit history.
2. Shows you what it deduced, in five lines, so you can correct it.
3. Interviews you one block at a time, with the recommended option first: context,
   planning, branches and pull requests, issues, verification, CI/CD, documentation and
   safety. "You decide" is always a valid answer.
4. Shows you the draft and writes the file only after you approve it.

It writes `AGENTS.md`, the file most coding agents read, or `CLAUDE.md` if you only use
Claude Code. If you use both, `CLAUDE.md` just imports `AGENTS.md`, so the rules live in one
place. It talks to you in your language and writes the file in the language you choose.

See [examples/AGENTS.md](examples/AGENTS.md) for what a finished file looks like.

## Install

**Claude Code**, as a plugin:

```
/plugin marketplace add luis-cieza-silva/agents-workflow
/plugin install agents-workflow@agents-workflow
```

**Other agents** (Codex, Cursor, Gemini CLI, GitHub Copilot and others that support skills):

```
npx skills add luis-cieza-silva/agents-workflow
```

**By hand:** copy [`skills/agents-workflow/`](skills/agents-workflow) to your agent's skills
folder, for example `~/.claude/skills/agents-workflow/` for all your projects, or
`.claude/skills/agents-workflow/` inside one repository.

## Use

In your project, ask your agent: "set up the AGENTS.md for this project" (or "the
CLAUDE.md"). You use it once per project. After that, when a rule changes, change it in the
file at that moment.

## License

[MIT](LICENSE)
