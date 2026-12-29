# Angular Google Charts Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 questions and answers about angular-google-charts: 50 easy, 50 moderate and 50 advanced. The answers target version 21.0.0 of the `angular-google-charts` npm package, which supports Angular 21 and 22, and the `@types/google.visualization` 0.0.75 typings it depends on. Code examples use standalone components, signal inputs and `inject()`, and they load Google Charts through the package's default `current` release unless a question says otherwise.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is angular-google-charts?](#1-what-is-angular-google-charts)
- [2: How does angular-google-charts relate to the Google Charts library itself?](#2-how-does-angular-google-charts-relate-to-the-google-charts-library-itself)
- [3: Which Angular and Google Charts versions does angular-google-charts target?](#3-which-angular-and-google-charts-versions-does-angular-google-charts-target)
- [4: How do you install angular-google-charts?](#4-how-do-you-install-angular-google-charts)
- [5: Why does angular-google-charts depend on @types/google.visualization?](#5-why-does-angular-google-charts-depend-on-typesgooglevisualization)
- [6: Do you need to call provideGoogleCharts to use the chart components?](#6-do-you-need-to-call-providegooglecharts-to-use-the-chart-components)
- [7: How do you show a pie chart with the standalone GoogleChartComponent?](#7-how-do-you-show-a-pie-chart-with-the-standalone-googlechartcomponent)
- [8: Which components does angular-google-charts export?](#8-which-components-does-angular-google-charts-export)
- [9: What is the type input and which values does it accept?](#9-what-is-the-type-input-and-which-values-does-it-accept)
- [10: What shape does the data input need?](#10-what-shape-does-the-data-input-need)
- [11: What does the columns input do, and how does it change the data shape?](#11-what-does-the-columns-input-do-and-how-does-it-change-the-data-shape)
- [12: Why does the chart need a data value when there is no dashboard?](#12-why-does-the-chart-need-a-data-value-when-there-is-no-dashboard)
- [13: How do you pass chart options and what happens to width, height and title?](#13-how-do-you-pass-chart-options-and-what-happens-to-width-height-and-title)
- [14: How do you set the width and height of a chart?](#14-how-do-you-set-the-width-and-height-of-a-chart)
- [15: What is the ChartType enum?](#15-what-is-the-charttype-enum)
- [16: How do you show a chart title?](#16-how-do-you-show-a-chart-title)
- [17: How do you listen to the ready output?](#17-how-do-you-listen-to-the-ready-output)
- [18: What does the select output emit?](#18-what-does-the-select-output-emit)
- [19: What is the difference between chartMouseOver and a native mouseover?](#19-what-is-the-difference-between-chartmouseover-and-a-native-mouseover)
- [20: What does the error output report?](#20-what-does-the-error-output-report)
- [21: How do you update a chart when the data changes?](#21-how-do-you-update-a-chart-when-the-data-changes)
- [22: Does changing options redraw the chart?](#22-does-changing-options-redraw-the-chart)
- [23: How do you bind a chart to a template reference and use it from the component class?](#23-how-do-you-bind-a-chart-to-a-template-reference-and-use-it-from-the-component-class)
- [24: What is the googleChart export name?](#24-what-is-the-googlechart-export-name)
- [25: What does the NgModule GoogleChartsModule provide, and is it still needed?](#25-what-does-the-ngmodule-googlechartsmodule-provide-and-is-it-still-needed)
- [26: How do you plot dates on the horizontal axis?](#26-how-do-you-plot-dates-on-the-horizontal-axis)
- [27: How do you change the colors of the series?](#27-how-do-you-change-the-colors-of-the-series)
- [28: How do you position or hide the legend?](#28-how-do-you-position-or-hide-the-legend)
- [29: What does the view input do?](#29-what-does-the-view-input-do)
- [30: What is the difference between ColumnChart and BarChart?](#30-what-is-the-difference-between-columnchart-and-barchart)
- [31: How do you render a line chart with several series?](#31-how-do-you-render-a-line-chart-with-several-series)
- [32: How do you render a table with the Table type?](#32-how-do-you-render-a-table-with-the-table-type)
- [33: What does the Gauge type need in its data?](#33-what-does-the-gauge-type-need-in-its-data)
- [34: What does a GeoChart need to render?](#34-what-does-a-geochart-need-to-render)
- [35: What does the chart-wrapper component do?](#35-what-does-the-chart-wrapper-component-do)
- [36: What does the specs input of chart-wrapper contain?](#36-what-does-the-specs-input-of-chart-wrapper-contain)
- [37: What does the dashboard component do?](#37-what-does-the-dashboard-component-do)
- [38: What is the control-wrapper component?](#38-what-is-the-control-wrapper-component)
- [39: What does the chart-editor component do?](#39-what-does-the-chart-editor-component-do)
- [40: Which version of Google Charts does the library load by default?](#40-which-version-of-google-charts-does-the-library-load-by-default)
- [41: What does the version config option accept?](#41-what-does-the-version-config-option-accept)
- [42: What is the mapsApiKey option for?](#42-what-is-the-mapsapikey-option-for)
- [43: How does the wrapper know which Google package to load for a chart type?](#43-how-does-the-wrapper-know-which-google-package-to-load-for-a-chart-type)
- [44: What is ScriptLoaderService used for?](#44-what-is-scriptloaderservice-used-for)
- [45: Does the library load the Google Charts script on the server?](#45-does-the-library-load-the-google-charts-script-on-the-server)
- [46: How do you show a placeholder while the chart data loads?](#46-how-do-you-show-a-placeholder-while-the-chart-data-loads)
- [47: What does the chart host element look like in the DOM?](#47-what-does-the-chart-host-element-look-like-in-the-dom)
- [48: What is the license situation for this library and for Google Charts?](#48-what-is-the-license-situation-for-this-library-and-for-google-charts)
- [49: Do lazy-loaded routes need extra setup for angular-google-charts?](#49-do-lazy-loaded-routes-need-extra-setup-for-angular-google-charts)
- [50: How do you list the chart types the library supports?](#50-how-do-you-list-the-chart-types-the-library-supports)

### Moderate Questions (51-100)

- [51: How do you set a global Google Charts version and Maps key?](#51-how-do-you-set-a-global-google-charts-version-and-maps-key)
- [52: What does the safeMode option do and what does it need?](#52-what-does-the-safemode-option-do-and-what-does-it-need)
- [53: What Google Charts versions does the wrapper support?](#53-what-google-charts-versions-does-the-wrapper-support)
- [54: What is the GOOGLE_CHARTS_CONFIG token and how does it relate to provideGoogleCharts?](#54-what-is-the-google_charts_config-token-and-how-does-it-relate-to-providegooglecharts)
- [55: How do you load the configuration lazily with GOOGLE_CHARTS_LAZY_CONFIG?](#55-how-do-you-load-the-configuration-lazily-with-google_charts_lazy_config)
- [56: Why can't you use forRoot and GOOGLE_CHARTS_LAZY_CONFIG together?](#56-why-cant-you-use-forroot-and-google_charts_lazy_config-together)
- [57: How do you migrate from GoogleChartsModule to standalone imports?](#57-how-do-you-migrate-from-googlechartsmodule-to-standalone-imports)
- [58: How do you match chart labels to the app's locale?](#58-how-do-you-match-chart-labels-to-the-apps-locale)
- [59: How do you open the chart editor for a chart?](#59-how-do-you-open-the-chart-editor-for-a-chart)
- [60: What does afterClosed emit and how do you save the edited chart?](#60-what-does-afterclosed-emit-and-how-do-you-save-the-edited-chart)
- [61: How do you cancel the chart editor?](#61-how-do-you-cancel-the-chart-editor)
- [62: How do you pass options to editChart?](#62-how-do-you-pass-options-to-editchart)
- [63: How do you build a dashboard with a date range filter that drives two charts?](#63-how-do-you-build-a-dashboard-with-a-date-range-filter-that-drives-two-charts)
- [64: How does a CategoryFilter get its values?](#64-how-does-a-categoryfilter-get-its-values)
- [65: Why does control-wrapper need the for input and how many charts can it bind?](#65-why-does-control-wrapper-need-the-for-input-and-how-many-charts-can-it-bind)
- [66: How do you persist filter state with the state input and stateChange output?](#66-how-do-you-persist-filter-state-with-the-state-input-and-statechange-output)
- [67: What does the control-wrapper ready output tell you?](#67-what-does-the-control-wrapper-ready-output-tell-you)
- [68: Why does a dashboard chart not take its own data input?](#68-why-does-a-dashboard-chart-not-take-its-own-data-input)
- [69: How do you use formatters with NumberFormat?](#69-how-do-you-use-formatters-with-numberformat)
- [70: How do you use DateFormat with a date column?](#70-how-do-you-use-dateformat-with-a-date-column)
- [71: How do you attach a Google Charts event that is not exposed as an output?](#71-how-do-you-attach-a-google-charts-event-that-is-not-exposed-as-an-output)
- [72: How do you remove an event listener?](#72-how-do-you-remove-an-event-listener)
- [73: How do you get the underlying chart object after the chart is drawn?](#73-how-do-you-get-the-underlying-chart-object-after-the-chart-is-drawn)
- [74: How do you get raw ChartWrapper access with chartWrapper and wrapperReady$?](#74-how-do-you-get-raw-chartwrapper-access-with-chartwrapper-and-wrapperready)
- [75: Why does reading chart or chartWrapper before ready fail?](#75-why-does-reading-chart-or-chartwrapper-before-ready-fail)
- [76: How do you use ChartWrapperComponent with a full specs object?](#76-how-do-you-use-chartwrappercomponent-with-a-full-specs-object)
- [77: How do you bind a chart to a remote data source with a query?](#77-how-do-you-bind-a-chart-to-a-remote-data-source-with-a-query)
- [78: How do you draw a chart yourself with ScriptLoaderService?](#78-how-do-you-draw-a-chart-yourself-with-scriptloaderservice)
- [79: How do you check whether google.charts is already loaded?](#79-how-do-you-check-whether-googlecharts-is-already-loaded)
- [80: Can you preload Google Charts in index.html and what changes when you do?](#80-can-you-preload-google-charts-in-indexhtml-and-what-changes-when-you-do)
- [81: How does dynamicResize redraw a chart when its container changes size?](#81-how-does-dynamicresize-redraw-a-chart-when-its-container-changes-size)
- [82: Why might dynamicResize cause a redraw loop, and how does the component prevent it?](#82-why-might-dynamicresize-cause-a-redraw-loop-and-how-does-the-component-prevent-it)
- [83: How do you make a chart fill the width of its container?](#83-how-do-you-make-a-chart-fill-the-width-of-its-container)
- [84: Why does a chart in a hidden tab or collapsed panel draw at the wrong size?](#84-why-does-a-chart-in-a-hidden-tab-or-collapsed-panel-draw-at-the-wrong-size)
- [85: How do you test a component that renders google-chart in unit tests?](#85-how-do-you-test-a-component-that-renders-google-chart-in-unit-tests)
- [86: How do you stub ScriptLoaderService in tests?](#86-how-do-you-stub-scriptloaderservice-in-tests)
- [87: How do you feed a computed signal into the data input?](#87-how-do-you-feed-a-computed-signal-into-the-data-input)
- [88: How do you use angular-google-charts in a zoneless application?](#88-how-do-you-use-angular-google-charts-in-a-zoneless-application)
- [89: How do you show a loading state and an error state around a chart?](#89-how-do-you-show-a-loading-state-and-an-error-state-around-a-chart)
- [90: How do you theme a chart for light and dark mode?](#90-how-do-you-theme-a-chart-for-light-and-dark-mode)
- [91: How do you pass design-system colors and fonts into the chart?](#91-how-do-you-pass-design-system-colors-and-fonts-into-the-chart)
- [92: How do you make a chart accessible to screen reader users?](#92-how-do-you-make-a-chart-accessible-to-screen-reader-users)
- [93: How do you build a reusable chart component on top of google-chart?](#93-how-do-you-build-a-reusable-chart-component-on-top-of-google-chart)
- [94: How do you choose between google-chart and chart-wrapper?](#94-how-do-you-choose-between-google-chart-and-chart-wrapper)
- [95: How do you configure tooltips with the tooltip option?](#95-how-do-you-configure-tooltips-with-the-tooltip-option)
- [96: How do you build a combo chart with a secondary axis?](#96-how-do-you-build-a-combo-chart-with-a-secondary-axis)
- [97: How do you format axis labels with a number pattern?](#97-how-do-you-format-axis-labels-with-a-number-pattern)
- [98: How do you control chart animations?](#98-how-do-you-control-chart-animations)
- [99: How do you build a drill-down with the select output?](#99-how-do-you-build-a-drill-down-with-the-select-output)
- [100: How do you export a chart as a PNG?](#100-how-do-you-export-a-chart-as-a-png)

### Advanced Questions (101-150)

- [101: How does ScriptLoaderService find and inject the loader script?](#101-how-does-scriptloaderservice-find-and-inject-the-loader-script)
- [102: Why does the service keep a loading flag and a shared Subject?](#102-why-does-the-service-keep-a-loading-flag-and-a-shared-subject)
- [103: What happens when loadChartPackages is called several times with different packages?](#103-what-happens-when-loadchartpackages-is-called-several-times-with-different-packages)
- [104: Why do the loader callbacks run inside NgZone.run?](#104-why-do-the-loader-callbacks-run-inside-ngzonerun)
- [105: How does the library behave during server-side rendering?](#105-how-does-the-library-behave-during-server-side-rendering)
- [106: How do you avoid hydration problems with charts?](#106-how-do-you-avoid-hydration-problems-with-charts)
- [107: Which Content Security Policy rules does the library need?](#107-which-content-security-policy-rules-does-the-library-need)
- [108: What happens when the loader script fails to load?](#108-what-happens-when-the-loader-script-fails-to-load)
- [109: Why is the wrapper created only once?](#109-why-is-the-wrapper-created-only-once)
- [110: How does a change to each input reach the chart?](#110-how-does-a-change-to-each-input-reach-the-chart)
- [111: Why does the component clean up listeners and the wrapper on destroy?](#111-why-does-the-component-clean-up-listeners-and-the-wrapper-on-destroy)
- [112: Why do the loader subscriptions use takeUntilDestroyed?](#112-why-do-the-loader-subscriptions-use-takeuntildestroyed)
- [113: How does a dashboard coordinate redraws across its charts?](#113-how-does-a-dashboard-coordinate-redraws-across-its-charts)
- [114: How does dynamicResize avoid redraw loops?](#114-how-does-dynamicresize-avoid-redraw-loops)
- [115: Why do the chart components use OnPush?](#115-why-do-the-chart-components-use-onpush)
- [116: How do signal inputs affect when ngOnChanges runs?](#116-how-do-signal-inputs-affect-when-ngonchanges-runs)
- [117: How should you handle large datasets?](#117-how-should-you-handle-large-datasets)
- [118: What does recreating the options object on every change detection cost?](#118-what-does-recreating-the-options-object-on-every-change-detection-cost)
- [119: How do formatters change the cost of a data update?](#119-how-do-formatters-change-the-cost-of-a-data-update)
- [120: What are the security risks of HTML in tooltips and labels?](#120-what-are-the-security-risks-of-html-in-tooltips-and-labels)
- [121: How should you manage the Maps API key in the config?](#121-how-should-you-manage-the-maps-api-key-in-the-config)
- [122: How do Google Charts terms affect a production app?](#122-how-do-google-charts-terms-affect-a-production-app)
- [123: When should you choose another library over angular-google-charts?](#123-when-should-you-choose-another-library-over-angular-google-charts)
- [124: How do you unit test components without the real Google script?](#124-how-do-you-unit-test-components-without-the-real-google-script)
- [125: How do you write an end-to-end test that waits for a chart to draw?](#125-how-do-you-write-an-end-to-end-test-that-waits-for-a-chart-to-draw)
- [126: How do you test formatters and data transforms without drawing a chart?](#126-how-do-you-test-formatters-and-data-transforms-without-drawing-a-chart)
- [127: How do you move from EventEmitter outputs to OutputEmitterRef?](#127-how-do-you-move-from-eventemitter-outputs-to-outputemitterref)
- [128: What breaking changes came with version 21 compared with 16.x?](#128-what-breaking-changes-came-with-version-21-compared-with-16x)
- [129: Why are the deprecated aliases still exported?](#129-why-are-the-deprecated-aliases-still-exported)
- [130: How do you turn the ready output into an observable?](#130-how-do-you-turn-the-ready-output-into-an-observable)
- [131: How do the ready payloads differ across the components?](#131-how-do-the-ready-payloads-differ-across-the-components)
- [132: How do you handle data that Google Charts cannot read?](#132-how-do-you-handle-data-that-google-charts-cannot-read)
- [133: How do you stream updates to a chart that receives many small changes?](#133-how-do-you-stream-updates-to-a-chart-that-receives-many-small-changes)
- [134: How do rapid updates interact with chart animations?](#134-how-do-rapid-updates-interact-with-chart-animations)
- [135: How do you highlight a row in one chart when the user selects a row in another?](#135-how-do-you-highlight-a-row-in-one-chart-when-the-user-selects-a-row-in-another)
- [136: How do you respond to a region click on a GeoChart?](#136-how-do-you-respond-to-a-region-click-on-a-geochart)
- [137: How do you restore a saved chart definition after the editor saves it?](#137-how-do-you-restore-a-saved-chart-definition-after-the-editor-saves-it)
- [138: How do you sync filter state with the URL?](#138-how-do-you-sync-filter-state-with-the-url)
- [139: How do you use async data with an OnPush component and the async pipe?](#139-how-do-you-use-async-data-with-an-onpush-component-and-the-async-pipe)
- [140: How do you print a dashboard with angular-google-charts?](#140-how-do-you-print-a-dashboard-with-angular-google-charts)
- [141: How do you load many charts on one page efficiently?](#141-how-do-you-load-many-charts-on-one-page-efficiently)
- [142: How do you use charts inside a virtual scroll list?](#142-how-do-you-use-charts-inside-a-virtual-scroll-list)
- [143: How do you check for memory leaks with many charts?](#143-how-do-you-check-for-memory-leaks-with-many-charts)
- [144: A chart changed its look after a deploy. What do you check first?](#144-a-chart-changed-its-look-after-a-deploy-what-do-you-check-first)
- [145: Charts are blank in production but work in development. What do you check?](#145-charts-are-blank-in-production-but-work-in-development-what-do-you-check)
- [146: A GeoChart shows no regions. What is the usual cause?](#146-a-geochart-shows-no-regions-what-is-the-usual-cause)
- [147: The chart jumps in height after it loads. How do you prevent the layout shift?](#147-the-chart-jumps-in-height-after-it-loads-how-do-you-prevent-the-layout-shift)
- [148: How do you avoid two redraws when several inputs change together?](#148-how-do-you-avoid-two-redraws-when-several-inputs-change-together)
- [149: Which library should an admin panel use: angular-google-charts, ng2-charts or ngx-echarts?](#149-which-library-should-an-admin-panel-use-angular-google-charts-ng2-charts-or-ngx-echarts)
- [150: How do you structure a chart layer for a large Angular app?](#150-how-do-you-structure-a-chart-layer-for-a-large-angular-app)

---

# Easy Questions (1-50)

## 1: What is angular-google-charts?

It is an Angular wrapper around the Google Charts library. It provides standalone components such as `<google-chart>`, `<dashboard>` and `<control-wrapper>` so you can declare charts in templates instead of calling `google.visualization` by hand. The package is MIT licensed and maintained by its own author on GitHub, not by Google.

## 2: How does angular-google-charts relate to the Google Charts library itself?

The wrapper does not bundle Google Charts. At runtime it loads `https://www.gstatic.com/charts/loader.js`, then loads the chart packages you need, such as `corechart` or `table`. Anything the wrapper does not expose can still be reached through the raw `google.visualization` API, which is why the components give access to the underlying chart and wrapper objects.

## 3: Which Angular and Google Charts versions does angular-google-charts target?

Version 21.x of the package supports Angular 21 and 22 (`@angular/core` `^21.0.0 || ^22.0.0`) and requires RxJS 7.4 or later. It works with Google Charts 45 or higher, and the `safeMode` option needs Google Charts 47 or higher. By default it loads the `current` release of Google Charts, and you can pin a frozen version with the `version` option.

## 4: How do you install angular-google-charts?

Install the package with the npm client that your project already uses. The peer dependencies (Angular and RxJS) are already present in an Angular project, so the install only adds the wrapper and its small runtime dependencies.

```bash
npm install angular-google-charts
```

## 5: Why does angular-google-charts depend on @types/google.visualization?

The package's public types refer to the global `google.visualization` namespace, for example `google.visualization.ChartWrapper` and `google.visualization.DataTable`. The `@types/google.visualization` package supplies those declarations, so TypeScript can check your code that calls the raw API. You normally do not import it. Be aware that version 0.0.75, which the package pins, has no `ChartEditor` declarations, so the package's own typings report three errors when `skipLibCheck` is `false`. Most Angular projects keep `skipLibCheck` on, which hides them.

## 6: Do you need to call provideGoogleCharts to use the chart components?

No. The components work without any providers and fall back to the default configuration, which is `version: 'current'` and `safeMode: false`. Call `provideGoogleCharts` only when you want to change that configuration, for example to pin a Google Charts version or add a Maps API key.

## 7: How do you show a pie chart with the standalone GoogleChartComponent?

Import `GoogleChartComponent` into the component's `imports` array, then bind `type`, `data`, `columns` and `options` in the template. The `columns` input gives the header names, and the first item of each row is the category.

```typescript
import { Component } from "@angular/core";
import { GoogleChartComponent } from "angular-google-charts";

@Component({
  selector: "app-expenses",
  imports: [GoogleChartComponent],
  template: `
    <google-chart
      type="PieChart"
      [data]="data"
      [columns]="columns"
      [options]="options"
      [width]="500"
      [height]="400"
    />
  `,
})
export class ExpensesComponent {
  readonly columns = ["Category", "Amount"];
  readonly data = [
    ["Rent", 1200],
    ["Food", 450],
    ["Transport", 120],
  ];
  readonly options = { title: "Monthly expenses", pieHole: 0.4 };
}
```

## 8: Which components does angular-google-charts export?

The main exports are `GoogleChartComponent` (selector `google-chart`), `ChartWrapperComponent` (`chart-wrapper`), `DashboardComponent` (`dashboard`), `ControlWrapperComponent` (`control-wrapper`) and `ChartEditorComponent` (`chart-editor`). The package also exports `ScriptLoaderService`, `ChartType`, `FilterType`, `provideGoogleCharts`, `GoogleChartsModule` and the config injection tokens. Start with `GoogleChartComponent` and add the others when you need dashboards, raw wrapper access or the editor.

## 9: What is the type input and which values does it accept?

`type` is the Google chart type, such as `PieChart`, `ColumnChart` or `LineChart`. It is a required signal input, so a missing `type` is a compile error in templates. The input accepts the `ChartType` enum values as strings, and the enum is also exported if you prefer typed constants.

## 10: What shape does the data input need?

`data` is an array of rows, and each row is an array of cells. A cell can be a string, a number, a `Date`, a boolean or `null`, or an object with `v` (the value) and `f` (the formatted text). The first column is usually the category or the x-axis value.

```typescript
readonly data = [
  ['London', 8136000],
  ['New York', 8538000],
  ['Paris', 2244000],
];
```

## 11: What does the columns input do, and how does it change the data shape?

`columns` defines the header row of the data table. When you pass `columns`, the rows in `data` do not need a header row, because the component prepends the columns for you. Without `columns`, the first row of `data` is treated as the header.

## 12: Why does the chart need a data value when there is no dashboard?

When a `google-chart` is not inside a `dashboard`, the component checks for `data` in `ngOnInit`. If `data` is missing, it throws an error that says the required input is not set. If the data comes from an async call, either wait until it arrives before rendering the chart with `@if`, or give the chart an empty array and let it redraw when the data arrives.

## 13: How do you pass chart options and what happens to width, height and title?

`options` takes a plain object with the Google Charts options, such as `colors`, `legend` or `vAxis`. The component merges `title`, `width` and `height` from its own inputs into those options, and then the values from `options` win on conflict. Put the chart-wide settings in `options` and use the dedicated inputs for size and title.

## 14: How do you set the width and height of a chart?

Set the `width` and `height` inputs to numbers, which are interpreted as pixels. If you leave them out, Google Charts uses its default size. For a chart that should follow its container, use `dynamicResize` instead of fixed numbers (see the question about dynamicResize).

## 15: What is the ChartType enum?

`ChartType` is a string enum exported by the package with members such as `PieChart`, `ColumnChart`, `LineChart`, `Table` and `Gauge`. Each member maps to a Google Charts package with `getPackageForChart`, so the wrapper loads only the package that the chart needs. Use the enum in TypeScript code when the chart type is chosen at runtime, and the string literal in templates.

```typescript
import { Component } from "@angular/core";
import { ChartType, GoogleChartComponent } from "angular-google-charts";

@Component({
  selector: "app-kind",
  imports: [GoogleChartComponent],
  template: `<google-chart [type]="kind" [data]="data" />`,
})
export class KindComponent {
  readonly kind = ChartType.ColumnChart;
  readonly data = [["Q1", 12]];
}
```

## 16: How do you show a chart title?

Set the `title` input, which the component passes to Google Charts as the title option. You can also set `title` inside `options`, but the `title` input is the simpler choice for a single string. Changing the `title` input later redraws the chart.

## 17: How do you listen to the ready output?

The `ready` output fires once the chart has been drawn for the first time. Its payload is an object with a `chart` property that holds the underlying Google Charts object. Use it when you need to call methods on the chart, such as `getSelection`, after it exists.

```typescript
import { Component } from "@angular/core";
import { ChartReadyEvent, GoogleChartComponent } from "angular-google-charts";

@Component({
  selector: "app-sales",
  imports: [GoogleChartComponent],
  template: `<google-chart
    type="BarChart"
    [data]="data"
    (ready)="onReady($event)"
  />`,
})
export class SalesComponent {
  readonly data = [
    ["Q1", 12],
    ["Q2", 19],
  ];

  onReady(event: ChartReadyEvent) {
    console.log("Chart drawn", event.chart);
  }
}
```

## 18: What does the select output emit?

The `select` output emits an object with a `selection` array. Each item has a `row`, a `column`, or both. A cell selection has both values, a row selection has only `row`, and a column selection has only `column`. Indexes refer to the rows and columns of the data table, not to the visual positions.

## 19: What is the difference between chartMouseOver and a native mouseover?

`chartMouseOver` is an output from the chart's own `onmouseover` event, and it emits the `row` and `column` index of the hovered item. A native `(mouseover)` listener on `<google-chart>` receives the DOM mouse event instead. The wrapper renamed `mouseover` and `mouseleave` to `chartMouseOver` and `chartMouseLeave` in version 21 so that the two kinds of events do not get mixed up.

## 20: What does the error output report?

The `error` output fires when Google Charts reports a problem while drawing, for example when the data cannot be read or the chart type is wrong. The payload has an `id`, a `message`, an optional `detailedMessage` and optional `options`. It does not cover failures to download the loader script, which surface as errors on the subscription instead.

## 21: How do you update a chart when the data changes?

Assign a new array to the `data` input, which means you should replace the array and not mutate it in place. The component detects the new reference through `ngOnChanges`, rebuilds the data table and redraws the chart. Keep the update immutable so that the change is visible to Angular in both signal and template bindings.

```typescript
addRow(category: string, amount: number) {
  this.data = [...this.data, [category, amount]];
}
```

## 22: Does changing options redraw the chart?

Yes. A new `options` object, or a change to `width`, `height`, `title` or `view`, sets the new options on the existing Google Charts wrapper and redraws it. The wrapper object is kept, so Google Charts can animate the transition between the old and new states instead of rebuilding the chart from scratch.

## 23: How do you bind a chart to a template reference and use it from the component class?

Add a template reference variable such as `#sales` to `<google-chart>`, then read it with `viewChild` and the `GoogleChartComponent` type. This is useful when a button or a method needs to call `chart.chart` after the chart has been drawn. Use `viewChild.required` when the chart is always rendered.

```typescript
import { Component, viewChild } from "@angular/core";
import { GoogleChartComponent } from "angular-google-charts";

@Component({
  selector: "app-sales",
  imports: [GoogleChartComponent],
  template: `
    <google-chart #sales type="ColumnChart" [data]="data" />
    <button (click)="exportPng()">Export</button>
  `,
})
export class SalesComponent {
  private readonly sales = viewChild.required<GoogleChartComponent>("sales");
  readonly data = [
    ["Q1", 12],
    ["Q2", 19],
  ];

  exportPng() {
    const chart = this.sales()
      .chart as google.visualization.ChartBaseRenderable | null;
    console.log(chart?.getImageURI());
  }
}
```

## 24: What is the googleChart export name?

The component is registered with `exportAs: 'googleChart'`, which means you can write `#chart="googleChart"` in a template to get the component instance. This is handy when a template needs the component's own properties, such as `chart` or `chartWrapper`, without a `viewChild` query in the class.

## 25: What does the NgModule GoogleChartsModule provide, and is it still needed?

`GoogleChartsModule` imports and exports all five components, and its `forRoot(config)` method provides the same configuration that `provideGoogleCharts` does. It still works, but standalone imports and `provideGoogleCharts` are the recommended way for new projects. Existing NgModule apps can migrate by replacing the module import with the specific component imports.

## 26: How do you plot dates on the horizontal axis?

Put `Date` objects in the first column of `data` and declare that column as a date in `columns` with a `ColumnSpec`. Google Charts then treats the axis as a time scale, with evenly spaced ticks for the dates you pass. Pass real `Date` instances, not formatted strings, otherwise the axis is treated as categories.

```typescript
readonly columns = [
  { type: 'date', label: 'Day' },
  { type: 'number', label: 'Visits' },
];
readonly data = [
  [new Date(2026, 0, 1), 120],
  [new Date(2026, 0, 2), 143],
];
```

## 27: How do you change the colors of the series?

Set the `colors` array in `options`. Google Charts uses the colors in order for each series, so the first entry belongs to the first series. Keep the array in a constant or a computed signal so the options object keeps the same reference between renders.

```typescript
readonly options = {
  colors: ['#1f77b4', '#ff7f0e'],
};
```

## 28: How do you position or hide the legend?

Use the `legend` option. Set `legend: { position: 'bottom' }` to move it, or `legend: { position: 'none' }` to hide it. Google Charts supports other values such as `'right'` and `'top'`, which follow the same pattern.

## 29: What does the view input do?

`view` takes a Google Charts `DataView` definition, either as an object or as a string, and changes which columns and rows the chart shows without changing `data`. For example, you can hide the second column by passing `{ columns: [0, 2] }`. The chart is redrawn when `view` changes, which makes it useful for toggling series on and off.

```typescript
readonly view = { columns: [0, 2] };
```

## 30: What is the difference between ColumnChart and BarChart?

`ColumnChart` draws vertical bars, with categories along the horizontal axis. `BarChart` draws horizontal bars, with categories along the vertical axis. The data format is the same for both, so switching types only means changing the `type` input.

## 31: How do you render a line chart with several series?

Give each series its own column after the first one, and use the same row count for every series. The header row lists one label per series, and every row carries one value per column. Empty values can be written as `null`, which Google Charts draws as a gap.

```typescript
readonly columns = ['Month', 'Web', 'Mobile'];
readonly data = [
  ['Jan', 40, 22],
  ['Feb', 55, null],
  ['Mar', 61, 35],
];
```

## 32: How do you render a table with the Table type?

Set `type="Table"` and provide `columns` and `data`. Google Charts draws a sortable table with a header row, and you can pass `showRowNumber` and `page` options to control paging and numbering. Use the `select` output to react to a clicked row.

```typescript
readonly options = { showRowNumber: true, page: 'enable', pageSize: 10 };
```

## 33: What does the Gauge type need in its data?

A gauge takes a header with one label column and one number column, and one row for each dial. The `options` object controls the range with `min`, `max`, the thresholds with `redFrom` and `redTo`, and the size with `width` and `height`. The same `[data]` and `[columns]` inputs work as for other chart types.

## 34: What does a GeoChart need to render?

A `GeoChart` maps region codes, such as country codes in ISO 3166 format, to colors. The first column holds the region and the second column holds the value. The Google Charts documentation notes that heavy use of GeoChart may be throttled without a Maps API key, which you pass through `provideGoogleCharts({ mapsApiKey })`.

## 35: What does the chart-wrapper component do?

`ChartWrapperComponent` (selector `chart-wrapper`) renders a chart from a single `specs` object, which is the same object you would pass to the `google.visualization.ChartWrapper` constructor. Use it when you want full control of the Google Charts configuration, including `dataSourceUrl`, `query` and `refreshInterval`. For everyday charts, `google-chart` is simpler.

## 36: What does the specs input of chart-wrapper contain?

`specs` is a `google.visualization.ChartSpecs` object with fields such as `chartType`, `dataTable`, `options`, `view`, `dataSourceUrl`, `query` and `refreshInterval`. The component overrides `container` and `containerId`, so you do not set them yourself. Change the object reference to update the chart, because `ngOnChanges` pushes each field to the wrapper and redraws.

## 37: What does the dashboard component do?

`DashboardComponent` (selector `dashboard`) holds one shared `DataTable` and coordinates the `control-wrapper` and `google-chart` elements inside it. When the data changes, it redraws the whole dashboard once, which keeps filters and charts in sync. Its `ready` output fires after the dashboard draws or after a control changes a chart.

## 38: What is the control-wrapper component?

`ControlWrapperComponent` (selector `control-wrapper`) renders a Google Charts control, such as a `CategoryFilter` or a `DateRangeFilter`. You bind it to one or more charts with the `for` input, and set the control type with the `type` input. Controls only work inside a `dashboard`, because the dashboard binds them to the charts.

## 39: What does the chart-editor component do?

`ChartEditorComponent` (selector `chart-editor`) loads the Google Charts chart editor, a dialog where users change the chart type, colors and other options. You call its `editChart` method with a chart component, then wait for the `afterClosed` observable to get the edited `ChartWrapper`, or `null` if the user cancelled. Place the `<chart-editor>` element in your template, since the component loads the editor when it is created.

## 40: Which version of Google Charts does the library load by default?

It loads the `current` release, which is the default of the `version` option. `current` moves forward as Google publishes new releases, so an app that needs stable rendering should pin a frozen version, such as `'49'`, in `provideGoogleCharts`.

## 41: What does the version config option accept?

The `version` option takes a string. It can be a frozen Google Charts version number, such as `'49'`, or the special values `current` and `upcoming`. The package documentation says it works only with Google Charts 45 or higher.

```typescript
provideGoogleCharts({ version: "49" });
```

## 42: What is the mapsApiKey option for?

`mapsApiKey` passes a Google Maps API key to the Google Charts loader, which GeoChart and Map charts use. Google Charts may throttle map requests without a key, so the key improves reliability for public maps. The key is visible in the browser, so restrict it to your site's HTTP referrers in the Google Cloud console.

## 43: How does the wrapper know which Google package to load for a chart type?

The package maps each `ChartType` to a Google Charts package name through the exported helper `getPackageForChart`. For example, `ColumnChart` and `PieChart` map to `corechart`, `Table` maps to `table`, and `Gauge` maps to `gauge`. The component passes that package name to the loader, so the chart's code is downloaded only when a component of that type is created.

```typescript
import { ChartType, getPackageForChart } from "angular-google-charts";

console.log(getPackageForChart(ChartType.PieChart)); // 'corechart'
console.log(getPackageForChart(ChartType.Table)); // 'table'
```

## 44: What is ScriptLoaderService used for?

`ScriptLoaderService` is the injectable that loads the Google Charts loader script and the chart packages. Every chart component uses it internally, and you can inject it yourself to call `loadChartPackages('corechart')` before you draw with the raw API. It is `providedIn: 'root'`, so you do not register it.

## 45: Does the library load the Google Charts script on the server?

No. The loader checks `isPlatformBrowser` before it touches `document`, and on the server `loadChartPackages` returns an empty observable that never emits. The components still render their host elements, so the server output contains empty chart containers that fill in after the browser loads the charts.

## 46: How do you show a placeholder while the chart data loads?

Wrap the chart in an `@if` block that checks the data signal or the loaded flag, and show a loading element otherwise. This avoids creating a chart with no data, which would throw in the standalone case. Once the data arrives, the chart is created with its first set of values.

```typescript
@if (rows(); as data) {
  <google-chart type="ColumnChart" [data]="data" />
} @else {
  <p>Loading chart...</p>
}
```

## 47: What does the chart host element look like in the DOM?

Each chart component renders a host element with the class `google-chart`. Its default styles make the host `display: block` with `width: fit-content`, so it is only as wide as the chart. Google Charts draws an SVG inside the host, so you can style the host element with CSS to add margins or a border.

## 48: What is the license situation for this library and for Google Charts?

angular-google-charts is released under the MIT license, so you can use it in commercial projects. Google Charts is a free service that Google provides under its own terms of use, and it is not an open-source library you vendor into your code. Check Google's current terms before you depend on it for a product that charges users.

## 49: Do lazy-loaded routes need extra setup for angular-google-charts?

No. Import the components in the lazy route's component and they work the same way. The Google Charts loader script is added to the page the first time a chart is created, so a route that has no charts never downloads it.

## 50: How do you list the chart types the library supports?

The `ChartType` enum is a string enum, so `Object.values(ChartType)` returns every supported type name as an array. This is useful for a dropdown that lets users switch chart types at runtime. Pass the selected value to the `type` input, because the input accepts the string form as well.

```typescript
import { Component } from "@angular/core";
import { ChartType } from "angular-google-charts";

@Component({
  selector: "app-chart-picker",
  template: `<select>
    @for (t of chartTypes; track t) {
      <option>{{ t }}</option>
    }
  </select>`,
})
export class ChartPickerComponent {
  readonly chartTypes = Object.values(ChartType);
}
```

# Moderate Questions (51-100)

## 51: How do you set a global Google Charts version and Maps key?

Call `provideGoogleCharts` in the application's providers, usually in `app.config.ts`. The function takes a `GoogleChartsConfig` object, and every chart in the app reads it. Set it once at startup so that every chart loads the same Google Charts version.

```typescript
// app.config.ts
import { ApplicationConfig } from "@angular/core";
import { provideGoogleCharts } from "angular-google-charts";

export const appConfig: ApplicationConfig = {
  providers: [
    provideGoogleCharts({
      version: "49",
      mapsApiKey: "YOUR_MAPS_KEY",
    }),
  ],
};
```

## 52: What does the safeMode option do and what does it need?

When `safeMode` is `true`, Google Charts strips unsafe elements and attributes from any HTML it builds out of your data, such as tooltips and labels that contain HTML. The option is passed to the loader's `safeMode` setting, and the package says it needs Google Charts 47 or higher. Turn it on whenever a label or tooltip contains text that a user can influence.

```typescript
provideGoogleCharts({ version: "49", safeMode: true });
```

## 53: What Google Charts versions does the wrapper support?

The package documentation says it works only with Google Charts 45 or higher, and the Angular peer range is 21 or 22. Do not pin an older version, because the package does not support it. Test a pinned version in your own app before you upgrade, since each frozen release can change how options render.

## 54: What is the GOOGLE_CHARTS_CONFIG token and how does it relate to provideGoogleCharts?

`GOOGLE_CHARTS_CONFIG` is the injection token that holds the static configuration object. `provideGoogleCharts(config)` provides that token with `useValue: config`, and so does `GoogleChartsModule.forRoot(config)`. The lazy configuration token reads it as its default, so you normally only inject it in tests or in custom providers.

## 55: How do you load the configuration lazily with GOOGLE_CHARTS_LAZY_CONFIG?

Provide `GOOGLE_CHARTS_LAZY_CONFIG` with an observable of `GoogleChartsConfig` values. The loader waits for the first value before it loads Google Charts, so you can fetch the Maps key or the version from your backend at startup. A `ReplaySubject` with a buffer of 1 is a common way to feed the observable from a service.

```typescript
import { Injectable } from "@angular/core";
import { ApplicationConfig } from "@angular/core";
import {
  GOOGLE_CHARTS_LAZY_CONFIG,
  GoogleChartsConfig,
} from "angular-google-charts";
import { ReplaySubject } from "rxjs";

@Injectable({ providedIn: "root" })
export class ChartConfigService {
  readonly config$ = new ReplaySubject<GoogleChartsConfig>(1);

  setConfig(config: GoogleChartsConfig) {
    this.config$.next(config);
  }
}

// app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    {
      provide: GOOGLE_CHARTS_LAZY_CONFIG,
      useFactory: (service: ChartConfigService) => service.config$,
      deps: [ChartConfigService],
    },
  ],
};
```

## 56: Why can't you use forRoot and GOOGLE_CHARTS_LAZY_CONFIG together?

The lazy token's default factory reads the static config, but once you provide your own lazy token, that factory is replaced and the static config is ignored. Providing both means one of them silently does nothing, which is easy to miss. Pick one approach per application, and use the lazy token only when the values really come from an async source.

## 57: How do you migrate from GoogleChartsModule to standalone imports?

Replace the module import in each component with the specific components it uses, such as `GoogleChartComponent`, and move the `forRoot` configuration into `provideGoogleCharts`. Remove the `GoogleChartsModule` import from NgModules once no declarations use it. The component names drop the old `GoogleChart` alias, which still exists but is deprecated.

```typescript
// Before
@NgModule({ imports: [GoogleChartsModule.forRoot({ version: "49" })] })
export class AppModule {}

// After
bootstrapApplication(AppComponent, {
  providers: [provideGoogleCharts({ version: "49" })],
});
```

## 58: How do you match chart labels to the app's locale?

The wrapper passes the `LOCALE_ID` token to Google Charts as the `language` setting. Set the locale for your build with the Angular i18n tooling, or provide `LOCALE_ID` yourself, and the number and date formatting in charts follows it. Check the rendered labels in the target locale, since Google Charts uses its own translations for axis and legend text.

## 59: How do you open the chart editor for a chart?

Place `<chart-editor>` in the template, then get it with `viewChild` and call `editChart` with the chart component. The call throws if the editor has not initialized yet, so subscribe to `initialized$` first or wait for it in `ngAfterViewInit`. The chart must also have been drawn, because the editor reads its wrapper.

```typescript
import { AfterViewInit, Component, viewChild } from "@angular/core";
import {
  ChartEditorComponent,
  GoogleChartComponent,
} from "angular-google-charts";
import { firstValueFrom } from "rxjs";

@Component({
  selector: "app-editable",
  imports: [ChartEditorComponent, GoogleChartComponent],
  template: `
    <chart-editor />
    <google-chart #chart type="ColumnChart" [data]="data" />
    <button (click)="edit()">Edit chart</button>
  `,
})
export class EditableComponent implements AfterViewInit {
  private readonly editor = viewChild.required(ChartEditorComponent);
  private readonly chart = viewChild.required<GoogleChartComponent>("chart");
  readonly data = [
    ["Q1", 12],
    ["Q2", 19],
  ];

  private editorReady = false;

  async ngAfterViewInit() {
    await firstValueFrom(this.editor().initialized$);
    this.editorReady = true;
  }

  edit() {
    if (!this.editorReady) return;
    this.editor().editChart(this.chart());
  }
}
```

## 60: What does afterClosed emit and how do you save the edited chart?

`editChart` returns a `ChartEditorRef`, and its `afterClosed()` observable emits the edited `ChartWrapper` when the user saves, or `null` when they cancel. You can persist the change by calling `toJSON()` on the wrapper, which returns a serialized chart definition, and storing that string. Store only the result of the user's choice, not the live object, because the wrapper stays tied to the dialog.

```typescript
this.editor()
  .editChart(this.chart())
  .afterClosed()
  .subscribe((wrapper) => {
    if (wrapper) {
      localStorage.setItem("chart-def", wrapper.toJSON());
    }
  });
```

## 61: How do you cancel the chart editor?

Call `cancel()` on the `ChartEditorRef` returned by `editChart`. This closes the dialog and makes `afterClosed()` emit `null`, so code that waits for the result can run its cancel path without a special case. Keep the reference in a field if a separate cancel button needs it.

```typescript
private editRef?: ChartEditorRef;

startEdit() {
  this.editRef = this.editor().editChart(this.chart());
}

stopEdit() {
  this.editRef?.cancel();
}
```

## 62: How do you pass options to editChart?

`editChart` accepts an optional second argument with options for the editor dialog. Its type, `google.visualization.ChartEditorOptions`, is missing from the typings version that the package pins, so the answer about typings above covers that gap. Leave the second argument out to use the editor's defaults.

## 63: How do you build a dashboard with a date range filter that drives two charts?

Put the `dashboard` element around the controls and charts, give the data as a single table with a date column, and bind one `control-wrapper` to both charts with an array in `for`. The dashboard filters the shared table and redraws both charts together. Use this pattern when filters must affect several charts at once.

```typescript
import { Component } from "@angular/core";
import {
  ControlWrapperComponent,
  DashboardComponent,
  GoogleChartComponent,
} from "angular-google-charts";

@Component({
  selector: "app-sales-dashboard",
  imports: [DashboardComponent, ControlWrapperComponent, GoogleChartComponent],
  template: `
    <dashboard [data]="rows" [columns]="columns">
      <control-wrapper
        #range
        [for]="[salesChart, regionChart]"
        type="DateRangeFilter"
        [options]="{ filterColumnLabel: 'Day' }"
      />
      <google-chart #salesChart type="LineChart" />
      <google-chart #regionChart type="GeoChart" />
    </dashboard>
  `,
})
export class SalesDashboardComponent {
  readonly columns = [
    { type: "date", label: "Day" },
    { type: "string", label: "Region" },
    { type: "number", label: "Sales" },
  ];
  readonly rows = [
    [new Date(2026, 0, 1), "North", 1000],
    [new Date(2026, 0, 2), "South", 1200],
  ];
}
```

## 64: How does a CategoryFilter get its values?

A `CategoryFilter` builds its list of values from the distinct values in the column it filters, so it needs a string column in the dashboard's data. Set `filterColumnLabel` or `filterColumnIndex` in its `options` to choose the column. Users pick one or more values, and the bound charts show only the matching rows.

## 65: Why does control-wrapper need the for input and how many charts can it bind?

The `for` input tells the control which chart or charts it filters, and it is a required input, so a missing binding is a compile error. It accepts a single chart component or an array of them. Every chart in the array must sit inside the same dashboard, because the dashboard connects the controls and charts when it draws.

## 66: How do you persist filter state with the state input and stateChange output?

Bind the control's `state` input to an object, and listen to `stateChange` to store the new state. The state holds values such as the selected range or categories, so saving it in a service or the URL restores the same view later. Write the saved state back through `state` when the page loads.

```typescript
<control-wrapper
  type="DateRangeFilter"
  [for]="chart"
  [state]="savedState()"
  (stateChange)="savedState.set($event)"
/>
```

## 67: What does the control-wrapper ready output tell you?

The control's `ready` output fires after the control has been drawn or redrawn. It is the right moment to hide a loading indicator, or to read the current state with `getState()` on the control's `controlWrapper` reference. Do not rely on a `chart` property in its payload, because the wrapper forwards the event that Google Charts sends.

## 68: Why does a dashboard chart not take its own data input?

Inside a `dashboard`, the dashboard draws every chart from its own shared data table, built from its `data` and `columns` inputs. The chart skips its own draw call while it belongs to a dashboard, and the filters only work on that shared table. Put the data on the dashboard and keep the charts for their type and options.

## 69: How do you use formatters with NumberFormat?

Create a `google.visualization.NumberFormat` and pass it in the `formatters` input with the column index it applies to. The formatter runs on the data table each time the data changes, so the display text follows the new values. Formatters change the displayed text of a cell, not the value that the chart uses to draw.

The formatter class lives on the global `google.visualization` namespace, which exists only after the loader has run. Create formatters after `loadChartPackages` emits, not in a field initializer, or the code throws because `google` is undefined.

```typescript
import { Component, OnInit, inject, signal } from "@angular/core";
import {
  Formatter,
  GoogleChartComponent,
  ScriptLoaderService,
} from "angular-google-charts";

@Component({
  selector: "app-revenue",
  imports: [GoogleChartComponent],
  template: `<google-chart
    type="Table"
    [data]="data"
    [columns]="columns"
    [formatters]="formatters()"
  />`,
})
export class RevenueComponent implements OnInit {
  private readonly loader = inject(ScriptLoaderService);
  readonly columns = ["Product", "Revenue"];
  readonly data = [
    ["Books", 1200.5],
    ["Games", 830],
  ];
  readonly formatters = signal<Formatter[]>([]);

  ngOnInit() {
    this.loader.loadChartPackages("table").subscribe(() => {
      this.formatters.set([
        {
          formatter: new google.visualization.NumberFormat({
            prefix: "$",
            fractionDigits: 2,
          }),
          colIndex: 1,
        },
      ]);
    });
  }
}
```

## 70: How do you use DateFormat with a date column?

Create a `google.visualization.DateFormat` with a `pattern` or `formatType` option, and pass it in `formatters` with the index of the date column. The formatter changes how the date is displayed in tables, tooltips and axis labels, while the underlying value stays a `Date`. Use it instead of pre-formatting strings, so sorting and filtering still work on real dates.

## 71: How do you attach a Google Charts event that is not exposed as an output?

Call `addEventListener(eventName, callback)` on the `google-chart` component after the chart has emitted `ready`. The method registers the listener on the underlying chart and returns a handle. The listener is re-registered when the chart is redrawn, so you do not need to bind it again after an update.

```typescript
private readonly chart = viewChild.required<GoogleChartComponent>('chart');
private handle?: unknown;

onReady() {
  this.handle = this.chart().addEventListener('onmouseover', event => {
    console.log('hovered', event);
  });
}
```

## 72: How do you remove an event listener?

Pass the handle returned by `addEventListener` to `removeEventListener`. The method looks up the stored entry, removes the Google Charts listener, and forgets the handle. Destroyed components clean up their listeners in `ngOnDestroy`, so you only need this call when you want the listener gone while the chart is still on screen.

## 73: How do you get the underlying chart object after the chart is drawn?

Read the `chart` property of the `google-chart` component after the `ready` output has fired. It returns the `google.visualization.ChartBase` object, which has methods such as `getSelection` and `setSelection`. The `getImageURI` method is declared on the renderable chart classes, so cast the value to `google.visualization.ChartBaseRenderable` before you call it. Before the first draw it has no chart to return, so reading it earlier gives `null` or throws.

## 74: How do you get raw ChartWrapper access with chartWrapper and wrapperReady$?

Use `wrapperReady$`, an observable that emits the `google.visualization.ChartWrapper` once it exists, or read `chartWrapper` after that point. The `chartWrapper` getter throws if the wrapper has not been created yet, so subscribe first in code that runs early. This is the escape hatch for Google Charts features that the inputs do not cover.

```typescript
ngAfterViewInit() {
  this.chart().wrapperReady$.subscribe(wrapper => {
    console.log(wrapper.getChartType());
  });
}
```

## 75: Why does reading chart or chartWrapper before ready fail?

The components create the Google Charts wrapper inside a subscription to the script loader, which emits only after the script and the chart package have loaded. Until then there is no wrapper, so the getters have nothing to return. Read these properties in the `ready` handler or after `wrapperReady$` emits, and not in the constructor or `ngOnInit`.

## 76: How do you use ChartWrapperComponent with a full specs object?

Pass a `specs` object with `chartType`, `dataTable` and `options`, and leave out `container` and `containerId`, because the component sets them. The component creates one wrapper on load and pushes later changes to it. Use it when the chart definition comes from a configuration file or a backend response.

```typescript
import { Component } from "@angular/core";
import { ChartWrapperComponent } from "angular-google-charts";

@Component({
  selector: "app-chart-from-config",
  imports: [ChartWrapperComponent],
  template: `<chart-wrapper [specs]="specs" />`,
})
export class ChartFromConfigComponent {
  readonly specs = {
    chartType: "BarChart",
    dataTable: [
      ["Team", "Points"],
      ["Red", 14],
      ["Blue", 9],
    ],
    options: { title: "Standings", legend: { position: "none" } },
  };
}
```

## 77: How do you bind a chart to a remote data source with a query?

Set `dataSourceUrl` and `query` in the `specs` object. Google Charts then fetches the data itself and applies the query language, which is useful when a Google Visualization data source endpoint serves the rows. Use `refreshInterval` to poll the source, in seconds, when the data changes often.

```typescript
readonly specs = {
  chartType: 'LineChart',
  dataSourceUrl: 'https://example.com/api/visits',
  query: 'select A, B',
  refreshInterval: 30,
};
```

## 78: How do you draw a chart yourself with ScriptLoaderService?

Inject `ScriptLoaderService`, call `loadChartPackages` with the package you need, and in the subscription create a `google.visualization.ChartWrapper` or a chart class with a container element. This bypasses the wrapper components, so the cleanup and resize logic is yours to write. Use it for a chart type that the components do not support, or for a custom control.

```typescript
import {
  AfterViewInit,
  Component,
  ElementRef,
  inject,
  viewChild,
} from "@angular/core";
import { ScriptLoaderService } from "angular-google-charts";

@Component({
  selector: "app-raw-pie",
  template: `<div #host></div>`,
})
export class RawPieComponent implements AfterViewInit {
  private readonly loader = inject(ScriptLoaderService);
  private readonly host = viewChild.required<ElementRef<HTMLElement>>("host");

  ngAfterViewInit() {
    this.loader.loadChartPackages("corechart").subscribe(() => {
      const table = google.visualization.arrayToDataTable([
        ["Task", "Hours"],
        ["Work", 8],
        ["Sleep", 8],
      ]);
      new google.visualization.PieChart(this.host().nativeElement).draw(table, {
        title: "Day",
      });
    });
  }
}
```

## 79: How do you check whether google.charts is already loaded?

Call `isGoogleChartsAvailable()` on `ScriptLoaderService`. It returns `true` when the global `google.charts` object exists, which means the loader has run and you can draw without waiting. If it returns `false`, call `loadChartPackages` and wait for it to emit.

## 80: Can you preload Google Charts in index.html and what changes when you do?

You can add the loader script tag to `index.html`, and the service then reuses that tag instead of adding another one. Preloading removes the wait for the first chart, at the cost of loading the script on every page, including pages without charts. The README suggests preloading only when the first screen of the app has a chart.

```html
<script src="https://www.gstatic.com/charts/loader.js" async></script>
```

## 81: How does dynamicResize redraw a chart when its container changes size?

Set `dynamicResize` to `true` on `google-chart`. The component observes its own host element with a `ResizeObserver` and redraws the chart after the size settles, with a debounce of 100 milliseconds. The redraw happens only in the browser, and the observer is disconnected when the component is destroyed.

```html
<div class="panel">
  <google-chart type="ColumnChart" [data]="data" [dynamicResize]="true" />
</div>
```

## 82: Why might dynamicResize cause a redraw loop, and how does the component prevent it?

Drawing a chart can change the size of its own element, for example when the chart grows to fit its labels. That size change would trigger another draw, and so on. The component stores the size it had at the last draw and ignores size events that match it, so only a real change from outside causes a redraw.

## 83: How do you make a chart fill the width of its container?

The host element is `width: fit-content` by default, so the chart shrinks to its own width. Override the host style in your component so that it takes the full width, and leave the `width` input unset so Google Charts uses the element's width. Combine this with `dynamicResize` so the chart follows the container.

```typescript
@Component({
  selector: "app-full-width",
  imports: [GoogleChartComponent],
  template: `<google-chart
    type="LineChart"
    [data]="data"
    [dynamicResize]="true"
  />`,
  styles: `
    :host {
      display: block;
    }
    google-chart {
      width: 100%;
    }
  `,
})
export class FullWidthComponent {
  readonly data = [
    ["Day", "Visits"],
    ["Mon", 12],
    ["Tue", 18],
  ];
}
```

## 84: Why does a chart in a hidden tab or collapsed panel draw at the wrong size?

Google Charts measures its container when it draws, and a container with `display: none` has a width and height of zero. The chart then draws at a size of zero or at its default size, and it does not recover when the tab opens. Use `dynamicResize` so the component redraws when the container gets its real size, or render the chart only when the tab is visible.

## 85: How do you test a component that renders google-chart in unit tests?

Provide a fake `ScriptLoaderService` with a `loadChartPackages` that returns `EMPTY`, so the chart components never create a Google Charts wrapper. The test can then check the inputs and the template without needing the real script. Assert on the chart's inputs through `DebugElement` or on the component's own data, not on rendered SVG.

## 86: How do you stub ScriptLoaderService in tests?

Provide the stub in `TestBed.configureTestingModule`. `ScriptLoaderService` is `providedIn: 'root'`, so a provider in the test module replaces it for every component under test. A stub that returns `EMPTY` is enough for most component tests.

```typescript
import { TestBed } from "@angular/core/testing";
import { EMPTY } from "rxjs";
import { ScriptLoaderService } from "angular-google-charts";

beforeEach(() => {
  TestBed.configureTestingModule({
    providers: [
      {
        provide: ScriptLoaderService,
        useValue: {
          loadChartPackages: () => EMPTY,
          isGoogleChartsAvailable: () => false,
        },
      },
    ],
  });
});
```

## 87: How do you feed a computed signal into the data input?

Bind the `data` input to a signal with `()`, for example `[data]="rows()"`, and define `rows` as a `computed` that derives the rows from other signals. When the source signals change, the computed produces a new array, and the component sees a new reference and redraws. Avoid mutating the array the computed returns, because the reference would not change.

```typescript
import { Component, computed, signal } from "@angular/core";
import { GoogleChartComponent } from "angular-google-charts";

@Component({
  selector: "app-filtered",
  imports: [GoogleChartComponent],
  template: `<google-chart
    type="BarChart"
    [data]="rows()"
    [columns]="columns"
  />`,
})
export class FilteredComponent {
  readonly columns = ["Product", "Units"];
  readonly sales = signal([
    { product: "Pens", units: 40, region: "EU" },
    { product: "Books", units: 25, region: "US" },
  ]);
  readonly region = signal<"EU" | "US">("EU");

  readonly rows = computed(() =>
    this.sales()
      .filter((s) => s.region === this.region())
      .map((s) => [s.product, s.units]),
  );
}
```

## 88: How do you use angular-google-charts in a zoneless application?

Pass the inputs as signals or through the async pipe, so Angular knows when a new value arrives without zone.js. The chart's `ready` and `select` outputs are emitted from Google Charts callbacks, and the library runs its loader callbacks inside `NgZone.run`. Handlers that write to signals update the view, but a handler that only changes a plain field may not refresh it, so test the chart's handlers in your zoneless build.

## 89: How do you show a loading state and an error state around a chart?

Keep a `loading` signal and an `error` signal in the component, set `error` from the `error` output of the chart, and show a message in the template with `@if`. Clear the loading flag in the `ready` handler so the placeholder disappears once the chart has drawn. Keep the chart in the DOM while it loads if you want a fixed size and no layout shift.

```typescript
readonly loading = signal(true);
readonly error = signal<string | null>(null);

onReady() {
  this.loading.set(false);
}

onError(event: { message: string }) {
  this.error.set(event.message);
}
```

## 90: How do you theme a chart for light and dark mode?

Google Charts does not read CSS variables for its colors, so pass the colors and text colors through `options`. Keep one options object per theme, for example built from a signal that changes with the app theme, and assign the new object to `options`. The chart redraws with the new colors without any reload.

```typescript
readonly theme = signal<'light' | 'dark'>('light');

readonly options = computed(() => {
  const dark = this.theme() === 'dark';
  return {
    backgroundColor: dark ? '#1b1d22' : '#ffffff',
    titleTextStyle: { color: dark ? '#e6e6e6' : '#222222' },
    hAxis: { textStyle: { color: dark ? '#c9c9c9' : '#444444' } },
  };
});
```

## 91: How do you pass design-system colors and fonts into the chart?

Read the tokens from your design system once and map them to the Google Charts options, such as `colors`, `fontName` and `titleTextStyle`. Do not hard-code hex values in each chart, because a single shared options factory keeps every chart on the same palette. Google Charts uses the same values for the legend, axes and tooltips.

## 92: How do you make a chart accessible to screen reader users?

Google Charts draws SVG without a text alternative for the data, so add a text summary near the chart and give the host element an `aria-label` or `role="img"` with a description. Provide the same numbers in a table for users who need them. Keep colors distinct for color-blind readers, and do not rely on color as the only way to tell series apart.

```html
<figure>
  <google-chart
    type="PieChart"
    [data]="data"
    [columns]="columns"
    aria-label="Expenses by category"
  />
  <figcaption>Rent is 60 percent of the monthly total.</figcaption>
</figure>
```

## 93: How do you build a reusable chart component on top of google-chart?

Create a wrapper component with typed inputs such as `rows`, `kind` and `title`, and put the shared `options`, `colors` and `height` inside it. The wrapper then renders `<google-chart>` with those values, so every chart in the app keeps the same look. Expose only the outputs your app needs, and keep the library's types out of your public API when you can.

```typescript
import { Component, computed, input } from "@angular/core";
import { ChartType, GoogleChartComponent } from "angular-google-charts";

@Component({
  selector: "app-metric-chart",
  imports: [GoogleChartComponent],
  template: `<google-chart
    [type]="kind()"
    [data]="rows()"
    [options]="options()"
    [height]="260"
  />`,
})
export class MetricChartComponent {
  readonly kind = input<ChartType>(ChartType.ColumnChart);
  readonly rows = input.required<(string | number)[][]>();
  readonly title = input("");

  readonly options = computed(() => ({
    title: this.title(),
    colors: ["#2563eb", "#16a34a"],
    legend: { position: "bottom" },
  }));
}
```

## 94: How do you choose between google-chart and chart-wrapper?

Use `google-chart` for almost every case, because its inputs map directly to the usual Google Charts options and it handles the data table for you. Use `chart-wrapper` when the whole chart definition is a single object, such as one loaded from configuration, or when you need the `dataSourceUrl` and `query` features. Both components expose the same `ready` and `select` outputs, so switching later is cheap.

## 95: How do you configure tooltips with the tooltip option?

Set `tooltip` in `options` to control the content and trigger. The `trigger` value can be `'focus'`, `'selection'` or `'none'`, and `isHtml: true` lets the tooltip show markup from your data. Leave `isHtml` off unless you must show HTML, because it turns the tooltip text into a security risk.

```typescript
readonly options = {
  tooltip: { trigger: 'focus', isHtml: false },
};
```

## 96: How do you build a combo chart with a secondary axis?

Use `type="ComboChart"` with one column per series, then set `series` to choose each series' chart type and axis. The `targetAxisIndex` option moves a series to the right-hand axis, and `vAxes` gives each axis its own title. This is the simplest way to show revenue and a rate on one chart.

```typescript
readonly columns = ['Month', 'Revenue', 'Growth %'];
readonly data = [['Jan', 1200, 4], ['Feb', 1350, 12], ['Mar', 1280, -5]];
readonly options = {
  seriesType: 'bars',
  series: { 1: { type: 'line', targetAxisIndex: 1 } },
  vAxes: { 0: { title: 'Revenue' }, 1: { title: 'Growth %' } },
};
```

## 97: How do you format axis labels with a number pattern?

Set a `format` string on the axis option, such as `vAxis: { format: '#,##0' }` for thousands separators. The format applies only to the axis labels, so tooltips need their own `formatters` entry to match. Keep axis and tooltip formats the same so the numbers agree.

## 98: How do you control chart animations?

Set the `animation` option to a `duration` in milliseconds and an `easing` value such as `'out'`. Because the wrapper is created once and reused, updates animate from the old state to the new one. Turn animation off by leaving `animation` out, or by setting `startup: false` when you only want it on updates.

```typescript
readonly options = {
  animation: { duration: 500, easing: 'out', startup: true },
};
```

## 99: How do you build a drill-down with the select output?

Listen to `select` and read `event.selection`, which lists the rows or cells the user clicked. Use the `row` index to find the matching record in your own array, then update another chart or a route parameter. Keep the record lookup in your own data, because the row index refers to the data table, which might be a view.

```typescript
onSelect(event: ChartSelectionChangedEvent) {
  const row = event.selection[0]?.row;
  if (row !== undefined) {
    this.selectedRegion.set(this.regions[row]);
  }
}
```

## 100: How do you export a chart as a PNG?

Call `getImageURI()` on the chart object, which is available after `ready`. The typings declare `getImageURI` on the renderable chart classes rather than on the generic `ChartBase` type, so cast the value as shown. It returns a data URL that you can place in an `<a>` element with a `download` attribute. The image is rendered by Google Charts at the current size, so set the chart's `width` and `height` before you export.

```typescript
exportPng(chart: GoogleChartComponent) {
  const renderable = chart.chart as google.visualization.ChartBaseRenderable | null;
  const link = document.createElement('a');
  link.href = renderable?.getImageURI() ?? '';
  link.download = 'chart.png';
  link.click();
}
```

# Advanced Questions (101-150)

## 101: How does ScriptLoaderService find and inject the loader script?

It first looks for a `<script>` element on the page whose `src` is `https://www.gstatic.com/charts/loader.js`. If it finds none, it creates a new script element with `async` set, appends it to `<head>`, and listens for its `load` and `error` events. An existing tag, such as one you added in `index.html`, is reused, so the library never adds two copies of the loader.

## 102: Why does the service keep a loading flag and a shared Subject?

Several chart components often start at the same time, and each one calls `loadChartPackages`. The `isLoadingScript` flag makes sure only the first call creates a script tag. Later calls get the same Subject as an observable and wait for the same `load` event, so the page never has to download the loader more than once.

## 103: What happens when loadChartPackages is called several times with different packages?

Each call runs `google.charts.load` with its own package list, and each subscriber resolves when its load callback runs. Google Charts loads the packages requested so far, so a second call adds packages rather than replacing the first.

## 104: Why do the loader callbacks run inside NgZone.run?

Google Charts calls its callbacks from outside Angular, so a result written there would not trigger change detection by itself. Running the callback in `NgZone.run` makes Angular treat the result as an event inside the application, so bindings and outputs update. This is the usual pattern for any third-party callback that changes component state.

## 105: How does the library behave during server-side rendering?

The service checks `isPlatformBrowser` before it touches `document` or `google`. On the server `loadChartPackages` returns `EMPTY`, so the subscription never runs and no wrapper is created. The host elements still render, which means the server output is an empty chart container, and reading `chart` or `chartWrapper` on the server throws because the wrapper does not exist.

## 106: How do you avoid hydration problems with charts?

The chart host renders nothing in its template, so the server and the client produce the same empty element and hydration matches. Google Charts writes the SVG into the host only in the browser, after hydration finishes. Do not put your own nodes inside `google-chart`, because its template has no content projection and anything you place there is not rendered.

## 107: Which Content Security Policy rules does the library need?

The loader script comes from `https://www.gstatic.com/charts/loader.js`, so `script-src` must allow `https://www.gstatic.com`. The loader then requests further scripts from the same host, which is the reason a policy that allows only the first file fails. Map and GeoChart types may also reach Google map endpoints, so check the browser console for blocked URLs and add exactly the hosts it reports.

```
Content-Security-Policy: script-src 'self' https://www.gstatic.com;
```

## 108: What happens when the loader script fails to load?

The service sets an error on its Subject and logs `Failed to load the google charts script!`. The chart components subscribe to `loadChartPackages` without an error callback, so the error becomes an unhandled error in the browser and the chart stays empty. The `error` output does not cover this case, so catch it yourself when you use `ScriptLoaderService` directly and show a fallback.

## 109: Why is the wrapper created only once?

The component creates the `ChartWrapper` the first time its package loads, and later changes update that same object with `setDataTable`, `setOptions` or `setChartType` before a redraw. Google Charts can then animate from the old state to the new one, which a new chart would not do. The trade-off is that the component must clean up the wrapper when it is destroyed.

## 110: How does a change to each input reach the chart?

`ngOnChanges` checks which inputs changed and calls one method for each. `data`, `columns` and `formatters` rebuild the data table and call `setDataTable`, `type` calls `setChartType`, `options`, `width`, `height` and `title` call `setOptions`, and `view` calls `setView`. A single change batch triggers one redraw, however many inputs changed in it.

## 111: Why does the component clean up listeners and the wrapper on destroy?

Google Charts keeps a reference to every listener it registers, so a destroyed component would stay in memory while the chart object lives. On destroy the library unsubscribes the resize observer, clears its own listener map, and calls `destroyWrapper`, which removes all listeners from the wrapper and its chart. Without this step, long-lived pages that create and destroy charts slowly leak memory.

## 112: Why do the loader subscriptions use takeUntilDestroyed?

A chart can be destroyed before the Google Charts script finishes loading, for example when the user leaves a route quickly. `takeUntilDestroyed(this.destroyRef)` unsubscribes from the loader when the component is destroyed, so the callback never creates a wrapper for a component that no longer exists. The same pattern appears in the dashboard and control components.

## 113: How does a dashboard coordinate redraws across its charts?

The dashboard holds one `google.visualization.Dashboard` and one shared data table. When its `data` changes, it builds the table again and calls `dashboard.draw` once, which redraws every bound chart and control. Each control binds to its charts after their wrappers are ready, which is why the dashboard waits for the wrapper observables before it creates the bindings.

## 114: How does dynamicResize avoid redraw loops?

The component emits a size string from a `ResizeObserver`, runs it through `debounceTime(100)`, and filters out any size equal to the one stored at the last draw. The stored size is taken in the chart's `ready` handler, so a redraw that changes the element's own size does not start another redraw. Only a size change caused from outside the chart triggers a redraw.

## 115: Why do the chart components use OnPush?

The chart components have an empty template, so there is nothing for Angular to check in their views. OnPush keeps Angular from running change detection on them unless an input changes, which matches their behavior. The actual work happens in `ngOnChanges`, which still runs for every changed input.

## 116: How do signal inputs affect when ngOnChanges runs?

Signal inputs still produce `SimpleChanges` for `ngOnChanges`, so the library can detect which input changed. The handler reads the current value with `this.data()` and the other signals, which means the values it sees are always the latest. Reading an input signal inside an effect or computed in your own code works the same way, and it updates when the signal changes.

## 117: How should you handle large datasets?

Each data change calls `arrayToDataTable` over the full array, so the cost grows with the number of rows and the work happens on the main thread. Aggregate the data before it reaches the chart, for example by day instead of by minute, and send only the columns the chart uses. For very large sources, use `chart-wrapper` with `dataSourceUrl` and `query` so the filtering happens on the server.

## 118: What does recreating the options object on every change detection cost?

A template call such as `[options]="makeOptions()"` returns a new object each time Angular checks the template. The component sees a new reference, calls `setOptions` and redraws, so the chart animates or flickers on every unrelated change. Store the options in a constant or a `computed` signal so the reference changes only when the options really change.

```typescript
// Causes a redraw on every change detection pass
// <google-chart [options]="makeOptions()" />

// Redraws only when the theme changes
readonly options = computed(() => ({ colors: this.theme() === 'dark' ? ['#8ab4f8'] : ['#1a73e8'] }));
```

## 119: How do formatters change the cost of a data update?

Formatters run over the data table each time `data`, `columns` or `formatters` changes, so every update pays for the formatting work again. A new `formatters` array on each change detection pass causes a full rebuild, the same as a new `data` array. Keep formatter instances stable and create them once after the loader has run.

## 120: What are the security risks of HTML in tooltips and labels?

Google Charts can render HTML in tooltips and in some labels when the data or options ask for it, such as `isHtml: true` on a tooltip. If that HTML contains user-supplied text, a script or an event handler in the input can run in your page. Keep `isHtml` off, escape any user text you must show, and turn on `safeMode` so Google Charts strips unsafe elements and attributes from the HTML it builds.

```typescript
provideGoogleCharts({ version: "49", safeMode: true });
```

## 121: How should you manage the Maps API key in the config?

The Maps key is sent to the browser, so anyone can read it from the page or the network traffic. Restrict the key in the Google Cloud console to your site's HTTP referrers and to the Maps APIs the app needs. If the key must stay hidden, do not put it in the client config at all, because the lazy configuration cannot hide it from the browser either.

## 122: How do Google Charts terms affect a production app?

The library loads Google's hosted loader, so charts need network access to Google's servers and the app is not a self-contained bundle. Google Charts is provided under Google's terms of service and its own usage conditions, and those can change, so review them before you launch. Check the terms with your legal team when the chart is part of a paid product.

## 123: When should you choose another library over angular-google-charts?

Choose another library when the charts must work offline or on a network that blocks Google, because this wrapper always loads the hosted loader. Choose one that bundles the chart code when you need full control of rendering, custom interactions, or SVG output you can style deeply. Compare the license and the bundle size too, since the other options may be commercial or heavier.

## 124: How do you unit test components without the real Google script?

Stub `ScriptLoaderService` with `loadChartPackages` returning `EMPTY`, which stops the chart components from creating a wrapper. Test your own logic, such as the data you pass and the handlers for `ready` and `select`, by calling the handler methods directly with fake event payloads. Use a real browser test for the drawing itself.

## 125: How do you write an end-to-end test that waits for a chart to draw?

Wait for the drawn output, not for the page to load, because the chart is added after the loader finishes. Google Charts writes an `svg` element inside the `google-chart` host when it draws, so a locator on that element with a visibility check is a good signal. Assert on the labels or the data in the SVG only when the test needs them, since the markup is Google's and can change between releases.

```typescript
import { expect, test } from "@playwright/test";

test("sales chart draws", async ({ page }) => {
  await page.goto("/sales");
  await expect(page.locator("google-chart svg").first()).toBeVisible();
});
```

## 126: How do you test formatters and data transforms without drawing a chart?

Keep the transforms in plain functions that take your domain objects and return the `Row[]` or `Formatter` inputs. A pure function needs no Google Charts code, so unit tests can run it in Node without a browser. Create the actual `google.visualization.NumberFormat` only in the component, after the loader has run.

```typescript
import { Row } from "angular-google-charts";

export function toRows(sales: { day: Date; units: number }[]): Row[] {
  return sales.map((s) => [s.day, s.units]);
}
```

## 127: How do you move from EventEmitter outputs to OutputEmitterRef?

Existing `subscribe` calls keep working, because `OutputEmitterRef` has a `subscribe` method. For RxJS operators, wrap the output with `outputToObservable` from `@angular/core/rxjs-interop`, which returns an observable you can pipe. Replace `@Output` decorators in your own components with `output()` at the same time, so the types stay consistent.

## 128: What breaking changes came with version 21 compared with 16.x?

Version 21 requires Angular 21 or 22, and the inputs became signals, so reading an input in code needs a call such as `chart.data()`. The outputs became `OutputEmitterRef` values, and the native `mouseover` and `mouseleave` names became `chartMouseOver` and `chartMouseLeave`. The `type` input on `google-chart` and `control-wrapper` and the `for` input on `control-wrapper` are now required, so a missing one fails at compile time.

## 129: Why are the deprecated aliases still exported?

The package still exports `GoogleChart`, `ChartWrapper`, `Dashboard`, `ControlWrapper` and `ChartEditor` as deprecated aliases of the `*Component` classes. The aliases let existing imports keep compiling while you migrate. Rename the imports when you touch a file, and let the deprecation warnings guide the change.

## 130: How do you turn the ready output into an observable?

Pass the output to `outputToObservable`, then pipe it like any other stream. The observable emits once per draw, and the operators such as `take(1)` let you react only to the first draw. This is the cleanest way to combine a chart's readiness with other async data.

```typescript
import { Component, inject, viewChild, AfterViewInit } from "@angular/core";
import { outputToObservable } from "@angular/core/rxjs-interop";
import { GoogleChartComponent } from "angular-google-charts";
import { take } from "rxjs";

@Component({
  selector: "app-ready-demo",
  imports: [GoogleChartComponent],
  template: `<google-chart #chart type="ColumnChart" [data]="data" />`,
})
export class ReadyDemoComponent implements AfterViewInit {
  private readonly chart = viewChild.required<GoogleChartComponent>("chart");
  readonly data = [
    ["Q1", 12],
    ["Q2", 19],
  ];

  ngAfterViewInit() {
    outputToObservable(this.chart().ready)
      .pipe(take(1))
      .subscribe(({ chart }) => console.log("first draw", chart));
  }
}
```

## 131: How do the ready payloads differ across the components?

`google-chart` and `chart-wrapper` emit `ready` with an object that has a `chart` property. The `dashboard` emits `ready` with no payload, because it covers several charts at once. The `control-wrapper` forwards the event that Google Charts sends for controls, so read the control's state from its `controlWrapper` reference instead of from the payload.

## 132: How do you handle data that Google Charts cannot read?

Validate the rows before you bind them, because a malformed row can throw while the component builds the data table. That error happens inside the component's subscription, so it does not reach the `error` output. Check that every row has the same number of cells as the columns, and that numbers are numbers, before you set the `data` input.

```typescript
function assertRows(rows: Row[], width: number): void {
  for (const row of rows) {
    if (row.length !== width) {
      throw new Error(`Expected ${width} cells, got ${row.length}`);
    }
  }
}
```

## 133: How do you stream updates to a chart that receives many small changes?

Each new `data` array causes a full redraw, so a stream of updates can make the chart stutter. Collect the updates in a buffer and assign the `data` array once per animation frame or on a short timer, for example with `auditTime(100)`. This keeps the redraw count low while the newest values still reach the chart.

```typescript
import { Component, OnInit } from "@angular/core";
import { GoogleChartComponent, Row } from "angular-google-charts";
import { Subject, auditTime } from "rxjs";

@Component({
  selector: "app-live-feed",
  imports: [GoogleChartComponent],
  template: `<google-chart type="LineChart" [data]="data" />`,
})
export class LiveFeedComponent implements OnInit {
  private readonly updates = new Subject<Row>();
  private readonly rows: Row[] = [];
  data: Row[] = [];

  push(row: Row) {
    this.rows.push(row);
    this.updates.next(row);
  }

  ngOnInit() {
    this.updates.pipe(auditTime(100)).subscribe(() => {
      this.data = [...this.rows];
    });
  }
}
```

## 134: How do rapid updates interact with chart animations?

Each `setDataTable` followed by `draw` starts a new animation from the chart's current state. If updates arrive faster than the animation duration, the chart keeps restarting and looks jerky. Shorten the animation duration for live data, or disable it with `animation.startup` for the first draw only, and throttle the updates as in the previous answer.

## 135: How do you highlight a row in one chart when the user selects a row in another?

Listen to `select` on the first chart, then call `setSelection` on the second chart's underlying chart object with the same row index. The second chart's `chart` property must exist, so wait for its `ready` output before you call the method. Clear the other selection to avoid two charts highlighting different rows.

```typescript
onSelect(event: ChartSelectionChangedEvent) {
  const row = event.selection[0]?.row;
  if (row !== undefined) {
    this.regionChart().chart?.setSelection([{ row, column: null }]);
  }
}
```

## 136: How do you respond to a region click on a GeoChart?

Listen for the `regionClick` event with `addEventListener` after the chart emits `ready`. The event payload contains the region code, which is the value in your first column, so you can look up the matching record. This is separate from the `select` output, which reports the row index of the selection.

## 137: How do you restore a saved chart definition after the editor saves it?

Store the string from `ChartWrapper.toJSON()`, then parse it and pass the object to `chart-wrapper` through `specs`. The `specs` doc comment says a serialized string is accepted, but the component spreads the value into the wrapper options, so pass a parsed object instead. Test the round trip in your app, because the saved definition holds Google Charts internals that can change between versions.

```typescript
const specs = JSON.parse(localStorage.getItem("chart-def") ?? "{}");
```

## 138: How do you sync filter state with the URL?

Bind the control's `state` input to a signal that reads the query parameters, and write `stateChange` back to the router with `navigate` and `queryParamsHandling: 'merge'`. The page then restores the same filter after a reload or when someone opens a shared link. Keep the state object small, because long URLs are hard to share.

## 139: How do you use async data with an OnPush component and the async pipe?

Expose the data as an observable, then unwrap it in the template with `@if` and `async`. The chart receives a new array each time the observable emits, and OnPush checks the template only when the observable fires. This avoids manual subscriptions, and the pipe unsubscribes when the component is destroyed.

```typescript
readonly rows$ = this.api.salesByDay();
```

```html
@if (rows$ | async; as rows) {
<google-chart type="LineChart" [data]="rows" />
}
```

## 140: How do you print a dashboard with angular-google-charts?

Charts are drawn as SVG at the size of their container, so the print layout can differ from the screen layout. Listen to `beforeprint` and redraw the charts with the print width, then restore them after `afterprint`. Use print CSS to hide controls that do not belong on paper.

## 141: How do you load many charts on one page efficiently?

All chart components share one loader script, and each package loads once, so the cost is mostly the packages themselves. Group the charts that use the same package, such as `corechart`, so the first draw does the download and the others reuse it. Lazy-load a rarely used chart type inside its own route or `@defer` block, so the page does not download packages it does not show.

## 142: How do you use charts inside a virtual scroll list?

Each chart is a full wrapper with its own listeners, so a long list of charts costs memory and draw time. Render charts only for the rows near the viewport, and let the components destroy when rows scroll away. Pair this with `dynamicResize` for rows whose width changes with the container.

## 143: How do you check for memory leaks with many charts?

Create and destroy charts in a loop on a test page, then take two heap snapshots in the browser developer tools and compare the detached DOM and listener counts. A steady growth in detached `google-chart` elements means something keeps a reference, most often a listener that was registered outside the component. Remove those listeners with `removeEventListener` when the component is destroyed.

## 144: A chart changed its look after a deploy. What do you check first?

Check whether the `version` option is set to `current` or to a frozen number. The `current` release moves forward, so a deploy can pick up new defaults without any code change. Pin a frozen version in `provideGoogleCharts` and upgrade on purpose, after checking the rendering against the Google Charts release notes.

## 145: Charts are blank in production but work in development. What do you check?

Check the browser console for blocked requests, because a Content Security Policy or a network rule can stop `loader.js` from loading. Confirm that the loader request to `www.gstatic.com` succeeds in the production network tab. If the page works only without ad blockers or privacy filters, the blocking rule is the cause, and the fix is an allowed host, not a code change.

## 146: A GeoChart shows no regions. What is the usual cause?

The first column must hold region codes that Google Charts recognizes, such as ISO 3166 country codes like `'DE'` or `'US'`, or full names that match its gazetteer. A column with names like `'Germany'` often works, but mixed formats break the match. Set the `region` option, for example to `'world'`, and check the codes with a small table before you blame the wrapper.

## 147: The chart jumps in height after it loads. How do you prevent the layout shift?

The chart host has no height until Google Charts draws, so the page below moves when the chart appears. Set a `height` input, or wrap the chart in a container with a fixed `min-height` that matches the chart height. The placeholder from the loading state should use the same size.

## 148: How do you avoid two redraws when several inputs change together?

Inputs that change in the same change detection pass arrive in one `ngOnChanges` call, and the component redraws once at the end of that call. Changes made in separate ticks, such as two `setTimeout` calls, redraw each time. Update related values in one assignment, for example a single `computed` options object, so the chart draws once.

## 149: Which library should an admin panel use: angular-google-charts, ng2-charts or ngx-echarts?

Choose angular-google-charts when the team wants Google's charts, its tables and its dashboard controls, and when the app can reach Google's servers. Choose ng2-charts for simple Chart.js charts with a familiar API. Choose ngx-echarts when you need many chart types, large data and rich interactions. Base the decision on the chart types you need, the data size and the license terms.

## 150: How do you structure a chart layer for a large Angular app?

Put the Google Charts configuration in one `provideGoogleCharts` call, and put the shared options and palette in one factory function. Build a small set of wrapper components, such as a metric card and a time series, that take typed inputs and render `google-chart` with the shared options. Keep the data transforms in pure functions that are easy to test, and keep feature components responsible only for loading their data.
