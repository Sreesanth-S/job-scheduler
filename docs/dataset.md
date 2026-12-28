# Dataset

The dataset for our simulator experiments and runtime model.

**Status:** proposed on December 28. The AI owner confirms or changes it by December 31 (open decision 2 in [brief.md](brief.md)). We have read the published descriptions, but have not downloaded any data yet.

## Recommendation

Use **Alibaba cluster-trace-gpu-v2020**. It is the only one of the three that we confirmed has a submit time, a user, a tag for similar jobs, and memory in real units, in files small enough for a laptop.

| | Alibaba gpu-v2020 | Alibaba v2018 | Google 2019 |
|---|---|---|---|
| Submit time | Yes, per job | No, only a start time | Not checked |
| User | Yes | No | No information about end users |
| Similar jobs | Yes, `group` | No field for it | Not checked |
| CPU request | Yes, 100 is one core | Yes, 100 is one core | Yes, units not checked |
| Memory request | Yes, in GB | Only scaled to 0-100 | Yes, units not checked |
| Size | About 150 MB for the three tables we need | About 125 MB for the batch task table | About 2.4 TiB, through BigQuery only |
| Source | [Description](https://github.com/alibaba/clusterdata/tree/master/cluster-trace-gpu-v2020) | [Description](https://github.com/alibaba/clusterdata/blob/master/cluster-trace-v2018/trace_2018.md) | [Description](https://github.com/google/cluster-data/blob/master/ClusterData2019.md) |

**The main drawback:** these are machine learning jobs, and many use GPUs. We ignore the GPU request when placing jobs, so our results describe scheduling jobs with these runtimes and CPU and memory requests, not GPU scheduling. Say this in the report.

## Source and terms

| Item | Value |
|---|---|
| Publisher | Alibaba Group, collected in July and August 2020 |
| Tables we need | `pai_job_table` (60 MB), `pai_task_table` (34 MB), `pai_group_tag_table` (53 MB), compressed |
| Download | Links and checksums are in the description above. Check the checksums after downloading |
| Terms | The [project page](https://github.com/alibaba/clusterdata) allows research and study use. Do not commit the data |
| Cite | Weng et al., NSDI 2022. See [literature.md](literature.md) |

Put the files in `ml/data/`, which stays out of Git. Its README says how to get them.

## How the fields map to our workload file

The columns on the left are defined in [experiments.md](experiments.md).

| Our column | From | Rule |
|---|---|---|
| `job_id` | `job_name` | As it is |
| `submit_time_s` | `pai_job_table.start_time` | This is the submission time, despite its name. The simulator sets new arrival times to reach each load, but the split by time uses this one |
| `true_runtime_s` | `pai_job_table.end_time` minus the earliest `pai_task_table.start_time` | Using the job's own `start_time` would wrongly include its waiting time |
| `cpu_millicores` | `plan_cpu` x 10, then scaled | 100 means one core |
| `memory_mb` | `plan_mem` x 1024, then scaled | In GB |
| `priority` | - | Always NORMAL |
| `group` | `pai_group_tag_table.group` | Jobs with similar scripts, parameters and data |

## Which jobs we keep

1. Status is `Terminated`, the only successful status.
2. One task with one instance, because our jobs run on one node.
3. Runtime, CPU and memory are present and above zero.
4. After scaling, the job is within our limits: 100 to 4,000 millicores and 64 to 4,096 MB.

Record how many jobs each rule removes. If rule 2 or 4 removes most of them, stop and discuss it before going on.

**Scaling:** divide all CPU requests by one fixed number and all memory requests by another. Choose each number on training data so that about 95% of jobs fit our limits. Write both numbers here.

| Scaling number | Value |
|---|---|
| CPU | To be decided |
| Memory | To be decided |

## What the model may see

| Allowed: known at submission | Never: known only later |
|---|---|
| User, group, task name | End time, status and real runtime of this job |
| Requested CPU, memory and GPU | Anything in `pai_sensor_table`, which is measured while running |
| Hour and weekday of submission | The machine and GPU type it was given |
| Runtimes of earlier jobs that **finished before** this one was submitted | Runtimes of earlier jobs that were still running |

The last row is the easiest to get wrong. Write a test for it.

## Before confirming the choice

- [ ] Download the three tables and check the checksums
- [ ] Count the jobs left after each rule. We need well over 1,000 in the test part
- [ ] Check that groups repeat often enough for a median to mean something
- [ ] Plot the runtimes, and check that both `balanced` and `long-tail` can be sampled
- [ ] Fill in the scaling numbers

## Fallback

If the trace is not usable by December 31, start with a synthetic workload so that the simulator is not blocked. Document how runtimes, sizes and groups are generated, use a fixed seed, and say in the report that the data is synthetic. A model trained on data we generated mostly learns our own rules, so its accuracy proves little.
