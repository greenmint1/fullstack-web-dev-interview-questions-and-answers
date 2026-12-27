# Node.js Diagnostics (perf_hooks, inspector, diagnostics_channel) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions on Node.js diagnostics: 50 easy, 50 moderate and 50 advanced. The answers target Node.js 24 LTS and the current docs at nodejs.org/api. Stability labels are noted where they matter, for example `node:inspector/promises` is still experimental while `node:inspector` and `node:diagnostics_channel` are stable.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What does the diagnostics area of Node.js cover?](#1-what-does-the-diagnostics-area-of-nodejs-cover)
- [2: What is the node:perf_hooks module?](#2-what-is-the-nodeperf_hooks-module)
- [3: How do you import the performance object in an ES module?](#3-how-do-you-import-the-performance-object-in-an-es-module)
- [4: What does performance.now() return?](#4-what-does-performancenow-return)
- [5: What is the difference between performance.now() and Date.now()?](#5-what-is-the-difference-between-performancenow-and-datenow)
- [6: What is a performance mark?](#6-what-is-a-performance-mark)
- [7: What is a performance measure?](#7-what-is-a-performance-measure)
- [8: How do you read recorded marks and measures?](#8-how-do-you-read-recorded-marks-and-measures)
- [9: How do you clear old marks and measures?](#9-how-do-you-clear-old-marks-and-measures)
- [10: What is PerformanceObserver?](#10-what-is-performanceobserver)
- [11: Why does an observer get entries asynchronously?](#11-why-does-an-observer-get-entries-asynchronously)
- [12: Which entry types can you observe?](#12-which-entry-types-can-you-observe)
- [13: What does performance.timerify do?](#13-what-does-performancetimerify-do)
- [14: What is event loop utilization?](#14-what-is-event-loop-utilization)
- [15: How do you call performance.eventLoopUtilization()?](#15-how-do-you-call-performanceeventlooputilization)
- [16: What is the event loop delay histogram?](#16-what-is-the-event-loop-delay-histogram)
- [17: How do you use monitorEventLoopDelay?](#17-how-do-you-use-monitoreventloopdelay)
- [18: What does the resolution option of monitorEventLoopDelay mean?](#18-what-does-the-resolution-option-of-monitoreventloopdelay-mean)
- [19: What is the node:inspector module?](#19-what-is-the-nodeinspector-module)
- [20: How do you start Node.js with the debugger enabled?](#20-how-do-you-start-nodejs-with-the-debugger-enabled)
- [21: What is the difference between --inspect and --inspect-brk?](#21-what-is-the-difference-between---inspect-and---inspect-brk)
- [22: What default port does the inspector use?](#22-what-default-port-does-the-inspector-use)
- [23: How do you open the inspector from code?](#23-how-do-you-open-the-inspector-from-code)
- [24: Should you leave the inspector open in production?](#24-should-you-leave-the-inspector-open-in-production)
- [25: What is an inspector.Session?](#25-what-is-an-inspectorsession)
- [26: How do you send a command with the callback API?](#26-how-do-you-send-a-command-with-the-callback-api)
- [27: What is node:inspector/promises?](#27-what-is-nodeinspectorpromises)
- [28: What is the Profiler domain in the inspector protocol?](#28-what-is-the-profiler-domain-in-the-inspector-protocol)
- [29: What is the HeapProfiler domain in the inspector protocol?](#29-what-is-the-heapprofiler-domain-in-the-inspector-protocol)
- [30: What is the --cpu-prof flag?](#30-what-is-the---cpu-prof-flag)
- [31: What is the --heap-prof flag?](#31-what-is-the---heap-prof-flag)
- [32: What is the default sampling interval for --cpu-prof?](#32-what-is-the-default-sampling-interval-for---cpu-prof)
- [33: What is a heap snapshot?](#33-what-is-a-heap-snapshot)
- [34: How do you write a heap snapshot from code?](#34-how-do-you-write-a-heap-snapshot-from-code)
- [35: Can you get a heap snapshot as a stream instead of a file?](#35-can-you-get-a-heap-snapshot-as-a-stream-instead-of-a-file)
- [36: What does v8.getHeapStatistics() return?](#36-what-does-v8getheapstatistics-return)
- [37: How is process.memoryUsage() different from v8.getHeapStatistics()?](#37-how-is-processmemoryusage-different-from-v8getheapstatistics)
- [38: What is process.cpuUsage() used for?](#38-what-is-processcpuusage-used-for)
- [39: What is process.report?](#39-what-is-processreport)
- [40: How do you write a diagnostic report on demand?](#40-how-do-you-write-a-diagnostic-report-on-demand)
- [41: Which signal triggers a diagnostic report by default?](#41-which-signal-triggers-a-diagnostic-report-by-default)
- [42: Which flags control diagnostic reports at startup?](#42-which-flags-control-diagnostic-reports-at-startup)
- [43: What is the diagnostic-dir flag?](#43-what-is-the-diagnostic-dir-flag)
- [44: What is the node:diagnostics_channel module?](#44-what-is-the-nodediagnostics_channel-module)
- [45: How do you create and publish to a diagnostics channel?](#45-how-do-you-create-and-publish-to-a-diagnostics-channel)
- [46: Why would you publish to a channel without anyone subscribed?](#46-why-would-you-publish-to-a-channel-without-anyone-subscribed)
- [47: What does channel.hasSubscribers tell you?](#47-what-does-channelhassubscribers-tell-you)
- [48: How do you remove a subscriber?](#48-how-do-you-remove-a-subscriber)
- [49: What is the difference between channels and event emitters?](#49-what-is-the-difference-between-channels-and-event-emitters)
- [50: What is AsyncLocalStorage in one sentence?](#50-what-is-asynclocalstorage-in-one-sentence)

### Moderate Questions (51-100)

- [51: How do you measure the duration of an async function with performance marks?](#51-how-do-you-measure-the-duration-of-an-async-function-with-performance-marks)
- [52: Why should you clear marks in a long running server?](#52-why-should-you-clear-marks-in-a-long-running-server)
- [53: How do you send performance measures to a metrics backend?](#53-how-do-you-send-performance-measures-to-a-metrics-backend)
- [54: How do you use a PerformanceObserver with the buffered option?](#54-how-do-you-use-a-performanceobserver-with-the-buffered-option)
- [55: What is the difference between entryTypes and type in observe()?](#55-what-is-the-difference-between-entrytypes-and-type-in-observe)
- [56: How do you record the time spent waiting on the event loop for a request?](#56-how-do-you-record-the-time-spent-waiting-on-the-event-loop-for-a-request)
- [57: How do you monitor event loop delay continuously in a service?](#57-how-do-you-monitor-event-loop-delay-continuously-in-a-service)
- [58: What does histogram.percentile(99) mean?](#58-what-does-histogrampercentile99-mean)
- [59: Why is event loop delay sometimes misleading on its own?](#59-why-is-event-loop-delay-sometimes-misleading-on-its-own)
- [60: How do you use the inspector to take a CPU profile from a running process?](#60-how-do-you-use-the-inspector-to-take-a-cpu-profile-from-a-running-process)
- [61: Why should you prefer the callback API over the promises API for inspector in production code?](#61-why-should-you-prefer-the-callback-api-over-the-promises-api-for-inspector-in-production-code)
- [62: How do you take a heap snapshot through the inspector protocol?](#62-how-do-you-take-a-heap-snapshot-through-the-inspector-protocol)
- [63: What is the difference between a heap snapshot and a heap sampling profile?](#63-what-is-the-difference-between-a-heap-snapshot-and-a-heap-sampling-profile)
- [64: How do you find a memory leak with two heap snapshots?](#64-how-do-you-find-a-memory-leak-with-two-heap-snapshots)
- [65: What does the --heapsnapshot-near-heap-limit flag do?](#65-what-does-the---heapsnapshot-near-heap-limit-flag-do)
- [66: What does the --heapsnapshot-signal flag do?](#66-what-does-the---heapsnapshot-signal-flag-do)
- [67: What is v8.setFlagsFromString() and why be careful with it?](#67-what-is-v8setflagsfromstring-and-why-be-careful-with-it)
- [68: What does --trace-event-categories do?](#68-what-does---trace-event-categories-do)
- [69: How do you record trace events from code?](#69-how-do-you-record-trace-events-from-code)
- [70: What tool opens trace event files?](#70-what-tool-opens-trace-event-files)
- [71: How do you publish to a diagnostics channel from a library without a dependency?](#71-how-do-you-publish-to-a-diagnostics-channel-from-a-library-without-a-dependency)
- [72: What kind of data should a diagnostics channel message contain?](#72-what-kind-of-data-should-a-diagnostics-channel-message-contain)
- [73: How do you subscribe to a channel without creating a Channel object first?](#73-how-do-you-subscribe-to-a-channel-without-creating-a-channel-object-first)
- [74: Why can subscribing to a channel after a publish miss the message?](#74-why-can-subscribing-to-a-channel-after-a-publish-miss-the-message)
- [75: What is a TracingChannel?](#75-what-is-a-tracingchannel)
- [76: How do traceSync, tracePromise and traceCallback work?](#76-how-do-tracesync-tracepromise-and-tracecallback-work)
- [77: What is the context object in tracing channel events?](#77-what-is-the-context-object-in-tracing-channel-events)
- [78: How do you subscribe to all five events of a TracingChannel?](#78-how-do-you-subscribe-to-all-five-events-of-a-tracingchannel)
- [79: What are the names of the underlying channels of a tracing channel?](#79-what-are-the-names-of-the-underlying-channels-of-a-tracing-channel)
- [80: What does tracingChannel.hasSubscribers tell you?](#80-what-does-tracingchannelhassubscribers-tell-you)
- [81: What is bindStore on a diagnostics channel?](#81-what-is-bindstore-on-a-diagnostics-channel)
- [82: How does the relation between AsyncLocalStorage and tracing channels work?](#82-how-does-the-relation-between-asynclocalstorage-and-tracing-channels-work)
- [83: What is async_hooks.createHook and why is it less common now?](#83-what-is-async_hookscreatehook-and-why-is-it-less-common-now)
- [84: What is executionAsyncId and triggerAsyncId?](#84-what-is-executionasyncid-and-triggerasyncid)
- [85: How do you keep AsyncLocalStorage data across a worker pool or a queue?](#85-how-do-you-keep-asynclocalstorage-data-across-a-worker-pool-or-a-queue)
- [86: What does AsyncLocalStorage.exit() do?](#86-what-does-asynclocalstorageexit-do)
- [87: What is the difference between run() and enterWith()?](#87-what-is-the-difference-between-run-and-enterwith)
- [88: What is process.report and when would you use it instead of a CPU profile?](#88-what-is-processreport-and-when-would-you-use-it-instead-of-a-cpu-profile)
- [89: What does a diagnostic report contain?](#89-what-does-a-diagnostic-report-contain)
- [90: Is it safe to share a diagnostic report?](#90-is-it-safe-to-share-a-diagnostic-report)
- [91: How do you trigger a diagnostic report when an uncaught exception happens?](#91-how-do-you-trigger-a-diagnostic-report-when-an-uncaught-exception-happens)
- [92: What happens to the process when it writes a diagnostic report?](#92-what-happens-to-the-process-when-it-writes-a-diagnostic-report)
- [93: How do inspector and diagnostic reports differ in what they tell you?](#93-how-do-inspector-and-diagnostic-reports-differ-in-what-they-tell-you)
- [94: How do you limit the size of CPU profiles in a long running process?](#94-how-do-you-limit-the-size-of-cpu-profiles-in-a-long-running-process)
- [95: Why does the --cpu-prof file appear only after exit?](#95-why-does-the---cpu-prof-file-appear-only-after-exit)
- [96: What does process.resourceUsage() return?](#96-what-does-processresourceusage-return)
- [97: How do you measure the cost of a function call with timerify, and what is the caveat?](#97-how-do-you-measure-the-cost-of-a-function-call-with-timerify-and-what-is-the-caveat)
- [98: What is the use of performance.nodeTiming?](#98-what-is-the-use-of-performancenodetiming)
- [99: How do you measure how long a process takes to start?](#99-how-do-you-measure-how-long-a-process-takes-to-start)
- [100: How would you choose between event loop utilization, event loop delay and CPU profiles?](#100-how-would-you-choose-between-event-loop-utilization-event-loop-delay-and-cpu-profiles)

### Advanced Questions (101-150)

- [101: How does perf_hooks timing relate to the libuv clock?](#101-how-does-perf_hooks-timing-relate-to-the-libuv-clock)
- [102: Why can a monitorEventLoopDelay histogram show zero for short runs?](#102-why-can-a-monitoreventloopdelay-histogram-show-zero-for-short-runs)
- [103: How does monitorEventLoopDelay compute its values?](#103-how-does-monitoreventloopdelay-compute-its-values)
- [104: What is the difference between event loop delay and event loop utilization in a blocked loop?](#104-what-is-the-difference-between-event-loop-delay-and-event-loop-utilization-in-a-blocked-loop)
- [105: What does eventLoopUtilization count as idle time?](#105-what-does-eventlooputilization-count-as-idle-time)
- [106: How would you use the inspector to debug a process that is already running?](#106-how-would-you-use-the-inspector-to-debug-a-process-that-is-already-running)
- [107: Why does SIGUSR1 activate the inspector?](#107-why-does-sigusr1-activate-the-inspector)
- [108: What are the security risks of the inspector?](#108-what-are-the-security-risks-of-the-inspector)
- [109: How do you make the inspector accessible from a container safely?](#109-how-do-you-make-the-inspector-accessible-from-a-container-safely)
- [110: How does the inspector protocol relate to the Chrome DevTools Protocol?](#110-how-does-the-inspector-protocol-relate-to-the-chrome-devtools-protocol)
- [111: What is the cost of having the inspector enabled but idle?](#111-what-is-the-cost-of-having-the-inspector-enabled-but-idle)
- [112: Why does pausing on a breakpoint block the whole process?](#112-why-does-pausing-on-a-breakpoint-block-the-whole-process)
- [113: How do CPU profile samples work internally?](#113-how-do-cpu-profile-samples-work-internally)
- [114: Why can a CPU profile show less total time than the wall clock time?](#114-why-can-a-cpu-profile-show-less-total-time-than-the-wall-clock-time)
- [115: How does a heap snapshot treat weak references and internal objects?](#115-how-does-a-heap-snapshot-treat-weak-references-and-internal-objects)
- [116: What is the retained size of an object in a heap snapshot?](#116-what-is-the-retained-size-of-an-object-in-a-heap-snapshot)
- [117: What is a dominator in a heap snapshot?](#117-what-is-a-dominator-in-a-heap-snapshot)
- [118: Why is the heap snapshot sometimes missing objects that you expected?](#118-why-is-the-heap-snapshot-sometimes-missing-objects-that-you-expected)
- [119: What does the --expose-gc flag do and when is it safe to use?](#119-what-does-the---expose-gc-flag-do-and-when-is-it-safe-to-use)
- [120: How do you turn a CPU profile into something actionable?](#120-how-do-you-turn-a-cpu-profile-into-something-actionable)
- [121: What is the risk of heap sampling in production?](#121-what-is-the-risk-of-heap-sampling-in-production)
- [122: How do you combine heap sampling data with heap snapshots?](#122-how-do-you-combine-heap-sampling-data-with-heap-snapshots)
- [123: How does a diagnostic report interact with a crash in a worker thread?](#123-how-does-a-diagnostic-report-interact-with-a-crash-in-a-worker-thread)
- [124: What does the report include for libuv handles and requests?](#124-what-does-the-report-include-for-libuv-handles-and-requests)
- [125: How does process.getActiveResourcesInfo() differ from a diagnostic report?](#125-how-does-processgetactiveresourcesinfo-differ-from-a-diagnostic-report)
- [126: How do you use diagnostics channels to measure database time without touching the driver?](#126-how-do-you-use-diagnostics-channels-to-measure-database-time-without-touching-the-driver)
- [127: What is the risk of monkey patching a library to add timing?](#127-what-is-the-risk-of-monkey-patching-a-library-to-add-timing)
- [128: How do diagnostics channels behave under heavy load?](#128-how-do-diagnostics-channels-behave-under-heavy-load)
- [129: Can a subscriber throw an error that breaks the publisher?](#129-can-a-subscriber-throw-an-error-that-breaks-the-publisher)
- [130: How do tracing channel error events work with a promise that rejects?](#130-how-do-tracing-channel-error-events-work-with-a-promise-that-rejects)
- [131: Why are asyncStart and asyncEnd separate from start and end for a promise?](#131-why-are-asyncstart-and-asyncend-separate-from-start-and-end-for-a-promise)
- [132: How does TracingChannel handle callbacks with multiple arguments?](#132-how-does-tracingchannel-handle-callbacks-with-multiple-arguments)
- [133: What is the design goal behind the TracingChannel API?](#133-what-is-the-design-goal-behind-the-tracingchannel-api)
- [134: How does AsyncLocalStorage propagate through promises and timers?](#134-how-does-asynclocalstorage-propagate-through-promises-and-timers)
- [135: What breaks AsyncLocalStorage propagation?](#135-what-breaks-asynclocalstorage-propagation)
- [136: How do you test code that relies on AsyncLocalStorage?](#136-how-do-you-test-code-that-relies-on-asynclocalstorage)
- [137: What does the performance of AsyncLocalStorage look like in a hot path?](#137-what-does-the-performance-of-asynclocalstorage-look-like-in-a-hot-path)
- [138: How do trace events differ from perf_hooks measures?](#138-how-do-trace-events-differ-from-perf_hooks-measures)
- [139: How do you avoid the trace file growing without bound?](#139-how-do-you-avoid-the-trace-file-growing-without-bound)
- [140: What is the value of the process.hrtime.bigint() function for diagnostics?](#140-what-is-the-value-of-the-processhrtimebigint-function-for-diagnostics)
- [141: How do you check whether a diagnostic feature is available in your runtime?](#141-how-do-you-check-whether-a-diagnostic-feature-is-available-in-your-runtime)
- [142: How would you design a production profiling endpoint safely?](#142-how-would-you-design-a-production-profiling-endpoint-safely)
- [143: How do you handle profile files in a container that restarts often?](#143-how-do-you-handle-profile-files-in-a-container-that-restarts-often)
- [144: What is the danger of writing a heap snapshot in a request handler?](#144-what-is-the-danger-of-writing-a-heap-snapshot-in-a-request-handler)
- [145: How do you find where event loop blocking starts in a large codebase?](#145-how-do-you-find-where-event-loop-blocking-starts-in-a-large-codebase)
- [146: What is the difference between a diagnostics channel subscriber and an async hook for measuring latency?](#146-what-is-the-difference-between-a-diagnostics-channel-subscriber-and-an-async-hook-for-measuring-latency)
- [147: How do you keep diagnostic instrumentation from changing the results you measure?](#147-how-do-you-keep-diagnostic-instrumentation-from-changing-the-results-you-measure)
- [148: How would you diagnose a process whose memory grows only under load?](#148-how-would-you-diagnose-a-process-whose-memory-grows-only-under-load)
- [149: What does it mean when the heap is flat but RSS keeps growing?](#149-what-does-it-mean-when-the-heap-is-flat-but-rss-keeps-growing)
- [150: Walk through a production incident where requests slow down, and name the diagnostics you would use in order.](#150-walk-through-a-production-incident-where-requests-slow-down-and-name-the-diagnostics-you-would-use-in-order)

---

# Easy Questions (1-50)

## 1: What does the diagnostics area of Node.js cover?

It covers the built-in tools for looking at a running Node.js process: timing and performance data (`node:perf_hooks`), the debugger and profiler protocol (`node:inspector`), named message channels that libraries can publish to (`node:diagnostics_channel`), CPU and heap profiles, heap snapshots, diagnostic reports and trace events. Most of these need no extra packages.

## 2: What is the node:perf_hooks module?

It is the module that gives you high resolution timing and performance measurement APIs. It provides `performance.now()`, marks and measures, `PerformanceObserver`, event loop utilization and event loop delay histograms. The module is stable in the current docs.

## 3: How do you import the performance object in an ES module?

```js
import { performance } from "node:perf_hooks";

const start = performance.now();
// work here
const elapsed = performance.now() - start;
console.log(`took ${elapsed.toFixed(2)} ms`);
```

The global `performance` object also exists in Node.js, but importing it from `node:perf_hooks` makes the dependency explicit.

## 4: What does performance.now() return?

It returns a floating point number of milliseconds measured from `performance.timeOrigin`, which is roughly the time the current process started. The value is monotonic, so it does not jump when the system clock changes. Use it for measuring durations, not for wall clock dates.

## 5: What is the difference between performance.now() and Date.now()?

`Date.now()` returns the wall clock time as milliseconds since the Unix epoch, and it can jump if the system clock is adjusted. `performance.now()` is monotonic and has sub-millisecond precision. For timing code, use `performance.now()`.

## 6: What is a performance mark?

A mark is a named timestamp. You create one with `performance.mark(name)` and can attach extra data through the `detail` option. Marks are the building blocks for measures.

```js
import { performance } from "node:perf_hooks";

performance.mark("db-start");
await loadRows();
performance.mark("db-end");
performance.measure("db-query", "db-start", "db-end");
```

## 7: What is a performance measure?

A measure is the duration between two marks, or between a mark and the current time if you omit the end. You create it with `performance.measure(name, startMark, endMark)`. The call returns a `PerformanceMeasure` entry whose `duration` field holds the elapsed milliseconds.

## 8: How do you read recorded marks and measures?

Use `performance.getEntries()` to get all entries, or filter them with `performance.getEntriesByName(name, type)` and `performance.getEntriesByType(type)`. Each entry has `name`, `entryType`, `startTime` and `duration`.

## 9: How do you clear old marks and measures?

Call `performance.clearMarks([name])` and `performance.clearMeasures([name])`. Without an argument they remove all entries of that type. Clearing is important in long running servers, because entries stay in memory until you remove them.

## 10: What is PerformanceObserver?

It is a callback based observer that gets notified when new performance entries are recorded. You pass a callback and then call `observe()` with the entry types you want.

```js
import { PerformanceObserver, performance } from "node:perf_hooks";

const obs = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(entry.name, entry.duration);
  }
});
obs.observe({ entryTypes: ["measure"] });

performance.measure("demo");
```

## 11: Why does an observer get entries asynchronously?

Observer callbacks run on a later tick, in batches, so the code that records the entry does not pay the cost of your callback. Because of this, entries can be a little late, but they are not lost.

## 12: Which entry types can you observe?

Common types include `mark`, `measure`, `function`, `gc`, `http`, `net`, `dns` and `resource` depending on the Node.js version. You request them in `observe({ entryTypes: [...] })`. Check the current docs for the full list in your version.

## 13: What does performance.timerify do?

It wraps a function so that each call emits a `function` performance entry with its duration. The wrapper keeps the original arguments and return value.

```js
import { performance, PerformanceObserver } from "node:perf_hooks";

function parse(text) {
  return JSON.parse(text);
}
const timedParse = performance.timerify(parse);

new PerformanceObserver((list) => {
  console.log(list.getEntries()[0].duration);
}).observe({ entryTypes: ["function"] });

timedParse('{"ok":true}');
```

## 14: What is event loop utilization?

It is the share of time the event loop spent doing work compared with waiting for I/O. A value near 1 means the loop is nearly always busy, which points to CPU pressure. You get it from `performance.eventLoopUtilization()`.

## 15: How do you call performance.eventLoopUtilization()?

Call it with no arguments to get the value since process start, or take a snapshot and pass it later to get the difference.

```js
import { performance } from "node:perf_hooks";

const before = performance.eventLoopUtilization();
// do work
const delta = performance.eventLoopUtilization(before);
console.log(delta.utilization); // 0 to 1
```

The result has `idle`, `active` and `utilization` fields.

## 16: What is the event loop delay histogram?

It is a histogram of how late timers fire compared with when they were due. A large delay means something is blocking the loop. You create it with `monitorEventLoopDelay()` from `node:perf_hooks`.

## 17: How do you use monitorEventLoopDelay?

```js
import { monitorEventLoopDelay } from "node:perf_hooks";

const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();

setTimeout(() => {
  h.disable();
  console.log("p99 ms:", h.percentile(99) / 1e6);
}, 5000);
```

Values in the histogram are in nanoseconds, so divide by `1e6` to get milliseconds.

## 18: What does the resolution option of monitorEventLoopDelay mean?

It is the sampling interval in milliseconds. A smaller value gives finer data but adds a little overhead. The default is 10 milliseconds.

## 19: What is the node:inspector module?

It is the programmatic interface to the V8 Inspector, the same protocol that Chrome DevTools uses. You can use it to open a debugging port, connect a session and send protocol commands such as profiling or heap snapshots. The `node:inspector` module is stable.

## 20: How do you start Node.js with the debugger enabled?

Run the script with `--inspect`. Node prints a WebSocket URL such as `ws://127.0.0.1:9229/...`, and you can open `chrome://inspect` in Chrome or attach from VS Code. Use `--inspect-brk` if you want execution to pause on the first line.

## 21: What is the difference between --inspect and --inspect-brk?

`--inspect` starts the debugger and lets the program run right away. `--inspect-brk` starts the debugger and pauses before the first line of user code until a debugger attaches and resumes execution.

## 22: What default port does the inspector use?

The default is 9229. You can change it with `--inspect-port=<port>` or by passing a port to `inspector.open()`.

## 23: How do you open the inspector from code?

Call `inspector.open()`. It accepts an optional port, host and a `wait` boolean. The call returns a disposable object that closes the inspector when it is disposed.

```js
import inspector from "node:inspector";

inspector.open(9230, "127.0.0.1", false);
console.log(inspector.url()); // ws://127.0.0.1:9230/...
```

## 24: Should you leave the inspector open in production?

No. The inspector gives full control of the process to anyone who can reach the port, including arbitrary code execution. Bind it to localhost, use a firewall, or only enable it when you need it.

## 25: What is an inspector.Session?

It is a connection between your code and the inspector. You create one with `new inspector.Session()`, call `connect()`, and then send commands with `post(method, params, callback)`.

## 26: How do you send a command with the callback API?

```js
import inspector from "node:inspector";

const session = new inspector.Session();
session.connect();
session.post("Runtime.evaluate", { expression: "2 + 2" }, (err, res) => {
  if (err) throw err;
  console.log(res.result.value); // 4
});
```

Always call `session.disconnect()` when you finish.

## 27: What is node:inspector/promises?

It is a version of the inspector API that returns promises, so you can use `await session.post(...)`. It is still experimental in the current docs, so expect the API surface to change in the future.

```js
import { Session } from "node:inspector/promises";

const session = new Session();
session.connect();
const { result } = await session.post("Runtime.evaluate", {
  expression: "1 + 1",
});
console.log(result.value);
session.disconnect();
```

## 28: What is the Profiler domain in the inspector protocol?

It is a set of protocol commands that start, stop and collect CPU profiles. You enable it with `Profiler.enable`, then call `Profiler.start` and `Profiler.stop`. The stop call returns the profile data.

## 29: What is the HeapProfiler domain in the inspector protocol?

It is a set of protocol commands for memory work. `HeapProfiler.takeHeapSnapshot` streams a heap snapshot as chunks, and `HeapProfiler.startSampling` and `HeapProfiler.stopSampling` record sampled allocations.

## 30: What is the --cpu-prof flag?

It writes a CPU profile when the process exits. The output is a `.cpuprofile` file that you can open in Chrome DevTools or other profile viewers. Use `--cpu-prof-dir`, `--cpu-prof-name` and `--cpu-prof-interval` to control where the file goes, what it is called and how often samples are taken.

```bash
node --cpu-prof --cpu-prof-dir=./profiles app.js
```

## 31: What is the --heap-prof flag?

It writes a sampling heap profile when the process exits. It records where allocations happen, which helps find memory that is allocated but never freed. Use `--heap-prof-dir`, `--heap-prof-name` and `--heap-prof-interval` to configure it.

## 32: What is the default sampling interval for --cpu-prof?

The default is 1000 microseconds, so 1 millisecond. A smaller interval gives more detail with more overhead.

## 33: What is a heap snapshot?

It is a picture of every object in the V8 heap at one moment, including what references what. You compare two snapshots taken at different times to see which objects keep growing. Chrome DevTools shows snapshots in the Memory tab.

## 34: How do you write a heap snapshot from code?

Use `v8.writeHeapSnapshot()` from `node:v8`. It writes a `.heapsnapshot` file and returns the file name.

```js
import { writeHeapSnapshot } from "node:v8";

const file = writeHeapSnapshot();
console.log("snapshot written to", file);
```

Writing a snapshot pauses the process while the data is collected, so do it on purpose.

## 35: Can you get a heap snapshot as a stream instead of a file?

Yes. `v8.getHeapSnapshot()` returns a readable stream of snapshot data, so you can pipe it to an upload target without writing to disk first.

## 36: What does v8.getHeapStatistics() return?

It returns an object with numbers such as `total_heap_size`, `used_heap_size`, `heap_size_limit` and `malloced_memory`. These help you see how close the process is to its memory limit.

## 37: How is process.memoryUsage() different from v8.getHeapStatistics()?

`process.memoryUsage()` reports process level numbers such as `rss`, `heapTotal`, `heapUsed` and `external`. `v8.getHeapStatistics()` gives more detail about the V8 heap itself. Use both when you investigate memory.

## 38: What is process.cpuUsage() used for?

It returns the user and system CPU time the process has used, in microseconds. Pass the previous value to get the difference, which is a simple way to measure CPU time for a block of code.

## 39: What is process.report?

It is the diagnostic report feature. A report is a JSON document with the process state, including the JavaScript stack, native stack, heap and libuv handles, operating system details and environment. The API is stable in the current docs.

## 40: How do you write a diagnostic report on demand?

Call `process.report.writeReport()`. It writes a JSON file to the report directory and returns the file name. You can also call `process.report.getReport()` to get the same data as a JavaScript object.

## 41: Which signal triggers a diagnostic report by default?

When `reportOnSignal` is enabled, the default signal is `SIGUSR2`. You can change it with `process.report.signal` or the `--report-signal` flag. The option is not supported on Windows.

## 42: Which flags control diagnostic reports at startup?

Common ones are `--report-on-fatalerror` for out of memory and other fatal errors, `--report-uncaught-exception` for uncaught exceptions, `--report-on-signal` for a signal, `--report-directory` and `--report-filename`. They are all off or default to the current directory unless you set them.

## 43: What is the diagnostic-dir flag?

It sets a base directory for diagnostic output, including reports and profiles, when you do not set a more specific directory. It helps keep all diagnostic files in one place.

## 44: What is the node:diagnostics_channel module?

It is a publish and subscribe system for diagnostic events inside Node.js and inside libraries. A publisher sends messages to a named channel, and any number of subscribers can listen. The module is stable.

## 45: How do you create and publish to a diagnostics channel?

```js
import diagnosticsChannel from "node:diagnostics_channel";

const ch = diagnosticsChannel.channel("my-lib:query");

ch.subscribe((message, name) => {
  console.log(name, message.sql);
});

ch.publish({ sql: "select 1" });
```

## 46: Why would you publish to a channel without anyone subscribed?

Publishing with no subscribers costs almost nothing. Libraries can publish events all the time, and users who care can subscribe. Check `channel.hasSubscribers` first if building the message is expensive.

## 47: What does channel.hasSubscribers tell you?

It is a boolean that tells you whether at least one subscriber is listening. Use it to skip creating a large payload when nobody is interested.

## 48: How do you remove a subscriber?

Call `channel.unsubscribe(fn)` with the same function you passed to `subscribe`. It returns `true` if the function was removed and `false` if it was not found.

## 49: What is the difference between channels and event emitters?

Channels are global by name, so any module can publish or subscribe without passing an object around. They are meant for diagnostics and instrumentation. An event emitter is an object you hold a reference to, and it is meant for application events.

## 50: What is AsyncLocalStorage in one sentence?

It is a store that keeps a value attached to one asynchronous chain, so you can read request scoped data like a request id from any code that runs as part of that request, without passing it as an argument.

```js
import { AsyncLocalStorage } from "node:async_hooks";

const als = new AsyncLocalStorage();

als.run({ requestId: "r-1" }, () => {
  setTimeout(() => console.log(als.getStore().requestId), 10); // r-1
});
```

# Moderate Questions (51-100)

## 51: How do you measure the duration of an async function with performance marks?

Mark before and after the awaited work, then call `measure`. Use a unique mark name per call when calls can overlap, or the marks will collide.

```js
import { performance } from "node:perf_hooks";

export async function timed(name, fn) {
  const start = `${name}:start:${crypto.randomUUID()}`;
  const end = `${name}:end:${crypto.randomUUID()}`;
  performance.mark(start);
  try {
    return await fn();
  } finally {
    performance.mark(end);
    performance.measure(name, start, end);
  }
}
```

## 52: Why should you clear marks in a long running server?

Each mark and measure is stored in memory until it is cleared. A server that creates them on every request will slowly grow in memory. Either clear them after you read them, or use a `PerformanceObserver` that reads entries and then calls `clearMarks` and `clearMeasures`.

## 53: How do you send performance measures to a metrics backend?

Create a `PerformanceObserver` for the `measure` type, read each entry in the callback, and push `entry.name` and `entry.duration` to your metrics client. Keep the callback quick, because it runs on the event loop.

## 54: How do you use a PerformanceObserver with the buffered option?

Pass `buffered: true` in `observe()` to get entries that were recorded before the observer was created. Without it, you only get entries recorded after `observe()` runs.

## 55: What is the difference between entryTypes and type in observe()?

`entryTypes` takes an array and can observe several types at once. `type` takes a single type name. The two options cannot be combined in the same call.

## 56: How do you record the time spent waiting on the event loop for a request?

Start a `performance.now()` timer when the request arrives, and measure again when the response finishes. Compare that with event loop delay data from `monitorEventLoopDelay` for the same window. If the request time grows while the handler itself stays fast, the loop is the likely cause.

## 57: How do you monitor event loop delay continuously in a service?

Create one histogram at startup, enable it, and read percentiles on a timer, for example every 30 seconds. Send `p50`, `p99` and `max` to your metrics system, then call `reset()` so each window has its own numbers.

```js
import { monitorEventLoopDelay } from "node:perf_hooks";

const hist = monitorEventLoopDelay({ resolution: 20 });
hist.enable();

setInterval(() => {
  console.log({
    p99Ms: hist.percentile(99) / 1e6,
    maxMs: hist.max / 1e6,
  });
  hist.reset();
}, 30_000).unref();
```

## 58: What does histogram.percentile(99) mean?

It is the value below which 99 percent of the samples fall. For event loop delay, a p99 of 50 ms means that one sample in a hundred waited 50 ms or more past its due time.

## 59: Why is event loop delay sometimes misleading on its own?

Event loop delay only shows the loop was late. It does not say which code blocked it. Pair it with CPU profiles or with event loop utilization to narrow down the cause.

## 60: How do you use the inspector to take a CPU profile from a running process?

Use `Profiler.enable`, `Profiler.start`, wait for the work to happen, then call `Profiler.stop`. The stop call returns the profile object, which you can save as a `.cpuprofile` file.

```js
import { Session } from "node:inspector/promises";
import { writeFile } from "node:fs/promises";

const session = new Session();
session.connect();
await session.post("Profiler.enable");
await session.post("Profiler.start");

await new Promise((r) => setTimeout(r, 5000));

const { profile } = await session.post("Profiler.stop");
await writeFile("run.cpuprofile", JSON.stringify(profile));
session.disconnect();
```

## 61: Why should you prefer the callback API over the promises API for inspector in production code?

The promises API in `node:inspector/promises` is experimental in the current docs. The callback API in `node:inspector` is stable. If your code must not change behavior between releases, use the callback API, or wrap it in a small module so you can switch later.

## 62: How do you take a heap snapshot through the inspector protocol?

Enable `HeapProfiler`, listen for `HeapProfiler.addHeapSnapshotChunk` events, call `HeapProfiler.takeHeapSnapshot`, and join the chunks. This is the same flow Chrome uses, and it lets you save the snapshot to a file from inside the process.

## 63: What is the difference between a heap snapshot and a heap sampling profile?

A heap snapshot is a full copy of the heap at one point in time, so it can be large and slow. A sampling profile records allocation sites at a low cost during a period of time. Use sampling to find where memory is allocated, and snapshots to find what is still retained.

## 64: How do you find a memory leak with two heap snapshots?

Take a snapshot after startup and warm up, run the suspected workload many times, force garbage collection if you can, then take a second snapshot. Compare them in Chrome DevTools using the "Comparison" view and look for constructors whose count grows between the two.

## 65: What does the --heapsnapshot-near-heap-limit flag do?

It writes a heap snapshot automatically when the heap gets close to its limit. It helps you capture the state just before an out of memory crash. Use it together with `--heapsnapshot-signal` if you also want snapshots on demand.

## 66: What does the --heapsnapshot-signal flag do?

It takes a heap snapshot when the process receives a given signal. For example, `node --heapsnapshot-signal=SIGUSR2 app.js` lets you run `kill -USR2 <pid>` to get a snapshot of a live process.

## 67: What is v8.setFlagsFromString() and why be careful with it?

It changes V8 flags while the process is running. It is useful for experiments, but flags can change behavior in ways that are hard to predict, and some flags only take effect at startup. Prefer command line flags in production.

## 68: What does --trace-event-categories do?

It sets which trace event categories Node.js records when tracing is enabled. Categories such as `node.perf`, `node.async_hooks` and `v8` control what is captured, so a narrow list keeps the output small.

## 69: How do you record trace events from code?

Use `createTracing` from `node:trace_events`. You pass a list of categories, call `enable()` to start recording, and `disable()` to stop. The output is written as a JSON file that you can open in Chrome's trace viewer.

```js
import { createTracing } from "node:trace_events";

const tracing = createTracing({ categories: ["node.perf", "v8"] });
tracing.enable();
// code to trace
tracing.disable();
```

## 70: What tool opens trace event files?

Chrome's `chrome://tracing` page and the Perfetto UI at ui.perfetto.dev both open the JSON trace files Node.js writes. Load the file and look at the timeline for slow spans.

## 71: How do you publish to a diagnostics channel from a library without a dependency?

Use `node:diagnostics_channel`, which is part of Node.js, so there is no extra package. Give the channel a clear name with a namespace, like `my-lib:request`, so it does not clash with other libraries.

## 72: What kind of data should a diagnostics channel message contain?

Plain objects with simple fields, such as a SQL string, a host name or a duration, work best. Do not include secrets or big objects that a subscriber may keep in memory. Think of the message as a log record that other tools may read.

## 73: How do you subscribe to a channel without creating a Channel object first?

Use `diagnosticsChannel.subscribe(name, fn)`. It creates the channel if needed. There are matching `diagnosticsChannel.unsubscribe(name, fn)` and `diagnosticsChannel.hasSubscribers(name)` helpers.

## 74: Why can subscribing to a channel after a publish miss the message?

Channels do not keep past messages. Only subscribers present at publish time receive the message. If you need history, your subscriber must store it itself.

## 75: What is a TracingChannel?

It is a group of five related channels that wrap an operation: `start`, `end`, `asyncStart`, `asyncEnd` and `error`. You create one with `diagnosticsChannel.tracingChannel(name)`. It gives you a standard way to publish the life cycle of a function call.

## 76: How do traceSync, tracePromise and traceCallback work?

They run a function and publish the matching events around it. `traceSync` covers a synchronous function, `tracePromise` covers a function that returns a promise, and `traceCallback` covers a function that takes a Node.js style callback. Each one returns the result of the wrapped function.

```js
import diagnosticsChannel from "node:diagnostics_channel";

const tc = diagnosticsChannel.tracingChannel("my-lib:fetchUser");

export function fetchUser(id) {
  return tc.tracePromise(async (userId) => db.findUser(userId), { userId: id });
}
```

## 77: What is the context object in tracing channel events?

It is a plain object you pass to a trace method. Subscribers receive the same object in each event, so `start` can add fields that `end` and `error` can read. It is a good place to store a start time or a request id.

## 78: How do you subscribe to all five events of a TracingChannel?

Call `tc.subscribe({ start, end, asyncStart, asyncEnd, error })` with an object of handler functions. Any handler you leave out is simply not called.

```js
tc.subscribe({
  start(ctx) {
    ctx.startedAt = performance.now();
  },
  end(ctx) {
    console.log("sync done", ctx.result);
  },
  asyncEnd(ctx) {
    console.log("async took", performance.now() - ctx.startedAt);
  },
  error(ctx) {
    console.error(ctx.error);
  },
});
```

## 79: What are the names of the underlying channels of a tracing channel?

Each event is its own channel named `tracing:<name>:<event>`, where event is one of `start`, `end`, `asyncStart`, `asyncEnd` or `error`. You can subscribe to these channels directly, but using the `TracingChannel` object is simpler.

## 80: What does tracingChannel.hasSubscribers tell you?

It is true when any of the five event channels has a subscriber. Libraries can check it before building the context object, so an untraced call adds almost no cost.

## 81: What is bindStore on a diagnostics channel?

It connects a channel to an `AsyncLocalStorage` instance. Each message published to the channel gets transformed into a store value that is then available through `getStore()`. The API is experimental in the current docs.

## 82: How does the relation between AsyncLocalStorage and tracing channels work?

Tracing channels describe what happens. AsyncLocalStorage keeps a value along the async chain. Together they let a subscriber attach a request id or trace id to the context of an operation that happens far away in the call stack.

## 83: What is async_hooks.createHook and why is it less common now?

It registers callbacks for the life cycle of async resources, like promises and timers. It has a cost on every async operation and is harder to use correctly than `AsyncLocalStorage`. For new code, prefer `AsyncLocalStorage`, and use diagnostics channels for instrumentation.

## 84: What is executionAsyncId and triggerAsyncId?

They are numeric ids that identify the current async resource and the one that caused it. They come from `node:async_hooks`. They are mostly useful to library authors, and most application code does not need them.

## 85: How do you keep AsyncLocalStorage data across a worker pool or a queue?

The store follows the async chain, not the process. If the work moves to another queue, you must capture the store and restore it when the job runs. `AsyncLocalStorage.snapshot()` returns a function that runs a callback in the store context active at the time of the call.

## 86: What does AsyncLocalStorage.exit() do?

It runs a function outside the current store, so `getStore()` returns `undefined` inside it. It is useful when you start background work that should not inherit the request context.

## 87: What is the difference between run() and enterWith()?

`run(store, fn)` sets the store only for the duration of `fn` and any async work it starts. `enterWith(store)` sets it for the rest of the current synchronous execution and the async work it starts afterward. `run()` is safer because it does not leak into unrelated code.

## 88: What is process.report and when would you use it instead of a CPU profile?

Use a report when something has already gone wrong and you need the state at that moment, such as a hung process or a crash. A CPU profile needs you to start it in advance and only covers the time it ran.

## 89: What does a diagnostic report contain?

It includes the Node.js and V8 version, the operating system, the command line, the JavaScript stack, the native stack, heap statistics, libuv handles and requests, and environment variables. You can exclude network interfaces with `excludeNetwork`.

## 90: Is it safe to share a diagnostic report?

Be careful. Reports include environment variables and command line arguments, which can contain tokens or passwords. Remove those fields or keep reports inside your private storage before you share them.

## 91: How do you trigger a diagnostic report when an uncaught exception happens?

Start Node.js with `--report-uncaught-exception`, or set `process.report.reportOnUncaughtException = true` at startup. The report is written when the exception is not caught, which helps you understand the state before the process exits.

## 92: What happens to the process when it writes a diagnostic report?

Writing a report takes time and blocks the thread that creates it, so it is not free. Use it for debugging and for fatal cases, not for every request.

## 93: How do inspector and diagnostic reports differ in what they tell you?

The inspector gives you a live view that you control, with breakpoints, stepping and profile commands. A diagnostic report is a snapshot of the process state written to a file, with no live connection. Use the inspector in development and reports for post mortem analysis.

## 94: How do you limit the size of CPU profiles in a long running process?

You can start the profiler only for a short window through `Profiler.start` and `Profiler.stop`. Use a larger `--cpu-prof-interval` to take fewer samples, which produces a smaller file.

## 95: Why does the --cpu-prof file appear only after exit?

The `--cpu-prof` flag writes the profile when the process exits normally. If the process is killed with a signal that skips the exit path, the file may be missing. For a live process, use the inspector profiler commands instead.

## 96: What does process.resourceUsage() return?

It returns resource counters such as user and system CPU time, max resident set size, page faults, and voluntary and involuntary context switches. It helps you see how a process used the operating system, not just the JavaScript heap.

## 97: How do you measure the cost of a function call with timerify, and what is the caveat?

Wrap the function with `performance.timerify`, then observe `function` entries. The caveat is that the wrapper adds overhead to each call, so avoid timerifying very hot, tiny functions in production.

## 98: What is the use of performance.nodeTiming?

It gives timing marks for Node.js startup stages, such as when the bootstrap began and when the loop started. It helps you see where startup time goes before your own code runs.

## 99: How do you measure how long a process takes to start?

Read `performance.nodeTiming` values, or use `performance.now()` relative to `performance.timeOrigin` at the first line of your entry file. Compare with `process.uptime()` to confirm the numbers.

## 100: How would you choose between event loop utilization, event loop delay and CPU profiles?

Start with event loop utilization to see whether the loop is busy. If it is, use event loop delay to see how often and how long requests wait. Then take a CPU profile to find the code using the time. Each tool answers a different question, so use them in that order.

# Advanced Questions (101-150)

## 101: How does perf_hooks timing relate to the libuv clock?

Node.js reads a monotonic high resolution clock, based on the OS clock source (for example `clock_gettime` with a monotonic clock on Linux and `mach_absolute_time` on macOS), and reports values relative to `timeOrigin`. Because it is monotonic, subtracting two readings is safe even across system clock changes. The values are not synchronized with wall clock time across machines.

## 102: Why can a monitorEventLoopDelay histogram show zero for short runs?

The histogram needs timer ticks to fire. If you enable it and read it before the first few ticks happen, or if the process is idle, there are few or no samples. Check `count` on the histogram before reading percentiles.

## 103: How does monitorEventLoopDelay compute its values?

It schedules an internal timer at the given resolution and records how late each tick fires compared with when it was scheduled. The values are stored in a high dynamic range histogram, so percentiles are approximate but fast to read.

## 104: What is the difference between event loop delay and event loop utilization in a blocked loop?

If one long synchronous task blocks the loop, delay shows a large spike, but utilization is near 1 only while the task runs. Utilization is an average over the window you choose, so a short spike can disappear in a long window. Track both, using short windows when you need to see spikes.

## 105: What does eventLoopUtilization count as idle time?

The idle time is the time the loop spends blocked in the poll phase waiting for I/O or timers with nothing else to run. Time running JavaScript and time in native callbacks counts as active. This is why a process waiting on the network has low utilization even though it is busy from the user's view.

## 106: How would you use the inspector to debug a process that is already running?

Send `SIGUSR1` to activate the inspector on the default port, or call `inspector.open()` from a code path you control. Connect with Chrome DevTools or a protocol client. Keep the port closed to outsiders, because the protocol can run arbitrary code.

## 107: Why does SIGUSR1 activate the inspector?

Node.js uses `SIGUSR1` as the signal to start the inspector on a running process. This lets you enable debugging on a live process that was started without `--inspect`. On Windows, use `inspector.open()` instead.

## 108: What are the security risks of the inspector?

Anyone who can connect to the port can read memory, evaluate code and change the program's behavior. The default host is `127.0.0.1`, which blocks remote access, but port forwarding or a binding to `0.0.0.0` exposes it. Treat the port as a remote shell.

## 109: How do you make the inspector accessible from a container safely?

Bind to a fixed internal address, publish the port only to a trusted network, and add authentication at the network layer, such as a VPN or an SSH tunnel. Do not publish the debug port on a public interface.

## 110: How does the inspector protocol relate to the Chrome DevTools Protocol?

The V8 Inspector speaks a JSON based protocol that is the same family as the Chrome DevTools Protocol. Commands look like `Domain.method`, for example `Runtime.evaluate` or `HeapProfiler.takeHeapSnapshot`. Tools such as Chrome DevTools, VS Code and many libraries use the same messages.

## 111: What is the cost of having the inspector enabled but idle?

It is low but not zero. The inspector runs a second thread for the WebSocket server and may check for connections. The main cost is the risk exposure, so the operational advice is to enable it only when needed.

## 112: Why does pausing on a breakpoint block the whole process?

The debugger pauses the JavaScript thread that owns the breakpoint. Timers, I/O callbacks and every other request queued on that thread wait until you resume. For production debugging, use logpoints, snapshots or profiles instead of breakpoints.

## 113: How do CPU profile samples work internally?

V8 stops the JavaScript thread at fixed intervals and records the current stack. Each sample is a stack trace with a timestamp. The profile tree groups samples by stack, so the self time and total time of each function are estimates based on sample counts.

## 114: Why can a CPU profile show less total time than the wall clock time?

Samples are taken only while JavaScript runs in the profiled thread. Idle time while waiting for I/O, time in the garbage collector on other threads, and time spent in native work that V8 cannot sample may not appear as JavaScript frames.

## 115: How does a heap snapshot treat weak references and internal objects?

It includes the objects that are reachable from the roots at the moment the snapshot is taken. Weak references do not keep their targets alive, so the target can be gone from the snapshot. Internal V8 objects appear too, which is why snapshots can look noisy.

## 116: What is the retained size of an object in a heap snapshot?

It is the memory that would be freed if the object were removed, including objects that only it references. The shallow size is just the object itself. Retained size is the number that matters when hunting leaks.

## 117: What is a dominator in a heap snapshot?

An object A dominates B if every path from the roots to B goes through A. The dominator tree groups objects by their owner, so you can see which large structure keeps a group of objects alive.

## 118: Why is the heap snapshot sometimes missing objects that you expected?

The snapshot only includes objects that are still alive when it is taken. Objects waiting for garbage collection are included only if they are still reachable. Run a full garbage collection before the snapshot to remove the noise. Use `--expose-gc` and call `global.gc()` in test code.

## 119: What does the --expose-gc flag do and when is it safe to use?

It exposes `global.gc()` so you can force a full collection. It is useful in tests and in diagnostics code, but calling it often in production harms throughput. Use it to make measurements repeatable.

## 120: How do you turn a CPU profile into something actionable?

Load it in Chrome DevTools, sort by self time, and find the top functions. Then open the bottom up or call tree view and follow the callers to the code you own. Ignore framework frames unless they are the only source of the cost.

## 121: What is the risk of heap sampling in production?

Sampling is cheap, but it still adds allocation bookkeeping, and the profile file is held in memory until the process writes it. Use a larger interval and a short window in production so the overhead stays small.

## 122: How do you combine heap sampling data with heap snapshots?

Use the sampling profile to find the allocation site that grows, then take snapshots before and after a known workload to confirm the objects are retained. Sampling tells you where memory comes from, and snapshots tell you what keeps it alive.

## 123: How does a diagnostic report interact with a crash in a worker thread?

Reports describe the process, and the process report option applies to the main thread state. A worker thread's stack may not be the focus of the report. For a crash in a worker, consider reporting from the worker side or using the inspector attached to that worker.

## 124: What does the report include for libuv handles and requests?

It lists active handles, such as sockets, timers and file handles, and pending requests, with their types and counts. This is useful for finding leaks like sockets that are never closed or timers that keep the process alive.

## 125: How does process.getActiveResourcesInfo() differ from a diagnostic report?

It returns an array of names for the active handles and requests, such as `TCPSocketWrap` or `Timeout`, in a live call. It is cheap and useful in tests to check that a process can exit. A diagnostic report contains much more state and is meant for post mortem work.

## 126: How do you use diagnostics channels to measure database time without touching the driver?

If the database library publishes to a channel, subscribe to it and measure from start to end using the context object. If it does not, wrap the client call with a `TracingChannel` in your own code, which keeps the measurement in one place and does not patch the driver internals.

## 127: What is the risk of monkey patching a library to add timing?

Patching changes the library object for everyone who uses it, makes upgrades harder, and can break when internal names change. Diagnostics channels avoid this when the library publishes events, because you only add a subscriber.

## 128: How do diagnostics channels behave under heavy load?

A publish with no subscriber is almost free. With subscribers, each publish calls each function synchronously, so a slow subscriber slows the publisher. Keep subscriber functions tiny, and push heavy work to a queue.

## 129: Can a subscriber throw an error that breaks the publisher?

Errors in subscribers are reported as uncaught exceptions on the process, so they can crash the process if not handled. Wrap subscriber logic in try and catch when the subscriber is not fully under your control.

## 130: How do tracing channel error events work with a promise that rejects?

When the wrapped promise rejects, `tracePromise` publishes to the `error` channel with the error in the context, then publishes `asyncEnd`. The rejection still reaches the caller, so instrumentation does not change behavior.

## 131: Why are asyncStart and asyncEnd separate from start and end for a promise?

`start` and `end` mark the synchronous part, which is when the function is called and when it returns the promise. `asyncStart` and `asyncEnd` mark the time the promise actually runs its callbacks. A slow promise shows a short sync part and a long async part.

## 132: How does TracingChannel handle callbacks with multiple arguments?

`traceCallback` takes the position of the callback in the argument list, so the wrapper can insert its own callback at that spot. Its result is the wrapped function's return value. Use this for legacy APIs where the callback is not the last argument.

## 133: What is the design goal behind the TracingChannel API?

It gives every library the same five event shape, so tools can subscribe once and work with many libraries. The context object lets each subscriber keep its own state without global variables. The channel names are stable, so tools can depend on them.

## 134: How does AsyncLocalStorage propagate through promises and timers?

Node.js records the store when an async resource is created, such as a promise or timer, and restores it when the callback runs. This is built on the async context tracking inside the runtime. The store follows the chain even across many awaits.

## 135: What breaks AsyncLocalStorage propagation?

Work that is scheduled outside the Node.js async machinery, such as a callback from a native addon that does not create an async resource, can lose the store. Thread pools created by hand and custom queues also need explicit capture with `snapshot()` or by passing the store along.

## 136: How do you test code that relies on AsyncLocalStorage?

Run the code inside `als.run(store, fn)` in the test, and assert that the callback sees the store after each await. Also test a background task to confirm it does not inherit a store by accident.

## 137: What does the performance of AsyncLocalStorage look like in a hot path?

Recent versions are much cheaper than older async_hooks based implementations. Still, every async operation carries the store, so measure your own service with a benchmark instead of assuming the cost is zero.

## 138: How do trace events differ from perf_hooks measures?

Trace events are written to a file for later viewing in a timeline tool, and they cover many internal categories at once. Performance measures are kept in memory and read by your code through observers. Use trace events for deep investigations and measures for ongoing metrics.

## 139: How do you avoid the trace file growing without bound?

Use narrow categories, enable tracing only for a window, and call `disable()` as soon as you have enough data. Each category adds events, and large timelines can be hard to load in a viewer.

## 140: What is the value of the process.hrtime.bigint() function for diagnostics?

It returns a `bigint` of nanoseconds from an arbitrary point in time. It avoids floating point rounding for very short or very long durations, which makes it a good choice for timing fast code or storing raw timestamps in logs.

## 141: How do you check whether a diagnostic feature is available in your runtime?

Look at the Node.js version and the docs for that release, then test the API at startup with `typeof` checks. For example, `typeof performance.eventLoopUtilization === 'function'` guards the call in older runtimes. Keep a fallback path for environments without it.

## 142: How would you design a production profiling endpoint safely?

Put the endpoint behind authentication and a strict network policy, limit each capture to a short window, return the file as a download rather than a path, and log each capture with the caller. Never expose it on the public port of a service.

## 143: How do you handle profile files in a container that restarts often?

Write profiles to a mounted volume or upload them to object storage before the process exits. Use `--cpu-prof-dir` on that path, and make sure the shutdown handler waits for the write to finish so the file is not truncated.

## 144: What is the danger of writing a heap snapshot in a request handler?

The snapshot pauses the JavaScript thread while it collects data, so every other request waits. Take snapshots from a separate worker or a maintenance window, or use the near heap limit trigger to catch the state at the right time.

## 145: How do you find where event loop blocking starts in a large codebase?

Combine the delay histogram with a trace of the same window, then look at the spikes. Use `async_hooks` context or `AsyncLocalStorage` to tag requests, and match the slow tags to the code paths. A tagged CPU profile helps confirm the match.

## 146: What is the difference between a diagnostics channel subscriber and an async hook for measuring latency?

A subscriber runs only when the library publishes, so you measure exactly the operations the library wants to share. An async hook runs for every async resource in the process, which is powerful but costly. Use subscribers for library level timing, and hooks only when you need generic async tracking.

## 147: How do you keep diagnostic instrumentation from changing the results you measure?

Measure with the same instrumentation on and off, and report the difference. Keep the overhead of your timers and profiles small, avoid logging in hot loops, and run the test on the same machine and load. Without this check, the measurement can hide the problem it is meant to show.

## 148: How would you diagnose a process whose memory grows only under load?

Start with `process.memoryUsage()` and `v8.getHeapStatistics()` on a schedule to confirm the trend. Take a sampling heap profile during the load, then two heap snapshots spaced by a known workload. If the heap is flat but RSS grows, look at buffers, native addons and the `external` value.

## 149: What does it mean when the heap is flat but RSS keeps growing?

The JavaScript heap is not the cause. The memory may be in native allocations, Buffers that are outside the V8 heap, memory fragmentation or thread stacks. Check `external` and `arrayBuffers` in `process.memoryUsage()` and use the diagnostic report to look at native handles.

## 150: Walk through a production incident where requests slow down, and name the diagnostics you would use in order.

First check event loop utilization and event loop delay percentiles to see if the loop is blocked. Next, use a diagnostic report or a short CPU profile during the slowdown to capture the stack. Then check heap statistics for memory pressure, and use tracing channels or AsyncLocalStorage tags to find the request path that is slow. Finally, reproduce the slowdown outside production with the same flags, and confirm the fix with the same histograms.
