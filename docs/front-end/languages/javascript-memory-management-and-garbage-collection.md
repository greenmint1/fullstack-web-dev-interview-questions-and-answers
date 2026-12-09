# JavaScript Memory Management and Garbage Collection Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers cover how JavaScript allocates and frees memory, how the V8 engine runs its garbage collector, and how to find leaks in the browser and in Node.js. Code examples use Node.js 24 and current browser APIs.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is memory management in JavaScript?](#1-what-is-memory-management-in-javascript)
- [2: What is the difference between the stack and the heap?](#2-what-is-the-difference-between-the-stack-and-the-heap)
- [3: Which values are stored by value and which by reference?](#3-which-values-are-stored-by-value-and-which-by-reference)
- [4: What is garbage collection?](#4-what-is-garbage-collection)
- [5: What does it mean for a value to be reachable?](#5-what-does-it-mean-for-a-value-to-be-reachable)
- [6: What is a garbage collection root?](#6-what-is-a-garbage-collection-root)
- [7: What is the mark-and-sweep algorithm?](#7-what-is-the-mark-and-sweep-algorithm)
- [8: Does JavaScript use reference counting for garbage collection?](#8-does-javascript-use-reference-counting-for-garbage-collection)
- [9: Can you force garbage collection in JavaScript?](#9-can-you-force-garbage-collection-in-javascript)
- [10: What is a memory leak?](#10-what-is-a-memory-leak)
- [11: What is a common cause of memory leaks in the browser?](#11-what-is-a-common-cause-of-memory-leaks-in-the-browser)
- [12: How does a global variable cause a memory leak?](#12-how-does-a-global-variable-cause-a-memory-leak)
- [13: What is an accidental global variable?](#13-what-is-an-accidental-global-variable)
- [14: What is the difference between let, const and var for memory?](#14-what-is-the-difference-between-let-const-and-var-for-memory)
- [15: Does setting a variable to null free its memory?](#15-does-setting-a-variable-to-null-free-its-memory)
- [16: What is a closure?](#16-what-is-a-closure)
- [17: Why can closures cause memory leaks?](#17-why-can-closures-cause-memory-leaks)
- [18: What happens to a local variable after its function returns?](#18-what-happens-to-a-local-variable-after-its-function-returns)
- [19: What is a WeakMap?](#19-what-is-a-weakmap)
- [20: What is a WeakSet?](#20-what-is-a-weakset)
- [21: When should you use a WeakMap instead of a Map?](#21-when-should-you-use-a-weakmap-instead-of-a-map)
- [22: What is WeakRef?](#22-what-is-weakref)
- [23: Can you rely on when WeakRef.deref returns undefined?](#23-can-you-rely-on-when-weakrefderef-returns-undefined)
- [24: What is FinalizationRegistry?](#24-what-is-finalizationregistry)
- [25: Should you use FinalizationRegistry for cleanup of files or sockets?](#25-should-you-use-finalizationregistry-for-cleanup-of-files-or-sockets)
- [26: What is the stack overflow error and is it a memory problem?](#26-what-is-the-stack-overflow-error-and-is-it-a-memory-problem)
- [27: What is the heap out of memory error?](#27-what-is-the-heap-out-of-memory-error)
- [28: What is the difference between heapUsed and heapTotal in process.memoryUsage()?](#28-what-is-the-difference-between-heapused-and-heaptotal-in-processmemoryusage)
- [29: What is rss in process.memoryUsage()?](#29-what-is-rss-in-processmemoryusage)
- [30: What are Buffers and where is their memory stored?](#30-what-are-buffers-and-where-is-their-memory-stored)
- [31: What is the difference between the JavaScript heap and the process memory in Node.js?](#31-what-is-the-difference-between-the-javascript-heap-and-the-process-memory-in-nodejs)
- [32: What is a heap snapshot?](#32-what-is-a-heap-snapshot)
- [33: How do you take a heap snapshot in Chrome DevTools?](#33-how-do-you-take-a-heap-snapshot-in-chrome-devtools)
- [34: What is the retained size of an object?](#34-what-is-the-retained-size-of-an-object)
- [35: What is the difference between shallow size and retained size?](#35-what-is-the-difference-between-shallow-size-and-retained-size)
- [36: What is the difference between a closure and a context in V8?](#36-what-is-the-difference-between-a-closure-and-a-context-in-v8)
- [37: What does garbage collection pause mean for users?](#37-what-does-garbage-collection-pause-mean-for-users)
- [38: Are JavaScript arrays and objects freed when you call delete on a property?](#38-are-javascript-arrays-and-objects-freed-when-you-call-delete-on-a-property)
- [39: Does setting an array length to 0 free its memory?](#39-does-setting-an-array-length-to-0-free-its-memory)
- [40: What is the difference between Map and WeakMap in terms of iteration?](#40-what-is-the-difference-between-map-and-weakmap-in-terms-of-iteration)
- [41: What is a symbol and can it be a WeakMap key?](#41-what-is-a-symbol-and-can-it-be-a-weakmap-key)
- [42: What is the difference between a timer and garbage collection?](#42-what-is-the-difference-between-a-timer-and-garbage-collection)
- [43: How do you stop a timer so its closure can be freed?](#43-how-do-you-stop-a-timer-so-its-closure-can-be-freed)
- [44: What is an event listener leak?](#44-what-is-an-event-listener-leak)
- [45: How do you remove an event listener?](#45-how-do-you-remove-an-event-listener)
- [46: What is the AbortController and how does it help with listeners?](#46-what-is-the-abortcontroller-and-how-does-it-help-with-listeners)
- [47: What is a detached DOM node?](#47-what-is-a-detached-dom-node)
- [48: How do you avoid detached DOM nodes?](#48-how-do-you-avoid-detached-dom-nodes)
- [49: What does the Node.js garbage collector do with unused modules?](#49-what-does-the-nodejs-garbage-collector-do-with-unused-modules)
- [50: What is one simple rule for avoiding memory leaks?](#50-what-is-one-simple-rule-for-avoiding-memory-leaks)

### Moderate Questions (51-100)

- [51: How does V8 split the heap into generations?](#51-how-does-v8-split-the-heap-into-generations)
- [52: What is the scavenger?](#52-what-is-the-scavenger)
- [53: What is a major garbage collection?](#53-what-is-a-major-garbage-collection)
- [54: What does Orinoco mean in V8?](#54-what-does-orinoco-mean-in-v8)
- [55: What is incremental marking?](#55-what-is-incremental-marking)
- [56: What is a write barrier?](#56-what-is-a-write-barrier)
- [57: What does concurrent marking mean?](#57-what-does-concurrent-marking-mean)
- [58: How do you limit the size of the old generation in Node.js?](#58-how-do-you-limit-the-size-of-the-old-generation-in-nodejs)
- [59: What is the difference between --max-old-space-size and --max-semi-space-size?](#59-what-is-the-difference-between---max-old-space-size-and---max-semi-space-size)
- [60: How do you check the current heap limit in Node.js?](#60-how-do-you-check-the-current-heap-limit-in-nodejs)
- [61: How do you take a heap snapshot in Node.js?](#61-how-do-you-take-a-heap-snapshot-in-nodejs)
- [62: How do you attach Chrome DevTools to a Node.js process?](#62-how-do-you-attach-chrome-devtools-to-a-nodejs-process)
- [63: What is the difference between --inspect and --inspect-brk?](#63-what-is-the-difference-between---inspect-and---inspect-brk)
- [64: How do you find a memory leak in Node.js using the Memory panel?](#64-how-do-you-find-a-memory-leak-in-nodejs-using-the-memory-panel)
- [65: What is an allocation timeline?](#65-what-is-an-allocation-timeline)
- [66: What is the Retainers panel used for?](#66-what-is-the-retainers-panel-used-for)
- [67: Why does a heap snapshot sometimes show objects that are not actually leaked?](#67-why-does-a-heap-snapshot-sometimes-show-objects-that-are-not-actually-leaked)
- [68: How do you use process.memoryUsage to watch for leaks?](#68-how-do-you-use-processmemoryusage-to-watch-for-leaks)
- [69: What is a memory leak test in a test suite?](#69-what-is-a-memory-leak-test-in-a-test-suite)
- [70: How do you run a Node.js test with forced GC?](#70-how-do-you-run-a-nodejs-test-with-forced-gc)
- [71: What is the difference between a WeakMap cache and a Map cache?](#71-what-is-the-difference-between-a-weakmap-cache-and-a-map-cache)
- [72: How do you build a cache that does not grow forever?](#72-how-do-you-build-a-cache-that-does-not-grow-forever)
- [73: What is memoization and does it cause leaks?](#73-what-is-memoization-and-does-it-cause-leaks)
- [74: How do event emitters cause leaks in Node.js?](#74-how-do-event-emitters-cause-leaks-in-nodejs)
- [75: How do you remove all listeners for an event in Node.js?](#75-how-do-you-remove-all-listeners-for-an-event-in-nodejs)
- [76: What does events.once do and how can it help?](#76-what-does-eventsonce-do-and-how-can-it-help)
- [77: What is a memory leak in a Node.js HTTP server?](#77-what-is-a-memory-leak-in-a-nodejs-http-server)
- [78: How do closures leak data in Node.js request handlers?](#78-how-do-closures-leak-data-in-nodejs-request-handlers)
- [79: How do you find out which code allocates the most memory in Node.js?](#79-how-do-you-find-out-which-code-allocates-the-most-memory-in-nodejs)
- [80: What is the difference between a heap snapshot and a heap profile?](#80-what-is-the-difference-between-a-heap-snapshot-and-a-heap-profile)
- [81: What is the difference between a closure and a class with a method for holding state?](#81-what-is-the-difference-between-a-closure-and-a-class-with-a-method-for-holding-state)
- [82: How do you avoid capturing large objects in a closure?](#82-how-do-you-avoid-capturing-large-objects-in-a-closure)
- [83: What is the difference between using a WeakSet and a Set to track visited nodes?](#83-what-is-the-difference-between-using-a-weakset-and-a-set-to-track-visited-nodes)
- [84: What is a memory leak in React or other component frameworks?](#84-what-is-a-memory-leak-in-react-or-other-component-frameworks)
- [85: How do you handle cleanup in an async function that may be cancelled?](#85-how-do-you-handle-cleanup-in-an-async-function-that-may-be-cancelled)
- [86: Does a pending Promise keep memory alive?](#86-does-a-pending-promise-keep-memory-alive)
- [87: What is AbortSignal.timeout?](#87-what-is-abortsignaltimeout)
- [88: How does the using declaration help with memory?](#88-how-does-the-using-declaration-help-with-memory)
- [89: What is the difference between using and await using?](#89-what-is-the-difference-between-using-and-await-using)
- [90: How do you create a disposable object in JavaScript?](#90-how-do-you-create-a-disposable-object-in-javascript)
- [91: Is the using declaration available in Node.js?](#91-is-the-using-declaration-available-in-nodejs)
- [92: What is DisposableStack?](#92-what-is-disposablestack)
- [93: How does the using declaration differ from a finally block?](#93-how-does-the-using-declaration-differ-from-a-finally-block)
- [94: What are common reasons a heap snapshot is hard to read?](#94-what-are-common-reasons-a-heap-snapshot-is-hard-to-read)
- [95: What is the difference between a leak and a slow-growing cache?](#95-what-is-the-difference-between-a-leak-and-a-slow-growing-cache)
- [96: How do you stop a leak in a long-running Node.js worker?](#96-how-do-you-stop-a-leak-in-a-long-running-nodejs-worker)
- [97: What happens when a worker reaches its resource limit?](#97-what-happens-when-a-worker-reaches-its-resource-limit)
- [98: What is the memory cost of many small objects?](#98-what-is-the-memory-cost-of-many-small-objects)
- [99: How do typed arrays help with memory?](#99-how-do-typed-arrays-help-with-memory)
- [100: What checks would you add to a service to catch memory problems early?](#100-what-checks-would-you-add-to-a-service-to-catch-memory-problems-early)

### Advanced Questions (101-150)

- [101: How does V8 decide when to start a major collection?](#101-how-does-v8-decide-when-to-start-a-major-collection)
- [102: What is a tagged value in V8?](#102-what-is-a-tagged-value-in-v8)
- [103: What is a hidden class and why does it matter for memory?](#103-what-is-a-hidden-class-and-why-does-it-matter-for-memory)
- [104: Why do objects added in different orders use more memory?](#104-why-do-objects-added-in-different-orders-use-more-memory)
- [105: What is the difference between a pointer compression and a 64-bit heap?](#105-what-is-the-difference-between-a-pointer-compression-and-a-64-bit-heap)
- [106: What is a remembered set?](#106-what-is-a-remembered-set)
- [107: How does the write barrier relate to the remembered set?](#107-how-does-the-write-barrier-relate-to-the-remembered-set)
- [108: What is an ephemeron and why does it matter for WeakMap?](#108-what-is-an-ephemeron-and-why-does-it-matter-for-weakmap)
- [109: Why can a WeakMap value still leak even though the key is weak?](#109-why-can-a-weakmap-value-still-leak-even-though-the-key-is-weak)
- [110: What happens to WeakRef targets during a single job?](#110-what-happens-to-weakref-targets-during-a-single-job)
- [111: What is the FinalizationRegistry cleanup timing?](#111-what-is-the-finalizationregistry-cleanup-timing)
- [112: How does a Node.js process report its memory limit when running in a container?](#112-how-does-a-nodejs-process-report-its-memory-limit-when-running-in-a-container)
- [113: Why can a Node.js container get killed even if the heap is under the limit?](#113-why-can-a-nodejs-container-get-killed-even-if-the-heap-is-under-the-limit)
- [114: How would you size --max-old-space-size for a 1 GB container?](#114-how-would-you-size---max-old-space-size-for-a-1-gb-container)
- [115: What is the difference between a major collection and a full GC pause in Node.js?](#115-what-is-the-difference-between-a-major-collection-and-a-full-gc-pause-in-nodejs)
- [116: How do you read --trace-gc output?](#116-how-do-you-read---trace-gc-output)
- [117: What does a heap that is almost full but not leaking look like?](#117-what-does-a-heap-that-is-almost-full-but-not-leaking-look-like)
- [118: What causes fragmentation in the old generation?](#118-what-causes-fragmentation-in-the-old-generation)
- [119: How does large object space work?](#119-how-does-large-object-space-work)
- [120: How does code caching affect memory?](#120-how-does-code-caching-affect-memory)
- [121: What is the impact of eval and new Function on memory?](#121-what-is-the-impact-of-eval-and-new-function-on-memory)
- [122: How can a leak come from an unbounded queue?](#122-how-can-a-leak-come-from-an-unbounded-queue)
- [123: Why does a closure in a loop sometimes keep too much memory?](#123-why-does-a-closure-in-a-loop-sometimes-keep-too-much-memory)
- [124: How does a streaming pipeline avoid holding whole files in memory?](#124-how-does-a-streaming-pipeline-avoid-holding-whole-files-in-memory)
- [125: What is backpressure and how does it relate to memory?](#125-what-is-backpressure-and-how-does-it-relate-to-memory)
- [126: What is the difference between readFile and streaming a file for memory use?](#126-what-is-the-difference-between-readfile-and-streaming-a-file-for-memory-use)
- [127: How do Node.js Buffers get freed?](#127-how-do-nodejs-buffers-get-freed)
- [128: What is the Buffer pool and does it leak?](#128-what-is-the-buffer-pool-and-does-it-leak)
- [129: How do you detect a leak in production without a debugger?](#129-how-do-you-detect-a-leak-in-production-without-a-debugger)
- [130: What is the cost of writing a heap snapshot?](#130-what-is-the-cost-of-writing-a-heap-snapshot)
- [131: How do WeakRef and FinalizationRegistry help a caching library?](#131-how-do-weakref-and-finalizationregistry-help-a-caching-library)
- [132: What is a detached ArrayBuffer and does it free memory?](#132-what-is-a-detached-arraybuffer-and-does-it-free-memory)
- [133: How does a generator or async function hold memory?](#133-how-does-a-generator-or-async-function-hold-memory)
- [134: What is the memory impact of a large Promise chain?](#134-what-is-the-memory-impact-of-a-large-promise-chain)
- [135: How do you analyze a heap snapshot of a Node.js server with many requests?](#135-how-do-you-analyze-a-heap-snapshot-of-a-nodejs-server-with-many-requests)
- [136: What is an event loop lag monitor and why use one for memory work?](#136-what-is-an-event-loop-lag-monitor-and-why-use-one-for-memory-work)
- [137: How does Chrome manage memory for tabs in the background?](#137-how-does-chrome-manage-memory-for-tabs-in-the-background)
- [138: What are the Page Lifecycle freeze and resume events?](#138-what-are-the-page-lifecycle-freeze-and-resume-events)
- [139: How do you measure memory in the browser from JavaScript?](#139-how-do-you-measure-memory-in-the-browser-from-javascript)
- [140: Why does performance.memory report less than DevTools shows?](#140-why-does-performancememory-report-less-than-devtools-shows)
- [141: How does a leak in a Web Worker differ from one in the main thread?](#141-how-does-a-leak-in-a-web-worker-differ-from-one-in-the-main-thread)
- [142: How do you decide between an object pool and letting the collector work?](#142-how-do-you-decide-between-an-object-pool-and-letting-the-collector-work)
- [143: What is a tracing GC compared to reference counting for cyclic data?](#143-what-is-a-tracing-gc-compared-to-reference-counting-for-cyclic-data)
- [144: Is a cycle of objects a leak in JavaScript?](#144-is-a-cycle-of-objects-a-leak-in-javascript)
- [145: How would you find a leak caused by a module-level cache in a Node.js service?](#145-how-would-you-find-a-leak-caused-by-a-module-level-cache-in-a-nodejs-service)
- [146: How do you design a clean up path for a long-lived connection pool?](#146-how-do-you-design-a-clean-up-path-for-a-long-lived-connection-pool)
- [147: What is an OOM crash loop and how do you stop it?](#147-what-is-an-oom-crash-loop-and-how-do-you-stop-it)
- [148: How do you read an allocation sampling profile of a Node.js service?](#148-how-do-you-read-an-allocation-sampling-profile-of-a-nodejs-service)
- [149: What is the risk of leaving a heap snapshot tool attached in production?](#149-what-is-the-risk-of-leaving-a-heap-snapshot-tool-attached-in-production)
- [150: How would you explain the memory model of a JavaScript app to a team?](#150-how-would-you-explain-the-memory-model-of-a-javascript-app-to-a-team)

---

# Easy Questions (1-50)

## 1: What is memory management in JavaScript?

Memory management is the work of reserving memory for values while a program needs them and freeing it when they are no longer needed. In JavaScript you do not call `malloc` or `free` yourself. The engine does this for you, and the garbage collector is the part that finds and frees memory that nothing can reach anymore.

## 2: What is the difference between the stack and the heap?

The stack holds the call frames of running functions and small, fixed-size values such as primitives, with their memory released in last-in, first-out order when a function returns. The heap is a larger pool for objects, arrays, functions and closures, whose lifetime is not tied to a function call. Variables that hold objects store a reference on the stack, while the object itself lives on the heap.

## 3: Which values are stored by value and which by reference?

Primitives are `undefined`, `null`, booleans, numbers, bigints, strings and symbols. Assigning a primitive copies the value. Objects, arrays and functions are stored by reference, so two variables can point to the same object.

```javascript
const a = { count: 1 };
const b = a; // b holds the same reference as a
b.count = 2;
console.log(a.count); // 2
```

## 4: What is garbage collection?

Garbage collection is an automatic process that finds objects the program can no longer use and reclaims their memory. The program does not need to free each object by hand. The collector runs as part of the JavaScript engine and works in the background or in short pauses.

## 5: What does it mean for a value to be reachable?

A value is reachable when the program can get to it through a chain of references that starts from a root. Roots include global variables, variables in active function calls, and the call stack. If there is no path from any root to a value, the engine treats the value as garbage.

## 6: What is a garbage collection root?

A root is a starting point that the engine always treats as alive. Examples are the global object, local variables and parameters on the active call stack, and values held by the engine itself. The collector walks outward from roots to mark what is still in use.

## 7: What is the mark-and-sweep algorithm?

Mark-and-sweep works in two phases. In the mark phase, the collector starts at the roots and follows every reference, marking each object it reaches. In the sweep phase, it walks the heap and frees every object that was not marked. Modern engines such as V8 use a more advanced form of this idea.

## 8: Does JavaScript use reference counting for garbage collection?

No. Reference counting frees an object when its count of incoming references drops to zero, and it cannot free cycles on its own. Modern JavaScript engines use tracing collectors that work from reachability, so two objects that point at each other are freed once nothing outside them reaches either one.

```javascript
function makeCycle() {
  const a = {};
  const b = {};
  a.other = b;
  b.other = a; // a and b form a cycle
}
makeCycle(); // both objects become garbage after this call
```

## 9: Can you force garbage collection in JavaScript?

Not in normal code. The engine decides when to run the collector. In Node.js you can start a collection for debugging with the `--expose-gc` flag, which adds `global.gc()`. Do not use this in production code, because it only hides the real cause of a problem.

```javascript
// node --expose-gc app.js
global.gc();
console.log(process.memoryUsage().heapUsed);
```

## 10: What is a memory leak?

A memory leak happens when a program keeps references to objects it no longer needs, so the garbage collector cannot free them. Memory use then grows over time. In JavaScript a leak is not a missing free call. It is a reference that should have been dropped and was not.

## 11: What is a common cause of memory leaks in the browser?

Common causes are event listeners that were never removed, timers that keep running after their component is gone, caches that never evict entries, and references to DOM nodes that were removed from the page. Each of these keeps objects reachable from a root such as a global variable or an active timer.

## 12: How does a global variable cause a memory leak?

A global variable lives as long as the page or process. If you store large data in one and never clear it, the data stays in memory for the whole session.

```javascript
const cache = [];

function handleRequest(payload) {
  cache.push(payload); // grows on every request and is never cleared
}
```

## 13: What is an accidental global variable?

It is a variable created by assigning to an undeclared name in sloppy mode, which attaches it to the global object. Modules and strict mode prevent it by throwing an error instead.

```javascript
function sloppy() {
  total = 10; // no let, const or var: creates a global property
}

function strict() {
  "use strict";
  total = 10; // throws ReferenceError
}
```

## 14: What is the difference between let, const and var for memory?

They differ in scope, not in how memory is freed. `var` is scoped to the function, while `let` and `const` are scoped to the block. A block-scoped variable can become unreachable sooner, because the block ends and the engine no longer has a path to it once nothing else holds it.

## 15: Does setting a variable to null free its memory?

Not directly. Setting a variable to `null` removes that one reference. The object is freed only if no other reference to it remains. Clearing a reference is useful when it is the last path to a large object that you want to release.

## 16: What is a closure?

A closure is a function that keeps access to the variables of the scope it was created in, even after that outer function has returned. The engine keeps those variables alive as long as the closure can be called.

```javascript
function makeCounter() {
  let count = 0;
  return () => ++count; // keeps count reachable
}

const counter = makeCounter();
console.log(counter()); // 1
console.log(counter()); // 2
```

## 17: Why can closures cause memory leaks?

A closure keeps the whole scope it captures, not only the variables it uses in its body. In older engines a large object in that scope could stay alive just because some closure existed. Modern V8 keeps only the variables a closure refers to in its context, but a closure that refers to a large value still holds that value.

## 18: What happens to a local variable after its function returns?

If no closure, object or other reference points to the variable, its memory becomes eligible for collection. The engine does not free it immediately at return. The collector frees it in a later cycle.

## 19: What is a WeakMap?

A WeakMap is a collection of key and value pairs where each key must be an object or a non-registered symbol. The reference to a key is weak, so if nothing else refers to the key, the entry can be collected along with the key. WeakMap does not expose its size or let you iterate its entries.

```javascript
const meta = new WeakMap();

function track(node) {
  meta.set(node, { visits: 0 });
}

const el = { id: "card" };
track(el);
console.log(meta.has(el)); // true
```

## 20: What is a WeakSet?

A WeakSet holds objects weakly. An object in the set is removed automatically when nothing else references it. Like WeakMap, it has no size property and cannot be iterated.

```javascript
const seen = new WeakSet();
const user = { name: "Ana" };
seen.add(user);
console.log(seen.has(user)); // true
```

## 21: When should you use a WeakMap instead of a Map?

Use a WeakMap when you attach extra data to objects that you do not own, and you want that data to disappear with the object. A regular Map keeps every key alive, which can leak memory if the keys are DOM nodes or objects that come and go.

## 22: What is WeakRef?

WeakRef holds a weak reference to an object. You get the object back with `deref()`. If the object has been collected, `deref()` returns `undefined`. Use WeakRef for caches where losing an entry is acceptable.

```javascript
let big = { data: new Array(1000).fill(0) };
const ref = new WeakRef(big);

big = null; // later, the object may be collected
const value = ref.deref();
console.log(value ? "still here" : "collected");
```

## 23: Can you rely on when WeakRef.deref returns undefined?

No. The engine decides when to collect an object, and it may keep an object alive for a while even when nothing else refers to it. Do not write code that depends on the exact moment of collection.

## 24: What is FinalizationRegistry?

FinalizationRegistry lets you register a callback that runs some time after an object is collected. You pass the object, a held value and an optional unregister token. The callback runs asynchronously and may never run, for example when the program exits first.

```javascript
const registry = new FinalizationRegistry((label) => {
  console.log(`${label} was collected`);
});

let session = { id: 42 };
registry.register(session, "session 42");
session = null;
```

## 25: Should you use FinalizationRegistry for cleanup of files or sockets?

No. The callback timing is not guaranteed, and it may never run. Close files, sockets and database connections explicitly with `close()`, `finally` blocks or `using` declarations. Treat FinalizationRegistry as a last-resort safety net.

## 26: What is the stack overflow error and is it a memory problem?

A stack overflow happens when a call chain grows too deep, for example through unbounded recursion. It is a limit on the call stack size, not a leak. The fix is to stop the recursion or move it to a loop.

```javascript
function countDown(n) {
  if (n === 0) return 0;
  return countDown(n - 1);
}
countDown(1e6); // RangeError: Maximum call stack size exceeded
```

## 27: What is the heap out of memory error?

It is thrown when the JavaScript heap cannot grow past its limit. In Node.js the message looks like "JavaScript heap out of memory". It usually points to a leak or a job that keeps too much data in memory at once.

## 28: What is the difference between heapUsed and heapTotal in process.memoryUsage()?

`heapTotal` is the amount of memory the engine has reserved for the JavaScript heap. `heapUsed` is the part of that memory that holds live or not yet collected JavaScript objects. A gap between them is normal, because the engine reserves extra space to avoid asking the operating system for memory too often.

```javascript
const { heapUsed, heapTotal, rss } = process.memoryUsage();
console.log({ heapUsed, heapTotal, rss });
```

## 29: What is rss in process.memoryUsage()?

`rss` is the resident set size, the total memory the operating system has given to the process. It includes the JavaScript heap, native code, Buffers, thread stacks and shared libraries. A high `rss` with a normal `heapUsed` usually means the memory is held outside the JavaScript heap.

## 30: What are Buffers and where is their memory stored?

A Buffer holds raw binary data in Node.js. Its memory is allocated outside the JavaScript heap, so `heapUsed` may stay flat while `rss` grows. The `external` field of `process.memoryUsage()` shows this memory.

## 31: What is the difference between the JavaScript heap and the process memory in Node.js?

The JavaScript heap holds objects that V8 manages. The process also uses memory for native addons, Buffers, the event loop, and the code that V8 compiles. When an app runs out of memory, the cause can be either part, so check both `heapUsed` and `rss`.

## 32: What is a heap snapshot?

A heap snapshot is a file that records every object in the heap and the references between them at one moment. You load it in Chrome DevTools or another viewer to see what is taking memory and what keeps it alive.

## 33: How do you take a heap snapshot in Chrome DevTools?

Open DevTools, go to the Memory panel, select Heap snapshot and click Take snapshot. Take one before and one after the action you suspect leaks, then compare them.

## 34: What is the retained size of an object?

Retained size is the memory that would be freed if the object were removed. It includes the object itself and every object that only it keeps alive. Shallow size counts only the object's own memory.

## 35: What is the difference between shallow size and retained size?

Shallow size is the memory of a single object. Retained size is the total memory freed when that object becomes unreachable. A small object that holds the only reference to a large array can have a small shallow size and a large retained size.

## 36: What is the difference between a closure and a context in V8?

A closure is a function object. A context is the heap object that stores the variables a closure refers to. Several closures created in the same scope can share one context.

## 37: What does garbage collection pause mean for users?

While the collector does part of its work on the main thread, JavaScript code stops running. These pauses can make animations stutter or requests feel slow. Modern V8 does most marking work on other threads to keep pauses short.

## 38: Are JavaScript arrays and objects freed when you call delete on a property?

Calling `delete` removes the property from the object, so the object no longer refers to the value stored there. The value is freed later if nothing else refers to it. `delete` does not free the object itself.

```javascript
const user = { avatar: new Array(1e6).fill(0) };
delete user.avatar; // the array can now be collected
```

## 39: Does setting an array length to 0 free its memory?

Yes, in effect. Setting `arr.length = 0` removes all elements, so the elements are no longer reachable through that array. The array object itself stays. If other references point to the same array, the data stays alive for them.

## 40: What is the difference between Map and WeakMap in terms of iteration?

A Map lets you iterate over its keys, values and entries, and it keeps its keys alive. A WeakMap does not expose iteration or size, because its entries can disappear at any time.

## 41: What is a symbol and can it be a WeakMap key?

A symbol is a unique primitive value. Since ES2023, symbols that were not created with `Symbol.for` can be used as WeakMap or WeakSet keys. Symbols created with `Symbol.for` are shared across the program and cannot be used as weak keys, so the engine rejects them.

## 42: What is the difference between a timer and garbage collection?

A timer is a callback scheduled with `setTimeout` or `setInterval`. The engine keeps the callback and everything it captures alive until the timer is cleared or fires once. A repeating timer that is never cleared keeps its closure alive forever.

## 43: How do you stop a timer so its closure can be freed?

Store the id that `setInterval` returns and call `clearInterval` with it when the work is done. For `setTimeout`, call `clearTimeout` if the callback may not run.

```javascript
const id = setInterval(() => {
  // work that holds data
}, 1000);

clearInterval(id); // the callback and its captured data can be freed
```

## 44: What is an event listener leak?

An event listener leak happens when a listener is added to a long-lived object, such as `window` or `document`, and never removed. The listener and everything it captures stay reachable as long as that object lives.

## 45: How do you remove an event listener?

Call `removeEventListener` with the same function reference and options that you used in `addEventListener`. An arrow function created inline cannot be removed, because you have no reference to it.

```javascript
function onResize() {
  console.log(window.innerWidth);
}

window.addEventListener("resize", onResize);
window.removeEventListener("resize", onResize);
```

## 46: What is the AbortController and how does it help with listeners?

`AbortController` gives you a signal that you can pass to `addEventListener` through the `signal` option. When you call `abort()`, every listener that uses that signal is removed. This is useful when one component adds several listeners.

```javascript
const controller = new AbortController();

window.addEventListener("scroll", () => {}, { signal: controller.signal });
window.addEventListener("resize", () => {}, { signal: controller.signal });

controller.abort(); // removes both listeners
```

## 47: What is a detached DOM node?

A detached DOM node is an element that you removed from the document but still keep a JavaScript reference to. The browser cannot free it, because the reference keeps it alive. Heap snapshots show these nodes as detached.

## 48: How do you avoid detached DOM nodes?

Remove your references to an element when you remove it from the page. Clear variables, properties, and listeners that point to it. Use weak references such as WeakMap for data attached to elements.

## 49: What does the Node.js garbage collector do with unused modules?

Modules are cached in `require.cache` or in the module map for ES modules. A cached module stays loaded for the life of the process. Deleting the entry from `require.cache` lets the module be collected in CommonJS, but this is rarely needed in production.

## 50: What is one simple rule for avoiding memory leaks?

Keep a reference only as long as you need the value. Remove listeners, clear timers, close connections and drop references to large data when a component or request ends. Most leaks come from forgetting one of these steps.

# Moderate Questions (51-100)

## 51: How does V8 split the heap into generations?

V8 splits the heap into a young generation and an old generation. New objects are allocated in the young generation. Objects that survive a few collections are promoted to the old generation. The split follows the generational hypothesis, which says that most objects die young.

## 52: What is the scavenger?

The scavenger is V8's minor garbage collector. It works only on the young generation. It copies live objects to a new space or promotes them to the old generation, and it frees everything that was not copied. Because the young generation is small, these collections are quick.

## 53: What is a major garbage collection?

A major collection, also called mark-compact, covers the whole heap, including the old generation. It marks reachable objects from the roots and then compacts some pages so that free space is contiguous. It takes longer than a scavenge, so V8 runs most of its marking work in parallel or concurrently.

## 54: What does Orinoco mean in V8?

Orinoco is the name of the V8 project that made garbage collection more parallel and incremental. Its aim is to do most of the work on helper threads and keep pauses on the main thread short. Many of its parts are now part of the default collector.

## 55: What is incremental marking?

Incremental marking splits the marking phase into small steps that run between JavaScript tasks. This spreads the cost over time and avoids one long pause. The collector must track changes that the program makes during marking, which is done with a write barrier.

## 56: What is a write barrier?

A write barrier is a small check that runs when the program writes a reference into an object. It tells the collector about the new reference, so an object that was reached during an ongoing marking phase is not freed by mistake. You do not write barriers yourself, but they are part of the cost of each assignment.

## 57: What does concurrent marking mean?

Concurrent marking lets helper threads mark objects while the main thread runs JavaScript. The collector must make sure the marks stay correct when the program changes references during this work.

## 58: How do you limit the size of the old generation in Node.js?

Use the `--max-old-space-size` flag with a value in megabytes. It sets the upper limit for the old generation.

```bash
node --max-old-space-size=4096 server.js
```

The flag sets a V8 heap limit only. It does not change the memory the container or operating system allows the process to use.

## 59: What is the difference between --max-old-space-size and --max-semi-space-size?

`--max-old-space-size` sets the limit for long-lived objects in the old generation. `--max-semi-space-size` sets the size of the young generation's semi spaces, where new objects are created. A larger young generation reduces scavenges for apps that create many short-lived objects, but it can increase the time for each scavenge.

## 60: How do you check the current heap limit in Node.js?

Call `v8.getHeapStatistics()` from the `node:v8` module. The `heap_size_limit` field gives the maximum size of the heap in bytes.

```javascript
import v8 from "node:v8";

const stats = v8.getHeapStatistics();
console.log(stats.heap_size_limit / 1024 / 1024, "MB");
```

## 61: How do you take a heap snapshot in Node.js?

Use `v8.writeHeapSnapshot()` from `node:v8`, which writes a `.heapsnapshot` file to the working directory and returns its name. You can also start the process with `--heapsnapshot-signal=SIGUSR2` and send that signal to write one on demand.

```javascript
import v8 from "node:v8";

const file = v8.writeHeapSnapshot();
console.log("snapshot written to", file);
```

## 62: How do you attach Chrome DevTools to a Node.js process?

Start Node with `--inspect` and open `chrome://inspect` in Chrome. Select the target and open the inspector. Use `--inspect-brk` if you need the process to pause on the first line.

```bash
node --inspect server.js
```

## 63: What is the difference between --inspect and --inspect-brk?

`--inspect` starts the inspector and keeps running the program. `--inspect-brk` starts the inspector and pauses before the first line of user code, so you can set breakpoints before anything runs.

## 64: How do you find a memory leak in Node.js using the Memory panel?

Attach DevTools with `--inspect`, open the Memory panel and take a snapshot. Run the suspected workload, take a second snapshot and compare them. Use the Comparison view to sort by size delta and look at the retainers to see what keeps the new objects alive.

## 65: What is an allocation timeline?

An allocation timeline records which functions allocate memory during a recording. It shows the allocation over time as bars. Objects that are still alive after the recording are highlighted, which helps find objects that never get freed.

## 66: What is the Retainers panel used for?

The Retainers panel shows the chain of references from a root to a selected object. This chain explains why the object is still alive. It is the most useful part of a heap snapshot when you are tracking down a leak.

## 67: Why does a heap snapshot sometimes show objects that are not actually leaked?

A snapshot can include objects that are alive for a valid reason, such as a cache, or objects that will be freed after the current task. Take a snapshot after a forced collection in DevTools, and look for objects that grow in count across several runs.

## 68: How do you use process.memoryUsage to watch for leaks?

Sample `process.memoryUsage().heapUsed` at a fixed interval, and after each request or job. A leak shows up as a value that keeps climbing after each collection cycle, not as a value that goes up and down.

```javascript
setInterval(() => {
  const mb = process.memoryUsage().heapUsed / 1024 / 1024;
  console.log(`heapUsed ${mb.toFixed(1)} MB`);
}, 10000).unref();
```

The `unref` call stops this timer from keeping the process alive.

## 69: What is a memory leak test in a test suite?

It is a test that runs a workload many times and checks that heap use stays flat. Run the code under Node with `--expose-gc`, call `global.gc()` before each measurement, and fail the test if heap use grows past a threshold.

## 70: How do you run a Node.js test with forced GC?

Pass `--expose-gc` to Node and call `global.gc()` between measurements.

```javascript
// node --expose-gc leak-test.js
function measure() {
  global.gc();
  return process.memoryUsage().heapUsed;
}

const before = measure();
for (let i = 0; i < 1000; i++) {
  // run the code under test
}
const after = measure();
console.log("growth in bytes", after - before);
```

## 71: What is the difference between a WeakMap cache and a Map cache?

A Map cache holds its values until you delete them, so it can grow without limit. A WeakMap cache drops entries when their keys are collected. The WeakMap works only when the key object is owned by someone else and its lifetime matches what you want.

## 72: How do you build a cache that does not grow forever?

Use a Map with a maximum size and evict the oldest entry when the limit is reached, or set a time-to-live. Node.js also has an LRU cache package, and you can use `WeakRef` for values that may be dropped by the engine.

```javascript
class LruCache {
  constructor(limit) {
    this.limit = limit;
    this.map = new Map();
  }

  get(key) {
    if (!this.map.has(key)) return undefined;
    const value = this.map.get(key);
    this.map.delete(key);
    this.map.set(key, value); // move to the newest position
    return value;
  }

  set(key, value) {
    this.map.delete(key);
    this.map.set(key, value);
    if (this.map.size > this.limit) {
      this.map.delete(this.map.keys().next().value);
    }
  }
}
```

## 73: What is memoization and does it cause leaks?

Memoization stores the results of a function so they can be reused. If the cache has no limit, memory grows with every new input. Limit the cache, or use a WeakMap when the input is an object.

## 74: How do event emitters cause leaks in Node.js?

An emitter keeps a list of listeners. If code adds a listener on each request and never removes it, the list grows and every listener is kept alive. Node.js prints a warning after 10 listeners on one event by default, which is a hint that you may have a leak.

## 75: How do you remove all listeners for an event in Node.js?

Call `emitter.removeAllListeners(eventName)`, or remove a single listener with `emitter.off` (an alias of `removeListener`). Use the function reference you added.

```javascript
import { EventEmitter } from "node:events";

const bus = new EventEmitter();
const onData = (chunk) => console.log(chunk);

bus.on("data", onData);
bus.off("data", onData);
```

## 76: What does events.once do and how can it help?

`events.once` returns a promise that resolves the first time an event fires. It removes its own listener after that, so it does not leave one behind. Use it for one-off waits, and use an `AbortSignal` option if you need to cancel the wait.

## 77: What is a memory leak in a Node.js HTTP server?

A common cause is storing request data in a module-level array or object and never clearing it. Each request adds data, and the server holds it for its whole life. Keep per-request state inside the request handler or in a store with a size limit.

## 78: How do closures leak data in Node.js request handlers?

A closure created in a handler and stored globally keeps the request, response and body alive. Avoid storing callbacks that capture the request object in long-lived structures.

## 79: How do you find out which code allocates the most memory in Node.js?

Use `--heap-prof` to write a sampling heap profile when the process exits, or use the Allocation sampling tab in DevTools. The profile lists the stacks that allocate the most live memory.

```bash
node --heap-prof server.js
```

## 80: What is the difference between a heap snapshot and a heap profile?

A heap snapshot is a full record of every object at one moment. A heap profile samples allocations over time and reports where live memory came from. Use snapshots to see what is alive, and profiles to see which code created it.

## 81: What is the difference between a closure and a class with a method for holding state?

Both can keep state alive. A class stores its fields on the instance, and the instance is freed when nothing refers to it. A closure keeps captured variables alive, which can include variables you did not mean to keep. Use a class when the data should be visible and explicit.

## 82: How do you avoid capturing large objects in a closure?

Copy only the value you need into a local constant before creating the closure, or pass the value as an argument. The closure then holds only the small value and not the whole scope.

```javascript
function makeReporter(report) {
  const id = report.id; // copy the small field
  return () => console.log("report", id);
  // report itself is not captured by the returned closure
}
```

## 83: What is the difference between using a WeakSet and a Set to track visited nodes?

A Set keeps every node alive after the traversal ends unless you clear it. A WeakSet lets nodes be collected when they are removed from the graph. Use a WeakSet when the nodes belong to a structure whose lifetime you do not control.

## 84: What is a memory leak in React or other component frameworks?

It is usually a subscription, timer, or listener that a component creates and never releases when it unmounts. The component is gone, but the callback keeps a reference to its state. Each framework has a cleanup hook for this, such as the cleanup function returned from `useEffect` in React.

## 85: How do you handle cleanup in an async function that may be cancelled?

Pass an `AbortSignal` into the async work, and check `signal.aborted` or listen for the abort event. Release timers and listeners when the signal fires.

```javascript
async function poll(signal) {
  while (!signal.aborted) {
    await new Promise((resolve) => setTimeout(resolve, 1000));
  }
}

const controller = new AbortController();
poll(controller.signal);
controller.abort();
```

## 86: Does a pending Promise keep memory alive?

Yes. A pending promise keeps its reactions, the callbacks waiting on it, alive. If the promise never settles, those callbacks and what they capture stay in memory. Use timeouts with `AbortSignal.timeout` to bound how long a promise can wait.

## 87: What is AbortSignal.timeout?

`AbortSignal.timeout(ms)` returns a signal that aborts after the given number of milliseconds. Pass it to `fetch` or other APIs that accept a signal. This helps stop waiting requests from holding memory.

```javascript
const res = await fetch("https://example.com/api", {
  signal: AbortSignal.timeout(5000),
});
```

## 88: How does the using declaration help with memory?

The `using` declaration calls a `[Symbol.dispose]()` method when the block exits, even if an error is thrown. It is a way to release resources such as file handles, locks or temporary buffers at a known point instead of waiting for the collector.

## 89: What is the difference between using and await using?

`using` calls the object's `[Symbol.dispose]()` method at the end of the block. `await using` calls `[Symbol.asyncDispose]()` and waits for its promise before the block ends. Use `await using` when cleanup is asynchronous, such as closing a database connection.

## 90: How do you create a disposable object in JavaScript?

Give the object a `[Symbol.dispose]` method, or a `[Symbol.asyncDispose]` method for async cleanup. Then declare it with `using` or `await using`.

```javascript
function openTempFile() {
  const data = new Uint8Array(1024);
  return {
    data,
    [Symbol.dispose]() {
      data.fill(0); // release or clear the buffer
    },
  };
}

{
  using tmp = openTempFile();
  console.log(tmp.data.length);
} // Symbol.dispose runs here
```

## 91: Is the using declaration available in Node.js?

Node.js 24 supports `using` and `await using` natively. For older Node.js versions, use a transpiler such as TypeScript 5.2 or later, which downlevels the syntax. Check your target runtime before you rely on it.

## 92: What is DisposableStack?

`DisposableStack` is a built-in helper that collects several disposable values and disposes them in reverse order when you call `dispose()`. It is useful when you need to release many resources in one place.

## 93: How does the using declaration differ from a finally block?

Both run cleanup when a block exits, including after errors. `using` puts the cleanup next to the declaration and handles several resources in reverse order. A `finally` block is more flexible when the cleanup depends on other logic.

## 94: What are common reasons a heap snapshot is hard to read?

Snapshots list many internal objects, and names can be generic, such as `(system)`, `Object` or `string`. Filter by constructor name, sort by retained size, and open the Retainers panel for objects that look suspicious.

## 95: What is the difference between a leak and a slow-growing cache?

A cache grows on purpose up to a limit, and the entries can be evicted. A leak grows without a limit and no code ever releases the data. Look at the growth rate and at whether the objects are reachable through a path that should not exist.

## 96: How do you stop a leak in a long-running Node.js worker?

Recycle the worker after a number of jobs or after its heap passes a threshold. This is a practical workaround when the cause is hard to find. Use `worker_threads` with `resourceLimits` to set a memory cap for each worker.

```javascript
import { Worker } from "node:worker_threads";

const worker = new Worker("./job.js", {
  resourceLimits: { maxOldGenerationSizeMb: 512 },
});
```

## 97: What happens when a worker reaches its resource limit?

The worker is stopped and emits an `error` event with an `ERR_WORKER_OUT_OF_MEMORY` code. The main thread keeps running, so you can start a new worker to replace it.

## 98: What is the memory cost of many small objects?

Each object has a header and a shape, so many small objects use more memory than one large array of primitives. Use typed arrays or flat arrays for large numeric data when the speed and memory matter.

## 99: How do typed arrays help with memory?

Typed arrays store numbers in a fixed binary layout, which uses less memory than an array of boxed values. Their storage is often outside the JavaScript heap, so use them for large buffers and check `ArrayBuffer` sizes.

## 100: What checks would you add to a service to catch memory problems early?

Expose heap and `rss` values as metrics, alert on a steady upward trend, take a snapshot when the trend crosses a threshold, and run a load test before each release. Pair these with the heap limit set below the container limit, so a crash is visible in logs instead of a silent kill.

# Advanced Questions (101-150)

## 101: How does V8 decide when to start a major collection?

V8 tracks how much memory the old generation holds and sets a limit that grows as the live size grows. When the limit is near, it starts marking. The heuristics also consider allocation rate and how much time the collector has used, so the exact trigger changes between versions.

## 102: What is a tagged value in V8?

V8 represents each value in a tagged form. The low bit of a pointer marks whether a word is a pointer or a small integer (Smi). This lets the collector tell references from plain numbers. Small integers are stored directly in the slot and need no heap object.

## 103: What is a hidden class and why does it matter for memory?

A hidden class, or map, describes the layout of an object's properties. Objects with the same shape share one map, which saves memory and lets the JIT compiler generate fast property access. Adding properties in different orders creates different maps, which uses more memory.

## 104: Why do objects added in different orders use more memory?

Each different property order creates a separate hidden class. If many objects follow different orders, V8 keeps many maps. Create objects with the same property order in a constructor or factory function so they share one shape.

## 105: What is the difference between a pointer compression and a 64-bit heap?

Chrome uses pointer compression on 64-bit systems. Compressed pointers take 32 bits instead of 64 by storing offsets from a base address. This saves memory, but it limits how far apart objects in one heap can be. Node.js builds usually do not enable it by default, so check your build if heap size matters to you.

## 106: What is a remembered set?

A remembered set records references from the old generation to the young generation. The scavenger uses it as extra roots, so it does not have to scan the whole old generation for each minor collection. Without it, every scavenge would be slow.

## 107: How does the write barrier relate to the remembered set?

When the program stores a young object into an old one, the write barrier records the slot in the remembered set. This keeps the scavenger correct without a full old-generation scan.

## 108: What is an ephemeron and why does it matter for WeakMap?

An ephemeron is a key and value pair where the value is kept alive only while the key is alive. WeakMap entries behave this way. A simple weak reference to the value would fail when the value refers to the key, so the collector must treat each entry as a special case during marking.

```javascript
const wm = new WeakMap();
const key = {};
wm.set(key, { owner: key }); // the value refers to the key
// Ephemeron semantics: the entry is freed once key is unreachable,
// even though the value points back to key.
```

## 109: Why can a WeakMap value still leak even though the key is weak?

If the value holds a strong reference to something that holds the key, the key stays alive, and so does the value. A leak can also happen when a long-lived object holds the key in a normal Map. The WeakMap cannot know that.

## 110: What happens to WeakRef targets during a single job?

The spec keeps a WeakRef target alive until the end of the current job after `new WeakRef` or `deref()` is called on it. This stops code from losing an object in the middle of a synchronous job. A later job can see the object collected.

## 111: What is the FinalizationRegistry cleanup timing?

The cleanup callbacks are queued after collection and run as separate tasks. The callbacks can be delayed or skipped. The engine may also collect an object and never run its callback when the program exits.

## 112: How does a Node.js process report its memory limit when running in a container?

V8 picks a default heap limit from the memory it detects, and recent Node.js versions take container memory limits into account. Do not assume the default is right for your container. Check the result with `v8.getHeapStatistics().heap_size_limit`. Set `--max-old-space-size` explicitly if the default is too close to the container limit, because the heap is only part of the memory the process uses.

## 113: Why can a Node.js container get killed even if the heap is under the limit?

The kernel counts all process memory, including native memory, Buffers, thread stacks and memory from addons. If `rss` passes the container limit, the process is killed with an out-of-memory signal, even when `heapUsed` looks fine. Leave room between the V8 heap limit and the container limit.

## 114: How would you size --max-old-space-size for a 1 GB container?

Leave room for non-heap memory, which is often 20 to 30 percent. A value near 700 MB to 768 MB is a common starting point. Measure `rss` under load and adjust the value, rather than using a fixed rule.

```bash
node --max-old-space-size=768 server.js
```

## 115: What is the difference between a major collection and a full GC pause in Node.js?

A major collection is the type of collector run. A full GC pause is the time the main thread waits on it. Modern V8 does most of the marking concurrently, so the pause is usually shorter than the total time spent in the collector. Use `--trace-gc` to see both values.

```bash
node --trace-gc server.js
```

## 116: How do you read --trace-gc output?

Each line shows the collection type, such as Scavenge or Mark-Compact, the heap size before and after, and the pause time. Frequent Mark-Compact lines that free little memory point to a leak or a heap that is close to its limit.

## 117: What does a heap that is almost full but not leaking look like?

Heap use rises to a high level, then drops after collections, and it stays below the limit. The collector runs often but frees memory each time. This is normal for a busy service with large working sets, but it may still cause latency spikes.

## 118: What causes fragmentation in the old generation?

Objects of different sizes die at different times. Free gaps appear between live objects, and some large allocations cannot fit even when total free memory is large. V8 compacts fragmented pages during a major collection to reduce this.

## 119: How does large object space work?

V8 places very large objects in a separate space, so they are not copied during scavenges or moved during compaction. Large arrays and big strings can end up here. Their memory is released when the object is collected.

## 120: How does code caching affect memory?

V8 compiles functions to bytecode and may compile hot ones to machine code. Compiled code uses memory and may be flushed when it has not been used for a while. Long-running apps that load many scripts can see code space grow, and the flush helps to limit it.

## 121: What is the impact of eval and new Function on memory?

Code created at runtime is compiled and stored. It can also keep its enclosing scope alive. Each call to `eval` with new source creates new compiled code, which can fill code space in a long-running process. Avoid creating code at runtime in hot paths.

## 122: How can a leak come from an unbounded queue?

A queue that accepts jobs faster than they finish keeps every pending job in memory. Each job may capture large data. Add a maximum size, apply backpressure, or drop or reject work when the queue is full.

```javascript
class BoundedQueue {
  constructor(max) {
    this.max = max;
    this.items = [];
  }

  push(item) {
    if (this.items.length >= this.max) {
      throw new Error("queue full");
    }
    this.items.push(item);
  }

  shift() {
    return this.items.shift();
  }
}
```

## 123: Why does a closure in a loop sometimes keep too much memory?

Each iteration of a `for` loop with `let` gets its own binding. A closure created in the loop keeps that binding and the captured value. If the loop creates many closures that are stored, each one keeps its binding alive.

## 124: How does a streaming pipeline avoid holding whole files in memory?

Use streams so that data moves in chunks, and each chunk is freed after it is written. Use `pipeline` from `node:stream/promises`, which destroys every stream when one fails, so the file handles and buffers are released.

```javascript
import { pipeline } from "node:stream/promises";
import { createReadStream, createWriteStream } from "node:fs";
import { createGzip } from "node:zlib";

await pipeline(
  createReadStream("big.log"),
  createGzip(),
  createWriteStream("big.log.gz"),
);
```

## 125: What is backpressure and how does it relate to memory?

Backpressure is the signal a writable stream sends when it cannot accept more data. If the producer ignores it, chunks pile up in memory. Respect the return value of `write()` and wait for the `drain` event before writing more.

## 126: What is the difference between readFile and streaming a file for memory use?

`fs.promises.readFile` loads the entire file into a Buffer before returning. Streams process the file in fixed-size chunks. For large files, streams keep memory use near the chunk size, while `readFile` grows with the file.

## 127: How do Node.js Buffers get freed?

A Buffer's memory is freed when the Buffer object is collected. Because the memory is outside the JavaScript heap, V8 does not know how much it holds, so the collector may run less often than you expect. Large or frequent Buffers can raise `rss` without raising `heapUsed`.

## 128: What is the Buffer pool and does it leak?

Node.js allocates small Buffers from a shared pool of 8 KB. A small Buffer keeps the whole pool slice alive. If you keep a small Buffer for a long time, you may keep more memory than its size suggests. If you keep a small slice for a long time, copy its bytes into a new Buffer with `Buffer.from(slice)` so the pool can be released.

## 129: How do you detect a leak in production without a debugger?

Use a metrics library to export heap and `rss` values, and watch the trend over hours. Capture a heap snapshot on demand with a signal handler, such as `--heapsnapshot-signal`, or write one when a threshold is passed. Keep the snapshot off the request path, because writing it pauses the process.

## 130: What is the cost of writing a heap snapshot?

Writing a snapshot stops JavaScript and serializes the whole heap. Large heaps can take many seconds and use extra memory. Do not take snapshots on a live production process during peak traffic unless you have to.

## 131: How do WeakRef and FinalizationRegistry help a caching library?

A cache can keep values through `WeakRef` so the engine can free them under pressure. A `FinalizationRegistry` can remove the stale key from the cache map after the value is freed. The engine decides when to free, so the cache must work correctly when every value is missing.

## 132: What is a detached ArrayBuffer and does it free memory?

A detached ArrayBuffer has had its memory transferred or released, for example through `structuredClone` with a transfer list or `ArrayBuffer.prototype.transfer`. Views on the buffer become empty. The old memory is released when no other object holds it.

```javascript
const buf = new ArrayBuffer(1024);
const moved = buf.transfer(); // buf is now detached and has zero length
console.log(buf.detached, moved.byteLength); // true 1024
```

## 133: How does a generator or async function hold memory?

A suspended generator keeps its frame and variables alive until it resumes or is closed. An async function keeps its locals alive while it waits on a promise. Call `return()` on a generator that you stop early, so its `finally` blocks run and it releases its references.

## 134: What is the memory impact of a large Promise chain?

Each `then` callback adds a reaction that holds its closure. A long chain that is built and never settled keeps every reaction alive. Build chains with `await` in a loop instead, so each step releases its references before the next one starts.

## 135: How do you analyze a heap snapshot of a Node.js server with many requests?

Take two snapshots at the same request count, after forced collections. Compare the constructor counts and sizes. Look for request-specific types such as `IncomingMessage`, `ServerResponse`, or your own handler state. Then open the Retainers panel to see what holds them.

## 136: What is an event loop lag monitor and why use one for memory work?

A lag monitor measures how late timers fire. Long lag can come from heavy garbage collection, which pauses the main thread. Node.js provides `monitorEventLoopDelay` from `node:perf_hooks` to measure it.

```javascript
import { monitorEventLoopDelay } from "node:perf_hooks";

const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();
setInterval(() => {
  console.log("p99 delay ms", h.percentile(99) / 1e6);
  h.reset();
}, 10000).unref();
```

## 137: How does Chrome manage memory for tabs in the background?

Chrome may discard tabs or freeze their JavaScript when memory is low. A discarded tab reloads when you return to it. Pages can use the Page Lifecycle events, such as `freeze` and `resume`, to release resources before this happens.

## 138: What are the Page Lifecycle freeze and resume events?

The `freeze` event fires when the browser freezes a page, and `resume` fires when the page is unfrozen. Close connections and stop timers in `freeze`, and reopen them in `resume`.

```javascript
document.addEventListener("freeze", () => {
  // close sockets or stop timers here
});

document.addEventListener("resume", () => {
  // reopen them here
});
```

## 139: How do you measure memory in the browser from JavaScript?

Use `performance.memory` in Chromium, which reports `usedJSHeapSize`, `totalJSHeapSize` and `jsHeapSizeLimit`. It is a non-standard API and is not available in other browsers. Use `performance.measureUserAgentSpecificMemory()` for a more complete measure where cross-origin isolation is enabled.

## 140: Why does performance.memory report less than DevTools shows?

The API reports the JavaScript heap of the page only. DevTools may show memory used by the renderer, images, and other parts of the browser process. The values are also rounded and reduced to protect against fingerprinting.

## 141: How does a leak in a Web Worker differ from one in the main thread?

A worker has its own heap and global scope, so its leaks do not show in the main page's heap snapshot. Attach DevTools to the worker from the Sources or Memory panel, and stop the worker with `worker.terminate()` when its job is done.

## 142: How do you decide between an object pool and letting the collector work?

A pool reuses objects so the collector runs less often, which helps in tight loops with high allocation rates. A pool adds complexity and can leak if objects are not returned. Measure first, and add a pool only when allocation is the real cost.

## 143: What is a tracing GC compared to reference counting for cyclic data?

Tracing collectors find unreachable cycles because they start from roots. Reference counting cannot free a cycle unless it breaks the cycle first. This is why JavaScript engines use tracing and why cycles in JavaScript are not a leak by themselves.

## 144: Is a cycle of objects a leak in JavaScript?

No. A cycle is freed when nothing reachable refers to it. It becomes a leak only if one of its objects is still reachable from a root you did not intend to keep.

## 145: How would you find a leak caused by a module-level cache in a Node.js service?

Take a heap snapshot after a load test, then look at the constructor that grows. Check the retainers. If the chain starts at a module variable, that module holds the cache. Add a size limit or expiry to that cache and test again.

## 146: How do you design a clean up path for a long-lived connection pool?

Track each connection and release it in a `finally` block or with `using`. Close idle connections after a timeout, cap the pool size, and remove the connection from the pool's list when it closes. Test by opening and closing many connections under load and checking that heap use stays flat.

## 147: What is an OOM crash loop and how do you stop it?

An OOM crash loop happens when a process restarts, reloads a large cache or backlog, and runs out of memory again. Stop the loop by limiting what the process loads at startup, or by moving the backlog to a store outside the process. Also add a restart backoff so the loop is visible.

## 148: How do you read an allocation sampling profile of a Node.js service?

Load the profile in Chrome DevTools, or convert it with a tool. Look at the top frames by self size, then at the callers. A frame that allocates a lot of live memory and sits in a hot path is the first candidate for a fix, whether it is a leak or just a large working set.

## 149: What is the risk of leaving a heap snapshot tool attached in production?

Inspector access can read and change your program's state, so an open inspector port is a security risk. Bind the inspector to localhost, use a tunnel, and turn it off after use. Never expose the `--inspect` port to a public network.

```bash
node --inspect=127.0.0.1:9229 server.js
```

## 150: How would you explain the memory model of a JavaScript app to a team?

Explain that objects live on the heap, that the collector frees what cannot be reached from roots, and that leaks come from references that stay reachable by mistake. Give them the tools: heap snapshots for what is alive, allocation profiles for where it came from, `--trace-gc` for collector behavior, and a load test that checks heap use over time.
