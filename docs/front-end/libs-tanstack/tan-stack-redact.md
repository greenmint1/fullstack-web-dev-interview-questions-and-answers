# TanStack Redact Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 questions: 40 easy, 40 moderate and 40 advanced. The answers target TanStack Redact 0.2.0, the stable release announced in October 2026. Redact is a smaller browser runtime that implements the React APIs in place of React DOM. Verify flag names and sizes against the docs before you rely on them in a real project.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack Redact?](#1-what-is-tanstack-redact)
- [2: Why did the TanStack team build Redact?](#2-why-did-the-tanstack-team-build-redact)
- [3: Does Redact replace React?](#3-does-redact-replace-react)
- [4: What does "an alternative logical projection of React" mean?](#4-what-does-an-alternative-logical-projection-of-react-mean)
- [5: What is the npm package name for Redact?](#5-what-is-the-npm-package-name-for-redact)
- [6: Which frameworks does Redact support?](#6-which-frameworks-does-redact-support)
- [7: Do I need to change my React components to use Redact?](#7-do-i-need-to-change-my-react-components-to-use-redact)
- [8: How do you enable Redact in a Vite project?](#8-how-do-you-enable-redact-in-a-vite-project)
- [9: What is the difference between the Vite and Next.js entry points?](#9-what-is-the-difference-between-the-vite-and-nextjs-entry-points)
- [10: What is the @tanstack/redact/vinext entry point?](#10-what-is-the-tanstackredactvinext-entry-point)
- [11: What are the two presets in Redact?](#11-what-are-the-two-presets-in-redact)
- [12: What is the default preset?](#12-what-is-the-default-preset)
- [13: What does the nano preset do?](#13-what-does-the-nano-preset-do)
- [14: How do you turn a single feature on or off?](#14-how-do-you-turn-a-single-feature-on-or-off)
- [15: How many feature flags does Redact have?](#15-how-many-feature-flags-does-redact-have)
- [16: Is Redact synchronous or concurrent?](#16-is-redact-synchronous-or-concurrent)
- [17: What is time slicing, and why does Redact not do it?](#17-what-is-time-slicing-and-why-does-redact-not-do-it)
- [18: Does Redact support hooks like useState and useEffect?](#18-does-redact-support-hooks-like-usestate-and-useeffect)
- [19: Does Redact support Suspense?](#19-does-redact-support-suspense)
- [20: Does Redact support class components?](#20-does-redact-support-class-components)
- [21: Does Redact support portals?](#21-does-redact-support-portals)
- [22: What is the hydration flag?](#22-what-is-the-hydration-flag)
- [23: How do you create a root in a Redact app?](#23-how-do-you-create-a-root-in-a-redact-app)
- [24: Which React DOM functions are not implemented in Redact?](#24-which-react-dom-functions-are-not-implemented-in-redact)
- [25: Does Redact support server rendering?](#25-does-redact-support-server-rendering)
- [26: Who handles Server Components when Redact is on?](#26-who-handles-server-components-when-redact-is-on)
- [27: What does "smaller footprint" mean for Redact?](#27-what-does-smaller-footprint-mean-for-redact)
- [28: Is the size saving the same for every app?](#28-is-the-size-saving-the-same-for-every-app)
- [29: What is gzip size, and why does it matter here?](#29-what-is-gzip-size-and-why-does-it-matter-here)
- [30: Is Redact a fork of React?](#30-is-redact-a-fork-of-react)
- [31: Where is the source code for Redact?](#31-where-is-the-source-code-for-redact)
- [32: Where can I read the official Redact docs?](#32-where-can-i-read-the-official-redact-docs)
- [33: How does Redact compare with Preact?](#33-how-does-redact-compare-with-preact)
- [34: What is the purpose of the browser() function in Redact?](#34-what-is-the-purpose-of-the-browser-function-in-redact)
- [35: Is Redact stable for production use?](#35-is-redact-stable-for-production-use)
- [36: What is the view transitions feature?](#36-what-is-the-view-transitions-feature)
- [37: What is the activity flag?](#37-what-is-the-activity-flag)
- [38: What does the memo flag control?](#38-what-does-the-memo-flag-control)
- [39: Do forwardRef and lazy come with Redact by default?](#39-do-forwardref-and-lazy-come-with-redact-by-default)
- [40: What is the license of Redact?](#40-what-is-the-license-of-redact)

### Moderate Questions (41-80)

- [41: Why does the Vite config set ssr: { noExternal: true }?](#41-why-does-the-vite-config-set-ssr--noexternal-true-)
- [42: What happens if a dependency keeps its own React copy?](#42-what-happens-if-a-dependency-keeps-its-own-react-copy)
- [43: How do you move an existing Vite app to Redact?](#43-how-do-you-move-an-existing-vite-app-to-redact)
- [44: Why does the order of Vite plugins matter?](#44-why-does-the-order-of-vite-plugins-matter)
- [45: When should I pick the nano preset?](#45-when-should-i-pick-the-nano-preset)
- [46: What happens if I use hydrateRoot with hydration turned off?](#46-what-happens-if-i-use-hydrateroot-with-hydration-turned-off)
- [47: Can I turn off suspense in an app that uses lazy routes?](#47-can-i-turn-off-suspense-in-an-app-that-uses-lazy-routes)
- [48: What does turning off classComponents break?](#48-what-does-turning-off-classcomponents-break)
- [49: How do error boundaries behave with classComponents off?](#49-how-do-error-boundaries-behave-with-classcomponents-off)
- [50: How do I turn on experimental view transitions?](#50-how-do-i-turn-on-experimental-view-transitions)
- [51: What does the viewTransitions flag change when it is off?](#51-what-does-the-viewtransitions-flag-change-when-it-is-off)
- [52: How do I check what Redact saves in my app?](#52-how-do-i-check-what-redact-saves-in-my-app)
- [53: Why must I compare builds and not only the runtime size?](#53-why-must-i-compare-builds-and-not-only-the-runtime-size)
- [54: Do the feature savings add up when I turn off many flags?](#54-do-the-feature-savings-add-up-when-i-turn-off-many-flags)
- [55: How does nano plus one override compare with full in the build?](#55-how-does-nano-plus-one-override-compare-with-full-in-the-build)
- [56: How do I set up Next.js with Redact?](#56-how-do-i-set-up-nextjs-with-redact)
- [57: What is the difference between the Start setup and the Vite setup for features?](#57-what-is-the-difference-between-the-start-setup-and-the-vite-setup-for-features)
- [58: Why does Vinext use the full runtime?](#58-why-does-vinext-use-the-full-runtime)
- [59: How do I test that Redact is actually in use?](#59-how-do-i-test-that-redact-is-actually-in-use)
- [60: What should I test after I enable Redact?](#60-what-should-i-test-after-i-enable-redact)
- [61: How does useTransition behave in Redact?](#61-how-does-usetransition-behave-in-redact)
- [62: How does useDeferredValue behave in Redact?](#62-how-does-usedeferredvalue-behave-in-redact)
- [63: Does startTransition work in Redact?](#63-does-starttransition-work-in-redact)
- [64: What is the Profiler situation in Redact?](#64-what-is-the-profiler-situation-in-redact)
- [65: Do legacy class lifecycles work in Redact?](#65-do-legacy-class-lifecycles-work-in-redact)
- [66: Which hooks should I use for form actions?](#66-which-hooks-should-i-use-for-form-actions)
- [67: How does useActionState handle failures in Redact?](#67-how-does-useactionstate-handle-failures-in-redact)
- [68: How does useOptimistic roll back in Redact?](#68-how-does-useoptimistic-roll-back-in-redact)
- [69: What does useFormStatus give me?](#69-what-does-useformstatus-give-me)
- [70: How do I use cache in a Redact app?](#70-how-do-i-use-cache-in-a-redact-app)
- [71: What is cacheSignal and what does it return on the client?](#71-what-is-cachesignal-and-what-does-it-return-on-the-client)
- [72: What does unstable_useCacheRefresh do?](#72-what-does-unstable_usecacherefresh-do)
- [73: How do I debug a hydration mismatch in Redact?](#73-how-do-i-debug-a-hydration-mismatch-in-redact)
- [74: Why might my app work in development but fail in production?](#74-why-might-my-app-work-in-development-but-fail-in-production)
- [75: How do I handle a third-party library that calls findDOMNode?](#75-how-do-i-handle-a-third-party-library-that-calls-finddomnode)
- [76: Can I use ReactDOM.render in old code?](#76-can-i-use-reactdomrender-in-old-code)
- [77: What should I do about old libraries that use unmountComponentAtNode?](#77-what-should-i-do-about-old-libraries-that-use-unmountcomponentatnode)
- [78: How do I profile slow renders in Redact?](#78-how-do-i-profile-slow-renders-in-redact)
- [79: When is nano a bad choice?](#79-when-is-nano-a-bad-choice)
- [80: How do I decide between full and nano for a new Vite app?](#80-how-do-i-decide-between-full-and-nano-for-a-new-vite-app)

### Advanced Questions (81-120)

- [81: What does synchronous rendering mean for user input?](#81-what-does-synchronous-rendering-mean-for-user-input)
- [82: How do you reduce long synchronous renders?](#82-how-do-you-reduce-long-synchronous-renders)
- [83: Why do Redact benchmarks show mixed results?](#83-why-do-redact-benchmarks-show-mixed-results)
- [84: What does the README mean by a Suspense retry regression?](#84-what-does-the-readme-mean-by-a-suspense-retry-regression)
- [85: How does the lack of priority scheduling affect animations?](#85-how-does-the-lack-of-priority-scheduling-affect-animations)
- [86: What is the risk of hydration when rendering is synchronous?](#86-what-is-the-risk-of-hydration-when-rendering-is-synchronous)
- [87: How do you design a feature-flag strategy for Redact in a large team?](#87-how-do-you-design-a-feature-flag-strategy-for-redact-in-a-large-team)
- [88: How would you set a size budget for a Redact build?](#88-how-would-you-set-a-size-budget-for-a-redact-build)
- [89: Why can disabling a feature flag cause a silent bug?](#89-why-can-disabling-a-feature-flag-cause-a-silent-bug)
- [90: What is the risk of turning off hydration in a Start app?](#90-what-is-the-risk-of-turning-off-hydration-in-a-start-app)
- [91: How does Activity work with hidden content in Redact?](#91-how-does-activity-work-with-hidden-content-in-redact)
- [92: What does the fragmentRefs flag control?](#92-what-does-the-fragmentrefs-flag-control)
- [93: Why do some preset savings overlap?](#93-why-do-some-preset-savings-overlap)
- [94: How would you verify that a Redact upgrade did not break your app?](#94-how-would-you-verify-that-a-redact-upgrade-did-not-break-your-app)
- [95: What is the main limit of Redact's compatibility claim?](#95-what-is-the-main-limit-of-redacts-compatibility-claim)
- [96: Why are Fizz prerender and resume a concern for static sites?](#96-why-are-fizz-prerender-and-resume-a-concern-for-static-sites)
- [97: How does renderToString work in a Redact app?](#97-how-does-rendertostring-work-in-a-redact-app)
- [98: What is react/compiler-runtime and why does it matter?](#98-what-is-reactcompiler-runtime-and-why-does-it-matter)
- [99: How do you test code that depends on cacheSignal?](#99-how-do-you-test-code-that-depends-on-cachesignal)
- [100: How does Redact handle the browser() fallback in an advanced setup?](#100-how-does-redact-handle-the-browser-fallback-in-an-advanced-setup)
- [101: How would you migrate a large app to Redact in phases?](#101-how-would-you-migrate-a-large-app-to-redact-in-phases)
- [102: How do you monitor Redact in production?](#102-how-do-you-monitor-redact-in-production)
- [103: Why is a single benchmark not enough to judge Redact?](#103-why-is-a-single-benchmark-not-enough-to-judge-redact)
- [104: How does Redact fit with TanStack Router and TanStack Query?](#104-how-does-redact-fit-with-tanstack-router-and-tanstack-query)
- [105: What should you check if a third-party UI library breaks under Redact?](#105-what-should-you-check-if-a-third-party-ui-library-breaks-under-redact)
- [106: How does Preact compatibility differ from Redact's approach in an advanced sense?](#106-how-does-preact-compatibility-differ-from-redacts-approach-in-an-advanced-sense)
- [107: When would you choose Redact over a full React build?](#107-when-would-you-choose-redact-over-a-full-react-build)
- [108: When would you not choose Redact?](#108-when-would-you-not-choose-redact)
- [109: How does the full preset differ from nano in terms of risk?](#109-how-does-the-full-preset-differ-from-nano-in-terms-of-risk)
- [110: How do you explain Redact's trade-offs to a product manager?](#110-how-do-you-explain-redacts-trade-offs-to-a-product-manager)
- [111: How would you design a rollout test for Redact in a CI pipeline?](#111-how-would-you-design-a-rollout-test-for-redact-in-a-ci-pipeline)
- [112: What is the role of the compatibility page in a team decision?](#112-what-is-the-role-of-the-compatibility-page-in-a-team-decision)
- [113: How do you find out which APIs your app uses that Redact does not implement?](#113-how-do-you-find-out-which-apis-your-app-uses-that-redact-does-not-implement)
- [114: Why might a Redact app behave differently in a long session?](#114-why-might-a-redact-app-behave-differently-in-a-long-session)
- [115: How does a heavy initial render affect Core Web Vitals?](#115-how-does-a-heavy-initial-render-affect-core-web-vitals)
- [116: How do you handle the viewTransitions flag in a production app?](#116-how-do-you-handle-the-viewtransitions-flag-in-a-production-app)
- [117: What is the value of the Redact verification and benchmark pages for a team?](#117-what-is-the-value-of-the-redact-verification-and-benchmark-pages-for-a-team)
- [118: How would you explain the nano preset risk to a new team member?](#118-how-would-you-explain-the-nano-preset-risk-to-a-new-team-member)
- [119: How do you choose between Redact and a smaller React alternative for an existing app?](#119-how-do-you-choose-between-redact-and-a-smaller-react-alternative-for-an-existing-app)
- [120: What would you check before you approve Redact for a production launch?](#120-what-would-you-check-before-you-approve-redact-for-a-production-launch)

---

# Easy Questions (1-40)

## 1: What is TanStack Redact?

Redact is a small browser runtime from the TanStack team. It implements the React APIs that an app uses to render and update its UI, and it runs in place of React DOM in the browser. Your components, hooks and imports stay the same. The main goal is a smaller client bundle.

## 2: Why did the TanStack team build Redact?

It started as an experiment called "Projecting React". The team wanted a smaller way to run React APIs on tanstack.com and on Tanner Linsley's personal site. Production use grew enough that the team decided to maintain it as a real project.

## 3: Does Redact replace React?

Not in the way you might think. Redact is a separate runtime for the client side. The README describes it as an alternative runtime for React apps that keeps React's components, hooks and imports. You still write React code, and you still use the React package for types and server parts.

## 4: What does "an alternative logical projection of React" mean?

It means Redact is a different implementation of the same React API surface. It does not copy React's internal code. The project describes its goal as 100% API compatibility, so the same code should behave the same way from the app's point of view. The exact projection mechanism is documented in the repo, not in a short summary.

## 5: What is the npm package name for Redact?

The package is `@tanstack/redact`. You install it with pnpm like this:

```bash
pnpm add @tanstack/redact
```

## 6: Which frameworks does Redact support?

The stable browser integrations cover TanStack Start, Vite, Vinext and Next.js. Each one has its own setup page in the docs. Vinext and Next.js support both the App Router and the Pages Router.

## 7: Do I need to change my React components to use Redact?

No. The docs say that once you enable Redact in your build setup, existing React imports, components, hooks and dependencies use Redact in the browser. You do not rewrite your app code. You change the build configuration.

## 8: How do you enable Redact in a Vite project?

You add the `redact()` plugin from `@tanstack/redact/vite` to your Vite config. Here is a Start example from the docs:

```ts
import { defineConfig } from "vite";
import { tanstackStart } from "@tanstack/react-start/plugin/vite";
import react from "@vitejs/plugin-react";
import { redact } from "@tanstack/redact/vite";

export default defineConfig({
  ssr: { noExternal: true },
  plugins: [tanstackStart(), react(), redact()],
});
```

## 9: What is the difference between the Vite and Next.js entry points?

Vite and Vinext use `redact()` from their own subpath. Next.js uses `withRedact({})` from `@tanstack/redact/next`. In both cases the entry point sets up the Redact runtime for that framework. Read the matching docs page for the exact wrapping.

## 10: What is the @tanstack/redact/vinext entry point?

It is the Redact plugin for the Vinext framework. It exports `redact()`, which you add to the Vinext build plugins in the same way as the Vite plugin.

## 11: What are the two presets in Redact?

Redact has two presets: `full` and `nano`. `full` is the default. It turns on all optional features except native view transitions. `nano` turns every optional feature off, which gives the smallest runtime.

## 12: What is the default preset?

The default is `full`. If you call `redact()` with no options, you get the full set of optional features, apart from the experimental `viewTransitions` flag.

## 13: What does the nano preset do?

It turns off every optional feature, such as `context`, `suspense`, `portal` and `hydration`. You can switch a feature back on by setting it in the `features` object. For example, `redact({ preset: 'nano', features: { context: true } })` keeps `nano` and adds context back.

## 14: How do you turn a single feature on or off?

You pass a `features` object to `redact()`. Each key is a feature name set to `true` or `false`:

```ts
redact({
  features: {
    hydration: false,
    classComponents: false,
  },
});
```

Your overrides merge with the chosen preset.

## 15: How many feature flags does Redact have?

There are 11 flags under `features`: `activity`, `fragmentRefs`, `viewTransitions`, `portal`, `context`, `suspense`, `memo`, `forwardRef`, `lazy`, `classComponents` and `hydration`. The feature flags docs page lists the default for each one under both presets.

## 16: Is Redact synchronous or concurrent?

Redact renders synchronously. It does not use React's time slicing or interruptible renders. Once a render starts, it runs to the end before the browser can handle other work.

## 17: What is time slicing, and why does Redact not do it?

Time slicing splits a large render into small chunks. The browser can handle clicks and paints between the chunks. Redact skips this to keep the runtime small and simple. The trade-off is that a heavy render can block the main thread until it finishes.

## 18: Does Redact support hooks like useState and useEffect?

Yes. Hooks are part of the React API that Redact implements. The compatibility docs list `use`, `useId`, `useSyncExternalStore` and `useEffectEvent` as supported core hooks. Your normal `useState` and `useEffect` code keeps working.

```jsx
import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

## 19: Does Redact support Suspense?

Yes. With the `suspense` flag on, which is the default in `full`, Suspense boundaries show their fallback UI. The rendering is still synchronous, so the retry behavior runs without priority scheduling.

## 20: Does Redact support class components?

Yes, by default in the `full` preset. The `classComponents` flag controls this. If you set it to `false`, only the constructor, render and setState run. Lifecycles and error boundaries are not available in that mode.

## 21: Does Redact support portals?

Yes. The `portal` flag turns portal support on. It is on in `full` and off in `nano`.

## 22: What is the hydration flag?

The `hydration` flag controls whether Redact can hydrate server-rendered HTML. It is on in `full` and off in `nano`. If it is off and you call `hydrateRoot`, the call throws. In that case, use `createRoot` for a client-only app.

## 23: How do you create a root in a Redact app?

You keep using the standard React DOM client imports. Redact keeps the same imports:

```jsx
import { createRoot } from "react-dom/client";
import App from "./App";

createRoot(document.getElementById("root")).render(<App />);
```

## 24: Which React DOM functions are not implemented in Redact?

The compatibility docs say `ReactDOM.render`, `ReactDOM.hydrate`, `unmountComponentAtNode` and the public `findDOMNode` are not implemented. Use `createRoot` and `hydrateRoot` from `react-dom/client` instead. Those are the modern APIs anyway.

## 25: Does Redact support server rendering?

Yes, in part. `renderToString`, `renderToStaticMarkup` and readable and pipeable streams are supported. The full Fizz prerender and resume APIs are not implemented. Server Components stay with upstream React.

## 26: Who handles Server Components when Redact is on?

React still does. The Vinext and Next.js docs say React keeps server rendering and Server Components. Redact takes over the browser side: hydration and client rendering.

## 27: What does "smaller footprint" mean for Redact?

It means the client code that ships to the browser is smaller. The README reports that the default Vite runtime is 23,311 gzip bytes, compared with 69,162 gzip bytes for React 19.3.0. That is a runtime-only comparison. Whole-app results are different.

## 28: Is the size saving the same for every app?

No. The blog benchmark for one small app showed savings from about 20% to about 70%, depending on the framework. Size depends on which framework you use and which features your app needs. Measure your own build before you decide.

## 29: What is gzip size, and why does it matter here?

Gzip size is the size of a file after gzip compression. Browsers download the compressed file, so gzip size is the number that affects download time. Redact reports its results in gzip size.

## 30: Is Redact a fork of React?

No. Redact is its own implementation of the React APIs. It is not a copy of React DOM with changes. The repo describes it as a runtime that is API compatible with React.

## 31: Where is the source code for Redact?

It is in the public GitHub repository `TanStack/redact`. The repo is under the MIT license.

## 32: Where can I read the official Redact docs?

The docs live at tanstack.com/redact/latest. The main pages are `start`, `compatibility`, `verification`, `feature-flags` and `comparison`. The Vite plugin, Vinext and Next.js setup pages are linked from the home page.

## 33: How does Redact compare with Preact?

Both are smaller alternatives to React. Preact uses a compatibility layer called `preact/compat` so that React code can run on Preact. Redact aims to implement the React APIs directly and keeps the React imports in your code. The Redact docs have a comparison page for size, compatibility and speed.

## 34: What is the purpose of the browser() function in Redact?

`browser()` requests a server-to-client Suspense fallback. The `onBrowserBailout` option reports that fallback separately from real errors. On the client, `use(browser())` returns `undefined`. This API is for advanced integration setups.

## 35: Is Redact stable for production use?

The blog says the browser integrations for Start, Vite, Vinext and Next.js are stable. The project has a test suite with about 1,860 tests according to the README. Still, check the latest release notes and the compatibility page before you adopt it, since some features are experimental.

## 36: What is the view transitions feature?

It is an experimental flag called `viewTransitions`. It uses native browser view transitions. It is off in both presets, and you must enable it on purpose with `features: { viewTransitions: true }`.

## 37: What is the activity flag?

It turns on support for the React `Activity` component. Hidden work inside an `Activity` runs synchronously in Redact, not at a background priority. The flag is on in `full` and off in `nano`.

## 38: What does the memo flag control?

It controls support for `memo`, which skips re-renders when props do not change. Redact includes this in the `full` preset. Turn it off in `nano` when your app does not use it.

## 39: Do forwardRef and lazy come with Redact by default?

They are behind their own flags, `forwardRef` and `lazy`. Both are on in `full` and off in `nano`. Turn on only the ones your app uses if you want a smaller build.

## 40: What is the license of Redact?

Redact is released under the MIT license. The GitHub repo shows this license. You can use it in commercial projects under the terms of that license.

# Moderate Questions (41-80)

## 41: Why does the Vite config set ssr: { noExternal: true }?

Server dependencies that import React need to use the same runtime as your app. With `noExternal: true`, Vite bundles those packages during the SSR build instead of loading them as external modules. This makes their React imports resolve to Redact too. The docs show this setting in the Start example.

## 42: What happens if a dependency keeps its own React copy?

That dependency can end up on React while the rest of your app runs on Redact. Two runtimes in one page can cause odd bugs, such as hooks errors or missing context. Check your bundle and make sure the dependency imports resolve to the same runtime.

## 43: How do you move an existing Vite app to Redact?

Install the package with `pnpm add @tanstack/redact`. Add `redact()` from `@tanstack/redact/vite` to your Vite plugins after your React plugin. Build the app and run your tests. Then compare the build size with and without Redact.

## 44: Why does the order of Vite plugins matter?

The docs show `redact()` placed after `tanstackStart()` and `react()`. Plugin order decides which transforms run first. Keep the order from the docs when you use Start. Use the matching setup page for other frameworks.

## 45: When should I pick the nano preset?

Pick `nano` for a client-only app that does not use hydration, portals, Suspense, or class components. It gives the smallest runtime. If your app needs one of those features, add it back with the `features` object.

```ts
redact({ preset: "nano", features: { suspense: true } });
```

## 46: What happens if I use hydrateRoot with hydration turned off?

The call throws. The `hydration` flag must be on for `hydrateRoot` to work. If your app is client-only, switch the entry code to `createRoot`. If it uses server-rendered HTML, keep `hydration` on.

## 47: Can I turn off suspense in an app that uses lazy routes?

Be careful. With `suspense: false`, there is no fallback UI. Lazy components and other thrown promises still retry when they settle, but the user sees no loading state. Test the route loading flow before you turn the flag off.

## 48: What does turning off classComponents break?

Only the constructor, render and setState run. Lifecycle methods such as `componentDidMount` and error boundaries stop working. Check your dependencies for class components before you turn this flag off.

## 49: How do error boundaries behave with classComponents off?

Error boundaries are class components, so they need the lifecycle support. With the flag off, they do not catch render errors. Keep this flag on if your app depends on error boundaries.

## 50: How do I turn on experimental view transitions?

Set the flag in the plugin options:

```ts
redact({ features: { viewTransitions: true } });
```

The flag is off by default, even in `full`. The docs call it experimental, so test it on the browsers your users run.

## 51: What does the viewTransitions flag change when it is off?

There are no native snapshots and no animation callbacks. The boundary keeps its state, so the UI still works. You lose the browser-driven animations, which is fine for most apps.

## 52: How do I check what Redact saves in my app?

Run a production build with and without Redact and compare the gzip size of the client files. The blog measured whole-build client JavaScript and CSS. Use the same app, the same dependencies and the same framework version in both runs.

## 53: Why must I compare builds and not only the runtime size?

The README runtime number covers only the runtime itself. Your app also has its own code, styles and libraries. Those parts do not change when you switch runtimes. Only a whole-build comparison shows the real download saving.

## 54: Do the feature savings add up when I turn off many flags?

No. The docs say savings from disabling features overlap and are not additive. Turning off two flags may save less than the sum of their solo results. Measure the final build, not each flag by itself.

## 55: How does nano plus one override compare with full in the build?

The override merges with the preset. So `nano` with `context: true` adds only `context` back. This gives you a smaller build than `full` when your app needs only a few features. Check the build output to confirm which parts are in the bundle.

## 56: How do I set up Next.js with Redact?

Import `withRedact` from `@tanstack/redact/next` and wrap your Next config with it, using the options you need. The docs say Next.js uses the full runtime, so the framework features stay available. Read the Next.js setup page for the current wrapper shape, since it can change between releases.

## 57: What is the difference between the Start setup and the Vite setup for features?

With Start, the docs show `activity`, `fragmentRefs` and `portal` set to `false`, because Start keeps router and hydration features. The client-only Vite example uses `preset: 'nano'`. The two are tuned for different needs.

## 58: Why does Vinext use the full runtime?

The docs say Vinext and Next.js use the full runtime, so their framework features remain available. Those frameworks rely on features such as hydration and Suspense. Turning them off can break routing or data loading.

## 59: How do I test that Redact is actually in use?

Look at the production build output and confirm the Redact runtime is included. The verification page lists the test matrix that the project runs and the results it records. Use that as a reference for your own smoke tests.

## 60: What should I test after I enable Redact?

Test the routes, forms, data loading and any third-party UI widgets your app uses. Also test hydration, error pages and any Suspense fallbacks. Redact keeps standard React APIs, but real apps often break in the parts that depend on runtime details.

## 61: How does useTransition behave in Redact?

It keeps the committed content and the pending state visible while work suspends. The rendering itself still runs synchronously, so the transition does not give you background priority. Do not expect the UI to stay responsive during a very heavy render.

## 62: How does useDeferredValue behave in Redact?

It keeps showing the old value while the new value is pending. This is the same idea as in React. The difference is the rendering model. The work still runs synchronously, so the deferred value does not help with long renders.

## 63: Does startTransition work in Redact?

The compatibility page does not describe `startTransition` on its own. It explains transitions through the synchronous model. Test your code that uses `startTransition` and do not assume it gives the same timing as React DOM.

## 64: What is the Profiler situation in Redact?

The `<Profiler>` callback is a no-op. If your app uses Profiler to log timing data, you get no data from Redact. Use the browser performance tools or your own timing code instead.

## 65: Do legacy class lifecycles work in Redact?

No. The compatibility docs say legacy class lifecycles are no-ops. Modern class lifecycles work. Move old lifecycle code to hooks or to the modern lifecycle methods before you switch.

## 66: Which hooks should I use for form actions?

Use `useActionState` for actions that track results and pending state. Use `useOptimistic` to show a value before the action finishes. Use `useFormStatus` inside form children to read the pending status. The compatibility page lists all three as supported.

## 67: How does useActionState handle failures in Redact?

The docs say it queues actions against the previous result, tracks pending actions and sends failures to error boundaries. So a failed action can throw to the nearest error boundary. Wrap the form in an error boundary if you want to show a message there.

## 68: How does useOptimistic roll back in Redact?

It rebases on the current state. When the action finishes, the optimistic value goes back to the real state. This matches the React model, so the UI stays in sync with the server response.

## 69: What does useFormStatus give me?

It gives form descendants the pending status and the data that was submitted. Call it from a component that renders inside the `<form>`, not from the component that owns the form.

## 70: How do I use cache in a Redact app?

The `cache` function returns the function you pass to it, unchanged, on the client. It does not add client-side caching. Use it the same way as in React, and do not rely on it to store data in the browser.

## 71: What is cacheSignal and what does it return on the client?

The docs say `cacheSignal` returns `null` on the client. Code that expects a signal must handle `null`. Check your code for places that read the signal in client components.

## 72: What does unstable_useCacheRefresh do?

On the client it is a no-op. A server refresh that runs through it throws. Avoid calling it from client code, and keep it in server code only.

## 73: How do I debug a hydration mismatch in Redact?

Check the console for the mismatch message. Compare the server HTML and the first client render. Common causes are random values, dates and browser-only checks during render. Move browser-only logic into an effect so the first render matches the server.

## 74: Why might my app work in development but fail in production?

Dev servers and production builds do not always produce the same output. A bug can show up only after the production bundle is made. Test a production build before you ship, with the same plugin setup you use in production.

## 75: How do I handle a third-party library that calls findDOMNode?

The public `findDOMNode` is not implemented in Redact. The library may fail at that call. Check the library's release notes for a version that does not use it. If there is no such version, use a different library or move that code path away from Redact.

## 76: Can I use ReactDOM.render in old code?

No. `ReactDOM.render` is not implemented in Redact. Move the entry point to `createRoot` from `react-dom/client`. The change is small and it is the modern API anyway.

## 77: What should I do about old libraries that use unmountComponentAtNode?

That function is not implemented in Redact. Use the root's `unmount()` method from `createRoot` instead. Replace the library call or update the library.

## 78: How do I profile slow renders in Redact?

The Profiler component does nothing in Redact. Use the browser performance panel, a flame chart and your own `performance.now()` timers. Look for long renders that block the main thread, since that is the main risk with synchronous rendering.

## 79: When is nano a bad choice?

Avoid `nano` if your app uses hydration, server rendering with the full features, Suspense fallbacks, portals or class components. Turning those features on one by one can be error prone. A preset you can reason about, like `full`, is safer for a large app.

## 80: How do I decide between full and nano for a new Vite app?

Start with `full` when you are not sure. It gives you the common features with the default setup. Measure the build, then try `nano` and add back only the flags you need. Keep the tests running after each change.

# Advanced Questions (81-120)

## 81: What does synchronous rendering mean for user input?

When a render starts, the browser cannot run it in pieces. A heavy render can hold the main thread, so clicks and typing wait until it finishes. The Redact docs warn about this. Test your busiest screens and measure input delay there.

## 82: How do you reduce long synchronous renders?

Split large lists and screens into smaller components. Use `memo` on expensive children that get the same props. Move heavy calculations out of render, into a worker or a cached value. Keep state close to the parts that use it so fewer components re-render.

## 83: Why do Redact benchmarks show mixed results?

Some browser microbenchmarks are faster in Redact and some are slower. The README reports Suspense retry cycles as slower and hydration as slower in some cases, while other tests are faster. Whole-app numbers depend on the app. Do not read one microbenchmark as proof that your app will be faster or slower.

## 84: What does the README mean by a Suspense retry regression?

It means that a Suspense boundary that retries after a thrown promise takes longer in Redact than in React for that benchmark. The retry runs synchronously and there is no priority scheduling to help it. If your app uses Suspense heavily, measure the retry path in your own flows.

## 85: How does the lack of priority scheduling affect animations?

Animations that depend on frame-by-frame updates can stutter when a large render runs at the same time. React can yield to the browser during a long render, and Redact does not. Keep animation state small, and move it out of large render trees when you can.

## 86: What is the risk of hydration when rendering is synchronous?

Hydration checks the server HTML against the first client render. A slow hydration pass blocks the page from responding. The benchmark reports slower hydration in some cases, so measure time to interactive on your real pages.

## 87: How do you design a feature-flag strategy for Redact in a large team?

Pick one preset for the app, such as `full`, and document the feature set. Add a CI step that builds the app and checks the bundle size against a budget. Only change flags through a reviewed pull request, with tests that cover the flows that use each flag.

## 88: How would you set a size budget for a Redact build?

Record the gzip size of the client files in CI. Set a limit a little above the current size. Fail the build when the limit is passed. Keep the same framework and dependency versions in the comparison, or the numbers will not be fair.

## 89: Why can disabling a feature flag cause a silent bug?

Some code paths only check the feature at runtime. A library may call an API that is turned off, and the call may fail only on some screens. Search your code and dependencies for every API the flag controls before you turn it off.

## 90: What is the risk of turning off hydration in a Start app?

Start needs hydration to match the server render. Turning it off can break the app in ways that look like random bugs. The Start example in the docs does not turn hydration off. Leave it on unless the docs say your setup does not need it.

## 91: How does Activity work with hidden content in Redact?

The `activity` flag turns on support for `Activity`. Hidden work inside an `Activity` runs synchronously rather than at a background priority. For a large hidden tree, this can add cost when the tree is shown or updated. Keep hidden trees small, or turn them into lazy content.

## 92: What does the fragmentRefs flag control?

It controls support for refs on fragments. It is on in `full` and off in `nano`. Turn it off when your app does not use refs on fragments, to keep the runtime small.

## 93: Why do some preset savings overlap?

Several features share the same internal code. When you turn off one, the code for another may already be gone. So the total saving is less than the sum of each flag's saving. Always measure the final build.

## 94: How would you verify that a Redact upgrade did not break your app?

Run the full test suite, then the end-to-end tests on the main user flows. Compare the bundle size with the last release. Check the console for warnings in dev and production. Read the release notes and the compatibility page for changes in behavior.

## 95: What is the main limit of Redact's compatibility claim?

The project aims for full API compatibility, but the docs list gaps. Public `findDOMNode`, the legacy `ReactDOM` entry points, full Fizz prerender and resume, and concurrent scheduling are not the same as in React DOM. Code that depends on those behaviors needs a change or a different runtime.

## 96: Why are Fizz prerender and resume a concern for static sites?

Prerender and resume are used to produce and continue server-rendered pages in some setups. Redact does not implement the full Fizz prerender and resume APIs. If your app depends on those, check the Start and framework docs before you pick Redact. Keep React for that part if it is needed.

## 97: How does renderToString work in a Redact app?

`renderToString` and `renderToStaticMarkup` are supported. You use them the same way as in React, for example to render a page to a string on the server. Server rendering stays with the framework's normal flow, and Redact covers the client side.

## 98: What is react/compiler-runtime and why does it matter?

The README lists `react/compiler-runtime` as one of the entrypoints Redact provides. React Compiler output imports from that path, so Redact has to supply it. Check the compiler settings in your build if you use React Compiler, and confirm the setup in the docs.

## 99: How do you test code that depends on cacheSignal?

Mock `cacheSignal` to return `null` in client tests, since that is what Redact returns on the client. Add a test that checks your code handles the `null` case. Server tests should still run against the real signal.

## 100: How does Redact handle the browser() fallback in an advanced setup?

`browser()` asks for a server-to-client Suspense fallback. `onBrowserBailout` lets you track these fallbacks as a separate signal from errors. On the client, `use(browser())` returns `undefined`. Build your fallback UI with those values in mind, and log the bailouts in your monitoring.

## 101: How would you migrate a large app to Redact in phases?

Start with a staging build and run the full test suite. Turn on Redact for a small part of traffic or a single route group if your hosting allows it. Watch error rates, Core Web Vitals and bundle size. Expand the rollout once the numbers stay stable.

## 102: How do you monitor Redact in production?

Track client errors, hydration failures, input delay and render time per route. Compare these numbers with the React build during a rollout. Use real user monitoring rather than lab results alone, because the benchmarks do not match every device.

## 103: Why is a single benchmark not enough to judge Redact?

Redact's benchmarks cover many small cases, and some of them are slower than React. The blog notes that its size benchmarks do not measure browser rendering or hydration speed. Your app may have a different mix of work. Test the parts of your app that matter most.

## 104: How does Redact fit with TanStack Router and TanStack Query?

Redact replaces the React runtime, not the data or routing libraries. Any library that uses React hooks and context runs on the Redact runtime once it is enabled. Test the router and data flows in your app, since they depend on hooks and context behavior.

## 105: What should you check if a third-party UI library breaks under Redact?

Check whether the library uses a React API from the not-implemented list, such as `findDOMNode`. Check whether it relies on legacy lifecycles or on priority scheduling. Open an issue in the library or pick another one if the gap is in a core feature.

## 106: How does Preact compatibility differ from Redact's approach in an advanced sense?

Preact uses a compatibility layer, `preact/compat`, to run React code on its own runtime. Redact keeps the React imports and implements the React APIs directly. The trade-off is that Redact aims for closer API behavior, while Preact aims for a small compatible layer with its own rules.

## 107: When would you choose Redact over a full React build?

Choose Redact when bundle size is a clear problem and your app does not depend on the unsupported parts, like concurrent scheduling or legacy React DOM entry points. Also choose it when your framework supports it. Stay with React when your app depends on concurrent features or on library code that needs them.

## 108: When would you not choose Redact?

Do not choose it if your app depends on time slicing, legacy lifecycles, or unsupported React DOM functions. Also avoid it if your team cannot test the runtime change well. Keep React when the cost of a bug is higher than the savings.

## 109: How does the full preset differ from nano in terms of risk?

`full` keeps the features most apps use, so it is less likely to break an app. `nano` removes features, so each one you turn off is a possible source of bugs. The extra risk is worth it only when the size saving is clear in your own measurements.

## 110: How do you explain Redact's trade-offs to a product manager?

Redact makes the client download smaller for many apps. The trade-off is that heavy renders block the page, and some advanced React features behave differently. Measure the saving on your real app, test the main flows, and roll out in steps.

## 111: How would you design a rollout test for Redact in a CI pipeline?

Build the app with and without Redact. Run the same end-to-end tests on both builds. Record bundle sizes and key timing metrics for each. Fail the pipeline when the Redact build breaks a test or misses the size budget.

## 112: What is the role of the compatibility page in a team decision?

It lists the rendering, transition, hook and API differences in one place. Use it as a checklist against your codebase. Search your project for each listed API before you commit to Redact. The list is the fastest way to find blocking gaps.

## 113: How do you find out which APIs your app uses that Redact does not implement?

Search the codebase and the lockfile dependencies for the names on the not-implemented list. Check `ReactDOM.render`, `hydrate`, `unmountComponentAtNode` and `findDOMNode`. Run the app and the tests afterward, since some calls only show up in certain flows.

## 114: Why might a Redact app behave differently in a long session?

Synchronous work can build up over time, such as large state trees or many subscriptions. Those costs add to every render. Check memory use and render counts after long sessions in your test runs.

## 115: How does a heavy initial render affect Core Web Vitals?

A long synchronous render can delay input response and push back the first interaction. This can raise Interaction to Next Paint and Total Blocking Time. Measure these metrics on your key pages with real users, and optimize the first render first.

## 116: How do you handle the viewTransitions flag in a production app?

Keep it off unless you have tested it on the browsers your users run. The flag is experimental and off by default. If you turn it on, add a fallback path for browsers that do not support the native API, and watch for layout bugs during the transition.

## 117: What is the value of the Redact verification and benchmark pages for a team?

They show the test matrix, the recorded results and the benchmark setup. A team can use them to judge the claims and to copy the test approach. Read the methods before you trust a number, since small benchmarks can hide real-world costs.

## 118: How would you explain the nano preset risk to a new team member?

Explain that `nano` removes features that the runtime would otherwise include. A feature that is off can break a library call or a rendering path without an obvious error. Add features back with the `features` object when a test or a dependency needs them.

## 119: How do you choose between Redact and a smaller React alternative for an existing app?

Compare the bundle size, the compatibility gaps and the team's testing budget. Check that your framework supports Redact in its current release. Pick the option with the clearest saving and the fewest unsupported APIs. Keep a rollback plan in both cases.

## 120: What would you check before you approve Redact for a production launch?

Check the framework support and version, the bundle size saving on your real app, and the list of unsupported APIs in your code and dependencies. Run the full test suite and the main user flows on a production build. Confirm hydration works, error boundaries catch errors and a rollback path exists.
