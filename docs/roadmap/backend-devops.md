# Roadmap: Backend and DevOps

**Your role:** you build the system that runs jobs. You own `apps/api`, `services/scheduler`, `packages/db` and `infra`.

**Your goal:** a job goes from submission to completion without getting lost, even when a worker or the scheduler stops.

The official dates are in the [README](../../README.md#roadmap).

```mermaid
gantt
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    section Foundation
    Repository setup              :a1, 2026-12-29, 2026-12-30
    First slice of the API        :a2, 2026-12-30, 2027-01-02
    Finish job submission         :a3, 2027-01-02, 2027-01-05
    Scheduler service             :a4, 2027-01-05, 2027-01-10
    Checkpoint                    :milestone, crit, 2027-01-10, 0d
    section Platform
    Kubernetes trial              :b1, 2027-01-11, 2027-01-12
    Job cancellation              :b2, 2027-01-12, 2027-01-20
    Minimal Kubernetes demo       :b3, 2027-01-20, 2027-01-31
    Core complete                 :milestone, crit, 2027-01-31, 0d
    section Recovery
    Worker failure recovery       :c1, 2027-02-01, 2027-02-08
    Feature freeze                :milestone, crit, 2027-02-08, 0d
    Report and rehearsal          :c2, 2027-02-08, 2027-02-15
```

## Steps

| By | Do | Finished when |
|---|---|---|
| Dec 30 | Workspace, checks and PostgreSQL in Docker (`add-job-submission` 1.1 to 1.3). Review the contract with Frontend (2.1) | Others can run `uv sync` and start the database |
| Dec 31 | Check the RAM of the demo laptop | Decision 3 is recorded |
| Jan 2 | `jobs` table, `GET /templates`, and the simplest working submit and list | **First slice:** Frontend can submit a `quick-test` job |
| Jan 5 | Finish validation, paging and the contract check (2.4 to 2.6), and Docker Compose (4.2) | A teammate starts everything from a fresh clone with one command |
| Jan 6 | `nodes` table, `GET /nodes`, node settings and local executor (`add-fifo-scheduling` 2.1 to 2.3) | Frontend can use the real endpoint |
| Jan 9 | Scheduling loop, single-scheduler lock and restart recovery (2.4 to 2.7) | Jobs finish, and a restart loses none |
| **Jan 10** | Run the 30-job test with the team (4.2) | **The checkpoint is met** |
| Jan 12 | Kubernetes trial, one day at most | Findings are written down, including memory use with three workers |
| Jan 20 | `add-job-cancellation` | A job can be cancelled in every state that is not final |
| Jan 31 | `add-kubernetes-execution`: run a job on the chosen node and report its result | The live demo runs on kind |
| Feb 8 | `add-worker-failure-recovery` | A job on a stopped worker runs again and finishes |
| Feb 12 | Write the architecture and implementation sections | Reviewed by the team |

Write each later proposal about three days before you start it, so that approval does not hold you up.

## Who depends on whom

| | What | When |
|---|---|---|
| You need | The core types, then FIFO, from AI | Jan 2, Jan 7 |
| You need | GitHub Actions, from Frontend, for the contract check | Jan 5 |
| AI needs | The Python workspace | Dec 30 |
| Frontend needs | The approved contract, then the working endpoints | Dec 30, Jan 2 |
| Everyone needs | One command that starts the system | Jan 5 |

Until FIFO arrives on January 7, test the loop with a small stand-in strategy that uses the same interface. You review AI's pull requests, unless decision 4 says otherwise. You are also the backup approver for proposals that are not yours.

## If you fall behind

1. Checkpoint missed: fix it before anything else. Move cancellation behind Kubernetes.
2. Kubernetes too heavy for the laptop: use two workers instead of three.
3. Kubernetes not stable by January 31: show recovery with the local executor, and show Kubernetes only in the backup video.

Do not start `add-metrics` or `add-login` before the core is complete.
