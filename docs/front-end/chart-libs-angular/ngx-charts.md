# ngx-charts Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 interview questions and answers about ngx-charts: 50 easy, 50 moderate and 50 advanced. The answers target `@swimlane/ngx-charts` 25.0.4, which supports Angular 21.2 and Angular 22. Component names, inputs and outputs were checked against the published type declarations of that version.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is ngx-charts?](#1-what-is-ngx-charts)
- [2: How do you install ngx-charts in an Angular project?](#2-how-do-you-install-ngx-charts-in-an-angular-project)
- [3: Which Angular versions does ngx-charts 25.x support?](#3-which-angular-versions-does-ngx-charts-25x-support)
- [4: Which peer dependencies must an app provide for ngx-charts?](#4-which-peer-dependencies-must-an-app-provide-for-ngx-charts)
- [5: How do you use ngx-charts in a standalone component?](#5-how-do-you-use-ngx-charts-in-a-standalone-component)
- [6: What data shape does a single-series chart expect?](#6-what-data-shape-does-a-single-series-chart-expect)
- [7: What data shape does a multi-series chart expect?](#7-what-data-shape-does-a-multi-series-chart-expect)
- [8: How do you render a basic vertical bar chart?](#8-how-do-you-render-a-basic-vertical-bar-chart)
- [9: What does the view input do?](#9-what-does-the-view-input-do)
- [10: What happens when you omit the view input?](#10-what-happens-when-you-omit-the-view-input)
- [11: How do you make a chart responsive?](#11-how-do-you-make-a-chart-responsive)
- [12: How do you choose a color scheme?](#12-how-do-you-choose-a-color-scheme)
- [13: What is the difference between a named scheme and a custom color mapping?](#13-what-is-the-difference-between-a-named-scheme-and-a-custom-color-mapping)
- [14: How do you show a legend and place it?](#14-how-do-you-show-a-legend-and-place-it)
- [15: How do you add titles to the axes?](#15-how-do-you-add-titles-to-the-axes)
- [16: How do you format axis tick labels?](#16-how-do-you-format-axis-tick-labels)
- [17: How do you show values on top of bars?](#17-how-do-you-show-values-on-top-of-bars)
- [18: How do you hide the grid lines?](#18-how-do-you-hide-the-grid-lines)
- [19: How do you build a line chart?](#19-how-do-you-build-a-line-chart)
- [20: How do you change how a line is drawn between points?](#20-how-do-you-change-how-a-line-is-drawn-between-points)
- [21: How do you build a pie chart?](#21-how-do-you-build-a-pie-chart)
- [22: How do you make a doughnut chart?](#22-how-do-you-make-a-doughnut-chart)
- [23: How do you show a single headline number?](#23-how-do-you-show-a-single-headline-number)
- [24: How do you build a gauge chart?](#24-how-do-you-build-a-gauge-chart)
- [25: How do you listen to chart events such as select or activate?](#25-how-do-you-listen-to-chart-events-such-as-select-or-activate)
- [26: What does the activate event carry?](#26-what-does-the-activate-event-carry)
- [27: How do you disable tooltips?](#27-how-do-you-disable-tooltips)
- [28: What is the default tooltip content?](#28-what-is-the-default-tooltip-content)
- [29: How do you highlight specific bars or slices?](#29-how-do-you-highlight-specific-bars-or-slices)
- [30: How do you turn on gradients for the bars and areas?](#30-how-do-you-turn-on-gradients-for-the-bars-and-areas)
- [31: How do you make a horizontal bar chart?](#31-how-do-you-make-a-horizontal-bar-chart)
- [32: How do you make a stacked bar chart?](#32-how-do-you-make-a-stacked-bar-chart)
- [33: What does a normalized bar chart show?](#33-what-does-a-normalized-bar-chart-show)
- [34: How do you build an area chart?](#34-how-do-you-build-an-area-chart)
- [35: How do you show a date on the x axis?](#35-how-do-you-show-a-date-on-the-x-axis)
- [36: What is the Intl API used for in ngx-charts formatting?](#36-what-is-the-intl-api-used-for-in-ngx-charts-formatting)
- [37: What does the value input show in a number card?](#37-what-does-the-value-input-show-in-a-number-card)
- [38: How do you show several number cards in a grid?](#38-how-do-you-show-several-number-cards-in-a-grid)
- [39: What is the minimum data needed for a heat map?](#39-what-is-the-minimum-data-needed-for-a-heat-map)
- [40: What does a tree map show?](#40-what-does-a-tree-map-show)
- [41: What does a bubble chart need?](#41-what-does-a-bubble-chart-need)
- [42: How do you show a Sankey diagram?](#42-how-do-you-show-a-sankey-diagram)
- [43: How do you show a legend for a pie chart with many slices?](#43-how-do-you-show-a-legend-for-a-pie-chart-with-many-slices)
- [44: What is an advanced pie chart?](#44-what-is-an-advanced-pie-chart)
- [45: How do you show the same pie in a grid of small pies?](#45-how-do-you-show-the-same-pie-in-a-grid-of-small-pies)
- [46: How do you use a linear gauge?](#46-how-do-you-use-a-linear-gauge)
- [47: What is a percent gauge?](#47-what-is-a-percent-gauge)
- [48: How do you give a chart a title?](#48-how-do-you-give-a-chart-a-title)
- [49: How do you change the text color of the chart?](#49-how-do-you-change-the-text-color-of-the-chart)
- [50: How do you avoid the chart having no data?](#50-how-do-you-avoid-the-chart-having-no-data)

### Moderate Questions (51-100)

- [51: How do you replace the default tooltip with your own content?](#51-how-do-you-replace-the-default-tooltip-with-your-own-content)
- [52: What does the model in a tooltip template contain?](#52-what-does-the-model-in-a-tooltip-template-contain)
- [53: How do line and area charts differ for tooltips?](#53-how-do-line-and-area-charts-differ-for-tooltips)
- [54: How do you attach a tooltip to any element?](#54-how-do-you-attach-a-tooltip-to-any-element)
- [55: Which inputs control where the tooltip appears?](#55-which-inputs-control-where-the-tooltip-appears)
- [56: How do you show a tooltip that closes on click outside?](#56-how-do-you-show-a-tooltip-that-closes-on-click-outside)
- [57: How do you add a fixed horizontal reference line to a bar chart?](#57-how-do-you-add-a-fixed-horizontal-reference-line-to-a-bar-chart)
- [58: How do you fix the y axis range?](#58-how-do-you-fix-the-y-axis-range)
- [59: What does roundDomains do?](#59-what-does-rounddomains-do)
- [60: How do you set a fixed time range on a date axis?](#60-how-do-you-set-a-fixed-time-range-on-a-date-axis)
- [61: What does autoScale change on a line chart?](#61-what-does-autoscale-change-on-a-line-chart)
- [62: How do you add a timeline to a line chart?](#62-how-do-you-add-a-timeline-to-a-line-chart)
- [63: How do you control which x-axis ticks appear?](#63-how-do-you-control-which-x-axis-ticks-appear)
- [64: How do you shorten long tick labels?](#64-how-do-you-shorten-long-tick-labels)
- [65: How do you rotate x-axis labels?](#65-how-do-you-rotate-x-axis-labels)
- [66: What does wrapTicks do?](#66-what-does-wrapticks-do)
- [67: How do you reduce the number of y-axis ticks?](#67-how-do-you-reduce-the-number-of-y-axis-ticks)
- [68: Which outputs report legend clicks?](#68-which-outputs-report-legend-clicks)
- [69: How do you make a legend click filter a standard chart?](#69-how-do-you-make-a-legend-click-filter-a-standard-chart)
- [70: How do you give a specific category a fixed color?](#70-how-do-you-give-a-specific-category-a-fixed-color)
- [71: Can customColors be a function?](#71-can-customcolors-be-a-function)
- [72: What does schemeType do?](#72-what-does-schemetype-do)
- [73: When should you use a linear color scheme?](#73-when-should-you-use-a-linear-color-scheme)
- [74: How do you update a chart when the data changes?](#74-how-do-you-update-a-chart-when-the-data-changes)
- [75: Why does mutating an array in place not refresh the chart?](#75-why-does-mutating-an-array-in-place-not-refresh-the-chart)
- [76: How do you feed chart data from a signal?](#76-how-do-you-feed-chart-data-from-a-signal)
- [77: How do you derive chart series from other state?](#77-how-do-you-derive-chart-series-from-other-state)
- [78: How do you lazy-load a route that shows charts?](#78-how-do-you-lazy-load-a-route-that-shows-charts)
- [79: How do you reduce the bundle size of chart imports?](#79-how-do-you-reduce-the-bundle-size-of-chart-imports)
- [80: How do you draw a polar chart?](#80-how-do-you-draw-a-polar-chart)
- [81: What does a box chart show?](#81-what-does-a-box-chart-show)
- [82: How do you show a compact number such as 1.2M on a card?](#82-how-do-you-show-a-compact-number-such-as-12m-on-a-card)
- [83: How do you turn off chart animations?](#83-how-do-you-turn-off-chart-animations)
- [84: What do chart animations use under the hood?](#84-what-do-chart-animations-use-under-the-hood)
- [85: What is the count-up directive?](#85-what-is-the-count-up-directive)
- [86: How do you show a legend with a color scale for a continuous value?](#86-how-do-you-show-a-legend-with-a-color-scale-for-a-continuous-value)
- [87: How do you link selection between two charts?](#87-how-do-you-link-selection-between-two-charts)
- [88: How do you drill down from a chart into details?](#88-how-do-you-drill-down-from-a-chart-into-details)
- [89: How do you support dark mode in a chart?](#89-how-do-you-support-dark-mode-in-a-chart)
- [90: How do you theme the chart with CSS?](#90-how-do-you-theme-the-chart-with-css)
- [91: How do you style the tooltip box?](#91-how-do-you-style-the-tooltip-box)
- [92: How do you show a tooltip on click instead of hover?](#92-how-do-you-show-a-tooltip-on-click-instead-of-hover)
- [93: How do you stop a tooltip from being clipped in a scrollable panel?](#93-how-do-you-stop-a-tooltip-from-being-clipped-in-a-scrollable-panel)
- [94: How do you choose tooltip placement and alignment?](#94-how-do-you-choose-tooltip-placement-and-alignment)
- [95: How do you show the percentage in a pie tooltip?](#95-how-do-you-show-the-percentage-in-a-pie-tooltip)
- [96: How do you handle negative values in a bar chart?](#96-how-do-you-handle-negative-values-in-a-bar-chart)
- [97: What does noBarWhenZero do?](#97-what-does-nobarwhenzero-do)
- [98: How do you handle missing values in a line chart?](#98-how-do-you-handle-missing-values-in-a-line-chart)
- [99: How do you show a total in the middle of a doughnut?](#99-how-do-you-show-a-total-in-the-middle-of-a-doughnut)
- [100: How do you show the percent gauge target?](#100-how-do-you-show-the-percent-gauge-target)

### Advanced Questions (101-150)

- [101: How does the base chart decide when to redraw?](#101-how-does-the-base-chart-decide-when-to-redraw)
- [102: Why does the base chart clone the data it receives?](#102-why-does-the-base-chart-clone-the-data-it-receives)
- [103: What does formatDates add to the data?](#103-what-does-formatdates-add-to-the-data)
- [104: How is window resizing handled?](#104-how-is-window-resizing-handled)
- [105: What is the VisibilityObserver for?](#105-what-is-the-visibilityobserver-for)
- [106: How does ColorHelper assign colors?](#106-how-does-colorhelper-assign-colors)
- [107: What do the ScaleType values mean?](#107-what-do-the-scaletype-values-mean)
- [108: When would you use the Quantile scale type?](#108-when-would-you-use-the-quantile-scale-type)
- [109: What do the exported helpers do?](#109-what-do-the-exported-helpers-do)
- [110: How do you build a custom chart with the building blocks?](#110-how-do-you-build-a-custom-chart-with-the-building-blocks)
- [111: How do legend events work in a custom chart?](#111-how-do-legend-events-work-in-a-custom-chart)
- [112: How do you draw custom bars?](#112-how-do-you-draw-custom-bars)
- [113: How do the grid panel and the axes fit together?](#113-how-do-the-grid-panel-and-the-axes-fit-together)
- [114: How do you add tooltips to a custom chart?](#114-how-do-you-add-tooltips-to-a-custom-chart)
- [115: How do you define a custom gradient?](#115-how-do-you-define-a-custom-gradient)
- [116: When should you compose a chart instead of using a built-in one?](#116-when-should-you-compose-a-chart-instead-of-using-a-built-in-one)
- [117: How does ngx-charts behave with OnPush change detection?](#117-how-does-ngx-charts-behave-with-onpush-change-detection)
- [118: Is ngx-charts safe with zoneless Angular?](#118-is-ngx-charts-safe-with-zoneless-angular)
- [119: Why do large SVG charts become slow?](#119-why-do-large-svg-charts-become-slow)
- [120: How do you reduce the number of points before drawing?](#120-how-do-you-reduce-the-number-of-points-before-drawing)
- [121: How do you profile a slow chart?](#121-how-do-you-profile-a-slow-chart)
- [122: How do you render ngx-charts on the server?](#122-how-do-you-render-ngx-charts-on-the-server)
- [123: What server rendering problems did recent releases fix?](#123-what-server-rendering-problems-did-recent-releases-fix)
- [124: How do you export a chart to PDF without clipped labels?](#124-how-do-you-export-a-chart-to-pdf-without-clipped-labels)
- [125: How do you print a chart with a consistent layout?](#125-how-do-you-print-a-chart-with-a-consistent-layout)
- [126: How do you unit-test a component that renders a chart?](#126-how-do-you-unit-test-a-component-that-renders-a-chart)
- [127: How do you find chart elements in a test?](#127-how-do-you-find-chart-elements-in-a-test)
- [128: How do you test a custom tooltip template?](#128-how-do-you-test-a-custom-tooltip-template)
- [129: How do you test that the select output fires?](#129-how-do-you-test-that-the-select-output-fires)
- [130: Why do chart tests need a fixed view?](#130-why-do-chart-tests-need-a-fixed-view)
- [131: How do you make a chart accessible to screen readers?](#131-how-do-you-make-a-chart-accessible-to-screen-readers)
- [132: Does ngx-charts support keyboard navigation?](#132-does-ngx-charts-support-keyboard-navigation)
- [133: How do you choose chart colors that are accessible?](#133-how-do-you-choose-chart-colors-that-are-accessible)
- [134: How do you give users the data behind a chart?](#134-how-do-you-give-users-the-data-behind-a-chart)
- [135: Is it safe to put HTML in labels and tooltips?](#135-is-it-safe-to-put-html-in-labels-and-tooltips)
- [136: What license does ngx-charts use?](#136-what-license-does-ngx-charts-use)
- [137: What does the version number tell you about Angular compatibility?](#137-what-does-the-version-number-tell-you-about-angular-compatibility)
- [138: What breaking changes shaped the recent major versions?](#138-what-breaking-changes-shaped-the-recent-major-versions)
- [139: What should you change in tests after upgrading to version 24 or later?](#139-what-should-you-change-in-tests-after-upgrading-to-version-24-or-later)
- [140: When should you choose ngx-echarts instead of ngx-charts?](#140-when-should-you-choose-ngx-echarts-instead-of-ngx-charts)
- [141: When should you choose Highcharts or AG Charts instead?](#141-when-should-you-choose-highcharts-or-ag-charts-instead)
- [142: When should you choose ng2-charts with Chart.js?](#142-when-should-you-choose-ng2-charts-with-chartjs)
- [143: When is D3 a better choice than ngx-charts?](#143-when-is-d3-a-better-choice-than-ngx-charts)
- [144: Why is the bundle larger than expected, and what helps?](#144-why-is-the-bundle-larger-than-expected-and-what-helps)
- [145: How would you design a dashboard with twenty charts?](#145-how-would-you-design-a-dashboard-with-twenty-charts)
- [146: A chart is blank when the user opens a tab. What do you check?](#146-a-chart-is-blank-when-the-user-opens-a-tab-what-do-you-check)
- [147: A tooltip is cut off at the right edge of a card. How do you fix it?](#147-a-tooltip-is-cut-off-at-the-right-edge-of-a-card-how-do-you-fix-it)
- [148: The legend covers part of the plot on a phone. What do you change?](#148-the-legend-covers-part-of-the-plot-on-a-phone-what-do-you-change)
- [149: A WebSocket sends 100,000 points per minute. How do you chart it?](#149-a-websocket-sends-100000-points-per-minute-how-do-you-chart-it)
- [150: The product asks for free zoom and pan on a line chart. Is ngx-charts the right choice?](#150-the-product-asks-for-free-zoom-and-pan-on-a-line-chart-is-ngx-charts-the-right-choice)

---

# Easy Questions (1-50)

## 1: What is ngx-charts?

ngx-charts is an Angular chart library published as `@swimlane/ngx-charts`, made by Swimlane. It renders charts as SVG using Angular components and templates, and it uses D3 modules (scales, shapes, interpolation) for the math. You feed it data arrays and bind inputs such as `[results]`, `[xAxis]` and `[legend]` to configure the chart.

## 2: How do you install ngx-charts in an Angular project?

Install the package with npm, then import the module into the component or NgModule that renders the chart. The package works with Angular's CLI and build pipeline without extra configuration.

```bash
npm install @swimlane/ngx-charts
```

## 3: Which Angular versions does ngx-charts 25.x support?

Version 25.0.0 added support for Angular 22 and dropped support for Angular 19 and 20. The peer dependency range is Angular 21.2 or later, so version 25.x needs Angular 21.2 or 22. Check the `peerDependencies` field before upgrading Angular, because the library version number does not match the Angular version number.

## 4: Which peer dependencies must an app provide for ngx-charts?

ngx-charts declares peer dependencies on `@angular/core`, `@angular/common`, `@angular/platform-browser`, `@angular/animations`, `@angular/forms`, `@angular/cdk` and `rxjs` 7. The animation package matters most in practice, because the chart container uses Angular animation triggers. If the app does not set up animations, the charts can fail at runtime.

## 5: How do you use ngx-charts in a standalone component?

Standalone components import the module that declares the charts. In the built package, the chart components are declared in NgModules and are not standalone, so `imports` must list a module. `NgxChartsModule` imports everything, and per-chart modules such as `BarChartModule` or `LineChartModule` keep the import smaller.

```ts
import { Component } from "@angular/core";
import { NgxChartsModule } from "@swimlane/ngx-charts";

@Component({
  selector: "app-sales",
  imports: [NgxChartsModule],
  template: `<ngx-charts-bar-vertical [results]="sales" />`,
})
export class SalesComponent {
  readonly sales = [
    { name: "Jan", value: 120 },
    { name: "Feb", value: 98 },
  ];
}
```

## 6: What data shape does a single-series chart expect?

A single-series chart, such as a pie chart, a number card or a single-series bar chart, takes an array of `{ name, value }` objects. The `name` is the label shown on the axis or legend, and `value` is the number that sets the size. Extra data can ride along in an `extra` property, which the tooltip template can read.

```ts
const results = [
  { name: "Germany", value: 8940000, extra: { code: "de" } },
  { name: "USA", value: 5000000, extra: { code: "us" } },
];
```

## 7: What data shape does a multi-series chart expect?

A multi-series chart takes an array of series objects. Each object has a `name` for the series and a `series` array of `{ name, value }` points. Line charts, area charts, stacked bar charts and grouped bar charts use this shape.

```ts
const results = [
  {
    name: "Revenue",
    series: [
      { name: "2025", value: 120 },
      { name: "2026", value: 150 },
    ],
  },
  {
    name: "Costs",
    series: [
      { name: "2025", value: 90 },
      { name: "2026", value: 110 },
    ],
  },
];
```

## 8: How do you render a basic vertical bar chart?

Use the `ngx-charts-bar-vertical` element and bind the data to `[results]`. Set `[xAxis]` and `[yAxis]` to `true` to show the axes. The chart needs a parent element with a height, because without an explicit `view` it fills its container.

```html
<div style="height: 320px">
  <ngx-charts-bar-vertical [results]="sales" [xAxis]="true" [yAxis]="true" />
</div>
```

## 9: What does the view input do?

The `view` input takes a `[width, height]` tuple in pixels and fixes the size of the chart. When you set it, the chart ignores its container size. Use it for fixed-size exports, print layouts or tests where layout is not available.

```html
<ngx-charts-line-chart [results]="series" [view]="[700, 400]" />
```

## 10: What happens when you omit the view input?

If `view` is not set, the chart measures its parent element and draws itself to fit. It also redraws on window resize events. A parent with no height or with zero height gives a chart that does not show, so give the container an explicit height.

## 11: How do you make a chart responsive?

Leave `view` unset, put the chart in a container with a relative height (for example a flex child with `flex: 1` inside a sized panel), and let the window resize event redraw the chart. This approach is simpler than computing pixel sizes yourself. If the chart sits in a hidden tab or a collapsed panel, it may need a moment to measure once it becomes visible.

## 12: How do you choose a color scheme?

Pass a scheme name to the `scheme` input. Built-in schemes are named sets from the library, such as `vivid`, `natural`, `cool`, `fire`, `solar`, `air`, `aqua`, `flame`, `ocean`, `forest`, `horizon` and `neons`. When you omit the input, the base chart uses `cool`.

```html
<ngx-charts-pie-chart [results]="share" scheme="cool" />
```

## 13: What is the difference between a named scheme and a custom color mapping?

A named scheme assigns colors by position, so the first series gets the first color in the set. A custom color mapping, set with the `customColors` input, pins a specific color to a specific series or category name. Pinning matters when the same category must keep one color across charts, even when the order of the data changes.

## 14: How do you show a legend and place it?

Set `[legend]="true"` to show a legend, and set `[legendPosition]` to a value of the `LegendPosition` type to move it. Use `[legendTitle]` to add a title above the legend entries. Legend placement affects the chart's usable width or height, so test long labels.

```html
<ngx-charts-bar-vertical
  [results]="sales"
  [legend]="true"
  legendTitle="Quarter"
  legendPosition="below"
/>
```

## 15: How do you add titles to the axes?

Set `[showXAxisLabel]` and `[showYAxisLabel]` to `true`, then set `xAxisLabel` and `yAxisLabel` to the text. The axis label appears on the matching side of the plot. Keep the text short, because long labels push the plot area smaller.

```html
<ngx-charts-line-chart
  [results]="series"
  [xAxis]="true"
  [yAxis]="true"
  [showXAxisLabel]="true"
  [showYAxisLabel]="true"
  xAxisLabel="Month"
  yAxisLabel="Revenue (USD)"
/>
```

## 16: How do you format axis tick labels?

Use `xAxisTickFormatting` or `yAxisTickFormatting`, and pass a function that takes the raw tick value and returns a string. This is the place to add currency symbols, percentage signs or date formats. The function runs for each tick, so keep it cheap.

```ts
readonly currency = (value: number): string =>
  value.toLocaleString('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 });
```

```html
<ngx-charts-bar-vertical
  [results]="sales"
  [yAxis]="true"
  [yAxisTickFormatting]="currency"
/>
```

## 17: How do you show values on top of bars?

Set `[showDataLabel]="true"` on `ngx-charts-bar-vertical`. You can format the label text with `dataLabelFormatting`, which takes a function that receives the value. Data labels take more space, so use them when the audience needs exact numbers rather than general shape.

## 18: How do you hide the grid lines?

Set `[showGridLines]="false"` on the chart. The bar and line charts both accept this input. Turning the grid off leaves a cleaner look, which helps when the chart already has data labels.

## 19: How do you build a line chart?

Use `ngx-charts-line-chart` with multi-series data. Each series becomes one line, and the legend identifies the lines. Set `[autoScale]="true"` when the y values stay in a narrow range, so the y axis does not start at zero.

```html
<ngx-charts-line-chart
  [results]="series"
  [xAxis]="true"
  [yAxis]="true"
  [legend]="true"
  [autoScale]="true"
/>
```

## 20: How do you change how a line is drawn between points?

The `curve` input controls the interpolation between data points. The line and area charts take a curve factory from `d3-shape`, such as `curveMonotoneX`, so you pass the function itself rather than a string. A smooth curve suits trends, while a straight segment suits data where each point is exact.

## 21: How do you build a pie chart?

Use `ngx-charts-pie-chart` with single-series data. Each slice takes its size from the `value` property. Set `[labels]="true"` to show labels next to the slices, and `[legend]="true"` for a legend.

```html
<ngx-charts-pie-chart [results]="share" [labels]="true" [legend]="true" />
```

## 22: How do you make a doughnut chart?

Set the `[doughnut]` input to `true` on `ngx-charts-pie-chart`. The `arcWidth` input controls how thick the ring is. A doughnut shows the same proportions as a pie, but it leaves space in the middle for a total or a label.

## 23: How do you show a single headline number?

Use `ngx-charts-number-card` with single-series data. Inputs such as `cardColor`, `bandColor`, `textColor` and `valueFormatting` control how the card looks and how the number is written. Number cards suit KPI tiles on dashboards, where one value matters more than a trend.

## 24: How do you build a gauge chart?

Use `ngx-charts-gauge` and bind a single value to `[results]`, or use `[min]` and `[max]` to set the range. The `units` input adds a unit label, and `textValue` sets the text shown in the middle of the dial. Use a gauge for a single measure that has a clear target range, such as server load or goal progress.

```html
<ngx-charts-gauge
  [results]="[{ name: 'CPU', value: 64 }]"
  [min]="0"
  [max]="100"
  units="%"
  textValue="CPU"
/>
```

## 25: How do you listen to chart events such as select or activate?

Charts emit events through Angular outputs. Bar, line and pie charts emit `activate` and `deactivate` when the pointer enters or leaves an element. The pie chart and the base chart emit `select` when a user clicks a slice or a data point. Bind them in the template with `(select)` and `(activate)`.

```html
<ngx-charts-pie-chart
  [results]="share"
  (select)="onSelect($event)"
  (activate)="onActivate($event)"
/>
```

## 26: What does the activate event carry?

The `activate` output emits an object that describes the element under the pointer. It includes the series name, the data item name and the value. Use it to update a details panel or to highlight a related element in another chart.

## 27: How do you disable tooltips?

Set `[tooltipDisabled]="true"` on the chart. Tooltips show unless you disable them, and the bar, line and pie charts all accept this input. Disable it when the chart has a separate table that already shows the numbers, or when tooltips would overlap a dense layout.

## 28: What is the default tooltip content?

The default tooltip shows the series name, the data item name and the formatted value. You can replace it with a custom template, which you cover later in this file. Start with the default when you prototype, then add a template only when the data needs more context.

## 29: How do you highlight specific bars or slices?

Set `[activeEntries]` to an array of series or item names. The matching entries stay bright and the rest are dimmed. This is useful for linking a chart to a filter or a table row selection.

```ts
readonly selected = signal<string[]>(['Germany']);
```

```html
<ngx-charts-pie-chart [results]="share" [activeEntries]="selected()" />
```

## 30: How do you turn on gradients for the bars and areas?

Set `[gradient]="true"` on the chart. The fill then blends from the scheme color to a lighter shade. Gradients look good on single-color charts, but they add visual noise to charts with many series, so use them with care.

## 31: How do you make a horizontal bar chart?

Use `ngx-charts-bar-horizontal` instead of `ngx-charts-bar-vertical`. The data shape is the same. Horizontal bars suit long category names because the labels sit on the left, where they have room.

```html
<ngx-charts-bar-horizontal [results]="topPages" [xAxis]="true" [yAxis]="true" />
```

## 32: How do you make a stacked bar chart?

Use `ngx-charts-bar-vertical-stacked` with multi-series data. Each series is stacked on top of the previous one within each category. The stacked variants read well when the total matters and the parts also matter.

```html
<ngx-charts-bar-vertical-stacked [results]="byRegion" [legend]="true" />
```

## 33: What does a normalized bar chart show?

A normalized chart, such as `ngx-charts-bar-vertical-normalized`, scales each category to 100 percent. It shows the share each series holds within a category, not the absolute values. Use it when proportions matter more than totals.

## 34: How do you build an area chart?

Use `ngx-charts-area-chart` with multi-series data. Each series is filled down to the axis. Use the stacked or normalized area variants when the series add up to a meaningful total.

```html
<ngx-charts-area-chart
  [results]="traffic"
  [xAxis]="true"
  [yAxis]="true"
  [legend]="true"
/>
```

## 35: How do you show a date on the x axis?

Pass `Date` objects as the `name` of each point. The base chart gives each item a formatted `label` built with `toLocaleDateString()` in the browser's default locale. For a specific locale or date pattern, format the value yourself with `xAxisTickFormatting`, which receives the raw value.

```ts
const series = [
  {
    name: "Visits",
    series: [
      { name: new Date("2026-01-01"), value: 320 },
      { name: new Date("2026-02-01"), value: 410 },
    ],
  },
];
```

## 36: What is the Intl API used for in ngx-charts formatting?

Tick formatters and label formatters are plain functions, so they can use the built-in `Intl.NumberFormat` and `Intl.DateTimeFormat`. This keeps number and date formats correct for each user locale. Create the formatter once and reuse it, because creating a formatter on every tick is wasteful.

```ts
// Module level: created once and shared by every call.
const compact = new Intl.NumberFormat("en-US", { notation: "compact" });

export class StatsComponent {
  readonly formatTick = (value: number): string => compact.format(value);
}
```

## 37: What does the value input show in a number card?

The number card takes `[results]` with a single item, and it shows that item's `value`. The `name` appears as the label under the number. Use `valueFormatting` to change how the number is written, for example to add a percent sign.

## 38: How do you show several number cards in a grid?

Use the card series component, `ngx-charts-card-series`, which lays out the cards from an array of card models. Each model has a `label`, a `value` and optional colors. This is the building block the library uses for simple card grids, and it avoids writing the layout by hand.

## 39: What is the minimum data needed for a heat map?

A heat map takes multi-series data, where each series is a row and each point in the series is a cell. The `name` of the series is the row label, and the `name` of each point is the column label. Set `[min]` and `[max]` to fix the color range.

```ts
const heat = [
  {
    name: "Mon",
    series: [
      { name: "9am", value: 4 },
      { name: "10am", value: 9 },
    ],
  },
  {
    name: "Tue",
    series: [
      { name: "9am", value: 6 },
      { name: "10am", value: 2 },
    ],
  },
];
```

## 40: What does a tree map show?

A tree map shows hierarchical data as nested rectangles, where the area of each rectangle matches its `size`. Each node has a `name`, an optional `size` and optional `children`. Use it for parts of a whole with several levels, such as disk usage by folder.

## 41: What does a bubble chart need?

A bubble chart needs an `x` value, a `y` value and an `r` value for the radius of each bubble. The data is grouped in series, so each series gets its own color. Use bubble charts when three measures matter at once.

## 42: How do you show a Sankey diagram?

Use `ngx-charts-sankey` with an array of links, where each link has a `source`, a `target` and a `value`. Node names come from the source and target strings. The Sankey chart shows flows between stages, such as traffic from channels to conversions.

```ts
const flows = [
  { source: "Ads", target: "Signup", value: 120 },
  { source: "Search", target: "Signup", value: 80 },
  { source: "Signup", target: "Paid", value: 60 },
];
```

## 43: How do you show a legend for a pie chart with many slices?

Use `ngx-charts-advanced-pie-chart` instead of the basic pie. It draws a legend that lists each slice with its value and percentage, and it can show a total in the middle. The basic pie chart is fine for a few slices, but its labels crowd together as the slice count grows.

## 44: What is an advanced pie chart?

The advanced pie chart is a separate component, `ngx-charts-advanced-pie-chart`, not an option on the basic pie. It pairs the pie with a legend that lists the values next to the slices. Use it for dashboards that need the numbers next to the shape.

## 45: How do you show the same pie in a grid of small pies?

Use `ngx-charts-pie-grid`, which draws one small pie per item and shows the percentage of each. It works well for comparing a few proportions across categories, such as completion rates across teams.

## 46: How do you use a linear gauge?

Use `ngx-charts-linear-gauge` for a bar-style meter that shows one value against a scale. It has its own inputs, so check its type declaration before you copy settings from the radial gauge. Choose it when space is tight or when the scale is easier to read as a line.

## 47: What is a percent gauge?

The percent gauge, `ngx-charts-percent-gauge`, is a circular meter that shows a percentage with an optional target marker. It is a separate component from the general gauge. Use it for progress toward a goal, where the percentage is the main message.

## 48: How do you give a chart a title?

The chart components do not include a title area. Place a heading element above the chart in your template, and tie it to the chart with `aria-labelledby` or a visible text label. Keeping the title outside the SVG keeps it readable and selectable.

## 49: How do you change the text color of the chart?

Chart text is SVG text, so you change it with CSS. Target the chart's classes or wrap the chart in a container and set the color there, for example `color` on the wrapper. The chart styles are meant to be overridden with CSS, as the project README states.

## 50: How do you avoid the chart having no data?

Check the array length before rendering, and show an empty state instead of an empty chart. A chart with an empty `results` array draws only axes, which confuses users. Use `@if` in the template to switch between the chart and the empty state message.

```html
@if (sales().length > 0) {
<ngx-charts-bar-vertical [results]="sales()" [xAxis]="true" [yAxis]="true" />
} @else {
<p>No sales recorded for this period.</p>
}
```

# Moderate Questions (51-100)

## 51: How do you replace the default tooltip with your own content?

Add an `<ng-template>` with a template reference variable inside the chart element, and name it `tooltipTemplate`. The chart renders that template when the pointer is over an element, and it passes the element's data in as the template context. The context variable is available through `let-model`.

```html
<ngx-charts-bar-vertical [results]="sales" [xAxis]="true" [yAxis]="true">
  <ng-template #tooltipTemplate let-model="model">
    <strong>{{ model.name }}</strong>: {{ model.value | currency }}
  </ng-template>
</ngx-charts-bar-vertical>
```

## 52: What does the model in a tooltip template contain?

The model is the data point the pointer is over, so it has the item's `name`, `value` and `extra` fields, plus the series name on multi-series charts. Use the `extra` property to add context such as a unit, an id or a link target. Read only what the template needs, since every tooltip render uses it.

## 53: How do line and area charts differ for tooltips?

Line and area charts can show one tooltip per data point, using `tooltipTemplate`, or one tooltip per x position that lists every series, using `seriesTooltipTemplate`. In the package, the series template receives an array as its `model`. Each entry is one series at the hovered x value, with the fields `name` (the x label), `value`, `series` (the series name), `min`, `max`, `color` and the original data item's fields. Use the series template when users compare several lines at the same date.

```html
<ng-template #seriesTooltipTemplate let-model="model">
  @for (item of model; track item.series) {
  <div>{{ item.series }}: {{ item.value }}</div>
  }
</ng-template>
```

## 54: How do you attach a tooltip to any element?

The package includes a directive with the selector `[ngx-tooltip]`, along with a tooltip content component. Add `ngx-tooltip` to a host element and set `tooltipTitle` or `tooltipTemplate` to show a popover on hover. This is useful for legends, labels or cards outside the chart, so the look stays consistent with chart tooltips.

## 55: Which inputs control where the tooltip appears?

The `ngx-tooltip` directive takes `tooltipPlacement`, `tooltipAlignment`, `tooltipSpacing` and `tooltipShowCaret`. Placement picks the side of the host, alignment picks the position along that side, and spacing sets the gap. Set `tooltipAppendToBody` to render the tooltip outside the host's stacking context, which prevents clipping by scrolling containers.

```html
<span
  ngx-tooltip
  tooltipTitle="Revenue is net of refunds"
  tooltipPlacement="top"
  [tooltipAppendToBody]="true"
>
  Revenue
</span>
```

## 56: How do you show a tooltip that closes on click outside?

Set `tooltipCloseOnClickOutside` to `true` on the directive. Set `tooltipCloseOnMouseLeave` to decide whether moving the pointer away hides it. Together they let a tooltip work as a small popover that stays open while the user reads it.

## 57: How do you add a fixed horizontal reference line to a bar chart?

Set `[showRefLines]="true"` and pass a `referenceLines` array, where each item has a `value` and a `name`. Set `[showRefLabels]="true"` to label each line. The bar chart supports reference lines in both orientations, and the area chart supports them as well, starting with version 23.0.0.

```ts
readonly targets = [{ name: 'Target', value: 150 }];
```

```html
<ngx-charts-bar-vertical
  [results]="sales"
  [yAxis]="true"
  [showRefLines]="true"
  [showRefLabels]="true"
  [referenceLines]="targets"
/>
```

## 58: How do you fix the y axis range?

Set `yScaleMin` and `yScaleMax` to the lowest and highest values you want shown. The chart keeps the domain fixed even when the data moves inside the range. Pick bounds that cover the data, because a fixed domain hides any values that fall outside it.

## 59: What does roundDomains do?

The `roundDomains` input rounds the scale domain to nice numbers, so the top and bottom of the axis land on round values such as 0 and 500. Turn it off when exact data extremes matter more than round tick values, because the axis then ends at the real minimum and maximum.

## 60: How do you set a fixed time range on a date axis?

Pass `Date` objects as the names and set `xScaleMin` and `xScaleMax` to `Date` values on a line or area chart. The axis then covers that range, even if the data has gaps at the edges. This lets a dashboard show a fixed 30-day window when the data for the last few days is still arriving.

```html
<ngx-charts-line-chart
  [results]="series"
  [xScaleMin]="windowStart"
  [xScaleMax]="windowEnd"
  [xAxis]="true"
  [yAxis]="true"
/>
```

## 61: What does autoScale change on a line chart?

Without it, the y axis is anchored to the scale the chart computes, which can hide small changes in a high, narrow range. Setting `[autoScale]="true"` lets the y axis fit the data range, so differences between points are visible. Use it for metrics that never go near zero, and keep zero-based axes when the size of the value matters.

## 62: How do you add a timeline to a line chart?

Set `[timeline]="true"` on the line chart. The timeline is a small chart below the main plot that lets the user select a range, and the main plot shows only that range. Use it when a long series needs both an overview and a detailed view.

## 63: How do you control which x-axis ticks appear?

Pass an array of values to `xAxisTicks`. Only those values get tick marks and labels, which lets you show quarter starts, every tenth record or named milestones. Leaving the input empty lets the chart pick ticks based on the available space.

## 64: How do you shorten long tick labels?

Set `[trimXAxisTicks]="true"` to cut labels to a maximum length. Use `maxXAxisTickLength` to set that length in characters. Trimmed labels lose meaning, so pair them with a tooltip or use a legend that shows the full text.

## 65: How do you rotate x-axis labels?

Set `[rotateXAxisTicks]="true"` to rotate the labels so long names fit. Rotated labels take more vertical space, which reduces the plot height, so check the layout on small screens. Horizontal bar charts avoid this problem because their category labels sit on the vertical axis.

## 66: What does wrapTicks do?

The `wrapTicks` input breaks long tick labels onto several lines when they do not fit the available width. It is an alternative to trimming, because the full text remains visible. It is available on the bar and line charts, and the heat map.

## 67: How do you reduce the number of y-axis ticks?

Pass a number to `yAxisTicks` to set the target count, or pass an array to set exact tick values. The chart may show fewer ticks than requested if space is tight. Fewer ticks make a dense small chart easier to read.

## 68: Which outputs report legend clicks?

The `ngx-charts-chart` container emits `legendLabelClick`, `legendLabelActivate` and `legendLabelDeactivate`. The high-level chart components, such as `ngx-charts-line-chart`, expose only `activate` and `deactivate` for data elements. Use the legend outputs when you build a custom chart on top of `ngx-charts-chart`, and see the custom chart questions later in this file.

## 69: How do you make a legend click filter a standard chart?

The standard chart components do not expose legend click outputs, so keep the legend and the filter state in your own component. Render your own buttons or an `ngx-charts-legend` element, keep a signal of hidden series names, and pass the filtered array to `[results]`. The chart redraws with only the visible series.

```ts
readonly allSeries = signal<Series[]>([]);
readonly hidden = signal<Set<string>>(new Set());
readonly visible = computed(() =>
  this.allSeries().filter((s) => !this.hidden().has(String(s.name))),
);

toggleSeries(name: string): void {
  this.hidden.update((set) => {
    const next = new Set(set);
    if (next.has(name)) {
      next.delete(name);
    } else {
      next.add(name);
    }
    return next;
  });
}
```

## 70: How do you give a specific category a fixed color?

Pass an array of `{ name, value }` pairs to the `customColors` input. The name is matched without regard to letter case against each category or series name, and `value` is the color to use. This keeps a brand color on one series even when the data order changes.

```ts
readonly colors = [
  { name: 'Revenue', value: '#1f6feb' },
  { name: 'Costs', value: '#d1242f' },
];
```

```html
<ngx-charts-line-chart
  [results]="series"
  [customColors]="colors"
  [legend]="true"
/>
```

## 71: Can customColors be a function?

Yes. The color helper accepts a function as well as an array, and it calls the function with each value to get its color. Use a function when the color depends on a rule, such as red for negative values. The array form is the safer default, because its matching rules are documented in the type declaration.

## 72: What does schemeType do?

The `schemeType` input tells the color helper how to map values to colors. `ordinal` gives each distinct category its own color, which suits names. `linear` blends colors across a numeric range, which suits heat-style values. Use the linear type with numeric domains, and the ordinal type with categories.

## 73: When should you use a linear color scheme?

Use it when the color should show magnitude, such as a heat map cell or a bar that darkens as it grows. A linear scheme with categories gives colors that look random, so match the scheme type to the data type. Check that the legend shows the scale so readers can map colors to values.

## 74: How do you update a chart when the data changes?

Assign a new array to `[results]` instead of changing the old one. The chart reads its inputs in `ngOnChanges` and calls `update()`, so a new reference triggers a redraw. Pushing items into the same array usually does not trigger one.

## 75: Why does mutating an array in place not refresh the chart?

Angular change detection compares input references, not contents. When you push into the existing array, the reference stays the same, so `ngOnChanges` does not fire and the chart keeps its old drawing. Replace the array with a spread or with a signal update.

```ts
this.sales = [...this.sales, { name: "Mar", value: 143 }];
```

## 76: How do you feed chart data from a signal?

Bind the signal's value in the template with a call, such as `[results]="sales()"`. When the signal changes, Angular updates the input with the new value, and the chart redraws. Signals hold the reference, so set a new array on each update rather than changing the old one.

```ts
import { Component, signal } from "@angular/core";
import { NgxChartsModule } from "@swimlane/ngx-charts";

@Component({
  selector: "app-sales",
  imports: [NgxChartsModule],
  template: `
    <button (click)="addMonth()">Add month</button>
    <ngx-charts-bar-vertical
      [results]="sales()"
      [xAxis]="true"
      [yAxis]="true"
    />
  `,
})
export class SalesComponent {
  readonly sales = signal([{ name: "Jan", value: 120 }]);

  addMonth(): void {
    this.sales.update((rows) => [...rows, { name: "Feb", value: 98 }]);
  }
}
```

## 77: How do you derive chart series from other state?

Use `computed()` to build the array the chart needs from raw data and filter state. The chart receives the computed value, and Angular recalculates it only when its dependencies change. This keeps transformation logic out of the template.

```ts
readonly region = signal<'EU' | 'US'>('EU');
readonly rows = signal<SalesRow[]>([]);

readonly chartData = computed(() =>
  this.rows()
    .filter((row) => row.region === this.region())
    .map((row) => ({ name: row.month, value: row.amount })),
);
```

## 78: How do you lazy-load a route that shows charts?

Use a lazy route with `loadComponent`, so the chart code and its component module load only when the user opens that route. Keep the chart imports inside the lazy component's `imports` array. This keeps the initial bundle small for pages that do not show charts.

```ts
export const routes: Routes = [
  {
    path: "reports",
    loadComponent: () =>
      import("./reports/reports.component").then((m) => m.ReportsComponent),
  },
];
```

## 79: How do you reduce the bundle size of chart imports?

Import the per-chart module you use, such as `BarChartModule` or `LineChartModule`, instead of `NgxChartsModule`. The package is split into modules by chart type, so a dashboard that only shows bars does not pull in the sankey or tree map code. Measure the result with your bundler's report, because the shared D3 modules stay in every build that uses any chart.

```ts
import { Component } from "@angular/core";
import { BarChartModule } from "@swimlane/ngx-charts";

@Component({
  selector: "app-bars",
  imports: [BarChartModule],
  template: `<ngx-charts-bar-vertical [results]="data" />`,
})
export class BarsComponent {
  readonly data = [{ name: "A", value: 3 }];
}
```

## 80: How do you draw a polar chart?

Use `ngx-charts-polar-chart` with multi-series data. Its inputs include `showSeriesOnHover`, `gradient`, `yAxisMinScale`, `labelTrim` and `labelTrimSize`, along with the shared axis and legend inputs. Use it for cyclical data such as hours of the day or months of the year.

## 81: What does a box chart show?

A box chart, `ngx-charts-box-chart`, summarizes a distribution for each category. Its data is a series per category, and it emits `select`, `activate` and `deactivate`. Its inputs include `strokeColor`, `strokeWidth`, `roundEdges` and `legendOptionsConfig`. Use it to compare spreads, such as response times per endpoint, rather than single totals.

## 82: How do you show a compact number such as 1.2M on a card?

Pass a `valueFormatting` function to the number card that uses `Intl.NumberFormat` with `notation: 'compact'`. Create the formatter once outside the function so the chart does not rebuild it on each render. Compact notation keeps large KPIs readable in a small tile.

```ts
// Module level: created once and shared by every call.
const compact = new Intl.NumberFormat("en-US", {
  notation: "compact",
  maximumFractionDigits: 1,
});

export class KpiCardComponent {
  readonly formatValue = (value: number): string => compact.format(value);
}
```

## 83: How do you turn off chart animations?

Set `[animations]="false"` on the chart. The base chart defaults this input to `true`, so charts animate on first draw and on updates. Turn animations off for charts that update many times per second, or when the page must render instantly for a test or a screenshot.

## 84: What do chart animations use under the hood?

The chart container defines an Angular animation trigger, so the chart animations go through the `@angular/animations` package. An app that renders charts must therefore provide that package. The installed 25.0.4 package and its type declarations do not mark `@angular/animations` as deprecated.

## 85: What is the count-up directive?

The `[ngx-charts-count-up]` directive animates a number from `countFrom` to `countTo`. Its other inputs are `countDuration`, `countPrefix`, `countSuffix`, `countDecimals` and `valueFormatting`, and it emits `countChange` and `countFinish`. Use it on headline values that change often enough for motion to help.

## 86: How do you show a legend with a color scale for a continuous value?

Use `ngx-charts-scale-legend` to explain a continuous color range. Its inputs are `valueRange`, `colors`, `height`, `width` and `horizontal`. It fits heat maps and linear color schemes, where a list of named entries would not explain the colors. Place it next to the chart it describes.

## 87: How do you link selection between two charts?

Listen to `(select)` on the first chart and store the selected item in a signal. Pass that signal into the second chart's data or into its `activeEntries` input. Both charts then show the same selection without a shared component.

```html
<ngx-charts-bar-vertical
  [results]="regions"
  (select)="selected.set($event.name)"
/>
<ngx-charts-line-chart [results]="trendFor(selected())" />
```

## 88: How do you drill down from a chart into details?

Handle the `select` output, read the name or the item from the event, and navigate or load detail data. Keep the drill-down state in the route, using a query parameter, so the user can share or refresh the page. Avoid drill-down on hover, because pointer movement is too easy to trigger by accident.

## 89: How do you support dark mode in a chart?

The chart colors come from the scheme, which you choose in code, so you pick a scheme or a custom color list for each theme and rebind it when the theme changes. Text and grid colors are SVG styles, so set them in CSS that depends on the theme class. Test each scheme against the background, because a light palette can disappear on a dark surface.

```ts
readonly theme = signal<'light' | 'dark'>('light');
readonly scheme = computed(() => (this.theme() === 'dark' ? 'natural' : 'cool'));
```

```html
<ngx-charts-pie-chart [results]="share" [scheme]="scheme()" />
```

## 90: How do you theme the chart with CSS?

Target the chart's classes from a global stylesheet or from a wrapper, and use CSS custom properties for the colors you want to reuse. The library's styles are overridable, as its README states. Keep overrides narrow, such as the axis text or the tooltip, so you do not change every element.

## 91: How do you style the tooltip box?

Pass a class name to the tooltip directive with `tooltipCssClass`, and write the rule in a global stylesheet. The library renders the tooltip element itself, so rules in your component's encapsulated styles will not match it. Keep padding, border and shadow in that class rather than in each template.

## 92: How do you show a tooltip on click instead of hover?

The `ngx-tooltip` directive has a `tooltipShowEvent` input, so you can choose the event that opens it. Pair it with `tooltipCloseOnClickOutside` so the popover closes when the user clicks elsewhere. Use click-to-open for touch screens, where hover does not exist.

## 93: How do you stop a tooltip from being clipped in a scrollable panel?

Set `tooltipAppendToBody` to `true` on the directive, so the tooltip renders outside the panel and is not cut off by its `overflow`. Check the placement at the screen edges, because a fixed placement can push the tooltip off screen. Test it inside modal dialogs as well, since dialogs create their own stacking context.

## 94: How do you choose tooltip placement and alignment?

Use `tooltipPlacement` for the side (for example top or bottom) and `tooltipAlignment` for the position along that side. Pick a placement that keeps the tooltip inside the chart on most data points, such as top for bars. Test the chart at the edges of the screen, where a poor choice pushes the tooltip off the page.

## 95: How do you show the percentage in a pie tooltip?

Use a `tooltipTemplate` on the pie chart and show the share there. Compute the total once in the component, with a `computed()` signal, and have the template divide each slice's value by it. Doing the sum in the template would repeat it for every tooltip render.

## 96: How do you handle negative values in a bar chart?

Bars can extend below the zero line when values are negative, and the y axis adjusts to include them. Set `yScaleMin` when you need a fixed lower bound, and check that category labels do not overlap the negative bars. Color negative values differently with `customColors` as a function, which is a clear signal to readers.

## 97: What does noBarWhenZero do?

The `noBarWhenZero` input hides the bar for a zero value, so a category with no data looks empty instead of showing a flat line. Use it when zero is a real absence and not a measured value. Keep the value in the tooltip or label, so users can still see that the number is zero.

## 98: How do you handle missing values in a line chart?

The line chart draws a line between the points it receives, so a point that is absent from the array is not drawn at all, and the line bridges the gap. Decide what a missing point means for your data. If the metric is unknown, leave the point out and say so in the UI. If the metric is zero, add the point with a value of 0, so the drop is visible.

## 99: How do you show a total in the middle of a doughnut?

The doughnut is a plain SVG chart, so the total is not built in. Place an absolutely positioned element over the center of the chart container, and bind the total to it. Keep the chart's container relatively positioned, so the total stays centered when the window resizes.

## 100: How do you show the percent gauge target?

The percent gauge is a circular meter with an optional target. The changelog notes that its target circle highlights only once the target is reached, a fix shipped in version 21.1.2. Read the input names from the type declaration for your version, then test the state at a value just below and just above the target.

# Advanced Questions (101-150)

## 101: How does the base chart decide when to redraw?

The base chart implements `ngOnChanges`, and any input change calls `update()`, which recalculates the dimensions and the scales. It also runs `update()` after the view initializes, so the first draw happens once the element has a size. Because the work is driven by inputs, the cheapest way to change a chart is to change its inputs in one batch rather than one property at a time.

## 102: Why does the base chart clone the data it receives?

The base chart copies `results` into a new object before it draws, so the library can add properties such as `label` without changing the array your application owns. Mutating your own data would leak display fields into your state. The copy has a cost, so very large arrays pay for it on every update.

## 103: What does formatDates add to the data?

`formatDates` walks the series and sets a `label` property on each item. When the name is a `Date`, the label is the result of `toLocaleDateString()` in the browser's default locale. Your axis formatter should therefore use the `name` values or its own `Intl` formatter, not the auto-generated `label`, when you need a specific locale or time zone.

## 104: How is window resizing handled?

The base chart subscribes to the window `resize` event, debounces it by 200 milliseconds, then calls `update()` and `markForCheck()`. The subscription exists only in the browser, which keeps server rendering safe. `ngOnDestroy` unsubscribes through `unbindEvents()`, so removing the chart does not leak a listener.

## 105: What is the VisibilityObserver for?

`VisibilityObserver` is a helper that the base chart creates to watch its element. It exposes a `visible` event that fires when the element becomes visible, and an `isVisible` flag. A chart inside a hidden tab or a collapsed panel has no usable size until it appears, so this is the hook that lets it draw at the right time. When you build a custom chart, check visibility the same way rather than measuring at construction.

## 106: How does ColorHelper assign colors?

`ColorHelper` takes the scheme, the scale type, the domain and optional custom colors. It builds a D3 scale for the chosen type, then `getColor(value)` first checks the custom color mapping, matching names without regard to case. If no mapping matches, it asks the scale for a color. Keep this order in mind when a custom color seems to be ignored.

## 107: What do the ScaleType values mean?

`ScaleType` has four values: `Time`, `Linear`, `Ordinal` and `Quantile`. Ordinal maps each distinct category to a color in order, which suits names. Linear and time types map numbers and dates along a continuous range. The default for the base chart is `Ordinal`.

## 108: When would you use the Quantile scale type?

A quantile scale divides a numeric domain into bins that hold the same number of values, so the colors show rank rather than raw magnitude. This helps when a few outliers would otherwise dominate a linear color range. Use it deliberately, because readers may not expect a color to mean a rank.

## 109: What do the exported helpers do?

The package exports helpers such as `calculateViewDimensions`, `formatLabel`, `escapeLabel`, `trimLabel`, `maxCharsForPixelWidth` and `reduceTicks`. They handle the layout and text work that the built-in charts use, so a custom chart can match their spacing and label behavior. Use them when you compose a chart and want its labels to match the library, instead of rebuilding the same math.

## 110: How do you build a custom chart with the building blocks?

Start with `ngx-charts-chart` as the container. It takes the `view` size, the legend settings (`showLegend`, `legendOptions`, `legendType`), `activeEntries` and the `animations` flag, and it draws the legend and the animation trigger for you. Inside it, add the axis components, a grid panel and your series components, and give each one the scales and dimensions it needs. The parent component computes those scales from the data. Read the input names of each axis and series component from the type declaration for your version, because they differ between components.

## 111: How do legend events work in a custom chart?

The legend lives in `ngx-charts-chart`, so the legend outputs `legendLabelClick`, `legendLabelActivate` and `legendLabelDeactivate` come from that container. Your custom chart listens to them and updates its own state, such as which series is shown. This is the place to implement legend-driven filtering, because the standard chart components do not expose it.

## 112: How do you draw custom bars?

The bar components, such as `g[ngx-charts-bar]` and `g[ngx-charts-series-vertical]`, render a series of rectangles from a set of scales. The series component computes positions from the data and the scale, so the parent passes the scales and dimensions down and avoids computing positions itself. Check the component's outputs in the type declaration before you wire up hover or selection.

## 113: How do the grid panel and the axes fit together?

The grid panel draws the background lines, and the axes draw the tick labels and the axis lines on top of it. The parent has to agree on the scales, so the grid and the axes line up with the data points. A mismatch in the domain between the grid and the series shows up as bars that do not sit on the grid lines.

## 114: How do you add tooltips to a custom chart?

Put `g[ngx-charts-tooltip-area]` over the plot area, and give it the scales, the results and a `tooltipTemplate`. The component listens for pointer movement, finds the nearest data point, and emits a `hover` event with the matching data. This keeps the pointer logic in one component, instead of attaching a listener to every element.

## 115: How do you define a custom gradient?

Use `g[ngx-charts-svg-linear-gradient]` or `g[ngx-charts-svg-radial-gradient]` inside the SVG `defs` of the chart. Give each gradient a unique id, because duplicate ids break the fill in some browsers and in exports. The bar and area charts use a gradient when you set `gradient`, so the custom version covers only the cases the built-in input cannot.

## 116: When should you compose a chart instead of using a built-in one?

Compose when the built-in chart cannot show the layout you need, such as a bar with a second axis or a series with special markers. For everything else, use the standard component, because it already handles resize, tooltips, legends and animation. Composition gives control, and it also gives you the maintenance of matching the library's internals.

## 117: How does ngx-charts behave with OnPush change detection?

The base chart calls `markForCheck()` after a window resize, so it can redraw inside an OnPush parent when the window changes. For data changes, the parent still needs to pass a new reference, because the input change is what triggers `ngOnChanges`. Use OnPush in dashboards, and give each chart a new array when its data changes.

## 118: Is ngx-charts safe with zoneless Angular?

The package does not document zoneless support, and this file does not claim it. The base chart injects `NgZone`, and its window resize subscription calls `markForCheck()`. Data changes reach the chart through new input values, which signals provide. Test each chart in a zoneless app before you rely on it.

## 119: Why do large SVG charts become slow?

Each data point is an SVG element in the DOM, so the browser must lay out and paint each one. Thousands of points also mean many tooltip hit areas and many attribute updates on each change. The cost grows with the point count, not with the number of charts, so a single chart with 50,000 points can slow a page more than ten small ones.

## 120: How do you reduce the number of points before drawing?

Aggregate the data to the resolution the screen can show. A line chart rarely needs more points than its width in pixels, so bucket by hour or day, keep the minimum and maximum of each bucket, and send that. This keeps the shape of the trend while cutting the element count.

```ts
function bucketByDay(points: { ts: Date; value: number }[]) {
  const buckets = new Map<
    string,
    { min: number; max: number; sum: number; count: number }
  >();
  for (const p of points) {
    const key = p.ts.toISOString().slice(0, 10);
    const b = buckets.get(key) ?? {
      min: Infinity,
      max: -Infinity,
      sum: 0,
      count: 0,
    };
    b.min = Math.min(b.min, p.value);
    b.max = Math.max(b.max, p.value);
    b.sum += p.value;
    b.count += 1;
    buckets.set(key, b);
  }
  return [...buckets].map(([day, b]) => ({
    name: new Date(day),
    value: b.sum / b.count,
  }));
}
```

## 121: How do you profile a slow chart?

Open the browser's performance panel and record a change to the chart's data, then look for long scripting and layout tasks. Count the SVG nodes in the chart element, because a high count points to the data size as the cause. Compare the time with a smaller data set to see whether the cost scales with the points.

## 122: How do you render ngx-charts on the server?

Use Angular's server rendering, and make sure the chart components render on the server without browser-only calls. The base chart checks the platform with `isPlatformBrowser` and `isPlatformServer` before it binds the window resize event or reads layout. Set a fixed `view` during server rendering, because the server has no layout to measure, so the chart cannot size itself from its container there.

## 123: What server rendering problems did recent releases fix?

Version 25.0.2 fixed SSR issues that came with an Angular update, and it also corrected horizontal variant y-axis labels that were cut off. Version 25.0.3 fixed x-axis labels that were clipped at the bottom during SSR, which affected rotated labels in PDF exports. Version 25.0.4 applied label formatting to overlapping labels in the Sankey chart. Upgrade to 25.0.4 before you rely on SSR output.

## 124: How do you export a chart to PDF without clipped labels?

Set a fixed `view` so the output size does not depend on the page, and leave enough margin for rotated labels. Upgrade to version 25.0.3 or later, which fixed clipped rotated x-axis labels in PDF exports. Render the PDF at the same size you will print, and check the bottom edge in the output.

## 125: How do you print a chart with a consistent layout?

Set `[view]` to the exact pixel size of the printed area, and avoid container-driven sizing. Set `[animations]="false"`, so the print snapshot does not capture a half-finished transition. Print from a route that loads only the chart, which keeps the page from adding its own layout around the chart.

## 126: How do you unit-test a component that renders a chart?

Import the chart module into the test bed, the same way the component does, and render the component with its inputs. Set a fixed `view` in the test, because test environments have no layout engine and the chart cannot size itself from its container. Assert on the component's data and bindings first, then on the rendered elements.

```ts
import { describe, it, expect } from "vitest";
import { TestBed } from "@angular/core/testing";
import { SalesComponent } from "./sales.component";

it("renders one bar per month", () => {
  TestBed.configureTestingModule({ imports: [SalesComponent] });
  const fixture = TestBed.createComponent(SalesComponent);
  fixture.detectChanges();
  expect(fixture.componentInstance.sales.length).toBeGreaterThan(0);
});
```

## 127: How do you find chart elements in a test?

Query the DOM for the selectors the library renders, such as `g[ngx-charts-bar]` for bars or `g[ngx-charts-pie-arc]` for pie slices, from the element that wraps the chart. Count the elements and compare them with the data length. Use stable hooks in your own template, such as a `data-testid` on the wrapper, so tests do not depend on library class names that may change.

```ts
const bars = fixture.nativeElement.querySelectorAll("g[ngx-charts-bar]");
expect(bars.length).toBe(fixture.componentInstance.sales.length);
```

## 128: How do you test a custom tooltip template?

Hover over an element in the test, then read the tooltip DOM that the template produces. Dispatch the mouse events that the library listens to, and wait for the next change detection with `fixture.detectChanges()`. Keep the template logic small, so the test can check the text directly instead of the whole structure.

## 129: How do you test that the select output fires?

Spy on the component's handler, trigger a click on the element that the chart renders, and assert the handler received the expected item. Bind the output in the test host template, so the test uses the same wiring as production. Test the name or the value of the item, not the whole event object, because the event shape can change between versions.

## 130: Why do chart tests need a fixed view?

Without a layout engine, the container has no measured size, and the chart draws with zero dimensions or does not draw at all. A fixed `view` gives the chart a known size, so geometry assertions, such as bar height, have a stable result. Keep the fixed size in the test fixture rather than in production code, so the production chart still fills its container.

## 131: How do you make a chart accessible to screen readers?

The chart is a set of SVG elements, which screen readers do not describe by default. Wrap the chart in an element with `role="img"` and an `aria-label` that states the main finding, such as the highest and lowest values. Use `aria-describedby` to point to a short text summary below the chart. These steps give the meaning of the chart without needing the SVG to be read.

```html
<figure
  role="img"
  aria-label="Monthly revenue rose from 120 to 150 between January and March."
>
  <ngx-charts-bar-vertical [results]="sales" [xAxis]="true" [yAxis]="true" />
</figure>
```

## 132: Does ngx-charts support keyboard navigation?

Do not assume it does. The chart components listen for mouse events such as hover and click, and the tooltips appear on pointer hover. Test with a keyboard before you ship, and if a user must reach each data point without a mouse, provide a table or a list of the same values as an alternative.

## 133: How do you choose chart colors that are accessible?

Pick a scheme, or a custom color list, whose colors have enough contrast against the background, and check the contrast ratio for text and for the graphic elements. Do not rely on color alone to tell series apart. Add labels, patterns or a legend that shows the series name, so a user with color vision deficiency can still read the chart.

## 134: How do you give users the data behind a chart?

Add a button or a link that shows the same values in a table below the chart. Build the table from the same array that feeds the chart, so the two cannot drift apart. A table also helps users who need exact numbers, and it works with screen readers and print.

## 135: Is it safe to put HTML in labels and tooltips?

Labels and tooltips that use Angular bindings are escaped by Angular, so values are shown as text. Avoid passing HTML strings to label formatters and then rendering them with `innerHTML`, because data from an API can carry scripts. The package exports `escapeLabel`, which you can use when you build label text outside Angular bindings.

## 136: What license does ngx-charts use?

ngx-charts is published under the MIT license, which allows commercial use, modification and redistribution with the copyright notice kept. Read the `LICENSE` file in the installed package for the exact text. Check the licenses of its dependencies in the same way, because a permissive top-level license does not change the terms of other packages in the tree.

## 137: What does the version number tell you about Angular compatibility?

The package version does not match the Angular version. Version 25.x supports Angular 21.2 and 22, and the `peerDependencies` field of each release gives the exact range. Read that field before you upgrade Angular or the library, because a mismatch shows up as install errors or runtime problems.

## 138: What breaking changes shaped the recent major versions?

Version 23.0.0 dropped Angular 17 and older. Version 24.0.0 dropped Angular 18 and the Karma test runner, and it moved the library's own tests to Vitest. Version 25.0.0 dropped Angular 19 and 20. Read the changelog for each major, and check your Angular version against the new minimum before you upgrade.

## 139: What should you change in tests after upgrading to version 24 or later?

Projects that used Karma for chart tests need a new runner for the Angular version they use, because the library no longer supports Karma. Move the test setup to the runner your app uses, and check that the chart tests still set a fixed `view`. Test the chart components again, since the rendered markup and the default settings can change between majors.

## 140: When should you choose ngx-echarts instead of ngx-charts?

Choose ngx-echarts when you need a wider set of chart types, large data sets, or richer interaction such as zoom, brushing and data-driven transitions. ECharts renders to canvas or SVG and has a larger feature set than ngx-charts. Pick ngx-charts when you want Angular-native components with a small, simple API, and the chart types it offers cover your needs.

## 141: When should you choose Highcharts or AG Charts instead?

Choose Highcharts when you need a mature commercial library with broad chart coverage, accessibility modules and export options, and your budget covers its license. Choose AG Charts when the app already uses AG Grid, or when you need its Angular integration for large interactive dashboards. ngx-charts is free and simpler, but it covers fewer advanced needs.

## 142: When should you choose ng2-charts with Chart.js?

Choose ng2-charts with Chart.js when you want a canvas-based chart with a large community and a familiar API, and when the chart count is high enough that canvas drawing helps. Chart.js is strong for standard charts, but it is less of an Angular-native SVG component set. Pick ngx-charts when you want SVG elements that the Angular template system controls directly.

## 143: When is D3 a better choice than ngx-charts?

Choose D3 directly when the chart is unusual, such as a custom force layout or a bespoke annotation system, or when the design needs control that the component inputs do not expose. ngx-charts already uses D3 for the math, so you would be taking on the drawing, layout and tooltip work yourself. For standard charts, use ngx-charts or another component library.

## 144: Why is the bundle larger than expected, and what helps?

The package depends on several D3 modules, and charts pull those in even when you use one type. Import per-chart modules instead of `NgxChartsModule`, and lazy-load the routes that show charts. Measure the output with your bundler's analyzer, because the total depends on which charts the app uses.

## 145: How would you design a dashboard with twenty charts?

Load the charts on the routes that show them, and render only the charts in or near the viewport. Use the visibility hook to delay drawing until a chart appears, and share one data request across charts that use the same source. Keep each chart's data in a computed signal, so a filter change updates only the charts that depend on it.

## 146: A chart is blank when the user opens a tab. What do you check?

Check that the container has a height, because a chart in a zero-height element draws nothing. Check whether the chart mounts while the tab is hidden, and rely on the visibility behavior or a resize after the tab opens. If the chart still stays blank, set an explicit `view` for that layout to rule out the measurement path.

## 147: A tooltip is cut off at the right edge of a card. How do you fix it?

Set `tooltipAppendToBody` on the tooltip directive, so the tooltip renders outside the card's overflow. Set the placement to a side that has room, such as left for charts near the right edge. Test the layout at the smallest screen width the app supports.

## 148: The legend covers part of the plot on a phone. What do you change?

Move the legend below the chart with `legendPosition` set to `below`, so the plot keeps the full width. Shorten the labels with a formatter, and use `wrapTicks` or `trimXAxisTicks` for long category names. Check the layout at phone widths, because the legend takes more space there than on a desktop.

## 149: A WebSocket sends 100,000 points per minute. How do you chart it?

Do not push every message into the chart. Batch the updates on a timer, such as one redraw per second, and aggregate the points to the number of pixels the chart can show. If the history is long, downsample on the server so the client receives a bounded window. For sustained high-rate data, choose a canvas-based library instead, because the SVG element count will grow with the window.

## 150: The product asks for free zoom and pan on a line chart. Is ngx-charts the right choice?

ngx-charts has a timeline input on the line chart that gives a range selector, which covers a basic case of narrowing the visible window. Free zoom and pan, with mouse wheel and drag gestures, need more interaction than the library provides, so evaluate ECharts, Highcharts or a canvas library first. Prototype the interaction in the candidate library before you commit, because the cost of changing the library later is high.
