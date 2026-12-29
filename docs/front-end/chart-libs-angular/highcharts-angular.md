# Highcharts Angular Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 questions and answers about highcharts-angular, the official Highcharts wrapper for Angular: 50 easy, 50 moderate and 50 advanced. The answers target highcharts-angular 5.4.1 with Highcharts 13.1.1 and Angular 22, and they cover the wrapper's providers, component, directive, updates, modules, SSR, testing and migration. Highcharts itself has its own file, so chart options are only covered here where the wrapper depends on them.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is highcharts-angular?](#1-what-is-highcharts-angular)
- [2: What does highcharts-angular add on top of Highcharts?](#2-what-does-highcharts-angular-add-on-top-of-highcharts)
- [3: Which packages do you install for highcharts-angular?](#3-which-packages-do-you-install-for-highcharts-angular)
- [4: Which Angular and Highcharts versions does highcharts-angular 5 support?](#4-which-angular-and-highcharts-versions-does-highcharts-angular-5-support)
- [5: Why does highcharts-angular not depend on highcharts directly?](#5-why-does-highcharts-angular-not-depend-on-highcharts-directly)
- [6: What does provideHighcharts do?](#6-what-does-providehighcharts-do)
- [7: Where do you call provideHighcharts in a standalone Angular app?](#7-where-do-you-call-providehighcharts-in-a-standalone-angular-app)
- [8: What is the difference between HighchartsChartComponent and HighchartsChartDirective?](#8-what-is-the-difference-between-highchartschartcomponent-and-highchartschartdirective)
- [9: How do you add HighchartsChartComponent to a standalone component?](#9-how-do-you-add-highchartschartcomponent-to-a-standalone-component)
- [10: How do you use the highchartsChart directive on a div?](#10-how-do-you-use-the-highchartschart-directive-on-a-div)
- [11: Why does the chart need an explicit height?](#11-why-does-the-chart-need-an-explicit-height)
- [12: Is the options input required?](#12-is-the-options-input-required)
- [13: What is the default constructorType?](#13-what-is-the-default-constructortype)
- [14: Which values can the constructorType input accept?](#14-which-values-can-the-constructortype-input-accept)
- [15: What does the chartInstance output emit?](#15-what-does-the-chartinstance-output-emit)
- [16: How do you get the chart instance to call Highcharts methods?](#16-how-do-you-get-the-chart-instance-to-call-highcharts-methods)
- [17: What happens if you forget to give the element a size?](#17-what-happens-if-you-forget-to-give-the-element-a-size)
- [18: How do you render a minimal line chart with the directive?](#18-how-do-you-render-a-minimal-line-chart-with-the-directive)
- [19: How does the default loader import Highcharts?](#19-how-does-the-default-loader-import-highcharts)
- [20: Why does highcharts-angular use the ESM import path?](#20-why-does-highcharts-angular-use-the-esm-import-path)
- [21: How do you type chart options in TypeScript?](#21-how-do-you-type-chart-options-in-typescript)
- [22: What license applies to highcharts-angular and to Highcharts?](#22-what-license-applies-to-highcharts-angular-and-to-highcharts)
- [23: How do you set global chart options for every chart?](#23-how-do-you-set-global-chart-options-for-every-chart)
- [24: What does the instance option of provideHighcharts do?](#24-what-does-the-instance-option-of-providehighcharts-do)
- [25: Which exports does the highcharts-angular public API give you?](#25-which-exports-does-the-highcharts-angular-public-api-give-you)
- [26: How do you bind series data from a component property?](#26-how-do-you-bind-series-data-from-a-component-property)
- [27: How do you change the chart title from a button click?](#27-how-do-you-change-the-chart-title-from-a-button-click)
- [28: What is a series in Highcharts options?](#28-what-is-a-series-in-highcharts-options)
- [29: What are xAxis and yAxis in the options?](#29-what-are-xaxis-and-yaxis-in-the-options)
- [30: How do you set the chart title and subtitle?](#30-how-do-you-set-the-chart-title-and-subtitle)
- [31: How do you change the chart type?](#31-how-do-you-change-the-chart-type)
- [32: How do you hide the legend?](#32-how-do-you-hide-the-legend)
- [33: What is the tooltip option?](#33-what-is-the-tooltip-option)
- [34: How do you set series colors?](#34-how-do-you-set-series-colors)
- [35: How do you make a chart fill its container width?](#35-how-do-you-make-a-chart-fill-its-container-width)
- [36: What does the credits option do?](#36-what-does-the-credits-option-do)
- [37: What does the exporting module add?](#37-what-does-the-exporting-module-add)
- [38: Why is a chart not rendering inside @if?](#38-why-is-a-chart-not-rendering-inside-if)
- [39: How do you enable the accessibility module?](#39-how-do-you-enable-the-accessibility-module)
- [40: How do you use the chart component with OnPush change detection?](#40-how-do-you-use-the-chart-component-with-onpush-change-detection)
- [41: What is the difference between a series type and the chart constructor?](#41-what-is-the-difference-between-a-series-type-and-the-chart-constructor)
- [42: How do you show a pie chart?](#42-how-do-you-show-a-pie-chart)
- [43: How do you show data labels?](#43-how-do-you-show-data-labels)
- [44: What does plotOptions do?](#44-what-does-plotoptions-do)
- [45: How do you install highcharts-angular and Highcharts with npm?](#45-how-do-you-install-highcharts-angular-and-highcharts-with-npm)
- [46: How do you set a dark theme for charts?](#46-how-do-you-set-a-dark-theme-for-charts)
- [47: What is a point in Highcharts?](#47-what-is-a-point-in-highcharts)
- [48: How do you add categories to an axis?](#48-how-do-you-add-categories-to-an-axis)
- [49: How do you turn off the chart animation?](#49-how-do-you-turn-off-the-chart-animation)
- [50: How do you display a chart next to other content in a grid?](#50-how-do-you-display-a-chart-next-to-other-content-in-a-grid)

### Moderate Questions (51-100)

- [51: How does the wrapper update the chart when options change?](#51-how-does-the-wrapper-update-the-chart-when-options-change)
- [52: What does the deprecated update input do?](#52-what-does-the-deprecated-update-input-do)
- [53: What does the deprecated oneToOne input do?](#53-what-does-the-deprecated-onetoone-input-do)
- [54: How do you update only the data of one series?](#54-how-do-you-update-only-the-data-of-one-series)
- [55: Why does mutating a nested options object not update the chart?](#55-why-does-mutating-a-nested-options-object-not-update-the-chart)
- [56: How do you build options immutably with computed?](#56-how-do-you-build-options-immutably-with-computed)
- [57: What happens to the chart when constructorType changes at runtime?](#57-what-happens-to-the-chart-when-constructortype-changes-at-runtime)
- [58: How do you create a Highcharts Stock chart?](#58-how-do-you-create-a-highcharts-stock-chart)
- [59: How do you load a map with mapChart?](#59-how-do-you-load-a-map-with-mapchart)
- [60: How do you create a Gantt chart?](#60-how-do-you-create-a-gantt-chart)
- [61: What is providePartialHighcharts?](#61-what-is-providepartialhighcharts)
- [62: Where can you provide providePartialHighcharts?](#62-where-can-you-provide-providepartialhighcharts)
- [63: Why is the modules option a factory function and not an array?](#63-why-is-the-modules-option-a-factory-function-and-not-an-array)
- [64: How does the wrapper cache module loads?](#64-how-does-the-wrapper-cache-module-loads)
- [65: What does the timeout option do?](#65-what-does-the-timeout-option-do)
- [66: What happens when a module fails to load?](#66-what-happens-when-a-module-fails-to-load)
- [67: How do you load modules that depend on each other?](#67-how-do-you-load-modules-that-depend-on-each-other)
- [68: How do you load a theme?](#68-how-do-you-load-a-theme)
- [69: How do you enable exporting in an Angular chart?](#69-how-do-you-enable-exporting-in-an-angular-chart)
- [70: How do you configure the exporting module's menu?](#70-how-do-you-configure-the-exporting-modules-menu)
- [71: How do you configure global options through provideHighcharts?](#71-how-do-you-configure-global-options-through-providehighcharts)
- [72: How do global options interact with per-chart options?](#72-how-do-global-options-interact-with-per-chart-options)
- [73: How do you use chartInstance to store or log the chart?](#73-how-do-you-use-chartinstance-to-store-or-log-the-chart)
- [74: How do you call chart.reflow when the container size changes?](#74-how-do-you-call-chartreflow-when-the-container-size-changes)
- [75: How do you observe container resizes with ResizeObserver?](#75-how-do-you-observe-container-resizes-with-resizeobserver)
- [76: How do you handle Highcharts events in an Angular component?](#76-how-do-you-handle-highcharts-events-in-an-angular-component)
- [77: Why run frequent chart event handlers outside the Angular zone?](#77-why-run-frequent-chart-event-handlers-outside-the-angular-zone)
- [78: How does the chart clean up when the component is destroyed?](#78-how-does-the-chart-clean-up-when-the-component-is-destroyed)
- [79: Why does chartInstance not emit during destruction in v5?](#79-why-does-chartinstance-not-emit-during-destruction-in-v5)
- [80: How do you lazy-load a chart with @defer?](#80-how-do-you-lazy-load-a-chart-with-defer)
- [81: How does a chart behave on route navigation?](#81-how-does-a-chart-behave-on-route-navigation)
- [82: How do you put HTML in titles and labels with useHTML?](#82-how-do-you-put-html-in-titles-and-labels-with-usehtml)
- [83: How do you render a tooltip safely when it uses data from the server?](#83-how-do-you-render-a-tooltip-safely-when-it-uses-data-from-the-server)
- [84: What is Highcharts.AST and when do you extend it?](#84-what-is-highchartsast-and-when-do-you-extend-it)
- [85: How do you render an Angular component inside a chart label?](#85-how-do-you-render-an-angular-component-inside-a-chart-label)
- [86: What do you need to install for Angular Elements with useHTML?](#86-what-do-you-need-to-install-for-angular-elements-with-usehtml)
- [87: How do you test a component that uses highcharts-angular with TestBed?](#87-how-do-you-test-a-component-that-uses-highcharts-angular-with-testbed)
- [88: How do you avoid loading the real Highcharts in unit tests?](#88-how-do-you-avoid-loading-the-real-highcharts-in-unit-tests)
- [89: How do you test that an options change reaches the chart?](#89-how-do-you-test-that-an-options-change-reaches-the-chart)
- [90: Why do SVG assertions fail in jsdom?](#90-why-do-svg-assertions-fail-in-jsdom)
- [91: How does the wrapper behave during server-side rendering?](#91-how-does-the-wrapper-behave-during-server-side-rendering)
- [92: How do you show a chart in an Angular Universal app without errors?](#92-how-do-you-show-a-chart-in-an-angular-universal-app-without-errors)
- [93: How do you avoid hydration mismatches with a chart?](#93-how-do-you-avoid-hydration-mismatches-with-a-chart)
- [94: How do you use highcharts-angular in a zoneless application?](#94-how-do-you-use-highcharts-angular-in-a-zoneless-application)
- [95: What does PendingTasks do in the wrapper?](#95-what-does-pendingtasks-do-in-the-wrapper)
- [96: How do you show a loading state while Highcharts loads?](#96-how-do-you-show-a-loading-state-while-highcharts-loads)
- [97: How do you add a map with proj4 projection support?](#97-how-do-you-add-a-map-with-proj4-projection-support)
- [98: How do you handle "Property does not exist" errors for Highcharts internals?](#98-how-do-you-handle-property-does-not-exist-errors-for-highcharts-internals)
- [99: How do you resolve TypeScript errors when importing a Highcharts module?](#99-how-do-you-resolve-typescript-errors-when-importing-a-highcharts-module)
- [100: How do you use a local JavaScript wrapper file with highcharts-angular?](#100-how-do-you-use-a-local-javascript-wrapper-file-with-highcharts-angular)

### Advanced Questions (101-150)

- [101: How is the shared Highcharts instance created, and why is it a singleton?](#101-how-is-the-shared-highcharts-instance-created-and-why-is-it-a-singleton)
- [102: Why does the directive keep the loaded instance and the chart in signals?](#102-why-does-the-directive-keep-the-loaded-instance-and-the-chart-in-signals)
- [103: How does the chart-creation effect avoid re-creating the chart on option changes?](#103-how-does-the-chart-creation-effect-avoid-re-creating-the-chart-on-option-changes)
- [104: What is the purpose of PendingTasks in the directive?](#104-what-is-the-purpose-of-pendingtasks-in-the-directive)
- [105: How does the directive guard against a chart created after the component is destroyed?](#105-how-does-the-directive-guard-against-a-chart-created-after-the-component-is-destroyed)
- [106: Why does the update effect skip its first run after creation?](#106-why-does-the-update-effect-skip-its-first-run-after-creation)
- [107: How does the wrapper handle an options change that arrives before Highcharts has loaded?](#107-how-does-the-wrapper-handle-an-options-change-that-arrives-before-highcharts-has-loaded)
- [108: How do component-level modules interact with the shared instance?](#108-how-do-component-level-modules-interact-with-the-shared-instance)
- [109: What are the risks of loading modules and themes per component?](#109-what-are-the-risks-of-loading-modules-and-themes-per-component)
- [110: How do you design routes that need different Highcharts modules?](#110-how-do-you-design-routes-that-need-different-highcharts-modules)
- [111: How do you measure the bundle cost of Highcharts modules?](#111-how-do-you-measure-the-bundle-cost-of-highcharts-modules)
- [112: How do you reduce the Highcharts footprint in a production app?](#112-how-do-you-reduce-the-highcharts-footprint-in-a-production-app)
- [113: When should you load the boost module for large datasets?](#113-when-should-you-load-the-boost-module-for-large-datasets)
- [114: When should you use series.setData or addPoint instead of chart.update?](#114-when-should-you-use-seriessetdata-or-addpoint-instead-of-chartupdate)
- [115: How do you handle a live stream of data with signals?](#115-how-do-you-handle-a-live-stream-of-data-with-signals)
- [116: How do you keep updates fast with OnPush?](#116-how-do-you-keep-updates-fast-with-onpush)
- [117: How do you structure a dashboard with many charts?](#117-how-do-you-structure-a-dashboard-with-many-charts)
- [118: How do you handle charts in resizable grids or split panes?](#118-how-do-you-handle-charts-in-resizable-grids-or-split-panes)
- [119: How do you prevent memory leaks with charts in a long-lived app?](#119-how-do-you-prevent-memory-leaks-with-charts-in-a-long-lived-app)
- [120: How do you check that a chart is destroyed when a component is removed?](#120-how-do-you-check-that-a-chart-is-destroyed-when-a-component-is-removed)
- [121: What security risks do charts bring, and how do you reduce them?](#121-what-security-risks-do-charts-bring-and-how-do-you-reduce-them)
- [122: What are the trade-offs of extending Highcharts.AST?](#122-what-are-the-trade-offs-of-extending-highchartsast)
- [123: How do you build a custom tooltip that shows an Angular component?](#123-how-do-you-build-a-custom-tooltip-that-shows-an-angular-component)
- [124: How would you connect a chart to an NgRx or signal store?](#124-how-would-you-connect-a-chart-to-an-ngrx-or-signal-store)
- [125: How do you handle Highcharts licensing in a commercial Angular product?](#125-how-do-you-handle-highcharts-licensing-in-a-commercial-angular-product)
- [126: When would you choose a different Angular chart wrapper over highcharts-angular?](#126-when-would-you-choose-a-different-angular-chart-wrapper-over-highcharts-angular)
- [127: How do you migrate a module that imports HighchartsChartModule to v5?](#127-how-do-you-migrate-a-module-that-imports-highchartschartmodule-to-v5)
- [128: How do you replace the callbackFunction input with chartInstance?](#128-how-do-you-replace-the-callbackfunction-input-with-chartinstance)
- [129: Why do the Angular 19 and Highcharts 12.2 minimums matter when you upgrade?](#129-why-do-the-angular-19-and-highcharts-122-minimums-matter-when-you-upgrade)
- [130: How do you check that the installed versions match after an upgrade?](#130-how-do-you-check-that-the-installed-versions-match-after-an-upgrade)
- [131: How do you migrate [(update)] and [oneToOne] bindings?](#131-how-do-you-migrate-update-and-onetoone-bindings)
- [132: How do you avoid duplicate work in chart events that also run during export?](#132-how-do-you-avoid-duplicate-work-in-chart-events-that-also-run-during-export)
- [133: How do you change the exported image without changing the on-screen chart?](#133-how-do-you-change-the-exported-image-without-changing-the-on-screen-chart)
- [134: How do you keep a stock navigator and range selector usable on narrow screens?](#134-how-do-you-keep-a-stock-navigator-and-range-selector-usable-on-narrow-screens)
- [135: How do you control a map view with signals?](#135-how-do-you-control-a-map-view-with-signals)
- [136: How do you update a Gantt chart when tasks change?](#136-how-do-you-update-a-gantt-chart-when-tasks-change)
- [137: How do you choose the chart type at runtime?](#137-how-do-you-choose-the-chart-type-at-runtime)
- [138: A chart is blank after you navigate to its route. What do you check?](#138-a-chart-is-blank-after-you-navigate-to-its-route-what-do-you-check)
- [139: The chart does not update after you change the options. What is wrong?](#139-the-chart-does-not-update-after-you-change-the-options-what-is-wrong)
- [140: The console says a Highcharts constructor is not available. What do you fix?](#140-the-console-says-a-highcharts-constructor-is-not-available-what-do-you-fix)
- [141: The page shows a hydration error around a chart. How do you diagnose it?](#141-the-page-shows-a-hydration-error-around-a-chart-how-do-you-diagnose-it)
- [142: The app loads Highcharts twice. What is the likely cause?](#142-the-app-loads-highcharts-twice-what-is-the-likely-cause)
- [143: The chart flickers on every change detection cycle. What causes it?](#143-the-chart-flickers-on-every-change-detection-cycle-what-causes-it)
- [144: How do you write a reusable chart component with typed inputs?](#144-how-do-you-write-a-reusable-chart-component-with-typed-inputs)
- [145: How do you type series options for a specific chart kind?](#145-how-do-you-type-series-options-for-a-specific-chart-kind)
- [146: How do you match chart labels to the Angular locale?](#146-how-do-you-match-chart-labels-to-the-angular-locale)
- [147: How do you switch between light and dark chart themes without a reload?](#147-how-do-you-switch-between-light-and-dark-chart-themes-without-a-reload)
- [148: How do you render an Angular component as a chart tooltip or annotation?](#148-how-do-you-render-an-angular-component-as-a-chart-tooltip-or-annotation)
- [149: An accessibility audit flags the chart. What do you configure?](#149-an-accessibility-audit-flags-the-chart-what-do-you-configure)
- [150: When would you choose the directive over the component in a shared design system?](#150-when-would-you-choose-the-directive-over-the-component-in-a-shared-design-system)

---

# Easy Questions (1-50)

## 1: What is highcharts-angular?

highcharts-angular is the official wrapper that lets you use Highcharts inside an Angular application. It gives you a standalone component (`HighchartsChartComponent`) and a standalone directive (`HighchartsChartDirective`) that create a chart from an options object, keep the chart in sync with Angular state, and destroy it when the component goes away. The charting itself is done by Highcharts, which is a separate package.

## 2: What does highcharts-angular add on top of Highcharts?

Highcharts is a plain JavaScript library that expects you to create a chart with `Highcharts.chart(container, options)` and to manage its lifecycle yourself. The wrapper handles the Angular side: it loads Highcharts when needed, creates the chart after the view exists, applies option changes through `chart.update`, emits the chart instance through an output, and calls `chart.destroy()` on cleanup. It also adds an injection-based way to load modules and set global options.

## 3: Which packages do you install for highcharts-angular?

You install the wrapper and Highcharts together. Highcharts is a peer dependency, so your app has to provide it.

```bash
npm install highcharts-angular highcharts
```

The wrapper does not bundle Highcharts. Angular itself (`@angular/core` and `@angular/common`) must already be in the project.

## 4: Which Angular and Highcharts versions does highcharts-angular 5 support?

Version 5.x needs Angular 19 or newer and Highcharts 12.2.0 or newer, according to its peer dependencies. Version 5.4.1 is the one this file targets, together with Highcharts 13.x and Angular 22. Older wrapper versions use different APIs, such as `HighchartsChartModule`, so check the compatibility table in the README of the version you install.

## 5: Why does highcharts-angular not depend on highcharts directly?

Highcharts is declared as a peer dependency, so your application controls the single Highcharts version it uses. If the wrapper bundled its own copy, your app could end up with two Highcharts instances, and modules you load would attach to a different object than the one the chart uses. Peer dependencies also let you upgrade Highcharts without waiting for a new wrapper release, as long as the version range still matches.

## 6: What does provideHighcharts do?

`provideHighcharts()` is an environment provider function that you add to the application's providers, usually in `app.config.ts`. It tells the wrapper how to load Highcharts (the `instance` option), which modules to load globally (the `modules` option), a default delay (`timeout`), and global chart options (`options`). Calling it with no arguments is enough for a basic setup, because the wrapper then loads the ESM build of Highcharts itself.

```ts
// app.config.ts
import { ApplicationConfig } from "@angular/core";
import { provideHighcharts } from "highcharts-angular";

export const appConfig: ApplicationConfig = {
  providers: [provideHighcharts()],
};
```

## 7: Where do you call provideHighcharts in a standalone Angular app?

In a standalone app you pass it to the `providers` array of the object returned by `bootstrapApplication` or to the `ApplicationConfig` you export from `app.config.ts`. Because it returns `EnvironmentProviders`, it must be used at the application level, not inside a component's `providers` array. For a single lazy-loaded route, use `providePartialHighcharts` instead (covered later).

```ts
// main.ts
import { bootstrapApplication } from "@angular/platform-browser";
import { provideHighcharts } from "highcharts-angular";
import { AppComponent } from "./app/app.component";

bootstrapApplication(AppComponent, {
  providers: [provideHighcharts()],
});
```

## 8: What is the difference between HighchartsChartComponent and HighchartsChartDirective?

Both do the same job. The component is an element `<highcharts-chart>` that creates its own host element and is the simplest choice for a chart with no extra markup. The directive is an attribute `highchartsChart` that you put on an element you already control, such as a `div` in a card, a flex item, or a template with other content. The component is built from the directive, so the inputs and outputs are the same.

## 9: How do you add HighchartsChartComponent to a standalone component?

Import it in the `imports` array of the standalone component and use the `highcharts-chart` element in the template. Give the element a size with CSS, because the chart fills the element's box.

```ts
import { Component, ChangeDetectionStrategy } from "@angular/core";
import type Highcharts from "highcharts/esm/highcharts";
import { HighchartsChartComponent } from "highcharts-angular";

@Component({
  selector: "app-sales-chart",
  imports: [HighchartsChartComponent],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<highcharts-chart [options]="chartOptions" class="chart" />`,
  styles: [
    `
      .chart {
        display: block;
        width: 100%;
        height: 400px;
      }
    `,
  ],
})
export class SalesChartComponent {
  readonly chartOptions: Highcharts.Options = {
    title: { text: "Monthly sales" },
    series: [{ type: "line", name: "Sales", data: [12, 18, 9, 22] }],
  };
}
```

## 10: How do you use the highchartsChart directive on a div?

Import `HighchartsChartDirective` and add the `highchartsChart` attribute to an element that already has a size. The directive reads `[options]` from the component and renders into that element.

```ts
import { Component } from "@angular/core";
import type Highcharts from "highcharts/esm/highcharts";
import { HighchartsChartDirective } from "highcharts-angular";

@Component({
  selector: "app-card-chart",
  imports: [HighchartsChartDirective],
  template: `
    <div class="card">
      <h3>Traffic</h3>
      <div highchartsChart [options]="chartOptions" class="chart"></div>
    </div>
  `,
  styles: [
    `
      .chart {
        height: 300px;
      }
    `,
  ],
})
export class CardChartComponent {
  readonly chartOptions: Highcharts.Options = {
    series: [{ type: "column", data: [4, 7, 5] }],
  };
}
```

## 11: Why does the chart need an explicit height?

Highcharts measures its container when it draws. If the container has no height, the chart is drawn with a fallback height that is usually 400px, or it collapses to nothing when the parent has no height either. The fix is to set `display: block` and a width and height on the element in CSS. You can also set `chart.height` in the options, but a CSS box is easier to make responsive.

## 12: Is the options input required?

Yes. The directive declares `options` as a required signal input, so Angular reports a compile error if you use `[highchartsChart]` or `<highcharts-chart>` without it. The value is a `Highcharts.Options` object, and it can be a plain property or a signal-derived value.

## 13: What is the default constructorType?

The default is `'chart'`, which calls `Highcharts.chart()`. You only need the `constructorType` input for the other official constructors (`'stockChart'`, `'mapChart'`, `'ganttChart'`), and those require loading the matching module first.

## 14: Which values can the constructorType input accept?

The type `ChartConstructorType` is `'chart' | 'ganttChart' | 'stockChart' | 'mapChart'`. Each value maps to a factory on the Highcharts object: `chart` is always present, and the other three are only added after their module (Gantt, Stock or Maps) has been loaded into the same Highcharts instance.

```ts
import type { ChartConstructorType } from "highcharts-angular";

const kind: ChartConstructorType = "stockChart";
```

## 15: What does the chartInstance output emit?

`chartInstance` emits the `Highcharts.Chart` object once the chart has been created. You use it when you need to call Highcharts methods such as `series[0].setData()` or `chart.reflow()`. It is emitted for the main chart only, not for the separate chart Highcharts creates during export. It does not emit while the component is being destroyed.

```ts
import { Component } from "@angular/core";
import type Highcharts from "highcharts/esm/highcharts";
import { HighchartsChartComponent } from "highcharts-angular";

@Component({
  selector: "app-live-chart",
  imports: [HighchartsChartComponent],
  template: `<highcharts-chart
    [options]="chartOptions"
    (chartInstance)="onChart($event)"
    class="chart"
  />`,
  styles: [
    `
      .chart {
        display: block;
        height: 320px;
      }
    `,
  ],
})
export class LiveChartComponent {
  readonly chartOptions: Highcharts.Options = {
    series: [{ type: "line", data: [1, 3, 2] }],
  };
  private chart?: Highcharts.Chart;

  onChart(chart: Highcharts.Chart): void {
    this.chart = chart;
  }
}
```

## 16: How do you get the chart instance to call Highcharts methods?

Listen to the `chartInstance` output and store the chart in a field, or in a signal if the template needs it. Do not look for the chart through `ViewChild` or the DOM, because the chart is created asynchronously after Highcharts loads. The output is the supported way to get the instance.

## 17: What happens if you forget to give the element a size?

The chart still renders, but it uses Highcharts' default size or collapses to zero height if the parent has no height. This is the most common cause of "the chart is not visible" reports. Check the computed height of the element in dev tools before debugging the options.

## 18: How do you render a minimal line chart with the directive?

Pass one series in the options object. This is the smallest working example, and it is also the object Highcharts documents as a quick test.

```ts
import { Component } from "@angular/core";
import type Highcharts from "highcharts/esm/highcharts";
import { HighchartsChartDirective } from "highcharts-angular";

@Component({
  selector: "app-minimal",
  imports: [HighchartsChartDirective],
  template: `<div
    highchartsChart
    [options]="chartOptions"
    class="chart"
  ></div>`,
  styles: [
    `
      .chart {
        display: block;
        width: 100%;
        height: 400px;
      }
    `,
  ],
})
export class MinimalComponent {
  readonly chartOptions: Highcharts.Options = {
    series: [{ type: "line", data: [1, 2, 3] }],
  };
}
```

## 19: How does the default loader import Highcharts?

When you do not pass an `instance` factory, the wrapper calls `import('highcharts/esm/highcharts')` and uses the `default` export. The import is dynamic, so the Highcharts code is split into its own chunk and only downloaded when the first chart is created. That is why the first chart in an app can appear a little later than the rest of the page.

## 20: Why does highcharts-angular use the ESM import path?

The wrapper's documentation asks for `highcharts/esm/highcharts` rather than `highcharts` (the CommonJS build). The ESM build gives one module instance that your modules and the wrapper both import, so a module you load attaches to the same `Highcharts` object as the chart. It also works better with tree-shaking and modern bundlers. Use the same path in your own module factories so every import resolves to one instance.

## 21: How do you type chart options in TypeScript?

Import the default export of the ESM build as a type and use `Highcharts.Options` for the top-level object. The `import type` form keeps the value out of your bundle, because you only need the types.

```ts
import type Highcharts from "highcharts/esm/highcharts";

const options: Highcharts.Options = {
  chart: { type: "column" },
  series: [{ type: "column", name: "Units", data: [5, 8, 3] }],
};
```

## 22: What license applies to highcharts-angular and to Highcharts?

The wrapper package is published under the MIT license, as its `package.json` states. Highcharts itself is a separate product with its own license: it is free for non-commercial use under the terms on the Highcharts site, and commercial use needs a paid license. A project that ships Highcharts in a commercial product must hold a valid Highcharts license, even though the wrapper is MIT. Check the Highcharts license page for the current terms before you ship.

## 23: How do you set global chart options for every chart?

Pass an `options` object to `provideHighcharts`. The wrapper calls `Highcharts.setOptions` with it once, when the shared instance is created, so every chart in the app inherits those defaults. A chart's own options override the global values for that chart.

```ts
import { provideHighcharts } from "highcharts-angular";

export const appConfig = {
  providers: [
    provideHighcharts({
      options: {
        credits: { enabled: false },
        legend: { enabled: false },
        chart: { style: { fontFamily: "system-ui, sans-serif" } },
      },
    }),
  ],
};
```

## 24: What does the instance option of provideHighcharts do?

`instance` is a function that returns a promise for the Highcharts object. Use it to choose a different build, for example a custom bundle that includes only the modules you need, or to load the instance from a separate chunk. It replaces the default `import('highcharts/esm/highcharts')` loader.

```ts
import { provideHighcharts } from "highcharts-angular";

provideHighcharts({
  instance: () => import("highcharts/esm/highcharts").then((m) => m.default),
});
```

## 25: Which exports does the highcharts-angular public API give you?

The package exports the two chart building blocks (`HighchartsChartComponent`, `HighchartsChartDirective`), the two provider functions (`provideHighcharts`, `providePartialHighcharts`), and the types `HighchartsConfig`, `PartialHighchartsConfig` and `ChartConstructorType`. The internal tokens and the loader service are not exported, so do not import them from the package. Treat anything not in the public API as internal.

## 26: How do you bind series data from a component property?

Put the data in the `series` array of the options object. When the array comes from a service or a signal, pass the whole options object through the `options` input and build it with a `computed` signal. The directive reads the current value each time the input changes.

```ts
import { Component, computed, signal } from "@angular/core";
import type Highcharts from "highcharts/esm/highcharts";
import { HighchartsChartComponent } from "highcharts-angular";

@Component({
  selector: "app-revenue",
  imports: [HighchartsChartComponent],
  template: `<highcharts-chart [options]="options()" class="chart" />`,
  styles: [
    `
      .chart {
        display: block;
        height: 360px;
      }
    `,
  ],
})
export class RevenueComponent {
  readonly values = signal([120, 150, 90, 210]);

  readonly options = computed<Highcharts.Options>(() => ({
    title: { text: "Revenue" },
    series: [{ type: "column", name: "EUR", data: this.values() }],
  }));
}
```

## 27: How do you change the chart title from a button click?

Store the title in a signal, and derive the options from it with `computed`. Update the signal in the click handler. The wrapper sees a new options object and calls `chart.update` on the existing chart, so there is no flicker from a re-created chart.

```ts
import { Component, computed, signal } from "@angular/core";
import type Highcharts from "highcharts/esm/highcharts";
import { HighchartsChartComponent } from "highcharts-angular";

@Component({
  selector: "app-titled",
  imports: [HighchartsChartComponent],
  template: `
    <button (click)="rename()">Rename</button>
    <highcharts-chart [options]="options()" class="chart" />
  `,
  styles: [
    `
      .chart {
        display: block;
        height: 320px;
      }
    `,
  ],
})
export class TitledComponent {
  private readonly count = signal(0);
  readonly options = computed<Highcharts.Options>(() => ({
    title: { text: `Clicks: ${this.count()}` },
    series: [{ type: "line", data: [1, 4, 2] }],
  }));

  rename(): void {
    this.count.update((n) => n + 1);
  }
}
```

## 28: What is a series in Highcharts options?

A series is one set of data drawn in the chart, such as one line or one group of columns. The `series` array holds one object per series, and each object has `type`, `name` and `data`. The data can be plain numbers, `[x, y]` pairs, or objects with extra fields for a point.

## 29: What are xAxis and yAxis in the options?

`xAxis` and `yAxis` configure the horizontal and vertical axes. They are arrays in Highcharts, so a single object is also valid and is treated as one axis. For category labels, set `xAxis: { categories: [...] }` and use one value per column or point.

## 30: How do you set the chart title and subtitle?

Use `title.text` and `subtitle.text`. Style them with `title.style` (a CSS-like object) instead of inline HTML, because the text is plain by default.

```ts
const options: Highcharts.Options = {
  title: { text: "Signups", style: { fontSize: "18px" } },
  subtitle: { text: "Last 12 months" },
  series: [{ type: "line", data: [3, 5, 4] }],
};
```

## 31: How do you change the chart type?

Set `type` on each series, or set `chart.type` for the default series type. Changing the type through `options` triggers a `chart.update`, so the chart keeps its instance. A `constructorType` change is different and re-creates the chart (covered later).

## 32: How do you hide the legend?

Set `legend.enabled` to `false`. You can set it per chart, or globally in `provideHighcharts({ options: { legend: { enabled: false } } })` when most charts in the app should not show one.

## 33: What is the tooltip option?

`tooltip` controls the hover box. Its `formatter` option is a function that returns a string or HTML, and `pointFormat` gives a simpler template such as `'{series.name}: <b>{point.y}</b>'`. Prefer `pointFormat` for plain values. A formatter that builds HTML from data must escape that data itself, which is covered in the security questions later.

## 34: How do you set series colors?

Use the top-level `colors` array, which Highcharts assigns to series in order, or set `color` on a single series. Use colors with enough contrast against the background, because they are also used for the legend markers.

```ts
const options: Highcharts.Options = {
  colors: ["#2563eb", "#16a34a", "#f59e0b"],
  series: [
    { type: "line", name: "A", data: [1, 2, 3] },
    { type: "line", name: "B", color: "#dc2626", data: [2, 1, 3] },
  ],
};
```

## 35: How do you make a chart fill its container width?

Set the wrapper element to `width: 100%` and a fixed or flexible height. Highcharts responds to window resizes on its own. For a container that resizes without a window resize, such as a split panel, call `chart.reflow()` (covered in the moderate section).

## 36: What does the credits option do?

Highcharts shows a small "Highcharts.com" credits label in the corner of the chart by default. The label is part of the license terms, so do not hide it without a Highcharts license that allows it. The option is `credits.enabled`, and it is set to `false` in many examples because the label is ugly in dashboards, not because the option is free to disable.

## 37: What does the exporting module add?

The exporting module adds a context menu that saves the chart as PNG, JPEG, SVG or PDF, and it can print the chart. Load it with the modules factory (`import('highcharts/esm/modules/exporting')`) and then set `exporting` options if you want to change the menu. PNG, JPEG and SVG downloads are produced in the browser by default. PDF export needs the export server unless you also load the offline-exporting module.

## 38: Why is a chart not rendering inside @if?

The chart is created when its element is inserted, so it renders when the `@if` condition becomes true. If the element is inside a hidden container (`display: none`), Highcharts measures a zero size, and the chart looks empty. Use `@if` to remove the chart when you do not need it, and keep the container visible when it is shown.

## 39: How do you enable the accessibility module?

Load it with the modules factory, then the chart gets keyboard navigation, screen reader descriptions and an accessible data table. The module is optional, so you add it only in apps that need it. Accessibility is covered in more depth later in this file.

```ts
import { provideHighcharts } from "highcharts-angular";

export const appConfig = {
  providers: [
    provideHighcharts({
      modules: () => [import("highcharts/esm/modules/accessibility")],
    }),
  ],
};
```

## 40: How do you use the chart component with OnPush change detection?

Use `ChangeDetectionStrategy.OnPush` and pass immutable or signal-based options. OnPush components only check their template when an input reference changes or a signal they read changes. Mutating a nested property of an options object does not change its reference, so the chart does not update. Use `computed` or a new object when the data changes.

## 41: What is the difference between a series type and the chart constructor?

The series type (`'line'`, `'column'`, `'pie'`) decides how one series is drawn. The constructor (`constructorType`) decides which Highcharts factory creates the chart, such as the normal `chart` or the `stockChart`. You can have a line series inside a stock chart, but you cannot pick a stock chart by setting `type: 'stock'`.

## 42: How do you show a pie chart?

Set `series[].type` to `'pie'`, and give each point a `name` and a `y` value. Pie charts do not use axes, so remove `xAxis` and `yAxis` if they were set globally.

```ts
const options: Highcharts.Options = {
  title: { text: "Traffic by source" },
  series: [
    {
      type: "pie",
      name: "Share",
      data: [
        { name: "Search", y: 52 },
        { name: "Direct", y: 28 },
        { name: "Social", y: 20 },
      ],
    },
  ],
};
```

## 43: How do you show data labels?

Set `plotOptions.series.dataLabels.enabled` to `true` to turn labels on for every series, or set `dataLabels` on one series. Use `format` (for example `'{y}%'`) to change the text. Labels are cheap for small data sets but crowd a chart with many points, so enable them selectively.

## 44: What does plotOptions do?

`plotOptions` holds defaults for every series type or for one type. `plotOptions.column` changes all column series, and `plotOptions.series` changes all series regardless of type. Series-level options override `plotOptions`, which override the built-in defaults.

## 45: How do you install highcharts-angular and Highcharts with npm?

Install both packages with npm, then provide Highcharts in `app.config.ts`. Use the same versions the compatibility table lists, and install with your package manager so the lockfile records both.

```bash
npm install highcharts-angular highcharts
```

## 46: How do you set a dark theme for charts?

Set `chart.backgroundColor`, `title.style.color` and the axis label colors in options, or load a theme module such as `highcharts/esm/themes/dark-unica` in the modules factory. Themes are global to the Highcharts instance, so a theme applies to every chart in the app, not one component.

## 47: What is a point in Highcharts?

A point is one data value in a series, such as a single column or one dot on a line. A point object has `x`, `y`, `name` and other fields, and you can style one point through its own options. Events and tooltips are attached to points.

## 48: How do you add categories to an axis?

Set `xAxis.categories` to an array of labels, and give each series a data array with one value per category, in the same order. This is the usual way to draw a column chart with month names.

```ts
const options: Highcharts.Options = {
  xAxis: { categories: ["Jan", "Feb", "Mar"] },
  series: [{ type: "column", name: "Orders", data: [40, 55, 32] }],
};
```

## 49: How do you turn off the chart animation?

Set `plotOptions.series.animation` to `false`, or the chart-level `chart.animation` to `false`. Turn animation off for dashboards that refresh often, because repeated animations can look busy. Keep it on for the first render of a single chart.

## 50: How do you display a chart next to other content in a grid?

Put the element in a CSS grid cell or flex item with a fixed row height or `min-height`, and let the chart use `width: 100%`. Highcharts reads the container size at draw time, so an element that grows after the chart is created needs a reflow (covered later). Keep the grid's track sizes stable to avoid repeated redraws.

# Moderate Questions (51-100)

## 51: How does the wrapper update the chart when options change?

The directive has an effect that watches the `options` input. When the input changes and the `update` model is `true` (the default), it calls `chart.update(options, true, oneToOne)` on the existing chart. The chart is not re-created, so zoom, legend toggles and series visibility are handled by Highcharts' own update path. Only a `constructorType` change re-creates the chart.

## 52: What does the deprecated update input do?

`update` is a model signal that defaults to `true`, and `[(update)]` bindings are deprecated. The wrapper uses it as a switch: when it is `false`, option changes are not pushed to the chart. In v5 the default already gives you the update you want, so you should not add `[(update)]` to new code. Remove it when you find it in a codebase, and rely on the options signal instead.

## 53: What does the deprecated oneToOne input do?

`oneToOne` is passed to `chart.update` as its third argument. When it is `true`, Highcharts matches `series`, `xAxis` and `yAxis` items one to one with the new options, adding or removing items so the counts match. Series with an `id` are matched by that id. The wrapper marks it deprecated, so use `series` ids and explicit `chart.addSeries` or `series.remove` calls in new code.

## 54: How do you update only the data of one series?

Get the chart through `chartInstance` and call `series.setData(newData, true)` on the series. This is faster than an options update because only the data changes, and Highcharts redraws once. Use `series.find` or the series `id` to pick the right series.

```ts
import { Component, signal } from "@angular/core";
import type Highcharts from "highcharts/esm/highcharts";
import { HighchartsChartComponent } from "highcharts-angular";

@Component({
  selector: "app-cpu",
  imports: [HighchartsChartComponent],
  template: `<highcharts-chart
    [options]="options"
    (chartInstance)="chart = $event"
    class="chart"
  />`,
  styles: [
    `
      .chart {
        display: block;
        height: 300px;
      }
    `,
  ],
})
export class CpuComponent {
  chart?: Highcharts.Chart;
  readonly options: Highcharts.Options = {
    series: [{ id: "cpu", type: "line", name: "CPU", data: [20, 25, 22] }],
  };

  refresh(values: number[]): void {
    (this.chart?.get("cpu") as Highcharts.Series | undefined)?.setData(
      values,
      true,
    );
  }
}
```

## 55: Why does mutating a nested options object not update the chart?

The directive reacts to the reference of the `options` input, not to changes inside the object. If you push into `chartOptions.series[0].data`, the object reference is the same, so the effect does not run. Replace the object, or use a signal and `computed`, so the input changes. For data-only updates, call `series.setData` instead.

## 56: How do you build options immutably with computed?

Put the source data in signals and create a new options object in `computed`. The new object is a new reference every time one of the signals changes, which is what the wrapper needs to run `chart.update`.

```ts
import { Component, computed, signal } from "@angular/core";
import type Highcharts from "highcharts/esm/highcharts";

@Component({
  selector: "app-filtered",
  template: `<p>{{ visible().length }} points</p>`,
})
export class FilteredComponent {
  readonly points = signal([3, 7, 5, 9]);
  readonly showAll = signal(true);
  readonly visible = computed(() =>
    this.showAll() ? this.points() : this.points().slice(-2),
  );
  readonly options = computed<Highcharts.Options>(() => ({
    series: [{ type: "column", data: this.visible() }],
  }));
}
```

## 57: What happens to the chart when constructorType changes at runtime?

The chart is destroyed and a new one is created with the new constructor. Highcharts constructors are not update-compatible, so the wrapper treats this as a new chart, and the `chartInstance` output emits the new instance. Keep the constructor stable for the lifetime of a component. If you need two chart types, use two components.

## 58: How do you create a Highcharts Stock chart?

Set `constructorType` to `'stockChart'` and load the stock module before the chart is created. The stock module adds the `stockChart` factory to the shared Highcharts object, so the wrapper cannot find it until the module is loaded. Load it through `providePartialHighcharts` on the component, or globally with `provideHighcharts`.

```ts
import { Component } from "@angular/core";
import type Highcharts from "highcharts/esm/highcharts";
import {
  HighchartsChartComponent,
  providePartialHighcharts,
} from "highcharts-angular";

@Component({
  selector: "app-stock",
  imports: [HighchartsChartComponent],
  providers: [
    providePartialHighcharts({
      modules: () => [import("highcharts/esm/modules/stock")],
    }),
  ],
  template: `<highcharts-chart
    [constructorType]="'stockChart'"
    [options]="options"
    class="chart"
  />`,
  styles: [
    `
      .chart {
        display: block;
        height: 480px;
      }
    `,
  ],
})
export class StockComponent {
  readonly options: Highcharts.Options = {
    rangeSelector: { selected: 1 },
    series: [{ type: "line", name: "Index", data: [100, 104, 101, 108] }],
  };
}
```

## 59: How do you load a map with mapChart?

Install the `highcharts/esm/modules/map` module and the `@highcharts/map-collection` package, then set `constructorType` to `'mapChart'`. The module adds the `mapChart` factory, and the map collection supplies the map shapes, which the package README shows how to import. Load the module first in the modules factory, and load the map data after it.

## 60: How do you create a Gantt chart?

Set `constructorType` to `'ganttChart'` and load `highcharts/esm/modules/gantt` in the modules factory. The gantt module adds the `ganttChart` factory. The chart uses `xAxis` as the time axis and series data with `start`, `end` and `y` fields, so the options shape differs from a normal line chart.

## 61: What is providePartialHighcharts?

`providePartialHighcharts` is a plain `Provider` that gives one component or route extra modules and an optional `timeout`. The wrapper loads them after the shared Highcharts instance is ready, and only for that component's injector tree. It does not replace `provideHighcharts`, because the shared instance still comes from the application-level provider.

## 62: Where can you provide providePartialHighcharts?

You can provide it in a component's `providers` array, in a route's `providers` array for lazy routes, or at the application level. A component-level provider is the most precise choice, because the modules load only when that component is created. Because it returns a plain provider and not environment providers, it works in component and route providers.

## 63: Why is the modules option a factory function and not an array?

The factory is called lazily and the wrapper caches its result by function identity. Each `import()` inside the factory starts a dynamic import only when the function is called, so the module code is split into its own chunk. Using a stable function (a top-level constant or a method reference) lets the wrapper reuse the cached load. A new inline arrow function on every render would be a new cache key, so define the factory once.

```ts
// modules.ts
export const statsModules = () => [import("highcharts/esm/modules/exporting")];
```

## 64: How does the wrapper cache module loads?

The module loader keeps a `WeakMap` keyed by the factory function. The first call to a factory starts the loads and stores the promise, and later calls with the same factory return that promise. If a load fails, the wrapper drops the cache entry so a later attempt can retry. Two components that share one factory therefore load each module once.

## 65: What does the timeout option do?

`timeout` adds a delay in milliseconds after Highcharts and its modules are ready, before the chart is created. The wrapper also reads a `HIGHCHARTS_TIMEOUT` token internally, and the component-level value wins. The default is zero, so the chart is created as soon as the modules are loaded. Use it only as a last resort when a container is still settling after a layout change.

```ts
providePartialHighcharts({
  modules: () => [import("highcharts/esm/modules/exporting")],
  timeout: 50,
});
```

## 66: What happens when a module fails to load?

The wrapper collects the rejected imports and throws one error that lists each failure message. The directive catches that error, logs `Highcharts failed to load; chart was not created.` to the console, and leaves the chart uncreated. Nothing escapes as an unhandled promise rejection. Check the network tab for the failed chunk when this happens, because a missing file is the usual cause.

## 67: How do you load modules that depend on each other?

Chain the dependent imports with `.then()` so the base module runs first. The wrapper docs give two examples: a dumbbell chart needs `highcharts-more` loaded first, and the tilemap module needs the map module first. Putting both imports in the array directly can run them in parallel and break the second one.

```ts
providePartialHighcharts({
  modules: () => [
    import("highcharts/esm/highcharts-more").then(
      () => import("highcharts/esm/modules/dumbbell"),
    ),
  ],
});
```

## 68: How do you load a theme?

Import the theme module from `highcharts/esm/themes/` in the modules factory, for example `highcharts/esm/themes/dark-unica`. Themes set global options on the shared Highcharts object, so they affect every chart that is created after the theme loads. Load the theme once at the application level when the whole app should look the same.

## 69: How do you enable exporting in an Angular chart?

Load `highcharts/esm/modules/exporting` through the modules factory, then the chart shows the default menu. Use `exporting` options to change the menu items or the filename. Exporting works in the browser and needs no server. Printing uses the same module. Note that PDF export goes through the Highcharts export server unless you also load the offline-exporting module, so check that before you promise PDF downloads.

## 70: How do you configure the exporting module's menu?

Set the `exporting` key in the chart options. Use `buttons.contextButton.menuItems` to pick the items, and `filename` to change the download name. Remove items you do not need, because a long menu is confusing in dashboards.

```ts
const options: Highcharts.Options = {
  exporting: {
    filename: "monthly-sales",
    buttons: {
      contextButton: {
        menuItems: ["downloadPNG", "downloadSVG", "printChart"],
      },
    },
  },
  series: [{ type: "column", data: [4, 6, 5] }],
};
```

## 71: How do you configure global options through provideHighcharts?

Pass `options` to `provideHighcharts`, and the wrapper calls `Highcharts.setOptions` once when the shared instance is created. Put shared defaults there, such as fonts, colors and `credits`, so each chart only sets what differs. Global options are not reactive: changing the object later does not update existing charts.

## 72: How do global options interact with per-chart options?

Highcharts merges the global defaults with the chart's own options, and the chart's values win when both set the same key. Objects are merged deeply, and arrays such as `series` are not merged, so a per-chart `series` replaces the default series list. Keep global options to defaults that every chart should share.

## 73: How do you use chartInstance to store or log the chart?

Bind `(chartInstance)` to a method that stores the `Highcharts.Chart` in a field. Use it to call methods later, such as `chart.series`, `chart.getSVG()` or `chart.redraw()`. Do not store the chart in a long-lived service, because the instance is destroyed with the component.

```ts
import { Component } from "@angular/core";
import type Highcharts from "highcharts/esm/highcharts";
import { HighchartsChartComponent } from "highcharts-angular";

@Component({
  selector: "app-report",
  imports: [HighchartsChartComponent],
  template: `<highcharts-chart
    [options]="options"
    (chartInstance)="onReady($event)"
    class="chart"
  />`,
  styles: [
    `
      .chart {
        display: block;
        height: 300px;
      }
    `,
  ],
})
export class ReportComponent {
  readonly options: Highcharts.Options = {
    series: [{ type: "line", data: [2, 3, 1] }],
  };

  onReady(chart: Highcharts.Chart): void {
    console.log("series count", chart.series.length);
  }
}
```

## 74: How do you call chart.reflow when the container size changes?

Call `chart.reflow()` on the instance you received from `chartInstance`. Highcharts reflows on window resize automatically, but a container that grows because of a sidebar toggle or a split panel does not trigger that event. Reflow redraws the chart to the new container size without re-creating it.

## 75: How do you observe container resizes with ResizeObserver?

Create a `ResizeObserver` on the chart's host element after the chart is ready, and call `chart.reflow()` in its callback. Disconnect the observer in `DestroyRef` cleanup. This is the robust option for panels, dashboards and drag layouts.

```ts
import { Component, DestroyRef, ElementRef, inject } from "@angular/core";
import type Highcharts from "highcharts/esm/highcharts";
import { HighchartsChartComponent } from "highcharts-angular";

@Component({
  selector: "app-panel-chart",
  imports: [HighchartsChartComponent],
  template: `<highcharts-chart
    [options]="options"
    (chartInstance)="chart = $event"
    class="chart"
  />`,
  styles: [
    `
      .chart {
        display: block;
        height: 320px;
      }
    `,
  ],
})
export class PanelChartComponent {
  private readonly host = inject<ElementRef<HTMLElement>>(ElementRef);
  chart?: Highcharts.Chart;
  readonly options: Highcharts.Options = {
    series: [{ type: "area", data: [1, 3, 2] }],
  };

  constructor() {
    const observer = new ResizeObserver(() => this.chart?.reflow());
    observer.observe(this.host.nativeElement);
    inject(DestroyRef).onDestroy(() => observer.disconnect());
  }
}
```

## 76: How do you handle Highcharts events in an Angular component?

Put the handler in the Highcharts `chart.events` or `series.point.events` options, as a plain function. The handler runs with the chart as `this`, so it is a normal callback, not an Angular output. Inside the handler, call your Angular method, and let the normal change detection run afterwards. If the handler changes a signal, Angular picks up the change on the next check.

```ts
import { Component, signal } from "@angular/core";
import type Highcharts from "highcharts/esm/highcharts";
import { HighchartsChartComponent } from "highcharts-angular";

@Component({
  selector: "app-select",
  imports: [HighchartsChartComponent],
  template: `<p>Selected: {{ selected() }}</p>
    <highcharts-chart [options]="options" class="chart" />`,
  styles: [
    `
      .chart {
        display: block;
        height: 300px;
      }
    `,
  ],
})
export class SelectComponent {
  readonly selected = signal<string>("none");
  readonly options: Highcharts.Options = {
    series: [
      {
        type: "column",
        data: [
          {
            y: 4,
            name: "Alpha",
            events: { click: (e) => this.selected.set(String(e.point.name)) },
          },
          { y: 7, name: "Beta" },
        ],
      },
    ],
  };
}
```

## 77: Why run frequent chart event handlers outside the Angular zone?

Mouse move and tooltip events fire many times per second. In a zone-based app, each event triggers change detection for the whole component tree, which can make the page sluggish on dashboards with many charts. Run the chart outside the zone with `NgZone.runOutsideAngular` and call `NgZone.run` only when you need to update Angular state. In a zoneless app this is not needed, because Angular does not check on every event.

```ts
import { Component, NgZone, inject } from "@angular/core";

@Component({ selector: "app-busy", template: `` })
export class BusyComponent {
  private readonly zone = inject(NgZone);

  onChartReady(): void {
    this.zone.runOutsideAngular(() => {
      // create or interact with the chart here
    });
  }
}
```

## 78: How does the chart clean up when the component is destroyed?

The directive registers a `DestroyRef` callback that sets `isDestroyed`, and the chart effect has an `onCleanup` callback that calls `chart.destroy()`. Highcharts then removes its SVG, timers and event listeners. You do not call `destroy` yourself, and you do not need `ngOnDestroy` for the chart. Only clean up your own listeners, such as a `ResizeObserver` or subscriptions.

## 79: Why does chartInstance not emit during destruction in v5?

Version 5 removed the emit during teardown, so `chartInstance` only emits for a chart that is alive. If your code relied on the output during destruction, such as saving a state snapshot, move that work into your own `ngOnDestroy` and read the chart from the instance you stored earlier.

## 80: How do you lazy-load a chart with @defer?

Wrap the chart in `@defer` so its component class and the Highcharts chunk load only when the block is needed, for example on viewport entry. Add a `@placeholder` with the same CSS size as the chart, so the page does not jump when the chart arrives.

```ts
import { Component } from "@angular/core";
import type Highcharts from "highcharts/esm/highcharts";
import { HighchartsChartComponent } from "highcharts-angular";

@Component({
  selector: "app-lazy-report",
  imports: [HighchartsChartComponent],
  template: `
    @defer (on viewport) {
      <highcharts-chart [options]="options" class="chart" />
    } @placeholder {
      <div class="chart"></div>
    }
  `,
  styles: [
    `
      .chart {
        display: block;
        width: 100%;
        height: 360px;
      }
    `,
  ],
})
export class LazyReportComponent {
  readonly options: Highcharts.Options = {
    series: [{ type: "line", data: [1, 2, 3] }],
  };
}
```

## 81: How does a chart behave on route navigation?

When the user leaves a route, the component is destroyed and its chart is destroyed with it. Returning to the route creates a new component and a new chart, and the shared Highcharts instance is reused, so the cost is the chart draw, not the library load. Keep the data in a service or route resolver if you want the chart to appear with data already present.

## 82: How do you put HTML in titles and labels with useHTML?

Set `useHTML: true` on the element, for example `title.useHTML` or `series.dataLabels.useHTML`. Highcharts then parses the string with its AST sanitizer, which allows only a safe list of tags and attributes. Use `useHTML` only for text you control, and escape any user-provided text before you put it into the string.

```ts
const options: Highcharts.Options = {
  title: {
    text: '<span class="badge">Beta</span> Sales',
    useHTML: true,
  },
  series: [{ type: "line", data: [1, 2] }],
};
```

## 83: How do you render a tooltip safely when it uses data from the server?

Do not build the tooltip from raw strings that contain user data. Use `pointFormat` with placeholders such as `{point.name}` so the data is inserted as a value, not concatenated into a template. If you need a formatter that returns HTML, escape each user-provided value with your own escape function first. Never set `useHTML` on text that comes from a user or an API you do not control.

```ts
const options: Highcharts.Options = {
  tooltip: {
    pointFormat: "<b>{point.name}</b>: {point.y} units",
  },
  series: [{ type: "column", data: [{ name: "Widget", y: 12 }] }],
};
```

## 84: What is Highcharts.AST and when do you extend it?

`Highcharts.AST` is the sanitizer that Highcharts uses for HTML and SVG in labels, titles and tooltips. It keeps lists of allowed tags and attributes, and it rejects anything else. Extend the lists only when you use custom elements or custom attributes, such as data attributes for a translation element, and do it before the chart is created. Adding `script` or event handler attributes to the lists would open an XSS path, so keep the additions minimal.

```ts
import { provideHighcharts } from "highcharts-angular";

export const appConfig = {
  providers: [
    provideHighcharts({
      instance: () =>
        import("highcharts/esm/highcharts").then((m) => {
          const Highcharts = m.default;
          Highcharts.AST.allowedAttributes.push("data-label-key");
          return Highcharts;
        }),
    }),
  ],
};
```

## 85: How do you render an Angular component inside a chart label?

Highcharts only accepts HTML strings, so the Angular component must be turned into a DOM element first. The wrapper's docs use Angular Elements: you define a custom element with `createCustomElement`, allow its tag in `Highcharts.AST.allowedTags`, and put the element's `outerHTML` in a `useHTML` string. The component then runs as a normal Angular component inside the chart. Use this only for a few labels, because each element is a separate Angular view.

## 86: What do you need to install for Angular Elements with useHTML?

Install `@angular/elements`, then register the tag and its attribute names in `Highcharts.AST.allowedTags` and `allowedAttributes`. Define the element once, for example in the component constructor after checking `customElements.get(tag)`, so repeated component creation does not call `customElements.define` twice, which throws.

```bash
npm install @angular/elements
```

## 87: How do you test a component that uses highcharts-angular with TestBed?

Import the component into a TestBed test, and provide a stub Highcharts instance through `provideHighcharts({ instance })`. That keeps the test fast and avoids SVG measuring in the test DOM. Query the host element for the chart container, and assert on the options you passed rather than on the rendered SVG.

```ts
import { TestBed } from "@angular/core/testing";
import { provideHighcharts } from "highcharts-angular";
import { RevenueComponent } from "./revenue.component";

const fakeHighcharts = {
  chart: (_el: HTMLElement, _options: unknown, cb: (c: unknown) => void) => {
    const chart = { renderer: {}, update: () => {}, destroy: () => {} };
    cb(chart);
    return chart;
  },
  setOptions: () => {},
} as never;

it("creates a chart", async () => {
  TestBed.configureTestingModule({
    imports: [RevenueComponent],
    providers: [
      provideHighcharts({ instance: () => Promise.resolve(fakeHighcharts) }),
    ],
  });
  const fixture = TestBed.createComponent(RevenueComponent);
  fixture.detectChanges();
  await fixture.whenStable();
  expect(fixture.nativeElement.querySelector("highcharts-chart")).toBeTruthy();
});
```

## 88: How do you avoid loading the real Highcharts in unit tests?

Pass a stub through the `instance` option of `provideHighcharts`, which the wrapper calls instead of the default dynamic import. The stub needs only the methods the wrapper and your code call, such as `chart` and `setOptions`. Keep one real Highcharts test for a page-level check in an end-to-end suite that runs in a real browser.

## 89: How do you test that an options change reaches the chart?

Use the stub from the previous question and record the calls to `update` on the chart object. Change a signal in the component, call `fixture.detectChanges()`, and wait for the effect. Then assert that `update` was called with the new options. This tests your wiring, not Highcharts' rendering.

## 90: Why do SVG assertions fail in jsdom?

jsdom does not implement layout or SVG measuring methods such as `getBBox`, so Highcharts' drawing code throws or produces zero sizes. Use a stub instance in unit tests, or run visual checks in a real browser with Playwright or Cypress. If you must use the real library in jsdom, stub the missing methods on the element prototypes first.

## 91: How does the wrapper behave during server-side rendering?

The directive checks `isPlatformServer` in its constructor. On the server it returns before it registers any effect or loads Highcharts, so the element renders empty, with the size from your CSS. Highcharts needs a browser for its drawing code, so the server never executes it. This is why SSR works without extra configuration.

## 92: How do you show a chart in an Angular Universal app without errors?

Rely on the wrapper's server check, and reserve the chart's space with CSS so the server HTML has the right layout. Do not read `window` or `document` in your own chart code outside of browser-only hooks. If your options use functions that touch the DOM, call them from an `afterNextRender` callback, which runs only in the browser.

```ts
import { Component, afterNextRender, signal } from "@angular/core";

@Component({
  selector: "app-ssr-safe",
  template: `<p>{{ ready() ? "chart ready" : "loading" }}</p>`,
})
export class SsrSafeComponent {
  readonly ready = signal(false);

  constructor() {
    afterNextRender(() => this.ready.set(true));
  }
}
```

## 93: How do you avoid hydration mismatches with a chart?

Hydration compares the server DOM with the client DOM, so a chart that draws differently on the client produces a mismatch. Keep the chart's container the same on both sides, with a fixed CSS size and no content injected on the server. If a chart must differ, render it behind a signal that is set in `afterNextRender`, so the server output stays a plain placeholder.

## 94: How do you use highcharts-angular in a zoneless application?

Nothing special is required. The directive uses signal effects and the `PendingTasks` service, so Angular knows the chart load is in progress, and it does not depend on zone.js to pick up changes. Update options through signals and `computed`, and call `chart.update` or `series.setData` for direct changes. Zone-based code and zoneless code work the same way for the wrapper.

## 95: What does PendingTasks do in the wrapper?

The wrapper wraps the async chart load in `PendingTasks.run`. Angular counts it as pending work, so `ApplicationRef.isStable` waits until the chart has been created. This matters for SSR's stability check and for tests that call `whenStable`. Without it, a test could end while the chart is still loading.

## 96: How do you show a loading state while Highcharts loads?

Show your own placeholder until the first `chartInstance` emits, using a signal set in the output handler. The wrapper does not render a spinner for you. Use the same container size as the chart, so the page does not shift when the chart appears.

```ts
import { Component, signal } from "@angular/core";
import type Highcharts from "highcharts/esm/highcharts";
import { HighchartsChartComponent } from "highcharts-angular";

@Component({
  selector: "app-loading-chart",
  imports: [HighchartsChartComponent],
  template: `
    <div class="chart">
      @if (!ready()) {
        <p>Loading chart…</p>
      }
      <highcharts-chart
        [options]="options"
        (chartInstance)="ready.set(true)"
        class="inner"
      />
    </div>
  `,
  styles: [
    `
      .chart {
        position: relative;
        height: 320px;
      }
      .inner {
        display: block;
        height: 100%;
      }
    `,
  ],
})
export class LoadingChartComponent {
  readonly ready = signal(false);
  readonly options: Highcharts.Options = {
    series: [{ type: "line", data: [1, 2, 3] }],
  };
}
```

## 97: How do you add a map with proj4 projection support?

Install `proj4` and `@types/proj4`, then pass the library to `chart.proj4` in the chart options, as the wrapper's FAQ describes. Map charts that use projections need it. Load the map module first, then create the chart.

```ts
import proj4 from "proj4";

const options: Highcharts.Options = {
  chart: { proj4 },
  series: [{ type: "map", data: [] }],
};
```

## 98: How do you handle "Property does not exist" errors for Highcharts internals?

Highcharts' public typings do not expose every internal property, such as `axis.dataMin`. Create a local type that extends `Highcharts.Options` or the relevant object type with the fields you use, and cast the value to that type at one point. Do not cast the whole options object to `any`, because that hides typos in public options.

```ts
import type Highcharts from "highcharts/esm/highcharts";

type AxisWithInternals = Highcharts.Axis & { dataMin?: number };

const axis = {} as AxisWithInternals;
console.log(axis.dataMin);
```

## 99: How do you resolve TypeScript errors when importing a Highcharts module?

Highcharts ships declaration files for its ESM modules, so most imports type-check without changes. If TypeScript reports a missing declaration, add `declare module 'highcharts/esm/modules/*';` in a `.d.ts` file in your `src` folder, or follow the Highcharts TypeScript guide. Keep the declaration narrow, because a wildcard hides type errors in the modules you do use.

## 100: How do you use a local JavaScript wrapper file with highcharts-angular?

Put the wrapper in a `.js` file, then set `allowJs: true` in `tsconfig.json`. Load it from `providePartialHighcharts` with a relative path. If TypeScript reports TS5055, follow the import-form note in the wrapper README.

```json
{
  "compilerOptions": {
    "allowJs": true
  }
}
```

# Advanced Questions (101-150)

## 101: How is the shared Highcharts instance created, and why is it a singleton?

The `HighchartsChartService` is a root service. On its first `load` call it awaits the loader, applies the global modules and global options once, and caches that promise. Every chart in the app then gets the same `Highcharts` object. A singleton is required because `Highcharts.setOptions` and module registration mutate one shared object, so two instances would disagree about themes, modules and defaults.

## 102: Why does the directive keep the loaded instance and the chart in signals?

The two signals, `loadedHighcharts` and `chart`, let effects react to the moment each value becomes available. The chart-creation effect runs when Highcharts is loaded and the constructor type is known, and the update effect runs when a chart exists. Using signals avoids manual subscriptions and makes the ordering explicit, so no code has to guess whether the chart is ready.

## 103: How does the chart-creation effect avoid re-creating the chart on option changes?

The effect reads `constructorType` and the loaded instance as tracked dependencies, but it reads `options` inside `untracked`. An options change therefore does not re-run the creation effect. The initial options are used once to draw the chart, and the separate update effect applies later changes with `chart.update`.

## 104: What is the purpose of PendingTasks in the directive?

The initialization runs inside `PendingTasks.run`, which tells Angular that asynchronous work is in progress. The app is not stable until the chart is created, so `ApplicationRef.isStable` and `whenStable` in tests or SSR wait for it. Without this, a server render could finish before the chart exists, and a test could assert before the chart is drawn.

## 105: How does the directive guard against a chart created after the component is destroyed?

The load is asynchronous, so the component can be destroyed while Highcharts is still loading. The directive sets `isDestroyed` in a `DestroyRef` callback, and both the load continuation and the creation effect check it before they set the loaded instance or create a chart. This prevents a chart from being drawn into a detached element and leaking.

## 106: Why does the update effect skip its first run after creation?

When the chart is created, the constructor already used the current options. If the update effect ran right away, it would call `chart.update` with the same options, which is wasted work and can trigger an extra redraw. The effect stores the last chart it saw and returns early on the first pass for that chart, so it only updates on later option changes.

## 107: How does the wrapper handle an options change that arrives before Highcharts has loaded?

Changes before the chart exists are not lost. The creation effect reads the current `options` when it finally runs, so the chart is drawn with the latest value. The update effect returns early while there is no chart, so no update is attempted against a missing instance. The only state that matters is the value at creation time.

## 108: How do component-level modules interact with the shared instance?

Component-level modules are loaded into the same singleton, so once a module is in, every chart can use it. The wrapper caches each factory's load, which means a second component that uses the same factory does not reload the code. Modules are global too: a module loaded for one dashboard widget also becomes available to every other widget in the same session.

## 109: What are the risks of loading modules and themes per component?

Highcharts has no supported way to unload a module, so the code stays in memory for the rest of the session. A theme set through `setOptions` also stays active for every later chart, including charts in other routes. Load shared themes once at the application level, and keep component-level modules to features that only one area needs.

## 110: How do you design routes that need different Highcharts modules?

Give each lazy route its own `providePartialHighcharts` in its route providers, so the module chunk is loaded only when the route opens. Keep the base chart and the shared theme at the application level. Routes that never show a stock or map chart then never download those modules.

```ts
import { Routes } from "@angular/router";
import { providePartialHighcharts } from "highcharts-angular";

export const routes: Routes = [
  {
    path: "markets",
    loadComponent: () =>
      import("./markets/markets.component").then((m) => m.MarketsComponent),
    providers: [
      providePartialHighcharts({
        modules: () => [import("highcharts/esm/modules/stock")],
      }),
    ],
  },
];
```

## 111: How do you measure the bundle cost of Highcharts modules?

Build the app with production settings and inspect the output with a bundle analyzer, then compare the chunk sizes before and after you add a module. Measure gzip and brotli sizes, because those are what users download. Do not quote numbers from memory in a design doc, because the size of a module changes with each Highcharts release.

## 112: How do you reduce the Highcharts footprint in a production app?

Load only the modules the chart types need, load modules through `providePartialHighcharts` instead of globally, and keep the `instance` factory on the ESM build so the bundler can split it. Avoid importing the whole `highcharts/esm/highstock` build when you only need the core chart. Remove unused themes and the exporting module if the app never exports.

## 113: When should you load the boost module for large datasets?

The boost module (`highcharts/esm/modules/boost`) moves rendering of large series to a faster path, which helps when a series has many thousands of points. It has limits, so some series types and features are not supported or behave differently. Test the chart with real data, and check that tooltips, markers and events still work before you turn it on in production.

```ts
providePartialHighcharts({
  modules: () => [import("highcharts/esm/modules/boost")],
});
```

## 114: When should you use series.setData or addPoint instead of chart.update?

Use `series.setData(data, true)` when the whole data set changes but the structure of the chart stays the same, and `series.addPoint(point, true, shift)` when you stream new values and want the oldest value dropped with `shift`. Both skip the options merge that `chart.update` performs. Use `chart.update` only when options such as axes, titles or series types change.

## 115: How do you handle a live stream of data with signals?

Keep the stream outside the template and push each value into the chart with `addPoint` on the chart instance, not through a new options object on every message. Run the stream outside the Angular zone, and batch updates with `requestAnimationFrame` or a timer when messages arrive faster than the screen refreshes. Signals should hold summary state, not every point.

```ts
import { Component, DestroyRef, inject, NgZone } from "@angular/core";
import type Highcharts from "highcharts/esm/highcharts";

@Component({ selector: "app-stream", template: `` })
export class StreamComponent {
  private chart?: Highcharts.Chart;
  private readonly zone = inject(NgZone);
  private readonly destroyRef = inject(DestroyRef);

  attach(chart: Highcharts.Chart, source: EventSource): void {
    this.chart = chart;
    this.zone.runOutsideAngular(() => {
      source.onmessage = (event) => {
        const value = Number(event.data);
        this.chart?.series[0].addPoint([Date.now(), value], true, true);
      };
    });
    this.destroyRef.onDestroy(() => source.close());
  }
}
```

## 116: How do you keep updates fast with OnPush?

Use `ChangeDetectionStrategy.OnPush` on every component that holds a chart, and feed it through signals or new input references. Then Angular checks the template only when an input or signal it reads changes, and a chart update does not trigger a full tree check. Avoid calling methods in templates that build new options objects, because each check creates a new reference and forces `chart.update`.

## 117: How do you structure a dashboard with many charts?

Provide the shared modules and theme once at the application level, and give each widget its own `@defer` block so widgets far down the page are only created when they scroll in. Put the widgets' data in a shared service with signals, so each chart reads its own slice. This keeps the library loaded once and the number of live charts low.

## 118: How do you handle charts in resizable grids or split panes?

Observe each chart's host with a `ResizeObserver` and call `chart.reflow()` when its size changes, as covered earlier. Set a minimum height on the grid cell so a collapsed panel does not give the chart zero height. In drag layouts, reflow after the drop, not on every pointer move, to avoid a redraw per frame.

## 119: How do you prevent memory leaks with charts in a long-lived app?

Let the directive destroy the chart, and do not keep chart references in services or global stores after the component is gone. `Highcharts.charts` is a global array of the charts that exist, so a chart that is not destroyed stays in it. Remove your own event listeners, timers and streams in `DestroyRef` callbacks, because those hold references to the chart through closures.

## 120: How do you check that a chart is destroyed when a component is removed?

Create the component in a test, destroy the fixture, and check that `Highcharts.charts` no longer contains the chart. Repeat the cycle in a loop and watch the heap in the browser for growth. Stub Highcharts for the unit test, and use a real browser for the heap check.

## 121: What security risks do charts bring, and how do you reduce them?

Highcharts renders titles, labels, tooltips and axis text as HTML when `useHTML` is set or when a formatter returns markup. Untrusted text in those places is a cross-site scripting risk, so keep user data in plain text fields, use `pointFormat` placeholders, and escape any value you put into HTML. Keep the built-in AST allow-lists as they are, and do not add `script` or event attributes to them. Also check the data that comes from your API, because it is the usual source of injected text.

## 122: What are the trade-offs of extending Highcharts.AST?

Extending the lists makes it possible to render custom elements inside chart labels, but each addition widens what the chart accepts as HTML. The safest option is to keep the allow-lists unchanged and render only elements you define, such as your own Angular Elements. If you add tags, add the fewest possible and review the change like any code that touches HTML.

## 123: How do you build a custom tooltip that shows an Angular component?

Highcharts tooltips are DOM strings, so an Angular component cannot be placed in them directly. You either render a plain HTML tooltip with a formatter and your own styles, or you use Angular Elements and `useHTML` as described earlier. For a tooltip with interactive content, a better approach is to draw your own overlay element with an Angular component and position it using the point's coordinates from the chart events.

## 124: How would you connect a chart to an NgRx or signal store?

Select the data from the store with a `computed` or selector, and map it to the chart's options in one place. Keep the mapping pure, so the options change only when the selected data changes, and use distinct selectors to avoid new references for unchanged data. For high-frequency updates, route them through `series.addPoint` or `setData` instead of rebuilding options.

## 125: How do you handle Highcharts licensing in a commercial Angular product?

The wrapper is MIT-licensed, but Highcharts is a separate product, and commercial use requires a Highcharts license. Check the current terms on the Highcharts license page, choose the license type that covers your deployment model, and record it in your project documentation. Keep the Highcharts version pinned in the lockfile, so the license you bought covers the code you ship.

## 126: When would you choose a different Angular chart wrapper over highcharts-angular?

Choose highcharts-angular when you need Highcharts' features, such as Stock with its navigator and range selector, Gantt, Maps and the accessibility and exporting modules, and when its license fits your product. Choose a library with a license and feature set that fits better if you only need basic charts, or if commercial Highcharts licensing is not acceptable. Compare the wrapper's license, bundle cost, and the chart types you actually need before you decide.

## 127: How do you migrate a module that imports HighchartsChartModule to v5?

Remove `HighchartsChartModule` from the NgModule imports and import `HighchartsChartComponent` or `HighchartsChartDirective` into each standalone component that uses a chart. Call `provideHighcharts()` once in the application config, and move any global Highcharts setup into its `options` or `modules` keys. Any non-standalone NgModule that still declares charts must import the standalone pieces directly.

```ts
// before (v4, NgModule based)
// @NgModule({ imports: [HighchartsChartModule], declarations: [SalesComponent] })

// after (v5, standalone)
import { Component } from "@angular/core";
import { HighchartsChartComponent } from "highcharts-angular";

@Component({
  selector: "app-sales",
  imports: [HighchartsChartComponent],
  template: `<highcharts-chart [options]="options" class="chart" />`,
  styles: [
    `
      .chart {
        display: block;
        height: 320px;
      }
    `,
  ],
})
export class SalesComponent {
  readonly options = { series: [{ type: "line", data: [1, 2] }] };
}
```

## 128: How do you replace the callbackFunction input with chartInstance?

Remove `[callbackFunction]="myFunction"` and bind `(chartInstance)="myFunction($event)"` instead. The output is called once with the chart, just like the old callback, so the handler body usually stays the same.

```html
<!-- before -->
<highcharts-chart [options]="options" [callbackFunction]="onChart" />

<!-- after -->
<highcharts-chart [options]="options" (chartInstance)="onChart($event)" />
```

## 129: Why do the Angular 19 and Highcharts 12.2 minimums matter when you upgrade?

The wrapper is built on signal inputs, signal models and outputs, which need Angular 19 or newer, and its types and module paths follow Highcharts 12.2 or newer. An older Angular or Highcharts can fail to compile the wrapper or fail at runtime. Upgrade Angular and Highcharts first, then move to the matching wrapper version.

## 130: How do you check that the installed versions match after an upgrade?

Run `npm ls highcharts highcharts-angular @angular/core` and check that each line shows one version that satisfies the wrapper's peer range. Duplicate Highcharts entries mean two copies are installed, which causes modules to attach to the wrong instance. Fix duplicates by aligning the version ranges in `package.json`, then reinstall.

## 131: How do you migrate [(update)] and [oneToOne] bindings?

Remove `[(update)]` and rely on the default update behavior of `options`. For `oneToOne`, replace the implicit series matching with explicit series ids and `series.setData`, `chart.addSeries` or `series.remove` calls. Both inputs are deprecated and slated for removal, so new code should not use them.

## 132: How do you avoid duplicate work in chart events that also run during export?

Highcharts creates a separate chart for export, and the `load` event runs for it too. Check `chart.renderer.forExport` at the start of the handler, and return early when it is `true`. The wrapper's `chartInstance` already skips the export chart, so this check is only needed when you attach handlers through `chart.events.load` in the options.

```ts
const options: Highcharts.Options = {
  chart: {
    events: {
      load(this: Highcharts.Chart) {
        if (this.renderer.forExport) {
          return;
        }
        console.log("main chart loaded");
      },
    },
  },
  series: [{ type: "line", data: [1, 2] }],
};
```

## 133: How do you change the exported image without changing the on-screen chart?

Use the `exporting.chartOptions` option, which is merged into the options used only for the export chart. Set a larger title font, a white background or a different legend position there. The on-screen chart keeps its own options, so the user sees no change until they export.

## 134: How do you keep a stock navigator and range selector usable on narrow screens?

Set `navigator.enabled` and `rangeSelector.enabled` based on the container width, which you read from a signal updated by a `ResizeObserver`. Keep the range buttons short, and let the navigator take the full width under the main chart. On phones, a smaller `height` and fewer buttons usually fit better than a horizontal scroll.

## 135: How do you control a map view with signals?

Set `mapView` options such as `center`, `zoom` and `projection` from a `computed` value, and keep `mapNavigation.enabled` on so users can zoom. Changing the view through options calls `chart.update`, which redraws the map. For frequent changes, such as a pan animation, call the chart's `mapView` methods through `chartInstance` instead.

## 136: How do you update a Gantt chart when tasks change?

Build the Gantt series data from the task list in a `computed` signal, and let the wrapper call `chart.update` when the list changes. For single-task edits, find the point by id and call `point.update` or `series.setData`. Use `constructorType="ganttChart"` from the start, because switching later re-creates the chart.

## 137: How do you choose the chart type at runtime?

Store the chart type in a signal and bind it to `constructorType`. Expect the chart to be destroyed and created again when the value changes, so this is best for user choices that happen rarely. If the user switches often, keep one component per type and show the one you need.

## 138: A chart is blank after you navigate to its route. What do you check?

Check that the container has a height in CSS, because a blank chart is usually a zero-height element. Next confirm that the route provides the modules the chart needs, since `stockChart` or `mapChart` fails when its module is not loaded. Finally open the console, because a failed module load logs `Highcharts failed to load; chart was not created.`

## 139: The chart does not update after you change the options. What is wrong?

The most common cause is a mutation of a nested object, which keeps the same reference, so the directive does not see a change. Replace the object or derive it with `computed`. Also check that `update` has not been bound to `false` through the deprecated `[(update)]` binding.

## 140: The console says a Highcharts constructor is not available. What do you fix?

The constructor (`stockChart`, `mapChart` or `ganttChart`) is registered by a module, so the module is not loaded into the shared instance when the chart is created. Add the matching module to `providePartialHighcharts` for that component, or to `provideHighcharts`. The wrapper waits for the modules factory before it creates the chart, so a missing constructor means the module is absent from the factory, or the factory's import failed and logged an error.

## 141: The page shows a hydration error around a chart. How do you diagnose it?

The server and browser DOM differ inside the chart area. Look for content that depends on browser-only values, such as the window size or the current time, in the options or the template. Move that content behind `afterNextRender`, and give the container a fixed CSS height so both sides render the same box.

## 142: The app loads Highcharts twice. What is the likely cause?

Two different module systems are in use, for example the CommonJS `highcharts` entry in one file and `highcharts/esm/highcharts` in another. Each entry creates its own instance, so modules loaded on one do not affect the other. Use the ESM path everywhere, including in module factories, and check the bundle for two copies of the Highcharts code.

## 143: The chart flickers on every change detection cycle. What causes it?

The template probably calls a method that returns a new options object each time, such as `[options]="makeOptions()"`. Each check produces a new reference, so the wrapper calls `chart.update` on every pass, which redraws the chart. Build the options in a `computed` signal and bind the signal instead.

```ts
// causes an update on every change detection pass
// <highcharts-chart [options]="makeOptions()" />

// stable reference, updates only when its signals change
readonly options = computed<Highcharts.Options>(() => ({
  series: [{ type: 'line', data: this.values() }],
}));
```

## 144: How do you write a reusable chart component with typed inputs?

Wrap `highcharts-chart` in your own component, take the options as a required signal input, and expose only the inputs your design system needs. The wrapper stays an implementation detail, so you can change it later without touching every page. Keep the public type as `Highcharts.Options` for flexibility, or narrow it for a specific chart kind.

```ts
import { ChangeDetectionStrategy, Component, input } from "@angular/core";
import type Highcharts from "highcharts/esm/highcharts";
import { HighchartsChartComponent } from "highcharts-angular";

@Component({
  selector: "ds-chart",
  imports: [HighchartsChartComponent],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<highcharts-chart [options]="options()" class="ds-chart" />`,
  styles: [
    `
      .ds-chart {
        display: block;
        width: 100%;
        height: var(--ds-chart-height, 320px);
      }
    `,
  ],
})
export class DsChartComponent {
  readonly options = input.required<Highcharts.Options>();
}
```

## 145: How do you type series options for a specific chart kind?

Use the series option types from the `Highcharts` namespace, such as `Highcharts.SeriesLineOptions`, `Highcharts.SeriesColumnOptions` or `Highcharts.SeriesGanttOptions`. They describe the fields valid for that series type, which catches typos like a misspelled `dataLabels` key. Keep the array typed, and let the chart's options object use the union type.

```ts
import type Highcharts from "highcharts/esm/highcharts";

const line: Highcharts.SeriesLineOptions = { type: "line", data: [1, 2, 3] };
const columns: Highcharts.SeriesColumnOptions = {
  type: "column",
  data: [4, 5],
};

const options: Highcharts.Options = { series: [line, columns] };
```

## 146: How do you match chart labels to the Angular locale?

Set the Highcharts `lang` option from the locale your app uses, for example the month names and the decimal and thousands separators. Read the locale from `LOCALE_ID`, then pass the translated strings in `lang` through a global `setOptions` call or through a `computed` options value. Test a non-English locale, because some formats, such as a comma decimal separator, look wrong only in that locale.

## 147: How do you switch between light and dark chart themes without a reload?

Keep the theme in a signal and build the chart colors and backgrounds from it in a `computed` options value. The wrapper calls `chart.update` when the theme changes, so the chart restyles in place. Global theme modules are different: they change `setOptions` for every chart, so use them only for a theme that never changes at runtime.

## 148: How do you render an Angular component as a chart tooltip or annotation?

Highcharts only renders strings, so use the Angular CDK portal approach that the wrapper FAQ mentions: create an overlay with the CDK, attach a component to it, and position it from the point's coordinates in a chart event. For a simple HTML label, use Angular Elements and `useHTML` instead. Choose the overlay for rich content, and keep the Highcharts tooltip for plain data.

## 149: An accessibility audit flags the chart. What do you configure?

Load the accessibility module, then give the chart a clear title and a description. Use `accessibility.description` on the series or chart so screen readers announce what the chart shows, and keep the data table available through the built-in options. Check colors for contrast, and do not rely on color alone to tell series apart, because markers or dash styles help.

```ts
const options: Highcharts.Options = {
  title: { text: "Monthly orders" },
  accessibility: {
    description: "Orders rose each month from January to April.",
  },
  series: [
    {
      type: "line",
      name: "Orders",
      data: [40, 55, 62, 71],
      dashStyle: "Solid",
      marker: { symbol: "circle" },
    },
  ],
};
```

## 150: When would you choose the directive over the component in a shared design system?

Use the directive when the design system provides the container, such as a card, a grid cell or a flex item, and the chart should fill it without an extra element. Use the component when the chart is the whole widget and you want a single tag with no host markup to manage. Pick one pattern for the whole system, so teams do not mix styling approaches for the same chart.
