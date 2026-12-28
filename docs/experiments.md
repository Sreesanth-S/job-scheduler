# Experiments

How we compare scheduling strategies, decided before we have results. Read this before any simulation or ML work.

## Questions

1. Does ML-driven scheduling reduce waiting compared with FIFO and Round Robin?
2. How much of that comes from the ML model, rather than from simply running shorter jobs first?
3. How close does it get to perfect predictions?
4. When does it make things worse, for example for long jobs or at certain loads?

**Main measure:** mean wait time. We chose it in advance so that we cannot pick whichever measure looks best.

## Strategies

| Name | Runtime used to order jobs | Purpose |
|---|---|---|
| `fifo` | None | Baseline |
| `round-robin` | None | Baseline |
| `median-driven` | Median of past jobs in the same group | Shows what a simple rule achieves |
| `ml-driven` | Model prediction | Our method |
| `true-runtime` | The real runtime | Best case. Impossible in real use |

The last three share the same ordering formula, waiting-time adjustment and node choice. Only the runtime differs, so:

- `median-driven` against `fifo` shows the value of the method.
- `ml-driven` against `median-driven` shows the value of the model.
- `true-runtime` against `ml-driven` shows how much better predictions could help.

If a job's group is new, `median-driven` uses the median of all past jobs.

## Setup

| Item | Value |
|---|---|
| Nodes | 3, each with 4000 millicores and 8192 MB |
| Jobs per run | 1,000 |
| Job types | `balanced`, and `long-tail` with a few very long jobs |
| Load | 40%, 55%, 70% and 90% (see below) |
| Warm-up | The first 10% of jobs run but are not measured (see below) |
| Priority | All NORMAL, so that priority does not hide the effect of the strategy |
| Seeds | At least 10 for each combination |

That is 5 strategies x 2 job types x 4 loads x 10 seeds = 400 runs.

**Load** is the work requested divided by what the nodes could do during the arrival period. Work it out for CPU and for memory, and use the larger. The seed chooses the jobs and their random arrival times, which are then scaled to reach the load.

**Expect the cluster to be full well below 100%.** A job that does not fit blocks those behind it, so some capacity stays unused. In a rough trial with made-up jobs, the limit was about 70 to 75%. Check the four loads on tuning data, so that they cover quiet, busy, nearly full and overloaded. Fix them before the final runs.

**Report overload separately.** Above the point where the cluster is full, the queue keeps growing, so wait time depends on how long the run is. Never average the 90% runs with the others. Report them in their own table, and say that they show behaviour under overload for a run of this length.

**Leave out the warm-up.** The cluster starts empty, so the first jobs wait less than usual. Every job still runs, but wait time, turnaround and slowdown use only jobs after the first 10% by submission. Every strategy leaves out the same jobs. Check on tuning data that 10% is enough.

**Check the run length.** On tuning data, compare runs of 1,000 and 5,000 jobs at 70% load. If the strategies rank differently, use the longer run.

The reasons for these three rules are in paper 6 of [literature.md](literature.md).

## Data

Split by submission time, never at random. A random split lets the model learn from the future.

| Part | Share | Used for |
|---|---|---|
| Training | Oldest 70% | Training models and calculating medians |
| Tuning | Next 15% | Model settings, the waiting-time formula and the loads |
| Test | Newest 15% | Final runs only |

- Scale CPU and memory to our job limits by one documented rule. Report how many jobs were removed and why.
- Record the dataset's source, version and licence in [dataset.md](dataset.md).

## Measures

| Measure | Formula |
|---|---|
| Wait time | `started_at - created_at`. Report the mean and p95 |
| Turnaround | `finished_at - created_at`. Report the mean |
| Slowdown | `max(1, turnaround / max(runtime, 10 s))`. Report the mean. Shows whether short jobs wait unreasonably long |
| Makespan | Last `finished_at` minus first `created_at` |
| Throughput | Completed jobs / makespan |
| CPU or memory utilization | Sum of (requested amount x runtime) / (total capacity x makespan) |
| Decision time | Real time for one strategy decision. Measure it separately, because it depends on the laptop |
| Prediction error | Mean and median absolute error, and the share of predictions within half to double the true runtime |

**Do not expect much change in utilization, throughput or makespan.** The same jobs do the same work, so reordering mostly changes who waits. The rough trial showed this too. The review deck promises utilization gains, so explain this to the project guide early.

## Comparing results

1. All strategies run on exactly the same workloads.
2. Compare them seed by seed, then report the average difference with a 95% confidence interval.
3. If the interval includes zero, say that we found no clear difference.
4. Report every combination, including those where ML loses.
5. Do not change the model, formula or workloads after seeing test results. If a bug forces a rerun, rerun everything and say so.

## File formats

These are the contract between the simulator, the ML code and the result charts. Change them only through an OpenSpec change.

**Workload:** CSV, one row per job, sorted by `submit_time_s`, then `job_id`.

| Column | Meaning |
|---|---|
| `job_id` | Unique text |
| `submit_time_s` | Seconds from the start of the workload |
| `cpu_millicores`, `memory_mb` | Requested amounts |
| `priority` | LOW, NORMAL or HIGH |
| `group` | Similar jobs, such as the same template or job name |
| `feature_*` | Other facts known at submission, for the model |
| `true_runtime_s` | Real runtime. Only the simulator and `true-runtime` may read it |

**Experiment settings:** YAML in `simulation/configs/`.

```yaml
name: main-comparison
strategies: [fifo, round-robin, median-driven, ml-driven, true-runtime]
nodes: { count: 3, cpu_millicores: 4000, memory_mb: 8192 }
workload:
  jobs: 1000
  warmup_fraction: 0.10
  job_types: [balanced, long-tail]
  loads: [0.40, 0.55, 0.70, 0.90]
seeds: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
```

**Results:** one folder per experiment, `simulation/results/<name>/`.

- `summary.csv` has one row per run: `strategy`, `job_type`, `load`, `seed`, `jobs_completed`, `mean_wait_s`, `p95_wait_s`, `mean_turnaround_s`, `mean_slowdown`, `makespan_s`, `throughput_jobs_per_hour`, `cpu_utilization`, `memory_utilization`. Utilization is between 0 and 1.
- `run.json` records the date, Git commit, settings, model version and dataset version.

Commit the results used in the report. Keep larger per-job files out of Git.

## Charts

Made with Matplotlib from `summary.csv`. Use the strategy colours in `docs/design-system.md`. `add-result-charts` must add a fifth colour for `median-driven`. Show confidence intervals on every comparison chart.
