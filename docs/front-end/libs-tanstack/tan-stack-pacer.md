# TanStack Pacer Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 questions and answers about TanStack Pacer: 40 easy, 40 moderate and 40 advanced. The answers target the current npm releases: @tanstack/pacer 0.23.x, @tanstack/react-pacer 0.24.x and @tanstack/pacer-lite 0.3.x. The project describes itself as beta, so check the official docs before you rely on an exact option name.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack Pacer?](#1-what-is-tanstack-pacer)
- [2: What problems does TanStack Pacer solve?](#2-what-problems-does-tanstack-pacer-solve)
- [3: Which packages make up TanStack Pacer?](#3-which-packages-make-up-tanstack-pacer)
- [4: What is the difference between @tanstack/pacer and @tanstack/react-pacer?](#4-what-is-the-difference-between-tanstackpacer-and-tanstackreact-pacer)
- [5: What is @tanstack/pacer-lite and when would you use it?](#5-what-is-tanstackpacer-lite-and-when-would-you-use-it)
- [6: How do you install the React adapter?](#6-how-do-you-install-the-react-adapter)
- [7: What is debouncing?](#7-what-is-debouncing)
- [8: What is throttling?](#8-what-is-throttling)
- [9: What is rate limiting?](#9-what-is-rate-limiting)
- [10: What is a queue in Pacer?](#10-what-is-a-queue-in-pacer)
- [11: What is batching?](#11-what-is-batching)
- [12: What does "sync and async variants" mean in Pacer?](#12-what-does-sync-and-async-variants-mean-in-pacer)
- [13: What is the difference between debouncing and throttling?](#13-what-is-the-difference-between-debouncing-and-throttling)
- [14: How do you create a debouncer with the class API?](#14-how-do-you-create-a-debouncer-with-the-class-api)
- [15: What does maybeExecute do?](#15-what-does-maybeexecute-do)
- [16: What does the wait option do?](#16-what-does-the-wait-option-do)
- [17: What do the leading and trailing options control?](#17-what-do-the-leading-and-trailing-options-control)
- [18: What does flush do?](#18-what-does-flush-do)
- [19: What does cancel do?](#19-what-does-cancel-do)
- [20: What is the debounce convenience function?](#20-what-is-the-debounce-convenience-function)
- [21: How do you read the pending state of a debouncer?](#21-how-do-you-read-the-pending-state-of-a-debouncer)
- [22: What is the throttle convenience function?](#22-what-is-the-throttle-convenience-function)
- [23: What does the enabled option do?](#23-what-does-the-enabled-option-do)
- [24: What is the useDebouncer hook?](#24-what-is-the-usedebouncer-hook)
- [25: What is useDebouncedValue and what does it return?](#25-what-is-usedebouncedvalue-and-what-does-it-return)
- [26: What does useDebouncedState return?](#26-what-does-usedebouncedstate-return)
- [27: What do the limit and window options mean for a rate limiter?](#27-what-do-the-limit-and-window-options-mean-for-a-rate-limiter)
- [28: What does RateLimiter.maybeExecute return?](#28-what-does-ratelimitermaybeexecute-return)
- [29: What does the windowType option do?](#29-what-does-the-windowtype-option-do)
- [30: What is the Queuer class?](#30-what-is-the-queuer-class)
- [31: What does addItem return on a Queuer?](#31-what-does-additem-return-on-a-queuer)
- [32: What does the started option do?](#32-what-does-the-started-option-do)
- [33: What does maxSize do on a batcher?](#33-what-does-maxsize-do-on-a-batcher)
- [34: What is the batch convenience function?](#34-what-is-the-batch-convenience-function)
- [35: How do you add an item to a batcher?](#35-how-do-you-add-an-item-to-a-batcher)
- [36: What do the default values of wait and maxSize mean for a batcher?](#36-what-do-the-default-values-of-wait-and-maxsize-mean-for-a-batcher)
- [37: What is the onExecute callback?](#37-what-is-the-onexecute-callback)
- [38: What does reset do?](#38-what-does-reset-do)
- [39: What does setOptions do?](#39-what-does-setoptions-do)
- [40: What is the store property on a Pacer instance?](#40-what-is-the-store-property-on-a-pacer-instance)

### Moderate Questions (41-80)

- [41: How do you share options across several debouncers?](#41-how-do-you-share-options-across-several-debouncers)
- [42: What is PacerProvider and how does defaultOptions work?](#42-what-is-pacerprovider-and-how-does-defaultoptions-work)
- [43: How do you use a selector with useDebouncer?](#43-how-do-you-use-a-selector-with-usedebouncer)
- [44: How does the Subscribe component help with re-renders?](#44-how-does-the-subscribe-component-help-with-re-renders)
- [45: What does the key option do in the React hooks?](#45-what-does-the-key-option-do-in-the-react-hooks)
- [46: What does onUnmount do in the React hook options?](#46-what-does-onunmount-do-in-the-react-hook-options)
- [47: How do you debounce a search input in React?](#47-how-do-you-debounce-a-search-input-in-react)
- [48: How do you throttle a scroll handler in React?](#48-how-do-you-throttle-a-scroll-handler-in-react)
- [49: How do you rate limit clicks in React?](#49-how-do-you-rate-limit-clicks-in-react)
- [50: How do you process uploads in order with useQueuer?](#50-how-do-you-process-uploads-in-order-with-usequeuer)
- [51: What is the difference between start and stop on a Queuer?](#51-what-is-the-difference-between-start-and-stop-on-a-queuer)
- [52: How does getPriority change the order of a queue?](#52-how-does-getpriority-change-the-order-of-a-queue)
- [53: How do addItemsTo and getItemsFrom control ordering?](#53-how-do-additemsto-and-getitemsfrom-control-ordering)
- [54: What does maxSize do on a Queuer?](#54-what-does-maxsize-do-on-a-queuer)
- [55: What does expirationDuration do on a Queuer?](#55-what-does-expirationduration-do-on-a-queuer)
- [56: What does flushAsBatch do on a Queuer?](#56-what-does-flushasbatch-do-on-a-queuer)
- [57: How do onReject callbacks differ between rate limiters and queuers?](#57-how-do-onreject-callbacks-differ-between-rate-limiters-and-queuers)
- [58: How do you show a retry time with getMsUntilNextWindow?](#58-how-do-you-show-a-retry-time-with-getmsuntilnextwindow)
- [59: How is a sliding window different from a fixed window?](#59-how-is-a-sliding-window-different-from-a-fixed-window)
- [60: What does getRemainingInWindow help with?](#60-what-does-getremaininginwindow-help-with)
- [61: How do you use AsyncDebouncer for a fetch call?](#61-how-do-you-use-asyncdebouncer-for-a-fetch-call)
- [62: What does onSuccess do on an async utility?](#62-what-does-onsuccess-do-on-an-async-utility)
- [63: When does onError run?](#63-when-does-onerror-run)
- [64: What does throwOnError control?](#64-what-does-throwonerror-control)
- [65: How do you abort a fetch that is still running?](#65-how-do-you-abort-a-fetch-that-is-still-running)
- [66: What is asyncRetryerOptions?](#66-what-is-asyncretryeroptions)
- [67: What is the concurrency option on AsyncQueuer?](#67-what-is-the-concurrency-option-on-asyncqueuer)
- [68: How does addItem work on AsyncQueuer?](#68-how-does-additem-work-on-asyncqueuer)
- [69: What does asyncQueue return?](#69-what-does-asyncqueue-return)
- [70: How do you send analytics events with asyncBatch?](#70-how-do-you-send-analytics-events-with-asyncbatch)
- [71: What does flush return on an AsyncBatcher?](#71-what-does-flush-return-on-an-asyncbatcher)
- [72: What does onItemsChange do on a Batcher?](#72-what-does-onitemschange-do-on-a-batcher)
- [73: What is getShouldExecute on a Batcher?](#73-what-is-getshouldexecute-on-a-batcher)
- [74: How do you restore state with initialState?](#74-how-do-you-restore-state-with-initialstate)
- [75: What is the difference between initialState and initialItems on a Queuer?](#75-what-is-the-difference-between-initialstate-and-initialitems-on-a-queuer)
- [76: How do you test a debounced function with fake timers?](#76-how-do-you-test-a-debounced-function-with-fake-timers)
- [77: Why does Pacer keep state in a store, and how do you read it?](#77-why-does-pacer-keep-state-in-a-store-and-how-do-you-read-it)
- [78: When should you pick Pacer over a plain setTimeout or lodash?](#78-when-should-you-pick-pacer-over-a-plain-settimeout-or-lodash)
- [79: How does Pacer fit with the other TanStack libraries?](#79-how-does-pacer-fit-with-the-other-tanstack-libraries)
- [80: What does enabled accept as a function?](#80-what-does-enabled-accept-as-a-function)

### Advanced Questions (81-120)

- [81: Why can a replaced call on an AsyncDebouncer resolve with an old value?](#81-why-can-a-replaced-call-on-an-asyncdebouncer-resolve-with-an-old-value)
- [82: How would you prevent stale results from overwriting fresh ones in async search?](#82-how-would-you-prevent-stale-results-from-overwriting-fresh-ones-in-async-search)
- [83: How do you design retries with asyncRetryerOptions?](#83-how-do-you-design-retries-with-asyncretryeroptions)
- [84: Why does reset not clear a pending timer?](#84-why-does-reset-not-clear-a-pending-timer)
- [85: How do you avoid losing queued work when a component unmounts?](#85-how-do-you-avoid-losing-queued-work-when-a-component-unmounts)
- [86: How do you choose between AsyncQueuer and AsyncBatcher?](#86-how-do-you-choose-between-asyncqueuer-and-asyncbatcher)
- [87: How does concurrency interact with flush on AsyncQueuer?](#87-how-does-concurrency-interact-with-flush-on-asyncqueuer)
- [88: How do you abort active work when the user leaves a screen?](#88-how-do-you-abort-active-work-when-the-user-leaves-a-screen)
- [89: What does initialState restore and what does it leave out?](#89-what-does-initialstate-restore-and-what-does-it-leave-out)
- [90: How do you handle undefined results from AsyncRateLimiter?](#90-how-do-you-handle-undefined-results-from-asyncratelimiter)
- [91: Is Pacer a server side rate limiter?](#91-is-pacer-a-server-side-rate-limiter)
- [92: What are the trade-offs of leading and trailing both set to true?](#92-what-are-the-trade-offs-of-leading-and-trailing-both-set-to-true)
- [93: How do throttling and debouncing differ under a steady stream of events?](#93-how-do-throttling-and-debouncing-differ-under-a-steady-stream-of-events)
- [94: How would you batch analytics and send them before a page closes?](#94-how-would-you-batch-analytics-and-send-them-before-a-page-closes)
- [95: How do getPriority and getItemsFrom work together?](#95-how-do-getpriority-and-getitemsfrom-work-together)
- [96: How do you keep an unbounded queue from growing forever?](#96-how-do-you-keep-an-unbounded-queue-from-growing-forever)
- [97: Which state fields help you monitor a queue in production?](#97-which-state-fields-help-you-monitor-a-queue-in-production)
- [98: What is the cost of subscribing to all state in React?](#98-what-is-the-cost-of-subscribing-to-all-state-in-react)
- [99: How do you unit test code that uses AsyncDebouncer?](#99-how-do-you-unit-test-code-that-uses-asyncdebouncer)
- [100: How do you batch by total size instead of item count?](#100-how-do-you-batch-by-total-size-instead-of-item-count)
- [101: What is the difference between expirationDuration and getIsExpired?](#101-what-is-the-difference-between-expirationduration-and-getisexpired)
- [102: How do you keep a queue running when one item throws an error?](#102-how-do-you-keep-a-queue-running-when-one-item-throws-an-error)
- [103: What are the risks of depending on a beta library?](#103-what-are-the-risks-of-depending-on-a-beta-library)
- [104: How do you choose between pacer-lite and the full packages for an npm library?](#104-how-do-you-choose-between-pacer-lite-and-the-full-packages-for-an-npm-library)
- [105: How does the store-based state help with debugging?](#105-how-does-the-store-based-state-help-with-debugging)
- [106: How would you move a lodash debounce to Pacer?](#106-how-would-you-move-a-lodash-debounce-to-pacer)
- [107: How would you design a debounced autosave for a form?](#107-how-would-you-design-a-debounced-autosave-for-a-form)
- [108: How would you throttle API calls per resource?](#108-how-would-you-throttle-api-calls-per-resource)
- [109: How do you change the wait time at runtime?](#109-how-do-you-change-the-wait-time-at-runtime)
- [110: How do enabled and setOptions interact for feature flags?](#110-how-do-enabled-and-setoptions-interact-for-feature-flags)
- [111: How would you combine rate limiting and queuing for an API with a per-minute quota?](#111-how-would-you-combine-rate-limiting-and-queuing-for-an-api-with-a-per-minute-quota)
- [112: Why would you pass a function to limit or window?](#112-why-would-you-pass-a-function-to-limit-or-window)
- [113: How do you log every execution without changing the function?](#113-how-do-you-log-every-execution-without-changing-the-function)
- [114: How do the sync and async APIs differ in what they return?](#114-how-do-the-sync-and-async-apis-differ-in-what-they-return)
- [115: How would you validate a form field with a debounced async check?](#115-how-would-you-validate-a-form-field-with-a-debounced-async-check)
- [116: What are the trade-offs between fixed and sliding windows for quotas?](#116-what-are-the-trade-offs-between-fixed-and-sliding-windows-for-quotas)
- [117: How do you test that flush and cancel behave correctly?](#117-how-do-you-test-that-flush-and-cancel-behave-correctly)
- [118: How do you move from setTimeout in React to useDebouncedValue?](#118-how-do-you-move-from-settimeout-in-react-to-usedebouncedvalue)
- [119: Where should you create Pacer instances in a large React app?](#119-where-should-you-create-pacer-instances-in-a-large-react-app)
- [120: How would you build an upload queue with concurrency, retries and cancel?](#120-how-would-you-build-an-upload-queue-with-concurrency-retries-and-cancel)

---

# Easy Questions (1-40)

## 1: What is TanStack Pacer?

TanStack Pacer is a set of utilities that control when a function runs. It covers debouncing, throttling, rate limiting, queuing and batching. Each of these has a sync version and an async version. It is part of the TanStack family of libraries, and it is built on TanStack Store for its internal state.

## 2: What problems does TanStack Pacer solve?

Many front end bugs come from running a function too often. A search box can send a request on every key press. A scroll handler can run hundreds of times a second. An API can reject you after too many calls. Pacer gives you named tools for each of these cases, so you do not have to write timer code by hand.

## 3: Which packages make up TanStack Pacer?

There are three main packages:

- `@tanstack/pacer` is the framework agnostic core. It has the classes and convenience functions.
- `@tanstack/react-pacer` is the React adapter. It re-exports the core package, so you do not need to install `@tanstack/pacer` as well.
- `@tanstack/pacer-lite` is a smaller build with less overhead. It is meant for published npm libraries that need little runtime code.

## 4: What is the difference between @tanstack/pacer and @tanstack/react-pacer?

`@tanstack/pacer` has the plain classes such as `Debouncer` and `Throttler`, and the functions such as `debounce` and `throttle`. You can use it in any JavaScript project. `@tanstack/react-pacer` adds hooks such as `useDebouncer` and `useThrottler`, so React components can keep Pacer instances across renders.

## 5: What is @tanstack/pacer-lite and when would you use it?

`@tanstack/pacer-lite` is a stripped down version of Pacer. According to the project docs, it drops reactivity, framework adapters, devtools support and some advanced options. Use it when you write a library for other people and want to keep the bundle small. For an app with React state and many timers, use the full packages.

## 6: How do you install the React adapter?

Install it from npm:

```bash
npm install @tanstack/react-pacer
```

The React package brings in the core package as a dependency. It also needs `react` and `react-dom` as peer dependencies.

## 7: What is debouncing?

Debouncing waits until calls stop for a set time, then runs the function once. If the user types "hello" quickly, a search debounced by 300 ms runs once after the last key press. Each new call resets the timer.

## 8: What is throttling?

Throttling limits how often a function can run. It runs at most once per interval, for example once every 100 ms. This suits events that fire many times, such as scroll or resize. Throttling runs the function at a steady pace. Debouncing waits for quiet.

## 9: What is rate limiting?

Rate limiting caps how many calls can run in a time window. For example, you may allow 5 calls per minute. Calls over the limit are rejected, not delayed. Use it when an API has a quota, or when you want to stop a user from spamming an action.

## 10: What is a queue in Pacer?

A queue keeps every call and runs them in order. Nothing gets dropped unless the queue is full or an item expires. Pacer's queuer can also process items with a wait between them, a concurrency limit for async work, and a priority function.

## 11: What is batching?

Batching collects items and processes them together. For example, you can collect 20 analytics events and send them in one request. A batch can run when it reaches a size limit, after a quiet period, or when you call `flush`.

## 12: What does "sync and async variants" mean in Pacer?

The sync variant runs a plain function. The async variant runs a function that returns a Promise, such as a `fetch` call. The async variants add callbacks such as `onSuccess` and `onError`, retry settings, and abort support. Each utility has both, for example `Debouncer` and `AsyncDebouncer`.

## 13: What is the difference between debouncing and throttling?

Debouncing runs the function after activity stops. Throttling runs it at a regular rate while activity continues. With a steady stream of events, a debouncer may not run at all until the stream pauses, while a throttler runs every interval. Pick debouncing for search inputs and throttling for scroll or drag handlers.

## 14: How do you create a debouncer with the class API?

Create a `Debouncer` with the function to run and an options object:

```ts
import { Debouncer } from "@tanstack/pacer";

const searchDebouncer = new Debouncer(
  (query: string) => {
    updateSearchResults(query);
  },
  { wait: 500 },
);

searchDebouncer.maybeExecute("tanstack");
```

## 15: What does maybeExecute do?

`maybeExecute` is the method you call each time an event happens. On a debouncer it schedules a run. On a throttler it runs now or marks the call as the next trailing one. On a rate limiter it runs the function if the window has room. The arguments you pass are sent to the wrapped function.

## 16: What does the wait option do?

`wait` sets the delay in milliseconds. For a debouncer, it is the quiet time before the function runs. For a throttler, it is the minimum gap between runs. The value can also be a function that receives the instance, which lets you compute the wait at call time.

## 17: What do the leading and trailing options control?

`leading` runs the first call right away. `trailing` runs the latest call after the wait ends. For a debounced search, a common setup is `leading: false` and `trailing: true`, so only the final value runs. Setting both to true gives you an immediate first run and a final run after the quiet period.

## 18: What does flush do?

`flush` runs the pending call now instead of waiting for the timer. It is useful when the user leaves a page and you want to save a draft before the timer fires. On an async debouncer, `flush` also returns the result of the run.

## 19: What does cancel do?

`cancel` clears the pending timer and discards the waiting call, so it never runs. It does not stop work that is already running. Call it when the input is no longer relevant, such as when a component unmounts.

## 20: What is the debounce convenience function?

`debounce` is a shortcut that wraps your function and gives you back a debounced version. You call it like a normal function:

```ts
import { debounce } from "@tanstack/pacer";

const logResize = debounce(
  () => {
    console.log("Window resized");
  },
  { wait: 200 },
);

window.addEventListener("resize", () => logResize());
```

Use the class when you need methods such as `flush`, `cancel` or state.

## 21: How do you read the pending state of a debouncer?

Read the state from the instance's `store.state` property. For example, `searchDebouncer.store.state.isPending` is `true` while a call is waiting for the timer. This makes it easy to show a loading hint in the UI.

## 22: What is the throttle convenience function?

`throttle` works like `debounce`, but it limits the rate of calls. You wrap a function and call the result:

```ts
import { throttle } from "@tanstack/pacer";

const onScroll = throttle(
  () => {
    updateScrollPosition();
  },
  { wait: 100 },
);

window.addEventListener("scroll", () => onScroll());
```

## 23: What does the enabled option do?

`enabled` turns a utility on or off. When it is `false`, calls do not run the function. The option also accepts a function that receives the instance. This is useful for turning off a debounced save when the user is offline.

## 24: What is the useDebouncer hook?

`useDebouncer` is the React hook that creates a debouncer and keeps it across renders. It takes the function, an options object, and an optional selector:

```tsx
import { useDebouncer } from "@tanstack/react-pacer";

function SearchBox() {
  const debouncer = useDebouncer(
    (query: string) => console.log("Search for", query),
    { wait: 300 },
  );

  return <input onChange={(e) => debouncer.maybeExecute(e.target.value)} />;
}
```

## 25: What is useDebouncedValue and what does it return?

`useDebouncedValue` is a hook that gives you a value that follows another value with a delay. It returns a tuple: the debounced value first, then the debouncer instance. It is handy for a search query that drives a fetch:

```tsx
import { useDebouncedValue } from "@tanstack/react-pacer";

const [debouncedQuery] = useDebouncedValue(query, { wait: 500 });
```

## 26: What does useDebouncedState return?

`useDebouncedState` works like `useState`, but the setter is debounced. It returns three items: the current value, a setter function, and the debouncer. Use it when the UI should show the typed value right away, but the expensive work should wait.

## 27: What do the limit and window options mean for a rate limiter?

`limit` is the number of calls allowed in one window. `window` is the length of the window in milliseconds. For example, `limit: 5` with `window: 60_000` allows five calls per minute. Both can also be functions that receive the limiter instance.

## 28: What does RateLimiter.maybeExecute return?

On the sync `RateLimiter`, `maybeExecute` returns a boolean. It returns `true` when the call ran and `false` when the window was full. You can check the result and show a message to the user:

```ts
import { RateLimiter } from "@tanstack/pacer";

const limiter = new RateLimiter(sendEvent, { limit: 5, window: 60_000 });

if (!limiter.maybeExecute("event")) {
  showRateLimitMessage();
}
```

## 29: What does the windowType option do?

`windowType` sets how the window is counted. The value `'fixed'` counts calls in fixed blocks of time. The value `'sliding'` counts calls over the last window of time. Sliding is smoother for bursts at the edge of a window, but it needs more bookkeeping.

## 30: What is the Queuer class?

`Queuer` is the class that holds a queue of items and runs a function on each one in order. You create it with the function and options, then call `addItem` to add work. It has methods to start and stop processing, peek at items, and clear the queue.

## 31: What does addItem return on a Queuer?

`addItem` returns `true` when the item was accepted and `false` when it was rejected. A rejection happens when the queue is full, for example when `maxSize` is set and reached. Check the return value if you need to tell the user that the work was dropped.

## 32: What does the started option do?

`started` decides if the queue starts processing right away. Set it to `false` to collect items first, then call `start()` when you are ready. This is useful when you need to load items from storage before the queue runs.

## 33: What does maxSize do on a batcher?

`maxSize` is the number of items that triggers a batch run. The default is `Infinity`. For example, `maxSize: 20` runs the batch function as soon as 20 items are collected, even if the wait time has not ended.

## 34: What is the batch convenience function?

`batch` wraps a function that takes an array of items. You call the returned function once per item, and Pacer groups the items into batches:

```ts
import { batch } from "@tanstack/pacer";

const sendEvent = batch(
  (events: Array<string>) => {
    analytics.send(events);
  },
  { maxSize: 5, wait: 2000 },
);

sendEvent("opened-page");
```

## 35: How do you add an item to a batcher?

Use the `addItem` method on a `Batcher` instance. Each call adds one item. The batch function gets the collected items as an array when the batch runs.

## 36: What do the default values of wait and maxSize mean for a batcher?

Both `wait` and `maxSize` default to `Infinity`. This means a batcher with no options does not run on its own. You need to set one of them, or call `flush` yourself. Always set `wait` or `maxSize` so the batch runs in the way you expect.

## 37: What is the onExecute callback?

`onExecute` runs after the wrapped function runs. It is a good place for logging or metrics, because you do not need to change the function itself. Its arguments include the arguments of the call and the instance.

## 38: What does reset do?

`reset` sets the state counters and flags back to their defaults. It does not cancel a pending timer. If you need to discard pending work, call `cancel` first, then `reset`.

## 39: What does setOptions do?

`setOptions` changes the options of an existing instance. The change applies to future behavior. It is useful when the wait time depends on a setting the user can change at runtime.

## 40: What is the store property on a Pacer instance?

Each instance has a `store` property that holds its state. Read it with `instance.store.state`. The state has fields that depend on the utility, such as `isPending` for a debouncer or `executionCount` for most utilities. The store is built on TanStack Store, so you can also subscribe to changes.

# Moderate Questions (41-80)

## 41: How do you share options across several debouncers?

Use `debouncerOptions`. It returns an options object with the right types, so you can define it once and pass it to many instances:

```ts
import { Debouncer, debouncerOptions } from "@tanstack/pacer";

const sharedOptions = debouncerOptions({ wait: 300 });

const nameDebouncer = new Debouncer(saveName, sharedOptions);
const emailDebouncer = new Debouncer(saveEmail, sharedOptions);
```

The same pattern exists for throttlers, rate limiters, queuers and async variants, with names such as `throttlerOptions` and `rateLimiterOptions`.

## 42: What is PacerProvider and how does defaultOptions work?

`PacerProvider` is a React context provider. You wrap your app in it and pass `defaultOptions`, keyed by utility name such as `debouncer`, `asyncQueuer` or `rateLimiter`. Hooks below the provider use those defaults unless they set their own options. This keeps timing rules in one place.

## 43: How do you use a selector with useDebouncer?

The third argument of `useDebouncer` is a selector. It picks the part of the state you want the component to watch. Without a selector, the hook does not subscribe to state changes, so the component does not re-render when the state changes:

```tsx
const saver = useDebouncer(
  (text: string) => saveDraft(text),
  { wait: 1000 },
  (state) => ({ isPending: state.isPending }),
);

// saver.state.isPending updates the component
```

## 44: How does the Subscribe component help with re-renders?

The instance returned by a hook has a `Subscribe` component. You pass it a `selector` prop, and a render function as its child. Only that child re-renders when the selected state changes. This lets a parent component keep the debouncer, while a small child shows a loading icon:

```tsx
<saver.Subscribe selector={(state) => state.isPending}>
  {(isPending) => (isPending ? <Spinner /> : null)}
</saver.Subscribe>
```

## 45: What does the key option do in the React hooks?

The `key` option gives a name to the instance. It is useful when several components should share one Pacer instance, or when you want the instance to be recreated for a new key. Check the current React docs for the exact rules, because they may change in the beta.

## 46: What does onUnmount do in the React hook options?

`onUnmount` runs when the component that created the hook unmounts. A typical use is to flush a pending save, so the last edit is not lost:

```tsx
const saver = useDebouncer(saveDraft, {
  wait: 1000,
  onUnmount: (debouncer) => {
    debouncer.flush();
  },
});
```

## 47: How do you debounce a search input in React?

Store the raw input in `useState` so the field stays responsive. Then debounce the query that drives the fetch:

```tsx
import { useState } from "react";
import { useDebouncedValue } from "@tanstack/react-pacer";

function Search() {
  const [query, setQuery] = useState("");
  const [debouncedQuery] = useDebouncedValue(query, { wait: 400 });

  // Use debouncedQuery in a data fetching hook.
  return <input value={query} onChange={(e) => setQuery(e.target.value)} />;
}
```

## 48: How do you throttle a scroll handler in React?

Create the throttler outside the render path, or with `useThrottler` so it survives re-renders. Call `maybeExecute` inside the scroll listener. The function runs at most once per interval:

```tsx
import { useEffect } from "react";
import { useThrottler } from "@tanstack/react-pacer";

const throttler = useThrottler((y: number) => setScrollY(y), { wait: 100 });

useEffect(() => {
  const onScroll = () => throttler.maybeExecute(window.scrollY);
  window.addEventListener("scroll", onScroll);
  return () => window.removeEventListener("scroll", onScroll);
}, [throttler]);
```

## 49: How do you rate limit clicks in React?

Use `useRateLimiter` with a `limit` and a `window`. Call `maybeExecute` in the click handler. When it returns `false`, show a hint to the user:

```tsx
const limiter = useRateLimiter(sendReport, { limit: 3, window: 60_000 });

function onClick() {
  if (!limiter.maybeExecute()) {
    alert("Please wait before sending another report.");
  }
}
```

## 50: How do you process uploads in order with useQueuer?

Create the queuer with the function that handles one file. Then add each file as it arrives. The queue runs them one at a time, in the order they were added:

```tsx
const queuer = useQueuer((file: File) => uploadFile(file), { wait: 0 });

function onFiles(files: FileList) {
  for (const file of Array.from(files)) {
    queuer.addItem(file);
  }
}
```

The `useAsyncQueuer` hook is the version for Promise based work, with a `concurrency` option.

## 51: What is the difference between start and stop on a Queuer?

`start` resumes automatic processing of queued items. `stop` pauses it. Items stay in the queue when you stop, so you can add more and start again later. To remove items, use `clear`.

## 52: How does getPriority change the order of a queue?

`getPriority` is a function that gives each item a number. Items with higher numbers are processed first. When `getPriority` is set, it takes precedence over the front and back retrieval options. Use it for work such as "urgent saves first, background syncs later".

## 53: How do addItemsTo and getItemsFrom control ordering?

These two options decide where new items go and where they come from. A FIFO queue adds to the back and takes from the front, which is the usual first in, first out order. A LIFO queue adds and takes from the same end, so the newest item runs first. Pick the pair that matches the work you need.

## 54: What does maxSize do on a Queuer?

`maxSize` limits how many items can wait in the queue. When the queue is full, `addItem` returns `false` and the item is rejected. This protects memory when producers are faster than the consumer. Pair it with an `onReject` callback so you can log the drop.

## 55: What does expirationDuration do on a Queuer?

`expirationDuration` sets how long an item may wait before it is considered stale. Expired items are removed from the queue. You can also pass `getIsExpired` for a custom check. Use expiration for work that is useless after a time, such as a live location update.

## 56: What does flushAsBatch do on a Queuer?

`flushAsBatch` takes all waiting items and passes them to a separate function as one batch. The queue is emptied. Use it when the queue collects small items, and the final step should send them together, such as a bulk save.

## 57: How do onReject callbacks differ between rate limiters and queuers?

On a rate limiter, `onReject` runs when a call is blocked because the window is full. On a queuer, `onReject` runs when an item is refused, for example because the queue is full. In both cases the wrapped function does not run for that call. Use the callback to tell the user or to log the event.

## 58: How do you show a retry time with getMsUntilNextWindow?

Call `getMsUntilNextWindow` on the rate limiter instance. It returns the number of milliseconds until the window allows another call. Use it in the `onReject` callback or after a failed `maybeExecute`:

```ts
const limiter = new RateLimiter(sendEvent, {
  limit: 5,
  window: 60_000,
  onReject: (limiter) => {
    console.log("Try again in", limiter.getMsUntilNextWindow(), "ms");
  },
});
```

## 59: How is a sliding window different from a fixed window?

A fixed window resets all at once at the end of each block of time. A user can send the full limit at the end of one block and the full limit again at the start of the next. A sliding window looks back over the last window of time, so bursts across a boundary are limited. The sliding style costs more to track.

## 60: What does getRemainingInWindow help with?

`getRemainingInWindow` tells you how many calls are still allowed in the current window. Use it to disable a button, to show a counter, or to decide whether to batch work before making a call.

## 61: How do you use AsyncDebouncer for a fetch call?

Create an `AsyncDebouncer` with the async function. Call `maybeExecute` with the input. It returns a Promise with the result of the run:

```ts
import { AsyncDebouncer } from "@tanstack/pacer";

const search = new AsyncDebouncer(
  async (term: string) => {
    const res = await fetch(`/api/search?q=${encodeURIComponent(term)}`);
    return res.json();
  },
  { wait: 300 },
);

const results = await search.maybeExecute("pacer");
```

## 62: What does onSuccess do on an async utility?

`onSuccess` runs after a run finishes without an error. It receives the result, the arguments, and the instance. Use it to update the UI or a cache. Callbacks run once per execution, not once per call, so a call that was replaced never reaches the wrapped function.

## 63: When does onError run?

`onError` runs when an execution fails, after any retries are used up. It receives the error, the arguments, and the instance. When you pass `onError`, Pacer does not throw by default. Log the error or show a message in this callback.

## 64: What does throwOnError control?

`throwOnError` decides whether a failed execution rejects the Promise returned by `maybeExecute`. By default it is `true` when you do not pass `onError`, and `false` when you do. Set it yourself when you want a different behavior from the default.

## 65: How do you abort a fetch that is still running?

Use `getAbortSignal` and pass it to `fetch`. Call `abort` on the instance to stop the active executions. `cancel` only clears the pending trailing call, so use `abort` for work that has already started:

```ts
const fetcher = new AsyncDebouncer(
  async (term: string) => {
    const res = await fetch(`/api/search?q=${term}`, {
      signal: fetcher.getAbortSignal(),
    });
    return res.json();
  },
  { wait: 300 },
);

fetcher.abort();
```

## 66: What is asyncRetryerOptions?

`asyncRetryerOptions` configures retries for each execution. The fields named in the docs are `maxAttempts`, `backoff`, `baseWait` and `jitter`. `maxAttempts` counts the first attempt too, so `maxAttempts: 3` means one try and two retries. Use it for flaky network calls.

## 67: What is the concurrency option on AsyncQueuer?

`concurrency` sets how many items can run at the same time. The default is `1`, so items run one at a time. It accepts a number or a function. Raise it for independent jobs, such as image resizing, and keep it at `1` for work that must run in order.

## 68: How does addItem work on AsyncQueuer?

`addItem` puts the item in the queue and returns `true` if the item was accepted, or `false` if it was rejected. The queue starts running items automatically, up to the concurrency limit. The result of each item goes to `onSuccess` or `onError`, not back to the caller of `addItem`.

## 69: What does asyncQueue return?

`asyncQueue` is a convenience function. It returns the bound `addItem` function, so you can enqueue work but not read the queue state. Use it when you only need to add jobs:

```ts
import { asyncQueue } from "@tanstack/pacer";

const enqueue = asyncQueue(
  async (job: Job) => {
    await processJob(job);
  },
  { concurrency: 2 },
);

enqueue(job);
```

## 70: How do you send analytics events with asyncBatch?

Wrap the send function with `asyncBatch`. Each event is added with the returned function. The batch runs when it reaches `maxSize` or after `wait` milliseconds:

```ts
import { asyncBatch } from "@tanstack/pacer";

const sendEvent = asyncBatch(
  async (events: Array<AnalyticsEvent>) => {
    const response = await fetch("/api/analytics/batch", {
      method: "POST",
      body: JSON.stringify(events),
    });
    if (!response.ok) throw new Error("Batch failed");
    return response.json();
  },
  { maxSize: 20, wait: 1000 },
);

sendEvent(event);
```

## 71: What does flush return on an AsyncBatcher?

`flush` returns the result of the batch function. If there are no items, the batch function is not called. You can await `flush` to know when the batch is sent, for example before a page unloads.

## 72: What does onItemsChange do on a Batcher?

`onItemsChange` runs when items are added to or removed from the collected batch. It receives the batcher instance. Use it to show a count of unsent items, such as "3 changes waiting to save".

## 73: What is getShouldExecute on a Batcher?

`getShouldExecute` is a custom check that runs after each added item. Return `true` to run the batch now. Use it for rules that a size or time limit cannot express, such as "run when the total byte size passes 50 KB".

## 74: How do you restore state with initialState?

`initialState` takes a partial object that is merged with the default state. It is used to restore saved counters or durable fields, such as `executionCount`, after a page reload. Timers and active executions are not restored, so the instance still starts idle.

## 75: What is the difference between initialState and initialItems on a Queuer?

`initialItems` seeds the queue with items when it is created. `initialState` restores the durable state fields. The queue docs say `initialState` restores only the durable fields. Use `initialItems` for work that must run after a reload, and `initialState` for counters.

## 76: How do you test a debounced function with fake timers?

Use your test framework's fake timers, such as `vi.useFakeTimers` in Vitest. Call `maybeExecute` several times, then advance the timers past the wait time. Check that the wrapped function ran once with the last arguments:

```ts
import { vi, it, expect } from "vitest";
import { Debouncer } from "@tanstack/pacer";

it("runs once with the last value", () => {
  vi.useFakeTimers();
  const spy = vi.fn();
  const d = new Debouncer(spy, { wait: 300 });

  d.maybeExecute("a");
  d.maybeExecute("ab");
  vi.advanceTimersByTime(300);

  expect(spy).toHaveBeenCalledTimes(1);
  expect(spy).toHaveBeenCalledWith("ab");
});
```

## 77: Why does Pacer keep state in a store, and how do you read it?

Each instance keeps its state in a TanStack Store. This makes the state observable, so a UI or a devtools panel can subscribe to changes. You read the current values with `instance.store.state`. You do not need to call a getter for each field.

## 78: When should you pick Pacer over a plain setTimeout or lodash?

A plain `setTimeout` works for one small case. Pacer is useful when you need several things in one place: sync and async versions, retries, abort support, queue ordering or batching, plus state you can read. Lodash has `debounce` and `throttle`, but not queues, rate limiters or batchers with the same API. Pick the tool that matches the amount of control you need.

## 79: How does Pacer fit with the other TanStack libraries?

Pacer is a separate library, but it follows the same style as other TanStack packages. It uses TanStack Store for state, and the React adapter follows the usual hook patterns. A common pairing is TanStack Query for data fetching with Pacer for debouncing the query key, or a rate limiter in front of a mutation.

## 80: What does enabled accept as a function?

`enabled` can be a function that receives the instance and returns a boolean. The function is checked when calls come in, so the answer can change over time. For example, you can return `false` when the user is offline, and calls will not run until the condition changes back.

# Advanced Questions (81-120)

## 81: Why can a replaced call on an AsyncDebouncer resolve with an old value?

When a pending call is replaced by a newer one before it runs, its Promise resolves right away with the current `lastResult`. That value can be `undefined` before the first success. The newer call owns the pending execution, so its Promise carries the real result. In UI code, only read the result from the call that matches the latest input.

## 82: How would you prevent stale results from overwriting fresh ones in async search?

Combine three things. Debounce the input so most calls never run. Use `abort` or `getAbortSignal` to cancel the previous request when a new one starts. Store the result with the query it came from, and ignore a result whose query no longer matches the input. The third step guards against slow responses that arrive late, even when the abort did not stop them.

## 83: How do you design retries with asyncRetryerOptions?

Set `maxAttempts` to the total number of tries, including the first one. Use exponential `backoff` with a `baseWait` so the gaps grow after each failure. Add `jitter` so many clients do not retry at the same moment. Retries are per execution, so one failing item does not affect the others in a queue.

## 84: Why does reset not clear a pending timer?

`reset` only restores counters, flags and timing values. A timer that was already scheduled still exists. To remove pending work for good, call `cancel` on a debouncer or `clear` on a queue first, then `reset`. Keeping this order avoids a call that fires after a reset and surprises the code that expected a clean state.

## 85: How do you avoid losing queued work when a component unmounts?

Decide per queue what should happen on unmount. For saves, call `flush` in the `onUnmount` option so pending work runs. For work that belongs to the screen, call `clear` or `stop`. Persist the items with `initialItems` or your own storage if the work must survive a full page reload.

## 86: How do you choose between AsyncQueuer and AsyncBatcher?

Use `AsyncQueuer` when each item is a separate job with its own result, and you may need concurrency, priority or expiration. Use `AsyncBatcher` when many small items should go in one request, such as analytics events. The batcher has no concurrency option, so run batches in order yourself, or send the finished batches through an async queue if overlap is unsafe.

## 87: How does concurrency interact with flush on AsyncQueuer?

The `flush(count?)` method starts pending items right away, without the usual spacing. The concurrency limit is described in the docs as applying to automatically scheduled items. Keep that in mind when you call `flush` in a loop, and test the overlap you expect. Many apps let the queue run on its own schedule and call `flush` only at a shutdown point.

## 88: How do you abort active work when the user leaves a screen?

Keep the instance in a ref or a module scope. On unmount, call `clear` on the queue to drop waiting items, then `abort` to stop the executions that are running. Pass `getAbortSignal()` into `fetch` so the network request is also stopped. Without the signal, the request runs to the end and its callback may still fire.

## 89: What does initialState restore and what does it leave out?

It restores a partial snapshot of the durable fields, such as counters. It does not restore pending timers or active executions. A reloaded page therefore starts with no timer and no running work. Any work that must continue has to be stored separately and added again on startup.

## 90: How do you handle undefined results from AsyncRateLimiter?

`maybeExecute` resolves with `undefined` when the call was rejected by the window or when the limiter is disabled. A function can also return `undefined` as a real result. To tell them apart, check the remaining capacity with `getRemainingInWindow` first, or use the `onReject` callback. Do not depend on the resolved value alone.

## 91: Is Pacer a server side rate limiter?

No. Pacer runs in the same JavaScript process as the code that calls it, in the browser or in your Node process. Its state lives in memory. It helps the client stay within a quota and avoid hammering your own API. A real quota must also be enforced on the server, because a client can always bypass its own limiter.

## 92: What are the trade-offs of leading and trailing both set to true?

The first call runs right away, which makes the UI feel fast. The last call still runs after the wait, so the final state is saved. The cost is two runs for a single burst of calls. Use it for actions like a "save" button where immediate feedback matters and the last value must also be stored.

## 93: How do throttling and debouncing differ under a steady stream of events?

Under a steady stream, a debouncer may not run at all until the stream stops. A throttler runs at a fixed rate for the whole time, for example every 100 ms. For a long drag, a throttler keeps the screen updated while a debouncer shows nothing until the drag ends. Choose by the user experience you need, not by the number of calls.

## 94: How would you batch analytics and send them before a page closes?

Batch events with `asyncBatch` and a `maxSize` and `wait` that match your traffic. Listen for the `visibilitychange` event on `document`, and call `flush` when the page becomes hidden. Awaiting `flush` gives you the result when it finishes, but a page that is closing may not wait for it, so use a fallback such as `navigator.sendBeacon` for the last events.

## 95: How do getPriority and getItemsFrom work together?

`getPriority` is checked first. When it is set, the queue picks the item with the highest number, and the front or back rule does not decide the order. Use `getItemsFrom` for plain ordering with no priorities. Mixing the two makes the order hard to read, so pick one approach for each queue.

## 96: How do you keep an unbounded queue from growing forever?

Set `maxSize` so the queue has a hard limit. Use `onReject` to log or count rejected items, and show a message when the queue is full. Add `expirationDuration` so old items leave the queue on their own. Together these limit memory use and make the drop visible.

## 97: Which state fields help you monitor a queue in production?

`size` shows how many items wait. `isFull` shows when `maxSize` is reached. `rejectionCount` counts refused items, and `expirationCount` counts dropped stale items. `executionCount` shows the progress of completed runs. Send these to your logs or your metrics system at intervals, not on every item, so the monitoring does not add its own load.

## 98: What is the cost of subscribing to all state in React?

If you pass a selector that returns the whole state, the component re-renders whenever any field changes. Each item added to a queue or each tick in a status field can cause a render. Select only the fields the component displays, such as `isPending`. This keeps the render count low for busy queues and batchers.

## 99: How do you unit test code that uses AsyncDebouncer?

Mock the function you pass in, then call `maybeExecute` and await the result. Use fake timers to move past the wait time. Assert the `onSuccess` and `onError` calls, and test the abort path by calling `abort` and checking that the mock signal was aborted. Test one behavior per case, such as a replaced call or a retry, so failures are easy to read.

## 100: How do you batch by total size instead of item count?

Use `getShouldExecute` on a `Batcher`. The check runs after each added item and can look at the collected items through `peekAllItems`. Compute the total size there and return `true` when it passes your limit. Keep the check cheap, because it runs on every added item.

## 101: What is the difference between expirationDuration and getIsExpired?

`expirationDuration` is a plain time limit. An item is stale once it has waited that long. `getIsExpired` is a function you write. It receives the item and tells Pacer whether the item is stale, so it can use the item's own fields, such as a `createdAt` value or a version number. Use the time limit for simple cases and the function for rules based on the data.

## 102: How do you keep a queue running when one item throws an error?

Give the async queuer an `onError` callback. Retries run first, based on `asyncRetryerOptions`. After the last retry, the item is reported to `onError` with the error, the item and the queue. Handle the failure there, so the rest of the queue keeps its own items and order.

## 103: What are the risks of depending on a beta library?

The docs describe Pacer as beta, so option names and behavior can change between releases. Pin exact versions in your lockfile, and read the changelog before you upgrade. Keep Pacer calls in a small number of files, so a change in the API affects fewer places. Add tests around the behaviors you rely on.

## 104: How do you choose between pacer-lite and the full packages for an npm library?

Use `@tanstack/pacer-lite` when your library only needs simple timing and you want to add as little code as possible to users' bundles. Use the full packages when you need state you can read, React hooks, abort support or the devtools. Keep the library's public API free of Pacer types, so you can change the implementation later.

## 105: How does the store-based state help with debugging?

Each instance exposes its state through a TanStack Store. You can subscribe to it in a debug panel, log transitions, or inspect the values during a test. Compare `isPending`, `executionCount` and `status` at key moments to see why a call did or did not run. This is faster than adding logs to the wrapped function.

## 106: How would you move a lodash debounce to Pacer?

Replace `_.debounce(fn, 300)` with `new Debouncer(fn, { wait: 300 })` or `debounce(fn, { wait: 300 })`. Call `maybeExecute` where you used to call the debounced function, and use `flush` and `cancel` in the same places. Check the options you used, because the names may differ. Test the behavior at component unmount, since the lifecycle code may need a new home.

## 107: How would you design a debounced autosave for a form?

Create one debouncer per document. Call `maybeExecute` on each change. Use `enabled` to pause saves while the form is invalid. Call `flush` in `onUnmount` and on `beforeunload` so the last edit is saved. Show `isPending` in the UI so the user knows a save is waiting.

## 108: How would you throttle API calls per resource?

Keep a `Map` from resource id to throttler. When a request comes for an id, create its throttler if it is missing, then call `maybeExecute` on it. This gives each resource its own timing, so one busy item does not block the others. Remove entries you no longer need, and cancel the pending calls first.

## 109: How do you change the wait time at runtime?

Call `setOptions` with the new `wait` value. The change applies to future behavior. You can also pass a function for `wait`, so the value is read at each call. This works well for adapting to slow connections, but test the change with a timer, because a pending call may still use the old timing.

## 110: How do enabled and setOptions interact for feature flags?

Use `enabled` for a simple on and off switch. Use `setOptions({ enabled })` when the flag changes after startup. The function form of `enabled` is read on each call, so it does not need an update. Choose one approach per instance, so the flag logic stays easy to follow.

## 111: How would you combine rate limiting and queuing for an API with a per-minute quota?

Put a rate limiter in front of the API calls, with `limit` set to the quota and `window` set to one minute. Add a queue so calls that do not fit wait their turn, instead of being dropped. Set `maxSize` on the queue so it does not grow without limit, and show a message when it is full. The server still enforces the real quota.

## 112: Why would you pass a function to limit or window?

A function receives the limiter, so the value can change at runtime. For example, `limit` can return a smaller number when the server reports that the user is on a free plan. Keep the function cheap, since the check can run often.

## 113: How do you log every execution without changing the function?

Use `onExecute`. It runs after the wrapped function, and it gets the arguments and the instance. Put logging or metrics there, and keep the business logic in the wrapped function. This keeps the logging easy to remove later.

## 114: How do the sync and async APIs differ in what they return?

The async variants return a Promise from `maybeExecute`. The Promise resolves with the result of the run, or with `undefined` when a rate limiter rejected the call. The sync variants are built around state and callbacks, and the rate limiter returns a boolean. Read the return type of each variant before you write code that depends on it.

## 115: How would you validate a form field with a debounced async check?

Use an `AsyncDebouncer` that calls the validation endpoint. Debounce the input, so the check runs after typing pauses. Call `abort` when the user types again, so a slow response for the old value is stopped. Show the result only when it matches the current value, and use `isExecuting` in the state to show a spinner.

## 116: What are the trade-offs between fixed and sliding windows for quotas?

A fixed window is simple to reason about and cheap to track. Its weakness is a burst at the edge of a window, which can send double the limit in a short time. A sliding window follows the real rate more closely, but it stores more timestamps. For a client that talks to a strict API, prefer the sliding window and still rely on the server's own limit.

## 117: How do you test that flush and cancel behave correctly?

Write one test for each case. Add two calls, run `flush`, and check that the function ran once with the last arguments. Add one call, run `cancel`, advance the timers, and check that the function never ran. For an async instance, also check that `abort` stops an active run. These tests catch the most common mistakes around pending work.

## 118: How do you move from setTimeout in React to useDebouncedValue?

Remove the `setTimeout` and the `clearTimeout` in your effect. Keep the raw state with `useState`, and pass it to `useDebouncedValue` with the same delay. Use the returned value wherever the old timer result was used. The hook also cleans up for you when the component unmounts, which removes a common source of leaks.

## 119: Where should you create Pacer instances in a large React app?

Create the instance in a hook such as `useDebouncer` inside the component that owns the work. This ties the lifecycle to the component, so `onUnmount` and cleanup work as expected. Create instances at module scope only for logic that is shared across the whole app and has no component state. Avoid creating a new instance on every render, because the pending work would be lost.

## 120: How would you build an upload queue with concurrency, retries and cancel?

Use `AsyncQueuer` with `concurrency: 3`. Set `asyncRetryerOptions` with a small `maxAttempts` and exponential `backoff`. Use `onSuccess` to mark each file as done and `onError` to show a failure. For cancel, call `clear` to drop waiting files and `abort` to stop the uploads in progress, passing `getAbortSignal` into each `fetch`. Read the queue state, such as `size` and `rejectionCount`, to drive a progress bar.
