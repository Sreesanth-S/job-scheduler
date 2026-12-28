# Spec Delta

## Purpose

Decides which queued job runs next and on which node, runs it, and records what happened to it.

## ADDED Requirements

### Requirement: Order queued jobs
The system SHALL consider queued jobs by priority, highest first, and then by submission time, oldest first.

#### Scenario: Same priority
- **WHEN** two NORMAL jobs are queued and there is room for one
- **THEN** the job submitted first is scheduled

#### Scenario: Different priority
- **WHEN** a NORMAL job is queued, a HIGH job is submitted later, and there is room for one
- **THEN** the HIGH job is scheduled

### Requirement: Keep the queue order when a job does not fit
The system MUST NOT start a job ahead of an earlier job in the queue order that is waiting for room.

#### Scenario: Next job is too large for the free capacity
- **WHEN** the next job fits on no node now, and a smaller job behind it would fit
- **THEN** both jobs stay QUEUED

#### Scenario: Room becomes available
- **WHEN** a running job finishes and the next job now fits
- **THEN** the next job is scheduled before the jobs behind it

### Requirement: Place a job on the first node that fits
The system SHALL place a job on the first READY node, in configured order, with enough free CPU and enough free memory.

#### Scenario: First node has room
- **WHEN** every node has room for the job
- **THEN** the job is placed on the first configured node

#### Scenario: First node lacks one resource
- **WHEN** the first node has enough CPU but not enough memory, and the second node has enough of both
- **THEN** the job is placed on the second node

### Requirement: Stay within node capacity
The system MUST NOT let the total CPU or memory requested by SCHEDULED and RUNNING jobs on a node exceed that node's capacity.

#### Scenario: Many jobs at once
- **WHEN** more jobs are queued than the nodes can hold together
- **THEN** only jobs that fit are scheduled, and the rest stay QUEUED

### Requirement: Start jobs promptly
The system SHALL start the next job within 5 seconds when a node has room for it.

#### Scenario: Idle system
- **WHEN** a job is submitted and all nodes are idle
- **THEN** the job is RUNNING within 5 seconds, with its node and start time recorded

### Requirement: Record how a job ends
The system SHALL record the final status and finish time of every job that runs, and release its capacity.

#### Scenario: Job succeeds
- **WHEN** a running job finishes without error
- **THEN** its status is SUCCEEDED, its finish time is recorded, and its CPU and memory are free for other jobs

#### Scenario: Job fails
- **WHEN** a running job ends with an error
- **THEN** its status is FAILED, its finish time and failure reason are recorded, its capacity is released, and it is not retried

### Requirement: Recover after a restart
The system SHALL settle every job that was SCHEDULED or RUNNING on a local node when the scheduler stopped.

#### Scenario: Attempts remain
- **WHEN** the scheduler restarts and an interrupted job has used fewer than its maximum attempts
- **THEN** the job returns to QUEUED with no start time, keeps its original submission time, and runs again

#### Scenario: No attempts remain
- **WHEN** the scheduler restarts and an interrupted job has used all its attempts
- **THEN** the job is FAILED with a reason saying that its worker was lost

### Requirement: Allow only one active scheduler
The system MUST ensure that only one scheduler assigns jobs at a time.

#### Scenario: Second scheduler starts
- **WHEN** a second scheduler starts while the first is active
- **THEN** the second assigns no jobs, and every job is started by one scheduler only

### Requirement: Refuse unusable node settings
The system MUST refuse to start scheduling when no configured node could hold the largest job that users may submit.

#### Scenario: Nodes are too small
- **WHEN** the scheduler starts and every node is smaller than the maximum job size
- **THEN** it stops with a message that gives the maximum job size and the configured node sizes

### Requirement: Show job progress in the web app
The web app SHALL show each job's current status, node, times and failure reason without a page reload.

#### Scenario: Job finishes while being viewed
- **WHEN** a user has a job's page open and the job succeeds
- **THEN** within 5 seconds the page shows Succeeded, the node and the finish time

#### Scenario: Job fails
- **WHEN** a user opens the page of a failed job
- **THEN** the page shows the failure reason
