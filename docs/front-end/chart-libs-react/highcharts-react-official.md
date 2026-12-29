# Highcharts React Interview Questions and Answers

_Last updated: December 29, 2026_

This file covers 150 interview questions and answers about using Highcharts in React through the two official wrapper packages: `highcharts-react-official` (the older one, version 3.2.4) and `@highcharts/react` (the current one, version 5.5.0, built for Highcharts v13.1.1). The split is 50 easy, 50 moderate and 50 advanced questions. The answers target `@highcharts/react` 5.x and `highcharts-react-official` 3.2.x, and they call out what changed between them. Questions about Highcharts itself (chart types, options, Stock, Maps) are covered in the separate Highcharts file.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is highcharts-react-official?](#1-what-is-highcharts-react-official)
- [2: What is @highcharts/react?](#2-what-is-highchartsreact)
- [3: Which of the two packages should a new React project install?](#3-which-of-the-two-packages-should-a-new-react-project-install)
- [4: Is highcharts-react-official deprecated yet?](#4-is-highcharts-react-official-deprecated-yet)
- [5: When will highcharts-react-official be deprecated?](#5-when-will-highcharts-react-official-be-deprecated)
- [6: What peer dependencies does highcharts-react-official 3.x need?](#6-what-peer-dependencies-does-highcharts-react-official-3x-need)
- [7: What peer dependencies does @highcharts/react 5.x need?](#7-what-peer-dependencies-does-highchartsreact-5x-need)
- [8: Which Highcharts version does @highcharts/react 5.5.0 target?](#8-which-highcharts-version-does-highchartsreact-550-target)
- [9: How do you install highcharts-react-official along with Highcharts?](#9-how-do-you-install-highcharts-react-official-along-with-highcharts)
- [10: How do you install @highcharts/react?](#10-how-do-you-install-highchartsreact)
- [11: Why is the old package named highcharts-react-official?](#11-why-is-the-old-package-named-highcharts-react-official)
- [12: What is the license situation for the two Highcharts React packages?](#12-what-is-the-license-situation-for-the-two-highcharts-react-packages)
- [13: How do you render a basic chart with highcharts-react-official?](#13-how-do-you-render-a-basic-chart-with-highcharts-react-official)
- [14: How do you render a basic chart with @highcharts/react?](#14-how-do-you-render-a-basic-chart-with-highchartsreact)
- [15: What is the role of the highcharts prop in the old wrapper?](#15-what-is-the-role-of-the-highcharts-prop-in-the-old-wrapper)
- [16: What does the options prop accept?](#16-what-does-the-options-prop-accept)
- [17: What is the Chart component in @highcharts/react?](#17-what-is-the-chart-component-in-highchartsreact)
- [18: What are chart element components such as Title and Tooltip?](#18-what-are-chart-element-components-such-as-title-and-tooltip)
- [19: What is a series component and how do you import one?](#19-what-is-a-series-component-and-how-do-you-import-one)
- [20: How do you add a line series in @highcharts/react?](#20-how-do-you-add-a-line-series-in-highchartsreact)
- [21: What does containerProps do?](#21-what-does-containerprops-do)
- [22: What is the callback prop?](#22-what-is-the-callback-prop)
- [23: How do you get the chart instance from a ref?](#23-how-do-you-get-the-chart-instance-from-a-ref)
- [24: What does HighchartsReactRefObject contain?](#24-what-does-highchartsreactrefobject-contain)
- [25: What is the default export of highcharts-react-official?](#25-what-is-the-default-export-of-highcharts-react-official)
- [26: Does highcharts-react-official have a named export?](#26-does-highcharts-react-official-have-a-named-export)
- [27: What is the purpose of the constructorType prop?](#27-what-is-the-purpose-of-the-constructortype-prop)
- [28: What constructor values does chartConstructor accept?](#28-what-constructor-values-does-chartconstructor-accept)
- [29: How do you switch to a stock chart in each package?](#29-how-do-you-switch-to-a-stock-chart-in-each-package)
- [30: How do you import a Highcharts module in each package?](#30-how-do-you-import-a-highcharts-module-in-each-package)
- [31: What does allowChartUpdate control?](#31-what-does-allowchartupdate-control)
- [32: What does the immutable prop do?](#32-what-does-the-immutable-prop-do)
- [33: What does updateArgs control?](#33-what-does-updateargs-control)
- [34: How do you pass a Highcharts instance to the component?](#34-how-do-you-pass-a-highcharts-instance-to-the-component)
- [35: What are setHighcharts and getHighcharts?](#35-what-are-sethighcharts-and-gethighcharts)
- [36: How do you set the chart height and width with Chart props?](#36-how-do-you-set-the-chart-height-and-width-with-chart-props)
- [37: How do you set a title with the Chart component?](#37-how-do-you-set-a-title-with-the-chart-component)
- [38: Where do you put custom CSS classes on a chart?](#38-where-do-you-put-custom-css-classes-on-a-chart)
- [39: How do you type options in TypeScript with @highcharts/react?](#39-how-do-you-type-options-in-typescript-with-highchartsreact)
- [40: What is ChartOptions?](#40-what-is-chartoptions)
- [41: What is SeriesProps?](#41-what-is-seriesprops)
- [42: What is SeriesOptions?](#42-what-is-seriesoptions)
- [43: What does the Highcharts export from @highcharts/react give you?](#43-what-does-the-highcharts-export-from-highchartsreact-give-you)
- [44: What is the import path for the Stock chart component?](#44-what-is-the-import-path-for-the-stock-chart-component)
- [45: What is the import path for Maps?](#45-what-is-the-import-path-for-maps)
- [46: What is the Claude skill that ships with @highcharts/react?](#46-what-is-the-claude-skill-that-ships-with-highchartsreact)
- [47: Where do I find the official documentation for @highcharts/react?](#47-where-do-i-find-the-official-documentation-for-highchartsreact)
- [48: Which React version is required by @highcharts/react?](#48-which-react-version-is-required-by-highchartsreact)
- [49: Do both packages support React Server Components?](#49-do-both-packages-support-react-server-components)
- [50: How do you use a 'use client' directive with Highcharts?](#50-how-do-you-use-a-use-client-directive-with-highcharts)

### Moderate Questions (51-100)

- [51: How does the wrapper update the chart when props change?](#51-how-does-the-wrapper-update-the-chart-when-props-change)
- [52: Why should chart state live in React state rather than imperative calls?](#52-why-should-chart-state-live-in-react-state-rather-than-imperative-calls)
- [53: How do you update series data from React state?](#53-how-do-you-update-series-data-from-react-state)
- [54: How do you add or remove a series dynamically with the Series component?](#54-how-do-you-add-or-remove-a-series-dynamically-with-the-series-component)
- [55: How do you use the generic Series component with a type prop?](#55-how-do-you-use-the-generic-series-component-with-a-type-prop)
- [56: How do you configure tooltips with the Tooltip component?](#56-how-do-you-configure-tooltips-with-the-tooltip-component)
- [57: How do you configure axes with XAxis and YAxis?](#57-how-do-you-configure-axes-with-xaxis-and-yaxis)
- [58: How do you configure PlotOptions in @highcharts/react?](#58-how-do-you-configure-plotoptions-in-highchartsreact)
- [59: How do you add a legend and control its position?](#59-how-do-you-add-a-legend-and-control-its-position)
- [60: How do you enable the Exporting module?](#60-how-do-you-enable-the-exporting-module)
- [61: How do you enable the Accessibility module in @highcharts/react?](#61-how-do-you-enable-the-accessibility-module-in-highchartsreact)
- [62: How do you load a module like Boost with its component?](#62-how-do-you-load-a-module-like-boost-with-its-component)
- [63: How does the generic Series component load modules automatically?](#63-how-does-the-generic-series-component-load-modules-automatically)
- [64: How do you use the Drilldown module?](#64-how-do-you-use-the-drilldown-module)
- [65: How do you attach event handlers to series?](#65-how-do-you-attach-event-handlers-to-series)
- [66: How do you read a point on click from an event?](#66-how-do-you-read-a-point-on-click-from-an-event)
- [67: How do you add a custom React component inside a tooltip?](#67-how-do-you-add-a-custom-react-component-inside-a-tooltip)
- [68: What is the renderToHTML prop used for?](#68-what-is-the-rendertohtml-prop-used-for)
- [69: How do you handle the Next.js App Router with Highcharts?](#69-how-do-you-handle-the-nextjs-app-router-with-highcharts)
- [70: How do you migrate highcharts-react-official props to Chart props?](#70-how-do-you-migrate-highcharts-react-official-props-to-chart-props)
- [71: How do you migrate highcharts-react-official options into JSX children?](#71-how-do-you-migrate-highcharts-react-official-options-into-jsx-children)
- [72: What is constructorType and what replaces it?](#72-what-is-constructortype-and-what-replaces-it)
- [73: What replaces the immutable prop?](#73-what-replaces-the-immutable-prop)
- [74: What replaces allowChartUpdate?](#74-what-replaces-allowchartupdate)
- [75: What replaces updateArgs?](#75-what-replaces-updateargs)
- [76: How do you migrate the ref from highcharts-react-official to @highcharts/react?](#76-how-do-you-migrate-the-ref-from-highcharts-react-official-to-highchartsreact)
- [77: How does the ref container differ between the two packages?](#77-how-does-the-ref-container-differ-between-the-two-packages)
- [78: How do you migrate module imports from highcharts/modules to @highcharts/react/modules?](#78-how-do-you-migrate-module-imports-from-highchartsmodules-to-highchartsreactmodules)
- [79: How do you migrate Highcharts TypeScript types in a v3 project?](#79-how-do-you-migrate-highcharts-typescript-types-in-a-v3-project)
- [80: How do you migrate from v4 to v5 imports?](#80-how-do-you-migrate-from-v4-to-v5-imports)
- [81: How does data mutation behave in @highcharts/react?](#81-how-does-data-mutation-behave-in-highchartsreact)
- [82: What is allowMutatingData and why does it matter?](#82-what-is-allowmutatingdata-and-why-does-it-matter)
- [83: How do you test a component that renders Highcharts with Jest or Vitest?](#83-how-do-you-test-a-component-that-renders-highcharts-with-jest-or-vitest)
- [84: How do you run Highcharts in jsdom tests?](#84-how-do-you-run-highcharts-in-jsdom-tests)
- [85: How do you make the chart responsive to its parent size?](#85-how-do-you-make-the-chart-responsive-to-its-parent-size)
- [86: How do you handle resize events in a chart component?](#86-how-do-you-handle-resize-events-in-a-chart-component)
- [87: How do you apply theming with colors and backgroundColor props?](#87-how-do-you-apply-theming-with-colors-and-backgroundcolor-props)
- [88: How do you use styledMode with CSS?](#88-how-do-you-use-styledmode-with-css)
- [89: How do you handle large data with Boost?](#89-how-do-you-handle-large-data-with-boost)
- [90: How do you use Highcharts with Vite and what pitfalls exist?](#90-how-do-you-use-highcharts-with-vite-and-what-pitfalls-exist)
- [91: How do you avoid bundling the full Highcharts library?](#91-how-do-you-avoid-bundling-the-full-highcharts-library)
- [92: How do you clean up a chart on unmount?](#92-how-do-you-clean-up-a-chart-on-unmount)
- [93: How do you show a loading state while data loads?](#93-how-do-you-show-a-loading-state-while-data-loads)
- [94: How do you use a Highcharts ref to call redraw after a state change?](#94-how-do-you-use-a-highcharts-ref-to-call-redraw-after-a-state-change)
- [95: How do you use the callback prop safely?](#95-how-do-you-use-the-callback-prop-safely)
- [96: How does the Chart component handle children that are not option components?](#96-how-does-the-chart-component-handle-children-that-are-not-option-components)
- [97: Why must series not be nested inside axis or option components?](#97-why-must-series-not-be-nested-inside-axis-or-option-components)
- [98: How do you use Highcharts with Server Side Rendering?](#98-how-do-you-use-highcharts-with-server-side-rendering)
- [99: How do you prevent hydration mismatches with Highcharts?](#99-how-do-you-prevent-hydration-mismatches-with-highcharts)
- [100: How do you add a custom Highcharts module that has no component?](#100-how-do-you-add-a-custom-highcharts-module-that-has-no-component)

### Advanced Questions (101-150)

- [101: How does option reconciliation work in @highcharts/react?](#101-how-does-option-reconciliation-work-in-highchartsreact)
- [102: How does option merge order work: options, props, children?](#102-how-does-option-merge-order-work-options-props-children)
- [103: How do you force a chart to re-create from scratch in v5?](#103-how-do-you-force-a-chart-to-re-create-from-scratch-in-v5)
- [104: What are the performance costs of frequent prop changes?](#104-what-are-the-performance-costs-of-frequent-prop-changes)
- [105: How do you batch updates in React 18 and 19 to reduce chart redraws?](#105-how-do-you-batch-updates-in-react-18-and-19-to-reduce-chart-redraws)
- [106: How do you use transitions or deferred values with chart data?](#106-how-do-you-use-transitions-or-deferred-values-with-chart-data)
- [107: How do you handle streaming data with @highcharts/react?](#107-how-do-you-handle-streaming-data-with-highchartsreact)
- [108: How do you security-harden tooltips and labels against HTML injection?](#108-how-do-you-security-harden-tooltips-and-labels-against-html-injection)
- [109: Why does data-hc-option matter for untrusted input?](#109-why-does-data-hc-option-matter-for-untrusted-input)
- [110: What is the security issue fixed in v5.5.0 around data-hc-option?](#110-what-is-the-security-issue-fixed-in-v550-around-data-hc-option)
- [111: How do you protect against XSS when using useHTML labels?](#111-how-do-you-protect-against-xss-when-using-usehtml-labels)
- [112: How does the Highcharts license affect production use?](#112-how-does-the-highcharts-license-affect-production-use)
- [113: What is the difference between the commercial license and the MIT license for the wrapper?](#113-what-is-the-difference-between-the-commercial-license-and-the-mit-license-for-the-wrapper)
- [114: How do you choose between highcharts-react-official and @highcharts/react in a long-lived codebase?](#114-how-do-you-choose-between-highcharts-react-official-and-highchartsreact-in-a-long-lived-codebase)
- [115: How do you plan a migration from highcharts-react-official to @highcharts/react in a large app?](#115-how-do-you-plan-a-migration-from-highcharts-react-official-to-highchartsreact-in-a-large-app)
- [116: How do you run both packages side by side during a migration?](#116-how-do-you-run-both-packages-side-by-side-during-a-migration)
- [117: What are the risks of pinning highcharts to an old version?](#117-what-are-the-risks-of-pinning-highcharts-to-an-old-version)
- [118: How do you handle the Highcharts peer dependency when upgrading to v13?](#118-how-do-you-handle-the-highcharts-peer-dependency-when-upgrading-to-v13)
- [119: Why does @highcharts/react require highcharts 13 or later?](#119-why-does-highchartsreact-require-highcharts-13-or-later)
- [120: How does @highcharts/react handle the Highcharts instance when multiple copies are bundled?](#120-how-does-highchartsreact-handle-the-highcharts-instance-when-multiple-copies-are-bundled)
- [121: What bug did the v5.4.0 Vite fix address?](#121-what-bug-did-the-v540-vite-fix-address)
- [122: Why is the duplicate Highcharts declarations bug in v5.5.0 relevant to TypeScript augmentation?](#122-why-is-the-duplicate-highcharts-declarations-bug-in-v550-relevant-to-typescript-augmentation)
- [123: How do you extend Highcharts types with declare module for ChartOptions?](#123-how-do-you-extend-highcharts-types-with-declare-module-for-chartoptions)
- [124: What is the chart callback's forExport check for?](#124-what-is-the-chart-callbacks-forexport-check-for)
- [125: How does the export copy of a chart differ in callback behavior?](#125-how-does-the-export-copy-of-a-chart-differ-in-callback-behavior)
- [126: How do you use the Boost module for millions of points with React?](#126-how-do-you-use-the-boost-module-for-millions-of-points-with-react)
- [127: What does the official package do with a changing constructorType?](#127-what-does-the-official-package-do-with-a-changing-constructortype)
- [128: How do you write a wrapper component around Chart for reuse across a design system?](#128-how-do-you-write-a-wrapper-component-around-chart-for-reuse-across-a-design-system)
- [129: Why should wrapper components avoid hooks in Highcharts React?](#129-why-should-wrapper-components-avoid-hooks-in-highcharts-react)
- [130: How do you test that the chart got the right options without a browser?](#130-how-do-you-test-that-the-chart-got-the-right-options-without-a-browser)
- [131: How do you debug a chart that does not update after a state change?](#131-how-do-you-debug-a-chart-that-does-not-update-after-a-state-change)
- [132: How do you debug a missing series or module error?](#132-how-do-you-debug-a-missing-series-or-module-error)
- [133: How do you handle accessibility requirements such as keyboard navigation in React charts?](#133-how-do-you-handle-accessibility-requirements-such-as-keyboard-navigation-in-react-charts)
- [134: How do you audit bundle size of Highcharts with React?](#134-how-do-you-audit-bundle-size-of-highcharts-with-react)
- [135: How do you approach a scenario where the chart must be rendered in a server response?](#135-how-do-you-approach-a-scenario-where-the-chart-must-be-rendered-in-a-server-response)
- [136: How do you choose between the generic Series and dedicated series components?](#136-how-do-you-choose-between-the-generic-series-and-dedicated-series-components)
- [137: What is the role of the Logger export?](#137-what-is-the-role-of-the-logger-export)
- [138: What does the wrapper do when the highcharts prop changes at runtime?](#138-what-does-the-wrapper-do-when-the-highcharts-prop-changes-at-runtime)
- [139: Why might a React 19 upgrade break highcharts-react-official?](#139-why-might-a-react-19-upgrade-break-highcharts-react-official)
- [140: How do you handle the peer dependency warnings between react and react-dom?](#140-how-do-you-handle-the-peer-dependency-warnings-between-react-and-react-dom)
- [141: What changed in the ref type for TypeScript users between packages?](#141-what-changed-in-the-ref-type-for-typescript-users-between-packages)
- [142: When should you use the Chart component's dataTable prop?](#142-when-should-you-use-the-chart-components-datatable-prop)
- [143: How do you configure the Highcharts Data module in React?](#143-how-do-you-configure-the-highcharts-data-module-in-react)
- [144: How do you structure a dashboard with several charts sharing one theme?](#144-how-do-you-structure-a-dashboard-with-several-charts-sharing-one-theme)
- [145: How would you architect a reusable chart component library on top of @highcharts/react?](#145-how-would-you-architect-a-reusable-chart-component-library-on-top-of-highchartsreact)
- [146: Scenario: a dashboard uses highcharts-react-official and must ship in Q1 2027. What do you do?](#146-scenario-a-dashboard-uses-highcharts-react-official-and-must-ship-in-q1-2027-what-do-you-do)
- [147: Scenario: a chart re-renders on every keystroke and is slow. How do you fix it?](#147-scenario-a-chart-re-renders-on-every-keystroke-and-is-slow-how-do-you-fix-it)
- [148: Scenario: a chart must export to PNG and PDF from a React button. How do you do it?](#148-scenario-a-chart-must-export-to-png-and-pdf-from-a-react-button-how-do-you-do-it)
- [149: Scenario: a team sees "Cannot read properties of undefined" when rendering a chart in Next.js. How do you triage?](#149-scenario-a-team-sees-cannot-read-properties-of-undefined-when-rendering-a-chart-in-nextjs-how-do-you-triage)
- [150: Scenario: you must justify choosing Highcharts over Recharts or Chart.js in React. What is your answer?](#150-scenario-you-must-justify-choosing-highcharts-over-recharts-or-chartjs-in-react-what-is-your-answer)

---

# Easy Questions (1-50)

## 1: What is highcharts-react-official?

It is the older official React wrapper for Highcharts, published on npm as `highcharts-react-official`. It exports one component, `HighchartsReact`, which takes a Highcharts `options` object and renders it into a div. The latest version is 3.2.4, released in November 2026, and it is MIT licensed. Its README and changelog now mark it for deprecation.

## 2: What is @highcharts/react?

It is the current official React integration for Highcharts, maintained by Highsoft. Instead of one component that takes an options object, it gives you JSX components: `Chart` for the container, element components such as `Title` and `Tooltip`, and series components such as `LineSeries`. The latest version is 5.5.0, which targets Highcharts v13.1.1. It requires React 18 or later.

## 3: Which of the two packages should a new React project install?

Install `@highcharts/react`. The older package is on its way out, and all new work, documentation and typings go to the newer one. The only reason to start on `highcharts-react-official` now is a legacy codebase that you cannot migrate yet.

## 4: Is highcharts-react-official deprecated yet?

Not yet, but it has a deprecation notice. Version 3.2.4 added a notice in its README that says the package will be deprecated in Q1 2027. It links to the v4 and v5 migration guides for `@highcharts/react`. The package still installs and works, so existing projects can keep running, but no new features are planned for it.

## 5: When will highcharts-react-official be deprecated?

The official notice says Q1 2027, which is the first quarter of 2027. Treat that as the deadline for planning, not as the day the package stops working. Npm packages that are deprecated usually still install, but they get no new features or fixes, so a migration should be done before the next React or Highcharts release breaks it.

## 6: What peer dependencies does highcharts-react-official 3.x need?

The README lists React 16.8 or later and Highcharts 6.0.0 or later for version 3.x. Those are the minimum tested versions, and they are much older than current releases. In practice you install `react` and `highcharts` yourself, and the wrapper uses whatever Highcharts instance you hand it.

## 7: What peer dependencies does @highcharts/react 5.x need?

The package.json lists `react` and `react-dom` at version 18 or later, `highcharts` at version 13.0.0 or later, and `@types/react` at version 18 or later as an optional peer. Npm installs the peers automatically from npm 7 onward. The Highcharts peer is a range with no upper cap, so check the Highcharts version you get after install.

## 8: Which Highcharts version does @highcharts/react 5.5.0 target?

The package header says it was built for Highcharts v13.1.1. The changelog for v5.4.0 says it is fully compatible and supported with Highcharts 13.1.1. You can still install a newer `highcharts` 13.x, but the typings are generated against 13.1.1, so note the version when you upgrade.

## 9: How do you install highcharts-react-official along with Highcharts?

Install both packages with npm. The wrapper does not bundle Highcharts, so you need the `highcharts` package in your project as well.

```bash
npm install highcharts highcharts-react-official
```

## 10: How do you install @highcharts/react?

Run `npm install @highcharts/react`. Highcharts and React come in as peer dependencies, and npm 7 and later install them automatically. If you use pnpm or yarn, install `highcharts` and `react` explicitly so the peer resolution is clear.

```bash
npm install @highcharts/react
```

## 11: Why is the old package named highcharts-react-official?

The name `highcharts-react` was already taken on npm, so the official package was published as `highcharts-react-official`. The FAQ in its README explains this. It is a naming detail, but it explains why searches for "highcharts-react" often return a third-party package instead of the official one.

## 12: What is the license situation for the two Highcharts React packages?

The `highcharts-react-official` package is MIT licensed. The `@highcharts/react` package uses the "SEE LICENSE IN LICENSE.txt" license, and its README points to the Highcharts license pages. Highcharts itself is a commercial product with its own license terms, separate from either wrapper, so check that your use of Highcharts is covered.

## 13: How do you render a basic chart with highcharts-react-official?

Import `Highcharts` and the component, then pass the Highcharts instance and an options object. The `highcharts` prop is how the component gets the Highcharts namespace.

```tsx
import Highcharts from "highcharts";
import HighchartsReact from "highcharts-react-official";

const options: Highcharts.Options = {
  title: { text: "Monthly sales" },
  series: [{ type: "line", data: [1, 3, 2, 4] }],
};

export function SalesChart() {
  return <HighchartsReact highcharts={Highcharts} options={options} />;
}
```

## 14: How do you render a basic chart with @highcharts/react?

Import `Chart` and the element and series components from the package, then put them inside `Chart` as children. You do not pass an options object, and you usually do not import `Highcharts` yourself.

```tsx
import { Chart, Title } from "@highcharts/react";
import { LineSeries } from "@highcharts/react/series/Line";

export function SalesChart() {
  return (
    <Chart>
      <Title>Monthly sales</Title>
      <LineSeries data={[1, 3, 2, 4]} />
    </Chart>
  );
}
```

## 15: What is the role of the highcharts prop in the old wrapper?

The `highcharts` prop passes the Highcharts namespace into the component. The README says that if you leave it out, the component looks up Highcharts on `window`, which fails in server-rendered code and when Highcharts is loaded as an ES module. Passing it explicitly is the safe choice, and it is also how you pass a Highcharts instance that already has modules attached.

## 16: What does the options prop accept?

The `options` prop accepts a Highcharts configuration object, the same one you would give to `Highcharts.chart()`. In the old wrapper it is required. In `@highcharts/react` it is optional and is merged in first, before the direct props and the children. The typed version is `ChartOptions`, which is the same as `Highcharts.Options`.

## 17: What is the Chart component in @highcharts/react?

`Chart` is the root component. It creates the Highcharts chart in a div, watches its props and children, and keeps the chart in sync when they change. Series, element components and module components go inside it. It also accepts chart-level props such as `height`, `backgroundColor` and `styledMode`.

## 18: What are chart element components such as Title and Tooltip?

They are React components that set one part of the chart configuration. Examples are `Title`, `Subtitle`, `Legend`, `Tooltip`, `XAxis`, `YAxis` and `PlotOptions`. You place them as children of `Chart`, and each one maps to an option path in Highcharts. Their props mirror the Highcharts option names.

## 19: What is a series component and how do you import one?

A series component draws one series of data, such as a line or a column series. Dedicated components sit under the `@highcharts/react/series/` path, named after the series type, for example `@highcharts/react/series/Line` exports `LineSeries`. The generic `Series` component takes a `type` prop when the type is only known at runtime.

## 20: How do you add a line series in @highcharts/react?

Import `LineSeries` from its series path, and pass the data and a name as props. Put it inside `Chart`, next to the other element components.

```tsx
import { Chart, Title, Legend } from "@highcharts/react";
import { LineSeries } from "@highcharts/react/series/Line";

export function Revenue() {
  return (
    <Chart>
      <Title>Revenue</Title>
      <Legend />
      <LineSeries name="2026" data={[12, 18, 15, 22]} />
    </Chart>
  );
}
```

## 21: What does containerProps do?

`containerProps` passes HTML attributes to the div that Highcharts renders into. You can use it for `className`, a `style` with a size, a `data-` attribute or an `aria-label`. It exists in both packages. Use it to size the chart with CSS instead of hard-coding the size in the options.

```tsx
import { Chart } from "@highcharts/react";
import { LineSeries } from "@highcharts/react/series/Line";

export function Sized() {
  return (
    <Chart
      containerProps={{
        className: "revenue-chart",
        style: { width: "100%", height: 360 },
      }}
    >
      <LineSeries data={[1, 2, 3]} />
    </Chart>
  );
}
```

## 22: What is the callback prop?

`callback` is a function that runs once, after the chart has loaded. It receives the chart instance as its first argument, and `this` points to the same chart. It does not run again on later updates. Use it for work that needs the chart object, such as adding a custom label, and read the chart from the argument because the component ref is not set yet at that time.

## 23: How do you get the chart instance from a ref?

Create a ref typed with `HighchartsReactRefObject` and pass it to the component. The chart is on `ref.current.chart`. The ref also exposes the container element.

```tsx
import { useRef } from "react";
import { Chart, type HighchartsReactRefObject } from "@highcharts/react";
import { LineSeries } from "@highcharts/react/series/Line";

export function Example() {
  const ref = useRef<HighchartsReactRefObject>(null);
  return (
    <Chart ref={ref}>
      <LineSeries data={[1, 2, 3]} />
    </Chart>
  );
}
```

Read `ref.current?.chart` only in event handlers or effects, after the chart has mounted.

## 24: What does HighchartsReactRefObject contain?

It is an interface with two fields. `chart` is the Highcharts `Chart` object, and `container` is the div element the chart is rendered into. In the new package `container` is typed as `HTMLDivElement`. In the old package it is a `React.RefObject<HTMLDivElement>`, so you read `.current` on it.

## 25: What is the default export of highcharts-react-official?

The package's default export is the `HighchartsReact` component. The README's TypeScript section says the component is also a namespace for its props type. Since version 3.2.1 you can import the prop and ref types by name too, using `import HighchartsReact, { HighchartsReactRefObject, HighchartsReactProps } from 'highcharts-react-official'`.

## 26: Does highcharts-react-official have a named export?

Yes. The official docs show the default import, and since version 3.2.0 the package also has a named export, `HighchartsReact`. The named export was added to make ESM and TypeScript imports easier, so either form works in 3.2.x.

## 27: What is the purpose of the constructorType prop?

`constructorType` picks which Highcharts factory creates the chart. The default is `'chart'`. Use `'stockChart'` for Highstock, `'mapChart'` for Highmaps and `'ganttChart'` for Gantt. The value must match a factory that exists on the Highcharts instance you passed in. Changing it after mount recreates the chart, because the old one cannot be turned into a different constructor.

## 28: What constructor values does chartConstructor accept?

In `@highcharts/react`, the prop is named `chartConstructor` instead of `constructorType`. Its type is the union `"chart" | "stockChart" | "ganttChart" | "mapChart"`. The name change is one of the breaking differences you need to rename when you move over.

## 29: How do you switch to a stock chart in each package?

In the old package, set `constructorType="stockChart"` and import from `highcharts/highstock`, as the README example does. In `@highcharts/react`, set `chartConstructor="stockChart"` on `Chart`. The v4 and v5 guides also list a `@highcharts/react/Stock` entry point that exports a `StockChart` component, so check that page before you copy either example.

## 30: How do you import a Highcharts module in each package?

In the old package, you import the module file and call it with the Highcharts instance. For example, `import HighchartsExporting from 'highcharts/modules/exporting'` followed by `HighchartsExporting(Highcharts)`. In `@highcharts/react` the first choice is a module component, imported from `@highcharts/react/modules/<Name>`. You fall back to a direct import from `highcharts/es-modules/masters/modules/<name>.src.js` only when there is no component.

## 31: What does allowChartUpdate control?

In the old wrapper, `allowChartUpdate` decides whether a change to props calls `chart.update()` on the existing chart. The default is `true`. Setting it to `false` stops the component from updating the chart, which is useful when you want to keep the chart fixed after its first render. The prop does not exist in the `@highcharts/react` typings.

## 32: What does the immutable prop do?

In the old wrapper, `immutable={true}` tells the component to destroy and recreate the chart whenever a prop changes, instead of calling `chart.update()`. The README calls it useful in some cases but slower than a regular update. It is not part of the `@highcharts/react` props, so for a forced remount use the React `key` prop instead.

## 33: What does updateArgs control?

`updateArgs` is an array of the optional arguments passed to `chart.update()`, in the order `[redraw, oneToOne, animation]`. The default is `[true, true, true]`. Setting `[false, false, false]` lets you batch several updates before one redraw. The prop is part of the old wrapper only. The new package does its own update logic and does not expose these arguments.

## 34: How do you pass a Highcharts instance to the component?

In the old package, pass it as the `highcharts` prop. In `@highcharts/react`, use `setHighcharts(instance)` once at startup if you need a custom Highcharts instance everywhere. The `Chart` component also accepts a `highcharts` prop for a per-chart override.

## 35: What are setHighcharts and getHighcharts?

They are named exports from `@highcharts/react` that set and read the global Highcharts reference the package uses. `setHighcharts(newHC?)` replaces it, and calling it without an argument resets it to the default instance. `getHighcharts()` returns the current instance. Use them when your app loads Highcharts with a custom build or extra modules and you want every chart to use that build.

## 36: How do you set the chart height and width with Chart props?

`Chart` takes `height` and `width` props that map to `chart.height` and `chart.width` in the options. You can also pass a size through `containerProps.style`. The two approaches differ: the props set the chart's internal size, while the container style sets the box around it. For responsive layouts, a container style with percentage width is usually better.

```tsx
import { Chart } from "@highcharts/react";
import { LineSeries } from "@highcharts/react/series/Line";

export function Fixed() {
  return (
    <Chart height={320} width={640}>
      <LineSeries data={[1, 2, 3]} />
    </Chart>
  );
}
```

## 37: How do you set a title with the Chart component?

Use the `Title` component as a child, or the `title` prop on `Chart`, which maps to `title.text`. The component form is preferred because it keeps the chart declarative and lets you pass extra title options such as `style` or `align` as props. The `title` prop is handy for simple text only.

```tsx
import { Chart } from "@highcharts/react";
import { LineSeries } from "@highcharts/react/series/Line";

export function Titled() {
  return (
    <Chart title="Quarterly revenue">
      <LineSeries data={[1, 2, 3]} />
    </Chart>
  );
}
```

## 38: Where do you put custom CSS classes on a chart?

Put them in `containerProps.className` for the wrapper div. Highcharts also adds its own classes inside the container, such as `highcharts-root`, which you can target with CSS. To style the chart itself, set `chart.styledMode` to `true` and write CSS rules against the Highcharts classes, instead of setting inline colors in the options.

## 39: How do you type options in TypeScript with @highcharts/react?

Use `ChartOptions` for the `options` prop of `Chart`. The package README says this is the recommended type, in place of importing `Options` from `highcharts` directly. Both resolve to the same Highcharts type, but `ChartOptions` stays in sync with the Highcharts instance the package uses.

```tsx
import { type ChartOptions, Chart } from "@highcharts/react";

const options: ChartOptions = { chart: { backgroundColor: "#fff" } };

export const Example = () => <Chart options={options} />;
```

## 40: What is ChartOptions?

`ChartOptions` is an exported type alias for `HC.Options`, the full Highcharts options type. It replaces the older `HighchartsOptionsType` name that the v4 typings used. The v5 migration guide lists the rename as a breaking change, so projects on v4 typings need to update their imports.

## 41: What is SeriesProps?

`SeriesProps` is the props type of a series component. It takes an optional generic for the series type and defaults to `'line'`. The props include the common series fields as direct props, such as `name`, `color` and `data`, and an `options` prop for anything else. Use `SeriesProps<'pie'>` to type the props of a pie series wrapper.

## 42: What is SeriesOptions?

`SeriesOptions<K>` is the options type for one series type `K`, with the `type` key removed. A wrapper that always builds a column series can type its `options` prop as `SeriesOptions<'column'>` and get autocomplete for column-only fields.

## 43: What does the Highcharts export from @highcharts/react give you?

It exports the Highcharts namespace types, so you can write `Highcharts.TooltipOptions` or similar with `import type { Highcharts } from '@highcharts/react'`. The types come from the same `highcharts` package the integration uses, so they match the runtime. Changelog v5.5.0 fixed a bug where this export did not expose the types at all, so use 5.5.0 or later for it.

## 44: What is the import path for the Stock chart component?

The v4 and v5 migration guides mention a `@highcharts/react/Stock` entry point that exports `StockChart`. Specialized chart types have their own entry points, and `@highcharts/react/Maps` exports `MapsChart`. Confirm the exact export names in the version you install, because the guides are the source for these paths and the package itself is generated.

## 45: What is the import path for Maps?

The v4 migration guide gives `@highcharts/react/Maps` with the `MapsChart` component for map charts. Use that path with map series components from `@highcharts/react/series/Map`. Map data also needs the Highcharts Maps module and a topology file, which is a separate concern from the wrapper.

## 46: What is the Claude skill that ships with @highcharts/react?

The package ships a Claude Code skill at `.claude/skills/highcharts-react/SKILL.md`. Its README says to copy it into the project's `.claude/skills/` folder with a script in the package. The skill lists the rules to follow, such as updating through React state and preferring dedicated series components.

## 47: Where do I find the official documentation for @highcharts/react?

The README links to the Highcharts React documentation under `highcharts.com/docs/react/getting-started`. It also links to the TypeScript guide and to component pages such as `chart-elements/tooltip` and `modules/boost`. Use those pages, not blog posts, for the current prop names, because the package is generated from them.

## 48: Which React version is required by @highcharts/react?

Version 5.x requires React 18 or later and React DOM 18 or later. The old package supported React 16.8 and later. If your app is on React 16 or 17, you cannot upgrade to `@highcharts/react` without first upgrading React.

## 49: Do both packages support React Server Components?

Neither package renders a chart on the server in a useful way, because Highcharts needs a browser. The chart components must run on the client. In a React Server Components setup, put `'use client'` at the top of any file that renders a chart, and pass data down to it from server components.

## 50: How do you use a 'use client' directive with Highcharts?

Add `'use client';` as the first line of the file that imports the chart components. The directive tells the framework to run that file in the browser. Put the chart in its own client component and keep data fetching in server components.

```tsx
"use client";

import { Chart } from "@highcharts/react";
import { LineSeries } from "@highcharts/react/series/Line";

export default function Trend({ data }: { data: number[] }) {
  return (
    <Chart>
      <LineSeries data={data} />
    </Chart>
  );
}
```

# Moderate Questions (51-100)

## 51: How does the wrapper update the chart when props change?

The old wrapper calls `chart.update()` with the new options when the component re-renders, using the `updateArgs` and `allowChartUpdate` settings. The new `Chart` component keeps the chart in sync with its props and children, so a re-render changes only the parts of the configuration that changed. In both cases the chart is not recreated, which is why changing data is cheap compared with remounting.

## 52: Why should chart state live in React state rather than imperative calls?

The rule in Highsoft's Claude skill is to never call imperative Highcharts methods for ordinary updates, and to change the chart through React state instead. When React state and the chart can drift apart, the UI shows one thing and the chart another. Keeping the data in state means the wrapper always renders the chart from the same source of truth.

## 53: How do you update series data from React state?

Keep the data in `useState` and pass it to the series component. When you set a new array, the wrapper updates the series. This is the normal flow, and it avoids calling `series.setData()` yourself.

```tsx
import { useState } from "react";
import { Chart, Title } from "@highcharts/react";
import { LineSeries } from "@highcharts/react/series/Line";

export function Live() {
  const [values, setValues] = useState([1, 3, 2]);
  return (
    <>
      <button
        onClick={() => setValues((v) => [...v, Math.round(Math.random() * 10)])}
      >
        Add point
      </button>
      <Chart>
        <Title>Values</Title>
        <LineSeries data={values} />
      </Chart>
    </>
  );
}
```

## 54: How do you add or remove a series dynamically with the Series component?

Render the generic `Series` component from a list, with a stable `id` or `key` per series. Adding an item to the list adds a series, and removing one removes it. Without stable keys React cannot tell which series moved, so the update may reassign data to the wrong series.

```tsx
import { useState } from "react";
import { Chart, Series } from "@highcharts/react";

export function Lines() {
  const [series, setSeries] = useState([
    { id: "a", name: "Alpha", data: [1, 2, 3] },
    { id: "b", name: "Beta", data: [2, 1, 4] },
  ]);

  return (
    <Chart>
      {series.map((s) => (
        <Series key={s.id} id={s.id} name={s.name} type="line" data={s.data} />
      ))}
    </Chart>
  );
}
```

## 55: How do you use the generic Series component with a type prop?

Pass `type` to `Series` with the series type name as a string, such as `"line"`, `"column"` or `"heatmap"`. Use it when the type is only known at runtime, for example when a user picks a chart type from a menu. For a fixed type, a dedicated component like `LineSeries` gives better typing.

## 56: How do you configure tooltips with the Tooltip component?

Render `Tooltip` as a child of `Chart` and pass the tooltip options as props, such as `shared` or `valueSuffix`. Format strings are templates, so any user-supplied text placed in them must be escaped before it reaches the tooltip. The component is the declarative way to set `tooltip` options.

```tsx
import { Chart } from "@highcharts/react";
import { Tooltip } from "@highcharts/react/options/Tooltip";
import { LineSeries } from "@highcharts/react/series/Line";

export function Latency() {
  return (
    <Chart>
      <Tooltip shared valueSuffix=" ms" />
      <LineSeries name="Latency" data={[120, 98, 143]} />
    </Chart>
  );
}
```

## 57: How do you configure axes with XAxis and YAxis?

Use `XAxis` and `YAxis` as children of `Chart`. Pass `categories` for labels, `min` and `max` for ranges and `title` for an axis title. These map to `xAxis` and `yAxis` in the options. The v5 changelog notes that inherited options such as `currentDateIndicator` on `XAxis` and `labels.symbol` on `YAxis` were missing in v5.3 and fixed in v5.4.

```tsx
import { Chart, XAxis, YAxis } from "@highcharts/react";
import { ColumnSeries } from "@highcharts/react/series/Column";

export function Months() {
  return (
    <Chart>
      <XAxis categories={["Jan", "Feb", "Mar"]} />
      <YAxis min={0} />
      <ColumnSeries data={[4, 7, 5]} />
    </Chart>
  );
}
```

## 58: How do you configure PlotOptions in @highcharts/react?

Use `PlotOptions` as a child. It accepts the generic `series` key and also specific keys such as `line` and `column`, which the v4 changelog added. Put shared settings like `dataLabels` or `marker` here, so every series of that kind picks them up.

## 59: How do you add a legend and control its position?

Add the `Legend` component as a child. Set `align`, `verticalAlign` and `layout` as props to move it. Leave it out entirely if the series names are shown elsewhere, because Highcharts shows a legend by default for multi-series charts.

## 60: How do you enable the Exporting module?

Import the module component from `@highcharts/react/modules/Exporting` and add it as a child. Then the chart has the hamburger menu for export and print. The exporting module needs the Highcharts exporting file, which the component loads for you, so you do not import it again.

```tsx
import { Chart } from "@highcharts/react";
import { Exporting } from "@highcharts/react/modules/Exporting";
import { LineSeries } from "@highcharts/react/series/Line";

<Chart>
  <Exporting />
  <LineSeries data={[1, 2, 3]} />
</Chart>;
```

## 61: How do you enable the Accessibility module in @highcharts/react?

Import `Accessibility` from `@highcharts/react/modules/Accessibility` and add it as a child. The v5 migration guide says module components moved from `/options` to `/modules`, so an old import path from v4 breaks. The module adds screen reader descriptions, keyboard navigation and high-contrast support.

## 62: How do you load a module like Boost with its component?

Import the `Boost` module component from `@highcharts/react/modules/Boost` and add it as a child of `Chart`. The v4 changelog says Boost, BrokenAxis, DraggablePoints and StockTools each have a component. Boost matters most for large datasets, so it is the module you add when a line chart has many points.

## 63: How does the generic Series component load modules automatically?

From v5.3.0, the generic `Series` component lazy-loads the modules that a series type needs. So `<Series type="heatmap" />` works with no manual import. The dedicated components do the same job for their types. This removed a class of "module not loaded" errors that existed in earlier versions.

## 64: How do you use the Drilldown module?

Import `Drilldown` from `@highcharts/react/modules/Drilldown` and add it as a child. Then series points with a `drilldown` property open a nested chart when clicked. The v4.2.0 changelog says the component was added in that release, so it is available in all current versions.

## 65: How do you attach event handlers to series?

Pass an `events` prop to a series component, with handlers such as `click`. The series component accepts `events` as one of its direct props. For a point-level handler, put the event in `PlotOptions` or in the series `point` options through the `options` prop.

```tsx
import { LineSeries } from "@highcharts/react/series/Line";

export function Visits() {
  return (
    <LineSeries
      name="Visits"
      data={[10, 20, 15]}
      events={{
        click: (e) => console.log("series clicked", e.point),
      }}
    />
  );
}
```

## 66: How do you read a point on click from an event?

Highcharts passes an event object whose `point` field holds the clicked point. Read `point.category` for a category axis, or `point.x` and `point.y` for numeric data. Keep the handler small and push the value into state, rather than doing work inside the event.

## 67: How do you add a custom React component inside a tooltip?

The v4.0.0 changelog added component wrapping, which lets a custom React component be used inside the chart. For tooltips and labels, the `renderToHTML` prop is the hook that turns React elements into the HTML string Highcharts needs. This is an advanced technique, so use plain format strings for most tooltips, and keep the component pure, since the string is produced outside React's render cycle.

## 68: What is the renderToHTML prop used for?

The `renderToHTML` prop converts React elements into a static HTML string. Highcharts needs a string for HTML labels and tooltips, so the wrapper calls this function when a React element is passed as that content. If you do not pass it, the built-in renderer is used. Replace it only if your app already has a rendering setup that you need to match.

## 69: How do you handle the Next.js App Router with Highcharts?

Put the chart in a client component with `'use client'`, and load the Highcharts modules in that file, not on the server. In the old package, the README says Next.js runs the code once on the server, where `window` is missing, so the module setup must be guarded with `typeof Highcharts === 'object'`. Dynamic import with `ssr: false` is another common option.

```tsx
"use client";

import dynamic from "next/dynamic";

const Chart = dynamic(() => import("./TrendChart"), { ssr: false });

export default function Page() {
  return <Chart />;
}
```

## 70: How do you migrate highcharts-react-official props to Chart props?

Replace `<HighchartsReact highcharts={Highcharts} options={...} />` with `<Chart>` and move the options into children where you can. Keep `options` for settings that have no component. Drop the `highcharts` prop unless you need a custom instance, and use `setHighcharts` for that instead. Remove `constructorType` in favor of `chartConstructor`.

## 71: How do you migrate highcharts-react-official options into JSX children?

Take each part of the options object and map it to a component. The `title` key becomes `<Title>`, `tooltip` becomes `<Tooltip>`, `xAxis` becomes `<XAxis>` and each entry in `series` becomes a series component. Keep the full object as the `options` prop while you migrate, then move keys one at a time and check the chart after each step.

## 72: What is constructorType and what replaces it?

`constructorType` is the old prop that picks the chart factory. In `@highcharts/react` it is `chartConstructor`, with the values `"chart"`, `"stockChart"`, `"ganttChart"` and `"mapChart"`. The rename is one of the breaking changes you hit when you move, so search the codebase for `constructorType` during the migration.

## 73: What replaces the immutable prop?

In `@highcharts/react` the typings have no `immutable` prop. To force a full recreate, change the React `key` on the `Chart`. React then unmounts the old chart and mounts a new one, which is the same effect as `immutable={true}` on every update. Use it rarely, because a recreate costs more than an update.

```tsx
<Chart key={themeName}>
  <LineSeries data={data} />
</Chart>
```

## 74: What replaces allowChartUpdate?

The new typings do not have `allowChartUpdate`. To stop the chart from updating, stop passing new props or children to it, or memoize the chart so React does not re-render it. Wrap a static chart in `React.memo` if its inputs never change. This is a change in technique, so test the behavior after migrating.

## 75: What replaces updateArgs?

`updateArgs` has no equivalent in `@highcharts/react`. The new `Chart` decides how to apply each change, so you do not pass redraw or animation flags. If you need to batch several changes into one redraw, combine them into one state update so React renders once.

## 76: How do you migrate the ref from highcharts-react-official to @highcharts/react?

Keep `useRef` and change the type to `HighchartsReactRefObject`, which both packages export. The chart is still on `ref.current.chart`. The main difference is that the new `Chart` component's ref type is declared as `unknown`, so you type the ref yourself with `useRef<HighchartsReactRefObject>(null)`.

## 77: How does the ref container differ between the two packages?

In `highcharts-react-official`, `container` is a `React.RefObject<HTMLDivElement>`, so you read `ref.current.container.current`. In `@highcharts/react`, `container` is the `HTMLDivElement` itself, so you read `ref.current.container` directly. Update the code that reads the container during migration, because the type checker will flag it.

## 78: How do you migrate module imports from highcharts/modules to @highcharts/react/modules?

In the old package, you import the module file from `highcharts/modules/<name>` and call it with the Highcharts instance. In the new one, import the module component from `@highcharts/react/modules/<Name>` and put it inside `Chart`. Where no component exists, use the ESM master path `highcharts/es-modules/masters/modules/<name>.src.js`, because v5 moved away from the `/esm` path.

## 79: How do you migrate Highcharts TypeScript types in a v3 project?

The v3 README uses `import * as Highcharts from 'highcharts'` and `Highcharts.Options`. In v5, use `ChartOptions` for the `options` prop, and `import type { Highcharts } from '@highcharts/react'` for other Highcharts types. Keep one source of the type, so that augmentation with `declare module 'highcharts'` still applies.

## 80: How do you migrate from v4 to v5 imports?

Three changes matter. Module components move from `@highcharts/react/options/<Name>` to `@highcharts/react/modules/<Name>`. Pure ESM imports move from `highcharts/esm/...` to `highcharts/es-modules/masters/...`. The type `HighchartsOptionsType` is renamed to `ChartOptions`. Run a search for each old path before you upgrade, then fix the type errors that remain.

## 81: How does data mutation behave in @highcharts/react?

The v4.2.0 changelog says data mutation is disabled by default, controlled by `allowMutatingData` set to `false`. Highcharts normally changes the arrays you pass in, adding internal fields, so React state can end up with unexpected properties. With mutation off, the chart works on its own copy, so your state stays clean.

## 82: What is allowMutatingData and why does it matter?

`allowMutatingData` is a Highcharts chart option that tells it whether it may write into the data arrays and objects you give it. The default in the React package is `false`. If you turn it on, the chart may mutate state objects, which breaks React's assumption that state is never changed in place. Leave it off unless you have a reason.

## 83: How do you test a component that renders Highcharts with Jest or Vitest?

Mock the chart in most tests, so the suite checks your props and state rather than pixels. In Vitest, use `vi.mock('@highcharts/react', ...)` to return a simple div with the props serialized into it. Keep one or two real renders in a browser test, because Highcharts needs layout to draw.

```tsx
import { render, screen } from "@testing-library/react";
import { vi, test, expect } from "vitest";

vi.mock("@highcharts/react", () => ({
  Chart: ({ children }: { children: React.ReactNode }) => (
    <div data-testid="chart">{children}</div>
  ),
  Title: () => null,
}));

test("renders the chart shell", async () => {
  const { Chart } = await import("@highcharts/react");
  render(<Chart />);
  expect(screen.getByTestId("chart")).toBeTruthy();
});
```

## 84: How do you run Highcharts in jsdom tests?

Highcharts reads layout sizes, which jsdom does not provide, so charts render with zero size and the output is not useful for visual checks. You can still confirm the chart is created and that its options are right. Set `chart.width` and `chart.height` in the options for predictable output, and check the chart object through the ref in the test.

## 85: How do you make the chart responsive to its parent size?

Give the container a percentage width and a fixed or relative height through `containerProps.style`, and let Highcharts follow the container. The `chart.reflow` behavior is on by default, and it resizes the chart when the window changes size. For a chart inside a resizable panel, add a `ResizeObserver` that calls `ref.current.chart.reflow()`.

```tsx
import { useEffect, useRef } from "react";
import { Chart, type HighchartsReactRefObject } from "@highcharts/react";
import { LineSeries } from "@highcharts/react/series/Line";

export function Panel() {
  const ref = useRef<HighchartsReactRefObject>(null);

  useEffect(() => {
    const el = ref.current?.container;
    if (!el) return;
    const ro = new ResizeObserver(() => ref.current?.chart.reflow());
    ro.observe(el);
    return () => ro.disconnect();
  }, []);

  return (
    <Chart ref={ref}>
      <LineSeries data={[1, 2, 3]} />
    </Chart>
  );
}
```

## 86: How do you handle resize events in a chart component?

Use a `ResizeObserver` on the container, not `window.onresize`, so the chart also reacts when its panel changes size without the window changing. Disconnect the observer in the effect cleanup. Keep the callback light, because resize events fire many times during a drag.

## 87: How do you apply theming with colors and backgroundColor props?

`Chart` has `colors`, `backgroundColor` and `borderColor` props that map to the options, so you can set them from a theme object. The v5.5.0 changelog says gradient and pattern colors are accepted now. Keep the palette in one shared module and pass it into every chart, rather than writing colors into each chart.

```tsx
const palette = ["#1e88e5", "#43a047", "#fb8c00"];

<Chart colors={palette} backgroundColor="transparent">
  <LineSeries data={[1, 2, 3]} />
</Chart>;
```

## 88: How do you use styledMode with CSS?

Set `styledMode` on `Chart`. Highcharts then leaves colors and fonts to CSS rules, using classes such as `highcharts-series`. This makes dark mode and theme switching a CSS change. Load the Highcharts default CSS file for styled mode, or write your own rules, because without them the chart looks unstyled.

## 89: How do you handle large data with Boost?

Add the `Boost` module component, which renders large series with WebGL. The v5 README says the Boost module can render millions of points. Use it only on line, scatter or area series that have many points, and keep the other charts on the default renderer, because Boost trades some features for speed.

## 90: How do you use Highcharts with Vite and what pitfalls exist?

Vite works with the ESM build, but Vite v7 and older can pre-bundle Highcharts in development in a way that breaks module order. The v5 migration guide fixes this with `optimizeDeps: { exclude: ['highcharts'] }` in `vite.config`. The guide says production builds are not affected. The v5.4.0 changelog also fixed a `TypeError` on load with Vite.

## 91: How do you avoid bundling the full Highcharts library?

Import only the components and modules you use, from `@highcharts/react` and its series and module paths, instead of importing a full product bundle. The Highsoft skill says to prefer core Highcharts over full product bundles. Check the bundle with a visualizer plugin after each change, because the set of modules you pull in decides the size.

## 92: How do you clean up a chart on unmount?

You do not need to call `destroy()` yourself when the `Chart` component unmounts, because the wrapper tears the chart down. Remove any listeners you added to the chart or window in an effect cleanup. Avoid storing the chart object in a module-level variable, because it would outlive the component.

## 93: How do you show a loading state while data loads?

Render a placeholder or spinner instead of the `Chart` until the data arrives, rather than rendering an empty chart. Highcharts has a loading module for in-chart loading indicators, but a React conditional is simpler and keeps the chart out of the DOM until it has data. Mount the chart once the first data is ready.

## 94: How do you use a Highcharts ref to call redraw after a state change?

Usually you do not need to. A state change re-renders the chart. If you must force a redraw, for example after a container moves in a layout that does not change size, call `ref.current?.chart.reflow()` or `chart.redraw()` from an effect. Keep this rare, because the rule is that React state drives the chart.

## 95: How do you use the callback prop safely?

Use the `chart` argument, not the component ref, because the ref is not set when the callback runs. Keep the work small, and do not set React state directly inside it without a guard, because the callback runs once per mount. The callback also runs for the export copy, where `chart.renderer.forExport` is `true`, so check that flag before doing UI work.

## 96: How does the Chart component handle children that are not option components?

The v5.3 changelog says `children` rendering and typing support all valid JSX patterns, including fragments and arrays. Keep layout wrappers outside `Chart`, so the component tree under `Chart` contains only chart components, and check the rendered chart when you add a new wrapper element.

## 97: Why must series not be nested inside axis or option components?

The Highsoft skill says never nest series components inside axis or option components, because the library only resolves series as direct children of the chart root. A `LineSeries` inside an `XAxis` is ignored or causes a surprising result. Keep the series as siblings of the option components under `Chart`.

## 98: How do you use Highcharts with Server Side Rendering?

Highcharts draws in the browser, so SSR should render a placeholder and then the chart on the client. The v4.2.0 changelog says the package avoids rendering errors on the server, and the old package's README notes that module setup must not run on the server. In frameworks such as Next.js, use a client component with `'use client'`, or load the chart with `ssr: false`.

## 99: How do you prevent hydration mismatches with Highcharts?

Hydration fails when the server markup differs from the client markup. Highcharts writes its own SVG, so the first client render should match the server placeholder. Render the chart only after mount, by setting a `mounted` flag in an effect, and show a fixed-size placeholder div with the same dimensions until then.

```tsx
"use client";

import { useEffect, useState } from "react";

export function SafeChart({ children }: { children: React.ReactNode }) {
  const [mounted, setMounted] = useState(false);
  useEffect(() => setMounted(true), []);
  return mounted ? <>{children}</> : <div style={{ height: 320 }} />;
}
```

## 100: How do you add a custom Highcharts module that has no component?

Import the module file from `highcharts/es-modules/masters/modules/<name>.src.js`. The import runs the module's side effects on the shared Highcharts instance, so it must happen before the chart is created. Import it once at the top of a setup file, not in every chart component, so the order is clear.

```ts
import "highcharts/es-modules/masters/modules/annotations-advanced.src.js";
```

# Advanced Questions (101-150)

## 101: How does option reconciliation work in @highcharts/react?

The `Chart` component builds one options object from three sources on each render, then hands the result to Highcharts. It merges the `options` prop first, then the direct props such as `title` and `height`, then the children, so children win over props and props win over `options`. When the merged result changes, the component applies the difference to the existing chart rather than building a new one.

## 102: How does option merge order work: options, props, children?

The order is `options` first, then direct props, then child components. The v5.2 changelog says child components such as `Title` take precedence over direct props and `options`, which fixed an earlier bug. If a value seems to be ignored, check whether a child sets the same key, because the child wins.

## 103: How do you force a chart to re-create from scratch in v5?

Change the React `key` on the `Chart`. React unmounts the old component, which destroys its Highcharts instance, and mounts a fresh one. This is the replacement for the old `immutable` flag and for `constructorType` changes in the old package. Use it when the chart type or module set changes, not for ordinary data updates.

## 104: What are the performance costs of frequent prop changes?

Each prop change causes React to render the wrapper and then the chart to compare options. Large option objects built on every render cost CPU even when nothing visible changed. Memoize the options and series data with `useMemo`, and keep stable object identity for pieces that do not change. Profile with the React DevTools profiler to see whether the chart or your component dominates.

## 105: How do you batch updates in React 18 and 19 to reduce chart redraws?

Put related state changes in one update, or in one event handler, so React batches them into one render and the chart applies one update. React 18 and later batch state updates inside event handlers and timers by default. Avoid updating a series in a loop of separate `setState` calls, because each call can trigger its own chart update.

## 106: How do you use transitions or deferred values with chart data?

Wrap a non-urgent data change in `startTransition`, or use `useDeferredValue` on the data, so the input stays responsive while the chart catches up. This keeps typing smooth when a chart recalculates on every keystroke. Show the previous chart while the deferred value is pending, which is the default behavior of the deferred value.

## 107: How do you handle streaming data with @highcharts/react?

Keep a bounded window of points in state, and append new points with a functional update. Drop old points so the array stays a fixed length, because Highcharts slows down as the series grows. For high-frequency streams, throttle the state updates to a few per second, which the eye cannot tell apart from every message.

```tsx
const MAX_POINTS = 300;

setPoints((prev) => {
  const next = [...prev, newValue];
  return next.length > MAX_POINTS ? next.slice(-MAX_POINTS) : next;
});
```

## 108: How do you security-harden tooltips and labels against HTML injection?

Tooltips and labels can render HTML when `useHTML` is enabled, and format strings are templates, so untrusted text can inject markup. Escape any user or API text before it goes into a format string, and never put raw strings into `useHTML` labels. Prefer plain text formatters with `pointFormat` values built from numbers, and sanitize any content you truly need as HTML.

## 109: Why does data-hc-option matter for untrusted input?

`data-hc-option` is an attribute that the React integration reads to set a Highcharts option path from a child element. If the attribute value comes from user input, it can point at paths the app did not intend. The v5.5.0 changelog fixed a case where such a path could change objects outside the chart options. Treat any option path as trusted code, and never build one from input.

## 110: What is the security issue fixed in v5.5.0 around data-hc-option?

The changelog says the fix stops `data-hc-option` paths from changing objects outside the chart options when the path comes from untrusted input. It was a path-handling bug, not a remote code execution report. The lesson is to keep option paths constant in your code, upgrade to 5.5.0 or later, and review any code that builds paths from strings.

## 111: How do you protect against XSS when using useHTML labels?

Escape the text before you put it into an HTML label, using a function such as the one in `lodash` or a small escape map for `& < > " '`. Keep `useHTML` off for labels that show user text, because plain SVG text does not parse markup. If you must allow rich text, use a sanitizer with a strict allow list.

```ts
const escapeHtml = (s: string) =>
  s.replace(
    /[&<>"']/g,
    (c) =>
      ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" })[
        c
      ]!,
  );
```

## 112: How does the Highcharts license affect production use?

Highcharts is a commercial product. The wrapper README points to the Highcharts license page for the terms, including those for commercial use, so check that page for your case. The React wrapper license does not grant the Highcharts license, so check both before shipping.

## 113: What is the difference between the commercial license and the MIT license for the wrapper?

The old `highcharts-react-official` package is MIT, so you can use the wrapper code freely. The `@highcharts/react` package uses the "SEE LICENSE IN LICENSE.txt" license, so read that file. Highcharts itself needs its own license in both cases. Read the license file of the package you install, instead of assuming the old terms still apply.

## 114: How do you choose between highcharts-react-official and @highcharts/react in a long-lived codebase?

Choose `@highcharts/react` for new code and for any feature that needs a current module or typing. Stay on `highcharts-react-official` only while a migration is blocked, and record the deadline in the backlog. The deprecation notice points to Q1 2027, so an upgrade planned in early 2027 is too late for a clean migration.

## 115: How do you plan a migration from highcharts-react-official to @highcharts/react in a large app?

Start with an inventory: search for `HighchartsReact`, `constructorType`, `immutable`, `allowChartUpdate`, `updateArgs` and `highcharts/modules`. Migrate one chart type at a time behind a shared wrapper, so each screen changes in one place. Keep the old component and the new one side by side during the work, and compare the rendered chart in tests for each step.

## 116: How do you run both packages side by side during a migration?

Both packages can be installed together, because their names differ and their APIs do not clash. Keep the old imports and the new imports in separate folders, and let each screen pick one. Watch the Highcharts version, because both wrappers must use the same `highcharts` instance, or the modules you load in one will not be on the other.

## 117: What are the risks of pinning highcharts to an old version?

An old Highcharts version has no security fixes or bug fixes from later releases, and it may not work with a newer `@highcharts/react`, which needs 13.0.0 or later. A pin also blocks the React upgrade path, because the wrapper peer ranges constrain both. Pin during a migration only, and lift the pin as soon as the new wrapper is in place.

## 118: How do you handle the Highcharts peer dependency when upgrading to v13?

Install `highcharts@^13` and `@highcharts/react@^5`, then run the type checker and the tests. Check the Highcharts v13 migration notes for changed option names, because the wrapper typings follow Highcharts. The v5.5.0 package is built for v13.1.1, so pinning the exact minor avoids surprises.

## 119: Why does @highcharts/react require highcharts 13 or later?

The v5 wrapper's typings and module paths are generated from Highcharts v13, and the changelog says v5.2.0 capped the peer at 13.0.0. Older Highcharts versions do not have the option types or the module files the component imports. Requiring the same major version keeps the runtime and the typings in step.

## 120: How does @highcharts/react handle the Highcharts instance when multiple copies are bundled?

A bundle with two copies of `highcharts`, for example one from a direct dependency and one from the wrapper, loads two sets of modules, and modules registered on one copy are missing on the other. Use `npm ls highcharts` to find duplicates, then dedupe them. The v5.4.0 changelog fixed a related `TypeError` in Vite, caused by several entry points into the same Highcharts graph.

## 121: What bug did the v5.4.0 Vite fix address?

The v5.3.0 release added on-demand module loading, which gave bundlers several entry points into one Highcharts graph. Vite then threw a `TypeError` on load. The v5.4.0 changelog says this was fixed. If you see a load-time `TypeError` in Vite on an old version, upgrade first before adding workarounds.

## 122: Why is the duplicate Highcharts declarations bug in v5.5.0 relevant to TypeScript augmentation?

The v5.5.0 changelog says exported types such as `ChartOptions` came from a separate copy of the Highcharts declarations, so augmentations of `highcharts` did not apply to them. After the fix, your `declare module 'highcharts'` changes reach `ChartOptions`. If you extended the Highcharts types on an older version and saw no effect, this bug was the likely cause.

## 123: How do you extend Highcharts types with declare module for ChartOptions?

Declare the augmentation in a `.d.ts` file in the project, using `declare module 'highcharts'` and adding your fields to the `Options` interface. The v5 README points to the Highcharts TypeScript docs for this pattern. After the v5.5.0 fix, the `ChartOptions` type picks up the new fields as well.

```ts
// src/highcharts-augment.d.ts
import "highcharts";

declare module "highcharts" {
  interface Options {
    customFlag?: boolean;
  }
}
```

## 124: What is the chart callback's forExport check for?

The chart `callback` also runs for the copy Highcharts makes when it exports the chart. In that copy `chart.renderer.forExport` is `true`. Check that flag before doing UI work, such as setting state or starting a timer, so the export does not trigger side effects.

## 125: How does the export copy of a chart differ in callback behavior?

The export copy is a second chart built from the same options, used to produce the PNG, SVG or PDF. The `callback` runs there too, so code that assumes one chart per component can double up. Guard the body with `if (chart.renderer.forExport) return;` to keep the logic for the on-screen chart only.

## 126: How do you use the Boost module for millions of points with React?

Add the `Boost` module component and set the series data as a typed array or flat numeric array, which Boost reads fastest. Keep the chart's animation off for very large series, and avoid per-point tooltip formatters, because they run for each hovered point. Measure the frame time in the browser, since the gain depends on the chart type and the device.

## 127: What does the official package do with a changing constructorType?

The official package recreates the chart when `constructorType` or the `highcharts` prop changes. The changelog for 3.2.0 says this was a fix for issue 366. Because the chart is rebuilt, any state held inside the chart, such as zoom or selected points, is lost. Keep the constructor type fixed for a given component instance.

## 128: How do you write a wrapper component around Chart for reuse across a design system?

Create a component that accepts domain props, such as `series` and `unit`, and builds the children inside it. Put shared styling in `containerProps` and shared colors in a theme object. Expose the ref by forwarding it, so consumers can reach the chart when they need to.

```tsx
import { forwardRef } from "react";
import { Chart, type HighchartsReactRefObject } from "@highcharts/react";
import { LineSeries } from "@highcharts/react/series/Line";

type Props = { name: string; values: number[] };

export const TrendChart = forwardRef<HighchartsReactRefObject, Props>(
  function TrendChart({ name, values }, ref) {
    return (
      <Chart ref={ref} containerProps={{ className: "trend-chart" }}>
        <LineSeries name={name} data={values} />
      </Chart>
    );
  },
);
```

## 129: Why should wrapper components avoid hooks in Highcharts React?

The Highsoft skill rule says not to use React hooks inside the wrapped functions, because the library calls those functions directly, outside React's render cycle, to save overhead. A hook there fails or runs at the wrong time. Put the state in the parent component and pass it through props, so the children stay plain functions.

## 130: How do you test that the chart got the right options without a browser?

Mock `@highcharts/react` as in the testing answer, and check the props each mocked component receives. For the old package, mock `highcharts-react-official` and assert the `options` prop. This checks your mapping from data to options, which is where most bugs are, and leaves the drawing to Highcharts' own tests.

## 131: How do you debug a chart that does not update after a state change?

Check first that the state is actually changing, and that the component receives the new value. Then check that the new value is not the same object mutated in place, because React skips a render when the reference is unchanged. If the options object is built inside a memo with a stale dependency list, the chart keeps the old values.

## 132: How do you debug a missing series or module error?

Read the error text, which usually names the module or series type. Check that the matching module component is a child of `Chart`, or that the direct import was done before the chart mounted. For the generic `Series`, confirm the wrapper is v5.3.0 or later, because that is when lazy loading of module dependencies was added.

## 133: How do you handle accessibility requirements such as keyboard navigation in React charts?

Add the `Accessibility` module component, and give the chart a `title` and a `description` through its options. Keep the data also in an accessible table or list next to the chart, since screen reader users can read it there. Test with a keyboard and a screen reader, because the module provides the hooks, but the labels still come from your content.

## 134: How do you audit bundle size of Highcharts with React?

Run a bundle analyzer such as `rollup-plugin-visualizer` or `webpack-bundle-analyzer` after each change, and check which modules appear. Confirm that only the series and module components you use appear, and that no full product bundle is in the list. Keep the Boost module and other large modules behind a route split if only one page needs them.

## 135: How do you approach a scenario where the chart must be rendered in a server response?

A chart needs a browser, so a server response cannot run the chart code. The usual option is a server-side rendered static image or SVG, produced by Highcharts' export server or a headless browser, and returned as an image. A client-rendered chart needs a placeholder in the server HTML and a client component for the real chart.

## 136: How do you choose between the generic Series and dedicated series components?

Use a dedicated component like `LineSeries` when the type is fixed. It gives correct typing for its props and is easier to read. Use the generic `Series` with a `type` prop when the type is chosen at runtime, such as a chart type picker. The Highsoft skill says to prefer dedicated components and use `Series` only for dynamic series.

## 137: What is the role of the Logger export?

`@highcharts/react` exports a `Logger` object with a `logLevel` field that can be `"silent"` or `"debug"`, plus a `log` function. Set `logLevel` to `"debug"` during development to see what the integration does on each render. Set it back to `"silent"` in production, so the console stays clean.

## 138: What does the wrapper do when the highcharts prop changes at runtime?

In the old package, changing the `highcharts` prop recreates the chart, as the 3.2.0 changelog says. In `@highcharts/react`, the `highcharts` prop on `Chart` is an override, and switching the Highcharts instance is better done once at startup with `setHighcharts`. Avoid switching instances while charts are mounted, because modules loaded on the old instance are not present on the new one.

## 139: Why might a React 19 upgrade break highcharts-react-official?

The old package declares React 16.8 or later as its peer range, which is open-ended, so npm does not block React 19. Neither its README nor its changelog says it was tested against React 19, so upgrade in a branch and run the tests and the type checker rather than assume it works. Plan the move to `@highcharts/react`, which declares React 18 or later as its peer, at the same time.

## 140: How do you handle the peer dependency warnings between react and react-dom?

Keep `react` and `react-dom` on the same version, because a mismatch makes npm warn and can break rendering. `@highcharts/react` declares both as peers, so npm checks them together. Fix the warning by aligning the versions, not by ignoring the peer check, because the mismatch causes hard-to-trace errors.

## 141: What changed in the ref type for TypeScript users between packages?

In the old package, the ref type is `HighchartsReactRefObject`, with `container` as a `RefObject`. In `@highcharts/react`, the same interface name is used, but `container` is the element itself. The `Chart` component's ref prop is declared as `unknown`, so you annotate the `useRef` yourself. Expect the type checker to flag each place that reads `container.current`.

## 142: When should you use the Chart component's dataTable prop?

The `dataTable` prop maps to Highcharts' `dataTable` option, which holds the data as a table the chart can read. Use it when you want one data source shared by several series, or when the data comes from a table component in the app. Check the data table docs for the exact shape before using it, because it is a newer option than the plain series data.

## 143: How do you configure the Highcharts Data module in React?

Add the `Data` module component from `@highcharts/react/modules/Data`, or import the module file directly if your version lacks the component. Then pass CSV or JSON data through the `data` options of the series, or load it in a `callback` and set the series data. Keep the fetch in your app code, not inside the chart, so errors are easy to handle.

## 144: How do you structure a dashboard with several charts sharing one theme?

Put the theme object in one module, with the palette, fonts and background. Build one wrapper component that applies the theme to every `Chart`, so each chart reads the same values. Use `styledMode` with a CSS variable for dark mode, so switching the theme does not recreate any chart.

## 145: How would you architect a reusable chart component library on top of @highcharts/react?

Layer it in three parts. A base layer wraps `Chart` with the shared theme, accessibility modules and container styles. A domain layer offers components such as `TrendChart` and `CompareChart` with typed props. The app consumes the domain layer only, so a change to Highcharts happens in one place. Publish the library with `@highcharts/react` as a peer dependency, so the app keeps one copy of Highcharts.

## 146: Scenario: a dashboard uses highcharts-react-official and must ship in Q1 2027. What do you do?

First, inventory every chart and its wrapper props, then migrate the most used charts behind a shared wrapper so one file changes per type. Install `@highcharts/react` beside the old package and move one screen at a time, with a visual check after each. Finish the migration before the deprecation date, and keep the old package only until the last screen moves.

## 147: Scenario: a chart re-renders on every keystroke and is slow. How do you fix it?

Find the cause first with the React profiler. Usually the options object is rebuilt on each render, so the chart applies a large update each time. Move the expensive options into `useMemo` keyed on the data that matters, and defer the chart's data with `useDeferredValue` so typing stays fast. Keep the input and the chart in separate components, so the input's state does not re-render the chart.

## 148: Scenario: a chart must export to PNG and PDF from a React button. How do you do it?

Add the `Exporting` module component from `@highcharts/react/modules/Exporting`, which gives a built-in menu for PNG, JPEG, SVG and PDF. A custom button can call `chart.exportChart()` through the ref, which is documented in the Highcharts API. The v13.1.1 typings do not declare that method on `Chart`, so the snippet adds a narrow type for it. PDF output is produced by the Highcharts export server, so plan for it, and check that the export copy runs your `callback` with `forExport` set to `true`.

```tsx
import { useRef } from "react";
import { Chart, type HighchartsReactRefObject } from "@highcharts/react";
import { Exporting } from "@highcharts/react/modules/Exporting";
import { LineSeries } from "@highcharts/react/series/Line";

type Exportable = { exportChart(options: { type: string }): void };

export function Downloadable() {
  const ref = useRef<HighchartsReactRefObject>(null);

  return (
    <>
      <button
        onClick={() =>
          (
            ref.current?.chart as unknown as Exportable | undefined
          )?.exportChart({ type: "image/png" })
        }
      >
        Download PNG
      </button>
      <Chart ref={ref}>
        <Exporting />
        <LineSeries data={[1, 2, 3]} />
      </Chart>
    </>
  );
}
```

## 149: Scenario: a team sees "Cannot read properties of undefined" when rendering a chart in Next.js. How do you triage?

Check the stack trace first. If it names `window` or `document`, the chart runs on the server, so add `'use client'` to the file and load the chart with `ssr: false`. If it names a module or series type, check that the module was imported before the chart mounted. If it appears only after a state change, check that the options object has the keys the component expects.

## 150: Scenario: you must justify choosing Highcharts over Recharts or Chart.js in React. What is your answer?

Highcharts has a wide set of chart types, including Stock, Gantt and Maps, plus strong accessibility support and long-term support from its vendor. The trade-offs are a commercial license for production use and a larger bundle than a small library, which you reduce by importing only the modules you need. Recharts and Chart.js are simpler and free to use, so they fit small projects, while Highcharts fits projects that need the advanced types or accessibility out of the box.
