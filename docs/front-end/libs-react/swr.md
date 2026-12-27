# SWR Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about SWR, the React data fetching library from Vercel: 50 easy, 50 moderate and 50 advanced. The answers target SWR 2.x, using the 2.4 line for the API details. Code examples use JavaScript and JSX.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is SWR?](#1-what-is-swr)
- [2: What does the stale-while-revalidate strategy mean?](#2-what-does-the-stale-while-revalidate-strategy-mean)
- [3: How do you install SWR?](#3-how-do-you-install-swr)
- [4: What is the main hook in SWR?](#4-what-is-the-main-hook-in-swr)
- [5: What does useSWR return?](#5-what-does-useswr-return)
- [6: What is the key in useSWR?](#6-what-is-the-key-in-useswr)
- [7: Can the key be an array?](#7-can-the-key-be-an-array)
- [8: What is the fetcher function?](#8-what-is-the-fetcher-function)
- [9: What happens when a fetcher throws an error?](#9-what-happens-when-a-fetcher-throws-an-error)
- [10: What is the difference between isLoading and isValidating?](#10-what-is-the-difference-between-isloading-and-isvalidating)
- [11: How do you skip a request in SWR?](#11-how-do-you-skip-a-request-in-swr)
- [12: What is conditional fetching?](#12-what-is-conditional-fetching)
- [13: Does SWR revalidate when the window regains focus?](#13-does-swr-revalidate-when-the-window-regains-focus)
- [14: Does SWR revalidate when the network reconnects?](#14-does-swr-revalidate-when-the-network-reconnects)
- [15: What does the refreshInterval option do?](#15-what-does-the-refreshinterval-option-do)
- [16: How do you set a default fetcher for the whole app?](#16-how-do-you-set-a-default-fetcher-for-the-whole-app)
- [17: What is SWRConfig?](#17-what-is-swrconfig)
- [18: How do you read the SWR config from a component?](#18-how-do-you-read-the-swr-config-from-a-component)
- [19: What is the global mutate function?](#19-what-is-the-global-mutate-function)
- [20: How does the global mutate differ from the mutate returned by useSWR?](#20-how-does-the-global-mutate-differ-from-the-mutate-returned-by-useswr)
- [21: What does calling mutate with no data do?](#21-what-does-calling-mutate-with-no-data-do)
- [22: How do you update the cache without a new request?](#22-how-do-you-update-the-cache-without-a-new-request)
- [23: What does the dedupingInterval option do?](#23-what-does-the-dedupinginterval-option-do)
- [24: Why do multiple components using the same key make only one request?](#24-why-do-multiple-components-using-the-same-key-make-only-one-request)
- [25: What is the default cache in SWR?](#25-what-is-the-default-cache-in-swr)
- [26: What is the keepPreviousData option?](#26-what-is-the-keeppreviousdata-option)
- [27: How do you give SWR initial data?](#27-how-do-you-give-swr-initial-data)
- [28: What is the difference between fallbackData and fallback?](#28-what-is-the-difference-between-fallbackdata-and-fallback)
- [29: What does the isPaused option do?](#29-what-does-the-ispaused-option-do)
- [30: How do you handle errors for all requests in one place?](#30-how-do-you-handle-errors-for-all-requests-in-one-place)
- [31: What is the onSuccess option?](#31-what-is-the-onsuccess-option)
- [32: What does the shouldRetryOnError option do?](#32-what-does-the-shouldretryonerror-option-do)
- [33: How many retries does SWR make after an error?](#33-how-many-retries-does-swr-make-after-an-error)
- [34: Can you use SWR with plain JavaScript without React?](#34-can-you-use-swr-with-plain-javascript-without-react)
- [35: Which React versions does SWR support?](#35-which-react-versions-does-swr-support)
- [36: Does SWR work with Next.js?](#36-does-swr-work-with-nextjs)
- [37: Do you need to use the Suspense option?](#37-do-you-need-to-use-the-suspense-option)
- [38: What is the typical way to handle a loading state?](#38-what-is-the-typical-way-to-handle-a-loading-state)
- [39: Can SWR data be shared between two different components?](#39-can-swr-data-be-shared-between-two-different-components)
- [40: Does SWR fetch data on the server?](#40-does-swr-fetch-data-on-the-server)
- [41: What is the difference between SWR and a state manager like Redux?](#41-what-is-the-difference-between-swr-and-a-state-manager-like-redux)
- [42: What is the difference between SWR and React Query?](#42-what-is-the-difference-between-swr-and-react-query)
- [43: Does SWR automatically refetch data when the component mounts?](#43-does-swr-automatically-refetch-data-when-the-component-mounts)
- [44: How do you turn off revalidation on mount?](#44-how-do-you-turn-off-revalidation-on-mount)
- [45: What is the difference between the data field and the mutate return value?](#45-what-is-the-difference-between-the-data-field-and-the-mutate-return-value)
- [46: Is SWR a good fit for forms?](#46-is-swr-a-good-fit-for-forms)
- [47: Does SWR have a built-in way to show loading on the first render only?](#47-does-swr-have-a-built-in-way-to-show-loading-on-the-first-render-only)
- [48: Does SWR cache error results?](#48-does-swr-cache-error-results)
- [49: Can SWR keys include objects?](#49-can-swr-keys-include-objects)
- [50: What is the one-line summary of SWR?](#50-what-is-the-one-line-summary-of-swr)

### Moderate Questions (51-100)

- [51: How do you write a fetcher that sends an auth header?](#51-how-do-you-write-a-fetcher-that-sends-an-auth-header)
- [52: How do you pass extra arguments to a fetcher with an array key?](#52-how-do-you-pass-extra-arguments-to-a-fetcher-with-an-array-key)
- [53: How do you write a fetcher that uses an object key?](#53-how-do-you-write-a-fetcher-that-uses-an-object-key)
- [54: What does revalidateIfStale do?](#54-what-does-revalidateifstale-do)
- [55: What is the difference between revalidateOnMount and revalidateIfStale?](#55-what-is-the-difference-between-revalidateonmount-and-revalidateifstale)
- [56: How do you refresh data only when the tab is visible?](#56-how-do-you-refresh-data-only-when-the-tab-is-visible)
- [57: How do you stop polling when the device is offline?](#57-how-do-you-stop-polling-when-the-device-is-offline)
- [58: What does focusThrottleInterval do?](#58-what-does-focusthrottleinterval-do)
- [59: How do you set a conditional refresh interval?](#59-how-do-you-set-a-conditional-refresh-interval)
- [60: What does errorRetryInterval do?](#60-what-does-errorretryinterval-do)
- [61: How do you customize the retry logic?](#61-how-do-you-customize-the-retry-logic)
- [62: How do you use SWR with a POST request?](#62-how-do-you-use-swr-with-a-post-request)
- [63: What does useSWRMutation return?](#63-what-does-useswrmutation-return)
- [64: Show a basic useSWRMutation example.](#64-show-a-basic-useswrmutation-example)
- [65: How does the fetcher in useSWRMutation receive its input?](#65-how-does-the-fetcher-in-useswrmutation-receive-its-input)
- [66: Does useSWRMutation send the request when the component renders?](#66-does-useswrmutation-send-the-request-when-the-component-renders)
- [67: What is an optimistic update?](#67-what-is-an-optimistic-update)
- [68: How do you do an optimistic update with the bound mutate?](#68-how-do-you-do-an-optimistic-update-with-the-bound-mutate)
- [69: What does populateCache do?](#69-what-does-populatecache-do)
- [70: What does rollbackOnError do?](#70-what-does-rollbackonerror-do)
- [71: What is the default value of revalidate in mutate?](#71-what-is-the-default-value-of-revalidate-in-mutate)
- [72: How do you update a list item in one request and keep the other items?](#72-how-do-you-update-a-list-item-in-one-request-and-keep-the-other-items)
- [73: How do you update a single item and the list at once?](#73-how-do-you-update-a-single-item-and-the-list-at-once)
- [74: How do you use the global mutate with a key filter?](#74-how-do-you-use-the-global-mutate-with-a-key-filter)
- [75: What does the useSWRMutation option optimisticData do?](#75-what-does-the-useswrmutation-option-optimisticdata-do)
- [76: What does throwOnError do in useSWRMutation?](#76-what-does-throwonerror-do-in-useswrmutation)
- [77: How do you handle a mutation error without a try and catch block?](#77-how-do-you-handle-a-mutation-error-without-a-try-and-catch-block)
- [78: What is the useSWRInfinite hook for?](#78-what-is-the-useswrinfinite-hook-for)
- [79: How does useSWRInfinite know which page to fetch?](#79-how-does-useswrinfinite-know-which-page-to-fetch)
- [80: What does setSize do in useSWRInfinite?](#80-what-does-setsize-do-in-useswrinfinite)
- [81: How do you know there are no more pages?](#81-how-do-you-know-there-are-no-more-pages)
- [82: How do you fetch a page in advance?](#82-how-do-you-fetch-a-page-in-advance)
- [83: What is the preload function used for?](#83-what-is-the-preload-function-used-for)
- [84: What is a subscription in SWR?](#84-what-is-a-subscription-in-swr)
- [85: Show how useSWRSubscription works.](#85-show-how-useswrsubscription-works)
- [86: How does SWR share one cache between all components?](#86-how-does-swr-share-one-cache-between-all-components)
- [87: How do you set a custom cache?](#87-how-do-you-set-a-custom-cache)
- [88: How do you persist the SWR cache across reloads?](#88-how-do-you-persist-the-swr-cache-across-reloads)
- [89: Why would you use a new provider in a test?](#89-why-would-you-use-a-new-provider-in-a-test)
- [90: How do you test a component that uses useSWR?](#90-how-do-you-test-a-component-that-uses-useswr)
- [91: What is the use option in SWR config?](#91-what-is-the-use-option-in-swr-config)
- [92: Show a simple SWR middleware.](#92-show-a-simple-swr-middleware)
- [93: What is the compare option?](#93-what-is-the-compare-option)
- [94: Why does SWR sometimes return the same object reference after revalidation?](#94-why-does-swr-sometimes-return-the-same-object-reference-after-revalidation)
- [95: What does the onLoadingSlow callback do?](#95-what-does-the-onloadingslow-callback-do)
- [96: How do you pause a SWR hook when a modal is open?](#96-how-do-you-pause-a-swr-hook-when-a-modal-is-open)
- [97: How do you disable focus revalidation for one hook only?](#97-how-do-you-disable-focus-revalidation-for-one-hook-only)
- [98: How do you share settings across hooks without repeating them?](#98-how-do-you-share-settings-across-hooks-without-repeating-them)
- [99: How do you use SWR with GraphQL?](#99-how-do-you-use-swr-with-graphql)
- [100: How do you handle a 401 error across all requests?](#100-how-do-you-handle-a-401-error-across-all-requests)

### Advanced Questions (101-150)

- [101: How does SWR's cache work internally?](#101-how-does-swrs-cache-work-internally)
- [102: How does SWR handle race conditions between responses?](#102-how-does-swr-handle-race-conditions-between-responses)
- [103: Does SWR cancel the old request when the key changes?](#103-does-swr-cancel-the-old-request-when-the-key-changes)
- [104: How does SWR decide whether a revalidation is needed on mount?](#104-how-does-swr-decide-whether-a-revalidation-is-needed-on-mount)
- [105: How does deduplication work across time?](#105-how-does-deduplication-work-across-time)
- [106: What happens when a mutation and a revalidation run at the same time?](#106-what-happens-when-a-mutation-and-a-revalidation-run-at-the-same-time)
- [107: How do you handle a mutation that is still running when the user triggers another?](#107-how-do-you-handle-a-mutation-that-is-still-running-when-the-user-triggers-another)
- [108: How does SWR behave with server-side rendering and hydration?](#108-how-does-swr-behave-with-server-side-rendering-and-hydration)
- [109: What is the cause of a hydration mismatch with SWR?](#109-what-is-the-cause-of-a-hydration-mismatch-with-swr)
- [110: How do you prefetch data for a server component in Next.js with SWR?](#110-how-do-you-prefetch-data-for-a-server-component-in-nextjs-with-swr)
- [111: How do you avoid a waterfall when you use SWR in nested components?](#111-how-do-you-avoid-a-waterfall-when-you-use-swr-in-nested-components)
- [112: How does SWR interact with React concurrent features?](#112-how-does-swr-interact-with-react-concurrent-features)
- [113: How does suspense mode differ from the default mode?](#113-how-does-suspense-mode-differ-from-the-default-mode)
- [114: What is a risk of using suspense mode with many keys?](#114-what-is-a-risk-of-using-suspense-mode-with-many-keys)
- [115: How do you use error boundaries with SWR suspense?](#115-how-do-you-use-error-boundaries-with-swr-suspense)
- [116: How do you control memory use for a large cache?](#116-how-do-you-control-memory-use-for-a-large-cache)
- [117: How does SWR keep the cache in sync across browser tabs?](#117-how-does-swr-keep-the-cache-in-sync-across-browser-tabs)
- [118: How do you implement a custom cache backed by IndexedDB?](#118-how-do-you-implement-a-custom-cache-backed-by-indexeddb)
- [119: Why does SWR not use a built-in request cancellation?](#119-why-does-swr-not-use-a-built-in-request-cancellation)
- [120: What are the trade-offs of SWR's default cache lifetime?](#120-what-are-the-trade-offs-of-swrs-default-cache-lifetime)
- [121: How do you clear all SWR data on logout?](#121-how-do-you-clear-all-swr-data-on-logout)
- [122: How does SWR's deep-equal check affect performance?](#122-how-does-swrs-deep-equal-check-affect-performance)
- [123: How would you design a schema-aware cache with SWR?](#123-how-would-you-design-a-schema-aware-cache-with-swr)
- [124: How do you handle optimistic updates that depend on many keys?](#124-how-do-you-handle-optimistic-updates-that-depend-on-many-keys)
- [125: What is the risk of a stale optimistic update?](#125-what-is-the-risk-of-a-stale-optimistic-update)
- [126: How do you handle a partial failure in a batch mutation?](#126-how-do-you-handle-a-partial-failure-in-a-batch-mutation)
- [127: How would you build a retry queue for offline mutations with SWR?](#127-how-would-you-build-a-retry-queue-for-offline-mutations-with-swr)
- [128: How do you test SWR retry behavior?](#128-how-do-you-test-swr-retry-behavior)
- [129: What is the role of the use option in middleware order?](#129-what-is-the-role-of-the-use-option-in-middleware-order)
- [130: How do you write a middleware that caches to localStorage?](#130-how-do-you-write-a-middleware-that-caches-to-localstorage)
- [131: How does SWR compare with a hand-written useEffect fetch?](#131-how-does-swr-compare-with-a-hand-written-useeffect-fetch)
- [132: How can you use SWR with a Redux store?](#132-how-can-you-use-swr-with-a-redux-store)
- [133: How do you make SWR work with Zustand?](#133-how-do-you-make-swr-work-with-zustand)
- [134: What is the hidden cost of many polling keys?](#134-what-is-the-hidden-cost-of-many-polling-keys)
- [135: How do you scale a large app that uses SWR across many teams?](#135-how-do-you-scale-a-large-app-that-uses-swr-across-many-teams)
- [136: What key naming rules make cache management easier?](#136-what-key-naming-rules-make-cache-management-easier)
- [137: Why can a key with an unused value cause bugs?](#137-why-can-a-key-with-an-unused-value-cause-bugs)
- [138: How do you debug an SWR request that never runs?](#138-how-do-you-debug-an-swr-request-that-never-runs)
- [139: How do you debug stale data that does not update?](#139-how-do-you-debug-stale-data-that-does-not-update)
- [140: What does the SWR devtools package help with?](#140-what-does-the-swr-devtools-package-help-with)
- [141: How does SWR handle a response with an unexpected shape?](#141-how-does-swr-handle-a-response-with-an-unexpected-shape)
- [142: How do you handle paginated APIs that use offsets instead of cursors?](#142-how-do-you-handle-paginated-apis-that-use-offsets-instead-of-cursors)
- [143: How do you cache data for a long time and still show fresh values?](#143-how-do-you-cache-data-for-a-long-time-and-still-show-fresh-values)
- [144: How do you handle a large list with SWR and virtualization?](#144-how-do-you-handle-a-large-list-with-swr-and-virtualization)
- [145: What is the impact of frequent revalidation on server load?](#145-what-is-the-impact-of-frequent-revalidation-on-server-load)
- [146: How do you make SWR respect HTTP cache headers?](#146-how-do-you-make-swr-respect-http-cache-headers)
- [147: How do you handle authentication refresh in SWR?](#147-how-do-you-handle-authentication-refresh-in-swr)
- [148: How do you prevent a flood of retries from many tabs?](#148-how-do-you-prevent-a-flood-of-retries-from-many-tabs)
- [149: How do you design the error UI around SWR error states?](#149-how-do-you-design-the-error-ui-around-swr-error-states)
- [150: When would you choose a different library over SWR?](#150-when-would-you-choose-a-different-library-over-swr)

---

# Easy Questions (1-50)

## 1: What is SWR?

SWR is a React data fetching library made by Vercel. The name comes from stale-while-revalidate, a caching strategy from HTTP (RFC 5861). SWR returns cached data first, which may be stale, then sends a request in the background and updates the UI when fresh data arrives.

## 2: What does the stale-while-revalidate strategy mean?

The cache returns the stored value right away so the UI can render. At the same time, the library revalidates, which means it fetches the latest value and updates the cache and the UI. The user sees something fast, and the data catches up after the request finishes.

## 3: How do you install SWR?

Run `npm i swr`, `pnpm add swr`, `yarn add swr` or `bun add swr` in the project folder. SWR has no required peer dependencies other than React.

## 4: What is the main hook in SWR?

The main hook is `useSWR`. It takes a key, a fetcher function and an optional config object, and it returns the current state of that data.

```jsx
import useSWR from "swr";

const fetcher = (url) => fetch(url).then((res) => res.json());

function Profile() {
  const { data, error, isLoading } = useSWR("/api/user", fetcher);

  if (error) return <p>Failed to load</p>;
  if (isLoading) return <p>Loading</p>;
  return <p>Hello, {data.name}</p>;
}
```

## 5: What does useSWR return?

`useSWR` returns an object with `data`, `error`, `isLoading`, `isValidating` and `mutate`. `data` holds the last successful result, `error` holds the thrown error, and `mutate` updates or revalidates that key.

## 6: What is the key in useSWR?

The key identifies the cached data. It is usually a string such as `'/api/user'`, but it can also be an array or an object. SWR uses the key to store the data in the cache and to share it between components.

## 7: Can the key be an array?

Yes. An array key is common when the request needs several values. SWR passes each item to the fetcher as separate arguments.

```jsx
const { data } = useSWR(["/api/users", userId], ([url, id]) =>
  fetch(`${url}/${id}`).then((res) => res.json()),
);
```

## 8: What is the fetcher function?

The fetcher is the function that actually retrieves data. SWR calls it with the key and expects a promise that resolves to the data. Any function that returns a promise works, including `fetch`, Axios or a GraphQL client.

## 9: What happens when a fetcher throws an error?

SWR catches the error and stores it in the `error` field. The fetcher does not need a try and catch block for that. `fetch` does not reject on HTTP 404 or 500 by default, so check `res.ok` and throw yourself if you want those to become errors.

```jsx
const fetcher = async (url) => {
  const res = await fetch(url);
  if (!res.ok) throw new Error("Request failed");
  return res.json();
};
```

## 10: What is the difference between isLoading and isValidating?

`isLoading` is true only during the first request for a key, when there is no data yet. `isValidating` is true whenever any request for that key is in flight, including background revalidation after data is already shown.

## 11: How do you skip a request in SWR?

Pass `null`, `undefined` or `false` as the key. SWR then does not call the fetcher. This is useful when a value needed for the request is not ready yet.

```jsx
const { data } = useSWR(userId ? `/api/users/${userId}` : null, fetcher);
```

## 12: What is conditional fetching?

Conditional fetching means a request runs only when a condition is true. In SWR this is done by setting the key to a falsy value when the condition is false, not by calling a hook inside an if statement.

## 13: Does SWR revalidate when the window regains focus?

Yes. The `revalidateOnFocus` option defaults to `true`, so SWR revalidates a key when the user returns to the browser tab. You can turn it off with `revalidateOnFocus: false`.

## 14: Does SWR revalidate when the network reconnects?

Yes. The `revalidateOnReconnect` option defaults to `true`. When the browser comes back online, SWR revalidates its keys.

## 15: What does the refreshInterval option do?

`refreshInterval` polls the data on a fixed interval in milliseconds. The default is `0`, which means polling is off.

```jsx
const { data } = useSWR("/api/status", fetcher, { refreshInterval: 3000 });
```

## 16: How do you set a default fetcher for the whole app?

Wrap the app in `SWRConfig` and pass the fetcher in the `value` prop. Every `useSWR` call inside the provider then uses it, unless the hook passes its own fetcher.

```jsx
import { SWRConfig } from "swr";

const fetcher = (url) => fetch(url).then((res) => res.json());

export default function App({ children }) {
  return <SWRConfig value={{ fetcher }}>{children}</SWRConfig>;
}
```

## 17: What is SWRConfig?

`SWRConfig` is a provider component that sets default options for every SWR hook under it. Common values are the fetcher, retry behavior, polling and error handlers. Nested providers override the outer values.

## 18: How do you read the SWR config from a component?

Use the `useSWRConfig` hook. It returns the current config and the global `mutate` function bound to the active cache.

## 19: What is the global mutate function?

The `mutate` function exported from `swr` lets you update or revalidate any key from anywhere, even outside a component. It is useful after a form submit in a different part of the app.

```jsx
import { mutate } from "swr";

await mutate("/api/user");
```

## 20: How does the global mutate differ from the mutate returned by useSWR?

The `mutate` returned by `useSWR` is bound to that hook's key, so you can call it as `mutate(newData)`. The global `mutate` needs the key as its first argument, as in `mutate('/api/user', newData)`.

## 21: What does calling mutate with no data do?

Calling `mutate(key)` with no data triggers a revalidation. SWR fetches the key again and updates the UI when the new value arrives.

## 22: How do you update the cache without a new request?

Pass the new data to `mutate` and set `revalidate: false`. The cache changes right away and no fetch runs.

```jsx
mutate("/api/user", { ...user, name: "Ana" }, { revalidate: false });
```

## 23: What does the dedupingInterval option do?

`dedupingInterval` sets the time window in milliseconds during which identical requests are merged. The default is `2000`, which means two components asking for the same key within two seconds share one request.

## 24: Why do multiple components using the same key make only one request?

All hooks with the same key read from one shared cache. SWR deduplicates the requests, so the fetcher runs once and every component gets the same result.

## 25: What is the default cache in SWR?

By default, SWR keeps its cache in memory in a `Map` for the lifetime of the page. The data is lost on a full page reload unless you persist it with a custom provider.

## 26: What is the keepPreviousData option?

`keepPreviousData` keeps the old data on screen while a new key loads. This avoids a flash of empty content, which is helpful in pagination or search screens.

```jsx
const { data, isLoading } = useSWR(`/api/posts?page=${page}`, fetcher, {
  keepPreviousData: true,
});
```

## 27: How do you give SWR initial data?

Use the `fallbackData` option. It is used when the cache is empty, and SWR still revalidates after it renders.

```jsx
const { data } = useSWR("/api/user", fetcher, {
  fallbackData: { name: "Guest" },
});
```

## 28: What is the difference between fallbackData and fallback?

`fallbackData` is a per-hook option for one key. `fallback` is a value in `SWRConfig` that maps keys to data, usually filled with data loaded on the server, so many hooks can be seeded at once.

## 29: What does the isPaused option do?

`isPaused` returns true to stop SWR from fetching. It is useful when a feature is disabled or the user is in a state where requests should wait.

## 30: How do you handle errors for all requests in one place?

Use the `onError` callback in `SWRConfig`. It runs for every failed request under that provider, so you can log errors or show a notification.

```jsx
<SWRConfig value={{ onError: (err, key) => console.error(key, err) }}>
  {children}
</SWRConfig>
```

## 31: What is the onSuccess option?

`onSuccess` is a callback that runs after a successful fetch. It receives the new data, the key and the config. It is a good place for side effects that should not run during rendering.

## 32: What does the shouldRetryOnError option do?

`shouldRetryOnError` controls whether SWR retries a failed request. It defaults to `true`. SWR retries with a backoff delay, and you can set it to `false` to stop retries.

## 33: How many retries does SWR make after an error?

The `errorRetryCount` option sets a maximum number of retries. When it is not set, SWR keeps retrying with an exponential backoff delay until the request succeeds or the component unmounts.

## 34: Can you use SWR with plain JavaScript without React?

SWR is built for React. The hooks depend on React state and effects, so the library is a React library and not a general client for other frameworks.

## 35: Which React versions does SWR support?

SWR 2.x supports React 16.11 and newer, including React 18 and React 19. Check the package's peer dependency range in `package.json` for the exact versions when you start a new project.

## 36: Does SWR work with Next.js?

Yes. Vercel makes both SWR and Next.js, and SWR works with the Pages Router and the App Router. Client components can call `useSWR` directly.

## 37: Do you need to use the Suspense option?

No. Suspense is optional. The default mode returns `data` as `undefined` while loading and you handle the state yourself. The `suspense: true` option makes the hook throw a promise instead.

## 38: What is the typical way to handle a loading state?

Check `isLoading` first, then check `error`, then render `data`. Keep the order in mind because `error` can be set while `data` still holds older content.

## 39: Can SWR data be shared between two different components?

Yes. Two components that use the same key read the same cache entry. When one component updates the data with `mutate`, the other one re-renders with the new value.

## 40: Does SWR fetch data on the server?

No, SWR hooks do not fetch during server rendering. You can prefetch data on the server and pass it through `fallback` so the first client render already has data.

## 41: What is the difference between SWR and a state manager like Redux?

SWR manages server data: a cache of responses from an API that can go stale. Redux and similar tools manage client state that the app creates. SWR handles the fetching, revalidation and caching that you would otherwise write by hand.

## 42: What is the difference between SWR and React Query?

Both cache server data and revalidate it. React Query (TanStack Query) has a larger API with more built-in features such as query cancellation, a richer mutation API and devtools. SWR is smaller and has a simpler API.

## 43: Does SWR automatically refetch data when the component mounts?

Yes. By default, `revalidateOnMount` follows the cache state. If data is already in the cache, SWR shows it and revalidates in the background. If the cache is empty, SWR fetches it.

## 44: How do you turn off revalidation on mount?

Set `revalidateOnMount: false`. This keeps the cached value and skips the mount request. Use it with care, because the data may be old.

## 45: What is the difference between the data field and the mutate return value?

`data` is the current value of the key. `mutate` is a function that changes that value or triggers a revalidation. Calling `mutate` does not return the new value to the component directly.

## 46: Is SWR a good fit for forms?

SWR is good for reading and updating server data, such as a list or a profile. For complex form state with validation, pair it with a form library such as React Hook Form and use SWR for the data.

## 47: Does SWR have a built-in way to show loading on the first render only?

Use `isLoading`, which is true only while there is no data. After the first load, `isLoading` stays false even when `isValidating` is true, so you can show a spinner only for the first load.

## 48: Does SWR cache error results?

SWR keeps the last error in the `error` field for the key. A later successful request clears the error and stores the new data.

## 49: Can SWR keys include objects?

Yes. SWR serializes keys with a stable hash, so objects and arrays with the same content map to the same cache entry. The order of object properties does not change the cache key.

## 50: What is the one-line summary of SWR?

SWR is a small React library that fetches data with a fetcher, caches it by key, shows cached data right away, and revalidates in the background on focus, reconnect or a timer.

# Moderate Questions (51-100)

## 51: How do you write a fetcher that sends an auth header?

Read the token inside the fetcher and attach it to the request. Keep the fetcher as a plain function so every hook can use it.

```jsx
const fetcher = (url) =>
  fetch(url, {
    headers: { Authorization: `Bearer ${getToken()}` },
  }).then((res) => {
    if (!res.ok) throw new Error("Request failed");
    return res.json();
  });
```

## 52: How do you pass extra arguments to a fetcher with an array key?

Put the extra values in the array key. SWR spreads the array into the fetcher arguments, so the fetcher receives them in order.

```jsx
const fetcher = (url, params) =>
  fetch(`${url}?${new URLSearchParams(params)}`).then((res) => res.json());

const { data } = useSWR(["/api/search", { q: term, page }], fetcher);
```

## 53: How do you write a fetcher that uses an object key?

Object keys work because SWR hashes them. Pass the object as the key and destructure it in the fetcher. Keep only values that matter for the request in the key, so unrelated changes do not create new cache entries.

## 54: What does revalidateIfStale do?

`revalidateIfStale` controls whether SWR revalidates cached data on mount when the cache already has a value. It defaults to `true`. Setting it to `false` shows the cache and skips the mount request, but focus and reconnect revalidation still run.

## 55: What is the difference between revalidateOnMount and revalidateIfStale?

`revalidateOnMount` is the explicit switch for whether a hook revalidates when it mounts. When it is not set, SWR decides from the cache state: an empty cache is fetched, and a cache with data is revalidated only if `revalidateIfStale` is `true`. Setting `revalidateOnMount` overrides that rule.

## 56: How do you refresh data only when the tab is visible?

Keep the default `refreshWhenHidden: false`. SWR skips polling while the page is hidden and resumes when it becomes visible again. Set `refreshWhenHidden: true` only if you need polling in background tabs.

## 57: How do you stop polling when the device is offline?

Keep the default `refreshWhenOffline: false`. SWR does not poll while the browser reports that it is offline.

## 58: What does focusThrottleInterval do?

`focusThrottleInterval` sets the minimum time between focus revalidations for one key. The default is `5000` ms. It stops rapid window switches from sending many requests.

## 59: How do you set a conditional refresh interval?

Pass a function to `refreshInterval`. SWR calls it with the latest data, and the return value is the interval in milliseconds. Return `0` to stop polling.

```jsx
useSWR("/api/job", fetcher, {
  refreshInterval: (latestData) => (latestData?.status === "done" ? 0 : 2000),
});
```

## 60: What does errorRetryInterval do?

`errorRetryInterval` sets the base delay between retries after an error. SWR uses it as the starting point of its backoff. You can also change the retry logic with the `onErrorRetry` option.

## 61: How do you customize the retry logic?

Use `onErrorRetry`. The callback receives the error, the key, the config, a `revalidate` function and an options object with the retry count. Call `revalidate` with a delay to schedule the next attempt, or skip it to stop.

```jsx
useSWR("/api/feed", fetcher, {
  onErrorRetry: (error, key, config, revalidate, { retryCount }) => {
    if (error.status === 404) return;
    if (retryCount >= 3) return;
    setTimeout(() => revalidate({ retryCount }), 1000 * 2 ** retryCount);
  },
});
```

## 62: How do you use SWR with a POST request?

A read hook uses GET. For a POST, PUT or DELETE, use `useSWRMutation` from `swr/mutation`, which runs the request when you call `trigger`.

## 63: What does useSWRMutation return?

It returns `trigger`, `data`, `error`, and `isMutating`. `trigger` starts the request and returns a promise. `isMutating` is true while the request is in flight.

## 64: Show a basic useSWRMutation example.

```jsx
import useSWRMutation from "swr/mutation";

async function createPost(url, { arg }) {
  const res = await fetch(url, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(arg),
  });
  if (!res.ok) throw new Error("Create failed");
  return res.json();
}

function NewPost() {
  const { trigger, isMutating } = useSWRMutation("/api/posts", createPost);

  return (
    <button disabled={isMutating} onClick={() => trigger({ title: "Hi" })}>
      Save
    </button>
  );
}
```

## 65: How does the fetcher in useSWRMutation receive its input?

The fetcher receives the key and an object with `arg`. The `arg` value is whatever you passed to `trigger`. The fetcher's first parameter is the key, and the second is the object with `arg`.

## 66: Does useSWRMutation send the request when the component renders?

No. A mutation runs only when `trigger` is called. This is the key difference from `useSWR`, which fetches as soon as the component mounts.

## 67: What is an optimistic update?

An optimistic update shows the expected result in the UI before the server confirms it. If the request fails, SWR can roll the UI back to the old value.

## 68: How do you do an optimistic update with the bound mutate?

Pass the new value as `optimisticData`, along with `rollbackOnError` and `revalidate`. The cache changes right away, the request runs, and SWR revalidates when it finishes.

```jsx
await mutate(
  "/api/todos",
  async (current) => {
    await saveTodo(todo);
    return [...current, todo];
  },
  {
    optimisticData: [...todos, todo],
    rollbackOnError: true,
    populateCache: true,
    revalidate: false,
  },
);
```

## 69: What does populateCache do?

When `populateCache` is `true`, the return value of the mutation function is written to the cache. When it is `false`, the returned value is not stored, and the mutation only triggers a revalidation if `revalidate` is on.

## 70: What does rollbackOnError do?

`rollbackOnError` restores the previous cache value when the mutation fails. It defaults to `true` in the mutation options. It is the usual way to undo an optimistic change.

## 71: What is the default value of revalidate in mutate?

The default is `true`. After a mutation, SWR fetches the key again so the cache matches the server.

## 72: How do you update a list item in one request and keep the other items?

Read the current list, change one item, and send the new list as the mutation result. Do not replace the whole list with only the changed item.

```jsx
mutate(
  "/api/todos",
  (todos) => todos.map((t) => (t.id === id ? { ...t, done: true } : t)),
  { revalidate: false },
);
```

## 73: How do you update a single item and the list at once?

Call `mutate` for each key that changes. For example, update the item key `/api/todos/5` and the list key `/api/todos` in one place so both screens stay in sync.

## 74: How do you use the global mutate with a key filter?

Pass a function as the first argument. SWR calls it with each cache key and revalidates or updates the keys for which it returns `true`. This is useful when a prefix of keys should change together.

```jsx
import { mutate } from "swr";

mutate(
  (key) => typeof key === "string" && key.startsWith("/api/posts"),
  undefined,
  { revalidate: true },
);
```

## 75: What does the useSWRMutation option optimisticData do?

It takes a function that receives the current cached value and returns the optimistic value. The request then runs, and SWR updates the cache with the result or rolls back on error.

## 76: What does throwOnError do in useSWRMutation?

`throwOnError` decides whether the `trigger` promise rejects when the request fails. It defaults to `true`, so you need a try and catch block around `trigger`, or set it to `false` and read `error` from the hook.

## 77: How do you handle a mutation error without a try and catch block?

Set `throwOnError: false` and read the `error` value returned by `useSWRMutation`. Show it in the UI. This avoids unhandled promise rejections when the trigger is called from an event handler.

## 78: What is the useSWRInfinite hook for?

`useSWRInfinite` loads a list of pages, such as an infinite scroll feed. It is imported from `swr/infinite`. Each page is a separate request, and the hook returns all loaded pages as an array.

## 79: How does useSWRInfinite know which page to fetch?

You pass a `getKey` function. It receives the page index and the data from the previous page. It returns the key for that page, or `null` to stop loading more pages.

```jsx
import useSWRInfinite from "swr/infinite";

const getKey = (index, previousPage) => {
  if (previousPage && previousPage.nextCursor === null) return null;
  const cursor = previousPage ? previousPage.nextCursor : "";
  return `/api/feed?cursor=${cursor}`;
};

const { data, size, setSize, isLoading } = useSWRInfinite(getKey, fetcher);
```

## 80: What does setSize do in useSWRInfinite?

`setSize` sets how many pages to load. Calling `setSize(size + 1)` loads the next page, which is how an infinite scroll button or observer works.

## 81: How do you know there are no more pages?

Check `isReachingEnd`. It is true when the last loaded page returned `null` for the next key or when the page is empty.

## 82: How do you fetch a page in advance?

Use `preload` from `swr`. It starts a fetch and stores the result in the cache under the key, so a later `useSWR` call for that key reads it without waiting.

```jsx
import { preload } from "swr";

const fetcher = (url) => fetch(url).then((res) => res.json());

function UserLink() {
  return (
    <a href="/profile" onMouseEnter={() => preload("/api/user", fetcher)}>
      Profile
    </a>
  );
}
```

## 83: What is the preload function used for?

Preload starts a request before a component needs the data, such as on link hover or on route prefetch. When the component mounts, the data is often already in the cache.

## 84: What is a subscription in SWR?

A subscription keeps a connection open, such as a WebSocket or Server-Sent Events stream, and pushes new values into the cache. SWR provides `useSWRSubscription` from `swr/subscription` for this.

## 85: Show how useSWRSubscription works.

The hook takes a key and a subscribe function. The subscribe function gets a `next` callback that you call with new data. It returns a cleanup function that closes the connection.

```jsx
import useSWRSubscription from "swr/subscription";

function Price({ symbol }) {
  const { data, error } = useSWRSubscription(
    ["price", symbol],
    ([, sym], { next }) => {
      const ws = new WebSocket(`wss://example.com/prices/${sym}`);
      ws.onmessage = (event) => next(null, JSON.parse(event.data));
      ws.onerror = () => next(new Error("Socket error"));
      return () => ws.close();
    },
  );

  if (error) return <p>Connection lost</p>;
  return <p>{data?.value ?? "Waiting"}</p>;
}
```

## 86: How does SWR share one cache between all components?

Every hook reads from the cache created by the nearest `SWRConfig` provider, or the default global cache if there is none. Components that share a provider share its cache.

## 87: How do you set a custom cache?

Pass a `provider` function in `SWRConfig`. It returns the cache object. SWR expects a `Map`-like object that has `get`, `set` and `delete`, so you can store data in localStorage or another store.

```jsx
<SWRConfig value={{ provider: () => new Map() }}>{children}</SWRConfig>
```

## 88: How do you persist the SWR cache across reloads?

Create a provider that reads from localStorage at start, writes on `beforeunload`, and returns a `Map` built from the saved data. Keep the stored data small, because large values slow down page load.

## 89: Why would you use a new provider in a test?

The cache is global by default, so data from one test can leak into the next. Wrap each test in `SWRConfig` with `provider: () => new Map()` so every test starts with an empty cache.

## 90: How do you test a component that uses useSWR?

Mock the fetcher through `SWRConfig`, give each test a new cache, and wait for the UI to update with `findBy` queries from Testing Library. Mocking the global `fetch` is another option.

```jsx
render(
  <SWRConfig value={{ provider: () => new Map(), fetcher: mockFetcher }}>
    <Profile />
  </SWRConfig>,
);
```

## 91: What is the use option in SWR config?

The `use` option takes an array of middleware. Each middleware wraps the hook, so it can read or change the key, fetcher and config, and log or transform the result.

## 92: Show a simple SWR middleware.

A middleware is a function that takes the next hook and returns a new hook. Call the next hook at the end so the chain continues.

```jsx
function logger(useSWRNext) {
  return (key, fetcher, config) => {
    const wrapped = (...args) => {
      console.log("fetch", key);
      return fetcher(...args);
    };
    return useSWRNext(key, wrapped, config);
  };
}

<SWRConfig value={{ use: [logger] }}>{children}</SWRConfig>;
```

## 93: What is the compare option?

`compare` is a function that decides whether new data is equal to the old data. When the function returns `true`, SWR keeps the old reference, so the component does not re-render for equal data. The default uses a stable hash.

## 94: Why does SWR sometimes return the same object reference after revalidation?

SWR keeps the old data when the new data is deep equal to it. This avoids extra renders and keeps effect dependencies stable. The `compare` option changes that check if you need a different rule.

## 95: What does the onLoadingSlow callback do?

`onLoadingSlow` runs when a request takes longer than `loadingTimeout`. The default timeout is `3000` ms. Use it to show a message such as "still working" on slow networks.

## 96: How do you pause a SWR hook when a modal is open?

Pass `isPaused: () => isModalOpen`. SWR calls the function before fetching, and no request runs while it returns `true`.

## 97: How do you disable focus revalidation for one hook only?

Pass `revalidateOnFocus: false` in that hook's options. Other hooks in the app keep the default behavior, because options set in a hook override those from `SWRConfig`.

## 98: How do you share settings across hooks without repeating them?

Put the shared options in a `SWRConfig` provider near the top of the tree. Each hook only needs its own key and fetcher, and nested providers can override specific values.

## 99: How do you use SWR with GraphQL?

Use a fetcher that sends the query and variables in a POST body, and use the array key for the query and variables. For a mutation, use `useSWRMutation` with the same fetcher.

```jsx
const gqlFetcher = (query, variables) =>
  fetch("/graphql", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ query, variables }),
  }).then((res) => res.json());

const { data } = useSWR([QUERY, { id }], ([query, variables]) =>
  gqlFetcher(query, variables),
);
```

## 100: How do you handle a 401 error across all requests?

Set a global `onError` in `SWRConfig` that checks the status and redirects to the login page. This keeps the logic in one place instead of in each component.

# Advanced Questions (101-150)

## 101: How does SWR's cache work internally?

SWR stores each key's state in a cache object, usually a `Map`. The state holds the data, the error and the timestamps. Hooks subscribe to changes for their key, so an update in one place re-renders only the hooks that read that key.

## 102: How does SWR handle race conditions between responses?

SWR only commits the response for the latest request for a key. A slow response that arrives after a newer one is discarded, so an old result cannot overwrite fresh data.

## 103: Does SWR cancel the old request when the key changes?

No. SWR does not provide an abort signal to the fetcher. It ignores the old response, but the network request still finishes. If you need to cancel the request, create an `AbortController` in your own code and abort it in a cleanup function.

## 104: How does SWR decide whether a revalidation is needed on mount?

It checks whether the cache has data for the key. If it does, SWR returns that data right away and revalidates when `revalidateIfStale` allows it. If the cache is empty, SWR fetches the key. The `revalidateOnMount` option overrides this rule.

## 105: How does deduplication work across time?

Within the `dedupingInterval` window, a new request for the same key reuses the pending or recent request. After the window ends, a new request is allowed. SWR records the time of the last request for each key to make this decision.

## 106: What happens when a mutation and a revalidation run at the same time?

SWR tracks the current mutation and revalidation state for each key. Use `revalidate` with care here. If a revalidation started before the mutation returns old server data, the mutated value can be replaced. Trigger the revalidation after the mutation finishes so the server value is the one that is kept.

## 107: How do you handle a mutation that is still running when the user triggers another?

Use `isMutating` to disable the button, or handle it in your logic. `useSWRMutation` allows concurrent calls, so you must decide if a second call should wait, be ignored or replace the first.

## 108: How does SWR behave with server-side rendering and hydration?

On the server, SWR renders with the `fallback` data from `SWRConfig`. The client then hydrates with the same data and revalidates after mount, so the HTML and the first client render match.

## 109: What is the cause of a hydration mismatch with SWR?

A mismatch happens when the server and client use different data for the first render, such as a timestamp or a random value in the fetcher result. Provide the same fallback on both sides, or avoid time-dependent values in the first render.

## 110: How do you prefetch data for a server component in Next.js with SWR?

Fetch the data in the server component, then pass it to a client component that wraps the tree in `SWRConfig` with `fallback`. The key in `fallback` must match the key the client hook uses.

```jsx
// Client component
"use client";
import { SWRConfig } from "swr";

export function SWRProvider({ fallback, children }) {
  return <SWRConfig value={{ fallback }}>{children}</SWRConfig>;
}
```

## 111: How do you avoid a waterfall when you use SWR in nested components?

Start all requests as early as possible. Use `preload` in the parent, or lift the hooks to a common parent so requests begin together, instead of waiting for each child to mount and then fetch.

## 112: How does SWR interact with React concurrent features?

SWR hooks read shared cache state and re-render when it changes. They are designed to work with React 18 and later features such as transitions and Suspense, but a transition can show older data while the new key loads, so pair it with `keepPreviousData` when that matters.

## 113: How does suspense mode differ from the default mode?

In suspense mode, the hook throws a promise while data loads, so a Suspense boundary shows the fallback. `data` is always defined when the hook returns. Errors are thrown to the nearest error boundary, unless you handle them in the hook.

## 114: What is a risk of using suspense mode with many keys?

Each suspending hook can create a separate boundary wait, which can cause layout shifts as content appears in stages. Group related hooks under one boundary, or preload data early, to reduce visible waterfalls.

## 115: How do you use error boundaries with SWR suspense?

Wrap the suspending component in an error boundary. When the fetcher throws, the error boundary catches it. Retry logic can call `mutate` or reset the boundary state to try the request again.

## 116: How do you control memory use for a large cache?

Use a custom provider with a bounded store, such as an LRU map, so old keys are removed. Avoid storing very large responses, and filter results on the server when possible.

## 117: How does SWR keep the cache in sync across browser tabs?

By default, each tab has its own in-memory cache. To share updates, you can use the `BroadcastChannel` API or `storage` events and call `mutate` in the other tab when a change arrives. SWR does not do this sync by default.

## 118: How do you implement a custom cache backed by IndexedDB?

Use a provider that returns an object with `get`, `set` and `delete` methods. The `set` and `delete` methods can write to IndexedDB, but `get` must return a value synchronously, so preload the data into memory when the provider starts.

## 119: Why does SWR not use a built-in request cancellation?

SWR focuses on caching and revalidation, and the fetcher is a plain promise. Cancellation depends on the fetch layer, so SWR leaves it to the app. This keeps the library small and the fetcher flexible.

## 120: What are the trade-offs of SWR's default cache lifetime?

The cache lasts while the page is open, so repeated navigation stays fast, but it grows with use and can hold old data. Set a cache policy, such as clearing keys on logout, to avoid showing data from a previous user.

## 121: How do you clear all SWR data on logout?

Call `mutate` with a filter that matches all keys and the value `undefined` with `revalidate: false`, or create a new `SWRConfig` provider with a new cache. Re-mounting the provider is the most reliable way to reset everything.

## 122: How does SWR's deep-equal check affect performance?

The stable hash and deep compare add cost for large responses. For big data, use a custom `compare` function that checks only the fields the UI reads, or return smaller objects from the fetcher.

## 123: How would you design a schema-aware cache with SWR?

Store normalized entities under their own keys, such as `['user', id]`, and have list keys store only ids. When an entity changes, call `mutate` for its key, and the lists read the updated entity from the cache. This avoids duplicate data across screens.

## 124: How do you handle optimistic updates that depend on many keys?

Compute the new state for every affected key first, then call `mutate` for each one with `optimisticData` and `rollbackOnError`. Write these in one function so a failure restores every key, not just one.

## 125: What is the risk of a stale optimistic update?

If the server response differs from the optimistic value, the UI can flicker or show the wrong result until revalidation finishes. Use `revalidate: true` so the server value replaces the optimistic one after the request.

## 126: How do you handle a partial failure in a batch mutation?

Decide the rule in advance. You can roll back the whole batch, or keep successful items and revalidate the rest. Use `Promise.allSettled` inside the mutation function so one failure does not hide the others, then return the values you want in the cache.

## 127: How would you build a retry queue for offline mutations with SWR?

Store pending mutations in localStorage or IndexedDB, show them with optimistic data, and send them when `navigator.onLine` is true or on the reconnect event. After each success, call `mutate` to revalidate the key. SWR does not persist or replay mutations by itself.

## 128: How do you test SWR retry behavior?

Use fake timers and a fetcher that fails a set number of times. Advance the timers and check the number of calls. Pass a short `errorRetryInterval` in the test config so the test does not wait for real delays.

## 129: What is the role of the use option in middleware order?

Middleware runs in the array order, and each one wraps the next. The first middleware in the array is the outermost wrapper. This matters when one middleware changes the key or fetcher that the next one reads.

## 130: How do you write a middleware that caches to localStorage?

Wrap the fetcher. On a successful response, store the data under the key. When the fetcher fails, return the stored value as `fallbackData` for the hook. Keep the stored values limited, and version the cache key so old shapes are ignored.

## 131: How does SWR compare with a hand-written useEffect fetch?

A hand-written effect must handle cache, deduplication, race conditions, retries and focus refetch by hand. SWR provides those with a small API, so the code stays focused on the data and the UI.

## 132: How can you use SWR with a Redux store?

Use Redux for client state and SWR for server data. Keep the two separate, and avoid copying server responses into Redux unless the app needs them for offline logic or cross-feature state. Mutations can update SWR keys with `mutate`.

## 133: How do you make SWR work with Zustand?

Keep server data in SWR and UI state in Zustand. A Zustand action can call the global `mutate` after changing client state, so both stores stay consistent without duplicating the server data.

## 134: What is the hidden cost of many polling keys?

Each polling key sends its own request on the interval, so many keys can overload the API and the device battery. Batch keys into one endpoint, use longer intervals, or use subscriptions instead of polling.

## 135: How do you scale a large app that uses SWR across many teams?

Put a shared `SWRConfig` in the root, define one fetcher with auth and error handling, and document the key naming rules. Give each feature a key prefix so filters and cache clearing are easy to write.

## 136: What key naming rules make cache management easier?

Use a consistent shape, such as `['entity', id, 'detail']` or a string path. Keep keys stable across the app so the same resource always uses the same key, and avoid putting unused values in the key, which would split the cache.

## 137: Why can a key with an unused value cause bugs?

Each different value creates a separate cache entry. A key that includes a timestamp or a random id never hits the cache, and updates made with `mutate` to the shared key will not reach it.

## 138: How do you debug an SWR request that never runs?

Check that the key is not `null`, `undefined` or `false`, that `isPaused` is not returning `true`, that the browser is online if `refreshWhenOffline` is off, and that a fetcher exists in the config or the hook.

## 139: How do you debug stale data that does not update?

Check that the mutation uses the same key as the hook. A key with a different order or extra value creates a separate entry. Log the keys from the cache or use the SWR devtools to compare them.

## 140: What does the SWR devtools package help with?

The SWR DevTools show the cache keys, their data, the errors and the revalidation state. Use them to confirm which keys exist and whether a mutation changed the expected entry.

## 141: How does SWR handle a response with an unexpected shape?

SWR stores whatever the fetcher returns, so the component must check the shape. Validate responses in the fetcher with a schema library such as Zod, and throw an error when the data does not match, so the UI does not crash.

## 142: How do you handle paginated APIs that use offsets instead of cursors?

Use `useSWRInfinite` with a key that includes the offset computed from the page index and the page size. Stop when a page returns fewer items than the page size.

## 143: How do you cache data for a long time and still show fresh values?

Use the default stale-while-revalidate pattern, and set `dedupingInterval` and `focusThrottleInterval` to match your needs. Use `refreshInterval` or subscriptions for values that change often. The cache shows old data instantly, then updates.

## 144: How do you handle a large list with SWR and virtualization?

Keep the list data in one key, and render only the visible rows with a virtualization library. Use `keepPreviousData` to avoid flashes when the page changes, and avoid mutating the list for every row change.

## 145: What is the impact of frequent revalidation on server load?

Each revalidation is a real request. Focus and reconnect revalidation can add many requests across users. Set `revalidateOnFocus` to `false` for expensive endpoints, use caching headers on the server, and set a longer `dedupingInterval`.

## 146: How do you make SWR respect HTTP cache headers?

The fetch layer decides HTTP caching. SWR stores the parsed result in memory, and the browser cache still applies to the `fetch` call when the response headers allow it. Use `cache` options in `fetch` if you need a different browser policy.

## 147: How do you handle authentication refresh in SWR?

Put token refresh logic in the fetcher. When the server returns 401, refresh the token once and retry the request. If the refresh fails, throw an error or redirect to login. Avoid many parallel refreshes by sharing one refresh promise.

## 148: How do you prevent a flood of retries from many tabs?

Each tab retries on its own, so the server can see many requests. Use a shared backoff stored in localStorage, or limit `errorRetryCount`, and stop retrying when the server returns a client error such as 400 or 404.

## 149: How do you design the error UI around SWR error states?

Separate the states: no data and an error shows an error view, data and an error shows the data with a small warning, and a loading state with no data shows a skeleton. Use `error` and `data` together instead of one state flag.

## 150: When would you choose a different library over SWR?

Choose TanStack Query when you need features such as query cancellation, rich devtools, a full mutation API with many built-in options, or a large ecosystem for complex server state. Choose SWR when you want a small library with a simple API and built-in stale-while-revalidate behavior.
