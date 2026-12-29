# ng-apexcharts Interview Questions and Answers

_Last updated: December 29, 2026_

This file covers 150 interview questions and answers about ng-apexcharts: 50 easy, 50 moderate and 50 advanced. The answers target ng-apexcharts 3.2.0 with ApexCharts 8 and Angular 22 (the wrapper supports Angular 20 and later, and ApexCharts 6 to 8). Code uses standalone components, signal inputs and `@if` control flow.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is ng-apexcharts?](#1-what-is-ng-apexcharts)
- [2: How is ng-apexcharts related to ApexCharts?](#2-how-is-ng-apexcharts-related-to-apexcharts)
- [3: Which Angular and ApexCharts versions does ng-apexcharts 3.2 support?](#3-which-angular-and-apexcharts-versions-does-ng-apexcharts-32-support)
- [4: How do you install ng-apexcharts in an Angular project?](#4-how-do-you-install-ng-apexcharts-in-an-angular-project)
- [5: What does ng add ng-apexcharts do?](#5-what-does-ng-add-ng-apexcharts-do)
- [6: Why should you remove the apexcharts.min.js script from angular.json?](#6-why-should-you-remove-the-apexchartsminjs-script-from-angularjson)
- [7: Which component do you use to render a chart?](#7-which-component-do-you-use-to-render-a-chart)
- [8: How do you import the chart component in a standalone component?](#8-how-do-you-import-the-chart-component-in-a-standalone-component)
- [9: What are the selectors of the chart components?](#9-what-are-the-selectors-of-the-chart-components)
- [10: What inputs does a chart need at minimum?](#10-what-inputs-does-a-chart-need-at-minimum)
- [11: What does the chart input control?](#11-what-does-the-chart-input-control)
- [12: How do you set the series input?](#12-how-do-you-set-the-series-input)
- [13: What is the difference between ApexAxisChartSeries and ApexNonAxisChartSeries?](#13-what-is-the-difference-between-apexaxischartseries-and-apexnonaxischartseries)
- [14: How do you give a pie or donut chart its data?](#14-how-do-you-give-a-pie-or-donut-chart-its-data)
- [15: What does the labels input do?](#15-what-does-the-labels-input-do)
- [16: How do you set a title and a subtitle?](#16-how-do-you-set-a-title-and-a-subtitle)
- [17: How do you configure the x-axis with categories?](#17-how-do-you-configure-the-x-axis-with-categories)
- [18: How do you configure the y-axis?](#18-how-do-you-configure-the-y-axis)
- [19: What does the colors input do?](#19-what-does-the-colors-input-do)
- [20: How do you turn data labels on or off?](#20-how-do-you-turn-data-labels-on-or-off)
- [21: How do you configure the legend?](#21-how-do-you-configure-the-legend)
- [22: What does the tooltip input do?](#22-what-does-the-tooltip-input-do)
- [23: What does the theme input do?](#23-what-does-the-theme-input-do)
- [24: How do you show a message when there is no data?](#24-how-do-you-show-a-message-when-there-is-no-data)
- [25: What does the grid input do?](#25-what-does-the-grid-input-do)
- [26: What does the stroke input control?](#26-what-does-the-stroke-input-control)
- [27: What does the markers input control?](#27-what-does-the-markers-input-control)
- [28: What does the fill input do?](#28-what-does-the-fill-input-do)
- [29: Which chart types can you pass to the chart option?](#29-which-chart-types-can-you-pass-to-the-chart-option)
- [30: What is the ChartType type exported by ng-apexcharts?](#30-what-is-the-charttype-type-exported-by-ng-apexcharts)
- [31: Why do option types come from the apexcharts package?](#31-why-do-option-types-come-from-the-apexcharts-package)
- [32: What does the chartReady output emit?](#32-what-does-the-chartready-output-emit)
- [33: Why should you set the chart height explicitly?](#33-why-should-you-set-the-chart-height-explicitly)
- [34: Do you need a script tag or a window global for ApexCharts?](#34-do-you-need-a-script-tag-or-a-window-global-for-apexcharts)
- [35: What does the autoUpdateSeries input do?](#35-what-does-the-autoupdateseries-input-do)
- [36: How does the chart update when you change the series signal?](#36-how-does-the-chart-update-when-you-change-the-series-signal)
- [37: What is the difference between changing series and changing other inputs?](#37-what-is-the-difference-between-changing-series-and-changing-other-inputs)
- [38: What does the responsive input do?](#38-what-does-the-responsive-input-do)
- [39: How do you size a chart to fill its container?](#39-how-do-you-size-a-chart-to-fill-its-container)
- [40: What does the states input do?](#40-what-does-the-states-input-do)
- [41: What does the annotations input do?](#41-what-does-the-annotations-input-do)
- [42: What does the plotOptions input do?](#42-what-does-the-plotoptions-input-do)
- [43: How do you use ng-apexcharts in an NgModule app?](#43-how-do-you-use-ng-apexcharts-in-an-ngmodule-app)
- [44: Which members does ng-apexcharts export?](#44-which-members-does-ng-apexcharts-export)
- [45: When should you use apx-chart instead of apx-chart-core?](#45-when-should-you-use-apx-chart-instead-of-apx-chart-core)
- [46: Is ng-apexcharts free to use in a commercial app?](#46-is-ng-apexcharts-free-to-use-in-a-commercial-app)
- [47: Does the chart redraw when the window is resized?](#47-does-the-chart-redraw-when-the-window-is-resized)
- [48: How do you remove a chart from the page?](#48-how-do-you-remove-a-chart-from-the-page)
- [49: What happens if you pass a plain array property instead of a signal?](#49-what-happens-if-you-pass-a-plain-array-property-instead-of-a-signal)
- [50: What is the simplest way to show a loading state before data arrives?](#50-what-is-the-simplest-way-to-show-a-loading-state-before-data-arrives)

### Moderate Questions (51-100)

- [51: How do you add points to a live chart without rebuilding it?](#51-how-do-you-add-points-to-a-live-chart-without-rebuilding-it)
- [52: What is appendSeries and when do you use it?](#52-what-is-appendseries-and-when-do-you-use-it)
- [53: How do you update a series without animation?](#53-how-do-you-update-a-series-without-animation)
- [54: When would you call updateOptions instead of binding inputs?](#54-when-would-you-call-updateoptions-instead-of-binding-inputs)
- [55: How do you read the chart instance in a computed or effect?](#55-how-do-you-read-the-chart-instance-in-a-computed-or-effect)
- [56: How do you get a component reference with viewChild?](#56-how-do-you-get-a-component-reference-with-viewchild)
- [57: How do you show, hide or toggle a series from a button?](#57-how-do-you-show-hide-or-toggle-a-series-from-a-button)
- [58: How do you restore the original series after a filter?](#58-how-do-you-restore-the-original-series-after-a-filter)
- [59: How do you zoom to a range from code?](#59-how-do-you-zoom-to-a-range-from-code)
- [60: How do you highlight a series when the user hovers a list item?](#60-how-do-you-highlight-a-series-when-the-user-hovers-a-list-item)
- [61: How do you add an annotation imperatively?](#61-how-do-you-add-an-annotation-imperatively)
- [62: How do you clear all annotations?](#62-how-do-you-clear-all-annotations)
- [63: How do you change the locale of the chart?](#63-how-do-you-change-the-locale-of-the-chart)
- [64: How do you export a chart as an image?](#64-how-do-you-export-a-chart-as-an-image)
- [65: How do you control a chart from outside Angular with exec?](#65-how-do-you-control-a-chart-from-outside-angular-with-exec)
- [66: What does toggleDataPointSelection do?](#66-what-does-toggledatapointselection-do)
- [67: How do you write a dataLabels formatter?](#67-how-do-you-write-a-datalabels-formatter)
- [68: How do you format tooltip values for money or percentages?](#68-how-do-you-format-tooltip-values-for-money-or-percentages)
- [69: How do you use a datetime x-axis with timestamps?](#69-how-do-you-use-a-datetime-x-axis-with-timestamps)
- [70: How do you build a combo chart with bars and a line?](#70-how-do-you-build-a-combo-chart-with-bars-and-a-line)
- [71: How do you draw a forecast with forecastDataPoints?](#71-how-do-you-draw-a-forecast-with-forecastdatapoints)
- [72: How do you map object data to the chart with parsing?](#72-how-do-you-map-object-data-to-the-chart-with-parsing)
- [73: How do you use the chart inside an OnPush component?](#73-how-do-you-use-the-chart-inside-an-onpush-component)
- [74: Does ng-apexcharts work with zoneless change detection?](#74-does-ng-apexcharts-work-with-zoneless-change-detection)
- [75: How do you turn off animations for frequent updates?](#75-how-do-you-turn-off-animations-for-frequent-updates)
- [76: What happens when a chart is created inside an @if block?](#76-what-happens-when-a-chart-is-created-inside-an-if-block)
- [77: Why can a chart draw at the wrong size after a tab switch?](#77-why-can-a-chart-draw-at-the-wrong-size-after-a-tab-switch)
- [78: When would you call render() yourself?](#78-when-would-you-call-render-yourself)
- [79: How do you switch the chart between light and dark mode?](#79-how-do-you-switch-the-chart-between-light-and-dark-mode)
- [80: How do you keep series colors stable when the data changes?](#80-how-do-you-keep-series-colors-stable-when-the-data-changes)
- [81: How do you read theme colors from CSS into a chart?](#81-how-do-you-read-theme-colors-from-css-into-a-chart)
- [82: How do you treat null and missing values in a series?](#82-how-do-you-treat-null-and-missing-values-in-a-series)
- [83: How do you escape HTML in custom tooltip and label formatters?](#83-how-do-you-escape-html-in-custom-tooltip-and-label-formatters)
- [84: Is it safe to use a series name from user input?](#84-is-it-safe-to-use-a-series-name-from-user-input)
- [85: How do you set accessible names for a chart?](#85-how-do-you-set-accessible-names-for-a-chart)
- [86: How do you wrap apx-chart in a reusable component?](#86-how-do-you-wrap-apx-chart-in-a-reusable-component)
- [87: How do you share a typed options object across charts?](#87-how-do-you-share-a-typed-options-object-across-charts)
- [88: How do you lazy-load a chart below the fold?](#88-how-do-you-lazy-load-a-chart-below-the-fold)
- [89: How do you lazy-load a route that contains charts?](#89-how-do-you-lazy-load-a-route-that-contains-charts)
- [90: How do you test a chart component without loading the real ApexCharts?](#90-how-do-you-test-a-chart-component-without-loading-the-real-apexcharts)
- [91: How do you test that chartReady emits?](#91-how-do-you-test-that-chartready-emits)
- [92: Why can a chart test fail in jsdom?](#92-why-can-a-chart-test-fail-in-jsdom)
- [93: How do you check a chart in an end-to-end test?](#93-how-do-you-check-a-chart-in-an-end-to-end-test)
- [94: How do you sync several charts on one dashboard?](#94-how-do-you-sync-several-charts-on-one-dashboard)
- [95: How do you render many charts in a list without leaking instances?](#95-how-do-you-render-many-charts-in-a-list-without-leaking-instances)
- [96: How do you build a sparkline inside a table cell?](#96-how-do-you-build-a-sparkline-inside-a-table-cell)
- [97: How do you measure the bundle cost of ng-apexcharts?](#97-how-do-you-measure-the-bundle-cost-of-ng-apexcharts)
- [98: What causes a chart to ignore a changed input?](#98-what-causes-a-chart-to-ignore-a-changed-input)
- [99: How do you debug a chart that renders nothing?](#99-how-do-you-debug-a-chart-that-renders-nothing)
- [100: When should you pick ng-apexcharts over other Angular chart libraries?](#100-when-should-you-pick-ng-apexcharts-over-other-angular-chart-libraries)

### Advanced Questions (101-150)

- [101: How does the wrapper decide between an in-place update and a rebuild?](#101-how-does-the-wrapper-decide-between-an-in-place-update-and-a-rebuild)
- [102: Why does the wrapper keep a snapshot of the structural inputs?](#102-why-does-the-wrapper-keep-a-snapshot-of-the-structural-inputs)
- [103: Why does the wrapper create the chart in afterNextRender?](#103-why-does-the-wrapper-create-the-chart-in-afternextrender)
- [104: What do createScheduled and waitingForConnectedRef protect against?](#104-what-do-createscheduled-and-waitingforconnectedref-protect-against)
- [105: How does the wrapper avoid leaking a chart when the component is destroyed during the import?](#105-how-does-the-wrapper-avoid-leaking-a-chart-when-the-component-is-destroyed-during-the-import)
- [106: Why does the wrapper import the ApexCharts bundle dynamically?](#106-why-does-the-wrapper-import-the-apexcharts-bundle-dynamically)
- [107: What is the protected importApexCharts method for?](#107-what-is-the-protected-importapexcharts-method-for)
- [108: How does ChartCoreComponent differ from ChartComponent internally?](#108-how-does-chartcorecomponent-differ-from-chartcomponent-internally)
- [109: What happens if you forget a side-effect import with apx-chart-core?](#109-what-happens-if-you-forget-a-side-effect-import-with-apx-chart-core)
- [110: Why does the wrapper run ApexCharts calls outside the Angular zone?](#110-why-does-the-wrapper-run-apexcharts-calls-outside-the-angular-zone)
- [111: How do you run Angular code from ApexCharts event callbacks?](#111-how-do-you-run-angular-code-from-apexcharts-event-callbacks)
- [112: Why does the wrapper assign window.ApexCharts with ||=?](#112-why-does-the-wrapper-assign-windowapexcharts-with-)
- [113: How do you load ApexCharts 7 optional features with ng-apexcharts 3.1 or later?](#113-how-do-you-load-apexcharts-7-optional-features-with-ng-apexcharts-31-or-later)
- [114: How does the server render a chart with ChartSSRComponent?](#114-how-does-the-server-render-a-chart-with-chartssrcomponent)
- [115: Why does ChartSSRComponent use TransferState?](#115-why-does-chartssrcomponent-use-transferstate)
- [116: Why does ChartSSRComponent use ngSkipHydration?](#116-why-does-chartssrcomponent-use-ngskiphydration)
- [117: Why must apx-chart-hydrate come right after apx-chart-ssr?](#117-why-must-apx-chart-hydrate-come-right-after-apx-chart-ssr)
- [118: How do you stop the chart from replaying its animation after hydration?](#118-how-do-you-stop-the-chart-from-replaying-its-animation-after-hydration)
- [119: Why does ChartSSRService keep an instance counter?](#119-why-does-chartssrservice-keep-an-instance-counter)
- [120: How do you generate SVG on the server for email or PDF output?](#120-how-do-you-generate-svg-on-the-server-for-email-or-pdf-output)
- [121: How do you avoid a hydration mismatch between server and client options?](#121-how-do-you-avoid-a-hydration-mismatch-between-server-and-client-options)
- [122: How does the wrapper behave on the server?](#122-how-does-the-wrapper-behave-on-the-server)
- [123: Why is a fixed width risky with server-rendered charts?](#123-why-is-a-fixed-width-risky-with-server-rendered-charts)
- [124: How do you confirm that a chart created only one instance?](#124-how-do-you-confirm-that-a-chart-created-only-one-instance)
- [125: What should you check before upgrading ng-apexcharts across a major version?](#125-what-should-you-check-before-upgrading-ng-apexcharts-across-a-major-version)
- [126: How do you keep a chart fast with a very large dataset?](#126-how-do-you-keep-a-chart-fast-with-a-very-large-dataset)
- [127: How do you keep a live series from growing without bound?](#127-how-do-you-keep-a-live-series-from-growing-without-bound)
- [128: Why is updateSeries cheaper than a rebuild, and where does it still cost?](#128-why-is-updateseries-cheaper-than-a-rebuild-and-where-does-it-still-cost)
- [129: Should you compute downsampling in a Web Worker?](#129-should-you-compute-downsampling-in-a-web-worker)
- [130: What does updateSeries return, and when do you await it?](#130-what-does-updateseries-return-and-when-do-you-await-it)
- [131: How do you handle the bundle failing to load?](#131-how-do-you-handle-the-bundle-failing-to-load)
- [132: How do you handle stale chunks after a deploy?](#132-how-do-you-handle-stale-chunks-after-a-deploy)
- [133: How do you validate untrusted data before it reaches a chart?](#133-how-do-you-validate-untrusted-data-before-it-reaches-a-chart)
- [134: How do you migrate a chart from a plain ApexCharts script to ng-apexcharts?](#134-how-do-you-migrate-a-chart-from-a-plain-apexcharts-script-to-ng-apexcharts)
- [135: What is the main risk of mixing manual ApexCharts instances and the wrapper?](#135-what-is-the-main-risk-of-mixing-manual-apexcharts-instances-and-the-wrapper)
- [136: How do you keep a keyboard user able to use a chart?](#136-how-do-you-keep-a-keyboard-user-able-to-use-a-chart)
- [137: How do you structure chart state in a larger app?](#137-how-do-you-structure-chart-state-in-a-larger-app)
- [138: How would you build a live candlestick chart?](#138-how-would-you-build-a-live-candlestick-chart)
- [139: How would you handle thirty charts on one dashboard that feels slow?](#139-how-would-you-handle-thirty-charts-on-one-dashboard-that-feels-slow)
- [140: What causes a chart to stay blank on a page you navigated to?](#140-what-causes-a-chart-to-stay-blank-on-a-page-you-navigated-to)
- [141: How do you choose between ng-apexcharts and a canvas-based library for very large data?](#141-how-do-you-choose-between-ng-apexcharts-and-a-canvas-based-library-for-very-large-data)
- [142: What should you check in the license before shipping a product that embeds charts?](#142-what-should-you-check-in-the-license-before-shipping-a-product-that-embeds-charts)
- [143: How do you handle the license for a company that is above the threshold?](#143-how-do-you-handle-the-license-for-a-company-that-is-above-the-threshold)
- [144: What is the risk of building a chart from unescaped HTML in a label?](#144-what-is-the-risk-of-building-a-chart-from-unescaped-html-in-a-label)
- [145: How do you write a test that guards against an XSS regression in formatters?](#145-how-do-you-write-a-test-that-guards-against-an-xss-regression-in-formatters)
- [146: How do you design a chart component for theming in a design system?](#146-how-do-you-design-a-chart-component-for-theming-in-a-design-system)
- [147: How do you handle an ApexCharts upgrade that changes option names?](#147-how-do-you-handle-an-apexcharts-upgrade-that-changes-option-names)
- [148: Why do option types matter for catching errors at build time?](#148-why-do-option-types-matter-for-catching-errors-at-build-time)
- [149: How would you explain the difference between the wrapper and ApexCharts to a new team member?](#149-how-would-you-explain-the-difference-between-the-wrapper-and-apexcharts-to-a-new-team-member)
- [150: When would you pick a different library instead of ng-apexcharts?](#150-when-would-you-pick-a-different-library-instead-of-ng-apexcharts)

---

# Easy Questions (1-50)

## 1: What is ng-apexcharts?

ng-apexcharts is the official Angular wrapper for ApexCharts.js. It provides standalone components (`<apx-chart>` and its variants) that take ApexCharts options as signal inputs, keep the chart in sync with Angular state, and clean up the chart when the component is destroyed. The wrapper does not add chart types or options of its own. Every option you pass is an ApexCharts option, so the ApexCharts docs remain the reference for what each key does.

## 2: How is ng-apexcharts related to ApexCharts?

ApexCharts is the JavaScript charting library that does the actual drawing. ng-apexcharts is a thin Angular layer on top of it, published separately. The wrapper has `apexcharts` as a peer dependency, so your application installs both packages and controls the ApexCharts version. Option types such as `ApexChart` and `ApexXAxis` are re-exported from the installed `apexcharts` package, so they always match the version you installed.

## 3: Which Angular and ApexCharts versions does ng-apexcharts 3.2 support?

ng-apexcharts 3.2.x requires `@angular/core` and `@angular/common` 20 or later, plus `rxjs` 7.8.2 or later. It accepts ApexCharts 6, 7 or 8 (`^6.0.0 || ^7.0.0 || ^8.0.0`). The 3.0.x line only accepted ApexCharts 6, and 3.1.x added 7. If you stay on ApexCharts 5.x, the wrapper line to use is 2.5.x.

```bash
npm install ng-apexcharts apexcharts@8
```

## 4: How do you install ng-apexcharts in an Angular project?

You can run `ng add ng-apexcharts`, which installs a compatible `apexcharts` release next to the wrapper. You can also install both packages by hand with `npm install apexcharts ng-apexcharts`. Either way, you do not need to register anything in `app.config.ts`, and you do not need a global script tag, because the chart components load the ApexCharts bundle themselves through a dynamic `import()`.

## 5: What does ng add ng-apexcharts do?

It is the Angular CLI schematic for the package. It adds a compatible `apexcharts` version to `package.json` and cleans up older setup. Re-running it also removes a leftover `apexcharts.min.js` entry from the `scripts` array in `angular.json`, if an earlier installation added one.

## 6: Why should you remove the apexcharts.min.js script from angular.json?

An old setup often added `node_modules/apexcharts/dist/apexcharts.min.js` to the `scripts` array of `angular.json`. That file is roughly 940 KB, it is loaded on every page, and it is redundant because the wrapper already loads ApexCharts. It also keeps `<apx-chart-core>` from shrinking the bundle, because the full script is still included. Remove the entry and rebuild to confirm the bundle size drops.

## 7: Which component do you use to render a chart?

Use `<apx-chart>` from the `ChartComponent` class. It is the default full-featured variant that loads the complete ApexCharts client bundle. Import the class into the standalone component that renders the chart, then use the selector in its template.

```ts
import { Component, signal } from "@angular/core";
import { ChartComponent, ApexAxisChartSeries, ApexChart } from "ng-apexcharts";

@Component({
  selector: "app-sales",
  imports: [ChartComponent],
  template: `<apx-chart [series]="series()" [chart]="chart" />`,
})
export class SalesComponent {
  readonly series = signal<ApexAxisChartSeries>([
    { name: "Sales", data: [30, 40, 35, 50, 49, 60] },
  ]);
  readonly chart: ApexChart = { type: "line", height: 320 };
}
```

## 8: How do you import the chart component in a standalone component?

Add the class to the `imports` array of the component's `@Component` decorator. ng-apexcharts components are standalone, so there is no NgModule to import. Each component that renders a chart must list the component it uses.

```ts
import { Component } from "@angular/core";
import { ChartComponent } from "ng-apexcharts";

@Component({
  selector: "app-kpi",
  imports: [ChartComponent],
  template: `<apx-chart
    [series]="[{ name: 'Visits', data: [1, 2, 3] }]"
    [chart]="{ type: 'area', height: 200 }"
  />`,
})
export class KpiComponent {}
```

## 9: What are the selectors of the chart components?

There are four public components. `apx-chart` is the full client chart, `apx-chart-core` is the tree-shakeable variant, `apx-chart-ssr` renders static SVG on the server, and `apx-chart-hydrate` attaches interactivity after the server HTML arrives. `ChartComponent`, `ChartCoreComponent`, `ChartSSRComponent` and `ChartHydrateComponent` are the matching class names.

## 10: What inputs does a chart need at minimum?

You need `series` for the data and `chart` for the chart type and size. The `chart` input takes an `ApexChart` object, and `type` and `height` are the keys you will set in almost every case. Without a `chart.type`, ApexCharts falls back to its own default, so set it explicitly for predictable output.

## 11: What does the chart input control?

The `chart` input maps to the top-level `chart` key of ApexCharts options. It holds the chart `type` (for example `line`, `bar` or `donut`), `height`, `width`, `id`, `group`, `toolbar`, `animations` and `events`. Passing `chart.id` also lets you control the chart from outside the component through `window.ApexCharts.exec`.

## 12: How do you set the series input?

Bind `series` to an array. Cartesian charts (line, area, bar, column and so on) use `ApexAxisChartSeries`, which is an array of `{ name, data }` objects. The data can be numbers, `[x, y]` pairs, or `{ x, y }` objects, depending on the x-axis type.

```ts
readonly series: ApexAxisChartSeries = [
  { name: "Plan", data: [12, 18, 25] },
  { name: "Actual", data: [10, 21, 22] },
];
```

## 13: What is the difference between ApexAxisChartSeries and ApexNonAxisChartSeries?

`ApexAxisChartSeries` is for charts with an x and y axis, and each series is a `{ name, data }` object. `ApexNonAxisChartSeries` is for pie, donut, radial bar and polar charts, which have no axes. For those, `series` is a plain array of numbers, not objects, so the value types differ between the two shapes.

```ts
readonly pie: ApexNonAxisChartSeries = [44, 55, 13, 43];
```

## 14: How do you give a pie or donut chart its data?

Set `chart.type` to `pie` or `donut` and bind `series` to an array of numbers. Each number is one slice. Provide a matching `labels` array of the same length so the legend and tooltip show names.

```ts
import { Component } from "@angular/core";
import {
  ChartComponent,
  ApexChart,
  ApexNonAxisChartSeries,
} from "ng-apexcharts";

@Component({
  selector: "app-share",
  imports: [ChartComponent],
  template: `<apx-chart [series]="series" [chart]="chart" [labels]="labels" />`,
})
export class ShareComponent {
  readonly series: ApexNonAxisChartSeries = [44, 55, 13];
  readonly labels = ["Desktop", "Mobile", "Tablet"];
  readonly chart: ApexChart = { type: "donut", height: 300 };
}
```

## 15: What does the labels input do?

The `labels` input is a `string[]` that names the slices of a pie, donut or radial bar chart. For axis charts you put the category names in `xaxis.categories` instead. Keep the length of `labels` equal to the length of `series` so each slice has a name in the legend and the tooltip.

## 16: How do you set a title and a subtitle?

Use the `title` and `subtitle` inputs. Both take an `ApexTitleSubtitle` object with a `text` key, plus optional `align`, `style` and `offsetY`. They are separate inputs, so you can change one without rebuilding the other's configuration.

```html
<apx-chart
  [series]="series()"
  [chart]="chart"
  [title]="{ text: 'Monthly revenue', align: 'left' }"
  [subtitle]="{ text: 'USD, last 12 months' }"
/>
```

Keep the options in class properties rather than inline literals when you bind them in a template, so the object you read in code is the same one you reason about. The wrapper compares inputs by reference, so reassigning a new object for every change is what triggers a rebuild.

## 17: How do you configure the x-axis with categories?

Bind `xaxis` to an `ApexXAxis` object. For category charts, set `categories` to an array of labels that matches the length of each series. For time series, set `type` to `datetime` and pass timestamps or ISO date strings in the series data instead.

```ts
readonly xaxis: ApexXAxis = {
  categories: ["Jan", "Feb", "Mar", "Apr"],
  title: { text: "Month" },
};
```

## 18: How do you configure the y-axis?

Bind `yaxis` to an `ApexYAxis` object, for example `{ min: 0, title: { text: "Orders" } }`. The input also accepts an array of `ApexYAxis` objects when you need two or more axes, such as a bar series and a line series with different units. Link each axis to its series with `seriesName`, and set `opposite: true` to draw the second axis on the right.

```ts
readonly yaxis: ApexYAxis[] = [
  { seriesName: "Revenue", title: { text: "USD" } },
  { seriesName: "Orders", opposite: true, title: { text: "Count" } },
];
```

## 19: What does the colors input do?

The `colors` input is an `any[]` of CSS colors that ApexCharts applies to the series in order. Use it to match your design system, and keep the array in the same order as the series so colors stay stable when data changes. For more control over single data points, use the `plotOptions` or `fill` inputs instead.

## 20: How do you turn data labels on or off?

Bind `dataLabels` to an `ApexDataLabels` object. Set `enabled: false` to hide them, which is common for dense charts. Setting `enabled: true` shows the value on each point or bar, and you can add a `formatter` to change the text.

```ts
readonly dataLabels: ApexDataLabels = { enabled: false };
```

## 21: How do you configure the legend?

Bind `legend` to an `ApexLegend` object. Use `position` (for example `top`, `bottom`, `left` or `right`), `horizontalAlign` and `show` to control where and whether it appears. For charts with many series, the legend can be the only way to tell them apart, so keep it visible and readable.

## 22: What does the tooltip input do?

The `tooltip` input takes an `ApexTooltip` object that controls the hover panel. Keys such as `enabled`, `shared`, `intersect`, `x` and `y` decide what it shows and how the values are formatted. Use `shared: true` on line charts to show all series for one x value at once.

## 23: What does the theme input do?

The `theme` input takes an `ApexTheme` object, and `mode: 'dark'` or `mode: 'light'` switches the palette. It is useful to follow the app's color scheme. Bind it to a signal so the chart switches when the user toggles dark mode. Theme changes are structural in the wrapper, so they rebuild the chart rather than updating the series in place.

## 24: How do you show a message when there is no data?

Bind `noData` to an `ApexNoData` object, for example `{ text: 'No orders this week' }`. ApexCharts shows this text instead of an empty plot when the series is empty. This is better than hiding the chart, because the layout does not jump when the data arrives.

## 25: What does the grid input do?

The `grid` input is an `ApexGrid` object that controls the background lines and padding of the plot area. Use `grid.show` to remove the lines on a clean dashboard, and `grid.padding` to adjust spacing around the plot. Grid lines help readers compare values on dense charts, so keep them on for data-heavy views.

## 26: What does the stroke input control?

The `stroke` input takes an `ApexStroke` object. It sets the line width, the curve shape (`curve: 'smooth'`, `'straight'` or `'stepline'`), and the dash pattern for line and area charts. Bar and pie charts ignore most of it, except for the border width. Use it to make a line chart easier to read without changing the data.

```ts
readonly stroke: ApexStroke = { width: 2, curve: "smooth" };
```

## 27: What does the markers input control?

The `markers` input takes an `ApexMarkers` object that controls the dots drawn on line and scatter charts. Set `size` to `0` to hide them on a dense line chart, and raise it to make single points visible when a series has few values. Markers are a structural input in the wrapper, so changing them rebuilds the chart.

## 28: What does the fill input do?

The `fill` input is an `ApexFill` object that sets the fill type for areas, bars and pies. Use `type: 'gradient'` with a `gradient` object for a gradient fill, or `opacity` for a flat transparent one. Fill matters most on area charts, where the color under the line carries most of the visual weight.

## 29: Which chart types can you pass to the chart option?

The type is the `type` key of the `chart` object. ApexCharts supports types such as `line`, `area`, `bar`, `pie`, `donut`, `radialBar`, `scatter`, `bubble`, `heatmap`, `treemap`, `candlestick`, `boxPlot`, `radar` and `polarArea`, and newer ones such as `sunburst` and `waterfall` are present in the ApexCharts 8 package. Check the names against the installed `apexcharts` types, because a typo fails at compile time only when the value is typed as `ApexChart`.

## 30: What is the ChartType type exported by ng-apexcharts?

The package exports a `ChartType` union that is derived from the `type` field of `ApexChart` in the installed `apexcharts` package. Use it when you write a helper that accepts a chart type as an argument, so the helper stays in step with the ApexCharts version rather than with a hand-written list.

```ts
import { ChartType } from "ng-apexcharts";

export function chartHeight(type: ChartType): number {
  return type === "donut" || type === "pie" ? 300 : 320;
}
```

## 31: Why do option types come from the apexcharts package?

ng-apexcharts re-exports `ApexChart`, `ApexXAxis` and the other option types from the installed `apexcharts` package instead of keeping its own copies. That keeps the types matching the ApexCharts version you actually run. A copied type would drift when ApexCharts added or renamed a key, and the compiler would not warn you.

## 32: What does the chartReady output emit?

The `chartReady` output emits an object of shape `{ chartObj: ApexCharts }` after each successful creation of the chart. It fires after the first render and again whenever a structural input forces the chart to be rebuilt. Use it to grab the instance once, or to run code after the chart is on the page. It is an Angular `output()`, so bind it with the event syntax.

```html
<apx-chart [series]="series()" [chart]="chart" (chartReady)="onReady($event)" />
```

## 33: Why should you set the chart height explicitly?

ApexCharts draws into the host element and uses `chart.height` to size the SVG. If you leave it out, ApexCharts uses its own default, which may not match your layout, and the chart can jump when data arrives. Setting a number gives a stable box. The `height` key also accepts a string such as `'100%'`, which is covered in a later question.

## 34: Do you need a script tag or a window global for ApexCharts?

No. The chart components load the ApexCharts bundle through a dynamic `import()` the first time they render. On that first load the wrapper also sets `window.ApexCharts` when it is not already defined, which lets you call `window.ApexCharts.exec` later. You do not add a script to `angular.json` or `index.html`.

## 35: What does the autoUpdateSeries input do?

`autoUpdateSeries` defaults to `true`. With that default, when only `series` changes, the wrapper calls `updateSeries()` on the existing chart, so the chart animates and keeps its instance. Setting it to `false` makes every change rebuild the chart. Use `false` for combo charts where you change the type inside the series objects, because the in-place update does not handle that case.

## 36: How does the chart update when you change the series signal?

Set a new value on the signal, and the component's effect sees the change and calls `updateSeries()` on the live chart. You do not call any method yourself. The series must be a new array or object reference, because the signal compares values by reference and an in-place `push` on the same array does not notify it.

```ts
addPoint(value: number) {
  this.series.update((current) => [
    { ...current[0], data: [...current[0].data, value] },
  ]);
}
```

## 37: What is the difference between changing series and changing other inputs?

Changing only `series` takes the cheap path and keeps the same chart instance, so the update animates in place. Changing any other option, such as `colors`, `xaxis` or `theme`, rebuilds the chart from scratch. If both change in the same tick, the wrapper rebuilds once and skips the separate update. Group your changes into one signal update where you can, to avoid a rebuild.

## 38: What does the responsive input do?

The `responsive` input takes an array of `ApexResponsive` objects. Each entry has a `breakpoint` in pixels and an `options` object that overrides the chart settings below that width, for example hiding the legend on small screens. ApexCharts applies the matching rule when the chart size changes, so it works with the container's width rather than the viewport.

```ts
readonly responsive: ApexResponsive[] = [
  { breakpoint: 480, options: { legend: { position: "bottom" } } },
];
```

## 39: How do you size a chart to fill its container?

Put the `apx-chart` inside a block element with a fixed height, then set `chart.height` to `'100%'`. ApexCharts reads the parent size on render, and `redrawOnParentResize` (on by default) redraws the chart when the parent changes size. Without a height on the parent, the percentage has no reference and the chart collapses.

```html
<div class="chart-box">
  <apx-chart [series]="series()" [chart]="{ type: 'line', height: '100%' }" />
</div>
```

```css
.chart-box {
  height: 360px;
}
```

## 40: What does the states input do?

The `states` input is an `ApexStates` object that defines how a series or a data point looks on hover, active and selected states. Its `hover` and `active` keys each take a `filter` with a type such as `lighten` or `darken`. It is a good way to highlight a bar on hover without writing any Angular event code.

## 41: What does the annotations input do?

The `annotations` input takes an `ApexAnnotations` object with `xaxis`, `yaxis` and `points` arrays. Each entry marks a fixed value on the chart, such as a target line or a release date. Because annotations are declared in the template or component state, they stay in sync with the data without calling the imperative `addXaxisAnnotation` method.

## 42: What does the plotOptions input do?

The `plotOptions` input is an `ApexPlotOptions` object that changes how each chart type is drawn. For bar charts, `plotOptions.bar.horizontal` turns columns into bars, and `columnWidth` or `barHeight` set their thickness. For donut charts, `plotOptions.pie.donut.size` sets the size of the hole. Each chart type reads its own key, so a value under `bar` has no effect on a line chart.

## 43: How do you use ng-apexcharts in an NgModule app?

Import `NgApexchartsModule` into the NgModule that declares your component. It re-exports all four chart components, so the template can use `<apx-chart>` directly. The package documents this as a compatibility path only. New code should import the standalone `ChartComponent` directly.

```ts
import { NgModule } from "@angular/core";
import { NgApexchartsModule } from "ng-apexcharts";

@NgModule({
  imports: [NgApexchartsModule],
})
export class DashboardModule {}
```

## 44: Which members does ng-apexcharts export?

The public API has four components (`ChartComponent`, `ChartCoreComponent`, `ChartSSRComponent`, `ChartHydrateComponent`), the `ChartSSRService` injectable, the `NgApexchartsModule`, and the `ChartType` and `ApexSSROptions` types. It also re-exports the option types from `apexcharts`, such as `ApexChart`, `ApexOptions` and `ApexAxisChartSeries`. Import what you need from the `ng-apexcharts` entry point rather than from `apexcharts/...` paths in application code.

## 45: When should you use apx-chart instead of apx-chart-core?

Use `<apx-chart>` when you want every chart type and feature available without extra imports, which is the simplest setup. Use `<apx-chart-core>` when bundle size matters and you know which chart types the page needs. The core variant has the same inputs and outputs, but you must import the chart type modules yourself or the chart will not draw.

## 46: Is ng-apexcharts free to use in a commercial app?

ng-apexcharts is a wrapper, so its use is governed by the ApexCharts license that ships with it. ApexCharts is offered under a dual license. The Community License is free for organizations under the revenue, budget or funding threshold stated in the license (USD 2 million). Organizations above that need a paid commercial license, so check the current terms in the `LICENSE.md` file of the installed package before you ship.

## 47: Does the chart redraw when the window is resized?

Yes, by default. ApexCharts sets `redrawOnWindowResize` and `redrawOnParentResize` to true, so the chart redraws when the browser window or the parent element changes size. You only need to change these options if you render many charts and want to control redraw timing yourself.

## 48: How do you remove a chart from the page?

You do not need to. When the component that holds the chart is destroyed, the wrapper's `ngOnDestroy` calls `destroy()` on the ApexCharts instance, which removes its SVG and listeners. Only call `destroy()` yourself when you keep the component alive but want the chart gone, for example when a tab is hidden.

## 49: What happens if you pass a plain array property instead of a signal?

Signal inputs accept plain values as well as signals. A plain array property works, but the wrapper only sees a change when the reference changes, and Angular only checks the binding when change detection runs. Assign a new array for each update. If the component uses OnPush, a mutated plain array does not trigger a check at all, so the chart stays stale.

## 50: What is the simplest way to show a loading state before data arrives?

Keep the `series` signal empty or undefined until the data is ready, and show a spinner with `@if` in the template, rendering the chart only when the data exists. Rendering the chart with empty data and then filling it is also valid, but the `noData` input is the ApexCharts-native way to show a placeholder message, and it avoids a second layout change.

```html
@if (series()) {
<apx-chart [series]="series()!" [chart]="chart" />
} @else {
<p>Loading chart...</p>
}
```

# Moderate Questions (51-100)

## 51: How do you add points to a live chart without rebuilding it?

Use `appendData` on a component reference. It takes an array of new data for the existing series and extends them in place, which suits streaming values such as sensor readings. It skips the signal round trip, so you only need the reference. Trim old points yourself, because the method does not remove them from the start of the series.

```ts
import { Component, viewChild } from "@angular/core";
import { ChartComponent } from "ng-apexcharts";

@Component({
  selector: "app-live",
  imports: [ChartComponent],
  template: `<apx-chart
    [series]="[{ name: 'CPU', data: [] }]"
    [chart]="{
      type: 'line',
      height: 260,
      animations: { dynamicAnimation: { enabled: true } },
    }"
  />`,
})
export class LiveComponent {
  private readonly chart = viewChild.required(ChartComponent);

  push(value: number) {
    this.chart().appendData([{ data: [value] }]);
  }
}
```

## 52: What is appendSeries and when do you use it?

`appendSeries` adds a new series to the chart, not a new value to an existing one. Use it when the number of series grows at runtime, such as a user adding a comparison line. It takes a series array and an optional `animate` flag. If the series list is part of your app state, prefer binding the new array to `series`, because the wrapper keeps the chart and Angular state aligned that way.

## 53: How do you update a series without animation?

Call `updateSeries(newSeries, false)` on the component reference, or set `animate` to false on the call. Animation is useful for a single change, but on a chart that updates every second it causes constant motion. Turning it off keeps the chart responsive. Keep the signal path for normal changes and use this only where the update rate demands it.

## 54: When would you call updateOptions instead of binding inputs?

`updateOptions(options, redrawPaths, animate, updateSyncedCharts)` changes any option in place, without a rebuild. The wrapper binds inputs for you, and that is the default choice. Call `updateOptions` directly only when you change options on a timer or from a non-Angular callback, and you do not want the input to rebuild the chart. The fourth argument also updates charts that share a `chart.group`.

## 55: How do you read the chart instance in a computed or effect?

`chartInstance` is a signal that holds the live ApexCharts object, or `null` before the first render. Read it inside `computed` or `effect` like any other signal, and the derived value updates when the instance is created or destroyed. This is the clean way to react to the instance without polling or setting up a timer.

```ts
import { Component, computed, viewChild } from "@angular/core";
import { ChartComponent } from "ng-apexcharts";

@Component({
  selector: "app-status",
  imports: [ChartComponent],
  template: `<apx-chart [series]="series" [chart]="chart" />`,
})
export class StatusComponent {
  readonly series = [{ name: "Load", data: [3, 4, 2] }];
  readonly chart = { type: "bar" as const, height: 200 };
  private readonly cmp = viewChild.required(ChartComponent);
  readonly ready = computed(() => this.cmp().chartInstance() !== null);
}
```

## 56: How do you get a component reference with viewChild?

Use `viewChild.required(ChartComponent)` for a chart that always renders, or `viewChild(ChartComponent)` when it may be inside an `@if`. The signal returns the component instance, and calling its methods such as `toggleSeries` is a plain method call. Do not query the DOM or use `@ViewChild` for this, because the signal query is the current, typed API.

## 57: How do you show, hide or toggle a series from a button?

Call `toggleSeries(name)`, `showSeries(name)` or `hideSeries(name)` on the component reference, passing the series name exactly as it appears in the data. `toggleSeries` returns a boolean in ApexCharts 8, which is useful for keeping a checkbox in sync. The names are the `name` fields of the series, so a rename in the data also breaks the call.

```ts
toggle(name: string) {
  this.chart().toggleSeries(name);
}
```

## 58: How do you restore the original series after a filter?

Call `resetSeries()` on the component reference. It brings back every series that `toggleSeries`, `hideSeries` or `showSeries` changed, so the visibility goes back to the default. It does not revert data you changed through the `series` signal, because that signal holds the state you set. Reset the signal too if you need the original values.

## 59: How do you zoom to a range from code?

Call `zoomX(min, max)` with two numbers that match the x-axis values, which are timestamps on a `datetime` axis. Use it for a "last 7 days" button, or to link a minimap to the main chart. To let users zoom with the mouse, enable `chart.zoom` and `chart.toolbar` instead, because `zoomX` is for programmatic changes only.

## 60: How do you highlight a series when the user hovers a list item?

Call `highlightSeries(name)` on mouseenter and `resetSeries()` on mouseleave. The highlight dims the other series, which makes it easy to match a legend entry in a side list to its line. Keep the handlers in the component class and use Angular's event binding, so the change runs through the normal zone or signal path.

```html
<li
  (mouseenter)="chart().highlightSeries('Revenue')"
  (mouseleave)="chart().resetSeries()"
>
  Revenue
</li>
```

## 61: How do you add an annotation imperatively?

Call `addXaxisAnnotation`, `addYaxisAnnotation` or `addPointAnnotation` with an options object and an `id`. Pass `pushToMemory` as `true` to store the annotation so it survives later option updates, and then remove it later with `removeAnnotation(id)`. For annotations you know at build time, the `annotations` input is simpler because it does not need a reference.

## 62: How do you clear all annotations?

Call `clearAnnotations()` on the component reference to remove every annotation the chart holds. It is the quick way to reset a chart that has accumulated markers from user actions. If you set the annotations through the `annotations` input, clear that input too, because a later rebuild would otherwise bring them back.

## 63: How do you change the locale of the chart?

Define the extra locale in `chart.locales` and name the default with `chart.defaultLocale`. Then call `setLocale('de')` on the component reference to switch at runtime. Pass a locale that you defined in `locales`, because the call does not load translations from elsewhere. Format numbers in tooltips with the same locale if your app switches language.

```ts
readonly chart: ApexChart = {
  type: "line",
  height: 300,
  locales: [{ name: "de", options: { months: ["Jan", "Feb", "Mär"] } }],
  defaultLocale: "en",
};
```

## 64: How do you export a chart as an image?

Call `dataURI()` on the component reference, which returns a promise resolving to `{ imgURI }` or `{ blob }`. Pass `{ scale, width }` to control the output size. Use the `blob` form for a file download and the `imgURI` form for an `<img>` preview. Wait for the promise before you enable the download button, because the image is built asynchronously.

```ts
async download() {
  const result = await this.chart().dataURI({ scale: 2 });
  if (result && "blob" in result) {
    const url = URL.createObjectURL(result.blob);
    window.open(url);
  }
}
```

## 65: How do you control a chart from outside Angular with exec?

Give the chart a stable `chart.id`, then call `window.ApexCharts.exec(id, method, ...args)` from anywhere. The global is set by the wrapper when the first chart loads, so it is available after that. Prefer the component reference inside Angular code, because `exec` bypasses the component's typing and its checks on the chart instance.

```ts
window.ApexCharts.exec("ng-chart-example", "updateSeries", [
  { data: [40, 55, 65] },
]);
```

## 66: What does toggleDataPointSelection do?

`toggleDataPointSelection(seriesIndex, dataPointIndex)` selects or deselects one data point programmatically. Selection is useful for linking a table row to a point on the chart. Use the same indexes the chart uses, which are the series position and the point position in that series' data, not the position in your own sorted list.

## 67: How do you write a dataLabels formatter?

Set `dataLabels.formatter` to a function that receives the value and the options object, and returns a string. Keep the function pure and fast, because ApexCharts calls it for every visible label on each draw. Format the number yourself with `Intl.NumberFormat` so the output matches the rest of the app.

```ts
readonly dataLabels: ApexDataLabels = {
  enabled: true,
  formatter: (value: number) =>
    new Intl.NumberFormat("en-US", { style: "currency", currency: "USD" }).format(value),
};
```

## 68: How do you format tooltip values for money or percentages?

Set `tooltip.y.formatter` for the value shown next to the series name. Return a string, and use the same formatter as the axis labels so the numbers agree. Use `tooltip.x.formatter` for the category or date at the top of the tooltip. Build one formatter per unit in a shared helper, so you do not repeat the logic in each chart.

## 69: How do you use a datetime x-axis with timestamps?

Set `xaxis.type` to `'datetime'` and pass each point as `[timestamp, value]` pairs, with the timestamp in milliseconds. ApexCharts formats the axis labels from the timestamps, so you do not pass a categories array. Convert your server's ISO strings with `new Date(iso).getTime()` before binding the series, to avoid time zone surprises in the labels.

```ts
readonly series = [
  { name: "Visits", data: [[Date.UTC(2026, 0, 1), 120], [Date.UTC(2026, 0, 2), 98]] },
];
```

## 70: How do you build a combo chart with bars and a line?

Give each series its own `type` inside the series array, such as `type: 'column'` for the bars and `type: 'line'` for the line. Then set `chart.type` to the default and add one `yaxis` entry per unit, linked with `seriesName`. Because the series type changes inside the data, set `autoUpdateSeries` to `false` so the wrapper rebuilds the chart when the mix changes.

```html
<apx-chart
  [series]="mixed()"
  [chart]="{ height: 350 }"
  [yaxis]="axes"
  [autoUpdateSeries]="false"
/>
```

## 71: How do you draw a forecast with forecastDataPoints?

The `forecastDataPoints` input takes an `ApexForecastDataPoints` object with `count`, the number of trailing points to treat as a forecast. Those points are drawn with `dashArray`, `strokeWidth` and `fillOpacity` settings, so they look different from the actuals. Mark the forecast in the data itself as well, so readers can tell predicted values from measured ones in the legend and the tooltip.

## 72: How do you map object data to the chart with parsing?

The `parsing` input takes an `ApexParsing` object with `x`, `y` and `z` keys. Each key names the property of your data object to read for that axis, so you can pass records straight from an API without reshaping them. Use an array for `y` when one record has several value fields, and each name becomes a series.

```ts
readonly parsing: ApexParsing = { x: "date", y: "close" };
readonly series = [
  { name: "Close", data: [{ date: "2026-01-01", close: 12.4 }, { date: "2026-01-02", close: 12.9 }] },
];
```

## 73: How do you use the chart inside an OnPush component?

Nothing special is needed for the chart to update, because the inputs are signals and the wrapper's effect runs on signal changes. The parent must still pass a new value, not mutate one, so Angular notices the change. Keep the series in a signal or pass a new object for each update, and the OnPush check stays cheap.

## 74: Does ng-apexcharts work with zoneless change detection?

Yes. The package is designed to run under `provideZonelessChangeDetection()`, and its test suite runs that way. The wrapper keeps the ApexCharts work outside the Angular zone with `runOutsideAngular`, so chart animations do not trigger change detection. Use signals for your state, and the chart will update without zone.js.

```ts
import {
  ApplicationConfig,
  provideZonelessChangeDetection,
} from "@angular/core";

export const appConfig: ApplicationConfig = {
  providers: [provideZonelessChangeDetection()],
};
```

## 75: How do you turn off animations for frequent updates?

Set `chart.animations.enabled` to `false` in the `chart` input for a chart that updates many times a second. Use the animation settings only when a chart changes rarely, because the transitions help users notice a change. For a live chart that still needs motion, keep `dynamicAnimation` on and pass `animate: false` to `updateSeries` on the high-rate calls.

```ts
readonly chart: ApexChart = {
  type: "line",
  height: 260,
  animations: { enabled: false },
};
```

## 76: What happens when a chart is created inside an @if block?

The wrapper creates the chart in `afterNextRender`, so the host element exists in the DOM before ApexCharts draws into it. If the host is not connected yet, the component waits with `afterEveryRender` and creates the chart once it is attached. You do not need a timer around the `@if`. Keep the `@if` for showing and hiding, and the chart will appear with its data.

## 77: Why can a chart draw at the wrong size after a tab switch?

A chart inside a hidden tab measures a box with zero width, so ApexCharts draws it too small or too narrow. The fix is to redraw once the tab is visible. ApexCharts redraws on parent and window resize events, but a tab switch changes display without a resize, so the first draw can be wrong. Calling `render()` on the component reference after the tab opens asks ApexCharts to measure again.

## 78: When would you call render() yourself?

Call `render()` on the component reference when the chart was hidden during creation and you need it drawn again without changing any input. The wrapper's `render()` checks that the host is connected before drawing, and it queues the draw until the element is attached if it is not. Most apps never need it, because inputs trigger the right draw automatically.

## 79: How do you switch the chart between light and dark mode?

Bind `theme` to a signal that holds `{ mode: 'dark' }` or `{ mode: 'light' }`, and update it when the user changes the app theme. Theme is a structural input in the wrapper, so the chart rebuilds with the new palette. Rebuilding is cheap for a single chart, but on a dashboard with many charts, do the switch once in a shared service rather than in each component.

```ts
import { Injectable, signal } from "@angular/core";
import { ApexTheme } from "ng-apexcharts";

@Injectable({ providedIn: "root" })
export class ChartThemeService {
  readonly theme = signal<ApexTheme>({ mode: "light" });

  toggle() {
    this.theme.update((t) => ({ mode: t.mode === "dark" ? "light" : "dark" }));
  }
}
```

## 80: How do you keep series colors stable when the data changes?

Set `colors` to a fixed array in the same order as the series, and never derive the colors from the data order. If the series can appear and disappear, key the color to the series name with a lookup map, so "Revenue" always gets the same color. ApexCharts uses the array index, so a new first series would otherwise take the first color and shift all the others.

```ts
// Inside the component class
private readonly palette: Record<string, string> = { Revenue: "#2563eb", Cost: "#f97316" };

// Pass the result as [colors]="colorsFor(series())"
colorsFor(series: { name: string }[]): string[] {
  return series.map((s) => this.palette[s.name] ?? "#64748b");
}
```

## 81: How do you read theme colors from CSS into a chart?

Read the custom properties with `getComputedStyle(document.documentElement).getPropertyValue('--brand')` in the component, and pass the resolved strings to `colors`. ApexCharts sets colors as SVG attributes, so pass resolved values rather than `var(...)` strings. Read the values again when the theme changes, because the computed values differ between themes.

## 82: How do you treat null and missing values in a series?

Pass `null` for a point with no value. A `0` is drawn as a real measurement, so a missing reading shown as zero implies the value was actually zero. Check the rendered result for each chart type you use, because the way a null point is drawn can differ between line, bar and area charts. Explain any gap in a footnote if readers may not expect it.

## 83: How do you escape HTML in custom tooltip and label formatters?

ApexCharts builds parts of the chart with HTML strings, and a custom formatter that returns raw user text can inject markup. Escape every user-supplied string before it goes into the returned HTML, for example by replacing `<`, `>`, `&`, `"` and `'` with entities. Do not rely on ApexCharts to sanitize your formatter output, because the escaping it does applies to its own values, not to the text you build.

```ts
function escapeHtml(value: string): string {
  return value
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;")
    .replace(/'/g, "&#39;");
}

export const tooltip: ApexTooltip = {
  custom: ({ series, dataPointIndex }) =>
    `<div>${escapeHtml(String(series[0][dataPointIndex]))}</div>`,
};
```

## 84: Is it safe to use a series name from user input?

Only if you escape it. A series name ends up in the legend, the tooltip and the `aria` attributes of the chart, so a name like `<img src=x onerror=...>` could reach the DOM through a formatter that returns it unescaped. ApexCharts escapes some values it renders on its own, but the rule applies to your text too. Treat names from the server or a user the same way as any other display text, and escape them in formatters.

## 85: How do you set accessible names for a chart?

ApexCharts renders an SVG, which screen readers announce poorly. Give the wrapping element a clear `role="img"` and an `aria-label` that states the main finding, such as "Revenue rose from 12 to 48 over six months". Pair it with a visible summary or a data table for users who need the exact values. Keep the title as real text in the page, not only inside the chart options.

```html
<figure role="group" aria-label="Revenue by month">
  <apx-chart
    [series]="series()"
    [chart]="chart"
    [title]="{ text: 'Revenue by month' }"
  />
  <figcaption>Revenue rose from 12 to 48 between January and June.</figcaption>
</figure>
```

## 86: How do you wrap apx-chart in a reusable component?

Create a presentational component that takes a typed `options` input and renders `<apx-chart>` with it. Expose only the inputs your app needs, so the rest of the app does not depend on every ApexCharts key. Keep the wrapper thin, so changes to the library surface only in one place.

```ts
import { Component, input } from "@angular/core";
import { ApexOptions, ChartComponent } from "ng-apexcharts";

@Component({
  selector: "app-chart-card",
  imports: [ChartComponent],
  template: `<apx-chart
    [series]="options().series!"
    [chart]="options().chart!"
    [xaxis]="options().xaxis"
  />`,
})
export class ChartCardComponent {
  readonly options = input.required<ApexOptions>();
}
```

## 87: How do you share a typed options object across charts?

Put a factory function in a shared file that returns an `ApexOptions` object with your defaults, and let each chart override the keys it needs. Type the return value so the compiler checks the keys against the installed `apexcharts` version. Keep the defaults for fonts, colors and tooltips in that one place, so every chart on the dashboard looks the same.

## 88: How do you lazy-load a chart below the fold?

Wrap the `<apx-chart>` in an `@defer (on viewport)` block. Angular loads the chart's component code and renders it only when the placeholder enters the viewport. The ApexCharts bundle itself is also loaded on first render, so deferring saves work on initial page load for charts that users may never scroll to.

```html
@defer (on viewport) {
<apx-chart [series]="series()" [chart]="chart" />
} @placeholder {
<div style="height: 320px"></div>
}
```

## 89: How do you lazy-load a route that contains charts?

Put the chart-heavy component behind a lazy route with `loadComponent` or `loadChildren`. The ApexCharts bundle is then downloaded only when the user visits that route, since the wrapper imports it at first render. Keep the placeholder height the same as the real chart, so the page does not jump when it loads.

## 90: How do you test a chart component without loading the real ApexCharts?

Subclass `ChartComponent` in the test and override its protected `importApexCharts()` method to return a fake module with a `default` constructor. The wrapper calls that method to get the library, so the fake receives the options the component builds. This keeps the test fast and lets you assert the options without rendering an SVG.

```ts
class FakeApex {
  static lastOptions: unknown;
  constructor(_el: unknown, options: unknown) {
    FakeApex.lastOptions = options;
  }
  render() {
    return Promise.resolve(this);
  }
  destroy() {}
}

class TestChart extends ChartComponent {
  protected override importApexCharts() {
    return Promise.resolve({ default: FakeApex as any });
  }
}
```

## 91: How do you test that chartReady emits?

Subscribe to the output in the test host, then wait for the creation to finish. The wrapper creates the chart after the render, so flush the fixture with `fixture.detectChanges()` and await a microtask or `whenStable()`. Assert on the emitted `chartObj`, and do not compare it against a real SVG, which the fake does not draw.

```ts
it("emits chartReady after creation", async () => {
  const fixture = TestBed.createComponent(HostComponent);
  fixture.detectChanges();
  await fixture.whenStable();
  expect(fixture.componentInstance.ready).toBeTruthy();
});
```

## 92: Why can a chart test fail in jsdom?

ApexCharts measures text and boxes with browser layout APIs such as `getBBox` and `getComputedTextLength`, and jsdom does not implement them fully. A test that renders the real library may throw or measure zero-size text. Either mock the missing methods on the test element, or use the fake-bundle pattern from the previous question and test the options instead of the pixels.

## 93: How do you check a chart in an end-to-end test?

Add a `data-testid` attribute to the `apx-chart` host and assert on the SVG that ApexCharts renders. The chart's root element has the `apexcharts-canvas` class, so `page.locator('[data-testid="revenue"] .apexcharts-canvas')` is a stable selector. Wait for the element to appear before you count bars or read labels, because the draw is asynchronous.

## 94: How do you sync several charts on one dashboard?

Give each chart the same `chart.group` value, and ApexCharts treats them as one synced set. Only use this for charts that share the same x-axis, because a shared zoom on unrelated data confuses readers. For a programmatic update across the group, pass `true` as the fourth argument to `updateOptions` so the synced charts update as well.

## 95: How do you render many charts in a list without leaking instances?

Use `@for` with a `track` expression that is the stable chart id, not the array index. When an item leaves the list, its component is destroyed and the wrapper destroys its ApexCharts instance. If you create charts outside Angular, you must call `destroy()` yourself, which is one more reason to use the component.

```html
@for (card of cards(); track card.id) {
<app-chart-card [options]="card.options" />
}
```

## 96: How do you build a sparkline inside a table cell?

Set `chart.sparkline.enabled` to `true` and set the chart height to a few dozen pixels. A sparkline hides the axes, grid and labels, so the chart shows only the shape of the series. Put the numeric value next to it in the table, because the sparkline itself carries no exact numbers.

```ts
readonly spark: ApexOptions = {
  chart: { type: "line", height: 40, sparkline: { enabled: true } },
  stroke: { width: 2 },
};
```

## 97: How do you measure the bundle cost of ng-apexcharts?

Build the app with source maps or stats output, then inspect the result with a bundle analyzer, and compare a build that uses `<apx-chart>` with one that uses `<apx-chart-core>`. The README gives approximate sizes for the two bundles, but your own app decides the real number. Measure your own build before you choose the core variant, because the gain depends on the chart types you import.

## 98: What causes a chart to ignore a changed input?

The most common cause is mutation. If you push into the same array that is already bound, the signal sees the same reference and skips the update. The second cause is a change during a pending creation: the wrapper defers the rebuild until the current pass finishes, so a very quick sequence of changes lands in the final state. Assign new references to fix the first, and wait for `chartReady` if you need to act after a rebuild.

## 99: How do you debug a chart that renders nothing?

Check the console for the ApexCharts warning first, because a missing feature import or an invalid option often logs there. Confirm the host has a height, since a zero-height host draws nothing. Then inspect `chartInstance()` in the browser, and check that `series` is not empty and has the shape the chart type expects, such as numbers for a pie chart and `{ name, data }` objects for a line chart.

## 100: When should you pick ng-apexcharts over other Angular chart libraries?

Pick it when you want ApexCharts' feature set, such as annotations, zoom, sparklines and a broad set of chart types, with signal inputs and standalone components. It suits dashboards where the team already knows ApexCharts. Choose a different library when you need a license that the ApexCharts terms do not cover, or when a chart type you rely on only exists elsewhere, such as a chart family that the library does not implement.

# Advanced Questions (101-150)

## 101: How does the wrapper decide between an in-place update and a rebuild?

The component runs one effect that reads every structural input and the `series` input. The `applyChanges` method compares the current structural values with the snapshot taken at the last creation, using strict equality for each key. If the structural values match and only `series` changed, and `autoUpdateSeries` is on, it calls `updateSeries`. Any other difference schedules a full `createElement` pass.

## 102: Why does the wrapper keep a snapshot of the structural inputs?

The snapshot, stored as `appliedStructural`, records the options the live chart was built with. Without it, the wrapper could not tell whether a change to `xaxis` or `colors` needs a rebuild, or whether the chart already has that value. The comparison uses the `STRUCTURAL_INPUTS` list, which names the inputs the wrapper treats as structural: `chart`, `xaxis`, `yaxis`, `colors`, `theme`, `title` and the rest of the option groups except `series`.

## 103: Why does the wrapper create the chart in afterNextRender?

ApexCharts measures the host element when it draws. If it runs before Angular has inserted the element and the layout is final, it measures a wrong size. `afterNextRender` runs after the DOM is updated and layout is available, so the first measurement is accurate. It is also the same hook the server-rendered hydration path uses, which keeps the two paths consistent.

## 104: What do createScheduled and waitingForConnectedRef protect against?

`createScheduled` stops the component from queuing two creation passes when several inputs change in one tick, since each change would otherwise call `afterNextRender` again. `waitingForConnectedRef` covers the case where the host is not attached yet: the wrapper registers an `afterEveryRender` callback and creates the chart when `isConnected` becomes true, then destroys that callback. Together they keep the number of chart instances at one per component.

## 105: How does the wrapper avoid leaking a chart when the component is destroyed during the import?

`createElement` awaits the dynamic import before it does anything, so the component may be destroyed while the import is in flight. The method checks the `_destroyed` flag after the await and returns early if it is set. Without that check, the wrapper would create an ApexCharts instance on a detached element that nothing would ever clean up.

## 106: Why does the wrapper import the ApexCharts bundle dynamically?

A dynamic `import()` moves the bundle out of the initial chunk, so the app's first paint does not wait for roughly a megabyte of chart code. The bundler creates a separate chunk, which loads the first time a chart renders. That is why you do not need a script tag, and why lazy routes and `@defer` blocks save bytes on pages without charts.

## 107: What is the protected importApexCharts method for?

It is the single place where each component chooses its ApexCharts entry point. `ChartComponent` imports `apexcharts/client`, `ChartCoreComponent` imports `apexcharts/core`, and the SSR service imports `apexcharts/ssr`. You can override it in a subclass for tests, as shown in the testing questions, because it is protected and therefore not part of the public API you should depend on in application code.

## 108: How does ChartCoreComponent differ from ChartComponent internally?

It extends `ChartComponent` and overrides only `importApexCharts`, so it loads `apexcharts/core` instead of `apexcharts/client`. The inputs, outputs and methods are inherited unchanged. The difference is what the bundle contains: the core entry has the rendering engine without the full set of chart types and features, which you then add with side-effect imports.

## 109: What happens if you forget a side-effect import with apx-chart-core?

The core bundle does not include the chart type modules by default, so a chart type you did not import will not draw as expected, and a feature you did not import is missing from the chart. Add the import for each type and feature before the component renders, usually in the main entry file or the first module that uses the chart. A missing feature, such as the legend or toolbar, shows a console warning when its option is set.

## 110: Why does the wrapper run ApexCharts calls outside the Angular zone?

ApexCharts runs animations and timers that fire many times a second, and inside the zone each of those callbacks would trigger change detection across the app. The wrapper wraps creation, `render`, `updateSeries` and the rest in `ngZone.runOutsideAngular`, so the library runs without cost to Angular. The price is that code inside ApexCharts callbacks is also outside the zone, which affects the next question.

## 111: How do you run Angular code from ApexCharts event callbacks?

Callbacks such as `chart.events.dataPointSelection` run outside the Angular zone, so changes they make may not refresh the view under zone-based change detection. Inside the callback, write to a signal, which works with zoneless and zone-based apps alike. If you must call code that depends on the zone, wrap that call in `NgZone.run`.

```ts
import { Component, signal } from "@angular/core";
import { ApexChart } from "ng-apexcharts";

@Component({ selector: "app-events", template: `<p>{{ picked() }}</p>` })
export class EventsComponent {
  readonly picked = signal("none");

  readonly chart: ApexChart = {
    type: "bar",
    events: {
      dataPointSelection: (_e, _chart, opts) => {
        this.picked.set(`point ${opts?.dataPointIndex}`);
      },
    },
  };
}
```

## 112: Why does the wrapper assign window.ApexCharts with ||=?

The `||=` assignment sets the global only when it is missing, so the first loaded copy of the library wins. That keeps `window.ApexCharts.exec` pointing at one library even when several components load the bundle, so a later creation does not replace the global that earlier code already uses.

## 113: How do you load ApexCharts 7 optional features with ng-apexcharts 3.1 or later?

ApexCharts 7 moved nine features out of its default bundle, including trellis, storyboard, perspectives and the context menu. Import each one you use as a side effect, for example `import 'apexcharts/features/trellis'`, before the chart renders. The wrapper does not import them for you. Without the import, the option is set but ignored, and ApexCharts logs a warning, so check the console whenever you enable one of these features.

## 114: How does the server render a chart with ChartSSRComponent?

On the server, `ngOnInit` calls the SSR service to produce both the static HTML and an SVG string, and it waits for both through `PendingTasks`, so Angular's SSR run does not finish early. It writes the HTML into the host element and stores the SVG and config in `TransferState`. The result is a chart that looks complete in the first response, with no client JavaScript needed to draw the bars or lines.

## 115: Why does ChartSSRComponent use TransferState?

The client needs the server's SVG to rebuild the exact markup without rendering again. `TransferState` carries the serialized SVG and config from the server to the browser inside the page, so the client reads it instead of recomputing. The component removes the key after reading it, which keeps the payload from growing on each visit.

## 116: Why does ChartSSRComponent use ngSkipHydration?

Angular's hydration would otherwise try to match the server DOM to the component's empty template and strip the SVG. The host carries `ngSkipHydration`, so Angular leaves the host's content alone. The component then injects the stored SVG itself in `afterNextRender`, so the chart appears even when hydration strips the empty template's content.

## 117: Why must apx-chart-hydrate come right after apx-chart-ssr?

`ChartHydrateComponent` looks for the `[data-apexcharts-hydrate]` element in its parent, and it reads the element from the parent's DOM with `querySelector`. If the hydrate component sits elsewhere, it does not find the element and logs a warning instead of attaching interactivity. Put both in the same container, with the SSR component first.

```html
<div class="chart-slot">
  <apx-chart-ssr [options]="options" [width]="640" [height]="320" />
  <apx-chart-hydrate
    [clientOptions]="{ chart: { animations: { enabled: false } } }"
  />
</div>
```

## 118: How do you stop the chart from replaying its animation after hydration?

Pass `clientOptions` to `apx-chart-hydrate` with `chart.animations.enabled` set to `false`, because the server markup is already at its final state. Hydration merges `clientOptions` into the options the chart keeps, so the change applies to the interactive chart. Enable animations only for charts that animate on user actions, not for the first paint.

## 119: Why does ChartSSRService keep an instance counter?

Each `ChartSSRComponent` builds its TransferState key from a counter that the service increments with `nextInstanceId()`. Two charts on one page then get distinct keys, so one chart's SVG does not overwrite the other's. The counter resets on each server bootstrap, which keeps the keys stable for a given page render.

## 120: How do you generate SVG on the server for email or PDF output?

Inject `ChartSSRService` in a server-only route handler or service, and call `renderToString(options, { width, height })`, which resolves to an SVG string. Use `renderToHTML` when you need the markup that the hydrate component can later attach to. The SVG is self-contained, so you can embed it in an email body or hand it to a PDF renderer, with the caveat that the PDF tool must support SVG.

```ts
import { inject, Injectable } from "@angular/core";
import { ChartSSRService, ApexOptions } from "ng-apexcharts";

@Injectable({ providedIn: "root" })
export class ReportChartService {
  private readonly ssr = inject(ChartSSRService);

  async revenueSvg(options: ApexOptions): Promise<string> {
    return this.ssr.renderToString(options, { width: 640, height: 320 });
  }
}
```

## 121: How do you avoid a hydration mismatch between server and client options?

Build the options in one shared factory and pass the same object to `apx-chart-ssr` and to the client side. Keep anything that depends on the browser, such as the window width, the locale from `navigator`, or a `Date.now()` value, out of the shared object, or read it only in `clientOptions`. A mismatch shows as a chart that jumps after hydration, so compare the first paint with the first interactive frame.

## 122: How does the wrapper behave on the server?

The component checks `PLATFORM_ID` and skips the browser-only work. The `ChartComponent` effect that creates the chart runs only when `isBrowser` is true, so the server renders the host element without calling ApexCharts. For a real SVG on the server, use `apx-chart-ssr` or `ChartSSRService` instead of the client component.

## 123: Why is a fixed width risky with server-rendered charts?

`ChartSSRComponent` takes `width` and `height` as numbers and renders the SVG at that exact size. A fixed width suits an email or a print layout, but in a responsive page the client chart resizes and the server SVG does not, which causes a visible jump on hydration. Pick a width that matches the layout's typical breakpoint, or keep the server chart in a fixed-size container.

## 124: How do you confirm that a chart created only one instance?

Count the `chartReady` emissions in a test or a debug build, and check that the number matches the number of structural changes you made. You can also compare `chartInstance()` before and after a series update, since an in-place update keeps the same object. A second instance on the same element means a rebuild happened that you did not expect, usually from a structural input that changed by reference.

## 125: What should you check before upgrading ng-apexcharts across a major version?

Check the compatibility table for the Angular and ApexCharts ranges, because each wrapper line supports a different window. Then review the imports for the ApexCharts 7 optional features, and confirm that any `chart.id` used with `exec` still matches. Run the test suite under zoneless change detection, since the wrapper's behaviour depends on the signal-based inputs and `afterNextRender` timing.

## 126: How do you keep a chart fast with a very large dataset?

Reduce the number of points before they reach the chart. Downsample on the server or in a pure function that keeps the shape of the series, such as the largest-triangle method, and send the chart only the points it can draw at its pixel width. Also turn off markers and animations for dense series, since each point costs a draw. Measure the render time in the browser before and after, because the right number depends on your data and screen size.

## 127: How do you keep a live series from growing without bound?

Trim the window every time you add data. For a sliding window of 300 points, drop the oldest values with `slice` and append the new one, then bind the result to `series` or call `updateSeries` with the trimmed array. A bounded array keeps the draw cost flat, and it avoids the memory growth that comes from appending forever.

```ts
private readonly maxPoints = 300;

push(value: number) {
  this.series.update(([current]) => {
    const data = [...current.data, value].slice(-this.maxPoints);
    return [{ ...current, data }];
  });
}
```

## 128: Why is updateSeries cheaper than a rebuild, and where does it still cost?

An in-place update keeps the ApexCharts instance, its DOM and its event listeners, so the browser does not create them again. It still recalculates the scales and redraws the paths, so the cost grows with the point count. For a fast live chart, combine it with a bounded window and fewer points, because the update cost is in the drawing rather than the object creation.

## 129: Should you compute downsampling in a Web Worker?

Yes, when the computation takes long enough to drop frames. Move the pure downsampling function into a worker, post the raw array, and receive the reduced series back. Keep the worker message small, because copying a large array between threads also takes time. For small datasets the message round trip costs more than the computation, so measure before you add a worker.

## 130: What does updateSeries return, and when do you await it?

`updateSeries` returns a promise that resolves to the ApexCharts instance once the update and its animation are done. Await it when the next step depends on the drawn state, such as reading the rendered SVG for an export. For a normal live update you do not need to await, because the next update replaces the state anyway. Do not chain many un-awaited updates in a tight loop, because they queue against the same chart.

## 131: How do you handle the bundle failing to load?

The creation step awaits the dynamic import without a `try` block, so a failed chunk load, for example after a deploy removes an old chunk or the user is offline, becomes an unhandled promise rejection. Handle it at the app level with a global error handler that detects chunk load errors and reloads or shows a message. Lazy routes and `@defer` blocks share the same failure path, so one handler covers them all.

## 132: How do you handle stale chunks after a deploy?

Users who keep an old page open request chunk files that no longer exist after a new release. The request fails when the chart first renders. Catch the chunk load error in one place, show a "new version available" prompt, and reload the page on the user's next action. This is an application concern, not something the wrapper can fix.

## 133: How do you validate untrusted data before it reaches a chart?

Check each value is a finite number before you bind it, because `NaN` and `undefined` produce empty or broken paths and can hide a bug in the data pipeline. Parse dates into timestamps in one function, and reject rows that fail. Validate at the boundary where the data enters the component, so the chart code can assume clean input.

```ts
function toPoints(rows: { t: string; v: unknown }[]): [number, number][] {
  return rows.flatMap((r) => {
    const t = Date.parse(r.t);
    const v = typeof r.v === "number" ? r.v : Number(r.v);
    return Number.isFinite(t) && Number.isFinite(v)
      ? [[t, v] as [number, number]]
      : [];
  });
}
```

## 134: How do you migrate a chart from a plain ApexCharts script to ng-apexcharts?

Move the options object into a typed property, bind it with the `chart`, `series` and other inputs, and replace the `new ApexCharts(el, options).render()` call with the template. Remove the manual `destroy()` on navigation, because the component handles that. Replace `updateSeries` calls that were on a stored variable with a signal update or a `viewChild` reference, and check that every chart has a stable `chart.id` if you use `exec`.

## 135: What is the main risk of mixing manual ApexCharts instances and the wrapper?

A chart you create by hand with `new ApexCharts` on the same element as a wrapper component conflicts with the wrapper's instance and its cleanup. The wrapper destroys only its own instance, so the manual one keeps its listeners and DOM. Keep one owner per element: either the wrapper or your own code, not both.

## 136: How do you keep a keyboard user able to use a chart?

The package does not guarantee keyboard operation of every chart, so treat the chart as a visual summary. Provide the same data as a table or a list that uses native focus and keys, and mention in the page text what the chart shows. ApexCharts ships an optional keyboard feature module, so import it and test its behaviour against your own checklist before you rely on it.

## 137: How do you structure chart state in a larger app?

Keep the raw data in a service or a store, and derive the chart options from it with `computed`. The component then passes the computed series and options to `apx-chart`, and does not own the data. This keeps several views of the same data in sync and makes the options easy to test without rendering.

```ts
import { Injectable, computed, inject } from "@angular/core";
import { ApexAxisChartSeries } from "ng-apexcharts";
import { SalesStore } from "./sales.store";

@Injectable({ providedIn: "root" })
export class SalesChartViewModel {
  private readonly store = inject(SalesStore);

  readonly series = computed<ApexAxisChartSeries>(() => [
    { name: "Sales", data: this.store.monthly().map((m) => m.total) },
  ]);
}
```

## 138: How would you build a live candlestick chart?

Use `chart.type: 'candlestick'` with series data of `{ x, y: [open, high, low, close] }` objects. Keep a bounded window of candles, append the newest one on each tick, and replace the last candle while the period is still open. Use `updateSeries` for each tick, and turn animations off for the high-rate updates. Test the candle math separately from the chart, because the rendering is the easy part.

## 139: How would you handle thirty charts on one dashboard that feels slow?

Start by measuring which charts render and how long each takes, then decide per chart. Defer the charts below the fold with `@defer`, reduce the points of each chart with downsampling, and turn off animations on the ones that update often. Share a `chart.group` only where the charts actually relate. Finally, destroy charts that sit in hidden tabs by using `@if` rather than CSS to hide them, so their instances do not stay alive.

## 140: What causes a chart to stay blank on a page you navigated to?

A common cause is a host with no height, because the container collapses to zero and ApexCharts draws nothing visible. Another cause is a chart created in a route that was destroyed before `afterNextRender` ran. Check the host's computed height in the browser, then confirm that the component is still alive when the chart should appear. Log `chartReady` to see whether the chart was created at all.

## 141: How do you choose between ng-apexcharts and a canvas-based library for very large data?

Start with the data size at the pixel width the chart really uses. SVG charts become slow as the number of elements grows, so a chart with a few hundred thousand points usually needs downsampling, a canvas renderer, or a different library. ApexCharts has a canvas renderer feature module, which you can evaluate in your own benchmark, before you change the library. Decide with a measured test, not with a general rule.

## 142: What should you check in the license before shipping a product that embeds charts?

Check whether your organization meets the Community License threshold, which is annual revenue, budget or funding under USD 2 million. Then check whether the product is one that other people use, because the license requires the OEM license for embedding in a product or platform used by others. If either applies, obtain the commercial terms before release, and read the current `LICENSE.md` of the installed package.

## 143: How do you handle the license for a company that is above the threshold?

Above the threshold, the Community License does not apply, and the company needs a paid commercial license. The license covers all paid tiers, so one key can cover the ApexCharts-based products the company uses. Get the terms in writing before the first production deploy, and keep the license record with the dependency manifest so the audit trail is clear.

## 144: What is the risk of building a chart from unescaped HTML in a label?

A label that contains HTML can run script or change the layout of the page when ApexCharts inserts it. The safe approach is to escape every user string before you return it from a formatter, and to avoid building markup from data at all where a plain string works. Review every formatter in the codebase when the data source changes, since a new field can bring new characters into a label.

## 145: How do you write a test that guards against an XSS regression in formatters?

Write a unit test that calls the formatter with a payload such as `<img src=x onerror=alert(1)>` and asserts that the returned string contains the escaped form and no raw tag. Run it for every formatter that builds HTML. This catches the regression at the function, which is cheaper than an end-to-end test that depends on the rendered SVG.

```ts
it("escapes markup in the tooltip", () => {
  const html = tooltipFormatter("<img src=x onerror=alert(1)>");
  expect(html).not.toContain("<img");
  expect(html).toContain("&lt;img");
});
```

## 146: How do you design a chart component for theming in a design system?

Read the design tokens once, pass them as `colors`, `theme` and font settings in a shared options factory, and expose a single input for the chart variant. Keep the tokens in one file, and re-read them when the theme changes, so every chart follows the same palette. Avoid hard-coded colors in individual charts, because each one then needs a change on every theme update.

## 147: How do you handle an ApexCharts upgrade that changes option names?

Upgrade ng-apexcharts and apexcharts together, using the compatibility table, then run the TypeScript compiler, because the option types come from the installed ApexCharts package. The compiler flags renamed keys at the place they are used. Then run your visual or end-to-end checks, because a renamed key that is still valid JavaScript does not produce a compile error.

## 148: Why do option types matter for catching errors at build time?

Typing the options as `ApexOptions`, `ApexChart` or `ApexAxisChartSeries` makes the compiler check the keys and value shapes against the installed version. A misspelled key or a wrong series shape fails the build rather than rendering an empty chart. Type the shared factory and the component inputs, and avoid casting to `any`, since a cast hides the error the types would have caught.

## 149: How would you explain the difference between the wrapper and ApexCharts to a new team member?

ApexCharts draws the chart and defines what each option does, so its docs answer questions about axes, tooltips and animation. ng-apexcharts connects that library to Angular: it creates and destroys the instance, maps signal inputs to options, exposes the methods through a component, and provides SSR components. When a chart is wrong, first decide whether the option is wrong (ApexCharts) or the binding is wrong (the wrapper).

## 150: When would you pick a different library instead of ng-apexcharts?

Pick another library when the ApexCharts license does not fit your organization, when you need a chart family that ApexCharts does not provide, or when measured rendering time for your largest chart is too slow even after downsampling. Also consider an alternative when your team already uses another Angular wrapper and the switching cost is lower than the benefit. Compare the options with a small prototype that uses your real data, because the feature list alone does not decide it.
