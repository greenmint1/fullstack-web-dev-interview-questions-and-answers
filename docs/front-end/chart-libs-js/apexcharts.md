# ApexCharts Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 questions and answers about ApexCharts: 50 easy, 50 moderate and 50 advanced. The answers target the framework-free `apexcharts` package at version 8.10.x (8.10.2 was the latest release when this was written), and they use the TypeScript types that ship with it. Framework wrappers such as react-apexcharts and ng-apexcharts get one question at the end, since they follow the same core class.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is ApexCharts?](#1-what-is-apexcharts)
- [2: How do you install ApexCharts and load it from a CDN?](#2-how-do-you-install-apexcharts-and-load-it-from-a-cdn)
- [3: How do you render a basic line chart?](#3-how-do-you-render-a-basic-line-chart)
- [4: What is the basic shape of the options object?](#4-what-is-the-basic-shape-of-the-options-object)
- [5: How do you set the chart type?](#5-how-do-you-set-the-chart-type)
- [6: How do you provide data for a single line series?](#6-how-do-you-provide-data-for-a-single-line-series)
- [7: How do you show several series on one chart?](#7-how-do-you-show-several-series-on-one-chart)
- [8: How do you set category labels on the x-axis?](#8-how-do-you-set-category-labels-on-the-x-axis)
- [9: How do you use a datetime x-axis?](#9-how-do-you-use-a-datetime-x-axis)
- [10: What does the yaxis option do?](#10-what-does-the-yaxis-option-do)
- [11: How do you set the chart title and subtitle?](#11-how-do-you-set-the-chart-title-and-subtitle)
- [12: How do you set the series colors?](#12-how-do-you-set-the-series-colors)
- [13: How do you show or position the legend?](#13-how-do-you-show-or-position-the-legend)
- [14: How do you turn on data labels?](#14-how-do-you-turn-on-data-labels)
- [15: What do the stroke curve values do?](#15-what-do-the-stroke-curve-values-do)
- [16: How do you make a stacked column chart?](#16-how-do-you-make-a-stacked-column-chart)
- [17: How do you build a pie or donut chart?](#17-how-do-you-build-a-pie-or-donut-chart)
- [18: What is a radialBar chart used for?](#18-what-is-a-radialbar-chart-used-for)
- [19: How do you build a radar chart?](#19-how-do-you-build-a-radar-chart)
- [20: How do you build a heatmap?](#20-how-do-you-build-a-heatmap)
- [21: What data format does a candlestick chart need?](#21-what-data-format-does-a-candlestick-chart-need)
- [22: What data format does a boxPlot chart need?](#22-what-data-format-does-a-boxplot-chart-need)
- [23: How do you build a treemap?](#23-how-do-you-build-a-treemap)
- [24: How do you combine a bar and a line on one chart?](#24-how-do-you-combine-a-bar-and-a-line-on-one-chart)
- [25: What is a sparkline and how do you enable one?](#25-what-is-a-sparkline-and-how-do-you-enable-one)
- [26: How do you destroy a chart?](#26-how-do-you-destroy-a-chart)
- [27: How do you set the chart size?](#27-how-do-you-set-the-chart-size)
- [28: How do you show a message when there is no data?](#28-how-do-you-show-a-message-when-there-is-no-data)
- [29: How do you turn on the toolbar and the download menu?](#29-how-do-you-turn-on-the-toolbar-and-the-download-menu)
- [30: How do you enable zooming on a chart?](#30-how-do-you-enable-zooming-on-a-chart)
- [31: How do you switch a chart to dark mode?](#31-how-do-you-switch-a-chart-to-dark-mode)
- [32: How do you set the font and default text color?](#32-how-do-you-set-the-font-and-default-text-color)
- [33: How do you show markers on a line chart?](#33-how-do-you-show-markers-on-a-line-chart)
- [34: How do you configure the grid lines?](#34-how-do-you-configure-the-grid-lines)
- [35: How do you control the first-render animation?](#35-how-do-you-control-the-first-render-animation)
- [36: How do you use a gradient fill on an area or bar?](#36-how-do-you-use-a-gradient-fill-on-an-area-or-bar)
- [37: How do you handle a click on a data point?](#37-how-do-you-handle-a-click-on-a-data-point)
- [38: How do you get a chart back later by its ID?](#38-how-do-you-get-a-chart-back-later-by-its-id)
- [39: What does the ApexCharts.exec method do?](#39-what-does-the-apexchartsexec-method-do)
- [40: How do you set the locale?](#40-how-do-you-set-the-locale)
- [41: How do you export a chart as an image or a file?](#41-how-do-you-export-a-chart-as-an-image-or-a-file)
- [42: How do you set different options on small screens?](#42-how-do-you-set-different-options-on-small-screens)
- [43: What does the render method return?](#43-what-does-the-render-method-return)
- [44: What happens when a user clicks a legend item?](#44-what-happens-when-a-user-clicks-a-legend-item)
- [45: How do you format numbers on the y-axis?](#45-how-do-you-format-numbers-on-the-y-axis)
- [46: How do you fix the y-axis min and max?](#46-how-do-you-fix-the-y-axis-min-and-max)
- [47: How do you make a horizontal bar chart?](#47-how-do-you-make-a-horizontal-bar-chart)
- [48: How do you put a total in the center of a donut?](#48-how-do-you-put-a-total-in-the-center-of-a-donut)
- [49: How do you control the x-axis labels when there are many of them?](#49-how-do-you-control-the-x-axis-labels-when-there-are-many-of-them)
- [50: What data shape does a bubble or scatter chart need?](#50-what-data-shape-does-a-bubble-or-scatter-chart-need)

### Moderate Questions (51-100)

- [51: What is the difference between updateSeries and updateOptions?](#51-what-is-the-difference-between-updateseries-and-updateoptions)
- [52: What does the animate argument of updateSeries do?](#52-what-does-the-animate-argument-of-updateseries-do)
- [53: When should you pass redraw to updateOptions?](#53-when-should-you-pass-redraw-to-updateoptions)
- [54: How does updateOptions merge nested objects?](#54-how-does-updateoptions-merge-nested-objects)
- [55: How do you add points to a live series without replacing the data?](#55-how-do-you-add-points-to-a-live-series-without-replacing-the-data)
- [56: How do you add a whole new series to a chart?](#56-how-do-you-add-a-whole-new-series-to-a-chart)
- [57: What does resetSeries do and when do you use it?](#57-what-does-resetseries-do-and-when-do-you-use-it)
- [58: How do you show, hide or toggle a series from code?](#58-how-do-you-show-hide-or-toggle-a-series-from-code)
- [59: How do you highlight one series?](#59-how-do-you-highlight-one-series)
- [60: When does the mounted event fire, and what do you use it for?](#60-when-does-the-mounted-event-fire-and-what-do-you-use-it-for)
- [61: How do you react to a chart that has been updated?](#61-how-do-you-react-to-a-chart-that-has-been-updated)
- [62: How do you read the selection from a box or lasso selection?](#62-how-do-you-read-the-selection-from-a-box-or-lasso-selection)
- [63: How do you react to zooming with beforeZoom and zoomed?](#63-how-do-you-react-to-zooming-with-beforezoom-and-zoomed)
- [64: How do you build a brush chart that controls a detail chart?](#64-how-do-you-build-a-brush-chart-that-controls-a-detail-chart)
- [65: How do you sync zoom and tooltips across several charts?](#65-how-do-you-sync-zoom-and-tooltips-across-several-charts)
- [66: What does updateSyncedCharts do?](#66-what-does-updatesyncedcharts-do)
- [67: How do you get the other charts in the same group?](#67-how-do-you-get-the-other-charts-in-the-same-group)
- [68: How do you format values in the tooltip?](#68-how-do-you-format-values-in-the-tooltip)
- [69: How do you write a custom tooltip?](#69-how-do-you-write-a-custom-tooltip)
- [70: How do you format data labels?](#70-how-do-you-format-data-labels)
- [71: How do you format datetime labels on the x-axis?](#71-how-do-you-format-datetime-labels-on-the-x-axis)
- [72: How do you put one series on a second y-axis?](#72-how-do-you-put-one-series-on-a-second-y-axis)
- [73: How do you add a vertical line to mark an x value?](#73-how-do-you-add-a-vertical-line-to-mark-an-x-value)
- [74: How do you add a horizontal line for a y target?](#74-how-do-you-add-a-horizontal-line-for-a-y-target)
- [75: How do you mark a single point with an annotation?](#75-how-do-you-mark-a-single-point-with-an-annotation)
- [76: How do you remove one annotation or clear them all?](#76-how-do-you-remove-one-annotation-or-clear-them-all)
- [77: How do you add an annotation after the chart has rendered?](#77-how-do-you-add-an-annotation-after-the-chart-has-rendered)
- [78: How do you get the chart as a data URI or an SVG string?](#78-how-do-you-get-the-chart-as-a-data-uri-or-an-svg-string)
- [79: How do you export the chart data to CSV from code?](#79-how-do-you-export-the-chart-data-to-csv-from-code)
- [80: How do you make a 100% stacked bar chart?](#80-how-do-you-make-a-100-stacked-bar-chart)
- [81: How do you set your own color palette and dark theme colors?](#81-how-do-you-set-your-own-color-palette-and-dark-theme-colors)
- [82: How do you make the chart fit its container and resize correctly?](#82-how-do-you-make-the-chart-fit-its-container-and-resize-correctly)
- [83: What does forceNiceScale do?](#83-what-does-forcenicescale-do)
- [84: How do you show one tooltip for all series, or one per series?](#84-how-do-you-show-one-tooltip-for-all-series-or-one-per-series)
- [85: How do you map values to colors in a heatmap?](#85-how-do-you-map-values-to-colors-in-a-heatmap)
- [86: How do you build a timeline or Gantt-style range bar?](#86-how-do-you-build-a-timeline-or-gantt-style-range-bar)
- [87: How do you draw a funnel chart?](#87-how-do-you-draw-a-funnel-chart)
- [88: How do you build a gauge with radialBar?](#88-how-do-you-build-a-gauge-with-radialbar)
- [89: How do you set a fixed minimum and maximum on a datetime x-axis?](#89-how-do-you-set-a-fixed-minimum-and-maximum-on-a-datetime-x-axis)
- [90: How do you change the locale at runtime?](#90-how-do-you-change-the-locale-at-runtime)
- [91: What does the dynamicAnimation option control?](#91-what-does-the-dynamicanimation-option-control)
- [92: How do you show crosshairs for an x value?](#92-how-do-you-show-crosshairs-for-an-x-value)
- [93: How do you change the chart background?](#93-how-do-you-change-the-chart-background)
- [94: What goes wrong when a chart sits in a hidden tab or a collapsed panel?](#94-what-goes-wrong-when-a-chart-sits-in-a-hidden-tab-or-a-collapsed-panel)
- [95: How do you update a chart every second without flicker?](#95-how-do-you-update-a-chart-every-second-without-flicker)
- [96: How do you turn the legend into a custom legend?](#96-how-do-you-turn-the-legend-into-a-custom-legend)
- [97: How do you handle null and missing values in a series?](#97-how-do-you-handle-null-and-missing-values-in-a-series)
- [98: How do you control the thickness and spacing of bars?](#98-how-do-you-control-the-thickness-and-spacing-of-bars)
- [99: How do you format a tooltip for a datetime series?](#99-how-do-you-format-a-tooltip-for-a-datetime-series)
- [100: How do you test the code that drives a chart?](#100-how-do-you-test-the-code-that-drives-a-chart)

### Advanced Questions (101-150)

- [101: How does ApexCharts choose between SVG and canvas?](#101-how-does-apexcharts-choose-between-svg-and-canvas)
- [102: How do you keep a chart fast with very large datasets?](#102-how-do-you-keep-a-chart-fast-with-very-large-datasets)
- [103: How does streaming trim data in appendData?](#103-how-does-streaming-trim-data-in-appenddata)
- [104: What does a full update cost compared with appendData?](#104-what-does-a-full-update-cost-compared-with-appenddata)
- [105: How do you reduce the bundle with tree-shaking?](#105-how-do-you-reduce-the-bundle-with-tree-shaking)
- [106: When should you use the default import, apexcharts/full, or the core entry?](#106-when-should-you-use-the-default-import-apexchartsfull-or-the-core-entry)
- [107: How do you load a feature only on the pages that need it?](#107-how-do-you-load-a-feature-only-on-the-pages-that-need-it)
- [108: How does server-side rendering work for ApexCharts?](#108-how-does-server-side-rendering-work-for-apexcharts)
- [109: How do you avoid hydration mismatches with SSR?](#109-how-do-you-avoid-hydration-mismatches-with-ssr)
- [110: What is the difference between renderToString and renderToHTML?](#110-what-is-the-difference-between-rendertostring-and-rendertohtml)
- [111: How does the license key work for premium features?](#111-how-does-the-license-key-work-for-premium-features)
- [112: Which parts of ApexCharts need a paid license?](#112-which-parts-of-apexcharts-need-a-paid-license)
- [113: Which chart types are premium and which are simply not in the default bundle?](#113-which-chart-types-are-premium-and-which-are-simply-not-in-the-default-bundle)
- [114: How do you draw small multiples with trellis?](#114-how-do-you-draw-small-multiples-with-trellis)
- [115: How do you link several charts into a crossfilter dashboard?](#115-how-do-you-link-several-charts-into-a-crossfilter-dashboard)
- [116: How do you share a chart view through a URL?](#116-how-do-you-share-a-chart-view-through-a-url)
- [117: How do you add undo and redo to a chart?](#117-how-do-you-add-undo-and-redo-to-a-chart)
- [118: How do you create a custom series type?](#118-how-do-you-create-a-custom-series-type)
- [119: How do you add a plugin to ApexCharts?](#119-how-do-you-add-a-plugin-to-apexcharts)
- [120: How do you register a brand theme and use design tokens?](#120-how-do-you-register-a-brand-theme-and-use-design-tokens)
- [121: How do you make a chart follow the OS light or dark setting?](#121-how-do-you-make-a-chart-follow-the-os-light-or-dark-setting)
- [122: How do you add a custom easing curve to the animations?](#122-how-do-you-add-a-custom-easing-curve-to-the-animations)
- [123: How do you build a scrollytelling chart?](#123-how-do-you-build-a-scrollytelling-chart)
- [124: When would you use the highlight filter?](#124-when-would-you-use-the-highlight-filter)
- [125: How do you draw a unit (pictogram) chart?](#125-how-do-you-draw-a-unit-pictogram-chart)
- [126: When would you choose the raincloud chart?](#126-when-would-you-choose-the-raincloud-chart)
- [127: How does the canvas renderer keep the chart readable?](#127-how-does-the-canvas-renderer-keep-the-chart-readable)
- [128: What are the security risks of formatters and custom tooltips?](#128-what-are-the-security-risks-of-formatters-and-custom-tooltips)
- [129: How does the nonce option help with a Content Security Policy?](#129-how-does-the-nonce-option-help-with-a-content-security-policy)
- [130: How do you make an ApexCharts chart accessible?](#130-how-do-you-make-an-apexcharts-chart-accessible)
- [131: How do you add custom right-click or long-press actions?](#131-how-do-you-add-custom-right-click-or-long-press-actions)
- [132: How do you measure the change between two points?](#132-how-do-you-measure-the-change-between-two-points)
- [133: How do you let users edit annotations on the chart?](#133-how-do-you-let-users-edit-annotations-on-the-chart)
- [134: How do you use drilldown to go deeper into the data?](#134-how-do-you-use-drilldown-to-go-deeper-into-the-data)
- [135: How do you clean up charts in a single-page app?](#135-how-do-you-clean-up-charts-in-a-single-page-app)
- [136: What do you do when a chart renders blank?](#136-what-do-you-do-when-a-chart-renders-blank)
- [137: What happens when two charts share the same chart.id?](#137-what-happens-when-two-charts-share-the-same-chartid)
- [138: How do you check the chart's internal state for debugging?](#138-how-do-you-check-the-charts-internal-state-for-debugging)
- [139: How do you use print settings?](#139-how-do-you-use-print-settings)
- [140: How do you pin the version of ApexCharts in production?](#140-how-do-you-pin-the-version-of-apexcharts-in-production)
- [141: What changed in the default bundle in version 8?](#141-what-changed-in-the-default-bundle-in-version-8)
- [142: When should you choose ApexCharts over another JavaScript chart library?](#142-when-should-you-choose-apexcharts-over-another-javascript-chart-library)
- [143: How do you decide between a streaming feed and a polled refresh?](#143-how-do-you-decide-between-a-streaming-feed-and-a-polled-refresh)
- [144: How do you design a dashboard with many charts?](#144-how-do-you-design-a-dashboard-with-many-charts)
- [145: How do you export a dashboard for a PDF report?](#145-how-do-you-export-a-dashboard-for-a-pdf-report)
- [146: How do you keep a user's zoom when data updates?](#146-how-do-you-keep-a-users-zoom-when-data-updates)
- [147: How do you choose between one chart with several series and several linked charts?](#147-how-do-you-choose-between-one-chart-with-several-series-and-several-linked-charts)
- [148: How would you show a live sensor feed at ten updates a second?](#148-how-would-you-show-a-live-sensor-feed-at-ten-updates-a-second)
- [149: How would you render charts on a server for emails or reports?](#149-how-would-you-render-charts-on-a-server-for-emails-or-reports)
- [150: When do you wrap ApexCharts in a framework component, and what does the wrapper handle?](#150-when-do-you-wrap-apexcharts-in-a-framework-component-and-what-does-the-wrapper-handle)

---

# Easy Questions (1-50)

## 1: What is ApexCharts?

ApexCharts is a framework-free JavaScript charting library that draws SVG charts in the browser. It has no runtime dependencies, ships TypeScript types in the package, and works with plain HTML, React, Vue, Angular, Svelte or any other stack. You create a chart by passing a DOM element and an options object to the `ApexCharts` class, then call `render()`. The answers in this file target the 8.10.x line of the `apexcharts` npm package.

## 2: How do you install ApexCharts and load it from a CDN?

With npm, run `npm install apexcharts` and then `import ApexCharts from 'apexcharts'` in your module. For a plain page, add a script tag. Pin a version in production so a new major release cannot change what your page loads.

```html
<script src="https://cdn.jsdelivr.net/npm/apexcharts@8.10.2/dist/apexcharts.min.js"></script>
<script>
  // The script exposes the global ApexCharts class.
  const chart = new ApexCharts(document.querySelector("#chart"), {
    /* options */
  });
  chart.render();
</script>
```

## 3: How do you render a basic line chart?

Create an `ApexCharts` instance with a container element and an options object, then call `render()`. The method returns a Promise that resolves once the chart is drawn, so you can wait on it before you read anything from the chart.

```ts
import ApexCharts from "apexcharts";

const el = document.querySelector<HTMLElement>("#chart");
if (!el) throw new Error("Missing #chart element");

const chart = new ApexCharts(el, {
  chart: { type: "line", height: 300 },
  series: [{ name: "Visits", data: [31, 40, 28, 51, 42, 109, 100] }],
  xaxis: { categories: ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"] },
});

await chart.render();
```

## 4: What is the basic shape of the options object?

The options object is a tree of top-level keys. `chart` holds the chart type, size, toolbar, events and behavior flags. `series` holds the data, `xaxis` and `yaxis` configure the axes, and `plotOptions` holds settings that depend on the chart type, such as `plotOptions.bar` or `plotOptions.pie`. Other keys include `colors`, `stroke`, `dataLabels`, `legend`, `tooltip`, `grid`, `theme`, `annotations` and `responsive`. ApexCharts merges your options with its defaults, so you only set what you want to change.

## 5: How do you set the chart type?

Set `chart.type` to one of the type names the library knows, such as `'line'`, `'area'`, `'bar'`, `'column'`, `'pie'`, `'donut'`, `'radialBar'`, `'scatter'`, `'bubble'`, `'heatmap'`, `'candlestick'`, `'boxPlot'`, `'radar'`, `'polarArea'`, `'rangeBar'`, `'treemap'` or `'histogram'`. Note the camel case in `radialBar` and `boxPlot`. `'column'` is a synonym that the library rewrites to `'bar'`, and horizontal bars come from `plotOptions.bar.horizontal`, not from a separate type.

```ts
const options = {
  chart: { type: "radialBar" as const },
  series: [70],
};
```

## 6: How do you provide data for a single line series?

Axis charts take an array of series objects. Each object has a `name` and a `data` array. For a plain array of numbers, the x positions come from `xaxis.categories`, which must have the same length as the data.

```ts
const options = {
  chart: { type: "line" as const },
  series: [{ name: "Revenue", data: [12, 19, 14, 23] }],
  xaxis: { categories: ["Q1", "Q2", "Q3", "Q4"] },
};
```

## 7: How do you show several series on one chart?

Put one object per series in the `series` array. Each series is drawn in its own color, and the legend lists them by `name`. Series of the same type share the y-axis unless you configure extra y-axes.

```ts
const options = {
  chart: { type: "area" as const },
  series: [
    { name: "Desktop", data: [44, 55, 41, 67] },
    { name: "Mobile", data: [13, 23, 20, 8] },
  ],
  xaxis: { categories: ["Jan", "Feb", "Mar", "Apr"] },
};
```

## 8: How do you set category labels on the x-axis?

Set `xaxis.categories` to an array of strings or numbers. Each value becomes one label along the axis, and the data array of each series is matched to these positions by index. You can also set `xaxis.type` to `'datetime'` or `'numeric'` when the labels are not plain categories.

## 9: How do you use a datetime x-axis?

Set `xaxis.type` to `'datetime'` and pass each point as a `[timestamp, value]` pair, where the timestamp is in milliseconds. This lets the axis space points by time and pick sensible tick labels when you zoom. Use `xaxis.labels.datetimeUTC` if the labels must not follow the viewer's time zone.

```ts
const options = {
  chart: { type: "line" as const },
  xaxis: { type: "datetime" as const },
  series: [
    {
      name: "Load",
      data: [
        [Date.UTC(2026, 0, 1), 10],
        [Date.UTC(2026, 0, 2), 14],
        [Date.UTC(2026, 0, 3), 12],
      ],
    },
  ],
};
```

## 10: What does the yaxis option do?

`yaxis` controls the vertical axis: its title, its min and max, its tick formatting and whether it is visible. It accepts one object or an array of objects when you need more than one axis, as question 72 shows. Leave `min` and `max` unset in most charts so the library picks a range from the data.

## 11: How do you set the chart title and subtitle?

Use the `title` and `subtitle` keys. Each takes a `text` string plus optional `align`, `margin`, `style` and `offsetY` values. The title is drawn inside the SVG, so it is part of an exported image.

```ts
const options = {
  title: { text: "Monthly sales", align: "left" as const },
  subtitle: { text: "Last 12 months" },
  series: [{ name: "Sales", data: [5, 8, 6] }],
  xaxis: { categories: ["Jan", "Feb", "Mar"] },
};
```

## 12: How do you set the series colors?

Set `colors` to an array of color strings. Series take the colors in order, and the array repeats when you have more series than colors. For pie and donut charts, the same array colors the slices. Colors can be hex, rgb or named values.

```ts
const options = {
  colors: ["#1E88E5", "#FFB300", "#43A047"],
  series: [
    { name: "A", data: [1, 2] },
    { name: "B", data: [2, 3] },
    { name: "C", data: [3, 4] },
  ],
  xaxis: { categories: ["x1", "x2"] },
};
```

## 13: How do you show or position the legend?

The `legend` key controls the legend. Set `legend.show` to `false` to hide it, and set `legend.position` to `'top'`, `'right'`, `'bottom'` or `'left'`. `legend.horizontalAlign` moves it along that edge. Legend items are clickable by default, which hides and shows the matching series.

## 14: How do you turn on data labels?

Set `dataLabels.enabled` to `true` to print each value on its point or bar. For a line chart this adds the value next to each marker. Data labels can get crowded with many points, so turn them on for small datasets or use tooltips for large ones.

```ts
const options = {
  chart: { type: "bar" as const },
  dataLabels: { enabled: true },
  series: [{ name: "Score", data: [80, 92, 75] }],
  xaxis: { categories: ["Ann", "Ben", "Cy"] },
};
```

## 15: What do the stroke curve values do?

`stroke.curve` controls how line and area paths connect points. `'straight'` draws segments between points, `'smooth'` draws a curve through them, and `'stepline'` draws horizontal and vertical steps. `stroke.width` sets the line thickness. Smooth curves can overshoot the real values between two points, so pick straight lines when the exact values matter.

## 16: How do you make a stacked column chart?

Set `chart.stacked` to `true` and use the `'bar'` or `'column'` type. Each series adds on top of the previous one at each category. Set `chart.stackType` to `'100%'` when each column should show shares that add up to the full height.

```ts
const options = {
  chart: { type: "bar" as const, stacked: true },
  series: [
    { name: "Paid", data: [44, 55, 41] },
    { name: "Free", data: [13, 23, 20] },
  ],
  xaxis: { categories: ["Jan", "Feb", "Mar"] },
};
```

## 17: How do you build a pie or donut chart?

Set the type to `'pie'` or `'donut'`. For these types `series` is a flat array of numbers, one per slice, and `labels` gives the name of each slice. The donut hole size and the center label live under `plotOptions.pie.donut`.

```ts
const options = {
  chart: { type: "donut" as const },
  series: [44, 55, 13],
  labels: ["Apple", "Banana", "Cherry"],
  plotOptions: {
    pie: {
      donut: {
        size: "65%",
        labels: { show: true, total: { show: true, label: "Total" } },
      },
    },
  },
};
```

## 18: What is a radialBar chart used for?

A `'radialBar'` chart draws one or more arcs around a circle, which suits progress indicators and gauges. Each value in `series` is a percentage from 0 to 100 unless you change the scale. Set `plotOptions.radialBar.startAngle` and `endAngle` to turn a full ring into a half circle, which gives a gauge look.

```ts
const options = {
  chart: { type: "radialBar" as const },
  series: [72],
  labels: ["Progress"],
  plotOptions: {
    radialBar: { startAngle: -135, endAngle: 135 },
  },
};
```

## 19: How do you build a radar chart?

Use `chart.type: 'radar'` with one series per shape and the spoke names in `xaxis.categories`. Each series value is the distance from the center along that spoke. Radar charts suit comparing a few items across the same set of criteria, and they become hard to read with more than about eight spokes.

## 20: How do you build a heatmap?

Use `chart.type: 'heatmap'`. Each series is one row, and each data point is an object with an `x` label and a `y` value. Color comes from `plotOptions.heatmap.colorScale`, which can map value ranges to colors. Heatmaps need enough space per cell, so size the chart height by the number of rows.

```ts
const options = {
  chart: { type: "heatmap" as const, height: 240 },
  series: [
    {
      name: "Mon",
      data: [
        { x: "9am", y: 12 },
        { x: "10am", y: 40 },
      ],
    },
    {
      name: "Tue",
      data: [
        { x: "9am", y: 25 },
        { x: "10am", y: 8 },
      ],
    },
  ],
  plotOptions: {
    heatmap: {
      colorScale: {
        ranges: [
          { from: 0, to: 20, name: "low", color: "#E3F2FD" },
          { from: 21, to: 50, name: "high", color: "#1565C0" },
        ],
      },
    },
  },
};
```

## 21: What data format does a candlestick chart need?

A candlestick series takes objects with an `x` timestamp and a `y` array of four numbers in the order open, high, low, close. The chart uses the first and last values for the body and the other two for the wicks. Use `xaxis.type: 'datetime'` so the time spacing is correct.

```ts
const options = {
  chart: { type: "candlestick" as const },
  xaxis: { type: "datetime" as const },
  series: [
    {
      data: [
        { x: new Date("2026-12-01").getTime(), y: [6600, 6605, 6590, 6604] },
        { x: new Date("2026-12-02").getTime(), y: [6604, 6612, 6598, 6610] },
      ],
    },
  ],
};
```

## 22: What data format does a boxPlot chart need?

A boxPlot series takes objects with an `x` label and a `y` array of five numbers: minimum, first quartile, median, third quartile and maximum, in that order. Compute those values from your raw data before you pass them in, because the chart only draws the summary.

## 23: How do you build a treemap?

Use `chart.type: 'treemap'`. Each series holds objects with an `x` name and a `y` size, and each rectangle is sized by its `y` value. Set `legend.show` to `false` when the rectangle labels already name each item.

```ts
const options = {
  chart: { type: "treemap" as const },
  series: [
    {
      data: [
        { x: "Search", y: 120 },
        { x: "Direct", y: 80 },
        { x: "Social", y: 45 },
      ],
    },
  ],
};
```

## 24: How do you combine a bar and a line on one chart?

Use a mixed chart: set `chart.type` to `'line'` for the base and give each series its own `type`, such as `'column'` or `'line'`. Put the series on two y-axes when their units differ, by giving the axes in `yaxis` an array and pointing each series at one with `yAxisIndex`.

```ts
const options = {
  chart: { type: "line" as const },
  series: [
    { name: "Revenue", type: "column" as const, data: [420, 380, 510] },
    { name: "Margin", type: "line" as const, data: [22, 18, 26] },
  ],
  xaxis: { categories: ["Q1", "Q2", "Q3"] },
  yaxis: [
    { title: { text: "Revenue" } },
    { opposite: true, title: { text: "Margin %" } },
  ],
};
```

## 25: What is a sparkline and how do you enable one?

A sparkline is a small chart with no axes, grid or labels, used inline in a table or a sentence. Set `sparkline.enabled` to `true` and hide the toolbar, legend and grid to keep it compact. Give it a short height, such as 60 pixels, so the line reads as a trend.

```ts
const options = {
  chart: { type: "line" as const, height: 60, sparkline: { enabled: true } },
  stroke: { curve: "smooth" as const },
  series: [{ data: [4, 6, 5, 9, 7, 10] }],
};
```

## 26: How do you destroy a chart?

Call `chart.destroy()` when the chart's container leaves the page. It removes the rendered SVG and releases the chart's internal listeners and state, so the instance should not be used afterwards. Forgetting this call in a single-page app leaves charts behind each time the user navigates away.

## 27: How do you set the chart size?

Set `chart.width` and `chart.height`. Each takes a number of pixels or a string such as `'100%'`. The default width fills the container, so a height in pixels is the usual setting. If the container has no height of its own, set a fixed `chart.height` so the chart does not render at zero height.

## 28: How do you show a message when there is no data?

Set `noData.text` to the message you want, and optionally `noData.align`, `noData.verticalAlign` and `noData.style`. The message appears when every series is empty or missing. This is better than an empty box, because users can tell a loading or filtered-out state from a broken chart.

```ts
const options = {
  series: [],
  noData: { text: "No sales in this period", align: "center" as const },
};
```

## 29: How do you turn on the toolbar and the download menu?

The toolbar is on by default. You control it with `chart.toolbar.show`, and the buttons it shows come from `chart.toolbar.tools`, which has keys for download, selection, zoom, pan and reset. Export items such as PNG, SVG and CSV appear in the download menu when those tools are enabled.

```ts
const options = {
  chart: {
    toolbar: {
      show: true,
      tools: {
        download: true,
        selection: false,
        zoom: true,
        pan: true,
        reset: true,
      },
    },
  },
};
```

## 30: How do you enable zooming on a chart?

Zoom needs both a zoom tool in the toolbar and the `chart.zoom` settings. With `chart.zoom.enabled` set to `true` (the default for most line and area charts), dragging across the plot selects a range and zooms in. `chart.zoom.type` can be `'x'`, `'y'` or `'xy'` to limit the direction, and the reset button in the toolbar returns to the full range.

## 31: How do you switch a chart to dark mode?

Set `theme.mode` to `'dark'`. The palette, grid and text colors follow the mode unless you set them yourself. Use `theme.mode: 'light'` for the opposite. You can change the mode at runtime with `chart.updateOptions({ theme: { mode: 'dark' } })`.

```ts
const options = {
  theme: { mode: "dark" as const },
};
```

## 32: How do you set the font and default text color?

Use `chart.fontFamily` and `chart.foreColor` for the whole chart, and override a specific part with its own `style` object, such as `xaxis.labels.style`. Set the font once in the global options when a whole app should match your design system. Text colors need to meet contrast rules for your audience, so check them against the background.

```ts
const options = {
  chart: { fontFamily: "Inter, sans-serif", foreColor: "#374151" },
  xaxis: { labels: { style: { fontSize: "12px" } } },
};
```

## 33: How do you show markers on a line chart?

Set `markers.size` to the marker radius in pixels. A value of `0` hides markers, which is the default for many line charts. Set `markers.hover.size` to make the marker bigger on hover. Markers help when a line has few points, and they add visual weight when there are many.

```ts
const options = {
  chart: { type: "line" as const },
  markers: { size: 5, hover: { size: 7 } },
  series: [{ data: [3, 5, 4] }],
  xaxis: { categories: ["a", "b", "c"] },
};
```

## 34: How do you configure the grid lines?

The `grid` key controls the background lines. Set `grid.show` to hide them, `grid.borderColor` to change their color, and `grid.strokeDashArray` to draw them dashed. You can also toggle horizontal and vertical lines separately with `grid.xaxis.lines.show` and `grid.yaxis.lines.show`.

## 35: How do you control the first-render animation?

Animations are on by default, and each chart type gets its own initial effect, such as a line that draws along its path or bars that grow from the base. Set `chart.animations.enabled` to `false` to turn them off, or set `chart.animations.speed` in milliseconds to change the duration. Turn animations off for charts that render many times a second or when a user prefers reduced motion.

## 36: How do you use a gradient fill on an area or bar?

Set `fill.type` to `'gradient'` and configure the stops with `fill.gradient`. The stops are placed by percentage, and `shadeIntensity`, `opacityFrom` and `opacityTo` control the fade. The gradient applies to all series of the chart unless you pass a per-series fill through the series object.

```ts
const options = {
  chart: { type: "area" as const },
  fill: {
    type: "gradient" as const,
    gradient: {
      shadeIntensity: 1,
      opacityFrom: 0.6,
      opacityTo: 0.1,
      stops: [0, 90, 100],
    },
  },
  series: [{ data: [10, 14, 9, 16] }],
  xaxis: { categories: ["a", "b", "c", "d"] },
};
```

## 37: How do you handle a click on a data point?

Add a handler in `chart.events.dataPointSelection`. It receives the mouse event, the chart, and an options object with `seriesIndex` and `dataPointIndex`, which tell you which point was clicked. Use `chart.events.click` for clicks on the chart background and `chart.events.markerClick` for markers.

```ts
const options = {
  chart: {
    events: {
      dataPointSelection: (
        _e: MouseEvent,
        _chart: unknown,
        opts: { seriesIndex: number; dataPointIndex: number },
      ) => {
        console.log("Clicked", opts.seriesIndex, opts.dataPointIndex);
      },
    },
  },
};
```

## 38: How do you get a chart back later by its ID?

Give the chart an `id` in its options, such as `chart.id: 'sales'`, and call `ApexCharts.getChartByID('sales')`. The method returns the instance or `undefined` when no chart has that ID. This lets code outside the chart's own module update it without keeping a reference around.

```ts
import ApexCharts from "apexcharts";
const options = {
  chart: { id: "sales", type: "line" as const },
  series: [{ data: [1, 2] }],
};
// Later, in another module:
const sales = ApexCharts.getChartByID("sales");
sales?.updateSeries([{ data: [3, 4] }]);
```

## 39: What does the ApexCharts.exec method do?

`ApexCharts.exec(chartID, fn, ...args)` runs a method on the chart with the given ID and returns that method's result. It is a shortcut for the lookup and call done in two steps. Prefer the instance returned by `getChartByID` in typed code, because `exec` takes the method name as a string and is not checked by TypeScript.

```ts
ApexCharts.exec("sales", "updateSeries", [{ name: "Sales", data: [5, 6, 7] }]);
```

## 40: How do you set the locale?

Pass the locale objects to `chart.locales` and choose the default with `chart.defaultLocale`. The package ships locale JSON files in its `dist/locales` folder, and the toolbar labels and the date and number text follow the locale you pick. `chart.setLocale(name)` switches at runtime and returns a Promise, so await it before you read the labels.

```ts
import ApexCharts from "apexcharts";

const el = document.querySelector<HTMLElement>("#chart")!;
const de = await fetch("/locales/de.json").then((r) => r.json());

const chart = new ApexCharts(el, {
  chart: { defaultLocale: "de", locales: [de] },
  series: [{ data: [1, 2, 3] }],
});
await chart.render();
```

## 41: How do you export a chart as an image or a file?

The download menu in the toolbar exports PNG and SVG images and a CSV file for the data. From code, `chart.dataURI()` returns a Promise with an image data URI or a Blob, `chart.getSvgString()` returns the SVG markup, and `chart.exportToCSV()` downloads the data as CSV. Pass a `scale` to `dataURI` when you need a sharper image.

```ts
import ApexCharts from "apexcharts";
declare const chart: ApexCharts;
const result = await chart.dataURI({ scale: 2 });
if ("imgURI" in result) {
  const link = document.createElement("a");
  link.href = result.imgURI;
  link.download = "sales.png";
  link.click();
}
```

## 42: How do you set different options on small screens?

Use the `responsive` array. Each entry has a `breakpoint` in pixels and an `options` object that is merged over the base options when the chart is narrower than that breakpoint. Order the entries from the widest breakpoint to the narrowest so the smallest one wins where it applies.

```ts
const options = {
  chart: { type: "bar" as const },
  responsive: [
    {
      breakpoint: 480,
      options: {
        legend: { position: "bottom" as const },
        plotOptions: { bar: { horizontal: true } },
      },
    },
  ],
};
```

## 43: What does the render method return?

`render()` returns a Promise that resolves with the chart instance once the first draw is finished. Use it when the next step needs the chart to exist in the DOM, such as reading its SVG or calling `dataURI`. After that, change the chart with the update methods such as `updateOptions` and `updateSeries`.

## 44: What happens when a user clicks a legend item?

By default, clicking a legend item hides that series and clicking it again shows it. Set `legend.onItemClick.toggleDataSeries` to `false` to turn that off, and listen to `chart.events.legendClick` to know when a click happens.

```ts
const options = {
  legend: { onItemClick: { toggleDataSeries: false } },
};
```

## 45: How do you format numbers on the y-axis?

Use `yaxis.labels.formatter`. It receives the raw value and returns the string to show, so you can add units, thousands separators or a percent sign. Keep the formatter pure and fast, because the library calls it for each tick and again when it redraws.

```ts
const options = {
  yaxis: {
    labels: {
      formatter: (value: number) => `$${value.toLocaleString("en-US")}`,
    },
  },
};
```

## 46: How do you fix the y-axis min and max?

Set `yaxis.min` and `yaxis.max`. The axis always covers that range, even when the data falls outside it, so points beyond the range are drawn clipped. Fix the range only when it has a real meaning, such as 0 to 100 for a percentage. Otherwise let the library compute the range from the data.

## 47: How do you make a horizontal bar chart?

Set `plotOptions.bar.horizontal` to `true` on a `'bar'` chart. The category axis moves to the left and the value axis runs along the bottom. Labels on long category names fit better in a horizontal layout, which is why many dashboards use it for rankings.

```ts
const options = {
  chart: { type: "bar" as const },
  plotOptions: { bar: { horizontal: true, borderRadius: 4 } },
  series: [{ data: [44, 55, 41] }],
  xaxis: { categories: ["Search", "Social", "Email"] },
};
```

## 48: How do you put a total in the center of a donut?

Turn on `plotOptions.pie.donut.labels.total`. Set `show` to `true`, then give it a `label` and, if needed, a `formatter` that computes the number to show. The donut size itself comes from `plotOptions.pie.donut.size`. This works for a single series, so a donut with several series needs its total computed in the formatter.

## 49: How do you control the x-axis labels when there are many of them?

Use `xaxis.labels.rotate` to set the angle in degrees, `xaxis.labels.rotateAlways` to keep the angle even when the labels fit, and `xaxis.tickAmount` to set roughly how many labels appear. For a long category list, showing fewer labels and rotating the rest keeps the axis readable.

```ts
const options = {
  xaxis: {
    categories: ["January", "February", "March", "April", "May", "June"],
    labels: { rotate: -45, rotateAlways: true },
  },
};
```

## 50: What data shape does a bubble or scatter chart need?

A scatter series takes `{ x, y }` objects, and the x value can be a number or a datetime timestamp. A bubble series takes `{ x, y, z }`, where `z` sets the bubble size. Set `chart.type` to `'bubble'` for sized points, and use `plotOptions.bubble` for size limits. Scatter and bubble charts need a numeric x-axis, so set `xaxis.type` to `'numeric'` if the labels are plain numbers.

```ts
const options = {
  chart: { type: "bubble" as const },
  series: [
    {
      name: "Cities",
      data: [
        { x: 10, y: 20, z: 30 },
        { x: 25, y: 40, z: 12 },
      ],
    },
  ],
  xaxis: { type: "numeric" as const },
};
```

# Moderate Questions (51-100)

## 51: What is the difference between updateSeries and updateOptions?

`updateSeries` replaces the data and keeps the options as they are. `updateOptions` merges a new options object into the current config and re-renders with it, so it can change colors, axes, types or anything else. Use `updateSeries` for live data and `updateOptions` for a change in how the chart looks or behaves. Both return a Promise that resolves when the update is drawn.

```ts
await chart.updateSeries([{ name: "Sales", data: [12, 15, 19] }]);
await chart.updateOptions({ colors: ["#E53935"], yaxis: { min: 0 } });
```

## 52: What does the animate argument of updateSeries do?

The second argument, `animate`, decides whether the change is tweened from the old values to the new ones. It defaults to `true`, so each update plays a short transition. Pass `false` for frequent updates, such as a value that changes every second, where a transition on every tick would look like constant motion.

```ts
await chart.updateSeries([{ data: latestValues }], false);
```

## 53: When should you pass redraw to updateOptions?

`updateOptions` takes a `redraw` flag as its second argument. With `true`, the chart discards the old SVG and draws the new one from scratch instead of animating from the previous paths. Use it when the chart type changes or when a change to the structure would give a confusing morph, and leave it `false` for routine updates such as a new color or a title.

```ts
await chart.updateOptions({ chart: { type: "area" } }, true);
```

## 54: How does updateOptions merge nested objects?

The new options are merged into the stored config, so keys you do not mention keep their values. Nested objects are merged key by key, which means `updateOptions({ yaxis: { min: 0 } })` keeps the other `yaxis` settings. Arrays are not merged element by element: when you pass a new array, such as `colors` or `series`, it replaces the old one. Pass the whole array whenever you change it.

## 55: How do you add points to a live series without replacing the data?

Call `appendData` with one object per series, where each object's `data` holds the new points. The array index maps to the series index, and the points are added to the end of each series. This is the right call for a feed that keeps growing, because it avoids re-sending the whole history on every tick.

```ts
await chart.appendData([{ data: [{ x: Date.now(), y: 42 }] }]);
```

## 56: How do you add a whole new series to a chart?

Call `appendSeries` with the new series object. The new series is added after the existing ones and takes the next color in the palette. The method also takes an `animate` flag and an `overwriteInitialSeries` flag, which controls what `resetSeries` returns to later.

```ts
await chart.appendSeries({ name: "Forecast", data: [30, 34, 39] });
```

## 57: What does resetSeries do and when do you use it?

`resetSeries` restores the series and the zoom to the saved initial state. `updateSeries` overwrites that saved copy by default, so a Reset button returns to the most recent data passed to `updateSeries`. Pass `false` as the third argument of `updateSeries` to keep the original data as the reset target. `resetSeries` takes two optional flags, `shouldUpdateChart` and `shouldResetZoom`, which both default to `true`.

```ts
await chart.updateSeries([{ data: [5, 6, 7] }], true, false);
chart.resetSeries();
```

## 58: How do you show, hide or toggle a series from code?

Use `showSeries(name)`, `hideSeries(name)` and `toggleSeries(name)`. Each takes the series name, not its index. `isSeriesHidden(name)` returns `true` when the series is hidden, so a custom control can show the right state. These calls do the same thing as clicking the legend item.

```ts
chart.hideSeries("Mobile");
if (chart.isSeriesHidden("Mobile")) {
  chart.showSeries("Mobile");
}
```

## 59: How do you highlight one series?

Call `highlightSeries(name)` to dim every other series and emphasize the named one. Use it when a table or a list elsewhere on the page is hovered and the matching line should stand out. The name must match a series name exactly.

```ts
chart.highlightSeries("Mobile");
```

## 60: When does the mounted event fire, and what do you use it for?

`chart.events.mounted` fires once the chart has been drawn into the DOM for the first time. Use it when you need the SVG or the plot area, for example to attach a custom overlay or to measure the plot. It does not fire again on later updates, so put recurring work in `updated` instead.

```ts
const options = {
  chart: {
    events: {
      mounted: (chart: { el: HTMLElement }) => {
        console.log("Chart is in the DOM", chart.el);
      },
    },
  },
};
```

## 61: How do you react to a chart that has been updated?

Use `chart.events.updated`. It fires after each `updateOptions` or `updateSeries` redraw, so it is the place to sync a related widget, such as a summary number, with the new data. `animationEnd` fires after the first and any transition animation finish, which is the right hook when a value must appear only once the chart is fully drawn.

## 62: How do you read the selection from a box or lasso selection?

Enable a selection tool in the toolbar, then use `chart.events.selection`. It fires with the chart and an object whose `xaxis` and `yaxis` fields give the min and max of the box in data units. Use these values to filter a table or to set a range in another chart.

```ts
const options = {
  chart: {
    selection: { enabled: true },
    events: {
      selection: (
        _chart: unknown,
        opts?: { xaxis?: { min: number; max: number } },
      ) => {
        if (opts?.xaxis)
          console.log("Selected from", opts.xaxis.min, "to", opts.xaxis.max);
      },
    },
  },
};
```

## 63: How do you react to zooming with beforeZoom and zoomed?

`beforeZoom` runs before the zoom is applied and receives the requested x range. Return `false` from it to cancel the zoom, for example when the requested range is too small to read. `zoomed` runs after the zoom is applied, so use it to update a related view. Store the range from `zoomed` if you need to restore it later.

```ts
const options = {
  chart: {
    events: {
      beforeZoom: (
        _chart: unknown,
        range: { xaxis: { min: number; max: number } },
      ) => {
        return range.xaxis.max - range.xaxis.min > 1000;
      },
      zoomed: (
        _chart: unknown,
        range?: { xaxis: { min: number; max: number } },
      ) => {
        console.log("Zoomed to", range?.xaxis);
      },
    },
  },
};
```

## 64: How do you build a brush chart that controls a detail chart?

Give the overview chart `chart.brush.enabled` set to `true` and point it at the detail chart with `chart.brush.target`, which takes the target chart's ID. The overview draws a movable window, and moving it changes the zoom of the target. Set `chart.brush.autoScaleYaxis` to rescale the detail chart's y-axis to the visible range.

```ts
import ApexCharts from "apexcharts";
const overview = new ApexCharts(document.querySelector("#overview")!, {
  chart: {
    id: "overview",
    type: "area",
    brush: { enabled: true, target: "detail" },
  },
  series: [{ data: [1, 4, 2, 6, 5] }],
});
```

## 65: How do you sync zoom and tooltips across several charts?

Give the charts the same `chart.group` name. Charts that share a group follow each other's zoom and the crosshair tooltip, so a user who zooms one chart sees the others follow. Use a different group name for each set of charts that should move together, and leave `group` unset for charts that must stay independent.

```ts
const options = (group: string) => ({
  chart: { type: "line" as const, group, id: group + "-cpu" },
  series: [{ data: [10, 20, 15] }],
});
```

## 66: What does updateSyncedCharts do?

`updateOptions` takes a fourth argument, `updateSyncedCharts`, which defaults to `true`. When it is `true`, the same update is passed on to every chart in the same `chart.group`. Pass `false` when you want to change one chart in a group and leave the others as they are.

```ts
await chart.updateOptions({ yaxis: { min: 0 } }, false, true, false);
```

## 67: How do you get the other charts in the same group?

`getSyncedCharts()` returns every chart in the same `chart.group`, including the current chart. `getGroupedCharts()` returns the same set without the current chart. Use them when a custom control needs to update every chart in a group at once.

```ts
import ApexCharts from "apexcharts";
declare const chart: ApexCharts;
for (const other of chart.getGroupedCharts()) {
  other.updateOptions({ theme: { mode: "dark" } });
}
```

## 68: How do you format values in the tooltip?

Use `tooltip.y.formatter` to format the y value and `tooltip.x.formatter` to format the x label. Each formatter gets the raw value and returns a string. For a shared tooltip that lists every series, the formatter runs once for each series, so keep it fast.

```ts
const options = {
  tooltip: {
    y: {
      formatter: (value: number) => `${value.toFixed(1)} ms`,
    },
  },
};
```

## 69: How do you write a custom tooltip?

Set `tooltip.custom` to a function that returns the markup for the tooltip. The function receives the series index, data point index and the chart's wrapper, so you can read the value you need and build your own layout. Any value you put into the markup must be escaped first, because the returned string is inserted as HTML.

```ts
function escapeHtml(value: string): string {
  return value.replace(
    /[&<>"']/g,
    (ch) =>
      ({
        "&": "&amp;",
        "<": "&lt;",
        ">": "&gt;",
        '"': "&quot;",
        "'": "&#39;",
      })[ch] ?? ch,
  );
}

const options = {
  tooltip: {
    custom: ({
      series,
      seriesIndex,
      dataPointIndex,
      w,
    }: {
      series: number[][];
      seriesIndex: number;
      dataPointIndex: number;
      w: { globals: { labels: string[]; seriesNames: string[] } };
    }) => {
      const value = series[seriesIndex][dataPointIndex];
      const label = escapeHtml(w.globals.labels[dataPointIndex] ?? "");
      const name = escapeHtml(w.globals.seriesNames[seriesIndex] ?? "");
      return `<div class="tip"><strong>${name}</strong><br>${label}: ${value}</div>`;
    },
  },
};
```

## 70: How do you format data labels?

Use `dataLabels.formatter`. It gets the value and the chart options, and returns the text for each data label. This is separate from the tooltip formatter and the axis formatter, so set each one where it appears. Keep the text short, because long labels overlap on dense charts.

```ts
const options = {
  dataLabels: {
    formatter: (val: number) => `${Math.round(val)}%`,
  },
};
```

## 71: How do you format datetime labels on the x-axis?

Set `xaxis.labels.datetimeFormatter` with one format string per time unit, such as `year`, `month`, `day` and `hour`. The library picks the unit based on the visible range, so the labels change as the user zooms. Use `xaxis.labels.datetimeUTC: false` to show local time, or `true` to keep the labels in UTC.

```ts
const options = {
  xaxis: {
    type: "datetime" as const,
    labels: {
      datetimeUTC: true,
      datetimeFormatter: {
        year: "yyyy",
        month: "MMM 'yy",
        day: "dd MMM",
        hour: "HH:mm",
      },
    },
  },
};
```

## 72: How do you put one series on a second y-axis?

Make `yaxis` an array with one object per axis, and set `opposite: true` on the one that should sit on the right. Each series then uses one of the axes by its order in the array. This keeps series with different units readable on one chart, but the two scales can mislead a reader, so label both axes clearly.

```ts
const options = {
  series: [
    { name: "Visits", data: [1200, 1500, 1100] },
    { name: "Conversion", data: [2.1, 2.8, 1.9] },
  ],
  xaxis: { categories: ["Mon", "Tue", "Wed"] },
  yaxis: [
    { title: { text: "Visits" } },
    { opposite: true, title: { text: "Conversion %" } },
  ],
};
```

## 73: How do you add a vertical line to mark an x value?

Add an entry to `annotations.xaxis`. Each entry takes an `x` value, a `borderColor`, an optional `strokeDashArray` and a `label` object with the text. The value is in the same units as the x-axis, so a datetime axis uses timestamps.

```ts
const options = {
  annotations: {
    xaxis: [
      {
        x: Date.UTC(2026, 5, 1),
        borderColor: "#775DD0",
        label: {
          text: "Launch",
          style: { color: "#fff", background: "#775DD0" },
        },
      },
    ],
  },
};
```

## 74: How do you add a horizontal line for a y target?

Add an entry to `annotations.yaxis` with a `y` value, which sits on the first axis by default. Set `yAxisIndex` to choose a different axis, and `label` to name the target. A line like this is the standard way to show a goal or a threshold.

```ts
const options = {
  annotations: {
    yaxis: [
      {
        y: 100,
        borderColor: "#00E396",
        label: { text: "Target", borderColor: "#00E396" },
      },
    ],
  },
};
```

## 75: How do you mark a single point with an annotation?

Add an entry to `annotations.points`. It takes an `x` and `y` for the position, a `marker` object for its size and color, and a `label` for the text. Point annotations work for highlights such as a peak or a record, because they are tied to data coordinates and move when the chart zooms.

```ts
const options = {
  annotations: {
    points: [
      {
        x: "Mar",
        y: 58,
        marker: { size: 6, fillColor: "#fff", strokeColor: "#FF4560" },
        label: { text: "Record month" },
      },
    ],
  },
};
```

## 76: How do you remove one annotation or clear them all?

Give each annotation an `id` when you create it. Then call `removeAnnotation(id)` to delete that one, or `clearAnnotations()` to delete every annotation on the chart.

```ts
chart.removeAnnotation("launch-line");
chart.clearAnnotations();
```

## 77: How do you add an annotation after the chart has rendered?

Call `addXaxisAnnotation`, `addYaxisAnnotation` or `addPointAnnotation` with the same options object you would put in `annotations`. The annotation is drawn immediately. The optional `pushToMemory` flag stores the annotation in the chart's memory, which is the setting to use when it must persist.

```ts
chart.addYaxisAnnotation(
  {
    id: "goal",
    y: 80,
    borderColor: "#00E396",
    label: { text: "Goal" },
  },
  true,
);
```

## 78: How do you get the chart as a data URI or an SVG string?

`dataURI(options)` returns a Promise that resolves to an object with an `imgURI` string or a `blob`, depending on the browser path, so check which one you got. `getSvgString(scale)` returns a Promise with the SVG markup as text, which is handy for storing a chart or embedding it in an email template. Both calls work on the rendered chart, so wait for `render()` first.

```ts
import ApexCharts from "apexcharts";
declare const chart: ApexCharts;
const svg = await chart.getSvgString(2);
await fetch("/api/reports/chart.svg", {
  method: "POST",
  headers: { "Content-Type": "image/svg+xml" },
  body: svg,
});
```

## 79: How do you export the chart data to CSV from code?

Call `chart.exportToCSV()` to download the current series as a CSV file. Its options let you set the `fileName`, the `columnDelimiter` and the `lineDelimiter`, and you can pass a `series` array to export data other than what the chart shows. Use a semicolon delimiter when the target spreadsheet is set to a locale that uses commas for decimals.

```ts
chart.exportToCSV({ fileName: "sales-2026", columnDelimiter: ";" });
```

## 80: How do you make a 100% stacked bar chart?

Set `chart.stacked` to `true` and `chart.stackType` to `'100%'`. Each category then stretches to the full height, and the segments show each series' share of that category. The tooltip still shows the raw values, so check that users read the percentages as shares, not as totals.

## 81: How do you set your own color palette and dark theme colors?

Use `colors` for explicit colors, which override everything else. For a named set, pick one of the built-in palettes with `theme.palette` from `'palette1'` to `'palette10'`. Use `theme.palette` with a fixed name when you want the same colors in light and dark mode, because by default the palette changes with the mode.

```ts
const options = {
  theme: { mode: "light" as const, palette: "palette6" },
  series: [{ data: [1, 2, 3] }],
};
```

## 82: How do you make the chart fit its container and resize correctly?

Set `chart.redrawOnParentResize` to `true` so the chart re-renders when its container changes size, and `chart.redrawOnWindowResize` if the chart should respond to window resizes too. If the chart sits inside a card with a header, use `chart.parentHeightOffset` to subtract the header height. Keep the container's height fixed in CSS, because a container with no height gives the chart nothing to fill.

```ts
const options = {
  chart: {
    type: "line" as const,
    redrawOnParentResize: true,
    parentHeightOffset: 0,
  },
  series: [{ data: [1, 3, 2] }],
};
```

## 83: What does forceNiceScale do?

`yaxis.forceNiceScale` asks the axis to use round tick values, such as 0, 50 and 100, instead of the exact min and max of the data. This makes an axis easier to read and easier to compare across charts.

```ts
const options = {
  yaxis: { forceNiceScale: true },
  series: [{ data: [12, 47, 88] }],
};
```

## 84: How do you show one tooltip for all series, or one per series?

Set `tooltip.shared` to `true` to show one tooltip on the x position that lists every series, and set it to `false` to show the tooltip for only the point under the cursor. Shared tooltips suit line charts where users compare values at the same time. Individual tooltips suit charts with many series that would crowd one box.

```ts
const options = {
  tooltip: { shared: true, intersect: false },
};
```

## 85: How do you map values to colors in a heatmap?

Use `plotOptions.heatmap.colorScale.ranges`. Each range has `from`, `to`, `name` and `color`, and each cell's value gets the color of the range it falls in. Keep the ranges contiguous, because a value that falls in a gap has no color.

```ts
const options = {
  chart: { type: "heatmap" as const },
  plotOptions: {
    heatmap: {
      colorScale: {
        ranges: [
          { from: 0, to: 10, name: "Low", color: "#BBDEFB" },
          { from: 11, to: 30, name: "Mid", color: "#42A5F5" },
          { from: 31, to: 100, name: "High", color: "#0D47A1" },
        ],
      },
    },
  },
  series: [
    {
      name: "A",
      data: [
        { x: "x1", y: 5 },
        { x: "x2", y: 40 },
      ],
    },
  ],
};
```

## 86: How do you build a timeline or Gantt-style range bar?

Use `chart.type: 'rangeBar'`. Each data point has an `x` label and a `y` array holding a start and an end, which can be timestamps for a datetime axis. Set `xaxis.type` to `'datetime'` so the bars line up on the time scale.

```ts
const options = {
  chart: { type: "rangeBar" as const },
  xaxis: { type: "datetime" as const },
  series: [
    {
      name: "Work",
      data: [
        { x: "Design", y: [Date.UTC(2026, 0, 5), Date.UTC(2026, 0, 12)] },
        { x: "Build", y: [Date.UTC(2026, 0, 13), Date.UTC(2026, 1, 2)] },
      ],
    },
  ],
};
```

## 87: How do you draw a funnel chart?

ApexCharts draws a funnel with the bar type. Set `plotOptions.bar.isFunnel` to `true` and sort the data from the widest stage to the narrowest. Turn on data labels so each stage shows its count, because the bar widths alone make close values hard to compare.

```ts
const options = {
  chart: { type: "bar" as const },
  plotOptions: { bar: { horizontal: true, isFunnel: true } },
  series: [{ name: "Visitors", data: [1000, 620, 310, 95] }],
  xaxis: { categories: ["Visit", "Signup", "Trial", "Paid"] },
  dataLabels: { enabled: true },
};
```

## 88: How do you build a gauge with radialBar?

Use `chart.type: 'radialBar'` with a half circle by setting `plotOptions.radialBar.startAngle` to `-90` and `endAngle` to `90`. Put the value in a one-item series and show it in the center with `plotOptions.radialBar.dataLabels.value`. Gauges hide the grid and axes by design, so set the title and label text in the labels.

```ts
const options = {
  chart: { type: "radialBar" as const },
  plotOptions: {
    radialBar: {
      startAngle: -90,
      endAngle: 90,
      dataLabels: { value: { fontSize: "24px" } },
    },
  },
  series: [64],
  labels: ["Score"],
};
```

## 89: How do you set a fixed minimum and maximum on a datetime x-axis?

Set `xaxis.min` and `xaxis.max` to timestamps in milliseconds. The axis then covers that window even when the data sits outside it, which is useful for a report that always shows the same period. Use `Date.UTC` so the bounds do not change with the viewer's time zone.

```ts
const options = {
  xaxis: {
    type: "datetime" as const,
    min: Date.UTC(2026, 0, 1),
    max: Date.UTC(2026, 11, 31),
  },
  series: [
    {
      data: [
        [Date.UTC(2026, 3, 1), 10],
        [Date.UTC(2026, 8, 1), 14],
      ],
    },
  ],
};
```

## 90: How do you change the locale at runtime?

Call `chart.setLocale(name)` with the name of a locale that the chart has loaded. The method returns a Promise, so await it before you read the labels. Use it for a language switcher on a page where the user can change language without a reload. Load the locale JSON files from the package's `dist/locales` folder, or host copies of them with your app.

```ts
import ApexCharts from "apexcharts";

const el = document.querySelector<HTMLElement>("#chart")!;
const de = await fetch("/locales/de.json").then((r) => r.json());
const chart = new ApexCharts(el, {
  chart: { locales: [de], defaultLocale: "en" },
  series: [],
});
await chart.render();
await chart.setLocale("de");
```

## 91: What does the dynamicAnimation option control?

`chart.animations.dynamicAnimation` controls the transition used when data or options change after the first render. It is separate from the animation on the first draw, so a chart can draw in with an effect and then update without one. Turn it off for live data that should jump to the new values.

```ts
const options = {
  chart: {
    animations: { dynamicAnimation: { enabled: false } },
  },
};
```

## 92: How do you show crosshairs for an x value?

Set `xaxis.crosshairs` to draw a vertical line that follows the cursor and highlights the nearest x value. Set `xaxis.crosshairs.width` for the line width and `fill` for the shaded band. Crosshairs make it easier to read values in dense time series, and they work well alongside a shared tooltip.

```ts
const options = {
  xaxis: {
    type: "datetime" as const,
    crosshairs: { show: true, width: 1, stroke: { color: "#999" } },
  },
};
```

## 93: How do you change the chart background?

Set `chart.background` to a color string. It fills the chart area behind the plot, and it does not change the page behind the chart. Pair it with `theme.mode` so the text and grid colors still read well on the new background.

```ts
const options = {
  chart: { type: "line" as const, background: "#FAFAFA" },
  series: [{ data: [1, 2, 3] }],
};
```

## 94: What goes wrong when a chart sits in a hidden tab or a collapsed panel?

A chart rendered in an element with zero width or height draws nothing useful, because it measures the container when it renders. Render the chart when the panel becomes visible, or call `updateOptions` with a fresh width after the panel opens. For tabs, render on the first show and keep the instance so later switches do not re-create it.

```ts
let chart: ApexCharts | null = null;

function showPanel(el: HTMLElement) {
  if (!chart) {
    chart = new ApexCharts(el, {
      series: [{ data: [1, 2, 3] }],
      chart: { type: "line" },
    });
    void chart.render();
  }
}
```

## 95: How do you update a chart every second without flicker?

Call `updateSeries(data, false)` so the change is not animated, and keep the same chart instance instead of creating a new one each tick. If the series grows each tick, use `appendData` with a `streaming.maxPoints` limit so the array stays bounded. Batch several small changes into one update when you can, because each call re-renders the chart.

```ts
setInterval(async () => {
  const next = await fetchLatest();
  await chart.updateSeries([{ data: next }], false);
}, 1000);

declare function fetchLatest(): Promise<number[]>;
declare const chart: ApexCharts;
```

## 96: How do you turn the legend into a custom legend?

Set `legend.customLegendItems` to an array of series names. The legend then shows only those items, in that order, which is useful when some series should stay out of the legend. Combine it with `legend.onItemClick.toggleDataSeries: false` if the custom items drive the visibility through your own code.

```ts
const options = {
  legend: {
    customLegendItems: ["Revenue", "Forecast"],
    onItemClick: { toggleDataSeries: false },
  },
};
```

## 97: How do you handle null and missing values in a series?

Use `null` for a missing point. A line chart shows a gap at a null, so the missing value is visible instead of being drawn as zero. Keep missing values as `null` rather than `0`, because `0` is a real value and will change the average and the axis scale.

```ts
const options = {
  series: [{ name: "Temp", data: [12, null, 14, 15] }],
  xaxis: { categories: ["Mon", "Tue", "Wed", "Thu"] },
};
```

## 98: How do you control the thickness and spacing of bars?

Use `plotOptions.bar.columnWidth` for vertical bars, which takes a number of pixels or a percentage string such as `'45%'`. For horizontal bars, use `plotOptions.bar.barHeight` in the same way. `borderRadius` rounds the corners, and a wider column leaves less space between neighbors.

```ts
const options = {
  chart: { type: "bar" as const },
  plotOptions: { bar: { columnWidth: "45%", borderRadius: 4 } },
  series: [{ data: [44, 55, 41] }],
  xaxis: { categories: ["Jan", "Feb", "Mar"] },
};
```

## 99: How do you format a tooltip for a datetime series?

Set `tooltip.x.format` to a date format string. The tooltip then shows the date of the hovered point in that format, separate from the axis labels. Pick a format that matches the data's resolution, since a daily series shown with minutes looks wrong.

```ts
const options = {
  xaxis: { type: "datetime" as const },
  tooltip: { x: { format: "dd MMM yyyy" } },
};
```

## 100: How do you test the code that drives a chart?

Unit tests run in jsdom, which has no layout engine, so the chart's geometry cannot be checked there. Move the logic into plain functions that build the options and the update arguments, and test those directly. For the rendered output, use a browser test with Playwright or Cypress.

```ts
export function buildUpdateArgs(
  values: number[],
): [{ data: number[] }[], boolean] {
  return [[{ data: values }], false];
}

export async function refreshSeries(
  chart: {
    updateSeries: (
      s: { data: number[] }[],
      animate: boolean,
    ) => Promise<unknown>;
  },
  values: number[],
) {
  const [series, animate] = buildUpdateArgs(values);
  await chart.updateSeries(series, animate);
}
```

# Advanced Questions (101-150)

## 101: How does ApexCharts choose between SVG and canvas?

Every chart draws to SVG by default, which keeps axes, tooltips, annotations and exports sharp and selectable. `chart.renderer` accepts `'svg'`, `'canvas'` or `'auto'`. With `'auto'`, the series layer switches to canvas once the point count passes `chart.rendererThreshold`, which defaults to 8000 in the source. The canvas path needs `import 'apexcharts/features/renderer-canvas'`, and the rest of the chart stays SVG, so the same options work at both sizes.

```ts
import ApexCharts from "apexcharts";
import "apexcharts/features/renderer-canvas";

const chart = new ApexCharts(document.querySelector("#chart")!, {
  chart: { type: "line", renderer: "auto", rendererThreshold: 20000 },
  series: [
    { data: Array.from({ length: 50000 }, (_, i) => Math.sin(i / 100)) },
  ],
});
await chart.render();
```

## 102: How do you keep a chart fast with very large datasets?

Send the data in one pass, turn off the first-render animation for large series, and avoid rebuilding the whole series on each change. Use the canvas renderer for dense line data, and aggregate points on the server into buckets that match the pixel width of the chart. Large numbers of tooltips and data labels cost time on every redraw, so switch them off when the point count is high.

## 103: How does streaming trim data in appendData?

Set `chart.streaming.enabled` to `true` and `chart.streaming.maxPoints` to the number of points you want to keep per series. Each `appendData` call then drops the oldest points once the limit is reached, so memory stays flat for a feed that never stops. When `maxPoints` is not set, the library derives the limit from `xaxis.range` if you set one, and otherwise it does not trim.

```ts
import ApexCharts from "apexcharts";
const el = document.querySelector<HTMLElement>("#chart")!;
const chart = new ApexCharts(el, {
  chart: {
    type: "line",
    streaming: { enabled: true, maxPoints: 300 },
    animations: { enabled: false },
  },
  series: [{ name: "Latency", data: [] }],
});
```

## 104: What does a full update cost compared with appendData?

`updateSeries` replaces the whole data array, so the chart re-computes scales, paths and labels for every point. `appendData` adds points to the existing series and only the new points are new work, though the scales still update. For a feed of new values, `appendData` with a `maxPoints` limit scales far better than replacing the array each time.

## 105: How do you reduce the bundle with tree-shaking?

Import the default class from `apexcharts/core`, which has no chart types and no features, then add only the chart types you use, such as `apexcharts/line` and `apexcharts/bar`. Add the features you need, such as `apexcharts/features/legend` and `apexcharts/features/toolbar`. A chart that asks for something you did not import logs a console line that names the import, which helps you find the missing piece.

```ts
import ApexCharts from "apexcharts/core";
import "apexcharts/line";
import "apexcharts/features/legend";
import "apexcharts/features/toolbar";

const chart = new ApexCharts(document.querySelector("#chart")!, {
  chart: { type: "line" },
  series: [{ data: [1, 2, 3] }],
});
await chart.render();
```

## 106: When should you use the default import, apexcharts/full, or the core entry?

The default import gives the standard chart types and everyday features, which suits most apps. `apexcharts/full` includes every chart type and feature, which is simple but ships the most code, so use it for prototypes or internal tools where size does not matter. `apexcharts/core` plus per-type imports gives the smallest bundle and is the right choice for a public site where each kilobyte counts. Measure the bundle with your own build before you choose.

## 107: How do you load a feature only on the pages that need it?

Use a dynamic import so the feature code is loaded only when the chart needs it. This works for features such as annotations, trellis or the toolbar. Bundlers split the code into a separate chunk automatically.

```ts
import ApexCharts from "apexcharts";

const el = document.querySelector<HTMLElement>("#chart")!;
// Feature modules ship without type declarations, so TypeScript flags this import.
// @ts-expect-error feature module has no .d.ts
await import("apexcharts/features/annotations");

const chart = new ApexCharts(el, {
  series: [{ data: [1, 2, 3] }],
  annotations: { yaxis: [{ y: 2, label: { text: "Target" } }] },
});
await chart.render();
```

## 108: How does server-side rendering work for ApexCharts?

The server imports `apexcharts/ssr` and calls `ApexCharts.renderToHTML(options, size)`, which returns HTML with the SVG and the legend already in place. The browser imports `apexcharts/client` and calls `ApexCharts.hydrate(element, options)` to make the markup interactive. This removes the need to disable SSR for the chart, because the first paint is real content.

```ts
// Server (for example, in a route handler)
import ApexCharts from "apexcharts/ssr";

export async function chartMarkup(values: number[]): Promise<string> {
  return ApexCharts.renderToHTML(
    { chart: { type: "bar" }, series: [{ data: values }] },
    { width: 500, height: 300 },
  );
}
```

```ts
// Client (after the server markup is in the page)
import ApexCharts from "apexcharts/client";

ApexCharts.hydrateAll();
```

## 109: How do you avoid hydration mismatches with SSR?

The server and the client must build the same options, or the client draws a different chart from the one the server sent. Use the same options module on both sides and avoid values that differ by environment, such as the current time, a random ID, or the window size read during the render. Pass a `clientOptions` object to `hydrate` only for things that truly must differ in the browser, such as the user's locale.

## 110: What is the difference between renderToString and renderToHTML?

`renderToString` returns only the bare SVG, with no legend, which is what you need for an image, an email or a PDF. `renderToHTML` returns the chart's SVG wrapped with the HTML legend, ready to hydrate in a browser. Choose `renderToString` for static output and `renderToHTML` for a page that will become interactive.

## 111: How does the license key work for premium features?

Premium features such as the storyboard, crossfilter linking, the ink layer, the measure ruler, the context menu, perspectives and history run without a key, but they show an "APEXCHARTS" trial watermark. A valid key removes it. The key is set per chart with `chart.license`, globally with `ApexCharts.setLicense`, or through `window.Apex.license`, and the chart's own key wins over the others. The library re-checks the watermark on every render, so a key set late takes effect after the next update.

```ts
import ApexCharts from "apexcharts";
declare const licenseKey: string;

ApexCharts.setLicense(licenseKey);

const chart = new ApexCharts(document.querySelector<HTMLElement>("#chart")!, {
  chart: { type: "line", history: { enabled: true } },
  series: [{ data: [1, 2, 3] }],
});
```

## 112: Which parts of ApexCharts need a paid license?

Most of ApexCharts is free, including the standard chart types. The free Community license covers organizations under $2 million USD in annual revenue, operating budget, funding or equivalent resources, including commercial use. Larger organizations need a Commercial license, and anyone who ships ApexCharts inside a product sold to customers, or in a hosted product where users build or configure charts, needs an OEM license whatever their size. Read the current terms on the license page before you decide, because the thresholds are the vendor's to set.

## 113: Which chart types are premium and which are simply not in the default bundle?

Premium features are gated by a license key, while some chart types are only missing from the default bundle. The unit chart, which includes the waffle alias, and the raincloud chart are premium, and each needs its own import. Violin, sunburst, icicle, waterfall, dumbbell and streamgraph are not in the default bundle since version 8.0, but they need no key. Check both lists when a chart does not appear.

## 114: How do you draw small multiples with trellis?

Trellis splits one dataset into a grid of small charts, one per value of a field. Import the feature with `apexcharts/features/trellis`, then pass a `trellis` option with the grouping field and the number of columns. Each panel gets its own chart instance, and the registry gives you a panel by its key with `getPanel`. Trellis is a premium feature, so set a license key before you ship it.

```ts
import ApexCharts from "apexcharts";
import "apexcharts/features/trellis";

const rows = [
  { region: "North", month: "Jan", sales: 12 },
  { region: "South", month: "Jan", sales: 9 },
  { region: "North", month: "Feb", sales: 15 },
  { region: "South", month: "Feb", sales: 11 },
];

const chart = new ApexCharts(document.querySelector("#chart")!, {
  chart: { type: "line" },
  trellis: { by: "region", columns: 2, data: rows, x: "month", y: "sales" },
});
await chart.render();
```

## 115: How do you link several charts into a crossfilter dashboard?

Create a shared filter engine with `ApexCharts.crossfilter({ id, records })`, then give each chart `chart.link.enabled: true` and a `chart.link.dimension` function that returns the value each record filters on. Import the feature with `apexcharts/features/link`. A click or brush in one chart filters every linked chart to match, and the `filterChange` event reports the active filters and the counts. The crossfilter is premium, so it runs with a trial watermark until a key is set.

```ts
import ApexCharts from "apexcharts";
import "apexcharts/features/link";

const records = [
  { region: "North", plan: "Pro" },
  { region: "South", plan: "Free" },
];
ApexCharts.crossfilter({ id: "sales-dash", records });

const chart = new ApexCharts(document.querySelector<HTMLElement>("#regions")!, {
  chart: {
    type: "donut",
    link: { enabled: true, dimension: (row: { region: string }) => row.region },
    events: {
      filterChange: (
        _c: unknown,
        info?: { filteredCount: number; total: number },
      ) => {
        console.log(info?.filteredCount, "of", info?.total);
      },
    },
  },
  series: [1, 1],
  labels: ["North", "South"],
});
await chart.render();
```

## 116: How do you share a chart view through a URL?

Call `chart.perspectives.capture()` to get a compact token that holds the zoom window, hidden series, selections, annotations and theme. Put the token in the URL, and on load call `chart.perspectives.apply(token)` to restore the same view. The feature is premium and needs `import 'apexcharts/features/perspectives'`.

```ts
declare const chart: ApexCharts;
import "apexcharts/features/perspectives";

const token = chart.perspectives.capture();
const url = new URL(window.location.href);
url.searchParams.set("view", String(token));
history.replaceState(null, "", url);

// On page load:
const saved = new URL(window.location.href).searchParams.get("view");
if (saved) chart.perspectives.apply(saved, { animate: false });
```

## 117: How do you add undo and redo to a chart?

Import `apexcharts/features/history` and turn on `chart.history.enabled`. The library then records zooms, series toggles, option changes and annotation edits. Use `chart.history.undo()` and `chart.history.redo()` from your own buttons, and set `keyboard` to `true` to bind the keyboard shortcuts. Set `maxDepth` to cap the stack, and group several changes into one step with `chart.history.transaction(fn)`. History is a premium feature.

```ts
import ApexCharts from "apexcharts";
import "apexcharts/features/history";

const chart = new ApexCharts(document.querySelector<HTMLElement>("#chart")!, {
  chart: {
    type: "line",
    history: { enabled: true, maxDepth: 50, keyboard: true },
  },
  series: [{ data: [1, 2, 3] }],
});
await chart.render();

await chart.history.transaction(async () => {
  chart.hideSeries("Old");
  await chart.updateOptions({ title: { text: "Updated" } });
});
chart.history.undo();
```

## 118: How do you create a custom series type?

Call `ApexCharts.registerSeriesType(name, def)` with a `renderItem` function. The function gets a context for one data item and draws primitives through its `api`, and the custom type then inherits tooltips, events, the legend and keyboard navigation from the chart. Set `dataType` to `'rangeXY'` when each datum holds a low and high pair, so the y-axis scale includes both bounds.

Register the type before you create a chart that uses it. The exact primitive calls belong to the library's mark API, so read the type definitions for the names in your installed version before you write `renderItem`.

## 119: How do you add a plugin to ApexCharts?

Define an object with a `name`, a `setup(api)` function and an optional `destroy(api)` function, then pass it to `ApexCharts.registerPlugin`. Activate it per chart with `plugins: [{ name, options }]`. The `api` object is the stable surface plugins use, and `apiVersion` lets the library refuse plugins built for an older API.

```ts
import ApexCharts from "apexcharts";
const el = document.querySelector<HTMLElement>("#chart")!;
ApexCharts.registerPlugin({
  name: "value-badge",
  setup(api) {
    // Use the api passed in by the library, for example to add a layer.
    void api;
  },
  destroy() {},
});

const chart = new ApexCharts(el, {
  chart: { type: "line" },
  plugins: [{ name: "value-badge", options: {} }],
  series: [{ data: [1, 2, 3] }],
});
```

## 120: How do you register a brand theme and use design tokens?

Call `ApexCharts.registerTheme(name, def)` with a `mode` and a `palette` array of colors. For design tokens, define the `--apx-*` custom properties on your CSS root, such as `--apx-accent`, `--apx-grid` or `--apx-series-1`, and every chart reads them from the cascade. Tokens sit above the built-in palette but below explicit options, so a `colors` array still wins. Call `chart.refreshTokens()` after a runtime change to a token that does not itself trigger a render.

```ts
import ApexCharts from "apexcharts";

ApexCharts.registerTheme("brand", {
  mode: "light",
  palette: ["#0F62FE", "#24A148", "#F1C21B"],
});

// In CSS: :root { --apx-accent: #0f62fe; --apx-grid: #e0e0e0; }
```

## 121: How do you make a chart follow the OS light or dark setting?

Set `theme.follow` to `'os'`. The chart then reads the `prefers-color-scheme` and `prefers-contrast` media queries and updates without any JavaScript, and it is safe to render on the server. Set it to `false` to keep the chart's own `theme.mode` fixed. Test both modes, because the palette changes with the mode unless you fixed it.

```ts
const options = {
  theme: { follow: "os" as const },
  series: [{ data: [4, 2, 5] }],
};
```

## 122: How do you add a custom easing curve to the animations?

Register a function that maps progress from 0 to 1 onto an eased value with `ApexCharts.registerEasing(name, fn)`, then use the name in `chart.animations.easing`. The chart accepts named curves, cubic-bezier arrays and functions directly. A custom curve is useful when a brand needs a specific motion feel across every chart in an app.

```ts
import ApexCharts from "apexcharts";
ApexCharts.registerEasing("snap", (t: number) => 1 - Math.pow(1 - t, 4));

const options = {
  chart: { animations: { enabled: true, speed: 600, easing: "snap" } },
  series: [{ data: [3, 5, 2] }],
};
```

## 123: How do you build a scrollytelling chart?

Import `apexcharts/features/storyboard`, then call `chart.storyboard.bind({ beats })` with the prose sections and the saved chart views for each one. The chart morphs to the matching view as the reader scrolls, and reverses when they scroll back. `bind` returns a number, and `unbind` removes the scroll handling when the page leaves. Storyboards are premium.

```ts
import ApexCharts from "apexcharts";
import "apexcharts/features/storyboard";

const chart = new ApexCharts(document.querySelector<HTMLElement>("#chart")!, {
  chart: { type: "line" },
  series: [{ data: [1, 3, 2] }],
});
await chart.render();

const count = chart.storyboard?.bind();
console.log("Bound beats:", count);
```

## 124: When would you use the highlight filter?

The highlight filter is for part-of-whole charts, where a user picks one part and the others fade back. It is set with the `highlightFilter` option and needs `import 'apexcharts/features/highlight-filter'`. The `highlightFilterChanged` event tells you when a part is entered, updated or cleared, so a linked text panel can update. It is premium, so plan the license key before you use it in a product.

## 125: How do you draw a unit (pictogram) chart?

Set `chart.type` to `'unit'` and import `apexcharts/unit`, which adds the dot, pictogram, waffle and beeswarm layouts. Each unit stands for a fixed number of items, which makes proportions easy to read. Unit charts are premium, so a license key removes the trial watermark. Use `chart.rowSeries()` to get the row data when you need to rebuild the chart from its own state.

```ts
import ApexCharts from "apexcharts";
import "apexcharts/unit";

const chart = new ApexCharts(document.querySelector("#chart")!, {
  chart: { type: "unit" },
  series: [
    { name: "Yes", data: [72] },
    { name: "No", data: [28] },
  ],
});
await chart.render();
```

## 126: When would you choose the raincloud chart?

A raincloud chart combines a half density curve, a box summary and the raw points for one distribution, so a reader sees the shape, the quartiles and every observation together. It suits comparing a few groups where the spread matters more than the averages, such as response times across releases. It is premium and needs `apexcharts/raincloud`, so check the license terms and the bundle cost before you pick it over a violin or box plot.

## 127: How does the canvas renderer keep the chart readable?

The canvas renderer paints only the series layer, so the axes, the grid, the tooltips, the annotations and the exports remain SVG. That split keeps the text sharp and the interactive parts accessible, while the dense data paints fast. Check the exported image after you switch to canvas, because a feature that reads the series from the SVG layer will see less data.

## 128: What are the security risks of formatters and custom tooltips?

Formatters and `tooltip.custom` return strings that ApexCharts inserts as HTML, so a label or series name that contains markup can run script. The library escapes some values it passes to a formatter, such as the datum fields for unit charts, and it reruns the formatter when a name could break the markup. Do not rely on that for your own data. Escape every value you place in the returned HTML, and treat values from an API as untrusted input.

```ts
function safeText(value: unknown): string {
  return String(value).replace(
    /[&<>"']/g,
    (ch) =>
      ({
        "&": "&amp;",
        "<": "&lt;",
        ">": "&gt;",
        '"': "&quot;",
        "'": "&#39;",
      })[ch] ?? ch,
  );
}

const options = {
  tooltip: {
    y: { formatter: (v: number) => safeText(v) },
  },
};
```

## 129: How does the nonce option help with a Content Security Policy?

`chart.nonce` is applied to the style element that ApexCharts injects, so a strict `style-src` policy can allow the chart's CSS. Pass the same nonce your server puts in the policy. The `injectStyleSheet` option controls whether the chart injects that stylesheet at all.

```ts
const options = {
  chart: {
    type: "line" as const,
    nonce:
      document
        .querySelector('meta[name="csp-nonce"]')
        ?.getAttribute("content") ?? undefined,
  },
  series: [{ data: [1, 2, 3] }],
};
```

## 130: How do you make an ApexCharts chart accessible?

ApexCharts includes keyboard navigation across the data points and ARIA attributes on the chart, so screen reader users get more than a picture. Add a visible title and a short text summary beside the chart, since the summary carries the key finding for everyone. Check color contrast for the palette and the grid, and do not use color alone to tell series apart, because markers, dash patterns or labels help readers who cannot see the difference.

## 131: How do you add custom right-click or long-press actions?

Turn on `chart.contextMenu.enabled` and list the items under `chart.contextMenu.items`. The menu appears on right-click or long-press at a data point. The feature is premium, and it needs its own import from the features folder.

```ts
import "apexcharts/features/context-menu";

const options = {
  chart: {
    type: "line" as const,
    contextMenu: { enabled: true },
  },
  series: [{ data: [1, 2, 3] }],
};
```

## 132: How do you measure the change between two points?

The measure feature is a ruler: hold the key the chart documents, drag between two points, and it reads the change, the percentage and the slope. Pinned rulers re-project when the user zooms or resizes. Turn it on with `chart.measure.enabled` and import `apexcharts/features/measure`. It is premium.

## 133: How do you let users edit annotations on the chart?

Turn on `chart.ink.enabled`. Annotations then become draggable and resizable, a click creates a new one, snapping helps alignment, and a floating card lets the user rename, recolor or delete an annotation. The edits go through the undo history when that feature is on. Ink is a premium feature.

## 134: How do you use drilldown to go deeper into the data?

Drilldown is set up through the `drilldown` option, which holds the child series in `drilldown.series` and turns the feature on with `enabled`. Each parent data point refers to a child by its `drilldown` id. The `drillDown` method moves to a child level, `drillUp` steps back one level, and `drillToRoot` returns to the top. Use `clearDrilldownCache` after the data behind a level changes, so the next drill loads fresh values.

```ts
import ApexCharts from "apexcharts";
import "apexcharts/features/drilldown";

const chart = new ApexCharts(document.querySelector("#chart")!, {
  chart: { type: "bar" as const },
  series: [
    {
      name: "Sales",
      data: [
        { x: "Europe", y: 30, drilldown: "europe" },
        { x: "Asia", y: 45, drilldown: "asia" },
      ],
    },
  ],
  drilldown: {
    enabled: true,
    series: [
      {
        id: "europe",
        name: "Europe",
        data: [
          { x: "Germany", y: 12 },
          { x: "France", y: 18 },
        ],
      },
      {
        id: "asia",
        name: "Asia",
        data: [
          { x: "Japan", y: 25 },
          { x: "India", y: 20 },
        ],
      },
    ],
  },
});
await chart.render();
await chart.drillDown("europe");
await chart.drillUp();
```

## 135: How do you clean up charts in a single-page app?

Call `destroy()` on every chart when its component unmounts, and remove any listeners your own code added to the chart's events or to the window. Missing this step leaves old SVG and listeners in memory, and the leak grows each time the user returns to the page.

```ts
import ApexCharts from "apexcharts";
let chart: ApexCharts | null = null;

export function mountChart(el: HTMLElement, options: ApexCharts.ApexOptions) {
  chart = new ApexCharts(el, options);
  void chart.render();
  return () => {
    chart?.destroy();
    chart = null;
  };
}
```

## 136: What do you do when a chart renders blank?

Check the container first, because a chart in an element with no height or a zero width draws nothing useful. Then check that you awaited `render()` before you read from the chart, and that the series array is not empty. If the chart type needs a feature, look in the console for the line that names the missing import, since a chart that asks for an absent feature logs it. Finally, check the element is in the document when `render()` runs.

## 137: What happens when two charts share the same chart.id?

`ApexCharts.getChartByID` and `ApexCharts.exec` find a chart by its ID, and they return a single chart. When two charts share an ID, a lookup can return the wrong one, and an update meant for one chart changes the other. Give every chart a unique `chart.id` when you need to find it later, and skip the ID for charts that nothing looks up.

## 138: How do you check the chart's internal state for debugging?

`chart.getState()` returns a snapshot of the internal state, which helps when a chart shows values you do not expect. `chart.getChartArea()` returns the element that holds the plot, so you can place an overlay in the right spot. These are read-only views for debugging and custom overlays, so do not rely on their exact shape across versions.

## 139: How do you use print settings?

The `chart.print` option controls how the chart prints. Set `enabled` to `true` (the default) to hook into the browser's print events, and set the width the chart lays out at while printing so that a wide chart fits the page. Test the print preview in each browser you support, because page margins and scaling differ.

## 140: How do you pin the version of ApexCharts in production?

Pin the exact version in your lockfile for npm installs, and pin the CDN URL to a version such as `apexcharts@8.10.2` for a script tag. The unversioned CDN URL serves the newest release, including the next major, which can change what the default bundle contains. Upgrade on purpose, read the release notes, and run your visual tests before you ship.

## 141: What changed in the default bundle in version 8?

From version 8.0, several chart types are no longer in the default bundle. Violin, sunburst, icicle, waterfall, dumbbell and streamgraph each need their own import, and the unit and raincloud types need theirs too. A chart that uses one of these without the import logs a message that names the missing module. Check the install step of each upgrade, because a page that worked before can show an empty chart after a bundle change.

## 142: When should you choose ApexCharts over another JavaScript chart library?

ApexCharts suits teams that want a framework-free library with TypeScript types, zero runtime dependencies and a wide set of chart types, including SSR support. It is a good fit for dashboards and product pages that need interaction without a large framework layer. Compare the license terms with your organization's size and whether you ship it inside a product, because an OEM license may apply. Look at a library with a more specialized feature set, such as a scientific or a 3D chart library, when your needs go beyond what ApexCharts covers.

## 143: How do you decide between a streaming feed and a polled refresh?

A streaming feed with `appendData` and `maxPoints` suits a live sensor or log that produces points continuously and only the latest window matters. A polled refresh with `updateSeries` suits data that changes in batches, such as a report that updates every five minutes. Choose the approach that matches how the data arrives, and keep animations off for a high-frequency feed so the chart does not look busy.

## 144: How do you design a dashboard with many charts?

Share one options base object and one theme, and register a brand theme once instead of repeating options in every chart. Use a shared `chart.group` so zoom and tooltips line up across related charts. Create charts lazily when they scroll into view, and destroy them when they leave the page. Monitor the number of live charts, because each one holds its own SVG and listeners.

```ts
export const baseOptions = {
  chart: { fontFamily: "Inter, sans-serif", toolbar: { show: false } },
  theme: { mode: "light" as const },
  grid: { borderColor: "#E5E7EB" },
};

export function lineOptions(id: string, group: string, data: number[]) {
  return {
    ...baseOptions,
    chart: { ...baseOptions.chart, id, group, type: "line" as const },
    series: [{ name: id, data }],
  };
}
```

## 145: How do you export a dashboard for a PDF report?

Render each chart with `dataURI` at a high `scale` for raster output, or use `getSvgString` for vector output that stays sharp in the PDF. Set the print width so the charts match the page size, and place the image in your PDF generator. Check each chart after export, because a chart that depends on the toolbar or the legend layout can move when printed.

```ts
const svg = await chart.getSvgString(1);
await savePdfPage({ title: "Monthly sales", svg });

declare const chart: ApexCharts;
declare function savePdfPage(input: {
  title: string;
  svg: string;
}): Promise<void>;
```

## 146: How do you keep a user's zoom when data updates?

A data update can redraw the chart at its full range, which drops a zoom the user made. Store the range from the `zoomed` event, and pass it back after the update with `zoom` options or your own update call. Use `resetSeries` only for an explicit Reset action, so the chart does not reset on a timer.

```ts
let zoomRange: { min: number; max: number } | null = null;

const options = {
  chart: {
    events: {
      zoomed: (
        _c: unknown,
        range?: { xaxis: { min: number; max: number } },
      ) => {
        zoomRange = range
          ? { min: range.xaxis.min, max: range.xaxis.max }
          : null;
      },
    },
  },
};

async function refresh(
  chart: {
    updateSeries: (s: { data: number[] }[]) => Promise<unknown>;
    zoomX: (min: number, max: number) => void;
  },
  values: number[],
) {
  await chart.updateSeries([{ data: values }]);
  if (zoomRange) chart.zoomX(zoomRange.min, zoomRange.max);
}
```

## 147: How do you choose between one chart with several series and several linked charts?

Put series on one chart when the reader must compare them at the same x value, because a shared tooltip and one y-axis make that direct. Use several charts in a `chart.group` when the series have different units or scales, or when each needs its own type. A group keeps zoom and tooltips aligned, so the split costs little for the reader.

## 148: How would you show a live sensor feed at ten updates a second?

Create the chart once with animations off and streaming enabled with a `maxPoints` limit. Push each reading with `appendData`, and batch readings that arrive within the same frame into one call, so the chart redraws about sixty times a second at most. Move heavy work, such as aggregation, off the main thread, and keep the tooltip and the data labels off to save time on each redraw.

```ts
import ApexCharts from "apexcharts";
const el = document.querySelector<HTMLElement>("#chart")!;
const chart = new ApexCharts(el, {
  chart: {
    type: "line",
    animations: { enabled: false },
    streaming: { enabled: true, maxPoints: 600 },
    toolbar: { show: false },
  },
  series: [{ name: "Sensor", data: [] }],
  tooltip: { enabled: false },
});
await chart.render();

let pending: number[] = [];
function onReading(value: number) {
  pending.push(value);
}
setInterval(() => {
  if (pending.length === 0) return;
  const batch = pending;
  pending = [];
  void chart.appendData([{ data: batch.map((y) => ({ x: Date.now(), y })) }]);
}, 16);
```

## 149: How would you render charts on a server for emails or reports?

Use `apexcharts/ssr` in a Node process and call `renderToString` to get the bare SVG, which has no legend, so pair it with a text legend in the email. Use `renderToHTML` when the markup should keep the legend, and embed the result in a template. Keep the chart sizes fixed on the server, and check the output in each email client you target, since many clients strip scripts and some CSS.

```ts
import ApexCharts from "apexcharts/ssr";

export async function emailChartSvg(values: number[]): Promise<string> {
  return ApexCharts.renderToString(
    { chart: { type: "bar" }, series: [{ data: values }] },
    { width: 480, height: 260 },
  );
}
```

## 150: When do you wrap ApexCharts in a framework component, and what does the wrapper handle?

Use a framework wrapper such as the official React or Angular package when your app is built with that framework, since the wrapper creates, updates and destroys the chart with the component lifecycle. The wrapper passes your options through to the same core class, so the concepts in this file still apply. Check the wrapper's own docs for prop names and how it detects changes.
