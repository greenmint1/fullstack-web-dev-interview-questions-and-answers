# Front-End Observability (Sentry, RUM) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers cover error tracking, source maps, session replay, performance monitoring, the web-vitals library, OpenTelemetry in the browser, sampling and privacy. Code examples use the current Sentry JavaScript SDK (`@sentry/browser` and `@sentry/react`) and the `onX` functions from the `web-vitals` library.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is front-end observability?](#1-what-is-front-end-observability)
- [2: What is Real User Monitoring (RUM)?](#2-what-is-real-user-monitoring-rum)
- [3: What is the difference between RUM and synthetic monitoring?](#3-what-is-the-difference-between-rum-and-synthetic-monitoring)
- [4: What is Sentry?](#4-what-is-sentry)
- [5: What does the Sentry browser SDK do?](#5-what-does-the-sentry-browser-sdk-do)
- [6: How do you install and initialize the Sentry browser SDK?](#6-how-do-you-install-and-initialize-the-sentry-browser-sdk)
- [7: What is a DSN in Sentry?](#7-what-is-a-dsn-in-sentry)
- [8: What is an error event in Sentry?](#8-what-is-an-error-event-in-sentry)
- [9: What are breadcrumbs?](#9-what-are-breadcrumbs)
- [10: How do you manually report an error to Sentry?](#10-how-do-you-manually-report-an-error-to-sentry)
- [11: What is an unhandled error?](#11-what-is-an-unhandled-error)
- [12: What is a handled error?](#12-what-is-a-handled-error)
- [13: What are tags and extra data in Sentry?](#13-what-are-tags-and-extra-data-in-sentry)
- [14: How do you set user information in Sentry?](#14-how-do-you-set-user-information-in-sentry)
- [15: What is an environment in Sentry?](#15-what-is-an-environment-in-sentry)
- [16: What is a release in Sentry?](#16-what-is-a-release-in-sentry)
- [17: What is a stack trace?](#17-what-is-a-stack-trace)
- [18: What is a source map?](#18-what-is-a-source-map)
- [19: Why should source maps not be served publicly?](#19-why-should-source-maps-not-be-served-publicly)
- [20: What is the hidden-source-map option in webpack?](#20-what-is-the-hidden-source-map-option-in-webpack)
- [21: What is session replay?](#21-what-is-session-replay)
- [22: How do you turn on session replay in Sentry?](#22-how-do-you-turn-on-session-replay-in-sentry)
- [23: What does replaysSessionSampleRate do?](#23-what-does-replayssessionsamplerate-do)
- [24: What does replaysOnErrorSampleRate do?](#24-what-does-replaysonerrorsamplerate-do)
- [25: Why does session replay mask text by default?](#25-why-does-session-replay-mask-text-by-default)
- [26: What is performance monitoring in the browser?](#26-what-is-performance-monitoring-in-the-browser)
- [27: What does browserTracingIntegration() do?](#27-what-does-browsertracingintegration-do)
- [28: What is a span?](#28-what-is-a-span)
- [29: What is a trace?](#29-what-is-a-trace)
- [30: What does tracesSampleRate do?](#30-what-does-tracessamplerate-do)
- [31: What is a transaction in Sentry performance monitoring?](#31-what-is-a-transaction-in-sentry-performance-monitoring)
- [32: What are Core Web Vitals?](#32-what-are-core-web-vitals)
- [33: What is the web-vitals library?](#33-what-is-the-web-vitals-library)
- [34: How do you measure LCP with the web-vitals library?](#34-how-do-you-measure-lcp-with-the-web-vitals-library)
- [35: What are the metric functions in the web-vitals library?](#35-what-are-the-metric-functions-in-the-web-vitals-library)
- [36: What does the rating field mean in web-vitals results?](#36-what-does-the-rating-field-mean-in-web-vitals-results)
- [37: How do you send web-vitals data to an analytics endpoint?](#37-how-do-you-send-web-vitals-data-to-an-analytics-endpoint)
- [38: What is LCP?](#38-what-is-lcp)
- [39: What is INP?](#39-what-is-inp)
- [40: What is CLS?](#40-what-is-cls)
- [41: What is TTFB?](#41-what-is-ttfb)
- [42: What is the Performance API?](#42-what-is-the-performance-api)
- [43: What is a PerformanceObserver?](#43-what-is-a-performanceobserver)
- [44: What is a long task?](#44-what-is-a-long-task)
- [45: What is an error boundary in React?](#45-what-is-an-error-boundary-in-react)
- [46: What is a source map upload?](#46-what-is-a-source-map-upload)
- [47: What is sentry-cli?](#47-what-is-sentry-cli)
- [48: What is the difference between a Sentry DSN and an auth token?](#48-what-is-the-difference-between-a-sentry-dsn-and-an-auth-token)
- [49: What is the Sentry error grouping feature?](#49-what-is-the-sentry-error-grouping-feature)
- [50: What is a common first step after installing a front-end monitoring tool?](#50-what-is-a-common-first-step-after-installing-a-front-end-monitoring-tool)

### Moderate Questions (51-100)

- [51: How do source maps get matched to errors in Sentry?](#51-how-do-source-maps-get-matched-to-errors-in-sentry)
- [52: What is @sentry/vite-plugin?](#52-what-is-sentryvite-plugin)
- [53: What is @sentry/webpack-plugin?](#53-what-is-sentrywebpack-plugin)
- [54: Why should the release name be the same in the app and in the upload?](#54-why-should-the-release-name-be-the-same-in-the-app-and-in-the-upload)
- [55: How do you check that a source map upload worked?](#55-how-do-you-check-that-a-source-map-upload-worked)
- [56: What is sentry-cli sourcemaps inject?](#56-what-is-sentry-cli-sourcemaps-inject)
- [57: What is beforeSend in Sentry?](#57-what-is-beforesend-in-sentry)
- [58: What is beforeSendTransaction?](#58-what-is-beforesendtransaction)
- [59: What does ignoreErrors do?](#59-what-does-ignoreerrors-do)
- [60: What do allowUrls and denyUrls do?](#60-what-do-allowurls-and-denyurls-do)
- [61: How do you add a custom tag to every event?](#61-how-do-you-add-a-custom-tag-to-every-event)
- [62: What is Sentry.setContext() used for?](#62-what-is-sentrysetcontext-used-for)
- [63: How do you group errors from a third-party script?](#63-how-do-you-group-errors-from-a-third-party-script)
- [64: What is the difference between captureException and captureMessage?](#64-what-is-the-difference-between-captureexception-and-capturemessage)
- [65: What is the level option in Sentry events?](#65-what-is-the-level-option-in-sentry-events)
- [66: How do you add a user feedback widget with Sentry?](#66-how-do-you-add-a-user-feedback-widget-with-sentry)
- [67: What is a Sentry alert rule?](#67-what-is-a-sentry-alert-rule)
- [68: How do you find a regression after a release?](#68-how-do-you-find-a-regression-after-a-release)
- [69: What is release health in Sentry?](#69-what-is-release-health-in-sentry)
- [70: How does Sentry handle errors from cross-origin scripts?](#70-how-does-sentry-handle-errors-from-cross-origin-scripts)
- [71: What is tracePropagationTargets?](#71-what-is-tracepropagationtargets)
- [72: How do distributed traces connect the browser to the backend?](#72-how-do-distributed-traces-connect-the-browser-to-the-backend)
- [73: What is Sentry.startSpan()?](#73-what-is-sentrystartspan)
- [74: What is the difference between startSpan and startInactiveSpan?](#74-what-is-the-difference-between-startspan-and-startinactivespan)
- [75: What is an operation name (op) in a span?](#75-what-is-an-operation-name-op-in-a-span)
- [76: What does browserTracingIntegration do with route changes in a single-page app?](#76-what-does-browsertracingintegration-do-with-route-changes-in-a-single-page-app)
- [77: Why should you avoid high-cardinality transaction names?](#77-why-should-you-avoid-high-cardinality-transaction-names)
- [78: What does tracesSampler do?](#78-what-does-tracessampler-do)
- [79: What is the difference between head-based and tail-based sampling?](#79-what-is-the-difference-between-head-based-and-tail-based-sampling)
- [80: What is sampleRate in Sentry.init?](#80-what-is-samplerate-in-sentryinit)
- [81: How do you test your Sentry setup without sending real data?](#81-how-do-you-test-your-sentry-setup-without-sending-real-data)
- [82: What is the enabled option in Sentry.init?](#82-what-is-the-enabled-option-in-sentryinit)
- [83: How do you limit the size of breadcrumbs?](#83-how-do-you-limit-the-size-of-breadcrumbs)
- [84: How do you filter breadcrumbs?](#84-how-do-you-filter-breadcrumbs)
- [85: How do you record an error from a Promise that you do not await?](#85-how-do-you-record-an-error-from-a-promise-that-you-do-not-await)
- [86: What is the Sentry.ErrorBoundary beforeCapture prop?](#86-what-is-the-sentryerrorboundary-beforecapture-prop)
- [87: How do you use Sentry with React Router?](#87-how-do-you-use-sentry-with-react-router)
- [88: What is an uncaught error vs a console error in Sentry?](#88-what-is-an-uncaught-error-vs-a-console-error-in-sentry)
- [89: How do you check that your performance data is representative?](#89-how-do-you-check-that-your-performance-data-is-representative)
- [90: What is the difference between lab data and field data for performance?](#90-what-is-the-difference-between-lab-data-and-field-data-for-performance)
- [91: What is the CrUX dataset?](#91-what-is-the-crux-dataset)
- [92: How do you use the 75th percentile for web performance?](#92-how-do-you-use-the-75th-percentile-for-web-performance)
- [93: How do you track a metric by page or device type?](#93-how-do-you-track-a-metric-by-page-or-device-type)
- [94: What is the navigationType field in web-vitals?](#94-what-is-the-navigationtype-field-in-web-vitals)
- [95: How do you avoid sending too much data from RUM?](#95-how-do-you-avoid-sending-too-much-data-from-rum)
- [96: How do you add Sentry to a server-rendered React app?](#96-how-do-you-add-sentry-to-a-server-rendered-react-app)
- [97: What is the Sentry loader script?](#97-what-is-the-sentry-loader-script)
- [98: How does the Sentry SDK affect page performance?](#98-how-does-the-sentry-sdk-affect-page-performance)
- [99: What is a long-running session replay cost?](#99-what-is-a-long-running-session-replay-cost)
- [100: How do you debug a missing performance transaction?](#100-how-do-you-debug-a-missing-performance-transaction)

### Advanced Questions (101-150)

- [101: How would you design a front-end observability pipeline for a large app with many teams?](#101-how-would-you-design-a-front-end-observability-pipeline-for-a-large-app-with-many-teams)
- [102: How do you keep the SDK wrapper consistent across teams?](#102-how-do-you-keep-the-sdk-wrapper-consistent-across-teams)
- [103: How does the release value get set in a CI pipeline?](#103-how-does-the-release-value-get-set-in-a-ci-pipeline)
- [104: How do you handle source maps for a micro-frontend setup?](#104-how-do-you-handle-source-maps-for-a-micro-frontend-setup)
- [105: How do you keep source maps secure in production?](#105-how-do-you-keep-source-maps-secure-in-production)
- [106: How do you handle minified errors from a third-party CDN script?](#106-how-do-you-handle-minified-errors-from-a-third-party-cdn-script)
- [107: How does Sentry's error grouping work for minified code with no source maps?](#107-how-does-sentrys-error-grouping-work-for-minified-code-with-no-source-maps)
- [108: What is the cost of session replay on the page?](#108-what-is-the-cost-of-session-replay-on-the-page)
- [109: How does session replay handle the Shadow DOM and iframes?](#109-how-does-session-replay-handle-the-shadow-dom-and-iframes)
- [110: What is the replay blockSelector option, and when would you use it?](#110-what-is-the-replay-blockselector-option-and-when-would-you-use-it)
- [111: What is the replay unmask and unblock option, and why be careful with it?](#111-what-is-the-replay-unmask-and-unblock-option-and-why-be-careful-with-it)
- [112: How do you handle replay data privacy with regulations such as GDPR?](#112-how-do-you-handle-replay-data-privacy-with-regulations-such-as-gdpr)
- [113: How do you start replay only after the user consents?](#113-how-do-you-start-replay-only-after-the-user-consents)
- [114: What is sendDefaultPii and why is it off by default?](#114-what-is-senddefaultpii-and-why-is-it-off-by-default)
- [115: How do you scrub sensitive data from URLs in events?](#115-how-do-you-scrub-sensitive-data-from-urls-in-events)
- [116: How do you scrub custom data before it leaves the browser?](#116-how-do-you-scrub-custom-data-before-it-leaves-the-browser)
- [117: How do you measure the impact of observability code on INP?](#117-how-do-you-measure-the-impact-of-observability-code-on-inp)
- [118: What is the attribution build of web-vitals?](#118-what-is-the-attribution-build-of-web-vitals)
- [119: How do you choose between reportAllChanges and the default behavior in web-vitals?](#119-how-do-you-choose-between-reportallchanges-and-the-default-behavior-in-web-vitals)
- [120: How does web-vitals handle back-forward cache restores?](#120-how-does-web-vitals-handle-back-forward-cache-restores)
- [121: Why can the same page show different INP values in different analytics tools?](#121-why-can-the-same-page-show-different-inp-values-in-different-analytics-tools)
- [122: How do OpenTelemetry concepts map to browser code?](#122-how-do-opentelemetry-concepts-map-to-browser-code)
- [123: How do you set up OpenTelemetry tracing in a browser app?](#123-how-do-you-set-up-opentelemetry-tracing-in-a-browser-app)
- [124: Why does the OpenTelemetry browser setup need a context manager?](#124-why-does-the-opentelemetry-browser-setup-need-a-context-manager)
- [125: Where should the OTLP exporter send browser traces?](#125-where-should-the-otlp-exporter-send-browser-traces)
- [126: How do you connect a browser trace to a backend trace in OpenTelemetry?](#126-how-do-you-connect-a-browser-trace-to-a-backend-trace-in-opentelemetry)
- [127: What is the W3C Trace Context standard?](#127-what-is-the-w3c-trace-context-standard)
- [128: How do you choose between the Sentry SDK and OpenTelemetry in the browser?](#128-how-do-you-choose-between-the-sentry-sdk-and-opentelemetry-in-the-browser)
- [129: Can Sentry and OpenTelemetry run together in one app?](#129-can-sentry-and-opentelemetry-run-together-in-one-app)
- [130: How do you sample traces to control cost in a high-traffic app?](#130-how-do-you-sample-traces-to-control-cost-in-a-high-traffic-app)
- [131: Why does sampling bias matter for RUM?](#131-why-does-sampling-bias-matter-for-rum)
- [132: How do you keep sampled sessions consistent across a user's visit?](#132-how-do-you-keep-sampled-sessions-consistent-across-a-users-visit)
- [133: What is the difference between replaysSessionSampleRate and replaysOnErrorSampleRate in terms of bias?](#133-what-is-the-difference-between-replayssessionsamplerate-and-replaysonerrorsamplerate-in-terms-of-bias)
- [134: How do you reduce the number of duplicate errors from a flaky network?](#134-how-do-you-reduce-the-number-of-duplicate-errors-from-a-flaky-network)
- [135: How do you handle errors that only happen in one browser?](#135-how-do-you-handle-errors-that-only-happen-in-one-browser)
- [136: How do you monitor a single-page app for route-level performance regressions?](#136-how-do-you-monitor-a-single-page-app-for-route-level-performance-regressions)
- [137: How do you handle the performance cost of error boundaries and large re-renders in React?](#137-how-do-you-handle-the-performance-cost-of-error-boundaries-and-large-re-renders-in-react)
- [138: What is the role of the ResizeObserver loop error in Sentry?](#138-what-is-the-role-of-the-resizeobserver-loop-error-in-sentry)
- [139: How do you measure the impact of a deploy on front-end errors?](#139-how-do-you-measure-the-impact-of-a-deploy-on-front-end-errors)
- [140: How do you set up a canary release with observability?](#140-how-do-you-set-up-a-canary-release-with-observability)
- [141: What are the risks of relying on a single observability vendor?](#141-what-are-the-risks-of-relying-on-a-single-observability-vendor)
- [142: How would you design a self-hosted alternative for RUM data?](#142-how-would-you-design-a-self-hosted-alternative-for-rum-data)
- [143: How do you prevent the observability endpoint from being abused?](#143-how-do-you-prevent-the-observability-endpoint-from-being-abused)
- [144: What are the main trade-offs of sending data on pagehide or visibilitychange?](#144-what-are-the-main-trade-offs-of-sending-data-on-pagehide-or-visibilitychange)
- [145: How do you handle data from users who block analytics requests?](#145-how-do-you-handle-data-from-users-who-block-analytics-requests)
- [146: How does observability interact with the Content Security Policy?](#146-how-does-observability-interact-with-the-content-security-policy)
- [147: What are some pitfalls with lazy-loading the Sentry SDK?](#147-what-are-some-pitfalls-with-lazy-loading-the-sentry-sdk)
- [148: How do you debug a sudden drop in events after a deploy?](#148-how-do-you-debug-a-sudden-drop-in-events-after-a-deploy)
- [149: How do you design an alert for a performance regression without many false alarms?](#149-how-do-you-design-an-alert-for-a-performance-regression-without-many-false-alarms)
- [150: How do you debug an error report that has no useful stack trace?](#150-how-do-you-debug-an-error-report-that-has-no-useful-stack-trace)

---

# Easy Questions (1-50)

## 1: What is front-end observability?

Front-end observability is the practice of knowing what happens in a user's browser: errors, slow pages, failed requests, and how real people use the app. It goes beyond writing tests because real users run on many devices, networks and browser versions that your test environment does not cover.

## 2: What is Real User Monitoring (RUM)?

Real User Monitoring collects performance and error data from actual visitors while they use your site. Each page view or session sends a small set of measurements, such as load time, interaction delay and JavaScript errors, to a backend where you can group and chart them. This is different from synthetic monitoring, which runs scripted tests from fixed locations.

## 3: What is the difference between RUM and synthetic monitoring?

RUM measures what real users experience on their own devices and networks. Synthetic monitoring runs automated scripts on a schedule from known locations and a controlled browser. Synthetic checks are good for alerting when a page is down, while RUM shows the spread of experiences across your real audience.

## 4: What is Sentry?

Sentry is an application monitoring service that captures errors, exceptions and performance data from your code and sends them to a central dashboard. It has SDKs for browsers, Node.js, mobile apps and many backend languages. It can group similar errors, show stack traces, and link each error to the release and user that caused it.

## 5: What does the Sentry browser SDK do?

The `@sentry/browser` package hooks into global error events, unhandled promise rejections and console output in the browser. It attaches useful context such as the browser, URL, release and breadcrumbs, then sends the event to Sentry. You turn it on by calling `Sentry.init()` once, early in your app.

## 6: How do you install and initialize the Sentry browser SDK?

Install the package with your package manager, then call `init` before the rest of your app code runs. The DSN tells the SDK where to send events. This example uses a plain browser app.

```js
// npm install @sentry/browser
import * as Sentry from "@sentry/browser";

Sentry.init({
  dsn: "https://public-key@o0.ingest.sentry.io/0",
  environment: "production",
  release: "my-app@1.4.2",
});
```

## 7: What is a DSN in Sentry?

A DSN (Data Source Name) is the URL that tells the SDK where to send events and which project they belong to. It looks like a URL with a public key, for example `https://public-key@o0.ingest.sentry.io/0`. The DSN is safe to put in client code because it only allows sending events, not reading them.

## 8: What is an error event in Sentry?

An error event is one report that the SDK sends when something goes wrong. It contains the error type and message, a stack trace, the environment, the release, tags, user data you chose to add, and breadcrumbs. Sentry groups many events into one issue when they look like the same problem.

## 9: What are breadcrumbs?

Breadcrumbs are a timeline of events that happened before an error, such as clicks, navigations, console messages and failed network requests. The SDK records many of them automatically. You can add your own with `Sentry.addBreadcrumb()` to explain what the user was doing.

```js
Sentry.addBreadcrumb({
  category: "checkout",
  message: "User applied coupon",
  level: "info",
  data: { couponType: "percent" },
});
```

## 10: How do you manually report an error to Sentry?

Use `Sentry.captureException()` inside a `try` and `catch` block, or in any place where you handle an error but still want to know about it. You can pass extra context as the second argument. Use `Sentry.captureMessage()` when you want to report a plain text message that is not an exception.

```js
try {
  await saveDraft(draft);
} catch (error) {
  Sentry.captureException(error, {
    tags: { feature: "drafts" },
    extra: { draftId: draft.id },
  });
}
```

## 11: What is an unhandled error?

An unhandled error is an exception that no `try` and `catch` block catches. In the browser it usually shows up as an error on `window` (the `error` event) or as a rejected promise with no handler (the `unhandledrejection` event). The Sentry SDK listens for both and reports them automatically.

## 12: What is a handled error?

A handled error is one your code catches and deals with, such as a failed form validation or a retry after a network timeout. Handled errors do not crash the page, but they can still hide real problems. Report the ones that matter with `captureException` so they are visible in your dashboard.

## 13: What are tags and extra data in Sentry?

Tags are short key-value strings, such as `feature: checkout` or `plan: pro`. Sentry indexes tags so you can filter issues by them. Extra data holds larger or non-indexed values, such as a JSON payload. Use tags for things you want to search and group by, and extra data for details you only read when you open an event.

## 14: How do you set user information in Sentry?

Call `Sentry.setUser()` after the user logs in, and call it with `null` when they log out. Keep the user object small and avoid sensitive data. A common choice is an internal ID plus a plan name.

```js
Sentry.setUser({ id: "u_18372", plan: "pro" });

// on logout
Sentry.setUser(null);
```

## 15: What is an environment in Sentry?

The environment is a label such as `production`, `staging` or `development`. You set it in `Sentry.init` with the `environment` option. Filtering by environment lets you hide test errors from your production dashboard.

## 16: What is a release in Sentry?

A release is a version identifier for your app, such as a Git commit SHA or a semantic version. Setting the `release` option lets Sentry tell you which deploy introduced an error and lets you upload source maps for that exact version. A common format is `my-app@1.4.2`.

## 17: What is a stack trace?

A stack trace is the list of function calls that were active when an error happened, with file names and line numbers. In production, the code is minified, so the stack trace points to a bundled file with unreadable names. Source maps fix this, which is covered later in this file.

## 18: What is a source map?

A source map is a JSON file that links positions in the minified or bundled output back to the original source files and line numbers. Browsers use source maps for debugging, and error tracking services use them to turn a production stack trace into one that points to your real code.

## 19: Why should source maps not be served publicly?

If you publish source maps next to your bundles, anyone can read your original source code, comments and internal logic. Many teams upload source maps only to the error tracking service and do not serve them to visitors. Sentry's build plugins can do this for you by deleting the map files after upload.

## 20: What is the hidden-source-map option in webpack?

It is a value for `devtool` in webpack that generates source maps without adding the `sourceMappingURL` comment to the bundle. Browsers will not load the maps, but your error tracker can still use them if you upload them. Vite has a similar option: set `build.sourcemap` to `'hidden'`.

```js
// vite.config.js
export default {
  build: {
    sourcemap: "hidden",
  },
};
```

## 21: What is session replay?

Session replay records the user's interactions with the page, such as DOM changes, mouse movements, scrolling and input, so you can watch a session play back later. It does not record a video. The Sentry SDK uses rrweb to capture the DOM and replay it.

## 22: How do you turn on session replay in Sentry?

Add `replayIntegration()` to the `integrations` array in `Sentry.init`, then set the sample rates. Sessions and errors are sampled separately.

```js
import * as Sentry from "@sentry/browser";

Sentry.init({
  dsn: "https://public-key@o0.ingest.sentry.io/0",
  integrations: [Sentry.replayIntegration()],
  replaysSessionSampleRate: 0.1,
  replaysOnErrorSampleRate: 1.0,
});
```

## 23: What does replaysSessionSampleRate do?

It sets the chance, from 0 to 1, that the SDK records a replay for any session. A value of `0.1` records about one in ten sessions. A session is recorded in full from the start, so you pay for storage only on the sessions you keep.

## 24: What does replaysOnErrorSampleRate do?

It sets the chance that the SDK keeps a replay when an error happens in a session that was not chosen by the session sample rate. Setting it to `1.0` means every session with an error gets a replay, which is useful for debugging. The SDK keeps a short buffer of recent activity so the replay includes what happened before the error.

## 25: Why does session replay mask text by default?

Session replay can capture text and form input, which may include passwords, addresses or card numbers. The Sentry replay integration masks text and inputs by default so personal data does not leave the browser. You can change masking options, but you should keep the safe defaults unless you have a clear reason.

## 26: What is performance monitoring in the browser?

Browser performance monitoring measures how long it takes for a page to load and respond. It records page loads, navigations, route changes, user interactions and the requests the page makes. These timings help you find slow pages and slow API calls from the user's point of view.

## 27: What does browserTracingIntegration() do?

It is the Sentry integration that creates performance spans in the browser. It records page loads and navigations automatically, and it instruments `fetch` and XHR calls so you can see how long each request took. You add it to the `integrations` array in `Sentry.init`.

```js
Sentry.init({
  dsn: "https://public-key@o0.ingest.sentry.io/0",
  integrations: [Sentry.browserTracingIntegration()],
  tracesSampleRate: 0.2,
});
```

## 28: What is a span?

A span is a timed operation inside a trace, such as a page load, an API call or a function that renders a list. Spans have a start time, an end time, a name and optional attributes. Spans that share a trace ID form a tree that shows how one user action flowed through the app.

## 29: What is a trace?

A trace is the full set of spans for one operation, such as a page load or a click that starts several requests. It is a tree of spans, and all spans in the tree share a trace ID. Sentry shows traces as waterfalls so you can see which step took the most time.

## 30: What does tracesSampleRate do?

It sets the fraction of transactions, from 0 to 1, that the SDK sends to Sentry. A value of `0.2` keeps about 20 percent. Lower values reduce cost and data volume, and higher values give you more detail. Set it to `1.0` only while testing.

## 31: What is a transaction in Sentry performance monitoring?

A transaction is the root span of a trace in Sentry, such as a page load or a navigation. The Sentry performance UI groups spans under the transaction name, so `/checkout` or `pageload /products/:id` appear as separate entries. Child spans hold the work done inside that page load or navigation.

## 32: What are Core Web Vitals?

Core Web Vitals are three metrics that Google uses to judge user experience: Largest Contentful Paint (LCP) for loading, Interaction to Next Paint (INP) for responsiveness, and Cumulative Layout Shift (CLS) for visual stability. Good scores help pages rank well and keep users happy. Each metric has a "good", "needs improvement" and "poor" range.

## 33: What is the web-vitals library?

`web-vitals` is a small JavaScript library from the Chrome team that measures Core Web Vitals and some other metrics in the browser. It uses standard browser APIs such as `PerformanceObserver`. It handles tricky cases you would otherwise have to code yourself, such as metrics that change over time and pages restored from the back forward cache.

## 34: How do you measure LCP with the web-vitals library?

Import `onLCP` from `web-vitals` and pass a callback. The callback runs when the metric is ready to report, and the value arrives in milliseconds. The callback gets an object with `name`, `value`, `rating`, `delta` and `id`.

```js
import { onLCP } from "web-vitals";

onLCP((metric) => {
  console.log(metric.name, metric.value, metric.rating);
});
```

## 35: What are the metric functions in the web-vitals library?

The main functions are `onCLS`, `onFCP`, `onINP`, `onLCP` and `onTTFB`. Each takes a callback and reports a metric when it is ready. You will not find `onFID` in current versions, because INP replaced First Input Delay as the responsiveness metric.

## 36: What does the rating field mean in web-vitals results?

The `rating` is `good`, `needs-improvement` or `poor`, based on thresholds that Google publishes for each metric. It saves you from keeping your own threshold table. Your dashboard can use the rating to show what share of users have a good experience.

## 37: How do you send web-vitals data to an analytics endpoint?

Send the metric object with `navigator.sendBeacon()` or with `fetch` using `keepalive: true`. Both let the request finish even if the user closes the tab. Do not use a plain `fetch` in an unload handler, because the browser may cancel it.

```js
import { onINP } from "web-vitals";

function sendToAnalytics(metric) {
  const body = JSON.stringify({
    name: metric.name,
    value: metric.value,
    id: metric.id,
  });
  navigator.sendBeacon("/analytics", body);
}

onINP(sendToAnalytics);
```

## 38: What is LCP?

Largest Contentful Paint measures how long it takes for the largest visible image, video or block of text in the viewport to render. It is a good proxy for when the main content appears. A good LCP is 2.5 seconds or less at the 75th percentile of page loads.

## 39: What is INP?

Interaction to Next Paint measures how quickly the page responds to user interactions such as clicks, taps and key presses. It reports the slowest interaction, or close to it, across the visit. INP replaced First Input Delay as a Core Web Vital in 2024. A good INP is 200 milliseconds or less.

## 40: What is CLS?

Cumulative Layout Shift measures how much visible content moves around unexpectedly while the page loads. Each shift is scored by how far and how much of the screen moved, and the page score is based on the largest group of shifts. A good CLS is 0.1 or less.

## 41: What is TTFB?

Time to First Byte is the time between the user starting a navigation and the first byte of the response arriving. It is affected by server speed, redirects and network distance. A high TTFB often means the problem is on the server or in the CDN, not in front-end code.

## 42: What is the Performance API?

The Performance API is a set of browser interfaces that report timing data, such as `performance.now()`, navigation timing, resource timing and paint timing. You can read these values directly, or observe them with `PerformanceObserver`. Libraries like `web-vitals` and the Sentry SDK are built on these APIs.

## 43: What is a PerformanceObserver?

A `PerformanceObserver` is an object that calls a callback when the browser produces new performance entries of the types you ask for. It can also deliver entries recorded before the observer was created when you pass `buffered: true`. Use it to watch long tasks, layout shifts or resource loads.

```js
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log("long task", entry.duration);
  }
});

observer.observe({ type: "longtask", buffered: true });
```

## 44: What is a long task?

A long task is any main thread work that takes more than 50 milliseconds without a break. Long tasks block input and make the page feel slow. The browser exposes them with the `longtask` entry type, and the Long Animation Frames API gives more detail about the scripts involved.

## 45: What is an error boundary in React?

An error boundary is a React component that catches errors thrown while rendering its child components. It shows a fallback UI instead of unmounting the whole tree. Sentry's React SDK provides `Sentry.ErrorBoundary` so these render errors are reported to Sentry automatically.

```jsx
import * as Sentry from "@sentry/react";

export default function App() {
  return (
    <Sentry.ErrorBoundary fallback={<p>Something went wrong.</p>}>
      <Dashboard />
    </Sentry.ErrorBoundary>
  );
}
```

## 46: What is a source map upload?

A source map upload is the step where your build sends the map files for a release to Sentry. Sentry then uses the release name to match each map with the minified files that reached users. Without the upload, production stack traces stay minified.

## 47: What is sentry-cli?

`sentry-cli` is Sentry's command line tool. You can use it to upload source maps, create releases and tag deploys from a CI pipeline. It needs an auth token, the organization and project slugs, and a release name that matches the one set in your app.

## 48: What is the difference between a Sentry DSN and an auth token?

The DSN lets the browser send events to one project, so it is public. An auth token gives full API access, such as uploading source maps or reading issues, so it must stay secret. Keep auth tokens in CI secrets and never put them in client code.

## 49: What is the Sentry error grouping feature?

Sentry groups events into issues using a fingerprint, which is based by default on the stack trace and the error type. Events with the same fingerprint appear as one issue with a count. You can change grouping when the default is too broad or too narrow by calling `Sentry.getCurrentScope().setFingerprint([...])` or by setting `event.fingerprint` inside `beforeSend`.

## 50: What is a common first step after installing a front-end monitoring tool?

Trigger a test error on a staging build and check that it shows up with the right release, environment and a readable stack trace. Then check that source maps work and that the breadcrumbs make sense. Verifying these steps early prevents surprises when real errors start arriving.

# Moderate Questions (51-100)

## 51: How do source maps get matched to errors in Sentry?

Sentry matches an event to source maps using the release name and the URL of the script in the stack frame. The SDK sends the release with each event. Uploaded files are stored under a URL path such as `~/static/js/main.js`, where `~` stands for the site root, so the uploaded path must match the path the browser requests. A mismatch here is a common reason stack traces stay minified.

## 52: What is @sentry/vite-plugin?

It is a Vite plugin from Sentry that uploads source maps and creates releases during the build. You give it the org, project and auth token, and it handles the upload after the bundle is written. It can also delete the map files after upload so they are not served publicly.

```js
// vite.config.js
import { defineConfig } from "vite";
import { sentryVitePlugin } from "@sentry/vite-plugin";

export default defineConfig({
  build: { sourcemap: true },
  plugins: [
    sentryVitePlugin({
      org: "my-org",
      project: "my-app",
      authToken: process.env.SENTRY_AUTH_TOKEN,
      release: { name: process.env.RELEASE_SHA },
      sourcemaps: { filesToDeleteAfterUpload: ["./dist/**/*.map"] },
    }),
  ],
});
```

## 53: What is @sentry/webpack-plugin?

It is the webpack equivalent of the Vite plugin. It uploads source maps, sets the release and can remove map files after the upload. Like the Vite plugin, it takes the org, project and auth token, and it is usually added to the plugins array in `webpack.config.js`.

## 54: Why should the release name be the same in the app and in the upload?

Sentry links an error to source maps only when the release string matches exactly. If the SDK reports `release: 'my-app@1.4.2'` but you uploaded maps as `my-app@1.4.3`, the stack traces stay minified. Build tools usually read the same environment variable, such as the commit SHA, so the two values stay in sync.

## 55: How do you check that a source map upload worked?

Trigger an error from the deployed build, then open the issue in Sentry and look at the stack trace. If the trace shows original file names and line numbers, the upload worked. You can also list the artifacts for a release in the Sentry UI or with `sentry-cli releases files <release> list`.

## 56: What is sentry-cli sourcemaps inject?

It adds debug IDs to your JavaScript and source map files before upload. A debug ID is a unique identifier that links a bundle to its map, which helps when the same file name appears in several releases. Modern build plugins usually run this step for you.

## 57: What is beforeSend in Sentry?

`beforeSend` is a function you pass to `Sentry.init`. It runs on every error event right before the SDK sends it. Return the event to send it, or return `null` to drop it. Use it to remove sensitive fields, skip known noise, or add extra data.

```js
Sentry.init({
  dsn: "https://public-key@o0.ingest.sentry.io/0",
  beforeSend(event, hint) {
    const error = hint.originalException;
    if (
      error instanceof Error &&
      error.message ===
        "ResizeObserver loop completed with undelivered notifications."
    ) {
      return null;
    }
    return event;
  },
});
```

## 58: What is beforeSendTransaction?

It is the same kind of hook for performance transactions. It runs before a transaction is sent, so you can drop slow or noisy transactions, or remove URL query strings that contain private values. Returning `null` drops the transaction.

## 59: What does ignoreErrors do?

It takes a list of strings or regular expressions. Any error whose message matches an entry is dropped before it is sent. This is a quick way to filter out browser extension errors or third-party script noise that you cannot fix.

## 60: What do allowUrls and denyUrls do?

They filter errors by the file where the error came from. `allowUrls` keeps only errors from matching script URLs, and `denyUrls` drops errors from matching URLs. Both help you ignore errors from browser extensions or third-party widgets, though they can also hide real errors if the patterns are too broad.

## 61: How do you add a custom tag to every event?

Set it on the global scope with `Sentry.setTag()`. Tags set on the global scope apply to all later events until you change them. Use `Sentry.withScope()` when you want a tag only for one block of code.

```js
Sentry.setTag("region", "eu-west");

Sentry.withScope((scope) => {
  scope.setTag("checkout_step", "payment");
  Sentry.captureException(new Error("Card declined"));
});
```

## 62: What is Sentry.setContext() used for?

It adds a named block of structured data to events, such as the cart or the device info. Unlike tags, contexts are not indexed for search. They are shown on the event page, which makes them good for detailed data that helps debug one error.

## 63: How do you group errors from a third-party script?

Put the script's errors in their own tag or context, then use `beforeSend` to drop them or change their fingerprint. If the script is a known source, `denyUrls` or `ignoreErrors` can filter them out. Sentry issue alerts can also be scoped to exclude the tag.

## 64: What is the difference between captureException and captureMessage?

`captureException` takes an error object and records its type, message and stack trace. `captureMessage` takes a plain string and records it as a message event with a severity level. Use exceptions for real failures and messages for events that are not errors, such as an unusual state you want to track.

## 65: What is the level option in Sentry events?

It sets the severity of an event, such as `fatal`, `error`, `warning`, `info` or `debug`. The default for an exception is `error`. You can pass a level to `captureMessage` or set it on the scope to make a report more or less urgent in your alert rules.

## 66: How do you add a user feedback widget with Sentry?

Use the `feedbackIntegration()` from `@sentry/browser` and add it to `integrations`. It renders a button that opens a form, and the submitted message is linked to the current replay and issue. This helps you learn what the user was doing when something went wrong.

## 67: What is a Sentry alert rule?

An alert rule tells Sentry to notify you when a condition happens, such as a new issue appearing, an issue spiking past a threshold, or a metric crossing a limit. Rules can filter by environment, release or tag. Good rules reduce noise, because too many alerts train people to ignore them.

## 68: How do you find a regression after a release?

Compare the error and performance data of the new release with the previous one. Sentry's release health and issue views show which issues first appeared in the release and how many users they affected. Use the release tag and the first-seen timestamp to confirm the regression.

## 69: What is release health in Sentry?

Release health tracks sessions for each release, including the crash-free session rate and the crash-free user rate. The SDK sends session data automatically in browser apps, so you can see whether a release is more stable than the last one. It helps decide whether to roll back a deploy.

## 70: How does Sentry handle errors from cross-origin scripts?

Browsers hide details of errors from scripts served from another origin unless the script sends CORS headers and the tag has `crossorigin="anonymous"`. Without those, Sentry sees only a generic `Script error.` message. Add the `crossorigin` attribute to script tags on your CDN and make sure the CDN returns `Access-Control-Allow-Origin`.

## 71: What is tracePropagationTargets?

It is a list of URLs or regular expressions that tell the SDK which outgoing requests should receive tracing headers, such as `sentry-trace` and `baggage`. Only add your own API domains. Sending these headers to third-party domains can fail CORS checks and leak internal trace data.

```js
Sentry.init({
  dsn: "https://public-key@o0.ingest.sentry.io/0",
  integrations: [Sentry.browserTracingIntegration()],
  tracePropagationTargets: ["localhost", /^https:\/\/api\.example\.com\//],
});
```

## 72: How do distributed traces connect the browser to the backend?

The browser SDK adds tracing headers to API requests. The backend SDK reads those headers and continues the same trace, so the database and service spans appear under the browser's request span. This gives one waterfall from a click to the database query.

## 73: What is Sentry.startSpan()?

It creates a custom span around a block of code and ends it when the block finishes. It is useful for timing work that the automatic instrumentation does not see, such as rendering a large chart or parsing a file. The span becomes a child of the active span.

```js
const report = await Sentry.startSpan(
  { name: "build-report", op: "ui.render" },
  async () => buildReport(rows),
);
```

## 74: What is the difference between startSpan and startInactiveSpan?

`startSpan` ends the span automatically when your callback returns or its promise resolves. `startInactiveSpan` returns a span object that you end yourself with `span.end()`. Use the inactive form when the work spans several functions or event handlers.

## 75: What is an operation name (op) in a span?

The `op` is a category string that describes the type of work, such as `pageload`, `navigation`, `http.client` or `ui.click`. Sentry uses it to group spans in the UI and to build summaries. Keep ops consistent across your app so dashboards stay useful.

## 76: What does browserTracingIntegration do with route changes in a single-page app?

It creates a navigation transaction when the router changes the URL, using the History API. For React Router, Vue Router or other routers, you can add the router-specific instrumentation so the span name uses the route pattern, such as `/products/:id`, instead of each raw URL. This keeps transaction names grouped.

## 77: Why should you avoid high-cardinality transaction names?

If every product URL becomes a separate transaction name, such as `/products/1001` and `/products/1002`, your dashboards get huge and the data is hard to read. Use route patterns instead of raw URLs. When a router does not give you patterns, you can normalize names yourself in `beforeSendTransaction`.

## 78: What does tracesSampler do?

It is a function that gets a context about each trace and returns a sample rate from 0 to 1, or `true` or `false`. You can use it to keep all checkout traces and only a small share of the rest. It replaces `tracesSampleRate` when you pass it, and it can read the transaction name and the parent sampling decision.

```js
Sentry.init({
  dsn: "https://public-key@o0.ingest.sentry.io/0",
  integrations: [Sentry.browserTracingIntegration()],
  tracesSampler: ({ name }) => {
    if (name.startsWith("/checkout")) return 1.0;
    return 0.05;
  },
});
```

## 79: What is the difference between head-based and tail-based sampling?

Head-based sampling decides at the start of a trace whether to keep it, so it is cheap but cannot know if the trace will be slow or fail. Tail-based sampling waits until the trace finishes, then keeps the interesting ones, such as errors or slow requests. Most browser SDKs use head-based sampling, and tail-based sampling is usually done in a collector.

## 80: What is sampleRate in Sentry.init?

It sets the fraction of error events the SDK sends, from 0 to 1. It is separate from `tracesSampleRate`, which controls performance data. Lowering `sampleRate` reduces error volume, but it can hide rare failures, so use it carefully for high-traffic apps.

## 81: How do you test your Sentry setup without sending real data?

Use a staging DSN or a separate Sentry project for development, and set `environment` so the data is marked. You can also use `enabled: false` in local builds, or wrap `init` in a condition that checks the build mode. Test with a forced error button that is only shown in staging.

## 82: What is the enabled option in Sentry.init?

It turns the SDK on or off. If it is `false`, the SDK still loads but does not send events. Developers often use it to disable reporting in local builds so that test noise does not reach the dashboard.

## 83: How do you limit the size of breadcrumbs?

Use the `maxBreadcrumbs` option in `Sentry.init`. The default keeps the most recent 100 entries, and older ones are dropped. Lower the value if events are too large, and check that the breadcrumbs you need are still kept.

## 84: How do you filter breadcrumbs?

Use `beforeBreadcrumb` in `Sentry.init`. It runs before each breadcrumb is stored and can return `null` to drop it. Use it to remove breadcrumbs that include tokens in URLs or large request bodies.

```js
Sentry.init({
  dsn: "https://public-key@o0.ingest.sentry.io/0",
  beforeBreadcrumb(breadcrumb) {
    if (
      breadcrumb.category === "fetch" &&
      breadcrumb.data?.url?.includes("token=")
    ) {
      return null;
    }
    return breadcrumb;
  },
});
```

## 85: How do you record an error from a Promise that you do not await?

Attach a `.catch()` and call `Sentry.captureException()` inside it. Without a handler, the browser reports an `unhandledrejection`, and the SDK captures it, but the error may have less context. Adding your own catch lets you attach tags and extra data.

## 86: What is the Sentry.ErrorBoundary beforeCapture prop?

It is a callback on the React error boundary that runs before the error is captured. You can use it to add tags or context about the component tree. It helps you tell which screen or feature a render error came from.

## 87: How do you use Sentry with React Router?

Sentry ships router-specific tracing integrations in `@sentry/react`, such as `reactRouterV6BrowserTracingIntegration`. You pass it the hooks and helpers from your router version, which lets Sentry turn route changes into named transactions. The exact function names depend on the router version, so check the Sentry React docs for your router before copying code.

## 88: What is an uncaught error vs a console error in Sentry?

An uncaught error is an exception that reached the global handler. A console error is a `console.error` call, which the SDK can record as a breadcrumb or as an event if you enable console capture. Console errors are not always real failures, so many teams keep them as breadcrumbs only.

## 89: How do you check that your performance data is representative?

Compare sampled counts with real traffic numbers from your analytics tool. Check that the sample covers all device types, networks and countries you serve. If a segment is missing, adjust `tracesSampler` so that segment is kept.

## 90: What is the difference between lab data and field data for performance?

Lab data comes from controlled tests, such as Lighthouse on a fixed device and network. Field data, also called RUM data, comes from real users on their own devices. Field data is what Google uses for ranking, and it shows the variation that lab tests miss.

## 91: What is the CrUX dataset?

The Chrome User Experience Report (CrUX) is a public dataset of field performance data from opted-in Chrome users. It covers many origins and is updated monthly. Use it to compare your site with real-world figures, but use your own RUM data for detailed debugging.

## 92: How do you use the 75th percentile for web performance?

Core Web Vitals are judged at the 75th percentile, which means 75 percent of page views must meet the threshold. Averages hide slow experiences, so percentiles show the bad end of the distribution. Your dashboard should show p75 for each metric, grouped by page or device.

## 93: How do you track a metric by page or device type?

Add tags to the metric event, such as `page_type`, `device` and `connection`. Use the `navigator.connection` API carefully, because support varies by browser. Then filter the dashboard by those tags to find where the slow pages are.

## 94: What is the navigationType field in web-vitals?

It tells you how the page was reached, such as `navigate`, `reload`, `back-forward` or `prerender`. Metrics from back-forward navigations can look different, because the page was restored from cache. Use this field to avoid mixing those numbers with normal loads.

## 95: How do you avoid sending too much data from RUM?

Send only the metrics you need, sample the page views, and batch events where possible. Do not send raw DOM content or full URLs with private data. Use a single beacon per page view with the metrics collected during the visit, instead of one request per event.

## 96: How do you add Sentry to a server-rendered React app?

Initialize Sentry on both the server and the client, using the framework's integration package if one exists. The client sends browser errors and replays, and the server sends render and request errors. Use the same release value on both sides so a single deploy is easy to trace.

## 97: What is the Sentry loader script?

The loader script is a small snippet that Sentry generates and that you add to the page with a `<script>` tag. It loads the SDK from Sentry's CDN and calls `init` with your DSN settings. It is useful when you cannot bundle the SDK, but a bundled install gives you more control over versions and tree shaking.

## 98: How does the Sentry SDK affect page performance?

The SDK adds some CPU and network work, such as recording replays, capturing breadcrumbs and sending events. Keep it in the main bundle small by using lazy loading or the loader script where it fits. Measure the impact with RUM data before and after you add features like replay.

## 99: What is a long-running session replay cost?

Each replay stores DOM snapshots and events, so long sessions use more storage and quota. Replays have a maximum length, and the SDK stops recording after it. Use `replaysSessionSampleRate` for a small baseline and `replaysOnErrorSampleRate` for the sessions that matter most.

## 100: How do you debug a missing performance transaction?

Check that `browserTracingIntegration` is in `integrations`, that the sample rate is above zero for the page, and that `beforeSendTransaction` does not drop it. Look at the network tab for the `sentry-trace` header on API calls. Also check that the ad blocker or the content security policy does not block the Sentry ingest URL.

# Advanced Questions (101-150)

## 101: How would you design a front-end observability pipeline for a large app with many teams?

Start with a shared SDK wrapper that sets the DSN, release, environment and default tags, so every team sends the same shape of data. Route errors to per-team Sentry projects, and keep one shared release naming scheme. Add a sampling policy, a PII policy and a review process for new custom metrics, so data quality stays consistent as the number of teams grows.

## 102: How do you keep the SDK wrapper consistent across teams?

Publish an internal package that calls `Sentry.init` with agreed defaults, and let teams pass only what differs. Lock the version in the shared package so updates happen in one place. Write tests that check the default options, such as `sendDefaultPii` and masking, so a bad change is caught before release.

## 103: How does the release value get set in a CI pipeline?

Set the release from the commit SHA or a version from the build, and expose it to both the build tool and the app at build time. The bundler injects it as a constant, and the source map upload uses the same value. Doing both from one variable avoids the mismatch that breaks stack traces.

## 104: How do you handle source maps for a micro-frontend setup?

Each micro-frontend has its own bundle, so each one must upload its own source maps under its own release, or under one release with paths for each app. Make sure the URL prefix matches the path each app is deployed under. Otherwise a stack trace from one app may point to a file that was served from a different path.

## 105: How do you keep source maps secure in production?

Generate maps with `hidden-source-map` or `sourcemap: 'hidden'`, upload them to Sentry in CI, and delete them from the public output. Lock the upload token to the CI secret store and rotate it on a schedule. Keep a copy of the map files in your artifact store in case you need to reprocess an old release.

## 106: How do you handle minified errors from a third-party CDN script?

The browser hides details unless the script has CORS headers and `crossorigin="anonymous"`. Fixing the CDN headers is the right fix. If you cannot change the CDN, wrap calls into the script in a try and catch, and report the error yourself with the names of the calls you made, so the event still has context.

## 107: How does Sentry's error grouping work for minified code with no source maps?

Without source maps, the stack trace refers to minified function names and columns. Grouping uses those values, so different real bugs can be merged, or one bug can split into many issues after each build. Source maps give grouping stable names, which is one more reason to upload them for every release.

## 108: What is the cost of session replay on the page?

Replay records DOM mutations, mouse movement and input, and it packs these into events that the SDK sends in batches. This adds CPU work during interaction and network traffic. Measure INP and long tasks before and after you turn replay on for a percentage of users, and adjust the sample rates if the cost is too high.

## 109: How does session replay handle the Shadow DOM and iframes?

The replay integration can record the Shadow DOM, but it only captures iframes that are on the same origin and that load the SDK. Cross-origin iframes appear as blank boxes. Test the components you care about in a staging build, because some third-party widgets use canvas or custom rendering that replay cannot reproduce.

## 110: What is the replay blockSelector option, and when would you use it?

`blockSelector` is a CSS selector for elements that the replay should replace with a placeholder, so their content is never recorded. You use it for sensitive widgets such as card forms, payment iframes and internal dashboards. Pair it with `maskAllInputs` and `maskAllText` for defense in depth.

```js
import * as Sentry from "@sentry/browser";

Sentry.init({
  dsn: "https://public-key@o0.ingest.sentry.io/0",
  integrations: [
    Sentry.replayIntegration({
      maskAllText: true,
      maskAllInputs: true,
      blockSelector: "[data-sensitive], .payment-form",
    }),
  ],
  replaysSessionSampleRate: 0.05,
  replaysOnErrorSampleRate: 1.0,
});
```

## 111: What is the replay unmask and unblock option, and why be careful with it?

These options let you show specific text or media that masking would normally hide, such as a product name in a table. Each exception is a risk, because text you unmask may include private data later. Limit the exceptions to elements that never carry personal data, and review them when the page changes.

## 112: How do you handle replay data privacy with regulations such as GDPR?

Mask text and inputs by default, keep `sendDefaultPii` off, and document what the replay captures in your privacy notice. Honor user consent before starting replay for users in regions that require it, and delete replays when a user asks for it through your data subject request process. Check the legal basis with your legal team, because the SDK does not decide this for you.

## 113: How do you start replay only after the user consents?

Initialize the SDK without `replayIntegration()`, then add it after consent with `Sentry.addIntegration(Sentry.replayIntegration())`. Keep the replay sample rates at zero until the user agrees, so nothing is recorded in the meantime. Test that no replay data is sent before consent.

## 114: What is sendDefaultPii and why is it off by default?

When it is `true`, the SDK adds default personal data, such as the IP address and request headers for some integrations, to events. Sentry keeps the default off so that personal data is not collected without a decision. Turn it on only when your privacy review allows the data, and pair it with server-side scrubbing rules.

## 115: How do you scrub sensitive data from URLs in events?

Use `beforeSend` and `beforeSendTransaction` to remove query parameters such as `token`, `email` or `code` from `event.request.url` and transaction names. Also set server-side data scrubbing in the Sentry project settings, because client code can miss fields. Test both with sample events that contain fake tokens.

## 116: How do you scrub custom data before it leaves the browser?

Write a function that walks the event object and replaces values whose keys match a list, such as `password`, `ssn` or `authorization`. Run it in `beforeSend`, so it applies to all error events. Keep the list in one shared module, and cover it with unit tests.

## 117: How do you measure the impact of observability code on INP?

Use the `web-vitals` library's `onINP` with the `attribution` build to see the element and phase that made interactions slow. Compare INP for users with and without the feature flag that turns on the extra instrumentation. If INP rises, move work out of the click handler or defer it with `requestIdleCallback` or `setTimeout`.

## 118: What is the attribution build of web-vitals?

It is a separate import path, such as `web-vitals/attribution`, that adds more detail to each metric. For LCP it names the element, for INP it names the event target and phases, and for CLS it lists the shifting elements. The extra data helps you find the cause of a poor score, but the attribution build is larger, so import it only where you need it.

## 119: How do you choose between reportAllChanges and the default behavior in web-vitals?

By default, each metric callback runs once, when the value is ready to report, usually when the page is hidden. With `reportAllChanges: true`, the callback runs every time the value changes. Use the all-changes option only when you need a live graph, because it sends more data.

## 120: How does web-vitals handle back-forward cache restores?

When a page is restored from the back-forward cache, the browser does not reload it, so load metrics are not recorded again. The library reports a fresh value with `navigationType` set to `back-forward-cache` or the matching value. Count these separately, because the timing reflects the restore, not a normal page load.

## 121: Why can the same page show different INP values in different analytics tools?

Tools can define INP differently. Some report the slowest interaction, others skip outliers on pages with many interactions, and some sample interactions. They may also use different thresholds and time windows. Agree on one definition and label the chart with it, so the numbers can be compared across teams.

## 122: How do OpenTelemetry concepts map to browser code?

OpenTelemetry uses a tracer provider to create tracers, which create spans. A span processor sends finished spans to an exporter. In the browser you set these up with `WebTracerProvider`, a `BatchSpanProcessor` and an OTLP exporter, then register instrumentation for `fetch` and document load.

## 123: How do you set up OpenTelemetry tracing in a browser app?

Create a `WebTracerProvider` with a batch span processor and an OTLP HTTP exporter, then call `register` with a zone context manager so spans follow async code. Register the fetch and document-load instrumentations. The browser then creates spans for page loads and fetch calls and sends them to your collector.

```js
// npm install @opentelemetry/sdk-trace-web @opentelemetry/exporter-trace-otlp-http
// npm install @opentelemetry/context-zone @opentelemetry/instrumentation
// npm install @opentelemetry/instrumentation-fetch @opentelemetry/instrumentation-document-load
import {
  WebTracerProvider,
  BatchSpanProcessor,
} from "@opentelemetry/sdk-trace-web";
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-http";
import { ZoneContextManager } from "@opentelemetry/context-zone";
import { registerInstrumentations } from "@opentelemetry/instrumentation";
import { FetchInstrumentation } from "@opentelemetry/instrumentation-fetch";
import { DocumentLoadInstrumentation } from "@opentelemetry/instrumentation-document-load";

const provider = new WebTracerProvider({
  spanProcessors: [
    new BatchSpanProcessor(
      new OTLPTraceExporter({ url: "https://otel.example.com/v1/traces" }),
    ),
  ],
});

provider.register({ contextManager: new ZoneContextManager() });

registerInstrumentations({
  instrumentations: [
    new FetchInstrumentation(),
    new DocumentLoadInstrumentation(),
  ],
});
```

## 124: Why does the OpenTelemetry browser setup need a context manager?

A context manager keeps track of the active span across asynchronous code, such as promises and timers. Without one, spans created inside a callback may lose their parent, and the trace tree breaks. The zone-based context manager patches async APIs in the browser to carry the context along.

## 125: Where should the OTLP exporter send browser traces?

Do not send browser traces straight to a private backend without thinking it through. Browsers cannot hold secrets, so the endpoint is public. Put an OpenTelemetry Collector or a gateway in front of your backend. It can check origins, drop unwanted fields and apply rate limits.

## 126: How do you connect a browser trace to a backend trace in OpenTelemetry?

The `fetch` instrumentation adds the W3C `traceparent` header to outgoing requests when the URL matches your propagation rules. The backend reads the header and continues the trace. Configure CORS on the API to allow the `traceparent` and `tracestate` request headers, or the browser will block the request.

## 127: What is the W3C Trace Context standard?

W3C Trace Context is a standard that defines the `traceparent` and `tracestate` HTTP headers. The `traceparent` header carries the trace ID, the parent span ID and the sampling flag. Using the standard lets tools from different vendors share one trace.

## 128: How do you choose between the Sentry SDK and OpenTelemetry in the browser?

Sentry gives you a full product with error grouping, replay, alerts and release health, and its SDK already wires up tracing. OpenTelemetry gives you vendor-neutral spans and lets you send the data to any backend that accepts OTLP. Many teams use Sentry for errors and replay, and OpenTelemetry for custom tracing that goes to their own stack.

## 129: Can Sentry and OpenTelemetry run together in one app?

Yes, Sentry's browser SDK can work alongside an OpenTelemetry provider, but you must avoid two providers creating duplicate spans. Read the Sentry docs for the current OpenTelemetry integration before you combine them. Test the trace tree in a staging build to confirm the spans appear once.

## 130: How do you sample traces to control cost in a high-traffic app?

Combine a low base rate in `tracesSampleRate` or `tracesSampler` with a higher rate for important flows such as checkout and login. Set a higher rate for new releases so regressions show up quickly, then lower it once the release is stable. Watch your monthly quota and adjust rates as traffic changes.

## 131: Why does sampling bias matter for RUM?

If the sampling rule keeps more fast sessions than slow ones, your averages look better than reality. Sampling by page or by user segment can also skew results. Use uniform random sampling for baseline metrics, and label the sampled data so dashboards scale counts correctly.

## 132: How do you keep sampled sessions consistent across a user's visit?

Use a sampling decision that is made once per session and stored, for example in `sessionStorage` or a cookie with a random value. Then every page view in the visit follows the same decision, so you can follow a user's journey end to end. Make sure the stored value does not contain personal data.

## 133: What is the difference between replaysSessionSampleRate and replaysOnErrorSampleRate in terms of bias?

The session rate picks sessions at random at the start, so the sample is unbiased. The on-error rate keeps replays only for sessions that had an error, so the replay set is biased toward failures. Count both kinds separately when you calculate error rates from replays.

## 134: How do you reduce the number of duplicate errors from a flaky network?

Group retries under one error by adding a tag such as `retry_count`, and set a fingerprint based on the endpoint and the error code. Use `beforeSend` to drop repeats from the same page within a short time window. Fix the root cause on the backend when possible, because client-side filters only reduce noise.

## 135: How do you handle errors that only happen in one browser?

Filter issues by the browser name and version tags that the SDK adds, then reproduce the issue in that browser version using BrowserStack or a local install. Check the breadcrumbs and replays for the steps before the error. Add a tag for the feature flag or experiment so you can see if the new code path is the cause.

## 136: How do you monitor a single-page app for route-level performance regressions?

Name transactions by route pattern, track navigation spans, and compare p75 durations per route between releases. Set alert rules on the regression, such as a jump of more than 20 percent for a route. Review the slow route's spans to find which request or render step grew.

## 137: How do you handle the performance cost of error boundaries and large re-renders in React?

Use the React Profiler to find slow renders, and combine it with a span that wraps the expensive render. Report the component name as a span attribute so the dashboard shows the cause. Keep error boundaries close to features so one failure does not clear the whole app, and check that the fallback is cheap to render.

## 138: What is the role of the ResizeObserver loop error in Sentry?

This error is raised by the browser when a resize observer callback causes layout changes that trigger another observer pass. It is usually harmless and comes from a third-party or UI library. Many teams add it to `ignoreErrors` after checking that the page still works, so it does not hide real errors.

## 139: How do you measure the impact of a deploy on front-end errors?

Compare the error rate per thousand page views before and after the release, grouped by release and environment. Use the crash-free session rate from release health, and check the top issues that appeared after the deploy. Roll back if a new issue affects a large share of sessions.

## 140: How do you set up a canary release with observability?

Deploy the new build to a small share of users, and tag events with the release and a canary flag. Set alert rules that compare the canary group with the stable group, and watch INP, LCP and error rate. Expand the rollout only when the canary group matches the baseline for an agreed time.

## 141: What are the risks of relying on a single observability vendor?

Vendor changes, price increases and outages can affect your visibility at the worst time. Data formats and dashboards may not move easily to another tool. Keep raw events in your own storage where possible, and use open standards such as OTLP and W3C Trace Context to make a later move easier.

## 142: How would you design a self-hosted alternative for RUM data?

Collect the metrics with `web-vitals` and send them to a small endpoint behind a CDN or a load balancer. Validate the payload, drop fields you do not need, and write it to a column store or time series database. Add dashboards for p75 metrics by page and device, and an alert for a sudden change in the rating mix.

## 143: How do you prevent the observability endpoint from being abused?

Use a rate limit by IP and by the page origin, reject payloads that are too large, and check the origin header against your allowed domains. Keep the ingest endpoint separate from your main API. Sentry and most vendors already do this for their DSNs, so use them when you can.

## 144: What are the main trade-offs of sending data on pagehide or visibilitychange?

Sending on `visibilitychange` with `hidden` is more reliable than `unload`, because mobile browsers may not fire `unload`. It can send duplicate metrics if the page becomes visible again, so use a flag to send each metric once. Use `sendBeacon` so the request survives page exit.

## 145: How do you handle data from users who block analytics requests?

Some users run ad blockers or privacy extensions that block known vendor domains. You can proxy the ingest endpoint through your own domain. Sentry's `tunnel` option does this, so events go to a URL on your site and are forwarded to Sentry on the server. Expect the numbers to be lower than the true traffic, and state that in your reporting.

## 146: How does observability interact with the Content Security Policy?

The CSP must allow the ingest domain in `connect-src`, the script host in `script-src` if you use the loader, and the worker or replay resources the SDK needs. A strict CSP can silently block all events. Test the policy in report-only mode first and check the violation reports.

## 147: What are some pitfalls with lazy-loading the Sentry SDK?

If you load the SDK late, errors that happen during the first render or script evaluation are missed. Use a small inline snippet to catch early errors, then load the rest of the SDK. Test with a slow network, because a late load changes the timing of the first breadcrumbs and page load spans.

## 148: How do you debug a sudden drop in events after a deploy?

Check whether the new build changed the DSN, the release name, or the CSP, and confirm the CDN serves the bundle with the expected headers. Look at the browser console and network tab on a staging build. Check the client-side sampling rates and the quota status in the Sentry project before blaming the front-end code.

## 149: How do you design an alert for a performance regression without many false alarms?

Use the p75 of a metric over a rolling window, and require the change to last for several minutes with enough page views to be meaningful. Compare against the same period last week to account for daily patterns. Start with a few alerts on the most important pages, then add more once the signal is clear.

## 150: How do you debug an error report that has no useful stack trace?

Ask whether the release matches the uploaded source maps, whether the script is served with CORS headers, and whether the error came from a cross-origin file. Then check the event's raw frames for the file URL and column. The answer shows the reasoning: confirm the input, then the upload, then the browser's behavior.
