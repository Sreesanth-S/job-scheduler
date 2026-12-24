# Architecture

This is our high-level design (HLD), and the contract between AI, backend and frontend. The detailed design of each feature is in the `design.md` of its OpenSpec change.

Change it only through an approved OpenSpec change.

## Components

```mermaid
flowchart TB
    user([User]) --> web["Web app<br/>React"]
    web -->|HTTP| api["API<br/>FastAPI"]
    api --> db[("PostgreSQL<br/>jobs and nodes")]
    sched["Scheduler service"] --> db
    sched --> core["Scheduler core<br/>which job, which node"]
    sched --> exec{{"Executor"}}
    exec --> local["Local executor<br/>pretend nodes"]
    exec -.-> k8s["Kubernetes executor<br/>real containers"]
    sched -.-> pred["Runtime predictor<br/>scikit-learn"]
    prom["Prometheus"] -.->|collects metrics| api
    prom -.->|collects metrics| sched

    sim["Simulator<br/>virtual clock"] -.-> core
    sim -.-> pred
    sim -.-> results[/"Result files"/]
```

Arrows point from the part that starts the call. Solid arrows come with the first two changes; dashed arrows come later. The API and the scheduler never call each other. They share only the database, so one can restart without the other.

| Component | Folder | Job |
|---|---|---|
| Web app | `apps/web` | Screens |
| API | `apps/api` | Validates requests; reads and writes jobs. Never schedules |
| Scheduler service | `services/scheduler` | Runs the loop, saves decisions, talks to the executor |
| Scheduler core | `packages/scheduler_core` | Pure decision logic for every strategy |
| Database models | `packages/db` | Tables and migrations shared by the API and scheduler |
| Simulator | `simulation` | Replays workloads quickly and records results |
| Predictor | `ml` | Trains the model and predicts runtime |
| Infrastructure | `infra` | Docker Compose, kind, Prometheus |

## Rules

1. The scheduler core imports no database, web or Kubernetes code. The live system and the simulator therefore run the same logic.
2. Every executor implements the same interface.
3. PostgreSQL holds the queue. We do not add Redis or Kafka.
4. Exactly one scheduler is active at a time.
5. Users choose an approved template. They never supply an image or command.
6. The predictor uses only facts known when the job is submitted.
7. Every user can see every job. `submitted_by` shows whose it is.
8. All times are stored and sent in UTC, in ISO 8601 format.

## How a job flows

```mermaid
sequenceDiagram
    actor User
    participant Web as Web app
    participant API
    participant DB as PostgreSQL
    participant Sched as Scheduler
    participant Node as Executor and node

    User->>Web: Submit job
    Web->>API: POST /jobs
    API->>API: Validate
    API->>DB: Save as QUEUED
    API-->>Web: 201 with job id

    loop Every second
        Sched->>Node: Any news?
        Node-->>Sched: Started, succeeded or failed
        Sched->>DB: Save new states
        Sched->>DB: Read queue and free capacity
        Sched->>Sched: Choose job and node
        Sched->>DB: Save as SCHEDULED, attempts + 1
        Sched->>Node: Start job
    end

    loop Every 3 seconds
        Web->>API: GET /jobs/{id}
        API->>DB: Read job
        API-->>Web: Current status
    end

    opt Worker is lost
        Sched->>Node: Notice that the node is not ready
        alt Attempts remain
            Sched->>DB: Back to QUEUED
        else No attempts remain
            Sched->>DB: FAILED, worker lost
        end
    end
```

The scheduler saves its decision before it starts the job. If it crashes in between, the job is recovered after a restart instead of being forgotten.

## Job states

```mermaid
stateDiagram-v2
    [*] --> QUEUED: submitted
    QUEUED --> SCHEDULED: node chosen
    SCHEDULED --> RUNNING: started
    RUNNING --> SUCCEEDED: finished
    SCHEDULED --> FAILED: cannot start
    RUNNING --> FAILED: ended with an error
    SCHEDULED --> QUEUED: worker lost
    RUNNING --> QUEUED: worker lost
    QUEUED --> CANCELLED: cancelled
    SCHEDULED --> CANCELLED: cancelled
    RUNNING --> CANCELLED: cancelled
    SUCCEEDED --> [*]
    FAILED --> [*]
    CANCELLED --> [*]
```

