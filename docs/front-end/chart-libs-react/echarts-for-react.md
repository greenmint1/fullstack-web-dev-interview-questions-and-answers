# echarts-for-react Interview Questions and Answers

_Last updated: December 29, 2026_

This file has 150 interview questions and answers about echarts-for-react: 50 easy, 50 moderate and 50 advanced. The answers target echarts-for-react 3.1.0, the React wrapper for Apache ECharts. They assume React 16 or newer (the peer range also lists React 15) and ECharts 5 or 6, and they point to ECharts only where the wrapper depends on it.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is echarts-for-react?](#1-what-is-echarts-for-react)
- [2: How does echarts-for-react relate to Apache ECharts?](#2-how-does-echarts-for-react-relate-to-apache-echarts)
- [3: Which packages do you install to use echarts-for-react?](#3-which-packages-do-you-install-to-use-echarts-for-react)
- [4: Which React and ECharts versions does echarts-for-react 3.1.0 support?](#4-which-react-and-echarts-versions-does-echarts-for-react-310-support)
- [5: What is the minimal way to render a chart with echarts-for-react?](#5-what-is-the-minimal-way-to-render-a-chart-with-echarts-for-react)
- [6: What does the option prop do?](#6-what-does-the-option-prop-do)
- [7: Why does the chart appear 300 pixels tall when I did not set a height?](#7-why-does-the-chart-appear-300-pixels-tall-when-i-did-not-set-a-height)
- [8: How do you set the chart height and width?](#8-how-do-you-set-the-chart-height-and-width)
- [9: Why does the chart take the full width of its parent?](#9-why-does-the-chart-take-the-full-width-of-its-parent)
- [10: What does the className prop do on the chart component?](#10-what-does-the-classname-prop-do-on-the-chart-component)
- [11: Can you pass ordinary HTML attributes such as id, aria-label or data-testid to the chart?](#11-can-you-pass-ordinary-html-attributes-such-as-id-aria-label-or-data-testid-to-the-chart)
- [12: Is echarts-for-react a function component or a class component?](#12-is-echarts-for-react-a-function-component-or-a-class-component)
- [13: What is the echarts prop?](#13-what-is-the-echarts-prop)
- [14: How do you apply a theme?](#14-how-do-you-apply-a-theme)
- [15: What does the notMerge prop do?](#15-what-does-the-notmerge-prop-do)
- [16: What does the lazyUpdate prop do?](#16-what-does-the-lazyupdate-prop-do)
- [17: What does replaceMerge do?](#17-what-does-replacemerge-do)
- [18: How do you show a loading spinner?](#18-how-do-you-show-a-loading-spinner)
- [19: How do you listen to chart events with onEvents?](#19-how-do-you-listen-to-chart-events-with-onevents)
- [20: What does onChartReady receive and when is it called?](#20-what-does-onchartready-receive-and-when-is-it-called)
- [21: What is the opts prop used for?](#21-what-is-the-opts-prop-used-for)
- [22: How do you switch from the canvas renderer to SVG?](#22-how-do-you-switch-from-the-canvas-renderer-to-svg)
- [23: What does autoResize do?](#23-what-does-autoresize-do)
- [24: What does shouldSetOption do?](#24-what-does-shouldsetoption-do)
- [25: Which license does echarts-for-react use, and which license does ECharts use?](#25-which-license-does-echarts-for-react-use-and-which-license-does-echarts-use)
- [26: How do you get the ECharts instance from the component?](#26-how-do-you-get-the-echarts-instance-from-the-component)
- [27: When should you call getEchartsInstance?](#27-when-should-you-call-getechartsinstance)
- [28: How do you use the ref with a function component in TypeScript?](#28-how-do-you-use-the-ref-with-a-function-component-in-typescript)
- [29: What is the difference between passing a new option and calling setOption on the instance?](#29-what-is-the-difference-between-passing-a-new-option-and-calling-setoption-on-the-instance)
- [30: How do you export the chart as a PNG data URL?](#30-how-do-you-export-the-chart-as-a-png-data-url)
- [31: How do you remove an event listener that you added with onEvents?](#31-how-do-you-remove-an-event-listener-that-you-added-with-onevents)
- [32: What arguments does an onEvents callback receive?](#32-what-arguments-does-an-onevents-callback-receive)
- [33: Does the wrapper dispose the chart when it unmounts?](#33-does-the-wrapper-dispose-the-chart-when-it-unmounts)
- [34: What happens when the option prop changes?](#34-what-happens-when-the-option-prop-changes)
- [35: Does the chart re-render if I pass a new object with the same contents?](#35-does-the-chart-re-render-if-i-pass-a-new-object-with-the-same-contents)
- [36: What happens when the theme changes?](#36-what-happens-when-the-theme-changes)
- [37: What happens when the opts prop changes?](#37-what-happens-when-the-opts-prop-changes)
- [38: How much of ECharts does the default import include?](#38-how-much-of-echarts-does-the-default-import-include)
- [39: How do you type the option object in TypeScript?](#39-how-do-you-type-the-option-object-in-typescript)
- [40: What does the EChartsInstance type represent?](#40-what-does-the-echartsinstance-type-represent)
- [41: How do you style the wrapper's container?](#41-how-do-you-style-the-wrappers-container)
- [42: Where does ECharts draw inside the wrapper?](#42-where-does-echarts-draw-inside-the-wrapper)
- [43: How do you make a chart fill the height of a flex or grid container?](#43-how-do-you-make-a-chart-fill-the-height-of-a-flex-or-grid-container)
- [44: How do you add a title and a tooltip?](#44-how-do-you-add-a-title-and-a-tooltip)
- [45: How do you show a chart with data from an API?](#45-how-do-you-show-a-chart-with-data-from-an-api)
- [46: Does a window resize update the chart?](#46-does-a-window-resize-update-the-chart)
- [47: What is the difference between the React component and the ECharts instance?](#47-what-is-the-difference-between-the-react-component-and-the-echarts-instance)
- [48: How do you set the background colour of a chart?](#48-how-do-you-set-the-background-colour-of-a-chart)
- [49: Why would you give the chart a key prop?](#49-why-would-you-give-the-chart-a-key-prop)
- [50: What version of echarts-for-react does this file target?](#50-what-version-of-echarts-for-react-does-this-file-target)

### Moderate Questions (51-100)

- [51: How do you import only the ECharts modules you need?](#51-how-do-you-import-only-the-echarts-modules-you-need)
- [52: What do you pass as the echarts prop when you use the core build?](#52-what-do-you-pass-as-the-echarts-prop-when-you-use-the-core-build)
- [53: What happens if you use the core build and forget the echarts prop?](#53-what-happens-if-you-use-the-core-build-and-forget-the-echarts-prop)
- [54: Why must you register a renderer?](#54-why-must-you-register-a-renderer)
- [55: What happens when a series type you use is not registered?](#55-what-happens-when-a-series-type-you-use-is-not-registered)
- [56: How does the import path for the core build differ from the default import?](#56-how-does-the-import-path-for-the-core-build-differ-from-the-default-import)
- [57: How do you use the wrapper with ECharts 4 or 3?](#57-how-do-you-use-the-wrapper-with-echarts-4-or-3)
- [58: How do you check whether your ECharts bundle is small enough?](#58-how-do-you-check-whether-your-echarts-bundle-is-small-enough)
- [59: How do you use a custom theme?](#59-how-do-you-use-a-custom-theme)
- [60: How do you switch between light and dark themes at runtime?](#60-how-do-you-switch-between-light-and-dark-themes-at-runtime)
- [61: What does the theme prop accept?](#61-what-does-the-theme-prop-accept)
- [62: How do you make a chart resize when its container changes width without a window resize?](#62-how-do-you-make-a-chart-resize-when-its-container-changes-width-without-a-window-resize)
- [63: How do you turn off autoResize and resize the chart yourself?](#63-how-do-you-turn-off-autoresize-and-resize-the-chart-yourself)
- [64: How do you produce an SVG chart for printing?](#64-how-do-you-produce-an-svg-chart-for-printing)
- [65: How do you export the chart as a PNG or SVG file?](#65-how-do-you-export-the-chart-as-a-png-or-svg-file)
- [66: How do you add a loading state while data is fetched?](#66-how-do-you-add-a-loading-state-while-data-is-fetched)
- [67: How do you update React state when a user clicks a bar?](#67-how-do-you-update-react-state-when-a-user-clicks-a-bar)
- [68: How do you handle the brush selection event?](#68-how-do-you-handle-the-brush-selection-event)
- [69: Why does an inline onEvents object cause events to rebind on every render?](#69-why-does-an-inline-onevents-object-cause-events-to-rebind-on-every-render)
- [70: How do you keep the option from changing on every render?](#70-how-do-you-keep-the-option-from-changing-on-every-render)
- [71: How do you skip updates with shouldSetOption?](#71-how-do-you-skip-updates-with-shouldsetoption)
- [72: When should notMerge be true?](#72-when-should-notmerge-be-true)
- [73: How do you replace only the series and keep the axes?](#73-how-do-you-replace-only-the-series-and-keep-the-axes)
- [74: How do you batch several option updates with lazyUpdate?](#74-how-do-you-batch-several-option-updates-with-lazyupdate)
- [75: How do you keep a legend toggle in sync with React state?](#75-how-do-you-keep-a-legend-toggle-in-sync-with-react-state)
- [76: How do you use echarts-for-react in the Next.js App Router?](#76-how-do-you-use-echarts-for-react-in-the-nextjs-app-router)
- [77: Why does the chart fail when the page is rendered on the server?](#77-why-does-the-chart-fail-when-the-page-is-rendered-on-the-server)
- [78: Do you need transpilePackages for ECharts in Next.js?](#78-do-you-need-transpilepackages-for-echarts-in-nextjs)
- [79: How do you load the chart only on the client with dynamic import?](#79-how-do-you-load-the-chart-only-on-the-client-with-dynamic-import)
- [80: How do you avoid hydration mismatches with the chart?](#80-how-do-you-avoid-hydration-mismatches-with-the-chart)
- [81: How does StrictMode affect the wrapper?](#81-how-does-strictmode-affect-the-wrapper)
- [82: How do you force a clean remount of the chart?](#82-how-do-you-force-a-clean-remount-of-the-chart)
- [83: How do you protect the page from a chart that throws?](#83-how-do-you-protect-the-page-from-a-chart-that-throws)
- [84: How do you test a component that renders echarts-for-react with Jest?](#84-how-do-you-test-a-component-that-renders-echarts-for-react-with-jest)
- [85: Why does rendering the real chart in jsdom fail?](#85-why-does-rendering-the-real-chart-in-jsdom-fail)
- [86: How do you assert that an onEvents callback is wired up in a test?](#86-how-do-you-assert-that-an-onevents-callback-is-wired-up-in-a-test)
- [87: How do you make a chart accessible?](#87-how-do-you-make-a-chart-accessible)
- [88: What should you provide for screen reader users of a chart?](#88-what-should-you-provide-for-screen-reader-users-of-a-chart)
- [89: How do you apply a CSS module or Tailwind class to the chart?](#89-how-do-you-apply-a-css-module-or-tailwind-class-to-the-chart)
- [90: How do you make the chart height responsive to the screen size?](#90-how-do-you-make-the-chart-height-responsive-to-the-screen-size)
- [91: How do you read the chart's current pixel size?](#91-how-do-you-read-the-charts-current-pixel-size)
- [92: How do you link several charts so that a tooltip moves across them?](#92-how-do-you-link-several-charts-so-that-a-tooltip-moves-across-them)
- [93: How do you connect charts that are created by the wrapper?](#93-how-do-you-connect-charts-that-are-created-by-the-wrapper)
- [94: How do you show a chart in a hidden tab or dialog?](#94-how-do-you-show-a-chart-in-a-hidden-tab-or-dialog)
- [95: How do you handle an empty dataset?](#95-how-do-you-handle-an-empty-dataset)
- [96: How do you reduce flicker when data updates often?](#96-how-do-you-reduce-flicker-when-data-updates-often)
- [97: How do you pass the ECharts instance type into your own helper?](#97-how-do-you-pass-the-echarts-instance-type-into-your-own-helper)
- [98: How do you choose between the wrapper and a plain ECharts setup in an effect?](#98-how-do-you-choose-between-the-wrapper-and-a-plain-echarts-setup-in-an-effect)
- [99: How do you track which chart ID a click came from when there are many charts?](#99-how-do-you-track-which-chart-id-a-click-came-from-when-there-are-many-charts)
- [100: What are the trade-offs of using the wrapper in a large app?](#100-what-are-the-trade-offs-of-using-the-wrapper-in-a-large-app)

### Advanced Questions (101-150)

- [101: How does the wrapper initialise the chart when it mounts?](#101-how-does-the-wrapper-initialise-the-chart-when-it-mounts)
- [102: Why does initEchartsInstance create a temporary chart first?](#102-why-does-initechartsinstance-create-a-temporary-chart-first)
- [103: What does the finished event do in this flow?](#103-what-does-the-finished-event-do-in-this-flow)
- [104: Why does the wrapper dispose and recreate the chart when the theme or opts change?](#104-why-does-the-wrapper-dispose-and-recreate-the-chart-when-the-theme-or-opts-change)
- [105: In what order does componentDidUpdate apply changes?](#105-in-what-order-does-componentdidupdate-apply-changes)
- [106: What does the deep equality check cost on a large option?](#106-what-does-the-deep-equality-check-cost-on-a-large-option)
- [107: How does the wrapper detect container resizes?](#107-how-does-the-wrapper-detect-container-resizes)
- [108: What does the isInitialResize flag protect against?](#108-what-does-the-isinitialresize-flag-protect-against)
- [109: What does being a PureComponent imply for re-renders?](#109-what-does-being-a-purecomponent-imply-for-re-renders)
- [110: What happens if the component unmounts before the initialisation promise resolves?](#110-what-happens-if-the-component-unmounts-before-the-initialisation-promise-resolves)
- [111: How does React StrictMode interact with the asynchronous mount?](#111-how-does-react-strictmode-interact-with-the-asynchronous-mount)
- [112: In what order does dispose clean up?](#112-in-what-order-does-dispose-clean-up)
- [113: How would you write your own chart hook instead of using the wrapper?](#113-how-would-you-write-your-own-chart-hook-instead-of-using-the-wrapper)
- [114: How do you handle resizing in that custom hook?](#114-how-do-you-handle-resizing-in-that-custom-hook)
- [115: How do you keep event handlers current without rebinding them every render?](#115-how-do-you-keep-event-handlers-current-without-rebinding-them-every-render)
- [116: Which ECharts options help with large datasets?](#116-which-echarts-options-help-with-large-datasets)
- [117: How do you update a chart that streams a lot of points?](#117-how-do-you-update-a-chart-that-streams-a-lot-of-points)
- [118: What does the useDirtyRect option do?](#118-what-does-the-usedirtyrect-option-do)
- [119: How does devicePixelRatio affect the chart?](#119-how-does-devicepixelratio-affect-the-chart)
- [120: What does useCoarsePointer do?](#120-what-does-usecoarsepointer-do)
- [121: How do you render the chart on the server to an SVG string?](#121-how-do-you-render-the-chart-on-the-server-to-an-svg-string)
- [122: How do you avoid memory leaks when many charts mount and unmount?](#122-how-do-you-avoid-memory-leaks-when-many-charts-mount-and-unmount)
- [123: How does a React transition interact with a chart option update?](#123-how-does-a-react-transition-interact-with-a-chart-option-update)
- [124: How can a tooltip formatter create an XSS vulnerability?](#124-how-can-a-tooltip-formatter-create-an-xss-vulnerability)
- [125: What data should you avoid sending from onEvents callbacks to a server?](#125-what-data-should-you-avoid-sending-from-onevents-callbacks-to-a-server)
- [126: Can you pass a formatter function from a React Server Component to the chart?](#126-can-you-pass-a-formatter-function-from-a-react-server-component-to-the-chart)
- [127: How do you keep chart data consistent with a state store without stale closures?](#127-how-do-you-keep-chart-data-consistent-with-a-state-store-without-stale-closures)
- [128: How would you design a reusable chart component around the wrapper?](#128-how-would-you-design-a-reusable-chart-component-around-the-wrapper)
- [129: How do you theme a chart with CSS variables?](#129-how-do-you-theme-a-chart-with-css-variables)
- [130: What changed between echarts-for-react 2.x and 3.x?](#130-what-changed-between-echarts-for-react-2x-and-3x)
- [131: How do you upgrade ECharts to version 6 with the wrapper?](#131-how-do-you-upgrade-echarts-to-version-6-with-the-wrapper)
- [132: What goes wrong when two copies of ECharts are installed?](#132-what-goes-wrong-when-two-copies-of-echarts-are-installed)
- [133: How do you debug a chart that renders blank?](#133-how-do-you-debug-a-chart-that-renders-blank)
- [134: How do you handle a chart in a container that starts with zero size?](#134-how-do-you-handle-a-chart-in-a-container-that-starts-with-zero-size)
- [135: How do you export the chart for printing or a PDF?](#135-how-do-you-export-the-chart-for-printing-or-a-pdf)
- [136: How do you keep the user's zoom when the option updates?](#136-how-do-you-keep-the-users-zoom-when-the-option-updates)
- [137: How do you add overlays such as a watermark or a label on top of the chart?](#137-how-do-you-add-overlays-such-as-a-watermark-or-a-label-on-top-of-the-chart)
- [138: How do you draw a custom series through the wrapper?](#138-how-do-you-draw-a-custom-series-through-the-wrapper)
- [139: How do you measure the cost of an option update?](#139-how-do-you-measure-the-cost-of-an-option-update)
- [140: When would you choose a different React chart library?](#140-when-would-you-choose-a-different-react-chart-library)
- [141: When would you write your own wrapper instead of using echarts-for-react?](#141-when-would-you-write-your-own-wrapper-instead-of-using-echarts-for-react)
- [142: How do you test chart options without rendering the chart?](#142-how-do-you-test-chart-options-without-rendering-the-chart)
- [143: What are the pitfalls of snapshot testing a chart?](#143-what-are-the-pitfalls-of-snapshot-testing-a-chart)
- [144: How do you add 3D or GL series such as scatter3D?](#144-how-do-you-add-3d-or-gl-series-such-as-scatter3d)
- [145: How do you make charts visible to search engines?](#145-how-do-you-make-charts-visible-to-search-engines)
- [146: What should a security review check in the wrapper's dependencies?](#146-what-should-a-security-review-check-in-the-wrappers-dependencies)
- [147: What are the licence obligations when you ship a chart with echarts-for-react?](#147-what-are-the-licence-obligations-when-you-ship-a-chart-with-echarts-for-react)
- [148: How do you check whether echarts-for-react is still maintained?](#148-how-do-you-check-whether-echarts-for-react-is-still-maintained)
- [149: What are the trade-offs of using echarts-for-react compared with a custom hook?](#149-what-are-the-trade-offs-of-using-echarts-for-react-compared-with-a-custom-hook)
- [150: How would you explain the lifecycle of the component in an interview?](#150-how-would-you-explain-the-lifecycle-of-the-component-in-an-interview)

---

# Easy Questions (1-50)

## 1: What is echarts-for-react?

echarts-for-react is a React component that wraps an Apache ECharts chart instance. You pass a chart configuration as the `option` prop, and the component creates the ECharts instance on mount, applies the option, resizes the chart with its container, and disposes the instance on unmount. The package is MIT licensed. ECharts itself is a separate peer dependency.

## 2: How does echarts-for-react relate to Apache ECharts?

ECharts does the drawing: it parses the option, lays out axes and series, and renders to canvas or SVG. echarts-for-react only manages the lifecycle in React. Anything the component does not expose, such as zoom actions or `dispatchAction`, is available through the ECharts instance returned by `getEchartsInstance()`.

## 3: Which packages do you install to use echarts-for-react?

You install the wrapper and ECharts together, because `echarts` is a peer dependency that the app must provide.

```bash
npm install echarts-for-react echarts
```

The wrapper depends on `size-sensor`, `fast-deep-equal` and `tslib`, which npm installs automatically.

## 4: Which React and ECharts versions does echarts-for-react 3.1.0 support?

The peer range for React is `^15.0.0 || >=16.0.0`, so React 16 and later are in range, and React 19 works with the current code. The ECharts peer range is `^3.0.0 || ^4.0.0 || ^5.0.0 || ^6.0.0`. Older ECharts versions are still accepted by the peer range, but the modern import paths in this file assume ECharts 5 or 6.

## 5: What is the minimal way to render a chart with echarts-for-react?

Import the default export and pass an `option` object. The option uses the same shape as the ECharts option documentation.

```tsx
import ReactECharts from "echarts-for-react";

const option = {
  xAxis: { type: "category", data: ["Mon", "Tue", "Wed"] },
  yAxis: { type: "value" },
  series: [{ type: "bar", data: [120, 200, 150] }],
};

export function SalesChart() {
  return <ReactECharts option={option} />;
}
```

## 6: What does the option prop do?

`option` is the ECharts configuration object: series, axes, legend, tooltip and so on. It is required, and the component passes it to `setOption` on the ECharts instance. The wrapper compares the new option with the previous one using deep equality, so a change in the option's contents triggers an update, but a new object with identical contents does not.

## 7: Why does the chart appear 300 pixels tall when I did not set a height?

The component merges a default style of `{ height: 300 }` with the `style` prop you pass. If you pass a `style` with a height, your value wins. Without any height, the chart is 300 pixels tall.

## 8: How do you set the chart height and width?

Pass a `style` prop. The width defaults to the parent's width because the wrapper renders a block-level `div`. Set the height in the style object or with a class from your stylesheet, and the chart resizes to fit.

```tsx
<ReactECharts option={option} style={{ height: 420, width: "100%" }} />
```

## 9: Why does the chart take the full width of its parent?

The wrapper renders a `div` with no fixed width, so it behaves like any block element and fills its container. To make a narrower chart, set the width on the `style` prop or wrap it in a container with a set width.

## 10: What does the className prop do on the chart component?

The wrapper always adds the class `echarts-for-react` to its `div`, and then appends the class names you pass. You can use the extra class to target the chart with CSS, for example `.dashboard .echarts-for-react { border-radius: 8px; }`.

## 11: Can you pass ordinary HTML attributes such as id, aria-label or data-testid to the chart?

Yes. The props type extends `React.HTMLAttributes<HTMLDivElement>`, and any extra props that are not wrapper props are spread onto the `div`. That makes `id`, `role`, `aria-label` and `data-testid` available, and DOM event props such as `onClick` also land on the `div`.

```tsx
<ReactECharts
  option={option}
  aria-label="Monthly sales"
  data-testid="sales-chart"
/>
```

## 12: Is echarts-for-react a function component or a class component?

It is a class component that extends `PureComponent`. The class uses lifecycle methods (`componentDidMount`, `componentDidUpdate`, `componentWillUnmount`) to create, update and dispose the chart. You use it like any component, and you can get its methods through a `ref`.

## 13: What is the echarts prop?

The `echarts` prop lets you pass the ECharts module object to the component. The default export already passes the full `echarts` package, so you only need the prop with the core build (`echarts-for-react/lib/core`), where it is required. Without it, the component has no ECharts to create the chart with.

## 14: How do you apply a theme?

Pass the registered theme name or a theme object to the `theme` prop. A string must match a theme that ECharts already knows, such as a theme you registered with `echarts.registerTheme`.

```tsx
<ReactECharts option={option} theme="dark" />
```

## 15: What does the notMerge prop do?

`notMerge` is passed to ECharts' `setOption`. When it is `true`, ECharts replaces the whole previous option instead of merging the new one into it. The default is `false`. Use `true` when the new option removes series or axes that should disappear.

## 16: What does the lazyUpdate prop do?

`lazyUpdate` is passed to `setOption`. When it is `true`, ECharts defers the repaint, which helps when option updates arrive in quick succession. The default is `false`, so the chart updates right away.

## 17: What does replaceMerge do?

`replaceMerge` is also passed to `setOption`. It names components (for example `'series'`) that ECharts should replace entirely instead of merging. It accepts a string or an array of strings, and it defaults to `null`.

## 18: How do you show a loading spinner?

Set `showLoading` to `true`, and optionally pass a `loadingOption` object for the spinner's text, colour and mask. The wrapper calls `showLoading` or `hideLoading` on the instance after every option update, so the spinner follows the prop.

```tsx
<ReactECharts
  option={option}
  showLoading={isLoading}
  loadingOption={{ text: "Loading" }}
/>
```

## 19: How do you listen to chart events with onEvents?

Pass an object whose keys are ECharts event names and whose values are callbacks. The wrapper binds each callback to the instance with `on`.

```tsx
<ReactECharts
  option={option}
  onEvents={{
    click: (params: { name: string }) => console.log("clicked", params.name),
  }}
/>
```

## 20: What does onChartReady receive and when is it called?

`onChartReady` receives the ECharts instance. It runs after the first option has been applied and the events are bound. It also runs again after a `theme` or `opts` change, because the wrapper recreates the instance in those cases.

## 21: What is the opts prop used for?

`opts` is passed to ECharts' `init` function. It holds options such as `renderer`, `devicePixelRatio`, `width`, `height`, `locale` and `useDirtyRect`. Changing `opts` recreates the chart, so keep the object stable.

## 22: How do you switch from the canvas renderer to SVG?

Pass `renderer: 'svg'` inside `opts`. SVG output is useful for printing and for exporting the markup, but canvas is usually faster for large datasets.

```tsx
<ReactECharts option={option} opts={{ renderer: "svg" }} />
```

## 23: What does autoResize do?

`autoResize` defaults to `true`. When it is on, the wrapper binds a size sensor to the container and calls the instance's `resize` when the container's size changes. Set it to `false` if you want to call `resize` yourself.

## 24: What does shouldSetOption do?

It is a function that receives the previous props and the current props and returns a boolean. If it returns `false`, the wrapper skips the update for that render, which is useful for ignoring prop changes that should not reach the chart.

## 25: Which license does echarts-for-react use, and which license does ECharts use?

echarts-for-react is released under the MIT license, as shown in its LICENSE file. ECharts is released under the Apache-2.0 license. Both allow commercial use, but you should keep the copyright and license notices when you ship them.

## 26: How do you get the ECharts instance from the component?

Attach a `ref` to the component and call `getEchartsInstance()` on it. The method returns the ECharts instance that the wrapper created for its `div`.

```tsx
import { useRef } from "react";
import ReactECharts from "echarts-for-react";

export function Chart({ option }: { option: object }) {
  const ref = useRef<ReactECharts>(null);
  return <ReactECharts ref={ref} option={option} />;
}
```

## 27: When should you call getEchartsInstance?

Call it in an effect, an event handler or a callback such as `onChartReady`, not during render. The instance lives in the DOM element that the wrapper creates on mount, not in React state, so it is not available to render code. Calling it in an effect or a callback avoids reading a chart that does not exist yet.

## 28: How do you use the ref with a function component in TypeScript?

Type the ref with `InstanceType` of the component, then call `getEchartsInstance()` inside an effect after checking that the ref is set.

```tsx
import { useEffect, useRef } from "react";
import ReactECharts from "echarts-for-react";

export function ResizeOnMount({ option }: { option: object }) {
  const ref = useRef<InstanceType<typeof ReactECharts>>(null);

  useEffect(() => {
    ref.current?.getEchartsInstance().resize();
  }, []);

  return <ReactECharts ref={ref} option={option} />;
}
```

## 29: What is the difference between passing a new option and calling setOption on the instance?

Passing a new `option` prop makes the wrapper call `setOption` for you when the option differs by deep equality. Calling `setOption` on the instance bypasses React state, which is useful for high-frequency updates such as streaming data. Mixing both is possible. The wrapper only calls `setOption` when the `option` prop changes, and then the `notMerge` setting decides whether changes you made directly on the instance survive.

## 30: How do you export the chart as a PNG data URL?

Call `getDataURL` on the instance from `getEchartsInstance()`. The method returns a data URL that you can download or upload.

```tsx
const url = ref.current?.getEchartsInstance().getDataURL({
  type: "png",
  pixelRatio: 2,
  backgroundColor: "#fff",
});
```

## 31: How do you remove an event listener that you added with onEvents?

The wrapper removes the listeners for you when `onEvents` changes or the component unmounts. If you bind events yourself on the instance with `instance.on`, call `instance.off` with the same handler to remove them.

## 32: What arguments does an onEvents callback receive?

The callback receives two arguments: the ECharts event parameters object, and the ECharts instance. The parameters include fields such as `componentType`, `seriesIndex`, `dataIndex`, `name` and `data`, depending on the event.

## 33: Does the wrapper dispose the chart when it unmounts?

Yes. `componentWillUnmount` clears the size sensor and calls `echarts.dispose` on the container, which frees the instance and its event listeners.

## 34: What happens when the option prop changes?

The wrapper compares the new option with the previous one. If it differs, it calls `setOption` on the existing instance with the current `notMerge`, `replaceMerge`, `lazyUpdate`, `showLoading` and `loadingOption` values. The chart is not recreated.

## 35: Does the chart re-render if I pass a new object with the same contents?

No. The wrapper uses `fast-deep-equal` to compare the old and new option, so an identical new object does not reach `setOption`. The comparison still walks the whole object on each render, which is why very large options can get costly.

## 36: What happens when the theme changes?

The wrapper disposes the current instance and creates a new one with the new theme. The chart is redrawn from scratch and any in-progress animation or zoom state is lost. Expect `onChartReady` to fire again.

## 37: What happens when the opts prop changes?

It behaves like a theme change: the instance is disposed and recreated with the new options. Because the comparison is deep, passing a new object with the same contents does not recreate the chart.

## 38: How much of ECharts does the default import include?

The default export imports the full `echarts` package, so every chart type and component is included in your bundle. For smaller bundles, use the core build with `echarts-for-react/lib/core` and register only what you use. That is covered in a later question.

## 39: How do you type the option object in TypeScript?

The package exports an `EChartsOption` type, which is currently `any`, so the compiler does not check the option's shape. For stronger typing, use the `EChartsOption` type from `echarts` (`import type { EChartsCoreOption } from 'echarts/core'`) or build your option with a helper function that returns a typed object.

## 40: What does the EChartsInstance type represent?

It is the type of the ECharts instance the wrapper creates, which is `EChartsType` from the `echarts` package. Use it when a callback such as `onChartReady` receives the instance and you want to type its parameter.

```tsx
import type { EChartsInstance } from "echarts-for-react";

const handleReady = (chart: EChartsInstance) => chart.resize();
```

## 41: How do you style the wrapper's container?

Use the `className` or `style` props, or target the `echarts-for-react` class in your stylesheet. The class name is always applied, so a global rule works across every chart on the page.

## 42: Where does ECharts draw inside the wrapper?

The wrapper renders one `div` and passes its element to ECharts. ECharts then inserts a canvas or SVG element inside that `div`. The `div` is the layout box, and the drawing surface is created by ECharts.

## 43: How do you make a chart fill the height of a flex or grid container?

Make the container a fixed or stretched height, then set the chart's height to 100 percent. The wrapper uses the `style` prop, so you pass `style={{ height: '100%' }}` and set the parent's height with flex or grid.

```tsx
<div style={{ display: "flex", flexDirection: "column", height: 480 }}>
  <ReactECharts option={option} style={{ flex: 1 }} />
</div>
```

## 44: How do you add a title and a tooltip?

Add the `title` and `tooltip` keys to the option. These are plain ECharts options, so the wrapper passes them through without changes.

```tsx
const option = {
  title: { text: "Monthly revenue", left: "center" },
  tooltip: { trigger: "axis" },
  xAxis: { type: "category", data: ["Jan", "Feb"] },
  yAxis: { type: "value" },
  series: [{ type: "line", data: [10, 14] }],
};
```

## 45: How do you show a chart with data from an API?

Keep the loading state in React and pass it to `showLoading` while the request is pending. Build the option from the fetched data, falling back to an empty series list until the data arrives. The spinner covers the empty first render, so the user sees loading state instead of a blank chart.

```tsx
const { data, isLoading } = useSalesQuery();
const option = useMemo(() => buildOption(data ?? []), [data]);

return <ReactECharts option={option} showLoading={isLoading} />;
```

## 46: Does a window resize update the chart?

Yes, through the size sensor that the wrapper binds to its container, as long as `autoResize` is not `false`. The wrapper calls `resize` on the instance with `width: 'auto'` and `height: 'auto'`, so ECharts measures the container again.

## 47: What is the difference between the React component and the ECharts instance?

The React component is what you render and configure with props. The ECharts instance is the object ECharts creates for the drawing surface, with methods such as `setOption`, `resize`, `dispatchAction` and `getDataURL`. The component owns the instance and exposes it through `getEchartsInstance()`.

## 48: How do you set the background colour of a chart?

Set `backgroundColor` in the option, or use the theme. Changing the background in the option is the simplest way, since it does not require registering a theme.

```tsx
const option = { backgroundColor: "#0f172a", series: [] };
```

## 49: Why would you give the chart a key prop?

A `key` tells React to unmount and remount the component when the key changes. Use it when you want a clean chart instance, for example when the chart's data source changes completely and you want to discard animation state.

## 50: What version of echarts-for-react does this file target?

This file targets echarts-for-react 3.1.0, the latest version on npm when the file was written. The props, lifecycle behaviour and the core build path described here come from that version's source and type declarations.

# Moderate Questions (51-100)

## 51: How do you import only the ECharts modules you need?

Use the core build. Import the wrapper from `echarts-for-react/lib/core`, import the ECharts core and the chart types, components and renderer from `echarts/core`, `echarts/charts`, `echarts/components` and `echarts/renderers`, and register them with `echarts.use`. Only the registered parts end up in the bundle.

```tsx
import ReactEChartsCore from "echarts-for-react/lib/core";
import * as echarts from "echarts/core";
import { BarChart } from "echarts/charts";
import { GridComponent, TooltipComponent } from "echarts/components";
import { CanvasRenderer } from "echarts/renderers";

echarts.use([BarChart, GridComponent, TooltipComponent, CanvasRenderer]);

export function MiniBars({ option }: { option: object }) {
  return <ReactEChartsCore echarts={echarts} option={option} />;
}
```

## 52: What do you pass as the echarts prop when you use the core build?

You pass the `echarts/core` module namespace, after you have registered the parts with `echarts.use`. The wrapper calls `init`, `getInstanceByDom` and `dispose` on that object, so it must be the same module instance that the `use` call registered against.

## 53: What happens if you use the core build and forget the echarts prop?

The core component stores `props.echarts` in its constructor and then calls `init` on it, so mounting throws a TypeError because `init` is read from undefined. The fix is to pass the object. The default export does not have this problem, because it sets the full `echarts` package itself.

## 54: Why must you register a renderer?

ECharts needs a renderer to draw the chart. `CanvasRenderer` and `SVGRenderer` come from `echarts/renderers`. If you pick `renderer: 'svg'` in `opts` but only register `CanvasRenderer`, the chart does not render as SVG, so register the renderer you actually use.

## 55: What happens when a series type you use is not registered?

ECharts logs an error about a missing component and does not draw that series. The chart may render partially. Register each series type (`BarChart`, `LineChart`, `PieChart`) and each component you reference in the option (`GridComponent`, `LegendComponent`, `TooltipComponent`).

## 56: How does the import path for the core build differ from the default import?

The default import is `echarts-for-react`, which bundles the full `echarts` package. The core import is `echarts-for-react/lib/core`, which exports the component class without setting an ECharts module. Both are typed. The core import keeps the `echarts` dependency tree-shakeable because the app controls what is registered.

## 57: How do you use the wrapper with ECharts 4 or 3?

Use the older API paths, such as `echarts/lib/echarts` and `echarts/lib/chart/bar`, and pass the imported module as the `echarts` prop to the core build. The peer range still lists ECharts 3 and 4, but those versions have their own API and are not the target for new code.

## 58: How do you check whether your ECharts bundle is small enough?

Build the app and inspect the output with a bundle analyser such as `rollup-plugin-visualizer` or `source-map-explorer`. Compare the chart chunk with and without the core build. The biggest savings usually come from avoiding the full `echarts` import and registering only the chart types you use.

## 59: How do you use a custom theme?

Register it once with `echarts.registerTheme`, then pass its name to the `theme` prop. Register the theme before any chart mounts that uses it, because the wrapper looks up the name when it creates the instance.

```tsx
import * as echarts from "echarts";
import ReactECharts from "echarts-for-react";
const brandTheme = {
  color: ["#0f766e", "#f59e0b", "#6366f1"],
  backgroundColor: "transparent",
};

echarts.registerTheme("brand", brandTheme);

export const BrandChart = ({ option }: { option: object }) => (
  <ReactECharts option={option} theme="brand" />
);
```

## 60: How do you switch between light and dark themes at runtime?

Keep the theme name in React state, and pass it to `theme`. When the value changes, the wrapper disposes the instance and creates a new one with the new theme. Expect a brief redraw, and use `key` or a memoised option if you want to avoid unnecessary recreation.

```tsx
const theme = isDark ? "dark" : "light";
return <ReactECharts option={option} theme={theme} />;
```

## 61: What does the theme prop accept?

It accepts a string that names a registered theme, or a theme object you pass directly. A theme object is compared with deep equality, so a new object with identical content does not recreate the chart. A string that names an unknown theme makes ECharts fall back to its default look.

## 62: How do you make a chart resize when its container changes width without a window resize?

The wrapper's size sensor handles container changes as long as `autoResize` is on. If the chart sits in a panel that animates its width, the sensor still fires, because it watches the container's size rather than the window. When that does not fire, call `resize()` on the instance after the layout change finishes.

## 63: How do you turn off autoResize and resize the chart yourself?

Set `autoResize={false}` and call `resize()` on the instance when your layout changes. This is useful when many charts share one resize handler, or when you want to debounce resizing.

```tsx
const ref = useRef<ReactECharts>(null);

useEffect(() => {
  const onResize = debounce(
    () => ref.current?.getEchartsInstance().resize(),
    150,
  );
  window.addEventListener("resize", onResize);
  return () => window.removeEventListener("resize", onResize);
}, []);

return <ReactECharts ref={ref} option={option} autoResize={false} />;
```

## 64: How do you produce an SVG chart for printing?

Pass `renderer: 'svg'` in `opts`. SVG scales cleanly when printed or saved as a vector file. Check that the series you use supports SVG, since a few features are canvas-only.

## 65: How do you export the chart as a PNG or SVG file?

Call `getDataURL` on the instance for a PNG or JPEG data URL, and set `pixelRatio` to 2 or higher for sharp output on high-density screens. The wrapper does not expose a method for SVG markup. For an SVG string, use `renderToSVGString` on an instance created with `ssr: true` in ECharts directly, outside the wrapper.

## 66: How do you add a loading state while data is fetched?

Pass the pending flag to `showLoading`, and build the option from a fallback so the chart still mounts. Clear the loading state when the data arrives. The spinner is drawn by ECharts, so it inherits the chart's theme.

## 67: How do you update React state when a user clicks a bar?

Pass an `onEvents` entry for `click` and read the `name` or `dataIndex` from the parameters. Set React state from that callback, which causes the option to change and the chart to update.

```tsx
const [selected, setSelected] = useState<string | null>(null);

<ReactECharts
  option={buildOption(selected)}
  onEvents={{ click: (p: { name: string }) => setSelected(p.name) }}
/>;
```

## 68: How do you handle the brush selection event?

Bind `brushselected` in `onEvents`, and read `batch` from the event parameters. Each entry holds the selected series and data indexes. Use this to filter a table or another chart. Enable the brush with a `brush` entry in the option.

## 69: Why does an inline onEvents object cause events to rebind on every render?

The wrapper compares `onEvents` with deep equality, and `fast-deep-equal` compares functions by reference. Each render creates new arrow functions, so the comparison fails. The wrapper then unbinds and rebinds every handler, which is wasteful but not wrong. Memoise the handlers with `useCallback`, and memoise the `onEvents` object with `useMemo`.

```tsx
const handleClick = useCallback(
  (p: { name: string }) => setSelected(p.name),
  [],
);
const onEvents = useMemo(() => ({ click: handleClick }), [handleClick]);

return <ReactECharts option={option} onEvents={onEvents} />;
```

## 70: How do you keep the option from changing on every render?

Memoise the option with `useMemo` and list the values it depends on. When the reference is unchanged, `fast-deep-equal` returns early on the identity check, so the wrapper skips the deep walk. The option is also not rebuilt on renders caused by unrelated state.

```tsx
const option = useMemo(() => buildOption(rows, unit), [rows, unit]);
```

## 71: How do you skip updates with shouldSetOption?

Pass a function that receives the previous and current props, and return `false` when the chart should skip the update. A common case is pausing updates while the user drags a brush, so that the chart does not jump under the pointer. The function is called on each update, so keep it cheap.

```tsx
import { useRef } from "react";
import ReactECharts from "echarts-for-react";

export function BrushChart({ option }: { option: object }) {
  const dragging = useRef(false);

  return (
    <ReactECharts
      option={option}
      shouldSetOption={() => !dragging.current}
      onEvents={{
        brushStart: () => {
          dragging.current = true;
        },
        brushEnd: () => {
          dragging.current = false;
        },
      }}
    />
  );
}
```

## 72: When should notMerge be true?

Use it when the new option removes series, axes or legends that the previous option had, because a merge keeps the old entries. Use it for a chart whose series type changes, such as a switch from a bar chart to a line chart. It discards the previous option, so animations restart.

## 73: How do you replace only the series and keep the axes?

Pass `replaceMerge: 'series'` so ECharts replaces the series list and merges everything else. This keeps the zoom and axis settings while changing the data. The value can be a string or an array of component names.

```tsx
<ReactECharts option={option} replaceMerge={["series"]} />
```

## 74: How do you batch several option updates with lazyUpdate?

Set `lazyUpdate` to `true` when several option changes arrive in the same tick, such as when a dashboard updates many state values at once. ECharts defers the repaint so the chart is drawn once. Test the result, because a deferred repaint can feel slower to a user watching one chart.

## 75: How do you keep a legend toggle in sync with React state?

Listen to `legendselectchanged` in `onEvents`, read `selected` from the parameters, and store it in React state. Pass the same map back in the option's `legend.selected` so the legend and your state match after a re-render.

```tsx
const [selected, setSelected] = useState<Record<string, boolean>>({});

<ReactECharts
  option={{ ...option, legend: { ...option.legend, selected } }}
  onEvents={{
    legendselectchanged: (p: { selected: Record<string, boolean> }) =>
      setSelected(p.selected),
  }}
/>;
```

## 76: How do you use echarts-for-react in the Next.js App Router?

The component uses browser APIs, so the file that renders it needs the `'use client'` directive. Server components can render a client component that wraps the chart, and the option can be built on the server and passed as serialisable props.

```tsx
"use client";

import ReactECharts from "echarts-for-react";

export default function RevenueChart({ option }: { option: object }) {
  return <ReactECharts option={option} />;
}
```

## 77: Why does the chart fail when the page is rendered on the server?

ECharts needs a DOM element and a canvas to initialise. The wrapper creates the instance in `componentDidMount`, which does not run on the server, so the server only renders the empty `div`. Problems arise when your own code reads `window`, `document` or `echarts` during render or when building the option.

## 78: Do you need transpilePackages for ECharts in Next.js?

The README recommends adding `echarts` and `zrender` to `transpilePackages` in `next.config.js` for Next.js 13.1 and later, so that Next.js transpiles them with your app. Without it, the bundle may fail to build or ship code that the browser cannot run. For Next.js versions before 13.1, the README points to the `next-transpile-modules` package instead.

```js
// next.config.js
const nextConfig = {
  transpilePackages: ["echarts", "zrender"],
};

module.exports = nextConfig;
```

## 79: How do you load the chart only on the client with dynamic import?

Use `next/dynamic` with `ssr: false` so the chart module loads only in the browser. Give it a placeholder with the same height, which prevents layout shift while the chart loads.

```tsx
import dynamic from "next/dynamic";

const ChartNoSSR = dynamic(() => import("./revenue-chart"), {
  ssr: false,
  loading: () => <div style={{ height: 300 }} />,
});
```

## 80: How do you avoid hydration mismatches with the chart?

Do not compute values that differ between the server and the browser during render, such as the current time, the window width or a random ID. Build the option from stable data. Render a placeholder until the component mounts when the option depends on client-only values.

## 81: How does StrictMode affect the wrapper?

In development, React mounts, unmounts and remounts components once to find side effects. The wrapper handles this because `componentWillUnmount` disposes the instance and the next mount creates a new one. Do not add your own `init` in an effect, because you would then have two instances on one element.

## 82: How do you force a clean remount of the chart?

Change the `key` prop. React then unmounts the old component, which disposes its instance, and mounts a new one. Use this when the data source changes completely or when a chart got into a bad state that a prop update cannot fix.

## 83: How do you protect the page from a chart that throws?

Wrap the chart in an error boundary. Errors thrown while React renders or commits the wrapper, such as a bad option during `setOption` in `componentDidUpdate`, reach the boundary. Errors in the wrapper's async mount step (the initialisation promise) and in event callbacks run outside React's commit phase, so they are not caught. Handle those inside your callbacks.

```tsx
import { Component, type ReactNode } from "react";

export class ChartBoundary extends Component<
  { children: ReactNode },
  { failed: boolean }
> {
  state = { failed: false };
  static getDerivedStateFromError() {
    return { failed: true };
  }
  render() {
    return this.state.failed ? (
      <p>The chart could not be shown.</p>
    ) : (
      this.props.children
    );
  }
}
```

## 84: How do you test a component that renders echarts-for-react with Jest?

Mock the wrapper module in tests that do not check the chart itself. This keeps tests fast and avoids canvas code. Then assert that the component passed the expected `option` prop to the mock.

```tsx
const mockChart = jest.fn(() => null);

jest.mock("echarts-for-react", () => ({
  __esModule: true,
  default: (props: unknown) => mockChart(props),
}));

// In a test:
expect(mockChart.mock.calls[0][0]).toMatchObject({ option: expectedOption });
```

## 85: Why does rendering the real chart in jsdom fail?

jsdom does not implement the canvas API, so ECharts cannot get a 2D drawing context and the chart fails to render. Mock the wrapper for component tests, or install a canvas implementation such as the `canvas` package in the test environment when you need the real drawing path.

## 86: How do you assert that an onEvents callback is wired up in a test?

Mock the wrapper and capture the `onEvents` prop in a variable whose name starts with `mock`, which Jest allows inside the factory. Call the captured handler directly with a fake parameter object, then check that your component reacts to it.

```tsx
const mockProps: {
  current?: { onEvents?: Record<string, (p: unknown) => void> };
} = {};

jest.mock("echarts-for-react", () => ({
  __esModule: true,
  default: (props: unknown) => {
    mockProps.current = props as typeof mockProps.current;
    return null;
  },
}));

// In a test, after rendering the component:
mockProps.current?.onEvents?.click({ name: "March" });
```

## 87: How do you make a chart accessible?

Give the wrapper an `aria-label` or `role` through its HTML props, and write a short summary of the chart's main finding in visible text near it. ECharts also has an `aria` component in the option that generates descriptive labels for series when you enable it.

```tsx
<ReactECharts
  option={{ ...option, aria: { enabled: true } }}
  aria-label="Monthly sales, up 12 percent"
  role="img"
/>
```

## 88: What should you provide for screen reader users of a chart?

Provide the same data in a table or a list, linked from the chart area or rendered beside it. Charts are visual, so a text equivalent lets screen reader users read the values and not only the picture.

## 89: How do you apply a CSS module or Tailwind class to the chart?

Pass a `className` with the class from your module or utility string. The wrapper always adds `echarts-for-react` first, so your class sits next to it and both apply.

```tsx
import ReactECharts from "echarts-for-react";
import styles from "./chart.module.css";

export function StyledChart({ option }: { option: object }) {
  return <ReactECharts option={option} className={styles.chart} />;
}
```

## 90: How do you make the chart height responsive to the screen size?

Use a CSS height such as `clamp(240px, 40vh, 480px)` in the `style` prop, or a responsive class. The size sensor watches the container, so the chart redraws when the height changes.

```tsx
<ReactECharts option={option} style={{ height: "clamp(240px, 40vh, 480px)" }} />
```

## 91: How do you read the chart's current pixel size?

Call `getWidth` and `getHeight` on the instance from `getEchartsInstance()`. These return the size ECharts is currently drawing at, which is useful for deciding how many labels to show.

## 92: How do you link several charts so that a tooltip moves across them?

Call `echarts.connect` with an array of the chart instances. `connect` also accepts a group ID string, and `echarts.disconnect(groupId)` removes the link. Connected charts forward their tooltip and axis pointer updates to each other.

## 93: How do you connect charts that are created by the wrapper?

Collect each instance in `onChartReady`, store them in a ref or a module-level list, then call `echarts.connect` once all of them exist. Disconnect or drop the references when the charts unmount, so the connection does not keep stale instances around.

```tsx
const charts: EChartsInstance[] = [];

const register = (chart: EChartsInstance) => {
  charts.push(chart);
  if (charts.length === 2) echarts.connect(charts);
};
```

## 94: How do you show a chart in a hidden tab or dialog?

A chart inside a `display: none` container measures to zero size, so it renders poorly. Mount the chart only when the tab is visible, or call `resize()` on the instance when the container becomes visible, which lets ECharts measure again.

## 95: How do you handle an empty dataset?

Show a message instead of an empty chart. You can render a `graphic` element with text in the option, or skip the chart and render your own empty state in React. The React version is easier to style and test.

The empty state belongs in your component, so the chart is not mounted at all:

```tsx
export function Revenue({ rows }: { rows: { x: string; y: number }[] }) {
  if (rows.length === 0) return <p>No data for this period.</p>;
  return <ReactECharts option={buildOption(rows)} />;
}
```

## 96: How do you reduce flicker when data updates often?

Use `lazyUpdate` to batch updates and keep the option reference stable between identical data. Avoid replacing the whole option when only one series changes. Use `setOption` on the instance for streaming data, because it avoids a React render on each tick.

## 97: How do you pass the ECharts instance type into your own helper?

Import the `EChartsInstance` type from `echarts-for-react` and use it in your callback signature, so the helper accepts the instance that `onChartReady` gives you.

```tsx
import type { EChartsInstance } from "echarts-for-react";

export function attachResizeObserver(chart: EChartsInstance, el: HTMLElement) {
  const observer = new ResizeObserver(() => chart.resize());
  observer.observe(el);
  return () => observer.disconnect();
}
```

## 98: How do you choose between the wrapper and a plain ECharts setup in an effect?

Choose the wrapper when the chart is simple and the team wants props to describe the chart. Choose a custom effect when you need full control of the instance lifecycle, such as sharing one instance across many components or using a rendering pattern the wrapper does not support.

## 99: How do you track which chart ID a click came from when there are many charts?

Give each chart a unique `id` through the HTML props, and close over that id in the `onEvents` callback. The parameters do not include the chart's DOM id, so the closure is the reliable way to tell charts apart.

```tsx
{
  charts.map((c) => (
    <ReactECharts
      key={c.id}
      option={c.option}
      onEvents={{ click: () => onPick(c.id) }}
    />
  ));
}
```

## 100: What are the trade-offs of using the wrapper in a large app?

The wrapper keeps chart code close to React, is small, and handles the mount and unmount work correctly. The costs are a deep comparison on each render, an option object that can be large, and a class component API that makes hooks and typed refs less direct. Measure the render cost on real data before committing to it across many charts.

# Advanced Questions (101-150)

## 101: How does the wrapper initialise the chart when it mounts?

`componentDidMount` calls `renderNewEcharts`, which runs four steps in order. It awaits `initEchartsInstance`, which returns the final instance. It then calls `updateEChartsOption` to apply the option, binds the `onEvents` handlers, and calls `onChartReady`. Last, it binds the size sensor when `autoResize` is on. Because the first step is asynchronous, nothing after it runs during the synchronous mount.

## 102: Why does initEchartsInstance create a temporary chart first?

The wrapper does not know the container's final size until the browser has laid it out, and ECharts uses the size given at `init`. So it creates a temporary instance on the element, waits for the `finished` event, reads `clientWidth` and `clientHeight`, disposes the temporary instance, and creates the real one with those measured values. Values in `opts` override the measured ones because they are spread last.

## 103: What does the finished event do in this flow?

ECharts fires `finished` after a render pass completes. The wrapper uses it as the signal that the container has a size to measure. Because the promise only resolves on that event, a chart that never finishes rendering never gets its option applied. Treat this as an implementation detail of version 3.1.0 and not as a public contract.

## 104: Why does the wrapper dispose and recreate the chart when the theme or opts change?

ECharts has a `setTheme` method on the instance, but the init options (renderer, `devicePixelRatio`, `useDirtyRect` and similar) can only be set when the instance is created. The wrapper uses one rule for both props: `componentDidUpdate` calls `dispose`, then `renderNewEcharts`, and returns. The cost is a full redraw, and any zoom or selection state held by ECharts is lost.

## 105: In what order does componentDidUpdate apply changes?

It checks `shouldSetOption` first and returns early if that says no. Then it recreates the instance when `theme` or `opts` changed by deep equality. Otherwise it rebinds events when `onEvents` changed. It calls `setOption` only when one of `option`, `notMerge`, `replaceMerge`, `lazyUpdate`, `showLoading` or `loadingOption` changed. Last, it calls `resize` when `style` or `className` changed. Knowing this order explains why a theme change never reaches `setOption` directly.

## 106: What does the deep equality check cost on a large option?

`fast-deep-equal` returns early when two references are identical, but when the references differ it walks both structures until it finds a difference. A new option with 100,000 data points whose values are unchanged still costs a full walk on each render where the reference changed. Memoise the option, keep large arrays in a stable reference, or move high-frequency updates to `setOption` on the instance.

## 107: How does the wrapper detect container resizes?

It calls `bind` from `size-sensor` on the container element, and the library uses a `ResizeObserver` when the browser provides one, with a fallback sensor otherwise. The wrapper keeps one callback per element and clears the sensor in `dispose`. A resize calls the instance's `resize({ width: 'auto', height: 'auto' })`, which makes ECharts measure the container again.

## 108: What does the isInitialResize flag protect against?

The first call to `resize` is skipped. That call can fire as the sensor starts, and calling `resize` at that point would interrupt the chart's first animation. After the first call, every resize goes through to the instance and is wrapped in a `try` block so a failure only logs a warning.

## 109: What does being a PureComponent imply for re-renders?

A `PureComponent` skips `render` when each prop is shallow-equal to the previous one. A new inline option object is never shallow-equal, so the component re-renders on each parent render, and `componentDidUpdate` then runs its deep comparisons. Memoising `option`, `onEvents` and `style` lets the shallow check short-circuit and keeps the deep comparisons rare.

## 110: What happens if the component unmounts before the initialisation promise resolves?

`componentWillUnmount` calls `dispose`, which clears the size sensor and disposes the temporary instance. Its `finished` event will not fire, so the promise never resolves, and the code after `await` in `renderNewEcharts` (applying the option, binding events, calling `onChartReady`) never runs. Because `onChartReady` never runs, do not rely on it to clean up resources you created elsewhere.

## 111: How does React StrictMode interact with the asynchronous mount?

In development, React runs mount, unmount and mount again. The first `renderNewEcharts` call is still waiting on its temporary instance when the unmount disposes it, so that call does not finish its later steps. The second mount then creates its own instance on the same element. The wrapper is written so that the first call is abandoned rather than applied twice, which is why the pattern is safe in practice.

## 112: In what order does dispose clean up?

It clears the size sensor first, then calls `echarts.dispose` on the element. The order matters: if the sensor fired after the instance was disposed, `resize` would call `getEchartsInstance` on an element with no instance and log a warning. Stopping the sensor first removes that path.

## 113: How would you write your own chart hook instead of using the wrapper?

Create the instance in `useEffect`, set the option in a second effect, and dispose in the cleanup. Keep the option in a dependency list so it updates when the data changes. This avoids the class component and the deep comparison, but you must handle the sizing and events yourself.

```tsx
import { useEffect, useRef } from "react";
import * as echarts from "echarts/core";
import type { EChartsCoreOption, ECharts } from "echarts/core";

export function useECharts(option: EChartsCoreOption) {
  const elRef = useRef<HTMLDivElement>(null);
  const chartRef = useRef<ECharts | null>(null);

  useEffect(() => {
    if (!elRef.current) return;
    const chart = echarts.init(elRef.current);
    chartRef.current = chart;
    return () => {
      chart.dispose();
      chartRef.current = null;
    };
  }, []);

  useEffect(() => {
    chartRef.current?.setOption(option, { notMerge: true });
  }, [option]);

  return elRef;
}
```

## 114: How do you handle resizing in that custom hook?

Attach a `ResizeObserver` to the element inside the same effect that creates the chart, call `chart.resize()` in its callback, and disconnect the observer in the cleanup. Debounce the callback if the layout changes often, because each `resize` redraws the chart.

```tsx
useEffect(() => {
  const el = elRef.current;
  const chart = chartRef.current;
  if (!el || !chart) return;
  const observer = new ResizeObserver(() => chart.resize());
  observer.observe(el);
  return () => observer.disconnect();
}, []);
```

## 115: How do you keep event handlers current without rebinding them every render?

Store the latest handler in a ref, bind a stable wrapper function once, and call the ref's current value inside it. This avoids the deep comparison and rebinding of `onEvents` while still reading the latest React state.

```tsx
const handlerRef = useRef(onPick);
handlerRef.current = onPick;

useEffect(() => {
  const chart = chartRef.current;
  const listener = (p: { name: string }) => handlerRef.current(p.name);
  chart?.on("click", listener);
  return () => {
    chart?.off("click", listener);
  };
}, []);
```

## 116: Which ECharts options help with large datasets?

For bar and scatter series, `large` with `largeThreshold` switches to a faster drawing path once a series has many points. `progressive` and `progressiveThreshold` split drawing across frames. For line series, `sampling: 'lttb'` reduces the points drawn while keeping the shape. Measure each one on real data, because the settings change what the chart looks like.

## 117: How do you update a chart that streams a lot of points?

Bypass React for the high-frequency path. Call `setOption` on the instance with a `series` update, use `lazyUpdate: true` so frames are batched, and keep the React state for the rest of the page. Otherwise every tick triggers a render and a deep comparison of a large option.

```tsx
chart.setOption({ series: [{ data: nextPoints }] }, { lazyUpdate: true });
```

## 118: What does the useDirtyRect option do?

`useDirtyRect` tells ECharts to redraw only the rectangles that changed, not the whole canvas. It helps charts with many small updates, such as a cursor-driven tooltip or a live marker. It is an `opts` setting, so changing it recreates the instance through the wrapper.

## 119: How does devicePixelRatio affect the chart?

ECharts uses `devicePixelRatio` to size the canvas backing store, so a 2 by 2 chart on a 2x screen draws at 4 by 4 pixels. Setting it higher makes text sharper but costs memory and draw time. Setting it to 1 cuts the cost for dense dashboards, at the price of blurrier output on high-density screens.

## 120: What does useCoarsePointer do?

It enlarges the hit area of chart elements for touch input. The option accepts `'auto'`, `true` or `false`, and `pointerSize` sets the size in pixels. Use it on charts with small markers that are hard to tap, and check that the hit areas do not overlap on dense charts.

## 121: How do you render the chart on the server to an SVG string?

Use ECharts directly rather than the wrapper, because the wrapper only creates instances in the browser. Call `echarts.init` with a `null` element, the SVG renderer and `ssr: true` in `opts`, set the size and option, then call `renderToSVGString`. The `ssr` option requires ECharts 5.3 or later.

```ts
import * as echarts from "echarts";

export function renderSvg(option: echarts.EChartsOption): string {
  const chart = echarts.init(null, null, {
    renderer: "svg",
    ssr: true,
    width: 640,
    height: 360,
  });
  chart.setOption(option);
  const svg = chart.renderToSVGString();
  chart.dispose();
  return svg;
}
```

## 122: How do you avoid memory leaks when many charts mount and unmount?

Make sure every instance is disposed, which the wrapper does on unmount. Remove the listeners you attached to the instance, because the instance holds references to them. Disconnect charts linked with `echarts.connect` when they unmount. Check the heap in a profiler after a route change that mounts and unmounts many charts, because timers and global listeners in your own code are the usual leak.

## 123: How does a React transition interact with a chart option update?

Wrap the state change that builds the option in `startTransition`, and the old chart stays on screen while React renders the new option. The wrapper receives the new `option` prop on commit and calls `setOption` in `componentDidUpdate`, which runs after the commit, so the chart and React agree on what is visible.

## 124: How can a tooltip formatter create an XSS vulnerability?

ECharts tooltips accept HTML strings, so a formatter that returns series or category names from user data inserts that content into the DOM. A name such as `<img src=x onerror=...>` runs script if it is not escaped. Escape user-provided strings before returning them from a formatter, or build the tooltip with plain text fields.

```tsx
const escapeHtml = (s: string) =>
  s.replace(
    /[&<>"']/g,
    (c) =>
      ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" })[
        c
      ] ?? c,
  );

const option = {
  tooltip: {
    formatter: (p: { name: string; value: number }) =>
      `${escapeHtml(p.name)}: ${p.value}`,
  },
};
```

## 125: What data should you avoid sending from onEvents callbacks to a server?

The event parameters contain the full `data` item and the series name, which can include personal information from your dataset. Send only the identifier the server needs, such as a row ID, and validate it on the server. Do not forward the raw parameter object, because its shape is an ECharts detail that can change between releases.

## 126: Can you pass a formatter function from a React Server Component to the chart?

No. Props that cross from a server component into a client component must be serialisable, and functions are not. Build the option, including formatter functions, in the client component that renders the wrapper, and send only data from the server. Alternatively, use the option's string-based forms where ECharts accepts them.

```tsx
"use client";

import ReactECharts from "echarts-for-react";

type Row = { month: string; revenue: number };

export function RevenueChart({ rows }: { rows: Row[] }) {
  const option = {
    xAxis: { type: "category", data: rows.map((r) => r.month) },
    yAxis: { type: "value" },
    series: [{ type: "bar", data: rows.map((r) => r.revenue) }],
    tooltip: {
      formatter: (p: { value: number }) => `$${p.value.toLocaleString()}`,
    },
  };
  return <ReactECharts option={option} />;
}
```

## 127: How do you keep chart data consistent with a state store without stale closures?

Select the exact slice the chart needs, using a selector that returns a stable value such as a memoised array, and build the option from that slice. Avoid reading store values inside `onEvents` callbacks that were created in an old render. Keep a ref to the latest store value when a callback must read the current state.

## 128: How would you design a reusable chart component around the wrapper?

Expose a small API of typed props (data, a few display options, and an optional `onSelect`), and build the ECharts option inside the component with `useMemo`. Forward a `ref` only if callers need the instance. Keep the theme and base styling in one place, so every chart in the app shares the same defaults.

```tsx
import { useMemo } from "react";
import ReactECharts from "echarts-for-react";

type Point = { label: string; value: number };

export function BarPanel({
  data,
  onSelect,
}: {
  data: Point[];
  onSelect?: (label: string) => void;
}) {
  const option = useMemo(
    () => ({
      xAxis: { type: "category", data: data.map((d) => d.label) },
      yAxis: { type: "value" },
      series: [{ type: "bar", data: data.map((d) => d.value) }],
    }),
    [data],
  );

  return (
    <ReactECharts
      option={option}
      onEvents={
        onSelect
          ? { click: (p: { name: string }) => onSelect(p.name) }
          : undefined
      }
    />
  );
}
```

## 129: How do you theme a chart with CSS variables?

ECharts does not read CSS custom properties, because it draws to canvas or SVG with plain colour values. Resolve the variables at runtime with `getComputedStyle(document.documentElement).getPropertyValue('--chart-1')`, put the resolved strings into the option, and rebuild the option when the theme changes. Run that lookup in the browser only, so server rendering does not touch `document`.

## 130: What changed between echarts-for-react 2.x and 3.x?

The package metadata shows the main changes. Version 2.0.16 listed `prop-types` as a peer dependency and used `fast-deep-equal` 2.x, while 3.x drops `prop-types` and uses `fast-deep-equal` 3.x. The ECharts peer range grew from 3 and 4 in 2.x to 3, 4 and 5 in 3.0.0, and then to include 6 in 3.0.6. Check the release notes for behaviour changes before you upgrade.

## 131: How do you upgrade ECharts to version 6 with the wrapper?

Install the new ECharts version next to the wrapper, which already lists ECharts 6 in its peer range from 3.0.6 onward. Then run the chart tests and compare the rendered output for each chart type you use. Read ECharts' own migration notes, because option changes in the ECharts release can change how a chart looks even when the wrapper code is unchanged.

## 132: What goes wrong when two copies of ECharts are installed?

A chart type registered with `echarts.use` on one copy is invisible to the instance created from the other copy. The error then looks like a missing series or component. Check with `npm ls echarts` and remove the duplicate. With the core build, pass the same module object that you registered against through the `echarts` prop.

## 133: How do you debug a chart that renders blank?

Check the container first: it needs a non-zero height and width in the browser's layout. Then check the console for errors about a missing series or component, which points to a missing `echarts.use` call. Inspect the option with `console.log` to confirm the series data is an array of numbers and not a promise. Finally, confirm that the CSS of the container is not hidden by a parent with `display: none`.

## 134: How do you handle a chart in a container that starts with zero size?

ECharts measures the container during the wrapper's temporary init. A zero-height container yields a zero-height chart that stays blank until a resize. Give the container an explicit height, or mount the chart only once the container is visible. When it becomes visible later, the size sensor fires, and the wrapper's `resize` call redraws the chart at its new size.

## 135: How do you export the chart for printing or a PDF?

For print, use the SVG renderer so the output stays sharp at any scale. For a PDF, render the page in the browser and print it, or export a PNG with `getDataURL` and `pixelRatio` set to 2 or more, then embed it. Set the background colour in the option, because the default background may be transparent in the exported image.

## 136: How do you keep the user's zoom when the option updates?

A `dataZoom` entry keeps its state while the option is merged, because the wrapper uses `notMerge: false` by default. Setting `start` and `end` in the option again resets the zoom to those values, so store the current range from the `datazoom` event and pass it back only when your data changes. Use `notMerge: true` only when you accept losing the zoom.

## 137: How do you add overlays such as a watermark or a label on top of the chart?

Use the `graphic` component in the option. Its elements are positioned in pixels or percentages of the chart area, and they redraw with the chart on resize. Use it for labels that belong to the chart. Use absolutely positioned React elements for overlays that do not need to move with the chart.

```tsx
const option = {
  graphic: [
    {
      type: "text",
      right: 16,
      bottom: 8,
      style: { text: "Draft", fill: "#999", font: "14px sans-serif" },
    },
  ],
};
```

## 138: How do you draw a custom series through the wrapper?

Register it with `echarts.registerCustomSeries` or use the `custom` series type in the option, and provide a `renderItem` function that returns graphic elements. The function lives in the option, so it must be defined in a client component. Keep `renderItem` pure, because ECharts calls it for every visible data item on each draw.

## 139: How do you measure the cost of an option update?

Wrap the update in `performance.now()` calls, or measure the commit in the React Profiler. The wrapper's update is synchronous inside `componentDidUpdate`, so a Profiler entry for the component includes the `setOption` time. Compare the time for memoised and unmemoised options, and for `lazyUpdate` on and off, using data at production size.

## 140: When would you choose a different React chart library?

Choose a different library when the chart type or interaction model matches that library better, and when your team already uses it. A React-first library gives you components and props for each chart, which suits simple charts. ECharts is a strong choice for large datasets, many chart types, and rich interaction, but it is a larger API to learn. Compare on your own data and on bundle size before you commit.

## 141: When would you write your own wrapper instead of using echarts-for-react?

Write your own when you need hooks, Suspense integration, typed instance access without class refs, or behaviour the wrapper does not support, such as sharing one instance across several components. The wrapper is small, so a custom hook of about 40 lines is a reasonable replacement once you know how the lifecycle works.

## 142: How do you test chart options without rendering the chart?

Move option construction into a pure function, and test that function with plain assertions on the returned object. This avoids canvas and tests the logic that matters, such as the series order, the labels and the axis bounds.

```ts
import { describe, expect, it } from "vitest";
import { buildBarOption } from "./build-bar-option";

describe("buildBarOption", () => {
  it("uses the labels as the category axis", () => {
    const option = buildBarOption([{ label: "Jan", value: 3 }]);
    expect(option.xAxis).toMatchObject({ type: "category", data: ["Jan"] });
  });
});
```

## 143: What are the pitfalls of snapshot testing a chart?

A snapshot of a real chart includes canvas state or generated SVG, which changes with font metrics and browser versions, so snapshots become flaky. A snapshot of the option object is stable, but it is only a copy of your code, not a check of the picture. Snapshot the option, and test the rendered picture with a visual regression tool when the appearance matters.

## 144: How do you add 3D or GL series such as scatter3D?

Install `echarts-gl` and import it once before rendering a chart that uses those series, as the README's FAQ shows. Without the import, ECharts reports that the component does not exist. Import it in a client-only module, because the package draws with WebGL.

```ts
import "echarts-gl";
import ReactECharts from "echarts-for-react";
```

## 145: How do you make charts visible to search engines?

The wrapper renders client-side, so crawlers that do not run JavaScript see an empty `div`. Render the chart on the server to SVG with ECharts directly (see the question on `renderToSVGString`), and place that markup in the HTML, then let the client replace it with the interactive chart. Also include the key figures as text, because search engines index text more reliably than images.

## 146: What should a security review check in the wrapper's dependencies?

The wrapper depends on `size-sensor`, `fast-deep-equal` and `tslib`, and it peer-depends on `react` and `echarts`. Run `npm audit`, check the lockfile diff when you upgrade, and pin the versions your team has reviewed. The bigger risks are in the data you pass into the option, such as HTML in tooltips, rather than in the wrapper code.

## 147: What are the licence obligations when you ship a chart with echarts-for-react?

echarts-for-react is MIT licensed, so you must keep its copyright and licence notice in distributed copies of the code. ECharts is Apache-2.0 licensed, so keep its notices too, and include any NOTICE file the Apache licence requires in your distribution. Commercial use is allowed under both, and neither requires you to publish your application's source.

## 148: How do you check whether echarts-for-react is still maintained?

Check the npm publish history, the release notes and the open issues on the GitHub repository. Look at how quickly bugs get a response, and whether new ECharts major versions are added to the peer range. At the time this file was written, the latest version was 3.1.0, and that is the version the answers target.

## 149: What are the trade-offs of using echarts-for-react compared with a custom hook?

The wrapper gives you working mount, update, resize and cleanup behaviour with little code, and it exposes the instance through a ref. Its costs are the class component API, the deep comparison on each render, and less control over when the instance is created and sized. A custom hook costs more code, but you own the lifecycle and can build it around your own state management.

## 150: How would you explain the lifecycle of the component in an interview?

Explain that the component renders a `div`, creates a temporary ECharts instance to measure the container, recreates the real instance with that size, applies the option, binds the events, and calls `onChartReady`. Explain that option updates call `setOption` after deep comparison, that theme and opts changes recreate the instance, that resizes go through a size sensor, and that unmount disposes the instance and stops the sensor.
