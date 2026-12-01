# Excel Analytics & Visualization Workspace V4.1

## Languages

- User interface available in **English**, **简体中文**, and **Español**.
- The first launch defaults to **English**. Use the language selector in the top-right corner to switch languages; the selection is remembered in the current browser.
- Localization covers interface labels, buttons, controls, help text, status messages, chart titles, chart captions, and formatting of numeric / date values.
- Excel workbook contents, worksheet names, and source column names are intentionally kept unchanged so business data is not altered by translation.

## Features

- Upload `.xlsx`, `.xls`, `.xlsm`, and `.xlsb` workbooks and switch between worksheets.
- Detect headers automatically; manually set the header row and 1–4 header levels, including merged multi-row headers.
- Detect numeric, date, and text / category columns for field mapping.
- Map a category or date field to the X-axis, select multiple Y-axis metrics, and group / compare by a series dimension.
- Search numeric fields, view the selected count, and select / clear all currently visible fields.
- Optional secondary Y-axis for metrics with different units or scales.
- Aggregation: sum, average, count (non-empty), row count, minimum, maximum, median, and distinct count.
- Display modes: grouped, stacked, and 100% stacked; category sorting, Top N, and multi-condition filters.
- 13 chart types: column, bar, line, smoothed area, pie, doughnut, treemap, funnel, word cloud, histogram, scatter, bubble, and radar.
- Export charts as PNG.
- Compact two-column workspace focused on data configuration and chart display. Workbook files are processed locally in the browser and are not automatically uploaded.

## Getting started

1. Extract the project ZIP.
2. Open `index.html` in Chrome, Edge, or another modern browser.
3. The first launch defaults to English. Switch to Chinese or Spanish from the language menu in the top-right corner as needed.
4. On first use, an internet connection is required to load SheetJS and Chart.js from jsDelivr CDN.
5. Upload an Excel workbook, choose a worksheet, and review the detected headers.

## Example analyses

Assume the workbook contains `Month`, `Region`, `Product`, `Revenue`, `Profit`, and `Orders`.

- **Compare revenue and profit by month**: set Month as X-axis; select Revenue and Profit as Y metrics; leave the series dimension ungrouped.
- **Compare monthly revenue by region**: set Month as X-axis; select Revenue as the Y metric; set Region as the series dimension.
- **Compare multiple metrics by region**: set Region as X-axis; select Revenue, Profit, and Orders; leave the series dimension ungrouped.
- **Compare different scales**: use a column, line, or area chart; select two metrics and assign one to the right / secondary Y-axis.
- **Analyze a numeric distribution**: choose Histogram and select a numeric sample field; adjust the number of bins.
- **Analyze relationships between two variables**: choose Scatter or Bubble; select numeric X and Y fields, and choose a size field for Bubble.

## Data shape notes

- The recommended structure is one record per row and one field per column.
- Title rows before headers, duplicate field names, multi-row headers, and merged header cells are supported. If automatic detection is inaccurate, set the header row and depth manually.
- For cross-tab / wide tables (for example, Jan, Feb, Mar as separate columns), select multiple period columns as Y metrics for comparison.
- Hidden rows / columns, formula cache values, special formatting, or non-standard headers may affect parsing.

## Dependencies

- SheetJS: reads Excel workbooks.
- Chart.js: renders standard charts. Treemap, funnel, and word cloud use custom Canvas rendering logic.

## V4.1 chart rendering fix

- Ensures the previous Chart.js instance is stopped and destroyed before the shared canvas is reused.
- Uses `Chart.getChart(canvas)` as a safety check for orphaned instances.
- Applies cleanup on redraw, reset, empty/error states, and immediately before creating a new chart.
- Replaces Chart.js canvas lifecycle errors with localized, user-friendly messages while retaining diagnostic details in the browser console.
