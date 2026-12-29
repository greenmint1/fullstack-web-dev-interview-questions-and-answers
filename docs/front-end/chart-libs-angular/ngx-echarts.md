# ngx-echarts Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 interview questions and answers about ngx-echarts: 50 easy, 50 moderate and 50 advanced. The answers target ngx-echarts 22.0.0 with Angular 22 and the ECharts 6.1.0 peer dependency, and they use standalone components, signal inputs and `inject()`. The focus is the Angular wrapper and how it fits into an Angular app, not ECharts itself.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is ngx-echarts and what problem does it solve?](#1-what-is-ngx-echarts-and-what-problem-does-it-solve)
- [2: How do you install ngx-echarts and ECharts?](#2-how-do-you-install-ngx-echarts-and-echarts)
- [3: Which Angular and ECharts versions does ngx-echarts 22 target?](#3-which-angular-and-echarts-versions-does-ngx-echarts-22-target)
- [4: What selector does the ngx-echarts directive use?](#4-what-selector-does-the-ngx-echarts-directive-use)
- [5: How do you render a basic chart in a standalone component?](#5-how-do-you-render-a-basic-chart-in-a-standalone-component)
- [6: How do you pass chart options to the directive, and what type should they have?](#6-how-do-you-pass-chart-options-to-the-directive-and-what-type-should-they-have)
- [7: Why does the chart host element need a height?](#7-why-does-the-chart-host-element-need-a-height)
- [8: What does provideEchartsCore do?](#8-what-does-provideechartscore-do)
- [9: What is the NGX_ECHARTS_CONFIG token?](#9-what-is-the-ngx_echarts_config-token)
- [10: What is NgxEchartsModule, and when would you import it?](#10-what-is-ngxechartsmodule-and-when-would-you-import-it)
- [11: What does the chartInit output emit?](#11-what-does-the-chartinit-output-emit)
- [12: How do you handle a chart click with the chartClick output?](#12-how-do-you-handle-a-chart-click-with-the-chartclick-output)
- [13: What is the difference between the options input and the merge input?](#13-what-is-the-difference-between-the-options-input-and-the-merge-input)
- [14: How does the loading input work?](#14-how-does-the-loading-input-work)
- [15: How do you customize the loading overlay?](#15-how-do-you-customize-the-loading-overlay)
- [16: What does autoResize do, and what is its default?](#16-what-does-autoresize-do-and-what-is-its-default)
- [17: What can you put in initOpts?](#17-what-can-you-put-in-initopts)
- [18: How do you set a theme with the theme input?](#18-how-do-you-set-a-theme-with-the-theme-input)
- [19: What does the optionsError output do?](#19-what-does-the-optionserror-output-do)
- [20: Which ECharts events does ngx-echarts expose as outputs?](#20-which-echarts-events-does-ngx-echarts-expose-as-outputs)
- [21: How do you register chart types so the directive can draw them?](#21-how-do-you-register-chart-types-so-the-directive-can-draw-them)
- [22: Why must echarts.use run before a chart is created?](#22-why-must-echartsuse-run-before-a-chart-is-created)
- [23: How do you call resize() on the chart from a parent component?](#23-how-do-you-call-resize-on-the-chart-from-a-parent-component)
- [24: How do you get the native ECharts instance?](#24-how-do-you-get-the-native-echarts-instance)
- [25: What happens to the chart when the component is destroyed?](#25-what-happens-to-the-chart-when-the-component-is-destroyed)
- [26: How do you use ngx-echarts in an NgModule-based app?](#26-how-do-you-use-ngx-echarts-in-an-ngmodule-based-app)
- [27: What does NgxEchartsModule.forChild do?](#27-what-does-ngxechartsmoduleforchild-do)
- [28: What is the difference between EChartsCoreOption and EChartsOption?](#28-what-is-the-difference-between-echartscoreoption-and-echartsoption)
- [29: How do you bind chart options from a signal?](#29-how-do-you-bind-chart-options-from-a-signal)
- [30: When does ngx-echarts create the chart instance?](#30-when-does-ngx-echarts-create-the-chart-instance)
- [31: What happens when options change after the chart exists?](#31-what-happens-when-options-change-after-the-chart-exists)
- [32: How do you make a chart fill its parent in a flex layout?](#32-how-do-you-make-a-chart-fill-its-parent-in-a-flex-layout)
- [33: What happens if the chart initializes inside a hidden container?](#33-what-happens-if-the-chart-initializes-inside-a-hidden-container)
- [34: How do you switch the renderer to SVG?](#34-how-do-you-switch-the-renderer-to-svg)
- [35: How do you set devicePixelRatio for the chart?](#35-how-do-you-set-devicepixelratio-for-the-chart)
- [36: Why does ngx-echarts require a ResizeObserver?](#36-why-does-ngx-echarts-require-a-resizeobserver)
- [37: How do you listen to legend toggles?](#37-how-do-you-listen-to-legend-toggles)
- [38: How do you listen to zoom changes?](#38-how-do-you-listen-to-zoom-changes)
- [39: What does the ECElementEvent payload contain?](#39-what-does-the-ecelementevent-payload-contain)
- [40: How do you read the clicked value directly in the template?](#40-how-do-you-read-the-clicked-value-directly-in-the-template)
- [41: How do you pass a theme object instead of a theme name?](#41-how-do-you-pass-a-theme-object-instead-of-a-theme-name)
- [42: How do you lazy load the ECharts library through config?](#42-how-do-you-lazy-load-the-echarts-library-through-config)
- [43: How do you use the theme files that ship with ECharts?](#43-how-do-you-use-the-theme-files-that-ship-with-echarts)
- [44: What does the chartRendered output mean?](#44-what-does-the-chartrendered-output-mean)
- [45: What is the difference between chartClick and chartMouseDown?](#45-what-is-the-difference-between-chartclick-and-chartmousedown)
- [46: How do you show a chart inside a lazy-loaded route?](#46-how-do-you-show-a-chart-inside-a-lazy-loaded-route)
- [47: How do you size a chart with a Tailwind or utility class?](#47-how-do-you-size-a-chart-with-a-tailwind-or-utility-class)
- [48: How do you put a chart inside an Angular Material card?](#48-how-do-you-put-a-chart-inside-an-angular-material-card)
- [49: How do you set the options on a chart that is in a tab?](#49-how-do-you-set-the-options-on-a-chart-that-is-in-a-tab)
- [50: How does the directive handle an options value that is null or undefined?](#50-how-does-the-directive-handle-an-options-value-that-is-null-or-undefined)

### Moderate Questions (51-100)

- [51: How do you load ECharts only on the page that needs it?](#51-how-do-you-load-echarts-only-on-the-page-that-needs-it)
- [52: How do you update one series without resending the whole option?](#52-how-do-you-update-one-series-without-resending-the-whole-option)
- [53: What does a merge update do to axes and legends?](#53-what-does-a-merge-update-do-to-axes-and-legends)
- [54: When should you use options instead of merge?](#54-when-should-you-use-options-instead-of-merge)
- [55: How do you animate between two datasets?](#55-how-do-you-animate-between-two-datasets)
- [56: How do you turn off animation for large or frequent updates?](#56-how-do-you-turn-off-animation-for-large-or-frequent-updates)
- [57: How do you push live data to a line chart without rebuilding the option?](#57-how-do-you-push-live-data-to-a-line-chart-without-rebuilding-the-option)
- [58: How do you limit updates when a stream sends data many times per second?](#58-how-do-you-limit-updates-when-a-stream-sends-data-many-times-per-second)
- [59: Why does a theme change recreate the chart?](#59-why-does-a-theme-change-recreate-the-chart)
- [60: How do you register a custom theme and use it across charts?](#60-how-do-you-register-a-custom-theme-and-use-it-across-charts)
- [61: How do you switch between light and dark mode without recreating the chart?](#61-how-do-you-switch-between-light-and-dark-mode-without-recreating-the-chart)
- [62: How do you read CSS variables into chart colors?](#62-how-do-you-read-css-variables-into-chart-colors)
- [63: How do you call refreshChart() after a container change?](#63-how-do-you-call-refreshchart-after-a-container-change)
- [64: Why do mouse events slow down an app that binds chartMouseMove?](#64-why-do-mouse-events-slow-down-an-app-that-binds-chartmousemove)
- [65: How do you attach your own ECharts listener from chartInit?](#65-how-do-you-attach-your-own-echarts-listener-from-chartinit)
- [66: How do you link multiple charts so zoom and tooltips stay in sync?](#66-how-do-you-link-multiple-charts-so-zoom-and-tooltips-stay-in-sync)
- [67: How do you highlight a point from a table row?](#67-how-do-you-highlight-a-point-from-a-table-row)
- [68: How do you show a tooltip at a point from outside the chart?](#68-how-do-you-show-a-tooltip-at-a-point-from-outside-the-chart)
- [69: How do you write a reusable chart component around ngx-echarts?](#69-how-do-you-write-a-reusable-chart-component-around-ngx-echarts)
- [70: How do you use an OnPush component with ngx-echarts?](#70-how-do-you-use-an-onpush-component-with-ngx-echarts)
- [71: How do you format numbers in tooltips using the app locale?](#71-how-do-you-format-numbers-in-tooltips-using-the-app-locale)
- [72: How do you use ECharts built-in locale text?](#72-how-do-you-use-echarts-built-in-locale-text)
- [73: How do you make an ECharts chart accessible?](#73-how-do-you-make-an-echarts-chart-accessible)
- [74: How do you export a chart as a PNG?](#74-how-do-you-export-a-chart-as-a-png)
- [75: How do you use the directive with a reactive form control?](#75-how-do-you-use-the-directive-with-a-reactive-form-control)
- [76: How do you keep a chart sized correctly when a sidebar animates open?](#76-how-do-you-keep-a-chart-sized-correctly-when-a-sidebar-animates-open)
- [77: How do you check that a chart received the options you expect?](#77-how-do-you-check-that-a-chart-received-the-options-you-expect)
- [78: How do you unit test a component that contains ngx-echarts?](#78-how-do-you-unit-test-a-component-that-contains-ngx-echarts)
- [79: Why does the directive fail in jsdom, and how do you fix it?](#79-why-does-the-directive-fail-in-jsdom-and-how-do-you-fix-it)
- [80: How do you wait for the chart to initialize in a test?](#80-how-do-you-wait-for-the-chart-to-initialize-in-a-test)
- [81: How do you trigger a chart event in a test?](#81-how-do-you-trigger-a-chart-event-in-a-test)
- [82: How do you test that the loading state is shown?](#82-how-do-you-test-that-the-loading-state-is-shown)
- [83: How do you show an empty state when the data array is empty?](#83-how-do-you-show-an-empty-state-when-the-data-array-is-empty)
- [84: How do you handle an HTTP error when the chart data comes from a request?](#84-how-do-you-handle-an-http-error-when-the-chart-data-comes-from-a-request)
- [85: How do you respond to optionsError in a template?](#85-how-do-you-respond-to-optionserror-in-a-template)
- [86: How do you build an option type that matches the registered modules?](#86-how-do-you-build-an-option-type-that-matches-the-registered-modules)
- [87: How do you check which ECharts modules end up in the bundle?](#87-how-do-you-check-which-echarts-modules-end-up-in-the-bundle)
- [88: How do you keep ECharts out of the shared chunk when only one route uses it?](#88-how-do-you-keep-echarts-out-of-the-shared-chunk-when-only-one-route-uses-it)
- [89: How do you use a different theme for one route?](#89-how-do-you-use-a-different-theme-for-one-route)
- [90: How do you format axis labels that are dates?](#90-how-do-you-format-axis-labels-that-are-dates)
- [91: How do you escape user text in a tooltip formatter?](#91-how-do-you-escape-user-text-in-a-tooltip-formatter)
- [92: How do you validate chart data from the server before drawing it?](#92-how-do-you-validate-chart-data-from-the-server-before-drawing-it)
- [93: How do you know which echarts version a given ngx-echarts release supports?](#93-how-do-you-know-which-echarts-version-a-given-ngx-echarts-release-supports)
- [94: How do you move from ngx-echarts v4 to a current version?](#94-how-do-you-move-from-ngx-echarts-v4-to-a-current-version)
- [95: How do you decide between a directive and a service that creates the chart?](#95-how-do-you-decide-between-a-directive-and-a-service-that-creates-the-chart)
- [96: What do you check before you ship a chart page to production?](#96-what-do-you-check-before-you-ship-a-chart-page-to-production)
- [97: How do you keep chart colors consistent with a design system?](#97-how-do-you-keep-chart-colors-consistent-with-a-design-system)
- [98: How do you pick the right container element for the directive?](#98-how-do-you-pick-the-right-container-element-for-the-directive)
- [99: When should you choose ngx-echarts over other Angular chart libraries?](#99-when-should-you-choose-ngx-echarts-over-other-angular-chart-libraries)
- [100: What are the main trade-offs of ngx-echarts compared with a native ECharts wrapper?](#100-what-are-the-main-trade-offs-of-ngx-echarts-compared-with-a-native-echarts-wrapper)

### Advanced Questions (101-150)

- [101: How does the directive decide what to do when an input changes?](#101-how-does-the-directive-decide-what-to-do-when-an-input-changes)
- [102: Why does the directive create the chart in a setTimeout?](#102-why-does-the-directive-create-the-chart-in-a-settimeout)
- [103: Why does the directive run chart creation outside the Angular zone?](#103-why-does-the-directive-run-chart-creation-outside-the-angular-zone)
- [104: How do the outputs bind to ECharts without costing a listener each?](#104-how-do-the-outputs-bind-to-echarts-without-costing-a-listener-each)
- [105: What can go wrong when a component is destroyed during an async load?](#105-what-can-go-wrong-when-a-component-is-destroyed-during-an-async-load)
- [106: Why does the resize observer ignore its first callback?](#106-why-does-the-resize-observer-ignore-its-first-callback)
- [107: How do the throttle and requestAnimationFrame affect resize timing?](#107-how-do-the-throttle-and-requestanimationframe-affect-resize-timing)
- [108: Which errors does the directive catch, and which does it let through?](#108-which-errors-does-the-directive-catch-and-which-does-it-let-through)
- [109: What does a theme change cost, and how do you reduce it?](#109-what-does-a-theme-change-cost-and-how-do-you-reduce-it)
- [110: How does the function form of the echarts config interact with first render?](#110-how-does-the-function-form-of-the-echarts-config-interact-with-first-render)
- [111: How do outputs keep working after the chart is recreated?](#111-how-do-outputs-keep-working-after-the-chart-is-recreated)
- [112: Why does the height fallback cause a surprise after the first render?](#112-why-does-the-height-fallback-cause-a-surprise-after-the-first-render)
- [113: How does devicePixelRatio affect memory on large dashboards?](#113-how-does-devicepixelratio-affect-memory-on-large-dashboards)
- [114: How do large datasets get rendered without freezing the page?](#114-how-do-large-datasets-get-rendered-without-freezing-the-page)
- [115: Why is merge cheaper than options for data updates?](#115-why-is-merge-cheaper-than-options-for-data-updates)
- [116: How do you use a dataset to update data without rebuilding series?](#116-how-do-you-use-a-dataset-to-update-data-without-rebuilding-series)
- [117: What loop can form between a zoom event and the options?](#117-what-loop-can-form-between-a-zoom-event-and-the-options)
- [118: How do you use brush selection without updating the page on every pixel?](#118-how-do-you-use-brush-selection-without-updating-the-page-on-every-pixel)
- [119: How do you handle charts in an infinite-scroll or virtualized list?](#119-how-do-you-handle-charts-in-an-infinite-scroll-or-virtualized-list)
- [120: How do you print a page with several charts?](#120-how-do-you-print-a-page-with-several-charts)
- [121: How does ngx-echarts behave in a zoneless Angular app?](#121-how-does-ngx-echarts-behave-in-a-zoneless-angular-app)
- [122: How do you render a chart on the server without breaking hydration?](#122-how-do-you-render-a-chart-on-the-server-without-breaking-hydration)
- [123: Why does the directive break on the server even when options are empty?](#123-why-does-the-directive-break-on-the-server-even-when-options-are-empty)
- [124: What happens to a chart created during an SSR hydration mismatch?](#124-what-happens-to-a-chart-created-during-an-ssr-hydration-mismatch)
- [125: How do you design a dashboard so the charts load in a predictable order?](#125-how-do-you-design-a-dashboard-so-the-charts-load-in-a-predictable-order)
- [126: How do you test that a theme change recreates the chart?](#126-how-do-you-test-that-a-theme-change-recreates-the-chart)
- [127: How do you test a resize through the directive?](#127-how-do-you-test-a-resize-through-the-directive)
- [128: How do you run end-to-end tests against a chart?](#128-how-do-you-run-end-to-end-tests-against-a-chart)
- [129: How do you assert on chart content without reading the canvas?](#129-how-do-you-assert-on-chart-content-without-reading-the-canvas)
- [130: How do you measure how long a chart takes to draw?](#130-how-do-you-measure-how-long-a-chart-takes-to-draw)
- [131: How do you find a memory leak from a chart?](#131-how-do-you-find-a-memory-leak-from-a-chart)
- [132: How do you avoid leaks from subscriptions to chart data?](#132-how-do-you-avoid-leaks-from-subscriptions-to-chart-data)
- [133: Why should you not build chart options from strings with eval?](#133-why-should-you-not-build-chart-options-from-strings-with-eval)
- [134: Which chart text needs HTML escaping, and which does not?](#134-which-chart-text-needs-html-escaping-and-which-does-not)
- [135: How do you make chart colors work for color-blind users?](#135-how-do-you-make-chart-colors-work-for-color-blind-users)
- [136: Which licenses apply to ngx-echarts and ECharts?](#136-which-licenses-apply-to-ngx-echarts-and-echarts)
- [137: What does ngx-echarts add to the bundle?](#137-what-does-ngx-echarts-add-to-the-bundle)
- [138: How do you plan upgrades when Angular and ECharts move at different speeds?](#138-how-do-you-plan-upgrades-when-angular-and-echarts-move-at-different-speeds)
- [139: How do you add an ECharts extension such as echarts-gl or dataTool?](#139-how-do-you-add-an-echarts-extension-such-as-echarts-gl-or-datatool)
- [140: How do you show a map with a GeoJSON file that loads over HTTP?](#140-how-do-you-show-a-map-with-a-geojson-file-that-loads-over-http)
- [141: Why does chartInit fire before the first options are applied?](#141-why-does-chartinit-fire-before-the-first-options-are-applied)
- [142: Why do manual dispatch actions disappear after an options update?](#142-why-do-manual-dispatch-actions-disappear-after-an-options-update)
- [143: Why does a computed options value with inline functions cause extra renders?](#143-why-does-a-computed-options-value-with-inline-functions-cause-extra-renders)
- [144: How do you avoid stale values in a formatter?](#144-how-do-you-avoid-stale-values-in-a-formatter)
- [145: How do you show a live feed chart when the connection drops?](#145-how-do-you-show-a-live-feed-chart-when-the-connection-drops)
- [146: How do two charts share a legend selection?](#146-how-do-two-charts-share-a-legend-selection)
- [147: How do you choose between a directive and a plain ECharts instance inside a component?](#147-how-do-you-choose-between-a-directive-and-a-plain-echarts-instance-inside-a-component)
- [148: How do you keep a chart reusable across several Angular apps in a monorepo?](#148-how-do-you-keep-a-chart-reusable-across-several-angular-apps-in-a-monorepo)
- [149: When is ngx-echarts a poor fit?](#149-when-is-ngx-echarts-a-poor-fit)
- [150: How do you review an ngx-echarts pull request?](#150-how-do-you-review-an-ngx-echarts-pull-request)

---

# Easy Questions (1-50)

## 1: What is ngx-echarts and what problem does it solve?

ngx-echarts is an Angular directive that wraps Apache ECharts. It creates the chart on the host element, feeds it options, and maps ECharts events to Angular outputs. Without it, you would call `echarts.init` yourself, manage the instance, handle resizing, and dispose the chart in `ngOnDestroy`. The directive takes those jobs over and exposes them through template bindings.

## 2: How do you install ngx-echarts and ECharts?

Install both packages. ngx-echarts does not bundle ECharts. It receives the ECharts module from your app through configuration, so `echarts` must be installed as a separate dependency.

```bash
npm install echarts ngx-echarts
```

## 3: Which Angular and ECharts versions does ngx-echarts 22 target?

ngx-echarts 22.0.0 declares `@angular/core` `>=22.0.0` and `echarts` `>=5.0.0` as peer dependencies. The package version follows the Angular major version, so ngx-echarts 21 is for Angular 21 and ngx-echarts 22 is for Angular 22. The latest ECharts release at the time of writing is 6.1.0. Check the peer range in the package you install, because the range can move with each release.

## 4: What selector does the ngx-echarts directive use?

The directive selector is `echarts, [echarts]`. You can use it as an element (`<echarts>`) or as an attribute on any element (`<div echarts>`). Most code uses the attribute form on a `div` so that the host element keeps its normal semantics and you can size it with CSS.

## 5: How do you render a basic chart in a standalone component?

Import `NgxEchartsDirective` into the component and bind `options`. The options object uses the ECharts option format, so you can copy examples from the ECharts docs.

```ts
import { Component } from "@angular/core";
import { NgxEchartsDirective } from "ngx-echarts";
import type { EChartsCoreOption } from "echarts/core";

@Component({
  selector: "app-sales-chart",
  imports: [NgxEchartsDirective],
  template: `<div echarts [options]="options" class="chart"></div>`,
  styles: [
    `
      .chart {
        width: 100%;
        height: 320px;
      }
    `,
  ],
})
export class SalesChartComponent {
  readonly options: EChartsCoreOption = {
    xAxis: { type: "category", data: ["Mon", "Tue", "Wed"] },
    yAxis: { type: "value" },
    series: [{ type: "bar", data: [120, 200, 150] }],
  };
}
```

This only works after the chart types are registered with `echarts.use`, covered in question 21.

## 6: How do you pass chart options to the directive, and what type should they have?

Bind the `options` input. The directive reads it as a signal input in v22, so you can bind a plain property, a signal, or a `computed`. The type is `EChartsCoreOption` from `echarts/core`, which accepts the basic option shape. If you want stricter checking on the series and axis types, use `EChartsOption` from `echarts/charts` and related modules (question 86).

## 7: Why does the chart host element need a height?

ECharts draws into the element it is given, and an element with zero height produces an invisible chart. The directive checks the computed height in `createChart`. If the height is empty or `0px`, it sets the inline style `height: 400px`. Set an explicit height in CSS so the chart size is part of your layout and not a fallback.

## 8: What does provideEchartsCore do?

`provideEchartsCore` takes an object with the ECharts namespace and an optional theme, and returns a provider. The provider stores that object under the `NGX_ECHARTS_CONFIG` token. The directive injects the token and calls `init` on the echarts object when it creates a chart. Use it in `app.config.ts` for standalone apps.

```ts
import type { ApplicationConfig } from "@angular/core";
import { provideEchartsCore } from "ngx-echarts";
import * as echarts from "echarts/core";
import { BarChart, LineChart } from "echarts/charts";
import { GridComponent, TooltipComponent } from "echarts/components";
import { CanvasRenderer } from "echarts/renderers";

echarts.use([
  BarChart,
  LineChart,
  GridComponent,
  TooltipComponent,
  CanvasRenderer,
]);

export const appConfig: ApplicationConfig = {
  providers: [provideEchartsCore({ echarts })],
};
```

## 9: What is the NGX_ECHARTS_CONFIG token?

`NGX_ECHARTS_CONFIG` is the `InjectionToken` that holds the `NgxEchartsConfig` object. The config has two fields: `echarts` (the ECharts namespace, or a function that returns a promise of it) and an optional `theme`. You rarely inject it yourself. It is useful in tests, where you can provide a fake `echarts` object, and when you need to read the global default theme.

## 10: What is NgxEchartsModule, and when would you import it?

`NgxEchartsModule` is the NgModule form of the same setup. You call `NgxEchartsModule.forRoot({ echarts })` in an app module's imports, which registers the config provider and declares the directive. Use it in NgModule-based applications. Standalone applications should import `NgxEchartsDirective` directly and call `provideEchartsCore` instead.

## 11: What does the chartInit output emit?

`chartInit` emits the native ECharts instance once, right after the chart is created and before the first options are applied. Use it when you need the instance for something the directive does not expose, such as `dispatchAction` or `getDataURL`. Keep the reference only as long as the component lives, because the directive disposes and recreates the chart in some cases (theme changes, question 59).

```ts
import type { ECharts } from "echarts/core";

export class Example {
  private chart?: ECharts;

  onChartInit(chart: ECharts): void {
    this.chart = chart;
  }
}
```

## 12: How do you handle a chart click with the chartClick output?

Bind the `chartClick` output in the template. The handler receives an `ECElementEvent` with the clicked data. The event is emitted inside the Angular zone, so your handler can update component state directly.

```ts
import { Component, signal } from "@angular/core";
import { NgxEchartsDirective } from "ngx-echarts";
import type { ECElementEvent, EChartsCoreOption } from "echarts/core";

@Component({
  selector: "app-region-chart",
  imports: [NgxEchartsDirective],
  template: `
    <div
      echarts
      [options]="options"
      (chartClick)="onClick($event)"
      class="chart"
    ></div>
    <p>Selected: {{ selected() }}</p>
  `,
  styles: [
    `
      .chart {
        height: 300px;
      }
    `,
  ],
})
export class RegionChartComponent {
  readonly selected = signal<string | null>(null);
  readonly options: EChartsCoreOption = {
    xAxis: { type: "category", data: ["North", "South"] },
    yAxis: {},
    series: [{ type: "bar", data: [10, 20] }],
  };

  onClick(event: ECElementEvent): void {
    this.selected.set(event.name);
  }
}
```

## 13: What is the difference between the options input and the merge input?

`options` replaces the whole chart configuration. When it changes, the directive calls `setOption(options, true)`, where `true` means `notMerge`, so the old configuration is dropped. `merge` applies a partial update with `setOption(merge)`, and the default merge mode keeps everything that is not in the new object. Use `options` for structural changes and `merge` for data updates that should keep axes, legends, and the current zoom state.

## 14: How does the loading input work?

Set `[loading]` to `true` to show the ECharts loading animation, and to `false` to hide it. The directive calls `showLoading` or `hideLoading` on the instance. If the chart does not exist yet, the directive waits for the first instance and applies the state then. This is the simplest way to show a spinner while an HTTP request is in flight.

```html
<div echarts [options]="options()" [loading]="isLoading()" class="chart"></div>
```

## 15: How do you customize the loading overlay?

Use `[loadingType]` to pick an ECharts loading animation (the default is `default`), and `[loadingOpts]` to pass options such as text and colors. The object goes to `showLoading`. The defaults are text `loading`, a red-ish spinner color, and a semi-transparent white mask. Set them in the template when your app has its own loading style.

```html
<div
  echarts
  [options]="options()"
  [loading]="isLoading()"
  [loadingOpts]="{ text: 'Loading sales', maskColor: 'rgba(0, 0, 0, 0.4)' }"
  class="chart"
></div>
```

## 16: What does autoResize do, and what is its default?

`autoResize` defaults to `true`. When it is on, the directive observes the host element with a `ResizeObserver` and calls `chart.resize()` when the size changes. The observer runs outside the Angular zone, and resize calls are throttled to one every 100 ms with a trailing call. Set it to `false` when you resize the chart yourself, for example after a layout animation.

## 17: What can you put in initOpts?

`initOpts` is passed as the third argument to `echarts.init`. It accepts the ECharts init options: `renderer` (`'canvas'` or `'svg'`), `devicePixelRatio`, `width`, `height`, `locale`, and others. Pass a stable object so the directive does not get a new value on every change detection run. Changes to `initOpts` take effect when the chart is created, so a later change does not recreate it.

## 18: How do you set a theme with the theme input?

Bind `[theme]` to a registered theme name or to a theme object. A name must be registered with `echarts.registerTheme` first, and a theme object is applied directly. The value is read when the chart is created, and a later change recreates the chart (question 59).

```html
<div echarts [options]="options" [theme]="'dark'" class="chart"></div>
```

## 19: What does the optionsError output do?

`optionsError` emits an `Error` when `setOption` throws, which happens for example when an option object has a shape ECharts cannot use. The directive also calls `console.error` in that case. Listen to the output when you want to show a message or report the failure. Errors thrown while the chart is being created are not caught by this output.

## 20: Which ECharts events does ngx-echarts expose as outputs?

The directive exposes most ECharts events as outputs with a `chart` prefix. Examples are `chartClick`, `chartDblClick`, `chartMouseDown`, `chartMouseMove`, `chartMouseUp`, `chartMouseOver`, `chartMouseOut`, `chartGlobalOut`, `chartContextMenu`, `chartHighlight`, `chartDownplay`, `chartLegendSelectChanged`, `chartDataZoom`, `chartBrush`, `chartBrushEnd`, `chartRendered`, and `chartFinished`. The names follow the ECharts event names with a `chart` prefix and camel case. Check the directive type declaration for the full list in your version.

## 21: How do you register chart types so the directive can draw them?

ECharts ships every chart type, component and renderer as a separate module. You register the ones you use with `echarts.use`, and the bundler drops the rest. Register them once, in a file that runs before any chart is created, and then pass the namespace to `provideEchartsCore`.

```ts
// echarts.config.ts
import * as echarts from "echarts/core";
import { LineChart } from "echarts/charts";
import {
  GridComponent,
  LegendComponent,
  TooltipComponent,
} from "echarts/components";
import { CanvasRenderer } from "echarts/renderers";

echarts.use([
  LineChart,
  GridComponent,
  LegendComponent,
  TooltipComponent,
  CanvasRenderer,
]);

export { echarts };
```

## 22: Why must echarts.use run before a chart is created?

ECharts looks up the registered series types and components when it builds the option. If a series type is not registered, the chart throws an error or draws nothing for that series. Calling `use` at module load time, as in question 21, guarantees that the registration happens before any component's `ngAfterViewInit` runs. Keep the call out of component constructors, because those run once per component instance.

## 23: How do you call resize() on the chart from a parent component?

Add a template reference to the directive with `#chart="echarts"`. Then call `resize()` on the directive instance through a `viewChild`. This is useful when a parent animates a container and you want to resize after the animation ends.

```ts
import { Component, viewChild } from "@angular/core";
import { NgxEchartsDirective } from "ngx-echarts";

@Component({
  selector: "app-panel",
  imports: [NgxEchartsDirective],
  template: `<div
    echarts
    #chart
    [options]="options"
    [autoResize]="false"
    class="chart"
  ></div>`,
})
export class PanelComponent {
  readonly chartRef = viewChild.required<NgxEchartsDirective>("chart");
  readonly options = {};

  onPanelOpened(): void {
    this.chartRef().resize();
  }
}
```

## 24: How do you get the native ECharts instance?

Listen to `chartInit` (question 11), or call `getInstanceByDom` from `echarts/core` with the host element. `getInstanceByDom` returns the instance for a DOM node, or `undefined` if no chart is attached. Both approaches give you the full ECharts API, such as `dispatchAction`, `getDataURL`, and `getOption`.

## 25: What happens to the chart when the component is destroyed?

The directive's `ngOnDestroy` stops the resize observer, unsubscribes its internal streams, clears the pending init timer, and disposes the ECharts instance. You do not need to call `dispose` yourself. Listeners you attach to the instance in `chartInit` are removed when the chart is disposed, but subscriptions you hold in your own services are not.

## 26: How do you use ngx-echarts in an NgModule-based app?

Import `NgxEchartsModule.forRoot({ echarts })` once, in the root module, and it registers the config and the directive. The root call is what provides the configuration. Then each module that displays a chart imports the directive through the module. The example below uses the full ECharts namespace, which is simple but includes every chart type.

```ts
import { NgModule } from "@angular/core";
import { BrowserModule } from "@angular/platform-browser";
import { NgxEchartsModule } from "ngx-echarts";
import * as echarts from "echarts";
import { AppComponent } from "./app.component";

@NgModule({
  declarations: [AppComponent],
  imports: [BrowserModule, NgxEchartsModule.forRoot({ echarts })],
  bootstrap: [AppComponent],
})
export class AppModule {}
```

## 27: What does NgxEchartsModule.forChild do?

`forChild` returns a `ModuleWithProviders` that only references `NgxEchartsModule`. It does not add a second config provider. Feature modules can import `NgxEchartsModule.forChild()` to get the directive without repeating the setup. Only the root module should call `forRoot`.

## 28: What is the difference between EChartsCoreOption and EChartsOption?

`EChartsCoreOption` is the loose option type exported by `echarts/core`. It accepts any valid option and does not check which series types are registered. `EChartsOption` is a composed type that you build from the modules you registered, so TypeScript rejects a series type you did not import. For most components the loose type is enough, and the composed type is useful in large codebases where you want the compiler to catch missing registrations.

## 29: How do you bind chart options from a signal?

Store the options in a `computed` signal and bind the signal's value in the template. The directive reads the input whenever Angular updates it, so the chart updates when the underlying signals change. Keep the computed value pure, meaning it only derives the option object from other signals.

```ts
import { Component, computed, signal } from "@angular/core";
import { NgxEchartsDirective } from "ngx-echarts";
import type { EChartsCoreOption } from "echarts/core";

@Component({
  selector: "app-stock-chart",
  imports: [NgxEchartsDirective],
  template: `<div echarts [options]="options()" class="chart"></div>`,
  styles: [
    `
      .chart {
        height: 280px;
      }
    `,
  ],
})
export class StockChartComponent {
  readonly prices = signal<number[]>([10, 12, 9, 14]);
  readonly options = computed<EChartsCoreOption>(() => ({
    xAxis: { type: "category", data: this.prices().map((_, i) => `T${i + 1}`) },
    yAxis: { type: "value" },
    series: [{ type: "line", data: this.prices() }],
  }));
}
```

## 30: When does ngx-echarts create the chart instance?

The chart is created after the view initializes and the options are set. `ngAfterViewInit` schedules `initChart` with `setTimeout`, and `initChart` creates the instance only when `options` has a value. If options stay empty, no instance is created, and `chartInit` does not fire. This means you can render the directive before data arrives without creating a blank chart, as long as options is empty until the data is ready.

## 31: What happens when options change after the chart exists?

The directive keeps the same chart instance and calls `setOption(options, true)`. With `notMerge` set to `true`, ECharts replaces the previous configuration. The instance, its DOM node, and any listeners you attached through `chartInit` survive. Only a theme change or `refreshChart()` disposes and recreates the chart.

## 32: How do you make a chart fill its parent in a flex layout?

Give the host a flex child role and a minimum height, and set the chart host to `height: 100%`. The directive reads the computed height when it creates the chart, so the parent must have a real height before that point. A `min-height` on the host avoids the 400 px fallback in flexbox layouts where the height is zero during the first render.

```css
.card {
  display: flex;
  flex-direction: column;
  height: 420px;
}

.card .chart {
  flex: 1 1 auto;
  min-height: 240px;
}
```

## 33: What happens if the chart initializes inside a hidden container?

ECharts measures the container when it creates the instance. If the container has `display: none`, the measured size is zero, and the directive applies its 400 px fallback height. The chart then draws at the wrong size or looks blank in some cases. Render the chart after the container is visible, use `@if` to delay the directive, or call `resize()` once the container becomes visible (question 23).

## 34: How do you switch the renderer to SVG?

Pass `renderer: 'svg'` in `initOpts`. SVG output is sharp at any zoom level and is easier to export as vector graphics, but it is slower than canvas with large datasets. Canvas is the default. Set the renderer once, because a change is applied only when the chart is created.

```html
<div
  echarts
  [options]="options"
  [initOpts]="{ renderer: 'svg' }"
  class="chart"
></div>
```

## 35: How do you set devicePixelRatio for the chart?

Pass `devicePixelRatio` in `initOpts`. ECharts uses the value to scale the canvas, so sharper output on high-density screens needs the browser ratio, and a lower value can save memory on big charts. Set it only when you have a reason, because the default matches the window.

```html
<div
  echarts
  [options]="options"
  [initOpts]="{ devicePixelRatio: 1 }"
  class="chart"
></div>
```

## 36: Why does ngx-echarts require a ResizeObserver?

The directive checks `window.ResizeObserver` in `ngOnInit`, and it throws `please install a polyfill for ResizeObserver` if the API is missing. Current browsers all support it, so the check only matters for old environments and some test setups. Add a polyfill in those cases, or switch off the resize observer with `[autoResize]="false"` and resize manually.

## 37: How do you listen to legend toggles?

Bind `chartLegendSelectChanged`. The payload comes from ECharts' `legendselectchanged` event and includes the name of the toggled series and the current `selected` map. Use it to sync a filter with the chart legend, for example to hide a table column that corresponds to a toggled series.

```html
<div
  echarts
  [options]="options"
  (chartLegendSelectChanged)="onLegend($event)"
  class="chart"
></div>
```

## 38: How do you listen to zoom changes?

Bind `chartDataZoom`. ECharts emits the `datazoom` event when the user changes the range with a slider, the mouse wheel, or a pinch gesture. The payload contains the new range, either directly or in a `batch` array, depending on the zoom component. Store the range in a signal so the rest of the page can follow the zoom.

```html
<div
  echarts
  [options]="options"
  (chartDataZoom)="onZoom($event)"
  class="chart"
></div>
```

## 39: What does the ECElementEvent payload contain?

`ECElementEvent` describes an event on a chart element, such as a bar, a point or a legend item. Its useful fields include `componentType`, `seriesType`, `seriesIndex`, `seriesName`, `name`, `dataIndex`, `data`, and `value`. The fields come from ECharts' `CallbackDataParams` type. `dataIndex` points to the item in the series data, which helps when you map a click back to your own model.

```ts
import type { ECElementEvent } from "echarts/core";
import { signal } from "@angular/core";

export class Example {
  private readonly selectedIndex = signal(-1);

  onChartClick(event: ECElementEvent): void {
    if (event.componentType === "series") {
      this.selectedIndex.set(event.dataIndex);
    }
  }
}
```

## 40: How do you read the clicked value directly in the template?

Use the `$event` object in the event binding. This avoids a handler method for simple cases. Keep the template expression small, because it runs on every click. Move anything larger into a component method so it is easy to test.

```html
<div
  echarts
  [options]="options"
  (chartClick)="lastClick.set($event.name)"
  class="chart"
></div>
```

## 41: How do you pass a theme object instead of a theme name?

Pass the theme object as the value of `[theme]`, or register it globally with `echarts.registerTheme` and then refer to it by name. An object works well when the theme depends on component values, such as a brand color that comes from a settings signal. Changing the object causes the directive to recreate the chart (question 59).

```ts
readonly brandTheme = {
  color: ['#0b7285', '#f08c00', '#5c940d'],
  backgroundColor: 'transparent',
};
```

```html
<div echarts [options]="options" [theme]="brandTheme" class="chart"></div>
```

## 42: How do you lazy load the ECharts library through config?

Set `echarts` to a function that returns a dynamic import. The directive calls the function in `createChart` and waits for the promise, so the ECharts bundle loads only when a chart is created. Use this for pages where charts are not always visible.

```ts
import { provideEchartsCore } from "ngx-echarts";

export const appConfig = {
  providers: [
    provideEchartsCore({
      echarts: () => import("echarts"),
    }),
  ],
};
```

## 43: How do you use the theme files that ship with ECharts?

ECharts ships theme files under `echarts/theme`, such as `dark.js` and `macarons.js`. Those files are UMD builds that call `registerTheme` on an `echarts` object. The README shows the import `echarts/theme/macarons.js` for the treeshaking setup. Check the import in your build, because the UMD wrapper can resolve the wrong `echarts` module in ESM bundles. If the import is unreliable, copy the theme object into your code and call `echarts.registerTheme` yourself.

## 44: What does the chartRendered output mean?

`chartRendered` fires after ECharts has painted a frame, and `chartFinished` fires after the rendering and animations finish. Use `chartRendered` when you need to measure or position overlays after paint, and `chartFinished` when you need to wait until animations are done, for example before taking an image of the chart.

## 45: What is the difference between chartClick and chartMouseDown?

`chartClick` fires after a complete click (a press and release on the same element). `chartMouseDown` fires on the press, before the release, so it can react to drags that start on a bar or point. Choose `chartClick` for selection and `chartMouseDown` for drag-start logic.

## 46: How do you show a chart inside a lazy-loaded route?

Put the directive in the routed component, as you would anywhere else. The directive creates the chart after its own view initializes, so it does not need anything special from the router. Register chart types once in the shared config file (question 21), not in a route-specific file. Otherwise a second route that uses a new series type can fail with an unregistered type error that only shows up after navigation.

## 47: How do you size a chart with a Tailwind or utility class?

Apply the height utility to the host element. Keep the class on the element that has the `echarts` directive, not on a wrapper, so the computed height used by the directive is the same as the one you set. Tailwind classes such as `h-80` (20rem) and `h-[360px]` work the same way as plain CSS.

```html
<div echarts [options]="options" class="h-80 w-full"></div>
```

## 48: How do you put a chart inside an Angular Material card?

Put the directive in the card's content and give the host a height. Material cards use flex layouts, so use the same flex rules as question 32. A common mistake is to put a height on the card and not on the chart, which makes the chart collapse to the fallback height in some layouts.

```html
<mat-card>
  <mat-card-header><mat-card-title>Revenue</mat-card-title></mat-card-header>
  <mat-card-content>
    <div echarts [options]="options()" class="revenue-chart"></div>
  </mat-card-content>
</mat-card>
```

## 49: How do you set the options on a chart that is in a tab?

Create the chart only when the tab is active, with `@if` on the tab content. This avoids a zero-size container (question 33). When the tab opens, the directive creates the chart with the right size. Keep the data in a service or a parent signal so the chart shows the current data when it is first created.

```html
@if (activeTab() === 'revenue') {
<div echarts [options]="revenueOptions()" class="chart"></div>
}
```

## 50: How does the directive handle an options value that is null or undefined?

When `options` is falsy, `onOptionsChange` returns early and the chart is not created. Later, when the value becomes truthy, the directive creates the chart and applies the options. This is the mechanism behind the empty-state pattern: use `null` before data arrives, and the chart appears once the data is ready. Use `[loading]` if you want a spinner in the same place.

# Moderate Questions (51-100)

## 51: How do you load ECharts only on the page that needs it?

Wrap the chart in `@defer`. The deferred block loads its dependencies when the block triggers, and the chart code is kept out of the main bundle. Combine `@defer` with `provideEchartsCore({ echarts: () => import('echarts') })` (question 42) if the ECharts library itself should load late. Put `@placeholder` in the same size as the chart so the page does not shift when the chart appears.

```html
@defer (on viewport) {
<div echarts [options]="options()" class="chart"></div>
} @placeholder (minimum 300ms) {
<div class="chart chart-placeholder"></div>
}
```

## 52: How do you update one series without resending the whole option?

Bind the `merge` input with a partial option. The directive calls `setOption(merge)` with the default merge mode, so ECharts updates only the keys you send. The series is matched by index, or by `id` when the series has one. Give series an `id` when the order can change, so the update goes to the right series.

```ts
import type { EChartsCoreOption } from "echarts/core";
import { computed, signal } from "@angular/core";

export class Example {
  private readonly revenue = signal<number[]>([]);

  readonly merge = computed<EChartsCoreOption>(() => ({
    series: [{ id: "revenue", data: this.revenue() }],
  }));
}
```

```html
<div echarts [options]="options" [merge]="merge()" class="chart"></div>
```

## 53: What does a merge update do to axes and legends?

A merge keeps the parts of the option that are not in the merge object, so axes, legend, tooltip and series you did not send stay as they were. This is what you want for data refreshes. The risk is that a value left out of the merge stays stale. For example, if the x-axis categories change and the new `merge` does not include them, the bars show new values against the old labels. Send the axis data together with the series data in that case, or switch to `options` for the change.

## 54: When should you use options instead of merge?

Use `options` for changes to the structure of the chart: a different chart type, a new number of series, a new axis type, or a new legend. Use `merge` for data updates that keep the structure. `options` resets the whole configuration with `notMerge` set to `true`, which also resets the zoom range and the current legend selection, so a data refresh through `options` can drop the user's zoom.

## 55: How do you animate between two datasets?

Set `animationDurationUpdate` in the option, and ECharts animates the change from the old values to the new ones when you use `merge`. Use `animationEasingUpdate` to change the curve. The duration applies to updates only, so the first render keeps its own animation setting.

```ts
readonly options: EChartsCoreOption = {
  animationDurationUpdate: 600,
  animationEasingUpdate: 'cubicOut',
  xAxis: { type: 'category' },
  yAxis: { type: 'value' },
  series: [{ type: 'bar', id: 'sales', data: [] }],
};
```

## 56: How do you turn off animation for large or frequent updates?

Set `animation: false` in the option to turn off all animation, or set only `animationDurationUpdate: 0` to keep the first render animated and skip the animation on updates. Frequent updates with animation can queue up and make the page feel slow. Turn updates off for live streams and keep them for dashboards where the user sees a change once.

## 57: How do you push live data to a line chart without rebuilding the option?

Use `merge` with a new series data array for small datasets. For large datasets, you can call `appendData` on the chart instance from `chartInit`. ECharts offers `appendData` for series that use `large: true`, which adds points without resending the whole array. Trim the array to a fixed window on the Angular side so memory stays flat.

```ts
import type { ECharts } from "echarts/core";

export class Example {
  private chart?: ECharts;

  onInit(chart: ECharts): void {
    this.chart = chart;
  }

  push(points: [string, number][]): void {
    this.chart?.appendData({ seriesIndex: 0, data: points });
  }
}
```

## 58: How do you limit updates when a stream sends data many times per second?

Do not bind each message directly to `[merge]`. Batch the data and apply it at a fixed rate, either with `requestAnimationFrame` or with an RxJS `auditTime(100)` on the stream. The directive calls `setOption` on every merge, so the cost grows with the message rate. Batching keeps the chart responsive and lowers the number of renders.

```ts
import { Subject, auditTime } from "rxjs";
import { takeUntilDestroyed } from "@angular/core/rxjs-interop";
import { inject, Injectable } from "@angular/core";

@Injectable({ providedIn: "root" })
export class LiveSeries {
  readonly incoming$ = new Subject<number>();
  readonly batched$ = this.incoming$.pipe(auditTime(100));
}
```

## 59: Why does a theme change recreate the chart?

The directive watches the `theme` input and calls `refreshChart` when it changes. `refreshChart` disposes the instance and calls `init` again, because ECharts sets the theme at creation time. Any listeners you attached through `chartInit` are lost with the old instance, so attach them again in the new `chartInit` event. Change the theme only when the user switches mode, not on every data update.

## 60: How do you register a custom theme and use it across charts?

Call `echarts.registerTheme` once, in the same file as `echarts.use`, and refer to the theme by name. Every chart in the app then uses the same palette, and you can change the name in one place. Use the name in `[theme]` or in the global config's `theme` field.

```ts
// echarts.config.ts
import * as echarts from "echarts/core";

echarts.registerTheme("brand", {
  color: ["#0b7285", "#f08c00", "#5c940d"],
  backgroundColor: "transparent",
});

export { echarts };
```

```ts
provideEchartsCore({ echarts, theme: "brand" });
```

## 61: How do you switch between light and dark mode without recreating the chart?

Keep the theme constant and switch the colors in the options. A theme change recreates the chart (question 59), while an options change keeps the instance. Compute the options from a signal that holds the mode, and use `merge` for color-only updates. Store the colors in a palette object and pick one by mode.

```ts
readonly isDark = signal(false);
readonly options = computed<EChartsCoreOption>(() => ({
  backgroundColor: this.isDark() ? '#1b1f23' : '#ffffff',
  textStyle: { color: this.isDark() ? '#e6e6e6' : '#222' },
  xAxis: { type: 'category', data: ['A', 'B', 'C'] },
  yAxis: { type: 'value' },
  series: [{ type: 'bar', data: [3, 5, 2] }],
}));
```

## 62: How do you read CSS variables into chart colors?

ECharts does not read CSS custom properties. Read the value with `getComputedStyle` in the browser and put the result into the options. Do this inside a method that runs after the theme changes, because the values are only known after the new CSS is applied. Guard the call for the browser, since `getComputedStyle` does not exist on the server.

```ts
import { inject, PLATFORM_ID } from "@angular/core";
import { isPlatformBrowser } from "@angular/common";

export class Example {
  private readonly platformId = inject(PLATFORM_ID);

  brandColor(): string {
    if (!isPlatformBrowser(this.platformId)) {
      return "#0b7285";
    }
    return (
      getComputedStyle(document.documentElement)
        .getPropertyValue("--brand-color")
        .trim() || "#0b7285"
    );
  }
}
```

## 63: How do you call refreshChart() after a container change?

Call `refreshChart()` through the directive reference when the container is rebuilt in a way that resize does not handle, for example when the chart moved to a different host. `refreshChart` disposes the instance and creates it again, so it is more expensive than `resize()`. Use `resize()` for size changes and `refreshChart()` only for structural changes to the host.

## 64: Why do mouse events slow down an app that binds chartMouseMove?

Each output subscription runs the handler inside `ngZone.run`, so every mouse move triggers change detection for the whole app. A binding to `chartMouseMove` or `chartMouseOver` can make dragging feel sluggish. Only bind the outputs you need. For high-frequency events, subscribe with `chart.on` from `chartInit`, which runs outside the zone if you call it inside `runOutsideAngular`, and update a signal only when the value really changes.

## 65: How do you attach your own ECharts listener from chartInit?

Store the instance from `chartInit` and call `chart.on(eventName, handler)`. Use this for events that ngx-echarts does not expose, or when you need to run the handler outside Angular. Remove the handler with `chart.off` when it is no longer needed, although the chart's own dispose also clears it.

```ts
import type { ECharts } from "echarts/core";
import { NgZone, inject } from "@angular/core";

export class Example {
  private lastHoverIndex = -1;

  private readonly zone = inject(NgZone);

  onChartInit(chart: ECharts): void {
    this.zone.runOutsideAngular(() => {
      chart.on("mousemove", (params) => {
        // Handle without triggering change detection
        this.lastHoverIndex = params.dataIndex ?? -1;
      });
    });
  }
}
```

## 66: How do you link multiple charts so zoom and tooltips stay in sync?

Set the same `group` value on each chart, then call `echarts.connect(groupName)` once. ECharts then shares tooltips, axis pointers and zoom across the charts. The group is set on the instance, so set it in `chartInit`. Call `echarts.disconnect` when the charts are no longer related, for example when a dashboard is torn down.

```ts
import * as echarts from "echarts/core";
import type { ECharts } from "echarts/core";

export class Example {
  onChartInit(chart: ECharts): void {
    chart.group = "dashboard";
    echarts.connect("dashboard");
  }
}
```

## 67: How do you highlight a point from a table row?

Call `dispatchAction` on the instance from `chartInit`. Use the `highlight` action with `seriesIndex` and `dataIndex`, and call `downplay` when the row loses focus. This keeps the chart and the table in sync without changing the options.

```ts
this.chart?.dispatchAction({
  type: "highlight",
  seriesIndex: 0,
  dataIndex: row,
});
this.chart?.dispatchAction({
  type: "downplay",
  seriesIndex: 0,
  dataIndex: previousRow,
});
```

## 68: How do you show a tooltip at a point from outside the chart?

Dispatch `showTip` on the instance with the series and data index. This is useful for a sync with a list or a slider. Call `hideTip` to remove it. The action does not change the option, so it does not affect the data.

```ts
this.chart?.dispatchAction({ type: "showTip", seriesIndex: 0, dataIndex: 3 });
this.chart?.dispatchAction({ type: "hideTip" });
```

## 69: How do you write a reusable chart component around ngx-echarts?

Wrap the directive in your own component, take a typed `options` input, and expose the events you need as outputs. Keep the wrapper small: it should only handle sizing, loading and theme wiring. This keeps chart config in one place and lets pages supply data without knowing ECharts.

```ts
import {
  ChangeDetectionStrategy,
  Component,
  input,
  output,
} from "@angular/core";
import { NgxEchartsDirective } from "ngx-echarts";
import type { ECElementEvent, EChartsCoreOption } from "echarts/core";

@Component({
  selector: "app-chart",
  imports: [NgxEchartsDirective],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div
      echarts
      [options]="options()"
      [loading]="loading()"
      (chartClick)="pointClick.emit($event)"
      class="chart"
    ></div>
  `,
  styles: [
    `
      :host {
        display: block;
        height: 100%;
      }
      .chart {
        height: 100%;
      }
    `,
  ],
})
export class ChartComponent {
  readonly options = input.required<EChartsCoreOption>();
  readonly loading = input(false);
  readonly pointClick = output<ECElementEvent>();
}
```

## 70: How do you use an OnPush component with ngx-echarts?

The directive's inputs are signals, so Angular updates them when the bound value changes, and OnPush does not block that update. The chart updates when you pass a new options object or a new signal value. Mutating the same object does not trigger a change, so create a new object (or use `computed`) for each update. Events still run through the directive regardless of the strategy.

## 71: How do you format numbers in tooltips using the app locale?

Use `Intl.NumberFormat` inside the formatter, and get the locale from the `LOCALE_ID` token. Angular pipes such as `DecimalPipe` are methods on the Angular side and are not available inside an ECharts formatter callback, so use the plain `Intl` API. Build the formatter in a method so the locale is passed in once.

```ts
import { inject, LOCALE_ID } from "@angular/core";

export class Example {
  private readonly locale = inject(LOCALE_ID);

  money(value: number): string {
    return new Intl.NumberFormat(this.locale, {
      style: "currency",
      currency: "EUR",
    }).format(value);
  }
}
```

## 72: How do you use ECharts built-in locale text?

Register the locale with `echarts.registerLocale` and set `locale` in the init options or in the option. ECharts ships language packs in its `i18n` folder. The ngx-echarts README shows registering a locale such as `langCZ` before the chart is created, using the legacy `echarts/lib/i18n/...` path. Check the path against the package you install, and register the locale in the shared config file.

## 73: How do you make an ECharts chart accessible?

Turn on the `aria` option, which asks ECharts to generate a text description of each series for screen readers. Give the host element `role="img"` and an `aria-label` that states the main finding, and provide the same numbers in a table or a list nearby. Canvas content is not read by screen readers, so the text around the chart carries the meaning.

```html
<div
  echarts
  [options]="options()"
  role="img"
  aria-label="Monthly revenue rose from 120 to 310 thousand between January and June"
  class="chart"
></div>
<table class="visually-hidden">
  <!-- same values as the chart -->
</table>
```

## 74: How do you export a chart as a PNG?

Call `getDataURL` on the instance from `chartInit`. It returns a data URL that you can download with an anchor element. Pass `pixelRatio` for a sharper image, and `backgroundColor` if the chart background is transparent. Wait for `chartFinished` before exporting so the animation is complete.

```ts
import type { ECharts } from "echarts/core";

export class Example {
  exportPng(chart: ECharts, fileName: string): void {
    const url = chart.getDataURL({
      type: "png",
      pixelRatio: 2,
      backgroundColor: "#ffffff",
    });
    const link = document.createElement("a");
    link.href = url;
    link.download = `${fileName}.png`;
    link.click();
  }
}
```

## 75: How do you use the directive with a reactive form control?

Bind the options to a value that comes from the form control's `valueChanges` signal, for example with `toSignal`. Use the value to compute the option, and keep the form as the source of truth. Do not write chart events back into the form without a clear reason, because each write triggers a value update and can loop back into the chart.

```ts
import { toSignal } from "@angular/core/rxjs-interop";
import { FormControl } from "@angular/forms";
import { computed } from "@angular/core";

export class Example {
  readonly range = new FormControl<"week" | "month">("week", {
    nonNullable: true,
  });
  readonly rangeValue = toSignal(this.range.valueChanges, {
    initialValue: "week",
  });
}
```

## 76: How do you keep a chart sized correctly when a sidebar animates open?

`autoResize` reacts to every size change during the animation, and resize calls are throttled, so the chart redraws several times while the sidebar moves. That is correct but costs CPU on a large chart. Set `[autoResize]="false"`, listen for `transitionend` on the container, and call `resize()` once. The chart then redraws one time, at the final size.

```html
<div
  class="layout"
  [class.collapsed]="collapsed()"
  (transitionend)="chart.resize()"
>
  <aside class="sidebar"></aside>
  <div
    echarts
    #chart="echarts"
    [options]="options()"
    [autoResize]="false"
    class="chart"
  ></div>
</div>
```

## 77: How do you check that a chart received the options you expect?

Read the options from the component and assert on them in the test. This is faster and more stable than reading the rendered canvas. The directive is not needed for this check, because the options are plain objects on the component. Use a real rendering test only when the option logic itself is what you need to verify.

## 78: How do you unit test a component that contains ngx-echarts?

Provide a fake `echarts` namespace through `NGX_ECHARTS_CONFIG`. The directive calls `init` on whatever you provide, so a stub with a `init` method returns a fake chart object that records calls. This avoids canvas in jsdom or a headless browser, which often lacks the APIs ECharts uses.

```ts
import { TestBed } from "@angular/core/testing";
import { NGX_ECHARTS_CONFIG } from "ngx-echarts";

import { vi } from "vitest";

const fakeChart = {
  setOption: vi.fn(),
  showLoading: vi.fn(),
  hideLoading: vi.fn(),
  resize: vi.fn(),
  dispose: vi.fn(),
  isDisposed: () => false,
  on: vi.fn(),
  off: vi.fn(),
};

TestBed.configureTestingModule({
  providers: [
    {
      provide: NGX_ECHARTS_CONFIG,
      useValue: { echarts: { init: () => fakeChart } },
    },
  ],
});
```

## 79: Why does the directive fail in jsdom, and how do you fix it?

Two things are usually missing in jsdom. `window.ResizeObserver` does not exist, so `ngOnInit` throws, and ECharts needs canvas or SVG APIs that jsdom does not provide. Stub the observer with an empty class in the test setup, and replace ECharts with a fake through the config token (question 78). Keep one or two browser tests for the real rendering path.

```ts
// test-setup.ts
class ResizeObserverStub {
  observe(): void {}
  unobserve(): void {}
  disconnect(): void {}
}

(globalThis as { ResizeObserver?: unknown }).ResizeObserver ??=
  ResizeObserverStub;
```

## 80: How do you wait for the chart to initialize in a test?

The directive creates the chart inside a `setTimeout` scheduled from `ngAfterViewInit`. In a `fakeAsync` test, call `fixture.detectChanges()` and then `tick()` so the timer runs. Without the tick, the fake chart is never created and the assertions see no calls.

```ts
import { fakeAsync, tick, TestBed } from "@angular/core/testing";
import { expect, it } from "vitest";
import { SalesChartComponent } from "./sales-chart.component";
// fakeChart is the stub from question 78

it("applies options after init", fakeAsync(() => {
  const fixture = TestBed.createComponent(SalesChartComponent);
  fixture.detectChanges();
  tick();
  expect(fakeChart.setOption).toHaveBeenCalled();
}));
```

## 81: How do you trigger a chart event in a test?

Capture the handler the directive registered with `chart.on` in the fake, then call it with a payload. The directive wraps the event in `ngZone.run`, so the output fires as it would in the browser. Assert on the component's state after the call.

```ts
const handler = fakeChart.on.mock.calls.find(([name]) => name === "click")?.[1];
handler?.({ componentType: "series", dataIndex: 2, name: "March" });
fixture.detectChanges();
```

## 82: How do you test that the loading state is shown?

Set the `loading` input to `true`, then check that the fake chart received `showLoading`. Remember that before the chart exists, the directive waits for the first instance, so run `tick()` once after the first render to let the chart be created before you assert.

## 83: How do you show an empty state when the data array is empty?

Compute the options as `null` when the data is empty, and show a message element with `@else`. The directive does not create a chart for falsy options (question 50), so the empty state does not leave a blank chart behind. Test both branches, because a missing `@else` is an easy mistake to miss.

```html
@if (options()) {
<div echarts [options]="options()" class="chart"></div>
} @else {
<p class="empty">No sales in this period.</p>
}
```

## 84: How do you handle an HTTP error when the chart data comes from a request?

Convert the request to a signal with `toSignal`, and handle the error state in the computed options. Show an error message in the template and keep the chart out of the DOM while it is failing. Do not pass an error object into `options`, because the directive will try to render it.

```ts
import { toSignal } from "@angular/core/rxjs-interop";
import { catchError, map, of, startWith } from "rxjs";
import { inject } from "@angular/core";
import { HttpClient } from "@angular/common/http";

export class Example {
  private readonly http = inject(HttpClient);

  readonly state = toSignal(
    this.http.get<number[]>("/api/sales").pipe(
      map((values) => ({ status: "ok" as const, values })),
      catchError(() =>
        of({ status: "error" as const, values: [] as number[] }),
      ),
      startWith({ status: "loading" as const, values: [] as number[] }),
    ),
  );
}
```

## 85: How do you respond to optionsError in a template?

Bind `(optionsError)` and store the message in a signal. Show the message next to the chart. The error comes from `setOption` only, so it is a sign that the option shape is wrong for the registered modules, for example a series type that you did not register with `echarts.use`.

```html
<div
  echarts
  [options]="options()"
  (optionsError)="error.set($event.message)"
  class="chart"
></div>
@if (error()) {
<p role="alert">The chart could not be drawn: {{ error() }}</p>
}
```

## 86: How do you build an option type that matches the registered modules?

Use `ComposeOption` from `echarts/core` with the series and component option types you registered. TypeScript then rejects options that use a series or component you did not import, which catches a missing `echarts.use` call at compile time. Export the type from the same file as the registration so the two stay together.

```ts
import type { ComposeOption } from "echarts/core";
import type { BarSeriesOption, LineSeriesOption } from "echarts/charts";
import type {
  GridComponentOption,
  TooltipComponentOption,
} from "echarts/components";

export type AppChartOption = ComposeOption<
  | BarSeriesOption
  | LineSeriesOption
  | GridComponentOption
  | TooltipComponentOption
>;
```

## 87: How do you check which ECharts modules end up in the bundle?

Build the app in production mode and run a bundle analyzer, such as `source-map-explorer` on the output maps or the bundler's own visualizer. Look for the chart and component names you expect. If the full `echarts` namespace shows up, something imports it directly, often a `import * as echarts from 'echarts'` in a file you did not expect.

## 88: How do you keep ECharts out of the shared chunk when only one route uses it?

Put `provideEchartsCore` in the lazy route's `providers`, and import the ECharts namespace only from files used by that route. Lazy routes get their own environment injector, so the token is provided only for that part of the app. The root app then does not need the ECharts bundle at startup.

```ts
import type { Routes } from "@angular/router";
import { provideEchartsCore } from "ngx-echarts";

export const routes: Routes = [
  {
    path: "reports",
    providers: [provideEchartsCore({ echarts: () => import("echarts") })],
    loadComponent: () =>
      import("./reports/reports.component").then((m) => m.ReportsComponent),
  },
];
```

## 89: How do you use a different theme for one route?

Provide `provideEchartsCore` with a different theme on that route. Route providers override the root value for the routed components, so the same directive draws the report charts with the report theme and the rest of the app keeps its default. The config must include the `echarts` namespace again, because the object replaces the root value.

```ts
{
  path: 'finance',
  providers: [provideEchartsCore({ echarts, theme: 'finance' })],
  loadComponent: () => import('./finance/finance.component').then((m) => m.FinanceComponent),
}
```

## 90: How do you format axis labels that are dates?

Format the labels in the option with a callback, or pre-format the category values before you build the option. Use `Intl.DateTimeFormat` for the locale. Angular's `DatePipe` is a template pipe and is not available in an ECharts formatter, so do the formatting in TypeScript. Pre-formatting is simpler when the labels are fixed for the chart's whole life.

```ts
const dateFormat = new Intl.DateTimeFormat('en-GB', { day: '2-digit', month: 'short' });

readonly options = computed<EChartsCoreOption>(() => ({
  xAxis: {
    type: 'category',
    data: this.dates().map((d) => dateFormat.format(d)),
  },
  yAxis: { type: 'value' },
  series: [{ type: 'line', data: this.values() }],
}));
```

## 91: How do you escape user text in a tooltip formatter?

ECharts builds tooltips from HTML strings, and it inserts them into the DOM. Any name or label that comes from user data must be escaped before it goes into the HTML, or a crafted name can run script. Angular's sanitizer does not see the strings that ECharts inserts, so escaping is your job. Escape the five HTML characters in a small helper, and use it in every formatter that builds HTML.

```ts
export function escapeHtml(value: string): string {
  return value
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;")
    .replace(/'/g, "&#39;");
}

// In an option:
// tooltip: { formatter: (p) => `${escapeHtml(p.name)}: ${p.value}` }
```

## 92: How do you validate chart data from the server before drawing it?

Parse the response with a schema, such as Zod, at the service boundary, and build the option only from validated data. Invalid input then fails in one place, and the chart never receives values it cannot draw. This also prevents a server field that holds a string from silently turning into a broken series.

```ts
import { z } from "zod";

const SalesPoint = z.object({ month: z.string(), total: z.number() });
const SalesResponse = z.array(SalesPoint);

export type SalesPoint = z.infer<typeof SalesPoint>;

export function parseSales(raw: unknown): SalesPoint[] {
  return SalesResponse.parse(raw);
}
```

## 93: How do you know which echarts version a given ngx-echarts release supports?

Check the `peerDependencies` field of the installed package, or run `npm view ngx-echarts@<version> peerDependencies`. ngx-echarts 22.0.0 lists `echarts` as `>=5.0.0`, so the peer range is open-ended, and you should test the combination you deploy. Pin both packages in the lockfile and upgrade them together after you read their release notes.

## 94: How do you move from ngx-echarts v4 to a current version?

v4 used `NgxEchartsCoreModule` and the `echarts` namespace set up in the module. The README's upgrade note says to import `echarts` and provide it through `NgxEchartsModule.forRoot({ echarts })`, and that `NgxEchartsCoreModule` is removed. In a standalone app, replace the module with `provideEchartsCore`. Then run the tests, because some input names and event payloads are easy to miss.

## 95: How do you decide between a directive and a service that creates the chart?

Use the directive for most charts, because the lifecycle, resizing and events are already handled. Write your own service only when you need to control the instance across components, for example to keep one chart alive while the user navigates between views. A service that owns the instance must dispose it itself, so it is easy to leak memory when the owner is gone.

## 96: What do you check before you ship a chart page to production?

Check the height of the host in the real layout, the loading state with a slow network, the empty state, the error state, and a resize of the window. Also check the keyboard path to the data, the tooltip text for escaping, and the bundle size of the route. Run the page in the production build, because some issues show up only after minification.

## 97: How do you keep chart colors consistent with a design system?

Export the palette from the design tokens file and use it in one place, either as a registered ECharts theme or as an options helper. Pass the same colors to chart series, legends and tooltips, so the chart and the rest of the UI match. Changing the palette then needs one edit, not one per chart.

## 98: How do you pick the right container element for the directive?

Use a `div` with a class that sets the width and height. Avoid putting the directive on a `canvas` or an element with `display: inline`, because the computed size is then unreliable. Use `display: block` or a flex child, and give the element a height the browser can compute before the chart is created.

## 99: When should you choose ngx-echarts over other Angular chart libraries?

Choose ngx-echarts when you need ECharts features such as large datasets, many chart types, brush and data zoom, geo maps, or custom series, and you are happy to use the ECharts option format. If you want a small set of common charts with a simpler API, a library like ng2-charts (Chart.js) or ngx-charts can be enough. Compare the bundle size, the feature set, and the team's familiarity with the option format before you decide.

## 100: What are the main trade-offs of ngx-echarts compared with a native ECharts wrapper?

The directive saves you the lifecycle code, provides outputs for events, and handles resize and theme changes. The cost is one more dependency, a layer between you and the ECharts instance, and a set of defaults you must learn, such as the 400 px fallback height and the recreate-on-theme-change rule. If you need full control over the instance from the start, or your app is not Angular, call `echarts.init` directly in an Angular component and manage the lifecycle yourself.

# Advanced Questions (101-150)

## 101: How does the directive decide what to do when an input changes?

The directive passes `ngOnChanges` into an internal `ChangeFilterV2`, which records the changed inputs. In `ngOnInit` it registers handlers per input: `options` changes call `onOptionsChange`, `merge` calls `setOption` in merge mode, `loading` toggles the loading overlay, and `theme` calls `refreshChart`. The first change of `options` is skipped by `notFirstAndEmpty`, because `ngAfterViewInit` creates the chart. Knowing this explains why a theme change is expensive and why a merge before the chart exists is ignored.

## 102: Why does the directive create the chart in a setTimeout?

`ngAfterViewInit` schedules `initChart` with `window.setTimeout`, so the chart is created after the current change detection pass. By then the host element has its final place in the DOM, and the browser has a layout to measure. Creating the chart in the same tick can measure an element that is not yet attached or sized. The cost is one task of delay, which you see as a flash of the placeholder in some apps.

## 103: Why does the directive run chart creation outside the Angular zone?

`createChart` wraps the `init` call in `ngZone.runOutsideAngular`. ECharts performs layout and draws frames on its own, and if that work ran in the zone, every animation frame would trigger change detection for the whole app. Events are the other side: `createLazyEvent` calls `ngZone.run` so your handler updates Angular state. The result is that drawing is cheap and handlers still see fresh state.

## 104: How do the outputs bind to ECharts without costing a listener each?

Each `chart...` output is built from `createLazyEvent`, which switches to a new observable on every `chartInit` value. Inside that observable, `chart.on(eventName, ...)` is called only while something subscribes. When Angular removes the subscription, the cleanup calls `chart.off`. An output nobody binds costs no listener at all, and that is why the directive exposes many events without a performance penalty.

## 105: What can go wrong when a component is destroyed during an async load?

`ngOnDestroy` clears the init timer, unobserves the element, and disposes `this.chart` if it exists. If the lazy `echarts` loader is still pending when the component is destroyed, `this.chart` is still null, so there is nothing to dispose. When the promise resolves, `onOptionsChange` assigns the new instance and continues, which can leave a live chart on a detached element. Reading the source, nothing in the directive checks whether it was destroyed in between, so treat this as a risk to test for. Keep the loader cheap by importing the module once, and in tests, destroy a component during a pending load and check the fake chart's `dispose` calls.

## 106: Why does the resize observer ignore its first callback?

A `ResizeObserver` fires once when an element is first observed, with the element's initial size. That first callback does not reflect a change, so the directive sets `resizeObFired` on the first entry and skips it. Without that guard, every chart would resize itself once right after creation, which is wasted work. Keep this in mind if you write your own observer for the same element.

## 107: How do the throttle and requestAnimationFrame affect resize timing?

The observer schedules a `requestAnimationFrame` callback, and the callback pushes into a `Subject` that is piped through `throttleTime(100, asyncScheduler, { leading: false, trailing: true })`. A resize therefore happens at most about once every 100 ms, and the last size wins. During a continuous drag or animation the chart can lag the container by up to 100 ms, which is visible on fast layouts. For smoother results during an animation, use `[autoResize]="false"` and call `resize()` at the end (question 76).

## 108: Which errors does the directive catch, and which does it let through?

`setOption` is wrapped in a `try/catch`, which logs the error and emits `optionsError`. Errors thrown in `createChart` or in the lazy loader are inside a promise chain, and the code does not catch them, so they reach the global error handler as unhandled rejections. If you need to handle a failed import, wrap your own loader function, for example `() => import('echarts').catch(handleError)`, and return a valid namespace in the fallback case.

## 109: What does a theme change cost, and how do you reduce it?

A theme change disposes each chart and creates it again. With ten charts on a page, that means ten `init` calls and ten full renders. Reduce the cost by changing the theme only on user action, by keeping colors in options (question 61) when the change is only a palette swap, and by not recreating charts that are off screen. Use `@if` for hidden charts, because a chart that is not in the DOM is not recreated.

## 110: How does the function form of the echarts config interact with first render?

When `echarts` is a function, `createChart` calls it and waits for the resolved module before calling `init`. The options and merge do not run until the chart exists, and any loading state set before that is kept in the `chart$` replay subject and applied on creation. So the first visible frame is the one with options, and the loading overlay appears only if you asked for it. Measure the import time in production, because the chart area is empty until the module resolves.

## 111: How do outputs keep working after the chart is recreated?

`chartInit` emits each new instance, and every `createLazyEvent` observable is built on `outputToObservable(chartInit)` with a `switchMap`. When the chart is replaced, the switch unsubscribes from the old instance and binds the same events to the new one. Your template bindings do not change, so a theme change or `refreshChart` keeps the handlers working. A listener you attached yourself in `chartInit` does not get this treatment, so re-attach it there.

## 112: Why does the height fallback cause a surprise after the first render?

The directive writes `height: 400px` into the element's inline style when the computed height is empty or zero, and it never removes that style. Inline styles beat class rules, so a later stylesheet change to the height does nothing. A chart that was once created in a zero-height container keeps the inline height, and it stays 400 px even when the layout gives it more room. Set a real height in the CSS before the chart is created, and check `element.style.height` in devtools when a height change seems ignored.

## 113: How does devicePixelRatio affect memory on large dashboards?

A canvas stores its pixels at the device pixel ratio, so a 600 by 300 chart at a ratio of 3 uses nine times the pixel memory of the same chart at ratio 1. Many charts on one page multiply that cost, and mobile browsers can run out of canvas memory. Lower `devicePixelRatio` in `initOpts` for dense dashboards, or use the SVG renderer for charts with few elements. Measure with the browser's memory tools, because the effect depends on the device.

## 114: How do large datasets get rendered without freezing the page?

ECharts has series options for large data: `large: true` switches a series to a faster drawing path, and `progressive` splits the drawing across frames. `sampling` reduces the points drawn for a line, which is accurate enough when the zoom level shows fewer pixels than data points. Keep the series data as a flat array of values, and avoid building new objects for each point on every update.

## 115: Why is merge cheaper than options for data updates?

With `options`, the directive calls `setOption(options, true)`, and ECharts discards the existing components and series models before it builds new ones. With `merge`, ECharts keeps the components and updates only the series data, which skips most of that work. For a large chart, the difference is often the whole frame budget. Use `merge` for every data update and reserve `options` for changes in structure.

## 116: How do you use a dataset to update data without rebuilding series?

Put the rows in the `dataset` option and point each series at it with `datasetIndex`. Update only the `dataset` source on a data change, using `merge`. The series keep their encoding and styling, and ECharts re-reads the source. This suits tables that feed several charts, because one dataset update redraws all of them.

```ts
readonly merge = computed<EChartsCoreOption>(() => ({
  dataset: { source: this.rows() },
}));
```

## 117: What loop can form between a zoom event and the options?

If `chartDataZoom` writes the new range back into a signal that also sets `dataZoom.start` and `dataZoom.end` in the options, the chart and the signal keep triggering each other. Each event changes the option, which fires another event. Break the loop by keeping the user's zoom in the chart and not writing it back, or by updating the option only when the range differs from the stored value by a real amount.

```ts
onZoom(event: { start?: number; end?: number }): void {
  const start = event.start ?? 0;
  const end = event.end ?? 100;
  if (Math.abs(start - this.zoom().start) > 0.5 || Math.abs(end - this.zoom().end) > 0.5) {
    this.zoom.set({ start, end });
  }
}
```

## 118: How do you use brush selection without updating the page on every pixel?

Bind `chartBrushEnd` instead of `chartBrush`. The first event fires continuously while the user drags, and the second fires once when they release the mouse. Update the filter and the table on `brushEnd`, and keep the drag preview inside the chart. This avoids a change detection pass for each pixel of the drag.

## 119: How do you handle charts in an infinite-scroll or virtualized list?

Create the chart only when its row is near the viewport. `@defer (on viewport)` covers this for the initial load, and a list that scrolls far away can switch the chart out with `@if`. Each chart you keep in the DOM costs a canvas, a resize observer and an event loop, so a list of hundreds of charts needs a visible-window strategy. Test the scroll with the real data size, because the cost rises with the number of canvases.

## 120: How do you print a page with several charts?

Charts created with a size at screen resolution may print at the wrong size. Handle `beforeprint` by calling `resize()` on each chart, or export each chart with `getDataURL` at a higher `pixelRatio` and show the images in a print-only block. Set the print CSS so the chart container has a fixed height, because a flexible height may collapse in the print layout.

```ts
@HostListener('window:beforeprint')
onBeforePrint(): void {
  this.chart?.resize();
}
```

## 121: How does ngx-echarts behave in a zoneless Angular app?

The directive uses `ngZone.run` in its event handlers and `runOutsideAngular` for drawing. In a zoneless app, `NgZone` is a no-op, so `run` simply calls the handler, and the outputs still reach your code. Change detection then depends on signals, so the component must read signal values in its template for the chart to update. Test event handlers in a zoneless setup, because a plain property change in a handler does not refresh the view.

## 122: How do you render a chart on the server without breaking hydration?

The directive reads `window` in `ngOnInit` and `ngAfterViewInit`, so the server render fails when the directive is in the tree. Render a placeholder with the same height on the server, and switch to the chart with `@if (isBrowser)` after hydration. Use `isPlatformBrowser` with `PLATFORM_ID` to read the flag, and give the placeholder the same CSS height so the layout does not jump.

```ts
import { inject, PLATFORM_ID } from "@angular/core";
import { isPlatformBrowser } from "@angular/common";

export class Example {
  readonly isBrowser = isPlatformBrowser(inject(PLATFORM_ID));
}
```

```html
@if (isBrowser) {
<div echarts [options]="options()" class="chart"></div>
} @else {
<div class="chart chart-placeholder" aria-hidden="true"></div>
}
```

## 123: Why does the directive break on the server even when options are empty?

`ngOnInit` checks `window.ResizeObserver` before it looks at the options, and that check throws when `window` is not defined. The server render therefore fails on the first change detection, not when the chart is drawn. A guard on the options does not help, because the failure happens earlier. Use the platform check in the template, as in question 122, so the directive is never instantiated on the server.

## 124: What happens to a chart created during an SSR hydration mismatch?

Hydration compares the server DOM with the client render. When a control flow block renders a different branch on the client, Angular discards the server nodes for that block and renders it again, and in development it logs a hydration mismatch message. The page still works, but the work is wasted. Avoid it by switching the chart on only after the client has started, with `afterNextRender`, which runs in the browser after the first render. Give the placeholder the same height so the swap does not shift the layout.

```ts
import { afterNextRender, signal } from "@angular/core";

export class Example {
  readonly chartReady = signal(false);

  constructor() {
    afterNextRender(() => this.chartReady.set(true));
  }
}
```

## 125: How do you design a dashboard so the charts load in a predictable order?

Give each chart a placeholder with a fixed height, and use `@defer` with a trigger per chart: `on viewport` for charts below the fold and `on idle` for secondary charts. Load the data for each chart in its own `toSignal` so a slow request does not block the others. The layout then stays stable, and the most important chart draws first. Measure the first contentful paint and the chart's time to first draw in production, because the numbers depend on the network.

## 126: How do you test that a theme change recreates the chart?

Use the fake chart from the test config (question 78) and change the `theme` input. The directive calls `refreshChart`, which disposes the old instance and calls `init` again. Assert that `dispose` was called on the first fake and that `init` ran a second time. This test guards against a refactor that starts sending theme changes through `merge`, which would silently stop the recreate.

## 127: How do you test a resize through the directive?

Get the directive with `viewChild(NgxEchartsDirective)` and call `resize()` in the test. The fake chart's `resize` should be called once. For the observer path, trigger the stubbed observer's callback after the first (ignored) call, because the directive skips the first callback (question 106).

## 128: How do you run end-to-end tests against a chart?

A canvas does not expose its content to the DOM, so read the data from the chart instance instead of the pixels. Expose a test hook from `chartInit`, for example on `window` in test builds only, and call `getOption()` from the test runner. Check the series data and the title in the option, and use a screenshot only for visual regressions.

```ts
onChartInit(chart: ECharts): void {
  if (environment.e2eHooks) {
    (window as { __chart?: ECharts }).__chart = chart;
  }
}
```

## 129: How do you assert on chart content without reading the canvas?

Combine three checks: the option in the component, the `aria-label` on the host that states the main finding, and the native instance's `getOption()` when the test runs in a browser. Each check covers a different failure, which keeps the tests readable. The canvas check alone would fail on any rendering change that is not a data bug.

## 130: How do you measure how long a chart takes to draw?

Use `performance.mark` around the update, and listen to `chartFinished` for the end, because it fires after animations complete. Measure from the change to the event, and record the number in your analytics only in production builds. Compare the numbers on a low-end device, because the average developer laptop hides the cost.

```ts
private markStart(): void {
  performance.mark('chart-update-start');
}

onFinished(): void {
  performance.mark('chart-update-end');
  performance.measure('chart-update', 'chart-update-start', 'chart-update-end');
}
```

## 131: How do you find a memory leak from a chart?

Open a page with a chart, navigate away and back several times, and take heap snapshots in the browser's devtools. Look for detached DOM nodes that are canvases or chart containers, and for retained `ECharts` instances. A leak usually means a subscription or timer that holds the component, such as a service `Subject` that the component subscribed to without `takeUntilDestroyed`.

## 132: How do you avoid leaks from subscriptions to chart data?

Subscribe to shared streams with `takeUntilDestroyed()` or with `toSignal`, so the subscription ends when the component is destroyed. The directive cleans up its own listeners, but your service subscriptions are not part of that cleanup. A long-lived service stream that feeds a chart keeps the component alive if the component subscribes directly and never unsubscribes.

```ts
import { DestroyRef, inject } from "@angular/core";
import { takeUntilDestroyed } from "@angular/core/rxjs-interop";
import { Subject } from "rxjs";

export class Example {
  private readonly liveData$ = new Subject<number>();
  private push(point: number): void {}

  constructor() {
    this.liveData$
      .pipe(takeUntilDestroyed())
      .subscribe((point) => this.push(point));
  }
}
```

## 133: Why should you not build chart options from strings with eval?

Some ECharts options accept functions, such as formatters, and a developer may be tempted to store those functions as strings from a server and turn them into code with `eval` or `new Function`. Any server-supplied code then runs in the page with the user's privileges. Keep the options as data, and map known keys to functions in your own code, for example a formatter chosen from a fixed list.

## 134: Which chart text needs HTML escaping, and which does not?

Tooltips are built from HTML strings, so user-supplied text in a tooltip must be escaped (question 91). Axis labels, legend names, and titles are drawn on the canvas as text, so they do not run as HTML. The distinction matters because escaping everything hides the text in tooltips and does nothing for canvas labels. Still validate those strings for length and content so that long names do not break the layout.

## 135: How do you make chart colors work for color-blind users?

Use the `decal` option on series or items. Decal patterns add a texture to each series, so the difference between two series does not rely on hue alone. Combine the patterns with a palette whose colors differ in lightness, and use a legend with the series names so the mapping is clear without color.

## 136: Which licenses apply to ngx-echarts and ECharts?

ngx-echarts is published under the MIT license, and ECharts is published under the Apache License 2.0. Both allow commercial use with the license text kept in the distribution. The package's `LICENSE` file and ECharts' `LICENSE` and `NOTICE` files cover the requirements, so keep them in the build output if your legal team asks. The packages do not change the license of your own chart code.

## 137: What does ngx-echarts add to the bundle?

ngx-echarts has a small runtime. Its only dependency is `tslib`, and it imports Angular and RxJS, but not ECharts itself, because the ECharts namespace comes from your config. The cost you pay is mostly ECharts: the chart types, components and renderer you register. Measure the total with a bundle analyzer rather than the ngx-echarts package size alone.

## 138: How do you plan upgrades when Angular and ECharts move at different speeds?

ngx-echarts follows the Angular major version, so an Angular upgrade usually needs a matching ngx-echarts release. ECharts has its own release line, and the peer range is `>=5.0.0`, so a new ECharts major may need a code change in your registrations or option types. Upgrade Angular first, then ngx-echarts, then ECharts, and run the chart tests after each step.

## 139: How do you add an ECharts extension such as echarts-gl or dataTool?

Install the extension package and import it once in the shared config file, before the first chart is created. The ngx-echarts README covers echarts-gl in the same way: install the package first, then import it from `main.ts`, which is where the shared config lives. Extensions that ship inside the echarts package, such as `echarts/extension/dataTool`, are loaded by import and need the registration call that their own docs describe. Check the extension's docs for the exact call, because the registration style differs between extensions.

```ts
// echarts.config.ts
import * as echarts from "echarts/core";
import { BarChart } from "echarts/charts";
import { GridComponent, TooltipComponent } from "echarts/components";
import { CanvasRenderer } from "echarts/renderers";

echarts.use([BarChart, GridComponent, TooltipComponent, CanvasRenderer]);

export { echarts };
```

## 140: How do you show a map with a GeoJSON file that loads over HTTP?

Load the GeoJSON with `HttpClient`, register it with `echarts.registerMap` under a name, and then set the map series in the options. Register the map before the chart is created, or update the chart once the map is ready. Show the loading state while the file loads, so the user does not see an empty map.

```ts
import * as echarts from "echarts/core";
import { inject } from "@angular/core";
import { HttpClient } from "@angular/common/http";
import { firstValueFrom } from "rxjs";

export class Example {
  private readonly http = inject(HttpClient);

  async loadMap(name: string, url: string): Promise<void> {
    const geoJson = await firstValueFrom(
      this.http.get<Parameters<typeof echarts.registerMap>[1]>(url),
    );
    echarts.registerMap(name, geoJson);
  }
}
```

## 141: Why does chartInit fire before the first options are applied?

The directive creates the instance, sets the field, emits `chartInit`, and only then calls `setOption` with the options. So a listener in `chartInit` can attach handlers or set a group before the first render. If you call `setOption` yourself inside `chartInit`, the directive's own `setOption(options, true)` runs next and replaces your change. Do manual setup in `chartInit`, and keep the data in the options.

## 142: Why do manual dispatch actions disappear after an options update?

A `highlight` or `showTip` action changes the visible state, not the option. When `options` changes, the directive calls `setOption(options, true)`, which rebuilds the state, so the highlight is dropped. Re-dispatch the action after the update, or move the state into the option, such as a `markPoint` or a selected item in the data, if it must survive.

## 143: Why does a computed options value with inline functions cause extra renders?

Each run of the `computed` creates a new object and new function instances, so the directive sees a changed `options` input and calls `setOption(options, true)`. Even when the data is the same, ECharts rebuilds the chart. Define the formatter functions once as class fields or module constants, and keep the computed value to the parts that depend on data.

```ts
private readonly formatValue = (value: number): string => value.toFixed(1);

readonly options = computed<EChartsCoreOption>(() => ({
  series: [{ type: 'line', data: this.values() }],
  tooltip: { valueFormatter: this.formatValue },
}));
```

## 144: How do you avoid stale values in a formatter?

A formatter reads the values it needs when ECharts calls it, so it sees the current value only if it reads a signal at call time. A formatter that copies a value into a local variable when the options are created keeps the old value. Read the signal inside the function, or rebuild the option when the value changes, and check the tooltip after changing the locale or unit setting.

## 145: How do you show a live feed chart when the connection drops?

Keep the last good options on screen, show a stale-data notice, and set `[loading]` only during the first load. A chart that goes blank on every reconnect is worse than a stale chart with a message. Store the last successful series in a signal, and fall back to it when the stream reports an error.

## 146: How do two charts share a legend selection?

Listen to `chartLegendSelectChanged` on the first chart and dispatch `legendToggleSelect` on the second chart with the same series name. This keeps the two legends in sync without merging their options. Guard against the loop where the second chart's event triggers the first, for example by checking whether the selection already matches.

```ts
onLegendChanged(event: { name: string }): void {
  this.otherChart?.dispatchAction({ type: 'legendToggleSelect', name: event.name });
}
```

## 147: How do you choose between a directive and a plain ECharts instance inside a component?

Use the directive when the chart is declarative, meaning its options come from component state and you rarely call the instance. Call `echarts.init` yourself when you need the instance for the whole component lifecycle, many manual calls, or a custom container with its own resize logic. In the second case, dispose the instance in `ngOnDestroy` and remove your own observers, because the directive does not do that for you.

## 148: How do you keep a chart reusable across several Angular apps in a monorepo?

Put the `echarts.use` registration, the theme, and the wrapper component in a shared library, and export the composed option type from the same place. Each app then imports the same registration and gets the same chart modules. Keep the app-specific data and routes outside the library, so the library has no knowledge of the app.

## 149: When is ngx-echarts a poor fit?

It is a poor fit when the chart must render on the server with real content, because the directive needs `window` and the server cannot draw the chart. It is also a poor fit for a small app that needs only a few simple charts, where a lighter library reduces the bundle. Use it when the ECharts feature set is the reason to choose it, not only for a line chart.

## 150: How do you review an ngx-echarts pull request?

Check that chart types are registered in the shared config and not in a component, that theme changes are intentional, and that the data path uses `merge` where possible. Look for `options` computed with new functions on each change, subscriptions without cleanup, HTML tooltips built from unescaped data, and a host element without a height. Run the chart tests with the fake config, and check the bundle size for the route that changed.
