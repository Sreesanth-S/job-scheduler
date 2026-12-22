# Screens

What goes where on each page. Colours, type and components are in `docs/design-system.md`. Behaviour is in the OpenSpec specs; if this file and a spec disagree, the spec wins.

The drawings show order and grouping, not exact sizes.

## Pages and links

| Page | Path | Added by |
|---|---|---|
| Job list (home; `/` redirects here) | `/jobs` | `add-job-submission` |
| Submit job | `/jobs/new` | `add-job-submission` |
| Job detail | `/jobs/{id}` | `add-job-submission`, extended by `add-fifo-scheduling` |
| Nodes | `/nodes` | `add-fifo-scheduling` |
| Results, Login | To be decided | Their own changes |

Do not show a link to a page before it exists.

## Shared frame

```
+--------------------------------------------------------------+
| Job Scheduler     Jobs   Nodes                               |
+--------------------------------------------------------------+
|  Page title                                  [Page action]   |
|                                                              |
|  Content, at most 1200px wide                                |
+--------------------------------------------------------------+
```

- Mark the current page in the navigation with an underline as well as colour, and with `aria-current="page"`.
- The browser tab says the page name first, such as "Jobs - Job Scheduler".
- On narrow screens the navigation stays visible in one row. With two or three links it needs no menu button.
- Show times in the viewer's own time zone, such as "22 Dec 2026, 14:05".

## Job list

```
|  Jobs                                        [Submit job]    |
|                                                              |
|  Name             Status       Priority  Template    Submitted
|  -----------------------------------------------------------  |
|  nightly-report   (o) Running  High      batch-report  14:05 |
|  train-v1         (o) Queued   Normal    model-train.. 14:02 |
|  smoke-check      (v) Succeeded Low      quick-test    13:58 |
|                                                              |
|  1-50 of 120                              [Previous] [Next]  |
```

- Newest first. The name is the link to the job.
- `add-fifo-scheduling` adds a Node column after Status.
- Updates must not move the scroll position, keyboard focus or current page.
- **Empty:** "No jobs yet. Submit your first job to see it here." The Submit job button moves into this message, so the page still has one primary button.
- **Update failed:** a message above the table says "Could not refresh. This list may be out of date." with a Try again button.
- **Narrow screens:** the table scrolls sideways inside its own area, and the Name column stays in view.

## Submit job

One column, at most 640px wide.

```
|  Submit a job                                                |
|                                                              |
|  Name                                                        |
|  [______________________________]                            |
|  Up to 100 characters                                        |
|                                                              |
|  Template                                                    |
|  [ batch-report                v]                            |
|  Description of the chosen template                          |
|                                                              |
|  Rows                              <- parameters of template |
|  [ 10000 ]                                                   |
|  1,000 to 1,000,000                                          |
|                                                              |
|  CPU (millicores)          Memory (MB)                       |
|  [ 1000 ]                  [ 512 ]                           |
|  100 to 4,000              64 to 4,096                       |
|  1,000 = one CPU core                                        |
|                                                              |
|  Priority                                                    |
|  ( ) Low   (o) Normal   ( ) High                             |
|                                                              |
|  [Submit job]   Cancel                                       |
```

- Start with CPU 1000, memory 512 and priority Normal.
- Build the parameter fields from `GET /templates`. Do not write template names or parameters into the web code.
- Changing the template replaces only its parameter fields. Everything else stays.
- While sending, the button says "Submitting..." and cannot be pressed again.
- **Success:** open the new job's page.
- **Invalid field:** show the error under that field and move focus to the first one.
- **No answer from the server:** above the button, say "We could not confirm that your job was submitted. Check the job list before trying again." The list link opens in a new tab, so the form keeps its contents.
- **Templates cannot load:** show the reason and Try again in place of the form.
- Cancel is a plain link to the job list.

## Job detail

```
|  < Jobs                                                      |
|  nightly-report                                (o) Running   |
|  3f1c9a7e-...                                                |
|                                                              |
|  [ Failure reason, only when Failed ]                        |
|                                                              |
|  Progress                      Request                       |
|  Submitted   14:05:10          Template   batch-report       |
|  Started     14:05:12          Rows       10,000             |
|  Finished    -                 CPU        1,000 m            |
|  Node        node-1            Memory     512 MB             |
|  Attempts    1 of 3            Priority   High               |
```

- `add-job-submission` shows Submitted and the whole Request group. `add-fifo-scheduling` adds the rest of Progress and the failure reason.
- Values that do not exist yet show a dash, read out as "not yet".
- The failure reason sits directly under the title, because it is what people come to find.
- Stop asking for updates once the job is Succeeded, Failed or Cancelled.
- **Job not found:** "There is no job with this id." with a link to the job list.
- **Narrow screens:** Request goes below Progress.
- `add-job-cancellation` will place Cancel job at the top right.

## Nodes

```
|  Nodes                                                       |
|                                                              |
|  Name     Status      CPU                   Memory           |
|  ----------------------------------------------------------- |
|  node-1   Ready       2,500 of 4,000 m      1,536 of 8,192 MB|
|                       [######----]          [##--------]     |
|  node-2   Ready       0 of 4,000 m          0 of 8,192 MB    |
|                       [----------]          [----------]     |
```

- Keep the configured order. Do not sort by usage, or rows will jump during a demo.
- A node that is not ready says "Not ready" with an icon, using the failed colours. A ready node uses the succeeded colours.
- Bars use the accent colour at every level. A full node is good use, not an error.
- **No nodes:** "No nodes are available. The scheduler may not be running."
- **Update failed:** same message pattern as the job list.
- **Narrow screens:** each node becomes a block, with CPU above memory.

## Not planned yet

Search, filters, sorting, charts on the job list, and editing a job. Add one only through an OpenSpec change.
