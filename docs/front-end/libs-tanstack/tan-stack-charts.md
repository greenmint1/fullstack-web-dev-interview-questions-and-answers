# TanStack Charts Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 questions: 40 easy, 40 moderate and 40 advanced. The answers target TanStack Charts 1.x, the stable 1.0 API. The latest published release on npm is 1.5.0. The project is small and still moves quickly, so check the docs at https://tanstack.com/charts/latest before you rely on a detail.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack Charts?](#1-what-is-tanstack-charts)
- [2: What does the tagline "A chart grammar you don't have to outgrow" mean?](#2-what-does-the-tagline-a-chart-grammar-you-dont-have-to-outgrow-mean)
- [3: Is TanStack Charts the same as the older react-charts library?](#3-is-tanstack-charts-the-same-as-the-older-react-charts-library)
- [4: How do you install TanStack Charts?](#4-how-do-you-install-tanstack-charts)
- [5: What is the grammar of graphics?](#5-what-is-the-grammar-of-graphics)
- [6: What does defineChart do?](#6-what-does-definechart-do)
- [7: What is a mark?](#7-what-is-a-mark)
- [8: What is a channel?](#8-what-is-a-channel)
- [9: How is a constant style different from a channel?](#9-how-is-a-constant-style-different-from-a-channel)
- [10: How do you draw a line chart?](#10-how-do-you-draw-a-line-chart)
- [11: How do you draw bars?](#11-how-do-you-draw-bars)
- [12: What does the dot mark do?](#12-what-does-the-dot-mark-do)
- [13: When would you use the ruleY mark?](#13-when-would-you-use-the-ruley-mark)
- [14: What is the text mark for?](#14-what-is-the-text-mark-for)
- [15: What is a scale?](#15-what-is-a-scale)
- [16: Which scales come with the library?](#16-which-scales-come-with-the-library)
- [17: How do you import a linear scale?](#17-how-do-you-import-a-linear-scale)
- [18: How do you set the scale for each axis?](#18-how-do-you-set-the-scale-for-each-axis)
- [19: What does the nice option do?](#19-what-does-the-nice-option-do)
- [20: What does the grid option do?](#20-what-does-the-grid-option-do)
- [21: How do you set an axis label?](#21-how-do-you-set-an-axis-label)
- [22: How do you control the ticks on an axis?](#22-how-do-you-control-the-ticks-on-an-axis)
- [23: In what order do layers draw?](#23-in-what-order-do-layers-draw)
- [24: What does mountChart do?](#24-what-does-mountchart-do)
- [25: What do height and initialWidth do?](#25-what-do-height-and-initialwidth-do)
- [26: How does a chart resize?](#26-how-does-a-chart-resize)
- [27: How do you render a chart in React?](#27-how-do-you-render-a-chart-in-react)
- [28: What does the ariaLabel prop do?](#28-what-does-the-arialabel-prop-do)
- [29: How do you add a tooltip?](#29-how-do-you-add-a-tooltip)
- [30: Can you use D3 with TanStack Charts?](#30-can-you-use-d3-with-tanstack-charts)
- [31: Does TanStack Charts draw SVG or Canvas?](#31-does-tanstack-charts-draw-svg-or-canvas)
- [32: Which React versions does it support?](#32-which-react-versions-does-it-support)
- [33: What license does TanStack Charts use?](#33-what-license-does-tanstack-charts-use)
- [34: How does TanStack Charts fit into the TanStack family?](#34-how-does-tanstack-charts-fit-into-the-tanstack-family)
- [35: What does the Alpha policy mean for a pre-1.0 release?](#35-what-does-the-alpha-policy-mean-for-a-pre-10-release)
- [36: What does the 1.0 release promise?](#36-what-does-the-10-release-promise)
- [37: Why should you define a chart at module scope?](#37-why-should-you-define-a-chart-at-module-scope)
- [38: When do you use a responsive definition instead of a plain object?](#38-when-do-you-use-a-responsive-definition-instead-of-a-plain-object)
- [39: What does onFocusChange receive?](#39-what-does-onfocuschange-receive)
- [40: What are the main influences on the API?](#40-what-are-the-main-influences-on-the-api)

### Moderate Questions (41-80)

- [41: How do two layers use different data?](#41-how-do-two-layers-use-different-data)
- [42: When do you use an accessor instead of a field name?](#42-when-do-you-use-an-accessor-instead-of-a-field-name)
- [43: What arguments does a channel accessor receive?](#43-what-arguments-does-a-channel-accessor-receive)
- [44: How do you split a line into series?](#44-how-do-you-split-a-line-into-series)
- [45: How do you size points by a value?](#45-how-do-you-size-points-by-a-value)
- [46: How do you use a band scale with bars?](#46-how-do-you-use-a-band-scale-with-bars)
- [47: When do you pick a point scale instead of a band scale?](#47-when-do-you-pick-a-point-scale-instead-of-a-band-scale)
- [48: How do you use a scale with a fixed domain?](#48-how-do-you-use-a-scale-with-a-fixed-domain)
- [49: How do you run a transform on data?](#49-how-do-you-run-a-transform-on-data)
- [50: How do you rotate tick labels?](#50-how-do-you-rotate-tick-labels)
- [51: How do you reverse an axis?](#51-how-do-you-reverse-an-axis)
- [52: What does labelOffset do?](#52-what-does-labeloffset-do)
- [53: How do you draw a target line on a chart?](#53-how-do-you-draw-a-target-line-on-a-chart)
- [54: How do you label a specific point?](#54-how-do-you-label-a-specific-point)
- [55: Why should annotations go last in the marks array?](#55-why-should-annotations-go-last-in-the-marks-array)
- [56: How do you style marks?](#56-how-do-you-style-marks)
- [57: How do you set the theme?](#57-how-do-you-set-the-theme)
- [58: How do you change tooltip content?](#58-how-do-you-change-tooltip-content)
- [59: How do you respond to focus in React?](#59-how-do-you-respond-to-focus-in-react)
- [60: How do you show a time axis?](#60-how-do-you-show-a-time-axis)
- [61: How do you draw a curve?](#61-how-do-you-draw-a-curve)
- [62: How do you move one heavy mark to Canvas?](#62-how-do-you-move-one-heavy-mark-to-canvas)
- [63: When is Canvas a bad choice?](#63-when-is-canvas-a-bad-choice)
- [64: Why do you need initialWidth on the server?](#64-why-do-you-need-initialwidth-on-the-server)
- [65: What happens when a container starts hidden?](#65-what-happens-when-a-container-starts-hidden)
- [66: What does a plain DOM host need from the browser?](#66-what-does-a-plain-dom-host-need-from-the-browser)
- [67: Which React packages do you install for the React adapter?](#67-which-react-packages-do-you-install-for-the-react-adapter)
- [68: Can React Native use this library?](#68-can-react-native-use-this-library)
- [69: How do you switch to fuller D3 scale behavior?](#69-how-do-you-switch-to-fuller-d3-scale-behavior)
- [70: How do you pin a pre-1.0 version safely?](#70-how-do-you-pin-a-pre-10-version-safely)
- [71: How do you unit test a chart definition?](#71-how-do-you-unit-test-a-chart-definition)
- [72: How do you test that a chart renders?](#72-how-do-you-test-that-a-chart-renders)
- [73: How do you show a chart in a dashboard with several views?](#73-how-do-you-show-a-chart-in-a-dashboard-with-several-views)
- [74: How do you build a chart from data that comes from TanStack Query?](#74-how-do-you-build-a-chart-from-data-that-comes-from-tanstack-query)
- [75: When do you use mountChart instead of the React Chart component?](#75-when-do-you-use-mountchart-instead-of-the-react-chart-component)
- [76: How is TanStack Charts different from Observable Plot?](#76-how-is-tanstack-charts-different-from-observable-plot)
- [77: How is it different from Vega-Lite?](#77-how-is-it-different-from-vega-lite)
- [78: How do you compare its bundle size with other libraries?](#78-how-do-you-compare-its-bundle-size-with-other-libraries)
- [79: When is a React-first chart library the better choice?](#79-when-is-a-react-first-chart-library-the-better-choice)
- [80: How do you mix SVG and Canvas in one chart?](#80-how-do-you-mix-svg-and-canvas-in-one-chart)

### Advanced Questions (81-120)

- [81: What does a definition compile into?](#81-what-does-a-definition-compile-into)
- [82: Why use a renderer-neutral scene?](#82-why-use-a-renderer-neutral-scene)
- [83: How do framework adapters stay thin?](#83-how-do-framework-adapters-stay-thin)
- [84: What is the difference between mountCanvasChart and mountChartRenderer?](#84-what-is-the-difference-between-mountcanvaschart-and-mountchartrenderer)
- [85: How does hydration work for server-rendered SVG?](#85-how-does-hydration-work-for-server-rendered-svg)
- [86: What makes server output match the browser output?](#86-what-makes-server-output-match-the-browser-output)
- [87: Why does the React Canvas entry emit a shell on the server?](#87-why-does-the-react-canvas-entry-emit-a-shell-on-the-server)
- [88: Why does Canvas need Path2D for some charts?](#88-why-does-canvas-need-path2d-for-some-charts)
- [89: What are interaction points?](#89-what-are-interaction-points)
- [90: How does defineChart keep types for callbacks?](#90-how-does-definechart-keep-types-for-callbacks)
- [91: What is focusGroupX?](#91-what-is-focusgroupx)
- [92: What accessibility does the library give you, and what must you add?](#92-what-accessibility-does-the-library-give-you-and-what-must-you-add)
- [93: How do you keep a chart definition deterministic?](#93-how-do-you-keep-a-chart-definition-deterministic)
- [94: How does the library reduce bundle size?](#94-how-does-the-library-reduce-bundle-size)
- [95: How do you measure the real bundle cost of a chart?](#95-how-do-you-measure-the-real-bundle-cost-of-a-chart)
- [96: When should you move a mark to Canvas for speed?](#96-when-should-you-move-a-mark-to-canvas-for-speed)
- [97: How do you avoid rebuilding a large definition on every render?](#97-how-do-you-avoid-rebuilding-a-large-definition-on-every-render)
- [98: What is the cost of a responsive definition?](#98-what-is-the-cost-of-a-responsive-definition)
- [99: How do you handle 1 million points?](#99-how-do-you-handle-1-million-points)
- [100: How do you build a dashboard that uses SSR?](#100-how-do-you-build-a-dashboard-that-uses-ssr)
- [101: How do you handle a chart that renders blank?](#101-how-do-you-handle-a-chart-that-renders-blank)
- [102: How do you handle a hidden container that gets its width later?](#102-how-do-you-handle-a-hidden-container-that-gets-its-width-later)
- [103: How do you migrate from the legacy react-charts library?](#103-how-do-you-migrate-from-the-legacy-react-charts-library)
- [104: How do you upgrade from a 0.x version to 1.x?](#104-how-do-you-upgrade-from-a-0x-version-to-1x)
- [105: How do you support dark mode?](#105-how-do-you-support-dark-mode)
- [106: How would you write a custom renderer?](#106-how-would-you-write-a-custom-renderer)
- [107: How do you test SSR output in Node?](#107-how-do-you-test-ssr-output-in-node)
- [108: What should you check before you use React Native?](#108-what-should-you-check-before-you-use-react-native)
- [109: How do you pick between this library and a full dashboard toolkit?](#109-how-do-you-pick-between-this-library-and-a-full-dashboard-toolkit)
- [110: Why does the library build on D3 and not draw everything itself?](#110-why-does-the-library-build-on-d3-and-not-draw-everything-itself)
- [111: What is the trade-off between lightweight scales and D3 scales?](#111-what-is-the-trade-off-between-lightweight-scales-and-d3-scales)
- [112: What is the trade-off between the grammar and direct D3 code?](#112-what-is-the-trade-off-between-the-grammar-and-direct-d3-code)
- [113: Where should you read the source when the docs are not enough?](#113-where-should-you-read-the-source-when-the-docs-are-not-enough)
- [114: What does the 1.0 compatibility contract cover?](#114-what-does-the-10-compatibility-contract-cover)
- [115: How do you keep an upgrade from breaking a chart?](#115-how-do-you-keep-an-upgrade-from-breaking-a-chart)
- [116: How do you debug a wrong axis domain?](#116-how-do-you-debug-a-wrong-axis-domain)
- [117: What is the risk of putting a transform inside a mark accessor?](#117-what-is-the-risk-of-putting-a-transform-inside-a-mark-accessor)
- [118: How should you handle labels from users?](#118-how-should-you-handle-labels-from-users)
- [119: Why keep the definition separate from the host?](#119-why-keep-the-definition-separate-from-the-host)
- [120: How would you choose TanStack Charts for a TanStack app?](#120-how-would-you-choose-tanstack-charts-for-a-tanstack-app)

---

# Easy Questions (1-40)

## 1: What is TanStack Charts?

TanStack Charts is a small TypeScript library for drawing charts. You describe a chart as a plain object with marks, scales and an optional tooltip. The library draws it on top of D3 primitives. It can render SVG on the server or in the browser, and it has an optional Canvas renderer for heavy marks.

## 2: What does the tagline "A chart grammar you don't have to outgrow" mean?

It means you build a chart from small parts, such as marks, channels and scales. You can change one part without rewriting the whole chart. The idea is that a chart should still work when your data and product get bigger, so you do not have to move to a different tool later.

## 3: Is TanStack Charts the same as the older react-charts library?

No. react-charts is an older TanStack library and it is archived now. TanStack Charts is a new project with a different API. The npm package @tanstack/charts also has 0.x releases from before the 1.0 API, so do not copy examples from old blog posts without checking the version.

## 4: How do you install TanStack Charts?

Run this in your app:

```sh
pnpm add @tanstack/charts
```

The docs also show npm install, yarn add and bun add. If you use React, add the peers too: `pnpm add @tanstack/charts react react-dom`.

## 5: What is the grammar of graphics?

The grammar of graphics is a way to describe a chart as a set of parts: data, marks, the way data maps to visual properties, and scales. Leland Wilkinson wrote the original idea. ggplot2 in R is the best known version of it. TanStack Charts uses the same idea in TypeScript.

## 6: What does defineChart do?

defineChart takes an object with `marks`, `scales`, and optional `theme` and `tooltip` values. It returns a chart definition. The definition does not draw anything on its own. A host such as `mountChart` or the React `Chart` component draws it. This split keeps the chart logic separate from the framework.

## 7: What is a mark?

A mark is a shape that draws your data. The built-in marks include `lineY`, `barY`, `areaY`, `dot`, `ruleY` and `text`. Each mark receives its own data array, so two layers can use different arrays and different row types.

## 8: What is a channel?

A channel maps data to a visual meaning. `x` and `y` set the position. `z` groups rows. `r` sets the size. A channel can be a field name, such as `'month'`, or a function that receives the row and an object with `index` and `data`.

## 9: How is a constant style different from a channel?

A channel changes with each row. A constant style, such as `stroke` or `fillOpacity`, is the same for every row. The docs keep the two apart, so set constant styles as mark options and not as channels.

## 10: How do you draw a line chart?

Pass rows to `lineY` and name the fields for `x` and `y`. Give the mark an `id` if you need to refer to it later.

```ts
import { defineChart, lineY } from "@tanstack/charts";
import { scaleLinear } from "@tanstack/charts/scales/linear";
import { scalePoint } from "@tanstack/charts/scales/point";

const data = [
  { month: "Jan", revenue: 42_000 },
  { month: "Feb", revenue: 58_000 },
];

export const chart = defineChart({
  marks: [lineY(data, { id: "rev", x: "month", y: "revenue" })],
  scales: {
    x: { scale: () => scalePoint<string>() },
    y: { scale: scaleLinear },
  },
});
```

## 11: How do you draw bars?

Use `barY` with a band scale on the x axis. The band scale gives each category a slot and leaves room between bars.

```ts
import { defineChart, barY } from "@tanstack/charts";
import { scaleBand } from "@tanstack/charts/scales/band";
import { scaleLinear } from "@tanstack/charts/scales/linear";

const rows = [
  { month: "Jan", value: 12 },
  { month: "Feb", value: 18 },
];

export const bars = defineChart({
  marks: [barY(rows, { x: "month", y: "value" })],
  scales: {
    x: { scale: () => scaleBand().padding(0.2) },
    y: { scale: scaleLinear },
  },
});
```

## 12: What does the dot mark do?

`dot` draws one point for each row, placed at the `x` and `y` values. It fits scatter plots. You can add an `r` channel to change the size of each point.

## 13: When would you use the ruleY mark?

`ruleY` draws a horizontal line at a value. It is useful for a target, a limit or an average. Put it before the data marks if it is a background guide, so the data draws on top of it.

## 14: What is the text mark for?

`text` draws labels at data positions. Use it for annotations, such as a note on a spike in a line chart.

## 15: What is a scale?

A scale turns a data value into a screen position. For example, a linear scale turns 0 to 100 into 0 to 640 pixels. You set scales per axis in the `scales` option of `defineChart`.

## 16: Which scales come with the library?

The lightweight scales live in subpaths such as `@tanstack/charts/scales/linear`, `@tanstack/charts/scales/band` and `@tanstack/charts/scales/point`. They cover the common cases. If you need more, you can use the matching D3 scale instead.

## 17: How do you import a linear scale?

Import it from its subpath. The main package does not export it.

```ts
import { scaleLinear } from "@tanstack/charts/scales/linear";
```

## 18: How do you set the scale for each axis?

Pass an object with an `x` key and a `y` key under `scales`. Each key holds an object with a `scale` value. The value is a factory, such as `scaleLinear`, or a function that returns a configured scale.

```ts
scales: {
  x: { scale: () => scalePoint<string>() },
  y: { scale: scaleLinear },
}
```

## 19: What does the nice option do?

`nice` rounds the ends of a scale domain to round numbers. A y axis that runs from 0 to 9,870 becomes one that runs from 0 to 10,000. This makes the ticks easier to read.

## 20: What does the grid option do?

`grid` draws grid lines for that scale, so readers can match a point to its value more easily.

## 21: How do you set an axis label?

Set `label` in the axis options of that scale. The README example uses `axis: { label: 'Revenue' }`. Check the scale options page for the exact nesting in your version.

## 22: How do you control the ticks on an axis?

Use the `ticks` axis option. It takes `count` to set how many ticks you want, and `format` to change how each tick looks.

## 23: In what order do layers draw?

Marks draw in the order of the `marks` array. Later marks cover earlier ones. Put background guides first, data marks next, and annotations last.

## 24: What does mountChart do?

`mountChart` draws a chart definition into a DOM element. You pass the element and an options object with the definition, a height and an initial width.

```ts
import { mountChart } from "@tanstack/charts";

const container = document.querySelector<HTMLElement>("#chart");
if (!container) throw new Error("Missing #chart container");

mountChart(container, { definition: chart, height: 300, initialWidth: 640 });
```

## 25: What do height and initialWidth do?

`height` sets the chart height in pixels. `initialWidth` is the width used before the chart can measure its container. Use it for server output, for containers that start hidden, and for the first frame in the browser.

## 26: How does a chart resize?

The chart uses `ResizeObserver` to follow its container width. In a plain DOM host, the browser must support `ResizeObserver`. Set `initialWidth` so the first render does not jump.

## 27: How do you render a chart in React?

Import the `Chart` component from `@tanstack/charts/react` and pass the definition to it.

```tsx
import { Chart } from "@tanstack/charts/react";
import { chart } from "./chart";

export function Revenue() {
  return <Chart definition={chart} ariaLabel="Revenue by month" />;
}
```

## 28: What does the ariaLabel prop do?

It gives the chart an accessible name, so a screen reader user knows what the chart shows. Write a short sentence that names the measures and the scope, such as "Revenue by month for 2026." Do not write "chart".

## 29: How do you add a tooltip?

Import the tooltip from `@tanstack/charts/tooltip` and pass it in the `tooltip` option of `defineChart`. You can also supply custom tooltip content.

## 30: Can you use D3 with TanStack Charts?

Yes. The inputs are D3 compatible. The docs show `scaleUtc` from `d3-scale` and `curveMonotoneX` from `d3-shape` in their examples. The `d3Curve` helper wraps a D3 curve so you can use it in a mark.

## 31: Does TanStack Charts draw SVG or Canvas?

It draws SVG by default. You can move one heavy mark to Canvas, or paint the whole chart to Canvas. You change the renderer and keep the same definition.

## 32: Which React versions does it support?

The React adapter needs React and React DOM 18 or 19 as peers. React Native support is separate and needs React `^19.2.3`. The docs mark React Native as experimental.

## 33: What license does TanStack Charts use?

It uses the MIT license.

## 34: How does TanStack Charts fit into the TanStack family?

It is one of the TanStack libraries, like Query, Router, Table and Form. It has its own docs site and its own GitHub repository under the TanStack organization. It is framework neutral at its core, with adapters for React and other frameworks.

## 35: What does the Alpha policy mean for a pre-1.0 release?

The docs say that releases before 1.0 may break APIs between minor releases. If you use a 0.x version, pin the exact version in `package.json` and read the changelog before you upgrade.

## 36: What does the 1.0 release promise?

The 1.0 release starts a stable compatibility contract. The docs state that the 1.0 API is stable. The latest published release at the time of writing is 1.5.0.

## 37: Why should you define a chart at module scope?

A chart definition is a plain object. If you build it once at module scope, you avoid rebuilding it on each render. In a component, memoize the definition against the values it captures, so it changes only when those values change.

## 38: When do you use a responsive definition instead of a plain object?

Use a responsive definition when the layout depends on width. `defineChart` accepts a function that receives the current size and the default theme. The function returns the definition for that size, for example fewer ticks on a narrow screen.

## 39: What does onFocusChange receive?

The `onFocusChange` prop on the React `Chart` component gets the focused point, or `null` when focus leaves the chart. The row is on `point.datum`. Use it to show details for the focused row in a panel next to the chart.

```tsx
<Chart
  definition={chart}
  ariaLabel="Account health by revenue"
  onFocusChange={(point) => setSelected(point?.datum ?? null)}
/>
```

## 40: What are the main influences on the API?

The docs name the grammar of graphics, ggplot2, Vega-Lite and Observable Plot. The marks and channels API is closest to Observable Plot.

# Moderate Questions (41-80)

## 41: How do two layers use different data?

Each mark takes its own data array as the first argument. You can draw a line from a daily summary and dots from raw events in the same chart. The rows do not need to share a shape.

```ts
import { defineChart, dot, lineY } from "@tanstack/charts";

export const activity = defineChart({
  marks: [
    lineY(summary, { x: "time", y: "average" }),
    dot(events, { x: "time", y: "latency" }),
  ],
  scales,
  tooltip,
});
```

## 42: When do you use an accessor instead of a field name?

Use an accessor when the value is calculated. For example, `(row) => row.revenue / row.accounts` gives revenue per account without a separate transform step. Keep the function small and cheap, because it runs for every row.

## 43: What arguments does a channel accessor receive?

It receives the row first. The second argument is an object with `index`, the position of the row, and `data`, the full array. You can use `index` to alternate styles or `data` to compare a row with its neighbors.

## 44: How do you split a line into series?

Use the `z` channel. Rows with the same `z` value form one line. The field name can be any string or number in your data, such as a product or region code.

## 45: How do you size points by a value?

Use the `r` channel on a `dot` mark. Pass a field name or an accessor. Keep the range small enough that the points do not cover each other.

## 46: How do you use a band scale with bars?

Set the x scale to a band scale and set the padding. The padding is the space between bars as a share of the bar slot.

```ts
scales: {
  x: { scale: () => scaleBand().padding(0.2) },
}
```

## 47: When do you pick a point scale instead of a band scale?

Use a point scale for line and dot charts where each category is a single position on the axis. Use a band scale for bars, because bars need width. A point scale gives each category one spot and no width.

## 48: How do you use a scale with a fixed domain?

Pass a configured scale instance instead of a factory. This is useful when the axis must always run from 0 to 100, for example for a score. The domain stays the same when the data changes.

## 49: How do you run a transform on data?

Transforms are not a separate API. If a transform makes new rows, run it before you pass the rows to a mark. Memoize the result, so the transform does not run again on every render.

## 50: How do you rotate tick labels?

Use the `tickRotate` axis option. It is useful for long category names on a narrow screen, where the labels would otherwise overlap.

## 51: How do you reverse an axis?

Use the `reverse` axis option. It flips the direction of the scale, which is useful for a ranking where rank 1 should sit at the top.

## 52: What does labelOffset do?

It moves the axis label away from the axis line. Use it when the labels collide with tick labels or the chart edge.

## 53: How do you draw a target line on a chart?

Add a `ruleY` mark with the target value and put it before the data marks. The data then draws over the line. Add a `text` mark for a label if readers need to know what the line means.

## 54: How do you label a specific point?

Add a `text` mark with the row for that point. Set the `x` and `y` channels to the point, and put the label text in the field you name. Put the mark last so the label is never hidden.

## 55: Why should annotations go last in the marks array?

Marks draw in array order, so a later mark is drawn on top. If an annotation comes first, a data mark can cover it. Put annotations at the end.

## 56: How do you style marks?

Set constant styles, such as `stroke`, `strokeWidth` and `fillOpacity`, as mark options. Use channels only for values that change with each row. A mark with a constant `stroke` is still one color for every row.

## 57: How do you set the theme?

Pass a `theme` in `defineChart`. The docs list CSS variables as one way to theme a chart, so you can set the colors in your stylesheet and the chart follows them.

## 58: How do you change tooltip content?

Pass your own tooltip content through the tooltip option. The tooltip receives the focused row, so the content can show the fields you care about, such as the month and the exact value, and not only the raw field name.

## 59: How do you respond to focus in React?

Pass `onFocusChange` to `Chart`. It gets the point under focus, or `null`. Store the row in state and render a detail panel next to the chart. Keep the update cheap, because focus can change often.

## 60: How do you show a time axis?

Use a time scale from D3. The docs show `scaleUtc` from `d3-scale` in their examples. It maps dates to the axis, so you can pass `Date` values as your `x` field.

## 61: How do you draw a curve?

Use the `curveMonotoneX` curve from `d3-shape`, wrapped with `d3Curve`. Monotone curves stop the line from overshooting between points, which keeps the line honest about the data.

## 62: How do you move one heavy mark to Canvas?

Import `canvasChartRenderer` from `@tanstack/charts/canvas` and pass it as the `renderer` option of that one mark. The other marks stay in SVG. This is the usual fix when a scatter plot has many points.

```ts
import { canvasChartRenderer } from "@tanstack/charts/canvas";
import { defineChart, dot, lineY } from "@tanstack/charts";

export const chart = defineChart({
  marks: [
    lineY(summary, { x: "time", y: "average" }),
    dot(events, { x: "time", y: "latency", renderer: canvasChartRenderer }),
  ],
  scales,
  tooltip,
});
```

## 63: When is Canvas a bad choice?

Canvas paints pixels, so the marks are not DOM nodes. Test hover, focus and screen reader output on the Canvas version before you ship it. Stay with SVG for small charts, and move to Canvas only when the SVG element count slows the page.

## 64: Why do you need initialWidth on the server?

A server has no layout, so it cannot measure a container. `initialWidth` gives the server a fixed width. The server and the browser then produce the same markup, which avoids a hydration mismatch.

## 65: What happens when a container starts hidden?

A hidden container often reports zero width. Set `initialWidth` so the chart still draws at a sensible size. When the container becomes visible, the chart resizes with `ResizeObserver`.

## 66: What does a plain DOM host need from the browser?

It needs normal DOM APIs, and `ResizeObserver` for responsive width. The docs also say Canvas needs the Canvas 2D API. Curved, polar and geographic paths also need `Path2D`.

## 67: Which React packages do you install for the React adapter?

Install `@tanstack/charts` and the peers `react` and `react-dom`. Import the adapter from `@tanstack/charts/react`. You do not need a separate React chart package for this adapter.

## 68: Can React Native use this library?

The docs say React Native support is available but experimental. It is a separate entry that needs React `^19.2.3`. Test gestures and screen readers on a real device before you ship, because the docs say screen reader checks are not part of the release gate.

## 69: How do you switch to fuller D3 scale behavior?

Swap a lightweight scale for the matching `d3-scale` scale. The docs describe this as the way to get fuller D3 semantics. Keep the same definition shape, and only change the scale factory.

## 70: How do you pin a pre-1.0 version safely?

Pin the exact version in `package.json`, for example `"@tanstack/charts": "0.x.y"`, and do not use a caret range. Upgrade on purpose, read the changelog, and run your chart tests after each upgrade.

## 71: How do you unit test a chart definition?

A definition is a plain object, so you can import it in a test and check its marks and scales. Check the fields, the scale types and the tooltip. This is quick and does not need a browser.

## 72: How do you test that a chart renders?

Render the chart in a test environment that has the DOM APIs. Check that the SVG has the expected number of marks, and that the aria label is set. For SSR, render to a string in Node with a fixed `initialWidth`.

## 73: How do you show a chart in a dashboard with several views?

Build one definition for each view and keep them in a module. Pass the view that matches the current filter to the `Chart` component. Memoize each definition against the filter values, so the chart does not rebuild on unrelated updates.

## 74: How do you build a chart from data that comes from TanStack Query?

Wait for the data first, then build the definition from it with `useMemo`, keyed on the query data. Pass the memoized definition to `Chart`. Do not build the definition during render without memoizing it.

```tsx
const rows = query.data ?? [];
const definition = useMemo(() => buildChart(rows), [rows]);
return <Chart definition={definition} ariaLabel="Revenue by month" />;
```

## 75: When do you use mountChart instead of the React Chart component?

Use `mountChart` in a plain page, a Web Components app or a framework without a dedicated adapter. Use the React `Chart` component in React apps. The definition is the same in both, so you can move it between hosts.

## 76: How is TanStack Charts different from Observable Plot?

Both use marks and channels. Observable Plot is a JavaScript library with its own plotting API. TanStack Charts is typed in TypeScript, has framework adapters, and supports SSR and a Canvas renderer. Pick it when you need those things in a React or TanStack app.

## 77: How is it different from Vega-Lite?

Vega-Lite is a declarative JSON spec that a runtime turns into a chart. TanStack Charts is a set of typed TypeScript objects that you build in code. The TypeScript version fits a codebase where you want types and editor help for the chart.

## 78: How do you compare its bundle size with other libraries?

The project publishes a bundle table, but the numbers are self-reported and come from one snapshot. Measure your own app with a bundle analyzer. Use only the subpaths you need, because the library is tree-shakable.

## 79: When is a React-first chart library the better choice?

If you need a large catalog of ready-made chart types, a React-first library gets you there faster. TanStack Charts gives you marks and scales to build charts yourself. Pick it for custom charts, SSR and a small bundle, and pick a full catalog library for standard dashboards.

## 80: How do you mix SVG and Canvas in one chart?

Keep the chart definition, and set `renderer: canvasChartRenderer` on the heavy mark only. The axes, labels and light marks stay in SVG. The result is one chart with two renderers, and the definition does not change shape.

# Advanced Questions (81-120)

## 81: What does a definition compile into?

A definition compiles into a renderer-neutral `ChartScene`. The scene describes the marks, scales, axes and tooltips in plain data. The SVG renderer, the static exporter and any custom renderer each read the scene and draw it their own way.

## 82: Why use a renderer-neutral scene?

It keeps the chart logic in one place. You can add a new output, such as a static image or a PDF export, without changing the chart definitions. It also makes the same chart render the same way on the server and in the browser.

## 83: How do framework adapters stay thin?

An adapter only mounts the scene into its host and passes the updates in. The docs point to `mountChartRenderer` from `@tanstack/charts/renderer` as the entry for this kind of host. The logic that decides what to draw stays out of the adapter.

## 84: What is the difference between mountCanvasChart and mountChartRenderer?

The docs list `mountCanvasChart` from `@tanstack/charts/canvas` as the vanilla helper for a Canvas host, and `mountChartRenderer` from `@tanstack/charts/renderer` as the renderer entry. The docs do not spell out the difference in detail, so read the signatures in the source before you pick one.

## 85: How does hydration work for server-rendered SVG?

The server outputs SVG for the chart. The browser then runs the same definition and attaches its behavior to the existing markup. The output must match, which is why you set a fixed `initialWidth` for the server render and avoid random values in the definition.

## 86: What makes server output match the browser output?

Use the same definition on both sides, and use a fixed width on the server. Keep data, labels and formatting the same on both sides. Do not use `Date.now()` or `Math.random()` in a scale or label, because the two sides then disagree.

## 87: Why does the React Canvas entry emit a shell on the server?

The docs say the React and Octane Canvas entries emit an accessible shell on the server, then paint pixels in the browser. The shell gives screen readers and search engines a text description of the chart before any canvas paint happens. The browser then connects the shared host.

## 88: Why does Canvas need Path2D for some charts?

Curved, polar and geographic paths are easier to draw with `Path2D`. The docs list it as a requirement for those path types. Check that your target browsers support it before you choose those shapes.

## 89: What are interaction points?

Interaction points keep a link from each drawn point back to its original row. A hover or focus event can then report the row, not just the pixel position. This is why `onFocusChange` can send `point.datum`.

## 90: How does defineChart keep types for callbacks?

`defineChart` infers the datum type from the rows you pass to each mark, and it keeps that type on the interaction callbacks. A focus callback therefore knows the row type, so the editor autocompletes the fields. The docs say examples compile under strict TypeScript.

## 91: What is focusGroupX?

It is exported from `@tanstack/charts/focus`. The docs show the import but do not describe what it does. Read the source before you rely on it for keyboard behavior.

## 92: What accessibility does the library give you, and what must you add?

The library gives you an `ariaLabel` prop, an accessible shell on the server for the Canvas entries, and focus callbacks for your own UI. The docs do not list full keyboard behavior or ARIA detail for every mark. Add a text summary or data table next to complex charts, and test with a screen reader.

## 93: How do you keep a chart definition deterministic?

Build the definition from data and props only. Do not read the time, the window size or random values inside the scale functions. A fixed definition gives the same scene on every render, which makes SSR and tests stable.

## 94: How does the library reduce bundle size?

It is tree-shakable, and each scale and renderer has its own subpath. You import only what you use, for example `scaleLinear` from the linear subpath. A chart with two marks does not pull in the Canvas code unless you import it.

## 95: How do you measure the real bundle cost of a chart?

Build your app with a bundle analyzer and compare the output with and without the chart. Do not rely only on the project's table, because that table is a single snapshot. Measure after the gzip step, because that is what users download.

## 96: When should you move a mark to Canvas for speed?

Move a mark to Canvas when the SVG element count slows layout or paint. Scatter plots with thousands of points are the usual case. Measure first. A small chart in SVG is simpler to test and to make accessible.

## 97: How do you avoid rebuilding a large definition on every render?

Build the definition at module scope, or memoize it against the inputs that change. Keep the data reference stable, for example from a query cache. A new array on each render makes a memo useless.

## 98: What is the cost of a responsive definition?

The function runs when the size changes, so keep it cheap. Compute only the values that depend on the width, such as the tick count. Return the rest of the definition unchanged.

## 99: How do you handle 1 million points?

Do not send all points to SVG. Aggregate or sample the data before you draw it, using a transform that runs before the mark. Then use the Canvas renderer for the dense mark. Show the aggregated view by default and let users zoom into detail.

## 100: How do you build a dashboard that uses SSR?

Use the same definitions on the server and the client. Set `initialWidth` on each chart so the server output is stable. Keep the data fetch in the route loader, so the server has the data when it renders the chart.

## 101: How do you handle a chart that renders blank?

Check the basics in order. Confirm the container has a height and that `height` is set. Check that the data is an array with the expected fields. Check that the scale domain covers the data. Last, check whether the container had zero width when the chart first rendered.

## 102: How do you handle a hidden container that gets its width later?

Set `initialWidth` to a sensible value. The chart renders at that width first. When the container becomes visible, `ResizeObserver` updates the width. Without `initialWidth`, the chart can draw at zero width and stay blank.

## 103: How do you migrate from the legacy react-charts library?

Treat it as a rewrite. The APIs and concepts differ, so port one chart at a time. Start with the data shape, then map each old series to a mark, and then map the axes to scales. Test each chart against the old output before you remove the old code.

## 104: How do you upgrade from a 0.x version to 1.x?

Read the release notes and the 1.0 docs first. Upgrade in a branch, update the imports to the subpaths in 1.x, and fix the type errors. Run your chart tests and check each chart visually. Pin the new version once it passes.

## 105: How do you support dark mode?

Use the theme with CSS variables. Set the variable values in your stylesheet for the light and dark classes or media query. The chart reads the variables, so the colors change without a rebuild.

## 106: How would you write a custom renderer?

Read the `ChartScene` and draw each mark, axis and tooltip in your target. Keep the drawing code in one module so it is easy to test. Use `mountChartRenderer` to mount the scene into your host. Match the existing renderers on focus and hit testing, or the chart feels different in each host.

## 107: How do you test SSR output in Node?

Render the chart with the server entry and a fixed `initialWidth`. Compare the markup with a stored snapshot. Check that the aria label is present. Keep the test free of time and random values, so the snapshot does not change between runs.

## 108: What should you check before you use React Native?

Check the React version and the experimental status in the docs. Test touch, scrolling and the screen reader on a device. The docs say screen reader checks are not part of the release gate, so the work falls to your team.

## 109: How do you pick between this library and a full dashboard toolkit?

Pick a full toolkit if you need many chart types fast and the team does not want to build marks. Pick TanStack Charts if you need custom charts, SSR and a small bundle, and you want typed definitions. Many teams use both, one for standard widgets and one for the custom views.

## 110: Why does the library build on D3 and not draw everything itself?

D3 has well tested math for scales, shapes and curves. The library reuses the parts that are hard to get right, and keeps its own grammar on top. You get D3 accuracy and a smaller, typed API for the common cases.

## 111: What is the trade-off between lightweight scales and D3 scales?

The lightweight scales cover the common cases and keep the bundle small. D3 scales give fuller behavior, such as special tick rules. Use the lightweight scales first, and switch one axis to D3 when you need the extra behavior.

## 112: What is the trade-off between the grammar and direct D3 code?

The grammar is faster to read and to type, and it keeps charts consistent across a team. Direct D3 gives full control of every pixel, and it takes more code to build and test. Use the grammar for most charts, and drop to D3 for a chart that does not fit the marks.

## 113: Where should you read the source when the docs are not enough?

Read the GitHub repository at github.com/TanStack/charts. The README there says it follows the unreleased main branch, so the source can be ahead of the docs. Check the release tag that matches your installed version.

## 114: What does the 1.0 compatibility contract cover?

The docs describe a stable compatibility contract from 1.0 on, so minor and patch releases should not break the public API. Internal modules and unexported helpers are not part of that promise. Import only from the documented subpaths, so an upgrade does not break your app.

## 115: How do you keep an upgrade from breaking a chart?

Keep a visual test for each chart with a fixed data fixture. Run it on each upgrade and compare the output. Keep the definitions in one module, so one change updates all the views.

## 116: How do you debug a wrong axis domain?

Log the data's min and max for the field. Check that the scale is the one you expect, and that `nice` or a fixed domain is not hiding the data. A band scale with the wrong category order is also a common cause.

## 117: What is the risk of putting a transform inside a mark accessor?

The accessor runs for every row, and it runs again on each render if you do not memoize. A heavy calculation in an accessor slows the chart. Run the transform once before the mark, memoize the result, and pass plain rows.

## 118: How should you handle labels from users?

Treat labels as text, not HTML. Pass them as data and let the renderer write them. Do not build HTML strings for tooltips from user input. Check the escaping in the renderer you use.

## 119: Why keep the definition separate from the host?

A definition with no host can be tested, rendered on the server and moved between frameworks. The host only mounts it. This split also lets one team write the chart logic while another team owns the React or Vue wrapper.

## 120: How would you choose TanStack Charts for a TanStack app?

If the app already uses TanStack Query, Router or Table, the library fits the same patterns. You build the definition from query data with `useMemo`, use the same TypeScript types, and render on the server with the same route loader. Pick it when the team needs custom charts and SSR. Test the bundle cost and the accessibility of each chart before you commit.
