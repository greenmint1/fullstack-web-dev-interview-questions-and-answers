# react-plotly.js Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 interview questions and answers about react-plotly.js: 50 easy, 50 moderate and 50 advanced. The answers target react-plotly.js 4.1.0 with plotly.js 4.4.0 and React 19, and they note what changed in v3 and v4. The focus is the React wrapper, while the chart types and attributes belong to plotly.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is react-plotly.js and how does it relate to plotly.js?](#1-what-is-react-plotlyjs-and-how-does-it-relate-to-plotlyjs)
- [2: How do you install react-plotly.js for a React project?](#2-how-do-you-install-react-plotlyjs-for-a-react-project)
- [3: Why is plotly.js a peer dependency of react-plotly.js?](#3-why-is-plotlyjs-a-peer-dependency-of-react-plotlyjs)
- [4: What is the smallest working example with the Plot component?](#4-what-is-the-smallest-working-example-with-the-plot-component)
- [5: What shape does the data prop expect?](#5-what-shape-does-the-data-prop-expect)
- [6: What does the layout prop control?](#6-what-does-the-layout-prop-control)
- [7: What does the config prop control?](#7-what-does-the-config-prop-control)
- [8: What is the frames prop used for?](#8-what-is-the-frames-prop-used-for)
- [9: What DOM element does Plot render, and what is its default style?](#9-what-dom-element-does-plot-render-and-what-is-its-default-style)
- [10: How do you set the size of a plot?](#10-how-do-you-set-the-size-of-a-plot)
- [11: What do the className, style and divId props do?](#11-what-do-the-classname-style-and-divid-props-do)
- [12: What does the debug prop do?](#12-what-does-the-debug-prop-do)
- [13: What does a ref on Plot give you?](#13-what-does-a-ref-on-plot-give-you)
- [14: What does the onInitialized callback receive?](#14-what-does-the-oninitialized-callback-receive)
- [15: What does onUpdate fire on?](#15-what-does-onupdate-fire-on)
- [16: What does onPurge do?](#16-what-does-onpurge-do)
- [17: How do you handle errors with onError?](#17-how-do-you-handle-errors-with-onerror)
- [18: How do you attach a click handler to a data point?](#18-how-do-you-attach-a-click-handler-to-a-data-point)
- [19: What does the onHover event payload contain?](#19-what-does-the-onhover-event-payload-contain)
- [20: How do you read the zoom range from onRelayout?](#20-how-do-you-read-the-zoom-range-from-onrelayout)
- [21: What does useResizeHandler do?](#21-what-does-useresizehandler-do)
- [22: What is the revision prop for?](#22-what-is-the-revision-prop-for)
- [23: Why does mutating the data array in place not redraw the chart?](#23-why-does-mutating-the-data-array-in-place-not-redraw-the-chart)
- [24: Which React versions does react-plotly.js support?](#24-which-react-versions-does-react-plotlyjs-support)
- [25: Which TypeScript types does react-plotly.js export?](#25-which-typescript-types-does-react-plotlyjs-export)
- [26: What does the react-plotly.js/factory entry point export?](#26-what-does-the-react-plotlyjsfactory-entry-point-export)
- [27: Which license do react-plotly.js and plotly.js use?](#27-which-license-do-react-plotlyjs-and-plotlyjs-use)
- [28: How do you make a bar chart with a title and axis labels?](#28-how-do-you-make-a-bar-chart-with-a-title-and-axis-labels)
- [29: How do you make a scatter plot with lines and markers?](#29-how-do-you-make-a-scatter-plot-with-lines-and-markers)
- [30: How do you draw a pie chart with Plot?](#30-how-do-you-draw-a-pie-chart-with-plot)
- [31: How do you show more than one trace on the same plot?](#31-how-do-you-show-more-than-one-trace-on-the-same-plot)
- [32: How do you hide the legend and place it at a chosen position?](#32-how-do-you-hide-the-legend-and-place-it-at-a-chosen-position)
- [33: How do you turn off the mode bar and the logo with config?](#33-how-do-you-turn-off-the-mode-bar-and-the-logo-with-config)
- [34: How do you make a plot with a dark background?](#34-how-do-you-make-a-plot-with-a-dark-background)
- [35: How do you change the chart when a React state value changes?](#35-how-do-you-change-the-chart-when-a-react-state-value-changes)
- [36: How do you show a loading state while data is fetched?](#36-how-do-you-show-a-loading-state-while-data-is-fetched)
- [37: How do you give a trace a name that shows in the legend and in hover text?](#37-how-do-you-give-a-trace-a-name-that-shows-in-the-legend-and-in-hover-text)
- [38: How do you use the TypeScript Data and Layout types with Plot?](#38-how-do-you-use-the-typescript-data-and-layout-types-with-plot)
- [39: How do you use Plot in a Next.js App Router component?](#39-how-do-you-use-plot-in-a-nextjs-app-router-component)
- [40: How do you set the axis ranges by hand?](#40-how-do-you-set-the-axis-ranges-by-hand)
- [41: How do you use the autosize layout option?](#41-how-do-you-use-the-autosize-layout-option)
- [42: How do you draw a histogram from raw numbers?](#42-how-do-you-draw-a-histogram-from-raw-numbers)
- [43: How do you draw a heatmap from a two-dimensional array?](#43-how-do-you-draw-a-heatmap-from-a-two-dimensional-array)
- [44: How do you react to a legend click?](#44-how-do-you-react-to-a-legend-click)
- [45: How do you read the points inside a box selection?](#45-how-do-you-read-the-points-inside-a-box-selection)
- [46: How do you force a chart to remount from scratch?](#46-how-do-you-force-a-chart-to-remount-from-scratch)
- [47: How do you add a border, padding or shadow around the chart?](#47-how-do-you-add-a-border-padding-or-shadow-around-the-chart)
- [48: What does the onAfterPlot event tell you?](#48-what-does-the-onafterplot-event-tell-you)
- [49: How do you read the current state of the chart after the user has interacted with it?](#49-how-do-you-read-the-current-state-of-the-chart-after-the-user-has-interacted-with-it)
- [50: How do you export a chart as a PNG from a button?](#50-how-do-you-export-a-chart-as-a-png-from-a-button)

### Moderate Questions (51-100)

- [51: How does the Plot component decide whether to call Plotly.react?](#51-how-does-the-plot-component-decide-whether-to-call-plotlyreact)
- [52: How do you keep the chart in sync with immutable state updates?](#52-how-do-you-keep-the-chart-in-sync-with-immutable-state-updates)
- [53: How do you use useMemo with the data and layout props?](#53-how-do-you-use-usememo-with-the-data-and-layout-props)
- [54: How do you use revision when you mutate data in place?](#54-how-do-you-use-revision-when-you-mutate-data-in-place)
- [55: What is layout.datarevision and when is it used?](#55-what-is-layoutdatarevision-and-when-is-it-used)
- [56: How do you keep zoom and pan when the parent re-renders?](#56-how-do-you-keep-zoom-and-pan-when-the-parent-re-renders)
- [57: How do you keep the zoom in React state with onRelayout?](#57-how-do-you-keep-the-zoom-in-react-state-with-onrelayout)
- [58: How do you sync the zoom of two charts?](#58-how-do-you-sync-the-zoom-of-two-charts)
- [59: How do you use onRelayouting without flooding state updates?](#59-how-do-you-use-onrelayouting-without-flooding-state-updates)
- [60: How do you build a hover panel driven by React state?](#60-how-do-you-build-a-hover-panel-driven-by-react-state)
- [61: How do you read selected points with onSelected and onDeselect?](#61-how-do-you-read-selected-points-with-onselected-and-ondeselect)
- [62: How do you cross-filter a dashboard with click events?](#62-how-do-you-cross-filter-a-dashboard-with-click-events)
- [63: How do you hide and show traces from your own UI?](#63-how-do-you-hide-and-show-traces-from-your-own-ui)
- [64: How do you use clickanywhere and hoveranywhere?](#64-how-do-you-use-clickanywhere-and-hoveranywhere)
- [65: How do you make a plot fill its container responsively?](#65-how-do-you-make-a-plot-fill-its-container-responsively)
- [66: How do you resize a plot when its container changes but the window does not?](#66-how-do-you-resize-a-plot-when-its-container-changes-but-the-window-does-not)
- [67: How do you handle a plot inside a hidden tab or a display none container?](#67-how-do-you-handle-a-plot-inside-a-hidden-tab-or-a-display-none-container)
- [68: How do you update traces imperatively with Plotly.restyle through the ref?](#68-how-do-you-update-traces-imperatively-with-plotlyrestyle-through-the-ref)
- [69: How do you update layout imperatively with Plotly.relayout?](#69-how-do-you-update-layout-imperatively-with-plotlyrelayout)
- [70: How do you append live data with Plotly.extendTraces?](#70-how-do-you-append-live-data-with-plotlyextendtraces)
- [71: How do you play animation frames with frames and Plotly.animate?](#71-how-do-you-play-animation-frames-with-frames-and-plotlyanimate)
- [72: How do you export the chart with Plotly.toImage?](#72-how-do-you-export-the-chart-with-plotlytoimage)
- [73: How do you change the filename and format of the mode bar download?](#73-how-do-you-change-the-filename-and-format-of-the-mode-bar-download)
- [74: How do you use a custom plotly.js partial bundle with the factory?](#74-how-do-you-use-a-custom-plotlyjs-partial-bundle-with-the-factory)
- [75: Which partial bundles does plotly.js ship?](#75-which-partial-bundles-does-plotlyjs-ship)
- [76: How big is the full plotly.js bundle, and why does it matter?](#76-how-big-is-the-full-plotlyjs-bundle-and-why-does-it-matter)
- [77: How do you load plotly.js from a CDN with the factory?](#77-how-do-you-load-plotlyjs-from-a-cdn-with-the-factory)
- [78: How do you type the Plotly object passed to createPlotlyComponent?](#78-how-do-you-type-the-plotly-object-passed-to-createplotlycomponent)
- [79: How do you type the chart's data with the plotly.js types?](#79-how-do-you-type-the-charts-data-with-the-plotlyjs-types)
- [80: How do you unit test a component that renders Plot with Jest or Vitest?](#80-how-do-you-unit-test-a-component-that-renders-plot-with-jest-or-vitest)
- [81: How do you test an onClick handler on a chart?](#81-how-do-you-test-an-onclick-handler-on-a-chart)
- [82: How do you check the data the component sends to Plot?](#82-how-do-you-check-the-data-the-component-sends-to-plot)
- [83: How do you test the real chart rendering in a browser?](#83-how-do-you-test-the-real-chart-rendering-in-a-browser)
- [84: How do you set colors per trace and per point?](#84-how-do-you-set-colors-per-trace-and-per-point)
- [85: How do you format hover text with hovertemplate?](#85-how-do-you-format-hover-text-with-hovertemplate)
- [86: How do you add annotations and shapes from React state?](#86-how-do-you-add-annotations-and-shapes-from-react-state)
- [87: How do you draw a secondary y axis?](#87-how-do-you-draw-a-secondary-y-axis)
- [88: How do you put an axis on a log scale?](#88-how-do-you-put-an-axis-on-a-log-scale)
- [89: How do you show a time series with a date axis?](#89-how-do-you-show-a-time-series-with-a-date-axis)
- [90: How do you make the chart accessible to screen readers?](#90-how-do-you-make-the-chart-accessible-to-screen-readers)
- [91: How do you give the same data in a table for accessibility?](#91-how-do-you-give-the-same-data-in-a-table-for-accessibility)
- [92: How do you keep chart colors consistent with the app theme?](#92-how-do-you-keep-chart-colors-consistent-with-the-app-theme)
- [93: How do you switch the chart between light and dark mode?](#93-how-do-you-switch-the-chart-between-light-and-dark-mode)
- [94: How do you code-split the chart so it loads only where it is used?](#94-how-do-you-code-split-the-chart-so-it-loads-only-where-it-is-used)
- [95: How do you show a fallback when the chart fails?](#95-how-do-you-show-a-fallback-when-the-chart-fails)
- [96: How do you handle an empty or missing dataset?](#96-how-do-you-handle-an-empty-or-missing-dataset)
- [97: Does Plot work under React StrictMode?](#97-does-plot-work-under-react-strictmode)
- [98: How do you load chart data with TanStack Query?](#98-how-do-you-load-chart-data-with-tanstack-query)
- [99: How do you format axis tick labels as currency or percent?](#99-how-do-you-format-axis-tick-labels-as-currency-or-percent)
- [100: When should you pick a lighter React chart library instead?](#100-when-should-you-pick-a-lighter-react-chart-library-instead)

### Advanced Questions (101-150)

- [101: How does the wrapper avoid racing Plotly.react calls?](#101-how-does-the-wrapper-avoid-racing-plotlyreact-calls)
- [102: What does onError miss, and how do you surface failed Plotly.react calls?](#102-what-does-onerror-miss-and-how-do-you-surface-failed-plotlyreact-calls)
- [103: What does it mean that the wrapper may mutate data and layout?](#103-what-does-it-mean-that-the-wrapper-may-mutate-data-and-layout)
- [104: How should you handle that mutation warning in state and memoization?](#104-how-should-you-handle-that-mutation-warning-in-state-and-memoization)
- [105: What does the component clean up on unmount?](#105-what-does-the-component-clean-up-on-unmount)
- [106: How does Plot behave with React 19 StrictMode and effect double-invocation?](#106-how-does-plot-behave-with-react-19-strictmode-and-effect-double-invocation)
- [107: Why does the default import fail during server-side rendering?](#107-why-does-the-default-import-fail-during-server-side-rendering)
- [108: How do you render the component on the server without a browser?](#108-how-do-you-render-the-component-on-the-server-without-a-browser)
- [109: How do you avoid a hydration mismatch with a chart?](#109-how-do-you-avoid-a-hydration-mismatch-with-a-chart)
- [110: How do you show a static image first and swap in the interactive chart?](#110-how-do-you-show-a-static-image-first-and-swap-in-the-interactive-chart)
- [111: How do you avoid re-rendering the chart on every hover event?](#111-how-do-you-avoid-re-rendering-the-chart-on-every-hover-event)
- [112: How do you draw large datasets quickly?](#112-how-do-you-draw-large-datasets-quickly)
- [113: How do you reduce the data before it reaches the chart?](#113-how-do-you-reduce-the-data-before-it-reaches-the-chart)
- [114: How does a custom bundle limit the trace types you can use at runtime?](#114-how-does-a-custom-bundle-limit-the-trace-types-you-can-use-at-runtime)
- [115: How do you verify that a custom bundle covers every trace type you use?](#115-how-do-you-verify-that-a-custom-bundle-covers-every-trace-type-you-use)
- [116: What are the trade-offs of loading plotly.js from a CDN in production?](#116-what-are-the-trade-offs-of-loading-plotlyjs-from-a-cdn-in-production)
- [117: How do you keep the wrapper and the CDN plotly.js version in step?](#117-how-do-you-keep-the-wrapper-and-the-cdn-plotlyjs-version-in-step)
- [118: How do you render several charts on one page without id clashes?](#118-how-do-you-render-several-charts-on-one-page-without-id-clashes)
- [119: How do you keep memory flat when a page shows many charts?](#119-how-do-you-keep-memory-flat-when-a-page-shows-many-charts)
- [120: How do you put charts inside a virtualized list?](#120-how-do-you-put-charts-inside-a-virtualized-list)
- [121: What does onWebGlContextLost tell you?](#121-what-does-onwebglcontextlost-tell-you)
- [122: How do you recover after a WebGL context loss without a broken chart?](#122-how-do-you-recover-after-a-webgl-context-loss-without-a-broken-chart)
- [123: How do you handle untrusted text in titles, labels and hover text?](#123-how-do-you-handle-untrusted-text-in-titles-labels-and-hover-text)
- [124: How do you handle missing or NaN values in the data?](#124-how-do-you-handle-missing-or-nan-values-in-the-data)
- [125: Is it safe to store the whole figure from onUpdate in React state?](#125-is-it-safe-to-store-the-whole-figure-from-onupdate-in-react-state)
- [126: What changed in v3.0.0 for people upgrading from v2?](#126-what-changed-in-v300-for-people-upgrading-from-v2)
- [127: In v3, why did a ref on Plot not give you the graph div?](#127-in-v3-why-did-a-ref-on-plot-not-give-you-the-graph-div)
- [128: Do you still need @types/react-plotly.js with v3?](#128-do-you-still-need-typesreact-plotlyjs-with-v3)
- [129: What changed in v4.0.0?](#129-what-changed-in-v400)
- [130: What replaced onClickAnywhere and onHoverAnywhere in v4.1.0?](#130-what-replaced-onclickanywhere-and-onhoveranywhere-in-v410)
- [131: Which event props did v4.1.0 add?](#131-which-event-props-did-v410-add)
- [132: How do you migrate a v2 class-component app to the current version?](#132-how-do-you-migrate-a-v2-class-component-app-to-the-current-version)
- [133: Why does the README keep showing onUpdate and onInitialized together?](#133-why-does-the-readme-keep-showing-onupdate-and-oninitialized-together)
- [134: How do you resize a plot after a CSS transition finishes?](#134-how-do-you-resize-a-plot-after-a-css-transition-finishes)
- [135: How does Plot interact with Suspense and concurrent rendering?](#135-how-does-plot-interact-with-suspense-and-concurrent-rendering)
- [136: A dashboard with 20 charts is slow to load. What do you check first?](#136-a-dashboard-with-20-charts-is-slow-to-load-what-do-you-check-first)
- [137: A chart goes blank after a data update. What is your checklist?](#137-a-chart-goes-blank-after-a-data-update-what-is-your-checklist)
- [138: The zoom resets every time the parent re-renders. How do you fix it?](#138-the-zoom-resets-every-time-the-parent-re-renders-how-do-you-fix-it)
- [139: The onUpdate handler causes an infinite render loop. Why, and how do you stop it?](#139-the-onupdate-handler-causes-an-infinite-render-loop-why-and-how-do-you-stop-it)
- [140: How do you export many charts into one PDF report?](#140-how-do-you-export-many-charts-into-one-pdf-report)
- [141: How do you handle a live stream at one update per second?](#141-how-do-you-handle-a-live-stream-at-one-update-per-second)
- [142: The same chart opens twice in a modal. What can go wrong?](#142-the-same-chart-opens-twice-in-a-modal-what-can-go-wrong)
- [143: A Next.js page shows a hydration warning around a chart. What do you change?](#143-a-nextjs-page-shows-a-hydration-warning-around-a-chart-what-do-you-change)
- [144: Why does the chart overflow its flex or grid cell?](#144-why-does-the-chart-overflow-its-flex-or-grid-cell)
- [145: What does Plotly.react do that a full redraw would not?](#145-what-does-plotlyreact-do-that-a-full-redraw-would-not)
- [146: When should you choose react-plotly.js over Recharts, ECharts or Highcharts?](#146-when-should-you-choose-react-plotlyjs-over-recharts-echarts-or-highcharts)
- [147: What licensing points should you check before shipping react-plotly.js?](#147-what-licensing-points-should-you-check-before-shipping-react-plotlyjs)
- [148: How do you keep chart colors readable for color-blind users?](#148-how-do-you-keep-chart-colors-readable-for-color-blind-users)
- [149: Should a chart's data come from props, from state or from onInitialized?](#149-should-a-charts-data-come-from-props-from-state-or-from-oninitialized)
- [150: How would you design an interactive chart that reports zoom and selection to a parent?](#150-how-would-you-design-an-interactive-chart-that-reports-zoom-and-selection-to-a-parent)

---

# Easy Questions (1-50)

## 1: What is react-plotly.js and how does it relate to plotly.js?

react-plotly.js is a React wrapper around plotly.js. It exports a `Plot` component that draws the chart into a `<div>` on mount, pushes prop changes to plotly.js with `Plotly.react`, and purges the chart on unmount. plotly.js does the drawing, so chart types, trace and layout attributes, and the imperative API all come from plotly.js. The wrapper only handles the React side: lifecycle, state hand-off and event props.

## 2: How do you install react-plotly.js for a React project?

Install the wrapper and plotly.js together, because plotly.js is a peer dependency.

```bash
npm install react-plotly.js plotly.js
```

The current release is 4.1.0. It needs React 18 or 19 and plotly.js 3.0.0 or newer.

## 3: Why is plotly.js a peer dependency of react-plotly.js?

A peer dependency makes your application install plotly.js itself. That keeps a single copy in the bundle and lets you choose which build you ship. The default import loads the full plotly.js bundle, so the package has to be present. If you use the factory with a custom or CDN-hosted build, you can skip the install and ignore the peer warning.

## 4: What is the smallest working example with the Plot component?

Pass `data` and, optionally, `layout`. Both props are plain objects that follow the plotly.js reference.

```tsx
import Plot from "react-plotly.js";

export function Sales() {
  return (
    <Plot
      data={[{ x: ["Jan", "Feb", "Mar"], y: [12, 18, 9], type: "bar" }]}
      layout={{ title: { text: "Monthly sales" } }}
    />
  );
}
```

## 5: What shape does the data prop expect?

`data` is an array of trace objects. Each trace has a `type` such as `scatter`, `bar` or `pie`, plus the arrays it needs, such as `x` and `y`. The wrapper defaults `data` to an empty array. In the published typings it is `unknown[]`, so the compiler does not check trace fields. If you want checking, type the array with the `Data` type from plotly.js.

```tsx
import type { Data } from "plotly.js";
import Plot from "react-plotly.js";

const traces: Data[] = [
  { type: "scatter", mode: "lines", x: [1, 2, 3], y: [4, 1, 7] },
];

export const Line = () => <Plot data={traces} />;
```

## 6: What does the layout prop control?

`layout` holds everything that is not a trace: title, axes, legend, margins, size, background colors and annotations. It is a plotly.js `Layout` object, and the wrapper passes it through unchanged. Like `data`, it is typed as `unknown` by react-plotly.js, so use the plotly.js `Layout` type when you want the compiler to catch typos.

## 7: What does the config prop control?

`config` sets how the chart behaves in the browser rather than what it shows. Common options are `responsive` (resize with the container), `displayModeBar` (show or hide the toolbar) and `displaylogo` (show the plotly.js logo). Pass a plotly.js `Config` object, and keep it in a constant or memoized value so the wrapper does not see a new identity on every render.

```tsx
import type { Config } from "plotly.js";
import Plot from "react-plotly.js";

const config: Partial<Config> = { responsive: true, displaylogo: false };

export const Chart = () => (
  <Plot data={[{ type: "bar", x: ["a"], y: [1] }]} config={config} />
);
```

## 8: What is the frames prop used for?

`frames` is the array of animation frames that plotly.js plays with `Plotly.animate`. It is `undefined` by default. The wrapper compares the number of frames on each render, so adding or removing frames triggers a `Plotly.react` call even when the other props keep their identity. Frame contents only update the plot when the array length or identity changes.

## 9: What DOM element does Plot render, and what is its default style?

`Plot` renders one `<div>`, and plotly.js draws the SVG inside it. When you do not pass `style`, the wrapper uses `position: relative` and `display: inline-block`. Those defaults keep the chart at the size plotly.js calculates, so a parent with `display: flex` or `grid` can stretch the chart unexpectedly. Set `style` or `className` to control the wrapper.

## 10: How do you set the size of a plot?

Set `width` and `height` in the layout, in pixels. A fixed layout size wins over the size of the container, so the chart does not grow with its parent. To fill a container instead, leave the layout size unset and use `autosize`, which is covered later in this file.

```tsx
<Plot
  data={[{ type: "scatter", x: [1, 2], y: [3, 4] }]}
  layout={{ width: 640, height: 360 }}
/>
```

## 11: What do the className, style and divId props do?

`className` and `style` apply to the wrapper `<div>`, so you can add spacing, borders or a size. `divId` sets the `id` attribute of that div, which helps with CSS selectors, end-to-end tests and label associations. Keep `divId` unique on the page, because two elements with the same id break `getElementById` lookups.

## 12: What does the debug prop do?

When `debug` is `true`, the wrapper assigns the graph div to `window.gd` in the browser. You can then inspect `window.gd.data` and `window.gd.layout` in the developer console. Leave it off in production code, because it adds a global and does nothing useful for users.

## 13: What does a ref on Plot give you?

The component forwards its ref to the rendered `<div>`, which is the plotly.js graph div. The type is `HTMLDivElement`. You can pass that element to any plotly.js function, such as `Plotly.restyle` or `Plotly.toImage`, without querying the DOM yourself.

```tsx
import { useRef } from "react";
import Plot from "react-plotly.js";

export function Chart() {
  const ref = useRef<HTMLDivElement>(null);
  return <Plot ref={ref} data={[{ type: "bar", x: ["a"], y: [1] }]} />;
}
```

## 14: What does the onInitialized callback receive?

`onInitialized` runs once, after the first `Plotly.react` call has finished. It receives a `figure` object with the current `data`, `layout` and `frames`, and the graph div as the second argument. Use it to copy the initial state into your own state, or to attach listeners that need the element. It does not run again after later prop updates.

## 15: What does onUpdate fire on?

`onUpdate` has the same signature as `onInitialized`. It runs after every prop-driven redraw, and after plotly.js events that change the figure, such as zooming (`relayout`), restyling, redrawing, double-clicking to reset and animation completion. It does not run for the first render, which is the job of `onInitialized`.

## 16: What does onPurge do?

`onPurge` runs when the component unmounts, before the wrapper calls `Plotly.purge`. It receives the same `figure` and graph div as the other callbacks, which makes it a good place to save the last zoom or selection state. After it returns, plotly.js removes its private data from the div.

## 17: How do you handle errors with onError?

Pass `onError` to receive the `Error` when a `Plotly.react` call rejects, for example when the data is malformed. The wrapper runs these calls in a promise chain, so an error boundary does not catch them. If you do not pass `onError`, the wrapper swallows the error silently, so the chart can stay blank without any message in the console.

```tsx
import { useState } from "react";
import Plot from "react-plotly.js";

export function Chart({ data }: { data: unknown[] }) {
  const [error, setError] = useState<string | null>(null);
  if (error) return <p role="alert">Chart failed: {error}</p>;
  return <Plot data={data} onError={(err) => setError(err.message)} />;
}
```

## 18: How do you attach a click handler to a data point?

Pass an `onClick` prop. plotly.js calls it with an event whose `points` array holds the clicked points. Each point has the `x`, `y`, `curveNumber` and `pointNumber` values, so you can map the click back to your own data. The event type is `any` in the typings, so narrow it in your handler.

```tsx
<Plot
  data={[{ type: "bar", x: ["a", "b"], y: [3, 5] }]}
  onClick={(event) => {
    const point = event.points[0];
    console.log(point.x, point.y, point.pointNumber);
  }}
/>
```

## 19: What does the onHover event payload contain?

`onHover` fires when the pointer moves over a data point, and `onUnhover` fires when it leaves. The payload has the same `points` array as `onClick`, with each point's coordinates, trace index and point index. Hovering outside any trace sends no points unless the layout sets `hoveranywhere`.

## 20: How do you read the zoom range from onRelayout?

`onRelayout` fires when the user zooms or pans. The payload has flat keys such as `'xaxis.range[0]'` and `'xaxis.range[1]'`. Check that the key exists before you read it, because other interactions fire the same event with different keys.

```tsx
<Plot
  data={[{ type: "scatter", x: [1, 2, 3], y: [2, 5, 3] }]}
  onRelayout={(event) => {
    if (event["xaxis.range[0]"] !== undefined) {
      console.log(
        "zoomed to",
        event["xaxis.range[0]"],
        event["xaxis.range[1]"],
      );
    }
  }}
/>
```

## 21: What does useResizeHandler do?

When `useResizeHandler` is `true`, the wrapper adds a `window` resize listener that calls `Plotly.Plots.resize` on the graph div. It is `false` by default. The listener only reacts to window size changes, so a sidebar that collapses does not trigger it. For that case, use a `ResizeObserver`, covered in the moderate section.

## 22: What is the revision prop for?

`revision` is a number that you increase to force a redraw. When it changes, the wrapper calls `Plotly.react` even if `data`, `layout` and `config` keep the same identity. It is useful when the chart reads mutable data that you changed in place, and you need a simple signal that something changed.

## 23: Why does mutating the data array in place not redraw the chart?

The wrapper decides whether to redraw by comparing `data`, `layout`, `config` and `frames` with `===`, plus the frame count. A `push` or a property assignment keeps the same object reference, so no update runs. Create new arrays and objects, or change `revision`, to tell the wrapper the figure changed.

```tsx
// Does not redraw: same array reference
points.push({ x: 4, y: 9 });

// Redraws: new array reference
setPoints((prev) => [...prev, { x: 4, y: 9 }]);
```

## 24: Which React versions does react-plotly.js support?

The peer dependency range is `react` `^18.0.0 || ^19.0.0`. Function components with hooks work with both. The package README shows function components, and the older class component examples are legacy code from v2 and earlier. You do not need a React 19 feature to use the wrapper.

## 25: Which TypeScript types does react-plotly.js export?

Since v4 the package ships its own declaration files. The default export is the `Plot` component, and the module also exports the `PlotParams`, `Figure`, `FigureCallback` and `EventCallback` types. Because the trace and layout types are `unknown`, combine these with the plotly.js types when you need stricter checks.

```tsx
import Plot, { type Figure, type PlotParams } from "react-plotly.js";

const handleUpdate = (figure: Figure, graphDiv: HTMLElement) => {
  console.log(figure.data.length, graphDiv.id);
};

const params: PlotParams = {
  data: [{ type: "scatter", x: [1, 2], y: [3, 4] }],
  onUpdate: handleUpdate,
};

export const Chart = () => <Plot {...params} />;
```

## 26: What does the react-plotly.js/factory entry point export?

The `react-plotly.js/factory` entry exports a default function, `createPlotlyComponent`, that takes a plotly.js object and returns a `Plot` component bound to it. Unlike the main entry, it does not import plotly.js itself. That makes it the import to use when you want to choose the plotly.js build, load it from a CDN, or render on a server without a browser.

```tsx
import Plotly from "plotly.js-cartesian-dist-min";
import createPlotlyComponent from "react-plotly.js/factory";

const Plot = createPlotlyComponent(Plotly);
```

## 27: Which license do react-plotly.js and plotly.js use?

Both packages are published under the MIT license, so you can use them in commercial products without paying a fee. Keep the license notice when you ship the bundle, which the build tools normally do for you. Check the license of any extra Plotly product you add on top, because the wrapper and plotly.js do not cover those.

## 28: How do you make a bar chart with a title and axis labels?

Set the trace type to `bar` and put the labels in the layout. Axis titles live under `xaxis.title` and `yaxis.title`, and each takes a `text` property. Using the object form keeps the layout easy to extend later.

```tsx
import Plot from "react-plotly.js";

export function Revenue() {
  return (
    <Plot
      data={[{ type: "bar", x: ["North", "South", "West"], y: [120, 95, 143] }]}
      layout={{
        title: { text: "Revenue by region" },
        xaxis: { title: { text: "Region" } },
        yaxis: { title: { text: "Revenue (k USD)" } },
      }}
    />
  );
}
```

## 29: How do you make a scatter plot with lines and markers?

Use the `scatter` trace type and set `mode`. `lines+markers` draws both, `markers` draws points only and `lines` draws a path. Trace-level options such as `marker` and `line` go next to `mode`.

```tsx
<Plot
  data={[
    {
      type: "scatter",
      mode: "lines+markers",
      x: [1, 2, 3, 4],
      y: [10, 14, 11, 17],
      marker: { size: 8, color: "#2563eb" },
      line: { width: 2 },
    },
  ]}
/>
```

## 30: How do you draw a pie chart with Plot?

Use the `pie` trace with `labels` and `values`. plotly.js sizes the slices by value, so the numbers do not need to add up to 100. Use `hole` for a donut chart.

```tsx
<Plot
  data={[
    {
      type: "pie",
      labels: ["Desktop", "Mobile", "Tablet"],
      values: [55, 35, 10],
      hole: 0.4,
    },
  ]}
  layout={{ title: { text: "Traffic by device" } }}
/>
```

## 31: How do you show more than one trace on the same plot?

Put several objects in the `data` array. Each trace can have its own `type`, `name` and axis, and plotly.js draws them in array order. Keep the trace order stable, because the array index is how plotly.js tracks each trace between redraws.

```tsx
<Plot
  data={[
    {
      type: "scatter",
      mode: "lines",
      name: "Actual",
      x: [1, 2, 3],
      y: [3, 5, 4],
    },
    {
      type: "scatter",
      mode: "lines",
      name: "Forecast",
      x: [1, 2, 3],
      y: [3, 4.5, 5],
      line: { dash: "dash" },
    },
  ]}
  layout={{ legend: { orientation: "h" } }}
/>
```

## 32: How do you hide the legend and place it at a chosen position?

Set `showlegend` to `false` in the layout to hide it. To move it, set `legend.x` and `legend.y` in paper coordinates, where 0 is the left or bottom edge and 1 is the right or top edge. `legend.orientation` can be `h` for a horizontal row.

```tsx
<Plot
  data={[{ type: "bar", name: "Orders", x: ["a", "b"], y: [4, 6] }]}
  layout={{
    showlegend: true,
    legend: { x: 1, xanchor: "right", y: 1.1, orientation: "h" },
  }}
/>
```

## 33: How do you turn off the mode bar and the logo with config?

Set `displayModeBar` to `false` to hide the toolbar, or `'hover'` to show it only on hover. Set `displaylogo` to `false` to remove the plotly.js logo. Both are config options, not layout options, so they go in the `config` prop.

```tsx
<Plot
  data={[{ type: "scatter", x: [1, 2], y: [3, 4] }]}
  config={{ displayModeBar: false, displaylogo: false }}
/>
```

## 34: How do you make a plot with a dark background?

Set the layout's `paper_bgcolor` (outside the axes) and `plot_bgcolor` (inside the axes), and set the `font.color` so labels stay readable. Set the grid and line colors on the axes too, or they keep the light-theme defaults. Keep these values in one theme object so the whole app switches together.

```tsx
const darkLayout = {
  paper_bgcolor: "#0f172a",
  plot_bgcolor: "#0f172a",
  font: { color: "#e2e8f0" },
  xaxis: { gridcolor: "#334155", zerolinecolor: "#334155" },
  yaxis: { gridcolor: "#334155", zerolinecolor: "#334155" },
};
```

## 35: How do you change the chart when a React state value changes?

Store the data in state and pass it to `Plot`. When you update state with a new array or object, the wrapper sees a new identity and calls `Plotly.react`, which diffs the old and new figures. Do not mutate the state array in place, because the wrapper then sees no change.

```tsx
import { useState } from "react";
import Plot from "react-plotly.js";

export function Counter() {
  const [values, setValues] = useState([1, 2, 3]);
  return (
    <>
      <button onClick={() => setValues((prev) => [...prev, prev.length + 1])}>
        Add point
      </button>
      <Plot data={[{ type: "scatter", y: values }]} />
    </>
  );
}
```

## 36: How do you show a loading state while data is fetched?

Render a placeholder until the data arrives, instead of passing an empty `data` array. An empty chart still runs the full setup and can flash an empty axis frame. Mount `Plot` only when the data is ready, so `onInitialized` runs once with the real figure.

```tsx
import { useEffect, useState } from "react";
import Plot from "react-plotly.js";

export function Sales() {
  const [rows, setRows] = useState<{ x: number; y: number }[] | null>(null);

  useEffect(() => {
    fetch("/api/sales")
      .then((r) => r.json())
      .then(setRows);
  }, []);

  if (!rows) return <p>Loading chart…</p>;
  return (
    <Plot
      data={[
        { type: "scatter", x: rows.map((r) => r.x), y: rows.map((r) => r.y) },
      ]}
    />
  );
}
```

## 37: How do you give a trace a name that shows in the legend and in hover text?

Set `name` on the trace. plotly.js uses it as the legend entry, and the default hover label also shows it. Give each trace a unique name when the chart has a legend, because duplicate names make the legend hard to read.

```tsx
<Plot
  data={[
    { type: "bar", name: "2025", x: ["Q1", "Q2"], y: [10, 12] },
    { type: "bar", name: "2026", x: ["Q1", "Q2"], y: [11, 15] },
  ]}
  layout={{ barmode: "group" }}
/>
```

## 38: How do you use the TypeScript Data and Layout types with Plot?

Import `Data` and `Layout` from plotly.js and annotate your constants with them. The package types stay `unknown`, so the annotation is what catches a misspelled key. Use `Partial<Layout>` because most layout fields are optional.

```tsx
import type { Data, Layout } from "plotly.js";
import Plot from "react-plotly.js";

const data: Data[] = [{ type: "bar", x: ["a", "b"], y: [1, 2] }];
const layout: Partial<Layout> = { title: { text: "Typed" } };

export const Typed = () => <Plot data={data} layout={layout} />;
```

## 39: How do you use Plot in a Next.js App Router component?

The `Plot` component uses React hooks, so the file that renders it must be a client component. Add the `'use client'` directive at the top of your own file, because the package itself has no directive. Server components cannot render the chart, and importing it from one fails at build or render time.

```tsx
"use client";

import Plot from "react-plotly.js";

export default function SalesChart({ values }: { values: number[] }) {
  return <Plot data={[{ type: "bar", y: values }]} />;
}
```

## 40: How do you set the axis ranges by hand?

Set `range` on the axis as a two-item array. The values use the axis data units. Add `autorange: false` when you want the fixed range to hold, because the default autorange recomputes it after each data change.

```tsx
<Plot
  data={[{ type: "scatter", x: [1, 2, 3], y: [2, 4, 3] }]}
  layout={{
    xaxis: { range: [0, 10], autorange: false },
    yaxis: { range: [0, 6], autorange: false },
  }}
/>
```

## 41: How do you use the autosize layout option?

`autosize: true` tells plotly.js to fill the space it is given, instead of using the width and height in the layout. Use it with a sized wrapper, and leave `width` and `height` unset. Without a sized parent, the chart falls back to plotly.js's default size, so check the parent in the browser.

```tsx
<Plot
  data={[{ type: "scatter", x: [1, 2], y: [3, 4] }]}
  layout={{ autosize: true }}
  style={{ width: "100%", height: "360px" }}
  useResizeHandler
/>
```

## 42: How do you draw a histogram from raw numbers?

Use the `histogram` trace and pass the raw values in `x`. plotly.js counts and bins them for you, so you do not need to bin the data first. Set `nbinsx` to control the number of bins.

```tsx
<Plot
  data={[{ type: "histogram", x: [1.2, 2.5, 2.7, 3.1, 3.3, 4.8], nbinsx: 5 }]}
  layout={{ bargap: 0.05, xaxis: { title: { text: "Value" } } }}
/>
```

## 43: How do you draw a heatmap from a two-dimensional array?

Use the `heatmap` trace. Pass `z` as an array of rows, and pass `x` and `y` as the labels for the columns and rows. The color scale is set with `colorscale`, which accepts named scales such as `'Viridis'` or a list of `[position, color]` pairs.

```tsx
<Plot
  data={[
    {
      type: "heatmap",
      z: [
        [1, 20, 30],
        [20, 1, 60],
        [30, 60, 1],
      ],
      x: ["Mon", "Tue", "Wed"],
      y: ["Morning", "Afternoon", "Evening"],
      colorscale: "Viridis",
    },
  ]}
/>
```

## 44: How do you react to a legend click?

Pass `onLegendClick` to hear when a user clicks a legend entry. The payload includes the `curveNumber` of the trace, which you can match to your own data. The handler runs alongside plotly.js's own legend behavior, so test the click in the browser before you add logic that depends on the trace being hidden or shown.

```tsx
<Plot
  data={[
    { type: "scatter", name: "A", x: [1, 2], y: [1, 2] },
    { type: "scatter", name: "B", x: [1, 2], y: [2, 1] },
  ]}
  onLegendClick={(event) => {
    console.log("clicked trace", event.curveNumber);
  }}
/>
```

## 45: How do you read the points inside a box selection?

Use `onSelected` for the selection event that fires when the user draws a box or lasso. Its `points` array contains every selected point. Use `onDeselect` to clear the selection in your state when the user clicks outside.

```tsx
import { useState } from "react";
import Plot from "react-plotly.js";

export function Selectable() {
  const [count, setCount] = useState(0);
  return (
    <>
      <p>Selected: {count}</p>
      <Plot
        data={[
          {
            type: "scatter",
            mode: "markers",
            x: [1, 2, 3, 4],
            y: [4, 2, 3, 1],
          },
        ]}
        layout={{ dragmode: "select" }}
        onSelected={(event) => setCount(event?.points.length ?? 0)}
        onDeselect={() => setCount(0)}
      />
    </>
  );
}
```

## 46: How do you force a chart to remount from scratch?

Change the React `key` prop on `Plot`. React unmounts the old component, which runs `onPurge` and `Plotly.purge`, then mounts a new one. Use this when a chart is in a bad state that a normal update cannot repair, or when you want to reset zoom and selection on purpose.

```tsx
<Plot key={datasetId} data={rowsFor(datasetId)} />
```

## 47: How do you add a border, padding or shadow around the chart?

Apply the styles to a wrapper element, not to the `Plot` itself, or use the `className` or `style` props of `Plot`. The chart's SVG draws inside the `div` that `Plot` renders, so padding on a parent element adds space around it. Keep the wrapper's `width` and `height` in mind when you combine these styles with `autosize`.

```tsx
<div className="rounded-lg border border-slate-200 p-4 shadow-sm">
  <Plot data={[{ type: "bar", x: ["a"], y: [1] }]} style={{ width: "100%" }} />
</div>
```

## 48: What does the onAfterPlot event tell you?

`onAfterPlot` maps to the `plotly_afterplot` event, which fires after plotly.js finishes drawing the figure. Use it when something has to run after the chart is on screen, such as reading the final pixel size or positioning an overlay. Do not use it to set React state on every draw, because that can cause a render loop.

```tsx
<Plot
  data={[{ type: "scatter", x: [1, 2], y: [3, 4] }]}
  onAfterPlot={() => console.log("chart drawn")}
/>
```

## 49: How do you read the current state of the chart after the user has interacted with it?

Keep the figure in state with `onUpdate`, and pass it back as the `data`, `layout` and `frames` props. Because `onUpdate` fires after zooming, dragging and restyling, the state always matches what the user sees. The wrapper passes the graph div's live objects, so copy any values you need before you store them in a long-lived place.

```tsx
import { useState } from "react";
import Plot from "react-plotly.js";
import type { Figure } from "react-plotly.js";

export function Editable() {
  const [figure, setFigure] = useState<Figure>({
    data: [],
    layout: {},
    frames: null,
  });
  return (
    <Plot
      data={figure.data}
      layout={figure.layout}
      frames={figure.frames ?? undefined}
      onInitialized={setFigure}
      onUpdate={setFigure}
    />
  );
}
```

## 50: How do you export a chart as a PNG from a button?

Pass the graph div from `ref` to `Plotly.downloadImage`. It takes the element, plus options such as `format` and `filename`. Import `Plotly` from the same plotly.js build you pass to the component, so the image matches what is on screen.

```tsx
import { useRef } from "react";
import Plotly from "plotly.js";
import Plot from "react-plotly.js";

export function Exportable() {
  const ref = useRef<HTMLDivElement>(null);
  return (
    <>
      <Plot ref={ref} data={[{ type: "bar", x: ["a"], y: [1] }]} />
      <button
        onClick={() =>
          ref.current &&
          Plotly.downloadImage(ref.current, {
            format: "png",
            filename: "chart",
          })
        }
      >
        Download PNG
      </button>
    </>
  );
}
```

# Moderate Questions (51-100)

## 51: How does the Plot component decide whether to call Plotly.react?

After each render, the wrapper compares the new props with the previous ones. It calls `Plotly.react` when `data`, `layout`, `config` or `frames` has a new identity, when the number of frames changed, or when `revision` changed. The comparison is shallow and uses `===`, so an equal but new object still triggers a redraw. Nothing else in the props causes one.

## 52: How do you keep the chart in sync with immutable state updates?

Update your state with new arrays and objects every time, using spread syntax or a helper such as `immer`. The wrapper then sees new identities and redraws. Changing only one trace still gives the other traces the same identity when you spread the array, so plotly.js can skip the unchanged data.

```tsx
type Point = { x: number; y: number };

setPoints((prev) =>
  prev.map((p) => (p.x === target.x ? { ...p, y: newY } : p)),
);
```

## 53: How do you use useMemo with the data and layout props?

Wrap derived `data`, `layout` and `config` objects in `useMemo` so they keep their identity while their inputs stay the same. Without this, every render of the parent builds new objects, and the wrapper calls `Plotly.react` each time even though nothing changed. Include every value the object reads in the dependency array.

```tsx
import { useMemo } from "react";
import Plot from "react-plotly.js";

export function Trend({ values, title }: { values: number[]; title: string }) {
  const data = useMemo(
    () => [{ type: "scatter" as const, y: values }],
    [values],
  );
  const layout = useMemo(() => ({ title: { text: title } }), [title]);
  return <Plot data={data} layout={layout} />;
}
```

## 54: How do you use revision when you mutate data in place?

Keep the same arrays and increment a counter in `revision` after each change. The wrapper treats a changed revision as a reason to redraw, even though the identities did not change. This works for data you own and update in a tight loop, such as a streaming buffer, but immutable updates are easier to reason about for most app state.

```tsx
const bufferRef = useRef<number[]>([]);
const [revision, setRevision] = useState(0);

function onTick(value: number) {
  bufferRef.current.push(value);
  setRevision((r) => r + 1);
}

<Plot data={[{ type: "scatter", y: bufferRef.current }]} revision={revision} />;
```

## 55: What is layout.datarevision and when is it used?

`layout.datarevision` is a plotly.js layout field. When its value changes, plotly.js rereads the data arrays even though they kept the same identity, which is the plotly.js-side version of `revision`. Use it when a `Plotly.react` call has to refresh arrays that were changed in place, and you can pass it through `layout` instead of the wrapper's `revision` prop.

```tsx
<Plot data={data} layout={{ datarevision: version }} />
```

## 56: How do you keep zoom and pan when the parent re-renders?

Set `layout.uirevision` to a stable value. plotly.js keeps user-driven changes, such as zoom, pan and hidden traces, while the `uirevision` stays the same. Change the value only when you want to reset those changes, for example when the dataset changes.

```tsx
<Plot
  data={data}
  layout={{ uirevision: datasetId, title: { text: "Latency" } }}
/>
```

## 57: How do you keep the zoom in React state with onRelayout?

Store the axis ranges from `onRelayout` in state, then pass them back as `layout.xaxis.range` and `layout.yaxis.range` on the next render. Try `uirevision` first, since it keeps the zoom without any state. Use the state approach only when you need the range outside the chart, for example to share it with other components. When the range is controlled from state, the state value wins on every render, so reset it in `onRelayout` when the user double-clicks to autoscale.

```tsx
import { useState } from "react";
import Plot from "react-plotly.js";

export function ZoomKept({ data }: { data: unknown[] }) {
  const [xRange, setXRange] = useState<[number, number] | undefined>();
  return (
    <Plot
      data={data}
      layout={{ xaxis: { range: xRange, autorange: !xRange } }}
      onRelayout={(event) => {
        const lo = event["xaxis.range[0]"];
        const hi = event["xaxis.range[1]"];
        if (lo !== undefined && hi !== undefined) setXRange([lo, hi]);
        if (event["xaxis.autorange"]) setXRange(undefined);
      }}
    />
  );
}
```

## 58: How do you sync the zoom of two charts?

Store the shared x range in a parent component, and pass it to both charts as `layout.xaxis.range`. Each chart calls `onRelayout` when the user zooms, and the parent updates the range. Guard against feedback loops by comparing the new range with the stored one before you set state, because each set triggers another redraw.

```tsx
const [range, setRange] = useState<[number, number] | undefined>();

const onZoom = (event: Record<string, number>) => {
  const lo = event["xaxis.range[0]"];
  const hi = event["xaxis.range[1]"];
  if (lo !== undefined && hi !== undefined) setRange([lo, hi]);
};

<Plot data={a} layout={{ xaxis: { range } }} onRelayout={onZoom} />;
<Plot data={b} layout={{ xaxis: { range } }} onRelayout={onZoom} />;
```

## 59: How do you use onRelayouting without flooding state updates?

`onRelayouting` fires many times while the user drags, so a state update on each call re-renders the chart every frame. Store the latest value in a `ref` and update state on a debounce or on `onRelayout`, which fires once the gesture ends. Keep the chart's own zoom out of React state while the user is still dragging.

```tsx
const latest = useRef<Record<string, number>>({});
const timer = useRef<number | undefined>();

const onRelayouting = (event: Record<string, number>) => {
  latest.current = event;
  window.clearTimeout(timer.current);
  timer.current = window.setTimeout(() => setSummary(latest.current), 200);
};
```

## 60: How do you build a hover panel driven by React state?

Store the hovered point in state from `onHover`, and clear it in `onUnhover`. Render the panel outside the chart, so React controls its layout and styles. Keep the hover handler light, because plotly.js calls it on every pointer move.

```tsx
import { useState } from "react";
import Plot from "react-plotly.js";

export function HoverPanel() {
  const [hover, setHover] = useState<string>("Hover a point");
  return (
    <>
      <p aria-live="polite">{hover}</p>
      <Plot
        data={[
          { type: "scatter", mode: "markers", x: [1, 2, 3], y: [4, 1, 6] },
        ]}
        onHover={(e) => setHover(`x=${e.points[0].x}, y=${e.points[0].y}`)}
        onUnhover={() => setHover("Hover a point")}
      />
    </>
  );
}
```

## 61: How do you read selected points with onSelected and onDeselect?

`onSelected` receives the points inside a box or lasso selection, in its `points` array. Keep only the `pointNumber` or your own id in state, not the full event, because the event holds references to plotly.js objects. Use `onDeselect` to clear the selection when the user clicks on empty space.

```tsx
const [selected, setSelected] = useState<number[]>([]);

<Plot
  data={[{ type: "scatter", mode: "markers", x, y }]}
  layout={{ dragmode: "select" }}
  onSelected={(e) =>
    setSelected(
      (e?.points ?? []).map((p: { pointNumber: number }) => p.pointNumber),
    )
  }
  onDeselect={() => setSelected([])}
/>;
```

## 62: How do you cross-filter a dashboard with click events?

Put the selected category in a shared parent state, and let each chart read it. A click on one chart calls the setter with the clicked label, and the other charts filter their `data` to match. Keep the filter in the parent so that clearing it resets every chart.

```tsx
const [region, setRegion] = useState<string | null>(null);
const visible = region ? rows.filter((r) => r.region === region) : rows;

<Plot
  data={[{ type: "bar", x: regions, y: totals }]}
  onClick={(e) => setRegion(String(e.points[0].x))}
/>;
<Plot
  data={[
    { type: "scatter", x: visible.map((r) => r.x), y: visible.map((r) => r.y) },
  ]}
/>;
```

## 63: How do you hide and show traces from your own UI?

Keep a set of hidden trace names in state, then compute the `data` array from it and pass the result to `Plot`. Set `visible: 'legendonly'` on a trace to hide it from the plot while keeping its legend entry. Changing `visible` on the trace object is the same change plotly.js makes when the user clicks the legend.

```tsx
const [hidden, setHidden] = useState<Set<string>>(new Set());

const data = traces.map((t) => ({
  ...t,
  visible: hidden.has(t.name) ? ("legendonly" as const) : true,
}));
```

## 64: How do you use clickanywhere and hoveranywhere?

Set `clickanywhere: true` or `hoveranywhere: true` in the layout, then listen to `onClick` or `onHover`. The events still have the usual names. Points are empty when the pointer is not over a trace, and `xvals` and `yvals` hold the cursor position in data units, one entry per axis. This is how you handle clicks on blank areas of a plot.

```tsx
<Plot
  data={[{ type: "scatter", x: [1, 2], y: [3, 4] }]}
  layout={{ clickanywhere: true }}
  onClick={(e) => console.log(e.points.length, e.xvals, e.yvals)}
/>
```

## 65: How do you make a plot fill its container responsively?

Give the wrapper an explicit height, set `autosize: true` in the layout, and set `useResizeHandler`. Leave the layout `width` and `height` unset. The wrapper must have a size of its own, since plotly.js reads the parent size when it draws. Setting `config={{ responsive: true }}` covers window resizing without `useResizeHandler`.

```tsx
<div className="h-[420px] w-full">
  <Plot
    data={data}
    layout={{ autosize: true, margin: { t: 40, r: 16, b: 48, l: 56 } }}
    config={{ responsive: true }}
    style={{ width: "100%", height: "100%" }}
  />
</div>
```

## 66: How do you resize a plot when its container changes but the window does not?

Use a `ResizeObserver` on the container and call `Plotly.Plots.resize` with the graph div from `ref`. The window resize listener in `useResizeHandler` misses sidebars, split panes and layout transitions. Disconnect the observer in the effect cleanup so it does not keep running after unmount.

```tsx
import { useEffect, useRef } from "react";
import Plotly from "plotly.js";
import Plot from "react-plotly.js";

export function PaneChart({ data }: { data: unknown[] }) {
  const containerRef = useRef<HTMLDivElement>(null);
  const plotRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    const el = containerRef.current;
    if (!el) return;
    const observer = new ResizeObserver(() => {
      if (plotRef.current) Plotly.Plots.resize(plotRef.current);
    });
    observer.observe(el);
    return () => observer.disconnect();
  }, []);

  return (
    <div ref={containerRef} className="h-96 w-full">
      <Plot
        ref={plotRef}
        data={data}
        layout={{ autosize: true }}
        style={{ width: "100%", height: "100%" }}
      />
    </div>
  );
}
```

## 67: How do you handle a plot inside a hidden tab or a display none container?

A chart drawn while its container has no size comes out at the wrong size or empty. When the container becomes visible, call `Plotly.Plots.resize` on the graph div. A `ResizeObserver` on the container also covers this case, because it fires when the element gets its size back.

```tsx
// Inside the same component as the observer above
useEffect(() => {
  if (isVisible && plotRef.current) Plotly.Plots.resize(plotRef.current);
}, [isVisible]);
```

## 68: How do you update traces imperatively with Plotly.restyle through the ref?

Call `Plotly.restyle` on the graph div when you want to change trace attributes without rebuilding `data`. It takes the element, an update object with arrays of values, and the trace indices. Use it for a fast change such as recoloring points, and keep the React `data` prop in sync afterward, or the next render will overwrite the change.

```tsx
import { useRef } from "react";
import Plotly from "plotly.js";
import Plot from "react-plotly.js";

export function Recolor() {
  const ref = useRef<HTMLDivElement>(null);
  return (
    <>
      <Plot ref={ref} data={[{ type: "bar", x: ["a"], y: [1] }]} />
      <button
        onClick={() =>
          ref.current &&
          Plotly.restyle(ref.current, { "marker.color": ["#ef4444"] }, [0])
        }
      >
        Recolor
      </button>
    </>
  );
}
```

## 69: How do you update layout imperatively with Plotly.relayout?

`Plotly.relayout` changes layout attributes in place, using dotted keys such as `'xaxis.range'`. It skips the full `react` diff, so it is quick for a single change. As with `restyle`, the React `layout` prop stays out of sync until you update your state.

```tsx
import { useRef } from "react";
import Plotly from "plotly.js";
import Plot from "react-plotly.js";

export function Zoom() {
  const ref = useRef<HTMLDivElement>(null);
  return (
    <>
      <Plot ref={ref} data={[{ type: "scatter", x: [1, 2], y: [3, 4] }]} />
      <button
        onClick={() =>
          ref.current &&
          Plotly.relayout(ref.current, {
            "xaxis.range": [0, 100],
            "title.text": "Zoomed",
          })
        }
      >
        Zoom
      </button>
    </>
  );
}
```

## 70: How do you append live data with Plotly.extendTraces?

Call `Plotly.extendTraces` with the new points and the trace index, and pass a `maxPoints` value to drop the oldest ones. This avoids rebuilding the whole figure for every sample, which matters for a live stream. plotly.js keeps the arrays inside the graph div, so keep your own copy only when another part of the app needs the values.

```tsx
import { useEffect, useRef } from "react";
import Plotly from "plotly.js";
import Plot from "react-plotly.js";

// Module-level constant, so the wrapper does not reset the chart on each render
const initialData = [
  { type: "scatter" as const, mode: "lines" as const, y: [] as number[] },
];

export function LiveSeries({ latestValue }: { latestValue: number }) {
  const ref = useRef<HTMLDivElement>(null);
  const ready = useRef(false);

  useEffect(() => {
    if (ready.current && ref.current) {
      // Append one point to trace 0 and keep the newest 500 points
      Plotly.extendTraces(ref.current, { y: [[latestValue]] }, [0], 500);
    }
  }, [latestValue]);

  return (
    <Plot
      ref={ref}
      data={initialData}
      onInitialized={() => (ready.current = true)}
    />
  );
}
```

## 71: How do you play animation frames with frames and Plotly.animate?

Give `Plot` a `frames` array, where each frame has a `name` and the `data` that should replace the trace values. Call `Plotly.animate` on the graph div with the frame names and the transition options. `Plot` passes `frames` to `Plotly.react`, so the frame names must exist before you call `animate`.

```tsx
import { useRef } from "react";
import Plotly from "plotly.js";
import Plot from "react-plotly.js";

const frames = [
  { name: "f1", data: [{ y: [1, 3, 2] }] },
  { name: "f2", data: [{ y: [3, 1, 4] }] },
];

export function Animated() {
  const ref = useRef<HTMLDivElement>(null);
  return (
    <>
      <Plot
        ref={ref}
        data={[{ type: "bar", x: ["a", "b", "c"], y: [1, 3, 2] }]}
        frames={frames}
      />
      <button
        onClick={() =>
          ref.current &&
          Plotly.animate(
            ref.current,
            frames.map((f) => f.name),
            {
              transition: { duration: 500 },
              frame: { duration: 500, redraw: true },
            },
          )
        }
      >
        Play
      </button>
    </>
  );
}
```

## 72: How do you export the chart with Plotly.toImage?

`Plotly.toImage` resolves to a data URL for the chart, which you can show in an `<img>` or send to a server. Pass the graph div and options such as `format` (`png`, `jpeg`, `webp` or `svg`), `width` and `height`. The export is rendered at the size you ask for, so it does not depend on the on-screen size.

```tsx
import Plotly from "plotly.js";

async function previewPng(el: HTMLDivElement) {
  const url = await Plotly.toImage(el, {
    format: "png",
    width: 1200,
    height: 600,
  });
  return url;
}
```

## 73: How do you change the filename and format of the mode bar download?

Set `toImageButtonOptions` in the `config` prop. It takes `format`, `filename`, `width`, `height` and `scale`. The camera button then uses your settings, so the downloaded file matches what your team expects.

```tsx
<Plot
  data={data}
  config={{
    toImageButtonOptions: {
      format: "svg",
      filename: "monthly-report",
      scale: 1,
    },
  }}
/>
```

## 74: How do you use a custom plotly.js partial bundle with the factory?

Install the partial bundle package, such as `plotly.js-cartesian-dist-min`, and create the component with the factory. The bundle only includes the trace types it was built with, so a `choropleth` trace fails in the cartesian bundle, which does not include it. The factory import keeps react-plotly.js from importing the full library.

```tsx
import Plotly from "plotly.js-cartesian-dist-min";
import createPlotlyComponent from "react-plotly.js/factory";

const Plot = createPlotlyComponent(Plotly);
```

## 75: Which partial bundles does plotly.js ship?

plotly.js publishes partial bundles such as `basic` (bar, pie and scatter), `cartesian` (adds box, contour, heatmap, histogram, violin and more), `finance`, `geo`, `gl2d`, `gl3d`, `map` and `strict`. Each bundle has a matching npm package with a `-dist` and `-dist-min` suffix. Pick the smallest bundle that covers every trace type your app uses, and check the list in the plotly.js README for the exact set.

## 76: How big is the full plotly.js bundle, and why does it matter?

The README measures the full plotly.js bundle at about 6 MB unminified, and just over 2 MB minified. Most of that is trace types and locales your app may never draw. Users download the bundle before the first chart appears, so on a slow connection it delays the page. Measure your own build before you decide, since your bundler can drop unused parts of the full bundle.

## 77: How do you load plotly.js from a CDN with the factory?

Load plotly.js with a script tag, then build the component from the global `Plotly` object. The factory is also published as a UMD file, which exposes a global `createPlotlyComponent`. Pin both the plotly.js version and the wrapper version, because the CDN URLs are not versioned for you.

```html
<script src="https://cdn.plot.ly/plotly-3.6.0.min.js"></script>
<script src="https://unpkg.com/react-plotly.js@4.1.0/dist/create-plotly-component.min.js"></script>
<script>
  const Plot = createPlotlyComponent(Plotly);
</script>
```

## 78: How do you type the Plotly object passed to createPlotlyComponent?

The factory accepts `unknown`, so any value compiles. Import the plotly.js build and pass it as is, and TypeScript then checks your props through `PlotParams`. For a partial bundle that has no declarations, add a `declare module` shim that types its default export as the plotly.js API.

```ts
// plotly-shim.d.ts
declare module "plotly.js-cartesian-dist-min" {
  import type Plotly from "plotly.js";
  const value: typeof Plotly;
  export default value;
}
```

## 79: How do you type the chart's data with the plotly.js types?

Export your trace array as `Data[]` and your layout as `Partial<Layout>`, then pass them to `Plot`. The wrapper types its props as `unknown`, so the checks come from your own annotations. This catches typos in attribute names, but not values that are the right type and wrong in meaning.

```tsx
import type { Data, Layout } from "plotly.js";

export const traces: Data[] = [{ type: "bar", x: ["a"], y: [1] }];
export const layout: Partial<Layout> = { barmode: "group" };
```

## 80: How do you unit test a component that renders Plot with Jest or Vitest?

Mock the `react-plotly.js` module, so the test does not load plotly.js in jsdom, where the chart cannot draw. Then assert on the props the component passes. This tests your code, and leaves the plotting to the library.

```tsx
import { render, screen } from "@testing-library/react";
import { vi, it, expect } from "vitest";
import { SalesChart } from "./SalesChart";

vi.mock("react-plotly.js", () => ({
  default: (props: {
    data: unknown[];
    layout?: { title?: { text: string } };
  }) => (
    <div data-testid="plot" data-title={props.layout?.title?.text}>
      {props.data.length}
    </div>
  ),
}));

it("passes the title to the chart", () => {
  render(<SalesChart values={[1, 2]} />);
  expect(screen.getByTestId("plot")).toHaveAttribute("data-title", "Sales");
});
```

## 81: How do you test an onClick handler on a chart?

Capture the props in the mock, then call the handler with a fake event. Test the logic that the handler runs, such as the state it sets, and not the click position. This keeps the test fast and independent of plotly.js internals.

```tsx
import { vi, it, expect } from "vitest";

const handlers: { onClick?: (e: unknown) => void } = {};
vi.mock("react-plotly.js", () => ({
  default: (props: { onClick?: (e: unknown) => void }) => {
    handlers.onClick = props.onClick;
    return null;
  },
}));

it("stores the clicked category", () => {
  render(<Dashboard />);
  handlers.onClick?.({ points: [{ x: "North", pointNumber: 0 }] });
  expect(screen.getByText("Filter: North")).toBeInTheDocument();
});
```

## 82: How do you check the data the component sends to Plot?

Mock `react-plotly.js` to record the `data` prop, then assert the trace fields. This catches a mapping bug, such as a wrong key or a wrong unit, without rendering pixels. Compare arrays with `toEqual`, because the component may build new objects on each render.

```tsx
import { vi, it, expect } from "vitest";

const seen: { data?: unknown[] } = {};
vi.mock("react-plotly.js", () => ({
  default: (props: { data?: unknown[] }) => {
    seen.data = props.data;
    return null;
  },
}));

it("maps rows to a bar trace", () => {
  render(<RevenueChart rows={[{ region: "North", total: 10 }]} />);
  expect(seen.data).toEqual([{ type: "bar", x: ["North"], y: [10] }]);
});
```

## 83: How do you test the real chart rendering in a browser?

Use an end-to-end tool such as Playwright, which runs in a real browser where plotly.js can draw. Wait for the chart's SVG to appear, then check for the title text or a trace count. The main SVG has the class `main-svg` in the plotly.js output, which is a stable hook for a smoke test.

```ts
import { test, expect } from "@playwright/test";

test("revenue chart renders", async ({ page }) => {
  await page.goto("/revenue");
  await expect(page.locator(".main-svg").first()).toBeVisible();
  await expect(page.getByText("Revenue by region")).toBeVisible();
});
```

## 84: How do you set colors per trace and per point?

Set `marker.color` on a trace to one color, or to an array with one color per point. Use `line.color` for lines and `fillcolor` for filled areas. Passing an array with the same length as the points gives each point its own color, which is useful for highlighting.

```tsx
<Plot
  data={[
    {
      type: "bar",
      x: ["a", "b", "c"],
      y: [3, 5, 2],
      marker: { color: ["#94a3b8", "#2563eb", "#94a3b8"] },
    },
  ]}
/>
```

## 85: How do you format hover text with hovertemplate?

Set `hovertemplate` on the trace. Placeholders such as `%{x}` and `%{y}` are replaced with the point values, and `<extra></extra>` removes the secondary box that shows the trace name. Use `hoverinfo: 'skip'` to remove hover entirely for a trace that is only decoration.

```tsx
<Plot
  data={[
    {
      type: "scatter",
      mode: "markers",
      x: [1, 2],
      y: [1200, 980],
      hovertemplate: "Day %{x}<br>Sales $%{y:,.0f}<extra></extra>",
    },
  ]}
/>
```

## 86: How do you add annotations and shapes from React state?

Put `annotations` and `shapes` in the layout, built from your state. Each annotation has `x`, `y` and `text`, and shapes have a `type` such as `line` or `rect`. Changing the state changes the layout identity, so the wrapper redraws with the new labels.

```tsx
const layout = useMemo(
  () => ({
    annotations: peaks.map((p) => ({
      x: p.x,
      y: p.y,
      text: `Peak ${p.y}`,
      showarrow: true,
    })),
    shapes: [
      {
        type: "line",
        x0: 0,
        x1: 10,
        y0: target,
        y1: target,
        line: { dash: "dot" },
      },
    ],
  }),
  [peaks, target],
);
```

## 87: How do you draw a secondary y axis?

Add a second trace with `yaxis: 'y2'`, and define `yaxis2` in the layout with `overlaying: 'y'` and `side: 'right'`. Each trace points to its axis by name, so one plot can show two units. Give the axes titles, or readers cannot tell which line uses which scale.

```tsx
<Plot
  data={[
    { type: "scatter", name: "Revenue", x: [1, 2, 3], y: [10, 12, 15] },
    {
      type: "scatter",
      name: "Margin %",
      x: [1, 2, 3],
      y: [22, 19, 25],
      yaxis: "y2",
    },
  ]}
  layout={{
    yaxis: { title: { text: "Revenue" } },
    yaxis2: { title: { text: "Margin %" }, overlaying: "y", side: "right" },
  }}
/>
```

## 88: How do you put an axis on a log scale?

Set `type: 'log'` on the axis that needs it. Log scales cannot show zero or negative values, so filter or shift those values before you pass them in. Check that the axis title says the scale is logarithmic, because readers often misread the spacing.

```tsx
<Plot
  data={[{ type: "scatter", x: [1, 10, 100, 1000], y: [2, 20, 200, 2000] }]}
  layout={{ xaxis: { type: "log" }, yaxis: { type: "log" } }}
/>
```

## 89: How do you show a time series with a date axis?

Pass the x values as ISO date strings, such as `'2026-01-01'`, and plotly.js picks a date axis from them. Use `xaxis.type: 'date'` if you want to be explicit, and set `tickformat` for the label style. Keep the timestamps in one time zone before you format them, or the axis labels shift by a day.

```tsx
<Plot
  data={[
    {
      type: "scatter",
      mode: "lines",
      x: ["2026-01-01", "2026-01-02", "2026-01-03"],
      y: [4, 6, 5],
    },
  ]}
  layout={{ xaxis: { type: "date", tickformat: "%b %d" } }}
/>
```

## 90: How do you make the chart accessible to screen readers?

Give the chart a text alternative next to it, because the SVG output has little semantic content. Wrap the chart in a `<figure>` with a `<figcaption>` that states the main finding. Mark the wrapper with `role="img"` and an `aria-label` only when the text alternative is complete, since that role hides the children from assistive technology.

```tsx
<figure>
  <figcaption id="rev-caption">
    Revenue grew 18 percent from Q1 to Q4, led by the North region.
  </figcaption>
  <Plot
    data={data}
    layout={{ title: { text: "Revenue by quarter" } }}
    divId="rev-chart"
  />
</figure>
```

## 91: How do you give the same data in a table for accessibility?

Render a real `<table>` from the same data that feeds the chart. Users who cannot read the chart, including those who use screen readers, get the values in a form they can navigate. Put the table behind a toggle if it would crowd the layout, and keep both views in sync by building them from one array.

```tsx
export function ChartWithTable({
  rows,
}: {
  rows: { label: string; value: number }[];
}) {
  return (
    <>
      <Plot
        data={[
          {
            type: "bar",
            x: rows.map((r) => r.label),
            y: rows.map((r) => r.value),
          },
        ]}
      />
      <table>
        <caption>Values behind the chart</caption>
        <thead>
          <tr>
            <th scope="col">Label</th>
            <th scope="col">Value</th>
          </tr>
        </thead>
        <tbody>
          {rows.map((r) => (
            <tr key={r.label}>
              <td>{r.label}</td>
              <td>{r.value}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </>
  );
}
```

## 92: How do you keep chart colors consistent with the app theme?

Store the palette in one module, and use the same values for the app's CSS and the chart's `colorway`. The `colorway` layout option sets the default colors for traces that do not set their own. Read the CSS variables in the component when the theme changes, so the chart follows a light or dark switch.

```tsx
const palette = ["#2563eb", "#16a34a", "#f59e0b", "#dc2626"];

<Plot data={data} layout={{ colorway: palette }} />;
```

## 93: How do you switch the chart between light and dark mode?

Compute the layout from the current theme, so the background, font and grid colors come from one function. Update the layout when the theme changes, which is a normal prop change that the wrapper handles. Avoid setting these colors in `data` traces, because each trace then needs its own update.

```tsx
const themeLayout = (dark: boolean) => ({
  paper_bgcolor: dark ? "#0f172a" : "#ffffff",
  plot_bgcolor: dark ? "#0f172a" : "#ffffff",
  font: { color: dark ? "#e2e8f0" : "#0f172a" },
});

<Plot
  data={data}
  layout={{ ...themeLayout(isDark), title: { text: "Usage" } }}
/>;
```

## 94: How do you code-split the chart so it loads only where it is used?

Load the component with `React.lazy` and wrap it in `Suspense`. The chart and plotly.js then go into a separate chunk that the browser downloads only when that page renders. Put the lazy import in one module, so every page that uses the chart shares the same chunk.

```tsx
import { lazy, Suspense } from "react";

const SalesChart = lazy(() => import("./SalesChart"));

export function ReportPage() {
  return (
    <Suspense fallback={<p>Loading chart…</p>}>
      <SalesChart />
    </Suspense>
  );
}
```

## 95: How do you show a fallback when the chart fails?

Use `onError` to store the error, and render a message in its place. An error boundary does not catch these failures, because the wrapper reports them from a promise, so the state approach is the one that works. Log the error with the data source so you can see which input caused it.

```tsx
const [failed, setFailed] = useState(false);

return failed ? (
  <p role="alert">The chart could not be drawn. Try refreshing the page.</p>
) : (
  <Plot data={data} onError={() => setFailed(true)} />
);
```

## 96: How do you handle an empty or missing dataset?

Check for empty input before you build the trace, and show a message instead of a blank chart. An empty `data` array draws an empty axis frame, which looks like a bug to users. Use `null` in arrays for gaps, because plotly.js treats `null` as a missing value.

```tsx
if (rows.length === 0) return <p>No data for this range.</p>;

return <Plot data={[{ type: "scatter", x, y }]} />;
```

## 97: Does Plot work under React StrictMode?

Yes. StrictMode mounts, unmounts and remounts each component in development, and the wrapper's cleanup purges the graph and resets its internal refs, so the second mount draws the chart again. Expect `onInitialized` to run twice in development, and keep it free of side effects that you cannot repeat, such as sending analytics.

## 98: How do you load chart data with TanStack Query?

Pass the query's `data` to `Plot`, and use the `isPending` flag for the loading state. Query keeps the result in a stable object between renders, so the chart redraws only when the data changes. Set `placeholderData` to keep the old chart visible while the next dataset loads.

```tsx
import { useQuery } from "@tanstack/react-query";
import Plot from "react-plotly.js";

export function Revenue({ year }: { year: number }) {
  const { data, isPending } = useQuery({
    queryKey: ["revenue", year],
    queryFn: () => fetch(`/api/revenue?year=${year}`).then((r) => r.json()),
  });
  if (isPending) return <p>Loading…</p>;
  return <Plot data={[{ type: "bar", x: data.labels, y: data.values }]} />;
}
```

## 99: How do you format axis tick labels as currency or percent?

Use `tickprefix` and `ticksuffix` for a symbol or unit, and `tickformat` for number formats such as `,.0f` or `.0%`. The format string follows d3-format syntax, which plotly.js uses for numeric axes. Set the same format on `hovertemplate` so the hover values match the axis.

```tsx
<Plot
  data={[{ type: "bar", x: ["a", "b"], y: [0.12, 0.25] }]}
  layout={{ yaxis: { tickformat: ".0%", ticksuffix: " " } }}
/>
```

## 100: When should you pick a lighter React chart library instead?

Choose a lighter library when the charts are simple, the bundle budget is tight, or you need the chart as React components that are easy to style. Recharts, Chart.js through react-chartjs-2, and Nivo cover typical dashboards with a smaller footprint. Pick react-plotly.js when you need its wide set of chart types, 3D and geographic plots, or the interactive tools plotly.js provides.

# Advanced Questions (101-150)

## 101: How does the wrapper avoid racing Plotly.react calls?

The component keeps a promise chain in a ref, and each `Plotly.react` call waits for the previous one to finish before it starts. Without that chain, two quick prop changes could resolve out of order and leave an older figure on screen. The chain also skips work after unmount, so a late promise cannot draw into a removed element.

## 102: What does onError miss, and how do you surface failed Plotly.react calls?

`onError` receives any rejection from the wrapper's promise chain. That chain also runs your `onInitialized` and `onUpdate` callbacks, so an exception thrown in one of them arrives at `onError` as well, which can look like a plotly.js failure. Wrap the body of your own callbacks in `try` and log it there, so the two kinds of error stay apart.

## 103: What does it mean that the wrapper may mutate data and layout?

The README warns that the component can mutate its `data` and `layout` props when the user interacts with the chart. plotly.js writes its own fields into those objects, so the objects you pass in are not always the ones you get back. React expects props to be read-only, so you should not rely on the identity or the contents of the arrays after a user action.

## 104: How should you handle that mutation warning in state and memoization?

Copy the figure before you store it, and avoid comparing it with `===` to decide whether anything changed. Use `structuredClone` or a targeted copy of the fields you need, and key your memoized values on your own inputs instead of the chart objects. Keep the copy outside the chart's props, so a later redraw cannot change the copy you saved.

```tsx
const onUpdate = (figure: { layout: unknown }) => {
  saved.current = structuredClone(figure.layout);
};
```

## 105: What does the component clean up on unmount?

On unmount, the wrapper calls `onPurge` with the figure, removes its plotly.js update listeners, calls `Plotly.purge` on the graph div, removes the window resize listener, and clears its internal promise and handler refs. That covers the parts plotly.js holds, so you do not need to call `Plotly.purge` yourself. Add your own listeners, such as a `ResizeObserver`, in your own effect and disconnect them in its cleanup.

## 106: How does Plot behave with React 19 StrictMode and effect double-invocation?

In development, StrictMode runs each effect, its cleanup and then the effect again. The cleanup purges the chart and resets the internal `prevRef` to `null`, so the second effect run performs a full initialization. The result is one extra draw in development and no leaked listeners. Do not rely on the first mount's state, because the second mount starts from the same props.

## 107: Why does the default import fail during server-side rendering?

The default entry imports plotly.js when the module loads, and plotly.js expects browser globals such as `self` and `window`. In a plain Node.js process, importing `react-plotly.js` throws `ReferenceError: self is not defined` before any component renders. In Next.js, load the component with `dynamic(() => import('react-plotly.js'), { ssr: false })` so the server never evaluates the module.

```tsx
import dynamic from "next/dynamic";

const Plot = dynamic(() => import("react-plotly.js"), { ssr: false });

export function Chart(props: { data: unknown[] }) {
  return <Plot {...props} />;
}
```

## 108: How do you render the component on the server without a browser?

Import the factory on the server, and load plotly.js only when you need to build the component. The factory module itself does not touch the DOM, so a server render of a component built with a stub object produces the wrapper `div` with `position:relative;display:inline-block`. Use a dynamic import for plotly.js, so the server never evaluates it.

```ts
import createPlotlyComponent from "react-plotly.js/factory";

export async function loadPlot() {
  const { default: Plotly } = await import("plotly.js-cartesian-dist-min");
  return createPlotlyComponent(Plotly);
}
```

## 109: How do you avoid a hydration mismatch with a chart?

Render the same placeholder on the server and the first client render, then mount the chart after the component has mounted. The mismatch happens when the server output differs from the client output, which a chart that depends on the window size can cause. A `useEffect` that sets a `mounted` flag keeps the first render identical on both sides.

```tsx
"use client";

import { useEffect, useState } from "react";
import Plot from "react-plotly.js";

export function Client({ data }: { data: unknown[] }) {
  const [mounted, setMounted] = useState(false);
  useEffect(() => setMounted(true), []);
  return mounted ? <Plot data={data} /> : <div style={{ height: 360 }} />;
}
```

## 110: How do you show a static image first and swap in the interactive chart?

Render a server-generated image, such as a PNG made with a build step or a headless browser, in the same box as the chart. Keep the image above the chart until `onInitialized` fires, then hide it. Using the same width and height for both keeps the page from jumping when the chart replaces the image.

```tsx
"use client";

import { useState } from "react";
import Plot from "react-plotly.js";

export function Hybrid({ src, data }: { src: string; data: unknown[] }) {
  const [ready, setReady] = useState(false);
  return (
    <div style={{ position: "relative", width: 640, height: 360 }}>
      {!ready && (
        <img
          src={src}
          alt=""
          width={640}
          height={360}
          style={{ position: "absolute", inset: 0 }}
        />
      )}
      <Plot
        data={data}
        layout={{ width: 640, height: 360 }}
        onInitialized={() => setReady(true)}
      />
    </div>
  );
}
```

## 111: How do you avoid re-rendering the chart on every hover event?

Hover events fire many times per second, so a state update on each one re-renders the parent and the chart. Keep the hover target in a ref when no other part of the UI needs it, or update state only when the point changes. Memoize the `data` and `layout` objects so the wrapper does not redraw when only the hover label changed.

```tsx
const last = useRef<number | null>(null);

<Plot
  data={data}
  onHover={(e) => {
    const index = e.points[0]?.pointNumber ?? null;
    if (index !== last.current) {
      last.current = index;
      setLabel(String(index));
    }
  }}
/>;
```

## 112: How do you draw large datasets quickly?

Use `scattergl` instead of `scatter` for many points, because it draws with WebGL. Build the arrays once per data change rather than appending point by point on each render. For very large series, aggregate or decimate on the server, because a chart with millions of SVG nodes is slow to draw and hard to read.

```tsx
<Plot
  data={[
    {
      type: "scattergl",
      mode: "markers",
      x: xs,
      y: ys,
      marker: { size: 3 },
    },
  ]}
/>
```

## 113: How do you reduce the data before it reaches the chart?

Bin, average or sample the points in the server or in a worker before passing them to `Plot`. A line chart with a few hundred points per pixel shows the same shape as the full series, and it costs much less to build and redraw. Keep the full data on the server so the user can still zoom into the detail when they need it.

```ts
// Keep every 10th point and always keep the last one
export function thin(xs: number[], ys: number[], step = 10) {
  const outX: number[] = [];
  const outY: number[] = [];
  for (let i = 0; i < xs.length; i += step) {
    outX.push(xs[i]);
    outY.push(ys[i]);
  }
  if (xs.length && (xs.length - 1) % step !== 0) {
    outX.push(xs.at(-1)!);
    outY.push(ys.at(-1)!);
  }
  return { x: outX, y: outY };
}
```

## 114: How does a custom bundle limit the trace types you can use at runtime?

A partial bundle only registers the trace modules it was built with. A `choropleth` or `sankey` trace sent to a cartesian bundle has no registered module, so plotly.js fails to draw it, and the error reaches `onError` or disappears silently. Treat the trace types as a contract between the data layer and the bundle, and check that contract in tests.

## 115: How do you verify that a custom bundle covers every trace type you use?

Collect the `type` values from your trace factories, then compare them with the list in the bundle's documentation in a test. Fail the build when a new trace type appears without a matching bundle. This keeps the bundle small and stops the failure from reaching users.

```ts
import { describe, it, expect } from "vitest";
import { allTraceTypes } from "./charts";

const cartesian = new Set([
  "bar",
  "box",
  "contour",
  "heatmap",
  "histogram",
  "histogram2d",
  "histogram2dcontour",
  "image",
  "pie",
  "scatter",
  "scatterternary",
  "violin",
]);

it("uses only traces in the cartesian bundle", () => {
  for (const type of allTraceTypes()) expect(cartesian.has(type)).toBe(true);
});
```

## 116: What are the trade-offs of loading plotly.js from a CDN in production?

A CDN lets the browser cache plotly.js across sites and keeps the app bundle small. The cost is a second network origin you depend on, a separate version to keep in sync with the wrapper, and no tree-shaking. Use a versioned URL, add a Subresource Integrity hash if your CDN supplies one, and keep the build's plotly.js version in your lock file for tests.

## 117: How do you keep the wrapper and the CDN plotly.js version in step?

The factory accepts any plotly.js object, so the risk is a version mismatch between the global script and the wrapper you build. Record both versions in one place, such as your README or a constant that the page template reads. Check the wrapper's peer range, which requires plotly.js 3.0.0 or newer.

## 118: How do you render several charts on one page without id clashes?

Give each chart a unique `divId`. Duplicate ids break `document.getElementById` lookups and any CSS selector that targets the chart. `useId` gives a unique value that stays the same between server and client, but it contains colons, so escape it when you use it in a CSS selector.

```tsx
import { useId } from "react";
import Plot from "react-plotly.js";

export function Card({ data }: { data: unknown[] }) {
  const id = useId();
  return <Plot divId={`chart-${id}`} data={data} />;
}
```

## 119: How do you keep memory flat when a page shows many charts?

Each chart keeps its own SVG, listeners and data, so a list of 200 charts uses a lot of memory. Render only the charts near the viewport with an intersection observer, and unmount the ones that scroll away so the wrapper purges them. Keep the data for off-screen charts in your store, not in the chart objects.

```tsx
import { useEffect, useRef, useState } from "react";
import Plot from "react-plotly.js";

export function LazyChart({ data }: { data: unknown[] }) {
  const ref = useRef<HTMLDivElement>(null);
  const [visible, setVisible] = useState(false);

  useEffect(() => {
    const observer = new IntersectionObserver(([entry]) =>
      setVisible(entry.isIntersecting),
    );
    if (ref.current) observer.observe(ref.current);
    return () => observer.disconnect();
  }, []);

  return (
    <div ref={ref} style={{ height: 300 }}>
      {visible && (
        <Plot
          data={data}
          style={{ width: "100%", height: "100%" }}
          layout={{ autosize: true }}
        />
      )}
    </div>
  );
}
```

## 120: How do you put charts inside a virtualized list?

Give each row a fixed or measured height, and keep the chart inside the row's box so the virtualizer can compute offsets. Set the chart's `autosize` and a `ResizeObserver` on the row, so the chart follows the row's measured size. Unmount charts that leave the window, which the purge in the wrapper handles.

## 121: What does onWebGlContextLost tell you?

`onWebGlContextLost` maps to `plotly_webglcontextlost`, which fires when the browser drops the WebGL context used by `scattergl`, `scatter3d` and similar traces. Browsers do this when too many WebGL contexts exist on a page or when the GPU resets. Use the event to log the loss and to schedule a remount with the `key` prop.

```tsx
const [epoch, setEpoch] = useState(0);

<Plot
  key={epoch}
  data={data}
  onWebGlContextLost={() => setEpoch((e) => e + 1)}
/>;
```

## 122: How do you recover after a WebGL context loss without a broken chart?

Remount the chart with a new `key` after a short delay, so the browser has time to free the old context. A remount reruns `Plotly.react` on a new graph div, which rebuilds the WebGL state from the data. Cap the retries, because a GPU that keeps failing will otherwise loop forever.

```tsx
const retries = useRef(0);

const onLost = () => {
  if (retries.current++ < 3) setTimeout(() => setEpoch((e) => e + 1), 500);
};
```

## 123: How do you handle untrusted text in titles, labels and hover text?

Treat user-supplied strings as untrusted, because plotly.js renders a limited set of HTML tags in titles, tick labels and hover text. Do not build a `hovertemplate` by concatenating user input, since that puts the input in the template syntax itself. Remove the tags you do not need before the string reaches the chart, and keep long free text out of labels altogether.

```tsx
const plainLabel = (raw: string) => raw.replace(/<[^>]*>/g, "").slice(0, 60);

<Plot data={[{ type: "bar", x: [plainLabel(name)], y: [1] }]} />;
```

## 124: How do you handle missing or NaN values in the data?

Use `null` for a missing point, because plotly.js leaves a gap instead of drawing a line through it. `NaN` and `undefined` do not carry the same meaning, and they can break axis autoscaling or hover text. Convert the values in your data layer, and set `connectgaps: true` on a line trace only when a line through the gap is what you want.

```ts
const clean = (values: (number | undefined)[]) =>
  values.map((v) => (v === undefined || Number.isNaN(v) ? null : v));
```

## 125: Is it safe to store the whole figure from onUpdate in React state?

It works for a small chart, but the figure holds the live objects from the graph div, and each update stores a new reference to them. Those objects are large and mutable, so the state can change under you, and each set can trigger another redraw. Store only the parts you need, such as the axis ranges or the selected ids, and copy them.

## 126: What changed in v3.0.0 for people upgrading from v2?

v3.0.0 dropped plotly.js 1.x and 2.x, so the peer dependency is now `plotly.js` `>=3.0.0`. It also dropped React versions older than 18, and the peer range is `^18.0.0 || ^19.0.0`. The component added `onClickAnywhere` and `onHoverAnywhere` props for the plotly.js 3 events. Expect the plotly.js upgrade to need its own review of your traces and layouts.

## 127: In v3, why did a ref on Plot not give you the graph div?

In v3 the component was a class, and the graph div lived in the instance's `el` field. A ref attached to `<Plot>` pointed at the class instance, not at the graph div, so plotly.js calls that took the element did not work with it. From v4 the component uses `forwardRef`, and the ref resolves to the graph div. Code that relied on the instance must switch to a ref to the div, or use `onInitialized(figure, graphDiv)` to capture the element.

## 128: Do you still need @types/react-plotly.js with v3?

Yes, v3 does not ship its own declaration files, so TypeScript projects used the community `@types/react-plotly.js` package. The current version of that package is 2.6.4. Once you move to v4, remove it, because the package declares `PlotParams`, `Figure` and the callback types itself. Keeping both can give conflicting prop types.

## 129: What changed in v4.0.0?

v4.0.0 is the first release that ships its own TypeScript declarations. It also builds separate ESM and CommonJS files into `dist/`, with an `exports` map that publishes `react-plotly.js/factory` as a subpath. The `Plot` component uses `forwardRef`, so a ref reaches the graph div. The README moved to function component examples, and the factory is described as a public customization path.

## 130: What replaced onClickAnywhere and onHoverAnywhere in v4.1.0?

v4.1.0 removed the `onClickAnywhere` and `onHoverAnywhere` props from the typings and the factory. Set `clickanywhere` or `hoveranywhere` in the layout, then use `onClick` and `onHover`, which fire with an empty `points` array for blank areas. Check your handlers after the upgrade, since a prop that was typed before now fails to compile.

```tsx
// v4.0.x
<Plot layout={{}} onClickAnywhere={(e) => handle(e)} />

// v4.1.0 and later
<Plot layout={{ clickanywhere: true }} onClick={(e) => handle(e)} />
```

## 131: Which event props did v4.1.0 add?

v4.1.0 added `onAnimating`, `onBeforePlot`, `onIcicleClick`, `onLegendTitleClick`, `onLegendTitleDoubleClick`, `onTransitioned` and `onTreemapClick`. Each maps to the plotly.js event of the same name in lower case with a `plotly_` prefix. Add each one only where the chart uses the matching trace type or interaction.

## 132: How do you migrate a v2 class-component app to the current version?

Move to plotly.js 3 first, then React 18 or 19, then the wrapper's current version. Replace the class with a function component, and turn `this.setState(figure)` into a `useState` setter passed to `onInitialized` and `onUpdate`. Remove `@types/react-plotly.js` once the wrapper ships its own types, and check the plotly.js 3 migration notes for changed attributes.

```tsx
import React, { useState } from "react";
import Plot from "react-plotly.js";
import type { Figure } from "react-plotly.js";

// Legacy v2 pattern
class LegacyChart extends React.Component<
  {},
  { data: unknown[]; layout: unknown }
> {
  state = { data: [], layout: {} };
  render() {
    return (
      <Plot
        data={this.state.data}
        layout={this.state.layout}
        onUpdate={(f) => this.setState(f)}
      />
    );
  }
}

// Current pattern
export function Chart() {
  const [figure, setFigure] = useState<Figure>({
    data: [],
    layout: {},
    frames: null,
  });
  return (
    <Plot
      data={figure.data}
      layout={figure.layout}
      frames={figure.frames ?? undefined}
      onUpdate={setFigure}
    />
  );
}
```

## 133: Why does the README keep showing onUpdate and onInitialized together?

Passing the same setter to both callbacks keeps React state in sync with the chart, whether the figure came from the first draw or from a later change. The pattern is the wrapper's documented way to remember state, since the wrapper does not merge its own state with the props. Pair it with the caveat about mutated objects, and copy values you need before you store them long term.

## 134: How do you resize a plot after a CSS transition finishes?

Listen for `transitionend` on the container, then call `Plotly.Plots.resize` on the graph div. A `ResizeObserver` fires on every frame of the transition, which means many redraws for one change. Listening to `transitionend` gives one resize at the final size.

```tsx
useEffect(() => {
  const el = containerRef.current;
  const onEnd = () => {
    if (plotRef.current) Plotly.Plots.resize(plotRef.current);
  };
  el?.addEventListener("transitionend", onEnd);
  return () => el?.removeEventListener("transitionend", onEnd);
}, []);
```

## 135: How does Plot interact with Suspense and concurrent rendering?

React can render a component more than once before it commits, and it can discard the result. The wrapper does its drawing in effects and promise callbacks, not during render, so a discarded render never touches the chart. Avoid side effects in your own render code that build data with random values, because each render then produces different props and redraws.

## 136: A dashboard with 20 charts is slow to load. What do you check first?

Measure first with the browser profiler, then check whether all 20 charts draw at once. Charts that are off screen should wait until they are visible, and the plotly.js bundle should be shared by one lazy chunk. Look for unstable props, such as inline `layout` objects, that cause each parent render to redraw every chart.

## 137: A chart goes blank after a data update. What is your checklist?

Check whether the new `data` array has a new identity, since a mutated array does not trigger a redraw. Look for `null` or `NaN` values that plotly.js cannot place, and watch `onError` for a rejected `Plotly.react`. Confirm that the trace types exist in your bundle, and that the container still has a size.

## 138: The zoom resets every time the parent re-renders. How do you fix it?

Give `layout` a stable identity with `useMemo`, and set `uirevision` to a value that changes only when the dataset changes. A new layout object without a matching `uirevision` makes plotly.js treat the figure as new, which resets the view. Check that the `key` is not changing on each render either.

```tsx
const layout = useMemo(
  () => ({ uirevision: datasetId, title: { text: title } }),
  [datasetId, title],
);
```

## 139: The onUpdate handler causes an infinite render loop. Why, and how do you stop it?

`onUpdate` runs after every redraw, and a `setState` that stores a new figure object changes the props. The new props can trigger another redraw, which calls `onUpdate` again. Store only the values that changed, compare them with the stored ones before you set state, and leave out callbacks that run on every relayout.

```tsx
const onUpdate = (figure: { layout: { xaxis?: { range?: number[] } } }) => {
  const range = figure.layout.xaxis?.range;
  setRange((prev) => (prev?.join() === range?.join() ? prev : range));
};
```

## 140: How do you export many charts into one PDF report?

Export each chart with `Plotly.toImage` as an image at the report's size, then pass the PNGs to a PDF library on the server or in the browser. Render the charts at a fixed width, so the layout of the report does not depend on the screen. Keep the export code in one function, so the screen and report versions use the same layout.

```ts
import Plotly from "plotly.js";

export async function chartImages(elements: HTMLDivElement[]) {
  return Promise.all(
    elements.map((el) =>
      Plotly.toImage(el, { format: "png", width: 1000, height: 500 }),
    ),
  );
}
```

## 141: How do you handle a live stream at one update per second?

Use `Plotly.extendTraces` with `maxPoints` to append each sample and drop the old ones, instead of rebuilding `data` on each tick. Batch the samples when the feed is faster than the screen, and redraw on an animation frame. Keep the chart's own data as the source of truth, since your React state would otherwise copy every sample.

## 142: The same chart opens twice in a modal. What can go wrong?

Two charts that share a `divId` break id lookups, so give each open modal a unique `divId` and `key`. Rely on unmount to purge the chart when the modal closes, and remove any event listeners you added yourself in the same cleanup.

## 143: A Next.js page shows a hydration warning around a chart. What do you change?

The warning usually means the server HTML differs from the first client render, such as a chart that reads the window width during render. Move the size check into an effect, render a fixed placeholder on both sides, and mount the chart after the first render. Load the chart with `dynamic` and `ssr: false` when it needs the browser.

## 144: Why does the chart overflow its flex or grid cell?

A flex or grid item has a minimum width of its content by default, so a wide chart pushes the cell wider. Set `min-width: 0` on the item, and give the chart's wrapper `width: 100%`. Then `autosize` can read the real cell width instead of the chart's last size.

```tsx
<div className="grid grid-cols-2 gap-4">
  <div className="min-w-0">
    <Plot
      data={data}
      layout={{ autosize: true }}
      style={{ width: "100%", height: 320 }}
      useResizeHandler
    />
  </div>
</div>
```

## 145: What does Plotly.react do that a full redraw would not?

`Plotly.react` diffs the new figure against the one already drawn, and updates only the parts that changed. It reuses what it can from the existing figure, and the user's view survives when `uirevision` is set. A full redraw, such as `Plotly.newPlot`, discards the state and rebuilds everything, which is slower and resets interactive changes.

## 146: When should you choose react-plotly.js over Recharts, ECharts or Highcharts?

Choose react-plotly.js for scientific or statistical charts, 3D plots, contour and heatmap work, and when you want plotly.js's interaction tools without building them. Recharts suits simple, React-first dashboards with small bundles. ECharts and Highcharts cover large dashboards with their own widgets and licensing terms, so compare the bundle size and features for your case.

## 147: What licensing points should you check before shipping react-plotly.js?

Both react-plotly.js and plotly.js are MIT licensed, so you can ship them in commercial products. Keep the license files in your bundle or your third-party notices, as your legal review requires. Plotly also sells separate hosted and enterprise products with their own terms, so the MIT license of the wrapper does not cover them.

## 148: How do you keep chart colors readable for color-blind users?

Pick a palette designed for color vision deficiency, such as one of the colorblind-safe sets, and use it through `colorway`. Add a second cue, such as marker shapes or dash patterns, so color is not the only way to tell traces apart. Test the contrast of the labels and gridlines against the background too.

```tsx
const safe = ["#0072B2", "#E69F00", "#009E73", "#CC79A7"];

<Plot
  data={[
    { type: "scatter", name: "A", x, y: yA, marker: { symbol: "circle" } },
    { type: "scatter", name: "B", x, y: yB, marker: { symbol: "square" } },
  ]}
  layout={{ colorway: safe }}
/>;
```

## 149: Should a chart's data come from props, from state or from onInitialized?

Use props or state as the source of truth for data your app owns, and treat the chart as a view of it. Use `onInitialized` and `onUpdate` only to read what the user changed, such as the zoom or the selection. Mixing the two makes it unclear which copy is correct, and that is where stale charts come from.

## 150: How would you design an interactive chart that reports zoom and selection to a parent?

Keep the data in the parent, and pass it down with `useMemo`. Store the zoom range and selected ids in the parent through `onRelayout` and `onSelected`, with each change compared before the set call. Set `uirevision` to the dataset id, so the chart keeps the user's view, and reset the state when the dataset changes.

```tsx
type Row = { x: number; y: number };

export function Explorer({
  datasetId,
  rows,
}: {
  datasetId: string;
  rows: Row[];
}) {
  const [range, setRange] = useState<[number, number] | null>(null);
  const [selected, setSelected] = useState<number[]>([]);

  const data = useMemo(
    () => [
      {
        type: "scatter",
        mode: "markers",
        x: rows.map((r) => r.x),
        y: rows.map((r) => r.y),
      },
    ],
    [rows],
  );
  const layout = useMemo(
    () => ({ uirevision: datasetId, dragmode: "select" }),
    [datasetId],
  );

  return (
    <Plot
      data={data}
      layout={layout}
      onRelayout={(e) => {
        const lo = e["xaxis.range[0]"];
        const hi = e["xaxis.range[1]"];
        if (lo !== undefined && hi !== undefined) setRange([lo, hi]);
      }}
      onSelected={(e) =>
        setSelected(
          (e?.points ?? []).map((p: { pointNumber: number }) => p.pointNumber),
        )
      }
    />
  );
}
```
