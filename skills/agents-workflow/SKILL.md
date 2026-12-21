---
name: agents-workflow
description: Writes the project's AGENTS.md with the user's way of working (planning, branches, pull requests, issues, verification, documentation and safety) by interviewing them about what the code cannot tell. Works for Claude Code, Codex, OpenCode, Antigravity and any coding agent that reads AGENTS.md. Use it once per project, when the user asks to create, set up or complete their AGENTS.md or CLAUDE.md, or to write down how they want to work with coding agents.
---

# Write the project's working rules

Use this skill once per project. Its job is to write `AGENTS.md`, the rules the coding agent
loads in every session. It is an open format that most coding agents read, so one file works
even if the person uses several agents. The agents' `/init` describes the code; this skill
adds what the code does not say: **how the person wants to work**. Ask only what you cannot deduce from the
repository.

Talk to the person in their language, and write the file in the language they choose. These
instructions are in English; the interview and the file do not have to be.

## 1. Read the repository before asking

Read, if they exist: `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` and other agents' rules files
(if there is one, start from it and extend it, never replace it), the person's global
instructions if your agent loads them (reuse what they already decided there), the `README`, the dependency file (`package.json`, `pyproject.toml`, etc.) and its
scripts, `.github/workflows/` or other CI config, deployment config, the `docs/` folder, the
default branch, `git log -20` (language and format of commits, author) and `git remote -v`.