A job whose worker is lost goes to FAILED instead of QUEUED when no attempts remain. The table has the exact rules.

| From | To | When |
|---|---|---|
| (new) | QUEUED | The job is submitted |
| QUEUED | SCHEDULED | A node is chosen; `attempts` goes up by 1 |
| SCHEDULED | RUNNING | The job starts on the node |
| RUNNING | SUCCEEDED | The job finishes without error |
| SCHEDULED, RUNNING | FAILED | The job cannot start or ends with an error. Not retried |
| SCHEDULED, RUNNING | QUEUED | The worker is lost and `attempts` is below `max_attempts` |
| SCHEDULED, RUNNING | FAILED | The worker is lost and no attempts remain |
| QUEUED, SCHEDULED, RUNNING | CANCELLED | A user cancels |

SUCCEEDED, FAILED and CANCELLED are final. A job returned to the queue keeps its original `created_at`, so it keeps its place.

## Data

**Job**

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | |
| `name` | text | 1 to 100 characters |
| `template` | text | Must be on the approved list |
| `params` | JSON | Checked against the template |
| `submitted_by` | text or null | Username. Set by the API, never by the client. Null until `add-login` |
| `cpu_millicores` | integer | 100 to 4000. 1000 is one CPU core |
| `memory_mb` | integer | 64 to 4096 |
| `priority` | LOW, NORMAL, HIGH | Default NORMAL |
| `status` | see above | |
| `attempts`, `max_attempts` | integer | Start at 0; default maximum 3 |
| `predicted_runtime_s` | number or null | Null until prediction exists |
| `node` | text or null | Name of the latest node |
| `failure_reason` | text or null | Shown to the user |
| `created_at`, `started_at`, `finished_at` | time or null | |

**Node:** `name`, `position` (its place in the configured order), `cpu_millicores`, `memory_mb`, `status` (READY or NOT_READY). Used capacity is calculated from SCHEDULED and RUNNING jobs, not stored.

## API

All paths start with `/api/v1`.

| Method and path | Purpose | Added by |
|---|---|---|
| `GET /templates` | Approved templates and their parameters | `add-job-submission` |
| `POST /jobs` | Submit a job | `add-job-submission` |
| `GET /jobs` | List jobs, newest first | `add-job-submission` |
| `GET /jobs/{id}` | One job | `add-job-submission` |
| `GET /nodes` | Nodes with capacity and usage | `add-fifo-scheduling` |
| `POST /jobs/{id}/cancel` | Cancel a job | `add-job-cancellation` |
| `POST /auth/login` | Log in | `add-login` |
| `GET /experiments`, `GET /experiments/{id}` | Benchmark results | `add-results-page` |

The exact contract is `apps/api/openapi.json`. The table above is only a summary; if they disagree, the contract wins.

- The contract starts as a hand-reviewed draft. Once the API exists, the file is generated from the code, and GitHub Actions fails if the two differ.
- The web app generates its types from this file.
- A change that adds or alters an endpoint shows the new request and response in its `design.md`, then updates the contract when it is built.
- Lists return `{"items": [...], "total": 120}`. `GET /jobs` also accepts `limit` (default 50, maximum 200) and `offset`.

**Errors**

| Status | When | Shape of `detail` |
|---|---|---|
| 404 | Nothing has this id | Text, such as `"Job not found"` |
| 422 | A value is invalid, including an id that is not a UUID | A list with one entry per problem |

Each 422 entry has `loc`, `msg` and `type`. `loc` says where the problem is, such as `["body", "memory_mb"]` or `["body", "params", "rows"]`, so the form can place the message beside the right field.

## Scheduling strategies

| Strategy | Which job next | Which node |
|---|---|---|
| FIFO | Oldest | First that fits, in configured order |
| Round Robin | Oldest | Next in rotation that fits |
| ML-driven | Shortest predicted runtime, with waiting jobs gaining rank over time | Tightest fit |
| Median-driven | As above, using the median runtime of similar past jobs | Tightest fit |
| True runtime | As above, using the real runtime | Tightest fit |

