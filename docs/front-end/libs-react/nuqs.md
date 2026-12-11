# nuqs Interview Questions and Answers

_Last updated: December 11, 2026_

This file has 150 questions and answers about nuqs, the type-safe URL search params state manager for React: 50 easy, 50 moderate and 50 advanced. The answers target nuqs 2.10.3, the latest release on npm, with notes where nuqs 1 behaved differently or where an option is deprecated. Code examples use TypeScript and TSX, since nuqs is built around typed parsers.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is nuqs?](#1-what-is-nuqs)
- [2: What problem does nuqs solve compared to useState?](#2-what-problem-does-nuqs-solve-compared-to-usestate)
- [3: Why would you store UI state in the URL?](#3-why-would-you-store-ui-state-in-the-url)
- [4: How do you install nuqs?](#4-how-do-you-install-nuqs)
- [5: Which frameworks and routers does nuqs support?](#5-which-frameworks-and-routers-does-nuqs-support)
- [6: What is an adapter in nuqs?](#6-what-is-an-adapter-in-nuqs)
- [7: How do you set up nuqs in the Next.js App Router?](#7-how-do-you-set-up-nuqs-in-the-nextjs-app-router)
- [8: How do you set up nuqs in the Next.js Pages Router?](#8-how-do-you-set-up-nuqs-in-the-nextjs-pages-router)
- [9: How do you set up nuqs in a plain React app built with Vite?](#9-how-do-you-set-up-nuqs-in-a-plain-react-app-built-with-vite)
- [10: What does the useQueryState hook return?](#10-what-does-the-usequerystate-hook-return)
- [11: What value does useQueryState return when the key is missing from the URL?](#11-what-value-does-usequerystate-return-when-the-key-is-missing-from-the-url)
- [12: How do you remove a search param from the URL with nuqs?](#12-how-do-you-remove-a-search-param-from-the-url-with-nuqs)
- [13: What is a parser in nuqs?](#13-what-is-a-parser-in-nuqs)
- [14: How do you read a number from the URL with parseAsInteger?](#14-how-do-you-read-a-number-from-the-url-with-parseasinteger)
- [15: What is the difference between parseAsInteger and parseAsFloat?](#15-what-is-the-difference-between-parseasinteger-and-parseasfloat)
- [16: How does parseAsBoolean work?](#16-how-does-parseasboolean-work)
- [17: What does withDefault do?](#17-what-does-withdefault-do)
- [18: How does withDefault change the TypeScript type of the state?](#18-how-does-withdefault-change-the-typescript-type-of-the-state)
- [19: Does withDefault write the default value into the URL?](#19-does-withdefault-write-the-default-value-into-the-url)
- [20: How do you use a functional update with the nuqs setter?](#20-how-do-you-use-a-functional-update-with-the-nuqs-setter)
- [21: What does the setter function return?](#21-what-does-the-setter-function-return)
- [22: What is the useQueryStates hook used for?](#22-what-is-the-usequerystates-hook-used-for)
- [23: How do you update several search params at once with useQueryStates?](#23-how-do-you-update-several-search-params-at-once-with-usequerystates)
- [24: What is the default history mode for URL updates?](#24-what-is-the-default-history-mode-for-url-updates)
- [25: How do you create a new browser history entry on each update?](#25-how-do-you-create-a-new-browser-history-entry-on-each-update)
- [26: What does the shallow option mean in nuqs?](#26-what-does-the-shallow-option-mean-in-nuqs)
- [27: What does the scroll option do?](#27-what-does-the-scroll-option-do)
- [28: How do you set options on a single parser with withOptions?](#28-how-do-you-set-options-on-a-single-parser-with-withoptions)
- [29: What is parseAsStringLiteral and when would you use it?](#29-what-is-parseasstringliteral-and-when-would-you-use-it)
- [30: How do you parse a TypeScript enum from the URL?](#30-how-do-you-parse-a-typescript-enum-from-the-url)
- [31: What is parseAsNumberLiteral?](#31-what-is-parseasnumberliteral)
- [32: How do you store an array of values in a single search param?](#32-how-do-you-store-an-array-of-values-in-a-single-search-param)
- [33: What is parseAsNativeArrayOf and how does it differ from parseAsArrayOf?](#33-what-is-parseasnativearrayof-and-how-does-it-differ-from-parseasarrayof)
- [34: Which date parsers does nuqs provide?](#34-which-date-parsers-does-nuqs-provide)
- [35: What is parseAsIndex used for?](#35-what-is-parseasindex-used-for)
- [36: What is parseAsHex?](#36-what-is-parseashex)
- [37: What happens when the URL contains a value that the parser cannot parse?](#37-what-happens-when-the-url-contains-a-value-that-the-parser-cannot-parse)
- [38: Why does nuqs work only in client components on Next.js?](#38-why-does-nuqs-work-only-in-client-components-on-nextjs)
- [39: What is the difference between importing from nuqs and from nuqs/server?](#39-what-is-the-difference-between-importing-from-nuqs-and-from-nuqsserver)
- [40: Is nuqs ESM-only?](#40-is-nuqs-esm-only)
- [41: Which Next.js version does nuqs 2 require?](#41-which-nextjs-version-does-nuqs-2-require)
- [42: How do you build a search input that syncs with the URL?](#42-how-do-you-build-a-search-input-that-syncs-with-the-url)
- [43: How do you build pagination state with nuqs?](#43-how-do-you-build-pagination-state-with-nuqs)
- [44: How do you build a tab component whose active tab lives in the URL?](#44-how-do-you-build-a-tab-component-whose-active-tab-lives-in-the-url)
- [45: Can two components use the same search param key at the same time?](#45-can-two-components-use-the-same-search-param-key-at-the-same-time)
- [46: How does nuqs compare to calling useSearchParams and router.push yourself?](#46-how-does-nuqs-compare-to-calling-usesearchparams-and-routerpush-yourself)
- [47: What is clearOnDefault?](#47-what-is-clearondefault)
- [48: What are the benefits of shareable URLs for users?](#48-what-are-the-benefits-of-shareable-urls-for-users)
- [49: Does nuqs re-render the whole page when a search param changes?](#49-does-nuqs-re-render-the-whole-page-when-a-search-param-changes)
- [50: What are the main features that make nuqs type-safe?](#50-what-are-the-main-features-that-make-nuqs-type-safe)

### Moderate Questions (51-100)

- [51: How do you read search params in a Next.js server component with createSearchParamsCache?](#51-how-do-you-read-search-params-in-a-nextjs-server-component-with-createsearchparamscache)
- [52: What is the difference between parse, get and all on a search params cache?](#52-what-is-the-difference-between-parse-get-and-all-on-a-search-params-cache)
- [53: Why must createSearchParamsCache parse be called in the page and not in the layout?](#53-why-must-createsearchparamscache-parse-be-called-in-the-page-and-not-in-the-layout)
- [54: How do you share parser definitions between client and server code?](#54-how-do-you-share-parser-definitions-between-client-and-server-code)
- [55: What is createLoader and when would you use it instead of a cache?](#55-what-is-createloader-and-when-would-you-use-it-instead-of-a-cache)
- [56: What does the strict option do on a loader?](#56-what-does-the-strict-option-do-on-a-loader)
- [57: How do you use createSerializer to build links with search params?](#57-how-do-you-use-createserializer-to-build-links-with-search-params)
- [58: How do you combine createSerializer with the Next.js Link component?](#58-how-do-you-combine-createserializer-with-the-nextjs-link-component)
- [59: How do you use urlKeys to shorten keys in the URL?](#59-how-do-you-use-urlkeys-to-shorten-keys-in-the-url)
- [60: How do you trigger a server re-render when a search param changes?](#60-how-do-you-trigger-a-server-re-render-when-a-search-param-changes)
- [61: How do you show a loading state while the server re-renders after a URL update?](#61-how-do-you-show-a-loading-state-while-the-server-re-renders-after-a-url-update)
- [62: How do you use startTransition with nuqs?](#62-how-do-you-use-starttransition-with-nuqs)
- [63: Why did nuqs 2 stop setting shallow false automatically when startTransition is passed?](#63-why-did-nuqs-2-stop-setting-shallow-false-automatically-when-starttransition-is-passed)
- [64: What is limitUrlUpdates?](#64-what-is-limiturlupdates)
- [65: What is the difference between throttle and debounce in limitUrlUpdates?](#65-what-is-the-difference-between-throttle-and-debounce-in-limiturlupdates)
- [66: When should you debounce URL updates for a search input?](#66-when-should-you-debounce-url-updates-for-a-search-input)
- [67: What happened to the throttleMs option?](#67-what-happened-to-the-throttlems-option)
- [68: How do you set global default options for all hooks?](#68-how-do-you-set-global-default-options-for-all-hooks)
- [69: How does parseAsJson work and why does it need a validator?](#69-how-does-parseasjson-work-and-why-does-it-need-a-validator)
- [70: How do you validate JSON search params with Zod or another Standard Schema library?](#70-how-do-you-validate-json-search-params-with-zod-or-another-standard-schema-library)
- [71: How do you write a custom parser with createParser?](#71-how-do-you-write-a-custom-parser-with-createparser)
- [72: When do you need the eq option on a custom parser?](#72-when-do-you-need-the-eq-option-on-a-custom-parser)
- [73: How do clearOnDefault and custom equality work together?](#73-how-do-clearondefault-and-custom-equality-work-together)
- [74: How do you reset all filters at once with useQueryStates?](#74-how-do-you-reset-all-filters-at-once-with-usequerystates)
- [75: How do you build a filter panel for a product list with nuqs?](#75-how-do-you-build-a-filter-panel-for-a-product-list-with-nuqs)
- [76: How do you build sortable table columns whose sort order lives in the URL?](#76-how-do-you-build-sortable-table-columns-whose-sort-order-lives-in-the-url)
- [77: How do you sync nuqs state with TanStack Query or SWR fetches?](#77-how-do-you-sync-nuqs-state-with-tanstack-query-or-swr-fetches)
- [78: How do you set up nuqs with React Router v7?](#78-how-do-you-set-up-nuqs-with-react-router-v7)
- [79: How do you set up nuqs with TanStack Router and what are its limits?](#79-how-do-you-set-up-nuqs-with-tanstack-router-and-what-are-its-limits)
- [80: Which adapters are deprecated and why?](#80-which-adapters-are-deprecated-and-why)
- [81: How do you test a component that uses nuqs?](#81-how-do-you-test-a-component-that-uses-nuqs)
- [82: What does the hasMemory prop of NuqsTestingAdapter do?](#82-what-does-the-hasmemory-prop-of-nuqstestingadapter-do)
- [83: How do you assert URL updates in tests with onUrlUpdate?](#83-how-do-you-assert-url-updates-in-tests-with-onurlupdate)
- [84: How do you use withNuqsTestingAdapter with renderHook?](#84-how-do-you-use-withnuqstestingadapter-with-renderhook)
- [85: How do you test that a custom parser round-trips correctly?](#85-how-do-you-test-that-a-custom-parser-round-trips-correctly)
- [86: How do you enable debug logs in nuqs?](#86-how-do-you-enable-debug-logs-in-nuqs)
- [87: Why does useQueryState not update after calling router.push with a new query string?](#87-why-does-usequerystate-not-update-after-calling-routerpush-with-a-new-query-string)
- [88: How do you use the processUrlSearchParams adapter prop?](#88-how-do-you-use-the-processurlsearchparams-adapter-prop)
- [89: How do you keep param order stable in the URL?](#89-how-do-you-keep-param-order-stable-in-the-url)
- [90: How do you infer the TypeScript type of a parser or a group of parsers?](#90-how-do-you-infer-the-typescript-type-of-a-parser-or-a-group-of-parsers)
- [91: How do you type the searchParams prop of a Next.js page when using nuqs?](#91-how-do-you-type-the-searchparams-prop-of-a-nextjs-page-when-using-nuqs)
- [92: How do you migrate from nuqs 1 to nuqs 2?](#92-how-do-you-migrate-from-nuqs-1-to-nuqs-2)
- [93: What replaced queryTypes and nuqs/parsers in nuqs 2?](#93-what-replaced-querytypes-and-nuqsparsers-in-nuqs-2)
- [94: How do you handle Suspense boundaries with nuqs in the Next.js App Router?](#94-how-do-you-handle-suspense-boundaries-with-nuqs-in-the-nextjs-app-router)
- [95: How do you store a date range in the URL?](#95-how-do-you-store-a-date-range-in-the-url)
- [96: How do you store a map viewport like latitude, longitude and zoom in the URL?](#96-how-do-you-store-a-map-viewport-like-latitude-longitude-and-zoom-in-the-url)
- [97: How do you link to the current page with some params changed and others kept?](#97-how-do-you-link-to-the-current-page-with-some-params-changed-and-others-kept)
- [98: When should you not put state in the URL?](#98-when-should-you-not-put-state-in-the-url)
- [99: How do you use nuqs inside a modal or drawer whose open state lives in the URL?](#99-how-do-you-use-nuqs-inside-a-modal-or-drawer-whose-open-state-lives-in-the-url)
- [100: How does nuqs handle encoding of special characters in values?](#100-how-does-nuqs-handle-encoding-of-special-characters-in-values)

### Advanced Questions (101-150)

- [101: How does nuqs batch multiple setter calls into one URL update?](#101-how-does-nuqs-batch-multiple-setter-calls-into-one-url-update)
- [102: How does the internal URL update queue work?](#102-how-does-the-internal-url-update-queue-work)
- [103: Why does nuqs rate-limit calls to the History API?](#103-why-does-nuqs-rate-limit-calls-to-the-history-api)
- [104: How does nuqs decide the throttle time when hooks pass different limitUrlUpdates values?](#104-how-does-nuqs-decide-the-throttle-time-when-hooks-pass-different-limiturlupdates-values)
- [105: How does nuqs keep multiple hooks with the same key in sync?](#105-how-does-nuqs-keep-multiple-hooks-with-the-same-key-in-sync)
- [106: What happens to the setter Promise when updates are throttled?](#106-what-happens-to-the-setter-promise-when-updates-are-throttled)
- [107: How does shallow routing work under the hood in the Next.js App Router?](#107-how-does-shallow-routing-work-under-the-hood-in-the-nextjs-app-router)
- [108: How does an adapter connect nuqs to a router, and what does it have to provide?](#108-how-does-an-adapter-connect-nuqs-to-a-router-and-what-does-it-have-to-provide)
- [109: How would you write a custom adapter for an unsupported router?](#109-how-would-you-write-a-custom-adapter-for-an-unsupported-router)
- [110: Why does the React SPA adapter offer fullPageNavigationOnShallowFalseUpdates?](#110-why-does-the-react-spa-adapter-offer-fullpagenavigationonshallowfalseupdates)
- [111: What is the serverSearch prop of the React adapter for?](#111-what-is-the-serversearch-prop-of-the-react-adapter-for)
- [112: How does createSearchParamsCache use React cache, and what is its scope?](#112-how-does-createsearchparamscache-use-react-cache-and-what-is-its-scope)
- [113: Why can you not call cache get in a client component?](#113-why-can-you-not-call-cache-get-in-a-client-component)
- [114: How do loaders work with Promises and partial prerendering?](#114-how-do-loaders-work-with-promises-and-partial-prerendering)
- [115: How do you design parsers that are bijective, and why does it matter?](#115-how-do-you-design-parsers-that-are-bijective-and-why-does-it-matter)
- [116: What bugs appear when parse and serialize are not inverses of each other?](#116-what-bugs-appear-when-parse-and-serialize-are-not-inverses-of-each-other)
- [117: How would you write a custom parser for a compact encoded object?](#117-how-would-you-write-a-custom-parser-for-a-compact-encoded-object)
- [118: How do you protect against malicious or oversized values in search params?](#118-how-do-you-protect-against-malicious-or-oversized-values-in-search-params)
- [119: Is it safe to trust search params parsed by nuqs on the server?](#119-is-it-safe-to-trust-search-params-parsed-by-nuqs-on-the-server)
- [120: What are the URL length limits to keep in mind with nuqs?](#120-what-are-the-url-length-limits-to-keep-in-mind-with-nuqs)
- [121: How do you keep URLs short when state grows large?](#121-how-do-you-keep-urls-short-when-state-grows-large)
- [122: How do you avoid hydration mismatches with URL state?](#122-how-do-you-avoid-hydration-mismatches-with-url-state)
- [123: How does URL state behave with static rendering and caching in Next.js?](#123-how-does-url-state-behave-with-static-rendering-and-caching-in-nextjs)
- [124: How do server-side param changes affect Next.js data fetching and caching?](#124-how-do-server-side-param-changes-affect-nextjs-data-fetching-and-caching)
- [125: How do you avoid render waterfalls when the server re-renders on every keystroke?](#125-how-do-you-avoid-render-waterfalls-when-the-server-re-renders-on-every-keystroke)
- [126: How do you preserve scroll position and focus during frequent URL updates?](#126-how-do-you-preserve-scroll-position-and-focus-during-frequent-url-updates)
- [127: How do you combine optimistic UI with shallow false updates?](#127-how-do-you-combine-optimistic-ui-with-shallow-false-updates)
- [128: How do you migrate a large app from custom useSearchParams code to nuqs?](#128-how-do-you-migrate-a-large-app-from-custom-usesearchparams-code-to-nuqs)
- [129: How do you handle versioning of URL formats so old shared links keep working?](#129-how-do-you-handle-versioning-of-url-formats-so-old-shared-links-keep-working)
- [130: How do you rename a search param key without breaking existing links?](#130-how-do-you-rename-a-search-param-key-without-breaking-existing-links)
- [131: How do you share a parser schema across a monorepo with client and server packages?](#131-how-do-you-share-a-parser-schema-across-a-monorepo-with-client-and-server-packages)
- [132: How do you structure filter state for a complex dashboard with nuqs?](#132-how-do-you-structure-filter-state-for-a-complex-dashboard-with-nuqs)
- [133: How do you coordinate nuqs URL state with a global store like Zustand?](#133-how-do-you-coordinate-nuqs-url-state-with-a-global-store-like-zustand)
- [134: How would you implement undo and redo using history push with nuqs?](#134-how-would-you-implement-undo-and-redo-using-history-push-with-nuqs)
- [135: How do you handle back and forward navigation correctly with push history?](#135-how-do-you-handle-back-and-forward-navigation-correctly-with-push-history)
- [136: Why does clearOnDefault default to true in nuqs 2, and what are the trade-offs?](#136-why-does-clearondefault-default-to-true-in-nuqs-2-and-what-are-the-trade-offs)
- [137: How does default value handling interact with server-rendered links?](#137-how-does-default-value-handling-interact-with-server-rendered-links)
- [138: How do you handle arrays with separators that may appear inside values?](#138-how-do-you-handle-arrays-with-separators-that-may-appear-inside-values)
- [139: How do you test throttled or debounced URL updates?](#139-how-do-you-test-throttled-or-debounced-url-updates)
- [140: How do you test server-side cache and loader code?](#140-how-do-you-test-server-side-cache-and-loader-code)
- [141: How does nuqs behave in React Strict Mode and concurrent rendering?](#141-how-does-nuqs-behave-in-react-strict-mode-and-concurrent-rendering)
- [142: How do you measure and reduce re-renders caused by URL state?](#142-how-do-you-measure-and-reduce-re-renders-caused-by-url-state)
- [143: How would you use nuqs URL state for analytics or deep linking from emails?](#143-how-would-you-use-nuqs-url-state-for-analytics-or-deep-linking-from-emails)
- [144: How do you handle multi-tab or iframe scenarios with URL state?](#144-how-do-you-handle-multi-tab-or-iframe-scenarios-with-url-state)
- [145: What are the trade-offs between nuqs and TanStack Router built-in search param validation?](#145-what-are-the-trade-offs-between-nuqs-and-tanstack-router-built-in-search-param-validation)
- [146: How do you design URL state for internationalized routes?](#146-how-do-you-design-url-state-for-internationalized-routes)
- [147: How do you handle authentication redirects that must keep search params?](#147-how-do-you-handle-authentication-redirects-that-must-keep-search-params)
- [148: What would you check when a nuqs update causes an infinite render loop?](#148-what-would-you-check-when-a-nuqs-update-causes-an-infinite-render-loop)
- [149: How would you design an accessible search experience backed by URL state?](#149-how-would-you-design-an-accessible-search-experience-backed-by-url-state)
- [150: What are the main limitations of nuqs you should mention in a design review?](#150-what-are-the-main-limitations-of-nuqs-you-should-mention-in-a-design-review)

---

# Easy Questions (1-50)

## 1: What is nuqs?

nuqs is a React library that lets you keep state in the URL query string, the part of the address that comes after the question mark. It gives you a hook that works much like useState, so you read a value and call a setter, and the browser URL changes to match. nuqs works with Next.js, plain React apps built with Vite, React Router and TanStack Router. The current major version is 2.

## 2: What problem does nuqs solve compared to useState?

useState keeps its value in component memory. That value is lost when the page reloads, it is not part of the address, and it cannot be bookmarked. nuqs stores the value in the URL instead, so the state survives a refresh and can be copied from the address bar. You still get the same getter and setter pattern you already know from useState.

## 3: Why would you store UI state in the URL?

Good candidates are things that describe what the user is looking at, such as a search term, the current page, the selected tab or active filters. When this state lives in the URL, a reload brings the user back to the same view, and the back button can move between views. The URL is also readable on the server, so the server can render the same view on the first request.

## 4: How do you install nuqs?

Install it from npm with your package manager of choice. After that, add an adapter for your framework and wrap your app in it, as covered in the next questions.

```bash
npm install nuqs
# or
pnpm add nuqs
```

## 5: Which frameworks and routers does nuqs support?

nuqs supports Next.js with the App Router or the Pages Router (version 14.2 or newer), plain React single page apps built with Vite (React 18.3 or 19), and React Router v7. TanStack Router is also supported, but its adapter is still marked experimental. Each framework has its own adapter, so you import the one that matches your setup.

## 6: What is an adapter in nuqs?

An adapter is a small component that connects nuqs to the router your app uses. nuqs reads and writes the URL through it, so the hooks need an adapter to reach the address bar. Each framework has its own adapter, imported from a path under nuqs/adapters. You add it once near the root of your app, and every nuqs hook below it then works.

## 7: How do you set up nuqs in the Next.js App Router?

Import NuqsAdapter from nuqs/adapters/next/app and wrap the children inside the body of app/layout.tsx. Client components that call nuqs hooks should start with the 'use client' directive, as usual for hooks in the App Router.

```tsx
import { NuqsAdapter } from "nuqs/adapters/next/app";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <NuqsAdapter>{children}</NuqsAdapter>
      </body>
    </html>
  );
}
```

## 8: How do you set up nuqs in the Next.js Pages Router?

Import NuqsAdapter from nuqs/adapters/next/pages and wrap the page component in pages/_app.tsx. Every page then gets access to the nuqs hooks.

```tsx
import type { AppProps } from "next/app";
import { NuqsAdapter } from "nuqs/adapters/next/pages";

export default function App({ Component, pageProps }: AppProps) {
  return (
    <NuqsAdapter>
      <Component {...pageProps} />
    </NuqsAdapter>
  );
}
```

## 9: How do you set up nuqs in a plain React app built with Vite?

Use the adapter from nuqs/adapters/react and wrap your root component in src/main.tsx. The adapter reads the browser URL directly, so no router-specific setup is needed.

```tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { NuqsAdapter } from "nuqs/adapters/react";
import App from "./App";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <NuqsAdapter>
      <App />
    </NuqsAdapter>
  </StrictMode>,
);
```

## 10: What does the useQueryState hook return?

useQueryState returns a tuple of two items, just like useState: the current value and a setter function. The value comes from the matching search param in the URL, and the setter writes a new value back to the URL. Without a parser, the value is a string or null.

```tsx
const [search, setSearch] = useQueryState("search");
// search: string | null
// setSearch('shoes') writes ?search=shoes to the URL
```

## 11: What value does useQueryState return when the key is missing from the URL?

It returns null. The same thing happens when the value is present but the parser cannot read it. If you want a fallback instead of null, attach a default to the parser with withDefault (see question 17).

## 12: How do you remove a search param from the URL with nuqs?

Call the setter with null. nuqs removes the key from the query string, and the hook value becomes null, or the default if you set one.

```tsx
const [search, setSearch] = useQueryState("search");

setSearch(null); // removes search from the URL
```

## 13: What is a parser in nuqs?

A parser tells nuqs how to convert between the string stored in the URL and a typed JavaScript value. It has a parse step that turns a string into a value and a serialize step that turns the value back into a string. You pass it as the second argument to useQueryState, and its type becomes the type of the state. nuqs ships built-in parsers such as parseAsString and parseAsInteger, and you can write your own.

```tsx
import { useQueryState, parseAsInteger } from "nuqs";

const [page, setPage] = useQueryState("page", parseAsInteger);
// page: number | null
```

## 14: How do you read a number from the URL with parseAsInteger?

Pass parseAsInteger as the second argument to useQueryState. nuqs converts the string in the URL into a number, so ?page=3 gives you the number 3 instead of the string "3".

```tsx
"use client";

import { useQueryState, parseAsInteger } from "nuqs";

export function Pager() {
  const [page, setPage] = useQueryState("page", parseAsInteger);

  return (
    <>
      <p>Page {page ?? 1}</p>
      <button onClick={() => setPage(2)}>Go to page 2</button>
    </>
  );
}
```

## 15: What is the difference between parseAsInteger and parseAsFloat?

Both parsers turn a URL string into a number, but they target different kinds of values. parseAsInteger is meant for whole numbers, such as page numbers, ids and counts. parseAsFloat is meant for decimal numbers, such as a price filter or a rating threshold.

```tsx
const [page] = useQueryState("page", parseAsInteger); // ?page=2 gives 2
const [minRating] = useQueryState("minRating", parseAsFloat); // ?minRating=4.5 gives 4.5
```

## 16: How does parseAsBoolean work?

parseAsBoolean maps the URL strings 'true' and 'false' to JavaScript booleans. Any other value is read as null. Setting the state to true writes ?compact=true to the URL, and setting it to false writes ?compact=false. Without a default, a missing key still gives null, so use withDefault if you always want a boolean.

```tsx
const [compact, setCompact] = useQueryState("compact", parseAsBoolean);

setCompact(true); // ?compact=true
```

## 17: What does withDefault do?

withDefault attaches a fallback value to a parser. The hook returns that fallback when the key is missing from the URL or when the value cannot be parsed. Setting the state to null also makes the hook return the default, because the key is removed.

```tsx
const [sort, setSort] = useQueryState(
  "sort",
  parseAsString.withDefault("newest"),
);
// sort is 'newest' when the URL has no sort param
```

## 18: How does withDefault change the TypeScript type of the state?

Without a default, the state type includes null, so a parseAsInteger value has the type number | null. With withDefault, null is removed from the type, so the value is always a number. This means your components can use the value directly without null checks.

```tsx
const [page] = useQueryState("page", parseAsInteger);
// type: number | null

const [pageOrOne] = useQueryState("page", parseAsInteger.withDefault(1));
// type: number
```

## 19: Does withDefault write the default value into the URL?

No. When the key is missing, the hook returns the default in memory and the URL stays clean. The default only ends up in the URL if you set it yourself, and nuqs 2 removes the key again when you set the default value, because clearOnDefault is on by default. In short, the default is a fallback and not a stored value.

## 20: How do you use a functional update with the nuqs setter?

Pass a function to the setter instead of a plain value. nuqs calls the function with the current value and writes the value it returns. This is useful when the next value depends on the previous one, such as incrementing a counter.

```tsx
const [count, setCount] = useQueryState("count", parseAsInteger.withDefault(0));

setCount((prev) => prev + 1); // ?count=1, then ?count=2 on the next call
```

## 21: What does the setter function return?

The setter returns a Promise that resolves with a URLSearchParams object once the URL has been updated. You can await it when the code that runs next needs the new URL to already be in place.

```tsx
const [, setQuery] = useQueryState("q");

async function clearSearch() {
  const params = await setQuery(null);
  console.log(params.toString()); // the query string without q
}
```

## 22: What is the useQueryStates hook used for?

useQueryStates manages several search params as one object. You pass an object that maps each key to a parser, and the hook returns an object with the current values plus a single setter for all of them. It suits a group of related values, such as the fields of a filter form, because the state lives in one place. Each key still appears as its own param in the URL.

```tsx
import { useQueryStates, parseAsInteger, parseAsString } from "nuqs";

const [{ page, q }, setParams] = useQueryStates({
  page: parseAsInteger,
  q: parseAsString,
});
```

## 23: How do you update several search params at once with useQueryStates?

Call the setter with an object that contains only the keys you want to change. nuqs writes those keys together and leaves every other key as it was, so you do not have to pass the full state each time.

```tsx
setParams({ page: 1, q: "shoes" });
// page and q change, any other params stay the same
```

## 24: What is the default history mode for URL updates?

The default is 'replace'. Each update replaces the current entry in the browser history instead of adding a new one. This keeps the back button from stepping through every small change, such as each letter typed into a search box.

```tsx
const [q, setQ] = useQueryState("q");

setQ("shoes"); // replaces the current history entry
```

## 25: How do you create a new browser history entry on each update?

Set history to 'push' in the options. You can pass it in the setter's second argument, and each update then adds a new entry to the browser history. The back button will then return to the previous value. This suits changes the user would expect to undo with the back button, such as moving to a different view.

```tsx
const [tab, setTab] = useQueryState("tab");

setTab("billing", { history: "push" });
```

## 26: What does the shallow option mean in nuqs?

The shallow option controls whether a URL update also asks the server for new data. The default is `true`, so nuqs changes the URL on the client only and the server is not contacted. Setting `shallow: false` tells the framework to notify the server, so in Next.js the server components re-render for the new URL.

```tsx
const [query, setQuery] = useQueryState(
  "q",
  parseAsString.withOptions({ shallow: false }),
);
```

## 27: What does the scroll option do?

The scroll option controls whether the page scrolls after a URL update. It defaults to `false`, so the page keeps its current position. Set it to `true` when a change should scroll the page to the top, such as moving to a new page of results.

```tsx
const [page, setPage] = useQueryState("page", parseAsInteger.withDefault(1));

setPage(2, { scroll: true });
```

## 28: How do you set options on a single parser with withOptions?

Every parser has a `withOptions` method that returns a new parser with the options attached, such as `history` or `shallow`. Because the options travel with the parser, every hook that uses that parser gets the same behavior. This is handy for a key that should always create a history entry when it changes.

```tsx
const pageParser = parseAsInteger
  .withDefault(1)
  .withOptions({ history: "push" });

const [page, setPage] = useQueryState("page", pageParser);
```

## 29: What is parseAsStringLiteral and when would you use it?

`parseAsStringLiteral` takes a list of allowed strings and only accepts values from that list. The state type becomes a union of the listed strings, so TypeScript catches typos at compile time. Use it for values with a fixed set of options, such as a sort direction or a view mode. Any other value in the URL is treated as invalid.

```tsx
const sortOrders = ["asc", "desc"] as const;

const [order, setOrder] = useQueryState(
  "order",
  parseAsStringLiteral(sortOrders).withDefault("asc"),
);
```

## 30: How do you parse a TypeScript enum from the URL?

Use `parseAsStringEnum` with the enum type as the generic and the enum values as the list. The URL holds the enum's string value, and the hook returns the enum member. Use string enums here, since the URL can only hold plain text.

```ts
import { parseAsStringEnum } from "nuqs";

enum Theme {
  Light = "light",
  Dark = "dark",
}

const themeParser = parseAsStringEnum<Theme>(Object.values(Theme)).withDefault(
  Theme.Light,
);
```

## 31: What is parseAsNumberLiteral?

`parseAsNumberLiteral` is the number version of `parseAsStringLiteral`. It only accepts the numbers you list, and the state type becomes a union of those numbers. Values outside the list are parsed as invalid, so the hook returns `null` or the default if you set one.

```ts
import { parseAsNumberLiteral } from "nuqs";

const pageSizeParser = parseAsNumberLiteral([10, 25, 50] as const).withDefault(
  10,
);
```

## 32: How do you store an array of values in a single search param?

Use `parseAsArrayOf` with an item parser. The items are joined with a comma by default, so the whole list lives under one key such as `?tags=react,nuqs`. Set `withDefault([])` so the hook always returns an array.

```tsx
const [tags, setTags] = useQueryState(
  "tags",
  parseAsArrayOf(parseAsString).withDefault([]),
);

setTags(["react", "nuqs"]); // URL: ?tags=react,nuqs
```

## 33: What is parseAsNativeArrayOf and how does it differ from parseAsArrayOf?

`parseAsNativeArrayOf` (added in nuqs 2.7) stores each item under a repeated key, so `?tag=a&tag=b` becomes `['a', 'b']`. With no key in the URL, it returns an empty array when you set `withDefault([])`. `parseAsArrayOf` packs all items into one value with a separator, such as `?tag=a,b`. Prefer the native version when item values may contain commas.

```tsx
const [tags, setTags] = useQueryState(
  "tag",
  parseAsNativeArrayOf(parseAsString).withDefault([]),
);

setTags(["a", "b"]); // URL: ?tag=a&tag=b
```

## 34: Which date parsers does nuqs provide?

nuqs provides `parseAsIsoDateTime` for a full ISO 8601 date and time string. It also provides `parseAsIsoDate` (added in 2.1) for a date without a time, which is stored as midnight UTC. `parseAsTimestamp` stores the value as milliseconds since the Unix epoch.

```tsx
const [from, setFrom] = useQueryState("from", parseAsIsoDate);

setFrom(new Date("2026-12-01")); // URL: ?from=2026-12-01
```

## 35: What is parseAsIndex used for?

`parseAsIndex` converts between a one-based number in the URL and a zero-based number in your code. This suits values people read in the address bar, such as a step or slide number, because `?step=1` means the first step. The state is `0` in code for that same step.

```tsx
const [step, setStep] = useQueryState("step", parseAsIndex.withDefault(0));

// URL ?step=1 gives step 0 in code
```

## 36: What is parseAsHex?

`parseAsHex` is a parser for values written in hexadecimal notation. It reads the hex text from the URL and gives your code a number, which keeps IDs and similar values short. Use it when a hex form reads better in the URL than a decimal one.

## 37: What happens when the URL contains a value that the parser cannot parse?

The parser returns `null` for input it does not accept, and the hook then returns `null` as its state. If the parser has a default through `withDefault`, the hook returns the default instead. Invalid URLs therefore do not crash the component, but code should still handle `null` when no default is set.

```tsx
const [page] = useQueryState("page", parseAsInteger);
// URL ?page=abc gives page === null

const [pageOrOne] = useQueryState("page", parseAsInteger.withDefault(1));
// URL ?page=abc gives pageOrOne === 1
```

## 38: Why does nuqs work only in client components on Next.js?

The hooks rely on React state and read or write the browser URL, so they can only run in client components. The main nuqs entry point is marked as a client module, so Next.js treats it as client code. To read the same values on the server, use the helpers from `nuqs/server` inside a page or other server code.

## 39: What is the difference between importing from nuqs and from nuqs/server?

The `nuqs` entry point holds the client hooks such as `useQueryState` and `useQueryStates`, plus the adapters, and it is marked as client code. The `nuqs/server` entry point has the parsers too, along with server helpers such as `createSearchParamsCache`, `createLoader`, `createSerializer` and the `SearchParams` type. Use `nuqs/server` in server components, route handlers and other server code.

```ts
import { parseAsInteger } from "nuqs/server";
import { createSearchParamsCache } from "nuqs/server";
```

## 40: Is nuqs ESM-only?

Yes. Since nuqs 2.0 the package is ESM-only, so CommonJS code cannot load it with `require`. Modern bundlers and ESM projects can import it normally. A CommonJS project can load it with a dynamic import inside an async function.

```js
async function loadNuqs() {
  const { useQueryState } = await import("nuqs");
  return useQueryState;
}
```

## 41: Which Next.js version does nuqs 2 require?

nuqs 2 requires Next.js 14.2 or later. This applies to both the App Router and the Pages Router. Older Next.js versions need nuqs 1 instead.

## 42: How do you build a search input that syncs with the URL?

Create a string state with `useQueryState` and use its value as the input's value. Each change updates the URL key, so the search term survives a refresh and can be shared. Setting an empty string removes the key, because the default is an empty string.

```tsx
"use client";

import { parseAsString, useQueryState } from "nuqs";

export function ProductSearch() {
  const [query, setQuery] = useQueryState("q", parseAsString.withDefault(""));

  return (
    <input
      type="search"
      value={query}
      onChange={(event) => setQuery(event.target.value)}
      placeholder="Search products"
    />
  );
}
```

## 43: How do you build pagination state with nuqs?

Store the current page as an integer with a default of `1`. The buttons call the setter with the next or previous page, and the page number stays in the URL. Going back to page 1 removes the key from the URL, so the first page keeps a clean address.

```tsx
"use client";

import { parseAsInteger, useQueryState } from "nuqs";

export function Pagination({ totalPages }: { totalPages: number }) {
  const [page, setPage] = useQueryState("page", parseAsInteger.withDefault(1));

  return (
    <nav>
      <button onClick={() => setPage(page - 1)} disabled={page <= 1}>
        Previous
      </button>
      <span>
        Page {page} of {totalPages}
      </span>
      <button onClick={() => setPage(page + 1)} disabled={page >= totalPages}>
        Next
      </button>
    </nav>
  );
}
```

## 44: How do you build a tab component whose active tab lives in the URL?

Store the active tab with `parseAsStringLiteral` so only known tab names can appear in the URL. Set a default tab, then render the buttons from the same list. Using history `push` for tab changes lets the back button return to the previous tab.

```tsx
"use client";

import { parseAsStringLiteral, useQueryState } from "nuqs";

const tabs = ["overview", "reviews", "settings"] as const;

export function ProfileTabs() {
  const [tab, setTab] = useQueryState(
    "tab",
    parseAsStringLiteral(tabs).withDefault("overview"),
  );

  return (
    <div role="tablist">
      {tabs.map((name) => (
        <button
          key={name}
          role="tab"
          aria-selected={tab === name}
          onClick={() => setTab(name, { history: "push" })}
        >
          {name}
        </button>
      ))}
    </div>
  );
}
```

## 45: Can two components use the same search param key at the same time?

Yes. Hooks that use the same key stay in sync because nuqs uses an internal emitter, so when one hook updates the key, the other hook receives the new value. This is useful when a filter bar and a results header both need the same value. Use the same parser for a shared key, since mismatched parsers or defaults can produce confusing values.

## 46: How does nuqs compare to calling useSearchParams and router.push yourself?

With `useSearchParams` and `router.push`, you read the raw string, convert it to the right type, handle missing or invalid values, and rebuild the query string on every update. nuqs moves those steps into parsers and hooks, so the component code stays short and the types stay correct. The setter for one key changes only that key, and the parser, default and history options are declared in one place instead of at every call site.

## 47: What is clearOnDefault?

`clearOnDefault` controls what happens when you set a value equal to the parser's default. In nuqs 2 it is `true` by default, so the key is removed from the URL and links stay clean. In nuqs 1 it was `false`. Equality uses `===` unless the parser defines its own `eq`, which the array and date parsers do.

```tsx
const [page, setPage] = useQueryState("page", parseAsInteger.withDefault(1));

setPage(1); // ?page is removed from the URL
```

## 48: What are the benefits of shareable URLs for users?

Because the state lives in the URL, a user can copy the link and send it to someone else, and that person sees the same view. Bookmarks and browser history keep the state too, so reloads and the back button behave as expected. Search terms, filters and tabs become things people can paste into chat or email. Support teams can also ask for the exact link when they need to reproduce a problem.

## 49: Does nuqs re-render the whole page when a search param changes?

No. With the default `shallow: true`, nuqs updates the URL on the client, and only the components that read that state re-render. The server is not asked for new data, so server components and `getServerSideProps` do not run again. Set `shallow` to `false` only when the server needs to see the change.

## 50: What are the main features that make nuqs type-safe?

The parser decides the TypeScript type, so the state is typed from the start. `withDefault` removes `null` from the type, and literal and enum parsers limit values to an allowed set. Invalid text in the URL becomes `null` instead of a wrong type, and `inferParserType` lets you pull the type out of a parser for use elsewhere.

```tsx
const [sort, setSort] = useQueryState(
  "sort",
  parseAsStringLiteral(["newest", "price"] as const).withDefault("newest"),
);

// sort is typed as 'newest' | 'price' and is never null
// setSort('rating') is a type error
```

# Moderate Questions (51-100)

## 51: How do you read search params in a Next.js server component with createSearchParamsCache?

Define your parsers once, then pass them to `createSearchParamsCache`. In the page, await `cache.parse(searchParams)` and the page receives typed values. In Next 15 and later, the page `searchParams` prop is a Promise, and `parse` accepts that Promise directly.

```ts
// app/products/search-params.ts
import {
  createSearchParamsCache,
  parseAsInteger,
  parseAsString,
} from "nuqs/server";

export const productSearchParams = {
  q: parseAsString.withDefault(""),
  page: parseAsInteger.withDefault(1),
};

export const searchParamsCache = createSearchParamsCache(productSearchParams);
```

```tsx
// app/products/page.tsx
import type { SearchParams } from "nuqs/server";
import { searchParamsCache } from "./search-params";

type PageProps = {
  searchParams: Promise<SearchParams>;
};

export default async function ProductsPage({ searchParams }: PageProps) {
  const { q, page } = await searchParamsCache.parse(searchParams);
  return (
    <h1>
      Results for {q}, page {page}
    </h1>
  );
}
```

## 52: What is the difference between parse, get and all on a search params cache?

`parse(searchParams)` is the step that reads the raw URL values, runs your parsers, applies defaults, and returns the typed object. It is called once in the page. `get(key)` and `all()` read from that same cache, so child server components can pick up a single value or every value without receiving them as props. Both only work inside server components rendered in the same request, after the page has called `parse`.

```tsx
// app/products/components/current-query.tsx
import { searchParamsCache } from "../search-params";

export function CurrentQuery() {
  const q = searchParamsCache.get("q");
  return <p>Searching for: {q}</p>;
}
```

## 53: Why must createSearchParamsCache parse be called in the page and not in the layout?

Next.js passes `searchParams` to page components only, not to layouts. Layouts can be shared across many pages and do not get the query string of the current request, so there is nothing for `parse` to read there. The cache is also scoped to a single request, so the parse has to happen in the page render that the child components belong to. Put `parse` in `page.tsx`, then let any nested server component call `get` or `all`.

## 54: How do you share parser definitions between client and server code?

Keep the parser map in its own module, such as `lib/search-params.ts`, and import the parsers from `nuqs/server`. The same parsers can be imported from `nuqs`, so client hooks and server caches can both use the same map. The server cache and the client hook then agree on types, defaults and key names.

```ts
// lib/search-params.ts
import {
  createSearchParamsCache,
  parseAsInteger,
  parseAsString,
} from "nuqs/server";

export const searchParams = {
  q: parseAsString.withDefault(""),
  page: parseAsInteger.withDefault(1),
};

export const searchParamsCache = createSearchParamsCache(searchParams);
```

```tsx
"use client";
import { useQueryStates } from "nuqs";
import { searchParams } from "@/lib/search-params";

export function SearchBox() {
  const [{ q }, setParams] = useQueryStates(searchParams);
  return (
    <input
      value={q}
      onChange={(e) => setParams({ q: e.target.value, page: null })}
    />
  );
}
```

## 55: What is createLoader and when would you use it instead of a cache?

`createLoader` builds a function that reads search params from any input you give it, such as a URL string, a `URL`, a `Request`, or a plain record. The cache is built for the Next.js page render, where Next has already handed you `searchParams`. A loader fits code outside that render, such as route handlers, API routes, `getServerSideProps`, React Router loaders, and server functions.

```ts
// app/api/products/route.ts
import { createLoader, parseAsInteger, parseAsString } from "nuqs/server";

const loadSearchParams = createLoader({
  q: parseAsString.withDefault(""),
  page: parseAsInteger.withDefault(1),
});

export async function GET(request: Request) {
  const { q, page } = await loadSearchParams(request);
  return Response.json({ q, page });
}
```

## 56: What does the strict option do on a loader?

By default, a loader is lenient. An invalid value becomes `null`, or the default if you set one. Passing `{ strict: true }` makes the loader throw when a value cannot be parsed, which lets you return a clear error response instead of quietly using fallback data. Strict mode is available from nuqs 2.5.

```ts
import { createLoader, parseAsInteger } from "nuqs/server";

const loadSearchParams = createLoader({ page: parseAsInteger.withDefault(1) });

export async function GET(request: Request) {
  try {
    const { page } = await loadSearchParams(request, { strict: true });
    return Response.json({ page });
  } catch {
    return Response.json({ error: "Invalid search params" }, { status: 400 });
  }
}
```

## 57: How do you use createSerializer to build links with search params?

`createSerializer` takes the same parser map and returns a function that turns typed values into a query string. You can pass only the values, which gives you a string like `?q=shoe&page=2`, or pass a base string, URL or `URLSearchParams` as the first argument. When you set a key to `null` in the values, that key is removed from the base. This keeps link generation in one place, so the keys and types always match the parsers.

```ts
// lib/search-params.ts
import { createSerializer, parseAsInteger, parseAsString } from "nuqs/server";

export const searchParams = {
  q: parseAsString,
  page: parseAsInteger,
};

export const serializeSearch = createSerializer(searchParams);

serializeSearch({ q: "shoe", page: 2 }); // "?q=shoe&page=2"
serializeSearch("/products?sort=price", { page: null }); // base keeps sort, page is removed
```

## 58: How do you combine createSerializer with the Next.js Link component?

Pass the serializer's output to the `href` of `Link`. Using a base path such as `/products` gives you a full, crawlable link that works without JavaScript. Because the serializer is not a hook, you can call it in a server component to build links from server-side data, such as a list of category links or pagination links.

```tsx
import Link from "next/link";
import { serializeSearch } from "@/lib/search-params";

export function CategoryLinks() {
  const categories = ["shoes", "bags", "hats"];

  return (
    <nav>
      {categories.map((category) => (
        <Link
          key={category}
          href={serializeSearch("/products", { q: category, page: 1 })}
        >
          {category}
        </Link>
      ))}
    </nav>
  );
}
```

## 59: How do you use urlKeys to shorten keys in the URL?

The `urlKeys` option maps the names you use in code to shorter names in the URL. Your code keeps readable keys such as `minPrice`, while the URL shows `min`. You pass the map to `useQueryStates`, and the same map must be passed to any cache, loader or serializer that reads the same URL, or the server and client will disagree about which key is which.

```tsx
"use client";
import { parseAsInteger, parseAsString, useQueryStates } from "nuqs";

const urlKeys = { minPrice: "min", maxPrice: "max" } as const;

export function PriceFilter() {
  const [filters, setFilters] = useQueryStates(
    {
      minPrice: parseAsInteger,
      maxPrice: parseAsInteger,
      brand: parseAsString,
    },
    { urlKeys },
  );

  return (
    <button onClick={() => setFilters({ minPrice: 10, maxPrice: 50 })}>
      Set price
    </button>
  );
}
// URL after click: ?min=10&max=50
```

Keep the `urlKeys` object in a shared module next to the parsers so the server and client never drift apart.

## 60: How do you trigger a server re-render when a search param changes?

Set `shallow: false` on the parser or on the individual update. With `shallow: false`, nuqs tells the framework about the URL change, so Next.js re-renders the server components for the new `searchParams`. In the Pages Router, the same option makes the page run its data fetching again. The default `shallow: true` only changes the URL in the browser, so the server does not see the new values.

```tsx
"use client";
import { parseAsInteger, useQueryState } from "nuqs";

export function Pagination() {
  const [page, setPage] = useQueryState(
    "page",
    parseAsInteger.withDefault(1).withOptions({ shallow: false }),
  );

  return (
    <button onClick={() => setPage((p) => p + 1)}>Next page ({page})</button>
  );
}
```

## 61: How do you show a loading state while the server re-renders after a URL update?

The hook value changes right away, so the input or control feels responsive. The server response arrives later, which is the part you want to show as loading. Wire the hook to a React transition, then read the `isPending` flag from `useTransition` and use it to dim the results or show a spinner. The setup for this is covered in the startTransition question that follows.

```tsx
<ul className={isPending ? "opacity-50 transition-opacity" : undefined}>
  {products.map((product) => (
    <li key={product.id}>{product.name}</li>
  ))}
</ul>
```

## 62: How do you use startTransition with nuqs?

Create a transition with `useTransition`, then pass its `startTransition` function in the parser's `withOptions`. Updates made through the hook run inside that transition, so React marks the server re-render as a transition and `isPending` is `true` until the new content arrives. Remember to set `shallow: false` as well, because the transition on its own does not send a request to the server.

```tsx
"use client";
import { useTransition } from "react";
import { parseAsString, useQueryState } from "nuqs";

export function ProductSearch() {
  const [isPending, startTransition] = useTransition();
  const [q, setQ] = useQueryState(
    "q",
    parseAsString
      .withDefault("")
      .withOptions({ shallow: false, startTransition }),
  );

  return (
    <>
      <input value={q} onChange={(e) => setQ(e.target.value)} />
      {isPending && <span>Updating results...</span>}
    </>
  );
}
```

## 63: Why did nuqs 2 stop setting shallow false automatically when startTransition is passed?

In nuqs 1, passing `startTransition` also switched on `shallow: false`, so a transition always meant a server request. In nuqs 2 that link was removed, and the two options are now independent. Making the server round trip an explicit choice means a transition used only for client-side UI does not send an unexpected request to the server. If you upgrade from v1 and rely on the server re-render, add `shallow: false` yourself.

```tsx
// nuqs 1 behaviour: startTransition implied shallow: false
// nuqs 2: set it explicitly
parseAsString.withDefault("").withOptions({ shallow: false, startTransition });
```

## 64: What is limitUrlUpdates?

`limitUrlUpdates` controls how often nuqs writes to the URL. Browsers limit how fast the History API can be called, and Safari is especially strict, so nuqs throttles writes by default, using a 50 ms interval (120 ms in Safari). You can replace that default with `throttle(ms)` or `debounce(ms)`, both imported from `nuqs`. The hook value still updates immediately on every call. Only the URL write, and any server request that follows it, is rate limited.

```tsx
import { debounce, parseAsString, useQueryState } from "nuqs";

const [q, setQ] = useQueryState(
  "q",
  parseAsString.withDefault("").withOptions({ limitUrlUpdates: debounce(300) }),
);
```

## 65: What is the difference between throttle and debounce in limitUrlUpdates?

`throttle(ms)` sends the first update right away, then allows at most one more update per interval. It suits continuous input like a slider, where you want the URL to follow the user during a drag. `debounce(ms)` waits until the value stops changing for the given time, then writes once. It suits typing, where only the final value matters. Throttle gives you feedback while the user is still acting, and debounce saves work until they pause.

```tsx
import { debounce, parseAsInteger, throttle, useQueryState } from "nuqs";

// Slider: update the URL during the drag, at most every 100 ms
const [volume, setVolume] = useQueryState(
  "volume",
  parseAsInteger
    .withDefault(50)
    .withOptions({ limitUrlUpdates: throttle(100) }),
);

// Search box: wait until typing pauses for 300 ms
const [q, setQ] = useQueryState(
  "q",
  parseAsString.withDefault("").withOptions({ limitUrlUpdates: debounce(300) }),
);
```

## 66: When should you debounce URL updates for a search input?

Debounce when each URL change triggers expensive work, such as a server re-render with `shallow: false` or a network request for results. Without it, every keystroke sends a new request, and the responses can arrive out of order. With a debounce, the input still responds on every keystroke, and only the settled value reaches the URL and the server. A debounce of around 300 ms is a common starting point for search, but you should tune it for your data source.

```tsx
const [q, setQ] = useQueryState(
  'q',
  parseAsString.withDefault('').withOptions({
    shallow: false,
    limitUrlUpdates: debounce(300),
  })
)

<input value={q} onChange={(e) => setQ(e.target.value)} />
```

## 67: What happened to the throttleMs option?

`throttleMs` was the older way to set the URL update interval. It was deprecated in nuqs 2.5, and you should replace it with `limitUrlUpdates: throttle(ms)`. The new option is more flexible, because it also lets you use `debounce` and keeps the rate limit next to the parser that needs it. Replace the old value with the matching throttle call when you upgrade.

```tsx
// Deprecated
parseAsString.withOptions({ throttleMs: 300 });

// Current
parseAsString.withOptions({ limitUrlUpdates: throttle(300) });
```

## 68: How do you set global default options for all hooks?

Pass a `defaultOptions` object to the adapter, which is the component that wraps your app. The object accepts the same options as a hook, such as `history`, `shallow`, `scroll`, `clearOnDefault` and `limitUrlUpdates`, and it applies them to every hook under that adapter. This is available from nuqs 2.5. Options set on an individual parser or hook call are more specific, so they take precedence for that hook.

```tsx
// app/layout.tsx
import type { ReactNode } from "react";
import { throttle } from "nuqs";
import { NuqsAdapter } from "nuqs/adapters/next/app";

export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    <html lang="en">
      <body>
        <NuqsAdapter
          defaultOptions={{ history: "push", limitUrlUpdates: throttle(100) }}
        >
          {children}
        </NuqsAdapter>
      </body>
    </html>
  );
}
```

## 69: How does parseAsJson work and why does it need a validator?

`parseAsJson` stores a value as JSON text in one search param. When the URL is read, the parser decodes the JSON and passes the result to a validator. The validator is required in nuqs 2 because the URL is user input, so the decoded object can have any shape. Without a validator, the hook would return a value that TypeScript believes is typed, but that might be missing fields or hold the wrong types. A validator either checks the value and returns it, or returns `null` or throws for bad input, and nuqs then falls back to the default.

## 70: How do you validate JSON search params with Zod or another Standard Schema library?

Pass a Standard Schema, such as a Zod schema, to `parseAsJson`. The schema checks the decoded JSON, and `z.infer` gives you the matching TypeScript type. Bad JSON or a value that does not match the schema becomes `null`, so the default from `withDefault` is used. Valibot and ArkType schemas work the same way.

```tsx
"use client";
import { z } from "zod";
import { parseAsJson, useQueryState } from "nuqs";

const FilterSchema = z.object({
  field: z.enum(["price", "rating"]),
  min: z.number().nonnegative(),
});

type Filter = z.infer<typeof FilterSchema>;

export function FilterEditor() {
  const [filter, setFilter] = useQueryState(
    "filter",
    parseAsJson(FilterSchema).withDefault({ field: "price", min: 0 }),
  );
  // filter is typed as Filter, never as unknown
  return (
    <button
      onClick={() => setFilter({ field: "rating", min: 4 } satisfies Filter)}
    >
      Filter by rating ({filter.field})
    </button>
  );
}
```

## 71: How do you write a custom parser with createParser?

`createParser` takes two functions. `parse` turns the URL string into your type, and returns `null` for input it cannot read. `serialize` turns your value back into a string for the URL. The result is a parser builder, so you can add `withDefault` and `withOptions` to it like any built-in parser. Keep `parse` and `serialize` as exact inverses of each other, so a value written to the URL reads back the same way.

```tsx
// lib/parsers.ts
import { createParser } from "nuqs";

export const parseAsPoint = createParser({
  parse(value) {
    const [lat, lng] = value.split(",").map(Number);
    if (Number.isNaN(lat) || Number.isNaN(lng)) return null;
    return { lat, lng };
  },
  serialize(value) {
    return `${value.lat},${value.lng}`;
  },
  eq(a, b) {
    return a.lat === b.lat && a.lng === b.lng;
  },
});

// Usage: ?at=51.5,-0.12
// const [point, setPoint] = useQueryState('at', parseAsPoint.withDefault({ lat: 0, lng: 0 }))
```

## 72: When do you need the eq option on a custom parser?

Add `eq` when your values are objects, arrays or dates, because `===` compares object identity. Each parse creates a new object, so two equal points would never be `===` to each other. nuqs uses equality when it checks whether a value matches the default, so without `eq` the default never matches and `clearOnDefault` does not remove the key. The built-in array and date parsers already define `eq`, so you only need it for your own types.

## 73: How do clearOnDefault and custom equality work together?

With `clearOnDefault` enabled, which is the default in nuqs 2, setting a value that equals the default removes the key from the URL. Equality decides what "equals" means. If your parser returns objects and has no `eq`, a value that matches the default is never seen as equal, and the default value stays in the URL. Define `eq` on the parser so equal objects match, or turn `clearOnDefault` off for that parser if you want the default value to always appear in the URL.

```ts
import { createParser } from "nuqs";

const parseAsPoint = createParser({
  parse: (value) => {
    const [lat, lng] = value.split(",").map(Number);
    return Number.isNaN(lat) || Number.isNaN(lng) ? null : { lat, lng };
  },
  serialize: (value) => `${value.lat},${value.lng}`,
  eq: (a, b) => a.lat === b.lat && a.lng === b.lng,
}).withDefault({ lat: 0, lng: 0 });

// Setting { lat: 0, lng: 0 } now removes ?at= from the URL.
// To keep it visible instead, add .withOptions({ clearOnDefault: false }).
```

## 74: How do you reset all filters at once with useQueryStates?

Call the setter with `null`. For `useQueryStates`, that clears every key the hook manages, and each value falls back to its default. Keys owned by other hooks, such as pagination or a separate sort, are left alone. Keep unrelated state in a different `useQueryStates` or `useQueryState` call so a reset only touches the filters.

```tsx
"use client";
import { parseAsInteger, parseAsString, useQueryStates } from "nuqs";

export function FilterBar() {
  const [filters, setFilters] = useQueryStates({
    q: parseAsString.withDefault(""),
    brand: parseAsString,
    minPrice: parseAsInteger,
  });

  return (
    <div>
      <input
        value={filters.q}
        onChange={(e) => setFilters({ q: e.target.value })}
      />
      <button onClick={() => setFilters(null)}>Reset filters</button>
    </div>
  );
}
```

## 75: How do you build a filter panel for a product list with nuqs?

Put all filter fields into one parser map and read it with `useQueryStates`. Each control writes its own key, and unchecked or empty values are set to `null` so their keys disappear from the URL. Since the filters live in the URL, the product list can be shared and reloaded with the same results. Fetch the list from the current values, for example with TanStack Query, so the data follows the URL.

```tsx
"use client";
import {
  parseAsBoolean,
  parseAsInteger,
  parseAsString,
  useQueryStates,
} from "nuqs";

export const productFilters = {
  q: parseAsString.withDefault(""),
  brand: parseAsString,
  minPrice: parseAsInteger,
  maxPrice: parseAsInteger,
  inStock: parseAsBoolean,
};

export function ProductFilters() {
  const [filters, setFilters] = useQueryStates(productFilters);

  return (
    <form>
      <input
        placeholder="Search"
        value={filters.q}
        onChange={(e) => setFilters({ q: e.target.value })}
      />
      <input
        type="number"
        placeholder="Min price"
        value={filters.minPrice ?? ""}
        onChange={(e) =>
          setFilters({
            minPrice: e.target.value === "" ? null : Number(e.target.value),
          })
        }
      />
      <label>
        <input
          type="checkbox"
          checked={filters.inStock ?? false}
          onChange={(e) => setFilters({ inStock: e.target.checked || null })}
        />
        In stock only
      </label>
    </form>
  );
}
```

## 76: How do you build sortable table columns whose sort order lives in the URL?

Keep the sort column and the direction in two keys and read both with useQueryStates. Both parsers use defaults, so an unsorted table still has a valid state. Clicking a header sets the column, and clicking the same header again flips the direction. Because the URL holds the sort, a sorted view can be shared and reloaded as it was.

```tsx
"use client";
import { parseAsStringLiteral, useQueryStates } from "nuqs";

const sortableColumns = ["name", "price", "createdAt"] as const;
type SortableColumn = (typeof sortableColumns)[number];

export function SortableHeader({
  column,
  label,
}: {
  column: SortableColumn;
  label: string;
}) {
  const [{ sort, dir }, setSort] = useQueryStates({
    sort: parseAsStringLiteral(sortableColumns).withDefault("createdAt"),
    dir: parseAsStringLiteral(["asc", "desc"] as const).withDefault("desc"),
  });

  const nextDir = sort === column && dir === "asc" ? "desc" : "asc";
  const arrow = sort === column ? (dir === "asc" ? " ▲" : " ▼") : "";

  return (
    <th>
      <button onClick={() => setSort({ sort: column, dir: nextDir })}>
        {label}
        {arrow}
      </button>
    </th>
  );
}
```

The headers do not need to share a parent. Every header reads the same keys, so they stay in sync. The data itself is sorted on the server or in the client based on these two values.

## 77: How do you sync nuqs state with TanStack Query or SWR fetches?

Put the parsed values in the query key. TanStack Query then stores a separate cache entry for each URL state and fetches again when the key changes. nuqs updates its state right away and only rate-limits the URL write, so the key changes on every keystroke even when the URL is throttled. For a search box, debounce the value you pass to the fetch and keep the input bound to the immediate value. SWR follows the same idea: include the values in the key array.

```tsx
"use client";
import { keepPreviousData, useQuery } from "@tanstack/react-query";
import { parseAsInteger, parseAsString, useQueryStates } from "nuqs";

type ProductPage = { items: { id: string; name: string }[] };

export function ProductList() {
  const [{ q, page }] = useQueryStates({
    q: parseAsString.withDefault(""),
    page: parseAsInteger.withDefault(1),
  });

  const { data, isPending } = useQuery({
    queryKey: ["products", { q, page }],
    queryFn: async ({ signal }) => {
      const params = new URLSearchParams({ q, page: String(page) });
      const res = await fetch(`/api/products?${params}`, { signal });
      if (!res.ok) throw new Error(`Request failed: ${res.status}`);
      return res.json() as Promise<ProductPage>;
    },
    placeholderData: keepPreviousData,
  });

  if (isPending) return <p>Loading</p>;
  return (
    <ul>
      {data.items.map((item) => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  );
}
```

`placeholderData: keepPreviousData` keeps the old list on screen while the next page loads, so the list does not flash empty.

## 78: How do you set up nuqs with React Router v7?

Install nuqs and wrap the app in the React Router v7 adapter. The adapter reads the router, so it has to render inside the router, not above it. In framework mode, the root route is the usual place: wrap the Outlet. The v8 adapter path also exists and re-exports the v7 adapter, so use whichever matches your router version. After that, the hooks work the same way as in any other app.

```tsx
// app/root.tsx (React Router v7 framework mode)
import { NuqsAdapter } from "nuqs/adapters/react-router/v7";
import { Outlet } from "react-router";

export default function App() {
  return (
    <NuqsAdapter>
      <Outlet />
    </NuqsAdapter>
  );
}
```

## 79: How do you set up nuqs with TanStack Router and what are its limits?

Wrap the root route's output in the TanStack Router adapter, the same way the router adapter works for other routers. Route components below the root can then call nuqs hooks.

```tsx
// src/routes/__root.tsx
import { createRootRoute, Outlet } from "@tanstack/react-router";
import { NuqsAdapter } from "nuqs/adapters/tanstack-router";

export const Route = createRootRoute({
  component: () => (
    <NuqsAdapter>
      <Outlet />
    </NuqsAdapter>
  ),
});
```

The TanStack Router adapter is experimental, so expect its behavior to change. It does not support TanStack Start, and it does not accept the urlKeys option. If you need either, use nuqs with another router or with a plain React setup for now.

## 80: Which adapters are deprecated and why?

The Remix adapter (nuqs/adapters/remix) and the React Router v6 adapter (nuqs/adapters/react-router/v6) are deprecated. The docs say v3 will remove them. Both frameworks have moved on to React Router v7, so the v7 adapter is the path forward. Moving from the v6 adapter means upgrading the router as well as the import.

```ts
// before (deprecated, React Router v6)
import { NuqsAdapter } from "nuqs/adapters/react-router/v6";

// after (React Router v7)
import { NuqsAdapter } from "nuqs/adapters/react-router/v7";
```

## 81: How do you test a component that uses nuqs?

Render the component with a wrapper from withNuqsTestingAdapter. The wrapper gives the hooks a fake URL, so the test does not need the real app adapter or a browser history. Pass the search string the test starts from, then drive the component the way a user would and check the output.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { withNuqsTestingAdapter } from "nuqs/adapters/testing";
import { Counter } from "./counter";

test("increments the count from the URL", async () => {
  const user = userEvent.setup();
  const wrapper = withNuqsTestingAdapter({ searchParams: "?count=42" });

  render(<Counter />, { wrapper });
  expect(screen.getByText("42")).toBeInTheDocument();

  await user.click(screen.getByRole("button", { name: "Increment" }));
  expect(await screen.findByText("43")).toBeInTheDocument();
});
```

The component under test should not know it is in a test. Keep the nuqs keys and parsers in the component, so the test checks the same code that runs in production.

## 82: What does the hasMemory prop of NuqsTestingAdapter do?

hasMemory is an option of the testing adapter (passed through withNuqsTestingAdapter). Its default is false, which means every URL update starts again from the initial searchParams. Each update in a test is therefore independent, and one step cannot leak into the next. Set it to true when a test needs a sequence of updates to add up, such as two clicks on an increment button.

```tsx
const wrapper = withNuqsTestingAdapter({
  searchParams: "?count=42",
  hasMemory: true,
});

render(<Counter />, { wrapper });
await user.click(screen.getByRole("button", { name: "Increment" }));
await user.click(screen.getByRole("button", { name: "Increment" }));

expect(await screen.findByText("44")).toBeInTheDocument();
```

With hasMemory left at false, the same test would show 43 after the second click.

## 83: How do you assert URL updates in tests with onUrlUpdate?

Pass a mock function as onUrlUpdate. nuqs calls it each time it writes the URL, with an event that includes the query string and the search params. Assert on those values to check what the user would see in the address bar. The write can happen asynchronously, so wrap the assertion in waitFor. This example uses Vitest, and jest.fn works the same way in Jest.

```tsx
import { waitFor } from "@testing-library/react";
import { vi } from "vitest";

const onUrlUpdate = vi.fn();
const wrapper = withNuqsTestingAdapter({
  searchParams: "?count=42",
  onUrlUpdate,
});

render(<Counter />, { wrapper });
await user.click(screen.getByRole("button", { name: "Increment" }));

await waitFor(() => expect(onUrlUpdate).toHaveBeenCalledTimes(1));
const { queryString } = onUrlUpdate.mock.calls[0][0];
expect(queryString).toBe("?count=43");
```

Checking the URL this way catches bugs that a rendered-text check misses, such as a key that is written under the wrong name.

## 84: How do you use withNuqsTestingAdapter with renderHook?

Pass the wrapper to renderHook in the same way as to render. The hook then reads from the fake URL, and the setter works like it does in the app. The setter returns a Promise that resolves once the URL update has been applied, so await it inside act.

```tsx
import { act, renderHook } from "@testing-library/react";
import { parseAsInteger, useQueryState } from "nuqs";
import { withNuqsTestingAdapter } from "nuqs/adapters/testing";

test("setter updates the value and the URL", async () => {
  const wrapper = withNuqsTestingAdapter({ searchParams: "?count=5" });
  const { result } = renderHook(
    () => useQueryState("count", parseAsInteger.withDefault(0)),
    {
      wrapper,
    },
  );

  expect(result.current[0]).toBe(5);

  await act(async () => {
    await result.current[1](10);
  });

  expect(result.current[0]).toBe(10);
});
```

## 85: How do you test that a custom parser round-trips correctly?

A parser round-trips when parsing the serialized value gives back the original. nuqs/testing has helpers for this and for checking that a parser is bijective, but a plain unit test shows the idea without relying on their signatures. Test both the round trip and the invalid input case, since a parser must return null for input it cannot use.

```ts
// parse-point.ts
import { createParser } from "nuqs";

export type Point = { lat: number; lng: number };

export const parseAsPoint = createParser<Point>({
  parse(value) {
    const [lat, lng] = value.split(",").map(Number);
    if (!Number.isFinite(lat) || !Number.isFinite(lng)) return null;
    return { lat, lng };
  },
  serialize: ({ lat, lng }) => `${lat},${lng}`,
  eq: (a, b) => a.lat === b.lat && a.lng === b.lng,
});
```

```ts
// parse-point.test.ts
import { expect, test } from "vitest";
import { parseAsPoint } from "./parse-point";

test("round trips a point", () => {
  const point = { lat: 52.5, lng: 13.4 };
  expect(parseAsPoint.parse(parseAsPoint.serialize(point))).toEqual(point);
});

test("returns null for input it cannot read", () => {
  expect(parseAsPoint.parse("52.5")).toBeNull();
  expect(parseAsPoint.parse("north,east")).toBeNull();
});
```

## 86: How do you enable debug logs in nuqs?

Debug logging is off by default. Set localStorage.debug to 'nuqs' in the browser console, then reload the page. The logs only show up if the console is set to show Verbose messages, because DevTools hides them by default. Remove the setting with localStorage.removeItem('debug') when you are done.

```js
// Run in the browser console, then reload the page
localStorage.debug = "nuqs";
```

## 87: Why does useQueryState not update after calling router.push with a new query string?

Most often, the change bypasses nuqs. When you call router.push or follow a plain link with a new query string, nuqs does not see the change as one of its own setter calls, so the hook value and the URL can disagree. Keys missing from the new query string fall back to their defaults or to null, which looks like the hook is stuck. Use the setter from useQueryState or useQueryStates, or build links with createSerializer, so every change goes through nuqs. If you must navigate with the router, check that the component is under the adapter and that the key names match the ones the hook declares.

## 88: How do you use the processUrlSearchParams adapter prop?

processUrlSearchParams is an adapter prop that receives the query string nuqs is about to write and returns the one to use. It runs on every URL update, before the URL changes. It is useful for rules you want applied everywhere, such as removing empty values, so you do not have to repeat the check in each hook. Keep the function pure and fast, because it runs on every write.

```tsx
// app/layout.tsx
import { NuqsAdapter } from "nuqs/adapters/next/app";

function dropEmptyValues(search: URLSearchParams): URLSearchParams {
  for (const [key, value] of [...search.entries()]) {
    if (value === "") search.delete(key);
  }
  return search;
}

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <NuqsAdapter processUrlSearchParams={dropEmptyValues}>
          {children}
        </NuqsAdapter>
      </body>
    </html>
  );
}
```

## 89: How do you keep param order stable in the URL?

Two links with the same state should produce the same string, but the order of keys can depend on which hook wrote last. Sorting the keys in processUrlSearchParams makes every URL that nuqs writes look the same. Array.prototype.sort is stable, so repeated values for one key keep their order. Links you build by hand or with createSerializer do not pass through this function, so sort them in the same way if you want matching strings.

```tsx
// app/layout.tsx (same layout as the previous question)
import { NuqsAdapter } from "nuqs/adapters/next/app";

function sortKeys(search: URLSearchParams): URLSearchParams {
  return new URLSearchParams(
    [...search.entries()].sort(([a], [b]) => a.localeCompare(b)),
  );
}

// <NuqsAdapter processUrlSearchParams={sortKeys}>{children}</NuqsAdapter>
```

## 90: How do you infer the TypeScript type of a parser or a group of parsers?

Use the inferParserType helper from nuqs. Give it the type of a single parser to get the parsed value type, or the type of an object of parsers to get the object type that the hook returns. Define the parsers once and derive the type from them, so the hook, the server cache, and any helper functions all use the same shape.

```ts
import { inferParserType, parseAsInteger, parseAsStringEnum } from "nuqs";

enum SortOrder {
  Asc = "asc",
  Desc = "desc",
}

export const productParsers = {
  page: parseAsInteger.withDefault(1),
  sort: parseAsStringEnum<SortOrder>(Object.values(SortOrder)),
};

export type ProductParams = inferParserType<typeof productParsers>;
// { page: number; sort: SortOrder | null }

export type PageValue = inferParserType<typeof parseAsInteger>;
// number | null
```

## 91: How do you type the searchParams prop of a Next.js page when using nuqs?

In Next 15 and later, the searchParams prop of a page is a Promise. Type it as Promise<SearchParams>, where SearchParams comes from nuqs/server. Pass the Promise straight to cache.parse and await the result, which gives you typed values without a manual cast.

```tsx
// app/products/page.tsx
import type { SearchParams } from "nuqs/server";
import { createSearchParamsCache, parseAsInteger } from "nuqs/server";

const cache = createSearchParamsCache({ page: parseAsInteger.withDefault(1) });

type PageProps = { searchParams: Promise<SearchParams> };

export default async function ProductsPage({ searchParams }: PageProps) {
  const { page } = await cache.parse(searchParams);
  return <p>Page {page}</p>;
}
```

## 92: How do you migrate from nuqs 1 to nuqs 2?

Work through the changes in this order, and check the URL in the browser after each step.

- Install the new version with `npm install nuqs@2`.
- Add the adapter for your framework at the app root. Next.js must be 14.2 or later, and the package is ESM only (CommonJS code must use a dynamic import).
- Change server imports from nuqs/parsers to nuqs/server. Client code imports from nuqs.
- Replace queryTypes with parseAs* parsers (see the next question).
- Add a validator to every parseAsJson call, because v2 requires one.
- Review clearOnDefault, which is now true by default. Setting a value to its default removes the key from the URL.
- Pass shallow: false explicitly when you use startTransition, since v2 no longer sets it for you.
- Remove calls to subscribeToQueryUpdates, which is gone in v2.

## 93: What replaced queryTypes and nuqs/parsers in nuqs 2?

In v2, you pass the parseAs* parsers directly to useQueryState or useQueryStates. There is no separate map of type helpers. The parsers are exported from nuqs for client code and from nuqs/server for server code, so the import path changes but the names stay the same.

```tsx
"use client";
import { parseAsInteger, parseAsStringLiteral, useQueryStates } from "nuqs";

export function Filters() {
  const [{ page, status }, setFilters] = useQueryStates({
    page: parseAsInteger.withDefault(1),
    status: parseAsStringLiteral(["open", "closed"] as const),
  });

  return (
    <button onClick={() => setFilters({ page: page + 1 })}>
      {status ?? "all"}, page {page}
    </button>
  );
}
```

```ts
// server code: was nuqs/parsers
import { createSearchParamsCache, parseAsInteger } from "nuqs/server";
```

## 94: How do you handle Suspense boundaries with nuqs in the Next.js App Router?

Client components that read search params can cause problems when Next prerenders a route statically. If the build reports an error about useSearchParams needing a Suspense boundary, wrap the component that calls the nuqs hooks in a Suspense boundary. Place the boundary close to the component, not at the root of the page, so the rest of the page can still render and the fallback is shown only where it is needed.

```tsx
// app/products/page.tsx
import { Suspense } from "react";
import { ProductFilters } from "./product-filters";

export default function ProductsPage() {
  return (
    <main>
      <h1>Products</h1>
      <Suspense fallback={<p>Loading filters...</p>}>
        <ProductFilters />
      </Suspense>
    </main>
  );
}
```

## 95: How do you store a date range in the URL?

Use two keys, one for the start and one for the end, with parseAsIsoDate. Two keys read more clearly in the URL than one combined value, and each key can be cleared on its own. parseAsIsoDate gives a date at 00:00 UTC, so build the dates with UTC strings to avoid off-by-one-day errors. The built-in date parsers define an equality check, so setting the same range again does not cause an extra update.

```tsx
"use client";
import { parseAsIsoDate, useQueryStates } from "nuqs";

export function DateRange() {
  const [{ from, to }, setRange] = useQueryStates({
    from: parseAsIsoDate,
    to: parseAsIsoDate,
  });

  return (
    <div>
      <button
        onClick={() =>
          setRange({ from: new Date("2026-01-01"), to: new Date("2026-01-31") })
        }
      >
        January 2026
      </button>
      <button onClick={() => setRange({ from: null, to: null })}>Clear</button>
      <p>
        {from?.toISOString().slice(0, 10) ?? "no start"} to{" "}
        {to?.toISOString().slice(0, 10) ?? "no end"}
      </p>
    </div>
  );
}
```

If a user can enter the dates, check that from is not later than to before you query with them.

## 96: How do you store a map viewport like latitude, longitude and zoom in the URL?

Store each value in its own parseAsFloat key with a default, so the map has a starting view when the URL has none. Map panning fires many events, so pass a throttle to limitUrlUpdates. The map still updates on every event because the hook value is immediate, and only the URL write is rate-limited. Round the numbers before writing them, since long decimals make the URL longer for no benefit.

```tsx
"use client";
import { parseAsFloat, throttle, useQueryStates } from "nuqs";

const viewportParsers = {
  lat: parseAsFloat.withDefault(52.52),
  lng: parseAsFloat.withDefault(13.405),
  zoom: parseAsFloat.withDefault(10),
};

export function useViewport() {
  return useQueryStates(viewportParsers, { limitUrlUpdates: throttle(200) });
}

// usage inside a map's move handler:
// setViewport({ lat: Number(center.lat.toFixed(5)), lng: Number(center.lng.toFixed(5)), zoom: Number(zoom.toFixed(2)) })
```

## 97: How do you link to the current page with some params changed and others kept?

Pass the current query string to createSerializer as the base, then give the values you want to change. Keys that are not in the values object stay as they are. Setting a key to null removes it from the base, which is how you clear one filter while keeping the rest.

```tsx
"use client";
import Link from "next/link";
import { useSearchParams } from "next/navigation";
import { createSerializer, parseAsInteger, parseAsString } from "nuqs/server";

const serialize = createSerializer({
  q: parseAsString,
  page: parseAsInteger,
  sort: parseAsString,
});

export function PageLink({
  page,
  clearSort = false,
}: {
  page: number;
  clearSort?: boolean;
}) {
  const searchParams = useSearchParams();
  const base = new URLSearchParams(searchParams.toString());
  const href = serialize(base, { page, sort: clearSort ? null : undefined });

  return <Link href={href}>Page {page}</Link>;
}
```

## 98: When should you not put state in the URL?

Keep state out of the URL when it is sensitive. Anything in a URL can end up in browser history, server and proxy logs, analytics, and referrer headers, so tokens, passwords, and personal data do not belong there. Skip state that only matters for a moment, such as hover, drag position, or animation progress, because it adds noise and can fill the history. Large or deeply nested data, such as a full form draft, pushes the URL past safe lengths, so store it on the server or in local storage. Per-user preferences that should follow the person across devices belong in a user profile rather than in a link someone else might open.

## 99: How do you use nuqs inside a modal or drawer whose open state lives in the URL?

Store the id of the item being edited in a key, and treat the modal as open when the key is set. The trigger sets the key with history set to push, so the browser back button closes the modal. Closing sets the key to null, which removes it from the URL. Both components use the same key, and nuqs keeps hooks with the same key in sync, so the button and the dialog do not need to share props.

```tsx
"use client";
import { parseAsString, useQueryState } from "nuqs";

const editParser = parseAsString.withOptions({ history: "push" });

export function EditUserButton({ id }: { id: string }) {
  const [, setEditId] = useQueryState("edit", editParser);
  return <button onClick={() => setEditId(id)}>Edit</button>;
}

export function EditUserDialog() {
  const [editId, setEditId] = useQueryState("edit", editParser);
  if (editId === null) return null;

  return (
    <div role="dialog" aria-modal="true" aria-label="Edit user">
      <p>Editing user {editId}</p>
      <button onClick={() => setEditId(null)}>Close</button>
    </div>
  );
}
```

A real dialog also needs focus management and an Escape key handler. Those are not part of nuqs, so use your dialog component for them.

## 100: How does nuqs handle encoding of special characters in values?

nuqs encodes values when it writes the URL and decodes them when it reads them back, so spaces, ampersands, quotes, percent signs, and non-ASCII characters survive a round trip. Pass raw strings to the setters and do not call encodeURIComponent yourself. Double encoding changes the URL, so a percent sign becomes %2525 instead of %25. The one place to watch is separators: parseAsArrayOf splits on its separator, so a value that contains that character needs a different separator or a custom parser.

```tsx
"use client";
import { parseAsString, useQueryState } from "nuqs";

export function SearchBox() {
  const [q, setQ] = useQueryState("q", parseAsString.withDefault(""));
  // Typing: café & "tea" 50%
  // The URL holds the encoded form, and q reads back as the same raw string.
  return <input value={q} onChange={(e) => setQ(e.target.value)} />;
}
```

# Advanced Questions (101-150)

## 101: How does nuqs batch multiple setter calls into one URL update?

nuqs collects every setter call made in the same tick and writes them to the URL as one update. This means that if a handler changes a search term and resets the page number, the browser gets one history entry with both values, not two. The state in your components updates right away, and the URL write is what gets combined. Calls made with `useQueryStates` and separate `useQueryState` setters in the same handler are batched the same way.

```tsx
"use client";
import { parseAsInteger, parseAsString, useQueryStates } from "nuqs";

export function Search() {
  const [{ q, page }, setSearch] = useQueryStates({
    q: parseAsString.withDefault(""),
    page: parseAsInteger.withDefault(1),
  });

  function onSearch(term: string) {
    // One URL update that sets both keys, not two separate writes
    setSearch({ q: term, page: 1 });
  }

  return <input value={q} onChange={(e) => onSearch(e.target.value)} />;
}
```

## 102: How does the internal URL update queue work?

Each setter call adds a pending change to an internal queue that is keyed by search param. When the queue is flushed, the latest pending value for each key is written to the URL in a single update, so intermediate values are dropped. The flush timing is controlled by the rate limit (`limitUrlUpdates`), so a change can sit in the queue for a short time before it reaches the address bar. The exact internal structure is not part of the public API, so treat this as a model of the behaviour rather than something to build on. The practical rule is that the hook value reflects your latest call immediately, while the URL catches up on the schedule you configure.

## 103: Why does nuqs rate-limit calls to the History API?

Browsers do not treat `history.pushState` and `history.replaceState` as free. Some of them, Safari in particular, throttle or warn when a page calls them too often. A search box that updates the URL on every keystroke would hit that limit quickly, so nuqs spaces the writes out. The default is a throttle of about 50 ms (120 ms on Safari), and the first change is written right away. Throttling keeps the UI responsive while protecting the browser, and you can pick a stricter strategy per hook when your updates are expensive.

```tsx
import { debounce, parseAsString, useQueryState } from "nuqs";

const [q, setQ] = useQueryState(
  "q",
  parseAsString.withDefault("").withOptions({ limitUrlUpdates: debounce(300) }),
);
```

## 104: How does nuqs decide the throttle time when hooks pass different limitUrlUpdates values?

When several hooks change the URL in the same tick and each one sets its own `limitUrlUpdates` value, nuqs uses the highest value for that update. This is a safe default because the slower limit protects the browser from the more demanding hook. Values below 50 ms are ignored, so the minimum is always the library floor. If you want predictable timing across a page, set one shared strategy in a single place rather than mixing values in each component.

## 105: How does nuqs keep multiple hooks with the same key in sync?

nuqs uses an internal event emitter. When one hook writes a key, the emitter tells every other mounted hook that reads that key to take the new value, so they re-render together without waiting for a page reload. The URL is still the source of truth, and the emitter only makes the in-app hooks agree with it. This only works between nuqs hooks, so a plain `useSearchParams` call elsewhere in the tree is not notified by the emitter. Hooks sharing a key should also use the same parser, otherwise one hook may read a number while the other reads a string.

```tsx
"use client";
import { parseAsString, useQueryState } from "nuqs";

export function SearchBox() {
  const [q, setQ] = useQueryState("q", parseAsString.withDefault(""));
  return <input value={q} onChange={(e) => setQ(e.target.value)} />;
}

export function ResultsHeader() {
  // Updates whenever SearchBox writes "q", with no extra wiring
  const [q] = useQueryState("q", parseAsString.withDefault(""));
  return <h2>Results for {q}</h2>;
}
```

## 106: What happens to the setter Promise when updates are throttled?

Each setter returns a `Promise<URLSearchParams>` that resolves when the URL has actually been updated. With throttling or debouncing, that moment can be later than the call itself, so the promise resolves after the queued write goes through. This makes it useful for code that must run after the address bar has changed, such as analytics or logging the final URL. It does not tell you that the server has finished re-rendering, which is a separate step when `shallow` is false. Do not wait on the promise to update your UI, because the hook value has already changed by then.

```tsx
async function onSubmit(term: string) {
  const params = await setQ(term);
  // The URL now contains the new value
  trackSearch(params.get("q"));
}
```

## 107: How does shallow routing work under the hood in the Next.js App Router?

With `shallow: true`, nuqs writes the new search string through the browser history API and does not ask Next.js to navigate. Your server components do not re-run, but client code that reads the search params still sees the new value. With `shallow: false`, the Next.js adapter uses the router's navigation, so Next re-renders the matching server components with the new `searchParams`. The adapter is the layer that chooses between these two paths based on the option you pass. Choose `shallow: false` only when the server needs to know about the change, because each update then costs a server round trip.

## 108: How does an adapter connect nuqs to a router, and what does it have to provide?

An adapter is the piece that teaches nuqs how your router reads and writes the URL. It wraps your app in `NuqsAdapter`, reads the current search params from the router, writes updates through the router's own APIs, and tells nuqs when the URL changes from outside, such as a back button press. It also respects the options you pass, including the adapter level `defaultOptions` and `processUrlSearchParams`. This is why nuqs can support Next.js, Vite and React Router with the same hook code. In a Next.js app the wiring looks like this:

```tsx
// app/layout.tsx
import { NuqsAdapter } from "nuqs/adapters/next/app";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <NuqsAdapter>{children}</NuqsAdapter>
      </body>
    </html>
  );
}
```

## 109: How would you write a custom adapter for an unsupported router?

The concept is simple: you need a bridge that reads the current query string, writes a new one through the router, and notifies nuqs when navigation happens outside of nuqs. The adapter-building API is an advanced and unstable area of nuqs, and its contract can change between minor releases. Before you start, check the existing adapters in the nuqs source, since the React Router and TanStack Router adapters are good references for how the pieces fit together. If your router is common, first ask whether one of the published adapters already works, because a custom adapter is an ongoing maintenance cost. For an unsupported router, a short, well tested bridge that uses the testing adapter for coverage is a safer start than copying internals.

## 110: Why does the React SPA adapter offer fullPageNavigationOnShallowFalseUpdates?

A plain React app built with Vite has no server that re-renders on navigation, so `shallow: false` does not mean much on its own. Some apps still need the browser to fetch a fresh page from a backend when the URL changes, for example when a server renders HTML per URL behind the scenes. The `fullPageNavigationOnShallowFalseUpdates` prop (added in 2.4) makes those updates perform a real full page navigation instead of a client side one. It is an escape hatch for mixed setups, so most SPAs should leave it off and keep the default client side behaviour.

```tsx
// main.tsx
import { NuqsAdapter } from "nuqs/adapters/react";

createRoot(document.getElementById("root")!).render(
  <NuqsAdapter fullPageNavigationOnShallowFalseUpdates>
    <App />
  </NuqsAdapter>,
);
```

## 111: What is the serverSearch prop of the React adapter for?

`serverSearch` (added in 2.10) gives the adapter the search string from the incoming request, so a non-Next React app can render on the server with the correct values. Without it, the server has no `window.location`, the hooks fall back to their defaults during the server render, and the client then renders different values, which causes a hydration mismatch. Passing the request's search string lets the first render on both sides agree. It is a newer option, so it is worth checking that your nuqs version is 2.10 or later before relying on it.

```tsx
// Server render, for example in a request handler
const search = new URL(request.url).search; // for example "?q=shoes&page=2"

renderToString(
  <NuqsAdapter serverSearch={search}>
    <App />
  </NuqsAdapter>,
);
```

## 112: How does createSearchParamsCache use React cache, and what is its scope?

`createSearchParamsCache` stores the parsed values with React's `cache` function, which memoizes results for one server render. Each request gets its own render, so one user's parsed values are never returned to another user. Calling `parse` once in the page makes the values available to any server component rendered in that same request, without parsing the URL again in each component. Because the scope is one request, you cannot use the cache as a global store or read it from code that runs outside that render.

```ts
// app/products/search-params.ts
import {
  createSearchParamsCache,
  parseAsInteger,
  parseAsString,
} from "nuqs/server";

export const searchParamsCache = createSearchParamsCache({
  q: parseAsString.withDefault(""),
  page: parseAsInteger.withDefault(1),
});
```

```tsx
// app/products/page.tsx
import type { SearchParams } from "nuqs/server";
import { searchParamsCache } from "./search-params";
import { ProductList } from "./product-list";

export default async function Page({
  searchParams,
}: {
  searchParams: Promise<SearchParams>;
}) {
  await searchParamsCache.parse(searchParams);
  return <ProductList />;
}
```

```tsx
// app/products/product-list.tsx (server component)
import { searchParamsCache } from "./search-params";

export async function ProductList() {
  const q = searchParamsCache.get("q");
  return <p>Searching for {q}</p>;
}
```

## 113: Why can you not call cache get in a client component?

The cache is filled during a server render for one request, and a client component runs in the browser, where that request and its render do not exist. The `get` and `all` methods are only meaningful in server components rendered in the same request as the `parse` call. Client components should read the URL with the nuqs hooks, which are built for the browser and stay in sync with the address bar. If a client component needs a server-side value, pass it down as a prop from the server component that read it.

## 114: How do loaders work with Promises and partial prerendering?

`createLoader` returns a function that accepts a Promise of its input, which means you can pass a `searchParams` Promise from Next.js without awaiting it first. The parsing work then starts only when you `await` the result, so the rest of the component can finish first. With partial prerendering, Next.js builds a static shell and fills in request specific parts later. Reading search params opts that part of the route into dynamic rendering, so the loader call should sit inside a child component wrapped in `Suspense`. That way the static shell can still be served from cache while the dynamic part streams in.

```tsx
import { Suspense } from "react";
import { createLoader, parseAsInteger, parseAsString } from "nuqs/server";

const loadSearchParams = createLoader({
  q: parseAsString.withDefault(""),
  page: parseAsInteger.withDefault(1),
});

export default function Page({
  searchParams,
}: {
  searchParams: Promise<Record<string, string | string[] | undefined>>;
}) {
  return (
    <>
      <h1>Products</h1>
      <Suspense fallback={<p>Loading results...</p>}>
        <Results searchParams={searchParams} />
      </Suspense>
    </>
  );
}

async function Results({
  searchParams,
}: {
  searchParams: Promise<Record<string, string | string[] | undefined>>;
}) {
  const { q, page } = await loadSearchParams(searchParams);
  return (
    <p>
      Page {page} for {q}
    </p>
  );
}
```

## 115: How do you design parsers that are bijective, and why does it matter?

A parser is bijective when parsing a string and serializing the result gives back the same canonical string, and serializing a value and parsing it gives back the same value. This matters because the URL is what people copy, bookmark and share, so a value must survive the trip through the address bar unchanged. If the round trip loses information, a shared link can show a different state from the one the sender had. nuqs ships `isParserBijective` in `nuqs/testing` (added in 2.4) so you can check your parser in unit tests, and you should write tests for both directions. Choose one canonical form for each value, and make `parse` reject strings that serialize would never produce, or normalize them to that canonical form.

## 116: What bugs appear when parse and serialize are not inverses of each other?

The most common symptom is a value that changes after you set it, because the hook returns what `parse` makes of the string that `serialize` wrote. Equality checks also break, so a value that should match the default may never be removed from the URL when `clearOnDefault` is on. Links built with `createSerializer` can point at states the page does not read back correctly. The example below loses the time of day, so a value set to 14:00 comes back as midnight.

```ts
import { createParser } from "nuqs";

// Buggy: serialize drops the time, so parse cannot restore it
const parseAsBadDate = createParser({
  parse: (value) => new Date(value),
  serialize: (date: Date) => date.toISOString().slice(0, 10),
});
```

A fixed version keeps the full value in the URL, so the round trip is exact:

```ts
import { createParser } from "nuqs";

const parseAsIsoInstant = createParser({
  parse: (value) => {
    const date = new Date(value);
    return Number.isNaN(date.getTime()) ? null : date;
  },
  serialize: (date: Date) => date.toISOString(),
  eq: (a, b) => a.getTime() === b.getTime(),
});
```

## 117: How would you write a custom parser for a compact encoded object?

The usual approach is to pick a short, readable string format, write `serialize` to produce it, and make `parse` validate the input and return `null` for anything malformed. Normalize numbers in `serialize` so that every object has exactly one URL form, and define `eq` so that two equal objects are treated as the same value. A bounded range check in `parse` keeps bad or hostile input out of your state. Build the parser with `createParser`, which also gives you `withDefault` and `withOptions` for free.

```ts
import { createParser } from "nuqs";

type Point = { lat: number; lng: number };

export const parseAsPoint = createParser<Point>({
  parse(value) {
    const [lat, lng] = value.split(",").map(Number);
    if (!Number.isFinite(lat) || !Number.isFinite(lng)) return null;
    if (Math.abs(lat) > 90 || Math.abs(lng) > 180) return null;
    return { lat, lng };
  },
  serialize: ({ lat, lng }) => `${lat.toFixed(4)},${lng.toFixed(4)}`,
  eq: (a, b) => a.lat === b.lat && a.lng === b.lng,
});

// parseAsPoint.withDefault({ lat: 0, lng: 0 }) is ready to use in a hook
```

## 118: How do you protect against malicious or oversized values in search params?

Treat every search param as untrusted input. Cap the length of string values inside a custom parser, and use `parseAsStringLiteral`, `parseAsStringEnum` or a bounded number parser for fields that have a closed set of options. When you use `parseAsJson`, give it a schema with length and shape limits rather than a loose validator. Never insert a raw param into HTML, a script, a SQL string or a file path, and do not use it as a dynamic key on an object without checking it first. The example below rejects oversized strings and returns the default for anything else.

```ts
import { createParser } from "nuqs";

const MAX_QUERY_LENGTH = 200;

export const parseAsSafeQuery = createParser({
  parse: (value) => {
    const trimmed = value.trim();
    return trimmed.length > 0 && trimmed.length <= MAX_QUERY_LENGTH
      ? trimmed
      : null;
  },
  serialize: (value: string) => value,
}).withDefault("");
```

## 119: Is it safe to trust search params parsed by nuqs on the server?

No. Parsing turns a string into a typed value, and it does not check whether the user is allowed to see or change what the value points to. Anyone can edit the URL, so an `orgId` or `productId` in the query can be any value at all. Always check permissions on the server against the signed in session, using the parsed values only as the request for data. The sketch below shows the order of operations: parse, then authorize, then fetch.

```ts
import { createLoader, parseAsString } from "nuqs/server";

const loadSearchParams = createLoader({ orgId: parseAsString });

export async function GET(request: Request) {
  const { orgId } = await loadSearchParams(request);
  const session = await getSession(request); // your auth layer

  // Parsing only gives us a string. Check membership before using it.
  if (!orgId || !(await userBelongsToOrg(session.userId, orgId))) {
    return new Response("Not found", { status: 404 });
  }
  return Response.json(await getOrgReport(orgId));
}
```

## 120: What are the URL length limits to keep in mind with nuqs?

There is no single limit that applies everywhere. Browsers differ, with Firefox around 65k characters and Safari around 80k, and Chrome accepts far more. Those are ceilings for the browser itself, but the practical limit is lower, because email clients, chat apps, proxies and web servers often truncate or reject long URLs. The nuqs docs suggest keeping URLs under about 2000 characters so that links stay safe to share. If a state routinely goes beyond that, you have a design problem rather than a configuration problem, and the next question covers how to shrink it.

## 121: How do you keep URLs short when state grows large?

Start with defaults, because `clearOnDefault` removes keys that hold their default value, and that alone keeps many links clean. Use compact parsers, such as numeric or enum values, instead of long strings, and use `urlKeys` to shorten the key names. When the state is too large to fit, store the full state on the server or in a saved record and put only its ID in the URL. The ID approach also keeps the link stable if the state format changes later, and it removes the risk of a link that is too long to share.

```tsx
"use client";
import { parseAsInteger, parseAsStringEnum, useQueryStates } from "nuqs";

type Sort = "price" | "rating" | "newest";

const [filters, setFilters] = useQueryStates(
  {
    sort: parseAsStringEnum<Sort>(["price", "rating", "newest"]).withDefault(
      "newest",
    ),
    min: parseAsInteger.withDefault(0),
  },
  { urlKeys: { sort: "s", min: "m" } },
);
```

## 122: How do you avoid hydration mismatches with URL state?

A hydration mismatch happens when the server HTML and the first client render disagree, and URL state is a common cause. Reading `window.location` or checking `typeof window` during render makes the two sides differ, so avoid those branches in components that render URL values. Give the hooks sensible defaults, and make sure the server knows the same search params that the client will see. In Next.js the App Router supplies them to the server, and in a non-Next React app the `serverSearch` prop does the same job. For values that only exist in the browser, such as a window width, render a neutral placeholder on the server and update after mount.

```tsx
"use client";
import { useEffect, useState } from "react";
import { parseAsInteger, useQueryState } from "nuqs";

export function PageBadge() {
  const [page] = useQueryState("page", parseAsInteger.withDefault(1));
  const [mounted, setMounted] = useState(false);

  useEffect(() => setMounted(true), []);

  // Same output on server and first client render
  return <span>{mounted ? `Viewing page ${page}` : "Viewing page"}</span>;
}
```

## 123: How does URL state behave with static rendering and caching in Next.js?

Reading `searchParams` on the server makes a route dynamic, so the page is rendered for each request and the result depends on the query string. A route that never reads search params can stay static and be cached, and in that case the nuqs client hooks supply the values after hydration. The first paint then shows default values before the real ones appear, which is fine for filters but should be considered for content that must be visible at once. Choose one model per page: either read the params on the server for correct first paint, or keep the page static and read them only in the browser.

## 124: How do server-side param changes affect Next.js data fetching and caching?

When `shallow` is false, Next.js re-runs the server components with the new `searchParams`, so any data fetch that depends on a param runs again. The cache key of each fetch must include the param values, or every filter combination will share one cached response. Pass the values into the function that fetches data, and build the request URL from them, so each combination gets its own cache entry. Keep in mind that the update is also a server request, so use `shallow: true` for changes that do not need fresh server data.

```tsx
async function getProducts(q: string, page: number) {
  const url = new URL("https://api.example.com/products");
  url.searchParams.set("q", q);
  url.searchParams.set("page", String(page));
  const res = await fetch(url);
  return res.json();
}
```

## 125: How do you avoid render waterfalls when the server re-renders on every keystroke?

A waterfall happens when one request must finish before the next one starts, and it gets worse when every keystroke sends a server request. Use `shallow: false` only for the values that truly need the server, and keep the input itself on a local nuqs hook that updates instantly. Debounce the URL write with `limitUrlUpdates` so that a burst of typing sends one request, and wrap the update in a transition so the old results stay on screen while the new ones load. Put slower data behind `Suspense` boundaries and fetch independent pieces in parallel rather than one after another.

```tsx
"use client";
import { useTransition } from "react";
import { debounce, parseAsString, useQueryState } from "nuqs";

export function ProductSearch() {
  const [isPending, startTransition] = useTransition();
  const [q, setQ] = useQueryState(
    "q",
    parseAsString.withDefault("").withOptions({
      shallow: false,
      startTransition,
      limitUrlUpdates: debounce(300),
    }),
  );

  return (
    <>
      <input value={q} onChange={(e) => setQ(e.target.value)} />
      {isPending && <span>Updating...</span>}
    </>
  );
}
```

## 126: How do you preserve scroll position and focus during frequent URL updates?

Scroll position is kept by default, because the `scroll` option is `false` unless you turn it on. Focus is lost only when the component holding the input unmounts or remounts, so keep the input outside any subtree that a Suspense fallback or a changing `key` can replace. Rate limiting also helps here: the hook value updates on every keystroke, while the URL write (and any server request) is throttled or debounced. The input stays controlled by the hook value, so typing never waits for the URL.

```tsx
"use client";
import { debounce, parseAsString, useQueryState } from "nuqs";

const parseAsSearch = parseAsString.withDefault("").withOptions({
  limitUrlUpdates: debounce(300),
});

export function SearchBox() {
  const [q, setQ] = useQueryState("q", parseAsSearch);
  return <input value={q} onChange={(e) => setQ(e.target.value)} />;
}
```

## 127: How do you combine optimistic UI with shallow false updates?

With `shallow: false`, each URL change asks Next.js to re-render the server components, so the new data arrives after a round trip. The hook value changes at once, so the controls already show the new state while the list still shows the old results. Pass React's `startTransition` through the `startTransition` option, and read `isPending` to dim or mark the stale content. Remember that `shallow: false` has to be set explicitly, because v2 no longer implies it.

```tsx
"use client";
import { useTransition } from "react";
import { parseAsInteger, useQueryState } from "nuqs";

export function Pagination() {
  const [isPending, startTransition] = useTransition();
  const [page, setPage] = useQueryState(
    "page",
    parseAsInteger
      .withDefault(1)
      .withOptions({ shallow: false, startTransition }),
  );

  return (
    <nav aria-busy={isPending} style={{ opacity: isPending ? 0.6 : 1 }}>
      <button onClick={() => setPage(page - 1)} disabled={page <= 1}>
        Previous
      </button>
      <span>Page {page}</span>
      <button onClick={() => setPage(page + 1)}>Next</button>
    </nav>
  );
}
```

## 128: How do you migrate a large app from custom useSearchParams code to nuqs?

Migrate page by page rather than all at once. Start by listing every key your app reads and writes, and keep the same key names so existing links keep working. Add the adapter at the root, then replace each `useSearchParams` and `router.push` pair with a `useQueryState` or `useQueryStates` call that uses the same parsing rules you had before. If the old code pushed history entries, set `history: 'push'` explicitly, because nuqs replaces by default. Finish with parity tests for the URLs you care about.

```tsx
// Before
const searchParams = useSearchParams();
const router = useRouter();
const page = Number(searchParams.get("page") ?? 1);
const setPage = (p: number) => {
  const params = new URLSearchParams(searchParams.toString());
  params.set("page", String(p));
  router.push(`?${params.toString()}`);
};

// After
const [page, setPage] = useQueryState(
  "page",
  parseAsInteger.withDefault(1).withOptions({ history: "push" }),
);
```

## 129: How do you handle versioning of URL formats so old shared links keep working?

A changed format is risky because a parser that cannot read a value returns `null`, and the hook then falls back to the default without any error. The safe approach is to keep the old format as an accepted input in the parser, and write only the new format. The example below accepts both the old `price-asc` form and the new `price.asc` form, so links shared before the change still open with the right sort. Remove the legacy branch only after you have confirmed that old links are no longer in use.

```ts
import { createParser } from "nuqs";

export const parseAsSort = createParser({
  parse(value) {
    // v1 links used "price-asc", the current format uses "price.asc"
    const match = /^(\w+)[.-](asc|desc)$/.exec(value);
    if (!match) return null;
    return {
      field: match[1],
      dir: match[2] === "asc" ? "asc" : "desc",
    } as const;
  },
  serialize: ({ field, dir }) => `${field}.${dir}`,
  eq: (a, b) => a.field === b.field && a.dir === b.dir,
});
```

## 130: How do you rename a search param key without breaking existing links?

The `urlKeys` option separates the key used in your code from the key that appears in the URL. You can rename the JavaScript key freely while the URL key stays the same. On the server, pass the same mapping to `createSearchParamsCache` so both sides read the same key. To rename the URL key itself, read the old key as a fallback during a transition period, write only the new key, and remove the fallback once old links are gone.

```tsx
"use client";
import { parseAsString, useQueryStates } from "nuqs";

// The code uses "city", the URL keeps "location"
const [{ city }, setFilters] = useQueryStates(
  { city: parseAsString.withDefault("") },
  { urlKeys: { city: "location" } },
);
```

## 131: How do you share a parser schema across a monorepo with client and server packages?

Put the parser definitions in one shared package, and import them from `nuqs/server` there. The `nuqs/server` entry is safe to load in server code, and the same parsers also work in client hooks, so one definition serves both sides. Keep the `nuqs` version identical in every package that uses the shared file, typically by declaring nuqs as a peer dependency, because a mismatch can change how values are parsed or serialized. Since nuqs 2 is ESM-only, make sure the packages that consume it are built as ESM or bundled correctly.

```ts
// packages/search/src/params.ts
import {
  createSearchParamsCache,
  parseAsInteger,
  parseAsString,
} from "nuqs/server";

export const productParsers = {
  q: parseAsString.withDefault(""),
  page: parseAsInteger.withDefault(1),
};

export const productParamsCache = createSearchParamsCache(productParsers);
```

Client code then calls `useQueryStates(productParsers)` from `nuqs` with the same object.

## 132: How do you structure filter state for a complex dashboard with nuqs?

Group filters by concern, with one `useQueryStates` call for the date range and another for the segment filters, so that a change in one area does not re-render the other. Use short `urlKeys` for the filters that appear in many links, and give every parser a default so empty filters add nothing to the URL. Put the parsers in a module outside the component so the object identity stays the same on every render. Keep derived data and large lists out of the URL, since only the selections belong there.

```ts
// lib/dashboard-params.ts
import {
  parseAsIsoDate,
  parseAsNativeArrayOf,
  parseAsString,
  parseAsStringLiteral,
} from "nuqs";

export const dateParsers = {
  range: parseAsStringLiteral(["7d", "30d", "90d"] as const).withDefault("30d"),
  from: parseAsIsoDate,
  to: parseAsIsoDate,
};

export const dateUrlKeys = { range: "r", from: "f", to: "t" };

export const segmentParsers = {
  channels: parseAsNativeArrayOf(parseAsString),
  region: parseAsString.withDefault("all"),
};

export const segmentUrlKeys = { channels: "c", region: "g" };
```

## 133: How do you coordinate nuqs URL state with a global store like Zustand?

The main rule is to pick one source of truth for each piece of state. Values that should survive a reload or be shared by link belong in the URL, and transient UI such as hover state, open panels that do not need to be linked, or drag positions belong in the store. Mirroring the same value into both places creates two copies that drift apart. If a store action needs to change a search param, call the nuqs setter from the component that owns the hook and pass the result down, because store code that runs outside React cannot call hooks.

## 134: How would you implement undo and redo using history push with nuqs?

nuqs has no undo function, so the undo stack has to come from the browser history or from your own state. Using `history: 'push'` on discrete actions makes each change a separate entry, and the browser Back and Forward buttons then move through those changes, with nuqs updating the hook values to match. An explicit undo button can call `window.history.back()`, but it should check that there is a previous state inside your app first. Commit only meaningful steps, such as the end of a drag or a slider release, because a push for every intermediate value fills the history with noise.

```tsx
"use client";
import { parseAsInteger, useQueryState } from "nuqs";

export function Zoom() {
  // Each committed zoom change is a history entry
  const [zoom, setZoom] = useQueryState(
    "zoom",
    parseAsInteger.withDefault(100).withOptions({ history: "push" }),
  );
  return <button onClick={() => setZoom(zoom + 10)}>Zoom in ({zoom}%)</button>;
}
```

## 135: How do you handle back and forward navigation correctly with push history?

Because nuqs reads the URL, the hook values follow the Back and Forward buttons without extra code. The risk is in what you choose to push. Pushing on every keystroke makes the user press Back many times to leave a search, so use `replace` for text input and `push` for tabs, filters applied with a button, or other discrete steps. A default-valued key is removed from the URL, so going back to the start may show a shorter URL, but the parsed state is still the default. Multiple setter calls in the same tick become a single URL update, so one user action creates one history entry.

```tsx
"use client";
import {
  debounce,
  parseAsString,
  parseAsStringLiteral,
  useQueryState,
} from "nuqs";

const parseAsTab = parseAsStringLiteral(["overview", "billing"] as const)
  .withDefault("overview")
  .withOptions({ history: "push" });

const parseAsQuery = parseAsString.withDefault("").withOptions({
  history: "replace",
  limitUrlUpdates: debounce(300),
});

export function Settings() {
  const [tab, setTab] = useQueryState("tab", parseAsTab);
  const [query, setQuery] = useQueryState("q", parseAsQuery);
  // ...
  return null;
}
```

## 136: Why does clearOnDefault default to true in nuqs 2, and what are the trade-offs?

With `clearOnDefault` on, a value that equals the default is removed from the URL, so each state has one canonical URL. That keeps links short and makes two links to the same view identical, which helps caching and sharing. The cost is that a URL like `?page=1` changes to a URL without the key, which can surprise people who expect explicit values in analytics or in logs. If you need the value visible, turn it off for that one parser, and keep the setting consistent with any server-built links that use `createSerializer`.

```tsx
const [page, setPage] = useQueryState(
  "page",
  parseAsInteger.withDefault(1).withOptions({ clearOnDefault: false }),
);
```

## 137: How does default value handling interact with server-rendered links?

A server-built link should match what the client would produce, or the page can show a different state after a click. Passing a default value to `createSerializer` with `clearOnDefault` produces a clean link, and the server parses the missing key back to the same default. Setting a key to `null` in the values object removes it from the base URL, which is useful when a link should drop a filter that the current page already has. Use the same parsers on the server and the client so the defaults cannot drift apart.

```ts
import { createSerializer, parseAsInteger, parseAsString } from "nuqs/server";

const parsers = {
  q: parseAsString.withDefault(""),
  page: parseAsInteger.withDefault(1),
};

const serialize = createSerializer(parsers, { clearOnDefault: true });

// "/products?q=shoes&page=2", or "/products" when the values are defaults
export const nextPageHref = (q: string) =>
  serialize("/products", { q, page: 2 });
```

## 138: How do you handle arrays with separators that may appear inside values?

`parseAsArrayOf` splits the string on its separator, so any value that contains the separator is broken into two items. You can avoid this by choosing a separator that never appears in your data and validating the values, but the more reliable option is `parseAsNativeArrayOf`. It uses repeated keys such as `?tag=a&tag=b`, so no splitting happens and every value survives intact. Choose the native form for free-text values, and keep the separator form only for short, controlled values such as IDs.

```ts
import { parseAsArrayOf, parseAsNativeArrayOf, parseAsString } from "nuqs";

// Comma separated: "?colors=red,blue". A value containing a comma would split.
const parseAsColors = parseAsArrayOf(parseAsString, ",").withDefault([]);

// Repeated keys: "?tag=a&tag=b". Values keep any characters they contain.
const parseAsTags = parseAsNativeArrayOf(parseAsString).withDefault([]);
```

## 139: How do you test throttled or debounced URL updates?

The testing adapter disables rate limiting by default, so you have to turn it on with `rateLimitFactor: 1` when you want to test timing. The hook value changes immediately, so assert on the value right after each call, and assert on the URL only after you advance the timers past the limit. Use fake timers in your test runner and check the number of URL writes through `onUrlUpdate`. The exact timer calls depend on your test setup, so confirm the test fails when the limit is removed.

```tsx
import { act, renderHook } from "@testing-library/react";
import { expect, it, vi } from "vitest";
import { debounce, parseAsString, useQueryState } from "nuqs";
import { withNuqsTestingAdapter } from "nuqs/adapters/testing";

it("writes the URL once after the debounce window", async () => {
  vi.useFakeTimers();
  const onUrlUpdate = vi.fn();
  const wrapper = withNuqsTestingAdapter({ onUrlUpdate, rateLimitFactor: 1 });

  const { result } = renderHook(
    () =>
      useQueryState(
        "q",
        parseAsString.withOptions({ limitUrlUpdates: debounce(300) }),
      ),
    { wrapper },
  );

  act(() => {
    result.current[1]("a");
  });
  act(() => {
    result.current[1]("ab");
  });
  expect(result.current[0]).toBe("ab");

  await act(() => vi.advanceTimersByTimeAsync(300));
  expect(onUrlUpdate).toHaveBeenCalledTimes(1);
  vi.useRealTimers();
});
```

## 140: How do you test server-side cache and loader code?

Loaders are plain functions that accept URL strings, URLs, and request-like input, so most of their behavior can be tested in a normal unit test with no server running. Check the default values, check that invalid input falls back to the default in non-strict mode, and check that `strict: true` throws. A cache can be tested through its `parse` method by passing a Promise, as Next.js 15 does for `searchParams`. The `get` and `all` methods only work during a render for the same request, so test those through the page or component that calls them, in a request-like setup.

```ts
import { createLoader, parseAsInteger } from "nuqs/server";
import { expect, test } from "vitest";

const load = createLoader({ page: parseAsInteger.withDefault(1) });

test("invalid values fall back to the default", async () => {
  expect(await load("https://example.test/products?page=abc")).toEqual({
    page: 1,
  });
});

test("strict mode throws on invalid values", async () => {
  // Wrapping the call catches both synchronous and asynchronous throws
  await expect(
    Promise.resolve().then(() =>
      load("https://example.test/products?page=abc", { strict: true }),
    ),
  ).rejects.toThrow();
});
```

## 141: How does nuqs behave in React Strict Mode and concurrent rendering?

Strict Mode renders components twice in development, and it runs effects twice on mount, so anything with side effects must be safe to repeat. Call nuqs setters from event handlers or effects, never during render, because a setter during render can cause an update that triggers another render in a loop. An effect that sets a default value runs twice in development, which is harmless because setting the same value again is idempotent. Concurrent features such as `startTransition` let React keep the old UI on screen while the server responds, which is why the transition option is the right tool for shallow false updates.

## 142: How do you measure and reduce re-renders caused by URL state?

Start by measuring with the React DevTools Profiler, so you can see which components re-render when a value changes. A hook re-renders its component when its value changes, and `useQueryStates` returns one object, so any changed key re-renders every component that reads that hook. Split unrelated keys into separate hooks to narrow the blast radius. For array and object values, define an `eq` function on the parser so that equal values do not count as a change, and memoize expensive children that receive URL values as props.

```tsx
"use client";
import { parseAsString, parseAsStringLiteral, useQueryState } from "nuqs";

// Separate hooks: changing the sort does not re-render the search field
export function Filters() {
  const [q, setQ] = useQueryState("q", parseAsString.withDefault(""));
  const [sort, setSort] = useQueryState(
    "sort",
    parseAsStringLiteral(["new", "price"] as const).withDefault("new"),
  );
  return null;
}
```

## 143: How would you use nuqs URL state for analytics or deep linking from emails?

Build the email links on the server with `createSerializer`, so the parameter names and formats match what the page expects. Validate the values again on the landing page with a loader, because a link in an email can be edited or forged. Keep personal data such as user IDs or email addresses out of the query string, since links are forwarded, stored in mail servers, and written into access logs. Use stable, documented key names, because analytics tools read the query string as it is.

```ts
import {
  createSerializer,
  parseAsIsoDate,
  parseAsStringLiteral,
} from "nuqs/server";

const serializeDeepLink = createSerializer({
  status: parseAsStringLiteral(["open", "closed"] as const),
  since: parseAsIsoDate,
});

// Contains only the filters, never a user identifier
export const digestLink = (base: string) =>
  serializeDeepLink(base, { status: "open", since: new Date("2026-12-01") });
```

## 144: How do you handle multi-tab or iframe scenarios with URL state?

Each browser tab has its own URL, so URL state is per tab. A change in one tab does not change another tab unless you add your own sync, and a common choice is the `BroadcastChannel` API, which passes messages between tabs of the same origin. An iframe has its own URL and history, separate from the parent page, so nuqs inside an iframe changes the iframe address and not the address bar of the parent. Check that the embedding page's sandbox settings allow history changes if you rely on them.

## 145: What are the trade-offs between nuqs and TanStack Router built-in search param validation?

TanStack Router validates search params at the route level with `validateSearch`, so the whole search object is typed once for the route, and this fits apps that already build their navigation around that router. nuqs works at the component level with hooks, and it is designed to work with several routers through adapters, so one set of hooks can be reused across frameworks. The TanStack Router adapter for nuqs is experimental, does not support TanStack Start, and does not offer `urlKeys`. For a TanStack Router app that needs route-level typing, the built-in option is usually the simpler choice. Pick nuqs when the state belongs to a component and the same hooks need to work in other stacks.

## 146: How do you design URL state for internationalized routes?

Keep the locale in the path, such as `/fr/products`, and keep search parameter keys and values language neutral. Enum-style values and keys should never be translated, because a link shared between locales must parse the same way everywhere. Translate only the labels in the interface, and format numbers and dates for display with `Intl` at the edge of the UI. Use ISO date parsers and number parsers for the stored values, since these forms are the same in every locale.

## 147: How do you handle authentication redirects that must keep search params?

When a user without a session opens a protected page, the redirect should carry the full path and query string as a return target. Build the target in middleware from `req.nextUrl`, and set it as a `next` parameter on the login URL. On the login page, accept the target only if it is a relative path, because an unchecked value can send users to another site after login. The `hasSession` function below stands in for your own session check.

```ts
// middleware.ts
import { NextResponse, type NextRequest } from "next/server";

export function middleware(req: NextRequest) {
  if (!hasSession(req)) {
    const url = new URL("/login", req.url);
    url.searchParams.set("next", req.nextUrl.pathname + req.nextUrl.search);
    return NextResponse.redirect(url);
  }
  return NextResponse.next();
}
```

## 148: What would you check when a nuqs update causes an infinite render loop?

Most loops come from a value that changes identity on every render. Common causes are a parser object or a `withDefault([])` created inside the component, an effect that sets a value and also depends on that value, and an array or object value without an `eq` function, so nuqs sees a new value on each render. Move parser definitions to module scope, add an `eq` function for arrays and objects, and check each effect for a setter call that depends on the value it writes. Turning on debug logs with `localStorage.debug = 'nuqs'` shows which updates keep firing, which usually points to the component that is looping. The example below shows the usual pattern: an effect that writes a value and depends on a value that the write itself changes. The fix moves the parser to module scope and writes only when the value actually differs.

```tsx
"use client";
import { useEffect } from "react";
import { parseAsStringLiteral, useQueryState } from "nuqs";

// Module scope: the parser keeps the same identity on every render
const parseAsSize = parseAsStringLiteral(["s", "m", "l"] as const).withDefault(
  "m",
);

export function SizePicker({
  allowed,
}: {
  allowed: readonly ("s" | "m" | "l")[];
}) {
  const [size, setSize] = useQueryState("size", parseAsSize);

  useEffect(() => {
    // Only write when the current value is not allowed
    if (!allowed.includes(size)) setSize(allowed[0]);
  }, [allowed, size, setSize]);

  return null;
}
```

## 149: How would you design an accessible search experience backed by URL state?

Label the search field, and keep focus in the field while results update, so that a screen reader user does not lose their place. Announce the result count in a live region with `role="status"`, which updates without moving focus. Debounce the URL writes so screen readers are not flooded with changes, and keep the default `scroll: false` so the page does not jump. Give the clear button an accessible name, and make sure that a shared link opens the same filtered view with the same announced count.

```tsx
"use client";
import { debounce, parseAsString, useQueryState } from "nuqs";

const parseAsSearch = parseAsString.withDefault("").withOptions({
  limitUrlUpdates: debounce(300),
});

export function ProductSearch({ count }: { count: number }) {
  const [q, setQ] = useQueryState("q", parseAsSearch);
  return (
    <>
      <label htmlFor="product-search">Search products</label>
      <input
        id="product-search"
        type="search"
        value={q}
        onChange={(e) => setQ(e.target.value)}
      />
      <p role="status">{count} results</p>
    </>
  );
}
```

## 150: What are the main limitations of nuqs you should mention in a design review?

Values in the URL are strings, so complex state has to be serialized, and everything in the URL is visible to users and logged by servers, so secrets must never go there. Keep URLs under about 2000 characters to be safe, since some browsers allow more but chat apps, email clients, and servers truncate long links. Browsers also rate-limit History API calls, so frequent updates need throttling or debouncing. Shallow false updates cost a server round trip each time. Some adapters are deprecated (Remix and React Router v6), the TanStack Router adapter is experimental, and nuqs 2 is ESM-only and needs Next.js 14.2 or newer. No v3 is released yet, so design reviews should not assume any v3 behavior.
