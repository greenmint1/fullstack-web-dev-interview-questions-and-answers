# Plotly.js Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 questions and answers about Plotly.js: 50 easy, 50 moderate and 50 advanced. The answers target plotly.js 4.4.0, the current release on npm, and call out the breaking changes from v3 and v4. The scope is the framework-free library, so traces, layout, config, updates, WebGL, 3D, maps, bundles, events and export are covered, with one question on the framework wrappers.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Plotly.js?](#1-what-is-plotlyjs)
- [2: What license is plotly.js released under?](#2-what-license-is-plotlyjs-released-under)
- [3: How do you install plotly.js in an npm project?](#3-how-do-you-install-plotlyjs-in-an-npm-project)
- [4: What is the difference between plotly.js, plotly.js-dist and plotly.js-dist-min?](#4-what-is-the-difference-between-plotlyjs-plotlyjs-dist-and-plotlyjs-dist-min)
- [5: How do you load plotly.js from a CDN?](#5-how-do-you-load-plotlyjs-from-a-cdn)
- [6: What does Plotly.newPlot do?](#6-what-does-plotlynewplot-do)
- [7: What are the arguments to Plotly.newPlot?](#7-what-are-the-arguments-to-plotlynewplot)
- [8: What is the graph div?](#8-what-is-the-graph-div)
- [9: What is a trace?](#9-what-is-a-trace)
- [10: Which trace types are the most common?](#10-which-trace-types-are-the-most-common)
- [11: What does mode mean on a scatter trace?](#11-what-does-mode-mean-on-a-scatter-trace)
- [12: What is the layout object?](#12-what-is-the-layout-object)
- [13: How do you set a title on a plot?](#13-how-do-you-set-a-title-on-a-plot)
- [14: How do you set axis titles?](#14-how-do-you-set-axis-titles)
- [15: What are xaxis and yaxis?](#15-what-are-xaxis-and-yaxis)
- [16: How do you make a grouped bar chart?](#16-how-do-you-make-a-grouped-bar-chart)
- [17: What does hovermode do?](#17-what-does-hovermode-do)
- [18: What is hovertemplate?](#18-what-is-hovertemplate)
- [19: What is the difference between config and layout?](#19-what-is-the-difference-between-config-and-layout)
- [20: What does responsive do in config?](#20-what-does-responsive-do-in-config)
- [21: How do you hide the modebar?](#21-how-do-you-hide-the-modebar)
- [22: What does displaylogo do?](#22-what-does-displaylogo-do)
- [23: What does scrollZoom do?](#23-what-does-scrollzoom-do)
- [24: What is staticPlot used for?](#24-what-is-staticplot-used-for)
- [25: What does Plotly.purge do?](#25-what-does-plotlypurge-do)
- [26: How does a plot size itself by default?](#26-how-does-a-plot-size-itself-by-default)
- [27: How do you set an explicit width and height?](#27-how-do-you-set-an-explicit-width-and-height)
- [28: What is margin in the layout?](#28-what-is-margin-in-the-layout)
- [29: How do you change the background colors of a plot?](#29-how-do-you-change-the-background-colors-of-a-plot)
- [30: How do you set the color and size of markers?](#30-how-do-you-set-the-color-and-size-of-markers)
- [31: How do you style a line?](#31-how-do-you-style-a-line)
- [32: How do you hide a trace from the plot or the legend?](#32-how-do-you-hide-a-trace-from-the-plot-or-the-legend)
- [33: How do you name traces for the legend?](#33-how-do-you-name-traces-for-the-legend)
- [34: How do you listen for a click on a point?](#34-how-do-you-listen-for-a-click-on-a-point)
- [35: What does the data in a click event contain?](#35-what-does-the-data-in-a-click-event-contain)
- [36: How do you plot dates on a horizontal axis?](#36-how-do-you-plot-dates-on-a-horizontal-axis)
- [37: How do you make a pie chart with a donut hole?](#37-how-do-you-make-a-pie-chart-with-a-donut-hole)
- [38: How do you make a histogram?](#38-how-do-you-make-a-histogram)
- [39: What is the modebar?](#39-what-is-the-modebar)
- [40: How do you let the user download a chart as an image?](#40-how-do-you-let-the-user-download-a-chart-as-an-image)
- [41: What does Plotly.toImage return?](#41-what-does-plotlytoimage-return)
- [42: Which formats can you export a chart in?](#42-which-formats-can-you-export-a-chart-in)
- [43: How do you show text labels on a scatter trace?](#43-how-do-you-show-text-labels-on-a-scatter-trace)
- [44: What is customdata?](#44-what-is-customdata)
- [45: What does hoverinfo do?](#45-what-does-hoverinfo-do)
- [46: How do you position the legend?](#46-how-do-you-position-the-legend)
- [47: How do you change the font for the whole chart?](#47-how-do-you-change-the-font-for-the-whole-chart)
- [48: What does Plotly.restyle do?](#48-what-does-plotlyrestyle-do)
- [49: What does Plotly.relayout do?](#49-what-does-plotlyrelayout-do)
- [50: How do you color bars individually?](#50-how-do-you-color-bars-individually)

### Moderate Questions (51-100)

- [51: What does Plotly.react do, and when should you use it instead of newPlot?](#51-what-does-plotlyreact-do-and-when-should-you-use-it-instead-of-newplot)
- [52: How does uirevision keep the user's zoom and legend choices?](#52-how-does-uirevision-keep-the-users-zoom-and-legend-choices)
- [53: How do the restyle and relayout call forms differ?](#53-how-do-the-restyle-and-relayout-call-forms-differ)
- [54: How do you change data and layout together with Plotly.update?](#54-how-do-you-change-data-and-layout-together-with-plotlyupdate)
- [55: How do you stream data into a chart?](#55-how-do-you-stream-data-into-a-chart)
- [56: How do you add and remove traces at runtime?](#56-how-do-you-add-and-remove-traces-at-runtime)
- [57: How do you reorder traces?](#57-how-do-you-reorder-traces)
- [58: How do you build a grid of subplots?](#58-how-do-you-build-a-grid-of-subplots)
- [59: How do you add a second y axis on the right side?](#59-how-do-you-add-a-second-y-axis-on-the-right-side)
- [60: How do you draw reference lines and shaded bands?](#60-how-do-you-draw-reference-lines-and-shaded-bands)
- [61: How do you add annotations with arrows?](#61-how-do-you-add-annotations-with-arrows)
- [62: How do you add buttons or a dropdown that change the chart?](#62-how-do-you-add-buttons-or-a-dropdown-that-change-the-chart)
- [63: How do you animate a chart with frames?](#63-how-do-you-animate-a-chart-with-frames)
- [64: How do you add a slider to a plot?](#64-how-do-you-add-a-slider-to-a-plot)
- [65: How do you set log, date and category axes?](#65-how-do-you-set-log-date-and-category-axes)
- [66: How do you format tick labels?](#66-how-do-you-format-tick-labels)
- [67: How do you place ticks at chosen positions?](#67-how-do-you-place-ticks-at-chosen-positions)
- [68: How do you link two axes so zooming one zooms the other?](#68-how-do-you-link-two-axes-so-zooming-one-zooms-the-other)
- [69: How do you change the drag mode of a plot?](#69-how-do-you-change-the-drag-mode-of-a-plot)
- [70: How do you get the points inside a selection?](#70-how-do-you-get-the-points-inside-a-selection)
- [71: How do you sync the zoom of one chart to another?](#71-how-do-you-sync-the-zoom-of-one-chart-to-another)
- [72: How do you control number formatting in hover labels?](#72-how-do-you-control-number-formatting-in-hover-labels)
- [73: How do you add error bars?](#73-how-do-you-add-error-bars)
- [74: How do you configure a heatmap and its colorbar?](#74-how-do-you-configure-a-heatmap-and-its-colorbar)
- [75: How do you draw a box plot with the individual points?](#75-how-do-you-draw-a-box-plot-with-the-individual-points)
- [76: How do you draw a violin plot?](#76-how-do-you-draw-a-violin-plot)
- [77: How do you draw a candlestick chart?](#77-how-do-you-draw-a-candlestick-chart)
- [78: How do you make a Sankey diagram?](#78-how-do-you-make-a-sankey-diagram)
- [79: How do you build a treemap or sunburst from a hierarchy?](#79-how-do-you-build-a-treemap-or-sunburst-from-a-hierarchy)
- [80: How do you draw a choropleth map of countries?](#80-how-do-you-draw-a-choropleth-map-of-countries)
- [81: What changed in how geo maps fit their view?](#81-what-changed-in-how-geo-maps-fit-their-view)
- [82: How do you put points on a basemap?](#82-how-do-you-put-points-on-a-basemap)
- [83: What happened to the mapbox traces?](#83-what-happened-to-the-mapbox-traces)
- [84: How do you apply a consistent theme to every chart?](#84-how-do-you-apply-a-consistent-theme-to-every-chart)
- [85: How do you set the locale for number and date formatting?](#85-how-do-you-set-the-locale-for-number-and-date-formatting)
- [86: How do you add a custom button to the modebar?](#86-how-do-you-add-a-custom-button-to-the-modebar)
- [87: How do you remove modebar buttons you do not want?](#87-how-do-you-remove-modebar-buttons-you-do-not-want)
- [88: Why does the cloud button matter in v4?](#88-why-does-the-cloud-button-matter-in-v4)
- [89: How do you export a chart with a transparent background?](#89-how-do-you-export-a-chart-with-a-transparent-background)
- [90: How do you style hover labels?](#90-how-do-you-style-hover-labels)
- [91: How do you check a figure for mistakes during development?](#91-how-do-you-check-a-figure-for-mistakes-during-development)
- [92: When should you switch from scatter to scattergl?](#92-when-should-you-switch-from-scatter-to-scattergl)
- [93: How do you show values inside the cells of a heatmap?](#93-how-do-you-show-values-inside-the-cells-of-a-heatmap)
- [94: How do you fill the area under or between lines?](#94-how-do-you-fill-the-area-under-or-between-lines)
- [95: How do you make a bubble chart?](#95-how-do-you-make-a-bubble-chart)
- [96: How do you draw a polar chart?](#96-how-do-you-draw-a-polar-chart)
- [97: How do you draw a parallel coordinates plot?](#97-how-do-you-draw-a-parallel-coordinates-plot)
- [98: How do you draw a funnel chart?](#98-how-do-you-draw-a-funnel-chart)
- [99: How do you put a table in a figure?](#99-how-do-you-put-a-table-in-a-figure)
- [100: How do you use the same chart for two different data sets in one figure?](#100-how-do-you-use-the-same-chart-for-two-different-data-sets-in-one-figure)

### Advanced Questions (101-150)

- [101: When should you use WebGL traces, and what do they give up?](#101-when-should-you-use-webgl-traces-and-what-do-they-give-up)
- [102: What limits apply to WebGL contexts, and what happens on context loss?](#102-what-limits-apply-to-webgl-contexts-and-what-happens-on-context-loss)
- [103: How do you free WebGL resources in a single page app with many charts?](#103-how-do-you-free-webgl-resources-in-a-single-page-app-with-many-charts)
- [104: Why do 3D traces need a separate bundle, and what is in the gl3d one?](#104-why-do-3d-traces-need-a-separate-bundle-and-what-is-in-the-gl3d-one)
- [105: How do you set the camera of a 3D scene?](#105-how-do-you-set-the-camera-of-a-3d-scene)
- [106: How do aspectmode and aspectratio work in a 3D scene?](#106-how-do-aspectmode-and-aspectratio-work-in-a-3d-scene)
- [107: Which 3D trace should you choose?](#107-which-3d-trace-should-you-choose)
- [108: When are isosurface, volume, streamtube and cone traces used?](#108-when-are-isosurface-volume-streamtube-and-cone-traces-used)
- [109: What replaced the gl3d cameraposition attribute?](#109-what-replaced-the-gl3d-cameraposition-attribute)
- [110: How do you put two 3D scenes side by side?](#110-how-do-you-put-two-3d-scenes-side-by-side)
- [111: What does plotGlPixelRatio do?](#111-what-does-plotglpixelratio-do)
- [112: Which partial bundles are available and what does each include?](#112-which-partial-bundles-are-available-and-what-does-each-include)
- [113: How do you build a custom bundle with only the traces you need?](#113-how-do-you-build-a-custom-bundle-with-only-the-traces-you-need)
- [114: Why is the scatter trace in every custom bundle?](#114-why-is-the-scatter-trace-in-every-custom-bundle)
- [115: How does a strict Content Security Policy affect plotly.js?](#115-how-does-a-strict-content-security-policy-affect-plotlyjs)
- [116: How does Plotly.register add custom modules?](#116-how-does-plotlyregister-add-custom-modules)
- [117: How do you avoid loading the whole library in a large app?](#117-how-do-you-avoid-loading-the-whole-library-in-a-large-app)
- [118: Why does plotly.js fail during server rendering?](#118-why-does-plotlyjs-fail-during-server-rendering)
- [119: How do you test code that calls plotly.js?](#119-how-do-you-test-code-that-calls-plotlyjs)
- [120: How do you remove event listeners you added?](#120-how-do-you-remove-event-listeners-you-added)
- [121: What is the order of events when a chart draws or updates?](#121-what-is-the-order-of-events-when-a-chart-draws-or-updates)
- [122: How does plotly_beforehover work?](#122-how-does-plotly_beforehover-work)
- [123: How do you override the default legend click behavior?](#123-how-do-you-override-the-default-legend-click-behavior)
- [124: What changed in hoveranywhere and clickanywhere data in v4.0?](#124-what-changed-in-hoveranywhere-and-clickanywhere-data-in-v40)
- [125: How do you make hover and click events handle large numbers of points?](#125-how-do-you-make-hover-and-click-events-handle-large-numbers-of-points)
- [126: What changed about colors in v4.0?](#126-what-changed-about-colors-in-v40)
- [127: Why did a color that worked in v3 turn black or disappear after upgrading?](#127-why-did-a-color-that-worked-in-v3-turn-black-or-disappear-after-upgrading)
- [128: What did v4.0 change about rgb alpha?](#128-what-did-v40-change-about-rgb-alpha)
- [129: Did v4.0 change the text contrast of labels?](#129-did-v40-change-the-text-contrast-of-labels)
- [130: What changed in v4.0 for axis tick mode and splom matching?](#130-what-changed-in-v40-for-axis-tick-mode-and-splom-matching)
- [131: What is the Node version requirement for plotly.js?](#131-what-is-the-node-version-requirement-for-plotlyjs)
- [132: What did v3 remove from the layout and traces?](#132-what-did-v3-remove-from-the-layout-and-traces)
- [133: What did v3 remove from the traces and subplots?](#133-what-did-v3-remove-from-the-traces-and-subplots)
- [134: What did v3 remove from the API and the loader?](#134-what-did-v3-remove-from-the-api-and-the-loader)
- [135: What did v3 change about the build?](#135-what-did-v3-change-about-the-build)
- [136: What did v4.0 remove for Chart Studio?](#136-what-did-v40-remove-for-chart-studio)
- [137: How do you migrate from v2 to v4 in a sensible order?](#137-how-do-you-migrate-from-v2-to-v4-in-a-sensible-order)
- [138: What changed with MathJax in plotly.js?](#138-what-changed-with-mathjax-in-plotlyjs)
- [139: What security issue was fixed in MathJax text in v4.2?](#139-what-security-issue-was-fixed-in-mathjax-text-in-v42)
- [140: How do you keep user data from injecting HTML into labels and titles?](#140-how-do-you-keep-user-data-from-injecting-html-into-labels-and-titles)
- [141: How do you make a plotly.js chart accessible?](#141-how-do-you-make-a-plotlyjs-chart-accessible)
- [142: How do you make a chart resize with its container?](#142-how-do-you-make-a-chart-resize-with-its-container)
- [143: How do you reduce the cost of large data sets?](#143-how-do-you-reduce-the-cost-of-large-data-sets)
- [144: Why is Plotly.react cheaper than newPlot for updates?](#144-why-is-plotlyreact-cheaper-than-newplot-for-updates)
- [145: How do you avoid memory leaks when you redraw charts?](#145-how-do-you-avoid-memory-leaks-when-you-redraw-charts)
- [146: When should you use react-plotly.js instead of plotly.js directly?](#146-when-should-you-use-react-plotlyjs-instead-of-plotlyjs-directly)
- [147: How do you export a chart for a PDF report?](#147-how-do-you-export-a-chart-for-a-pdf-report)
- [148: What licensing and attribution points apply to plotly.js?](#148-what-licensing-and-attribution-points-apply-to-plotlyjs)
- [149: When should you choose a different charting library over plotly.js?](#149-when-should-you-choose-a-different-charting-library-over-plotlyjs)
- [150: How would you design a dashboard with thirty live charts on plotly.js?](#150-how-would-you-design-a-dashboard-with-thirty-live-charts-on-plotlyjs)

---

# Easy Questions (1-50)

## 1: What is Plotly.js?

Plotly.js is an open source JavaScript charting library built on top of d3 and stackgl for WebGL. It renders declarative JSON-like figures, made of a `data` array of traces and a `layout` object, into the browser as SVG or WebGL. It is the library behind the Plotly Python, R and Dash tools, and it can be used on its own with no framework.

## 2: What license is plotly.js released under?

Plotly.js is released under the MIT license, so you can use it in commercial products without paying a fee. The license file in the repository is copyright Plotly Technologies Inc. Check the license of any data sets or map boundary data you bundle with a chart separately, because those have their own terms.

## 3: How do you install plotly.js in an npm project?

Install the `plotly.js` package with your package manager, then import it in your module code. The package has its own TypeScript declarations, so you do not need to install `@types/plotly.js`.

```bash
npm install plotly.js
```

```ts
import Plotly from "plotly.js";

const div = document.getElementById("chart") as HTMLElement;
await Plotly.newPlot(div, [{ type: "scatter", x: [1, 2, 3], y: [4, 1, 7] }]);
```

## 4: What is the difference between plotly.js, plotly.js-dist and plotly.js-dist-min?

The `plotly.js` package is the source build that you bundle with your own tooling. It is large and includes every trace type. The `plotly.js-dist` and `plotly.js-dist-min` packages contain ready-made browser bundles, unminified and minified, that you load with a script tag or import as a single file. Use the dist packages when you do not want your bundler to process plotly.js.

## 5: How do you load plotly.js from a CDN?

Add a script tag that points to the versioned bundle on the Plotly CDN. The script defines a global `Plotly` object, so you can call it from any script that runs after it. Pin the version so that a new release does not change your charts without warning.

```html
<div id="chart"></div>
<script src="https://cdn.plot.ly/plotly-4.4.0.min.js"></script>
<script>
  Plotly.newPlot("chart", [{ type: "bar", x: ["a", "b"], y: [2, 5] }]);
</script>
```

## 6: What does Plotly.newPlot do?

`Plotly.newPlot` draws a chart into a container element, which Plotly calls the graph div. It takes the target, the trace array, an optional layout and an optional config, and returns a promise that resolves to the graph div once the chart is drawn. Call it for the first render; use `Plotly.react` for later updates.

## 7: What are the arguments to Plotly.newPlot?

The first argument is the target, either an element id string or the `HTMLElement` itself. The second is the `data` array of traces. The third is an optional `layout` object and the fourth is an optional `config` object. There is also a single-object form, `Plotly.newPlot(root, { data, layout, config, frames })`, that takes everything in one argument.

## 8: What is the graph div?

The graph div is the DOM element that Plotly draws into. Plotly adds its SVG, the modebar and its own state to that element, and it stores the current figure on it, so the same element is what you pass to update, export or purge calls. It needs an explicit height, either in the layout or in CSS, or it collapses to zero height.

## 9: What is a trace?

A trace is one series of data in a plot, such as a line, a set of bars or a pie. Each trace is an object in the `data` array and has a `type` such as `'scatter'` or `'bar'` plus the arrays and styling for that series. A figure can mix several trace types, and each trace can sit on its own axes.

## 10: Which trace types are the most common?

The most used trace types are `scatter` for lines and points, `bar` for bar charts, `pie` for pie and donut charts, `histogram` for binned counts, `box` for box plots, `heatmap` for grids of values and `choropleth` for filled maps. Most of the other types in the library follow the same pattern of data arrays plus styling objects.

```ts
import type { Data } from "plotly.js";

const data: Data[] = [
  {
    type: "scatter",
    mode: "lines+markers",
    x: [1, 2, 3],
    y: [2, 4, 3],
    name: "Visits",
  },
  { type: "bar", x: ["Mon", "Tue", "Wed"], y: [5, 8, 6], name: "Signups" },
];
```

## 11: What does mode mean on a scatter trace?

The `mode` attribute on a `scatter` trace chooses how points are drawn. The main values are `'lines'`, `'markers'` and `'text'`, and they can be combined with a plus sign, as in `'lines+markers'`. Leaving out `mode` makes Plotly pick a default based on the number of points.

## 12: What is the layout object?

The layout is the object that controls everything that is not a trace: titles, axes, legend, margins, background colors, shapes, annotations and the size of the plot. It is the second argument to `Plotly.newPlot`. Like trace attributes, layout attributes are nested objects, such as `layout.xaxis.title.text`.

## 13: How do you set a title on a plot?

Set `layout.title` to an object with a `text` property. Plotly v3 removed the old string form and the `titlefont` attribute, so the object form is the only one that works in v3 and v4. Use `font` inside the title object to change its size or color.

```ts
import type { Layout } from "plotly.js";

const layout: Partial<Layout> = {
  title: { text: "Monthly revenue", font: { size: 20 } },
};
```

## 14: How do you set axis titles?

Set `title.text` on the axis object, for example `layout.xaxis.title.text` and `layout.yaxis.title.text`. The old `titleside` and `titlefont` attributes were removed in v3, so use `title.side` and `title.font` if you need to position or style the title.

## 15: What are xaxis and yaxis?

`xaxis` and `yaxis` are the default horizontal and vertical axes of the first cartesian subplot. Traces refer to them with the `xaxis` and `yaxis` attributes, which default to `'x'` and `'y'`. Additional axes are named `xaxis2`, `yaxis2` and so on, and they can be placed in their own domain.

## 16: How do you make a grouped bar chart?

Set `layout.barmode` to `'group'`, which puts the bars of each category side by side. The other common values are `'stack'`, which stacks them on top of each other, `'overlay'`, which draws them on the same position, and `'relative'`, which stacks positive and negative values separately.

```ts
await Plotly.newPlot(
  "chart",
  [
    { type: "bar", name: "2025", x: ["Q1", "Q2"], y: [10, 14] },
    { type: "bar", name: "2026", x: ["Q1", "Q2"], y: [12, 17] },
  ],
  { barmode: "group" },
);
```

## 17: What does hovermode do?

`layout.hovermode` controls which points the hover label reacts to. `'closest'` shows the single nearest point, `'x'` and `'y'` show all points that share the same x or y position, and `'x unified'` and `'y unified'` show a single combined label. It can also be set to `false` to turn hover labels off.

## 18: What is hovertemplate?

`hovertemplate` is a string on a trace that defines the text of the hover label, using `%{x}`, `%{y}` and other placeholders. It can use d3-format style specifiers, such as `%{y:.2f}`. Adding `<extra></extra>` at the end removes the trace name box that normally appears beside the label.

```ts
{
  type: 'scatter',
  x: [1, 2],
  y: [1200.5, 980],
  hovertemplate: 'Day %{x}<br>Revenue %{y:$,.0f}<extra></extra>',
}
```

## 19: What is the difference between config and layout?

Layout describes the figure itself: its data presentation, axes, titles and shapes. Config describes how the chart behaves in the browser, such as whether the modebar shows, whether the chart scrolls to zoom and whether it resizes with its container. Config is the fourth argument to `newPlot` and it is not saved in the figure.

## 20: What does responsive do in config?

Setting `responsive: true` in config makes the plot resize when the browser window resizes. Without it, the plot keeps its fixed size. The schema notes that this option will be removed in v5, when the behavior becomes the default. For now, you can also resize a plot yourself with `Plotly.Plots.resize`.

## 21: How do you hide the modebar?

Set `displayModeBar: false` in config to hide the toolbar at the top right of the plot. Use `'hover'` instead of `false` to show it only when the mouse is over the chart. You can also keep it and remove single buttons with `modeBarButtonsToRemove`.

## 22: What does displaylogo do?

`displaylogo: false` removes the Plotly logo from the modebar. The logo is shown by default, and it links to the Plotly website. Removing it is a common choice for branded dashboards.

## 23: What does scrollZoom do?

`scrollZoom: true` lets the user zoom with the mouse wheel. It is off by default, so that scrolling a page that contains a chart does not get captured by the chart. Turn it on for maps and other charts where zooming is the main interaction.

## 24: What is staticPlot used for?

`staticPlot: true` renders a chart with no interaction. Hover labels, zoom, pan and the modebar are all turned off, which makes the chart lighter and suitable for printing or thumbnails. Export with `toImage` still works on a static plot.

## 25: What does Plotly.purge do?

`Plotly.purge` removes the plot's internal state and the event listeners and cached data that Plotly keeps on the graph div. It does not remove the element itself or the DOM you added around it. Call it before you remove a chart from a single page app view or reuse its element for something else.

## 26: How does a plot size itself by default?

When you set neither `layout.width` nor `layout.height`, Plotly uses `autosize: true` and sizes the plot to its graph div. The div itself still needs a height, from CSS or an inline style, because Plotly does not grow an empty element. Setting `layout.width` or `layout.height` turns off that automatic sizing for that dimension.

## 27: How do you set an explicit width and height?

Set `layout.width` and `layout.height` in pixels. The plot then keeps that size even if its container is larger or smaller. This is useful for exports and fixed-size print layouts, but for responsive pages prefer sizing the container in CSS and leaving the layout size unset.

```ts
await Plotly.newPlot("chart", data, { width: 800, height: 450 });
```

## 28: What is margin in the layout?

`layout.margin` sets the space in pixels around the plot area on each side, with `l`, `r`, `t` and `b` for left, right, top and bottom, plus `pad` for the gap between the plot and its axis labels. Plotly grows the margins automatically to fit titles and tick labels when `automargin` is on, so you usually only need to set margin when you want more or less space.

## 29: How do you change the background colors of a plot?

Use `layout.paper_bgcolor` for the color of the whole figure area and `layout.plot_bgcolor` for the area inside the axes. Both accept any CSS color string. Set them to `'rgba(0,0,0,0)'` to make the background transparent so the page color shows through.

## 30: How do you set the color and size of markers?

Set `marker.color` and `marker.size` on a scatter trace. The color can be one string for all points or an array with one value per point, and the size can be a number or an array. A numeric array for `marker.color` is mapped through a color scale when you also set `marker.colorscale`.

```ts
{
  type: 'scatter',
  mode: 'markers',
  x: [1, 2, 3],
  y: [3, 1, 2],
  marker: { color: ['red', 'green', 'blue'], size: [10, 20, 30] },
}
```

## 31: How do you style a line?

On a `scatter` trace, `line.color` sets the color, `line.width` sets the thickness in pixels, and `line.dash` sets the dash pattern with values such as `'solid'`, `'dot'`, `'dash'` and `'longdash'`. Use `line.shape` to draw steps or splines, such as `'hv'` for a horizontal then vertical step.

## 32: How do you hide a trace from the plot or the legend?

Set `visible: 'legendonly'` to hide a trace from the plot while keeping its entry in the legend, so the user can click it back on. Set `visible: false` to remove it from the plot and the legend. Set `showlegend: false` if you only want to hide its legend entry.

## 33: How do you name traces for the legend?

Set `name` on each trace. Plotly uses that string as the legend label and as the default label in the hover box. Traces without a name get a generic label such as `trace 0`, so naming each trace is a simple way to make the legend readable.

## 34: How do you listen for a click on a point?

Subscribe with the `on` method of the graph div, using the event name `'plotly_click'`. Plotly passes an event object whose `points` array contains the clicked points. Subscribe once after the first `newPlot` call, and remember that `Plotly.react` keeps existing listeners.

```ts
import type { PlotlyHTMLElement } from "plotly.js";

const gd = document.getElementById("chart") as PlotlyHTMLElement;
gd.on("plotly_click", (event) => {
  const point = event.points[0];
  console.log(point.x, point.y, point.curveNumber, point.pointNumber);
});
```

## 35: What does the data in a click event contain?

Each entry in `event.points` has the x and y values, the `curveNumber` (the index of the trace in `data`), the `pointNumber` (the index of the point within the trace), the trace `data` object, and the `customdata` value if you set one. The event also carries the original DOM mouse event as `event.event`, plus pixel positions in `xPixel` and `yPixel` since v4.0.

## 36: How do you plot dates on a horizontal axis?

Pass date strings in ISO format, such as `'2026-01-15'`, or JavaScript `Date` objects, and Plotly detects a date axis automatically. You can force it with `layout.xaxis.type: 'date'`. Date axes are a common source of bugs when a date is parsed in local time, so use ISO strings with a consistent time zone.

## 37: How do you make a pie chart with a donut hole?

Use a `pie` trace with `labels` and `values`, then set `hole` to a number between 0 and 1 to cut out the center. The slices are sized from `values` and labeled from `labels`. Setting `textinfo` to `'label+percent'` adds labels and percentages to each slice.

```ts
{
  type: 'pie',
  labels: ['Mobile', 'Desktop', 'Tablet'],
  values: [55, 35, 10],
  hole: 0.4,
  textinfo: 'label+percent',
}
```

## 38: How do you make a histogram?

Use a `histogram` trace and pass the raw values in `x` or `y`. Plotly counts and bins them automatically. Set `nbinsx` to choose a target number of bins, or `xbins` with `start`, `end` and `size` for fixed bin edges.

## 39: What is the modebar?

The modebar is the toolbar at the top right of a plot. By default it has buttons for downloading a PNG, zooming, panning, selecting, autoscaling, resetting the view and toggling hover modes. You can change which buttons appear with config options such as `modeBarButtonsToRemove` and `modeBarButtonsToAdd`.

## 40: How do you let the user download a chart as an image?

Click the camera button in the modebar, or call `Plotly.downloadImage` from your own button. It returns a promise that resolves once the file is generated. Pass options such as `format`, `width`, `height` and `filename` to control the output.

```ts
await Plotly.downloadImage("chart", {
  format: "svg",
  filename: "monthly-revenue",
});
```

## 41: What does Plotly.toImage return?

`Plotly.toImage` returns a promise that resolves to a string. For `png`, `jpeg` and `webp` that string is a data URL you can put in an `img` tag or upload. For `svg` it is the SVG markup as a string. It does not download anything by itself.

```ts
const dataUrl = await Plotly.toImage("chart", {
  format: "png",
  width: 1200,
  height: 630,
});
```

## 42: Which formats can you export a chart in?

`toImage` and `downloadImage` accept `png`, `jpeg`, `webp` and `svg`. The schema also lists `full-json` as a format for the figure itself, which is useful for saving a chart so it can be restored later. For a raster image with more pixels, increase `scale` in the options rather than only the width.

## 43: How do you show text labels on a scatter trace?

Set `mode` to include `'text'` and provide a `text` array with one label per point. Use `textposition` to choose where the labels sit relative to the points, for example `'top center'`, and `textfont` to change their font. Use `mode: 'text'` alone when you want labels with no markers.

## 44: What is customdata?

`customdata` is an array of values, one per point, that Plotly stores with each point and returns in events. It lets you attach an id or an object to a point without putting it in the x and y arrays. You can show it in a hover label with `%{customdata}` in a `hovertemplate`.

## 45: What does hoverinfo do?

`hoverinfo` controls which parts of the default hover label are shown, using a list such as `'x+y+name'`. Setting `hoverinfo: 'none'` turns the label off for that trace while keeping clicks active. When you set `hovertemplate`, Plotly uses the template and ignores `hoverinfo`.

## 46: How do you position the legend?

Use `layout.legend` with `x`, `y` and their anchors, `xanchor` and `yanchor`. Coordinates are in paper space from 0 to 1 by default, so `x: 1` with `xanchor: 'left'` puts the legend just outside the right edge. Set `orientation: 'h'` to lay the legend out horizontally.

## 47: How do you change the font for the whole chart?

Set `layout.font` with `family`, `size` and `color`. Every title, tick label and legend entry inherits those values unless you set a more specific font on that element. Use a web safe font stack or load the web font in the page before the chart renders, because Plotly measures text when it draws.

## 48: What does Plotly.restyle do?

`Plotly.restyle` changes trace attributes on a plot that already exists, such as colors, markers or visibility, without redrawing the whole figure. It takes the graph div, an object of attribute updates and optionally the trace indices to apply them to. Use it for style-only changes.

```ts
await Plotly.restyle("chart", { "marker.color": "crimson" }, [0]);
```

## 49: What does Plotly.relayout do?

`Plotly.relayout` changes layout attributes on an existing plot, such as the axis ranges, the title or the legend position. Like `restyle`, it updates in place and does not recreate the figure. Use it when the user zooms, or when you change the title or axis range from your own controls.

```ts
await Plotly.relayout("chart", { "xaxis.range": ["2026-01-01", "2026-06-30"] });
```

## 50: How do you color bars individually?

Set `marker.color` to an array with one color per bar. Plotly applies the colors in order, and if the array is shorter than the data, the colors repeat. For colors that depend on the value, pass the numbers to `marker.color` with a `colorscale` instead, which also adds a colorbar when `showscale` is set.

# Moderate Questions (51-100)

## 51: What does Plotly.react do, and when should you use it instead of newPlot?

`Plotly.react` takes the full `data`, `layout` and `config` again and works out the smallest set of changes needed to reach the new figure. Use it when the data or settings change from the outside, such as after a fetch or a filter change, because it keeps zoom, legend toggles and other state where possible. Call `newPlot` only the first time a graph div is drawn.

```ts
async function render(points: { x: number[]; y: number[] }) {
  await Plotly.react(
    "chart",
    [{ type: "scatter", mode: "markers", ...points }],
    {
      title: { text: "Latest sample" },
    },
  );
}
```

## 52: How does uirevision keep the user's zoom and legend choices?

`uirevision` is a value on the layout, and the same value on a trace, that tells Plotly whether the user-controlled state should be kept. As long as `uirevision` stays the same between `react` calls, zoom, pan, legend toggles and axis drags are kept. Change the value when you want to reset those things, for example when the dataset changes completely.

```ts
await Plotly.react("chart", data, {
  uirevision: datasetId,
  xaxis: { title: { text: "Time" } },
});
```

## 53: How do the restyle and relayout call forms differ?

Both functions accept an object with keys that are attribute paths, or a single key and value. Dotted paths such as `'marker.color'` or `'xaxis.range'` reach nested attributes. `restyle` takes an optional array of trace indices as its last argument, and `relayout` has no trace argument because it changes the layout, which is shared by all traces.

```ts
await Plotly.restyle("chart", "marker.size", 12, [0, 2]);
await Plotly.relayout("chart", "yaxis.type", "log");
```

## 54: How do you change data and layout together with Plotly.update?

`Plotly.update` takes a trace update object, a layout update object and optional trace indices, and applies both in one call, so the chart redraws once. Use it when a change needs a new data array and a new title or axis setting at the same time, instead of calling `restyle` and `relayout` in sequence, which causes two redraws.

```ts
await Plotly.update(
  "chart",
  { y: [[3, 5, 8]] },
  { title: { text: "Updated totals" } },
  [0],
);
```

## 55: How do you stream data into a chart?

Call `Plotly.extendTraces` with the new points as arrays, one array per trace, and the trace indices. Pass `maxPoints` as the fourth argument to drop the oldest points once the trace is longer than that number. This is the standard way to build a live chart without redrawing the full dataset on every tick.

```ts
const maxPoints = 500;
setInterval(() => {
  const now = new Date().toISOString();
  const value = Math.random();
  Plotly.extendTraces("chart", { x: [[now]], y: [[value]] }, [0], maxPoints);
}, 1000);
```

## 56: How do you add and remove traces at runtime?

Use `Plotly.addTraces` with a trace or an array of traces and optional indices where they should go, and `Plotly.deleteTraces` with the indices to remove. Both return promises. Indices shift after a delete, so look up trace positions again instead of caching them when you change the list often.

```ts
await Plotly.addTraces("chart", {
  type: "scatter",
  x: [1, 2],
  y: [3, 4],
  name: "Forecast",
});
await Plotly.deleteTraces("chart", [1]);
```

## 57: How do you reorder traces?

Call `Plotly.moveTraces` with the current indices and the new indices. This changes the drawing order, and the legend order follows. The same call is useful for bringing a trace to the front so it is not hidden under a larger series.

```ts
await Plotly.moveTraces("chart", [2], [0]);
```

## 58: How do you build a grid of subplots?

Each axis can have a `domain`, an array of two numbers from 0 to 1 that says where it sits in the figure. Create one axis pair per subplot, such as `xaxis`, `yaxis`, `xaxis2` and `yaxis2`, and set each axis's `domain` and `anchor` so the axes do not overlap. Point each trace at its axis pair with its own `xaxis` and `yaxis` attributes.

```ts
const layout = {
  grid: { rows: 1, columns: 2, pattern: "independent" },
  xaxis: { domain: [0, 0.45] },
  xaxis2: { domain: [0.55, 1], anchor: "y2" },
};
```

## 59: How do you add a second y axis on the right side?

Create a second y axis, such as `yaxis2`, with `overlaying: 'y'` so it shares the plot area with the first axis, and `side: 'right'` to place it on the right. Then set `yaxis: 'y2'` on the trace that should use it. Give the axis its own title so the user knows which series it belongs to.

## 60: How do you draw reference lines and shaded bands?

Use `layout.shapes`. A shape of type `'line'` draws a line between two points, and a `'rect'` covers an area. Set `xref` and `yref` to `'x'` and `'y'` to use data coordinates, or `'paper'` to use the 0 to 1 plot area. Shapes are not traces, so they do not appear in the legend.

```ts
const layout = {
  shapes: [
    {
      type: "line",
      xref: "paper",
      x0: 0,
      x1: 1,
      yref: "y",
      y0: 100,
      y1: 100,
      line: { color: "red", dash: "dash" },
    },
  ],
};
```

## 61: How do you add annotations with arrows?

Add objects to `layout.annotations` with a `text`, the `x` and `y` position in data coordinates, and `showarrow: true` with `ax` and `ay` for the arrow offset in pixels. Annotations are not tied to a trace, so they stay in place when you hide traces. Use `plotly_clickannotation` if the user should be able to click one.

```ts
const layout = {
  annotations: [
    { x: 3, y: 8, text: "Launch", showarrow: true, ax: 0, ay: -40 },
  ],
};
```

## 62: How do you add buttons or a dropdown that change the chart?

Add an array to `layout.updatemenus`. Each menu has `buttons`, and each button has a `method` of `'restyle'`, `'relayout'` or `'update'` with the `args` that method should apply. Set `type: 'dropdown'` to show a select box instead of a row of buttons. Plotly runs the change without any JavaScript event code of yours.

```ts
const layout = {
  updatemenus: [
    {
      type: "buttons",
      buttons: [
        { label: "Linear", method: "relayout", args: ["yaxis.type", "linear"] },
        { label: "Log", method: "relayout", args: ["yaxis.type", "log"] },
      ],
    },
  ],
};
```

## 63: How do you animate a chart with frames?

A frame is an object with a `name` and a `data` array, where each entry updates the trace at the same index. Add frames to a plot that already exists with `Plotly.addFrames`, or include them in the figure object passed to `newPlot`. Then call `Plotly.animate` with the frame names and options such as `transition` and `frame` durations. Frames are a separate mechanism from `extendTraces`, and they are the right tool for a fixed set of steps.

```ts
const gd = "chart";
await Plotly.newPlot(gd, [{ type: "bar", x: ["a", "b"], y: [1, 2] }]);
await Plotly.addFrames(gd, [
  { name: "step1", data: [{ y: [3, 1] }] },
  { name: "step2", data: [{ y: [2, 4] }] },
]);
await Plotly.animate(gd, ["step1", "step2"], {
  transition: { duration: 500 },
  frame: { duration: 500, redraw: false },
});
```

## 64: How do you add a slider to a plot?

Add an array to `layout.sliders`. Each step of the slider has a `method` and `args`, the same as an updatemenu button, so each step can restyle, relayout or update the plot. Plotly draws the slider and handles dragging. Listen to `plotly_sliderchange` if you need to react to a change in your own code.

## 65: How do you set log, date and category axes?

Set the `type` attribute of an axis to `'linear'`, `'log'`, `'date'`, `'category'` or `'multicategory'`. Plotly guesses the type from the data when you leave it unset, but a value that looks like a number in a category column can be read as linear, so set `'category'` explicitly for codes such as zip codes or year labels stored as numbers.

## 66: How do you format tick labels?

Use `tickformat` with a d3-format or d3-time-format string, such as `'.2f'` for two decimals, `',.0f'` for thousands separators and `'%b %Y'` for month and year on date axes. Add `ticksuffix` or `tickprefix` for units such as `'%'` or `'$'`. Plotly also supports `tickformatstops` for changing the format by zoom level.

## 67: How do you place ticks at chosen positions?

Set `tickmode` to `'array'`, then give `tickvals` with the positions and `ticktext` with the labels to show at each one. The label array must be the same length as the position array. For evenly spaced ticks, use `dtick` with `tick0` instead.

```ts
const layout = {
  xaxis: {
    tickmode: "array",
    tickvals: [0, 50, 100],
    ticktext: ["Low", "Mid", "High"],
  },
};
```

## 68: How do you link two axes so zooming one zooms the other?

Set `matches` on the second axis to the name of the first, for example `yaxis2.matches: 'y'`, so that they share the same range. Matching axes are the usual way to build a set of small multiples that can be compared by zooming, and they keep their ranges in step when the user zooms one of them.

## 69: How do you change the drag mode of a plot?

Set `layout.dragmode` to `'zoom'`, `'pan'`, `'select'`, `'lasso'`, `'drawline'` or `'drawrect'`, depending on what a click and drag should do. Changing it with `Plotly.relayout` applies it immediately, which is useful for a custom toolbar. The modebar buttons for the same modes call this for you.

## 70: How do you get the points inside a selection?

Listen to `plotly_selected` on the graph div. The event's `points` array holds the selected points, and `range` gives the x and y bounds of a box selection. Set `dragmode` to `'select'` or `'lasso'` first. Guard against an empty selection, and listen to `plotly_deselect` as well so your own state resets when the user clicks away.

```ts
gd.on("plotly_selected", (event) => {
  if (!event || event.points.length === 0) return;
  const ids = event.points.map((p) => p.customdata);
  console.log("selected", ids);
});
```

## 71: How do you sync the zoom of one chart to another?

Listen to `plotly_relayout` on the first chart and read the new range from the event data. Plotly reports keys such as `'xaxis.range[0]'` and `'xaxis.range[1]'`, or `'xaxis.autorange': true` after a reset. Pass those values to `Plotly.relayout` on the second chart, and guard against loops by ignoring events that your own update caused.

```ts
let syncing = false;
gd1.on("plotly_relayout", (ev) => {
  if (syncing || ev["xaxis.range[0]"] === undefined) return;
  syncing = true;
  Plotly.relayout(gd2, {
    "xaxis.range": [ev["xaxis.range[0]"], ev["xaxis.range[1]"]],
  }).finally(() => {
    syncing = false;
  });
});
```

## 72: How do you control number formatting in hover labels?

Use `hoverformat` on an axis to set the format of values in hover labels, and `hovertemplate` with a d3-format specifier such as `%{y:,.2f}` on the trace for the most control. Without them, Plotly picks a format from the data, which can show more digits than you want in a financial chart.

## 73: How do you add error bars?

Add an `error_y` object to a trace with an `array` of positive error lengths, or with `type: 'percent'` or `'constant'` and a `value`. Set `symmetric: false` with `arrayminus` to give different lower and upper errors. Error bars use the line color by default, so set `error_y.color` when they need to stand out.

```ts
{
  type: 'scatter',
  mode: 'markers',
  x: [1, 2, 3],
  y: [4, 6, 5],
  error_y: { type: 'data', array: [0.5, 0.8, 0.4], visible: true },
}
```

## 74: How do you configure a heatmap and its colorbar?

Use a `heatmap` trace with `z` as a two dimensional array, plus `x` and `y` labels for the cells. Set `colorscale` to a named scale such as `'Viridis'` or an array of `[position, color]` pairs. Set `zmin` and `zmax` to fix the color range across charts, and use `colorbar` with a `title` for its label.

## 75: How do you draw a box plot with the individual points?

Use a `box` trace with `y` values and set `boxpoints` to `'all'` to show every point, or `'outliers'` to show only points beyond the whiskers. Set `jitter` to spread points horizontally so they do not overlap, and `pointpos` to move them relative to the box. Set `boxmean: true` to draw the mean as a dashed line.

## 76: How do you draw a violin plot?

Use a `violin` trace with `y` values. Set `box.visible: true` to draw a box plot inside the violin, `meanline.visible: true` to show the mean, and `points: 'all'` or `'outliers'` to overlay the data points. Use `side: 'positive'` or `'negative'` to draw half a violin, which is a common way to compare two groups on one axis.

## 77: How do you draw a candlestick chart?

Use a `candlestick` trace with `open`, `high`, `low` and `close` arrays, and a date or category `x` array. Plotly colors rising and falling candles with `increasing` and `decreasing` objects that hold the `line.color`. The `ohlc` trace draws the same data as bars with tick marks instead of solid bodies.

## 78: How do you make a Sankey diagram?

Use a `sankey` trace with a `node` object that holds the `label` list and a `link` object with `source`, `target` and `value` arrays. Each source and target is an index into the node labels. Since v4.4.0 you can show text on the links with `link.textinfo` and `link.texttemplate`, which is off by default.

```ts
{
  type: 'sankey',
  node: { label: ['Search', 'Social', 'Signup', 'Churn'] },
  link: { source: [0, 1, 0], target: [2, 2, 3], value: [40, 25, 10] },
}
```

## 79: How do you build a treemap or sunburst from a hierarchy?

Use a `treemap` or `sunburst` trace with flat arrays of `ids`, `labels`, `parents` and `values`. A node is a child of the id listed in its `parents` entry, and the root has an empty string as its parent. Set `branchvalues` to `'total'` when a parent's value already includes its children, or to `'remainder'` when only the leftover space should count.

## 80: How do you draw a choropleth map of countries?

Use a `choropleth` trace with `locations` and `z`, and set `locationmode` to `'ISO-3'` when your location codes are three-letter country codes. Pass a `colorscale` and a `colorbar` so the values can be read. Plotly matches the codes against its built-in boundary data, so a code it does not recognize is not drawn. Check your codes against the ISO standard before you ship the map.

## 81: What changed in how geo maps fit their view?

In v4.0 the `layout.geo.fitbounds` default changed from `false` to `'locations'`, so a geo subplot now zooms to the data on first render. If your existing maps suddenly show a different area, set `fitbounds: false` to get the old fixed view back, or set explicit `center` and `projection` values. This is a breaking change for maps that relied on the default view.

## 82: How do you put points on a basemap?

Use a `scattermap` trace with `lat`, `lon` and optional `marker` settings, and set `layout.map` for the center, zoom and `style`. Since v4.0 the map traces use MapLibre rather than Mapbox, and the access token option was removed, so there is no token to set. Use `densitymap` for a heat-style density layer and `choroplethmap` for filled regions on the same basemap.

```ts
await Plotly.newPlot(
  "map",
  [
    {
      type: "scattermap",
      lat: [40.7, 51.5],
      lon: [-74.0, -0.12],
      mode: "markers",
      marker: { size: 12 },
    },
  ],
  {
    map: { center: { lat: 30, lon: 0 }, zoom: 1 },
    margin: { t: 0, b: 0, l: 0, r: 0 },
  },
);
```

## 83: What happened to the mapbox traces?

Plotly v3 deprecated the `scattermapbox`, `choroplethmapbox` and `densitymapbox` traces, and v4.0 removed them, along with the `mapbox` subplot and the `mapboxAccessToken` config option. To migrate, rename the trace types to `scattermap`, `choroplethmap` and `densitymap`, change `mapbox` in the layout to `map`, and drop the access token. Check the style URL you use, because the new map styles come from MapLibre.

## 84: How do you apply a consistent theme to every chart?

Build a template with `Plotly.makeTemplate` from a figure you have styled, then set it on each layout with `layout.template`. The template stores fonts, colors, grid lines and default trace styles, so charts that use it look the same. Call `Plotly.setPlotConfig` for config defaults that should apply to every new plot.

```ts
const template = Plotly.makeTemplate({ data, layout: styledLayout });
await Plotly.newPlot("chart-a", dataA, { template });
```

## 85: How do you set the locale for number and date formatting?

Load a locale bundle from the dist folder, which registers it with plotly.js, then set the locale. You can call `Plotly.setPlotConfig({ locale: 'de-CH' })` for every chart, or pass `locale` in the config of one plot. The locale changes the decimal and thousands separators, month names and the labels of buttons such as the modebar.

```html
<script src="plotly.js"></script>
<script src="plotly-locale-de-ch.js"></script>
<script>
  Plotly.newPlot("chart", data, layout, { locale: "de-CH" });
</script>
```

## 86: How do you add a custom button to the modebar?

Pass an array of button objects to `config.modeBarButtonsToAdd`. Each button has a `name`, an `icon` and a `click` handler that receives the graph div and the mouse event. It suits an action such as "reset my filters" that the default toolbar does not offer.

```ts
await Plotly.newPlot("chart", data, layout, {
  modeBarButtonsToAdd: [
    {
      name: "Reset filters",
      title: "Reset filters",
      icon: Plotly.Icons.home,
      click: (gd) => Plotly.relayout(gd, { "xaxis.autorange": true }),
    },
  ],
});
```

## 87: How do you remove modebar buttons you do not want?

Pass button names in `config.modeBarButtonsToRemove`, such as `'sendChartToCloud'`, `'toImage'` or `'select2d'`. The names are case-insensitive, and you can also pass a category name such as `'hovercompare'` to remove a group of hover buttons. To rebuild the toolbar completely, set `modeBarButtons` to an array of groups.

## 88: Why does the cloud button matter in v4?

Plotly v4.0 made the "Upload to Cloud" button show by default, with the cloud URL set to `cloud.plotly.com`. That button sends the chart data to a server outside your application, so it is a privacy concern for private data. Remove it with `modeBarButtonsToRemove: ['sendChartToCloud']`, or use `plotlyServerURL` to point it at a server you control.

## 89: How do you export a chart with a transparent background?

Pass `setBackground: 'transparent'` in the options for `toImage` or `downloadImage`. The default is `'opaque'`, which fills the background with the paper color, so a transparent export keeps the page color visible. You can also pass a function that receives the graph div and the background color to set your own background.

## 90: How do you style hover labels?

Use `layout.hoverlabel` with `bgcolor`, `bordercolor` and `font` to set the default for the whole plot, and set `hoverlabel` on a trace to override it for that trace. The font size and family apply to every line of the label. Keep the labels short on touch devices, because the label covers part of the chart.

## 91: How do you check a figure for mistakes during development?

Call `Plotly.validate(data, layout)` before drawing. It returns an array of issues, each with the path to the bad attribute and a message, and an empty array means the figure is valid. Plotly also logs warnings in the console for many problems, so use `validate` in tests or in a dev-only check rather than in production.

```ts
const issues = Plotly.validate(data, layout);
if (issues.length > 0) console.warn(issues);
```

## 92: When should you switch from scatter to scattergl?

Use `scattergl` when a scatter plot has tens of thousands of points or more and the normal SVG version is slow to draw or hover. It draws points with WebGL, which is much faster for large numbers of points, but it has fewer features, and its text and some styling options differ from `scatter`. Measure the difference with your own data before you switch.

## 93: How do you show values inside the cells of a heatmap?

Set `texttemplate` on the heatmap to a format such as `'%{z:.1f}'`, which writes each cell's value on it. Set `textfont` to control its size and color, and use a light or dark color that reads on each cell color. For long values, use a shorter format or a larger chart rather than shrinking the font too far.

## 94: How do you fill the area under or between lines?

Set `fill` on a scatter trace. `'tozeroy'` fills down to y equals zero, `'tonexty'` fills to the trace before it, and `'toself'` closes the path around its own points. Set `fillcolor` to a color with some transparency so overlapping fills stay readable. Use `'tonexty'` with two traces to draw a confidence band.

## 95: How do you make a bubble chart?

Use a `scatter` trace with `mode: 'markers'` and set `marker.size` to an array of values. Set `marker.sizemode` to `'area'` so the area of each bubble matches its value, which is more accurate than a radius. Use `marker.sizeref` to scale the bubbles so the largest one is not too big for the plot.

```ts
{
  type: 'scatter',
  mode: 'markers',
  x: [1, 2, 3],
  y: [4, 2, 5],
  marker: { size: [20, 60, 120], sizemode: 'area', sizeref: 0.5 },
}
```

## 96: How do you draw a polar chart?

Use `scatterpolar` or `barpolar` traces with `r` for the radius and `theta` for the angle. Set `thetaunit` to `'degrees'` or `'radians'`, and set `layout.polar.radialaxis` to control the range and tick labels. Polar charts are useful for cyclic data such as wind direction or hours in a day.

## 97: How do you draw a parallel coordinates plot?

Use a `parcoords` trace with a `dimensions` array. Each dimension has a `label` and `values`, and Plotly draws one vertical axis for each. Users can drag the axes to reorder them and brush a range on each one to filter lines. Parallel coordinates are part of the gl2d and strict bundles, so check your bundle if the trace does not render.

## 98: How do you draw a funnel chart?

Use a `funnel` trace with `y` for the stage names and `x` for the values. Each stage is drawn narrower than the one above by its value. Set `textinfo` to `'value+percent initial'` to show each stage's value and its percentage of the first stage. Use `funnelarea` when you want a pie-like funnel without a fixed axis.

## 99: How do you put a table in a figure?

Use a `table` trace with `header.values` and `cells.values`, which are arrays of columns. Set `header.fill` and `cells.fill` to colors, and use `columnwidth` to change the width of each column. A table is handy for a summary next to a chart, although it is not a substitute for a real data table in the page.

## 100: How do you use the same chart for two different data sets in one figure?

Put both data sets in the trace array and set each trace's `legendgroup` so they toggle together, or use `visible` on each one to switch between views. For a view switch that the user controls, add a dropdown with `updatemenus` that calls `restyle` for the traces. Keep one figure for both views so that zoom and layout state are kept when the user switches.

# Advanced Questions (101-150)

## 101: When should you use WebGL traces, and what do they give up?

WebGL traces such as `scattergl`, `scatter3d` and `surface` draw on the GPU, so they handle very large point counts and 3D views that SVG cannot keep up with. The cost is that they are drawn on a `<canvas>` rather than in SVG, so their elements are not in the DOM for styling or accessibility tools, and some features that work on SVG traces are missing or behave differently. Pick them after you have measured the SVG version and found it too slow.

## 102: What limits apply to WebGL contexts, and what happens on context loss?

Browsers cap the number of active WebGL contexts on a page, and each plot that uses GL traces needs one. When the browser discards a context, for example under memory pressure, plotly.js emits `plotly_webglcontextlost`. Listen for it and redraw the chart or show a message, because the canvas stops updating until the context is restored.

```ts
gd.on("plotly_webglcontextlost", () => {
  console.warn("WebGL context lost; redrawing the chart");
  Plotly.react(gd, data, layout);
});
```

## 103: How do you free WebGL resources in a single page app with many charts?

Call `Plotly.purge` on each graph div before you remove it, so the GL context and the internal state are released. Plotly does not clean up when you just remove the element from the DOM, so a route change that drops charts without purging can leave contexts behind. Keep a list of the charts a view creates and purge them in the cleanup step of your framework.

## 104: Why do 3D traces need a separate bundle, and what is in the gl3d one?

The 3D traces depend on the WebGL and 3D modules, which add weight that 2D pages do not need. The gl3d partial bundle includes the 3D trace types, such as `scatter3d`, `surface` and `mesh3d`, with the shared modules they need. Load it instead of the full bundle when your page only shows 3D charts, so you do not ship the map and finance code.

## 105: How do you set the camera of a 3D scene?

Set `layout.scene.camera` with `eye`, `center` and `up` vectors. `eye` is the position of the camera, relative to the center of the scene in normalized coordinates, and `center` is the point the camera looks at. Changing these with `Plotly.relayout` on a key such as `'scene.camera'` moves the view without redrawing the data.

```ts
const layout = {
  scene: {
    camera: {
      eye: { x: 1.4, y: 1.4, z: 0.8 },
      center: { x: 0, y: 0, z: 0 },
      up: { x: 0, y: 0, z: 1 },
    },
  },
};
```

## 106: How do aspectmode and aspectratio work in a 3D scene?

`aspectmode` controls how the three axes are scaled relative to each other. `'auto'` lets Plotly choose, `'cube'` makes all axes the same length on screen, and `'data'` scales them to the real data ranges. Set `aspectratio` with `x`, `y` and `z` values to fix the proportions when you use `'manual'`. Use `'data'` when the real scale matters, because `'cube'` can distort a flat dataset.

## 107: Which 3D trace should you choose?

`scatter3d` draws points or lines in 3D and is right for sparse samples. `surface` draws a grid of heights from a two dimensional `z` array and is right for functions and terrain. `mesh3d` draws a triangulated surface from vertex and face data, which suits meshes from a CAD or scientific pipeline. Choose the one whose input shape matches your data, because converting between the shapes costs more than the rendering.

## 108: When are isosurface, volume, streamtube and cone traces used?

These traces show volumetric data, where each point has a value in 3D space. `isosurface` draws the surface where the value equals a chosen level, `volume` draws shaded volume rendering, `streamtube` shows flow lines for vector fields, and `cone` draws arrows for vector directions. They are useful for scientific and engineering datasets, and they need a grid of values, so they are rarely the right choice for ordinary business charts.

## 109: What replaced the gl3d cameraposition attribute?

Plotly v3 removed the deprecated `gl3d.cameraposition` attribute, which had been replaced by `gl3d.camera`. In current versions the 3D settings live under `layout.scene`, so the camera is `layout.scene.camera`. Change any code that still sets `cameraposition` to write `scene.camera` with `eye`, `center` and `up`, and check the scene name if you have several 3D subplots.

## 110: How do you put two 3D scenes side by side?

Name each scene, such as `scene` and `scene2`, and set a `domain` on each one so that they sit in separate parts of the figure. Point each 3D trace at its scene with the `scene` attribute, for example `scene: 'scene2'`. Each scene has its own camera, so zooming one does not move the other.

## 111: What does plotGlPixelRatio do?

`plotGlPixelRatio` in config sets the pixel ratio that WebGL traces render at, which decides how sharp their canvas is on high density screens. A higher value gives a sharper image but uses more memory and GPU time. Lower it when a page with many GL charts is slow, and raise it when the charts look blurry on retina displays.

## 112: Which partial bundles are available and what does each include?

Plotly publishes several partial bundles on npm and the CDN, each with the trace modules it needs. `basic` has `bar`, `pie` and `scatter`. `cartesian` covers the common 2D charts, `geo` covers geographic plots, `gl2d` covers WebGL 2D with `scattergl` and `parcoords`, `gl3d` covers the 3D traces, `map` covers the MapLibre traces, `finance` covers financial charts and `strict` covers nearly every trace type in a CSP friendly build. Pick the smallest one that covers your traces.

## 113: How do you build a custom bundle with only the traces you need?

Clone the plotly.js repository at the tag you want, install its dependencies, and run `npm run custom-bundle -- --traces scatter,scattergl`. The output goes to `dist/` as `plotly-custom.min.js` by default. Pass `--out` to change the file name, and `--unminified` to skip compression. Use `--strict` to pick the strict trace variants where they exist.

## 114: Why is the scatter trace in every custom bundle?

The `scatter` module is a shared dependency that the rest of the library expects to be present, so it is included in every bundle even when you do not list it. The custom bundle guide says this may change in the future, so list `scatter` explicitly if your code uses it. Do not rely on it being there for other trace types.

## 115: How does a strict Content Security Policy affect plotly.js?

A strict CSP blocks inline styles and some dynamically generated code, which older versions of plotly.js relied on. Plotly v3 removed inline styles that broke these policies, and the `strict` partial bundle builds the regl based traces without function constructors. The dist README says the strict build is about 10 percent larger, because the regl based traces are built without function constructors, so use it only when your policy requires it.

## 116: How does Plotly.register add custom modules?

`Plotly.register` takes one or more module descriptors and adds them to the library at runtime. A trace module has `moduleType: 'trace'`, a `name`, `categories` and `meta`, and a locale module has `moduleType: 'locale'` with a `name`, `dictionary` and `format`. Use it to add a custom trace type or a locale in a custom bundle, and register before the first chart draws.

## 117: How do you avoid loading the whole library in a large app?

Choose a partial bundle or a custom bundle that covers only the traces you use, and import it with the same pattern you use for the full library. In a bundler, the difference is the package you install, such as `plotly.js-cartesian-dist-min`, and the import that goes with it. Load the chart code with a dynamic import on the route or view that needs it, so the rest of the app does not pay for it.

## 118: Why does plotly.js fail during server rendering?

Plotly needs `window`, `document` and layout measurements to draw, and none of those exist in Node or during a server render. Importing the library on the server can fail when it touches the browser globals, and drawing to a graph div that does not exist yet is an error. Load plotly.js with a dynamic import inside an effect or on the client only, and render a placeholder with the same size on the server.

## 119: How do you test code that calls plotly.js?

jsdom does not implement the SVG layout calls that Plotly uses to measure text and axes, so a chart drawn in a jsdom test may throw or produce empty output. Test the data transformation and the figure object as plain values, and mock `Plotly.newPlot` and `Plotly.react` in unit tests. Check the rendered chart in a real browser with a tool such as Playwright, and compare a screenshot when the look matters.

## 120: How do you remove event listeners you added?

Call `gd.removeAllListeners('plotly_click')` with the event name to remove every listener for that event on one graph div. Remove listeners explicitly when the chart stays on screen and only the handler changes, so the old closure is not kept alive. Purging the chart is still the step that releases the plot's own state.

## 121: What is the order of events when a chart draws or updates?

Plotly emits `plotly_beforeplot` before drawing and `plotly_afterplot` after it, for every full draw. A `Plotly.react` call emits `plotly_react` as well, and `Plotly.restyle`, `Plotly.relayout` and `Plotly.update` emit their own named events once the change is applied. Do not assume a fixed order between the update events, because a single user action can trigger several of them.

## 122: How does plotly_beforehover work?

`plotly_beforehover` fires before the hover label is computed. If your handler returns `false`, Plotly cancels the hover for that event, which is a way to stop hover labels in some areas of a chart. It receives the raw DOM mouse event, not the processed point data, so use it for input rules rather than for reading values.

## 123: How do you override the default legend click behavior?

Subscribe to `plotly_legendclick` and return `false` from the handler to stop Plotly from toggling the trace. Your code then decides what happens, such as isolating the trace or opening a panel. The same return value works for `plotly_legenddoubleclick`, which lets you assign double click to a different action.

## 124: What changed in hoveranywhere and clickanywhere data in v4.0?

In v4.0 the `xvals` and `yvals` in those events hold the actual data values rather than the internal calculated values. On date and category axes, they are now strings instead of numbers, so code that did arithmetic on them needs to parse them first. Linear and log axes return numbers as before. Check any handler that reads these values when you upgrade.

## 125: How do you make hover and click events handle large numbers of points?

Set `hoveron` on the trace to limit hover to points, fills or both, and avoid attaching expensive work to `plotly_hover`, because it fires on every mouse move. Debounce or throttle your handler and do the heavy work on `plotly_click`. For very large traces, set `hoverinfo: 'none'` when the default label is not needed, because the label work runs for each hover.

## 126: What changed about colors in v4.0?

v4.0 switched the color parser from TinyColor to culori. Newer CSS color formats now work, such as `#ff0000aa`, `rgb(255 0 0 / 0.5)`, `oklch()` and `color()`. Some older inputs stopped working: `hsv()` strings are no longer accepted, and color strings that are not valid CSS are rejected, such as `hsl(120, 50% 50%)` with a mix of commas and spaces.

## 127: Why did a color that worked in v3 turn black or disappear after upgrading?

In v4 an invalid color string is rejected rather than guessed at, so a color that was silently accepted before can now fall back to a default. Also, `rgb()` strings with decimal fractions from 0 to 1 are no longer read as percentages of 255. Check every color in your data and config for valid CSS syntax, and test the chart after upgrading, because the default color is not always what you expect.

## 128: What did v4.0 change about rgb alpha?

Before v4.0, `rgb()` ignored a fourth alpha argument, so `rgb(255, 0, 0, 0.5)` drew an opaque red. Since v4.0, `rgb` and `rgba` are treated as aliases, and the alpha is honored. A chart that relied on the old opaque result will now show transparency, so review fills and lines that use `rgb` with four values.

## 129: Did v4.0 change the text contrast of labels?

Yes. Contrasting text and border colors are now chosen by WCAG contrast ratio. A label on a saturated mid-tone fill can switch from dark text to white text compared with v3. This is good for accessibility, but it can change how a chart looks after the upgrade, so check charts with strong colors visually.

## 130: What changed in v4.0 for axis tick mode and splom matching?

Two defaults changed. An overlaying axis now uses `tickmode: 'sync'` by default, so its ticks line up with the axis it overlays, which matters for double axis charts. The `splom.axis.matches` default changed from `false` to `true`, so scatter plot matrix axes share their ranges unless you turn it off. Set those attributes explicitly if your existing charts depend on the old values.

## 131: What is the Node version requirement for plotly.js?

The plotly.js package declares `engines.node` as `>=22.0.0` in v4, and the custom bundle guide lists Node 22 with npm 10 for building from source. The v3 line required Node 18 for development. If your build servers run an older Node, npm will warn about the engine mismatch, so upgrade the servers before you upgrade plotly.js rather than ignoring the warning.

## 132: What did v3 remove from the layout and traces?

Plotly v3 removed the string form of `title` and the old title attributes, such as `titlefont` and `titleside`, in favor of `title.text`, `title.font` and `title.side`. It also removed `bardir` in favor of `orientation`, the `annotation.ref` attribute in favor of `xref` and `yref`, and the deprecated `autotick` attributes on cartesian axes. Search your code for these names when you migrate.

## 133: What did v3 remove from the traces and subplots?

v3 dropped the deprecated `pointcloud` and `heatmapgl` traces and the `gl2d` subplot, so move those charts to `scattergl` and `heatmap`. It also dropped the surface `zauto`, `zmin` and `zmax` attributes, which you replace with the `cmin` and `cmax` style attributes of the surface trace, and it dropped the deprecated `plot3dPixelRatio` config option. Check each change against the v3 changelog before you rely on a replacement.

## 134: What did v3 remove from the API and the loader?

v3 dropped `transforms` from the API, so data transformation code must be rewritten in your application, and it dropped jQuery events support, so `$(gd).on(...)` no longer works and you should use `gd.on(...)`. It also removed the AMD support from the bundle header, so loaders that expect AMD need a different bundle or an ES module import.

## 135: What did v3 change about the build?

Plotly switched its build from webpack to esbuild, which allows modern JavaScript syntax in the source instead of ES5. The build no longer includes code for Internet Explorer. For application developers, this mostly means newer browsers are required and the bundle is built differently, so re-test custom bundles after upgrading.

## 136: What did v4.0 remove for Chart Studio?

v4.0 removed the config attributes `showLink`, `linkText`, `sendData`, `showSources` and `showEditInChartStudio`, together with the trace attribute `stream`. It also removed every `*src` attribute and `layout.hidesources`. Code that set these will still run, but the options no longer do anything, so delete them to keep your config honest.

## 137: How do you migrate from v2 to v4 in a sensible order?

Upgrade one major version at a time, starting from v2 to v3 and then to v4, and fix the removed attributes at each step. Search the code for the names listed in the changelog, run the charts in a browser, and compare them with the previous version. Then review the v4 default changes, such as geo fitbounds, color parsing and the cloud button, before you release.

## 138: What changed with MathJax in plotly.js?

v4.0 dropped support for MathJax v2 and added support for MathJax v3 and v4. Before the fix, a page that loaded an unsupported MathJax version could stop plots from rendering, and v4.0 fixed that case. If your labels use TeX, load a supported MathJax version and test a chart with a TeX label after the upgrade.

## 139: What security issue was fixed in MathJax text in v4.2?

Plotly v4.2 fixed an XSS issue where `javascript:` URLs in MathJax `\href` macros could run script. Plotly now sanitizes the links in MathJax rendered text. The lesson for your own code is the same: never trust text from users or an API when it reaches a chart label, and upgrade plotly.js when a security fix ships.

## 140: How do you keep user data from injecting HTML into labels and titles?

Plotly accepts a small set of HTML tags in titles, tick labels, hover text and annotations, such as `<b>`, `<i>`, `<br>`, `<sup>` and `<a>`. Treat every string from users or an API as untrusted, and escape the characters that have meaning in that markup before you put the string into a title, `hovertemplate` or annotation text. Do not build hover text by concatenating raw input, and avoid `javascript:` links in any label.

## 141: How do you make a plotly.js chart accessible?

The SVG elements in a chart are not a complete accessibility tree, so the chart alone does not serve screen reader users. Give the container a clear `aria-label` or a text summary near it, and put the underlying data in a real table or list that a user can read. Check the palette itself for contrast, and do not rely on color alone. The automatic label contrast in v4 helps text on filled areas, but it does not replace that check.

## 142: How do you make a chart resize with its container?

Set `responsive: true` in config for a simple window resize, and watch the container with a `ResizeObserver` when the chart lives in a panel that changes size without a window resize. In the observer callback, call `Plotly.Plots.resize(gd)`, and debounce the callback so that a drag does not redraw on every pixel. The `responsive` option is slated for removal in v5, so the observer approach is the safe long term choice.

```ts
const observer = new ResizeObserver(() => {
  Plotly.Plots.resize(gd);
});
observer.observe(gd.parentElement as HTMLElement);
```

## 143: How do you reduce the cost of large data sets?

Use typed arrays such as `Float64Array` for the numeric arrays, which Plotly accepts, to cut memory and parsing time. Use `scattergl` for large point counts, and use `extendTraces` with `maxPoints` for streams, so the data set does not grow without limit. Aggregate or sample the data on the server when the user cannot see the difference, because drawing fewer points is almost always faster than optimizing the drawing.

## 144: Why is Plotly.react cheaper than newPlot for updates?

`newPlot` creates the SVG, the modebar and the internal state from nothing each time. `Plotly.react` compares the new figure with the one already drawn and updates only what changed, so the chart keeps its DOM and its user state. The comparison is still a full pass over the figure, so a huge figure is not free to update, and restyle or extendTraces can be faster when only a few values change.

## 145: How do you avoid memory leaks when you redraw charts?

Call `Plotly.purge` before you call `newPlot` on a graph div that already has a chart, or reuse the same element with `Plotly.react`. Remove the event listeners you added, and stop any timers, such as the `setInterval` that feeds `extendTraces`. Heap snapshots in the browser dev tools are the best way to find a leak that is caused by a chart you forgot to purge.

## 146: When should you use react-plotly.js instead of plotly.js directly?

Use react-plotly.js when your app is built with React and you want a component that handles mounting, updating and unmounting the chart for you. Use the plain library when the chart lives outside a framework, when you need to control the update calls exactly, or when your framework has no wrapper you trust. The wrapper calls the same `react` and `purge` functions under the hood, so the same rules about cleanup and bundle size still apply.

## 147: How do you export a chart for a PDF report?

Export the chart with `Plotly.toImage` as `svg` or `png` at the size you need, then embed the image in the document with your report tool. Use SVG when the report tool accepts vector images, and a PNG with a higher `scale` when it does not. Set `setBackground: 'transparent'` if the page has its own background. Charts with many points produce large SVG files, so consider a PNG at a higher scale for those.

## 148: What licensing and attribution points apply to plotly.js?

The library is MIT licensed, so you can use and redistribute it in commercial products as long as the license notice stays with it. The map and boundary data that Plotly uses comes from other sources with their own terms, so check the attribution rules for the basemap style you choose, and do not assume the MIT license covers the map tiles or the data you load into a chart.

## 149: When should you choose a different charting library over plotly.js?

Choose plotly.js when you need scientific, 3D, statistical, financial or geographic charts in one library, and when you want the same figure to work across Python, R and JavaScript. Choose a lighter library such as Chart.js when you only need a few standard 2D charts and bundle size matters most. Choose D3 when you need full control over every pixel, and consider Apache ECharts or Highcharts when you need a large set of ready made interactive charts with commercial support.

## 150: How would you design a dashboard with thirty live charts on plotly.js?

Use `scatter` for most charts and switch to `scattergl` only for the ones with many points, then share one partial bundle that covers the traces in use. Keep the chart state in your app, drive updates with `Plotly.react` or `extendTraces`, and give each chart a `uirevision` so user zoom survives data refreshes. Purge charts when their panels close, use `ResizeObserver` for layout changes, and load the chart code lazily so the first page load stays quick.