The last two are references for the experiments. They show what the ML model adds over a simple rule, and how much better perfect predictions could do. See `docs/experiments.md`.

Shared rules, so the comparison is fair:

- Higher priority always goes first. LOW jobs can therefore wait a long time while HIGH jobs keep arriving. This is a known limit.
- If the next job fits on no node, nothing behind it starts. Letting smaller jobs jump ahead (backfilling) would be a separate change for every strategy.
- Ties are broken by `created_at`, then `id`.

FIFO and Round Robin differ only in node choice, so expect their wait times to be close. The larger differences should come from job order.

## Deployment

Everything runs on one laptop. There is no cloud deployment.

```mermaid
flowchart LR
    browser([Browser]) --> web
    subgraph laptop["Laptop"]
        subgraph compose["Docker Compose: development and demo"]
            web["Web app"] --> api["API"]
            api --> db[("PostgreSQL")]
            sched["Scheduler service"] --> db
            prom["Prometheus"]
        end
        subgraph kind["kind cluster: demo only"]
            cp["Control plane"] --> w1["Worker 1"]
            cp --> w2["Worker 2"]
            cp --> w3["Worker 3"]
        end
        sched -->|Kubernetes API| cp
    end
```

- **Development** uses only Docker Compose, with the local executor. Nobody needs Kubernetes to work on the API or web app.
- **The demo** adds the kind cluster and switches the scheduler to the Kubernetes executor through a setting.
- **The simulator and model training** run from the command line and need neither.

Keeping the scheduler outside the cluster is our starting choice. Confirm it in the Kubernetes trial.

## Kubernetes notes

- Use kind with one control-plane node and three workers.
- The workers share one laptop, and each reports the whole laptop's capacity. Set node capacity in our configuration instead.
- Create each job on the node our scheduler chose, with `backoffLimit: 0`, so that Kubernetes does not retry behind our back.
- Kubernetes takes minutes to evict jobs from a lost node by default. Our scheduler watches node readiness and requeues the job itself.
- Before requeueing, delete the old Kubernetes job so it cannot run twice if the node returns.

## Quality targets

| Area | Target | Checked by |
|---|---|---|
| Speed | A job starts within 5 seconds when a node has room | Test in `add-fifo-scheduling` |
| Speed | Open pages show a change within 5 seconds | Web tests |
| Size | A few hundred queued jobs and a few thousand in total | Not built for more |
| Correctness | A node never holds more than its capacity | Test with 1,000 random queues |
| Correctness | Two schedulers never start the same job | Test in `add-fifo-scheduling` |
| Reliability | No job is lost when the scheduler restarts | Test in `add-fifo-scheduling` |
| Reliability | A job on a lost worker runs again, up to 3 attempts | `add-worker-failure-recovery`, and the live demo |
| Repeatability | The same workload, seed and strategy give the same result | Simulator test |
| Security | Users can run only approved templates | API test |
| Security | Services listen only on the laptop until login exists | Review |
| Security | No passwords or keys in Git | Commit checks and GitHub |

We do not promise high availability. If the laptop or the database stops, the system stops.

## Why we chose this

| Choice | Instead of | Why |
|---|---|---|
| Our own scheduler | The scheduler built into Kubernetes | Kubernetes places work by requested resources and does not use predicted runtime. Our project is about testing that idea. Kubernetes still runs the containers |
| Simulator for results | Measuring on the cluster | Hundreds of runs, exactly repeatable. Three workers sharing one laptop would disturb each other |
| PostgreSQL as the queue | Redis, RabbitMQ or Kafka | One system to run. Job state and queue can never disagree, and the size is small |
| Separate API and scheduler | One program | Each can restart alone, and there can be only one active scheduler |
| Checking every second | Reacting to events | Simple, easy to test and fast enough for the 5-second target |
| scikit-learn | TensorFlow | Suits small tables of job facts, trains quickly and is easier to explain |
| FastAPI | Django or Flask | Checks requests and generates the API contract for us. Same language as the ML code |
| React with TypeScript | Plain JavaScript | Types generated from the contract catch mistakes early |
| kind | A cloud cluster | Free, works offline and can be recreated in minutes |
