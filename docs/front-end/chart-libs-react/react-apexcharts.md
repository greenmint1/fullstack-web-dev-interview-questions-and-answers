# react-apexcharts Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 questions and answers about react-apexcharts: 50 easy, 50 moderate and 50 advanced. The answers target react-apexcharts 2.2.1 with apexcharts 8.10.2 and React 19, and they cover the default client component, the server and hydrate entries for Next.js, the core entry for smaller bundles, and licensing.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is react-apexcharts and how does it relate to ApexCharts?](#1-what-is-react-apexcharts-and-how-does-it-relate-to-apexcharts)
- [2: How do you install react-apexcharts and what does it need alongside it?](#2-how-do-you-install-react-apexcharts-and-what-does-it-need-alongside-it)
- [3: Which versions does the current react-apexcharts target?](#3-which-versions-does-the-current-react-apexcharts-target)
- [4: How do you render a basic chart with the default export?](#4-how-do-you-render-a-basic-chart-with-the-default-export)
- [5: What does the series prop accept?](#5-what-does-the-series-prop-accept)
- [6: What does the options prop accept?](#6-what-does-the-options-prop-accept)
- [7: Which values does the type prop accept?](#7-which-values-does-the-type-prop-accept)
- [8: What is the default chart type when you omit the type prop?](#8-what-is-the-default-chart-type-when-you-omit-the-type-prop)
- [9: How do width and height work, and what are their defaults?](#9-how-do-width-and-height-work-and-what-are-their-defaults)
- [10: What does the chartRef prop do?](#10-what-does-the-chartref-prop-do)
- [11: Why does passing ref to the component not give you the chart instance?](#11-why-does-passing-ref-to-the-component-not-give-you-the-chart-instance)
- [12: What does the TypeScript Props type of the default export look like?](#12-what-does-the-typescript-props-type-of-the-default-export-look-like)
- [13: Which element does the component render in the DOM?](#13-which-element-does-the-component-render-in-the-dom)
- [14: Are extra props like className and style passed to the container div?](#14-are-extra-props-like-classname-and-style-passed-to-the-container-div)
- [15: How do you make a chart responsive to its container?](#15-how-do-you-make-a-chart-responsive-to-its-container)
- [16: What is the difference between a line chart and an area chart in this wrapper?](#16-what-is-the-difference-between-a-line-chart-and-an-area-chart-in-this-wrapper)
- [17: How do you render a pie or donut chart, and what data shape does it need?](#17-how-do-you-render-a-pie-or-donut-chart-and-what-data-shape-does-it-need)
- [18: How do you render a radial bar chart?](#18-how-do-you-render-a-radial-bar-chart)
- [19: What data shape does a scatter chart need?](#19-what-data-shape-does-a-scatter-chart-need)
- [20: How do you set a chart title and subtitle?](#20-how-do-you-set-a-chart-title-and-subtitle)
- [21: How do you set the category labels on the x axis?](#21-how-do-you-set-the-category-labels-on-the-x-axis)
- [22: How do you hide the toolbar?](#22-how-do-you-hide-the-toolbar)
- [23: How do you show or hide the legend?](#23-how-do-you-show-or-hide-the-legend)
- [24: How do you set the colors of a chart?](#24-how-do-you-set-the-colors-of-a-chart)
- [25: How do you turn animations off or change their speed?](#25-how-do-you-turn-animations-off-or-change-their-speed)
- [26: What does the chart id option do, and when do you need one?](#26-what-does-the-chart-id-option-do-and-when-do-you-need-one)
- [27: How do you call an ApexCharts method by chart id?](#27-how-do-you-call-an-apexcharts-method-by-chart-id)
- [28: How do you make a stacked bar chart?](#28-how-do-you-make-a-stacked-bar-chart)
- [29: How do you show values on the bars or points?](#29-how-do-you-show-values-on-the-bars-or-points)
- [30: How do you name series so they show up in the legend and tooltip?](#30-how-do-you-name-series-so-they-show-up-in-the-legend-and-tooltip)
- [31: How do you add a unit or suffix to y-axis labels?](#31-how-do-you-add-a-unit-or-suffix-to-y-axis-labels)
- [32: How do you build a mixed chart with bars and a line?](#32-how-do-you-build-a-mixed-chart-with-bars-and-a-line)
- [33: What does height="auto" mean for layout, and when should you avoid it?](#33-what-does-heightauto-mean-for-layout-and-when-should-you-avoid-it)
- [34: How do you render a heatmap, and what data shape does it use?](#34-how-do-you-render-a-heatmap-and-what-data-shape-does-it-use)
- [35: How is candlestick data shaped?](#35-how-is-candlestick-data-shaped)
- [36: How do you control the grid lines?](#36-how-do-you-control-the-grid-lines)
- [37: How do you set the chart background?](#37-how-do-you-set-the-chart-background)
- [38: How do you set the font used by the chart?](#38-how-do-you-set-the-font-used-by-the-chart)
- [39: How do you format the value shown in the tooltip?](#39-how-do-you-format-the-value-shown-in-the-tooltip)
- [40: How do you make a horizontal bar chart?](#40-how-do-you-make-a-horizontal-bar-chart)
- [41: How does the chart.type option relate to the type prop?](#41-how-does-the-charttype-option-relate-to-the-type-prop)
- [42: How do you set a fixed minimum and maximum on the y axis?](#42-how-do-you-set-a-fixed-minimum-and-maximum-on-the-y-axis)
- [43: How do you turn on dark mode for the chart?](#43-how-do-you-turn-on-dark-mode-for-the-chart)
- [44: What is the difference between the default import and react-apexcharts/core?](#44-what-is-the-difference-between-the-default-import-and-react-apexchartscore)
- [45: What happens in the component lifecycle from mount to unmount?](#45-what-happens-in-the-component-lifecycle-from-mount-to-unmount)
- [46: How do you display a datetime x axis with timestamps?](#46-how-do-you-display-a-datetime-x-axis-with-timestamps)
- [47: How do you render an empty state when there is no data?](#47-how-do-you-render-an-empty-state-when-there-is-no-data)
- [48: How do you show one tooltip for all series at the same x value?](#48-how-do-you-show-one-tooltip-for-all-series-at-the-same-x-value)
- [49: How do you use react-apexcharts with Vite and avoid two ApexCharts copies?](#49-how-do-you-use-react-apexcharts-with-vite-and-avoid-two-apexcharts-copies)
- [50: What is a common first mistake when a chart shows nothing?](#50-what-is-a-common-first-mistake-when-a-chart-shows-nothing)

### Moderate Questions (51-100)

- [51: How do you update chart data from React state?](#51-how-do-you-update-chart-data-from-react-state)
- [52: How do you update one nested option without losing the others?](#52-how-do-you-update-one-nested-option-without-losing-the-others)
- [53: What happens if you pass a new options object with the same content?](#53-what-happens-if-you-pass-a-new-options-object-with-the-same-content)
- [54: How does the wrapper decide between updateSeries and updateOptions?](#54-how-does-the-wrapper-decide-between-updateseries-and-updateoptions)
- [55: How do width and height changes reach the chart?](#55-how-do-width-and-height-changes-reach-the-chart)
- [56: How do you keep options stable with useMemo?](#56-how-do-you-keep-options-stable-with-usememo)
- [57: How do you call updateSeries or appendData through chartRef?](#57-how-do-you-call-updateseries-or-appenddata-through-chartref)
- [58: How does ApexCharts.exec differ from chartRef, and when do you choose each?](#58-how-does-apexchartsexec-differ-from-chartref-and-when-do-you-choose-each)
- [59: How do you listen to chart events through options?](#59-how-do-you-listen-to-chart-events-through-options)
- [60: Which chart events exist, and when does mounted fire?](#60-which-chart-events-exist-and-when-does-mounted-fire)
- [61: How do you respond to a click on a data point?](#61-how-do-you-respond-to-a-click-on-a-data-point)
- [62: How do you keep event handlers fresh without updating the chart on every render?](#62-how-do-you-keep-event-handlers-fresh-without-updating-the-chart-on-every-render)
- [63: How do you show a loading state while data is fetched?](#63-how-do-you-show-a-loading-state-while-data-is-fetched)
- [64: How do you stream live data into a chart every second?](#64-how-do-you-stream-live-data-into-a-chart-every-second)
- [65: How do you keep a sliding window of points on a streaming chart?](#65-how-do-you-keep-a-sliding-window-of-points-on-a-streaming-chart)
- [66: How do you export a chart as a PNG from code?](#66-how-do-you-export-a-chart-as-a-png-from-code)
- [67: How do you render a custom tooltip?](#67-how-do-you-render-a-custom-tooltip)
- [68: Why is HTML in tooltips and labels a security concern?](#68-why-is-html-in-tooltips-and-labels-a-security-concern)
- [69: How do you pass a Content Security Policy nonce to ApexCharts?](#69-how-do-you-pass-a-content-security-policy-nonce-to-apexcharts)
- [70: How do you test a react-apexcharts component with Vitest?](#70-how-do-you-test-a-react-apexcharts-component-with-vitest)
- [71: How do you mock ApexCharts in unit tests?](#71-how-do-you-mock-apexcharts-in-unit-tests)
- [72: How do you assert that an update reached the chart?](#72-how-do-you-assert-that-an-update-reached-the-chart)
- [73: What goes wrong when a chart sits in a hidden tab?](#73-what-goes-wrong-when-a-chart-sits-in-a-hidden-tab)
- [74: How do you combine zoom and selection with React state?](#74-how-do-you-combine-zoom-and-selection-with-react-state)
- [75: How do you add annotations driven by React state?](#75-how-do-you-add-annotations-driven-by-react-state)
- [76: How do you size a chart inside a flex or grid layout?](#76-how-do-you-size-a-chart-inside-a-flex-or-grid-layout)
- [77: How do you use the Ignite UI add-on?](#77-how-do-you-use-the-ignite-ui-add-on)
- [78: How do you refresh chart colors after a runtime theme change?](#78-how-do-you-refresh-chart-colors-after-a-runtime-theme-change)
- [79: How do you use the core entry point with explicit chart-type imports?](#79-how-do-you-use-the-core-entry-point-with-explicit-chart-type-imports)
- [80: What happens if you forget to import a chart type in the core entry?](#80-what-happens-if-you-forget-to-import-a-chart-type-in-the-core-entry)
- [81: How do you measure whether the core entry actually saves bundle size?](#81-how-do-you-measure-whether-the-core-entry-actually-saves-bundle-size)
- [82: How do you reuse a chart in a memoized list of cards?](#82-how-do-you-reuse-a-chart-in-a-memoized-list-of-cards)
- [83: How do you forward a chartRef through a reusable component in React 19?](#83-how-do-you-forward-a-chartref-through-a-reusable-component-in-react-19)
- [84: How do you link two charts so zoom and tooltips stay in step?](#84-how-do-you-link-two-charts-so-zoom-and-tooltips-stay-in-step)
- [85: Does React StrictMode cause problems with react-apexcharts?](#85-does-react-strictmode-cause-problems-with-react-apexcharts)
- [86: How do you format numbers and dates for a specific locale?](#86-how-do-you-format-numbers-and-dates-for-a-specific-locale)
- [87: How do you show gaps for null values in a line chart?](#87-how-do-you-show-gaps-for-null-values-in-a-line-chart)
- [88: How do you put a total in the center of a donut chart?](#88-how-do-you-put-a-total-in-the-center-of-a-donut-chart)
- [89: How do you set up a radar chart?](#89-how-do-you-set-up-a-radar-chart)
- [90: How do you render a treemap?](#90-how-do-you-render-a-treemap)
- [91: How do you render a range bar chart for a timeline?](#91-how-do-you-render-a-range-bar-chart-for-a-timeline)
- [92: How do you render a box plot?](#92-how-do-you-render-a-box-plot)
- [93: How do you handle a failed data fetch in a chart component?](#93-how-do-you-handle-a-failed-data-fetch-in-a-chart-component)
- [94: How do you keep chart colors consistent across many charts?](#94-how-do-you-keep-chart-colors-consistent-across-many-charts)
- [95: How do you configure the color scale of a heatmap?](#95-how-do-you-configure-the-color-scale-of-a-heatmap)
- [96: What do the redraw and animate parameters of updateOptions do?](#96-what-do-the-redraw-and-animate-parameters-of-updateoptions-do)
- [97: How do you sort categories without breaking the data mapping?](#97-how-do-you-sort-categories-without-breaking-the-data-mapping)
- [98: How do you toggle a series from a button outside the chart?](#98-how-do-you-toggle-a-series-from-a-button-outside-the-chart)
- [99: How do you write a typed, reusable chart component?](#99-how-do-you-write-a-typed-reusable-chart-component)
- [100: How do you render a sparkline with no axes or chrome?](#100-how-do-you-render-a-sparkline-with-no-axes-or-chrome)

### Advanced Questions (101-150)

- [101: How does the wrapper's mount effect create and destroy the chart?](#101-how-does-the-wrappers-mount-effect-create-and-destroy-the-chart)
- [102: Why does the mount effect use an empty dependency array?](#102-why-does-the-mount-effect-use-an-empty-dependency-array)
- [103: How does the update effect decide what to change, and what are its limits?](#103-how-does-the-update-effect-decide-what-to-change-and-what-are-its-limits)
- [104: How does the deep comparison handle circular references and functions?](#104-how-does-the-deep-comparison-handle-circular-references-and-functions)
- [105: How does the wrapper pass the remaining props to the container?](#105-how-does-the-wrapper-pass-the-remaining-props-to-the-container)
- [106: Why does the default client entry import apexcharts/client instead of apexcharts?](#106-why-does-the-default-client-entry-import-apexchartsclient-instead-of-apexcharts)
- [107: What does the node export condition of the apexcharts package mean for SSR?](#107-what-does-the-node-export-condition-of-the-apexcharts-package-mean-for-ssr)
- [108: How does the server component render a chart?](#108-how-does-the-server-component-render-a-chart)
- [109: What defaults does the server component use, and why do they matter?](#109-what-defaults-does-the-server-component-use-and-why-do-they-matter)
- [110: How does the server component handle a rendering error?](#110-how-does-the-server-component-handle-a-rendering-error)
- [111: What does the hydrate component do?](#111-what-does-the-hydrate-component-do)
- [112: Why does the hydrate component depend on clientOptions identity?](#112-why-does-the-hydrate-component-depend-on-clientoptions-identity)
- [113: How do you combine the server component and the hydrate component in Next.js App Router?](#113-how-do-you-combine-the-server-component-and-the-hydrate-component-in-nextjs-app-router)
- [114: What causes a hydration mismatch with ApexCharts, and how do you avoid it?](#114-what-causes-a-hydration-mismatch-with-apexcharts-and-how-do-you-avoid-it)
- [115: How do you use react-apexcharts in the Pages Router?](#115-how-do-you-use-react-apexcharts-in-the-pages-router)
- [116: What do react-apexcharts/core/server and core/hydrate add?](#116-what-do-react-apexchartscoreserver-and-corehydrate-add)
- [117: How do you keep the server bundle small for a chart-heavy page?](#117-how-do-you-keep-the-server-bundle-small-for-a-chart-heavy-page)
- [118: How do you render charts from data loaded in a Server Component?](#118-how-do-you-render-charts-from-data-loaded-in-a-server-component)
- [119: How do percentage widths behave during server rendering?](#119-how-do-percentage-widths-behave-during-server-rendering)
- [120: How do you handle a chart in a React 19 transition or Suspense boundary?](#120-how-do-you-handle-a-chart-in-a-react-19-transition-or-suspense-boundary)
- [121: How do you avoid layout shift when a hydrated chart replaces server markup?](#121-how-do-you-avoid-layout-shift-when-a-hydrated-chart-replaces-server-markup)
- [122: What is the risk of two charts sharing the same chart id?](#122-what-is-the-risk-of-two-charts-sharing-the-same-chart-id)
- [123: What happens to the chart when the component unmounts during an animation?](#123-what-happens-to-the-chart-when-the-component-unmounts-during-an-animation)
- [124: How do you handle a chart error thrown in a callback?](#124-how-do-you-handle-a-chart-error-thrown-in-a-callback)
- [125: How do you wrap a chart in an error boundary?](#125-how-do-you-wrap-a-chart-in-an-error-boundary)
- [126: How do you handle high-frequency updates without the chart falling behind?](#126-how-do-you-handle-high-frequency-updates-without-the-chart-falling-behind)
- [127: When should you switch ApexCharts to the canvas renderer?](#127-when-should-you-switch-apexcharts-to-the-canvas-renderer)
- [128: How do you profile a slow chart in a React app?](#128-how-do-you-profile-a-slow-chart-in-a-react-app)
- [129: How do you make a chart accessible to screen readers?](#129-how-do-you-make-a-chart-accessible-to-screen-readers)
- [130: How do you give screen reader users the underlying data?](#130-how-do-you-give-screen-reader-users-the-underlying-data)
- [131: How do you test chart accessibility in CI?](#131-how-do-you-test-chart-accessibility-in-ci)
- [132: How do you let users export a chart?](#132-how-do-you-let-users-export-a-chart)
- [133: How do you turn animations off for updates while keeping them on for the first render?](#133-how-do-you-turn-animations-off-for-updates-while-keeping-them-on-for-the-first-render)
- [134: What is the ApexCharts license model?](#134-what-is-the-apexcharts-license-model)
- [135: Does a React app need a paid license if the company is small?](#135-does-a-react-app-need-a-paid-license-if-the-company-is-small)
- [136: How does embedding a chart in a product differ from an internal dashboard?](#136-how-does-embedding-a-chart-in-a-product-differ-from-an-internal-dashboard)
- [137: Where do you set the license key in a React app?](#137-where-do-you-set-the-license-key-in-a-react-app)
- [138: What happens to premium chart features without a license key?](#138-what-happens-to-premium-chart-features-without-a-license-key)
- [139: How do you import premium chart types and features?](#139-how-do-you-import-premium-chart-types-and-features)
- [140: How does the Ignite UI theme fit into the precedence of colors?](#140-how-does-the-ignite-ui-theme-fit-into-the-precedence-of-colors)
- [141: What changed across the 2.x line of react-apexcharts?](#141-what-changed-across-the-2x-line-of-react-apexcharts)
- [142: How should you upgrade apexcharts without breaking the wrapper?](#142-how-should-you-upgrade-apexcharts-without-breaking-the-wrapper)
- [143: When should you choose a different chart library than ApexCharts?](#143-when-should-you-choose-a-different-chart-library-than-apexcharts)
- [144: When is react-apexcharts the wrong tool?](#144-when-is-react-apexcharts-the-wrong-tool)
- [145: How do you write a typed options builder for many charts?](#145-how-do-you-write-a-typed-options-builder-for-many-charts)
- [146: How do you type series for the different chart families?](#146-how-do-you-type-series-for-the-different-chart-families)
- [147: How do you handle many charts on a single dashboard?](#147-how-do-you-handle-many-charts-on-a-single-dashboard)
- [148: How do you export a chart from an SSR app safely?](#148-how-do-you-export-a-chart-from-an-ssr-app-safely)
- [149: What is a checklist for a chart that does not update after a state change?](#149-what-is-a-checklist-for-a-chart-that-does-not-update-after-a-state-change)
- [150: How would you design the data flow for a dashboard of twenty charts with a shared filter?](#150-how-would-you-design-the-data-flow-for-a-dashboard-of-twenty-charts-with-a-shared-filter)

---

# Easy Questions (1-50)

## 1: What is react-apexcharts and how does it relate to ApexCharts?

react-apexcharts is a React wrapper around the ApexCharts core library. ApexCharts does the drawing (SVG or canvas, animations, tooltips, legends, toolbar), and the wrapper creates the chart in an effect, passes it your `series` and `options`, and keeps it in sync when props change. You can use ApexCharts directly without React, but the wrapper saves you from writing the mount, update and destroy logic yourself. Because it is a wrapper, most configuration is ApexCharts configuration, so the ApexCharts docs remain the reference for options.

## 2: How do you install react-apexcharts and what does it need alongside it?

Install both packages. react-apexcharts does not bundle ApexCharts; it imports it as a peer dependency, along with React.

```bash
npm install react-apexcharts apexcharts
```

The wrapper needs React (its peer range starts at 16.8, and the code in this file targets React 19) and the apexcharts package. The package also depends on `prop-types`, which installs automatically. If your package manager warns about a peer version, check that `apexcharts` satisfies the range in the wrapper's `peerDependencies`.

## 3: Which versions does the current react-apexcharts target?

At the time of writing, the latest published version is react-apexcharts 2.2.1, with peer dependencies `react >=16.8.0` and `apexcharts >=5.10.1`. The latest apexcharts release is in the 8.x line (8.10.2 when checked), which satisfies that range. The 2.x line added React Server Components support (2.0.0) and the tree-shakable `react-apexcharts/core` entry (2.1.0). The answers in this file target those versions, so check the package's README before you rely on a newer release.

## 4: How do you render a basic chart with the default export?

Import the default export and pass `type`, `series` and `options`. The component fills the parent element, so give that element a height or pass a `height` prop. This example is a client component, which matters in frameworks that render on the server.

```tsx
"use client";
import Chart from "react-apexcharts";

export default function SalesChart() {
  const series = [{ name: "Sales", data: [30, 40, 35, 50, 49, 60] }];
  const options = {
    chart: { id: "sales-chart" },
    xaxis: { categories: ["Jan", "Feb", "Mar", "Apr", "May", "Jun"] },
  };

  return (
    <Chart
      type="bar"
      series={series}
      options={options}
      width={500}
      height={320}
    />
  );
}
```

## 5: What does the series prop accept?

The `series` prop takes the same data shapes as ApexCharts itself. For axis charts (line, area, bar, scatter and so on) it is an array of objects with `name` and `data`. For non-axis charts (pie, donut, radialBar, polarArea) it is a plain array of numbers. The wrapper types the prop as `ApexOptions["series"]`, so TypeScript catches the common mistake of passing numbers to an axis chart.

```tsx
// Axis chart: array of { name, data }
const lineSeries = [{ name: "Visits", data: [120, 132, 101, 134] }];

// Non-axis chart (pie): plain numbers, labels go in options
const pieSeries = [44, 55, 13, 43];
```

## 6: What does the options prop accept?

The `options` prop is an ApexCharts configuration object, typed as `ApexOptions` from the `apexcharts` package. It holds everything that is not data or chart type: titles, axes, colors, legend, tooltips, toolbar, animations and so on. The wrapper merges it with the `type`, `width`, `height` and `series` values it receives, so you do not need to put `chart.type` or `chart.width` in your options. Typing the object as `ApexOptions` gives you autocomplete for the full tree.

```tsx
import type { ApexOptions } from "apexcharts";

const options: ApexOptions = {
  chart: { id: "traffic", toolbar: { show: false } },
  title: { text: "Traffic by week", align: "left" },
  xaxis: { categories: ["W1", "W2", "W3"] },
  colors: ["#2563eb"],
};
```

## 7: Which values does the type prop accept?

The component's TypeScript `Props` type lists these chart types: `line`, `area`, `bar`, `pie`, `donut`, `radialBar`, `scatter`, `bubble`, `heatmap`, `candlestick`, `boxPlot`, `radar`, `polarArea`, `rangeBar`, `rangeArea` and `treemap`. The same union is used by the core and server variants. A typo in the string is a compile error in TypeScript, but a runtime error in plain JavaScript, so typed projects get the most value here.

## 8: What is the default chart type when you omit the type prop?

When `type` is missing, the wrapper uses `"line"`. The TypeScript type marks `type` as optional for that reason. In practice, always pass it explicitly. A chart that silently renders as a line when you meant a bar is easy to miss in code review, and passing the type keeps the intent visible next to the data.

## 9: How do width and height work, and what are their defaults?

For the default client component, `width` defaults to `"100%"` and `height` defaults to `"auto"`. Both accept a number (treated as pixels), a pixel string such as `"400px"`, or a percentage. With `height="auto"` ApexCharts picks a height from the chart's own settings, so set an explicit height whenever the layout depends on it. The server component has different defaults (400 and 300), which is a common source of mismatch when you move code between the two.

```tsx
<Chart
  type="line"
  series={series}
  options={options}
  width="100%"
  height={280}
/>
```

## 10: What does the chartRef prop do?

`chartRef` is a React ref object that the wrapper fills with the underlying ApexCharts instance after the chart mounts. You use it to call instance methods such as `updateSeries`, `updateOptions`, `appendData`, `toggleSeries` or `dataURI`. The wrapper sets `chartRef.current` to the new instance on mount and to `null` on unmount, so guard calls with optional chaining.

```tsx
import { useRef } from "react";
import type ApexCharts from "apexcharts";
import Chart from "react-apexcharts";

export default function ToggleChart() {
  const chartRef = useRef<ApexCharts | null>(null);
  const series = [{ name: "Revenue", data: [10, 20, 30] }];

  return (
    <>
      <button onClick={() => chartRef.current?.toggleSeries("Revenue")}>
        Toggle
      </button>
      <Chart chartRef={chartRef} type="line" series={series} />
    </>
  );
}
```

## 11: Why does passing ref to the component not give you the chart instance?

The component's `Props` type declares `ref?: never`, which tells TypeScript that `ref` is not an accepted prop. The wrapper renders its own container `div` and uses an internal ref to hold the chart, so a `ref` you pass is not connected to ApexCharts. The supported way to reach the instance is the `chartRef` prop. The same applies in React 19, where `ref` is a normal prop for function components, because the wrapper does not forward it.

## 12: What does the TypeScript Props type of the default export look like?

The default export is declared as a function that takes `Props` and returns a React element. `Props` lists `type`, `series`, `width`, `height`, `options` and `chartRef`, and it also has an index signature `[key: string]: any`. That index signature lets you pass DOM attributes such as `className` or `style`, but it also means TypeScript does not flag misspelled prop names. Check the names against the README, because a typo in `chartRef` will not produce a compile error.

## 13: Which element does the component render in the DOM?

The component renders a single `div` and attaches ApexCharts to it. ApexCharts then inserts the chart's SVG (or canvas) markup inside that `div`. Because the wrapper owns that element, you should not put other children inside the chart's container, and you should not try to change its inner markup with React.

## 14: Are extra props like className and style passed to the container div?

Yes. Any prop that is not one of `type`, `series`, `options`, `width`, `height` or `chartRef` (and not `ref`) is spread onto the container `div`. So `className`, `style`, `id` and `data-*` attributes all work, and they are how you position the chart in a layout. Note that `style` sets the container, not the chart's own size, which ApexCharts controls through `width` and `height`.

```tsx
<Chart
  type="area"
  series={series}
  options={options}
  className="rounded-lg shadow"
  style={{ minHeight: 240 }}
/>
```

## 15: How do you make a chart responsive to its container?

Give the chart a percentage width (the default) and make its parent a sized element, such as a grid cell with a set height. ApexCharts has a `chart.redrawOnParentResize` option that controls whether it redraws when the parent resizes, and you can set it explicitly to make the intent clear. If the chart still does not resize, check that the parent has a real height, because `height="auto"` depends on the chart's own sizing rules and not on the parent.

```tsx
<div style={{ height: 320 }}>
  <Chart type="bar" series={series} options={options} height="100%" />
</div>
```

## 16: What is the difference between a line chart and an area chart in this wrapper?

Both use the same axis-series shape: an array of `{ name, data }`. The difference is the `type` prop, which is `"line"` for stroke-only lines and `"area"` for a filled region under each line. The area chart also accepts the `fill` option in `options`, which controls gradients and opacity. Switching between them in code is a one-word change, so you can test which reads better with real data before committing.

## 17: How do you render a pie or donut chart, and what data shape does it need?

Pie and donut charts take a flat array of numbers as `series`, and the category names go in `options.labels`. The `donut` type is the same chart with a hole in the middle. The wrapper passes both through unchanged, so the only thing that differs is the `type` prop and optional donut settings.

```tsx
const options = { labels: ['Desktop', 'Mobile', 'Tablet'] }
const series = [44, 40, 16]

<Chart type="donut" series={series} options={options} width={380} />
```

## 18: How do you render a radial bar chart?

A radial bar chart uses the `radialBar` type with a flat array of percentages or numbers as `series`. Labels for each ring go in `options.labels`. The chart needs no axes, so `xaxis` settings are ignored. Keep the values within the scale you expect, because a value over 100 fills the ring past a full turn when the scale is set to percentages.

```tsx
const series = [76, 67, 61]
const options = { labels: ['Design', 'Build', 'Test'] }

<Chart type="radialBar" series={series} options={options} height={320} />
```

## 19: What data shape does a scatter chart need?

A scatter chart uses the axis-series shape, but each series `data` entry is a point. Each point is an `{ x, y }` object, or a two-item array `[x, y]`. The wrapper does not transform the points, so use whichever form your data already has. Scatter charts with many points are a common performance question, covered later in this file.

```tsx
const series = [
  { name: 'Group A', data: [{ x: 10, y: 20 }, { x: 15, y: 30 }] },
  { name: 'Group B', data: [[12, 18], [20, 25]] },
]

<Chart type="scatter" series={series} options={{ xaxis: { type: 'numeric' } }} />
```

## 20: How do you set a chart title and subtitle?

Set `title` and `subtitle` in the options object. Each takes `text` and optional `align`, `style` and `offsetY`. Keeping titles in options rather than in surrounding React markup means the title is part of the chart's SVG, so it is exported with the chart and kept in the right place when the chart resizes.

```tsx
const options: ApexOptions = {
  title: { text: "Monthly revenue", align: "left" },
  subtitle: { text: "USD, 2026", align: "left" },
};
```

## 21: How do you set the category labels on the x axis?

For category charts, set `xaxis.categories` to an array of labels. The number of categories should match the length of each series `data` array. If they do not match, the points are placed at the wrong positions. For time-based data, use `xaxis.type: 'datetime'` with timestamps in `data`, which is covered in the moderate section.

```tsx
const options: ApexOptions = {
  xaxis: { categories: ["Q1", "Q2", "Q3", "Q4"] },
};
```

## 22: How do you hide the toolbar?

Set `chart.toolbar.show` to `false`. The toolbar holds the download, zoom and pan buttons, so hiding it removes the export and zoom controls for users at the same time. Hide it only when those features are not needed, or provide your own export button.

```tsx
const options: ApexOptions = {
  chart: { toolbar: { show: false } },
};
```

## 23: How do you show or hide the legend?

The legend is controlled by `legend.show`. Its position is set with `legend.position` (for example `'top'` or `'bottom'`), and its alignment with `legend.horizontalAlign`. For a chart with a single series, hiding the legend is usually the right choice, because the title already says what the chart shows.

```tsx
const options: ApexOptions = {
  legend: { show: true, position: "bottom", horizontalAlign: "center" },
};
```

## 24: How do you set the colors of a chart?

Set the `colors` array in options. ApexCharts uses the colors in order for each series, and it repeats the array if there are more series than colors. You can also set colors per data point for bar and pie charts through `plotOptions`. Use colors with enough contrast for text and for color-blind users, because ApexCharts does not check contrast for you.

```tsx
const options: ApexOptions = {
  colors: ["#2563eb", "#16a34a", "#f59e0b"],
};
```

## 25: How do you turn animations off or change their speed?

Animations live under `chart.animations`. Set `enabled` to `false` to turn them off, or change `speed` (in milliseconds) to make them faster or slower. Many teams turn them off for dashboards that update every few seconds, because repeated animations make the data hard to read. Respect the user's motion preference by reading `window.matchMedia('(prefers-reduced-motion: reduce)')` in your own code and passing `enabled: false` when it matches.

```tsx
const options: ApexOptions = {
  chart: { animations: { enabled: true, speed: 400 } },
};
```

## 26: What does the chart id option do, and when do you need one?

`chart.id` gives the chart a string name. You need it when you call the static `ApexCharts.exec` helper, when you look a chart up with `ApexCharts.getChartByID`, or when charts must find each other by name. The id must be unique on the page. Without an id, ApexCharts generates one, which is fine when you use `chartRef` and never look the chart up by name.

```tsx
const options: ApexOptions = {
  chart: { id: "monthly-sales" },
};
```

## 27: How do you call an ApexCharts method by chart id?

Use the static `ApexCharts.exec(chartId, methodName, ...args)` method. It finds the chart with that id and calls the named instance method. This is useful from a component that does not hold a ref to the chart, such as a global filter bar. Import `ApexCharts` from the `apexcharts` package, which exposes the static methods.

```tsx
import ApexCharts from "apexcharts";

export function refreshSales(values: number[]) {
  ApexCharts.exec("monthly-sales", "updateSeries", [
    { name: "Sales", data: values },
  ]);
}
```

## 28: How do you make a stacked bar chart?

Set `chart.stacked` to `true` for a stacked chart, or use `plotOptions.bar` for layout settings on bar charts. Each series is stacked on top of the previous one, so the total height at each category equals the sum of the series values. Use `stackType: '100%'` when you want each stack to fill the full height and compare shares instead of totals.

```tsx
const series = [
  { name: 'Organic', data: [44, 55, 41] },
  { name: 'Paid', data: [13, 23, 20] },
]
const options: ApexOptions = {
  chart: { stacked: true },
  xaxis: { categories: ['Jan', 'Feb', 'Mar'] },
}

<Chart type="bar" series={series} options={options} />
```

## 29: How do you show values on the bars or points?

Set `dataLabels.enabled` to `true`. Labels are placed on each point and are useful for small charts where readers want exact values. On dense charts they become cluttered, so turn them off and rely on the tooltip. The labels inherit the chart's font, and you can change their style with `dataLabels.style`.

```tsx
const options: ApexOptions = {
  dataLabels: { enabled: true, style: { fontSize: "12px" } },
};
```

## 30: How do you name series so they show up in the legend and tooltip?

Each entry in the series array takes a `name` property. The name is what the legend shows and what the tooltip prints for each point. Give every series a short, readable name, because the name is also how users identify the series when they click the legend to toggle it.

```tsx
const series = [
  { name: "Current year", data: [30, 40, 45] },
  { name: "Last year", data: [20, 35, 38] },
];
```

## 31: How do you add a unit or suffix to y-axis labels?

Set `yaxis.labels.formatter` to a function that receives the value and returns a string. The function runs for every tick label, so keep it cheap. Format numbers with `Intl.NumberFormat` when you need thousands separators or currency, because it respects the user's locale when you pass one.

```tsx
const options: ApexOptions = {
  yaxis: {
    labels: {
      formatter: (value: number) => `${value.toFixed(0)} ms`,
    },
  },
};
```

## 32: How do you build a mixed chart with bars and a line?

Give each series its own `type` in the series array, and set the chart's `type` prop to the most common type. Each series entry can carry a `type` of `'column'`, `'line'` or `'area'`. This is the ApexCharts mixed chart pattern, and the wrapper passes the per-series types through unchanged. Put the line on the same y axis or a second one with `yaxis` arrays when the scales differ.

```tsx
const series = [
  { name: 'Revenue', type: 'column', data: [120, 140, 130] },
  { name: 'Margin %', type: 'line', data: [18, 21, 19] },
]
const options: ApexOptions = {
  xaxis: { categories: ['Q1', 'Q2', 'Q3'] },
  yaxis: [{ title: { text: 'Revenue' } }, { opposite: true, title: { text: 'Margin' } }],
}

<Chart type="line" series={series} options={options} />
```

## 33: What does height="auto" mean for layout, and when should you avoid it?

With `height="auto"` (the default), ApexCharts decides the chart's height from its own settings and the width it has. This works for a standalone chart but can make the layout jump when data or legend size changes. In a grid or flex layout, set an explicit height so surrounding elements stay put while data loads.

## 34: How do you render a heatmap, and what data shape does it use?

Use the `heatmap` type with an axis-series shape. Each series is a row, and each point in its `data` is a column value, so the series names become the y-axis labels. The colors come from a `colors` setting or from `plotOptions.heatmap.colorScale`. Keep the number of columns the same in every row, or the cells will not line up.

```tsx
const series = [
  { name: 'Mon', data: [10, 40, 25] },
  { name: 'Tue', data: [35, 5, 50] },
]
const options: ApexOptions = {
  xaxis: { categories: ['9am', '12pm', '3pm'] },
}

<Chart type="heatmap" series={series} options={options} />
```

## 35: How is candlestick data shaped?

A candlestick series is an array of points with `x` as a timestamp and `y` as an array of four values: open, high, low and close. The chart is intended for price or range data over time, so set the x axis to `datetime`. Keep the timestamps in order, because ApexCharts draws candles in the order they appear.

```tsx
const series = [{
  name: 'Price',
  data: [
    { x: new Date('2026-01-01').getTime(), y: [100, 110, 95, 105] },
    { x: new Date('2026-01-02').getTime(), y: [105, 112, 101, 108] },
  ],
}]
const options: ApexOptions = { xaxis: { type: 'datetime' } }

<Chart type="candlestick" series={series} options={options} />
```

## 36: How do you control the grid lines?

Use the `grid` options. `grid.show` turns the grid on or off, `grid.borderColor` sets the line color, and `grid.strokeDashArray` makes the lines dashed. Grid lines help readers compare values, but many dashboards hide the vertical lines and keep only the horizontal ones.

```tsx
const options: ApexOptions = {
  grid: {
    borderColor: "#e5e7eb",
    strokeDashArray: 4,
    xaxis: { lines: { show: false } },
  },
};
```

## 37: How do you set the chart background?

Set `chart.background` to a color string, or leave it unset to inherit the page background. Use `chart.foreColor` to set the default text color for labels and titles. Set both when you put a chart on a colored card, so the text stays readable against the background in both light and dark pages.

```tsx
const options: ApexOptions = {
  chart: { background: "#0f172a", foreColor: "#e2e8f0" },
};
```

## 38: How do you set the font used by the chart?

Set `chart.fontFamily` to a CSS font stack. ApexCharts uses the font for all text it draws, including labels, tooltips and the legend. The font must already be loaded on the page, for example through a stylesheet, because ApexCharts does not load fonts itself. Measure text with the same font you use in the rest of the app, or labels can overlap after the font loads.

```tsx
const options: ApexOptions = {
  chart: { fontFamily: "Inter, system-ui, sans-serif" },
};
```

## 39: How do you format the value shown in the tooltip?

Set `tooltip.y.formatter` to a function. It receives the value and the point's index, and returns the string to show. Use it for units, currency and percentages. Use `tooltip.x.formatter` to format the x value, for example a date label that differs from the axis label.

```tsx
const options: ApexOptions = {
  tooltip: {
    y: { formatter: (value: number) => `$${value.toLocaleString("en-US")}` },
  },
};
```

## 40: How do you make a horizontal bar chart?

Keep the type as `bar` and set `plotOptions.bar.horizontal` to `true`. The categories then run along the y axis, which suits long labels better than the vertical layout. The same series shape works for both orientations, so switching is a one-line option change.

```tsx
const options: ApexOptions = {
  plotOptions: { bar: { horizontal: true } },
  xaxis: { categories: ['Germany', 'France', 'Spain', 'Italy'] },
}

<Chart type="bar" series={series} options={options} />
```

## 41: How does the chart.type option relate to the type prop?

The component's `type` prop becomes `chart.type` in the options the wrapper creates. If you set `chart.type` in your own options, the wrapper merges your object with its own settings, so you should set the chart type in one place only. Use the prop, since the wrapper always passes it and the intent is visible in the component's JSX.

## 42: How do you set a fixed minimum and maximum on the y axis?

Set `yaxis.min` and `yaxis.max`. ApexCharts uses these values as the scale bounds and ignores the data outside them, which can hide values that exceed the limits. Set them only when the bounds have a real meaning, such as 0 to 100 for a percentage. For data that changes often, leave the bounds unset, because fixed limits can clip new values without any warning.

```tsx
const options: ApexOptions = {
  yaxis: { min: 0, max: 100, tickAmount: 5 },
};
```

## 43: How do you turn on dark mode for the chart?

Set `theme.mode` to `'dark'`, which switches the default palette and text colors. Pass the same mode from your app's theme state so the chart matches the page. If your app already uses a design system with its own tokens, check the Ignite UI section later in this file, because it handles theming in a different way.

```tsx
function DarkChart({ dark }: { dark: boolean }) {
  const options: ApexOptions = {
    theme: { mode: dark ? "dark" : "light" },
  };
  return <Chart type="line" series={series} options={options} />;
}
```

## 44: What is the difference between the default import and react-apexcharts/core?

The default import, `react-apexcharts`, loads the full ApexCharts client build with every chart type and feature included. The `react-apexcharts/core` entry loads only the core, and you import each chart type and feature you use from `apexcharts/<name>`. The core entry exists to reduce bundle size, and it trades convenience for explicit imports. Both entries take the same props, so switching later is mostly a matter of adding the imports.

## 45: What happens in the component lifecycle from mount to unmount?

On mount, the wrapper creates an ApexCharts instance in an effect, renders it, and keeps a reference. When `series`, `options`, `width` or `height` change, an effect compares the new values with the chart's current configuration and calls `updateSeries` or `updateOptions` only when something really changed. On unmount, the cleanup calls the instance's `destroy` method. Knowing this lifecycle explains most of the update and cleanup questions later in this file.

## 46: How do you display a datetime x axis with timestamps?

Set `xaxis.type` to `'datetime'` and pass each point as a timestamp in milliseconds, or as an `[x, y]` pair where `x` is a timestamp. ApexCharts then spaces the points by time and formats the ticks as dates. Use `xaxis.labels.datetimeUTC` to control whether ticks use UTC or the browser's local time zone, because mixing the two shifts points by a day near midnight.

```tsx
const series = [
  {
    name: "Signups",
    data: [
      [Date.UTC(2026, 0, 1), 12],
      [Date.UTC(2026, 0, 2), 18],
      [Date.UTC(2026, 0, 3), 15],
    ],
  },
];
const options: ApexOptions = {
  xaxis: { type: "datetime", labels: { datetimeUTC: true } },
};
```

## 47: How do you render an empty state when there is no data?

Check the data before you render the chart and show a placeholder instead. ApexCharts can render an empty axis, but that looks like a bug to users and does not explain why there is no data. Render a message or skeleton when the array is empty or every value is null.

```tsx
export function RevenueChart({ data }: { data: number[] }) {
  if (data.length === 0) {
    return <p role="status">No revenue data for this period.</p>;
  }
  return <Chart type="bar" series={[{ name: "Revenue", data }]} />;
}
```

## 48: How do you show one tooltip for all series at the same x value?

Set `tooltip.shared` to `true` on a chart where you want one tooltip that lists every series at the hovered x position. It makes comparison easier on line charts with several series. Set `tooltip.intersect` to `false` alongside it when you want the shared tooltip to appear anywhere along the x axis, not only over a point.

```tsx
const options: ApexOptions = {
  tooltip: { shared: true, intersect: false },
};
```

## 49: How do you use react-apexcharts with Vite and avoid two ApexCharts copies?

Vite can bundle ApexCharts twice when your code imports from both `react-apexcharts` and `apexcharts` in different ways, or when a dependency pulls in another copy. Two copies mean two sets of global state and possible duplicate behavior. The README recommends adding `resolve.dedupe: ['apexcharts']` to the Vite config so every import resolves to one copy.

```ts
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  resolve: { dedupe: ["apexcharts"] },
});
```

## 50: What is a common first mistake when a chart shows nothing?

The most common causes are a container with no height, a missing `series` value, and categories that do not match the data length. A chart with `height="auto"` inside an element with zero height renders nothing visible. Check the element in the browser inspector first, then confirm that `series` is an array of objects for an axis chart or an array of numbers for a pie. In development, a console warning from ApexCharts usually names the problem.

# Moderate Questions (51-100)

## 51: How do you update chart data from React state?

Store the series in state, or derive it from state, and pass it to the `series` prop. When the value changes, the wrapper detects the change and calls `updateSeries` on the existing chart, so the chart is not destroyed and recreated. Replacing the whole array with new values is the expected pattern, and you do not need a ref for it.

```tsx
"use client";
import { useState } from "react";
import Chart from "react-apexcharts";

export function LiveSales() {
  const [data, setData] = useState([30, 40, 35]);

  return (
    <>
      <button onClick={() => setData((prev) => prev.map((v) => v + 5))}>
        Add 5
      </button>
      <Chart
        type="bar"
        series={[{ name: "Sales", data }]}
        options={{
          chart: { id: "sales" },
          xaxis: { categories: ["A", "B", "C"] },
        }}
      />
    </>
  );
}
```

Note that the `options` object here is created on every render. That works, because the wrapper compares the content and not the identity, but it is wasteful, and a later question covers how to avoid it.

## 52: How do you update one nested option without losing the others?

Create a new object at each level you change, using spread syntax. The README shows the same rule: update the outermost property even when only a nested value changes. If you mutate the existing object in place, the wrapper keeps a reference to the previous options object and compares against the same object, so it sees no change and skips the update.

```tsx
const [options, setOptions] = useState<ApexOptions>({
  xaxis: { categories: ["A", "B"], labels: { rotate: 0 } },
});

// Correct: new objects at each level that changed
setOptions((prev) => ({
  ...prev,
  xaxis: { ...prev.xaxis, categories: ["X1", "X2", "X3"] },
}));

// Wrong: mutates the object the wrapper is holding, so no update runs
// options.xaxis!.categories = ['X1', 'X2', 'X3']
```

## 53: What happens if you pass a new options object with the same content?

The wrapper compares the new options with the previous ones by content, using a recursive equality check, so a new object with identical plain values (strings, numbers, arrays, nested objects) does not trigger an update. That makes it safe to recreate the object on each render. The check has one important exception: functions are compared by identity. A formatter or event handler written inline is a new function on every render, so the options count as changed and `updateOptions` runs on every render. Memoize options that contain functions (see the next questions).

## 54: How does the wrapper decide between updateSeries and updateOptions?

On each update, the wrapper checks three things: whether `series` differs from the chart's current series, whether `options` differs from the previous options, and whether `width` or `height` changed. If only the series changed, it calls `updateSeries`. If options or size changed, it calls `updateOptions`, and it includes the series in that call only when the series changed as well. This split means that a data change does not reapply the whole options tree.

## 55: How do width and height changes reach the chart?

Changes to the `width` or `height` props are part of the update check, so a change triggers `updateOptions` with the new chart size. The wrapper passes the size through the chart options rather than resizing the DOM itself. If you need the chart to follow its container without prop changes, rely on the chart's own resize handling described earlier, and reserve prop-driven sizes for fixed layouts.

## 56: How do you keep options stable with useMemo?

Wrap the options object in `useMemo` with a dependency array listing the values it reads. While the dependencies do not change, the object keeps the same identity, so the wrapper's update effect does not re-run and inline functions are not recreated. This matters most when the options contain formatters or handlers, because functions are compared by identity. Add it when profiling or the update log shows the chart updating on every render.

```tsx
import { useMemo } from "react";
import type { ApexOptions } from "apexcharts";

function useSalesOptions(currency: string, categories: string[]) {
  return useMemo<ApexOptions>(
    () => ({
      chart: { id: "sales" },
      xaxis: { categories },
      tooltip: { y: { formatter: (v: number) => `${currency} ${v}` } },
    }),
    [currency, categories],
  );
}
```

## 57: How do you call updateSeries or appendData through chartRef?

Once the chart has mounted, `chartRef.current` holds the ApexCharts instance, so you can call its methods directly. Use these calls for changes that do not fit the declarative pattern, such as appending a point without replacing the array. Guard for `null`, because the ref is empty before mount and after unmount.

```tsx
const chartRef = useRef<ApexCharts | null>(null);

function addPoint(value: number) {
  chartRef.current?.appendData([{ data: [value] }]);
}

<Chart chartRef={chartRef} type="line" series={series} options={options} />;
```

## 58: How does ApexCharts.exec differ from chartRef, and when do you choose each?

`chartRef` gives you the instance of one chart that a component renders, so use it inside that component. `ApexCharts.exec` finds a chart by its `chart.id` from anywhere on the page, so it suits a filter bar or a global action that must reach a chart it does not render. The downside of `exec` is that the id is a string, so a typo fails silently, and a missing chart does nothing. Prefer `chartRef` for local control and reserve `exec` for cross-component calls.

## 59: How do you listen to chart events through options?

Put handlers under `chart.events` in the options object. Each handler is a function named after the event, such as `click`, `dataPointSelection` or `mounted`, and ApexCharts calls it with the event, the chart context and a config object. The handlers are part of the options, so a handler written inline is a new function each render and triggers an options update. Keep handlers stable with `useMemo` or `useCallback`, as the next questions show.

```tsx
const options: ApexOptions = {
  chart: {
    events: {
      click: (_event, _chartContext, config) => {
        console.log("clicked series", config.seriesIndex);
      },
    },
  },
};
```

## 60: Which chart events exist, and when does mounted fire?

The `chart.events` option includes `beforeMount`, `mounted`, `updated`, `animationEnd`, `mouseMove`, `mouseLeave`, `click`, `xAxisLabelClick`, `legendClick`, `markerClick`, `selection`, `dataPointSelection`, `dataPointMouseEnter`, `dataPointMouseLeave`, `beforeZoom`, `beforeResetZoom`, `zoomed` and `scrolled`, among others that the type file lists. The `mounted` event fires after the chart first renders, and `updated` fires after each update. Use `mounted` for work that needs the rendered DOM, such as measuring labels.

## 61: How do you respond to a click on a data point?

Use the `dataPointSelection` event. The handler receives the config object with `seriesIndex` and `dataPointIndex`, which identify the point. Look up your own record with those indexes, instead of trusting the position of the label text, because labels can be formatted or truncated. Store the selected record in React state so the rest of the page can react.

```tsx
"use client";
import { useState } from "react";
import type { ApexOptions } from "apexcharts";
import Chart from "react-apexcharts";

const rows = [
  { id: "jan", label: "Jan", value: 30 },
  { id: "feb", label: "Feb", value: 42 },
];

export function ClickableBars() {
  const [picked, setPicked] = useState<string | null>(null);
  const options: ApexOptions = {
    xaxis: { categories: rows.map((r) => r.label) },
    chart: {
      events: {
        dataPointSelection: (_e, _ctx, config) => {
          if (config) setPicked(rows[config.dataPointIndex].id);
        },
      },
    },
  };

  return (
    <>
      <Chart
        type="bar"
        series={[{ name: "Value", data: rows.map((r) => r.value) }]}
        options={options}
      />
      <p>Selected: {picked ?? "none"}</p>
    </>
  );
}
```

## 62: How do you keep event handlers fresh without updating the chart on every render?

A handler that reads React state needs the latest value, but a handler recreated on each render makes the chart update on each render. Store the latest value in a ref, and give the chart a handler that reads the ref. The handler's identity stays the same, so the options stay stable, and the handler still sees current state.

```tsx
const selectedRef = useRef(selectedId);
selectedRef.current = selectedId;

const options = useMemo<ApexOptions>(
  () => ({
    chart: {
      events: {
        click: () => console.log("current selection", selectedRef.current),
      },
    },
  }),
  [],
);
```

## 63: How do you show a loading state while data is fetched?

Render a skeleton or spinner in the same space the chart will occupy, and render the chart only when the data is ready. Keeping the container size fixed while loading prevents layout shift when the chart appears. Mounting the chart with an empty series and then filling it later works too, but the first render then shows an empty axis that users may read as a real result.

```tsx
export function RevenueCard({
  data,
  loading,
}: {
  data?: number[];
  loading: boolean;
}) {
  return (
    <div style={{ height: 300 }}>
      {loading || !data ? (
        <div aria-busy="true" className="skeleton" style={{ height: "100%" }} />
      ) : (
        <Chart type="bar" series={[{ name: "Revenue", data }]} height={300} />
      )}
    </div>
  );
}
```

## 64: How do you stream live data into a chart every second?

Keep the streamed values in state and append each new point, then pass the updated series. For frequent updates, turn animations off, because a new animation every second makes the chart hard to read. Clean up the timer in the effect's return function so it stops when the component unmounts.

```tsx
"use client";
import { useEffect, useState } from "react";
import Chart from "react-apexcharts";

export function LiveLatency() {
  const [points, setPoints] = useState<number[]>([]);

  useEffect(() => {
    const id = setInterval(() => {
      setPoints((prev) => [
        ...prev.slice(-59),
        Math.round(80 + Math.random() * 40),
      ]);
    }, 1000);
    return () => clearInterval(id);
  }, []);

  return (
    <Chart
      type="line"
      series={[{ name: "ms", data: points }]}
      options={{
        chart: { animations: { enabled: false } },
        xaxis: { type: "numeric" },
      }}
    />
  );
}
```

## 65: How do you keep a sliding window of points on a streaming chart?

Trim the array on each update so it holds a fixed number of points, as the example in the previous question does with `slice(-59)`. A fixed window keeps the chart's work constant over time. Without a limit, the array grows for the life of the page, and every update redraws more points, which eventually slows the browser.

## 66: How do you export a chart as a PNG from code?

Call `dataURI()` on the chart instance. It returns a promise that resolves to an object with `imgURI` (a data URL) or `blob`, depending on the environment. Use it from a button handler that holds `chartRef`, and pass a `scale` value when you need a sharper image for print.

```tsx
async function download(chart: ApexCharts | null) {
  if (!chart) return;
  const result = await chart.dataURI({ scale: 2 });
  const href =
    "imgURI" in result ? result.imgURI : URL.createObjectURL(result.blob);
  const a = document.createElement("a");
  a.href = href;
  a.download = "chart.png";
  a.click();
}
```

## 67: How do you render a custom tooltip?

Set `tooltip.custom` to a function that returns the markup for the tooltip. The function receives the series and data point indexes, which you use to read the value from your data. Return a string of HTML, or a DOM element. Because the return value becomes the tooltip's HTML, the next question about escaping is important whenever the content comes from data.

```tsx
const options: ApexOptions = {
  tooltip: {
    custom: ({ series, seriesIndex, dataPointIndex, w }) => {
      const label = w.globals.labels[dataPointIndex];
      const value = series[seriesIndex][dataPointIndex];
      return `<div class="tip"><strong>${label}</strong><span>${value}</span></div>`;
    },
  },
};
```

## 68: Why is HTML in tooltips and labels a security concern?

When a tooltip returns a string, ApexCharts inserts it as HTML. If any part of that string comes from user input, from an API response or from a CMS, an attacker can inject script or markup, which is cross-site scripting. Labels and titles can also receive HTML from data in some cases. Escape every dynamic value before you put it into the string, or return a DOM element built with `textContent`, which never parses HTML.

```tsx
function escapeHtml(value: string) {
  return value
    .replaceAll("&", "&amp;")
    .replaceAll("<", "&lt;")
    .replaceAll(">", "&gt;")
    .replaceAll('"', "&quot;")
    .replaceAll("'", "&#39;");
}

const options: ApexOptions = {
  tooltip: {
    custom: ({ seriesIndex, dataPointIndex, w }) => {
      const name = escapeHtml(String(w.globals.seriesNames[seriesIndex]));
      return `<div>${name}</div>`;
    },
  },
};
```

## 69: How do you pass a Content Security Policy nonce to ApexCharts?

Set `chart.nonce` to the nonce your CSP uses for inline styles. ApexCharts injects a style element for its own styles, and a strict policy blocks that element unless the nonce matches. Generate the nonce on the server for each request and pass it into the page, so the value changes per response. If you cannot share a nonce, set `chart.injectStyleSheet` to `false` and link the ApexCharts stylesheet from your own build, as the README asks when that option is off.

```tsx
const options: ApexOptions = {
  chart: { nonce: cspNonce },
};
```

## 70: How do you test a react-apexcharts component with Vitest?

Render the component in jsdom with Testing Library, then check the props or the DOM it produces. ApexCharts measures the DOM and draws SVG, which jsdom does not fully support, so many tests check the wrapper's contract rather than the pixels. Assert that the container exists, and that the options and series you passed are the ones the chart received.

```tsx
import { render } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import Chart from "react-apexcharts";

vi.mock("apexcharts/client", () => {
  const ApexCharts = vi.fn(function (this: any) {
    this.render = vi.fn().mockResolvedValue(this);
    this.destroy = vi.fn();
    this.updateSeries = vi.fn();
    this.updateOptions = vi.fn();
    this.w = { config: { series: [] } };
    this.opts = { chart: { height: 300, width: "100%" } };
  });
  return { default: ApexCharts };
});

describe("Chart", () => {
  it("renders a container", () => {
    const { container } = render(<Chart type="bar" series={[]} options={{}} />);
    expect(container.firstChild).toBeInstanceOf(HTMLDivElement);
  });
});
```

## 71: How do you mock ApexCharts in unit tests?

Mock the module the wrapper imports, which is `apexcharts/client` for the default entry, and not the `apexcharts` package itself, because the wrapper never imports it. Provide the methods your tests use: `render`, `destroy`, `updateSeries`, `updateOptions` and `w`. Mock `apexcharts/ssr` for server-rendering tests, and `apexcharts/core` for the core entry. Keep the mock small, so that tests fail when a real change is missed.

## 72: How do you assert that an update reached the chart?

Re-render the component with new props, then check the mock's `updateSeries` or `updateOptions` calls. Because the wrapper decides between the two calls by comparing the new values with the old ones, a test should cover both paths: a series change should call `updateSeries`, and an options change should call `updateOptions`. A test that checks only the DOM can pass even when the chart never updated.

```tsx
const { rerender } = render(
  <Chart type="line" series={[{ name: "a", data: [1] }]} />,
);
rerender(<Chart type="line" series={[{ name: "a", data: [1, 2] }]} />);
// assert on the mocked instance: updateSeries was called once
```

## 73: What goes wrong when a chart sits in a hidden tab?

ApexCharts measures its container when it renders. A chart inside an element with `display: none`, or in a tab that starts hidden, measures zero width and draws incorrectly, often as a flat or empty chart. When the tab becomes visible, the chart does not always redraw on its own. Mount the chart only when the tab is active, or call `updateOptions` or `render` again after the tab opens.

```tsx
function Tabs({ active }: { active: "sales" | "traffic" }) {
  return active === "sales" ? <Chart type="bar" series={salesSeries} /> : null;
}
```

## 74: How do you combine zoom and selection with React state?

Use the `selection` and `zoomed` events to read the new range, and store it in state. Keep the state as the source of truth for the visible window, and pass the range back into `xaxis.min` and `xaxis.max` when you need it to survive a re-render. Otherwise a parent update can reset the zoom, because the options object has changed.

```tsx
const [range, setRange] = useState<{ min: number; max: number } | null>(null);

const options: ApexOptions = {
  chart: {
    zoom: { enabled: true },
    events: {
      zoomed: (_ctx, { xaxis }) => setRange({ min: xaxis.min, max: xaxis.max }),
    },
  },
  xaxis: range ? { min: range.min, max: range.max } : undefined,
};
```

## 75: How do you add annotations driven by React state?

Keep the annotations in state as a list, and map that list into `annotations.yaxis` or `annotations.xaxis` in the options. Each annotation takes a value and a label. When the list changes, the options update and the annotations redraw. Do not add annotations by calling DOM methods on the chart, because the next options update removes them.

```tsx
const thresholds = [{ y: 50, label: "Target" }];

const options: ApexOptions = {
  annotations: {
    yaxis: thresholds.map((t) => ({
      y: t.y,
      borderColor: "#ef4444",
      label: { text: t.label },
    })),
  },
};
```

## 76: How do you size a chart inside a flex or grid layout?

Give the chart's parent a definite size, and let the chart fill it with `height="100%"`. In a grid, set the row height or use `minmax(0, 1fr)` so the grid item can shrink below its content size. Without `minWidth: 0` on a flex child, a wide chart can push the layout wider than the viewport, because the chart's minimum width is taken from its content.

```tsx
<div
  style={{
    display: "grid",
    gridTemplateColumns: "minmax(0, 1fr) minmax(0, 1fr)",
    gap: 16,
  }}
>
  <div style={{ height: 280, minWidth: 0 }}>
    <Chart type="line" series={series} height="100%" />
  </div>
  <div style={{ height: 280, minWidth: 0 }}>
    <Chart type="bar" series={series} height="100%" />
  </div>
</div>
```

## 77: How do you use the Ignite UI add-on?

Import `apexcharts/features/ignite-ui` once, before the first chart renders, typically in the root layout or the entry file. The add-on makes charts follow the Ignite UI theme tokens for palette, text, gridlines and tooltips. It is free and needs no license key. Without the import, the `--ig-*` tokens are ignored and there is no error, so a missing import shows up as default colors rather than as a failure.

```tsx
// app entry, before any chart renders
import "apexcharts/features/ignite-ui";
```

## 78: How do you refresh chart colors after a runtime theme change?

ApexCharts reads theme tokens on every render, but it does not notice when a stylesheet is swapped. After the new stylesheet has loaded, call `refreshTokens()` on the chart instance. You can call it through `chartRef`, or with `ApexCharts.exec` and the chart id. Call it from the stylesheet's load handler rather than right after you insert the link, or it reads the old values.

```tsx
const chartRef = useRef<ApexCharts | null>(null);

function onThemeLoaded() {
  chartRef.current?.refreshTokens();
}

<Chart chartRef={chartRef} type="bar" series={series} />;
```

## 79: How do you use the core entry point with explicit chart-type imports?

Import the wrapper from `react-apexcharts/core`, then import the chart types and features your charts use from `apexcharts/<name>`. Each side-effect import registers its type with ApexCharts. This pattern needs `apexcharts` 5.10.1 or later, the version the wrapper's peer range asks for.

```tsx
import Chart from "react-apexcharts/core";
import "apexcharts/bar";
import "apexcharts/line";
import "apexcharts/features/legend";
import "apexcharts/features/toolbar";

export function Revenue() {
  return <Chart type="bar" series={[{ name: "Revenue", data: [4, 6, 5] }]} />;
}
```

## 80: What happens if you forget to import a chart type in the core entry?

The chart fails to render that type, because ApexCharts does not include its code. Depending on the type, you may see an empty container or a console error, and the failure can appear only in production, where a missing import is easy to overlook. Add a test or a build-time check that renders each type you ship, so a removed import fails in CI rather than in front of users.

## 81: How do you measure whether the core entry actually saves bundle size?

Build the app twice, once with the default import and once with the core import plus the types you use, and compare the output with a bundle analyzer. The saving depends on how many chart types you used before, so a dashboard with one line and one bar chart gains more than one that uses every type. Measure the gzipped size of your own build, not the size of a package in isolation.

## 82: How do you reuse a chart in a memoized list of cards?

Wrap the card in `React.memo` so it re-renders only when its props change, and pass stable options. If the options are built inside the card, each card recreates them on every parent render. Build the options in a hook that memoizes them by the card's inputs, and keep the series as a prop so the card does not compute data it does not need.

```tsx
import { memo, useMemo } from "react";
import type { ApexOptions } from "apexcharts";
import Chart from "react-apexcharts";

export const MetricCard = memo(function MetricCard({
  title,
  data,
}: {
  title: string;
  data: number[];
}) {
  const options = useMemo<ApexOptions>(
    () => ({ title: { text: title } }),
    [title],
  );
  return (
    <Chart
      type="area"
      series={[{ name: title, data }]}
      options={options}
      height={180}
    />
  );
});
```

## 83: How do you forward a chartRef through a reusable component in React 19?

In React 19, function components receive `ref` as a normal prop, so you can accept a `chartRef` prop and pass it to the chart. Because the wrapper uses `chartRef` as its own prop name, your reusable component should use the same name, which keeps the mapping obvious. Use `useImperativeHandle` only when you want to expose a smaller API than the raw ApexCharts instance.

```tsx
import type { RefObject } from "react";
import type ApexCharts from "apexcharts";
import type { ApexOptions } from "apexcharts";
import Chart from "react-apexcharts";

export function SalesChart({
  chartRef,
  series,
}: {
  chartRef: RefObject<ApexCharts | null>;
  series: ApexOptions["series"];
}) {
  return <Chart chartRef={chartRef} type="bar" series={series} />;
}
```

## 84: How do you link two charts so zoom and tooltips stay in step?

Give both charts the same `chart.group` name. ApexCharts then propagates updates, such as zoom and tooltip position, between charts in the same group. Use `chart.group` for charts that share an x axis, such as revenue and orders over the same months, and do not group charts with unrelated scales.

```tsx
const sharedGroup = "sales-overview";

const revenueOptions: ApexOptions = {
  chart: { id: "revenue", group: sharedGroup },
};
const ordersOptions: ApexOptions = {
  chart: { id: "orders", group: sharedGroup },
};
```

## 85: Does React StrictMode cause problems with react-apexcharts?

In development, StrictMode mounts, unmounts and re-mounts each component once to find effects that do not clean up. The wrapper destroys the chart on the cleanup and creates a new one on the re-mount, so the page ends with one chart. The effect of this is a short flicker in development only. If you see two charts, check for a manual `new ApexCharts` call in your own code, which the wrapper does not clean up.

## 86: How do you format numbers and dates for a specific locale?

Register a locale with `chart.locales` and set `chart.defaultLocale` to its code. The locale object gives ApexCharts the month names, the toolbar labels and the decimal and thousands separators it uses. Choose the locale from the user's setting, not from the browser by default, so a chart matches the rest of the page.

```tsx
import type { ApexOptions } from "apexcharts";

const deLocale = {
  name: "de",
  options: {
    months: [
      "Januar",
      "Februar",
      "März",
      "April",
      "Mai",
      "Juni",
      "Juli",
      "August",
      "September",
      "Oktober",
      "November",
      "Dezember",
    ],
    shortMonths: [
      "Jan",
      "Feb",
      "Mär",
      "Apr",
      "Mai",
      "Jun",
      "Jul",
      "Aug",
      "Sep",
      "Okt",
      "Nov",
      "Dez",
    ],
    days: [
      "Sonntag",
      "Montag",
      "Dienstag",
      "Mittwoch",
      "Donnerstag",
      "Freitag",
      "Samstag",
    ],
    shortDays: ["So", "Mo", "Di", "Mi", "Do", "Fr", "Sa"],
    toolbar: {
      exportToSVG: "SVG herunterladen",
      exportToPNG: "PNG herunterladen",
      exportToCSV: "CSV herunterladen",
      menu: "Menü",
      reset: "Zurücksetzen",
      zoomIn: "Vergrößern",
      zoomOut: "Verkleinern",
      selection: "Auswahl",
      pan: "Verschieben",
    },
  },
};

const options: ApexOptions = {
  chart: { locales: [deLocale], defaultLocale: "de" },
};
```

## 87: How do you show gaps for null values in a line chart?

Pass `null` for missing points, and ApexCharts leaves a gap in the line instead of dropping to zero. Set `stroke.curve` to a smooth or straight style and keep the same number of points as categories. Avoid using `0` as a stand-in for missing data, because a drop to zero is a real value on the chart.

```tsx
const series = [{ name: "Latency", data: [120, null, 135, 128, null, 140] }];
const options: ApexOptions = {
  xaxis: { categories: ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat"] },
  stroke: { curve: "smooth" },
};
```

## 88: How do you put a total in the center of a donut chart?

Set `plotOptions.pie.donut.labels` with a `total` entry. Turn on `show`, and give `total.label` and a `formatter` that returns the text, which receives the series so you can compute the sum. The center label is part of the chart's own SVG, so it resizes with the chart.

```tsx
const series = [44, 55, 41]
const options: ApexOptions = {
  labels: ['Desktop', 'Mobile', 'Tablet'],
  plotOptions: {
    pie: {
      donut: {
        labels: {
          show: true,
          total: {
            show: true,
            label: 'Total',
            formatter: (w) => w.globals.seriesTotals.reduce((a: number, b: number) => a + b, 0).toString(),
          },
        },
      },
    },
  },
}

<Chart type="donut" series={series} options={options} />
```

## 89: How do you set up a radar chart?

Use the `radar` type with an axis-series shape. Each series is drawn as one polygon, and the categories are the spokes. Set `xaxis.categories` for the spoke labels, and keep the same number of values per series as categories. Radar charts read best with three to eight spokes, because more spokes make the shapes hard to compare.

```tsx
const series = [
  { name: 'Team A', data: [80, 50, 60, 70, 40] },
  { name: 'Team B', data: [60, 70, 40, 65, 80] },
]
const options: ApexOptions = {
  xaxis: { categories: ['Speed', 'Power', 'Range', 'Agility', 'Stamina'] },
}

<Chart type="radar" series={series} options={options} />
```

## 90: How do you render a treemap?

Use the `treemap` type with a series that holds an array of `{ x, y }` items, where `x` is the label and `y` is the size. The chart sizes each tile by `y`. Treemaps suit a few hundred items at most, because each tile needs a label and a hit area that users must be able to read and click.

```tsx
const series = [{
  data: [
    { x: 'Search', y: 42 },
    { x: 'Direct', y: 27 },
    { x: 'Social', y: 18 },
    { x: 'Email', y: 13 },
  ],
}]

<Chart type="treemap" series={series} height={320} />
```

## 91: How do you render a range bar chart for a timeline?

Use the `rangeBar` type with each series point as `{ x, y: [start, end] }`. The `y` pair is the start and end of the bar, and the category label goes in `x`. Set `xaxis.type` to `'datetime'` when the bounds are timestamps, which lets ApexCharts format the ticks as dates.

```tsx
const series = [{
  name: 'Planning',
  data: [{
    x: 'Design',
    y: [Date.UTC(2026, 0, 1), Date.UTC(2026, 0, 10)],
  }],
}]
const options: ApexOptions = { xaxis: { type: 'datetime' } }

<Chart type="rangeBar" series={series} options={options} />
```

## 92: How do you render a box plot?

Use the `boxPlot` type with each point's `y` as an array of five values in order: minimum, first quartile, median, third quartile and maximum. Put the category in `x`. The order matters, because ApexCharts draws the box from the second and fourth values, so a swapped order produces a box that does not match the data.

```tsx
const series = [{
  name: 'Response time',
  data: [
    { x: 'API', y: [12, 18, 24, 31, 45] },
    { x: 'Web', y: [20, 26, 33, 41, 60] },
  ],
}]

<Chart type="boxPlot" series={series} />
```

## 93: How do you handle a failed data fetch in a chart component?

Catch the error where the data is loaded and render an error message in place of the chart. Keep the container size the same so the page does not shift. Show a retry button that refetches, and do not pass partial or undefined series to the chart, because a bad value can throw inside ApexCharts and leave the container empty.

```tsx
export function RevenueChart({
  state,
  retry,
}: {
  state: { status: "error" | "ok"; data?: number[] };
  retry: () => void;
}) {
  if (state.status === "error" || !state.data) {
    return (
      <div role="alert" style={{ height: 300 }}>
        <p>Revenue data could not load.</p>
        <button onClick={retry}>Try again</button>
      </div>
    );
  }
  return (
    <Chart
      type="bar"
      series={[{ name: "Revenue", data: state.data }]}
      height={300}
    />
  );
}
```

## 94: How do you keep chart colors consistent across many charts?

Define one palette in a shared module and import it into every chart's options. Map each category name to a fixed color rather than relying on the series order, because the order changes when a filter removes a series. A stable mapping keeps the same product in the same color on every page.

```tsx
export const brandColors: Record<string, string> = {
  Web: "#2563eb",
  Mobile: "#16a34a",
  Desktop: "#f59e0b",
};

export function colorsFor(names: string[]) {
  return names.map((name) => brandColors[name] ?? "#94a3b8");
}
```

## 95: How do you configure the color scale of a heatmap?

Set `plotOptions.heatmap.colorScale.ranges` to an array of ranges, each with `from`, `to`, `name` and `color`. ApexCharts maps each cell to the range that contains its value. Ranges that cover all possible values avoid cells with no color, and a legend shows the ranges to the reader.

```tsx
const options: ApexOptions = {
  plotOptions: {
    heatmap: {
      colorScale: {
        ranges: [
          { from: 0, to: 20, name: "Low", color: "#dbeafe" },
          { from: 21, to: 60, name: "Mid", color: "#60a5fa" },
          { from: 61, to: 100, name: "High", color: "#1d4ed8" },
        ],
      },
    },
  },
};
```

## 96: What do the redraw and animate parameters of updateOptions do?

`updateOptions` takes a second argument `redraw`, which, when `true`, draws the chart from scratch instead of animating from the previous paths. The third argument `animate` controls whether the change animates. Use `redraw` when a change alters the chart's structure, such as switching from stacked to grouped bars, because the animation between the two layouts can look wrong. Pass these through `chartRef`, since the wrapper calls `updateOptions` itself with its own arguments.

```tsx
chartRef.current?.updateOptions({ chart: { stacked: false } }, true, false);
```

## 97: How do you sort categories without breaking the data mapping?

Sort the rows, not the arrays separately. Build one array of rows, sort it, and derive the categories and each series' data from the sorted rows. Sorting the categories and the data as two separate arrays puts the values under the wrong labels as soon as the sort order differs from the original.

```tsx
const rows = [
  { label: "C", value: 5 },
  { label: "A", value: 9 },
  { label: "B", value: 2 },
];
const sorted = [...rows].sort((a, b) => b.value - a.value);

const options: ApexOptions = {
  xaxis: { categories: sorted.map((r) => r.label) },
};
const series = [{ name: "Value", data: sorted.map((r) => r.value) }];
```

## 98: How do you toggle a series from a button outside the chart?

Call `toggleSeries` with the series name through `chartRef`. The method flips the visibility of that series and returns the new state, so you can update your own button label from the return value. Calling it directly avoids the legend, which is useful when the control lives in a filter bar.

```tsx
const chartRef = useRef<ApexCharts | null>(null);
const [visible, setVisible] = useState(true);

function toggle() {
  const shown = chartRef.current?.toggleSeries("Revenue") ?? visible;
  setVisible(shown);
}

<>
  <button onClick={toggle}>{visible ? "Hide revenue" : "Show revenue"}</button>
  <Chart chartRef={chartRef} type="line" series={series} />
</>;
```

## 99: How do you write a typed, reusable chart component?

Accept your own narrow props, such as `values` and `labels`, and build the `ApexOptions` and series inside the component. Callers then cannot pass arbitrary options, and the component's contract is easy to test. Export the props type from the same file, so every caller gets the same checks.

```tsx
import type { ApexOptions } from "apexcharts";
import Chart from "react-apexcharts";

export interface MiniBarProps {
  title: string;
  labels: string[];
  values: number[];
  height?: number;
}

export function MiniBar({ title, labels, values, height = 220 }: MiniBarProps) {
  const options: ApexOptions = {
    title: { text: title },
    xaxis: { categories: labels },
    chart: { toolbar: { show: false } },
  };
  return (
    <Chart
      type="bar"
      series={[{ name: title, data: values }]}
      options={options}
      height={height}
    />
  );
}
```

## 100: How do you render a sparkline with no axes or chrome?

Set `chart.sparkline.enabled` to `true` and hide the toolbar, the legend and the grid. A sparkline shows the trend in a small space, such as a table cell, and it needs no labels. Give it a small height so it reads as a line of text rather than a chart.

```tsx
const options: ApexOptions = {
  chart: { sparkline: { enabled: true }, toolbar: { show: false } },
  tooltip: { enabled: true },
}

<Chart type="line" series={[{ name: 'Trend', data: [4, 6, 5, 8, 7, 9] }]} options={options} height={40} width={120} />
```

# Advanced Questions (101-150)

## 101: How does the wrapper's mount effect create and destroy the chart?

The default client component creates a container ref and runs an effect with an empty dependency list, so it runs once after mount. The effect constructs an ApexCharts instance on the container with the initial series and options, calls `render()`, and stores the instance in a ref, which is the user's `chartRef` if one was passed. The effect's cleanup calls `destroy()` inside a try block and sets the ref to `null`. Because the cleanup runs on unmount and before any re-run, the wrapper never leaves a stale chart attached to a removed element.

## 102: Why does the mount effect use an empty dependency array?

An empty dependency array means the chart is created once per mounted component, not once per render. Recreating an ApexCharts instance is expensive, because it rebuilds the DOM, the measurements and the animations, so the wrapper keeps the instance and updates it instead. The other effect handles every later change. The trade-off is that `type` is not part of the update check. Changing only the `type` prop does nothing to a live chart, so when the type changes, give the chart a `key` and let React remount it.

```tsx
<Chart key={chartType} type={chartType} series={series} options={options} />
```

## 103: How does the update effect decide what to change, and what are its limits?

The update effect re-runs when the `options`, `series`, `width` or `height` references change. It compares the new series with the chart's current series by content, and compares the new options with the previous options object by content. It also compares width and height with the chart's configured size. The options comparison runs against the previous options object the wrapper holds, so mutating that object in place hides a change. Treat props as immutable and the wrapper behaves predictably.

## 104: How does the deep comparison handle circular references and functions?

The content comparison keeps a set of visited objects, so circular references do not recurse forever. When it sees an object it has already visited, it treats the pair as equal, which can hide a real change inside a cyclic structure. Functions are not objects in this comparison, so two function values are equal only when they are the same reference. The practical rule is to keep options as plain data plus stable function references, and to avoid passing a chart instance or DOM node inside options.

## 105: How does the wrapper pass the remaining props to the container?

The wrapper removes its own props, such as `type`, `series`, `options`, `width`, `height`, `chartRef` and `ref`, from the rest of the props object. It then spreads the remaining props onto the container `div`. That is why `className`, `style`, `id` and `aria-*` attributes reach the DOM. A typo in a prop name is not an error, because the prop simply lands on the `div` as an unknown attribute, which React may warn about.

## 106: Why does the default client entry import apexcharts/client instead of apexcharts?

The `apexcharts` package exports several builds through conditional exports, and the `client` subpath points to the browser build without the server-only code. The wrapper imports that subpath explicitly, so the chart code works in a browser and the wrapper does not depend on which condition the bundler picks for the root `apexcharts` import. If you import ApexCharts yourself in a client component, import the same build to avoid loading two copies.

## 107: What does the node export condition of the apexcharts package mean for SSR?

The root export of `apexcharts` has a `node` condition that points to the SSR build, and a `browser` condition that points to the full client build. When a server runtime resolves `apexcharts`, it gets the SSR build, which can render charts to markup but cannot run the browser-only code. This is why a server component can import from `react-apexcharts/server` safely, and why a client-only import of `apexcharts` inside a server module can fail or pull the wrong build.

## 108: How does the server component render a chart?

The `react-apexcharts/server` default export is an async function. It takes the same `type`, `series`, `options`, `width` and `height` props, calls the SSR build of ApexCharts to produce the chart's SVG markup, and returns a `div` that holds that markup through `dangerouslySetInnerHTML`. Because it runs on the server, it sends finished SVG to the browser with no chart JavaScript in the client bundle for that chart. It does not attach events, tooltips or animations, which the client chart provides after hydration.

```tsx
// app/reports/page.tsx (Server Component)
import Chart from "react-apexcharts/server";

export default async function ReportsPage() {
  const series = [{ name: "Visits", data: [120, 140, 130] }];
  return (
    <Chart
      type="bar"
      series={series}
      options={{ xaxis: { categories: ["A", "B", "C"] } }}
      width={600}
      height={300}
    />
  );
}
```

## 109: What defaults does the server component use, and why do they matter?

The server component defaults to a width of 400 and a height of 300 when you omit them, while the client component defaults to `"100%"` and `"auto"`. The server markup has a fixed size from the start, so the layout reserves space before the JavaScript loads. If you rely on the client defaults in the server component, the pre-rendered size and the client size can differ, which shows up as a jump on hydration. Pass explicit width and height to both.

## 110: How does the server component handle a rendering error?

The server component wraps the SSR render in a try and catch. If the render throws, it returns a `div` with a fallback paragraph that says the chart could not render, rather than failing the whole page. That keeps the rest of the page available, but it also hides the error from users, so log the underlying error on the server in your own wrapper if you need to act on it.

## 111: What does the hydrate component do?

The `react-apexcharts/hydrate` default export is a client component. It renders a container `div`, and in an effect it calls the SSR hydration method of ApexCharts on that div, which attaches the interactive chart to the existing markup. It guards the call so that it runs once per container, and it passes `clientOptions` to the hydration to add or override settings that only make sense in the browser, such as animations. The component is a client component, so it needs the `'use client'` directive in Next.js.

## 112: Why does the hydrate component depend on clientOptions identity?

The hydrate component's effect lists `clientOptions` as a dependency. When the identity changes, the cleanup destroys the hydrated chart and sets the guard back to `null`, and then the effect hydrates again. An object literal written inline in a component is a new object on every render, so the chart would be destroyed and rehydrated on every render. Memoize `clientOptions`, or define it at module scope when it has no dependencies.

```tsx
"use client";
import Hydrate from "react-apexcharts/hydrate";

const clientOptions = { chart: { animations: { enabled: true, speed: 800 } } };

export default function ChartHydrate() {
  return <Hydrate className="reports-chart" clientOptions={clientOptions} />;
}
```

## 113: How do you combine the server component and the hydrate component in Next.js App Router?

Render the server component from a Server Component page, so the SVG is in the first HTML response. Then render a small client component that uses the hydrate component, and place it where the chart's interactivity is needed. The package README shows both pieces side by side. I could not run this layout in a browser here, so check the README's example in the installed package against your own page before you rely on the exact arrangement of the two elements.

```tsx
// app/dashboard/page.tsx (Server Component)
import Chart from "react-apexcharts/server";
import ChartHydrate from "./ChartHydrate";

export default async function DashboardPage() {
  const series = [{ data: [30, 40, 35] }];
  const options = {
    chart: { type: "bar" as const },
    xaxis: { categories: ["A", "B", "C"] },
  };
  return (
    <div>
      <Chart
        type="bar"
        series={series}
        options={options}
        width={500}
        height={300}
      />
      <ChartHydrate />
    </div>
  );
}
```

## 114: What causes a hydration mismatch with ApexCharts, and how do you avoid it?

A mismatch happens when the markup the server produced differs from what the client expects, for example when the server and client use different series, a different width, or data that changes between requests. Pass the same series and options to both sides, from the same source, and pass explicit sizes. Avoid reading `window`, the viewport or the current time when you build the options on the server, because those values differ between the two renders.

## 115: How do you use react-apexcharts in the Pages Router?

The Pages Router has no Server Components, so the chart is a client component. Pages still render on the server, and the chart is created inside an effect, so the server output is only an empty container that the browser fills in later. Load the chart with `next/dynamic` and `ssr: false` when that empty placeholder causes layout trouble, which skips the server render for that component and reserves nothing in the HTML.

```tsx
// pages/reports.tsx
import dynamic from "next/dynamic";

const Chart = dynamic(() => import("react-apexcharts"), { ssr: false });

export default function Reports() {
  return (
    <Chart
      type="bar"
      series={[{ name: "Sales", data: [1, 2, 3] }]}
      height={300}
    />
  );
}
```

## 116: What do react-apexcharts/core/server and core/hydrate add?

These two entries are the tree-shakable counterparts of the server and hydrate components. They import the core ApexCharts build, so only the chart types and features you import explicitly end up in the bundle. The same rule applies as with the core client entry: import each type you use from `apexcharts/<name>` in the server or client module that renders it, or the SSR output is missing that chart type.

```tsx
import Chart from "react-apexcharts/core/server";
import "apexcharts/bar";

export default async function Page() {
  return (
    <Chart type="bar" series={[{ data: [1, 2, 3] }]} width={400} height={240} />
  );
}
```

## 117: How do you keep the server bundle small for a chart-heavy page?

Server components do not ship JavaScript to the browser, so the SSR build's cost is on the server, not in the client bundle. The client bundle is the concern for interactive charts, and there the core entry and explicit type imports help most. For pages with many static charts, render them all as server components and hydrate only the few that need interaction, so the client bundle grows only for those.

## 118: How do you render charts from data loaded in a Server Component?

Fetch or query the data inside the Server Component, shape it into the series and options the chart needs, and pass them down as props. Do the shaping on the server, not in the browser, because the server holds the database credentials and can send only the final numbers. The chart component itself needs no data access, which keeps the database code out of the client bundle.

```tsx
import Chart from "react-apexcharts/server";
import { getMonthlyRevenue } from "@/lib/revenue"; // server-only helper

type Row = { month: string; total: number };

export default async function RevenuePage() {
  const rows: Row[] = await getMonthlyRevenue();
  return (
    <Chart
      type="bar"
      series={[{ name: "Revenue", data: rows.map((r) => r.total) }]}
      options={{ xaxis: { categories: rows.map((r) => r.month) } }}
      width={640}
      height={320}
    />
  );
}
```

## 119: How do percentage widths behave during server rendering?

The server component needs a concrete width to produce its SVG, so a percentage width does not resize the markup on the server. Give the server component a pixel width that matches the layout, and let the client component take over the responsive size after hydration. If the pixel width is far from the real container width, the chart jumps when the client takes over, so match them as closely as the layout allows.

## 120: How do you handle a chart in a React 19 transition or Suspense boundary?

Wrap a filter change that updates `series` in `startTransition`, so React treats the update as non-urgent and keeps typing and clicks responsive. The old chart stays on screen until the new data is ready. ApexCharts redraws in the effect after the commit, so a very large redraw still blocks the main thread, and the transition does not make the redraw itself cheaper. Give any Suspense fallback around the chart the same height as the chart, so the page does not shift.

## 121: How do you avoid layout shift when a hydrated chart replaces server markup?

Reserve the chart's space with a fixed height on a wrapping element, and use the same height in the server component and in the client options. The hydrated chart then fills the space the server markup already occupies. Animations on hydration can also move elements, so set `clientOptions.chart.animations.enabled` deliberately instead of accepting the default.

## 122: What is the risk of two charts sharing the same chart id?

`ApexCharts.exec` and `getChartByID` find a chart by its id, and when two charts share an id, the lookup returns only one of them. Calls meant for the second chart then update the first, and the bug looks random because the order of rendering decides which one is found. Generate ids from a stable prop, such as the report slug, or use `useId` for the chart's id when the same component renders more than once.

```tsx
import { useId } from "react";
import Chart from "react-apexcharts";

export function UniqueChart({
  series,
}: {
  series: { name: string; data: number[] }[];
}) {
  const id = useId();
  return <Chart type="line" series={series} options={{ chart: { id } }} />;
}
```

## 123: What happens to the chart when the component unmounts during an animation?

The cleanup calls `destroy()`, which tears down the chart, removes its DOM and releases the listeners ApexCharts attached. The wrapper wraps the call in a try block, so an error inside `destroy()` does not stop the rest of React's unmount work. If your own code holds a timer or subscription that updates the chart, clear it in your own cleanup, because the wrapper cannot know about it.

## 124: How do you handle a chart error thrown in a callback?

Errors thrown inside a formatter or an event handler run in ApexCharts' code, outside React's render, so an error boundary does not reliably catch them. Catch them inside the callback with a try and catch, and log or report them there. Wrap the whole chart in an error boundary as well, to catch errors that happen during React's render, such as a bad prop.

```tsx
const options: ApexOptions = {
  tooltip: {
    y: {
      formatter: (value: number) => {
        try {
          return value.toFixed(2);
        } catch (error) {
          reportError(error);
          return String(value);
        }
      },
    },
  },
};
```

## 125: How do you wrap a chart in an error boundary?

Write a class component with `getDerivedStateFromError` and `componentDidCatch`, since React still requires a class for error boundaries. Render a fallback when the child throws during render, and reset the state when the data changes so the chart can try again. Pair the boundary with the callback try and catch from the previous question, because the two cover different failures.

```tsx
import { Component, type ReactNode } from "react";

export class ChartBoundary extends Component<
  { children: ReactNode },
  { failed: boolean }
> {
  state = { failed: false };

  static getDerivedStateFromError() {
    return { failed: true };
  }

  render() {
    if (this.state.failed)
      return <p role="alert">This chart could not be shown.</p>;
    return this.props.children;
  }
}
```

## 126: How do you handle high-frequency updates without the chart falling behind?

Limit how often the data changes on screen. Batch incoming messages into a single state update per animation frame or per second, and disable animations for the streaming chart. A chart that receives an update for every message can queue redraws faster than it can paint, and the UI slows down. Keep the data in a ref or a store, and push a snapshot to React state on a timer.

```tsx
const buffer = useRef<number[]>([]);
const [series, setSeries] = useState<number[]>([]);

useEffect(() => {
  const id = setInterval(() => {
    setSeries(buffer.current.slice(-120));
  }, 500);
  return () => clearInterval(id);
}, []);
```

## 127: When should you switch ApexCharts to the canvas renderer?

SVG keeps every point as a DOM node, which gets heavy with thousands of points. ApexCharts has a `chart.renderer` option that accepts `'svg'`, `'canvas'` or `'auto'`, and a `rendererThreshold` setting. Canvas suits large point counts, where the DOM cost dominates, but it gives up SVG's crisp scaling and per-element styling. Measure with your real data before switching. The canvas renderer ships as an opt-in module, `apexcharts/features/renderer-canvas`, which you import before the chart renders.

```tsx
import type { ApexOptions } from "apexcharts";
import "apexcharts/features/renderer-canvas";

const options: ApexOptions = {
  chart: { renderer: "auto", rendererThreshold: 5000 },
};
```

## 128: How do you profile a slow chart in a React app?

Separate React's cost from ApexCharts' cost. React DevTools' Profiler shows how often the component renders and which props changed, which catches a parent that re-renders the chart needlessly. The browser's Performance panel shows the time spent in the chart's drawing code. If React is the cost, memoize options and series. If drawing is the cost, reduce the point count, disable animations or switch the renderer.

## 129: How do you make a chart accessible to screen readers?

Give the chart a text name. The wrapper spreads extra props onto its container, so you can pass `role="img"` and an `aria-label` that states the main finding, for example "Revenue rose from 40 to 90 between January and June." An SVG chart without a name is announced as a graphic with no meaning. Keep the label short, and put the detail in a table, as the next question shows.

```tsx
<Chart
  type="line"
  series={series}
  options={options}
  role="img"
  aria-label="Revenue rose from 40 to 90 between January and June"
/>
```

## 130: How do you give screen reader users the underlying data?

Render the same data as a table next to the chart, or below it behind a disclosure control. Charts convey patterns to sighted users, but a screen reader user needs the values, and a table gives them every value in an order they can navigate. Generate the table from the same array that feeds the chart, so the two cannot disagree.

```tsx
export function AccessibleSales({
  labels,
  values,
}: {
  labels: string[];
  values: number[];
}) {
  return (
    <figure>
      <Chart
        type="bar"
        series={[{ name: "Sales", data: values }]}
        options={{ xaxis: { categories: labels } }}
      />
      <figcaption>
        <details>
          <summary>View data as a table</summary>
          <table>
            <thead>
              <tr>
                <th>Month</th>
                <th>Sales</th>
              </tr>
            </thead>
            <tbody>
              {labels.map((label, i) => (
                <tr key={label}>
                  <td>{label}</td>
                  <td>{values[i]}</td>
                </tr>
              ))}
            </tbody>
          </table>
        </details>
      </figcaption>
    </figure>
  );
}
```

## 131: How do you test chart accessibility in CI?

Run an automated accessibility checker such as axe-core against the rendered page, and fail the build on serious violations. Automated checks catch missing names and low contrast on the labels, but they cannot judge whether a chart is understandable, so keep the data-table pattern in your review checklist. Run the check in a real browser when you can, because jsdom does not draw the SVG that the checker inspects.

## 132: How do you let users export a chart?

The toolbar has an export menu, and `chart.toolbar.export` configures it. For your own export button, call `dataURI` on the instance, which returns an image you can download. Decide which formats your users need before you keep the built-in menu, because it exports whatever the chart currently shows, and your own button gives you control over the file name and size.

## 133: How do you turn animations off for updates while keeping them on for the first render?

Keep `chart.animations.enabled` on in the options, so the first render animates. For updates you want without animation, call the instance method yourself through `chartRef`, because the wrapper's own update calls use its default animation setting. Use this for dashboards where the first load should animate and the live updates should not.

```tsx
chartRef.current?.updateSeries([{ name: "Load", data: nextValues }], false);
```

## 134: What is the ApexCharts license model?

ApexCharts uses a dual-license model. A free Community license covers individuals, non-profits, educators and small organizations whose annual revenue, operating budget, funding or equivalent resources are under $2 million USD. Organizations at or above that threshold need a paid license. The react-apexcharts package's LICENSE file carries the same terms, and installing the package means you agree to the license that applies to you.

## 135: Does a React app need a paid license if the company is small?

A company under the $2 million threshold qualifies for the Community license when it uses ApexCharts for its own purposes. The threshold counts the parent company and affiliates under common control, so a small startup inside a larger group may not qualify. Check your own figures against the license text before you rely on it, because the answer depends on the whole group, not only the team that builds the app.

## 136: How does embedding a chart in a product differ from an internal dashboard?

Internal use, client work and deploying an application to its users fall under the Commercial license tiers, which need a paid plan above the threshold. Embedding ApexCharts in a product that other people use as a platform needs the OEM license, whatever the company's size. Redistributing the library in toolkits or SDKs, or licensing the same product to several customers, also needs the OEM license. Read the terms for your exact case, since a SaaS dashboard that serves many customers may fall into the OEM category.

## 137: Where do you set the license key in a React app?

Call the static `ApexCharts.setLicense(key)` once, before any premium chart renders, usually in the app's entry file or a module that loads first. For a single chart, set `chart.license` in its options, which overrides the global key for that chart. The key runs in the browser, so anyone can read it from the bundle. Treat it as a configuration value supplied at build time, not as a secret.

```tsx
import ApexCharts from "apexcharts";

// Vite exposes build-time variables through import.meta.env
ApexCharts.setLicense(import.meta.env.VITE_APEXCHARTS_LICENSE ?? "");
```

## 138: What happens to premium chart features without a license key?

Premium features still work without a valid key, but the chart shows an "APEXCHARTS" trial watermark. The features listed as premium include Trellis, Storyboard, Linked Views, Highlight Filter, Ink, Measure, Context Menu, Perspectives and Rewind, along with the Unit and Raincloud chart types. The watermark is a visible signal, so check the license before a demo or a release, not after.

## 139: How do you import premium chart types and features?

Premium types and features ship in the same package as opt-in modules. Import the module for the type or feature you need, such as `apexcharts/unit` for the Unit chart or `apexcharts/features/trellis` for small multiples, and set the license key as well. The default bundle leaves these modules out, so a premium chart can work in one build and not another when the import is missing from the entry that builds for production. The wrapper's TypeScript `Props` type also omits some newer types, such as `unit`, so a cast may be needed for those.

```tsx
import "apexcharts/unit";
import Chart from "react-apexcharts/core";

// The Props type in react-apexcharts 2.2.1 does not list "unit", so the
// type prop needs a cast. Check the type definitions of your installed version.
const unitType = "unit" as unknown as "bar";

<Chart type={unitType} series={unitSeries} height={300} />;
```

## 140: How does the Ignite UI theme fit into the precedence of colors?

The Ignite UI add-on ranks below your explicit options. The README lists the order as explicit options, then the chart's own CSS variables, then `--apx-*` tokens, then a named theme or palette, then `--ig-*` tokens, then the defaults. A color you set in options always wins, so the add-on only changes colors you have not set. Use `theme: { designSystem: false }` on one chart to switch the add-on off for that chart.

## 141: What changed across the 2.x line of react-apexcharts?

Version 2.0.0 added server rendering with the `react-apexcharts/server` and `react-apexcharts/hydrate` entries for Next.js App Router. Version 2.1.0 added the `react-apexcharts/core` entry for tree-shaking, which requires the newer apexcharts range. The package's README documents these, and the default import still works for existing client code. Read the README of the exact version you install, because the peer range is the authoritative compatibility rule.

## 142: How should you upgrade apexcharts without breaking the wrapper?

Upgrade react-apexcharts and apexcharts together, then check that the installed apexcharts satisfies the wrapper's peer range. Run the chart tests and visually check one chart of each type you use, because a minor ApexCharts release can change default styles. Pin the version in the lock file, and upgrade in a branch so the visual diff can be reviewed before release.

## 143: When should you choose a different chart library than ApexCharts?

Choose a library that fits the chart types and scale you need. Recharts is a good fit when you want components that compose with React's rendering model. Highcharts, Apache ECharts and Chart.js are strong options when you need a large set of chart types or a specific feature. ApexCharts fits dashboards that need many common chart types with a simple configuration, and it is a good default when its license terms match your organization.

## 144: When is react-apexcharts the wrong tool?

It is a poor fit when you need very large interactive datasets that a canvas or WebGL library handles better, geographic maps, or a chart that must be driven by React's state on every frame. The wrapper uses ApexCharts' imperative updates, so a chart that changes many times a second is harder to reason about than a component built natively in React. It is also not the right choice when the license terms rule it out.

## 145: How do you write a typed options builder for many charts?

Write a function that takes your domain data and returns `ApexOptions`, and keep the shared defaults in one place. Each chart then reads its options from that builder, which gives every chart the same title, colors and toolbar settings. Typing the return value as `ApexOptions` catches a typo in a key at compile time.

```tsx
import type { ApexOptions } from "apexcharts";

export function baseOptions(overrides: ApexOptions = {}): ApexOptions {
  return {
    chart: { toolbar: { show: false }, fontFamily: "Inter, sans-serif" },
    colors: ["#2563eb", "#16a34a", "#f59e0b"],
    ...overrides,
  };
}
```

## 146: How do you type series for the different chart families?

Use `ApexOptions['series']` for the prop type, and narrow it with a helper for each family. An axis chart needs an array of `{ name, data }`, a non-axis chart needs an array of numbers, and a scatter or range chart needs points. Separate types for each family make a mismatch between the chart type and the series shape an error in your code, rather than a broken chart at runtime.

```tsx
type AxisSeries = { name: string; data: number[] }[];
type PieSeries = number[];

function axisSeries(rows: { label: string; value: number }[]): AxisSeries {
  return [{ name: "Value", data: rows.map((r) => r.value) }];
}

function pieSeries(rows: { label: string; value: number }[]): PieSeries {
  return rows.map((r) => r.value);
}
```

## 147: How do you handle many charts on a single dashboard?

Mount only the charts that are visible, and load the rest when they scroll into view or when their tab opens. Each chart has a cost in DOM and in memory, so twenty charts at once can slow the page. Give each chart a unique id, use one shared palette, and avoid updating all of them when one filter changes.

## 148: How do you export a chart from an SSR app safely?

The `dataURI` method needs a rendered browser chart, so run the export in a client component, usually from a click handler. Do not call it from a Server Component or an API route, which have no mounted chart instance. If the server must produce an image, render it with a separate headless browser, and be aware that this is a different pipeline from the client export.

## 149: What is a checklist for a chart that does not update after a state change?

Work through the causes in order. First, confirm the state change reaches the component, with a log in the render. Second, check that the `options` object was not mutated in place, because the wrapper compares against the object it already holds and sees no change. Third, check that the change is not in `type` alone, since `type` is not part of the update check. Finally, check the container: a zero-height parent makes a correct update look like no change. If the chart updates too often instead, look for inline functions, which the update check treats as changed on every render.

## 150: How would you design the data flow for a dashboard of twenty charts with a shared filter?

Keep the filter in one place, such as a URL query or a store, and derive each chart's data from it with a memoized selector. Each chart receives only the series and options it needs, built with a shared builder so the styling is consistent. Use `chart.group` for charts that share an x axis, give every chart a unique id, and mount the charts that are off screen lazily. When a filter changes, every chart gets new data through its props, so there is one source of truth and no chart holds its own copy of the filter state.
