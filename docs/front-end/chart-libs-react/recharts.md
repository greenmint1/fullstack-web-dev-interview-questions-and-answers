# Recharts Interview Questions and Answers

_Last updated: December 29, 2026_

150 Recharts interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target Recharts 3 (the 3.x line, checked against 3.11.3), a React charting library that renders plain SVG from React components. Code examples use React 19 function components with hooks, written in TypeScript (TSX).

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Recharts?](#1-what-is-recharts)
- [2: How do you install Recharts 3 in a React project?](#2-how-do-you-install-recharts-3-in-a-react-project)
- [3: How does Recharts draw a chart?](#3-how-does-recharts-draw-a-chart)
- [4: What is the simplest Recharts line chart?](#4-what-is-the-simplest-recharts-line-chart)
- [5: What does the dataKey prop do?](#5-what-does-the-datakey-prop-do)
- [6: What is ResponsiveContainer and why would you use it?](#6-what-is-responsivecontainer-and-why-would-you-use-it)
- [7: Why does my chart render nothing inside ResponsiveContainer?](#7-why-does-my-chart-render-nothing-inside-responsivecontainer)
- [8: What is the responsive prop on Recharts 3 chart components?](#8-what-is-the-responsive-prop-on-recharts-3-chart-components)
- [9: What is a BarChart in Recharts?](#9-what-is-a-barchart-in-recharts)
- [10: What is an AreaChart in Recharts?](#10-what-is-an-areachart-in-recharts)
- [11: What is a PieChart in Recharts?](#11-what-is-a-piechart-in-recharts)
- [12: How do you colour each slice of a Recharts pie chart?](#12-how-do-you-colour-each-slice-of-a-recharts-pie-chart)
- [13: What is a ScatterChart in Recharts?](#13-what-is-a-scatterchart-in-recharts)
- [14: What do CartesianGrid, XAxis and YAxis do?](#14-what-do-cartesiangrid-xaxis-and-yaxis-do)
- [15: How do you add a tooltip to a Recharts chart?](#15-how-do-you-add-a-tooltip-to-a-recharts-chart)
- [16: How do you add a legend to a Recharts chart?](#16-how-do-you-add-a-legend-to-a-recharts-chart)
- [17: What does the type prop on Line do?](#17-what-does-the-type-prop-on-line-do)
- [18: How do you show or hide the dots on a Line?](#18-how-do-you-show-or-hide-the-dots-on-a-line)
- [19: How do you stack bars in Recharts?](#19-how-do-you-stack-bars-in-recharts)
- [20: What is the difference between Line and Area in Recharts?](#20-what-is-the-difference-between-line-and-area-in-recharts)
- [21: What is ComposedChart in Recharts?](#21-what-is-composedchart-in-recharts)
- [22: What is RadarChart in Recharts?](#22-what-is-radarchart-in-recharts)
- [23: How do you animate a series in Recharts?](#23-how-do-you-animate-a-series-in-recharts)
- [24: What is the syncId prop used for?](#24-what-is-the-syncid-prop-used-for)
- [25: What is ReferenceLine in Recharts?](#25-what-is-referenceline-in-recharts)
- [26: How do you hide one series in Recharts?](#26-how-do-you-hide-one-series-in-recharts)
- [27: How do you format the numbers on an axis?](#27-how-do-you-format-the-numbers-on-an-axis)
- [28: What is the difference between a category axis and a number axis?](#28-what-is-the-difference-between-a-category-axis-and-a-number-axis)
- [29: How do you set a fixed range for a Y axis?](#29-how-do-you-set-a-fixed-range-for-a-y-axis)
- [30: How do you change the colour of a line?](#30-how-do-you-change-the-colour-of-a-line)
- [31: How do you handle a click on a bar?](#31-how-do-you-handle-a-click-on-a-bar)
- [32: What does the Legend component do?](#32-what-does-the-legend-component-do)
- [33: What is the Cell component used for?](#33-what-is-the-cell-component-used-for)
- [34: What does the margin prop do?](#34-what-does-the-margin-prop-do)
- [35: What does accessibilityLayer do?](#35-what-does-accessibilitylayer-do)
- [36: How do you describe a chart for screen readers?](#36-how-do-you-describe-a-chart-for-screen-readers)
- [37: How do you set the chart size as a percentage?](#37-how-do-you-set-the-chart-size-as-a-percentage)
- [38: What is ReferenceArea in Recharts?](#38-what-is-referencearea-in-recharts)
- [39: How do you show labels on the data points?](#39-how-do-you-show-labels-on-the-data-points)
- [40: How do you show a label on a Pie slice?](#40-how-do-you-show-a-label-on-a-pie-slice)
- [41: How do you format the tooltip value and heading?](#41-how-do-you-format-the-tooltip-value-and-heading)
- [42: How do you change the cursor shown in the tooltip?](#42-how-do-you-change-the-cursor-shown-in-the-tooltip)
- [43: How do you set the domain of a number axis?](#43-how-do-you-set-the-domain-of-a-number-axis)
- [44: What do ticks and ticks props control on an axis?](#44-what-do-ticks-and-ticks-props-control-on-an-axis)
- [45: How do you make a bar chart horizontal?](#45-how-do-you-make-a-bar-chart-horizontal)
- [46: How do you make a donut chart?](#46-how-do-you-make-a-donut-chart)
- [47: How do you change where a Pie starts and how far it goes?](#47-how-do-you-change-where-a-pie-starts-and-how-far-it-goes)
- [48: How do you style the axis labels?](#48-how-do-you-style-the-axis-labels)
- [49: What does the dot prop accept on a Line?](#49-what-does-the-dot-prop-accept-on-a-line)
- [50: What does the activeDot prop do?](#50-what-does-the-activedot-prop-do)

### Moderate Questions (51-100)

- [51: How do you build a custom tooltip with the content prop?](#51-how-do-you-build-a-custom-tooltip-with-the-content-prop)
- [52: Is a custom tooltip component rendered as HTML, and is it safe?](#52-is-a-custom-tooltip-component-rendered-as-html-and-is-it-safe)
- [53: What does the active prop on Tooltip do?](#53-what-does-the-active-prop-on-tooltip-do)
- [54: How does defaultIndex on Tooltip work?](#54-how-does-defaultindex-on-tooltip-work)
- [55: What is the trigger prop on Tooltip?](#55-what-is-the-trigger-prop-on-tooltip)
- [56: How do you position a tooltip and stop it leaving the chart?](#56-how-do-you-position-a-tooltip-and-stop-it-leaving-the-chart)
- [57: How do you control which entries appear in a tooltip?](#57-how-do-you-control-which-entries-appear-in-a-tooltip)
- [58: How do you use the axisId prop on Tooltip?](#58-how-do-you-use-the-axisid-prop-on-tooltip)
- [59: How do you add a second Y axis on the right side?](#59-how-do-you-add-a-second-y-axis-on-the-right-side)
- [60: How do you build a dual axis chart without misleading scales?](#60-how-do-you-build-a-dual-axis-chart-without-misleading-scales)
- [61: How do you draw a custom bar shape?](#61-how-do-you-draw-a-custom-bar-shape)
- [62: How do you highlight a bar on hover?](#62-how-do-you-highlight-a-bar-on-hover)
- [63: How do you highlight a slice on hover in a Pie?](#63-how-do-you-highlight-a-slice-on-hover-in-a-pie)
- [64: What is inactiveShape on a Pie?](#64-what-is-inactiveshape-on-a-pie)
- [65: How do you draw a custom line shape?](#65-how-do-you-draw-a-custom-line-shape)
- [66: What is the Customized component for?](#66-what-is-the-customized-component-for)
- [67: How do you show error bars?](#67-how-do-you-show-error-bars)
- [68: How do you add a Brush to zoom into a time range?](#68-how-do-you-add-a-brush-to-zoom-into-a-time-range)
- [69: How do you build a custom legend?](#69-how-do-you-build-a-custom-legend)
- [70: How do you sort or de-duplicate legend entries?](#70-how-do-you-sort-or-de-duplicate-legend-entries)
- [71: How do you customise the text of a LabelList?](#71-how-do-you-customise-the-text-of-a-labellist)
- [72: What is a FunnelChart in Recharts?](#72-what-is-a-funnelchart-in-recharts)
- [73: What is a RadialBarChart?](#73-what-is-a-radialbarchart)
- [74: How do you mark a single point with ReferenceDot?](#74-how-do-you-mark-a-single-point-with-referencedot)
- [75: How do you size scatter points with a third value?](#75-how-do-you-size-scatter-points-with-a-third-value)
- [76: What are Recharts hooks and when do you use them?](#76-what-are-recharts-hooks-and-when-do-you-use-them)
- [77: How do you read the hovered category with useActiveTooltipLabel?](#77-how-do-you-read-the-hovered-category-with-useactivetooltiplabel)
- [78: How do you read the hovered data points with useActiveTooltipDataPoints?](#78-how-do-you-read-the-hovered-data-points-with-useactivetooltipdatapoints)
- [79: How do you convert data values to pixels with useXAxisScale and useYAxisScale?](#79-how-do-you-convert-data-values-to-pixels-with-usexaxisscale-and-useyaxisscale)
- [80: How do you find the size of the plot area with usePlotArea?](#80-how-do-you-find-the-size-of-the-plot-area-with-useplotarea)
- [81: What do useChartWidth and useChartHeight return?](#81-what-do-usechartwidth-and-usechartheight-return)
- [82: What do useMargin and useOffset return?](#82-what-do-usemargin-and-useoffset-return)
- [83: How do you read the current domain of an axis?](#83-how-do-you-read-the-current-domain-of-an-axis)
- [84: How do you check whether the tooltip is active?](#84-how-do-you-check-whether-the-tooltip-is-active)
- [85: What does useActiveTooltipCoordinate return?](#85-what-does-useactivetooltipcoordinate-return)
- [86: How do you theme a Recharts chart?](#86-how-do-you-theme-a-recharts-chart)
- [87: How do you follow the user's dark mode setting?](#87-how-do-you-follow-the-users-dark-mode-setting)
- [88: How do you use gradient fills in a Recharts area?](#88-how-do-you-use-gradient-fills-in-a-recharts-area)
- [89: How do you update a chart when its data changes?](#89-how-do-you-update-a-chart-when-its-data-changes)
- [90: What happened to animateNewValues in Recharts 3?](#90-what-happened-to-animatenewvalues-in-recharts-3)
- [91: How do you show an empty state when there is no data?](#91-how-do-you-show-an-empty-state-when-there-is-no-data)
- [92: How do you format date values on a time axis?](#92-how-do-you-format-date-values-on-a-time-axis)
- [93: How do you prepare chart data with useMemo?](#93-how-do-you-prepare-chart-data-with-usememo)
- [94: How do you export a Recharts chart as an image?](#94-how-do-you-export-a-recharts-chart-as-an-image)
- [95: How do you export a chart as a PNG?](#95-how-do-you-export-a-chart-as-a-png)
- [96: How do you test a Recharts chart with Vitest or Jest?](#96-how-do-you-test-a-recharts-chart-with-vitest-or-jest)
- [97: How do you use Recharts with server-side rendering in Next.js?](#97-how-do-you-use-recharts-with-server-side-rendering-in-nextjs)
- [98: How do you keep charts on one dashboard in sync?](#98-how-do-you-keep-charts-on-one-dashboard-in-sync)
- [99: How does a custom syncMethod function work?](#99-how-does-a-custom-syncmethod-function-work)
- [100: How do you make a chart accessible to keyboard users?](#100-how-do-you-make-a-chart-accessible-to-keyboard-users)

### Advanced Questions (101-150)

- [101: How is chart state stored inside Recharts 3?](#101-how-is-chart-state-stored-inside-recharts-3)
- [102: Why did Recharts 3 move state into a store?](#102-why-did-recharts-3-move-state-into-a-store)
- [103: How does the event pipeline work in Recharts 3?](#103-how-does-the-event-pipeline-work-in-recharts-3)
- [104: Which events are throttled by default?](#104-which-events-are-throttled-by-default)
- [105: What do you lose when an event is throttled?](#105-what-do-you-lose-when-an-event-is-throttled)
- [106: What does throttleDelay set to raf do?](#106-what-does-throttledelay-set-to-raf-do)
- [107: How do you feed hover data to outside state without slowing the chart?](#107-how-do-you-feed-hover-data-to-outside-state-without-slowing-the-chart)
- [108: How does Recharts choose the axis domain?](#108-how-does-recharts-choose-the-axis-domain)
- [109: What does getNiceTickValues do?](#109-what-does-getnicetickvalues-do)
- [110: What stack offsets does Recharts support?](#110-what-stack-offsets-does-recharts-support)
- [111: How does keyboard navigation reach the tooltip?](#111-how-does-keyboard-navigation-reach-the-tooltip)
- [112: How does the value sync method find the matching tick?](#112-how-does-the-value-sync-method-find-the-matching-tick)
- [113: How do you keep a chart with tens of thousands of points fast?](#113-how-do-you-keep-a-chart-with-tens-of-thousands-of-points-fast)
- [114: Why does a parent re-render make every series re-render?](#114-why-does-a-parent-re-render-make-every-series-re-render)
- [115: Does React.memo help a Recharts chart?](#115-does-reactmemo-help-a-recharts-chart)
- [116: How do you reduce the bundle size of a Recharts app?](#116-how-do-you-reduce-the-bundle-size-of-a-recharts-app)
- [117: Why were recharts-scale and react-smooth removed in Recharts 3?](#117-why-were-recharts-scale-and-react-smooth-removed-in-recharts-3)
- [118: What is the zIndex system in Recharts?](#118-what-is-the-zindex-system-in-recharts)
- [119: How does the animation system work internally?](#119-how-does-the-animation-system-work-internally)
- [120: What does animationMatchBy control?](#120-what-does-animationmatchby-control)
- [121: What is the AnimationItem type?](#121-what-is-the-animationitem-type)
- [122: What does the Global object expose?](#122-what-does-the-global-object-expose)
- [123: How does ResponsiveContainer measure its parent?](#123-how-does-responsivecontainer-measure-its-parent)
- [124: How do you avoid the flicker of ResponsiveContainer?](#124-how-do-you-avoid-the-flicker-of-responsivecontainer)
- [125: How do you choose between ResponsiveContainer and the responsive prop?](#125-how-do-you-choose-between-responsivecontainer-and-the-responsive-prop)
- [126: How do you type a custom Bar shape in TypeScript?](#126-how-do-you-type-a-custom-bar-shape-in-typescript)
- [127: How do you type a Pie sector shape?](#127-how-do-you-type-a-pie-sector-shape)
- [128: How do you build a typed reusable chart wrapper?](#128-how-do-you-build-a-typed-reusable-chart-wrapper)
- [129: How do you zoom into a range of a time series?](#129-how-do-you-zoom-into-a-range-of-a-time-series)
- [130: What security issues apply to Recharts formatters and labels?](#130-what-security-issues-apply-to-recharts-formatters-and-labels)
- [131: What are the licensing considerations for Recharts?](#131-what-are-the-licensing-considerations-for-recharts)
- [132: When would you pick another library over Recharts?](#132-when-would-you-pick-another-library-over-recharts)
- [133: How do you test the visual output of a chart?](#133-how-do-you-test-the-visual-output-of-a-chart)
- [134: Can Recharts render inside a React Server Component?](#134-can-recharts-render-inside-a-react-server-component)
- [135: How do you pass a formatter into a client chart from a server component?](#135-how-do-you-pass-a-formatter-into-a-client-chart-from-a-server-component)
- [136: How does Recharts handle null values in a line or area?](#136-how-does-recharts-handle-null-values-in-a-line-or-area)
- [137: How do you handle a pie with many tiny slices?](#137-how-do-you-handle-a-pie-with-many-tiny-slices)
- [138: How do you use CSS variables for chart colours?](#138-how-do-you-use-css-variables-for-chart-colours)
- [139: How do you make a custom legend accessible?](#139-how-do-you-make-a-custom-legend-accessible)
- [140: What did Recharts 3 change in the Tooltip content prop type?](#140-what-did-recharts-3-change-in-the-tooltip-content-prop-type)
- [141: What happened to activeIndex in Recharts 3?](#141-what-happened-to-activeindex-in-recharts-3)
- [142: What changed for the Legend payload prop?](#142-what-changed-for-the-legend-payload-prop)
- [143: What changed for accessibilityLayer and onMouseMove?](#143-what-changed-for-accessibilitylayer-and-onmousemove)
- [144: What changed for Pie blendStroke and Area animateNewValues?](#144-what-changed-for-pie-blendstroke-and-area-animatenewvalues)
- [145: What changed for reference elements and ResponsiveContainer refs?](#145-what-changed-for-reference-elements-and-responsivecontainer-refs)
- [146: What changed for YAxis order and CartesianGrid axis ids?](#146-what-changed-for-yaxis-order-and-cartesiangrid-axis-ids)
- [147: How do you upgrade a Recharts 2 project to Recharts 3?](#147-how-do-you-upgrade-a-recharts-2-project-to-recharts-3)
- [148: How do you migrate code that read CategoricalChartState from Customized?](#148-how-do-you-migrate-code-that-read-categoricalchartstate-from-customized)
- [149: How do you choose the right chart architecture for a 20-chart analytics dashboard?](#149-how-do-you-choose-the-right-chart-architecture-for-a-20-chart-analytics-dashboard)
- [150: How would you explain the trade-offs of Recharts to a team?](#150-how-would-you-explain-the-trade-offs-of-recharts-to-a-team)

---

# Easy Questions (1-50)

## 1: What is Recharts?

Recharts is an open source charting library for React. You build a chart by composing React components such as `LineChart`, `XAxis`, `YAxis`, `Tooltip` and `Line`, and the library draws the result as SVG. It is built on top of D3 helper modules, but you do not call D3 directly. The package is MIT licensed.

## 2: How do you install Recharts 3 in a React project?

Install the package with your package manager. Recharts 3 supports React 16.8 and later, so React 19 projects work without changes.

```bash
npm install recharts
```

Import the components you need from `recharts` in the file where you render the chart.

## 3: How does Recharts draw a chart?

Recharts renders each chart as an `<svg>` element with `<path>`, `<rect>`, `<circle>` and `<text>` children. Because every element is a React element, the chart re-renders when its props or data change, and you can read and override parts of it with ordinary React props. This differs from Chart.js, which draws onto a `<canvas>`.

## 4: What is the simplest Recharts line chart?

A chart needs a data array, a chart component with explicit `width` and `height`, and at least one series. The `Line` component reads each row through its `dataKey`.

```tsx
import { LineChart, Line, XAxis, YAxis } from "recharts";

const data = [
  { month: "Jan", visits: 120 },
  { month: "Feb", visits: 180 },
  { month: "Mar", visits: 150 },
];

export function VisitsChart() {
  return (
    <LineChart width={480} height={260} data={data}>
      <XAxis dataKey="month" />
      <YAxis />
      <Line type="monotone" dataKey="visits" stroke="#2563eb" />
    </LineChart>
  );
}
```

## 5: What does the dataKey prop do?

`dataKey` tells a series which field of each data object to plot. On `Line`, `Bar` and `Area` it sets the value for each point. On `XAxis` it sets the category labels. It can also be a function that receives the row and returns a value, which is useful for derived values.

## 6: What is ResponsiveContainer and why would you use it?

`ResponsiveContainer` measures its parent element and gives its child chart the resulting width and height. Use it when the chart should fill a flexible layout instead of a fixed pixel size. It takes a `width` and `height` as percentages or numbers, plus an optional `aspect` ratio.

```tsx
import { ResponsiveContainer, LineChart, Line } from "recharts";

export function FluidChart({ data }: { data: { x: number; y: number }[] }) {
  return (
    <div style={{ width: "100%", height: 300 }}>
      <ResponsiveContainer width="100%" height="100%">
        <LineChart data={data}>
          <Line dataKey="y" />
        </LineChart>
      </ResponsiveContainer>
    </div>
  );
}
```

## 7: Why does my chart render nothing inside ResponsiveContainer?

The most common cause is a parent element with no height. `ResponsiveContainer` with `height="100%"` takes its height from the parent, so a parent with zero height produces a zero-height chart. Give the parent an explicit height, such as `height: 300`, or pass a numeric height to `ResponsiveContainer`. A second cause is a parent that is still zero-sized on the first render. In that case, pass `initialDimension` so the chart has a size before it is measured.

## 8: What is the responsive prop on Recharts 3 chart components?

Recharts 3 added a `responsive` boolean prop to the chart components, such as `LineChart` and `BarChart`. When it is `true`, the chart listens to its container size and resizes its SVG with standard CSS sizing rules. This lets you skip the `ResponsiveContainer` wrapper in many cases. The default is `false`, so charts keep their `width` and `height` props unless you opt in.

```tsx
<div style={{ width: "100%", height: 280 }}>
  <LineChart responsive style={{ width: "100%", height: "100%" }} data={data}>
    <Line dataKey="y" />
  </LineChart>
</div>
```

## 9: What is a BarChart in Recharts?

`BarChart` draws one bar per category value for each `Bar` series inside it. The category values come from the `XAxis` `dataKey`, and each `Bar` gives the height through its own `dataKey`. By default the bars run vertically, and you can switch to horizontal bars with `layout="vertical"`.

## 10: What is an AreaChart in Recharts?

`AreaChart` draws one or more `Area` series. Each area fills the space between the line and the baseline, which is the x axis by default. Areas are good for showing totals or volumes over time. Stacking several areas with the same `stackId` shows how the parts add up.

## 11: What is a PieChart in Recharts?

`PieChart` draws a `Pie` series, where each data row becomes one slice. The size of each slice comes from the `dataKey` of the `Pie`, and the slice label can come from `nameKey`. Use it for a small number of parts of one whole.

```tsx
import { PieChart, Pie, Cell, Tooltip } from "recharts";

const data = [
  { name: "Desktop", value: 540 },
  { name: "Mobile", value: 380 },
  { name: "Tablet", value: 80 },
];
const colors = ["#2563eb", "#16a34a", "#f59e0b"];

export function TrafficPie() {
  return (
    <PieChart width={320} height={260}>
      <Pie data={data} dataKey="value" nameKey="name" outerRadius={100} label>
        {data.map((entry, index) => (
          <Cell key={entry.name} fill={colors[index % colors.length]} />
        ))}
      </Pie>
      <Tooltip />
    </PieChart>
  );
}
```

## 12: How do you colour each slice of a Recharts pie chart?

Put one `Cell` child inside the `Pie` for each data row, and set its `fill` prop. The `Cell` components are matched to the data by position, so keep the cells in the same order as the array. Cells are the simplest option for fixed colours. When the colour depends on the data, compute the colour from each row when you build the `Cell` list.

## 13: What is a ScatterChart in Recharts?

`ScatterChart` plots individual points with an x value and a y value for each row. Both axes are usually `XAxis` and `YAxis` with `type="number"`, because a scatter plot needs numeric x values. Use a `ZAxis` to map a third value to the point size. The `Scatter` component draws the points.

## 14: What do CartesianGrid, XAxis and YAxis do?

`CartesianGrid` draws the background grid lines. `XAxis` draws the horizontal axis and `YAxis` draws the vertical axis, each with its own ticks and labels. The grid is drawn behind the series, so place it first in the children list for readability. The axes are drawn in their own layers.

```tsx
<LineChart width={480} height={260} data={data}>
  <CartesianGrid strokeDasharray="3 3" />
  <XAxis dataKey="month" />
  <YAxis />
  <Line dataKey="visits" />
</LineChart>
```

## 15: How do you add a tooltip to a Recharts chart?

Add a `Tooltip` component as a child of the chart. It shows the values of all series at the hovered category by default. Use `formatter` to change the value text, `labelFormatter` to change the heading, and `content` to replace the whole box with your own component.

```tsx
import { LineChart, Line, XAxis, Tooltip } from "recharts";

const data = [{ month: "Jan", visits: 120 }];

<LineChart width={480} height={260} data={data}>
  <XAxis dataKey="month" />
  <Tooltip formatter={(value) => `${value} visits`} />
  <Line dataKey="visits" />
</LineChart>;
```

## 16: How do you add a legend to a Recharts chart?

Add a `Legend` component as a child of the chart. It lists every series with its colour and name. The `Legend` reads the `name` prop of each series, so set `name` on `Line`, `Bar` or `Area` when you want a readable label. Use `verticalAlign` and `align` to position it.

```tsx
import { Legend, Line, LineChart, XAxis } from "recharts";

<LineChart width={480} height={260} data={data}>
  <XAxis dataKey="month" />
  <Legend verticalAlign="bottom" />
  <Line name="Visits" dataKey="visits" />
  <Line name="Signups" dataKey="signups" />
</LineChart>;
```

## 17: What does the type prop on Line do?

The `type` prop on `Line` sets how the line connects the points. `"monotone"` draws a smooth curve that never overshoots between points, `"linear"` draws straight segments, and `"step"` draws right-angle steps. The default is `"linear"`. Choose `"monotone"` for smooth trends and `"linear"` when the exact values between points matter.

## 18: How do you show or hide the dots on a Line?

The `dot` prop on `Line` controls the markers at each data point. Set `dot={false}` to hide them, which is common for long time series. Pass an object such as `dot={{ r: 4 }}` to change their styling, or a function to render each dot from its data.

## 19: How do you stack bars in Recharts?

Give every `Bar` that should stack the same `stackId`. Recharts then places each bar on top of the previous one in the same category. The total height of a stack is the sum of its values. Bars without a `stackId` are drawn side by side.

```tsx
<BarChart width={480} height={260} data={data}>
  <XAxis dataKey="month" />
  <YAxis />
  <Bar dataKey="desktop" stackId="traffic" fill="#2563eb" />
  <Bar dataKey="mobile" stackId="traffic" fill="#16a34a" />
</BarChart>
```

## 20: What is the difference between Line and Area in Recharts?

`Line` draws only the path through the points. `Area` draws the same path and also fills the region between the path and a baseline. Use `Area` when the size of the value matters, and use `Line` when you only need to show the trend. Both accept the same `type` values, so switching between them is a small change.

## 21: What is ComposedChart in Recharts?

`ComposedChart` lets you mix different series types in one chart, for example bars, lines and areas that share the same axes. Each series is a child component. This is useful when a bar shows a monthly value and a line shows its average over the same x axis.

```tsx
import { ComposedChart, Bar, Line, XAxis, YAxis } from "recharts";

<ComposedChart width={480} height={260} data={data}>
  <XAxis dataKey="month" />
  <YAxis />
  <Bar dataKey="sales" fill="#93c5fd" />
  <Line type="monotone" dataKey="average" stroke="#1d4ed8" />
</ComposedChart>;
```

## 22: What is RadarChart in Recharts?

`RadarChart` draws data on a circular grid, with one spoke per category. Each `Radar` series connects its values around the spokes to form a shape. It suits comparing several attributes of one or a few items, such as skill ratings. The category labels come from `PolarAngleAxis`, and the scale comes from `PolarRadiusAxis`.

## 23: How do you animate a series in Recharts?

Most series animate when they first render. The props `isAnimationActive`, `animationBegin`, `animationDuration` and `animationEasing` control this on `Line`, `Bar`, `Area` and `Pie`. Set `isAnimationActive={false}` to turn it off, which helps when you want immediate updates or lower CPU use on large charts.

```tsx
<Line
  dataKey="visits"
  isAnimationActive
  animationDuration={600}
  animationEasing="ease-out"
/>
```

## 24: What is the syncId prop used for?

Charts that share the same `syncId` value keep their tooltips in step. Hovering one chart shows the matching tooltip on the others. This is useful for a dashboard where several charts share a time axis. The charts must have the same categories for the default sync method, or you should choose another `syncMethod`.

## 25: What is ReferenceLine in Recharts?

`ReferenceLine` draws a horizontal or vertical line at a fixed value, such as a target or a threshold. Give it a `y` value for a horizontal line or an `x` value for a vertical one. Add a `label` prop to name the line. It is a child of the chart and uses the same axes as the series.

```tsx
<LineChart width={480} height={260} data={data}>
  <YAxis />
  <XAxis dataKey="month" />
  <ReferenceLine y={150} stroke="red" label="Target" />
  <Line dataKey="visits" />
</LineChart>
```

## 26: How do you hide one series in Recharts?

Set `hide` on the series component, for example `<Line dataKey="signups" hide />`. The series is not drawn, and the axis domain no longer includes its values. To let users toggle a series, keep the hidden state in React and pass it to `hide`. The `Legend` in this version does not take an `onClick` prop, so toggle with your own buttons or a custom legend.

```tsx
import { useState } from "react";
import { LineChart, Line, XAxis, YAxis } from "recharts";

type Row = { month: string; visits: number; signups: number };

export function ToggleableChart({ data }: { data: Row[] }) {
  const [hideSignups, setHideSignups] = useState(false);

  return (
    <>
      <button type="button" onClick={() => setHideSignups((v) => !v)}>
        {hideSignups ? "Show signups" : "Hide signups"}
      </button>
      <LineChart width={480} height={260} data={data}>
        <XAxis dataKey="month" />
        <YAxis />
        <Line dataKey="visits" stroke="#2563eb" />
        <Line dataKey="signups" stroke="#16a34a" hide={hideSignups} />
      </LineChart>
    </>
  );
}
```

## 27: How do you format the numbers on an axis?

Use the `tickFormatter` prop on `XAxis` or `YAxis`. It receives the tick value and returns the text to display. Use it for currency, percentages, thousands separators or short dates. The formatter only changes what is drawn, so the underlying data stays the same.

```tsx
<YAxis tickFormatter={(value: number) => `$${value.toLocaleString("en-US")}`} />
```

## 28: What is the difference between a category axis and a number axis?

A category axis places values evenly by their position in the data array, and it is the default for `XAxis`. A number axis (`type="number"`) places values by their numeric size, so gaps in the data show as gaps on the axis. Use a number axis for scatter plots and for time or numeric x values with uneven spacing.

## 29: How do you set a fixed range for a Y axis?

Pass a `domain` array to the axis. Each entry can be a number or the string `"auto"`, `"dataMin"` or `"dataMax"`. Use `domain={[0, 100]}` for a fixed range, or `domain={[0, 'auto']}` to keep the lower bound at zero and let the upper bound fit the data.

```tsx
<YAxis domain={[0, "auto"]} />
```

## 30: How do you change the colour of a line?

Set the `stroke` prop on `Line` to any valid CSS colour. Use `strokeWidth` for thickness and `strokeDasharray` for dashes. To fill a bar or area, use `fill` instead. Area charts also use `stroke` for the outline and `fill` for the body.

```tsx
<Line dataKey="visits" stroke="#2563eb" strokeWidth={2} strokeDasharray="5 3" />
```

## 31: How do you handle a click on a bar?

Pass an `onClick` handler to the `Bar`. Its signature is `(data, index, event)`, where `data` describes the bar and its original row is on `data.payload`. Store the month in your own React state and use it to filter or highlight other content, rather than reading chart internals.

```tsx
import { useState } from "react";
import { Bar, BarChart, XAxis } from "recharts";

type Row = { month: string; visits: number };

export function ClickableBars({ data }: { data: Row[] }) {
  const [selected, setSelected] = useState<string | null>(null);

  return (
    <BarChart width={480} height={260} data={data}>
      <XAxis dataKey="month" />
      <Bar
        dataKey="visits"
        onClick={(bar) => setSelected(String(bar.payload?.month))}
      />
      {selected && (
        <text x={10} y={20}>
          Selected: {selected}
        </text>
      )}
    </BarChart>
  );
}
```

## 32: What does the Legend component do?

`Legend` displays a key for the series in the chart, using each series' `name`, colour and legend icon. It is placed inside the chart and can be moved with `verticalAlign` (`"top"`, `"middle"` or `"bottom"`) and `align`. Use `content` to replace the default key with a custom component.

## 33: What is the Cell component used for?

`Cell` overrides the appearance of one data entry in a series that otherwise shares a style. Its `fill` and `stroke` props apply only to the entry at the matching index. It is most often used to colour single bars or pie slices, as in the pie example earlier. Because it is matched by position, keep the `Cell` list in the same order as the data.

## 34: What does the margin prop do?

`margin` adds empty space around the plot area, inside the chart's outer box. Its four values are `top`, `right`, `bottom` and `left`, in pixels. Recharts uses a default of 5 pixels on each side. Increase the margin when axis labels or the legend are clipped at the edges.

```tsx
<LineChart
  width={480}
  height={260}
  data={data}
  margin={{ top: 16, right: 24, bottom: 8, left: 8 }}
>
  <XAxis dataKey="month" />
  <YAxis />
  <Line dataKey="visits" />
</LineChart>
```

## 35: What does accessibilityLayer do?

`accessibilityLayer` adds keyboard focus, arrow key navigation and screen reader descriptions to a chart. In Recharts 3 it defaults to `true`, so charts are keyboard reachable without any setup. Set `accessibilityLayer={false}` only when you have a stronger accessible alternative. Whatever you choose, pair the chart with the `desc` prop and visible text.

## 36: How do you describe a chart for screen readers?

Pass the `desc` prop on the chart component. It sets the text that assistive technology reads for the chart. Pair it with a visible heading in the page, and where the data matters, include a summary or a table of the same values, since a chart image alone does not reach every reader.

```tsx
<BarChart
  width={480}
  height={260}
  data={data}
  desc="Monthly visits, January to March"
>
  <Bar dataKey="visits" />
</BarChart>
```

## 37: How do you set the chart size as a percentage?

Pass numbers in pixels for a fixed size, or wrap the chart in `ResponsiveContainer` and give that a percentage. Percentages depend on the parent, so the parent needs a real size before the chart can use it. In Recharts 3 you can also set `responsive` on the chart and style it with CSS width and height, as shown earlier.

## 38: What is ReferenceArea in Recharts?

`ReferenceArea` shades a rectangle between two x values, two y values, or both, such as a recession period or a healthy range. It is a child of the chart and uses the same axes as the series. Set `fill` to a colour with alpha, such as `rgba(253, 230, 138, 0.4)`, so the lines stay visible behind it.

```tsx
<ReferenceArea x1="Feb" x2="Mar" fill="rgba(253, 230, 138, 0.4)" />
```

## 39: How do you show labels on the data points?

Add a `LabelList` inside the series. It reads a `dataKey` and renders the value near each point or bar. Use `position` to move the labels, such as `"top"` for bars, and `formatter` to format their text.

```tsx
import { Bar, BarChart, LabelList, XAxis } from "recharts";

<BarChart width={480} height={260} data={data}>
  <XAxis dataKey="month" />
  <Bar dataKey="visits" fill="#2563eb">
    <LabelList dataKey="visits" position="top" />
  </Bar>
</BarChart>;
```

## 40: How do you show a label on a Pie slice?

Set `label` on the `Pie`. With `label` set to `true`, each slice shows its name or value. Pass `label={({ name, percent }) => ...}` to build your own text. Use `labelLine={false}` to remove the lines that connect the labels to the slices.

```tsx
<Pie
  data={data}
  dataKey="value"
  nameKey="name"
  label={({ name, percent }) => `${name} ${((percent ?? 0) * 100).toFixed(0)}%`}
  labelLine={false}
/>
```

## 41: How do you format the tooltip value and heading?

Use `formatter` on `Tooltip` to change each value, and `labelFormatter` to change the heading above the values. The `formatter` receives the value, the series name and the payload item. Return a string or a React node, and return `[value, name]` if you want to change the label shown next to a value.

```tsx
<Tooltip
  labelFormatter={(label) => `Month: ${label}`}
  formatter={(value, name) => [`${value} visits`, name]}
/>
```

## 42: How do you change the cursor shown in the tooltip?

The `cursor` prop on `Tooltip` controls the highlight drawn behind the active category. Set `cursor={false}` to remove it. For bar charts, the default is a shaded band. Pass an object of SVG attributes, such as `cursor={{ stroke: '#2563eb', strokeWidth: 2 }}`, to draw a line instead.

## 43: How do you set the domain of a number axis?

Set `domain` on the number axis to an array of two values, such as `domain={[0, 100]}`. Use `'dataMin'` and `'dataMax'` to start from the data, and use `allowDataOverflow` if you want values outside the domain to be clipped rather than extend the axis.

## 44: What do ticks and ticks props control on an axis?

The `ticks` prop on an axis takes an explicit array of values to show as tick marks, such as `ticks={[0, 50, 100]}`. Recharts uses this exact list instead of its own choice. Use it when you want specific values labelled, for example at fixed milestones, and leave it unset in most charts.

## 45: How do you make a bar chart horizontal?

Set `layout="vertical"` on the `BarChart`. In this layout the category axis is the `YAxis` and the value axis is the `XAxis`. Put the category `dataKey` on the `YAxis` and set `type="number"` on the `XAxis`.

```tsx
<BarChart layout="vertical" width={480} height={260} data={data}>
  <XAxis type="number" />
  <YAxis dataKey="month" type="category" />
  <Bar dataKey="visits" fill="#2563eb" />
</BarChart>
```

## 46: How do you make a donut chart?

Set `innerRadius` on the `Pie` to a value greater than zero. Keep `outerRadius` for the outer edge. The hole in the middle is empty, so you can place a total or label in it with a `Customized` component or with an absolutely positioned element over the chart.

```tsx
<Pie data={data} dataKey="value" innerRadius={60} outerRadius={100} />
```

## 47: How do you change where a Pie starts and how far it goes?

Set `startAngle` and `endAngle` on the `Pie`. The default is `0` to `360`, which draws a full circle starting at the three o'clock position. Use `startAngle={180}` and `endAngle={0}` to draw the top half of the circle, which is useful for gauge-style charts.

## 48: How do you style the axis labels?

Pass an object to the `tick` prop of the axis, such as `tick={{ fill: '#475569', fontSize: 12 }}`. Any SVG text attribute works here. For full control, pass a function that renders the tick element, which receives the position and value and returns a React element.

```tsx
<XAxis dataKey="month" tick={{ fill: "#475569", fontSize: 12 }} />
```

## 49: What does the dot prop accept on a Line?

The `dot` prop accepts a boolean, an object of SVG attributes, or a function. Use `dot={false}` to hide the dots, `dot={{ r: 3 }}` to change their size, and a function to render each dot from its point data. The function form is useful when you want to highlight one point. Give the returned element a key, and return an empty `<g />` when no dot should show.

```tsx
<Line
  dataKey="visits"
  dot={(props) => {
    const { cx, cy, index, payload } = props;
    if (payload.visits >= 150) return <g key={index} />;
    return <circle key={index} cx={cx} cy={cy} r={4} fill="red" />;
  }}
/>
```

## 50: What does the activeDot prop do?

`activeDot` styles the dot shown on the point nearest the pointer while the tooltip is active. It accepts an object of props, a function or a boolean, such as `activeDot={{ r: 8 }}`. Set `activeDot={false}` to show no active marker.

# Moderate Questions (51-100)

## 51: How do you build a custom tooltip with the content prop?

Pass a component to `content` on `Tooltip`. Recharts calls it with `TooltipContentProps`, which includes `active`, `payload` (one entry per series at the hovered category) and `label`. Return `null` when the tooltip is not active, so nothing is drawn between hovers.

```tsx
import type { TooltipContentProps } from "recharts";

export function VisitsTooltip({
  active,
  payload,
  label,
}: TooltipContentProps<number, string>) {
  if (!active || !payload?.length) return null;

  return (
    <div className="chart-tooltip">
      <strong>{label}</strong>
      {payload.map((item) => (
        <div key={String(item.dataKey)} style={{ color: item.color }}>
          {item.name}: {item.value}
        </div>
      ))}
    </div>
  );
}

// <Tooltip content={VisitsTooltip} />
```

## 52: Is a custom tooltip component rendered as HTML, and is it safe?

Recharts renders the tooltip as React elements inside the SVG overlay, not as an HTML string. Text from your data reaches the DOM through React's escaping, so a value such as `<img onerror=...>` shows as plain text. The risk comes from your own code: avoid `dangerouslySetInnerHTML` in a custom tooltip or label, and sanitise any HTML you receive from an API before you place it there.

## 53: What does the active prop on Tooltip do?

`active` forces the tooltip on or off. Leave it unset for normal hover behaviour. Setting `active` to `true` shows the tooltip at the current `defaultIndex`, which is useful for a static screenshot or a demo. Recharts updates its internal state independently of this prop, so you rarely need it for hover.

## 54: How does defaultIndex on Tooltip work?

`defaultIndex` shows the tooltip for a given data index when the chart first renders, before the user hovers. It takes the index of the category in the data array. It is useful for highlighting a default selection in a chart that is shown on a dashboard.

```tsx
<Tooltip defaultIndex={2} />
```

## 55: What is the trigger prop on Tooltip?

`trigger` decides how the tooltip opens. The default is `'hover'`, which follows the pointer. Set `trigger="click"` to show the tooltip only after a click, which suits touch screens where hover does not exist. Test the click behaviour on a real touch device, since the hide rules differ from hover.

## 56: How do you position a tooltip and stop it leaving the chart?

Use `position` to fix the tooltip at a coordinate, such as `position={{ x: 0, y: 0 }}`, and `offset` to set the distance from the pointer. `allowEscapeViewBox` lets the tooltip leave the chart area on the x or y axis. Keep it off so the tooltip stays inside the chart, which is the default behaviour.

## 57: How do you control which entries appear in a tooltip?

`filterNull` removes entries whose value is `null` or `undefined`. `includeHidden` adds series that are hidden with the `hide` prop, which are left out by default. `itemSorter` changes the order of the entries, and `payloadUniqBy` removes duplicate entries when several series share a key.

```tsx
<Tooltip filterNull includeHidden itemSorter={(item) => -Number(item.value)} />
```

## 58: How do you use the axisId prop on Tooltip?

When a chart has more than one Y axis, the tooltip follows the first axis by default. Set `axisId` to the `yAxisId` of another axis to make the tooltip use that axis. Recharts 3 added this prop, and before it the tooltip always used the first axis, which often caused values from the wrong scale to show.

## 59: How do you add a second Y axis on the right side?

Give each `YAxis` a unique `yAxisId`, set `orientation="right"` on the second one, and point each series at its axis with `yAxisId`. Each series is then scaled against its own axis.

```tsx
<LineChart width={520} height={280} data={data}>
  <XAxis dataKey="month" />
  <YAxis yAxisId="left" />
  <YAxis yAxisId="right" orientation="right" />
  <Bar yAxisId="left" dataKey="revenue" fill="#93c5fd" />
  <Line yAxisId="right" dataKey="conversion" stroke="#1d4ed8" />
</LineChart>
```

## 60: How do you build a dual axis chart without misleading scales?

Dual axes are easy to misread because each line can be scaled to fit the chart. Label both axes clearly with the unit, colour each axis to match its series, and set explicit `domain` values that start at zero for bar series. In a review, call out when the two scales do not share a baseline, and consider two small charts when the relationship is not the point.

## 61: How do you draw a custom bar shape?

Pass a function to the `shape` prop of `Bar`. Recharts calls it with the bar's geometry (`x`, `y`, `width`, `height`) and data, and you return an SVG element. Use it for rounded tops, patterns or markers. The `radius` prop covers the common rounded-corner case without a custom shape.

```tsx
import type { BarShapeProps } from "recharts";

function TopRoundedBar(props: BarShapeProps) {
  const { x, y, width, height, fill } = props;
  const r = Math.min(8, width / 2);
  return (
    <path
      d={`M${x},${y + height} L${x},${y + r} Q${x},${y} ${x + r},${y} L${x + width - r},${y} Q${x + width},${y} ${x + width},${y + r} L${x + width},${y + height} Z`}
      fill={fill}
    />
  );
}

// <Bar dataKey="visits" shape={TopRoundedBar} />
```

## 62: How do you highlight a bar on hover?

Use the `activeBar` prop on `Bar`. It takes an object of SVG attributes, such as `activeBar={{ fill: '#1d4ed8' }}`, or a function that draws the bar when it is hovered. The hover state is handled by Recharts, so you do not need to track the active index yourself.

```tsx
<Bar dataKey="visits" fill="#93c5fd" activeBar={{ fill: "#1d4ed8" }} />
```

## 63: How do you highlight a slice on hover in a Pie?

Use `activeShape` on the `Pie`. It takes a function that receives the slice props, including `outerRadius`, and returns an SVG shape, often a `Sector` with a larger radius. The `Sector` component is exported from `recharts` for exactly this purpose.

```tsx
import { Sector, Pie, PieChart } from "recharts";
import type { PieSectorDataItem } from "recharts";

function ActiveSlice(props: PieSectorDataItem) {
  return <Sector {...props} outerRadius={(props.outerRadius ?? 0) + 8} />;
}

<PieChart width={320} height={260}>
  <Pie data={data} dataKey="value" nameKey="name" activeShape={ActiveSlice} />
</PieChart>;
```

## 64: What is inactiveShape on a Pie?

`inactiveShape` controls how the other slices look while one slice is hovered. A common pattern is to fade the unselected slices by passing a function that lowers their opacity. Use it together with `activeShape` to focus attention on one slice.

## 65: How do you draw a custom line shape?

The `shape` prop on `Line` replaces the default path. It is called by Recharts with the line's computed geometry and returns an SVG element. Use it for stepped or dashed styles that the `type` prop does not cover, or to draw a path with extra decoration. Keep custom shapes small, since they run on every render.

## 66: What is the Customized component for?

`Customized` renders your own React component inside the chart's SVG, so you can draw things such as a total label or a target band. Pass the component through its `component` prop. Recharts 3 no longer passes its internal state as extra props, so read what you need from the hooks instead.

```tsx
import { Customized, Line, LineChart } from "recharts";

function TotalLabel(props: { width?: number; height?: number }) {
  return (
    <text x={props.width ? props.width - 10 : 0} y={16} textAnchor="end">
      Total: 1,240
    </text>
  );
}

<LineChart width={480} height={260} data={data}>
  <Customized component={TotalLabel} />
  <Line dataKey="visits" />
</LineChart>;
```

## 67: How do you show error bars?

Add an `ErrorBar` inside a series. It reads a `dataKey` for the error value, or a pair of values for each side, and draws a whisker at each point. Set `direction="y"` for vertical error bars, and style them with `stroke` and `strokeWidth`. Recharts 3 ignores null values when it calculates the Y domain for error bars.

```tsx
import { Bar, BarChart, ErrorBar, XAxis, YAxis } from "recharts";

<BarChart width={480} height={260} data={data}>
  <XAxis dataKey="month" />
  <YAxis />
  <Bar dataKey="mean" fill="#93c5fd">
    <ErrorBar dataKey="spread" direction="y" stroke="#1e3a8a" />
  </Bar>
</BarChart>;
```

## 68: How do you add a Brush to zoom into a time range?

Add a `Brush` child to the chart. It draws a small overview strip with draggable handles. Set `startIndex` and `endIndex` to choose the initial window, and use `onChange` to read the new window. Recharts shows only the rows inside the window in the main chart, so a long series stays readable.

```tsx
import { useState } from "react";
import { Brush, Line, LineChart, XAxis } from "recharts";

export function BrushedChart({
  data,
}: {
  data: { day: string; value: number }[];
}) {
  const [range, setRange] = useState({
    startIndex: 0,
    endIndex: data.length - 1,
  });

  return (
    <LineChart width={600} height={300} data={data}>
      <XAxis dataKey="day" />
      <Line dataKey="value" />
      <Brush
        dataKey="day"
        startIndex={range.startIndex}
        endIndex={range.endIndex}
        onChange={(next) => {
          if (next.startIndex !== undefined && next.endIndex !== undefined) {
            setRange({ startIndex: next.startIndex, endIndex: next.endIndex });
          }
        }}
      />
    </LineChart>
  );
}
```

## 69: How do you build a custom legend?

Pass a component or element to `content` on `Legend`. Recharts gives it the legend payload, which lists each series with its name, colour and type. Render that list as your own markup, such as a row of buttons. This is the usual way to add toggles or a layout that the default legend does not support.

## 70: How do you sort or de-duplicate legend entries?

Use `itemSorter` on `Legend` to set the order of the entries, for example by name. Use `payloadUniqBy` to drop duplicates when several series share the same name. Recharts 3 changed the default legend order in some cases, so set `itemSorter` explicitly when the order matters.

## 71: How do you customise the text of a LabelList?

Pass a function to the `formatter` prop of `LabelList` to change the text, or a React element to `content` to render each label yourself. The function receives the value of each point, so you can format it as currency or add a unit.

```tsx
<LabelList
  dataKey="visits"
  position="top"
  formatter={(value: number) => `${value}k`}
/>
```

## 72: What is a FunnelChart in Recharts?

`FunnelChart` draws stages of a process as trapezoids, with the widest stage at the top. Each `Funnel` series takes a `dataKey` for the value and a `nameKey` for the stage label. Use it for conversion steps such as visit, signup and purchase.

```tsx
import { Funnel, FunnelChart, LabelList, Tooltip } from "recharts";

const stages = [
  { name: "Visit", value: 1000 },
  { name: "Signup", value: 420 },
  { name: "Purchase", value: 90 },
];

<FunnelChart width={420} height={300}>
  <Tooltip />
  <Funnel dataKey="value" nameKey="name" data={stages} isAnimationActive>
    <LabelList position="right" fill="#111827" stroke="none" dataKey="name" />
  </Funnel>
</FunnelChart>;
```

## 73: What is a RadialBarChart?

`RadialBarChart` draws bars as concentric arcs, each one starting at the centre and sweeping around the circle. It suits progress rings and small multi-metric summaries. Set `startAngle` and `endAngle` on the chart to control the sweep, since its defaults start at `0`.

## 74: How do you mark a single point with ReferenceDot?

Add a `ReferenceDot` with the `x` and `y` values of the point, plus a `label` if you want text next to it. It is drawn on top of the series at those coordinates and uses the chart's axes, so it stays aligned when the data changes.

```tsx
<ReferenceDot x="Mar" y={150} r={6} fill="#dc2626" label="Peak" />
```

## 75: How do you size scatter points with a third value?

Add a `ZAxis` with `dataKey` set to the third field, and set `range` to the minimum and maximum point sizes. Recharts maps each `z` value into that range. Use `type="number"` on both `XAxis` and `YAxis` for scatter charts, so the points land at their true positions.

```tsx
import { ScatterChart, Scatter, XAxis, YAxis, ZAxis } from "recharts";

const points = [{ x: 1, y: 2, size: 3 }];

<ScatterChart width={480} height={300}>
  <XAxis type="number" dataKey="x" />
  <YAxis type="number" dataKey="y" />
  <ZAxis type="number" dataKey="size" range={[40, 400]} />
  <Scatter data={points} fill="#2563eb" />
</ScatterChart>;
```

## 76: What are Recharts hooks and when do you use them?

Recharts exports hooks such as `useActiveTooltipLabel`, `useIsTooltipActive` and `useXAxisScale`. They read the chart's internal state, so a component placed inside a chart can react to hover or scale changes without props being passed down by hand. Use them in custom components, such as a label or a marker, that must stay in sync with the chart. Call them only from components rendered inside the chart.

## 77: How do you read the hovered category with useActiveTooltipLabel?

`useActiveTooltipLabel` returns the category label under the pointer, or `undefined` when no tooltip is active. Call it from a component rendered inside the chart, for example through `Customized`, to draw a marker or a caption for the hovered value.

```tsx
import { useActiveTooltipLabel } from "recharts";

function HoveredMonth() {
  const label = useActiveTooltipLabel();
  return (
    <text x={10} y={20}>
      {label ? `Hovering ${label}` : "Hover a month"}
    </text>
  );
}
```

## 78: How do you read the hovered data points with useActiveTooltipDataPoints?

`useActiveTooltipDataPoints` returns the data rows at the hovered position, as a generic array you can type yourself. It is a good choice for a summary panel rendered inside the chart, because it updates on every hover without a React state round trip in your own code.

## 79: How do you convert data values to pixels with useXAxisScale and useYAxisScale?

`useXAxisScale(xAxisId?)` and `useYAxisScale(yAxisId?)` return the scale function of an axis. The function maps a data value to a pixel position inside the chart. Use it to draw an element at a data value, such as a horizontal band at a target. The inverse versions, such as `useYAxisInverseScale`, map pixels back to values.

```tsx
import { useYAxisScale } from "recharts";

function TargetBand({ from, to }: { from: number; to: number }) {
  const scale = useYAxisScale();
  if (!scale) return null;
  const top = scale(to) as number;
  const bottom = scale(from) as number;
  return (
    <rect x={0} y={top} width="100%" height={bottom - top} fill="#dcfce7" />
  );
}
```

## 80: How do you find the size of the plot area with usePlotArea?

`usePlotArea` returns the rectangle inside the chart margins where the series are drawn. Use it to place a label in a corner of the plot, or to clip a custom shape to the visible area, rather than hard-coding pixel offsets that break when the chart resizes.

## 81: What do useChartWidth and useChartHeight return?

These hooks return the current width and height of the chart in pixels, including its margins. Use them in a custom component that needs to size itself to the chart, for example a full width background. They update when a `responsive` chart or a `ResponsiveContainer` resizes.

## 82: What do useMargin and useOffset return?

`useMargin` returns the chart's margin. `useOffset` returns the offset of the plot area inside the chart box, which reflects the space taken by the axes. Use these when a custom component must line up with the data area and not with the outer box.

## 83: How do you read the current domain of an axis?

Call `useXAxisDomain(xAxisId?)` or `useYAxisDomain(yAxisId?)`. It returns the numeric or categorical domain Recharts calculated, which includes any `domain` values you set and the padding added to the data extent. Use it to print the actual range in a caption, or to decide where to place a marker when the domain is `'auto'`.

## 84: How do you check whether the tooltip is active?

`useIsTooltipActive` returns `true` while the pointer is over the chart and the tooltip is showing. Use it in a custom component to change its look during hover, such as dimming a background element. Like the other hooks, it must be called inside the chart.

## 85: What does useActiveTooltipCoordinate return?

It returns the pixel coordinate of the active tooltip, which is the point the tooltip is attached to. Use it to attach an annotation to the hovered point, such as a callout that follows the tooltip.

## 86: How do you theme a Recharts chart?

Recharts 3 has a theme system with `RechartsThemeProvider`, `useRechartsTheme`, and exported themes such as `lightTheme`, `darkTheme` and `autoTheme`. Wrap the chart in `RechartsThemeProvider` with the theme object, and the chart's default colours, grid and text colours follow it. Use explicit props, such as `stroke` on a `Line`, when one series needs a fixed colour that ignores the theme.

```tsx
import { LineChart, Line, RechartsThemeProvider, darkTheme } from "recharts";

export function DarkChart({ data }: { data: { x: number; y: number }[] }) {
  return (
    <RechartsThemeProvider value={darkTheme}>
      <LineChart width={480} height={260} data={data}>
        <Line dataKey="y" />
      </LineChart>
    </RechartsThemeProvider>
  );
}
```

## 87: How do you follow the user's dark mode setting?

Read the setting from your app, for example with a `matchMedia('(prefers-color-scheme: dark)')` listener or your own theme context. Pass the matching theme to `RechartsThemeProvider`. Keep the theme choice in one place, so charts and the rest of the page switch together.

## 88: How do you use gradient fills in a Recharts area?

Recharts accepts a URL fill such as `url(#gradientId)`, and the referenced `<linearGradient>` must exist in the same document. Define the gradient inside an SVG `<defs>` block rendered inside the chart, for example through a `Customized` component. Recharts also exports `gradients` and `patterns` helpers from its fill module, which you can check in the API reference for your version. Give the gradient a unique id per chart, because duplicate ids in one page make fills point at the wrong element.

## 89: How do you update a chart when its data changes?

Pass new data to the chart through React state, and Recharts re-renders it. Series animate from their old values to the new ones when `isAnimationActive` is on. Keep data objects stable where you can, and avoid creating new arrays on every render, since that forces the chart to recalculate its layout.

## 90: What happened to animateNewValues in Recharts 3?

`animateNewValues` was an Area and Funnel prop in Recharts 2, and Recharts 3 removed it. Check your code for this prop when you upgrade, and delete it. Animation of changed values now follows the series' `isAnimationActive` prop and the chart's own update behaviour.

## 91: How do you show an empty state when there is no data?

Check the data array before rendering the chart. An empty array renders axes with no series, which looks like a broken chart. Render a message or a placeholder instead, and skip the chart component until there are rows.

```tsx
import { LineChart, Line } from "recharts";

export function Trend({ data }: { data: { x: number; y: number }[] }) {
  if (data.length === 0) return <p>No data for this period.</p>;
  return (
    <LineChart width={480} height={260} data={data}>
      <Line dataKey="y" />
    </LineChart>
  );
}
```

## 92: How do you format date values on a time axis?

Recharts treats dates as values on the axis when you pass a `number` such as a timestamp. Use `tickFormatter` on the `XAxis` to turn the timestamp into a readable date, and set `type="number"` with a `domain` of `['dataMin', 'dataMax']` for an evenly spaced time scale. Format once in the formatter, not on every row of the data.

```tsx
<XAxis
  dataKey="ts"
  type="number"
  domain={["dataMin", "dataMax"]}
  scale="time"
  tickFormatter={(ts: number) =>
    new Date(ts).toLocaleDateString("en-US", { month: "short", day: "numeric" })
  }
/>
```

## 93: How do you prepare chart data with useMemo?

Transform the raw API data in a `useMemo` hook, keyed on the input, so the transformed array keeps the same identity between renders when nothing changed. This avoids re-running the grouping on every render of the parent, and a stable array means the chart does not have to recompute its data-driven layout for no reason.

```tsx
import { useMemo } from "react";

export function MonthlyVisits({
  rows,
}: {
  rows: { date: string; visits: number }[];
}) {
  const data = useMemo(() => {
    const totals = new Map<string, number>();
    for (const row of rows) {
      const month = row.date.slice(0, 7);
      totals.set(month, (totals.get(month) ?? 0) + row.visits);
    }
    return [...totals].map(([month, visits]) => ({ month, visits }));
  }, [rows]);

  return null; // render <LineChart data={data}> here
}
```

## 94: How do you export a Recharts chart as an image?

Recharts renders an SVG, so you can export it without a canvas. Pass a `ref` to the chart, which Recharts types as `SVGSVGElement`. Serialise the element with `XMLSerializer`, draw it onto a canvas, and call `toDataURL` or `toBlob`. Remember to embed external fonts and avoid CSS that only exists in the page, since the exported file has no page styles.

```tsx
import { useRef } from "react";
import { LineChart, Line } from "recharts";

export function ExportableChart({
  data,
}: {
  data: { x: number; y: number }[];
}) {
  const svgRef = useRef<SVGSVGElement>(null);

  function downloadSvg() {
    if (!svgRef.current) return;
    const xml = new XMLSerializer().serializeToString(svgRef.current);
    const url = URL.createObjectURL(new Blob([xml], { type: "image/svg+xml" }));
    const link = document.createElement("a");
    link.href = url;
    link.download = "chart.svg";
    link.click();
    URL.revokeObjectURL(url);
  }

  return (
    <>
      <button type="button" onClick={downloadSvg}>
        Download SVG
      </button>
      <LineChart ref={svgRef} width={480} height={260} data={data}>
        <Line dataKey="y" />
      </LineChart>
    </>
  );
}
```

## 95: How do you export a chart as a PNG?

Serialise the SVG as in the previous answer, load it into an `Image` through a blob URL, draw that image onto a `<canvas>` with the same width and height, and export the canvas with `toBlob`. Set the canvas size to the SVG size multiplied by `window.devicePixelRatio` for sharp output on high density screens.

## 96: How do you test a Recharts chart with Vitest or Jest?

jsdom has no layout, so a chart with `ResponsiveContainer` may render no SVG. Pass a numeric `width` and `height` to the chart in tests, or mock `ResizeObserver`. Then assert on the rendered text, such as axis labels, or on the `path` count, and keep pixel-level checks out of unit tests.

```tsx
import { render, screen } from "@testing-library/react";
import { LineChart, Line, XAxis } from "recharts";

it("renders the month labels", () => {
  render(
    <LineChart width={480} height={260} data={[{ m: "Jan", v: 1 }]}>
      <XAxis dataKey="m" />
      <Line dataKey="v" />
    </LineChart>,
  );
  expect(screen.getByText("Jan")).toBeTruthy();
});
```

## 97: How do you use Recharts with server-side rendering in Next.js?

Recharts uses browser APIs for sizing and hover, so a chart that renders on the server can produce mismatched markup. Put the chart in a Client Component with the `'use client'` directive, and load it with `dynamic(() => import(...), { ssr: false })` when its initial size depends on the browser. Give the parent a fixed height so the page does not shift when the chart appears.

## 98: How do you keep charts on one dashboard in sync?

Give each chart the same `syncId`, and Recharts links their tooltips and brushes. The default `syncMethod` is `'index'`, which matches the same array position, so the charts must share the same categories. Use `syncMethod="value"` when the charts share a categorical axis but have different row counts.

```tsx
<LineChart syncId="dashboard" data={daily}>...</LineChart>
<BarChart syncId="dashboard" data={daily}>...</BarChart>
```

## 99: How does a custom syncMethod function work?

A `syncMethod` function receives the target chart's tooltip ticks and the source interaction, where `data.activeLabel` holds the hovered value. It returns the index of the tick to activate. Return `-1` or another index outside the list to hide the tooltip. This suits charts with different data, such as a daily series synced to a weekly one.

```tsx
const nearestTick = (
  ticks: ReadonlyArray<{ value?: unknown }>,
  data: { activeLabel: unknown },
) => {
  const target = Number(data.activeLabel);
  let best = -1;
  let bestDistance = Infinity;
  ticks.forEach((tick, index) => {
    const distance = Math.abs(Number(tick.value) - target);
    if (distance < bestDistance) {
      best = index;
      bestDistance = distance;
    }
  });
  return best;
};

<LineChart syncId="ops" syncMethod={nearestTick} data={weekly}>
  ...
</LineChart>;
```

## 100: How do you make a chart accessible to keyboard users?

Keep `accessibilityLayer` on, which Recharts 3 enables by default. Keyboard users can focus the chart and move through its data points with the arrow keys, and screen readers announce the values. Add a `desc` summary, use colours with enough contrast, and do not rely on colour alone to tell series apart, since a dashed line or a marker helps colour blind users.

# Advanced Questions (101-150)

## 101: How is chart state stored inside Recharts 3?

Recharts 3 keeps chart state in an internal Redux store. The chart wraps its children in a `RechartsStoreProvider`, and the store is split into slices such as the tooltip, legend, brush, cartesian axis, graphical items and layout. Each series registers itself into the store when it mounts, and components read what they need with selectors. The store is an implementation detail, so public code should use the exported hooks and props rather than importing store internals.

## 102: Why did Recharts 3 move state into a store?

Recharts 2 kept most state in one class component (`CategoricalChart`) and passed a large `CategoricalChartState` object down through props and mouse handlers. That made it hard for a custom component to read one value, and it re-rendered too much. A store with selectors lets each component subscribe to only the slice it reads. For users, the visible effect is that `CategoricalChartState` is gone and custom components read state through hooks.

## 103: How does the event pipeline work in Recharts 3?

Mouse, touch and keyboard events are handled by middlewares that sit in front of the store, such as the mouse events, touch events and keyboard events middlewares. They translate a pointer position into a tooltip index and dispatch that to the store. Components then update from the store. Events named in `throttledEvents` are queued and applied at the rate set by `throttleDelay`.

## 104: Which events are throttled by default?

The default `throttledEvents` list is `mousemove`, `touchmove`, `pointermove`, `scroll` and `wheel`. Clicks and enter and leave events run immediately. Throttling protects the chart from doing a full hit test on every pixel of movement, but it means the handler runs later than the native event.

## 105: What do you lose when an event is throttled?

A throttled handler runs after the native event has finished, so calling `event.preventDefault()` or `event.stopPropagation()` inside it has no effect. If you need to stop the native default, remove that event name from `throttledEvents`, or set `throttledEvents={[]}` for that chart. Keep the list small, since every unthrottled event runs a hit test immediately.

```tsx
<LineChart data={data} throttledEvents={["mousemove"]} throttleDelay={16}>
  <Line dataKey="y" />
</LineChart>
```

## 106: What does throttleDelay set to raf do?

`throttleDelay="raf"` schedules the throttled work with `requestAnimationFrame`, so the update runs once per frame and matches the screen refresh. A numeric value, such as `throttleDelay={50}`, sets a fixed interval in milliseconds. Use `raf` for smooth hover on normal charts, and a numeric delay when you want fewer updates on a heavy chart.

## 107: How do you feed hover data to outside state without slowing the chart?

Use the `onMouseMove` handler on the chart, which receives a `MouseHandlerDataParam` with `activeLabel`, `activeIndex` and `activeTooltipIndex`. Write only the value you need to your own state, and only when it changes, for example by comparing with the previous value. Avoid storing the whole event object, and keep any heavy re-rendering in a separate component.

```tsx
import { useRef, useState } from "react";
import { LineChart, Line, XAxis } from "recharts";

export function HoverReadout({ data }: { data: { m: string; v: number }[] }) {
  const [label, setLabel] = useState<string | null>(null);
  const last = useRef<string | null>(null);

  return (
    <>
      <p>{label ?? "Hover the chart"}</p>
      <LineChart
        width={480}
        height={260}
        data={data}
        onMouseMove={(state) => {
          const next = state.activeLabel ? String(state.activeLabel) : null;
          if (next !== last.current) {
            last.current = next;
            setLabel(next);
          }
        }}
      >
        <XAxis dataKey="m" />
        <Line dataKey="v" />
      </LineChart>
    </>
  );
}
```

## 108: How does Recharts choose the axis domain?

For a number axis, Recharts takes the extent of the values of every series on that axis, adds padding, and rounds the result to nice tick values. You can override any part with `domain`, and `allowDataOverflow` decides whether values outside a fixed domain are clipped. For a category axis, the domain is the list of distinct categories in data order.

## 109: What does getNiceTickValues do?

`getNiceTickValues` is exported from the main `recharts` package in Recharts 3, as the migration guide notes. It computes round tick values, such as 0, 50 and 100, for a numeric range. Check its parameter list in the type definitions for your exact version before you call it, and use it when a custom element must line up with the ticks a chart shows.

## 110: What stack offsets does Recharts support?

The `stackOffset` prop on a chart accepts `'none'`, `'sign'`, `'expand'`, `'wiggle'`, `'silhouette'` and `'positive'`. `'expand'` normalises each stack to 100 percent, which shows shares rather than totals. `'wiggle'` and `'silhouette'` shift the baseline of stacked areas, which makes a streamgraph. `'sign'` stacks positive and negative values in separate directions. `reverseStackOrder` changes which series sits at the bottom.

```tsx
<AreaChart width={480} height={260} data={data} stackOffset="expand">
  <Area dataKey="a" stackId="1" stroke="#2563eb" fill="#93c5fd" />
  <Area dataKey="b" stackId="1" stroke="#16a34a" fill="#86efac" />
</AreaChart>
```

## 111: How does keyboard navigation reach the tooltip?

With `accessibilityLayer` on, a keyboard middleware converts arrow key presses into the same tooltip state a pointer produces, so the tooltip and the active dot follow the focus. In Recharts 3 these key presses do not fire `onMouseMove`, and the keyboard event is not passed to the mouse callback. If your code relied on `onMouseMove` for keyboard input, move that logic to a dedicated keyboard handler on a wrapper element.

## 112: How does the value sync method find the matching tick?

With `syncMethod="value"`, the source chart's hovered category value is sent through the sync selectors, and each receiving chart looks for a tick whose value equals it. If the receiving chart has no exact match, it shows no tooltip. The index method uses array position instead, which is faster but only correct when the data arrays are aligned.

## 113: How do you keep a chart with tens of thousands of points fast?

Recharts draws each point as an SVG element, so the DOM grows with the data. Reduce the point count before the chart: downsample or bucket the series on the server or in a `useMemo` hook. In the chart, set `dot={false}` and `isAnimationActive={false}`, and keep `activeDot` for the one active point. Above that size, a canvas library such as Chart.js or ECharts is usually a better fit.

## 114: Why does a parent re-render make every series re-render?

A parent re-render creates new props for each child element, and Recharts re-reads them, so the affected series recompute their paths. Stable data arrays and stable function props help. Define shape, formatter and `content` functions outside the component, or wrap them in `useCallback`, so the chart does not see a new function on every render.

```tsx
import { LineChart, Line, Tooltip } from "recharts";

// Defined once at module scope, so its identity never changes between renders.
const formatVisits = (value: unknown) =>
  `${Number(value).toLocaleString("en-US")} visits`;

export function Stable({ data }: { data: { m: string; v: number }[] }) {
  return (
    <LineChart width={480} height={260} data={data}>
      <Tooltip formatter={formatVisits} />
      <Line dataKey="v" />
    </LineChart>
  );
}
```

## 115: Does React.memo help a Recharts chart?

It can help when a chart sits inside a large page that re-renders for unrelated state. Wrap the chart component in `memo` and pass it only the data it draws. Memo does not stop Recharts' own hover updates, which happen inside the chart's store and do not re-render your component.

## 116: How do you reduce the bundle size of a Recharts app?

Import named exports from `recharts` directly, so bundlers can tree shake unused components. Avoid importing whole chart families you do not use. Measure with your bundler's analyser, since the amount removed depends on the build setup. Recharts 3 dropped its `recharts-scale` and `react-smooth` dependencies, which removes two packages from the tree compared with Recharts 2.

## 117: Why were recharts-scale and react-smooth removed in Recharts 3?

Both were separate packages that Recharts depended on for scales and animation. Removing them means fewer versions to keep in step, fewer duplicated helpers in the tree, and one code path for scales and tick calculation. Upgrading from v2 is a dependency change as well as an API change, so check your lock file after you upgrade.

## 118: What is the zIndex system in Recharts?

Recharts 3 orders drawn elements with a `zIndex` value. Each series, reference element and layer can take a `zIndex` prop, and the layers render in ascending order. The `ZIndexLayer` component and the `DefaultZIndexes` values let you put a custom element above or below the default layers. Without `zIndex`, earlier releases used render order alone, which made overlays fragile.

## 119: How does the animation system work internally?

Series animate through an animation controller that `AnimationControllerProvider` exposes. Recharts exports two animation strategies, `JavascriptAnimation`, which steps values in JavaScript each frame, and `CSSTransitionAnimation`, which uses CSS transitions. The JavaScript path can interpolate SVG path data frame by frame, which is why shapes such as line paths morph smoothly. Treat these classes as internal building blocks and use the series props to control animation.

## 120: What does animationMatchBy control?

`animationMatchBy` decides how the old and new items of a series are paired when the data changes. The value `"index"` matches by array position, and `matchAppend` matches items sequentially, which suits data that only grows at the end. You can also pass a function that returns a key for each item, so the same logical item animates from its old position even when the array is reordered.

```tsx
import { Line, LineChart, matchAppend } from "recharts";

<LineChart width={480} height={260} data={liveFeed}>
  <Line dataKey="value" animationMatchBy={matchAppend} />
</LineChart>;
```

## 121: What is the AnimationItem type?

`AnimationItem` is a tagged union with three states: `matched`, which has both `prev` and `next` values and interpolates between them, `added`, which has only `next` and animates in, and `removed`, which has only `prev` and animates out. Custom `animationMatchBy` functions receive items in this form, so you can reason about how a point enters or leaves.

## 122: What does the Global object expose?

`Global` is an exported object with fields `devToolsEnabled` and `isSsr`. Recharts reads it to decide whether to attach developer tooling and whether it is running on the server. Treat it as internal: its fields are not part of the documented public API, and application code should not change them.

## 123: How does ResponsiveContainer measure its parent?

`ResponsiveContainer` uses a `ResizeObserver` on its parent, and it updates its child's width and height when the observed size changes. The `debounce` prop delays those updates, which reduces re-renders during a window drag. The `initialDimension` prop sets a size for the first render, which avoids a flash of zero-size content before the observer fires.

## 124: How do you avoid the flicker of ResponsiveContainer?

Give the parent a fixed height, pass `initialDimension` for the first paint, and set a `debounce` value such as 50 milliseconds if the parent resizes often. For a new layout, consider the `responsive` prop on the chart in Recharts 3, which uses CSS sizing instead of a measurement step, and removes the wrapper entirely.

## 125: How do you choose between ResponsiveContainer and the responsive prop?

`ResponsiveContainer` measures the parent in JavaScript and passes a numeric size to the chart, so its children always see pixel values. The `responsive` prop keeps the chart as an SVG that CSS scales, so it avoids an extra render pass. Choose `responsive` for new code on Recharts 3. Keep `ResponsiveContainer` when you rely on numeric width and height inside custom children, or when you are on Recharts 2.

## 126: How do you type a custom Bar shape in TypeScript?

Use the exported `BarShapeProps` type for the props a bar shape receives, and type the shape as a function of that type. This keeps `x`, `y`, `width`, `height` and `fill` checked at compile time. Use `BarRectangleItem` when you need the typed data row.

```tsx
import type { BarShapeProps } from "recharts";

export function OutlinedBar(props: BarShapeProps) {
  const { x, y, width, height, fill } = props;
  return (
    <rect
      x={x}
      y={y}
      width={width}
      height={height}
      fill={fill}
      stroke="#1e3a8a"
    />
  );
}
```

## 127: How do you type a Pie sector shape?

Use `PieSectorShapeProps` or `PieSectorDataItem` from `recharts`. A sector shape receives the sector geometry, such as `cx`, `cy`, `innerRadius` and `outerRadius`, plus the data for that slice. Use it as the `shape`, `activeShape` or `inactiveShape` value on `Pie`.

## 128: How do you build a typed reusable chart wrapper?

Use `ComponentProps` on a chart component, so the wrapper accepts the same props as the chart it wraps and adds its own. Make the data type generic if the wrapper is shared between screens. Keep the series list typed as data, and render series with `map`.

```tsx
import type { ComponentProps } from "react";
import { LineChart, Line, XAxis, YAxis, Tooltip } from "recharts";

type Series<T> = { key: keyof T & string; label: string; color: string };

type TrendProps<T extends Record<string, unknown>> = ComponentProps<
  typeof LineChart
> & {
  xKey: keyof T & string;
  series: Series<T>[];
  data: T[];
};

export function Trend<T extends Record<string, unknown>>({
  xKey,
  series,
  data,
  ...rest
}: TrendProps<T>) {
  return (
    <LineChart data={data} {...rest}>
      <XAxis dataKey={xKey as string} />
      <YAxis />
      <Tooltip />
      {series.map((s) => (
        <Line
          key={s.key}
          name={s.label}
          dataKey={s.key as string}
          stroke={s.color}
        />
      ))}
    </LineChart>
  );
}
```

## 129: How do you zoom into a range of a time series?

The zoom internals in Recharts 3 are not part of the documented public API, so a dependable approach is to keep a window in React state, filter the data to that window, and use `Brush` to change it. Pass the `startIndex` and `endIndex` from the `Brush` to your state, and recompute the visible rows. Keep the full dataset in memory and only slice the window for the chart.

## 130: What security issues apply to Recharts formatters and labels?

Recharts renders formatter output and label content as React nodes, which React escapes. Do not return raw HTML strings expecting them to render as markup, and do not place `dangerouslySetInnerHTML` inside custom tooltips, legends or labels. Treat chart titles and category names that come from users the same way as any other text on the page, because a crafted label is still just text when it goes through React.

## 131: What are the licensing considerations for Recharts?

Recharts is MIT licensed, so you can use it in commercial products with a copy of the licence notice. Check the license of the packages in your lock file before you ship, since a transitive dependency could carry different terms. Recharts is a community project, so check its release cadence and open issues before you adopt it for a long-lived product.

## 132: When would you pick another library over Recharts?

Recharts suits React dashboards with a few charts and moderate data. Choose Chart.js or Apache ECharts when you need canvas rendering for very large datasets, or many charts on one screen. Choose Visx when you want low-level D3 building blocks and full control of markup, and choose Nivo or MUI X Charts when you want a larger set of chart types with a design system. Pick the library after you list the data size, chart types and accessibility needs.

## 133: How do you test the visual output of a chart?

jsdom does not lay out SVG, so unit tests can check text and structure but not what the chart looks like. Use a browser test runner such as Playwright to load the page, wait for the chart's SVG, and take a screenshot to compare against a baseline. Keep the chart size fixed in tests so the screenshots stay stable.

## 134: Can Recharts render inside a React Server Component?

The chart components use state, effects and browser sizing, so they must run in a Client Component. Add `'use client'` at the top of the file that renders the chart. A Server Component can pass plain data to that client file, but it cannot pass functions such as `formatter` or custom `shape` components across the boundary.

## 135: How do you pass a formatter into a client chart from a server component?

You cannot serialise a function across the server and client boundary. Define the formatter in the client file, and pass only data or a string key from the server, such as a unit name, that the client maps to a function. This keeps the server and client code separate.

```tsx
"use client";

import { Tooltip } from "recharts";

const formatters = {
  visits: (value: unknown) => `${Number(value).toLocaleString("en-US")} visits`,
  revenue: (value: unknown) => `$${Number(value).toLocaleString("en-US")}`,
} as const;

export function MetricTooltip({ metric }: { metric: keyof typeof formatters }) {
  return <Tooltip formatter={formatters[metric]} />;
}
```

## 136: How does Recharts handle null values in a line or area?

Missing values appear as gaps by default. `connectNulls` joins the points on either side of a gap. The Recharts 3 migration guide notes that with `connectNulls`, `null` points in an Area are treated as zero, so check the chart after you upgrade if you use both props together. Prefer to fill or filter missing data in your own code when a zero would mislead the reader.

## 137: How do you handle a pie with many tiny slices?

Set `minAngle` on the `Pie` to give each non-zero slice a minimum angle, which keeps very small slices visible. Group the rest into an "Other" slice on the server or in a `useMemo` hook. Turn labels off for the small slices, or use `label` with a function that returns `null` below a threshold, so the labels do not overlap.

```tsx
<Pie
  data={data}
  dataKey="value"
  nameKey="name"
  minAngle={4}
  label={({ name, percent }) => ((percent ?? 0) > 0.05 ? name : null)}
/>
```

## 138: How do you use CSS variables for chart colours?

Use the `style` prop on a series, not the presentation attribute. For example, `style={{ stroke: 'var(--chart-1)' }}` works in every browser that supports custom properties, while `stroke="var(--chart-1)"` depends on how the browser parses presentation attributes. This lets a theme change the colour without re-rendering the chart.

## 139: How do you make a custom legend accessible?

Render the legend as a list of buttons or a `<ul>` with text labels, and set `aria-pressed` on toggle buttons that show or hide a series. Do not rely on colour alone: add a shape or a text state such as "hidden". Place the legend near the chart and keep its order the same as the series order.

## 140: What did Recharts 3 change in the Tooltip content prop type?

In Recharts 2 the `content` prop took `TooltipProps`. In Recharts 3 it takes `TooltipContentProps`, which carries the tooltip state, and the `label` type is `undefined | string | number`. Update the type of any custom tooltip component when you upgrade, and check that you read `label` and `payload` in the new shape.

## 141: What happened to activeIndex in Recharts 3?

The `activeIndex` prop was removed from components such as `Bar`, `Pie` and `Scatter`. It was used to force one item to look active, and Recharts 3 replaces that with tooltip-based approaches. Use `defaultIndex` on `Tooltip` for an initial selection, and `activeBar`, `activeShape` or `activeDot` to style the active item.

## 142: What changed for the Legend payload prop?

The internal `payload` prop of `Legend` was removed in Recharts 3. If your code read legend entries through that prop, read them from the `content` function, which receives the legend data, or use the hooks for chart state. Check any wrapper that forwarded `payload` by hand.

## 143: What changed for accessibilityLayer and onMouseMove?

`accessibilityLayer` now defaults to `true`, which makes charts focusable and keyboard navigable. Keyboard input no longer triggers `onMouseMove`, and keyboard events are no longer passed through that callback. If your code used `onMouseMove` to react to keyboard navigation, add a separate keyboard handler, and test with the arrow keys after you upgrade.

## 144: What changed for Pie blendStroke and Area animateNewValues?

The `blendStroke` prop on `Pie` was removed. Use `stroke="none"` on the pie to remove the outline. `animateNewValues` was removed from `Area` and `Funnel`. Delete it from your code, since the series animate by their own `animation` props now.

## 145: What changed for reference elements and ResponsiveContainer refs?

The `alwaysShow` prop was removed from reference elements, and `isFront` was removed from reference elements too. The `ref.current.current` pattern on `ResponsiveContainer` was removed, so read the ref once and use the element it points to. Check any code that relied on these internals.

## 146: What changed for YAxis order and CartesianGrid axis ids?

Multiple `YAxis` components render in alphabetical order of their `yAxisId` in Recharts 3, not in the order you wrote them. `CartesianGrid` gained `xAxisId` and `yAxisId` props. If a grid uses a non-default id that does not match an axis, its lines are not drawn, so set the ids explicitly when you use more than one axis.

## 147: How do you upgrade a Recharts 2 project to Recharts 3?

Upgrade React and TypeScript to the versions the migration guide lists, then upgrade `recharts` and run the TypeScript compiler to find changed types. Search the code for removed props, such as `activeIndex`, `animateNewValues`, `blendStroke` and `alwaysShow`, and for `CategoricalChartState`. Compare the charts with screenshots, because defaults such as `accessibilityLayer` and axis order change how they look and behave.

## 148: How do you migrate code that read CategoricalChartState from Customized?

`Customized` components in Recharts 3 no longer receive the internal state as extra props. Move the logic into a component that calls the hooks for the values it needs, such as `useActiveTooltipLabel`, `useXAxisScale` or `usePlotArea`. Pass only the props you control through `Customized`, and keep the state reading inside a hook.

## 149: How do you choose the right chart architecture for a 20-chart analytics dashboard?

Group the charts into data sources first, and fetch each source once in a shared hook with a cache. Give related charts a shared `syncId`, and use `memo` on wrappers that receive stable props. Keep each chart in a client component with a fixed parent height, and test accessibility with keyboard checks and a summary table. Measure the render time with the React profiler before you add more optimisation.

## 150: How would you explain the trade-offs of Recharts to a team?

Recharts gives you React components that render SVG, so charts fit the component model and are easy to customise with JSX and hooks. The cost is that every point is a DOM element, so very large series need downsampling or a canvas library. Its API is stable within Recharts 3, but the 2 to 3 changes mean you should read the migration guide before you upgrade. Recommend it for dashboards and product charts, and say when a different library fits better.
