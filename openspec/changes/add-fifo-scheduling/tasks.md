# Tasks

Work test first, as described in `AGENTS.md`.

Groups 1 and 2 can start at the same time once task 1.1 is agreed. Group 3 can start with mock data that matches the `GET /nodes` example in `design.md`.

## 1. Scheduler core (AI)

- [ ] 1.1 Define the job, node and placement types and the `Strategy` interface, and agree them with Backend; verify the package imports no database, web or Kubernetes code
- [ ] 1.2 Implement FIFO ordering, including tie-breaks and stopping at the first job that does not fit; verify tests cover every ordering scenario
- [ ] 1.3 Implement first-fit placement; verify tests cover every placement and capacity scenario
- [ ] 1.4 Add a test that generates 1,000 random queues from fixed seeds; verify no node goes over capacity and repeated runs give identical placements
- [ ] 1.5 Require 90% test coverage for `packages/scheduler_core` in GitHub Actions; verify that removing a test file fails the check

## 2. Scheduler service and API (Backend and DevOps)

- [ ] 2.1 Add the `nodes` table, migration and `GET /nodes`, and regenerate `apps/api/openapi.json`; verify tests cover an idle and a busy node and the contract check passes
- [ ] 2.2 Load and check node settings at startup; verify tests cover valid settings and nodes that are too small
- [ ] 2.3 Add the `Executor` interface and local executor; verify tests cover a job that succeeds and one that fails
- [ ] 2.4 Add the scheduling loop; verify a test takes a job from QUEUED to SUCCEEDED and another to FAILED, with node, times and reason saved
- [ ] 2.5 Add the single-scheduler lock; verify a test runs two schedulers and every job starts once
- [ ] 2.6 Add restart recovery; verify tests cover jobs with and without attempts remaining
- [ ] 2.7 Add the scheduler to Docker Compose; verify `quick-test` starts within 5 seconds of being submitted

## 3. Web app (Frontend)

- [ ] 3.1 Show node, times, attempts and failure reason on the job page, and the node in the job list, following `docs/screens.md`; verify tests cover a job finishing while viewed and a failed job
- [ ] 3.2 Regenerate the web types and build the nodes page with usage bars, following `docs/screens.md`; verify tests cover changing usage and no nodes

## 4. Integration (whole team)

- [ ] 4.1 Extend the browser test to submit `quick-test` and wait for Succeeded; verify it passes in GitHub Actions
- [ ] 4.2 Submit 30 mixed jobs, restart the scheduler halfway, and verify every job reaches SUCCEEDED or FAILED

## Workflow follow-up

- Archive this change after it is merged.
- Demonstrate it to the team lead by January 10 and decide whether the Kubernetes scope stays as planned.
