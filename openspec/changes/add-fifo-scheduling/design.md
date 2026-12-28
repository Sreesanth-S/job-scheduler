# Design

## Context

`add-job-submission` stores jobs as QUEUED. The same decision logic must later run in the live system and in a simulator with a virtual clock, so it cannot depend on either.

## Goals / Non-Goals

**Goals:**
- A new strategy can be added without touching the loop or the executors
- The same inputs always produce the same decisions

**Non-Goals:**
- High throughput. A few hundred queued jobs is enough
- Realistic resource use. The local executor only waits for a set time

## Decisions

**The scheduler core is a function of its inputs.** It receives the queue, the nodes and the current time, and returns placements. It reads no clock and saves nothing.

```python
class Strategy(Protocol):
    def decide(
        self, queue: Sequence[QueuedJob], nodes: Sequence[NodeState], now: datetime
    ) -> list[Placement]: ...
```

**Executors share one small interface.** Kubernetes will implement it later.

```python
class Executor(Protocol):
    def start(self, job: JobToRun, node_name: str) -> None: ...
    def poll(self) -> list[JobEvent]: ...  # started, succeeded or failed
```

**The loop runs every second:**
1. Read events from the executor and save the new job states.
2. Load queued jobs and calculate free capacity.
3. Ask the strategy for placements.
4. For each placement, save the job as SCHEDULED and add 1 to `attempts`, then call `start`.

Saving before starting means that a crash in between leaves a SCHEDULED job, which restart recovery handles. The reverse order could leave a running job that nobody knows about. Alternative considered: react to each new job through database notifications. It is faster, but a one-second loop is simpler and meets the 5-second requirement.

**Each state change checks the current state**, for example `UPDATE ... WHERE id = :id AND status = 'QUEUED'`. This stays safe when users can cancel jobs at the same moment.

**A PostgreSQL advisory lock allows one active scheduler.** The scheduler holds it on a dedicated connection and stops assigning jobs if that connection is lost. The lock is released automatically if the scheduler crashes. Alternative considered: a status row with a timeout, which needs more code to be correct.

**Nodes come from configuration.** At startup the scheduler copies them into the `nodes` table so that the API can read them. The default is three READY nodes named `node-1` to `node-3`, each with 4000 millicores and 8192 MB.

**`jobs.node` is plain text, not a foreign key.** Nodes are reloaded from configuration at every start, so removing a node must not break the history of old jobs.

**A job that returns to the queue loses its `started_at` but keeps `node`.** `started_at` then always belongs to the latest attempt, and `node` stays the latest node, as the architecture says. Wait time therefore runs from the first submission to the last start. We keep no record of earlier attempts. If the demo needs one, `add-worker-failure-recovery` can add a `job_attempts` table.

**`GET /nodes` returns capacity and usage together.** The web app then needs one request. It has no paging, because there are only a few nodes.

```json
{
  "items": [
    {
      "name": "node-1",
      "status": "READY",
      "cpu_millicores": 4000,
      "memory_mb": 8192,
      "used_cpu_millicores": 2500,
      "used_memory_mb": 1536
    }
  ],
  "total": 1
}
```

**Templates gain a pretend runtime for the local executor.** `quick-test` takes 5 seconds, `batch-report` 20, `model-training` 60, and `always-fails` fails after 5. Runtimes that depend on parameters come with the simulator and prediction changes.

No change to `docs/architecture.md` is needed.

## Risks / Trade-offs

- [One large job blocks smaller jobs that would fit] → Intended. The same rule applies to every strategy, so the comparison is fair
- [LOW jobs may wait a long time] → Known limit, recorded in the architecture
- [Restart recovery is right for local nodes but wrong for Kubernetes, where jobs keep running] → The spec limits it to local nodes. `add-kubernetes-execution` must define its own recovery
