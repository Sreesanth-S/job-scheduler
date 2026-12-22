# Proposal

## Why

Users need to submit a job and see its status. Every later feature depends on this, and it is small enough for the team to practise the full OpenSpec cycle.

## What Changes

- Offer a fixed list of approved job templates
- Accept valid jobs and store them as QUEUED
- List jobs and show a single job
- Add a submit form, a job list page and a job detail page
- Set up the repository, database migrations and automated checks that later changes reuse

Not included: scheduling, running jobs, login, cancellation and runtime prediction. Jobs stay QUEUED until `add-fifo-scheduling`.

## Capabilities

### New Capabilities

- `job-submission`: approved templates, submitting jobs, and viewing jobs and their status

### Modified Capabilities

None.

## Impact

- New: `apps/api`, `apps/web`, `packages/db`, `infra`, GitHub Actions
- New API: `GET /templates`, `POST /jobs`, `GET /jobs`, `GET /jobs/{id}`
- New table: `jobs`
