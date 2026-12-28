---
name: minimal-ui
description: Build minimal, utilitarian web UIs and dashboards for monitoring, observability, experiment inspection, and system debugging. Use whenever creating or modifying internal, dev, or monitoring UIs; pair with tmp-design when layout or interaction design is non-trivial.
---

Build the smallest functional UI that lets the user inspect or debug the target system. Optimize for data density, legibility, and fast iteration—never for product polish.

## Build Less, Then Add

- **Ship the functional minimum first.** Build only the widgets and controls explicitly requested, plus the minimal inspection mechanics needed to read the data (e.g., exact values on chart hover, click-to-inspect a raw record or config when listing runs/items).
- **Expand only on request.** Do not anticipate future workflows. Add filters, sorting, search, extra tabs, or secondary views only when the user asks.
- **Wire to real data immediately.** Read actual logs, metrics, or outputs rather than inventing placeholder summaries or synthetic KPIs.
- **Keep code flat and easy to extend.** Avoid premature abstractions so features can be added incrementally as the user iterates.

### Do Not Include Unless Requested

- Chrome: logos, brand marks, page titles/headers, navbars, sidebars, footers, avatars, breadcrumbs.
- Unrequested controls: search bars, filter drawers, sort toggles, column pickers, theme/dark-mode switches, settings icons, export buttons, refresh-rate dropdowns, modals, toasts.
- Decorative UI: summary KPI card rows, sparklines, shadows, gradients, rounded cards, empty-state illustrations, transitions/animations, icons without meaning, emoji.

## Implementation Weight

- **Standalone/ad-hoc tools:** Prefer a single self-contained vanilla HTML/CSS/JS file (plus a minimal local server when reading local files) with inline SVG/Canvas or a lightweight CDN chart library and zero build step. Do not scaffold React, Tailwind, Vite, or component libraries.
- **Existing apps:** Match the repo's frontend stack only when extending an existing web application.
- **Non-trivial layouts:** Use `tmp-design` to prototype in `.prototype/` before touching the codebase.

## Light Theme

Flat white ground, 1px hairlines, neutral black/gray chrome. Reserve color strictly for data series and semantic status.

```css
:root {
  /* Surfaces & hairlines */
  --bg: #ffffff;
  --bg-subtle: #f7f7f8;     /* table header, hover, raw/code blocks */
  --bg-hover: #f0f0f2;      /* selected row */
  --border: #e5e5e5;        /* panels, row dividers, segmented controls */
  --border-strong: #c4c4c8; /* inputs, secondary buttons, chart axes */

  /* Neutral text & chrome */
  --text: #111111;          /* primary text, active control fills, focus outline */
  --text-2: #525252;        /* secondary text, legend labels, scopes */
  --text-3: #767676;        /* muted labels, table headers, ticks, timestamps */

  /* Semantic status */
  --ok: #15803d;
  --running: #1d6fd8;
  --warn: #b45309;
  --err: #dc2626;
  --idle: #767676;

  /* Categorical data series (use in order for max distinction on white) */
  --c1: #1d6fd8; /* blue */
  --c2: #d95f02; /* orange */
  --c3: #168a5c; /* green-teal */
  --c4: #c2255c; /* crimson */
  --c5: #7c3aed; /* violet */
  --c6: #b47b00; /* ochre */
  --c7: #0891b2; /* cyan */
  --c8: #6b7280; /* slate */

  --font-sans: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  --font-mono: ui-monospace, "SF Mono", Menlo, Consolas, monospace;
}
```

### Typography & Geometry

- **Fonts:** `--font-sans` for labels and UI text; `--font-mono` with `font-variant-numeric: tabular-nums` for numbers, IDs, timestamps, logs, and JSON/config payloads.
- **Sizes:** `13px` base, `12px` tables/controls/logs, `11px` muted labels/headers/axis ticks/raw blocks. Line height `1.45`.
- **Section labels:** `11px`, uppercase, `letter-spacing: 0.05em`, weight `500`, `--text-3`. Never use large display headings.
- **Geometry:** `0` border-radius on panels, tables, and raw blocks; `2px` max on buttons, inputs, and segmented controls. No box-shadows, no CSS transitions.

## Data Widgets

- **Controls:** Neutral only. Primary/active state uses `--text` background with `--bg` text; secondary buttons and inputs use `--bg` with `1px solid var(--border-strong)`. Focus outline: `1px solid var(--text)` with `1px` offset.
- **Charts:** Horizontal `#efefef` gridlines, `--border-strong` axes, `11px` mono ticks, `1.5px` lines with round joins, no area fills, and no smoothing that distorts measurements. Place a compact click-to-toggle legend in the panel header. Hover shows a dashed `--text-3` vertical crosshair, hollow `3px` dots, and a `1px` `--border-strong` white tooltip listing exact tabular values. When comparing one focal run against baselines, draw the focal series in `--c1` (`2px`) and baselines in `#b8b8be` dashed; otherwise assign `--c1`..`--c8` in order.
- **Tables:** Full-width `border-collapse`, `--bg-subtle` header (`11px`, `--text-3`, weight `500`), `1px` `--border` row dividers, `7px 10px` cell padding, numbers right-aligned in mono, `--bg-subtle` row hover, `--bg-hover` selected row.
- **Status:** `6px` dot in the semantic status color followed by the label in `--text`.
- **Logs & raw payloads:** Render JSON/configs in a `--bg-subtle` `1px`-bordered monospace `<pre>`. Render log lines in monospace as aligned `timestamp` (`--text-3`), `LEVEL` (status color for warn/err/ok, `--text-3` for info), `scope` (`--text-2`), and `message` (`--text`).
