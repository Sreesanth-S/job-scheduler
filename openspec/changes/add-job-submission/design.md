# Design

## Context

The repository has no code. This change sets the patterns for API, database, web and tests that later changes copy. See `proposal.md` for motivation and `docs/architecture.md` for fields and API conventions.

## Goals / Non-Goals

**Goals:**
- One command starts the database, API and web app
- The frontend can start before the API is finished

**Non-Goals:**
- Any code that chooses or runs jobs
- Designing for more than a few thousand jobs

## Decisions

**Templates live in a YAML file, not the database.** They change rarely and belong in code review, since they define what may run. A database table would need its own management screens.

The first templates:

| Name | Parameters | Purpose |
|---|---|---|
| `quick-test` | None | Fast check that the system works |
| `batch-report` | `rows`: 1,000 to 1,000,000 | Typical batch script |
| `model-training` | `rows`: 1,000 to 100,000; `epochs`: 1 to 50 | Typical ML job |
| `always-fails` | None | Testing and demonstrating failure |

**Create every job field from the architecture now.** Fields such as `node` and `predicted_runtime_s` start empty. This avoids a migration in each of the next few changes, and the fields are already agreed.

**Jobs record `submitted_by`, which stays empty until login exists.** Adding it now avoids changing the contract later. The API sets it, and a request that tries to set it is rejected.

**UUIDs for job ids.** Sequential numbers would reveal how many jobs exist and are easy to guess.

**The web app asks for updates every 3 seconds.** This meets the 5-second requirement. WebSockets would update faster but add connection handling that we do not need.

**The contract comes first.** `apps/api/openapi.json` already describes the four endpoints. Backend reviews it before anyone relies on it (task 2.1). Frontend then generates types and mock data from it without waiting for the API. Once the models exist, the file is generated from them. Alternative considered: a separate handwritten API document, which would drift from the code.

**Template and parameter errors use the same 422 shape as other errors.** FastAPI does not check them by itself, so the service must raise them with the matching `loc`, such as `["body", "params", "rows"]`.

**Requests are strict.** A job must give every parameter its template defines, and unknown fields are rejected. Parameter defaults only fill in the form. This catches spelling mistakes instead of silently ignoring them.

**Tests use a real PostgreSQL database.** SQLite would be easier to start but behaves differently, especially for the row locking that scheduling needs next.

No further change to `docs/architecture.md` is needed.

## Risks / Trade-offs

- [Mock data drifts from the real API] → GitHub Actions compares the contract with the code (task 2.6), and group 4 tests the joined system
- [Resending after a lost connection creates a duplicate job] → Accepted for now. The form tells the user to check the list first
- [No login yet, so anyone who can reach the API can submit jobs] → Run it only on local machines until `add-login`
