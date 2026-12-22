# Proposal

## Why

Submitted jobs currently wait forever. This change makes a job go from submission to completion, which is our January 10 checkpoint, and creates the scheduler core that every later strategy and the simulator will use.

## What Changes

- Add a scheduler that picks the next job by priority, then age, and places it on the first node with room
- Add a local executor that pretends to run jobs on configured nodes
- Move jobs through SCHEDULED, RUNNING, SUCCEEDED and FAILED
- Recover unfinished jobs after a scheduler restart
- Show nodes and their usage, and show each job's progress

Not included: Round Robin and ML-driven scheduling, the simulator, Kubernetes, cancellation, and detecting a failed node while the scheduler is running.

Depends on `add-job-submission`.

## Capabilities

### New Capabilities

- `job-scheduling`: choosing jobs and nodes, running jobs, recording outcomes, and recovering after a restart
- `node-inventory`: the nodes available, their capacity and their current usage

### Modified Capabilities

None. Viewing jobs already returns the status and node fields; this change fills them in.

## Impact

- New: `packages/scheduler_core`, `services/scheduler`
- New API: `GET /nodes`
- New table: `nodes`
- Web app: new nodes page, more detail on the job page
