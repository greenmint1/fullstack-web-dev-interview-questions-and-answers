# amCharts Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 questions and answers about amCharts: 50 easy, 50 moderate and 50 advanced. The answers target amCharts 5.26.0 (`@amcharts/amcharts5` on npm), and the release notes were checked through 5.25.6. Code examples are TypeScript that imports from the npm package, and amCharts 4 (`am4core`, `am4charts`) appears only where the questions compare the two versions.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is amCharts 5?](#1-what-is-amcharts-5)
- [2: How is amCharts 5 different from amCharts 4?](#2-how-is-amcharts-5-different-from-amcharts-4)
- [3: What license does amCharts 5 use?](#3-what-license-does-amcharts-5-use)
- [4: How do you install amCharts 5 with npm?](#4-how-do-you-install-amcharts-5-with-npm)
- [5: Which module do you import for each chart type?](#5-which-module-do-you-import-for-each-chart-type)
- [6: Can you use amCharts 5 without a bundler?](#6-can-you-use-amcharts-5-without-a-bundler)
- [7: What does am5.Root.new do?](#7-what-does-am5rootnew-do)
- [8: Why does the chart element need a height?](#8-why-does-the-chart-element-need-a-height)
- [9: Why does each element get its own root?](#9-why-does-each-element-get-its-own-root)
- [10: What is root.container?](#10-what-is-rootcontainer)
- [11: What is the factory pattern in amCharts 5?](#11-what-is-the-factory-pattern-in-amcharts-5)
- [12: What is the difference between set, setAll and get?](#12-what-is-the-difference-between-set-setall-and-get)
- [13: What does root.setThemes do?](#13-what-does-rootsetthemes-do)
- [14: What do the Animated and ResponsiveMax themes do?](#14-what-do-the-animated-and-responsivemax-themes-do)
- [15: When do you add the Dark theme?](#15-when-do-you-add-the-dark-theme)
- [16: How do you draw a column chart?](#16-how-do-you-draw-a-column-chart)
- [17: What are xAxes and yAxes on a chart?](#17-what-are-xaxes-and-yaxes-on-a-chart)
- [18: What is an axis renderer and why does every axis need one?](#18-what-is-an-axis-renderer-and-why-does-every-axis-need-one)
- [19: What is a CategoryAxis?](#19-what-is-a-categoryaxis)
- [20: What is a ValueAxis?](#20-what-is-a-valueaxis)
- [21: What is a series?](#21-what-is-a-series)
- [22: What do ColumnSeries and LineSeries need?](#22-what-do-columnseries-and-lineseries-need)
- [23: What is the data property on series and axes?](#23-what-is-the-data-property-on-series-and-axes)
- [24: Why do you set data last?](#24-why-do-you-set-data-last)
- [25: Why does a category axis need data as well as the series?](#25-why-does-a-category-axis-need-data-as-well-as-the-series)
- [26: What is the difference between setAll and push on data?](#26-what-is-the-difference-between-setall-and-push-on-data)
- [27: Why must colors be objects instead of strings?](#27-why-must-colors-be-objects-instead-of-strings)
- [28: What is am5.percent and when do you use it?](#28-what-is-am5percent-and-when-do-you-use-it)
- [29: How do you add a legend to an XY chart?](#29-how-do-you-add-a-legend-to-an-xy-chart)
- [30: How do you add a cursor to an XY chart?](#30-how-do-you-add-a-cursor-to-an-xy-chart)
- [31: How do you set tooltip text on a series?](#31-how-do-you-set-tooltip-text-on-a-series)
- [32: What is a PieSeries?](#32-what-is-a-pieseries)
- [33: What is a DateAxis?](#33-what-is-a-dateaxis)
- [34: Why must date values be timestamps?](#34-why-must-date-values-be-timestamps)
- [35: What is baseInterval on a DateAxis?](#35-what-is-baseinterval-on-a-dateaxis)
- [36: How do you pass date strings to a series?](#36-how-do-you-pass-date-strings-to-a-series)
- [37: What is the DataProcessor?](#37-what-is-the-dataprocessor)
- [38: What is the root locale?](#38-what-is-the-root-locale)
- [39: How do you set number and date formats?](#39-how-do-you-set-number-and-date-formats)
- [40: How do you add a chart title?](#40-how-do-you-add-a-chart-title)
- [41: What is the amCharts logo and when does it show?](#41-what-is-the-amcharts-logo-and-when-does-it-show)
- [42: What are bullets?](#42-what-are-bullets)
- [43: How do you show a scrollbar on an XY chart?](#43-how-do-you-show-a-scrollbar-on-an-xy-chart)
- [44: What is the ColorSet of a chart?](#44-what-is-the-colorset-of-a-chart)
- [45: How do you add the export menu?](#45-how-do-you-add-the-export-menu)
- [46: What is the stock module?](#46-what-is-the-stock-module)
- [47: What is a map chart?](#47-what-is-a-map-chart)
- [48: How do you draw a point on a map?](#48-how-do-you-draw-a-point-on-a-map)
- [49: What is the difference between a PieChart and a sliced chart?](#49-what-is-the-difference-between-a-piechart-and-a-sliced-chart)
- [50: What is the Gantt module?](#50-what-is-the-gantt-module)

### Moderate Questions (51-100)

- [51: How do you change the fill and stroke of a series?](#51-how-do-you-change-the-fill-and-stroke-of-a-series)
- [52: What is a template in amCharts 5?](#52-what-is-a-template-in-amcharts-5)
- [53: What is the difference between a setting and a template?](#53-what-is-the-difference-between-a-setting-and-a-template)
- [54: How do you hide and show a series?](#54-how-do-you-hide-and-show-a-series)
- [55: How do you update data with an animation?](#55-how-do-you-update-data-with-an-animation)
- [56: How do you build a live feed that keeps a fixed number of points?](#56-how-do-you-build-a-live-feed-that-keeps-a-fixed-number-of-points)
- [57: How do you read the data row behind a clicked column?](#57-how-do-you-read-the-data-row-behind-a-clicked-column)
- [58: How do you add and remove an event listener?](#58-how-do-you-add-and-remove-an-event-listener)
- [59: What are adapters and how do you use them?](#59-what-are-adapters-and-how-do-you-use-them)
- [60: What are states and how do you style hover?](#60-what-are-states-and-how-do-you-style-hover)
- [61: Why does a state change snap back after you set a value?](#61-why-does-a-state-change-snap-back-after-you-set-a-value)
- [62: How do you make a stacked column chart?](#62-how-do-you-make-a-stacked-column-chart)
- [63: How do you make a 100 percent stacked chart?](#63-how-do-you-make-a-100-percent-stacked-chart)
- [64: How do you draw a smoothed line?](#64-how-do-you-draw-a-smoothed-line)
- [65: How do you draw a candlestick chart?](#65-how-do-you-draw-a-candlestick-chart)
- [66: How do you add a second value axis on the other side?](#66-how-do-you-add-a-second-value-axis-on-the-other-side)
- [67: How do you zoom an axis from code?](#67-how-do-you-zoom-an-axis-from-code)
- [68: How do you stop axis labels from overlapping?](#68-how-do-you-stop-axis-labels-from-overlapping)
- [69: How do you add a horizontal reference line?](#69-how-do-you-add-a-horizontal-reference-line)
- [70: How do you make a donut chart?](#70-how-do-you-make-a-donut-chart)
- [71: How do you show labels and values on pie slices?](#71-how-do-you-show-labels-and-values-on-pie-slices)
- [72: How do you make a funnel chart?](#72-how-do-you-make-a-funnel-chart)
- [73: How do you build a treemap?](#73-how-do-you-build-a-treemap)
- [74: How do you draw a Sankey diagram?](#74-how-do-you-draw-a-sankey-diagram)
- [75: How do you choose a palette theme?](#75-how-do-you-choose-a-palette-theme)
- [76: How do you use the Adaptive or Monochrome theme?](#76-how-do-you-use-the-adaptive-or-monochrome-theme)
- [77: How do you write a custom theme?](#77-how-do-you-write-a-custom-theme)
- [78: How do you load a chart from a JSON config?](#78-how-do-you-load-a-chart-from-a-json-config)
- [79: What is the am5-chart element?](#79-what-is-the-am5-chart-element)
- [80: How do you save a chart as a JSON config?](#80-how-do-you-save-a-chart-as-a-json-config)
- [81: What does ChartSerializer leave out?](#81-what-does-chartserializer-leave-out)
- [82: How do you put formatted HTML into a label?](#82-how-do-you-put-formatted-html-into-a-label)
- [83: How do you hide the legend on small screens?](#83-how-do-you-hide-the-legend-on-small-screens)
- [84: How do you download a chart as a PNG?](#84-how-do-you-download-a-chart-as-a-png)
- [85: How do you export data to Excel or CSV?](#85-how-do-you-export-data-to-excel-or-csv)
- [86: How do you read CSV text into rows?](#86-how-do-you-read-csv-text-into-rows)
- [87: How do you set the time zone for dates?](#87-how-do-you-set-the-time-zone-for-dates)
- [88: When do you use GaplessDateAxis?](#88-when-do-you-use-gaplessdateaxis)
- [89: How do you color map polygons by a value?](#89-how-do-you-color-map-polygons-by-a-value)
- [90: How do you let users zoom a map?](#90-how-do-you-let-users-zoom-a-map)
- [91: How do you set up a stock chart with a volume panel?](#91-how-do-you-set-up-a-stock-chart-with-a-volume-panel)
- [92: How do you add a moving average to a stock chart?](#92-how-do-you-add-a-moving-average-to-a-stock-chart)
- [93: How do you make a horizontal bar chart?](#93-how-do-you-make-a-horizontal-bar-chart)
- [94: How do you draw a scatter chart?](#94-how-do-you-draw-a-scatter-chart)
- [95: How do you draw a bubble chart?](#95-how-do-you-draw-a-bubble-chart)
- [96: How do you draw a range area?](#96-how-do-you-draw-a-range-area)
- [97: How do you draw a word cloud?](#97-how-do-you-draw-a-word-cloud)
- [98: How do you draw a Venn diagram?](#98-how-do-you-draw-a-venn-diagram)
- [99: How do you draw a radar chart?](#99-how-do-you-draw-a-radar-chart)
- [100: How do you make a column link to a URL?](#100-how-do-you-make-a-column-link-to-a-url)

### Advanced Questions (101-150)

- [101: When should you choose the SVG renderer over canvas?](#101-when-should-you-choose-the-svg-renderer-over-canvas)
- [102: What goes wrong if you never dispose a root?](#102-what-goes-wrong-if-you-never-dispose-a-root)
- [103: How do you dispose every chart on the page at once?](#103-how-do-you-dispose-every-chart-on-the-page-at-once)
- [104: How do you know when a chart has finished drawing?](#104-how-do-you-know-when-a-chart-has-finished-drawing)
- [105: Why does an animated setting read back as 0 after appear?](#105-why-does-an-animated-setting-read-back-as-0-after-appear)
- [106: Why does a percent value have both percent and value?](#106-why-does-a-percent-value-have-both-percent-and-value)
- [107: Why does changing dataItem values not move anything on screen?](#107-why-does-changing-dataitem-values-not-move-anything-on-screen)
- [108: Why is dataItem.bullets undefined right after setAll?](#108-why-is-dataitembullets-undefined-right-after-setall)
- [109: How do you update a map shape many times per second?](#109-how-do-you-update-a-map-shape-many-times-per-second)
- [110: How do you keep a fast-updating chart responsive?](#110-how-do-you-keep-a-fast-updating-chart-responsive)
- [111: How do you turn off one animation and keep the rest?](#111-how-do-you-turn-off-one-animation-and-keep-the-rest)
- [112: What does sanitizeHTML do?](#112-what-does-sanitizehtml-do)
- [113: How do you show user input in a tooltip without an XSS risk?](#113-how-do-you-show-user-input-in-a-tooltip-without-an-xss-risk)
- [114: Why should you treat a JSON config as data?](#114-why-should-you-treat-a-json-config-as-data)
- [115: What do trusted, resources and onWarning do in JsonParser.parse?](#115-what-do-trusted-resources-and-onwarning-do-in-jsonparserparse)
- [116: Why do bullet factories need a specific signature for ChartSerializer?](#116-why-do-bullet-factories-need-a-specific-signature-for-chartserializer)
- [117: How do you make a chart accessible to screen readers?](#117-how-do-you-make-a-chart-accessible-to-screen-readers)
- [118: How do arrow keys move through data items?](#118-how-do-arrow-keys-move-through-data-items)
- [119: How does tabindexOrder change the focus order?](#119-how-does-tabindexorder-change-the-focus-order)
- [120: How does colorByDataItem work?](#120-how-does-colorbydataitem-work)
- [121: What does themeTags do?](#121-what-does-themetags-do)
- [122: What is the animations setting?](#122-what-is-the-animations-setting)
- [123: Which wins, a ResponsiveMax rule or a setting in code?](#123-which-wins-a-responsivemax-rule-or-a-setting-in-code)
- [124: How does the Responsive theme differ from ResponsiveMax?](#124-how-does-the-responsive-theme-differ-from-responsivemax)
- [125: How do you keep amCharts out of server rendering?](#125-how-do-you-keep-amcharts-out-of-server-rendering)
- [126: How do you bundle amCharts without making the page heavy?](#126-how-do-you-bundle-amcharts-without-making-the-page-heavy)
- [127: How do you test code that builds amCharts charts?](#127-how-do-you-test-code-that-builds-amcharts-charts)
- [128: How do you translate a v4 dataFields setting to v5?](#128-how-do-you-translate-a-v4-datafields-setting-to-v5)
- [129: How do you port a v4 legend and dispose call to v5?](#129-how-do-you-port-a-v4-legend-and-dispose-call-to-v5)
- [130: How do you find the v5 equivalent of a v4 class?](#130-how-do-you-find-the-v5-equivalent-of-a-v4-class)
- [131: How do you tell several line series apart without relying on color?](#131-how-do-you-tell-several-line-series-apart-without-relying-on-color)
- [132: What is ChordDirected, and how does it differ from Chord?](#132-what-is-chorddirected-and-how-does-it-differ-from-chord)
- [133: What does an arc diagram show?](#133-what-does-an-arc-diagram-show)
- [134: How do you keep Sankey nodes in a fixed order?](#134-how-do-you-keep-sankey-nodes-in-a-fixed-order)
- [135: What does a force-directed hierarchy do differently?](#135-what-does-a-force-directed-hierarchy-do-differently)
- [136: When do you use a tree or a pack instead of a treemap?](#136-when-do-you-use-a-tree-or-a-pack-instead-of-a-treemap)
- [137: Which hierarchy settings are already defaults?](#137-which-hierarchy-settings-are-already-defaults)
- [138: What does maxTooltipDistance do, and why is unset different from 0?](#138-what-does-maxtooltipdistance-do-and-why-is-unset-different-from-0)
- [139: How do you highlight related elements on hover?](#139-how-do-you-highlight-related-elements-on-hover)
- [140: How do you control word cloud placement?](#140-how-do-you-control-word-cloud-placement)
- [141: How do you fill shapes with a pattern?](#141-how-do-you-fill-shapes-with-a-pattern)
- [142: How do you save a chart as an SVG file from code?](#142-how-do-you-save-a-chart-as-an-svg-file-from-code)
- [143: What goes wrong when React strict mode mounts a chart twice?](#143-what-goes-wrong-when-react-strict-mode-mounts-a-chart-twice)
- [144: When should you use the AI Kit, and when should you not?](#144-when-should-you-use-the-ai-kit-and-when-should-you-not)
- [145: How do you show weekends in a Gantt chart?](#145-how-do-you-show-weekends-in-a-gantt-chart)
- [146: When is amCharts a better choice than the alternatives?](#146-when-is-amcharts-a-better-choice-than-the-alternatives)
- [147: How do you verify an API before you use it?](#147-how-do-you-verify-an-api-before-you-use-it)
- [148: What does shipping amCharts in a commercial product require?](#148-what-does-shipping-amcharts-in-a-commercial-product-require)
- [149: How do you use amCharts in React?](#149-how-do-you-use-amcharts-in-react)
- [150: How do you use amCharts in Angular?](#150-how-do-you-use-amcharts-in-angular)

---

# Easy Questions (1-50)

## 1: What is amCharts 5?

amCharts 5 is a JavaScript charting library that draws charts inside a page element, on a canvas by default or as SVG when you ask for it. It covers XY charts (line, area, column, bar, scatter, candlestick), pie and sliced charts, maps, stock charts, Gantt charts, hierarchy and flow diagrams, radar and gauges, timelines, word clouds and Venn diagrams. Each chart is built from objects (a root, axes, series, templates) that you create and configure in code or from a JSON config.

## 2: How is amCharts 5 different from amCharts 4?

amCharts 5 is a rewrite with a different API, so v4 code cannot be pasted in. v4 used `am4core.create()`, `am4charts` classes and `dataFields`. v5 starts with `am5.Root.new()`, splits chart types into separate modules, creates every object with a `.new(root, settings)` factory, and passes settings in the constructor.

```ts
// amCharts 4 (legacy, do not use in new code)
const chart = am4core.create("chartdiv", am4charts.XYChart);

// amCharts 5
const root = am5.Root.new("chartdiv");
const chart = root.container.children.push(am5xy.XYChart.new(root, {}));
```

## 3: What license does amCharts 5 use?

The npm package is covered by a freeware "linkware" license, which the package ships as a LICENSE file. You may use it in commercial projects and bundle it with your own code, as long as the amCharts logo and its link stay on the charts, the LICENSE file stays with the code, and you do not sell the library or distribute it on its own. A commercial license from amCharts removes the logo requirement and supersedes the bundled license; you activate it with `am5.addLicense()`. Read the LICENSE file for the exact terms before shipping.

## 4: How do you install amCharts 5 with npm?

Install the core package, and the geodata package if you draw maps. Chart families and themes are imported from subpaths of the core package, so there is no separate install per chart type.

```bash
npm install @amcharts/amcharts5
npm install @amcharts/amcharts5-geodata   # only for map charts
```

## 5: Which module do you import for each chart type?

Each chart family is a subpath import. The core `@amcharts/amcharts5` package holds the root, settings, colors and data helpers, and it is always needed. Use the table to pick the right module.

```ts
import * as am5 from "@amcharts/amcharts5";
import * as am5xy from "@amcharts/amcharts5/xy"; // line, column, area, scatter, candlestick
import * as am5percent from "@amcharts/amcharts5/percent"; // pie, donut, funnel, pyramid
import * as am5map from "@amcharts/amcharts5/map"; // map charts
import * as am5stock from "@amcharts/amcharts5/stock"; // stock charts (needs xy)
import * as am5hierarchy from "@amcharts/amcharts5/hierarchy"; // treemap, sunburst, tree
import * as am5flow from "@amcharts/amcharts5/flow"; // Sankey, chord, arc diagram
```

## 6: Can you use amCharts 5 without a bundler?

Yes. Load `dist/index.js` first with a plain `<script>` tag (not `type="module"`), then the family files you need, such as `dist/xy.js`. Each file adds a global, `am5` for the core and `am5xy` for XY charts. Stock, Gantt, radar and timeline charts are built on XY, so load `xy.js` before them. Pin one version across all the script tags, because mixing versions breaks the page.

```html
<script src="https://cdn.jsdelivr.net/npm/@amcharts/amcharts5@5.26.0/dist/index.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@amcharts/amcharts5@5.26.0/dist/xy.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@amcharts/amcharts5@5.26.0/dist/themes/Animated.js"></script>
```

## 7: What does am5.Root.new do?

`am5.Root.new()` creates the root, the object that owns one chart area. It takes a div id or an HTML element and returns a Root, which holds the top container, the themes, the locale, the time zone, the number and date formatters, and the renderer. Every other amCharts object takes the root as its first argument.

```ts
import * as am5 from "@amcharts/amcharts5";

const root = am5.Root.new("chartdiv");
// or pass the element itself
const el = document.getElementById("chartdiv")!;
const root2 = am5.Root.new(el);
```

## 8: Why does the chart element need a height?

The chart fills the element it is drawn in, and a `div` with no height collapses to zero pixels, so the chart is invisible even though it was created. Give the element a height in CSS or with an inline style. A width is usually 100% of the parent, and the responsive theme handles the rest.

```html
<div id="chartdiv" style="width: 100%; height: 500px;"></div>
```

## 9: Why does each element get its own root?

A root is bound to one DOM element, and a second `Root.new()` on the same element throws "You cannot have multiple Roots on the same DOM node". To replace a chart, dispose the old root first with `root.dispose()`. Separate elements on one page each get their own root, which is also how a chart in a modal works.

## 10: What is root.container?

`root.container` is the top-level container of a root. Charts are pushed into its `children`, which keeps them in the root's layout. With a legend or a title on the chart, the chart itself is the container's child, not the root.

```ts
import * as am5 from "@amcharts/amcharts5";
import * as am5xy from "@amcharts/amcharts5/xy";

const root = am5.Root.new("chartdiv");
const chart = root.container.children.push(am5xy.XYChart.new(root, {}));
```

## 11: What is the factory pattern in amCharts 5?

Every amCharts object is made with a static `.new()` call, not with the `new` keyword: `am5xy.ColumnSeries.new(root, { ... })`. The root is always the first argument, and the second is a settings object. Calling `new am5xy.ColumnSeries()` does not work because the constructor needs a root and is not meant to be called directly. `am5.Root` is the one exception, since it takes an element id.

## 12: What is the difference between set, setAll and get?

`sprite.set(key, value)` changes one setting, and `sprite.setAll({ ... })` changes several at once, which is cheaper and keeps the code short. `sprite.get(key)` reads a setting back. `set()` also returns the value it set, so you can store a created object inline.

```ts
import * as am5 from "@amcharts/amcharts5";
import * as am5xy from "@amcharts/amcharts5/xy";

const root = am5.Root.new("chartdiv");
const chart = root.container.children.push(am5xy.XYChart.new(root, {}));
const cursor = chart.set("cursor", am5xy.XYCursor.new(root, {}));
chart.setAll({ paddingLeft: 0, paddingRight: 10 });
const padding = chart.get("paddingLeft");
```

## 13: What does root.setThemes do?

`root.setThemes()` applies an array of theme instances to the root, and each theme is created with `.new(root)`. Themes apply in order, so a later theme overrides an earlier one for the same setting. Set themes before creating charts, because objects read the themes when they are made.

```ts
import * as am5 from "@amcharts/amcharts5";
import am5themes_Animated from "@amcharts/amcharts5/themes/Animated";
import am5themes_ResponsiveMax from "@amcharts/amcharts5/themes/ResponsiveMax";

const root = am5.Root.new("chartdiv");
root.setThemes([
  am5themes_Animated.new(root),
  am5themes_ResponsiveMax.new(root),
]);
```

## 14: What do the Animated and ResponsiveMax themes do?

The Animated theme animates the chart when it appears, when values change and when the axes zoom. ResponsiveMax (added in 5.22.0) fits labels and legends to the space they get, hides parts only as a last step, and lets a phone swipe scroll the page over the chart. The library's guidance is to put both on every chart, and to add a palette theme after them.

## 15: When do you add the Dark theme?

Add `am5themes_Dark` when the page background is dark, since the default text, grid and tooltip colors are dark and would not be visible. Put it after Animated and ResponsiveMax. The palette themes with a Dark suffix, such as `MaterialDark`, already carry dark interface colors, so do not add `Dark` on top of them.

```ts
import am5themes_Dark from "@amcharts/amcharts5/themes/Dark";

root.setThemes([
  am5themes_Animated.new(root),
  am5themes_ResponsiveMax.new(root),
  am5themes_Dark.new(root),
]);
```

## 16: How do you draw a column chart?

Make an XY chart, add a category x axis and a value y axis, push a `ColumnSeries` to the chart's series, and set the data on the axis and the series. Every object takes the root first, and every axis needs a renderer. The category axis also needs the data, which is the most common mistake.

```ts
import * as am5 from "@amcharts/amcharts5";
import * as am5xy from "@amcharts/amcharts5/xy";

const root = am5.Root.new("chartdiv");
const chart = root.container.children.push(am5xy.XYChart.new(root, {}));

const xAxis = chart.xAxes.push(
  am5xy.CategoryAxis.new(root, {
    categoryField: "country",
    renderer: am5xy.AxisRendererX.new(root, {}),
  }),
);
const yAxis = chart.yAxes.push(
  am5xy.ValueAxis.new(root, {
    renderer: am5xy.AxisRendererY.new(root, {}),
  }),
);
const series = chart.series.push(
  am5xy.ColumnSeries.new(root, {
    xAxis,
    yAxis,
    categoryXField: "country",
    valueYField: "visits",
  }),
);

const data = [
  { country: "France", visits: 1114 },
  { country: "Spain", visits: 711 },
];
xAxis.data.setAll(data);
series.data.setAll(data);
```

## 17: What are xAxes and yAxes on a chart?

`chart.xAxes` and `chart.yAxes` are lists of axes, and you add an axis with `push()`. An XY chart can have several axes on each side, for example a second value axis for a different unit. A series says which axes it uses through its `xAxis` and `yAxis` settings.

## 18: What is an axis renderer and why does every axis need one?

A renderer draws the axis: its line, ticks, grid and labels. `am5xy.AxisRendererX` draws a horizontal axis and `AxisRendererY` a vertical one. Without a renderer the axis has no shape and the chart fails to build, so pass one in every axis's settings. Label styling goes on `renderer.labels.template`.

```ts
const yRenderer = am5xy.AxisRendererY.new(root, {});
yRenderer.labels.template.setAll({ fontSize: 12 });
const yAxis = chart.yAxes.push(
  am5xy.ValueAxis.new(root, { renderer: yRenderer }),
);
```

## 19: What is a CategoryAxis?

A `CategoryAxis` spaces its items evenly, one per category, with the category name as the label. Set `categoryField` to the data field that holds the name, and give the axis the data with `axis.data.setAll()`. Use `GaplessDateAxis` instead when the categories are dates and you want missing days removed.

## 20: What is a ValueAxis?

A `ValueAxis` is a numeric axis, and it sets its own range from the data unless you give `min` and `max`. It needs a renderer. Set `strictMinMax: true` to keep the range exactly at your min and max even when the data goes past it.

```ts
const yAxis = chart.yAxes.push(
  am5xy.ValueAxis.new(root, {
    renderer: am5xy.AxisRendererY.new(root, {}),
    min: 0,
    max: 100,
    strictMinMax: true,
  }),
);
```

## 21: What is a series?

A series draws data as shapes. You add one to `chart.series` with `push()`, and it reads each data row through field settings such as `valueYField` and `categoryXField`. A chart can hold many series, and each series has its own data, colors and tooltip.

## 22: What do ColumnSeries and LineSeries need?

Both need an x axis, a y axis, a field for each axis, and data. A column series takes `categoryXField` for a category axis or `valueXField` for a value axis, and `valueYField` for the height. A line series takes the same field settings and draws a line through the points.

```ts
const line = chart.series.push(
  am5xy.LineSeries.new(root, {
    name: "Visits",
    xAxis,
    yAxis,
    categoryXField: "country",
    valueYField: "visits",
  }),
);
line.data.setAll(data);
```

## 23: What is the data property on series and axes?

`series.data` and `axis.data` are list objects that hold the rows the object draws. You fill them with `setAll(array)` to replace everything, or with `push()` and `setIndex()` for smaller changes. `series.dataItems` is a plain JavaScript array of the items that were made from those rows.

## 24: Why do you set data last?

amCharts creates the objects for each data row as soon as data is set, so settings and templates added afterwards may not reach them. The docs call out the case of an event listener on a template added after `data.setAll()`, which never reaches pie slices or map polygons. Configure axes, series, templates and events first, then call `data.setAll()` last.

## 25: Why does a category axis need data as well as the series?

The category labels come from the axis's own `data`, not from the series. If only the series gets the data, the axis is empty and the chart shows no labels, although the columns may still draw. Set the same array on both the category axis and each series that uses it.

## 26: What is the difference between setAll and push on data?

`data.setAll(array)` replaces every row and redraws without a transition, which suits a new data set. `data.push(row)` adds one row at the end, and `data.setIndex(i, row)` replaces one row and animates the change. For a live feed, push and remove from the front to keep the list at a fixed length.

## 27: Why must colors be objects instead of strings?

amCharts 5 expects colors as `Color` objects, made with `am5.color()`, so it can blend and convert them. A raw hex string is not accepted in a setting, and passing one leads to colors that do not show. Use a number, a CSS string inside `am5.color()`, or an rgb string.

```ts
import * as am5 from "@amcharts/amcharts5";

series.columns.template.setAll({
  fill: am5.color(0x297373),
  stroke: am5.color("#ffffff"),
  fillOpacity: 0.9,
});
```

## 28: What is am5.percent and when do you use it?

`am5.percent(50)` makes a percent value, which settings use where a position or size can be a share of the container, such as the inner radius of a donut or a bullet location. Plain numbers mean pixels in most settings, so a value like `50` is not 50 percent. `am5.percent(50).percent` reads back 50, and `.value` reads back 0.5.

## 29: How do you add a legend to an XY chart?

Create an `am5.Legend`, push it into the chart's `children`, and set its `data` to the chart's series. The legend lists each series and toggles it on click, and `autoFit` lets it shrink or scroll on small screens.

```ts
import * as am5 from "@amcharts/amcharts5";

const legend = chart.children.push(
  am5.Legend.new(root, {
    centerX: am5.p50,
    x: am5.p50,
  }),
);
legend.data.setAll(chart.series.values);
```

## 30: How do you add a cursor to an XY chart?

Set an `XYCursor` on the chart. Its `behavior` decides what a drag does: `"zoomX"` zooms the x axis, `"selectX"` selects a range, and `"none"` only shows the cursor. Put the cursor on the chart with `chart.set("cursor", ...)`, which also returns it.

```ts
import * as am5xy from "@amcharts/amcharts5/xy";

const cursor = chart.set(
  "cursor",
  am5xy.XYCursor.new(root, {
    behavior: "zoomX",
  }),
);
cursor.lineY.set("visible", false);
```

## 31: How do you set tooltip text on a series?

Set `tooltip` on the series with `am5.Tooltip.new(root, { labelText: "..." })`, and the text is a template with fields in braces, such as `{valueY}`. The tooltip shows on hover and on focus, and by default it shows the same text for every item in the category.

```ts
import * as am5 from "@amcharts/amcharts5";

series.set(
  "tooltip",
  am5.Tooltip.new(root, {
    labelText: "{categoryX}: {valueY}",
  }),
);
```

## 32: What is a PieSeries?

A `PieSeries` draws slices from a value field and a category field. It lives in the percent module, `@amcharts/amcharts5/percent`, together with `PieChart`. Set `valueField` and `categoryField` in the settings, and pass the data with `series.data.setAll()`.

```ts
import * as am5 from "@amcharts/amcharts5";
import * as am5percent from "@amcharts/amcharts5/percent";

const root = am5.Root.new("chartdiv");
const chart = root.container.children.push(am5percent.PieChart.new(root, {}));
const series = chart.series.push(
  am5percent.PieSeries.new(root, {
    valueField: "value",
    categoryField: "category",
  }),
);
series.data.setAll([
  { category: "Desktop", value: 58 },
  { category: "Mobile", value: 42 },
]);
```

## 33: What is a DateAxis?

A `DateAxis` is an XY axis for time. Its values must be numbers, meaning timestamps in milliseconds, and the axis places the grid by time units. Pass `Date` objects through `getTime()` or convert date strings with a data processor, and set the series' `valueXField` to the timestamp field.

## 34: Why must date values be timestamps?

A `DateAxis` works on numbers, so a `Date` object or a date string in the data is not read as a time. Convert each date to a timestamp with `date.getTime()` before setting the data, or let a `DataProcessor` convert the field for you. A timestamp keeps the axis correct across time zones when you set the zone on the root.

```ts
const rows = [
  { date: new Date("2026-01-01").getTime(), value: 10 },
  { date: new Date("2026-01-02").getTime(), value: 14 },
];
```

## 35: What is baseInterval on a DateAxis?

`baseInterval` tells the axis the spacing of the data, such as one day, so it can group and label the points correctly. Set it to an object like `{ timeUnit: "day", count: 1 }`. If you leave it out, the axis works the spacing out from the data, which is fine for regular data.

```ts
const dateAxis = chart.xAxes.push(
  am5xy.DateAxis.new(root, {
    baseInterval: { timeUnit: "day", count: 1 },
    renderer: am5xy.AxisRendererX.new(root, {}),
  }),
);
```

## 36: How do you pass date strings to a series?

Give the series a `DataProcessor` before setting its data, and list the date fields with the format that the strings use. The processor converts those fields to timestamps for you. Without a format the browser's `Date` parses the string, and a date-only string like `"2024-03-15"` is read as midnight UTC.

```ts
import * as am5 from "@amcharts/amcharts5";

series.data.processor = am5.DataProcessor.new(root, {
  dateFields: ["date"],
  dateFormat: "yyyy-MM-dd",
  numericFields: ["value"],
});
series.data.setAll(rows);
```

## 37: What is the DataProcessor?

`am5.DataProcessor` converts fields of incoming rows: dates, numbers, colors, and empty values. It runs when you call `data.setAll()` or `push()`, so it fits external API data that arrives as strings. Its `emptyAs` setting replaces null, undefined and empty strings with a value, but keeps zero and false.

## 38: What is the root locale?

`root.locale` sets the language and number separators that the chart uses for month names, weekdays, number formatting and the export menu labels. Import a locale such as `am5locales_de_DE` from `@amcharts/amcharts5/locales/de_DE` and assign it. Without it the chart uses English.

```ts
import am5locales_de_DE from "@amcharts/amcharts5/locales/de_DE";

root.locale = am5locales_de_DE;
```

## 39: How do you set number and date formats?

Set them on the root's formatters with `setAll`. `root.numberFormatter` takes a pattern such as `"#,###.##"` and `root.dateFormatter` takes a pattern such as `"yyyy-MM-dd"`. Labels and tooltips that use `{valueY}` read the formatter, so one change applies across the chart.

```ts
root.numberFormatter.setAll({ numberFormat: "#,###.00" });
root.dateFormatter.setAll({ dateFormat: "yyyy-MM-dd" });
```

## 40: How do you add a chart title?

Push an `am5.Label` into the chart's `children` with `text` and `fontSize`, and set `centerX` and `x` to `am5.p50` to center it. Put titles on the chart, not in HTML around the element, so the exporter and the layout include them.

```ts
import * as am5 from "@amcharts/amcharts5";

chart.children.unshift(
  am5.Label.new(root, {
    text: "Monthly visits",
    fontSize: 18,
    fontWeight: "bold",
    x: am5.p50,
    centerX: am5.p50,
  }),
);
```

## 41: What is the amCharts logo and when does it show?

Without a license, the amCharts logo appears on every chart, after a short delay on the first load, and the free license requires it to stay. A commercial license removes it. You choose the corner with `root.logoPosition` (`"bl"`, `"br"`, `"tl"` or `"tr"`) but you cannot remove it without a license.

## 42: What are bullets?

A bullet is a shape or label drawn on top of a data point, such as a circle on a line point or a label on a column. You add one to a series with `series.bullets.push()`, and the function it receives gets the root and the data item, which lets it decide per point what to show.

```ts
import * as am5 from "@amcharts/amcharts5";

series.bullets.push(function (root, series, dataItem) {
  return am5.Bullet.new(root, {
    sprite: am5.Circle.new(root, { radius: 4, fill: series.get("fill") }),
  });
});
```

## 43: How do you show a scrollbar on an XY chart?

Set `scrollbarX` or `scrollbarY` on the chart to an `am5.Scrollbar`. The scrollbar zooms the axis when you drag its ends, and with `ResponsiveMax` it hides on small charts and gives way to pinch zoom on phones.

```ts
import * as am5 from "@amcharts/amcharts5";

chart.set("scrollbarX", am5.Scrollbar.new(root, { orientation: "horizontal" }));
```

## 44: What is the ColorSet of a chart?

The ColorSet holds the palette the chart uses for new series, reached with `chart.get("colors")`. With three or more series in one XY chart, the default palette is hard to tell apart, so set its `step` before adding the series, or use a palette theme such as `Colorblind`.

```ts
chart.set("colors", am5.ColorSet.new(root, { step: 3 }));
```

## 45: How do you add the export menu?

Create an `Exporting` plugin with an `ExportingMenu` and pass the rows as `dataSource`. The menu then offers PNG, JPG, SVG, PDF, CSV, XLSX and JSON, and the data formats appear only when `dataSource` holds rows. Import from `@amcharts/amcharts5/plugins/exporting`.

```ts
import * as am5plugins_exporting from "@amcharts/amcharts5/plugins/exporting";

am5plugins_exporting.Exporting.new(root, {
  menu: am5plugins_exporting.ExportingMenu.new(root, {}),
  filePrefix: "visits",
  dataSource: data,
});
```

## 46: What is the stock module?

The stock module, `@amcharts/amcharts5/stock`, has the classes for financial charts: `StockChart`, the `StockToolbar` with period buttons, indicators and drawing tools, and dozens of indicators such as moving averages. It is built on the XY charts, so load `xy.js` first when you use script tags.

## 47: What is a map chart?

A `MapChart` from `@amcharts/amcharts5/map` draws shapes from geodata with `MapPolygonSeries`, and points with `MapPointSeries`. The shapes come from the separate `@amcharts/amcharts5-geodata` package, which you import as a module, for example `am5geodata_worldLow`. Without the geodata the map draws nothing.

## 48: How do you draw a point on a map?

Add a `MapPointSeries` to the map chart and give it data with `latitude` and `longitude` fields. Each data row becomes a bullet at that position, and you can style it through the series' `bullets` function.

```ts
import * as am5map from "@amcharts/amcharts5/map";

const pointSeries = chart.series.push(am5map.MapPointSeries.new(root, {}));
pointSeries.data.setAll([
  { latitude: 48.8566, longitude: 2.3522, title: "Paris" },
]);
```

## 49: What is the difference between a PieChart and a sliced chart?

Both are in the percent module. A `PieChart` draws a pie or a donut with `PieSeries`. Sliced charts such as `FunnelSeries` and `PyramidSeries` draw stacked trapezoid slices, and `PictorialStackedSeries` draws shaped slices. All of them take a value field and a category field.

## 50: What is the Gantt module?

The Gantt module, `@amcharts/amcharts5/gantt`, draws project timelines with tasks, categories and dependencies. It needs the XY module and the color picker plugin loaded first when you use script tags. The Gantt chart uses its own category and date axes, `GanttCategoryAxis` and `GanttDateAxis`.

# Moderate Questions (51-100)

## 51: How do you change the fill and stroke of a series?

Series draw their shapes from templates, so the fill of columns, lines and bullets is set on the series' template or on the series itself. The simplest form is `series.set("fill", ...)` and `series.set("stroke", ...)`, which set the default for the series. Use `series.columns.template` or `series.strokes.template` when only one part should change.

```ts
import * as am5 from "@amcharts/amcharts5";

series.set("fill", am5.color(0x297373));
series.set("stroke", am5.color(0x297373));
series.columns.template.setAll({ cornerRadiusTL: 4, cornerRadiusTR: 4 });
```

## 52: What is a template in amCharts 5?

A template is the set of settings that every new object of one kind gets, such as every column in a series or every label on an axis. Each template is reached through a property, for example `series.columns.template` or `xAxis.get("renderer").labels.template`. Set the template before the data, because objects made from the data copy the template at creation.

## 53: What is the difference between a setting and a template?

A setting changes one object, while a template changes every object of that kind that is created from it. Changing `series.set("fill", ...)` affects the series' default, but a column already created keeps its own values. Use `template.setAll()` to style all columns, and `dataItem.get("...")` to read one column.

## 54: How do you hide and show a series?

Call `series.hide()` and `series.show()`, which animate the series out and in and keep it in the legend. The legend also does this when a user clicks a series entry. To keep the series out of the chart and the legend, set `series.set("visible", false)` and `series.set("showInLegend", false)`.

```ts
series.hide(); // animates out, stays in the legend
series.show(500); // animates back in, duration in ms
```

## 55: How do you update data with an animation?

`data.setAll()` replaces the whole list without a transition, so use `data.setIndex(i, row)` for each row that changes. Each `setIndex` call animates the change from the old value to the new one. For many rows, loop over the array and call `setIndex` for each index, and set `interpolationDuration` to 0 when that is too slow.

```ts
newRows.forEach(function (row, i) {
  series.data.setIndex(i, row);
});
```

## 56: How do you build a live feed that keeps a fixed number of points?

Push each new point with `data.push()` and remove the oldest one with `data.removeIndex(0)`. This keeps the length fixed and animates the shift. For high rates, set `interpolationDuration: 0` on the series and the axes, and `root.fps` to 30 so the chart draws less often.

```ts
function addPoint(value: number) {
  series.data.push({ date: Date.now(), value });
  if (series.data.length > 100) {
    series.data.removeIndex(0);
  }
}
```

## 57: How do you read the data row behind a clicked column?

Listen to the `click` event on the template, and read `ev.target.dataItem`. Its `dataContext` is the original row object you passed to `data.setAll()`, which is the easiest way to get your own fields back. Use `events.on`, not a DOM listener, because amCharts resolves the pointer itself and touch taps may not reach the page.

```ts
series.columns.template.events.on("click", function (ev) {
  const row = ev.target.dataItem?.dataContext as { country: string };
  console.log("Clicked", row.country);
});
```

## 58: How do you add and remove an event listener?

`events.on()` returns a disposer. Call `dispose()` on it to remove the listener, which is needed when a listener belongs to a component that goes away while the chart lives on. `events.once()` runs the listener a single time and removes it. Listeners on objects inside the root are removed when the root is disposed.

```ts
const handler = series.columns.template.events.on("pointerover", function () {
  console.log("over a column");
});
handler.dispose();

series.events.once("datavalidated", function () {
  console.log("data processed once");
});
```

## 59: What are adapters and how do you use them?

An adapter changes a setting's value just before it is applied, based on the target object. You attach it with `adapters.add(key, fn)`, and the function returns the new value. Adapters let you color each column by its value without creating a template per row. They are not kept by `ChartSerializer`, so they must be added in code.

```ts
series.columns.template.adapters.add("fill", function (fill, target) {
  const value = target.dataItem?.get("valueY") as number;
  return value > 100 ? am5.color(0x2e7d32) : am5.color(0xc62828);
});
```

## 60: What are states and how do you style hover?

A state is a named set of settings that an object takes on in a situation, such as `hover`, `active` or `disabled`. You create one with `states.create("hover", { ... })`, and amCharts applies it when the pointer is over the object. The change animates over `stateAnimationDuration`, which you can set to 0 to turn the animation off.

```ts
series.columns.template.states.create("hover", {
  fillOpacity: 0.8,
  scale: 1.05,
});
```

## 61: Why does a state change snap back after you set a value?

A state remembers the value it first replaced, and restores that value on every unhover. If you change a setting such as `fill` later, the next unhover puts back the old value. Change the setting in both places: on the sprite, and on its `"default"` state through `states.lookup("default")`.

```ts
polygon.set("fill", color);
polygon.states.lookup("default")?.set("fill", color);
```

## 62: How do you make a stacked column chart?

Set `stacked: true` on each column series that should stack, and the series are added on top of each other per category. Use the same value axis for all of them and keep the same category field. The order of the series in `chart.series` sets the stacking order from the bottom up.

```ts
const a = chart.series.push(
  am5xy.ColumnSeries.new(root, {
    name: "Mobile",
    xAxis,
    yAxis,
    stacked: true,
    categoryXField: "month",
    valueYField: "mobile",
  }),
);
const b = chart.series.push(
  am5xy.ColumnSeries.new(root, {
    name: "Desktop",
    xAxis,
    yAxis,
    stacked: true,
    categoryXField: "month",
    valueYField: "desktop",
  }),
);
```

## 63: How do you make a 100 percent stacked chart?

Use stacked columns and set `valueYShow: "valueYTotalPercent"` on the series, which makes each series report its share of the column total. The value axis then reads in percent of the total. Without that setting the axis keeps showing the raw values, so the chart looks stacked but not normalized.

```ts
const series = chart.series.push(
  am5xy.ColumnSeries.new(root, {
    xAxis,
    yAxis,
    stacked: true,
    categoryXField: "month",
    valueYField: "desktop",
    valueYShow: "valueYTotalPercent",
  }),
);
```

## 64: How do you draw a smoothed line?

Use `SmoothedXLineSeries` or `SmoothedYLineSeries` from the XY module instead of `LineSeries`. The smoothing draws a curve through the points, so the series takes the same field settings as a line. It is a different class from `LineSeries`, so check the rendering in the page after you switch.

```ts
import * as am5xy from "@amcharts/amcharts5/xy";

const smooth = chart.series.push(
  am5xy.SmoothedXLineSeries.new(root, {
    xAxis,
    yAxis,
    categoryXField: "month",
    valueYField: "temperature",
  }),
);
smooth.data.setAll(rows);
```

## 65: How do you draw a candlestick chart?

Use `CandlestickSeries` on a date or category axis, with an open, high, low and close field for each row. The value fields are `openValueYField`, `highValueYField`, `lowValueYField` and `valueYField` for the close. It is in the XY module, and a `ColumnSeries` cannot show a range by itself.

```ts
const candles = chart.series.push(
  am5xy.CandlestickSeries.new(root, {
    xAxis: dateAxis,
    yAxis,
    valueXField: "date",
    openValueYField: "open",
    lowValueYField: "low",
    highValueYField: "high",
    valueYField: "close",
  }),
);
```

## 66: How do you add a second value axis on the other side?

Add a second `ValueAxis` to `chart.yAxes`, set `opposite: true` on its renderer so it sits on the right, and point the second series at it through `yAxis`. Each axis has its own range, so the two series can use different units. Keep the x axis shared between them.

```ts
const rightAxis = chart.yAxes.push(
  am5xy.ValueAxis.new(root, {
    renderer: am5xy.AxisRendererY.new(root, { opposite: true }),
  }),
);
const second = chart.series.push(
  am5xy.LineSeries.new(root, {
    xAxis,
    yAxis: rightAxis,
    categoryXField: "month",
    valueYField: "rate",
  }),
);
```

## 67: How do you zoom an axis from code?

Call `zoom()` on the axis, or `zoomToDates()` and `zoomToCategories()` for a date or category range. Pass a start and an end in the axis's own units, plus an optional duration in milliseconds as the third argument. The axis's `start` and `end` settings hold the current range between 0 and 1.

```ts
xAxis.zoom(0.25, 0.75); // share of the full range, 0 to 1
dateAxis.zoomToDates(new Date("2026-01-01"), new Date("2026-03-31"), 600);
```

## 68: How do you stop axis labels from overlapping?

Set `autoLabels: true` on the axis renderer, which spaces the labels by their own size and hides any that would be cut off or overlap. The `ResponsiveMax` theme turns this on for every renderer, so in most charts you do not need to set it yourself. Use `minGridDistance` to keep a minimum space between labels when you want a fixed rule.

```ts
const renderer = am5xy.AxisRendererX.new(root, {
  minGridDistance: 60,
  autoLabels: true,
});
```

## 69: How do you add a horizontal reference line?

Create an axis range on a value axis, with `makeDataItem` for the value, and style its `grid` and `label` through the range's template. The line runs across the whole plot at that value. Use `axis.createAxisRange()` with the data item, and set the line's `stroke` to make it stand out.

```ts
const range = yAxis.createAxisRange(yAxis.makeDataItem({ value: 50 }));
range
  .get("grid")
  ?.setAll({ stroke: am5.color(0xc62828), strokeWidth: 2, strokeOpacity: 1 });
range.get("label")?.setAll({ text: "Target", fill: am5.color(0xc62828) });
```

## 70: How do you make a donut chart?

Set `innerRadius` on the `PieChart` to a percent, such as `am5.percent(50)`, which cuts the center out. A pixel value also works, but a percent keeps the hole in proportion when the chart resizes. The `PieChart` and `PieSeries` classes are in the percent module.

```ts
import * as am5 from "@amcharts/amcharts5";
import * as am5percent from "@amcharts/amcharts5/percent";

const chart = root.container.children.push(
  am5percent.PieChart.new(root, {
    innerRadius: am5.percent(50),
  }),
);
```

## 71: How do you show labels and values on pie slices?

Pie labels are set through the series' `labels` template, and each slice's own shape through `slices.template`. Turn on `autoLabels` so labels wrap, shorten or hide on small slices, with the pie moved aside to make room. Use `{value}` and `{category}` in the label text.

```ts
series.labels.template.setAll({
  text: "{category}: {value}%",
  fontSize: 12,
});
series.slices.template.setAll({ stroke: am5.color(0xffffff), strokeWidth: 2 });
```

## 72: How do you make a funnel chart?

Use a `FunnelSeries` from the percent module, with a value field and a category field, and set `orientation: "vertical"`. The slices narrow by the value of each row, with the first row at the top. A `PyramidSeries` works the same way but stays in one piece, and both take the same settings.

```ts
import * as am5percent from "@amcharts/amcharts5/percent";

const funnel = chart.series.push(
  am5percent.FunnelSeries.new(root, {
    valueField: "value",
    categoryField: "stage",
    orientation: "vertical",
  }),
);
funnel.data.setAll([
  { stage: "Visits", value: 1000 },
  { stage: "Signups", value: 320 },
  { stage: "Paid", value: 90 },
]);
```

## 73: How do you build a treemap?

Use the hierarchy module, with `Treemap` as the series and a data tree where each row can have `children`. The series reads the children through `childDataField`, which defaults to `"children"`. Set `valueField` on the leaves, and the area of each rectangle follows the value.

```ts
import * as am5hierarchy from "@amcharts/amcharts5/hierarchy";

const series = root.container.children.push(
  am5hierarchy.Treemap.new(root, {
    valueField: "value",
    categoryField: "name",
    childDataField: "children",
  }),
);
series.data.setAll([
  {
    name: "Root",
    children: [
      { name: "Docs", value: 40 },
      { name: "Src", value: 60 },
    ],
  },
]);
```

## 74: How do you draw a Sankey diagram?

Use the `Sankey` class from `@amcharts/amcharts5/flow`. Each data row is a link, with a `source` and `target` id and a `value` that sets the link's thickness, and the nodes are created from the ids. The order of nodes within a column follows the data by default. Since 5.25.4 the `nodeSort` setting can be `"auto"` to reduce crossing links.

```ts
import * as am5flow from "@amcharts/amcharts5/flow";

const sankey = root.container.children.push(
  am5flow.Sankey.new(root, {
    sourceIdField: "source",
    targetIdField: "target",
    valueField: "value",
    paddingRight: 50,
  }),
);
sankey.data.setAll([
  { source: "Search", target: "Signup", value: 120 },
  { source: "Ads", target: "Signup", value: 45 },
]);
```

## 75: How do you choose a palette theme?

Add the palette theme after `Animated` and `ResponsiveMax` in `setThemes`. A palette changes the default colors of new series, and the `*Dark` variants also change the interface colors for dark pages. For colors that people with color-vision deficiency can tell apart, use `Colorblind`. Do not also add `Dark` on top of a `*Dark` palette.

```ts
import am5themes_Colorblind from "@amcharts/amcharts5/themes/Colorblind";

root.setThemes([
  am5themes_Animated.new(root),
  am5themes_ResponsiveMax.new(root),
  am5themes_Colorblind.new(root),
]);
```

## 76: How do you use the Adaptive or Monochrome theme?

`Adaptive` and `Monochrome` build their palette from a color you pass in, so they are factory functions rather than classes. Call them with the root and settings, such as `am5themes_Adaptive.new(root, { baseColor: ... })`. The palette is generated in a perceptually even color space, so the generated colors stay balanced. In a JSON config or `<am5-chart>`, the same theme is written as a name with settings.

```ts
import am5themes_Adaptive from "@amcharts/amcharts5/themes/Adaptive";

root.setThemes([
  am5themes_Animated.new(root),
  am5themes_ResponsiveMax.new(root),
  am5themes_Adaptive.new(root, { baseColor: am5.color(0x4150a0) }),
]);
```

## 77: How do you write a custom theme?

Make a class that extends `am5.Theme`, override its `setupDefaultRules()` method, and create rules with `this.rule(name)`. Each rule returns a template, and `setAll()` on it sets the look for every object of that class. Call `super.setupDefaultRules()` first so the rest of the library's defaults still apply.

```ts
import * as am5 from "@amcharts/amcharts5";

class MyTheme extends am5.Theme {
  setupDefaultRules() {
    super.setupDefaultRules();
    this.rule("ColumnSeries").setAll({ fill: am5.color(0x2e7d32) });
    this.rule("AxisLabel").setAll({ fontSize: 12 });
  }
}

root.setThemes([am5themes_Animated.new(root), MyTheme.new(root)]);
```

## 78: How do you load a chart from a JSON config?

Create the chart with `JsonParser`, which is in `@amcharts/amcharts5/plugins/json`, and call `parse()` with the config and a parent. The parse returns a promise for the objects it made. Themes are set in code, not in the config, so set the root's themes before parsing.

```ts
import * as am5 from "@amcharts/amcharts5";
import * as am5plugins_json from "@amcharts/amcharts5/plugins/json";
import * as am5xy from "@amcharts/amcharts5/xy";

const root = am5.Root.new("chartdiv");
root.setThemes([am5themes_Animated.new(root)]);

const parser = am5plugins_json.JsonParser.new(root);
parser.parse(config, { parent: root.container });
```

## 79: What is the am5-chart element?

`<am5-chart>` is an HTML element from `@amcharts/amcharts5/element` that builds a chart from a JSON config, with no root or chart code. You give it the config in a `config` attribute or property, or a URL in `src`, and set the themes with `themes`. It suits plain pages and tools that only take HTML. Its config is data, so the rules for JSON configs apply to it.

```html
<am5-chart
  themes="Animated ResponsiveMax"
  style="height: 400px"
  src="chart.json"
></am5-chart>
```

## 80: How do you save a chart as a JSON config?

Use `ChartSerializer` from the JSON plugin. Call `serializeAll()` on the chart object that sits in the root's container, not on the root itself. The result is a plain object that `JsonParser` can rebuild later.

```ts
import * as am5plugins_json from "@amcharts/amcharts5/plugins/json";

const serializer = am5plugins_json.ChartSerializer.new(root, {});
const config = serializer.serializeAll(root.container.children.getIndex(0));
```

## 81: What does ChartSerializer leave out?

It saves only the settings you set yourself, so theme defaults and library defaults are not written. Adapters are written as text, and the parser does not turn that text back into functions, so they are skipped on load. Settings that a responsive rule decides, such as a hidden legend, are not saved either. Add them in code after you parse.

## 82: How do you put formatted HTML into a label?

Set the `html` setting on an `am5.Label`, and the label renders the markup. Since amCharts 5.19 the HTML is sanitized, which removes `style` elements but keeps inline `style` attributes. Only pass HTML you wrote or have cleaned, and never a string from a user.

```ts
import * as am5 from "@amcharts/amcharts5";

const note = am5.Label.new(root, {
  html: "<b>Total</b>: 1,234 <i>visits</i>",
  fontSize: 14,
});
chart.children.push(note);
```

## 83: How do you hide the legend on small screens?

Add a rule to the `ResponsiveMax` theme instance with `addRule()`. The rule has a `relevant` test, such as a width bracket, and an `applying` and a `removing` function that run when the test starts and stops to match. Keep the instance so you can attach the rule before `setThemes`.

```ts
const responsive = am5themes_ResponsiveMax.new(root);
responsive.addRule({
  relevant: am5themes_ResponsiveMax.widthXS,
  applying: function () {
    legend.setAll({ visible: false });
  },
  removing: function () {
    legend.setAll({ visible: true });
  },
});
root.setThemes([am5themes_Animated.new(root), responsive]);
```

## 84: How do you download a chart as a PNG?

Create the `Exporting` plugin and call `download()` with the format name. The method returns a promise that resolves when the file is saved. Wait for the chart to be drawn before you export, because an export made during an animation can capture the start state.

```ts
import * as am5plugins_exporting from "@amcharts/amcharts5/plugins/exporting";

const exporting = am5plugins_exporting.Exporting.new(root, {
  filePrefix: "visits",
});
await exporting.download("png");
```

## 85: How do you export data to Excel or CSV?

Pass the rows as `dataSource` to `Exporting`, and the XLSX and CSV formats become available in the menu. amCharts writes the Excel file itself, so the export needs no extra package. You can also pass the SheetJS library through `xlsxLib` for features the built-in writer does not cover.

```ts
const exporting = am5plugins_exporting.Exporting.new(root, {
  menu: am5plugins_exporting.ExportingMenu.new(root, {}),
  dataSource: rows,
});
await exporting.download("xlsx");
```

## 86: How do you read CSV text into rows?

Use `am5.CSVParser.parse()`, which takes the CSV string and options and returns an array of rows. With `useColumnNames: true` the first line gives the field names. An empty string gives an empty array in that mode, but a single empty row in the default mode, so check for that before you call `data.setAll()`.

```ts
import * as am5 from "@amcharts/amcharts5";

const rows = am5.CSVParser.parse(csvText, { useColumnNames: true });
if (rows.length > 0) {
  series.data.processor = am5.DataProcessor.new(root, {
    numericFields: ["value"],
  });
  series.data.setAll(rows);
}
```

## 87: How do you set the time zone for dates?

Set `root.timezone` to an `am5.Timezone` made from an IANA name, such as `"America/New_York"`. Date axes, formatters and data grouping follow it. For UTC, set `root.utc = true`, which is faster than a time zone object.

```ts
import * as am5 from "@amcharts/amcharts5";

root.timezone = am5.Timezone.new("America/New_York");
// or for UTC
root.utc = true;
```

## 88: When do you use GaplessDateAxis?

Use `GaplessDateAxis` when your x values are dates with missing days, such as weekends in a market series, and you want the chart to skip them. It is a date axis that removes intervals with no data from its scale. The changelog notes that `CategoryAxis` is being deprecated in favor of this axis for date-based categories.

```ts
import * as am5xy from "@amcharts/amcharts5/xy";

const xAxis = chart.xAxes.push(
  am5xy.GaplessDateAxis.new(root, {
    baseInterval: { timeUnit: "day", count: 1 },
    renderer: am5xy.AxisRendererX.new(root, {}),
  }),
);
```

## 89: How do you color map polygons by a value?

Set `heatRules` on the `MapPolygonSeries`. Each rule names the target template, the data field to read, the minimum and maximum values, and the setting to change, such as `fill`. The polygons are then colored along a gradient from the minimum to the maximum.

```ts
import * as am5 from "@amcharts/amcharts5";
import * as am5map from "@amcharts/amcharts5/map";

import am5geodata_worldLow from "@amcharts/amcharts5-geodata/worldLow";

const polygons = chart.series.push(
  am5map.MapPolygonSeries.new(root, {
    geoJSON: am5geodata_worldLow,
    valueField: "value",
  }),
);
polygons.set("heatRules", [
  {
    target: polygons.mapPolygons.template,
    dataField: "value",
    min: am5.color(0xd9f0f3),
    max: am5.color(0x08306b),
    key: "fill",
  },
]);
```

## 90: How do you let users zoom a map?

Add a `ZoomControl` to the map chart with `chart.set("zoomControl", ...)`. It adds the zoom buttons to the map. The `ZoomControl` class comes from the map module, `@amcharts/amcharts5/map`.

```ts
import * as am5map from "@amcharts/amcharts5/map";

chart.set("zoomControl", am5map.ZoomControl.new(root, {}));
```

## 91: How do you set up a stock chart with a volume panel?

Make a `StockChart`, add a `StockPanel` for the prices, and a second panel for volume, each with its own axes. Then add a line series for the prices in one panel and a column series for volume in the other. Indicators go on the stock chart's `indicators` list, and each one takes the series it reads from.

```ts
import * as am5stock from "@amcharts/amcharts5/stock";
import * as am5xy from "@amcharts/amcharts5/xy";

const stockChart = root.container.children.push(
  am5stock.StockChart.new(root, {}),
);
const mainPanel = stockChart.panels.push(
  am5stock.StockPanel.new(root, { wheelY: "zoomX", panX: true }),
);
const dateAxis = mainPanel.xAxes.push(
  am5xy.DateAxis.new(root, {
    baseInterval: { timeUnit: "day", count: 1 },
    renderer: am5xy.AxisRendererX.new(root, {}),
  }),
);
```

## 92: How do you add a moving average to a stock chart?

Push a `MovingAverage` into the stock chart's `indicators`, and pass `stockSeries` for the series to average and `period` for the length. The `maType` setting picks the kind of average, such as `"simple"` or `"exponential"`. The older `type` name still works but is deprecated.

```ts
import * as am5stock from "@amcharts/amcharts5/stock";

stockChart.indicators.push(
  am5stock.MovingAverage.new(root, {
    stockChart,
    stockSeries: valueSeries,
    period: 20,
    maType: "exponential",
  }),
);
```

## 93: How do you make a horizontal bar chart?

Swap the axes: the category axis goes on the y side with `AxisRendererY`, and the value axis on the x side with `AxisRendererX`. The column series then uses `categoryYField` for the category and `valueXField` for the value. The same column series class draws the bars, so no new module is needed.

```ts
const yAxis = chart.yAxes.push(
  am5xy.CategoryAxis.new(root, {
    categoryField: "country",
    renderer: am5xy.AxisRendererY.new(root, {}),
  }),
);
const xAxis = chart.xAxes.push(
  am5xy.ValueAxis.new(root, {
    renderer: am5xy.AxisRendererX.new(root, {}),
  }),
);
const bars = chart.series.push(
  am5xy.ColumnSeries.new(root, {
    xAxis,
    yAxis,
    categoryYField: "country",
    valueXField: "visits",
  }),
);
```

## 94: How do you draw a scatter chart?

Use a `LineSeries` with its line hidden, and draw a circle bullet at each point. Set `strokeOpacity` to 0 on the series, add a bullet with `am5.Circle`, and set the x and y value fields. For large point counts, a scatter with many bullets is slow, so the performance advice in the library applies.

```ts
import * as am5 from "@amcharts/amcharts5";

const scatter = chart.series.push(
  am5xy.LineSeries.new(root, {
    xAxis,
    yAxis,
    valueXField: "x",
    valueYField: "y",
  }),
);
scatter.strokes.template.set("strokeOpacity", 0);
scatter.bullets.push(function (root) {
  return am5.Bullet.new(root, {
    sprite: am5.Circle.new(root, { radius: 4, fill: am5.color(0x297373) }),
  });
});
```

## 95: How do you draw a bubble chart?

Use a scatter series with bullets whose radius comes from a third value. The bullet function gets the data item, so it reads the value and sets the circle's radius from it. Scale the radius so the largest bubble stays inside the plot.

```ts
scatter.bullets.push(function (root, series, dataItem) {
  const size = dataItem.get("valueYWorking") as number;
  return am5.Bullet.new(root, {
    sprite: am5.Circle.new(root, {
      radius: Math.sqrt(size) * 2,
      fillOpacity: 0.6,
      fill: am5.color(0x297373),
    }),
  });
});
```

## 96: How do you draw a range area?

Set `openValueYField` on a `LineSeries` (or a smoothed line) to the field holding the lower value, and `valueYField` to the upper one. The area between the two is filled, which shows a band such as a min and max range. Set the fill opacity on the series' `fills` template.

```ts
const band = chart.series.push(
  am5xy.LineSeries.new(root, {
    xAxis,
    yAxis,
    categoryXField: "day",
    valueYField: "max",
    openValueYField: "min",
  }),
);
band.fills.template.setAll({ visible: true, fillOpacity: 0.3 });
```

## 97: How do you draw a word cloud?

Use the `wc` module and its `WordCloud` class, which takes rows with a text field and a value field. The layout is computed in one pass, and the size of each word follows its value. Set `categoryField` for the word text and `valueField` for the size.

```ts
import * as am5wc from "@amcharts/amcharts5/wc";

const cloud = root.container.children.push(
  am5wc.WordCloud.new(root, {
    categoryField: "word",
    valueField: "count",
    randomizeAngles: false,
  }),
);
cloud.data.setAll([
  { word: "chart", count: 42 },
  { word: "data", count: 30 },
]);
```

## 98: How do you draw a Venn diagram?

Use the `venn` module and its `Venn` series, with rows that list the sets and the overlap sizes. Each row gives a set name, its size and the names of the sets it overlaps. The diagram arranges the circles so the overlaps match the sizes you pass.

```ts
import * as am5venn from "@amcharts/amcharts5/venn";

const venn = root.container.children.push(
  am5venn.Venn.new(root, {
    categoryField: "name",
    valueField: "value",
    intersectionsField: "sets",
  }),
);
venn.data.setAll([
  { name: "Frontend", value: 40, sets: [] },
  { name: "Backend", value: 35, sets: [] },
]);
```

## 99: How do you draw a radar chart?

Use `RadarChart` from the radar module with a circular x axis and a radial y axis, then add a `RadarLineSeries` or `RadarColumnSeries`. The radar module builds on XY, so load the XY module first in a script-tag page. Radar charts are good for a few categories on a shared scale, and poor for many.

```ts
import * as am5radar from "@amcharts/amcharts5/radar";
import * as am5xy from "@amcharts/amcharts5/xy";

const chart = root.container.children.push(am5radar.RadarChart.new(root, {}));
const xAxis = chart.xAxes.push(
  am5xy.CategoryAxis.new(root, {
    categoryField: "skill",
    renderer: am5radar.AxisRendererCircular.new(root, {}),
  }),
);
```

## 100: How do you make a column link to a URL?

Set `urlField` on the series to the name of a data field that holds the URL. Clicking the column, bullet, slice or map polygon opens the link, with `linkTarget` set to `"_self"` by default. Hierarchy nodes, flow nodes and word cloud labels are not linked this way, so use a `click` handler there.

```ts
series.set("urlField", "url");
series.set("linkTarget", "_blank");
series.data.setAll([
  { category: "Docs", value: 12, url: "https://docs.amcharts.com/" },
]);
```

# Advanced Questions (101-150)

## 101: When should you choose the SVG renderer over canvas?

Canvas is the default and suits most charts. The SVG renderer draws the same chart as live SVG elements, which you can inspect in the browser's developer tools. It is chosen when the root is created, and it cannot be switched later. Only the `DST_OVER`, `SRC_ATOP` and `XOR` blend modes are canvas-only, and SVG draws them as normal with a console warning.

```ts
import * as am5 from "@amcharts/amcharts5";

const root = am5.Root.new("chartdiv", { renderer: am5.SVGRenderer });
```

## 102: What goes wrong if you never dispose a root?

A root keeps its listeners, animation frames and DOM nodes until it is disposed. In a single-page app, each mounted chart that is never disposed adds to memory and keeps working in the background. Creating a second root on the same element then fails with the "multiple Roots" error. Call `root.dispose()` when the element is removed.

```ts
// in a component's teardown
root.dispose();
```

## 103: How do you dispose every chart on the page at once?

`am5.disposeAllRootElements()` disposes every root that the library created. It is useful in tests and in full-page teardown, where you want no chart left running. For a single chart, dispose its own root instead, so the rest of the page keeps working.

```ts
import * as am5 from "@amcharts/amcharts5";

am5.disposeAllRootElements();
```

## 104: How do you know when a chart has finished drawing?

There is no "rendered" event. `datavalidated` fires after the data is processed, but drawing goes on after the first `frameended`. The docs measured about five times as many frames for 5,000 bullets, and about ten times for 50,000. A practical check waits until no frame has ended for two animation frames in a row.

```ts
function whenRendered(root: am5.Root, callback: () => void) {
  let frames = 0;
  let seen = 0;
  let quiet = 0;
  const listener = root.events.on("frameended", function () {
    frames++;
  });
  (function check() {
    requestAnimationFrame(function () {
      if (frames === seen) quiet++;
      else {
        quiet = 0;
        seen = frames;
      }
      if (quiet >= 2) {
        listener.dispose();
        callback();
      } else check();
    });
  })();
}
```

## 105: Why does an animated setting read back as 0 after appear?

`appear()` animates settings such as `opacity` from a start value, so reading them right after the call returns the start value, often 0. The chart is correct on screen, but code that saves that value bakes the wrong number in. Read animated settings after the animation ends, or read the value you set in code instead of the one on the sprite.

## 106: Why does a percent value have both percent and value?

`am5.percent()` stores a 0 to 100 number, which `.percent` returns, and the same number normalized to 0 to 1, which `.value` returns. `am5.percent(50).percent` is 50, and `.value` is 0.5. Settings take either form, but when you read a value back into your own code, pick the one your code expects.

## 107: Why does changing dataItem values not move anything on screen?

Series draw from their working values, such as `valueYWorking` on an XY series or `valueWorking` on a pie. Setting the plain `valueY` changes the data but not the shape until the working value follows. Use `series.data.setIndex()` for an animated change, or set the working key too for an instant change.

```ts
// XY series: set the working values too, for an instant change
xySeries.dataItems[0].setAll({
  valueX: 4,
  valueY: 7,
  valueXWorking: 4,
  valueYWorking: 7,
});
```

## 108: Why is dataItem.bullets undefined right after setAll?

Bullets are made when the series draws an item, so right after `data.setAll()` they do not exist yet. They appear in the second frame, and for items off screen on a zoomed date axis they appear only when those items come into view. Decide a bullet's look inside its factory function, from the data item, rather than looking it up afterwards.

## 109: How do you update a map shape many times per second?

A geometry cannot be animated, so a shape changed with `setIndex` switches only when `interpolationDuration` ends. A line or polygon that changes every frame keeps its first shape unless you set `interpolationDuration` to 0. The map reference covers setting the geometry on the element directly for live updates.

```ts
lineSeries.set("interpolationDuration", 0);
```

## 110: How do you keep a fast-updating chart responsive?

Cut down the work per frame. Set `root.fps` to 30 so the chart redraws about 20 times a second instead of 60, set `interpolationDuration` to 0 on series and axes that do not need to animate, and use `push` plus `removeIndex` for the live feed. The docs report that, for a point every 10 ms across three series, the animated feed kept up with 30 to 60 percent of points, and the non-animated one with 80 to 90 percent.

## 111: How do you turn off one animation and keep the rest?

Animations are set per element, so you do not have to remove the Animated theme. Set `interpolationDuration: 0` to stop value changes, zoom and rescale on one element, and `stateAnimationDuration: 0` to stop hover and show or hide transitions. Leaving the theme in place keeps the appear animation for everything else.

```ts
series.set("interpolationDuration", 0);
series.columns.template.set("stateAnimationDuration", 0);
```

## 112: What does sanitizeHTML do?

It is a root setting, `true` by default, which cleans HTML that is set dynamically on labels, tooltips and modals. Sanitizing removes `style` elements and keeps inline `style` attributes. Leave it on, since turning it off means every HTML string the chart shows must be trusted.

## 113: How do you show user input in a tooltip without an XSS risk?

Do not put raw user text into `html` or a tooltip's HTML, even with sanitization on. Escape the text first, or put it in a plain `labelText` that is not parsed as HTML. Never set `sanitizeHTML: false` on a root that shows data from users.

```ts
function escapeHTML(s: string): string {
  return s.replace(
    /[&<>"']/g,
    (c) =>
      ({
        "&": "&amp;",
        "<": "&lt;",
        ">": "&gt;",
        '"': "&quot;",
        "'": "&#39;",
      })[c] as string,
  );
}
```

## 114: Why should you treat a JSON config as data?

A config that comes from users or another site can run script if it is allowed to reach the chart's objects, so the library reads configs as data by default. Its `properties` configure only lists, templates and chart objects, and `trusted: true` is needed for anything else. Version 5.25.4 fixed a case where a config parsed without `trusted` could change objects shared by the whole page, which is a reason to keep the library current.

## 115: What do trusted, resources and onWarning do in JsonParser.parse?

`trusted: true` lifts the restrictions on a config, and you should set it only for a config you wrote yourself. `resources` gives the config the geodata and locales it names, since with npm they are not globals. `onWarning` receives warnings such as a reference that came out empty, instead of the console.

```ts
await parser.parse(config, {
  parent: root.container,
  resources: { am5geodata_worldLow },
  onWarning: (msg) => console.warn(msg),
});
```

## 116: Why do bullet factories need a specific signature for ChartSerializer?

The serializer captures a bullet by calling the factory with a sample data item, so write the factory as a `function` that takes `(root, series, dataItem)`. The docs list this as a common pitfall, and a factory written this way is the form that the serializer is designed for.

```ts
series.bullets.push(function (root, series, dataItem) {
  return am5.Bullet.new(root, {
    sprite: am5.Circle.new(root, { radius: 4 }),
  });
});
```

## 117: How do you make a chart accessible to screen readers?

Make the chart a focusable element with a label, and turn on the summary and data table. `focusable` puts it in the tab order, `ariaLabel` names it, `ariaSummary` describes each series, and `ariaDataTable` adds the data as a hidden table that screen readers can read row by row. These settings go on the chart object.

```ts
chart.setAll({
  focusable: true,
  ariaLabel: "Monthly sales by region, 2026",
  ariaSummary: true,
  ariaDataTable: true,
});
```

## 118: How do arrow keys move through data items?

Give the data items a shared `focusableGroup` and make each one `focusable`. Tab reaches the group once, and the up and down arrow keys move between items in it. Use `ariaLabel` with a template such as `"{name}: {value}"` so each item is announced with its values.

```ts
series.columns.template.setAll({
  focusable: true,
  focusableGroup: "sales",
  ariaLabel: "{categoryX}: {valueY}",
});
```

## 119: How does tabindexOrder change the focus order?

`tabindexOrder` sets where an element sits in the Tab sequence, and focus runs from low to high numbers. Since 5.25.4 the default theme gives legend items 1 and controls 2, and focusable data comes ahead of both. An element with no value counts as 0, so it comes first.

```ts
series.links.template.setAll({ focusable: true, tabindexOrder: 5 });
```

## 120: How does colorByDataItem work?

With `colorByDataItem: true` on a column series, each column takes its own color from the series' ColorSet, in turn, instead of one color for the whole series. It is off by default. Use it when each column is a separate category, such as one bar per product.

```ts
const bars = chart.series.push(
  am5xy.ColumnSeries.new(root, {
    xAxis,
    yAxis,
    categoryXField: "product",
    valueYField: "sales",
    colorByDataItem: true,
  }),
);
```

## 121: What does themeTags do?

`themeTags` attaches named tags to an object, and the theme's rules that match those tags apply to it. This is how a button gets a switch look, or a label a title style, without changing every button. Tags the library adds itself are kept out of a serialized config, so only tags you pass come back in a round trip.

```ts
import * as am5 from "@amcharts/amcharts5";

const toggle = am5.Button.new(root, {
  themeTags: ["switch"],
  label: am5.Label.new(root, { text: "Show trend" }),
});
```

## 122: What is the animations setting?

Every element has an `animations` setting, a list of declared animations that describe an animation as data. Each entry names a `key` to animate, a `from` and a `to` value, and a `duration`, with optional `delay`, `loops`, `yoyo` and `easing`. Because it is data, a chart saved with `ChartSerializer` keeps the animation.

```ts
series.set("animations", [
  { key: "opacity", from: 0, to: 1, duration: 800, easing: "out" },
]);
```

## 123: Which wins, a ResponsiveMax rule or a setting in code?

A setting you set in code wins over the theme. For example, `autoLabels: false` on one renderer turns off the label spacing that `ResponsiveMax` would otherwise switch on for it. Check each responsive behavior you care about by reading the setting after the theme is applied, and not just by resizing.

```ts
const xRenderer = am5xy.AxisRendererX.new(root, { autoLabels: false });
```

## 124: How does the Responsive theme differ from ResponsiveMax?

Both adapt a chart to its size. `Responsive` is size-based and mostly hides parts of a small chart, while `ResponsiveMax` keeps every part and hides parts only as a last step, after it has fitted labels, legends and scrollbars. `ResponsiveMax` is the version the library recommends on every chart, and it is the one that accepts `addRule()` in the same way.

## 125: How do you keep amCharts out of server rendering?

A root needs a real element in a browser, so creating one on the server fails. Load the library and make the root only after the page is mounted, with a dynamic import in an effect, and render the chart's container on the server with a fixed height so the layout does not jump. The framework packages do this for you: they load the library in the browser only.

```ts
useEffect(() => {
  let root: am5.Root | undefined;
  import("@amcharts/amcharts5").then((am5) => {
    root = am5.Root.new("chartdiv");
    // build the chart here
  });
  return () => root?.dispose();
}, []);
```

## 126: How do you bundle amCharts without making the page heavy?

Keep code splitting on in the bundler, so the lazy parts of the library load only when they are used. A single-file bundle that keeps the exporting plugin, the JSON plugin or the whole stock module inlines the exporting plugin's lazy code, which the library puts at about 1 MB gzipped more. A stock chart without the drawing or indicator controls does not pull it in. Import only the chart families you use.

```ts
// import only what the page draws
import * as am5 from "@amcharts/amcharts5";
import * as am5xy from "@amcharts/amcharts5/xy";
```

## 127: How do you test code that builds amCharts charts?

Test the setup logic rather than the pixels. Export the function that builds the chart and check the objects it returns, such as the series count or the data it set. Charts draw on canvas, and jsdom does not provide canvas drawing unless a canvas package is installed, so a test that renders the real chart needs one or a stub. The library ships a Jest example in its `examples/jest` folder to start from.

## 128: How do you translate a v4 dataFields setting to v5?

In v4 a field was assigned on `dataFields`, such as `series.dataFields.valueY = "val"`. In v5 the same mapping is a setting passed to `.new()`, `valueYField: "val"`, or set later with `set()`. Move each `dataFields` entry to the matching `...Field` setting, and check that the field name is the one your data uses.

```ts
// v4: series.dataFields.valueY = "val";
const series = chart.series.push(
  am5xy.ColumnSeries.new(root, {
    xAxis,
    yAxis,
    categoryXField: "country",
    valueYField: "val",
  }),
);
```

## 129: How do you port a v4 legend and dispose call to v5?

In v4 the legend was assigned to the chart, `chart.legend = new am4charts.Legend()`. In v5 you create an `am5.Legend`, push it into the chart's `children`, and set its `data`. The v4 `chart.dispose()` becomes `root.dispose()`, since the root is the object that owns the DOM element.

```ts
import * as am5 from "@amcharts/amcharts5";

const legend = chart.children.push(am5.Legend.new(root, {}));
legend.data.setAll(chart.series.values);
// later, in teardown:
root.dispose();
```

## 130: How do you find the v5 equivalent of a v4 class?

Start from the migration table in the library's AGENTS.md and the docs index, then check the names in the `.d.ts` typings of the package, since those are the exact API. Many v4 classes map to a v5 class with the same name in a different module, such as `am4charts.XYChart` to `am5xy.XYChart`. When a v4 feature has no obvious v5 class, search the reference docs for the feature's name, since the v5 version is often a setting or a template rather than a class.

## 131: How do you tell several line series apart without relying on color?

Set `strokeDasharrays` and `strokeWidths` on the `XYChart`. These are arrays, and the chart cycles through them as each line series is added, just as it cycles colors. An empty dash array keeps a series solid, and a dash pattern such as `[5, 5]` makes it dashed. This helps readers with color-vision differences.

```ts
chart.setAll({
  strokeDasharrays: [[], [6, 4], [2, 2]],
  strokeWidths: [2, 2, 3],
});
```

## 132: What is ChordDirected, and how does it differ from Chord?

Both are in the flow module and draw links between nodes around a circle. `ChordDirected` is the variant that shows the direction of each link, while `Chord` draws the links without a direction. Pick the one that matches what the reader needs to know about each flow, and check the reference for the exact settings of each class before you use it.

## 133: What does an arc diagram show?

An `ArcDiagram` places the nodes along a line and draws each link as an arc above or below it. It suits networks with an order that matters, such as a sequence of steps or a ranking, and it shows each link's endpoints clearly. It is in the flow module, as `ArcDiagram`, with its own link and node classes.

## 134: How do you keep Sankey nodes in a fixed order?

By default nodes keep the order of the data rows within each column. That order is stable from one render to the next, which is what most dashboards want. Set `nodeSort` to `"ascending"` or `"descending"` to sort by value, or to `"auto"` to move nodes so that fewer links cross, which changes the order when the data changes.

## 135: What does a force-directed hierarchy do differently?

`ForceDirected` is built on the linked hierarchy classes. Its node positions come from a physics simulation, so the layout moves while it settles and can differ between loads. Use it when the links matter more than the exact position, and a tree or treemap when the parent and child structure is the main point.

## 136: When do you use a tree or a pack instead of a treemap?

A `Tree` draws parent-child links in a branching layout, with `orientation` setting the direction, and it suits org charts and file trees. A `Pack` draws nested circles, with the size of each circle set by its value, which suits a few groups with sub-groups. A `Treemap` fills space with rectangles, which suits comparing part-to-whole sizes.

## 137: Which hierarchy settings are already defaults?

Several hierarchy settings equal the library default, and generated code that repeats them only adds noise. `childDataField` is `"children"`, `downDepth` is 1 and `initialDepth` is 5 on every hierarchy series. Sunburst, partition, treemap, voronoi treemap and pack are single branch by default. Set a value only when you change it from the default.

## 138: What does maxTooltipDistance do, and why is unset different from 0?

On an XY chart, a tooltip shows for every item in the category when `maxTooltipDistance` is unset, which is the default. Setting it to a distance limits the tooltip to items within that many pixels of the pointer. Setting it to 0 is not the same as leaving it unset, because 0 is a real limit of zero pixels and not a way to switch the limit off. The docs say to leave it unset unless you need the limit.

## 139: How do you highlight related elements on hover?

Apply the hover state to the other elements with `states.applyAnimate("hover")`, and `"default"` to remove it. Calling `sprite.hover()` also shows that sprite's tooltip, and when you call it on several sprites the shared tooltip moves to the last one. Applying the state keeps the tooltip on the element the user is pointing at.

```ts
function highlight(sprites: am5.Sprite[], on: boolean) {
  sprites.forEach(function (s) {
    s.states.applyAnimate(on ? "hover" : "default");
  });
}
```

## 140: How do you control word cloud placement?

`randomizeAngles: false` makes the layout cycle through the `angles` in order, so the cloud is the same on every load. `allowNesting: false` packs the words as boxes that do not overlap, which suits labels with opaque backgrounds. `angles` accepts any angle, such as `[0, -30, -45]`, and `svgPath` can arrange words in a shape, which the docs mark as experimental.

```ts
const cloud = root.container.children.push(
  am5wc.WordCloud.new(root, {
    categoryField: "word",
    valueField: "count",
    randomizeAngles: false,
    allowNesting: false,
    angles: [0, -30, -45],
  }),
);
```

## 141: How do you fill shapes with a pattern?

Use a pattern class such as `am5.StarPattern` or `am5.TrianglePattern` as a fill, with settings like `radius`, `gap` and `checkered`. The `rotateShapes` setting rotates each shape around its own center instead of the whole grid, which lets the pattern tile evenly and is faster. Pattern fills are also available in the `Patterns` theme.

```ts
series.columns.template.set(
  "fill",
  am5.StarPattern.new(root, {
    fill: am5.color(0x297373),
    radius: 4,
    gap: 4,
  }),
);
```

## 142: How do you save a chart as an SVG file from code?

Use the exporting plugin's `download("svg")` method to save the file, or `getSVG()` to get the markup as a string. Both work with either renderer, so a canvas chart can still be exported as SVG. Call them after the chart has finished drawing, or the file can show the start of an animation.

```ts
const exporting = am5plugins_exporting.Exporting.new(root, {
  filePrefix: "chart",
});
const markup = await exporting.getSVG();
await exporting.download("svg");
```

## 143: What goes wrong when React strict mode mounts a chart twice?

Strict mode mounts, unmounts and mounts a component again in development. A chart made in an effect that does not dispose its root on cleanup creates a second root on the same element, which throws the "multiple Roots" error. `useAmChart` does the disposal and the setup again for you, so use it, or dispose the root in the effect's cleanup function.

## 144: When should you use the AI Kit, and when should you not?

The AI Kit in `@amcharts/amcharts5/plugins/ai` is for products whose own AI assistant makes or changes charts for users. It checks the model's chart configs, applies changes with undo, and gives the tool definitions for the model providers it supports. It calls no AI service itself, so your server talks to the provider. It is not for a chart you write into your own code, which needs the normal API or a JSON config.

## 145: How do you show weekends in a Gantt chart?

Gantt charts skip weekends by default, because `excludeWeekends` is true. Set it to `false` on the Gantt series to draw them. The date axis and the bars then count weekend days like any other day, so the bar lengths change for tasks that cross a weekend.

```ts
import * as am5gantt from "@amcharts/amcharts5/gantt";

const gantt = root.container.children.push(
  am5gantt.Gantt.new(root, {
    excludeWeekends: false,
  }),
);
```

## 146: When is amCharts a better choice than the alternatives?

amCharts is a strong fit when one library has to cover maps, stock charts, Gantt charts and hierarchy or flow diagrams, since they share one API and one set of themes. Its responsive themes and accessibility settings save work on those charts. For a few simple charts, a smaller library may be enough, and the free license with its logo can be a poor fit for a closed product unless you buy a commercial license. Measure the bundle size and the data volume you need before you decide.

## 147: How do you verify an API before you use it?

Check the `.d.ts` typings in the installed package, since they match the version you installed and name every class and setting. Then check the docs index and the reference for the chart family, and the CHANGELOG for renames and deprecations, because the docs can lag the release. Do not use a name from memory: the library renamed settings such as `type` to `maType` in indicators, and kept the old name only as deprecated.

## 148: What does shipping amCharts in a commercial product require?

The free license requires the amCharts logo and its link on every chart, the LICENSE file kept with the code, and no selling or separate distribution of the library. It permits commercial use. A commercial license removes the logo and covers terms the free license does not, and it supersedes the bundled license. Check the LICENSE file and the commercial terms with the people who own the product before you ship.

## 149: How do you use amCharts in React?

Use the `useAmChart` hook from `@amcharts/amcharts5-react`. The hook takes a setup function that receives a root and returns the chart, plus a dependency list. It gives back a `ref` for the element, which needs a height, and it disposes the root on unmount and builds the chart again when a dependency changes.

```tsx
import * as am5 from "@amcharts/amcharts5";
import * as am5xy from "@amcharts/amcharts5/xy";
import { useAmChart } from "@amcharts/amcharts5-react";

export function VisitsChart({
  data,
}: {
  data: { country: string; visits: number }[];
}) {
  const { ref } = useAmChart(
    (root) => {
      const chart = root.container.children.push(am5xy.XYChart.new(root, {}));
      const xAxis = chart.xAxes.push(
        am5xy.CategoryAxis.new(root, {
          categoryField: "country",
          renderer: am5xy.AxisRendererX.new(root, {}),
        }),
      );
      const yAxis = chart.yAxes.push(
        am5xy.ValueAxis.new(root, {
          renderer: am5xy.AxisRendererY.new(root, {}),
        }),
      );
      const series = chart.series.push(
        am5xy.ColumnSeries.new(root, {
          xAxis,
          yAxis,
          categoryXField: "country",
          valueYField: "visits",
        }),
      );
      xAxis.data.setAll(data);
      series.data.setAll(data);
      return chart;
    },
    [data],
  );

  return <div ref={ref} style={{ height: 400 }} />;
}
```

## 150: How do you use amCharts in Angular?

Use the `amChart` directive from `@amcharts/amcharts5-angular` on a `div` with a height. Its input takes a setup function that receives a root and builds the chart, and `amChartDeps` lists the values that make the chart again when they change. The directive disposes the root when the element goes away, and it runs the chart outside the zone, so its animation frames do not trigger change detection.

```ts
import { Component, input } from "@angular/core";
import { AmChartDirective } from "@amcharts/amcharts5-angular";
import * as am5 from "@amcharts/amcharts5";
import * as am5xy from "@amcharts/amcharts5/xy";

@Component({
  selector: "app-visits-chart",
  imports: [AmChartDirective],
  template: `<div
    [amChart]="build"
    [amChartDeps]="[data()]"
    style="height: 400px"
  ></div>`,
})
export class VisitsChartComponent {
  data = input<{ country: string; visits: number }[]>([]);

  build = (root: am5.Root) => {
    const chart = root.container.children.push(am5xy.XYChart.new(root, {}));
    const xAxis = chart.xAxes.push(
      am5xy.CategoryAxis.new(root, {
        categoryField: "country",
        renderer: am5xy.AxisRendererX.new(root, {}),
      }),
    );
    const yAxis = chart.yAxes.push(
      am5xy.ValueAxis.new(root, {
        renderer: am5xy.AxisRendererY.new(root, {}),
      }),
    );
    const series = chart.series.push(
      am5xy.ColumnSeries.new(root, {
        xAxis,
        yAxis,
        categoryXField: "country",
        valueYField: "visits",
      }),
    );
    xAxis.data.setAll(this.data());
    series.data.setAll(this.data());
    return chart;
  };
}
```
