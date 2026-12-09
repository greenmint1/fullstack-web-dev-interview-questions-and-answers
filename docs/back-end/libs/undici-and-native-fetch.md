# Undici and Native fetch Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target Undici 7.x, the version that Node.js 24 LTS bundles for its global `fetch`, and the matching `undici` npm package. Code examples use JavaScript and Node.js with ES modules.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Undici?](#1-what-is-undici)
- [2: How does Undici relate to the global fetch in Node.js?](#2-how-does-undici-relate-to-the-global-fetch-in-nodejs)
- [3: How can you check which Undici version your Node.js runtime uses?](#3-how-can-you-check-which-undici-version-your-nodejs-runtime-uses)
- [4: What does fetch return?](#4-what-does-fetch-return)
- [5: Does fetch reject when the server returns a 404 or 500 status?](#5-does-fetch-reject-when-the-server-returns-a-404-or-500-status)
- [6: What does response.ok mean?](#6-what-does-responseok-mean)
- [7: How do you read the status code and status text?](#7-how-do-you-read-the-status-code-and-status-text)
- [8: What is the Headers class?](#8-what-is-the-headers-class)
- [9: How do you read a response header?](#9-how-do-you-read-a-response-header)
- [10: How do you read a response body as JSON or text?](#10-how-do-you-read-a-response-body-as-json-or-text)
- [11: Can you read a response body twice?](#11-can-you-read-a-response-body-twice)
- [12: What is the Request class?](#12-what-is-the-request-class)
- [13: How do you send a JSON body with POST?](#13-how-do-you-send-a-json-body-with-post)
- [14: What is the default HTTP method for fetch?](#14-what-is-the-default-http-method-for-fetch)
- [15: What is AbortSignal.timeout?](#15-what-is-abortsignaltimeout)
- [16: How do you cancel a fetch request with AbortController?](#16-how-do-you-cancel-a-fetch-request-with-abortcontroller)
- [17: What does AbortSignal.any do?](#17-what-does-abortsignalany-do)
- [18: What is the default redirect behavior of fetch?](#18-what-is-the-default-redirect-behavior-of-fetch)
- [19: What kinds of values can you pass as a request body?](#19-what-kinds-of-values-can-you-pass-as-a-request-body)
- [20: What is FormData used for in fetch?](#20-what-is-formdata-used-for-in-fetch)
- [21: Does fetch store cookies between requests?](#21-does-fetch-store-cookies-between-requests)
- [22: How do you read several Set-Cookie headers?](#22-how-do-you-read-several-set-cookie-headers)
- [23: What is the body property of a Response?](#23-what-is-the-body-property-of-a-response)
- [24: Why does a Response body sometimes equal null?](#24-why-does-a-response-body-sometimes-equal-null)
- [25: What error does fetch throw for a network failure?](#25-what-error-does-fetch-throw-for-a-network-failure)
- [26: What is the global dispatcher?](#26-what-is-the-global-dispatcher)
- [27: What is an Agent in Undici?](#27-what-is-an-agent-in-undici)
- [28: What is HTTP keep-alive?](#28-what-is-http-keep-alive)
- [29: What is connection pooling?](#29-what-is-connection-pooling)
- [30: What is pipelining in Undici?](#30-what-is-pipelining-in-undici)
- [31: What is the difference between a Client and a Pool?](#31-what-is-the-difference-between-a-client-and-a-pool)
- [32: What does the request function in Undici do?](#32-what-does-the-request-function-in-undici-do)
- [33: Does undici.request throw on a 404 status?](#33-does-undicirequest-throw-on-a-404-status)
- [34: What happens if you do not read the body from undici.request?](#34-what-happens-if-you-do-not-read-the-body-from-undicirequest)
- [35: What is undici.stream?](#35-what-is-undicistream)
- [36: What is undici.pipeline?](#36-what-is-undicipipeline)
- [37: What does setGlobalDispatcher do?](#37-what-does-setglobaldispatcher-do)
- [38: How do you pass a dispatcher to a single fetch call?](#38-how-do-you-pass-a-dispatcher-to-a-single-fetch-call)
- [39: What is a ProxyAgent?](#39-what-is-a-proxyagent)
- [40: What is EnvHttpProxyAgent?](#40-what-is-envhttpproxyagent)
- [41: Does Node.js fetch have a default request timeout?](#41-does-nodejs-fetch-have-a-default-request-timeout)
- [42: How do you create a Response object in a test?](#42-how-do-you-create-a-response-object-in-a-test)
- [43: What is Request.clone used for?](#43-what-is-requestclone-used-for)
- [44: Is fetch available in browsers as well?](#44-is-fetch-available-in-browsers-as-well)
- [45: How do you build a URL with query parameters?](#45-how-do-you-build-a-url-with-query-parameters)
- [46: What does fetch do with an invalid URL?](#46-what-does-fetch-do-with-an-invalid-url)
- [47: How do you iterate over a streamed response body?](#47-how-do-you-iterate-over-a-streamed-response-body)
- [48: What is a Blob?](#48-what-is-a-blob)
- [49: Why is fetch a good choice for new Node.js code?](#49-why-is-fetch-a-good-choice-for-new-nodejs-code)
- [50: What is the difference between a status code of 200 and a network success?](#50-what-is-the-difference-between-a-status-code-of-200-and-a-network-success)

### Moderate Questions (51-100)

- [51: How do you set both a total timeout and a header timeout for a request?](#51-how-do-you-set-both-a-total-timeout-and-a-header-timeout-for-a-request)
- [52: How do you retry a fetch call with exponential backoff?](#52-how-do-you-retry-a-fetch-call-with-exponential-backoff)
- [53: Which HTTP methods should you retry automatically?](#53-which-http-methods-should-you-retry-automatically)
- [54: How do you respect the Retry-After header?](#54-how-do-you-respect-the-retry-after-header)
- [55: How do you stream a request body with fetch?](#55-how-do-you-stream-a-request-body-with-fetch)
- [56: How do you stream a response to a file?](#56-how-do-you-stream-a-response-to-a-file)
- [57: How do you read newline-delimited JSON from a fetch stream?](#57-how-do-you-read-newline-delimited-json-from-a-fetch-stream)
- [58: How do you track download progress?](#58-how-do-you-track-download-progress)
- [59: How do you use undici.request to read a JSON response?](#59-how-do-you-use-undicirequest-to-read-a-json-response)
- [60: Why should you call body.dump on an unwanted response?](#60-why-should-you-call-bodydump-on-an-unwanted-response)
- [61: How do you use undici.stream?](#61-how-do-you-use-undicistream)
- [62: When would you pick undici.pipeline?](#62-when-would-you-pick-undicipipeline)
- [63: How do you create an Agent with tuned settings?](#63-how-do-you-create-an-agent-with-tuned-settings)
- [64: What does the connections option mean?](#64-what-does-the-connections-option-mean)
- [65: When do you use a Client instead of a Pool?](#65-when-do-you-use-a-client-instead-of-a-pool)
- [66: What is a common mistake with setGlobalDispatcher?](#66-what-is-a-common-mistake-with-setglobaldispatcher)
- [67: How do you route traffic through a proxy that needs a token?](#67-how-do-you-route-traffic-through-a-proxy-that-needs-a-token)
- [68: How does EnvHttpProxyAgent decide whether to use the proxy?](#68-how-does-envhttpproxyagent-decide-whether-to-use-the-proxy)
- [69: What is the retry interceptor?](#69-what-is-the-retry-interceptor)
- [70: What does Dispatcher.compose do?](#70-what-does-dispatchercompose-do)
- [71: What is the redirect interceptor for?](#71-what-is-the-redirect-interceptor-for)
- [72: What is the dns interceptor?](#72-what-is-the-dns-interceptor)
- [73: What is the decompress interceptor?](#73-what-is-the-decompress-interceptor)
- [74: How do you write a simple custom interceptor?](#74-how-do-you-write-a-simple-custom-interceptor)
- [75: What is MockAgent used for?](#75-what-is-mockagent-used-for)
- [76: How do you mock a GET request with MockAgent?](#76-how-do-you-mock-a-get-request-with-mockagent)
- [77: How do you make a mocked request fail with a network error?](#77-how-do-you-make-a-mocked-request-fail-with-a-network-error)
- [78: How do you make a mocked response repeat for several calls?](#78-how-do-you-make-a-mocked-response-repeat-for-several-calls)
- [79: What does disableNetConnect do?](#79-what-does-disablenetconnect-do)
- [80: How do you check that all mocked calls were used?](#80-how-do-you-check-that-all-mocked-calls-were-used)
- [81: How do you restore the real network after tests?](#81-how-do-you-restore-the-real-network-after-tests)
- [82: How do you test retry behavior with MockAgent?](#82-how-do-you-test-retry-behavior-with-mockagent)
- [83: What error codes should you handle from Undici?](#83-what-error-codes-should-you-handle-from-undici)
- [84: How do you tell a timeout from a manual abort?](#84-how-do-you-tell-a-timeout-from-a-manual-abort)
- [85: What is the responseError interceptor?](#85-what-is-the-responseerror-interceptor)
- [86: How do you limit the number of concurrent requests to one service?](#86-how-do-you-limit-the-number-of-concurrent-requests-to-one-service)
- [87: Does fetch in Node.js use HTTP/2 by default?](#87-does-fetch-in-nodejs-use-http2-by-default)
- [88: How do you add a custom CA certificate for an internal HTTPS service?](#88-how-do-you-add-a-custom-ca-certificate-for-an-internal-https-service)
- [89: How do you use client certificates with fetch?](#89-how-do-you-use-client-certificates-with-fetch)
- [90: How do you send a custom User-Agent header?](#90-how-do-you-send-a-custom-user-agent-header)
- [91: How do you read the response of a 204 No Content request?](#91-how-do-you-read-the-response-of-a-204-no-content-request)
- [92: How do you handle a 429 response in a client helper?](#92-how-do-you-handle-a-429-response-in-a-client-helper)
- [93: How do you test fetch against a real local server?](#93-how-do-you-test-fetch-against-a-real-local-server)
- [94: What does the abort signal do while reading the body?](#94-what-does-the-abort-signal-do-while-reading-the-body)
- [95: Why are Undici's default socket limits important?](#95-why-are-undicis-default-socket-limits-important)
- [96: How do you choose keepAliveTimeout?](#96-how-do-you-choose-keepalivetimeout)
- [97: What is a stale socket error?](#97-what-is-a-stale-socket-error)
- [98: What does the keepalive option in fetch do in Node.js?](#98-what-does-the-keepalive-option-in-fetch-do-in-nodejs)
- [99: How do you transform a request before it leaves the process?](#99-how-do-you-transform-a-request-before-it-leaves-the-process)
- [100: When would you use undici.request instead of fetch?](#100-when-would-you-use-undicirequest-instead-of-fetch)

### Advanced Questions (101-150)

- [101: How are the main Undici classes layered?](#101-how-are-the-main-undici-classes-layered)
- [102: What are the handler callbacks in a dispatch call?](#102-what-are-the-handler-callbacks-in-a-dispatch-call)
- [103: Why does fetch return body as a Web Streams ReadableStream?](#103-why-does-fetch-return-body-as-a-web-streams-readablestream)
- [104: How does backpressure work when you stream a response?](#104-how-does-backpressure-work-when-you-stream-a-response)
- [105: What is head-of-line blocking with pipelining?](#105-what-is-head-of-line-blocking-with-pipelining)
- [106: Why do keep-alive timeouts cause random ECONNRESET errors?](#106-why-do-keep-alive-timeouts-cause-random-econnreset-errors)
- [107: What is a connection storm, and how do you prevent it?](#107-what-is-a-connection-storm-and-how-do-you-prevent-it)
- [108: How do you make a POST safe to retry?](#108-how-do-you-make-a-post-safe-to-retry)
- [109: What is a retry budget?](#109-what-is-a-retry-budget)
- [110: How would you build a circuit breaker on top of Undici?](#110-how-would-you-build-a-circuit-breaker-on-top-of-undici)
- [111: How does the cache interceptor decide what to store?](#111-how-does-the-cache-interceptor-decide-what-to-store)
- [112: How do you use a custom store with the cache interceptor?](#112-how-do-you-use-a-custom-store-with-the-cache-interceptor)
- [113: What does the deduplicate interceptor do?](#113-what-does-the-deduplicate-interceptor-do)
- [114: How does the dns interceptor choose an address?](#114-how-does-the-dns-interceptor-choose-an-address)
- [115: What is autoSelectFamily?](#115-what-is-autoselectfamily)
- [116: How do you pin a specific server certificate?](#116-how-do-you-pin-a-specific-server-certificate)
- [117: How do you use a proxy that requires a CONNECT tunnel?](#117-how-do-you-use-a-proxy-that-requires-a-connect-tunnel)
- [118: How do you stop SSRF attacks when a user chooses the URL?](#118-how-do-you-stop-ssrf-attacks-when-a-user-chooses-the-url)
- [119: Why should redirects strip authorization headers?](#119-why-should-redirects-strip-authorization-headers)
- [120: What is a common cause of memory growth with fetch?](#120-what-is-a-common-cause-of-memory-growth-with-fetch)
- [121: What header values does Undici reject?](#121-what-header-values-does-undici-reject)
- [122: How do you compare performance between fetch and undici.request?](#122-how-do-you-compare-performance-between-fetch-and-undicirequest)
- [123: What tools can you use to load test an HTTP client?](#123-what-tools-can-you-use-to-load-test-an-http-client)
- [124: What can block the event loop when you process a big response?](#124-what-can-block-the-event-loop-when-you-process-a-big-response)
- [125: How do you trace Undici requests?](#125-how-do-you-trace-undici-requests)
- [126: What is the risk of having two copies of Undici in one process?](#126-what-is-the-risk-of-having-two-copies-of-undici-in-one-process)
- [127: How do you replace the built-in fetch with the npm package?](#127-how-do-you-replace-the-built-in-fetch-with-the-npm-package)
- [128: How do you shut down an Agent cleanly?](#128-how-do-you-shut-down-an-agent-cleanly)
- [129: How do you size a Pool?](#129-how-do-you-size-a-pool)
- [130: How do you make tests isolated when they share a MockAgent?](#130-how-do-you-make-tests-isolated-when-they-share-a-mockagent)
- [131: How do you test retry timing without waiting in real time?](#131-how-do-you-test-retry-timing-without-waiting-in-real-time)
- [132: What did Undici 7 change for fetch?](#132-what-did-undici-7-change-for-fetch)
- [133: How do you move from axios or node-fetch to native fetch?](#133-how-do-you-move-from-axios-or-node-fetch-to-native-fetch)
- [134: How do you parse Server-Sent Events from a fetch stream?](#134-how-do-you-parse-server-sent-events-from-a-fetch-stream)
- [135: How do you cancel a streamed read cleanly?](#135-how-do-you-cancel-a-streamed-read-cleanly)
- [136: Why can a streamed request body not be replayed on retry?](#136-why-can-a-streamed-request-body-not-be-replayed-on-retry)
- [137: What is a good design for an HTTP client wrapper?](#137-what-is-a-good-design-for-an-http-client-wrapper)
- [138: How do you handle the hop-by-hop headers in a proxy?](#138-how-do-you-handle-the-hop-by-hop-headers-in-a-proxy)
- [139: How do you limit requests per second on a client?](#139-how-do-you-limit-requests-per-second-on-a-client)
- [140: How does concurrency differ between HTTP/1.1 and HTTP/2?](#140-how-does-concurrency-differ-between-http11-and-http2)
- [141: Why do you see slow requests after a long idle period?](#141-why-do-you-see-slow-requests-after-a-long-idle-period)
- [142: How do you read pool statistics in production?](#142-how-do-you-read-pool-statistics-in-production)
- [143: Scenario: latency spikes at 2000 requests per second to one API. Where do you start?](#143-scenario-latency-spikes-at-2000-requests-per-second-to-one-api-where-do-you-start)
- [144: Scenario: requests fail with ECONNRESET every few minutes. What do you check?](#144-scenario-requests-fail-with-econnreset-every-few-minutes-what-do-you-check)
- [145: Scenario: the process memory grows over time while it makes fetch calls. What do you look for?](#145-scenario-the-process-memory-grows-over-time-while-it-makes-fetch-calls-what-do-you-look-for)
- [146: Scenario: you must upload a multi-gigabyte file from disk to an API. How do you do it?](#146-scenario-you-must-upload-a-multi-gigabyte-file-from-disk-to-an-api-how-do-you-do-it)
- [147: Scenario: each tenant needs its own client certificate. How do you design the dispatchers?](#147-scenario-each-tenant-needs-its-own-client-certificate-how-do-you-design-the-dispatchers)
- [148: Scenario: a service must call only a list of approved partner domains. How do you enforce that?](#148-scenario-a-service-must-call-only-a-list-of-approved-partner-domains-how-do-you-enforce-that)
- [149: Scenario: you must move a service from axios to native fetch in a large codebase. How do you roll it out safely?](#149-scenario-you-must-move-a-service-from-axios-to-native-fetch-in-a-large-codebase-how-do-you-roll-it-out-safely)
- [150: Scenario: you must choose between fetch, undici.request and a shared Pool for a service that calls one internal API at high volume. What do you pick?](#150-scenario-you-must-choose-between-fetch-undicirequest-and-a-shared-pool-for-a-service-that-calls-one-internal-api-at-high-volume-what-do-you-pick)

---

# Easy Questions (1-50)

## 1: What is Undici?

Undici is an HTTP client for Node.js. The Node.js team maintains it, and it is the library behind the global `fetch` function in Node.js. You can also install it from npm as a separate package when you want its lower-level APIs, such as `request`, `stream`, `pipeline`, `Pool` and `Agent`.

## 2: How does Undici relate to the global fetch in Node.js?

Node.js ships its own copy of Undici inside the runtime, and its `fetch` is built on top of that copy. You do not need to install anything to call `fetch` in a current Node.js version. The npm `undici` package is a separate copy that you can upgrade on your own schedule.

## 3: How can you check which Undici version your Node.js runtime uses?

Read `process.versions.undici`. The value is the bundled Undici version string, for example `7.x.y` on Node.js 24.

```js
console.log(process.versions.undici);
```

## 4: What does fetch return?

`fetch(url, options)` returns a Promise. The Promise resolves to a `Response` object as soon as the response headers arrive. The body may still be downloading at that point, and you read it with a method such as `response.json()`.

## 5: Does fetch reject when the server returns a 404 or 500 status?

No. A `fetch` Promise only rejects for network-level failures, such as a DNS error, a refused connection or a timeout. An HTTP error status still resolves to a `Response`, so you must check `response.ok` or `response.status` yourself.

```js
const res = await fetch("https://example.com/api/items/42");
if (!res.ok) {
  throw new Error(`Request failed with status ${res.status}`);
}
const item = await res.json();
```

## 6: What does response.ok mean?

`response.ok` is a boolean. It is `true` when the status code is in the range 200 to 299, and `false` for every other status.

## 7: How do you read the status code and status text?

Use `response.status` for the numeric code, such as `200` or `404`. Use `response.statusText` for the reason phrase, such as `OK` or `Not Found`. HTTP/2 and some servers may send an empty reason phrase, so do not depend on `statusText` in logic.

## 8: What is the Headers class?

`Headers` is a class that stores HTTP header names and values. Header names are case-insensitive, so `headers.get('Content-Type')` and `headers.get('content-type')` return the same value. The `Request` and `Response` objects both expose a `headers` property.

## 9: How do you read a response header?

Call `response.headers.get(name)`. It returns the value as a string, or `null` when the header is missing.

```js
const type = response.headers.get("content-type");
```

## 10: How do you read a response body as JSON or text?

Call `await response.json()` to parse JSON, or `await response.text()` to get a string. Other methods include `arrayBuffer()` and `blob()`. Each of them reads the whole body into memory.

## 11: Can you read a response body twice?

No. The body can be consumed only once. `response.bodyUsed` becomes `true` after the first read, and a second read throws a `TypeError`. If you need the body in two places, call `response.clone()` before you read it.

## 12: What is the Request class?

`Request` describes an HTTP request: URL, method, headers, body and signal. You can create one with `new Request(url, init)` and pass it to `fetch`. Passing a plain string URL and an options object to `fetch` is more common in everyday code.

## 13: How do you send a JSON body with POST?

Set the method to `POST`, set the `Content-Type` header to `application/json`, and pass the body as a string created with `JSON.stringify`.

```js
const res = await fetch("https://example.com/api/items", {
  method: "POST",
  headers: { "content-type": "application/json" },
  body: JSON.stringify({ name: "pencil", qty: 3 }),
});
const created = await res.json();
```

## 14: What is the default HTTP method for fetch?

The default method is `GET`. A `GET` or `HEAD` request cannot have a body, and `fetch` rejects it with a `TypeError`. Set `method` to `POST`, `PUT` or `PATCH` whenever you send a body.

## 15: What is AbortSignal.timeout?

`AbortSignal.timeout(ms)` returns a signal that aborts after the given number of milliseconds. Pass it as the `signal` option to `fetch`. When the timer fires, the request rejects with a `DOMException` whose `name` is `TimeoutError`.

```js
const res = await fetch("https://example.com/slow", {
  signal: AbortSignal.timeout(5000),
});
```

## 16: How do you cancel a fetch request with AbortController?

Create an `AbortController`, pass `controller.signal` as the `signal` option, and call `controller.abort()` when you want to cancel. The pending request rejects with an error whose `name` is `AbortError`.

```js
const controller = new AbortController();
const pending = fetch("https://example.com/api", { signal: controller.signal });
controller.abort();
```

## 17: What does AbortSignal.any do?

`AbortSignal.any(signals)` returns one signal that aborts when any of the input signals aborts. It is useful when a request has both a user cancel button and a timeout.

```js
const signal = AbortSignal.any([userSignal, AbortSignal.timeout(3000)]);
const res = await fetch(url, { signal });
```

## 18: What is the default redirect behavior of fetch?

`fetch` follows redirects by default, which is the same as `redirect: 'follow'`. You can set `redirect: 'manual'` to get the 3xx response back, or `redirect: 'error'` to reject on any redirect.

## 19: What kinds of values can you pass as a request body?

You can pass a string, a `URLSearchParams` object, a `FormData` object, a `Blob`, an `ArrayBuffer` or a typed array. You can also pass a `ReadableStream` or an async iterable, but a streamed body needs `duplex: 'half'` in Node.js.

## 20: What is FormData used for in fetch?

`FormData` builds a `multipart/form-data` body, which is common for file uploads and HTML form posts. When you pass a `FormData` object as the body, `fetch` sets the `Content-Type` header with the correct boundary for you, so do not set that header yourself.

```js
const form = new FormData();
form.append("title", "Report");
form.append("file", new Blob(["hello"]), "hello.txt");
await fetch("https://example.com/upload", { method: "POST", body: form });
```

## 21: Does fetch store cookies between requests?

No. Node.js `fetch` has no cookie jar. If you need cookies, read the `set-cookie` header and send the `cookie` header on later requests yourself. Browsers handle cookies for you, but Node.js does not.

## 22: How do you read several Set-Cookie headers?

Call `response.headers.getSetCookie()`. It returns an array with one string per cookie. A plain `headers.get('set-cookie')` may join the values, so it is not reliable for multiple cookies.

## 23: What is the body property of a Response?

`response.body` is a `ReadableStream` of the raw bytes, or `null` when there is no body. You can read it with a reader, or loop over it with `for await`. Use it when you want to process data as it arrives instead of buffering it all.

## 24: Why does a Response body sometimes equal null?

Some responses have no body, such as a `204 No Content` response or a response to a `HEAD` request. In those cases `response.body` is `null`. Check for `null` before you read the stream.

## 25: What error does fetch throw for a network failure?

It throws a `TypeError` with the message `fetch failed`. The real reason is in `error.cause`, which often carries a Node.js system error code such as `ECONNREFUSED` or `ENOTFOUND`.

```js
try {
  await fetch("http://localhost:9999");
} catch (err) {
  console.error(err.message); // fetch failed
  console.error(err.cause?.code); // ECONNREFUSED
}
```

## 26: What is the global dispatcher?

The global dispatcher is the Undici object that handles the connections for every request made by the built-in `fetch` and by the `undici` package functions that do not get their own dispatcher. By default, it is an `Agent` that manages keep-alive connections for each origin.

## 27: What is an Agent in Undici?

An `Agent` is a dispatcher that keeps a pool of connections for each origin it talks to. An origin is the scheme, host and port, such as `https://api.example.com:443`. You create one with `new Agent(options)`.

## 28: What is HTTP keep-alive?

Keep-alive means the client keeps the TCP and TLS connection open after a response, so the next request to the same server can reuse it. This removes the cost of a new handshake for every call.

## 29: What is connection pooling?

Connection pooling means you keep a set of open connections to a server and hand them out to requests as needed. This saves the cost of opening connections again and limits how many connections a client opens at the same time.

## 30: What is pipelining in Undici?

Pipelining lets a client send a new request on a connection before the response to the previous request has come back. The default value is `1`, which means pipelining is off. Most servers handle a single request at a time per connection, so change this value only after you test it.

## 31: What is the difference between a Client and a Pool?

A `Client` holds connections to one origin, and by default it uses a single connection. A `Pool` holds several `Client` instances for the same origin, so it can send requests in parallel. Use `Pool` when a single connection is not enough for your traffic.

```js
import { Pool } from "undici";

const pool = new Pool("https://api.example.com", { connections: 10 });
```

## 32: What does the request function in Undici do?

`request(url, options)` is a lower-level API from the `undici` package. It returns a Promise that resolves to an object with `statusCode`, `headers` and `body`. The `body` is a Node.js readable stream, and you read it with methods such as `body.json()` or `body.text()`.

```js
import { request } from "undici";

const { statusCode, body } = await request("https://example.com/api/items");
const items = await body.json();
```

## 33: Does undici.request throw on a 404 status?

No. Like `fetch`, it only rejects for transport errors. Check `statusCode` yourself.

## 34: What happens if you do not read the body from undici.request?

The socket stays busy until the body is consumed or dumped. If you ignore the body, the connection can stay in use and the pool can run out of free connections. Call `await body.dump()` when you do not need the content.

## 35: What is undici.stream?

`stream(url, options, factory)` sends a request and gives the response body to a writable stream that your factory function returns. It is useful when you want to write the response straight to a file or another writable target without building the full body in memory.

## 36: What is undici.pipeline?

`pipeline(url, options, handler)` returns a Node.js duplex stream. You write the request body into it and read the response from it. It is useful for proxying traffic from one request to another.

## 37: What does setGlobalDispatcher do?

`setGlobalDispatcher(agent)` replaces the global dispatcher. After you call it, the built-in `fetch` and the `undici` package functions use your `Agent` by default. Call it once at startup, before you make requests, so that every request uses the same settings.

```js
import { Agent, setGlobalDispatcher } from "undici";

setGlobalDispatcher(new Agent({ keepAliveTimeout: 10_000 }));
```

## 38: How do you pass a dispatcher to a single fetch call?

Pass a `dispatcher` option to `fetch`. This is an Undici extension to `fetch` in Node.js, so browsers do not support it.

```js
import { Agent } from "undici";

const agent = new Agent({ connections: 20 });
const res = await fetch("https://api.example.com/items", { dispatcher: agent });
```

## 39: What is a ProxyAgent?

`ProxyAgent` is a dispatcher that sends requests through an HTTP proxy. You pass the proxy URL when you create it. Use it when outbound traffic must go through a corporate or cloud proxy.

## 40: What is EnvHttpProxyAgent?

`EnvHttpProxyAgent` reads the proxy settings from environment variables, such as `http_proxy`, `https_proxy` and `no_proxy`. It is a good default for services that get proxy settings from their deployment environment.

## 41: Does Node.js fetch have a default request timeout?

Not for the whole request. The dispatcher has separate timeouts. In Undici, `headersTimeout` limits how long the client waits for response headers, and `bodyTimeout` limits the gap between body chunks. Both default to five minutes. Use `AbortSignal.timeout` when you want one total time limit for a call.

## 42: How do you create a Response object in a test?

Use `new Response(body, init)`. The body can be a string, and `init` can set `status` and `headers`.

```js
const res = new Response(JSON.stringify({ ok: true }), {
  status: 200,
  headers: { "content-type": "application/json" },
});
```

## 43: What is Request.clone used for?

`clone()` makes a copy of a `Request` or `Response` with its own body stream. You clone before reading the body when you need the same data in two places, such as logging the body and parsing it.

## 44: Is fetch available in browsers as well?

Yes. The `fetch` API follows the WHATWG Fetch standard, so most browser code runs in Node.js too. Node.js-only options, such as `dispatcher`, do not work in browsers.

## 45: How do you build a URL with query parameters?

Use the `URL` class and its `searchParams` property. This handles encoding for you.

```js
const url = new URL("https://example.com/search");
url.searchParams.set("q", "node fetch");
url.searchParams.set("page", "2");
const res = await fetch(url);
```

## 46: What does fetch do with an invalid URL?

It rejects with a `TypeError`. The check happens before any network call, so no connection is opened.

## 47: How do you iterate over a streamed response body?

`response.body` is a `ReadableStream`, and Node.js lets you loop over it with `for await`. Each item is a `Uint8Array` chunk.

```js
const res = await fetch("https://example.com/large-file.bin");
for await (const chunk of res.body) {
  console.log("received bytes:", chunk.byteLength);
}
```

## 48: What is a Blob?

A `Blob` is an immutable piece of binary data with a MIME type. `response.blob()` returns one, and you can pass a `Blob` as a request body.

## 49: Why is fetch a good choice for new Node.js code?

It has a Promise-based API, the same shape in browsers and Node.js, and no extra package to install. For most HTTP calls it needs less code than the older `http` and `https` modules.

## 50: What is the difference between a status code of 200 and a network success?

A network success means the request reached the server and a response came back. A status code of 200 means the server handled the request as success. A `fetch` call can have a network success with a 500 status, so both checks are needed in real code.

# Moderate Questions (51-100)

## 51: How do you set both a total timeout and a header timeout for a request?

Use `AbortSignal.timeout` for the total time limit of the call. Set `headersTimeout` and `bodyTimeout` on the `Agent` for the lower-level limits, so a server that stops sending data is also cut off. The signal covers the whole call, including reading the body, when you pass it to `fetch` and then read the body in the same flow.

## 52: How do you retry a fetch call with exponential backoff?

Write a loop that waits longer after each failed attempt, and retry only on errors that can be retried, such as network errors and status codes 429, 500, 502, 503 and 504. Keep the number of attempts small.

```js
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

async function fetchWithRetry(url, options = {}, maxAttempts = 4) {
  let delay = 250;
  for (let attempt = 1; ; attempt++) {
    try {
      const res = await fetch(url, options);
      const retryable = [429, 500, 502, 503, 504].includes(res.status);
      if (!retryable || attempt === maxAttempts) return res;
    } catch (err) {
      if (attempt === maxAttempts) throw err;
    }
    await sleep(delay);
    delay *= 2;
  }
}
```

## 53: Which HTTP methods should you retry automatically?

Retry methods that are safe or idempotent, such as `GET`, `HEAD`, `PUT` and `DELETE`. A `POST` may create a duplicate record if the first attempt reached the server, so retry it only when the server supports an idempotency key or the operation is safe to repeat.

## 54: How do you respect the Retry-After header?

When a server sends `Retry-After`, wait for that time before the next attempt. The value is either a number of seconds or an HTTP date. Use it in place of your own backoff delay when it is present.

```js
function retryAfterMs(res) {
  const value = res.headers.get("retry-after");
  if (!value) return null;
  const seconds = Number(value);
  if (!Number.isNaN(seconds)) return seconds * 1000;
  const date = Date.parse(value);
  return Number.isNaN(date) ? null : Math.max(0, date - Date.now());
}
```

## 55: How do you stream a request body with fetch?

Pass a `ReadableStream` or an async generator as `body`, and set `duplex: 'half'`. Node.js requires the `duplex` option for a streamed request body.

```js
import { createReadStream } from "node:fs";
import { Readable } from "node:stream";

const file = createReadStream("./backup.tar.gz");
await fetch("https://example.com/upload", {
  method: "PUT",
  body: Readable.toWeb(file),
  duplex: "half",
});
```

## 56: How do you stream a response to a file?

Convert the response body to a Node.js stream with `Readable.fromWeb`, then pipe it into a file write stream with `pipeline` from `node:stream/promises`. This keeps memory use low for large files.

```js
import { createWriteStream } from "node:fs";
import { Readable } from "node:stream";
import { pipeline } from "node:stream/promises";

const res = await fetch("https://example.com/report.csv");
if (!res.ok) throw new Error(`HTTP ${res.status}`);
await pipeline(Readable.fromWeb(res.body), createWriteStream("./report.csv"));
```

## 57: How do you read newline-delimited JSON from a fetch stream?

Decode the chunks with `TextDecoder`, keep any partial line between chunks, and parse each complete line with `JSON.parse`. A chunk can end in the middle of a line, so the leftover text must be kept.

```js
const res = await fetch("https://example.com/events.ndjson");
const decoder = new TextDecoder();
let buffer = "";
for await (const chunk of res.body) {
  buffer += decoder.decode(chunk, { stream: true });
  const lines = buffer.split("\n");
  buffer = lines.pop();
  for (const line of lines) {
    if (line.trim()) console.log(JSON.parse(line));
  }
}
```

## 58: How do you track download progress?

Read the body stream chunk by chunk and add up the byte lengths. Use the `content-length` header for the total size when the server sends it, because chunked responses may not include it.

## 59: How do you use undici.request to read a JSON response?

Call `request` with the URL and options, check `statusCode`, and then call `await body.json()`. This is a good choice when you want the lower-level control of Undici and do not need the Web Fetch types.

```js
import { request } from "undici";

const { statusCode, body } = await request("https://example.com/api/items", {
  headers: { accept: "application/json" },
});
if (statusCode !== 200) {
  await body.dump();
  throw new Error(`Unexpected status ${statusCode}`);
}
const items = await body.json();
```

## 60: Why should you call body.dump on an unwanted response?

`dump` reads and discards the body up to a size limit so the connection can go back to the pool. Without it, the socket stays busy, and the pool can fill up with requests that never finish.

## 61: How do you use undici.stream?

Pass a factory function as the third argument. The factory receives the status code and headers, and it returns a writable stream. Undici then writes the response body into that stream.

```js
import { createWriteStream } from "node:fs";
import { stream } from "undici";

await stream(
  "https://example.com/file.zip",
  { method: "GET" },
  ({ statusCode }) => {
    if (statusCode !== 200) throw new Error(`Status ${statusCode}`);
    return createWriteStream("./file.zip");
  },
);
```

## 62: When would you pick undici.pipeline?

Use `pipeline` when a service receives a request and must pass its body on to another service without buffering it. You write the incoming data into the returned duplex stream, and the response from the upstream service comes out of it.

## 63: How do you create an Agent with tuned settings?

Pass the options to `new Agent`. Common options are `keepAliveTimeout`, `keepAliveMaxTimeout`, `connections`, `pipelining`, `headersTimeout` and `bodyTimeout`. Change one option at a time and measure the result.

```js
import { Agent } from "undici";

const agent = new Agent({
  connections: 50,
  keepAliveTimeout: 4_000,
  headersTimeout: 10_000,
  bodyTimeout: 30_000,
});
```

## 64: What does the connections option mean?

For `Agent` and `Pool`, `connections` caps the number of sockets the dispatcher opens for each origin. Leaving it unset means no fixed cap. A cap protects the remote server and your own process from opening too many sockets at once.

## 65: When do you use a Client instead of a Pool?

Use a `Client` for one origin when you only need one connection, such as a single long-lived link to a local service. Use a `Pool` when you need parallel requests to the same origin and want a limit on the number of connections.

## 66: What is a common mistake with setGlobalDispatcher?

The change applies only to requests made after the call. Requests already in progress keep their old dispatcher. Another mistake is to call it in several modules, which makes the settings hard to trace, so call it once in the entry point of the app.

## 67: How do you route traffic through a proxy that needs a token?

Pass a `token` option to `ProxyAgent`. Undici sends it as the `proxy-authorization` header. You can also pass `headers` for any extra header the proxy needs.

```js
import { ProxyAgent, setGlobalDispatcher } from "undici";

setGlobalDispatcher(
  new ProxyAgent({
    uri: "http://proxy.internal:3128",
    token: `Basic ${Buffer.from("user:secret").toString("base64")}`,
  }),
);
```

## 68: How does EnvHttpProxyAgent decide whether to use the proxy?

It reads `http_proxy` and `https_proxy` for the proxy address, and `no_proxy` for hosts that must be reached directly. Requests to a host listed in `no_proxy` skip the proxy. Set these variables in the process environment before the app starts.

## 69: What is the retry interceptor?

The `retry` interceptor retries failed requests inside Undici, so your application code does not need a loop. You add it to a dispatcher with `compose`. Its options include `maxRetries`, `minTimeout`, `maxTimeout`, `timeoutFactor` and `statusCodes`.

```js
import { Agent, interceptors, setGlobalDispatcher } from "undici";

setGlobalDispatcher(
  new Agent().compose(
    interceptors.retry({ maxRetries: 3, minTimeout: 500, maxTimeout: 5000 }),
  ),
);
```

## 70: What does Dispatcher.compose do?

`compose` wraps a dispatcher with one or more interceptors and returns a new dispatcher. Each interceptor receives the next dispatch function, and it can change the request, the response or the error. You can pass the interceptors as separate arguments or as an array.

## 71: What is the redirect interceptor for?

The `redirect` interceptor follows 3xx responses inside Undici. Its options include `maxRedirections`, `throwOnMaxRedirect`, `stripHeadersOnRedirect` and `stripHeadersOnCrossOriginRedirect`. The last option removes sensitive headers, such as `authorization`, when a redirect goes to another origin.

## 72: What is the dns interceptor?

The `dns` interceptor caches DNS lookups and can spread requests across the IP addresses a name resolves to. Its options include `maxTTL`, `maxItems`, `dualStack` and `affinity`. Use it when DNS lookups add delay on every request or when you need to control which address a host uses.

## 73: What is the decompress interceptor?

`decompress` removes gzip, deflate and Brotli encoding from response bodies inside Undici. `fetch` already decodes compressed responses for you, so you mostly need this interceptor when you use `undici.request` and want the body already decoded.

## 74: How do you write a simple custom interceptor?

An interceptor is a function that takes the next `dispatch` function and returns a new dispatch function. Inside it, you can change the options before calling `dispatch`, or wrap the handler to inspect the response.

```js
function addRequestId(dispatch) {
  return (opts, handler) => {
    const headers = { ...opts.headers, "x-request-id": crypto.randomUUID() };
    return dispatch({ ...opts, headers }, handler);
  };
}

const agent = new Agent().compose(addRequestId);
```

## 75: What is MockAgent used for?

`MockAgent` replaces real network calls in tests. You make it the global dispatcher, define which requests to match, and return canned responses. The test runs without any server, and it fails fast when an unexpected request is made.

## 76: How do you mock a GET request with MockAgent?

Create a `MockAgent`, call `setGlobalDispatcher` with it, get the mock pool for the origin, and then call `intercept` and `reply`. After that, any `fetch` call to that origin and path gets the canned response.

```js
import { MockAgent, setGlobalDispatcher } from "undici";

const mockAgent = new MockAgent();
setGlobalDispatcher(mockAgent);

mockAgent
  .get("https://api.example.com")
  .intercept({ path: "/items/1", method: "GET" })
  .reply(200, { id: 1, name: "pencil" });

const res = await fetch("https://api.example.com/items/1");
console.log(await res.json()); // { id: 1, name: 'pencil' }
```

## 77: How do you make a mocked request fail with a network error?

Use `replyWithError` on the interceptor. The `fetch` call then rejects, which lets you test your error handling without a real network failure.

## 78: How do you make a mocked response repeat for several calls?

Chain `persist()` to keep the interceptor for every call, or `times(n)` to use it for a fixed number of calls. Without either one, the interceptor is used once.

## 79: What does disableNetConnect do?

`disableNetConnect()` makes any request that has no matching interceptor throw an error instead of reaching the real network. Call it in test setup so tests cannot call live services by accident.

## 80: How do you check that all mocked calls were used?

Call `mockAgent.assertNoPendingInterceptors()` at the end of a test. It throws if an interceptor was defined but never matched, which catches code paths that did not run as the test expected.

## 81: How do you restore the real network after tests?

Call `await mockAgent.close()` to close the mock dispatcher, and set the global dispatcher back to a real `Agent` if other code in the same process needs it. Use `deactivate()` and `activate()` to switch the mock on and off without closing it.

## 82: How do you test retry behavior with MockAgent?

Define the failing response once, then the successful one, in the order the client should see them. Chain several interceptors on the same path, each with its own `reply`. Then assert that the final response is the one you expected.

## 83: What error codes should you handle from Undici?

Undici errors have a `code` property such as `UND_ERR_CONNECT_TIMEOUT` for a connect timeout and `UND_ERR_HEADERS_TIMEOUT` for a server that did not send headers in time. When you use `fetch`, look at `err.cause.code`, since the top-level error is only `fetch failed`.

```js
try {
  await fetch(url, { signal: AbortSignal.timeout(10_000) });
} catch (err) {
  if (err.name === "TimeoutError") return "timed out";
  if (err.cause?.code === "UND_ERR_HEADERS_TIMEOUT") return "slow headers";
  throw err;
}
```

## 84: How do you tell a timeout from a manual abort?

Check `err.name`. A signal from `AbortSignal.timeout` rejects with `TimeoutError`, while a manual `controller.abort()` rejects with `AbortError`. Handle them differently, since a timeout may deserve a retry and a user cancel usually does not.

## 85: What is the responseError interceptor?

`responseError` turns 4xx and 5xx responses into a `ResponseError` exception. This is useful with `undici.request` when you want error statuses to fail the call, as `fetch` does not do this for you.

## 86: How do you limit the number of concurrent requests to one service?

Set `connections` on the `Pool` or `Agent` for that origin. Requests beyond the limit wait in a queue until a socket is free. This works without extra code, but a queue that grows without end will cause long latency, so cap the queue at the caller too.

## 87: Does fetch in Node.js use HTTP/2 by default?

No. The built-in `fetch` uses HTTP/1.1 with keep-alive. Undici has an experimental option for HTTP/2 negotiation, but check the current docs for its state before you rely on it in production.

## 88: How do you add a custom CA certificate for an internal HTTPS service?

Pass the certificate in the `connect` options of the `Agent`. Use the `ca` field with the PEM text, or read it from a file with `readFileSync`.

```js
import { readFileSync } from "node:fs";
import { Agent } from "undici";

const agent = new Agent({
  connect: { ca: readFileSync("./internal-ca.pem") },
});
const res = await fetch("https://internal.example.com/status", {
  dispatcher: agent,
});
```

## 89: How do you use client certificates with fetch?

Set `cert` and `key` in the `connect` options of an `Agent`, then pass it as the dispatcher. Use this for mutual TLS when the server requires a client certificate.

## 90: How do you send a custom User-Agent header?

Set the `user-agent` header in the options. Undici sends a default value when you do not set one, so an explicit header is the way to identify your service in server logs.

## 91: How do you read the response of a 204 No Content request?

Do not call `json()`. A 204 has no body, so `response.body` is `null`. Check `res.status === 204` first, or read `res.text()` and get an empty string.

## 92: How do you handle a 429 response in a client helper?

Read `Retry-After` when the server sends it, wait for that time, then retry. If the header is missing, use an exponential delay with a random part added, so many clients do not retry at the same moment.

## 93: How do you test fetch against a real local server?

Start a `node:http` server on port zero, read the assigned port, and call `fetch` with that address. Close the server in the test cleanup. This tests the full path, including headers and streaming, without mocking.

```js
import { createServer } from "node:http";

const server = createServer((req, res) => {
  res.setHeader("content-type", "application/json");
  res.end(JSON.stringify({ path: req.url }));
});
await new Promise((resolve) => server.listen(0, "127.0.0.1", resolve));
const { port } = server.address();
const res = await fetch(`http://127.0.0.1:${port}/ping`);
console.log(await res.json());
server.close();
```

## 94: What does the abort signal do while reading the body?

The signal stays active after the headers arrive. If it aborts during a streamed read, the read rejects and the connection closes. This means a timeout signal also limits slow body reads, as long as the same signal is still in use.

## 95: Why are Undici's default socket limits important?

Without a `connections` limit, a burst of requests can open many sockets at once. This may exhaust file descriptors or overload the remote server. Set a limit on each dispatcher you use for a busy origin.

## 96: How do you choose keepAliveTimeout?

Set it below the idle timeout of the server or load balancer in front of it. If the client keeps a socket that the server has already closed, the next request fails with a reset error. Many load balancers close idle connections after a short time, so check that value first.

## 97: What is a stale socket error?

It is a reset error, such as `ECONNRESET` or `UND_ERR_SOCKET`, on a request that reuses an idle connection. The server closed the socket while the client thought it was still open. Lower the client `keepAliveTimeout` and retry the request once if the method is safe.

## 98: What does the keepalive option in fetch do in Node.js?

The `keepalive` option in browsers lets a request outlive the page. In Node.js, the connection reuse comes from the dispatcher and not from this option. Do not assume that setting it changes connection reuse in Node.js.

## 99: How do you transform a request before it leaves the process?

Write an interceptor that changes the options, such as adding a signing header or a trace id, and attach it with `compose`. Every request that goes through that dispatcher gets the change, so you do not repeat the code in each call site.

## 100: When would you use undici.request instead of fetch?

Use `undici.request` when you need the lower-level API, such as a dispatcher with interceptors, precise control of headers and bodies, or a high-volume client where you read the body directly. Use `fetch` for most application code, because it is standard and works the same in browsers.

# Advanced Questions (101-150)

## 101: How are the main Undici classes layered?

A `Dispatcher` is the base interface with `dispatch`, `request`, `stream`, `pipeline` and `close`. `Client` implements it for one origin with one or more sockets, `Pool` holds several `Client` instances for one origin, and `Agent` holds a `Pool` per origin. Interceptors wrap any of them through `compose`, which is why the same retry or cache logic works at every level.

## 102: What are the handler callbacks in a dispatch call?

A handler is an object with callbacks for the stages of one request: the connection, the response headers, each body chunk, completion and errors. The low-level `dispatch` API calls these callbacks directly. The higher-level `request`, `stream` and `pipeline` functions are built on top of the same mechanism. The exact callback names have changed between Undici versions, so check the handler docs for the version you run.

## 103: Why does fetch return body as a Web Streams ReadableStream?

The Fetch standard defines the body as a Web Streams object, so the same code works in browsers and in Node.js. Web Streams add some overhead compared with Node.js streams, because each chunk crosses an extra layer. This is one reason `undici.request` can be faster for hot paths.

## 104: How does backpressure work when you stream a response?

When the consumer reads slowly, the stream queue fills up, and Undici pauses reading from the socket. This stops memory from growing without limit. You must keep reading or cancel the body, because a stalled reader keeps the socket busy.

## 105: What is head-of-line blocking with pipelining?

With pipelining, responses on one connection must come back in order. A slow response at the front of the queue delays every response behind it, even when those responses are ready. This is why pipelining is off by default and why a high pipelining value can hurt latency.

## 106: Why do keep-alive timeouts cause random ECONNRESET errors?

The client and the server each have their own idle timer. If the server closes first, the client may send a request on a socket that is already closing, and the request fails. Keep the client timeout shorter than the server or load balancer idle timeout, and retry once for safe methods.

## 107: What is a connection storm, and how do you prevent it?

A connection storm happens when many requests start at once and each opens a new socket, such as after a deploy or a cache flush. Set `connections` to a fixed limit, add jitter to retries, and warm up the pool with a small number of requests before traffic arrives.

## 108: How do you make a POST safe to retry?

Send an `Idempotency-Key` header with a value that stays the same across retries of the same logical action. The server stores the result of the first call and returns it for repeats. Without server support, a retry of a POST can create a duplicate record.

## 109: What is a retry budget?

A retry budget limits the number of retries to a percentage of normal traffic, such as ten percent of requests over the last minute. Without it, a slow dependency gets more load from retries at the moment it is least able to handle it. Implement the budget in your own interceptor or client wrapper.

## 110: How would you build a circuit breaker on top of Undici?

Write an interceptor that counts failures for each origin. When the count passes a threshold, the interceptor fails requests immediately for a cool-down period, then lets a few trial requests through. Put it in a `compose` chain so every call through that dispatcher is covered.

## 111: How does the cache interceptor decide what to store?

The `cache` interceptor stores responses for the methods in `methods`, which default to `GET` and `HEAD`. It follows `Cache-Control` and related headers, and `cacheByDefault` lets you cache responses that have no caching headers. It must be composed after `redirect`, or `compose` throws an `InvalidArgumentError`.

## 112: How do you use a custom store with the cache interceptor?

Pass a `store` option that follows the cache store interface described in the Undici docs. The default store is an in-memory store. A custom store lets you share cached responses across processes, but check the store's TTL and size limits, because a cache with no bounds can grow without end.

## 113: What does the deduplicate interceptor do?

It merges identical in-flight requests so only one goes to the origin, and every caller receives the same response. This helps when many parts of an app ask for the same resource at the same moment. Check its `methods`, `skipHeaderNames` and `excludeHeaderNames` options, because requests with different auth headers should not be merged.

## 114: How does the dns interceptor choose an address?

It resolves the host, keeps the results for up to `maxTTL` milliseconds, and limits the list to `maxItems`. With `dualStack`, it can try both IPv4 and IPv6 addresses. The `affinity` option and the `pick` function let you choose a specific address, for example to keep a client on the same backend.

## 115: What is autoSelectFamily?

It enables the happy eyeballs algorithm, which tries IPv6 and IPv4 addresses in parallel with a short delay. This avoids long waits when one address family is broken. It is an option on the `Agent`, and the default may change between versions, so check your Node.js release notes.

## 116: How do you pin a specific server certificate?

Set a custom `checkServerIdentity` function in the `connect` options, or compare the public key hash of the server certificate after the connection opens. Pinning adds a maintenance cost when the server rotates keys, so plan a rollout that allows both old and new pins for a while.

## 117: How do you use a proxy that requires a CONNECT tunnel?

Set `proxyTunnel: true` on `ProxyAgent`, which forces a `CONNECT` request even for plain HTTP targets. Use `requestTls` for the target TLS settings and `proxyTls` for the connection to the proxy. Check that the proxy allows `CONNECT` to the ports you need.

## 118: How do you stop SSRF attacks when a user chooses the URL?

Check the URL scheme and hostname against an allowlist first. Then resolve the host yourself, reject private and loopback addresses, and connect to the resolved address. A check on the string alone can be bypassed by DNS rebinding, where the name resolves to a private address when the request is made.

## 119: Why should redirects strip authorization headers?

A redirect to another origin can send the `authorization` or `cookie` header to a host you did not intend to trust. Use `stripHeadersOnCrossOriginRedirect` on the redirect interceptor, or avoid following redirects for authenticated calls.

## 120: What is a common cause of memory growth with fetch?

The main cause is a response body that nobody reads. The socket stays busy, and the pool keeps the request object alive. Always consume, cancel or dump the body, including on error paths.

```js
const res = await fetch(url);
if (!res.ok) {
  await res.body?.cancel();
  throw new Error(`HTTP ${res.status}`);
}
```

## 121: What header values does Undici reject?

Undici rejects header names and values that contain characters that could break the HTTP message, such as carriage return and line feed characters. This protects against header injection when a value comes from user input. Still validate input yourself, because a rejected request is still a failed request for your user.

## 122: How do you compare performance between fetch and undici.request?

Run both in the same process and the same network conditions, with the same payload size and concurrency. Measure throughput, latency percentiles and memory use. Do not trust one short run, and do not compare a cold start with a warm pool.

## 123: What tools can you use to load test an HTTP client?

Common choices are autocannon and k6, which send traffic and report latency and throughput. Point them at a local test server first, so the remote service is not the bottleneck. Record the dispatcher settings with the result so the numbers can be repeated.

## 124: What can block the event loop when you process a big response?

Calling `JSON.parse` on a large body or running heavy work on each chunk blocks the event loop. The HTTP work continues in the background, but your other requests wait. For large payloads, stream the data and parse it in smaller pieces, or move the parsing to a worker thread.

## 125: How do you trace Undici requests?

Undici publishes events on `diagnostics_channel`, with channel names such as `undici:request:create` and `undici:request:headers`. Subscribe to them to log timing and status codes. The OpenTelemetry Undici instrumentation package builds traces from these events.

## 126: What is the risk of having two copies of Undici in one process?

The built-in `fetch` uses the copy bundled with Node.js, and the npm package may be a different version. Both share the global dispatcher through a symbol key, so `setGlobalDispatcher` from either copy can work. Version differences can still change behavior, so pin the npm version to the one your Node.js release ships, or use only one copy.

## 127: How do you replace the built-in fetch with the npm package?

Import `fetch` from the `undici` package and call it the same way as the global function. This gives you the npm version's behavior and features, which can differ from the bundled one. Use this when you need a feature that only the newer package has, and test the upgrade across your whole app.

## 128: How do you shut down an Agent cleanly?

Call `await agent.close()` to let in-flight requests finish and then close the sockets. Call `agent.destroy()` when you need to stop right away, which fails the requests that are still running. Use `close()` during normal shutdown and `destroy()` only when a deadline has passed.

## 129: How do you size a Pool?

Use Little's law as a starting point: concurrency equals request rate times average latency. For example, 200 requests per second at 0.5 seconds each needs about 100 requests in flight. Set the connection limit a bit above that value, then check queue time and error rate under load.

## 130: How do you make tests isolated when they share a MockAgent?

Create a new `MockAgent` in each test file or test setup, and reset it after each test. Call `enableCallHistory` if you want to inspect which requests were made. Share one global mock only when the tests run in a single process and never in parallel.

## 131: How do you test retry timing without waiting in real time?

Use fake timers from `node:test` through `mock.timers.enable`, or inject the sleep function into your retry helper. Pass the delay as a parameter so the test can check the backoff values without slowing down the suite.

## 132: What did Undici 7 change for fetch?

Undici 7 tightened its conformance to the Fetch standard, and it is the version that Node.js 24 uses. Some behavior that worked in Undici 6 may now fail, so read the release notes before you upgrade your npm package. Test redirects, headers and body handling in your own code during the upgrade.

## 133: How do you move from axios or node-fetch to native fetch?

Map each call to `fetch`, since most features have a direct equivalent: a `timeout` option becomes `AbortSignal.timeout`, and interceptors become wrapper functions or Undici interceptors. Check the error model, because `fetch` does not throw on error statuses. Move one module at a time and run tests after each step.

## 134: How do you parse Server-Sent Events from a fetch stream?

Read the body with a `TextDecoder`, split the text on blank lines, and read each `data:` line. Keep the leftover text between chunks, as with NDJSON. Handle reconnection and the `Last-Event-ID` header in your own code, because `fetch` does not do it for you.

## 135: How do you cancel a streamed read cleanly?

Call `reader.cancel()` or break out of a `for await` loop, which cancels the stream. Cancelling tells Undici to stop reading and close or reuse the socket. Keep an abort signal on the request too, so a stalled read can be stopped from outside the loop.

## 136: Why can a streamed request body not be replayed on retry?

A `ReadableStream` can be read only once. Once a retry starts, the earlier stream is already used up. Buffer the body in memory or on disk if you need retries, or pass a function that creates a new stream for each attempt.

## 137: What is a good design for an HTTP client wrapper?

Wrap `fetch` or `Agent` in one module that sets the base URL, timeouts, default headers, retry policy and error type. Return parsed values and typed errors, and keep the raw response private. Tests then mock one module rather than every call site.

## 138: How do you handle the hop-by-hop headers in a proxy?

Remove headers such as `connection`, `keep-alive`, `transfer-encoding` and `upgrade` before you forward a message, because they apply only to one hop. Forwarding them can break the framing of the next connection. Rebuild `content-length` if the body changes.

## 139: How do you limit requests per second on a client?

Use a token bucket or a sliding window in front of the dispatcher. The limiter must run before the request is sent, and it must handle the queue, so callers do not wait forever. Combine it with the `connections` limit, since each limit controls a different resource.

## 140: How does concurrency differ between HTTP/1.1 and HTTP/2?

HTTP/1.1 sends one response at a time per connection, unless you use pipelining. HTTP/2 multiplexes many streams over one connection. With the default fetch setup, the limit that matters for concurrency is the number of connections per origin, which you set with `connections`.

## 141: Why do you see slow requests after a long idle period?

The socket may have been closed by the server, so the client makes a new TCP and TLS connection, which adds latency. Warm up the connection before a burst of traffic, or send a cheap health request on a timer to keep the socket active.

## 142: How do you read pool statistics in production?

Check whether your Undici version exposes pool statistics, or keep your own counters around each call. Track the running count, the queued count and the error codes. Watch for a growing queue, since it shows that the connection limit is too low or the origin is slow.

## 143: Scenario: latency spikes at 2000 requests per second to one API. Where do you start?

Check the queue time and socket count first. If requests wait in the queue, raise `connections` if the origin can handle more load. If connections are fine, measure the origin response time, DNS time and TLS setup time separately using diagnostics events, then fix the slowest one.

## 144: Scenario: requests fail with ECONNRESET every few minutes. What do you check?

Compare the client `keepAliveTimeout` with the server and load balancer idle timeout. Check whether the failing requests reuse old sockets. Lower the client timeout below the server timeout, and retry safe methods once.

## 145: Scenario: the process memory grows over time while it makes fetch calls. What do you look for?

Look for response bodies that are never read or cancelled, especially on error paths. Look for unbounded caches, such as a custom cache store with no size limit. Take heap snapshots at two points in time and compare the retained objects.

## 146: Scenario: you must upload a multi-gigabyte file from disk to an API. How do you do it?

Stream the file with `createReadStream`, convert it to a web stream with `Readable.toWeb`, and pass it as the body with `duplex: 'half'`. Do not read the file into a buffer. Plan for a retry strategy, since a stream cannot be replayed, so you may need a resumable upload protocol on the server.

## 147: Scenario: each tenant needs its own client certificate. How do you design the dispatchers?

Create one `Agent` per tenant with its own `connect` certificate and key, and cache the agents by tenant id. Pass the correct agent as the `dispatcher` option for each call. Close idle agents on a timer so the cache does not grow without limit.

## 148: Scenario: a service must call only a list of approved partner domains. How do you enforce that?

Build an allowlist of exact hostnames, and check each outbound URL before the request. Resolve the host and check the address too, to block DNS tricks. Put the check in an interceptor so every call goes through it, and log the blocked attempts.

## 149: Scenario: you must move a service from axios to native fetch in a large codebase. How do you roll it out safely?

Write a thin wrapper with the same public behavior as the current client. Move one endpoint group at a time behind a feature flag, compare error rates and latency, and remove the old client only after the flag has been at full rollout for a while. Keep tests for timeouts, retries and error shapes in place during the move.

## 150: Scenario: you must choose between fetch, undici.request and a shared Pool for a service that calls one internal API at high volume. What do you pick?

Start with a shared `Agent` or `Pool` with a fixed `connections` limit, and use `fetch` with the `dispatcher` option for most calls, since it keeps the code standard. Move hot paths to `undici.request` only when measurements show that Web Streams overhead matters. Document the limits, measure them under load, and review them after each traffic change.
