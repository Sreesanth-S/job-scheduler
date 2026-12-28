# Conventions

Where files go, what things are called, how we write code and how we manage packages. People and AI agents both follow this file. If a case is not covered, copy the nearest existing example. If there is none, ask, then add the answer here.

## Where files go

Create folders when a change needs them, not in advance.

```
apps/api/
  openapi.json          The API contract; generated, never edited by hand
                        once the API exists
  src/api/
    main.py             Creates the app
    settings.py         Reads environment variables
    routes/             One file per resource: jobs.py, nodes.py
    schemas/            Request and response models
    services/           Logic behind the routes
  tests/

apps/web/
  src/
    pages/              One component per screen
    features/jobs/      Components and hooks for one feature
    components/         Shared by two or more features
    api/                API calls, and schema.d.ts generated from the contract
    styles/             tokens.css and global styles

services/scheduler/
  src/scheduler/
    loop.py
    executors/          local.py, later kubernetes.py
  tests/

packages/scheduler_core/
  src/scheduler_core/
    models.py
    strategies/         fifo.py, round_robin.py, ml_driven.py
  tests/

packages/db/
  src/db/               Table models and session setup
  migrations/

simulation/
  src/simulation/
  configs/              One file per experiment
  results/              Final results used in the report

ml/
  src/ml/               Training and prediction code
  notebooks/            Exploration only
  data/                 Not in Git; a README says how to get it
  models/               Not in Git

infra/                  compose/, kind/, prometheus/
docs/                   Project documents
openspec/               Specs and changes
```

**Rules**

- Tests sit in the package's `tests/` folder and mirror `src/`. Web tests sit beside the file they test.
- Code moves to `components/` or `packages/` only when a second place needs it.
- Notebooks explore. Anything another part of the system uses moves into `ml/src/`.
- Avoid catch-all files such as `utils.py` or `helpers.ts`. Name a file after what it does.
- Root holds only project-wide files, such as `README.md`, `AGENTS.md` and `pyproject.toml`.

## File and folder names

| Kind | Style | Example |
|---|---|---|
| Python file or package | snake_case | `round_robin.py` |
| Python test | `test_` + file name | `test_round_robin.py` |
| React component | PascalCase | `JobTable.tsx` |
| Component styles and test | Same name | `JobTable.module.css`, `JobTable.test.tsx` |
| React hook | `use` + camelCase | `useJobs.ts` |
| Other TypeScript | camelCase | `formatDuration.ts` |
| Folder in `apps/web/src` | kebab-case | `job-detail/` |
| Document | kebab-case | `design-system.md` |
| Notebook | number + snake_case | `01_explore_runtimes.ipynb` |
| Experiment | what it compares, kebab-case | `fifo-vs-ml-heavy-load.yaml` |

Never use names such as `final`, `new`, `v2` or `copy`. Git keeps the history.

## Names in code

| Kind | Style | Example |
|---|---|---|
| Python function, variable | snake_case | `free_cpu_millicores` |
| Class or type, both languages | PascalCase | `NodeState` |
| Constant, both languages | UPPER_SNAKE_CASE | `MAX_ATTEMPTS` |
| TypeScript function, variable | camelCase | `submitJob` |
| Yes/no value | starts with is, has or can | `is_ready` |
| Number with a unit | ends with the unit | `memory_mb`, `predicted_runtime_s` |
| Database table | plural snake_case | `jobs` |
| Database column | singular snake_case | `created_at` |
| API path | plural, lower case | `/api/v1/jobs` |
| API field | snake_case, also in the web app | `max_attempts` |
| Environment variable | UPPER_SNAKE_CASE | `DATABASE_URL` |

Use the words in `docs/architecture.md`: job, node, template, strategy, attempt. One idea has one name everywhere.

## Writing code

**Both languages**

- A function does one job. If its name needs "and", split it.
- Comments explain why, not what. Delete commented-out code; Git remembers it.
- Never hide an error with an empty `except` or `catch`. Handle it, or let it reach a place that can.
- Error messages say what went wrong and what to do next.
- Never put passwords, addresses or limits directly in code. Use settings or a named constant.
- Delete code that nothing uses.

**Python**

