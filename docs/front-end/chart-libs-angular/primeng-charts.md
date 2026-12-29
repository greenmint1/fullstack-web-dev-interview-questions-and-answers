# PrimeNG Charts (Chart.js) Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 questions on the PrimeNG `p-chart` component, which draws charts with Chart.js: 50 easy, 50 moderate and 50 advanced. It targets `primeng` 22.1.6, `chart.js` 4.6.4 and Angular 22, and it uses standalone components, signal inputs and the `@if` and `@for` control flow. The 22.1.6 typings mark the chart component as deprecated, so several answers cover that risk and how to plan around it.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is PrimeNG's p-chart component?](#1-what-is-primengs-p-chart-component)
- [2: Which library draws the chart inside p-chart?](#2-which-library-draws-the-chart-inside-p-chart)
- [3: Is p-chart deprecated in PrimeNG 22?](#3-is-p-chart-deprecated-in-primeng-22)
- [4: Which versions does this file target?](#4-which-versions-does-this-file-target)
- [5: How do you install p-chart and Chart.js?](#5-how-do-you-install-p-chart-and-chartjs)
- [6: Why must you install chart.js yourself?](#6-why-must-you-install-chartjs-yourself)
- [7: Which class do you import for p-chart in a standalone component?](#7-which-class-do-you-import-for-p-chart-in-a-standalone-component)
- [8: What is ChartModule and when would you use it?](#8-what-is-chartmodule-and-when-would-you-use-it)
- [9: How do you render a basic bar chart with p-chart?](#9-how-do-you-render-a-basic-bar-chart-with-p-chart)
- [10: Which values can the type input take?](#10-which-values-can-the-type-input-take)
- [11: What shape does the data input expect?](#11-what-shape-does-the-data-input-expect)
- [12: What do labels and datasets do in the data object?](#12-what-do-labels-and-datasets-do-in-the-data-object)
- [13: What does the options input do?](#13-what-does-the-options-input-do)
- [14: How do you set the width and height of a chart?](#14-how-do-you-set-the-width-and-height-of-a-chart)
- [15: What does the responsive input control?](#15-what-does-the-responsive-input-control)
- [16: Why does a responsive chart need a sized container?](#16-why-does-a-responsive-chart-need-a-sized-container)
- [17: How do you make a line chart?](#17-how-do-you-make-a-line-chart)
- [18: How do you make a pie chart?](#18-how-do-you-make-a-pie-chart)
- [19: How do you make a doughnut chart?](#19-how-do-you-make-a-doughnut-chart)
- [20: How do you make a polar area chart?](#20-how-do-you-make-a-polar-area-chart)
- [21: How do you make a radar chart?](#21-how-do-you-make-a-radar-chart)
- [22: How do you make a scatter chart?](#22-how-do-you-make-a-scatter-chart)
- [23: How do you make a bubble chart?](#23-how-do-you-make-a-bubble-chart)
- [24: How do you hide the legend?](#24-how-do-you-hide-the-legend)
- [25: How do you move the legend to another side?](#25-how-do-you-move-the-legend-to-another-side)
- [26: How do you add a chart title?](#26-how-do-you-add-a-chart-title)
- [27: How do you set the colors of the datasets?](#27-how-do-you-set-the-colors-of-the-datasets)
- [28: How do you make a stacked bar chart?](#28-how-do-you-make-a-stacked-bar-chart)
- [29: How do you hide the grid lines of an axis?](#29-how-do-you-hide-the-grid-lines-of-an-axis)
- [30: How do you set the minimum and maximum of an axis?](#30-how-do-you-set-the-minimum-and-maximum-of-an-axis)
- [31: What does the animation option do?](#31-what-does-the-animation-option-do)
- [32: How do you turn off the tooltips?](#32-how-do-you-turn-off-the-tooltips)
- [33: How do you change the text of a tooltip?](#33-how-do-you-change-the-text-of-a-tooltip)
- [34: Which user action fires the onDataSelect event?](#34-which-user-action-fires-the-ondataselect-event)
- [35: How do you listen to the onDataSelect event?](#35-how-do-you-listen-to-the-ondataselect-event)
- [36: What does the ariaLabel input do?](#36-what-does-the-arialabel-input-do)
- [37: What does the ariaLabelledBy input do?](#37-what-does-the-arialabelledby-input-do)
- [38: Which element does p-chart render in the DOM?](#38-which-element-does-p-chart-render-in-the-dom)
- [39: Which CSS class does p-chart add?](#39-which-css-class-does-p-chart-add)
- [40: How do you add your own class to a chart?](#40-how-do-you-add-your-own-class-to-a-chart)
- [41: Can p-chart read signal values in its inputs?](#41-can-p-chart-read-signal-values-in-its-inputs)
- [42: What happens when you omit the type input?](#42-what-happens-when-you-omit-the-type-input)
- [43: How do you show a chart only after its data loads?](#43-how-do-you-show-a-chart-only-after-its-data-loads)
- [44: What does the label of a dataset do?](#44-what-does-the-label-of-a-dataset-do)
- [45: How do you format numbers on the axis?](#45-how-do-you-format-numbers-on-the-axis)
- [46: How do you draw a horizontal bar chart?](#46-how-do-you-draw-a-horizontal-bar-chart)
- [47: What does maintainAspectRatio do in p-chart?](#47-what-does-maintainaspectratio-do-in-p-chart)
- [48: How do you update a chart after its data changes?](#48-how-do-you-update-a-chart-after-its-data-changes)
- [49: How do you make the chart readable on a phone?](#49-how-do-you-make-the-chart-readable-on-a-phone)
- [50: What do you see when the chart has no data points?](#50-what-do-you-see-when-the-chart-has-no-data-points)

### Moderate Questions (51-100)

- [51: How does p-chart react when its data or options change?](#51-how-does-p-chart-react-when-its-data-or-options-change)
- [52: What is the difference between refresh() and reinit()?](#52-what-is-the-difference-between-refresh-and-reinit)
- [53: How do you call refresh() or reinit() from a parent component?](#53-how-do-you-call-refresh-or-reinit-from-a-parent-component)
- [54: Why does changing the type input not redraw the chart?](#54-why-does-changing-the-type-input-not-redraw-the-chart)
- [55: Why does p-chart change the options object I pass in?](#55-why-does-p-chart-change-the-options-object-i-pass-in)
- [56: When does p-chart read the plugins input?](#56-when-does-p-chart-read-the-plugins-input)
- [57: How do you write an inline Chart.js plugin for p-chart?](#57-how-do-you-write-an-inline-chartjs-plugin-for-p-chart)
- [58: How do you draw text in the middle of a doughnut chart?](#58-how-do-you-draw-text-in-the-middle-of-a-doughnut-chart)
- [59: How do you type a plugin for p-chart?](#59-how-do-you-type-a-plugin-for-p-chart)
- [60: What is the difference between ChartOptions and ChartOptionsBase?](#60-what-is-the-difference-between-chartoptions-and-chartoptionsbase)
- [61: How do you type the data input for a chart?](#61-how-do-you-type-the-data-input-for-a-chart)
- [62: How do you find which data point the user clicked?](#62-how-do-you-find-which-data-point-the-user-clicked)
- [63: Why does a click on the legend not fire onDataSelect?](#63-why-does-a-click-on-the-legend-not-fire-ondataselect)
- [64: How do you show the label of a selected bar?](#64-how-do-you-show-the-label-of-a-selected-bar)
- [65: How do you export a chart as a PNG file?](#65-how-do-you-export-a-chart-as-a-png-file)
- [66: When does getBase64Image return an empty string?](#66-when-does-getbase64image-return-an-empty-string)
- [67: Why is generateLegend() broken in PrimeNG 22?](#67-why-is-generatelegend-broken-in-primeng-22)
- [68: How do you build a custom HTML legend for p-chart?](#68-how-do-you-build-a-custom-html-legend-for-p-chart)
- [69: How does the default legend click work?](#69-how-does-the-default-legend-click-work)
- [70: How do you hide a dataset from code?](#70-how-do-you-hide-a-dataset-from-code)
- [71: How do you draw a bar and a line in one chart?](#71-how-do-you-draw-a-bar-and-a-line-in-one-chart)
- [72: How do you show dates on a time axis?](#72-how-do-you-show-dates-on-a-time-axis)
- [73: Why does the time scale need a date adapter?](#73-why-does-the-time-scale-need-a-date-adapter)
- [74: How do you use decimation for large line charts?](#74-how-do-you-use-decimation-for-large-line-charts)
- [75: What does parsing: false change?](#75-what-does-parsing-false-change)
- [76: How do you push live values into a line chart?](#76-how-do-you-push-live-values-into-a-line-chart)
- [77: How do you keep a rolling window of points?](#77-how-do-you-keep-a-rolling-window-of-points)
- [78: How do you switch chart colors for dark mode?](#78-how-do-you-switch-chart-colors-for-dark-mode)
- [79: How do you read a color from a CSS variable for a chart?](#79-how-do-you-read-a-color-from-a-css-variable-for-a-chart)
- [80: How do you re-apply chart colors when the app theme changes?](#80-how-do-you-re-apply-chart-colors-when-the-app-theme-changes)
- [81: Can PrimeNG design tokens style the chart itself?](#81-can-primeng-design-tokens-style-the-chart-itself)
- [82: How do you pass attributes to the canvas with pt?](#82-how-do-you-pass-attributes-to-the-canvas-with-pt)
- [83: Which pt keys does p-chart support?](#83-which-pt-keys-does-p-chart-support)
- [84: How do you give a chart a white background in PNG exports?](#84-how-do-you-give-a-chart-a-white-background-in-png-exports)
- [85: How do you size a chart inside a flex or grid layout?](#85-how-do-you-size-a-chart-inside-a-flex-or-grid-layout)
- [86: What goes wrong with a chart inside a hidden tab?](#86-what-goes-wrong-with-a-chart-inside-a-hidden-tab)
- [87: How do you show several charts on one page?](#87-how-do-you-show-several-charts-on-one-page)
- [88: How do you set the default font for every chart?](#88-how-do-you-set-the-default-font-for-every-chart)
- [89: How do you localize the numbers and dates in a chart?](#89-how-do-you-localize-the-numbers-and-dates-in-a-chart)
- [90: How do you show a tooltip value as currency?](#90-how-do-you-show-a-tooltip-value-as-currency)
- [91: How do you make a chart accessible to screen reader users?](#91-how-do-you-make-a-chart-accessible-to-screen-reader-users)
- [92: What do keyboard users get from p-chart?](#92-what-do-keyboard-users-get-from-p-chart)
- [93: How do you unit test a p-chart component?](#93-how-do-you-unit-test-a-p-chart-component)
- [94: How do you deal with the missing canvas in jsdom?](#94-how-do-you-deal-with-the-missing-canvas-in-jsdom)
- [95: How do you test that a click emits onDataSelect?](#95-how-do-you-test-that-a-click-emits-ondataselect)
- [96: Does p-chart work with server-side rendering?](#96-does-p-chart-work-with-server-side-rendering)
- [97: What does the platform check in p-chart do?](#97-what-does-the-platform-check-in-p-chart-do)
- [98: How do you avoid a hydration mismatch with a chart?](#98-how-do-you-avoid-a-hydration-mismatch-with-a-chart)
- [99: How do you stop the layout from jumping when a chart loads?](#99-how-do-you-stop-the-layout-from-jumping-when-a-chart-loads)
- [100: How do you clean up a chart when its component is destroyed?](#100-how-do-you-clean-up-a-chart-when-its-component-is-destroyed)

### Advanced Questions (101-150)

- [101: Why can an input object cause extra chart rebuilds?](#101-why-can-an-input-object-cause-extra-chart-rebuilds)
- [102: What is the CHART_INSTANCE token for?](#102-what-is-the-chart_instance-token-for)
- [103: How do OnPush and ViewEncapsulation.None affect p-chart?](#103-how-do-onpush-and-viewencapsulationnone-affect-p-chart)
- [104: Does p-chart work with zoneless Angular?](#104-does-p-chart-work-with-zoneless-angular)
- [105: How do you avoid redraws on every change detection pass?](#105-how-do-you-avoid-redraws-on-every-change-detection-pass)
- [106: What does a full chart rebuild cost?](#106-what-does-a-full-chart-rebuild-cost)
- [107: How do you update data without rebuilding the chart?](#107-how-do-you-update-data-without-rebuilding-the-chart)
- [108: How do you handle a line chart with 100,000 points?](#108-how-do-you-handle-a-line-chart-with-100000-points)
- [109: When is canvas a poor choice for a chart?](#109-when-is-canvas-a-poor-choice-for-a-chart)
- [110: How does responsive resizing work in Chart.js?](#110-how-does-responsive-resizing-work-in-chartjs)
- [111: How do maintainAspectRatio and the size inputs interact?](#111-how-do-maintainaspectratio-and-the-size-inputs-interact)
- [112: How does devicePixelRatio affect sharpness?](#112-how-does-devicepixelratio-affect-sharpness)
- [113: How do you cap the canvas size on high-density screens?](#113-how-do-you-cap-the-canvas-size-on-high-density-screens)
- [114: How does Chart.js affect bundle size?](#114-how-does-chartjs-affect-bundle-size)
- [115: Can you trim Chart.js to the controllers you use when you use p-chart?](#115-can-you-trim-chartjs-to-the-controllers-you-use-when-you-use-p-chart)
- [116: How do you measure what the chart adds to the bundle?](#116-how-do-you-measure-what-the-chart-adds-to-the-bundle)
- [117: How do you lazy-load a chart with @defer?](#117-how-do-you-lazy-load-a-chart-with-defer)
- [118: How do you avoid XSS through tooltips and labels?](#118-how-do-you-avoid-xss-through-tooltips-and-labels)
- [119: How do you build an HTML legend safely?](#119-how-do-you-build-an-html-legend-safely)
- [120: How do you validate chart data before it reaches the chart?](#120-how-do-you-validate-chart-data-before-it-reaches-the-chart)
- [121: What does the deprecation tag mean for a long-term project?](#121-what-does-the-deprecation-tag-mean-for-a-long-term-project)
- [122: How would you plan a move away from p-chart?](#122-how-would-you-plan-a-move-away-from-p-chart)
- [123: How do you wrap p-chart so a later migration is easy?](#123-how-do-you-wrap-p-chart-so-a-later-migration-is-easy)
- [124: When should you use Chart.js directly instead of p-chart?](#124-when-should-you-use-chartjs-directly-instead-of-p-chart)
- [125: How do you test that new data triggers a reinit?](#125-how-do-you-test-that-new-data-triggers-a-reinit)
- [126: How do you avoid leaking charts that are created in a loop?](#126-how-do-you-avoid-leaking-charts-that-are-created-in-a-loop)
- [127: How do you confirm a chart instance was destroyed in a test?](#127-how-do-you-confirm-a-chart-instance-was-destroyed-in-a-test)
- [128: Does a chart need its own license key?](#128-does-a-chart-need-its-own-license-key)
- [129: What does the invalid-license banner mean?](#129-what-does-the-invalid-license-banner-mean)
- [130: Which PrimeUI license applies to the charts?](#130-which-primeui-license-applies-to-the-charts)
- [131: How do you pin the PrimeNG and Chart.js versions?](#131-how-do-you-pin-the-primeng-and-chartjs-versions)
- [132: Why must you test charts after a Chart.js upgrade?](#132-why-must-you-test-charts-after-a-chartjs-upgrade)
- [133: How do you load chart data from HttpClient into a signal?](#133-how-do-you-load-chart-data-from-httpclient-into-a-signal)
- [134: How do you keep a chart sized correctly when a split panel is dragged?](#134-how-do-you-keep-a-chart-sized-correctly-when-a-split-panel-is-dragged)
- [135: How do you animate between two datasets?](#135-how-do-you-animate-between-two-datasets)
- [136: How do you turn off animation for snapshot tests and print?](#136-how-do-you-turn-off-animation-for-snapshot-tests-and-print)
- [137: How do you export a high-resolution image of a chart?](#137-how-do-you-export-a-high-resolution-image-of-a-chart)
- [138: How do you generate chart images on the server?](#138-how-do-you-generate-chart-images-on-the-server)
- [139: When would a WebGL or canvas-first library suit better than Chart.js?](#139-when-would-a-webgl-or-canvas-first-library-suit-better-than-chartjs)
- [140: When would ECharts or Highcharts be a better choice than p-chart?](#140-when-would-echarts-or-highcharts-be-a-better-choice-than-p-chart)
- [141: When is p-chart good enough?](#141-when-is-p-chart-good-enough)
- [142: How do you move from p-chart to ng2-charts?](#142-how-do-you-move-from-p-chart-to-ng2-charts)
- [143: How do you structure chart state with a service and signals?](#143-how-do-you-structure-chart-state-with-a-service-and-signals)
- [144: How do you debug a chart that draws a blank canvas?](#144-how-do-you-debug-a-chart-that-draws-a-blank-canvas)
- [145: How do you debug a chart that does not update after a state change?](#145-how-do-you-debug-a-chart-that-does-not-update-after-a-state-change)
- [146: How do you debug a chart that draws at the wrong size?](#146-how-do-you-debug-a-chart-that-draws-at-the-wrong-size)
- [147: How do you roll out a chart migration behind a feature flag?](#147-how-do-you-roll-out-a-chart-migration-behind-a-feature-flag)
- [148: How do you write an end-to-end test for a chart?](#148-how-do-you-write-an-end-to-end-test-for-a-chart)
- [149: Which security checks should a chart page pass?](#149-which-security-checks-should-a-chart-page-pass)
- [150: What checklist should you run before you adopt p-chart?](#150-what-checklist-should-you-run-before-you-adopt-p-chart)

---

# Easy Questions (1-50)

## 1: What is PrimeNG's p-chart component?

`p-chart` is the chart component in the `primeng` package. It is a thin Angular wrapper: it renders one `<canvas>` element and creates a Chart.js chart on it. PrimeNG adds inputs for the chart type, data, options and plugins, an `onDataSelect` output, and PrimeNG's pass-through and styling hooks. The drawing, animation, tooltips and legend all come from Chart.js.

## 2: Which library draws the chart inside p-chart?

Chart.js does. The component imports `chart.js/auto` and calls `new Chart(canvas, config)` after the view initializes. Any Chart.js option or plugin works in p-chart because the config is passed through, so knowing Chart.js well matters more than knowing PrimeNG-specific APIs.

## 3: Is p-chart deprecated in PrimeNG 22?

Yes. In the 22.1.6 typings, the `UIChart` class carries a `@deprecated` tag that says charts will be removed in a future release in favor of PrimeUI PRO Charts. The component still works in that version, but a new project should weigh that before adopting it. Plan for a migration path, such as wrapping p-chart in your own component (see the questions on wrapping and migration in the advanced section).

## 4: Which versions does this file target?

It targets `primeng` 22.1.6, which declares peer dependencies on Angular 22 (`^22.1.0`), and `chart.js` 4.6.4. The examples use standalone components, signal inputs, `inject()` and the `@if` and `@for` control flow. Check the installed versions with `npm ls primeng chart.js` before you copy a snippet, because the chart component changes between PrimeNG releases.

## 5: How do you install p-chart and Chart.js?

Install both packages. PrimeNG does not list `chart.js` as a dependency or peer dependency, so the app must add it.

```bash
npm install primeng chart.js
```

If you use a theme preset, install `@primeuix/themes` as well, because the theme is separate from the chart component.

## 6: Why must you install chart.js yourself?

PrimeNG keeps its dependency list short, and the chart engine is a separate package that you may already use in other parts of the app. Because `primeng` does not declare `chart.js`, your package manager does not add it for you, and the build fails with a module-not-found error if you skip it. Install the same major version of `chart.js` that the PrimeNG release was built and tested with, and check it in the lock file after upgrades.

## 7: Which class do you import for p-chart in a standalone component?

Import `UIChart` from the `primeng/chart` subpath and add it to the `imports` array. The selector is `p-chart`, and the class name is the one to use in `imports`.

```ts
import { Component } from "@angular/core";
import { UIChart } from "primeng/chart";

@Component({
  selector: "app-sales-chart",
  imports: [UIChart],
  templateUrl: "./sales-chart.html",
})
export class SalesChartComponent {}
```

## 8: What is ChartModule and when would you use it?

`ChartModule` is the NgModule wrapper around `UIChart`. It is the legacy option for apps that still use NgModules, and standalone apps should import `UIChart` directly. Both give you the same `p-chart` element.

```ts
import { NgModule } from "@angular/core";
import { ChartModule } from "primeng/chart";

@NgModule({
  imports: [ChartModule],
})
export class ReportsModule {}
```

## 9: How do you render a basic bar chart with p-chart?

Set the `type`, `data` and `options` inputs, and give the chart a height in a container. The data object follows the Chart.js shape, with `labels` and a `datasets` array.

```ts
import { Component } from "@angular/core";
import { UIChart } from "primeng/chart";
import type { ChartData, ChartOptions } from "primeng/types/chart";

@Component({
  selector: "app-monthly-bars",
  imports: [UIChart],
  template: `
    <div style="height: 320px">
      <p-chart type="bar" [data]="data" [options]="options" />
    </div>
  `,
})
export class MonthlyBarsComponent {
  readonly data: ChartData<"bar"> = {
    labels: ["Jan", "Feb", "Mar"],
    datasets: [{ label: "Orders", data: [12, 19, 8] }],
  };

  readonly options: ChartOptions<"bar"> = {
    plugins: { legend: { display: true } },
  };
}
```

## 10: Which values can the type input take?

The `type` input accepts a union defined in `primeng/types/chart`: `'bar'`, `'line'`, `'scatter'`, `'bubble'`, `'pie'`, `'doughnut'`, `'polarArea'` and `'radar'`. The compiler rejects other strings, so a typo such as `'barchart'` fails at build time when the template is type-checked. Use the `ChartType` type from the same module when you store the type in a variable.

## 11: What shape does the data input expect?

It expects a Chart.js `ChartData` object: an optional `labels` array and a `datasets` array. Each dataset has its own `data` array and optional styling such as `backgroundColor`, `borderColor` and `label`. For scatter and bubble charts, each point is an object with `x` and `y` values, and bubble points also need `r`.

## 12: What do labels and datasets do in the data object?

`labels` names the categories on the category axis or the slices of a pie. Each entry in `datasets` is one series, and its `data` array must line up with `labels` by index. The `label` of a dataset appears in the legend and in tooltips, so give every series a readable name.

## 13: What does the options input do?

It takes a Chart.js options object, such as `plugins`, `scales`, `animation` and `responsive`. p-chart passes it to Chart.js with a few changes of its own (see the question about responsive and aspect ratio). Keep options in a field or a signal, not an inline object in the template, so you do not create a new object on each change detection pass.

## 14: How do you set the width and height of a chart?

Use the `width` and `height` inputs, which accept CSS length strings such as `'100%'` or `'320px'`. They apply to the component's host element and the canvas. If you omit them, the chart fills its container, and you control the size with CSS on the parent.

```html
<p-chart type="line" [data]="data" width="100%" height="360px" />
```

## 15: What does the responsive input control?

The `responsive` input defaults to `true`, which lets Chart.js resize the canvas when its container changes size. Set it to `false` only when the chart must keep a fixed pixel size. A `booleanAttribute` transform makes `responsive` work as a bare attribute, so `<p-chart responsive="false">` and `[responsive]="false"` both disable it.

## 16: Why does a responsive chart need a sized container?

A responsive canvas takes its size from its parent. If the parent has no height, the canvas can collapse to a few pixels or grow without limit, depending on the layout. Give the chart a fixed height on a wrapper, or pass a `height` input, so the chart has room to draw.

## 17: How do you make a line chart?

Set `type` to `'line'` and pass one or more datasets. The line chart reads the same data shape as the bar chart, and dataset options such as `tension` and `fill` control how the line looks.

```ts
readonly lineData: ChartData<'line'> = {
  labels: ['Week 1', 'Week 2', 'Week 3', 'Week 4'],
  datasets: [
    { label: 'Signups', data: [40, 52, 48, 70], tension: 0.3, fill: false },
  ],
};
```

## 18: How do you make a pie chart?

Set `type` to `'pie'` and give one dataset whose `data` holds the slice values. Set `backgroundColor` to an array so each slice has its own color, and use `labels` for the slice names.

```ts
readonly pieData: ChartData<'pie'> = {
  labels: ['Email', 'Search', 'Social'],
  datasets: [
    {
      data: [300, 150, 90],
      backgroundColor: ['#4f46e5', '#0891b2', '#db2777'],
    },
  ],
};
```

## 19: How do you make a doughnut chart?

Set `type` to `'doughnut'`, which takes the same data as a pie. The hole size comes from the Chart.js `cutout` option, which you set in `options` as a percentage string or a number of pixels.

```ts
readonly doughnutOptions: ChartOptions<'doughnut'> = {
  cutout: '65%',
};
```

## 20: How do you make a polar area chart?

Set `type` to `'polarArea'`. Each data value draws a wedge whose radius shows the value, and each wedge takes its color from the dataset's `backgroundColor` array, so give one color per data point.

## 21: How do you make a radar chart?

Set `type` to `'radar'`. Each label becomes a spoke, and each dataset becomes a shape drawn across the spokes. Radar charts work best with three to eight spokes, because more spokes make the shape hard to read.

## 22: How do you make a scatter chart?

Set `type` to `'scatter'`. Each point in the dataset is an object with `x` and `y` numbers. Scatter charts do not use `labels` for the x values, so the axes are numeric.

```ts
readonly scatterData: ChartData<'scatter'> = {
  datasets: [
    {
      label: 'Height vs weight',
      data: [
        { x: 160, y: 55 },
        { x: 172, y: 70 },
        { x: 181, y: 82 },
      ],
    },
  ],
};
```

## 23: How do you make a bubble chart?

Set `type` to `'bubble'`. Each point needs `x`, `y` and `r`, where `r` is the radius in pixels. Use bubble charts when a third value matters, and keep the largest radius small enough that bubbles do not cover each other.

## 24: How do you hide the legend?

Set `plugins.legend.display` to `false` in the options. The legend is part of the Chart.js plugin system, so the same `plugins` key controls the title, tooltip and legend.

```ts
readonly options: ChartOptions<'bar'> = {
  plugins: { legend: { display: false } },
};
```

## 25: How do you move the legend to another side?

Set `plugins.legend.position` to `'top'`, `'bottom'`, `'left'` or `'right'`. For a narrow screen, `'bottom'` usually leaves more room for the plot.

```ts
readonly options: ChartOptions<'bar'> = {
  plugins: { legend: { position: 'bottom' } },
};
```

## 26: How do you add a chart title?

Use the Chart.js `plugins.title` option, with `display: true` and a `text` string. The title is drawn on the canvas, so it is not announced by screen readers unless you also put the text in the page or in `ariaLabel`.

```ts
readonly options: ChartOptions<'bar'> = {
  plugins: {
    title: { display: true, text: 'Orders per month' },
  },
};
```

## 27: How do you set the colors of the datasets?

Set `backgroundColor` for filled shapes such as bars, slices and areas, and `borderColor` for outlines and lines. Pass a single color for one series, or an array with one color per data point when a pie or doughnut needs different slices.

## 28: How do you make a stacked bar chart?

Set `scales.x.stacked` and `scales.y.stacked` to `true` in the options. Each dataset then sits on top of the previous one in the same category, so the total height of a column shows the sum of its parts.

```ts
readonly stackedOptions: ChartOptions<'bar'> = {
  scales: {
    x: { stacked: true },
    y: { stacked: true },
  },
};
```

## 29: How do you hide the grid lines of an axis?

Set `grid.display` to `false` on that axis. The grid belongs to the scale, so set it on `scales.x.grid` or `scales.y.grid`, not on the chart as a whole.

## 30: How do you set the minimum and maximum of an axis?

Set `min` and `max` on the scale, for example `scales.y.min` and `scales.y.max`. A fixed range keeps a chart comparable across pages, but a hard-coded maximum can clip data that grows later, so compute it from the data when the range must follow the values.

## 31: What does the animation option do?

It controls how a chart animates when it first draws and when its data changes. Set `animation: false` to skip animation, or give it a `duration` in milliseconds. Turning animation off is a common choice for dashboards that update often and for print output.

## 32: How do you turn off the tooltips?

Set `plugins.tooltip.enabled` to `false`. The tooltip is a Chart.js plugin, so the same key works whether you use p-chart or the Chart.js API directly.

## 33: How do you change the text of a tooltip?

Add a function under `plugins.tooltip.callbacks.label`. The callback gets the tooltip item and returns a string, so you can add units or format a number. Chart.js calls the callback for each item when the user hovers over an element.

```ts
readonly options: ChartOptions<'bar'> = {
  plugins: {
    tooltip: {
      callbacks: {
        label: (ctx) => `${ctx.dataset.label}: ${ctx.formattedValue} orders`,
      },
    },
  },
};
```

## 34: Which user action fires the onDataSelect event?

A click on the canvas. p-chart listens for `click` on the `<canvas>` element and reads the element nearest to the click point. Touch input comes through as a click, and keyboard navigation does not fire the event in this version, so provide another way to reach the same data.

## 35: How do you listen to the onDataSelect event?

Bind to the `onDataSelect` output in the template. The event payload has the original browser event, the selected chart element and the dataset array, so you can use the element index to find the data point.

```html
<p-chart
  type="bar"
  [data]="data"
  [options]="options"
  (onDataSelect)="onSelect($event)"
/>
```

## 36: What does the ariaLabel input do?

It sets the `aria-label` attribute on the canvas, which the component renders with `role="img"`. Write a short sentence that describes the chart's main finding, such as "Orders grew each month from January to April." The label is what a screen reader reads when the user reaches the chart.

## 37: What does the ariaLabelledBy input do?

It sets `aria-labelledby` on the canvas, so the chart takes its name from one or more element IDs on the page. Use it when a visible heading already names the chart, so the text is not repeated in a second place.

```html
<h2 id="orders-title">Orders per month</h2>
<p-chart type="bar" [data]="data" ariaLabelledBy="orders-title" />
```

## 38: Which element does p-chart render in the DOM?

The host element is `<p-chart>`, which has the `p-chart` class. Inside it sits one `<canvas>` element. Chart.js draws on the canvas, and p-chart keeps a reference to it through `getCanvas()`.

## 39: Which CSS class does p-chart add?

The root class is `p-chart`, and PrimeNG applies it to the host element through its style hook. Use this class in global CSS to target every chart, or use a pass-through hook when you need a class on the canvas.

## 40: How do you add your own class to a chart?

Put a class on the element in the template, such as `<p-chart class="orders-chart" ...>`. The host keeps PrimeNG's own class, and your class is added next to it. Keep the rule in a component stylesheet or a global stylesheet, depending on how far the style should reach.

## 41: Can p-chart read signal values in its inputs?

Yes. The inputs are signal inputs, so you can bind a signal call in the template, such as `[data]="chartData()"`, and the chart reads the latest value. You can also pass a computed signal, and PrimeNG reacts when the value changes.

```ts
readonly rows = signal<number[]>([3, 5, 8]);
readonly chartData = computed<ChartData<'bar'>>(() => ({
  labels: ['A', 'B', 'C'],
  datasets: [{ label: 'Count', data: this.rows() }],
}));
```

## 42: What happens when you omit the type input?

The chart is not created. The component returns early in `initChart()` when it has no `type` or no `data`, so the canvas stays blank. Always set `type` in the template, or set a default in the component that renders the chart.

## 43: How do you show a chart only after its data loads?

Wrap the chart in an `@if` block that checks the data signal, so the component is created once the data is ready. The loading text shows in the meantime, and the canvas never sits empty while the request is in flight.

```html
@if (chartData(); as data) {
<p-chart type="line" [data]="data" height="300px" />
} @else {
<p>Loading...</p>
}
```

## 44: What does the label of a dataset do?

It names the series in the legend and in the tooltip, so users read it when they compare values. Give each dataset a short, clear name rather than an internal code such as `ds_1`.

## 45: How do you format numbers on the axis?

Add a `ticks.callback` function to the scale, and format the value with `Intl.NumberFormat`. The callback receives the tick value, so you can show currency, percentages or compact numbers without changing the data.

```ts
readonly options: ChartOptions<'bar'> = {
  scales: {
    y: {
      ticks: {
        callback: (value) =>
          new Intl.NumberFormat('en-US', { notation: 'compact' }).format(Number(value)),
      },
    },
  },
};
```

## 46: How do you draw a horizontal bar chart?

Set `indexAxis` to `'y'` in the options of a bar chart. Chart.js then places the categories on the vertical axis and draws the bars from left to right. Horizontal bars suit long category names because the labels have more room.

```ts
readonly horizontalOptions: ChartOptions<'bar'> = {
  indexAxis: 'y',
};
```

## 47: What does maintainAspectRatio do in p-chart?

Chart.js uses it to keep the width and height in proportion. p-chart sets it to `false` when the chart is responsive and you pass a `width` or a `height`, so the chart fills the exact box you gave it. Without an explicit size, Chart.js keeps its default aspect ratio.

## 48: How do you update a chart after its data changes?

Give the chart a new data object. Assign a new reference to a signal or a field, and the `data` input changes, which makes p-chart rebuild the chart. Mutating the existing arrays alone does not trigger a change, so use the update path in the advanced questions when you want to avoid a full rebuild.

```ts
readonly chartData = signal<ChartData<'line'>>({
  labels: [],
  datasets: [{ label: 'Latency', data: [] }],
});

addPoint(value: number): void {
  const current = this.chartData();
  this.chartData.set({
    labels: [...(current.labels ?? []), String(current.labels?.length ?? 0)],
    datasets: [{ ...current.datasets[0], data: [...current.datasets[0].data, value] }],
  });
}
```

## 49: How do you make the chart readable on a phone?

Use a taller container on small screens, reduce the number of ticks, and move the legend to the bottom. Chart.js takes plain numbers for font sizes, so pick smaller values for narrow widths in your own code. Test the chart at the real phone width, because a chart that looks fine on a desktop can lose its labels on a narrow screen.

## 50: What do you see when the chart has no data points?

Chart.js draws the axes and the legend with no shapes in the plot area, so the page shows an empty frame. Show a visible empty state in your template when the arrays are empty, and do not rely on the blank canvas to tell users that nothing is there.

# Moderate Questions (51-100)

## 51: How does p-chart react when its data or options change?

An internal effect watches the `data` and `options` inputs. When either one gets a new value and the chart has already been created, the effect calls `reinit()`, which destroys the Chart.js instance and builds a new one. Each change therefore costs a full chart rebuild, so keep the object references stable unless the data really changed.

## 52: What is the difference between refresh() and reinit()?

`refresh()` calls `chart.update()` on the existing Chart.js instance, so it redraws the current data and options without rebuilding the chart. `reinit()` destroys the instance and calls `initChart()` again, so it reads the current `type`, `data`, `options` and `plugins` inputs from scratch. Use `refresh()` after you change arrays in place, and `reinit()` after you change the chart's configuration.

## 53: How do you call refresh() or reinit() from a parent component?

Get the component instance with a view query and call the method on it. `UIChart` is the class to query, and `refresh()` and `reinit()` are public methods.

```ts
import { Component, viewChild } from "@angular/core";
import { UIChart } from "primeng/chart";

@Component({
  selector: "app-live-chart",
  imports: [UIChart],
  template: `<p-chart #chart type="line" [data]="data" />`,
})
export class LiveChartComponent {
  readonly chart = viewChild.required<UIChart>("chart");

  redraw(): void {
    this.chart().refresh();
  }
}
```

## 54: Why does changing the type input not redraw the chart?

The internal effect reads only `data` and `options`, so a change to `type` alone does not trigger `reinit()`. Change `type` together with a new `data` or `options` value, or remove the chart with an `@if` block and render it again. Treat `type` as a value that is set once per chart.

## 55: Why does p-chart change the options object I pass in?

`initChart()` takes the object returned by the `options` input and sets `responsive` and, when a size is given, `maintainAspectRatio` on it before it creates the chart. The object you wrote therefore gains those keys. If you share one options object between several charts, pass a copy, such as `{ ...baseOptions }`, so each chart gets its own object.

## 56: When does p-chart read the plugins input?

It reads `plugins` only when it creates the chart. The effect does not track `plugins`, so a new array alone does not rebuild the chart. A later `reinit()` or a change to `data` or `options` reads the current array, so the new plugins take effect at that point.

## 57: How do you write an inline Chart.js plugin for p-chart?

Write a `Plugin` object with an `id` and one or more hook functions, such as `afterDraw`, and pass an array of plugins to the `plugins` input. Keep the array in a field, so the template does not create a new array on each change.

```ts
import { Component } from "@angular/core";
import { Plugin } from "chart.js";
import { UIChart } from "primeng/chart";

const whiteBackground: Plugin = {
  id: "whiteBackground",
  beforeDraw(chart) {
    const { ctx, width, height } = chart;
    ctx.save();
    ctx.globalCompositeOperation = "destination-over";
    ctx.fillStyle = "#ffffff";
    ctx.fillRect(0, 0, width, height);
    ctx.restore();
  },
};

@Component({
  selector: "app-plugin-chart",
  imports: [UIChart],
  template: `<p-chart type="bar" [data]="data" [plugins]="plugins" />`,
})
export class PluginChartComponent {
  readonly plugins = [whiteBackground];
  readonly data = { labels: ["A"], datasets: [{ label: "X", data: [1] }] };
}
```

## 58: How do you draw text in the middle of a doughnut chart?

Write a plugin whose `afterDraw` hook reads the chart area and draws text on `chart.ctx`. Use `chart.chartArea` to find the middle of the plot, and set the font and alignment before you call `fillText`.

```ts
import { Plugin } from "chart.js";

export const centerText: Plugin<"doughnut", { text: string }> = {
  id: "centerText",
  afterDraw(chart, _args, options) {
    const { ctx, chartArea } = chart;
    const x = (chartArea.left + chartArea.right) / 2;
    const y = (chartArea.top + chartArea.bottom) / 2;
    ctx.save();
    ctx.font = "600 20px sans-serif";
    ctx.textAlign = "center";
    ctx.textBaseline = "middle";
    ctx.fillText(options.text, x, y);
    ctx.restore();
  },
};
```

## 59: How do you type a plugin for p-chart?

Use the `ChartPlugin` type from `primeng/types/chart`. It is the Chart.js `Plugin` type with a default options shape of `Record<string, any>`, and it avoids the internal type that Chart.js does not export. You can also pass a generic chart type, such as `ChartPlugin<'doughnut'>`, to restrict the plugin to one chart type.

```ts
import type { ChartPlugin } from "primeng/types/chart";

export const gridHighlight: ChartPlugin<"bar"> = {
  id: "gridHighlight",
  beforeDraw(chart) {
    void chart;
  },
};
```

## 60: What is the difference between ChartOptions and ChartOptionsBase?

`ChartOptionsBase` is an interface that extends the Chart.js `ChartOptions` for the general chart type, so it accepts any chart type's keys. `ChartOptions<'bar'>` is the typed form that checks the keys for one chart type, and it falls back to `ChartOptionsBase` when you pass no type argument. Prefer the typed form, because the compiler then flags an option such as `cutout` on a bar chart.

## 61: How do you type the data input for a chart?

Use the `ChartData` type with the chart type and, when needed, the data and label types. The generic form is `ChartData<'bar', number[], string>`, which means bar chart, numeric values, and string labels. A typed data object catches a mistake such as a bubble point passed to a line chart.

## 62: How do you find which data point the user clicked?

The `element` field of the `onDataSelect` event is the nearest hit from Chart.js, and it carries an `index` and a `datasetIndex`. Chart.js types the payload as `unknown` in PrimeNG, so cast it to the shape you expect, then read the label or value from your own data.

```ts
import { Component, signal } from "@angular/core";
import { ChartDataSelectEvent } from "primeng/types/chart";

interface HitElement {
  index: number;
  datasetIndex: number;
}

@Component({
  selector: "app-select-chart",
  template: `<p-chart
    type="bar"
    [data]="data"
    (onDataSelect)="onSelect($event)"
  />`,
})
export class SelectChartComponent {
  readonly labels = ["Jan", "Feb", "Mar"];
  readonly data = {
    labels: this.labels,
    datasets: [{ label: "Orders", data: [4, 9, 6] }],
  };
  readonly selected = signal<string | null>(null);

  onSelect(event: ChartDataSelectEvent): void {
    const hit = event.element as HitElement;
    this.selected.set(this.labels[hit.index] ?? null);
  }
}
```

## 63: Why does a click on the legend not fire onDataSelect?

The event reads only data elements under the pointer, and the legend is not a data element. Chart.js still handles the legend click and toggles the dataset's visibility, so the chart changes even though `onDataSelect` does not emit. Use the legend for visibility and the event for data detail.

## 64: How do you show the label of a selected bar?

Read the index from the event element and look up the matching label in your own data. Keep the labels in a field, so the lookup works without reading the Chart.js internal data.

## 65: How do you export a chart as a PNG file?

Call `getBase64Image()` on a view reference to the chart. It returns a data URL that starts with `data:image/png;base64,`, which you can set as the `href` of a link with a `download` attribute.

```ts
download(chart: UIChart): void {
  const link = document.createElement('a');
  link.href = chart.getBase64Image();
  link.download = 'orders.png';
  link.click();
}
```

## 66: When does getBase64Image return an empty string?

It returns an empty string when the Chart.js instance does not exist yet, for example before the view initializes, when the `type` or `data` input is missing, or on the server, where no chart is created. Check the returned value before you build a download link.

## 67: Why is generateLegend() broken in PrimeNG 22?

`UIChart.generateLegend()` calls `this.chart.generateLegend()`, which Chart.js 4 does not provide. Chart.js 4.6.4 does not define that method, so the call throws a `TypeError` at runtime. Do not call it in PrimeNG 22, and build your own legend instead, as shown in the next question.

## 68: How do you build a custom HTML legend for p-chart?

Read the datasets from `chart.data.datasets`, render your own list, and toggle visibility with `setDatasetVisibility`, which exists in Chart.js 4. Escape the dataset labels with Angular's text binding, because they can come from user input. Call `chart.update()` after you change visibility, so the canvas redraws.

```ts
import { Component, viewChild } from "@angular/core";
import { UIChart } from "primeng/chart";

@Component({
  selector: "app-custom-legend",
  imports: [UIChart],
  template: `
    <p-chart
      #chart
      type="bar"
      [data]="data"
      [options]="{ plugins: { legend: { display: false } } }"
    />
    <ul>
      @for (item of legend; track $index) {
        <li>
          <button type="button" (click)="toggle($index)">
            {{ item.label }}
          </button>
        </li>
      }
    </ul>
  `,
})
export class CustomLegendComponent {
  readonly chart = viewChild.required<UIChart>("chart");
  readonly data = {
    labels: ["Jan", "Feb"],
    datasets: [
      { label: "Orders", data: [5, 8] },
      { label: "Refunds", data: [1, 2] },
    ],
  };
  readonly legend = this.data.datasets.map((d) => ({ label: d.label }));

  toggle(index: number): void {
    const instance = this.chart().chart;
    if (!instance) return;
    instance.setDatasetVisibility(index, !instance.isDatasetVisible(index));
    instance.update();
  }
}
```

## 69: How does the default legend click work?

Chart.js ships a default `legend.onClick` handler that toggles the clicked dataset. The chart redraws without that series, and the legend item is shown as struck through. Override `plugins.legend.onClick` only when you need different behavior, for example to show one series at a time.

## 70: How do you hide a dataset from code?

Get the Chart.js instance from the `chart` property of the p-chart component, then call `setDatasetVisibility(index, false)` and `update()`. The `chart` property is public and holds `null` until the view initializes, so check it before you use it.

## 71: How do you draw a bar and a line in one chart?

Keep the chart `type` as `'bar'` and set `type: 'line'` on one dataset. Chart.js draws each dataset with its own controller, so the bars and the line share one set of axes. Type the data as `ChartData<'bar' | 'line'>` so that the compiler accepts the mixed datasets.

```ts
import type { ChartData } from "primeng/types/chart";

export const mixed: ChartData<"bar" | "line"> = {
  labels: ["Jan", "Feb", "Mar"],
  datasets: [
    { type: "bar", label: "Revenue", data: [120, 150, 110] },
    {
      type: "line",
      label: "Target",
      data: [130, 130, 130],
      borderColor: "#dc2626",
    },
  ],
};
```

## 72: How do you show dates on a time axis?

Set the x scale `type` to `'time'` and choose a `time.unit` such as `'day'`. The time scale needs a date adapter, so the answer in the next question covers that setup. Pass the x values as date strings or timestamps in the data points.

```ts
import type { ChartOptions } from "primeng/types/chart";

export const timeOptions: ChartOptions<"line"> = {
  scales: {
    x: {
      type: "time",
      time: { unit: "day" },
    },
  },
};
```

## 73: Why does the time scale need a date adapter?

Chart.js does not include a date library. The time scale reads and formats dates through an adapter, so you must install one, such as `chartjs-adapter-date-fns`, together with its date library, and import it once before the chart is created. Without an adapter, the time scale fails to render. Check the adapter's current docs for the exact install steps.

## 74: How do you use decimation for large line charts?

Set `plugins.decimation` to `{ enabled: true, algorithm: 'min-max' }` for line charts. Chart.js reduces the number of drawn points while it keeps the peaks and troughs. Decimation expects the points sorted by x. For large data, Chart.js also recommends `parsing: false` and `normalized: true`, which the snippet sets.

```ts
import type { ChartOptions } from "primeng/types/chart";

export const decimatedOptions: ChartOptions<"line"> = {
  parsing: false,
  normalized: true,
  plugins: {
    decimation: { enabled: true, algorithm: "min-max" },
  },
};
```

## 75: What does parsing: false change?

It tells Chart.js not to parse each value, so the chart reads the data as it is. The data must then use the same shape Chart.js expects for the chart type, such as `{ x, y }` objects. The change saves time on large data sets, and it is one of the main levers for speed in the advanced section.

## 76: How do you push live values into a line chart?

Keep the labels and values in arrays that stay the same object, add the new values to those arrays, and call `refresh()`. Because the `data` reference does not change, p-chart does not rebuild the chart, and `refresh()` only redraws it.

```ts
import { Component, viewChild } from "@angular/core";
import { ChartData } from "primeng/types/chart";
import { UIChart } from "primeng/chart";

@Component({
  selector: "app-live-latency",
  imports: [UIChart],
  template: `<p-chart #chart type="line" [data]="data" height="260px" />`,
})
export class LiveLatencyComponent {
  readonly chart = viewChild.required<UIChart>("chart");
  readonly labels: string[] = [];
  readonly values: number[] = [];
  readonly data: ChartData<"line"> = {
    labels: this.labels,
    datasets: [{ label: "Latency (ms)", data: this.values }],
  };

  push(value: number): void {
    this.labels.push(new Date().toLocaleTimeString());
    this.values.push(value);
    this.chart().refresh();
  }
}
```

## 77: How do you keep a rolling window of points?

Remove the oldest entries from the front of the same arrays when the length passes your limit, then call `refresh()`. Using `shift()` and `push()` keeps the array references, so the chart stays in place. Pick a window size that the screen can show, usually 60 to 300 points for a line chart.

## 78: How do you switch chart colors for dark mode?

Build the options from a function that takes the current mode, and pass a new options object when the mode changes. p-chart rebuilds the chart when the `options` input changes, so the new colors apply on the next draw. Chart.js reads colors when it draws, so a CSS change alone does not repaint the canvas.

```ts
import { Component, computed, signal } from "@angular/core";
import { UIChart } from "primeng/chart";
import { ChartOptions } from "primeng/types/chart";

function buildOptions(dark: boolean): ChartOptions<"line"> {
  const text = dark ? "#e2e8f0" : "#334155";
  const grid = dark ? "#334155" : "#e2e8f0";
  return {
    color: text,
    scales: {
      x: { ticks: { color: text }, grid: { color: grid } },
      y: { ticks: { color: text }, grid: { color: grid } },
    },
    plugins: { legend: { labels: { color: text } } },
  };
}

@Component({
  selector: "app-themed-chart",
  imports: [UIChart],
  template: `<p-chart type="line" [data]="data" [options]="options()" />`,
})
export class ThemedChartComponent {
  readonly data = {
    labels: ["Mon", "Tue"],
    datasets: [{ label: "Visits", data: [3, 5] }],
  };
  readonly dark = signal(false);
  readonly options = computed(() => buildOptions(this.dark()));
}
```

## 79: How do you read a color from a CSS variable for a chart?

Call `getComputedStyle` on the document root and read the custom property with `getPropertyValue`. Trim the result, because the value often has leading spaces. Read the value after the theme class is applied, otherwise you get the value from the previous theme.

```ts
function cssVar(name: string): string {
  return getComputedStyle(document.documentElement)
    .getPropertyValue(name)
    .trim();
}

const brand = cssVar("--brand-color") || "#4f46e5";
```

## 80: How do you re-apply chart colors when the app theme changes?

Listen for the theme change in your app, then rebuild the options with the new colors, as shown in the dark mode question. If your app uses PrimeNG's dark mode, the theme option `darkModeSelector` names the class that enables dark mode. Read that class from the document when you set up the options, so the chart and the rest of the page agree.

## 81: Can PrimeNG design tokens style the chart itself?

Not in PrimeNG 22.1.6. The package has no chart style module in `@primeuix/styles`, so there are no chart-specific tokens. PrimeNG styles only the `p-chart` root class and the inline `display`, `position`, `width` and `height` of the host. Colors in the canvas come from your Chart.js options, so read the token values through CSS variables if you want the chart to match the theme.

## 82: How do you pass attributes to the canvas with pt?

Use the `pt` input with a `canvas` key. Pass attributes such as `class`, and PrimeNG applies them to the `<canvas>` element that Chart.js draws on. Pass-through keeps the change out of your global stylesheet.

```html
<p-chart type="bar" [data]="data" [pt]="{ canvas: { class: 'rounded-lg' } }" />
```

## 83: Which pt keys does p-chart support?

The `ChartPassThroughOptions` type has three keys: `host`, `root` and `canvas`. In the current implementation, `host` and `root` both apply to the `<p-chart>` element, because the host directive and the root class sit on the same node, while `canvas` applies to the `<canvas>` child. Use `canvas` for canvas-level attributes, and `host` for attributes on the element that wraps the chart.

## 84: How do you give a chart a white background in PNG exports?

Chart.js exports a transparent canvas by default, so the PNG can look wrong on a dark page. Add a small plugin that fills the canvas behind the chart, with `globalCompositeOperation` set to `destination-over`. Include the plugin in the `plugins` input, and the export and the on-screen chart then match.

## 85: How do you size a chart inside a flex or grid layout?

Give the wrapper an explicit height and set `min-width: 0` on the flex child, so long labels do not push the layout wider than its column. In a grid, use a fixed row height or `minmax(0, 1fr)` columns, because the chart reads the width of its container when it draws.

```css
.chart-card {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.chart-card .chart-body {
  position: relative;
  height: 320px;
}
```

## 86: What goes wrong with a chart inside a hidden tab?

A chart created while its container has `display: none` has zero width and height, so the canvas is drawn at the wrong size. Create the chart when the tab opens by putting it inside an `@if` block tied to the active tab. If the chart already exists, call `chart.resize()` on the Chart.js instance after the tab opens.

```ts
onTabShown(chart: UIChart): void {
  chart.chart?.resize();
}
```

## 87: How do you show several charts on one page?

Give each `p-chart` its own data and options, and let each one create its own canvas. The charts are independent, so a change to one does not redraw the others. Watch out for shared options objects, because p-chart writes `responsive` and `maintainAspectRatio` into the object you pass, so copy the base options for each chart.

## 88: How do you set the default font for every chart?

Set the values on the `defaults` object that Chart.js exports, such as `defaults.font.family` and `defaults.font.size`. The defaults apply to every chart created after you set them, including charts from other parts of the app, so set them once in the app's startup code.

```ts
import { defaults } from "chart.js";

defaults.font.family = "Inter, system-ui, sans-serif";
defaults.font.size = 13;
```

## 89: How do you localize the numbers and dates in a chart?

Format the tick and tooltip values with `Intl.NumberFormat` and `Intl.DateTimeFormat` in the callbacks, using the locale from your app. Chart.js does not translate the labels for you, so pass them in the locale you want. Keep the format functions in one place, so the axis and the tooltip agree.

## 90: How do you show a tooltip value as currency?

Create one `Intl.NumberFormat` with `style: 'currency'` and the currency code, then call its `format` method from the tooltip label callback. Reuse the formatter, because creating one per tooltip is slower.

```ts
const money = new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' });

readonly options: ChartOptions<'bar'> = {
  plugins: {
    tooltip: {
      callbacks: {
        label: (ctx) => `${ctx.dataset.label}: ${money.format(Number(ctx.parsed.y))}`,
      },
    },
  },
};
```

## 91: How do you make a chart accessible to screen reader users?

Set `ariaLabel` or `ariaLabelledBy` on the canvas, and show the same numbers in a visible table or list next to it. The canvas has `role="img"`, so the table gives people who cannot see the drawing the full data. Link the two with `aria-describedby` when the table is not next to the chart.

## 92: What do keyboard users get from p-chart?

The canvas is not focusable, and the `onDataSelect` event fires only from mouse or touch clicks. A keyboard user cannot pick a data point or hover for a tooltip. Provide the same data in a list or a table that people can tab through, and treat the chart as a visual summary.

## 93: How do you unit test a p-chart component?

Use TestBed with your test runner, and mock the `chart.js/auto` module that PrimeNG imports, so the test does not need a real canvas. Assert on the component's own state, such as the data it passes, and check the host element is rendered. Mocking keeps the test fast and independent of the chart drawing.

```ts
import { vi } from "vitest";

vi.mock("chart.js/auto", () => {
  class FakeChart {
    update = vi.fn();
    destroy = vi.fn();
  }
  return { default: FakeChart };
});
```

## 94: How do you deal with the missing canvas in jsdom?

jsdom does not implement a real canvas, so `getContext` returns `null` or logs a "not implemented" error. Either mock `chart.js/auto` as in the previous question, or stub `HTMLCanvasElement.prototype.getContext` so it returns a small fake context. Use the mock approach when you assert on the chart's configuration, and the context stub when you need the real Chart.js code to run.

## 95: How do you test that a click emits onDataSelect?

Mock the Chart.js instance so that `getElementsAtEventForMode` returns one hit, then dispatch a click on the canvas and check the output. The component calls that method inside `onCanvasClick`, so the mock must return an array with an `element` shape that the component reads.

```ts
const fake = {
  getElementsAtEventForMode: vi.fn(() => [{ index: 1, datasetIndex: 0 }]),
};

const canvas = fixture.nativeElement.querySelector(
  "canvas",
) as HTMLCanvasElement;
canvas.dispatchEvent(new MouseEvent("click"));
```

## 96: Does p-chart work with server-side rendering?

Yes, as long as you do not expect a drawn chart in the server output. The component checks `isPlatformBrowser` before it creates the Chart.js instance, so the server sends the wrapper and the empty canvas, and the browser draws the chart after hydration. Reserve the chart's height in CSS, so the page does not jump when the chart appears.

## 97: What does the platform check in p-chart do?

It stops `initChart()` from running on the server, because Chart.js needs a real canvas and a browser window. The check uses the `PLATFORM_ID` token that the base component injects. The module is still loaded on the server, so keep the chart code out of the critical path when you can.

## 98: How do you avoid a hydration mismatch with a chart?

Make sure the server and the browser render the same DOM. Do not generate random IDs or `Date.now()` values in the template, because they differ between the two renders. For `ariaLabelledBy`, use an ID that is fixed in the template or built from an input, not from a random generator.

## 99: How do you stop the layout from jumping when a chart loads?

Put the chart in a wrapper with a fixed height, so the space is reserved before the canvas draws. The canvas then fills the space that already exists. Use a skeleton or an empty placeholder with the same height while the data loads.

## 100: How do you clean up a chart when its component is destroyed?

p-chart does this for its own chart. The base class calls `onDestroy()` from `ngOnDestroy`, and that destroys the Chart.js instance and sets it to `null`. If you create your own Chart.js instance outside p-chart, call its `destroy()` in your own `ngOnDestroy` or with `DestroyRef`.

# Advanced Questions (101-150)

## 101: Why can an input object cause extra chart rebuilds?

The effect reruns whenever the `data` or `options` input gets a different object reference, even when the contents are the same. A `computed` that returns a fresh object on each read, or an object literal built in a method called from the template, creates a new reference every time. Each new reference then triggers `reinit()`, so keep these values in a `computed` that only depends on the real inputs, or in a field.

```ts
readonly chartData = computed<ChartData<'bar'>>(() => ({
  labels: this.labels(),
  datasets: [{ label: 'Orders', data: this.orders() }],
}));
```

## 102: What is the CHART_INSTANCE token for?

PrimeNG provides the chart instance under an internal injection token, and a nested PrimeNG component can look it up through the `$pcChart` property. This is an internal wiring detail of the PrimeNG component tree. Do not depend on it in application code, because the token and property names are not part of the public API.

## 103: How do OnPush and ViewEncapsulation.None affect p-chart?

The chart uses `OnPush`, so Angular checks it only when an input reference changes or a signal it reads updates. That is why a mutated array needs a `refresh()` call, and a new reference is needed for a rebuild. The component uses `ViewEncapsulation.None`, so its styles are not scoped, and a selector written for `p-chart` in a global stylesheet applies to every chart in the app.

## 104: Does p-chart work with zoneless Angular?

Yes, the inputs are signals and the internal effect reruns on signal changes, so it does not need Zone.js. Chart.js itself runs outside Angular, such as during animations and resizes, and it does not need change detection. The risk is in your handler code: if the `onDataSelect` handler updates a plain field, a zoneless app does not repaint the page, so store that state in a signal.

## 105: How do you avoid redraws on every change detection pass?

Keep the references stable: store the options and plugins in fields, use `computed` for derived data, and avoid calling functions in the template that return new objects. Angular's change detection then does not change the inputs, and p-chart does nothing. Measure with the Angular DevTools profiler or a counter in a `computed`, not with guesses.

## 106: What does a full chart rebuild cost?

Each `reinit()` destroys the Chart.js instance, releases its canvas state and listeners, and runs the entry animation again. On a page with many charts or fast updates, the rebuilds add up to visible flicker and extra CPU time. Use an in-place update when the chart shape stays the same.

## 107: How do you update data without rebuilding the chart?

Change the arrays in the existing data object, then call `update()` on the Chart.js instance, or `refresh()` on the component. Keep the same `datasets` array length and labels when you update in place, because Chart.js animates from the old values to the new ones.

```ts
readonly chart = viewChild.required<UIChart>('chart');
readonly values: number[] = [5, 9, 7];

setValues(next: number[]): void {
  this.values.splice(0, this.values.length, ...next);
  this.chart().refresh();
}
```

## 108: How do you handle a line chart with 100,000 points?

Turn off parsing and animation, let Chart.js decimate the data, and drop the point markers. Pass `parsing: false` and `normalized: true` with `{ x, y }` objects, set `animation: false`, and set `pointRadius: 0` for a line with no markers. Decimation then draws a summary of the data, which keeps the frame time under control.

```ts
readonly options: ChartOptions<'line'> = {
  animation: false,
  parsing: false,
  normalized: true,
  elements: { point: { radius: 0 } },
  plugins: {
    decimation: { enabled: true, algorithm: 'lttb', samples: 500 },
  },
};
```

## 109: When is canvas a poor choice for a chart?

A canvas draws pixels, so the chart has no DOM elements for the browser to hit-test, style or print as vectors. Assistive technology sees one image, so you need a text alternative. SVG is the better fit for a small chart with many interactive elements and for vector print output, while canvas wins for dense data.

## 110: How does responsive resizing work in Chart.js?

When `responsive` is on, Chart.js watches the container and resizes the canvas when the container changes size. The watcher uses a `ResizeObserver` in current Chart.js versions. Keep the container's size set by layout rules, not by the canvas, so the observer sees the real size change.

## 111: How do maintainAspectRatio and the size inputs interact?

With `responsive` on and a `width` or `height` input set, p-chart writes `maintainAspectRatio: false` into the options. That overrides a `true` value you set yourself, so a chart with a fixed height fills that height even when you asked for a ratio. Drop the size inputs and size the wrapper in CSS when you want Chart.js to keep the aspect ratio.

## 112: How does devicePixelRatio affect sharpness?

Chart.js uses the device pixel ratio to size the canvas buffer, so text and lines stay sharp on high-density screens. The default follows `window.devicePixelRatio`. Set the `devicePixelRatio` option when you need a fixed value, for example when you export an image at a set scale.

## 113: How do you cap the canvas size on high-density screens?

A ratio of 3 on a large chart creates a big canvas buffer that costs memory and time to draw. Cap the value with `Math.min(window.devicePixelRatio, 2)` and pass it as the `devicePixelRatio` option. The chart stays sharp on most phones, and the buffer stays a reasonable size.

## 114: How does Chart.js affect bundle size?

PrimeNG imports `chart.js/auto` inside its chart module, and that entry registers every built-in chart type, scale and plugin. The bundle therefore includes all of them, even when the app draws only bar charts. Measure the real cost in your own build instead of guessing from the package size.

## 115: Can you trim Chart.js to the controllers you use when you use p-chart?

Not through p-chart. The bundled PrimeNG chart module imports `chart.js/auto`, so the controllers are already registered when the module loads, and your code cannot remove them. If the bundle size matters, use Chart.js directly with `Chart.register` for the parts you need, as in the question on wrapping Chart.js.

## 116: How do you measure what the chart adds to the bundle?

Build the app with the bundle stats output that your Angular build can produce, and open the result in a bundle analyzer. Compare the build with and without the chart page, or with the chart lazy-loaded. Look at the chunk that contains `chart.js` and PrimeNG's chart code, and compare sizes after gzip or Brotli.

## 117: How do you lazy-load a chart with @defer?

Wrap the `p-chart` in a `@defer` block. The deferred code, including the chart code, loads when the trigger fires, such as the chart scrolling into view. Add a `@placeholder` with the same height so the layout does not jump.

```html
@defer (on viewport) {
<p-chart type="bar" [data]="data" height="300px" />
} @placeholder {
<div style="height: 300px"></div>
}
```

## 118: How do you avoid XSS through tooltips and labels?

Chart.js draws the default tooltip as canvas text, so markup in labels is not parsed by the browser. The risk comes from custom code. If you use the `external` tooltip handler or an HTML legend, and you set `innerHTML` from a label or a dataset name, a user-supplied string can run script. Use text bindings in Angular, or `textContent` in plain DOM code, and never build markup from data.

## 119: How do you build an HTML legend safely?

Render the legend with Angular's `@for` and interpolation, which escapes text by default. Do not call `innerHTML`, and do not use `generateLegend()`, which is broken in PrimeNG 22. Set colors through a `[style.background-color]` binding with values you validate, such as a hex string from your own palette.

## 120: How do you validate chart data before it reaches the chart?

Check that every value is a finite number, that each dataset has the same length as the labels, and that the label list is not empty. Replace `NaN` and `undefined` values with `null`, which Chart.js treats as a gap. A small validation function at the data boundary stops bad values from reaching the chart.

```ts
function cleanSeries(
  values: ReadonlyArray<number | null | undefined>,
): (number | null)[] {
  return values.map((v) =>
    typeof v === "number" && Number.isFinite(v) ? v : null,
  );
}
```

## 121: What does the deprecation tag mean for a long-term project?

The `@deprecated` tag on `UIChart` in PrimeNG 22.1.6 says the component will be removed in a future release. Existing apps keep working on the pinned version, but upgrading PrimeNG later may force a rewrite. Record the decision in the project, and set a date for review, so the risk does not stay hidden.

## 122: How would you plan a move away from p-chart?

Start with an inventory: list every `p-chart`, its type and its plugins, and any use of `onDataSelect` or pass-through. Then pick the replacement, which could be Chart.js used directly or another chart library, and check its license before you commit. Move one chart at a time behind the wrapper from the next question, and remove the old component once every chart has moved.

## 123: How do you wrap p-chart so a later migration is easy?

Write an app-level component with its own inputs, such as `kind`, `series` and `labelsList`, and map those inputs to the `p-chart` inputs inside it. The rest of the app depends only on your wrapper, so a migration changes one file. Keep the wrapper's output names stable too.

```ts
import { Component, input, output } from "@angular/core";
import { UIChart } from "primeng/chart";
import type {
  ChartData,
  ChartDataSelectEvent,
  ChartOptions,
  ChartType,
} from "primeng/types/chart";

@Component({
  selector: "app-chart",
  imports: [UIChart],
  template: `<p-chart
    [type]="kind()"
    [data]="series()"
    [options]="options()"
    (onDataSelect)="select.emit($event)"
  />`,
})
export class AppChartComponent {
  readonly kind = input<ChartType>("bar");
  readonly series = input.required<ChartData<"bar">>();
  readonly options = input<ChartOptions<"bar">>({});
  readonly select = output<ChartDataSelectEvent>();
}
```

## 124: When should you use Chart.js directly instead of p-chart?

Use Chart.js directly when you need full control over the lifecycle, when you want to avoid the deprecated component, or when you need to register only some controllers. Create the chart in `afterNextRender`, so it runs only in the browser, and destroy it in a `DestroyRef` callback. The cost is that you write the lifecycle code that p-chart otherwise does for you.

```ts
import {
  Component,
  DestroyRef,
  ElementRef,
  afterNextRender,
  inject,
  viewChild,
} from "@angular/core";
import {
  BarController,
  BarElement,
  CategoryScale,
  Chart,
  LinearScale,
  Tooltip,
} from "chart.js";

Chart.register(BarController, BarElement, CategoryScale, LinearScale, Tooltip);

@Component({
  selector: "app-direct-chart",
  template: `<canvas #canvas></canvas>`,
})
export class DirectChartComponent {
  readonly canvas = viewChild.required<ElementRef<HTMLCanvasElement>>("canvas");
  private readonly destroyRef = inject(DestroyRef);

  constructor() {
    afterNextRender(() => {
      const chart = new Chart(this.canvas().nativeElement, {
        type: "bar",
        data: {
          labels: ["A", "B"],
          datasets: [{ label: "Count", data: [2, 4] }],
        },
      });
      this.destroyRef.onDestroy(() => chart.destroy());
    });
  }
}
```

## 125: How do you test that new data triggers a reinit?

Spy on `reinit` on the component instance, then change the data input and run change detection. Assert that the spy was called once, and that a change to an unrelated input did not call it. This test guards against a refactor that accidentally creates a new data object on every change.

```ts
import { Component, signal } from "@angular/core";
import { TestBed } from "@angular/core/testing";
import { By } from "@angular/platform-browser";
import { UIChart } from "primeng/chart";
import type { ChartData } from "primeng/types/chart";
import { expect, it, vi } from "vitest";

@Component({
  imports: [UIChart],
  template: `<p-chart type="bar" [data]="data()" />`,
})
class HostComponent {
  readonly data = signal<ChartData<"bar">>({
    labels: ["A"],
    datasets: [{ label: "X", data: [1] }],
  });
}

it("reinitializes the chart when the data changes", () => {
  const fixture = TestBed.createComponent(HostComponent);
  fixture.detectChanges();

  const chartCmp = fixture.debugElement.query(By.directive(UIChart))
    .componentInstance as UIChart;
  const spy = vi.spyOn(chartCmp, "reinit");

  fixture.componentInstance.data.set({
    labels: ["A", "B"],
    datasets: [{ label: "X", data: [1, 2] }],
  });
  fixture.detectChanges();

  expect(spy).toHaveBeenCalledTimes(1);
});
```

## 126: How do you avoid leaking charts that are created in a loop?

Each Chart.js instance holds its canvas, its listeners and its timers until it is destroyed. p-chart destroys its own instance when the component is removed, so a loop of `@for` items is safe as long as Angular removes the items. Charts you create yourself with the Chart.js API must be destroyed in a `DestroyRef` callback or in `ngOnDestroy`, or the memory stays allocated.

## 127: How do you confirm a chart instance was destroyed in a test?

Read the `chart` property of the `UIChart` instance after the component is removed. `onDestroy()` calls `destroy()` on the instance and sets the property to `null`, so a `null` value after destruction confirms the cleanup. Test the same thing for a chart you created yourself with a spy on `destroy`.

## 128: Does a chart need its own license key?

No separate key is needed for the chart. The component ships inside the `primeng` package, so the PrimeNG license covers it. Pass the key through `providePrimeNG({ license })` once at startup, the same way you do for the rest of PrimeNG. A key in a browser bundle can be read by anyone who opens it, so check the terms for how the key may be shared before you ship it in client code.

```ts
import { ApplicationConfig } from "@angular/core";
import { providePrimeNG } from "primeng/config";
import { environment } from "./environments/environment";

export const appConfig: ApplicationConfig = {
  providers: [
    providePrimeNG({
      license: environment.primeNgLicense,
    }),
  ],
};
```

## 129: What does the invalid-license banner mean?

PrimeNG shows a fixed red "Invalid PrimeUI License" box in the bottom right of the page when the license check fails. The check runs when a PrimeNG base component starts, and the banner comes from the `showInvalidLicenseBanner` function. A missing, invalid or expired key can show the same banner, so treat it as a deploy problem, not a cosmetic issue.

## 130: Which PrimeUI license applies to the charts?

The `primeng` package uses the PrimeUI License, not a single open source license. The Community License is free for organizations under the published size and revenue limits. Other organizations need a Commercial License, which is per developer. Read the current terms at the PrimeUI license site for the exact version you install, because the terms can change between releases.

## 131: How do you pin the PrimeNG and Chart.js versions?

Pin exact versions in `package.json` and commit the lock file. Use `"primeng": "22.1.6"` and `"chart.js": "4.6.4"` if those are the versions you tested, and check the Angular peer range in the PrimeNG package each time you upgrade. Pinning stops a surprise upgrade from changing the chart types or the drawing code in production.

## 132: Why must you test charts after a Chart.js upgrade?

Chart.js changes option names, default values and plugin hooks across major versions, and the PrimeNG types follow the Chart.js types. An upgrade can break a tooltip callback, change the layout of a legend, or fail a type check. Keep a visual check of each chart page, and run the unit tests that cover your options objects.

## 133: How do you load chart data from HttpClient into a signal?

Convert the observable with `toSignal`, pass an `initialValue`, and build the chart data in a `computed`. The chart then gets a value on the first render, and each new response flows through the same path. Map the response to the Chart.js shape inside the `computed`, so the component does not need a manual subscription.

```ts
import { Component, computed, inject } from "@angular/core";
import { toSignal } from "@angular/core/rxjs-interop";
import { HttpClient } from "@angular/common/http";
import { UIChart } from "primeng/chart";
import type { ChartData } from "primeng/types/chart";

interface SalesRow {
  month: string;
  total: number;
}

@Component({
  selector: "app-sales-from-api",
  imports: [UIChart],
  template: `<p-chart type="bar" [data]="chartData()" height="300px" />`,
})
export class SalesFromApiComponent {
  private readonly http = inject(HttpClient);
  readonly rows = toSignal(this.http.get<SalesRow[]>("/api/sales"), {
    initialValue: [] as SalesRow[],
  });

  readonly chartData = computed<ChartData<"bar">>(() => ({
    labels: this.rows().map((r) => r.month),
    datasets: [{ label: "Sales", data: this.rows().map((r) => r.total) }],
  }));
}
```

## 134: How do you keep a chart sized correctly when a split panel is dragged?

Chart.js resizes when its container changes size, so a plain layout change works. A change made with a CSS transform does not change the layout size, and the observer may not see it. In that case call `resize()` on the Chart.js instance when the drag ends, so the canvas matches the new box.

## 135: How do you animate between two datasets?

Keep the same chart instance and update the arrays in place, then call `update()` with the default mode, so Chart.js interpolates from the old values to the new ones. A new `data` object rebuilds the chart and skips the interpolation, so the in-place update is the only path that animates.

## 136: How do you turn off animation for snapshot tests and print?

Set `animation: false` in the options for those charts, or set `animation` from a flag that your tests and print views turn on. Without animation the canvas reaches its final state on the first draw, so a screenshot or an image export does not catch the chart mid-transition.

## 137: How do you export a high-resolution image of a chart?

Create a second chart in an off-screen container with fixed `width` and `height` inputs and a larger `devicePixelRatio` option. Call `toBase64Image()` on it, then destroy it. A fixed size matters here, because a responsive canvas in a hidden container has no size to draw into, and the on-screen chart keeps its normal size.

## 138: How do you generate chart images on the server?

Chart.js needs a canvas. You can run it in a headless browser that loads the page and calls `getBase64Image`, or use a Node canvas implementation with Chart.js. The headless browser gives the most exact match with the page, while the Node route is lighter and needs no browser. Check which option your deployment can run before you commit to one.

## 139: When would a WebGL or canvas-first library suit better than Chart.js?

When the data is in the millions of points, or the chart must update many times per second, a library built for large data handles the load better. uPlot is canvas-based and built for time series, and WebGL charts suit very large scatter plots. Benchmark your own data, because the answer depends on the chart type and the device.

## 140: When would ECharts or Highcharts be a better choice than p-chart?

Choose ECharts or Highcharts when you need chart types, interactions or large-data features that p-chart and Chart.js do not offer, or when you want a library that is not marked deprecated. ECharts is Apache-2.0 licensed, and Highcharts has its own commercial license terms, so check the license before you adopt either one. Compare the Angular wrappers too, because the wrapper decides how well the library fits your app.

## 141: When is p-chart good enough?

p-chart is a fair choice for an internal admin screen that already uses PrimeNG, needs a handful of common chart types, and runs on a team that knows Chart.js. For a new product, weigh the deprecation tag first, because the component may be removed in a later release. Use p-chart for a short-lived screen, and plan a wrapper for a long-lived one.

## 142: How do you move from p-chart to ng2-charts?

ng2-charts wraps Chart.js with a `baseChart` directive on a `<canvas>` element, and it takes the same Chart.js `type`, `data` and `options` shapes. Move one chart at a time, starting with the data and options objects, which carry over unchanged. Check the current ng2-charts docs for its event outputs, and replace the `onDataSelect` handler with them. Test each chart page after the change.

## 143: How do you structure chart state with a service and signals?

Keep the raw data in a service that exposes signals, and build the chart data in `computed` values in the service or in the component. The service handles fetching and caching, and the component only maps data to the chart. Tests can then set the signal directly, without a real HTTP call.

## 144: How do you debug a chart that draws a blank canvas?

Check the four usual causes in order. Confirm `chart.js` is installed, because PrimeNG does not declare it. Confirm the `type` and `data` inputs are set, because the component returns early without them. Confirm the container has a non-zero height, because a collapsed container draws nothing visible. Then look for errors in the console from Chart.js.

## 145: How do you debug a chart that does not update after a state change?

Look at the reference first. If you changed an array in place, call `refresh()`. If you changed only the `type` input, the chart does not rebuild, so change `data` or `options` too. If you changed the data object without a new reference, nothing happens, because the effect sees the same value.

## 146: How do you debug a chart that draws at the wrong size?

Check the container's computed height and width in the browser inspector, then check the `responsive`, `width`, `height` and `maintainAspectRatio` values that the chart received. A height on the wrapper with `responsive` on usually fixes it. If the chart was drawn while hidden, call `resize()` after the container becomes visible.

## 147: How do you roll out a chart migration behind a feature flag?

Put both the old and new chart behind your wrapper component, and choose one with a flag read at startup or per user. Compare the two in staging, then turn the flag on for a small share of users. Remove the old path after the new one has run cleanly for a set period.

## 148: How do you write an end-to-end test for a chart?

Chart pixels are hard to assert, so test the things a user sees around the chart. Check the canvas has a non-zero size, check the visible legend and table text, and click a bar to see the detail panel update. Keep screenshot tests for layout only, and set animation to off in the test build, so the screenshot is stable.

## 149: Which security checks should a chart page pass?

Check that user-supplied labels and names never reach `innerHTML`, that the external tooltip or any HTML legend uses text bindings, and that the data is validated at the boundary. Keep the license key out of the repository, and load it from a secret store or the build environment. Run your usual dependency audit on `primeng` and `chart.js`, and review the change when either one is upgraded.

## 150: What checklist should you run before you adopt p-chart?

Confirm the deprecation plan, the PrimeUI license fit for your company, and the pinned versions of PrimeNG and Chart.js. Check the chart types you need, the data size, the accessibility text alternative, the SSR layout and the export needs. Finally, write one unit test and one visual check for each chart, and wrap p-chart in your own component so a later change stays in one place.
