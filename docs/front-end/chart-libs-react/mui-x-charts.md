# MUI X Charts Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 interview questions and answers about MUI X Charts: 50 easy, 50 moderate and 50 advanced. The answers target `@mui/x-charts` 9.20.0, with `@mui/x-charts-pro` and `@mui/x-charts-premium` 9.20.0, `@mui/material` 9.6.0 and React 19. Code uses TypeScript, React function components and hooks.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is MUI X Charts and how does it relate to Material UI?](#1-what-is-mui-x-charts-and-how-does-it-relate-to-material-ui)
- [2: What is the difference between the Community, Pro and Premium packages?](#2-what-is-the-difference-between-the-community-pro-and-premium-packages)
- [3: Which packages and peer dependencies do you install for MUI X Charts?](#3-which-packages-and-peer-dependencies-do-you-install-for-mui-x-charts)
- [4: How do you render a basic bar chart with BarChart?](#4-how-do-you-render-a-basic-bar-chart-with-barchart)
- [5: What does the height prop do, and is width required?](#5-what-does-the-height-prop-do-and-is-width-required)
- [6: How does a chart size itself when width is omitted?](#6-how-does-a-chart-size-itself-when-width-is-omitted)
- [7: Why can a responsive chart render nothing inside a parent with no height?](#7-why-can-a-responsive-chart-render-nothing-inside-a-parent-with-no-height)
- [8: What is the series prop and what does each series object need?](#8-what-is-the-series-prop-and-what-does-each-series-object-need)
- [9: How do you set the x axis categories with the xAxis data property?](#9-how-do-you-set-the-x-axis-categories-with-the-xaxis-data-property)
- [10: What is scaleType on an axis and which values are common?](#10-what-is-scaletype-on-an-axis-and-which-values-are-common)
- [11: How do you give a series a label that appears in the legend?](#11-how-do-you-give-a-series-a-label-that-appears-in-the-legend)
- [12: How do you change series colors with the colors prop?](#12-how-do-you-change-series-colors-with-the-colors-prop)
- [13: How do you show a legend and change its direction?](#13-how-do-you-show-a-legend-and-change-its-direction)
- [14: How do you hide the legend?](#14-how-do-you-hide-the-legend)
- [15: How do you create a line chart with LineChart?](#15-how-do-you-create-a-line-chart-with-linechart)
- [16: Are line chart marks visible by default and how do you change that?](#16-are-line-chart-marks-visible-by-default-and-how-do-you-change-that)
- [17: How do you create a pie chart with PieChart?](#17-how-do-you-create-a-pie-chart-with-piechart)
- [18: What is the data shape for pie chart series?](#18-what-is-the-data-shape-for-pie-chart-series)
- [19: How do you create a scatter chart with ScatterChart?](#19-how-do-you-create-a-scatter-chart-with-scatterchart)
- [20: What is SparkLineChart used for?](#20-what-is-sparklinechart-used-for)
- [21: How do you show a single value with the Gauge component?](#21-how-do-you-show-a-single-value-with-the-gauge-component)
- [22: What does the tooltip show by default?](#22-what-does-the-tooltip-show-by-default)
- [23: How do you turn the tooltip off?](#23-how-do-you-turn-the-tooltip-off)
- [24: What does the tooltip trigger option control?](#24-what-does-the-tooltip-trigger-option-control)
- [25: How do you format series values in the tooltip with valueFormatter?](#25-how-do-you-format-series-values-in-the-tooltip-with-valueformatter)
- [26: How do you stack bars with the stack property?](#26-how-do-you-stack-bars-with-the-stack-property)
- [27: How do you draw horizontal bars?](#27-how-do-you-draw-horizontal-bars)
- [28: How do you show horizontal or vertical grid lines?](#28-how-do-you-show-horizontal-or-vertical-grid-lines)
- [29: How do you hide an axis line or its tick marks?](#29-how-do-you-hide-an-axis-line-or-its-tick-marks)
- [30: How do you add a label to an axis?](#30-how-do-you-add-a-label-to-an-axis)
- [31: What does the margin prop do?](#31-what-does-the-margin-prop-do)
- [32: What is a reference line and how do you draw one with ChartsReferenceLine?](#32-what-is-a-reference-line-and-how-do-you-draw-one-with-chartsreferenceline)
- [33: How do you show value labels on bars?](#33-how-do-you-show-value-labels-on-bars)
- [34: How do you turn off the entry animation with skipAnimation?](#34-how-do-you-turn-off-the-entry-animation-with-skipanimation)
- [35: How do you plot dates on the x axis?](#35-how-do-you-plot-dates-on-the-x-axis)
- [36: What is the dataset prop and why use it?](#36-what-is-the-dataset-prop-and-why-use-it)
- [37: What is the difference between dataKey and data on a series?](#37-what-is-the-difference-between-datakey-and-data-on-a-series)
- [38: What is the sx prop on a chart?](#38-what-is-the-sx-prop-on-a-chart)
- [39: How do you import D3 scale functions for custom drawing?](#39-how-do-you-import-d3-scale-functions-for-custom-drawing)
- [40: How do you import chart components so the bundle stays small?](#40-how-do-you-import-chart-components-so-the-bundle-stays-small)
- [41: What are the main component families in MUI X Charts?](#41-what-are-the-main-component-families-in-mui-x-charts)
- [42: What is the difference between a self-contained chart and a composed chart?](#42-what-is-the-difference-between-a-self-contained-chart-and-a-composed-chart)
- [43: Do charts need a ThemeProvider?](#43-do-charts-need-a-themeprovider)
- [44: Where does the y axis appear and how do you move it?](#44-where-does-the-y-axis-appear-and-how-do-you-move-it)
- [45: How do you format axis tick labels?](#45-how-do-you-format-axis-tick-labels)
- [46: Are charts keyboard accessible by default?](#46-are-charts-keyboard-accessible-by-default)
- [47: What is a series id and why must it be unique?](#47-what-is-a-series-id-and-why-must-it-be-unique)
- [48: Does MUI X Charts render with canvas or SVG?](#48-does-mui-x-charts-render-with-canvas-or-svg)
- [49: What is the difference between the xAxis and yAxis props?](#49-what-is-the-difference-between-the-xaxis-and-yaxis-props)
- [50: Do you need a license key to use the Community charts?](#50-do-you-need-a-license-key-to-use-the-community-charts)

### Moderate Questions (51-100)

- [51: How do you control the highlighted item with highlightedItem and onHighlightChange?](#51-how-do-you-control-the-highlighted-item-with-highlighteditem-and-onhighlightchange)
- [52: What does highlightScope control, and what values does it take?](#52-what-does-highlightscope-control-and-what-values-does-it-take)
- [53: How do you highlight a whole x position with ChartsAxisHighlight?](#53-how-do-you-highlight-a-whole-x-position-with-chartsaxishighlight)
- [54: How do you keep highlights in sync across two charts?](#54-how-do-you-keep-highlights-in-sync-across-two-charts)
- [55: How do you sort values in an axis tooltip with sort?](#55-how-do-you-sort-values-in-an-axis-tooltip-with-sort)
- [56: How do you hide some series from the tooltip?](#56-how-do-you-hide-some-series-from-the-tooltip)
- [57: How do you position the tooltip with anchor and render it in another element with container?](#57-how-do-you-position-the-tooltip-with-anchor-and-render-it-in-another-element-with-container)
- [58: How do you replace the default tooltip with your own component through slots?](#58-how-do-you-replace-the-default-tooltip-with-your-own-component-through-slots)
- [59: How do you style tooltip elements with chartsTooltipClasses?](#59-how-do-you-style-tooltip-elements-with-chartstooltipclasses)
- [60: What changed for the tooltip DOM in v9 and what does it affect in tests?](#60-what-changed-for-the-tooltip-dom-in-v9-and-what-does-it-affect-in-tests)
- [61: How do you build a custom legend with useLegend?](#61-how-do-you-build-a-custom-legend-with-uselegend)
- [62: How do you read series data in a custom component with useSeries?](#62-how-do-you-read-series-data-in-a-custom-component-with-useseries)
- [63: How do you read the drawing area size with useDrawingArea?](#63-how-do-you-read-the-drawing-area-size-with-usedrawingarea)
- [64: How do you place a custom SVG element with useXScale and useYScale?](#64-how-do-you-place-a-custom-svg-element-with-usexscale-and-useyscale)
- [65: How do you use a dataset with a stacked bar chart?](#65-how-do-you-use-a-dataset-with-a-stacked-bar-chart)
- [66: How do you transform dataset values with valueGetter?](#66-how-do-you-transform-dataset-values-with-valuegetter)
- [67: How do you pass multiple fields to a scatter series with datasetKeys?](#67-how-do-you-pass-multiple-fields-to-a-scatter-series-with-datasetkeys)
- [68: How do you color a bar differently when its value passes a threshold?](#68-how-do-you-color-a-bar-differently-when-its-value-passes-a-threshold)
- [69: How do you set series colors from a callback?](#69-how-do-you-set-series-colors-from-a-callback)
- [70: How do you style grid lines and axis lines with sx and class names?](#70-how-do-you-style-grid-lines-and-axis-lines-with-sx-and-class-names)
- [71: How do you add a gradient or pattern fill to a series?](#71-how-do-you-add-a-gradient-or-pattern-fill-to-a-series)
- [72: What is the chart overlay and how do you replace it with custom content?](#72-what-is-the-chart-overlay-and-how-do-you-replace-it-with-custom-content)
- [73: How do you control tick density with tickInterval and tickLabelStyle?](#73-how-do-you-control-tick-density-with-tickinterval-and-ticklabelstyle)
- [74: How do you add a secondary y axis for a different unit?](#74-how-do-you-add-a-secondary-y-axis-for-a-different-unit)
- [75: How do you localize chart text with ChartsLocalizationProvider?](#75-how-do-you-localize-chart-text-with-chartslocalizationprovider)
- [76: How do you set a right-to-left layout for charts?](#76-how-do-you-set-a-right-to-left-layout-for-charts)
- [77: What is the ChartsWrapper component for?](#77-what-is-the-chartswrapper-component-for)
- [78: How do you compose a bar and a line chart on one plot?](#78-how-do-you-compose-a-bar-and-a-line-chart-on-one-plot)
- [79: How do you use ChartsDataProvider and ChartsSurface for a custom layout?](#79-how-do-you-use-chartsdataprovider-and-chartssurface-for-a-custom-layout)
- [80: What is ChartsLayerContainer and what does layering mean?](#80-what-is-chartslayercontainer-and-what-does-layering-mean)
- [81: What are the plot components and which ones exist?](#81-what-are-the-plot-components-and-which-ones-exist)
- [82: How do you add a ChartsLegend to a composed chart?](#82-how-do-you-add-a-chartslegend-to-a-composed-chart)
- [83: How do you use ChartsXAxis and ChartsYAxis with axisId in composition?](#83-how-do-you-use-chartsxaxis-and-chartsyaxis-with-axisid-in-composition)
- [84: How do you respond to a click on a bar with onItemClick?](#84-how-do-you-respond-to-a-click-on-a-bar-with-onitemclick)
- [85: How do you use the renderer prop for bars with many items?](#85-how-do-you-use-the-renderer-prop-for-bars-with-many-items)
- [86: How do you keep chart props stable with useMemo to avoid re-renders?](#86-how-do-you-keep-chart-props-stable-with-usememo-to-avoid-re-renders)
- [87: How do you use ChartsTooltip inside a composed chart?](#87-how-do-you-use-chartstooltip-inside-a-composed-chart)
- [88: How do you disable keyboard navigation for all charts with theme default props?](#88-how-do-you-disable-keyboard-navigation-for-all-charts-with-theme-default-props)
- [89: How do you start keyboard navigation from a clicked item?](#89-how-do-you-start-keyboard-navigation-from-a-clicked-item)
- [90: What accessibility guidelines apply to chart colors and motion?](#90-what-accessibility-guidelines-apply-to-chart-colors-and-motion)
- [91: How do series shapes help color-blind readers?](#91-how-do-series-shapes-help-color-blind-readers)
- [92: What is the Native Color option and what does it need?](#92-what-is-the-native-color-option-and-what-does-it-need)
- [93: How do you customize chart components with themeAugmentation and styleOverrides?](#93-how-do-you-customize-chart-components-with-themeaugmentation-and-styleoverrides)
- [94: How do you set default props for all charts with the MuiChartsDataProvider theme key?](#94-how-do-you-set-default-props-for-all-charts-with-the-muichartsdataprovider-theme-key)
- [95: How do you make chart colors follow dark mode?](#95-how-do-you-make-chart-colors-follow-dark-mode)
- [96: How do you test a chart component with Testing Library?](#96-how-do-you-test-a-chart-component-with-testing-library)
- [97: How do you test a custom tooltip?](#97-how-do-you-test-a-custom-tooltip)
- [98: How do you deal with ResizeObserver in jsdom tests?](#98-how-do-you-deal-with-resizeobserver-in-jsdom-tests)
- [99: How do you snapshot test a chart without flaky output?](#99-how-do-you-snapshot-test-a-chart-without-flaky-output)
- [100: How do you test highlight behavior?](#100-how-do-you-test-highlight-behavior)

### Advanced Questions (101-150)

- [101: How do you enable zoom and pan on an axis?](#101-how-do-you-enable-zoom-and-pan-on-an-axis)
- [102: What zoom interactions can you configure, and what are key modifiers and pointer modes?](#102-what-zoom-interactions-can-you-configure-and-what-are-key-modifiers-and-pointer-modes)
- [103: How do you keep zoom in sync across charts?](#103-how-do-you-keep-zoom-in-sync-across-charts)
- [104: How do you control zoom from outside the chart with external zoom management?](#104-how-do-you-control-zoom-from-outside-the-chart-with-external-zoom-management)
- [105: How does zoom filtering change the data drawn?](#105-how-does-zoom-filtering-change-the-data-drawn)
- [106: How do you add and configure the zoom slider?](#106-how-do-you-add-and-configure-the-zoom-slider)
- [107: How do you export a chart as an image or print it with the Pro toolbar?](#107-how-do-you-export-a-chart-as-an-image-or-print-it-with-the-pro-toolbar)
- [108: How do you customize image export formats with imageExportOptions?](#108-how-do-you-customize-image-export-formats-with-imageexportoptions)
- [109: How do you add styles before export and hide elements from export?](#109-how-do-you-add-styles-before-export-and-hide-elements-from-export)
- [110: How do you export a chart to Excel with the Premium plugin?](#110-how-do-you-export-a-chart-to-excel-with-the-premium-plugin)
- [111: How do you add a custom element to the chart toolbar?](#111-how-do-you-add-a-custom-element-to-the-chart-toolbar)
- [112: How do you configure a Content Security Policy for chart exports?](#112-how-do-you-configure-a-content-security-policy-for-chart-exports)
- [113: What does sampling do in Pro and when should you use it?](#113-what-does-sampling-do-in-pro-and-when-should-you-use-it)
- [114: How do you choose between svg-batch rendering and sampling?](#114-how-do-you-choose-between-svg-batch-rendering-and-sampling)
- [115: What does the WebGL renderer trade away?](#115-what-does-the-webgl-renderer-trade-away)
- [116: Which chart types support the WebGL renderer?](#116-which-chart-types-support-the-webgl-renderer)
- [117: How do you build a heatmap with HeatmapPremium?](#117-how-do-you-build-a-heatmap-with-heatmappremium)
- [118: When would you use a Sankey chart, and what does the component need?](#118-when-would-you-use-a-sankey-chart-and-what-does-the-component-need)
- [119: When would you use a funnel chart?](#119-when-would-you-use-a-funnel-chart)
- [120: How do you build a candlestick chart with CandlestickChart?](#120-how-do-you-build-a-candlestick-chart-with-candlestickchart)
- [121: How do you build a range bar chart?](#121-how-do-you-build-a-range-bar-chart)
- [122: What is the difference between BarChartPro and BarChartPremium?](#122-what-is-the-difference-between-barchartpro-and-barchartpremium)
- [123: How do you set the license key?](#123-how-do-you-set-the-license-key)
- [124: What does the watermark on a Pro or Premium chart mean?](#124-what-does-the-watermark-on-a-pro-or-premium-chart-mean)
- [125: What happens when you use a Pro feature with a Premium key, or the wrong plan?](#125-what-happens-when-you-use-a-pro-feature-with-a-premium-key-or-the-wrong-plan)
- [126: How do you migrate from ResponsiveChartContainer?](#126-how-do-you-migrate-from-responsivechartcontainer)
- [127: What names changed from ChartContainer to ChartsContainer in v9?](#127-what-names-changed-from-chartcontainer-to-chartscontainer-in-v9)
- [128: How do you run the codemod for the charts migration?](#128-how-do-you-run-the-codemod-for-the-charts-migration)
- [129: Why did the tooltip move into the chart container and how do you update selectors?](#129-why-did-the-tooltip-move-into-the-chart-container-and-how-do-you-update-selectors)
- [130: How do you migrate useItemHighlighted to useItemHighlightState?](#130-how-do-you-migrate-useitemhighlighted-to-useitemhighlightstate)
- [131: How do you migrate useAxisTooltip to useAxesTooltip?](#131-how-do-you-migrate-useaxistooltip-to-useaxestooltip)
- [132: How do you migrate a CSS selector for a series from data-series-id to data-series?](#132-how-do-you-migrate-a-css-selector-for-a-series-from-data-series-id-to-data-series)
- [133: What changed for the Heatmap legend default in v9?](#133-what-changed-for-the-heatmap-legend-default-in-v9)
- [134: What did v7 change about axes on the Pie chart?](#134-what-did-v7-change-about-axes-on-the-pie-chart)
- [135: What did v7 change about the legend?](#135-what-did-v7-change-about-the-legend)
- [136: Which experimental props were removed in v7?](#136-which-experimental-props-were-removed-in-v7)
- [137: What must a project upgrade before it can use charts v9?](#137-what-must-a-project-upgrade-before-it-can-use-charts-v9)
- [138: Why must chart hooks run inside a chart context, and where may a component that calls them sit?](#138-why-must-chart-hooks-run-inside-a-chart-context-and-where-may-a-component-that-calls-them-sit)
- [139: How do you read the axis configuration in a custom component?](#139-how-do-you-read-the-axis-configuration-in-a-custom-component)
- [140: How do you import the Pro hooks?](#140-how-do-you-import-the-pro-hooks)
- [141: How do you compose a Premium chart with ChartsContainerPremium?](#141-how-do-you-compose-a-premium-chart-with-chartscontainerpremium)
- [142: What does useChartsLocalization give a custom component?](#142-what-does-usechartslocalization-give-a-custom-component)
- [143: How do you avoid repeated work with dataset value getters on large arrays?](#143-how-do-you-avoid-repeated-work-with-dataset-value-getters-on-large-arrays)
- [144: How do you combine svg-batch rendering and skipAnimation for a large dashboard?](#144-how-do-you-combine-svg-batch-rendering-and-skipanimation-for-a-large-dashboard)
- [145: How do you render user-provided text in tooltips and labels safely?](#145-how-do-you-render-user-provided-text-in-tooltips-and-labels-safely)
- [146: How do you handle untrusted numeric data before it reaches a chart?](#146-how-do-you-handle-untrusted-numeric-data-before-it-reaches-a-chart)
- [147: When should you choose MUI X Charts over another charting library?](#147-when-should-you-choose-mui-x-charts-over-another-charting-library)
- [148: How do you keep chart text readable in high-contrast mode?](#148-how-do-you-keep-chart-text-readable-in-high-contrast-mode)
- [149: How do you debug a series that does not appear?](#149-how-do-you-debug-a-series-that-does-not-appear)
- [150: What should you check when upgrading charts across major versions?](#150-what-should-you-check-when-upgrading-charts-across-major-versions)

---

# Easy Questions (1-50)

## 1: What is MUI X Charts and how does it relate to Material UI?

MUI X Charts is a React chart library from MUI that ships as the `@mui/x-charts` package. It is part of MUI X, the set of advanced components that sits next to Material UI (`@mui/material`). The charts use the Material UI theme and styling system, so colors, typography and `sx` overrides follow the same rules as the rest of a Material UI app. It renders SVG by default, and it bundles the D3 modules it needs through the internal `@mui/x-charts-vendor` package.

## 2: What is the difference between the Community, Pro and Premium packages?

`@mui/x-charts` is the Community package and is MIT licensed. `@mui/x-charts-pro` adds features such as zoom and pan, image and print export, and sampling, plus Pro chart components such as `BarChartPro` and `LineChartPro`. `@mui/x-charts-premium` adds the Premium features, including Excel export, the WebGL renderer, and components such as `CandlestickChart`, `SankeyChart`, `FunnelChart`, `Map` and `HeatmapPremium`. Pro and Premium need a commercial license key. The Pro and Premium components extend the Community components, and each package needs a license that covers it.

## 3: Which packages and peer dependencies do you install for MUI X Charts?

The Community package needs Material UI, Emotion and React. The Pro and Premium packages need the same peers.

```bash
npm install @mui/x-charts @mui/material @emotion/react @emotion/styled
```

The peer range for React is 17, 18 or 19, and the peer range for `@mui/material` is `^7.3.0 || ^9.0.0`. Versions 5 and 6 of Material UI are not supported. The Pro and Premium packages also need a valid license key, and without one the chart shows a watermark.

## 4: How do you render a basic bar chart with BarChart?

Import `BarChart` from its subpath, then pass `xAxis`, `series` and a `height`. The `series` prop is required, and each series needs a `data` array.

```tsx
import { BarChart } from "@mui/x-charts/BarChart";

export default function MonthlySales() {
  return (
    <BarChart
      xAxis={[{ data: ["Jan", "Feb", "Mar"], scaleType: "band" }]}
      series={[{ data: [12, 19, 7], label: "Units sold" }]}
      height={300}
    />
  );
}
```

## 5: What does the height prop do, and is width required?

`height` is a number of pixels and is the main sizing prop you should always set. `width` is optional. When you omit it, the chart measures its parent and fills the available width. Setting both gives a fixed size that does not change when the layout changes.

## 6: How does a chart size itself when width is omitted?

The chart is responsive by default. It reads the dimensions of its parent element and resizes when that element changes size. The parent must have an intrinsic width (and height, if you omit `height`), because the chart derives its size from the parent and does not size the parent for you.

## 7: Why can a responsive chart render nothing inside a parent with no height?

A responsive chart measures its container. If the container's height depends on its content and has no fixed height, the measured height is zero and nothing is drawn. The fix is to give the parent a height, for example a `Box` with `sx={{ height: 400 }}`, or to pass an explicit `height` to the chart.

```tsx
import Box from "@mui/material/Box";
import { LineChart } from "@mui/x-charts/LineChart";

export default function Trend() {
  return (
    <Box sx={{ width: "100%", height: 400 }}>
      <LineChart
        xAxis={[{ data: [1, 2, 3, 4] }]}
        series={[{ data: [3, 5, 4, 6] }]}
      />
    </Box>
  );
}
```

## 8: What is the series prop and what does each series object need?

`series` is an array of objects, one per series drawn on the chart. Each object holds the values in `data`, plus optional settings such as `label`, `color`, `stack` and `id`. The shape of each object depends on the chart type, since a bar series uses `data` values and a scatter series uses points with `x` and `y`. Pass a stable array reference so the chart does not recompute its state on every render.

## 9: How do you set the x axis categories with the xAxis data property?

The `xAxis` prop takes an array of axis configuration objects. For a category axis, set `data` to the labels and `scaleType` to `'band'`. Each bar in the series then maps to one label by index, so the `data` array of the series should have the same length as the axis `data`.

## 10: What is scaleType on an axis and which values are common?

`scaleType` selects the D3-based scale that maps data values to pixels. `'band'` is used for categories, such as months or product names, and `'linear'` is used for numbers. A time series usually uses `'time'` with `Date` objects. Choosing the wrong scale gives the wrong layout, so a category axis with numeric labels should still use `'band'` if each label is a discrete category.

## 11: How do you give a series a label that appears in the legend?

Set `label` on the series object. The legend and the tooltip both read that label, so a series without a label shows an empty name in those places.

```tsx
const series = [
  { data: [10, 14, 9], label: "Mobile" },
  { data: [7, 11, 13], label: "Desktop" },
];
```

## 12: How do you change series colors with the colors prop?

The `colors` prop on a chart takes an array of color strings, and the series use them in order. For one specific series, set `color` on that series object, which overrides the palette for that series only. Keep the colors in a constant outside the component so the reference stays stable across renders.

```tsx
const colors = ["#1976d2", "#ed6c02"];

<BarChart
  colors={colors}
  xAxis={[{ data: ["A", "B"], scaleType: "band" }]}
  series={[{ data: [1, 2] }, { data: [3, 4] }]}
  height={300}
/>;
```

## 13: How do you show a legend and change its direction?

The legend is shown by default when series have labels. When you compose a chart yourself, the `ChartsLegend` component takes a `direction` prop to lay items out in a row or a column. The legend is rendered as an HTML element, so normal CSS and Material UI styling apply to it.

## 14: How do you hide the legend?

Pass `hideLegend` to the chart. This replaces the older `slotProps.legend.hidden` option, which was removed in favor of the `hideLegend` prop, so older code might still use the old option.

```tsx
<BarChart
  hideLegend
  xAxis={[{ data: ["A"], scaleType: "band" }]}
  series={[{ data: [1] }]}
  height={200}
/>
```

## 15: How do you create a line chart with LineChart?

Import `LineChart` from `@mui/x-charts/LineChart`. It takes the same `xAxis`, `yAxis`, `series` and `height` props as the other cartesian charts. A line series draws a path through the values, and the x axis data gives the horizontal positions.

```tsx
import { LineChart } from "@mui/x-charts/LineChart";

export default function Visitors() {
  return (
    <LineChart
      xAxis={[{ data: ["2021", "2022", "2023", "2024"], scaleType: "band" }]}
      series={[{ data: [120, 180, 170, 240], label: "Visitors" }]}
      height={300}
    />
  );
}
```

## 16: Are line chart marks visible by default and how do you change that?

In v9, marks on line series are hidden by default. Before v9 they were shown. To show them on a series, set `showMark` to `true` on that series. The migration guide lists this change as one of the defaults that changed in v9, so a project that upgraded from v8 and expected markers needs to add the option back.

## 17: How do you create a pie chart with PieChart?

Import `PieChart` from `@mui/x-charts/PieChart`. Its `series` prop takes an array with one object, and that object's `data` is an array of slices. Each slice needs an `id` and a `value`, and it can have a `label`.

```tsx
import { PieChart } from "@mui/x-charts/PieChart";

export default function Share() {
  return (
    <PieChart
      series={[
        {
          data: [
            { id: "a", value: 10, label: "Alpha" },
            { id: "b", value: 15, label: "Beta" },
          ],
        },
      ]}
      width={260}
      height={200}
    />
  );
}
```

## 18: What is the data shape for pie chart series?

Pie data is a list of slices and not a list of numbers. Each slice is an object with `id` (unique within the series), `value` (the number that sets the angle) and an optional `label`. The slice `id` identifies the item in highlights and in the `onItemClick` payload, so keep it stable when data is refreshed.

## 19: How do you create a scatter chart with ScatterChart?

Import `ScatterChart` from `@mui/x-charts/ScatterChart`. Each point in the series `data` is an object with `x`, `y` and `id`. The axes are both numeric, so set `scaleType: 'linear'` on the axes when you need explicit control.

```tsx
import { ScatterChart } from "@mui/x-charts/ScatterChart";

export default function Heights() {
  return (
    <ScatterChart
      height={300}
      series={[
        {
          label: "Samples",
          data: [
            { id: 0, x: 1.2, y: 3.4 },
            { id: 1, x: 2.1, y: 2.9 },
            { id: 2, x: 3.3, y: 5.0 },
          ],
        },
      ]}
    />
  );
}
```

## 20: What is SparkLineChart used for?

`SparkLineChart` is a compact chart with no axes or labels, used to show a trend inside a table cell, a card or a sentence. It takes a `data` array and a small `height`. Use it when space is tight and the trend matters more than the exact values, and use a full line or bar chart when readers need axes and a tooltip.

## 21: How do you show a single value with the Gauge component?

`Gauge` is a radial chart for one value, such as a percentage of a target. Import it from `@mui/x-charts/Gauge` and pass the value in `value`. The component draws its own arc and text, so it needs a size through `width` and `height`, or a responsive parent.

```tsx
import { Gauge } from "@mui/x-charts/Gauge";

export default function Completion() {
  return <Gauge value={72} width={200} height={160} />;
}
```

## 22: What does the tooltip show by default?

By default the tooltip is shown for the axis, which means it lists the values of every series at the x position under the pointer. That is the default trigger for cartesian charts. The tooltip is part of the chart and needs no extra import when you use a self-contained chart component.

## 23: How do you turn the tooltip off?

Set the tooltip trigger to `'none'` through `slotProps.tooltip`. The tooltip is still in the DOM, but it does not show for pointer events.

```tsx
<BarChart
  slotProps={{ tooltip: { trigger: "none" } }}
  xAxis={[{ data: ["A", "B"], scaleType: "band" }]}
  series={[{ data: [4, 9] }]}
  height={300}
/>
```

## 24: What does the tooltip trigger option control?

The trigger chooses what the tooltip is attached to. `'axis'` shows all series values at the hovered x position, and `'item'` shows only the item under the pointer. `'none'` disables the tooltip. The option is passed as `slotProps.tooltip.trigger`, and the values are the same across the cartesian charts.

## 25: How do you format series values in the tooltip with valueFormatter?

Set `valueFormatter` on the series. It receives the raw value and returns what the tooltip shows. The same formatter is used anywhere the series value is displayed, so one function covers the tooltip and the legend where they apply.

```tsx
const currency = new Intl.NumberFormat("en-US", {
  style: "currency",
  currency: "USD",
});

<LineChart
  xAxis={[{ data: ["Jan", "Feb", "Mar"], scaleType: "band" }]}
  series={[
    {
      data: [120, 90, 150],
      label: "Revenue",
      valueFormatter: (value) => (value == null ? "" : currency.format(value)),
    },
  ]}
  height={300}
/>;
```

## 26: How do you stack bars with the stack property?

Give the series that should stack together the same `stack` string. Each series in that group is added on top of the previous one at each x position, so the total height is the sum. Series without a `stack` value are drawn side by side.

```tsx
<BarChart
  xAxis={[{ data: ["Q1", "Q2"], scaleType: "band" }]}
  series={[
    { data: [4, 6], stack: "total", label: "Email" },
    { data: [3, 2], stack: "total", label: "Ads" },
  ]}
  height={300}
/>
```

## 27: How do you draw horizontal bars?

Set `layout="horizontal"` on the `BarChart`. The category axis then moves to the vertical side, so the category labels go on the y axis and the values run along the x axis. Put the categories on `yAxis` with `scaleType: 'band'`, because the band axis is always the category axis.

```tsx
<BarChart
  layout="horizontal"
  yAxis={[{ data: ["Chrome", "Safari", "Firefox"], scaleType: "band" }]}
  series={[{ data: [62, 19, 7] }]}
  height={300}
/>
```

## 28: How do you show horizontal or vertical grid lines?

Pass a `grid` object to the chart. Set `horizontal: true` for lines across the plot and `vertical: true` for lines running up and down. Both are off unless you enable them.

```tsx
<LineChart
  grid={{ horizontal: true }}
  xAxis={[{ data: [1, 2, 3] }]}
  series={[{ data: [2, 5, 3] }]}
  height={300}
/>
```

## 29: How do you hide an axis line or its tick marks?

Set `disableLine: true` to hide the axis line and `disableTicks: true` to hide the tick marks on that axis. Both options are part of the axis configuration, so they go inside the object in `xAxis` or `yAxis`.

```tsx
<BarChart
  xAxis={[{ data: ["A", "B"], scaleType: "band", disableTicks: true }]}
  series={[{ data: [3, 5] }]}
  height={300}
/>
```

## 30: How do you add a label to an axis?

Set `label` on the axis configuration object. The label is drawn next to the axis and is independent of the tick labels. Use the axis `valueFormatter` for the tick labels themselves and the `label` for the axis title.

```tsx
<LineChart
  xAxis={[{ data: [1, 2, 3], label: "Week" }]}
  yAxis={[{ label: "Orders" }]}
  series={[{ data: [4, 8, 6] }]}
  height={300}
/>
```

## 31: What does the margin prop do?

`margin` sets the space between the outer edge of the chart and the drawing area, in pixels. It is where axis labels and legends have room to render. Pass an object with `top`, `right`, `bottom` or `left`. Define the object outside the component or memoize it, because an inline object is a new reference on every render.

## 32: What is a reference line and how do you draw one with ChartsReferenceLine?

A reference line marks a fixed value, such as a target or a threshold. `ChartsReferenceLine` is a composable component, so it goes inside a chart built with `ChartsContainer`, not inside a self-contained chart. Pass `y` for a horizontal line or `x` for a vertical line, and a `label` for the text.

```tsx
import { ChartsContainer } from "@mui/x-charts/ChartsContainer";
import { BarPlot } from "@mui/x-charts/BarChart";
import { ChartsReferenceLine } from "@mui/x-charts/ChartsReferenceLine";
import { ChartsXAxis } from "@mui/x-charts/ChartsXAxis";
import { ChartsYAxis } from "@mui/x-charts/ChartsYAxis";

export default function Target() {
  return (
    <ChartsContainer
      height={300}
      series={[{ type: "bar", data: [40, 62, 55] }]}
      xAxis={[{ id: "x", data: ["A", "B", "C"], scaleType: "band" }]}
      yAxis={[{ id: "y" }]}
    >
      <BarPlot />
      <ChartsReferenceLine y={50} label="Target" />
      <ChartsXAxis axisId="x" />
      <ChartsYAxis axisId="y" />
    </ChartsContainer>
  );
}
```

## 33: How do you show value labels on bars?

Set `barLabel` on the bar series. The label is drawn on each bar, and `barLabelPlacement` controls where it sits relative to the bar. Keep the label short, because long text on narrow bars overlaps the neighbors.

## 34: How do you turn off the entry animation with skipAnimation?

Pass `skipAnimation` to the chart to draw the first render without the transition. This is useful in tests, in screenshots, and in dashboards where the data refreshes often and the animation would distract. Charts animate by default.

## 35: How do you plot dates on the x axis?

Use a `time` scale and pass `Date` objects in the axis data. The tick labels come from the axis `valueFormatter`, so format the dates there instead of in the data.

```tsx
const days = [new Date(2026, 0, 1), new Date(2026, 0, 2), new Date(2026, 0, 3)];

<LineChart
  xAxis={[
    {
      data: days,
      scaleType: "time",
      valueFormatter: (date: Date) =>
        date.toLocaleDateString("en-US", { month: "short", day: "numeric" }),
    },
  ]}
  series={[{ data: [10, 14, 11] }]}
  height={300}
/>;
```

## 36: What is the dataset prop and why use it?

The `dataset` prop takes one array of objects that several series and axes read from by key. Instead of building a separate `data` array per series, each series sets a `dataKey` that names a field in the dataset. This keeps one source of truth, so updating one array updates everything that reads from it.

```tsx
const dataset = [
  { month: "Jan", london: 59, paris: 57 },
  { month: "Feb", london: 50, paris: 52 },
];

<BarChart
  dataset={dataset}
  xAxis={[{ dataKey: "month", scaleType: "band" }]}
  series={[
    { dataKey: "london", label: "London" },
    { dataKey: "paris", label: "Paris" },
  ]}
  height={300}
/>;
```

## 37: What is the difference between dataKey and data on a series?

`data` is a direct array of values that belongs to one series or axis. `dataKey` is a field name that is looked up in the `dataset` array. Use `data` for small, self-contained charts, and use `dataKey` with `dataset` when several series come from the same rows.

## 38: What is the sx prop on a chart?

`sx` is the Material UI style prop, and the chart accepts it on the root element. It can change the chart's styles, such as the text color or the tooltip, and it can target chart elements with the class names exported by the library. Use a function form, `sx={(theme) => ({...})}`, when the style depends on the theme.

## 39: How do you import D3 scale functions for custom drawing?

The package vendors the D3 modules it needs, so you can import them from `@mui/x-charts-vendor` without installing D3 yourself. This keeps the scale math identical to what the chart uses, which matters when you draw custom SVG on top of it.

```tsx
import { scaleLinear } from "@mui/x-charts-vendor/d3-scale";

const toPixel = scaleLinear().domain([0, 100]).range([0, 400]);
```

## 40: How do you import chart components so the bundle stays small?

Import each component from its own subpath, such as `@mui/x-charts/BarChart` or `@mui/x-charts/LineChart`. The package exposes one entry per chart type, so a bundler can leave out the charts you do not use. Importing everything from the package root is convenient, but it makes tree shaking harder to rely on.

## 41: What are the main component families in MUI X Charts?

There are self-contained chart components such as `BarChart`, `LineChart`, `PieChart`, `ScatterChart`, `SparkLineChart` and `Gauge`. There are composable building blocks such as `ChartsContainer`, `BarPlot`, `LinePlot`, `ChartsXAxis`, `ChartsYAxis` and `ChartsTooltip`. There are hooks for reading chart state, such as `useSeries`, `useLegend` and `useDrawingArea`, and the Pro and Premium packages add their own variants of the same pieces.

## 42: What is the difference between a self-contained chart and a composed chart?

A self-contained chart, such as `BarChart`, is one component that renders the axes, plots, tooltip and legend from props. A composed chart is built from separate parts inside `ChartsContainer`, so you choose each plot and axis and place them in any order. Start with the self-contained component, and compose only when a single chart needs two plot types, a custom layer or a custom layout.

## 43: Do charts need a ThemeProvider?

Charts read the Material UI theme, so they work without a provider by using the default theme. Wrap the app or a subtree in `ThemeProvider` when you need to change the palette, typography, or the chart style overrides. The same theme then styles the charts and the rest of the Material UI components on the page.

## 44: Where does the y axis appear and how do you move it?

Each axis has a `position` option. The y axis defaults to the left side, and you can set `position: 'right'` to move it, for example when you add a second y axis for a different unit. The x axis takes `'top'` or `'bottom'`, and this replaces the older `topAxis`, `rightAxis`, `bottomAxis` and `leftAxis` props from v7.

## 45: How do you format axis tick labels?

Set `valueFormatter` on the axis. It receives the tick value and returns the label. This is separate from the series formatter, which only affects values in the tooltip and legend.

```tsx
<LineChart
  yAxis={[{ valueFormatter: (value: number) => `${value / 1000}k` }]}
  xAxis={[{ data: [1, 2, 3] }]}
  series={[{ data: [2000, 5000, 3000] }]}
  height={300}
/>
```

## 46: Are charts keyboard accessible by default?

Yes. Keyboard navigation is enabled on every chart, so a user can focus the chart and move between items with the arrow keys. You can turn it off for one chart with `disableKeyboardNavigation`, or for all charts with a theme default prop. Keep it on unless the chart is purely decorative.

## 47: What is a series id and why must it be unique?

Each series can have an `id`. The chart uses the id to identify the series in highlights, tooltips and CSS selectors, so two series with the same id collide and one of them can be selected by mistake. Set your own id when you need to refer to a series from outside the chart, for example in a custom legend or a highlight control.

## 48: Does MUI X Charts render with canvas or SVG?

The charts render with SVG by default. Each bar, line, and tick is an SVG element, which makes the output styleable with CSS and inspectable in the DOM. For very large data, the Bar and Scatter components also accept a renderer option, and the Premium WebGL renderer draws to a canvas. That is covered in the performance questions later in this file.

## 49: What is the difference between the xAxis and yAxis props?

Both take an array of axis configuration objects. The first object in `xAxis` is the default horizontal axis, and the first object in `yAxis` is the default vertical axis. A series points at a specific axis by `xAxisId` or `yAxisId`, and an axis without an id gets a default one. Use more than one entry when you need a second axis on the same side.

## 50: Do you need a license key to use the Community charts?

No. `@mui/x-charts` is MIT licensed and works without a key. Pro and Premium features need a commercial license, and the license key is only needed when you install those packages. The official licensing page describes the Community components as MIT licensed and the Pro and Premium features as commercial.

# Moderate Questions (51-100)

## 51: How do you control the highlighted item with highlightedItem and onHighlightChange?

`highlightedItem` sets which item is highlighted from outside the chart, and `onHighlightChange` reports when the user's pointer or keyboard changes the highlight. Together they make the chart controlled. The value is an object with a `seriesId` and a `dataIndex`, or `null` for no highlight. Use the state from a parent component when a list or a filter must highlight the same item as the chart.

```tsx
import * as React from "react";
import { BarChart } from "@mui/x-charts/BarChart";
import type { HighlightItemIdentifier } from "@mui/x-charts/models";

export default function Linked() {
  const [highlighted, setHighlighted] =
    React.useState<HighlightItemIdentifier<"bar"> | null>(null);

  return (
    <BarChart
      xAxis={[{ data: ["A", "B", "C"], scaleType: "band" }]}
      series={[{ id: "sales", data: [4, 9, 6] }]}
      highlightedItem={highlighted}
      onHighlightChange={(item) => setHighlighted(item)}
      height={300}
    />
  );
}
```

## 52: What does highlightScope control, and what values does it take?

`highlightScope` sets how a hover affects the series. The `highlight` part chooses whether the hovered item, the whole series, or nothing gets highlighted. The `fade` part chooses which other items are dimmed, with values for none, the series, or the whole chart. Use it on a series object, so one series can react differently from the others, as in a combined bar and line chart.

## 53: How do you highlight a whole x position with ChartsAxisHighlight?

`ChartsAxisHighlight` draws a highlight at the hovered x position, which helps readers follow a time series. It is a composed component, so it goes inside `ChartsContainer`, and its `x` prop chooses the style, such as `'line'`. It works together with the axis tooltip, which is the default trigger for line and bar charts.

## 54: How do you keep highlights in sync across two charts?

Give both charts the same state through `highlightedItem`, and update that state from `onHighlightChange` on either chart. The same pattern works for synchronized tooltips when the state is the active x value. Both charts must use compatible series ids and data indexes, otherwise the highlight points at the wrong item in the second chart.

## 55: How do you sort values in an axis tooltip with sort?

Set `sort` on the tooltip in `slotProps.tooltip`. The value can be `'none'`, which keeps the series order, `'asc'`, or `'desc'`. The option only applies when the tooltip trigger is `'axis'`, because item tooltips show one item and have nothing to sort.

```tsx
<LineChart
  slotProps={{ tooltip: { sort: "desc" } }}
  xAxis={[{ data: ["Mon", "Tue"] }]}
  series={[
    { data: [3, 8], label: "A" },
    { data: [6, 2], label: "B" },
  ]}
  height={300}
/>
```

## 56: How do you hide some series from the tooltip?

The tooltip docs have a "Hiding values" section with one part for the axis and one for individual series. Use it when a series should stay on the chart but not appear in the tooltip list. A typical case is a helper series, such as a target line, that is drawn for context but whose value does not need to be read.

## 57: How do you position the tooltip with anchor and render it in another element with container?

`anchor` controls where the tooltip is placed. The default `'pointer'` follows the mouse, while the other options pin the tooltip to an element: `'node'` for item tooltips and `'chart'` for axis tooltips. The `container` option, set in `slotProps.tooltip`, renders the tooltip into another element such as `document.body`, which helps when the chart sits inside a container with `overflow: hidden`.

```tsx
<BarChart
  slotProps={{ tooltip: { container: document.body } }}
  xAxis={[{ data: ["A"], scaleType: "band" }]}
  series={[{ data: [2] }]}
  height={300}
/>
```

The `container` value reads `document` at render time, so guard it on the server when you use server-side rendering.

## 58: How do you replace the default tooltip with your own component through slots?

Pass a component to `slots.tooltip`. The component receives the tooltip props, including the active item or axis values, and returns the markup you want. Use the slot for a full replacement, and use `slotProps.tooltip` when you only need to change its settings.

```tsx
import { ChartsItemTooltipContent } from "@mui/x-charts/ChartsTooltip";
import { LineChart } from "@mui/x-charts/LineChart";

function MyTooltip(props: any) {
  return <ChartsItemTooltipContent {...props} />;
}

export default function Custom() {
  return (
    <LineChart
      slots={{ tooltip: MyTooltip }}
      xAxis={[{ data: [1, 2] }]}
      series={[{ data: [4, 5], label: "Views" }]}
      height={300}
    />
  );
}
```

## 59: How do you style tooltip elements with chartsTooltipClasses?

Each tooltip part has a class name exported as `chartsTooltipClasses`. Target those classes in the chart's `sx` prop, because the tooltip is rendered inside the chart container. This keeps the styling local to the chart and avoids a global stylesheet.

```tsx
import { LineChart, chartsTooltipClasses } from "@mui/x-charts";

<LineChart
  sx={{
    [`& .${chartsTooltipClasses.root} .${chartsTooltipClasses.valueCell}`]: {
      color: "red",
    },
  }}
  xAxis={[{ data: [1, 2] }]}
  series={[{ data: [3, 4] }]}
  height={300}
/>;
```

## 60: What changed for the tooltip DOM in v9 and what does it affect in tests?

In v9 the tooltip renders inside the chart container, through the `ChartsLayerContainer`, instead of being attached to `document.body`. Tests that query the tooltip from `document.body` must query inside the chart container, and styles written against the body-level tooltip must move into the chart's `sx`. The tooltip still uses fixed positioning, so it can overflow the chart box.

## 61: How do you build a custom legend with useLegend?

`useLegend` returns the formatted legend items, such as label, color and id, for the current chart. Put your component in a legend slot or inside a chart child, because the hook reads chart context. Then render the items with your own markup, which lets you build a legend with buttons or a table layout.

```tsx
import { useLegend } from "@mui/x-charts/hooks";

function CustomLegend() {
  const { items } = useLegend();
  return (
    <ul>
      {items.map((item, index) => (
        <li key={index} style={{ color: item.color }}>
          {item.label}
        </li>
      ))}
    </ul>
  );
}
```

## 62: How do you read series data in a custom component with useSeries?

`useSeries` returns the processed series for the chart, after the defaults and colors have been applied. Use it when you want to show a summary, such as totals, next to the chart. The hook must run inside a chart context, so call it in a slot or in a child of the chart component.

## 63: How do you read the drawing area size with useDrawingArea?

`useDrawingArea` returns the inner area of the chart, the space left after the margins and axes. Use it to position an overlay or a custom element exactly over the plot. The values update when the chart resizes, so a component that uses them stays aligned without extra code.

## 64: How do you place a custom SVG element with useXScale and useYScale?

`useXScale` and `useYScale` return the chart's D3 scale functions. Map a data value to a pixel position with the scale, then render an SVG element at that position. This keeps custom annotations aligned with the bars or points after the chart resizes or the domain changes.

```tsx
import { useXScale, useYScale } from "@mui/x-charts/hooks";

function Marker() {
  const xScale = useXScale();
  const yScale = useYScale();
  const x = xScale(2) ?? 0;
  const y = yScale(10) ?? 0;
  return <circle cx={x} cy={y} r={5} fill="red" />;
}
```

The circle belongs inside the chart as a child or a layer, so the hooks have the chart context.

## 65: How do you use a dataset with a stacked bar chart?

Put each row in the `dataset` array and give each series a `dataKey` and a `stack` name. The stacked series then read their values from the same rows, and the x axis reads its categories from a `dataKey` too. This keeps the data in one shape, which is easy to update from a query result.

```tsx
const dataset = [
  { quarter: "Q1", email: 4, ads: 3 },
  { quarter: "Q2", email: 6, ads: 2 },
];

<BarChart
  dataset={dataset}
  xAxis={[{ dataKey: "quarter", scaleType: "band" }]}
  series={[
    { dataKey: "email", stack: "total", label: "Email" },
    { dataKey: "ads", stack: "total", label: "Ads" },
  ]}
  height={300}
/>;
```

## 66: How do you transform dataset values with valueGetter?

A `valueGetter` function receives a dataset row and returns the value the chart should use. This lets you compute a value, such as a total or a percentage, without changing the source data. The function runs for each row, so keep it cheap and avoid creating new objects inside it.

```tsx
const dataset = [
  { month: "Jan", sold: 40, total: 100 },
  { month: "Feb", sold: 55, total: 110 },
];

<LineChart
  dataset={dataset}
  xAxis={[{ dataKey: "month", scaleType: "band" }]}
  series={[
    {
      label: "Sell-through",
      valueGetter: (row) => (row.sold / row.total) * 100,
    },
  ]}
  height={300}
/>;
```

## 67: How do you pass multiple fields to a scatter series with datasetKeys?

A scatter point needs an x and a y field, so the series uses `datasetKeys` with `x` and `y` names from the dataset. Other types that need more than one field, such as candlestick and range bar series, use the same option with their own key names. Using `datasetKeys` keeps each point's source row intact.

```tsx
const dataset = [
  { height: 170, weight: 65 },
  { height: 182, weight: 80 },
];

<ScatterChart
  dataset={dataset}
  series={[{ datasetKeys: { x: "height", y: "weight" }, label: "People" }]}
  height={300}
/>;
```

## 68: How do you color a bar differently when its value passes a threshold?

The styling docs have a section on value-based colors. Use that option, which picks each item's color from its value, instead of mapping colors by hand in the render. Because the rule lives in the chart configuration, the legend and the tooltip stay consistent with what is drawn.

## 69: How do you set series colors from a callback?

The styling docs have a color callback section. A callback gives you the item information and returns a color, so the color can depend on the data index or the value. Check that section for the exact argument list in the version you use before you rely on a particular field.

## 70: How do you style grid lines and axis lines with sx and class names?

Use the `axisClasses` and the grid class names with the chart's `sx` prop. Target the axis line or the tick class to change its stroke, and use a theme-aware color so it works in dark mode. The class names are stable exports, so a selector built from them survives minor upgrades.

```tsx
import { LineChart } from "@mui/x-charts/LineChart";
import { axisClasses } from "@mui/x-charts/ChartsAxis";

<LineChart
  sx={{
    [`& .${axisClasses.line}`]: { stroke: "#999" },
  }}
  xAxis={[{ data: [1, 2, 3] }]}
  series={[{ data: [1, 3, 2] }]}
  height={300}
/>;
```

## 71: How do you add a gradient or pattern fill to a series?

The styling docs cover gradients and patterns as SVG fills. Define the gradient in an SVG `defs` element inside the chart and reference it with `url(#id)` in the series fill. Use a unique id for each chart so two charts on one page do not clash, and the `useChartGradientIdBuilder` hook from `@mui/x-charts/hooks` builds ids that are scoped to the chart.

## 72: What is the chart overlay and how do you replace it with custom content?

The overlay is the layer the chart uses for its own visual states, such as how the axes are displayed. The styling docs cover the axis display options and a custom overlay. Use a custom overlay for an annotation that must stay aligned with the axes, and make sure it does not block pointer events on the plot when it sits above it.

## 73: How do you control tick density with tickInterval and tickLabelStyle?

`tickInterval` decides which ticks show a label. Pass `'auto'` to let the chart pick, or a function that receives the value and its index and returns `true` for the ticks you want. `tickLabelStyle` changes the font and color of the labels without changing their positions.

```tsx
<LineChart
  xAxis={[
    {
      data: Array.from({ length: 60 }, (_, i) => i),
      tickInterval: (value, index) => index % 10 === 0,
      tickLabelStyle: { fontSize: 10 },
    },
  ]}
  series={[{ data: Array.from({ length: 60 }, (_, i) => Math.sin(i / 5)) }]}
  height={300}
/>
```

## 74: How do you add a secondary y axis for a different unit?

Add a second object to `yAxis` with its own `id`, and point the series that uses that unit at it with `yAxisId`. Set the second axis `position` to `'right'` so the two axes sit on opposite sides. Give the second axis its own `valueFormatter`, so the tick labels show the right unit.

```tsx
<LineChart
  xAxis={[{ data: ["Jan", "Feb", "Mar"], scaleType: "band" }]}
  yAxis={[
    { id: "revenue", label: "USD" },
    { id: "orders", position: "right", label: "Orders" },
  ]}
  series={[
    { data: [10, 14, 12], yAxisId: "revenue", label: "Revenue" },
    { data: [120, 140, 130], yAxisId: "orders", label: "Orders" },
  ]}
  height={300}
/>
```

## 75: How do you localize chart text with ChartsLocalizationProvider?

`ChartsLocalizationProvider` supplies translations and locale data for the text inside the chart, such as the default tooltip labels and the toolbar text. Wrap the chart in the provider and pass the locale object you need. The localization docs list the built-in locales, and you can override single keys with your own strings.

## 76: How do you set a right-to-left layout for charts?

The localization docs have a "Right-to-left support" section, so start there. The rule to follow is that the chart reads the direction from the surrounding Material UI setup, so set the direction on the page or theme the same way you do for the rest of the app. Test with real Arabic or Hebrew labels, because the placement of the ticks and labels is what changes.

## 77: What is the ChartsWrapper component for?

`ChartsWrapper` is an HTML wrapper for a composed chart that handles the legend. Its `legendPosition` and `legendDirection` props place and lay out the legend, and `hideLegend` removes it. Use it when you want the standard legend placement around a custom set of plots and axes.

## 78: How do you compose a bar and a line chart on one plot?

Use `ChartsContainer` with two series of different types, a `bar` and a `line`, and place a `BarPlot` and a `LinePlot` inside it. Both series share the axes, so the line uses the same x positions as the bars. Put each series on its own y axis with `yAxisId` when the two values have different units.

```tsx
import { ChartsContainer } from "@mui/x-charts/ChartsContainer";
import { BarPlot } from "@mui/x-charts/BarChart";
import { LinePlot } from "@mui/x-charts/LineChart";
import { ChartsXAxis } from "@mui/x-charts/ChartsXAxis";
import { ChartsYAxis } from "@mui/x-charts/ChartsYAxis";

export default function Combo() {
  return (
    <ChartsContainer
      height={300}
      series={[
        { type: "bar", data: [4, 9, 6], label: "Volume" },
        { type: "line", data: [5, 7, 6], label: "Price" },
      ]}
      xAxis={[{ id: "x", data: ["A", "B", "C"], scaleType: "band" }]}
      yAxis={[{ id: "y" }]}
    >
      <BarPlot />
      <LinePlot />
      <ChartsXAxis axisId="x" />
      <ChartsYAxis axisId="y" />
    </ChartsContainer>
  );
}
```

## 79: How do you use ChartsDataProvider and ChartsSurface for a custom layout?

`ChartsDataProvider` holds the chart state, and `ChartsSurface` is the SVG that the plots draw into. Use them together when you want to place the drawing and the controls in a layout of your own, such as a chart next to a custom toolbar. Anything that reads chart state must sit inside the provider.

## 80: What is ChartsLayerContainer and what does layering mean?

Layering is the order in which the chart draws its parts. The `ChartsLayerContainer` is the element that holds the layers, so the tooltip and overlays sit above the plots. Put a custom layer inside it when it must stay on top of the drawing and still follow the chart's coordinates.

## 81: What are the plot components and which ones exist?

Plot components draw the data. `BarPlot` draws bars, `LinePlot` draws lines, `MarkPlot` draws the point marks on lines, and `LineHighlightPlot` draws the highlighted line marker. Each plot reads the series of its type from the chart context, so you can mix them in one `ChartsContainer`. A plot does not draw axes, which are separate components.

## 82: How do you add a ChartsLegend to a composed chart?

Place `ChartsLegend` as a child of `ChartsContainer`, next to the axes. It reads the labels and colors of the series from the context, so you do not pass the series again. Use its `direction` prop to choose a row or a column layout.

## 83: How do you use ChartsXAxis and ChartsYAxis with axisId in composition?

Each axis component reads one axis from the configuration, identified by `axisId`. Put one `ChartsXAxis` and one `ChartsYAxis` for each axis you configured, and give each the same id as in its config. An axis component without a matching id has nothing to draw, so check the ids when an axis is missing.

## 84: How do you respond to a click on a bar with onItemClick?

`onItemClick` on `BarChart` or `BarPlot` receives the event and the identifier of the bar that was clicked. The identifier holds the series id and the data index, which you use to look up the row in your own data. Since v9 the event is a native `MouseEvent`, so update any handler typed as a React mouse event.

```tsx
import { BarChart } from "@mui/x-charts/BarChart";
import type { BarItemIdentifier } from "@mui/x-charts/models";

<BarChart
  onItemClick={(event: MouseEvent, item: BarItemIdentifier) => {
    console.log("clicked", item.seriesId, item.dataIndex);
  }}
  xAxis={[{ data: ["A", "B"], scaleType: "band" }]}
  series={[{ id: "sales", data: [3, 5] }]}
  height={300}
/>;
```

## 85: How do you use the renderer prop for bars with many items?

The `renderer` prop on the bar component chooses the drawing strategy. The default `'svg-single'` draws one SVG element per bar, and `'svg-batch'` draws all bars into a few path elements. Switch to `'svg-batch'` when a chart has thousands of bars and the DOM node count slows the page.

```tsx
<BarChart
  renderer="svg-batch"
  xAxis={[{ data: manyLabels, scaleType: "band" }]}
  series={[{ data: manyValues }]}
  height={300}
/>
```

## 86: How do you keep chart props stable with useMemo to avoid re-renders?

Charts recompute their state when a prop reference changes, so an inline array or object in the render causes extra work. Define static values outside the component, and wrap derived values in `React.useMemo` with the right dependencies. This keeps the chart from recalculating when an unrelated state changes in the parent.

```tsx
function Chart({ rows }: { rows: { label: string; value: number }[] }) {
  const xAxis = React.useMemo(
    () => [{ data: rows.map((r) => r.label), scaleType: "band" as const }],
    [rows],
  );
  const series = React.useMemo(
    () => [{ data: rows.map((r) => r.value) }],
    [rows],
  );
  return <BarChart xAxis={xAxis} series={series} height={300} />;
}
```

## 87: How do you use ChartsTooltip inside a composed chart?

Place `ChartsTooltip` as a child inside `ChartsContainer` or inside `ChartsDataProvider`. Set its `trigger` to `'axis'` or `'item'`, as with the self-contained charts. Without it the composed chart has no tooltip, even when the plots and axes are present.

## 88: How do you disable keyboard navigation for all charts with theme default props?

Set `disableKeyboardNavigation` in the theme's `components` section under `MuiChartsDataProvider` with `defaultProps`. Every chart in the theme then starts with the keyboard support off, without a prop on each chart. Use a per-chart prop for the exceptions.

```tsx
import { createTheme } from "@mui/material/styles";
import type {} from "@mui/x-charts/themeAugmentation";

const theme = createTheme({
  components: {
    MuiChartsDataProvider: {
      defaultProps: { disableKeyboardNavigation: true },
    },
  },
});
```

## 89: How do you start keyboard navigation from a clicked item?

The accessibility docs describe a start from a clicked item, so a user who clicks a bar can continue with the arrow keys from that bar. This makes the keyboard path match the mouse path. Focus the chart after the click, so the next key press moves from the item the user chose.

## 90: What accessibility guidelines apply to chart colors and motion?

Do not rely on color alone to tell series apart, because many readers have color vision differences. Keep text contrast high, and offer a way to skip or reduce animation for readers who want less motion. The charts have a `skipAnimation` option, and the series shapes help distinguish items when color is not enough.

## 91: How do series shapes help color-blind readers?

Line series use marker shapes that cycle across series in a fixed order: circle, square, diamond, cross, star, triangle and wye. In v8 every series used a circle by default, so the change is one of the v9 defaults to check when you upgrade. Keep the default shapes when readers need to tell series apart, and set `shape` to `'circle'` on each series only when you want the old look.

## 92: What is the Native Color option and what does it need?

Native Color is an opt-in Material UI feature that replaces JavaScript color math with native CSS. The v9 migration notes say that Material UI 7.3 or later enables the opt-in Native Color feature for charts. Follow the Material UI guide on native color and CSS theme variables to turn it on, and then check the colors in both light and dark mode.

## 93: How do you customize chart components with themeAugmentation and styleOverrides?

Import the augmentation types once, then add `MuiChartsAxis` or another chart key to `components` in `createTheme`. The `styleOverrides` entries change the styles of that component everywhere in the app. The type import is what makes the keys valid in TypeScript.

```tsx
import { createTheme } from "@mui/material/styles";
import type {} from "@mui/x-charts/themeAugmentation";

const theme = createTheme({
  components: {
    MuiChartsAxis: {
      styleOverrides: {
        root: {
          "& .MuiChartsAxis-tick": { stroke: "#006BD6" },
        },
      },
    },
  },
});
```

For the Pro or Premium packages, import the augmentation from the matching package, such as `@mui/x-charts-pro/themeAugmentation`.

## 94: How do you set default props for all charts with the MuiChartsDataProvider theme key?

Use `components.MuiChartsDataProvider.defaultProps` in the theme. Every chart that renders inside a `ChartsDataProvider` reads those defaults, so a shared setting such as keyboard navigation applies across the app. A prop passed to a single chart still overrides the theme value.

## 95: How do you make chart colors follow dark mode?

Read colors from the theme instead of hard-coding hex values. Use `theme.palette` in the `sx` callback, or pass the theme's palette colors to the `colors` prop. When the theme switches to dark mode, the chart picks up the new values on the next render without a separate chart setting.

## 96: How do you test a chart component with Testing Library?

Render the chart in a test with an explicit `width` and `height`, because jsdom does not lay out elements and a responsive chart would have no size. Query the rendered output for the labels and the series names, which the chart renders as text. Keep assertions on the visible text and the structure you care about, not on generated class names.

## 97: How do you test a custom tooltip?

Hover over an item in the test with a user event library, then check that your tooltip content appears. Since v9 the tooltip is inside the chart container, so search within the chart's element rather than the whole document. Assert on the text you control, such as the labels and formatted values.

## 98: How do you deal with ResizeObserver in jsdom tests?

Responsive charts observe their parent size, and jsdom does not provide `ResizeObserver`. Either give the chart a fixed `width` and `height` in the test, or add a small mock for `ResizeObserver` in the test setup file. The fixed size keeps the test deterministic and avoids depending on the mock's behavior.

## 99: How do you snapshot test a chart without flaky output?

Pass `skipAnimation` so the first render is final, then render with fixed sizes and fixed data. Snapshot only the parts that do not depend on the generated ids, since those change between renders. Keep the snapshot small, because a full SVG snapshot breaks whenever any text changes.

## 100: How do you test highlight behavior?

Hover over an item with a user event, then check that the highlight is visible. For a controlled chart, check that the `onHighlightChange` mock receives the expected identifier, with the series id and the data index. This tests the behavior your app relies on, not the internal styling of the highlight.

# Advanced Questions (101-150)

## 101: How do you enable zoom and pan on an axis?

Zoom is a Pro feature. Import the Pro chart component, such as `LineChartPro` or `ScatterChartPro`, and set `zoom: true` on the axis you want to zoom. Enabling zoom on an axis turns on the default interactions: the mouse wheel zooms, dragging pans, and pinch zooms on touch screens. Zoom on the x and y axes separately, depending on what the data needs.

```tsx
import { LineChartPro } from "@mui/x-charts-pro/LineChartPro";

<LineChartPro
  height={300}
  xAxis={[{ data: [1, 2, 3, 4, 5, 6], zoom: true }]}
  series={[{ data: [2, 5, 3, 8, 6, 9] }]}
/>;
```

## 102: What zoom interactions can you configure, and what are key modifiers and pointer modes?

Zoom interactions are the set of gestures the chart listens for, such as scroll, drag, pinch, brush, and keyboard keys. The zoom interactions docs describe how to turn individual gestures on or off, and how key modifiers such as Shift or Ctrl change what a gesture does. Pointer modes decide whether a drag pans or selects a region. Configure the set that matches your audience, because a dashboard viewed on touch screens needs different gestures from one used with a mouse.

## 103: How do you keep zoom in sync across charts?

Zoom synchronization lets two charts share the same zoom range, so zooming one chart moves the other. The zoom synchronization section of the Pro docs describes the pattern. Use it for a price chart above a volume chart, where both must show the same date window.

## 104: How do you control zoom from outside the chart with external zoom management?

External zoom management means your own state holds the zoom range, and the chart reads it from props. Pass the zoom values in and update them from your handlers, which lets a slider, a button or a URL parameter change the view. Use this when the zoom must be saved, shared or reset from outside the chart.

## 105: How does zoom filtering change the data drawn?

Zoom filtering limits the drawn data to the zoomed range. Points outside the visible window are not drawn, which keeps the chart fast when the full series is large. Check the zoom filtering section to see which plots filter their data, because the behavior depends on the series type.

## 106: How do you add and configure the zoom slider?

The zoom slider is a control that moves and resizes the zoom window. The zoom docs have sections on its tooltip, its limits, its keyboard controls and its composition, so read those for the options. Compose it yourself when the default placement does not fit your layout.

## 107: How do you export a chart as an image or print it with the Pro toolbar?

Pass `showToolbar` to a Pro chart. The toolbar shows a button with export options, such as printing through the browser's print dialog and saving an image. The print option can be hidden by setting `disableToolbarButton` in the print export options, which the export docs describe, when you do not want it offered.

```tsx
import { BarChartPro } from "@mui/x-charts-pro/BarChartPro";

<BarChartPro
  showToolbar
  xAxis={[{ data: ["A", "B"], scaleType: "band" }]}
  series={[{ data: [3, 5], label: "Sales" }]}
  height={300}
/>;
```

## 108: How do you customize image export formats with imageExportOptions?

Pass an array of objects to `imageExportOptions` through `slotProps.toolbar`. Each object sets a `type`, such as `'png'`, and the menu shows one entry for each format. If the browser does not support a requested format, the export falls back to PNG, so test the formats you list in the browsers your users run.

## 109: How do you add styles before export and hide elements from export?

Use the `onBeforeExport` callback to change the chart before it is captured, for example to add a title, a note or a stylesheet that the export needs. The export docs also show how to hide elements from the output. By default the toolbar is not part of the exported image, and you can change that in the same callback.

## 110: How do you export a chart to Excel with the Premium plugin?

Excel export is a Premium feature, and it is opt-in. The `useChartPremiumExport` plugin is not registered by default, and it can only be added to a composed chart through the `plugins` array. The single-component `BarChartPremium` does not accept a `plugins` prop, so use `ChartsDataProviderPremium` with the building blocks. Once the plugin is registered, `ChartsToolbarPremium` adds an Export as Excel entry, and `excelExportOptions` sets the file name and other options.

```tsx
import { ChartsDataProviderPremium } from "@mui/x-charts-premium/ChartsDataProviderPremium";
import { ChartsToolbarPremium } from "@mui/x-charts-premium/ChartsToolbarPremium";
import { BAR_CHART_PREMIUM_PLUGINS } from "@mui/x-charts-premium/BarChartPremium";
import type { BarChartPremiumPluginSignatures } from "@mui/x-charts-premium/BarChartPremium";
import { useChartPremiumExport } from "@mui/x-charts-premium/plugins";
import type { UseChartPremiumExportSignature } from "@mui/x-charts-premium/plugins";
import { ChartsWrapper } from "@mui/x-charts/ChartsWrapper";
import { ChartsSurface } from "@mui/x-charts/ChartsSurface";
import { ChartsXAxis } from "@mui/x-charts/ChartsXAxis";
import { ChartsYAxis } from "@mui/x-charts/ChartsYAxis";
import { BarPlot } from "@mui/x-charts/BarChart";

type Signatures = [
  ...BarChartPremiumPluginSignatures,
  UseChartPremiumExportSignature,
];

// Defined outside the component, because plugin order must not change between renders.
const plugins = [...BAR_CHART_PREMIUM_PLUGINS, useChartPremiumExport] as const;

const settings = {
  height: 300,
  xAxis: [{ data: ["Q1", "Q2", "Q3", "Q4"], scaleType: "band" as const }],
  series: [{ type: "bar" as const, label: "Revenue", data: [42, 51, 48, 63] }],
};

export default function ExportChart() {
  return (
    <ChartsDataProviderPremium<"bar", Signatures>
      {...settings}
      plugins={plugins}
    >
      <ChartsWrapper>
        <ChartsToolbarPremium excelExportOptions={{ fileName: "revenue" }} />
        <ChartsSurface>
          <BarPlot />
          <ChartsXAxis />
          <ChartsYAxis />
        </ChartsSurface>
      </ChartsWrapper>
    </ChartsDataProviderPremium>
  );
}
```

The chart API also exposes `exportAsExcel(options)`, which downloads the file, and `getDataAsExcel()`, which returns the ExcelJS workbook so you can add sheets or styles before you send it somewhere else. Both appear only after the plugin is registered.

## 111: How do you add a custom element to the chart toolbar?

The Pro toolbar takes custom elements, and the export docs describe adding your own button next to the built-in export. For a fully custom toolbar, replace the toolbar slot and render the controls yourself. Give every custom button an accessible name, because icon-only buttons are unlabeled for screen readers.

## 112: How do you configure a Content Security Policy for chart exports?

The export inlines images and fonts as `data:` URIs and rasterizes the chart through a `blob:` URI. Allow those with `img-src 'self' data: blob:` and `font-src 'self' data:` in the policy. If your styles use a nonce, pass the same nonce to the `printOptions` and `imageExportOptions` props of the toolbar slot, because the browser blocks the copied styles that lack it.

## 113: What does sampling do in Pro and when should you use it?

Sampling reduces the number of points drawn for bar and line series when the data is much denser than the pixels available. The Pro docs describe bar sampling and line sampling, and compare the methods. Use it for long time series where the shape of the trend is what readers need, and keep the full data when a single point must be exact.

## 114: How do you choose between svg-batch rendering and sampling?

They solve different problems. `'svg-batch'` keeps every item and reduces the number of DOM nodes by drawing items into a few path elements. Sampling reduces the number of items drawn. Use `'svg-batch'` when every point must stay visible, and sampling when the data is so dense that drawing each point hides the trend.

## 115: What does the WebGL renderer trade away?

The WebGL renderer draws items into one canvas using the GPU, which lets a chart handle very large datasets. The cost is item-level interactivity: the canvas is one element, so the chart cannot treat each bar or point as a separate DOM target. Use it when the data is large and the chart is mostly for reading the pattern, not for clicking each point.

## 116: Which chart types support the WebGL renderer?

The docs list `BarChartPremium`, `ScatterChartPremium` and `HeatmapPremium` as the components that accept `renderer="webgl"`. The other chart types do not offer it. Check the chart's own page before you rely on the option, because the list can grow between versions.

## 117: How do you build a heatmap with HeatmapPremium?

`HeatmapPremium` is a Premium component for a grid of colored cells, such as activity by day and hour. Import it from `@mui/x-charts-premium/HeatmapPremium`. Read the heatmap page for the data format and color options, and for the WebGL renderer, which the performance docs list as supported for this component.

## 118: When would you use a Sankey chart, and what does the component need?

A Sankey chart shows flows between stages, such as traffic moving from sources to pages to conversions. In MUI X Charts it is a Premium component, `SankeyChart`, imported from `@mui/x-charts-premium/SankeyChart`. Its data describes nodes and the links between them, with a value on each link, as the Sankey docs show. Choose it when the flow between categories matters more than the exact totals of each category.

## 119: When would you use a funnel chart?

A funnel chart shows how many items remain at each stage of a process, such as signups, activations and paid users. The Premium `FunnelChart` component is imported from `@mui/x-charts-premium/FunnelChart`. Use it when each stage is a subset of the one before, because the shape implies a drop at each step.

## 120: How do you build a candlestick chart with CandlestickChart?

`CandlestickChart` is a Premium component for open, high, low and close values, which is common for price data. Like the other multi-field series, it reads the four fields through `datasetKeys`, so the dataset rows keep their original names. Check the candlestick docs for the exact key names the component expects before you wire the data.

## 121: How do you build a range bar chart?

A range bar draws a bar from a start value to an end value, such as the span of a task or a price range. It is a Premium chart type, and the series reads its start and end fields through `datasetKeys`, as the dataset docs describe for multi-field series. Use it for timelines and spans, where a single value per bar would hide the duration.

## 122: What is the difference between BarChartPro and BarChartPremium?

Both are extensions of the Community bar chart. `BarChartPro` adds the Pro features, such as zoom, print and image export, and sampling. `BarChartPremium` adds the Premium features on top, such as the WebGL renderer. Excel export is not a prop of the single-component chart, so it needs the composed setup shown in the Excel export question. Pick the one that matches the features you use. The Premium package also contains the Pro components, so a Premium project does not need the Pro package as well.

## 123: How do you set the license key?

Import `LicenseInfo` from `@mui/x-license` and call `setLicenseKey` once, before any chart renders. Set the key in your app's entry file, not in a component, and load it from an environment variable rather than writing it in source control.

```tsx
import { LicenseInfo } from "@mui/x-license";

LicenseInfo.setLicenseKey(import.meta.env.VITE_MUI_X_LICENSE_KEY);
```

The `import.meta.env` form is specific to Vite. Other bundlers have their own way to read environment variables.

## 124: What does the watermark on a Pro or Premium chart mean?

The watermark is shown when the license check fails. The messages the package can show include an expired license key, an invalid license key, and a license key whose plan does not match the package. Fix the key or the package, then reload, because the check runs when the chart loads.

## 125: What happens when you use a Pro feature with a Premium key, or the wrong plan?

The check compares the plan in the key with the package you import. A plan mismatch triggers the watermark even when the key is valid, so a Pro-only project with a Premium key still needs the key that matches its packages. Confirm the plan on your license before you ship, and check that each Pro or Premium package in `package.json` matches the plan the key covers.

## 126: How do you migrate from ResponsiveChartContainer?

The `ResponsiveChartContainer` component was removed in v7. Its job moved to the chart container itself, which is responsive by default, so replace the responsive variant with the standard container and remove the responsive-only props. In v9 the standard container is named `ChartsContainer`, so the migration from an old responsive setup is two steps: drop the responsive wrapper, then rename the container.

## 127: What names changed from ChartContainer to ChartsContainer in v9?

The `Chart` prefix became `Charts` for most components and types. `ChartContainer` became `ChartsContainer`, `ChartContainerPro` became `ChartsContainerPro`, `ChartZoomSlider` became `ChartsZoomSlider`, and the matching props and hooks followed, such as `useChartContainerProps()` becoming `useChartsContainerProps()`. The migration guide has a full table, so use it as the checklist when you search your code.

## 128: How do you run the codemod for the charts migration?

The `@mui/x-codemod` package has a `preset-safe` transform for v9 charts. It updates most renames and removed props in one pass, so run it before editing the rest by hand. Point it at the folder that holds your chart code, and review the diff before you commit it.

```bash
npx @mui/x-codemod@latest v9.0.0/charts/preset-safe ./src
```

The codemod does not fix every behavior change, such as default values, so read the migration guide after it finishes.

## 129: Why did the tooltip move into the chart container and how do you update selectors?

In v9 the tooltip is portaled into `ChartsLayerContainer` instead of `document.body`. Any query that searched the whole body for the tooltip must now search within the chart element, and any CSS that targeted the body-level tooltip must move into the chart's `sx` prop. The tooltip still uses fixed positioning, so it can visually overflow the chart box.

## 130: How do you migrate useItemHighlighted to useItemHighlightState?

The `useItemHighlighted()` hook was replaced by `useItemHighlightState()`, and `useItemHighlightedGetter()` was replaced by `useItemHighlightStateGetter()`. Rename the imports and the calls, and check the value each call returns, since the new hooks are the ones the migration guide documents. Use the state hooks inside chart children or slots, as with every chart hook.

## 131: How do you migrate useAxisTooltip to useAxesTooltip?

The hook was renamed to `useAxesTooltip()`, which reflects that it handles several axes at once. It also always returns an array with one entry per active axis, instead of one object. Code that read a single value must now read the first element of the array, or loop over it.

## 132: How do you migrate a CSS selector for a series from data-series-id to data-series?

The data attribute that selects a series was renamed from `data-series-id` to `data-series`. Update any CSS selectors, test queries and analytics that used the old attribute name. The attribute is now `data-series`, so a selector that used to be written `[data-series-id="sales"]` becomes `[data-series="sales"]`. Search the `sx` styles and the test files for the old name first.

## 133: What changed for the Heatmap legend default in v9?

The `hideLegend` default for `Heatmap` changed from `true` to `false`. A heatmap that rendered without a legend in v8 now shows one by default. To keep the old look, pass `hideLegend` explicitly on each heatmap.

## 134: What did v7 change about axes on the Pie chart?

v7 removed the axes from the pie chart. Axis props passed to a `PieChart` no longer apply, so delete them so the code reflects what the component renders.

## 135: What did v7 change about the legend?

The legend became an HTML element rather than SVG, so you can style it with normal CSS. The `slotProps.legend.hidden` option was replaced by the `hideLegend` prop. Several direction and position values also changed, so check the new values in the legend props before reusing old configuration.

## 136: Which experimental props were removed in v7?

The `experimentalMarkRendering` prop was removed, as was the `resolveSizeBeforeRender` prop. Delete both from your code, because they no longer exist. For performance, read the performance docs for the current options, such as the renderer prop.

## 137: What must a project upgrade before it can use charts v9?

Material UI must be version 7.3 or later, or version 9, because the charts peer on `^7.3.0 || ^9.0.0`. Material UI v5 and v6 are not supported, so upgrade Material UI first, and then the charts. The Material UI migration guide covers the upgrade path for the theme and the component changes.

## 138: Why must chart hooks run inside a chart context, and where may a component that calls them sit?

Chart hooks read state from the chart's context, which only exists inside the chart. A component that calls `useLegend` or `useSeries` must be a slot of a chart component, a child of a chart component, or a child of `ChartsDataProvider`. Rendering it next to the chart, outside those places, throws because the context is missing.

## 139: How do you read the axis configuration in a custom component?

Use the axis hooks, such as `useXAxes`, `useYAxes`, `useXAxis` and `useYAxis`, from `@mui/x-charts/hooks`. They return the axis objects the chart is using, so you can read the scale type or the data without repeating the configuration. Use them when a custom legend, a label or a summary must match the axes the chart is using.

## 140: How do you import the Pro hooks?

The Pro and Premium packages export their own hooks in addition to the Community ones, such as `useChartProApiRef` from the Pro hooks entry point. Import the shared hooks from `@mui/x-charts/hooks`, and the Pro-only hooks from `@mui/x-charts-pro/hooks`. Keep the import paths matched to the packages you installed, since a Pro-only hook is not in the Community package.

```tsx
import { useSeries } from "@mui/x-charts/hooks";
import { useChartProApiRef } from "@mui/x-charts-pro/hooks";
```

## 141: How do you compose a Premium chart with ChartsContainerPremium?

Use `ChartsContainerPremium` and `ChartsDataProviderPremium` from `@mui/x-charts-premium` when you build a composed chart that needs Premium plots. The pattern matches the Community `ChartsContainer`: the container holds the series and axes, and you add the plot and axis components as children. Use the Pro container when the chart needs only Pro features.

## 142: What does useChartsLocalization give a custom component?

It returns the localization values the chart uses for its own text. A custom label, such as a tooltip you build yourself, can use the same translations so it matches the built-in text. It is a hook, so it follows the same placement rules as the other chart hooks.

## 143: How do you avoid repeated work with dataset value getters on large arrays?

A `valueGetter` runs for each row when the chart reads the series, so keep it a plain calculation. Build any lookup table or object once, outside the function, and reuse it. Memoize the dataset array when it is derived from state, so the chart does not recompute the series on each render.

## 144: How do you combine svg-batch rendering and skipAnimation for a large dashboard?

Use `renderer="svg-batch"` to reduce the DOM for many items, and `skipAnimation` to avoid running the entry transition on every chart. Together they keep a dense dashboard responsive when the data refreshes. Measure the page before and after, because the right combination depends on the number of items and the device.

## 145: How do you render user-provided text in tooltips and labels safely?

Formatters and labels are rendered as React content, so a plain string is shown as text and is escaped. Do not pass user input through `dangerouslySetInnerHTML` in a custom tooltip, legend or label. If you must show rich text, sanitize it with a library such as DOMPurify before rendering it, and keep the allowed tags as small as possible.

```tsx
// Safe: React escapes the string.
<LineChart
  series={[{ data: [1, 2], valueFormatter: (v) => `${userLabel}: ${v}` }]}
  xAxis={[{ data: [1, 2] }]}
  height={300}
/>
```

## 146: How do you handle untrusted numeric data before it reaches a chart?

Validate the numbers before you pass them to the chart. Convert strings to numbers, drop or replace values that are `NaN` or infinite, and check the length of each array against the axis data. A chart with mismatched lengths renders bars or points at the wrong positions, which looks like a rendering bug but is really bad input.

## 147: When should you choose MUI X Charts over another charting library?

Choose MUI X Charts when the app already uses Material UI and the charts should match its theme, spacing and dark mode without extra work. It also suits teams that want the chart components to follow the same props and styling as the rest of the interface. Choose another library when you need a chart type MUI X Charts does not offer, or when a specific feature is only in another ecosystem.

## 148: How do you keep chart text readable in high-contrast mode?

Read the text color from the theme's text palette, not from a fixed hex value, so the chart follows the mode the user selects. Check the contrast of the axis labels and the tooltip text in both light and dark themes. If the default colors do not reach the contrast your product needs, override them in the theme's chart style overrides.

## 149: How do you debug a series that does not appear?

Start with the data. Check that the series `data` or `dataKey` has the values you expect and that the array length matches the axis data. Then check that the `xAxisId` and `yAxisId` point to axes that exist, and that no `null` or `NaN` values remove every point. Finally, check that the series is not being overdrawn by another chart type, and that its `id` is unique, since a duplicate id can make the series hard to target in highlights and styles.

## 150: What should you check when upgrading charts across major versions?

Read the migration guide for every major between the current and the target version, not just the last one. Run the codemod, confirm the Material UI peer range, and check the defaults that changed, such as the line marks, the series shapes and the heatmap legend. Then review the tooltip selectors, the hook renames and the Pro or Premium license key, and run the chart tests against the new output.