- Add type hints to every function, including its return type.
- Read environment variables only in the package's `settings.py`.
- Use `logging`, not `print`. Include the job id when there is one. Never log passwords or tokens.
- Catch specific errors, not `Exception`. The one exception is the scheduler's main loop, which logs the error and carries on.
- Import from the package, such as `from scheduler_core.models import Job`. Never change `sys.path`.

**TypeScript**

- Do not use `any`. If a type is truly unknown, use `unknown` and check it.
- Use the types generated from the API contract. Do not write them again by hand.
- Call the API only from `src/api/`, never directly from a component.
- Do not leave `console.log` in merged code.

**Tests**

- Name a test after the behaviour, such as `test_job_waits_when_no_node_fits`.
- A test never depends on another test, the current time or the internet.
- Test what the code does, not how. A test should survive a rewrite that keeps the behaviour.
- Replace only what is slow or outside our control, such as Kubernetes or the clock. Use the real database.

**When to write the test first**

The steps are in `AGENTS.md`, including which work needs the failing test in its own commit.

| Work | Test first? |
|---|---|
| Scheduler core, simulator, measures and formulas | Always |
| API endpoints, state changes, retries and recovery | Always |
| Bug fixes | Always |
| Web behaviour, such as form errors, updates and empty states | Yes |
| ML code that prepares data or makes predictions | Yes: no future data, correct shapes, same seed gives same result |
| Model accuracy | No. Measure it, as described in `docs/experiments.md` |
| Notebooks, the Kubernetes trial, styling and layout | No |
| Docker, GitHub Actions and other setup | No. Run it and check that it works |

`packages/scheduler_core` needs at least 90% test coverage. Elsewhere coverage is reported, not enforced, because a high number does not prove the tests are good.

## Packages

**Python, with uv.** One workspace at the root, one `uv.lock`, one `.venv`.

| To | Run |
|---|---|
| Install everything, and create `.venv` | `uv sync --all-packages` |
| Run something | `uv run pytest` |
| Add a package | `uv add --package api fastapi` |
| Add a development tool | `uv add --dev pytest` |
| Remove a package | `uv remove --package api <name>` |

Never use `pip install` or a `requirements.txt`. You do not need to activate `.venv`, because `uv run` does it.

**Web, with npm.** Run these in `apps/web`.

| To | Run |
|---|---|
| Install exactly what is locked | `npm ci` |
| Add a package | `npm install <name>` |
| Add a development tool | `npm install --save-dev <name>` |
| Remove a package | `npm uninstall <name>` |

Never use yarn or pnpm.

**Both**

- Commit `uv.lock` and `package-lock.json` with the change that caused them. Never edit them by hand.
- If a lock file conflicts in a merge, take the version from `main` and run the add command again.
- Never commit `.venv` or `node_modules`.
- After pulling changes, install again if a lock file changed.
- Before adding a package, check that the standard library or an existing package cannot already do the job.

## OpenSpec names

- Change: verb first, kebab-case, such as `add-job-cancellation` or `fix-node-usage`.
- Capability: the lasting behaviour, not the work, such as `job-scheduling`.

## Git

| Kind | Style | Example |
|---|---|---|
| Feature branch | the OpenSpec change name | `add-fifo-scheduling` |
| Part of a large change | change name + area | `add-fifo-scheduling-web` |
| Small fix or chore | `fix-` or `chore-` + topic | `fix-typo-submit-form` |
| Commit | `type(area): what it does` | `feat(api): add job submission` |
| Release | version tag | `v0.2.0` |

- Types: `feat`, `fix`, `test`, `docs`, `refactor`, `chore`.
- Areas: `api`, `web`, `scheduler`, `core`, `db`, `sim`, `ml`, `infra`. Leave it out if several apply.
- A pull request title uses the same style as a commit. Squash when merging, so `main` has one clear commit per pull request.

## What enforces this

| Check | Before each commit | On GitHub |
|---|---|---|
| Secrets, `.env` files, large files, broken JSON or YAML | Yes | Yes |
| Python format, lint and names | Yes | Yes |
| Python and web types, web lint and format, all tests, API contract, OpenSpec | No | Yes |
| Folder structure, clear names, simple code | No | The reviewer |

`.pre-commit-config.yaml` holds the commit checks. Some of them fix the file for you: add the file again and commit again. Do not skip them with `--no-verify`.

If the same comment comes up in two reviews, add a rule here or automate it.
