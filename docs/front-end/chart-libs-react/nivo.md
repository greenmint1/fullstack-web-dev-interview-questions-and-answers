# Nivo Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 questions and answers about Nivo: 50 easy, 50 moderate and 50 advanced. The answers target Nivo 0.99.0, the current release of the `@nivo/*` packages, which list React 16.14 through 19 as peer dependencies. Code examples use TypeScript with React function components and hooks.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Nivo?](#1-what-is-nivo)
- [2: Which chart types does Nivo offer?](#2-which-chart-types-does-nivo-offer)
- [3: How do you install Nivo for a React project?](#3-how-do-you-install-nivo-for-a-react-project)
- [4: What does @nivo/core provide?](#4-what-does-nivocore-provide)
- [5: How do you draw a bar chart with Nivo?](#5-how-do-you-draw-a-bar-chart-with-nivo)
- [6: What is the difference between a Responsive component and a plain component?](#6-what-is-the-difference-between-a-responsive-component-and-a-plain-component)
- [7: Why does a Responsive chart render nothing in an element with no height?](#7-why-does-a-responsive-chart-render-nothing-in-an-element-with-no-height)
- [8: What is the difference between keys and indexBy on a bar chart?](#8-what-is-the-difference-between-keys-and-indexby-on-a-bar-chart)
- [9: How do you make a horizontal bar chart?](#9-how-do-you-make-a-horizontal-bar-chart)
- [10: What is the difference between grouped and stacked bars?](#10-what-is-the-difference-between-grouped-and-stacked-bars)
- [11: How do you pass data to ResponsiveLine?](#11-how-do-you-pass-data-to-responsiveline)
- [12: How do you draw a pie or donut chart?](#12-how-do-you-draw-a-pie-or-donut-chart)
- [13: What does margin do in a Nivo chart?](#13-what-does-margin-do-in-a-nivo-chart)
- [14: How do you add axis labels?](#14-how-do-you-add-axis-labels)
- [15: How do you turn on grid lines?](#15-how-do-you-turn-on-grid-lines)
- [16: How do you format numbers on axes and labels?](#16-how-do-you-format-numbers-on-axes-and-labels)
- [17: How do you change the colors of a Nivo chart?](#17-how-do-you-change-the-colors-of-a-nivo-chart)
- [18: How do you hide the interactive tooltip?](#18-how-do-you-hide-the-interactive-tooltip)
- [19: What does the default tooltip show?](#19-what-does-the-default-tooltip-show)
- [20: How do you add a legend?](#20-how-do-you-add-a-legend)
- [21: How do you turn off animation?](#21-how-do-you-turn-off-animation)
- [22: How do you use a theme?](#22-how-do-you-use-a-theme)
- [23: How do you share one theme across many charts?](#23-how-do-you-share-one-theme-across-many-charts)
- [24: What does enableLabel do on a bar chart?](#24-what-does-enablelabel-do-on-a-bar-chart)
- [25: How do you draw a donut with labels outside the slices?](#25-how-do-you-draw-a-donut-with-labels-outside-the-slices)
- [26: How do you draw a heatmap?](#26-how-do-you-draw-a-heatmap)
- [27: How do you color heatmap cells by value?](#27-how-do-you-color-heatmap-cells-by-value)
- [28: What is the difference between a bar chart and a heatmap in Nivo?](#28-what-is-the-difference-between-a-bar-chart-and-a-heatmap-in-nivo)
- [29: How do you make a scatter plot?](#29-how-do-you-make-a-scatter-plot)
- [30: How do you make a calendar heatmap for daily values?](#30-how-do-you-make-a-calendar-heatmap-for-daily-values)
- [31: How do you draw a sankey diagram?](#31-how-do-you-draw-a-sankey-diagram)
- [32: How do you draw a treemap?](#32-how-do-you-draw-a-treemap)
- [33: How do you draw a radar chart?](#33-how-do-you-draw-a-radar-chart)
- [34: What is a stream chart?](#34-what-is-a-stream-chart)
- [35: How do you draw a funnel?](#35-how-do-you-draw-a-funnel)
- [36: How do you draw a waffle chart?](#36-how-do-you-draw-a-waffle-chart)
- [37: How do you draw a bullet chart?](#37-how-do-you-draw-a-bullet-chart)
- [38: How do you make a boxplot?](#38-how-do-you-make-a-boxplot)
- [39: How do you draw a sunburst or circle packing chart?](#39-how-do-you-draw-a-sunburst-or-circle-packing-chart)
- [40: How do you draw a marimekko chart?](#40-how-do-you-draw-a-marimekko-chart)
- [41: How do you use bar charts with a Canvas renderer?](#41-how-do-you-use-bar-charts-with-a-canvas-renderer)
- [42: What is the difference between the SVG and Canvas versions of a Nivo chart?](#42-what-is-the-difference-between-the-svg-and-canvas-versions-of-a-nivo-chart)
- [43: How does the Canvas version handle tooltips?](#43-how-does-the-canvas-version-handle-tooltips)
- [44: How do you use Nivo in a Next.js App Router page?](#44-how-do-you-use-nivo-in-a-nextjs-app-router-page)
- [45: Does Nivo support TypeScript?](#45-does-nivo-support-typescript)
- [46: How do you add an accessible label to a chart?](#46-how-do-you-add-an-accessible-label-to-a-chart)
- [47: How do you change where a pie starts and ends?](#47-how-do-you-change-where-a-pie-starts-and-ends)
- [48: How do you add a reference line on a bar chart?](#48-how-do-you-add-a-reference-line-on-a-bar-chart)
- [49: How do you round the corners of bars?](#49-how-do-you-round-the-corners-of-bars)
- [50: What is a Nivo calendar time range chart?](#50-what-is-a-nivo-calendar-time-range-chart)

### Moderate Questions (51-100)

- [51: How do you write a custom tooltip for a bar chart?](#51-how-do-you-write-a-custom-tooltip-for-a-bar-chart)
- [52: What does BasicTooltip do?](#52-what-does-basictooltip-do)
- [53: When would you use TableTooltip?](#53-when-would-you-use-tabletooltip)
- [54: How do you add a custom layer to a bar chart?](#54-how-do-you-add-a-custom-layer-to-a-bar-chart)
- [55: How do you replace the bar shape?](#55-how-do-you-replace-the-bar-shape)
- [56: How do you use a gradient fill on bars?](#56-how-do-you-use-a-gradient-fill-on-bars)
- [57: How do you use pattern fills?](#57-how-do-you-use-pattern-fills)
- [58: What is the Defs component for?](#58-what-is-the-defs-component-for)
- [59: How do you configure the legend's layout?](#59-how-do-you-configure-the-legends-layout)
- [60: How do you let users hide a series from the legend?](#60-how-do-you-let-users-hide-a-series-from-the-legend)
- [61: How do you show totals above stacked bars?](#61-how-do-you-show-totals-above-stacked-bars)
- [62: How do you add an annotation to a chart?](#62-how-do-you-add-an-annotation-to-a-chart)
- [63: How do you show markers on a line chart?](#63-how-do-you-show-markers-on-a-line-chart)
- [64: How does enableSlices work on a line chart?](#64-how-does-enableslices-work-on-a-line-chart)
- [65: What is useMesh on a line chart?](#65-what-is-usemesh-on-a-line-chart)
- [66: How do you enable a crosshair on a line chart?](#66-how-do-you-enable-a-crosshair-on-a-line-chart)
- [67: How do you add labels to line points?](#67-how-do-you-add-labels-to-line-points)
- [68: How do you set the line curve?](#68-how-do-you-set-the-line-curve)
- [69: How do you fill the area under a line?](#69-how-do-you-fill-the-area-under-a-line)
- [70: How do you turn animation settings into a spring config?](#70-how-do-you-turn-animation-settings-into-a-spring-config)
- [71: How do you handle clicks on bars?](#71-how-do-you-handle-clicks-on-bars)
- [72: How do you handle clicks on heatmap cells?](#72-how-do-you-handle-clicks-on-heatmap-cells)
- [73: How do you set a time scale on a line chart?](#73-how-do-you-set-a-time-scale-on-a-line-chart)
- [74: How do you switch an axis to a logarithmic or symmetric log scale?](#74-how-do-you-switch-an-axis-to-a-logarithmic-or-symmetric-log-scale)
- [75: How do you use the Canvas version of a line chart for large data?](#75-how-do-you-use-the-canvas-version-of-a-line-chart-for-large-data)
- [76: How do you export a Nivo chart as an image?](#76-how-do-you-export-a-nivo-chart-as-an-image)
- [77: How do you export a Canvas chart?](#77-how-do-you-export-a-canvas-chart)
- [78: How do you use a custom layer on a Canvas chart?](#78-how-do-you-use-a-custom-layer-on-a-canvas-chart)
- [79: How do you make a custom tooltip for a Canvas chart?](#79-how-do-you-make-a-custom-tooltip-for-a-canvas-chart)
- [80: How do you test a Nivo chart in Jest or Vitest?](#80-how-do-you-test-a-nivo-chart-in-jest-or-vitest)
- [81: What do you need to mock to test a Responsive component?](#81-what-do-you-need-to-mock-to-test-a-responsive-component)
- [82: How do you snapshot test a chart?](#82-how-do-you-snapshot-test-a-chart)
- [83: How do you keep chart tests fast?](#83-how-do-you-keep-chart-tests-fast)
- [84: How do you reduce the bundle size of a Nivo app?](#84-how-do-you-reduce-the-bundle-size-of-a-nivo-app)
- [85: How do you lazy-load a Nivo chart?](#85-how-do-you-lazy-load-a-nivo-chart)
- [86: How does a theme affect text in charts?](#86-how-does-a-theme-affect-text-in-charts)
- [87: How do you style axis ticks and lines in a theme?](#87-how-do-you-style-axis-ticks-and-lines-in-a-theme)
- [88: How do you make a dark theme?](#88-how-do-you-make-a-dark-theme)
- [89: How do you set different themes on two charts on one page?](#89-how-do-you-set-different-themes-on-two-charts-on-one-page)
- [90: What is the difference between the colors prop and colorBy?](#90-what-is-the-difference-between-the-colors-prop-and-colorby)
- [91: How do you use a sequential color scale for a bar chart?](#91-how-do-you-use-a-sequential-color-scale-for-a-bar-chart)
- [92: How do you pick a color scheme?](#92-how-do-you-pick-a-color-scheme)
- [93: How do you use inheritedColor for labels?](#93-how-do-you-use-inheritedcolor-for-labels)
- [94: How do you show a label only when a bar is wide enough?](#94-how-do-you-show-a-label-only-when-a-bar-is-wide-enough)
- [95: How do you change the margin of a Responsive chart when the legend changes size?](#95-how-do-you-change-the-margin-of-a-responsive-chart-when-the-legend-changes-size)
- [96: How do you show a value in the middle of a donut?](#96-how-do-you-show-a-value-in-the-middle-of-a-donut)
- [97: How do you format tooltip values differently from axis values?](#97-how-do-you-format-tooltip-values-differently-from-axis-values)
- [98: How do you add a unit to the value axis?](#98-how-do-you-add-a-unit-to-the-value-axis)
- [99: How do you adjust the padding between bars?](#99-how-do-you-adjust-the-padding-between-bars)
- [100: How do you use the same theme in a React app with Tailwind or CSS-in-JS?](#100-how-do-you-use-the-same-theme-in-a-react-app-with-tailwind-or-css-in-js)

### Advanced Questions (101-150)

- [101: How does the Responsive wrapper measure its size?](#101-how-does-the-responsive-wrapper-measure-its-size)
- [102: How does Nivo compute a chart's layout?](#102-how-does-nivo-compute-a-charts-layout)
- [103: How do custom layers get their data?](#103-how-do-custom-layers-get-their-data)
- [104: How does the tooltip system work internally?](#104-how-does-the-tooltip-system-work-internally)
- [105: Why is hover slow on a line chart with many series?](#105-why-is-hover-slow-on-a-line-chart-with-many-series)
- [106: How does react-spring fit into Nivo's animation?](#106-how-does-react-spring-fit-into-nivos-animation)
- [107: What does a re-render cost in a Nivo chart?](#107-what-does-a-re-render-cost-in-a-nivo-chart)
- [108: How do you update a chart many times per second without jank?](#108-how-do-you-update-a-chart-many-times-per-second-without-jank)
- [109: How do you implement a custom cell component in a heatmap?](#109-how-do-you-implement-a-custom-cell-component-in-a-heatmap)
- [110: How do you make a bar chart keyboard accessible?](#110-how-do-you-make-a-bar-chart-keyboard-accessible)
- [111: Are the tooltips and labels safe from script injection?](#111-are-the-tooltips-and-labels-safe-from-script-injection)
- [112: How do you avoid XSS in a custom SVG layer?](#112-how-do-you-avoid-xss-in-a-custom-svg-layer)
- [113: Does Nivo work with server-side rendering?](#113-does-nivo-work-with-server-side-rendering)
- [114: How do you avoid a hydration mismatch with Nivo?](#114-how-do-you-avoid-a-hydration-mismatch-with-nivo)
- [115: How do you render a Nivo chart to a PDF or on the server?](#115-how-do-you-render-a-nivo-chart-to-a-pdf-or-on-the-server)
- [116: What does pixelRatio do on a Canvas chart?](#116-what-does-pixelratio-do-on-a-canvas-chart)
- [117: How do you keep patterns and gradients unique on a page with several charts?](#117-how-do-you-keep-patterns-and-gradients-unique-on-a-page-with-several-charts)
- [118: How do you test visual regressions of charts?](#118-how-do-you-test-visual-regressions-of-charts)
- [119: How do you make charts accessible for color blind users?](#119-how-do-you-make-charts-accessible-for-color-blind-users)
- [120: How do you handle null or missing values in a line chart?](#120-how-do-you-handle-null-or-missing-values-in-a-line-chart)
- [121: What happens to a bar chart when a value is negative?](#121-what-happens-to-a-bar-chart-when-a-value-is-negative)
- [122: How do you set the scale domain of a bar chart?](#122-how-do-you-set-the-scale-domain-of-a-bar-chart)
- [123: How do you handle dates on a bar chart?](#123-how-do-you-handle-dates-on-a-bar-chart)
- [124: How do you deal with the wide range of data sizes in a dashboard?](#124-how-do-you-deal-with-the-wide-range-of-data-sizes-in-a-dashboard)
- [125: How do you pick the right Nivo chart for a job?](#125-how-do-you-pick-the-right-nivo-chart-for-a-job)
- [126: Why does Nivo say it is pre-1.0, and what does that mean for you?](#126-why-does-nivo-say-it-is-pre-10-and-what-does-that-mean-for-you)
- [127: How should you pin Nivo versions in a project?](#127-how-should-you-pin-nivo-versions-in-a-project)
- [128: How would you migrate from Recharts to Nivo?](#128-how-would-you-migrate-from-recharts-to-nivo)
- [129: How do you structure a dashboard with many Nivo charts?](#129-how-do-you-structure-a-dashboard-with-many-nivo-charts)
- [130: How do you choose between SVG and Canvas for a live monitoring chart?](#130-how-do-you-choose-between-svg-and-canvas-for-a-live-monitoring-chart)
- [131: How do you add zoom or a brush to a Nivo line chart?](#131-how-do-you-add-zoom-or-a-brush-to-a-nivo-line-chart)
- [132: How do you handle time zones with a time scale?](#132-how-do-you-handle-time-zones-with-a-time-scale)
- [133: What should a chart do when its data is empty?](#133-what-should-a-chart-do-when-its-data-is-empty)
- [134: How do you handle errors from a chart without breaking the page?](#134-how-do-you-handle-errors-from-a-chart-without-breaking-the-page)
- [135: How do you use the sankey layout options?](#135-how-do-you-use-the-sankey-layout-options)
- [136: How do you make labels readable on a sankey or treemap?](#136-how-do-you-make-labels-readable-on-a-sankey-or-treemap)
- [137: How do you write a custom node component in a network chart?](#137-how-do-you-write-a-custom-node-component-in-a-network-chart)
- [138: How do you handle large graphs in a network chart?](#138-how-do-you-handle-large-graphs-in-a-network-chart)
- [139: How do you choose a Nivo theme for a brand?](#139-how-do-you-choose-a-nivo-theme-for-a-brand)
- [140: How do you keep a theme's defaults correct when you change them?](#140-how-do-you-keep-a-themes-defaults-correct-when-you-change-them)
- [141: How do you use a theme with Canvas charts?](#141-how-do-you-use-a-theme-with-canvas-charts)
- [142: How do you prevent a chart from re-animating when the parent re-renders?](#142-how-do-you-prevent-a-chart-from-re-animating-when-the-parent-re-renders)
- [143: How do you handle click and selection state across charts?](#143-how-do-you-handle-click-and-selection-state-across-charts)
- [144: How do you use Nivo with a data library such as TanStack Query?](#144-how-do-you-use-nivo-with-a-data-library-such-as-tanstack-query)
- [145: How do you migrate from an older Nivo version?](#145-how-do-you-migrate-from-an-older-nivo-version)
- [146: When should you choose Nivo over other React chart libraries?](#146-when-should-you-choose-nivo-over-other-react-chart-libraries)
- [147: What licensing questions should a team ask about Nivo?](#147-what-licensing-questions-should-a-team-ask-about-nivo)
- [148: How do you choose between an SVG chart and a static image for a report?](#148-how-do-you-choose-between-an-svg-chart-and-a-static-image-for-a-report)
- [149: How do you make a bar chart with custom rounded top corners?](#149-how-do-you-make-a-bar-chart-with-custom-rounded-top-corners)
- [150: What are the common mistakes when starting with Nivo?](#150-what-are-the-common-mistakes-when-starting-with-nivo)

---

# Easy Questions (1-50)

## 1: What is Nivo?

Nivo is an open source React chart library built on top of D3 modules for math and scales, and on React Spring for animation. Each chart type ships as its own npm package, such as `@nivo/bar` or `@nivo/line`, and all of them share `@nivo/core`. The project is MIT licensed. Charts are declarative React components, so you pass data and props rather than writing D3 selections by hand.

## 2: Which chart types does Nivo offer?

The main packages cover bar, line, pie, heatmap, scatter plot, calendar, time range, sankey, treemap, sunburst, circle packing, radar, waffle, stream, funnel, bump, bullet, boxplot, swarm plot, marimekko, chord, network, voronoi, geo maps and annotations. Most of them have an SVG component, and several also have a Canvas variant. You install only the packages you use.

## 3: How do you install Nivo for a React project?

Install the chart package you need. `@nivo/core` comes in as a dependency, so you do not need to add it by hand unless you import from it directly.

```bash
npm install @nivo/bar
```

Nivo lists React 16.14 through 19 as peer dependencies, so a current React 19 app works without extra setup.

## 4: What does @nivo/core provide?

`@nivo/core` holds the shared pieces that every chart uses: the `ResponsiveWrapper` and `SvgWrapper` components, `Defs` for gradients and patterns, the `Container` element, value formatting helpers, cartesian marker support and animation defaults. Chart packages import these from `@nivo/core`. If you write a custom layer or your own chart, you use the same helpers so your output matches the built-in charts.

## 5: How do you draw a bar chart with Nivo?

Import the Responsive version from `@nivo/bar`, give it an array of plain objects, tell it which property is the index and which properties are the values, and give it a parent element that has a real height.

```tsx
import { ResponsiveBar } from "@nivo/bar";

type Row = { country: string; sales: number; returns: number };

const data: Row[] = [
  { country: "DE", sales: 120, returns: 8 },
  { country: "FR", sales: 98, returns: 5 },
  { country: "PL", sales: 64, returns: 3 },
];

export function SalesBars() {
  return (
    <div style={{ height: 360 }}>
      <ResponsiveBar
        data={data}
        keys={["sales", "returns"]}
        indexBy="country"
        margin={{ top: 20, right: 20, bottom: 50, left: 60 }}
        padding={0.3}
        colors={{ scheme: "nivo" }}
      />
    </div>
  );
}
```

## 6: What is the difference between a Responsive component and a plain component?

Each chart comes in two forms. `ResponsiveBar` measures its parent with a ResizeObserver and passes the measured `width` and `height` down. `Bar` expects you to pass `width` and `height` as numbers, so it never resizes by itself. Use the Responsive form for most dashboards and the plain form when you need an exact pixel size, such as for an export or a fixed-size card.

```tsx
import { Bar } from "@nivo/bar";

const data = [{ country: "DE", sales: 120 }];

<Bar data={data} keys={["sales"]} indexBy="country" width={600} height={360} />;
```

## 7: Why does a Responsive chart render nothing in an element with no height?

The Responsive wrapper takes its size from the parent element. If the parent has no height, its measured height is 0, so the SVG has nothing to draw into. Give the parent a height in CSS, such as `height: 360px` or a flex or grid row with a set size. Width comes from the container, so a block element is enough for width.

## 8: What is the difference between keys and indexBy on a bar chart?

`indexBy` names the property (or accessor function) whose value becomes the category on the axis, such as a country or a month. `keys` lists the numeric properties that become the bars in each category. Each key creates one series, which is also what the legend and `colors` use. Bars for a key are read from the same datum that holds the index.

## 9: How do you make a horizontal bar chart?

Set `layout="horizontal"`. Nivo then places the index on the vertical axis and the values along the horizontal axis. Set `axisLeft` and `axisBottom` to match the new orientation, because the left axis now shows categories.

```tsx
<ResponsiveBar
  data={data}
  keys={["sales"]}
  indexBy="country"
  layout="horizontal"
  margin={{ top: 20, right: 20, bottom: 40, left: 60 }}
/>
```

## 10: What is the difference between grouped and stacked bars?

`groupMode` controls how multiple keys are placed. The default is `"grouped"`, which puts the bars for each key side by side in a category. `"stacked"` puts them on top of each other, so the bar height is the sum of the keys. Stacked charts only make sense when the values can be added together, such as parts of a total.

## 11: How do you pass data to ResponsiveLine?

A line chart takes an array of series. Each series has an `id` and a `data` array of `{ x, y }` points. The `id` becomes the legend label and the default color key. `x` and `y` can be numbers, strings for band or point scales, or `Date` objects for time scales.

```tsx
import { ResponsiveLine, type LineSeries } from "@nivo/line";

const series: LineSeries[] = [
  {
    id: "signups",
    data: [
      { x: "Mon", y: 14 },
      { x: "Tue", y: 22 },
      { x: "Wed", y: 19 },
    ],
  },
];

<ResponsiveLine
  data={series}
  margin={{ top: 20, right: 20, bottom: 40, left: 50 }}
  xScale={{ type: "point" }}
  yScale={{ type: "linear", min: 0, max: "auto" }}
/>;
```

## 12: How do you draw a pie or donut chart?

Import `ResponsivePie` from `@nivo/pie`. Pass an array of objects, a function or key for `id`, and a function or key for `value`. Set `innerRadius` to a value between 0 and 1 to turn the pie into a donut, where the number is a fraction of the outer radius.

```tsx
import { ResponsivePie } from "@nivo/pie";

const slices = [
  { id: "web", value: 54 },
  { id: "mobile", value: 31 },
  { id: "api", value: 15 },
];

<ResponsivePie
  data={slices}
  id="id"
  value="value"
  innerRadius={0.55}
  padAngle={1}
  cornerRadius={3}
  activeOuterRadiusOffset={8}
/>;
```

## 13: What does margin do in a Nivo chart?

`margin` sets the space between the outer edge of the chart and the inner plot area. Axis labels, legends and annotations are drawn in that space, so a small margin can clip them. Set each side to the size of what sits there, for example a larger `bottom` when the x axis has a rotated label. Nivo expects numbers for `top`, `right`, `bottom` and `left`.

## 14: How do you add axis labels?

Use the `axisBottom` and `axisLeft` props. Each one takes an object or `null`. Set `legend` for the title text, `legendPosition` for where it sits, and `legendOffset` to move it away from the axis. Set `tickRotation` to rotate tick labels when they are long.

```tsx
<ResponsiveBar
  data={data}
  keys={["sales"]}
  indexBy="country"
  axisBottom={{ legend: "Country", legendPosition: "middle", legendOffset: 36 }}
  axisLeft={{
    legend: "Sales",
    legendPosition: "middle",
    legendOffset: -48,
    tickValues: 5,
  }}
  margin={{ top: 20, right: 20, bottom: 56, left: 70 }}
/>
```

## 15: How do you turn on grid lines?

Set `enableGridX` or `enableGridY` to `true` on the chart. On bars, the grid follows the value axis by default, and you can pick the lines with `gridYValues`. Grid lines use the theme's `grid.line` style, so you change their color there.

## 16: How do you format numbers on axes and labels?

Pass a `valueFormat` string built from d3-format syntax, such as `",.0f"` for thousands separators with no decimals or `"$.2s"` for an SI-prefixed currency. You can also pass a function that receives the number and returns a string. Use the same formatter for the tooltip so the two match.

```tsx
<ResponsiveBar
  data={data}
  keys={["sales"]}
  indexBy="country"
  valueFormat=",.0f"
/>
```

## 17: How do you change the colors of a Nivo chart?

Use the `colors` prop. It accepts a named scheme object such as `{ scheme: "nivo" }`, a plain array of color strings, or a function that receives the datum. On bars and lines, `colorBy` picks what the color depends on, such as the key (`"id"`) or the index value (`"indexValue"`). Pick colors by the series, not by the value, unless the chart is a heatmap.

```tsx
<ResponsiveBar
  data={data}
  keys={["sales", "returns"]}
  indexBy="country"
  colors={["#2563eb", "#f97316"]}
/>
```

## 18: How do you hide the interactive tooltip?

Set `isInteractive={false}`. Hover and click handlers are then removed, the tooltip does not appear, and no focus outlines are drawn. Use this for static images, print layouts or charts where the tooltip adds no value. You can still keep interaction on and only hide the tooltip by returning `null` from a custom tooltip.

## 19: What does the default tooltip show?

On bars, the default tooltip is a `BasicTooltip` that shows a color chip, the series key and the formatted value. On lines it shows a slice or point tooltip, and on pies it shows the label and value. Each chart package exports its default tooltip, so you can reuse it inside a custom tooltip component.

## 20: How do you add a legend?

Pass an array to `legends`. Each entry is a legend object with an `anchor` (such as `"bottom-right"`), a `direction` (`"row"` or `"column"`), a `translateX` and `translateY` offset, item sizes and a `symbolShape`. Use `dataFrom: "keys"` on bars to list the keys, and `toggleSerie: true` on line and bar legends to let users hide series by clicking them.

```tsx
<ResponsiveBar
  data={data}
  keys={["sales", "returns"]}
  indexBy="country"
  legends={[
    {
      dataFrom: "keys",
      anchor: "bottom-right",
      direction: "column",
      translateX: 120,
      itemWidth: 100,
      itemHeight: 20,
      symbolSize: 12,
      symbolShape: "square",
    },
  ]}
  margin={{ top: 20, right: 140, bottom: 50, left: 60 }}
/>
```

## 21: How do you turn off animation?

Set `animate={false}`. Nivo uses React Spring, so without this flag bars grow and lines draw in when the chart mounts and when the data changes. Turn animation off for snapshot tests, for charts that update many times per second, or when the user has asked for reduced motion (check `matchMedia("(prefers-reduced-motion: reduce)")` and pass the result).

## 22: How do you use a theme?

Pass a partial theme object to the `theme` prop of one chart, or wrap several charts in `ThemeProvider` from `@nivo/theming`. A theme is a plain object with keys such as `text`, `axis`, `grid`, `legends` and `tooltip`. Nivo merges your partial object with the defaults, so you only write the keys you want to change.

```tsx
const theme = {
  text: { fontSize: 12, fill: "#334155" },
  grid: { line: { stroke: "#e2e8f0" } },
};

<ResponsiveBar data={data} keys={["sales"]} indexBy="country" theme={theme} />;
```

## 23: How do you share one theme across many charts?

Wrap the charts in `ThemeProvider` and pass the theme once. Every Nivo component under the provider reads the theme from context through `useTheme`. A chart's own `theme` prop still wins over the provider for that chart, so use the provider for the defaults and the prop for exceptions.

```tsx
import { ThemeProvider } from "@nivo/theming";

export function Dashboard({ children }: { children: React.ReactNode }) {
  return (
    <ThemeProvider theme={{ text: { fontSize: 12 } }}>{children}</ThemeProvider>
  );
}
```

## 24: What does enableLabel do on a bar chart?

`enableLabel` shows the value text inside each bar. Nivo hides a label when the bar is too small, using `labelSkipWidth` and `labelSkipHeight`, so the text does not overflow. `labelTextColor` picks the text color. Set `labelTextColor` to an `inheritedColor` config (such as `{ from: "color", modifiers: [["darker", 2]] }`) so the label stays readable on any bar color.

## 25: How do you draw a donut with labels outside the slices?

Turn on `enableArcLinkLabels` to draw leader lines and text outside the arcs, and use `enableArcLabels` for text inside them. Set `arcLinkLabel` to a function or key to choose the text, and `arcLabel` for the inside text. Use `arcLinkLabelsSkipAngle` to hide labels on very thin slices where they would overlap.

```tsx
<ResponsivePie
  data={slices}
  id="id"
  value="value"
  enableArcLinkLabels
  arcLinkLabel={(d) => `${d.id}`}
  enableArcLabels={false}
  arcLinkLabelsSkipAngle={8}
/>
```

## 26: How do you draw a heatmap?

Import `ResponsiveHeatMap` from `@nivo/heatmap`. The data is an array of rows, where each row has an `id` and a `data` array of `{ x, y }` cells, and `y` holds the numeric value that sets the color. Nivo builds the x axis from the cell `x` values and the y axis from the row `id` values, so every row needs the same set of `x` values.

```tsx
import { ResponsiveHeatMap } from "@nivo/heatmap";

const rows = [
  {
    id: "Mon",
    data: [
      { x: "9am", y: 4 },
      { x: "10am", y: 9 },
      { x: "11am", y: 6 },
    ],
  },
  {
    id: "Tue",
    data: [
      { x: "9am", y: 2 },
      { x: "10am", y: 7 },
      { x: "11am", y: 11 },
    ],
  },
];

<div style={{ height: 240 }}>
  <ResponsiveHeatMap
    data={rows}
    valueFormat=">-.0f"
    colors={{ type: "sequential", scheme: "blues" }}
  />
</div>;
```

## 27: How do you color heatmap cells by value?

Set `colors` to a continuous scale object, for example `{ type: "sequential", scheme: "blues" }` or a diverging scheme with `minValue` and `maxValue`. Nivo maps each cell's `y` value to a point on that scale. A plain array of colors does not work for values, because it has no notion of a range.

## 28: What is the difference between a bar chart and a heatmap in Nivo?

A bar chart encodes values as length along one axis, and a heatmap encodes them as color in a grid of two categorical or ordered axes. Use bars to compare a few values precisely. Use a heatmap to show a pattern across two dimensions, such as hour of day by weekday, when there are many cells and exact lengths are less important.

## 29: How do you make a scatter plot?

Import `ResponsiveScatterPlot` from `@nivo/scatterplot`. The data is an array of series, each with an `id` and a `data` array of objects that have numeric `x` and `y` values. Set `xScale` and `yScale` to linear or log specs, and `nodeSize` to a number or a function that sizes each point from its data.

```tsx
import { ResponsiveScatterPlot } from "@nivo/scatterplot";

const series = [
  {
    id: "trial",
    data: [
      { x: 12, y: 4 },
      { x: 30, y: 9 },
      { x: 48, y: 15 },
    ],
  },
];

<ResponsiveScatterPlot
  data={series}
  xScale={{ type: "linear", min: 0, max: "auto" }}
  yScale={{ type: "linear", min: 0, max: "auto" }}
  nodeSize={8}
  margin={{ top: 20, right: 20, bottom: 50, left: 60 }}
/>;
```

## 30: How do you make a calendar heatmap for daily values?

Use `ResponsiveCalendar` from `@nivo/calendar`. Pass an array of `{ day, value }` objects where `day` is a `YYYY-MM-DD` string. Set `from` and `to` to limit the range shown, and `emptyColor` for days with no data. It draws one month per block in a year grid, so it suits daily counts such as commits or activity.

```tsx
import { ResponsiveCalendar } from "@nivo/calendar";

<div style={{ height: 200 }}>
  <ResponsiveCalendar
    data={[{ day: "2026-03-02", value: 5 }]}
    from="2026-01-01"
    to="2026-12-31"
    emptyColor="#eeeeee"
  />
</div>;
```

## 31: How do you draw a sankey diagram?

Use `ResponsiveSankey` from `@nivo/sankey`. Pass an object with a `nodes` array, where each node has an `id`, and a `links` array, where each link has a `source` id, a `target` id and a `value`. Nivo computes node positions and link widths from the values, so you only supply the flow data.

## 32: How do you draw a treemap?

Use `ResponsiveTreeMap` from `@nivo/treemap`. Pass a tree object with a `name` and nested `children`, and set `identity` to the property that names each node and `value` to the property that sizes leaves. The layout tiles the rectangles so each leaf's area matches its value.

## 33: How do you draw a radar chart?

Use `ResponsiveRadar` from `@nivo/radar`. Pass an array of objects where each object is one axis category, a `keys` array lists the series, and `indexBy` names the axis property. Each key becomes a polygon, which is useful for comparing profiles across several dimensions.

## 34: What is a stream chart?

A stream chart is a stacked area chart with a baseline that can shift, so the stack looks like a flowing ribbon. In Nivo it is `ResponsiveStream` from `@nivo/stream`. Its `offsetType` prop takes values such as `"none"`, `"expand"`, `"silhouette"`, `"wiggle"` and `"diverging"`, which change the baseline and can make the stacks harder to compare.

## 35: How do you draw a funnel?

Use `ResponsiveFunnel` from `@nivo/funnel`. Pass the stages as an array of objects with an `id` and a `value`, in the order they happen. Each stage is drawn narrower than the previous one in proportion to its value, which fits conversion steps such as visit, signup and purchase.

## 36: How do you draw a waffle chart?

Use `ResponsiveWaffle` from `@nivo/waffle`. Pass an array of objects with an `id` and a `value`, and set `total` to the number of cells in the grid, for example 100 for percentages. Each value fills a share of the cells, which reads well for proportions in a small space.

## 37: How do you draw a bullet chart?

Use `ResponsiveBullet` from `@nivo/bullet`. A bullet chart shows one measure against a target and a set of qualitative ranges, in a compact horizontal form. Pass the measure, the marker value and the range boundaries, which is a good replacement for a gauge in dashboards with many KPIs.

## 38: How do you make a boxplot?

Use `ResponsiveBoxPlot` from `@nivo/boxplot`. Pass an array of rows, where `group` names the category, and the library computes quartiles and whiskers from the raw values in `value` (or from a precomputed set if you pass one). Boxplots are useful for comparing distributions rather than single totals.

## 39: How do you draw a sunburst or circle packing chart?

Use `ResponsiveSunburst` from `@nivo/sunburst` or `ResponsiveCirclePacking` from `@nivo/circle-packing`. Both take a hierarchical object with a `name` and `children`, and the `value` of each leaf sets its size. Sunburst shows the hierarchy as concentric rings, and circle packing nests circles inside larger ones.

## 40: How do you draw a marimekko chart?

Use `ResponsiveMarimekko` from `@nivo/marimekko`. It is a mosaic chart where the width of each column shows one category's total and the stacked segments show the share of each sub-category within it. Choose it when you want to compare both the size of each group and the mix inside it.

## 41: How do you use bar charts with a Canvas renderer?

Import `ResponsiveBarCanvas` from `@nivo/bar`. It has the same data props as `ResponsiveBar`, but it draws to a `<canvas>` element and does not create one DOM node per bar. Use it when the chart has thousands of bars or points, and switch back to SVG when you need the chart to be styled with CSS, printed as vector or inspected in the DOM.

## 42: What is the difference between the SVG and Canvas versions of a Nivo chart?

Both versions take nearly the same props and use the same layout code. The SVG version creates DOM nodes, so each element can be styled, tested and selected, and it stays sharp when zoomed. The Canvas version draws pixels, so it scales to many more elements but cannot be styled with CSS and has no DOM node per item. Canvas also needs the `pixelRatio` prop for crisp output on high-density screens.

## 43: How does the Canvas version handle tooltips?

Canvas charts draw pixels, so the browser has no elements to hover. Nivo works out which datum is under the pointer from the computed data and renders the tooltip in React. Custom layers you add to a Canvas chart draw to the 2D context directly, so they do not get the per-element event handling that SVG nodes have.

## 44: How do you use Nivo in a Next.js App Router page?

Nivo charts use browser APIs such as ResizeObserver and render SVG with state, so mark the file that renders them with `"use client"` at the top. A server component can import the data and pass it as props to a client chart component. The chart then runs on the client after hydration.

```tsx
"use client";

import { ResponsiveLine } from "@nivo/line";

export default function Trend({
  data,
}: {
  data: { id: string; data: { x: string; y: number }[] }[];
}) {
  return (
    <div style={{ height: 300 }}>
      <ResponsiveLine
        data={data}
        margin={{ top: 20, right: 20, bottom: 40, left: 50 }}
        xScale={{ type: "point" }}
        yScale={{ type: "linear", min: 0, max: "auto" }}
      />
    </div>
  );
}
```

## 45: Does Nivo support TypeScript?

Yes. Each package ships its own `.d.ts` files, and the chart components are generic over your datum type. The type of `data` and of accessor functions such as `indexBy` or `id` follow your interface, so a typo in a property name is caught at compile time. Declare a row type for your data and pass it through, rather than using `any`.

## 46: How do you add an accessible label to a chart?

Pass `ariaLabel` to the chart to name the whole SVG, and `ariaLabelledBy` or `ariaDescribedBy` to point at an element on the page. On bars, `barAriaLabel` takes a function that returns a label per bar, and `role` changes the role of the container. A chart with no label is announced as an unnamed image, so set one on every chart that carries information.

```tsx
<ResponsiveBar
  data={data}
  keys={["sales"]}
  indexBy="country"
  ariaLabel="Sales by country, 2026"
  barAriaLabel={(e) => `${e.id} ${e.indexValue}: ${e.formattedValue}`}
  isFocusable
/>
```

## 47: How do you change where a pie starts and ends?

Set `startAngle` and `endAngle` in degrees. The default is a full circle from 0 to 360, starting at the top. A half donut uses `startAngle={-90}` and `endAngle={90}`. Pair it with `fit={true}` if you want the arc to fill the available box and not leave empty space.

## 48: How do you add a reference line on a bar chart?

Use `markers` with a `CartesianMarkerProps` object. Set `axis` to `"y"` or `"x"`, `value` to the position, and `lineStyle` for the stroke. A target line is the usual use, such as a sales goal drawn across all bars.

```tsx
<ResponsiveBar
  data={data}
  keys={["sales"]}
  indexBy="country"
  markers={[
    {
      axis: "y",
      value: 100,
      lineStyle: { stroke: "#dc2626", strokeWidth: 2 },
      legend: "Target",
      legendPosition: "top-right",
    },
  ]}
/>
```

## 49: How do you round the corners of bars?

Set `borderRadius` to a number of pixels. It applies to all corners, and the bars keep their fill and border. To round only the top corners of a column, set the radius through a custom `barComponent` rather than the prop, because the default prop rounds every corner.

## 50: What is a Nivo calendar time range chart?

`ResponsiveTimeRange` from `@nivo/calendar` draws a row of days or weeks on a line between two dates, with a value per day. It suits showing when activity happened across a span, such as a set of events on a project timeline, rather than the full year grid that `ResponsiveCalendar` draws.

# Moderate Questions (51-100)

## 51: How do you write a custom tooltip for a bar chart?

Pass a component to the `tooltip` prop. Nivo calls it with the bar's datum and position data, and you return whatever markup you want. Keep the tooltip small and reuse `BasicTooltip` for the common row layout, so the chip and the value keep Nivo's styling.

```tsx
import { ResponsiveBar, type BarTooltipProps } from "@nivo/bar";
import { BasicTooltip } from "@nivo/tooltip";

type Row = { country: string; sales: number; returns: number };

const data: Row[] = [{ country: "DE", sales: 120, returns: 8 }];

function SalesTooltip({ id, value, color, indexValue }: BarTooltipProps<Row>) {
  return (
    <BasicTooltip
      id={`${indexValue} ${id}`}
      value={value}
      color={color}
      enableChip
    />
  );
}

<ResponsiveBar
  data={data}
  keys={["sales", "returns"]}
  indexBy="country"
  tooltip={SalesTooltip}
/>;
```

## 52: What does BasicTooltip do?

`BasicTooltip` renders a row with a color chip, a label and a formatted value, using the theme's tooltip styles. It takes `id`, `value`, `format`, `color` and `enableChip`. It is the building block Nivo uses for its own default tooltips, so using it keeps custom tooltips visually consistent with the rest of the chart.

## 53: When would you use TableTooltip?

`TableTooltip` from `@nivo/tooltip` renders a small table with a header and one row per item. Use it when a tooltip needs several values for the same point, such as the series, the date and the total at once. For a single value a `BasicTooltip` is simpler.

## 54: How do you add a custom layer to a bar chart?

Pass a `layers` array. It mixes layer ids (`"grid"`, `"axes"`, `"bars"`, `"markers"`, `"legends"`, `"annotations"`, `"totals"`) with your own function components. Your component receives the computed bars, scales and dimensions, so you can draw a band, a label or a highlight without rebuilding the chart. Keep the built-in ids in the array, or they disappear.

```tsx
import {
  ResponsiveBar,
  type BarCustomLayerProps,
  type BarLayer,
} from "@nivo/bar";

type Row = { country: string; sales: number };

const data: Row[] = [{ country: "DE", sales: 120 }];

function AverageLine({ bars, yScale }: BarCustomLayerProps<Row>) {
  const values = bars.map((bar) => bar.data.value);
  const avg = values.reduce((sum, v) => sum + v, 0) / values.length;
  const y = yScale(avg) as number;
  return (
    <line
      x1={0}
      x2="100%"
      y1={y}
      y2={y}
      stroke="#6b7280"
      strokeDasharray="4 4"
    />
  );
}

const layers: BarLayer<Row>[] = [
  "grid",
  "axes",
  "bars",
  AverageLine,
  "legends",
];

<ResponsiveBar
  data={data}
  keys={["sales"]}
  indexBy="country"
  layers={layers}
/>;
```

## 55: How do you replace the bar shape?

Use `barComponent` to render each bar yourself. The component receives the bar's computed position, size, color and event handlers, and returns an SVG element. This is the place for rounded top corners, gradients or icons inside a bar, and the handlers must be passed through so tooltips and clicks still work.

## 56: How do you use a gradient fill on bars?

Define a gradient with `linearGradientDef` from `@nivo/core`, then point bars at it with the `fill` prop. `fill` takes a list of rules, where `match` is either `"*"` for all bars or an object that matches datum fields. Give each gradient a unique `id`, because duplicate ids in one page break the fill for every chart that uses it.

```tsx
import { ResponsiveBar } from "@nivo/bar";
import { linearGradientDef } from "@nivo/core";

const data = [{ country: "DE", sales: 120 }];

const defs = [
  linearGradientDef("salesGradient", [
    { offset: 0, color: "#60a5fa" },
    { offset: 100, color: "#1e3a8a" },
  ]),
];

<ResponsiveBar
  data={data}
  keys={["sales"]}
  indexBy="country"
  defs={defs}
  fill={[{ match: "*", id: "salesGradient" }]}
/>;
```

## 57: How do you use pattern fills?

`@nivo/core` provides `patternDotsDef`, `patternSquaresDef` and `patternLinesDef`. Each returns a definition you pass to `defs`, and the matching `fill` rule uses its `id`. Patterns help distinguish series in print or for users who cannot tell colors apart, so pair them with a legend.

## 58: What is the Defs component for?

`Defs` renders the gradient and pattern definitions into an SVG `<defs>` block so you can place them manually inside a custom layer or a standalone SVG. Most charts accept a `defs` prop and render the block for you. Use `Defs` when you draw your own SVG next to a Nivo chart and want to reuse the same gradients.

## 59: How do you configure the legend's layout?

Each legend entry accepts an `anchor` for where it sits, `direction` for `"row"` or `"column"`, `justify` to align the content, `translateX` and `translateY` to nudge it, `itemWidth` and `itemHeight` for the size of each item, and `itemsSpacing` for the gap between items. Set `symbolSize` and `symbolShape` to change the swatch. Legends are drawn in the margin, so widen the margin when the legend is on the right.

## 60: How do you let users hide a series from the legend?

Set `toggleSerie: true` on a legend entry. Clicking an item then hides that series, and the chart rescales to the visible data. To hide a series at first render, pass `initialHiddenIds` with the ids you want off. Use the same ids the chart uses in `keys` or series `id`.

## 61: How do you show totals above stacked bars?

Set `enableTotals` to `true`. Nivo sums the keys for each index and draws the total above the bar, using `totalsOffset` for the gap. Totals only make sense for stacked bars, so pair `enableTotals` with `groupMode="stacked"`.

## 62: How do you add an annotation to a chart?

Use the `annotations` prop with a matcher that picks datums and a `type` such as `"circle"`, `"dot"` or `"rect"`. `@nivo/annotations` supplies the shapes, and an optional `note` adds a text callout with an offset. Annotations are useful to highlight one peak or a period, and they move with the data as the chart updates.

## 63: How do you show markers on a line chart?

Pass the `markers` prop with `CartesianMarkerProps` objects. Each one sets `axis` to `"x"` or `"y"`, the `value` on that axis, and a `lineStyle` for the stroke. Use markers for thresholds, events or a goal, because they are drawn behind the lines and do not affect the scale.

## 64: How does enableSlices work on a line chart?

`enableSlices` takes `"x"` or `"y"`. With `"x"`, moving the pointer anywhere in a column selects the nearest point in each series and shows one combined tooltip, which is the usual choice for time series. With `"y"` the slice runs across a row, which suits horizontal charts. Set `sliceTooltip` to a custom component to change what the combined tooltip shows.

## 65: What is useMesh on a line chart?

`useMesh` builds a Delaunay-based hit area over all points, so the nearest point to the cursor gets the tooltip. It is handy for scatter-like line data where the pointer rarely lands exactly on a point. Mesh hit testing costs more CPU as the point count grows, so turn it off when you rely on slices or large datasets.

## 66: How do you enable a crosshair on a line chart?

Set `enableCrosshair` to `true`. The crosshair follows the pointer and shows the x or y guide, with `crosshairType` choosing `"x"`, `"y"`, `"x-y"` or `"cross"`. It is a visual guide only, so pair it with slices or a tooltip to show the values.

## 67: How do you add labels to line points?

Set `enablePointLabel` to `true`. Each point then shows the text from `pointLabel`, which takes a function or key, and `pointLabelYOffset` moves the text up or down. Point labels get crowded quickly, so keep them for charts with few points or only the points you care about.

## 68: How do you set the line curve?

Use the `curve` prop with a name from d3-shape, such as `"monotoneX"`, `"linear"`, `"step"` or `"catmullRom"`. `"monotoneX"` avoids overshoot between points and is a common default for time series. `"step"` suits values that change at fixed moments, such as prices or on and off states.

## 69: How do you fill the area under a line?

Set `enableArea` to `true`. The fill uses the same color as the line and `areaOpacity` controls its transparency. `areaBaselineValue` sets the baseline, which is zero by default, so a chart with negative values may need a different baseline.

## 70: How do you turn animation settings into a spring config?

`motionConfig` accepts a preset name, such as `"gentle"`, `"wobbly"` or `"stiff"`, or a React Spring config object with `tension`, `friction` and `mass`. Put the value on the chart and every animated child reads it. Choose a stiffer preset for dashboards that update often, because long springs keep old values on screen.

## 71: How do you handle clicks on bars?

Set `onClick` on the chart. It receives the bar's datum, the event and the bar's data, so you can route to a detail view or filter other charts. Set `isInteractive` to `true` first, since clicks are off when the chart is not interactive.

```tsx
<ResponsiveBar
  data={data}
  keys={["sales"]}
  indexBy="country"
  onClick={(bar) => setSelected(String(bar.indexValue))}
/>
```

## 72: How do you handle clicks on heatmap cells?

Use `onClick` on `ResponsiveHeatMap`. It receives the cell's datum with its row and column values, so you can open a drill-down for that combination. Use `hoverTarget` to decide whether hovering highlights the single cell, the whole row, the whole column or both.

## 73: How do you set a time scale on a line chart?

Set `xScale` to `{ type: "time", format: "%Y-%m-%d", precision: "day" }` and pass `Date` objects or ISO strings as `x`. Set `xFormat` to the same format so the tooltip and the axis read the same way. Time scales place points by their real time, so gaps in the data show as gaps in the line.

## 74: How do you switch an axis to a logarithmic or symmetric log scale?

Set the scale type in `yScale` to `"log"` or `"symlog"`. A log scale cannot show zero or negative values, so use symlog if the data crosses zero. For bars, the same `yScale` object applies to the value axis, and the `"symlog"` option is the usual choice for data that mixes large and small numbers.

```tsx
<ResponsiveLine
  data={series}
  xScale={{ type: "linear" }}
  yScale={{ type: "symlog", constant: 1, min: "auto", max: "auto" }}
/>
```

## 75: How do you use the Canvas version of a line chart for large data?

Import `ResponsiveLineCanvas` from `@nivo/line`. It draws lines and points to a `<canvas>` element, which keeps the DOM small when a series has many thousands of points. Turn off `enablePoints` and `useMesh` for the largest datasets, and keep `animate` off, since animating thousands of paths costs frames.

## 76: How do you export a Nivo chart as an image?

A Nivo SVG chart is a DOM element, so you can serialize it and draw it to a canvas. Put the chart in a wrapper with a ref, query the `svg` element, then turn it into a PNG or SVG file. Set explicit `width` and `height` on the exported element, because the responsive size may not match the one you want in the file.

```ts
export function downloadSvg(wrapper: HTMLElement, name: string) {
  const svg = wrapper.querySelector("svg");
  if (!svg) return;
  const xml = new XMLSerializer().serializeToString(svg);
  const url = URL.createObjectURL(new Blob([xml], { type: "image/svg+xml" }));
  const link = Object.assign(document.createElement("a"), {
    href: url,
    download: `${name}.svg`,
  });
  link.click();
  URL.revokeObjectURL(url);
}
```

## 77: How do you export a Canvas chart?

Query the `canvas` element inside the wrapper and call `toDataURL("image/png")` on it. The output is the canvas as drawn, so it includes the pixel ratio you used. Canvas exports are raster only, so use the SVG route when the file must scale without blur.

## 78: How do you use a custom layer on a Canvas chart?

A Canvas custom layer is a function that receives the 2D context and the computed props, and draws directly with `ctx` calls. Save and restore the context around your drawing, and avoid calling React state setters inside the layer, since it runs on every frame. Keep the layer to drawing only, and let React handle the rest of the component tree.

## 79: How do you make a custom tooltip for a Canvas chart?

Use the same `tooltip` prop as the SVG version, since Nivo hit-tests the pointer and passes the datum to your component. Render the tooltip from React, not from the canvas. Keep the tooltip markup simple, because it re-renders on each pointer move over the chart.

## 80: How do you test a Nivo chart in Jest or Vitest?

Render the chart in jsdom with `@testing-library/react` and give the test a fixed size by rendering the plain component (`Bar`, not `ResponsiveBar`). jsdom has no layout, so ResizeObserver and the measured size are missing, and the Responsive version renders empty. Turn off animation with `animate={false}` so the assertions see final values.

```tsx
import { render, screen } from "@testing-library/react";
import { Bar } from "@nivo/bar";

test("renders one label per country", () => {
  render(
    <Bar
      width={400}
      height={200}
      data={[{ country: "DE", sales: 1 }]}
      keys={["sales"]}
      indexBy="country"
      animate={false}
    />,
  );
  expect(screen.getByText("DE")).toBeInTheDocument();
});
```

## 81: What do you need to mock to test a Responsive component?

The Responsive wrapper uses `ResizeObserver`. Add a small mock in the test setup that calls the callback with a fixed size, or use a fixed-size chart in the test. Without a mock, `ResizeObserver is not defined` appears in jsdom on the first render.

## 82: How do you snapshot test a chart?

Render the plain component with fixed dimensions, `animate={false}` and fixed data, then take the snapshot of the container. Snapshots are sensitive to floating point values, so round inputs and avoid random ids. When a chart uses patterns or gradients with generated ids, pass explicit ids, or the snapshot changes on every run.

## 83: How do you keep chart tests fast?

Use the plain (non-responsive) components, turn animation off and keep data small in the test. Test the data mapping and the labels, not every pixel, and check the chart's props through the wrapper component you wrote. Canvas charts are harder to assert, because their output is pixels, so test the data logic next to them.

## 84: How do you reduce the bundle size of a Nivo app?

Install only the packages you use and import from each package's root, such as `import { ResponsiveBar } from "@nivo/bar"`. Each chart pulls in `@nivo/core` and shared modules, so using many chart types costs more than using one. Lazy-load rarely used charts with `React.lazy` so they download when the user opens the view. Measure with your bundler's analyzer, since exact sizes change between releases.

## 85: How do you lazy-load a Nivo chart?

Wrap the component module in `React.lazy` and show a fallback with `Suspense`. The chart's code then goes into a separate chunk that loads when the component first renders. The fallback should reserve the same height as the chart to avoid layout shift.

```tsx
import { lazy, Suspense } from "react";

const HeavyChart = lazy(() => import("./HeavyChart"));

export function Page() {
  return (
    <Suspense fallback={<div style={{ height: 320 }} />}>
      <HeavyChart />
    </Suspense>
  );
}
```

## 86: How does a theme affect text in charts?

The `text` key sets the default font size, family, weight and fill for every label in the chart. The more specific keys, such as `axis.ticks.text` or `labels.text`, override it for their part. Set `fontFamily` once in the global `text` key so the axis, legend and tooltips use the same font.

## 87: How do you style axis ticks and lines in a theme?

Use `axis.domain.line` for the axis line and `axis.ticks.line` and `axis.ticks.text` for ticks. The keys follow the same nested shape as the theme type, and the values are style objects such as `stroke` and `fontSize`. Check the `Theme` type in `@nivo/theming` to find the exact keys, since the shape is the same across all chart packages.

```ts
const theme = {
  axis: {
    domain: { line: { stroke: "#cbd5e1", strokeWidth: 1 } },
    ticks: {
      line: { stroke: "#cbd5e1" },
      text: { fill: "#475569", fontSize: 11 },
    },
  },
};
```

## 88: How do you make a dark theme?

Build a theme object with light text colors, a darker grid line and a dark tooltip background, then pass it through `ThemeProvider` at the top of the dark section. Also set colors for the chart series (`colors`) that stay readable on a dark background. Test contrast of labels against the background, not only the look of the chart.

```ts
const darkTheme = {
  text: { fill: "#e2e8f0" },
  grid: { line: { stroke: "#334155" } },
  tooltip: { container: { background: "#0f172a", color: "#e2e8f0" } },
};
```

## 89: How do you set different themes on two charts on one page?

Pass a `theme` prop to each chart. The chart's own theme is merged over the provider's theme, so one chart can use a dark style while the rest keep the light style. Keep the theme objects outside the component body, or create them with `useMemo`, so the charts do not get a new theme on every render.

## 90: What is the difference between the colors prop and colorBy?

`colors` decides the palette, either as a named scheme, a list of colors or a function. `colorBy` decides which datum field the palette is applied to. On bars, `colorBy="id"` colors by series key, and `colorBy="indexValue"` colors by category. Set both when a chart needs a fixed palette that follows one dimension.

## 91: How do you use a sequential color scale for a bar chart?

Set `colors` to a continuous scale object, such as `{ type: "sequential", scheme: "blues", minValue: 0, maxValue: "auto" }`, and set `colorBy` to a function that returns the value. Each bar then takes a color from the scale by its value, which encodes magnitude in color as well as length.

## 92: How do you pick a color scheme?

Named schemes are available from `@nivo/colors`, such as the default `"nivo"` categorical scheme and the sequential and diverging families. Choose categorical schemes for unordered categories, sequential schemes for values from low to high, and diverging schemes for values that cross a midpoint. Check the colors against the contrast requirements of your app before you use them in labels.

## 93: How do you use inheritedColor for labels?

`inheritedColor` (from `@nivo/colors`) takes the color of the element it sits on, then changes it with modifiers such as `darker` or `brighter`. On bars, `labelTextColor={{ from: "color", modifiers: [["darker", 2]] }}` gives a label that stays readable on each bar. The modifiers take a number that sets the strength.

## 94: How do you show a label only when a bar is wide enough?

Use `labelSkipWidth` and `labelSkipHeight`. A bar smaller than these values in its width or height has its label hidden, so text does not spill out of the bar. Set the numbers to match your font size, for example 16 pixels for a 12 pixel font.

## 95: How do you change the margin of a Responsive chart when the legend changes size?

Compute the margin from the legend width and pass it in. `ResponsiveBar` does not know the legend's rendered size until it draws, so the safe approach is to use a fixed right margin that is big enough for the longest label. Compute the margin from the longest key name when the labels change at run time.

## 96: How do you show a value in the middle of a donut?

Draw text over the donut with a custom layer, using `layers` on `ResponsivePie`. The layer receives `centerX` and `centerY`, so you can place a label at the middle of the arc. Keep the text in a layer, not in a sibling element, so it moves with the chart when it resizes.

```tsx
import { ResponsivePie, type PieCustomLayer } from "@nivo/pie";

const slices = [
  { id: "web", value: 54 },
  { id: "mobile", value: 31 },
  { id: "api", value: 15 },
];

const CenterLabel: PieCustomLayer<{ id: string; value: number }> = ({
  centerX,
  centerY,
}) => (
  <text
    x={centerX}
    y={centerY}
    textAnchor="middle"
    dominantBaseline="central"
    fontSize={22}
    fontWeight={600}
  >
    54%
  </text>
);

<ResponsivePie
  data={slices}
  id="id"
  value="value"
  innerRadius={0.6}
  layers={["arcs", "arcLabels", CenterLabel]}
/>;
```

## 97: How do you format tooltip values differently from axis values?

Set `valueFormat` for the axis and bar labels, and format the tooltip in your own component with the same helper. Nivo's default tooltip uses the datum's formatted value, so write a custom tooltip if you need extra precision, currency symbols or units there. Keep one formatting function in a shared module so the labels and the tooltip cannot drift apart.

## 98: How do you add a unit to the value axis?

Use a `valueFormat` function that appends the unit, such as `(v) => `${v} ms``. Use the same function for `axisLeft` and for the tooltip. A unit in the axis title is often clearer than a unit on every tick label, so use the `legend` property for the title and keep the ticks short.

## 99: How do you adjust the padding between bars?

Set `padding` for the gap between categories, from 0 to 1, where a larger number means thinner bars and wider gaps. Set `innerPadding` for the gap between bars in a grouped chart. Keep `padding` consistent across charts on one dashboard, so the bars look the same width.

## 100: How do you use the same theme in a React app with Tailwind or CSS-in-JS?

Nivo themes are JavaScript objects with style values, not CSS classes, so Tailwind utility classes do not apply inside the chart. Read the colors from a shared token file and pass them into the theme object. Keep the token values in one JavaScript module and import them into both the Tailwind config and the chart theme, so the two stay in step.

# Advanced Questions (101-150)

## 101: How does the Responsive wrapper measure its size?

`ResponsiveWrapper` (exported from `@nivo/core`) renders a container div, observes its size with a ResizeObserver and calls its child function with the measured `width` and `height`. Until the first measurement it renders nothing, which is why a chart can flash empty on mount. A parent that changes size continuously, such as a panel being dragged, triggers a re-render for every resize step, so debounce or fix the size when that is a problem.

## 102: How does Nivo compute a chart's layout?

Each chart package has a `compute` step that takes the raw data, the accessors and the dimensions, and returns computed datums with `x`, `y`, `width`, `height`, `color` and formatted values. It builds scales from `d3-scale`, and layout generators from `d3-shape` or `d3-hierarchy`, then passes the computed data to the render layers. Custom layers get the same computed objects, so you do not need to redo the math.

## 103: How do custom layers get their data?

A custom SVG layer is a component that receives the computed props of its chart, such as `bars`, `xScale`, `yScale`, `innerWidth` and `innerHeight` for bars. Because the data is already computed, your layer draws from positions rather than from raw values. Put the layer in the `layers` array where you want it in the paint order, since later layers draw over earlier ones.

## 104: How does the tooltip system work internally?

Nivo's `TooltipProvider` keeps two React contexts: one for the actions (show, hide, move) and one for the state (what is visible and where). Splitting them means components that only trigger tooltips do not re-render when the tooltip position changes. Custom tooltip components read the state through the hooks exported from `@nivo/tooltip`, so keep the tooltip render cheap.

## 105: Why is hover slow on a line chart with many series?

Each pointer move computes the nearest point or slice across all series, and a chart with hundreds of series does that work on every move. The fix is to reduce the number of interactive elements, for example by switching to slices instead of a mesh, or by setting `isInteractive={false}` on secondary charts. Move expensive lookups out of the tooltip render, so the cost is paid once per data change.

## 106: How does react-spring fit into Nivo's animation?

Nivo wraps the animated values, such as bar heights and point positions, in React Spring springs. When the data changes, Nivo sets the new target values and the springs move from the old values to the new ones. The `animate` and `motionConfig` props control that, and turning animation off sets the values directly without springs.

## 107: What does a re-render cost in a Nivo chart?

Each render recomputes the layout for the chart, so a new `data` array or new inline `colors` and `margin` objects cause the full computation again even when the content is the same. Memoize `data`, theme objects and accessor functions with `useMemo` and `useCallback`, and keep arrays used in props outside the component body. A stable reference lets React skip work and lets the springs keep their current values.

```tsx
const margin = { top: 20, right: 20, bottom: 40, left: 50 };

export function Trend({ rows }: { rows: Row[] }) {
  const data = useMemo(
    () => [{ id: "sales", data: rows.map((r) => ({ x: r.day, y: r.sales })) }],
    [rows],
  );
  return (
    <ResponsiveLine
      data={data}
      margin={margin}
      xScale={{ type: "point" }}
      yScale={{ type: "linear", min: 0, max: "auto" }}
    />
  );
}
```

## 108: How do you update a chart many times per second without jank?

Turn `animate` off for the high-frequency updates, or throttle the data update to the animation frame, so React does one render per frame. Keep the data in a ref or a store and only push the values that changed. Large Canvas charts redraw the whole canvas on each update, so the throttle is the bigger win there.

## 109: How do you implement a custom cell component in a heatmap?

Use `cellComponent` to render each cell yourself. It receives the computed cell with its position, size, color and handlers, and returns an element. Pass the handlers through, and keep the component pure, because the heatmap renders every cell on every update.

## 110: How do you make a bar chart keyboard accessible?

Set `isFocusable` so each bar can take focus, and set `barAriaLabel` so a screen reader announces the bar's category, series and value. Pair it with a visible focus style in the theme and an `onClick` that works with the Enter key. For charts with many bars, provide a table or a summary text next to the chart, since keyboard users will not scan a dense set of focus stops.

## 111: Are the tooltips and labels safe from script injection?

Nivo's default tooltips and labels render text as React children, which React escapes, so plain strings from an API are safe. The risk comes from custom tooltips or labels that use `dangerouslySetInnerHTML` or build SVG markup from strings. Keep tooltip content as React elements, and if you must render HTML from a backend, sanitize it first with a library such as DOMPurify.

## 112: How do you avoid XSS in a custom SVG layer?

Build the SVG with JSX rather than string concatenation, so attribute values are set through React. Never put untrusted data into `href` or `xlink:href` attributes, since a `javascript:` URL in an SVG link runs script when clicked. Check the URL scheme before you use it, and allow only `https:` and relative links.

## 113: Does Nivo work with server-side rendering?

Yes, with limits. The plain (non-responsive) components render to markup with `renderToStaticMarkup` because they need no DOM measurement, and that markup is what you send from the server. The Responsive components render nothing on the server, because they need a measured size, so they appear after hydration on the client.

## 114: How do you avoid a hydration mismatch with Nivo?

The server and the first client render must match, so do not render a Responsive chart on the server with a size you invent. Mount the Responsive chart only after the client has measured, with a `useEffect` that sets a `mounted` flag, or load it with `next/dynamic` and `ssr: false`. Reserve the height with a placeholder so the layout does not jump when the chart appears.

```tsx
"use client";

import { useEffect, useState } from "react";
import { ResponsiveBar } from "@nivo/bar";

type Row = { country: string; sales: number };

export function ClientBars({ data }: { data: Row[] }) {
  const [mounted, setMounted] = useState(false);
  useEffect(() => setMounted(true), []);
  return (
    <div style={{ height: 320 }}>
      {mounted && (
        <ResponsiveBar data={data} keys={["sales"]} indexBy="country" />
      )}
    </div>
  );
}
```

## 115: How do you render a Nivo chart to a PDF or on the server?

Use the plain component with explicit `width` and `height` and `animate={false}`, render it with `react-dom/server`'s `renderToStaticMarkup`, and wrap the markup in an HTML document. The output is SVG, which you can embed in the document or pass to a headless browser for PDF. Text metrics come from the font that the rendering environment has, so load the same web font in the PDF step.

## 116: What does pixelRatio do on a Canvas chart?

`pixelRatio` sets the backing store size of the canvas as a multiple of its displayed size. On a screen with a device pixel ratio of 2, a value of 2 makes lines and text sharp rather than blurred. Set it from `window.devicePixelRatio` when the chart mounts, and cap it for very large canvases to avoid huge memory use.

## 117: How do you keep patterns and gradients unique on a page with several charts?

SVG ids live in one document, so two charts that both define an id called `"stripes"` conflict, and the second one can pick up the first one's fill. Generate ids per instance, for example with React's `useId`, and pass them into `linearGradientDef` and `fill`. This also matters for snapshot tests, since random ids change the output on each run.

```tsx
import { useId } from "react";
import { ResponsiveBar } from "@nivo/bar";
import { patternLinesDef } from "@nivo/core";

type Row = { country: string; sales: number };

export function StripedBars({ data }: { data: Row[] }) {
  const id = useId().replace(/:/g, "");
  return (
    <ResponsiveBar
      data={data}
      keys={["sales"]}
      indexBy="country"
      defs={[
        patternLinesDef(`stripes-${id}`, {
          background: "#fff",
          color: "#2563eb",
          rotation: -45,
          lineWidth: 4,
          spacing: 8,
        }),
      ]}
      fill={[{ match: "*", id: `stripes-${id}` }]}
    />
  );
}
```

## 118: How do you test visual regressions of charts?

Render each chart at a fixed size with `animate={false}` and fixed data, then screenshot the page with a tool such as Playwright. Compare the screenshots with a threshold, since antialiasing differs between machines. Run the tests in the same browser and font environment on CI as on the developer machine, or the diffs are noise.

## 119: How do you make charts accessible for color blind users?

Do not rely on color alone. Use a palette with distinct lightness, add patterns with `patternDotsDef` or `patternLinesDef`, label the bars or slices with `enableLabel` or `enableArcLabels`, and keep the legend visible. Check palettes with a color blindness simulator before you ship them.

## 120: How do you handle null or missing values in a line chart?

Series points with a `null` y value create gaps in the line, since Nivo draws only the defined segments. Filter out points you do not want to show, and use a `null` value when a gap is the true meaning. A line that should be continuous across missing values needs the data filled in before it reaches the chart.

## 121: What happens to a bar chart when a value is negative?

Bars grow below the zero baseline, and the value axis extends below zero. The `yScale` min controls the lower bound, and `axisLeft` ticks follow the domain. With a log scale, negatives cannot be shown, so use `symlog` or split the chart.

## 122: How do you set the scale domain of a bar chart?

Set `valueScale` to a linear spec with `min` and `max`. `min: 0` pins the baseline, and `max: "auto"` fits the data, so the chart stays honest about the zero line. Setting a fixed max keeps bars comparable across charts, but clipped values hide data, so set it only when you know the range.

```tsx
<ResponsiveBar
  data={data}
  keys={["sales"]}
  indexBy="country"
  valueScale={{ type: "linear", min: 0, max: 200 }}
/>
```

## 123: How do you handle dates on a bar chart?

Bars need a band index, so format dates into strings before you pass them in, such as `"2026-03"` for months. A time scale suits lines better. If you use dates as the index, sort the data first, since the band scale follows the input order.

## 124: How do you deal with the wide range of data sizes in a dashboard?

Pick the renderer per chart: SVG for small charts that need styling, Canvas for large series, and a server-side aggregate for very large raw data. Down-sample series in the data layer before they reach the chart, using averages or the largest and smallest values per bucket, so the chart draws a few thousand points at most.

## 125: How do you pick the right Nivo chart for a job?

Match the question to the chart: bars for comparing categories, lines for change over time, pies only for a few parts of a whole, heatmaps for a pattern across two dimensions, scatter plots for relations, and sankey or treemap for flows and hierarchy. A chart type Nivo lacks is usually a sign to write the layout yourself with D3 or to use a library with that chart built in.

## 126: Why does Nivo say it is pre-1.0, and what does that mean for you?

Nivo packages are at version 0.x, which in semver means the public API may change in a minor release. Under semver rules a 0.x minor release can include breaking changes, so the version number alone does not promise stability. Pin the exact version in `package.json`, read the release notes before upgrading, and keep the chart wrappers in your own code so a change touches one file.

## 127: How should you pin Nivo versions in a project?

Pin the chart packages to the same version, such as `"@nivo/bar": "0.99.0"` with no caret, and do the same for `@nivo/core` and any other Nivo package. Mixed versions can break because the packages share internal types and context. Commit the lock file so every install gets the same tree, and upgrade all Nivo packages together in one change.

## 128: How would you migrate from Recharts to Nivo?

Start with a wrapper component that takes your own simple props, such as rows and keys, and renders the Nivo chart inside it. Map Recharts concepts to Nivo: `ResponsiveContainer` becomes the Responsive component, `Tooltip` becomes the `tooltip` prop, and `XAxis` and `YAxis` become `axisBottom` and `axisLeft`. Move one chart at a time behind the wrapper, and compare the rendering with screenshots before you remove the old code.

## 129: How do you structure a dashboard with many Nivo charts?

Put the theme in one `ThemeProvider` and the data transforms in pure functions outside the components. Each chart gets its own wrapper with a fixed-height parent, so the grid does not depend on the chart's size. Lazy-load charts below the fold, and use the same margins and palette across the page so the charts read as one set.

## 130: How do you choose between SVG and Canvas for a live monitoring chart?

Use SVG while the number of visible elements is small, since it gives crisp text, native hover and simple styling. Switch to Canvas when a series has thousands of points that update several times a second, and turn off animation for the Canvas version. Measure the frame time in the browser's performance panel on a slow device before you decide, because the cut-off depends on the machine.

## 131: How do you add zoom or a brush to a Nivo line chart?

Nivo has no built-in zoom or brush component, so you build it. Keep the visible date range in state, set `xScale.min` and `xScale.max` to that range, and draw a selection rectangle with a custom layer or a separate element that updates the state on drag. Filter the data to the range before passing it in, so the chart only computes what it shows.

## 132: How do you handle time zones with a time scale?

Parse timestamps into `Date` objects with an explicit offset or UTC value, and format the axis with the time zone you want users to see. A day bucket built in local time can shift by one day for users in other zones, so compute buckets in the zone your data uses. The `Date` object itself holds one instant, so the bug is nearly always in how the day was computed before the chart received it.

## 133: What should a chart do when its data is empty?

Check for empty data before rendering the chart, and show a message in its place. Empty input can produce an empty frame or odd axis domains, so the chart does not always tell you that the data is missing. A wrapper that returns a "no data" state keeps the page stable and tells the user the chart is not missing by mistake.

## 134: How do you handle errors from a chart without breaking the page?

Wrap each chart in a React error boundary, so a failed render in one chart shows a fallback message while the rest of the page keeps working. Log the error with the data shape that caused it, since most chart errors come from unexpected input rather than from Nivo itself. Validate the data at the boundary with a schema library before it reaches the chart.

## 135: How do you use the sankey layout options?

`ResponsiveSankey` accepts `layout` (`"horizontal"` or `"vertical"`), `nodeThickness`, `nodeSpacing` and `nodeInnerPadding`, which control the size of the node bars and the gaps between them. Link colors can follow the source or target with `enableLinkGradient`. Tune the spacing first when labels overlap, since thickness changes the look more than it changes the layout.

## 136: How do you make labels readable on a sankey or treemap?

Set `labelTextColor` or `parentLabelTextColor` so the text contrasts with each node's fill, and use `labelSkipSize` in treemaps to hide labels on very small rectangles. For sankey, `labelPosition` and `labelPadding` move the text outside the node bars when the node is thin.

## 137: How do you write a custom node component in a network chart?

Set `nodeComponent` to a component that receives the node's position, radius and color, and returns an element. Network layouts run a force simulation, so node positions change on each tick and the component must read them from props instead of storing its own copy. Keep the component pure, because it can render many times during the simulation.

## 138: How do you handle large graphs in a network chart?

A force layout gets slow with thousands of nodes, so limit the graph to the relevant subgraph, lower `iterations`, and reduce the node count shown at once. Use `isInteractive={false}` on static views, and consider precomputing positions on the server if the layout must be stable between visits.

## 139: How do you choose a Nivo theme for a brand?

Start with the brand colors for the `colors` palette and the text and grid colors for the `theme`, then test the result in light and dark modes. Keep the palette in a token file that the rest of the app also uses, so charts and the rest of the UI match. Check contrast of every color used for text and for thin lines.

## 140: How do you keep a theme's defaults correct when you change them?

Build the theme as a plain object that you spread over a base object, and keep one exported theme per brand. Avoid mutating the default theme object, since a shared object changes every chart on the page. Snapshot the theme object in a unit test so a change to a color shows up in a review.

## 141: How do you use a theme with Canvas charts?

Canvas text uses the font string from the theme, so the web font must be loaded before the chart draws, or the first draw uses a fallback font. Wait for `document.fonts.ready` before you mount Canvas charts, or re-render when the font loads. Colors and line widths work the same as in SVG.

## 142: How do you prevent a chart from re-animating when the parent re-renders?

Keep the chart's props stable, as covered earlier, and make sure the data reference does not change when the parent updates for another reason. Nivo animates when the computed values change, so an identical payload in a new array still counts as a change unless the reference stays the same. Use `React.memo` on the chart wrapper when its props are primitive.

## 143: How do you handle click and selection state across charts?

Keep the selected value in one state owner above the charts, such as a React context or a small store. Each chart's `onClick` writes the value, and each chart reads it to change its `colors` or `isInteractive` state. This keeps the selection in one place and avoids a chart holding state that another chart needs.

## 144: How do you use Nivo with a data library such as TanStack Query?

Fetch and transform the data in the query, then pass the transformed value to the chart. Nivo does not fetch, so keep the chart a pure function of its props. Use the query's `select` option or a `useMemo` to convert the response into series, and show the chart's empty state while the query is loading.

## 145: How do you migrate from an older Nivo version?

Read the release notes for every minor version between your version and the target, since 0.x minors can rename props or change defaults. Upgrade all Nivo packages together, run the TypeScript compiler to find changed types, and then run visual tests on each chart type. Keep the upgrade in its own commit so it is easy to revert.

## 146: When should you choose Nivo over other React chart libraries?

Choose Nivo when you want many chart types from one ecosystem, a declarative API and a clear theming system, and the chart types fit its catalog. Pick Recharts for simple charts with a large community and familiar composable API, ECharts or Highcharts for very large datasets and built-in interactions such as zoom and brush, and visx when you want low-level primitives and build the chart yourself. Compare on the chart types, data size and licensing your project needs, and check the current release of each library before you decide.

## 147: What licensing questions should a team ask about Nivo?

Nivo packages are MIT licensed, so you can use them in commercial products without a fee. Check the license of each transitive dependency in your build output, since React Spring and d3 modules have their own license texts. Keep the license notices your build tool produces when you ship a bundle.

## 148: How do you choose between an SVG chart and a static image for a report?

Use the SVG for on-screen reports that need hover, and for print output that must scale without blur. Use a PNG rendered from the Canvas version when the report must look the same everywhere, or when the chart has too many elements for an SVG to render quickly. For an email, a static PNG is safer than a script-driven SVG, since most mail clients do not run scripts.

## 149: How do you make a bar chart with custom rounded top corners?

Use `barComponent` to draw a path with rounded top corners, and pass the bar's computed `x`, `y`, `width`, `height`, `color` and handlers. Keep the path math in a helper so the component stays short, and handle bars with zero height so the path does not produce NaN values.

```tsx
import { ResponsiveBar, type BarItemProps } from "@nivo/bar";
import type { MouseEvent } from "react";

type Row = { country: string; sales: number };

const data: Row[] = [{ country: "DE", sales: 120 }];

// barComponent receives the computed bar (position, size, color) and the
// event handlers. Animated styles are ignored here, so the bar does not animate.
function RoundedTopBar<D extends Row>({
  bar,
  onClick,
  onMouseEnter,
  onMouseLeave,
}: BarItemProps<D>) {
  const { x, y, width, height, color } = bar;
  const r = Math.min(8, width / 2, height);
  const d = `M${x},${y + height} V${y + r} Q${x},${y} ${x + r},${y} H${x + width - r} Q${x + width},${y} ${x + width},${y + r} V${y + height} Z`;
  return (
    <path
      d={d}
      fill={color}
      onClick={(event) =>
        onClick?.(
          { ...bar.data, color },
          event as unknown as MouseEvent<SVGRectElement>,
        )
      }
      onMouseEnter={(event) =>
        onMouseEnter?.(bar.data, event as unknown as MouseEvent<SVGRectElement>)
      }
      onMouseLeave={(event) =>
        onMouseLeave?.(bar.data, event as unknown as MouseEvent<SVGRectElement>)
      }
    />
  );
}

<ResponsiveBar
  data={data}
  keys={["sales"]}
  indexBy="country"
  barComponent={RoundedTopBar}
/>;
```

## 150: What are the common mistakes when starting with Nivo?

The most common mistake is a Responsive chart inside a parent with no height, which renders nothing. Others are a `data` shape that does not match the component (such as flat rows for a line chart), string values where numbers are expected, a missing `"use client"` directive in Next.js, and inline objects that recompute the chart on every render. Check the parent height, the data shape against the docs, and the render count before you look for bugs in the chart itself.
