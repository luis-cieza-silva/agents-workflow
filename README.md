<div align="center">

# agents-workflow

**Your agent plans with you, asks before it codes, and works the way you decide.**

A skill that writes your project's `AGENTS.md` by interviewing you about how you want to work.

[![License: MIT](https://img.shields.io/badge/license-MIT-FF7A1A.svg)](LICENSE)
[![AGENTS.md](https://img.shields.io/badge/writes-AGENTS.md-0E1014.svg)](https://agents.md)
[![Works with](https://img.shields.io/badge/works_with-Claude_Code_·_Codex_·_OpenCode_·_Antigravity-A9AFBB.svg)](#install)

[Install](#install) · [The workflow](#the-workflow-it-sets-up) · [How it works](#how-it-works) · [Example](examples/AGENTS.md) · [Leer en español](README.es.md)

</div>

---

An agent's `/init` reads your code and describes the project. It cannot know **how you want
to work**: whether you plan before coding, what goes on a branch, when a pull request is
ready, what runs before merging, or where decisions are kept. This skill asks you, and writes
it down once, so you stop repeating it in every session.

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
have. Add `-g` for all your projects, or `-a codex` to pick an agent.

<details>
<summary><b>By hand</b></summary>

Copy [`skills/agents-workflow/`](skills/agents-workflow) to your agent's skills folder:
`.agents/skills/` for most agents, `.claude/skills/` for Claude Code, inside one repository or
in your home folder for all your projects.

</details>

Then, in your project, ask your agent:

> set up the AGENTS.md for this project

## The workflow it sets up

The interview recommends this cycle. Every step is a question, so you keep what fits your
project and change the rest.

```mermaid
flowchart TD
    S[git fetch when the session starts] --> P[Plan and discuss]
    P -- No agreement yet --> P
    P -- Agreed --> I[Plan becomes issues]
    I --> C{Kind of change}
    C -- Docs or a one-line fix --> M[Straight to main]
    C -- Anything else --> R[Branch]
    R --> F[git fetch before push and PR]
    F --> D[Draft pull request]
    D --> T[You test locally]
    T -- Changes needed --> R
    T -- Approved --> L[Ready for review]
    L --> CI[CI]
    CI -- Fails --> R
    CI -- Passes --> G[Merge to main]
    G --> CD[Automatic deploy]

    classDef you fill:#FF7A1A,stroke:#FF7A1A,color:#15171C
    classDef agent fill:#161920,stroke:#A9AFBB,color:#ECEEF2
    class P,C,T,L you
    class S,I,M,R,F,D,CI,G,CD agent
    linkStyle default stroke:#A9AFBB
    linkStyle 1,9,12 stroke:#FF4B3B,color:#FF4B3B
```

<sub>Orange: you decide. Grey: the agent and CI do it. Red: what fails goes back.</sub>

## How it works

| Step | What the agent does |
|---|---|
| **1. Reads** | The repository: stack, scripts, CI, deployment, commit history, who can read the repository, and any rules file you already have (`CLAUDE.md`, `GEMINI.md`…). |
| **2. Confirms** | Shows you what it deduced, in five lines, so you can correct it. It never asks that again. |
| **3. Interviews** | One block at a time, four questions at most, recommended option first: the goal in one short line, planning and how to avoid building more than needed, branches and pull requests, issues, verification, CI/CD, documentation, safety, and which files are versioned. "You decide" is always a valid answer. |
| **4. Writes** | Shows you the draft and writes `AGENTS.md` only after you approve it. Under 150 lines, one rule per bullet, in your words. |

It talks to you in your language and writes the file in the language you choose.

## One file for every agent

`AGENTS.md` is an [open format](https://agents.md) that most coding agents read, so the rules
live in one place. For agents that read their own file, the skill adds a one-line pointer
instead of a copy, because copies go stale:

| Agent | Reads |
|---|---|
| Codex, OpenCode, Cursor, Antigravity and others | `AGENTS.md` |
| Claude Code | `CLAUDE.md` containing `@AGENTS.md` |

If you already have a `CLAUDE.md` or another rules file, its rules move into `AGENTS.md`.

## Versioned or not

These files hold your decisions and sometimes personal data. You decide, file by file, which
ones go into git. Even a private repository may be shared with teammates or handed to a client
with its whole history, so the skill recommends keeping local whatever you would not want
another person to read, and versioning only what is safe for everyone who has or may get access. If something was versioned by
mistake, it proposes fixes, and it never deletes a repository or rewrites history without
your confirmation.

## What you get

- **A clear goal:** one short line you agree on, so the agent does not drift, and a result to
  check at the end of each stage.
- **Less rework:** doubts are settled before the code, not after.
- **Context that survives:** loose ends become issues, not chat messages that get lost.
- **You know why:** decisions are written when they are made.
- **No repeating yourself:** the rules load in every session.
- **Small, reversible pull requests**, and fewer CI minutes spent on drafts and docs.
- **You keep the decision:** the agent proposes and writes, you approve.

See a finished file in [examples/AGENTS.md](examples/AGENTS.md).

## License

[MIT](LICENSE) © Luis Cieza
