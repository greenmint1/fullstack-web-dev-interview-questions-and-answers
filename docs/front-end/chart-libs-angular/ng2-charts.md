# ng2-charts Interview Questions and Answers

_Last updated: December 29, 2026_

This file covers 150 interview questions and answers about ng2-charts, split into 50 easy, 50 moderate and 50 advanced questions. The answers target ng2-charts 12.0.0 (Angular 22 or later, Chart.js 4.x) and focus on the Angular wrapper: the `BaseChartDirective`, `provideCharts`, the inputs and outputs, `ThemeService`, updates, testing and server-side rendering. For Chart.js itself, see the Chart.js file in this folder.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is ng2-charts?](#1-what-is-ng2-charts)
- [2: How do ng2-charts and Chart.js divide the work?](#2-how-do-ng2-charts-and-chartjs-divide-the-work)
- [3: Which selector does the chart directive use, and what element does it need?](#3-which-selector-does-the-chart-directive-use-and-what-element-does-it-need)
- [4: How do you install ng2-charts in an Angular 22 project?](#4-how-do-you-install-ng2-charts-in-an-angular-22-project)
- [5: Which Angular and Chart.js versions does ng2-charts 12 support?](#5-which-angular-and-chartjs-versions-does-ng2-charts-12-support)
- [6: What does provideCharts do?](#6-what-does-providecharts-do)
- [7: What does withDefaultRegisterables do, and what is its drawback?](#7-what-does-withdefaultregisterables-do-and-what-is-its-drawback)
- [8: How do you use BaseChartDirective in a standalone component?](#8-how-do-you-use-basechartdirective-in-a-standalone-component)
- [9: Which chart types can you use with the baseChart directive?](#9-which-chart-types-can-you-use-with-the-basechart-directive)
- [10: What is the difference between the data, labels and datasets inputs?](#10-what-is-the-difference-between-the-data-labels-and-datasets-inputs)
- [11: What does the options input accept?](#11-what-does-the-options-input-accept)
- [12: What does the legend input do?](#12-what-does-the-legend-input-do)
- [13: What does the type input default to?](#13-what-does-the-type-input-default-to)
- [14: When does the directive draw the chart for the first time?](#14-when-does-the-directive-draw-the-chart-for-the-first-time)
- [15: What is the ctx property?](#15-what-is-the-ctx-property)
- [16: What does the chart property expose?](#16-what-does-the-chart-property-expose)
- [17: What does the chartClick output emit?](#17-what-does-the-chartclick-output-emit)
- [18: What does the chartHover output emit?](#18-what-does-the-charthover-output-emit)
- [19: What does the active array contain?](#19-what-does-the-active-array-contain)
- [20: What does toBase64Image return?](#20-what-does-tobase64image-return)
- [21: How do you hide a dataset from code?](#21-how-do-you-hide-a-dataset-from-code)
- [22: What does isDatasetHidden return in version 12?](#22-what-does-isdatasethidden-return-in-version-12)
- [23: What does the update method do?](#23-what-does-the-update-method-do)
- [24: How do you turn off chart animations?](#24-how-do-you-turn-off-chart-animations)
- [25: What does the plugins input do?](#25-what-does-the-plugins-input-do)
- [26: How do you set a chart title?](#26-how-do-you-set-a-chart-title)
- [27: How do you turn off tooltips?](#27-how-do-you-turn-off-tooltips)
- [28: How do you make a horizontal bar chart?](#28-how-do-you-make-a-horizontal-bar-chart)
- [29: How do you stack bars or lines?](#29-how-do-you-stack-bars-or-lines)
- [30: How do you add axis titles?](#30-how-do-you-add-axis-titles)
- [31: How do you change the size of the doughnut hole?](#31-how-do-you-change-the-size-of-the-doughnut-hole)
- [32: How do you make a line chart curved?](#32-how-do-you-make-a-line-chart-curved)
- [33: How do you fill the area under a line?](#33-how-do-you-fill-the-area-under-a-line)
- [34: What data shape does a scatter chart need?](#34-what-data-shape-does-a-scatter-chart-need)
- [35: What data shape does a bubble chart need?](#35-what-data-shape-does-a-bubble-chart-need)
- [36: How do you configure a radar chart scale?](#36-how-do-you-configure-a-radar-chart-scale)
- [37: How do you set colors for a dataset?](#37-how-do-you-set-colors-for-a-dataset)
- [38: How does the chart size itself?](#38-how-does-the-chart-size-itself)
- [39: Why does a responsive chart appear as a thin strip or disappear?](#39-why-does-a-responsive-chart-appear-as-a-thin-strip-or-disappear)
- [40: How do you draw a chart at a fixed size?](#40-how-do-you-draw-a-chart-at-a-fixed-size)
- [41: What does options.plugins.legend.onClick do?](#41-what-does-optionspluginslegendonclick-do)
- [42: How do you format tick labels as currency?](#42-how-do-you-format-tick-labels-as-currency)
- [43: How do pie chart slices get their names?](#43-how-do-pie-chart-slices-get-their-names)
- [44: How do you type chart data in TypeScript?](#44-how-do-you-type-chart-data-in-typescript)
- [45: When should you use ChartConfiguration instead of ChartData?](#45-when-should-you-use-chartconfiguration-instead-of-chartdata)
- [46: How do you show values on top of bars?](#46-how-do-you-show-values-on-top-of-bars)
- [47: What is the difference between a click on a data point and a click on empty space?](#47-what-is-the-difference-between-a-click-on-a-data-point-and-a-click-on-empty-space)
- [48: What happens if you set options.onClick yourself?](#48-what-happens-if-you-set-optionsonclick-yourself)
- [49: How do you show gaps where data is missing?](#49-how-do-you-show-gaps-where-data-is-missing)
- [50: What is the purpose of the datasets array?](#50-what-is-the-purpose-of-the-datasets-array)

### Moderate Questions (51-100)

- [51: How does ngOnChanges decide between a full render and an update?](#51-how-does-ngonchanges-decide-between-a-full-render-and-an-update)
- [52: Why does changing the chart type destroy and recreate the chart?](#52-why-does-changing-the-chart-type-destroy-and-recreate-the-chart)
- [53: How do you refresh a chart after an HTTP response arrives?](#53-how-do-you-refresh-a-chart-after-an-http-response-arrives)
- [54: Why does mutating data.datasets sometimes update the chart, and when do you still need a new object?](#54-why-does-mutating-datadatasets-sometimes-update-the-chart-and-when-do-you-still-need-a-new-object)
- [55: How do you replace the options object safely?](#55-how-do-you-replace-the-options-object-safely)
- [56: Why does calling update after an in-place options change have no effect?](#56-why-does-calling-update-after-an-in-place-options-change-have-no-effect)
- [57: Can you combine the data input with the labels and datasets inputs?](#57-can-you-combine-the-data-input-with-the-labels-and-datasets-inputs)
- [58: How do you handle the change to isDatasetHidden in version 12?](#58-how-do-you-handle-the-change-to-isdatasethidden-in-version-12)
- [59: How do you navigate with the Router when a chart element is clicked?](#59-how-do-you-navigate-with-the-router-when-a-chart-element-is-clicked)
- [60: Why do chart events run inside the Angular zone?](#60-why-do-chart-events-run-inside-the-angular-zone)
- [61: Why are render and update called outside the Angular zone?](#61-why-are-render-and-update-called-outside-the-angular-zone)
- [62: How do you handle a click on empty space in a chart?](#62-how-do-you-handle-a-click-on-empty-space-in-a-chart)
- [63: How do you add a plugin to one chart only?](#63-how-do-you-add-a-plugin-to-one-chart-only)
- [64: How do you install and register chartjs-plugin-datalabels?](#64-how-do-you-install-and-register-chartjs-plugin-datalabels)
- [65: How do you turn tooltips off at runtime?](#65-how-do-you-turn-tooltips-off-at-runtime)
- [66: How do you enable decimation for a large line chart?](#66-how-do-you-enable-decimation-for-a-large-line-chart)
- [67: How do you set up dark mode with ThemeService?](#67-how-do-you-set-up-dark-mode-with-themeservice)
- [68: Why do axis colors need setting on each cartesian chart in a dark theme?](#68-why-do-axis-colors-need-setting-on-each-cartesian-chart-in-a-dark-theme)
- [69: How do you reduce the bundle size by registering only the components you need?](#69-how-do-you-reduce-the-bundle-size-by-registering-only-the-components-you-need)
- [70: How do you set global Chart.js defaults through provideCharts?](#70-how-do-you-set-global-chartjs-defaults-through-providecharts)
- [71: How do you export a chart as a PNG?](#71-how-do-you-export-a-chart-as-a-png)
- [72: How do you feed chart data from signals?](#72-how-do-you-feed-chart-data-from-signals)
- [73: How do you defer chart creation until the chart is visible?](#73-how-do-you-defer-chart-creation-until-the-chart-is-visible)
- [74: How do you resize a chart when its container changes size?](#74-how-do-you-resize-a-chart-when-its-container-changes-size)
- [75: How do you change the chart type at runtime?](#75-how-do-you-change-the-chart-type-at-runtime)
- [76: How do you test a component that contains a chart?](#76-how-do-you-test-a-component-that-contains-a-chart)
- [77: Why do chart tests fail or stay empty in jsdom?](#77-why-do-chart-tests-fail-or-stay-empty-in-jsdom)
- [78: How do you replace BaseChartDirective with a stub in unit tests?](#78-how-do-you-replace-basechartdirective-with-a-stub-in-unit-tests)
- [79: How do you get the directive instance inside a test?](#79-how-do-you-get-the-directive-instance-inside-a-test)
- [80: How do you test that a chart click calls your handler?](#80-how-do-you-test-that-a-chart-click-calls-your-handler)
- [81: How do you assert that the chart received the expected data?](#81-how-do-you-assert-that-the-chart-received-the-expected-data)
- [82: How do you run chart tests in a real browser?](#82-how-do-you-run-chart-tests-in-a-real-browser)
- [83: How do you handle a chart inside a hidden tab or a display: none container?](#83-how-do-you-handle-a-chart-inside-a-hidden-tab-or-a-display-none-container)
- [84: How do you render charts on the server with Angular SSR?](#84-how-do-you-render-charts-on-the-server-with-angular-ssr)
- [85: What do users see when a chart is server rendered?](#85-what-do-users-see-when-a-chart-is-server-rendered)
- [86: How do you avoid hydration problems around a canvas?](#86-how-do-you-avoid-hydration-problems-around-a-canvas)
- [87: What is ng2-charts-schematics, and should you use it?](#87-what-is-ng2-charts-schematics-and-should-you-use-it)
- [88: How do you migrate from NgChartsModule?](#88-how-do-you-migrate-from-ngchartsmodule)
- [89: What dependency changes came with version 12?](#89-what-dependency-changes-came-with-version-12)
- [90: How do you choose the right ng2-charts major for an Angular version?](#90-how-do-you-choose-the-right-ng2-charts-major-for-an-angular-version)
- [91: Why should you declare the packages you import in your own package.json?](#91-why-should-you-declare-the-packages-you-import-in-your-own-packagejson)
- [92: What does ngOnDestroy clean up?](#92-what-does-ngondestroy-clean-up)
- [93: Why must you not create a second Chart on a canvas that already has one?](#93-why-must-you-not-create-a-second-chart-on-a-canvas-that-already-has-one)
- [94: How do you show a loading state before data arrives?](#94-how-do-you-show-a-loading-state-before-data-arrives)
- [95: How do you keep a chart in sync with a reactive form control?](#95-how-do-you-keep-a-chart-in-sync-with-a-reactive-form-control)
- [96: How do you make a chart resize with the browser window?](#96-how-do-you-make-a-chart-resize-with-the-browser-window)
- [97: How do you make a chart accessible to screen readers?](#97-how-do-you-make-a-chart-accessible-to-screen-readers)
- [98: How do you format axis labels and tooltips for a locale?](#98-how-do-you-format-axis-labels-and-tooltips-for-a-locale)
- [99: How do you give screen reader users the chart data?](#99-how-do-you-give-screen-reader-users-the-chart-data)
- [100: How do you limit axis ticks to whole numbers?](#100-how-do-you-limit-axis-ticks-to-whole-numbers)

### Advanced Questions (101-150)

- [101: How does the directive wrap data so that the chart can update in place?](#101-how-does-the-directive-wrap-data-so-that-the-chart-can-update-in-place)
- [102: Why do writable class instances keep their identity?](#102-why-do-writable-class-instances-keep-their-identity)
- [103: In what order does the directive merge options?](#103-in-what-order-does-the-directive-merge-options)
- [104: How do theme overrides interact with per-chart options?](#104-how-do-theme-overrides-interact-with-per-chart-options)
- [105: How does clearing a theme restore the previous scale values?](#105-how-does-clearing-a-theme-restore-the-previous-scale-values)
- [106: Why does clearing a theme sometimes remove axes?](#106-why-does-clearing-a-theme-sometimes-remove-axes)
- [107: How does the plugin list behave when you replace the plugins input?](#107-how-does-the-plugin-list-behave-when-you-replace-the-plugins-input)
- [108: How does the directive avoid work when no one listens to its events?](#108-how-does-the-directive-avoid-work-when-no-one-listens-to-its-events)
- [109: Why does the Chart.js instance get created inside runOutsideAngular?](#109-why-does-the-chartjs-instance-get-created-inside-runoutsideangular)
- [110: How does the directive decide whether it runs in a browser?](#110-how-does-the-directive-decide-whether-it-runs-in-a-browser)
- [111: How do you use strict template typing with BaseChartDirective?](#111-how-do-you-use-strict-template-typing-with-basechartdirective)
- [112: How do you type an options object for a specific chart?](#112-how-do-you-type-an-options-object-for-a-specific-chart)
- [113: How do you register and use a custom chart type?](#113-how-do-you-register-and-use-a-custom-chart-type)
- [114: How do you derive ChartData with computed and avoid redundant updates?](#114-how-do-you-derive-chartdata-with-computed-and-avoid-redundant-updates)
- [115: How does OnPush change detection interact with the directive?](#115-how-does-onpush-change-detection-interact-with-the-directive)
- [116: How do you structure a dashboard with many charts for performance?](#116-how-do-you-structure-a-dashboard-with-many-charts-for-performance)
- [117: How do you stream new points into a line chart?](#117-how-do-you-stream-new-points-into-a-line-chart)
- [118: What do the update modes 'none' and 'resize' do?](#118-what-do-the-update-modes-none-and-resize-do)
- [119: How do two charts that share one data object behave?](#119-how-do-two-charts-that-share-one-data-object-behave)
- [120: How do you keep dataset visibility across data refreshes?](#120-how-do-you-keep-dataset-visibility-across-data-refreshes)
- [121: What are the security risks with HTML in tooltips and labels?](#121-what-are-the-security-risks-with-html-in-tooltips-and-labels)
- [122: How do you build an external HTML tooltip without innerHTML?](#122-how-do-you-build-an-external-html-tooltip-without-innerhtml)
- [123: How do you handle user-supplied labels safely?](#123-how-do-you-handle-user-supplied-labels-safely)
- [124: How do you use ng2-charts 12 with Chart.js 3.4?](#124-how-do-you-use-ng2-charts-12-with-chartjs-34)
- [125: How does decimation differ between Chart.js 3.4 and Chart.js 4?](#125-how-does-decimation-differ-between-chartjs-34-and-chartjs-4)
- [126: When should you choose ng2-charts over ngx-echarts?](#126-when-should-you-choose-ng2-charts-over-ngx-echarts)
- [127: What license do ng2-charts and Chart.js use?](#127-what-license-do-ng2-charts-and-chartjs-use)
- [128: How does ng2-charts behave in a zoneless Angular application?](#128-how-does-ng2-charts-behave-in-a-zoneless-angular-application)
- [129: How do you debug the "Canvas is already in use" error?](#129-how-do-you-debug-the-canvas-is-already-in-use-error)
- [130: Why does a chart appear blank after a route change?](#130-why-does-a-chart-appear-blank-after-a-route-change)
- [131: How do you avoid memory leaks with many charts?](#131-how-do-you-avoid-memory-leaks-with-many-charts)
- [132: Why do charts flicker when the options are a getter?](#132-why-do-charts-flicker-when-the-options-are-a-getter)
- [133: How do you debug a chart that shows stale values?](#133-how-do-you-debug-a-chart-that-shows-stale-values)
- [134: Why does text on the chart sometimes lay out wrongly on first render?](#134-why-does-text-on-the-chart-sometimes-lay-out-wrongly-on-first-render)
- [135: How do you handle a chart with 500,000 points?](#135-how-do-you-handle-a-chart-with-500000-points)
- [136: Why does a chart not update after you sort the bound array in place?](#136-why-does-a-chart-not-update-after-you-sort-the-bound-array-in-place)
- [137: How do you export a high-resolution image of a chart?](#137-how-do-you-export-a-high-resolution-image-of-a-chart)
- [138: How do you plan an upgrade from ng2-charts 10 to version 12 with Angular 22?](#138-how-do-you-plan-an-upgrade-from-ng2-charts-10-to-version-12-with-angular-22)
- [139: How do you write a reusable chart wrapper component?](#139-how-do-you-write-a-reusable-chart-wrapper-component)
- [140: How do you test dataset visibility?](#140-how-do-you-test-dataset-visibility)
- [141: How do you draw a custom overlay that matches the chart area?](#141-how-do-you-draw-a-custom-overlay-that-matches-the-chart-area)
- [142: What does the options merge cost on each update?](#142-what-does-the-options-merge-cost-on-each-update)
- [143: How do you handle charts inside a virtualized list?](#143-how-do-you-handle-charts-inside-a-virtualized-list)
- [144: How do you combine bars and lines in one chart?](#144-how-do-you-combine-bars-and-lines-in-one-chart)
- [145: How do you build an external legend outside the canvas?](#145-how-do-you-build-an-external-legend-outside-the-canvas)
- [146: Which registerables do you need for the fill option?](#146-which-registerables-do-you-need-for-the-fill-option)
- [147: How do you combine several theme layers?](#147-how-do-you-combine-several-theme-layers)
- [148: What happens if a chart is destroyed during an animation?](#148-what-happens-if-a-chart-is-destroyed-during-an-animation)
- [149: How do you export a chart set for a printed PDF?](#149-how-do-you-export-a-chart-set-for-a-printed-pdf)
- [150: When should you use Chart.js directly instead of ng2-charts?](#150-when-should-you-use-chartjs-directly-instead-of-ng2-charts)

---

# Easy Questions (1-50)

## 1: What is ng2-charts?

ng2-charts is an Angular wrapper around Chart.js. Its main piece is the `BaseChartDirective`, which matches `canvas[baseChart]`, creates a Chart.js instance on the canvas, and keeps that chart in sync with Angular inputs. It does not add chart types of its own. Rendering, scales, tooltips and animations all come from Chart.js, so the Chart.js documentation is still the reference for options and data shapes.

## 2: How do ng2-charts and Chart.js divide the work?

Chart.js draws the chart on a canvas. It owns the data model, the scales, the animations and the plugin system. ng2-charts handles the Angular side: it creates and destroys the Chart instance, maps component inputs onto the Chart.js config, runs an update when an input changes, and turns Chart.js events into Angular outputs.

## 3: Which selector does the chart directive use, and what element does it need?

The selector is `canvas[baseChart]`, so the directive must sit on a `<canvas>` element. The chart type is set with the `type` input.

```html
<canvas baseChart type="bar" [data]="barData"></canvas>
```

## 4: How do you install ng2-charts in an Angular 22 project?

The recommended route is `ng add ng2-charts@12`. The installer adds `ng2-charts` and `chart.js` (with a `^4.3.0` range) to `package.json`, and it registers the chart providers in the application config. For a manual setup, run `npm install ng2-charts@12 chart.js@4` and add the providers yourself.

## 5: Which Angular and Chart.js versions does ng2-charts 12 support?

The peer dependencies require `@angular/core`, `@angular/common` and `@angular/platform-browser` at version 22 or later. The Chart.js peer range is `^3.4.0 || ^4.0.0`, and RxJS must be `^6.5.3 || ^7.4.0`. Older Angular releases use older major versions of the library, as listed in the compatibility table in the README.

## 6: What does provideCharts do?

`provideCharts` returns a provider for the `NG_CHARTS_CONFIGURATION` injection token. The directive reads that token when it is constructed. If the configuration has `registerables`, it calls `Chart.register()` with them, and if it has `defaults`, it applies them with `defaults.set()`. You call it once in the application config, not in each component.

```typescript
import { ApplicationConfig } from "@angular/core";
import { provideCharts, withDefaultRegisterables } from "ng2-charts";

export const appConfig: ApplicationConfig = {
  providers: [provideCharts(withDefaultRegisterables())],
};
```

## 7: What does withDefaultRegisterables do, and what is its drawback?

It returns a configuration that registers every built-in Chart.js component: all controllers, elements, scales and plugins. You can also pass extra registerables as arguments, for example a plugin. It is the simplest option, but because it registers everything, the bundler cannot drop the parts you never use. For a smaller bundle, pass only the components your charts need.

## 8: How do you use BaseChartDirective in a standalone component?

Add the directive to the component's `imports` array. There is no NgModule to declare it in.

```typescript
import { Component } from "@angular/core";
import { ChartData } from "chart.js";
import { BaseChartDirective } from "ng2-charts";

@Component({
  selector: "app-revenue-chart",
  imports: [BaseChartDirective],
  template: `<canvas baseChart type="bar" [data]="revenue"></canvas>`,
})
export class RevenueChartComponent {
  readonly revenue: ChartData<"bar", number[], string> = {
    labels: ["Jan", "Feb", "Mar"],
    datasets: [{ label: "Revenue", data: [120, 180, 150] }],
  };
}
```

## 9: Which chart types can you use with the baseChart directive?

The README lists eight built-in types: `line`, `bar`, `radar`, `pie`, `polarArea`, `doughnut`, `bubble` and `scatter`. The `type` input also accepts any custom type that you registered with Chart.js. If you omit `type`, the directive uses `bar`.

## 10: What is the difference between the data, labels and datasets inputs?

The `data` input takes the whole `ChartData` object: labels, datasets and any parsing settings. `labels` and `datasets` are separate inputs for the same information. The directive uses them only when `data` is not set, so mixing them with `data` is confusing and should be avoided.

## 11: What does the options input accept?

It accepts a `ChartOptions<TType>` object, the same options you would pass to Chart.js. The directive does not interpret most of them. It merges them with its own internal settings, such as the click and hover handlers, and with the theme overrides. The merged result is what Chart.js receives.

## 12: What does the legend input do?

`legend` is a boolean that sets `options.plugins.legend.display`. Leave it undefined to keep whatever the options object says, or the Chart.js default. Use `options.plugins.legend` directly when you need to change label styling or click behavior.

## 13: What does the type input default to?

The directive uses `bar` when `type` is not set. This default is easy to miss, so set `type` explicitly in every chart template so that a reader does not have to remember it.

## 14: When does the directive draw the chart for the first time?

On the first `ngOnChanges` call, the directive calls `render()`. That method creates a `new Chart(ctx, config)` using the 2D context of the canvas. It runs outside the Angular zone, so drawing does not trigger change detection. On the server, `render()` does nothing because the directive checks for a browser platform first.

## 15: What is the ctx property?

`ctx` is the `CanvasRenderingContext2D` that the directive reads from the canvas when it is constructed in a browser. It is `null` on the server, and it stays `null` when the browser does not support the 2D context. `render()` returns without creating a chart when `ctx` is missing.

## 16: What does the chart property expose?

`chart` holds the Chart.js instance after the first render. It is `undefined` before that and again after the directive is destroyed. Use it for Chart.js methods that the directive does not wrap, such as `resize()`, `getElementsAtEventForMode()` or `reset()`.

## 17: What does the chartClick output emit?

It emits an object with two optional fields: `event` (the Chart.js event) and `active` (the elements under the pointer). The directive emits only when someone subscribes. When the user clicks an empty area, `active` may be an empty array.

## 18: What does the chartHover output emit?

It emits an object with the required fields `event` and `active`. It fires as the pointer moves over the chart, so the handler runs many times per second. The directive skips the emit when nothing is subscribed, which keeps idle charts cheap.

## 19: What does the active array contain?

It contains the Chart.js elements under the pointer. The public type is `object[]`, so you narrow each item in your handler. Each element has `datasetIndex` and `index` fields that tell you which dataset and data point were hit.

```typescript
import { ActiveElement } from "chart.js";

export class ClickLogger {
  onChartClick({ active }: { active?: object[] }): void {
    const hit = active?.[0] as ActiveElement | undefined;
    if (hit) {
      console.log("dataset", hit.datasetIndex, "point", hit.index);
    }
  }
}
```

## 20: What does toBase64Image return?

It returns the canvas contents as a data URL string, which is PNG by default. It returns `undefined` when there is no chart yet. You can turn the string into a download link, or send it to a server, without touching the canvas element directly.

## 21: How do you hide a dataset from code?

Call `hideDataset(index, true)` on the directive. The directive sets the Chart.js dataset metadata to hidden and runs an update. Get the directive instance with a view query, as shown below.

```typescript
import { Component, viewChild } from "@angular/core";
import { BaseChartDirective } from "ng2-charts";

@Component({
  selector: "app-sales",
  imports: [BaseChartDirective],
  template: `
    <canvas #sales baseChart type="line" [data]="data"></canvas>
    <button (click)="hideSecond()">Hide second series</button>
  `,
})
export class SalesComponent {
  readonly chart = viewChild.required(BaseChartDirective);
  data = {
    labels: ["Q1", "Q2"],
    datasets: [{ data: [1, 2] }, { data: [3, 4] }],
  };

  hideSecond(): void {
    this.chart().hideDataset(1, true);
  }
}
```

## 22: What does isDatasetHidden return in version 12?

For an existing dataset it returns `true` when the dataset is hidden and `false` when it is visible. It returns `undefined` when there is no chart or no dataset at that index. Version 12 made this consistent, so the result is correct even before the first toggle.

## 23: What does the update method do?

`update(mode?)` redraws the Chart.js chart using the current configuration. It runs outside the Angular zone. Pass a Chart.js update mode such as `'none'` to skip animations. You normally do not need to call it, because input changes already trigger an update, but it is required after some in-place changes, as covered later.

## 24: How do you turn off chart animations?

Set `animation: false` in the options. Chart.js animates data changes by default, which is pleasant for small updates but can distract on dashboards that refresh every few seconds.

```typescript
readonly options: ChartOptions<'bar'> = {
  animation: false,
};
```

## 25: What does the plugins input do?

It takes an array of Chart.js plugin objects that apply to this one chart. Unlike a plugin registered with `Chart.register()`, which applies to every chart, a plugin in this array is local to the directive. Replacing the array adds or removes plugins for that chart only.

## 26: How do you set a chart title?

Use the `title` plugin option. Chart.js does not show a title unless `display` is `true`.

```typescript
readonly options: ChartOptions<'line'> = {
  plugins: {
    title: { display: true, text: 'Monthly active users' },
  },
};
```

## 27: How do you turn off tooltips?

Set `options.plugins.tooltip.enabled` to `false`. This disables tooltips for the whole chart. For a chart that needs tooltips only sometimes, replace the options object as shown in a later question.

## 28: How do you make a horizontal bar chart?

Set `indexAxis: 'y'` in the bar chart options. Chart.js then places the categories on the vertical axis and the values on the horizontal axis. The `labels` still go in the same place in the data object.

## 29: How do you stack bars or lines?

Set `stacked: true` on both the category and the value scale. Without the category scale setting, the bars stack on the value scale only, which usually looks wrong.

```typescript
readonly options: ChartOptions<'bar'> = {
  scales: {
    x: { stacked: true },
    y: { stacked: true },
  },
};
```

## 30: How do you add axis titles?

Add a `title` object to each scale. Set `display` to `true` and give `text`. The title is drawn next to the axis, and Chart.js reserves space for it automatically.

## 31: How do you change the size of the doughnut hole?

Set the `cutout` option. It accepts a percentage string such as `'60%'` or a pixel value. The default is 50 percent. `cutout` belongs to doughnut charts, so it is typed as `ChartOptions<'doughnut'>`.

## 32: How do you make a line chart curved?

Set `tension` on the dataset, not on the chart options. A value of `0.4` gives a smooth curve, and `0` gives straight segments. The value is typed on `ChartDataset<'line'>`.

## 33: How do you fill the area under a line?

Set `fill` on the dataset. Use `true` to fill to the nearest axis, `'origin'` to fill to the zero line, or `'start'` and `'end'` for the axis edges. Combine `fill` with a semi-transparent `backgroundColor` so the grid stays readable.

## 34: What data shape does a scatter chart need?

Each data point is an object with `x` and `y` fields, for example `{ x: 12, y: 40 }`. The scatter type does not use `labels` for positioning, so the x and y values must be numbers, or Chart.js will place them incorrectly.

## 35: What data shape does a bubble chart need?

Each point is an object with `x`, `y` and `r`. The `r` value is the radius of the bubble. Chart.js scales the bubble size, so the `r` values are relative to each other and not pixel sizes.

## 36: How do you configure a radar chart scale?

Radar charts use a single radial scale called `r`. Put radial options such as `beginAtZero` or `pointLabels` under `options.scales.r`. Using `x` or `y` on a radar chart does nothing.

## 37: How do you set colors for a dataset?

Set `backgroundColor` for filled elements such as bars and slices, and `borderColor` for lines and outlines. Both can be a single color or an array with one color per data point. If you leave them out, Chart.js uses its default palette, which ng2-charts does not change.

## 38: How does the chart size itself?

By default `responsive` is `true`, so the chart fills its parent element and redraws when the parent resizes. Chart.js keeps the aspect ratio unless you set `maintainAspectRatio: false`, in which case the parent must have a height. Set `aspectRatio` to control the proportions.

## 39: Why does a responsive chart appear as a thin strip or disappear?

The most common cause is a parent with no height when `maintainAspectRatio` is `false`. The canvas fills its parent, so a parent with a height of zero produces a chart with no visible area. Give the parent an explicit height, or keep the aspect ratio.

## 40: How do you draw a chart at a fixed size?

Set `responsive: false` in the options, and set the `width` and `height` attributes on the canvas element. Chart.js then uses those dimensions and ignores its parent. This is useful for charts that must print at a fixed size.

## 41: What does options.plugins.legend.onClick do?

It replaces the default behavior when a legend label is clicked. The default hides or shows the matching dataset. A custom handler lets you, for example, navigate to a detail view. Set it in the options object, not in an Angular output.

## 42: How do you format tick labels as currency?

Use the `ticks.callback` option on the value scale. Format the value with `Intl.NumberFormat`, which also respects the user's locale when you pass one. The callback receives the tick value as its first argument.

```typescript
const currency = new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' });

readonly options: ChartOptions<'line'> = {
  scales: {
    y: { ticks: { callback: (value) => currency.format(Number(value)) } },
  },
};
```

## 43: How do pie chart slices get their names?

Pie charts take labels from the `labels` array of the data object, one per slice, in the same order as the values in the dataset. These labels show in the legend and in tooltips.

## 44: How do you type chart data in TypeScript?

Import `ChartData` from `chart.js` and give it the chart type, the value type and the label type. For a bar chart with numeric values and string labels, use `ChartData<'bar', number[], string>`. The type checker then catches mismatched values before the chart runs.

## 45: When should you use ChartConfiguration instead of ChartData?

`ChartData` describes only the data. `ChartConfiguration` describes the whole chart: the type, the data and the options. The directive takes these pieces as separate inputs, so you usually type each input separately. Use `ChartConfiguration<'line'>` when you build the complete object in one place, for example for a helper that returns a chart setup.

## 46: How do you show values on top of bars?

Chart.js does not draw value labels by itself. Install the `chartjs-plugin-datalabels` package and register it with `withDefaultRegisterables(DataLabelsPlugin)`. The data labels are then configured under `options.plugins.datalabels`.

## 47: What is the difference between a click on a data point and a click on empty space?

A click on a data point puts that element in the `active` array of `chartClick`. A click on empty space gives an empty array. Always check the array length before you use the first element, or you may read `undefined` as a data point.

## 48: What happens if you set options.onClick yourself?

Your `onClick` replaces the handler that ng2-charts uses to emit `chartClick`. The output stops firing, and your function runs instead. The same rule applies to `onHover` and `chartHover`. Use the outputs when you want to keep Angular's event flow.

## 49: How do you show gaps where data is missing?

Chart.js leaves a break in a line where a value is `null` or missing, because `spanGaps` defaults to `false`. Set `spanGaps: true` on the dataset to connect the points on either side of the gap. Pass `null` as the value for the missing point in the dataset `data` array.

## 50: What is the purpose of the datasets array?

Each dataset is one series in the chart, with its own `data`, `label`, colors and type-specific options. The chart shows one legend entry per dataset, and a dataset can be hidden on its own. Keep the order stable, since `hideDataset` and `isDatasetHidden` use the dataset index.

# Moderate Questions (51-100)

## 51: How does ngOnChanges decide between a full render and an update?

The directive rebuilds the chart when `type` is among the changed inputs, or when every changed input is on its first change. In all other cases it patches the existing Chart.js instance. It swaps in the new data, merges the new options, and calls `update()`. This is why changing data is cheap, while changing the type is a full redraw.

## 52: Why does changing the chart type destroy and recreate the chart?

Chart.js binds the chart type to its controllers and scales when the instance is created, so it cannot switch types in place. The directive detects a changed `type` input and calls `render()`, which destroys the old instance first. Expect a new animation and a fresh set of event listeners when the type changes.

## 53: How do you refresh a chart after an HTTP response arrives?

Assign a new `ChartData` object to the component property that the template binds. A new object reference is the signal that the input changed. Mutating the old object does work in some cases, covered later, but assigning a new object is the most predictable choice.

```typescript
import { Component, inject, OnInit, signal } from "@angular/core";
import { HttpClient } from "@angular/common/http";
import { ChartData } from "chart.js";

@Component({
  selector: "app-orders",
  template: `<canvas baseChart type="bar" [data]="chartData()"></canvas>`,
})
export class OrdersComponent implements OnInit {
  private readonly http = inject(HttpClient);
  readonly chartData = signal<ChartData<"bar", number[], string>>({
    labels: [],
    datasets: [],
  });

  ngOnInit(): void {
    this.http
      .get<{ day: string; total: number }[]>("/api/orders/daily")
      .subscribe((rows) => {
        this.chartData.set({
          labels: rows.map((r) => r.day),
          datasets: [{ label: "Orders", data: rows.map((r) => r.total) }],
        });
      });
  }
}
```

## 54: Why does mutating data.datasets sometimes update the chart, and when do you still need a new object?

The directive wraps plain data objects, so direct changes to `chart.data.labels` and `chart.data.datasets` still reach the input you bound. This works for quick edits, but it relies on the directive's internal wrapper. Replacing the whole object is clearer, and it is required when several charts share one data object, because a new object updates only the chart that receives it.

## 55: How do you replace the options object safely?

Create a new object with the spread operator, and keep the nested objects you do not change. Assign the result to the bound property. This gives the directive a new reference, so it merges the new options and redraws the chart.

```typescript
readonly options: ChartOptions<'line'> = { plugins: { legend: { display: true } } };

toggleGrid(on: boolean): void {
  this.options = {
    ...this.options,
    scales: { y: { grid: { display: on } } },
  };
}
```

## 56: Why does calling update after an in-place options change have no effect?

`update()` redraws from the configuration the chart already holds. The directive copies the options into that configuration only when the input reference changes. Editing a nested property of the same object does not change the reference, so the new value is not read. Replace the options object, as in the previous question, and the change applies.

## 57: Can you combine the data input with the labels and datasets inputs?

You can bind them together, but the directive uses `data` and ignores `labels` and `datasets` when `data` is set. A developer who binds all three is likely to see one of them not applied. Pick one approach per chart: either a complete `data` object, or `labels` with `datasets`.

## 58: How do you handle the change to isDatasetHidden in version 12?

In version 11, `isDatasetHidden` returned `undefined` for a dataset that had never been toggled. Version 12 returns a real boolean for existing datasets, so code that checked for `undefined` must check for `false` or `true` instead. If you need to know whether a user explicitly toggled a dataset, read `chart.getDatasetMeta(index).hidden` directly, where an unset override is `null`.

## 59: How do you navigate with the Router when a chart element is clicked?

Subscribe to `chartClick` in the template, read the dataset and point indices from `active`, and call `Router.navigate`. Keep the lookup logic in the component, so that the template stays small and the navigation can be unit tested.

```typescript
import { Component, inject } from "@angular/core";
import { Router } from "@angular/router";
import { ActiveElement } from "chart.js";
import { BaseChartDirective } from "ng2-charts";

@Component({
  selector: "app-regions",
  imports: [BaseChartDirective],
  template: `<canvas
    baseChart
    type="bar"
    [data]="data"
    (chartClick)="onClick($event)"
  ></canvas>`,
  styles: [
    `
      :host {
        display: block;
        height: 320px;
      }
    `,
  ],
})
export class RegionsComponent {
  private readonly router = inject(Router);
  readonly regions = ["north", "south", "east", "west"];
  readonly data = { labels: this.regions, datasets: [{ data: [4, 9, 6, 2] }] };

  onClick({ active }: { active?: object[] }): void {
    const hit = active?.[0] as ActiveElement | undefined;
    if (hit) {
      this.router.navigate(["/regions", this.regions[hit.index]]);
    }
  }
}
```

## 60: Why do chart events run inside the Angular zone?

The directive wraps each emit in `zone.run()`, so an event handler that updates a plain property or a signal triggers change detection as usual. Chart.js itself runs its animations and hover logic outside the zone, which avoids a change detection pass for every frame. Events are the boundary where chart code calls back into the application.

## 61: Why are render and update called outside the Angular zone?

Chart.js runs an animation loop with `requestAnimationFrame`, and each frame would otherwise trigger change detection for the whole application. The directive calls `runOutsideAngular` around `render()` and `update()` to avoid that. The cost of the design is that code you run inside those callbacks must not expect the view to refresh on its own.

## 62: How do you handle a click on empty space in a chart?

Check the `active` array before you read it. A click on empty space produces an empty array, and in some cases `active` is `undefined`. Return early when the first element is missing, so your handler does not act on a stale index.

## 63: How do you add a plugin to one chart only?

Pass the plugin in the `plugins` input. The directive keeps its own plugin list, so the plugin applies to this chart and no other. Define the plugin as a constant or a stable object, so the reference does not change on every change detection pass.

```typescript
import { Plugin } from "chart.js";

const targetLine: Plugin<"line"> = {
  id: "targetLine",
  afterDatasetsDraw(chart) {
    const y = chart.scales["y"].getPixelForValue(100);
    const { ctx, chartArea } = chart;
    ctx.save();
    ctx.strokeStyle = "red";
    ctx.beginPath();
    ctx.moveTo(chartArea.left, y);
    ctx.lineTo(chartArea.right, y);
    ctx.stroke();
    ctx.restore();
  },
};

export const plugins = [targetLine];
```

## 64: How do you install and register chartjs-plugin-datalabels?

Install the package with `npm install chartjs-plugin-datalabels`. Import its default export and pass it to `withDefaultRegisterables`, which registers it globally for all charts. Then configure it under `options.plugins.datalabels`. The package's typings add that option key, so the options object type-checks.

```typescript
import { provideCharts, withDefaultRegisterables } from "ng2-charts";
import DataLabelsPlugin from "chartjs-plugin-datalabels";

export const appConfig = {
  providers: [provideCharts(withDefaultRegisterables(DataLabelsPlugin))],
};
```

## 65: How do you turn tooltips off at runtime?

Replace the options object with one that sets `plugins.tooltip.enabled` to `false`. Use the spread operator to keep the other options. Setting the value on the existing object does not work, because the directive reads the nested values only when the reference changes.

## 66: How do you enable decimation for a large line chart?

Set `parsing: false` and a linear x scale, and provide sorted `{ x, y }` points. Then turn on the decimation plugin with the `lttb` algorithm and a threshold. The README example starts decimating above 150 points on Chart.js 4.

```typescript
import { ChartOptions } from "chart.js";

export const options: ChartOptions<"line"> = {
  parsing: false,
  scales: { x: { type: "linear" } },
  plugins: {
    decimation: {
      enabled: true,
      algorithm: "lttb",
      samples: 100,
      threshold: 150,
    },
  },
};
```

## 67: How do you set up dark mode with ThemeService?

Inject `ThemeService` and call `setColorschemesOptions` with the options you want to apply on top of every chart. Pass `undefined` to clear them. Each chart that uses the directive subscribes to the service and redraws when the value changes.

```typescript
import { Component, inject } from "@angular/core";
import { ThemeService } from "ng2-charts";

@Component({
  selector: "app-theme-toggle",
  template: `<button (click)="toggle()">Toggle theme</button>`,
})
export class ThemeToggleComponent {
  private readonly theme = inject(ThemeService);
  private dark = false;

  toggle(): void {
    this.dark = !this.dark;
    this.theme.setColorschemesOptions(
      this.dark
        ? { plugins: { legend: { labels: { color: "white" } } } }
        : undefined,
    );
  }
}
```

## 68: Why do axis colors need setting on each cartesian chart in a dark theme?

A theme that sets global scale options also adds x and y scales to pie and doughnut charts, which have no visible axes. Chart-specific options take precedence over the theme. If one view shows both bar charts and doughnut charts, set the scale colors on each bar chart and keep the theme for the legend and text.

## 69: How do you reduce the bundle size by registering only the components you need?

Pass a list of registerables to `provideCharts` in place of `withDefaultRegisterables`. Import the components you use, for example `LineController`, `LineElement`, `PointElement`, `LinearScale`, `CategoryScale` and `Tooltip`, and include only those. Charts that use a component you did not register will fail or draw nothing, so test each chart type after the change.

```typescript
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
import { provideCharts } from "ng2-charts";

export const appConfig = {
  providers: [
    provideCharts({
      registerables: [
        LineController,
        LineElement,
        PointElement,
        LinearScale,
        CategoryScale,
        Tooltip,
        Legend,
      ],
    }),
  ],
};
```

## 70: How do you set global Chart.js defaults through provideCharts?

Put the defaults in the `defaults` field of the configuration. The directive applies them with `defaults.set()` when it is constructed. Use this for values that every chart should share, such as the font family or the default animation duration.

```typescript
import { provideCharts, withDefaultRegisterables } from "ng2-charts";

export const appConfig = {
  providers: [
    provideCharts(withDefaultRegisterables(), {
      defaults: {
        font: { family: "Inter, sans-serif" },
        animation: { duration: 300 },
      },
    }),
  ],
};
```

## 71: How do you export a chart as a PNG?

Call `toBase64Image()` on the directive and turn the data URL into a download link. The method returns `undefined` when no chart exists, so check the result. Chart.js renders at the canvas resolution, so the exported image matches what is on screen.

```typescript
import { Component, viewChild } from "@angular/core";
import { BaseChartDirective } from "ng2-charts";

@Component({
  selector: "app-export",
  imports: [BaseChartDirective],
  template: `<canvas baseChart type="pie" [data]="data"></canvas
    ><button (click)="save()">Save</button>`,
})
export class ExportComponent {
  readonly chart = viewChild.required(BaseChartDirective);
  readonly data = { labels: ["A", "B"], datasets: [{ data: [1, 2] }] };

  save(): void {
    const url = this.chart().toBase64Image();
    if (!url) return;
    const link = document.createElement("a");
    link.href = url;
    link.download = "chart.png";
    link.click();
  }
}
```

## 72: How do you feed chart data from signals?

Compute the `ChartData` object with `computed()`, and bind the computed signal to `[data]` with a call in the template. The directive receives a new object each time a source signal changes, so the chart updates without extra code. Keep the computed function pure, so it can run without side effects.

## 73: How do you defer chart creation until the chart is visible?

Wrap the canvas in `@defer (on viewport)`. The canvas and the directive are created only when the placeholder scrolls into view, which saves the cost of drawing many charts at page load. Provide a `@placeholder` with the same height as the chart, so the layout does not jump.

## 74: How do you resize a chart when its container changes size?

The default `responsive: true` option already handles most cases, because Chart.js observes the parent element and redraws. If the container changes size through a CSS transition or a split pane, call `chart.resize()` after the transition ends. Get the Chart.js instance from the directive's `chart` property.

## 75: How do you change the chart type at runtime?

Bind `type` to a property and change that property. The directive then calls `render()` and creates a new Chart.js instance with the same data and options. Keep the data compatible with the new type: a pie chart needs one value per slice, while a line chart needs labelled datasets.

```typescript
import { ChartType } from "chart.js";

export class ChartTypeSwitcher {
  readonly types: ChartType[] = ["bar", "line"];
  type: ChartType = "bar";

  switchType(): void {
    this.type = this.type === "bar" ? "line" : "bar";
  }
}
```

## 76: How do you test a component that contains a chart?

Import the component and provide the chart configuration in `TestBed`, then check the data the component passes to the chart, not the pixels on the canvas. In most tests the chart itself is not the thing under test. You can also stub the directive, as shown later, so the test does not need a canvas at all.

## 77: Why do chart tests fail or stay empty in jsdom?

jsdom does not implement the canvas API. `getContext('2d')` returns no context, so the directive's `ctx` is missing and `render()` does nothing, and `chart` stays `undefined`. Tests that expect a Chart.js instance need a real browser, or a canvas implementation installed for Node.

## 78: How do you replace BaseChartDirective with a stub in unit tests?

Use `TestBed.overrideComponent` to remove the real directive and add a stub with the same selector and inputs. The stub records the values it receives, and no canvas or Chart.js code runs. This keeps the test focused on the component logic.

```typescript
import { Component, Directive, input } from "@angular/core";
import { TestBed } from "@angular/core/testing";
import { BaseChartDirective } from "ng2-charts";
import { RevenueChartComponent } from "./revenue-chart.component";

@Directive({ selector: "canvas[baseChart]" })
class ChartStubDirective {
  readonly type = input<string>();
  readonly data = input<unknown>();
}

TestBed.configureTestingModule({ imports: [RevenueChartComponent] });
TestBed.overrideComponent(RevenueChartComponent, {
  remove: { imports: [BaseChartDirective] },
  add: { imports: [ChartStubDirective] },
});
```

## 79: How do you get the directive instance inside a test?

Query it from the fixture after `detectChanges()`, using `viewChild` on the component, or `fixture.debugElement.query(By.directive(BaseChartDirective))`. The second form works even when the component does not expose a view query. Either way, the `chart` property is `undefined` in jsdom, so check the directive's inputs rather than the Chart.js instance.

## 80: How do you test that a chart click calls your handler?

Call the handler with a fake `active` array, rather than trying to click a canvas position. Test the translation from element index to label or route in the component, since that is where the logic lives. In a browser test you can click the canvas at known coordinates, but those tests are slower and more fragile.

## 81: How do you assert that the chart received the expected data?

The simplest check reads the signal or property that feeds the input, since that is what the component controls. When you need the directive itself, get it from the element's injector: `fixture.debugElement.query(By.directive(BaseChartDirective)).injector.get(BaseChartDirective)`. Use `componentInstance` only for components, because the directive is not one.

## 82: How do you run chart tests in a real browser?

Use a browser-based runner such as Vitest browser mode or Playwright-based end-to-end tests. In a real browser the canvas is available, so `render()` creates a Chart.js instance, and you can check `chart.data` and the number of datasets. Keep these tests few, because they are slow compared with unit tests.

## 83: How do you handle a chart inside a hidden tab or a display: none container?

Chart.js measures the parent when it draws, and a parent with `display: none` has zero size. The chart may appear blank or wrongly sized when the tab opens. Call `chart().chart?.resize()` when the tab becomes visible, or render the chart only when the tab is active with `@if`.

## 84: How do you render charts on the server with Angular SSR?

Use the directive as usual. On the server, the canvas element is rendered as HTML, but the directive skips creating the chart, because `isPlatformBrowser` is false. Do not read `chart` or call `toBase64Image` during server rendering, since they return `undefined` there.

## 85: What do users see when a chart is server rendered?

They see an empty canvas or the element size you gave it, until the browser runs the application and creates the Chart.js instance. Reserve the space with a fixed height on the parent, so the page does not shift when the chart draws. A static image of the chart can serve as a placeholder for search engines and slow connections.

## 86: How do you avoid hydration problems around a canvas?

A canvas has no children to match, so hydration usually works, but any markup that changes between server and browser can cause a mismatch. Keep the chart data identical on both sides, and do not generate random ids or timestamps in the template. Read the browser-only values, such as the window width, inside `afterNextRender`.

## 87: What is ng2-charts-schematics, and should you use it?

It is an older, separate package with generators that use an outdated schema. The README tells users to follow the current `ng add` or manual setup instead. For a new project, skip the legacy generators and write the component by hand or with `ng generate component`.

## 88: How do you migrate from NgChartsModule?

Since version 6, the library exposes `BaseChartDirective` as a standalone directive. Import it in each component that uses a chart, or in the module that declares it. Replace the module-level chart registration with `provideCharts(withDefaultRegisterables())` in the application providers. The `NgChartsModule` import is removed.

```typescript
// Before: NgChartsModule in an NgModule
// After: standalone import and application-level providers
import { ApplicationConfig } from "@angular/core";
import { provideCharts, withDefaultRegisterables } from "ng2-charts";

export const appConfig: ApplicationConfig = {
  providers: [provideCharts(withDefaultRegisterables())],
};
```

## 89: What dependency changes came with version 12?

Version 12 removed the `@angular/cdk` peer dependency. If your application imports `@angular/cdk` or `@angular/forms` directly, declare those packages in your own `package.json` at a version that matches your Angular installation. The library itself depends on `es-toolkit` and `tslib`, which the package manager installs for you.

## 90: How do you choose the right ng2-charts major for an Angular version?

Use the compatibility table in the README. Angular 22 uses ng2-charts 12 (or 11), Angular 21 uses 10.x, and Angular 18 uses 7.x. Pick the major that matches your Angular major, because the peer dependencies on `@angular/core` will reject a mismatch during install.

## 91: Why should you declare the packages you import in your own package.json?

Libraries list their dependencies as peers, which means your application must provide them. If you import `@angular/forms` but do not declare it, the build may succeed on one machine and fail on a clean install. Declaring each imported package makes the version explicit and keeps it aligned with the Angular release you run.

## 92: What does ngOnDestroy clean up?

It destroys the Chart.js instance, which removes its listeners, animations and canvas state, and it clears the reference held by `chart`. It also unsubscribes from the `ThemeService` subscription. You do not need to clean up anything in the component itself, unless you added your own subscriptions or timers.

## 93: Why must you not create a second Chart on a canvas that already has one?

Chart.js keeps track of which canvas it draws on, and it refuses to reuse a canvas that still has a live chart. The error reads "Canvas is already in use. Chart with ID ... must be destroyed before the canvas ... can be reused." The directive destroys its own chart before rendering again, so this error usually means you created a Chart.js instance by hand on the same canvas.

## 94: How do you show a loading state before data arrives?

Wrap the canvas in `@if` and show a placeholder until the data is ready. The directive is created only when the canvas is created, so it receives the full data on its first render. This avoids drawing an empty chart and then animating it to the real values.

```html
@if (chartData(); as data) {
<canvas baseChart type="line" [data]="data"></canvas>
} @else {
<div class="chart-placeholder" aria-busy="true">Loading chart</div>
}
```

## 95: How do you keep a chart in sync with a reactive form control?

Subscribe to `valueChanges` on the control, or use `toSignal` to turn it into a signal. Map the value to a new `ChartData` object in the handler, and assign it to the bound property. A new object on each change is the signal the directive needs.

## 96: How do you make a chart resize with the browser window?

Keep `responsive: true` and give the parent element a size that depends on the viewport. Chart.js watches the parent's size and redraws when it changes, so window resizes are handled without extra code. Avoid fixed pixel widths on the canvas, because they stop the chart from adapting.

## 97: How do you make a chart accessible to screen readers?

A canvas has no accessible content by itself, so set `role="img"` and a descriptive `aria-label` on the canvas element. Describe the main finding in the label, for example the highest and lowest values. Pair the chart with a visible or screen-reader-only summary, since a single label cannot convey every value.

```html
<canvas
  baseChart
  type="bar"
  [data]="data"
  role="img"
  aria-label="Monthly orders. Highest in March with 180, lowest in January with 120."
></canvas>
```

## 98: How do you format axis labels and tooltips for a locale?

Build an `Intl.NumberFormat` or `Intl.DateTimeFormat` in the component for the user's locale, and call it from the tick callback and the tooltip callbacks. Doing the formatting yourself makes the output explicit, instead of relying on defaults. Build the formatter once and reuse it, so a locale switch only needs a new formatter and a redraw.

## 99: How do you give screen reader users the chart data?

Render the same values in an HTML table next to the chart, and hide the table visually with a screen-reader-only class if the chart is decorative for sighted users. The table is the accessible version of the data, and it is easier to test than the canvas.

## 100: How do you limit axis ticks to whole numbers?

Set `ticks.precision` to `0` on the value scale. This stops Chart.js from placing ticks at fractional values, which look odd for counts such as the number of orders. You can also set `stepSize` when you need a fixed spacing between ticks.

# Advanced Questions (101-150)

## 101: How does the directive wrap data so that the chart can update in place?

For plain objects, the directive builds a live container whose `labels` and `datasets` fields read and write through to the object you bound. Chart.js then works with the container, and your object stays the source of truth. Writable class instances are used as they are, so their identity and methods survive. This is why a plain object edit and a class instance edit behave slightly differently.

## 102: Why do writable class instances keep their identity?

Plugins and helper methods often depend on the class of the data object, and wrapping it would hide those methods from Chart.js. The directive therefore uses a writable class instance directly and skips the wrapper. A consequence is that changes made inside the instance do not arrive as an input change, so call `update()` on the directive after editing them.

## 103: In what order does the directive merge options?

The merge runs in four steps: the directive's own `onHover` and `onClick` handlers, then the theme overrides, then the `options` input, and finally the `legend` flag. Later entries overwrite earlier ones. Knowing the order explains why the `options` input can override a theme, and why `legend` always wins over `options.plugins.legend.display`.

## 104: How do theme overrides interact with per-chart options?

Theme overrides sit below the `options` input in the merge, so a chart's own option always wins over the theme for the same key. The theme is still stored separately, so clearing it later removes only its own values. This is the reason to set colors on a specific chart when a theme and a chart option disagree.

## 105: How does clearing a theme restore the previous scale values?

When a theme changes, the directive records the scale defaults it saw before the theme was applied. Clearing the theme removes the values that match the theme, and it keeps the rest. The removal is done by comparing values, so a chart option that happens to equal a theme value may also be removed, which is worth testing when you set both.

## 106: Why does clearing a theme sometimes remove axes?

A theme can add scales that the chart did not have, for example a y axis with a custom color. Version 12 changed this on purpose: clearing a theme now removes the axes it added, and the upgrade notes list this as a behavior to review. If your app relied on leftover axes after clearing, add those scales to the chart's own options.

## 107: How does the plugin list behave when you replace the plugins input?

Plugins added directly to the live Chart.js instance stay in place, unless the new input contains a plugin with the same `id`. In that case the input plugin wins. Removing a plugin from the bound array removes it from the chart, but only the plugins the directive owns, not the ones added in code.

## 108: How does the directive avoid work when no one listens to its events?

The hover and click handlers check `observed` and `observers` on the `EventEmitter` before they call `zone.run()` and emit. If nothing is subscribed, the handler returns right away, so no change detection runs. A chart in a large dashboard that has no click handler therefore adds almost no event overhead.

## 109: Why does the Chart.js instance get created inside runOutsideAngular?

Creating the chart registers Chart.js listeners and starts animations, and those would otherwise each run change detection. Creating it outside the zone keeps those callbacks away from Angular's scheduler. When a callback needs the application state, the directive re-enters the zone explicitly, which is the reason the event emitters use `zone.run()`.

## 110: How does the directive decide whether it runs in a browser?

It reads `PLATFORM_ID` and calls `isPlatformBrowser` in the constructor, and stores the result. Every method that touches the canvas checks that flag first, which is why the same component works in server rendering without a `window` check. If you add your own code around the chart, check the same platform flag before using browser APIs.

## 111: How do you use strict template typing with BaseChartDirective?

The directive takes three generics: the chart type, the data point type and the label type. Pass them through a view query, so the typed `chart` and `hideDataset` methods are available without casts.

```typescript
import { Component, viewChild } from "@angular/core";
import { BaseChartDirective } from "ng2-charts";

@Component({
  selector: "app-typed-chart",
  imports: [BaseChartDirective],
  template: `<canvas baseChart type="line" [data]="series"></canvas>`,
})
export class TypedChartComponent {
  readonly series = { labels: ["a", "b"], datasets: [{ data: [1, 2] }] };
  readonly chart =
    viewChild.required<BaseChartDirective<"line", number[], string>>(
      BaseChartDirective,
    );
}
```

## 112: How do you type an options object for a specific chart?

Use `ChartOptions<'bar'>` or the matching type. The options type is a union over all chart types, so an untyped object literal can accept options that a bar chart ignores. Declaring the type makes the compiler catch a line-only key, such as `tension`, on the wrong chart.

## 113: How do you register and use a custom chart type?

Write a controller that extends the Chart.js dataset controller, register it with `Chart.register`, and extend the `ChartTypeRegistry` interface so the new name type-checks in `type`. Then pass the registered controller through `withDefaultRegisterables` or a custom registerables list. The directive accepts the new name because it passes `type` straight to Chart.js.

## 114: How do you derive ChartData with computed and avoid redundant updates?

Build the object in a `computed()` from the source signals. A computed re-runs only when a signal it read changes, so a timer that writes unrelated state does not rebuild the chart data. The result is a new object each time it runs, which is what the directive needs, but it also means every run triggers an update. When two results are value-equal, pass a custom `equal` function to `computed` so that the chart is not redrawn for nothing.

```typescript
import { Component, computed, signal } from "@angular/core";
import { ChartData } from "chart.js";

@Component({
  selector: "app-live-totals",
  template: `<canvas baseChart type="bar" [data]="chartData()"></canvas>`,
})
export class LiveTotalsComponent {
  readonly rows = signal<{ name: string; total: number }[]>([]);
  readonly chartData = computed<ChartData<"bar", number[], string>>(() => ({
    labels: this.rows().map((r) => r.name),
    datasets: [{ label: "Total", data: this.rows().map((r) => r.total) }],
  }));
}
```

## 115: How does OnPush change detection interact with the directive?

The directive only sees changes that arrive through its inputs, so under OnPush a new reference must reach the template binding. A mutation to an object that is already bound is invisible to the directive. Signals and immutable updates avoid both problems. Most dashboards using OnPush bind the chart to a signal, which makes the update path explicit.

## 116: How do you structure a dashboard with many charts for performance?

Give each chart its own component, use OnPush, and bind each chart to only the data it shows. Defer charts below the fold with `@defer`, and use a shared registration so Chart.js is set up once. Avoid recomputing every chart's data on each keystroke or timer tick, since each new object triggers an update.

## 117: How do you stream new points into a line chart?

Push the new point into the dataset, drop the oldest one, and call `update` with the `'none'` mode, so the chart skips the animation on every tick. Keep the array length fixed, so the x axis does not grow forever. Use a `setInterval` or a WebSocket callback, and run the update outside Angular when the rate is high.

```typescript
import { BaseChartDirective } from "ng2-charts";

const MAX_POINTS = 60;

export function pushPoint(
  chart: BaseChartDirective<"line", number[], string>,
  value: number,
): void {
  // chart.chart is the live Chart.js instance, so edit its data object
  const data = chart.chart?.data;
  const dataset = data?.datasets[0];
  if (!data || !dataset) return;
  dataset.data.push(value);
  data.labels?.push(new Date().toLocaleTimeString());
  if (dataset.data.length > MAX_POINTS) {
    dataset.data.shift();
    data.labels?.shift();
  }
  chart.update("none");
}
```

## 118: What do the update modes 'none' and 'resize' do?

`'none'` applies the new data and options without running the animations, which is the right choice for frequent updates. `'resize'` is the mode Chart.js uses when the canvas size changes, so it updates the layout without the usual data animation. Pass a mode only when you know the intent, because the default animates every change.

## 119: How do two charts that share one data object behave?

If both charts bind the same plain object, a mutation to that object reaches both charts on their next update. Replacing the object on one chart only changes that chart, because the other still holds the old reference. The README calls this out explicitly, so supply a new object to the chart you want to change and leave the shared one alone.

## 120: How do you keep dataset visibility across data refreshes?

Visibility is stored in the Chart.js dataset metadata, so a refresh that replaces the datasets can reset it. Keep the hidden labels in your own component state, and reapply them with `hideDataset` after each refresh. Keying the state by label, not by index, keeps it correct when the series order changes.

## 121: What are the security risks with HTML in tooltips and labels?

Chart.js draws labels and tooltip text on a canvas, so the text is never parsed as HTML. The risk appears when you move labels into the DOM with an external legend or tooltip, and write them with `innerHTML`. Angular sanitizes template bindings, but direct DOM writes bypass that. Use `textContent`, or pass the values through Angular's own bindings.

## 122: How do you build an external HTML tooltip without innerHTML?

Create the elements with `document.createElement`, set each text value with `textContent`, and append them to a container. Position the container from the tooltip model that Chart.js passes to the `external` callback. This keeps user-supplied labels from becoming markup.

```typescript
import { ChartOptions, TooltipModel } from "chart.js";

const external = (context: {
  chart: unknown;
  tooltip: TooltipModel<"bar">;
}): void => {
  const container = document.getElementById("tooltip");
  if (!container) return;
  const title = context.tooltip.title[0] ?? "";
  container.replaceChildren();
  const heading = document.createElement("strong");
  heading.textContent = title;
  container.append(heading);
};

export const options: ChartOptions<"bar"> = {
  plugins: { tooltip: { enabled: false, external } },
};
```

## 123: How do you handle user-supplied labels safely?

Treat them as text everywhere. On the canvas, Chart.js draws them as text, so markup stays visible as characters. In the DOM, avoid `innerHTML` and any template binding that marks values as trusted. Validate or cap the length of user input before it reaches the chart, since long labels can crowd the axis.

## 124: How do you use ng2-charts 12 with Chart.js 3.4?

The peer range accepts Chart.js 3.4 as well as 4.x, so install `chart.js@3.4` if your project is pinned there. Register the components with `withDefaultRegisterables` as usual. Check each Chart.js option you use against the 3.4 documentation, since options added in 4.x will not exist on 3.4, and the decimation settings differ as explained in the next question.

## 125: How does decimation differ between Chart.js 3.4 and Chart.js 4?

On Chart.js 4 you can set a `threshold` to control when decimation starts. On Chart.js 3.4 the threshold option is not used, and decimation starts at four times the available width. Omit the option on 3.4, and set it explicitly on 4 so the behavior is the same on every machine.

## 126: When should you choose ng2-charts over ngx-echarts?

Choose ng2-charts when the charts are standard cartesian, pie or radar charts, your team already knows Chart.js, and you want a thin wrapper with few moving parts. ngx-echarts fits better when you need ECharts-specific chart types, such as heatmaps with geographic maps or complex graph layouts. Compare the two on your real data volume, since the answer depends on the chart types you need more than on any benchmark.

## 127: What license do ng2-charts and Chart.js use?

ng2-charts is published under the MIT license, as its README and LICENSE file state. Chart.js is also MIT licensed. Check the license files of the exact versions you install, and of any plugins you add, since plugins such as data label packages have their own licenses.

## 128: How does ng2-charts behave in a zoneless Angular application?

The directive injects `NgZone` and calls `zone.run` for its outputs. In a zoneless app the zone is still present, and the calls are harmless. Your handlers still trigger change detection when they write to signals, which is the reliable way to update state from a chart event. Use signals for the bound data, so the chart and the template update through the same path.

## 129: How do you debug the "Canvas is already in use" error?

The error means two Chart.js instances are bound to the same canvas, and one was not destroyed. With ng2-charts, the most likely cause is a manual `new Chart(canvas)` call that runs alongside the directive, or a directive that was copied into a template twice on the same element. Search the code for `new Chart(`, and check that each canvas appears once in the rendered DOM.

## 130: Why does a chart appear blank after a route change?

Navigating away destroys the component and its directive, and navigating back creates them again. A blank chart usually means the data was not ready when the canvas was created, or the parent had no height when the chart first drew. Resolve the data in a route resolver or with `@if`, and give the container an explicit height.

## 131: How do you avoid memory leaks with many charts?

Make sure each chart is destroyed when its component is destroyed, which the directive does for you. Avoid creating Chart.js instances by hand, and avoid keeping references to chart objects in long-lived services. Take a heap snapshot after navigating back and forth, and check that the detached chart and canvas objects are gone.

## 132: Why do charts flicker when the options are a getter?

A getter that returns a new object on each call gives the directive a new reference during every change detection pass. Each pass then runs `ngOnChanges`, merges the options and calls `update()`, which restarts the animation. Store the options in a field, or compute them with `computed()`, so the reference changes only when the inputs change.

```typescript
// Causes an update on every change detection pass
get options(): ChartOptions<'bar'> {
  return { plugins: { legend: { display: this.showLegend } } };
}

// Stable reference: changes only when showLegend changes
readonly options = computed<ChartOptions<'bar'>>(() => ({
  plugins: { legend: { display: this.showLegend() } },
}));
```

## 133: How do you debug a chart that shows stale values?

Work through the path from data to canvas. Check that the bound property receives a new reference, that the data object you bind is the one you edit, and that in-place edits to plain arrays are followed by `update()`. Log the `chart.chart?.data` object inside the component to confirm what Chart.js holds, since that is the object that gets drawn.

## 134: Why does text on the chart sometimes lay out wrongly on first render?

Chart.js measures text when it draws. If a web font loads after the first render, the measurements use the fallback font, and the labels may overlap or clip. Wait for `document.fonts.ready` before you create the chart, or call `chart.resize()` after the font loads.

```typescript
import { Component, inject, OnInit, viewChild } from "@angular/core";
import { BaseChartDirective } from "ng2-charts";

@Component({
  selector: "app-font-aware-chart",
  imports: [BaseChartDirective],
  template: `<canvas baseChart type="bar" [data]="data"></canvas>`,
})
export class FontAwareChartComponent implements OnInit {
  readonly chart = viewChild.required(BaseChartDirective);
  data = { labels: ["A", "B"], datasets: [{ data: [1, 2] }] };

  ngOnInit(): void {
    void document.fonts.ready.then(() => this.chart().chart?.resize());
  }
}
```

## 135: How do you handle a chart with 500,000 points?

Do not send all the points to the browser for a line chart. Aggregate the data on the server into buckets that match the pixel width of the chart, or use decimation with `parsing: false` and sorted `{ x, y }` points. Turn off animations and use the `'none'` update mode for live data. If the requirement stays at that volume, consider a library built for large datasets, since Chart.js draws on a single canvas and is limited by the point count.

## 136: Why does a chart not update after you sort the bound array in place?

Sorting changes the order of the array but not its reference, so the directive sees no input change and does not run `ngOnChanges`. Call `update()` on the directive after the sort. Alternatively, assign a sorted copy to the bound property, which gives the input a new reference and triggers the normal path.

```typescript
sortDescending(): void {
  this.data = {
    ...this.data,
    datasets: this.data.datasets.map((ds) => ({ ...ds, data: [...ds.data].sort((a, b) => b - a) })),
  };
}
```

## 137: How do you export a high-resolution image of a chart?

Set the `devicePixelRatio` option on the chart before you call `toBase64Image()`, for example `2` or `3` for print. The value sets how many canvas pixels are drawn for each CSS pixel. Remember that the on-screen chart changes too, so either export from a separate hidden chart at a larger size, or restore the value afterwards.

## 138: How do you plan an upgrade from ng2-charts 10 to version 12 with Angular 22?

Upgrade Angular first, using the Angular update tooling, so the peer dependencies match. Then install `ng2-charts@12`, and review the version 12 notes: `isDatasetHidden` returns booleans, the theme clearing removes axes it added, and `@angular/cdk` is no longer a peer dependency. Run the chart tests and check each dataset toggle and theme switch by hand.

## 139: How do you write a reusable chart wrapper component?

Create a component that takes the chart type and the data as signal inputs, and forwards them to the `baseChart` directive in its own template. Consumers then use one element everywhere, and you can add shared defaults or click handling in one place. Keep the wrapper thin, so it does not hide Chart.js options that consumers need.

```typescript
import { Component, input } from "@angular/core";
import { ChartConfiguration, ChartOptions, ChartType } from "chart.js";
import { BaseChartDirective } from "ng2-charts";

@Component({
  selector: "app-chart",
  imports: [BaseChartDirective],
  template: `<canvas
    baseChart
    [type]="type()"
    [data]="data()"
    [options]="options()"
  ></canvas>`,
  styles: [
    `
      :host {
        display: block;
        position: relative;
        height: 320px;
      }
    `,
  ],
})
export class AppChartComponent {
  readonly type = input.required<ChartType>();
  readonly data = input.required<ChartConfiguration["data"]>();
  readonly options = input<ChartOptions>({});
}
```

## 140: How do you test dataset visibility?

Call `hideDataset` on the directive, then read `isDatasetHidden` for the same index and expect `true`. Then call it again with `false` and expect `false`. Run this in a real browser, since jsdom does not create a chart. Also check that the legend click still toggles the same dataset.

## 141: How do you draw a custom overlay that matches the chart area?

Use a plugin's `afterDraw` hook, and read the `chartArea` object from the chart instance. It gives the pixel bounds of the plot, excluding axes and legend, so your overlay lines up with the data. Compute positions with the scale's `getPixelForValue`, and save and restore the canvas state around the drawing calls.

## 142: What does the options merge cost on each update?

Each `ngOnChanges` call that involves options runs a deep merge of the internal handlers, the theme, the options input and the legend flag. For a small chart this is negligible, but for dashboards with many charts that update often, the merge adds up. Keep the options object stable, and avoid changing it on every tick when only the data changed.

## 143: How do you handle charts inside a virtualized list?

Render a chart only for the rows that are visible, and let the component go when the row scrolls out. Destroying the component destroys the chart, which frees its canvas and listeners. Pair this with `@defer (on viewport)` so the chart is created as the row enters the view.

## 144: How do you combine bars and lines in one chart?

Set the chart `type` to the base type, usually `bar`, and set `type: 'line'` on each dataset that should be drawn as a line. Chart.js then uses the line controller for that dataset and the bar controller for the rest. Both datasets must share the same scales, so use one value axis for both.

```typescript
import { ChartConfiguration } from "chart.js";

export const mixed: ChartConfiguration<"bar" | "line">["data"] = {
  labels: ["Jan", "Feb", "Mar"],
  datasets: [
    { type: "bar", label: "Sales", data: [120, 180, 150] },
    { type: "line", label: "Target", data: [140, 140, 140] },
  ],
};
```

## 145: How do you build an external legend outside the canvas?

Use `options.plugins.legend.display: false` to hide the built-in legend, then render your own list in the template. After the first render, `chart.legend?.legendItems` holds the label text and colors Chart.js would draw, so you can build your list from it. Call `chart.toggleDataVisibility(index)` from your buttons, followed by `update()`, so the chart and the list stay in step.

## 146: Which registerables do you need for the fill option?

The `fill` option on a line dataset depends on the Filler plugin, so include `Filler` in your registerables. Without it, the fill is silently ignored. Check each option you use against the components you registered, since a missing component often fails quietly rather than with an error.

## 147: How do you combine several theme layers?

`setColorschemesOptions` takes one options object and replaces the previous value, so it does not stack layers. Build the combined object yourself, for example by merging a base theme and a high-contrast layer with a spread. Then pass the result in one call.

## 148: What happens if a chart is destroyed during an animation?

`ngOnDestroy` calls `destroy()` on the Chart.js instance, which stops its animation loop and removes its listeners. The directive also unsubscribes from the theme service. No event handler from the destroyed chart should run afterwards, but a handler that writes to a signal after the component is gone can still cause errors, so keep handlers guarded.

## 149: How do you export a chart set for a printed PDF?

Export each chart with `toBase64Image()` at a raised `devicePixelRatio`, and place the images in a print layout with fixed sizes. Set the same width and height on each chart before the export, so the images match the layout. Generate the PDF in the browser with a print stylesheet, or send the images to a server-side renderer.

## 150: When should you use Chart.js directly instead of ng2-charts?

Use ng2-charts for the normal Angular case, where the chart is bound to component data and needs standard lifecycle handling. Use Chart.js directly when you need to control the canvas outside Angular, for example in a non-Angular widget on the same page, or when you build a highly custom chart that does not fit the input model. In that case, own the instance and destroy it yourself, and avoid mixing it with the directive on the same canvas.
