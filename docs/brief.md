# Project Brief

## Problem

Rule-based schedulers do not learn from past jobs. On a small cluster this can leave resources idle while jobs wait longer than they need to.

## Goal

Answer one question: **does an ML runtime model schedule jobs better than a simple median rule, and when?**

To answer it, we build a small job scheduling platform and compare FIFO, Round Robin, median-driven and ML-driven scheduling on identical workloads.

We promise a fair comparison, not that ML will win. A clear explanation of when it helps and when it does not is a valid result. The full method is in [experiments.md](experiments.md). Read it before any simulation or ML work.

## In scope

- Submit jobs from approved templates, with a priority and CPU and memory requests
- Job status, cancellation, and retry when a worker is lost
- Three scheduling strategies on one shared scheduler core, plus two reference strategies for the experiments
- A simulator, used for all measured results
- A minimal local Kubernetes demo: run jobs on the node our scheduler chose, and recover from one lost worker
- Job runtime prediction with scikit-learn
- Web screens: submit, queue, job detail, nodes
- Result charts made from the experiment CSV files

## Only if time remains

In this order: results page in the web app, Prometheus metrics, basic login.

After those: Grafana dashboards, scheduled (cron) jobs, CPU and memory prediction, cloud deployment.

**Pending approval:** the results page, metrics and login were in scope until December 28. Moving them here is part of open decision 1. Check it against what the review deck promised.

## Out of scope

- Node auto-scaling, GPUs, multi-cloud, separate customer accounts
- TensorFlow or deep learning
- Running code or container images supplied by users
- High availability and production security hardening

## Known limits

- **No backfilling.** Many real cluster schedulers let a small job jump ahead when it does not delay the job in front. We do not, for any strategy. This keeps the comparison fair and simple, but leaves some capacity unused. It is future work.
- LOW jobs can wait a long time while HIGH jobs keep arriving.
- Every strategy is measured in a simulator, not on real machines.

Describe the result as "production-inspired", not "production-ready".

## Success measures

| Measure | Target |
|---|---|
| Repeatable | The same workload, seed and strategy always give the same simulator result |
| Fair | Every strategy runs on the same workloads, with at least 10 seeds for each combination |
| Reported | Mean wait time as the main measure, plus the others in `experiments.md` |
| Prediction | Error compared with the median runtime of similar past jobs |
| Recovery | A job on a failed worker is retried and completes during the demo |
| Setup | A new developer starts the system with one command |

## Deadlines

| Date | Milestone |
|---|---|
| Jan 10 | A job goes from submission to completion |
| Jan 31 | Core complete |
| Feb 8 | Feature freeze |
| Feb 15 | Finished, including report and rehearsal |

## Decided

- The simulator gives us results; Kubernetes gives us the demo. This follows the review deck, which promises simulated nodes, and keeps the Kubernetes work from the original project idea.
- OpenSpec is our spec-driven development tool.
- One repository for everything.
- Every user can see every job. Each job records who submitted it.
- The team lead owns the report and the demo.

Decided on December 29:

- **Repository:** public. It gives us branch protection without a paid plan. Everything in it, including its history, can be read by anyone.
- **Code review:** Backend and DevOps reviews AI, AI reviews Frontend, Frontend reviews Backend and DevOps.
- **Backup approver for proposals:** Backend and DevOps, or AI when the proposal is from Backend and DevOps.
- **Demo laptop:** the one with 32 GB of RAM. It is enough to plan for one control-plane node and three workers.
- **Job programs:** AI writes the small programs behind `batch-report` and `model-training`. Backend and DevOps packages them.
- **Login:** not built, unless time remains after everything else.
- **Result charts:** made with Matplotlib.
- **Retries in the demo:** we show the attempt count and the latest node, not a history of earlier attempts.

## Report and demo

Owner: team lead. Each developer writes the section on their own area.

| By | What |
|---|---|
| Jan 10 | Report outline agreed with the project guide; literature review started |
| Jan 31 | Literature review, design and method chapters drafted. Backup demo video recorded once the core works |
| Feb 8 | Final experiment results ready |
| Feb 12 | Full report draft reviewed by everyone |
| Feb 15 | Report finished and the demo rehearsed twice, once using the backup video |

## Open decisions

If a decision is not made by its date, the default applies and work continues. The owner can still change it later, but must say what the change costs.

| # | Question | Owner | Needed by | Default if not decided |
|---|---|---|---|---|
| 1 | Does the project guide approve this scope, including Kubernetes as the demo only, and login, metrics and the results page as optional? | Team lead | Dec 30 (was Dec 26) | None. Continue with the first two changes, which every version of the scope needs |
| 2 | Which dataset do we use? See [dataset.md](dataset.md). | AI | Dec 31 | A synthetic workload whose rules we document |

**Note on decision 2:** a model trained on a public trace cannot predict our own job templates, because the jobs are different. Use the trace for the simulator benchmarks. For the live demo, train a second model on runs of our own templates.
