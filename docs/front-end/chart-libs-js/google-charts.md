# Google Charts Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 questions and answers about Google Charts: 50 easy, 50 moderate and 50 advanced. The answers target the `current` channel of the Google Charts loader (`https://www.gstatic.com/charts/loader.js`), and they note where a numbered release or the `upcoming` channel behaves differently. Google Charts has no npm package for the library itself, so the code uses the global `google` object, and `@types/google.visualization` gives it TypeScript types.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Google Charts?](#1-what-is-google-charts)
- [2: What does the Google Charts loader script do?](#2-what-does-the-google-charts-loader-script-do)
- [3: How do you load Google Charts in a web page?](#3-how-do-you-load-google-charts-in-a-web-page)
- [4: Why should the loader be loaded only once per page?](#4-why-should-the-loader-be-loaded-only-once-per-page)
- [5: What does the packages option of google.charts.load do?](#5-what-does-the-packages-option-of-googlechartsload-do)
- [6: Which package do the classic core charts need?](#6-which-package-do-the-classic-core-charts-need)
- [7: What does setOnLoadCallback do?](#7-what-does-setonloadcallback-do)
- [8: What is the difference between setOnLoadCallback and the Promise returned by google.charts.load?](#8-what-is-the-difference-between-setonloadcallback-and-the-promise-returned-by-googlechartsload)
- [9: What does the 'current' version string mean in google.charts.load?](#9-what-does-the-current-version-string-mean-in-googlechartsload)
- [10: What is the 'upcoming' version string for?](#10-what-is-the-upcoming-version-string-for)
- [11: What are numbered versions such as '45' and when would you use one?](#11-what-are-numbered-versions-such-as-45-and-when-would-you-use-one)
- [12: What does the language option change?](#12-what-does-the-language-option-change)
- [13: What is a DataTable?](#13-what-is-a-datatable)
- [14: How do you create a DataTable and add columns?](#14-how-do-you-create-a-datatable-and-add-columns)
- [15: Which column types does a DataTable accept?](#15-which-column-types-does-a-datatable-accept)
- [16: How do you add rows to a DataTable?](#16-how-do-you-add-rows-to-a-datatable)
- [17: What is the difference between addRow and addRows?](#17-what-is-the-difference-between-addrow-and-addrows)
- [18: What does google.visualization.arrayToDataTable do?](#18-what-does-googlevisualizationarraytodatatable-do)
- [19: Which row must arrayToDataTable treat as headers?](#19-which-row-must-arraytodatatable-treat-as-headers)
- [20: How do you draw a ColumnChart?](#20-how-do-you-draw-a-columnchart)
- [21: How do you draw a PieChart?](#21-how-do-you-draw-a-piechart)
- [22: How do you pass options when you draw a chart?](#22-how-do-you-pass-options-when-you-draw-a-chart)
- [23: How do you set a chart title and axis titles?](#23-how-do-you-set-a-chart-title-and-axis-titles)
- [24: How do you set the width and height of a chart?](#24-how-do-you-set-the-width-and-height-of-a-chart)
- [25: How do you show or hide the legend and move it?](#25-how-do-you-show-or-hide-the-legend-and-move-it)
- [26: How do you draw a LineChart with several series?](#26-how-do-you-draw-a-linechart-with-several-series)
- [27: What does a ScatterChart need as input?](#27-what-does-a-scatterchart-need-as-input)
- [28: What is the AreaChart and how is it different from a LineChart?](#28-what-is-the-areachart-and-how-is-it-different-from-a-linechart)
- [29: What is a BarChart and how is it different from a ColumnChart?](#29-what-is-a-barchart-and-how-is-it-different-from-a-columnchart)
- [30: How do you read a value from a DataTable?](#30-how-do-you-read-a-value-from-a-datatable)
- [31: What does getNumberOfRows and getNumberOfColumns return?](#31-what-does-getnumberofrows-and-getnumberofcolumns-return)
- [32: How do you sort a DataTable?](#32-how-do-you-sort-a-datatable)
- [33: What is a DataView and when do you use one?](#33-what-is-a-dataview-and-when-do-you-use-one)
- [34: How do you hide columns with a DataView?](#34-how-do-you-hide-columns-with-a-dataview)
- [35: What is ChartWrapper?](#35-what-is-chartwrapper)
- [36: How do you draw a chart with ChartWrapper?](#36-how-do-you-draw-a-chart-with-chartwrapper)
- [37: How do you read the underlying chart object from a ChartWrapper?](#37-how-do-you-read-the-underlying-chart-object-from-a-chartwrapper)
- [38: What is the ready event and when do you use it?](#38-what-is-the-ready-event-and-when-do-you-use-it)
- [39: How do you listen to the select event?](#39-how-do-you-listen-to-the-select-event)
- [40: What is a TableChart and what does it do?](#40-what-is-a-tablechart-and-what-does-it-do)
- [41: How do you enable paging in a Table?](#41-how-do-you-enable-paging-in-a-table)
- [42: What is GeoChart?](#42-what-is-geochart)
- [43: What does the geochart package require?](#43-what-does-the-geochart-package-require)
- [44: What is the Map chart and what key does it need?](#44-what-is-the-map-chart-and-what-key-does-it-need)
- [45: How do you clear a chart?](#45-how-do-you-clear-a-chart)
- [46: What is the Sankey chart?](#46-what-is-the-sankey-chart)
- [47: What is the OrgChart?](#47-what-is-the-orgchart)
- [48: What is the Timeline chart?](#48-what-is-the-timeline-chart)
- [49: What is the Calendar chart?](#49-what-is-the-calendar-chart)
- [50: What does a Histogram chart show?](#50-what-does-a-histogram-chart-show)

### Moderate Questions (51-100)

- [51: How do you make a chart respond to window resizes?](#51-how-do-you-make-a-chart-respond-to-window-resizes)
- [52: How do you redraw a chart without recreating it?](#52-how-do-you-redraw-a-chart-without-recreating-it)
- [53: How do you avoid redundant draws when data arrives in several steps?](#53-how-do-you-avoid-redundant-draws-when-data-arrives-in-several-steps)
- [54: How do you load data from a Google Sheet?](#54-how-do-you-load-data-from-a-google-sheet)
- [55: What is google.visualization.Query and how do you send one?](#55-what-is-googlevisualizationquery-and-how-do-you-send-one)
- [56: What is the tq parameter?](#56-what-is-the-tq-parameter)
- [57: What is the query language and what are its clauses?](#57-what-is-the-query-language-and-what-are-its-clauses)
- [58: How do you write a GROUP BY query with aggregation?](#58-how-do-you-write-a-group-by-query-with-aggregation)
- [59: What do WHERE, ORDER BY and LIMIT do in the query language?](#59-what-do-where-order-by-and-limit-do-in-the-query-language)
- [60: What is the PIVOT clause?](#60-what-is-the-pivot-clause)
- [61: What are OFFSET and LABEL in the query language?](#61-what-are-offset-and-label-in-the-query-language)
- [62: What is the FORMAT clause?](#62-what-is-the-format-clause)
- [63: How do you refresh a chart on an interval?](#63-how-do-you-refresh-a-chart-on-an-interval)
- [64: How do you handle an error response from a data source?](#64-how-do-you-handle-an-error-response-from-a-data-source)
- [65: How do you show a chart whose data source is a URL instead of a DataTable?](#65-how-do-you-show-a-chart-whose-data-source-is-a-url-instead-of-a-datatable)
- [66: What is a Dashboard and how does it differ from separate charts?](#66-what-is-a-dashboard-and-how-does-it-differ-from-separate-charts)
- [67: How do you bind a control to a chart in a Dashboard?](#67-how-do-you-bind-a-control-to-a-chart-in-a-dashboard)
- [68: What is a ControlWrapper?](#68-what-is-a-controlwrapper)
- [69: What is a NumberRangeFilter?](#69-what-is-a-numberrangefilter)
- [70: What is a CategoryFilter?](#70-what-is-a-categoryfilter)
- [71: What is ChartRangeFilter and what chart types can it sit on?](#71-what-is-chartrangefilter-and-what-chart-types-can-it-sit-on)
- [72: What does StringFilter's matchType do?](#72-what-does-stringfilters-matchtype-do)
- [73: What is the statechange event on a ControlWrapper?](#73-what-is-the-statechange-event-on-a-controlwrapper)
- [74: How do you update a control programmatically?](#74-how-do-you-update-a-control-programmatically)
- [75: How do you use a DataView inside a Dashboard?](#75-how-do-you-use-a-dataview-inside-a-dashboard)
- [76: How do you format numbers with NumberFormat?](#76-how-do-you-format-numbers-with-numberformat)
- [77: How do you format dates with DateFormat?](#77-how-do-you-format-dates-with-dateformat)
- [78: What is BarFormat?](#78-what-is-barformat)
- [79: What is ColorFormat and how do you add ranges?](#79-what-is-colorformat-and-how-do-you-add-ranges)
- [80: What is ArrowFormat?](#80-what-is-arrowformat)
- [81: What is PatternFormat?](#81-what-is-patternformat)
- [82: How do you apply formatters before drawing?](#82-how-do-you-apply-formatters-before-drawing)
- [83: How do you combine different series types in one chart?](#83-how-do-you-combine-different-series-types-in-one-chart)
- [84: How do you add a trendline?](#84-how-do-you-add-a-trendline)
- [85: How do you attach event listeners and remove them later?](#85-how-do-you-attach-event-listeners-and-remove-them-later)
- [86: What is addOneTimeListener?](#86-what-is-addonetimelistener)
- [87: How do you read or set the current selection on a chart?](#87-how-do-you-read-or-set-the-current-selection-on-a-chart)
- [88: How do you set colors for series?](#88-how-do-you-set-colors-for-series)
- [89: How do you add annotations to a chart?](#89-how-do-you-add-annotations-to-a-chart)
- [90: How do you show HTML in a tooltip?](#90-how-do-you-show-html-in-a-tooltip)
- [91: Why does safeMode matter for tooltips and labels?](#91-why-does-safemode-matter-for-tooltips-and-labels)
- [92: What is google.charts.safeLoad?](#92-what-is-googlechartssafeload)
- [93: What does dataTableToCsv do?](#93-what-does-datatabletocsv-do)
- [94: How do you export a chart as an image?](#94-how-do-you-export-a-chart-as-an-image)
- [95: How do you set fonts for a chart?](#95-how-do-you-set-fonts-for-a-chart)
- [96: How do you set a consistent theme across charts?](#96-how-do-you-set-a-consistent-theme-across-charts)
- [97: How do you load Google Charts lazily when a chart scrolls into view?](#97-how-do-you-load-google-charts-lazily-when-a-chart-scrolls-into-view)
- [98: How do you test code that uses google.visualization?](#98-how-do-you-test-code-that-uses-googlevisualization)
- [99: What happens when the loader script fails to load?](#99-what-happens-when-the-loader-script-fails-to-load)
- [100: What are Material charts and how do they differ from Classic charts?](#100-what-are-material-charts-and-how-do-they-differ-from-classic-charts)

### Advanced Questions (101-150)

- [101: Why can a ChartWrapper work without a packages list?](#101-why-can-a-chartwrapper-work-without-a-packages-list)
- [102: Should you pin a numbered version or use current in production?](#102-should-you-pin-a-numbered-version-or-use-current-in-production)
- [103: What is the risk of the upcoming channel in production?](#103-what-is-the-risk-of-the-upcoming-channel-in-production)
- [104: What happens when a frozen version is retired?](#104-what-happens-when-a-frozen-version-is-retired)
- [105: What does Content Security Policy need for Google Charts?](#105-what-does-content-security-policy-need-for-google-charts)
- [106: What should you check in the terms before you use Google Charts commercially?](#106-what-should-you-check-in-the-terms-before-you-use-google-charts-commercially)
- [107: What does safe mode cover, and what does it not cover?](#107-what-does-safe-mode-cover-and-what-does-it-not-cover)
- [108: Why is unsanitized HTML in labels a security risk?](#108-why-is-unsanitized-html-in-labels-a-security-risk)
- [109: How do you sanitize labels before you use them in a chart?](#109-how-do-you-sanitize-labels-before-you-use-them-in-a-chart)
- [110: How do you handle large data sets with Google Charts?](#110-how-do-you-handle-large-data-sets-with-google-charts)
- [111: What do the OPTIONS no_format and no_values clauses do?](#111-what-do-the-options-no_format-and-no_values-clauses-do)
- [112: When should you use a DataView instead of a new DataTable?](#112-when-should-you-use-a-dataview-instead-of-a-new-datatable)
- [113: How do you stop overlapping requests from a Query?](#113-how-do-you-stop-overlapping-requests-from-a-query)
- [114: What is the difference between ChartWrapper refreshInterval and Query setRefreshInterval?](#114-what-is-the-difference-between-chartwrapper-refreshinterval-and-query-setrefreshinterval)
- [115: How do you order work after a Dashboard draw?](#115-how-do-you-order-work-after-a-dashboard-draw)
- [116: How do you clean up charts in a single page app?](#116-how-do-you-clean-up-charts-in-a-single-page-app)
- [117: Why does redrawing many times increase memory use?](#117-why-does-redrawing-many-times-increase-memory-use)
- [118: How accessible are Google Charts?](#118-how-accessible-are-google-charts)
- [119: How do you test charts in a real browser?](#119-how-do-you-test-charts-in-a-real-browser)
- [120: Can you render Google Charts on the server?](#120-can-you-render-google-charts-on-the-server)
- [121: How do you use Google Charts inside React without a wrapper package?](#121-how-do-you-use-google-charts-inside-react-without-a-wrapper-package)
- [122: When should you choose another charting library over Google Charts?](#122-when-should-you-choose-another-charting-library-over-google-charts)
- [123: How do date and time zone issues affect charts?](#123-how-do-date-and-time-zone-issues-affect-charts)
- [124: How do you represent missing values in a DataTable?](#124-how-do-you-represent-missing-values-in-a-datatable)
- [125: How do you localize numbers and dates in a chart?](#125-how-do-you-localize-numbers-and-dates-in-a-chart)
- [126: How do you keep a Dashboard with many charts responsive?](#126-how-do-you-keep-a-dashboard-with-many-charts-responsive)
- [127: How do you restrict a GeoChart to one region?](#127-how-do-you-restrict-a-geochart-to-one-region)
- [128: What is AnnotationChart and when would you use it over a LineChart?](#128-what-is-annotationchart-and-when-would-you-use-it-over-a-linechart)
- [129: What data layout does a CandlestickChart expect?](#129-what-data-layout-does-a-candlestickchart-expect)
- [130: How do BubbleCharts encode a third and fourth dimension?](#130-how-do-bubblecharts-encode-a-third-and-fourth-dimension)
- [131: How do you build a TreeMap from hierarchical data?](#131-how-do-you-build-a-treemap-from-hierarchical-data)
- [132: What does a SteppedAreaChart show that an AreaChart does not?](#132-what-does-a-steppedareachart-show-that-an-areachart-does-not)
- [133: What causes "Invalid data table format" errors?](#133-what-causes-invalid-data-table-format-errors)
- [134: Why does a chart draw nothing or draw at zero size?](#134-why-does-a-chart-draw-nothing-or-draw-at-zero-size)
- [135: Why does google.visualization come back undefined?](#135-why-does-googlevisualization-come-back-undefined)
- [136: How do you preserve a dashboard's state across redraws?](#136-how-do-you-preserve-a-dashboards-state-across-redraws)
- [137: How do you measure chart render time?](#137-how-do-you-measure-chart-render-time)
- [138: How do you avoid mutating a shared DataTable used by several charts?](#138-how-do-you-avoid-mutating-a-shared-datatable-used-by-several-charts)
- [139: How do you handle large tables with the Table chart?](#139-how-do-you-handle-large-tables-with-the-table-chart)
- [140: How do you migrate from the old google.load loader?](#140-how-do-you-migrate-from-the-old-googleload-loader)
- [141: How do you pick between a Google Charts dashboard and an ECharts dashboard?](#141-how-do-you-pick-between-a-google-charts-dashboard-and-an-echarts-dashboard)
- [142: How would you build a KPI dashboard from a Google Sheet with private data?](#142-how-would-you-build-a-kpi-dashboard-from-a-google-sheet-with-private-data)
- [143: How do you let a user connect a private sheet without granting broad access?](#143-how-do-you-let-a-user-connect-a-private-sheet-without-granting-broad-access)
- [144: What privacy issues come with a public or link-shared sheet?](#144-what-privacy-issues-come-with-a-public-or-link-shared-sheet)
- [145: How do you export a dashboard for a report or a print?](#145-how-do-you-export-a-dashboard-for-a-report-or-a-print)
- [146: Design a dashboard for 10,000 rows of sales data with filters. What do you do?](#146-design-a-dashboard-for-10000-rows-of-sales-data-with-filters-what-do-you-do)
- [147: How do you handle timeouts and retries for data from a query?](#147-how-do-you-handle-timeouts-and-retries-for-data-from-a-query)
- [148: How do you decide whether to use a numbered version or the upcoming channel for a team's test environment?](#148-how-do-you-decide-whether-to-use-a-numbered-version-or-the-upcoming-channel-for-a-teams-test-environment)
- [149: How does the tqx protocol connect a custom data source to a chart?](#149-how-does-the-tqx-protocol-connect-a-custom-data-source-to-a-chart)
- [150: What would you check before you ship a page that uses Google Charts?](#150-what-would-you-check-before-you-ship-a-page-that-uses-google-charts)

---

# Easy Questions (1-50)

## 1: What is Google Charts?

Google Charts is a free charting library from Google. You load it from Google's servers with a script tag, build a `google.visualization.DataTable`, and draw it into an HTML element. It ships a large gallery of chart types (line, column, pie, geo maps, org charts, timelines and more) and it can read data from Google Sheets through a query language. Because the library is served from Google and not installed from npm, it needs network access to Google's servers at runtime.

## 2: What does the Google Charts loader script do?

The loader lives at `https://www.gstatic.com/charts/loader.js`. It defines the global `google.charts` object and the `google.visualization` namespace, and it fetches the packages you ask for. Nothing in `google.visualization` exists until the loader has run and `google.charts.load` has finished.

## 3: How do you load Google Charts in a web page?

Add the loader script, then call `google.charts.load` with the version and the packages you need. Pass a callback or use the returned Promise to draw after the packages are ready.

```html
<script src="https://www.gstatic.com/charts/loader.js"></script>
<script>
  google.charts.load("current", { packages: ["corechart"] });
  google.charts.setOnLoadCallback(drawChart);

  function drawChart() {
    const data = google.visualization.arrayToDataTable([
      ["Month", "Sales"],
      ["Jan", 120],
      ["Feb", 150],
    ]);
    new google.visualization.ColumnChart(document.getElementById("chart")).draw(
      data,
      {
        title: "Sales",
      },
    );
  }
</script>
<div id="chart" style="width: 600px; height: 400px"></div>
```

## 4: Why should the loader be loaded only once per page?

The loader keeps its state on the global `google` object and is designed to run once. Adding a second script tag for `loader.js` can cause duplicate globals or failed package loads. In a single page app, load the script once at app start, or load it lazily and cache the promise so that every component waits on the same load.

## 5: What does the packages option of google.charts.load do?

The `packages` option names the chart groups you want to download. Each chart class lives in a package, so a page that only shows a column chart needs `corechart`, and a page with a dashboard also needs `controls`. Asking for fewer packages makes the first load faster. Since version 45 you can call `google.charts.load` more than once to add packages, as long as the version and language stay the same.

## 6: Which package do the classic core charts need?

Column, bar, line, area, pie, scatter, combo, bubble, histogram, candlestick and stepped area charts all come from the `corechart` package. The docs describe it as the package for the common chart types. The `table` package is separate, and so are `geochart` and `sankey`.

## 7: What does setOnLoadCallback do?

It registers a function that runs once the loader is ready and the requested packages are available. Use it to draw charts or create dashboards, because calling `google.visualization.*` before the callback runs fails with an undefined reference.

```ts
google.charts.load("current", { packages: ["corechart"] });
google.charts.setOnLoadCallback(() => {
  // google.visualization is safe to use here
});
```

## 8: What is the difference between setOnLoadCallback and the Promise returned by google.charts.load?

Both signal that the packages are ready. The callback form is older and the Promise form works with `async` and `await`. The typings in `@types/google.visualization` declare `google.charts.load` as returning `Promise<void>` in its modern overloads, so an `await` pattern works without a callback.

```ts
await google.charts.load("current", { packages: ["corechart"] });
const chart = new google.visualization.LineChart(container);
```

## 9: What does the 'current' version string mean in google.charts.load?

`"current"` asks for the latest official release that Google has published. It is the usual choice for most sites because it receives updates and fixes. Charts can change appearance between releases, so teams that need stable output pin a numbered version instead.

## 10: What is the 'upcoming' version string for?

`"upcoming"` loads the next release while it is still in testing. Google's docs recommend that developers test against it regularly so they can spot breaking changes early. Do not use it for production pages that cannot tolerate surprises.

## 11: What are numbered versions such as '45' and when would you use one?

A numbered version such as `"45"` is a frozen release listed in the Chart Tools release notes. Pinning it keeps rendering stable while Google ships newer releases. The trade-off is that you stop receiving fixes unless you change the number yourself, and Google may retire old versions for security reasons.

## 12: What does the language option change?

The `language` option sets the locale used for built-in text such as axis labels, legend text, and pagination in tables. It takes a BCP 47-style language code, for example `"ja"`. It does not change your data, and number and date formats must still be set with formatters or formatting patterns.

```ts
google.charts.load("current", { packages: ["corechart"], language: "ja" });
```

## 13: What is a DataTable?

A `DataTable` is the container that a Google chart reads its data from. It has typed columns, each with a type such as `number` or `string`, a label, and an optional id, and it stores rows of cell values. A chart never reads your raw arrays directly, so you always convert or build data as a DataTable first.

## 14: How do you create a DataTable and add columns?

Create the table with `new google.visualization.DataTable()` and call `addColumn` for each column. The first argument is the type, the second is the label shown to users, and the third is an optional id.

```ts
const data = new google.visualization.DataTable();
data.addColumn("string", "Country");
data.addColumn("number", "Population");
data.addColumn("date", "Last census");
```

## 15: Which column types does a DataTable accept?

The main types are `"string"`, `"number"`, `"boolean"`, `"date"`, `"datetime"`, and `"timeofday"`. A `"date"` cell takes a JavaScript `Date`, and a `"number"` cell takes a number. Charts use the type to choose axes and to decide how to sort and format values, so a number stored in a string column is drawn as text.

## 16: How do you add rows to a DataTable?

Use `addRow` for one row or `addRows` for several. Each row is an array with one entry per column, in column order.

```ts
const data = new google.visualization.DataTable();
data.addColumn("string", "Country");
data.addColumn("number", "Population");
data.addRows([
  ["Georgia", 3.7],
  ["Portugal", 10.6],
]);
```

## 17: What is the difference between addRow and addRows?

`addRow` appends a single row and returns its index. `addRows` appends many rows in one call, which is faster and shorter than a loop of `addRow` calls. `addRows` also accepts a number, which creates that many empty rows so you can fill them later with `setCell` or `setValue`.

## 18: What does google.visualization.arrayToDataTable do?

It converts a plain two-dimensional JavaScript array into a DataTable in one step. The column types are inferred from the first data row. Use it for small static data sets. For data that you build up or change, a manual DataTable gives more control over column types.

## 19: Which row must arrayToDataTable treat as headers?

By default the first row is treated as column headers. Each header becomes a column label, and the remaining rows become data. If your array has no header row, pass `false` as the second argument.

```ts
const withHeaders = google.visualization.arrayToDataTable([
  ["Year", "Visits"],
  [2024, 120],
  [2025, 160],
]);

const noHeaders = google.visualization.arrayToDataTable(
  [
    [2024, 120],
    [2025, 160],
  ],
  false,
);
```

## 20: How do you draw a ColumnChart?

Create the chart with its container element, then call `draw` with a DataTable and an options object. Charts are created with `new`, and the container must have a size, either from CSS or from the `width` and `height` options.

```ts
const chart = new google.visualization.ColumnChart(
  document.getElementById("visits") as HTMLElement,
);
chart.draw(data, { title: "Visits per year", height: 320 });
```

## 21: How do you draw a PieChart?

Create a `PieChart` with its container and pass a table with one string column for labels and one number column for values. Options such as `is3D` and `pieHole` change the look, and `pieHole` takes a value between 0 and 1 for a donut.

```ts
const pie = new google.visualization.PieChart(
  document.getElementById("share") as HTMLElement,
);
pie.draw(data, { title: "Market share", pieHole: 0.4 });
```

## 22: How do you pass options when you draw a chart?

Options are a plain object that you pass as the second argument to `draw`. Each chart type has its own typed options interface in `@types/google.visualization`, for example `ColumnChartOptions` and `LineChartOptions`, so the editor shows which keys each chart accepts. Options are not merged between draws, so pass the full object each time you redraw, or use `setOptions` on a ChartWrapper.

## 23: How do you set a chart title and axis titles?

Set `title` for the chart, and set `hAxis.title` and `vAxis.title` for the horizontal and vertical axes. The axis objects are typed as `ChartAxis` in the typings.

```ts
chart.draw(data, {
  title: "Monthly sales",
  hAxis: { title: "Month" },
  vAxis: { title: "Units sold" },
});
```

## 24: How do you set the width and height of a chart?

Set `width` and `height` in the options in pixels, or size the container element with CSS and omit those options. A chart without a width or height is sized to its container, so a container with no height draws nothing visible. Most teams size the container with CSS and let the chart fill it.

## 25: How do you show or hide the legend and move it?

Use the `legend` option. Set `legend: "none"` to hide it, or pass an object such as `{ position: "bottom" }` to move it. Pie charts accept the same option shape in their own typing, `PieChartLegend`.

```ts
chart.draw(data, { legend: { position: "bottom" } });
chart.draw(data, { legend: "none" });
```

## 26: How do you draw a LineChart with several series?

Put one column per series after the x-axis column. Each extra number column becomes a line in the legend. The chart reads the series names from the column labels.

```ts
const data = google.visualization.arrayToDataTable([
  ["Day", "Clicks", "Signups"],
  ["Mon", 340, 40],
  ["Tue", 410, 55],
  ["Wed", 390, 48],
]);
new google.visualization.LineChart(container).draw(data, {
  curveType: "function",
});
```

## 27: What does a ScatterChart need as input?

A scatter chart needs two number columns, one for each axis, and it can take extra columns for tooltips and color. The first column is the x value and the second is the y value. Because each point is plotted on both axes, the x column must be a number, not a string.

## 28: What is the AreaChart and how is it different from a LineChart?

An `AreaChart` uses the same data layout as a `LineChart`, but it fills the space between each line and the axis. It is useful for showing totals that stack or overlap. Set `isStacked: true` to stack the series, or `isStacked: "percent"` to stack them as shares.

## 29: What is a BarChart and how is it different from a ColumnChart?

A `BarChart` draws horizontal bars, with categories on the vertical axis. A `ColumnChart` draws vertical columns, with categories on the horizontal axis. Use a bar chart when the category labels are long, because they are easier to read on the vertical axis.

## 30: How do you read a value from a DataTable?

Call `getValue(rowIndex, columnIndex)` for the raw value, and `getFormattedValue` for the string the chart displays. Both take zero-based indexes. Use the raw value for logic, and the formatted value only for display.

```ts
const raw = data.getValue(0, 1);
const shown = data.getFormattedValue(0, 1);
```

## 31: What does getNumberOfRows and getNumberOfColumns return?

They return the count of rows and columns in the table. They are useful in loops that read a whole table, because the row count does not include the header. Combine them with `getColumnLabel` to build a list of series names.

```ts
for (let row = 0; row < data.getNumberOfRows(); row++) {
  console.log(data.getValue(row, 0), data.getValue(row, 1));
}
```

## 32: How do you sort a DataTable?

Call `sort` with a column index or with an object that names the column and the direction. Sorting changes the table in place, so clone it first if you need the original order. Sorting a table does not change the chart's own axis ordering, so sort the data before you draw.

```ts
const sorted = data.clone();
sorted.sort([{ column: 1, desc: true }]);
```

## 33: What is a DataView and when do you use one?

A `DataView` is a read-only window onto a DataTable. It can hide columns, choose rows, or reorder columns without copying the data. Charts accept a DataView anywhere they accept a DataTable, so you can change what a chart shows without rebuilding the source table.

## 34: How do you hide columns with a DataView?

Create the view from the table and call `hideColumns` with the zero-based column indexes to hide. The chart then draws the view, and the underlying table keeps every column.

```ts
const view = new google.visualization.DataView(data);
view.hideColumns([2]);
chart.draw(view, { title: "Visits without signups" });
```

## 35: What is ChartWrapper?

`ChartWrapper` is a spec object that holds the chart type, container, data, options and query, and draws the chart. It loads the packages it needs on its own, so you can skip the `packages` list when you use it. It also gives you one place to change the query or the data and redraw.

## 36: How do you draw a chart with ChartWrapper?

Pass the spec to `new google.visualization.ChartWrapper` and call `draw`. The `chartType` field is the name of the chart class, such as `"LineChart"`.

```ts
const wrapper = new google.visualization.ChartWrapper({
  chartType: "LineChart",
  containerId: "trend",
  dataTable: data,
  options: { title: "Trend", height: 300 },
});
wrapper.draw();
```

## 37: How do you read the underlying chart object from a ChartWrapper?

Call `getChart()` after the chart has drawn. It returns the chart instance, or `null` if the wrapper has not drawn yet. Use it to attach listeners or to call methods on the concrete chart class, such as `getSelection` or `getImageURI`. The typings type the return value as the base chart class, which does not declare `getImageURI`, so cast to the specific class you drew.

```ts
const chart = wrapper.getChart();
if (chart) {
  google.visualization.events.addListener(chart, "ready", () => {
    const image = (chart as google.visualization.ColumnChart).getImageURI();
    console.log(image.slice(0, 30));
  });
}
```

## 38: What is the ready event and when do you use it?

The `ready` event fires when a chart has finished drawing and can accept method calls. Use it before you call chart methods such as `setSelection` on a chart that was just created, or before you hide a loading spinner. Attach the listener before you call `draw`, because the event can fire during the draw.

## 39: How do you listen to the select event?

Attach a listener with `google.visualization.events.addListener`, then read the selection with `getSelection`. The selection is an array of objects with `row`, `column`, or both, and `row` is `null` when a legend item is selected.

```ts
google.visualization.events.addListener(chart, "select", () => {
  const [first] = chart.getSelection();
  if (first?.row != null) {
    console.log("Row", first.row, "selected");
  }
});
```

## 40: What is a TableChart and what does it do?

The `Table` class draws a data grid with sortable columns, optional paging, and optional HTML cells. It lives in the `table` package. Tables are the usual companion to a chart, because they let users read exact values that a chart can only approximate.

## 41: How do you enable paging in a Table?

Set `page: "enable"` and `pageSize` in the options. The table then shows a pager below the rows. The typings also expose `startPage` for the first visible page.

```ts
new google.visualization.Table(container).draw(data, {
  page: "enable",
  pageSize: 25,
  width: "100%",
});
```

## 42: What is GeoChart?

`GeoChart` draws regions on a map, such as countries or US states, and colors each region from a number column. It is part of the `geochart` package. The first column holds the region code or name, and the second holds the value.

## 43: What does the geochart package require?

The `geochart` package is loaded like any other: list it in `packages` when you call `google.charts.load`. The chart selects its region with the `region` option, for example `"world"`, `"150"` for Europe, or an ISO country code such as `"GE"`. The `displayMode` option switches between regions, markers, and text.

```ts
google.charts.load("current", { packages: ["geochart"] });
```

## 44: What is the Map chart and what key does it need?

The Map chart is a Google map embedded in a chart, and it is loaded with the `map` package. It needs your own Maps API key, which you pass in the `mapsApiKey` option of `google.charts.load` next to the `packages` list. Do not copy an example key from the docs. Restrict your key to your own domains in the Google Cloud console, because the key is visible in the page source.

```ts
google.charts.load("current", { packages: ["map"], mapsApiKey: apiKey });
```

## 45: How do you clear a chart?

Call `clearChart()` on the chart instance. It removes the drawn chart from its container, which helps when a component unmounts or when you want to show a message in the same element. The `clearChart` method is on the chart classes that extend `ChartBaseClearable` in the typings, such as `Table` and `Calendar`.

## 46: What is the Sankey chart?

A Sankey chart shows flows between nodes, where the width of each link is proportional to its value. You give it three columns: a source, a target, and a weight. It is in the `sankey` package, and it suits flows such as budgets, traffic paths, or energy use.

## 47: What is the OrgChart?

`OrgChart` draws a tree of nodes with parent and child links. Each row has a node id, a parent id, and an optional tooltip. It is best for hierarchies such as company structures, and it can get hard to read with very wide trees.

## 48: What is the Timeline chart?

The `Timeline` class draws bars on a time axis, with one row for each event and a label for each bar. It is useful for project plans, history views, and schedules. Its options include the colors of the bars and the label style used for each row.

## 49: What is the Calendar chart?

The Calendar chart shows daily values in a grid laid out like a calendar, one cell per day. It suits activity over a year, such as commits or sales by day. It takes a date column and a number column, and each cell's color follows the number.

## 50: What does a Histogram chart show?

A Histogram groups numbers into buckets and draws one bar for each bucket, showing how often each range occurs. You pass the raw values in one number column, and the chart computes the buckets, so you do not need to pre-count. Use it for distribution checks such as response times or ages.

# Moderate Questions (51-100)

## 51: How do you make a chart respond to window resizes?

Google Charts does not watch its container for size changes. Listen for the window `resize` event, debounce it, and call `draw` again. Redraw with the same data and options so the chart fits the new size. Debouncing matters because a resize can fire dozens of times a second.

```ts
let timer: number | undefined;
window.addEventListener("resize", () => {
  window.clearTimeout(timer);
  timer = window.setTimeout(() => chart.draw(data, options), 150);
});
```

## 52: How do you redraw a chart without recreating it?

Call `draw` again on the same chart instance with new data or options. The chart updates in place, and it keeps the same container. Creating a new chart object on every update leaves the old one's listeners attached and adds to memory use, so reuse the instance wherever you can.

## 53: How do you avoid redundant draws when data arrives in several steps?

Batch the changes into one `DataTable` and call `draw` once. Each draw re-renders the whole chart, so drawing after every row of a stream is slow. If data streams in continuously, buffer the updates and draw on a timer, or use `refreshInterval` on a ChartWrapper that reads from a query.

## 54: How do you load data from a Google Sheet?

Build a `google.visualization.Query` with the sheet's `gviz/tq` URL, then send it and draw the table from the response. The sheet has to be shared so that the charts can read it, for example as "Anyone with the link". Use the `gid` parameter to select a tab, and `headers` to set how many rows are column labels.

```ts
const url =
  "https://docs.google.com/spreadsheets/d/SHEET_ID/gviz/tq?gid=0&headers=1";
const query = new google.visualization.Query(url);
query.setQuery("select A, sum(B) group by A");
query.send((response) => {
  if (response.isError()) {
    console.error(response.getMessage(), response.getDetailedMessage());
    return;
  }
  new google.visualization.ColumnChart(container).draw(
    response.getDataTable(),
    { height: 400 },
  );
});
```

## 55: What is google.visualization.Query and how do you send one?

`Query` is the client that sends a request to a data source and hands back a `QueryResponse`. You create it with the data source URL, optionally set a query with `setQuery`, and then call `send` with a callback. The callback receives the response, which you check with `isError` before you read the table.

## 56: What is the tq parameter?

`tq` is the URL parameter that carries the query text, written in the Google Visualization query language. The `Query` class adds it for you when you call `setQuery`, but when you build the URL by hand you must URL-encode the query. For example, `encodeURIComponent("select A, B")` gives the value to put after `tq=`.

## 57: What is the query language and what are its clauses?

It is a SQL-like language for selecting, filtering and reshaping data on the server side before the chart receives it. The clauses are `SELECT`, `WHERE`, `GROUP BY`, `PIVOT`, `ORDER BY`, `LIMIT`, `OFFSET`, `LABEL`, `FORMAT` and `OPTIONS`. The clauses are optional, but they must appear in that order.

## 58: How do you write a GROUP BY query with aggregation?

Group by the key column and aggregate every other column in the select list. The aggregates are `avg`, `count`, `max`, `min` and `sum`. A column that is neither grouped nor aggregated is an error.

```ts
query.setQuery("select region, sum(revenue), avg(revenue) group by region");
```

## 59: What do WHERE, ORDER BY and LIMIT do in the query language?

`WHERE` filters rows with comparisons, `and`, `or`, `not`, `is null`, and text operators such as `contains`, `starts with`, and `matches`. `ORDER BY` sorts the result with `asc` or `desc`. `LIMIT` caps how many rows come back, which keeps charts small when the source sheet is large.

```ts
query.setQuery("select A, B where B > 100 order by B desc limit 10");
```

## 60: What is the PIVOT clause?

`PIVOT` turns the distinct values of one column into new columns, and it implies an aggregation for the value column. It is the query-side version of a cross-tab. Use it when a chart needs one series per category, for example one line per region drawn from long-format sales rows.

```ts
query.setQuery("select A, sum(C) group by A pivot B");
```

## 61: What are OFFSET and LABEL in the query language?

`OFFSET` skips leading rows, and it runs before `LIMIT`, so `offset 10 limit 10` returns the second page of ten rows. `LABEL` sets the display label of a column in the result, for example `label dept 'Department'`. Labels change what the chart and table show, not the column ids used in later queries.

## 62: What is the FORMAT clause?

`FORMAT` applies a pattern to a column's values, such as `format salary '#,##0.00'`. The patterns are ICU patterns for numbers, dates and booleans. Formatting in the query affects the formatted value the chart shows, so keep the raw values for calculations on the client.

## 63: How do you refresh a chart on an interval?

Set `refreshInterval` on the ChartWrapper, in seconds. The wrapper then re-runs its query at that rate and redraws. Pick an interval that matches how often the sheet changes, because every refresh is a request to Google's servers.

```ts
const wrapper = new google.visualization.ChartWrapper({
  chartType: "Table",
  containerId: "live",
  dataSourceUrl: url,
  query: "select A, B limit 50",
  refreshInterval: 60,
});
wrapper.draw();
```

## 64: How do you handle an error response from a data source?

Check `response.isError()` in the callback before you read the data. When it is true, read `getMessage` for the short error code and `getDetailedMessage` for a longer description. Show a message to the user in the chart's container, because the chart will not draw when the query fails.

## 65: How do you show a chart whose data source is a URL instead of a DataTable?

Set `dataSourceUrl` on the ChartWrapper, and the wrapper sends the query and draws the result itself. This keeps the page code short, because you do not handle the response yourself. The trade-off is that you lose direct access to the response, so use `Query` when you need to inspect or transform the data first.

## 66: What is a Dashboard and how does it differ from separate charts?

A `Dashboard` groups charts and controls that share one data source. When a control changes, every bound chart updates together, without you writing the event wiring yourself. Separate charts each take their own data and do not respond to each other, so use a dashboard when one filter should drive several views.

## 67: How do you bind a control to a chart in a Dashboard?

Create the dashboard with its container, create the controls and charts as wrappers, then call `bind` with the control and the chart, and finally call `draw` with the shared DataTable. `bind` takes a single wrapper or an array on each side.

```ts
const dashboard = new google.visualization.Dashboard(
  document.getElementById("dashboard") as HTMLElement,
);
dashboard
  .bind(rangeFilter, lineChart)
  .bind(categoryFilter, [lineChart, tableChart]);
dashboard.draw(data);
```

## 68: What is a ControlWrapper?

A `ControlWrapper` is a spec object for a control, such as a slider or a picker, that changes what a chart shows. You set its `controlType`, a `containerId`, and the `options` that name the filter column. The controls need the `controls` package, which you add to the `packages` list of `google.charts.load`.

## 69: What is a NumberRangeFilter?

It is a two-thumb numeric slider that filters rows to a low and high value. The column it filters must be a number. Its state holds `lowValue` and `highValue`, and you can set the bounds with `minValue` and `maxValue` in the options.

## 70: What is a CategoryFilter?

It is a picker that lets users choose one or more values from a list. Its state field is `selectedValues`, and the `values` option lists the choices. The `ui.allowMultiple` option turns on multiple selection, and `ui.allowNone` lets the user clear the selection.

## 71: What is ChartRangeFilter and what chart types can it sit on?

`ChartRangeFilter` is a range slider drawn beneath a chart, and it selects a span of the domain column. Its `ui.chartType` option accepts `AreaChart`, `LineChart`, `ComboChart`, or `ScatterChart`. The domain column must be continuous, such as a number or a date, so it cannot be a category name.

## 72: What does StringFilter's matchType do?

`StringFilter` is a text input that filters rows by a string. The `matchType` option is `"exact"`, `"prefix"`, or `"any"`. Set `caseSensitive` when case matters, and `ui.realtimeTrigger` to filter while the user types instead of on Enter.

## 73: What is the statechange event on a ControlWrapper?

It fires when the user changes the control, and the handler reads the new values with `getState`. This is the place to react to a filter outside the dashboard's own binding, such as updating the URL. `ChartRangeFilter` adds an `inProgress` flag during a drag, so you can skip work until the drag ends.

```ts
google.visualization.events.addListener(rangeFilter, "statechange", () => {
  const state = rangeFilter.getState() as {
    lowValue: number;
    highValue: number;
  };
  console.log(state.lowValue, state.highValue);
});
```

## 74: How do you update a control programmatically?

Call `setState` with the new state object, or `setOption` for an option, and then call `draw` on that control so its UI shows the change. The docs describe `draw` on a control as the step that renders it, so make the call after every programmatic change.

## 75: How do you use a DataView inside a Dashboard?

Pass a DataView to `dashboard.draw` in place of a DataTable. This lets you hide helper columns or limit the rows that every bound control and chart sees, without changing the underlying table. Build the view once and redraw the dashboard with it when the table changes.

## 76: How do you format numbers with NumberFormat?

Create a `NumberFormat` with options such as `prefix`, `suffix`, `fractionDigits`, `groupingSymbol`, and `decimalSymbol`, then call `format(data, columnIndex)`. The formatter changes the formatted values in that column of the DataTable, not the raw numbers. Call it once per column, because each call takes a single column index.

```ts
const money = new google.visualization.NumberFormat({
  prefix: "$",
  fractionDigits: 2,
});
money.format(data, 1);
```

## 77: How do you format dates with DateFormat?

Use `DateFormat` with either `formatType` (`"short"`, `"medium"`, or `"long"`) or a `pattern`, but not both. Set `timeZone` when the chart must show a fixed zone instead of the viewer's. Apply it to the date column before you draw.

```ts
const dates = new google.visualization.DateFormat({
  formatType: "medium",
  timeZone: 0,
});
dates.format(data, 0);
```

## 78: What is BarFormat?

`BarFormat` adds a small inline bar to each cell so that values in a table can be compared at a glance. Its options include `min`, `max`, `base`, `colorPositive`, `colorNegative`, `drawZeroLine`, and `showValue`. It works on number columns in a Table chart.

## 79: What is ColorFormat and how do you add ranges?

`ColorFormat` colors cell text or background based on value ranges. Call `addRange(from, to, color, bgcolor)` for a fixed color or `addGradientRange` for a gradient between two colors, then call `format` on the column. Ranges are checked in the order you add them, so put the most specific range first.

```ts
const colors = new google.visualization.ColorFormat();
colors.addRange(-100, 0, "red", "#ffffff");
colors.addRange(0, 100, "green", "#ffffff");
colors.format(data, 2);
```

## 80: What is ArrowFormat?

`ArrowFormat` shows an up or down arrow next to each value, compared against a `base` value. Values above the base get an up arrow, values below get a down arrow, and values equal to the base get no arrow. It suits KPI tables where direction matters more than the exact number.

## 81: What is PatternFormat?

`PatternFormat` builds a new string column by merging other columns into a pattern. The pattern contains `{#}` placeholders, and you pass the source column indexes to `format` in order. It is a simple way to show a name and a value together in one cell, such as "Tbilisi (1.2M)".

```ts
const pattern = new google.visualization.PatternFormat("{0} ({1})");
pattern.format(data, [0, 1], 2);
```

## 82: How do you apply formatters before drawing?

Run each formatter on the DataTable after you fill it and before you draw. The formatters mutate the table's formatted values, so a formatter that runs after the draw does not update the chart. Formatters accept only a DataTable, not a DataView, so format the table itself.

## 83: How do you combine different series types in one chart?

Use a `ComboChart` and set the default with `seriesType`, then override individual series with the `series` option. The `series` option takes a map keyed by the series index.

```ts
new google.visualization.ComboChart(container).draw(data, {
  seriesType: "bars",
  series: { 1: { type: "line" } },
  title: "Revenue and margin",
});
```

## 84: How do you add a trendline?

Set the `trendlines` option on a chart such as `ScatterChart` or `LineChart`, using the index of the series. The value is an object whose keys are series indexes, and each entry can set the trendline type and a label. Use it for quick linear fits when you do not need a statistics library.

```ts
scatter.draw(data, {
  trendlines: { 0: { type: "linear", showR2: true } },
});
```

## 85: How do you attach event listeners and remove them later?

Use `google.visualization.events.addListener`, which returns a listener handle. Pass that handle to `removeListener` when the component goes away. Keeping the handle is what lets you clean up, and without it listeners can keep running after the chart has been removed.

```ts
const handle = google.visualization.events.addListener(
  chart,
  "select",
  onSelect,
);
// later
google.visualization.events.removeListener(handle);
```

## 86: What is addOneTimeListener?

It works like `addListener`, but the handler runs only on the first matching event and is then removed. Use it for the `ready` event when you need to run code once after the first draw, such as hiding a spinner. Use `addListener` for events that repeat, like `select`.

## 87: How do you read or set the current selection on a chart?

Call `getSelection()` to read the selected items, and `setSelection([{ row, column }])` to set them from code. `getSelection` returns an array of `{row, column}` objects, and `setSelection` accepts the same shape. Pass `null` or an empty array to clear the selection.

```ts
chart.setSelection([{ row: 2, column: null }]);
```

## 88: How do you set colors for series?

Use the `colors` option, which takes an array of color strings in series order. Each series uses the next color in the array, and the array wraps around if there are more series than colors. For a single series that needs a special color, use `series` with a per-series `color` setting.

```ts
chart.draw(data, { colors: ["#1f77b4", "#ff7f0e", "#2ca02c"] });
```

## 89: How do you add annotations to a chart?

Use the `annotations` option, which is typed as `ChartAnnotations` in the typings, to add text, boxes, and stems to specific points. Annotations are a good fit for marking a release date or an outage on a time series. Keep the text short, because long annotations overlap the data.

## 90: How do you show HTML in a tooltip?

There are two ways. You can set `isHtml: true` in the chart's tooltip option, or you can mark a tooltip column with `p: { html: true }` and supply the markup as that column's values. Either way the markup is rendered as HTML, so only use it with text you control, and escape or sanitize any user-supplied value before it goes in. The safe mode described in the next question applies sanitization for you.

```ts
data.addColumn({ type: "string", role: "tooltip", p: { html: true } });
```

## 91: Why does safeMode matter for tooltips and labels?

Safe mode sanitizes user-supplied HTML in charts and tooltips by stripping unsafe elements and attributes. It was added in version 47. Without it, a label that comes from user input can carry script-like markup into the page. Enable it when any part of the chart text comes from outside your code.

## 92: What is google.charts.safeLoad?

`google.charts.safeLoad` loads the packages in safe mode and always uses the `current` version. Use it when the chart shows untrusted text and you want the sanitization without setting the mode yourself. Because it fixes the version, you cannot pin a numbered release with it.

```ts
await google.charts.safeLoad({ packages: ["corechart"] });
```

## 93: What does dataTableToCsv do?

It converts a DataTable or DataView to a CSV string, which you can offer as a download. Use it for export buttons so that users can take the chart's data into a spreadsheet. The function uses the table's values, so format the table first if you want the export to match the display.

```ts
const csv = google.visualization.dataTableToCsv(data);
const blob = new Blob([csv], { type: "text/csv" });
```

## 94: How do you export a chart as an image?

Call `getImageURI()` on the chart instance, after it has drawn. It returns a data URI of a PNG image that you can put in an `<a download>` link or send to a server. The image is only as current as the last draw, so redraw first if the data changed.

## 95: How do you set fonts for a chart?

Use `fontName` and `fontSize` in the options at the top level, which affect all text, or in the `titleTextStyle` and `hAxis.textStyle` objects for one part. The `fontName` option is typed in the common chart options and works the same way in most chart classes. Match the font to your site's font stack so the chart does not look out of place.

## 96: How do you set a consistent theme across charts?

Keep one shared options object for colors, font and background, and spread it into each chart's options. Shared settings are easier to change later than settings copied into each call. Put the theme next to your other design tokens.

```ts
const theme = {
  colors: ["#2563eb", "#16a34a", "#f59e0b"],
  fontName: "Inter, sans-serif",
  backgroundColor: "transparent",
};
chart.draw(data, { ...theme, title: "Revenue" });
```

## 97: How do you load Google Charts lazily when a chart scrolls into view?

Watch the chart container with an IntersectionObserver, and load the loader script the first time the container is visible. Cache the promise from `google.charts.load` so that every chart waits on the same load. This keeps the loader out of the first page load for pages where the charts sit below the fold.

## 98: How do you test code that uses google.visualization?

Mock the global `google` object in your test setup, because the real loader fetches from Google and needs a browser. Replace `google.charts.load` with a function that calls its callback right away, and stub the chart classes so that `draw` records its arguments. Assert on the recorded data and options rather than on the rendered SVG.

```ts
globalThis.google = {
  charts: {
    load: () => Promise.resolve(),
    setOnLoadCallback: (fn: () => void) => fn(),
  },
  visualization: {
    DataTable: class {},
    ColumnChart: class {
      draw() {}
    },
  },
} as unknown as typeof google;
```

## 99: What happens when the loader script fails to load?

The `google` global may never appear, so any code that calls it throws a reference error. Add an `onerror` handler to the script tag, or set a timeout around the load promise, and show a fallback such as a table or a message. Charts from Google depend on network access, so plan for blocked or offline visitors.

## 100: What are Material charts and how do they differ from Classic charts?

Material charts are a newer style of the core charts. A Material column or bar chart loads the `bar` package instead of `corechart`, and it is created with `google.charts.Bar` rather than `ColumnChart`. Options must be converted first with `google.charts.Bar.convertOptions`, which also unlocks presets such as `hAxis.format`. Google's docs describe Material charts as beta, and they say many Classic options are not available in them yet, so check each option before you switch a page over. The Material bar chart also draws horizontal bars with the `bars` option, and Top-X axes exist only for Material charts. Material charts do not work in old versions of Internet Explorer.

```ts
// @types/google.visualization does not declare the Material classes, so read them from the namespace.
const material = google.charts as any;
google.charts.load("current", { packages: ["bar"] });
google.charts.setOnLoadCallback(() => {
  const chart = new material.Bar(container);
  chart.draw(
    data,
    material.Bar.convertOptions({ title: "Sales", bars: "horizontal" }),
  );
});
```

# Advanced Questions (101-150)

## 101: Why can a ChartWrapper work without a packages list?

A ChartWrapper knows which chart class it draws, so it loads the package that class needs when it is used. The page can still list packages explicitly, and that is the clearer choice on pages with several charts. A Dashboard is different: its controls live in the `controls` package, so that package must be named in the loader call.

## 102: Should you pin a numbered version or use current in production?

Use `current` when you want fixes and new chart features without changes to your code, and accept that a release may change how a chart looks. Pin a numbered version when visual changes are expensive to review, such as on a regulated report or a client dashboard. Pinning trades updates for predictability, so schedule time to test a newer number every few months.

## 103: What is the risk of the upcoming channel in production?

`upcoming` is the release that is still in testing, so it can change option names, default colors, or behavior before it ships as current. Google recommends testing against it to catch issues early, not serving it to real users. Use it in a staging environment that mirrors production, and compare the output with the pinned version.

## 104: What happens when a frozen version is retired?

Google's docs say numbered versions will likely stay available, but some may be retired for security reasons, and support for frozen versions is limited. A page that pins an old number can stop loading or start showing a security notice. Keep the pinned number in one place, and check the release notes before each planned upgrade.

## 105: What does Content Security Policy need for Google Charts?

The loader is served from `www.gstatic.com`, so a strict `script-src` must allow that host. Charts also draw inline SVG and may set inline styles, so check your policy's `style-src` rules against the console errors you see on a test page. The docs I checked for this answer do not list a complete CSP recipe, so verify the exact directives in a browser with the policy enabled before you ship.

```http
Content-Security-Policy: script-src 'self' https://www.gstatic.com; connect-src 'self' https://docs.google.com
```

## 106: What should you check in the terms before you use Google Charts commercially?

The Chart Tools page says that using the API means accepting its terms together with the Google APIs Terms of Service. Read the current versions of those terms for your use case, because the Chart Tools terms page I checked was last modified years ago and does not cover usage limits or attribution in detail. Ask legal to confirm the points that matter for your product, such as data handling and any limits on commercial use.

## 107: What does safe mode cover, and what does it not cover?

Safe mode sanitizes user-supplied HTML in chart text and tooltips by removing unsafe elements and attributes. It does not make your page safe by itself, because your own markup, your data endpoints, and any custom HTML you add around the chart are still your responsibility. Treat it as a defense layer, and still escape values you insert into the page yourself.

## 108: Why is unsanitized HTML in labels a security risk?

Chart labels, tooltips and table cells can render markup, so a value such as `<img src=x onerror=...>` from a spreadsheet or an API becomes script in your page. This is a cross-site scripting bug, and it can come from data that other people edit, such as a shared Google Sheet. Keep HTML off unless you need it, and never trust cell text from outside your app.

## 109: How do you sanitize labels before you use them in a chart?

Escape the characters `& < > " '` before you put text into an HTML string, and prefer plain text cells whenever the chart allows them. For tooltips, use safe mode so the library strips unsafe markup as well. Keep the escaping function in one module so every chart uses the same rule.

```ts
function escapeHtml(value: string): string {
  return value
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;")
    .replace(/'/g, "&#39;");
}
```

## 110: How do you handle large data sets with Google Charts?

Move the work to the query: filter with `WHERE`, aggregate with `GROUP BY`, and cap the output with `LIMIT`, so the browser receives only the rows the chart shows. Each extra point adds to the SVG the chart builds, which slows drawing and interaction. Pre-aggregate on the server when the source has many thousands of rows.

## 111: What do the OPTIONS no_format and no_values clauses do?

`no_format` drops the formatted string values from the response, and `no_values` drops the raw values. Using them shrinks the payload when you need only one kind of value, for example when the chart shows labels from the formatted text and never reads the numbers. Check that the chart does not need the dropped values before you use them.

```ts
query.setQuery("select A, sum(B) group by A options no_format");
```

## 112: When should you use a DataView instead of a new DataTable?

Use a DataView when the change is a filter or a column choice, because it wraps the existing table without copying rows. Build a new DataTable when the data itself changes, such as when new rows come from a server. Creating many large tables for each filter change costs more memory than a view that reads the same data.

## 113: How do you stop overlapping requests from a Query?

Call `abort()` on the previous Query before you start a new one, or keep one Query and change its text with `setQuery`. Without this, a slow response can arrive after a newer one and overwrite the chart with stale data. Pair it with `setTimeout` on the Query, which the typings expose, so that a hung request does not block the page.

```ts
let current: google.visualization.Query | undefined;
function load(sql: string) {
  current?.abort();
  current = new google.visualization.Query(url);
  current.setTimeout(10);
  current.setQuery(sql);
  current.send((response) => {
    if (!response.isError()) {
      new google.visualization.Table(container).draw(response.getDataTable());
    }
  });
}
```

## 114: What is the difference between ChartWrapper refreshInterval and Query setRefreshInterval?

Both re-run a query on a timer. The ChartWrapper version also redraws the chart, while a bare Query only delivers responses to your callback. Choose the wrapper for a chart that should update itself, and the Query when your code needs to transform each response first. Either way, clear the timer when the component unmounts.

## 115: How do you order work after a Dashboard draw?

Attach the `ready` and `error` listeners before you call `draw`, then run follow-up work from `ready`. The dashboard fires `ready` again after each control-driven refresh, so code in that listener should be idempotent. Use `addOneTimeListener` for setup that should run only once.

## 116: How do you clean up charts in a single page app?

When the component unmounts, remove each listener with `removeListener`, call `clearChart()` on charts that support it, and drop the references to the wrappers. Empty the container element too, so that no SVG from the old chart stays in the DOM. Skipping this leaks listeners on every route change.

## 117: Why does redrawing many times increase memory use?

Each chart keeps its internal state and event handlers, so creating a new chart object on every update builds up objects that the garbage collector cannot free while listeners still point at them. Reuse one instance per container, redraw it with `draw`, and remove listeners you added. Measure with the browser's heap snapshot if you suspect a leak.

## 118: How accessible are Google Charts?

Charts render as SVG, and the library adds some text for screen readers, but a chart alone does not describe its findings. Put a short text summary above or below each chart, and offer the same data in a Table chart or a native HTML table for users who cannot read the graphic. Check the contrast of the colors in the `colors` option against your background.

## 119: How do you test charts in a real browser?

Mocks confirm that your code calls the right methods, but they miss rendering problems. Use an end to end tool such as Playwright, wait for the `ready` event or for an SVG element inside the container, and then assert on the visible output. Keep the real loader out of unit tests, because it needs network access.

## 120: Can you render Google Charts on the server?

Not with the loader from `gstatic.com`, because the library needs a browser DOM and a network connection to Google to run. For server output, render the chart in a headless browser, or use a different charting library that can produce images on the server. In frameworks with server rendering, load the chart only in a client effect so the server never runs `google.charts.load`.

## 121: How do you use Google Charts inside React without a wrapper package?

Load the loader once, then draw inside a `useEffect` that targets a ref, and clean up in the effect's return function. The pattern below avoids a wrapper dependency and keeps the chart in step with the data.

```tsx
import { useEffect, useRef } from "react";

export function ColumnChartView({ rows }: { rows: [string, number][] }) {
  const ref = useRef<HTMLDivElement>(null);

  useEffect(() => {
    let chart: google.visualization.ColumnChart | undefined;
    let cancelled = false;

    google.charts.load("current", { packages: ["corechart"] });
    google.charts.setOnLoadCallback(() => {
      if (cancelled || !ref.current) return;
      const data = new google.visualization.DataTable();
      data.addColumn("string", "Label");
      data.addColumn("number", "Value");
      data.addRows(rows);
      chart = new google.visualization.ColumnChart(ref.current);
      chart.draw(data, { height: 320 });
    });

    return () => {
      cancelled = true;
      chart?.clearChart();
    };
  }, [rows]);

  return <div ref={ref} />;
}
```

## 122: When should you choose another charting library over Google Charts?

Choose a library that ships in your bundle, such as ECharts or Chart.js, when the page must work offline, when a strict CSP blocks external scripts, or when you need fine control over the rendering. Google Charts suits quick, standard charts, map visuals, and Sheets-backed reports. Compare the two on the chart types you need and on how much the external script affects load time.

## 123: How do date and time zone issues affect charts?

A `date` column stores a JavaScript `Date`, which is an instant in time, and charts display it in the viewer's local zone unless you set one. `DateFormat` with `timeZone` fixes the zone used for display. Convert data on the server to a known zone, and keep the date column type consistent, or the axes will look shifted by a day for some users.

## 124: How do you represent missing values in a DataTable?

Use `null` for a cell that has no value, not `undefined`, `0`, or an empty string, because `0` is a real value that will be plotted and an empty string breaks number columns. Check how the chosen chart draws gaps in the data, since some chart types connect points across a null and others leave a break. Confirm the look in a test page before you rely on it.

## 125: How do you localize numbers and dates in a chart?

Set the `language` option when you load the library, which changes built-in text. Then use `NumberFormat` with `decimalSymbol` and `groupingSymbol` for the separators your locale expects, and `DateFormat` for date patterns. Keep the data numeric and format only for display, so sorting and calculations stay correct.

## 126: How do you keep a Dashboard with many charts responsive?

Draw the dashboard once with a single shared DataTable, and keep the number of bound charts small enough that each control change stays quick. Filter in the query or in a DataView rather than redrawing from scratch. Test the slowest interaction with real data, because the cost shows up on the largest chart in the group.

## 127: How do you restrict a GeoChart to one region?

Set the `region` option to the code of the area you want, such as a country code or a continent number, and set `displayMode` to choose regions, markers, or text. A region code narrows the map, so the names in the first column must match the codes the chart expects. Check the codes against the GeoChart docs for the region you target.

## 128: What is AnnotationChart and when would you use it over a LineChart?

`AnnotationChart` draws a time series with a range selector beneath it and optional annotations on points. It fits long time series where users zoom and scroll, such as price history or server metrics. Its `allowHtml` option controls whether annotation text can carry markup, so keep that off unless you sanitize the text.

## 129: What data layout does a CandlestickChart expect?

It expects four number columns for open, low, high and close, in that order, after a label or date column. Each row draws one candle, which makes it a good match for financial price bars. Check the column order carefully, because swapped values draw a valid-looking but wrong chart.

## 130: How do BubbleCharts encode a third and fourth dimension?

A bubble chart takes a label column, then x and y number columns, and optionally a color column and a size column. The size column sets each bubble's area through the `sizeAxis` option, and the color column groups bubbles into series. Use it for three or four variables at once, and keep the bubble count small so overlap stays readable.

## 131: How do you build a TreeMap from hierarchical data?

A TreeMap takes rows of node name, parent name, and a size value, with the root's parent set to `null`. Each leaf's size sets its rectangle's area, and parents group their children. TreeMap suits part of a whole with many items, such as disk usage or budget categories.

```ts
const tree = google.visualization.arrayToDataTable([
  ["Node", "Parent", "Size"],
  ["Total", null, 0],
  ["Docs", "Total", 40],
  ["Images", "Total", 60],
]);
new google.visualization.TreeMap(container).draw(tree, { headerHeight: 20 });
```

## 132: What does a SteppedAreaChart show that an AreaChart does not?

It connects points with horizontal and vertical steps rather than straight diagonal lines, so each value holds until the next change. That matches data that changes at discrete times, such as a price list, a state, or a quota. An ordinary area chart would suggest a gradual change between readings that never happened.

## 133: What causes "Invalid data table format" errors?

The usual causes are a number column that receives a string, a date column that receives a plain string, or a row with fewer cells than columns. Google Charts also rejects a column whose type does not match the values in its cells. Build the table with explicit column types, and validate each row before `addRows` so the error points at the bad input.

## 134: Why does a chart draw nothing or draw at zero size?

A container with no height, or one inside an element with `display: none`, has zero size at draw time, so the chart is created with nothing to fill. Draw the chart once the container is visible, and redraw it when a tab or panel opens. A common pattern is to check the container's size in a `ResizeObserver` callback before calling `draw`.

## 135: Why does google.visualization come back undefined?

The loader has not finished, so you are calling the library before its callback or promise has resolved. Move the chart code into `setOnLoadCallback` or after `await google.charts.load`. The error also appears when the loader script fails to load, so check the network tab for `loader.js`.

## 136: How do you preserve a dashboard's state across redraws?

Read each control's state with `getState()` in a `statechange` listener and store it, then pass it back with `setState` after the dashboard redraws. This keeps filter positions when the data refreshes. Store the state in the URL or local state when users should keep their view after a reload.

## 137: How do you measure chart render time?

Record `performance.now()` before `draw`, and read the time when the `ready` event fires. Measure with the real data and the real container size, because a small test page hides the cost of large SVG output. Compare results on a slow device, since the rendering runs on the main thread.

## 138: How do you avoid mutating a shared DataTable used by several charts?

Give each chart a DataView or a cloned table when the chart changes the data. Calls such as `sort` and the formatters change the table in place, so a change made for one chart affects every chart that reads it. Keep one base table and derive views from it, which makes the source of each change clear.

## 139: How do you handle large tables with the Table chart?

Use `page: "enable"` with a sensible `pageSize`, and let the query do the filtering so the table holds only the rows it shows. Large in-memory tables slow sorting and drawing. For thousands of rows, paging on the server with `LIMIT` and `OFFSET` keeps the page responsive.

## 140: How do you migrate from the old google.load loader?

Replace the `google.load("visualization", ...)` call and the `jsapi` script with `google.charts.load` and `loader.js`, and move the packages list into the `packages` option. Before version 45, the loader could run only once and required explicit packages for ChartWrapper, so older code may depend on that. Test each chart after the change, because some options and maps changed between loaders.

```ts
// legacy loader, retired
google.load("visualization", "1", { packages: ["corechart"] });

// current loader
google.charts.load("current", { packages: ["corechart"] });
```

## 141: How do you pick between a Google Charts dashboard and an ECharts dashboard?

Choose Google Charts when the data lives in Google Sheets, the team wants built-in filters and a query language, and the page can rely on network access to Google. Choose ECharts when you need to bundle the library, render offline, customize chart internals, or handle very large datasets on the client. Build a short prototype with your real data in both before deciding.

## 142: How would you build a KPI dashboard from a Google Sheet with private data?

Load the sheet through `gviz/tq` with an OAuth access token that carries a read-only Sheets scope, so the sheet need not be public. Put the query in one ChartWrapper per tile, bind a DateRangeFilter to them in a Dashboard, and set a `refreshInterval` that matches how often the team edits the sheet. Keep the token out of public code, and refresh it before it expires.

## 143: How do you let a user connect a private sheet without granting broad access?

Use the Google Picker with the `drive.file` scope, so the user explicitly picks one file, and the app receives access only to that file. This avoids asking for access to every sheet in the account. The trade-off is an extra step in the user flow, and the picker needs its own setup in the Google Cloud console.

## 144: What privacy issues come with a public or link-shared sheet?

Anyone who has the link, or any visitor to a public sheet, can read the data the chart shows, and the chart's query is visible in the page's network traffic. Do not put private data behind a link-shared sheet, and do not rely on the query text to hide values. Use OAuth for sheets that must stay private.

## 145: How do you export a dashboard for a report or a print?

Export each chart with `getImageURI` after it draws, and combine the images with the tables' CSV from `dataTableToCsv` into a single report layout. For print, use CSS print rules to hide controls and set chart sizes that fit the page. Redraw the charts at print size before capturing, because the drawn size sets the image size.

## 146: Design a dashboard for 10,000 rows of sales data with filters. What do you do?

Keep the raw rows in a Google Sheet or a server endpoint, and let the query do the grouping by region and month with `GROUP BY` and `WHERE`, so the browser gets a few hundred rows at most. Bind a DateRangeFilter and a CategoryFilter to a Dashboard that shares one DataTable of the summary, and redraw on each filter change. Add a Table chart with paging for the detail view, and measure the render time on a mid-range laptop.

## 147: How do you handle timeouts and retries for data from a query?

Set a timeout with `setTimeout` on the Query, and treat a timed-out or errored response as a recoverable state. Retry with a short backoff, a limited number of attempts, and a visible message to the user. Do not retry in a tight loop, because the requests go to Google's servers.

## 148: How do you decide whether to use a numbered version or the upcoming channel for a team's test environment?

Run the test environment on `upcoming` to see changes early, and keep production on a pinned number or on `current`. Compare screenshots of the same dashboard on both channels, and file a bug with the chart's version when a difference matters. This keeps the test signal separate from what real users see.

## 149: How does the tqx protocol connect a custom data source to a chart?

A `Query` sends its settings in one `tqx` parameter, a semicolon-separated list such as `version:0.6;reqId:1;out:json`. The data source must echo the `reqId` in its response so the client can match the reply to its request, and it should ignore any properties it does not know. The response is a JSON object wrapped in a call to the handler named by `responseHandler`, and when that is omitted the handler is `google.visualization.Query.setResponse`. The object carries `status` (`ok`, `warning` or `error`), a `table` for `ok` and `warning`, and an `errors` array for `error`. Dates in the JSON are written as `Date(year, month, day, ...)` with zero-based months, so a data source that builds the JSON by hand must follow that format.

## 150: What would you check before you ship a page that uses Google Charts?

Check the loader version and pin it if the visuals must not change, confirm the CSP allows `www.gstatic.com`, and sanitize every label or tooltip that comes from outside. Confirm that the data source is shared with the right audience, test the page with the loader blocked and with a slow network, and verify the charts in a real browser at the sizes users will see. Record the decision and the pinned version in the project's notes so the next upgrade is planned.
