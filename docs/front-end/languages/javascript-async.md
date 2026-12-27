# JavaScript Async Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about asynchronous JavaScript: 50 easy, 50 moderate and 50 advanced. The examples use modern JavaScript and Node.js (version 22 or later) unless a question says otherwise. Where a feature is newer or not in every runtime, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a callback function?](#1-what-is-a-callback-function)
- [2: What is an error-first callback?](#2-what-is-an-error-first-callback)
- [3: What is callback hell?](#3-what-is-callback-hell)
- [4: What is a Promise?](#4-what-is-a-promise)
- [5: How do you create a Promise?](#5-how-do-you-create-a-promise)
- [6: What does then do?](#6-what-does-then-do)
- [7: What does catch do?](#7-what-does-catch-do)
- [8: What does finally do?](#8-what-does-finally-do)
- [9: How does promise chaining work?](#9-how-does-promise-chaining-work)
- [10: What do Promise.resolve and Promise.reject do?](#10-what-do-promiseresolve-and-promisereject-do)
- [11: What happens when a then handler throws an error?](#11-what-happens-when-a-then-handler-throws-an-error)
- [12: What do async and await do?](#12-what-do-async-and-await-do)
- [13: How do you handle errors with async and await?](#13-how-do-you-handle-errors-with-async-and-await)
- [14: Where can you use await?](#14-where-can-you-use-await)
- [15: Does an async function return a promise if you return a plain value?](#15-does-an-async-function-return-a-promise-if-you-return-a-plain-value)
- [16: What is the difference between sequential and parallel awaits?](#16-what-is-the-difference-between-sequential-and-parallel-awaits)
- [17: What does Promise.all do?](#17-what-does-promiseall-do)
- [18: What does Promise.allSettled do?](#18-what-does-promiseallsettled-do)
- [19: What does Promise.race do?](#19-what-does-promiserace-do)
- [20: What does Promise.any do?](#20-what-does-promiseany-do)
- [21: What is an AggregateError?](#21-what-is-an-aggregateerror)
- [22: When would you choose Promise.allSettled over Promise.all?](#22-when-would-you-choose-promiseallsettled-over-promiseall)
- [23: Why does forEach not wait for async callbacks?](#23-why-does-foreach-not-wait-for-async-callbacks)
- [24: How do you get results from many async tasks in the original order?](#24-how-do-you-get-results-from-many-async-tasks-in-the-original-order)
- [25: What is an unhandled promise rejection?](#25-what-is-an-unhandled-promise-rejection)
- [26: How do you convert a callback-style function to a Promise?](#26-how-do-you-convert-a-callback-style-function-to-a-promise)
- [27: What is node:timers/promises?](#27-what-is-nodetimerspromises)
- [28: What is a thenable?](#28-what-is-a-thenable)
- [29: Does calling then twice on the same promise run the work twice?](#29-does-calling-then-twice-on-the-same-promise-run-the-work-twice)
- [30: What is Promise.withResolvers?](#30-what-is-promisewithresolvers)
- [31: What is Promise.try?](#31-what-is-promisetry)
- [32: What is Array.fromAsync?](#32-what-is-arrayfromasync)
- [33: What is an AbortController?](#33-what-is-an-abortcontroller)
- [34: How do you cancel a fetch request?](#34-how-do-you-cancel-a-fetch-request)
- [35: What is AbortSignal.timeout?](#35-what-is-abortsignaltimeout)
- [36: What is AbortSignal.any?](#36-what-is-abortsignalany)
- [37: Can you cancel a Promise?](#37-can-you-cancel-a-promise)
- [38: What is an async iterator?](#38-what-is-an-async-iterator)
- [39: What does for await...of do?](#39-what-does-for-awaitof-do)
- [40: What is an async generator function?](#40-what-is-an-async-generator-function)
- [41: How is an async generator different from a normal generator?](#41-how-is-an-async-generator-different-from-a-normal-generator)
- [42: What does a microtask mean in JavaScript?](#42-what-does-a-microtask-mean-in-javascript)
- [43: What does queueMicrotask do?](#43-what-does-queuemicrotask-do)
- [44: What happens when an async function throws?](#44-what-happens-when-an-async-function-throws)
- [45: What is an async IIFE?](#45-what-is-an-async-iife)
- [46: How can you use Promise.race to add a timeout?](#46-how-can-you-use-promiserace-to-add-a-timeout)
- [47: What is the event listener pattern with promises?](#47-what-is-the-event-listener-pattern-with-promises)
- [48: What does Node.js events.on do?](#48-what-does-nodejs-eventson-do)
- [49: What is a ReadableStream?](#49-what-is-a-readablestream)
- [50: Why does a rejected promise in an async function not show up in a try/catch around the call without await?](#50-why-does-a-rejected-promise-in-an-async-function-not-show-up-in-a-trycatch-around-the-call-without-await)

### Moderate Questions (51-100)

- [51: What happens to the other promises when Promise.all rejects early?](#51-what-happens-to-the-other-promises-when-promiseall-rejects-early)
- [52: How do you limit how many async tasks run at once?](#52-how-do-you-limit-how-many-async-tasks-run-at-once)
- [53: How do you retry a failing async call with exponential backoff?](#53-how-do-you-retry-a-failing-async-call-with-exponential-backoff)
- [54: How do you combine a timeout and a manual cancel in one signal?](#54-how-do-you-combine-a-timeout-and-a-manual-cancel-in-one-signal)
- [55: How do you avoid race conditions when async code updates shared state?](#55-how-do-you-avoid-race-conditions-when-async-code-updates-shared-state)
- [56: How do you run async tasks one after another with a queue?](#56-how-do-you-run-async-tasks-one-after-another-with-a-queue)
- [57: How do you avoid sending the same request twice at the same time?](#57-how-do-you-avoid-sending-the-same-request-twice-at-the-same-time)
- [58: How do you cancel a stale search request in a typeahead box?](#58-how-do-you-cancel-a-stale-search-request-in-a-typeahead-box)
- [59: How do you use an AbortSignal with addEventListener?](#59-how-do-you-use-an-abortsignal-with-addeventlistener)
- [60: How do you read a paginated API with an async generator?](#60-how-do-you-read-a-paginated-api-with-an-async-generator)
- [61: How do you turn a repeating timer into an async iterator?](#61-how-do-you-turn-a-repeating-timer-into-an-async-iterator)
- [62: What does stream.pipeline do?](#62-what-does-streampipeline-do)
- [63: How do you stop a stream pipeline with an AbortSignal?](#63-how-do-you-stop-a-stream-pipeline-with-an-abortsignal)
- [64: How do you turn an async generator into a Node.js readable stream?](#64-how-do-you-turn-an-async-generator-into-a-nodejs-readable-stream)
- [65: When would you use Promise.any instead of Promise.race for fallbacks?](#65-when-would-you-use-promiseany-instead-of-promiserace-for-fallbacks)
- [66: How do you attach a cause to an error in async code?](#66-how-do-you-attach-a-cause-to-an-error-in-async-code)
- [67: Why does a throw inside setTimeout not get caught by a try/catch around the call?](#67-why-does-a-throw-inside-settimeout-not-get-caught-by-a-trycatch-around-the-call)
- [68: Why can awaiting inside a loop be slow?](#68-why-can-awaiting-inside-a-loop-be-slow)
- [69: How do you transform values with Array.fromAsync?](#69-how-do-you-transform-values-with-arrayfromasync)
- [70: How do you use Promise.withResolvers to bridge an event to a promise?](#70-how-do-you-use-promisewithresolvers-to-bridge-an-event-to-a-promise)
- [71: When would you use Promise.try in place of a plain call?](#71-when-would-you-use-promisetry-in-place-of-a-plain-call)
- [72: How do you wait for an event in the browser with a promise and cleanup?](#72-how-do-you-wait-for-an-event-in-the-browser-with-a-promise-and-cleanup)
- [73: What happens to an async generator when a for await loop breaks early?](#73-what-happens-to-an-async-generator-when-a-for-await-loop-breaks-early)
- [74: What happens when you call next() on an async generator several times without waiting?](#74-what-happens-when-you-call-next-on-an-async-generator-several-times-without-waiting)
- [75: How do you handle errors in a stream pipeline that uses async generators?](#75-how-do-you-handle-errors-in-a-stream-pipeline-that-uses-async-generators)
- [76: How do you map over a list in parallel and keep the order?](#76-how-do-you-map-over-a-list-in-parallel-and-keep-the-order)
- [77: How do you make a sleep that can be cancelled?](#77-how-do-you-make-a-sleep-that-can-be-cancelled)
- [78: What is AsyncLocalStorage and why is it useful with async code?](#78-what-is-asynclocalstorage-and-why-is-it-useful-with-async-code)
- [79: What happens when you await a value that is not a promise?](#79-what-happens-when-you-await-a-value-that-is-not-a-promise)
- [80: What is the difference between return await and return inside try/catch?](#80-what-is-the-difference-between-return-await-and-return-inside-trycatch)
- [81: Why should you not pass an async function to filter?](#81-why-should-you-not-pass-an-async-function-to-filter)
- [82: What does Promise.all return for an empty array?](#82-what-does-promiseall-return-for-an-empty-array)
- [83: How do you stop an async loop when the signal aborts?](#83-how-do-you-stop-an-async-loop-when-the-signal-aborts)
- [84: How do you yield control to the browser during a long async loop?](#84-how-do-you-yield-control-to-the-browser-during-a-long-async-loop)
- [85: How do you read a fetch response body as it arrives?](#85-how-do-you-read-a-fetch-response-body-as-it-arrives)
- [86: What is backpressure in a write stream?](#86-what-is-backpressure-in-a-write-stream)
- [87: How do you batch values from an async iterable?](#87-how-do-you-batch-values-from-an-async-iterable)
- [88: How do you retry only certain errors?](#88-how-do-you-retry-only-certain-errors)
- [89: How do you get all the failures from Promise.allSettled?](#89-how-do-you-get-all-the-failures-from-promiseallsettled)
- [90: How do you exit a Node.js process after async work is done?](#90-how-do-you-exit-a-nodejs-process-after-async-work-is-done)
- [91: What happens when an EventEmitter listener is an async function?](#91-what-happens-when-an-eventemitter-listener-is-an-async-function)
- [92: How do you use AbortSignal.reason for a custom reason?](#92-how-do-you-use-abortsignalreason-for-a-custom-reason)
- [93: How do you write async tests in Node.js?](#93-how-do-you-write-async-tests-in-nodejs)
- [94: Can a getter or a constructor be async?](#94-can-a-getter-or-a-constructor-be-async)
- [95: What is microtask starvation?](#95-what-is-microtask-starvation)
- [96: How do you cancel work in a loop that uses a flag instead of a signal?](#96-how-do-you-cancel-work-in-a-loop-that-uses-a-flag-instead-of-a-signal)
- [97: Why does a rejection from an earlier await not stop a later task that you started without await?](#97-why-does-a-rejection-from-an-earlier-await-not-stop-a-later-task-that-you-started-without-await)
- [98: How do you run an async task once per item with a delay between them?](#98-how-do-you-run-an-async-task-once-per-item-with-a-delay-between-them)
- [99: What is a good way to handle a list of promises where some fail and you still want a result for each?](#99-what-is-a-good-way-to-handle-a-list-of-promises-where-some-fail-and-you-still-want-a-result-for-each)
- [100: What is the difference between an async function and a function that returns a promise?](#100-what-is-the-difference-between-an-async-function-and-a-function-that-returns-a-promise)

### Advanced Questions (101-150)

- [101: How does a promise keep track of its callbacks internally?](#101-how-does-a-promise-keep-track-of-its-callbacks-internally)
- [102: What happens when resolve is called with another promise?](#102-what-happens-when-resolve-is-called-with-another-promise)
- [103: How does async and await work under the hood?](#103-how-does-async-and-await-work-under-the-hood)
- [104: Why did await used to take more ticks than then, and what changed?](#104-why-did-await-used-to-take-more-ticks-than-then-and-what-changed)
- [105: How do async stack traces help debugging?](#105-how-do-async-stack-traces-help-debugging)
- [106: How do long promise chains cause memory problems?](#106-how-do-long-promise-chains-cause-memory-problems)
- [107: How would you build a token bucket rate limiter with async code?](#107-how-would-you-build-a-token-bucket-rate-limiter-with-async-code)
- [108: How would you implement an async mutex?](#108-how-would-you-implement-an-async-mutex)
- [109: How would you build an async semaphore?](#109-how-would-you-build-an-async-semaphore)
- [110: How do you cancel a tree of async tasks?](#110-how-do-you-cancel-a-tree-of-async-tasks)
- [111: Why is AbortController cooperative and not forced?](#111-why-is-abortcontroller-cooperative-and-not-forced)
- [112: How do you monitor unhandled rejections in a long-running server?](#112-how-do-you-monitor-unhandled-rejections-in-a-long-running-server)
- [113: How does Express 5 handle rejected promises in route handlers?](#113-how-does-express-5-handle-rejected-promises-in-route-handlers)
- [114: How do you design a retry policy that is safe for writes?](#114-how-do-you-design-a-retry-policy-that-is-safe-for-writes)
- [115: How does a circuit breaker work with async calls?](#115-how-does-a-circuit-breaker-work-with-async-calls)
- [116: What do the return and throw methods on an async iterator do?](#116-what-do-the-return-and-throw-methods-on-an-async-iterator-do)
- [117: How does yield* work with async generators?](#117-how-does-yield-work-with-async-generators)
- [118: How do you build a pull-based pipeline from async generators?](#118-how-do-you-build-a-pull-based-pipeline-from-async-generators)
- [119: How do async iterators compare with event emitters for streaming data?](#119-how-do-async-iterators-compare-with-event-emitters-for-streaming-data)
- [120: What are the costs of creating many promises?](#120-what-are-the-costs-of-creating-many-promises)
- [121: How does the libuv thread pool affect async code in Node.js?](#121-how-does-the-libuv-thread-pool-affect-async-code-in-nodejs)
- [122: When should async code move work to worker threads?](#122-when-should-async-code-move-work-to-worker-threads)
- [123: How do you keep async context when you use EventEmitter callbacks?](#123-how-do-you-keep-async-context-when-you-use-eventemitter-callbacks)
- [124: What does the constructor used by Promise.all do?](#124-what-does-the-constructor-used-by-promiseall-do)
- [125: What are explicit resource management and await using?](#125-what-are-explicit-resource-management-and-await-using)
- [126: How do you avoid leaks from many abort listeners?](#126-how-do-you-avoid-leaks-from-many-abort-listeners)
- [127: How do you release resources when a long async generator is cancelled?](#127-how-do-you-release-resources-when-a-long-async-generator-is-cancelled)
- [128: What is scheduler.yield and when would you use it?](#128-what-is-scheduleryield-and-when-would-you-use-it)
- [129: Does Promise.race stop the losing promises?](#129-does-promiserace-stop-the-losing-promises)
- [130: How do you cache an async result and handle failures correctly?](#130-how-do-you-cache-an-async-result-and-handle-failures-correctly)
- [131: How can async code deadlock?](#131-how-can-async-code-deadlock)
- [132: How do you report an error from an async transform stream?](#132-how-do-you-report-an-error-from-an-async-transform-stream)
- [133: What is the difference between stream.finished and stream.pipeline?](#133-what-is-the-difference-between-streamfinished-and-streampipeline)
- [134: How do you read lines from a file with async iteration?](#134-how-do-you-read-lines-from-a-file-with-async-iteration)
- [135: How do you test code that uses timers with mock time?](#135-how-do-you-test-code-that-uses-timers-with-mock-time)
- [136: How do you choose between callbacks, promises and async iterables for an API?](#136-how-do-you-choose-between-callbacks-promises-and-async-iterables-for-an-api)
- [137: How do errors pass through an async generator with throw()?](#137-how-do-errors-pass-through-an-async-generator-with-throw)
- [138: How do you finish a batch job that had partial failures?](#138-how-do-you-finish-a-batch-job-that-had-partial-failures)
- [139: How do you shut down a Node.js service with pending async work?](#139-how-do-you-shut-down-a-nodejs-service-with-pending-async-work)
- [140: How do you profile async code in Node.js?](#140-how-do-you-profile-async-code-in-nodejs)
- [141: Why do read-modify-write updates break across await?](#141-why-do-read-modify-write-updates-break-across-await)
- [142: Can a finally block hide the original error?](#142-can-a-finally-block-hide-the-original-error)
- [143: How do you avoid stack growth in recursive async functions?](#143-how-do-you-avoid-stack-growth-in-recursive-async-functions)
- [144: How do you turn a WebSocket message stream into an async iterator?](#144-how-do-you-turn-a-websocket-message-stream-into-an-async-iterator)
- [145: What does Atomics.waitAsync do?](#145-what-does-atomicswaitasync-do)
- [146: How do timers in Node.js keep the process alive?](#146-how-do-timers-in-nodejs-keep-the-process-alive)
- [147: What happens to a fetch response body when you abort?](#147-what-happens-to-a-fetch-response-body-when-you-abort)
- [148: What are the memory risks of Promise.all with very large inputs?](#148-what-are-the-memory-risks-of-promiseall-with-very-large-inputs)
- [149: How do you debug an error that loses its original stack after rethrowing?](#149-how-do-you-debug-an-error-that-loses-its-original-stack-after-rethrowing)
- [150: How would you design a bulk importer with retries, cancellation and progress?](#150-how-would-you-design-a-bulk-importer-with-retries-cancellation-and-progress)

---

# Easy Questions (1-50)

## 1: What is a callback function?

A callback is a function you pass to another function so it can run later, usually when some work finishes. Event listeners and array methods like `map` are common examples.

```js
function greet(name, done) {
  setTimeout(() => done(`Hello, ${name}`), 100);
}

greet("Ada", (message) => console.log(message));
```

## 2: What is an error-first callback?

It is the Node.js convention for callbacks. The first argument is an error (or `null` when there is no error), and the result comes after it. The callback must check the first argument before it uses the result.

```js
const fs = require("node:fs");

fs.readFile("/no/such/file.txt", "utf8", (err, text) => {
  if (err) {
    console.error("Read failed:", err.code);
    return;
  }
  console.log(text);
});
```

## 3: What is callback hell?

It is deeply nested callbacks where each step depends on the one before it. The code is hard to read, hard to change and hard to handle errors in. Promises and `async`/`await` were created to flatten this shape.

## 4: What is a Promise?

A Promise is an object that stands for a value that will be available later. It has three states: pending, fulfilled and rejected. A promise settles once. After it is fulfilled or rejected, its state never changes.

## 5: How do you create a Promise?

Call `new Promise` with an executor function that receives `resolve` and `reject`. Call `resolve` with a value to fulfill it, or `reject` with a reason to reject it.

```js
function delay(ms, value) {
  return new Promise((resolve) => {
    setTimeout(() => resolve(value), ms);
  });
}

delay(200, "done").then(console.log);
```

## 6: What does then do?

`then` registers a handler for fulfillment, and optionally a second handler for rejection. It returns a new promise, so calls can be chained. The value the handler returns becomes the value of the new promise.

## 7: What does catch do?

`catch(onRejected)` is a shorthand for `then(undefined, onRejected)`. It handles a rejection anywhere earlier in the chain. It also returns a new promise, so the chain can continue after it.

## 8: What does finally do?

`finally` runs when the promise settles, whether it was fulfilled or rejected. The handler gets no argument. The original value or error passes through unless the `finally` handler throws or returns a rejected promise.

```js
Promise.resolve(42)
  .finally(() => console.log("cleanup"))
  .then((value) => console.log(value)); // cleanup, then 42
```

## 9: How does promise chaining work?

Each `then` returns a new promise. If the handler returns a plain value, the next `then` receives it. If the handler returns a promise, the chain waits for that promise before it continues.

```js
delay(100, 2)
  .then((n) => n * 10)
  .then((n) => delay(100, n + 1))
  .then((n) => console.log(n)); // 21
```

## 10: What do Promise.resolve and Promise.reject do?

`Promise.resolve(value)` returns a promise that is already fulfilled with the value. If you pass a promise, it returns that same promise. `Promise.reject(reason)` returns a promise that is already rejected.

## 11: What happens when a then handler throws an error?

The promise returned by that `then` rejects with the thrown error. The next `catch` in the chain receives it. Handlers after the failed step are skipped until a `catch` or a second argument to `then` handles it.

## 12: What do async and await do?

An `async` function always returns a promise. Inside it, `await` pauses the function until the promise it waits on settles. It then gives back the fulfilled value, or throws the rejection reason. The rest of the program keeps running while the function waits.

```js
async function getTotal() {
  const a = await delay(50, 10);
  const b = await delay(50, 20);
  return a + b;
}

getTotal().then(console.log); // 30
```

## 13: How do you handle errors with async and await?

Wrap the `await` calls in `try`/`catch`. A rejected promise throws at the `await` line, so the `catch` block receives the error the same way it would for synchronous code.

```js
async function load(url) {
  try {
    const response = await fetch(url);
    return await response.json();
  } catch (err) {
    console.error("Failed to load:", err.message);
    return null;
  }
}
```

## 14: Where can you use await?

You can use `await` directly inside an `async` function, and at the top level of an ES module. Top-level `await` does not work in CommonJS files (`.cjs` or `.js` files without `"type": "module"`). In those files, wrap the code in an async function.

## 15: Does an async function return a promise if you return a plain value?

Yes. Even `return 5` gives a promise fulfilled with 5. If the function throws, the promise is rejected. The function never throws synchronously to its caller, so the caller always uses `then` or `await`.

```js
async function five() {
  return 5;
}

console.log(five() instanceof Promise); // true
```

## 16: What is the difference between sequential and parallel awaits?

Awaiting one call after another runs them one at a time. Starting all the promises first and then awaiting them together lets them run at the same time. The second version is usually much faster when the tasks do not depend on each other.

```js
async function sequential() {
  const a = await delay(100, "a");
  const b = await delay(100, "b");
  return [a, b]; // about 200 ms
}

async function parallel() {
  const [a, b] = await Promise.all([delay(100, "a"), delay(100, "b")]);
  return [a, b]; // about 100 ms
}
```

## 17: What does Promise.all do?

It takes an iterable of promises and returns one promise. That promise fulfills with an array of the values, in the same order as the input, once every input has fulfilled. If any input rejects, the returned promise rejects with that reason straight away.

## 18: What does Promise.allSettled do?

It waits until every input settles, whether fulfilled or rejected. It then fulfills with an array of objects. Each object has a `status` of `'fulfilled'` with a `value`, or `'rejected'` with a `reason`. It never rejects.

```js
const results = await Promise.allSettled([
  delay(10, "ok"),
  Promise.reject(new Error("boom")),
]);
console.log(results.map((r) => r.status)); // [ 'fulfilled', 'rejected' ]
```

## 19: What does Promise.race do?

It returns a promise that settles the same way as the first input promise to settle. That can be a fulfillment or a rejection. An empty iterable gives a promise that never settles.

## 20: What does Promise.any do?

It fulfills with the value of the first input that fulfills. It ignores rejections until every input has rejected. If all of them reject, it rejects with an `AggregateError` that holds all the reasons in its `errors` array.

## 21: What is an AggregateError?

It is an error type that groups several errors into one. `Promise.any` uses it when all inputs reject. Its `errors` property is an array with the individual reasons.

```js
try {
  await Promise.any([
    Promise.reject(new Error("a")),
    Promise.reject(new Error("b")),
  ]);
} catch (err) {
  console.log(err.name, err.errors.length); // AggregateError 2
}
```

## 22: When would you choose Promise.allSettled over Promise.all?

Use `Promise.allSettled` when you want every result, including the failed ones. A batch job that sends 500 emails should not stop at the first bad address. Use `Promise.all` when every step is needed for the next step to make sense.

## 23: Why does forEach not wait for async callbacks?

`forEach` ignores the return value of its callback. An async callback returns a promise, but `forEach` does not wait for it, so the loop finishes before the work is done. Use `for...of` with `await` for sequential work, or `Promise.all` with `map` for parallel work.

```js
async function handle(item) {
  await delay(10, item);
  console.log("done", item);
}

async function run(items) {
  for (const item of items) {
    await handle(item); // one at a time
  }
  await Promise.all(items.map(handle)); // all at once
}

run([1, 2, 3]);
```

## 24: How do you get results from many async tasks in the original order?

Collect the promises in an array with `map`, then pass that array to `Promise.all`. The results come back in the same order as the input array, even if the tasks finish in a different order.

```js
const ids = [3, 1, 2];
const names = await Promise.all(ids.map((id) => delay(id * 10, `user-${id}`)));
console.log(names); // [ 'user-3', 'user-1', 'user-2' ]
```

## 25: What is an unhandled promise rejection?

It happens when a promise rejects and no handler is attached to it by the end of the current task. In Node.js 15 and later, the default is to crash the process. In browsers, the rejection is logged to the console, and the `unhandledrejection` event fires on `window`.

```js
process.on("unhandledRejection", (reason) => {
  console.error("Unhandled:", reason);
});

Promise.reject(new Error("nobody caught me"));
```

## 26: How do you convert a callback-style function to a Promise?

Wrap it in a `new Promise`, or use `util.promisify` in Node.js. `promisify` works with functions that follow the error-first callback style.

```js
import { promisify } from "node:util";
import { readFile } from "node:fs";

const readFileAsync = promisify(readFile);
const text = await readFileAsync("package.json", "utf8");
```

## 27: What is node:timers/promises?

It is a Node.js module with promise versions of timers. `setTimeout` resolves with a value you pass in, and `setImmediate` and `setInterval` have promise versions too. It is simpler than wrapping `setTimeout` yourself.

```js
import { setTimeout as sleep } from "node:timers/promises";

const value = await sleep(100, "done");
console.log(value); // done
```

## 28: What is a thenable?

A thenable is any object with a `then` method. `await` and `Promise.resolve` treat it like a promise. Native promises are thenables, but other libraries also return thenables that are not real promises.

## 29: Does calling then twice on the same promise run the work twice?

No. The promise runs its work once and stores the result. Each `then` call gets that same stored value, and each handler runs once for its own `then` call.

## 30: What is Promise.withResolvers?

It is a static method added in ES2024. It returns an object with `promise`, `resolve` and `reject`. It saves you from writing the `new Promise` executor by hand when the resolve function is needed outside it.

```js
const { promise, resolve } = Promise.withResolvers();

setTimeout(() => resolve("ready"), 50);

console.log(await promise); // ready
```

## 31: What is Promise.try?

It is a static method added in ES2025. It calls a function, whether that function returns a value, returns a promise, or throws. It always returns a promise. Use it when a function might throw synchronously and you want one error path for everything.

```js
const input = '{"ok":true}';
const data = await Promise.try(() => JSON.parse(input));
console.log(data.ok); // true
```

## 32: What is Array.fromAsync?

It is a static method for arrays. It takes an async iterable, a sync iterable of promises, or an array-like object, and returns a promise for an array. It waits for each value before it adds it to the array. It was added in ES2026, so use it where your runtime supports it.

```js
async function* readings() {
  yield 1;
  yield 2;
}

const values = await Array.fromAsync(readings());
console.log(values); // [ 1, 2 ]
```

## 33: What is an AbortController?

An `AbortController` has a `signal` property and an `abort()` method. You pass the signal to an async API, such as `fetch`. When you call `abort()`, the signal fires an `abort` event and the API stops or rejects. The `signal.reason` tells you why it was aborted.

## 34: How do you cancel a fetch request?

Create an `AbortController`, pass its `signal` in the options, and call `abort()` when you want to stop. The `fetch` promise rejects with an error whose `name` is `'AbortError'`.

```js
const controller = new AbortController();

try {
  const pending = fetch("https://example.com", { signal: controller.signal });
  controller.abort();
  await pending;
} catch (err) {
  console.log(err.name); // AbortError
}
```

## 35: What is AbortSignal.timeout?

It returns a signal that aborts itself after the number of milliseconds you pass. The rejection error has the name `'TimeoutError'`. It is a short way to limit how long a `fetch` can take.

```js
const response = await fetch("https://example.com", {
  signal: AbortSignal.timeout(5000),
});
```

## 36: What is AbortSignal.any?

It takes an array of signals and returns one signal. The new signal aborts when any of the input signals aborts. Use it when a request should stop because of a user action or a timeout, whichever comes first. It is in current browsers and in Node.js 20.3 and later.

## 37: Can you cancel a Promise?

No. A promise has no cancel method. Cancellation means telling the work to stop, usually through an `AbortSignal`. The promise then rejects because the work stopped, not because the promise was cancelled.

## 38: What is an async iterator?

It is an object with a `next()` method that returns a promise. The promise resolves to an object with `value` and `done` properties. An object is async iterable when it has a method under the key `Symbol.asyncIterator` that returns an async iterator.

## 39: What does for await...of do?

It loops over an async iterable. Each loop step waits for the next value before it runs the loop body. It must run inside an async function or at the top level of an ES module.

```js
async function* ticks(count) {
  for (let i = 1; i <= count; i++) {
    await delay(10, i);
    yield i;
  }
}

for await (const tick of ticks(3)) {
  console.log(tick); // 1, 2, 3
}
```

## 40: What is an async generator function?

It is declared with `async function*`. Inside it, you can use both `await` and `yield`. Calling it returns an async iterator, and each call to `next()` returns a promise.

## 41: How is an async generator different from a normal generator?

A normal generator's `next()` returns `{ value, done }` right away. An async generator's `next()` returns a promise for that object. Async generators also let you `await` inside the body before a value is ready.

## 42: What does a microtask mean in JavaScript?

A microtask is a small job that runs after the current script finishes, before timers and other tasks. Promise handlers and `await` continuations are microtasks. This is why a resolved promise's `then` callback runs before a `setTimeout` callback with a delay of zero.

```js
setTimeout(() => console.log("timeout"), 0);
Promise.resolve().then(() => console.log("promise"));
console.log("sync");
// sync, promise, timeout
```

## 43: What does queueMicrotask do?

It adds a function to the microtask queue. The function runs after the current code finishes and before any timer callbacks. Use it when you need to defer work a little without using a timer.

## 44: What happens when an async function throws?

It does not throw to its caller. It returns a promise that rejects with the error. The caller has to handle it with `catch` or with `try`/`catch` around an `await`.

## 45: What is an async IIFE?

It is an async function that runs as soon as it is defined. It is used in CommonJS files, where top-level `await` is not allowed.

```js
(async () => {
  const value = await delay(10, "ready");
  console.log(value);
})();
```

## 46: How can you use Promise.race to add a timeout?

Race the real work against a promise that rejects after a delay. Whichever settles first decides the result. The timer does not stop the real work, so this does not cancel it. Use an `AbortSignal` for that.

```js
function withTimeout(promise, ms) {
  const timer = new Promise((_, reject) => {
    setTimeout(() => reject(new Error("Timed out")), ms);
  });
  return Promise.race([promise, timer]);
}

await withTimeout(delay(500, "slow"), 100); // throws Timed out
```

## 47: What is the event listener pattern with promises?

You can wrap one event in a promise so you can `await` it. Use `once` from `node:events` in Node.js, or resolve a promise inside the listener in the browser. The promise resolves the first time the event fires.

```js
import { once, EventEmitter } from "node:events";

const ee = new EventEmitter();
setTimeout(() => ee.emit("ready", "yes"), 10);

const [value] = await once(ee, "ready");
console.log(value); // yes
```

## 48: What does Node.js events.on do?

It returns an async iterator of the arguments of every emit for an event. It keeps yielding until you break out of the loop or abort it. This turns events into a stream you can read with `for await`.

```js
import { on, EventEmitter } from "node:events";

const ee = new EventEmitter();
setTimeout(() => ee.emit("tick", 1), 10);

for await (const [n] of on(ee, "tick")) {
  console.log("tick", n);
  break;
}
```

## 49: What is a ReadableStream?

It is a web standard for a stream of chunks that you read over time. Node.js has the same class in `node:stream/web`. You read it with `getReader()` and `read()`, which return promises. Browsers and Node.js both support this API.

```js
const stream = new ReadableStream({
  start(controller) {
    controller.enqueue("first");
    controller.enqueue("second");
    controller.close();
  },
});

const reader = stream.getReader();
while (true) {
  const { value, done } = await reader.read();
  if (done) break;
  console.log(value);
}
```

## 50: Why does a rejected promise in an async function not show up in a try/catch around the call without await?

The call returns a promise right away, so `try` finishes before the rejection happens. Without `await`, the `catch` block never runs, and the rejection is unhandled. Put `await` before the call so the error is thrown inside the `try` block.

```js
async function fail() {
  throw new Error("bad");
}

try {
  await fail(); // caught
} catch (err) {
  console.log(err.message);
}
```

# Moderate Questions (51-100)

## 51: What happens to the other promises when Promise.all rejects early?

They keep running. `Promise.all` only stops waiting for them. Their later results are ignored, and if they reject, the rejection is still handled by `Promise.all`, so it does not show up as an unhandled rejection. To stop the work itself, pass an `AbortSignal` into each task.

## 52: How do you limit how many async tasks run at once?

Use a small worker pool. Start a fixed number of workers, and each worker takes the next item from a shared index until the list is empty. This keeps the number of open requests under control.

```js
async function mapWithLimit(items, limit, fn) {
  const results = new Array(items.length);
  let next = 0;

  async function worker() {
    while (next < items.length) {
      const index = next++;
      results[index] = await fn(items[index], index);
    }
  }

  const workers = Array.from({ length: Math.min(limit, items.length) }, worker);
  await Promise.all(workers);
  return results;
}

const out = await mapWithLimit([1, 2, 3, 4], 2, async (n) => delay(50, n * 2));
console.log(out); // [ 2, 4, 6, 8 ]
```

## 53: How do you retry a failing async call with exponential backoff?

Wait for a delay that doubles after each failure, and stop after a fixed number of attempts. Add some random jitter so many clients do not retry at the same moment. Only retry errors that might go away, such as network errors or 503 responses.

```js
import { setTimeout as sleep } from "node:timers/promises";

async function retry(fn, attempts = 4, baseMs = 100) {
  for (let i = 0; ; i++) {
    try {
      return await fn();
    } catch (err) {
      if (i >= attempts - 1) throw err;
      const wait = baseMs * 2 ** i * (0.5 + Math.random() / 2);
      await sleep(wait);
    }
  }
}
```

## 54: How do you combine a timeout and a manual cancel in one signal?

Use `AbortSignal.any` with a timeout signal and your own controller's signal. The request aborts when either one fires, and you can see which one from `signal.reason`.

```js
const controller = new AbortController();
const signal = AbortSignal.any([controller.signal, AbortSignal.timeout(3000)]);

const response = await fetch("https://example.com/data", { signal });
```

## 55: How do you avoid race conditions when async code updates shared state?

Two async functions can both read a value, await something, and then write back an old value. Keep the read and write close together with no `await` between them. If you must await in the middle, serialize the updates with a queue or a mutex, so only one update runs at a time.

## 56: How do you run async tasks one after another with a queue?

Keep the last promise in a variable. Each new task waits for that promise, then runs. Errors must not stop the chain, so catch them for the chain and return the real promise to the caller.

```js
function createSerialQueue() {
  let tail = Promise.resolve();

  return function enqueue(task) {
    const run = tail.then(() => task());
    tail = run.catch(() => {});
    return run;
  };
}

const enqueue = createSerialQueue();
enqueue(() => delay(100, "first")).then(console.log);
enqueue(() => delay(10, "second")).then(console.log); // waits for first
```

## 57: How do you avoid sending the same request twice at the same time?

Store the promise in a `Map` keyed by the request, and remove it when it settles. A second caller gets the same promise while the first request is still running. This is often called request deduplication.

```js
const inFlight = new Map();

function fetchUser(id) {
  if (inFlight.has(id)) return inFlight.get(id);

  const promise = fetch(`https://example.com/users/${id}`)
    .then((r) => r.json())
    .finally(() => inFlight.delete(id));

  inFlight.set(id, promise);
  return promise;
}
```

## 58: How do you cancel a stale search request in a typeahead box?

Keep one `AbortController` for the last request. Before you start a new request, abort the old controller. This stops the old response from arriving after the new one and showing old results.

```js
let controller;

async function search(query) {
  controller?.abort();
  controller = new AbortController();
  try {
    const res = await fetch(
      `https://example.com/search?q=${encodeURIComponent(query)}`,
      {
        signal: controller.signal,
      },
    );
    return await res.json();
  } catch (err) {
    if (err.name === "AbortError") return null;
    throw err;
  }
}
```

## 59: How do you use an AbortSignal with addEventListener?

Pass `{ signal }` in the options of `addEventListener`. When the signal aborts, the listener is removed for you. This avoids forgetting to call `removeEventListener` in cleanup code.

```js
const controller = new AbortController();

window.addEventListener("resize", () => console.log("resized"), {
  signal: controller.signal,
});

controller.abort(); // listener removed
```

## 60: How do you read a paginated API with an async generator?

Write an async generator that fetches one page, yields each item, then moves to the next page cursor. The consumer uses `for await` and does not need to know about pages. Fetching stops when the consumer breaks out of the loop.

```js
async function* allItems(url) {
  let next = url;
  while (next) {
    const res = await fetch(next);
    const page = await res.json();
    yield* page.items;
    next = page.nextUrl;
  }
}

for await (const item of allItems("https://example.com/items")) {
  console.log(item.id);
}
```

## 61: How do you turn a repeating timer into an async iterator?

Use `setInterval` from `node:timers/promises`. It returns an async iterator that yields after each tick. Use `break` or pass a signal to stop it.

```js
import { setInterval as every } from "node:timers/promises";

let count = 0;
for await (const _ of every(100)) {
  console.log("tick", ++count);
  if (count === 3) break;
}
```

## 62: What does stream.pipeline do?

`pipeline` connects a series of streams, such as a read stream, a transform and a write stream. It handles errors and cleanup for all of them. If one stream fails, every stream is destroyed. The promise version is in `node:stream/promises`.

```js
import { createReadStream, createWriteStream } from "node:fs";
import { createGzip } from "node:zlib";
import { pipeline } from "node:stream/promises";

await pipeline(
  createReadStream("big.log"),
  createGzip(),
  createWriteStream("big.log.gz"),
);
```

## 63: How do you stop a stream pipeline with an AbortSignal?

Pass `{ signal }` as the last option to `pipeline` from `node:stream/promises`. When the signal aborts, the streams are destroyed and the promise rejects with an `AbortError`.

```js
import { pipeline } from "node:stream/promises";

const controller = new AbortController();
setTimeout(() => controller.abort(), 50);

try {
  await pipeline(source, transform, sink, { signal: controller.signal });
} catch (err) {
  console.log(err.name); // AbortError
}
```

## 64: How do you turn an async generator into a Node.js readable stream?

Use `Readable.from(asyncGenerator)` from `node:stream`. The stream reads values from the generator as the consumer asks for them, so it applies backpressure.

```js
import { Readable } from "node:stream";

async function* numbers() {
  for (let i = 1; i <= 3; i++) {
    await delay(10, i);
    yield `${i}\n`;
  }
}

Readable.from(numbers()).pipe(process.stdout);
```

## 65: When would you use Promise.any instead of Promise.race for fallbacks?

Use `Promise.any` when you want the first success. A failed mirror should not end the whole call. `Promise.race` returns the first settled result, so a fast failure would win and reject. `Promise.any` skips the failures and waits for a success.

## 66: How do you attach a cause to an error in async code?

Pass an options object with a `cause` property to `new Error`. When you catch an error from a lower layer and throw a higher-level one, the `cause` keeps the original error for debugging.

```js
async function loadConfig(path) {
  try {
    return JSON.parse(await readText(path));
  } catch (err) {
    throw new Error(`Could not load config at ${path}`, { cause: err });
  }
}
```

## 67: Why does a throw inside setTimeout not get caught by a try/catch around the call?

The timer callback runs later, after the `try` block has already finished. The error happens in a different task, so the `try` block cannot see it. Put the `try`/`catch` inside the callback, or wrap the timer in a promise and `await` it.

## 68: Why can awaiting inside a loop be slow?

Each `await` waits for the previous request to finish, so the work runs one step at a time. For independent items, start the promises together and await them as a group. For very large lists, combine this with a concurrency limit so you do not open too many requests at once.

## 69: How do you transform values with Array.fromAsync?

Pass a second argument, a mapping function. It can be async. Array.fromAsync waits for each mapped value before it continues.

```js
const doubled = await Array.fromAsync([1, 2, 3], async (n) => {
  await delay(10, n);
  return n * 2;
});
console.log(doubled); // [ 2, 4, 6 ]
```

## 70: How do you use Promise.withResolvers to bridge an event to a promise?

Create the deferred with `Promise.withResolvers`, then call `resolve` from the event handler. The caller awaits the promise. This avoids building the `new Promise` executor inside the handler.

```js
import { EventEmitter } from "node:events";

function nextMessage(emitter) {
  const { promise, resolve } = Promise.withResolvers();
  emitter.once("message", resolve);
  return promise;
}

const ee = new EventEmitter();
setTimeout(() => ee.emit("message", "hello"), 10);
console.log(await nextMessage(ee)); // hello
```

## 71: When would you use Promise.try in place of a plain call?

Use it when a function may throw synchronously, but the caller expects a promise. `Promise.try` turns a sync throw into a rejected promise, so one `catch` handles both sync and async errors.

```js
function parseSettings(text) {
  return Promise.try(() => JSON.parse(text)).catch((err) => ({
    error: err.message,
  }));
}

console.log(await parseSettings("{bad json")); // { error: '...' }
```

## 72: How do you wait for an event in the browser with a promise and cleanup?

Create a promise that resolves in an event listener, and pass an `AbortSignal` so the listener is removed if the wait is cancelled. This keeps the wait from leaking if the user leaves the page or a timeout happens first.

```js
function waitForClick(element, signal) {
  return new Promise((resolve, reject) => {
    element.addEventListener("click", resolve, { once: true, signal });
    signal.addEventListener("abort", () => reject(signal.reason), {
      once: true,
    });
  });
}
```

## 73: What happens to an async generator when a for await loop breaks early?

The loop calls the generator's `return()` method. Any `finally` block in the generator runs, so you can close files or connections there. This is the cleanup path for early exits.

```js
async function* lines() {
  try {
    yield "a";
    yield "b";
    yield "c";
  } finally {
    console.log("closed");
  }
}

for await (const line of lines()) {
  console.log(line);
  break; // prints a, then closed
}
```

## 74: What happens when you call next() on an async generator several times without waiting?

The calls are queued. The generator handles them one at a time in order, and each call returns its own promise. You do not need to wait for one `next()` before you call the next one, but the results still come back in order.

## 75: How do you handle errors in a stream pipeline that uses async generators?

Errors thrown in the generator reject the `for await` loop or the `pipeline` promise. Wrap the consumer in `try`/`catch`. Errors in one stage destroy the other stages, so you do not need to clean them up one by one.

## 76: How do you map over a list in parallel and keep the order?

`Promise.all` with `map` keeps order automatically, because the array of results uses the same indexes as the input. Use a concurrency limit if the list is large.

## 77: How do you make a sleep that can be cancelled?

Pass a `signal` option to `setTimeout` from `node:timers/promises`. If the signal aborts, the promise rejects with an `AbortError`.

```js
import { setTimeout as sleep } from "node:timers/promises";

const controller = new AbortController();
setTimeout(() => controller.abort(), 100);

try {
  await sleep(5000, null, { signal: controller.signal });
} catch (err) {
  console.log(err.name); // AbortError
}
```

## 78: What is AsyncLocalStorage and why is it useful with async code?

It is a Node.js class that stores a value for the current async chain, such as a request ID. The value follows the work through `await`, timers and promise callbacks. It helps when you need request context in logs far away from the request handler.

```js
import { AsyncLocalStorage } from "node:async_hooks";

const requestId = new AsyncLocalStorage();

async function log(message) {
  console.log(requestId.getStore(), message);
}

requestId.run("req-42", async () => {
  await delay(10, null);
  await log("started"); // req-42 started
});
```

## 79: What happens when you await a value that is not a promise?

The value is wrapped in a promise that is already fulfilled with it. `await 5` gives 5 after one microtask. This means you can always use `await` on a value, but it still pauses for one step.

## 80: What is the difference between return await and return inside try/catch?

Inside `try`, `return promise` does not wait for the promise, so a rejection skips the `catch` block. `return await promise` waits first, so the `catch` block catches the error.

```js
async function a() {
  try {
    return await fail();
  } catch {
    return "recovered";
  }
}

async function b() {
  try {
    return fail(); // the catch below does not run
  } catch {
    return "recovered";
  }
}

async function fail() {
  throw new Error("bad");
}

console.log(await a()); // recovered
await b().catch((err) => console.log("b threw", err.message));
```

## 81: Why should you not pass an async function to filter?

`filter` uses the return value as a true or false test. An async function returns a promise, which is always truthy, so every item passes. Await the results first, then filter.

```js
const items = [1, 2, 3, 4];
const flags = await Promise.all(items.map(async (n) => n % 2 === 0));
const evens = items.filter((_, i) => flags[i]);
console.log(evens); // [ 2, 4 ]
```

## 82: What does Promise.all return for an empty array?

It returns a promise that fulfills right away with an empty array. There is nothing to wait for, so no input can reject.

## 83: How do you stop an async loop when the signal aborts?

Call `signal.throwIfAborted()` at the start of each loop step. It throws the abort reason if the signal has fired. This is a simple cooperative check that works with long loops.

```js
async function processAll(items, signal) {
  for (const item of items) {
    signal.throwIfAborted();
    await delay(10, item);
  }
}
```

## 84: How do you yield control to the browser during a long async loop?

Await a zero-millisecond timer between chunks. This lets the browser paint and handle input. In Chromium, `scheduler.yield()` does the same job with better priority handling, but it is not in every browser, so check support first.

```js
async function processInChunks(items, chunkSize = 1000) {
  for (let i = 0; i < items.length; i += chunkSize) {
    for (const item of items.slice(i, i + chunkSize)) {
      // handle item
    }
    await new Promise((resolve) => setTimeout(resolve, 0));
  }
}
```

## 85: How do you read a fetch response body as it arrives?

Use `response.body`, which is a `ReadableStream`. Call `getReader()` and `read()` in a loop, and handle each chunk when it arrives. This is how you show progress for large downloads.

```js
const response = await fetch("https://example.com/large.bin");
const reader = response.body.getReader();
let received = 0;

while (true) {
  const { value, done } = await reader.read();
  if (done) break;
  received += value.byteLength;
  console.log("received", received);
}
```

## 86: What is backpressure in a write stream?

Backpressure means the writer slows down when the destination cannot keep up. In Node.js, `write()` returns `false` when the internal buffer is full. You wait for the `drain` event before you write more. `pipeline` and `for await` handle this for you.

## 87: How do you batch values from an async iterable?

Collect values into an array until it reaches the batch size, then yield the batch. Yield any leftover values at the end. This works well for bulk database inserts.

```js
async function* batches(source, size) {
  let batch = [];
  for await (const item of source) {
    batch.push(item);
    if (batch.length === size) {
      yield batch;
      batch = [];
    }
  }
  if (batch.length) yield batch;
}
```

## 88: How do you retry only certain errors?

Check the error's `code` or `status` inside the retry loop, and rethrow anything you do not want to retry. A validation error should fail at once, while a timeout or a 503 response can be retried.

## 89: How do you get all the failures from Promise.allSettled?

Filter the results where `status` is `'rejected'`, then read each `reason`. Keep the index or the input value with each result so you can tell which task failed.

```js
const inputs = ["a", "b", "c"];
const settled = await Promise.allSettled(inputs.map((x) => delay(10, x)));
const failures = settled
  .map((r, i) => ({ input: inputs[i], r }))
  .filter(({ r }) => r.status === "rejected")
  .map(({ input, r }) => ({ input, reason: r.reason }));
console.log(failures);
```

## 90: How do you exit a Node.js process after async work is done?

Set `process.exitCode` and let the event loop empty, instead of calling `process.exit()`. Calling `process.exit()` can stop pending writes to stdout or to files. Use `process.exit()` only when you must stop right away.

## 91: What happens when an EventEmitter listener is an async function?

`emit` calls the listener and ignores the returned promise. If the listener rejects, the error is an unhandled rejection. Wrap the listener body in `try`/`catch`, or use `events.on` to consume the events in a loop.

## 92: How do you use AbortSignal.reason for a custom reason?

Pass a value to `abort()`. The value becomes `signal.reason`, and the code that sees the abort can read it. Use this to tell apart a user cancel from a timeout.

```js
const controller = new AbortController();
controller.abort(new Error("user cancelled"));

console.log(controller.signal.reason.message); // user cancelled
```

## 93: How do you write async tests in Node.js?

Use the built-in `node:test` module. Pass an `async` function to `test`, and `await` your code inside it. The test fails if the promise rejects.

```js
import { test } from "node:test";
import assert from "node:assert/strict";

test("delay resolves with the value", async () => {
  const value = await delay(10, "ok");
  assert.equal(value, "ok");
});
```

## 94: Can a getter or a constructor be async?

No. A getter must return a value right away, and a constructor must return the object it creates. Use an async method, or a static async factory function that awaits the setup and returns the object.

```js
class Client {
  #conn;

  constructor(conn) {
    this.#conn = conn;
  }

  static async connect(url) {
    const conn = await delay(10, { url });
    return new Client(conn);
  }
}

const client = await Client.connect("https://example.com");
```

## 95: What is microtask starvation?

It happens when microtasks keep adding more microtasks, so the event loop never reaches timers or I/O. A recursive `queueMicrotask` loop is an example. Use `setImmediate` or a timer when you want to yield to other work.

## 96: How do you cancel work in a loop that uses a flag instead of a signal?

A boolean flag works, but the loop must check it at each step, and the caller must set it. A signal does the same job and can be passed into fetch, timers and streams. Prefer a signal when the work already accepts one.

## 97: Why does a rejection from an earlier await not stop a later task that you started without await?

Starting a promise does not wait for it. If you call `task()` without `await` or without collecting it, nothing waits for it, so its rejection is unhandled. Collect every started promise and await them, or use `Promise.all`.

## 98: How do you run an async task once per item with a delay between them?

Await a delay after each item, not before the first one. This spaces out requests and respects rate limits. Keep the delay simple, and use a token bucket for stricter control.

```js
async function paced(items, gapMs) {
  for (const item of items) {
    await handle(item);
    await delay(gapMs);
  }
}
```

## 99: What is a good way to handle a list of promises where some fail and you still want a result for each?

Use `Promise.allSettled`, then map each result to either its value or a fallback. This keeps one failure from hiding the other results. Log the reasons so you can fix the source later.

## 100: What is the difference between an async function and a function that returns a promise?

An `async` function always returns a promise, and it can use `await` inside. A normal function can return a promise too, but it cannot use `await`, and any exception it throws directly is thrown to the caller instead of turned into a rejection. Both return promises, so callers can treat them the same way.

# Advanced Questions (101-150)

## 101: How does a promise keep track of its callbacks internally?

A promise stores its state, its result, and two lists of reactions, one for fulfillment and one for rejection. Each `then` call adds a reaction to those lists. When the promise settles, the engine queues one microtask per reaction. This is why handlers run in the order they were added.

## 102: What happens when resolve is called with another promise?

The outer promise does not fulfill with the inner promise object. The engine queues a job that calls `then` on the inner promise, the thenable job. The outer promise adopts whatever the inner promise does. This adds extra microtask ticks, which is why `resolve(promise)` is slower than a plain value.

## 103: How does async and await work under the hood?

The engine turns the async function into a state machine, close to a generator. Each `await` saves the function's state, subscribes to the awaited promise, and returns to the caller. When the promise settles, a microtask restores the state and runs until the next `await` or the end of the function.

## 104: Why did await used to take more ticks than then, and what changed?

Older specs wrapped the awaited value in an extra promise, so `await` used three microtask ticks for a native promise. Later spec changes and engine work reduced this to one tick for native promises. Do not rely on exact tick counts in production code. Write code that does not depend on the order of independent microtasks.

## 105: How do async stack traces help debugging?

V8 keeps the chain of awaiting async functions, so an error thrown after an `await` shows the callers that are waiting for it. This makes errors easier to trace than with callbacks. Use `Error.captureStackTrace` or `cause` to add more context when you rethrow.

## 106: How do long promise chains cause memory problems?

Each pending promise keeps its reactions and the closures they reference alive until they settle. A chain that stores large objects in closures, but never settles, keeps those objects in memory. Break long-lived work into smaller promises, and release references when a task is done.

## 107: How would you build a token bucket rate limiter with async code?

Keep a count of available tokens and a refill rate. Each call waits until a token is available, then takes one. Use a queue of waiting resolvers so calls are served in order, and a timer to refill tokens.

```js
function createLimiter(perSecond) {
  const interval = 1000 / perSecond;
  let next = 0;

  return async function acquire() {
    const now = Date.now();
    const start = Math.max(now, next);
    next = start + interval;
    const wait = start - now;
    if (wait > 0) await delay(wait);
  };
}

const acquire = createLimiter(5);
for (let i = 0; i < 3; i++) {
  await acquire();
  console.log("call", i);
}
```

## 108: How would you implement an async mutex?

Keep the tail of a promise chain as the lock, the same way as a serial queue. Each caller takes the current tail, waits for it, and sets a new tail that resolves when the caller releases the lock. This gives first-come, first-served order.

```js
function createMutex() {
  let tail = Promise.resolve();

  return async function lock() {
    let release;
    const previous = tail;
    tail = new Promise((resolve) => (release = resolve));
    await previous;
    return release;
  };
}

const lock = createMutex();
const release = await lock();
try {
  // critical section
} finally {
  release();
}
```

## 109: How would you build an async semaphore?

Keep a count of free slots and a queue of waiting resolvers. `acquire` takes a slot or waits in the queue. `release` gives the slot to the next waiter, or adds it back to the count. The queue keeps the order fair.

## 110: How do you cancel a tree of async tasks?

Give each child task a signal that is derived from its parent. Use `AbortSignal.any` to combine the parent signal with a child timeout. When the parent aborts, every child signal aborts too, and each child stops at its next check.

## 111: Why is AbortController cooperative and not forced?

JavaScript cannot stop a running function from outside, so cancellation depends on the code checking the signal. `fetch` and timers listen to the signal. Your own loops must call `throwIfAborted()` or check `signal.aborted`. A CPU-heavy loop with no check keeps running after `abort()`.

## 112: How do you monitor unhandled rejections in a long-running server?

Register a `process.on('unhandledRejection')` handler that logs the error with context, then decide whether to exit. Most teams log the error and restart the process through a supervisor, because the state may be wrong. Fix the code path that caused the rejection, since the handler only observes it.

## 113: How does Express 5 handle rejected promises in route handlers?

Express 5 catches rejected promises returned from route handlers and middleware, and passes them to the error handler. Express 4 did not do this, so a rejection would leave the request hanging unless you wrapped the handler. Check your framework version before you rely on this behavior.

## 114: How do you design a retry policy that is safe for writes?

Add an idempotency key to each write, so a repeated request does not create a second record. Retry only on errors that mean the request did not finish, and use exponential backoff with jitter. A retry without an idempotency key can duplicate a payment.

## 115: How does a circuit breaker work with async calls?

It counts recent failures. When failures pass a threshold, it opens and fails calls right away for a cool-down period. After the cool-down, it lets one trial call through, and closes if that call succeeds. This protects a slow dependency from a flood of retries.

## 116: What do the return and throw methods on an async iterator do?

`return()` tells the iterator to stop, and it runs any `finally` block in the generator. `throw(err)` resumes the generator and throws the error at the current `yield`. A `for await` loop calls `return()` when the loop exits early, including when you `break` or when the body throws.

## 117: How does yield* work with async generators?

`yield*` delegates to another async iterable. Each value from the inner iterable is passed out, and the inner `return()` and `throw()` are forwarded. This lets you split a large generator into smaller ones without losing cleanup.

## 118: How do you build a pull-based pipeline from async generators?

Chain generators, where each stage takes the previous iterable and yields transformed values. Nothing runs until the last stage asks for a value, so the pipeline has natural backpressure. The consumer controls the speed.

```js
async function* source() {
  for (let i = 1; i <= 5; i++) yield i;
}

async function* doubleIt(input) {
  for await (const n of input) yield n * 2;
}

async function* keepBig(input) {
  for await (const n of input) if (n > 4) yield n;
}

for await (const value of keepBig(doubleIt(source()))) {
  console.log(value); // 6, 8, 10
}
```

## 119: How do async iterators compare with event emitters for streaming data?

Event emitters push data, so the producer can outrun the consumer and the buffer can grow without limit. Async iterators pull data, so the consumer sets the pace. Use iterators when the consumer might be slow, and events when many listeners need the same notice.

## 120: What are the costs of creating many promises?

Each promise allocates an object, its reactions and often a closure. For very hot code paths, such as a loop over millions of numbers, these allocations add up. Use synchronous code for pure computation, and only use promises for I/O or real waits.

## 121: How does the libuv thread pool affect async code in Node.js?

Some APIs, such as most `fs` calls, `dns.lookup` and some `crypto` functions, run on a thread pool with a default size of 4. If many of these calls run together, they queue behind each other. The `UV_THREADPOOL_SIZE` environment variable changes the size. Network I/O does not use this pool.

## 122: When should async code move work to worker threads?

Use worker threads for CPU-bound work, such as parsing huge files or hashing many items. Async code only helps with waiting. A long synchronous loop blocks the event loop even inside an `async` function. Send the work to a `worker_threads` worker and await the result.

## 123: How do you keep async context when you use EventEmitter callbacks?

`AsyncLocalStorage` follows most async flows, including promises and timers. Some third-party code, such as older callback libraries or custom thread pools, can lose the context. Test your critical paths, and wrap the callback with `AsyncResource` when the context must follow it.

## 124: What does the constructor used by Promise.all do?

Static methods such as `Promise.all` use `this` as the constructor to make the result promise. A subclass of `Promise` therefore gets subclass instances from `Promise.all`. You can set `Symbol.species` to control this. Most code does not need to change it.

## 125: What are explicit resource management and await using?

It is a proposal for `using` and `await using` declarations. They call a `Symbol.dispose` or `Symbol.asyncDispose` method when the block ends, even after an error. Support depends on your runtime and transpiler version, so check the compatibility table before you use it in production.

## 126: How do you avoid leaks from many abort listeners?

Each `addEventListener` on a signal adds a listener that stays until the signal is garbage collected or aborted. If you add a listener for each item in a long-running loop, remove it when the item finishes, or pass `{ once: true }`. Node.js also warns when there are too many listeners on one object.

## 127: How do you release resources when a long async generator is cancelled?

Put the cleanup in a `finally` block inside the generator. `return()` runs it when the consumer breaks out. Also pass a signal into the generator and check it at each step, so the generator stops even when the consumer is still waiting for a value.

## 128: What is scheduler.yield and when would you use it?

It is a browser API in Chromium-based browsers that yields to the browser so it can handle input and paint. It lets the page continue the task later with better priority than a plain `setTimeout`. Use a `setTimeout` fallback in other browsers.

## 129: Does Promise.race stop the losing promises?

No. The losing promises keep running, and their results are ignored. If they hold a connection or do expensive work, that work continues. To stop them, give each task a shared signal, then abort it after the race.

## 130: How do you cache an async result and handle failures correctly?

Cache the promise, not the value, so concurrent callers share one call. If the promise rejects, remove it from the cache, so the next call tries again. Otherwise one failure would be cached for the lifetime of the process.

```js
const cache = new Map();

function getConfig(key) {
  if (!cache.has(key)) {
    const promise = loadConfig(key).catch((err) => {
      cache.delete(key);
      throw err;
    });
    cache.set(key, promise);
  }
  return cache.get(key);
}
```

## 131: How can async code deadlock?

A deadlock happens when task A waits for a lock held by task B, and B waits for A. A reentrant call is a common trigger: a function holds a lock, then calls another function that asks for the same lock. Keep lock scope small, and do not call out to other code while you hold a lock.

## 132: How do you report an error from an async transform stream?

Pass the error to the callback in `transform`, or throw inside an async generator used with `Readable.from`. The stream emits `error`, and `pipeline` rejects. Make sure the error reaches the caller, and do not leave the stream open after a failure.

## 133: What is the difference between stream.finished and stream.pipeline?

`finished` waits for one stream to end or fail, and you must clean up the other streams yourself. `pipeline` connects several streams and destroys all of them on error. Use `pipeline` for chains, and `finished` for a single stream.

## 134: How do you read lines from a file with async iteration?

Use `readline` with `createInterface`, which is async iterable in Node.js. Use `for await` on the interface to read one line at a time. Memory stays low, even for very large files.

```js
import { createReadStream } from "node:fs";
import { createInterface } from "node:readline";

const rl = createInterface({
  input: createReadStream("big.csv"),
  crlfDelay: Infinity,
});
let count = 0;
for await (const line of rl) {
  count++;
}
console.log("lines", count);
```

## 135: How do you test code that uses timers with mock time?

Use the mock timers in `node:test` (`mock.timers`). You can advance the clock with `tick`, so tests run fast and do not wait in real time. Make sure the code under test uses the same timer functions that the mock replaces.

## 136: How do you choose between callbacks, promises and async iterables for an API?

Use a callback when the API must call back many times, such as a low-level hook. Use a promise for one result. Use an async iterable for a series of results that arrive over time, and let the consumer decide when to stop. Pick the one that matches how many values the caller expects.

## 137: How do errors pass through an async generator with throw()?

Calling `throw(err)` on a generator stops it at the current `yield` and throws `err` into its body. If the body has a `try`/`catch`, it can handle the error and keep going. Otherwise the error goes to the caller, and the generator is done.

## 138: How do you finish a batch job that had partial failures?

Use `Promise.allSettled`, record each failure with its input, and retry only the failed items later. Store the progress so a restart does not repeat successful work. Make each item idempotent, because a crash can happen between the work and the progress update.

## 139: How do you shut down a Node.js service with pending async work?

Stop accepting new work, then abort the signal for in-flight tasks, and wait for them to finish within a time limit. Close servers, streams and database pools after the tasks are done. Use `process.exitCode` so the process exits once the event loop is empty.

## 140: How do you profile async code in Node.js?

Use `node --cpu-prof` to record a CPU profile, or a tool like Clinic.js to find blocked event loop time. Async stack traces show who is waiting. Check the event loop delay with `perf_hooks.monitorEventLoopDelay` to see if sync code is blocking.

## 141: Why do read-modify-write updates break across await?

Code can read a value, await a call, then write back a stale value. Another task can change the value during the await. Use an atomic update in the store, such as a compare-and-set or a database transaction, or keep the update inside a lock.

## 142: Can a finally block hide the original error?

Yes. If the `finally` block throws or returns, that new result replaces the original error or return value. Keep `finally` blocks small, and do not throw from them unless you mean to replace the error.

## 143: How do you avoid stack growth in recursive async functions?

Each `await` returns control to the event loop, so recursion through `await` does not grow the call stack the way sync recursion does. But a long chain of promises still uses memory. For very long sequences, use a loop with `await` instead of recursion.

## 144: How do you turn a WebSocket message stream into an async iterator?

Keep a queue of received messages and a list of waiting resolvers. When a message arrives, resolve the first waiter, or add it to the queue if none is waiting. The iterator's `next()` takes from the queue or waits. Close the iterator when the socket closes.

## 145: What does Atomics.waitAsync do?

It is an ES2024 method that waits on a shared memory location in a `SharedArrayBuffer` without blocking the thread. It returns an object with a promise that resolves when another thread calls `Atomics.notify`. Use it when a worker thread must wait for shared data in a non-blocking way.

## 146: How do timers in Node.js keep the process alive?

A pending timer keeps the event loop running. Call `unref()` on a timer, or pass `{ ref: false }` to the `node:timers/promises` functions, so it does not hold the process open. Use this for background timers that should not stop a clean exit.

## 147: What happens to a fetch response body when you abort?

Aborting the signal stops the network read, and the body stream errors. If you read the body in a loop, the next `read()` rejects with an `AbortError`. Abort also cancels any unread data, so the connection can be reused or closed.

## 148: What are the memory risks of Promise.all with very large inputs?

`Promise.all` starts every task at once, so each in-flight task holds its memory until it settles. A list of 100,000 items can open 100,000 requests. Use a concurrency limit, and store results as you go instead of holding every intermediate value.

## 149: How do you debug an error that loses its original stack after rethrowing?

Create the new error with the original as `cause`, so the chain keeps the first stack. Log `err.cause` along with the top-level error. Avoid rethrowing a plain string or a new error without the original.

## 150: How would you design a bulk importer with retries, cancellation and progress?

Read the input as an async iterable, and group items into batches. Process each batch with a concurrency limit, and retry failed items with backoff and an idempotency key. Pass one `AbortSignal` through every step, so a user can stop the import, and report progress from the results as they arrive. Record the position so a restart can resume.
