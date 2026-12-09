# Recharts and Chart.js Interview Questions and Answers

_Last updated: December 9, 2026_

150 Recharts and Chart.js interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The first part covers Recharts, the second part covers Chart.js and react-chartjs-2, and the last part compares the two libraries.

The answers target Recharts 3 (3.x line, React components on SVG), Chart.js 4 (4.4.x, canvas based) and react-chartjs-2 5 (React wrapper for Chart.js 4). Code examples use JavaScript and JSX.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Recharts?](#1-what-is-recharts)
- [2: What is Chart.js?](#2-what-is-chartjs)
- [3: How do Recharts and Chart.js draw their charts?](#3-how-do-recharts-and-chartjs-draw-their-charts)
- [4: How do you install Recharts?](#4-how-do-you-install-recharts)
- [5: How do you install Chart.js and react-chartjs-2?](#5-how-do-you-install-chartjs-and-react-chartjs-2)
- [6: What is the simplest Recharts line chart?](#6-what-is-the-simplest-recharts-line-chart)
- [7: What does the dataKey prop do?](#7-what-does-the-datakey-prop-do)
- [8: What is ResponsiveContainer in Recharts?](#8-what-is-responsivecontainer-in-recharts)
- [9: Why does my Recharts chart not show up when I use ResponsiveContainer?](#9-why-does-my-recharts-chart-not-show-up-when-i-use-responsivecontainer)
- [10: What is a BarChart in Recharts?](#10-what-is-a-barchart-in-recharts)
- [11: What is an AreaChart in Recharts?](#11-what-is-an-areachart-in-recharts)
- [12: What is a PieChart in Recharts?](#12-what-is-a-piechart-in-recharts)
- [13: How do you colour each slice of a Recharts pie chart?](#13-how-do-you-colour-each-slice-of-a-recharts-pie-chart)
- [14: What is the difference between a pie chart and a donut chart in Recharts?](#14-what-is-the-difference-between-a-pie-chart-and-a-donut-chart-in-recharts)
- [15: What is a ScatterChart in Recharts?](#15-what-is-a-scatterchart-in-recharts)
- [16: What do CartesianGrid, XAxis and YAxis do?](#16-what-do-cartesiangrid-xaxis-and-yaxis-do)
- [17: How do you add a tooltip in Recharts?](#17-how-do-you-add-a-tooltip-in-recharts)
- [18: How do you add a legend in Recharts?](#18-how-do-you-add-a-legend-in-recharts)
- [19: What does the Line type prop do?](#19-what-does-the-line-type-prop-do)
- [20: How do you show dots on a Recharts line?](#20-how-do-you-show-dots-on-a-recharts-line)
- [21: How do you stack bars in Recharts?](#21-how-do-you-stack-bars-in-recharts)
- [22: What is the difference between a Line and an Area in Recharts?](#22-what-is-the-difference-between-a-line-and-an-area-in-recharts)
- [23: What is ComposedChart in Recharts?](#23-what-is-composedchart-in-recharts)
- [24: What is RadarChart in Recharts?](#24-what-is-radarchart-in-recharts)
- [25: How do you animate a Recharts series?](#25-how-do-you-animate-a-recharts-series)
- [26: What is the Recharts syncId prop used for?](#26-what-is-the-recharts-syncid-prop-used-for)
- [27: What is ReferenceLine in Recharts?](#27-what-is-referenceline-in-recharts)
- [28: What does a Brush do in Recharts?](#28-what-does-a-brush-do-in-recharts)
- [29: How do you hide one series in a Recharts legend?](#29-how-do-you-hide-one-series-in-a-recharts-legend)
- [30: What does the connectNulls prop do?](#30-what-does-the-connectnulls-prop-do)
- [31: How do you format numbers on a Recharts axis?](#31-how-do-you-format-numbers-on-a-recharts-axis)
- [32: What is the difference between a category axis and a number axis in Recharts?](#32-what-is-the-difference-between-a-category-axis-and-a-number-axis-in-recharts)
- [33: How do you change the colour of a Recharts line?](#33-how-do-you-change-the-colour-of-a-recharts-line)
- [34: How do you make a Recharts chart react to a click on a bar?](#34-how-do-you-make-a-recharts-chart-react-to-a-click-on-a-bar)
- [35: What is a Recharts Legend and what props does it take?](#35-what-is-a-recharts-legend-and-what-props-does-it-take)
- [36: What is Chart.js?](#36-what-is-chartjs)
- [37: How do you create a basic Chart.js line chart?](#37-how-do-you-create-a-basic-chartjs-line-chart)
- [38: What is chart.js/auto?](#38-what-is-chartjsauto)
- [39: What does the Chart.js type property accept?](#39-what-does-the-chartjs-type-property-accept)
- [40: What is a dataset in Chart.js?](#40-what-is-a-dataset-in-chartjs)
- [41: How do you register Chart.js components when you import only what you need?](#41-how-do-you-register-chartjs-components-when-you-import-only-what-you-need)
- [42: What does the responsive option do in Chart.js?](#42-what-does-the-responsive-option-do-in-chartjs)
- [43: What does maintainAspectRatio do in Chart.js?](#43-what-does-maintainaspectratio-do-in-chartjs)
- [44: How do you update a Chart.js chart after the data changes?](#44-how-do-you-update-a-chartjs-chart-after-the-data-changes)
- [45: How do you destroy a Chart.js chart?](#45-how-do-you-destroy-a-chartjs-chart)
- [46: How do you get an existing Chart.js instance from a canvas?](#46-how-do-you-get-an-existing-chartjs-instance-from-a-canvas)
- [47: How do you show a legend and a title in Chart.js?](#47-how-do-you-show-a-legend-and-a-title-in-chartjs)
- [48: What are scales in Chart.js?](#48-what-are-scales-in-chartjs)
- [49: How do you make a horizontal bar chart in Chart.js?](#49-how-do-you-make-a-horizontal-bar-chart-in-chartjs)
- [50: What is react-chartjs-2?](#50-what-is-react-chartjs-2)

### Moderate Questions (51-100)

- [51: How do you build a custom tooltip in Recharts?](#51-how-do-you-build-a-custom-tooltip-in-recharts)
- [52: How do you draw a line for the average value in Recharts?](#52-how-do-you-draw-a-line-for-the-average-value-in-recharts)
- [53: How do you show a chart with two Y axes in Recharts?](#53-how-do-you-show-a-chart-with-two-y-axes-in-recharts)
- [54: How do you handle missing or null values in Recharts?](#54-how-do-you-handle-missing-or-null-values-in-recharts)
- [55: What is the difference between using width and height props and ResponsiveContainer in Recharts?](#55-what-is-the-difference-between-using-width-and-height-props-and-responsivecontainer-in-recharts)
- [56: How do you make a Recharts chart read well on mobile?](#56-how-do-you-make-a-recharts-chart-read-well-on-mobile)
- [57: How do you pass your own data shape to a Recharts series?](#57-how-do-you-pass-your-own-data-shape-to-a-recharts-series)
- [58: How do you show a value in the middle of a donut chart?](#58-how-do-you-show-a-value-in-the-middle-of-a-donut-chart)
- [59: How do you add a label to each bar in Recharts?](#59-how-do-you-add-a-label-to-each-bar-in-recharts)
- [60: How do you change the colour of individual bars based on the value?](#60-how-do-you-change-the-colour-of-individual-bars-based-on-the-value)
- [61: How do you show a Recharts chart from data that loads asynchronously?](#61-how-do-you-show-a-recharts-chart-from-data-that-loads-asynchronously)
- [62: How do you use a Recharts chart with TypeScript?](#62-how-do-you-use-a-recharts-chart-with-typescript)
- [63: How do you create a Chart.js chart in React with react-chartjs-2?](#63-how-do-you-create-a-chartjs-chart-in-react-with-react-chartjs-2)
- [64: Why must you call ChartJS.register in react-chartjs-2?](#64-why-must-you-call-chartjsregister-in-react-chartjs-2)
- [65: How do you get the Chart.js instance from a react-chartjs-2 component?](#65-how-do-you-get-the-chartjs-instance-from-a-react-chartjs-2-component)
- [66: How do you update the data of a react-chartjs-2 chart?](#66-how-do-you-update-the-data-of-a-react-chartjs-2-chart)
- [67: Why does my react-chartjs-2 chart keep resizing or grow each time it renders?](#67-why-does-my-react-chartjs-2-chart-keep-resizing-or-grow-each-time-it-renders)
- [68: What does the options.plugins.tooltip section control in Chart.js?](#68-what-does-the-optionspluginstooltip-section-control-in-chartjs)
- [69: What is the interaction option in Chart.js?](#69-what-is-the-interaction-option-in-chartjs)
- [70: How do you format axis ticks in Chart.js?](#70-how-do-you-format-axis-ticks-in-chartjs)
- [71: How do you change the colours of a Chart.js dataset?](#71-how-do-you-change-the-colours-of-a-chartjs-dataset)
- [72: How do you fill the area under a line in Chart.js?](#72-how-do-you-fill-the-area-under-a-line-in-chartjs)
- [73: How do you show a Chart.js chart with a time x axis?](#73-how-do-you-show-a-chartjs-chart-with-a-time-x-axis)
- [74: How do you turn off animation in Chart.js?](#74-how-do-you-turn-off-animation-in-chartjs)
- [75: How do you handle a click on a Chart.js element?](#75-how-do-you-handle-a-click-on-a-chartjs-element)
- [76: How do you add a custom plugin to Chart.js?](#76-how-do-you-add-a-custom-plugin-to-chartjs)
- [77: How do you register a plugin globally in Chart.js?](#77-how-do-you-register-a-plugin-globally-in-chartjs)
- [78: What is the difference between options.plugins and the plugins array in Chart.js?](#78-what-is-the-difference-between-optionsplugins-and-the-plugins-array-in-chartjs)
- [79: How does Chart.js handle large data sets?](#79-how-does-chartjs-handle-large-data-sets)
- [80: What is the Decimation plugin in Chart.js?](#80-what-is-the-decimation-plugin-in-chartjs)
- [81: Why does my Chart.js chart look blurry on high density screens?](#81-why-does-my-chartjs-chart-look-blurry-on-high-density-screens)
- [82: How do you export a Chart.js chart as an image?](#82-how-do-you-export-a-chartjs-chart-as-an-image)
- [83: How do you show or hide a dataset in Chart.js at runtime?](#83-how-do-you-show-or-hide-a-dataset-in-chartjs-at-runtime)
- [84: How do you animate only one part of a Chart.js update?](#84-how-do-you-animate-only-one-part-of-a-chartjs-update)
- [85: How do you use scriptable options in Chart.js?](#85-how-do-you-use-scriptable-options-in-chartjs)
- [86: How do you set global defaults for all Chart.js charts?](#86-how-do-you-set-global-defaults-for-all-chartjs-charts)
- [87: How do you make a Chart.js chart accessible?](#87-how-do-you-make-a-chartjs-chart-accessible)
- [88: What is the difference between a bubble chart and a scatter chart in Chart.js?](#88-what-is-the-difference-between-a-bubble-chart-and-a-scatter-chart-in-chartjs)
- [89: How do you use Chart.js with a Next.js app?](#89-how-do-you-use-chartjs-with-a-nextjs-app)
- [90: How do you use Recharts with server side rendering?](#90-how-do-you-use-recharts-with-server-side-rendering)
- [91: How do you test a Recharts or Chart.js chart in a unit test?](#91-how-do-you-test-a-recharts-or-chartjs-chart-in-a-unit-test)
- [92: Why does ResponsiveContainer show a warning about width or height being zero in tests?](#92-why-does-responsivecontainer-show-a-warning-about-width-or-height-being-zero-in-tests)
- [93: How do you add a second data series to a Chart.js line chart?](#93-how-do-you-add-a-second-data-series-to-a-chartjs-line-chart)
- [94: How do you put two Chart.js datasets on different y axes?](#94-how-do-you-put-two-chartjs-datasets-on-different-y-axes)
- [95: How do you make a stacked bar chart in Chart.js?](#95-how-do-you-make-a-stacked-bar-chart-in-chartjs)
- [96: How do you draw a mixed chart with bars and a line in Chart.js?](#96-how-do-you-draw-a-mixed-chart-with-bars-and-a-line-in-chartjs)
- [97: What is the Chart.js parsing option for?](#97-what-is-the-chartjs-parsing-option-for)
- [98: How do you use react-chartjs-2 with a custom legend?](#98-how-do-you-use-react-chartjs-2-with-a-custom-legend)
- [99: What is the Chart.js tooltip external option for?](#99-what-is-the-chartjs-tooltip-external-option-for)
- [100: How do you compare a Recharts chart and a Chart.js chart in one project?](#100-how-do-you-compare-a-recharts-chart-and-a-chartjs-chart-in-one-project)

### Advanced Questions (101-150)

- [101: How does Recharts decide what to draw for a series?](#101-how-does-recharts-decide-what-to-draw-for-a-series)
- [102: Why can a large Recharts chart become slow?](#102-why-can-a-large-recharts-chart-become-slow)
- [103: How do you stop a Recharts tooltip from re-rendering the whole chart on each mouse move?](#103-how-do-you-stop-a-recharts-tooltip-from-re-rendering-the-whole-chart-on-each-mouse-move)
- [104: How do you memoize Recharts data?](#104-how-do-you-memoize-recharts-data)
- [105: What is a custom shape in Recharts and how do you add one?](#105-what-is-a-custom-shape-in-recharts-and-how-do-you-add-one)
- [106: What is the Customized component in Recharts and what changed in Recharts 3?](#106-what-is-the-customized-component-in-recharts-and-what-changed-in-recharts-3)
- [107: How do you migrate a Recharts 2 project to Recharts 3?](#107-how-do-you-migrate-a-recharts-2-project-to-recharts-3)
- [108: Why is a Recharts 3.0.1 install an issue for some teams?](#108-why-is-a-recharts-301-install-an-issue-for-some-teams)
- [109: How do you build a chart that updates with live data in Recharts?](#109-how-do-you-build-a-chart-that-updates-with-live-data-in-recharts)
- [110: How do you make a Recharts chart accessible?](#110-how-do-you-make-a-recharts-chart-accessible)
- [111: How does Chart.js draw and redraw a chart internally?](#111-how-does-chartjs-draw-and-redraw-a-chart-internally)
- [112: What do controllers, elements and scales mean in Chart.js?](#112-what-do-controllers-elements-and-scales-mean-in-chartjs)
- [113: How do you write a Chart.js plugin that draws a threshold line?](#113-how-do-you-write-a-chartjs-plugin-that-draws-a-threshold-line)
- [114: Why does Chart.js need the plugin id to match the options key?](#114-why-does-chartjs-need-the-plugin-id-to-match-the-options-key)
- [115: How do you control the order in which Chart.js plugins run?](#115-how-do-you-control-the-order-in-which-chartjs-plugins-run)
- [116: How does the Chart.js tooltip find the elements under the pointer?](#116-how-does-the-chartjs-tooltip-find-the-elements-under-the-pointer)
- [117: How do you update one data point in a large Chart.js chart without redrawing everything?](#117-how-do-you-update-one-data-point-in-a-large-chartjs-chart-without-redrawing-everything)
- [118: What is the performance cost of many Chart.js charts on one page?](#118-what-is-the-performance-cost-of-many-chartjs-charts-on-one-page)
- [119: How do you clean up Chart.js in a React effect?](#119-how-do-you-clean-up-chartjs-in-a-react-effect)
- [120: Why does react-chartjs-2 create the chart in a useEffect and not during render?](#120-why-does-react-chartjs-2-create-the-chart-in-a-useeffect-and-not-during-render)
- [121: How does react-chartjs-2 know when to update the chart?](#121-how-does-react-chartjs-2-know-when-to-update-the-chart)
- [122: How do you handle React 18 Strict Mode with Chart.js?](#122-how-do-you-handle-react-18-strict-mode-with-chartjs)
- [123: How do you show a streaming chart with Chart.js?](#123-how-do-you-show-a-streaming-chart-with-chartjs)
- [124: What is the Chart.js animation option per dataset and how does it differ from the global option?](#124-what-is-the-chartjs-animation-option-per-dataset-and-how-does-it-differ-from-the-global-option)
- [125: How do you measure the rendering time of a Chart.js chart?](#125-how-do-you-measure-the-rendering-time-of-a-chartjs-chart)
- [126: How do you build a reusable chart component on top of react-chartjs-2?](#126-how-do-you-build-a-reusable-chart-component-on-top-of-react-chartjs-2)
- [127: Why should you memoize Chart.js options in react-chartjs-2?](#127-why-should-you-memoize-chartjs-options-in-react-chartjs-2)
- [128: How do you handle a chart in a table with hundreds of rows?](#128-how-do-you-handle-a-chart-in-a-table-with-hundreds-of-rows)
- [129: How do you draw a chart on a server and send it to the client?](#129-how-do-you-draw-a-chart-on-a-server-and-send-it-to-the-client)
- [130: How does Chart.js handle device pixel ratio and crisp lines?](#130-how-does-chartjs-handle-device-pixel-ratio-and-crisp-lines)
- [131: How do you add a zoom and pan feature to a Chart.js chart?](#131-how-do-you-add-a-zoom-and-pan-feature-to-a-chartjs-chart)
- [132: How do you draw a gradient fill in Chart.js?](#132-how-do-you-draw-a-gradient-fill-in-chartjs)
- [133: How do you keep a Chart.js chart in sync with a data store like Redux or Zustand?](#133-how-do-you-keep-a-chartjs-chart-in-sync-with-a-data-store-like-redux-or-zustand)
- [134: What is the risk of mutating the chart data inside the Chart.js instance from React state?](#134-what-is-the-risk-of-mutating-the-chart-data-inside-the-chartjs-instance-from-react-state)
- [135: How do you handle very wide ranges of values in Chart.js?](#135-how-do-you-handle-very-wide-ranges-of-values-in-chartjs)
- [136: How do you handle a Recharts chart with a very wide date range?](#136-how-do-you-handle-a-recharts-chart-with-a-very-wide-date-range)
- [137: How do you show the difference between two series in Recharts?](#137-how-do-you-show-the-difference-between-two-series-in-recharts)
- [138: How do you make a Recharts chart respond to a chart-wide click on empty space?](#138-how-do-you-make-a-recharts-chart-respond-to-a-chart-wide-click-on-empty-space)
- [139: How do you build a waterfall chart with Recharts?](#139-how-do-you-build-a-waterfall-chart-with-recharts)
- [140: How do you show a funnel or a Sankey diagram with Recharts?](#140-how-do-you-show-a-funnel-or-a-sankey-diagram-with-recharts)
- [141: How do you choose between Recharts and Chart.js in a design system?](#141-how-do-you-choose-between-recharts-and-chartjs-in-a-design-system)
- [142: How would you debug a chart that renders blank in production but works locally?](#142-how-would-you-debug-a-chart-that-renders-blank-in-production-but-works-locally)
- [143: How do you test that the Chart.js options are correct without a canvas?](#143-how-do-you-test-that-the-chartjs-options-are-correct-without-a-canvas)
- [144: What does the Recharts vs Chart.js choice mean for accessibility?](#144-what-does-the-recharts-vs-chartjs-choice-mean-for-accessibility)
- [145: How do Recharts and Chart.js differ in their API style?](#145-how-do-recharts-and-chartjs-differ-in-their-api-style)
- [146: How do Recharts and Chart.js differ in how they handle custom visuals?](#146-how-do-recharts-and-chartjs-differ-in-how-they-handle-custom-visuals)
- [147: How do Recharts and Chart.js differ in bundle size and tree shaking?](#147-how-do-recharts-and-chartjs-differ-in-bundle-size-and-tree-shaking)
- [148: How do Recharts and Chart.js differ in chart types?](#148-how-do-recharts-and-chartjs-differ-in-chart-types)
- [149: When would you pick Chart.js for a dashboard and Recharts for a product page?](#149-when-would-you-pick-chartjs-for-a-dashboard-and-recharts-for-a-product-page)
- [150: What questions should you ask before you choose a charting library for a project?](#150-what-questions-should-you-ask-before-you-choose-a-charting-library-for-a-project)

---

# Easy Questions (1-50)

## 1: What is Recharts?

Recharts is a charting library for React. You build charts from React components such as `LineChart`, `BarChart`, `XAxis` and `Tooltip`, and it draws them as SVG in the DOM. Because each part of the chart is a component, you can compose a chart the same way you compose the rest of a React page.

## 2: What is Chart.js?

Chart.js is a general purpose charting library for the browser. You create a chart by passing a configuration object (type, data and options) to `new Chart(canvas, config)`, and it draws the chart on an HTML canvas. It is not tied to any framework, and react-chartjs-2 is the official wrapper when you use it with React.

## 3: How do Recharts and Chart.js draw their charts?

Recharts renders SVG elements, so every bar, line and label is a DOM node that React manages. Chart.js renders to a `<canvas>` element with the 2D drawing API, so it keeps no DOM node per data point. That difference affects styling, accessibility, performance with large data sets and how you hook into events.

## 4: How do you install Recharts?

Install it with npm, yarn or pnpm:

```bash
npm install recharts
```

Recharts 3 is a React library, so React must be installed in the same project. It works with the React versions that the current Recharts 3 release lists as peer dependencies.

## 5: How do you install Chart.js and react-chartjs-2?

Install the chart library and the React wrapper together:

```bash
npm install chart.js react-chartjs-2
```

react-chartjs-2 version 5 pairs with Chart.js version 4. Use react-chartjs-2 version 4 only with Chart.js version 3.

## 6: What is the simplest Recharts line chart?

A line chart needs a data array, a `LineChart` container and at least one `Line` with a `dataKey` that names a field in each data object:

```jsx
import { LineChart, Line, XAxis, YAxis, Tooltip } from "recharts";

const data = [
  { month: "Jan", sales: 120 },
  { month: "Feb", sales: 180 },
  { month: "Mar", sales: 90 },
];

export function SalesChart() {
  return (
    <LineChart width={500} height={300} data={data}>
      <XAxis dataKey="month" />
      <YAxis />
      <Tooltip />
      <Line type="monotone" dataKey="sales" stroke="#2563eb" />
    </LineChart>
  );
}
```

## 7: What does the dataKey prop do?

`dataKey` tells a series or axis which field to read from each object in the `data` array. In the example above, `<Line dataKey="sales" />` draws one point for each `sales` value and `<XAxis dataKey="month" />` labels each point with its `month`. The value can also be a function that receives the data item and returns the value.

## 8: What is ResponsiveContainer in Recharts?

`ResponsiveContainer` is a wrapper that measures its parent element and passes the size to the chart inside it. When the window or the parent changes size, the chart redraws to fit. Set a width and height on it, usually as percentages for the width and a fixed number or percentage for the height:

```jsx
import { ResponsiveContainer, LineChart, Line } from "recharts";

export function ResponsiveSales({ data }) {
  return (
    <ResponsiveContainer width="100%" height={300}>
      <LineChart data={data}>
        <Line dataKey="sales" stroke="#2563eb" />
      </LineChart>
    </ResponsiveContainer>
  );
}
```

## 9: Why does my Recharts chart not show up when I use ResponsiveContainer?

The most common reason is that the parent element has no height. `ResponsiveContainer` takes its size from the parent, so if the parent has a height of zero, the chart is zero pixels high. Give the parent a height, or give `ResponsiveContainer` a fixed pixel height.

## 10: What is a BarChart in Recharts?

`BarChart` draws vertical bars by default, one bar per category or data point. You add one or more `Bar` components, each with its own `dataKey`. It is the usual choice for comparing values between categories, such as revenue per region.

## 11: What is an AreaChart in Recharts?

`AreaChart` draws a line and fills the space between the line and the axis. It is useful for showing a total over time, such as the number of active users per day. It takes `Area` components, which accept the same `dataKey` and `stroke` props as `Line`.

## 12: What is a PieChart in Recharts?

`PieChart` draws a pie or, with an inner radius, a donut chart. You pass the data to a `Pie` component and set `dataKey` to the numeric field. You can colour each slice by putting `Cell` components inside the `Pie`.

## 13: How do you colour each slice of a Recharts pie chart?

Render one `Cell` per data item inside the `Pie` and give each cell a `fill`:

```jsx
import { PieChart, Pie, Cell } from "recharts";

const colors = ["#2563eb", "#16a34a", "#f59e0b"];

export function Share({ data }) {
  return (
    <PieChart width={300} height={300}>
      <Pie data={data} dataKey="value" nameKey="name" outerRadius={100}>
        {data.map((entry, index) => (
          <Cell key={entry.name} fill={colors[index % colors.length]} />
        ))}
      </Pie>
    </PieChart>
  );
}
```

## 14: What is the difference between a pie chart and a donut chart in Recharts?

They are the same `Pie` component. A donut chart is a pie with an `innerRadius` above zero. For example, `<Pie innerRadius={60} outerRadius={100} ... />` leaves a hole in the middle, where you can place a total or a label.

## 15: What is a ScatterChart in Recharts?

`ScatterChart` plots points on two numeric axes. You use `XAxis` and `YAxis` with `type="number"` and a `Scatter` component whose data holds the x and y values. It is used to show the relationship between two measurements, such as height and weight.

## 16: What do CartesianGrid, XAxis and YAxis do?

`CartesianGrid` draws the background grid lines, `XAxis` draws the horizontal axis and `YAxis` draws the vertical axis. Each axis can take `dataKey`, `type` (for example `number` or `category`), `tickFormatter` to change how tick labels look, and `domain` to set the minimum and maximum values.

## 17: How do you add a tooltip in Recharts?

Add the `Tooltip` component inside the chart. It shows the values of the series under the mouse pointer. You can change its content with the `content` prop or change how each value is formatted with the `formatter` prop:

```jsx
<LineChart width={500} height={300} data={data}>
  <XAxis dataKey="month" />
  <YAxis />
  <Tooltip formatter={(value) => `$${value}`} />
  <Line dataKey="sales" />
</LineChart>
```

## 18: How do you add a legend in Recharts?

Render the `Legend` component inside the chart. It lists each series with its colour and name, which comes from the `name` prop on the series (or the `dataKey` if you do not set one). Put `Legend` in the chart and the library places it at the bottom by default.

## 19: What does the Line type prop do?

`type` sets how the line connects the points. `linear` draws straight lines between points, `monotone` draws a smooth curve that does not overshoot between points, and `step` draws square steps. The default is `linear`.

## 20: How do you show dots on a Recharts line?

Dots are shown by default. Set `dot={false}` to hide them, or pass an object such as `dot={{ r: 4 }}` to change their size. `activeDot` controls the dot that appears on the point under the pointer.

## 21: How do you stack bars in Recharts?

Give each `Bar` the same `stackId` value. The bars then sit on top of each other instead of side by side:

```jsx
<BarChart width={500} height={300} data={data}>
  <XAxis dataKey="month" />
  <YAxis />
  <Bar dataKey="online" stackId="a" fill="#2563eb" />
  <Bar dataKey="store" stackId="a" fill="#16a34a" />
</BarChart>
```

## 22: What is the difference between a Line and an Area in Recharts?

A `Line` only draws the line. An `Area` draws the line and fills the space underneath it with a colour and an opacity. Use `Area` when the size of the value matters, and `Line` when you care about the trend only.

## 23: What is ComposedChart in Recharts?

`ComposedChart` lets you mix different series types on one set of axes, for example a bar series and a line series for the same data. You place `Bar`, `Line` and `Area` components in the same chart.

## 24: What is RadarChart in Recharts?

`RadarChart` draws a spider or radar chart, where each category is an axis that starts from the centre. You use it to compare several measures for one or more items, such as skill scores. It uses `PolarGrid`, `PolarAngleAxis`, `PolarRadiusAxis` and `Radar` components.

## 25: How do you animate a Recharts series?

Series animate when the chart first renders and when the data changes. Set `isAnimationActive={false}` to turn animation off for one series, and use `animationDuration` (in milliseconds) to change how long it takes. Turn animation off for charts with very frequent updates, because it can make the chart look laggy.

## 26: What is the Recharts syncId prop used for?

Charts that share the same `syncId` value share their tooltip and their brush position. If you put two charts with the same `syncId` on a dashboard, hovering over one chart also shows the matching point on the other. It is a simple way to link charts that show the same time range.

## 27: What is ReferenceLine in Recharts?

`ReferenceLine` draws a fixed horizontal or vertical line at a value you choose. It is often used for targets or averages. Set `y` for a horizontal line or `x` for a vertical line, and add a `label` if you want text next to it:

```jsx
<LineChart data={data} width={500} height={300}>
  <XAxis dataKey="month" />
  <YAxis />
  <Line dataKey="sales" />
  <ReferenceLine y={150} stroke="red" label="Target" />
</LineChart>
```

## 28: What does a Brush do in Recharts?

`Brush` adds a small preview strip under the chart. The user drags the handles to choose which part of the data is shown in the main chart. Pass it `dataKey` for the labels it shows and `startIndex` and `endIndex` if you want a default range.

## 29: How do you hide one series in a Recharts legend?

The `Legend` component has an `onClick` prop, and you can keep your own state for which series are visible. Filter the `Line` or `Bar` components you render based on that state, so the hidden series is not drawn. Recharts does not hide series on its own unless you set that up.

## 30: What does the connectNulls prop do?

By default a `Line` stops where the data has a missing value (`null` or `undefined`). Set `connectNulls` to draw the line across the gap from the point before the gap to the point after it.

## 31: How do you format numbers on a Recharts axis?

Use `tickFormatter` on the axis. It receives the raw value and returns the text to show:

```jsx
<YAxis tickFormatter={(value) => `$${value.toLocaleString("en-US")}`} />
```

Use `Intl.NumberFormat` or `toLocaleString` for locale aware numbers, so you do not have to write the separators by hand.

## 32: What is the difference between a category axis and a number axis in Recharts?

A category axis places items one after another, in the order of the data, and the values are labels such as month names. A number axis places points at their real numeric position, which is needed for scatter charts and for uneven x values. You set this with `type="category"` or `type="number"` on `XAxis` and `YAxis`.

## 33: How do you change the colour of a Recharts line?

Use the `stroke` prop for the line colour and `strokeWidth` for its thickness. Bars and areas use `fill` for their colour. Recharts passes these values to SVG, so any CSS colour value works.

## 34: How do you make a Recharts chart react to a click on a bar?

Series such as `Bar` accept an `onClick` prop, and the chart reports mouse events on its elements through that prop. Event arguments changed between Recharts 2 and Recharts 3, so check the Recharts 3 API reference for the exact arguments before you read data from the event.

## 35: What is a Recharts Legend and what props does it take?

`Legend` lists the series in the chart. Common props are `layout` (`horizontal` or `vertical`), `verticalAlign` (`top` or `bottom`) and `align` (`left`, `center` or `right`). You can also pass a `formatter` to change the text of each legend item.

## 36: What is Chart.js?

Chart.js is an open source JavaScript charting library that draws charts on an HTML canvas. It supports common chart types such as line, bar, pie, doughnut, radar, polar area, scatter and bubble, and it comes with animation, tooltips, a legend and responsive resizing out of the box.

## 37: How do you create a basic Chart.js line chart?

Get the canvas element, then create a `Chart` with a configuration object. The `type` sets the chart type, `data` holds the labels and the datasets, and `options` controls the look:

```html
<canvas id="sales"></canvas>
```

```js
import Chart from "chart.js/auto";

const ctx = document.getElementById("sales");

new Chart(ctx, {
  type: "line",
  data: {
    labels: ["Jan", "Feb", "Mar"],
    datasets: [{ label: "Sales", data: [120, 180, 90] }],
  },
});
```

## 38: What is chart.js/auto?

`chart.js/auto` is an entry point that imports and registers every chart type, scale, element and plugin. It is the easiest way to start, because you do not need to register anything. The cost is a larger bundle, so production apps that care about size often register only the parts they use.

## 39: What does the Chart.js type property accept?

`type` is a string that selects the chart. Common values are `line`, `bar`, `pie`, `doughnut`, `polarArea`, `radar`, `scatter` and `bubble`. Each type uses a matching controller, which you must register if you import only parts of Chart.js.

## 40: What is a dataset in Chart.js?

A dataset is one series of values. A chart can have many datasets, and each one has a `label`, a `data` array and style options such as `borderColor` and `backgroundColor`. The labels on the x axis come from `data.labels`, which is shared by the datasets.

## 41: How do you register Chart.js components when you import only what you need?

Import the parts from `chart.js` and call `Chart.register` once before you create a chart:

```js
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

If you forget one of these, Chart.js throws an error that names the missing controller, element or scale.

## 42: What does the responsive option do in Chart.js?

When `responsive` is `true`, the chart resizes when its container changes size. Chart.js watches the container element, so it needs a parent with a set width. Chart.js is responsive by default, and it keeps the aspect ratio unless you set `maintainAspectRatio: false`.

## 43: What does maintainAspectRatio do in Chart.js?

When it is `true` (the default), Chart.js keeps the width and height ratio of the canvas. Set it to `false` when you want the chart to fill a container with its own height, such as a card with a height of 300 pixels. In that case the container controls the height.

```js
new Chart(ctx, {
  type: "bar",
  data,
  options: {
    responsive: true,
    maintainAspectRatio: false,
  },
});
```

## 44: How do you update a Chart.js chart after the data changes?

Change the data and call `chart.update()`:

```js
chart.data.labels.push("Apr");
chart.data.datasets[0].data.push(210);
chart.update();
```

Chart.js does not notice changes to plain arrays on its own, so you must call `update()` after you change them.

## 45: How do you destroy a Chart.js chart?

Call `chart.destroy()` when you no longer need the chart. This removes its event listeners and frees the canvas. Always destroy a chart before you create another one on the same canvas, or Chart.js will show an error.

## 46: How do you get an existing Chart.js instance from a canvas?

Use the static method `Chart.getChart(canvas)`. It returns the chart attached to the canvas, or `undefined` if there is none. It is useful when you need to destroy an old chart before creating a new one.

## 47: How do you show a legend and a title in Chart.js?

Use the `plugins` section of the options:

```js
options: {
  plugins: {
    legend: { position: 'bottom' },
    title: { display: true, text: 'Monthly sales' },
  },
},
```

Legend and title are plugins that ship with Chart.js, so they are configured under `options.plugins`.

## 48: What are scales in Chart.js?

Scales are the axes. The default scales are `linear` for numbers, `category` for labels and `logarithmic` for values that cover many orders of magnitude. You configure them under `options.scales`, using the axis id, such as `x` or `y`:

```js
options: {
  scales: {
    y: { beginAtZero: true },
  },
},
```

## 49: How do you make a horizontal bar chart in Chart.js?

Set `indexAxis: 'y'` in the options for a bar chart. The bars then grow from left to right and the labels move to the vertical axis:

```js
new Chart(ctx, {
  type: "bar",
  data,
  options: { indexAxis: "y" },
});
```

## 50: What is react-chartjs-2?

react-chartjs-2 is the React wrapper for Chart.js. It gives you components such as `Line`, `Bar`, `Pie` and `Doughnut`. You pass the same `data` and `options` objects you would give to Chart.js, and the wrapper creates the chart when the component mounts and destroys it when the component unmounts.

# Moderate Questions (51-100)

## 51: How do you build a custom tooltip in Recharts?

Pass a component to the `content` prop of `Tooltip`. Recharts calls it with the state of the tooltip, including `active` (whether the pointer is over the chart), `payload` (the series values under the pointer) and `label` (the current category):

```jsx
function SalesTooltip({ active, payload, label }) {
  if (!active || !payload || payload.length === 0) return null;

  return (
    <div className="tooltip">
      <strong>{label}</strong>
      <p>{payload[0].value} units</p>
    </div>
  );
}

<Tooltip content={<SalesTooltip />} />;
```

Keep the component small, because it renders on every mouse move.

## 52: How do you draw a line for the average value in Recharts?

Compute the average from your data in React, then pass it to a `ReferenceLine`. Doing the math outside the chart keeps the chart code simple and makes the value easy to test:

```jsx
const average = data.reduce((sum, row) => sum + row.sales, 0) / data.length;

<ReferenceLine y={average} stroke="#64748b" strokeDasharray="4 4" />;
```

## 53: How do you show a chart with two Y axes in Recharts?

Add a second `YAxis` with its own `yAxisId`, then point each series at the axis it belongs to with the same `yAxisId`. Use `orientation="right"` on the second axis to put it on the right side:

```jsx
<LineChart data={data} width={600} height={300}>
  <XAxis dataKey="month" />
  <YAxis yAxisId="left" />
  <YAxis yAxisId="right" orientation="right" />
  <Line yAxisId="left" dataKey="revenue" stroke="#2563eb" />
  <Line yAxisId="right" dataKey="orders" stroke="#16a34a" />
</LineChart>
```

## 54: How do you handle missing or null values in Recharts?

A `null` value makes a gap in a line or an empty bar. Use `connectNulls` to bridge a gap in a line. If you want missing values to show as zero, convert them before you pass the data to the chart, so the choice is explicit in your code.

## 55: What is the difference between using width and height props and ResponsiveContainer in Recharts?

The `width` and `height` props on a chart fix its size in pixels, so it does not change when the page resizes. `ResponsiveContainer` measures the parent and resizes the chart, which is better for layouts that change size. Use fixed props for a small chart in a known location, and `ResponsiveContainer` for dashboards and mobile layouts.

## 56: How do you make a Recharts chart read well on mobile?

Reduce the number of ticks with `interval` or `minTickGap`, rotate or shorten the labels with `tickFormatter`, and make the chart shorter on small screens. Use `ResponsiveContainer` so the width matches the screen. Test the chart on a narrow viewport, because the default labels often overlap there.

## 57: How do you pass your own data shape to a Recharts series?

Each series reads a field by its `dataKey`, so you can rename fields in your data to match what the chart needs. Map your API response into an array of objects before the chart uses it:

```js
const chartData = apiRows.map((row) => ({
  month: row.period,
  sales: row.total_amount,
}));
```

Keeping this mapping in one place means the chart components do not need to know your API shape.

## 58: How do you show a value in the middle of a donut chart?

Put an absolutely positioned element over the chart, in a wrapper with `position: relative`. Recharts does not have a built-in center label, so the wrapper is the usual approach:

```jsx
<div style={{ position: "relative", width: 300, height: 300 }}>
  <PieChart width={300} height={300}>
    <Pie data={data} dataKey="value" innerRadius={70} outerRadius={110} />
  </PieChart>
  <div
    style={{
      position: "absolute",
      top: "50%",
      left: "50%",
      transform: "translate(-50%, -50%)",
    }}
  >
    1,240
  </div>
</div>
```

## 59: How do you add a label to each bar in Recharts?

Use a `LabelList` inside the `Bar`. Set `dataKey` to show the values and `position` to choose where they sit:

```jsx
import { Bar, LabelList } from "recharts";

<Bar dataKey="sales" fill="#2563eb">
  <LabelList dataKey="sales" position="top" />
</Bar>;
```

## 60: How do you change the colour of individual bars based on the value?

Render a `Cell` for each data item inside the `Bar`, and choose its `fill` from the value. This is the same pattern as colouring pie slices:

```jsx
<Bar dataKey="sales">
  {data.map((row) => (
    <Cell key={row.month} fill={row.sales < 100 ? "#dc2626" : "#2563eb"} />
  ))}
</Bar>
```

## 61: How do you show a Recharts chart from data that loads asynchronously?

Render the chart only after the data is ready, or render it with an empty array and a loading message on top. Recharts draws whatever data it gets, so an empty array gives an empty chart with axes. Do not pass `undefined` as `data`, because that can break the axis calculations.

## 62: How do you use a Recharts chart with TypeScript?

Recharts 3 added generic types for the `data` and `dataKey` props, so TypeScript can check that a `dataKey` is a field of your data type. Define a type for each row and pass it to the chart, then the editor reports a typo in a field name. Check the current type definitions in your installed version, because the generic parameters are newer than the Recharts 2 typings.

## 63: How do you create a Chart.js chart in React with react-chartjs-2?

Register the parts you need once, then render the wrapper component with `data` and `options`:

```jsx
import {
  Chart as ChartJS,
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  Tooltip,
  Legend,
} from "chart.js";
import { Line } from "react-chartjs-2";

ChartJS.register(
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  Tooltip,
  Legend,
);

const data = {
  labels: ["Jan", "Feb", "Mar"],
  datasets: [{ label: "Sales", data: [120, 180, 90], borderColor: "#2563eb" }],
};

export function SalesLine() {
  return <Line data={data} options={{ responsive: true }} />;
}
```

## 64: Why must you call ChartJS.register in react-chartjs-2?

Chart.js is tree shaken, so it does not include any chart type or scale by default. react-chartjs-2 does not register them for you, so the chart will throw an error if the controller or element is missing. Register the parts once at module level, not inside the component, so they are not registered again on each render.

## 65: How do you get the Chart.js instance from a react-chartjs-2 component?

Pass a `ref` to the component. In react-chartjs-2 version 5 the ref gives you the underlying Chart.js instance, so you can call methods such as `update()` or read `data` from it:

```jsx
import { useRef } from "react";
import { Line } from "react-chartjs-2";

export function Chart({ data }) {
  const chartRef = useRef(null);

  function refreshChart() {
    chartRef.current?.update();
  }

  return <Line ref={chartRef} data={data} />;
}
```

Use the ref for imperative actions, not to change data that you already pass as props.

## 66: How do you update the data of a react-chartjs-2 chart?

Pass a new `data` object when the data changes. The wrapper compares the new prop with the old one and updates the chart. If you change the same object in place, the wrapper may not see the change, so create a new object (for example with spread syntax) or use the `redraw` prop when you must force a redraw.

```jsx
setChartData((prev) => ({
  ...prev,
  datasets: [{ ...prev.datasets[0], data: newValues }],
}));
```

## 67: Why does my react-chartjs-2 chart keep resizing or grow each time it renders?

This usually happens when the parent element has no fixed height and the chart is responsive with `maintainAspectRatio` set to `true`. Each resize makes the parent a little taller, which makes the chart taller, and so on. Give the parent a fixed height and set `maintainAspectRatio: false`.

## 68: What does the options.plugins.tooltip section control in Chart.js?

It controls the tooltip. You can turn it on or off with `enabled`, change how the tooltip is shown with `mode` and `intersect` in `options.interaction`, and format the text with `callbacks`. The `callbacks.label` function receives a context object and returns the text for one row:

```js
options: {
  plugins: {
    tooltip: {
      callbacks: {
        label: (context) => `${context.dataset.label}: ${context.parsed.y}`,
      },
    },
  },
},
```

## 69: What is the interaction option in Chart.js?

`interaction` decides which elements respond to the pointer. `mode: 'index'` shows the tooltip for all datasets at the same x position, and `mode: 'nearest'` picks the closest element. `intersect: false` lets the tooltip show when the pointer is near an element, not only when it is exactly on top of one.

## 70: How do you format axis ticks in Chart.js?

Use a `callback` in the `ticks` section of the scale. The callback receives the value and returns a string:

```js
options: {
  scales: {
    y: {
      ticks: {
        callback: (value) => `$${value}`,
      },
    },
  },
},
```

## 71: How do you change the colours of a Chart.js dataset?

Set `backgroundColor` for bars, pie slices and areas, and `borderColor` for lines and the outline of bars. Each dataset has its own colours. You can pass an array of colours to colour each bar or slice separately:

```js
datasets: [
  {
    label: 'Sales',
    data: [120, 180, 90],
    backgroundColor: ['#2563eb', '#16a34a', '#f59e0b'],
  },
],
```

## 72: How do you fill the area under a line in Chart.js?

Set `fill` on the dataset. `fill: true` fills to the x axis, and `fill: 'origin'` fills to the value zero. The Filler plugin does this work, and Chart.js registers it with `chart.js/auto`. If you import parts individually, register `Filler` yourself.

## 73: How do you show a Chart.js chart with a time x axis?

Use `type: 'time'` on the x scale. Chart.js needs a date adapter for time scales, such as `chartjs-adapter-date-fns`, and you must install and import it, or the chart throws an error. Pass dates as values the adapter can read, such as ISO strings or `Date` objects.

```js
import 'chartjs-adapter-date-fns';

options: {
  scales: {
    x: { type: 'time', time: { unit: 'day' } },
  },
},
```

## 74: How do you turn off animation in Chart.js?

Set `animation: false` in the options. This removes the animation for every element. You can also set `animation.duration` to a smaller value to keep the animation but make it shorter. Turning animation off helps when you update the chart many times per second.

## 75: How do you handle a click on a Chart.js element?

Use the `onClick` option, which receives the event and the active elements. Call `chart.getElementsAtEventForMode` to find the elements under the pointer in a particular interaction mode:

```js
options: {
  onClick: (event, elements, chart) => {
    if (elements.length === 0) return;
    const { datasetIndex, index } = elements[0];
    console.log(chart.data.labels[index], chart.data.datasets[datasetIndex].label);
  },
},
```

## 76: How do you add a custom plugin to Chart.js?

A plugin is an object with an `id` and hook methods such as `beforeDraw`, `afterDraw` or `afterDatasetsDraw`. You can pass it inline in the `plugins` array of the chart config. This example draws a text label in the centre of a doughnut chart:

```js
const centerText = {
  id: "centerText",
  afterDraw(chart) {
    const { ctx, chartArea } = chart;
    ctx.save();
    ctx.font = "600 20px sans-serif";
    ctx.textAlign = "center";
    ctx.textBaseline = "middle";
    ctx.fillText(
      "1,240",
      (chartArea.left + chartArea.right) / 2,
      (chartArea.top + chartArea.bottom) / 2,
    );
    ctx.restore();
  },
};

new Chart(ctx, { type: "doughnut", data, plugins: [centerText] });
```

The `ctx` object is the canvas 2D context, so `save` and `restore` keep the styles from leaking into other drawing.

## 77: How do you register a plugin globally in Chart.js?

Call `Chart.register(plugin)` once. Every chart then runs the plugin, unless a chart excludes it. Global plugins suit a watermark or a shared style. For a plugin that only one chart needs, pass it in that chart's `plugins` array instead.

## 78: What is the difference between options.plugins and the plugins array in Chart.js?

`options.plugins` configures the built in plugins, such as `legend`, `title` and `tooltip`, and any plugin registered with an `id`. The top level `plugins` array adds plugin objects to one chart instance. Options for a plugin go under `options.plugins.<id>`, which is how a custom plugin reads its settings.

## 79: How does Chart.js handle large data sets?

Chart.js draws each point on the canvas, so the cost grows with the number of points. Some options help. Set `parsing: false` and provide data as `{ x, y }` objects with `normalized: true` so Chart.js does less work. The Decimation plugin reduces the number of points drawn when the data is dense. Turn off animation for very large charts.

## 80: What is the Decimation plugin in Chart.js?

The Decimation plugin reduces the number of points drawn on a line when there are far more points than pixels. It is off by default, and you turn it on with `plugins.decimation`:

```js
options: {
  parsing: false,
  normalized: true,
  plugins: {
    decimation: { enabled: true, algorithm: 'min-max' },
  },
},
```

Use it for time series with many points. The `algorithm` option accepts values such as `min-max` and `lttb`, and it is meant for line style datasets that use a linear or time x scale.

## 81: Why does my Chart.js chart look blurry on high density screens?

Chart.js sizes the canvas to its container, and on high DPI screens the canvas must be scaled by the device pixel ratio. Chart.js does this by default when `devicePixelRatio` is not overridden. If the blur still happens, check that a CSS rule does not set a canvas width that differs from the one Chart.js uses, and that the container is not scaled with a CSS transform.

## 82: How do you export a Chart.js chart as an image?

Call `chart.toBase64Image()` to get a PNG data URL. You can use it as the `src` of an image, or download it with a link. Pass a type such as `image/jpeg` to change the format, and you can set a background colour with a custom plugin if the chart has a transparent background.

```js
const link = document.createElement("a");
link.href = chart.toBase64Image("image/png", 1);
link.download = "sales.png";
link.click();
```

## 83: How do you show or hide a dataset in Chart.js at runtime?

Use `chart.setDatasetVisibility(index, false)` and then `chart.update()`. The legend click does the same thing by default. You can also check visibility with `chart.isDatasetVisible(index)`. These calls change what is drawn without removing the data from the chart.

## 84: How do you animate only one part of a Chart.js update?

Pass a mode to `chart.update()`. The `'none'` mode skips animation for the update, and `'resize'` and `'active'` modes are used by the library for resizing and hover. Use `chart.update('none')` when you change data often, so the chart updates right away:

```js
chart.data.datasets[0].data = newValues;
chart.update("none");
```

## 85: How do you use scriptable options in Chart.js?

Some options accept a function that Chart.js calls for each element. The function gets a context object with `dataIndex`, `dataset` and `raw` (the value), so you can change the colour of each bar based on its value:

```js
datasets: [
  {
    label: 'Sales',
    data: [120, 80, 200],
    backgroundColor: (context) => (context.raw < 100 ? '#dc2626' : '#2563eb'),
  },
],
```

## 86: How do you set global defaults for all Chart.js charts?

Change `Chart.defaults` before you create the charts. For example, `Chart.defaults.font.family` sets the font for every chart, and `Chart.defaults.color` sets the default text colour. Put these lines in one setup file so all charts in the app match.

## 87: How do you make a Chart.js chart accessible?

A canvas has no content for screen readers, so add an `aria-label` or `role="img"` to the canvas and put a text summary or a data table next to it. react-chartjs-2 accepts a `fallbackContent` prop, which renders inside the canvas element and is read by browsers that do not support canvas. Keep the chart colours readable with enough contrast.

## 88: What is the difference between a bubble chart and a scatter chart in Chart.js?

A scatter chart plots points with x and y values. A bubble chart does the same and adds a third value, the radius, for each point. Each point in a bubble dataset is an object such as `{ x, y, r }`. Use a bubble chart when a third measure, such as population, must show as size.

## 89: How do you use Chart.js with a Next.js app?

Chart.js needs the browser, because it uses the canvas and the DOM. In the App Router, put the chart in a component file marked with `'use client'` so it runs on the client. In the Pages Router, you can load the chart component with `dynamic(() => import('./SalesChart'), { ssr: false })` from `next/dynamic` so the server never renders it.

## 90: How do you use Recharts with server side rendering?

Recharts renders SVG, so it can run on the server, but `ResponsiveContainer` measures the DOM and has no size during the server render. On the server it renders nothing or a placeholder. For a chart that must appear in the first HTML, give the chart fixed `width` and `height` props instead of `ResponsiveContainer`.

## 91: How do you test a Recharts or Chart.js chart in a unit test?

Test the data you pass to the chart and the options your code builds, because those are plain objects. For the rendered output, check the Recharts SVG for elements such as text nodes, or mock `ResponsiveContainer`. Canvas output is hard to check in jsdom, so mock `Chart` or react-chartjs-2 and assert the props it receives.

## 92: Why does ResponsiveContainer show a warning about width or height being zero in tests?

jsdom does not do layout, so every element has a width and height of zero. `ResponsiveContainer` then warns that it cannot draw the chart. Give the chart fixed `width` and `height` props in tests, or mock the container to render its child at a fixed size.

## 93: How do you add a second data series to a Chart.js line chart?

Add another object to the `datasets` array. Each dataset has its own `data` array with the same length as `labels`, which the chart uses for the x axis:

```js
data: {
  labels: ['Jan', 'Feb', 'Mar'],
  datasets: [
    { label: 'Revenue', data: [120, 180, 90], borderColor: '#2563eb' },
    { label: 'Costs', data: [80, 100, 70], borderColor: '#dc2626' },
  ],
},
```

## 94: How do you put two Chart.js datasets on different y axes?

Create a second scale in `options.scales` with its own id, then set `yAxisID` on the dataset that should use it. Use `position: 'right'` for the second scale and `grid: { drawOnChartArea: false }` to stop its grid lines from covering the chart:

```js
options: {
  scales: {
    y: { position: 'left' },
    y1: { position: 'right', grid: { drawOnChartArea: false } },
  },
},
datasets: [
  { label: 'Revenue', data: revenue, yAxisID: 'y' },
  { label: 'Orders', data: orders, yAxisID: 'y1' },
],
```

## 95: How do you make a stacked bar chart in Chart.js?

Set `stacked: true` on the x and y scales, or set `stacked` on the scale you want to stack. Datasets with the same `stack` value stack together, which matches the stacking idea in Recharts:

```js
options: {
  scales: {
    x: { stacked: true },
    y: { stacked: true },
  },
},
```

## 96: How do you draw a mixed chart with bars and a line in Chart.js?

Set the `type` on each dataset, while the chart keeps its main type. Chart.js then draws each dataset with its own controller. You need to register the controllers for both types, which `chart.js/auto` does for you:

```js
new Chart(ctx, {
  type: "bar",
  data: {
    labels: ["Jan", "Feb", "Mar"],
    datasets: [
      { type: "bar", label: "Sales", data: [120, 180, 90] },
      { type: "line", label: "Target", data: [100, 150, 120] },
    ],
  },
});
```

## 97: What is the Chart.js parsing option for?

`parsing` tells Chart.js whether it should read each data value to find the x and y numbers. Setting `parsing: false` skips that step, so you must give the data in the form the scales expect, such as `{ x, y }` objects with numbers. It makes large charts faster and moves the work to your code.

## 98: How do you use react-chartjs-2 with a custom legend?

Turn off the built in legend with `plugins: { legend: { display: false } }` and render your own list in React. Use the chart instance from the ref to toggle datasets, such as `chart.setDatasetVisibility(index, !visible)`, and then call `chart.update()`. Keeping the legend in React lets you style it with your design system.

## 99: What is the Chart.js tooltip external option for?

The `external` option in `tooltip` replaces the default tooltip drawing with your own function. Chart.js calls it with the tooltip model, so you can render the tooltip in React state or as a DOM element. Use it when the tooltip must sit outside the canvas or match the app's style.

## 100: How do you compare a Recharts chart and a Chart.js chart in one project?

Use Recharts when the chart is part of a React component tree and you want to compose it with other components, custom shapes and SVG styling. Use Chart.js when you need canvas performance on many points, a wide range of chart types or plugins. Many teams use one library for most charts and keep the other for a special case, so the team learns only one API for common work.

# Advanced Questions (101-150)

## 101: How does Recharts decide what to draw for a series?

Each series component reads the chart's data and axis scales from a shared chart context, then computes the SVG coordinates for every data point. The chart first measures the axes and margins, builds the scales (for example a linear scale for numbers), and then each series maps values to pixels. Changing the data re-runs this pipeline, and React updates only the SVG nodes that changed.

## 102: Why can a large Recharts chart become slow?

Every data point becomes an SVG element with its own attributes, and the chart recalculates the layout on each render. With tens of thousands of points, the browser has to handle a very large DOM and repaint it on hover. Reduce the points before you pass them in, turn off animation with `isAnimationActive={false}`, and avoid re-rendering the chart on every mouse move by keeping hover state outside the chart when possible.

## 103: How do you stop a Recharts tooltip from re-rendering the whole chart on each mouse move?

The tooltip is rendered by Recharts, and the hover state changes with the pointer. Keep expensive parts of the page out of the chart's render path, and memoize the data and the custom components with `useMemo` and `memo`. Keep the custom `content` component small, because Recharts renders it on every hover change.

## 104: How do you memoize Recharts data?

Build the array with `useMemo`, so the reference stays the same when nothing changed. A new array on each render makes the chart treat the data as changed and redraw the series:

```jsx
const chartData = useMemo(
  () => rows.map((row) => ({ month: row.period, sales: row.total })),
  [rows],
);
```

## 105: What is a custom shape in Recharts and how do you add one?

A custom shape is a React component that draws the visual part of a series, such as a bar or a dot. Most series accept a `shape` prop that receives the position and size of each element and returns SVG. Use it when you need a rounded bar, a custom marker or an icon for each point.

```jsx
function RoundedBar(props) {
  const { x, y, width, height, fill } = props;
  return <rect x={x} y={y} width={width} height={height} rx={4} fill={fill} />;
}

<Bar dataKey="sales" shape={<RoundedBar />} />;
```

## 106: What is the Customized component in Recharts and what changed in Recharts 3?

`Customized` lets you render any React element inside the chart so it can read the chart's internal state, such as the scales. In Recharts 2, its component received the internal state of the categorical chart. Recharts 3 rewrote the state management, and access to the old internal state object through `Customized` and some event handlers was removed. The library added hooks for this purpose, so check the Recharts 3 migration guide before you port code that depended on the old state.

## 107: How do you migrate a Recharts 2 project to Recharts 3?

Read the official 3.0 migration guide first, because the change touches internal state, event handlers and some props. Upgrade the package, run the type checker and the tests, then fix each chart that uses `Customized`, custom event handlers or internal state. Test one chart at a time, and check the charts in the browser, because a chart can render without errors and still have a wrong tooltip or event.

## 108: Why is a Recharts 3.0.1 install an issue for some teams?

Early Recharts 3 patch releases had bugs that stopped charts from rendering in some environments, such as Vite and some newer frameworks. Teams that installed 3.0.1 saw blank charts. The fix was in later patch versions, so pin a version that you have tested and check the release notes before you upgrade.

## 109: How do you build a chart that updates with live data in Recharts?

Keep the array of points in state, append each new point, and cap the length so the array does not grow forever. Recharts redraws the series when the array changes. Turn off animation for the series, or the chart will keep animating each new point:

```jsx
setPoints((prev) => [...prev.slice(-99), { time: Date.now(), value }]);
```

## 110: How do you make a Recharts chart accessible?

Recharts renders SVG, so the chart elements are in the DOM and can be read by assistive technology. Wrap the chart in an element with `role="img"` and an `aria-label` that summarises the data, and provide a data table next to the chart for screen reader users. Use colours with enough contrast, and do not rely on colour alone, for example by adding a pattern or a label to each series.

## 111: How does Chart.js draw and redraw a chart internally?

Chart.js keeps a model of each dataset, element and scale. When you update the chart, it parses the data into the model, computes the layout and runs an animation loop that draws the canvas on each frame until the animation ends. Each controller decides how a dataset becomes elements, such as lines or bars. Understanding this helps when a change does not appear, because the chart may still be animating.

## 112: What do controllers, elements and scales mean in Chart.js?

A controller (for example `LineController` or `BarController`) turns a dataset into visual elements. An element (for example `LineElement`, `PointElement` or `BarElement`) draws one visual part of the chart. A scale (for example `LinearScale` or `CategoryScale`) maps data values to pixel positions. Chart.js registers these parts through `Chart.register`, which is why the tree shaken build needs them.

## 113: How do you write a Chart.js plugin that draws a threshold line?

Use `afterDatasetsDraw`, read the y scale, and draw a line at the value you want. Read the threshold from the plugin options so each chart can set its own value:

```js
const thresholdLine = {
  id: "thresholdLine",
  afterDatasetsDraw(chart, args, options) {
    const { ctx, chartArea, scales } = chart;
    const y = scales.y.getPixelForValue(options.value);
    ctx.save();
    ctx.beginPath();
    ctx.moveTo(chartArea.left, y);
    ctx.lineTo(chartArea.right, y);
    ctx.strokeStyle = options.color ?? "#dc2626";
    ctx.setLineDash([6, 6]);
    ctx.stroke();
    ctx.restore();
  },
};

// options: { plugins: { thresholdLine: { value: 150 } } }
```

## 114: Why does Chart.js need the plugin id to match the options key?

Chart.js passes each plugin the options from `options.plugins[id]`. If the `id` does not match the key, the plugin gets `undefined` options, and the threshold or colour falls back to a default or is missing. Keep the `id` and the key the same, and read the options argument in the hook.

## 115: How do you control the order in which Chart.js plugins run?

For each hook, Chart.js calls the plugins in a fixed order, so a plugin does not run before or after another one on its own. Drawing order matters when two plugins paint in the same hook, because the one that runs later paints over the other. Use different hooks, such as `beforeDatasetsDraw` and `afterDatasetsDraw`, to put one plugin under the data and another over it.

## 116: How does the Chart.js tooltip find the elements under the pointer?

On a mouse event, Chart.js calls `getElementsAtEventForMode` with the current `interaction` mode. Each element has a method that tests whether a point falls inside it, and the mode decides which datasets and indices are included. The `intersect` setting makes the test strict or loose. This runs on each mouse move, so large charts can feel slow when the mode is `nearest` with `intersect` set to `true`.

## 117: How do you update one data point in a large Chart.js chart without redrawing everything?

Change the single value in the data array, then call `chart.update('none')` or `chart.update('active')` depending on the effect you want. Chart.js still recalculates the scales if the range changed, so keep the axis range fixed with `min` and `max` when you update points often. Avoid replacing the whole data object for each point.

## 118: What is the performance cost of many Chart.js charts on one page?

Each chart keeps its own canvas, listeners, animation state and internal model, and each canvas uses memory in proportion to its size. Destroy charts you do not show, such as charts in closed tabs, and use one chart with several datasets when the data can share an axis.

## 119: How do you clean up Chart.js in a React effect?

Create the chart in a `useEffect`, and return a cleanup function that calls `chart.destroy()`. This stops listeners and frees the canvas when the component unmounts or the effect runs again. react-chartjs-2 does this for you, so you only need it when you use Chart.js directly in React:

```jsx
useEffect(() => {
  const chart = new Chart(canvasRef.current, config);
  return () => chart.destroy();
}, [config]);
```

## 120: Why does react-chartjs-2 create the chart in a useEffect and not during render?

The chart draws on a real canvas and attaches listeners to the DOM, so it must run after the canvas is in the document. React calls the render function before the DOM is updated, and it can call it more than once in Strict Mode. Creating the chart in an effect with a cleanup keeps the chart in step with the DOM and gives a clean destroy.

## 121: How does react-chartjs-2 know when to update the chart?

The wrapper compares the props on each render, mainly `data` and `options`, and calls `chart.update()` when they change. Because it compares references, a new object with the same values still triggers an update, and a mutated object with the same reference may not. For a fully controlled update, pass a new `data` object each time.

## 122: How do you handle React 18 Strict Mode with Chart.js?

Strict Mode runs effects twice in development, so a chart can be created, destroyed and created again on the same canvas. Chart.js throws an error if you create a second chart on a canvas that still has one. Destroy the chart in the cleanup function, or use `Chart.getChart(canvas)` to find and destroy the old instance before you create a new one.

## 123: How do you show a streaming chart with Chart.js?

Use the chart's data array as a queue. Add new points at the end, remove points from the start, and call `chart.update('none')` so each change draws without animation. For a real time x axis, use a time scale with an adapter, and set `min` and `max` so the visible window moves with the data. Turn off animation for the stream.

## 124: What is the Chart.js animation option per dataset and how does it differ from the global option?

The global `options.animation` applies to the whole chart. Chart.js also accepts animation settings per dataset and per property (for example through the `animations` option), so one series or one property can move differently from the rest. Use the global option for simple charts, and the per dataset setup for a chart where one series needs a different effect.

## 125: How do you measure the rendering time of a Chart.js chart?

Use `performance.now()` around the code that creates or updates the chart. Chart.js animates by default, so the time to first paint is different from the time to create the chart. Turn off animation and measure again to separate the layout work from the animation. Use the browser performance panel to see the paint and layout cost.

## 126: How do you build a reusable chart component on top of react-chartjs-2?

Make a component that takes a small, typed set of props (such as labels, series and a unit) and builds the `data` and `options` objects inside it with `useMemo`. Keep the Chart.js registration in one module, and keep all theme values in one place. Consumers then pass plain data and never touch Chart.js config directly:

```jsx
export function TimeSeriesChart({ labels, series, unit }) {
  const data = useMemo(
    () => ({
      labels,
      datasets: series.map((s) => ({
        label: s.name,
        data: s.values,
        borderColor: s.color,
      })),
    }),
    [labels, series],
  );

  const options = useMemo(
    () => ({
      responsive: true,
      maintainAspectRatio: false,
      plugins: {
        tooltip: { callbacks: { label: (c) => `${c.parsed.y} ${unit}` } },
      },
    }),
    [unit],
  );

  return <Line data={data} options={options} />;
}
```

## 127: Why should you memoize Chart.js options in react-chartjs-2?

Each render creates new objects, and react-chartjs-2 compares props by reference, so it may treat the options as changed and call `update()` on every render. The chart then animates again, and the cost grows with the number of charts on the page. Memoize `data` and `options` with `useMemo` when they depend on props or state.

## 128: How do you handle a chart in a table with hundreds of rows?

Do not create a chart per row unless it is required. Use a sparkline style chart with `display: false` on the axes and legend, turn off animation, and use `IntersectionObserver` to create the chart only when the row is visible. Destroy the chart when the row scrolls out of view, or the canvas count will grow.

## 129: How do you draw a chart on a server and send it to the client?

Chart.js needs a canvas and the DOM, so one option is to render it on the server with the `canvas` package in Node.js and send a PNG. Use `chart.js` with a node canvas implementation and create the chart with `responsive: false` and a fixed size. This is useful for emails and reports, where the client cannot run JavaScript.

## 130: How does Chart.js handle device pixel ratio and crisp lines?

Chart.js multiplies the canvas size by the device pixel ratio and scales the drawing context, so lines look sharp on high DPI screens. The `devicePixelRatio` option lets you override this value, for example to save an image at a higher resolution. Changing the ratio changes the canvas memory use, so set it with care for large charts.

## 131: How do you add a zoom and pan feature to a Chart.js chart?

Chart.js core does not include zoom or pan. Use the `chartjs-plugin-zoom` plugin, register it, and set `options.plugins.zoom` with `zoom.wheel` and `pan` settings. Its `resetZoom` method returns the chart to its original range. Keep a copy of the original min and max if you also need to restore them yourself.

## 132: How do you draw a gradient fill in Chart.js?

Use a function for `backgroundColor` that gets the context, and return a `CanvasGradient` from the chart area. The chart area is not known until the chart has laid out, so check that it exists first:

```js
backgroundColor: (context) => {
  const { chart } = context;
  const { ctx, chartArea } = chart;
  if (!chartArea) return null;
  const gradient = ctx.createLinearGradient(0, chartArea.top, 0, chartArea.bottom);
  gradient.addColorStop(0, 'rgba(37, 99, 235, 0.5)');
  gradient.addColorStop(1, 'rgba(37, 99, 235, 0)');
  return gradient;
},
```

## 133: How do you keep a Chart.js chart in sync with a data store like Redux or Zustand?

Select only the values the chart needs, shape them into the `data` object with `useMemo`, and pass that object to the chart. Avoid storing the Chart.js instance in the store, because it is a mutable object with DOM references. Keep chart config in props so the chart is a pure function of the store data.

## 134: What is the risk of mutating the chart data inside the Chart.js instance from React state?

Chart.js keeps its own internal model for each dataset, and it can attach its own properties to the objects you pass in. If the same object lives in React state, the next render can see values Chart.js added, and the chart and the state drift apart. Copy the data before you pass it to the chart, or treat it as read only.

## 135: How do you handle very wide ranges of values in Chart.js?

Use a logarithmic scale with `type: 'logarithmic'` on the value axis. It spreads small and large values more evenly. Logarithmic scales cannot show zero or negative values, so filter those out or use another scale. Explain the scale in the axis title, or readers will misread the gaps.

## 136: How do you handle a Recharts chart with a very wide date range?

Aggregate the data before you pass it to the chart. Group by day, week or month on the server or in a worker, and show a `Brush` to let the user zoom into a smaller window. A chart with more points than pixels adds rendering cost without adding information.

## 137: How do you show the difference between two series in Recharts?

Compute the difference per row in your data, then draw it as an `Area` or a `Bar`. Put the computed values in the data so the tooltip shows them too. Drawing the gap between two lines needs a stacked or baseline setup, so the difference is easier to read as its own series.

## 138: How do you make a Recharts chart respond to a chart-wide click on empty space?

Give the chart container an `onClick` handler, which gets the native mouse event. Recharts also has its own event callbacks on the chart. Check the Recharts 3 API for the event payload, because the shape changed in the 3.0 release. Use the native event on the wrapper for clicks outside series elements.

## 139: How do you build a waterfall chart with Recharts?

Compute an invisible base series and a visible delta series for each row, then stack them with the same `stackId`. The base has no fill, and the visible bar starts at the running total. Colour negative deltas differently with `Cell` components. Keep the base computation in a helper, and test it with plain data.

## 140: How do you show a funnel or a Sankey diagram with Recharts?

Recharts includes `FunnelChart` and `Sankey` components for these shapes. Pass the data in the shape each component expects, for example a list of stages with a value for funnels, and nodes and links for Sankey. Check the prop names in the current docs, because the data shape is specific to each component.

## 141: How do you choose between Recharts and Chart.js in a design system?

Look at where the charts live. If charts are React components that need theming, custom shapes and interaction with other React components, Recharts fits well because the styles come from the same CSS and props. If the charts must be fast on large data, use many chart types or share code with non-React pages, Chart.js fits better. Write a wrapper component either way, so the design system can change the library later.

## 142: How would you debug a chart that renders blank in production but works locally?

Check that the parent has a height, because `ResponsiveContainer` and `maintainAspectRatio` depend on it. Check the console for a Chart.js error about a missing controller, element or scale, which means a `Chart.register` call was skipped in that build. Compare the data that production receives with the local data, including `null` values and date formats. Check the console for errors and the network tab for a failed data request.

## 143: How do you test that the Chart.js options are correct without a canvas?

Build the config with a function that takes the data and returns the `data` and `options` objects, then test that function with plain assertions. Keep the chart component thin. For a component test, mock `react-chartjs-2` so it renders a div and records the props, then check the props the component passed.

## 144: What does the Recharts vs Chart.js choice mean for accessibility?

Recharts charts are SVG, which the browser exposes as DOM nodes, so you can add ARIA labels to the elements and to the container. Chart.js draws on a canvas, which has no accessible children, so you must add text alternatives, such as a visually hidden data table or the `fallbackContent` of react-chartjs-2. Both need a text summary to meet accessibility goals.

## 145: How do Recharts and Chart.js differ in their API style?

Recharts is declarative: you compose the chart from components and props, and React decides what changes. Chart.js is configuration driven: you describe the chart as one object, and the library owns the drawing. In React, react-chartjs-2 keeps the configuration style, so the team has to think in objects rather than in a component tree.

## 146: How do Recharts and Chart.js differ in how they handle custom visuals?

In Recharts you write a React component for a custom shape or label, and it has full access to React state and props. In Chart.js you write a plugin with drawing hooks that paint on the canvas, or a scriptable option that returns a value. Recharts custom visuals are easier for React developers to read, and Chart.js plugins are better when you need low level control of the canvas.

## 147: How do Recharts and Chart.js differ in bundle size and tree shaking?

Chart.js is built for tree shaking, so you include only the controllers, elements and scales you register, and the `chart.js/auto` entry includes all of them. Recharts is a React library with its own components and internal modules, so the size depends on the components you import. Measure the real output with your bundler's analysis tool, because the numbers change with each release.

## 148: How do Recharts and Chart.js differ in chart types?

Chart.js has a core set of common types (line, bar, pie, doughnut, polar area, radar, scatter and bubble), and plugins add more. Recharts has a wide set of React chart types, including composed charts, treemaps, sankey diagrams and funnels, along with custom shapes. For a typical dashboard both cover the common types, but the advanced types differ, so check the list in each library before choosing.

## 149: When would you pick Chart.js for a dashboard and Recharts for a product page?

A dashboard often shows many charts with many points, needs time series with zoom and streaming, and benefits from the canvas performance of Chart.js. A product page often shows a few charts that must match the page design, respond to clicks on React elements and render on the server. Choosing per use case is fine, but keep a shared wrapper or design tokens so both libraries look alike.

## 150: What questions should you ask before you choose a charting library for a project?

Ask how many points each chart shows and how often the data updates, whether the charts must be in React components, whether you need server rendering or screenshots, how accessible the charts must be, which chart types you need, and how much bundle size the team can accept. Answers to those questions usually point to one library. Then test the choice with real data before you commit to it.
