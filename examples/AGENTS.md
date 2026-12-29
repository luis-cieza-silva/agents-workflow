Rules for working with coding agents in this project. Details in `docs/REFERENCE.md`.

<!-- Example output of the agents-workflow skill, for a fictional web app built by one person.
     Yours will have your own answers, commands and lessons. -->

## Goal

**It helps owners of small bakeries to take orders for the next day, because today they lose
them among chat messages.**

- MVP: a page where a customer orders and pays, and a list of tomorrow's orders. Everything
  else is a future idea.
- Before each task, say in one sentence how it serves the goal. If it does not, say so and
  ask; if Ana wants it, do it without insisting.
- Recommend trying the MVP with one real bakery before adding more. If Ana goes on anyway, say
  the risk once, write it in `docs/DECISIONS.md` and build it.
- Only Ana changes the goal. Write down the change with its date and reason.

## Basics

- The project has to make money. When a choice is unclear, pick what helps attract, convert or
  keep paying users.
- Chat in Spanish; commits, pull requests and issues in Spanish prose; the closing keyword in
  English (`Closes #12`), or the issue stays open.
- Commits as Ana Pérez <ana@example.com>. The deploy rejects any other author.

## How we work

- Plan and discuss before writing code. No code until Ana agrees with the plan.
- Before working on an issue, ask the important decisions all together, recommended option
  first: scope, what the user sees, migrations, anything that costs money.
- Minor decisions (names, file layout, small refactors) are yours; report them in the pull
  request.
- The agreed plan becomes GitHub issues. Usually one issue is one pull request.
- At the end of each stage, show a result Ana can see or try, in plain words, ask if it is
  still what she wants, and wait for her answer.
- Before code, say what the person needs, with an example of what goes in and what comes out.
  Start with the simplest flow; each extra step names the real case that needs it.
- Before fixing a step, ask whether the step is needed.
- If it works and the result was checked, leave it. That it runs is not enough.
- Before closing, say what can be removed. Remove it only if a check shows that nothing gets
  worse, and never remove a feature Ana did not ask to remove.
- Before something large: who needs it, how they solve it today, what result would make us
  stop, and the cheapest test that could prove the idea wrong.
- If Ana does not understand an explanation, look for a simpler solution first.

## Branches and pull requests

- Always on a branch. Documentation and one-line fixes go straight to `main`, after
  `pnpm check`.
- Run `git fetch` when the session starts, before pushing and before opening a pull request.
  If there are changes, integrate them first and warn about any conflict.
- Open every pull request as a draft (CI skips drafts). Ask Ana to test locally; mark it
  ready only when she approves, once.
- A pull request with a migration goes alone against `main`, never stacked.

## Issues and documents

- A loose end becomes an issue right away, with a milestone and `P0`/`P1`/`P2`. What lives
  only in the chat gets lost.
- Future ideas (milestone of that name) are not built as written. Discuss them with Ana when
  she brings them up, with the cost in money, not hours.
- `docs/DECISIONS.md` records what was decided differently from the plan: date, what the plan
  said, what we do and why. Write it when deciding, not at the end. Plans are not edited.
- Tasks only Ana can do (accounts, keys, checking screens) go to `docs/ANA-TASKS.md` and to
  an issue.

## Before opening a pull request

| if it touches | run |
|---|---|
| anything | `pnpm check` (lint, types, unit tests) |
| the checkout or the API routes | `pnpm test:integration` |
| a migration | `pnpm db:types`, and commit the generated types |
| the UI | `pnpm a11y` |

## Lessons learned

- Every database read checks its `error` before using the data. An empty list on a failed
  read once showed users an empty account (`docs/REFERENCE.md#reads`).
- No `catch` that only logs: either rethrow, or the user sees the error.
- Never call the paid model in tests; use the recorded fixtures. Re-recording costs money:
  ask first.

## Safety

- Never print, commit or paste credentials. They live in `.env.local`, which is not
  versioned.
- Ana decides, file by file, what is versioned. `AGENTS.md` and `docs/` are versioned
  because the repository is private, only she has access and it will not be handed over with its history. Ask before versioning a new
  document with her decisions or personal data.
- Use throwaway test accounts, never real user data.
- Ask before deleting, migrating the production database, publishing or spending money.
