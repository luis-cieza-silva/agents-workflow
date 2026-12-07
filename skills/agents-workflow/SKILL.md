---
name: agents-workflow
description: Writes the project's AGENTS.md or CLAUDE.md with the user's way of working (planning, branches, pull requests, issues, verification, documentation and safety) by interviewing them about what the code cannot tell. Use it once per project, when the user asks to create, set up or complete their AGENTS.md or CLAUDE.md, or to write down how they want to work with coding agents.
---

# Write the project's working rules

Use this skill once per project. Its job is to write the instructions file that the coding
agent loads in every session. Tools like `/init` describe the code; this skill adds what the
code does not say: **how the person wants to work**. Ask only what you cannot deduce from the
repository.

Talk to the person in their language, and write the file in the language they choose. These
instructions are in English; the interview and the file do not have to be.

## 1. Read the repository before asking

Read, if they exist: `AGENTS.md` and `CLAUDE.md` (if there is one, extend it, never replace
it), the `README`, the dependency file (`package.json`, `pyproject.toml`, etc.) and its
scripts, `.github/workflows/` or other CI config, deployment config, the `docs/` folder, the
default branch, `git log -20` (language and format of commits, author) and `git remote -v`.

Note what you deduce: stack, verification commands (lint, types, tests, build), what CI runs,
how it deploys, commit language. Show it in five lines at most and ask the person to correct
anything wrong. Do not ask it again later.

## 2. Decide which file to write

- `AGENTS.md` exists: extend it.
- Only `CLAUDE.md` exists: extend it.
- Neither: ask which agents they use. Only Claude Code: write `CLAUDE.md`. Any other agent,
  or more than one: write `AGENTS.md`, the file most agents read, and if they also use Claude
  Code, add a `CLAUDE.md` whose only line is `@AGENTS.md`, so both read the same rules.

## 3. Interview, one block at a time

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
- Do they work alone or in a team? Do other agents touch the repository too?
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
  listed?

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

## 4. Write the file

- Short: under 150 lines. The file loads in every session, and long files get diluted.
- One rule per bullet, in the imperative, with its reason in half a line. If the person gave
  a date or a reason, put it in parentheses.
- The person's words, not yours. Add no rule that did not come from the interview or the
  repository.
- Anything that needs more than two lines of explanation goes to `docs/REFERENCE.md`, one
  section per topic, and the file keeps the rule with a link to that section.
- What must always hold goes in this file, not in the agent's local memory, which is not
  versioned and nobody else sees.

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

## 5. Show it, then save it

Show the full draft, adjust what the person asks, and only then write the file (and
`docs/REFERENCE.md` if needed). Do not commit without asking. End with one line: when a rule
changes, change it in the file at that moment, not later.
