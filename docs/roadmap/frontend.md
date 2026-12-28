# Roadmap: Frontend

**Your role:** you build what people see, and the checks that keep `main` working. You own `apps/web`, `docs/design-system.md`, `docs/screens.md`, the browser tests, GitHub Actions and the result charts.

**Your goal:** someone watching the demo can see what each job is doing, and someone reading the report can see which strategy won.

The official dates are in the [README](../../README.md#roadmap).

```mermaid
gantt
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    section Foundation
    Web app shell                 :a1, 2026-12-29, 2026-12-30
    First slice of the web app    :a2, 2026-12-30, 2027-01-02
    Finish pages and checks       :a3, 2027-01-02, 2027-01-05
    Progress and nodes page       :a4, 2027-01-05, 2027-01-10
    Checkpoint                    :milestone, crit, 2027-01-10, 0d
    section Core
    Cancel a job                  :b1, 2027-01-11, 2027-01-20
    Result charts                 :b2, 2027-01-20, 2027-01-31
    Core complete                 :milestone, crit, 2027-01-31, 0d
    section Finish
    Final charts and demo path    :c1, 2027-02-01, 2027-02-08
    Feature freeze                :milestone, crit, 2027-02-08, 0d
    Report and rehearsal          :c2, 2027-02-08, 2027-02-15
```

## Steps

| By | Do | Finished when |
|---|---|---|
| Dec 30 | Create the web app (`add-job-submission` 3.1) and review the contract with Backend (2.1) | Lint, types, tests and build pass |
| Jan 2 | Generated types, base components, and the simplest submit form and job list (3.2, 3.3, parts of 3.4 and 3.5) | **First slice:** a `quick-test` job you submit appears in the list |
| Jan 3 | GitHub Actions (3.7) | A failing test shows as a failed check |
| Jan 5 | Finish the form, list and detail pages, and the first browser test (3.4 to 3.6, 4.1, 4.3) | Every scenario has a test |
| Jan 9 | Node, times and failure reason on the job page, and the nodes page (`add-fifo-scheduling` 3.1, 3.2) | Both update without a reload |
| **Jan 10** | Extend the browser test to wait for Succeeded (4.1) | **The checkpoint is met** |
| Jan 20 | Cancel button and confirmation, in `add-job-cancellation` | A job can be cancelled from its page |
| Jan 20 | Write the `add-result-charts` proposal with AI, including the chart library | Approved |
| Jan 31 | Build `add-result-charts` | One command turns `summary.csv` into charts with confidence intervals |
| Feb 5 | Walk through the whole demo and fix what is confusing, using the approved screens | The demo runs from start to end without explanation |
| Feb 8 | Make the final charts from the final runs | They are ready for the report |
| Feb 12 | Write the user interface and testing sections | Reviewed by the team |

You have some room from January 11 to 20. Use it first for bugs, keyboard use and narrow screens. If `add-result-charts` is done by January 31, start `add-results-page`, the first optional feature.

## Who depends on whom

| | What | When |
|---|---|---|
| You need | The Python workspace, from Backend, for GitHub Actions | Dec 30 |
| You need | Working endpoints, from Backend. Use mock data until then | Jan 2 |
| You need | A sample `summary.csv`, from AI | Jan 20 |
| Backend and AI need | GitHub Actions | Jan 5 at the latest |
| Everyone needs | Charts for the report | Feb 8 |

You review Backend's pull requests, unless decision 4 says otherwise.

## If you fall behind

1. First slice late: skip styling and error states until a job appears in the list.
2. Checkpoint at risk: finish the job page before the nodes page.
3. Charts late: make only the main one, which is mean wait time by strategy at each load.

Do not start `add-results-page` or login screens before the core is complete.
