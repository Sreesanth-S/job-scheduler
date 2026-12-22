# Design System

**Direction:** a calm control room. Mostly neutral surfaces, so that job status is the strongest colour on the screen. Light theme only.

## Tokens

Put these in `apps/web/src/styles/tokens.css`. Components use the variables, never raw values.

```css
:root {
  /* Surfaces and text */
  --bg: #f4f6f7;
  --surface: #ffffff;
  --border: #d5dce0;
  --control-border: #7b8a93;
  --text: #17242b;
  --text-muted: #55656e;

  /* Actions */
  --accent: #0b6470;
  --accent-hover: #084c55;
  --on-accent: #ffffff;
  --focus: #0b6470;

  /* Job status: text on matching background */
  --queued: #4b5a63;     --queued-bg: #e8edef;
  --scheduled: #1f55a5;  --scheduled-bg: #e4edfa;
  --running: #7a4b00;    --running-bg: #fdf0d5;
  --succeeded: #1b6535;  --succeeded-bg: #e1f3e7;
  --failed: #a32020;     --failed-bg: #fce8e6;
  --cancelled: #5c5470;  --cancelled-bg: #eeebf3;

  /* Charts: one fixed colour per strategy, on every chart */
  --chart-fifo: #5b6b75;
  --chart-round-robin: #b45f06;
  --chart-ml: #0b6470;
  --chart-reference: #7a4fa3;

  /* Type */
  --font: "IBM Plex Sans", system-ui, sans-serif;
  --font-mono: "IBM Plex Mono", ui-monospace, monospace;
  --text-sm: 0.875rem;
  --text-md: 1rem;
  --text-lg: 1.25rem;
  --text-xl: 1.75rem;

  /* Space, shape */
  --space-1: 4px;  --space-2: 8px;  --space-3: 12px;
  --space-4: 16px; --space-6: 24px; --space-8: 32px;
  --radius: 6px;
}
```

- Weights: 400 for text, 600 for headings and buttons.
- Use the mono font for job ids. Use `font-variant-numeric: tabular-nums` for numbers in tables.
- Separate areas with borders, not shadows.

## Components

| Component | Rules |
|---|---|
| Button | Primary (accent fill), secondary (border), danger (failed colour). At most one primary per screen |
| Field | Label above, help text below, and the error replaces the help text. Use `--control-border` |
| Status badge | Icon and word together, never colour alone |
| Table | Left-align text, right-align numbers. The whole row opens the job through a real link in the name |
| Usage bar | Used and total as text, such as "2,500 of 4,000 m". The bar supports the text |
| Dialog | Only to confirm something that cannot be undone, such as cancelling a job |

## Status labels

| Status | Label | Icon |
|---|---|---|
| QUEUED | Queued | Clock |
| SCHEDULED | Scheduled | Pin |
| RUNNING | Running | Spinner, still when reduced motion is on |
| SUCCEEDED | Succeeded | Tick |
| FAILED | Failed | Cross, with the reason on the job page |
| CANCELLED | Cancelled | Slash |

## Every screen that loads data needs

- **Loading:** grey placeholder rows on first load only. Later refreshes keep the old data visible.
- **Empty:** say what belongs here and offer the next step, such as "No jobs yet" with a Submit job button.
- **Error:** say what failed and offer Try again. Keep the last good data on screen.

## Accessibility

- Text contrast is at least 4.5:1. Borders of inputs and chart colours are at least 3:1.
- Everything works by keyboard, with a visible 2px `--focus` outline.
- Announce form errors to screen readers and move focus to the first one.
- Chart lines have a label or different dash as well as a colour.
- Pages work at 360px wide. Wide tables scroll inside their own container.

## Words

Say "job", not "task" or "workload". Say "node" for a machine. Buttons name the action: "Submit job", "Cancel job".
