# AG Charts Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 questions and answers about AG Charts: 50 easy, 50 moderate and 50 advanced. The answers target AG Charts 15.0.0, the version published on npm for both `ag-charts-community` and `ag-charts-enterprise`. The enterprise package pins the community package to the same version, so both are upgraded together. Code examples are TypeScript for the browser and assume the packages are installed with npm.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is AG Charts?](#1-what-is-ag-charts)
- [2: What is the difference between ag-charts-community and ag-charts-enterprise?](#2-what-is-the-difference-between-ag-charts-community-and-ag-charts-enterprise)
- [3: What license does each AG Charts package use?](#3-what-license-does-each-ag-charts-package-use)
- [4: How do you install AG Charts with npm?](#4-how-do-you-install-ag-charts-with-npm)
- [5: How do you use AG Charts from a script tag or the UMD build?](#5-how-do-you-use-ag-charts-from-a-script-tag-or-the-umd-build)
- [6: How do you create a chart with AgCharts.create?](#6-how-do-you-create-a-chart-with-agchartscreate)
- [7: What do the container and data properties do?](#7-what-do-the-container-and-data-properties-do)
- [8: What is the series array and how do you define one?](#8-what-is-the-series-array-and-how-do-you-define-one)
- [9: Which series types are in the community package?](#9-which-series-types-are-in-the-community-package)
- [10: Which series types need the enterprise package?](#10-which-series-types-need-the-enterprise-package)
- [11: What do xKey and yKey mean in a cartesian series?](#11-what-do-xkey-and-ykey-mean-in-a-cartesian-series)
- [12: How do you add a second series to a chart?](#12-how-do-you-add-a-second-series-to-a-chart)
- [13: How do you add a title and subtitle to a chart?](#13-how-do-you-add-a-title-and-subtitle-to-a-chart)
- [14: How do you configure the legend?](#14-how-do-you-configure-the-legend)
- [15: What is the difference between a number axis and a category axis?](#15-what-is-the-difference-between-a-number-axis-and-a-category-axis)
- [16: How do you define axes?](#16-how-do-you-define-axes)
- [17: What axis types does the community package include?](#17-what-axis-types-does-the-community-package-include)
- [18: What is a time axis and how do you use it?](#18-what-is-a-time-axis-and-how-do-you-use-it)
- [19: How do you make a chart fill its container?](#19-how-do-you-make-a-chart-fill-its-container)
- [20: Why does a chart need a sized container?](#20-why-does-a-chart-need-a-sized-container)
- [21: How do you set a chart theme?](#21-how-do-you-set-a-chart-theme)
- [22: Which built-in themes does AG Charts provide?](#22-which-built-in-themes-does-ag-charts-provide)
- [23: How do you change the color palette?](#23-how-do-you-change-the-color-palette)
- [24: What is the difference between baseTheme and overrides in a theme?](#24-what-is-the-difference-between-basetheme-and-overrides-in-a-theme)
- [25: How do you show and customize tooltips?](#25-how-do-you-show-and-customize-tooltips)
- [26: How do you set the chart background and padding?](#26-how-do-you-set-the-chart-background-and-padding)
- [27: What does AgCharts.create return?](#27-what-does-agchartscreate-return)
- [28: How do you update an existing chart?](#28-how-do-you-update-an-existing-chart)
- [29: How do you change part of a chart with updateDelta?](#29-how-do-you-change-part-of-a-chart-with-updatedelta)
- [30: How do you destroy a chart?](#30-how-do-you-destroy-a-chart)
- [31: What does getOptions return?](#31-what-does-getoptions-return)
- [32: How do you export a chart as an image?](#32-how-do-you-export-a-chart-as-an-image)
- [33: What is the difference between download and getImageDataURL?](#33-what-is-the-difference-between-download-and-getimagedataurl)
- [34: How do you show a message when there is no data?](#34-how-do-you-show-a-message-when-there-is-no-data)
- [35: How do you give a chart an accessible name?](#35-how-do-you-give-a-chart-an-accessible-name)
- [36: How do you set the locale of a chart?](#36-how-do-you-set-the-locale-of-a-chart)
- [37: What does AgCharts.getInstance do?](#37-what-does-agchartsgetinstance-do)
- [38: How do you change the font size of the axis labels?](#38-how-do-you-change-the-font-size-of-the-axis-labels)
- [39: How do you format axis labels and values?](#39-how-do-you-format-axis-labels-and-values)
- [40: How do you show values as data labels on bars?](#40-how-do-you-show-values-as-data-labels-on-bars)
- [41: How do you make a horizontal bar chart?](#41-how-do-you-make-a-horizontal-bar-chart)
- [42: How do you make a pie chart?](#42-how-do-you-make-a-pie-chart)
- [43: How do you make a donut chart?](#43-how-do-you-make-a-donut-chart)
- [44: How do you make a scatter chart?](#44-how-do-you-make-a-scatter-chart)
- [45: How do you make an area chart?](#45-how-do-you-make-an-area-chart)
- [46: How do you add markers to a line?](#46-how-do-you-add-markers-to-a-line)
- [47: What is a histogram series?](#47-what-is-a-histogram-series)
- [48: What does a bubble series need?](#48-what-does-a-bubble-series-need)
- [49: How do you stack bar or area series?](#49-how-do-you-stack-bar-or-area-series)
- [50: How do the React and Angular wrappers relate to AgCharts.create?](#50-how-do-the-react-and-angular-wrappers-relate-to-agchartscreate)

### Moderate Questions (51-100)

- [51: How do you make a chart resize with its container?](#51-how-do-you-make-a-chart-resize-with-its-container)
- [52: How do you update the data of a chart?](#52-how-do-you-update-the-data-of-a-chart)
- [53: What is applyTransaction and when do you use it?](#53-what-is-applytransaction-and-when-do-you-use-it)
- [54: How do you register modules for the whole app?](#54-how-do-you-register-modules-for-the-whole-app)
- [55: How do you register modules for one chart only?](#55-how-do-you-register-modules-for-one-chart-only)
- [56: How do you check whether a module is registered?](#56-how-do-you-check-whether-a-module-is-registered)
- [57: What is the AllCommunityModule bundle?](#57-what-is-the-allcommunitymodule-bundle)
- [58: How do you reduce the bundle size?](#58-how-do-you-reduce-the-bundle-size)
- [59: How do you set the enterprise license key?](#59-how-do-you-set-the-enterprise-license-key)
- [60: What is the watermark on enterprise charts?](#60-what-is-the-watermark-on-enterprise-charts)
- [61: Why must the community and enterprise versions match?](#61-why-must-the-community-and-enterprise-versions-match)
- [62: How do you switch to a dark theme?](#62-how-do-you-switch-to-a-dark-theme)
- [63: How do you style a series with fill and stroke?](#63-how-do-you-style-a-series-with-fill-and-stroke)
- [64: How do you customize a tooltip with a heading and rows?](#64-how-do-you-customize-a-tooltip-with-a-heading-and-rows)
- [65: Why should you avoid innerHTML in tooltip and overlay content?](#65-why-should-you-avoid-innerhtml-in-tooltip-and-overlay-content)
- [66: How do you format numbers in tooltips and labels?](#66-how-do-you-format-numbers-in-tooltips-and-labels)
- [67: How do you use a time axis with a custom date format?](#67-how-do-you-use-a-time-axis-with-a-custom-date-format)
- [68: How do you use a log axis?](#68-how-do-you-use-a-log-axis)
- [69: How do you add a horizontal reference line?](#69-how-do-you-add-a-horizontal-reference-line)
- [70: How do you hide a series from the legend?](#70-how-do-you-hide-a-series-from-the-legend)
- [71: How does the legend toggle series visibility?](#71-how-does-the-legend-toggle-series-visibility)
- [72: How do you control the minimum and maximum of an axis?](#72-how-do-you-control-the-minimum-and-maximum-of-an-axis)
- [73: What does nice do on an axis?](#73-what-does-nice-do-on-an-axis)
- [74: How do you show only one series at runtime?](#74-how-do-you-show-only-one-series-at-runtime)
- [75: How do you make bars look grouped by a second category?](#75-how-do-you-make-bars-look-grouped-by-a-second-category)
- [76: How do you turn on zoom for a chart?](#76-how-do-you-turn-on-zoom-for-a-chart)
- [77: How do you add a navigator for range selection?](#77-how-do-you-add-a-navigator-for-range-selection)
- [78: How do you synchronize two charts?](#78-how-do-you-synchronize-two-charts)
- [79: How do you add crosshairs and a band highlight?](#79-how-do-you-add-crosshairs-and-a-band-highlight)
- [80: How do you add a right-click context menu?](#80-how-do-you-add-a-right-click-context-menu)
- [81: How do you add error bars to a series?](#81-how-do-you-add-error-bars-to-a-series)
- [82: How do you control animations?](#82-how-do-you-control-animations)
- [83: How do you read and set the selection?](#83-how-do-you-read-and-set-the-selection)
- [84: How do you show a color scale with a gradient legend?](#84-how-do-you-show-a-color-scale-with-a-gradient-legend)
- [85: How do you make a heatmap?](#85-how-do-you-make-a-heatmap)
- [86: How do you make a waterfall chart?](#86-how-do-you-make-a-waterfall-chart)
- [87: How do you make a candlestick chart?](#87-how-do-you-make-a-candlestick-chart)
- [88: How do you create a financial chart?](#88-how-do-you-create-a-financial-chart)
- [89: How do you make a gauge?](#89-how-do-you-make-a-gauge)
- [90: How do you make a quadrant chart?](#90-how-do-you-make-a-quadrant-chart)
- [91: How do you make a sankey chart?](#91-how-do-you-make-a-sankey-chart)
- [92: How do you make a treemap?](#92-how-do-you-make-a-treemap)
- [93: How do you draw a map?](#93-how-do-you-draw-a-map)
- [94: How do you save and restore a chart's state?](#94-how-do-you-save-and-restore-a-charts-state)
- [95: How do you show a large dataset without freezing the page?](#95-how-do-you-show-a-large-dataset-without-freezing-the-page)
- [96: How do you test a chart in unit tests?](#96-how-do-you-test-a-chart-in-unit-tests)
- [97: How do you snapshot a chart in an end-to-end test?](#97-how-do-you-snapshot-a-chart-in-an-end-to-end-test)
- [98: How do you load a custom font for a chart?](#98-how-do-you-load-a-custom-font-for-a-chart)
- [99: How do you use AG Charts under a strict Content Security Policy?](#99-how-do-you-use-ag-charts-under-a-strict-content-security-policy)
- [100: How does AG Charts relate to AG Grid's integrated charts?](#100-how-does-ag-charts-relate-to-ag-grids-integrated-charts)

### Advanced Questions (101-150)

- [101: How does the module system work inside AG Charts?](#101-how-does-the-module-system-work-inside-ag-charts)
- [102: What is a ModuleScope and how do chart-level modules shadow global ones?](#102-what-is-a-modulescope-and-how-do-chart-level-modules-shadow-global-ones)
- [103: What is RegistryMode and why does the package set it?](#103-what-is-registrymode-and-why-does-the-package-set-it)
- [104: How does the update pipeline work?](#104-how-does-the-update-pipeline-work)
- [105: What does waitForUpdate do?](#105-what-does-waitforupdate-do)
- [106: How do you batch updates to avoid flicker?](#106-how-do-you-batch-updates-to-avoid-flicker)
- [107: How does updateDelta combine the change with the existing options?](#107-how-does-updatedelta-combine-the-change-with-the-existing-options)
- [108: How do animations behave during an update?](#108-how-do-animations-behave-during-an-update)
- [109: What is applyTransaction for at scale?](#109-what-is-applytransaction-for-at-scale)
- [110: How do you handle high-frequency real-time data?](#110-how-do-you-handle-high-frequency-real-time-data)
- [111: How do you handle memory and listeners when a chart is removed?](#111-how-do-you-handle-memory-and-listeners-when-a-chart-is-removed)
- [112: How does getInstance help with lifecycle bugs?](#112-how-does-getinstance-help-with-lifecycle-bugs)
- [113: How do you type chart options and the chart instance in TypeScript?](#113-how-do-you-type-chart-options-and-the-chart-instance-in-typescript)
- [114: What does the internal _ModuleSupport namespace contain and why avoid it?](#114-what-does-the-internal-_modulesupport-namespace-contain-and-why-avoid-it)
- [115: Can you write a custom series type?](#115-can-you-write-a-custom-series-type)
- [116: How do you implement windowed data with dataSource?](#116-how-do-you-implement-windowed-data-with-datasource)
- [117: How do you save and restore a chart's state across versions?](#117-how-do-you-save-and-restore-a-charts-state-across-versions)
- [118: How does licensing get checked at runtime?](#118-how-does-licensing-get-checked-at-runtime)
- [119: How do you handle a watermark in production?](#119-how-do-you-handle-a-watermark-in-production)
- [120: How does licensing work with multiple tenants?](#120-how-does-licensing-work-with-multiple-tenants)
- [121: When should you choose community over enterprise?](#121-when-should-you-choose-community-over-enterprise)
- [122: When should you choose another charting library?](#122-when-should-you-choose-another-charting-library)
- [123: How does AG Charts compare with AG Grid's integrated charts for a grid-heavy app?](#123-how-does-ag-charts-compare-with-ag-grids-integrated-charts-for-a-grid-heavy-app)
- [124: How do you make a chart work on touch devices?](#124-how-do-you-make-a-chart-work-on-touch-devices)
- [125: How do you keep charts keyboard accessible?](#125-how-do-you-keep-charts-keyboard-accessible)
- [126: How do you build linked selection between two charts?](#126-how-do-you-build-linked-selection-between-two-charts)
- [127: How do you export a chart to PDF?](#127-how-do-you-export-a-chart-to-pdf)
- [128: How does the server-side rendering API fit in?](#128-how-does-the-server-side-rendering-api-fit-in)
- [129: How do you test that a chart looks correct after a change?](#129-how-do-you-test-that-a-chart-looks-correct-after-a-change)
- [130: How do you keep styles consistent across many charts?](#130-how-do-you-keep-styles-consistent-across-many-charts)
- [131: How do you localize number and date formatting in a multi-locale app?](#131-how-do-you-localize-number-and-date-formatting-in-a-multi-locale-app)
- [132: How do you pick colors that work for color-blind users?](#132-how-do-you-pick-colors-that-work-for-color-blind-users)
- [133: What should you do with a chart that renders blank?](#133-what-should-you-do-with-a-chart-that-renders-blank)
- [134: What is the most common bug with keys in series?](#134-what-is-the-most-common-bug-with-keys-in-series)
- [135: How do you avoid redrawing the chart when unrelated state changes?](#135-how-do-you-avoid-redrawing-the-chart-when-unrelated-state-changes)
- [136: How do you handle a chart in a responsive grid of many tiles?](#136-how-do-you-handle-a-chart-in-a-responsive-grid-of-many-tiles)
- [137: How do you choose between per-chart and global module registration?](#137-how-do-you-choose-between-per-chart-and-global-module-registration)
- [138: How does the bundle size change between the community and enterprise packages?](#138-how-does-the-bundle-size-change-between-the-community-and-enterprise-packages)
- [139: How do you upgrade AG Charts safely?](#139-how-do-you-upgrade-ag-charts-safely)
- [140: What should you check when a chart's tooltip shows the wrong value?](#140-what-should-you-check-when-a-charts-tooltip-shows-the-wrong-value)
- [141: How do you handle missing values in a series?](#141-how-do-you-handle-missing-values-in-a-series)
- [142: How do you explain canvas rendering trade-offs to a stakeholder who wants print-quality output?](#142-how-do-you-explain-canvas-rendering-trade-offs-to-a-stakeholder-who-wants-print-quality-output)
- [143: How do you structure chart options in a large application?](#143-how-do-you-structure-chart-options-in-a-large-application)
- [144: How do you keep a chart in sync with the server data without flicker?](#144-how-do-you-keep-a-chart-in-sync-with-the-server-data-without-flicker)
- [145: How do you choose the right chart type for a dashboard tile?](#145-how-do-you-choose-the-right-chart-type-for-a-dashboard-tile)
- [146: How would you design a dashboard that shows live stock prices for hundreds of symbols?](#146-how-would-you-design-a-dashboard-that-shows-live-stock-prices-for-hundreds-of-symbols)
- [147: How would you handle an enterprise license across several applications in one company?](#147-how-would-you-handle-an-enterprise-license-across-several-applications-in-one-company)
- [148: How would you render a chart for an email or a scheduled report?](#148-how-would-you-render-a-chart-for-an-email-or-a-scheduled-report)
- [149: How would you decide where chart options should live in a large application?](#149-how-would-you-decide-where-chart-options-should-live-in-a-large-application)
- [150: What are the main trade-offs of AG Charts for a new project?](#150-what-are-the-main-trade-offs-of-ag-charts-for-a-new-project)

---

# Easy Questions (1-50)

## 1: What is AG Charts?

AG Charts is a canvas-based JavaScript charting library made by the AG Grid team. It has no third-party runtime dependencies, supports a wide set of series types, and can be used with plain JavaScript or wrapped for React, Angular and Vue. You describe the chart with a single options object (data, series, axes, legend and so on) and the library draws it.

## 2: What is the difference between ag-charts-community and ag-charts-enterprise?

`ag-charts-community` is the free package with the core series types (line, bar, area, scatter, bubble, histogram, pie and donut), the common axes and the basic features like legends, tooltips and themes. `ag-charts-enterprise` depends on the community package and adds the rest: more series types (heatmap, candlestick, funnel, sankey, treemap, maps and others), gauges, financial and quadrant presets, plus interactive features such as zoom, navigator, crosshairs, annotations, synchronization and the context menu. You import the enterprise package to get all of it.

## 3: What license does each AG Charts package use?

The community package is licensed under the MIT license, so you can use it in commercial and open source projects without a fee. The enterprise package has a commercial license and needs a license key for production use. Without a valid key, enterprise charts display a watermark. Check the license text and the pricing page before you decide, because the terms can change between major versions.

## 4: How do you install AG Charts with npm?

Install the community package for the free features, or the enterprise package for the full set. The enterprise package pulls in the community package as a dependency.

```bash
npm install ag-charts-community
# or, for the commercial feature set
npm install ag-charts-enterprise
```

## 5: How do you use AG Charts from a script tag or the UMD build?

The packages ship a UMD bundle under `dist/umd`. You load it with a script tag and read the global object. This is useful for quick prototypes or pages without a bundler. The global object exposes `agCharts.AgCharts.create`, which takes the same options as the module build.

```html
<div id="myChart" style="height: 400px"></div>
<script src="https://cdn.jsdelivr.net/npm/ag-charts-community/dist/umd/ag-charts-community.js"></script>
<script>
  agCharts.AgCharts.create({
    container: document.getElementById("myChart"),
    data: [{ month: "Jan", sales: 120 }],
    series: [{ type: "bar", xKey: "month", yKey: "sales" }],
  });
</script>
```

## 6: How do you create a chart with AgCharts.create?

`AgCharts.create(options, params?)` builds a chart inside the element you pass as `container`, draws it, and returns an `AgChartInstance`. The module registry needs the series and axis modules before the chart draws, so register the bundle once at startup. The example below registers `AllCommunityModule` and then creates a bar chart.

```ts
import {
  AgCharts,
  AllCommunityModule,
  ModuleRegistry,
} from "ag-charts-community";

ModuleRegistry.registerModules(AllCommunityModule);

const chart = AgCharts.create({
  container: document.getElementById("sales-chart")!,
  data: [
    { month: "Jan", sales: 120 },
    { month: "Feb", sales: 180 },
    { month: "Mar", sales: 95 },
  ],
  series: [{ type: "bar", xKey: "month", yKey: "sales" }],
});
```

## 7: What do the container and data properties do?

`container` is the `HTMLElement` the chart renders into. The library creates its canvas and DOM overlays inside it, so the element must exist in the DOM when you call `create`. `data` is an array of plain objects, one per row. Series read their values from those objects with keys like `xKey` and `yKey`, so the key names must match the property names in the rows.

## 8: What is the series array and how do you define one?

`series` is an array of series definitions. Each one has a `type` (for example `"line"`, `"bar"` or `"scatter"`) and the keys that map the data to the drawing. A cartesian series needs at least `xKey` and `yKey`. You can put several series in the same array to draw them on one chart.

```ts
series: [
  { type: "line", xKey: "month", yKey: "sales", yName: "Sales" },
  { type: "line", xKey: "month", yKey: "returns", yName: "Returns" },
],
```

## 9: Which series types are in the community package?

The community package includes `area`, `bar`, `bubble`, `donut`, `histogram`, `line`, `pie` and `scatter`. Use these for the most common dashboards. Any other type, such as `heatmap` or `treemap`, comes from the enterprise package and needs its module registered before it will draw.

## 10: Which series types need the enterprise package?

The enterprise package adds types such as `box-plot`, `candlestick`, `chord`, `cone-funnel`, `funnel`, `heatmap`, `hlc`, `map-line`, `map-marker`, `map-shape`, `nightingale`, `ohlc`, `organization`, `pyramid`, `radar-area`, `radar-line`, `radial-bar`, `radial-column`, `range-area`, `range-bar`, `sankey`, `sunburst`, `treemap`, `waterfall`, and the gauge series. The community package does not register these, so using one there fails to draw. Check the series list in the enterprise README before you promise a chart type to a stakeholder.

## 11: What do xKey and yKey mean in a cartesian series?

`xKey` is the property on each data row that gives the horizontal position, and `yKey` gives the vertical value. For a category axis, the `xKey` values are labels. For a number or time axis, they are numbers or dates. Keys are read from every row, so a missing key produces a gap or a zero depending on the series.

## 12: How do you add a second series to a chart?

Add another object to the `series` array. Both series share the same `data` array, so each row can carry as many values as you need. Give each series a `yName` so the legend and tooltip show a readable label.

```ts
AgCharts.create({
  container,
  data: [
    { month: "Jan", sales: 120, returns: 8 },
    { month: "Feb", sales: 180, returns: 12 },
  ],
  series: [
    { type: "bar", xKey: "month", yKey: "sales", yName: "Sales" },
    { type: "line", xKey: "month", yKey: "returns", yName: "Returns" },
  ],
});
```

## 13: How do you add a title and subtitle to a chart?

Use the `title` and `subtitle` options. Each takes a `text` property, and you can also set styling such as `fontSize` and `fontWeight`. The title is part of the chart canvas, so it scales with the chart and is included in exported images.

```ts
AgCharts.create({
  container,
  title: { text: "Monthly sales" },
  subtitle: { text: "Q1, all regions" },
  data,
  series,
});
```

## 14: How do you configure the legend?

The `legend` option controls the legend. Set `legend.enabled` to `false` to hide it, or use `legend.position` to move it to `"top"`, `"right"`, `"bottom"` or `"left"`. Legend items are clickable by default, which toggles the visibility of the matching series, so users can focus on one series at a time.

```ts
legend: { position: "bottom" },
```

## 15: What is the difference between a number axis and a category axis?

A number axis (`type: "number"`) maps numeric values to a continuous scale, so the spacing between ticks reflects the values. A category axis (`type: "category"`) takes a list of discrete labels and spaces them evenly, which suits names like months or product codes. Bar charts usually use a category x axis, and scatter charts use number axes on both sides.

## 16: How do you define axes?

Use the `axes` dictionary. Its keys name the axes, and the defaults are `x` for the horizontal axis and `y` for the vertical one. Each axis has a `type` and a `position`, such as `"bottom"` or `"left"`. When you omit `axes`, the library creates default axes from the series, so you only need the dictionary to change the type, title or formatting.

```ts
axes: { x: { type: "category", position: "bottom" }, y: { type: "number", position: "left", title: { text: "Sales (USD)" } } },
```

## 17: What axis types does the community package include?

The community package has `category`, `number`, `log`, `time`, `unit-time`, `ordinal-time` and `grouped-category`. `log` spreads values across powers of ten, which suits data that grows multiplicatively. `grouped-category` shows two or more levels of labels, such as year and then quarter. Some axis types come from the enterprise bundle, such as the angle and radius axes used by radial charts.

## 18: What is a time axis and how do you use it?

A time axis (`type: "time"`) places points by date. The data values for the x key should be `Date` objects or timestamps, and the axis picks tick intervals based on the visible range. Use it for time series instead of a category axis when the gaps between dates matter.

```ts
const data = [
  { date: new Date("2026-01-01"), value: 10 },
  { date: new Date("2026-01-08"), value: 14 },
];

AgCharts.create({
  container,
  data,
  axes: {
    x: { type: "time", position: "bottom" },
    y: { type: "number", position: "left" },
  },
  series: [{ type: "line", xKey: "date", yKey: "value" }],
});
```

## 19: How do you make a chart fill its container?

Give the container an explicit size, for example a `height` in CSS and a width from its parent. The chart reads the container's dimensions when it is created and redraws to fit. A container with zero height is the most common reason for a blank chart, because the chart draws into a box with no area.

```css
.chart-host {
  width: 100%;
  height: 420px;
}
```

## 20: Why does a chart need a sized container?

The chart sizes its canvas from the container, so an element that has no height collapses to zero and nothing is visible. Flex and grid layouts can also give the container zero height until the layout is complete. Set the size in CSS, not only in JavaScript, and check that the parent has a size too. If the page layout depends on the chart, reserve the height up front to avoid layout shift.

## 21: How do you set a chart theme?

Use the `theme` option. You can pass the name of a built-in theme as a string, or an object with `baseTheme` and optional `overrides`. The theme controls the default colors, fonts, spacing and gridlines. Changing the theme later with `update` redraws the whole chart.

```ts
AgCharts.create({
  container,
  data,
  series,
  theme: "ag-default-dark",
});
```

## 22: Which built-in themes does AG Charts provide?

The type definitions list the `ag-default`, `ag-sheets`, `ag-polychroma`, `ag-vivid`, `ag-material`, `ag-financial` and `ag-opal` families, plus `-dark` variants for each, and the `ag-opal-financial` pair. Pick a theme that matches the rest of your app, and use the dark variant when the page has a dark background so the axes and labels stay readable.

## 23: How do you change the color palette?

Put the colors in `theme.overrides`, under the `palette` key. Colors listed there are used for series in order, so the first series takes the first color. This keeps the theme's other defaults in place and only changes the series colors, which is the usual reason to customize a palette.

```ts
theme: {
  baseTheme: "ag-default",
  palette: {
    fills: ["#2563eb", "#16a34a", "#f59e0b"],
    strokes: ["#1e40af", "#15803d", "#b45309"],
  },
},
```

## 24: What is the difference between baseTheme and overrides in a theme?

`baseTheme` names the starting theme, which supplies all the defaults. `overrides` is a second object that changes specific parts of that theme, such as the palette, the axis styling or the series defaults. Keep `baseTheme` set so that anything you do not override still follows a tested design, instead of starting from an empty theme.

## 25: How do you show and customize tooltips?

Tooltips are on by default. You can turn them off with `tooltip.enabled`, or change the content with a `renderer` function in the series or the chart tooltip options. The renderer returns an object with fields such as `heading`, `title` and `data`, which the library formats for you. Return plain values here so that the library escapes them consistently.

```ts
series: [
  {
    type: "bar",
    xKey: "month",
    yKey: "sales",
    tooltip: {
      renderer: ({ datum, xKey, yKey }) => ({
        title: String(datum[xKey]),
        data: [{ label: "Sales", value: `${datum[yKey]} units` }],
      }),
    },
  },
],
```

## 26: How do you set the chart background and padding?

Use `background` to set the fill of the chart area and `padding` to set the space between the chart edge and the plot. Padding is a number in pixels, or an object with `top`, `right`, `bottom` and `left` keys. Adjust padding when labels get clipped at the edge of the container.

```ts
AgCharts.create({
  container,
  data,
  series,
  background: { fill: "#fafafa" },
  padding: { top: 24, right: 16, bottom: 16, left: 16 },
});
```

## 27: What does AgCharts.create return?

It returns an `AgChartInstance`. The instance is the handle you use after the first render: call `update` or `updateDelta` to change the chart, `download` or `getImageDataURL` to export it, `getOptions` to read the current options, and `destroy` to remove it. Keep the instance in a variable whenever you plan to change the chart later.

## 28: How do you update an existing chart?

Call `update` on the instance with a complete options object. The promise it returns resolves after the new state is drawn, so you can await it before reading the chart or taking a snapshot. Passing a full object replaces the previous options, so include `container` again and every setting you still want.

```ts
const chart = AgCharts.create({ container, data: rows, series });

async function refresh(newRows: typeof rows) {
  await chart.update({ container, data: newRows, series });
}
```

## 29: How do you change part of a chart with updateDelta?

`updateDelta` takes a partial options object and merges it into the current options, so you only pass the properties that change. Use it for small changes such as a new title or a theme switch, where rebuilding the whole options object would be noisy. It returns a promise like `update`.

```ts
await chart.updateDelta({
  title: { text: "Sales, Q2" },
});
```

## 30: How do you destroy a chart?

Call `destroy()` on the instance. It removes the canvas and the DOM overlays, and it releases the listeners that the chart attached to the window and the container. Call it in the cleanup step of your component (for example `useEffect` or `ngOnDestroy`) so the chart does not keep running after its element is removed.

```ts
const chart = AgCharts.create({ container, data, series });

// later, when the view is removed
chart.destroy();
```

## 31: What does getOptions return?

`getOptions()` returns the options object the chart currently uses. The object reflects the state after `create`, `update` and `updateDelta`, so it is the right source when you need to merge a change into the existing configuration. Do not mutate the returned object and expect the chart to change; pass a new object to `update` or `updateDelta` instead.

## 32: How do you export a chart as an image?

Call `download()` on the instance to start a browser download of the chart. You can pass `fileName` and the image `width` and `height`. The image format is chosen from the `fileFormat` option, which accepts `image/png` or `image/jpeg`. The method returns a promise that resolves after the download is started.

```ts
await chart.download({ fileName: "sales-q1", fileFormat: "image/png" });
```

## 33: What is the difference between download and getImageDataURL?

`download` starts a browser download of the image and returns once that starts. `getImageDataURL` returns a promise that resolves to a base64 data URL, which you can put in an `<img>` tag, upload to a server, or pass to a PDF library. Use `getImageDataURL` whenever your code needs the image data, and `download` when the user should receive a file.

```ts
const url = await chart.getImageDataURL({ width: 1200, height: 600 });
await fetch("/api/reports/chart", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ image: url }),
});
```

## 34: How do you show a message when there is no data?

Use the `overlays` option. The `noData` overlay shows its `text` when the chart has no data to draw. Other overlays cover loading and the case where no series is visible. The overlay is drawn on top of the chart, so the text appears in place of the plot and does not need your own markup.

```ts
AgCharts.create({
  container,
  data: [],
  series,
  overlays: {
    noData: { text: "No sales recorded this month" },
  },
});
```

## 35: How do you give a chart an accessible name?

Set `ariaLabel` on the chart options. Screen readers announce it when focus enters the chart, so write a short sentence that says what the chart shows, for example "Monthly sales for 2026". Add a text summary near the chart too, because a canvas cannot be read by assistive technology on its own.

```ts
AgCharts.create({
  container,
  ariaLabel: "Monthly sales for 2026, bar chart",
  data,
  series,
});
```

## 36: How do you set the locale of a chart?

The `locale` option takes an object whose `localeText` field maps text ids to the strings the chart shows, such as the labels for the built-in buttons and menus. The package exports `AG_CHARTS_LOCALE_EN_US` as the default English set. Spread it and override only the ids you translate. Number and date formatting is controlled separately by the formatters on the axes and tooltips, so set those too when you localize a chart.

```ts
import { AgCharts, AG_CHARTS_LOCALE_EN_US } from "ag-charts-community";

const deOverrides: Record<string, string> = {
  // translate only the ids your chart shows
};

AgCharts.create({
  container,
  data,
  series,
  locale: { localeText: { ...AG_CHARTS_LOCALE_EN_US, ...deOverrides } },
});
```

## 37: What does AgCharts.getInstance do?

`AgCharts.getInstance(element)` returns the `AgChartInstance` that is attached to a DOM element, or `undefined` when no chart was created there. Use it when a part of your code only has the element, for example an event handler that receives the container, and needs to call `update` or `destroy` on the chart.

```ts
const instance = AgCharts.getInstance(document.getElementById("sales-chart")!);
await instance?.update({
  container: document.getElementById("sales-chart")!,
  data,
  series,
});
```

## 38: How do you change the font size of the axis labels?

Set the label options on the axis. Each axis has a `label` object that takes styling keys such as `fontSize`, `fontWeight` and `color`. Changing these keeps the rest of the axis, such as its line and ticks, at the theme defaults.

```ts
axes: { x: { type: "category", position: "bottom", label: { fontSize: 12, color: "#475569" } }, y: { type: "number", position: "left", label: { fontSize: 12 } } },
```

## 39: How do you format axis labels and values?

Use a `formatter` on the axis label to change how each tick is displayed. The formatter receives the tick value and returns a string. For currency or locale-specific numbers, use `Intl.NumberFormat` inside the formatter instead of building the text by hand, so decimals and grouping follow the user's locale.

```ts
const money = new Intl.NumberFormat("en-US", { style: "currency", currency: "USD", maximumFractionDigits: 0 });

axes: { y: {
    type: "number",
    position: "left",
    label: { formatter: ({ value }) => money.format(Number(value)) },
  } },
```

## 40: How do you show values as data labels on bars?

Turn on `label` on the series. The series `label` option has an `enabled` flag, and you can set a `formatter` for the text. Data labels are drawn at the end of each bar, so keep the axis range large enough or the labels get clipped at the edge of the plot.

```ts
series: [
  {
    type: "bar",
    xKey: "month",
    yKey: "sales",
    label: { enabled: true, placement: "outside-end" },
  },
],
```

## 41: How do you make a horizontal bar chart?

Set `direction` to `"horizontal"` on the bar series. With a horizontal direction, the category axis moves to the left and the number axis moves to the bottom, so update the axis positions to match. Using the wrong positions is the most common mistake here.

```ts
AgCharts.create({
  container,
  data,
  axes: {
    y: { type: "category", position: "left" },
    x: { type: "number", position: "bottom" },
  },
  series: [
    { type: "bar", direction: "horizontal", xKey: "month", yKey: "sales" },
  ],
});
```

## 42: How do you make a pie chart?

Use a `pie` series with `angleKey` set to the numeric field. Each row becomes a slice, and the slice size is the value divided by the total. Pie charts do not use axes, so omit the `axes` option. Put labels in `calloutLabelKey` if you want names outside the slices.

```ts
AgCharts.create({
  container,
  data: [
    { browser: "Chrome", share: 64 },
    { browser: "Safari", share: 19 },
    { browser: "Firefox", share: 3 },
  ],
  series: [{ type: "pie", angleKey: "share", calloutLabelKey: "browser" }],
});
```

## 43: How do you make a donut chart?

Use a `donut` series. It works like a pie, with `angleKey` for the value, and it adds `innerRadiusRatio` to set the size of the hole. A ratio close to 0.5 gives a classic donut, and a value of 0 turns it back into a pie.

```ts
series: [
  { type: "donut", angleKey: "share", calloutLabelKey: "browser", innerRadiusRatio: 0.6 },
],
```

## 44: How do you make a scatter chart?

Use a `scatter` series with `xKey` and `yKey` set to numeric fields. Scatter charts need number axes on both sides, so set `type: "number"` for the bottom and left axes. Each row becomes one marker, and a `sizeKey` can add a third variable as marker size, which turns it into a bubble chart.

```ts
AgCharts.create({
  container,
  data: [
    { height: 170, weight: 65 },
    { height: 182, weight: 80 },
  ],
  axes: {
    x: { type: "number", position: "bottom" },
    y: { type: "number", position: "left" },
  },
  series: [{ type: "scatter", xKey: "height", yKey: "weight" }],
});
```

## 45: How do you make an area chart?

Use an `area` series with the same `xKey` and `yKey` as a line. The area is filled from the line down to the x axis. With several area series, stacking them is usually clearer than overlapping fills, and you can set `stacked: true` on the series to do that.

```ts
series: [
  { type: "area", xKey: "month", yKey: "desktop", stacked: true },
  { type: "area", xKey: "month", yKey: "mobile", stacked: true },
],
```

## 46: How do you add markers to a line?

Use a `line` series and set its `marker` option. The marker has a `enabled` flag, a `size` and a `shape` such as `"circle"`. Markers help readers see the exact data points, which matters for sparse data where a plain line hides the values.

```ts
series: [
  {
    type: "line",
    xKey: "month",
    yKey: "sales",
    marker: { enabled: true, size: 8, shape: "circle" },
  },
],
```

## 47: What is a histogram series?

A histogram groups numeric values into bins and draws one bar per bin. You give it the raw values with `xKey`, and the series counts the rows in each bin for you. Use it to show a distribution, such as response times or order sizes, when you do not want to bin the data yourself.

```ts
series: [{ type: "histogram", xKey: "responseMs", binCount: 20 }],
```

## 48: What does a bubble series need?

A bubble series needs `xKey`, `yKey` and `sizeKey`. The `sizeKey` field sets the radius of each bubble, so larger values draw larger circles. Keep the size scale honest: bubble area should grow with the value, so compare visual size against the data carefully before you publish the chart.

```ts
series: [{ type: "bubble", xKey: "gdp", yKey: "lifeExpectancy", sizeKey: "population" }],
```

## 49: How do you stack bar or area series?

Set `stacked: true` on each series that should stack. Series with the same type and axis that share this flag stack on top of each other in the order given. Use `grouped: true` on a bar series when you want the bars side by side instead, and avoid mixing stacked and grouped series on one axis because the result is hard to read.

```ts
series: [
  { type: "bar", xKey: "month", yKey: "online", stacked: true },
  { type: "bar", xKey: "month", yKey: "store", stacked: true },
],
```

## 50: How do the React and Angular wrappers relate to AgCharts.create?

AG Charts publishes separate wrapper packages for React, Angular and Vue, such as `ag-charts-react` and `ag-charts-angular`. A wrapper takes the same options object that `AgCharts.create` takes, adds the container for you, and manages the chart's lifecycle for its framework. The `series`, `axes` and `theme` options you learn here carry over unchanged, so learn the core library first. Each framework has its own file in this section for the lifecycle details.

# Moderate Questions (51-100)

## 51: How do you make a chart resize with its container?

AG Charts sizes itself from the container, but the container has to change size for the chart to follow. Wrap the chart host in a layout that sets a fixed or fractional size, and call `updateDelta` with new `width` and `height` values when your own resize logic runs. A `ResizeObserver` on the host element is the reliable trigger, because window resize events miss changes made by a sidebar or a split pane.

```ts
const host = document.getElementById("sales-chart")!;
const chart = AgCharts.create({ container: host, data, series });

const observer = new ResizeObserver(([entry]) => {
  const { width, height } = entry.contentRect;
  void chart.updateDelta({
    width: Math.floor(width),
    height: Math.floor(height),
  });
});
observer.observe(host);

// on teardown
observer.disconnect();
chart.destroy();
```

## 52: How do you update the data of a chart?

Pass a new `data` array in `updateDelta`, or in `update` with the full options. The chart redraws from the new rows, and when animations are on it moves the marks from the old values to the new ones. Build a new array rather than mutating the existing rows in place, so the change is explicit and easy to test.

```ts
const rows = await fetchSales();
await chart.updateDelta({ data: rows });
```

## 53: What is applyTransaction and when do you use it?

`applyTransaction` changes the data with a set of additions, updates and removals instead of a new array. It takes an object with `add`, `update` and `remove` arrays of rows. Use it for live feeds where most rows stay the same, because it avoids sending the full dataset every time and keeps the animation focused on the changed rows.

```ts
await chart.applyTransaction({
  add: [{ month: "Apr", sales: 150 }],
  update: [{ month: "Mar", sales: 110 }],
  remove: [],
});
```

## 54: How do you register modules for the whole app?

Call `ModuleRegistry.registerModules` once, before the first chart is created. Pass the modules you need, or a bundle such as `AllCommunityModule` or `AllEnterpriseModule`. Modules are registered in a global registry, so every chart on the page can use them afterwards. Do this in your app's entry file, not inside a component that might render many times.

```ts
import { ModuleRegistry, AllEnterpriseModule } from "ag-charts-enterprise";

ModuleRegistry.registerModules(AllEnterpriseModule);
```

## 55: How do you register modules for one chart only?

Pass them in `params.modules` to `AgCharts.create`. The chart gets a child scope that adds those modules on top of whatever is registered globally, and other charts are not affected. This is useful when one page needs an extra series type and the rest of the app should keep the smaller set.

```ts
import {
  AgCharts,
  LineSeriesModule,
  NumberAxisModule,
  CategoryAxisModule,
} from "ag-charts-community";

AgCharts.create(
  { container, data, series: [{ type: "line", xKey: "month", yKey: "sales" }] },
  { modules: [LineSeriesModule, NumberAxisModule, CategoryAxisModule] },
);
```

## 56: How do you check whether a module is registered?

Call `isModuleRegistered` on the chart instance with the exported module name, such as `"LineSeriesModule"`. It returns `true` when the module is visible to that chart, either globally or through `params.modules`. Bundles such as `AllCommunityModule` are not module names, so check for the individual module instead.

```ts
if (!chart.isModuleRegistered("HeatmapSeriesModule")) {
  console.warn(
    "Heatmap module is missing; register AllEnterpriseModule first.",
  );
}
```

## 57: What is the AllCommunityModule bundle?

`AllCommunityModule` is an array of every community module, so registering it is the easiest way to get the full free feature set. It is a good default for prototypes and apps that use most of the community types. For production builds where bundle size matters, register only the series and axis modules you use.

## 58: How do you reduce the bundle size?

Import and register only the modules your charts need, for example `LineSeriesModule` and `NumberAxisModule`, instead of the bundle. The packages mark their side effects so bundlers can drop unused code, but registering the whole bundle still pulls in every module. Measure the output with your bundler's report, and compare the gzipped size before and after the change.

```ts
import {
  ModuleRegistry,
  LineSeriesModule,
  NumberAxisModule,
  CategoryAxisModule,
} from "ag-charts-community";

ModuleRegistry.registerModules([
  LineSeriesModule,
  NumberAxisModule,
  CategoryAxisModule,
]);
```

## 59: How do you set the enterprise license key?

Call `LicenseManager.setLicenseKey` once in your app's entry file, before you create the first enterprise chart. The key is stored for the whole page, so one call covers every chart. Keep the key in an environment variable or a secret store and inject it at build time, rather than hard-coding it in the source.

```ts
import { LicenseManager } from "ag-charts-enterprise";

// Injected at build time or from runtime config, never hard-coded in source.
const licenseKey = String(document.documentElement.dataset.agChartsKey);
LicenseManager.setLicenseKey(licenseKey);
```

## 60: What is the watermark on enterprise charts?

Without a valid license key, enterprise charts draw a watermark on top of the plot. The license manager decides whether the watermark is shown. The fix is a valid key for the domain and version you deploy, so treat the watermark as a licensing signal, not a styling problem.

## 61: Why must the community and enterprise versions match?

The enterprise package depends on `ag-charts-community` at one exact version, so the two must be the same release. A mismatch is not a supported setup and can break charts in ways that are hard to trace. Upgrade both packages in the same change and pin the versions in your lockfile.

```json
{
  "dependencies": {
    "ag-charts-community": "15.0.0",
    "ag-charts-enterprise": "15.0.0"
  }
}
```

## 62: How do you switch to a dark theme?

Use the `-dark` variant of a built-in theme, such as `ag-default-dark`, in the `theme` option. The dark variant changes the background, text, gridlines and default palette together, so you do not need to set each color by hand. If your app switches themes at runtime, call `updateDelta` with the new theme name.

```ts
await chart.updateDelta({ theme: isDark ? "ag-default-dark" : "ag-default" });
```

## 63: How do you style a series with fill and stroke?

Series accept `fill`, `stroke` and `strokeWidth` options. These apply to the marks the series draws, such as bar bodies or line strokes, and they override the palette for that series only. Use them for a single highlighted series, and keep the palette for the general look so the chart stays consistent with the theme.

```ts
series: [
  { type: "bar", xKey: "month", yKey: "sales", fill: "#0f766e", stroke: "#115e59", strokeWidth: 1 },
],
```

## 64: How do you customize a tooltip with a heading and rows?

Return `heading`, `title`, `symbol` and `data` from the tooltip renderer. `data` is an array of rows, each with a `label` and a `value`, and the library formats the layout. Keep every value a string or number, since the renderer's result types accept text and numbers, and let the library draw the styling.

```ts
tooltip: {
  renderer: ({ datum }) => ({
    heading: "Sales report",
    data: [
      { label: "Revenue", value: `$${datum.revenue.toLocaleString("en-US")}` },
      { label: "Orders", value: String(datum.orders) },
    ],
  }),
},
```

## 65: Why should you avoid innerHTML in tooltip and overlay content?

Tooltips and series labels are plain text from the library's point of view, so data values from your API are drawn as text and not as markup. The overlay renderers are different: they return an `HTMLElement`, so whatever you put in that element is DOM. If user-supplied strings go into an overlay, set them with `textContent` or build the nodes with `createElement`, not with `innerHTML`, to stop script injection.

```ts
overlays: {
  noData: {
    renderer: () => {
      const el = document.createElement("div");
      el.className = "empty-state";
      el.textContent = `No rows for ${filterLabel}`;
      return el;
    },
  },
},
```

## 66: How do you format numbers in tooltips and labels?

Use `Intl.NumberFormat` in the formatter or the renderer, so the separators and currency follow the user's locale. Create the formatter once at module level and reuse it, because building a new formatter for every label is slow when a chart draws hundreds of labels.

```ts
const usd = new Intl.NumberFormat("en-US", { style: "currency", currency: "USD" });

tooltip: {
  renderer: ({ datum }) => ({ data: [{ label: "Sales", value: usd.format(datum.sales) }] }),
},
```

## 67: How do you use a time axis with a custom date format?

Use a time axis for `Date` values and pass a `label.format` string or a `formatter` that calls `Intl.DateTimeFormat`. The axis chooses tick positions by itself, so a formatter that only changes the text is usually enough. Keep the same time zone in the formatter and in the data, otherwise the ticks show dates one day off.

```ts
const day = new Intl.DateTimeFormat("en-GB", { day: "2-digit", month: "short", timeZone: "UTC" });

axes: { x: { type: "time", position: "bottom", label: { formatter: ({ value }) => day.format(new Date(value)) } } },
```

## 68: How do you use a log axis?

Set `type: "log"` on the number axis that holds the values. A log axis spaces each power of ten evenly, which shows growth rates and values that differ by orders of magnitude. Every value must be greater than zero, or the points will not draw, so filter or offset the data before you pass it to the chart.

```ts
axes: { x: { type: "category", position: "bottom" }, y: { type: "log", position: "left" } },
```

## 69: How do you add a horizontal reference line?

Use cross lines. The `CrossLinesModule` ships with the community package, and you add a `crossLines` entry to an axis with a `value` and optional label. This is the simplest way to mark a target or a threshold, and it stays in place when the chart updates.

```ts
import {
  AgCharts,
  ModuleRegistry,
  CrossLinesModule,
  NumberAxisModule,
  CategoryAxisModule,
} from "ag-charts-community";

ModuleRegistry.registerModules([
  CrossLinesModule,
  NumberAxisModule,
  CategoryAxisModule,
]);

AgCharts.create({
  container,
  data,
  series,
  axes: {
    x: { type: "category", position: "bottom" },
    y: {
      type: "number",
      position: "left",
      crossLines: [{ type: "line", value: 150, label: { text: "Target" } }],
    },
  },
});
```

## 70: How do you hide a series from the legend?

Set `showInLegend: false` on the series. The series still draws on the chart but has no legend entry, which is useful for helper lines such as a trend or a reference series. Users can still see it in the tooltip, so decide whether that is what you want.

```ts
series: [
  { type: "line", xKey: "month", yKey: "trend", showInLegend: false },
],
```

## 71: How does the legend toggle series visibility?

By default, clicking a legend item hides or shows the matching series. The chart keeps the data and the axes, so the scale does not jump unless the visible series had the largest values. If you want the scale to stay fixed, set the axis minimum and maximum explicitly, so hiding a series does not change what the reader compares.

```ts
axes: { y: { type: "number", position: "left", min: 0, max: 1000 } },
```

## 72: How do you control the minimum and maximum of an axis?

Set `min` and `max` on the number axis. Leave one of them out to let the chart pick it from the data. Fixed limits are useful when you compare two charts side by side, because both need the same scale to make the comparison fair.

```ts
axes: { y: { type: "number", position: "left", min: 0, max: 500, nice: true } },
```

## 73: What does nice do on an axis?

`nice` rounds the axis limits to convenient numbers, such as 0 and 500 instead of 3.2 and 487. Turn it off when you need the axis to end exactly at the data, for example when a chart shows a percentage of a fixed total.

## 74: How do you show only one series at runtime?

Set the `visible` flag of each series in code, and keep the legend enabled so users can still toggle series themselves. Send the whole `series` array with the changed `visible` values, since a partial array replaces the old one.

```ts
await chart.updateDelta({
  series: [
    { type: "line", xKey: "month", yKey: "sales", visible: true },
    { type: "line", xKey: "month", yKey: "returns", visible: false },
  ],
});
```

## 75: How do you make bars look grouped by a second category?

Use a `grouped-category` axis when the data has a parent level and a child level, such as region and then store. The axis draws the parent labels under the child labels and spaces the groups for you. Each row needs both keys, and the series reads the child key for its x value.

```ts
axes: { x: { type: "grouped-category", position: "bottom" }, y: { type: "number", position: "left" } },
```

## 76: How do you turn on zoom for a chart?

Zoom is an enterprise feature. Register `ZoomModule` (or `AllEnterpriseModule`) and set `zoom.enabled` to `true` on the chart. Users can then drag or scroll over the plot to zoom into a range. Zoom changes the visible range of the axes, so it works best with time or number axes where a sub-range has meaning.

```ts
import { AgCharts, ModuleRegistry, ZoomModule } from "ag-charts-enterprise";

ModuleRegistry.registerModules([ZoomModule]);

AgCharts.create({
  container,
  data,
  series,
  zoom: { enabled: true },
});
```

## 77: How do you add a navigator for range selection?

The navigator is a small preview strip below the chart that lets the user choose the visible range. It is an enterprise feature, so register `NavigatorModule` and set `navigator.enabled`. It pairs well with a time axis and a large dataset, because the user can select a period without the main chart drawing every point at full detail.

```ts
import {
  AgCharts,
  ModuleRegistry,
  NavigatorModule,
} from "ag-charts-enterprise";

ModuleRegistry.registerModules([NavigatorModule]);

AgCharts.create({ container, data, series, navigator: { enabled: true } });
```

## 78: How do you synchronize two charts?

The sync feature keeps the zoom, crosshair or selection of charts that share a group. Register `SyncModule` from the enterprise package and give each chart the same `sync.groupId`. A user who zooms into one chart sees the same range in the others, which suits a set of related charts on one dashboard.

```ts
import { AgCharts, ModuleRegistry, SyncModule } from "ag-charts-enterprise";

ModuleRegistry.registerModules([SyncModule]);

const shared = { groupId: "sales-dashboard" };
AgCharts.create({
  container: revenueEl,
  data: revenue,
  series: revenueSeries,
  sync: shared,
});
AgCharts.create({
  container: ordersEl,
  data: orders,
  series: orderSeries,
  sync: shared,
});
```

## 79: How do you add crosshairs and a band highlight?

Crosshairs are an enterprise feature. Register `CrosshairModule` and set `crosshair.enabled` on the axis or the chart. A crosshair follows the pointer and shows the exact value on each axis, which helps users read values on dense charts without relying only on tooltips.

```ts
import {
  ModuleRegistry,
  CrosshairModule,
  BandHighlightModule,
} from "ag-charts-enterprise";

ModuleRegistry.registerModules([CrosshairModule, BandHighlightModule]);
```

## 80: How do you add a right-click context menu?

The context menu is an enterprise feature. Register `ContextMenuModule` and set `contextMenu.enabled`. Use it for export and the standard chart actions; for application logic such as drill-downs, handle the click event on the chart and keep the menu for the standard actions.

```ts
import {
  AgCharts,
  ModuleRegistry,
  ContextMenuModule,
} from "ag-charts-enterprise";

ModuleRegistry.registerModules([ContextMenuModule]);

AgCharts.create({ container, data, series, contextMenu: { enabled: true } });
```

## 81: How do you add error bars to a series?

Error bars show a range around each value, such as a confidence interval. Register `ErrorBarsModule` and set `errorBars` on the series with the keys for the lower and upper values. The keys tell the series which row fields hold the bounds, so the data needs those columns even if the line itself uses one value.

```ts
import {
  AgCharts,
  ModuleRegistry,
  ErrorBarsModule,
} from "ag-charts-enterprise";

ModuleRegistry.registerModules([ErrorBarsModule]);

AgCharts.create({
  container,
  data,
  series: [
    {
      type: "line",
      xKey: "month",
      yKey: "mean",
      errorBars: { yLowerKey: "low", yUpperKey: "high" },
    },
  ],
});
```

## 82: How do you control animations?

Set `animation.enabled` and `animation.duration`, or call `skipAnimations()` once for a single update. Animations are an enterprise feature, so the community package draws changes without the motion. Animations help users follow a change, but they hurt when many charts update together, so disable them for dashboards that refresh every few seconds.

```ts
await chart.updateDelta({ animation: { enabled: false } });
chart.skipAnimations();
```

## 83: How do you read and set the selection?

Use `getSelection()` to read the selected items and `setSelection()` to replace them, with `clearSelection()` to reset. Selection is available when the selection module is registered. A typical use is to mirror the selected chart points into a table, so the user can click either one and see the other respond.

```ts
const selected = [...chart.getSelection()];
console.log(selected.length, "selected points");

chart.clearSelection();
```

## 84: How do you show a color scale with a gradient legend?

A gradient legend maps a numeric range to colors, and it is the usual legend for heatmaps and bubble colors. It is an enterprise feature, so register `GradientLegendModule` and set `gradientLegend.enabled`. Pick a sequential palette for values that go from low to high, and a diverging one when the midpoint matters.

```ts
import {
  AgCharts,
  ModuleRegistry,
  GradientLegendModule,
} from "ag-charts-enterprise";

ModuleRegistry.registerModules([GradientLegendModule]);

AgCharts.create({ container, data, series, gradientLegend: { enabled: true } });
```

## 85: How do you make a heatmap?

Use a `heatmap` series from the enterprise package. It needs an x key, a y key and a color key, and each row is one cell in the grid. Use category axes on both sides, and add a gradient legend so readers can map colors back to values.

```ts
AgCharts.create({
  container,
  data: [
    { weekday: "Mon", hour: "09", count: 12 },
    { weekday: "Mon", hour: "10", count: 30 },
    { weekday: "Tue", hour: "09", count: 18 },
  ],
  axes: {
    x: { type: "category", position: "bottom" },
    y: { type: "category", position: "left" },
  },
  series: [
    { type: "heatmap", xKey: "hour", yKey: "weekday", colorKey: "count" },
  ],
});
```

## 86: How do you make a waterfall chart?

Use the `waterfall` series from the enterprise package with a category x axis and the value key. The series shows each step as a bar that starts where the previous one ended, which makes it good for showing how a total builds up. Mark the totals in the data so the first and last bars start from zero.

```ts
series: [
  {
    type: "waterfall",
    xKey: "step",
    yKey: "amount",
    totals: [{ totalType: "total", index: 2, axisLabel: "Closing" }],
  },
],
```

## 87: How do you make a candlestick chart?

A `candlestick` series from the enterprise package takes open, high, low and close keys. The body shows the open and close values and the wick shows the range. Use a time axis for the x values, because candlesticks are usually shown over dates and gaps on the axis matter for the reader.

```ts
series: [
  {
    type: "candlestick",
    xKey: "date",
    openKey: "open",
    highKey: "high",
    lowKey: "low",
    closeKey: "close",
  },
],
```

## 88: How do you create a financial chart?

Use `AgCharts.createFinancialChart` from the enterprise package. It sets up a chart with a time axis and financial presets, and it takes the same options object with series that are financial types. Use it when you want the preset look and behavior, and the general `create` method when you need full control over axes.

```ts
import {
  AgCharts,
  FinancialChartModule,
  ModuleRegistry,
  CandlestickSeriesModule,
} from "ag-charts-enterprise";

ModuleRegistry.registerModules([FinancialChartModule, CandlestickSeriesModule]);

AgCharts.createFinancialChart({
  container,
  data: prices,
  dateKey: "date",
  openKey: "open",
  highKey: "high",
  lowKey: "low",
  closeKey: "close",
});
```

## 89: How do you make a gauge?

Use `AgCharts.createGauge` from the enterprise package. Gauge options are flat rather than a `series` array: set `type` to `"radial-gauge"` or `"linear-gauge"` and pass the `value` to show. A gauge shows one value against a range, such as a score or a progress bar, and each gauge is a full chart instance, so keep the number on a page small.

```ts
import {
  AgCharts,
  RadialGaugeModule,
  ModuleRegistry,
} from "ag-charts-enterprise";

ModuleRegistry.registerModules([RadialGaugeModule]);

AgCharts.createGauge({
  container,
  type: "radial-gauge",
  value: 72,
});
```

## 90: How do you make a quadrant chart?

Use `AgCharts.createQuadrantChart`, which is an enterprise preset for a two-by-two grid with labeled regions. It is useful for prioritization charts, such as effort against impact, where each item is a point placed in a quadrant. Register `QuadrantChartModule` first, since the preset ships as a bundle.

```ts
import {
  AgCharts,
  ModuleRegistry,
  QuadrantChartModule,
} from "ag-charts-enterprise";

ModuleRegistry.registerModules([QuadrantChartModule]);

AgCharts.createQuadrantChart({
  container,
  data: [{ name: "Refactor auth", effort: 3, impact: 8 }],
  xKey: "effort",
  yKey: "impact",
  labelKey: "name",
});
```

## 91: How do you make a sankey chart?

Use a `sankey` series from the enterprise package. Each row is a link with a `from` node, a `to` node and a size value. Sankey charts show flows, such as traffic from sources to pages, and the node positions are computed from the links, so keep the number of nodes reasonable to stay readable.

```ts
series: [{ type: "sankey", fromKey: "from", toKey: "to", sizeKey: "visits" }],
```

## 92: How do you make a treemap?

Use a `treemap` series from the enterprise package with a hierarchy of rows. Each rectangle's area is proportional to its value, which makes the biggest parts easy to spot. Treemaps are good for part-to-whole data with many categories, but they are hard to compare precisely, so pair them with a table when exact numbers matter.

```ts
series: [{ type: "treemap", labelKey: "name", sizeKey: "size", colorKey: "growth" }],
```

## 93: How do you draw a map?

Map series come from the enterprise package. `map-shape` draws polygons from GeoJSON features, and `map-marker` places points on the shapes. You need the GeoJSON data and a projection that suits the region, and the file size matters on the client, so simplify the shapes before shipping them to the browser.

```ts
import {
  AgCharts,
  ModuleRegistry,
  MapShapeSeriesModule,
  MapMarkerSeriesModule,
} from "ag-charts-enterprise";

ModuleRegistry.registerModules([MapShapeSeriesModule, MapMarkerSeriesModule]);

AgCharts.create({
  container,
  series: [
    {
      type: "map-shape",
      topology: worldGeoJson,
      idKey: "name",
      colorKey: "population",
    },
  ],
});
```

## 94: How do you save and restore a chart's state?

Call `getState()` to get a serializable object that describes the current chart state, and `setState()` with that object to restore it later. Store the object in local storage or your backend when you need to remember a user's view, such as the zoom range or the selection. Restore it after `create`, and keep the stored object small so it loads quickly.

```ts
const state = chart.getState();
localStorage.setItem("sales-chart-state", JSON.stringify(state));

const saved = localStorage.getItem("sales-chart-state");
if (saved) await chart.setState(JSON.parse(saved));
```

## 95: How do you show a large dataset without freezing the page?

Reduce what the chart has to draw. Aggregate the data on the server into the bucket size the chart needs, such as hourly rather than per second, and send only the visible range when the user zooms. For very large series, use the enterprise `dataSource` option so the chart asks for a window of rows instead of loading everything at once.

```ts
AgCharts.create({
  container,
  series,
  axes: { x: { type: "time", position: "bottom" } },
  dataSource: {
    getData: async ({ windowStart, windowEnd }) =>
      fetchRows(windowStart, windowEnd),
  },
});
```

## 96: How do you test a chart in unit tests?

A canvas does not give a reliable result in a DOM-only test environment, so most teams test the options rather than the pixels. Build the options with a function, assert on the object it returns, and unit test the formatters and renderers as plain functions. Use a browser test runner such as Playwright for the full chart, and check the rendered output with an image snapshot.

```ts
import { describe, expect, it } from "vitest";
import { buildSalesOptions } from "./sales-options";

describe("buildSalesOptions", () => {
  it("uses the category x axis", () => {
    const options = buildSalesOptions([{ month: "Jan", sales: 1 }]);
    expect(options.axes?.x).toMatchObject({ type: "category" });
  });
});
```

## 97: How do you snapshot a chart in an end-to-end test?

Use `getImageDataURL` to get the image of the chart, then compare it with a stored baseline. Wait for the chart to finish drawing first by awaiting `waitForUpdate()`, and turn off animations so the snapshot is stable. Compare images with a tolerance, because anti-aliasing and font rendering vary between machines.

```ts
await chart.waitForUpdate();
chart.skipAnimations();
const dataUrl = await chart.getImageDataURL({ width: 800, height: 400 });
```

## 98: How do you load a custom font for a chart?

Set the font family in the theme or on the label options, and make sure the browser has the font loaded before the chart draws. The `loadGoogleFonts` option lets the chart load the fonts it needs from Google Fonts, but for self-hosted fonts you load them with `@font-face` and wait for `document.fonts.ready` before you create the chart, so the text does not redraw with a fallback font.

```ts
await document.fonts.ready;
const chart = AgCharts.create({
  container,
  data,
  series,
  theme: {
    baseTheme: "ag-default",
    overrides: { common: { title: { fontFamily: "Inter" } } },
  },
});
```

## 99: How do you use AG Charts under a strict Content Security Policy?

Chart styles are injected as a `<style>` element by default, which a strict policy can block. Pass the nonce from your server in `styleNonce`, or turn off `injectStyles` and supply the stylesheet yourself from your own CSS file. Charts also draw on canvas, so most CSP problems come from the injected styles and any Google Fonts request, not from the drawing itself.

```ts
AgCharts.create({
  container,
  data,
  series,
  styleNonce: document.querySelector<HTMLMetaElement>('meta[name="csp-nonce"]')
    ?.content,
});
```

## 100: How does AG Charts relate to AG Grid's integrated charts?

AG Grid's integrated charting uses AG Charts internally, so a grid with charting enabled already gives you the chart library's features for that grid's data. Use the standalone package when the chart is not tied to a grid, such as a dashboard tile or a report page. Both approaches use the same options and the same license, so the choice mostly depends on where the data comes from.

# Advanced Questions (101-150)

## 101: How does the module system work inside AG Charts?

Each feature is a module definition: a series, an axis, a chart type, a preset or a plain feature such as the legend. A module declares the services it needs and the option locations it adds to the options object, so the options validator knows which keys are valid for a chart. A chart only includes the modules visible to it, which is how the library stays tree-shakable and why a missing module shows up as a missing option or series type.

## 102: What is a ModuleScope and how do chart-level modules shadow global ones?

A `ModuleScope` is a registry of module definitions. The global registry is the root scope, and a chart created with `params.modules` gets a child scope. The child looks up its own definitions first and falls back to the parent, so a module passed to one chart can replace a globally registered module with the same name for that chart only. Use this when you need a customized module for a single chart without changing the rest of the page.

## 103: What is RegistryMode and why does the package set it?

The packages set a registry mode, such as enterprise, integrated or UMD, so the registry knows which bundle is loaded. As an application developer you do not set the mode yourself, but if a chart fails with a module or license message after you mix package builds, check that the community and enterprise packages are the same version and loaded from one bundle.

## 104: How does the update pipeline work?

`update` and `updateDelta` replace the stored options, recompute the layout, and schedule a redraw. The returned promise resolves after the new frame has been drawn, which is why `await chart.update(...)` is safe before you read the canvas. Calls made in quick succession can each trigger a redraw, so the work is repeated for every call, and you should batch changes yourself when you have several.

## 105: What does waitForUpdate do?

`waitForUpdate()` resolves once all pending changes have been rendered, including updates that were scheduled but not yet applied. Use it in tests and in code that reads the chart state after several changes, such as taking a snapshot. It is cheaper than building a new promise chain around each update call.

## 106: How do you batch updates to avoid flicker?

Collect the changes in a plain object, then call `updateDelta` once per animation frame or once per user action. Each call redraws the chart, so several calls in one frame produce partial states that the user can see. A `requestAnimationFrame` loop that applies the latest pending change is a simple pattern, and it drops intermediate states that no one needs to see.

```ts
import { AgCharts } from "ag-charts-community";

const chart = AgCharts.create({
  container: document.getElementById("chart")!,
  data: [],
  series: [],
});

type Delta = Parameters<typeof chart.updateDelta>[0];
let pending: Delta | null = null;
let scheduled = false;

export function queueUpdate(change: Delta) {
  pending = { ...pending, ...change };
  if (scheduled) return;
  scheduled = true;
  requestAnimationFrame(() => {
    scheduled = false;
    const next = pending;
    pending = null;
    if (next) void chart.updateDelta(next);
  });
}
```

## 107: How does updateDelta combine the change with the existing options?

`updateDelta` takes a `DeepPartial` of the chart options and applies it on top of the current options. Nested objects are merged, so setting `title.text` keeps the title's font and position. Arrays such as `series` and `axes` are a different case: a partial array replaces the whole array, so you must send every item you want to keep. Check this with your own tests whenever you change an array through `updateDelta`.

## 108: How do animations behave during an update?

When data or options change, the chart animates from the old state to the new state. Animations are an enterprise feature, and `resetAnimations()` makes the next update behave as if the chart was created from scratch, which is useful after a major change such as a new series type. `skipAnimations()` skips the animation for the next redraw only, so it is the right tool for an initial render that appears inside a page transition.

## 109: What is applyTransaction for at scale?

`applyTransaction` sends add, update and remove operations to the chart without building a new dataset. The chart uses the change set to update only the affected marks, which keeps large live series responsive. Combine it with server-side batching so that the number of transactions per second stays within what the screen can show.

## 110: How do you handle high-frequency real-time data?

Keep the incoming data in your own store, then push a sampled or aggregated window to the chart on a timer, such as once per second, rather than once per message. Use `applyTransaction` for appends, and trim old rows so the dataset has a fixed length. Turn off the animation for the real-time chart, because a stream of animated updates looks like noise.

## 111: How do you handle memory and listeners when a chart is removed?

`destroy()` releases the canvas, the overlays and the listeners the chart added. Any listener you add yourself, such as a `ResizeObserver` on the host, must also be removed in cleanup. Keep a reference to the instance, since a forgotten instance keeps its data and its scope alive, and in a single-page app this leak grows every time the user opens the same view.

```ts
useEffect(() => {
  const host = ref.current!;
  const chart = AgCharts.create({ container: host, data, series });
  const observer = new ResizeObserver(() => void chart.updateDelta({}));
  observer.observe(host);
  return () => {
    observer.disconnect();
    chart.destroy();
  };
}, []);
```

## 112: How does getInstance help with lifecycle bugs?

`AgCharts.getInstance(element)` returns the existing instance for an element. Use it to detect a chart that was created by an earlier render and was not destroyed, and to avoid creating a second chart on the same container. Creating two charts in one container is a common source of duplicated canvases and double listeners.

## 113: How do you type chart options and the chart instance in TypeScript?

`AgCharts.create` is generic over the options type, so the instance it returns keeps the type of the options you pass in. `AgChartOptions` takes a data row type as its first generic, which lets TypeScript check the keys you use in `xKey` and `yKey` against your rows. Annotate the options once and let `create` infer the instance type from them.

```ts
import { AgCharts, type AgChartOptions } from "ag-charts-community";

type SalesRow = { month: string; sales: number };

const options: AgChartOptions<SalesRow> = {
  container: document.getElementById("sales-chart")!,
  data: [{ month: "Jan", sales: 120 }],
  series: [{ type: "bar", xKey: "month", yKey: "sales" }],
};

const chart = AgCharts.create(options);
```

## 114: What does the internal _ModuleSupport namespace contain and why avoid it?

The package exports a `_ModuleSupport` namespace that holds the building blocks for writing modules, such as services and option helpers. The underscore marks it as internal, so its names and shapes can change between releases without a major version bump. Build your features with the public options and the published modules, and treat `_ModuleSupport` as off limits unless you are maintaining a fork.

## 115: Can you write a custom series type?

The public API does not document a way to define a new series type, and the module support exports are internal. The practical options are to compose existing series, use a `renderer` for tooltips and labels, or draw a custom visual with a separate element on top of the chart. Before you promise a custom series to a team, check the current release notes, because the internal API may gain a public form.

## 116: How do you implement windowed data with dataSource?

The enterprise `dataSource.getData` callback receives `windowStart` and `windowEnd`, which describe the visible range on the x axis. Return only the rows in that range, aggregated to the resolution the screen needs. The chart asks again when the user zooms or pans, so the server only computes what is visible.

```ts
dataSource: {
  getData: async ({ windowStart, windowEnd }) => {
    const res = await fetch(`/api/series?from=${windowStart}&to=${windowEnd}`);
    return res.json();
  },
},
```

## 117: How do you save and restore a chart's state across versions?

`getState()` returns a snapshot of the chart state, and `setState()` applies one. The snapshot is tied to the chart's configuration, so when you change the series or the axes, an old snapshot may not match. Store the version of your chart configuration with the snapshot, and discard the state when the version differs instead of restoring a partial mismatch.

## 118: How does licensing get checked at runtime?

The license manager checks the key that was set with `setLicenseKey`. `AgCharts.getLicenseDetails(key)` returns an object that describes whether the key is valid, missing, expired or for the wrong product, which is useful for an admin page or a health check. The key applies to the whole page, so one key covers every chart on it.

```ts
import { AgCharts } from "ag-charts-enterprise";

const licenseKey = String(document.documentElement.dataset.agChartsKey);
const details = AgCharts.getLicenseDetails(licenseKey);
console.log(details);
```

## 119: How do you handle a watermark in production?

Check `isDisplayWatermark()` in your test suite or your health check, and fix the license rather than hiding the message. The watermark text is returned by `getWatermarkMessage()`, which lets you log the state with the rest of your deployment checks. Treat a watermark in production as a failed deploy, since it means the key is missing or invalid for that build.

## 120: How does licensing work with multiple tenants?

The license key is stored once per page, so a multi-tenant app cannot use a different enterprise key for each tenant on the same page. Choose the licensing model with that in mind: a single key covers the application, and per-tenant data is handled by the data layer. If your contract requires a key per customer, check the terms with the vendor first.

## 121: When should you choose community over enterprise?

Choose community when the charts are standard types, such as line, bar, area, pie and scatter, and you do not need zoom, navigator, sync or the enterprise series. Community has an MIT license, so it removes the license review and the key management. Move to enterprise when a requirement names a feature from the enterprise list, and when the team can accept a commercial license.

## 122: When should you choose another charting library?

Pick a different library when your main need is a chart type AG Charts does not cover well, when you need a large ecosystem of plugins, or when the team already knows a library well. ECharts, Highcharts, Chart.js and Plotly each have strengths in different areas. Compare the license, the bundle size and the framework support with your requirements before committing, because moving later means rewriting every chart's options.

## 123: How does AG Charts compare with AG Grid's integrated charts for a grid-heavy app?

The integrated charts take the grid's data and selection, so a user can chart a selected range without extra code. The standalone package gives you full control over the chart, its placement and its options, and it works without a grid. For a data-heavy app with a grid as the main view, start with integrated charts; for dashboard tiles and reports, the standalone package is the better fit.

## 124: How do you make a chart work on touch devices?

The community feature list marks touch support as included, so pinch, pan and tap work with the default options. Test the interactions that matter, such as tooltips and the legend, on a real device, because hover-only features such as crosshairs do not translate to touch. Keep tap targets large in the legend and the controls you build around the chart.

## 125: How do you keep charts keyboard accessible?

The chart has a `keyboard` option for keyboard navigation, and an `ariaLabel` for the chart's name. Give the chart a text summary next to it, and put the same numbers in a table when the chart is important to the task. A canvas cannot announce every value, so the text alternative is the part that most users rely on.

## 126: How do you build linked selection between two charts?

Use the enterprise sync feature for zoom and crosshair, and the selection API for the items themselves. Listen to the selection changes on one chart, read `getSelection()`, and call `setSelection()` on the other chart with matching item identifiers. Keep the identifiers stable across both charts, such as a database id, because the selection is matched by identity, not by position.

## 127: How do you export a chart to PDF?

AG Charts does not write PDF files itself. Get the chart as an image with `getImageDataURL`, then pass that image to a PDF library on the client or the server. Pick the width and height that match the page size, since the image is drawn at that resolution, and use a high pixel ratio for print quality if the library supports it.

```ts
import { jsPDF } from "jspdf";

const image = await chart.getImageDataURL({
  width: 1200,
  height: 675,
  fileFormat: "image/png",
});
const pdf = new jsPDF({
  orientation: "landscape",
  unit: "px",
  format: [1200, 675],
});
pdf.addImage(image, "PNG", 0, 0, 1200, 675);
pdf.save("report.pdf");
```

## 128: How does the server-side rendering API fit in?

The type package describes a server-side rendering API with `render`, `renderGauge` and `renderFinancialChart`, which return image bytes, plus `loadFonts` for custom fonts on the server. The types are in the published packages, but the implementation that runs them is not in the two packages covered here. Check the current docs for the package that ships the runtime before you design a server-side report pipeline around it.

## 129: How do you test that a chart looks correct after a change?

Combine three layers. Unit tests check the options builder and formatters. Component tests check that the chart is created with the right container and data. Visual tests compare a snapshot from `getImageDataURL` against a baseline after `waitForUpdate()`, with animations turned off, and a tolerance for font rendering differences between machines.

## 130: How do you keep styles consistent across many charts?

Build one theme object in a shared module and pass it to every `create` call, with the palette, fonts and axis styles set once. Charts then share the same look, and a change to the theme reaches all of them after the next update. Treat the theme like a design token file, and review it the same way you review the rest of the design system.

```ts
// theme.ts
export const chartTheme = {
  baseTheme: "ag-default",
  palette: {
    fills: ["#2563eb", "#16a34a", "#f59e0b"],
    strokes: ["#1e40af", "#15803d", "#b45309"],
  },
} as const;

// usage
AgCharts.create({ container, data, series, theme: chartTheme });
```

## 131: How do you localize number and date formatting in a multi-locale app?

Keep the data in neutral units and dates in UTC, then format in the formatter with `Intl.NumberFormat` and `Intl.DateTimeFormat` for the user's locale. Pass the locale into the formatters from your app settings, not from the browser alone, so a user can choose a different language than the browser uses. Rebuild the formatters when the locale changes and call `updateDelta` with the new axis or tooltip functions.

## 132: How do you pick colors that work for color-blind users?

Use a palette with distinct lightness steps and avoid pairs of red and green as the only difference between two series. Pair color with shape: markers with different shapes, or dashed line styles, give a second cue. Check the palette with a color-vision simulator, and test the dark theme too, because the same palette can lose contrast on a dark background.

## 133: What should you do with a chart that renders blank?

Check the container first, because a zero height is the most common cause. Then check that the modules for each series type are registered, that the enterprise license is set, and that the data keys match the field names in the rows. Read the browser console for errors, and compare the options returned by `getOptions()` with what you expected, since a missing key is easy to miss in a long object.

## 134: What is the most common bug with keys in series?

A key that is off by one letter, a number stored as a string, or a date stored as text makes the series draw nothing or draw in the wrong place. Check the data types in the first row of the array, and make sure time axes receive `Date` objects or timestamps. Typed row interfaces in TypeScript catch most of these before the chart renders.

## 135: How do you avoid redrawing the chart when unrelated state changes?

Create the chart once and pass only the changed options to `updateDelta` when the data changes. In a component framework, keep the chart instance outside the render cycle, so a parent re-render with the same data does not trigger an update. Compare the new options with the previous ones before you call the library, since a skipped update costs nothing.

## 136: How do you handle a chart in a responsive grid of many tiles?

Create the chart lazily when its tile scrolls into view, using an `IntersectionObserver`, and destroy it when the tile is far off screen. A dashboard with dozens of charts can exhaust memory if they all stay alive, so the lifecycle is part of the design. Keep a fixed number of live charts and show a placeholder for the rest.

```ts
const io = new IntersectionObserver((entries) => {
  for (const entry of entries) {
    const host = entry.target as HTMLElement;
    if (entry.isIntersecting && !AgCharts.getInstance(host)) {
      AgCharts.create({
        container: host,
        data: dataFor(host.id),
        series: seriesFor(host.id),
      });
    }
  }
});
document.querySelectorAll<HTMLElement>(".tile").forEach((el) => io.observe(el));
```

## 137: How do you choose between per-chart and global module registration?

Register globally when every chart in the app uses the same modules, which is the common case and keeps the setup in one place. Use `params.modules` when one chart needs a module the rest do not, so the extra code loads only where it is needed. Mixing both is fine, but keep the set of modules documented, so a new developer knows what a chart can use.

## 138: How does the bundle size change between the community and enterprise packages?

The enterprise package includes the community features plus more series and interactions, so a bundle that imports only the enterprise modules you use is the smallest. Importing `AllEnterpriseModule` pulls in everything, which makes the bundle large even for a page with one chart. Measure both the initial load and the lazy-loaded chunk for each page, since some charts can load on demand.

## 139: How do you upgrade AG Charts safely?

Upgrade the community and enterprise packages together, to the same exact version. Read the release notes for changed option names, removed features and changed defaults, then run your chart tests and visual snapshots before you merge. Keep the upgrade in its own change, so a visual regression is easy to trace to the library rather than to your own code.

## 140: What should you check when a chart's tooltip shows the wrong value?

Check the datum passed to the tooltip renderer, because the renderer receives the row for the point under the pointer. For stacked series, the value shown is the segment, not the running total, so write the renderer for the value you want to show. Also check that the `yKey` in the renderer matches the series, since a copy-pasted key is a common source of this bug.

## 141: How do you handle missing values in a series?

Decide what a gap means before you chart it. A missing value can be left as a gap in a line, shown as zero in a bar, or removed from the axis. Pass `null` or leave the key out for a gap, and pass zero only when zero is the real value, since a zero bar tells a different story from no data.

## 142: How do you explain canvas rendering trade-offs to a stakeholder who wants print-quality output?

Canvas output is a bitmap, so the image is sharp only at the resolution you export. Export at the print size and a high pixel ratio when the chart goes into a PDF, and check the output on the printer or a PDF viewer before you sign off. A vector format would scale better, but the library's image export is the supported path, so plan the report size up front.

## 143: How do you structure chart options in a large application?

Put the options builders in their own modules, one per chart type, and make each builder a pure function from data and settings to an options object. The UI component passes the result to `create` or `update`, and tests call the builder directly. This keeps the library calls in one place, so an upgrade touches a small part of the codebase.

## 144: How do you keep a chart in sync with the server data without flicker?

Fetch the new data, compare it with the data on screen, and call `update` or `applyTransaction` only when something changed. Keep the old data visible until the new data is ready, rather than clearing the chart first, which causes a blank frame. Show a small loading indicator on top of the chart, not a replacement for it.

## 145: How do you choose the right chart type for a dashboard tile?

Start from the question the tile answers. Use a line for change over time, a bar for comparing categories, a scatter for relationships and a pie only for a few parts of a whole. Enterprise types such as heatmaps and treemaps are powerful but harder to read, so offer a table or a simpler chart next to them for most users.

## 146: How would you design a dashboard that shows live stock prices for hundreds of symbols?

Stream updates from one connection, aggregate them per symbol on the server, and push a batch to the page on a fixed timer. Show only the symbols on screen by creating charts lazily, and use a candlestick chart with a time axis and a windowed `dataSource` for each symbol's history. Limit the redraw rate to what the eye can follow, and test with the real message volume before the design is final.

## 147: How would you handle an enterprise license across several applications in one company?

Each page loads one license key, so each app that uses enterprise charts needs the key configured in its own build or runtime config. Store the key in the company's secret manager, inject it at build time, and rotate it through the same process as other secrets. Keep an inventory of which apps use which packages and versions, so an upgrade or a license renewal does not catch the team by surprise.

## 148: How would you render a chart for an email or a scheduled report?

Render the chart in a headless browser, take the image with `getImageDataURL`, and attach it to the email or the report. Keep the chart options in the same module the web app uses, so the report and the screen match. Set the image size to the email width, and test the output in the email clients the company uses, since some clients block embedded images.

## 149: How would you decide where chart options should live in a large application?

Keep the options builders in plain TypeScript modules outside the UI code, and let the components pass in data and settings. Keep the chart instance in a place that survives re-renders, such as a ref, a service or a closure, rather than in state that triggers a render on every change. This keeps the charting logic testable without a UI framework and makes a change of wrapper or framework much smaller.

## 150: What are the main trade-offs of AG Charts for a new project?

AG Charts is a strong choice when you want a canvas-based library with a large feature set, a consistent API across packages, and enterprise features for dashboards. The costs are a commercial license for the enterprise features, a canvas that needs care for accessibility and export, and an internal module API that you should not depend on. Choose it when those trade-offs fit the product, and compare it with other libraries when the main need is a niche chart type or a different license model.
