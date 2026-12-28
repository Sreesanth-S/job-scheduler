# Roadmap: AI

**Your role:** you build the part that decides, and the experiments that show whether it works. You own `packages/scheduler_core`, `simulation`, `ml`, `docs/experiments.md` and `docs/dataset.md`.

**Your goal:** answer the project's question. Does an ML model schedule better than a simple median rule, and when?

The official dates are in the [README](../../README.md#roadmap).

```mermaid
gantt
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    section Foundation
    Choose the dataset            :a1, 2026-12-28, 2026-12-31
    Scheduler core and FIFO       :a2, 2026-12-31, 2027-01-07
    Checkpoint                    :milestone, crit, 2027-01-10, 0d
    section First results
    Simulator                     :b1, 2027-01-07, 2027-01-14
    Round Robin                   :b2, 2027-01-14, 2027-01-16
    Median and true-runtime       :b3, 2027-01-16, 2027-01-20
    section Machine learning
    Runtime prediction            :c1, 2027-01-20, 2027-01-26
    ML-driven scheduling          :c2, 2027-01-26, 2027-01-31
    Core complete                 :milestone, crit, 2027-01-31, 0d
    section Results
    Tuning and final runs         :d1, 2027-02-01, 2027-02-08
    Feature freeze                :milestone, crit, 2027-02-08, 0d
    Report and rehearsal          :d2, 2027-02-08, 2027-02-15
```

## Steps

| By | Do | Finished when |
|---|---|---|
| Dec 31 | Work through the checklist in [dataset.md](../dataset.md) and confirm the dataset | Decision 2 is recorded |
| Jan 2 | Agree the job, node and placement types with Backend (`add-fifo-scheduling` 1.1) | Both approve them in a pull request |
| Jan 7 | Finish FIFO, placement and the random-queue test (1.2 to 1.5) | Coverage is at least 90%, and Backend can use the package |
| Jan 7 | Write the `add-simulator` proposal | Approved |
| Jan 10 | Help with the checkpoint (4.2). Write the programs behind `batch-report` and `model-training`. Keep them small; they are only for the demo | The checkpoint is met |
| Jan 14 | Build `add-simulator`, with warm-up and the result files | The same seed gives the same result twice |
| Jan 16 | `add-round-robin` | It runs in the simulator and the live scheduler |
| Jan 20 | `add-reference-strategies` | **First results:** four strategies compared on tuning data |
| Jan 26 | `add-runtime-prediction` | Its error is compared with the median rule, with no future data used |
| Jan 31 | `add-ml-driven-scheduling` | All five strategies run in the simulator |
| Feb 3 | Fix the loads, model and formula on tuning data | Settings are committed before any test run |
| Feb 8 | Run the 400 final runs once | `summary.csv` and `run.json` are committed |
| Feb 12 | Write the method and results sections | Reviewed by the team |

## Who depends on whom

| | What | When |
|---|---|---|
| You need | The Python workspace, from Backend (`add-job-submission` 1.2) | Dec 30 |
| You need | GitHub Actions, from Frontend, for the coverage check | Jan 5 |
| Backend needs | The core types, then FIFO | Jan 2, Jan 7 |
| Frontend needs | A sample `summary.csv`, for the charts | Jan 20 |

You review Frontend's pull requests. Backend reviews yours.

## If you fall behind

1. Dataset late: use the synthetic fallback and carry on.
2. Prediction late: use one simple scikit-learn model with few features. Do not tune it further.
3. ML-driven not working by January 31: report FIFO, Round Robin, median and true-runtime, and the prediction error. That still answers most of the question.

Never cut the number of seeds, the split by time or the reference strategies. The result means little without them.
