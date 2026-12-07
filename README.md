# agents-workflow

[Leer en español](README.es.md)

A skill for coding agents (Claude Code, Codex, OpenCode, Antigravity and others) that writes
your project's `AGENTS.md` with **your way of working**: whether you plan before coding, what
goes on a branch, how pull requests are opened, what is checked before merging and where
decisions are kept.

An agent's `/init` reads your code and describes the project. This skill adds what the code
does not say: your working rules. It reads the repository first and only asks what it cannot deduce.

## What it does

1. Reads the repository: stack, scripts, CI, deployment, commit history.
2. Shows you what it deduced, in five lines, so you can correct it.
3. Interviews you one block at a time, with the recommended option first: context,
   planning, branches and pull requests, issues, verification, CI/CD, documentation and
   safety. "You decide" is always a valid answer.
4. Shows you the draft and writes the file only after you approve it.

`AGENTS.md` is an open format that most coding agents read, so one file serves all the agents
you use. For agents that read their own file instead, it adds a one-line pointer to
`AGENTS.md` (for Claude Code, a `CLAUDE.md` with `@AGENTS.md`), so the rules live in one
place. If you already have a `CLAUDE.md` or another rules file, it starts from it. It talks to
you in your language and writes the file in the language you choose.

See [examples/AGENTS.md](examples/AGENTS.md) for what a finished file looks like.

## Install

**Claude Code**, as a plugin:

```
/plugin marketplace add luis-cieza-silva/agents-workflow
/plugin install agents-workflow@agents-workflow
```

**Codex, OpenCode, Antigravity, Cursor and other agents**, with [skills](https://skills.sh):

```
npx skills add luis-cieza-silva/agents-workflow
```

It installs to `.agents/skills/`, the folder those agents share, and detects the agents you
have. Add `-g` to install it for all your projects, or `-a codex` to pick an agent.

**By hand:** copy [`skills/agents-workflow/`](skills/agents-workflow) to your agent's skills
folder: `.agents/skills/` for most agents, `.claude/skills/` for Claude Code, inside one
repository or in your home folder for all your projects.

## Use

In your project, ask your agent: "set up the AGENTS.md for this project". You use it once
per project. After that, when a rule changes, change it in the file at that moment.

## License

[MIT](LICENSE)
