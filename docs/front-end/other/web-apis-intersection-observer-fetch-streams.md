# Web APIs (Intersection Observer, Fetch, Streams) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about browser Web APIs: 50 easy, 50 moderate and 50 advanced. It covers the Fetch API, the Streams API, Intersection Observer, and briefly ResizeObserver, MutationObserver and AbortController. The answers target the current browser APIs as documented on MDN in 2026, and the examples run in modern Chromium, Firefox and Safari unless a note says otherwise.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the Fetch API?](#1-what-is-the-fetch-api)
- [2: What does fetch return?](#2-what-does-fetch-return)
- [3: Does fetch reject when the server returns a 404 or 500 status?](#3-does-fetch-reject-when-the-server-returns-a-404-or-500-status)
- [4: What does the ok property on a Response mean?](#4-what-does-the-ok-property-on-a-response-mean)
- [5: How do you send a POST request with a JSON body?](#5-how-do-you-send-a-post-request-with-a-json-body)
- [6: What is the difference between response.json() and response.text()?](#6-what-is-the-difference-between-responsejson-and-responsetext)
- [7: What happens if you read the same response body twice?](#7-what-happens-if-you-read-the-same-response-body-twice)
- [8: What are the Headers object and how do you read a response header?](#8-what-are-the-headers-object-and-how-do-you-read-a-response-header)
- [9: How do you set request headers with fetch?](#9-how-do-you-set-request-headers-with-fetch)
- [10: What does the method option do in fetch?](#10-what-does-the-method-option-do-in-fetch)
- [11: How do you send query parameters with fetch?](#11-how-do-you-send-query-parameters-with-fetch)
- [12: How do you send form data with fetch?](#12-how-do-you-send-form-data-with-fetch)
- [13: What is the default value of the credentials option in fetch?](#13-what-is-the-default-value-of-the-credentials-option-in-fetch)
- [14: What does the cache option do in fetch?](#14-what-does-the-cache-option-do-in-fetch)
- [15: What is a CORS error in fetch?](#15-what-is-a-cors-error-in-fetch)
- [16: Why does a fetch call sometimes trigger a preflight request?](#16-why-does-a-fetch-call-sometimes-trigger-a-preflight-request)
- [17: What is the Request object?](#17-what-is-the-request-object)
- [18: How do you read the response status text and status code?](#18-how-do-you-read-the-response-status-text-and-status-code)
- [19: How do you parse a response with a known text format, such as CSV or HTML?](#19-how-do-you-parse-a-response-with-a-known-text-format-such-as-csv-or-html)
- [20: What is the Blob type and how do you get one from fetch?](#20-what-is-the-blob-type-and-how-do-you-get-one-from-fetch)
- [21: How do you read the body as bytes?](#21-how-do-you-read-the-body-as-bytes)
- [22: What is AbortController?](#22-what-is-abortcontroller)
- [23: How do you cancel a fetch request after a timeout?](#23-how-do-you-cancel-a-fetch-request-after-a-timeout)
- [24: What error does fetch throw when a request is aborted?](#24-what-error-does-fetch-throw-when-a-request-is-aborted)
- [25: What is the IntersectionObserver API?](#25-what-is-the-intersectionobserver-api)
- [26: How do you create and start an Intersection Observer?](#26-how-do-you-create-and-start-an-intersection-observer)
- [27: What is in an IntersectionObserverEntry?](#27-what-is-in-an-intersectionobserverentry)
- [28: What do the root, rootMargin and threshold options do?](#28-what-do-the-root-rootmargin-and-threshold-options-do)
- [29: What is the default threshold for an Intersection Observer?](#29-what-is-the-default-threshold-for-an-intersection-observer)
- [30: How do you stop observing an element?](#30-how-do-you-stop-observing-an-element)
- [31: How do you use an Intersection Observer to lazy load images?](#31-how-do-you-use-an-intersection-observer-to-lazy-load-images)
- [32: How do you build infinite scroll with Intersection Observer?](#32-how-do-you-build-infinite-scroll-with-intersection-observer)
- [33: What is ResizeObserver?](#33-what-is-resizeobserver)
- [34: How do you read the new size in a ResizeObserver callback?](#34-how-do-you-read-the-new-size-in-a-resizeobserver-callback)
- [35: What is MutationObserver?](#35-what-is-mutationobserver)
- [36: How do you use MutationObserver?](#36-how-do-you-use-mutationobserver)
- [37: What options can you pass to MutationObserver observe?](#37-what-options-can-you-pass-to-mutationobserver-observe)
- [38: Are MutationObserver callbacks run synchronously?](#38-are-mutationobserver-callbacks-run-synchronously)
- [39: What does takeRecords do on a MutationObserver?](#39-what-does-takerecords-do-on-a-mutationobserver)
- [40: What is the difference between the Streams API and fetch?](#40-what-is-the-difference-between-the-streams-api-and-fetch)
- [41: What is a ReadableStream?](#41-what-is-a-readablestream)
- [42: How do you read a fetch response in chunks?](#42-how-do-you-read-a-fetch-response-in-chunks)
- [43: How do you turn a stream of bytes into text?](#43-how-do-you-turn-a-stream-of-bytes-into-text)
- [44: What does pipeThrough do?](#44-what-does-pipethrough-do)
- [45: What does pipeTo do?](#45-what-does-pipeto-do)
- [46: What is a stream used for in fetch?](#46-what-is-a-stream-used-for-in-fetch)
- [47: How do you show download progress with fetch?](#47-how-do-you-show-download-progress-with-fetch)
- [48: What is the difference between a readable stream and a writable stream?](#48-what-is-the-difference-between-a-readable-stream-and-a-writable-stream)
- [49: What is a stream's backpressure?](#49-what-is-a-streams-backpressure)
- [50: What is an Intersection Observer used for beyond lazy loading?](#50-what-is-an-intersection-observer-used-for-beyond-lazy-loading)

### Moderate Questions (51-100)

- [51: How do you cancel a fetch when a component unmounts or the user navigates away?](#51-how-do-you-cancel-a-fetch-when-a-component-unmounts-or-the-user-navigates-away)
- [52: How do you combine two abort signals into one?](#52-how-do-you-combine-two-abort-signals-into-one)
- [53: How do you retry a failed fetch with exponential backoff?](#53-how-do-you-retry-a-failed-fetch-with-exponential-backoff)
- [54: How do you handle a race condition when the user types and each keystroke starts a fetch?](#54-how-do-you-handle-a-race-condition-when-the-user-types-and-each-keystroke-starts-a-fetch)
- [55: How do you parse the error body that an API sends with a 4xx status?](#55-how-do-you-parse-the-error-body-that-an-api-sends-with-a-4xx-status)
- [56: How do you send a request and get a response that is not JSON?](#56-how-do-you-send-a-request-and-get-a-response-that-is-not-json)
- [57: What is the keepalive option in fetch?](#57-what-is-the-keepalive-option-in-fetch)
- [58: What is the navigator.sendBeacon method and how does it compare to fetch with keepalive?](#58-what-is-the-navigatorsendbeacon-method-and-how-does-it-compare-to-fetch-with-keepalive)
- [59: What does the redirect option do in fetch?](#59-what-does-the-redirect-option-do-in-fetch)
- [60: What is Subresource Integrity and how does it relate to fetch?](#60-what-is-subresource-integrity-and-how-does-it-relate-to-fetch)
- [61: How do you use the Cache-Control and ETag headers with fetch?](#61-how-do-you-use-the-cache-control-and-etag-headers-with-fetch)
- [62: How do you write a small fetch wrapper that sets a base URL and JSON headers?](#62-how-do-you-write-a-small-fetch-wrapper-that-sets-a-base-url-and-json-headers)
- [63: How do you load several URLs in parallel and keep the ones that succeed?](#63-how-do-you-load-several-urls-in-parallel-and-keep-the-ones-that-succeed)
- [64: How do you limit the number of fetch requests running at the same time?](#64-how-do-you-limit-the-number-of-fetch-requests-running-at-the-same-time)
- [65: What is the difference between EventSource and fetch streaming for server-sent events?](#65-what-is-the-difference-between-eventsource-and-fetch-streaming-for-server-sent-events)
- [66: How do you read newline-delimited JSON (NDJSON) from a fetch stream?](#66-how-do-you-read-newline-delimited-json-ndjson-from-a-fetch-stream)
- [67: What is a TransformStream?](#67-what-is-a-transformstream)
- [68: What is the difference between a TransformStream and a WritableStream?](#68-what-is-the-difference-between-a-transformstream-and-a-writablestream)
- [69: How do you compress a request body with streams?](#69-how-do-you-compress-a-request-body-with-streams)
- [70: How do you decompress a response with streams?](#70-how-do-you-decompress-a-response-with-streams)
- [71: How do you cancel a stream?](#71-how-do-you-cancel-a-stream)
- [72: How do you create your own ReadableStream?](#72-how-do-you-create-your-own-readablestream)
- [73: What is the highWaterMark option?](#73-what-is-the-highwatermark-option)
- [74: What is the difference between a default reader and a BYOB reader?](#74-what-is-the-difference-between-a-default-reader-and-a-byob-reader)
- [75: How do you use IntersectionObserver with multiple thresholds?](#75-how-do-you-use-intersectionobserver-with-multiple-thresholds)
- [76: How do you read a large file in chunks and write it to disk with the File System Access API?](#76-how-do-you-read-a-large-file-in-chunks-and-write-it-to-disk-with-the-file-system-access-api)
- [77: What happens to a pipeTo call if you abort it?](#77-what-happens-to-a-pipeto-call-if-you-abort-it)
- [78: How do you use an Intersection Observer to detect a sticky element that has started to stick?](#78-how-do-you-use-an-intersection-observer-to-detect-a-sticky-element-that-has-started-to-stick)
- [79: Why do you need to observe a sentinel element for an Intersection Observer instead of the target when you want to know about an element that is off screen?](#79-why-do-you-need-to-observe-a-sentinel-element-for-an-intersection-observer-instead-of-the-target-when-you-want-to-know-about-an-element-that-is-off-screen)
- [80: How do you track element visibility inside a scrolling div instead of the page?](#80-how-do-you-track-element-visibility-inside-a-scrolling-div-instead-of-the-page)
- [81: What is the ResizeObserver loop limit exceeded error?](#81-what-is-the-resizeobserver-loop-limit-exceeded-error)
- [82: Why is a ResizeObserver better than the window resize event for a component?](#82-why-is-a-resizeobserver-better-than-the-window-resize-event-for-a-component)
- [83: How do you draw a canvas at the correct resolution with ResizeObserver?](#83-how-do-you-draw-a-canvas-at-the-correct-resolution-with-resizeobserver)
- [84: Does ResizeObserver fire when an element is first observed?](#84-does-resizeobserver-fire-when-an-element-is-first-observed)
- [85: How do you watch for elements that third-party scripts add to the page?](#85-how-do-you-watch-for-elements-that-third-party-scripts-add-to-the-page)
- [86: What is the cost of MutationObserver with subtree set to true?](#86-what-is-the-cost-of-mutationobserver-with-subtree-set-to-true)
- [87: Can a MutationObserver see changes inside a shadow DOM?](#87-can-a-mutationobserver-see-changes-inside-a-shadow-dom)
- [88: How do you use MutationObserver to wait for an element to appear?](#88-how-do-you-use-mutationobserver-to-wait-for-an-element-to-appear)
- [89: What is the attributeFilter option in MutationObserver?](#89-what-is-the-attributefilter-option-in-mutationobserver)
- [90: How does an AbortSignal work with addEventListener?](#90-how-does-an-abortsignal-work-with-addeventlistener)
- [91: How do you read a Server-Sent Events stream with fetch and a POST request?](#91-how-do-you-read-a-server-sent-events-stream-with-fetch-and-a-post-request)
- [92: How do you read an HTTP response body as a stream of JSON objects when the server sends a JSON array?](#92-how-do-you-read-an-http-response-body-as-a-stream-of-json-objects-when-the-server-sends-a-json-array)
- [93: What is the main difference between response.json() and reading the stream yourself?](#93-what-is-the-main-difference-between-responsejson-and-reading-the-stream-yourself)
- [94: How do you handle an error in the middle of a stream?](#94-how-do-you-handle-an-error-in-the-middle-of-a-stream)
- [95: What does controller.error do in a custom ReadableStream?](#95-what-does-controllererror-do-in-a-custom-readablestream)
- [96: How do you tell whether a fetch response body is streamed or fully buffered?](#96-how-do-you-tell-whether-a-fetch-response-body-is-streamed-or-fully-buffered)
- [97: How do you add a timeout to a stream read?](#97-how-do-you-add-a-timeout-to-a-stream-read)
- [98: What is a WritableStream and how do you write to it?](#98-what-is-a-writablestream-and-how-do-you-write-to-it)
- [99: How do you create a custom WritableStream that logs each chunk?](#99-how-do-you-create-a-custom-writablestream-that-logs-each-chunk)
- [100: How does a Blob relate to the Streams API?](#100-how-does-a-blob-relate-to-the-streams-api)

### Advanced Questions (101-150)

- [101: How does the browser handle concurrent fetch requests to the same host?](#101-how-does-the-browser-handle-concurrent-fetch-requests-to-the-same-host)
- [102: What does the priority option in fetch do?](#102-what-does-the-priority-option-in-fetch-do)
- [103: What is an opaque response, and when does it happen?](#103-what-is-an-opaque-response-and-when-does-it-happen)
- [104: What are the differences between the cors, no-cors and same-origin modes in fetch?](#104-what-are-the-differences-between-the-cors-no-cors-and-same-origin-modes-in-fetch)
- [105: How do Sec-Fetch headers help a server defend against cross-site requests?](#105-how-do-sec-fetch-headers-help-a-server-defend-against-cross-site-requests)
- [106: How does a service worker use fetch to control network requests?](#106-how-does-a-service-worker-use-fetch-to-control-network-requests)
- [107: How can a service worker stream a response it builds itself?](#107-how-can-a-service-worker-stream-a-response-it-builds-itself)
- [108: What is the difference between the Cache API and the HTTP cache?](#108-what-is-the-difference-between-the-cache-api-and-the-http-cache)
- [109: How does AbortSignal.abort(reason) pass information to the listener?](#109-how-does-abortsignalabortreason-pass-information-to-the-listener)
- [110: How do you propagate cancellation through a chain of streams?](#110-how-do-you-propagate-cancellation-through-a-chain-of-streams)
- [111: What does the preventClose option do in pipeTo?](#111-what-does-the-preventclose-option-do-in-pipeto)
- [112: What does tee() do on a ReadableStream?](#112-what-does-tee-do-on-a-readablestream)
- [113: What is a transferable stream and how does it help?](#113-what-is-a-transferable-stream-and-how-does-it-help)
- [114: How do Web Streams differ from Node.js streams?](#114-how-do-web-streams-differ-from-nodejs-streams)
- [115: How does React use streaming to render HTML on the server?](#115-how-does-react-use-streaming-to-render-html-on-the-server)
- [116: How does the fetch priority of an image differ from the priority of a fetch call?](#116-how-does-the-fetch-priority-of-an-image-differ-from-the-priority-of-a-fetch-call)
- [117: What is IntersectionObserver v2 and what is trackVisibility?](#117-what-is-intersectionobserver-v2-and-what-is-trackvisibility)
- [118: Why can an Intersection Observer callback run late, and how do you measure the real delay?](#118-why-can-an-intersection-observer-callback-run-late-and-how-do-you-measure-the-real-delay)
- [119: What are the performance risks of ResizeObserver on a large page?](#119-what-are-the-performance-risks-of-resizeobserver-on-a-large-page)
- [120: How do you test code that uses IntersectionObserver or ResizeObserver in a unit test?](#120-how-do-you-test-code-that-uses-intersectionobserver-or-resizeobserver-in-a-unit-test)
- [121: How do you test fetch-based code without hitting a real server?](#121-how-do-you-test-fetch-based-code-without-hitting-a-real-server)
- [122: How do you make a fetch call with a custom Response timeout that also covers reading the body?](#122-how-do-you-make-a-fetch-call-with-a-custom-response-timeout-that-also-covers-reading-the-body)
- [123: What is the duplex option for streaming request bodies, and what are its limits?](#123-what-is-the-duplex-option-for-streaming-request-bodies-and-what-are-its-limits)
- [124: How do you upload a file with progress reporting using fetch?](#124-how-do-you-upload-a-file-with-progress-reporting-using-fetch)
- [125: What is an HTTP/2 push, and why do browsers and servers no longer rely on it?](#125-what-is-an-http2-push-and-why-do-browsers-and-servers-no-longer-rely-on-it)
- [126: How do you design a robust API client that handles auth refresh, retries and cancellation?](#126-how-do-you-design-a-robust-api-client-that-handles-auth-refresh-retries-and-cancellation)
- [127: Why can a stale response cause bugs even when you abort old requests?](#127-why-can-a-stale-response-cause-bugs-even-when-you-abort-old-requests)
- [128: How do you deduplicate identical in-flight fetch requests?](#128-how-do-you-deduplicate-identical-in-flight-fetch-requests)
- [129: What is the difference between HTTP caching and application-level caching with fetch?](#129-what-is-the-difference-between-http-caching-and-application-level-caching-with-fetch)
- [130: How do you implement stale-while-revalidate with the Cache API?](#130-how-do-you-implement-stale-while-revalidate-with-the-cache-api)
- [131: What happens to a ReadableStream when the consumer stops reading?](#131-what-happens-to-a-readablestream-when-the-consumer-stops-reading)
- [132: How does backpressure work with a network response you pipe into a slow writer?](#132-how-does-backpressure-work-with-a-network-response-you-pipe-into-a-slow-writer)
- [133: What is the difference between pipeTo and manual read and write loops?](#133-what-is-the-difference-between-pipeto-and-manual-read-and-write-loops)
- [134: How do you test a custom TransformStream?](#134-how-do-you-test-a-custom-transformstream)
- [135: What is the performance cost of a fetch that returns many small chunks?](#135-what-is-the-performance-cost-of-a-fetch-that-returns-many-small-chunks)
- [136: How do you use IntersectionObserver for analytics with fewer false events?](#136-how-do-you-use-intersectionobserver-for-analytics-with-fewer-false-events)
- [137: How can an Intersection Observer cause unexpected behavior inside iframes or with transforms?](#137-how-can-an-intersection-observer-cause-unexpected-behavior-inside-iframes-or-with-transforms)
- [138: How do you make sure a MutationObserver does not cause an infinite loop?](#138-how-do-you-make-sure-a-mutationobserver-does-not-cause-an-infinite-loop)
- [139: What is the difference between a MutationObserver callback and a ResizeObserver callback timing?](#139-what-is-the-difference-between-a-mutationobserver-callback-and-a-resizeobserver-callback-timing)
- [140: How do you clean up all observers and fetches when a single-page app route changes?](#140-how-do-you-clean-up-all-observers-and-fetches-when-a-single-page-app-route-changes)
- [141: How do you avoid blocking the main thread when a stream parses large JSON?](#141-how-do-you-avoid-blocking-the-main-thread-when-a-stream-parses-large-json)
- [142: How does an AbortSignal help when fetch is used inside a Web Worker?](#142-how-does-an-abortsignal-help-when-fetch-is-used-inside-a-web-worker)
- [143: How do you handle a fetch response that returns 200 but with an error inside the JSON body?](#143-how-do-you-handle-a-fetch-response-that-returns-200-but-with-an-error-inside-the-json-body)
- [144: What are the security risks of reading cross-origin responses with credentials?](#144-what-are-the-security-risks-of-reading-cross-origin-responses-with-credentials)
- [145: How does the Intersection Observer API affect privacy?](#145-how-does-the-intersection-observer-api-affect-privacy)
- [146: How do you choose between fetch streaming, WebSocket and Server-Sent Events for a live feed?](#146-how-do-you-choose-between-fetch-streaming-websocket-and-server-sent-events-for-a-live-feed)
- [147: What are the trade-offs of using fetch streaming in a service worker for a large HTML page?](#147-what-are-the-trade-offs-of-using-fetch-streaming-in-a-service-worker-for-a-large-html-page)
- [148: How do you handle a stream that never ends, such as a long-lived log feed?](#148-how-do-you-handle-a-stream-that-never-ends-such-as-a-long-lived-log-feed)
- [149: How do you debug a fetch request that fails only in production?](#149-how-do-you-debug-a-fetch-request-that-fails-only-in-production)
- [150: Which Web API should you choose to build an infinite list that shows many items with images and dynamic sizes?](#150-which-web-api-should-you-choose-to-build-an-infinite-list-that-shows-many-items-with-images-and-dynamic-sizes)

---

# Easy Questions (1-50)

## 1: What is the Fetch API?

The Fetch API is a browser interface for making HTTP requests. It replaces most uses of the older XMLHttpRequest object. You call `fetch(url, options)`, and it returns a Promise that resolves to a Response object.

## 2: What does fetch return?

`fetch()` returns a Promise that resolves to a `Response` object once the response headers arrive. The body is not read yet. You read the body with methods such as `response.json()` or `response.text()`, and those methods return their own Promises.

```js
const response = await fetch("/api/users");
const users = await response.json();
```

## 3: Does fetch reject when the server returns a 404 or 500 status?

No. A Promise from `fetch()` only rejects on network failures, such as no connection, DNS failure or a blocked request. HTTP error statuses still resolve. You must check `response.ok` or `response.status` yourself.

```js
const response = await fetch("/api/users/999");
if (!response.ok) {
  throw new Error(`Request failed with status ${response.status}`);
}
```

## 4: What does the ok property on a Response mean?

`response.ok` is `true` when the status code is in the range 200 to 299. It is `false` for every other status, including redirects that were not followed.

## 5: How do you send a POST request with a JSON body?

Pass a `method`, a `headers` object with the Content-Type set, and a body that is a JSON string.

```js
const response = await fetch("/api/users", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ name: "Ada" }),
});
const created = await response.json();
```

## 6: What is the difference between response.json() and response.text()?

`response.json()` reads the body and parses it as JSON. `response.text()` reads the body as a string. You can call only one of these body-reading methods on a given response, because the body can be read only once.

## 7: What happens if you read the same response body twice?

The second read fails with a TypeError saying the body has already been used. If you need the body twice, call `response.clone()` before the first read. The clone has its own copy of the body stream.

```js
const response = await fetch("/api/data");
const copy = response.clone();
const json = await response.json();
const text = await copy.text();
```

## 8: What are the Headers object and how do you read a response header?

The `Headers` object holds HTTP header names and values. Header names are case-insensitive. You read a response header with `response.headers.get('content-type')`.

## 9: How do you set request headers with fetch?

Pass a plain object or a `Headers` instance in the `headers` option. A `Headers` instance is useful when you build headers in several places.

```js
const headers = new Headers({ Accept: "application/json" });
headers.set("Authorization", `Bearer ${token}`);
const response = await fetch("/api/me", { headers });
```

## 10: What does the method option do in fetch?

The `method` option sets the HTTP verb such as GET, POST, PUT, PATCH or DELETE. GET is the default. A GET or HEAD request cannot have a body.

## 11: How do you send query parameters with fetch?

Build the query string with `URLSearchParams` or the `URL` object. Do not join strings by hand, because you then have to encode values yourself.

```js
const url = new URL("/api/search", window.location.origin);
url.searchParams.set("q", "web apis");
url.searchParams.set("page", "2");
const response = await fetch(url);
```

## 12: How do you send form data with fetch?

Pass a `FormData` object as the body. The browser sets the correct multipart Content-Type header with the boundary. Do not set that header yourself.

```js
const form = new FormData(document.querySelector("form"));
await fetch("/api/contact", { method: "POST", body: form });
```

## 13: What is the default value of the credentials option in fetch?

The default is `'same-origin'`. Cookies are sent only to the same origin as the page. Use `'include'` to send cookies to cross-origin endpoints too, and that only works when the server sends the right CORS headers.

## 14: What does the cache option do in fetch?

The `cache` option controls how the browser uses its HTTP cache. Values include `'default'`, `'no-store'`, `'reload'` and `'force-cache'`. Use `'no-store'` for data that must always come from the network.

## 15: What is a CORS error in fetch?

A CORS error happens when the browser blocks a cross-origin response because the server did not send an allowing `Access-Control-Allow-Origin` header. The code does not see a status code in this case. The fetch Promise rejects with a TypeError, and the browser console shows the CORS message.

## 16: Why does a fetch call sometimes trigger a preflight request?

A preflight is an automatic OPTIONS request sent before a cross-origin request that is not a simple request. Requests with methods such as PUT or DELETE, or with headers such as Authorization or a JSON Content-Type, usually trigger one. The server must answer the preflight with the right CORS headers.

## 17: What is the Request object?

A `Request` object represents an HTTP request. You can create one with `new Request(url, options)` and pass it to `fetch()`. It is useful when you want to reuse a request, or pass it to a function that builds it before sending.

## 18: How do you read the response status text and status code?

Use `response.status` for the numeric code, such as 200 or 404. Use `response.statusText` for the reason phrase. HTTP/2 and HTTP/3 may send an empty `statusText`, so do not depend on it.

## 19: How do you parse a response with a known text format, such as CSV or HTML?

Call `response.text()` and parse the string. For HTML, use `DOMParser`. For CSV, use a parser library or a simple split on lines.

```js
const html = await (await fetch("/fragment.html")).text();
const doc = new DOMParser().parseFromString(html, "text/html");
```

## 20: What is the Blob type and how do you get one from fetch?

A `Blob` is a file-like object of raw bytes. Call `response.blob()` to read the body as a Blob. This is useful for images, downloads and files.

```js
const blob = await (await fetch("/photo.jpg")).blob();
const url = URL.createObjectURL(blob);
```

## 21: How do you read the body as bytes?

Use `response.arrayBuffer()` to get an `ArrayBuffer`, then wrap it in a `Uint8Array` if you need to read individual bytes. Check browser support before you use newer shortcuts for this.

## 22: What is AbortController?

`AbortController` is an object with a `signal` property. Call `controller.abort()` to cancel the work that uses the signal. Fetch, and many other Web APIs, accept a signal in their options.

```js
const controller = new AbortController();
const response = fetch("/api/slow", { signal: controller.signal });
controller.abort();
```

## 23: How do you cancel a fetch request after a timeout?

The simplest way is `AbortSignal.timeout(ms)`. It returns a signal that aborts after the given number of milliseconds. Pass it as the `signal` option.

```js
try {
  const response = await fetch("/api/report", {
    signal: AbortSignal.timeout(5000),
  });
} catch (error) {
  if (error.name === "TimeoutError") {
    console.log("The request took longer than 5 seconds");
  }
}
```

## 24: What error does fetch throw when a request is aborted?

When the signal aborts, the promise rejects with an `AbortError` DOMException. When the signal came from `AbortSignal.timeout()`, the error is a `TimeoutError` DOMException. Check `error.name` to tell them apart.

## 25: What is the IntersectionObserver API?

`IntersectionObserver` tells you when an element enters or leaves the visible area of a root element, which is the viewport by default. It runs its callback off the main scroll path, so it is much cheaper than listening to the scroll event and calling getBoundingClientRect on every scroll.

## 26: How do you create and start an Intersection Observer?

Create the observer with a callback, then call `observe()` on each element you want to watch.

```js
const observer = new IntersectionObserver((entries) => {
  for (const entry of entries) {
    console.log(entry.target.id, entry.isIntersecting);
  }
});
observer.observe(document.querySelector("#hero"));
```

## 27: What is in an IntersectionObserverEntry?

Each entry has `target`, which is the observed element. It also has `isIntersecting`, `intersectionRatio` (a number from 0 to 1), `boundingClientRect`, `intersectionRect`, `rootBounds` and `time`. Use `isIntersecting` for a yes or no check.

## 28: What do the root, rootMargin and threshold options do?

`root` is the element used as the viewport. `null` means the browser viewport. `rootMargin` grows or shrinks the root box, using CSS margin syntax, such as `'0px 0px 200px 0px'` to trigger 200 pixels before the element shows. `threshold` is the ratio, or list of ratios, of the target that must be visible before the callback runs.

## 29: What is the default threshold for an Intersection Observer?

The default threshold is `0`. The callback runs as soon as even one pixel of the target enters or leaves the root.

## 30: How do you stop observing an element?

Call `observer.unobserve(element)` to stop watching one element. Call `observer.disconnect()` to stop watching all elements. Use `disconnect()` when the component that created the observer is removed.

## 31: How do you use an Intersection Observer to lazy load images?

Put the real image URL in a `data-src` attribute, and observe the image. When it intersects, copy the URL into `src` and stop observing. Modern browsers also support the `loading="lazy"` attribute on img elements, which often removes the need for custom code.

```js
const observer = new IntersectionObserver(
  (entries, obs) => {
    for (const entry of entries) {
      if (!entry.isIntersecting) continue;
      entry.target.src = entry.target.dataset.src;
      obs.unobserve(entry.target);
    }
  },
  { rootMargin: "200px" },
);

document
  .querySelectorAll("img[data-src]")
  .forEach((img) => observer.observe(img));
```

## 32: How do you build infinite scroll with Intersection Observer?

Put a sentinel element at the end of the list. When the sentinel intersects, load the next page and append the items. Then keep the sentinel at the bottom. This avoids scroll event handlers.

## 33: What is ResizeObserver?

`ResizeObserver` calls a callback when the size of an observed element changes. It can detect changes caused by the window size, CSS, or content changes. It replaces the common pattern of listening to the window resize event for individual elements.

## 34: How do you read the new size in a ResizeObserver callback?

Each entry has a `contentRect` with `width` and `height`. The entry also has `borderBoxSize` and `contentBoxSize`, which are arrays of size objects. `contentRect` does not include padding or borders, so prefer `borderBoxSize` when you need the full box.

```js
const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const [size] = entry.borderBoxSize;
    console.log(size.inlineSize, size.blockSize);
  }
});
observer.observe(document.querySelector(".panel"));
```

## 35: What is MutationObserver?

`MutationObserver` watches changes to the DOM. You can watch child elements being added or removed, attribute changes, and text changes. The callback receives a list of mutation records after the changes are made, in batches.

## 36: How do you use MutationObserver?

Create the observer with a callback. Then call `observe(target, options)` with the options that describe what to watch.

```js
const observer = new MutationObserver((mutations) => {
  for (const mutation of mutations) {
    console.log(mutation.type, mutation.target);
  }
});
observer.observe(document.body, { childList: true, subtree: true });
```

## 37: What options can you pass to MutationObserver observe?

Common options are `childList`, `attributes`, `characterData`, and `subtree`. Use `attributeFilter` with an array of attribute names to limit attribute watching. Use `attributeOldValue` or `characterDataOldValue` to get the old value in the record.

## 38: Are MutationObserver callbacks run synchronously?

No. The callback is queued as a microtask after the DOM changes. It runs after the current script finishes, but before the browser paints. Several changes in one task are delivered together in one callback.

## 39: What does takeRecords do on a MutationObserver?

`observer.takeRecords()` returns the pending mutation records right away and empties the queue. This is useful before you disconnect the observer if you still need to handle the last changes.

## 40: What is the difference between the Streams API and fetch?

Fetch gives you a Response. The body of that Response is a `ReadableStream`. The Streams API is the general tool for reading, writing and transforming data in chunks. You can use it with fetch, files, Blobs, or your own data source.

## 41: What is a ReadableStream?

A `ReadableStream` is a source of data that arrives in chunks. You read the chunks one by one, instead of waiting for the whole body. The `response.body` property of a fetch Response is a ReadableStream, or `null` when there is no body.

## 42: How do you read a fetch response in chunks?

Get a reader with `response.body.getReader()`. Call `reader.read()` in a loop. Each call returns an object with `done` and `value`. The `value` is a `Uint8Array` chunk.

```js
const response = await fetch("/large-file.txt");
const reader = response.body.getReader();

while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  console.log("Got chunk of", value.length, "bytes");
}
```

## 43: How do you turn a stream of bytes into text?

Use `TextDecoder` with the `stream: true` option for each chunk, then call `decode()` with no arguments at the end. This handles multi-byte characters that are split across two chunks. You can also pipe through `TextDecoderStream`.

```js
const response = await fetch("/notes.txt");
const textStream = response.body.pipeThrough(new TextDecoderStream());
const text = await new Response(textStream).text();
```

## 44: What does pipeThrough do?

`pipeThrough(transform)` sends the chunks of a stream through a transform stream, and returns the readable side of the transform. You can chain several transforms. For example, you can decode text and then compress it.

## 45: What does pipeTo do?

`pipeTo(writable)` reads from a ReadableStream and writes every chunk to a WritableStream. It returns a Promise that resolves when the whole stream is copied, or rejects on an error.

## 46: What is a stream used for in fetch?

Streams let you process a response while it is still arriving. You can show progress, parse a big JSON-lines file line by line, or decode video. Without streams, you must wait for the full body before you can work with it.

## 47: How do you show download progress with fetch?

Read the body with a reader and count the bytes. Read the `Content-Length` header to get the total size. Note that some servers compress the response, and then the length you read is the compressed size, not the final size.

```js
const response = await fetch("/data.bin");
const total = Number(response.headers.get("content-length"));
const reader = response.body.getReader();
let received = 0;

while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  received += value.length;
  console.log(`${received} of ${total} bytes`);
}
```

## 48: What is the difference between a readable stream and a writable stream?

A readable stream is a source. You pull data out of it with a reader. A writable stream is a sink. You push data into it with a writer. A transform stream has both, and it changes the data between them.

## 49: What is a stream's backpressure?

Backpressure means the consumer tells the producer to slow down when it cannot keep up. In the Streams API, a readable stream only pulls more chunks when there is room in its queue. A writer waits on the `ready` promise when the writable side is full. This stops memory from growing without limit.

## 50: What is an Intersection Observer used for beyond lazy loading?

Common uses are analytics for ads or content views, triggering animations when a section scrolls into view, pausing videos that are off screen, and deciding when to load more items in a list. The API is also used to check if a sticky header has started to stick.

# Moderate Questions (51-100)

## 51: How do you cancel a fetch when a component unmounts or the user navigates away?

Create an `AbortController` when the request starts, and call `abort()` in the cleanup step. In React, that is the cleanup function of `useEffect`. The pending fetch rejects with an `AbortError`, and you should ignore that error in your code.

```js
const controller = new AbortController();

fetch("/api/profile", { signal: controller.signal })
  .then((res) => res.json())
  .then(render)
  .catch((err) => {
    if (err.name !== "AbortError") throw err;
  });

// later, on unmount or navigation:
controller.abort();
```

## 52: How do you combine two abort signals into one?

Use `AbortSignal.any([signalA, signalB])`. The combined signal aborts when any of the inputs aborts. This is useful when you want both a user cancel button and a timeout. Support is in all major browsers since 2024, but older Safari versions lack it.

```js
const userCancel = new AbortController();
const signal = AbortSignal.any([userCancel.signal, AbortSignal.timeout(8000)]);
const response = await fetch("/api/export", { signal });
```

## 53: How do you retry a failed fetch with exponential backoff?

Wrap fetch in a loop. Wait a bit longer after each failure, such as 500 ms, then 1000 ms, then 2000 ms. Only retry errors that might go away, such as network errors, 429, and 5xx responses. Do not retry 4xx errors, because they will fail again.

```js
async function fetchWithRetry(url, options = {}, retries = 3) {
  for (let attempt = 0; ; attempt++) {
    try {
      const response = await fetch(url, options);
      if (response.ok || (response.status < 500 && response.status !== 429)) {
        return response;
      }
    } catch (error) {
      if (error.name === "AbortError" || attempt >= retries) throw error;
    }
    if (attempt >= retries) throw new Error(`Failed after ${retries} retries`);
    await new Promise((resolve) => setTimeout(resolve, 500 * 2 ** attempt));
  }
}
```

## 54: How do you handle a race condition when the user types and each keystroke starts a fetch?

Abort the previous request before you start a new one. Keep the controller in a variable. Without this, an old response that arrives late can overwrite the newer result.

```js
let controller;

async function search(term) {
  controller?.abort();
  controller = new AbortController();
  try {
    const res = await fetch(`/api/search?q=${encodeURIComponent(term)}`, {
      signal: controller.signal,
    });
    return await res.json();
  } catch (err) {
    if (err.name === "AbortError") return null;
    throw err;
  }
}
```

## 55: How do you parse the error body that an API sends with a 4xx status?

Check `response.ok` first. Then read the body, usually as JSON, and throw an error that includes the message. Guard the parse, because some errors come back as HTML or empty text.

```js
async function getJson(url) {
  const response = await fetch(url);
  if (!response.ok) {
    const body = await response.json().catch(() => ({}));
    throw new Error(body.message ?? `HTTP ${response.status}`);
  }
  return response.json();
}
```

## 56: How do you send a request and get a response that is not JSON?

Read the body with the method that matches the content. Use `text()` for plain text, `blob()` for files, and `arrayBuffer()` for binary data. Check the `Content-Type` header before you pick a method when the endpoint can return more than one type.

## 57: What is the keepalive option in fetch?

`keepalive: true` lets the request continue after the page is unloaded, such as when the user closes the tab. It is useful for sending analytics or final save data. The body size is limited, and the option does not work for every kind of request.

```js
window.addEventListener("pagehide", () => {
  fetch("/api/analytics", {
    method: "POST",
    body: JSON.stringify({ event: "leave" }),
    keepalive: true,
  });
});
```

## 58: What is the navigator.sendBeacon method and how does it compare to fetch with keepalive?

`navigator.sendBeacon(url, data)` queues a small POST request that the browser sends later, even after the page unloads. It can send only a POST, and it cannot read the response. Fetch with `keepalive` is more flexible because you can choose the method and headers, and you get a response.

## 59: What does the redirect option do in fetch?

The default is `'follow'`, which follows redirects automatically. `'error'` rejects when there is a redirect. `'manual'` returns the redirect response in opaque form in browsers, so you cannot read the new location. Use `'error'` when a redirect would be a security issue.

## 60: What is Subresource Integrity and how does it relate to fetch?

Subresource Integrity (SRI) lets you give a hash for a file. The browser checks the file against the hash before it runs it. Fetch accepts an `integrity` option with a hash string, such as `sha384-...`, and it rejects the response if the hash does not match.

```js
const response = await fetch("/app.js", {
  integrity: "sha384-abc123...",
});
```

## 61: How do you use the Cache-Control and ETag headers with fetch?

The browser caches responses based on `Cache-Control` headers from the server. For a response that can change, the server sends an `ETag`. The next request sends `If-None-Match` with that value, and the server can reply with 304 Not Modified. The browser then reuses the cached body. You do not need extra code for this in most cases.

## 62: How do you write a small fetch wrapper that sets a base URL and JSON headers?

Build a function that joins the base URL, sets default headers, and throws on errors. Keep the function small. Pass caller options through, and merge headers so that the caller can override them.

```js
const BASE = "https://api.example.com";

async function api(path, { body, headers, ...options } = {}) {
  const response = await fetch(new URL(path, BASE), {
    ...options,
    headers: {
      Accept: "application/json",
      ...(body && { "Content-Type": "application/json" }),
      ...headers,
    },
    body: body && JSON.stringify(body),
  });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.status === 204 ? null : response.json();
}
```

## 63: How do you load several URLs in parallel and keep the ones that succeed?

Use `Promise.allSettled()`. It waits for all promises and reports each result as `fulfilled` or `rejected`. `Promise.all()` rejects as soon as one request fails, which may not be what you want.

```js
const urls = ["/a.json", "/b.json", "/c.json"];
const results = await Promise.allSettled(
  urls.map((url) => fetch(url).then((r) => r.json())),
);
const data = results
  .filter((r) => r.status === "fulfilled")
  .map((r) => r.value);
```

## 64: How do you limit the number of fetch requests running at the same time?

Keep a counter of active requests, or use a small queue. Start the next request when one finishes. Browsers already limit connections per host, but a limit in your code helps when you fetch thousands of items.

## 65: What is the difference between EventSource and fetch streaming for server-sent events?

`EventSource` is built for server-sent events (SSE). It reconnects on its own, and it parses the event format for you. It can only send GET requests and cannot set custom headers. Fetch streaming lets you use POST, set headers, and parse the stream yourself, but you must handle reconnects.

## 66: How do you read newline-delimited JSON (NDJSON) from a fetch stream?

Decode the stream to text, split it on newlines, and keep the last partial line for the next chunk. Parse each complete line with `JSON.parse`. The example below uses a TransformStream to do this.

```js
function ndjsonStream() {
  let buffer = "";
  return new TransformStream({
    transform(chunk, controller) {
      buffer += chunk;
      const lines = buffer.split("\n");
      buffer = lines.pop();
      for (const line of lines) {
        if (line.trim()) controller.enqueue(JSON.parse(line));
      }
    },
    flush(controller) {
      if (buffer.trim()) controller.enqueue(JSON.parse(buffer));
    },
  });
}

const response = await fetch("/api/events.ndjson");
const records = response.body
  .pipeThrough(new TextDecoderStream())
  .pipeThrough(ndjsonStream());
const reader = records.getReader();
for (let r = await reader.read(); !r.done; r = await reader.read()) {
  console.log(r.value);
}
```

## 67: What is a TransformStream?

A `TransformStream` has a writable side and a readable side. Data written to the writable side goes through your `transform` function, and the result comes out of the readable side. You can use it to decode, parse, compress or filter data as it flows.

## 68: What is the difference between a TransformStream and a WritableStream?

A WritableStream is a sink. It ends at the data destination, such as a file or a network socket. A TransformStream changes data and then passes it on. You can use `pipeTo` with a WritableStream to finish a pipeline.

## 69: How do you compress a request body with streams?

Use `CompressionStream` in the browser or in Node.js. Pipe the body through it, then send the stream to fetch with `duplex: 'half'`. Check the server, because it must accept compressed request bodies.

```js
const compressed = new Blob(["some text"])
  .stream()
  .pipeThrough(new CompressionStream("gzip"));
await fetch("/api/logs", {
  method: "POST",
  headers: { "Content-Encoding": "gzip" },
  body: compressed,
  duplex: "half",
});
```

## 70: How do you decompress a response with streams?

Pipe the response body through `DecompressionStream`, and pass the format to the constructor. The server must send the bytes compressed in that format, and the `Content-Encoding` header should not ask the browser to decode them again.

```js
const response = await fetch("/data.json.gz");
const stream = response.body.pipeThrough(new DecompressionStream("gzip"));
const json = await new Response(stream).json();
```

## 71: How do you cancel a stream?

Call `reader.cancel(reason)` to stop reading and tell the source to release resources. The source's `cancel` method runs. In a fetch, this closes the network connection for the rest of the body.

## 72: How do you create your own ReadableStream?

Pass an object with a `start` or `pull` method to the constructor. Use the controller argument to `enqueue()` data and `close()` the stream. Use `pull` when you want the data to be created only when the consumer asks for it.

```js
const ticks = new ReadableStream({
  start(controller) {
    let count = 0;
    const id = setInterval(() => {
      controller.enqueue(count++);
      if (count === 5) {
        clearInterval(id);
        controller.close();
      }
    }, 1000);
  },
});
```

## 73: What is the highWaterMark option?

`highWaterMark` sets how many chunks a stream queues before it stops asking the source for more data. In a readable stream, it controls read-ahead. In a writable stream, it controls when `writer.ready` waits. The default is 1 chunk for default streams.

## 74: What is the difference between a default reader and a BYOB reader?

A BYOB (bring your own buffer) reader lets you pass your own buffer to `read()`, and the stream fills it. It works only with byte streams created with `type: 'bytes'`. A default reader returns new chunks each time. Use BYOB when you want to avoid allocating new memory for each chunk.

## 75: How do you use IntersectionObserver with multiple thresholds?

Pass an array of numbers as the threshold, such as `[0, 0.25, 0.5, 0.75, 1]`. The callback runs each time the visible ratio crosses one of those values. Read `entry.intersectionRatio` in the callback to know the exact value. This is useful for progress bars or fading effects.

## 76: How do you read a large file in chunks and write it to disk with the File System Access API?

Get a writable stream from the file handle, then pipe the response body into it. This avoids loading the whole file into memory. The File System Access API is supported in Chromium-based browsers. Check for it before you use it.

```js
const handle = await window.showSaveFilePicker({ suggestedName: "data.bin" });
const writable = await handle.createWritable();
const response = await fetch("/large.bin");
await response.body.pipeTo(writable);
```

## 77: What happens to a pipeTo call if you abort it?

`pipeTo(destination, { signal })` accepts an abort signal. When it aborts, the pipe stops, the source is canceled, and the destination is aborted. Pass a signal when you want the user to cancel a long download.

## 78: How do you use an Intersection Observer to detect a sticky element that has started to stick?

Place a 1 pixel sentinel element just above the sticky element. Observe the sentinel with `threshold: 1` and a root of `null`. When the sentinel stops intersecting, the sticky element has reached the top and is stuck. This is more reliable than checking scroll position.

## 79: Why do you need to observe a sentinel element for an Intersection Observer instead of the target when you want to know about an element that is off screen?

An element that is off screen has no visible area, so its `isIntersecting` value is `false`. A sentinel near it, or a rootMargin that extends the root, lets you detect the moment it is about to come into view. This gives you the early load effect used in infinite scroll.

## 80: How do you track element visibility inside a scrolling div instead of the page?

Pass the scrolling container as the `root` option. The observer then measures intersections with that element's box. Keep the container's overflow set to scroll or auto, so the observer has a scrolling box to watch.

```js
const list = document.querySelector("#scroll-list");
const observer = new IntersectionObserver(
  (entries) =>
    entries.forEach((e) =>
      e.target.classList.toggle("in-view", e.isIntersecting),
    ),
  { root: list, threshold: 0.1 },
);
list.querySelectorAll(".row").forEach((row) => observer.observe(row));
```

## 81: What is the ResizeObserver loop limit exceeded error?

It appears when a ResizeObserver callback changes the size of an observed element, and that change triggers the observer again in the same frame. The browser stops the extra loop and reports the message. The usual fix is to move the size-changing code into `requestAnimationFrame`, or to change the layout so that the callback does not resize its target.

## 82: Why is a ResizeObserver better than the window resize event for a component?

The window resize event fires only when the viewport changes. A component can change size because its container changed, a sibling was added, or a font loaded. ResizeObserver reports changes to the element's own size, so the component can respond to layout changes it does not control.

## 83: How do you draw a canvas at the correct resolution with ResizeObserver?

Read `devicePixelContentBoxSize` in the entry, which gives the size in device pixels. Set the canvas width and height to that size. This is supported in Chromium only, so provide a fallback that uses `contentBoxSize` multiplied by `devicePixelRatio`.

```js
const ro = new ResizeObserver(([entry]) => {
  const dpr = window.devicePixelRatio;
  const box = entry.contentBoxSize[0];
  canvas.width = Math.round(box.inlineSize * dpr);
  canvas.height = Math.round(box.blockSize * dpr);
});
ro.observe(canvas);
```

## 84: Does ResizeObserver fire when an element is first observed?

Yes. The callback runs once after `observe()` is called, with the initial size. That makes it easy to set up a component without a separate initial measurement.

## 85: How do you watch for elements that third-party scripts add to the page?

Use a MutationObserver on `document.body` or a container with `childList: true` and `subtree: true`. In the callback, check `addedNodes` for elements that match your selector. Keep the callback light, because it can run many times on a busy page.

```js
const observer = new MutationObserver((mutations) => {
  for (const m of mutations) {
    for (const node of m.addedNodes) {
      if (node.nodeType === Node.ELEMENT_NODE && node.matches(".ad-slot")) {
        console.log("Ad slot added", node);
      }
    }
  }
});
observer.observe(document.body, { childList: true, subtree: true });
```

## 86: What is the cost of MutationObserver with subtree set to true?

Watching a large subtree with `subtree: true` means the browser checks every change inside it. On large pages with many updates, this can slow things down. Watch the smallest container you need, and use `attributeFilter` to watch only the attributes you care about.

## 87: Can a MutationObserver see changes inside a shadow DOM?

Not by default. A MutationObserver on the light DOM does not see changes inside a shadow root. You must observe the shadow root directly. Components that create shadow roots need their own observer.

## 88: How do you use MutationObserver to wait for an element to appear?

Observe the document and check with `querySelector` in each callback. When the element exists, resolve a Promise and disconnect the observer. Add a timeout so the code does not wait forever.

```js
function waitForElement(selector, timeoutMs = 5000) {
  return new Promise((resolve, reject) => {
    const found = document.querySelector(selector);
    if (found) return resolve(found);
    const observer = new MutationObserver(() => {
      const el = document.querySelector(selector);
      if (el) {
        observer.disconnect();
        clearTimeout(timer);
        resolve(el);
      }
    });
    const timer = setTimeout(() => {
      observer.disconnect();
      reject(new Error(`Timed out waiting for ${selector}`));
    }, timeoutMs);
    observer.observe(document.documentElement, {
      childList: true,
      subtree: true,
    });
  });
}
```

## 89: What is the attributeFilter option in MutationObserver?

`attributeFilter` takes an array of attribute names, such as `['class', 'hidden']`. The observer then reports only changes to those attributes. It reduces the number of records and the work done in the callback. It only applies when `attributes` is set to true.

## 90: How does an AbortSignal work with addEventListener?

The `addEventListener` method accepts a `signal` option. When the signal aborts, the browser removes the listener. This gives you one place to clean up many listeners, and you do not need to keep references to the handler functions.

```js
const controller = new AbortController();
window.addEventListener("resize", onResize, { signal: controller.signal });
window.addEventListener("scroll", onScroll, { signal: controller.signal });

// remove both listeners at once
controller.abort();
```

## 91: How do you read a Server-Sent Events stream with fetch and a POST request?

Use fetch with a `POST` method, then read the body as text and split on the blank line between events. Each event has `data:` lines. Parse the data after you remove the prefix. The `EventSource` API cannot send a POST, so this approach is the choice in that case.

## 92: How do you read an HTTP response body as a stream of JSON objects when the server sends a JSON array?

A JSON array cannot be parsed until the closing bracket arrives, so streaming parsers are used. Libraries such as `stream-json` in Node.js or `@streamparser/json` in the browser can parse elements as they arrive. Plain `response.json()` waits for the whole body.

## 93: What is the main difference between response.json() and reading the stream yourself?

`response.json()` waits for the whole body, then parses it in one go, and it keeps the whole body in memory. Reading the stream yourself lets you handle chunks as they come, and this works well for large or long-lived responses. The trade-off is more code and more edge cases.

## 94: How do you handle an error in the middle of a stream?

Wrap the reading loop in `try` and `catch`. A network error during `reader.read()` rejects the Promise. You can call `reader.releaseLock()` or `reader.cancel()` in the `finally` block to clean up. The data already received is still valid, so decide if you want to keep it.

## 95: What does controller.error do in a custom ReadableStream?

`controller.error(reason)` puts the stream into an errored state. Any pending or future `read()` call rejects with that reason. Use it when the source fails, such as when a WebSocket closes unexpectedly.

## 96: How do you tell whether a fetch response body is streamed or fully buffered?

You cannot tell from the Response object alone. Check the `Transfer-Encoding: chunked` header or the absence of `Content-Length`. In practice, you read the stream in chunks and it works either way, because a buffered body arrives in one or a few chunks.

## 97: How do you add a timeout to a stream read?

Race the `read()` Promise with a timer. If the timer wins, cancel the reader and reject. Clear the timer when the read finishes. This pattern is useful for slow connections where a stalled stream never ends.

## 98: What is a WritableStream and how do you write to it?

A `WritableStream` takes chunks and sends them to a sink, such as a file or a remote endpoint. You get a writer with `stream.getWriter()` and write data with `writer.write(chunk)`. Call `writer.close()` when you are done, and wait for the returned Promises.

## 99: How do you create a custom WritableStream that logs each chunk?

Pass an object with a `write` method to the constructor. The method receives each chunk and can return a Promise. The stream waits for the Promise before it writes the next chunk, which gives you backpressure for free.

```js
const logger = new WritableStream({
  write(chunk) {
    console.log("chunk:", chunk);
  },
  close() {
    console.log("done");
  },
});

const writer = logger.getWriter();
await writer.write("hello");
await writer.close();
```

## 100: How does a Blob relate to the Streams API?

A Blob has a `stream()` method that returns a ReadableStream of its bytes. This lets you pipe a file or a Blob through a transform, such as compression, without reading it all at once. You can also send a Blob directly as a fetch body.

# Advanced Questions (101-150)

## 101: How does the browser handle concurrent fetch requests to the same host?

Browsers keep a pool of connections for each host. Over HTTP/1.1, the limit is about six connections per host, so extra requests wait in a queue. Over HTTP/2 and HTTP/3, many requests share one connection through multiplexing, so the queue is less of a problem. This is one reason to bundle requests less aggressively on modern servers.

## 102: What does the priority option in fetch do?

`priority` takes `'high'`, `'low'` or `'auto'`, and it hints to the browser how urgent the request is. The browser may use it to order requests in the queue. It is a hint, so the browser can ignore it. The `fetchpriority` attribute on img and link elements works in a similar way.

```js
const hero = await fetch("/api/hero", { priority: "high" });
const analytics = await fetch("/api/track", { priority: "low" });
```

## 103: What is an opaque response, and when does it happen?

An opaque response comes from a `no-cors` request to a different origin. You cannot read its status, headers or body. It shows up as `response.type === 'opaque'` with status 0. It is useful only to pass the response through to the page or cache, such as in a service worker.

## 104: What are the differences between the cors, no-cors and same-origin modes in fetch?

`same-origin` allows only requests to the same origin, and it rejects others. `cors` allows cross-origin requests when the server sends the right CORS headers, and you can read the response. `no-cors` sends cross-origin requests without checking headers, and you get only an opaque response. Modern APIs rarely use `no-cors` for data.

## 105: How do Sec-Fetch headers help a server defend against cross-site requests?

Browsers send `Sec-Fetch-Site`, `Sec-Fetch-Mode` and `Sec-Fetch-Dest` headers that say where a request came from. A server can reject cross-site requests to sensitive endpoints, which is the basis of the Fetch Metadata approach to CSRF defense. These headers cannot be set by JavaScript on the page.

## 106: How does a service worker use fetch to control network requests?

A service worker listens for the `fetch` event. Inside the event, you call `event.respondWith()` with a Response. You can return a cached response, a network response, or a new Response built from a stream. The page's fetch calls go through this handler.

```js
self.addEventListener("fetch", (event) => {
  event.respondWith(
    caches
      .match(event.request)
      .then((cached) => cached ?? fetch(event.request)),
  );
});
```

## 107: How can a service worker stream a response it builds itself?

Create a `ReadableStream` that pulls data from the cache or from the network in pieces, then return `new Response(stream, { headers })`. The browser starts rendering the response before the stream ends. This is useful for big HTML pages that are assembled from parts.

## 108: What is the difference between the Cache API and the HTTP cache?

The HTTP cache is managed by the browser using response headers, and your code has little control over it. The Cache API is a storage you control from JavaScript, often inside a service worker. You store Request and Response pairs, and you decide when to match or delete them.

## 109: How does AbortSignal.abort(reason) pass information to the listener?

`controller.abort(reason)` sets `signal.reason` to the value you pass. Fetch rejects with that reason instead of a generic AbortError. Use this to tell a user cancel from a route change. `signal.throwIfAborted()` throws the reason if the signal is already aborted.

```js
const controller = new AbortController();
controller.abort(new Error("route changed"));

try {
  await fetch("/api/data", { signal: controller.signal });
} catch (err) {
  console.log(err.message); // 'route changed'
}
```

## 110: How do you propagate cancellation through a chain of streams?

Pass an abort signal to `pipeTo` or `pipeThrough`. When the signal aborts, the streams in the chain cancel, and the source is canceled. A reader that is still waiting for a chunk rejects. Without a signal, you must cancel the reader yourself.

## 111: What does the preventClose option do in pipeTo?

`preventClose: true` keeps the destination open when the source ends. This lets you append more data to the same writable stream later. Use it when you pipe several sources into one file or socket.

## 112: What does tee() do on a ReadableStream?

`stream.tee()` returns two streams that read the same source. Chunks are copied to both. The source is read at the speed of the faster branch, and the slower branch keeps a queue, so memory use can grow. Cancel both branches to stop the source.

## 113: What is a transferable stream and how does it help?

A ReadableStream or WritableStream can be transferred to a Web Worker with `postMessage`, listing it in the transfer list. The worker then reads or writes the stream directly. This moves network reading or parsing off the main thread without copying each chunk through messages.

```js
const worker = new Worker("parser.js");
const response = await fetch("/data.csv");
worker.postMessage(response.body, [response.body]);
```

## 114: How do Web Streams differ from Node.js streams?

Web Streams are a standard API used in browsers, Deno, Bun and newer Node versions. They use `getReader`, `pipeTo` and promises. Node.js streams are an older API with `pipe`, events such as `data` and `end`, and a different backpressure model. Node provides `Readable.fromWeb` and `Readable.toWeb` to convert between them.

## 115: How does React use streaming to render HTML on the server?

Server rendering APIs such as `renderToReadableStream` in React DOM return a Web ReadableStream. The server sends the shell first, then the rest of the HTML as parts are ready. The browser can show content before the whole page is generated. Suspense boundaries define where the stream can pause.

## 116: How does the fetch priority of an image differ from the priority of a fetch call?

The `fetchpriority` attribute on an img element tells the browser how important the image is in the page. The `priority` option on fetch sets the priority of that one JavaScript request. Both are hints. Use `fetchpriority="high"` on the largest visible image, which is often the Largest Contentful Paint element.

## 117: What is IntersectionObserver v2 and what is trackVisibility?

IntersectionObserver v2 adds `trackVisibility` and `delay` options. With them, the observer can tell whether a target is visible, not covered by another element, using the `isVisible` property on the entry. This is useful for ads and for detecting elements hidden under overlays. The `delay` option sets the minimum time between updates.

```js
const observer = new IntersectionObserver(
  (entries) => {
    for (const entry of entries) console.log(entry.isVisible);
  },
  { threshold: 1.0, trackVisibility: true, delay: 100 },
);
observer.observe(document.querySelector("#ad"));
```

## 118: Why can an Intersection Observer callback run late, and how do you measure the real delay?

The callback runs after layout and paint are computed, and it can be delayed by a busy main thread. The entry has a `time` property with the timestamp of the measurement. Compare it with `performance.now()` to find the delay.

## 119: What are the performance risks of ResizeObserver on a large page?

A ResizeObserver callback runs after layout. If the callback reads and then writes layout, the browser has to lay out the page more than once in a frame, which causes layout thrashing. Batch the reads and writes, observe fewer elements, and avoid changing sizes inside the callback.

## 120: How do you test code that uses IntersectionObserver or ResizeObserver in a unit test?

jsdom does not implement these observers. Replace the global with a mock class that stores the callback, and call it yourself in the test with fake entries. Many test libraries provide a helper for this. Test the callback logic, not the browser's measurement.

```js
class MockIntersectionObserver {
  constructor(callback) {
    this.callback = callback;
  }
  observe() {}
  unobserve() {}
  disconnect() {}
}
globalThis.IntersectionObserver = MockIntersectionObserver;
```

## 121: How do you test fetch-based code without hitting a real server?

Use a request mocking tool such as Mock Service Worker (MSW). It intercepts the request at the network layer, so the code under test calls fetch as normal. You can also replace `globalThis.fetch` with a stub, but that does not test headers or streams in a realistic way.

## 122: How do you make a fetch call with a custom Response timeout that also covers reading the body?

`AbortSignal.timeout()` covers the whole fetch, including the body read, as long as you read the body while the signal is live. Create the signal, call fetch, and read the body before the timer fires. If you read the body after the Promise resolves and the timer has passed, the read fails with a TimeoutError.

## 123: What is the duplex option for streaming request bodies, and what are its limits?

Passing a ReadableStream as the fetch body requires `duplex: 'half'`. It is supported in Chromium-based browsers over HTTP/2 or HTTP/3. Not every browser supports it, so check the current compatibility table before you depend on it. The server must read the request body as it arrives.

## 124: How do you upload a file with progress reporting using fetch?

Fetch does not give upload progress events. Use a stream body with `duplex: 'half'` and count bytes as you pass them through a TransformStream, which works in Chromium. For full control or older browsers, use XMLHttpRequest, which still has upload progress events.

## 125: What is an HTTP/2 push, and why do browsers and servers no longer rely on it?

HTTP/2 server push let a server send resources before the browser asked for them. Browsers removed support in Chromium in 2022, and most servers no longer use it. Use `103 Early Hints` and `<link rel="preload">` instead. Fetch code does not need to change for this.

## 126: How do you design a robust API client that handles auth refresh, retries and cancellation?

Keep one function that wraps fetch. It adds the auth header, and on a 401 it refreshes the token once and retries. It retries only safe requests on network or 5xx errors, with backoff. It accepts a caller signal and merges it with a timeout using `AbortSignal.any`. Concurrent 401s should share one refresh Promise, so the code does not refresh the token many times.

```js
let refreshing = null;

async function apiFetch(url, options = {}) {
  const send = () =>
    fetch(url, {
      ...options,
      headers: { ...options.headers, Authorization: `Bearer ${getToken()}` },
    });
  let response = await send();
  if (response.status === 401) {
    refreshing ??= refreshToken().finally(() => (refreshing = null));
    await refreshing;
    response = await send();
  }
  return response;
}
```

## 127: Why can a stale response cause bugs even when you abort old requests?

Aborting is not always in time. A response may already be in the network stack or the JavaScript queue when you call `abort()`. The code can also keep the response in a closure. Compare a request id or the current query before you write the result to state, so an old response is ignored in every case.

## 128: How do you deduplicate identical in-flight fetch requests?

Keep a Map from the request key to the pending Promise. If the key already exists, return the same Promise. Remove the entry when the Promise settles. This prevents double fetches when two components ask for the same data at the same time.

```js
const inFlight = new Map();

function dedupedFetch(url) {
  if (!inFlight.has(url)) {
    const p = fetch(url)
      .then((r) => r.json())
      .finally(() => inFlight.delete(url));
    inFlight.set(url, p);
  }
  return inFlight.get(url);
}
```

## 129: What is the difference between HTTP caching and application-level caching with fetch?

HTTP caching is handled by the browser using headers such as `Cache-Control`, `ETag` and `Last-Modified`. Application caching stores parsed data in memory, IndexedDB or the Cache API, and your code decides the rules. Application caching can serve data while revalidating in the background, which is the stale-while-revalidate pattern.

## 130: How do you implement stale-while-revalidate with the Cache API?

Look up the request in the cache and return the cached response right away if it exists. Start a network request in the background and store the new response in the cache. In a service worker, you pass the background work to `event.waitUntil()`, so the browser does not stop the worker before the cache is updated.

## 131: What happens to a ReadableStream when the consumer stops reading?

If the consumer stops calling `read()`, the queue fills up to the highWaterMark, and the source's `pull` is no longer called. The source pauses. This is backpressure. If the consumer cancels, the source's cancel method runs and resources are released.

## 132: How does backpressure work with a network response you pipe into a slow writer?

`pipeTo` waits on the writer's `ready` promise before it reads the next chunk. If the writer is slow, the readable side fills up, and TCP flow control slows the server. The data stays in the network buffers instead of growing in memory. This makes streaming safe for large files.

## 133: What is the difference between pipeTo and manual read and write loops?

`pipeTo` handles backpressure, errors, and cancellation for you, and it closes both sides at the end. A manual loop gives you more control, such as counting bytes or changing chunks. A manual loop must handle `writer.ready`, errors and releasing locks correctly, or it can leak memory.

## 134: How do you test a custom TransformStream?

Write the chunks into the writable side with a writer, close it, and read everything from the readable side. Compare the output to the expected result. Test edge cases such as chunks that split a multi-byte character or a line, and the flush step that handles the end of the input.

## 135: What is the performance cost of a fetch that returns many small chunks?

Each chunk causes a JavaScript task and a copy of the bytes into a new typed array. Many tiny chunks can make a stream slower than a single big body. If your server sends tiny chunks, buffer them in your code or on the server before you process them.

## 136: How do you use IntersectionObserver for analytics with fewer false events?

Use a `threshold` that means the content is really seen, such as 0.5 for half of the element. Add a timer so the element must stay visible for a set time before you count the view. Stop observing after the first counted view, so you do not send the same event twice.

## 137: How can an Intersection Observer cause unexpected behavior inside iframes or with transforms?

The browser measures the target against the root box, and transforms and iframes change the coordinates the observer uses. Cross-origin iframes can limit the information you get. For an element inside a transformed container, the observer still reports the visible area correctly, but you should test the layout in the real page.

## 138: How do you make sure a MutationObserver does not cause an infinite loop?

If the callback changes an attribute or node that the observer watches, the callback runs again. Watch only what you need, or call `observer.disconnect()` and then `observe()` again after your change. Use `attributeFilter` to exclude the attributes your code writes.

## 139: What is the difference between a MutationObserver callback and a ResizeObserver callback timing?

Both run after the DOM changes, and before the next paint. MutationObserver runs as a microtask right after the current script. ResizeObserver runs in the rendering step after layout, once per frame, so it reports the size from that frame.

## 140: How do you clean up all observers and fetches when a single-page app route changes?

Keep the observers and controllers in a route-scoped object. When the route changes, call `disconnect()` on each observer, `abort()` on each controller, and clear any timers. Using one cleanup function avoids leaks. Forgetting this causes memory growth and calls to stale components.

## 141: How do you avoid blocking the main thread when a stream parses large JSON?

Move the parsing to a Web Worker and transfer the stream into it. Parse in small batches, and yield to the event loop between batches with `await new Promise(r => setTimeout(r, 0))` or a scheduler. Keep the DOM work small and render in pages.

## 142: How does an AbortSignal help when fetch is used inside a Web Worker?

The signal works the same way in a worker. You can send an abort message from the main thread to the worker, and the worker calls `controller.abort()`. The pending fetch in the worker rejects, so the worker stops the network work and frees memory.

## 143: How do you handle a fetch response that returns 200 but with an error inside the JSON body?

Fetch only reports HTTP status codes. Validate the parsed body against a schema, such as with Zod or a manual check, and throw when the body has a failure field. Keep this logic in one place in your API client, so every call uses it.

## 144: What are the security risks of reading cross-origin responses with credentials?

When `credentials: 'include'` is used, cookies are sent to another origin, so a malicious page could try to use the user's session. The server must set CORS headers that name one exact origin, and must not reflect any origin with `Access-Control-Allow-Credentials`. Also check SameSite cookie settings on the server.

## 145: How does the Intersection Observer API affect privacy?

The API reveals whether an element is on screen, and it can be used to detect scrolling behavior or what the user is looking at. Browsers limit detail for cross-origin iframes. Do not use it to build profiles of user behavior without consent, and follow the privacy rules that apply to your product.

## 146: How do you choose between fetch streaming, WebSocket and Server-Sent Events for a live feed?

Use Server-Sent Events or fetch streaming when data flows one way from server to client over plain HTTP. Use WebSocket when the client must send many messages on the same connection. SSE reconnects on its own, and it works through most proxies. WebSocket needs more server setup but it is bi-directional.

## 147: What are the trade-offs of using fetch streaming in a service worker for a large HTML page?

Streaming shows content sooner, and it keeps memory low. The downside is that errors can arrive after the browser has already started rendering, so you cannot send a clean error page. Caching a streamed response also needs a tee or a clone, which doubles the memory for the cached copy.

## 148: How do you handle a stream that never ends, such as a long-lived log feed?

Read the stream in a loop with a cancel signal. Give the user a way to stop it. Add a heartbeat or idle timeout, so the code notices that the server has stopped sending. Process chunks as they arrive, and drop old data if the UI only needs recent items.

## 149: How do you debug a fetch request that fails only in production?

Check the Network panel for the request status, headers and CORS response. Check whether the request is a preflight that failed. Look at `response.type` and `error.name`. Compare the Sec-Fetch headers, the cookie settings, and the Content-Type. Often the cause is a proxy or CDN that changed headers.

## 150: Which Web API should you choose to build an infinite list that shows many items with images and dynamic sizes?

Use IntersectionObserver with a sentinel to load the next page. Use ResizeObserver to measure items that change size, such as images without fixed height. Use a virtual list library or your own windowing so only visible rows are in the DOM. Use MutationObserver only when you need to react to changes that you do not control. Combine them, and measure the result with real data, because each API has a small cost.
