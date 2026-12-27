# PostHog Interview Questions and Answers

_Last updated: December 11, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target the current PostHog browser SDK (`posthog-js`), its React bindings (`posthog-js/react`) and the Node.js server SDK (`posthog-node`), using the latest `defaults` snapshot the PostHog docs list (`2026-08-30`). Code examples use JavaScript, TypeScript and Next.js where it fits.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is PostHog and what does posthog-js do?](#1-what-is-posthog-and-what-does-posthog-js-do)
- [2: What is the difference between posthog-js and posthog-node?](#2-what-is-the-difference-between-posthog-js-and-posthog-node)
- [3: How do you install and initialize posthog-js in a plain JavaScript app?](#3-how-do-you-install-and-initialize-posthog-js-in-a-plain-javascript-app)
- [4: What is a project API key and is it safe to expose in the browser?](#4-what-is-a-project-api-key-and-is-it-safe-to-expose-in-the-browser)
- [5: What does the api_host option do?](#5-what-does-the-api_host-option-do)
- [6: What is ui_host and when do you set it?](#6-what-is-ui_host-and-when-do-you-set-it)
- [7: What does the defaults option do in posthog.init?](#7-what-does-the-defaults-option-do-in-posthoginit)
- [8: How do you capture a custom event with posthog.capture?](#8-how-do-you-capture-a-custom-event-with-posthogcapture)
- [9: What properties can you attach to an event and what are reserved property names?](#9-what-properties-can-you-attach-to-an-event-and-what-are-reserved-property-names)
- [10: What does autocapture record by default?](#10-what-does-autocapture-record-by-default)
- [11: How do you turn autocapture off or limit it to certain elements?](#11-how-do-you-turn-autocapture-off-or-limit-it-to-certain-elements)
- [12: What is a pageview event and how is it captured by default?](#12-what-is-a-pageview-event-and-how-is-it-captured-by-default)
- [13: What is the $pageleave event?](#13-what-is-the-pageleave-event)
- [14: How does posthog.identify work and what is a distinct ID?](#14-how-does-posthogidentify-work-and-what-is-a-distinct-id)
- [15: What is an anonymous user in PostHog and when does it become identified?](#15-what-is-an-anonymous-user-in-posthog-and-when-does-it-become-identified)
- [16: What does posthog.reset do?](#16-what-does-posthogreset-do)
- [17: What is posthog.alias used for?](#17-what-is-posthogalias-used-for)
- [18: What are person properties and how do you set them?](#18-what-are-person-properties-and-how-do-you-set-them)
- [19: What are group analytics and how do you call posthog.group?](#19-what-are-group-analytics-and-how-do-you-call-posthoggroup)
- [20: What is the difference between posthog.register and posthog.register_once?](#20-what-is-the-difference-between-posthogregister-and-posthogregister_once)
- [21: What are super properties and when are they sent?](#21-what-are-super-properties-and-when-are-they-sent)
- [22: What does the person_profiles option control?](#22-what-does-the-person_profiles-option-control)
- [23: How do you check a feature flag on the client with isFeatureEnabled?](#23-how-do-you-check-a-feature-flag-on-the-client-with-isfeatureenabled)
- [24: How does getFeatureFlag differ from isFeatureEnabled?](#24-how-does-getfeatureflag-differ-from-isfeatureenabled)
- [25: What is a feature flag payload and how do you read it?](#25-what-is-a-feature-flag-payload-and-how-do-you-read-it)
- [26: What is PostHogProvider in posthog-js/react?](#26-what-is-posthogprovider-in-posthog-jsreact)
- [27: How do you use the usePostHog hook?](#27-how-do-you-use-the-useposthog-hook)
- [28: What is session replay and how do you turn it on?](#28-what-is-session-replay-and-how-do-you-turn-it-on)
- [29: What is the difference between masking and blocking in session replay?](#29-what-is-the-difference-between-masking-and-blocking-in-session-replay)
- [30: What are surveys and how do you show one?](#30-what-are-surveys-and-how-do-you-show-one)
- [31: What is an experiment in PostHog?](#31-what-is-an-experiment-in-posthog)
- [32: What is error tracking in PostHog?](#32-what-is-error-tracking-in-posthog)
- [33: How do you report a handled exception with captureException?](#33-how-do-you-report-a-handled-exception-with-captureexception)
- [34: What is the opt-out feature and how do you call opt_out_capturing?](#34-what-is-the-opt-out-feature-and-how-do-you-call-opt_out_capturing)
- [35: What does opt_out_capturing_by_default do?](#35-what-does-opt_out_capturing_by_default-do)
- [36: What is persistence in posthog-js and what are its modes?](#36-what-is-persistence-in-posthog-js-and-what-are-its-modes)
- [37: What is the cookie that posthog-js sets and what does it store?](#37-what-is-the-cookie-that-posthog-js-sets-and-what-does-it-store)
- [38: What does cross_subdomain_cookie do?](#38-what-does-cross_subdomain_cookie-do)
- [39: How do you enable debug logging in posthog-js?](#39-how-do-you-enable-debug-logging-in-posthog-js)
- [40: What are session IDs and how long does a session last?](#40-what-are-session-ids-and-how-long-does-a-session-last)
- [41: What is the difference between events and person profiles?](#41-what-is-the-difference-between-events-and-person-profiles)
- [42: What is the PostHog cloud region choice and what is the EU host?](#42-what-is-the-posthog-cloud-region-choice-and-what-is-the-eu-host)
- [43: How do you send an event from a Node.js server with posthog-node?](#43-how-do-you-send-an-event-from-a-nodejs-server-with-posthog-node)
- [44: Why must you call shutdown or flush in serverless functions?](#44-why-must-you-call-shutdown-or-flush-in-serverless-functions)
- [45: What is a reverse proxy for PostHog and why use one?](#45-what-is-a-reverse-proxy-for-posthog-and-why-use-one)
- [46: How do you set up PostHog in Next.js with instrumentation-client.ts?](#46-how-do-you-set-up-posthog-in-nextjs-with-instrumentation-clientts)
- [47: What does the NEXT_PUBLIC_ prefix do for PostHog env vars?](#47-what-does-the-next_public_-prefix-do-for-posthog-env-vars)
- [48: What is a distinct ID and how is it generated for anonymous visitors?](#48-what-is-a-distinct-id-and-how-is-it-generated-for-anonymous-visitors)
- [49: How do you verify events are arriving in PostHog?](#49-how-do-you-verify-events-are-arriving-in-posthog)
- [50: What is the first thing to check when PostHog events do not show up?](#50-what-is-the-first-thing-to-check-when-posthog-events-do-not-show-up)

### Moderate Questions (51-100)

- [51: How do you track pageviews in a single page app with capture_pageview set to history_change?](#51-how-do-you-track-pageviews-in-a-single-page-app-with-capture_pageview-set-to-history_change)
- [52: What does capture_pageview set to false do and how do you capture pageviews manually?](#52-what-does-capture_pageview-set-to-false-do-and-how-do-you-capture-pageviews-manually)
- [53: How does the defaults option affect capture_pageview in newer snapshots?](#53-how-does-the-defaults-option-affect-capture_pageview-in-newer-snapshots)
- [54: How do you track pageviews in Next.js App Router?](#54-how-do-you-track-pageviews-in-nextjs-app-router)
- [55: How do you track pageviews in React Router?](#55-how-do-you-track-pageviews-in-react-router)
- [56: How do you pass event properties from a component through PostHogProvider?](#56-how-do-you-pass-event-properties-from-a-component-through-posthogprovider)
- [57: How do you exclude an element from autocapture with ph-no-capture?](#57-how-do-you-exclude-an-element-from-autocapture-with-ph-no-capture)
- [58: How do you mask sensitive text in session replay?](#58-how-do-you-mask-sensitive-text-in-session-replay)
- [59: What does mask_all_text do and when should you use it?](#59-what-does-mask_all_text-do-and-when-should-you-use-it)
- [60: How does identify merge anonymous events with the identified person?](#60-how-does-identify-merge-anonymous-events-with-the-identified-person)
- [61: When should you call alias, and when does identify suffice?](#61-when-should-you-call-alias-and-when-does-identify-suffice)
- [62: How do you implement logout correctly with reset?](#62-how-do-you-implement-logout-correctly-with-reset)
- [63: How do you set person properties once with setPersonProperties?](#63-how-do-you-set-person-properties-once-with-setpersonproperties)
- [64: How does person_profiles set to identified_only avoid creating profiles for anonymous visitors?](#64-how-does-person_profiles-set-to-identified_only-avoid-creating-profiles-for-anonymous-visitors)
- [65: How do you use group analytics with posthog.group and group properties?](#65-how-do-you-use-group-analytics-with-posthoggroup-and-group-properties)
- [66: How do you bootstrap feature flags with the bootstrap option?](#66-how-do-you-bootstrap-feature-flags-with-the-bootstrap-option)
- [67: How do you avoid flicker when flags load asynchronously?](#67-how-do-you-avoid-flicker-when-flags-load-asynchronously)
- [68: How do you use onFeatureFlags to run code after flags load?](#68-how-do-you-use-onfeatureflags-to-run-code-after-flags-load)
- [69: How do you evaluate feature flags on the server with the posthog-node getFeatureFlag method?](#69-how-do-you-evaluate-feature-flags-on-the-server-with-the-posthog-node-getfeatureflag-method)
- [70: What is local evaluation in posthog-node and what needs to be provided?](#70-what-is-local-evaluation-in-posthog-node-and-what-needs-to-be-provided)
- [71: How do you reload feature flags after identify changes the user?](#71-how-do-you-reload-feature-flags-after-identify-changes-the-user)
- [72: How do you use getFeatureFlag for a multivariate test?](#72-how-do-you-use-getfeatureflag-for-a-multivariate-test)
- [73: How do you read a JSON payload with getFeatureFlagPayload?](#73-how-do-you-read-a-json-payload-with-getfeatureflagpayload)
- [74: How do you pass person and group properties when evaluating flags on the server?](#74-how-do-you-pass-person-and-group-properties-when-evaluating-flags-on-the-server)
- [75: How do you render server-side flags without a flicker on the first paint?](#75-how-do-you-render-server-side-flags-without-a-flicker-on-the-first-paint)
- [76: How do you run an experiment with feature flags in the client?](#76-how-do-you-run-an-experiment-with-feature-flags-in-the-client)
- [77: How does exposure work in PostHog experiments?](#77-how-does-exposure-work-in-posthog-experiments)
- [78: How do you control session recording sampling and minimum duration?](#78-how-do-you-control-session-recording-sampling-and-minimum-duration)
- [79: How do you start and stop session recording manually?](#79-how-do-you-start-and-stop-session-recording-manually)
- [80: How do you link a session replay to a user or a specific event?](#80-how-do-you-link-a-session-replay-to-a-user-or-a-specific-event)
- [81: How do you show a survey only to users who match a feature flag?](#81-how-do-you-show-a-survey-only-to-users-who-match-a-feature-flag)
- [82: What do source maps add to error tracking?](#82-what-do-source-maps-add-to-error-tracking)
- [83: How do you connect a React error boundary to PostHog?](#83-how-do-you-connect-a-react-error-boundary-to-posthog)
- [84: How do you build a consent banner with opt_in_capturing and opt_out_capturing?](#84-how-do-you-build-a-consent-banner-with-opt_in_capturing-and-opt_out_capturing)
- [85: What happens to events before consent when opt_out_capturing_by_default is true?](#85-what-happens-to-events-before-consent-when-opt_out_capturing_by_default-is-true)
- [86: How does persistence memory differ from localStorage and cookie?](#86-how-does-persistence-memory-differ-from-localstorage-and-cookie)
- [87: What is cookieless mode in posthog-js and when would you use it?](#87-what-is-cookieless-mode-in-posthog-js-and-when-would-you-use-it)
- [88: How do you proxy PostHog requests through Next.js rewrites?](#88-how-do-you-proxy-posthog-requests-through-nextjs-rewrites)
- [89: Why does the reverse proxy need skipTrailingSlashRedirect?](#89-why-does-the-reverse-proxy-need-skiptrailingslashredirect)
- [90: How do you proxy PostHog through a host other than Next.js?](#90-how-do-you-proxy-posthog-through-a-host-other-than-nextjs)
- [91: How do you use posthog-node in an Express app and shut it down on exit?](#91-how-do-you-use-posthog-node-in-an-express-app-and-shut-it-down-on-exit)
- [92: How do you send events from posthog-node in a serverless function?](#92-how-do-you-send-events-from-posthog-node-in-a-serverless-function)
- [93: How do you connect frontend and backend events with tracing_headers?](#93-how-do-you-connect-frontend-and-backend-events-with-tracing_headers)
- [94: How do you test code that calls posthog.capture with Vitest or Jest?](#94-how-do-you-test-code-that-calls-posthogcapture-with-vitest-or-jest)
- [95: How do you test PostHogProvider components without sending events?](#95-how-do-you-test-posthogprovider-components-without-sending-events)
- [96: How do you keep PostHog out of end-to-end tests?](#96-how-do-you-keep-posthog-out-of-end-to-end-tests)
- [97: How do you disable PostHog in development?](#97-how-do-you-disable-posthog-in-development)
- [98: How do you debug PostHog from the browser?](#98-how-do-you-debug-posthog-from-the-browser)
- [99: How do you find out why an event is missing in PostHog?](#99-how-do-you-find-out-why-an-event-is-missing-in-posthog)
- [100: How do you check that feature flags evaluate for a specific user?](#100-how-do-you-check-that-feature-flags-evaluate-for-a-specific-user)

### Advanced Questions (101-150)

- [101: How does posthog-js batch and retry events?](#101-how-does-posthog-js-batch-and-retry-events)
- [102: How does PostHog send events when the page unloads?](#102-how-does-posthog-send-events-when-the-page-unloads)
- [103: What does the before_send option do?](#103-what-does-the-before_send-option-do)
- [104: How do you remove sensitive values from events before they leave the browser?](#104-how-do-you-remove-sensitive-values-from-events-before-they-leave-the-browser)
- [105: How do anonymous events differ from identified events in analysis?](#105-how-do-anonymous-events-differ-from-identified-events-in-analysis)
- [106: How does identity merging behave when identify is called after alias?](#106-how-does-identity-merging-behave-when-identify-is-called-after-alias)
- [107: How does PostHog define a session and what decides the boundary?](#107-how-does-posthog-define-a-session-and-what-decides-the-boundary)
- [108: How do cross_subdomain_cookie and iframes interact?](#108-how-do-cross_subdomain_cookie-and-iframes-interact)
- [109: How does the client cache feature flags and when are they refreshed?](#109-how-does-the-client-cache-feature-flags-and-when-are-they-refreshed)
- [110: How does local evaluation keep server-side flags fast and what is the trade-off?](#110-how-does-local-evaluation-keep-server-side-flags-fast-and-what-is-the-trade-off)
- [111: How are rollout percentages applied to a user?](#111-how-are-rollout-percentages-applied-to-a-user)
- [112: How do you structure a feature flag lifecycle from creation to cleanup?](#112-how-do-you-structure-a-feature-flag-lifecycle-from-creation-to-cleanup)
- [113: How do you avoid evaluation skew between server and client?](#113-how-do-you-avoid-evaluation-skew-between-server-and-client)
- [114: How do you make a rollout sticky for a company instead of a user?](#114-how-do-you-make-a-rollout-sticky-for-a-company-instead-of-a-user)
- [115: What statistical choices affect experiment results and how do you avoid peeking?](#115-what-statistical-choices-affect-experiment-results-and-how-do-you-avoid-peeking)
- [116: What is sample ratio mismatch and how do you detect it?](#116-what-is-sample-ratio-mismatch-and-how-do-you-detect-it)
- [117: How does session replay capture the DOM?](#117-how-does-session-replay-capture-the-dom)
- [118: What is the performance cost of session replay and how do you limit it?](#118-what-is-the-performance-cost-of-session-replay-and-how-do-you-limit-it)
- [119: How does session replay handle canvas, video and iframes?](#119-how-does-session-replay-handle-canvas-video-and-iframes)
- [120: How do you protect PII in a form-heavy app with session replay?](#120-how-do-you-protect-pii-in-a-form-heavy-app-with-session-replay)
- [121: How do you design a survey with branching and targeting?](#121-how-do-you-design-a-survey-with-branching-and-targeting)
- [122: How do source maps and release tags work in error tracking?](#122-how-do-source-maps-and-release-tags-work-in-error-tracking)
- [123: How do you decide between client-side and server-side event capture?](#123-how-do-you-decide-between-client-side-and-server-side-event-capture)
- [124: How does ad-blocker proxying change the data you see?](#124-how-does-ad-blocker-proxying-change-the-data-you-see)
- [125: How do you compare client-side and server-side event counts?](#125-how-do-you-compare-client-side-and-server-side-event-counts)
- [126: How do you handle a GDPR erasure request in PostHog?](#126-how-do-you-handle-a-gdpr-erasure-request-in-posthog)
- [127: How do you build a consent-first analytics setup for EU users?](#127-how-do-you-build-a-consent-first-analytics-setup-for-eu-users)
- [128: What personal data does PostHog store and how do you minimize it?](#128-what-personal-data-does-posthog-store-and-how-do-you-minimize-it)
- [129: What should you consider about EU Cloud and data residency?](#129-what-should-you-consider-about-eu-cloud-and-data-residency)
- [130: What changes when you self-host PostHog?](#130-what-changes-when-you-self-host-posthog)
- [131: How does posthog-js affect bundle size and how do you lazy load it?](#131-how-does-posthog-js-affect-bundle-size-and-how-do-you-lazy-load-it)
- [132: How do you load posthog-js without blocking the main thread?](#132-how-do-you-load-posthog-js-without-blocking-the-main-thread)
- [133: How does autocapture affect Interaction to Next Paint and how do you reduce it?](#133-how-does-autocapture-affect-interaction-to-next-paint-and-how-do-you-reduce-it)
- [134: What does the loaded callback do in posthog.init?](#134-what-does-the-loaded-callback-do-in-posthoginit)
- [135: How do you type events in a TypeScript project?](#135-how-do-you-type-events-in-a-typescript-project)
- [136: How do you avoid duplicate pageviews in React StrictMode?](#136-how-do-you-avoid-duplicate-pageviews-in-react-strictmode)
- [137: How do you keep event and property names consistent across a large codebase?](#137-how-do-you-keep-event-and-property-names-consistent-across-a-large-codebase)
- [138: How do you move to a newer defaults snapshot safely?](#138-how-do-you-move-to-a-newer-defaults-snapshot-safely)
- [139: How do you migrate from Google Analytics or Segment to PostHog?](#139-how-do-you-migrate-from-google-analytics-or-segment-to-posthog)
- [140: How do you model a multi-tenant app with group analytics?](#140-how-do-you-model-a-multi-tenant-app-with-group-analytics)
- [141: How do you link identity across web, mobile and backend?](#141-how-do-you-link-identity-across-web-mobile-and-backend)
- [142: How do you handle the move from anonymous to identified with server events?](#142-how-do-you-handle-the-move-from-anonymous-to-identified-with-server-events)
- [143: How do you export PostHog data to a data warehouse?](#143-how-do-you-export-posthog-data-to-a-data-warehouse)
- [144: How do you monitor the health of the analytics SDK in production?](#144-how-do-you-monitor-the-health-of-the-analytics-sdk-in-production)
- [145: What happens when a user opts out after events were already sent?](#145-what-happens-when-a-user-opts-out-after-events-were-already-sent)
- [146: How do you run PostHog under a Content Security Policy?](#146-how-do-you-run-posthog-under-a-content-security-policy)
- [147: How do you use posthog-js/react hooks in the Next.js App Router?](#147-how-do-you-use-posthog-jsreact-hooks-in-the-nextjs-app-router)
- [148: How do you write a PostHog wrapper module that is safe for SSR?](#148-how-do-you-write-a-posthog-wrapper-module-that-is-safe-for-ssr)
- [149: How would you roll out PostHog to an existing production app safely?](#149-how-would-you-roll-out-posthog-to-an-existing-production-app-safely)
- [150: How would you debug a sudden drop in pageviews after a deploy?](#150-how-would-you-debug-a-sudden-drop-in-pageviews-after-a-deploy)

---

# Easy Questions (1-50)

## 1: What is PostHog and what does posthog-js do?

PostHog is an open-source product analytics platform. It bundles event analytics, session replay, feature flags, experiments, surveys and error tracking in one product, and you can use it in PostHog Cloud or self-host it. The `posthog-js` package is the browser SDK. It sends events, pageviews and session recordings from a web page to PostHog.

## 2: What is the difference between posthog-js and posthog-node?

`posthog-js` runs in the browser and tracks the visitor's session, cookies and page activity. `posthog-node` runs on a Node.js server and sends events, identifies users and evaluates feature flags from trusted code. Server events have no browser cookie, so you pass the `distinctId` yourself.

## 3: How do you install and initialize posthog-js in a plain JavaScript app?

Install the package with `npm install posthog-js`, then call `posthog.init` once when the app starts. The first argument is your project token and the second is the options object.

```javascript
import posthog from "posthog-js";

posthog.init("phc_your_project_token", {
  api_host: "https://us.i.posthog.com",
  defaults: "2026-08-30",
});
```

## 4: What is a project API key and is it safe to expose in the browser?

PostHog calls the browser key a project token, and it starts with `phc_`. It is designed to be public, because it only lets the SDK write events to one project. Server-side personal API keys (`phx_`) are different: they read data and must stay secret.

## 5: What does the api_host option do?

`api_host` sets the host that receives events from the SDK. It defaults to `https://us.i.posthog.com` for US Cloud, and EU Cloud uses `https://eu.i.posthog.com`. Set it to your own reverse proxy path when you proxy PostHog through your domain to avoid ad blockers.

## 6: What is ui_host and when do you set it?

`ui_host` is the address of the PostHog web app, which PostHog uses to build links back to the UI, such as the link to a session replay. It is usually the same region as `api_host`, such as `https://us.posthog.com`. You need to set it when you proxy `api_host` through your own domain, so that links still open the real app.

## 7: What does the defaults option do in posthog.init?

`defaults` takes a date string and applies the set of default options that PostHog shipped on that date. It lets PostHog change default behavior, such as SPA pageview tracking, without breaking existing installs. New installs should set the latest snapshot, which is `'2026-08-30'` at the time of writing, so they get the newest behavior.

## 8: How do you capture a custom event with posthog.capture?

Call `posthog.capture` with an event name and an optional object of properties. Event names are free text, but a consistent naming style such as `verb noun` in lowercase keeps analysis easy.

```javascript
posthog.capture("checkout started", {
  cart_value: 42.5,
  currency: "USD",
  item_count: 3,
});
```

## 9: What properties can you attach to an event and what are reserved property names?

Event properties are a flat or nested JSON-like object with string, number, boolean or array values. Names that start with `$` belong to PostHog, such as `$current_url`, `$browser` and `$device_type`. Avoid defining your own `$` names, because PostHog reads them for built-in features and filters.

## 10: What does autocapture record by default?

Autocapture records clicks, form submissions and page changes on the page without extra code. Each click produces a `$autocapture` event with the element's tag, text and position. It is turned on by default, but it only runs when both the SDK option and the project setting allow it.

## 11: How do you turn autocapture off or limit it to certain elements?

Set the `autocapture` option to `false` to disable it. You can also exclude single elements by adding the `ph-no-capture` class, which is covered in the moderate section. Turning off autocapture is common when you track every event manually and want full control over event names.

```javascript
posthog.init("phc_your_project_token", {
  api_host: "https://us.i.posthog.com",
  defaults: "2026-08-30",
  autocapture: false,
});
```

## 12: What is a pageview event and how is it captured by default?

A pageview is the `$pageview` event that records a visit to a URL. With the `capture_pageview` option set to `true`, the SDK sends one `$pageview` when it loads. Newer `defaults` snapshots also track in-app navigation, which is covered in the moderate section.

## 13: What is the $pageleave event?

`$pageleave` fires when a visitor leaves a page, and PostHog uses it to measure time on page and bounce behavior. The `capture_pageleave` option controls it. Its default is tied to `capture_pageview`, so leave events are sent when pageviews are sent.

## 14: How does posthog.identify work and what is a distinct ID?

A distinct ID is the value that identifies one person across events. Until you call `posthog.identify`, the SDK generates an anonymous distinct ID and stores it in the browser. Calling `identify` with your own user ID links the earlier anonymous events to that person.

```javascript
posthog.identify("user_8421", {
  email: "ana@example.com",
  plan: "pro",
});
```

## 15: What is an anonymous user in PostHog and when does it become identified?

An anonymous user has a generated distinct ID and no person profile with your data. The visitor becomes identified once you call `identify` with a stable ID, typically after sign-in or sign-up. From then on, events from that browser are attached to the known person.

## 16: What does posthog.reset do?

`posthog.reset()` clears the stored distinct ID, session and super properties, and generates a new anonymous ID. Call it on logout so that the next visitor on a shared computer is not recorded as the previous user. It does not delete any data already stored in PostHog.

## 17: What is posthog.alias used for?

`posthog.alias` links two distinct IDs to the same person. You use it when a visitor is known under two IDs, such as a guest ID and a permanent account ID, and you want both histories merged. Most apps only need `identify`, and `alias` is for the rarer case where the two IDs must join.

## 18: What are person properties and how do you set them?

Person properties describe the user, such as plan, company or country, and they appear on the person profile in PostHog. Pass them as the second argument to `identify`, or call `posthog.setPersonProperties` later to update them. Use person properties for values that describe the user, not for the event itself.

## 19: What are group analytics and how do you call posthog.group?

Group analytics attach events to an organization, account or workspace rather than one user. Call `posthog.group(type, key, properties)` to set the group for the current user, such as `posthog.group('company', 'acme', { plan: 'enterprise' })`. Group properties then appear in queries and filters alongside person data.

## 20: What is the difference between posthog.register and posthog.register_once?

Both add super properties, which the SDK attaches to every later event. `register` sets the value and overwrites any existing value with the same key. `register_once` sets the value only if the key does not exist yet, so the first value is kept.

## 21: What are super properties and when are they sent?

Super properties are values registered once and merged into every event sent by the SDK. They are useful for values that never change during a session, such as app version or experiment cohort. They are stored in the browser, so they persist across pages until you `unregister` them or call `reset`.

## 22: What does the person_profiles option control?

The `person_profiles` option decides when PostHog creates a person profile. The default is `identified_only`, which creates profiles only for users you identified, so anonymous visitors do not add profiles. Setting it to `always` creates a profile for every visitor, which costs more data and changes how user counts look.

## 23: How do you check a feature flag on the client with isFeatureEnabled?

Call `posthog.isFeatureEnabled(key)` to get a boolean. The flags loaded for the current user decide the result, so call it after flags have loaded or inside the `onFeatureFlags` callback.

```javascript
if (posthog.isFeatureEnabled("new-checkout")) {
  showNewCheckout();
}
```

## 24: How does getFeatureFlag differ from isFeatureEnabled?

`isFeatureEnabled` returns `true` or `false` for a boolean flag. `getFeatureFlag` returns the value of the flag, which is `true`, `false` or a variant name such as `'control'` or `'test'` for multivariate flags. Use `getFeatureFlag` when you need the variant, and `isFeatureEnabled` when you only need an on or off decision.

## 25: What is a feature flag payload and how do you read it?

A payload is extra JSON data attached to a flag, such as a config object or a copy string. Read it with `posthog.getFeatureFlagPayload(key)`, which returns the parsed value. Payloads let you change content or settings from the PostHog UI without shipping a new build.

```javascript
const banner = posthog.getFeatureFlagPayload("promo-banner");
// e.g. { headline: 'Spring sale', discount: 20 }
```

## 26: What is PostHogProvider in posthog-js/react?

`PostHogProvider` is a React context provider that gives child components access to a PostHog client. You create the client once, pass it as the `client` prop, and wrap the app with the provider. Components then read the client through hooks rather than importing the global `posthog` object.

```javascript
import { PostHogProvider } from "posthog-js/react";
import posthog from "posthog-js";

posthog.init("phc_your_project_token", {
  api_host: "https://us.i.posthog.com",
  defaults: "2026-08-30",
});

export function Providers({ children }) {
  return <PostHogProvider client={posthog}>{children}</PostHogProvider>;
}
```

## 27: How do you use the usePostHog hook?

`usePostHog` returns the client from the nearest `PostHogProvider`. Call it inside a component, then use the client to capture events. It keeps components testable, because a test can wrap them in a provider that uses a mock client.

```javascript
import { usePostHog } from "posthog-js/react";

export function SignUpButton() {
  const posthog = usePostHog();
  return (
    <button onClick={() => posthog.capture("sign up clicked")}>Sign up</button>
  );
}
```

## 28: What is session replay and how do you turn it on?

Session replay records a visitor's screen activity so you can watch it later, built from DOM snapshots and changes rather than video. You enable it in the PostHog project settings, and the SDK starts recording on pages that are sampled. Replays show clicks, scrolls, input and navigation, which helps you see why a user got stuck.

## 29: What is the difference between masking and blocking in session replay?

Masking replaces text or input values with asterisks in the recording, but the layout and element still show. Blocking removes the element from the recording entirely. Use masking for sensitive text that should keep its shape, and blocking for areas such as a payment widget that should not appear at all.

## 30: What are surveys and how do you show one?

Surveys collect feedback from users, such as a rating or a question, and PostHog shows them as in-app popups or links. You create the survey in the PostHog UI and set targeting rules, such as the URL or the person's properties. The SDK loads the survey when the user matches the targeting, so the code in your app stays small.

## 31: What is an experiment in PostHog?

An experiment is an A/B or multivariate test that uses a feature flag to split users into variants. PostHog records exposure when a user sees a variant and then compares a goal metric between the variants. You define the goal in the UI, and the flag decides which code path each user gets.

## 32: What is error tracking in PostHog?

Error tracking groups JavaScript and server exceptions into issues, so you can see how often each error happens and which users it affects. Client errors come from `posthog-js`, and server errors come from the server SDK. Each issue links to the stack trace and the session replay for the same visitor when one exists.

## 33: How do you report a handled exception with captureException?

Call `posthog.captureException(error, properties)` in a `catch` block when the app handles an error but you still want it tracked. Pass extra properties to add context to the issue. Handled exceptions appear in error tracking just like unhandled ones.

```javascript
try {
  await saveDraft(draft);
} catch (error) {
  posthog.captureException(error, { draft_id: draft.id, step: "save" });
  showToast("Could not save, try again.");
}
```

## 34: What is the opt-out feature and how do you call opt_out_capturing?

Opt-out lets a visitor stop all tracking in the browser. Calling `posthog.opt_out_capturing()` stops event capture and recordings for that browser, and `posthog.opt_in_capturing()` turns it back on. You check the current state with `posthog.has_opted_out_capturing()`.

## 35: What does opt_out_capturing_by_default do?

Setting `opt_out_capturing_by_default` to `true` starts the SDK in the opted-out state, so no events are sent until the user opts in. It is the usual choice when you need explicit consent before any tracking. The SDK stores the choice, so the user is not asked again on every visit.

## 36: What is persistence in posthog-js and what are its modes?

Persistence decides where the SDK keeps the distinct ID, session data and super properties. The `persistence` option accepts modes such as `localStorage+cookie`, which is the default, plus `localStorage`, `sessionStorage` and `memory`. Memory mode keeps nothing between page loads, so each visit looks like a new anonymous user.

```javascript
posthog.init("phc_your_project_token", {
  api_host: "https://us.i.posthog.com",
  defaults: "2026-08-30",
  persistence: "localStorage",
});
```

## 37: What is the cookie that posthog-js sets and what does it store?

The SDK writes a first-party cookie for the project, named from your project token, that holds the distinct ID and session details. Storing them in the browser lets the anonymous ID survive page reloads. The cookie belongs to your own domain, so no third-party cookie is involved.

## 38: What does cross_subdomain_cookie do?

`cross_subdomain_cookie` lets the PostHog cookie work across subdomains, such as `app.example.com` and `www.example.com`. With it on, the same visitor keeps one distinct ID on both. It is on by default in the newer `defaults` snapshots, and it only works when the subdomains share a parent domain.

## 39: How do you enable debug logging in posthog-js?

Set the `debug` option to `true` in `init`, or call `posthog.debug()` at runtime. The SDK then logs each captured event, flag request and internal step to the browser console. Turn it off in production, because it adds noise and can expose property values in logs.

## 40: What are session IDs and how long does a session last?

A session groups the events from one visit, and each event carries a session ID. The SDK starts a new session after a period of inactivity or when the tab is closed, and you can read the current ID with `posthog.get_session_id()`. Session IDs connect events and replays that belong to the same visit.

## 41: What is the difference between events and person profiles?

An event is one thing that happened at one time, such as a button click or a payment. A person profile is the long-lived record of a user, holding person properties and all of their events. Events answer what happened, and profiles answer who did it.

## 42: What is the PostHog cloud region choice and what is the EU host?

PostHog Cloud runs in the US and the EU, and each region has its own hosts. US projects use `https://us.i.posthog.com` for events and `https://us.posthog.com` for the UI. EU projects use `https://eu.i.posthog.com` and `https://eu.posthog.com`, and the project must live in the same region as the hosts you set.

## 43: How do you send an event from a Node.js server with posthog-node?

Create one client with your project token, then call `capture` with the `distinctId` and the event name. The server SDK has no browser cookie, so you must pass the distinct ID that matches the frontend user.

```javascript
import { PostHog } from "posthog-node";

const posthogServer = new PostHog("phc_your_project_token", {
  host: "https://us.i.posthog.com",
});

posthogServer.capture({
  distinctId: "user_8421",
  event: "invoice paid",
  properties: { amount: 4200, currency: "USD" },
});
```

## 44: Why must you call shutdown or flush in serverless functions?

`posthog-node` batches events in memory and sends them on a timer. A serverless function can freeze or stop right after it returns, so queued events may never be sent. Call `await posthogServer.shutdown()` before returning, or use `flushAt: 1` and `flushInterval: 0` to send each event at once.

## 45: What is a reverse proxy for PostHog and why use one?

A reverse proxy sends PostHog requests through your own domain, such as `https://example.com/ingest`, to the PostHog host. Ad blockers often block requests to known PostHog domains, so proxying recovers many lost events. The proxy also keeps requests first-party, which some browsers treat more favorably.

## 46: How do you set up PostHog in Next.js with instrumentation-client.ts?

Create `instrumentation-client.ts` at the root of the app and call `posthog.init` there. Next.js runs this file before the app becomes interactive on the client, which makes it the recommended place for client setup in current Next.js versions.

```typescript
// instrumentation-client.ts
import posthog from "posthog-js";

posthog.init(process.env.NEXT_PUBLIC_POSTHOG_PROJECT_TOKEN!, {
  api_host: process.env.NEXT_PUBLIC_POSTHOG_HOST,
  defaults: "2026-08-30",
});
```

## 47: What does the NEXT_PUBLIC_ prefix do for PostHog env vars?

Next.js only sends environment variables with the `NEXT_PUBLIC_` prefix to the browser bundle. Without it, `process.env.NEXT_PUBLIC_POSTHOG_PROJECT_TOKEN` is `undefined` on the client, and init fails silently. Set the same variables in your hosting provider as well as in `.env.local`.

## 48: What is a distinct ID and how is it generated for anonymous visitors?

A distinct ID is the string PostHog uses to group events under one person. For an anonymous visitor, `posthog-js` generates a random UUID-style value on the first visit and saves it in storage. You read it with `posthog.get_distinct_id()`, and you can compare it with the ID from your backend.

## 49: How do you verify events are arriving in PostHog?

Open the browser developer tools and look for requests to your `api_host` or proxy path after you trigger an event. Turn on `debug: true` to see the SDK log, then open the Activity or Live events view in PostHog to confirm the event arrived. Ad blockers and wrong hosts are the most common reasons events are missing.

## 50: What is the first thing to check when PostHog events do not show up?

Check that the browser actually sends the event, which you can see in the Network tab as a request to `/i/v0/e/` or your proxy path. If no request appears, the issue is in your code, the token or an opt-out state. If the request returns an error, check the host and the region.

# Moderate Questions (51-100)

## 51: How do you track pageviews in a single page app with capture_pageview set to history_change?

Set `capture_pageview` to `'history_change'`, which the newer `defaults` snapshots use. The SDK then listens for `history.pushState` and `popstate` events and sends a `$pageview` for each in-app navigation. Without this, a single page app only reports the first page the visitor opened.

```javascript
posthog.init("phc_your_project_token", {
  api_host: "https://us.i.posthog.com",
  capture_pageview: "history_change",
});
```

## 52: What does capture_pageview set to false do and how do you capture pageviews manually?

Setting `capture_pageview: false` turns off automatic pageview events, so the SDK sends none on load or navigation. You then call `posthog.capture('$pageview')` yourself from your router's change handler. This gives full control, but you must remember to send the event on every route.

## 53: How does the defaults option affect capture_pageview in newer snapshots?

When `defaults` is `'2025-05-24'` or later, the SDK sets `capture_pageview` to `'history_change'` unless you override it. That single change moves the SPA behavior to the newer default without you writing any router code. Pinning the snapshot date is how you keep the behavior predictable across SDK upgrades.

## 54: How do you track pageviews in Next.js App Router?

The App Router navigates with `history.pushState`, so `capture_pageview: 'history_change'` covers client-side transitions. Some teams add a small client component that calls `posthog.capture('$pageview')` on route change when they need extra control. Use `usePathname` and `useSearchParams` from `next/navigation` to detect the change.

```typescript
"use client";
import { usePathname, useSearchParams } from "next/navigation";
import { useEffect } from "react";
import posthog from "posthog-js";

export function PageViewTracker() {
  const pathname = usePathname();
  const searchParams = useSearchParams();

  useEffect(() => {
    posthog.capture("$pageview", {
      $current_url: window.location.href,
    });
  }, [pathname, searchParams]);

  return null;
}
```

## 55: How do you track pageviews in React Router?

With `capture_pageview: 'history_change'`, React Router navigations already reach the SDK because they use the History API. If you disable automatic pageviews, read the location with `useLocation` in a top-level component and capture `$pageview` inside a `useEffect` that depends on `location.pathname`. Keep the effect in one place so each route change sends one event.

## 56: How do you pass event properties from a component through PostHogProvider?

`PostHogProvider` does not add properties by itself, so pass them where you call `capture`. A common pattern is to read shared values, such as plan or app version, from one hook and merge them into each call. This keeps event names and property names consistent across the app.

## 57: How do you exclude an element from autocapture with ph-no-capture?

Add the `ph-no-capture` class to an element or a parent, and autocapture skips clicks and text inside it. This is the simplest way to keep sensitive areas out of autocapture events. It does not change session replay, so use masking or blocking for recordings.

```javascript
// Clicks inside this container are not autocaptured
<div className="ph-no-capture">
  <button>Show account balance</button>
</div>
```

## 58: How do you mask sensitive text in session replay?

Set `maskAllInputs` and `maskTextSelector` under the `session_recording` option to control what the recorder hides. `maskAllInputs` covers every input field, and `maskTextSelector` takes a CSS selector for text you want masked. Pair these with `ph-no-capture` or the blocking classes for areas that should never appear in a recording.

```javascript
posthog.init("phc_your_project_token", {
  api_host: "https://us.i.posthog.com",
  session_recording: {
    maskAllInputs: true,
    maskTextSelector: ".sensitive",
  },
});
```

## 59: What does mask_all_text do and when should you use it?

`mask_all_text` masks all text on the page in autocapture and session recordings, so visitors' content does not reach PostHog. It is strict and makes replays harder to read, so use it for apps that handle health, financial or legal content. Most product teams mask only inputs and the specific elements that hold personal data.

## 60: How does identify merge anonymous events with the identified person?

When you call `identify` with a new ID, the SDK links the anonymous distinct ID to the known ID, so earlier events from the same browser count toward that person. The merge applies to the events sent from that browser after the link is made. Call `identify` as early as you know the user, such as right after login.

## 61: When should you call alias, and when does identify suffice?

Call `alias` only when the same person has two IDs that must join, such as an old guest ID and a new account ID created at sign-up. Most sign-up flows use `identify` with the account ID, which already links the anonymous visitor. Calling `alias` in the wrong place can merge profiles that should stay apart.

## 62: How do you implement logout correctly with reset?

On logout, call `posthog.reset()` before you redirect or render the signed-out state. This clears the identified ID and super properties, and it makes the next visitor a fresh anonymous user. Forgetting this step is a common cause of one person's events showing up on another person's profile.

```javascript
async function logout() {
  await api.signOut();
  posthog.reset();
  router.push("/");
}
```

## 63: How do you set person properties once with setPersonProperties?

Call `posthog.setPersonProperties(properties)` to update the current person's properties. Pass a second argument with `once` values, such as the sign-up date, when you need the first value kept. Use it for changes that happen during the session, such as a plan upgrade.

## 64: How does person_profiles set to identified_only avoid creating profiles for anonymous visitors?

With `person_profiles: 'identified_only'`, the SDK creates a person profile only after you call `identify`. Anonymous visitors still send events, but those events do not create a profile record. This keeps profile counts close to real users and reduces storage for public pages.

## 65: How do you use group analytics with posthog.group and group properties?

Call `posthog.group('company', companyId, { name, plan })` after the user is identified and the company is known. The group properties describe the company, while person properties describe the user. Events sent after the call carry the group, so you can filter by company in insights.

## 66: How do you bootstrap feature flags with the bootstrap option?

The `bootstrap` option accepts flag values that the SDK uses before it loads the real flags from PostHog. Pass the distinct ID and the flag values you already know from the server, which lets the first render show the correct variant. This is the main way to avoid a flicker when the flags come from a server-rendered page.

```javascript
posthog.init("phc_your_project_token", {
  api_host: "https://us.i.posthog.com",
  bootstrap: {
    distinctID: "user_8421",
    featureFlags: { "new-checkout": true },
  },
});
```

## 67: How do you avoid flicker when flags load asynchronously?

Flags arrive after the SDK makes a network request, so a component that reads a flag at first render may show the wrong state. Bootstrap the flags on the server or render a neutral placeholder until the flags are ready. Use `onFeatureFlags` or a loading state rather than reading the flag before it is available.

## 68: How do you use onFeatureFlags to run code after flags load?

`posthog.onFeatureFlags(callback)` runs the callback once the flags for the current user are loaded. Use it for code that depends on flags, such as starting an experiment-specific tracker. The callback fires again when the flags are reloaded, so keep it idempotent.

```javascript
posthog.onFeatureFlags(() => {
  if (posthog.isFeatureEnabled("new-checkout")) {
    startCheckoutTracking();
  }
});
```

## 69: How do you evaluate feature flags on the server with the posthog-node getFeatureFlag method?

Call `posthogServer.getFeatureFlag(key, distinctId)` in a route or server action to get the variant for one user. The server asks PostHog for the decision, which is accurate even when the browser never loads. Pass `groups` or person properties as options when the flag targets them.

```javascript
const variant = await posthogServer.getFeatureFlag(
  "new-checkout",
  "user_8421",
  {
    personProperties: { plan: "pro" },
  },
);
```

## 70: What is local evaluation in posthog-node and what needs to be provided?

Local evaluation makes `posthog-node` download the flag definitions and decide on your server without a request per check. You must give the client a personal API key through the `personalApiKey` option, because the definitions are read from the project. This is faster and avoids rate limits, but flags that depend on data PostHog holds server-side may still need a remote call.

```javascript
const posthogServer = new PostHog("phc_your_project_token", {
  host: "https://us.i.posthog.com",
  personalApiKey: process.env.POSTHOG_PERSONAL_API_KEY,
});
```

## 71: How do you reload feature flags after identify changes the user?

When the distinct ID changes, the flags for the old user no longer apply. Call `posthog.reloadFeatureFlags()` after `identify` or `reset` so the SDK fetches the flags for the new user. Code that reads flags should wait for `onFeatureFlags` before it decides anything.

## 72: How do you use getFeatureFlag for a multivariate test?

For a multivariate flag, `posthog.getFeatureFlag(key)` returns the variant name, such as `'control'` or `'variant-b'`. Use a switch or a lookup table to pick the matching UI. Store the result if you need it in the same session, because the SDK may reload flags later.

```javascript
const variant = posthog.getFeatureFlag("checkout-button-copy");
const label =
  { control: "Buy now", "variant-b": "Start checkout" }[variant] ?? "Buy now";
```

## 73: How do you read a JSON payload with getFeatureFlagPayload?

`getFeatureFlagPayload(key)` returns the JSON value you attached to a flag in the PostHog UI. It is useful for remote configuration, such as limits or copy. Validate the shape before you use it, because the payload is data that you can change without a deploy.

## 74: How do you pass person and group properties when evaluating flags on the server?

Pass `personProperties` and `groupProperties` in the options of `getFeatureFlag` or `getAllFlags`. The server uses these values to match targeting rules, so the decision matches what the browser would see. Send the properties your rules depend on, and keep the list short for speed.

## 75: How do you render server-side flags without a flicker on the first paint?

Evaluate the flags in a server component or middleware, then pass the values to the client as props or through bootstrapping. The first HTML already contains the correct variant, so the browser does not swap content after load. This is the recommended pattern when a flag changes visible layout.

## 76: How do you run an experiment with feature flags in the client?

Create an experiment in PostHog that uses a multivariate flag, then read the variant with `getFeatureFlag` in the component that renders the test. Each call to `getFeatureFlag` records exposure, so the experiment counts users who really saw a variant. Keep the variant logic in one helper so the exposure rules stay consistent.

## 77: How does exposure work in PostHog experiments?

PostHog counts a user as exposed when the SDK evaluates the flag, which fires a `$feature_flag_called` event. Users who never reach the code path are not counted, so experiments should evaluate the flag where the change is visible. Check the exposure count before you trust a result.

## 78: How do you control session recording sampling and minimum duration?

Both are set in the PostHog project's replay settings, not in `posthog.init`. The SDK loads them as remote config, so you can change them without a deploy. Sampling is deterministic per session ID, so a session is either fully recorded or not recorded at all. A minimum duration drops very short visits, and if the user leaves before that time passes the session is not sent. This lowers both recording volume and cost.

## 79: How do you start and stop session recording manually?

Call `posthog.startSessionRecording()` to start recording and `posthog.stopSessionRecording()` to stop it. Manual control is useful when recording should begin only after consent or after a specific action. Pair the start call with an opt-in check so the recording never runs for users who said no.

## 80: How do you link a session replay to a user or a specific event?

Identify the user with `identify` so the replay appears on their person profile. Capture a custom event at the moment of interest, such as `checkout failed`, and then open the replay from that event in PostHog. Filtering replays by person or event saves time when you investigate a bug report.

## 81: How do you show a survey only to users who match a feature flag?

Create the survey in the PostHog UI and set the targeting to a feature flag, so only users with that flag see it. You can also target by URL, person property or event. Keep the survey rules in PostHog rather than in your code, so product teams can change them without a deploy.

## 82: What do source maps add to error tracking?

Source maps map minified stack traces back to the original file and line in your source code. Upload them as part of your build pipeline so error tracking shows readable stack frames. Without them, every error points at a hashed bundle name that is hard to read.

## 83: How do you connect a React error boundary to PostHog?

Use `componentDidCatch` in a class error boundary, or the `onCaught` option in a boundary library, and send the error with `posthog.captureException`. Add the component stack as a property so you can find the place in the tree that failed. Re-throw in development so the default overlay still appears.

```javascript
componentDidCatch(error, info) {
  posthog.captureException(error, { component_stack: info.componentStack })
}
```

## 84: How do you build a consent banner with opt_in_capturing and opt_out_capturing?

Start with capturing off, then call `posthog.opt_in_capturing()` when the visitor accepts and `posthog.opt_out_capturing()` when they reject. Store the choice yourself too, so your banner knows the state on the next visit. Hide the banner when `has_opted_out_capturing()` shows a choice was made.

```javascript
function handleConsent(accepted) {
  if (accepted) {
    posthog.opt_in_capturing();
  } else {
    posthog.opt_out_capturing();
  }
}
```

## 85: What happens to events before consent when opt_out_capturing_by_default is true?

With the default set to `true`, the SDK sends no events until the visitor opts in, so early pageviews and autocaptures are dropped. Events sent before the banner loads are lost, which is the intended result for strict consent. Plan for that gap when you measure the first visit.

## 86: How does persistence memory differ from localStorage and cookie?

The `memory` mode keeps the distinct ID and session only in JavaScript memory, so a page reload creates a new anonymous user. The `localStorage` and `cookie` modes keep the ID between visits. Memory is the most privacy-friendly storage choice, but it makes returning-user analysis impossible.

## 87: What is cookieless mode in posthog-js and when would you use it?

Cookieless mode lets PostHog count visits without writing an identifying cookie or storage entry in the browser. It suits sites that need analytics before consent and want to avoid cookie banners. Set `cookieless_mode` to `'always'` if you show no cookie banner, or to `'on_reject'` to wait for consent and switch to cookieless capture when the user declines. In this mode PostHog sets no cookies and uses no local or session storage; the server builds a privacy-preserving hash to count users. You must also turn on cookieless server hash mode in the project settings, or PostHog ignores these events.

```javascript
posthog.init("phc_your_project_token", {
  api_host: "https://eu.i.posthog.com",
  cookieless_mode: "on_reject",
});
```

## 88: How do you proxy PostHog requests through Next.js rewrites?

Add rewrites in `next.config` that send a path on your domain, such as `/ingest/:path*`, to the PostHog host for both static assets and the API. Then set `api_host` to that path, so the browser calls your own domain. The rewrite keeps requests first-party, which helps with ad blockers.

```javascript
// next.config.mjs
export default {
  skipTrailingSlashRedirect: true,
  async rewrites() {
    return [
      {
        source: "/ingest/static/:path*",
        destination: "https://us-assets.i.posthog.com/static/:path*",
      },
      {
        source: "/ingest/:path*",
        destination: "https://us.i.posthog.com/:path*",
      },
    ];
  },
};
```

## 89: Why does the reverse proxy need skipTrailingSlashRedirect?

PostHog API paths end with a slash, and Next.js redirects URLs without a trailing slash by default. That redirect breaks the POST request from the browser, so events are lost. Setting `skipTrailingSlashRedirect: true` lets the rewrite forward the request as it arrives.

## 90: How do you proxy PostHog through a host other than Next.js?

Configure a rewrite or a proxy rule in the host's own config, such as `vercel.json` on Vercel or `netlify.toml` on Netlify, that forwards your path to the PostHog host. Keep the same two routes for static assets and the API. Then point `api_host` and `ui_host` at your proxy path.

## 91: How do you use posthog-node in an Express app and shut it down on exit?

Create one client when the server starts and share it across routes, because each client holds its own queue. Register a `SIGTERM` handler that calls `await posthogServer.shutdown()`, so queued events are sent before the process stops. Avoid creating a new client per request.

```javascript
const posthogServer = new PostHog(process.env.POSTHOG_PROJECT_TOKEN, {
  host: "https://us.i.posthog.com",
});

process.on("SIGTERM", async () => {
  await posthogServer.shutdown();
  process.exit(0);
});
```

## 92: How do you send events from posthog-node in a serverless function?

Use `flushAt: 1` and `flushInterval: 0` so each `capture` is sent immediately, then call `await posthogServer.shutdown()` before the handler returns. Serverless runtimes can freeze the process after the response, which drops queued events. Instantiating the client inside the handler is acceptable there, but keep the shutdown call.

## 93: How do you connect frontend and backend events with tracing_headers?

Set the `tracing_headers` option in `posthog-js` to the backend hostnames, so the SDK adds the PostHog session and distinct ID headers to requests sent to those hosts. Your backend can then read those headers and attach the same IDs to server events. The result is one trace from the click to the API call.

## 94: How do you test code that calls posthog.capture with Vitest or Jest?

Mock the `posthog-js` module so tests do not send real events, then assert on the calls. With Vitest, `vi.mock('posthog-js', ...)` replaces the default export with a spy object. Assert the event name and properties, which keeps the tests focused on what the app tracks.

```javascript
import { vi, expect, it } from "vitest";
import posthog from "posthog-js";

vi.mock("posthog-js", () => ({ default: { capture: vi.fn() } }));

it("tracks checkout start", async () => {
  await startCheckout();
  expect(posthog.capture).toHaveBeenCalledWith(
    "checkout started",
    expect.any(Object),
  );
});
```

## 95: How do you test PostHogProvider components without sending events?

Wrap the component in a `PostHogProvider` with a mock client object, so `usePostHog` returns the mock. This keeps the component code the same as production and avoids the real SDK. Use the same mock in component tests and end-to-end tests when the events are not the focus.

## 96: How do you keep PostHog out of end-to-end tests?

Set an environment variable in the test run, such as `NEXT_PUBLIC_POSTHOG_PROJECT_TOKEN` to an empty value, and skip `init` when it is missing. This prevents test traffic from polluting analytics. Check the Playwright or Cypress config to make sure the variable reaches the browser.

## 97: How do you disable PostHog in development?

Guard the `init` call with an environment check, such as `process.env.NODE_ENV === 'production'`, so local work does not send events. Use a separate project or a test token when you need to verify events in development. A simple guard is easier to maintain than a long list of options.

## 98: How do you debug PostHog from the browser?

Turn on `debug: true` in `init`, then watch the console for each captured event and flag request. Open the Network tab and filter by the PostHog host or your proxy path to see the payloads. The request body shows the event name and properties exactly as the SDK sent them.

## 99: How do you find out why an event is missing in PostHog?

Work through the path from the browser to the database. Confirm the request left the browser, that it returned success, and that the event passed any filters or `before_send` hooks in the SDK. Then check the live events view and the project's data settings, such as ingestion filters or the wrong project.

## 100: How do you check that feature flags evaluate for a specific user?

Use the feature flag debugging view in PostHog to enter a distinct ID and see which flags match. In the browser, call `posthog.getFeatureFlag(key)` after `identify` with the same ID. If the two disagree, compare the person properties and the flag targeting, because a missing property is the usual cause.

# Advanced Questions (101-150)

## 101: How does posthog-js batch and retry events?

The SDK puts events in a queue and sends them in batches on a short timer, so a page with many clicks makes few requests. If a request fails, the SDK keeps the events and retries later with backoff. This keeps the page fast and limits data loss on flaky networks, though events can still be lost if the tab closes during a long outage.

## 102: How does PostHog send events when the page unloads?

When the page is hidden or closed, the SDK uses `navigator.sendBeacon` where it is available, because the browser sends beacons even during unload. A beacon is fire-and-forget, so the SDK cannot read its response. This path captures the last events of a visit that a normal `fetch` would lose.

## 103: What does the before_send option do?

`before_send` is a function that runs on each event before the SDK sends it. Return the event to send it, return a changed copy to modify it, or return `null` to drop it. It is the right place to strip fields or filter noise, because it runs on every event in one spot.

```javascript
posthog.init("phc_your_project_token", {
  api_host: "https://us.i.posthog.com",
  before_send: (event) => {
    if (
      event?.event === "$pageview" &&
      window.location.pathname.startsWith("/admin")
    ) {
      return null;
    }
    return event;
  },
});
```

## 104: How do you remove sensitive values from events before they leave the browser?

Use `before_send` to delete or hash known sensitive keys, such as email or search text, before the event goes out. Pair this with a strict property allowlist for each event type, so new fields do not slip in by accident. Remember that the payload still exists in the browser, so this protects the network and storage, not the page itself.

## 105: How do anonymous events differ from identified events in analysis?

Anonymous events have a generated distinct ID and no person profile, while identified events are tied to a known user. Funnels and retention work for both, but user counts and person properties only cover identified users. Compare the two before you choose `person_profiles` settings, because the choice changes what you can analyze.

## 106: How does identity merging behave when identify is called after alias?

Alias and identify both link IDs, but they link in different directions and carry different rules. If you alias an ID after it was already identified to another person, the histories can merge in ways you do not expect. Keep one linking rule in your app, usually `identify` on sign-in, and test the merge on a staging project first.

## 107: How does PostHog define a session and what decides the boundary?

A session ends after a period of inactivity, and a new visit or a new tab starts a new session. The SDK stores the session ID and its start time in persistence, so the boundary depends on the storage mode. Replays and session-level insights use this ID, so a short timeout splits one visit into several sessions.

## 108: How do cross_subdomain_cookie and iframes interact?

Cross-subdomain cookies let the same ID appear on `app.example.com` and `www.example.com`. An iframe on a third-party domain has its own storage partition in modern browsers, so the SDK in that frame gets a different distinct ID. Plan for embedded widgets by sending events through the parent page or by accepting separate users.

## 109: How does the client cache feature flags and when are they refreshed?

The SDK fetches the flags for the current user on load and keeps them in memory for the session. It refreshes them when you call `reloadFeatureFlags`, after `identify` changes the user, and at intervals the SDK sets. Between refreshes, `isFeatureEnabled` answers from the cache, so a long-lived tab may show older flag values.

## 110: How does local evaluation keep server-side flags fast and what is the trade-off?

Local evaluation loads the flag definitions into the server process and computes each decision in memory, which avoids a network call per check. The trade-off is that the definitions can be a few seconds old, and some conditions that need data only PostHog has must still go to the server. Use it for hot paths, and check for flags that fall back to a remote request.

## 111: How are rollout percentages applied to a user?

PostHog hashes the flag key and the user's distinct ID into a stable number, then compares it with the rollout percentage. The same user gets the same result every time, which keeps the experience consistent. Changing the percentage moves users in and out of the group in a predictable order.

## 112: How do you structure a feature flag lifecycle from creation to cleanup?

Create the flag with a clear name and owner, roll it out in stages, then make the default path the permanent code and remove the flag. Each flag adds a branch, so leftover flags raise test cost and risk. Track a removal date in the PR that adds the flag, and review old flags on a schedule.

## 113: How do you avoid evaluation skew between server and client?

Skew happens when the server and the browser see different person properties, group properties or distinct IDs, so the same user gets different variants. Pass the same properties to both sides, and bootstrap the server result to the client. Test the flag with a few known users in both places before a rollout.

## 114: How do you make a rollout sticky for a company instead of a user?

Use a group-based flag, which hashes the group key rather than the user's distinct ID. Every member of the company then gets the same variant, which avoids confusing a team where some users see the new feature and others do not. Set the group with `posthog.group` on the client and `groups` on the server.

## 115: What statistical choices affect experiment results and how do you avoid peeking?

Experiment results depend on sample size, the chosen statistical method and the minimum effect you care about. Checking results repeatedly and stopping when the number looks good inflates false positives, which is the peeking problem. Decide the run length in advance, or pick a method built for repeated checks before you look at the results early.

## 116: What is sample ratio mismatch and how do you detect it?

Sample ratio mismatch happens when the observed split of users differs from the split you configured, such as 50/50 showing 60/40. It usually means exposure is recorded unevenly, for example a variant loads a script that blocks events. Check the exposure counts before you read the goal metric, and fix the cause before you trust any result.

## 117: How does session replay capture the DOM?

The recorder takes an initial snapshot of the page DOM and then records mutations, input and mouse events. The replay engine rebuilds the page from these records, so a replay is a re-creation rather than a video. The rrweb library is the open-source recorder family that this approach comes from.

## 118: What is the performance cost of session replay and how do you limit it?

The recorder runs in the page, so it adds CPU work for DOM mutations and some network use for uploads. Limit the cost with sampling, a minimum duration, and fewer heavy areas such as large lists or canvas. Check the page's Long Task timings after you turn it on to confirm the impact is small.

## 119: How does session replay handle canvas, video and iframes?

Canvas and video content is not captured as pixels by default, so replays may show an empty box or a frozen frame. Cross-origin iframes need their own recording setup, because the parent cannot read their DOM. Plan for these areas by using masking or by accepting that the visual content is missing from the replay.

## 120: How do you protect PII in a form-heavy app with session replay?

Turn on `maskAllInputs` so typed values never reach the recording, then add a selector for any label or summary text that shows personal data. Test the masking with real sample data in a staging project, because one unmasked field can expose a whole record. Review the rules whenever you add a form.

## 121: How do you design a survey with branching and targeting?

Surveys support multiple questions and conditions, so you can show the next question based on the answer. Targeting by URL, person property or event keeps the survey on the right pages and users. Keep surveys short, and use a frequency rule so a user is not asked the same thing on every visit.

## 122: How do source maps and release tags work in error tracking?

Upload source maps for each build so PostHog can match a stack trace to the right map. Without the matching map, stack traces point to minified code that is hard to read. Sending the app version as an event property also helps you see whether a new deploy introduced an error.

## 123: How do you decide between client-side and server-side event capture?

Capture on the client when the event depends on what the user sees or does in the browser, such as a click or a scroll. Capture on the server when the event must not be lost or must be trusted, such as a payment or a sign-up result. Many teams send the same business event from both sides and mark the source in a property.

## 124: How does ad-blocker proxying change the data you see?

Ad blockers that drop requests to known PostHog domains hide a large share of client events. Proxying through your own domain recovers most of these events, which can change trend charts and conversion rates. Mark the change date in your analytics notes, so the jump is not read as a real growth spike.

## 125: How do you compare client-side and server-side event counts?

Pick one business event, such as an order placed, and capture it on both sides with the same name and a matching property. Compare the daily counts and look for a gap that matches the share of users who block tracking or close the tab early. A large gap usually means a missing request, a wrong distinct ID or a filter on one side.

## 126: How do you handle a GDPR erasure request in PostHog?

Find the person in PostHog by their distinct ID or email, then use the person deletion feature in the UI or API to remove the profile and its events. Your own systems must delete the same user and any IDs you sent. Keep a record of the request and the date it was completed for your audit trail.

## 127: How do you build a consent-first analytics setup for EU users?

Start with `opt_out_capturing_by_default: true` for EU visitors, show a banner that explains the purpose, and call `opt_in_capturing` only on acceptance. Store the choice in a first-party cookie your app owns, so the banner respects it on every page. Document the setup in your records of processing, since consent is the legal basis you rely on.

## 128: What personal data does PostHog store and how do you minimize it?

PostHog stores the events you send, the properties on them, person properties, IP-derived location data where enabled, and session recordings. Minimize it by sending IDs instead of names and emails, masking inputs and text, and limiting IP capture where your setup and policy allow it. Review each new property as part of the code change that adds it.

## 129: What should you consider about EU Cloud and data residency?

EU Cloud keeps the project's data in the EU, so set `api_host` and `ui_host` to the EU hosts and create the project in the EU region. Check that every vendor in your pipeline, such as a proxy or CDN, also handles data in the region you promised. Data residency is about where data is stored and processed, so one non-EU hop can break the promise.

## 130: What changes when you self-host PostHog?

You run the PostHog services, the database and the storage, so you control where data lives and who can access it. Your team takes on upgrades, backups, scaling and the cost of the infrastructure. Client code stays almost the same, because you only change `api_host` and `ui_host` to point to your own instance.

## 131: How does posthog-js affect bundle size and how do you lazy load it?

The SDK adds a noticeable chunk of JavaScript, so load it after the first render where that is acceptable. You can use a dynamic `import('posthog-js')` in a `useEffect` or after `requestIdleCallback`, then call `init` once it resolves. Measure the effect with your bundle analyzer, because a large app already loading other scripts may gain less than expected.

## 132: How do you load posthog-js without blocking the main thread?

The SDK's own work is small, but the network calls and the autocapture listeners can still compete with rendering. Initialize it after the page is interactive, keep the `init` call out of the critical path, and avoid synchronous loads in the document head. Check the INP and long task metrics before and after the change to confirm it helped.

## 133: How does autocapture affect Interaction to Next Paint and how do you reduce it?

Autocapture listens to many DOM events, and each click runs extra work to read element text and attributes. On pages with heavy handlers this adds delay to the next paint. Limit it with `ph-no-capture` on large areas or by turning it off on pages where explicit events are enough.

## 134: What does the loaded callback do in posthog.init?

The `loaded` option takes a function that runs once the SDK is ready. Use it to set super properties, identify the user or start a feature that depends on the SDK. Code outside `loaded` may run before the SDK finishes setup, so keep dependent calls inside it.

```javascript
posthog.init("phc_your_project_token", {
  api_host: "https://us.i.posthog.com",
  defaults: "2026-08-30",
  loaded: (client) => {
    client.register({ app_version: "2.4.0" });
  },
});
```

## 135: How do you type events in a TypeScript project?

Define a map from each event name to its property type, then wrap `posthog.capture` in a helper that takes a key and the matching properties. The compiler then flags misspelled names and missing properties. This is cheap to add and prevents drift across a large codebase.

```typescript
type AnalyticsEvents = {
  "checkout started": { cart_value: number; currency: string };
  "invoice paid": { amount: number };
};

export function track<K extends keyof AnalyticsEvents>(
  event: K,
  props: AnalyticsEvents[K],
) {
  posthog.capture(event, props);
}
```

## 136: How do you avoid duplicate pageviews in React StrictMode?

StrictMode runs effects twice in development, so a `useEffect` that captures a pageview fires twice. Guard the call with a ref that remembers the last path, or move pageview tracking to the router's change handler. Production builds do not double-run effects, so check both environments before you trust the count.

## 137: How do you keep event and property names consistent across a large codebase?

Write them down in one tracking plan, such as a shared module with the typed map from the previous answer. Use `verb noun` names in the past or present tense consistently, and use the same property names for the same concepts. Review new events in code review so names stay consistent.

## 138: How do you move to a newer defaults snapshot safely?

Change the `defaults` date in one place, then test the pageview count, autocapture and cookie behavior on staging. Some defaults change how pageviews and cookies work, so a sudden shift in charts is a sign the change took effect. Note the change date in your analytics notes so the shift is not mistaken for a traffic change.

## 139: How do you migrate from Google Analytics or Segment to PostHog?

Map each existing event and property to a PostHog event with the same name where possible, then run both tools in parallel for a few weeks. Compare counts for the key events, and move dashboards only after the numbers agree. Keep the old tool's data for historical comparison, since PostHog does not import it automatically.

## 140: How do you model a multi-tenant app with group analytics?

Use the tenant or organization as the group, so each event carries the tenant key. Keep person properties for individual users and group properties for tenant facts such as plan and region. Use group keys that never change, such as internal IDs, rather than display names.

## 141: How do you link identity across web, mobile and backend?

Use one stable user ID from your auth system as the distinct ID on every platform. Call `identify` with it in the web app and the mobile SDK, and pass it as `distinctId` on server events. Anonymous IDs on each device link to the user once the ID is shared in a sign-in event.

## 142: How do you handle the move from anonymous to identified with server events?

Server events need a distinct ID that matches the browser, which is usually not known at the first request. Pass the browser's distinct ID to the server in a header or the request body, using `posthog.get_distinct_id()`. Then the server events join the same person as the earlier anonymous browser events.

## 143: How do you export PostHog data to a data warehouse?

Use PostHog's data pipeline features or its query API to read events and profiles, then load them into your warehouse on a schedule. Choose a stable export window and deduplicate on event ID, so reruns do not double-count. Check the current export options in the PostHog docs, since they change with plan and version.

## 144: How do you monitor the health of the analytics SDK in production?

Track the rate of failed requests and the number of events dropped by your filters, and watch the ratio of sent to received events over time. Alert when a daily count drops sharply after a deploy. A tiny synthetic event on a schedule also shows whether the pipeline is alive.

## 145: What happens when a user opts out after events were already sent?

Opting out stops future capture in that browser, but events already in PostHog stay there. To remove them, you use the deletion feature for the person or their events, which is separate from the SDK setting. Explain this clearly in your privacy policy, because opt-out alone does not erase history.

## 146: How do you run PostHog under a Content Security Policy?

The SDK sends requests to `api_host` and loads assets from the PostHog asset host, so both must be allowed in `connect-src` and `script-src`. If you use the proxy, the allowed host is your own domain, which keeps the policy simpler. Test the policy in report-only mode first, since a missed host breaks analytics silently.

## 147: How do you use posthog-js/react hooks in the Next.js App Router?

Hooks need client-side rendering, so mark the file that calls them with `'use client'`. Keep the provider in a client component, render it from the root layout, and let server components pass data down as props. Do not call the hooks from a server component, because they will fail at render time.

```typescript
'use client'
import { PostHogProvider } from 'posthog-js/react'
import posthog from 'posthog-js'

export function AnalyticsProvider({ children }: { children: React.ReactNode }) {
  return <PostHogProvider client={posthog}>{children}</PostHogProvider>
}
```

## 148: How do you write a PostHog wrapper module that is safe for SSR?

`posthog-js` touches `window` and `document`, so a top-level import can break server rendering in some setups. Guard calls with a `typeof window !== 'undefined'` check, or create the client only in the browser. A single wrapper module keeps the guard in one place and gives the app one tracking API.

```typescript
export const track = (event: string, props?: Record<string, unknown>) => {
  if (typeof window === "undefined") return;
  posthog.capture(event, props);
};
```

## 149: How would you roll out PostHog to an existing production app safely?

Start with a staging project and a short list of key events, then add the SDK behind a feature flag so you can turn it off quickly. Check the event counts and the performance impact on a small slice of traffic before the full rollout. Write down the tracking plan first, so the team agrees on names before the data starts to flow.

## 150: How would you debug a sudden drop in pageviews after a deploy?

Compare the pageview count by hour against the deploy time, then split it by browser, path and host to find the group that fell. A drop only in one path often means a broken route or a missing `capture_pageview` setup in the new code. A drop across all users usually points to a changed `api_host`, a broken proxy rewrite or a bad snapshot change.
