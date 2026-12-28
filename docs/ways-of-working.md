# Ways of Working

How a small product team works, reduced to what helps three developers and a remote lead. The steps for building a feature are in `README.md`; this file covers everything around them.

## Roles

| Role | Who | Decides |
|---|---|---|
| Product owner | Team lead | What we build, in what order, and what we drop |
| Area owner | Each developer | How their area is built |
| Reviewer | Another developer | Whether the code is ready to merge |

**Approvals must not block work.** The team lead answers a proposal within 24 hours. After that, the backup approver decides. The backup is Backend and DevOps, or AI when the proposal is from Backend and DevOps.

If two people disagree, the area owner decides. If it changes scope or a date, the team lead decides.

## Task board

Use one GitHub Projects board with five columns: **Backlog, Ready, In progress, In review, Done**.

- One card per task group in an OpenSpec change, with a link to the change. `tasks.md` holds the detail; do not copy it.
- Each person has at most two cards in progress.
- A card is **Ready** when its change is approved and nothing blocks it.
- A card is **Done** when it meets the list at the end of `AGENTS.md`.

## Weekly rhythm

| When | What | Length |
|---|---|---|
| Every working day | Each person posts: done, next, blocked | Written, 2 minutes |
| Start of the week | Choose the week's cards from the roadmap | 30 minutes |
| End of the week | Show working software, then agree one thing to improve | 45 minutes |

Demonstrate the running system, not slides. If you are stuck for more than two hours, ask in the group.

## Reviews

- Backend and DevOps reviews AI, AI reviews Frontend, and Frontend reviews Backend and DevOps.
- Review within one working day. Reviews come before new work.
- Keep a pull request under about 400 changed lines, not counting generated files.
- Check in this order: does it match the spec, is it correct, is it tested, is it easy to read.
- Mark each comment **must fix** or **suggestion**.
- Read the tests before the code. Each scenario needs one. For the work listed in step 2 of `AGENTS.md`, its commit comes before the code that passes it.

**AI review first.** Before asking a teammate, the author opens a new AI session, so that it does not defend its own code, and asks:

> Review this branch against its OpenSpec change, `AGENTS.md` and `docs/conventions.md`. List missing scenarios, bugs, tests that would pass even if the code were wrong, and broken rules. Give the file and line for each. Do not change anything.

Fix or answer each point, then ask a person. AI never approves or merges.

## Bugs

Open a GitHub issue with the steps, what you expected, what happened and any logs.

| Level | Meaning | Action |
|---|---|---|
| High | The main flow is broken or data is wrong | Fix before other work |
| Medium | A feature is broken but there is a way around it | Fix this week |
| Low | Cosmetic | Backlog |

Every bug fix includes a test that fails without the fix. If the spec was wrong, correct it through an OpenSpec change.

## Releases

Tag `main` at each milestone and write three to five lines on what changed.

| Tag | Milestone | Date |
|---|---|---|
| `v0.1.0` | A job goes from submission to completion | Jan 10 |
| `v0.2.0` | Core complete | Jan 31 |
| `v0.9.0` | Feature freeze | Feb 8 |
| `v1.0.0` | Final submission | Feb 15 |

`main` must always start and pass its tests. If a merge breaks it, fix or revert it before anything else.

## Decisions

Record technical decisions in the change's `design.md`, and project decisions in `docs/brief.md`. A decision made only in chat does not count. Every open decision has a date and a default, and the default applies when the date passes.

## What we skip on purpose

Story points, sprint reports, separate staging servers, long-lived branches and on-call duty. They solve problems that larger teams have. Add no more process documents before the January 10 checkpoint. Review this page then and remove anything that is not helping.
