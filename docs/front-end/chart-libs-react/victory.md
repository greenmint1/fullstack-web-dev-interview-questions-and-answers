# Victory Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 questions and answers about Victory for React web: 50 easy, 50 moderate and 50 advanced. The answers target Victory 38.2.1 (the `victory` umbrella package, which needs React 18 or later), with a few questions on Victory Native 45.x. Code examples are TypeScript with React 19 function components.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Victory?](#1-what-is-victory)
- [2: How do you install Victory in a React web project?](#2-how-do-you-install-victory-in-a-react-web-project)
- [3: Which React version does Victory 38 need?](#3-which-react-version-does-victory-38-need)
- [4: What is the difference between the victory package and the victory-core package?](#4-what-is-the-difference-between-the-victory-package-and-the-victory-core-package)
- [5: What does a basic Victory chart look like?](#5-what-does-a-basic-victory-chart-look-like)
- [6: What does VictoryChart do?](#6-what-does-victorychart-do)
- [7: What default axes does VictoryChart draw?](#7-what-default-axes-does-victorychart-draw)
- [8: How do you add an x axis and a y axis?](#8-how-do-you-add-an-x-axis-and-a-y-axis)
- [9: What does the dependentAxis prop do?](#9-what-does-the-dependentaxis-prop-do)
- [10: What is VictoryLine used for?](#10-what-is-victoryline-used-for)
- [11: What is VictoryBar used for?](#11-what-is-victorybar-used-for)
- [12: What does the data prop expect?](#12-what-does-the-data-prop-expect)
- [13: What do the x and y props do on a series?](#13-what-do-the-x-and-y-props-do-on-a-series)
- [14: How do you set the size of a Victory chart?](#14-how-do-you-set-the-size-of-a-victory-chart)
- [15: What does the padding prop do?](#15-what-does-the-padding-prop-do)
- [16: What is the domain prop?](#16-what-is-the-domain-prop)
- [17: What does domainPadding do?](#17-what-does-domainpadding-do)
- [18: How do you render a pie chart?](#18-how-do-you-render-a-pie-chart)
- [19: What is VictoryScatter used for?](#19-what-is-victoryscatter-used-for)
- [20: What is VictoryArea used for?](#20-what-is-victoryarea-used-for)
- [21: What is the theme prop?](#21-what-is-the-theme-prop)
- [22: Which themes does Victory ship with?](#22-which-themes-does-victory-ship-with)
- [23: How do you change the color of a series?](#23-how-do-you-change-the-color-of-a-series)
- [24: What is the style prop structure?](#24-what-is-the-style-prop-structure)
- [25: How do you show data labels on a chart?](#25-how-do-you-show-data-labels-on-a-chart)
- [26: How do you change the tick labels on an axis?](#26-how-do-you-change-the-tick-labels-on-an-axis)
- [27: How do you pick which ticks an axis shows?](#27-how-do-you-pick-which-ticks-an-axis-shows)
- [28: How do you make a bar chart horizontal?](#28-how-do-you-make-a-bar-chart-horizontal)
- [29: What is VictoryStack for?](#29-what-is-victorystack-for)
- [30: What is VictoryGroup for?](#30-what-is-victorygroup-for)
- [31: What is VictoryLegend?](#31-what-is-victorylegend)
- [32: Why does my legend not match the series colors?](#32-why-does-my-legend-not-match-the-series-colors)
- [33: What is VictoryTooltip?](#33-what-is-victorytooltip)
- [34: How do you attach a tooltip to a bar?](#34-how-do-you-attach-a-tooltip-to-a-bar)
- [35: What is VictoryVoronoiContainer?](#35-what-is-victoryvoronoicontainer)
- [36: What is the containerComponent prop?](#36-what-is-the-containercomponent-prop)
- [37: What does the animate prop do?](#37-what-does-the-animate-prop-do)
- [38: How do you turn off animation for a chart?](#38-how-do-you-turn-off-animation-for-a-chart)
- [39: How do you use a categorical x axis?](#39-how-do-you-use-a-categorical-x-axis)
- [40: What is the scale prop?](#40-what-is-the-scale-prop)
- [41: How do you show a time series with dates on the x axis?](#41-how-do-you-show-a-time-series-with-dates-on-the-x-axis)
- [42: Why does a Victory chart render nothing?](#42-why-does-a-victory-chart-render-nothing)
- [43: How do you render a line with a different color for each series?](#43-how-do-you-render-a-line-with-a-different-color-for-each-series)
- [44: What is the key prop used for in Victory charts?](#44-what-is-the-key-prop-used-for-in-victory-charts)
- [45: How do you show a grid behind the chart?](#45-how-do-you-show-a-grid-behind-the-chart)
- [46: How do you hide the tick marks of an axis?](#46-how-do-you-hide-the-tick-marks-of-an-axis)
- [47: What is VictoryCandlestick?](#47-what-is-victorycandlestick)
- [48: What does VictoryBoxPlot show?](#48-what-does-victoryboxplot-show)
- [49: What is VictoryPolarAxis?](#49-what-is-victorypolaraxis)
- [50: Which package should I import from for a new project?](#50-which-package-should-i-import-from-for-a-new-project)

### Moderate Questions (51-100)

- [51: How do you combine a bar chart and a line chart in one chart?](#51-how-do-you-combine-a-bar-chart-and-a-line-chart-in-one-chart)
- [52: How do you build a dual-axis chart?](#52-how-do-you-build-a-dual-axis-chart)
- [53: What is the difference between setting a theme on VictoryChart and on a single component?](#53-what-is-the-difference-between-setting-a-theme-on-victorychart-and-on-a-single-component)
- [54: How do you write a custom theme?](#54-how-do-you-write-a-custom-theme)
- [55: What is the palette in a Victory theme?](#55-what-is-the-palette-in-a-victory-theme)
- [56: How do you use VictoryStack with VictoryBar?](#56-how-do-you-use-victorystack-with-victorybar)
- [57: How do you build a grouped bar chart?](#57-how-do-you-build-a-grouped-bar-chart)
- [58: How do you format numbers and dates on an axis with tickFormat?](#58-how-do-you-format-numbers-and-dates-on-an-axis-with-tickformat)
- [59: How do you set a fixed range for the y axis?](#59-how-do-you-set-a-fixed-range-for-the-y-axis)
- [60: What are minDomain and maxDomain for?](#60-what-are-mindomain-and-maxdomain-for)
- [61: How do you show a tooltip with the x and y values?](#61-how-do-you-show-a-tooltip-with-the-x-and-y-values)
- [62: How do you style the tooltip flyout?](#62-how-do-you-style-the-tooltip-flyout)
- [63: How do you make the tooltip follow the mouse?](#63-how-do-you-make-the-tooltip-follow-the-mouse)
- [64: How do you show a label for each point without a tooltip?](#64-how-do-you-show-a-label-for-each-point-without-a-tooltip)
- [65: What does VictoryCursorContainer do?](#65-what-does-victorycursorcontainer-do)
- [66: How do you let users select a range of points?](#66-how-do-you-let-users-select-a-range-of-points)
- [67: How do you combine two containers in one chart?](#67-how-do-you-combine-two-containers-in-one-chart)
- [68: How do you add zoom to a line chart?](#68-how-do-you-add-zoom-to-a-line-chart)
- [69: How do you build an overview and detail chart?](#69-how-do-you-build-an-overview-and-detail-chart)
- [70: How do you change a data point's color on hover?](#70-how-do-you-change-a-data-points-color-on-hover)
- [71: What does a mutation function receive and return?](#71-what-does-a-mutation-function-receive-and-return)
- [72: How do you run a callback when a point is clicked?](#72-how-do-you-run-a-callback-when-a-point-is-clicked)
- [73: What does VictorySharedEvents do?](#73-what-does-victorysharedevents-do)
- [74: How do you animate a chart when new data arrives?](#74-how-do-you-animate-a-chart-when-new-data-arrives)
- [75: How do you disable animation for tests and SSR?](#75-how-do-you-disable-animation-for-tests-and-ssr)
- [76: How do you draw a custom shape for each data point?](#76-how-do-you-draw-a-custom-shape-for-each-data-point)
- [77: How do you use a custom label component?](#77-how-do-you-use-a-custom-label-component)
- [78: How do you round the corners of bars?](#78-how-do-you-round-the-corners-of-bars)
- [79: How do you make a donut chart?](#79-how-do-you-make-a-donut-chart)
- [80: How do you put a total in the middle of a donut chart?](#80-how-do-you-put-a-total-in-the-middle-of-a-donut-chart)
- [81: How do you use VictoryHistogram?](#81-how-do-you-use-victoryhistogram)
- [82: How do you draw error bars?](#82-how-do-you-draw-error-bars)
- [83: How do you build a box plot?](#83-how-do-you-build-a-box-plot)
- [84: How do you show OHLC data with VictoryCandlestick?](#84-how-do-you-show-ohlc-data-with-victorycandlestick)
- [85: How do you size points by a value?](#85-how-do-you-size-points-by-a-value)
- [86: How do you make a chart fill its container?](#86-how-do-you-make-a-chart-fill-its-container)
- [87: What does preserveAspectRatio do on the container?](#87-what-does-preserveaspectratio-do-on-the-container)
- [88: How do you update a chart when data changes from the server?](#88-how-do-you-update-a-chart-when-data-changes-from-the-server)
- [89: How do you prevent unnecessary chart re-renders?](#89-how-do-you-prevent-unnecessary-chart-re-renders)
- [90: How do you show a loading state for a chart?](#90-how-do-you-show-a-loading-state-for-a-chart)
- [91: How do you add accessible text to a chart?](#91-how-do-you-add-accessible-text-to-a-chart)
- [92: How do you use a log scale?](#92-how-do-you-use-a-log-scale)
- [93: How do you change the curve of a line?](#93-how-do-you-change-the-curve-of-a-line)
- [94: How do you align a legend with the top of the chart?](#94-how-do-you-align-a-legend-with-the-top-of-the-chart)
- [95: How do you draw a reference line at a fixed value?](#95-how-do-you-draw-a-reference-line-at-a-fixed-value)
- [96: How do you style a chart with CSS variables?](#96-how-do-you-style-a-chart-with-css-variables)
- [97: How do you export a Victory chart as an image?](#97-how-do-you-export-a-victory-chart-as-an-image)
- [98: How do you test a Victory chart with Testing Library?](#98-how-do-you-test-a-victory-chart-with-testing-library)
- [99: What is the difference between a chart library unit test and a visual test?](#99-what-is-the-difference-between-a-chart-library-unit-test-and-a-visual-test)
- [100: How do you show a chart with a legend that toggles series?](#100-how-do-you-show-a-chart-with-a-legend-that-toggles-series)

### Advanced Questions (101-150)

- [101: How does Victory compute the layout of a chart?](#101-how-does-victory-compute-the-layout-of-a-chart)
- [102: How does a child component get its scale from VictoryChart?](#102-how-does-a-child-component-get-its-scale-from-victorychart)
- [103: Why does Victory re-render the whole chart on each prop change?](#103-why-does-victory-re-render-the-whole-chart-on-each-prop-change)
- [104: How does the animation system work?](#104-how-does-the-animation-system-work)
- [105: What are the performance limits of SVG in Victory?](#105-what-are-the-performance-limits-of-svg-in-victory)
- [106: What does the samples prop do?](#106-what-does-the-samples-prop-do)
- [107: How does downsampling work in the zoom container?](#107-how-does-downsampling-work-in-the-zoom-container)
- [108: How do you write a custom container component?](#108-how-do-you-write-a-custom-container-component)
- [109: Why should you memoize the events array?](#109-why-should-you-memoize-the-events-array)
- [110: What are the limits of createContainer?](#110-what-are-the-limits-of-createcontainer)
- [111: How do you link two charts with a brush?](#111-how-do-you-link-two-charts-with-a-brush)
- [112: How do you build a polar chart?](#112-how-do-you-build-a-polar-chart)
- [113: How do you render a radial or donut chart with a polar layout?](#113-how-do-you-render-a-radial-or-donut-chart-with-a-polar-layout)
- [114: How does Victory handle server-side rendering?](#114-how-does-victory-handle-server-side-rendering)
- [115: How do you avoid hydration mismatches with Victory?](#115-how-do-you-avoid-hydration-mismatches-with-victory)
- [116: How do you handle a security issue with tooltip labels?](#116-how-do-you-handle-a-security-issue-with-tooltip-labels)
- [117: What security risks do custom labelComponent and dataComponent elements introduce?](#117-what-security-risks-do-custom-labelcomponent-and-datacomponent-elements-introduce)
- [118: What is the license of Victory and its dependencies?](#118-what-is-the-license-of-victory-and-its-dependencies)
- [119: What changed in Victory 38 for upgrades?](#119-what-changed-in-victory-38-for-upgrades)
- [120: How do you migrate away from deep imports?](#120-how-do-you-migrate-away-from-deep-imports)
- [121: What is victory-vendor and why does it matter for bundles?](#121-what-is-victory-vendor-and-why-does-it-matter-for-bundles)
- [122: How do you reduce the bundle size of a Victory app?](#122-how-do-you-reduce-the-bundle-size-of-a-victory-app)
- [123: How do you type data for Victory in TypeScript?](#123-how-do-you-type-data-for-victory-in-typescript)
- [124: How do you test event mutations?](#124-how-do-you-test-event-mutations)
- [125: What is the difference between events and externalEventMutations?](#125-what-is-the-difference-between-events-and-externaleventmutations)
- [126: When should you choose Victory over another React chart library?](#126-when-should-you-choose-victory-over-another-react-chart-library)
- [127: When is Victory a bad fit?](#127-when-is-victory-a-bad-fit)
- [128: What is victory-canvas and is it production ready?](#128-what-is-victory-canvas-and-is-it-production-ready)
- [129: How do you export a chart to SVG?](#129-how-do-you-export-a-chart-to-svg)
- [130: How do you make a chart accessible for keyboard users?](#130-how-do-you-make-a-chart-accessible-for-keyboard-users)
- [131: How do you choose accessible colors for a Victory theme?](#131-how-do-you-choose-accessible-colors-for-a-victory-theme)
- [132: How do you make a chart work with a strict Content Security Policy?](#132-how-do-you-make-a-chart-work-with-a-strict-content-security-policy)
- [133: How do you use d3-scale objects with Victory?](#133-how-do-you-use-d3-scale-objects-with-victory)
- [134: How does the sortKey prop affect a stacked chart?](#134-how-does-the-sortkey-prop-affect-a-stacked-chart)
- [135: How do you debug a series that does not appear?](#135-how-do-you-debug-a-series-that-does-not-appear)
- [136: How do you render many charts on one dashboard without slow updates?](#136-how-do-you-render-many-charts-on-one-dashboard-without-slow-updates)
- [137: How do you handle time zones with time scales?](#137-how-do-you-handle-time-zones-with-time-scales)
- [138: How do you build a custom axis with Victory primitives?](#138-how-do-you-build-a-custom-axis-with-victory-primitives)
- [139: How do you pass a scale from one chart to another?](#139-how-do-you-pass-a-scale-from-one-chart-to-another)
- [140: How do you reuse a theme across many charts?](#140-how-do-you-reuse-a-theme-across-many-charts)
- [141: How do you handle a chart with missing values?](#141-how-do-you-handle-a-chart-with-missing-values)
- [142: How do you implement a reference band in a line chart?](#142-how-do-you-implement-a-reference-band-in-a-line-chart)
- [143: How do you decide between a container and a plain component for interaction?](#143-how-do-you-decide-between-a-container-and-a-plain-component-for-interaction)
- [144: How does Victory handle theme inheritance?](#144-how-does-victory-handle-theme-inheritance)
- [145: How do you test that a chart's accessible name is correct?](#145-how-do-you-test-that-a-charts-accessible-name-is-correct)
- [146: Scenario: a dashboard chart is slow after a filter change. What do you check?](#146-scenario-a-dashboard-chart-is-slow-after-a-filter-change-what-do-you-check)
- [147: Scenario: a financial team wants a candlestick chart with zoom and a summary below. How do you build it?](#147-scenario-a-financial-team-wants-a-candlestick-chart-with-zoom-and-a-summary-below-how-do-you-build-it)
- [148: Scenario: a product team wants a chart in React Native too. Can they reuse Victory code?](#148-scenario-a-product-team-wants-a-chart-in-react-native-too-can-they-reuse-victory-code)
- [149: What is Victory Native and what does it need?](#149-what-is-victory-native-and-what-does-it-need)
- [150: How do the APIs of Victory Native differ from the web package?](#150-how-do-the-apis-of-victory-native-differ-from-the-web-package)

---

# Easy Questions (1-50)

## 1: What is Victory?

Victory is a set of React components for building data visualizations on the web. It is built on SVG, and each chart is made of small components such as `VictoryLine`, `VictoryBar`, `VictoryAxis` and `VictoryChart`. Victory is written by Nearform and released under the MIT license.

## 2: How do you install Victory in a React web project?

Install the `victory` umbrella package. It re-exports every chart, axis, theme and container, so one import covers most needs.

```bash
npm install victory
```

```tsx
import { VictoryLine, VictoryChart, VictoryAxis, VictoryTheme } from "victory";
```

## 3: Which React version does Victory 38 need?

Victory 38 declares `react` as a peer dependency of `>=18`. Victory 38.0.0 dropped support for React 16 and 17, so projects on those versions have to stay on Victory 37.x until they upgrade React.

## 4: What is the difference between the victory package and the victory-core package?

`victory` is the umbrella package that you install and import from. `victory-core` holds shared code such as the theme definitions, prop types, helpers and base primitives like `VictoryLabel`, `Point` and `Line`. Most apps only import from `victory`, and they rarely import `victory-core` directly.

## 5: What does a basic Victory chart look like?

A chart is a `VictoryChart` that wraps one or more series components. Each series gets a `data` array, and the default accessors read `x` and `y` from each item.

```tsx
import { VictoryChart, VictoryLine } from "victory";

const data = [
  { x: 1, y: 2 },
  { x: 2, y: 3 },
  { x: 3, y: 5 },
];

export function SignupChart() {
  return (
    <VictoryChart>
      <VictoryLine data={data} />
    </VictoryChart>
  );
}
```

## 6: What does VictoryChart do?

`VictoryChart` is a container for other Victory components. It computes a shared x and y scale from the data of all its children, lays out the axes and padding, and passes the scales down. Without `VictoryChart`, a bare series component draws on its own scale.

## 7: What default axes does VictoryChart draw?

When you do not add an axis, `VictoryChart` draws no axis lines. You add them yourself with `VictoryAxis`, and each axis you add is an independent component. This is different from chart libraries where axes come by default from a single configuration object.

## 8: How do you add an x axis and a y axis?

Put one `VictoryAxis` for the x axis and another one with `dependentAxis` for the y axis inside the `VictoryChart`.

```tsx
import { VictoryAxis, VictoryChart, VictoryLine } from "victory";

<VictoryChart>
  <VictoryAxis />
  <VictoryAxis dependentAxis />
  <VictoryLine
    data={[
      { x: 1, y: 2 },
      { x: 2, y: 4 },
    ]}
  />
</VictoryChart>;
```

## 9: What does the dependentAxis prop do?

`dependentAxis` marks an axis as the one that shows the dependent value, which is the y axis for a standard vertical chart. Without it, `VictoryAxis` draws the horizontal x axis. When the chart is horizontal (`horizontal` on `VictoryChart`), the roles swap.

## 10: What is VictoryLine used for?

`VictoryLine` draws a connected line through the data points. It is the standard component for time series and trends. Use `interpolation` to change how the line bends between points, for example `"monotoneX"` for a smooth curve or `"step"` for a step line.

## 11: What is VictoryBar used for?

`VictoryBar` draws one rectangle per data point. Use it for comparing values across categories or for a histogram-style display. Set `barWidth` to control the width of each bar, and set `cornerRadius` to round the corners.

```tsx
<VictoryBar
  data={[
    { quarter: "Q1", revenue: 120 },
    { quarter: "Q2", revenue: 180 },
  ]}
  x="quarter"
  y="revenue"
  barWidth={24}
/>
```

## 12: What does the data prop expect?

`data` is an array of objects, or an array of plain values. Victory reads each point through the `x` and `y` accessors. A string accessor names a key, for example `x="quarter"`, and a function accessor receives each datum, for example `y={(d) => d.revenue * 1.2}`. Keep `data` referentially stable between renders so Victory does not recompute the layout for no reason.

## 13: What do the x and y props do on a series?

`x` and `y` tell the series which field of each datum holds the coordinate. The default values are `"x"` and `"y"`. You can give them a key name, a function, or leave them off when the data already uses those keys.

## 14: How do you set the size of a Victory chart?

Pass `width` and `height` in pixels to `VictoryChart`. Both values are numbers. If you want the chart to fill its parent, add `responsive` and let the container size itself. Without a height, the chart uses a default and may not fit your layout.

```tsx
<VictoryChart width={600} height={320}>
  <VictoryLine data={data} />
</VictoryChart>
```

## 15: What does the padding prop do?

`padding` sets the space around the plotting area, in pixels, so that axis labels and titles fit inside the chart. You can pass one number, or an object with `top`, `bottom`, `left` and `right` keys. If labels get clipped at the edges, increase the padding on the side that is cut off.

## 16: What is the domain prop?

`domain` sets the minimum and maximum values for an axis, so the scale does not depend on the data alone. It accepts a tuple such as `[0, 100]`, or an object with `x` and `y` keys. Setting a domain is the simplest way to keep two charts on the same scale.

```tsx
<VictoryChart domain={{ x: [0, 12], y: [0, 500] }}>
  <VictoryLine data={data} />
</VictoryChart>
```

## 17: What does domainPadding do?

`domainPadding` adds space between the first and last data points and the edges of the plot area. Without it, a bar at the edge can be cut in half. You can pass one number for both axes, or `{ x, y }` for each.

## 18: How do you render a pie chart?

Use `VictoryPie`. It reads `x` and `y` from each datum, computes the angle of each slice from the `y` values, and labels each slice with its `x` value by default.

```tsx
import { VictoryPie } from "victory";

<VictoryPie
  data={[
    { x: "Cats", y: 35 },
    { x: "Dogs", y: 40 },
    { x: "Birds", y: 25 },
  ]}
/>;
```

## 19: What is VictoryScatter used for?

`VictoryScatter` draws one symbol per data point and is used for correlation plots and bubble charts. Use `size` to change the symbol size, or `bubbleProperty` with `minBubbleSize` and `maxBubbleSize` to size points from a data field.

## 20: What is VictoryArea used for?

`VictoryArea` fills the region between the line and the x axis, or between two lines when you pass `y0`. Use it for totals over time or for ranges such as a min and max band. It takes the same `interpolation` option as `VictoryLine`.

## 21: What is the theme prop?

The `theme` prop sets the default colors, fonts, paddings and styles for a chart and all of its children. You pass a theme object, such as `VictoryTheme.material`, to `VictoryChart` or to a single component. Styles you set directly on a component override the theme.

## 22: Which themes does Victory ship with?

Victory exports the `VictoryTheme` object with three built-in themes: `VictoryTheme.grayscale`, `VictoryTheme.material` and `VictoryTheme.clean`. You can also write your own theme with the `VictoryThemeDefinition` type.

```tsx
import { VictoryChart, VictoryTheme } from "victory";

<VictoryChart theme={VictoryTheme.material}>{/* series */}</VictoryChart>;
```

## 23: How do you change the color of a series?

Set `style.data.stroke` for lines, `style.data.fill` for bars, areas and pie slices, and `style.data.fill` for scatter points. The `style` prop takes a nested object where `data` targets the marks and `labels` targets the text.

```tsx
<VictoryLine
  data={data}
  style={{ data: { stroke: "#2563eb", strokeWidth: 2 } }}
/>
```

## 24: What is the style prop structure?

`style` is an object keyed by element. Victory uses `data` for the series marks, `labels` for their text, `parent` for the wrapping group, and `axis`, `grid` or `ticks` for axis parts. Each key takes normal SVG style properties in camel case, such as `fill`, `stroke`, `strokeWidth` and `fontSize`.

## 25: How do you show data labels on a chart?

Set the `labels` prop on the series. It takes an array of strings, or a function that receives each datum and returns a string. Labels are drawn as SVG text, and you can style them with `style.labels`.

```tsx
<VictoryBar
  data={data}
  labels={({ datum }) => `$${datum.y}`}
  style={{ labels: { fontSize: 12 } }}
/>
```

## 26: How do you change the tick labels on an axis?

Use `tickFormat` on `VictoryAxis`. It takes a function that receives each tick value and its index, and it returns the string to show. Use it for currency, percentages or dates.

```tsx
<VictoryAxis
  dependentAxis
  tickFormat={(value: number) => `$${value.toLocaleString("en-US")}`}
/>
```

## 27: How do you pick which ticks an axis shows?

Pass an array to `tickValues` to choose the exact values, or pass a number to `tickCount` to ask for roughly that many ticks. `tickValues` is the better option when the labels must match specific data points, such as the months of a year.

```tsx
<VictoryAxis tickValues={["Jan", "Apr", "Jul", "Oct"]} />
```

## 28: How do you make a bar chart horizontal?

Set `horizontal` on `VictoryChart`, or on the bar component when it is used alone. The category values then go on the y axis, and the bar lengths run along the x axis.

```tsx
<VictoryChart horizontal domainPadding={{ x: 20 }}>
  <VictoryAxis />
  <VictoryAxis dependentAxis />
  <VictoryBar data={data} />
</VictoryChart>
```

## 29: What is VictoryStack for?

`VictoryStack` draws several series on top of each other, so each series starts where the previous one ends. Put the series inside `VictoryStack` and give each one a `data` array with the same x values. It is the standard component for stacked bar and stacked area charts.

## 30: What is VictoryGroup for?

`VictoryGroup` puts several series side by side for the same x value, which gives a grouped bar chart. Give the group an `offset` so the bars do not overlap. Victory also uses the group to share one set of props, such as `color` or `data`, across its children.

## 31: What is VictoryLegend?

`VictoryLegend` draws a key that explains what each series color means. Pass a `data` array where each entry has a `name` and a `symbol` with a `fill` or `type`. Set `orientation` to `"horizontal"` or `"vertical"` to choose the layout.

```tsx
import { VictoryLegend } from "victory";

<VictoryLegend
  orientation="horizontal"
  data={[
    { name: "Revenue", symbol: { fill: "#2563eb" } },
    { name: "Costs", symbol: { fill: "#dc2626" } },
  ]}
/>;
```

## 32: Why does my legend not match the series colors?

The legend draws its own symbols, so its colors come from the `data` array you pass in, not from the series. Keep the legend entries and the series `style` in sync by using one shared constant for the colors. Victory's `colorScale` prop on `VictoryLegend` can also supply default colors for entries that do not set a `fill`.

## 33: What is VictoryTooltip?

`VictoryTooltip` is a label component that opens a flyout when a data point is activated, such as on hover. You pass it as the `labelComponent` of a series and enable activation with the `active` state or with a container that triggers activation. Its text is SVG, so it stays inside the chart coordinates.

## 34: How do you attach a tooltip to a bar?

Give the series a `labelComponent` set to `VictoryTooltip`, and make the labels read from the datum. The container must activate points, and a common choice is `VictoryVoronoiContainer` as shown in the next question.

```tsx
import { VictoryBar, VictoryTooltip, VictoryChart } from "victory";

<VictoryChart>
  <VictoryBar
    data={data}
    labels={({ datum }) => `${datum.x}: ${datum.y}`}
    labelComponent={<VictoryTooltip />}
  />
</VictoryChart>;
```

## 35: What is VictoryVoronoiContainer?

`VictoryVoronoiContainer` is a container that splits the chart area into cells around each data point. The point whose cell the pointer is in becomes active, which makes hover and tooltip interactions reliable even between points. It is the most common container for tooltips.

## 36: What is the containerComponent prop?

`containerComponent` takes an element that wraps the chart and handles pointer events. Victory uses a plain `VictoryContainer` by default. You replace it with one of the interactive containers, such as `VictoryVoronoiContainer`, `VictoryZoomContainer` or `VictoryBrushContainer`.

```tsx
import { VictoryChart, VictoryVoronoiContainer } from "victory";

<VictoryChart containerComponent={<VictoryVoronoiContainer />}>
  {/* series */}
</VictoryChart>;
```

## 37: What does the animate prop do?

`animate` turns on transitions when a chart's data changes. Pass `true` for default timing, or an object with `duration`, `delay`, `easing` and `onEnd` keys. Animations also run on first render, so turn them off for charts that must appear at once.

## 38: How do you turn off animation for a chart?

Leave `animate` unset, or pass `animate={false}` on the chart. Animation is also a poor fit for server rendering and snapshot tests, because the first render shows the starting state of the transition.

## 39: How do you use a categorical x axis?

Pass `categories` to `VictoryChart` as an array of labels. Each data point is then placed at its category index, and the x axis shows the label for each category. Use this for labels that are not numbers or dates, such as product names.

```tsx
<VictoryChart categories={{ x: ["Mon", "Tue", "Wed"] }}>
  <VictoryBar
    data={[
      { x: "Mon", y: 4 },
      { x: "Tue", y: 9 },
      { x: "Wed", y: 6 },
    ]}
  />
</VictoryChart>
```

## 40: What is the scale prop?

`scale` sets the type of scale for each axis. Victory accepts names such as `"linear"`, `"time"`, `"log"` and `"sqrt"`, and it also accepts `d3-scale` objects. Use `{ x: "time", y: "linear" }` on a chart whose x values are dates.

## 41: How do you show a time series with dates on the x axis?

Give the x values as `Date` objects and set `scale={{ x: "time" }}` on `VictoryChart`. Victory then spaces the points by time and formats the default ticks as dates. Use `tickFormat` to control the date format.

```tsx
<VictoryChart scale={{ x: "time" }}>
  <VictoryAxis
    tickFormat={(d: Date) => d.toLocaleDateString("en-US", { month: "short" })}
  />
  <VictoryLine
    data={[
      { x: new Date(2026, 0, 1), y: 3 },
      { x: new Date(2026, 1, 1), y: 5 },
    ]}
  />
</VictoryChart>
```

## 42: Why does a Victory chart render nothing?

The most common causes are a missing `width` and `height` in a container with no size, data keys that do not match the `x` and `y` accessors, and an empty `data` array. Check the data first, then give the chart an explicit size. Victory does not show an error for a mismatch.

## 43: How do you render a line with a different color for each series?

Render one `VictoryLine` per series inside a single `VictoryChart`, and give each a `style.data.stroke`. Each series shares the chart's scales, so the lines line up on the same axes.

```tsx
<VictoryChart>
  <VictoryLine data={alpha} style={{ data: { stroke: "#2563eb" } }} />
  <VictoryLine data={beta} style={{ data: { stroke: "#16a34a" } }} />
</VictoryChart>
```

## 44: What is the key prop used for in Victory charts?

Victory charts are React elements, so a list of series rendered with `map` needs a `key` on each one, as in any React list. Use a stable id from the data, not the array index, so that React keeps the right animation state when the series order changes.

## 45: How do you show a grid behind the chart?

Style the `grid` part of the axis. Set `style.grid` on a `VictoryAxis` with a stroke, and set `style.axis` to hide the axis line if you only want the grid.

```tsx
<VictoryAxis
  dependentAxis
  style={{
    grid: { stroke: "#e5e7eb", strokeDasharray: "4 4" },
    axis: { stroke: "transparent" },
  }}
/>
```

## 46: How do you hide the tick marks of an axis?

Set `style.ticks` to a transparent stroke, or set `tickLabels` to hide the labels. `style.ticks` controls the small marks, and `style.tickLabels` controls the text.

## 47: What is VictoryCandlestick?

`VictoryCandlestick` draws open-high-low-close price bars used in financial charts. Each datum needs `open`, `high`, `low` and `close` fields, which map to the `open`, `high`, `low` and `close` accessors. It is a specialist component, and most other charts do not need it.

## 48: What does VictoryBoxPlot show?

`VictoryBoxPlot` draws the spread of a dataset as a box with whiskers, a median line and optional min and max markers. Each datum holds summary values, such as `min`, `max`, `median` and the quartiles, that you already computed. Victory does not compute the statistics for you.

## 49: What is VictoryPolarAxis?

`VictoryPolarAxis` draws the angular and radial axes of a polar chart. Polar charts use `VictoryChart` with the `polar` prop and an angular or radial layout. Use them for radar charts and compass-style data.

## 50: Which package should I import from for a new project?

Import from the `victory` package, because it bundles every chart and container with one dependency. Only switch to the individual packages, such as `victory-line` or `victory-bar`, if your bundler reports a problem or if you want to pin each one separately. Victory 38 publishes ESM and CommonJS builds with an `exports` map and only supports imports from each package root.

# Moderate Questions (51-100)

## 51: How do you combine a bar chart and a line chart in one chart?

Put a `VictoryBar` and a `VictoryLine` as siblings inside the same `VictoryChart`. Both series share the chart's scales, so the line sits on the same y values as the bars. Use a second `VictoryAxis` with `dependentAxis` and `orientation="right"` if the line needs its own scale.

```tsx
<VictoryChart domainPadding={{ x: 30 }}>
  <VictoryAxis />
  <VictoryAxis dependentAxis />
  <VictoryBar data={sales} x="month" y="units" />
  <VictoryLine data={sales} x="month" y="target" />
</VictoryChart>
```

## 52: How do you build a dual-axis chart?

Give the second series its own `VictoryChart` layer, or use a second `dependentAxis` with an `orientation` and `offsetX` that places it on the right side. The second series needs its own y domain, which you set with `domain` on a nested chart or with a transform on the data. Victory has no single built-in dual-axis mode, so keep the scales explicit so readers can compare the two correctly.

## 53: What is the difference between setting a theme on VictoryChart and on a single component?

A theme on `VictoryChart` applies to every child, and each child can override it. A theme on a single component affects only that component. Set the theme once at the top for a consistent look, and use a child-level `style` only for the exceptions.

## 54: How do you write a custom theme?

Build an object that matches `VictoryThemeDefinition` and pass it to `theme`. Start from `VictoryTheme.material` by spreading it, then override the parts you want, such as the palette colors and the axis styles.

```tsx
import { VictoryTheme, type VictoryThemeDefinition } from "victory";

export const brandTheme: VictoryThemeDefinition = {
  ...VictoryTheme.material,
  line: {
    ...VictoryTheme.material.line,
    style: {
      ...VictoryTheme.material.line?.style,
      data: {
        ...VictoryTheme.material.line?.style?.data,
        stroke: "#0f766e",
        strokeWidth: 2,
      },
    },
  },
};
```

## 55: What is the palette in a Victory theme?

The `palette` part of a theme holds the list of colors Victory picks from when a series has no explicit color. It is the part of a theme you change first to match a brand. Keep the palette colors distinct enough for each series, and test them for color blindness before you ship.

## 56: How do you use VictoryStack with VictoryBar?

Wrap the bars in `VictoryStack` and give each `VictoryBar` the same x values. Each bar stacks on the one before it, so the total height is the sum of the parts. Stacked bars are hard to compare below the bottom series, so keep the number of series small.

```tsx
<VictoryChart>
  <VictoryStack colorScale="qualitative">
    <VictoryBar data={online} x="month" y="units" />
    <VictoryBar data={stores} x="month" y="units" />
  </VictoryStack>
</VictoryChart>
```

## 57: How do you build a grouped bar chart?

Use `VictoryGroup` with `offset` so the bars for each x value sit side by side. The `offset` value is the distance in pixels between the bar centers. Give each series the same `x` values so that the groups line up.

## 58: How do you format numbers and dates on an axis with tickFormat?

`tickFormat` receives the tick value and returns a string, so use the built-in `Intl` APIs for locale-aware output. Do not build the string with manual concatenation, because it breaks for locales that place the currency symbol differently.

```tsx
const currency = new Intl.NumberFormat("en-US", {
  style: "currency",
  currency: "USD",
  maximumFractionDigits: 0,
});

<VictoryAxis dependentAxis tickFormat={(v: number) => currency.format(v)} />;
```

## 59: How do you set a fixed range for the y axis?

Set `domain` with a tuple, such as `domain={{ y: [0, 100] }}`. Fixed domains keep the scale steady when the data changes, which matters for dashboards that update often. Data outside the domain is clipped by default when a clip container is used.

## 60: What are minDomain and maxDomain for?

`minDomain` and `maxDomain` set a floor or a ceiling for each axis, and the scale grows to fit the data within those limits. They are useful when you want the y axis to start at zero but still grow for large values. Unlike `domain`, they do not force the scale to a fixed range.

## 61: How do you show a tooltip with the x and y values?

Use `VictoryTooltip` as the `labelComponent`, and build the text from the datum in the `labels` function. Use the `VictoryVoronoiContainer` so the nearest point is active on hover.

```tsx
<VictoryLine
  data={data}
  labels={({ datum }) => `${datum.x}, ${datum.y}`}
  labelComponent={<VictoryTooltip />}
/>
```

## 62: How do you style the tooltip flyout?

Set `flyoutStyle` on `VictoryTooltip` for the box colors and border, and set `flyoutPadding`, `flyoutWidth` and `flyoutHeight` for its size. For a complete custom box, pass a `flyoutComponent` element. Victory draws the flyout in SVG, so custom styles must be SVG attributes.

## 63: How do you make the tooltip follow the mouse?

Set `mouseFollowTooltips` on `VictoryVoronoiContainer`. The flyout then moves with the pointer instead of staying fixed above the point. Use it for dense charts where a fixed position hides neighboring points.

## 64: How do you show a label for each point without a tooltip?

Pass `labels` to `VictoryVoronoiContainer` with `labelComponent` set to a `VictoryLabel`. The container shows the label for the active point, and the series is not changed. This is useful when you want one hover label across several series.

## 65: What does VictoryCursorContainer do?

`VictoryCursorContainer` tracks the pointer and reports its position in data coordinates through the `onCursorChange` callback. Use it for a crosshair or a readout that follows the mouse along the x axis. It does not select points by itself, so combine it with your own state to show values.

```tsx
import { useState } from "react";
import { VictoryChart, VictoryCursorContainer, VictoryLine } from "victory";

export function Crosshair({ data }: { data: { x: number; y: number }[] }) {
  const [cursor, setCursor] = useState<number | null>(null);
  return (
    <>
      <p>{cursor === null ? "Hover the chart" : `x = ${cursor.toFixed(1)}`}</p>
      <VictoryChart
        containerComponent={
          <VictoryCursorContainer
            cursorDimension="x"
            onCursorChange={(value) =>
              setCursor(typeof value === "number" ? value : null)
            }
          />
        }
      >
        <VictoryLine data={data} />
      </VictoryChart>
    </>
  );
}
```

## 66: How do you let users select a range of points?

Use `VictorySelectionContainer` with the `onSelection` callback. It fires with the points that fall inside the dragged area, and `onSelectionCleared` fires when the selection is reset. Store the selected range in React state, and filter the data you show in a second chart.

## 67: How do you combine two containers in one chart?

Call `createContainer` with two container names, such as `"zoom"` and `"voronoi"`, and use the returned component as the `containerComponent`. This gives you the zoom behavior and the hover behavior in one chart.

```tsx
import { createContainer, VictoryChart, VictoryLine } from "victory";

const ZoomVoronoiContainer = createContainer("zoom", "voronoi");

<VictoryChart containerComponent={<ZoomVoronoiContainer />}>
  <VictoryLine data={data} />
</VictoryChart>;
```

## 68: How do you add zoom to a line chart?

Use `VictoryZoomContainer` as the `containerComponent`. Keep the zoom domain in React state, and update it in `onZoomDomainChange` so the chart and any linked chart stay in sync. Set `zoomDimension="x"` to zoom along one axis only.

```tsx
import { useState } from "react";
import {
  VictoryChart,
  VictoryLine,
  VictoryZoomContainer,
  type DomainTuple,
} from "victory";

export function ZoomableLine({ data }: { data: { x: number; y: number }[] }) {
  const [zoomDomain, setZoomDomain] = useState<{ x?: DomainTuple }>({});
  return (
    <VictoryChart
      containerComponent={
        <VictoryZoomContainer
          zoomDimension="x"
          zoomDomain={zoomDomain}
          onZoomDomainChange={(domain) => setZoomDomain({ x: domain.x })}
        />
      }
    >
      <VictoryLine data={data} />
    </VictoryChart>
  );
}
```

## 69: How do you build an overview and detail chart?

Use `VictoryBrushContainer` on a small overview chart and send the brushed domain to a second, larger chart that shows only that range. Keep the brushed domain in state shared by both charts. This pattern suits long time series where the full range is too dense to read.

## 70: How do you change a data point's color on hover?

Use the `events` prop on the series. Each event handler returns an array of mutations, and each mutation has a `target` and a `mutation` function that returns the new props for that element. Return `null` from the mutation on mouse out to restore the original style.

```tsx
<VictoryBar
  data={data}
  events={[
    {
      target: "data",
      eventHandlers: {
        onMouseOver: () => [
          { target: "data", mutation: () => ({ style: { fill: "#f97316" } }) },
        ],
        onMouseOut: () => [{ target: "data", mutation: () => null }],
      },
    },
  ]}
/>
```

## 71: What does a mutation function receive and return?

A mutation function receives the current props of the element, such as `style` and `datum`, and returns an object with the props to override. Victory merges the returned object into the element for that render. Return `null` to clear the mutation.

## 72: How do you run a callback when a point is clicked?

Add an `onClick` handler inside `eventHandlers` that returns a mutation with a `callback` key. The `callback` runs without changing the element, so it fits the case where you only want to react to the click. The `eventKey` restricts the handler to one data index.

```tsx
eventHandlers: {
  onClick: () => [
    {
      target: "data",
      eventKey: "all",
      callback: (_evt, props) => setSelected(props.datum),
    },
  ],
}
```

## 73: What does VictorySharedEvents do?

`VictorySharedEvents` wraps several series and lets one event on one of them change the others. Its own `events` prop takes entries with a `childName` for each target, so a hover on one series can mutate the matching points in another. Use it for linked highlighting between series in the same chart. For separate charts, share state in React and pass the state down as props.

## 74: How do you animate a chart when new data arrives?

Set `animate` on the chart or series with a `duration` value. When the `data` prop changes, Victory transitions each point from its old position to the new one. Keep the data array stable between renders so that unrelated updates do not restart the animation.

```tsx
<VictoryLine
  data={data}
  animate={{ duration: 500, onLoad: { duration: 300 } }}
/>
```

## 75: How do you disable animation for tests and SSR?

Set `animate={false}` on the chart, or pass `animate` only in the client code path. Server output and test snapshots should not depend on transition timing, so turn animation off in the test render and keep it on in the browser.

## 76: How do you draw a custom shape for each data point?

Pass a React element as `dataComponent`. Victory clones the element for each point and gives it the point's props, such as `x`, `y`, `datum` and `style`. Use this for custom markers, such as a star or a flagged point.

```tsx
import { Point, VictoryLine, VictoryScatter } from "victory";

function FlagPoint(props: {
  x?: number;
  y?: number;
  datum?: { flagged?: boolean };
}) {
  return <Point {...props} symbol={props.datum?.flagged ? "star" : "circle"} />;
}

<>
  <VictoryLine data={data} />
  <VictoryScatter data={data} dataComponent={<FlagPoint />} />
</>;
```

## 77: How do you use a custom label component?

Pass a React element as `labelComponent`. Victory clones it with the label text and position. Use `VictoryLabel` as the base and add your own props when you need a different font, a background or a link.

## 78: How do you round the corners of bars?

Set `cornerRadius` on `VictoryBar`. It accepts a number for all corners, or an object with `top`, `bottom`, `topLeft`, `topRight`, `bottomLeft` and `bottomRight` keys. Use the object form for stacked bars so that only the top segment is rounded.

## 79: How do you make a donut chart?

Set `innerRadius` on `VictoryPie` to a number of pixels. Victory draws a hole in the middle of the pie, and the slices fill the ring around it. Use `labelRadius` to move the labels closer to or further from the center.

```tsx
<VictoryPie data={data} innerRadius={80} labelRadius={110} />
```

## 80: How do you put a total in the middle of a donut chart?

Render a `VictoryLabel` or a plain SVG `text` element on top of the pie, centered on the chart. Position it with the same center values that the pie uses, and compute the total from the data before you render. Victory does not have a built-in center label prop.

## 81: How do you use VictoryHistogram?

`VictoryHistogram` takes raw values and bins them for you. Pass an array of objects whose `x` field holds the raw value, and set `bins` to a number or an array of bin edges. Use it for distribution plots when the data is not yet grouped into buckets.

## 82: How do you draw error bars?

Use `VictoryErrorBar` with the `errorX` or `errorY` prop. Each one takes a key name, a value, or a function that returns the error for a datum. Pair it with a `VictoryScatter` so that each point has a visible center.

## 83: How do you build a box plot?

Use `VictoryBoxPlot` and give each datum the summary values it needs, such as `min`, `max`, `median` and the quartiles. Victory draws the box from the quartiles and the whiskers from the min and max. Calculate the summary values yourself with a statistics helper before you render, because the component does not compute them.

## 84: How do you show OHLC data with VictoryCandlestick?

Give each datum `open`, `high`, `low` and `close` fields and render `VictoryCandlestick`. Set `candleColors` with `positive` and `negative` colors so that rising and falling candles look different. Pair it with `VictoryZoomContainer` for long price histories.

## 85: How do you size points by a value?

Set `bubbleProperty` on `VictoryScatter` to the datum key that holds the size, and set `minBubbleSize` and `maxBubbleSize` to the range in pixels. Victory scales each point between the two sizes, so the largest value gets the largest bubble.

## 86: How do you make a chart fill its container?

Set `responsive` on the container, which makes the SVG scale to the width of its parent. The chart then keeps its aspect ratio as the parent size changes. Give the parent a fixed height, because a responsive chart needs a box to fill.

```tsx
import { VictoryChart, VictoryContainer, VictoryLine } from "victory";

<div style={{ width: "100%", height: 320 }}>
  <VictoryChart containerComponent={<VictoryContainer responsive />}>
    <VictoryLine data={data} />
  </VictoryChart>
</div>;
```

## 87: What does preserveAspectRatio do on the container?

`preserveAspectRatio` is passed to the SVG element and controls how it scales inside its box. The default keeps the chart's shape and letterboxes it. Change it only when you have a specific layout need, because a non-default value can distort text and symbols.

## 88: How do you update a chart when data changes from the server?

Keep the data in state or in a query cache, and pass the new array to `data`. Victory redraws the chart and animates the change if `animate` is on. Avoid rebuilding the arrays on every render, because that makes each update look like new data.

## 89: How do you prevent unnecessary chart re-renders?

Wrap the chart in `React.memo` and memoize the data with `useMemo`. Victory re-computes scales and layout on each render of the chart, so stable props skip that work. Keep the event handlers and the `events` array stable too, with `useCallback` and `useMemo`.

```tsx
import { memo, useMemo } from "react";
import { VictoryChart, VictoryLine } from "victory";

type Row = { date: Date; value: number };
type Pt = { x: Date; y: number };

const points = useMemo<Pt[]>(
  () => rows.map((r) => ({ x: r.date, y: r.value })),
  [rows],
);
const MemoChart = memo(function MemoChart({ points }: { points: Pt[] }) {
  return (
    <VictoryChart>
      <VictoryLine data={points} />
    </VictoryChart>
  );
});
```

## 90: How do you show a loading state for a chart?

Render a placeholder in place of the chart while `data` is loading, rather than passing an empty array. An empty array draws a blank chart with axes, which looks like an error to users. Use the same `width` and `height` for the placeholder so that the layout does not jump.

## 91: How do you add accessible text to a chart?

Wrap the chart in `VictoryAccessibleGroup` and set `aria-label` and `desc`. The group adds an accessible name and a description to the chart's SVG. Also write a short text summary next to the chart, because screen reader users need the main finding in plain text.

```tsx
import { VictoryAccessibleGroup, VictoryChart, VictoryLine } from "victory";

<VictoryAccessibleGroup
  aria-label="Monthly signups"
  desc="Signups rose each month in 2026"
>
  <VictoryChart>
    <VictoryLine data={data} />
  </VictoryChart>
</VictoryAccessibleGroup>;
```

## 92: How do you use a log scale?

Set `scale={{ y: "log" }}` on `VictoryChart`. The log scale needs values greater than zero, because the logarithm of zero or a negative number is undefined. Filter or shift the data before you pass it in.

## 93: How do you change the curve of a line?

Set `interpolation` on `VictoryLine` or `VictoryArea`. Common values are `"linear"`, `"monotoneX"`, `"natural"`, `"step"` and `"stepAfter"`. Use `"monotoneX"` for smooth trends that must not overshoot between points, and `"step"` for values that change at fixed times.

## 94: How do you align a legend with the top of the chart?

Place `VictoryLegend` outside the `VictoryChart` in a flex layout, or set `x` and `y` on the legend so it sits inside the chart area. Outside placement is simpler, and it avoids overlapping the plot when the padding changes.

## 95: How do you draw a reference line at a fixed value?

Add a `VictoryLine` with two points that share the reference value, such as `[{ x: min, y: 100 }, { x: max, y: 100 }]`. Style it with a dashed stroke. Pass the min and max of the x domain so the line spans the whole plot.

## 96: How do you style a chart with CSS variables?

Pass CSS custom properties as strings in `style`, such as `stroke: "var(--chart-line)"`. This works when the element is rendered with inline styles. Set `disableInlineStyles` on the chart if you want all styling from a stylesheet instead, and then target the Victory classes with CSS.

## 97: How do you export a Victory chart as an image?

Get the rendered `<svg>` through a ref on the container, serialize it with `XMLSerializer`, and draw it onto a canvas before saving the PNG. The `containerRef` prop gives you the container node. Set explicit `width` and `height` on the chart, so the exported image has a known size.

## 98: How do you test a Victory chart with Testing Library?

Render the chart in jsdom and query the SVG elements or the accessible name from `VictoryAccessibleGroup`. Turn off animation for the test, and mock `ResizeObserver` if the chart uses `responsive`, because jsdom does not implement it. Test the data and labels rather than exact pixel positions.

## 99: What is the difference between a chart library unit test and a visual test?

A unit test checks that the component receives the right props and renders the expected labels or accessible names. A visual test compares a screenshot of the rendered chart. Victory charts depend on font metrics and layout, so visual tests need a fixed font and a fixed size to avoid noise.

## 100: How do you show a chart with a legend that toggles series?

Keep a set of hidden series names in React state. Filter the `data` passed to each `VictoryLine` by that state, and let the `VictoryLegend` `events` toggle the names when clicked. The legend stays in sync because its entries come from the same list.

# Advanced Questions (101-150)

## 101: How does Victory compute the layout of a chart?

`VictoryChart` reads the data and domain props of every child, builds a shared scale for each axis, and then computes the padding and the plot area from the axis labels. Each child is then rendered with those scales. Because the layout depends on all children, a change to one series can move the axes for every series.

## 102: How does a child component get its scale from VictoryChart?

`VictoryChart` clones each child and passes it the computed `scale` and `domain` props, along with the padding and the origin. A child that is rendered on its own computes its own scale from its own data. This is why a bar in a chart and the same bar on its own can sit at different positions.

## 103: Why does Victory re-render the whole chart on each prop change?

Victory is a class-based and props-driven tree. It recomputes scales and the child layout whenever a parent passes new props, and it has no separate retained scene graph. Stable props and memoized parents are the main tools to avoid unnecessary work.

## 104: How does the animation system work?

Victory uses a transition layer (`VictoryTransition`) that interpolates the numeric props of each element, such as `x`, `y` and `height`, between the old and the new values over a timer. It keeps a state per element to know where each one started. Each animated element adds work per frame, so large data sets with animation cost more than the same chart without it.

## 105: What are the performance limits of SVG in Victory?

SVG keeps a DOM node for each element, so the number of points is the main limit. Charts slow down as the element count grows, and hover and animation cost more with each element. Reduce or aggregate the points before they reach the chart, and measure the render in your own app. Consider a canvas-based library for very large data sets.

## 106: What does the samples prop do?

`samples` sets how many points Victory generates when it draws a function, such as a curve built from a formula. It has no effect on your real data. Raising it makes curves smoother at the cost of more SVG elements.

## 107: How does downsampling work in the zoom container?

`VictoryZoomContainer` accepts a `downsample` prop. When the view is zoomed out, it reduces the number of points drawn so that the chart stays responsive, and it draws the full data when you zoom in. Check the output carefully, because downsampling can hide spikes that matter for the data.

## 108: How do you write a custom container component?

A container is a component that renders the chart's SVG and handles the pointer events for its children. Victory's `VictoryContainer` is the base that the built-in containers extend. For most needs, prefer `createContainer` or one of the built-in containers, because a custom container has to handle event setup and cleanup itself.

## 109: Why should you memoize the events array?

An inline `events` array creates new handler objects on every render, so Victory has to set them up again each time the parent renders. Define the `events` array at module scope or in `useMemo`, and keep the callbacks stable with `useCallback`.

## 110: What are the limits of createContainer?

`createContainer` combines two built-in container types, such as `"zoom"` and `"voronoi"`, in one component. Only the combinations the library provides work correctly, and the merged props come from both. Conflicting props, such as two `onZoomDomainChange` handlers, need to be resolved in your own code.

## 111: How do you link two charts with a brush?

Put a `VictoryBrushContainer` on an overview chart and store the brushed domain in React state. Pass the same state to a `VictoryZoomContainer` or to the `domain` of a detail chart, so the detail chart shows the brushed range. Use `onBrushDomainChangeEnd` to trigger slow work, because `onBrushDomainChange` fires on every pointer move.

## 112: How do you build a polar chart?

Set `polar` on `VictoryChart` and pass a `VictoryPolarAxis` for the angular and radial axes. The data's x values map to angles and the y values map to radius. Polar charts need extra care with labels, because text positions depend on the angle.

## 113: How do you render a radial or donut chart with a polar layout?

Use `VictoryPie` with `innerRadius` for a donut, or `VictoryChart` with `polar` and `VictoryBar` for a radial bar. Set `startAngle` and `endAngle` on `VictoryPie` to draw a partial circle, such as a gauge. Keep the labels short, because the space around each arc is limited.

## 114: How does Victory handle server-side rendering?

Static Victory charts render to SVG markup on the server, so you can render them in a Node.js server. The interactive containers, such as zoom and brush, depend on pointer events and the DOM, so they must run on the client. In a Next.js App Router project, mark the component with `"use client"`.

```tsx
"use client";

import { VictoryChart, VictoryLine } from "victory";

export default function Trend({ data }: { data: { x: number; y: number }[] }) {
  return (
    <VictoryChart>
      <VictoryLine data={data} />
    </VictoryChart>
  );
}
```

## 115: How do you avoid hydration mismatches with Victory?

The server and the client must render the same markup, so compute the width and height from the same values on both sides. Responsive charts depend on the parent width, which the server does not know, so the first server render differs from the first client render. Render a fixed-size chart in the server output, or render the responsive chart only after mount.

## 116: How do you handle a security issue with tooltip labels?

Victory renders labels as SVG text, and React escapes strings in text nodes. The risk comes from the data you put into `labels` or `desc` when the strings come from users. Do not use `dangerouslySetInnerHTML` in a custom label, and never pass raw SVG markup from user input, because SVG can carry scripts and event attributes.

## 117: What security risks do custom labelComponent and dataComponent elements introduce?

A custom component runs your code for every point, and it receives the datum from your data set. Treat the datum as untrusted input when it comes from users. Avoid building `href` or `style` values from raw strings, and validate URLs and colors before you put them in the props.

## 118: What is the license of Victory and its dependencies?

Victory is released under the MIT license, and the `victory` package and its sub-packages declare MIT. Victory bundles a set of third-party code through `victory-vendor`, which declares MIT, ISC and BSD-3-Clause terms. Keep the license notices when you redistribute, and check the dependency list when your company has a policy on licenses.

## 119: What changed in Victory 38 for upgrades?

Victory 38.0.0 requires React 18 or later, so React 16 and 17 projects must stay on Victory 37.x. It also removed the UMD bundles, so browser use needs an ES module import map or a bundler. It only allows imports from each package root, which means deep imports into `lib/`, `es/` or `src/` no longer resolve.

## 120: How do you migrate away from deep imports?

Find each deep import in the code and change it to the package root. For example, replace an import from `victory-core/lib/...` with `import { Helpers } from "victory-core"`. If a symbol is not exported from the root, check the `index.d.cts` file of the package, because it lists what the package exposes.

## 121: What is victory-vendor and why does it matter for bundles?

`victory-vendor` holds the third-party code that Victory needs, so Victory can ship it as one dependency. It matters for bundle size and for the tree-shaking your bundler can do. Measure the real bundle with your own build before you trade one chart library for another, because size depends on which components you import.

## 122: How do you reduce the bundle size of a Victory app?

Import only the components you use from `victory`, and check the output with a bundle analyzer. Victory charts are built from many small pieces, so an app that uses only `VictoryLine` and `VictoryAxis` loads less than one that imports every chart. Do not guess the savings, and measure the build with your own tooling.

## 123: How do you type data for Victory in TypeScript?

Define a type for each row and pass arrays of that type to `data`. Victory components are not generic, so type the function accessors yourself, such as `y={(d: Sale) => d.units}`. Victory exports types such as `Datum` and `DomainTuple` for the events and domain props.

```tsx
type Sale = { month: Date; units: number };

const sales: Sale[] = [{ month: new Date(2026, 0, 1), units: 12 }];

<VictoryLine data={sales} x="month" y={(d: Sale) => d.units} />;
```

## 124: How do you test event mutations?

Render the chart in a test, fire a `mouseover` on a data element, and assert the change in the style or the callback. Test the mutation function directly as a pure function when it is complex, because the rendered result depends on Victory's internals. Do not assert exact pixel positions.

## 125: What is the difference between events and externalEventMutations?

`events` attaches handlers to the elements of one component, and the handlers return mutations that change that component's props. `externalEventMutations` is a prop on a chart that applies mutations from the outside, for example from a parent that wants to highlight a point after a click in another part of the page. Use `events` for direct interaction and `externalEventMutations` for coordinated updates.

## 126: When should you choose Victory over another React chart library?

Choose Victory when you want small composable React components with a clear model for axes, series and containers, and you are happy with SVG. Victory is a good fit for dashboards with moderate data and custom interactions. Choose a canvas library or ECharts for very large data sets, and a library with a richer set of built-in chart types when you need many chart kinds out of the box.

## 127: When is Victory a bad fit?

Victory is a poor fit for very large data sets, for charts with thousands of points that update every frame, and for teams that want a configuration object with all the features built in. Its SVG model and per-element components also make complex animations harder to tune. In those cases, evaluate a canvas-based library or a lower-level library such as D3.

## 128: What is victory-canvas and is it production ready?

`victory-canvas` is an experimental package. It provides `CanvasGroup`, `CanvasCurve`, `CanvasBar` and `CanvasPoint`, which you pass as `groupComponent` and `dataComponent` to draw line, bar and scatter series on a canvas. Its own README calls it experimental, so test it thoroughly before you rely on it in production.

## 129: How do you export a chart to SVG?

Get the SVG node from a ref, clone it, and serialize it with `XMLSerializer`. Victory writes plain SVG with inline styles, so the serialized output opens in an image editor. Remove any interactive handlers from the clone before you save the file.

## 130: How do you make a chart accessible for keyboard users?

Victory charts respond to pointer events, so they do not provide keyboard interaction on their own. Add a visible data table as an alternative, and give the group an accessible name with `VictoryAccessibleGroup`. For interaction, add your own keyboard handlers that move a selected index and update a text readout.

## 131: How do you choose accessible colors for a Victory theme?

Pick palette colors with enough contrast against the background, and use a color-blind safe set for categorical series. Add a second cue, such as a dash pattern or a symbol shape, so the series do not rely on color alone. Test the theme with a contrast checker.

## 132: How do you make a chart work with a strict Content Security Policy?

Victory sets inline `style` attributes on SVG elements by default. A strict CSP can block them, so set `disableInlineStyles` on the chart and move the styling into your own stylesheet, targeting the markup Victory renders. Check the CSP reports after the change, because some styles may still come through props.

## 133: How do you use d3-scale objects with Victory?

Pass a `d3-scale` object, such as `scaleLog()`, to the `scale` prop instead of a string name. Set the domain on the chart as well, so the scale and the data agree. Use this when you need a scale type that Victory does not name by string.

## 134: How does the sortKey prop affect a stacked chart?

`sortKey` sets the order in which Victory stacks or groups series, so a value of the key decides the position of each segment. Set it when the default order hides the most important series at the bottom. Check the stacked order after each data update, because the sort happens on each render.

## 135: How do you debug a series that does not appear?

Check the `x` and `y` accessors against the data keys first, then the domain. A domain that excludes the data is a common cause, because the values fall outside the scale. Compare the data's min and max with the `domain` prop, or remove a fixed domain to see whether the data then appears.

## 136: How do you render many charts on one dashboard without slow updates?

Memoize each chart with `React.memo`, give each chart only the props it needs, and avoid one shared state object that changes on every filter. Move the filtering into the data layer, so that a chart only receives its own subset. Measure with the React Profiler before you rewrite anything.

## 137: How do you handle time zones with time scales?

`Date` values are stored as an instant, and the default tick formatting uses the local time zone of the browser. Format ticks with an explicit `timeZone` in `Intl.DateTimeFormat` when the data must show a fixed zone, such as a financial close time. Keep the server and the client in the same zone for consistent output.

## 138: How do you build a custom axis with Victory primitives?

Use `VictoryLabel` for the text and draw the lines with `Line` from `victory-core`, then position them from the scale your chart passes in. This is a lower-level approach, so use it only when `VictoryAxis` cannot express the design. Keep the code in one component, so that the scale logic stays in one place.

## 139: How do you pass a scale from one chart to another?

Read the `scale` from a chart's children through a ref or a shared computation, and pass the same scale or domain to the other chart. Sharing the domain in React state is simpler and more predictable than sharing the scale objects. Use shared domains for charts that must line up on the same x values.

## 140: How do you reuse a theme across many charts?

Export the theme object from a shared module and pass it to every `VictoryChart` through a wrapper component. Put the brand colors in the palette and the text sizes in the axis styles. A wrapper component keeps the theme choice in one place and makes an update touch one file.

## 141: How do you handle a chart with missing values?

Victory draws what it is given, so a missing value must be left out of the data or drawn as a gap. Filter out the entries with no value before you render a line, and add a marker where a gap should be shown. Do not pass `NaN` to the scale, because the path can break in an unclear way.

## 142: How do you implement a reference band in a line chart?

Use `VictoryArea` with `y0` and `y` set to the band edges, and draw the line on top with `VictoryLine`. Give the area a low opacity fill so the line stays readable. The band must share the same x values as the line so that the two line up.

## 143: How do you decide between a container and a plain component for interaction?

Use a container when the interaction spans the whole chart, such as zoom, brush or a crosshair. Use an event on a single element when the interaction is about one point or one bar. Mixing the two on one chart is fine, but test the combination, because a container's handlers can change what the children receive.

## 144: How does Victory handle theme inheritance?

A theme is an object with keys for each component type, and Victory merges the child's props over the theme values. The `theme` on the parent applies to the children that do not set their own theme, and a child's `style` wins over the theme. Keep the theme in one object and use explicit styles only for the exceptions.

## 145: How do you test that a chart's accessible name is correct?

Render the chart and query it with `getByRole` on the element that has the `aria-label`, or search for the text in `desc`. Check the group role that Victory assigns, and test with a screen reader at least once before release, because automated checks cannot judge whether the summary is useful.

## 146: Scenario: a dashboard chart is slow after a filter change. What do you check?

Start with the number of points, because each point is an SVG node. Then check whether the `data` array is rebuilt on each render, whether the `events` array is inline, and whether the chart animates a large change. Measure the render with the React Profiler, and reduce the data or the animation before you change the chart library.

## 147: Scenario: a financial team wants a candlestick chart with zoom and a summary below. How do you build it?

Use `VictoryCandlestick` inside a `VictoryZoomContainer`, and keep the zoom domain in React state. Compute the summary, such as the high and low for the visible range, from the same state so that the text and the chart match. Format the axes with the locale and time zone of the users.

## 148: Scenario: a product team wants a chart in React Native too. Can they reuse Victory code?

Victory for the web and Victory Native are separate packages, so the components are not drop-in replacements. Victory Native has its own container components and is built on React Native Skia, so keep the data and theme logic in shared modules and rewrite the rendering layer. The next two questions cover the details.

## 149: What is Victory Native and what does it need?

Victory Native is the React Native version of Victory, published as `victory-native`. The 45.x release declares peer dependencies on React 19, `react-native` 0.86 or later, `react-native-skia`, `react-native-reanimated` 4.5 or later, `react-native-worklets`, and `react-native-gesture-handler`. Check these versions before you install, because Victory Native does not work with the older React Native and Reanimated versions.

## 150: How do the APIs of Victory Native differ from the web package?

The core ideas carry over, such as data props, axes, themes and style objects, but the rendering is Skia, not SVG, and the containers are React Native components with gesture handlers. Web-only props, such as `containerRef` and `disableInlineStyles`, and DOM event handlers do not carry over, so check each prop against the Victory Native docs. Test the chart on a real device, because gesture and frame timing behave differently from a browser.
