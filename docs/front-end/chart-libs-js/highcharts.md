# Highcharts Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 questions and answers about Highcharts: 50 easy, 50 moderate and 50 advanced. The answers target Highcharts 13 (the 13.1.x line of the `highcharts` npm package), and they cover the framework-free library, including Core, Stock, Maps, Gantt, modules, Boost, accessibility, exporting, styled mode and licensing. Code examples are TypeScript that loads the ES module build from `highcharts/esm/`.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Highcharts?](#1-what-is-highcharts)
- [2: Is Highcharts free to use?](#2-is-highcharts-free-to-use)
- [3: Which chart types ship in the core build?](#3-which-chart-types-ship-in-the-core-build)
- [4: How do you install Highcharts with npm?](#4-how-do-you-install-highcharts-with-npm)
- [5: How do you import Highcharts in an ES module project?](#5-how-do-you-import-highcharts-in-an-es-module-project)
- [6: What does Highcharts.chart do?](#6-what-does-highchartschart-do)
- [7: What happens if the container is missing or has no size?](#7-what-happens-if-the-container-is-missing-or-has-no-size)
- [8: What are the top-level keys of a Highcharts options object?](#8-what-are-the-top-level-keys-of-a-highcharts-options-object)
- [9: What is the series array?](#9-what-is-the-series-array)
- [10: How do you pass data to a series, and which formats are allowed?](#10-how-do-you-pass-data-to-a-series-and-which-formats-are-allowed)
- [11: How do you set a chart title and subtitle?](#11-how-do-you-set-a-chart-title-and-subtitle)
- [12: How do xAxis and yAxis work, and how do you set categories?](#12-how-do-xaxis-and-yaxis-work-and-how-do-you-set-categories)
- [13: What does chart.type do, and how is it different from series type?](#13-what-does-charttype-do-and-how-is-it-different-from-series-type)
- [14: How do you show or hide the legend?](#14-how-do-you-show-or-hide-the-legend)
- [15: How do you customize the tooltip?](#15-how-do-you-customize-the-tooltip)
- [16: What is the credits option, and can you hide it?](#16-what-is-the-credits-option-and-can-you-hide-it)
- [17: What is plotOptions, and how does it differ from the series options?](#17-what-is-plotoptions-and-how-does-it-differ-from-the-series-options)
- [18: How do you set series colors?](#18-how-do-you-set-series-colors)
- [19: What is Highcharts.setOptions for, and when should you avoid it?](#19-what-is-highchartssetoptions-for-and-when-should-you-avoid-it)
- [20: How do you replace data in a series after the chart is created?](#20-how-do-you-replace-data-in-a-series-after-the-chart-is-created)
- [21: What does chart.update do, and how is it different from creating a new chart?](#21-what-does-chartupdate-do-and-how-is-it-different-from-creating-a-new-chart)
- [22: How do you destroy a chart?](#22-how-do-you-destroy-a-chart)
- [23: How do you add a series at runtime?](#23-how-do-you-add-a-series-at-runtime)
- [24: How do you add or remove one point at a time?](#24-how-do-you-add-or-remove-one-point-at-a-time)
- [25: How do you show a pie or donut chart?](#25-how-do-you-show-a-pie-or-donut-chart)
- [26: How do you show and hide a loading indicator?](#26-how-do-you-show-and-hide-a-loading-indicator)
- [27: How does Highcharts respond to container size changes?](#27-how-does-highcharts-respond-to-container-size-changes)
- [28: How do you attach a ResizeObserver to a Highcharts chart?](#28-how-do-you-attach-a-resizeobserver-to-a-highcharts-chart)
- [29: What is the responsive option, and how do you use rules?](#29-what-is-the-responsive-option-and-how-do-you-use-rules)
- [30: How do you set the chart size?](#30-how-do-you-set-the-chart-size)
- [31: How do you turn data labels on, and what do they show?](#31-how-do-you-turn-data-labels-on-and-what-do-they-show)
- [32: How do you format axis labels?](#32-how-do-you-format-axis-labels)
- [33: What does Highcharts.dateFormat do?](#33-what-does-highchartsdateformat-do)
- [34: How do you configure a datetime axis?](#34-how-do-you-configure-a-datetime-axis)
- [35: How do you set axis minimum and maximum values?](#35-how-do-you-set-axis-minimum-and-maximum-values)
- [36: How do you enable the exporting menu?](#36-how-do-you-enable-the-exporting-menu)
- [37: How do you export a chart from code?](#37-how-do-you-export-a-chart-from-code)
- [38: How do you print a chart?](#38-how-do-you-print-a-chart)
- [39: How do you hide or show one series?](#39-how-do-you-hide-or-show-one-series)
- [40: How do you stop legend clicks from toggling a series?](#40-how-do-you-stop-legend-clicks-from-toggling-a-series)
- [41: What are plot bands and plot lines?](#41-what-are-plot-bands-and-plot-lines)
- [42: How do you turn on zoom in a chart?](#42-how-do-you-turn-on-zoom-in-a-chart)
- [43: How do you react to zoom and other chart events?](#43-how-do-you-react-to-zoom-and-other-chart-events)
- [44: How do you handle clicks on a point?](#44-how-do-you-handle-clicks-on-a-point)
- [45: What is this inside a Highcharts callback?](#45-what-is-this-inside-a-highcharts-callback)
- [46: How do you make a stacked column chart?](#46-how-do-you-make-a-stacked-column-chart)
- [47: What is the difference between line and spline?](#47-what-is-the-difference-between-line-and-spline)
- [48: How do you make a chart with two y axes?](#48-how-do-you-make-a-chart-with-two-y-axes)
- [49: Does Highcharts render charts with SVG or canvas?](#49-does-highcharts-render-charts-with-svg-or-canvas)
- [50: What happens when a chart is created in a hidden or collapsed container?](#50-what-happens-when-a-chart-is-created-in-a-hidden-or-collapsed-container)

### Moderate Questions (51-100)

- [51: How do modules register with Highcharts, and why does the order matter?](#51-how-do-modules-register-with-highcharts-and-why-does-the-order-matter)
- [52: How do Stock, Maps and Gantt relate to the core package?](#52-how-do-stock-maps-and-gantt-relate-to-the-core-package)
- [53: What does Highcharts Stock add on top of Core?](#53-what-does-highcharts-stock-add-on-top-of-core)
- [54: How do you create a stock chart with a navigator and a range selector?](#54-how-do-you-create-a-stock-chart-with-a-navigator-and-a-range-selector)
- [55: How do you set a default time range in a stock chart?](#55-how-do-you-set-a-default-time-range-in-a-stock-chart)
- [56: How do you create a map with mapChart?](#56-how-do-you-create-a-map-with-mapchart)
- [57: How do you draw a Gantt chart?](#57-how-do-you-draw-a-gantt-chart)
- [58: How do you turn on the accessibility module, and what does it add?](#58-how-do-you-turn-on-the-accessibility-module-and-what-does-it-add)
- [59: How do you describe a chart for screen reader users?](#59-how-do-you-describe-a-chart-for-screen-reader-users)
- [60: How do you let users download the chart data?](#60-how-do-you-let-users-download-the-chart-data)
- [61: How does offline export work, and what are its limits?](#61-how-does-offline-export-work-and-what-are-its-limits)
- [62: How do you change the exporting menu?](#62-how-do-you-change-the-exporting-menu)
- [63: How do you load chart data from CSV?](#63-how-do-you-load-chart-data-from-csv)
- [64: What is styled mode, and how do you turn it on?](#64-what-is-styled-mode-and-how-do-you-turn-it-on)
- [65: How do you apply a built-in theme?](#65-how-do-you-apply-a-built-in-theme)
- [66: How do you localize Highcharts labels and number formats?](#66-how-do-you-localize-highcharts-labels-and-number-formats)
- [67: How do you set a time zone on a datetime axis?](#67-how-do-you-set-a-time-zone-on-a-datetime-axis)
- [68: How do you use HTML in labels and tooltips safely?](#68-how-do-you-use-html-in-labels-and-tooltips-safely)
- [69: How do you group points in a long time series?](#69-how-do-you-group-points-in-a-long-time-series)
- [70: How do you link the zoom of two charts?](#70-how-do-you-link-the-zoom-of-two-charts)
- [71: How do you add technical indicators to a stock chart?](#71-how-do-you-add-technical-indicators-to-a-stock-chart)
- [72: How do you draw an OHLC or candlestick chart?](#72-how-do-you-draw-an-ohlc-or-candlestick-chart)
- [73: How do you add annotations to a chart?](#73-how-do-you-add-annotations-to-a-chart)
- [74: How do you set up drilldown?](#74-how-do-you-set-up-drilldown)
- [75: How do you build a heatmap?](#75-how-do-you-build-a-heatmap)
- [76: How do you build a treemap?](#76-how-do-you-build-a-treemap)
- [77: How do you build box plots and range charts?](#77-how-do-you-build-box-plots-and-range-charts)
- [78: How do you build a gauge?](#78-how-do-you-build-a-gauge)
- [79: How do you draw a sankey diagram?](#79-how-do-you-draw-a-sankey-diagram)
- [80: How do you make a polar or radial chart?](#80-how-do-you-make-a-polar-or-radial-chart)
- [81: How do you put several panels on one chart?](#81-how-do-you-put-several-panels-on-one-chart)
- [82: When and how do you turn on the Boost module?](#82-when-and-how-do-you-turn-on-the-boost-module)
- [83: How do you handle null values and gaps?](#83-how-do-you-handle-null-values-and-gaps)
- [84: How do you show a message when a chart has no data?](#84-how-do-you-show-a-message-when-a-chart-has-no-data)
- [85: How do you show a rolling window of live data?](#85-how-do-you-show-a-rolling-window-of-live-data)
- [86: How do you control animation when data changes?](#86-how-do-you-control-animation-when-data-changes)
- [87: How do you place a tooltip with a custom positioner?](#87-how-do-you-place-a-tooltip-with-a-custom-positioner)
- [88: How do you add a crosshair to an axis?](#88-how-do-you-add-a-crosshair-to-an-axis)
- [89: How do you use Highcharts inside React or Angular?](#89-how-do-you-use-highcharts-inside-react-or-angular)
- [90: How do you test Highcharts code in unit tests?](#90-how-do-you-test-highcharts-code-in-unit-tests)
- [91: How do you clean up charts when a component unmounts?](#91-how-do-you-clean-up-charts-when-a-component-unmounts)
- [92: How do you keep charts usable on small screens?](#92-how-do-you-keep-charts-usable-on-small-screens)
- [93: How do you export a chart on the server?](#93-how-do-you-export-a-chart-on-the-server)
- [94: How do you make a sparkline?](#94-how-do-you-make-a-sparkline)
- [95: How do you show values from several series in one tooltip?](#95-how-do-you-show-values-from-several-series-in-one-tooltip)
- [96: How do you format large numbers as K, M and B?](#96-how-do-you-format-large-numbers-as-k-m-and-b)
- [97: How do you add error bars to a series?](#97-how-do-you-add-error-bars-to-a-series)
- [98: How do you highlight a point or series from code?](#98-how-do-you-highlight-a-point-or-series-from-code)
- [99: How do you add a color legend for a heatmap or map?](#99-how-do-you-add-a-color-legend-for-a-heatmap-or-map)
- [100: What should you check first when a chart renders blank?](#100-what-should-you-check-first-when-a-chart-renders-blank)

### Advanced Questions (101-150)

- [101: What does SVG rendering mean for Highcharts performance and control?](#101-what-does-svg-rendering-mean-for-highcharts-performance-and-control)
- [102: How does Boost work, and what are its limits?](#102-how-does-boost-work-and-what-are-its-limits)
- [103: What does turboThreshold do, and why does it matter?](#103-what-does-turbothreshold-do-and-why-does-it-matter)
- [104: How do you render a million points?](#104-how-do-you-render-a-million-points)
- [105: What is the DataTable class, and how does it relate to series data?](#105-what-is-the-datatable-class-and-how-does-it-relate-to-series-data)
- [106: How does data.enablePolling work?](#106-how-does-dataenablepolling-work)
- [107: What does chart.update's oneToOne argument do?](#107-what-does-chartupdates-onetoone-argument-do)
- [108: How do you define a custom series type?](#108-how-do-you-define-a-custom-series-type)
- [109: How does Highcharts.wrap work?](#109-how-does-highchartswrap-work)
- [110: How do event listeners get cleaned up, and where do leaks happen?](#110-how-do-event-listeners-get-cleaned-up-and-where-do-leaks-happen)
- [111: How does the datetime axis handle time zones and daylight saving time?](#111-how-does-the-datetime-axis-handle-time-zones-and-daylight-saving-time)
- [112: What are the XSS risks in Highcharts, and how do you reduce them?](#112-what-are-the-xss-risks-in-highcharts-and-how-do-you-reduce-them)
- [113: How does styled mode relate to a strict Content Security Policy?](#113-how-does-styled-mode-relate-to-a-strict-content-security-policy)
- [114: How does keyboard navigation order work in the accessibility module?](#114-how-does-keyboard-navigation-order-work-in-the-accessibility-module)
- [115: What is sonification, and when should you use it?](#115-what-is-sonification-and-when-should-you-use-it)
- [116: How do you check the accessibility of a chart automatically?](#116-how-do-you-check-the-accessibility-of-a-chart-automatically)
- [117: How do you provide a data table alternative for screen reader users?](#117-how-do-you-provide-a-data-table-alternative-for-screen-reader-users)
- [118: How do you batch many updates so the chart redraws once?](#118-how-do-you-batch-many-updates-so-the-chart-redraws-once)
- [119: How do you load Highcharts lazily to reduce the first load?](#119-how-do-you-load-highcharts-lazily-to-reduce-the-first-load)
- [120: How do you keep the bundle small?](#120-how-do-you-keep-the-bundle-small)
- [121: Why can tree shaking fail with Highcharts modules?](#121-why-can-tree-shaking-fail-with-highcharts-modules)
- [122: What do you check before you upgrade Highcharts to a new major version?](#122-what-do-you-check-before-you-upgrade-highcharts-to-a-new-major-version)
- [123: How do you read a Highcharts error code?](#123-how-do-you-read-a-highcharts-error-code)
- [124: Can Highcharts run in a Web Worker?](#124-can-highcharts-run-in-a-web-worker)
- [125: What does a commercial license require when you ship Highcharts in a product?](#125-what-does-a-commercial-license-require-when-you-ship-highcharts-in-a-product)
- [126: When should you choose an alternative to Highcharts?](#126-when-should-you-choose-an-alternative-to-highcharts)
- [127: How do you keep a dashboard with many charts fast?](#127-how-do-you-keep-a-dashboard-with-many-charts-fast)
- [128: How do you build a live chart that updates many times per second?](#128-how-do-you-build-a-live-chart-that-updates-many-times-per-second)
- [129: How do you run Highcharts with no internet access?](#129-how-do-you-run-highcharts-with-no-internet-access)
- [130: How do you switch between light and dark mode at runtime?](#130-how-do-you-switch-between-light-and-dark-mode-at-runtime)
- [131: How do you type chart options in TypeScript?](#131-how-do-you-type-chart-options-in-typescript)
- [132: How do you type a tooltip formatter in TypeScript?](#132-how-do-you-type-a-tooltip-formatter-in-typescript)
- [133: How do you avoid option conflicts when several micro-frontends share the page?](#133-how-do-you-avoid-option-conflicts-when-several-micro-frontends-share-the-page)
- [134: How do you keep the zoom range when the data updates?](#134-how-do-you-keep-the-zoom-range-when-the-data-updates)
- [135: How do you measure the cost of creating and updating a chart?](#135-how-do-you-measure-the-cost-of-creating-and-updating-a-chart)
- [136: How do you handle many charts resizing at once?](#136-how-do-you-handle-many-charts-resizing-at-once)
- [137: How do you enable Stock Tools?](#137-how-do-you-enable-stock-tools)
- [138: How do you reduce the number of points before rendering?](#138-how-do-you-reduce-the-number-of-points-before-rendering)
- [139: How do you show a tooltip with a React or Vue component?](#139-how-do-you-show-a-tooltip-with-a-react-or-vue-component)
- [140: How do you run visual regression tests for charts?](#140-how-do-you-run-visual-regression-tests-for-charts)
- [141: How do you avoid hydration mismatches when Highcharts runs with server-side rendering?](#141-how-do-you-avoid-hydration-mismatches-when-highcharts-runs-with-server-side-rendering)
- [142: How do you draw a waterfall chart?](#142-how-do-you-draw-a-waterfall-chart)
- [143: How do you write a Highcharts plugin?](#143-how-do-you-write-a-highcharts-plugin)
- [144: What is the Highcharts.charts array for?](#144-what-is-the-highchartscharts-array-for)
- [145: How do you keep a chart and a data table in sync?](#145-how-do-you-keep-a-chart-and-a-data-table-in-sync)
- [146: How do you restyle charts with CSS without losing accessibility?](#146-how-do-you-restyle-charts-with-css-without-losing-accessibility)
- [147: How would you design minute-level price data in a Stock chart?](#147-how-would-you-design-minute-level-price-data-in-a-stock-chart)
- [148: How do you migrate many charts from another library to Highcharts?](#148-how-do-you-migrate-many-charts-from-another-library-to-highcharts)
- [149: How do you decide between Highcharts Core and Stock for a dashboard?](#149-how-do-you-decide-between-highcharts-core-and-stock-for-a-dashboard)
- [150: What should a reviewer check in a pull request that adds a Highcharts chart?](#150-what-should-a-reviewer-check-in-a-pull-request-that-adds-a-highcharts-chart)

---

# Easy Questions (1-50)

## 1: What is Highcharts?

Highcharts is a JavaScript charting library from Highsoft that draws interactive charts in the browser. The core build covers line, spline, area, column, bar, pie and scatter charts. Highcharts Stock, Maps and Gantt are separate builds (`highstock`, `highmaps` and `highcharts-gantt`) that add financial, geographic and project-timeline features on top of the same API. Charts render as SVG in the DOM by default, the package has no runtime dependencies, and it ships TypeScript typings.

## 2: Is Highcharts free to use?

It depends on how you use it. The license file in the npm package points non-commercial use to the Highsoft End-User License Agreement (EULA) and commercial use to the Highsoft Standard License Agreement, which needs a paid license. Read the current terms at highcharts.com/license before you ship a commercial product, because pricing and terms change over time. Do not assume that an install from npm means you may use it commercially for free.

## 3: Which chart types ship in the core build?

The core `highcharts.js` file includes line, spline, area, areaspline, column, bar, pie and scatter series. Other series come from `highcharts-more` (for example boxplot, arearange, columnrange, bubble, gauge and waterfall) or from optional modules (for example heatmap, treemap, sankey and funnel). Load a module before you create the chart that uses it.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/highcharts-more.js";
import "highcharts/esm/modules/heatmap.js";

Highcharts.chart("container", {
  chart: { type: "boxplot" },
  series: [{ type: "boxplot", data: [[1, 2, 3, 4, 5]] }],
});
```

## 4: How do you install Highcharts with npm?

Run `npm install highcharts`, or `pnpm add highcharts` if the project uses pnpm. The package contains the core build, the Stock, Maps and Gantt builds, every module, the themes and the typings. Bundlers only include the files you import, so the size of the package on disk does not decide the size of your bundle.

## 5: How do you import Highcharts in an ES module project?

The official docs recommend the `esm` build, because each file is a native ES module and tree shaking can drop unused code. Import the product you need, then import each module as a side effect so that it registers itself on the same `Highcharts` object.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/modules/exporting.js";
import "highcharts/esm/modules/accessibility.js";

Highcharts.chart("container", {
  title: { text: "Monthly signups" },
  series: [{ type: "line", data: [12, 18, 25, 31] }],
});
```

## 6: What does Highcharts.chart do?

`Highcharts.chart()` creates a chart inside a container element and returns a `Chart` instance. It takes either the container id (or the element itself) and an options object, and it renders immediately. The returned object is what you keep for later calls such as `update`, `redraw` or `destroy`.

```ts
import Highcharts from "highcharts/esm/highcharts.js";

const chart = Highcharts.chart("container", {
  series: [{ type: "column", data: [3, 5, 2] }],
});

chart.update({ title: { text: "Orders" } });
```

## 7: What happens if the container is missing or has no size?

Highcharts looks up the container when you call `Highcharts.chart()`. If the element does not exist, the library logs an error and does not render. If the element has no height, the chart falls back to its default height, and the chart looks squashed or empty in layouts that rely on flexbox. Give the container an explicit height in CSS, or set `chart.height` in the options.

## 8: What are the top-level keys of a Highcharts options object?

The options object groups settings by purpose. `chart` controls the plot area, type and size. `title` and `subtitle` hold text. `xAxis` and `yAxis` configure axes (they accept an array for several axes). `series` holds the data, `plotOptions` sets defaults for each series type, and `tooltip`, `legend`, `credits` and `exporting` control the other UI. Every key is optional, and anything you leave out gets a default.

## 9: What is the series array?

`series` is an array of objects, and each object is one data set drawn with a chart type. A series can set its own `type`, `name`, `color`, `yAxis` and `data`. Highcharts draws the series in array order, so the last series sits on top of the earlier ones.

```ts
const options: Highcharts.Options = {
  series: [
    { type: "column", name: "Revenue", data: [120, 150, 170] },
    { type: "line", name: "Target", data: [130, 140, 160] },
  ],
};
```

## 10: How do you pass data to a series, and which formats are allowed?

The `data` array accepts plain numbers, `[x, y]` pairs, objects with named keys, and for some series types arrays with more values such as `[low, high]` for range series or `[open, high, low, close]` for OHLC. Use numbers when the index is the x value, pairs when you need explicit x values, and objects when you want to set point-level options like `color` or `name`. Keep one format per series so the parser can read the values in the same way.

```ts
const series: Highcharts.SeriesOptionsType[] = [
  { type: "line", data: [4, 9, 6] },
  {
    type: "line",
    data: [
      [Date.UTC(2026, 0, 1), 4],
      [Date.UTC(2026, 0, 2), 9],
    ],
  },
  { type: "line", data: [{ name: "Jan", y: 4, color: "#2b6cb0" }] },
];
```

## 11: How do you set a chart title and subtitle?

Set `title.text` and `subtitle.text` in the options object. Both are rendered as SVG text by default, so the strings are not parsed as HTML. Use `chart.setTitle()` to change them after the chart exists, or use `chart.update({ title: { text } })`.

```ts
chart.setTitle({ text: "Revenue by region" }, { text: "Q1 2026" });
```

## 12: How do xAxis and yAxis work, and how do you set categories?

`xAxis` and `yAxis` each accept one object or an array of objects for multiple axes. Set `categories` on the x axis to label discrete points with strings, which is common for column charts. The axis `type` decides how values are read: `'linear'` (default), `'logarithmic'`, `'datetime'` or `'category'`.

```ts
Highcharts.chart("container", {
  xAxis: { categories: ["Mon", "Tue", "Wed"] },
  yAxis: { title: { text: "Visits" }, min: 0 },
  series: [{ type: "column", data: [120, 98, 143] }],
});
```

## 13: What does chart.type do, and how is it different from series type?

`chart.type` sets the default series type for every series that does not set its own `type`. Each series can override it with its own `type` property, which lets you mix a column and a line on the same chart. For a combo chart, set the type on each series and leave the chart-level type at its default.

```ts
Highcharts.chart("container", {
  chart: { type: "column" },
  series: [
    { name: "Sales", data: [10, 14, 9] },
    { name: "Trend", type: "spline", data: [11, 12, 10] },
  ],
});
```

## 14: How do you show or hide the legend?

Set `legend.enabled` to `true` or `false`. Highcharts also lets the user click a legend item to hide that series, and this works by default. To position the legend, set `legend.align`, `legend.verticalAlign` and `legend.layout`.

```ts
legend: { enabled: true, align: 'right', verticalAlign: 'middle', layout: 'vertical' },
```

## 15: How do you customize the tooltip?

The tooltip reads `tooltip.pointFormat` and `tooltip.headerFormat` for simple templates, with placeholders such as `{point.y}` and `{point.name}`. For full control, set `tooltip.formatter` to a function that returns a string, and read values from `this`, which is the point, through `this.name`, `this.x` and `this.y`. Use the formatter for logic, but keep it fast because Highcharts calls it on every hover.

```ts
tooltip: {
  formatter: function () {
    return `<b>${this.name}</b><br>Value: ${Highcharts.numberFormat(this.y ?? 0, 2)}`;
  },
},
```

## 16: What is the credits option, and can you hide it?

`credits` adds a small Highcharts link to the bottom of the chart. You can change its text and link with `credits.text` and `credits.href`, and hide it with `credits.enabled: false`. Whether you may hide it depends on your license, so check your license terms before you remove the credit.

## 17: What is plotOptions, and how does it differ from the series options?

`plotOptions` sets default options for each series type, or for all series with the `series` key. A setting in a series object overrides the matching value in `plotOptions`. Use `plotOptions` for values that apply to many series, such as `dataLabels` or `marker`, and keep per-series data in the `series` array.

```ts
plotOptions: {
  series: { marker: { enabled: false } },
  column: { borderRadius: 4, dataLabels: { enabled: true } },
},
```

## 18: How do you set series colors?

Set `color` on a series or point for a single value. Set `colors` at the chart level to give the default palette, which Highcharts uses in order. To change the default for every chart on the page, call `Highcharts.setOptions({ colors: [...] })`.

```ts
Highcharts.chart("container", {
  colors: ["#0f766e", "#b45309", "#4338ca"],
  series: [
    { type: "column", name: "Plan", color: "#64748b", data: [4, 5, 6] },
    { type: "column", name: "Actual", data: [5, 4, 7] },
  ],
});
```

## 19: What is Highcharts.setOptions for, and when should you avoid it?

`Highcharts.setOptions()` changes the global defaults used by every chart created after the call. It suits a shared theme such as fonts, the palette and the credits text. Avoid it for values that differ between charts, because the change affects every chart on the page, including ones in other components. Charts that already exist keep the options they were created with.

```ts
Highcharts.setOptions({
  chart: { style: { fontFamily: "Inter, sans-serif" } },
  credits: { enabled: false },
});
```

## 20: How do you replace data in a series after the chart is created?

Call `series.setData(newData, redraw, animation, updatePoints)` on the series object. Highcharts replaces the points and redraws, which is the right call for a data refresh. Pass `false` as the second argument when you plan several changes and want to redraw once with `chart.redraw()`.

```ts
const series = chart.series[0];
series.setData([5, 9, 7, 11], true, { duration: 300 });
```

## 21: What does chart.update do, and how is it different from creating a new chart?

`chart.update(options, redraw, oneToOne, animation)` merges the new options into the existing chart and redraws only what changed. It keeps the same DOM node, the same listeners and the same zoom state when you do not reset it. Creating a new chart throws away the old instance, so use `update` for changes and create a chart only when the container is new.

```ts
chart.update({ yAxis: { title: { text: "Units" } } }, true);
```

## 22: How do you destroy a chart?

Call `chart.destroy()` when the chart's container leaves the page. It removes the SVG, unbinds the events Highcharts attached to the DOM, and releases the chart from the `Highcharts.charts` array. Skipping `destroy()` in a single-page app leaks memory, because the SVG and its listeners stay alive after the component unmounts.

```ts
chart.destroy();
```

## 23: How do you add a series at runtime?

Call `chart.addSeries(options, redraw, animation)`. The method returns the new `Series` object, so you can keep a reference for later updates. Pass `false` for `redraw` when you add several series in a row, then call `chart.redraw()` once.

```ts
const newSeries = chart.addSeries(
  { name: "Forecast", type: "line", data: [8, 9, 11] },
  true,
);
```

## 24: How do you add or remove one point at a time?

`series.addPoint(options, redraw, shift, animation)` adds a point at the end of the series. Pass `shift: true` to remove the first point at the same time, which keeps a fixed-length window. `series.removePoint(index, redraw, animation)` removes a point by its index.

```ts
// Keep the last 60 readings on screen.
series.addPoint([Date.now(), value], true, series.points.length >= 60);
```

## 25: How do you show a pie or donut chart?

Use `type: 'pie'` on a series and pass one value per slice, or objects with `name` and `y`. Set `innerSize` (a percentage or pixel value) to turn a pie into a donut. The pie chart uses `dataLabels` to label slices and `showInLegend` to control which slices appear in the legend.

```ts
Highcharts.chart("container", {
  chart: { type: "pie" },
  plotOptions: {
    pie: {
      innerSize: "60%",
      dataLabels: { format: "{point.name}: {point.percentage:.1f}%" },
    },
  },
  series: [
    {
      name: "Share",
      data: [
        { name: "Chrome", y: 64 },
        { name: "Safari", y: 19 },
        { name: "Other", y: 17 },
      ],
    },
  ],
});
```

## 26: How do you show and hide a loading indicator?

Call `chart.showLoading(text)` to show a centered overlay with optional text, and `chart.hideLoading()` to remove it. Use it while you fetch data, then set the series data and hide the overlay. Style the overlay with the `loading` options such as `loading.labelStyle` and `loading.style`.

```ts
const chart = Highcharts.chart("container", { series: [] });
chart.showLoading("Loading data...");

const res = await fetch("/api/sales");
const rows: [number, number][] = await res.json();
chart.series[0]?.setData(rows);
chart.hideLoading();
```

## 27: How does Highcharts respond to container size changes?

Highcharts listens to the window `resize` event by default and calls `chart.reflow()` to fit the container. If the container changes size for any other reason, such as a sidebar that opens or a tab that becomes visible, the chart does not know about it. Call `chart.reflow()` yourself after the layout change, or pass explicit numbers to `chart.setSize(width, height)`.

## 28: How do you attach a ResizeObserver to a Highcharts chart?

A `ResizeObserver` on the container catches changes that the window `resize` event misses. Call `reflow()` from the observer callback, and disconnect the observer when you destroy the chart. Keep the callback light, because it runs on every layout change.

```ts
import Highcharts from "highcharts/esm/highcharts.js";

export function mountChart(el: HTMLElement, options: Highcharts.Options) {
  const chart = Highcharts.chart(el, options);
  const observer = new ResizeObserver(() => chart.reflow());
  observer.observe(el);

  return () => {
    observer.disconnect();
    chart.destroy();
  };
}
```

## 29: What is the responsive option, and how do you use rules?

The `responsive` option holds a list of `rules`. Each rule has a `condition` (for example `maxWidth`) and a `chartOptions` object that Highcharts applies while the condition matches. Use it to hide a legend or switch the layout on small screens, without writing your own resize code.

```ts
Highcharts.chart("container", {
  legend: { enabled: true },
  series: [{ type: "column", data: [3, 4, 5] }],
  responsive: {
    rules: [
      {
        condition: { maxWidth: 500 },
        chartOptions: {
          legend: {
            align: "center",
            verticalAlign: "bottom",
            layout: "horizontal",
          },
          yAxis: { labels: { align: "left", x: 0 } },
        },
      },
    ],
  },
});
```

## 30: How do you set the chart size?

Set `chart.width` and `chart.height` as numbers in pixels. Leave them out to fill the container, and let CSS control the size. For a fixed aspect ratio, set `chart.height` as a percentage string, such as `'60%'`, which is relative to the chart width.

```ts
chart: { height: '50%' },
```

## 31: How do you turn data labels on, and what do they show?

Set `plotOptions.series.dataLabels.enabled` to `true` (or the same option under a specific series type, such as `column`). The default label shows the point value. Use `format` for a template string, or `formatter` for a function. Labels overlap on dense charts, so set `allowOverlap: false` if you want Highcharts to hide labels that collide.

```ts
plotOptions: {
  column: {
    dataLabels: {
      enabled: true,
      format: '{point.y:,.0f}',
      allowOverlap: false,
    },
  },
},
```

## 32: How do you format axis labels?

Use `labels.format` on an axis with a template such as `'{value:,.0f}'` for numbers or `'{value:%b %Y}'` for dates. For datetime axes, `dateTimeLabelFormats` sets the format used at each zoom level, so the label shows the day at fine zoom and the year when zoomed out. Use `labels.formatter` only when a template cannot express the logic.

```ts
xAxis: {
  type: 'datetime',
  dateTimeLabelFormats: { day: '%e %b', month: '%b %Y', year: '%Y' },
},
yAxis: {
  labels: { format: '${value:,.0f}' },
},
```

## 33: What does Highcharts.dateFormat do?

`Highcharts.dateFormat(format, timestamp, upperCaseFirst)` formats a millisecond timestamp with a `%`-style pattern, such as `%Y-%m-%d` or `%H:%M`. Use it in tooltips and formatters when you need a date string that matches the chart's own format. Pass the timestamp as a number, because it is the value Highcharts uses internally.

```ts
const label = Highcharts.dateFormat(
  "%e %b %Y, %H:%M",
  Date.UTC(2026, 11, 29, 9, 30),
);
```

## 34: How do you configure a datetime axis?

Set `xAxis.type: 'datetime'` and pass each x value as a millisecond timestamp. Highcharts then spaces the points by time, picks tick intervals, and labels them with `dateTimeLabelFormats`. Points at uneven intervals appear at their true position, which a category axis does not do.

```ts
Highcharts.chart("container", {
  xAxis: { type: "datetime" },
  series: [
    {
      type: "line",
      data: [
        [Date.UTC(2026, 0, 1), 10],
        [Date.UTC(2026, 0, 3), 14],
        [Date.UTC(2026, 0, 10), 9],
      ],
    },
  ],
});
```

## 35: How do you set axis minimum and maximum values?

Set `min` and `max` on an axis to fix the visible range. Set `startOnTick` and `endOnTick` to `false` if you want the axis to stop exactly at those values rather than round to a tick. For a dynamic range, call `axis.setExtremes(min, max)` at runtime.

```ts
yAxis: { min: 0, max: 100, startOnTick: false, endOnTick: false },
```

## 36: How do you enable the exporting menu?

Load the `exporting` module and leave `exporting.enabled` at its default, or set it explicitly. The module adds a menu button with print, PNG, JPEG, SVG and PDF items. By default the raster and PDF conversions are sent to the Highcharts export server. Load `highcharts/esm/modules/offline-exporting.js` as well to convert in the browser, which needs no network call but has its own limits (see the question on offline export).

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/modules/exporting.js";

Highcharts.chart("container", {
  exporting: { enabled: true, filename: "signups-2026" },
  series: [{ type: "line", data: [2, 4, 3] }],
});
```

## 37: How do you export a chart from code?

Call `chart.exporting.exportChart(exportingOptions, chartOptions)`, which is the method on the `Exporting` object that the module adds to each chart. Pass `type` (for example `'image/png'`, `'image/svg+xml'` or `'application/pdf'`) and `filename`. This method triggers a download, so call it from a click handler, and expect the browser to block it if you call it from a timer with no user gesture. The 13.1.x typings do not declare `exportChart`, so TypeScript code needs a cast until the typings catch up.

```ts
document.querySelector("#save")?.addEventListener("click", () => {
  chart.exporting.exportChart({
    type: "image/png",
    filename: "monthly-report",
  });
});
```

## 38: How do you print a chart?

Call `chart.exporting.print()`. It opens the browser print dialog with only the chart, which is cleaner than printing the whole page. The print output uses the chart's current options, so update the chart with print-friendly colors first if the screen theme is dark.

```ts
chart.exporting.print();
```

## 39: How do you hide or show one series?

Call `series.setVisible(false, redraw)` to hide a series and `series.setVisible(true, redraw)` to show it again. Set `visible: false` in the series options to start with the series hidden. The hidden series keeps its data and its legend entry, so the user can show it again with a legend click.

```ts
chart.series[1].setVisible(false, true);
```

## 40: How do you stop legend clicks from toggling a series?

Use the `legendItemClick` event on the series and return `false` from the handler to cancel the default toggle. This is useful when a legend click should open a detail panel instead. Keep the handler small, and return `false` only when you want to stop the default action.

```ts
plotOptions: {
  series: {
    events: {
      legendItemClick() {
        console.log('Opening detail for', this.name);
        return false;
      },
    },
  },
},
```

## 41: What are plot bands and plot lines?

A plot band fills a range of values on an axis, and a plot line draws a single line at one value. Plot bands take `from` and `to`, and plot lines take `value`. Both are set on the axis with `plotBands` and `plotLines`, and they suit thresholds, targets and highlighted periods such as weekends in a time series.

```ts
yAxis: {
  plotLines: [{ value: 80, color: '#dc2626', width: 2, label: { text: 'SLA' } }],
  plotBands: [{ from: 0, to: 40, color: 'rgba(34,197,94,0.1)' }],
},
```

## 42: How do you turn on zoom in a chart?

Set `chart.zooming.type` to `'x'`, `'y'` or `'xy'`. The user then drags across the plot area to select a range, and a reset button appears to return to the full view. Use `chart.zooming.mouseWheel` only if your product wants wheel zoom, because it can take over page scrolling on a chart.

```ts
chart: { zooming: { type: 'x' } },
```

## 43: How do you react to zoom and other chart events?

Add a handler under `chart.events`. The `selection` event fires when the user drags to zoom, and returning `false` from it stops the zoom. The `load` and `redraw` events fire at the same stages of the chart's life.

```ts
chart: {
  zooming: { type: 'x' },
  events: {
    selection(event) {
      if (event.xAxis) {
        console.log('Zoomed to', event.xAxis[0].min, event.xAxis[0].max);
      }
    },
  },
},
```

## 44: How do you handle clicks on a point?

Put a `click` handler under `plotOptions.series.point.events`, or on a single point's `events`. Inside the handler `this` is the point, so `this.name`, `this.y` and `this.category` are available. Use `plotOptions` when every series needs the same behavior, and a per-point handler when one point should act differently.

```ts
plotOptions: {
  series: {
    point: {
      events: {
        click() {
          window.location.href = `/products/${this.name}`;
        },
      },
    },
  },
},
```

## 45: What is this inside a Highcharts callback?

Highcharts sets `this` to a different object depending on the callback. In a tooltip formatter `this` is the point, which exposes `this.name`, `this.x`, `this.y` and `this.series`. In a point event `this` is the point. Arrow functions do not get that binding, so use `function` syntax wherever you read `this`.

```ts
tooltip: {
  formatter: function () {
    return `${this.series.name}: ${this.y} at ${this.x}`;
  },
},
```

## 46: How do you make a stacked column chart?

Set `plotOptions.column.stacking` to `'normal'` to stack the absolute values, or `'percent'` to stack them to 100%. Each series in a stack adds its values to the ones below it. Give series the same `stack` id to stack them in a group, which lets you build two independent stacks on one chart.

```ts
Highcharts.chart("container", {
  chart: { type: "column" },
  plotOptions: { column: { stacking: "normal" } },
  series: [
    { name: "Desktop", data: [40, 50, 45] },
    { name: "Mobile", data: [60, 55, 70] },
  ],
});
```

## 47: What is the difference between line and spline?

A `line` series joins points with straight segments, and a `spline` series joins them with a smooth curve. The curve can overshoot the data between points, so a spline can show a peak that is not in the data. Use a line when exact values matter, and a spline for a visual trend.

## 48: How do you make a chart with two y axes?

Define `yAxis` as an array with one object per axis, then set `yAxis` on each series with the axis index. Put the title and label color on each axis so the reader can tell the two scales apart. Two axes are easy to misread, so keep the scales honest and label both clearly.

```ts
Highcharts.chart("container", {
  yAxis: [
    { title: { text: "Revenue ($)" } },
    { title: { text: "Orders" }, opposite: true },
  ],
  series: [
    { name: "Revenue", type: "column", yAxis: 0, data: [120, 140, 160] },
    { name: "Orders", type: "line", yAxis: 1, data: [40, 46, 49] },
  ],
});
```

## 49: Does Highcharts render charts with SVG or canvas?

Highcharts renders with SVG by default, which keeps every element in the DOM, so CSS, accessibility tools and the browser's own text selection and printing work. SVG can get slow with very many points. The Boost module switches large series to a canvas, which is faster but gives you fewer DOM elements to style and inspect.

## 50: What happens when a chart is created in a hidden or collapsed container?

A container with `display: none` has no size, so the chart is laid out at zero width or the fallback height and looks wrong when the panel opens. Create the chart when the panel becomes visible, or create it earlier and call `chart.reflow()` once the container has its real size. Tabs and accordions are the usual source of this bug.

# Moderate Questions (51-100)

## 51: How do modules register with Highcharts, and why does the order matter?

Each module file extends the `Highcharts` object it receives when it loads, adding series types, options or methods. With the `esm` build, a side-effect import such as `import 'highcharts/esm/modules/exporting.js'` does this work against the same shared object. The order matters because a chart reads the registry when it is created, so load every module before the first `Highcharts.chart()` call that needs it.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/modules/exporting.js"; // before any chart is created
import "highcharts/esm/modules/data.js";

Highcharts.chart("container", { series: [{ type: "line", data: [1, 2] }] });
```

## 52: How do Stock, Maps and Gantt relate to the core package?

Stock, Maps and Gantt are separate builds that include the core chart code plus their own series types. `highstock.js` adds the navigator, range selector and financial series, `highmaps.js` adds map series and `mapChart`, and `highcharts-gantt.js` adds `ganttChart` and the xrange-based gantt series. Each build exposes its own factory function, and they should not be mixed on one page. Pick the build that matches the product you need.

## 53: What does Highcharts Stock add on top of Core?

Stock adds `Highcharts.stockChart()`, a navigator (a mini chart you drag to pick a range), a range selector with preset buttons, data grouping for long time series, and financial series such as candlestick and OHLC. It also ships the stock tools and the indicators module as optional extras. Use Stock when the chart is a time series that users explore, and use Core for dashboards with fixed views.

## 54: How do you create a stock chart with a navigator and a range selector?

Use `Highcharts.stockChart` from the `highstock` build. Enable the navigator, and add `rangeSelector` buttons for the common periods. Set `rangeSelector.selected` to the index of the button that should be active on load.

```ts
import Highcharts from "highcharts/esm/highstock.js";

type Point = [number, number];

export async function renderPrices(el: string, url: string) {
  const data: Point[] = await (await fetch(url)).json();

  return Highcharts.stockChart(el, {
    rangeSelector: {
      selected: 2,
      buttons: [
        { type: "month", count: 1, text: "1m" },
        { type: "month", count: 6, text: "6m" },
        { type: "year", count: 1, text: "1y" },
        { type: "all", text: "All" },
      ],
    },
    navigator: { enabled: true },
    series: [{ type: "line", name: "Close", data }],
  });
}
```

## 55: How do you set a default time range in a stock chart?

Set `rangeSelector.selected` to the index of the button to activate on load, and that button's range applies to the x axis. You can also set `xAxis.min` and `xAxis.max` directly, but that does not highlight a button. Use the range selector when users should see the presets, and fixed extremes when the view is always the same.

## 56: How do you create a map with mapChart?

Load the Maps build and pass a topology object, which is a TopoJSON or GeoJSON file, into `chart.map`. Create a `map` series with `mapData` for the shapes and a `data` array whose key matches a property in the map file, set with `joinBy`. Pick map files from the `@highcharts/map-collection` package or your own source, because the chart needs the shapes to be in the same projection and key format as your data.

```ts
import Highcharts from "highcharts/esm/highmaps.js";

export function renderRegionMap(topology: object, values: [string, number][]) {
  return Highcharts.mapChart("container", {
    chart: { map: topology },
    colorAxis: { min: 0, minColor: "#e0f2fe", maxColor: "#0c4a6e" },
    series: [
      {
        type: "map",
        name: "Users",
        mapData: topology,
        joinBy: ["hc-key", "code"],
        data: values.map(([code, value]) => ({ code, value })),
      },
    ],
  } as Highcharts.Options);
}
```

## 57: How do you draw a Gantt chart?

Use `Highcharts.ganttChart` from the `highcharts-gantt` build. Each task is a point with a `name`, a `start` and `end` timestamp, and optional `dependency` and `parent` ids for linked tasks. Set `completed.amount` on a point to show progress as a fraction from 0 to 1.

```ts
import Highcharts from "highcharts/esm/highcharts-gantt.js";

Highcharts.ganttChart("container", {
  series: [
    {
      name: "Project",
      data: [
        {
          id: "design",
          name: "Design",
          start: Date.UTC(2026, 0, 5),
          end: Date.UTC(2026, 0, 19),
          completed: { amount: 0.8 },
        },
        {
          id: "build",
          name: "Build",
          dependency: "design",
          start: Date.UTC(2026, 0, 20),
          end: Date.UTC(2026, 1, 20),
          completed: { amount: 0.2 },
        },
      ],
    },
  ],
});
```

## 58: How do you turn on the accessibility module, and what does it add?

Load `highcharts/esm/modules/accessibility.js` and the module adds keyboard navigation over the chart, screen reader announcements for points and series, and a hidden description section. Most of it works without extra configuration. Treat it as the baseline, then add a chart description and a sensible data table, because the module cannot know the story a chart is meant to tell.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/modules/accessibility.js";

Highcharts.chart("container", {
  accessibility: { enabled: true },
  series: [{ type: "column", data: [3, 5, 4] }],
});
```

## 59: How do you describe a chart for screen reader users?

Add a `title` and a `subtitle` that say what the chart shows, then set `accessibility.description` to a sentence that states the main finding. Keep the description short and factual, and avoid repeating the title. Screen reader users hear it before they navigate the points.

```ts
accessibility: {
  description: 'Weekly sign-ups rose from 120 to 310 over eight weeks, with a dip in week 4.',
},
```

## 60: How do you let users download the chart data?

Load the `exporting` and `export-data` modules, then list the data menu items under `exporting.buttons.contextButton.menuItems`. The `downloadCSV`, `downloadXLS` and `viewData` items come from the export-data module. This gives readers the numbers behind the chart, which also helps screen reader and print users.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/modules/exporting.js";
import "highcharts/esm/modules/export-data.js";

Highcharts.chart("container", {
  exporting: {
    buttons: {
      contextButton: {
        menuItems: [
          "viewData",
          "downloadCSV",
          "downloadXLS",
          "separator",
          "printChart",
          "downloadPNG",
        ],
      },
    },
  },
  series: [{ type: "line", name: "Visits", data: [4, 6, 5] }],
});
```

## 61: How does offline export work, and what are its limits?

The `offline-exporting` module converts the SVG to PNG, JPEG, SVG or PDF in the browser, so the chart never leaves the page. PDF export needs the `jspdf` and `svg2pdf.js` packages installed alongside Highcharts, which the package lists as peer dependencies. Offline conversion depends on browser support for the SVG features in the chart, so check unusual fonts, HTML labels and images in the browsers you support.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/modules/exporting.js";
import "highcharts/esm/modules/offline-exporting.js";

const chart = Highcharts.chart("container", {
  series: [{ type: "line", data: [2, 4, 3] }],
});

// The conversion runs in the browser because of the offline-exporting module.
// The 13.1.x typings do not declare exportChart, so the call is cast here.
document.querySelector("#pdf")?.addEventListener("click", () => {
  (chart.exporting as any).exportChart({
    type: "application/pdf",
    filename: "report",
  });
});
```

## 62: How do you change the exporting menu?

Set `exporting.buttons.contextButton.menuItems` to an array of item keys, and use `'separator'` to draw a divider. Only the keys you list appear in the menu, so leave out the items you do not want to offer, such as the PDF export when the product does not need it. Set `lang.contextButtonTitle` to give the button a label that screen reader users can understand.

## 63: How do you load chart data from CSV?

Load the `data` module and pass the CSV text in `data.csv`, with a `data.enablePolling` flag when the source changes. The module parses the first row as headers and turns the rest into series. Use `data.parsed` or `data.complete` callbacks to change the series after parsing.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/modules/data.js";

const csv = `Month,Visits,Sales
Jan,120,40
Feb,140,52
Mar,135,47`;

Highcharts.chart("container", {
  data: { csv },
  title: { text: "Visits and sales" },
});
```

## 64: What is styled mode, and how do you turn it on?

Styled mode moves the visual styling of the chart out of JavaScript options and into CSS classes such as `.highcharts-title` and `.highcharts-series-0`. Set `chart.styledMode: true` and load `highcharts/css/highcharts.css` or your own stylesheet. Styled mode lets designers change the look without changing code, and it avoids inline style attributes on the SVG.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/css/highcharts.css";

Highcharts.chart("container", {
  chart: { styledMode: true },
  series: [{ type: "column", data: [3, 5, 4] }],
});
```

## 65: How do you apply a built-in theme?

Import the theme module after the core build. The module applies its options to the shared `Highcharts` object, so every chart created afterward uses the new defaults. Themes such as `dark-unica`, `sand-signika` and `high-contrast` are in the package under `themes`. Check that the theme suits your color contrast needs, and set the palette yourself if the theme's colors fail your audit.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/themes/dark-unica.js";

Highcharts.chart("container", {
  series: [{ type: "area", data: [4, 6, 5, 7] }],
});
```

## 66: How do you localize Highcharts labels and number formats?

Use the `lang` option for text such as the reset zoom button, the loading message and the month names, and set `lang.decimalPoint` and `lang.thousandsSep` for number separators. Load a locale file from the `i18n` folder, such as `highcharts/esm/i18n/fr-FR.js`, when one exists for your language. Set the options with `Highcharts.setOptions` before you create charts so every chart uses them.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/i18n/fr-FR.js";

Highcharts.setOptions({
  lang: { thousandsSep: " ", decimalPoint: "," },
});
```

## 67: How do you set a time zone on a datetime axis?

Set `time.timezone` to an IANA name such as `'Europe/Berlin'`, or set `time.useUTC: true` to show UTC. The `time` option belongs in `Highcharts.setOptions` when the whole page uses one zone, and in the chart options when a chart needs its own. Test the time zones you support in each target browser, because the browser's time zone data decides the offsets.

```ts
Highcharts.setOptions({
  time: { timezone: "America/New_York" },
});
```

## 68: How do you use HTML in labels and tooltips safely?

Set `useHTML: true` on a label, tooltip or data label when you need markup such as links or bold text. Highcharts inserts that content as HTML, so it does not escape it for you. Escape any user or API text before you put it in a string, or pass it as plain text and keep the HTML fixed in your own code.

```ts
function escapeHtml(value: string) {
  return value.replace(/[&<>"']/g, (ch) => ({
    '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;',
  }[ch] as string));
}

tooltip: {
  useHTML: true,
  formatter: function () {
    return `<b>${escapeHtml(String(this.name))}</b>: ${this.y}`;
  },
},
```

## 69: How do you group points in a long time series?

Set `plotOptions.series.dataGrouping` to combine points into larger buckets when the user zooms out. Use `approximation` (for example `'average'`, `'sum'` or `'ohlc'`) to choose how each bucket is calculated, and `groupPixelWidth` to set how many pixels a bucket may use. Stock charts turn it on by default, and Core charts need the `datagrouping` module.

```ts
plotOptions: {
  series: {
    dataGrouping: { enabled: true, approximation: 'average', groupPixelWidth: 12 },
  },
},
```

## 70: How do you link the zoom of two charts?

Listen to the `selection` event on the first chart and copy its extremes to the second chart with `setExtremes`. Pass `false` for the `redraw` flag on the second chart if you want to avoid a double redraw, then call `redraw()` once. Add a `setExtremes` listener to the other direction too, and guard against loops so the charts do not keep updating each other.

```ts
let syncing = false;

const top = Highcharts.chart("top", {
  chart: {
    zooming: { type: "x" },
    events: {
      selection(e) {
        if (syncing || !e.xAxis) return;
        syncing = true;
        bottom.xAxis[0].setExtremes(e.xAxis[0].min, e.xAxis[0].max);
        syncing = false;
      },
    },
  },
  series: [{ type: "line", data: [1, 3, 2, 5] }],
});

const bottom = Highcharts.chart("bottom", {
  series: [{ type: "area", data: [2, 2, 4, 3] }],
});
```

## 71: How do you add technical indicators to a stock chart?

Load `highcharts/esm/indicators/indicators.js` after the Stock build. Add an indicator series such as `sma` or `ema`, and set `linkedTo` to the id of the price series and `params` for values such as the period. The indicator calculates from the linked series, so it updates when the price data changes.

```ts
import Highcharts from "highcharts/esm/highstock.js";
import "highcharts/esm/indicators/indicators.js";

Highcharts.stockChart("container", {
  series: [
    { id: "price", type: "candlestick", name: "AAPL", data: [] },
    { type: "sma", linkedTo: "price", params: { period: 20 } },
  ],
});
```

## 72: How do you draw an OHLC or candlestick chart?

Use the `candlestick` or `ohlc` series in the Stock build, with data as `[timestamp, open, high, low, close]` arrays. Keep the timestamps sorted, because the series expects them in order for the navigator and the data grouping to work. A volume series can sit on a second axis under the price series.

```ts
Highcharts.stockChart("container", {
  series: [
    {
      type: "candlestick",
      name: "Price",
      data: [
        [Date.UTC(2026, 0, 2), 101, 105, 99, 104],
        [Date.UTC(2026, 0, 3), 104, 108, 103, 107],
      ],
    },
  ],
});
```

## 73: How do you add annotations to a chart?

Load the `annotations` module and add an `annotations` array. Each annotation has `labels` and `shapes`, and each label points at a point (`point: { xAxis, yAxis, x, y }`) so it moves with the chart when the axes change. Use `annotations-advanced` for more shapes and controls, and keep labels short so they do not cover the data.

```ts
import Highcharts from "highcharts/esm/highstock.js";
import "highcharts/esm/modules/annotations.js";

Highcharts.stockChart("container", {
  series: [{ type: "line", id: "main", data: [] }],
  annotations: [
    {
      labels: [
        {
          point: { xAxis: 0, yAxis: 0, x: Date.UTC(2026, 5, 1), y: 120 },
          text: "Product launch",
        },
      ],
    },
  ],
});
```

## 74: How do you set up drilldown?

Load the `drilldown` module, give a point a `drilldown` property that matches the `id` of a series in the `drilldown.series` array, and handle the click. Clicking the point replaces the chart's series with the drilldown series. Keep the drilldown data separate from the main data, so the main chart stays small.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/modules/drilldown.js";

Highcharts.chart("container", {
  series: [
    {
      type: "column",
      name: "Regions",
      data: [{ name: "Europe", y: 40, drilldown: "europe" }],
    },
  ],
  drilldown: {
    series: [
      {
        id: "europe",
        type: "column",
        name: "Europe",
        data: [
          ["Germany", 20],
          ["France", 12],
          ["Spain", 8],
        ],
      },
    ],
  },
});
```

## 75: How do you build a heatmap?

Load the `heatmap` module, use `type: 'heatmap'`, and pass data as `[x, y, value]` triples. Map the value to a color with `colorAxis`, which takes `minColor` and `maxColor` or a list of `stops`. Set `xAxis.categories` and `yAxis.categories` so the grid has labels.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/modules/heatmap.js";

Highcharts.chart("container", {
  chart: { type: "heatmap" },
  xAxis: { categories: ["Mon", "Tue", "Wed"] },
  yAxis: { categories: ["Morning", "Afternoon"] },
  colorAxis: { min: 0, minColor: "#f0fdf4", maxColor: "#14532d" },
  series: [
    {
      type: "heatmap",
      name: "Commits",
      borderWidth: 1,
      data: [
        [0, 0, 3],
        [1, 0, 7],
        [2, 1, 5],
      ],
    },
  ],
});
```

## 76: How do you build a treemap?

Load the `treemap` module, set the series type to `treemap`, and pass a flat list of points with a `parent` key. A point with no parent becomes a top-level block, and its children are drawn inside it. The area of each block is set by its `value`, so the chart shows relative size at a glance.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/modules/treemap.js";

Highcharts.chart("container", {
  series: [
    {
      type: "treemap",
      layoutAlgorithm: "squarified",
      data: [
        { id: "a", name: "Frontend", color: "#0f766e" },
        { id: "b", name: "Backend", color: "#4338ca" },
        { name: "React", parent: "a", value: 40 },
        { name: "Node", parent: "b", value: 35 },
      ],
    },
  ],
});
```

## 77: How do you build box plots and range charts?

These series come from `highcharts-more`, so load that build (or `highcharts/esm/highcharts-more.js`) before you use them. A `boxplot` point takes five values, `[low, q1, median, q3, high]`, and an `arearange` or `columnrange` point takes `[low, high]`. Use them for distributions and ranges such as temperature bands or latency spread.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/highcharts-more.js";

Highcharts.chart("container", {
  chart: { type: "boxplot" },
  xAxis: { categories: ["Service A", "Service B"] },
  series: [
    {
      name: "Latency (ms)",
      data: [
        [120, 180, 210, 260, 340],
        [95, 140, 170, 200, 290],
      ],
    },
  ],
});
```

## 78: How do you build a gauge?

A gauge uses the `gauge` series from `highcharts-more`, with `chart.type: 'gauge'` and a `pane` that sets the arc angles. Set `yAxis.min` and `yAxis.max` for the scale, and `plotBands` for colored zones. For a filled arc, load the `solid-gauge` module and set the series type to `solidgauge`.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/highcharts-more.js";

Highcharts.chart("container", {
  chart: { type: "gauge" },
  pane: { startAngle: -120, endAngle: 120 },
  yAxis: {
    min: 0,
    max: 100,
    plotBands: [
      { from: 0, to: 60, color: "#22c55e" },
      { from: 60, to: 85, color: "#f59e0b" },
      { from: 85, to: 100, color: "#dc2626" },
    ],
  },
  series: [{ type: "gauge", name: "CPU", data: [42] }],
});
```

## 79: How do you draw a sankey diagram?

Load the `sankey` module and use `type: 'sankey'`. Each link is a `[from, to, weight]` triple, and the link width follows the weight. Sankey charts show flow between stages, such as traffic from a source to a page to a conversion.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/modules/sankey.js";

Highcharts.chart("container", {
  series: [
    {
      type: "sankey",
      keys: ["from", "to", "weight"],
      data: [
        ["Search", "Landing", 500],
        ["Social", "Landing", 300],
        ["Landing", "Signup", 420],
      ],
    },
  ],
});
```

## 80: How do you make a polar or radial chart?

Set `chart.polar: true` to turn the plot area into a circle. Column, line, area and scatter series then wrap around the circle, and the x axis becomes the angle. Use `pane.startAngle` and `pane.endAngle` to set the arc, and use a polar chart only for cyclic data such as hours of the day or wind direction.

```ts
Highcharts.chart("container", {
  chart: { polar: true, type: "column" },
  pane: { startAngle: 0, endAngle: 360 },
  xAxis: { categories: ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"] },
  series: [
    { type: "column", name: "Trips", data: [12, 18, 15, 20, 22, 30, 25] },
  ],
});
```

## 81: How do you put several panels on one chart?

Give each y axis a `top` and `height`, both as percentages of the plot area, and point each series at its axis with `yAxis`. Set `offset` on the axes so the panels line up with their own labels. Stock charts use this pattern for a price panel above a volume panel, and the shared x axis keeps the time range in sync.

```ts
Highcharts.chart("container", {
  yAxis: [
    { height: "70%", title: { text: "Price" } },
    { top: "75%", height: "25%", offset: 0, title: { text: "Volume" } },
  ],
  series: [
    { name: "Price", type: "line", data: [10, 12, 11] },
    { name: "Volume", type: "column", yAxis: 1, data: [300, 420, 380] },
  ],
});
```

## 82: When and how do you turn on the Boost module?

Boost draws large series to a canvas rather than creating one SVG element per point, which speeds up rendering when a series has many thousands of points. Load `highcharts/esm/modules/boost.js` and set the `boost` options, such as `seriesThreshold` (how many series trigger boost mode for the whole chart) and `useGPUTranslations`. Boost does not support every series type, so test each chart before you enable it.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/modules/boost.js";

Highcharts.chart("container", {
  boost: { useGPUTranslations: true },
  series: [
    {
      type: "line",
      data: Array.from({ length: 50000 }, (_, i) => Math.sin(i / 100)),
    },
  ],
});
```

## 83: How do you handle null values and gaps?

A `null` value in `data` breaks the line at that point, and `gapSize` sets the largest x distance between points before the line breaks. Use `null` for real missing readings, and not zero, which would distort the chart. Set `connectNulls: true` on a series if you want the line to bridge short gaps.

```ts
plotOptions: {
  line: { gapSize: 2 * 3600 * 1000 }, // break the line after a 2-hour gap
},
series: [{
  type: 'line',
  data: [[Date.UTC(2026, 0, 1, 0), 4], [Date.UTC(2026, 0, 1, 1), null], [Date.UTC(2026, 0, 1, 2), 6]],
}],
```

## 84: How do you show a message when a chart has no data?

Load the `no-data-to-display` module, then set `lang.noData` to the text you want. The message appears when every series is empty or hidden. Set `noData.style` to style the message, and use the same pattern in your app so users are not left with a blank box.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/modules/no-data-to-display.js";

Highcharts.setOptions({
  lang: { noData: "No orders in this period" },
});
```

## 85: How do you show a rolling window of live data?

Use `series.addPoint(point, redraw, shift)` with `shift: true` when the new point arrives. The series keeps a fixed number of points and drops the oldest one. Redraw with `true` only once per tick, and turn off the entry animation for fast updates so the chart does not lag behind the feed.

```ts
const maxPoints = 120;

function onReading(t: number, value: number) {
  const s = chart.series[0];
  s.addPoint([t, value], false, s.points.length >= maxPoints);
  chart.redraw(false);
}
```

## 86: How do you control animation when data changes?

The `animation` option sets the duration and easing for series entry and updates. Set `animation: false` for live data that changes many times a second, and set a short duration for a single update. Pass the same option to methods such as `setData` or `update` to override it for one call.

```ts
chart.update({ chart: { animation: false } });
chart.series[0].setData([4, 5, 6], true, { duration: 250 });
```

## 87: How do you place a tooltip with a custom positioner?

Set `tooltip.positioner` to a function that returns `{ x, y }` in chart coordinates. Use it to keep the tooltip inside the plot area, or to place it above a point rather than beside it. Keep the function cheap, because it runs on every pointer move.

```ts
tooltip: {
  positioner(labelWidth, labelHeight, point) {
    return {
      x: point.plotX - labelWidth / 2,
      y: point.plotY - labelHeight - 12,
    };
  },
},
```

## 88: How do you add a crosshair to an axis?

Set `xAxis.crosshair` to `true` for a default line, or to an object with `color`, `width` and `dashStyle`. The crosshair follows the pointer along the axis and helps readers line up values across several series. Combine it with a shared tooltip for dense time series.

```ts
xAxis: { type: 'datetime', crosshair: { width: 1, color: '#94a3b8', dashStyle: 'Dash' } },
tooltip: { shared: true },
```

## 89: How do you use Highcharts inside React or Angular?

The core API is framework-free, so you can call `Highcharts.chart` inside a React effect or an Angular component. The official wrappers (`highcharts-react-official` for React and `highcharts-angular` for Angular) manage the lifecycle and update calls for you. In a React 19 function component, create the chart in an effect, call `chart.update` when the props change, and call `chart.destroy` in the cleanup function.

```tsx
import { useEffect, useRef } from "react";
import Highcharts from "highcharts/esm/highcharts.js";

export function VisitsChart({ values }: { values: number[] }) {
  const ref = useRef<HTMLDivElement>(null);
  const chartRef = useRef<Highcharts.Chart | null>(null);

  useEffect(() => {
    if (!ref.current) return;
    chartRef.current = Highcharts.chart(ref.current, {
      series: [{ type: "line", data: values }],
    });
    return () => chartRef.current?.destroy();
  }, []);

  useEffect(() => {
    chartRef.current?.series[0]?.setData(values, true);
  }, [values]);

  return <div ref={ref} style={{ height: 300 }} />;
}
```

## 90: How do you test Highcharts code in unit tests?

Test the options your code builds, and test the chart's state after creation, rather than checking pixels. jsdom has no layout engine, so the chart's size and text measurements are not real, and you should not assert on pixel positions there. Check `chart.series`, `series.data` and the options object, and run visual checks in a real browser with Playwright or a similar tool.

```ts
import { describe, expect, it } from "vitest";
import { buildOptions } from "./chart-options";

describe("buildOptions", () => {
  it("hides the legend for a single series", () => {
    const options = buildOptions([{ name: "A", data: [1] }]);
    expect(options.legend?.enabled).toBe(false);
  });
});
```

## 91: How do you clean up charts when a component unmounts?

Destroy the chart, disconnect any observers, and remove listeners you added with `Highcharts.addEvent` on other objects. Highcharts keeps a registry of charts, and a chart that stays in the registry keeps its DOM and listeners. Put the cleanup in one function, so unmounts and route changes always run it.

```ts
const unbind = Highcharts.addEvent(window, "orientationchange", () =>
  chart.reflow(),
);

return () => {
  unbind();
  chart.destroy();
};
```

## 92: How do you keep charts usable on small screens?

Start with a `responsive` rule for narrow widths that moves the legend below the chart, shortens labels, and hides crowded data labels. Set `tooltip.followTouchMove` to decide whether the tooltip follows a finger, and make touch targets large enough for markers. Test with real devices, because a chart that looks fine in a desktop emulator often has overlapping labels on a phone.

```ts
responsive: {
  rules: [{
    condition: { maxWidth: 480 },
    chartOptions: {
      legend: { layout: 'horizontal', align: 'center', verticalAlign: 'bottom' },
      plotOptions: { series: { dataLabels: { enabled: false } } },
    },
  }],
},
```

## 93: How do you export a chart on the server?

For server-side images, use the Highcharts Export Server (the `highcharts-export-server` npm package). The Highcharts README points to it for server-side chart generation instead of the client package, which is meant for the browser. Run it as its own service, because it renders the chart in a headless browser and uses more memory than a typical API route. Check the package's own docs for its current requirements.

## 94: How do you make a sparkline?

Create a small chart with the axes and legend hidden, a tight margin, and a line series. Sparklines show trend only, so skip the title, the labels and the grid. Keep the container's height small, such as 40 pixels, and add an accessible description to the container so screen reader users get the value.

```ts
Highcharts.chart("spark", {
  chart: {
    type: "line",
    height: 40,
    margin: [2, 0, 2, 0],
    spacing: [0, 0, 0, 0],
  },
  title: { text: undefined },
  xAxis: { visible: false },
  yAxis: { visible: false },
  legend: { enabled: false },
  credits: { enabled: false },
  series: [
    { type: "line", data: [3, 4, 4, 6, 5, 7], marker: { enabled: false } },
  ],
} as Highcharts.Options);
```

## 95: How do you show values from several series in one tooltip?

Set `tooltip.shared: true` to show every series at the same x position in one box. The tooltip then lists each series by name, and hovering anywhere on a column highlights the whole group. Use `tooltip.split: true` if you want one tooltip per series instead.

```ts
tooltip: { shared: true, valueDecimals: 1 },
```

## 96: How do you format large numbers as K, M and B?

Use a `labels.formatter` on the axis that divides by the right power of ten, or use `Highcharts.numberFormat` in a tooltip. Keep the unit in the axis title, so readers know what the abbreviation stands for. Decide one format per chart, and keep it the same across tooltips and labels.

```ts
yAxis: {
  labels: {
    formatter() {
      const v = Number(this.value);
      if (Math.abs(v) >= 1e9) return `${v / 1e9}B`;
      if (Math.abs(v) >= 1e6) return `${v / 1e6}M`;
      if (Math.abs(v) >= 1e3) return `${v / 1e3}K`;
      return String(v);
    },
  },
},
```

## 97: How do you add error bars to a series?

Load `highcharts-more` and use the `errorbar` series type, with points as `[low, high]` pairs on top of a column or line. The error bars draw the range around each value, such as a confidence interval. Keep the error series linked to the main series with `linkedTo`, so it moves when the main data changes.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/highcharts-more.js";

Highcharts.chart("container", {
  series: [
    { id: "mean", type: "column", name: "Mean", data: [10, 12, 9] },
    {
      type: "errorbar",
      name: "Range",
      linkedTo: "mean",
      data: [
        [8, 12],
        [10, 15],
        [7, 11],
      ],
    },
  ],
});
```

## 98: How do you highlight a point or series from code?

Call `point.setState('hover')` to show the hover style on a single point, and `chart.tooltip.refresh(point)` to show its tooltip. Use `point.select(true)` to mark it as selected, which keeps the highlight until you clear it. Clear the state with `point.setState()` when the highlight should end, such as on a mouse leave in a linked table.

```ts
const point = chart.series[0].points[3];
point.setState("hover");
chart.tooltip.refresh(point);

// later
point.setState();
chart.tooltip.hide();
```

## 99: How do you add a color legend for a heatmap or map?

A `colorAxis` draws its own legend when the chart has a color-mapped series. Set `colorAxis.layout` to `'horizontal'` for a bar along the bottom, and set `colorAxis.stops` or `min` and `max` for the scale. Give the legend a title with `colorAxis.title`, so readers know which measure the colors represent.

```ts
colorAxis: {
  min: 0,
  max: 100,
  stops: [[0, '#eff6ff'], [0.5, '#60a5fa'], [1, '#1e3a8a']],
  layout: 'horizontal',
  title: { text: 'Conversion (%)' },
},
legend: { align: 'center', verticalAlign: 'bottom', layout: 'horizontal' },
```

## 100: What should you check first when a chart renders blank?

Work through the common causes in order. Confirm the container exists and has a height, because a zero-height container renders nothing visible. Check that the data is numbers and not strings, and that the series type is registered by a loaded module. Read the console, since Highcharts prints an error code with a link to its explanation, and use `chart.series` to confirm the data arrived.

```ts
const chart = Highcharts.chart("container", {
  series: [{ type: "line", data: [1, 2, 3] }],
});
console.log(
  chart.series.map((s) => ({ name: s.name, points: s.points.length })),
);
```

# Advanced Questions (101-150)

## 101: What does SVG rendering mean for Highcharts performance and control?

Highcharts creates SVG elements for axes, grid lines, labels and each point, and the browser lays them out and paints them. That makes every element inspectable, stylable and accessible, and makes printing and export simple. The cost grows with the number of elements, so a chart with tens of thousands of visible points slows down on every redraw, which is the reason for Boost, data grouping and sampling.

## 102: How does Boost work, and what are its limits?

Boost stores the points of a large series in typed buffers and draws them to a canvas, instead of building one SVG node per point. It starts only for series that meet the thresholds in `boost`, and it stays off for some series types and features. Limits to check include tooltips and markers that behave differently on canvas, features that need per-point DOM, and GPU translations that can misplace points when values are large timestamps with small steps. Verify each chart in the browsers you support.

## 103: What does turboThreshold do, and why does it matter?

`turboThreshold` (default 1000 in the core series defaults) tells Highcharts to read a series quickly when its data is a plain array of numbers or `[x, y]` pairs. Above the threshold, Highcharts assumes the data has a consistent format and skips per-point option checks. If your points are objects with their own options, keep the count below the threshold or pass a consistent format, because the fast path does not read per-point settings.

## 104: How do you render a million points?

Reduce the points before you render, and use Boost for the rest. Aggregate on the server or with data grouping so that the chart receives one value per pixel of width, which is more than the eye can read. Pass plain numeric arrays rather than objects, enable Boost for the series, and turn off markers and animation. Do not expect smooth interaction if the chart draws every raw sample on each redraw.

```ts
import Highcharts from "highcharts/esm/highstock.js";
import "highcharts/esm/modules/boost.js";

function renderRaw(
  el: string,
  samples: Float64Array,
  startMs: number,
  stepMs: number,
) {
  const data: [number, number][] = new Array(samples.length);
  for (let i = 0; i < samples.length; i++) {
    data[i] = [startMs + i * stepMs, samples[i]];
  }

  return Highcharts.stockChart(el, {
    chart: { animation: false },
    series: [{ type: "line", data, marker: { enabled: false } }],
  });
}
```

## 105: What is the DataTable class, and how does it relate to series data?

Recent Highcharts versions include a `DataTable` class, a column-oriented table that series can read from. A series accepts a table through its `dataTable` option, and the `dataMapping` option says which table columns feed the point values. Column names that match the point properties such as `x` and `y` map automatically. Check the API reference for your exact version before you build on the table methods, because the newer data API is still evolving.

## 106: How does data.enablePolling work?

The `data` module can fetch a CSV or JSON source again on a timer when `data.enablePolling` is set, and the refresh rate is set with `data.dataRefreshRate` in seconds. Each poll replaces the series with the new parsed data. Polling suits dashboards that read a file that changes slowly, but a push channel such as WebSockets is better for high-frequency updates because it sends only what changed.

## 107: What does chart.update's oneToOne argument do?

`chart.update(options, redraw, oneToOne, animation)` merges the options into the chart. When `oneToOne` is `true`, the new series array is matched one to one with the existing series, and any existing series that is missing from the array is removed. Without it, a shorter array does not remove the series that are left over. Use `oneToOne: true` when your series list is the full source of truth.

```ts
chart.update({ series: [{ id: "sales", data: [3, 4] }] }, true, true);
```

## 108: How do you define a custom series type?

Use `Highcharts.seriesType(name, parentType, options, seriesProto, pointProto)` to create a new series type that inherits from an existing one. The `options` object sets defaults for the new type, and the optional `seriesProto` lets you override methods such as `drawPoints` or `translate`. Anything you leave out is inherited from the parent. This is best for changes to how a series is drawn rather than for a new data model.

```ts
import Highcharts from "highcharts/esm/highcharts.js";

Highcharts.seriesType("markedline", "line", {
  marker: { enabled: true, radius: 5, symbol: "diamond" },
});

Highcharts.chart("container", {
  series: [{ type: "markedline" as any, data: [3, 5, 4] }],
});
```

## 109: How does Highcharts.wrap work?

`Highcharts.wrap(object, methodName, wrapper)` replaces a method on an object with a function that receives the original as its first argument, so you can run code before and after it. Use it for small, targeted changes such as adding a class to a label, and keep the wrapper thin, because it runs on every call. Wrapping internal methods is fragile across versions, so prefer public options and events when they exist.

```ts
Highcharts.wrap(
  Highcharts.Chart.prototype,
  "showLoading",
  function (this: Highcharts.Chart, proceed, str) {
    console.info("loading started", str);
    proceed.call(this, str);
  },
);
```

## 110: How do event listeners get cleaned up, and where do leaks happen?

`Highcharts.addEvent(target, type, fn)` returns a function that removes the listener, and Highcharts removes its own listeners when you call `chart.destroy()`. Leaks happen when your code adds a listener to `window`, `document` or a shared object and never removes it, or when a closure keeps a reference to a destroyed chart. Keep each listener's unbind function, and call it in the same cleanup as `destroy()`.

## 111: How does the datetime axis handle time zones and daylight saving time?

The axis reads timestamps as absolute instants, and `time.timezone` (or `time.useUTC`) only changes how those instants are labeled. Ticks are placed on local calendar boundaries in the chosen zone, so a day can be 23 or 25 hours long on a daylight saving switch. Store data as UTC timestamps, pick one zone for labels, and test a week that contains a clock change for the zones you show.

## 112: What are the XSS risks in Highcharts, and how do you reduce them?

The main risk is any string that reaches an HTML sink: a label or tooltip with `useHTML`, a `formatter` that returns markup, and a title or category name that came from an API or user input. Highcharts does not sanitize those strings, so a crafted name can run script on your page. Keep untrusted text as plain text (the default for SVG labels), escape it before you build HTML, and avoid `innerHTML` on values taken from the chart's events.

## 113: How does styled mode relate to a strict Content Security Policy?

Styled mode puts the look of the chart in a stylesheet and keeps only the layout values in JavaScript, which means fewer style values are set on the SVG from code. A stylesheet loaded from your own origin fits a policy that allows only trusted CSS sources. Check the policy against the chart's behavior in a real build, because Highcharts still sets some values, such as positions, from JavaScript.

## 114: How does keyboard navigation order work in the accessibility module?

`accessibility.keyboardNavigation.order` sets the order in which the Tab key moves through the chart's parts, such as the legend, the data series and the exporting menu. Each entry is the name of a part, and the module moves focus in that order. Change it only when the default order does not match the visual order, and test with a keyboard after each change.

```ts
accessibility: {
  keyboardNavigation: {
    enabled: true,
    order: ['series', 'zoom', 'rangeSelector', 'legend', 'chartMenu'],
  },
},
```

## 115: What is sonification, and when should you use it?

The `sonification` module turns data into sound, so a user can hear the trend of a line or the highest value in a series. It is useful for blind and low-vision users and for quick trend checks, and it works alongside the keyboard and screen reader support. Keep the language strings and the instrument choices clear, and make it opt-in, because sound on a page that users did not expect is disruptive.

## 116: How do you check the accessibility of a chart automatically?

Run an automated checker such as axe-core against the page that contains the chart, in your end-to-end tests. Automated tools catch missing names, low contrast and bad focus order, but they cannot tell whether the description states the right finding. Pair the scan with a manual pass that uses a keyboard and a screen reader, and with a check that the chart's data table or export gives the same numbers.

## 117: How do you provide a data table alternative for screen reader users?

Use the `viewData` menu item or a table in the page that shows the same values, and link to it from the chart's description. The data table gives users the exact numbers in a structure they can navigate, and it is a better match for the content than a long description. Keep the table and the chart generated from the same data, so the two cannot disagree.

## 118: How do you batch many updates so the chart redraws once?

Pass `false` as the `redraw` argument to each method, then call `chart.redraw()` once at the end. Each `setData`, `addPoint` or `update` call without a redraw only changes the model, so the work happens once. Combine this with a single `chart.update` call when several options change, because each separate call still merges and validates the options.

```ts
chart.update({ title: { text: "Q2 revenue" } }, false);
chart.series[0].setData(nextValues, false, false);
chart.series[1].setData(nextTargets, false, false);
chart.redraw(false);
```

## 119: How do you load Highcharts lazily to reduce the first load?

Import the chart code with a dynamic `import()` when the user reaches the view that needs it, and import the modules the same way in the same chunk. This keeps the chart code out of the first bundle for pages that have no charts. Show a placeholder with the chart's size while the code loads, so the layout does not jump.

```ts
export async function loadChart(el: HTMLElement, options: unknown) {
  const [{ default: Highcharts }] = await Promise.all([
    import("highcharts/esm/highcharts.js"),
    import("highcharts/esm/modules/exporting.js"),
  ]);
  return Highcharts.chart(el, options as Highcharts.Options);
}
```

## 120: How do you keep the bundle small?

Import only the product and modules you use, and avoid the Stock build when a Core chart is enough, because each product pulls in its own series types and features. Check the bundle with your build tool's analyzer after each change, since the size you see in node_modules is not the size that ships. Keep the list of modules in one file, so a new contributor cannot add an unused one by accident.

## 121: Why can tree shaking fail with Highcharts modules?

A module such as `import 'highcharts/esm/modules/exporting.js'` runs code when it loads to register features, so a bundler keeps it even when the chart does not use the feature. That is the intended behavior for modules, but it means an unused import still adds bytes. Remove imports you do not need, and do not add side-effect imports in shared files that every page loads.

## 122: What do you check before you upgrade Highcharts to a new major version?

Read the release notes for removed and renamed options, check the migration guide for the target version, and run the chart tests and a visual check of each chart type you use. Watch the browser console during the test run, because Highcharts prints deprecation messages and error codes. Upgrade in a separate branch, and pin the exact version in the lock file once the tests pass.

## 123: How do you read a Highcharts error code?

Highcharts logs an error with a number, and the console message links to highcharts.com/errors with an explanation for that code. Errors that report a missing container or a missing module are common, and the explanation usually names the fix. Look up the code before you change the chart, because the same symptom can have more than one cause.

## 124: Can Highcharts run in a Web Worker?

No. Highcharts draws into the DOM and measures text with the document, so it needs the main thread. A worker can prepare the data, such as aggregating, sorting or sampling, and send compact arrays to the page with `postMessage`. Transferring large typed arrays avoids copies, and the main thread then only builds the chart.

## 125: What does a commercial license require when you ship Highcharts in a product?

The license depends on the use, so check the current Highsoft terms before you ship. Self-hosting the files, serving them from your own domain, and bundling them into your build are the usual setups, and the terms say how many developers and products a license covers. Do not rely on memory for these rules, and keep a copy of the license you hold with the project's records.

## 126: When should you choose an alternative to Highcharts?

Choose another library when the license cost does not fit the product, when the chart type you need is better served elsewhere (for example a graph or network layout, or a fully custom visual), or when your team needs a fully open-source stack. Highcharts is a good default for business dashboards, financial time series and accessible charts. Compare the options on license, features, bundle size and your framework support before you commit, and build a small spike with your real data.

## 127: How do you keep a dashboard with many charts fast?

Create each chart only when it is near the viewport, using an `IntersectionObserver`, and destroy charts that scroll far away if memory is tight. Share one `ResizeObserver` across the grid rather than one per chart, and throttle the reflow with `requestAnimationFrame`. Load the modules once at the app level, so each chart does not repeat that work.

```ts
const io = new IntersectionObserver(
  (entries) => {
    for (const entry of entries) {
      if (!entry.isIntersecting) continue;
      const el = entry.target as HTMLElement;
      io.unobserve(el);
      renderWidget(el);
    }
  },
  { rootMargin: "200px" },
);

document
  .querySelectorAll<HTMLElement>("[data-chart]")
  .forEach((el) => io.observe(el));
```

## 128: How do you build a live chart that updates many times per second?

Keep one chart and one series, use a rolling window with `addPoint(..., shift)`, and batch updates so the chart redraws once per animation frame rather than once per message. Disable animation and markers, and use Boost for the series if the window holds many points. Measure the frame time under load, because the redraw cost, not the network, usually sets the limit.

```ts
let pending: [number, number][] = [];
let scheduled = false;

function onMessage(t: number, value: number) {
  pending.push([t, value]);
  if (scheduled) return;
  scheduled = true;
  requestAnimationFrame(() => {
    const s = chart.series[0];
    for (const p of pending) s.addPoint(p, false, s.points.length >= 300);
    pending = [];
    scheduled = false;
    chart.redraw(false);
  });
}
```

## 129: How do you run Highcharts with no internet access?

Install the package and serve the files you use from your own build or static host, instead of the CDN. Load the modules you need from `node_modules`, use the offline export module for PNG and PDF, and bundle the fonts the chart uses so it does not fetch them at runtime. Check the license terms for how the library may be distributed in your product, since a self-hosted copy is still subject to the license.

## 130: How do you switch between light and dark mode at runtime?

With the default configuration, call `chart.update` with a new palette, text color and background for the chart. With `styledMode`, change a class or a CSS custom property on a parent element and let the stylesheet do the work. Styled mode scales better across many charts, because one change restyles them all.

```ts
function applyTheme(chart: Highcharts.Chart, dark: boolean) {
  chart.update(
    {
      chart: { backgroundColor: dark ? "#0f172a" : "#ffffff" },
      title: { style: { color: dark ? "#e2e8f0" : "#0f172a" } },
      xAxis: { labels: { style: { color: dark ? "#cbd5e1" : "#334155" } } },
    },
    true,
  );
}
```

## 131: How do you type chart options in TypeScript?

Use the `Highcharts.Options` type for the whole configuration and `Highcharts.SeriesOptionsType` for a series entry. Annotate the object, so the editor checks property names and value types as you write. When you build options from a helper that returns partial objects, use `Partial` or the more specific option type, rather than `any`, so the compiler still catches misspelled keys.

```ts
import type Highcharts from "highcharts";

export function buildOptions(
  title: string,
  data: number[],
): Highcharts.Options {
  return {
    title: { text: title },
    series: [{ type: "column", data } satisfies Highcharts.SeriesColumnOptions],
  };
}
```

## 132: How do you type a tooltip formatter in TypeScript?

Declare the formatter with the `this` type that Highcharts exports, which is `Highcharts.Point` for the tooltip formatter, and then read the properties that type exposes. Keep the function as a named function or a method so `this` is bound correctly. Return a string or `false`, because the callback type does not accept other return values.

```ts
import type Highcharts from "highcharts";

const formatter: Highcharts.TooltipFormatterCallbackFunction = function () {
  return `${this.series.name}: ${this.y}`;
};
```

## 133: How do you avoid option conflicts when several micro-frontends share the page?

`Highcharts.setOptions` changes the global defaults, so one micro-frontend can change the look of every chart in another. Give each micro-frontend its own options factory that passes all of its settings at chart creation, and do not call `setOptions` from shared code. Load Highcharts once in the shell, and keep the module list consistent across the apps so one app does not register a module another app expects to be missing.

## 134: How do you keep the zoom range when the data updates?

Store the current extremes from the `selection` or `setExtremes` events, and reapply them after `setData` or `update`. Some updates reset the axis to its automatic range, so the saved values are the reliable source. Pass `false` for `redraw` in the update, then call `setExtremes` with the saved values and one redraw at the end.

```ts
let range: { min: number; max: number } | null = null;

chart.update({
  chart: {
    events: {
      selection(e) {
        if (e.xAxis) range = { min: e.xAxis[0].min, max: e.xAxis[0].max };
      },
    },
  },
});

function refresh(data: [number, number][]) {
  chart.series[0].setData(data, false);
  if (range) chart.xAxis[0].setExtremes(range.min, range.max, false);
  chart.redraw();
}
```

## 135: How do you measure the cost of creating and updating a chart?

Wrap the creation or the update in `performance.now()` calls and log the difference, then open the browser's performance panel to see layout, paint and script time separately. Measure with production data sizes, and on a throttled CPU, because a fast laptop hides the cost. Compare the numbers before and after a change, rather than judging by how the chart feels.

```ts
const t0 = performance.now();
chart.update({ series: [{ type: "line", data: nextData }] }, true);
console.info(`chart update: ${(performance.now() - t0).toFixed(1)} ms`);
```

## 136: How do you handle many charts resizing at once?

Use one `ResizeObserver` for the grid, collect the changed charts in a set, and call `reflow()` once per frame for each chart in that set. Calling `reflow` from every observer callback makes the browser lay out the page repeatedly. Reflow only the charts that are visible, and reflow the others when they appear.

## 137: How do you enable Stock Tools?

Load the `stock-tools` module with the Stock build, then turn on the toolbar with `stockTools.gui.enabled`. The toolbar gives users drawing tools, indicators and annotations without code. Load the stylesheet that the module requires, and check that the toolbar labels are localized for your users.

```ts
import Highcharts from "highcharts/esm/highstock.js";
import "highcharts/esm/modules/stock-tools.js";
import "highcharts/esm/modules/annotations-advanced.js";

Highcharts.stockChart("container", {
  stockTools: { gui: { enabled: true } },
  series: [{ type: "candlestick", data: [] }],
});
```

## 138: How do you reduce the number of points before rendering?

Downsample on the server or in a worker. Keep the first, last, minimum and maximum of each time bucket, which preserves spikes, or use a largest-triangle-three-buckets style algorithm that keeps the visual shape. Pick the bucket size from the number of pixels the chart uses, because points beyond that are drawn on top of each other.

```ts
function minMaxBuckets(
  points: [number, number][],
  buckets: number,
): [number, number][] {
  if (points.length <= buckets * 2) return points;
  const size = Math.ceil(points.length / buckets);
  const out: [number, number][] = [];
  for (let i = 0; i < points.length; i += size) {
    const chunk = points.slice(i, i + size);
    let min = chunk[0],
      max = chunk[0];
    for (const p of chunk) {
      if (p[1] < min[1]) min = p;
      if (p[1] > max[1]) max = p;
    }
    out.push(...([min, max].sort((a, b) => a[0] - b[0]) as [number, number][]));
  }
  return out;
}
```

## 139: How do you show a tooltip with a React or Vue component?

Highcharts draws its tooltip as SVG or HTML inside the chart, so a framework component cannot sit inside it directly. Disable the built-in tooltip with `tooltip.enabled: false`, listen to `point.events.mouseOver` and `mouseOut`, and position a component in the page yourself. Keep that component outside the chart's container, so the chart's redraws do not remove it.

## 140: How do you run visual regression tests for charts?

Render the chart at a fixed size, with fixed data and the animation turned off, then take a screenshot with a tool such as Playwright and compare it with the approved image. Wait for the web fonts to load, and set `chart.animation: false` in test builds, so the screenshot does not catch the chart mid-animation. Keep the tolerance small, because antialiasing differs across operating systems.

## 141: How do you avoid hydration mismatches when Highcharts runs with server-side rendering?

Render the chart container on the server, then create the chart in an effect after the component mounts on the client. Load Highcharts with a dynamic import that runs only in the browser, which keeps the server from touching `window` or `document`. A server render that differs from the client output causes a mismatch warning, so keep the server markup a plain empty container of the same size.

## 142: How do you draw a waterfall chart?

Load `highcharts-more`, use the `waterfall` series, and mark total bars with `isSum: true`. Each point's `y` is the change, and the series keeps a running total so each bar starts where the last one ended. Give the increase and decrease colors through `upColor` and `color` so readers can see the direction at a glance.

```ts
import Highcharts from "highcharts/esm/highcharts.js";
import "highcharts/esm/highcharts-more.js";

Highcharts.chart("container", {
  chart: { type: "waterfall" },
  xAxis: { type: "category" },
  series: [
    {
      type: "waterfall",
      upColor: "#16a34a",
      color: "#dc2626",
      data: [
        { name: "Start", y: 120, isSum: true, color: "#334155" },
        { name: "Sales", y: 60 },
        { name: "Costs", y: -40 },
        { name: "End", isSum: true, y: 140, color: "#334155" },
      ],
    },
  ],
});
```

## 143: How do you write a Highcharts plugin?

A plugin is a function that receives the `Highcharts` object and adds behavior to it, using `addEvent`, `wrap` or `seriesType`. Export it from its own module, and import it once in the shell, before charts are created. Keep the plugin's options namespaced, so two plugins do not write to the same key.

```ts
import type Highcharts from "highcharts";

export default function linkedCrosshair(H: typeof Highcharts) {
  H.addEvent(H.Chart, "load", function (this: Highcharts.Chart) {
    this.update({ xAxis: { crosshair: true } }, false);
  });
}
```

## 144: What is the Highcharts.charts array for?

`Highcharts.charts` is the array of charts that Highcharts has created on the page, and the entries are `undefined` after a chart is destroyed. Use it for debugging or for a page-wide action, such as resizing every chart after a layout change. Do not use it as the source of truth for your app's state, because it only tracks the chart objects, not your data or components.

```ts
Highcharts.charts.forEach((chart) => chart?.reflow());
```

## 145: How do you keep a chart and a data table in sync?

Listen to the chart's point selection events and select the matching row in the table, and listen to the table's row events and call `point.select()` on the chart. Guard each direction with a flag, so the two updates do not trigger each other forever. Use the same id on each point and row, so the lookup is a direct match rather than a search by label.

## 146: How do you restyle charts with CSS without losing accessibility?

Use styled mode and change the colors in the stylesheet, not with inline styles that override the defaults. Check the contrast of every text, axis and series color against its background, because a palette that looks fine can fail the ratio for small labels. Keep focus outlines visible, since the accessibility module relies on them for keyboard users.

## 147: How would you design minute-level price data in a Stock chart?

Use Stock for the navigator and range selector, and let dataGrouping compute the coarser buckets when the user zooms out. Load Boost if the raw minute data is large, and keep the server responsible for sending only the range the user is viewing. Store each timestamp in UTC, and set the time zone in the chart for labels, so the trading day is labeled consistently.

## 148: How do you migrate many charts from another library to Highcharts?

Start with a shared options factory for the common look, such as fonts, palette, tooltips and responsive rules, and build each chart from it. Move one chart type at a time, and compare each new chart with the old one using the same data in a visual regression test. Keep the data mapping in one module per chart, so a change in the API shape does not touch the chart options.

## 149: How do you decide between Highcharts Core and Stock for a dashboard?

Use Core for dashboards with fixed views, such as bars, lines and pies for business metrics, and add the modules you need. Use Stock when users explore time series with a navigator, range presets or financial series. Stock is a different build with its own factory, so the choice affects the import, the bundle and the license conversation, and it is worth making once per product.

## 150: What should a reviewer check in a pull request that adds a Highcharts chart?

Check that the modules the chart uses are imported before it is created, and that the chart is destroyed when its component unmounts. Look for user or API text placed into `useHTML` labels or formatters without escaping, and for `setOptions` calls that change other charts. Confirm there is a description or data table for screen readers, a responsive rule for narrow screens, and a test that builds the options with the real data shape.
