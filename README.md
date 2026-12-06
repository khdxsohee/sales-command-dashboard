# Sales Command Dashboard - README

A heavy, data-dense sales dashboard built with plain HTML, CSS, and Chart.js. Clean, professional styling - no "AI slop" vibes.

## Preview
<img width="1352" height="639" alt="image" src="https://github.com/user-attachments/assets/3e070d91-701f-44b9-a26b-7c7acfc0d944" />

The dashboard includes:
- **KPI cards** with revenue, orders, average order value, and refund rate - each with trend indicators
- **Bar chart** for monthly sales performance
- **Doughnut chart** for sales by channel
- **Recent transactions table** with status badges (Paid / Pending / Refund)
- **Side panel** with top products, store status, and quick metrics
- **Badge system** throughout for quick status scanning

## Tech Stack

| Layer | Choice |
|---|---|
| Markup | HTML5 |
| Styling | Custom CSS (no framework) |
| Charts | [Chart.js 4.4](https://www.chartjs.org/) via CDN |
| Icons | [Font Awesome 6](https://fontawesome.com/) via CDN |
| Font | [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts |

No build step. No dependencies beyond CDN links.

## Getting Started

1. Copy the entire HTML into a file, e.g. `dashboard.html`.
2. Open it in any modern browser.
3. Done - charts render automatically.

> An internet connection is required the first time to load Chart.js, Font Awesome, and the Inter font from their CDNs.

## Customization

### Updating KPI values
Find the `.kpi-card` blocks in the HTML and edit the `.kpi-value` text and `.kpi-trend` spans:

```html
<div class="kpi-value">$1,284,600</div>
<div class="kpi-trend">
  <span class="trend-up"><i class="fas fa-arrow-up"></i> 8.2%</span>
  <span class="text-muted">vs last quarter</span>
</div>
```

Trend classes available: `trend-up` (green), `trend-down` (red), `trend-neutral` (gray).

### Updating the bar chart
In the `<script>` block, edit the `data` array of the `salesBarChart`:

```js
data: [82, 91, 105, 112, 98, 124, 135, 142, 128, 150, 168, 184],
```

Values are in thousands (`k$`) - 82 = $82k. Labels are in the `labels` array alongside.

### Updating the doughnut chart
Edit the `data` and `labels` arrays of the `channelDoughnut`:

```js
labels: ['Online', 'Retail', 'Wholesale', 'Partner'],
data: [58, 22, 12, 8],  // percentages, should total 100
```

### Transactions table
Each row is a `<tr>` inside `<tbody>`. Status badge classes:

```html
<span class="status-badge status-paid">Paid</span>
<span class="status-badge status-pending">Pending</span>
<span class="status-badge status-refund">Refund</span>
```

### Top bar badges
Three variants exist: `badge-success`, `badge-warning`, `badge-neutral`. Drop one into a `.badge` div:

```html
<div class="badge badge-success"><i class="fas fa-arrow-up"></i> +12.4% YoY</div>
```

### Colors
Primary brand color is `#2563eb` (blue). To change it, search-and-replace `#2563eb` across the file - it appears in the title icon, KPI icons, chart bars, doughnut, and the active chip. Chart colors are also hardcoded in the `backgroundColor` of each dataset.

## Layout & Responsiveness

- Container maxes at **1440px**, centered.
- KPI grid uses `auto-fit` with a 210px minimum - cards reflow automatically.
- Charts row collapses to a single column below **900px**.
- Bottom grid (table + side panel) also collapses below **900px**.
- Table has `overflow-x: auto` for narrow screens.

## Design Notes

- Soft shadows (`0 8px 20px -6px rgba(0,20,40,0.04)`) - subtle depth, not heavy drop shadows.
- Border radius of **24px** on cards for a modern, soft feel.
- Muted slate palette (`#64748b`, `#1e293b`) against an off-white background (`#f5f7fb`) keeps things readable without stark contrast.
- Badges use soft tinted backgrounds rather than loud solid colors.

## Known Limitations

- **Static data** - no backend or live updates. All values are hardcoded.
- **Chart.js responsiveness** is enabled, but `max-height` is capped at 240px; very large screens won't scale the charts proportionally.
- **Font Awesome and Google Fonts** require network access; without them, icons and the Inter font won't render (fallbacks are used).
- No dark mode included.

## License

Free to use and modify for personal or commercial projects. Attribution not required, but appreciated.
