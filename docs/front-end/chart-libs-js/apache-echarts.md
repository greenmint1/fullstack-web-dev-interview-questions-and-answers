# Apache ECharts Interview Questions and Answers

_Last updated: December 29, 2026_

This page has 150 questions about Apache ECharts: 50 easy, 50 moderate and 50 advanced. The answers target `echarts` 6.1.0, the current major line (v6), and call out the v6 changes where they matter. Code is TypeScript, and the core library is covered without a UI framework, with one question on wrapping it for React.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Apache ECharts?](#1-what-is-apache-echarts)
- [2: Who maintains ECharts and under what license?](#2-who-maintains-echarts-and-under-what-license)
- [3: How do you add ECharts to a plain HTML page?](#3-how-do-you-add-echarts-to-a-plain-html-page)
- [4: How do you install ECharts from npm and use it in TypeScript?](#4-how-do-you-install-echarts-from-npm-and-use-it-in-typescript)
- [5: What does echarts.init do?](#5-what-does-echartsinit-do)
- [6: What is the option object and what does setOption do?](#6-what-is-the-option-object-and-what-does-setoption-do)
- [7: What are the core parts of a basic option?](#7-what-are-the-core-parts-of-a-basic-option)
- [8: What is a series and how does its type field work?](#8-what-is-a-series-and-how-does-its-type-field-work)
- [9: Which series types does ECharts provide?](#9-which-series-types-does-echarts-provide)
- [10: What is the difference between the canvas and SVG renderers?](#10-what-is-the-difference-between-the-canvas-and-svg-renderers)
- [11: How do you make a chart resize with its container?](#11-how-do-you-make-a-chart-resize-with-its-container)
- [12: Why does my chart render with no height, and how do you fix it?](#12-why-does-my-chart-render-with-no-height-and-how-do-you-fix-it)
- [13: How do you enable the tooltip?](#13-how-do-you-enable-the-tooltip)
- [14: How do you add a legend and control which series it shows?](#14-how-do-you-add-a-legend-and-control-which-series-it-shows)
- [15: How do you add a title and subtitle?](#15-how-do-you-add-a-title-and-subtitle)
- [16: What does dataZoom do?](#16-what-does-datazoom-do)
- [17: How do you show a loading indicator?](#17-how-do-you-show-a-loading-indicator)
- [18: How do you draw a bar chart with category labels?](#18-how-do-you-draw-a-bar-chart-with-category-labels)
- [19: How do you create a pie chart?](#19-how-do-you-create-a-pie-chart)
- [20: How do you draw a smooth line with an area fill?](#20-how-do-you-draw-a-smooth-line-with-an-area-fill)
- [21: What are the axis types and when do you use each?](#21-what-are-the-axis-types-and-when-do-you-use-each)
- [22: How do you format axis labels and tooltips?](#22-how-do-you-format-axis-labels-and-tooltips)
- [23: What placeholders can string formatters use?](#23-what-placeholders-can-string-formatters-use)
- [24: How do you set colors for a chart?](#24-how-do-you-set-colors-for-a-chart)
- [25: How do you add a mark point or mark line?](#25-how-do-you-add-a-mark-point-or-mark-line)
- [26: How do you turn off or tune animations?](#26-how-do-you-turn-off-or-tune-animations)
- [27: What is the visualMap component?](#27-what-is-the-visualmap-component)
- [28: How do you build a heatmap?](#28-how-do-you-build-a-heatmap)
- [29: How do you create a scatter chart?](#29-how-do-you-create-a-scatter-chart)
- [30: How do you stack bars?](#30-how-do-you-stack-bars)
- [31: How do you create a radar chart?](#31-how-do-you-create-a-radar-chart)
- [32: How do you create a gauge?](#32-how-do-you-create-a-gauge)
- [33: What is the tooltip trigger difference between item and axis?](#33-what-is-the-tooltip-trigger-difference-between-item-and-axis)
- [34: How do you set the time axis format?](#34-how-do-you-set-the-time-axis-format)
- [35: How do you move the legend to the bottom or change its orientation?](#35-how-do-you-move-the-legend-to-the-bottom-or-change-its-orientation)
- [36: How do you read the current option from a chart?](#36-how-do-you-read-the-current-option-from-a-chart)
- [37: How do you attach a click handler to a chart?](#37-how-do-you-attach-a-click-handler-to-a-chart)
- [38: How do you export a chart as an image?](#38-how-do-you-export-a-chart-as-an-image)
- [39: What is the toolbox component?](#39-what-is-the-toolbox-component)
- [40: What is the difference between clear and dispose?](#40-what-is-the-difference-between-clear-and-dispose)
- [41: How do you dispose of a chart in a single-page app?](#41-how-do-you-dispose-of-a-chart-in-a-single-page-app)
- [42: How do you show or hide the axis gridlines?](#42-how-do-you-show-or-hide-the-axis-gridlines)
- [43: What does the grid component control?](#43-what-does-the-grid-component-control)
- [44: How do you style the axis labels and lines?](#44-how-do-you-style-the-axis-labels-and-lines)
- [45: How do you set the background and default font?](#45-how-do-you-set-the-background-and-default-font)
- [46: How do you add a second y axis?](#46-how-do-you-add-a-second-y-axis)
- [47: How do you make a chart accessible to screen reader users?](#47-how-do-you-make-a-chart-accessible-to-screen-reader-users)
- [48: What is the difference between a series name and a data item name?](#48-what-is-the-difference-between-a-series-name-and-a-data-item-name)
- [49: Why do my series values not show when the data is an object?](#49-why-do-my-series-values-not-show-when-the-data-is-an-object)
- [50: How do you check which chart is attached to a DOM element?](#50-how-do-you-check-which-chart-is-attached-to-a-dom-element)

### Moderate Questions (51-100)

- [51: What is the dataset option and why use it?](#51-what-is-the-dataset-option-and-why-use-it)
- [52: What does encode do in a series?](#52-what-does-encode-do-in-a-series)
- [53: What is seriesLayoutBy and when do you change it?](#53-what-is-serieslayoutby-and-when-do-you-change-it)
- [54: How do you filter or sort data with the transform option?](#54-how-do-you-filter-or-sort-data-with-the-transform-option)
- [55: How does setOption merge a new option with the old one?](#55-how-does-setoption-merge-a-new-option-with-the-old-one)
- [56: What is notMerge and when should you use it?](#56-what-is-notmerge-and-when-should-you-use-it)
- [57: What is replaceMerge and how is it different from notMerge?](#57-what-is-replacemerge-and-how-is-it-different-from-notmerge)
- [58: Why should series have an id, and how does it help updates?](#58-why-should-series-have-an-id-and-how-does-it-help-updates)
- [59: What does lazyUpdate do?](#59-what-does-lazyupdate-do)
- [60: What does silent do in setOption?](#60-what-does-silent-do-in-setoption)
- [61: How do you animate between two data states?](#61-how-do-you-animate-between-two-data-states)
- [62: How do you update a series with new points without re-rendering all of it?](#62-how-do-you-update-a-series-with-new-points-without-re-rendering-all-of-it)
- [63: How do you handle events for only certain series or components?](#63-how-do-you-handle-events-for-only-certain-series-or-components)
- [64: How do you programmatically highlight, select, or show a tooltip?](#64-how-do-you-programmatically-highlight-select-or-show-a-tooltip)
- [65: How do you link several charts so that tooltips and zoom move together?](#65-how-do-you-link-several-charts-so-that-tooltips-and-zoom-move-together)
- [66: How do you register a custom theme?](#66-how-do-you-register-a-custom-theme)
- [67: How do you switch themes at runtime?](#67-how-do-you-switch-themes-at-runtime)
- [68: How does the v6 default theme differ from v5?](#68-how-does-the-v6-default-theme-differ-from-v5)
- [69: How do you set the locale and language of built-in text?](#69-how-do-you-set-the-locale-and-language-of-built-in-text)
- [70: How do you import only what you need to reduce bundle size?](#70-how-do-you-import-only-what-you-need-to-reduce-bundle-size)
- [71: What happens if I forget to register a component in the tree-shaken build?](#71-what-happens-if-i-forget-to-register-a-component-in-the-tree-shaken-build)
- [72: How do you type a TypeScript option with only the components you registered?](#72-how-do-you-type-a-typescript-option-with-only-the-components-you-registered)
- [73: How do you make a chart resize correctly inside a tab or a hidden panel?](#73-how-do-you-make-a-chart-resize-correctly-inside-a-tab-or-a-hidden-panel)
- [74: How do you lay out several charts on one page?](#74-how-do-you-lay-out-several-charts-on-one-page)
- [75: How do you draw several grids in one chart?](#75-how-do-you-draw-several-grids-in-one-chart)
- [76: How do you configure dataZoom so that it shows a window of data by default?](#76-how-do-you-configure-datazoom-so-that-it-shows-a-window-of-data-by-default)
- [77: How do you listen for zoom changes and save the zoom state?](#77-how-do-you-listen-for-zoom-changes-and-save-the-zoom-state)
- [78: What is large mode and when should you turn it on?](#78-what-is-large-mode-and-when-should-you-turn-it-on)
- [79: What is sampling and how does lttb help a line chart?](#79-what-is-sampling-and-how-does-lttb-help-a-line-chart)
- [80: What is progressive rendering?](#80-what-is-progressive-rendering)
- [81: How do you keep axis labels from overlapping?](#81-how-do-you-keep-axis-labels-from-overlapping)
- [82: How do you put HTML in a tooltip?](#82-how-do-you-put-html-in-a-tooltip)
- [83: Is it safe to use a user's label text in the chart?](#83-is-it-safe-to-use-a-users-label-text-in-the-chart)
- [84: How do you make the tooltip stay open so the user can select text in it?](#84-how-do-you-make-the-tooltip-stay-open-so-the-user-can-select-text-in-it)
- [85: How do you use the media option to adapt a chart to screen width?](#85-how-do-you-use-the-media-option-to-adapt-a-chart-to-screen-width)
- [86: How do you export a chart as SVG?](#86-how-do-you-export-a-chart-as-svg)
- [87: How do you make a canvas chart sharp on high-DPI screens?](#87-how-do-you-make-a-canvas-chart-sharp-on-high-dpi-screens)
- [88: What does useDirtyRect do?](#88-what-does-usedirtyrect-do)
- [89: How do you draw a candlestick chart?](#89-how-do-you-draw-a-candlestick-chart)
- [90: How do you draw a boxplot?](#90-how-do-you-draw-a-boxplot)
- [91: How do you draw a treemap or sunburst for hierarchical data?](#91-how-do-you-draw-a-treemap-or-sunburst-for-hierarchical-data)
- [92: How do you draw a Sankey diagram?](#92-how-do-you-draw-a-sankey-diagram)
- [93: How do you draw a network graph?](#93-how-do-you-draw-a-network-graph)
- [94: How do you draw a parallel coordinates chart?](#94-how-do-you-draw-a-parallel-coordinates-chart)
- [95: How do you show a map with GeoJSON?](#95-how-do-you-show-a-map-with-geojson)
- [96: How do you color a map by value?](#96-how-do-you-color-a-map-by-value)
- [97: What do the graphic and timeline components add?](#97-what-do-the-graphic-and-timeline-components-add)
- [98: How do you use the calendar coordinate system?](#98-how-do-you-use-the-calendar-coordinate-system)
- [99: How do you let users select points with a brush?](#99-how-do-you-let-users-select-points-with-a-brush)
- [100: How do you show mark areas and bands on a chart?](#100-how-do-you-show-mark-areas-and-bands-on-a-chart)

### Advanced Questions (101-150)

- [101: What happens inside ECharts when setOption is called?](#101-what-happens-inside-echarts-when-setoption-is-called)
- [102: What is zrender and how does ECharts use it?](#102-what-is-zrender-and-how-does-echarts-use-it)
- [103: What is the difference between a component model and a component view?](#103-what-is-the-difference-between-a-component-model-and-a-component-view)
- [104: How do you create a custom series with registerCustomSeries?](#104-how-do-you-create-a-custom-series-with-registercustomseries)
- [105: What do the api helpers in renderItem do?](#105-what-do-the-api-helpers-in-renderitem-do)
- [106: How do you keep custom series fast with many items?](#106-how-do-you-keep-custom-series-fast-with-many-items)
- [107: What are preprocessors, processors, visuals, and layouts?](#107-what-are-preprocessors-processors-visuals-and-layouts)
- [108: What is registerAction and when do you write one?](#108-what-is-registeraction-and-when-do-you-write-one)
- [109: What is the cost of the default tooltip on a chart with many series?](#109-what-is-the-cost-of-the-default-tooltip-on-a-chart-with-many-series)
- [110: How does ECharts work on the server (SSR)?](#110-how-does-echarts-work-on-the-server-ssr)
- [111: How do you hydrate a server-rendered chart on the client?](#111-how-do-you-hydrate-a-server-rendered-chart-on-the-client)
- [112: What is the difference between chart events and zrender events?](#112-what-is-the-difference-between-chart-events-and-zrender-events)
- [113: How do you convert between pixel positions and data values?](#113-how-do-you-convert-between-pixel-positions-and-data-values)
- [114: How do you find a memory leak caused by charts?](#114-how-do-you-find-a-memory-leak-caused-by-charts)
- [115: Can ECharts run its layout in a Web Worker?](#115-can-echarts-run-its-layout-in-a-web-worker)
- [116: How does large mode differ internally from the normal line or bar path?](#116-how-does-large-mode-differ-internally-from-the-normal-line-or-bar-path)
- [117: How does the dirty rectangle optimization interact with animations?](#117-how-does-the-dirty-rectangle-optimization-interact-with-animations)
- [118: What is the v6 axis break feature?](#118-what-is-the-v6-axis-break-feature)
- [119: What is the v6 matrix coordinate system?](#119-what-is-the-v6-matrix-coordinate-system)
- [120: What does the v6 scatter jitter option do?](#120-what-does-the-v6-scatter-jitter-option-do)
- [121: What is the universal transition feature?](#121-what-is-the-universal-transition-feature)
- [122: How do rich text labels behave in v6?](#122-how-do-rich-text-labels-behave-in-v6)
- [123: How do you migrate an existing chart from v5 to v6?](#123-how-do-you-migrate-an-existing-chart-from-v5-to-v6)
- [124: Why might a v6 chart differ in size even though the option did not change?](#124-why-might-a-v6-chart-differ-in-size-even-though-the-option-did-not-change)
- [125: How do you handle a chart that is initialized before its data is ready?](#125-how-do-you-handle-a-chart-that-is-initialized-before-its-data-is-ready)
- [126: How do you unit test a chart component that uses ECharts?](#126-how-do-you-unit-test-a-chart-component-that-uses-echarts)
- [127: How do you test the rendered output of a chart?](#127-how-do-you-test-the-rendered-output-of-a-chart)
- [128: How do you make an ECharts chart accessible beyond the aria option?](#128-how-do-you-make-an-echarts-chart-accessible-beyond-the-aria-option)
- [129: How do you control the bundle size of ECharts in a production app?](#129-how-do-you-control-the-bundle-size-of-echarts-in-a-production-app)
- [130: How do you design a real-time chart that receives a stream of points?](#130-how-do-you-design-a-real-time-chart-that-receives-a-stream-of-points)
- [131: When should you choose ECharts over Chart.js, Highcharts, Plotly, D3, or uPlot?](#131-when-should-you-choose-echarts-over-chartjs-highcharts-plotly-d3-or-uplot)
- [132: What are the licensing points to check before you adopt ECharts?](#132-what-are-the-licensing-points-to-check-before-you-adopt-echarts)
- [133: When is ECharts the wrong choice?](#133-when-is-echarts-the-wrong-choice)
- [134: How do you format numbers and dates in labels for different locales?](#134-how-do-you-format-numbers-and-dates-in-labels-for-different-locales)
- [135: How do time zones affect a time axis?](#135-how-do-time-zones-affect-a-time-axis)
- [136: How do you print a chart?](#136-how-do-you-print-a-chart)
- [137: How do you export a chart to PDF?](#137-how-do-you-export-a-chart-to-pdf)
- [138: How many charts can one page run?](#138-how-many-charts-can-one-page-run)
- [139: Why does my chart keep the old data after I call setOption?](#139-why-does-my-chart-keep-the-old-data-after-i-call-setoption)
- [140: Why does my legend selection reset after an update?](#140-why-does-my-legend-selection-reset-after-an-update)
- [141: Why is the tooltip in the wrong place inside a scrolled container?](#141-why-is-the-tooltip-in-the-wrong-place-inside-a-scrolled-container)
- [142: Why is my chart blank in production but fine in development?](#142-why-is-my-chart-blank-in-production-but-fine-in-development)
- [143: How do you build 3D charts with ECharts?](#143-how-do-you-build-3d-charts-with-echarts)
- [144: How do you keep chart colors consistent between light and dark modes?](#144-how-do-you-keep-chart-colors-consistent-between-light-and-dark-modes)
- [145: When should you use the SVG renderer instead of canvas?](#145-when-should-you-use-the-svg-renderer-instead-of-canvas)
- [146: How do you build a reusable chart component on top of ECharts?](#146-how-do-you-build-a-reusable-chart-component-on-top-of-echarts)
- [147: How do you wrap ECharts for React?](#147-how-do-you-wrap-echarts-for-react)
- [148: How do you handle chart data that arrives in a different shape from the API?](#148-how-do-you-handle-chart-data-that-arrives-in-a-different-shape-from-the-api)
- [149: How do you protect a dashboard from invalid or hostile data reaching the chart?](#149-how-do-you-protect-a-dashboard-from-invalid-or-hostile-data-reaching-the-chart)
- [150: What would you check first if a dashboard with ECharts feels slow?](#150-what-would-you-check-first-if-a-dashboard-with-echarts-feels-slow)

---

# Easy Questions (1-50)

## 1: What is Apache ECharts?

Apache ECharts is a free, open-source charting and visualization library for the browser. You describe a chart as a plain JavaScript object (an "option"), and ECharts draws it on a canvas or as SVG. It supports common chart types (line, bar, pie, scatter, and others), maps, and custom drawing, and it runs without any UI framework. The current major version is 6, and the answers here target `echarts` 6.1.0.

## 2: Who maintains ECharts and under what license?

ECharts is an Apache Software Foundation top-level project, released under the Apache License 2.0. That license allows commercial use, modification, and redistribution, with the usual notice and attribution requirements. Check the `LICENSE` and `NOTICE` files in the package if your legal team asks for details.

## 3: How do you add ECharts to a plain HTML page?

Include the built script from a CDN or your own static files, then give `echarts.init` a DOM element that has a width and height. The chart fills that element.

```html
<div id="sales" style="width: 600px; height: 400px;"></div>
<script src="https://cdn.jsdelivr.net/npm/echarts@6/dist/echarts.min.js"></script>
<script>
  const chart = echarts.init(document.getElementById("sales"));
  chart.setOption({
    xAxis: { type: "category", data: ["Mon", "Tue", "Wed"] },
    yAxis: { type: "value" },
    series: [{ type: "bar", data: [120, 200, 150] }],
  });
</script>
```

## 4: How do you install ECharts from npm and use it in TypeScript?

Install the package with `npm install echarts`. The package ships its own type declarations, so no `@types` package is needed. The simplest option is to import everything from the main entry, which registers every chart and component. For smaller bundles, see the tree-shaking question later in this file.

```ts
import * as echarts from "echarts";
import type { EChartsOption } from "echarts";

const el = document.getElementById("chart") as HTMLDivElement;
const chart = echarts.init(el);

const option: EChartsOption = {
  xAxis: { type: "category", data: ["A", "B", "C"] },
  yAxis: { type: "value" },
  series: [{ type: "line", data: [5, 20, 36] }],
};

chart.setOption(option);
```

## 5: What does echarts.init do?

`echarts.init(dom, theme?, opts?)` creates a chart instance bound to a DOM element and returns it. The optional second argument is a theme name or theme object. The third argument takes init options such as `renderer` ('canvas' or 'svg'), `devicePixelRatio`, `width`, `height`, `locale`, `ssr`, and `useDirtyRect`. The element must have a size, or you must pass `width` and `height`. An instance is attached to its element, so calling `init` twice on the same element returns the existing instance from `echarts.getInstanceByDom`.

## 6: What is the option object and what does setOption do?

The option is a plain object that describes everything about the chart: axes, series, legend, tooltip, and so on. `chart.setOption(option)` applies it and renders the result. Calling `setOption` again does not start from scratch by default. It merges the new option into the previous one, which is why you can update one part of a chart without repeating the rest.

## 7: What are the core parts of a basic option?

The most common top-level keys are `xAxis`, `yAxis`, `series`, `legend`, `tooltip`, `title`, `grid`, and `dataZoom`. Axes define the coordinate system (`category`, `value`, `time`, `log`). Series hold the data and the chart type. Most other keys are optional decorations that you add only when needed.

```ts
chart.setOption({
  title: { text: "Monthly revenue" },
  tooltip: { trigger: "axis" },
  legend: { data: ["Revenue"] },
  xAxis: { type: "category", data: ["Jan", "Feb", "Mar"] },
  yAxis: { type: "value" },
  series: [{ name: "Revenue", type: "bar", data: [10, 14, 9] }],
});
```

## 8: What is a series and how does its type field work?

A series is one set of data drawn with one chart type. The `type` field selects the chart: `'line'`, `'bar'`, `'pie'`, `'scatter'`, `'radar'`, `'heatmap'`, and so on. One chart can contain several series of different types, such as a bar series and a line series on the same axes. Each series can also set its own `name`, `data`, `label`, and `itemStyle`.

## 9: Which series types does ECharts provide?

ECharts 6 provides a wide set of series types. The common ones are `line`, `bar`, `pie`, `scatter`, `effectScatter`, `radar`, `heatmap`, `boxplot`, `candlestick`, `gauge`, `funnel`, `sankey`, `graph`, `tree`, `treemap`, `sunburst`, `parallel`, `themeRiver`, `map`, `lines`, and `custom`. Newer additions include `chord` and the new `matrix` coordinate system. Check the chart list in the official docs before you assume a type exists, because the list grows between versions.

## 10: What is the difference between the canvas and SVG renderers?

Canvas is the default renderer. It draws every shape as pixels, which makes it fast for large numbers of elements. SVG keeps each shape as a DOM node, which gives sharp output at any zoom level, makes exporting to SVG easy, and makes individual elements selectable with CSS and standard DOM tools. SVG becomes slow with thousands of elements. Choose it with `echarts.init(el, null, { renderer: 'svg' })`.

## 11: How do you make a chart resize with its container?

Call `chart.resize()` whenever the container changes size. A `ResizeObserver` is the most reliable way to detect this, because it also catches layout changes that do not fire a window resize event. Use `chart.resize({ animation: { duration: 0 } })` if you do not want a visible animation on each resize.

```ts
const chart = echarts.init(el);
const observer = new ResizeObserver(() => chart.resize());
observer.observe(el);

// later, on teardown:
observer.disconnect();
chart.dispose();
```

## 12: Why does my chart render with no height, and how do you fix it?

ECharts reads the size of its container when it initializes. If the element has no height (for example, a `div` whose height depends on its children, which are empty), the chart renders as a 0-pixel strip or nothing. Give the container an explicit height, or pass `height` in the init options. In a flex or grid layout, make sure the chart's parent has a definite height too.

## 13: How do you enable the tooltip?

Add a `tooltip` key to the option. The `trigger` field decides what activates it: `'item'` shows the data point under the pointer, and `'axis'` shows all series values at the same x position. A plain `tooltip: {}` is enough to get the default behavior.

```ts
chart.setOption({
  tooltip: { trigger: "axis" },
  xAxis: { type: "category", data: ["Q1", "Q2", "Q3"] },
  yAxis: { type: "value" },
  series: [
    { name: "Plan", type: "line", data: [10, 12, 14] },
    { name: "Actual", type: "line", data: [9, 13, 15] },
  ],
});
```

## 14: How do you add a legend and control which series it shows?

Add a `legend` key. By default it lists every series by its `name`. Use `legend.data` to choose which entries appear, and `legend.selected` to set which ones start hidden. Clicking a legend entry toggles that series, and the state is kept while the chart is open.

```ts
chart.setOption({
  legend: {
    data: ["Plan", "Actual"],
    selected: { Actual: false }, // starts hidden
  },
  series: [
    { name: "Plan", type: "line", data: [10, 12, 14] },
    { name: "Actual", type: "line", data: [9, 13, 15] },
  ],
});
```

## 15: How do you add a title and subtitle?

Use the `title` key. `text` is the main title and `subtext` is the smaller line below it. Position it with `left`, `top`, or `textAlign`. Keep titles short, because the built-in layout does not wrap long titles automatically.

```ts
chart.setOption({
  title: {
    text: "Traffic by channel",
    subtext: "Last 30 days",
    left: "center",
  },
});
```

## 16: What does dataZoom do?

`dataZoom` lets users zoom and pan along one or more axes, so a dense series can be explored without rendering everything at once. The `inside` type responds to mouse wheel and drag gestures on the plot. The `slider` type adds a scrollbar below the chart. You can use both together by giving each an `id` and listing them in the `dataZoom` array.

```ts
chart.setOption({
  xAxis: { type: "category", data: days },
  yAxis: { type: "value" },
  dataZoom: [{ type: "inside" }, { type: "slider" }],
  series: [{ type: "line", data: values }],
});
```

## 17: How do you show a loading indicator?

Call `chart.showLoading()` before data arrives and `chart.hideLoading()` when it is ready. You can pass options such as `{ text: 'Loading', color: '#5470c6', maskColor: 'rgba(255,255,255,0.8)' }`. The indicator is drawn by the chart itself, so you do not need your own spinner over the container.

```ts
chart.showLoading({ text: "Loading" });
const res = await fetch("/api/revenue");
const rows = await res.json();
chart.hideLoading();
chart.setOption({ series: [{ type: "bar", data: rows }] });
```

## 18: How do you draw a bar chart with category labels?

Use a `category` x axis with a `data` array of labels, and give the bar series a `data` array of values in the same order. Each index in the series maps to the same index in the axis labels. For horizontal bars, swap the axis types so the `yAxis` is the category axis.

```ts
chart.setOption({
  xAxis: { type: "category", data: ["Apples", "Pears", "Plums"] },
  yAxis: { type: "value" },
  series: [{ type: "bar", data: [32, 18, 25] }],
});
```

## 19: How do you create a pie chart?

Set the series `type` to `'pie'` and give it a `data` array of `{ name, value }` objects. No axes are needed. Use `radius: ['40%', '70%']` for a donut and `label` to show names and percentages.

```ts
chart.setOption({
  tooltip: { trigger: "item" },
  series: [
    {
      type: "pie",
      radius: ["40%", "70%"],
      data: [
        { name: "Search", value: 1048 },
        { name: "Direct", value: 735 },
        { name: "Email", value: 580 },
      ],
      label: { formatter: "{b}: {d}%" },
    },
  ],
});
```

## 20: How do you draw a smooth line with an area fill?

Set `smooth: true` on a line series and add `areaStyle` to fill the space under it. The `areaStyle` object accepts a color or a gradient, and `opacity` controls how strong the fill looks.

```ts
chart.setOption({
  xAxis: { type: "category", boundaryGap: false, data: months },
  yAxis: { type: "value" },
  series: [
    {
      type: "line",
      smooth: true,
      areaStyle: { opacity: 0.3 },
      data: values,
    },
  ],
});
```

## 21: What are the axis types and when do you use each?

`category` is for discrete labels such as names or weekdays. `value` is for continuous numbers. `time` is for timestamps, and it formats ticks as dates automatically. `log` is for values that span several orders of magnitude. Choosing the right type matters because a line on a `category` axis is spaced evenly regardless of the real gaps between values.

## 22: How do you format axis labels and tooltips?

Use an `axisLabel.formatter` for the axis, and a `tooltip.valueFormatter` (or a tooltip `formatter`) for the popup. A string formatter can use placeholders, and a function receives the raw values and returns a string.

```ts
chart.setOption({
  yAxis: {
    type: "value",
    axisLabel: { formatter: (value: number) => `$${value.toLocaleString()}` },
  },
  tooltip: {
    trigger: "axis",
    valueFormatter: (value) => `$${Number(value).toFixed(2)}`,
  },
});
```

## 23: What placeholders can string formatters use?

In string formatters, `{a}` is the series name, `{b}` is the data item name (the category or pie slice label), `{c}` is the value, and `{d}` is the percentage, which is available for pie charts. Wrap them in braces, for example `'{b}: {c}'`. For more control, use a function formatter, which receives a params object with fields such as `seriesName`, `name`, `value`, and `dataIndex`.

## 24: How do you set colors for a chart?

Set the global `color` array, which is the palette that series take turns using. Set `itemStyle.color` on a series to color all its items, or on a single data item to color just that one. Explicit colors always win over the palette.

```ts
chart.setOption({
  color: ["#5470c6", "#91cc75", "#fac858"],
  series: [
    {
      type: "bar",
      data: [
        { value: 120, itemStyle: { color: "#ee6666" } }, // only this bar is red
        150,
        90,
      ],
    },
  ],
});
```

## 25: How do you add a mark point or mark line?

Use `markPoint` to label specific points, such as a maximum, and `markLine` to draw reference lines, such as an average. Both are attached to a series and use `type` values like `'max'`, `'min'`, and `'average'`, or explicit coordinates.

```ts
chart.setOption({
  series: [
    {
      type: "line",
      data: [10, 40, 25, 60],
      markPoint: { data: [{ type: "max", name: "Peak" }] },
      markLine: { data: [{ type: "average", name: "Mean" }] },
    },
  ],
});
```

## 26: How do you turn off or tune animations?

Animations are on by default. Set `animation: false` to disable them everywhere. Use `animationDuration` and `animationEasing` for the initial draw, and `animationDurationUpdate` and `animationEasingUpdate` for later `setOption` calls. Turn them off for large datasets, because the animation cost grows with the number of elements.

```ts
chart.setOption({
  animation: true,
  animationDuration: 600,
  animationDurationUpdate: 300,
  animationEasing: "cubicOut",
});
```

## 27: What is the visualMap component?

`visualMap` maps data values to visual properties such as color, size, or opacity. A continuous `visualMap` draws a gradient bar, and a `piecewise` one groups values into ranges. Heatmaps and choropleth maps depend on it. Set `min` and `max` explicitly so the scale does not change as data updates.

```ts
chart.setOption({
  visualMap: {
    min: 0,
    max: 100,
    calculable: true,
    inRange: { color: ["#e0f3f8", "#005a8c"] },
  },
  series: [{ type: "scatter", data: points }],
});
```

## 28: How do you build a heatmap?

Use a `heatmap` series with `[x, y, value]` triples. Add a `visualMap` so the value maps to a color, and use `category` axes for both x and y. The heatmap is a good choice when you have a two-dimensional grid of numbers.

```ts
const hours = ["12a", "1a", "2a", "3a"];
const days = ["Mon", "Tue", "Wed"];
chart.setOption({
  xAxis: { type: "category", data: hours },
  yAxis: { type: "category", data: days },
  visualMap: {
    min: 0,
    max: 10,
    calculable: true,
    orient: "horizontal",
    left: "center",
    bottom: 0,
  },
  series: [
    {
      type: "heatmap",
      data: [
        [0, 0, 5],
        [1, 0, 1],
        [2, 1, 8],
      ],
    },
  ],
});
```

## 29: How do you create a scatter chart?

Use a `scatter` series with `[x, y]` pairs on two `value` axes. Add `symbolSize` to size each point, and a `tooltip` to show details. Scatter charts with many points should use `large: true`, covered later in this file.

```ts
chart.setOption({
  xAxis: { type: "value", name: "Height (cm)" },
  yAxis: { type: "value", name: "Weight (kg)" },
  tooltip: { trigger: "item" },
  series: [
    {
      type: "scatter",
      symbolSize: 10,
      data: [
        [170, 65],
        [182, 80],
        [158, 52],
      ],
    },
  ],
});
```

## 30: How do you stack bars?

Give the bar series that should stack the same `stack` name. Stacked series add up along the value axis in the order they appear. Use the same trick for stacked areas on line series.

```ts
chart.setOption({
  xAxis: { type: "category", data: ["Jan", "Feb"] },
  yAxis: { type: "value" },
  series: [
    { name: "Web", type: "bar", stack: "total", data: [30, 40] },
    { name: "App", type: "bar", stack: "total", data: [20, 10] },
  ],
});
```

## 31: How do you create a radar chart?

Define the axes with a `radar` component, which lists each indicator with a name and a max value. Then add a `radar` series whose `data` holds one array of values per shape. Each value is read against its indicator's max.

```ts
chart.setOption({
  radar: {
    indicator: [
      { name: "Speed", max: 100 },
      { name: "Power", max: 100 },
      { name: "Range", max: 100 },
    ],
  },
  series: [{ type: "radar", data: [{ name: "Model A", value: [80, 60, 70] }] }],
});
```

## 32: How do you create a gauge?

Use a `gauge` series. Its `data` holds one value, and `min` and `max` set the scale. The `detail` option controls how the number is displayed.

```ts
chart.setOption({
  series: [
    {
      type: "gauge",
      min: 0,
      max: 100,
      progress: { show: true },
      data: [{ value: 72, name: "CPU" }],
      detail: { formatter: "{value}%" },
    },
  ],
});
```

## 33: What is the tooltip trigger difference between item and axis?

`trigger: 'item'` shows the tooltip for the single data point the pointer is over. It suits scatter, pie, and map charts. `trigger: 'axis'` shows the values of every series at the same x position, which suits time series because users can compare several lines at one moment. `trigger: 'none'` turns the tooltip off.

## 34: How do you set the time axis format?

Use a `time` axis and pass timestamps in milliseconds, or ISO strings that `Date` can parse. Format the labels with `axisLabel.formatter`, which accepts a string template such as `'{yyyy}-{MM}-{dd}'`. Data must be sorted by time for lines to draw correctly.

```ts
chart.setOption({
  xAxis: {
    type: "time",
    axisLabel: { formatter: "{MM}/{dd}" },
  },
  yAxis: { type: "value" },
  series: [
    {
      type: "line",
      data: [
        [Date.parse("2026-01-01"), 10],
        [Date.parse("2026-01-02"), 14],
      ],
    },
  ],
});
```

## 35: How do you move the legend to the bottom or change its orientation?

Set `legend.bottom` (or `top`, `left`, `right`) to position it, and `legend.orient` to `'vertical'` or `'horizontal'`. Remember that ECharts 6 moved the default legend position of its default theme to the bottom, so set it explicitly if your layout depends on it.

```ts
chart.setOption({
  legend: { bottom: 0, orient: "horizontal" },
  grid: { bottom: 60 }, // leave room so the legend does not overlap the axis
});
```

## 36: How do you read the current option from a chart?

`chart.getOption()` returns the fully merged option that the chart currently uses, including defaults that ECharts filled in. It is useful for debugging a merge problem. The returned object is a snapshot, so editing it does not change the chart. Call `setOption` to change the chart.

## 37: How do you attach a click handler to a chart?

Call `chart.on('click', handler)`. The handler receives a params object with `componentType`, `seriesIndex`, `seriesName`, `name`, `dataIndex`, `data`, and `value`. Remove the handler with `chart.off('click', handler)` when the chart is no longer shown.

```ts
function onClick(params: echarts.ECElementEvent) {
  console.log(params.seriesName, params.name, params.value);
}

chart.on("click", onClick);
// cleanup:
chart.off("click", onClick);
```

## 38: How do you export a chart as an image?

Call `chart.getDataURL({ type: 'png', pixelRatio: 2, backgroundColor: '#fff' })` to get a data URL you can download or upload. `type` can be `'png'` or `'jpeg'` for a canvas chart. For an SVG chart, `renderToSVGString` (covered in a later question) produces markup instead. The `pixelRatio` option makes the image sharper on high-density screens.

```ts
const url = chart.getDataURL({
  type: "png",
  pixelRatio: 2,
  backgroundColor: "#fff",
});
const link = document.createElement("a");
link.href = url;
link.download = "chart.png";
link.click();
```

## 39: What is the toolbox component?

`toolbox` adds buttons to the chart, such as save as image, data view, zoom, restore, and magic type (switching between line and bar). Each button is a feature. The features are only available if their code is included in the build, which matters when you import ECharts with tree-shaking.

```ts
chart.setOption({
  toolbox: {
    feature: {
      saveAsImage: {},
      dataView: { readOnly: true },
      restore: {},
    },
  },
});
```

## 40: What is the difference between clear and dispose?

`chart.clear()` removes all options and drawn content but keeps the instance, so you can call `setOption` again on the same element. `chart.dispose()` destroys the instance, frees its listeners and memory, and detaches it from the DOM element. After `dispose`, calling any method on that chart is an error, so you must call `echarts.init` again to get a new one.

## 41: How do you dispose of a chart in a single-page app?

Call `chart.dispose()` when the component that owns the chart unmounts, and disconnect any `ResizeObserver` you created. Forgetting this is the most common cause of memory growth in ECharts apps, because each chart keeps its listeners, timers, and animation frames alive until it is disposed.

```ts
// Vanilla JS teardown
observer.disconnect();
chart.off("click");
chart.dispose();
```

## 42: How do you show or hide the axis gridlines?

Set `splitLine.show` on the axis. Use `false` to hide the horizontal or vertical lines, or style them with `lineStyle` for a dashed look. The `splitArea` option shades alternate bands between gridlines.

```ts
chart.setOption({
  yAxis: {
    type: "value",
    splitLine: { show: true, lineStyle: { type: "dashed", color: "#ddd" } },
  },
  xAxis: {
    type: "category",
    data: ["A", "B"],
    splitLine: { show: false },
  },
});
```

## 43: What does the grid component control?

`grid` sets the plotting rectangle inside the chart area: its `left`, `right`, `top`, and `bottom` margins. Axis labels are drawn outside the grid, so a grid with small margins can clip labels. Set `containLabel: true` to make ECharts shrink the plot so the labels fit inside the chart area. Multiple grids let you draw several charts in one canvas.

```ts
chart.setOption({
  grid: { left: "3%", right: "4%", bottom: "3%", containLabel: true },
  xAxis: { type: "category", data: labels },
  yAxis: { type: "value" },
  series: [{ type: "bar", data: values }],
});
```

## 44: How do you style the axis labels and lines?

Use `axisLine` to style the axis line, `axisTick` for tick marks, and `axisLabel` for the text. Set `axisLabel.rotate` to tilt long category labels, and `axisLabel.interval` to show every nth label. Rotating and skipping labels is often better than making the chart wider.

```ts
chart.setOption({
  xAxis: {
    type: "category",
    data: longLabels,
    axisLabel: { rotate: 30, interval: 0 },
    axisLine: { lineStyle: { color: "#999" } },
  },
});
```

## 45: How do you set the background and default font?

Set `backgroundColor` at the top of the option for the chart background. Set `textStyle` for the default font family, size, and color used by all text. Per-component styles, such as `title.textStyle`, override the default for that component.

```ts
chart.setOption({
  backgroundColor: "#ffffff",
  textStyle: { fontFamily: "Inter, sans-serif", fontSize: 12, color: "#333" },
});
```

## 46: How do you add a second y axis?

Define two entries in the `yAxis` array, and point each series at one of them with `yAxisIndex`. Each axis can have its own `type`, `name`, and scale. Use this when two series share an x axis but have different units.

```ts
chart.setOption({
  xAxis: { type: "category", data: ["Jan", "Feb", "Mar"] },
  yAxis: [
    { type: "value", name: "Revenue ($)" },
    { type: "value", name: "Orders" },
  ],
  series: [
    { name: "Revenue", type: "bar", yAxisIndex: 0, data: [100, 130, 90] },
    { name: "Orders", type: "line", yAxisIndex: 1, data: [12, 15, 9] },
  ],
});
```

## 47: How do you make a chart accessible to screen reader users?

Turn on the `aria` option. With `aria.enabled: true`, ECharts adds a text description of the chart to the DOM for assistive technology. `aria.decal.show: true` adds patterns to each series so that chart types can be told apart without relying on color alone. Also give the chart a title and axis names, because the generated description uses them.

```ts
chart.setOption({
  aria: {
    enabled: true,
    decal: { show: true },
  },
  title: { text: "Quarterly sales by region" },
});
```

## 48: What is the difference between a series name and a data item name?

The series `name` labels the whole series, and it appears in the legend and tooltip as `{a}`. A data item `name` labels one point or slice, and it appears as `{b}`. For a pie chart, the item name is the slice label, which is why it is the key you use with `legend.data`.

## 49: Why do my series values not show when the data is an object?

ECharts reads object data by the dimension names it expects. A line or bar with objects needs `value` or the named dimensions, such as `{ name: 'Mon', value: 10 }`. If you pass plain objects with other key names, the series has no numbers to plot. For tabular data, use the `dataset` option instead, which is covered in the next part.

## 50: How do you check which chart is attached to a DOM element?

Use `echarts.getInstanceByDom(el)`. It returns the instance created by `echarts.init` on that element, or `undefined` if none exists. This helps when a component re-renders and you want to reuse or dispose the existing chart rather than creating a second one on the same element.

```ts
const existing = echarts.getInstanceByDom(el);
if (existing) {
  existing.dispose();
}
const chart = echarts.init(el);
```

# Moderate Questions (51-100)

## 51: What is the dataset option and why use it?

`dataset` holds your data once as a table, either as an array of rows or as an array of columns, and each series reads from it. This lets several series share one data source, and it lets you change the data in one place. Set `dataset: { source: rows }` and give the series a `datasetIndex` (default `0`). The first row is treated as dimension names when rows are objects, or the first array row is treated as headers when rows are arrays.

```ts
const rows = [
  ["product", "2024", "2025"],
  ["Matcha", 43.3, 85.8],
  ["Milk", 83.1, 73.4],
  ["Cheese", 86.4, 65.2],
];

chart.setOption({
  legend: {},
  tooltip: {},
  dataset: { source: rows },
  xAxis: { type: "category" },
  yAxis: {},
  series: [{ type: "bar" }, { type: "bar" }],
});
```

## 52: What does encode do in a series?

`encode` maps dataset dimensions to the chart's roles. `encode.x` and `encode.y` pick which columns go on the axes, and `encode.tooltip` picks what the tooltip shows. You can refer to columns by name or by index. With `encode`, you can draw the same table as different series without copying data.

```ts
const dataset = {
  source: [
    { month: "Jan", revenue: 120, cost: 80 },
    { month: "Feb", revenue: 150, cost: 95 },
  ],
};

chart.setOption({
  dataset,
  xAxis: { type: "category" },
  yAxis: { type: "value" },
  series: [
    { type: "line", encode: { x: "month", y: "revenue" } },
    { type: "line", encode: { x: "month", y: "cost" } },
  ],
});
```

## 53: What is seriesLayoutBy and when do you change it?

`seriesLayoutBy` decides whether each series reads the dataset by `'column'` (the default) or by `'row'`. Column layout means each column is one dimension, and rows are records. Row layout means each row of the source is one series, which suits data that is already stored by series. Pick the layout that matches the shape of your source array, or the encode indexes will point at the wrong values.

## 54: How do you filter or sort data with the transform option?

Use the `transform` option on a dataset, with a `type` such as `'filter'` or `'sort'`. Transforms run before the series reads the data, so the chart shows only the filtered rows and the original array is untouched. The built-in `filter` and `sort` transforms are registered by the `TransformComponent`, exported from `echarts/components`, so install it with `echarts.use` when you use the tree-shaken build. The boxplot chart registers its own `boxplot` transform. Other transform types come from extensions, and `registerTransform` lets you write your own. For statistical transforms, the separate `echarts-stat` project provides them under its namespace.

```ts
import * as echarts from "echarts/core";
import { TransformComponent } from "echarts/components";

echarts.use([TransformComponent]);

chart.setOption({
  dataset: [
    { source: allRows },
    {
      transform: {
        type: "filter",
        config: { dimension: "region", "=": "EU" },
      },
    },
  ],
  xAxis: { type: "category" },
  yAxis: { type: "value" },
  series: [
    { type: "bar", datasetIndex: 1, encode: { x: "month", y: "revenue" } },
  ],
});
```

## 55: How does setOption merge a new option with the old one?

By default `setOption` merges objects recursively. Keys you omit keep their old values. Arrays are merged by index, so `series[0]` in the new option replaces the old `series[0]`. This is convenient for small updates, but it causes surprises when you remove an item from an array and the old item stays behind. Know this rule before you write any update code.

```ts
chart.setOption({ title: { text: "Old" }, series: [{ data: [1, 2] }] });
// Only the title text and series data change. The series type is kept.
chart.setOption({ title: { text: "New" }, series: [{ data: [3, 4, 5] }] });
```

## 56: What is notMerge and when should you use it?

`chart.setOption(option, { notMerge: true })` discards the previous option and applies the new one from scratch. Use it when the shape of the chart changes a lot, for example when the set of series or axes is different between two states. It is slower than a merge because everything is recomputed, but it avoids stale settings sticking around.

```ts
chart.setOption(newOption, { notMerge: true });
```

## 57: What is replaceMerge and how is it different from notMerge?

`replaceMerge` replaces only the listed component types and merges everything else. For example, `replaceMerge: ['series']` swaps the series array and keeps the axes and legend. This is useful when you want to change which series exist but keep the styling the user has already tweaked, such as a zoom level.

```ts
chart.setOption(
  { series: [{ type: "line", data: newValues }] },
  { replaceMerge: ["series"] },
);
```

## 58: Why should series have an id, and how does it help updates?

A series `id` lets ECharts match new series to old ones even when the array order or length changes. Without ids, matching falls back to index, so removing the first series makes every later series take the wrong animation and state. With ids, ECharts can animate each series from its old shape to its new one. Give stable ids to any series that will change over time.

```ts
chart.setOption({
  series: [
    { id: "rev", name: "Revenue", type: "bar", data: rev },
    { id: "cost", name: "Cost", type: "bar", data: cost },
  ],
});
```

## 59: What does lazyUpdate do?

`lazyUpdate: true` tells ECharts to defer the actual repaint until the next animation frame, rather than rendering immediately inside `setOption`. This helps when you call `setOption` many times in one tick, because ECharts can batch the work. It does not change the result, only when the pixels are drawn.

```ts
chart.setOption(partialOption, { lazyUpdate: true });
```

## 60: What does silent do in setOption?

`silent: true` suppresses the internal update-related events that would otherwise fire during the call. Use it only when you know nothing else listens to those events, for example in a bulk update. Do not use it to hide errors, because it does not catch them.

## 61: How do you animate between two data states?

Call `setOption` with new data and keep the series `id` stable. The default update animation morphs each bar or point from its old value to the new one. Use `animationDurationUpdate` and `animationEasingUpdate` to control the speed and curve. For a transition between two different series types (for example, bars turning into pie slices), install the `UniversalTransition` feature from `echarts/features` with `echarts.use`, then pass a `transition` option to `setOption`. Each `from` and `to` finder names the series by `seriesId` or `seriesIndex`, and requires a `dimension`.

```ts
import * as echarts from "echarts/core";
import { UniversalTransition } from "echarts/features";

echarts.use([UniversalTransition]);

chart.setOption(
  { series: [{ id: "pie", type: "pie", data: slices }] },
  {
    transition: {
      from: { seriesId: "bars", dimension: "x" },
      to: { seriesId: "pie", dimension: "x" },
    },
  },
);
```

## 62: How do you update a series with new points without re-rendering all of it?

Use `chart.appendData({ seriesIndex, data })` for series that support it, such as large-mode scatter and line charts. It adds points to the end of a series without rebuilding the existing ones, which suits logs and sensors. Use `setOption` with a full series array for anything else, and keep an array with a fixed maximum length so memory does not grow without bound.

```ts
chart.appendData({
  seriesIndex: 0,
  data: [[Date.now(), readSensor()]],
});
```

## 63: How do you handle events for only certain series or components?

Pass a query as the second argument to `chart.on`. The query is a string such as `'series.line'` or `'series.bar'`, or an object with `seriesName`, `seriesIndex`, or `dataIndex`. The handler then runs only for matching elements. This keeps handlers simple when a chart has many series.

```ts
chart.on("click", "series.bar", (params) => {
  console.log("Bar clicked:", params.name, params.value);
});

chart.on("click", { seriesName: "Revenue" }, (params) => {
  openDetail(params.dataIndex);
});
```

## 64: How do you programmatically highlight, select, or show a tooltip?

Use `chart.dispatchAction` with an action such as `'highlight'`, `'downplay'`, `'select'`, `'unselect'`, or `'showTip'`. Pass `seriesIndex` and `dataIndex` to target a point. This lets external UI, such as a table row, control the chart.

```ts
// Highlight point 3 of the first series and show its tooltip
chart.dispatchAction({ type: "highlight", seriesIndex: 0, dataIndex: 3 });
chart.dispatchAction({ type: "showTip", seriesIndex: 0, dataIndex: 3 });

// Clear them later
chart.dispatchAction({ type: "downplay", seriesIndex: 0, dataIndex: 3 });
chart.dispatchAction({ type: "hideTip" });
```

## 65: How do you link several charts so that tooltips and zoom move together?

Give each chart the same `group` name, then call `echarts.connect(groupName)`. Connected charts share tooltip, axis pointer, and data zoom actions. Call `echarts.disconnect(groupName)` to unlink them, and set `chart.group` to the group name before connecting.

```ts
const a = echarts.init(elA);
const b = echarts.init(elB);
a.group = "sales";
b.group = "sales";
echarts.connect("sales");
```

## 66: How do you register a custom theme?

Build a theme object with the colors and styles you want, then register it with `echarts.registerTheme(name, theme)`. Pass the name as the second argument to `echarts.init`. Themes should be registered once at app startup, before any chart is created with them.

```ts
echarts.registerTheme("brand", {
  color: ["#0b7285", "#f08c00", "#2b8a3e"],
  backgroundColor: "#fdfdfd",
  textStyle: { fontFamily: "Inter, sans-serif" },
});

const chart = echarts.init(el, "brand");
```

## 67: How do you switch themes at runtime?

ECharts 6 supports `chart.setTheme(name)` for changing the theme without disposing the chart. This is the clean way to implement a light and dark toggle. Pass a registered theme name, or a theme object, and the chart re-renders with the new colors.

```ts
const dark = echarts.init(el, "dark");
toggleButton.addEventListener("click", () => {
  dark.setTheme(isDark ? "light" : "dark");
});
```

## 68: How does the v6 default theme differ from v5?

ECharts 6 ships a redesigned default theme built on design tokens. Default colors, the legend position, and the sizes of some components changed. To keep the v5 look, import the v5 theme file and initialize with `'v5'`, or register a custom theme that copies only the v5 palette. Do this on purpose, because your screenshots and tests may break otherwise.

```ts
import "echarts/theme/v5.js";

const chart = echarts.init(el, "v5");
```

## 69: How do you set the locale and language of built-in text?

Import a language file from `echarts/i18n` for the locale you need, which registers it, then set the `locale` init option to the matching name. The locale controls default text such as the toolbox labels, the data view dialog, and the loading message. It does not translate your own titles or series names, which you still need to provide.

```ts
import * as echarts from "echarts";
import "echarts/i18n/langZH.js";

const chart = echarts.init(el, null, { locale: "ZH" });
chart.setOption({ title: { text: "Monthly sales" } }); // your text stays as you wrote it
```

## 70: How do you import only what you need to reduce bundle size?

Import from `echarts/core` and register only the charts, components, and renderers you use with `echarts.use([...])`. A typical import includes `LineChart` from `echarts/charts`, components such as `GridComponent` and `TooltipComponent` from `echarts/components`, and `CanvasRenderer` from `echarts/renderers`. A bundler then drops the rest. This can reduce the shipped code far below the full build.

```ts
import * as echarts from "echarts/core";
import { BarChart, LineChart } from "echarts/charts";
import {
  GridComponent,
  TooltipComponent,
  LegendComponent,
} from "echarts/components";
import { CanvasRenderer } from "echarts/renderers";

echarts.use([
  BarChart,
  LineChart,
  GridComponent,
  TooltipComponent,
  LegendComponent,
  CanvasRenderer,
]);
```

## 71: What happens if I forget to register a component in the tree-shaken build?

ECharts does not draw it, and the option you wrote has no effect. For example, if you use `title` but never registered `TitleComponent`, the title silently disappears. Other problems look similar, such as a missing `LabelLayout` or a missing feature used by the toolbox. When something is missing, compare the components in your option with the ones you passed to `use`.

## 72: How do you type a TypeScript option with only the components you registered?

Use `ComposeOption` to build an option type from the exact series and component option types you imported. The compiler then rejects options that use series or components you did not include. This keeps your code and your bundle in sync.

```ts
import * as echarts from "echarts/core";
import type {
  BarSeriesOption,
  LineSeriesOption,
  GridComponentOption,
  TooltipComponentOption,
} from "echarts";

type EChartsOption = echarts.ComposeOption<
  | BarSeriesOption
  | LineSeriesOption
  | GridComponentOption
  | TooltipComponentOption
>;

const option: EChartsOption = {
  xAxis: { type: "category", data: ["A", "B"] },
  yAxis: {},
  series: [{ type: "bar", data: [1, 2] }],
};
```

## 73: How do you make a chart resize correctly inside a tab or a hidden panel?

A chart initialized inside a hidden element (`display: none`) has a size of zero, so it draws nothing. Initialize it after the panel becomes visible, or call `chart.resize()` when the tab opens. A `ResizeObserver` on the container handles most cases, because it fires once the element gets a real size.

```ts
const observer = new ResizeObserver(([entry]) => {
  if (entry.contentRect.width > 0) {
    chart.resize();
  }
});
observer.observe(el);
```

## 74: How do you lay out several charts on one page?

Give each chart its own element with a fixed size, or use CSS grid to place them. Each instance is separate, so each one needs its own `resize` handling. Creating one chart per cell is simpler and easier to debug than one chart with several grids, which only pays off when the charts must share a single canvas or a single zoom state.

```ts
const charts = ["cpu", "memory", "disk"].map((id) => {
  const el = document.getElementById(id)!;
  const chart = echarts.init(el);
  new ResizeObserver(() => chart.resize()).observe(el);
  return chart;
});
```

## 75: How do you draw several grids in one chart?

Define an array of `grid` objects and point each axis and series at a grid with `gridIndex`. Each grid gets its own `xAxis` and `yAxis` pair, which lets you show, for example, two line charts stacked vertically in one canvas and sharing one tooltip.

```ts
chart.setOption({
  grid: [
    { top: 40, height: "35%" },
    { top: "55%", height: "35%" },
  ],
  xAxis: [
    { type: "category", data: days, gridIndex: 0 },
    { type: "category", data: days, gridIndex: 1 },
  ],
  yAxis: [
    { type: "value", gridIndex: 0 },
    { type: "value", gridIndex: 1 },
  ],
  series: [
    { type: "line", xAxisIndex: 0, yAxisIndex: 0, data: cpu },
    { type: "line", xAxisIndex: 1, yAxisIndex: 1, data: memory },
  ],
});
```

## 76: How do you configure dataZoom so that it shows a window of data by default?

Set `start` and `end` as percentages of the data range, or `startValue` and `endValue` as real values on the axis. The `filterMode` decides what happens to data outside the window: `'filter'` (the default) drops those points from the layout, which rescales the y axis to the visible window, while `'none'` keeps the scale fixed. Pick `'none'` when comparing windows and the y range must not jump.

```ts
chart.setOption({
  xAxis: { type: "time" },
  yAxis: { type: "value" },
  dataZoom: [
    {
      type: "inside",
      startValue: Date.parse("2026-01-01"),
      endValue: Date.parse("2026-02-01"),
      filterMode: "none",
    },
    {
      type: "slider",
      startValue: Date.parse("2026-01-01"),
      endValue: Date.parse("2026-02-01"),
      filterMode: "none",
    },
  ],
  series: [{ type: "line", data: points }],
});
```

## 77: How do you listen for zoom changes and save the zoom state?

ECharts fires a `datazoom` event with the new window. In the event handler, read `chart.getOption().dataZoom` or the event's `start` and `end`, and store them. Restore the state later by passing those values back into `dataZoom`. This is how you keep a user's zoom when the chart redraws.

```ts
let savedZoom = { start: 0, end: 100 };

chart.on("datazoom", (event: any) => {
  const batch = event.batch?.[0] ?? event;
  savedZoom = { start: batch.start, end: batch.end };
});

chart.setOption({ dataZoom: [{ type: "slider", ...savedZoom }] });
```

## 78: What is large mode and when should you turn it on?

`large: true` on a series tells ECharts to use an optimized drawing path for many points. It is enabled automatically above `largeThreshold` (default 2000 points), but you can set both values yourself. It works for line, bar, and scatter series. It trades a few features, such as per-point styling and some label options, for much faster drawing. Turn it on before you hit visible lag, not after.

```ts
chart.setOption({
  series: [
    {
      type: "scatter",
      large: true,
      largeThreshold: 2000,
      symbolSize: 2,
      data: points, // tens of thousands of [x, y] pairs
    },
  ],
});
```

## 79: What is sampling and how does lttb help a line chart?

`sampling` reduces the number of points drawn for a line series when the chart is too dense for the pixels available. `'lttb'` (Largest-Triangle-Three-Buckets) keeps the points that best preserve the shape of the line, so peaks and troughs survive. It is a good default for time series with far more points than screen width. It changes the drawn points, not the data, so tooltips still show the sampled values, which you should keep in mind for exact reporting.

```ts
chart.setOption({
  series: [
    {
      type: "line",
      sampling: "lttb",
      showSymbol: false,
      data: hundredThousandPoints,
    },
  ],
});
```

## 80: What is progressive rendering?

Progressive rendering draws a large series in chunks across several animation frames, so the page stays responsive while the chart fills in. Set `progressive` (points per frame) and `progressiveThreshold` (the point count above which it kicks in). It does not make the total work smaller, so it suits data you must show in full, while `large` and `sampling` suit cases where you can draw less.

```ts
chart.setOption({
  series: [
    {
      type: "scatter",
      progressive: 5000,
      progressiveThreshold: 50000,
      data: bigArray,
    },
  ],
});
```

## 81: How do you keep axis labels from overlapping?

Rotate or skip them with `axisLabel.rotate` and `axisLabel.interval`, and leave the layout to ECharts for the rest. ECharts 6 turned on overflow and overlap prevention by default, so most labels now fit without help. To switch that off, set `grid.outerBoundsMode: 'none'` or `nameMoveOverlap: false` on the axis, but only do this if you have a reason and you have checked the result.

```ts
chart.setOption({
  xAxis: {
    type: "category",
    data: months,
    axisLabel: { interval: "auto", rotate: 45 },
  },
});
```

## 82: How do you put HTML in a tooltip?

Return an HTML string from the tooltip `formatter`. ECharts inserts the string into the DOM as HTML, so any value you put in it must be escaped. The safe pattern is to escape data values that come from users, databases, or APIs before you build the string. Never build tooltip HTML from raw input without escaping, because that opens a cross-site scripting hole.

```ts
function escapeHtml(text: string): string {
  return text
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;");
}

chart.setOption({
  tooltip: {
    formatter: (params: any) => {
      const p = Array.isArray(params) ? params[0] : params;
      return `<strong>${escapeHtml(String(p.name))}</strong><br/>${escapeHtml(String(p.value))}`;
    },
  },
});
```

## 83: Is it safe to use a user's label text in the chart?

Treat chart text like HTML. Series names, category labels, and rich text can carry markup when you use an HTML-like formatter, so escape user text before it reaches any formatter. Values that are only numbers and plain strings used as `name` in the data are displayed as text on canvas, so the risk is mostly in HTML tooltips and in `formatter` functions that return markup. Keep one escape helper and use it everywhere you build HTML.

## 84: How do you make the tooltip stay open so the user can select text in it?

Set `tooltip.enterable: true`. With it, the pointer can move into the tooltip without it disappearing. That enables links and copy actions inside the tooltip. Keep the tooltip small and set `confine: true` so it stays inside the chart, because an enterable tooltip can cover other page content.

```ts
chart.setOption({
  tooltip: {
    enterable: true,
    confine: true,
    formatter: '<a href="/details/{b}">Details</a>',
  },
});
```

## 85: How do you use the media option to adapt a chart to screen width?

Use `baseOption` for the shared settings and a `media` array for overrides that apply when a condition matches. Each entry has a `query` such as `{ maxWidth: 600 }` and an `option` object with the changes. Pass the whole structure to `setOption`. The chart then switches configurations on resize without you writing a listener.

```ts
chart.setOption({
  baseOption: {
    title: { text: "Sales" },
    xAxis: { type: "category", data: days },
    yAxis: { type: "value" },
    series: [{ type: "bar", data: values }],
  },
  media: [
    {
      query: { maxWidth: 600 },
      option: {
        title: { show: false },
        xAxis: { axisLabel: { rotate: 45 } },
      },
    },
  ],
});
```

## 86: How do you export a chart as SVG?

Use an SVG chart by passing `renderer: 'svg'` to `init`, then call `chart.renderToSVGString()` to get the markup. A canvas chart cannot give you vector output, so choose SVG at init time if you will export vectors. The export keeps the chart's current layout and styles, and you can save it as a file or send it to a PDF pipeline.

```ts
const chart = echarts.init(el, null, { renderer: "svg" });
chart.setOption(option);
const svg = chart.renderToSVGString();
```

## 87: How do you make a canvas chart sharp on high-DPI screens?

Set `devicePixelRatio` in the init options if you need to override the browser's value, but the default is usually correct. The canvas is sized at the device pixel ratio, so a blurry chart usually means the element was resized with CSS instead of `chart.resize()`. Let ECharts size the canvas, and use CSS only to give the container its box.

```ts
const chart = echarts.init(el, null, {
  devicePixelRatio: window.devicePixelRatio,
});
```

## 88: What does useDirtyRect do?

`useDirtyRect: true` tells the canvas renderer to redraw only the part of the canvas that changed, instead of the full canvas on each frame. It helps when a small area updates often, such as a moving marker or a hover effect over a large chart. It can cost more when most of the chart changes every frame, so measure before you enable it.

```ts
const chart = echarts.init(el, null, { useDirtyRect: true });
```

## 89: How do you draw a candlestick chart?

Use a `candlestick` series whose `data` rows are `[open, close, lowest, highest]`. Use a `category` x axis for dates. Add a `dataZoom` so users can pan through history, because candlestick charts usually cover long periods.

```ts
chart.setOption({
  xAxis: { type: "category", data: dates },
  yAxis: { scale: true },
  dataZoom: [{ type: "inside" }, { type: "slider" }],
  series: [{ type: "candlestick", data: ohlc }], // ohlc rows: [open, close, low, high]
});
```

## 90: How do you draw a boxplot?

Use a `boxplot` series. Its data rows are `[min, Q1, median, Q3, max]`. ECharts can also compute these from raw samples with the `dataset` transform, which is more work than preparing the summary yourself. Show outliers as a separate scatter series if you need them.

```ts
chart.setOption({
  xAxis: { type: "category", data: ["Group A", "Group B"] },
  yAxis: { type: "value" },
  series: [
    {
      type: "boxplot",
      data: [
        [655, 850, 940, 980, 1175],
        [760, 780, 800, 830, 900],
      ],
    },
  ],
});
```

## 91: How do you draw a treemap or sunburst for hierarchical data?

Use a `treemap` or `sunburst` series with a nested `data` tree. Each node has a `name`, a `value` for its size, and optional `children`. Both series support drill-down on click, and `leafDepth` or `levels` limits how deep the chart shows at once.

```ts
chart.setOption({
  series: [
    {
      type: "treemap",
      data: [
        {
          name: "Frontend",
          value: 40,
          children: [
            { name: "React", value: 25 },
            { name: "Vue", value: 15 },
          ],
        },
        { name: "Backend", value: 60 },
      ],
    },
  ],
});
```

## 92: How do you draw a Sankey diagram?

Use a `sankey` series with a `nodes` array (each has a `name`) and a `links` array (each has `source`, `target`, and `value`). Sankey charts show flow between stages, such as traffic from channels to pages. Keep the node names unique, because links refer to nodes by name.

```ts
chart.setOption({
  series: [
    {
      type: "sankey",
      data: [{ name: "Visits" }, { name: "Signup" }, { name: "Paid" }],
      links: [
        { source: "Visits", target: "Signup", value: 300 },
        { source: "Signup", target: "Paid", value: 80 },
      ],
    },
  ],
});
```

## 93: How do you draw a network graph?

Use a `graph` series with `nodes` and `links`. Set `layout: 'force'` for a physics-based layout, or `'circular'` for nodes on a ring. Force layouts run continuously, so limit the number of nodes or freeze the layout after it settles.

```ts
chart.setOption({
  series: [
    {
      type: "graph",
      layout: "force",
      roam: true,
      label: { show: true },
      data: [{ name: "API" }, { name: "DB" }, { name: "Cache" }],
      links: [
        { source: "API", target: "DB" },
        { source: "API", target: "Cache" },
      ],
      force: { repulsion: 120 },
    },
  ],
});
```

## 94: How do you draw a parallel coordinates chart?

Define a `parallel` coordinate system with a `parallelAxis` list, one entry per dimension, and use a `parallel` series whose rows have one value per dimension. It helps compare many attributes of each record, such as cars with mileage, weight, and power. Use `brush` to filter the lines by range on each axis.

```ts
chart.setOption({
  parallelAxis: [
    { dim: 0, name: "Price" },
    { dim: 1, name: "Weight" },
    { dim: 2, name: "Range" },
  ],
  parallel: { left: 60, right: 60 },
  series: [{ type: "parallel", data: rows }],
});
```

## 95: How do you show a map with GeoJSON?

Fetch the GeoJSON file, register it with `echarts.registerMap(name, geoJson)`, and use a `map` series or a `geo` component with the same name. ECharts 6 also exposes `parseGeoJSON` for preparing the data. Register the map once and reuse the name, because each registration holds the whole shape data in memory.

```ts
const geoJson = await fetch("/maps/world.json").then((r) => r.json());
echarts.registerMap("world", geoJson);

chart.setOption({
  geo: { map: "world", roam: true },
  series: [
    { type: "map", map: "world", data: [{ name: "France", value: 40 }] },
  ],
});
```

## 96: How do you color a map by value?

Add a `visualMap` with `min` and `max` and a color range, then give the `map` series data items with `name` and `value`. The `name` must match a region name in the GeoJSON exactly, so check spelling and casing when a region stays uncolored.

```ts
chart.setOption({
  visualMap: {
    min: 0,
    max: 100,
    left: "left",
    top: "bottom",
    calculable: true,
  },
  series: [{ type: "map", map: "world", data: [{ name: "Japan", value: 72 }] }],
});
```

## 97: What do the graphic and timeline components add?

`graphic` draws custom shapes, text, and images on top of the chart in pixel or relative coordinates, which suits annotations and logos. `timeline` adds a slider that steps through several option states, such as one chart per year. Each timeline step is a full option, so the data for each step can differ.

```ts
chart.setOption({
  graphic: {
    elements: [
      {
        type: "text",
        left: "center",
        top: 10,
        style: { text: "Preliminary", fill: "#999" },
      },
    ],
  },
});
```

## 98: How do you use the calendar coordinate system?

Use `calendar` with a `range` (a year or a date span) and a `heatmap` or `scatter` series whose data is `[date, value]`. It draws a GitHub-style contribution grid. Pick a `range` that matches the data, because dates outside it are not drawn.

```ts
chart.setOption({
  visualMap: { min: 0, max: 10, orient: "horizontal", left: "center", top: 0 },
  calendar: { range: "2026" },
  series: [
    { type: "heatmap", coordinateSystem: "calendar", data: dailyCounts },
  ],
});
```

## 99: How do you let users select points with a brush?

Add the `brush` component and set `brush.brushType` (for example `'rect'`, `'polygon'`, or `'lineX'`). Turn on brush mode with `dispatchAction({ type: 'takeGlobalCursor', key: 'brush', brushOption: { brushType: 'rect', brushMode: 'single' } })`, then listen to the `brushselected` event to read the selected indexes.

```ts
chart.setOption({ brush: { toolbox: ["rect", "clear"], xAxisIndex: 0 } });
chart.dispatchAction({
  type: "takeGlobalCursor",
  key: "brush",
  brushOption: { brushType: "rect", brushMode: "single" },
});

chart.on("brushselected", (params: any) => {
  const selected = params.batch?.[0]?.selected ?? [];
  console.log("Selected points:", selected);
});
```

## 100: How do you show mark areas and bands on a chart?

Use `markArea` on a series to shade a range, such as a target band or a holiday period. Give it `data` as pairs of start and end points. Mark areas are a good way to show context without adding another series.

```ts
chart.setOption({
  series: [
    {
      type: "line",
      data: values,
      markArea: {
        data: [[{ xAxis: "Mar" }, { xAxis: "May" }]],
        itemStyle: { color: "rgba(0, 128, 0, 0.1)" },
      },
    },
  ],
});
```

# Advanced Questions (101-150)

## 101: What happens inside ECharts when setOption is called?

`setOption` turns the plain option into a model tree, then runs a fixed update cycle. First, components and series models are created or merged, and preprocessors run. Then data processors filter or aggregate the data, visual encoders assign colors and sizes, and layouts compute positions. Last, each view (a component view or a chart view) draws its elements through the rendering layer. Knowing this order explains why changes to data are cheap in some cases and expensive in others, because a change that only affects visuals can skip the layout step.

## 102: What is zrender and how does ECharts use it?

zrender is the low-level 2D drawing engine that ECharts is built on. It owns the element tree (groups, paths, text, images), the canvas and SVG painters, hit testing, and pointer events. ECharts decides what to draw, and zrender decides how the pixels or nodes are produced. You reach it through `chart.getZr()`, which is useful for custom interaction, such as listening to a raw mouse event on the canvas.

```ts
const zr = chart.getZr();
zr.on("click", (event) => {
  console.log("Raw canvas click at", event.offsetX, event.offsetY);
});
```

## 103: What is the difference between a component model and a component view?

A model holds the option state for one component or series, and it is responsible for merging and reading settings. A view is responsible for drawing that component. ECharts keeps them apart so the same model data can be drawn by different views and so updates can re-render only the views that need it. When you write a custom component or chart, you implement both sides.

## 104: How do you create a custom series with registerCustomSeries?

Use the `custom` series type and call `registerCustomSeries` only when you need a shape the built-in types cannot express. `renderItem` runs once per data item and returns a description of the graphic to draw. This is the standard way to build Gantt bars, error bars, or other specialized marks inside the normal ECharts pipeline, with tooltips, zoom, and events included.

```ts
chart.setOption({
  xAxis: { type: "value" },
  yAxis: { type: "category", data: ["Task A", "Task B"] },
  series: [
    {
      type: "custom",
      renderItem: (params, api) => {
        const categoryIndex = api.value(0);
        const start = api.coord([api.value(1), categoryIndex]);
        const end = api.coord([api.value(2), categoryIndex]);
        const height = api.size([0, 1])[1] * 0.6;
        return {
          type: "rect",
          shape: {
            x: start[0],
            y: start[1] - height / 2,
            width: end[0] - start[0],
            height,
          },
          style: api.style(),
        };
      },
      encode: { x: [1, 2], y: 0 },
      data: [
        [0, 0, 5],
        [1, 3, 8],
      ],
    },
  ],
});
```

## 105: What do the api helpers in renderItem do?

The `api` object reads values and converts them to pixels. `api.value(dim)` reads a data value by dimension index. `api.coord([x, y])` converts data coordinates to pixel coordinates. `api.size([dx, dy])` returns the pixel size of one unit of data. `api.style()` returns the default style for the item, including the palette color. `api.visual('color')` reads a visual value that another part of the pipeline assigned. Use these instead of hardcoding pixel positions, so the graphic survives zoom and resize.

## 106: How do you keep custom series fast with many items?

Each `renderItem` call creates graphic elements, so cost grows with the number of items. Return the simplest shape that works (a `rect` or `line`) instead of nested groups, and avoid heavy text on every item. Use `encode` so ECharts knows which dimensions matter for the layout. For very large data, consider aggregation before rendering, or a plain `scatter` series with `large: true` if a custom shape is not required.

## 107: What are preprocessors, processors, visuals, and layouts?

These are extension hooks in the update cycle. A preprocessor runs before models are created and can change the option. A processor transforms or filters the data, such as a sort or an aggregate. A visual assigns visual values like color and symbol size from the data. A layout calculates geometry such as positions and radii. You register them with `registerPreprocessor`, `registerProcessor`, `registerVisual`, and `registerLayout`. Most app code never needs them, but they are how the built-in chart types are implemented.

## 108: What is registerAction and when do you write one?

`registerAction` defines a named action that `dispatchAction` can run, which is how user interactions in ECharts are modeled. Built-in actions such as `highlight` and `dataZoom` use it. Write one when you add an interactive feature that changes the chart state and needs to refresh it in the right way. The action declares a `type`, the event it emits, and the update method ECharts should re-run. Most app code only needs `dispatchAction` with the built-in types, so reach for `registerAction` only after checking the extension docs for the exact signature in your version.

## 109: What is the cost of the default tooltip on a chart with many series?

With `trigger: 'axis'`, the tooltip reads every series value at the hovered x position on each pointer move, and it builds one HTML string for all of them. Hover cost therefore grows with series count and with the size of the tooltip formatter. Keep the formatter simple, limit the number of series that share an axis tooltip, or switch to `trigger: 'item'` for dense charts.

## 110: How does ECharts work on the server (SSR)?

Set `ssr: true` in the init options, then call `renderToSVGString()` on an instance created in a server environment. You need to supply a DOM-like environment and an SVG-capable platform on the server. The result is a static SVG string that you can send in the HTML so the page shows a chart before any JavaScript runs. Pair it with the client hydration API described in the next question.

```ts
// Server side (Node.js with a DOM implementation, for example jsdom)
import * as echarts from "echarts";

const chart = echarts.init(null, null, {
  renderer: "svg",
  ssr: true,
  width: 600,
  height: 400,
});
chart.setOption(option);
const svg = chart.renderToSVGString();
chart.dispose();
```

## 111: How do you hydrate a server-rendered chart on the client?

ECharts ships a small client entry, `echarts/ssr/client/index`, that exports one function, `hydrate(dom, options)`. It attaches event handlers to an SVG chart that the server already rendered, so you do not redraw it. The `options.on` object takes `mouseover`, `mouseout`, and `click` callbacks, and each callback receives `ssrType` (`'chart'` or `'legend'`), `seriesIndex`, `dataIndex`, and the DOM `event`. Hydration only covers those interactions, so a full interactive chart still needs `echarts.init` on the client when you want more than that. Keep the server option and the client option the same so the markup does not jump.

```ts
import { hydrate } from "echarts/ssr/client/index";

const container = document.getElementById("sales-chart") as HTMLElement;

hydrate(container, {
  on: {
    click: (params) => {
      if (params.ssrType === "chart") {
        console.log(
          "Clicked series",
          params.seriesIndex,
          "item",
          params.dataIndex,
        );
      }
    },
  },
});
```

## 112: What is the difference between chart events and zrender events?

Chart events, such as `click` from `chart.on`, carry ECharts information like `seriesIndex` and `dataIndex`, so they are the right choice for user actions on data. zrender events, from `chart.getZr().on`, are lower level and report raw pointer positions and the element under the pointer. Use chart events for data interactions and zrender events only for custom behavior that the chart API does not expose.

## 113: How do you convert between pixel positions and data values?

Use `chart.convertToPixel` and `chart.convertFromPixel` with a finder such as `{ seriesIndex: 0 }` or `{ xAxisIndex: 0 }`. This lets you place an external element, such as an HTML label or a drag handle, at the position of a data point. Recompute those positions after a resize or a zoom, because the pixel values change with the layout.

```ts
const [px, py] = chart.convertToPixel({ seriesIndex: 0 }, [dataX, dataY]);
tooltipLabel.style.left = `${px}px`;
tooltipLabel.style.top = `${py}px`;
```

## 114: How do you find a memory leak caused by charts?

Chart memory leaks come from instances that are never disposed, from event handlers that hold references to removed DOM, and from `ResizeObserver` callbacks that keep running. Check the heap snapshot in the browser devtools for detached `div` nodes that still have chart canvases, and for many `ECharts` objects after navigation. Fix it by calling `dispose` and disconnecting observers in the same place where the element is removed.

## 115: Can ECharts run its layout in a Web Worker?

Not as a built-in feature. The chart needs DOM and canvas access, and its event handling is tied to the main thread. You can move data work into a worker, such as filtering, aggregation, or downsampling, and send only the reduced array to the main thread for `setOption`. That is the reliable way to keep the UI responsive with large data.

```ts
// main.ts
const worker = new Worker(new URL("./aggregate.worker.ts", import.meta.url), {
  type: "module",
});
worker.onmessage = (event) =>
  chart.setOption({ series: [{ type: "line", data: event.data }] });
worker.postMessage(rawRows);
```

## 116: How does large mode differ internally from the normal line or bar path?

The normal path creates a graphic element and a data item for each point, which gives per-point styling, labels, and events. Large mode skips most of that and draws the series as a set of batched shapes, so the number of JavaScript objects stays low. That is why it is fast, and also why per-point features like individual label formatters or item styles may not behave the same way. Check the docs for the list of unsupported options before you enable it on a production chart.

## 117: How does the dirty rectangle optimization interact with animations?

`useDirtyRect` only redraws the rectangles that changed, so it helps when few elements change per frame. Animations change many elements every frame, so during a full animation the benefit disappears and the cost of tracking dirty regions can be higher. If you animate a lot, turn it off, or shorten the animation so the chart spends most of its time idle.

## 118: What is the v6 axis break feature?

ECharts 6 added axis breaks, which show a large gap in the data as a torn-paper marker so that a small range and a large range can share one axis. Install the `AxisBreak` feature from `echarts/features` with `echarts.use`, then define `breaks` on the axis. Each break has a `start`, an `end`, and optionally a `gap` and an `isExpanded` flag. Users can click the break to expand it. From your own controls, dispatch `expandAxisBreak`, `collapseAxisBreak`, or `toggleAxisBreak` with an axis index (for example `xAxisIndex`) and a `breaks` array of `{ start, end }`.

```ts
import * as echarts from "echarts/core";
import { AxisBreak } from "echarts/features";

echarts.use([AxisBreak]);

chart.setOption({
  xAxis: {
    type: "value",
    breaks: [{ start: 100, end: 900, gap: "2%", isExpanded: false }],
  },
});

chart.dispatchAction({
  type: "expandAxisBreak",
  xAxisIndex: 0,
  breaks: [{ start: 100, end: 900 }],
});
```

## 119: What is the v6 matrix coordinate system?

The `matrix` coordinate system lays out a grid of cells with row and column headers, such as covariance matrices, correlation tables, and periodic-table style layouts. Install the `MatrixComponent` from `echarts/components`. The matrix option has `x` and `y` header dimensions (each with `data`), a `body` that styles the cells, and a `corner` for the top-left cell. A series, such as a heatmap, then draws its values into the cells by setting `coordinateSystem: 'matrix'` and a `matrixIndex`. Check the matrix examples in the docs for your version before building a complex layout, because the option set is large.

```ts
import * as echarts from "echarts/core";
import { MatrixComponent } from "echarts/components";

echarts.use([MatrixComponent]);

chart.setOption({
  matrix: {
    x: { data: ["A", "B"] },
    y: { data: ["A", "B"] },
  },
  visualMap: { min: 0, max: 1 },
  series: [
    {
      type: "heatmap",
      coordinateSystem: "matrix",
      matrixIndex: 0,
      data: [
        [0, 0, 0.9],
        [1, 0, 0.2],
        [0, 1, 0.2],
        [1, 1, 0.8],
      ],
    },
  ],
});
```

## 120: What does the v6 scatter jitter option do?

Setting `xAxis.jitter` to a non-zero value spreads points that share a position so they do not stack on top of each other. With `jitterOverlap: true`, the jitter is applied to every point, which suits scatter charts of categorical data. With `jitterOverlap: false`, points are only moved when they would overlap, which creates a beeswarm layout. Use it to show density without changing the values.

```ts
chart.setOption({
  xAxis: {
    type: "category",
    data: ["Group A"],
    jitter: 0.4,
    jitterOverlap: false,
  },
  yAxis: { type: "value" },
  series: [{ type: "scatter", data: samples }],
});
```

## 121: What is the universal transition feature?

Universal transition animates a shape from one series to another, such as a bar that becomes a pie slice. It is provided by the `UniversalTransition` feature, exported from `echarts/features` and installed with `echarts.use`. It is driven by the `transition` option of `setOption`, whose `from` and `to` finders take a `seriesId` or `seriesIndex` plus a `dimension`. It is most convincing when the two charts share the same data, and you should check the transition docs for the exact animation behavior you need.

## 122: How do rich text labels behave in v6?

In v6, `label.rich` and `textStyle.rich` inherit several font properties from the plain label, including `fontStyle`, `fontWeight`, `fontSize`, `fontFamily`, and the text shadow settings. This makes rich labels look more consistent with plain ones, but it changes how existing charts render. To keep the old behavior, set `richInheritPlainLabel: false` at the root of the option, or on the `label` or `textStyle` that is affected.

```ts
chart.setOption({
  richInheritPlainLabel: false, // v5-style rich text
  series: [
    {
      type: "pie",
      label: { formatter: "{hd|{b}}", rich: { hd: { fontWeight: "bold" } } },
    },
  ],
});
```

## 123: How do you migrate an existing chart from v5 to v6?

Start by reading the official v6 upgrade guide, then run your chart tests and compare screenshots. Import the v5 theme if you want the old colors and layout, and register a custom theme if you need only the old palette. Check the overflow and overlap defaults, and set `grid.outerBoundsMode` or `nameMoveOverlap` only where the old behavior is required. Update the rich text behavior if your labels rely on the old inheritance.

## 124: Why might a v6 chart differ in size even though the option did not change?

The default theme changed layout values, such as the legend position and some component sizes. Overflow and overlap prevention is on by default in v6, which can shrink the plot area to fit labels. Compare the option with `getOption()` against a v5 chart if you need to find the difference, and set the specific v5 values explicitly if you want the old layout.

## 125: How do you handle a chart that is initialized before its data is ready?

Initialize the chart with the loading indicator on, then call `setOption` when the data arrives. Do not call `setOption` with an empty series array and then fill it in many times, because each call runs the full update cycle. If the chart is created before its container has a size, delay `init` until the container is measured, or call `resize` after the size is known.

```ts
chart.showLoading();
const rows = await loadRows();
chart.hideLoading();
chart.setOption(buildOption(rows), { notMerge: false });
```

## 126: How do you unit test a chart component that uses ECharts?

Test the option you build, not the pixels. Extract the code that turns data into an option into a pure function, and assert on its output with a normal test runner. For the component itself, mock `echarts.init` in tests that only check the setup and teardown, and check that `dispose` runs on unmount. jsdom has no real canvas or layout, so a chart in jsdom has zero size.

```ts
import { describe, it, expect } from "vitest";
import { buildRevenueOption } from "./revenue-option";

describe("buildRevenueOption", () => {
  it("maps rows to one bar series", () => {
    const option = buildRevenueOption([{ month: "Jan", total: 10 }]);
    expect(option.series).toEqual([
      expect.objectContaining({ type: "bar", data: [10] }),
    ]);
  });
});
```

## 127: How do you test the rendered output of a chart?

Use a real browser test runner such as Playwright, which provides a canvas and layout. Load the page, wait for the chart to finish its first render (an event or a short delay), then compare `chart.getDataURL()` against a stored image, or take a screenshot of the container. Keep the viewport and device pixel ratio fixed so the images stay stable across machines.

## 128: How do you make an ECharts chart accessible beyond the aria option?

`aria.enabled` gives screen readers a generated description and `aria.decal` separates series without color. Go further by putting a data table next to the chart, or a "view as table" button that uses the same rows. Keep the title and axis names meaningful, check color contrast against the palette, and do not rely only on tooltips, because keyboard users and touch users cannot always trigger them.

```ts
chart.setOption({
  title: { text: "Visits per day, May 2026" },
  aria: { enabled: true, decal: { show: true } },
  tooltip: { trigger: "axis" },
});
// Also render the same rows in a <table> below the chart for keyboard and screen reader users.
```

## 129: How do you control the bundle size of ECharts in a production app?

Import from `echarts/core` and register only the charts and components you use, as shown earlier. Measure with your bundler's analyzer, such as the one for Vite or webpack, rather than guessing. Avoid importing the full package from several entry points, because duplicate copies add weight. Lazy-load the chart code for pages where it is not visible on first render, using a dynamic `import()`.

```ts
async function loadChartLibrary() {
  const [core, charts, components, renderers] = await Promise.all([
    import("echarts/core"),
    import("echarts/charts"),
    import("echarts/components"),
    import("echarts/renderers"),
  ]);
  core.use([
    charts.LineChart,
    components.GridComponent,
    components.TooltipComponent,
    renderers.CanvasRenderer,
  ]);
  return core;
}
```

## 130: How do you design a real-time chart that receives a stream of points?

Keep the chart's data bounded: store a fixed window of recent points and drop old ones. Batch incoming messages, for example one update per animation frame, instead of calling `setOption` for every message. Use stable series ids, disable the animation on the update path, and consider `appendData` for large-mode series. Downsample on the server when the rate is very high, because the browser has to receive and render every point otherwise.

```ts
const MAX_POINTS = 500;
const buffer: [number, number][] = [];
let scheduled = false;

socket.onmessage = (event) => {
  const { t, v } = JSON.parse(event.data);
  buffer.push([t, v]);
  if (buffer.length > MAX_POINTS) buffer.shift();

  if (!scheduled) {
    scheduled = true;
    requestAnimationFrame(() => {
      scheduled = false;
      chart.setOption(
        { series: [{ id: "live", data: buffer }] },
        { lazyUpdate: true },
      );
    });
  }
};
```

## 131: When should you choose ECharts over Chart.js, Highcharts, Plotly, D3, or uPlot?

Choose ECharts when you need a broad set of chart types, large datasets, maps, and built-in interactions, all under a permissive Apache 2.0 license. Chart.js is smaller and simpler for a few standard charts. Highcharts has a mature feature set, but it is commercially licensed for most business uses. Plotly is strong for scientific and 3D work. D3 gives full control and needs you to build each chart yourself. uPlot is very fast for time series but covers fewer chart types.

## 132: What are the licensing points to check before you adopt ECharts?

ECharts is licensed under Apache 2.0, which permits commercial use and redistribution with attribution. You must keep the license and notice files when you ship the library, and you should check the licenses of any extensions and sample data you add. The license of your own data and map files is separate, and GeoJSON or map boundary data often carries its own terms. Have your legal team confirm the requirements for your product.

## 133: When is ECharts the wrong choice?

ECharts is large compared with a few simple charts, so a page with one line chart may not need it. It is also not the first choice when the chart design is fully custom and tightly tied to a design system, because D3 gives you full control. For 3D scientific plots, Plotly or a dedicated library is usually a better fit, and 3D in ECharts depends on a separate extension. Choose the library that fits the work rather than the one you know best.

## 134: How do you format numbers and dates in labels for different locales?

Use `Intl.NumberFormat` and `Intl.DateTimeFormat` inside your formatters, so the output follows the user's locale and currency. ECharts does not pick number formats for you, and its default number display does not match every region. Pass the locale from your app state, not from the browser, when a user chooses a language that differs from the system.

```ts
const money = new Intl.NumberFormat("de-DE", {
  style: "currency",
  currency: "EUR",
});

chart.setOption({
  yAxis: {
    type: "value",
    axisLabel: { formatter: (v: number) => money.format(v) },
  },
  tooltip: { valueFormatter: (v) => money.format(Number(v)) },
});
```

## 135: How do time zones affect a time axis?

A time axis draws timestamps in the browser's local time zone, so the same data can look different for users in other regions. Store and send timestamps as UTC epoch milliseconds, and decide per chart whether to show local time or a fixed zone. When a report must show a fixed zone, format the labels yourself with `Intl.DateTimeFormat` and a `timeZone` option, and say which zone the chart uses in its title.

```ts
const fmt = new Intl.DateTimeFormat("en-GB", {
  timeZone: "Europe/Berlin",
  hour: "2-digit",
  minute: "2-digit",
});

chart.setOption({
  xAxis: {
    type: "time",
    axisLabel: { formatter: (value: number) => fmt.format(value) },
  },
});
```

## 136: How do you print a chart?

Print the SVG version for the best output, and switch to it before printing. A canvas image printed at screen size can look soft on paper. Listen for `beforeprint` and `afterprint` to swap the renderer or to resize the chart to the printed page width, then call `resize` after the swap. Keep the print layout in CSS, because the browser decides page size and margins.

## 137: How do you export a chart to PDF?

Export the SVG with `renderToSVGString`, then convert it on the server or in a print pipeline. A PDF generated from vector SVG keeps the text searchable and the lines sharp. A PNG from `getDataURL` is simpler, but it is a raster image, so it cannot be scaled without losing quality. Choose the format based on how the PDF will be used.

## 138: How many charts can one page run?

There is no fixed limit, but each instance holds its own canvas, listeners, and animation state, so memory and frame time grow with the number of charts. Lazy-initialize charts that are off screen with an `IntersectionObserver`, and dispose the ones that scroll far away if the page has hundreds of them. A dashboard with dozens of charts usually runs well, while a grid of hundreds of live charts should use a virtualized list.

```ts
const io = new IntersectionObserver((entries) => {
  for (const entry of entries) {
    if (
      entry.isIntersecting &&
      !echarts.getInstanceByDom(entry.target as HTMLElement)
    ) {
      const chart = echarts.init(entry.target as HTMLElement);
      chart.setOption(optionFor(entry.target.id));
    }
  }
});
document.querySelectorAll(".chart-slot").forEach((el) => io.observe(el));
```

## 139: Why does my chart keep the old data after I call setOption?

The most common cause is an array merge. A new option with fewer items in `series` or `data` merges by index, so the extra old items stay. Another cause is an empty or missing `series.id`, which makes ECharts match the wrong series. Use `notMerge: true` for a clean replacement, or `replaceMerge: ['series']`, and check `getOption()` to see what the chart actually holds.

## 140: Why does my legend selection reset after an update?

When you pass a new `legend` option, its `selected` state is set again from your option, which discards the user's toggles. To keep their choice, read `chart.getOption().legend[0].selected` before the update and pass it back in the new option. Or update only the series data and leave the legend key out of the call, so the merge keeps the existing state.

```ts
const current = chart.getOption() as {
  legend?: { selected?: Record<string, boolean> }[];
};
const selected = current.legend?.[0]?.selected ?? {};

chart.setOption({
  legend: { selected },
  series: [{ name: "Revenue", data: nextRevenue }],
});
```

## 141: Why is the tooltip in the wrong place inside a scrolled container?

ECharts positions the tooltip relative to the chart element, so a container with `overflow: hidden` clips it, and CSS transforms on ancestors can shift it. Set `tooltip.appendToBody: true` so the tooltip is placed in the document body, which avoids clipping. Set `confine: true` if you prefer to keep it inside the chart instead.

```ts
chart.setOption({
  tooltip: { appendToBody: true, confine: false },
});
```

## 142: Why is my chart blank in production but fine in development?

Common causes are a container with no size at init time (the CSS for production loads later or differs), a hidden tab or route that is measured as zero size, and a server-rendered page where the client hydrates with a different option. Check the element's computed width and height when the chart initializes, and check for console errors that only appear in the minified build, such as a missing component registration after tree-shaking.

## 143: How do you build 3D charts with ECharts?

Core ECharts is 2D. 3D charts come from a separate extension project, echarts-gl, which is loaded alongside ECharts. The current npm release is 2.1.0, published in May 2026, with a peer range of `echarts` `^5.1.2 || ^6.0.0`. Before the 2.1.0 release, the previous one was from 2022, so check the project's recent activity and its issue tracker before you adopt it. For serious 3D work, a library built for it, such as Plotly, may be a better fit.

## 144: How do you keep chart colors consistent between light and dark modes?

Put the palette in theme objects, one for each mode, and switch with `setTheme` when the user changes mode. Keep text and grid colors in the theme as well, so a single switch updates everything. Check the contrast of each palette color against the background, and test the dark theme separately, because colors that work on white often fail on dark.

```ts
echarts.registerTheme("light", {
  color: ["#2563eb", "#16a34a"],
  backgroundColor: "#ffffff",
});
echarts.registerTheme("dark", {
  color: ["#60a5fa", "#4ade80"],
  backgroundColor: "#0f172a",
});

chart.setTheme(isDark ? "dark" : "light");
```

## 145: When should you use the SVG renderer instead of canvas?

Choose SVG when you need vector export, print-quality output, or per-element styling with CSS, and when the chart has a modest number of elements. Choose canvas for large datasets, many animated elements, or many charts on one page. The choice is made at init time, so decide early and test with your real data size, because switching later means re-creating the chart.

## 146: How do you build a reusable chart component on top of ECharts?

Keep three responsibilities apart. A pure function builds the option from props or data. A small wrapper creates the instance once, applies new options when inputs change, and handles resize. A teardown function disposes the instance and disconnects observers. Keep the instance out of your reactive state if your framework tracks it deeply, because ECharts objects are large and mutable.

```ts
export function createChart(el: HTMLElement, theme?: string) {
  const chart = echarts.init(el, theme);
  const observer = new ResizeObserver(() => chart.resize());
  observer.observe(el);

  return {
    update(option: echarts.EChartsOption) {
      chart.setOption(option, { notMerge: false, lazyUpdate: true });
    },
    destroy() {
      observer.disconnect();
      chart.dispose();
    },
  };
}
```

## 147: How do you wrap ECharts for React?

Create the chart in a `useEffect`, store the instance in a `useRef`, and call `setOption` in a second effect that depends on the option. Dispose in the cleanup of the first effect. Memoize the option with `useMemo` so the chart does not update on every render. Community wrappers exist, but a small custom hook is often enough and gives you full control of the lifecycle.

```tsx
import { useEffect, useRef } from "react";
import * as echarts from "echarts";
import type { EChartsOption } from "echarts";

export function EChart({ option }: { option: EChartsOption }) {
  const ref = useRef<HTMLDivElement>(null);
  const chartRef = useRef<echarts.ECharts | null>(null);

  useEffect(() => {
    const chart = echarts.init(ref.current!);
    chartRef.current = chart;
    const observer = new ResizeObserver(() => chart.resize());
    observer.observe(ref.current!);
    return () => {
      observer.disconnect();
      chart.dispose();
      chartRef.current = null;
    };
  }, []);

  useEffect(() => {
    chartRef.current?.setOption(option);
  }, [option]);

  return <div ref={ref} style={{ width: "100%", height: 400 }} />;
}
```

## 148: How do you handle chart data that arrives in a different shape from the API?

Normalize it in one function before it reaches the option. Convert dates, sort by time, fill gaps with `null` where a series should break rather than drop to zero, and map names to the labels the chart uses. Keep this function pure and test it, because most chart bugs come from data shape rather than from ECharts itself.

```ts
type ApiRow = { day: string; count: number | null };

export function toSeries(rows: ApiRow[]): [number, number | null][] {
  return rows
    .map((row) => [Date.parse(row.day), row.count] as [number, number | null])
    .sort((a, b) => a[0] - b[0]);
}
```

## 149: How do you protect a dashboard from invalid or hostile data reaching the chart?

Validate the response shape at the boundary with a schema library or hand-written checks, and reject or coerce values that do not match. Escape any text that will appear in an HTML tooltip or label, as covered earlier. Limit the size of incoming arrays, because an oversized payload can freeze the page. Treat chart text as untrusted output, not as trusted markup.

## 150: What would you check first if a dashboard with ECharts feels slow?

Start by measuring. Use the browser performance panel to see whether time goes to `setOption`, to rendering, or to the tooltip on hover. Then reduce the work: downsample with `sampling`, turn on `large` for dense series, disable animation for big updates, batch updates into one per frame, and limit the number of charts on screen. Check the data pipeline too, because a slow API or a large JSON parse can look like a slow chart.
