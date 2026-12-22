# Job Scheduler with ML-Driven Scheduling

A final-year project. Users submit compute jobs, and the platform decides which job runs next and on which node. We compare FIFO, Round Robin and ML-driven scheduling on the same workloads.

**Status:** planning. There is no application code yet.

## Read these first

| Order | File | Why |
|---|---|---|
| 1 | [docs/brief.md](docs/brief.md) | What we are building, what we are not, and open decisions |
| 2 | [docs/architecture.md](docs/architecture.md) | Components, job states, data and API. The contract between all of us |
| 3 | [AGENTS.md](AGENTS.md) | Rules every AI agent, and every person, follows |
| 4 | [docs/conventions.md](docs/conventions.md) | Where files go and what things are called |
| 5 | [docs/ways-of-working.md](docs/ways-of-working.md) | Roles, weekly rhythm, reviews, bugs and releases |
| 6 | [docs/design-system.md](docs/design-system.md) | Colours, type and components for the web app |
| 7 | [docs/screens.md](docs/screens.md) | Layout of each page in the web app |
| 8 | [apps/api/openapi.json](apps/api/openapi.json) | The exact API contract, for Backend and Frontend |
| 9 | [docs/experiments.md](docs/experiments.md) | How strategies are compared, and the workload and result files |
| 10 | `openspec/changes/` | The features we are about to build |

## Who owns what

| Member | Owns | Start with |
|---|---|---|
| AI | `packages/scheduler_core`, `simulation`, `ml`, `docs/experiments.md` | Choose the dataset (open decision 2 in the brief), then group 1 of `add-fifo-scheduling` |
| Backend and DevOps | `apps/api`, `services/scheduler`, `packages/db`, `infra` | Groups 1 and 2 of `add-job-submission` |
| Frontend | `apps/web`, `docs/design-system.md`, `docs/screens.md`, browser tests, GitHub Actions | Group 3 of `add-job-submission`, using mock data that matches the API |
| Team lead | Scope, proposal approval, project guide, report, demo | Get the brief approved, then review both changes |

## Do this now

| Step | Who | What | Finished when |
|---|---|---|---|
| 1 | Team lead | Run `openspec init --scope project` once, commit the files it adds, and push this folder to GitHub | Everyone can clone it |
| 2 | Team lead | Get the project guide's approval for `docs/brief.md` | Open decision 1 is recorded as decided |
| 3 | Everyone | Do the one-time setup below and read files 1 to 5 above. Frontend also reads files 6 to 8, Backend reads file 8, and AI reads file 9 | You can explain the job states and your own area |
| 4 | Everyone | Read `add-job-submission` and raise questions; the team lead then approves it | Approval is written on GitHub |
| 5 | Backend and DevOps | Review the contract with Frontend first (task 2.1), then do groups 1 and 2 of its `tasks.md` | Its checks pass |
| 5 | Frontend | Start tasks 3.1 and 3.3 now. Do the rest of group 3 from the contract once task 2.1 is approved | Its checks pass |
| 5 | AI | Choose the dataset (open decision 2) and read the design of `add-fifo-scheduling` | The choice and its usable fields are in the brief |
| 6 | Backend and DevOps, Frontend | Group 4: join the parts, then merge and archive the change | A submitted job appears in the list |
| 7 | Everyone | Review and approve `add-fifo-scheduling`, then build it | The January 10 checkpoint is met |

Steps 3 and 4 do not need to wait for step 2. The three rows marked 5 happen at the same time. Update this table when a step is finished.

## One-time setup

1. Install Git, Node.js 20.19 or newer, Python 3.12, uv and Docker Desktop.
2. Install the OpenSpec version these files were checked with:
   `npm install -g @fission-ai/openspec@2.4.2`
3. Clone this repository, open it in your editor, and check that your AI tool offers `/openspec-propose`. The team lead has already run `openspec init`, so it normally does.
4. Only if the command is missing, run `openspec init --scope project`, pick your AI tool and restart your editor. Commit any new files it adds.
5. Run `openspec validate --all --strict`. Everything should pass.
6. Turn on the commit checks. The first commit afterwards is slow, because it downloads them:
   `uv tool install pre-commit`
   `pre-commit install`
7. Test them: create a file named `.env`, run `git add -f .env`, then `git commit -m "test"`. The commit should be blocked. Then run `git reset .env` and delete the file.

How to install and add packages is in [docs/conventions.md](docs/conventions.md#packages).

Do not edit the files in `.agents/skills/`. OpenSpec overwrites them. Team rules belong in `AGENTS.md`.

If your tool does not read `AGENTS.md` by itself, tell it to read that file at the start of each session. For Claude Code, add a `CLAUDE.md` file containing the single line `@AGENTS.md`.

## How we build a feature

1. **Propose.** Ask your agent to create an OpenSpec change. It writes the proposal, specs, design and tasks.
2. **Review.** Open a pull request with only those files. The team lead approves it. No code before this.
3. **Apply.** Implement the tasks on a branch named after the change, writing each test before its code. The steps are in `AGENTS.md`.
4. **Check.** Tests pass, AI reviews the branch, then a teammate reviews and approves it.
5. **Archive.** After merging, archive the change so `openspec/specs/` describes what the system really does.

Steps 1, 3 and 5 are commands in your AI tool: `/openspec-propose`, `/openspec-apply-change` and `/openspec-archive-change`. Some tools and older guides spell them differently, such as `/opsx:propose`.

**Skip OpenSpec for** typos, small styling fixes and ML notebook experiments. Use it for anything that changes behaviour or that two people depend on.

## Roadmap

| By | Change | Owner |
|---|---|---|
| Dec 31 | `add-job-submission` | Backend, Frontend |
| Jan 8 | Kubernetes trial (see below) | Backend |
| **Jan 10** | `add-fifo-scheduling`. **Checkpoint: a job goes from submission to completion** | Everyone |
| Jan 20 | `add-simulator` | AI |
| Jan 20 | `add-round-robin` | AI |
| Jan 20 | `add-runtime-prediction` | AI |
| Jan 20 | `add-job-cancellation` | Backend, Frontend |
| Jan 31 | `add-ml-driven-scheduling`, including the two reference strategies | AI |
| Jan 31 | `add-kubernetes-execution` | Backend |
| Jan 31 | `add-login`. **Core complete** | Decided by Jan 10, Frontend |
| Feb 8 | `add-worker-failure-recovery` | Backend |
| Feb 8 | `add-metrics` | Backend |
| Feb 8 | `add-results-page`. **Feature freeze** | Frontend, AI |
| Feb 15 | Fixes, report and demo rehearsal | Everyone |

**Kubernetes trial:** spend at most one day. Start a kind cluster with three workers, run one job on a chosen node, then stop that node and see what happens. The code is thrown away. The findings go into the design of `add-kubernetes-execution`.

**To settle in later changes:**

- `add-runtime-prediction` defines the predictor's inputs and output, when it runs, and what happens when there is no trained model.
- `add-kubernetes-execution` adds the real programs and container images behind the job templates.

If the January 10 checkpoint is missed, reduce Kubernetes to a minimal demo and protect the simulator and benchmarks.

Only the first two changes are written. Write each later one shortly before it is needed, when we know more.