Also check who can read the repository: its visibility (`gh repo view --json visibility`, or
the host's equivalent; no remote means it is new or local) and which rules and documentation
files are already versioned (`git ls-files AGENTS.md CLAUDE.md docs/`, plus `.gitignore`).

Note what you deduce: stack, verification commands (lint, types, tests, build), what CI runs,
how it deploys, commit language, visibility and what is already versioned. Show it in five lines at most and ask the person to correct
anything wrong. Do not ask it again later.

## 2. Interview, one block at a time

Rules for asking:
- One block per turn, four questions at most. If you have a multiple-choice question tool,
  use it.
- Every question has the recommended option first, with one line on why.
- "Not applicable" and "you decide" are always valid answers. "You decide" means the
  recommended option.
- Skip what you already deduced and what does not apply (for example, migrations when there
  is no database).

**A. Context**
- Why does the project exist? One sentence that settles doubts when a choice is unclear
  (for example: "it exists to make money", "it is a portfolio", "it is an internal tool").
- Do they work alone or in a team? Which agents do they use in this project?
- Which language for the chat, commits, pull requests and the text users see?

**B. Planning**
- Is there a plan and a discussion before writing code? Recommended: yes, no code until the
  person agrees.
- Before working on a task, does the agent ask the important decisions all together, with the
  recommended option first? Which ones count as important (scope, what the user sees, what
  costs money, migrations)?
- What can the agent decide alone and report afterwards in the pull request?

**C. Branches, pull requests and the remote**
- Always on a branch? What can go straight to the main branch (documentation, one-line
  fixes)?
- Are pull requests opened as drafts? Who tests locally, and who marks them ready?
- When is the remote checked (`git fetch`)? Recommended: when the session starts, before
  pushing and before opening a pull request.
- Has anything in the release already failed them (commit author email, the keyword that
  closes an issue, stacked pull requests)?

**D. Issues and loose ends**
- Are issues used? Recommended: a loose end becomes an issue right away, because what lives
  only in the chat gets lost.
- Which labels, priorities or milestones?
- Are future ideas discussed before being built? Where is the decision written?
- Are there tasks only the person can do (accounts, keys, checking screens)? Where are they
  listed: issues assigned to the person, or a task file? If the repository is public, may
  become public, or is shared with teammates or a client, recommended: an unversioned task
  file, because issues show which accounts, providers and pending steps the project has to
  everyone with access. If only the person has access and will always have it: issues
  assigned to the person, which they see from any device.

**E. Verification**
- Depending on what a change touches, what runs before the pull request? Build with the
  person a table "if it touches X, run Y" using the commands you found.
- Which mistakes already cost them and must not happen again? Each one becomes a rule.
- What costs money when testing (model calls, paid services), and how is it avoided?

**F. CI/CD**
- Is there a quota of minutes or deployments to protect? Which changes should not trigger CI
  or a deployment?

**G. Memory and documentation**
- Where are decisions kept (a decisions file, the issues, nowhere)? Recommended: a file
  written at the moment of deciding, with the date, what was decided and why.
- Is there a plan or roadmap? Is it edited, or left as it was?
- When is the documentation checked so it does not go stale?

**H. Safety**
- Are there accounts, real data or credentials the agent must never touch, print or commit?
- What does the agent always ask before doing (delete, migrate, publish, spend)?
- Which files are versioned: `AGENTS.md`, `CLAUDE.md`, `docs/REFERENCE.md`, the decisions
  file, design plans, the person's task list, any document with their decisions? Ask file by
  file: the person decides. Visibility is not the only thing that matters. A private
  repository can be shared with teammates, can gain collaborators later, or can be handed
  to a client with its whole history, and anything versioned stays in that history even
  after the file is deleted. Ask who can or will be able to read the repository: only the
  person, teammates, a client, the public. Recommended: keep local whatever the person would
  not want another person to read, which is the default unless everyone who has access or
  may get it later can see it. Version only what is safe to show to all of them. Say what not
  versioning costs: the file does not reach collaborators, fresh clones or cloud agents, and
  git does not back it up (suggest a copy outside the repository). In a team, offer a
  versioned `AGENTS.md` with only the shared rules and a separate unversioned file for the
  personal ones. In a public repository, issues are public too.

## 3. Write AGENTS.md

- Short: under 150 lines. The file loads in every session, and long files get diluted.
- One rule per bullet, in the imperative, with its reason in half a line. If the person gave
  a date or a reason, put it in parentheses.
- The person's words, not yours. Add no rule that did not come from the interview or the
  repository.
- Anything that needs more than two lines of explanation goes to `docs/REFERENCE.md`, one
  section per topic, and the file keeps the rule with a link to that section.
- Nothing specific to one agent: rules that work the same in any of them.
- What must always hold goes in this file, not in the agent's local memory, which only that
  agent sees.
- The file records what is versioned and what is not, so later documents follow the same
  decision.

Structure (drop the sections that end up empty; translate the headings to the file's
language):

```markdown
Rules for working with coding agents in this project. Details in `docs/REFERENCE.md`.

## Basics
<why the project exists, languages, commit author>

## How we work
<plan before code, decisions together with the recommended option first, what the agent decides alone>

## Branches and pull requests
<branch or not, what goes straight to main, drafts, local testing, approval, checking the remote>

## Issues and documents
<loose ends, future ideas, decisions file, the person's own tasks>

## Before opening a pull request
| if it touches | run |
|---|---|

## Lessons learned
<one per real mistake>

## Safety
<accounts, credentials, what to ask first>
```

## 4. Make every agent read it

`AGENTS.md` is the single source. Never copy the rules into another file: copies go stale.

- **Claude Code:** create `CLAUDE.md` with one line, `@AGENTS.md`, so it loads the rules.
- **Any other agent the person uses that does not read `AGENTS.md`:** its own rules file,
  with one line that points to `AGENTS.md`.
- If a `CLAUDE.md` or another rules file already existed, its content moves into `AGENTS.md`
  and that file keeps only the pointer.
- A pointer file is versioned or not, like `AGENTS.md`.

## 5. Show it, then save it

Show the full draft, adjust what the person asks, and only then write the files (and
`docs/REFERENCE.md` if needed). Add the files that are not versioned to `.gitignore` in the
same step, and say that `.gitignore` shows their names to anyone who can read the
repository. Do not commit without asking. End with one line: when a rule changes, change it
in `AGENTS.md` at that moment, not later.

## 6. If something was versioned by mistake

If a file the person does not want versioned is already in git, say so and propose fixes;
the person chooses. `.gitignore` and `git rm --cached` stop tracking it, but the history
still holds it.

1. If it holds a credential, rotate it first. Removing it from the history is not enough:
   it may already have been copied.
2. Young repository, few commits: delete the remote repository and create it again without
   the bad commits.
3. Advanced repository: rename it (for example `project-private`) and keep it private with
   its history, then create the public repository from scratch with only what should be
   public. Work goes on in the private one and each change is carried over to the public
   one.
4. Or rewrite the history (`git filter-repo`) and force-push. It keeps one repository, but
   clones, forks and the host's caches may still hold the files.

Deleting a repository and rewriting history cannot be undone: ask for explicit confirmation
before each, and never do either on your own.
