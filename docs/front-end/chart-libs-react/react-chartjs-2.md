# react-chartjs-2 Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 interview questions and answers about react-chartjs-2: 50 easy, 50 moderate and 50 advanced. The answers target react-chartjs-2 6.0.2, which wraps Chart.js 4 (peer `chart.js@^4.1.1`) and supports React 16.8 through 19 as its peer range allows. The code uses React function components with hooks and TypeScript, and the Chart.js details refer to the Chart.js 4 API.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is react-chartjs-2?](#1-what-is-react-chartjs-2)
- [2: How does react-chartjs-2 relate to Chart.js?](#2-how-does-react-chartjs-2-relate-to-chartjs)
- [3: How do you install react-chartjs-2 and Chart.js?](#3-how-do-you-install-react-chartjs-2-and-chartjs)
- [4: Which React versions does react-chartjs-2 v6 support?](#4-which-react-versions-does-react-chartjs-2-v6-support)
- [5: Which Chart.js version does react-chartjs-2 v6 need?](#5-which-chartjs-version-does-react-chartjs-2-v6-need)
- [6: Which chart components does react-chartjs-2 export?](#6-which-chart-components-does-react-chartjs-2-export)
- [7: How do you import a typed chart component such as Line?](#7-how-do-you-import-a-typed-chart-component-such-as-line)
- [8: What does the generic Chart component do?](#8-what-does-the-generic-chart-component-do)
- [9: What is the difference between the generic Chart component and the typed components?](#9-what-is-the-difference-between-the-generic-chart-component-and-the-typed-components)
- [10: Which props does every chart component need?](#10-which-props-does-every-chart-component-need)
- [11: What shape does the data prop have?](#11-what-shape-does-the-data-prop-have)
- [12: What does the type prop do on the generic Chart component?](#12-what-does-the-type-prop-do-on-the-generic-chart-component)
- [13: What does the options prop do?](#13-what-does-the-options-prop-do)
- [14: What does the plugins prop do?](#14-what-does-the-plugins-prop-do)
- [15: How do the width and height props work?](#15-how-do-the-width-and-height-props-work)
- [16: What element does react-chartjs-2 render?](#16-what-element-does-react-chartjs-2-render)
- [17: Why does the canvas have role img and how do you label it?](#17-why-does-the-canvas-have-role-img-and-how-do-you-label-it)
- [18: What is the fallbackContent prop?](#18-what-is-the-fallbackcontent-prop)
- [19: How do you pass a className or style to the chart?](#19-how-do-you-pass-a-classname-or-style-to-the-chart)
- [20: How do you render a Bar chart?](#20-how-do-you-render-a-bar-chart)
- [21: How do you render a Doughnut chart?](#21-how-do-you-render-a-doughnut-chart)
- [22: How do you render a Pie chart?](#22-how-do-you-render-a-pie-chart)
- [23: How do you render a Scatter chart?](#23-how-do-you-render-a-scatter-chart)
- [24: How do you render a Bubble chart?](#24-how-do-you-render-a-bubble-chart)
- [25: How do you render a Radar chart?](#25-how-do-you-render-a-radar-chart)
- [26: How do you render a PolarArea chart?](#26-how-do-you-render-a-polararea-chart)
- [27: How do you show or hide the legend?](#27-how-do-you-show-or-hide-the-legend)
- [28: How do you add a chart title?](#28-how-do-you-add-a-chart-title)
- [29: How do you turn off animations?](#29-how-do-you-turn-off-animations)
- [30: How do you start a y axis at zero?](#30-how-do-you-start-a-y-axis-at-zero)
- [31: How do you set colors for a dataset?](#31-how-do-you-set-colors-for-a-dataset)
- [32: Why is the chart blank when no Chart.js components are registered?](#32-why-is-the-chart-blank-when-no-chartjs-components-are-registered)
- [33: What does the error that says an element is not registered mean?](#33-what-does-the-error-that-says-an-element-is-not-registered-mean)
- [34: What does the error about a scale not being registered mean?](#34-what-does-the-error-about-a-scale-not-being-registered-mean)
- [35: How do you register everything with chart.js/auto?](#35-how-do-you-register-everything-with-chartjsauto)
- [36: What is the ref prop on a chart component?](#36-what-is-the-ref-prop-on-a-chart-component)
- [37: How do you type a ref for a Line chart?](#37-how-do-you-type-a-ref-for-a-line-chart)
- [38: How do you read the Chart.js instance from a ref?](#38-how-do-you-read-the-chartjs-instance-from-a-ref)
- [39: What is the default value of redraw?](#39-what-is-the-default-value-of-redraw)
- [40: What is the default value of datasetIdKey?](#40-what-is-the-default-value-of-datasetidkey)
- [41: Does the chart resize when the window resizes?](#41-does-the-chart-resize-when-the-window-resizes)
- [42: How do you set maintainAspectRatio?](#42-how-do-you-set-maintainaspectratio)
- [43: Are tooltips enabled by default?](#43-are-tooltips-enabled-by-default)
- [44: How do you set the x axis labels?](#44-how-do-you-set-the-x-axis-labels)
- [45: What is the difference between labels and x and y point data?](#45-what-is-the-difference-between-labels-and-x-and-y-point-data)
- [46: How do you wrap a chart in your own React component?](#46-how-do-you-wrap-a-chart-in-your-own-react-component)
- [47: Why is the chart empty when its parent has no height?](#47-why-is-the-chart-empty-when-its-parent-has-no-height)
- [48: How do you show a chart only after data loads?](#48-how-do-you-show-a-chart-only-after-data-loads)
- [49: Does react-chartjs-2 render charts on the server?](#49-does-react-chartjs-2-render-charts-on-the-server)
- [50: Which license does react-chartjs-2 use?](#50-which-license-does-react-chartjs-2-use)

### Moderate Questions (51-100)

- [51: How do you update chart data when React state changes?](#51-how-do-you-update-chart-data-when-react-state-changes)
- [52: Why does react-chartjs-2 update the chart in an effect?](#52-why-does-react-chartjs-2-update-the-chart-in-an-effect)
- [53: What is the datasetIdKey prop and when do you need it?](#53-what-is-the-datasetidkey-prop-and-when-do-you-need-it)
- [54: Why do datasets merge into one when labels are empty?](#54-why-do-datasets-merge-into-one-when-labels-are-empty)
- [55: How does the wrapper match datasets between renders?](#55-how-does-the-wrapper-match-datasets-between-renders)
- [56: Why would you use an id as datasetIdKey?](#56-why-would-you-use-an-id-as-datasetidkey)
- [57: What is the redraw prop and when should you use it?](#57-what-is-the-redraw-prop-and-when-should-you-use-it)
- [58: What is the cost of setting redraw to true?](#58-what-is-the-cost-of-setting-redraw-to-true)
- [59: What is the updateMode prop?](#59-what-is-the-updatemode-prop)
- [60: How do you change animations only for updates?](#60-how-do-you-change-animations-only-for-updates)
- [61: Why does a new data object on each render trigger an update?](#61-why-does-a-new-data-object-on-each-render-trigger-an-update)
- [62: How do you avoid unnecessary chart updates?](#62-how-do-you-avoid-unnecessary-chart-updates)
- [63: How do you add a dataset at runtime?](#63-how-do-you-add-a-dataset-at-runtime)
- [64: How do you remove a dataset at runtime?](#64-how-do-you-remove-a-dataset-at-runtime)
- [65: Why does removing a key from options not remove it from the chart?](#65-why-does-removing-a-key-from-options-not-remove-it-from-the-chart)
- [66: How do you reset options to their defaults?](#66-how-do-you-reset-options-to-their-defaults)
- [67: Why does changing the plugins prop not apply to the chart?](#67-why-does-changing-the-plugins-prop-not-apply-to-the-chart)
- [68: How do you write an inline plugin for react-chartjs-2?](#68-how-do-you-write-an-inline-plugin-for-react-chartjs-2)
- [69: How do you put text in the middle of a doughnut chart?](#69-how-do-you-put-text-in-the-middle-of-a-doughnut-chart)
- [70: How do you handle click events on a chart?](#70-how-do-you-handle-click-events-on-a-chart)
- [71: What does getElementAtEvent return?](#71-what-does-getelementatevent-return)
- [72: What does getElementsAtEvent return?](#72-what-does-getelementsatevent-return)
- [73: What does getDatasetAtEvent return?](#73-what-does-getdatasetatevent-return)
- [74: How do you change the cursor when a chart element is hovered?](#74-how-do-you-change-the-cursor-when-a-chart-element-is-hovered)
- [75: How do you handle clicks through options instead of the onClick prop?](#75-how-do-you-handle-clicks-through-options-instead-of-the-onclick-prop)
- [76: How do you format tooltip labels?](#76-how-do-you-format-tooltip-labels)
- [77: How do you set the y axis maximum from the data?](#77-how-do-you-set-the-y-axis-maximum-from-the-data)
- [78: How do you use a time scale with react-chartjs-2?](#78-how-do-you-use-a-time-scale-with-react-chartjs-2)
- [79: How do you make a chart responsive in a flexbox layout?](#79-how-do-you-make-a-chart-responsive-in-a-flexbox-layout)
- [80: How do you size a chart to fit a CSS grid cell?](#80-how-do-you-size-a-chart-to-fit-a-css-grid-cell)
- [81: How do you give a chart a fixed size that ignores the container?](#81-how-do-you-give-a-chart-a-fixed-size-that-ignores-the-container)
- [82: Should you call destroy on the chart yourself?](#82-should-you-call-destroy-on-the-chart-yourself)
- [83: Why does the chart get created twice in React StrictMode?](#83-why-does-the-chart-get-created-twice-in-react-strictmode)
- [84: How do you build a custom legend with React?](#84-how-do-you-build-a-custom-legend-with-react)
- [85: How do you hide one dataset without removing it?](#85-how-do-you-hide-one-dataset-without-removing-it)
- [86: How do you use the generic Chart component with a type chosen at runtime?](#86-how-do-you-use-the-generic-chart-component-with-a-type-chosen-at-runtime)
- [87: How do you write a typed wrapper around Line?](#87-how-do-you-write-a-typed-wrapper-around-line)
- [88: How do you type the data for a Bar chart?](#88-how-do-you-type-the-data-for-a-bar-chart)
- [89: How do you type a custom plugin?](#89-how-do-you-type-a-custom-plugin)
- [90: How do you test a react-chartjs-2 component?](#90-how-do-you-test-a-react-chartjs-2-component)
- [91: Why does a chart test fail with a canvas error in jsdom?](#91-why-does-a-chart-test-fail-with-a-canvas-error-in-jsdom)
- [92: How do you mock react-chartjs-2 in unit tests?](#92-how-do-you-mock-react-chartjs-2-in-unit-tests)
- [93: Are snapshot tests useful for charts?](#93-are-snapshot-tests-useful-for-charts)
- [94: How do you make a chart accessible?](#94-how-do-you-make-a-chart-accessible)
- [95: How do you use react-chartjs-2 with the Next.js App Router?](#95-how-do-you-use-react-chartjs-2-with-the-nextjs-app-router)
- [96: How do you avoid server rendering errors with a chart?](#96-how-do-you-avoid-server-rendering-errors-with-a-chart)
- [97: How do you load a chart only in the browser with next/dynamic?](#97-how-do-you-load-a-chart-only-in-the-browser-with-nextdynamic)
- [98: What happens to the chart when the component unmounts?](#98-what-happens-to-the-chart-when-the-component-unmounts)
- [99: How do you render many charts in a list without leaking memory?](#99-how-do-you-render-many-charts-in-a-list-without-leaking-memory)
- [100: How do you draw a gradient fill on a line chart?](#100-how-do-you-draw-a-gradient-fill-on-a-line-chart)

### Advanced Questions (101-150)

- [101: How does react-chartjs-2 create and destroy the Chart.js instance?](#101-how-does-react-chartjs-2-create-and-destroy-the-chartjs-instance)
- [102: Why does the chart get created in an effect and not during render?](#102-why-does-the-chart-get-created-in-an-effect-and-not-during-render)
- [103: How does the ref forwarding work internally?](#103-how-does-the-ref-forwarding-work-internally)
- [104: Why does the ref become null during a type change?](#104-why-does-the-ref-become-null-during-a-type-change)
- [105: Why does importing a typed component call Chart.register?](#105-why-does-importing-a-typed-component-call-chartregister)
- [106: Why does the generic Chart component not register controllers?](#106-why-does-the-generic-chart-component-not-register-controllers)
- [107: How does setDatasets keep dataset objects between updates?](#107-how-does-setdatasets-keep-dataset-objects-between-updates)
- [108: Why does setDatasets copy a dataset without a data array?](#108-why-does-setdatasets-copy-a-dataset-without-a-data-array)
- [109: Why does setLabels copy xLabels and yLabels as well as labels?](#109-why-does-setlabels-copy-xlabels-and-ylabels-as-well-as-labels)
- [110: What are the consequences of Object.assign in setOptions?](#110-what-are-the-consequences-of-objectassign-in-setoptions)
- [111: Why does the wrapper clone data at creation time?](#111-why-does-the-wrapper-clone-data-at-creation-time)
- [112: What is the order of effects in ChartComponent and why does it matter?](#112-what-is-the-order-of-effects-in-chartcomponent-and-why-does-it-matter)
- [113: Why does the wrapper mutate the config instead of recreating the chart?](#113-why-does-the-wrapper-mutate-the-config-instead-of-recreating-the-chart)
- [114: How does updateMode interact with Chart.js transitions?](#114-how-does-updatemode-interact-with-chartjs-transitions)
- [115: What is the trade-off between redraw and incremental updates on large data?](#115-what-is-the-trade-off-between-redraw-and-incremental-updates-on-large-data)
- [116: How do you render a line chart with 100,000 points efficiently?](#116-how-do-you-render-a-line-chart-with-100000-points-efficiently)
- [117: Why is the decimation plugin important for large line charts?](#117-why-is-the-decimation-plugin-important-for-large-line-charts)
- [118: How do you stream real-time data into a chart without rerendering React every frame?](#118-how-do-you-stream-real-time-data-into-a-chart-without-rerendering-react-every-frame)
- [119: When should you update the chart imperatively through the ref?](#119-when-should-you-update-the-chart-imperatively-through-the-ref)
- [120: Why should you avoid putting the chart instance in React state?](#120-why-should-you-avoid-putting-the-chart-instance-in-react-state)
- [121: How do you highlight the same data point across two charts?](#121-how-do-you-highlight-the-same-data-point-across-two-charts)
- [122: How do you add zoom and pan to a react-chartjs-2 chart?](#122-how-do-you-add-zoom-and-pan-to-a-react-chartjs-2-chart)
- [123: How do you export a chart as a PNG?](#123-how-do-you-export-a-chart-as-a-png)
- [124: How do you export a chart to a PDF?](#124-how-do-you-export-a-chart-to-a-pdf)
- [125: Can HTML in data labels be rendered by the chart?](#125-can-html-in-data-labels-be-rendered-by-the-chart)
- [126: How do you render an HTML tooltip safely?](#126-how-do-you-render-an-html-tooltip-safely)
- [127: What are the limits of canvas charts for assistive technology?](#127-what-are-the-limits-of-canvas-charts-for-assistive-technology)
- [128: How do you theme a chart for light and dark mode?](#128-how-do-you-theme-a-chart-for-light-and-dark-mode)
- [129: How do you use CSS variables for dataset colors?](#129-how-do-you-use-css-variables-for-dataset-colors)
- [130: How do you reduce the bundle size of a chart?](#130-how-do-you-reduce-the-bundle-size-of-a-chart)
- [131: Why can importing chart.js/auto increase the bundle size?](#131-why-can-importing-chartjsauto-increase-the-bundle-size)
- [132: How does tree shaking interact with Chart.register side effects?](#132-how-does-tree-shaking-interact-with-chartregister-side-effects)
- [133: How do you migrate from react-chartjs-2 v5 to v6?](#133-how-do-you-migrate-from-react-chartjs-2-v5-to-v6)
- [134: Who is affected by the removal of the CommonJS build in v6?](#134-who-is-affected-by-the-removal-of-the-commonjs-build-in-v6)
- [135: How do you run Jest with react-chartjs-2 v6?](#135-how-do-you-run-jest-with-react-chartjs-2-v6)
- [136: Does react-chartjs-2 work with React 19 and StrictMode in production?](#136-does-react-chartjs-2-work-with-react-19-and-strictmode-in-production)
- [137: When should you choose react-chartjs-2 over ECharts?](#137-when-should-you-choose-react-chartjs-2-over-echarts)
- [138: When should you choose Recharts or Nivo instead of react-chartjs-2?](#138-when-should-you-choose-recharts-or-nivo-instead-of-react-chartjs-2)
- [139: What are the limits of react-chartjs-2 compared with Highcharts?](#139-what-are-the-limits-of-react-chartjs-2-compared-with-highcharts)
- [140: How do you keep plugin licenses under control?](#140-how-do-you-keep-plugin-licenses-under-control)
- [141: How do you test that a click on a bar navigates to another page?](#141-how-do-you-test-that-a-click-on-a-bar-navigates-to-another-page)
- [142: How do you type the event in an onClick handler?](#142-how-do-you-type-the-event-in-an-onclick-handler)
- [143: How do you render a chart inside a Suspense boundary with data fetching?](#143-how-do-you-render-a-chart-inside-a-suspense-boundary-with-data-fetching)
- [144: How do you show a loading state for a chart?](#144-how-do-you-show-a-loading-state-for-a-chart)
- [145: How do you handle an empty dataset gracefully?](#145-how-do-you-handle-an-empty-dataset-gracefully)
- [146: How do you add keyboard navigation to chart elements?](#146-how-do-you-add-keyboard-navigation-to-chart-elements)
- [147: How would you design a reusable chart component API?](#147-how-would-you-design-a-reusable-chart-component-api)
- [148: How do you debug a chart that does not update when state changes?](#148-how-do-you-debug-a-chart-that-does-not-update-when-state-changes)
- [149: How do you handle malformed chart data?](#149-how-do-you-handle-malformed-chart-data)
- [150: How do you design a dashboard with many charts for good performance?](#150-how-do-you-design-a-dashboard-with-many-charts-for-good-performance)

---

# Easy Questions (1-50)

## 1: What is react-chartjs-2?

react-chartjs-2 is a set of React components that wrap Chart.js. You give a component a `data` object and an optional `options` object, and it creates a Chart.js chart on a canvas, keeps it in sync with the props, and destroys it when the component unmounts. The library does not draw anything itself. All rendering, animation and interaction come from Chart.js, and react-chartjs-2 handles the React lifecycle around it.

## 2: How does react-chartjs-2 relate to Chart.js?

Chart.js is a framework-agnostic library that draws charts on an HTML canvas from a plain config object. react-chartjs-2 adds React components on top of it so you can describe a chart with props instead of calling `new Chart(...)` yourself. The Chart.js docs still apply to almost every option, plugin and data shape, so knowing Chart.js is useful even when you use the React wrapper.

## 3: How do you install react-chartjs-2 and Chart.js?

Install both packages, because react-chartjs-2 declares Chart.js as a peer dependency and does not bundle it.

```bash
npm install react-chartjs-2 chart.js
```

The same works with `pnpm add` or `yarn add`. Keep the two packages in the same dependency tree so that your app and the wrapper share one copy of Chart.js.

## 4: Which React versions does react-chartjs-2 v6 support?

The v6 peer dependency range is `react` at `^16.8.0 || ^17.0.0 || ^18.0.0 || ^19.0.0`. The components are plain function components that use `forwardRef`, `useEffect` and `useRef`, so any React version in that range works. Check the peer range in your installed `package.json` when you upgrade, because the wrapper follows React's hook API and not the other way round.

## 5: Which Chart.js version does react-chartjs-2 v6 need?

The peer dependency is `chart.js@^4.1.1`, so Chart.js 4.x is required. The package targets the Chart.js 4 API, and the wrapper README points users of Chart.js 3 to a separate older guide. Install a current 4.x release unless you have a reason to pin an older one.

## 6: Which chart components does react-chartjs-2 export?

The package exports one generic component, `Chart`, plus eight typed components: `Line`, `Bar`, `Radar`, `Doughnut`, `PolarArea`, `Bubble`, `Pie` and `Scatter`. It also exports the event helpers `getElementAtEvent`, `getElementsAtEvent` and `getDatasetAtEvent`, and the `ChartProps` type. There is no `Area` or `Histogram` component, because Chart.js draws those as a `line` or `bar` chart with extra options.

## 7: How do you import a typed chart component such as Line?

Import the named component from the package and render it with the props Chart.js expects. The typed components already know their chart type, so you do not pass a `type` prop.

```tsx
import "chart.js/auto";
import { Line } from "react-chartjs-2";

export function WeeklySignups() {
  return (
    <Line
      data={{
        labels: ["Mon", "Tue", "Wed", "Thu", "Fri"],
        datasets: [{ label: "Signups", data: [12, 19, 7, 15, 22] }],
      }}
    />
  );
}
```

The `import 'chart.js/auto'` line registers every Chart.js controller, scale and plugin, so the scales used by a line chart exist. Section 35 covers this in more detail.

## 8: What does the generic Chart component do?

`Chart` is the general component that takes a `type` prop, such as `"bar"` or `"line"`, and renders whatever chart type you name. It is useful when the chart type comes from configuration or from a user choice at runtime. For a chart whose type is fixed at build time, a typed component reads better and gives stricter TypeScript types.

```tsx
import "chart.js/auto";
import { Chart } from "react-chartjs-2";

type Props = { kind: "bar" | "line" };

export function Dynamic({ kind }: Props) {
  return (
    <Chart
      type={kind}
      data={{
        labels: ["A", "B", "C"],
        datasets: [{ label: "Score", data: [3, 8, 5] }],
      }}
    />
  );
}
```

## 9: What is the difference between the generic Chart component and the typed components?

Both render the same canvas and accept the same props, except that the typed components take no `type` prop. Internally a typed component such as `Line` is `Chart` with `type="line"` already set, and it also calls `Chart.register` for that chart's controller when the module loads. The generic `Chart` does not register any controller, so you must register the controller yourself when you use it.

## 10: Which props does every chart component need?

Every chart needs a `data` prop, and the generic `Chart` also needs a `type` prop. `options`, `plugins`, `redraw`, `datasetIdKey`, `updateMode` and `fallbackContent` are optional. Canvas attributes such as `className`, `style`, `id` and `aria-label` are also accepted and passed to the underlying `canvas` element.

## 11: What shape does the data prop have?

The `data` prop uses the Chart.js data object: an optional `labels` array and a `datasets` array. Each dataset is an object with a `data` array and usually a `label`. The values in `data` depend on the chart type, so a bar chart takes numbers while a scatter chart takes `{ x, y }` points.

```tsx
const data = {
  labels: ["Jan", "Feb", "Mar"],
  datasets: [
    { label: "Revenue", data: [120, 150, 180] },
    { label: "Costs", data: [90, 100, 110] },
  ],
};
```

## 12: What does the type prop do on the generic Chart component?

The `type` prop names the Chart.js chart type, such as `bar`, `line`, `pie` or `scatter`. Chart.js uses it to choose the controller, the default options and the element types. Changing `type` on a mounted component destroys the old chart and creates a new one, so the animation starts again.

## 13: What does the options prop do?

The `options` prop takes a Chart.js `ChartOptions` object, which controls scales, plugins, animation, interaction and layout. It is applied when the chart is created, and later changes are merged into the live chart on the next render. Keep the object outside the render body or memoize it, because a new object on every render causes an update on every render.

```tsx
const options = {
  responsive: true,
  plugins: { legend: { position: "bottom" as const } },
  scales: { y: { beginAtZero: true } },
};
```

## 14: What does the plugins prop do?

The `plugins` prop takes an array of Chart.js plugin objects that are passed to the chart when it is created. Plugins that hook into drawing, such as a custom watermark or a centered label, go here. The array is read only when the chart is created, so changing it later does not add or remove plugins from a running chart. Section 67 explains how to handle that case.

## 15: How do the width and height props work?

The `width` and `height` props set the canvas attributes, and their defaults are 300 and 150 pixels. These values matter only when the chart does not resize itself. With Chart.js `responsive: true`, which is the default, Chart.js sizes the canvas to its parent container, so the attributes act as a starting size.

## 16: What element does react-chartjs-2 render?

Every chart component renders a single `<canvas>` element. Chart.js draws onto that canvas, so the page contains no SVG nodes for the chart. The component passes the props it does not use to the canvas, so you can set `className`, `style` or `id` directly on the chart.

## 17: Why does the canvas have role img and how do you label it?

react-chartjs-2 sets `role="img"` on the canvas so that assistive technology treats the chart as one image. A canvas has no text content of its own, so you should add an `aria-label` that summarises the chart. Section 94 shows a complete accessible example.

```tsx
<Bar
  aria-label="Monthly revenue for 2026, rising from 120 to 180"
  data={data}
/>
```

## 18: What is the fallbackContent prop?

`fallbackContent` is a React node that is rendered as children of the `canvas` element. Browsers that cannot draw a canvas show it instead, and screen readers can read it. It is a good place for a text table or a short description of the data.

```tsx
<Line
  data={data}
  fallbackContent={
    <p>Weekly signups rose from 12 on Monday to 22 on Friday.</p>
  }
/>
```

Nested JSX children do not work as a replacement. The component reads only `fallbackContent`, and a code comment in the typings says the prop may later be replaced by `children`, so check the installed typings before you rely on it.

## 19: How do you pass a className or style to the chart?

Pass `className` and `style` like any other canvas attribute. The values go to the `canvas` element, so the size you set in CSS affects the drawing area, and you should keep the canvas attributes and the CSS size consistent. Setting only CSS sizes without `responsive` can stretch the drawing and blur the text.

```tsx
<Bar className="revenue-chart" style={{ maxHeight: 320 }} data={data} />
```

## 20: How do you render a Bar chart?

Use the `Bar` component with a `labels` array and one or more datasets with numeric values. Bar charts are the most common choice for comparing categories.

```tsx
import "chart.js/auto";
import { Bar } from "react-chartjs-2";

const data = {
  labels: ["Red", "Blue", "Yellow"],
  datasets: [
    {
      label: "Votes",
      data: [12, 19, 3],
      backgroundColor: ["#e11d48", "#2563eb", "#eab308"],
    },
  ],
};

export function Votes() {
  return <Bar data={data} />;
}
```

## 21: How do you render a Doughnut chart?

Use the `Doughnut` component with a single dataset of values. Each value becomes one segment, and the labels name the segments in the legend. A doughnut chart works best with a small number of segments, usually five or fewer.

```tsx
import "chart.js/auto";
import { Doughnut } from "react-chartjs-2";

export function TrafficSources() {
  return (
    <Doughnut
      data={{
        labels: ["Search", "Social", "Direct"],
        datasets: [{ label: "Visits", data: [540, 210, 130] }],
      }}
    />
  );
}
```

## 22: How do you render a Pie chart?

Use the `Pie` component, which takes the same data shape as `Doughnut`. The difference is that `Pie` draws a full disc with no hole in the middle. Choose a pie chart only when the parts add up to a whole that matters.

```tsx
import "chart.js/auto";
import { Pie } from "react-chartjs-2";

export function Storage() {
  return (
    <Pie
      data={{
        labels: ["Used", "Free"],
        datasets: [{ data: [72, 28] }],
      }}
    />
  );
}
```

## 23: How do you render a Scatter chart?

Use the `Scatter` component with `{ x, y }` objects in the dataset `data` array. The `labels` array is not used for x and y positions, so you can leave it out.

```tsx
import "chart.js/auto";
import { Scatter } from "react-chartjs-2";

export function HeightWeight() {
  return (
    <Scatter
      data={{
        datasets: [
          {
            label: "Sample",
            data: [
              { x: 160, y: 55 },
              { x: 172, y: 70 },
              { x: 181, y: 84 },
            ],
          },
        ],
      }}
    />
  );
}
```

## 24: How do you render a Bubble chart?

Use the `Bubble` component with `{ x, y, r }` objects, where `r` is the radius of each bubble. Bubble charts show three values per point, so use them when size adds information that a scatter plot cannot show.

```tsx
import "chart.js/auto";
import { Bubble } from "react-chartjs-2";

export function Markets() {
  return (
    <Bubble
      data={{
        datasets: [
          {
            label: "Countries",
            data: [
              { x: 20, y: 60, r: 14 },
              { x: 45, y: 30, r: 6 },
            ],
          },
        ],
      }}
    />
  );
}
```

## 25: How do you render a Radar chart?

Use the `Radar` component with one label per axis and one dataset per series. Radar charts compare several attributes of a few items, such as skill ratings. They are hard to read with more than about six axes.

```tsx
import "chart.js/auto";
import { Radar } from "react-chartjs-2";

export function Skills() {
  return (
    <Radar
      data={{
        labels: ["Speed", "Safety", "Cost", "Comfort", "Range"],
        datasets: [{ label: "Car A", data: [4, 5, 2, 4, 3] }],
      }}
    />
  );
}
```

## 26: How do you render a PolarArea chart?

Use the `PolarArea` component with one label per segment and one value per segment. Each segment has the same angle, and its radius shows the value. Polar area charts are easy to misread, so prefer a bar chart unless the angle itself carries meaning.

```tsx
import "chart.js/auto";
import { PolarArea } from "react-chartjs-2";

export function Coverage() {
  return (
    <PolarArea
      data={{
        labels: ["North", "East", "South", "West"],
        datasets: [{ label: "Stations", data: [4, 7, 3, 5] }],
      }}
    />
  );
}
```

## 27: How do you show or hide the legend?

The legend is a Chart.js plugin, so you control it through `options.plugins.legend`. Set `display` to `false` to hide it, and use `position` to move it to `top`, `bottom`, `left` or `right`. Hiding the legend is common when each dataset is already labelled on the chart.

```tsx
const options = {
  plugins: {
    legend: { display: false },
  },
};

<Bar data={data} options={options} />;
```

## 28: How do you add a chart title?

Set `options.plugins.title` with `display: true` and a `text` value. Chart.js draws the title on the canvas, so it is part of the image and is not an HTML heading. If the title is also a page heading, keep the two in sync for screen reader users.

```tsx
const options = {
  plugins: {
    title: { display: true, text: "Monthly revenue, 2026" },
  },
};
```

## 29: How do you turn off animations?

Set `options.animation` to `false` to draw the chart without any transition. This is useful in tests, in printed reports and in dashboards where constant motion is distracting. You can also shorten the duration with `animation: { duration: 200 }`.

```tsx
const options = { animation: false as const };

<Line data={data} options={options} />;
```

## 30: How do you start a y axis at zero?

Set `options.scales.y.beginAtZero` to `true`. Chart.js then makes zero the lower bound of the axis when the data is positive, which avoids exaggerating small differences. Bar charts should almost always start at zero, because the bar length is the value.

```tsx
const options = {
  scales: {
    y: { beginAtZero: true },
  },
};
```

## 31: How do you set colors for a dataset?

Set `backgroundColor` for fills and bars, and `borderColor` for lines and outlines, on each dataset. You can pass a single color or an array with one color per data point. Use colors that pass contrast checks, and do not rely on color alone to tell datasets apart.

```tsx
const data = {
  labels: ["Q1", "Q2", "Q3"],
  datasets: [
    {
      label: "Revenue",
      data: [120, 150, 180],
      backgroundColor: "#2563eb",
      borderColor: "#1e40af",
    },
  ],
};
```

## 32: Why is the chart blank when no Chart.js components are registered?

Chart.js needs its controllers, elements and scales registered before it can draw a chart type. The typed components register their own controller when you import them, but the elements and scales they use are a separate step. When that step is missing, the canvas stays empty or the console shows an error, so check the console first when a chart does not appear.

## 33: What does the error that says an element is not registered mean?

The message usually reads like `"point" is not a registered element`, or it names another element such as `bar` or `arc`. It means the chart uses an element type that is not registered with Chart.js. Import `chart.js/auto` during development, or register the specific elements your chart uses, as section 35 shows.

```ts
import {
  Chart,
  LineController,
  LineElement,
  PointElement,
  CategoryScale,
  LinearScale,
} from "chart.js";

Chart.register(
  LineController,
  LineElement,
  PointElement,
  CategoryScale,
  LinearScale,
);
```

## 34: What does the error about a scale not being registered mean?

A message such as `"category" is not a registered scale` means the chart asks for a scale type that is not registered. Line and bar charts need `CategoryScale` for the x axis and `LinearScale` for the y axis. Register the scales you use, or import everything with `chart.js/auto`.

## 35: How do you register everything with chart.js/auto?

Import `chart.js/auto` once, usually in your app entry point or in the first module that renders a chart. It registers every built-in controller, element, scale and plugin, so every chart type works without further setup. This is the simplest option, but it adds more code to the bundle than registering only what you use.

```tsx
// src/main.tsx
import "chart.js/auto";
```

## 36: What is the ref prop on a chart component?

The `ref` prop gives you the underlying Chart.js instance, which is the object you get from `new Chart(...)`. Chart components are wrapped with `forwardRef`, so a ref works on all of them. Use it when you need to call Chart.js methods such as `update`, `toBase64Image` or `setActiveElements`.

## 37: How do you type a ref for a Line chart?

Use the `Chart` type from `chart.js` with the chart type and data types as generics. The ref value is `Chart<'line'> | undefined` at first, because React sets it after the first commit.

```tsx
import { useRef } from "react";
import type { Chart } from "chart.js";
import { Line } from "react-chartjs-2";

export function Trend() {
  const chartRef = useRef<Chart<"line"> | null>(null);

  return (
    <Line
      ref={chartRef}
      data={{ labels: ["A", "B"], datasets: [{ data: [1, 2] }] }}
    />
  );
}
```

## 38: How do you read the Chart.js instance from a ref?

Read `chartRef.current` inside an event handler or an effect, not during render. The value is `null` before the chart is created and after it is destroyed. The instance exposes methods such as `chart.toBase64Image()`, `chart.resetZoom` (when a zoom plugin is installed) and `chart.getElementsAtEventForMode`.

```tsx
const chartRef = useRef<Chart<"bar"> | null>(null);

function download() {
  const url = chartRef.current?.toBase64Image();
  if (url) {
    const link = document.createElement("a");
    link.href = url;
    link.download = "chart.png";
    link.click();
  }
}
```

## 39: What is the default value of redraw?

The default is `false`. With `redraw` off, react-chartjs-2 updates the existing Chart.js instance when props change. Setting it to `true` makes the wrapper destroy and recreate the chart on every update, which is slower but guarantees a clean state.

## 40: What is the default value of datasetIdKey?

The default is `'label'`. The wrapper uses this property to match new datasets with existing ones when the data prop changes. Datasets without a label therefore need another key, which section 53 explains.

## 41: Does the chart resize when the window resizes?

Yes, by default. Chart.js sets `responsive` to `true` for its charts, so it listens for container size changes and redraws at the new size. Only the parent element's size matters, so the chart fits whatever box you place it in.

## 42: How do you set maintainAspectRatio?

By default Chart.js keeps the chart's width to height ratio, which you can change with the `aspectRatio` option. Set `options.maintainAspectRatio` to `false` when the parent controls the height, and then the chart fills the container height. Without that setting, a chart with a fixed-height parent can look squashed.

```tsx
const options = { responsive: true, maintainAspectRatio: false };

<div style={{ position: "relative", height: 320 }}>
  <Bar data={data} options={options} />
</div>;
```

## 43: Are tooltips enabled by default?

Yes. Chart.js enables the tooltip plugin, so hovering a data point shows its label and value. You can turn it off with `options.plugins.tooltip.enabled` set to `false`, or change its content with the callback functions covered in section 76.

## 44: How do you set the x axis labels?

Put the axis text in the `labels` array of the data object. For category charts such as line and bar charts, each entry lines up with the values at the same index in every dataset. Keep the arrays the same length, because a missing value leaves a gap and a longer array adds empty points.

```tsx
const data = {
  labels: ["Jan", "Feb", "Mar", "Apr"],
  datasets: [{ label: "Visits", data: [120, 135, 150, 142] }],
};
```

## 45: What is the difference between labels and x and y point data?

`labels` is a list of category names shared by all datasets, and each dataset gives one value per label. Scatter and bubble charts use `{ x, y }` objects instead, so they need no `labels` array because each point carries its own position. Mixing the two styles in one chart is possible, but it needs care with the scale types.

## 46: How do you wrap a chart in your own React component?

Build a small component that receives the data through props and renders the chart with a fixed layout. This is the usual pattern because it keeps Chart.js options in one place and gives the rest of the app a simple interface. Put the sizing wrapper in the component too, so that every chart follows the same layout rules.

```tsx
import "chart.js/auto";
import { Bar } from "react-chartjs-2";
import type { ChartData } from "chart.js";

type Props = { title: string; data: ChartData<"bar", number[], string> };

export function RevenueBars({ title, data }: Props) {
  return (
    <section>
      <h2>{title}</h2>
      <div style={{ position: "relative", height: 300 }}>
        <Bar data={data} options={{ maintainAspectRatio: false }} />
      </div>
    </section>
  );
}
```

## 47: Why is the chart empty when its parent has no height?

With `responsive` on, Chart.js sizes the canvas from its parent. If the parent has no height, the canvas can end up with a height of zero or a very small height, and the chart looks empty. Give the parent a definite height, or set `height` on the chart container, and make the parent `position: relative` when you use `maintainAspectRatio: false`.

## 48: How do you show a chart only after data loads?

Render the chart only when the data is ready, and show a placeholder until then. Do not render a chart with an empty `datasets` array, because it creates a chart with no data and then has to update it. Early returns in the component keep the logic readable.

```tsx
export function Orders({
  data,
}: {
  data?: ChartData<"bar", number[], string>;
}) {
  if (!data) return <p>Loading orders</p>;
  return <Bar data={data} />;
}
```

## 49: Does react-chartjs-2 render charts on the server?

The server renders only the `canvas` element with its attributes and fallback content. Chart.js itself draws in the browser, and react-chartjs-2 creates the chart inside an effect, which does not run on the server. Rendering on the server is therefore safe, but the chart appears only after the client code runs.

## 50: Which license does react-chartjs-2 use?

react-chartjs-2 is released under the MIT license, as are Chart.js and most of the plugins mentioned in this document. MIT lets you use the packages in commercial projects, keep your own code private and modify the source, as long as you keep the copyright notice. Check the license field in the installed `package.json` when you audit dependencies.

# Moderate Questions (51-100)

## 51: How do you update chart data when React state changes?

Pass the new data through props, and the wrapper applies it to the existing chart. Store the data in state, build a new `data` object when it changes, and render the chart with it. You do not call `chart.update()` yourself, because the wrapper runs that inside an effect whenever the relevant props change.

```tsx
import { useEffect, useState } from "react";
import "chart.js/auto";
import { Line } from "react-chartjs-2";

export function LiveTemperature() {
  const [values, setValues] = useState([20, 21, 21]);

  useEffect(() => {
    const id = setInterval(() => {
      setValues((prev) => [...prev.slice(-19), 20 + Math.random() * 3]);
    }, 1000);
    return () => clearInterval(id);
  }, []);

  return (
    <Line
      data={{
        labels: values.map((_, i) => String(i)),
        datasets: [{ label: "Temp", data: values }],
      }}
      options={{ animation: false }}
    />
  );
}
```

## 52: Why does react-chartjs-2 update the chart in an effect?

Chart.js mutates its own internal state, draws to a canvas and owns timers for animations. None of that belongs in the render phase, which React may run several times or discard. The wrapper therefore calls `chart.update()` and the related setters in `useEffect`, after React has committed the new props to the DOM.

## 53: What is the datasetIdKey prop and when do you need it?

`datasetIdKey` names the dataset property that identifies a dataset when the wrapper matches the new data against the chart's current datasets. The default is `label`. Set it when datasets have no labels, or when labels are not unique, and use a stable property such as `id` instead.

```tsx
<Line
  datasetIdKey="id"
  data={{
    labels: ["Jun", "Jul", "Aug"],
    datasets: [
      { id: "cpu", label: "", data: [5, 6, 7] },
      { id: "mem", label: "", data: [3, 2, 1] },
    ],
  }}
/>
```

## 54: Why do datasets merge into one when labels are empty?

Every dataset without a usable key has the same key value, which is an empty string when `label` is empty. The wrapper then matches the wrong dataset on each update, so the data of one series is copied onto another, and the chart shows the same values twice. The fix is to give each dataset a unique label or to set `datasetIdKey` to a unique property.

## 55: How does the wrapper match datasets between renders?

When the chart is created, `cloneData` copies the `data` object into a new object, so Chart.js owns its own copy. On each later update, `setDatasets` finds the existing dataset whose key matches the incoming one and copies the new properties into that same object with `Object.assign`. A dataset with no match is added as a new object, so matched datasets keep their identity and Chart.js can animate them from their old values.

## 56: Why would you use an id as datasetIdKey?

An `id` is stable even when the display name changes, such as when a user renames a series or a locale changes its text. Matching on the label would then treat the renamed series as a new dataset and lose its animation state. Using a unique id keeps the same series on the same object across renders.

## 57: What is the redraw prop and when should you use it?

`redraw` tells the wrapper to destroy the Chart.js instance and create a new one on every update. Use it when Chart.js state from a previous render would leave a wrong result, for example after a change that Chart.js cannot apply to a live chart. Most charts do not need it, and leave it at its default of `false`.

## 58: What is the cost of setting redraw to true?

Each update destroys the canvas context, creates a new chart and runs the initial animation again. That costs time, flashes the chart and resets zoom or pan state from plugins. It also means every update re-reads the `plugins` prop, which is the only way to apply new plugins without remounting the component.

## 59: What is the updateMode prop?

`updateMode` is passed to `chart.update(mode)` when the wrapper updates the chart. Chart.js uses the mode name to pick a transition, such as `'none'` to skip animation, `'resize'` for resize updates and `'active'` for hover states. The prop lets you change how a data update looks without touching the global `animation` option.

```tsx
<Bar data={data} updateMode="none" />
```

## 60: How do you change animations only for updates?

Set `options.animation` to control the initial draw, and use `updateMode` for updates, so each case gets its own behaviour. For example, a dashboard can animate the first draw and then update values without motion. Keep the `updateMode` value a constant so that the wrapper's effect does not run for no reason.

## 61: Why does a new data object on each render trigger an update?

The wrapper compares the `data.labels`, `data.datasets` and `options` props by reference inside its effect dependencies. A new array or object created in the render body has a new identity, so the effect runs and the chart updates on every render. Charts that rerender often need stable references for values that have not changed.

## 62: How do you avoid unnecessary chart updates?

Memoize the data and options with `useMemo` and the dependencies that really change, and define any function inside the options, such as a tooltip callback, once at module scope or with `useCallback`. Stable references let the wrapper skip effects when nothing changed. Move constant options to module scope, because a value defined outside the component never changes.

```tsx
import { useMemo } from "react";
import "chart.js/auto";
import { Bar } from "react-chartjs-2";

export function Sales({ rows }: { rows: { month: string; total: number }[] }) {
  const data = useMemo(
    () => ({
      labels: rows.map((r) => r.month),
      datasets: [{ label: "Total", data: rows.map((r) => r.total) }],
    }),
    [rows],
  );
  return <Bar data={data} />;
}
```

## 63: How do you add a dataset at runtime?

Build a new `datasets` array with the extra dataset and pass it through the `data` prop. The wrapper matches the existing datasets by key and appends the new one as a fresh object. Give the new dataset a unique key, because a duplicate would merge into an existing dataset.

```tsx
setData((prev) => ({
  ...prev,
  datasets: [...prev.datasets, { label: "Forecast", data: [40, 45, 52] }],
}));
```

## 64: How do you remove a dataset at runtime?

Filter the dataset out of the array and pass the new array as the `data` prop. The wrapper compares the keys and removes the dataset from the chart. Filtering by a unique key, not by array index, avoids removing the wrong series when the list changes.

```tsx
setData((prev) => ({
  ...prev,
  datasets: prev.datasets.filter((d) => d.label !== "Forecast"),
}));
```

## 65: Why does removing a key from options not remove it from the chart?

The wrapper applies new options with `Object.assign` onto the live `chart.options` object. Assign copies the keys you pass, but it does not delete keys that are missing from the new object. A setting you remove from `options` keeps its old value on the chart until the chart is recreated.

## 66: How do you reset options to their defaults?

Recreate the chart with `redraw` set to `true`, or remount the component with a changing `key` prop. Either approach destroys the Chart.js instance and creates a clean one with the current options. Setting the old values back to their defaults in code is fragile, because you must remember every default.

```tsx
<Bar key={themeName} data={data} options={options} />
```

## 67: Why does changing the plugins prop not apply to the chart?

The wrapper reads the `plugins` prop only when it creates the Chart.js instance. Changing the array later does not register or unregister plugins on the running chart. To use a different plugin set, remount the component with a `key` that changes, or enable `redraw`.

## 68: How do you write an inline plugin for react-chartjs-2?

Define a plugin object with an `id` and the hook you need, such as `afterDraw`, and pass it in the `plugins` array. Define the plugin outside the component, or memoize it, so the array has the same identity on each render. The `id` is required by the Chart.js plugin system.

```tsx
import type { Plugin } from "chart.js";

const crosshair: Plugin<"line"> = {
  id: "crosshair",
  afterDraw(chart) {
    const active = chart.tooltip?.getActiveElements?.() ?? [];
    if (active.length === 0) return;
    const { ctx, chartArea } = chart;
    ctx.save();
    ctx.strokeStyle = "#94a3b8";
    ctx.beginPath();
    ctx.moveTo(active[0].element.x, chartArea.top);
    ctx.lineTo(active[0].element.x, chartArea.bottom);
    ctx.stroke();
    ctx.restore();
  },
};

export const withCrosshair = [crosshair];
```

## 69: How do you put text in the middle of a doughnut chart?

Write a plugin that uses `afterDraw` to fill the text at the center of `chart.chartArea`. Use the same `id` for the plugin across renders so Chart.js does not treat it as a new plugin. Keep the text size and color in the plugin options so the component can change them.

```tsx
import type { Plugin } from "chart.js";

export const centerText = (text: string): Plugin<"doughnut"> => ({
  id: "centerText",
  afterDraw(chart) {
    const { ctx, chartArea } = chart;
    const x = (chartArea.left + chartArea.right) / 2;
    const y = (chartArea.top + chartArea.bottom) / 2;
    ctx.save();
    ctx.font = "600 20px system-ui";
    ctx.textAlign = "center";
    ctx.textBaseline = "middle";
    ctx.fillText(text, x, y);
    ctx.restore();
  },
});
```

Build the plugin with `useMemo` keyed on the text and colour, and pass the result in the `plugins` array. Because the plugin reads its settings from the factory arguments, a changed text needs a new plugin object, and that change will not reach a running chart unless the component remounts or uses `redraw`, as section 67 explains.

## 70: How do you handle click events on a chart?

Pass an `onClick` handler to the chart component. React calls it with the native mouse event wrapped in a React synthetic event, and the handler gets the chart through the ref. Use the event helpers to find which element or dataset was clicked.

```tsx
import { useRef } from "react";
import type { Chart, ChartData } from "chart.js";
import { Bar, getElementAtEvent } from "react-chartjs-2";

export function Clickable({
  data,
}: {
  data: ChartData<"bar", number[], string>;
}) {
  const chartRef = useRef<Chart<"bar"> | null>(null);

  return (
    <Bar
      ref={chartRef}
      data={data}
      onClick={(event) => {
        const [item] = chartRef.current
          ? getElementAtEvent(chartRef.current, event)
          : [];
        if (item) console.log("clicked index", item.index);
      }}
    />
  );
}
```

## 71: What does getElementAtEvent return?

`getElementAtEvent(chart, event)` returns an array of `InteractionItem` objects for the element nearest to the click, using the `nearest` interaction mode with `intersect` set to `true`. Each item has `datasetIndex`, `index` and `element`. The array is empty when the click does not hit an element, so check its length before you read the first item.

## 72: What does getElementsAtEvent return?

`getElementsAtEvent(chart, event)` uses the `index` interaction mode, so it returns every element at the same data index across the datasets. For a bar chart with two series, a click on one category returns two items. Use it when a click should select a whole category rather than a single bar.

## 73: What does getDatasetAtEvent return?

`getDatasetAtEvent(chart, event)` uses the `dataset` interaction mode and returns the items of the dataset under the pointer. Use it when you need the series that was clicked, for example to toggle its visibility. It does not tell you which data point was hit, so pair it with `getElementAtEvent` if you need both.

## 74: How do you change the cursor when a chart element is hovered?

Use the `options.onHover` callback, which Chart.js calls with the event and the active elements. Set `event.native.target.style.cursor` to `pointer` when there is an active element, and reset it when there is none. This gives users a clear sign that a bar or slice can be clicked.

```tsx
import type { ActiveElement, ChartEvent, ChartOptions } from "chart.js";

const options: ChartOptions<"bar"> = {
  onHover(event: ChartEvent, elements: ActiveElement[]) {
    const target = event.native?.target as HTMLElement | undefined;
    if (target) target.style.cursor = elements.length ? "pointer" : "default";
  },
};
```

## 75: How do you handle clicks through options instead of the onClick prop?

Chart.js also accepts `options.onClick`, which receives the same arguments as the `onClick` prop but is called by Chart.js rather than React. Choose the options callback when you want the handler to travel with the options object, for example in a reusable config builder. Keep only one of the two so that the click does not run twice.

```tsx
import type { ActiveElement, ChartEvent, ChartOptions } from "chart.js";

const options: ChartOptions<"bar"> = {
  onClick(_event: ChartEvent, elements: ActiveElement[]) {
    if (elements.length) console.log("bar", elements[0].index);
  },
};
```

## 76: How do you format tooltip labels?

Use `options.plugins.tooltip.callbacks.label` and return the string you want to show. Chart.js passes a context object with the `parsed` value, `dataset` and `dataIndex`, so you can add units or format numbers. Format with `Intl.NumberFormat` so that the output follows the user's locale.

```tsx
const currency = new Intl.NumberFormat("en-US", {
  style: "currency",
  currency: "USD",
});

const options = {
  plugins: {
    tooltip: {
      callbacks: {
        label: (ctx: {
          dataset: { label?: string };
          parsed: { y: number | null };
        }) => `${ctx.dataset.label}: ${currency.format(ctx.parsed.y ?? 0)}`,
      },
    },
  },
};
```

## 77: How do you set the y axis maximum from the data?

Use `suggestedMax` when you want Chart.js to pick a nice limit that still fits the data, and use `max` when the limit is fixed. Computing `max` in your component from the data gives exact control, but it must be recalculated on every data change.

```tsx
const peak = Math.max(...values);
const options = {
  scales: { y: { suggestedMax: peak * 1.1, beginAtZero: true } },
};
```

## 78: How do you use a time scale with react-chartjs-2?

A time scale needs a date adapter, because Chart.js does not include date parsing. Install `chartjs-adapter-date-fns` (or another adapter) and import it once, then set the axis `type` to `'time'`. Pass timestamps or ISO strings as the x values.

```tsx
import "chart.js/auto";
import "chartjs-adapter-date-fns";
import { Line } from "react-chartjs-2";

const options = {
  scales: {
    x: { type: "time" as const, time: { unit: "day" as const } },
  },
};

export function Revenue({ points }: { points: { x: string; y: number }[] }) {
  return (
    <Line
      data={{ datasets: [{ label: "Revenue", data: points }] }}
      options={options}
    />
  );
}
```

## 79: How do you make a chart responsive in a flexbox layout?

Give the flex child a definite size and let the chart fill it. Add `min-width: 0` to the flex item, because flex items default to `min-width: auto` and can grow past the container. Set `position: relative` on the wrapper and `maintainAspectRatio: false` on the chart when the wrapper controls the height.

```tsx
<div style={{ display: "flex", gap: 16 }}>
  <div style={{ flex: 1, minWidth: 0, position: "relative", height: 280 }}>
    <Bar data={data} options={{ maintainAspectRatio: false }} />
  </div>
</div>
```

## 80: How do you size a chart to fit a CSS grid cell?

Let the grid cell set the size and give the chart container `height: 100%` inside a cell with a defined height. Use `minHeight: 0` on grid items for the same reason as flex items. With `maintainAspectRatio: false`, the chart fills the container, and with the default aspect ratio the chart keeps its shape as the cell width changes.

## 81: How do you give a chart a fixed size that ignores the container?

Set `options.responsive` to `false`, then pass `width` and `height` to the component. Chart.js draws at that size and does not listen for resize events. Use this for exports or print layouts, where the output size must not change with the screen.

```tsx
<Line
  data={data}
  width={800}
  height={400}
  options={{ responsive: false, animation: false }}
/>
```

## 82: Should you call destroy on the chart yourself?

No. The wrapper destroys the Chart.js instance when the component unmounts, when `type` changes and when `redraw` recreates the chart. Calling `chartRef.current.destroy()` in your own cleanup can race with those steps, and the wrapper then points its ref at an instance you already destroyed. Only call `destroy` when you create the Chart.js instance yourself, outside react-chartjs-2.

## 83: Why does the chart get created twice in React StrictMode?

In development, StrictMode mounts each component, unmounts it and mounts it again to find effects that are not safe to repeat. The wrapper creates the chart in an effect and destroys it in the cleanup, so the second mount builds a fresh chart. The extra work happens only in development and does not change the final result, but a console log in an effect will show two entries.

## 84: How do you build a custom legend with React?

Hide the built-in legend with `legend: { display: false }`, then render your own list with buttons. Each button toggles a dataset through the chart ref, so the legend can use your design system and keyboard handling. Keep the visibility flags in React state, so the buttons re-render from state and never read the ref during render.

```tsx
import { useRef, useState } from "react";
import type { Chart, ChartData } from "chart.js";
import { Line } from "react-chartjs-2";

type Props = { data: ChartData<"line", number[], string> };

export function ChartWithLegend({ data }: Props) {
  const chartRef = useRef<Chart<"line"> | null>(null);
  const [visible, setVisible] = useState<boolean[]>(() =>
    data.datasets.map(() => true),
  );

  function toggle(index: number) {
    const next = !visible[index];
    chartRef.current?.setDatasetVisibility(index, next);
    chartRef.current?.update();
    setVisible((prev) => prev.map((v, i) => (i === index ? next : v)));
  }

  return (
    <>
      <div role="group" aria-label="Series">
        {data.datasets.map((d, i) => (
          <button
            key={d.label}
            type="button"
            aria-pressed={visible[i]}
            onClick={() => toggle(i)}
          >
            {d.label}
          </button>
        ))}
      </div>
      <Line
        ref={chartRef}
        data={data}
        options={{ plugins: { legend: { display: false } } }}
      />
    </>
  );
}
```

## 85: How do you hide one dataset without removing it?

Call `chart.setDatasetVisibility(index, false)` on the chart instance and then `chart.update()`. The dataset stays in the data array, so the legend and the tooltip still know about it, but Chart.js stops drawing it. `chart.toggleDataVisibility(index)` flips the state in one call when you do not need a specific value.

## 86: How do you use the generic Chart component with a type chosen at runtime?

Pass the type as the `type` prop, and make sure the matching controllers are registered. Import `chart.js/auto` once to cover every type, or register the controllers for the types you allow. Because the type is a plain string, the data must match the chosen type, so narrow the union before you build the data object.

## 87: How do you write a typed wrapper around Line?

Wrap the typed component in a function that accepts `ChartProps` for the line type and forwards the ref. Use `forwardRef` so that callers can still get the Chart.js instance. Keep the wrapper thin, so that the props type stays the same as react-chartjs-2's own.

```tsx
import { forwardRef } from "react";
import type { Chart } from "chart.js";
import type { ChartProps } from "react-chartjs-2";
import { Line } from "react-chartjs-2";

type LineProps = Omit<ChartProps<"line">, "type">;

export const TrendLine = forwardRef<Chart<"line"> | undefined, LineProps>(
  function TrendLine(props, ref) {
    return <Line ref={ref} {...props} />;
  },
);
```

## 88: How do you type the data for a Bar chart?

Use `ChartData<'bar', number[], string>`, where the first generic is the chart type, the second is the value type of each data point and the third is the label type. Typing the data this way catches shape mistakes at compile time, such as a missing `datasets` array or a string where a number belongs.

```tsx
import type { ChartData } from "chart.js";

const data: ChartData<"bar", number[], string> = {
  labels: ["Q1", "Q2"],
  datasets: [{ label: "Sales", data: [10, 14] }],
};
```

## 89: How do you type a custom plugin?

Annotate the plugin object with `Plugin<'line'>` or the chart type you use. The type checks the hook signatures and the `id`. When the plugin reads its own options, declare them by augmenting the `PluginOptionsByType` interface from `chart.js`, so that `options.plugins.yourPlugin` is typed in the `options` prop too.

## 90: How do you test a react-chartjs-2 component?

Use a test runner such as Vitest or Jest with a DOM environment, and render the component with Testing Library. Test the data your component builds, such as labels and dataset values, by mocking the chart component and asserting its props. This gives fast tests that do not depend on how Chart.js draws pixels.

## 91: Why does a chart test fail with a canvas error in jsdom?

jsdom does not implement `HTMLCanvasElement.prototype.getContext`, so Chart.js receives `null` and throws. Mock the method in the test setup, or use a canvas package such as `vitest-canvas-mock`. The mock needs only to return an object, because the tests usually check props rather than pixels.

```ts
import { vi } from "vitest";

Object.defineProperty(HTMLCanvasElement.prototype, "getContext", {
  value: vi.fn(() => null),
});
```

Returning `null` from the mock may still fail inside Chart.js, so a fuller mock or the canvas package is safer when the chart must actually initialize.

## 92: How do you mock react-chartjs-2 in unit tests?

Mock the module with `vi.mock('react-chartjs-2')` and replace each chart with a simple component that renders its props as JSON. Tests can then assert the data and options that the component passes without any canvas. Keep the mock in one helper so that every test uses the same shape.

```tsx
import { vi, it, expect } from "vitest";
import { render, screen } from "@testing-library/react";

vi.mock("react-chartjs-2", () => ({
  Bar: (props: { data: unknown }) => (
    <pre data-testid="chart">{JSON.stringify(props.data)}</pre>
  ),
}));

it("passes the labels to the chart", async () => {
  const { SalesBars } = await import("./SalesBars");
  render(<SalesBars />);
  expect(screen.getByTestId("chart").textContent).toContain("Q1");
});
```

The `vi.mock` call is hoisted above imports, and the test file must have a `.tsx` extension for JSX.

## 93: Are snapshot tests useful for charts?

Snapshots of the rendered DOM capture only the canvas element and its attributes, which rarely change. The useful snapshot is the data and options object passed to the chart, which you can capture from the mock. Snapshots of that object catch accidental changes to labels, colors or scales without comparing pixels.

## 94: How do you make a chart accessible?

Give the canvas an `aria-label` that states the main finding, add `fallbackContent` with the same data in a table or a list, and place a visible title and summary near the chart. Keep colors distinct enough for color blind users, and do not rely on color alone to identify series. A data table beside the chart often serves screen reader users best.

```tsx
<Bar
  aria-label="Revenue by quarter: Q1 120, Q2 150, Q3 180"
  data={data}
  fallbackContent={
    <table>
      <caption>Revenue by quarter</caption>
      <tbody>
        <tr>
          <th>Q1</th>
          <td>120</td>
        </tr>
        <tr>
          <th>Q2</th>
          <td>150</td>
        </tr>
        <tr>
          <th>Q3</th>
          <td>180</td>
        </tr>
      </tbody>
    </table>
  }
/>
```

## 95: How do you use react-chartjs-2 with the Next.js App Router?

Add the `'use client'` directive to the file that renders the chart, because Chart.js needs the browser and React hooks are client only. Server components can import the client component and pass serializable data to it. Keep the data props plain objects and arrays, so that they cross the server to client boundary.

```tsx
"use client";

import "chart.js/auto";
import { Line } from "react-chartjs-2";

export default function Traffic({ points }: { points: number[] }) {
  return (
    <Line
      data={{
        labels: points.map((_, i) => String(i)),
        datasets: [{ label: "Hits", data: points }],
      }}
    />
  );
}
```

## 96: How do you avoid server rendering errors with a chart?

Keep the chart in a client component, and do not read `window`, `document` or `canvas` during render in your own code. The wrapper creates the chart in an effect, so the server only renders the canvas element. Problems usually come from your own code, such as a custom plugin or an options callback that touches `window` at module load.

## 97: How do you load a chart only in the browser with next/dynamic?

Use `next/dynamic` with `ssr: false` to load the chart component only on the client. This avoids server rendering the chart wrapper and its plugins, and it can reduce the initial server bundle. Show a placeholder with the same height as the chart while it loads, so the layout does not jump.

```tsx
import dynamic from "next/dynamic";

const RevenueChart = dynamic(() => import("./RevenueChart"), {
  ssr: false,
  loading: () => <div style={{ height: 300 }} aria-busy="true" />,
});
```

## 98: What happens to the chart when the component unmounts?

The effect cleanup runs `destroy` on the Chart.js instance, which removes its event listeners, resize observers and animation frames. The canvas element is removed by React. A ref set by the wrapper is cleared to `null` in the same cleanup, so code that reads it later must check for `null`.

## 99: How do you render many charts in a list without leaking memory?

Give each chart a stable `key` and render only the charts that are visible, for example with a virtualized list or an intersection observer. Each chart holds a canvas and a Chart.js instance, so a hundred charts on one page cost real memory. The wrapper destroys charts on unmount, so removing items from the list is enough to free them.

## 100: How do you draw a gradient fill on a line chart?

Set `backgroundColor` to a function that creates a `CanvasGradient` from the chart area. The chart area is undefined on the first pass before layout, so return a plain color in that case. The function runs for each dataset during draw, so it is cheap enough for regular updates.

```tsx
import type { Chart, ScriptableContext } from "chart.js";

function gradient(ctx: ScriptableContext<"line">) {
  const { chart } = ctx;
  const { ctx: c, chartArea } = chart;
  if (!chartArea) return "rgba(37, 99, 235, 0.2)";
  const g = c.createLinearGradient(0, chartArea.top, 0, chartArea.bottom);
  g.addColorStop(0, "rgba(37, 99, 235, 0.5)");
  g.addColorStop(1, "rgba(37, 99, 235, 0)");
  return g;
}

const data = {
  labels: ["A", "B", "C"],
  datasets: [
    { label: "Load", data: [3, 7, 4], fill: true, backgroundColor: gradient },
  ],
};
```

# Advanced Questions (101-150)

## 101: How does react-chartjs-2 create and destroy the Chart.js instance?

The component renders a `canvas` and runs an effect keyed on `type` that calls `new Chart(canvas, config)` with the data cloned and the options and plugins copied. The effect's cleanup calls `destroy()` and sets the internal ref to `null`. Because the effect depends only on `type`, a change of type rebuilds the chart, and every other prop change is applied to the existing instance.

## 102: Why does the chart get created in an effect and not during render?

Chart.js reads the canvas element's size and context, and those exist only after React commits the DOM. Creating the chart during render would also run side effects in a phase React may repeat or discard, and StrictMode would leak instances. The effect is the right place for work that needs the DOM and that must be undone on unmount.

## 103: How does the ref forwarding work internally?

The wrapper's `reforwardRef` helper sets either a callback ref or a `RefObject` to the chart instance. It runs in an effect that depends on `type` and on whether the caller passed a ref, so the caller sees the instance after the chart is built. The cleanup sets the ref back to `null`, which keeps the caller's ref accurate when the chart is destroyed.

## 104: Why does the ref become null during a type change?

Changing `type` runs the creation effect's cleanup, which destroys the old chart and clears the ref. The new chart is created in the same effect pass, and the ref effect then sets the new instance. Code that reads the ref in between sees `null`, so guard every access with optional chaining.

## 105: Why does importing a typed component call Chart.register?

Each typed component, such as `Line`, is built with a helper that calls `Chart.register` with the controller for its type at module load. This means the typed component works without a separate registration step for its controller. The call runs on import, so the bundler must keep that module, which is one reason the typed components are not dropped even when only the name is used.

## 106: Why does the generic Chart component not register controllers?

The generic component takes any `type` at runtime, so it cannot know which controller to register. Registering every controller would bloat the bundle for apps that use only one chart type. You therefore register what you need with `Chart.register` or import `chart.js/auto` when the type is dynamic.

## 107: How does setDatasets keep dataset objects between updates?

`setDatasets` maps each incoming dataset to an existing dataset with the same key. When a match exists and the new dataset has a `data` array, it copies the new properties into the existing object with `Object.assign` and reuses that object. Chart.js stores animation and controller state on the dataset object, so reusing it lets transitions run from the old values to the new ones.

## 108: Why does setDatasets copy a dataset without a data array?

A dataset without a `data` array has nothing to animate, and reusing its old object would keep old properties that the new dataset should drop. The code returns a fresh shallow copy in that case. The copy also covers the first update for datasets that are new to the chart.

## 109: Why does setLabels copy xLabels and yLabels as well as labels?

Chart.js supports `xLabels` and `yLabels` for matrix-like charts such as a heat map built with a plugin. If the wrapper copied only `labels`, a change to the axis labels would be ignored on updates. Copying all three keeps the update path identical to the creation path.

## 110: What are the consequences of Object.assign in setOptions?

`setOptions` assigns the new options onto `chart.options`, so top-level keys are replaced and keys missing from the new object stay as they were. Nested objects such as `scales` are replaced as a whole, which means that a partial nested object drops the sibling keys you did not repeat. Pass the complete nested object you want, or build options from one source each render.

## 111: Why does the wrapper clone data at creation time?

Chart.js writes its own properties onto dataset objects and may keep references to the arrays it was given. Cloning keeps the caller's data objects free of Chart.js internal fields, so the same data can be reused elsewhere, for example by a table. The shallow clone is enough because the wrapper replaces the arrays on update rather than mutating them.

## 112: What is the order of effects in ChartComponent and why does it matter?

After each commit React runs the effects in declaration order. The options, labels and datasets effects copy their values into the live chart first, and then the update effect calls `chart.update(updateMode)` once. Chart.js therefore sees the new labels, datasets and options in one update. The creation effect runs only when `type` changes, and it sits after the update effect in the source. Reordering the update effect ahead of the setters could draw new data with old options.

## 113: Why does the wrapper mutate the config instead of recreating the chart?

Recreating a chart destroys its canvas context state, its animations and its plugin state, and it restarts the entry animation. Mutating the config keeps those and lets Chart.js animate from the old values to the new ones. Mutation is the default, and `redraw` is the explicit opt-in to recreation.

## 114: How does updateMode interact with Chart.js transitions?

`chart.update(mode)` runs the animation transitions defined for that mode, so `'none'` skips them, `'resize'` applies its own duration, and an unknown mode falls back to the default. The prop only chooses the mode. The transitions themselves come from `options.transitions` and `options.animation`, so a custom mode name must exist in that config.

## 115: What is the trade-off between redraw and incremental updates on large data?

Incremental updates keep state and animate, which is cheap for small changes. A full redraw is simpler and resets state, but it reparses the data and reallocates the chart on every change. For large data sets the incremental path wins for frequent small updates, and redraw is only reasonable for rare structural changes such as a new chart type or a new plugin set.

## 116: How do you render a line chart with 100,000 points efficiently?

Use the `parsing: false` option with pre-normalized `{ x, y }` data, so Chart.js does not reparse each value. Set `normalized: true` if the x values are sorted, and turn on decimation so Chart.js draws fewer points than the data holds. Disable animation and point markers, because each marker is a separate draw call.

```tsx
const options = {
  animation: false as const,
  parsing: false as const,
  normalized: true,
  elements: { point: { radius: 0 } },
  plugins: { decimation: { enabled: true, algorithm: "min-max" as const } },
};
```

Keep the data in a stable array so the wrapper does not clone it on every render.

## 117: Why is the decimation plugin important for large line charts?

Decimation reduces the number of drawn points to roughly the number of pixels in the chart, so the chart draws fast and the line still shows the shape. The LTTB and min-max algorithms keep peaks visible, which a simple stride would lose. Chart.js ships the plugin, so you only need to register it through `chart.js/auto` or `Decimation`, and turn it on in options.

## 118: How do you stream real-time data into a chart without rerendering React every frame?

Keep the data in a ref or outside React, push each new point to the Chart.js instance and call `chart.update('none')`. Only the chart changes, so React does not rerender on every message. Throttle the updates to the display rate, for example with `requestAnimationFrame`, so bursts of messages collapse into one draw.

```tsx
import { useEffect, useRef, useState } from "react";
import type { Chart } from "chart.js";
import { Line } from "react-chartjs-2";

export function Stream({
  source,
}: {
  source: { subscribe(cb: (v: number) => void): () => void };
}) {
  const chartRef = useRef<Chart<"line", number[], string> | null>(null);
  // Created once per mount, so the prop keeps the same reference on every render.
  const [initialData] = useState(() => ({
    labels: [] as string[],
    datasets: [{ label: "Live", data: [] as number[] }],
  }));

  useEffect(() => {
    let pending = false;
    const unsubscribe = source.subscribe((value) => {
      const chart = chartRef.current;
      if (!chart) return;
      const ds = chart.data.datasets[0];
      ds.data.push(value);
      chart.data.labels?.push(String(ds.data.length));
      if (!pending) {
        pending = true;
        requestAnimationFrame(() => {
          pending = false;
          chart.update("none");
        });
      }
    });
    return unsubscribe;
  }, [source]);

  return <Line ref={chartRef} data={initialData} />;
}
```

Pushing into `chart.data` changes what Chart.js draws, because the wrapper keeps its own copy of the data. The `data` prop is only the starting value. If the prop were an inline object, every rerender would give the dataset effect a new array, and the wrapper would copy the empty `data` back over the stream. The `useState` initializer avoids that, and it also gives each mounted component its own arrays, because Chart.js writes into the arrays it receives. A real app must also cap the array length to keep memory bounded.

## 119: When should you update the chart imperatively through the ref?

Use the ref for high-frequency or internal changes that do not need to be React state, such as streaming, hover highlights or an animation frame. Props are the right choice for anything the UI displays or the user changes, because they keep the render output and the chart in sync. Mixing the two is fine as long as the ref changes are not also driven by the `data` prop, or the wrapper will overwrite them.

## 120: Why should you avoid putting the chart instance in React state?

Storing the Chart.js instance in state makes React rerender on each assignment and makes the instance part of React's comparison logic. The ref already gives you a stable handle that does not cause a rerender. Use state only for values that affect the rendered output, and keep the instance in a ref.

## 121: How do you highlight the same data point across two charts?

Call `chart.setActiveElements` on the other chart with the matching `datasetIndex` and `index`, then call `chart.tooltip?.setActiveElements` to show its tooltip, and `chart.update()`. Trigger it from the `onHover` option of the first chart, and clear the state when the pointer leaves. Keep the mapping between the two charts in a shared lookup table so that the index logic stays in one place.

```tsx
import type { Chart } from "chart.js";

export function highlight(target: Chart, datasetIndex: number, index: number) {
  target.setActiveElements([{ datasetIndex, index }]);
  target.tooltip?.setActiveElements([{ datasetIndex, index }], { x: 0, y: 0 });
  target.update();
}
```

## 122: How do you add zoom and pan to a react-chartjs-2 chart?

Install `chartjs-plugin-zoom`, which is MIT-licensed, and register it with `Chart.register` once in your app. Enable the `zoom` options in the chart, for example `plugins.zoom.zoom.wheel.enabled` and `plugins.zoom.pan.enabled`, and call the plugin's reset method from a button through the ref. Pass the plugin in the `plugins` array or register it globally, and remember that the plugin state resets when the chart is recreated.

## 123: How do you export a chart as a PNG?

Call `chart.toBase64Image()` on the instance from the ref, which returns a `data:image/png` URL, and set it as the `href` of a temporary link with a `download` attribute. Pass a MIME type and quality to `toBase64Image` for other formats. Render the chart at its final size first, because the exported image uses the canvas size at that moment.

```tsx
export function exportPng(
  chart: { toBase64Image(type?: string, quality?: number): string } | null,
) {
  if (!chart) return;
  const a = document.createElement("a");
  a.href = chart.toBase64Image("image/png", 1);
  a.download = "chart.png";
  a.click();
}
```

## 124: How do you export a chart to a PDF?

Take the PNG from `toBase64Image` and place it in a PDF with a PDF library in the browser or on the server. A canvas is raster, so the PDF will look blurry unless the canvas has a high device pixel ratio when you export. Set `devicePixelRatio` in the chart options or draw a larger canvas for print output.

## 125: Can HTML in data labels be rendered by the chart?

No. Chart.js draws labels, titles and tooltip text onto the canvas as text, so markup in a label appears as literal characters. The risk is with custom tooltips and HTML legends, where you insert strings into the DOM yourself. Treat user-supplied labels as plain text in those places.

## 126: How do you render an HTML tooltip safely?

Use the `options.plugins.tooltip.external` callback, which receives the tooltip model, and build the DOM with `createElement` and `textContent`. Avoid `innerHTML` with data that comes from users, because it allows script injection through labels or dataset names. If you must use markup, sanitize it first with a library such as DOMPurify and only then insert it.

```tsx
const options = {
  plugins: {
    tooltip: {
      enabled: false,
      external(context: {
        tooltip: { dataPoints: { label: string; formattedValue: string }[] };
      }) {
        const el = document.getElementById("tip");
        if (!el) return;
        el.textContent = context.tooltip.dataPoints
          .map((p) => `${p.label}: ${p.formattedValue}`)
          .join(", ");
      },
    },
  },
};
```

## 127: What are the limits of canvas charts for assistive technology?

A canvas exposes no elements to the accessibility tree, so screen readers see one image and cannot navigate the bars or points. The `aria-label` and fallback table fix the content but not the navigation. For charts that users must explore, provide a data table or a list with keyboard controls, and mention the limit to your accessibility reviewers.

## 128: How do you theme a chart for light and dark mode?

Read the theme colors when you build the options and rebuild them when the theme changes, so the chart gets new text, grid and dataset colors. Set `Chart.defaults.color` and `Chart.defaults.borderColor` for global defaults, and pass the same values into the options for each chart. Changing options triggers a normal update, so the colors animate.

```tsx
import { Chart } from "chart.js";

export function applyTheme(dark: boolean) {
  Chart.defaults.color = dark ? "#e2e8f0" : "#334155";
  Chart.defaults.borderColor = dark ? "#334155" : "#e2e8f0";
}
```

## 129: How do you use CSS variables for dataset colors?

Read the variables with `getComputedStyle(document.documentElement).getPropertyValue('--chart-1')` and use the result in the dataset colors. Chart.js cannot read `var(--x)` strings directly on the canvas, so the lookup must run in JavaScript. Re-read the variables when the theme changes and pass the new colors through the `data` prop.

## 130: How do you reduce the bundle size of a chart?

Register only the controllers, elements, scales and plugins that your charts use, instead of importing `chart.js/auto`. Import from `chart.js` with named exports such as `LineController`, `LineElement` and `PointElement`, and call `Chart.register` in one module. Then measure the result with your bundler's analyzer, because the savings depend on how many chart types the app uses.

```ts
import {
  Chart,
  LineController,
  LineElement,
  PointElement,
  LinearScale,
  CategoryScale,
  Tooltip,
  Legend,
} from "chart.js";

Chart.register(
  LineController,
  LineElement,
  PointElement,
  LinearScale,
  CategoryScale,
  Tooltip,
  Legend,
);
```

## 131: Why can importing chart.js/auto increase the bundle size?

`chart.js/auto` registers every built-in controller, element, scale and plugin, including those your charts never use. Bundlers cannot remove them because the registration runs at import time. The fix is a targeted registration module, which lets the bundler keep only the pieces that are referenced.

## 132: How does tree shaking interact with Chart.register side effects?

Calls to `Chart.register` run when the module loads, so bundlers must keep those modules even when the imported names look unused. The typed components of react-chartjs-2 do this on import, which means importing `Line` pulls in its controller. If you publish a module that only registers Chart.js pieces, list it under `sideEffects` in your package's `package.json` so bundlers keep it.

## 133: How do you migrate from react-chartjs-2 v5 to v6?

The v6 migration guide documents one breaking change: the CommonJS build is removed and the package ships a single ES module entry. Components, props and the event helpers did not change, so most code needs no edits. Check that your project builds as ESM or through a bundler, and update test configuration if Jest loads the package.

## 134: Who is affected by the removal of the CommonJS build in v6?

Projects that `require()` react-chartjs-2 or use CommonJS TypeScript module settings are affected. Bundled apps built with Vite, webpack 5, Rollup, esbuild or Parcel need no change, and Next.js needs none either. Node.js versions that support `require()` of ES modules can still load the package, while older Node.js versions need ESM or a dynamic `import()`.

## 135: How do you run Jest with react-chartjs-2 v6?

Because v6 ships only ES modules, Jest must transform the package, or the project must run Jest with ES module support. The migration guide suggests a `transformIgnorePatterns` entry that allows `react-chartjs-2` through the transform. Alternatively, move the tests to Vitest, which handles ES modules without this setting.

```js
export default {
  transformIgnorePatterns: ["node_modules/(?!(react-chartjs-2)/)"],
};
```

## 136: Does react-chartjs-2 work with React 19 and StrictMode in production?

The v6 peer range includes React 19, and the wrapper uses only hooks and `forwardRef`, which React 19 keeps. StrictMode's double mount applies only in development, and the wrapper's cleanup makes the production path the same as a single mount. Test charts under the production build once, because bugs that depend on timing show up more clearly there.

## 137: When should you choose react-chartjs-2 over ECharts?

Choose react-chartjs-2 when you need a small set of common chart types and a canvas renderer with a simple API, and when bundle size matters. ECharts covers far more chart types and built-in interactions, such as maps, geo and large dataset tools, so it fits dashboards that need those features. Both are MIT or Apache-licensed, so the decision rests on features and API style.

## 138: When should you choose Recharts or Nivo instead of react-chartjs-2?

Choose Recharts or Nivo when you want SVG charts that React owns, because each element is a React node that you can style, test and inspect. react-chartjs-2 draws to a canvas, so you cannot query chart elements in the DOM or attach native event handlers to individual bars. For interactive, pixel-precise, high-volume charts, canvas is often the better choice.

## 139: What are the limits of react-chartjs-2 compared with Highcharts?

Chart.js has no built-in maps, financial stock charts or treemap-style advanced charts, so those need plugins or another library. Highcharts includes many more chart types, tooling for accessibility and export, and commercial support. Highcharts requires a license for many commercial uses, so the choice depends on features and budget.

## 140: How do you keep plugin licenses under control?

List every chart plugin in your dependency audit, read its license field, and confirm that it allows commercial use. Chart.js, react-chartjs-2 and the common zoom and adapter plugins are MIT-licensed, but a plugin written by someone else may not be. Record the decision in the project documentation, so future upgrades do not add a plugin that breaks your license policy.

## 141: How do you test that a click on a bar navigates to another page?

Mock the chart component so that it exposes its `onClick` prop, then call that prop with a fake event and an element list. The test asserts that your handler calls the router with the right URL. Test the real canvas click only in end-to-end tests, because jsdom does not lay out the canvas.

```tsx
import { vi, it, expect } from "vitest";
import { render } from "@testing-library/react";

const { push } = vi.hoisted(() => ({ push: vi.fn() }));
vi.mock("next/navigation", () => ({ useRouter: () => ({ push }) }));
vi.mock("react-chartjs-2", () => ({
  Bar: (props: { onClick: (e: unknown) => void }) => (
    <button data-testid="bar" onClick={() => props.onClick({})} />
  ),
}));

it("navigates on click", async () => {
  const { ClickableBars } = await import("./ClickableBars");
  const { getByTestId } = render(<ClickableBars />);
  getByTestId("bar").click();
  expect(push).toHaveBeenCalledWith("/orders");
});
```

If the handler calls `getElementAtEvent`, mock that helper too, because the fake event has no real canvas position to resolve.

## 142: How do you type the event in an onClick handler?

The `onClick` prop is a React mouse event for the canvas, so type the parameter as `MouseEvent<HTMLCanvasElement>` from React. The helper functions accept that same type, which avoids casts. Use the event's `nativeEvent` only inside Chart.js code, and keep React types in your component.

```tsx
import type { MouseEvent } from "react";

function handleClick(event: MouseEvent<HTMLCanvasElement>) {
  console.log(event.clientX, event.clientY);
}
```

## 143: How do you render a chart inside a Suspense boundary with data fetching?

Put the data fetch in a component that suspends, and render the chart inside it after the data resolves. Wrap that component in `Suspense` with a fallback that has the same height as the chart, so the page does not jump when the data arrives. With React 19 and a framework data layer, the fetch can run on the server and stream the chart to the client.

```tsx
import { Suspense } from "react";

export function Page() {
  return (
    <Suspense fallback={<div style={{ height: 300 }} aria-busy="true" />}>
      <RevenueChart />
    </Suspense>
  );
}
```

`RevenueChart` is an async component or a client component that reads data through a cached fetch, and its chart uses the same fixed height.

## 144: How do you show a loading state for a chart?

Show a placeholder with the same dimensions as the chart while the data is loading, and announce the state with `aria-busy` or a status message. Do not render an empty chart, because Chart.js draws the axes and may flash a misleading scale. Swap the placeholder for the chart once the data is ready.

## 145: How do you handle an empty dataset gracefully?

Check the data before you render the chart, and show a message such as "No data for this period" when every dataset is empty. An empty chart is valid for Chart.js, but the axes default to a meaningless range, and users read that as data. A message in the same box keeps the layout stable.

```tsx
const hasData = data.datasets.some((d) => d.data.length > 0);
if (!hasData) return <p role="status">No data for this period.</p>;
return <Bar data={data} />;
```

## 146: How do you add keyboard navigation to chart elements?

Chart.js has no built-in keyboard support for elements, so add a `keydown` handler on a wrapper element and move the active element with `chart.setActiveElements` and `chart.tooltip?.setActiveElements`. Track the index in component state, handle the arrow keys and Enter, and call `chart.update()` after each change. Provide a data table as well, because keyboard users may prefer it.

```tsx
function move(
  chart: Chart<"bar">,
  index: number,
  delta: number,
  count: number,
) {
  const next = (index + delta + count) % count;
  chart.setActiveElements([{ datasetIndex: 0, index: next }]);
  chart.tooltip?.setActiveElements([{ datasetIndex: 0, index: next }], {
    x: 0,
    y: 0,
  });
  chart.update();
  return next;
}
```

Call `move` from an `onKeyDown` handler on the wrapper, with `delta` set to `1` for ArrowRight and `-1` for ArrowLeft.

## 147: How would you design a reusable chart component API?

Expose a small set of props that describe the domain, such as `series`, `unit`, `height` and `ariaLabel`, and build the Chart.js config inside the component. Hide `options`, `plugins` and the Chart.js types from callers, except for a documented escape hatch. Keep the component a client component with stable memoized data, so that every caller gets the same update and cleanup behaviour.

```tsx
type SeriesPoint = { label: string; value: number };

type TrendChartProps = {
  title: string;
  series: SeriesPoint[];
  unit: string;
  ariaLabel: string;
  height?: number;
};

export function TrendChart({
  title,
  series,
  unit,
  ariaLabel,
  height = 280,
}: TrendChartProps) {
  // Build the Chart.js data and options from the domain props here.
  return null;
}
```

The props describe the domain, so changing the chart library later affects one file.

## 148: How do you debug a chart that does not update when state changes?

Check first that the data prop changed by reference, because the wrapper compares arrays and objects by identity and skips the effect when nothing changed. Mutating the same array in place and passing it again does not trigger an update, so create new arrays with spread or `map`. If the data is correct, check that the dataset key is unique, since a duplicate key makes the wrapper copy values onto the wrong dataset.

## 149: How do you handle malformed chart data?

Validate the data at the boundary, before it reaches the chart, with a schema or a type guard. Drop or replace values that are not finite numbers, and make sure all datasets have the same length as the labels. Log the problem with enough detail to fix the source, and show the user a message instead of a broken chart.

```ts
const isFinite = (v: unknown): v is number =>
  typeof v === "number" && Number.isFinite(v);

export function cleanSeries(values: unknown[]): (number | null)[] {
  return values.map((v) => (isFinite(v) ? v : null));
}
```

Chart.js draws `null` as a gap, which is usually more honest than a zero.

## 150: How do you design a dashboard with many charts for good performance?

Render charts lazily, so that only the ones in the viewport create a canvas. Share the aggregated data across charts through a single fetch or a query cache, and memoize each chart's data and options so that unrelated state changes do not reach the charts. Use decimation and `updateMode` for dense series, and load chart libraries with `next/dynamic` or a route split so the first page stays small.
