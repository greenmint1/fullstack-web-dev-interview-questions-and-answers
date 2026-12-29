# Chart.js Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 questions about Chart.js: 50 easy, 50 moderate and 50 advanced. The answers target Chart.js 4.6.4, the current 4.x release, which uses ES modules, explicit component registration and the `plugins` and `scales` option layout. Framework wrappers such as ng2-charts or react-chartjs-2 are out of scope except for one question, because they have their own pages.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Chart.js and what does it render?](#1-what-is-chartjs-and-what-does-it-render)
- [2: How do you install Chart.js with npm?](#2-how-do-you-install-chartjs-with-npm)
- [3: How do you load Chart.js without a bundler?](#3-how-do-you-load-chartjs-without-a-bundler)
- [4: How do you create a basic line chart?](#4-how-do-you-create-a-basic-line-chart)
- [5: What does the type property control?](#5-what-does-the-type-property-control)
- [6: What are data.labels and data.datasets?](#6-what-are-datalabels-and-datadatasets)
- [7: What values can a dataset's data array hold?](#7-what-values-can-a-datasets-data-array-hold)
- [8: How do you add a dataset to a chart after it is created?](#8-how-do-you-add-a-dataset-to-a-chart-after-it-is-created)
- [9: Which chart types ship with Chart.js?](#9-which-chart-types-ship-with-chartjs)
- [10: What does the indexAxis option do?](#10-what-does-the-indexaxis-option-do)
- [11: How do borderColor and backgroundColor differ on a line chart?](#11-how-do-bordercolor-and-backgroundcolor-differ-on-a-line-chart)
- [12: How do you change the line width and dash pattern?](#12-how-do-you-change-the-line-width-and-dash-pattern)
- [13: How do you hide the legend or move it to another side?](#13-how-do-you-hide-the-legend-or-move-it-to-another-side)
- [14: How do you add a chart title and subtitle?](#14-how-do-you-add-a-chart-title-and-subtitle)
- [15: How do you turn tooltips off?](#15-how-do-you-turn-tooltips-off)
- [16: What does responsive do?](#16-what-does-responsive-do)
- [17: What does maintainAspectRatio do?](#17-what-does-maintainaspectratio-do)
- [18: What does aspectRatio do?](#18-what-does-aspectratio-do)
- [19: Why does a chart not fill its container?](#19-why-does-a-chart-not-fill-its-container)
- [20: How do you add x-axis and y-axis titles?](#20-how-do-you-add-x-axis-and-y-axis-titles)
- [21: How do you set minimum and maximum values on a scale?](#21-how-do-you-set-minimum-and-maximum-values-on-a-scale)
- [22: What does beginAtZero do?](#22-what-does-beginatzero-do)
- [23: How do you format tick labels with a callback?](#23-how-do-you-format-tick-labels-with-a-callback)
- [24: How do pie and doughnut charts differ, and what is cutout?](#24-how-do-pie-and-doughnut-charts-differ-and-what-is-cutout)
- [25: How do you color each bar differently?](#25-how-do-you-color-each-bar-differently)
- [26: How do you build a radar chart and what scale does it use?](#26-how-do-you-build-a-radar-chart-and-what-scale-does-it-use)
- [27: What does a polar area chart show?](#27-what-does-a-polar-area-chart-show)
- [28: How do you build a scatter chart?](#28-how-do-you-build-a-scatter-chart)
- [29: What does the r value mean in a bubble chart?](#29-what-does-the-r-value-mean-in-a-bubble-chart)
- [30: What does fill do on a line dataset?](#30-what-does-fill-do-on-a-line-dataset)
- [31: What does tension do?](#31-what-does-tension-do)
- [32: What does spanGaps do with null values?](#32-what-does-spangaps-do-with-null-values)
- [33: How do you show or hide point markers?](#33-how-do-you-show-or-hide-point-markers)
- [34: What is pointStyle?](#34-what-is-pointstyle)
- [35: What is a dataset's label used for?](#35-what-is-a-datasets-label-used-for)
- [36: How do you turn animation off or shorten it?](#36-how-do-you-turn-animation-off-or-shorten-it)
- [37: How do you set a chart's default font family, size and color?](#37-how-do-you-set-a-charts-default-font-family-size-and-color)
- [38: How do you update a chart after its data changes?](#38-how-do-you-update-a-chart-after-its-data-changes)
- [39: How do you destroy a chart and why should you?](#39-how-do-you-destroy-a-chart-and-why-should-you)
- [40: How do you get a chart instance from its canvas?](#40-how-do-you-get-a-chart-instance-from-its-canvas)
- [41: How do you export a chart as an image?](#41-how-do-you-export-a-chart-as-an-image)
- [42: What is layout.padding?](#42-what-is-layoutpadding)
- [43: What is the difference between a category scale and a linear scale?](#43-what-is-the-difference-between-a-category-scale-and-a-linear-scale)
- [44: What does Chart.register do?](#44-what-does-chartregister-do)
- [45: What is the chart.js/auto entry point?](#45-what-is-the-chartjsauto-entry-point)
- [46: How do you hide a dataset when the chart first renders?](#46-how-do-you-hide-a-dataset-when-the-chart-first-renders)
- [47: How do you show or hide grid lines?](#47-how-do-you-show-or-hide-grid-lines)
- [48: What colors does Chart.js use when you do not set any?](#48-what-colors-does-chartjs-use-when-you-do-not-set-any)
- [49: What does Chart.defaults hold, and how is it different from Chart.overrides?](#49-what-does-chartdefaults-hold-and-how-is-it-different-from-chartoverrides)
- [50: What happens when the canvas has zero width or height?](#50-what-happens-when-the-canvas-has-zero-width-or-height)

### Moderate Questions (51-100)

- [51: How do you import only what a bar chart needs?](#51-how-do-you-import-only-what-a-bar-chart-needs)
- [52: How do you build a stacked bar chart?](#52-how-do-you-build-a-stacked-bar-chart)
- [53: How do you build a stacked area chart?](#53-how-do-you-build-a-stacked-area-chart)
- [54: How do you draw bars and a line on the same chart?](#54-how-do-you-draw-bars-and-a-line-on-the-same-chart)
- [55: How do you add a secondary y-axis?](#55-how-do-you-add-a-secondary-y-axis)
- [56: How do you configure a time scale and why does it need an adapter?](#56-how-do-you-configure-a-time-scale-and-why-does-it-need-an-adapter)
- [57: How do you map custom keys with the parsing option?](#57-how-do-you-map-custom-keys-with-the-parsing-option)
- [58: What does parsing: false require?](#58-what-does-parsing-false-require)
- [59: How do you configure a logarithmic scale?](#59-how-do-you-configure-a-logarithmic-scale)
- [60: How do you control the number of ticks on an axis?](#60-how-do-you-control-the-number-of-ticks-on-an-axis)
- [61: How do you style grid lines differently for each axis or for the zero line?](#61-how-do-you-style-grid-lines-differently-for-each-axis-or-for-the-zero-line)
- [62: How do you handle clicks and hover events?](#62-how-do-you-handle-clicks-and-hover-events)
- [63: How do you find the elements at a pointer position yourself?](#63-how-do-you-find-the-elements-at-a-pointer-position-yourself)
- [64: What do the interaction modes do?](#64-what-do-the-interaction-modes-do)
- [65: How do you build an external tooltip?](#65-how-do-you-build-an-external-tooltip)
- [66: How do you keep HTML tooltips and labels safe?](#66-how-do-you-keep-html-tooltips-and-labels-safe)
- [67: How do you write a custom plugin?](#67-how-do-you-write-a-custom-plugin)
- [68: How do you put text in the center of a doughnut chart?](#68-how-do-you-put-text-in-the-center-of-a-doughnut-chart)
- [69: How do you change what a legend click does?](#69-how-do-you-change-what-a-legend-click-does)
- [70: How do you customize legend labels?](#70-how-do-you-customize-legend-labels)
- [71: How do you hide or show a dataset from code?](#71-how-do-you-hide-or-show-a-dataset-from-code)
- [72: What do the update modes do?](#72-what-do-the-update-modes-do)
- [73: What is the difference between animations and transitions?](#73-what-is-the-difference-between-animations-and-transitions)
- [74: How do you make a chart resize correctly inside a flexible layout?](#74-how-do-you-make-a-chart-resize-correctly-inside-a-flexible-layout)
- [75: Why does a chart look blurry, and how do you fix it?](#75-why-does-a-chart-look-blurry-and-how-do-you-fix-it)
- [76: How do you color bars or points based on their value?](#76-how-do-you-color-bars-or-points-based-on-their-value)
- [77: How do you style one segment of a line differently?](#77-how-do-you-style-one-segment-of-a-line-differently)
- [78: How do you create a gradient fill that matches the chart size?](#78-how-do-you-create-a-gradient-fill-that-matches-the-chart-size)
- [79: How do you fill the area between two lines?](#79-how-do-you-fill-the-area-between-two-lines)
- [80: How do you reduce a large line series with LTTB decimation?](#80-how-do-you-reduce-a-large-line-series-with-lttb-decimation)
- [81: When do you choose min-max decimation instead of LTTB?](#81-when-do-you-choose-min-max-decimation-instead-of-lttb)
- [82: How do you keep a chart fast with tens of thousands of points?](#82-how-do-you-keep-a-chart-fast-with-tens-of-thousands-of-points)
- [83: What does normalized: true change, and when is it unsafe?](#83-what-does-normalized-true-change-and-when-is-it-unsafe)
- [84: How do you format tooltip labels, for example as currency?](#84-how-do-you-format-tooltip-labels-for-example-as-currency)
- [85: How do you add a title, footer or extra lines to a tooltip?](#85-how-do-you-add-a-title-footer-or-extra-lines-to-a-tooltip)
- [86: How do you control which tooltip items appear and in what order?](#86-how-do-you-control-which-tooltip-items-appear-and-in-what-order)
- [87: How do you show a percentage of the total in a pie chart tooltip?](#87-how-do-you-show-a-percentage-of-the-total-in-a-pie-chart-tooltip)
- [88: How do you theme a chart for dark mode and react to theme changes?](#88-how-do-you-theme-a-chart-for-dark-mode-and-react-to-theme-changes)
- [89: How do you use patterns instead of color alone?](#89-how-do-you-use-patterns-instead-of-color-alone)
- [90: How do you show values on top of bars without a third-party plugin?](#90-how-do-you-show-values-on-top-of-bars-without-a-third-party-plugin)
- [91: How do you draw a horizontal threshold line?](#91-how-do-you-draw-a-horizontal-threshold-line)
- [92: How do you implement zoom and pan?](#92-how-do-you-implement-zoom-and-pan)
- [93: How do you show streaming data without the chart growing forever?](#93-how-do-you-show-streaming-data-without-the-chart-growing-forever)
- [94: How do you make a chart accessible to screen readers?](#94-how-do-you-make-a-chart-accessible-to-screen-readers)
- [95: How do you choose colors that stay readable?](#95-how-do-you-choose-colors-that-stay-readable)
- [96: Can you export a chart as vector PDF or SVG?](#96-can-you-export-a-chart-as-vector-pdf-or-svg)
- [97: How do you print a chart at the right size?](#97-how-do-you-print-a-chart-at-the-right-size)
- [98: How do you write multi-line axis labels?](#98-how-do-you-write-multi-line-axis-labels)
- [99: How do you write tests for a chart in jsdom?](#99-how-do-you-write-tests-for-a-chart-in-jsdom)
- [100: How do you catch rendering regressions in CI?](#100-how-do-you-catch-rendering-regressions-in-ci)

### Advanced Questions (101-150)

- [101: How is Chart.js structured internally?](#101-how-is-chartjs-structured-internally)
- [102: What is the difference between a dataset controller and an element?](#102-what-is-the-difference-between-a-dataset-controller-and-an-element)
- [103: What is the lifecycle of a scale?](#103-what-is-the-lifecycle-of-a-scale)
- [104: How does the registry resolve controllers, elements and scales?](#104-how-does-the-registry-resolve-controllers-elements-and-scales)
- [105: In what order do plugin hooks run?](#105-in-what-order-do-plugin-hooks-run)
- [106: How does the animator run transitions?](#106-how-does-the-animator-run-transitions)
- [107: How do you write a custom dataset controller?](#107-how-do-you-write-a-custom-dataset-controller)
- [108: When do you write a custom element?](#108-when-do-you-write-a-custom-element)
- [109: When do you write a custom scale?](#109-when-do-you-write-a-custom-scale)
- [110: How does parsing work internally, and why does it matter?](#110-how-does-parsing-work-internally-and-why-does-it-matter)
- [111: What does the normalized path do internally?](#111-what-does-the-normalized-path-do-internally)
- [112: How does LTTB decimation pick points, and what does it trade away?](#112-how-does-lttb-decimation-pick-points-and-what-does-it-trade-away)
- [113: How does min-max decimation keep peaks?](#113-how-does-min-max-decimation-keep-peaks)
- [114: How do you find performance bottlenecks in a chart?](#114-how-do-you-find-performance-bottlenecks-in-a-chart)
- [115: Should you update a chart or destroy and recreate it?](#115-should-you-update-a-chart-or-destroy-and-recreate-it)
- [116: How does hit testing work, and what does it cost?](#116-how-does-hit-testing-work-and-what-does-it-cost)
- [117: How does high-DPI rendering work, and what happens when the ratio changes?](#117-how-does-high-dpi-rendering-work-and-what-happens-when-the-ratio-changes)
- [118: How do you build a crosshair plugin?](#118-how-do-you-build-a-crosshair-plugin)
- [119: How is zoom and pan built on top of the scales?](#119-how-is-zoom-and-pan-built-on-top-of-the-scales)
- [120: How do you stream data without allocating on every sample?](#120-how-do-you-stream-data-without-allocating-on-every-sample)
- [121: How do time adapters parse and format dates?](#121-how-do-time-adapters-parse-and-format-dates)
- [122: How do time zones and daylight saving changes affect a time chart?](#122-how-do-time-zones-and-daylight-saving-changes-affect-a-time-chart)
- [123: How does option resolution work, and why does chart.options matter?](#123-how-does-option-resolution-work-and-why-does-chartoptions-matter)
- [124: When do scriptable options run, and what do they cost?](#124-when-do-scriptable-options-run-and-what-do-they-cost)
- [125: What is in the context object given to scriptable options?](#125-what-is-in-the-context-object-given-to-scriptable-options)
- [126: Where can HTML injection happen in a Chart.js setup?](#126-where-can-html-injection-happen-in-a-chartjs-setup)
- [127: Can the chart config come from untrusted JSON?](#127-can-the-chart-config-come-from-untrusted-json)
- [128: What are the license terms and dependencies of Chart.js?](#128-what-are-the-license-terms-and-dependencies-of-chartjs)
- [129: How do you render Chart.js on the server with server-side rendering?](#129-how-do-you-render-chartjs-on-the-server-with-server-side-rendering)
- [130: How do you add keyboard navigation over chart points?](#130-how-do-you-add-keyboard-navigation-over-chart-points)
- [131: How do you export a chart at a higher resolution than the screen?](#131-how-do-you-export-a-chart-at-a-higher-resolution-than-the-screen)
- [132: How do you render charts on the server for emails or reports?](#132-how-do-you-render-charts-on-the-server-for-emails-or-reports)
- [133: How do you keep a dashboard with many charts responsive?](#133-how-do-you-keep-a-dashboard-with-many-charts-responsive)
- [134: How do you avoid memory leaks in a single-page app?](#134-how-do-you-avoid-memory-leaks-in-a-single-page-app)
- [135: What are the side effects of global plugin and component registration?](#135-what-are-the-side-effects-of-global-plugin-and-component-registration)
- [136: How do plugin defaults and options work?](#136-how-do-plugin-defaults-and-options-work)
- [137: How do you plan an upgrade from an older Chart.js version to 4.x?](#137-how-do-you-plan-an-upgrade-from-an-older-chartjs-version-to-4x)
- [138: How do you keep Chart.js out of the critical path in a large app?](#138-how-do-you-keep-chartjs-out-of-the-critical-path-in-a-large-app)
- [139: When should you choose Chart.js instead of Apache ECharts, Highcharts, uPlot or D3?](#139-when-should-you-choose-chartjs-instead-of-apache-echarts-highcharts-uplot-or-d3)
- [140: How do canvas and SVG rendering compare for charts?](#140-how-do-canvas-and-svg-rendering-compare-for-charts)
- [141: A dashboard with 50 charts lags on every scroll. What do you check?](#141-a-dashboard-with-50-charts-lags-on-every-scroll-what-do-you-check)
- [142: How do you build live threshold alerts on a chart?](#142-how-do-you-build-live-threshold-alerts-on-a-chart)
- [143: How do you synchronize crosshairs or tooltips across several charts?](#143-how-do-you-synchronize-crosshairs-or-tooltips-across-several-charts)
- [144: A chart shows the wrong values. How do you debug it?](#144-a-chart-shows-the-wrong-values-how-do-you-debug-it)
- [145: Why does resizing cause a "ResizeObserver loop" error?](#145-why-does-resizing-cause-a-resizeobserver-loop-error)
- [146: How do you handle overlapping data labels?](#146-how-do-you-handle-overlapping-data-labels)
- [147: Why do custom web fonts look wrong in a chart?](#147-why-do-custom-web-fonts-look-wrong-in-a-chart)
- [148: A chart renders in development but is blank in production. What do you check?](#148-a-chart-renders-in-development-but-is-blank-in-production-what-do-you-check)
- [149: How do you keep plugin state from leaking across charts?](#149-how-do-you-keep-plugin-state-from-leaking-across-charts)
- [150: How do you measure and reduce the bundle size of Chart.js in a real app?](#150-how-do-you-measure-and-reduce-the-bundle-size-of-chartjs-in-a-real-app)

---

# Easy Questions (1-50)

## 1: What is Chart.js and what does it render?

Chart.js is an open-source charting library under the MIT license. It draws charts onto an HTML `<canvas>` element and is configured with a plain JavaScript object that describes the chart type, the data and the options. It ships with common chart types such as line, bar, pie, doughnut, radar, polar area, scatter and bubble. Because it draws pixels on a canvas, the chart is not a set of DOM or SVG nodes, which affects styling, accessibility and testing.

## 2: How do you install Chart.js with npm?

Install the package and import only the parts you use, or import everything through the `chart.js/auto` entry point. The current 4.x line is an ES module package and pulls in `@kurkle/color` as its only runtime dependency.

```bash
npm install chart.js
```

## 3: How do you load Chart.js without a bundler?

Load the UMD build with a script tag and pin the version so a future release does not change your page. The UMD file exposes a global `Chart` object.

```html
<canvas id="sales"></canvas>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.6.4/dist/chart.umd.min.js"></script>
<script>
  new Chart(document.getElementById("sales"), {
    type: "bar",
    data: {
      labels: ["Jan", "Feb"],
      datasets: [{ label: "Sales", data: [3, 5] }],
    },
  });
</script>
```

## 4: How do you create a basic line chart?

Create a `Chart` with a canvas element and a config object. In Chart.js 4 you must register the controller, elements, scales and plugins you use before you create the chart. The example registers the parts a line chart with a legend and tooltip needs.

```ts
import {
  Chart,
  LineController,
  LineElement,
  PointElement,
  LinearScale,
  CategoryScale,
  Tooltip,
  Legend,
} from "chart.js";

Chart.register(
  LineController,
  LineElement,
  PointElement,
  LinearScale,
  CategoryScale,
  Tooltip,
  Legend,
);

const canvas = document.getElementById("sales") as HTMLCanvasElement;

const chart = new Chart(canvas, {
  type: "line",
  data: {
    labels: ["Jan", "Feb", "Mar"],
    datasets: [{ label: "Sales", data: [12, 19, 7] }],
  },
});
```

## 5: What does the type property control?

The `type` property selects the chart controller, which decides how datasets become elements, which default options apply and which scales are expected. Valid values include `'bar'`, `'line'`, `'pie'`, `'doughnut'`, `'polarArea'`, `'radar'`, `'scatter'` and `'bubble'`. You can also set `type` on an individual dataset to mix chart types in one chart.

## 6: What are data.labels and data.datasets?

`data.labels` is an array of category names. A category scale uses them as tick labels on the x-axis and shows them in tooltips. `data.datasets` is an array of series. Each dataset has its own `data` array and styling properties such as `label`, `backgroundColor` and `borderColor`.

## 7: What values can a dataset's data array hold?

For a category axis, the array holds plain numbers that line up with `labels` by index. For linear or time axes, each item is an object such as `{ x: 10, y: 4 }`, and bubble charts add an `r` value. A `null` entry creates a gap in a line. Data can also be objects with custom keys, which you map with the `parsing` option.

```ts
const scatterData = [
  { x: 1.5, y: 3 },
  { x: 2.2, y: 4.8 },
  { x: 3.9, y: null }, // gap
];
```

## 8: How do you add a dataset to a chart after it is created?

Push a new dataset onto `chart.data.datasets`, then call `chart.update()` so Chart.js builds the new series and runs the update animation. Without the update call the canvas does not change.

```ts
chart.data.datasets.push({
  label: "Costs",
  data: [5, 9, 4],
  borderColor: "rgb(220, 38, 38)",
});
chart.update();
```

## 9: Which chart types ship with Chart.js?

The core library includes bar, line, pie, doughnut, polar area, radar, scatter and bubble charts. Each one is backed by a controller class such as `BarController`, `LineController`, `PieController` or `BubbleController`. Other chart shapes, such as candlestick or heatmap charts, are not in the core and come from community plugins or other libraries.

## 10: What does the indexAxis option do?

`indexAxis` swaps which axis carries the category index. The default is `'x'`. Setting `indexAxis: 'y'` on a bar chart makes it horizontal, with the labels on the y-axis. The same option also works on line charts, so you can build horizontal lines.

```ts
new Chart(canvas, {
  type: "bar",
  data: {
    labels: ["Docs", "Blog", "Video"],
    datasets: [{ label: "Views", data: [120, 80, 45] }],
  },
  options: { indexAxis: "y" },
});
```

## 11: How do borderColor and backgroundColor differ on a line chart?

`borderColor` colors the line itself. `backgroundColor` colors the fill area when `fill` is enabled, and it also colors the point markers unless you set `pointBackgroundColor`. Use `pointBorderColor` for the outline of each marker.

## 12: How do you change the line width and dash pattern?

Set `borderWidth` for thickness and `borderDash` for a dash pattern given as an array of on and off lengths in pixels. Both are dataset options, so each series can differ.

```ts
datasets: [
  { label: "Actual", data: [3, 4, 6], borderWidth: 3 },
  { label: "Forecast", data: [3, 5, 7], borderWidth: 2, borderDash: [6, 4] },
];
```

## 13: How do you hide the legend or move it to another side?

The legend is a plugin, so its options live under `options.plugins.legend`. Set `display: false` to hide it, or `position` to one of `'top'`, `'bottom'`, `'left'` or `'right'`.

```ts
options: {
  plugins: {
    legend: { display: true, position: 'bottom' },
  },
}
```

## 14: How do you add a chart title and subtitle?

Title and subtitle are plugins with the `title` and `subtitle` options. Both must be registered, and both draw text on the canvas. Set `display: true` on the title because it is off by default.

```ts
import { Chart, Title, SubTitle } from "chart.js";

Chart.register(Title, SubTitle);

new Chart(canvas, {
  type: "bar",
  data: { labels: ["Jan"], datasets: [{ data: [4] }] },
  options: {
    plugins: {
      title: { display: true, text: "Monthly revenue" },
      subtitle: { display: true, text: "USD, 2026" },
    },
  },
});
```

## 15: How do you turn tooltips off?

Set `options.plugins.tooltip.enabled` to `false`. Tooltips are on by default when the Tooltip plugin is registered, and they respond to the interaction mode you choose. Turn them off when the chart is a static image or when you show your own detail panel.

## 16: What does responsive do?

`responsive: true` (the default) makes the chart resize when its parent element changes size. Chart.js watches the container with a resize observer and redraws at the new size. The parent must have a size of its own, because a canvas with no height and no defined container can collapse to zero.

## 17: What does maintainAspectRatio do?

`maintainAspectRatio` (default `true`) keeps the chart's width-to-height ratio when it resizes. Set it to `false` when the parent element controls the height, such as a flex layout or a fixed-height card, and the chart should fill that box.

```html
<div style="position: relative; height: 320px;">
  <canvas id="chart"></canvas>
</div>
```

```ts
options: { responsive: true, maintainAspectRatio: false }
```

## 18: What does aspectRatio do?

`aspectRatio` sets the width-to-height ratio used when `maintainAspectRatio` is `true`. The default is `2`, which means the chart is twice as wide as it is tall. Change it to `1` for square charts, or raise it for wide, short charts such as sparklines.

## 19: Why does a chart not fill its container?

The most common causes are a container with no height, a canvas that keeps its default size, or `maintainAspectRatio` left at `true`. Wrap the canvas in a `position: relative` element with an explicit height and set `maintainAspectRatio: false`. Avoid setting the canvas `width` and `height` attributes in CSS, because Chart.js sets the drawing buffer size itself.

## 20: How do you add x-axis and y-axis titles?

Each scale has a `title` object. Set `display: true` and a `text` value for each axis you want labeled.

```ts
options: {
  scales: {
    x: { title: { display: true, text: 'Month' } },
    y: { title: { display: true, text: 'Revenue (USD)' } },
  },
}
```

## 21: How do you set minimum and maximum values on a scale?

Use the `min` and `max` options on a linear or time scale. Setting them stops Chart.js from picking its own bounds from the data. This is useful for fixed ranges such as percentages from 0 to 100.

```ts
options: {
  scales: {
    y: { min: 0, max: 100 },
  },
}
```

## 22: What does beginAtZero do?

`beginAtZero: true` forces a linear scale to include zero, even when all data values are far above it. Bar charts start from zero by default, so the option matters most for line charts. It does not change the data, only the axis range.

## 23: How do you format tick labels with a callback?

Use `ticks.callback` on a scale. The function receives the tick value and returns the label string. Use `Intl.NumberFormat` for localized numbers, so the output matches the reader's locale.

```ts
const currency = new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' });

options: {
  scales: {
    y: {
      ticks: {
        callback: (value) => currency.format(Number(value)),
      },
    },
  },
}
```

## 24: How do pie and doughnut charts differ, and what is cutout?

A pie chart draws slices from the center. A doughnut chart is the same data with a hole in the middle, and `cutout` sets the size of that hole, either as a percentage such as `'60%'` or as a pixel value. Both use one dataset of values, and the labels become the slice names.

```ts
new Chart(canvas, {
  type: "doughnut",
  data: {
    labels: ["Free", "Pro", "Team"],
    datasets: [{ data: [620, 240, 90] }],
  },
  options: { cutout: "60%" },
});
```

## 25: How do you color each bar differently?

Pass an array of colors to `backgroundColor`, with one entry per data point. This is the simplest way to highlight one bar. For colors that depend on the value, use a scriptable option, covered later in this file.

```ts
datasets: [
  {
    label: "Signups",
    data: [40, 65, 22],
    backgroundColor: ["#2563eb", "#16a34a", "#dc2626"],
  },
];
```

## 26: How do you build a radar chart and what scale does it use?

A radar chart plots values on several spokes that meet at the center. It uses `RadarController`, the `RadialLinearScale` registered under the `r` key, plus point and line elements. Each dataset is one polygon, and the labels name the spokes.

```ts
import {
  Chart,
  RadarController,
  RadialLinearScale,
  PointElement,
  LineElement,
  Filler,
  Tooltip,
} from "chart.js";

Chart.register(
  RadarController,
  RadialLinearScale,
  PointElement,
  LineElement,
  Filler,
  Tooltip,
);

new Chart(canvas, {
  type: "radar",
  data: {
    labels: ["Speed", "Memory", "Bundle", "Docs", "Plugins"],
    datasets: [{ label: "Lib A", data: [8, 6, 7, 9, 5], fill: true }],
  },
  options: {
    scales: { r: { beginAtZero: true, min: 0, max: 10 } },
  },
});
```

## 27: What does a polar area chart show?

A polar area chart draws equal-angle wedges whose radius grows with the value, so it shows magnitude in a way that is closer to a pie chart than a bar chart. It uses `PolarAreaController`, `RadialLinearScale` and `ArcElement`. Radius differences are hard to compare by eye, so use it for a small number of categories where the rough size is enough.

## 28: How do you build a scatter chart?

Use the `scatter` type with `{ x, y }` objects in `data`. Both axes need a linear or time scale, because a scatter chart has no category labels. Register `ScatterController`, `PointElement` and `LinearScale`. Chart.js does not draw connecting lines by default for scatter charts unless you set `showLine: true`.

```ts
import { Chart, ScatterController, PointElement, LinearScale } from "chart.js";

Chart.register(ScatterController, PointElement, LinearScale);

new Chart(canvas, {
  type: "scatter",
  data: {
    datasets: [
      {
        label: "Users",
        data: [
          { x: 12, y: 3.1 },
          { x: 30, y: 6.4 },
          { x: 48, y: 9.2 },
        ],
      },
    ],
  },
});
```

## 29: What does the r value mean in a bubble chart?

Each bubble point is `{ x, y, r }`, and `r` is the radius in pixels, not a value on a scale. Chart.js does not scale radius to the data for you, so a large `r` produces a large bubble regardless of the axis range. If you want radius to reflect a value, normalize that value to a sensible pixel range before you build the dataset.

## 30: What does fill do on a line dataset?

`fill` closes the area under or between a line and a reference, and paints it with the dataset's `backgroundColor`. The Filler plugin must be registered. `fill: true` is the same as `fill: 'origin'`, which fills to the zero line of the axis. You can also fill to `'start'`, `'end'`, to another dataset by index, or to a numeric value.

```ts
import { Chart, Filler } from "chart.js";

Chart.register(Filler);

datasets: [
  {
    label: "Load",
    data: [4, 7, 5, 9],
    fill: "start",
    backgroundColor: "rgba(37, 99, 235, 0.2)",
  },
];
```

## 31: What does tension do?

`tension` controls how curved a line segment is. It is a number from `0` for straight segments to around `1` for very smooth curves. Values near `0.3` to `0.4` are common for trend lines. Smoothing changes the drawn shape only, so it can make a line appear to pass between data points, which may mislead readers on sparse data.

## 32: What does spanGaps do with null values?

By default a `null` value breaks a line into separate pieces. Setting `spanGaps: true` on the dataset, or on the options for all datasets, connects the points on either side of the gap instead. Use it for series where a missing reading should not show as a break, and leave it off when missing data needs to be visible.

## 33: How do you show or hide point markers?

Point markers are controlled by `pointRadius`, which sets the normal size, and `pointHoverRadius`, which sets the size on hover. Set `pointRadius: 0` to hide markers while keeping the line. Set `pointHitRadius` to widen the invisible hit area so hovering a thin line is easier.

```ts
datasets: [
  {
    label: "CPU",
    data: [20, 35, 28, 60],
    pointRadius: 0,
    pointHoverRadius: 5,
    pointHitRadius: 10,
  },
];
```

## 34: What is pointStyle?

`pointStyle` chooses the marker shape. Built-in values include `'circle'`, `'triangle'`, `'rect'`, `'rectRounded'`, `'rectRot'`, `'star'`, `'cross'`, `'crossRot'`, `'dash'` and `'line'`. You can also pass an `HTMLImageElement` or `HTMLCanvasElement`, which lets you draw custom markers. Use distinct shapes as well as colors so the series can be told apart in grayscale print or by people with color vision deficiency.

## 35: What is a dataset's label used for?

The `label` is the series name. Chart.js shows it in the legend, in the tooltip title for a single dataset, and in any custom tooltip or export you build. A chart without labels still draws, but readers cannot tell which line is which without a legend or direct labels.

## 36: How do you turn animation off or shorten it?

Set `animation: false` in the chart options to disable every transition, including the first draw. To keep a short fade without the default duration, set `animation: { duration: 300 }`. For a single update that should skip animation, call `chart.update('none')`.

```ts
options: {
  animation: false;
}
```

## 37: How do you set a chart's default font family, size and color?

Set the values on `Chart.defaults`, which applies to every chart created after the change. The `font` object holds `family`, `size`, `weight` and `lineHeight`, and `color` sets the default text color. Set these before you create charts, or set them on a specific chart through `options.font` and its color options.

```ts
Chart.defaults.font.family = "Inter, system-ui, sans-serif";
Chart.defaults.font.size = 13;
Chart.defaults.color = "#374151";
```

## 38: How do you update a chart after its data changes?

Change the data in place, then call `chart.update()`. Chart.js compares the new state with the old one and animates the difference. You can replace a dataset's `data` array with a new array or push items into the existing one. Changing options also needs an update call, because Chart.js resolves options when it updates.

```ts
chart.data.datasets[0].data = [14, 9, 22];
chart.data.labels = ["Mon", "Tue", "Wed"];
chart.update();
```

## 39: How do you destroy a chart and why should you?

Call `chart.destroy()` to remove the event listeners, the resize observer and the chart's internal state, and to free the canvas for reuse. Skipping it leaks listeners in single-page apps where components mount and unmount. Creating a second chart on a canvas that still has an active chart also fails with a "Canvas is already in use" error.

```ts
chart.destroy();
```

## 40: How do you get a chart instance from its canvas?

Use the static `Chart.getChart` method. It accepts the canvas element or its id and returns the `Chart` instance, or `undefined` when no chart is attached. This helps when a later part of the code needs the chart but does not hold a reference to it.

```ts
const existing = Chart.getChart("sales");
if (existing) {
  existing.destroy();
}
```

## 41: How do you export a chart as an image?

Call `chart.toBase64Image(type, quality)`, which returns a data URL. The `type` argument is a MIME type such as `'image/png'` or `'image/jpeg'`. The image has a transparent background unless you paint one, so a JPEG export with a transparent background turns black in many viewers. The method is synchronous, while `canvas.toBlob` is the better choice for large files.

```ts
const png = chart.toBase64Image("image/png", 1);
const link = document.createElement("a");
link.href = png;
link.download = "chart.png";
link.click();
```

## 42: What is layout.padding?

`layout.padding` adds space between the canvas edge and the chart area, where axis labels and titles are drawn. It takes a number for equal padding on all sides or an object such as `{ top: 8, right: 16, bottom: 8, left: 8 }`. Increase it when labels at the edges are clipped.

```ts
options: {
  layout: { padding: { top: 8, right: 16, bottom: 8, left: 8 } },
}
```

## 43: What is the difference between a category scale and a linear scale?

A category scale places each entry from `labels` at an evenly spaced position in order. It suits named groups such as months or products. A linear scale treats the values as numbers, so spacing follows the value, which suits measurements and scatter plots. Using a category scale with uneven numeric x values distorts the spacing, so pick the scale that matches the meaning of the data.

## 44: What does Chart.register do?

`Chart.register` adds controllers, elements, scales and plugins to the global registry, so the chart types and options that use them become available. Chart.js 4 requires this step because the core no longer registers everything automatically. Calling `Chart.register(...registerables)` registers every built-in part, which is simple but adds to the bundle size.

```ts
import { Chart, registerables } from "chart.js";

Chart.register(...registerables);
```

## 45: What is the chart.js/auto entry point?

`chart.js/auto` is a side-effect import that registers all built-in controllers, elements, scales and plugins when the module loads. It is the quickest way to get started, because you do not need to list parts. The cost is a larger bundle, since the parts you never use are still included. Use named imports with `Chart.register` for production apps where bundle size matters.

```ts
import Chart from "chart.js/auto";

new Chart(canvas, {
  type: "bar",
  data: { labels: ["A", "B"], datasets: [{ data: [2, 5] }] },
});
```

## 46: How do you hide a dataset when the chart first renders?

Set `hidden: true` on the dataset. The series is built but not drawn, and its legend entry appears with a struck-through or dimmed style. A reader can click the legend entry to show it. Use this for optional series such as forecasts or comparison lines that should not clutter the first view.

```ts
datasets: [
  { label: "Last year", data: [3, 4, 2], hidden: true },
  { label: "This year", data: [5, 6, 4] },
];
```

## 47: How do you show or hide grid lines?

Each scale has a `grid` object. Set `display: false` to remove grid lines for that axis. Use `drawOnChartArea: false` to keep the grid lines at the edge of the chart and remove those through the plot area. Grid lines add visual noise on dense charts, so removing them from one axis is often enough.

```ts
options: {
  scales: {
    x: { grid: { display: false } },
    y: { grid: { color: 'rgba(0, 0, 0, 0.08)' } },
  },
}
```

## 48: What colors does Chart.js use when you do not set any?

The built-in Colors plugin assigns colors from a palette to datasets that do not set their own color. It is registered as part of the standard plugins, so `Chart.register(...registerables)` and `chart.js/auto` both include it. Set `plugins.colors.enabled: false` to turn it off, which is useful when you want to make every color explicit in a design system.

```ts
options: {
  plugins: {
    colors: { enabled: false },
  },
}
```

## 49: What does Chart.defaults hold, and how is it different from Chart.overrides?

`Chart.defaults` is the global object of default options for the library, including fonts, colors, animation and default options for each chart type under `Chart.defaults.datasets`. `Chart.overrides` is a set of per-type defaults that Chart.js merges into `Chart.defaults` when a chart of that type is created. In practice you change `Chart.defaults` for global styles and use `Chart.overrides` when you need a default that applies only to one chart type, such as bars.

```ts
Chart.defaults.datasets.bar.borderRadius = 4;
```

## 50: What happens when the canvas has zero width or height?

A canvas in a hidden tab, a `display: none` element or a collapsed container has no drawing area, so Chart.js cannot lay out or draw the chart. The chart may look blank or wrong until the element becomes visible. Call `chart.resize()` after the container is shown, or let responsive mode handle it, which observes size changes and redraws automatically.

```ts
function showPanel(chart: Chart) {
  panel.hidden = false;
  chart.resize();
}
```

# Moderate Questions (51-100)

## 51: How do you import only what a bar chart needs?

Import the controller, the element and the scales by name, then register them once. A bar chart needs `BarController`, `BarElement`, `CategoryScale` and `LinearScale`, plus `Tooltip` and `Legend` if you want them. Chart.js is published as ES modules, so a bundler can leave out the controllers you never import.

```ts
import {
  Chart,
  BarController,
  BarElement,
  CategoryScale,
  LinearScale,
  Tooltip,
  Legend,
} from "chart.js";

Chart.register(
  BarController,
  BarElement,
  CategoryScale,
  LinearScale,
  Tooltip,
  Legend,
);
```

## 52: How do you build a stacked bar chart?

Set `stacked: true` on both the x and y scales. Each dataset is then drawn on top of the previous one, and the y-axis shows the total. Stacking happens across datasets of the same chart type on the same axis, so you do not need a special chart type.

```ts
new Chart(canvas, {
  type: "bar",
  data: {
    labels: ["Q1", "Q2", "Q3"],
    datasets: [
      { label: "Web", data: [40, 52, 61] },
      { label: "App", data: [25, 31, 29] },
    ],
  },
  options: {
    scales: {
      x: { stacked: true },
      y: { stacked: true },
    },
  },
});
```

## 53: How do you build a stacked area chart?

Combine a line chart with `stacked: true` on the y-axis and `fill` on each dataset. Chart.js fills each series to the one below it when you set `fill` to `'-1'`, which means the previous dataset. Set `tension` for smoother edges and keep the same unit on every series, because stacking adds values together.

```ts
datasets: [
  { label: 'Search', data: [30, 34, 40], fill: 'origin', backgroundColor: '#93c5fd' },
  { label: 'Social', data: [20, 22, 18], fill: '-1', backgroundColor: '#60a5fa' },
],
options: {
  scales: { y: { stacked: true } },
},
```

## 54: How do you draw bars and a line on the same chart?

Use one top-level chart type, then set `type` on individual datasets. The bars and the line share the same axes unless you assign them to different axis IDs. Both controllers must be registered, which is the usual reason a mixed chart fails to render.

```ts
import {
  Chart,
  BarController,
  BarElement,
  LineController,
  LineElement,
  PointElement,
  CategoryScale,
  LinearScale,
} from "chart.js";

Chart.register(
  BarController,
  BarElement,
  LineController,
  LineElement,
  PointElement,
  CategoryScale,
  LinearScale,
);

new Chart(canvas, {
  type: "bar",
  data: {
    labels: ["Jan", "Feb", "Mar"],
    datasets: [
      { label: "Orders", data: [120, 140, 115] },
      {
        type: "line",
        label: "Target",
        data: [130, 130, 130],
        borderColor: "#dc2626",
      },
    ],
  },
});
```

## 55: How do you add a secondary y-axis?

Declare a second scale with its own ID and set `position: 'right'`. Point the dataset at that scale with `yAxisID`. Turn off grid lines on the second scale with `drawOnChartArea: false` so the two sets of lines do not overlap.

```ts
options: {
  scales: {
    y: { type: 'linear', position: 'left', title: { display: true, text: 'Revenue' } },
    y1: {
      type: 'linear',
      position: 'right',
      grid: { drawOnChartArea: false },
      title: { display: true, text: 'Conversion %' },
    },
  },
},
datasets: [
  { label: 'Revenue', data: [900, 1100, 1040] },
  { label: 'Conversion', data: [2.1, 2.6, 2.4], yAxisID: 'y1' },
];
```

## 56: How do you configure a time scale and why does it need an adapter?

A time scale parses dates and picks readable tick intervals, but the core library does not include a date library. You install a date adapter, such as `chartjs-adapter-date-fns` or `chartjs-adapter-luxon`, and import it before creating the chart. Without an adapter, a time scale throws an error about a missing date adapter. Register `TimeScale` with the other parts.

```ts
import "chartjs-adapter-date-fns";
import {
  Chart,
  LineController,
  LineElement,
  PointElement,
  TimeScale,
  Tooltip,
} from "chart.js";

Chart.register(LineController, LineElement, PointElement, TimeScale, Tooltip);

new Chart(canvas, {
  type: "line",
  data: {
    datasets: [
      {
        label: "Requests",
        data: [
          { x: "2026-12-01T00:00:00Z", y: 120 },
          { x: "2026-12-02T00:00:00Z", y: 150 },
        ],
      },
    ],
  },
  options: {
    scales: { x: { type: "time", time: { unit: "day" } } },
  },
});
```

## 57: How do you map custom keys with the parsing option?

Set `parsing` with `xAxisKey` and `yAxisKey` when your data objects use names other than `x` and `y`. Chart.js reads the named keys during parsing and uses them as the axis values. This avoids copying your API response into a new shape before the chart is built.

```ts
const apiRows = [
  { day: "2026-12-01", visits: 310 },
  { day: "2026-12-02", visits: 290 },
];

new Chart(canvas, {
  type: "line",
  data: {
    datasets: [{ label: "Visits", data: apiRows }],
  },
  options: {
    parsing: { xAxisKey: "day", yAxisKey: "visits" },
    scales: { x: { type: "time" } },
  },
});
```

## 58: What does parsing: false require?

Setting `parsing: false` tells Chart.js to skip its parsing step, so each data item must already be in the format the chart type and scale expect internally. For a line chart on a linear axis that means `{ x, y }` numbers, and for a time scale it means timestamps in milliseconds. Data must also be sorted by x for line charts to draw correctly. Use it on large, pre-processed datasets where parsing time shows up in profiling.

## 59: How do you configure a logarithmic scale?

Set the axis `type` to `'logarithmic'` and register `LogarithmicScale`. Logarithmic axes cannot show zero or negative values, because a log of zero is undefined, so the data must be positive. Use this for values that span several orders of magnitude, such as response times or population counts.

```ts
import { Chart, LogarithmicScale } from "chart.js";

Chart.register(LogarithmicScale);

new Chart(canvas, {
  type: "line",
  data: { labels: ["A", "B", "C"], datasets: [{ data: [1, 40, 900] }] },
  options: {
    scales: {
      y: { type: "logarithmic", min: 1 },
    },
  },
});
```

## 60: How do you control the number of ticks on an axis?

Use `ticks.maxTicksLimit` to cap how many ticks Chart.js draws, and `ticks.autoSkip` to let it drop labels that would overlap. On a linear axis, `ticks.stepSize` sets a fixed distance between ticks. Set `autoSkip: false` only when every label must show, and then rotate the labels or widen the chart so they do not overlap.

```ts
options: {
  scales: {
    x: { ticks: { maxRotation: 0, autoSkip: true, maxTicksLimit: 8 } },
    y: { ticks: { stepSize: 25 } },
  },
}
```

## 61: How do you style grid lines differently for each axis or for the zero line?

Grid options accept a function as well as a value. The function receives a context object with the tick, so you can return a different color for the zero line. This is a scriptable option, and Chart.js calls it during drawing.

```ts
options: {
  scales: {
    y: {
      grid: {
        color: (ctx) => (ctx.tick.value === 0 ? '#111827' : 'rgba(0, 0, 0, 0.08)'),
      },
    },
  },
}
```

## 62: How do you handle clicks and hover events?

Use the `onClick` and `onHover` options. Chart.js passes the native event, the array of elements under the pointer and the chart instance. Each element includes `datasetIndex` and `index`, which tell you which point the user touched. Keep these handlers light, because they run on every pointer move for `onHover`.

```ts
options: {
  onClick: (_event, elements, chart) => {
    if (elements.length === 0) return;
    const { datasetIndex, index } = elements[0];
    const label = chart.data.labels?.[index];
    console.log('Clicked', datasetIndex, label);
  },
}
```

## 63: How do you find the elements at a pointer position yourself?

Call `chart.getElementsAtEventForMode(event, mode, options, useFinalPosition)`. It applies the same hit-testing Chart.js uses internally, with the mode you pass. This helps when you want a click on the chart to select a point in a separate table, or when you need the nearest element under a custom key.

```ts
canvas.addEventListener("click", (event) => {
  const hits = chart.getElementsAtEventForMode(
    event,
    "nearest",
    { intersect: true },
    true,
  );
  if (hits.length > 0) {
    console.log(hits[0].datasetIndex, hits[0].index);
  }
});
```

## 64: What do the interaction modes do?

The `interaction` option decides which points count as hovered. `'index'` picks every dataset at the same x index, which suits a shared tooltip. `'nearest'` picks the closest element, and `'point'` requires the pointer to touch an element. `'dataset'` picks elements from the nearest dataset, and `'x'` and `'y'` match elements along one axis. Combine the mode with `intersect` to control whether the pointer must be inside the element.

```ts
options: {
  interaction: { mode: 'index', intersect: false },
}
```

## 65: How do you build an external tooltip?

Set `plugins.tooltip.external` to a function. Chart.js calls it with a context object that holds the chart and a `tooltip` model with `opacity`, `caretX`, `caretY` and `dataPoints`. Your function positions a DOM element and fills it in. Set `enabled: false` on the built-in tooltip so the two do not both show.

```ts
function renderTooltip({ chart, tooltip }: { chart: Chart; tooltip: any }) {
  const el = document.getElementById('tooltip-box')!;
  el.style.opacity = tooltip.opacity ? '1' : '0';
  el.style.left = `${chart.canvas.offsetLeft + tooltip.caretX}px`;
  el.style.top = `${chart.canvas.offsetTop + tooltip.caretY}px`;
  el.textContent = tooltip.dataPoints?.map((p: any) => `${p.dataset.label}: ${p.formattedValue}`).join('\n') ?? '';
}

options: {
  plugins: {
    tooltip: { enabled: false, external: renderTooltip },
  },
}
```

## 66: How do you keep HTML tooltips and labels safe?

Chart.js draws the default tooltips on the canvas, so labels there are plain text and cannot run script. An external tooltip or a custom legend that uses `innerHTML` can run any markup in a label, and labels often come from user data or an API. Set `textContent`, build elements with `createElement`, or pass HTML through a sanitizer such as DOMPurify before you assign it.

```ts
function setTooltipText(el: HTMLElement, lines: string[]) {
  el.replaceChildren(
    ...lines.map((line) => {
      const row = document.createElement("div");
      row.textContent = line;
      return row;
    }),
  );
}
```

## 67: How do you write a custom plugin?

A plugin is an object with an `id` and hook functions. Each hook receives the chart, the hook arguments and the plugin's options. Register the plugin with `Chart.register`, or pass it in the `plugins` array of a chart. The example draws a watermark after the chart has drawn its datasets.

```ts
import { Chart, ChartType, Plugin } from "chart.js";

declare module "chart.js" {
  interface PluginOptionsByType<TType extends ChartType> {
    watermark?: { text?: string };
  }
}

const watermark: Plugin = {
  id: "watermark",
  afterDraw(chart, _args, options: { text?: string }) {
    const { ctx, chartArea } = chart;
    ctx.save();
    ctx.globalAlpha = 0.15;
    ctx.font = "24px sans-serif";
    ctx.fillText(options.text ?? "", chartArea.left + 8, chartArea.bottom - 8);
    ctx.restore();
  },
};

Chart.register(watermark);

new Chart(canvas, {
  type: "bar",
  data: { labels: ["A"], datasets: [{ data: [1] }] },
  options: {
    plugins: { watermark: { text: "Draft" } },
  },
});
```

## 68: How do you put text in the center of a doughnut chart?

Draw in an `afterDraw` plugin hook and use the chart area to find the center. The chart area is in canvas pixels, so the center is the left plus half the width and the top plus half the height. Restore the context state afterward so later drawing is not affected.

```ts
import { Chart, Plugin } from "chart.js";

const centerText: Plugin = {
  id: "centerText",
  afterDraw(chart, _args, options: { text: string }) {
    const { ctx, chartArea } = chart;
    const x = (chartArea.left + chartArea.right) / 2;
    const y = (chartArea.top + chartArea.bottom) / 2;
    ctx.save();
    ctx.font = "bold 20px sans-serif";
    ctx.textAlign = "center";
    ctx.textBaseline = "middle";
    ctx.fillStyle = "#111827";
    ctx.fillText(options.text, x, y);
    ctx.restore();
  },
};

Chart.register(centerText);
```

## 69: How do you change what a legend click does?

Override `plugins.legend.onClick`. The default handler toggles the clicked dataset's visibility. Your function receives the event, the legend item and the legend object, so you can hide every other series, isolate one, or call the default behavior when you still need it. Call `chart.update()` after you change visibility yourself.

```ts
options: {
  plugins: {
    legend: {
      onClick(_event, legendItem, legend) {
        const chart = legend.chart;
        const index = legendItem.datasetIndex!;
        const onlyVisible = chart.getVisibleDatasetCount() === 1 && chart.isDatasetVisible(index);
        chart.data.datasets.forEach((_, i) => chart.setDatasetVisibility(i, onlyVisible || i === index));
        chart.update();
      },
    },
  },
}
```

## 70: How do you customize legend labels?

Use `plugins.legend.labels.generateLabels` to return the label objects the legend draws. Each item includes `text`, `fillStyle`, `strokeStyle`, `hidden` and `datasetIndex`. Use it for pie charts, where the legend should show each slice, or to show a value next to each series name.

```ts
options: {
  plugins: {
    legend: {
      labels: {
        generateLabels(chart) {
          const dataset = chart.data.datasets[0];
          return (chart.data.labels as string[]).map((label, i) => ({
            text: `${label}: ${dataset.data[i]}`,
            fillStyle: (dataset.backgroundColor as string[])[i],
            hidden: false,
            index: i,
          }));
        },
      },
    },
  },
}
```

## 71: How do you hide or show a dataset from code?

Call `chart.setDatasetVisibility(index, visible)`, or the `chart.hide(datasetIndex)` and `chart.show(datasetIndex)` methods, then call `chart.update()`. Use `chart.isDatasetVisible(index)` to read the current state. Changing visibility this way does not change the dataset's `hidden` property in your config, so if you rebuild the chart from config the default state returns.

```ts
chart.setDatasetVisibility(1, false);
chart.update();

const isShown = chart.isDatasetVisible(1);
```

## 72: What do the update modes do?

`chart.update(mode)` takes an optional mode string. `'none'` and `'reset'` are direct updates that skip the animation, and `'reset'` also sets elements to their starting values. `'active'` applies the hover and active styles. `'resize'` is used when the chart is resized, `'attach'` when it is first attached to the page, and `'show'` and `'hide'` when a dataset's visibility changes through the legend or `setDatasetVisibility`. For frequent live updates, pass `'none'` so each sample is drawn at once instead of starting a new transition.

```ts
chart.data.datasets[0].data.push(Math.random() * 100);
chart.data.labels?.push(new Date().toLocaleTimeString());
chart.update("none");
```

## 73: What is the difference between animations and transitions?

`animations` configures the animation for the chart's properties, such as `x`, `y` and `numbers`. You can turn off one property while keeping the rest, for example `animations: { y: { duration: 0 } }`. `transitions` configures the change when a mode is applied, such as `transitions: { active: { animation: { duration: 0 } } }` to remove the hover animation. Use `animations` for normal updates and `transitions` for hover or active changes.

```ts
options: {
  animations: {
    numbers: { duration: 400 },
    y: { easing: 'easeOutBounce' },
  },
  transitions: {
    active: { animation: { duration: 0 } },
  },
}
```

## 74: How do you make a chart resize correctly inside a flexible layout?

Responsive mode watches the container with a resize observer and redraws after `resizeDelay` milliseconds, which is 0 by default. Set `resizeDelay` to a larger value to avoid redraws while the user drags a window edge. Use `onResize` to run code after each resize, such as updating a label that depends on the chart width.

```ts
new Chart(canvas, {
  type: "line",
  data,
  options: {
    responsive: true,
    maintainAspectRatio: false,
    resizeDelay: 100,
    onResize(chart, size) {
      console.log("Chart is now", size.width, "x", size.height);
    },
  },
});
```

## 75: Why does a chart look blurry, and how do you fix it?

Chart.js sizes the drawing buffer using `devicePixelRatio`. On a screen with a ratio of 2, a canvas that is not sized for that ratio is scaled up by the browser and looks soft. Responsive mode handles this by default. Set `devicePixelRatio` explicitly only when you need a fixed export size, such as a PDF at a known resolution.

```ts
options: {
  devicePixelRatio: 2,
}
```

## 76: How do you color bars or points based on their value?

Pass a function instead of a color. Chart.js calls scriptable options once per element with a context object, so you can read `ctx.raw` (the original value) or `ctx.parsed` and return a color. This keeps the color logic next to the data without building a color array by hand.

```ts
datasets: [
  {
    label: "Latency (ms)",
    data: [120, 340, 95, 510],
    backgroundColor: (ctx) =>
      (ctx.raw as number) > 300 ? "#dc2626" : "#2563eb",
  },
];
```

## 77: How do you style one segment of a line differently?

Use the `segment` option on a line dataset. Each callback receives a context for one segment, with `p0` and `p1` for its start and end points, so you can change the color or dash pattern of only the parts that match a rule. This is useful for highlighting a range where a value crossed a threshold.

```ts
datasets: [
  {
    label: "Temp",
    data: [18, 21, 27, 33, 25],
    segment: {
      borderColor: (ctx) => (ctx.p1.parsed.y > 30 ? "#dc2626" : "#2563eb"),
      borderDash: (ctx) =>
        ctx.p0.parsed.y > ctx.p1.parsed.y ? [6, 4] : undefined,
    },
  },
];
```

## 78: How do you create a gradient fill that matches the chart size?

Create the gradient from the `chartArea` inside a scriptable background color. The chart area is only known after layout, so the function must handle the first call, when `chartArea` is undefined, by returning a plain color. Build the gradient on each call, because a resize changes the area's coordinates.

```ts
backgroundColor: (ctx) => {
  const { chart } = ctx;
  const { ctx: canvasCtx, chartArea } = chart;
  if (!chartArea) return 'rgba(37, 99, 235, 0.2)';
  const gradient = canvasCtx.createLinearGradient(0, chartArea.top, 0, chartArea.bottom);
  gradient.addColorStop(0, 'rgba(37, 99, 235, 0.5)');
  gradient.addColorStop(1, 'rgba(37, 99, 235, 0)');
  return gradient;
},
```

## 79: How do you fill the area between two lines?

Set `fill` on one dataset to the index of the other dataset, or use a complex target with `target` and `above` or `below` colors. The Filler plugin draws the area between the two series and uses the colors you pass. Both series must share the same x values or the fill will not match the lines.

```ts
datasets: [
  { label: "Min", data: [4, 5, 3, 6], borderColor: "#94a3b8", pointRadius: 0 },
  {
    label: "Max",
    data: [9, 10, 8, 12],
    borderColor: "#64748b",
    pointRadius: 0,
    fill: 0,
    backgroundColor: "rgba(100, 116, 139, 0.2)",
  },
];
```

## 80: How do you reduce a large line series with LTTB decimation?

Enable the Decimation plugin, register it, and set `algorithm: 'lttb'` with a `samples` count. Largest-Triangle-Three-Buckets keeps the shape of the line by choosing the points that form the largest triangles in each bucket. The data must be sorted by x, and the plugin only reduces what is drawn, so the original data array stays the same.

```ts
import {
  Chart,
  Decimation,
  LineController,
  LineElement,
  PointElement,
  LinearScale,
} from "chart.js";

Chart.register(
  Decimation,
  LineController,
  LineElement,
  PointElement,
  LinearScale,
);

const sortedPoints = Array.from({ length: 100000 }, (_, i) => ({
  x: i,
  y: Math.sin(i / 500),
}));

new Chart(canvas, {
  type: "line",
  data: { datasets: [{ label: "Signal", data: sortedPoints }] },
  options: {
    parsing: false,
    scales: { x: { type: "linear" } },
    plugins: {
      decimation: { enabled: true, algorithm: "lttb", samples: 500 },
    },
  },
});
```

## 81: When do you choose min-max decimation instead of LTTB?

`algorithm: 'min-max'` keeps the lowest and highest value in each bucket, so spikes and dips are never removed. It is the better choice for monitoring data, where an outlier matters more than the overall curve. LTTB gives a smoother approximation with a fixed number of samples, which suits trend views. Pick min-max when losing a peak would hide a real problem.

```ts
options: {
  plugins: {
    decimation: { enabled: true, algorithm: 'min-max' },
  },
}
```

## 82: How do you keep a chart fast with tens of thousands of points?

Combine several settings. Turn off the animation, hide point markers, set `parsing: false` on pre-sorted data, and enable decimation. Avoid per-point scriptable styles, because Chart.js calls them for every element. Profile first, since the cost often moves between parsing, layout and drawing, and the right fix depends on which one dominates.

```ts
datasets: [
  {
    label: 'Sensor',
    data: sensorReadings,
    pointRadius: 0,
    borderWidth: 1,
    normalized: true,
  },
];
options: {
  animation: false,
  parsing: false,
  plugins: { decimation: { enabled: true, algorithm: 'min-max' } },
}
```

## 83: What does normalized: true change, and when is it unsafe?

`normalized: true` tells Chart.js that the data is already sorted by x, with unique and consistent indices across datasets. With that promise, Chart.js skips checks that would otherwise sort or scan the data. If the promise is false, the lines can draw in the wrong order or show wrong gaps, and the chart gives no error. Set it only when you control the data pipeline.

## 84: How do you format tooltip labels, for example as currency?

Use the `plugins.tooltip.callbacks.label` callback. It receives a tooltip item with `dataset`, `parsed`, `formattedValue` and `dataIndex`. Return a string, and keep the dataset label if you still want it in front of the value. Format with `Intl.NumberFormat` so the output follows the reader's locale.

```ts
const money = new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' });

options: {
  plugins: {
    tooltip: {
      callbacks: {
        label: (item) => `${item.dataset.label}: ${money.format(item.parsed.y ?? 0)}`,
      },
    },
  },
}
```

## 85: How do you add a title, footer or extra lines to a tooltip?

Use the `title`, `beforeBody`, `afterBody` and `footer` callbacks. Each returns a string or an array of strings, and each string is drawn on its own line. The `title` callback receives the items under the pointer, so it works well for showing a date that spans several datasets.

```ts
options: {
  plugins: {
    tooltip: {
      callbacks: {
        title: (items) => `Week of ${items[0].label}`,
        footer: () => 'Values are provisional',
      },
    },
  },
}
```

## 86: How do you control which tooltip items appear and in what order?

Use the `filter` and `itemSort` options on the tooltip. `filter` receives each item and returns `true` to keep it, which is useful to hide a helper dataset such as a target line. `itemSort` receives two items and returns a comparison value, so you can sort by value instead of dataset order.

```ts
options: {
  plugins: {
    tooltip: {
      filter: (item) => item.dataset.label !== 'Helper',
      itemSort: (a, b) => (b.parsed.y ?? 0) - (a.parsed.y ?? 0),
    },
  },
}
```

## 87: How do you show a percentage of the total in a pie chart tooltip?

Sum the dataset's values inside the label callback, then divide the current value by the total. Compute the sum from the dataset rather than hard coding it, because the total changes when data changes or when a slice is hidden. Round the percentage to a fixed number of digits so the tooltip does not jump between widths.

```ts
options: {
  plugins: {
    tooltip: {
      callbacks: {
        label: (item) => {
          const values = item.dataset.data as number[];
          const total = values.reduce((sum, v) => sum + v, 0);
          const value = item.parsed as number;
          const pct = total === 0 ? 0 : (value / total) * 100;
          return `${item.label}: ${value} (${pct.toFixed(1)}%)`;
        },
      },
    },
  },
}
```

## 88: How do you theme a chart for dark mode and react to theme changes?

Read the colors from CSS variables or a theme object, then set them on `Chart.defaults` and on the chart's scales, and call `chart.update()` when the theme changes. Chart.js does not watch the page theme, so a dark-mode switch does not recolor existing charts on its own. Set grid, tick and text colors explicitly, because the defaults are tuned for a light background.

```ts
function applyTheme(chart: Chart, dark: boolean) {
  const text = dark ? "#e5e7eb" : "#374151";
  const grid = dark ? "rgba(255, 255, 255, 0.12)" : "rgba(0, 0, 0, 0.08)";
  chart.options.color = text;
  for (const scale of Object.values(chart.options.scales ?? {})) {
    if (scale) {
      scale.grid = { ...scale.grid, color: grid };
      scale.ticks = { ...scale.ticks, color: text };
    }
  }
  chart.update();
}
```

## 89: How do you use patterns instead of color alone?

Create a pattern with `ctx.createPattern` from a small offscreen canvas and use it as `backgroundColor`. Patterns help readers tell series apart when color is not enough, such as in grayscale print or for people with color vision deficiency. Pair patterns with a legend that shows the same pattern, so the key matches the drawing.

```ts
function stripePattern(color: string): CanvasPattern | null {
  const tile = document.createElement("canvas");
  tile.width = 8;
  tile.height = 8;
  const t = tile.getContext("2d");
  if (!t) return null;
  t.strokeStyle = color;
  t.lineWidth = 2;
  t.beginPath();
  t.moveTo(0, 8);
  t.lineTo(8, 0);
  t.stroke();
  return t.createPattern(tile, "repeat");
}

datasets: [
  {
    label: "Planned",
    data: [3, 5, 4],
    backgroundColor: stripePattern("#1f2937") ?? "#9ca3af",
  },
];
```

## 90: How do you show values on top of bars without a third-party plugin?

Write a small plugin that loops over the datasets after they draw, reads each element's position from the chart's metadata and draws the value above the bar. Use `chart.getDatasetMeta(i)` to get the elements. This adds a few lines of code and avoids an extra dependency, but you must handle hidden datasets and negative values yourself.

```ts
import { Chart, Plugin } from "chart.js";

const valueLabels: Plugin = {
  id: "valueLabels",
  afterDatasetsDraw(chart) {
    const { ctx } = chart;
    chart.data.datasets.forEach((dataset, i) => {
      if (!chart.isDatasetVisible(i)) return;
      chart.getDatasetMeta(i).data.forEach((bar: any, index: number) => {
        const value = dataset.data[index];
        ctx.save();
        ctx.textAlign = "center";
        ctx.fillStyle = "#111827";
        ctx.fillText(String(value), bar.x, bar.y - 6);
        ctx.restore();
      });
    });
  },
};

Chart.register(valueLabels);
```

## 91: How do you draw a horizontal threshold line?

Add a plugin that calls `scales.y.getPixelForValue(threshold)` to convert the value to a canvas position, then draws a line across the chart area. This keeps the line aligned when the axis range changes or the chart resizes. The same approach works for vertical markers with the x scale.

```ts
import { Chart, ChartType, Plugin } from "chart.js";

declare module "chart.js" {
  interface PluginOptionsByType<TType extends ChartType> {
    thresholdLine?: { value: number; color: string };
  }
}

const thresholdLine: Plugin = {
  id: "thresholdLine",
  afterDatasetsDraw(chart, _args, options: { value: number; color: string }) {
    const { ctx, chartArea, scales } = chart;
    const y = scales.y.getPixelForValue(options.value);
    ctx.save();
    ctx.strokeStyle = options.color;
    ctx.setLineDash([6, 4]);
    ctx.beginPath();
    ctx.moveTo(chartArea.left, y);
    ctx.lineTo(chartArea.right, y);
    ctx.stroke();
    ctx.restore();
  },
};

Chart.register(thresholdLine);

new Chart(canvas, {
  type: "line",
  data: { labels: ["A", "B"], datasets: [{ data: [70, 90] }] },
  options: {
    plugins: { thresholdLine: { value: 80, color: "#dc2626" } },
  },
});
```

## 92: How do you implement zoom and pan?

Chart.js has no built-in zoom. A simple approach is to change the `min` and `max` of the x scale on wheel or drag events, then call `chart.update('none')`. Read the current range from `chart.scales.x.min` and `max`, and clamp it to the data bounds. Third-party zoom plugins add gestures, but the scale range is what they change underneath.

```ts
canvas.addEventListener(
  "wheel",
  (event) => {
    event.preventDefault();
    const x = chart.scales.x;
    const span = (x.max - x.min) * (event.deltaY > 0 ? 1.1 : 0.9);
    const center = (x.max + x.min) / 2;
    chart.options.scales!.x = {
      ...chart.options.scales!.x,
      min: center - span / 2,
      max: center + span / 2,
    };
    chart.update("none");
  },
  { passive: false },
);
```

## 93: How do you show streaming data without the chart growing forever?

Keep a fixed window. When a new point arrives, push it, remove the oldest point from the front, then call `chart.update('none')`. The array length stays constant, so memory and draw time stay flat. For time series, use a time scale with a sliding `min` so the axis moves with the data.

```ts
const WINDOW = 120;

function pushSample(chart: Chart, value: number) {
  const data = chart.data.datasets[0].data as number[];
  const labels = chart.data.labels as string[];
  data.push(value);
  labels.push(new Date().toLocaleTimeString());
  if (data.length > WINDOW) {
    data.shift();
    labels.shift();
  }
  chart.update("none");
}
```

## 94: How do you make a chart accessible to screen readers?

A canvas has no built-in semantics, so give it a role and a text alternative. Set `role="img"` with an `aria-label` that states the key finding, and put a summary or a real table next to the canvas. Chart.js does not expose the points as focusable elements, so the table is the reliable way for every reader to reach the values.

```html
<figure>
  <canvas
    id="revenue"
    role="img"
    aria-label="Revenue rose from 120 to 340 thousand dollars between January and June"
  ></canvas>
  <details>
    <summary>Show data table</summary>
    <table>
      <caption>
        Monthly revenue
      </caption>
      <tr>
        <th>Month</th>
        <th>Revenue</th>
      </tr>
      <tr>
        <td>Jan</td>
        <td>120</td>
      </tr>
    </table>
  </details>
</figure>
```

## 95: How do you choose colors that stay readable?

Use a palette with enough lightness difference between series, and check the contrast of text and grid lines against the chart background. Tools such as a color-blind simulator help confirm that adjacent series stay distinct. Pair color with shape (`pointStyle`), dash patterns or direct labels so the meaning does not depend on color alone.

## 96: Can you export a chart as vector PDF or SVG?

Not with Chart.js itself. The library draws to a canvas, so the output is a bitmap. For a PDF, export the image with `toBase64Image` and embed it at the resolution you need, or redraw the chart in an SVG library when vector output is a hard requirement. If you need both interactive and vector output, choose a library that renders SVG.

## 97: How do you print a chart at the right size?

Listen for the `beforeprint` and `afterprint` events. In the first, set the container to the print width and call `chart.resize()`. In the second, restore the screen size and resize again. Turn animation off for the print pass, so the page is not waiting on a transition when the print dialog captures it.

```ts
window.addEventListener("beforeprint", () => {
  chart.options.animation = false;
  chart.resize(700, 350);
});

window.addEventListener("afterprint", () => {
  chart.options.animation = undefined;
  chart.resize();
});
```

## 98: How do you write multi-line axis labels?

Make a label an array of strings. Chart.js draws each item on its own line, which is useful for long category names. Keep each line short, and wrap your labels before you build the chart when the names come from a database.

```ts
const labels = [
  ["Customer", "support"],
  ["Product", "feedback"],
  ["Sales", "calls"],
];

new Chart(canvas, {
  type: "bar",
  data: { labels, datasets: [{ label: "Tickets", data: [12, 9, 14] }] },
});
```

## 99: How do you write tests for a chart in jsdom?

jsdom does not implement canvas rendering, so `getContext` returns `null` or throws. Stub `HTMLCanvasElement.prototype.getContext` in the test setup, or use a native canvas package, and then assert on the chart configuration and the instance rather than on pixels. Test the data transforms and the callbacks as plain functions, because those are where bugs usually hide.

```ts
import { describe, it, expect, vi } from "vitest";

vi.stubGlobal(
  "ResizeObserver",
  class {
    observe() {}
    unobserve() {}
    disconnect() {}
  },
);
HTMLCanvasElement.prototype.getContext = vi.fn(() => null) as any;

describe("sales chart config", () => {
  it("uses one dataset per region", () => {
    const config = buildSalesConfig([{ region: "EU", total: 3 }]);
    expect(config.data.datasets).toHaveLength(1);
  });
});
```

## 100: How do you catch rendering regressions in CI?

jsdom cannot show what Chart.js draws, so use a real browser for that part. Run a Playwright or similar end-to-end test that opens a page with the chart, waits for the first draw, and compares a screenshot with a stored baseline. Turn off animation through the chart options in test mode, so the screenshot is taken at the final state, and fix the canvas size so the baseline does not change between machines.

```ts
import { test, expect } from "@playwright/test";

test("revenue chart matches baseline", async ({ page }) => {
  await page.goto("/dashboard?chartAnimation=off");
  await page.waitForFunction(() =>
    Boolean((window as any).Chart?.getChart("revenue")),
  );
  await expect(page.locator("#revenue")).toHaveScreenshot("revenue.png", {
    maxDiffPixelRatio: 0.01,
  });
});
```

# Advanced Questions (101-150)

## 101: How is Chart.js structured internally?

A `Chart` instance owns a config, a platform adapter for the canvas and the device pixel ratio, a set of scales, a list of dataset controllers and a plugin service. On each update it parses the data, builds or updates the scales, lays out boxes such as the legend and titles, runs each controller to update its elements, and then draws the chart area. Plugin hooks run at fixed points in that pipeline, so the order of work is predictable once you know the hook list.

## 102: What is the difference between a dataset controller and an element?

A `DatasetController` (such as `LineController`) owns one dataset. It parses the raw values, creates and updates one element per data point, and decides which scale each value maps to. An element (such as `LineElement` or `PointElement`) is a drawable object with geometry and style, and it knows how to draw itself, but it does not know about the dataset. Keeping that split is why you can swap a dataset's type without changing the element code.

## 103: What is the lifecycle of a scale?

Each scale runs `beforeDataLimits` and `determineDataLimits`, which read the parsed values to find the minimum and maximum. It then runs `beforeBuildTicks` and `buildTicks` to produce tick values, and `afterBuildTicks` to adjust them. `fit` measures the labels and sets the scale's size, and `getPixelForValue` maps values to canvas positions at draw time. A custom scale implements the same steps, so most of the work is in the data limits and tick generation.

## 104: How does the registry resolve controllers, elements and scales?

The registry keeps typed maps from an `id` to each class, such as the `'line'` controller or the `'linear'` scale. `Chart.register` adds classes to those maps and also registers plugins by their `id`. When a config asks for `type: 'line'`, Chart.js looks up the controller in the registry and fails with a clear error if it is missing. Because the registry is global, registering a class once affects every chart in the page.

## 105: In what order do plugin hooks run?

The important order is `beforeInit`, `afterInit`, then on each update `beforeUpdate`, `beforeDatasetsUpdate`, `beforeDatasetUpdate` and `afterDatasetUpdate` for each dataset, then `beforeLayout` and `afterLayout`. Drawing runs `beforeDraw`, then `beforeDatasetsDraw` and `beforeDatasetDraw` for each dataset, then the matching `after` hooks, and `afterDraw`. Events fire `beforeEvent` and `afterEvent`, and the tooltip has its own `beforeTooltipDraw` and `afterTooltipDraw`. Put state changes in `beforeUpdate` and drawing in the `draw` hooks, so you do not draw with stale layout.

## 106: How does the animator run transitions?

Chart.js runs one shared animator for all charts. It schedules a `requestAnimationFrame` loop while at least one animation is active, and it stops the loop when none remain. Each changed property becomes an animation with a start value, an end value, a duration and an easing, and the `animations` and `transitions` options supply those settings. `chart.update('none')` skips the animation and writes the new values straight to the elements, and `chart.stop()` removes the chart from the animator so its running animations halt.

## 107: How do you write a custom dataset controller?

Extend `DatasetController`, give the class a static `id`, implement `update` to create or update one element per data point, and register the class with `Chart.register`. Its `type` then works in a chart config. The base class API, including the helpers and the metadata it expects, is internal to the library and changes between releases, so read the `DatasetController` source for the version you use before you write one. For most custom visuals, a custom element or plugin is the safer option.

## 108: When do you write a custom element?

Write a custom element when a built-in shape cannot draw what you need, such as a candle body or a range bar. Extend `Element`, implement `draw(ctx)` and the geometry checks used for hit testing, and expose its properties so animations can interpolate them. Keep the element free of data logic, because the controller is the place that computes geometry from values.

## 109: When do you write a custom scale?

Write a scale when the axis mapping is not linear, logarithmic, category or time, such as a log-scaled axis with a custom base or a sqrt scale. Extend `Scale` and implement `determineDataLimits`, `buildTicks` and `getPixelForValue`, plus the reverse mapping `getValueForPixel` for interaction. Test the scale with values at the bounds and with zero, because mapping bugs show up at the edges first.

## 110: How does parsing work internally, and why does it matter?

Before drawing, Chart.js converts each raw data item into the internal `{x, y}` form, using the `parsing` keys and the scale types. It caches those parsed values on the dataset metadata, so a second update that changes only styling does not parse again. A replaced data array triggers parsing again, and a huge array can spend most of the update time in this step. Setting `parsing: false` skips the conversion, but the data then has to match the internal format exactly.

## 111: What does the normalized path do internally?

With `normalized: true`, Chart.js takes the x values for the chart from the first visible dataset's parsed data and skips the step that sorts and de-duplicates the combined timestamps. Without the flag, it concatenates the parsed values of all visible datasets and normalizes them. The shortcut saves work on large series, but if the datasets do not share the same x values, or are not in order, the chart draws wrong output without an error, so check the data where you build it.

## 112: How does LTTB decimation pick points, and what does it trade away?

LTTB, or Largest-Triangle-Three-Buckets, splits the series into buckets and keeps the point in each bucket that forms the largest triangle with the previously kept point and the average of the next bucket. This keeps the visual shape of the curve with a fixed output count. It can remove real single-point events, because a one-sample spike does not always form a large triangle. Use it for smooth trends, not for alerts.

## 113: How does min-max decimation keep peaks?

Min-max splits the series into buckets and keeps the minimum and maximum of each bucket, in their original order. A spike always survives because it is the maximum of its bucket, so the peak stays visible. The result has about twice as many points as buckets, and it can look jagged where the signal is noisy. This is the right trade-off for monitoring, where a missing outlier is worse than a rough line.

## 114: How do you find performance bottlenecks in a chart?

Start with the browser's performance profiler and record one update. Look for time in parsing, in scriptable option callbacks, in text measurement during layout, and in drawing many elements. A chart with many elements and per-element callbacks is usually slow in callbacks, while a chart with a long data array is usually slow in parsing. Fix the largest item first, and measure again, because removing one bottleneck often reveals the next.

## 115: Should you update a chart or destroy and recreate it?

Update the existing instance when the chart type and the scale setup stay the same. Recreation costs a new canvas context, new layout and new event listeners, and it loses the transition from the old state. Recreate when the chart type changes, because the controller is chosen when the chart is built, and when a plugin set must change, because plugins are registered globally and their setup runs at creation. Always destroy the old instance before you create a new one on the same canvas.

## 116: How does hit testing work, and what does it cost?

On each pointer event, Chart.js evaluates the interaction mode against the elements of the visible datasets. Modes such as `index`, `nearest` and `x` call the elements' range checks and compare distances, so the work for each event grows with the number of elements. With tens of thousands of points, pointer moves can lag even when drawing is fast. Reduce the element count with decimation, or use a narrower mode such as `nearest` with `intersect: true` on large charts.

## 117: How does high-DPI rendering work, and what happens when the ratio changes?

Chart.js sizes the canvas buffer to the CSS size multiplied by `devicePixelRatio` and scales the context so drawing uses CSS pixels. It also listens for the window `resize` event and checks whether `devicePixelRatio` changed, and redraws the chart when it did. A ratio change that fires no window resize event, which can happen in some browser zoom or display changes, is not detected until the next resize, so call `chart.resize()` from your own handler if you see blur after such a change.

## 118: How do you build a crosshair plugin?

Use the `afterEvent` hook to store the pointer position on the chart, and draw a vertical line in `afterDraw` at that x value. Call `chart.draw()` in the event hook, not `update()`, so the chart does not restart its animations on each mouse move. Clear the stored position when the pointer leaves the canvas.

```ts
import { Chart, Plugin } from "chart.js";

const crosshair: Plugin = {
  id: "crosshair",
  afterEvent(chart, args) {
    const event = args.event;
    (chart as any)._crosshairX = event.type === "mouseout" ? null : event.x;
    chart.draw();
  },
  afterDraw(chart) {
    const x = (chart as any)._crosshairX as number | null | undefined;
    if (x == null) return;
    const { ctx, chartArea } = chart;
    ctx.save();
    ctx.strokeStyle = "rgba(0, 0, 0, 0.4)";
    ctx.beginPath();
    ctx.moveTo(x, chartArea.top);
    ctx.lineTo(x, chartArea.bottom);
    ctx.stroke();
    ctx.restore();
  },
};

Chart.register(crosshair);
```

## 119: How is zoom and pan built on top of the scales?

A zoom changes the `min` and `max` of a scale, and a pan shifts both by the same amount. The plugin must clamp the range to the data bounds, keep the zoom center under the pointer, and call `chart.update('none')` or `chart.draw()` for each step. Decimation then recomputes the visible points, so a zoomed-in view shows detail the overview hides. Third-party zoom plugins do the same work and add touch and keyboard handling.

## 120: How do you stream data without allocating on every sample?

Keep a fixed-size buffer and write into it, instead of pushing and shifting arrays of objects on every sample. Use `parsing: false` with `normalized: true` when your samples are already `{x, y}` in order. Update with `chart.update('none')` so no transitions run, and batch several samples into one update for high-frequency feeds, since each update has a fixed cost.

## 121: How do time adapters parse and format dates?

A time scale asks the adapter to parse input values into timestamps, to format tick labels and to add or subtract time units. The adapter is configured through the `adapters.date` options, such as the locale or time zone that the date library supports. Pass dates as timestamps or ISO strings with an explicit offset, so the parse does not depend on the browser's local time zone.

```ts
options: {
  scales: {
    x: {
      type: 'time',
      time: { unit: 'hour', displayFormats: { hour: 'HH:mm' } },
    },
  },
}
```

## 122: How do time zones and daylight saving changes affect a time chart?

A time axis works in timestamps, so a day that has 23 or 25 hours produces unevenly spaced ticks when you bucket by local day. Bucket data in UTC or in the reader's time zone on the server, then give the chart the buckets with explicit labels. Test around a daylight saving change, because a tick can repeat or disappear and readers see that as a data error.

## 123: How does option resolution work, and why does chart.options matter?

Chart.js builds the final options by merging global defaults, type defaults, the chart's own `options` and dataset-level options, and it resolves values per element when it draws. `chart.options` is the live options object for the chart, and it is backed by the config's options. Changing it at runtime only takes effect on the next `chart.update()`, because the resolved values are computed during update and draw. Pass a complete options object when you create the chart, and use `chart.options` for later runtime changes.

## 124: When do scriptable options run, and what do they cost?

A scriptable option is a function that Chart.js calls with a context for each element it resolves. It runs during update and again during animation frames when the resolved value depends on the animated state. A cheap function costs little, but a function that scans the dataset on each call turns a linear draw into a quadratic one. Compute the expensive part once in a variable, then let the callback only pick from it.

## 125: What is in the context object given to scriptable options?

The context includes `chart`, `type`, `dataIndex`, `datasetIndex`, `active` (true while hovered), and for elements, `raw` (the original value) and `parsed` (the internal `{x, y}`). A `tick` field appears for grid and tick options, and a `p0` and `p1` pair appears for segments. Use `raw` when you need the value as the user supplied it, and `parsed` when you need the value after scale conversion.

## 126: Where can HTML injection happen in a Chart.js setup?

The default canvas tooltips, legend, titles and axis labels draw text through the canvas API, so markup in a label is shown as plain characters. The risk comes from the places where you use HTML, such as an external tooltip, a custom legend built with `innerHTML`, or an HTML overlay for a label. Data from an API or a user can end up in any of these, so treat labels as untrusted text. Use `textContent` or a sanitizer for any markup you add yourself.

## 127: Can the chart config come from untrusted JSON?

JSON cannot carry functions, so callbacks must be written in code, which is safe. The risk is letting users choose the `type`, the plugin list or arbitrary option keys. Build the config on the server or in trusted client code, validate `type` against a short allowlist, and copy only known option keys into the config. Never pass a string to `eval` or `new Function` to build a callback.

```ts
const ALLOWED_TYPES = new Set(["line", "bar", "doughnut"] as const);

function buildConfig(input: {
  type: string;
  labels: string[];
  values: number[];
}) {
  if (!ALLOWED_TYPES.has(input.type as "line" | "bar" | "doughnut")) {
    throw new Error("Unsupported chart type");
  }
  return {
    type: input.type as "line" | "bar" | "doughnut",
    data: { labels: input.labels, datasets: [{ data: input.values }] },
  };
}
```

## 128: What are the license terms and dependencies of Chart.js?

Chart.js is released under the MIT license, so you can use it in commercial products with the license notice kept. Its only runtime dependency is `@kurkle/color`, which is used to parse and blend color strings. Date adapters, zoom plugins and data label plugins are separate packages with their own licenses, so check each one before you ship. Record the versions you use in your lockfile and review license changes when you upgrade.

## 129: How do you render Chart.js on the server with server-side rendering?

Chart.js needs a canvas and a browser-like environment to lay out and draw, so creating a chart during server rendering fails. Render the chart only on the client, for example in a mount hook or effect, and show a placeholder with the same size on the server to avoid layout shift. In frameworks with server rendering, load the chart module dynamically on the client or disable server rendering for that component.

```ts
if (typeof window !== "undefined") {
  const { Chart, registerables } = await import("chart.js");
  Chart.register(...registerables);
  new Chart(document.getElementById("kpi") as HTMLCanvasElement, config);
}
```

## 130: How do you add keyboard navigation over chart points?

Chart.js has no keyboard handling, so write it yourself. Track the current index in your own state, and on arrow keys call `chart.setActiveElements` with the new point, then `chart.tooltip?.setActiveElements` so the tooltip follows. Announce the value with a live region, because the canvas itself is not read by screen readers.

```ts
let index = 0;

canvas.addEventListener("keydown", (event) => {
  const count = chart.data.labels?.length ?? 0;
  if (event.key === "ArrowRight") index = Math.min(index + 1, count - 1);
  if (event.key === "ArrowLeft") index = Math.max(index - 1, 0);
  const points = [{ datasetIndex: 0, index }];
  chart.setActiveElements(points);
  chart.tooltip?.setActiveElements(points, { x: 0, y: 0 });
  chart.update("none");
});
```

## 131: How do you export a chart at a higher resolution than the screen?

Create a hidden canvas with a larger `devicePixelRatio`, render the same config with `animation: false`, and export it with `toBase64Image`. Set the `devicePixelRatio` option, not only the CSS size, so text stays sharp in the exported image. Destroy the export chart after reading the image, since each chart holds its own canvas.

```ts
function exportPng(config: any, width: number, height: number): string {
  const canvas = document.createElement("canvas");
  canvas.width = width;
  canvas.height = height;
  const chart = new Chart(canvas, {
    ...config,
    options: {
      ...config.options,
      responsive: false,
      animation: false,
      devicePixelRatio: 2,
    },
  });
  const url = chart.toBase64Image("image/png", 1);
  chart.destroy();
  return url;
}
```

## 132: How do you render charts on the server for emails or reports?

Chart.js can draw on any canvas-compatible context, so you can run it in Node with a native canvas implementation. Create a canvas of the target size, pass it to `new Chart`, wait for the render to finish, then export the buffer. Load fonts before drawing and set `animation: false`, since there is no frame loop to finish a transition in a headless run.

## 133: How do you keep a dashboard with many charts responsive?

Create charts lazily. Use an `IntersectionObserver` to build a chart when its card enters the viewport, and destroy charts that stay far off screen if the page is long. Share one resize handler instead of many, and use `update('none')` for live data, since each chart's animation and layout run separately.

## 134: How do you avoid memory leaks in a single-page app?

Destroy every chart before its canvas leaves the DOM, which is the step most often missed. Remove any global listeners and timers the chart code added, such as window resize handlers or intervals for streaming data. Check `Chart.instances` or `Chart.getChart` in development to confirm that the number of live charts matches the number of visible canvases.

```ts
function teardown(canvas: HTMLCanvasElement) {
  Chart.getChart(canvas)?.destroy();
  canvas.remove();
}
```

## 135: What are the side effects of global plugin and component registration?

`Chart.register` changes a global registry, so a plugin registered in one module affects every chart in the page, including charts built by other teams. Two plugins with the same `id` conflict, and the later one can replace the earlier one. In tests, call `Chart.unregister` in teardown, or keep plugin objects local to a chart's options, so one test cannot leak into another.

## 136: How do plugin defaults and options work?

A plugin can declare a `defaults` object, and Chart.js merges it under `options.plugins[id]` when the chart is built. Declaring defaults means the plugin reads the same values whether or not the user set them, which keeps the plugin code free of undefined checks. Users set the plugin's values under the same id in the chart config, so the plugin code reads one object with no extra checks.

```ts
import { Chart, Plugin } from "chart.js";

const footnote: Plugin = {
  id: "footnote",
  defaults: { text: "", color: "#6b7280" },
  afterDraw(chart, _args, options: { text: string; color: string }) {
    const { ctx, chartArea } = chart;
    ctx.save();
    ctx.fillStyle = options.color;
    ctx.fillText(options.text, chartArea.left, chart.height - 6);
    ctx.restore();
  },
};

Chart.register(footnote);
```

## 137: How do you plan an upgrade from an older Chart.js version to 4.x?

Read the official migration guide for the version gap, and pin the new version in a branch. Check the parts of your code that touch options, scale names, plugin registration and imports, since those changed with the 4.x line. Compare screenshots of the main charts before and after the upgrade, because a changed default can shift a layout without an error. Upgrade in one release at a time when the gap is large.

## 138: How do you keep Chart.js out of the critical path in a large app?

Load the chart code with a dynamic import only on the routes that show charts, and register only the parts those charts use. Measure the result with a bundle analyzer, because a single `registerables` import pulls in every controller and scale. Keep the chart library in its own chunk, so a change in your app code does not invalidate the cached chart code.

```ts
async function loadBarChart() {
  const {
    Chart,
    BarController,
    BarElement,
    CategoryScale,
    LinearScale,
    Tooltip,
  } = await import("chart.js");
  Chart.register(
    BarController,
    BarElement,
    CategoryScale,
    LinearScale,
    Tooltip,
  );
  return Chart;
}
```

## 139: When should you choose Chart.js instead of Apache ECharts, Highcharts, uPlot or D3?

Choose Chart.js for standard charts such as line, bar, pie and scatter, when you want a small API, canvas rendering and a permissive license. Choose ECharts or Highcharts when you need many chart families, rich built-in interaction, or dense maps and geo charts out of the box. Choose uPlot for very large time series where raw speed matters most, and choose D3 when the chart is a custom visual that no library covers. Test with your real data size before you decide, because the limits show up only at scale.

## 140: How do canvas and SVG rendering compare for charts?

Canvas draws pixels, so it handles many points well and the cost does not grow with each element in the DOM. SVG keeps each mark as a node, which makes styling, printing to vector formats and per-element accessibility easier, but it slows down with thousands of marks. Chart.js uses canvas, so pick it for dense data and plan a separate accessible table or summary for readers who need the values.

## 141: A dashboard with 50 charts lags on every scroll. What do you check?

Check whether each chart redraws on scroll, which happens when a resize observer or a scroll listener calls `update`. Check whether off-screen charts still run animations, and whether any chart has a per-element callback over a large dataset. Build charts lazily, use `update('none')` for data changes, and cap the point count with decimation. Measure each change in the profiler, since the fix that helps one chart may not help the page.

## 142: How do you build live threshold alerts on a chart?

Keep the threshold in state, draw it with a plugin, and change the color of the points that cross it with a scriptable option. Update the chart with `update('none')` on each sample, and debounce any alert that fires a notification, so one spike does not produce a stream of messages. Record the alert timestamp in the data so the tooltip can show when a breach happened.

## 143: How do you synchronize crosshairs or tooltips across several charts?

Listen for `afterEvent` on the source chart, find the index under the pointer with `getElementsAtEventForMode`, then call `setActiveElements` on each linked chart with the same index. Call `update('none')` or `draw()` on the linked charts. Avoid loops by ignoring events that come from a linked chart, and reset every chart when the pointer leaves the source.

## 144: A chart shows the wrong values. How do you debug it?

Check the input types first, because a string such as `'10'` is parsed differently than the number `10` on a linear axis. Check that the data is sorted when `normalized` or `parsing: false` is set, and that the `parsing` keys match your object shape. Check `indexAxis`, because a horizontal chart swaps the axes and a dataset can look reversed. Print `chart.data` and the parsed values in the console before you assume the chart is at fault.

## 145: Why does resizing cause a "ResizeObserver loop" error?

The error appears when a resize changes the size of the observed element in the same frame, so the observer runs again. Charts that size themselves to their parent with `maintainAspectRatio: true` can cause this, because the canvas height depends on the width. Fix the layout by giving the container an explicit height, set `maintainAspectRatio: false`, and use `resizeDelay` to batch resize work.

## 146: How do you handle overlapping data labels?

Chart.js does not place labels to avoid collisions, so overlaps are common on pie slices and dense scatter plots. Reduce the number of labels, show them in a tooltip instead, or write a plugin that measures each label with `ctx.measureText` and offsets the ones that collide. For pie charts, moving small slices to a legend with values is often clearer than fighting the layout.

## 147: Why do custom web fonts look wrong in a chart?

Chart.js measures text when it lays out the chart, so a font that is still loading gets measured with the fallback font, and the axes and legend keep that size. Wait for `document.fonts.ready`, or load the font with the `FontFace` API before you create the chart, and then call `chart.update()`. Set `Chart.defaults.font.family` to the same family as your page text so the two match.

```ts
await document.fonts.ready;
Chart.defaults.font.family = "Inter, system-ui, sans-serif";
chart.update();
```

## 148: A chart renders in development but is blank in production. What do you check?

Check that the production build registers the same controllers, scales and elements as development. A chart type read from a server response is invisible to the bundler, so its controller must be registered explicitly, or the build drops it. Check the canvas size in production, because a container that depends on a CSS file loaded late can give a zero height. Look for a Content Security Policy or a console error that stops the code before `new Chart` runs.

## 149: How do you keep plugin state from leaking across charts?

Store state in a `WeakMap` keyed by the chart instance, instead of in a module-level variable. Remove the entry in the plugin's `afterDestroy` hook, so the state is released when the chart is destroyed. Using the chart's `id` as the key also works, but a `WeakMap` ties the lifetime to the chart and avoids a cleanup step being missed.

```ts
import { Chart, Plugin } from "chart.js";

const hoverState = new WeakMap<Chart, { lastIndex: number | null }>();

const hoverTracker: Plugin = {
  id: "hoverTracker",
  beforeInit(chart) {
    hoverState.set(chart, { lastIndex: null });
  },
  afterDestroy(chart) {
    hoverState.delete(chart);
  },
};
```

## 150: How do you measure and reduce the bundle size of Chart.js in a real app?

Measure the gzipped size of the chart chunk with a bundler report, then compare the build with and without `registerables`. Keep only the controllers, elements, scales and plugins that each chart type uses, and avoid importing the date adapter when a category axis is enough. Check the result after each change, since the saving depends on how many parts the app leaves out.
