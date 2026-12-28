# Job Scheduler with ML-Driven Scheduling

A final-year project. Users submit compute jobs, and the platform decides which job runs next and on which node. We ask whether an ML runtime model schedules jobs better than a simple median rule, and compare both with FIFO and Round Robin on the same workloads.

**Status:** planning. There is no application code yet. Next milestone: the first slice, on January 2.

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
| 10 | [docs/dataset.md](docs/dataset.md) | Which dataset we use, and how its fields map to ours |
| 11 | [docs/literature.md](docs/literature.md) | Papers for the report, and what they mean for us |
| 12 | `openspec/changes/` | The features we are about to build |

## Who owns what

| Role | GitHub username | Owns | Roadmap |
|---|---|---|---|
| AI | To be added | `packages/scheduler_core`, `simulation`, `ml`, `docs/experiments.md`, `docs/dataset.md` | [ai.md](docs/roadmap/ai.md) |
| Backend and DevOps | To be added | `apps/api`, `services/scheduler`, `packages/db`, `infra` | [backend-devops.md](docs/roadmap/backend-devops.md) |
| Frontend | To be added | `apps/web`, `docs/design-system.md`, `docs/screens.md`, browser tests, GitHub Actions, result charts | [frontend.md](docs/roadmap/frontend.md) |
| Team lead | `Sreesanth-S` | Scope, proposal approval, project guide, `docs/literature.md`, report, demo | The table below |

## Do this now

| By | Who | What | Finished when |
|---|---|---|---|
| Done | Team lead | Run `openspec init --scope project` and push to GitHub | - |
| Dec 29 | Team lead | Make sure the repository is public, protect `main` so that changes need a pull request, add usernames to the table above and to `.github/CODEOWNERS`, then share the link | Everyone can clone it and open a pull request |
| Dec 29 | Everyone | Do the one-time setup below. Read files 1 to 5 above and your own roadmap. Frontend also reads files 6 to 8, Backend reads file 8, and AI reads files 9 and 10 | You can explain the job states and your own area |
| Dec 29 | Everyone | Read `add-job-submission` and raise questions; the team lead approves it the same day | Approval is written on GitHub |
| Dec 30 | Team lead | Ask the project guide to approve the scope in `docs/brief.md`, including what became optional | Decision 1 is recorded |
| Dec 30 | Backend and DevOps, Frontend | Repository setup, the web app shell and the contract review (tasks 1.1 to 1.3, 2.1 and 3.1) | Their checks pass |
| Dec 30 | Everyone | Review `add-fifo-scheduling`; the team lead approves it, so that AI can start the scheduler core | Approval is written on GitHub |
| Dec 31 | AI | Choose the dataset (decision 2) | The choice is in `docs/dataset.md` |
| **Jan 2** | Backend and DevOps, Frontend | **First slice:** a `quick-test` job goes from the form to the database to the list | You can show it running |

Update this table when a step is finished.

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
   The output must show `block .env files` as Failed. On `main`, another check also blocks the commit, so a blocked commit alone does not prove that this one works.
8. Post "setup done" in the team group, with a screenshot of step 7.

The repository is public. Never commit passwords, keys, private documents or the dataset.

How to install and add packages is in [docs/conventions.md](docs/conventions.md#packages).

Do not edit the files in `.agents/skills/` or `.claude/skills/`. OpenSpec overwrites them. Team rules belong in `AGENTS.md`.

If your tool does not read `AGENTS.md` by itself, tell it to read that file at the start of each session. For Claude Code, `CLAUDE.md` already does this.

## How we build a feature

1. **Propose.** Ask your agent to create an OpenSpec change. It writes the proposal, specs, design and tasks.
2. **Review.** Open a pull request with only those files. The team lead approves it. No code before this.
3. **Apply.** Implement the tasks on a branch named after the change, writing each test before its code. The steps are in `AGENTS.md`.
4. **Check.** Tests pass, AI reviews the branch, then a teammate reviews and approves it.
5. **Archive.** After merging, archive the change so `openspec/specs/` describes what the system really does.

Steps 1, 3 and 5 are commands in your AI tool: `/openspec-propose`, `/openspec-apply-change` and `/openspec-archive-change`. Some tools and older guides spell them differently, such as `/opsx:propose`.

**Skip OpenSpec for** typos, small styling fixes and ML notebook experiments. Use it for anything that changes behaviour or that two people depend on.

## Roadmap

These are the official dates. The roadmaps for each person show the same work in more detail; if they disagree, this table wins.

| By | Change | Owner |
|---|---|---|
| Jan 2 | First slice of `add-job-submission` | Backend, Frontend |
| Jan 5 | `add-job-submission` complete | Backend, Frontend |
| **Jan 10** | `add-fifo-scheduling`. **Checkpoint: a job goes from submission to completion** | Everyone |
| Jan 12 | Kubernetes trial (see below) | Backend |
| Jan 14 | `add-simulator` | AI |
| Jan 16 | `add-round-robin` | AI |
| Jan 20 | `add-reference-strategies`: median-driven and true-runtime. **First results, before any ML model** | AI |
| Jan 20 | `add-job-cancellation` | Backend, Frontend |
| Jan 26 | `add-runtime-prediction` | AI |
| Jan 31 | `add-ml-driven-scheduling` | AI |
| Jan 31 | `add-kubernetes-execution`, minimal | Backend |
| Jan 31 | `add-result-charts`: charts made from the result CSV files. **Core complete** | Frontend, with AI |
| Feb 8 | `add-worker-failure-recovery` | Backend |
| Feb 8 | Final experiment runs. **Feature freeze** | AI |
| Feb 15 | Fixes, report and demo rehearsal | Everyone |

**Only if time remains, in this order:** `add-results-page` (Frontend), `add-metrics` (Backend), `add-login` (Backend, Frontend). Start none of them before the core is complete.

**Kubernetes trial:** spend at most one day. Start a kind cluster with three workers, run one job on a chosen node, then stop that node and see what happens. The code is thrown away. The findings go into the design of `add-kubernetes-execution`.

**To settle in later changes:**

- `add-reference-strategies` defines the ordering formula and waiting-time adjustment that `median-driven`, `true-runtime` and `ml-driven` share.
- `add-result-charts` draws the charts with Matplotlib. It decides which charts we make and what they look like.
- `add-runtime-prediction` defines the predictor's inputs and output, when it runs, and what happens when there is no trained model.
- `add-kubernetes-execution` adds the real programs and container images behind the job templates.

If the January 10 checkpoint is missed, fix it before any other platform work, and protect the simulator and benchmarks. If Kubernetes is not stable by January 31, show recovery with the local executor, and show Kubernetes only in the backup video.

Only the first two changes are written. Write each later one shortly before it is needed, when we know more.
