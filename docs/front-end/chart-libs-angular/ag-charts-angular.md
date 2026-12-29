# AG Charts Angular Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 questions and answers about the AG Charts Angular wrapper: 50 easy, 50 moderate and 50 advanced. The answers target `ag-charts-angular` 15.0.0, which pairs with `ag-charts-community` 15.0.0 and `ag-charts-enterprise` 15.0.0 and needs `@angular/core` 21 or later (the examples were typechecked against Angular 22). They focus on the Angular integration: the components, inputs and outputs, the lifecycle, signals, module registration, licensing, testing and SSR. The chart types and options themselves are covered in the AG Charts file.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is AG Charts Angular?](#1-what-is-ag-charts-angular)
- [2: How do the packages relate: ag-charts-angular, ag-charts-community and ag-charts-enterprise?](#2-how-do-the-packages-relate-ag-charts-angular-ag-charts-community-and-ag-charts-enterprise)
- [3: How do you install AG Charts in an Angular project?](#3-how-do-you-install-ag-charts-in-an-angular-project)
- [4: Which Angular versions does ag-charts-angular 15 support?](#4-which-angular-versions-does-ag-charts-angular-15-support)
- [5: How do you render a basic chart with the ag-charts component?](#5-how-do-you-render-a-basic-chart-with-the-ag-charts-component)
- [6: What does the options input accept, and what is its default?](#6-what-does-the-options-input-accept-and-what-is-its-default)
- [7: Why does the chart need a sized container?](#7-why-does-the-chart-need-a-sized-container)
- [8: How do you import the chart component in a standalone component?](#8-how-do-you-import-the-chart-component-in-a-standalone-component)
- [9: What is AgChartsModule, and when would you use it instead of the standalone component?](#9-what-is-agchartsmodule-and-when-would-you-use-it-instead-of-the-standalone-component)
- [10: What does the modules input on ag-charts do?](#10-what-does-the-modules-input-on-ag-charts-do)
- [11: What does the chartReady output emit, and when?](#11-what-does-the-chartready-output-emit-and-when)
- [12: Which series types are in the Community package?](#12-which-series-types-are-in-the-community-package)
- [13: How do you define a bar series?](#13-how-do-you-define-a-bar-series)
- [14: How do you set a title and a subtitle?](#14-how-do-you-set-a-title-and-a-subtitle)
- [15: How do you position or hide the legend?](#15-how-do-you-position-or-hide-the-legend)
- [16: What does the wrapper do with the container property?](#16-what-does-the-wrapper-do-with-the-container-property)
- [17: Which other components does the package export?](#17-which-other-components-does-the-package-export)
- [18: What does the wrapper do in ngAfterViewInit?](#18-what-does-the-wrapper-do-in-ngafterviewinit)
- [19: What happens when the options input changes?](#19-what-happens-when-the-options-input-changes)
- [20: How do you clean up a chart when the component is destroyed?](#20-how-do-you-clean-up-a-chart-when-the-component-is-destroyed)
- [21: How do you type chart options with TypeScript?](#21-how-do-you-type-chart-options-with-typescript)
- [22: What is the purpose of the data array in the options?](#22-what-is-the-purpose-of-the-data-array-in-the-options)
- [23: How do you store chart options in a signal?](#23-how-do-you-store-chart-options-in-a-signal)
- [24: What is the difference between a category axis and a number axis?](#24-what-is-the-difference-between-a-category-axis-and-a-number-axis)
- [25: How do you check the AG Charts version at runtime?](#25-how-do-you-check-the-ag-charts-version-at-runtime)
- [26: What does the wrapper call when the options input changes?](#26-what-does-the-wrapper-call-when-the-options-input-changes)
- [27: Why does mutating the options object not update the chart?](#27-why-does-mutating-the-options-object-not-update-the-chart)
- [28: How do you set the colors of a series?](#28-how-do-you-set-the-colors-of-a-series)
- [29: How do you choose a built-in theme?](#29-how-do-you-choose-a-built-in-theme)
- [30: How do you format axis labels?](#30-how-do-you-format-axis-labels)
- [31: How do you customize a tooltip?](#31-how-do-you-customize-a-tooltip)
- [32: How do you turn a bar chart into a horizontal bar chart?](#32-how-do-you-turn-a-bar-chart-into-a-horizontal-bar-chart)
- [33: How do you create a pie chart?](#33-how-do-you-create-a-pie-chart)
- [34: How do you create a donut chart?](#34-how-do-you-create-a-donut-chart)
- [35: How do you create a histogram?](#35-how-do-you-create-a-histogram)
- [36: How do you listen to chart events from the options?](#36-how-do-you-listen-to-chart-events-from-the-options)
- [37: What is the difference between the click and seriesNodeClick listeners?](#37-what-is-the-difference-between-the-click-and-seriesnodeclick-listeners)
- [38: How do you use the instance from chartReady?](#38-how-do-you-use-the-instance-from-chartready)
- [39: How do you export a chart as a PNG image?](#39-how-do-you-export-a-chart-as-a-png-image)
- [40: How do you download a chart from the browser?](#40-how-do-you-download-a-chart-from-the-browser)
- [41: How do you turn off chart animations?](#41-how-do-you-turn-off-chart-animations)
- [42: How do you add markers to a line series?](#42-how-do-you-add-markers-to-a-line-series)
- [43: How do you draw two line series in one chart?](#43-how-do-you-draw-two-line-series-in-one-chart)
- [44: What happens to a chart inside an @if block?](#44-what-happens-to-a-chart-inside-an-if-block)
- [45: How do you switch the chart type from a select element?](#45-how-do-you-switch-the-chart-type-from-a-select-element)
- [46: Why does the chart element need display block?](#46-why-does-the-chart-element-need-display-block)
- [47: What is AgCharts.create, and when do you use it?](#47-what-is-agchartscreate-and-when-do-you-use-it)
- [48: How do you build a gauge with ag-gauge?](#48-how-do-you-build-a-gauge-with-ag-gauge)
- [49: How do you set the minimum and maximum of a number axis?](#49-how-do-you-set-the-minimum-and-maximum-of-a-number-axis)
- [50: How do you format numbers as percentages on an axis?](#50-how-do-you-format-numbers-as-percentages-on-an-axis)

### Moderate Questions (51-100)

- [51: How do you update chart data immutably with signals?](#51-how-do-you-update-chart-data-immutably-with-signals)
- [52: How do you derive chart options from a data signal?](#52-how-do-you-derive-chart-options-from-a-data-signal)
- [53: How do you bind a chart to data from HttpClient?](#53-how-do-you-bind-a-chart-to-data-from-httpclient)
- [54: How do you show loading and error states around a chart?](#54-how-do-you-show-loading-and-error-states-around-a-chart)
- [55: How do you filter the data shown in a chart?](#55-how-do-you-filter-the-data-shown-in-a-chart)
- [56: How do you keep legend visibility choices in state?](#56-how-do-you-keep-legend-visibility-choices-in-state)
- [57: How do you emit an Angular output when a chart element is clicked?](#57-how-do-you-emit-an-angular-output-when-a-chart-element-is-clicked)
- [58: How do you run chart listeners in a zoneless app?](#58-how-do-you-run-chart-listeners-in-a-zoneless-app)
- [59: How do you make a chart resize with its container?](#59-how-do-you-make-a-chart-resize-with-its-container)
- [60: Why does a chart look blank when it sits in a hidden tab?](#60-why-does-a-chart-look-blank-when-it-sits-in-a-hidden-tab)
- [61: How do you switch the chart theme between light and dark mode?](#61-how-do-you-switch-the-chart-theme-between-light-and-dark-mode)
- [62: How do you add custom context menu items?](#62-how-do-you-add-custom-context-menu-items)
- [63: How do you build a stacked bar chart?](#63-how-do-you-build-a-stacked-bar-chart)
- [64: How do you combine bar and line series in one chart?](#64-how-do-you-combine-bar-and-line-series-in-one-chart)
- [65: How do you plot dates on a time axis?](#65-how-do-you-plot-dates-on-a-time-axis)
- [66: How do you avoid unnecessary chart updates?](#66-how-do-you-avoid-unnecessary-chart-updates)
- [67: How do you test a component that hosts ag-charts with TestBed?](#67-how-do-you-test-a-component-that-hosts-ag-charts-with-testbed)
- [68: How do you test the options builder without rendering a chart?](#68-how-do-you-test-the-options-builder-without-rendering-a-chart)
- [69: How do you test chart rendering in a real browser?](#69-how-do-you-test-chart-rendering-in-a-real-browser)
- [70: How do you lazy load the chart with @defer?](#70-how-do-you-lazy-load-the-chart-with-defer)
- [71: How do you handle AG Charts with server-side rendering?](#71-how-do-you-handle-ag-charts-with-server-side-rendering)
- [72: How do you register only the modules you need?](#72-how-do-you-register-only-the-modules-you-need)
- [73: How do you describe a chart for screen readers?](#73-how-do-you-describe-a-chart-for-screen-readers)
- [74: How do you keep a chart fast with large datasets?](#74-how-do-you-keep-a-chart-fast-with-large-datasets)
- [75: How do you size a chart inside a CSS grid or flex layout?](#75-how-do-you-size-a-chart-inside-a-css-grid-or-flex-layout)
- [76: Why does ngOnChanges run when an unrelated input changes?](#76-why-does-ngonchanges-run-when-an-unrelated-input-changes)
- [77: When should you register AG Charts modules, and where?](#77-when-should-you-register-ag-charts-modules-and-where)
- [78: How do you register Enterprise modules?](#78-how-do-you-register-enterprise-modules)
- [79: What does ModuleRegistry.registerModules do?](#79-what-does-moduleregistryregistermodules-do)
- [80: How do you set the Enterprise license key?](#80-how-do-you-set-the-enterprise-license-key)
- [81: Where in an Angular app should the license key be set?](#81-where-in-an-angular-app-should-the-license-key-be-set)
- [82: How do you keep the license key out of source control?](#82-how-do-you-keep-the-license-key-out-of-source-control)
- [83: What is the difference between the Community and Enterprise licenses?](#83-what-is-the-difference-between-the-community-and-enterprise-licenses)
- [84: Can you use the Community and Enterprise packages in the same app?](#84-can-you-use-the-community-and-enterprise-packages-in-the-same-app)
- [85: How do you add zoom and a navigator to a chart?](#85-how-do-you-add-zoom-and-a-navigator-to-a-chart)
- [86: How do you link several charts so they share a hover or zoom?](#86-how-do-you-link-several-charts-so-they-share-a-hover-or-zoom)
- [87: Can ag-charts-angular and AG Grid share data on one page?](#87-can-ag-charts-angular-and-ag-grid-share-data-on-one-page)
- [88: How do you show a chart for the rows selected in an AG Grid?](#88-how-do-you-show-a-chart-for-the-rows-selected-in-an-ag-grid)
- [89: How do you build an OHLC or candlestick chart?](#89-how-do-you-build-an-ohlc-or-candlestick-chart)
- [90: How do you use the quadrant and volume profile components?](#90-how-do-you-use-the-quadrant-and-volume-profile-components)
- [91: How do you use a chart inside an Angular Material dialog?](#91-how-do-you-use-a-chart-inside-an-angular-material-dialog)
- [92: How do you set the locale for built-in chart labels?](#92-how-do-you-set-the-locale-for-built-in-chart-labels)
- [93: How do you format numbers and dates with the Angular locale?](#93-how-do-you-format-numbers-and-dates-with-the-angular-locale)
- [94: How do you get a reference to the chart host element?](#94-how-do-you-get-a-reference-to-the-chart-host-element)
- [95: How do you handle a chart that fails validation?](#95-how-do-you-handle-a-chart-that-fails-validation)
- [96: What is the risk of HTML in chart labels and tooltips?](#96-what-is-the-risk-of-html-in-chart-labels-and-tooltips)
- [97: How do you convert API dates before you build the chart?](#97-how-do-you-convert-api-dates-before-you-build-the-chart)
- [98: How do you migrate a Chart.js dataset to AG Charts?](#98-how-do-you-migrate-a-chartjs-dataset-to-ag-charts)
- [99: How do you migrate an ngx-charts or ng2-charts component?](#99-how-do-you-migrate-an-ngx-charts-or-ng2-charts-component)
- [100: How do you use the modules input for a chart that needs its own module?](#100-how-do-you-use-the-modules-input-for-a-chart-that-needs-its-own-module)

### Advanced Questions (101-150)

- [101: How does the wrapper make listeners run inside the Angular zone?](#101-how-does-the-wrapper-make-listeners-run-inside-the-angular-zone)
- [102: Why does the wrapper return a patched copy of the options?](#102-why-does-the-wrapper-return-a-patched-copy-of-the-options)
- [103: How does the wrapper handle context menu items?](#103-how-does-the-wrapper-handle-context-menu-items)
- [104: Why does the wrapper validate the options before it patches them?](#104-why-does-the-wrapper-validate-the-options-before-it-patches-them)
- [105: What does runOutsideAngular cost you, and when is it a problem?](#105-what-does-runoutsideangular-cost-you-and-when-is-it-a-problem)
- [106: What is the order of events from creation to chartReady?](#106-what-is-the-order-of-events-from-creation-to-chartready)
- [107: What does the _initialised flag protect against?](#107-what-does-the-_initialised-flag-protect-against)
- [108: Can ngOnDestroy run when no chart was created?](#108-can-ngondestroy-run-when-no-chart-was-created)
- [109: How do you recreate a chart when its structure changes?](#109-how-do-you-recreate-a-chart-when-its-structure-changes)
- [110: How does AG Charts decide what to animate on update?](#110-how-does-ag-charts-decide-what-to-animate-on-update)
- [111: Why are modules read only when the chart is created?](#111-why-are-modules-read-only-when-the-chart-is-created)
- [112: How do global and per-chart module registrations interact?](#112-how-do-global-and-per-chart-module-registrations-interact)
- [113: How do you create charts in a service without leaking memory?](#113-how-do-you-create-charts-in-a-service-without-leaking-memory)
- [114: Why is chartReady emitted from a promise, and what happens if the component is gone?](#114-why-is-chartready-emitted-from-a-promise-and-what-happens-if-the-component-is-gone)
- [115: How do you route chart validation issues into Angular's ErrorHandler?](#115-how-do-you-route-chart-validation-issues-into-angulars-errorhandler)
- [116: How do you avoid change detection storms from frequent chart events?](#116-how-do-you-avoid-change-detection-storms-from-frequent-chart-events)
- [117: Can you style the chart's internal parts with CSS?](#117-can-you-style-the-charts-internal-parts-with-css)
- [118: What does ViewEncapsulation.None on the wrapper mean for your app?](#118-what-does-viewencapsulationnone-on-the-wrapper-mean-for-your-app)
- [119: When should you choose ag-charts-angular over other Angular chart wrappers?](#119-when-should-you-choose-ag-charts-angular-over-other-angular-chart-wrappers)
- [120: What licensing risk should you check before you use the Enterprise package?](#120-what-licensing-risk-should-you-check-before-you-use-the-enterprise-package)
- [121: How do you measure first render and update time?](#121-how-do-you-measure-first-render-and-update-time)
- [122: How do you handle datasets with hundreds of thousands of points?](#122-how-do-you-handle-datasets-with-hundreds-of-thousands-of-points)
- [123: How do you run AG Charts in a page that renders on the server?](#123-how-do-you-run-ag-charts-in-a-page-that-renders-on-the-server)
- [124: How do you avoid hydration mismatches with a chart?](#124-how-do-you-avoid-hydration-mismatches-with-a-chart)
- [125: How do you upgrade the wrapper and the core package together?](#125-how-do-you-upgrade-the-wrapper-and-the-core-package-together)
- [126: How do you connect a chart to a store such as NgRx Signals?](#126-how-do-you-connect-a-chart-to-a-store-such-as-ngrx-signals)
- [127: How do you design a reusable chart component around ag-charts?](#127-how-do-you-design-a-reusable-chart-component-around-ag-charts)
- [128: How do you implement drill-down from a bar to detail rows?](#128-how-do-you-implement-drill-down-from-a-bar-to-detail-rows)
- [129: How do you avoid race conditions when the chart's data request is replaced?](#129-how-do-you-avoid-race-conditions-when-the-charts-data-request-is-replaced)
- [130: How do you unit test the listeners you pass to the chart?](#130-how-do-you-unit-test-the-listeners-you-pass-to-the-chart)
- [131: How do you attach a chart to any element with a directive?](#131-how-do-you-attach-a-chart-to-any-element-with-a-directive)
- [132: How do you handle the context menu when getItems returns nothing?](#132-how-do-you-handle-the-context-menu-when-getitems-returns-nothing)
- [133: Why do the internal helpers in the wrapper use double underscores?](#133-why-do-the-internal-helpers-in-the-wrapper-use-double-underscores)
- [134: How do you match chart colors to the app's design tokens?](#134-how-do-you-match-chart-colors-to-the-apps-design-tokens)
- [135: How do you make a chart keyboard accessible?](#135-how-do-you-make-a-chart-keyboard-accessible)
- [136: How do you avoid creating two charts in the same container?](#136-how-do-you-avoid-creating-two-charts-in-the-same-container)
- [137: How do you print a dashboard that contains charts?](#137-how-do-you-print-a-dashboard-that-contains-charts)
- [138: How do you watch memory use in a long-lived dashboard?](#138-how-do-you-watch-memory-use-in-a-long-lived-dashboard)
- [139: How do you diagnose a dashboard with twenty charts that loads slowly?](#139-how-do-you-diagnose-a-dashboard-with-twenty-charts-that-loads-slowly)
- [140: Why does a chart flicker when its options change?](#140-why-does-a-chart-flicker-when-its-options-change)
- [141: Why does a chart appear blank after route navigation?](#141-why-does-a-chart-appear-blank-after-route-navigation)
- [142: Why does a dashboard work in development but fail in an SSR build?](#142-why-does-a-dashboard-work-in-development-but-fail-in-an-ssr-build)
- [143: What should a code review look for in a PR that adds an AG Charts dashboard?](#143-what-should-a-code-review-look-for-in-a-pr-that-adds-an-ag-charts-dashboard)
- [144: How do you choose between a chart component and AgCharts.create in a large app?](#144-how-do-you-choose-between-a-chart-component-and-agchartscreate-in-a-large-app)
- [145: What are the trade-offs of keeping chart options in a shared service?](#145-what-are-the-trade-offs-of-keeping-chart-options-in-a-shared-service)
- [146: How would you structure a multi-page app with many charts?](#146-how-would-you-structure-a-multi-page-app-with-many-charts)
- [147: How would you add a chart to a page that already uses AG Grid?](#147-how-would-you-add-a-chart-to-a-page-that-already-uses-ag-grid)
- [148: How would you migrate a large app from Highcharts to ag-charts-angular?](#148-how-would-you-migrate-a-large-app-from-highcharts-to-ag-charts-angular)
- [149: How would you test a chart's accessibility and export path in CI?](#149-how-would-you-test-a-charts-accessibility-and-export-path-in-ci)
- [150: What would you do first if a chart library upgrade changed the rendering of every chart?](#150-what-would-you-do-first-if-a-chart-library-upgrade-changed-the-rendering-of-every-chart)

---

# Easy Questions (1-50)

## 1: What is AG Charts Angular?

`ag-charts-angular` is the Angular wrapper for AG Charts. It provides Angular components (`<ag-charts>` and four others) that create, update and destroy an AG Charts instance for you. The wrapper handles the lifecycle and the zone boundary. Chart definitions still use the AG Charts options object from `ag-charts-community` or `ag-charts-enterprise`.

## 2: How do the packages relate: ag-charts-angular, ag-charts-community and ag-charts-enterprise?

`ag-charts-angular` contains only the Angular components. It depends on `ag-charts-community` (MIT licensed, core series types). `ag-charts-enterprise` is a separate commercial package that adds series such as Sankey, Maps, Waterfall and Radar, plus features such as navigators, zoom and context menus. You install the wrapper and the core package, and add the enterprise package only when you need its features.

```bash
npm install ag-charts-angular ag-charts-community
# only when you need Enterprise series or features
npm install ag-charts-enterprise
```

## 3: How do you install AG Charts in an Angular project?

Install the wrapper with `npm`. The wrapper pulls in `ag-charts-community` as a dependency, so you usually add only the wrapper and then import the static API from the community package when you register modules. Use the same major version for all AG Charts packages, because the wrapper pins its community dependency exactly.

```bash
npm install ag-charts-angular
```

## 4: Which Angular versions does ag-charts-angular 15 support?

The 15.0.0 release lists `@angular/core` and `@angular/common` as peer dependencies with the range `>= 21.0.0`. This means it works with Angular 21 and later, including Angular 22. It is built with standalone components, so you do not need an NgModule to use it. Check the peer range in `package.json` before you upgrade Angular, because a major Angular release can move the minimum.

## 5: How do you render a basic chart with the ag-charts component?

Import the `AgCharts` component into a standalone component, bind an options object to the `options` input, and give the element a height. The chart fills its container, so without a height it renders with no visible area.

```ts
import { Component, ChangeDetectionStrategy } from "@angular/core";
import { AgCharts } from "ag-charts-angular";
import type { AgChartOptions } from "ag-charts-community";

@Component({
  selector: "app-sales-chart",
  imports: [AgCharts],
  template: `<ag-charts
    [options]="options"
    style="display: block; height: 400px"
  ></ag-charts>`,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class SalesChartComponent {
  readonly options: AgChartOptions = {
    data: [
      { month: "Jan", sales: 120 },
      { month: "Feb", sales: 150 },
      { month: "Mar", sales: 90 },
    ],
    series: [{ type: "bar", xKey: "month", yKey: "sales" }],
  };
}
```

## 6: What does the options input accept, and what is its default?

The `options` input takes an `AgChartOptions` object for `<ag-charts>`. The component starts with an empty object (`{}`) when nothing is bound, so the chart has no data or series and shows nothing useful. Other components have different option types: `<ag-financial-charts>` takes `AgFinancialChartOptions`, `<ag-gauge>` takes `AgGaugeOptions` and defaults to a radial gauge with value 0, and the quadrant and volume profile components take their own types.

## 7: Why does the chart need a sized container?

AG Charts draws into a canvas that fills its container element. If the host element has no height, the container is zero pixels tall and nothing is drawn. Give the host element an explicit size, either with an inline `style`, a CSS class, or a parent layout that sets the height. A percentage height only works when every ancestor also has a definite height.

## 8: How do you import the chart component in a standalone component?

Add the component class to the `imports` array of the `@Component` decorator. The wrapper's components are standalone, so no NgModule is needed. Import the component only in the components that display a chart, so the chart code is kept in the lazy chunk that uses it.

```ts
import { Component } from "@angular/core";
import { AgCharts } from "ag-charts-angular";

@Component({
  selector: "app-revenue",
  imports: [AgCharts],
  template: `<ag-charts
    [options]="options"
    style="display: block; height: 320px"
  ></ag-charts>`,
})
export class RevenueComponent {
  options = { data: [], series: [] };
}
```

## 9: What is AgChartsModule, and when would you use it instead of the standalone component?

`AgChartsModule` is an NgModule that declares and exports all five chart components: `AgCharts`, `AgFinancialCharts`, `AgGauge`, `AgQuadrantChart` and `AgVolumeProfileChart`. Use it in an application that still uses NgModules, or when one module must share the components with many declarations. New code should import the standalone components directly, because that keeps each component's dependencies explicit.

```ts
import { NgModule } from "@angular/core";
import { AgChartsModule } from "ag-charts-angular";

@NgModule({
  imports: [AgChartsModule],
})
export class DashboardModule {}
```

## 10: What does the modules input on ag-charts do?

The `modules` input accepts an array of AG Charts modules that apply only to that one chart. The wrapper reads it once, when it creates the chart, and passes it as `params.modules` to `AgCharts.create`. Changing `modules` after the chart exists has no effect. Use it for a chart-specific module, and register the modules that every chart needs once, globally, with `ModuleRegistry.registerModules`.

## 11: What does the chartReady output emit, and when?

`chartReady` emits the `AgChartInstance` once the first render has finished. The wrapper gets that moment from `waitForUpdate()` on the underlying chart, so the instance is ready to use when the event fires. Use it to call instance methods such as `getImageDataURL()` or `download()`, because calling them right after `options` is set can run before the first frame. Bind it with `(chartReady)="onReady($event)"`.

## 12: Which series types are in the Community package?

The community package includes the common types: line, bar, area, scatter, bubble, pie, donut and histogram, plus the cartesian and polar chart modules they depend on. Enterprise adds further types such as box plot, heatmap, candlestick, sankey, waterfall, radar area and map series. Check the table of series in the AG Charts documentation before you pick a type, because the set changes between major versions. Register a series type before you use it, or AG Charts reports the missing module.

## 13: How do you define a bar series?

A bar series needs a `type` of `'bar'`, an `xKey` that names the category field in each data row, and a `yKey` that names the numeric field. The axes are usually inferred from the series, so you only add the `axes` option when you need to control them. Each series in the `series` array is a separate object, so one chart can combine series types.

```ts
import type { AgChartOptions } from "ag-charts-community";

type Sale = { region: string; revenue: number };

export const options: AgChartOptions<Sale> = {
  data: [
    { region: "North", revenue: 420 },
    { region: "South", revenue: 310 },
  ],
  series: [{ type: "bar", xKey: "region", yKey: "revenue" }],
};
```

## 14: How do you set a title and a subtitle?

Set `title` and `subtitle` to objects with a `text` property. Both are caption objects, so you can add more properties later, such as `fontSize`, or listeners on the caption. The footnote uses the same shape, set on the `footnote` option.

```ts
const options: AgChartOptions = {
  title: { text: "Quarterly revenue" },
  subtitle: { text: "Values in thousands of euros" },
  footnote: { text: "Source: internal billing" },
  data: [],
  series: [],
};
```

## 15: How do you position or hide the legend?

The legend is controlled by the `legend` option. Set `legend.position` to a side such as `'bottom'` or `'right'`, and set `legend.enabled` to `false` to hide it. Legend item clicks toggle series visibility by default, and you can listen to them through `legend.listeners`.

```ts
const options: AgChartOptions = {
  data: [],
  series: [],
  legend: { position: "bottom", enabled: true },
};
```

## 16: What does the wrapper do with the container property?

The wrapper sets `container` to the host element when your options do not include one. You normally leave `container` out, so the chart draws inside the `<ag-charts>` element you placed in the template. Set `container` only when you create a chart imperatively with `AgCharts.create` and need to attach it to another element.

## 17: Which other components does the package export?

The package exports four components besides `AgCharts`: `AgFinancialCharts` (`ag-financial-charts`) for OHLC and candlestick style financial charts, `AgGauge` (`ag-gauge`) for gauges, `AgQuadrantChart` (`ag-quadrant-chart`) and `AgVolumeProfileChart` (`ag-volume-profile-chart`). The quadrant and volume profile components declare their `options` input as required, so you must bind them. Each component takes a different option type, and the financial chart features are part of the Enterprise offering.

## 18: What does the wrapper do in ngAfterViewInit?

The wrapper creates the chart after the view is initialised. It patches the options, calls `AgCharts.create` (or the matching factory, such as `createGauge`) outside the Angular zone, marks the component as initialised, and then emits `chartReady` after the first update completes. The creation happens after the host element exists in the DOM, so the chart can measure its container.

## 19: What happens when the options input changes?

Angular calls `ngOnChanges` whenever the `options` reference changes. The wrapper then calls `chart.update()` with a patched copy of the new options. It does nothing if the chart has not been created yet, because the first render happens in `ngAfterViewInit`. The update runs outside the Angular zone, and listeners are wrapped again so that event handlers still run inside it.

## 20: How do you clean up a chart when the component is destroyed?

The wrapper implements `ngOnDestroy`. When the component is removed, it calls `destroy()` on the chart instance and clears its reference, so the canvas and event listeners are released. You do not need to call `destroy()` yourself when you use the component. You do need to call it yourself if you create a chart with `AgCharts.create` in a service or outside the component tree.

## 21: How do you type chart options with TypeScript?

Use the `AgChartOptions` type from `ag-charts-community` for `<ag-charts>`, and the matching type for other components. The data type parameter makes `xKey` and `yKey` checked against your row shape in cartesian charts. Typing the options also gives editor completion for every property.

```ts
import type { AgCartesianChartOptions } from "ag-charts-community";

type Point = { day: string; visits: number };

export const visits: AgCartesianChartOptions<Point> = {
  data: [{ day: "Mon", visits: 220 }],
  series: [{ type: "line", xKey: "day", yKey: "visits" }],
  axes: {
    x: { type: "category", position: "bottom" },
    y: { type: "number", position: "left" },
  },
};
```

## 22: What is the purpose of the data array in the options?

The `data` array holds the rows that every series reads. Each series points at fields in those rows with `xKey`, `yKey` and similar properties. Keeping one data array for several series lets them share the same rows. Changing `data` in a new options object is the normal way to update a chart.

## 23: How do you store chart options in a signal?

Store the options object in a `signal` and bind the signal's value in the template. Because the wrapper reacts to the `options` reference, setting a new value through `set` or `update` is enough to refresh the chart. This fits components that use `OnPush` or zoneless change detection, because signal reads mark the view for update.

```ts
import { Component, signal } from "@angular/core";
import { AgCharts } from "ag-charts-angular";
import type { AgChartOptions } from "ag-charts-community";

@Component({
  selector: "app-live-count",
  imports: [AgCharts],
  template: `<ag-charts
    [options]="options()"
    style="display: block; height: 300px"
  ></ag-charts>`,
})
export class LiveCountComponent {
  readonly options = signal<AgChartOptions>({
    data: [{ hour: "09:00", count: 4 }],
    series: [{ type: "line", xKey: "hour", yKey: "count" }],
  });
}
```

## 24: What is the difference between a category axis and a number axis?

A category axis places discrete labels, such as month names or product codes, at evenly spaced positions. A number axis maps continuous numeric values to a linear scale. Bar charts usually use a category x axis, and scatter and line charts often use number axes on both sides. Pick the axis type that matches the field, because a number field on a category axis is shown as labels, not as a scale.

## 25: How do you check the AG Charts version at runtime?

The community package exports a `VERSION` constant. Read it when you need to log the version or to check support for a feature in a support ticket. The wrapper and the core package are released with the same version number, so this value also tells you which core build the wrapper uses.

```ts
import { VERSION } from "ag-charts-community";

console.info("AG Charts version", VERSION);
```

## 26: What does the wrapper call when the options input changes?

The wrapper calls `update()` on the chart instance with a new, patched copy of the options. It does not diff the options itself. The chart compares the new object with what it has drawn and animates the changes. The whole options object goes to `update()`, so any property you leave out of the new object is no longer set.

## 27: Why does mutating the options object not update the chart?

Angular decides whether an input changed by comparing references. If you change `options.data.push(row)` or `options.title!.text = 'New'` on the same object, the reference stays the same, so `ngOnChanges` never runs and the chart is not updated. Create a new object instead, for example `this.options = { ...this.options, title: { text: 'New' } }`. The same rule applies to nested objects such as `series` and `data` when you change them in place.

## 28: How do you set the colors of a series?

Series have their own visual properties. A bar series takes a `fill` color, and a line series takes a `stroke` color. Set them on the series object when you want a fixed color for that series. To color every series from one place, set the theme palette instead.

```ts
const options: AgChartOptions = {
  data: [{ month: "Jan", sales: 120, returns: 8 }],
  series: [
    { type: "bar", xKey: "month", yKey: "sales", fill: "#2563eb" },
    { type: "bar", xKey: "month", yKey: "returns", fill: "#dc2626" },
  ],
};
```

## 29: How do you choose a built-in theme?

Set the `theme` option to the name of a built-in theme, such as `'ag-default'` or `'ag-default-dark'`. For more control, pass a theme object with a `baseTheme` and a `palette`, where `palette.fills` and `palette.strokes` list the colors used for the series in order. A theme applies to the whole chart, so you can build the theme once and reuse it for each chart.

```ts
const options: AgChartOptions = {
  data: [],
  series: [],
  theme: {
    baseTheme: "ag-default",
    palette: {
      fills: ["#0f766e", "#b45309", "#6d28d9"],
      strokes: ["#0f766e", "#b45309", "#6d28d9"],
    },
  },
};
```

## 30: How do you format axis labels?

Each axis takes a `label` object, and its `formatter` receives the raw value and returns the text. Use `Intl.NumberFormat` or `Intl.DateTimeFormat` for locale-aware output, so the formatter respects the user's locale. Keep formatters pure, because the chart may call them many times during one render.

```ts
const currency = new Intl.NumberFormat("en-US", {
  style: "currency",
  currency: "USD",
});

const options: AgCartesianChartOptions<{ m: string; v: number }> = {
  data: [{ m: "a", v: 1200 }],
  series: [{ type: "bar", xKey: "m", yKey: "v" }],
  axes: {
    x: { type: "category", position: "bottom" },
    y: {
      type: "number",
      position: "left",
      label: { formatter: (p) => currency.format(p.value) },
    },
  },
};
```

## 31: How do you customize a tooltip?

Give a series a `tooltip` object with a `renderer` function. The renderer receives the datum and returns an object with the `title` and `content` strings that the tooltip shows. Return plain text built from the datum. Do not return markup built from user input, because the tooltip content is not a place for trusted HTML.

```ts
type Sale = { region: string; revenue: number };

const series = {
  type: "bar" as const,
  xKey: "region",
  yKey: "revenue",
  tooltip: {
    renderer: (params: { datum: Sale }) => ({
      title: params.datum.region,
      content: `Revenue: ${params.datum.revenue}`,
    }),
  },
};
```

## 32: How do you turn a bar chart into a horizontal bar chart?

Set `direction: 'horizontal'` on the bar series, and swap the axis roles. The category axis then sits on the left, so the `x` axis uses `position: 'left'` and the value axis uses `position: 'bottom'`. Keep `xKey` pointing at the category field and `yKey` at the value field, so the data does not change.

```ts
const options: AgCartesianChartOptions<{ region: string; revenue: number }> = {
  data: [{ region: "North", revenue: 420 }],
  series: [
    { type: "bar", direction: "horizontal", xKey: "region", yKey: "revenue" },
  ],
  axes: {
    x: { type: "category", position: "left" },
    y: { type: "number", position: "bottom" },
  },
};
```

## 33: How do you create a pie chart?

Use a series with `type: 'pie'`, an `angleKey` that holds the numeric value, and a `calloutLabelKey` that holds the label text. Pie charts have no axes, so you do not set the `axes` option. Each row becomes one slice.

```ts
const options: AgChartOptions = {
  data: [
    { browser: "Chrome", share: 65 },
    { browser: "Safari", share: 19 },
    { browser: "Firefox", share: 4 },
  ],
  series: [{ type: "pie", angleKey: "share", calloutLabelKey: "browser" }],
};
```

## 34: How do you create a donut chart?

A donut is a pie with a hole, so use `type: 'donut'` and set `innerRadiusRatio` to a value between 0 and 1. The rest of the setup matches the pie series: an `angleKey` and a `calloutLabelKey`. A ratio of 0.6 leaves a hole that takes up 60 percent of the radius.

```ts
const options: AgChartOptions = {
  data: [
    { plan: "Free", users: 700 },
    { plan: "Pro", users: 240 },
  ],
  series: [
    {
      type: "donut",
      angleKey: "users",
      calloutLabelKey: "plan",
      innerRadiusRatio: 0.6,
    },
  ],
};
```

## 35: How do you create a histogram?

A histogram series groups numeric values into bins. Use `type: 'histogram'` and set `xKey` to the numeric field, and AG Charts counts the rows per bin. You pass raw rows, not pre-computed bins. Use it for the distribution of one measure, such as response times.

```ts
const options: AgChartOptions = {
  data: [{ ms: 120 }, { ms: 340 }, { ms: 95 }, { ms: 210 }],
  series: [{ type: "histogram", xKey: "ms" }],
};
```

## 36: How do you listen to chart events from the options?

Add a `listeners` object to the top-level options. Each key is an event name, and each value is a callback that receives the event. The wrapper re-enters the Angular zone for your callbacks, so changes you make in them are picked up by change detection in zone-based apps. A typical event is `seriesNodeClick`, which fires when a user clicks a bar, slice or point.

```ts
const options: AgChartOptions = {
  data: [{ region: "North", revenue: 420 }],
  series: [{ type: "bar", xKey: "region", yKey: "revenue" }],
  listeners: {
    seriesNodeClick: (event) => {
      console.info("clicked", event);
    },
  },
};
```

## 37: What is the difference between the click and seriesNodeClick listeners?

The `click` listener fires for any click on the chart canvas, including empty space. The `seriesNodeClick` listener fires only when the user clicks a rendered series element, such as a bar, a slice or a point, and its event includes the datum for that element. For drill-down or selection, use `seriesNodeClick`, because the event tells you which row was clicked. Use `click` for general analytics.

## 38: How do you use the instance from chartReady?

Bind `(chartReady)` to a method that stores the `AgChartInstance`. The instance has public methods such as `update`, `destroy`, `getOptions`, `getImageDataURL` and `download`, and the wrapper calls `destroy()` for you on teardown. Do not call `destroy()` on the instance yourself when the component owns the chart, because the wrapper would then call it again.

```ts
import { Component } from "@angular/core";
import { AgCharts } from "ag-charts-angular";
import type { AgChartInstance, AgChartOptions } from "ag-charts-community";

@Component({
  selector: "app-report-chart",
  imports: [AgCharts],
  template: `<ag-charts
    [options]="options"
    (chartReady)="onReady($event)"
    style="display: block; height: 300px"
  ></ag-charts>`,
})
export class ReportChartComponent {
  options: AgChartOptions = { data: [], series: [] };
  instance?: AgChartInstance;

  onReady(instance: AgChartInstance): void {
    this.instance = instance;
  }
}
```

## 39: How do you export a chart as a PNG image?

Call `getImageDataURL()` on the instance from `chartReady`. It returns a promise for a data URL of the rendered chart, which you can place in an `<img>` element or send to a server. Wait for `chartReady` before you call it, so the chart has finished drawing.

```ts
async function previewPng(instance: AgChartInstance): Promise<string> {
  return instance.getImageDataURL();
}
```

## 40: How do you download a chart from the browser?

Call `download()` on the chart instance. It starts a file download in the browser, and you can pass the file name and format as options. Use it for a user-triggered export button, and call it only after `chartReady` has fired.

```ts
async function exportChart(instance: AgChartInstance): Promise<void> {
  await instance.download({ fileName: "quarterly-revenue", fileFormat: "png" });
}
```

## 41: How do you turn off chart animations?

Set `animation: { enabled: false }` on the options. Animations are useful for the first render and for user-triggered changes, but a live dashboard that updates every second can look better without them. Switch them off for charts that refresh often, and keep them on for one-time renders.

```ts
const options: AgChartOptions = {
  data: [],
  series: [],
  animation: { enabled: false },
};
```

## 42: How do you add markers to a line series?

Set `marker` on the line series. Use `marker: { enabled: true, size: 6 }` to show a dot at each data point, and set `enabled` to `false` to hide them. Markers help when the data is sparse, because a line with few points can look like a continuous trend.

```ts
const options: AgChartOptions = {
  data: [
    { week: "W1", users: 120 },
    { week: "W2", users: 180 },
  ],
  series: [
    {
      type: "line",
      xKey: "week",
      yKey: "users",
      stroke: "#2563eb",
      marker: { enabled: true, size: 6 },
    },
  ],
};
```

## 43: How do you draw two line series in one chart?

Add two objects to the `series` array, each with its own `yKey` and `stroke`. Both series read from the same `data` array, so each row holds both values. Use separate keys for the two measures, and give each series a distinct color so the legend makes sense.

```ts
const options: AgChartOptions = {
  data: [
    { day: "Mon", visits: 320, signups: 12 },
    { day: "Tue", visits: 410, signups: 19 },
  ],
  series: [
    { type: "line", xKey: "day", yKey: "visits", stroke: "#2563eb" },
    { type: "line", xKey: "day", yKey: "signups", stroke: "#16a34a" },
  ],
};
```

## 44: What happens to a chart inside an @if block?

When `@if` evaluates to true, Angular creates the `<ag-charts>` element and the wrapper creates the chart in `ngAfterViewInit`. When the condition turns false, Angular destroys the element and the wrapper calls `destroy()`. Each time the block reappears, a new chart is created from the current options. This is a clean way to reset a chart, but it also repeats the first-render cost.

```ts
@Component({
  selector: "app-toggle-chart",
  imports: [AgCharts],
  template: `
    @if (visible) {
      <ag-charts
        [options]="options"
        style="display: block; height: 260px"
      ></ag-charts>
    }
  `,
})
export class ToggleChartComponent {
  visible = true;
  options: AgChartOptions = { data: [], series: [] };
}
```

## 45: How do you switch the chart type from a select element?

Keep the chart type in a signal and build the options from it with a `computed` signal. The wrapper receives a new options object when the type changes, and the chart updates in place. Make sure the series type and the axes you define are valid for the new type, because a bar series and a pie series need different keys.

```ts
import { Component, computed, signal } from "@angular/core";
import { AgCharts } from "ag-charts-angular";
import type { AgChartOptions } from "ag-charts-community";

const rows = [
  { month: "Jan", sales: 120 },
  { month: "Feb", sales: 150 },
];

@Component({
  selector: "app-type-switch",
  imports: [AgCharts],
  template: `
    <select (change)="type.set($any($event.target).value)">
      <option value="bar">Bar</option>
      <option value="line">Line</option>
    </select>
    <ag-charts
      [options]="options()"
      style="display: block; height: 300px"
    ></ag-charts>
  `,
})
export class TypeSwitchComponent {
  readonly type = signal<"bar" | "line">("bar");
  readonly options = computed<AgChartOptions>(() => ({
    data: rows,
    series: [{ type: this.type(), xKey: "month", yKey: "sales" }],
  }));
}
```

## 46: Why does the chart element need display block?

The `<ag-charts>` element is a custom element, and browsers treat unknown elements as inline by default. An inline element ignores a height set on it, so the chart area collapses. Setting `display: block` on the host makes the height take effect. You can set it in the component's `styles` or in a global stylesheet for the `ag-charts` selector.

```ts
@Component({
  selector: "app-kpi-chart",
  imports: [AgCharts],
  template: `<ag-charts [options]="options"></ag-charts>`,
  styles: [
    `
      ag-charts {
        display: block;
        height: 280px;
      }
    `,
  ],
})
export class KpiChartComponent {
  options: AgChartOptions = { data: [], series: [] };
}
```

## 47: What is AgCharts.create, and when do you use it?

`AgCharts.create(options, params)` creates a chart imperatively, without a component. Use it in a service or in code that runs outside a template, such as a chart built after a modal opens. You must pass a `container` element in the options, and you must destroy the chart yourself. Inside a normal component, prefer the `<ag-charts>` element, because the wrapper handles creation and teardown.

```ts
import { AgCharts } from "ag-charts-community";
import type { AgChartInstance, AgChartOptions } from "ag-charts-community";

export function mountChart(
  host: HTMLElement,
  options: AgChartOptions,
): AgChartInstance {
  return AgCharts.create({ ...options, container: host });
}
```

## 48: How do you build a gauge with ag-gauge?

Use the `ag-gauge` component with an options object of type `AgGaugeOptions`. Set `type` to `'radial-gauge'` and bind `value` to the current reading. Set the scale through the gauge's `scale` option, which takes `min` and `max`, so the needle sits at the correct place.

```ts
import { Component, signal } from "@angular/core";
import { AgGauge } from "ag-charts-angular";
import type { AgGaugeOptions } from "ag-charts-community";

@Component({
  selector: "app-cpu-gauge",
  imports: [AgGauge],
  template: `<ag-gauge
    [options]="options()"
    style="display: block; height: 240px"
  ></ag-gauge>`,
})
export class CpuGaugeComponent {
  readonly options = signal<AgGaugeOptions>({
    type: "radial-gauge",
    value: 42,
    scale: { min: 0, max: 100 },
  });
}
```

## 49: How do you set the minimum and maximum of a number axis?

Set `min` and `max` on the number axis in the `axes` dictionary. Fixing the range makes comparisons across charts stable, and it stops the axis from jumping when a value changes. Leave the values out to let AG Charts choose the range from the data.

```ts
const options: AgCartesianChartOptions<{ m: string; score: number }> = {
  data: [
    { m: "Q1", score: 72 },
    { m: "Q2", score: 88 },
  ],
  series: [{ type: "line", xKey: "m", yKey: "score" }],
  axes: {
    x: { type: "category", position: "bottom" },
    y: { type: "number", position: "left", min: 0, max: 100 },
  },
};
```

## 50: How do you format numbers as percentages on an axis?

Use the axis `label.formatter` and pass each value to an `Intl.NumberFormat` configured for percent. Remember that `Intl` percent style multiplies by 100, so pass ratios such as 0.42 for 42 percent. If your data already holds percentages, use the `unit` style or a plain suffix instead.

```ts
const percent = new Intl.NumberFormat("en-US", {
  style: "percent",
  maximumFractionDigits: 0,
});

const yAxis = {
  type: "number" as const,
  position: "left" as const,
  label: { formatter: (p: { value: number }) => percent.format(p.value) },
};
```

# Moderate Questions (51-100)

## 51: How do you update chart data immutably with signals?

Replace the whole array instead of changing it. Use `data.update((rows) => [...rows, newRow])` for an append, and build a new options object around the new array. The wrapper detects the new options reference and calls `update()`. Mutating the existing array with `push` leaves the reference unchanged, so the chart keeps the old data until something else changes.

```ts
import { Component, signal } from "@angular/core";
import { AgCharts } from "ag-charts-angular";
import type { AgChartOptions } from "ag-charts-community";

type Tick = { time: string; price: number };

@Component({
  selector: "app-price-line",
  imports: [AgCharts],
  template: `<ag-charts
    [options]="options()"
    style="display: block; height: 300px"
  ></ag-charts>`,
})
export class PriceLineComponent {
  private readonly ticks = signal<Tick[]>([]);

  readonly options = signal<AgChartOptions>({
    data: [],
    series: [{ type: "line", xKey: "time", yKey: "price" }],
  });

  push(tick: Tick): void {
    this.ticks.update((rows) => [...rows, tick]);
    this.options.update((opts) => ({ ...opts, data: this.ticks() }));
  }
}
```

## 52: How do you derive chart options from a data signal?

Use `computed` to build the options from the data and any other state, such as the selected metric. The computed signal returns a new object only when one of its inputs changes, so the wrapper sees a new reference only when the chart really needs an update. This keeps the options logic in one place and avoids manual syncing.

```ts
import { Component, computed, signal } from "@angular/core";
import { AgCharts } from "ag-charts-angular";
import type { AgChartOptions } from "ag-charts-community";

type Row = { month: string; revenue: number; orders: number };

@Component({
  selector: "app-metric-chart",
  imports: [AgCharts],
  template: `<ag-charts
    [options]="options()"
    style="display: block; height: 320px"
  ></ag-charts>`,
})
export class MetricChartComponent {
  readonly rows = signal<Row[]>([]);
  readonly metric = signal<"revenue" | "orders">("revenue");

  readonly options = computed<AgChartOptions>(() => ({
    data: this.rows(),
    series: [{ type: "bar", xKey: "month", yKey: this.metric() }],
  }));
}
```

## 53: How do you bind a chart to data from HttpClient?

Convert the observable to a signal with `toSignal`, and derive the options from it with `computed`. Until the request resolves, `toSignal` returns `undefined`, so guard that case and show an empty data array or a loading message. This removes the need for `async` pipes and keeps the chart in the signal graph.

```ts
import { Component, computed, inject } from "@angular/core";
import { toSignal } from "@angular/core/rxjs-interop";
import { HttpClient } from "@angular/common/http";
import { AgCharts } from "ag-charts-angular";
import type { AgChartOptions } from "ag-charts-community";

type Revenue = { month: string; total: number };

@Component({
  selector: "app-revenue-chart",
  imports: [AgCharts],
  template: `<ag-charts
    [options]="options()"
    style="display: block; height: 300px"
  ></ag-charts>`,
})
export class RevenueChartComponent {
  private readonly http = inject(HttpClient);

  private readonly revenue = toSignal(
    this.http.get<Revenue[]>("/api/revenue"),
    { initialValue: [] as Revenue[] },
  );

  readonly options = computed<AgChartOptions>(() => ({
    data: this.revenue(),
    series: [{ type: "bar", xKey: "month", yKey: "total" }],
  }));
}
```

Note: `toSignal` needs an injection context or an explicit `injector` when it is called outside the constructor, and the field initializer above runs inside one.

## 54: How do you show loading and error states around a chart?

Keep a loading flag and an error signal next to the data, and render a message in place of the chart while either is set. Use `@if` blocks so the `<ag-charts>` element is not created until data exists. Creating the chart with no data and then filling it later works too, but an empty first render can flash an empty axis.

```ts
@Component({
  selector: "app-safe-chart",
  imports: [AgCharts],
  template: `
    @if (error()) {
      <p role="alert">Could not load revenue.</p>
    } @else if (loading()) {
      <p>Loading revenue...</p>
    } @else {
      <ag-charts
        [options]="options()"
        style="display: block; height: 300px"
      ></ag-charts>
    }
  `,
})
export class SafeChartComponent {
  readonly loading = signal(true);
  readonly error = signal<string | null>(null);
  readonly options = signal<AgChartOptions>({ data: [], series: [] });
}
```

## 55: How do you filter the data shown in a chart?

Store the filter value in a signal and compute the filtered rows from the data. The options then point at the filtered array. Filtering in the component is fine for a few thousand rows. For larger sets, filter on the server and request only the rows you need.

```ts
readonly region = signal<string>('all');

readonly visibleRows = computed(() => {
  const selected = this.region();
  const rows = this.rows();
  return selected === 'all' ? rows : rows.filter((row) => row.region === selected);
});

readonly options = computed<AgChartOptions>(() => ({
  data: this.visibleRows(),
  series: [{ type: 'bar', xKey: 'month', yKey: 'revenue' }],
}));
```

## 56: How do you keep legend visibility choices in state?

AG Charts tracks legend toggles inside the chart, so a re-created chart forgets them. To keep the choice, listen for `seriesVisibilityChange` on the chart and write the hidden series keys into a signal. Then set `visible: false` on those series when you build the options. This keeps the chart and your app state in step.

```ts
readonly hidden = signal<Set<string>>(new Set());

readonly options = computed<AgChartOptions>(() => ({
  data: this.rows(),
  series: [
    { type: 'line', xKey: 'month', yKey: 'revenue', visible: !this.hidden().has('revenue') },
    { type: 'line', xKey: 'month', yKey: 'orders', visible: !this.hidden().has('orders') },
  ],
  listeners: {
    seriesVisibilityChange: (event) => {
      console.info('series visibility changed', event);
    },
  },
}));
```

Replace the `console.info` line with an update of `hidden`, reading the series key and visibility from the event payload. Check the event type in your version before you rely on its fields.

## 57: How do you emit an Angular output when a chart element is clicked?

Wrap the chart in a component that declares an `output()` and forward the AG Charts event to it inside the options. The parent then binds to your component's output the same way it binds to a native event. This hides the chart library from the parent, so you can change the chart later without touching the consumers.

```ts
import { Component, computed, input, output } from "@angular/core";
import { AgCharts } from "ag-charts-angular";
import type { AgChartOptions } from "ag-charts-community";

type Row = { region: string; revenue: number };

@Component({
  selector: "app-region-chart",
  imports: [AgCharts],
  template: `<ag-charts
    [options]="options()"
    style="display: block; height: 300px"
  ></ag-charts>`,
})
export class RegionChartComponent {
  readonly rows = input.required<Row[]>();
  readonly regionSelected = output<string>();

  readonly options = computed<AgChartOptions>(() => ({
    data: this.rows(),
    series: [{ type: "bar", xKey: "region", yKey: "revenue" }],
    listeners: {
      seriesNodeClick: (event) => {
        const datum = event.datum as Row;
        this.regionSelected.emit(datum.region);
      },
    },
  }));
}
```

## 58: How do you run chart listeners in a zoneless app?

The wrapper runs listeners inside the Angular zone, and a zoneless app has no zone to trigger change detection. Write the state change into a signal inside the listener, and bind the view to that signal. Signal writes schedule a render without zone.js, so the template updates even when the app has no zone. Avoid relying on plain fields that the template reads, because a zoneless app will not re-render for them.

```ts
import { Component, signal } from "@angular/core";
import { AgCharts } from "ag-charts-angular";
import type { AgChartOptions } from "ag-charts-community";

@Component({
  selector: "app-selection",
  imports: [AgCharts],
  template: `<p>Selected: {{ selected() ?? "none" }}</p>
    <ag-charts
      [options]="options"
      style="display: block; height: 300px"
    ></ag-charts>`,
})
export class SelectionComponent {
  readonly selected = signal<string | null>(null);

  readonly options: AgChartOptions = {
    data: [{ region: "North", revenue: 420 }],
    series: [{ type: "bar", xKey: "region", yKey: "revenue" }],
    listeners: {
      seriesNodeClick: (event) => {
        this.selected.set(String(event.datum.region));
      },
    },
  };
}
```

Enable zoneless change detection once in the application config, with `provideZonelessChangeDetection()` in the `providers` array of `bootstrapApplication`. The component above does not change.

## 59: How do you make a chart resize with its container?

AG Charts sizes itself to its container, so the work is in the layout. Make the host a block element with a definite height, and let its width come from the parent. Avoid fixed pixel widths on the component. When the layout changes without a window resize, such as a sidebar that collapses, check that the chart still fits after the change.

```css
ag-charts {
  display: block;
  width: 100%;
  height: clamp(240px, 40vh, 480px);
}
```

## 60: Why does a chart look blank when it sits in a hidden tab?

A chart created while its container is hidden measures a zero-size box, so the first render has no area to draw into. Some tab libraries keep hidden panels in the DOM with `display: none`, which causes the same problem. Use an `@if` around the chart so it is created when the panel opens, or re-render the chart after the panel becomes visible.

```ts
@Component({
  selector: "app-tabs",
  imports: [AgCharts],
  template: `
    <button (click)="tab.set('charts')">Charts</button>
    @if (tab() === "charts") {
      <ag-charts
        [options]="options"
        style="display: block; height: 300px"
      ></ag-charts>
    }
  `,
})
export class TabsComponent {
  readonly tab = signal<"charts" | "table">("charts");
  readonly options: AgChartOptions = { data: [], series: [] };
}
```

## 61: How do you switch the chart theme between light and dark mode?

Read the current mode into a signal, and set the `theme` option from it. Use a `computed` value so the options update when the mode changes. Built-in names such as `'ag-default'` and `'ag-default-dark'` cover the common case, and a theme object handles brand colors.

```ts
import { Component, computed, signal } from "@angular/core";
import { AgCharts } from "ag-charts-angular";
import type { AgChartOptions } from "ag-charts-community";

@Component({
  selector: "app-themed-chart",
  imports: [AgCharts],
  template: `<ag-charts
    [options]="options()"
    style="display: block; height: 300px"
  ></ag-charts>`,
})
export class ThemedChartComponent {
  readonly dark = signal(
    window.matchMedia("(prefers-color-scheme: dark)").matches,
  );

  readonly options = computed<AgChartOptions>(() => ({
    data: [{ month: "Jan", sales: 120 }],
    series: [{ type: "bar", xKey: "month", yKey: "sales" }],
    theme: this.dark() ? "ag-default-dark" : "ag-default",
  }));
}
```

Reading `window` in a component breaks server rendering, so see the SSR question in this file before you use this pattern in an app with SSR.

## 62: How do you add custom context menu items?

Set `contextMenu.items` to an array of items, each with a `label` and an `action` function. The wrapper wraps each action so it runs inside the Angular zone, which means state you change in the action reaches the template. Use `contextMenu.getItems` when the menu depends on the clicked datum.

```ts
const options: AgChartOptions = {
  data: [{ region: "North", revenue: 420 }],
  series: [{ type: "bar", xKey: "region", yKey: "revenue" }],
  contextMenu: {
    items: [
      {
        label: "Open region details",
        action: (params) => {
          console.info("details for", params);
        },
      },
    ],
  },
};
```

## 63: How do you build a stacked bar chart?

Give the series that should stack the same `stackGroup` value, and each stack group becomes one column with its values placed on top of each other. Series without a `stackGroup` are drawn side by side. Use the same category axis for all stacked series, so the columns line up.

```ts
const options: AgChartOptions = {
  data: [
    { quarter: "Q1", online: 120, store: 80 },
    { quarter: "Q2", online: 150, store: 70 },
  ],
  series: [
    {
      type: "bar",
      xKey: "quarter",
      yKey: "online",
      stackGroup: "channel",
      fill: "#2563eb",
    },
    {
      type: "bar",
      xKey: "quarter",
      yKey: "store",
      stackGroup: "channel",
      fill: "#f59e0b",
    },
  ],
};
```

## 64: How do you combine bar and line series in one chart?

Put a bar series and a line series in the same `series` array. Both use the same `xKey` and the same axes, so the line sits on top of the bars at the matching category. This is a common pattern for showing a target line over actual values.

```ts
const options: AgChartOptions = {
  data: [
    { month: "Jan", actual: 120, target: 130 },
    { month: "Feb", actual: 140, target: 135 },
  ],
  series: [
    { type: "bar", xKey: "month", yKey: "actual", fill: "#2563eb" },
    { type: "line", xKey: "month", yKey: "target", stroke: "#dc2626" },
  ],
};
```

## 65: How do you plot dates on a time axis?

Store the x value as a `Date` and set the x axis type to `'time'`. The time axis spaces the points by their real timestamps, so gaps between dates appear on the chart. A category axis would place them at equal distances, which hides irregular intervals.

```ts
type Point = { day: Date; visits: number };

const options: AgCartesianChartOptions<Point> = {
  data: [
    { day: new Date("2026-12-01"), visits: 320 },
    { day: new Date("2026-12-03"), visits: 410 },
  ],
  series: [{ type: "line", xKey: "day", yKey: "visits" }],
  axes: {
    x: { type: "time", position: "bottom" },
    y: { type: "number", position: "left" },
  },
};
```

## 66: How do you avoid unnecessary chart updates?

Only create a new options object when something the chart shows has changed. A `computed` signal does this for you, because it skips recomputation when its inputs are equal. Avoid building a fresh options literal in a template method, because Angular calls it on every check and the wrapper sees a new reference each time.

```ts
// Bad: a new object on every change detection cycle
// <ag-charts [options]="buildOptions()"></ag-charts>

// Good: recomputed only when rows or metric change
readonly options = computed<AgChartOptions>(() => ({
  data: this.rows(),
  series: [{ type: 'bar', xKey: 'month', yKey: this.metric() }],
}));
```

## 67: How do you test a component that hosts ag-charts with TestBed?

Import the component under test in `TestBed` and provide the data through its inputs or signals. Chart drawing needs a real canvas, so jsdom alone is not enough to render the chart. Assert on the component state and the options it passes, and leave the rendering to browser tests.

```ts
import { TestBed } from "@angular/core/testing";
import { SalesChartComponent } from "./sales-chart.component";

describe("SalesChartComponent", () => {
  it("builds a bar series with the sales key", () => {
    TestBed.configureTestingModule({ imports: [SalesChartComponent] });
    const fixture = TestBed.createComponent(SalesChartComponent);
    const series = fixture.componentInstance.options.series;
    expect(series?.[0]).toMatchObject({ type: "bar", yKey: "sales" });
  });
});
```

## 68: How do you test the options builder without rendering a chart?

Move the options logic into a plain function that takes data and returns an options object. Test that function with ordinary unit tests and no DOM. The component then calls the function, and its tests only check the wiring. This keeps most chart tests fast.

```ts
import type { AgChartOptions } from "ag-charts-community";

export function buildRevenueOptions(
  rows: { month: string; revenue: number }[],
): AgChartOptions {
  return {
    data: rows,
    series: [{ type: "bar", xKey: "month", yKey: "revenue" }],
  };
}

// test
import { buildRevenueOptions } from "./revenue-options";

it("uses one bar per row", () => {
  const options = buildRevenueOptions([{ month: "Jan", revenue: 1 }]);
  expect(options.data).toHaveLength(1);
});
```

## 69: How do you test chart rendering in a real browser?

Run rendering tests in a browser runner, such as Playwright or Vitest browser mode, where a canvas exists and the layout is computed. Load the component, wait for `chartReady`, and check the output, such as the exported image or a visible element. Keep these tests few, because they are slower than unit tests.

```ts
import { expect, test } from "@playwright/test";

test("revenue chart renders and exports", async ({ page }) => {
  await page.goto("/reports/revenue");
  const chart = page.locator("ag-charts canvas").first();
  await expect(chart).toBeVisible();
});
```

## 70: How do you lazy load the chart with @defer?

Wrap the `<ag-charts>` element in a `@defer` block. Angular loads the component code, and the chart is created when the block renders. Use `on viewport` to delay the work until the chart scrolls into view, which saves time on pages where the chart is below the fold.

```ts
@Component({
  selector: "app-report-page",
  imports: [AgCharts],
  template: `
    @defer (on viewport) {
      <ag-charts
        [options]="options"
        style="display: block; height: 320px"
      ></ag-charts>
    } @placeholder {
      <div style="height: 320px">Chart loads when visible</div>
    }
  `,
})
export class ReportPageComponent {
  options: AgChartOptions = { data: [], series: [] };
}
```

## 71: How do you handle AG Charts with server-side rendering?

The chart needs the DOM and a canvas, so it cannot run on the server. Check the platform with `isPlatformBrowser` and render the chart only in the browser. Show a placeholder of the same size on the server, so the layout does not shift when the chart appears.

```ts
import { Component, PLATFORM_ID, inject } from "@angular/core";
import { isPlatformBrowser } from "@angular/common";
import { AgCharts } from "ag-charts-angular";
import type { AgChartOptions } from "ag-charts-community";

@Component({
  selector: "app-ssr-chart",
  imports: [AgCharts],
  template: `
    @if (isBrowser) {
      <ag-charts
        [options]="options"
        style="display: block; height: 300px"
      ></ag-charts>
    } @else {
      <div style="height: 300px" aria-hidden="true"></div>
    }
  `,
})
export class SsrChartComponent {
  readonly isBrowser = isPlatformBrowser(inject(PLATFORM_ID));
  readonly options: AgChartOptions = { data: [], series: [] };
}
```

## 72: How do you register only the modules you need?

`AllCommunityModule` registers every community series and axis, which is convenient but adds code you may not use. Import the specific modules, such as `BarSeriesModule`, `LineSeriesModule`, `CategoryAxisModule` and `NumberAxisModule`, and register only those. Measure the bundle before and after, because the savings depend on the chart types you use.

```ts
import {
  ModuleRegistry,
  BarSeriesModule,
  LineSeriesModule,
  CategoryAxisModule,
  NumberAxisModule,
  CartesianChartModule,
} from "ag-charts-community";

ModuleRegistry.registerModules([
  CartesianChartModule,
  CategoryAxisModule,
  NumberAxisModule,
  BarSeriesModule,
  LineSeriesModule,
]);
```

The list above is a starting point. Each series type needs its own module, and a missing module shows up as an error when the chart is created, so test every chart type you ship.

## 73: How do you describe a chart for screen readers?

Set the `description` option to a short sentence that states the main finding, for example "Revenue rose in every quarter of 2026." Screen readers read this text, so keep it factual and brief. Add a text summary or data table next to complex charts, because the canvas alone does not give keyboard or screen reader users the values.

```ts
const options: AgCartesianChartOptions<{ quarter: string; revenue: number }> = {
  description: "Quarterly revenue rose from 1.2 to 1.9 million euros in 2026.",
  data: [
    { quarter: "Q1", revenue: 1200 },
    { quarter: "Q4", revenue: 1900 },
  ],
  series: [{ type: "bar", xKey: "quarter", yKey: "revenue" }],
  axes: {
    x: { type: "category", position: "bottom" },
    y: { type: "number", position: "left" },
  },
};
```

## 74: How do you keep a chart fast with large datasets?

Render only the points you need. Aggregate on the server, or in the component before you build the options, so the chart gets one row per bucket instead of one per event. Replace the data array in a single update instead of many small ones, because each options update triggers a redraw. Measure with the browser performance panel before you add complexity.

```ts
readonly options = computed<AgChartOptions>(() => {
  const buckets = new Map<string, number>();
  for (const event of this.events()) {
    buckets.set(event.hour, (buckets.get(event.hour) ?? 0) + 1);
  }
  return {
    data: [...buckets].map(([hour, count]) => ({ hour, count })),
    series: [{ type: 'line', xKey: 'hour', yKey: 'count' }],
  };
});
```

## 75: How do you size a chart inside a CSS grid or flex layout?

Give the chart's parent a definite height, or let the grid row set it, and make the `<ag-charts>` host fill that space with `height: 100%`. In a flex column, set `min-height: 0` on the flex child, because a flex item will not shrink below its content size by default. Without that rule, the chart can push the layout out of its box.

```css
.dashboard-card {
  display: flex;
  flex-direction: column;
  min-height: 0;
  height: 360px;
}

.dashboard-card ag-charts {
  display: block;
  flex: 1 1 auto;
  min-height: 0;
}
```

## 76: Why does ngOnChanges run when an unrelated input changes?

Angular calls `ngOnChanges` for any input that changed on the wrapper, and the wrapper does not check which one it was. A change to `modules` or to another input therefore runs the same code path, and the wrapper calls `update()` with the current options. The chart still diffs its own state, so the cost is small, but it can cause a redraw you did not expect. Keep the `options` reference stable when only other inputs change.

## 77: When should you register AG Charts modules, and where?

Register modules once, before the first chart is created, because a chart reads the global registry when it is created. In a standalone app, call `ModuleRegistry.registerModules` in `main.ts` before `bootstrapApplication`. Registering at the top of a component or a lazy route file works too, but a global registration in one place is easier to reason about.

```ts
// main.ts
import { bootstrapApplication } from "@angular/platform-browser";
import { ModuleRegistry, AllCommunityModule } from "ag-charts-community";
import { AppComponent } from "./app/app.component";

ModuleRegistry.registerModules([AllCommunityModule]);

bootstrapApplication(AppComponent);
```

## 78: How do you register Enterprise modules?

Enterprise features are separate modules from `ag-charts-enterprise`. You can register the whole set with `AllEnterpriseModule`, or register only the feature modules you use, such as `ZoomModule` for zoom and `NavigatorModule` for the navigator. Use the individual modules when bundle size matters, and the full set when you want every enterprise series available.

```ts
import { ModuleRegistry } from "ag-charts-community";
import {
  AllEnterpriseModule,
  ZoomModule,
  NavigatorModule,
} from "ag-charts-enterprise";

// everything enterprise
ModuleRegistry.registerModules([AllEnterpriseModule]);

// or only what you use
// ModuleRegistry.registerModules([ZoomModule, NavigatorModule]);
```

## 79: What does ModuleRegistry.registerModules do?

`ModuleRegistry.registerModules` adds modules to the global registry, which AG Charts consults when it builds a chart. Each module brings a chart type, an axis type or a feature, and the chart fails to build if a series or axis type is not in the registry. The function accepts an array, so one call can register several modules. Registration is global to the app, so a module registered at startup applies to every chart.

## 80: How do you set the Enterprise license key?

Call `LicenseManager.setLicenseKey` with the key you received from AG Grid or the vendor. Do this before any Enterprise chart is created. The function takes the key as a string and returns nothing, so there is no status to check in the return value.

```ts
import { LicenseManager } from "ag-charts-enterprise";
import { environment } from "./environments/environment";

LicenseManager.setLicenseKey(environment.agChartsLicenseKey);
```

## 81: Where in an Angular app should the license key be set?

Set the key once in `main.ts`, after the imports and before `bootstrapApplication`. Setting it in a component is a mistake, because a chart in another component may be created first. A top-level call makes the order obvious and runs before any chart can exist.

```ts
// main.ts
import { bootstrapApplication } from "@angular/platform-browser";
import { LicenseManager } from "ag-charts-enterprise";
import { environment } from "./environments/environment";
import { AppComponent } from "./app/app.component";

LicenseManager.setLicenseKey(environment.agChartsLicenseKey);

bootstrapApplication(AppComponent);
```

## 82: How do you keep the license key out of source control?

Do not commit the key to the repository. Inject it at build time from the CI secret store, for example through an environment variable that your build tool reads. Also remember that a key used in a browser bundle is visible to anyone who loads the app, so it is not a secret you can hide there. Ask the vendor what the key permits and how it is bound to your deployments.

## 83: What is the difference between the Community and Enterprise licenses?

`ag-charts-community` is MIT licensed and free to use in commercial projects. `ag-charts-enterprise` is commercial, and it needs a license key to run. The enterprise package adds series types and features such as maps, sankey, waterfall, navigators, zoom and context menus. Read the current license terms and pricing before you plan a product around a specific feature, because they change with releases.

## 84: Can you use the Community and Enterprise packages in the same app?

Yes. Enterprise depends on the community package, and both register into the same global registry. Import the chart types from the package that owns them, and make sure the enterprise modules are registered before the charts that use them are created. Keep both packages on the same version to avoid mismatched modules.

## 85: How do you add zoom and a navigator to a chart?

Set `zoom: { enabled: true }` and `navigator: { enabled: true }` in the options, after you register `ZoomModule` and `NavigatorModule` or `AllEnterpriseModule`. The zoom option lets users zoom into a range, and the navigator gives a small overview chart with a draggable window. Use both for time series with many points.

```ts
const options: AgCartesianChartOptions<{ day: Date; visits: number }> = {
  data: [{ day: new Date("2026-01-01"), visits: 320 }],
  series: [{ type: "line", xKey: "day", yKey: "visits" }],
  axes: {
    x: { type: "time", position: "bottom" },
    y: { type: "number", position: "left" },
  },
  zoom: { enabled: true },
  navigator: { enabled: true },
};
```

## 86: How do you link several charts so they share a hover or zoom?

Set the `sync` option on each chart to the same `groupId`. Charts in the same group share the interaction state, such as the hovered x value or the zoomed range, so the dashboard reads as one unit. Use it for dashboards of time series that share the same time range.

```ts
const sharedSync = { enabled: true, groupId: "overview" };

const revenue: AgChartOptions = { data: [], series: [], sync: sharedSync };
const orders: AgChartOptions = { data: [], series: [], sync: sharedSync };
```

## 87: Can ag-charts-angular and AG Grid share data on one page?

Yes. A grid and a chart are separate components with separate state, so connect them through your own data. Keep the rows in a service or a signal, and let both the grid and the chart read from it. A selection in the grid updates a signal, and the chart's `computed` options follow it.

```ts
import { Injectable, computed, signal } from "@angular/core";

@Injectable({ providedIn: "root" })
export class SalesStore {
  readonly rows = signal<{ region: string; revenue: number }[]>([]);
  readonly selectedRegions = signal<string[]>([]);

  readonly chartRows = computed(() => {
    const picked = this.selectedRegions();
    return picked.length === 0
      ? this.rows()
      : this.rows().filter((r) => picked.includes(r.region));
  });
}
```

## 88: How do you show a chart for the rows selected in an AG Grid?

Listen to the grid's selection change event, read the selected rows, and write them to a shared signal. The chart then computes its options from those rows. Use the grid's own API for the selection, and keep the chart free of grid types, so it only sees plain rows.

## 89: How do you build an OHLC or candlestick chart?

Use `ag-financial-charts` with an `AgFinancialChartOptions` object, and supply rows with open, high, low and close fields. The financial component comes with its own series types and axes for price data. Check the financial chart documentation for the field names your series expects, because the financial API differs from the cartesian one.

```ts
import { Component, signal } from "@angular/core";
import { AgFinancialCharts } from "ag-charts-angular";
import type { AgFinancialChartOptions } from "ag-charts-community";

@Component({
  selector: "app-price-chart",
  imports: [AgFinancialCharts],
  template: `<ag-financial-charts
    [options]="options()"
    style="display: block; height: 360px"
  ></ag-financial-charts>`,
})
export class PriceChartComponent {
  readonly options = signal<AgFinancialChartOptions>({
    data: [],
  });
}
```

## 90: How do you use the quadrant and volume profile components?

Both components require an `options` binding, and each has its own option type. Use the quadrant component for plotting items on two axes split into four regions. Use the volume profile component for market data that shows volume at each price level. Each one is a separate tool, so check its own documentation before you configure it.

## 91: How do you use a chart inside an Angular Material dialog?

Create the chart inside the dialog's template, so it is built when the dialog opens. Dialogs are often animated in, which means the container can be small during the first frame. Give the dialog body a fixed size with `min-height`, so the chart has room from the start.

```ts
@Component({
  selector: "app-report-dialog",
  imports: [AgCharts],
  template: `
    <div style="min-width: 640px; min-height: 360px">
      <ag-charts
        [options]="options"
        style="display: block; height: 360px"
      ></ag-charts>
    </div>
  `,
})
export class ReportDialogComponent {
  options: AgChartOptions = { data: [], series: [] };
}
```

## 92: How do you set the locale for built-in chart labels?

The community package exports locale objects such as `AG_CHARTS_LOCALE_EN_US`, and you pass one of them as the `locale` option. The locale changes the built-in text in the chart, such as menu and control labels. Format your own values with `Intl` in the formatters, because the locale object does not format your numbers or dates.

```ts
import { AG_CHARTS_LOCALE_EN_US } from "ag-charts-community";
import type { AgChartOptions } from "ag-charts-community";

const options: AgChartOptions = {
  data: [],
  series: [],
  locale: AG_CHARTS_LOCALE_EN_US,
};
```

## 93: How do you format numbers and dates with the Angular locale?

Read the locale from Angular's `LOCALE_ID` token and pass it to `Intl` in the formatter functions. This keeps the chart labels consistent with the rest of the page, because both use the same locale. Build the formatters once in the component and reuse them in the options.

```ts
import { Component, LOCALE_ID, computed, inject } from "@angular/core";
import type { AgChartOptions } from "ag-charts-community";

@Component({
  selector: "app-localized-chart",
  template: ``,
})
export class LocalizedChartComponent {
  private readonly locale = inject(LOCALE_ID);
  private readonly money = new Intl.NumberFormat(this.locale, {
    style: "currency",
    currency: "EUR",
  });

  buildOptions(rows: { month: string; revenue: number }[]): AgChartOptions {
    return {
      data: rows,
      series: [{ type: "bar", xKey: "month", yKey: "revenue" }],
      axes: {
        x: { type: "category", position: "bottom" },
        y: {
          type: "number",
          position: "left",
          label: { formatter: (p) => this.money.format(p.value) },
        },
      },
    } as AgChartOptions;
  }
}
```

## 94: How do you get a reference to the chart host element?

Use `viewChild` with a template reference variable, or inject `ElementRef` on the host component. The host element is useful for measuring the chart or for attaching your own event listeners. Avoid manipulating the canvas directly, because AG Charts owns that DOM and redraws it.

```ts
import { Component, ElementRef, viewChild } from "@angular/core";
import { AgCharts } from "ag-charts-angular";

@Component({
  selector: "app-measured-chart",
  imports: [AgCharts],
  template: `<ag-charts
    #host
    [options]="options"
    style="display: block; height: 300px"
  ></ag-charts>`,
})
export class MeasuredChartComponent {
  readonly host = viewChild.required<ElementRef<HTMLElement>>("host");
  options = { data: [], series: [] };

  width(): number {
    return this.host().nativeElement.getBoundingClientRect().width;
  }
}
```

## 95: How do you handle a chart that fails validation?

AG Charts validates the options and reports problems through the `validations.issueRaised` callback. The wrapper validates the input first, so a null or malformed `options` value fails with an error that names the `<ag-charts>` tag. Log the issue to your error service in the callback, and show a fallback message if the chart cannot be drawn.

```ts
const options: AgChartOptions = {
  data: [],
  series: [],
  validations: {
    issueRaised: (issue) => {
      console.error("AG Charts validation issue", issue);
    },
  },
};
```

## 96: What is the risk of HTML in chart labels and tooltips?

Chart labels, titles and tooltips are text drawn by AG Charts, but the strings you pass in come from your app and sometimes from users. Build labels with plain text from your data, and never assemble an HTML string from untrusted input. If you show rich content in the page around the chart, sanitize it the same way you would for any user content, and keep the chart text as plain values.

## 97: How do you convert API dates before you build the chart?

JSON responses hold dates as ISO strings. Convert them to `Date` objects in the component or a mapping function before you build the options, because a time axis expects `Date` values. Keep the conversion in one function, so every chart uses the same parsing rules.

```ts
type ApiPoint = { day: string; visits: number };
type ChartPoint = { day: Date; visits: number };

export function toChartPoints(rows: ApiPoint[]): ChartPoint[] {
  return rows.map((row) => ({ day: new Date(row.day), visits: row.visits }));
}
```

## 98: How do you migrate a Chart.js dataset to AG Charts?

Chart.js uses `labels` and `datasets`, with one array of values per dataset. AG Charts uses one array of rows, and each series points at fields in those rows. Turn the labels into a category field, then turn each dataset into a field on each row, and add one series per dataset. The result is wider data, but each row reads clearly.

```ts
// Chart.js shape
const chartJs = {
  labels: ["Jan", "Feb"],
  datasets: [{ label: "Sales", data: [120, 150] }],
};

// AG Charts shape
const options: AgChartOptions = {
  data: [
    { month: "Jan", sales: 120 },
    { month: "Feb", sales: 150 },
  ],
  series: [{ type: "bar", xKey: "month", yKey: "sales", title: "Sales" }],
};
```

## 99: How do you migrate an ngx-charts or ng2-charts component?

Map the data shape first, then the chart type, then the events. ng2-charts wraps Chart.js, so its datasets map to series as in the previous question. ngx-charts uses its own `results` arrays, which map to rows with a name field and a value field. Rewrite the event bindings as `listeners` entries in the options, because the chart emits events through its options, not through Angular outputs.

## 100: How do you use the modules input for a chart that needs its own module?

Pass the chart-specific modules in the `modules` input, for example `[modules]="chartModules"`. The wrapper reads them when it creates the chart and hands them to `AgCharts.create`. Use this for an unusual module that one page needs, and register the common modules globally, so every other chart gets them without extra work.

```ts
import { Component } from "@angular/core";
import { AgCharts } from "ag-charts-angular";
import { HistogramSeriesModule } from "ag-charts-community";
import type { AgChartModule } from "ag-charts-community";

@Component({
  selector: "app-distribution",
  imports: [AgCharts],
  template: `<ag-charts
    [options]="options"
    [modules]="chartModules"
    style="display: block; height: 300px"
  ></ag-charts>`,
})
export class DistributionComponent {
  readonly chartModules: AgChartModule[] = [HistogramSeriesModule];
  options = {
    data: [{ ms: 120 }, { ms: 95 }],
    series: [{ type: "histogram" as const, xKey: "ms" }],
  };
}
```

# Advanced Questions (101-150)

## 101: How does the wrapper make listeners run inside the Angular zone?

The chart runs outside the Angular zone, because AG Charts attaches many DOM listeners and redraws often, and that work should not trigger change detection. The wrapper copies each listener in the options and wraps it so the callback runs through `NgZone.run`. It does this for the top-level `listeners`, the legend and caption listeners, series and axis listeners, cross lines, context menu actions and `validations.issueRaised`. Your callback therefore runs in the zone, but the chart's internal work does not.

## 102: Why does the wrapper return a patched copy of the options?

The consumer's options object belongs to the consumer, and the wrapper must not change it. The wrapper spreads the options into a new object, replaces the callbacks it wraps on that copy, and fills in `container` only on the copy. Your original object keeps its own functions and its own `container` value, so one options object can be reused by several components without one wrapper changing it for the others.

## 103: How does the wrapper handle context menu items?

Context menu actions run from DOM listeners that the chart registers outside the zone. Without a fix, an action that changes a field would not trigger change detection. The wrapper wraps `contextMenu.getItems` and each item's `action` so they re-enter the zone, and it recurses into nested item arrays. Use `getItems` when the items depend on the clicked datum, and the wrapper wraps its results as well.

## 104: Why does the wrapper validate the options before it patches them?

Patching reads properties such as `listeners`, `axes` and `series` from the options object, so a `null` or non-object input would throw a raw `TypeError` in the middle of the patch. The wrapper validates the input first, using the same validation the chart uses, and passes the tag name as the context. The error then points to the `<ag-charts>` element and the `options` input, which is easier to act on.

## 105: What does runOutsideAngular cost you, and when is it a problem?

Running outside the zone means the chart's internal events do not start change detection, which is the performance benefit. The cost is that any state you change in code that runs outside the zone is invisible to zone-based change detection. The wrapper handles this for the callbacks it wraps, but your own code in a `setTimeout` or a native listener that you attach to the host element is still outside the zone. Re-enter the zone with `NgZone.run` there, or use signals.

## 106: What is the order of events from creation to chartReady?

Angular runs the constructor, then the input setters and `ngOnChanges` for the first binding, then `ngAfterViewInit`. The `ngOnChanges` call at that point returns early, because no chart exists yet. In `ngAfterViewInit`, the wrapper creates the chart outside the zone, sets `_initialised`, and waits for `waitForUpdate()`. The `chartReady` output emits in the promise callback, after the first render.

## 107: What does the _initialised flag protect against?

The flag stops `ngOnChanges` from calling `update()` on a chart that does not exist yet. Angular always calls `ngOnChanges` for the first binding before `ngAfterViewInit`, so without the flag the first call would reach a missing instance. The same guard keeps `ngOnDestroy` safe when no chart was ever created.

## 108: Can ngOnDestroy run when no chart was created?

Yes, if the component is destroyed before its view is initialised, the chart was never built. The wrapper checks `_initialised` and the chart reference, so `ngOnDestroy` does nothing in that case. Your code can rely on the wrapper for cleanup and does not need to guard the call.

## 109: How do you recreate a chart when its structure changes?

Most changes can go through `update()`, such as data, colors and axis settings. Some changes, such as switching the whole chart between two very different families, are easier to handle by recreating the chart. Use an `@if` block that you toggle to destroy and create the element, or move the chart into a child component that the parent creates and removes with `@if`. Recreation resets the animation and the chart state, so use it only when `update()` cannot express the change.

## 110: How does AG Charts decide what to animate on update?

The chart compares the new options with the state it has drawn and animates the changes it finds. Changed values look like transitions, while a full redraw looks like a fresh render. Turn animations off with `animation: { enabled: false }` when a dashboard refreshes too often for animations to read well, and keep them for changes the user triggers.

## 111: Why are modules read only when the chart is created?

The wrapper passes `modules` in the `params` argument of `AgCharts.create` and never sends them to `update()`. The chart builds its series and axes from the registry at creation time. Changing the input later does not add a module to a chart that is already drawn, so you must destroy and recreate the chart to use a new module.

## 112: How do global and per-chart module registrations interact?

Global registrations through `ModuleRegistry.registerModules` apply to every chart in the app, and they are read whenever a chart is created. The `modules` input adds modules for one chart on top of the global set. Use the global registry for the modules your whole app uses, and reserve per-chart modules for a rare case that only one page needs.

## 113: How do you create charts in a service without leaking memory?

A service that calls `AgCharts.create` owns the chart, and Angular does not destroy it for you. Keep each returned instance in a set, and call `destroy()` when the owner is torn down. Tie the cleanup to the component lifecycle with `DestroyRef.onDestroy`, so the chart goes away with the page that owns it.

```ts
import { DestroyRef, Injectable, inject } from "@angular/core";
import { AgCharts } from "ag-charts-community";
import type { AgChartInstance, AgChartOptions } from "ag-charts-community";

@Injectable()
export class ChartFactory {
  private readonly destroyRef = inject(DestroyRef);
  private readonly charts = new Set<AgChartInstance>();

  mount(host: HTMLElement, options: AgChartOptions): AgChartInstance {
    const chart = AgCharts.create({ ...options, container: host });
    this.charts.add(chart);
    this.destroyRef.onDestroy(() => {
      chart.destroy();
      this.charts.delete(chart);
    });
    return chart;
  }
}
```

## 114: Why is chartReady emitted from a promise, and what happens if the component is gone?

`chartReady` fires after `waitForUpdate()` resolves, which is asynchronous. If the component is destroyed before the promise resolves, your handler can still run against a component that is gone. Keep the handler small, check a flag or your own state before you act on it, and avoid starting long work from it.

## 115: How do you route chart validation issues into Angular's ErrorHandler?

Inject `ErrorHandler` and forward the issue from `validations.issueRaised` to it. This sends chart problems to the same logging pipeline as your other errors, such as Sentry or a custom reporter. The wrapper wraps the callback so it runs inside the zone, which means the error handler sees a normal Angular context.

```ts
import { Component, ErrorHandler, inject } from "@angular/core";
import { AgCharts } from "ag-charts-angular";
import type { AgChartOptions } from "ag-charts-community";

@Component({
  selector: "app-monitored-chart",
  imports: [AgCharts],
  template: `<ag-charts
    [options]="options"
    style="display: block; height: 300px"
  ></ag-charts>`,
})
export class MonitoredChartComponent {
  private readonly errors = inject(ErrorHandler);

  readonly options: AgChartOptions = {
    data: [],
    series: [],
    validations: {
      issueRaised: (issue) => this.errors.handleError(issue),
    },
  };
}
```

## 116: How do you avoid change detection storms from frequent chart events?

Some events fire on every pointer move, and each wrapped listener calls `NgZone.run`, which starts change detection. A hover handler that writes a signal on every move can make a large page slow. Subscribe only to the events you need, such as `seriesNodeClick`, and throttle or skip writes for high-frequency events. Keep state that updates often in a plain variable, and write it to a signal only when a value changes.

## 117: Can you style the chart's internal parts with CSS?

AG Charts draws on a canvas, so CSS selectors cannot reach the series, axes or labels. Style the chart through the options instead, with `theme`, `palette`, series `fill` and `stroke`, and axis `label` objects. Use CSS only for the host element, such as its size, margin and border.

## 118: What does ViewEncapsulation.None on the wrapper mean for your app?

The wrapper's components use `ViewEncapsulation.None`, so their styles are not scoped to the component. For a chart, this matters mostly for the host element, where a global rule for `ag-charts` applies in every component. Scope your own host styles with a component-specific class, and avoid broad selectors such as `ag-charts { ... }` in a shared stylesheet unless you want that rule everywhere.

## 119: When should you choose ag-charts-angular over other Angular chart wrappers?

Choose `ag-charts-angular` when you need a canvas-based library with a large feature set, a commercial enterprise tier, and maintained Angular components from the same vendor. Compare it with the Chart.js, ECharts, Highcharts and ApexCharts wrappers on the features you need, the license, the bundle size and the team's familiarity. For a simple chart set, a lighter library may be enough, so do not pick the richest tool by default.

## 120: What licensing risk should you check before you use the Enterprise package?

The Enterprise package is commercial, so check the license terms before you build a product that depends on its features. Find out how the license key binds to deployments, how seats or usage are counted, and what happens at renewal. Keep the license decision in the same review as the feature decision, so a team does not find out late that a needed series type is Enterprise only.

## 121: How do you measure first render and update time?

Use `performance.now()` around the creation and around the `chartReady` promise. Report the difference to your metrics system, and tag it with the chart type and the number of rows. Compare the numbers before and after a change, rather than judging by how a chart feels, and profile the browser when a number moves.

```ts
const started = performance.now();

const options: AgChartOptions = {
  data: rows,
  series: [{ type: "bar", xKey: "month", yKey: "sales" }],
  listeners: {},
};

// after chartReady fires in the component
// console.info('first render ms', performance.now() - started);
```

## 122: How do you handle datasets with hundreds of thousands of points?

Reduce the data before it reaches the chart. Aggregate by time bucket on the server, sample for overview charts, and send only the visible range for interactive views. Each options update recomputes the chart, so a large array is costly on every change. A chart that needs the whole raw series should use a dedicated tool for that workload, and AG Charts should be measured on your own data before you commit.

## 123: How do you run AG Charts in a page that renders on the server?

The server cannot draw a canvas, so the chart must render in the browser only. Render a fixed-height placeholder on the server, and create the chart after hydration with `isPlatformBrowser`, or with a `@defer` block that loads on the client. The placeholder keeps the layout stable, so the page does not jump when the chart appears.

## 124: How do you avoid hydration mismatches with a chart?

A hydration mismatch happens when the server output and the client output differ. The chart does not exist on the server, so the server must output a placeholder and the client must not try to reuse it. Use `@if (isBrowser)` around the chart, and keep the placeholder markup simple, so Angular's hydration does not try to match the chart's DOM. Do not compute random values or the current time in the options, because those differ between server and client.

## 125: How do you upgrade the wrapper and the core package together?

Upgrade `ag-charts-angular`, `ag-charts-community` and `ag-charts-enterprise` to the same version, because the wrapper pins its community dependency exactly. Check the peer range of `@angular/core` in the release, and read the migration notes for any option renames. Then run your chart tests in a browser, since a renamed option can compile and still draw the wrong chart.

## 126: How do you connect a chart to a store such as NgRx Signals?

Select the slice of state the chart needs with a `computed` signal, and build the options from that selection. The chart then updates whenever the store changes the selected slice, and it ignores unrelated changes. Keep the selectors pure, so equal results return the same reference and the wrapper does not redraw for nothing.

```ts
import { computed, inject } from "@angular/core";
import { AgCharts } from "ag-charts-angular";
import type { AgChartOptions } from "ag-charts-community";
import { SalesStore } from "./sales.store";

export class SalesDashboard {
  private readonly store = inject(SalesStore);

  readonly options = computed<AgChartOptions>(() => ({
    data: this.store.monthlyTotals(),
    series: [{ type: "bar", xKey: "month", yKey: "total" }],
  }));
}
```

## 127: How do you design a reusable chart component around ag-charts?

Wrap `<ag-charts>` in your own component with a small typed API: a `data` input, a `variant` input for a few presets, and outputs for the events your app cares about. Merge your defaults with the caller's options in one place, so every chart in the app looks the same. Keep AG Charts types out of the public API where you can, because that lets you change the library later with one file to edit.

```ts
import { Component, computed, input, output } from "@angular/core";
import { AgCharts } from "ag-charts-angular";
import type { AgChartOptions } from "ag-charts-community";

type Row = { label: string; value: number };

@Component({
  selector: "ui-bar-chart",
  imports: [AgCharts],
  template: `<ag-charts
    [options]="options()"
    style="display: block; height: var(--chart-height, 300px)"
  ></ag-charts>`,
})
export class UiBarChartComponent {
  readonly rows = input.required<Row[]>();
  readonly barClicked = output<Row>();

  readonly options = computed<AgChartOptions>(() => ({
    data: this.rows(),
    series: [{ type: "bar", xKey: "label", yKey: "value" }],
    listeners: {
      seriesNodeClick: (event) => this.barClicked.emit(event.datum as Row),
    },
  }));
}
```

## 128: How do you implement drill-down from a bar to detail rows?

Handle the click, store the selected category in a signal, and derive a second chart or a table from it. Keep the overview chart's data unchanged, so the drill-down does not redraw the whole dashboard. Use a `computed` for the detail data, and clear the selection with a button so the user can return.

```ts
readonly selectedRegion = signal<string | null>(null);

readonly overview = computed<AgChartOptions>(() => ({
  data: this.regionTotals(),
  series: [{ type: 'bar', xKey: 'region', yKey: 'revenue' }],
  listeners: {
    seriesNodeClick: (event) => this.selectedRegion.set(String(event.datum.region)),
  },
}));

readonly detail = computed<AgChartOptions | null>(() => {
  const region = this.selectedRegion();
  if (region === null) return null;
  return {
    data: this.ordersFor(region),
    series: [{ type: 'line', xKey: 'day', yKey: 'orders' }],
  };
});
```

## 129: How do you avoid race conditions when the chart's data request is replaced?

When the user changes a filter quickly, several requests can be in flight, and an older response can arrive last. Use `switchMap` so a new request cancels the previous one, and feed the result into a signal with `toSignal`. The chart then only ever shows the response for the latest filter.

```ts
import { Component, inject, signal } from "@angular/core";
import { toSignal } from "@angular/core/rxjs-interop";
import { HttpClient } from "@angular/common/http";
import { Subject, switchMap } from "rxjs";

@Component({ selector: "app-filtered-chart", template: "" })
export class FilteredChartComponent {
  private readonly http = inject(HttpClient);
  readonly filter = signal("all");
  private readonly filter$ = new Subject<string>();

  readonly rows = toSignal(
    this.filter$.pipe(
      switchMap((value) =>
        this.http.get<{ month: string; total: number }[]>(
          `/api/totals?region=${value}`,
        ),
      ),
    ),
    { initialValue: [] },
  );

  choose(value: string): void {
    this.filter.set(value);
    this.filter$.next(value);
  }
}
```

## 130: How do you unit test the listeners you pass to the chart?

Listeners are plain functions in the options object, so you can call them directly in a test. Build the options from the component, pull out the listener, call it with a fake event, and assert on the component's outputs or signals. This tests your logic without a canvas, and the wrapper's zone patch is tested by the library, not by you.

```ts
import { TestBed } from "@angular/core/testing";
import { RegionChartComponent } from "./region-chart.component";

it("emits the clicked region", () => {
  const fixture = TestBed.createComponent(RegionChartComponent);
  fixture.componentRef.setInput("rows", [{ region: "North", revenue: 420 }]);
  const emitted: string[] = [];
  fixture.componentInstance.regionSelected.subscribe((r) => emitted.push(r));

  const listener =
    fixture.componentInstance.options().listeners?.seriesNodeClick;
  listener?.({ datum: { region: "North", revenue: 420 } } as never);

  expect(emitted).toEqual(["North"]);
});
```

## 131: How do you attach a chart to any element with a directive?

A directive can create the chart in `ngAfterViewInit` on its host and destroy it with `DestroyRef`. This lets a template write `<div [appChart]="options"></div>` for any element. The directive reacts to input changes by calling `update()` on the stored instance, and it skips the work until the chart exists.

```ts
import {
  AfterViewInit,
  Directive,
  ElementRef,
  DestroyRef,
  effect,
  inject,
  input,
} from "@angular/core";
import { AgCharts } from "ag-charts-community";
import type { AgChartInstance, AgChartOptions } from "ag-charts-community";

@Directive({ selector: "[appChart]" })
export class AppChartDirective implements AfterViewInit {
  readonly appChart = input.required<AgChartOptions>();
  private readonly host = inject<ElementRef<HTMLElement>>(ElementRef);
  private readonly destroyRef = inject(DestroyRef);
  private chart?: AgChartInstance;

  constructor() {
    effect(() => {
      const options = this.appChart();
      this.chart?.update({ ...options, container: this.host.nativeElement });
    });
  }

  ngAfterViewInit(): void {
    this.chart = AgCharts.create({
      ...this.appChart(),
      container: this.host.nativeElement,
    });
    this.destroyRef.onDestroy(() => this.chart?.destroy());
  }
}
```

## 132: How do you handle the context menu when getItems returns nothing?

The wrapper's `getItems` wrapper returns `undefined` when your function returns a falsy value, so the chart can fall back to its default menu or show none, depending on the chart's rules. Return an explicit array when you want a fixed menu, and return `undefined` only when you want the default. Test both paths, because the menu is built during a right-click and a broken path is easy to miss.

## 133: Why do the internal helpers in the wrapper use double underscores?

Names such as `__validateOptionsArgument` are internal helpers that the library exposes for its own wrappers. They are not part of the documented API, and their behavior can change in any release. Use only the documented exports, such as `AgCharts.create`, `ModuleRegistry` and the option types, and treat any double-underscore name as private to the package.

## 134: How do you match chart colors to the app's design tokens?

Canvas colors are not CSS variables, so a stylesheet token does not reach the chart. Read the computed value of the token at runtime with `getComputedStyle`, and put the resulting color in the theme's palette. Recompute the palette when the app switches themes, and feed it through a signal so the chart updates.

```ts
import { computed, signal } from "@angular/core";
import type { AgChartOptions } from "ag-charts-community";

const themeVersion = signal(0);

export const brandOptions = computed<Partial<AgChartOptions>>(() => {
  themeVersion();
  const styles = getComputedStyle(document.documentElement);
  const primary =
    styles.getPropertyValue("--color-primary").trim() || "#2563eb";
  return {
    theme: {
      baseTheme: "ag-default",
      palette: { fills: [primary], strokes: [primary] },
    },
  };
});
```

## 135: How do you make a chart keyboard accessible?

Make the host focusable, with `tabindex="0"` and an `aria-label`, and give users a text alternative such as a table with the same values. Describe the chart with the `description` option, and do not rely on color alone to separate series, because some users cannot tell the colors apart. Test with the keyboard and a screen reader, since the canvas does not expose its content by itself.

## 136: How do you avoid creating two charts in the same container?

Each container should own at most one chart. A component that creates its chart in `ngAfterViewInit` owns it for its lifetime, so the problem appears only with imperative creation. Keep the instance per container, destroy the old one before creating a new one, and check for an existing chart in the same host before you mount another.

## 137: How do you print a dashboard that contains charts?

Canvas output does not always print the same way across browsers. Before you print, export each chart with `getImageDataURL()`, put the image into a sibling `<img>`, and hide the canvas with a print style. Restore the charts after printing. Test in each browser you support, because print layout varies.

## 138: How do you watch memory use in a long-lived dashboard?

Create charts, navigate away, and take heap snapshots in the browser's memory panel. If the number of detached canvases or chart objects grows with each visit, a chart is not being destroyed. Check that every `AgCharts.create` call has a matching `destroy`, and that listeners you add to `window` or `document` are removed. Repeat the test with the same route several times, because one visit can hide a small leak.

## 139: How do you diagnose a dashboard with twenty charts that loads slowly?

Profile first, then decide. Measure the time for each chart's first render with the `chartReady` timing from before, and find the slowest charts. Check whether all of them are created at once, whether their data is large, and whether they all animate on load. Defer charts below the fold with `@defer`, reduce the data for overview charts, and disable animation on charts that only refresh.

## 140: Why does a chart flicker when its options change?

A flicker usually means the chart is redrawn from a blank state, which happens when the chart is recreated instead of updated, or when an animation restarts on every change. Check that the component does not recreate the chart in an `@if` or a `@for` that re-keys its items. Keep the options reference stable for unchanged parts, and turn off animations for values that change often.

## 141: Why does a chart appear blank after route navigation?

The usual causes are a zero-size container, a host element without `display: block`, or a chart that was created before its container had its final size. Check the computed height of the host in the browser's dev tools when the route activates. Fix the layout so the container has a size before the chart is created, and make sure the host element is a block element.

## 142: Why does a dashboard work in development but fail in an SSR build?

The most common cause is code in the options that reads browser globals, such as `window.matchMedia` or `document` at module load. The server evaluates that code when it builds the page, and the build fails or the server crashes. Move browser-only reads into a method that runs only in the browser, and guard the chart with `isPlatformBrowser`.

## 143: What should a code review look for in a PR that adds an AG Charts dashboard?

Check that the packages use the same version, and that the module registration runs once before any chart is created. Check that the options are immutable or derived with `computed`, and that no component mutates the data array in place. Confirm that each chart has a sized container, that the events you handle are the ones you need, and that Enterprise features have a license in every environment where they run. Finally, check the tests, the accessibility text and the SSR guard.

## 144: How do you choose between a chart component and AgCharts.create in a large app?

Use the component for almost every chart, because it creates and destroys the chart with the view and keeps the options in the template. Reach for `AgCharts.create` only for charts built from code that has no component, such as a chart drawn inside a modal service or a chart rendered into a container that Angular does not manage. In that case, own the destroy call explicitly.

## 145: What are the trade-offs of keeping chart options in a shared service?

A shared service gives one place to change colors, formatters and themes for every chart, and it makes the options easy to test. The cost is that the service knows about every chart, so a change in one screen can affect others. Keep shared defaults in the service, and keep chart-specific data and listeners in the component that owns the chart.

## 146: How would you structure a multi-page app with many charts?

Group the charts by feature, one folder per page, with a shared folder for the chart wrapper, the theme and the formatters. Register modules once in the app bootstrap, and lazy load each page with its charts, so the chart code loads only for the routes that need it. Put the data fetching in a service that returns signals, and keep each chart's options in a `computed` in its component.

## 147: How would you add a chart to a page that already uses AG Grid?

Keep the grid and the chart as two components that read one data source, so the grid selection and the chart stay consistent. Use the grid's own selection events to write to a shared signal, and let the chart derive its options from that signal. Test that the chart and the grid show the same rows after a filter change.

## 148: How would you migrate a large app from Highcharts to ag-charts-angular?

Start with one chart type and one page, and build a wrapper component with the same inputs the rest of the app uses. Map the Highcharts configuration to AG Charts options, which use `series`, `axes` and `listeners` in a different shape, and check each chart type against the new docs. Run both libraries side by side behind a feature flag, compare the rendered output and the events, and then move the pages one by one. Plan for the license decision early, because the enterprise series may have no direct equivalent in the community package.

## 149: How would you test a chart's accessibility and export path in CI?

Run an end-to-end test in a real browser that opens the page, waits for `chartReady`, and checks that the `description` text is present and the host is focusable. Call the export and check that the returned data URL starts with `data:image/`. Run the test on the same browser set you support, because export and print behavior varies between engines.

## 150: What would you do first if a chart library upgrade changed the rendering of every chart?

Pin the old version in the lockfile to stop the change, then compare the new and old output on a set of reference charts with screenshots. Read the migration notes for the changed options, and fix the options that changed shape before you move forward. Keep the wrapper, the core package and the enterprise package on the same version, and roll out the upgrade behind a flag, so you can switch back quickly if a page breaks.
