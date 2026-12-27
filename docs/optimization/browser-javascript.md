# Browser JavaScript Optimization Interview Questions and Answers

_Last updated: December 7, 2026_

This file has 150 questions: 50 easy, 50 moderate, and 50 advanced. They cover speed and responsiveness in the browser: the main thread, the event loop, long tasks, DOM and layout cost, event handling, memory, Web Workers, task scheduling, Interaction to Next Paint (INP), and profiling. The answers target current Chromium, Firefox, and Safari behavior, and they say when an API is only available in some browsers.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: Why does JavaScript speed matter so much in the browser?](#1-why-does-javascript-speed-matter-so-much-in-the-browser)
- [2: How does the event loop work in the browser?](#2-how-does-the-event-loop-work-in-the-browser)
- [3: What is the difference between a task and a microtask?](#3-what-is-the-difference-between-a-task-and-a-microtask)
- [4: What is a long task?](#4-what-is-a-long-task)
- [5: How do you detect long tasks in production?](#5-how-do-you-detect-long-tasks-in-production)
- [6: What do async and defer do to script loading?](#6-what-do-async-and-defer-do-to-script-loading)
- [7: Why is changing the DOM expensive?](#7-why-is-changing-the-dom-expensive)
- [8: What is the difference between layout, paint, and compositing?](#8-what-is-the-difference-between-layout-paint-and-compositing)
- [9: Which reads force the browser to calculate layout right away?](#9-which-reads-force-the-browser-to-calculate-layout-right-away)
- [10: What is layout thrashing?](#10-what-is-layout-thrashing)
- [11: How do you avoid layout thrashing?](#11-how-do-you-avoid-layout-thrashing)
- [12: Why are transform and opacity cheaper to animate than top or left?](#12-why-are-transform-and-opacity-cheaper-to-animate-than-top-or-left)
- [13: What is event delegation, and how does it help performance?](#13-what-is-event-delegation-and-how-does-it-help-performance)
- [14: What is a passive event listener?](#14-what-is-a-passive-event-listener)
- [15: Why should visual updates run inside requestAnimationFrame?](#15-why-should-visual-updates-run-inside-requestanimationframe)
- [16: What is a DocumentFragment, and when does it help?](#16-what-is-a-documentfragment-and-when-does-it-help)
- [17: How do you add many items to the DOM efficiently?](#17-how-do-you-add-many-items-to-the-dom-efficiently)
- [18: What does debounce do, and when should you use it?](#18-what-does-debounce-do-and-when-should-you-use-it)
- [19: How is throttle different from debounce?](#19-how-is-throttle-different-from-debounce)
- [20: Why is IntersectionObserver better than a scroll listener for visibility checks?](#20-why-is-intersectionobserver-better-than-a-scroll-listener-for-visibility-checks)
- [21: What is a memory leak in a browser app?](#21-what-is-a-memory-leak-in-a-browser-app)
- [22: What causes memory leaks in browser JavaScript?](#22-what-causes-memory-leaks-in-browser-javascript)
- [23: How do you remove event listeners safely?](#23-how-do-you-remove-event-listeners-safely)
- [24: Can you control garbage collection in JavaScript?](#24-can-you-control-garbage-collection-in-javascript)
- [25: Which DevTools panel shows where a page spends its time?](#25-which-devtools-panel-shows-where-a-page-spends-its-time)
- [26: What is Interaction to Next Paint (INP)?](#26-what-is-interaction-to-next-paint-inp)
- [27: What are the INP thresholds?](#27-what-are-the-inp-thresholds)
- [28: What are the three parts of an interaction's delay?](#28-what-are-the-three-parts-of-an-interactions-delay)
- [29: What are the three Core Web Vitals?](#29-what-are-the-three-core-web-vitals)
- [30: How do you measure INP for real users?](#30-how-do-you-measure-inp-for-real-users)
- [31: What is the difference between lab data and field data?](#31-what-is-the-difference-between-lab-data-and-field-data)
- [32: What is a Web Worker, and what does it help with?](#32-what-is-a-web-worker-and-what-does-it-help-with)
- [33: What can't a Web Worker access?](#33-what-cant-a-web-worker-access)
- [34: How do messages move between the main thread and a worker?](#34-how-do-messages-move-between-the-main-thread-and-a-worker)
- [35: What is a transferable object?](#35-what-is-a-transferable-object)
- [36: What is OffscreenCanvas?](#36-what-is-offscreencanvas)
- [37: What does scheduler.yield() do?](#37-what-does-scheduleryield-do)
- [38: How do you split a long loop so the page can respond?](#38-how-do-you-split-a-long-loop-so-the-page-can-respond)
- [39: What is scheduler.postTask()?](#39-what-is-schedulerposttask)
- [40: What is requestIdleCallback, and what is it for?](#40-what-is-requestidlecallback-and-what-is-it-for)
- [41: Why can many event listeners hurt performance?](#41-why-can-many-event-listeners-hurt-performance)
- [42: What happens if a callback keeps adding microtasks?](#42-what-happens-if-a-callback-keeps-adding-microtasks)
- [43: How does lazy loading help the browser?](#43-how-does-lazy-loading-help-the-browser)
- [44: What is code splitting, and how does it help?](#44-what-is-code-splitting-and-how-does-it-help)
- [45: How does parsing and compiling JavaScript affect speed?](#45-how-does-parsing-and-compiling-javascript-affect-speed)
- [46: How does setTimeout(fn, 0) behave?](#46-how-does-settimeoutfn-0-behave)
- [47: Why should you avoid synchronous XMLHttpRequest?](#47-why-should-you-avoid-synchronous-xmlhttprequest)
- [48: How do you handle a large JSON response without freezing the page?](#48-how-do-you-handle-a-large-json-response-without-freezing-the-page)
- [49: What does content-visibility: auto do?](#49-what-does-content-visibility-auto-do)
- [50: Why should you cache DOM query results?](#50-why-should-you-cache-dom-query-results)

### Moderate Questions (51-100)

- [51: How do you use the Performance panel to find a slow interaction?](#51-how-do-you-use-the-performance-panel-to-find-a-slow-interaction)
- [52: How do you read a flame chart?](#52-how-do-you-read-a-flame-chart)
- [53: What does the Long Animation Frames API report?](#53-what-does-the-long-animation-frames-api-report)
- [54: How do you use the Event Timing API?](#54-how-do-you-use-the-event-timing-api)
- [55: How do you test on slow hardware in DevTools?](#55-how-do-you-test-on-slow-hardware-in-devtools)
- [56: What does the Performance monitor panel show?](#56-what-does-the-performance-monitor-panel-show)
- [57: How do you find detached DOM nodes?](#57-how-do-you-find-detached-dom-nodes)
- [58: How do you check whether memory grows over time?](#58-how-do-you-check-whether-memory-grows-over-time)
- [59: How do WeakMap and WeakRef help with memory?](#59-how-do-weakmap-and-weakref-help-with-memory)
- [60: What is FinalizationRegistry used for?](#60-what-is-finalizationregistry-used-for)
- [61: How do you avoid timer leaks in a component?](#61-how-do-you-avoid-timer-leaks-in-a-component)
- [62: How do closures keep memory alive longer than expected?](#62-how-do-closures-keep-memory-alive-longer-than-expected)
- [63: How does debounce differ from requestAnimationFrame throttling for resizing?](#63-how-does-debounce-differ-from-requestanimationframe-throttling-for-resizing)
- [64: Why is ResizeObserver better than a window resize listener?](#64-why-is-resizeobserver-better-than-a-window-resize-listener)
- [65: How do you keep heavy data work off the UI thread?](#65-how-do-you-keep-heavy-data-work-off-the-ui-thread)
- [66: When do you pick a Web Worker, and when do you pick scheduler.yield()?](#66-when-do-you-pick-a-web-worker-and-when-do-you-pick-scheduleryield)
- [67: What costs come with postMessage to a worker?](#67-what-costs-come-with-postmessage-to-a-worker)
- [68: What is SharedArrayBuffer, and what does it require?](#68-what-is-sharedarraybuffer-and-what-does-it-require)
- [69: How do Atomics help with shared memory?](#69-how-do-atomics-help-with-shared-memory)
- [70: How can a service worker help performance?](#70-how-can-a-service-worker-help-performance)
- [71: What does a third-party script cost?](#71-what-does-a-third-party-script-cost)
- [72: How do you load a heavy widget only after the user interacts with it?](#72-how-do-you-load-a-heavy-widget-only-after-the-user-interacts-with-it)
- [73: What is the difference between preload, prefetch, and modulepreload?](#73-what-is-the-difference-between-preload-prefetch-and-modulepreload)
- [74: What does fetchpriority do?](#74-what-does-fetchpriority-do)
- [75: Why should touchstart and wheel listeners be passive?](#75-why-should-touchstart-and-wheel-listeners-be-passive)
- [76: What does will-change do to performance?](#76-what-does-will-change-do-to-performance)
- [77: Why is getBoundingClientRect costly inside a loop?](#77-why-is-getboundingclientrect-costly-inside-a-loop)
- [78: How do you batch DOM reads and writes without a library?](#78-how-do-you-batch-dom-reads-and-writes-without-a-library)
- [79: How do you render a long list efficiently?](#79-how-do-you-render-a-long-list-efficiently)
- [80: What is the cost of reading the scroll position?](#80-what-is-the-cost-of-reading-the-scroll-position)
- [81: How do you limit work per frame in a scroll handler?](#81-how-do-you-limit-work-per-frame-in-a-scroll-handler)
- [82: How does creating many temporary objects affect speed?](#82-how-does-creating-many-temporary-objects-affect-speed)
- [83: Why are typed arrays faster for numeric data?](#83-why-are-typed-arrays-faster-for-numeric-data)
- [84: When is a Map faster than a plain object for dynamic keys?](#84-when-is-a-map-faster-than-a-plain-object-for-dynamic-keys)
- [85: How does Set lookup compare with array includes()?](#85-how-does-set-lookup-compare-with-array-includes)
- [86: How do you measure how long a function takes?](#86-how-do-you-measure-how-long-a-function-takes)
- [87: Why is console.log costly in a hot path?](#87-why-is-consolelog-costly-in-a-hot-path)
- [88: Why are CSS and Web Animations cheaper than JavaScript-driven animation?](#88-why-are-css-and-web-animations-cheaper-than-javascript-driven-animation)
- [89: What is the compositor thread?](#89-what-is-the-compositor-thread)
- [90: How do you animate an element's height without layout jank?](#90-how-do-you-animate-an-elements-height-without-layout-jank)
- [91: How do you use IntersectionObserver to lazy load components?](#91-how-do-you-use-intersectionobserver-to-lazy-load-components)
- [92: How do you avoid rewriting the DOM when the data hasn't changed?](#92-how-do-you-avoid-rewriting-the-dom-when-the-data-hasnt-changed)
- [93: What is a request waterfall, and how do you break it?](#93-what-is-a-request-waterfall-and-how-do-you-break-it)
- [94: How do content hashes help caching?](#94-how-do-content-hashes-help-caching)
- [95: How do you find unused JavaScript?](#95-how-do-you-find-unused-javascript)
- [96: How do you measure the cost of a third-party script?](#96-how-do-you-measure-the-cost-of-a-third-party-script)
- [97: What is tree shaking, and why does it matter for browser code?](#97-what-is-tree-shaking-and-why-does-it-matter-for-browser-code)
- [98: How do you handle a slow click handler that updates many elements?](#98-how-do-you-handle-a-slow-click-handler-that-updates-many-elements)
- [99: How do you tune a search box that shows suggestions?](#99-how-do-you-tune-a-search-box-that-shows-suggestions)
- [100: How do you tell that a page has too many DOM nodes?](#100-how-do-you-tell-that-a-page-has-too-many-dom-nodes)

### Advanced Questions (101-150)

- [101: How does the browser pick which task to run next?](#101-how-does-the-browser-pick-which-task-to-run-next)
- [102: What are the steps of the rendering pipeline, and where does JavaScript fit?](#102-what-are-the-steps-of-the-rendering-pipeline-and-where-does-javascript-fit)
- [103: Why is requestAnimationFrame better than a microtask for visual work?](#103-why-is-requestanimationframe-better-than-a-microtask-for-visual-work)
- [104: How does the browser decide when to call requestAnimationFrame callbacks?](#104-how-does-the-browser-decide-when-to-call-requestanimationframe-callbacks)
- [105: What is Total Blocking Time, and how does it relate to INP?](#105-what-is-total-blocking-time-and-how-does-it-relate-to-inp)
- [106: How is INP calculated over a whole visit?](#106-how-is-inp-calculated-over-a-whole-visit)
- [107: How do you speed up a click handler to meet the INP target?](#107-how-do-you-speed-up-a-click-handler-to-meet-the-inp-target)
- [108: What is the risk of yielding in very small chunks?](#108-what-is-the-risk-of-yielding-in-very-small-chunks)
- [109: How do you build a time-sliced loop that can be cancelled?](#109-how-do-you-build-a-time-sliced-loop-that-can-be-cancelled)
- [110: How do you size a worker pool for CPU tasks?](#110-how-do-you-size-a-worker-pool-for-cpu-tasks)
- [111: How do you choose between structured clone, transfer, and SharedArrayBuffer?](#111-how-do-you-choose-between-structured-clone-transfer-and-sharedarraybuffer)
- [112: How do you stop worker messages from becoming a bottleneck?](#112-how-do-you-stop-worker-messages-from-becoming-a-bottleneck)
- [113: How do you check whether a worker really saves time?](#113-how-do-you-check-whether-a-worker-really-saves-time)
- [114: How does style invalidation lead to layout thrashing?](#114-how-does-style-invalidation-lead-to-layout-thrashing)
- [115: How does CSS containment reduce layout cost?](#115-how-does-css-containment-reduce-layout-cost)
- [116: Where can content-visibility: auto cause problems?](#116-where-can-content-visibility-auto-cause-problems)
- [117: How does DOM size affect style recalculation?](#117-how-does-dom-size-affect-style-recalculation)
- [118: Why do detached DOM nodes keep memory alive?](#118-why-do-detached-dom-nodes-keep-memory-alive)
- [119: How do you track a memory problem across single-page app navigations?](#119-how-do-you-track-a-memory-problem-across-single-page-app-navigations)
- [120: What is the risk of a cache built on WeakRef?](#120-what-is-the-risk-of-a-cache-built-on-weakref)
- [121: How do you stop listener counts from growing on re-rendered components?](#121-how-do-you-stop-listener-counts-from-growing-on-re-rendered-components)
- [122: What causes garbage collection pauses, and how do you reduce them?](#122-what-causes-garbage-collection-pauses-and-how-do-you-reduce-them)
- [123: How do typed arrays and ArrayBuffers reduce GC pressure?](#123-how-do-typed-arrays-and-arraybuffers-reduce-gc-pressure)
- [124: How does V8 optimize hot code, and what slows it down?](#124-how-does-v8-optimize-hot-code-and-what-slows-it-down)
- [125: What does megamorphic property access mean for speed?](#125-what-does-megamorphic-property-access-mean-for-speed)
- [126: How does V8 code caching help repeat visits?](#126-how-does-v8-code-caching-help-repeat-visits)
- [127: How does the back/forward cache affect performance?](#127-how-does-the-backforward-cache-affect-performance)
- [128: How do you attribute an INP problem to a script in production?](#128-how-do-you-attribute-an-inp-problem-to-a-script-in-production)
- [129: Why can a large bundle hurt INP even if it runs after the page loads?](#129-why-can-a-large-bundle-hurt-inp-even-if-it-runs-after-the-page-loads)
- [130: How do hydration strategies reduce main thread work?](#130-how-do-hydration-strategies-reduce-main-thread-work)
- [131: How do you set a performance budget in CI?](#131-how-do-you-set-a-performance-budget-in-ci)
- [132: How do coalesced pointer events help with drawing?](#132-how-do-coalesced-pointer-events-help-with-drawing)
- [133: How do you keep a canvas render loop cheap?](#133-how-do-you-keep-a-canvas-render-loop-cheap)
- [134: What are CSS scroll-driven animations, and what do they avoid?](#134-what-are-css-scroll-driven-animations-and-what-do-they-avoid)
- [135: What does the Speculation Rules API do for navigation?](#135-what-does-the-speculation-rules-api-do-for-navigation)
- [136: How does Intl formatting cost show up in hot loops?](#136-how-does-intl-formatting-cost-show-up-in-hot-loops)
- [137: How do you avoid slow regular expressions in hot paths?](#137-how-do-you-avoid-slow-regular-expressions-in-hot-paths)
- [138: How do you choose between memory, IndexedDB, and the Cache API for caching?](#138-how-do-you-choose-between-memory-indexeddb-and-the-cache-api-for-caching)
- [139: A dashboard with a 50,000-row table freezes when you filter it. How do you approach it?](#139-a-dashboard-with-a-50000-row-table-freezes-when-you-filter-it-how-do-you-approach-it)
- [140: INP is poor only on mobile after you add a chat widget. What do you do?](#140-inp-is-poor-only-on-mobile-after-you-add-a-chat-widget-what-do-you-do)
- [141: A single-page app gets slower after an hour of use. How do you find the cause?](#141-a-single-page-app-gets-slower-after-an-hour-of-use-how-do-you-find-the-cause)
- [142: Why can a scroll-heavy page stutter on low-end Android phones?](#142-why-can-a-scroll-heavy-page-stutter-on-low-end-android-phones)
- [143: How does img.decode() help with image-heavy pages?](#143-how-does-imgdecode-help-with-image-heavy-pages)
- [144: What does JSON.stringify on every state change cost?](#144-what-does-jsonstringify-on-every-state-change-cost)
- [145: How do you keep a single-page app's route change fast?](#145-how-do-you-keep-a-single-page-apps-route-change-fast)
- [146: Why measure the 75th percentile instead of the average?](#146-why-measure-the-75th-percentile-instead-of-the-average)
- [147: How do you test an INP fix before you ship it?](#147-how-do-you-test-an-inp-fix-before-you-ship-it)
- [148: How do you catch bundle size regressions?](#148-how-do-you-catch-bundle-size-regressions)
- [149: How do you plan a main thread budget for a large app?](#149-how-do-you-plan-a-main-thread-budget-for-a-large-app)
- [150: How do you keep performance from regressing over time?](#150-how-do-you-keep-performance-from-regressing-over-time)

---

# Easy Questions (1-50)

## 1: Why does JavaScript speed matter so much in the browser?

In most browsers, your JavaScript, style calculation, layout, and painting share one main thread. When a script runs for a long time, the page can't respond to taps or repaint. Faster code helps, but the bigger goal is to keep each piece of work short so the page stays responsive.

## 2: How does the event loop work in the browser?

The browser runs one task at a time from its task queues. After each task, it runs all queued microtasks. Then it may run requestAnimationFrame callbacks, rendering steps, and the next task. Clicks, timers, and network responses each add tasks to the queue. If one task runs for 300 ms, everything waiting behind it waits too.

```js
console.log("1: sync");
setTimeout(() => console.log("4: timer task"), 0);
Promise.resolve().then(() => console.log("3: microtask"));
console.log("2: sync");
```

## 3: What is the difference between a task and a microtask?

A task is a unit of work from the event loop, such as a click handler, a timer callback, or a network message. A microtask, such as a promise callback or a queueMicrotask callback, runs right after the current task finishes, before the browser moves on. Microtasks are useful, but a chain of microtasks that keeps adding more microtasks blocks painting until the chain ends.

## 4: What is a long task?

A long task is any task on the main thread that runs for more than 50 ms. Users notice when the page can't respond within about 100 ms, so long tasks are the main cause of slow input and choppy animation.

## 5: How do you detect long tasks in production?

Use a PerformanceObserver with the longtask entry type. Each entry gives a start time and a duration. Send the numbers to your analytics with navigator.sendBeacon.

```js
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(
      "Long task",
      Math.round(entry.duration),
      "ms at",
      Math.round(entry.startTime),
    );
  }
});
observer.observe({ type: "longtask", buffered: true });
```

Long task entries give little detail about the cause. Pair them with the Long Animation Frames API when you need to know which script was responsible.

## 6: What do async and defer do to script loading?

A plain script tag stops HTML parsing while it downloads and runs. A defer script downloads in parallel and runs after the HTML is parsed, in order. An async script downloads in parallel and runs as soon as it is ready, in any order, which can interrupt parsing. Module scripts (type="module") behave like defer by default. Use defer for app code that needs the DOM, and async for independent scripts such as analytics.

## 7: Why is changing the DOM expensive?

A change can invalidate styles, force layout to work out sizes and positions again, and repaint parts of the screen. Adding one node is cheap, but changing thousands of nodes, or nodes that affect the position of many others, makes the browser work hard for each change. The cost grows with the number of elements and the number of style rules that match them.

## 8: What is the difference between layout, paint, and compositing?

Layout works out the size and position of each box. Paint fills in pixels, such as colors, borders, and text. Compositing combines painted layers into the final frame, usually on the GPU. Changing width, top, or the size of text usually triggers layout. Changing color usually triggers paint only. Changing transform or opacity often skips layout and paint and only runs compositing.

## 9: Which reads force the browser to calculate layout right away?

If the page has pending style or layout changes, reading a layout value makes the browser finish that work immediately. Common examples are offsetWidth, offsetHeight, clientWidth, clientHeight, scrollTop, scrollHeight, getBoundingClientRect(), and getComputedStyle() for layout properties. These reads are fine on their own. They cost time when they come right after a write.

## 10: What is layout thrashing?

Layout thrashing happens when code writes a style, reads a layout value, writes again, and reads again in a loop. Each read forces a new layout because the previous write made the old one invalid. A loop over 1,000 elements can then run 1,000 layouts instead of one.

```js
// Slow: reads and writes are mixed
for (const box of boxes) {
  const h = box.offsetHeight; // forces layout
  box.style.height = h + 10 + "px"; // makes layout stale
}
```

## 11: How do you avoid layout thrashing?

Read all the values you need first, then apply all the style changes. You can also put the writes inside requestAnimationFrame so reads and writes happen in separate frames.

```js
const heights = boxes.map((box) => box.offsetHeight); // all reads
boxes.forEach((box, i) => {
  box.style.height = heights[i] + 10 + "px"; // all writes
});
```

## 12: Why are transform and opacity cheaper to animate than top or left?

Changing top or left changes layout, so the browser recalculates positions on every frame. Changing transform or opacity can often be handled by the compositor thread on the GPU, with no layout or paint work. A panel that slides with transform: translateX() usually stays smooth even when the main thread is busy.

## 13: What is event delegation, and how does it help performance?

With event delegation, you attach one listener to a parent element and use event.target to find the child that was clicked. A list of 5,000 rows then needs one listener instead of 5,000. New rows also work without adding new listeners.

```js
list.addEventListener("click", (event) => {
  const row = event.target.closest("[data-row-id]");
  if (!row || !list.contains(row)) return;
  selectRow(row.dataset.rowId);
});
```

## 14: What is a passive event listener?

A passive listener promises it won't call event.preventDefault(). The browser can then scroll right away instead of waiting for the listener to finish. Use { passive: true } for scroll, wheel, touchstart, and touchmove listeners that only read values. Chrome already treats touchstart and touchmove as passive on window, document, and body, but set the option yourself on other elements.

## 15: Why should visual updates run inside requestAnimationFrame?

requestAnimationFrame runs your callback once, before the browser paints the next frame. Your change reaches the screen with no extra delay. The browser also pauses these callbacks when the tab is hidden. Visual work in setTimeout can fall out of step with the screen refresh and cause extra frames of work.

## 16: What is a DocumentFragment, and when does it help?

A DocumentFragment is a container that is not part of the live page. You build many nodes inside it, then insert it once. The page updates once instead of once per node.

```js
const fragment = document.createDocumentFragment();
for (const item of items) {
  const li = document.createElement("li");
  li.textContent = item.name;
  fragment.append(li);
}
list.replaceChildren(fragment);
```

## 17: How do you add many items to the DOM efficiently?

Build the nodes off the live page, either in a DocumentFragment or as one HTML string, and insert them in a single step. For long lists, render only the rows the user can see instead of every row. Don't read layout values inside the same loop that appends nodes.

## 18: What does debounce do, and when should you use it?

Debounce waits until calls stop for a set time, then runs the function once. It fits input that triggers a search request or heavy work, such as typing in a search box. A wait of 200 to 300 ms is a common starting point, but pick a value based on what users expect.

```js
function debounce(fn, waitMs) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), waitMs);
  };
}
```

## 19: How is throttle different from debounce?

Throttle runs the function at most once per time window, such as once every 100 ms, while calls keep coming. Debounce waits for the calls to stop. Throttle suits continuous events like scroll or pointer move, where users still expect updates during the action.

## 20: Why is IntersectionObserver better than a scroll listener for visibility checks?

A scroll listener runs many times per second, and it often reads layout, which can cause jank. IntersectionObserver lets the browser work out visibility and tells you only when an element crosses a threshold. Your code doesn't need to read layout at all.

```js
const observer = new IntersectionObserver((entries) => {
  for (const entry of entries) {
    if (entry.isIntersecting) loadImage(entry.target); // loadImage is your own function
  }
});
document
  .querySelectorAll("img[data-src]")
  .forEach((img) => observer.observe(img));
```

## 21: What is a memory leak in a browser app?

A memory leak happens when objects stay reachable even though the app no longer needs them, so the garbage collector can't free them. Memory use grows over time, and the page slows down or the tab crashes. Single-page apps are most at risk, because users may keep one page open for hours.

## 22: What causes memory leaks in browser JavaScript?

The usual causes are event listeners that are never removed, timers that keep running (such as setInterval without clearInterval), and caches or global variables that only grow. Detached DOM nodes that code still references are another common cause. Closures can also keep large objects alive when they capture them without needing them.

## 23: How do you remove event listeners safely?

Pass the same function to removeEventListener, or pass an AbortController signal in the options. Calling abort() removes every listener that used that signal, which is simpler when a component has many listeners.

```js
const controller = new AbortController();
window.addEventListener("resize", onResize, { signal: controller.signal });
document.addEventListener("keydown", onKey, { signal: controller.signal });

// On teardown:
controller.abort();
```

## 24: Can you control garbage collection in JavaScript?

No. There is no standard way to start garbage collection from page code. You can only reduce how many objects you create and keep references short-lived. Then the collector has less work and fewer long pauses.

## 25: Which DevTools panel shows where a page spends its time?

Use the Performance panel in Chrome DevTools, or the equivalent in Firefox and Safari. Record an interaction and look at the timeline. Yellow is scripting, purple is style and layout, and green is painting. The bottom-up and call tree views show which functions used the most time.

## 26: What is Interaction to Next Paint (INP)?

INP is a Core Web Vitals metric that measures how quickly a page responds to user input across the whole visit. It is the time from a click, tap, or key press until the browser paints the next frame that shows the result. INP replaced First Input Delay (FID) as a Core Web Vital in March 2024.

## 27: What are the INP thresholds?

A good INP is 200 ms or less. Above 200 ms and up to 500 ms needs improvement. Above 500 ms is poor. Google uses the 75th percentile of page loads to decide whether a page passes.

## 28: What are the three parts of an interaction's delay?

Input delay is the time before the event handler starts, usually because the main thread is busy with other work. Processing time is how long the event handlers run. Presentation delay is the time from when the handlers finish until the next frame is painted. Fixing one part may not fix the others, so measure all three.

## 29: What are the three Core Web Vitals?

Largest Contentful Paint (LCP) measures loading speed. INP measures responsiveness. Cumulative Layout Shift (CLS) measures visual stability. The good thresholds are 2.5 seconds for LCP, 200 ms for INP, and 0.1 for CLS.

## 30: How do you measure INP for real users?

Use the web-vitals library. Its attribution build reports INP along with the element that was clicked and the phases of the delay. Send the values to your analytics service.

```js
import { onINP } from "web-vitals/attribution";

onINP((metric) => {
  navigator.sendBeacon(
    "/analytics",
    JSON.stringify({
      name: metric.name,
      value: metric.value,
      rating: metric.rating,
      target: metric.attribution.interactionTarget,
    }),
  );
});
```

## 31: What is the difference between lab data and field data?

Lab data comes from a controlled test, such as Lighthouse or a DevTools run with throttling. It is repeatable, so it's good for finding problems and testing fixes. Field data, also called RUM, comes from real visitors, such as the Chrome User Experience Report or your own analytics. Field data shows what slow phones and bad networks feel like. Use both.

## 32: What is a Web Worker, and what does it help with?

A Web Worker runs JavaScript on a separate thread. Use it for heavy, CPU-bound work such as parsing large files, processing images, or building a search index. The main thread stays free to handle input and painting.

## 33: What can't a Web Worker access?

A worker has no access to the DOM, the window object, or the document. It can use fetch, IndexedDB, timers, and other APIs that don't touch the page. Results must be sent back to the main thread before the page can change.

## 34: How do messages move between the main thread and a worker?

You use postMessage. The data is copied with the structured clone algorithm, which handles plain objects, arrays, Dates, Maps, Sets, and typed arrays. Copying large data takes time on both sides, so send only what the worker needs.

```js
// main.js
const worker = new Worker("/search-worker.js", { type: "module" });
worker.postMessage({ query: "cache", items: bigArray });
worker.onmessage = (event) => renderResults(event.data);

// search-worker.js (search is your own function)
self.onmessage = (event) => {
  const results = search(event.data.items, event.data.query);
  self.postMessage(results);
};
```

## 35: What is a transferable object?

A transferable, such as an ArrayBuffer, is moved to the other thread instead of copied. After the transfer, the sender can no longer use it. This is much faster for large binary data like image or audio buffers.

```js
const samples = new Float32Array(1_000_000);
worker.postMessage({ samples: samples.buffer }, [samples.buffer]);
// samples.length is now 0 on the main thread
```

## 36: What is OffscreenCanvas?

OffscreenCanvas lets you draw on a canvas inside a worker. The drawing work stays off the main thread, so long canvas renders don't block input. You hand the canvas to the worker with canvas.transferControlToOffscreen(). Current Chromium, Firefox, and Safari all support it.

## 37: What does scheduler.yield() do?

scheduler.yield() returns a promise. Awaiting it lets the browser handle pending input and rendering before your code continues. Use it between chunks of a long function. It's available in Chromium-based browsers, so use a setTimeout fallback elsewhere.

```js
const yieldToMain = () =>
  globalThis.scheduler?.yield
    ? scheduler.yield()
    : new Promise((resolve) => setTimeout(resolve, 0));
```

## 38: How do you split a long loop so the page can respond?

Process items in batches, and yield when the current batch has used a time budget. A budget of about 50 ms keeps each task under the long task threshold.

```js
async function processAll(items, handle) {
  let start = performance.now();
  for (const item of items) {
    handle(item);
    if (performance.now() - start > 50) {
      await yieldToMain();
      start = performance.now();
    }
  }
}
```

## 39: What is scheduler.postTask()?

scheduler.postTask(callback, { priority }) queues a callback with a priority: 'user-blocking', 'user-visible' (the default), or 'background'. It's available in Chromium-based browsers. Use it to tell the browser which work can wait, such as analytics or prefetching.

## 40: What is requestIdleCallback, and what is it for?

requestIdleCallback runs a function when the browser has spare time at the end of a frame. Use it for low-priority work, such as sending logs or preparing data you may need later. Pass a timeout so the work still runs if the browser stays busy. Check current browser support before you rely on it without a fallback.

```js
requestIdleCallback(
  (deadline) => {
    while (deadline.timeRemaining() > 1 && queue.length > 0) {
      sendLog(queue.shift()); // sendLog and queue are your own
    }
  },
  { timeout: 2000 },
);
```

## 41: Why can many event listeners hurt performance?

Each listener uses memory, and it adds a small cost whenever its event fires. Thousands of listeners also slow setup and cleanup. Event delegation, with one listener on a stable parent, usually solves this.

## 42: What happens if a callback keeps adding microtasks?

Microtasks run until the queue is empty, before the browser renders or handles the next input. A loop that keeps queuing microtasks can freeze the page as much as a long loop does. Add a task boundary, such as setTimeout or scheduler.yield(), so the browser can paint.

## 43: How does lazy loading help the browser?

The loading="lazy" attribute on img and iframe tells the browser to fetch those resources only when they are near the viewport. Fewer requests and less decoding happen during page load, which helps the main thread stay free early on. Don't lazy load the hero image, because that usually delays LCP.

## 44: What is code splitting, and how does it help?

Code splitting sends only the JavaScript a page needs, and loads other parts later with dynamic import(). Less script means less download, parsing, and compiling before the page is usable.

```js
button.addEventListener(
  "click",
  async () => {
    const { openChart } = await import("./chart.js");
    openChart(data); // data is your own value
  },
  { once: true },
);
```

## 45: How does parsing and compiling JavaScript affect speed?

Before code runs, the browser parses and compiles it. Large bundles take time on slow phones, even when most of the code never runs. Browsers cache compiled code for repeat visits, but the first load still pays the full cost. Ship less code and avoid loading libraries you don't use.

## 46: How does setTimeout(fn, 0) behave?

It doesn't run right away. It queues a task that runs after the current task and its microtasks. The HTML spec sets a minimum delay of about 4 ms once a timer is nested five levels deep, so chains of nested timeouts add up. Use scheduler.yield() where it's available for chunked work.

## 47: Why should you avoid synchronous XMLHttpRequest?

A synchronous request blocks the main thread until the server responds. The page freezes during the wait, which causes long tasks and poor INP. Browsers also warn about this pattern and discourage it on the main thread. Use fetch with async and await.

## 48: How do you handle a large JSON response without freezing the page?

First check whether you need all the data at once. Parse and transform big responses in a Web Worker, or read the response as a stream with response.body and process it in pieces. Render only what is visible on screen.

```js
const response = await fetch("/api/big-report");
const reader = response.body.getReader();
for (;;) {
  const { done, value } = await reader.read();
  if (done) break;
  processChunk(value); // processChunk is your own function
}
```

## 49: What does content-visibility: auto do?

It tells the browser to skip layout and painting for off-screen sections until they are close to the viewport. This saves rendering work on long pages. Set contain-intrinsic-size too, so the scrollbar and page height stay stable while sections are skipped.

```css
.section {
  content-visibility: auto;
  contain-intrinsic-size: auto 500px;
}
```

## 50: Why should you cache DOM query results?

document.querySelector walks the DOM each time it runs. Saving the element in a variable avoids repeated searches, which matters inside loops and event handlers. Refresh the saved reference when you re-render that part of the page.

# Moderate Questions (51-100)

## 51: How do you use the Performance panel to find a slow interaction?

Open DevTools, go to the Performance panel, and start recording. Perform the slow action, then stop. Chrome shows interactions on their own track, so click the slow one to see its input delay, processing time, and presentation delay. Then open the call tree to find the functions that took the most time.

## 52: How do you read a flame chart?

The flame chart shows the call stack over time. The horizontal axis is time, and each bar is a function call. A bar sits on top of the call that made it. Wide bars took the most time. Long, flat stacks point to one big function, and repeated stacks often point to a loop.

## 53: What does the Long Animation Frames API report?

The Long Animation Frames (LoAF) API reports frames that take more than 50 ms of work. Each entry lists the scripts that ran during the frame and how long each one took. It names the scripts behind a slow frame, which a plain long task entry does not.

```js
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    for (const script of entry.scripts) {
      console.log(script.sourceURL, Math.round(script.duration));
    }
  }
}).observe({ type: "long-animation-frame", buffered: true });
```

## 54: How do you use the Event Timing API?

The Event Timing API reports the timing of input events, including when processing started and ended. Set durationThreshold to get only slow events. The minimum is 16 ms, and the default is 104 ms.

```js
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    const processing = entry.processingEnd - entry.processingStart;
    console.log(entry.name, Math.round(entry.duration), Math.round(processing));
  }
}).observe({ type: "event", durationThreshold: 16, buffered: true });
```

## 55: How do you test on slow hardware in DevTools?

In the Performance panel, set CPU throttling, such as a 4x or 6x slowdown, and network throttling. Throttling doesn't copy a real phone, but it shows which work will feel slow on low-end devices. Confirm the fix with real-user data after you ship it.

## 56: What does the Performance monitor panel show?

The Performance monitor shows live charts for CPU usage, JS heap size, DOM node count, JS event listeners, and layouts and style recalcs per second. Use it while you use the app to spot memory growth, a rising listener count, or a sudden jump in layouts.

## 57: How do you find detached DOM nodes?

Take a heap snapshot in the Memory panel and search it for "Detached". This finds DOM elements that were removed from the page but are still referenced by JavaScript. Select one and check its retainers to see which variable, closure, or listener keeps it alive.

## 58: How do you check whether memory grows over time?

Take a heap snapshot, repeat an action several times, then take another snapshot. Use the "Collect garbage" button, the trash icon in the Memory panel, before each snapshot so the results are cleaner. Compare the two snapshots and look for object counts that rise with each run.

## 59: How do WeakMap and WeakRef help with memory?

A WeakMap holds its keys weakly. When a key object has no other references, its entry can be collected. This suits caching data per DOM element, because the cache entry goes away when the element is removed. WeakRef holds one object weakly, and deref() returns undefined once the object has been collected.

## 60: What is FinalizationRegistry used for?

FinalizationRegistry runs a callback after an object has been garbage collected. It can release an external resource tied to an object. Timing isn't guaranteed, so don't rely on it for cleanup that must happen right away.

```js
const registry = new FinalizationRegistry((handleId) =>
  releaseNativeHandle(handleId),
);
registry.register(wrapper, wrapper.handleId); // releaseNativeHandle is your own function
```

## 61: How do you avoid timer leaks in a component?

Save the timer ID and clear it when the component goes away. A setInterval that is never cleared keeps running, and its closure keeps everything it captured alive. Put the clear call next to the code that removes listeners.

```js
const id = setInterval(refresh, 5000); // refresh is your own function
// on teardown
clearInterval(id);
```

## 62: How do closures keep memory alive longer than expected?

In V8, closures created in the same scope can share one context. A variable used by any of them stays alive as long as any of them does. If a handler captures a large array by accident, that array stays in memory. Move the value you need into a smaller variable, or drop the large reference when you're done with it.

## 63: How does debounce differ from requestAnimationFrame throttling for resizing?

Debounce runs once after resizing stops, which suits expensive work such as fetching data for the new size. requestAnimationFrame throttling runs once per frame during the resize, which keeps visuals in step with the window. Choose based on whether users need live feedback or only the final result.

## 64: Why is ResizeObserver better than a window resize listener?

ResizeObserver reports size changes for a specific element. You don't need to re-check every element on each window resize, and the callback runs after layout, so the sizes are current. Avoid resizing the observed element inside its own callback, because that can cause a resize loop and the "ResizeObserver loop" error.

## 65: How do you keep heavy data work off the UI thread?

Move CPU-heavy transforms, such as sorting or filtering large arrays, into a Web Worker. Send the data once, keep it in the worker, and send small results back. If the work must stay on the main thread, split it into chunks with scheduler.yield().

## 66: When do you pick a Web Worker, and when do you pick scheduler.yield()?

Pick a worker when the job is large and doesn't need the DOM, such as parsing a 20 MB file. Pick scheduler.yield() when the work touches the DOM, or when it is small enough that copying data to a worker costs more than the work itself. Measure both, because moving data can cancel out the gain.

## 67: What costs come with postMessage to a worker?

Each message copies its data with the structured clone algorithm, which takes time and memory on both sides. Small messages are cheap. Large objects, deep trees, and frequent messages add up. Batch updates, and use transferables for large binary data.

## 68: What is SharedArrayBuffer, and what does it require?

SharedArrayBuffer is memory that two threads share, so there is no copy. Browsers allow it only on cross-origin isolated pages. Your server must send the Cross-Origin-Opener-Policy: same-origin header and a Cross-Origin-Embedder-Policy header with the value require-corp or credentialless. Every loaded resource must also work with that policy.

## 69: How do Atomics help with shared memory?

Atomics provides atomic reads, writes, and updates on shared typed arrays, and it can wait for or notify other threads. Without it, two threads can access the same memory in an unsafe order. Atomics.wait() can't be called on the main thread in browsers.

## 70: How can a service worker help performance?

A service worker can serve cached files on repeat visits, so the page doesn't wait on the network for them. It can also cache the app shell at install time. The risk is stale code. Give your cache a version name and replace it on each deploy.

## 71: What does a third-party script cost?

Each third-party script adds network requests, main thread work, and often more scripts that load after it. Ads, chat widgets, and tag managers can cause long tasks that you don't control. Load them with async or after user interaction, remove tags you don't use, and measure the cost in the Performance panel.

## 72: How do you load a heavy widget only after the user interacts with it?

Wait for the user event, then load the module with dynamic import(). Keep the trigger code small, and show a placeholder with a fixed size so the layout doesn't shift.

```js
const trigger = document.querySelector("#open-map");
trigger.addEventListener(
  "click",
  async () => {
    const { renderMap } = await import("./map.js");
    renderMap(document.querySelector("#map"));
  },
  { once: true },
);
```

## 73: What is the difference between preload, prefetch, and modulepreload?

preload fetches a resource the current page needs soon, at high priority. prefetch fetches a resource a future navigation might use, at low priority. modulepreload fetches a module and its dependencies ahead of time, so the import is ready sooner. Use preload for critical files, prefetch for likely next pages, and modulepreload for module dependencies you know you'll need.

## 74: What does fetchpriority do?

fetchpriority is a hint on link, img, script, and fetch() that changes a request's priority. For example, fetchpriority="high" on the LCP image, or fetchpriority="low" on an image far below the fold. The browser may still adjust the priority, so use it only on the few resources that matter most.

## 75: Why should touchstart and wheel listeners be passive?

Without the passive flag, the browser must wait for the listener to finish before it scrolls, because the listener might call preventDefault(). A passive listener lets scrolling start right away, which makes touch scrolling smoother and helps INP. Skip passive only when the listener must cancel the default action.

## 76: What does will-change do to performance?

will-change tells the browser to prepare an element for a change. The browser may move the element to its own layer, which makes the first frame of an animation faster. Each layer uses memory and GPU resources, so add will-change just before an animation and remove it after.

## 77: Why is getBoundingClientRect costly inside a loop?

Each call forces layout when the page has pending changes. If the loop also changes styles, every call causes a new layout. Read all the rectangles first, then write the styles, or cache the values for the frame.

## 78: How do you batch DOM reads and writes without a library?

Keep two arrays, one for reads and one for writes. Run all the reads in one pass, then all the writes in a second pass, and schedule the pass with requestAnimationFrame. Libraries such as FastDOM use this same pattern.

## 79: How do you render a long list efficiently?

Virtualization renders only the rows inside the viewport plus a small buffer, and it reuses those rows as the user scrolls. Use a fixed row height when you can. Update the visible range from a passive scroll listener, and do the update inside requestAnimationFrame.

## 80: What is the cost of reading the scroll position?

Reading scrollTop or scrollY after a layout change forces layout. A scroll handler that also writes styles can thrash the layout on each event. Read the scroll position once per frame, and write styles in the same frame callback.

## 81: How do you limit work per frame in a scroll handler?

Store the latest scroll value, then run the update once per frame with requestAnimationFrame. Many scroll events then cause one update per frame.

```js
let ticking = false;
let lastY = 0;
window.addEventListener(
  "scroll",
  () => {
    lastY = window.scrollY;
    if (!ticking) {
      requestAnimationFrame(() => {
        updateHeader(lastY); // updateHeader is your own function
        ticking = false;
      });
      ticking = true;
    }
  },
  { passive: true },
);
```

## 82: How does creating many temporary objects affect speed?

Each object adds allocation work, and later garbage collection work. In hot paths like animation frames or pointer moves, many short-lived objects cause frequent minor GC pauses. Reuse objects, avoid creating arrays and closures on every frame, and use plain numbers where you can.

## 83: Why are typed arrays faster for numeric data?

A typed array stores its values in one fixed-size, contiguous buffer. The engine doesn't wrap each number in an object, so the array uses less memory and creates fewer objects for the collector to track. They suit pixel data, audio, and large numeric tables.

## 84: When is a Map faster than a plain object for dynamic keys?

A Map is built for frequent adds and removes with arbitrary keys. It keeps insertion order and accepts any value as a key. Plain objects can be fast when their shape is stable, but adding many dynamic keys can change their internal layout. Use a Map for cache-like data, and measure with your real data.

## 85: How does Set lookup compare with array includes()?

Set.prototype.has() takes roughly constant time on average. Array.prototype.includes() scans the array, so its cost grows with the length. For repeated membership checks on a large list, build a Set once and reuse it.

## 86: How do you measure how long a function takes?

Use performance.now() for simple timing. For named spans that show in the DevTools timeline, use performance.mark() and performance.measure(). Timing code adds a little overhead, so remove it or sample it in production.

```js
performance.mark("parse-start");
parseData(input); // parseData and input are your own
performance.mark("parse-end");
performance.measure("parse", "parse-start", "parse-end");
```

## 87: Why is console.log costly in a hot path?

Logging formats the output, and DevTools keeps references to logged objects. That can keep memory alive and slow the console. Remove or guard log calls inside loops and animation frames before you ship.

## 88: Why are CSS and Web Animations cheaper than JavaScript-driven animation?

They run on the browser's animation system, which can drive transform and opacity on the compositor thread. The work doesn't wait for your JavaScript. A requestAnimationFrame loop runs on the main thread, so it can drop frames when that thread is busy. element.animate() gives you JavaScript control with the same benefit.

## 89: What is the compositor thread?

The compositor thread receives layers from the main thread and handles scrolling and some animations on its own. Work that stays on the compositor stays smooth while the main thread is busy. Changes to layout or paint still need the main thread.

## 90: How do you animate an element's height without layout jank?

Animating height changes layout on each frame. For a simple reveal, animate transform: scaleY() instead. For expanding content, you can transition grid-template-rows from 0fr to 1fr, which avoids measuring the height in JavaScript.

```css
.accordion {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 200ms ease;
}
.accordion.open {
  grid-template-rows: 1fr;
}
.accordion > div {
  overflow: hidden;
}
```

## 91: How do you use IntersectionObserver to lazy load components?

Observe a placeholder and mount the component when it gets close to the viewport. Use rootMargin to start loading a little early. Stop observing after the component mounts, so the work happens once.

```js
const io = new IntersectionObserver(
  (entries, observer) => {
    for (const entry of entries) {
      if (!entry.isIntersecting) continue;
      mountComponent(entry.target); // mountComponent is your own function
      observer.unobserve(entry.target);
    }
  },
  { rootMargin: "200px" },
);
document.querySelectorAll("[data-lazy]").forEach((el) => io.observe(el));
```

## 92: How do you avoid rewriting the DOM when the data hasn't changed?

Compare the new data with the old data, or keep a version number, and skip the update when nothing changed. Update only the text or attribute that changed, instead of replacing the whole subtree. Frameworks do this with memoization and keyed lists.

## 93: What is a request waterfall, and how do you break it?

A waterfall happens when requests wait for each other, such as a script that loads a config file, and only then requests the data. Break it by starting independent requests together with Promise.all(), and preloading critical resources in the document head.

```js
const [user, settings] = await Promise.all([
  fetch("/api/user").then((r) => r.json()),
  fetch("/api/settings").then((r) => r.json()),
]);
```

## 94: How do content hashes help caching?

Filenames such as app.3f2a1c.js change when the content changes. Browsers can then cache those files for a long time with Cache-Control: immutable, and skip downloading them again on repeat visits. Keep short cache times for the HTML page that points to them.

## 95: How do you find unused JavaScript?

Open the Coverage panel from the DevTools command menu and record while you use the page. It shows what share of each file ran. Large unused parts are candidates for code splitting or removal. Test common user paths, not only the home page, because one session covers only what you clicked.

## 96: How do you measure the cost of a third-party script?

Use the Performance panel's bottom-up view and group by domain to see the time each third-party domain used. Then compare runs with and without the script, using the same network and CPU settings. That gives the real difference, not a guess.

## 97: What is tree shaking, and why does it matter for browser code?

Tree shaking removes exports that nothing imports during bundling. It shrinks the JavaScript the browser must download and parse. It works best with ES modules, and it depends on packages declaring themselves side-effect free in their package.json.

## 98: How do you handle a slow click handler that updates many elements?

Measure first, then move non-urgent work after the visible update. Paint the change the user asked for, then run the rest with scheduler.yield() or a deferred task. Also reduce how many elements change per click by updating only what differs.

## 99: How do you tune a search box that shows suggestions?

Debounce the network request so you don't send one request per key press, and keep the local input update immediate. Use an AbortController to cancel the previous request, so an old response can't overwrite a newer one.

```js
let controller;
async function search(query) {
  controller?.abort();
  controller = new AbortController();
  const res = await fetch(`/api/suggest?q=${encodeURIComponent(query)}`, {
    signal: controller.signal,
  });
  return res.json();
}
```

## 100: How do you tell that a page has too many DOM nodes?

Lighthouse's excessive DOM size audit flags pages with more than 800 elements. Symptoms include slow style recalculation, high memory use, and slow queries. Reduce nesting, remove hidden elements that never show, and virtualize long lists.

# Advanced Questions (101-150)

## 101: How does the browser pick which task to run next?

Browsers keep several task sources, such as input, timers, networking, and rendering, and they can give some of them priority. Input often gets priority so the page feels responsive. Your code can influence the order with scheduler.postTask() priorities, but the browser makes the final choice.

## 102: What are the steps of the rendering pipeline, and where does JavaScript fit?

JavaScript runs inside a task. After the task, the browser may run requestAnimationFrame callbacks, recalculate style, run layout, paint, and composite. JavaScript can trigger any of the later steps by changing the DOM or styles, and a long script delays all of them.

## 103: Why is requestAnimationFrame better than a microtask for visual work?

A microtask runs right after the current task, before the browser has painted anything for the frame. A requestAnimationFrame callback runs just before the next paint, with the latest state, once per frame. Use rAF for visual changes, and microtasks for ordering promise work.

## 104: How does the browser decide when to call requestAnimationFrame callbacks?

The browser runs the callbacks once per display frame, usually 60 times per second, and up to 120 or more on high refresh screens. If a frame is missed, callbacks wait for the next frame. Background tabs usually stop running them.

## 105: What is Total Blocking Time, and how does it relate to INP?

Total Blocking Time (TBT) is a Lighthouse lab metric. It adds the part of each long task that is beyond 50 ms, between First Contentful Paint and Time to Interactive. A high TBT usually means a high INP risk, but TBT is a lab proxy. Use TBT in CI to catch regressions, and use INP to judge real user experience.

## 106: How is INP calculated over a whole visit?

INP looks at the interactions in one page visit. For visits with fewer than 50 interactions, it uses the worst one. For longer visits, it drops one of the worst interactions for every 50 and reports the next worst. A single slow click in a long-lived app can set the INP for the whole visit.

## 107: How do you speed up a click handler to meet the INP target?

Keep the handler short. Update state and show visual feedback first, then defer heavy work. Avoid layout reads right after writes inside the handler. Split expensive rendering across tasks, and check whether the framework re-renders more than that click needs.

## 108: What is the risk of yielding in very small chunks?

Each yield lets the browser run other tasks, but it also adds scheduling overhead. Chunks that are too small can make the whole job take much longer, even if no single task is long. Aim for chunks of roughly 5 to 20 ms of work, and measure total time, not only the longest task.

## 109: How do you build a time-sliced loop that can be cancelled?

Track elapsed time with performance.now(), do work until the budget is used, then yield and continue. Check an AbortSignal on each pass, so newer input can stop old work.

```js
async function runSliced(items, handle, signal) {
  let start = performance.now();
  for (const item of items) {
    if (signal.aborted) return;
    handle(item);
    if (performance.now() - start > 8) {
      await yieldToMain(); // yieldToMain is the helper from the scheduler question
      start = performance.now();
    }
  }
}
```

## 110: How do you size a worker pool for CPU tasks?

Start with navigator.hardwareConcurrency, and leave a core for the main thread and the browser. Create the workers once and reuse them, since startup takes time. Queue jobs and give each one to an idle worker, rather than creating a new worker for every task.

## 111: How do you choose between structured clone, transfer, and SharedArrayBuffer?

Structured clone is the simplest and safest, but it copies data each time. Transfer moves an ArrayBuffer without copying, and the sender loses access to it. SharedArrayBuffer gives shared memory with no copy, but it needs cross-origin isolation and Atomics for coordination. Start with clone, and move to transfer or shared memory only when measurements show copying is the bottleneck.

## 112: How do you stop worker messages from becoming a bottleneck?

Batch small updates into one message, and send diffs instead of full state. Avoid sending huge object graphs. Use transferables for large buffers. If the worker replies to every input event, send replies at most once per frame.

## 113: How do you check whether a worker really saves time?

Compare main thread long tasks and INP before and after the change. Include the time to start the worker, copy the data, and send results back. A worker that saves 30 ms of compute but adds 40 ms of copying makes the page slower.

## 114: How does style invalidation lead to layout thrashing?

When a style changes, the browser marks the affected elements as dirty. A read that needs layout then triggers style recalculation and layout for the dirty parts. If each write touches many elements, every read after it gets expensive. Simpler selectors and fewer affected elements per change lower this cost.

## 115: How does CSS containment reduce layout cost?

The contain property tells the browser that an element's internals don't affect the rest of the page. With contain: layout or contain: content, the browser can skip checking the rest of the page when the inside changes. This helps large, frequently updated widgets. Containment also changes how fixed positioning and some overflow behave, so test after adding it.

## 116: Where can content-visibility: auto cause problems?

Skipped content can change how find-in-page, anchor links, and scroll position behave in some browsers. If the intrinsic size is wrong, the scrollbar can jump as sections render. Test long pages with find, deep links, and scrolling, and set contain-intrinsic-size close to the real height.

## 117: How does DOM size affect style recalculation?

Style recalculation cost grows with the number of elements that might need new styles, and complex selectors cost more to match. A large DOM also slows queries, layout, and memory use. Keep the DOM smaller, prefer simple class selectors, and avoid broad selectors such as .list > div * on long lists.

## 118: Why do detached DOM nodes keep memory alive?

A detached node has been removed from the document, but a variable, closure, or listener still references it. The garbage collector can't free the node or its children. Any data captured by listeners on those nodes stays alive too. Clear references when you remove nodes, and remove listeners first.

## 119: How do you track a memory problem across single-page app navigations?

Go to a page and back several times, taking a heap snapshot each time. Compare the snapshots and look for object counts that keep growing, such as component instances or DOM nodes. For each growing object, check the retainers path to find the global variable or cache that holds it.

## 120: What is the risk of a cache built on WeakRef?

WeakRef.deref() can return undefined at any time after the target has no strong references, and collection timing is not predictable. The cache can miss more often than you expect, and behavior can differ between browsers. Use it for optional caches where a miss only costs recomputation.

## 121: How do you stop listener counts from growing on re-rendered components?

Attach listeners once for the component's lifetime and remove them on teardown, or create one AbortController per mount and abort it on teardown. Delegation on a stable parent avoids rebinding on each render. Watch the JS event listeners count in the Performance monitor while you navigate, to catch leaks early.

## 122: What causes garbage collection pauses, and how do you reduce them?

V8 runs minor collections often and major collections less often. Many objects that survive longer than a frame move into the major collection, which can pause the main thread longer. Reduce the allocation rate in hot paths, avoid keeping big temporary structures alive, and use typed arrays for large numeric data.

## 123: How do typed arrays and ArrayBuffers reduce GC pressure?

A typed array's backing buffer is one allocation, and its elements are stored as raw bytes. The engine doesn't create a heap object for each element, so the collector doesn't have to scan millions of small objects. Reuse buffers across frames when the sizes match.

## 124: How does V8 optimize hot code, and what slows it down?

V8 watches how functions run, collects type feedback, and compiles hot functions to optimized machine code. Code that sees objects with the same shape runs fast. Changing an object's shape, mixing value types in one variable, or using delete on hot objects can cause deoptimization. Keep the shapes of hot objects stable.

## 125: What does megamorphic property access mean for speed?

A property access site that sees many different object shapes falls back to a slower lookup, which is called megamorphic access. Keep data in consistent shapes, create objects with the same fields in the same order, and avoid delete on hot objects.

## 126: How does V8 code caching help repeat visits?

After a script runs, Chromium can store its compiled code alongside the cached script. On a later visit, the browser can reuse that code instead of compiling again. The first visit still pays the full compile cost. Keep script URLs stable and use content hashes, so cached code stays valid for unchanged files.

## 127: How does the back/forward cache affect performance?

The back/forward cache keeps a whole page in memory, so Back and Forward feel instant. Pages with an unload listener were historically blocked from this cache, and unload is now discouraged. Use pagehide or visibilitychange to save state and clean up instead.

## 128: How do you attribute an INP problem to a script in production?

Combine two sources. The web-vitals attribution build tells you the interaction target and the phase durations. Long Animation Frames entries list the scripts that ran during the slow frame, with their durations. Together they point to the element and the code that caused the delay.

## 129: Why can a large bundle hurt INP even if it runs after the page loads?

Parsing, compiling, and running code are all tasks on the main thread. A click that arrives during these tasks has to wait. Hydration in server-rendered apps is a common source of this delay. Split work into smaller tasks, defer scripts you don't need at start, and avoid running setup for parts the user won't touch.

## 130: How do hydration strategies reduce main thread work?

Deferred hydration loads and hydrates a component only when it's visible or when the user interacts with it. Static parts of the page can skip hydration entirely. Frameworks offer different options for this, but the idea is the same: spend the main thread time only where the user needs it.

## 131: How do you set a performance budget in CI?

Use Lighthouse CI with assertions on metrics such as TBT and LCP, and set thresholds for bundle size in your build step. Fail the build when a metric goes over budget. Budgets catch slow changes before they reach users, and they give the team a clear target.

## 132: How do coalesced pointer events help with drawing?

Browsers can combine several pointer moves that happen within one frame into one event. event.getCoalescedEvents() on a PointerEvent returns all the intermediate points. Draw each point, so lines stay smooth even though the handler runs once per frame.

```js
canvas.addEventListener("pointermove", (event) => {
  for (const point of event.getCoalescedEvents()) {
    drawSegment(point.offsetX, point.offsetY); // drawSegment is your own function
  }
});
```

## 133: How do you keep a canvas render loop cheap?

Avoid allocating objects on every frame, and reuse paths and arrays. Redraw only the regions that changed, and batch draw calls where possible. Clearing and redrawing a full large canvas on each frame is often the main cost. If rendering is still heavy, move it to a worker with OffscreenCanvas.

## 134: What are CSS scroll-driven animations, and what do they avoid?

CSS scroll-driven animations link an animation's progress to scroll position with animation-timeline: scroll(). The browser can run them without scroll listeners in your JavaScript. Support varies by browser, so check current support and provide a fallback for browsers without it.

## 135: What does the Speculation Rules API do for navigation?

It lets a page prefetch or prerender likely next pages, using a JSON script with type="speculationrules". Users then see the next page faster when they click. It is supported in Chromium-based browsers, so check support before relying on it, and only speculate on pages that are safe to load early.

```html
<script type="speculationrules">
  {
    "prerender": [
      { "where": { "href_matches": "/products/*" }, "eagerness": "moderate" }
    ]
  }
</script>
```

## 136: How does Intl formatting cost show up in hot loops?

Creating an Intl.NumberFormat or Intl.DateTimeFormat is expensive, and calling format() in a tight loop with a new formatter each time adds up. Create the formatter once, outside the loop, and reuse it.

```js
const money = new Intl.NumberFormat("en-US", {
  style: "currency",
  currency: "USD",
});
const labels = prices.map((price) => money.format(price));
```

## 137: How do you avoid slow regular expressions in hot paths?

Create regex literals once, outside the loop or function that runs often. Avoid nested quantifiers such as (a+)+, which can cause catastrophic backtracking on certain input. Test patterns with long, unusual inputs before shipping them.

## 138: How do you choose between memory, IndexedDB, and the Cache API for caching?

An in-memory Map is the fastest to read, but it's lost on reload. IndexedDB stores structured data across sessions, and its reads are asynchronous. The Cache API stores HTTP responses for fetch(). Choose by data type, and measure read time with your real data size.

## 139: A dashboard with a 50,000-row table freezes when you filter it. How do you approach it?

Measure first with the Performance panel to see whether the time goes to filtering, rendering, or layout. Debounce the filter input, and move the filtering into a worker if it's heavy. Virtualize the table so only visible rows are rendered, and memoize derived data so unchanged results aren't recalculated.

## 140: INP is poor only on mobile after you add a chat widget. What do you do?

Check field data split by device to confirm the pattern. Profile with CPU throttling and use Long Animation Frames entries to find the widget's scripts. Load the widget after the first interaction or during idle time, and use a lightweight placeholder that opens the real widget on demand. Measure INP before and after, and work with the vendor on their script cost.

## 141: A single-page app gets slower after an hour of use. How do you find the cause?

Watch the Performance monitor for rising heap size, DOM node count, and listener count while you navigate. Take heap snapshots at the start and after several navigations, and compare them. Look for timers, intervals, global caches, and listeners that aren't removed. Make caches bounded, and clean up in teardown.

## 142: Why can a scroll-heavy page stutter on low-end Android phones?

Scroll handlers that run on the main thread, layout reads, large paint areas, and big unoptimized images all compete for a slow CPU and GPU. Use passive listeners and requestAnimationFrame, animate with transform and opacity, and reduce the area that repaints. Serve images at the size they're shown.

## 143: How does img.decode() help with image-heavy pages?

img.decode() returns a promise that resolves when the image is decoded and ready to paint. Calling it before you insert the image into the page lets the decode happen off the critical path, so the frame that shows the image doesn't stall. Pair it with correct sizes from srcset.

```js
const img = new Image();
img.src = "/photos/large.jpg";
await img.decode();
gallery.append(img);
```

## 144: What does JSON.stringify on every state change cost?

Serializing the full state on each change costs time proportional to its size, and the result is then copied or parsed again. In a busy UI, this runs many times per second. Send only the changed parts, batch changes, or keep state in a form that doesn't need serializing on each update.

## 145: How do you keep a single-page app's route change fast?

Prefetch the code for likely routes, and keep the old view on screen until the new data is ready, so the user never sees a blank page. Update only the parts of the DOM that change. The View Transitions API, where supported, can animate the change with less custom work, but keep the DOM update itself small.

## 146: Why measure the 75th percentile instead of the average?

An average hides slow experiences, because a few very slow visits are diluted by many fast ones. The 75th percentile matches how Core Web Vitals are judged. Also check the 95th percentile when you care about the slowest users, such as those on poor devices or networks.

## 147: How do you test an INP fix before you ship it?

Write an interaction test with a browser automation tool, click the element, and record the INP or the main thread time for that click. Run it under CPU throttling and compare it with the baseline from the same setup. After release, confirm the change in field data, and if you can, roll it out behind a flag to a share of users first.

## 148: How do you catch bundle size regressions?

Report the size of each bundle in CI, including gzip or Brotli size, and compare it with the main branch. A bundle analyzer shows which packages grew. Set a limit on the gzipped size of the entry bundle, and fail the build when a change goes over it.

## 149: How do you plan a main thread budget for a large app?

Start with a target such as INP under 200 ms for each interaction, and work back to a budget for each step: input handling, state updates, rendering, and any third-party code. Keep individual tasks under 50 ms. Assign each feature team a share of the budget, so one team's code can't take all of it.

## 150: How do you keep performance from regressing over time?

Combine three things: field monitoring with alerts on the 75th percentile of INP and LCP, lab checks and budgets in CI, and a regular review of the biggest long tasks. Make performance part of code review, and record each fix with its before and after numbers so the team knows what worked.
