# uPlot Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 questions and answers about uPlot: 50 easy, 50 moderate and 50 advanced. The answers target uPlot 1.6.32, the latest version on npm at the time of writing, and they follow its TypeScript declarations. Code examples are TypeScript, and the examples that draw a chart assume a browser DOM.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is uPlot?](#1-what-is-uplot)
- [2: How is uPlot different from Chart.js or Apache ECharts?](#2-how-is-uplot-different-from-chartjs-or-apache-echarts)
- [3: Which chart types does uPlot draw?](#3-which-chart-types-does-uplot-draw)
- [4: How do you install uPlot?](#4-how-do-you-install-uplot)
- [5: Why do you import the uPlot CSS file?](#5-why-do-you-import-the-uplot-css-file)
- [6: What arguments does the uPlot constructor take?](#6-what-arguments-does-the-uplot-constructor-take)
- [7: What do width and height measure?](#7-what-do-width-and-height-measure)
- [8: What is the AlignedData format?](#8-what-is-the-aligneddata-format)
- [9: Why must every array in the data have the same length?](#9-why-must-every-array-in-the-data-have-the-same-length)
- [10: How does uPlot show null values?](#10-how-does-uplot-show-null-values)
- [11: Why does the series array start with an empty object?](#11-why-does-the-series-array-start-with-an-empty-object)
- [12: What does series.label do?](#12-what-does-serieslabel-do)
- [13: Which scale does a series use by default?](#13-which-scale-does-a-series-use-by-default)
- [14: How do you set the color, width and dash of a line?](#14-how-do-you-set-the-color-width-and-dash-of-a-line)
- [15: How do you fill the area under a line?](#15-how-do-you-fill-the-area-under-a-line)
- [16: How do you use a plain numeric x-axis instead of time?](#16-how-do-you-use-a-plain-numeric-x-axis-instead-of-time)
- [17: What is a scale in uPlot?](#17-what-is-a-scale-in-uplot)
- [18: What do the axis side values mean?](#18-what-do-the-axis-side-values-mean)
- [19: How do you add a title and axis labels?](#19-how-do-you-add-a-title-and-axis-labels)
- [20: How do you hide the legend?](#20-how-do-you-hide-the-legend)
- [21: What does the live value in the legend show?](#21-what-does-the-live-value-in-the-legend-show)
- [22: How do you hide the cursor crosshair?](#22-how-do-you-hide-the-cursor-crosshair)
- [23: How do you change the axis colors and fonts?](#23-how-do-you-change-the-axis-colors-and-fonts)
- [24: How do you show or hide a series at runtime?](#24-how-do-you-show-or-hide-a-series-at-runtime)
- [25: What does the default drag gesture do?](#25-what-does-the-default-drag-gesture-do)
- [26: How do you update the chart with new data?](#26-how-do-you-update-the-chart-with-new-data)
- [27: How do you resize a uPlot chart?](#27-how-do-you-resize-a-uplot-chart)
- [28: What does destroy do, and when should you call it?](#28-what-does-destroy-do-and-when-should-you-call-it)
- [29: Can uPlot run on the server, for example during SSR?](#29-can-uplot-run-on-the-server-for-example-during-ssr)
- [30: What unit do timestamps use, and how do you switch to milliseconds?](#30-what-unit-do-timestamps-use-and-how-do-you-switch-to-milliseconds)
- [31: How do you show dates on the x axis?](#31-how-do-you-show-dates-on-the-x-axis)
- [32: What does uPlot.fmtDate do?](#32-what-does-uplotfmtdate-do)
- [33: How do you add a series after the chart is created?](#33-how-do-you-add-a-series-after-the-chart-is-created)
- [34: What are CSS pixels and canvas pixels in uPlot?](#34-what-are-css-pixels-and-canvas-pixels-in-uplot)
- [35: What is uPlot.pxRatio?](#35-what-is-uplotpxratio)
- [36: How do you turn grid lines on or off?](#36-how-do-you-turn-grid-lines-on-or-off)
- [37: What are ticks, and how do you style them?](#37-what-are-ticks-and-how-do-you-style-them)
- [38: What does the padding option do?](#38-what-does-the-padding-option-do)
- [39: How do you fix the y-axis range?](#39-how-do-you-fix-the-y-axis-range)
- [40: What is a band?](#40-what-is-a-band)
- [41: How do you format the values in the legend?](#41-how-do-you-format-the-values-in-the-legend)
- [42: How do you show markers on the data points?](#42-how-do-you-show-markers-on-the-data-points)
- [43: What does cursor.focus do?](#43-what-does-cursorfocus-do)
- [44: How do you read the current limits of a scale?](#44-how-do-you-read-the-current-limits-of-a-scale)
- [45: What is the class option on a series for?](#45-what-is-the-class-option-on-a-series-for)
- [46: What is plot.data?](#46-what-is-plotdata)
- [47: What is plot.root?](#47-what-is-plotroot)
- [48: Can you change the chart background color?](#48-can-you-change-the-chart-background-color)
- [49: How do you give a chart an accessible name?](#49-how-do-you-give-a-chart-an-accessible-name)
- [50: Is uPlot free to use in commercial projects?](#50-is-uplot-free-to-use-in-commercial-projects)

### Moderate Questions (51-100)

- [51: How do you set up two y axes with separate scales?](#51-how-do-you-set-up-two-y-axes-with-separate-scales)
- [52: How do you pad the automatic y range?](#52-how-do-you-pad-the-automatic-y-range)
- [53: How do you compute the y range with a function?](#53-how-do-you-compute-the-y-range-with-a-function)
- [54: How do you make a logarithmic scale?](#54-how-do-you-make-a-logarithmic-scale)
- [55: What is an arcsinh scale, and when do you use it?](#55-what-is-an-arcsinh-scale-and-when-do-you-use-it)
- [56: How do you stop one series from affecting the y range?](#56-how-do-you-stop-one-series-from-affecting-the-y-range)
- [57: How do you control the spacing between y-axis ticks?](#57-how-do-you-control-the-spacing-between-y-axis-ticks)
- [58: How do you set the tick positions with splits?](#58-how-do-you-set-the-tick-positions-with-splits)
- [59: How do you hide some tick labels but keep the ticks?](#59-how-do-you-hide-some-tick-labels-but-keep-the-ticks)
- [60: How do you rotate the x-axis labels?](#60-how-do-you-rotate-the-x-axis-labels)
- [61: How do you format axis numbers with units or thousands separators?](#61-how-do-you-format-axis-numbers-with-units-or-thousands-separators)
- [62: How do you move the legend into your own container?](#62-how-do-you-move-the-legend-into-your-own-container)
- [63: What does legend.isolate do?](#63-what-does-legendisolate-do)
- [64: How do you control which axis a drag zooms?](#64-how-do-you-control-which-axis-a-drag-zooms)
- [65: How do you zoom in from a button?](#65-how-do-you-zoom-in-from-a-button)
- [66: How do you show a selection without zooming?](#66-how-do-you-show-a-selection-without-zooming)
- [67: How do you run code when the user finishes a selection?](#67-how-do-you-run-code-when-the-user-finishes-a-selection)
- [68: What does cursor.hover.prox control?](#68-what-does-cursorhoverprox-control)
- [69: How do you show a hover point on only one series?](#69-how-do-you-show-a-hover-point-on-only-one-series)
- [70: How do you map a mouse position to a data index?](#70-how-do-you-map-a-mouse-position-to-a-data-index)
- [71: How do you convert a pixel position to a data value?](#71-how-do-you-convert-a-pixel-position-to-a-data-value)
- [72: How do you convert a data value to a pixel position?](#72-how-do-you-convert-a-data-value-to-a-pixel-position)
- [73: How do you build a custom tooltip?](#73-how-do-you-build-a-custom-tooltip)
- [74: How do you toggle a series from your own button?](#74-how-do-you-toggle-a-series-from-your-own-button)
- [75: How do you read the cursor position and index?](#75-how-do-you-read-the-cursor-position-and-index)
- [76: How do you make a bar chart?](#76-how-do-you-make-a-bar-chart)
- [77: How do you draw a stepped line?](#77-how-do-you-draw-a-stepped-line)
- [78: Should you use spline paths?](#78-should-you-use-spline-paths)
- [79: How do you connect the points across null values?](#79-how-do-you-connect-the-points-across-null-values)
- [80: How do you control where gaps are drawn?](#80-how-do-you-control-where-gaps-are-drawn)
- [81: How do you merge tables that have different x values?](#81-how-do-you-merge-tables-that-have-different-x-values)
- [82: What do the nullModes in join do?](#82-what-do-the-nullmodes-in-join-do)
- [83: What is drawOrder?](#83-what-is-draworder)
- [84: What is a plugin in uPlot?](#84-what-is-a-plugin-in-uplot)
- [85: What is the difference between a hook and a plugin?](#85-what-is-the-difference-between-a-hook-and-a-plugin)
- [86: How do you draw a horizontal threshold line?](#86-how-do-you-draw-a-horizontal-threshold-line)
- [87: When does the ready hook run?](#87-when-does-the-ready-hook-run)
- [88: What does batch do?](#88-what-does-batch-do)
- [89: How do you add a band at runtime?](#89-how-do-you-add-a-band-at-runtime)
- [90: How do you set the fill direction of a band?](#90-how-do-you-set-the-fill-direction-of-a-band)
- [91: How do you use a gradient fill?](#91-how-do-you-use-a-gradient-fill)
- [92: What does redraw do, and when do you need redraw(false)?](#92-what-does-redraw-do-and-when-do-you-need-redrawfalse)
- [93: How do you show times in a specific time zone?](#93-how-do-you-show-times-in-a-specific-time-zone)
- [94: How do you set the color of legend markers?](#94-how-do-you-set-the-color-of-legend-markers)
- [95: How do you attach a click handler to the chart?](#95-how-do-you-attach-a-click-handler-to-the-chart)
- [96: How do you draw a vertical marker at a specific time?](#96-how-do-you-draw-a-vertical-marker-at-a-specific-time)
- [97: How do you show a date in the legend?](#97-how-do-you-show-a-date-in-the-legend)
- [98: How do you build a sparkline with uPlot?](#98-how-do-you-build-a-sparkline-with-uplot)
- [99: How do you change the color of grid lines for one axis?](#99-how-do-you-change-the-color-of-grid-lines-for-one-axis)
- [100: How do you combine bars and lines on one chart?](#100-how-do-you-combine-bars-and-lines-on-one-chart)

### Advanced Questions (101-150)

- [101: How does uPlot draw, and why does it use canvas instead of SVG?](#101-how-does-uplot-draw-and-why-does-it-use-canvas-instead-of-svg)
- [102: What happens during a redraw?](#102-what-happens-during-a-redraw)
- [103: What is the signature of a series path builder?](#103-what-is-the-signature-of-a-series-path-builder)
- [104: How do you write a custom path builder?](#104-how-do-you-write-a-custom-path-builder)
- [105: What does series.points.filter do?](#105-what-does-seriespointsfilter-do)
- [106: What does points.space do?](#106-what-does-pointsspace-do)
- [107: How does uPlot range the y scale automatically?](#107-how-does-uplot-range-the-y-scale-automatically)
- [108: Why does series.sorted matter?](#108-why-does-seriessorted-matter)
- [109: How do you use a custom scale transform?](#109-how-do-you-use-a-custom-scale-transform)
- [110: How do you keep a log scale from failing on zero values?](#110-how-do-you-keep-a-log-scale-from-failing-on-zero-values)
- [111: How do you stream data without rebuilding the chart?](#111-how-do-you-stream-data-without-rebuilding-the-chart)
- [112: Why use typed arrays with uPlot?](#112-why-use-typed-arrays-with-uplot)
- [113: How do you plot a million points without freezing the page?](#113-how-do-you-plot-a-million-points-without-freezing-the-page)
- [114: What do addGap and clipGaps do?](#114-what-do-addgap-and-clipgaps-do)
- [115: How do you sync the cursor across several charts?](#115-how-do-you-sync-the-cursor-across-several-charts)
- [116: How do you sync zoom and not just the cursor?](#116-how-do-you-sync-zoom-and-not-just-the-cursor)
- [117: What do the sync filters and match functions do?](#117-what-do-the-sync-filters-and-match-functions-do)
- [118: How do you remove a chart from a sync group?](#118-how-do-you-remove-a-chart-from-a-sync-group)
- [119: How does uPlot handle high-density screens?](#119-how-does-uplot-handle-high-density-screens)
- [120: What does pxAlign do?](#120-what-does-pxalign-do)
- [121: Why does uPlot cache element positions, and when do you call syncRect?](#121-why-does-uplot-cache-element-positions-and-when-do-you-call-syncrect)
- [122: What do the window resize and scroll listeners cost?](#122-what-do-the-window-resize-and-scroll-listeners-cost)
- [123: How do you make a uPlot chart accessible?](#123-how-do-you-make-a-uplot-chart-accessible)
- [124: How do you avoid HTML injection in uPlot labels?](#124-how-do-you-avoid-html-injection-in-uplot-labels)
- [125: How do you unit test code that uses uPlot?](#125-how-do-you-unit-test-code-that-uses-uplot)
- [126: How do you use uPlot in a React component?](#126-how-do-you-use-uplot-in-a-react-component)
- [127: How do you bundle uPlot, and does tree shaking help?](#127-how-do-you-bundle-uplot-and-does-tree-shaking-help)
- [128: How do you export a uPlot chart as an image?](#128-how-do-you-export-a-uplot-chart-as-an-image)
- [129: Can uPlot output SVG?](#129-can-uplot-output-svg)
- [130: How do you plot timestamps with nanosecond precision?](#130-how-do-you-plot-timestamps-with-nanosecond-precision)
- [131: What does uPlot leave out on purpose?](#131-what-does-uplot-leave-out-on-purpose)
- [132: When should you choose a different library?](#132-when-should-you-choose-a-different-library)
- [133: How do you add wheel zoom with a plugin?](#133-how-do-you-add-wheel-zoom-with-a-plugin)
- [134: How do you add drag panning?](#134-how-do-you-add-drag-panning)
- [135: How do you emulate a stacked area chart?](#135-how-do-you-emulate-a-stacked-area-chart)
- [136: The chart is blank. What do you check?](#136-the-chart-is-blank-what-do-you-check)
- [137: How do you move a Chart.js config to uPlot?](#137-how-do-you-move-a-chartjs-config-to-uplot)
- [138: Can uPlot handle a live chart at 60 fps with huge data?](#138-can-uplot-handle-a-live-chart-at-60-fps-with-huge-data)
- [139: How do you manage a dashboard with many charts?](#139-how-do-you-manage-a-dashboard-with-many-charts)
- [140: How do you show gaps from several sensors in one chart?](#140-how-do-you-show-gaps-from-several-sensors-in-one-chart)
- [141: How do you react when the user hides or shows a series?](#141-how-do-you-react-when-the-user-hides-or-shows-a-series)
- [142: When should you use the draw hook instead of drawSeries?](#142-when-should-you-use-the-draw-hook-instead-of-drawseries)
- [143: How do you keep the legend usable with many series?](#143-how-do-you-keep-the-legend-usable-with-many-series)
- [144: Why does the chart look wrong when a web font loads late?](#144-why-does-the-chart-look-wrong-when-a-web-font-loads-late)
- [145: What happens when the chart is in a hidden container?](#145-what-happens-when-the-chart-is-in-a-hidden-container)
- [146: How do you test the rendered chart?](#146-how-do-you-test-the-rendered-chart)
- [147: One chart with two scales or two charts with a sync key?](#147-one-chart-with-two-scales-or-two-charts-with-a-sync-key)
- [148: How do you upgrade uPlot safely?](#148-how-do-you-upgrade-uplot-safely)
- [149: How do you measure draw time in uPlot?](#149-how-do-you-measure-draw-time-in-uplot)
- [150: What happens if you create a second chart in an element that already has one?](#150-what-happens-if-you-create-a-second-chart-in-an-element-that-already-has-one)

---

# Easy Questions (1-50)

## 1: What is uPlot?

uPlot (also written μPlot) is a small charting library that draws to a Canvas 2D context instead of SVG or the DOM. It is built for time series, lines, areas, bars and OHLC data, and it stays fast with large datasets. The project is MIT licensed, and its README gives the minified size as about 45 KB. The trade-off is a narrow feature set: there are no pie charts, no animations and no built-in tooltip.

## 2: How is uPlot different from Chart.js or Apache ECharts?

Chart.js and ECharts cover many chart types and ship with animations, tooltips, themes and a large option set. uPlot covers only a few chart types, and it leaves out things like stacked series and transitions on purpose. Pick uPlot when the data is large and time based, and the page needs fast zooming and cursor tracking. Pick Chart.js or ECharts for dashboards that need pie, radar or heatmap charts, or a ready-made tooltip.

## 3: Which chart types does uPlot draw?

uPlot draws lines, areas, bars, points and OHLC (open, high, low, close) data. The built-in path factories are `uPlot.paths.linear`, `spline`, `stepped`, `bars` and `points`. Pie, radar, heatmap and 3D charts are not part of the library. For those you use another library, or you draw custom shapes on the canvas through a hook.

## 4: How do you install uPlot?

Install it from npm. The package ships its own TypeScript declarations, so you do not need a separate `@types` package.

```bash
npm install uplot
```

## 5: Why do you import the uPlot CSS file?

The CSS file lays out the parts of the chart that live in the DOM: the legend, the cursor crosshair lines, the selection box and the `u-over` and `u-under` layers. The axes and lines are drawn on canvas, so the chart still renders without the CSS, but the legend and overlays can end up in the wrong place. Import it once, near the top of the app or in the component that uses the chart.

```ts
import uPlot from "uplot";
import "uplot/dist/uPlot.min.css";
```

## 6: What arguments does the uPlot constructor take?

The constructor takes three arguments: the options object, the data, and the target. The data argument is optional, because you can also set `data` on the options. The target is the element that will contain the chart. You can pass an `HTMLElement`, or a function that receives the instance and an `init` callback, which is useful when the element is not yet in the DOM.

```ts
import uPlot from "uplot";

const plot = new uPlot(
  { width: 600, height: 300, series: [{}, { label: "Visits" }] },
  [
    [1, 2, 3],
    [10, 14, 9],
  ],
  document.getElementById("chart")!,
);
```

## 7: What do width and height measure?

The `width` and `height` options set the size of the plotting area plus its axes, in CSS pixels. The title and the legend are placed outside those numbers, so the root element is taller than `height` when a title or a legend is shown. If you need the whole widget to fit a fixed box, subtract the title and legend height from `height` yourself.

## 8: What is the AlignedData format?

AlignedData is a columnar structure: an array of arrays. The first array holds the x values, and every following array holds the y values of one series. Each y array must line up with the x array by index. Typed arrays such as `Float64Array` are accepted as well.

```ts
import uPlot from "uplot";

const data: uPlot.AlignedData = [
  [1700000000, 1700000060, 1700000120], // x: unix seconds
  [12.5, 13.1, 12.9], // series 1
  [8.0, null, 8.4], // series 2, null is a gap
];
```

## 9: Why must every array in the data have the same length?

uPlot pairs values by position. The value at index 5 of a series belongs to the x value at index 5. If a series is shorter, or its array is in a different order, the points will be drawn at the wrong x positions or not at all. When a series has no value at some x, put `null` in that slot instead of skipping it.

## 10: How does uPlot show null values?

A `null` or `undefined` value means there is no measurement at that x. By default the line stops at a null and starts again after it, so the gap is visible. Set `spanGaps: true` on the series to connect the points on both sides of the gap instead.

```ts
import uPlot from "uplot";

const series: uPlot.Series[] = [{}, { label: "Latency", spanGaps: true }];
```

## 11: Why does the series array start with an empty object?

The first entry in `series` describes the x column, and it takes the x scale by default. Most of its options are ignored, so an empty object is the usual value. Every later entry describes one y series and maps to one column of the data.

## 12: What does series.label do?

The `label` is the text shown for that series in the legend. It can be a string or an `HTMLElement`. uPlot sets string labels with `textContent`, so a label containing markup is shown as plain text and does not inject HTML.

## 13: Which scale does a series use by default?

The x series uses the `x` scale and every other series uses the `y` scale. To put a series on a different scale, set `scale` on the series to the key of a scale you defined in `scales`. The same key is used by the axis that should display that scale.

## 14: How do you set the color, width and dash of a line?

The `stroke` option sets the line color, `width` sets the line width in CSS pixels, and `dash` takes an array of dash and gap lengths. All three are on the series object. The `stroke` option can also be a function that returns a color for each series index.

```ts
import uPlot from "uplot";

const series: uPlot.Series[] = [
  {},
  { label: "Target", stroke: "#444", width: 1.5, dash: [6, 4] },
  { label: "Actual", stroke: "#0a7", width: 2 },
];
```

## 15: How do you fill the area under a line?

Set the `fill` option on the series. It accepts a CSS color string, including `rgba()`, or a function. The fill runs down to the baseline set by `fillTo`, which defaults to 0. Use a semi-transparent color so the grid stays visible behind the area.

```ts
import uPlot from "uplot";

const series: uPlot.Series[] = [
  {},
  { label: "Memory", stroke: "#06c", fill: "rgba(0, 102, 204, 0.2)" },
];
```

## 16: How do you use a plain numeric x-axis instead of time?

The x scale is a time scale by default, so numbers on the x axis are formatted as dates. To plot plain numbers, set `time: false` on the `x` scale. This is a common mistake when the x values are sample numbers or distances.

```ts
import uPlot from "uplot";

const opts: uPlot.Options = {
  width: 600,
  height: 300,
  scales: { x: { time: false } },
  series: [{}, { label: "Signal" }],
};
```

## 17: What is a scale in uPlot?

A scale converts data values into pixel positions. Each series belongs to one scale, and each axis displays one scale. By default there are two scales, `x` and `y`, and their limits come from the data. You can add more scales with the `scales` option, for example for a second y axis.

## 18: What do the axis side values mean?

The `side` option of an axis is a number: `0` is top, `1` is right, `2` is bottom and `3` is left. The x axis is at the bottom by default, and the y axis is on the left. Use `side: 1` for a second y axis on the right.

## 19: How do you add a title and axis labels?

The `title` option at the top level sets the chart title, and it is shown above the plot. Each axis has its own `label` option, and `labelSize` reserves space for it. The title is set with `textContent`, so it cannot inject markup.

```ts
import uPlot from "uplot";

const opts: uPlot.Options = {
  title: "Requests per minute",
  width: 600,
  height: 300,
  series: [{}, { label: "Requests" }],
  axes: [{ label: "Time" }, { label: "Count" }],
};
```

## 20: How do you hide the legend?

Set `legend: { show: false }` in the options. The legend is shown by default, and it lists each series with its label, a color marker and, while the cursor is over the plot, the live value at that point.

## 21: What does the live value in the legend show?

When the cursor is over the plot, the legend shows each series' value at the nearest data index. When no point is under the cursor, the values show `--`. The `legend.live` option turns this live behavior on or off, and it is on by default.

## 22: How do you hide the cursor crosshair?

Set `cursor: { show: false }` to hide the cursor entirely. To keep the cursor but remove one of the lines, set `cursor.x: false` for the vertical line or `cursor.y: false` for the horizontal one. The cursor lines are drawn by the CSS and DOM layer, so they respond to the cursor options and not to canvas drawing.

## 23: How do you change the axis colors and fonts?

Each axis accepts a `stroke` color for its labels and lines, a `font` for the tick labels and a `labelFont` for the axis title. The font values must be canvas font strings such as `"12px system-ui"`, not CSS class names. Because the axes are drawn on canvas, a theme change means creating the chart again with the new values.

```ts
import uPlot from "uplot";

const axes: uPlot.Axis[] = [
  { stroke: "#666", font: "12px system-ui", labelFont: "bold 12px system-ui" },
  { stroke: "#666", font: "12px system-ui" },
];
```

## 24: How do you show or hide a series at runtime?

Call `plot.setSeries(seriesIdx, { show: false })`, and call it again with `show: true` to bring the series back. Clicking a legend entry does the same thing by default. The method redraws the chart, and it is the right way to hide a series that comes from a custom control.

## 25: What does the default drag gesture do?

By default you can drag horizontally across the plot to select a range, and uPlot zooms the x scale to that range. Double-clicking the plot resets the x scale to its automatic range. The drag behavior is set with `cursor.drag`, and you can turn off the zoom with `cursor.drag.setScale: false`.

## 26: How do you update the chart with new data?

Call `plot.setData(newData)`. The chart redraws with the new arrays and, by default, the scales are recalculated from the new data. Pass `false` as the second argument, as in `plot.setData(newData, false)`, to keep the current scale limits. Keeping the limits matters when the user has zoomed in or when you are streaming data.

```ts
import uPlot from "uplot";

declare const plot: uPlot;
const next: uPlot.AlignedData = [
  [1, 2, 3],
  [4, 5, 6],
];

plot.setData(next); // rescale to the new data
plot.setData(next, false); // keep the current zoom and limits
```

## 27: How do you resize a uPlot chart?

uPlot does not watch its container. It only refreshes its cached positions when the window is resized or scrolled. Call `plot.setSize({ width, height })` yourself, usually from a `ResizeObserver`. The `width` and `height` are CSS pixels for the plot and its axes.

```ts
import uPlot from "uplot";

declare const plot: uPlot;
declare const container: HTMLElement;

const ro = new ResizeObserver(([entry]) => {
  plot.setSize({ width: entry.contentRect.width, height: 300 });
});
ro.observe(container);
```

## 28: What does destroy do, and when should you call it?

`plot.destroy()` removes the chart's DOM nodes and the window listeners that uPlot added, and it fires the `destroy` hook. Call it when the component that owns the chart unmounts, or before you create a new chart in the same element. Forgetting it leaks listeners on every mount. A `ResizeObserver` you created is not cleaned up by `destroy`, so disconnect it yourself.

## 29: Can uPlot run on the server, for example during SSR?

No. uPlot needs `window`, `document` and a canvas to measure text and draw. Creating the chart while the server renders the page will throw an error. Create the chart in a client-only lifecycle, such as `useEffect` in React, `onMounted` in Vue or `afterNextRender` in Angular, and render an empty container on the server.

## 30: What unit do timestamps use, and how do you switch to milliseconds?

By default uPlot treats x timestamps as Unix seconds. The option `ms` controls this. Its default is `1e-3`, which means seconds. Set `ms: 1` when your timestamps are milliseconds, as they are with `Date.now()`. Use the same unit in the data, in `tzDate` and in any value formatter.

```ts
import uPlot from "uplot";

const opts: uPlot.Options = {
  width: 600,
  height: 300,
  ms: 1, // x values are Date.now() style milliseconds
  series: [{}, { label: "Heap" }],
};
```

## 31: How do you show dates on the x axis?

The x scale is a time scale by default, so the axis shows dates once the values are timestamps. To control the text, set the axis `values` to a template string with date tokens such as `{YYYY}`, `{MM}`, `{DD}`, `{h}`, `{mm}` and `{aa}`. The template uses the local time zone unless you set `tzDate`.

```ts
import uPlot from "uplot";

const axes: uPlot.Axis[] = [
  { values: "{YYYY}-{MM}-{DD}" },
  { values: (self, splits) => splits.map((v) => v.toFixed(0)) },
];
```

## 32: What does uPlot.fmtDate do?

`uPlot.fmtDate` turns a template string into a function that formats `Date` objects. The template uses the same tokens as the axis values, such as `{YYYY}-{MM}-{DD} {h}:{mm}{aa}`. Build the formatter once and reuse it, because it is cheaper than building the string on each call. You can pass the result to the `fmtDate` option or use it in a legend value formatter.

```ts
import uPlot from "uplot";

const fmt = uPlot.fmtDate("{YYYY}-{MM}-{DD} {h}:{mm}{aa}");
console.log(fmt(new Date(2026, 11, 29, 14, 5))); // date and time in the template format
```

## 33: How do you add a series after the chart is created?

Call `plot.addSeries(seriesOpts, seriesIdx)`. Each new series needs a matching column in the data, so call `setData` with the extended data as well. Pass an index to insert the series at a position, or leave it out to append. A matching `delSeries(seriesIdx)` call removes a series.

## 34: What are CSS pixels and canvas pixels in uPlot?

CSS pixels are the layout units you pass in `width` and `height`. Canvas pixels are the physical pixels of the canvas, which are larger on high-density screens. uPlot multiplies by the device pixel ratio when it sizes the canvas. Methods such as `valToPos` and `posToVal` default to CSS pixels, and some accept a `canvasPixels` flag when you need the physical value.

## 35: What is uPlot.pxRatio?

`uPlot.pxRatio` is a static property that holds the cached device pixel ratio, so uPlot does not have to read `window.devicePixelRatio` on every draw. Your own code can read it when it needs to match canvas measurements to the screen. Treat it as read-only, and read `window.devicePixelRatio` directly if you need a value that is always current.

## 36: How do you turn grid lines on or off?

Each axis has a `grid` object, and `grid.show` controls the lines drawn from that axis' tick positions. Set `grid: { show: false }` on the y axis to remove horizontal lines, or on the x axis to remove vertical ones. Options such as the grid are read when the chart is created, so to change them, destroy the chart and create a new one with the updated options.

```ts
import uPlot from "uplot";

const axes: uPlot.Axis[] = [
  { grid: { show: false } },
  { grid: { show: true, stroke: "#eee", width: 1 } },
];
```

## 37: What are ticks, and how do you style them?

Ticks are the short marks on an axis line at each split. The `ticks` object controls them: `show` turns them on or off, `size` sets their length in CSS pixels, and `stroke` and `width` set their look. Ticks do not change where the labels are, so you can hide them without touching the grid or the values.

## 38: What does the padding option do?

`padding` sets the space around the plotting area on each side, in CSS pixels, in the order top, right, bottom and left. Use it when labels at the edge of the plot, such as the last x tick or the top y value, are cut off. Each side can be a number, `null`, or a function that computes the value.

```ts
import uPlot from "uplot";

const opts: uPlot.Options = {
  width: 600,
  height: 300,
  padding: [16, 24, 0, 0],
  series: [{}, { label: "Load" }],
};
```

## 39: How do you fix the y-axis range?

Set `range` on the `y` scale to a `[min, max]` tuple, such as `range: [0, 100]`. The tuple stays fixed while the data changes, so the chart does not rescale. Use `null` for one side, as in `[0, null]`, to fix only the minimum and let the maximum follow the data.

```ts
import uPlot from "uplot";

const opts: uPlot.Options = {
  width: 600,
  height: 300,
  scales: { y: { range: [0, 100] } },
  series: [{}, { label: "CPU %" }],
};
```

## 40: What is a band?

A band is a filled region between two series, such as a confidence interval between a high and a low line. You define it in the `bands` option with `series` set to the two series indices, and `fill` sets the color. Bands are drawn behind the series, so the lines stay visible on top.

## 41: How do you format the values in the legend?

Set the `value` option on a series. It can be a fixed string, or a function that takes the chart, the raw value, the series index and the data index, and returns text. Return `"--"` or an empty string for missing values so the legend does not show `null`.

```ts
import uPlot from "uplot";

const series: uPlot.Series[] = [
  {},
  {
    label: "Latency",
    value: (self, raw) => (raw == null ? "--" : raw.toFixed(1) + " ms"),
  },
];
```

## 42: How do you show markers on the data points?

Set `points: { show: true }` on a series to draw a small circle at every data point. The `size` and `stroke` options change the marker. Points are useful for sparse data, but with thousands of points they cover the line, so keep them off for dense series.

## 43: What does cursor.focus do?

With `cursor.focus` set, uPlot finds the series closest to the cursor on the y axis and highlights it, usually by dimming the others. The `prox` value is the maximum distance in CSS pixels at which a series counts as close. Set `prox` to a negative number to turn the behavior off.

```ts
import uPlot from "uplot";

const cursor: uPlot.Cursor = {
  focus: { prox: 30 },
};
```

## 44: How do you read the current limits of a scale?

Read `plot.scales.x.min` and `plot.scales.x.max`, or `plot.scales.y` for the y scale. The values update after each zoom, data change or redraw. You can use them to show the visible range in your own UI or to store the zoom state.

## 45: What is the class option on a series for?

The `class` option adds a CSS class to the legend row and to the cursor point drawn for that series. Use it to style one series from your stylesheet, for example to change the legend text color. It does not change the line itself, because lines are drawn on canvas.

## 46: What is plot.data?

`plot.data` is the data the chart currently holds. It is the object you last passed to the constructor or `setData`. It is a read-only view for your code, so do not mutate its arrays in place and expect a redraw. Call `setData` with new arrays instead.

## 47: What is plot.root?

`plot.root` is the outer `div` that uPlot creates inside the target element. The title, the chart canvas and the legend all live inside it. Use it when you need to add a class to the chart, move it in the DOM, or attach your own elements next to the canvas.

## 48: Can you change the chart background color?

uPlot draws the plot on canvas and does not paint a background for it. The area behind the canvas is the background of the root element, so set it with CSS, for example `.my-chart { background: #fff; }` on the element you passed as the target. The axis and grid colors are separate options and must be set in the chart options.

## 49: How do you give a chart an accessible name?

uPlot does not add labels or ARIA attributes to the canvas. Put `role="img"` and an `aria-label` on the target element, and describe the data in text next to the chart. The legend is in the DOM, so screen readers can read the series names and the live values that uPlot writes to it.

## 50: Is uPlot free to use in commercial projects?

uPlot is licensed under the MIT license, which allows commercial use, modification and redistribution when you keep the copyright notice. The license text ships in the npm package as `LICENSE`. Check the license of any plugin or wrapper you add, because those are separate packages with their own licenses.

# Moderate Questions (51-100)

## 51: How do you set up two y axes with separate scales?

Define a second scale under `scales`, give the series that should use it the same key in `scale`, and add an axis whose `scale` is that key. Set the axis `side` to `1` to place it on the right. Each scale ranges on its own data, so the two lines can use different units without one squashing the other.

```ts
import uPlot from "uplot";

const opts: uPlot.Options = {
  width: 700,
  height: 320,
  scales: { x: { time: false }, temp: {}, humidity: {} },
  series: [
    {},
    { label: "Temperature", scale: "temp", stroke: "#d33" },
    { label: "Humidity", scale: "humidity", stroke: "#06c" },
  ],
  axes: [
    {},
    { scale: "temp", label: "°C" },
    { scale: "humidity", side: 1, label: "%", grid: { show: false } },
  ],
};
```

## 52: How do you pad the automatic y range?

Use a `Range.Config` object on the scale's `range`. Its `min` and `max` each take a `pad` value, which is a fraction of the data span, plus optional `soft` and `hard` limits. Padding keeps the line from touching the top and bottom of the plot. Use `hard` only when you truly need an absolute ceiling, because it clips the data.

```ts
import uPlot from "uplot";

const yScale: uPlot.Scale = {
  range: {
    min: { pad: 0.1, soft: 0, mode: 1 },
    max: { pad: 0.1 },
  },
};
```

## 53: How do you compute the y range with a function?

Set `range` to a function that receives the chart, the initial minimum, the initial maximum and the scale key, and returns `[min, max]`. Use it for rules that a plain tuple cannot express, such as rounding to a nice value or always including zero when the data is large. Return `null` for a side to let uPlot keep its own value.

```ts
import uPlot from "uplot";

const scales: uPlot.Scales = {
  y: {
    range: (self, dataMin, dataMax): uPlot.Range.MinMax => [
      0,
      Math.ceil(dataMax / 10) * 10,
    ],
  },
};
```

## 54: How do you make a logarithmic scale?

Set `distr` to `3` on the scale and choose a `log` base of `10` or `2`. A log scale suits values that cover several orders of magnitude. Values at or below zero cannot be drawn on a log scale, so filter them out before you pass the data, or set `clamp` to decide where they go.

```ts
import uPlot from "uplot";

const scales: uPlot.Scales = {
  y: { distr: 3, log: 10 },
};
```

## 55: What is an arcsinh scale, and when do you use it?

An arcsinh scale (`distr: 4`) is linear close to zero and logarithmic far from it, so it shows both small and very large values on one axis. The `asinh` option sets the linear threshold, with a default of `1`. Use it for data that can be negative and that spans a wide range, such as signed signal values. Explain the scale in the axis label, because readers often misread it as linear.

## 56: How do you stop one series from affecting the y range?

Set `auto: false` on that series. A series with `auto: false` is still drawn, but its data is not scanned when uPlot calculates the scale limits. This is useful for a reference line or an outlier series that would otherwise stretch the axis. The scale can still be set by other series.

```ts
import uPlot from "uplot";

const series: uPlot.Series[] = [
  {},
  { label: "Measured" },
  { label: "Target", auto: false },
];
```

## 57: How do you control the spacing between y-axis ticks?

Use `space` for the minimum distance in CSS pixels between two ticks. uPlot then picks the nicest tick interval that fits. Use `incrs` if you want to choose the allowed intervals yourself, for example multiples of 5. The defaults already avoid overlapping labels in most cases, so change them only when the labels look wrong.

```ts
import uPlot from "uplot";

const axes: uPlot.Axis[] = [
  {},
  { space: 60, incrs: [1, 2, 5, 10, 20, 50, 100] },
];
```

## 58: How do you set the tick positions with splits?

`splits` decides where the ticks go. Pass an array of numbers for fixed positions, or a function that returns one. The function gets the scale limits and the chosen interval, so you can build tick positions from them. Pass the exact values you want, such as the 0, 50 and 100 marks of a percentage axis.

```ts
import uPlot from "uplot";

const axes: uPlot.Axis[] = [{}, { splits: [0, 25, 50, 75, 100] }];
```

## 59: How do you hide some tick labels but keep the ticks?

Use `filter` on the axis. It receives the split values and returns an array of the same length, where a `null` hides that label. For example, keep every second value to avoid crowded text. Grid lines and ticks have their own `filter` options, so set those separately if you want to hide lines but keep labels.

```ts
import uPlot from "uplot";

const axes: uPlot.Axis[] = [
  {
    filter: (self, splits) => splits.map((v, i) => (i % 2 === 0 ? v : null)),
  },
  {},
];
```

## 60: How do you rotate the x-axis labels?

Set `rotate` on a bottom axis, which is one with `side: 2`. The value is an angle in degrees. Rotated labels take more height, so add padding or a larger `size` on the axis so they are not clipped.

```ts
import uPlot from "uplot";

const axes: uPlot.Axis[] = [{ side: 2, rotate: -45, size: 60 }, {}];
```

## 61: How do you format axis numbers with units or thousands separators?

Set `values` to a function that receives the chart, the split values, the axis index, the found space and the increment, and returns one label per split. Use `Intl.NumberFormat` for locale-aware numbers. Return `null` for a split you want to leave unlabeled.
The function must return one entry per split, so map over the array rather than building a new one.

```ts
import uPlot from "uplot";

const fmt = new Intl.NumberFormat("en-US", { notation: "compact" });

const axes: uPlot.Axis[] = [
  {},
  {
    values: (self, splits) =>
      splits.map((v) => (v == null ? null : fmt.format(v) + " req")),
  },
];
```

## 62: How do you move the legend into your own container?

Set `legend.mount` to a function that receives the chart and the legend element. Append the element to any node in your page. This is how you place the legend above the chart, in a sidebar, or next to other controls, without changing the chart's own layout.

```ts
import uPlot from "uplot";

const opts: uPlot.Options = {
  width: 600,
  height: 300,
  legend: {
    mount: (self, el) => {
      document.getElementById("legend-slot")!.appendChild(el);
    },
  },
  series: [{}, { label: "Volume" }],
};
```

## 63: What does legend.isolate do?

With `isolate: true` the legend's primary click mode switches from toggling one series to a toggle-one or toggle-all interaction, as described in the typings. Use it when readers compare one series at a time. Keep the default when toggling individual series is what readers expect.

## 64: How do you control which axis a drag zooms?

The `cursor.drag` object decides the direction. `x` is `true` by default, and `y` is `false` by default, so dragging zooms only horizontally. Set `y: true` to allow vertical selection as well, and set `setScale: false` to select a region without zooming to it.

```ts
import uPlot from "uplot";

const cursor: uPlot.Cursor = {
  drag: { x: true, y: true, setScale: true },
};
```

## 65: How do you zoom in from a button?

Call `plot.setScale("x", { min, max })` with the range you want. The chart rescales and redraws. To reset, compute the range from the full data and call `setScale` again, or use `setSelect` to show a selection without zooming. Keep track of the full range so the reset button always restores the original view.

```ts
import uPlot from "uplot";

declare const plot: uPlot;
const fullMin = 1700000000;
const fullMax = 1700086400;

export function zoomLastHour(): void {
  plot.setScale("x", { min: fullMax - 3600, max: fullMax });
}

export function resetZoom(): void {
  plot.setScale("x", { min: fullMin, max: fullMax });
}
```

## 66: How do you show a selection without zooming?

Call `plot.setSelect({ left, top, width, height }, fireHook)` to draw the selection box. Coordinates are CSS pixels relative to the plotting area. Pass `false` as the second argument to avoid firing the `setSelect` hook again. Use this when a custom tool should highlight a region, for example to show a range before the user confirms it.

## 67: How do you run code when the user finishes a selection?

Add a `setSelect` hook. The hook runs after a drag finishes. Read `plot.select` for the selection box, convert its edges to data values with `posToVal`, and then decide what to do. Set `cursor.drag.setScale: false` if you do not want the built-in zoom to run as well.

```ts
import uPlot from "uplot";

const opts: uPlot.Options = {
  width: 600,
  height: 300,
  cursor: { drag: { setScale: false } },
  hooks: {
    setSelect: [
      (u) => {
        if (u.select.width > 0) {
          const min = u.posToVal(u.select.left, "x");
          const max = u.posToVal(u.select.left + u.select.width, "x");
          console.log("selected", min, max);
        }
      },
    ],
  },
  series: [{}, { label: "Sensor" }],
};
```

## 68: What does cursor.hover.prox control?

`cursor.hover.prox` sets how close, in CSS pixels, the mouse must be to a data point for that point to count as hovered. Points farther away than this are ignored, which keeps the highlighted point from jumping to a distant value on sparse data. The default is `null`, which applies no distance limit.

## 69: How do you show a hover point on only one series?

Set `cursor.points.one: true`. Normally uPlot draws a hover point on every visible series at the cursor's x position. With `one` set, it draws only the point closest to the cursor in y. Pair it with `cursor.focus` for a clean single-value readout on dense charts.

```ts
import uPlot from "uplot";

const cursor: uPlot.Cursor = {
  points: { one: true, size: 8 },
  focus: { prox: 20 },
};
```

## 70: How do you map a mouse position to a data index?

Call `plot.posToIdx(left)` with the cursor's x position in CSS pixels relative to the plotting area. The method returns the index of the closest x value in the data. Use `plot.valToIdx(val)` when you already have an x value and need its index. Both methods are the fastest way to read a value under the cursor in your own code.

## 71: How do you convert a pixel position to a data value?

Call `plot.posToVal(pos, scaleKey)`. The first argument is a CSS pixel position along that scale's axis, relative to the plotting area, and the second is the scale key. The result is the data value at that point. This is how you turn a click or a drag into a number you can store.

## 72: How do you convert a data value to a pixel position?

Call `plot.valToPos(value, scaleKey)`. It returns the CSS pixel position of the value along the scale. Use it to place an HTML marker or label over the chart. Pass `true` as the third argument to get canvas pixels instead, which is what you need when you draw on `plot.ctx`.

```ts
import uPlot from "uplot";

declare const plot: uPlot;

const x = plot.valToPos(1700000000, "x");
const y = plot.valToPos(42, "y");
const marker = document.createElement("div");
marker.style.cssText = `position:absolute;left:${x}px;top:${y}px`;
plot.over.appendChild(marker);
```

## 73: How do you build a custom tooltip?

Use the `setCursor` hook and read `u.cursor.idx`, which is the index under the cursor, or `null` when none. Then read the values with `u.data` and position a DOM element next to the cursor with `u.cursor.left` and `u.cursor.top`. Attach the element in the `ready` hook, when `u.over` exists. Write text with `textContent`, not `innerHTML`, so labels from the data cannot inject markup.

```ts
import uPlot from "uplot";

const tip = document.createElement("div");
tip.className = "chart-tip";
tip.style.display = "none";

const opts: uPlot.Options = {
  width: 600,
  height: 300,
  series: [{}, { label: "Load" }],
  hooks: {
    ready: [(u) => u.over.appendChild(tip)],
    setCursor: [
      (u) => {
        const idx = u.cursor.idx;
        if (idx == null) {
          tip.style.display = "none";
          return;
        }
        tip.style.display = "block";
        tip.style.left = (u.cursor.left ?? 0) + 12 + "px";
        tip.style.top = (u.cursor.top ?? 0) + 12 + "px";
        tip.textContent = `${u.data[1][idx] ?? "--"}`;
      },
    ],
  },
};
```

## 74: How do you toggle a series from your own button?

Call `plot.setSeries(seriesIdx, { show: !isVisible })` from the button's click handler. The chart redraws and the legend row updates. Keep the visibility state in your own code, because uPlot does not expose a single method that reads it for every series.

## 75: How do you read the cursor position and index?

The `cursor` object has `left` and `top`, which are the cursor position in CSS pixels, and `idx`, which is the data index under the cursor. These values update on every mouse move, so read them inside a `setCursor` hook rather than in a timer. Use `idx` to look up values in `plot.data`.

## 76: How do you make a bar chart?

Set `paths` on the series to `uPlot.paths.bars`. Call the factory with options, such as `size` for the bar width as a fraction of the slot and a pixel cap, and `gap` for space between bars. Bars need evenly spaced x values to look right, so use a band or a category axis of consistent intervals.

```ts
import uPlot from "uplot";

const barPaths = uPlot.paths.bars!({ size: [0.6, 100], gap: 2 });

const opts: uPlot.Options = {
  width: 600,
  height: 300,
  scales: { x: { time: false } },
  series: [{}, { label: "Sales", paths: barPaths, fill: "#2a7ae2" }],
};
```

## 77: How do you draw a stepped line?

Use `uPlot.paths.stepped` with an `align` option. Use `align` (1 or -1) chooses which side of each point the step is drawn on. Stepped lines suit values that hold until the next change, such as a status or a configured rate, because they show the value that was in effect over each interval.

```ts
import uPlot from "uplot";

const steppedPaths = uPlot.paths.stepped!({ align: 1 });

const series: uPlot.Series[] = [
  {},
  { label: "Mode", paths: steppedPaths, stroke: "#c60" },
];
```

## 78: Should you use spline paths?

uPlot ships a spline path, `uPlot.paths.spline`, that smooths a line through the points. The library's own documentation discourages it for data, because the curve can show peaks and dips that are not in the data. Use the default linear path for measured data. Use a spline only for a decorative curve that the reader knows is an estimate.

## 79: How do you connect the points across null values?

Set `spanGaps: true` on the series. Without it, the line breaks at each null. Use this for series that are sampled irregularly, where a missing value means the sensor skipped a read and the line should still continue. Keep gaps visible for data where a missing value means no measurement.

## 80: How do you control where gaps are drawn?

The series `gaps` option takes a function that receives the list of gaps found from null values and returns a changed list. Use it to remove short gaps or to add a gap in a place you know is missing data. Each gap is a `[from, to]` pair of indices.

## 81: How do you merge tables that have different x values?

Use `uPlot.join(tables, nullModes)`. It takes an array of aligned tables, each with its own x column, and returns one table with the union of all x values. Each series gets `null` at x values it does not have. Use it when two sensors report at different times and you want one chart with both lines.

```ts
import uPlot from "uplot";

const a: uPlot.AlignedData = [
  [1, 2, 3],
  [10, 11, 12],
];
const b: uPlot.AlignedData = [
  [2, 3, 4],
  [5, 6, 7],
];

const merged = uPlot.join([a, b]);
```

## 82: What do the nullModes in join do?

`nullModes` is an array of arrays, one per table, with one mode per series. `Remove` (0) drops the nulls, which pairs with `spanGaps: true` on the series. `Retain` (1) keeps explicit nulls as gaps and is the default. `Expand` (2) widens each null gap to cover the alignment artifacts next to it. Choose `Retain` for normal gaps, and `Remove` when the series should connect across missing values.

## 83: What is drawOrder?

`drawOrder` controls whether the axes and grid are drawn before the series or after them. The default is `["axes", "series"]`, so lines draw on top of the grid. Reversing the order draws the grid over the lines, which is rarely what you want, but it can help when lines are thin and the grid needs to stand out.

## 84: What is a plugin in uPlot?

A plugin is an object with an optional `opts` function and a `hooks` object. The `opts` function can change the options before the chart is built, and the hooks run at points in the chart's life. Plugins are how you add features such as a zoom wheel or a threshold line without changing the chart code. Pass them in the `plugins` option.

## 85: What is the difference between a hook and a plugin?

A hook is a function that runs at one point in the chart's life, such as `draw` or `setCursor`. A plugin is a packaged set of hooks, and it can also change the options. You can add hooks directly in the `hooks` option of the chart, and you should use a plugin when the same behavior is needed on more than one chart or in a separate package.

## 86: How do you draw a horizontal threshold line?

Write a plugin whose `draw` hook calls `valToPos` for the threshold value, then draws a line on `u.ctx` across `u.bbox`. Save and restore the canvas state around the drawing so the next series is not affected. Canvas coordinates are used here, so pass `true` to `valToPos`.

```ts
import uPlot from "uplot";

export function thresholdPlugin(value: number): uPlot.Plugin {
  return {
    hooks: {
      draw: [
        (u) => {
          const y = u.valToPos(value, "y", true);
          const { ctx, bbox } = u;
          ctx.save();
          ctx.strokeStyle = "#d33";
          ctx.setLineDash([6, 4]);
          ctx.beginPath();
          ctx.moveTo(bbox.left, y);
          ctx.lineTo(bbox.left + bbox.width, y);
          ctx.stroke();
          ctx.restore();
        },
      ],
    },
  };
}
```

## 87: When does the ready hook run?

The `ready` hook runs after the chart is in the DOM and fully initialized. Use it for work that needs real element sizes, such as reading the legend height or attaching listeners to `u.over`. The `init` hook runs earlier, before the data is set and the scales are ranged, so do not measure layout there.

## 88: What does batch do?

By default uPlot queues calls such as `setScale` and applies them together in a microtask. `plot.batch(fn)` runs the calls inside `fn` immediately, as one group, and fires the hooks once at the end. Use it when code after the calls must read the new scale values, or when you need a fixed order for several changes.

```ts
import uPlot from "uplot";

declare const plot: uPlot;

plot.batch(() => {
  plot.setScale("x", { min: 0, max: 100 });
  plot.setScale("y", { min: 0, max: 50 });
});
```

## 89: How do you add a band at runtime?

Call `plot.addBand(bandOpts)` with the same shape you use in the `bands` option. Use `plot.setBand(index, opts)` to change one, and `plot.delBand(index)` to remove one. Passing `null` to `delBand` removes all bands.

## 90: How do you set the fill direction of a band?

Set `dir` on the band to `1` to fill toward the top of the plot, or `-1` to fill toward the bottom. The default is `-1`. Pick the direction that matches which edge is the upper one. A band fill can also be a function that receives the series fill, so the band color follows the series color.

## 91: How do you use a gradient fill?

Set `fill` to a function that returns a `CanvasGradient`. The function receives the chart and the series index, so it can read `self.ctx` and create a gradient that matches the plotting area's height. Create the gradient inside the function, because the canvas context changes on resize.

```ts
import uPlot from "uplot";

const series: uPlot.Series[] = [
  {},
  {
    label: "Throughput",
    stroke: "#06c",
    fill: (self) => {
      const g = self.ctx.createLinearGradient(
        0,
        self.bbox.top,
        0,
        self.bbox.top + self.bbox.height,
      );
      g.addColorStop(0, "rgba(0, 102, 204, 0.4)");
      g.addColorStop(1, "rgba(0, 102, 204, 0)");
      return g;
    },
  },
];
```

## 92: What does redraw do, and when do you need redraw(false)?

`plot.redraw()` clears the canvas and draws it again, and it rebuilds the series paths. Pass `false` to reuse the cached `Path2D` objects, which is faster when only colors or the cursor changed. Use `redraw(true, true)` when the axes need new sizes, such as after the labels change.

## 93: How do you show times in a specific time zone?

Set the `tzDate` option to a function that turns a timestamp into a `Date` shifted for the zone, using `uPlot.tzDate`. The function receives the value in the chart's time unit, which is seconds by default. Use the IANA name, such as `Europe/Berlin`, so daylight saving time is handled.

```ts
import uPlot from "uplot";

const opts: uPlot.Options = {
  width: 600,
  height: 300,
  tzDate: (ts) => uPlot.tzDate(new Date(ts * 1000), "Europe/Berlin"),
  series: [{}, { label: "Orders" }],
};
```

## 94: How do you set the color of legend markers?

Use the `legend.markers` object on the chart. `stroke` sets the marker outline, `fill` sets the marker background, `width` sets the outline width and `dash` sets the outline style. Each can be a value or a function that returns one per series.

## 95: How do you attach a click handler to the chart?

Set `cursor.bind.click` to a factory that receives the chart, the target element and the existing handler, and returns the handler to use. Return the existing handler to keep it, or wrap it to add your own behavior. Use this instead of adding your own listener to `u.over`, so the chart's internal click logic still runs.

```ts
import uPlot from "uplot";

const cursor: uPlot.Cursor = {
  bind: {
    click: (self, targ, handler) => (e) => {
      console.log("clicked at x index", self.posToIdx(e.offsetX));
      return handler(e);
    },
  },
};
```

## 96: How do you draw a vertical marker at a specific time?

Add a `draw` hook or a plugin that calls `valToPos` on the x scale for the marker time, then strokes a line from the top to the bottom of `u.bbox` on `u.ctx`. Use `true` as the third argument so the position is in canvas pixels. Put the marker values in a list, and loop over it inside the same hook, so one hook draws every event.

```ts
import uPlot from "uplot";

export function eventMarkers(times: number[]): uPlot.Plugin {
  return {
    hooks: {
      draw: [
        (u) => {
          const { ctx, bbox } = u;
          ctx.save();
          ctx.strokeStyle = "#888";
          ctx.setLineDash([3, 3]);
          for (const t of times) {
            const x = u.valToPos(t, "x", true);
            if (x < bbox.left || x > bbox.left + bbox.width) continue;
            ctx.beginPath();
            ctx.moveTo(x, bbox.top);
            ctx.lineTo(x, bbox.top + bbox.height);
            ctx.stroke();
          }
          ctx.restore();
        },
      ],
    },
  };
}
```

## 97: How do you show a date in the legend?

Set the series `value` option to a date template string, such as `"{YYYY}-{MM}-{DD} {h}:{mm}{aa}"`, when the x scale is a time scale. uPlot formats the timestamp at the cursor index with that template. Use a function instead when you need custom text, for example to add a unit next to the time.

```ts
import uPlot from "uplot";

const series: uPlot.Series[] = [
  {},
  { label: "Events", value: "{YYYY}-{MM}-{DD} {h}:{mm}{aa}" },
];
```

## 98: How do you build a sparkline with uPlot?

Hide everything that takes space around the plot: the axes, the legend, the title and the padding. Keep a small width and height, and turn off the cursor if you do not need it. A sparkline then shows only the line, which fits in a table cell or a card.

```ts
import uPlot from "uplot";

const opts: uPlot.Options = {
  width: 120,
  height: 32,
  legend: { show: false },
  cursor: { show: false },
  axes: [{ show: false }, { show: false }],
  scales: { x: { time: false } },
  series: [{}, { stroke: "#2a7ae2", width: 1.5 }],
};

const spark = new uPlot(
  opts,
  [
    [0, 1, 2, 3],
    [4, 6, 5, 8],
  ],
  document.getElementById("spark")!,
);
```

## 99: How do you change the color of grid lines for one axis?

Each axis has its own `grid` object, so set `stroke` and `width` there. The y axis grid and the x axis grid can have different colors, and each can turn off with `grid.show: false`. Use a light color such as `"#eee"` so the grid supports the data and does not compete with it.

```ts
import uPlot from "uplot";

const axes: uPlot.Axis[] = [
  { grid: { stroke: "#ddd", width: 1 } },
  { grid: { stroke: "#eee", width: 1, dash: [2, 2] } },
];
```

## 100: How do you combine bars and lines on one chart?

Use different path builders on different series. Give the bar series `uPlot.paths.bars` and leave the line series on the default linear path. Both series share the x column, so the bars and the line line up on the same x values. Keep the bars on their own scale if the units differ.

```ts
import uPlot from "uplot";

const opts: uPlot.Options = {
  width: 640,
  height: 320,
  scales: { x: { time: false } },
  series: [
    {},
    {
      label: "Orders",
      paths: uPlot.paths.bars!({ size: [0.5, 60] }),
      fill: "#9cf",
    },
    { label: "Trend", stroke: "#c33", width: 2 },
  ],
};
```

# Advanced Questions (101-150)

## 101: How does uPlot draw, and why does it use canvas instead of SVG?

uPlot builds the paths for each series as `Path2D` objects and paints them onto one canvas. The axes and grid are painted on the same canvas. The legend, cursor lines, hover points and selection box are DOM elements that sit on top of it. A canvas has a fixed cost regardless of the number of points, so it avoids the cost of one DOM node per point that SVG charts pay. The trade-off is that the chart is not selectable or inspectable with the DOM.

## 102: What happens during a redraw?

A redraw clears the canvas, fires `drawClear`, draws the axes and grid, fires `drawAxes`, draws each series in order with `drawSeries`, and then fires `draw`. The `drawOrder` option can swap axes and series. A call with `redraw(false)` skips rebuilding the paths and reuses the cached `Path2D` objects, which is faster when only colors or the cursor have changed.

## 103: What is the signature of a series path builder?

A path builder is a function that receives the chart, the series index, and the first and last data indices to draw, and it returns a set of paths or `null`. The returned object can have `stroke`, `fill`, `clip`, `band` and `gaps`, which are `Path2D` objects or maps of them. uPlot calls the builder again only when the data or scales change, so the cost is paid once per update.

## 104: How do you write a custom path builder?

Write a function that matches the `PathBuilder` type. Inside it, create a `Path2D`, move and line to each point using `valToPos` with canvas pixels, and return the paths object. The built-in `uPlot.paths` factories are good examples to copy from, and they also show how to handle gaps and the band clip.

```ts
import uPlot from "uplot";

const squarePaths: uPlot.Series.PathBuilder = (self, seriesIdx, idx0, idx1) => {
  const xs = self.data[0];
  const ys = self.data[seriesIdx];
  const stroke = new Path2D();
  for (let i = idx0; i <= idx1; i++) {
    const x = self.valToPos(xs[i], "x", true);
    const y = self.valToPos(ys[i] as number, "y", true);
    if (i === idx0) stroke.moveTo(x, y);
    else stroke.lineTo(x, y);
  }
  return { stroke };
};
```

## 105: What does series.points.filter do?

`points.filter` returns the indices of the points to draw as markers, or `null` to draw none. Return a shorter list for large series, such as only the local maxima or every tenth point. This keeps the number of circles drawn small on large series.

## 106: What does points.space do?

`points.space` is the minimum average distance in CSS pixels between point centers before markers are drawn. When the points are closer than that, uPlot hides the markers so they do not blur into a solid mass. The default is twice the marker size. Raise it for dense series, or set `show` to a function that decides per series.

## 107: How does uPlot range the y scale automatically?

On each data change, uPlot scans the data of every series whose `auto` option is `true` and finds the minimum and maximum. For sorted data it can skip most of the scan, which is why `series.sorted` matters. The result is then passed through the scale's range rules, such as padding and soft limits.

## 108: Why does series.sorted matter?

`sorted` tells uPlot whether the series data is ascending, descending or unsorted. uPlot uses that to stop early when it searches for the min and max, instead of checking every value. Wrong values are the real risk: if you declare data as sorted when it is not, the scale can be wrong without any error.

## 109: How do you use a custom scale transform?

Set `distr: 100` on the scale and provide `fwd` and `bwd` functions. `fwd` maps a data value to the transformed space, and `bwd` maps it back. uPlot uses the transform for positions and ticks, so the axis labels show the original values. Use this for a scale such as square root or a custom physical unit.

```ts
import uPlot from "uplot";

const scales: uPlot.Scales = {
  y: {
    distr: 100,
    fwd: (v) => Math.sqrt(Math.max(v, 0)),
    bwd: (v) => v * v,
  },
};
```

## 110: How do you keep a log scale from failing on zero values?

Set `clamp` on the scale. A number clamps every value at or below zero to that number. A function receives the value and the scale limits and returns a number, which lets you choose a value relative to the scale's minimum. Clamping hides the true data, so mention it in the chart's label.

## 111: How do you stream data without rebuilding the chart?

Keep a fixed-length window of arrays in your code, push the new point, drop the oldest, and call `plot.setData(window, false)`. Passing `false` keeps the current scale limits, so the view does not jump on every point. Move the x limits yourself with `setScale` when the window slides, and wrap several updates in `batch` so they redraw once.

```ts
import uPlot from "uplot";

declare const plot: uPlot;
const MAX = 2000;
const xs: number[] = [];
const ys: number[] = [];

export function push(x: number, y: number): void {
  xs.push(x);
  ys.push(y);
  if (xs.length > MAX) {
    xs.shift();
    ys.shift();
  }
  plot.batch(() => {
    plot.setData([xs, ys], false);
    plot.setScale("x", { min: xs[0], max: xs[xs.length - 1] });
  });
}
```

## 112: Why use typed arrays with uPlot?

A typed array such as `Float64Array` stores numbers in a compact buffer, so it uses less memory than a regular array of boxed numbers. uPlot accepts typed arrays for the data columns, and it reads them directly. Keep the arrays typed from the source, for example when you decode a binary feed, instead of converting them to regular arrays on every update.

## 113: How do you plot a million points without freezing the page?

Downsample before you call uPlot. Common choices are min/max bucketing, which keeps the highest and lowest value in each pixel-wide bucket, and largest-triangle-three-buckets, which keeps the visual shape. Choose the bucket count from the chart's width in pixels, because a point per pixel is all the screen can show. Re-downsample when the user zooms in, and keep the raw data in memory for the detail view.

## 114: What do addGap and clipGaps do?

They are helpers for custom path builders. `addGap(gaps, from, to)` adds a gap range to a list, and `clipGaps` builds a `Path2D` clip for a list of gap ranges so the fill and stroke can be clipped around them. Use them when you write a path builder that needs to skip missing data the same way the built-in paths do. Most charts never need them.

## 115: How do you sync the cursor across several charts?

Give each chart the same `cursor.sync.key`. When the mouse moves over one chart, uPlot publishes its cursor position and the other charts in the group draw their cursor at the same x value. The scales decide how values map across charts, and `setSeries: true` also syncs the series focus and visibility.

```ts
import uPlot from "uplot";

const makeOpts = (): uPlot.Options => ({
  width: 600,
  height: 200,
  cursor: { sync: { key: "dashboard" } },
  series: [{}, { label: "Metric" }],
});
```

## 116: How do you sync zoom and not just the cursor?

Set `cursor.sync.scales` to `["x", null]`. The first entry is the x scale key, and the second is the y scale key or `null` to sync the y axis by its relative position in each chart. A key means the values match by value, so charts with different y ranges still line up on time.

## 117: What do the sync filters and match functions do?

`filters.pub` and `filters.sub` decide which events a chart sends and accepts. `match` holds functions that decide which scale of the publisher maps to which scale of the subscriber, and which series index matches. Use them when charts have different scale names or different series layouts, and keep the filter logic simple, because it runs on every mouse move.

## 118: How do you remove a chart from a sync group?

Call `plot.destroy()`, which unsubscribes the chart from the group. You can also read `uPlot.sync(key).plots` to see which charts are in the group. Removing a chart from the page without destroying it leaves a stale subscriber, which keeps receiving events for a detached element.

## 119: How does uPlot handle high-density screens?

uPlot sizes the canvas to the device pixel ratio, so the drawing is sharp on retina displays. The `width` and `height` you pass stay in CSS pixels, and the canvas is scaled up internally. If the window moves to a screen with another ratio, uPlot resizes the canvas and redraws. Check the result on both a standard and a high-density screen, because text and thin lines are the first things to look blurry.

## 120: What does pxAlign do?

`pxAlign` moves lines by a sub-pixel amount so a one-pixel horizontal or vertical line lands on whole canvas pixels, which makes it crisp. It is on by default. Turn it off for lines that should be antialiased, such as a smooth curve where the subpixel position matters, or pass a number to control the alignment for each series.

## 121: Why does uPlot cache element positions, and when do you call syncRect?

uPlot caches the result of `getBoundingClientRect` for the plotting area, so the cursor and drag code do not read layout on every mouse move. The cache is cleared on window resize and scroll. If your page moves the chart by another route, such as an animation, a sidebar change or a CSS transform, call `plot.syncRect()` after the move so the cursor lines up with the pointer.

## 122: What do the window resize and scroll listeners cost?

uPlot adds one resize listener and one scroll listener on the window, and `destroy` removes them. The scroll listener is registered in capture mode, so it runs for scrolling in any container. Each event only clears the cached rectangle, so the cost is small, but a page with many charts should create them lazily and destroy the ones that leave the screen.

## 123: How do you make a uPlot chart accessible?

The canvas has no DOM text, so screen readers cannot read the data from it. Put `role="img"` and a descriptive `aria-label` on the container, and give the data in a visually hidden table or a text summary next to the chart. The legend is DOM, so it is readable already, and it is a good place to put the series names and units.

## 124: How do you avoid HTML injection in uPlot labels?

Labels, titles and legend text are set with `textContent`, so they are safe. The risk comes from your own code: a custom tooltip or a legend `mount` that uses `innerHTML` with data from an API can run a script. Build those nodes with `createElement` and `textContent`, or escape the strings before you insert them.

## 125: How do you unit test code that uses uPlot?

Test the data preparation, the option builders and the formatting functions without a chart, because they do not need canvas. For the chart itself, render it in a browser test runner such as Playwright or Vitest in browser mode, where a real canvas exists. In plain jsdom, `getContext` returns `null`, so either mock the canvas with a package such as `jest-canvas-mock` or skip the render and test the options.

## 126: How do you use uPlot in a React component?

Create the chart in a `useEffect`, because the constructor needs a real DOM element. Keep the chart in a ref, update it with `setData` in a second effect when the data changes, and call `destroy` and disconnect the `ResizeObserver` in the cleanup. Creating the chart once and updating it is cheaper than rebuilding it on every render. React 18 and 19 run effects twice in development, and this pattern handles that because the cleanup destroys the first chart.

```tsx
import { useEffect, useRef } from "react";
import uPlot from "uplot";
import "uplot/dist/uPlot.min.css";

type Props = { data: uPlot.AlignedData; height?: number };

export function LineChart({ data, height = 300 }: Props) {
  const hostRef = useRef<HTMLDivElement>(null);
  const plotRef = useRef<uPlot | null>(null);

  useEffect(() => {
    const host = hostRef.current!;
    const plot = new uPlot(
      {
        width: host.clientWidth,
        height,
        scales: { x: { time: false } },
        series: [{}, { label: "Value" }],
      },
      data,
      host,
    );
    plotRef.current = plot;

    const ro = new ResizeObserver(([entry]) => {
      plot.setSize({ width: entry.contentRect.width, height });
    });
    ro.observe(host);

    return () => {
      ro.disconnect();
      plot.destroy();
      plotRef.current = null;
    };
    // The chart is created once. Data changes are handled below.
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, []);

  useEffect(() => {
    plotRef.current?.setData(data);
  }, [data]);

  return <div ref={hostRef} />;
}
```

## 127: How do you bundle uPlot, and does tree shaking help?

uPlot is a single module with no runtime dependencies, so the whole library is included in the bundle once you import it. Import the default export and the CSS file, and let your bundler minify the code. Measure the result with your bundler's analyzer rather than trusting a number from a README, because compression and your own code change the final size.

## 128: How do you export a uPlot chart as an image?

The chart is a canvas, so `plot.ctx.canvas.toDataURL("image/png")` returns a PNG of the canvas, which holds the series, axes and grid. The title, the legend and the cursor are DOM elements, so they are not in that image. To include them, draw the title and legend onto a second canvas yourself, or use a screenshot tool on the whole container.

```ts
import uPlot from "uplot";

declare const plot: uPlot;

export function downloadPng(): void {
  const a = document.createElement("a");
  a.href = plot.ctx.canvas.toDataURL("image/png");
  a.download = "chart.png";
  a.click();
}
```

## 129: Can uPlot output SVG?

No. uPlot draws only to canvas, so it has no SVG output and no `toSVG` method. If you need vector output for print or for a design tool, use a library that renders SVG, or draw the chart again with a separate SVG renderer from the same data. Canvas images are fine for screens and PNG exports, but they do not scale without loss.

## 130: How do you plot timestamps with nanosecond precision?

JavaScript numbers are doubles, and they keep only 53 bits of integer precision. A nanosecond Unix timestamp is about 1.7e18, which is larger than that, so the low digits are lost. Subtract a base timestamp in your own code so that the x values stay small, and keep the base in the axis label or in a legend note. The chart then works with offsets, which are precise enough for drawing.

## 131: What does uPlot leave out on purpose?

The README lists the non-features: no data parsing, aggregation or statistics, no transitions or animations, no collision avoidance for axis labels, no stacked series and no built-in drag panning. These are deliberate, to keep the library small and fast. Plan to do parsing and aggregation before the chart, to set label spacing yourself and to add panning through a plugin.

## 132: When should you choose a different library?

Choose another library when you need pie, radar, heatmap or 3D charts, built-in tooltips and animations, stacked areas as a standard option, or rich accessibility features. Choose ECharts or Highcharts for business dashboards with many chart types. Choose WebGL-based libraries when you need very high frame rates on massive streaming data, because the README points to WebGL for that case.

## 133: How do you add wheel zoom with a plugin?

Listen for `wheel` on `u.over`, prevent the page from scrolling, and compute the x value under the pointer with `posToVal`. Then call `setScale` with a new range around that value, scaled by the wheel delta. uPlot does not ship this, so keep the handler small and remove the listener in the `destroy` hook.

```ts
import uPlot from "uplot";

// Create one plugin per chart, because the listener is stored in the closure.
export function wheelZoom(factor = 0.2): uPlot.Plugin {
  let detach = () => {};
  return {
    hooks: {
      ready: [
        (u) => {
          const onWheel = (e: WheelEvent) => {
            e.preventDefault();
            const rect = u.over.getBoundingClientRect();
            const cursorVal = u.posToVal(e.clientX - rect.left, "x");
            const min = u.scales.x.min ?? 0;
            const max = u.scales.x.max ?? 1;
            const scale = e.deltaY < 0 ? 1 - factor : 1 + factor;
            u.setScale("x", {
              min: cursorVal - (cursorVal - min) * scale,
              max: cursorVal + (max - cursorVal) * scale,
            });
          };
          u.over.addEventListener("wheel", onWheel, { passive: false });
          detach = () => u.over.removeEventListener("wheel", onWheel);
        },
      ],
      destroy: [() => detach()],
    },
  };
}
```

## 134: How do you add drag panning?

Listen for `mousedown` on `u.over`, then `mousemove` and `mouseup` on the window. On each move, convert the pointer position to a value with `posToVal` and shift the x scale by the difference from where the drag started. The README notes that drag panning is left out on purpose, because a native drag can mean either zoom or selection. Set `cursor.drag.setScale: false` so the built-in drag does not zoom at the same time.

## 135: How do you emulate a stacked area chart?

uPlot does not stack series. Compute the running totals in your own code, so each layer is a cumulative line. Add the series from the largest cumulative total to the smallest, since later series draw on top, and give each one a `fill` that reaches down to the baseline of 0. The smallest layer then sits in front. The README lists stacked series as a non-feature and links to an article against stacked areas, so use this only when a stack is required.

## 136: The chart is blank. What do you check?

Check that the target element is in the DOM when the constructor runs, and that it has the width and height you expect. Check that the data is an array of equal-length columns with numbers, not strings. Check the time unit, since the default is seconds, and millisecond timestamps make the data span about a thousand times too far, which squeezes the points against one edge. Check that the CSS file is loaded, because a missing legend or overlay CSS can hide the expected layout.

## 137: How do you move a Chart.js config to uPlot?

Each Chart.js dataset becomes a uPlot series, and the labels array becomes the first column of the data. Chart.js `labels` are often strings, so convert them to numbers or timestamps first. Scales become the `scales` option, and per-dataset colors move to `stroke` and `fill`. Chart.js tooltips and animations have no direct equivalent, so plan a legend and a custom tooltip hook.

## 138: Can uPlot handle a live chart at 60 fps with huge data?

Only up to a point. A sliding window of a few thousand points, with `setData(data, false)` and batched updates, keeps a live chart smooth. Above that, redraws become the bottleneck even with downsampling, so the README suggests a WebGL library for very large real-time signals. Measure frame time in a `draw` hook before you choose.

## 139: How do you manage a dashboard with many charts?

Create each chart when its container is visible, and destroy it when it scrolls away or the view unmounts. Keep one shared data source, and give each chart a copy of only the columns it needs. Sync the cursor with a shared `sync.key` if the charts represent one time range. Clean up the resize observers, because a forgotten observer keeps a chart alive.

## 140: How do you show gaps from several sensors in one chart?

Use `uPlot.join` to put every sensor on one shared x column, which fills the missing points with `null`. Choose the null mode per table: `Retain` keeps the gaps where a sensor was silent, and `Remove` with `spanGaps: true` connects the line across them. Pick the mode per sensor, because a sensor that reports rarely should not be joined the same way as one that reports every second.

## 141: How do you react when the user hides or shows a series?

Add a `setSeries` hook. It fires after a series is toggled or focused, and it receives the chart, the series index (or `null`) and the series object. Use it to update your own state, such as a summary that totals only the visible series. Avoid calling `setSeries` from inside this hook, because that can fire the hook again.

## 142: When should you use the draw hook instead of drawSeries?

Use `drawSeries` when you need to paint on top of one series, or to draw something that belongs to that series, such as a highlight for its maximum. Use `draw` when you need to paint after everything is drawn, such as a label or a threshold line that must sit above the lines. Using `draw` is simpler, and `drawSeries` gives you per-series control.

## 143: How do you keep the legend usable with many series?

Hide the series that are not needed by default, and offer a control that shows one group at a time. Use `legend.isolate` for one-at-a-time views, and `legend.mount` to place the legend in a scrollable panel instead of under the chart. Give long labels a short form in the legend, and keep the full name in your own UI.

## 144: Why does the chart look wrong when a web font loads late?

The axis labels are measured with the font that was active when the chart was drawn. If a web font loads after that, the labels can overlap or misalign. Wait for `document.fonts.ready` before you create the chart, or call `redraw(true, true)` after the font loads so the labels are measured again.

```ts
import uPlot from "uplot";

declare const plot: uPlot;

document.fonts.ready.then(() => {
  plot.redraw(true, true);
});
```

## 145: What happens when the chart is in a hidden container?

When the container has `display: none`, the width measures as zero and cached positions are wrong. Create the chart with explicit `width` and `height`, and when the container becomes visible, call `plot.setSize` with the real width and then `plot.syncRect()`. Without that step, the cursor and selection can be offset from the pointer.

## 146: How do you test the rendered chart?

Pixel tests are the most direct check. Use a browser test tool such as Playwright to load a page with a fixed data set and take a screenshot of the container. Compare it with a saved baseline. Set a fixed width, height and font, so differences come from real changes and not from layout. Pair the screenshot with unit tests of your data code.

## 147: One chart with two scales or two charts with a sync key?

Use one chart with two y scales when the lines share the x axis and the reader must compare them at the same time, because they share a cursor and a legend. Use two charts with a shared sync key when the units or ranges differ a lot, or when each chart needs its own height. Two charts cost more memory, but each stays readable.

## 148: How do you upgrade uPlot safely?

Read the release notes for changed options, removed methods and typing changes, because the typings in `uPlot.d.ts` are the reference. Update the package in a branch, run your visual tests, and check any custom path builders and hooks, since they depend on internal details. Pin the version in your lockfile, so a new release does not change the chart without review.

## 149: How do you measure draw time in uPlot?

Record `performance.now()` in a `drawClear` hook and again in the `draw` hook, then subtract. Send the number to your metrics system, and compare it across data sizes and devices. This shows where the time goes, and it tells you whether downsampling or path caching will help before you change the code.

```ts
import uPlot from "uplot";

let start = 0;

const timing: uPlot.Plugin = {
  hooks: {
    drawClear: [
      () => {
        start = performance.now();
      },
    ],
    draw: [
      (u) => {
        const ms = performance.now() - start;
        console.debug(
          `uPlot draw took ${ms.toFixed(1)} ms for ${u.data[0].length} points`,
        );
      },
    ],
  },
};
```

## 150: What happens if you create a second chart in an element that already has one?

uPlot adds its DOM nodes to the target element, so the old chart stays in place and the two overlap. Call `destroy()` on the old instance first, or reuse the instance with `setData` and `setSize`. Keep a reference to every chart you create, so you can destroy it when the element is removed.
