# Tasks

Work test first, as described in `AGENTS.md`. "Verify tests cover" means tests that were seen to fail before the code was written.

**Build order: first a thin slice, then the rest.** By January 2, a `quick-test` job should go from the form to the database to the job list. That needs tasks 1.1 to 1.3, 2.1 to 2.3 and 3.1 to 3.3, plus the simplest working version of 2.4, 2.5, 3.4, 3.5 and 4.1. Then finish validation, paging, error states and the remaining tasks. Tick a task only when its whole check passes.

## 1. Repository setup (Backend and DevOps)

- [ ] 1.1 Create the folders that groups 1 and 2 need and `.env.example`, and extend `.gitignore` if needed; verify a test `.env` file does not appear in `git status`
- [ ] 1.2 Set up the uv workspace with pytest, pytest-cov, mypy in strict mode and ruff, including ruff's rules for names (`N`), type hints (`ANN`) and `print` (`T20`); verify `uv sync --all-packages --locked` and `uv run pytest` work, `uv run ruff check .` rejects a function named `BadName`, `uv run mypy` rejects a wrong type, and `pre-commit run --all-files` passes on a branch
- [ ] 1.3 Add Docker Compose with PostgreSQL; verify the database accepts a connection

## 2. API (Backend and DevOps)

- [ ] 2.1 Review `apps/api/openapi.json` with Frontend and correct it if needed; verify both approve it in a pull request
- [ ] 2.2 Add the `jobs` table and first migration; verify it applies to an empty database and can be rolled back, and a test shows the database rejects an unknown status and an out-of-range CPU value
- [ ] 2.3 Add the templates file and `GET /templates`; verify a test covers the template scenario
- [ ] 2.4 Add `POST /jobs` with validation; verify tests cover every submit and reject scenario
- [ ] 2.5 Add `GET /jobs` and `GET /jobs/{id}`; verify tests cover paging, order, a found job and a missing job
- [ ] 2.6 After task 3.7, add a command that generates `apps/api/openapi.json` from the code, and run it in GitHub Actions followed by `git diff --exit-code apps/api/openapi.json`; verify an API change without a new contract fails the check

## 3. Web app (Frontend)

- [ ] 3.1 Create the app with the tokens from `docs/design-system.md`, ESLint, Prettier and strict TypeScript; verify its lint, format check, type check, tests and build pass
- [ ] 3.2 Generate `src/api/schema.d.ts` from the contract with `openapi-typescript --default-non-nullable=false`, and type the mock data with it; verify a mock with a missing field fails the type check
- [ ] 3.3 Build the button, field, status badge and table; verify tests cover each status label
- [ ] 3.4 Build the submit form against mock data, following `docs/screens.md`; verify tests cover success, field error and service unavailable
- [ ] 3.5 Build the job list, following `docs/screens.md`; verify tests cover new job, empty and failed refresh
- [ ] 3.6 Build the job detail page, following `docs/screens.md`; verify tests cover a found job and a missing job
- [ ] 3.7 As soon as tasks 1.2 and 3.1 are done, set up GitHub Actions for Python lint, types and tests with a coverage report, web lint, format, types, tests and build, `openspec validate --all --strict`, the commit checks (`pre-commit run --all-files` with `SKIP=no-commit-to-branch`) and a separate gitleaks scan of the Git history, because the commit check only sees staged changes. Install with `uv sync --all-packages --locked` and `npm ci`; verify a failing test shows as a failed check on a pull request, and blocks merging if branch protection is available

## 4. Integration (Backend and DevOps, Frontend)

- [ ] 4.1 (Frontend) Regenerate the web types from the final contract and connect the app to the real API; verify it builds and shows real jobs
- [ ] 4.2 (Backend and DevOps) Add the API and web app to Docker Compose and document the command in `README.md`; verify a teammate can start everything from a fresh clone
- [ ] 4.3 (Frontend) Add one browser test that submits a job and sees it in the list; verify it passes in GitHub Actions

## Workflow follow-up

- Archive this change after it is merged.
- Spend 15 minutes as a team on what was slow or unclear in the cycle, and update `AGENTS.md`.
