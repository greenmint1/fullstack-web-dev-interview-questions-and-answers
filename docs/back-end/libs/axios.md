# Axios Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about Axios: 50 easy, 50 moderate and 50 advanced. The answers target the Axios 1.x line (ES modules and CommonJS builds), including the fetch adapter added in 1.7 and the AbortController based cancellation. Code examples are in JavaScript and Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Axios?](#1-what-is-axios)
- [2: How do you install Axios?](#2-how-do-you-install-axios)
- [3: How do you make a GET request with Axios?](#3-how-do-you-make-a-get-request-with-axios)
- [4: How do you make a POST request with Axios?](#4-how-do-you-make-a-post-request-with-axios)
- [5: What are the HTTP method shortcuts in Axios?](#5-what-are-the-http-method-shortcuts-in-axios)
- [6: What does a response object contain?](#6-what-does-a-response-object-contain)
- [7: What does the data field hold for a JSON response?](#7-what-does-the-data-field-hold-for-a-json-response)
- [8: Does Axios throw an error for a 404 or 500 response?](#8-does-axios-throw-an-error-for-a-404-or-500-response)
- [9: How do you pass query parameters with Axios?](#9-how-do-you-pass-query-parameters-with-axios)
- [10: How do you set request headers in Axios?](#10-how-do-you-set-request-headers-in-axios)
- [11: What is the default timeout in Axios?](#11-what-is-the-default-timeout-in-axios)
- [12: What is the baseURL option?](#12-what-is-the-baseurl-option)
- [13: What does axios.create do?](#13-what-does-axioscreate-do)
- [14: How do you set default values for all requests?](#14-how-do-you-set-default-values-for-all-requests)
- [15: What is the difference between axios.defaults and an instance created with axios.create?](#15-what-is-the-difference-between-axiosdefaults-and-an-instance-created-with-axioscreate)
- [16: How do you send JSON data with a PUT request?](#16-how-do-you-send-json-data-with-a-put-request)
- [17: How do you delete a resource with Axios?](#17-how-do-you-delete-a-resource-with-axios)
- [18: How do you read a single header from a response?](#18-how-do-you-read-a-single-header-from-a-response)
- [19: What is axios.isAxiosError?](#19-what-is-axiosisaxioserror)
- [20: What is an AxiosError?](#20-what-is-an-axioserror)
- [21: What does error.response contain?](#21-what-does-errorresponse-contain)
- [22: What is error.request used for?](#22-what-is-errorrequest-used-for)
- [23: What is the error.code property?](#23-what-is-the-errorcode-property)
- [24: How do you check that a request was cancelled?](#24-how-do-you-check-that-a-request-was-cancelled)
- [25: What does response.config show?](#25-what-does-responseconfig-show)
- [26: How do you read the status code of an error?](#26-how-do-you-read-the-status-code-of-an-error)
- [27: What is the default content type for a JSON body?](#27-what-is-the-default-content-type-for-a-json-body)
- [28: How do you send form data as a URL encoded string?](#28-how-do-you-send-form-data-as-a-url-encoded-string)
- [29: How do you upload a file with Axios?](#29-how-do-you-upload-a-file-with-axios)
- [30: What does responseType do?](#30-what-does-responsetype-do)
- [31: How do you download a file as a Blob in the browser?](#31-how-do-you-download-a-file-as-a-blob-in-the-browser)
- [32: How do you read a response as text?](#32-how-do-you-read-a-response-as-text)
- [33: What is the validateStatus option?](#33-what-is-the-validatestatus-option)
- [34: How do you find out what version of Axios you are running?](#34-how-do-you-find-out-what-version-of-axios-you-are-running)
- [35: What is the HttpStatusCode object?](#35-what-is-the-httpstatuscode-object)
- [36: Can Axios run in the browser and in Node.js with the same code?](#36-can-axios-run-in-the-browser-and-in-nodejs-with-the-same-code)
- [37: What is an adapter in Axios?](#37-what-is-an-adapter-in-axios)
- [38: What is the fetch adapter?](#38-what-is-the-fetch-adapter)
- [39: How do you choose the adapter for one request?](#39-how-do-you-choose-the-adapter-for-one-request)
- [40: What does axios.get return if you do not await it?](#40-what-does-axiosget-return-if-you-do-not-await-it)
- [41: How do you call several requests at the same time?](#41-how-do-you-call-several-requests-at-the-same-time)
- [42: What is the transformResponse option?](#42-what-is-the-transformresponse-option)
- [43: What is the transformRequest option?](#43-what-is-the-transformrequest-option)
- [44: Does Axios send cookies to other domains by default?](#44-does-axios-send-cookies-to-other-domains-by-default)
- [45: What does withCredentials do?](#45-what-does-withcredentials-do)
- [46: How do you use basic authentication with Axios?](#46-how-do-you-use-basic-authentication-with-axios)
- [47: What is the url option and can it be an absolute URL?](#47-what-is-the-url-option-and-can-it-be-an-absolute-url)
- [48: How do you send a request with a custom method name?](#48-how-do-you-send-a-request-with-a-custom-method-name)
- [49: What is the params option used for in a POST request?](#49-what-is-the-params-option-used-for-in-a-post-request)
- [50: What is a common first mistake when using Axios?](#50-what-is-a-common-first-mistake-when-using-axios)

### Moderate Questions (51-100)

- [51: How do you create a reusable API client with Axios?](#51-how-do-you-create-a-reusable-api-client-with-axios)
- [52: What is an interceptor in Axios?](#52-what-is-an-interceptor-in-axios)
- [53: How do you add a request interceptor?](#53-how-do-you-add-a-request-interceptor)
- [54: How do you add a response interceptor?](#54-how-do-you-add-a-response-interceptor)
- [55: Does a response interceptor have to return the response?](#55-does-a-response-interceptor-have-to-return-the-response)
- [56: How do you remove an interceptor?](#56-how-do-you-remove-an-interceptor)
- [57: What order do request interceptors run in?](#57-what-order-do-request-interceptors-run-in)
- [58: What is the runWhen option in a request interceptor?](#58-what-is-the-runwhen-option-in-a-request-interceptor)
- [59: How do you refresh an expired token with interceptors?](#59-how-do-you-refresh-an-expired-token-with-interceptors)
- [60: Why must you guard a token refresh from running in parallel?](#60-why-must-you-guard-a-token-refresh-from-running-in-parallel)
- [61: How do you cancel a request with AbortController?](#61-how-do-you-cancel-a-request-with-abortcontroller)
- [62: Why is CancelToken no longer recommended?](#62-why-is-canceltoken-no-longer-recommended)
- [63: How do you cancel a search request when the user types again?](#63-how-do-you-cancel-a-search-request-when-the-user-types-again)
- [64: What does a timeout error look like?](#64-what-does-a-timeout-error-look-like)
- [65: How do you retry a failed request?](#65-how-do-you-retry-a-failed-request)
- [66: Should you retry a POST request?](#66-should-you-retry-a-post-request)
- [67: What is the paramsSerializer option?](#67-what-is-the-paramsserializer-option)
- [68: How do you send a request with an array in the query string?](#68-how-do-you-send-a-request-with-an-array-in-the-query-string)
- [69: How do you track upload progress?](#69-how-do-you-track-upload-progress)
- [70: How do you track download progress?](#70-how-do-you-track-download-progress)
- [71: How do you stream a response in Node.js?](#71-how-do-you-stream-a-response-in-nodejs)
- [72: What is the maxContentLength option?](#72-what-is-the-maxcontentlength-option)
- [73: What is the maxBodyLength option?](#73-what-is-the-maxbodylength-option)
- [74: How do you use an HTTP proxy with Axios in Node.js?](#74-how-do-you-use-an-http-proxy-with-axios-in-nodejs)
- [75: How do you limit redirects?](#75-how-do-you-limit-redirects)
- [76: How do you handle a TLS certificate that is self signed in Node.js?](#76-how-do-you-handle-a-tls-certificate-that-is-self-signed-in-nodejs)
- [77: How do you set a custom agent for keep alive connections?](#77-how-do-you-set-a-custom-agent-for-keep-alive-connections)
- [78: What does decompress do?](#78-what-does-decompress-do)
- [79: What does the xsrfCookieName and xsrfHeaderName pair do?](#79-what-does-the-xsrfcookiename-and-xsrfheadername-pair-do)
- [80: What does withXSRFToken do?](#80-what-does-withxsrftoken-do)
- [81: How do you type the response data in TypeScript?](#81-how-do-you-type-the-response-data-in-typescript)
- [82: How do you mock Axios in unit tests?](#82-how-do-you-mock-axios-in-unit-tests)
- [83: Why is msw a good choice for testing Axios?](#83-why-is-msw-a-good-choice-for-testing-axios)
- [84: How do you set a default header that only applies to one instance?](#84-how-do-you-set-a-default-header-that-only-applies-to-one-instance)
- [85: What is the difference between headers.common and headers.get?](#85-what-is-the-difference-between-headerscommon-and-headersget)
- [86: What is the AxiosHeaders class?](#86-what-is-the-axiosheaders-class)
- [87: How do you read the content type header from a response?](#87-how-do-you-read-the-content-type-header-from-a-response)
- [88: What does transitional.silentJSONParsing do?](#88-what-does-transitionalsilentjsonparsing-do)
- [89: What does transitional.forcedJSONParsing do?](#89-what-does-transitionalforcedjsonparsing-do)
- [90: What is the axios.all function and should you use it?](#90-what-is-the-axiosall-function-and-should-you-use-it)
- [91: How do you handle a partial failure with several requests?](#91-how-do-you-handle-a-partial-failure-with-several-requests)
- [92: How do you turn an AxiosError into a message for the user?](#92-how-do-you-turn-an-axioserror-into-a-message-for-the-user)
- [93: What is error.toJSON()?](#93-what-is-errortojson)
- [94: How do you create your own error class based on AxiosError?](#94-how-do-you-create-your-own-error-class-based-on-axioserror)
- [95: How do you run the same request on the server and the client in one app?](#95-how-do-you-run-the-same-request-on-the-server-and-the-client-in-one-app)
- [96: How do you forward cookies from an incoming request in a server side call?](#96-how-do-you-forward-cookies-from-an-incoming-request-in-a-server-side-call)
- [97: How do you convert a plain object to FormData?](#97-how-do-you-convert-a-plain-object-to-formdata)
- [98: What does axios.formToJSON do?](#98-what-does-axiosformtojson-do)
- [99: How do you use Axios with the Fetch API style of options?](#99-how-do-you-use-axios-with-the-fetch-api-style-of-options)
- [100: How do you pick between the global Axios object and an instance in a large app?](#100-how-do-you-pick-between-the-global-axios-object-and-an-instance-in-a-large-app)

### Advanced Questions (101-150)

- [101: How does Axios pick an adapter in Node.js and in the browser?](#101-how-does-axios-pick-an-adapter-in-nodejs-and-in-the-browser)
- [102: How would you write a custom adapter?](#102-how-would-you-write-a-custom-adapter)
- [103: How do you mock the network in a test without a real server?](#103-how-do-you-mock-the-network-in-a-test-without-a-real-server)
- [104: How does the merge of config work in Axios?](#104-how-does-the-merge-of-config-work-in-axios)
- [105: What does mergeConfig do?](#105-what-does-mergeconfig-do)
- [106: How do you design an API layer for many services?](#106-how-do-you-design-an-api-layer-for-many-services)
- [107: How do you handle a token refresh without sending the refreshed request twice?](#107-how-do-you-handle-a-token-refresh-without-sending-the-refreshed-request-twice)
- [108: Why can a response interceptor that retries cause an infinite loop?](#108-why-can-a-response-interceptor-that-retries-cause-an-infinite-loop)
- [109: How does AbortController work with a timeout?](#109-how-does-abortcontroller-work-with-a-timeout)
- [110: How do you cancel all in flight requests when a user leaves a page?](#110-how-do-you-cancel-all-in-flight-requests-when-a-user-leaves-a-page)
- [111: What is a memory leak risk with interceptors?](#111-what-is-a-memory-leak-risk-with-interceptors)
- [112: How do you make a streaming request for server sent events with Axios?](#112-how-do-you-make-a-streaming-request-for-server-sent-events-with-axios)
- [113: How does Axios handle the Content-Length header for a stream upload in Node.js?](#113-how-does-axios-handle-the-content-length-header-for-a-stream-upload-in-nodejs)
- [114: What are the security risks of the auth option?](#114-what-are-the-security-risks-of-the-auth-option)
- [115: Why should you avoid logging the whole config object?](#115-why-should-you-avoid-logging-the-whole-config-object)
- [116: How do you protect against SSRF when a user supplies a URL to Axios on the server?](#116-how-do-you-protect-against-ssrf-when-a-user-supplies-a-url-to-axios-on-the-server)
- [117: What is the header injection risk in Axios and how do you avoid it?](#117-what-is-the-header-injection-risk-in-axios-and-how-do-you-avoid-it)
- [118: What did the Axios 1.x security fixes change about prototype pollution?](#118-what-did-the-axios-1x-security-fixes-change-about-prototype-pollution)
- [119: How do you handle the Set-Cookie header in Node.js?](#119-how-do-you-handle-the-set-cookie-header-in-nodejs)
- [120: What does beforeRedirect do in Node.js?](#120-what-does-beforeredirect-do-in-nodejs)
- [121: What is the lookup option?](#121-what-is-the-lookup-option)
- [122: How does Axios behave with HTTP keep alive and connection pools in Node.js?](#122-how-does-axios-behave-with-http-keep-alive-and-connection-pools-in-nodejs)
- [123: How do you measure the time a request takes?](#123-how-do-you-measure-the-time-a-request-takes)
- [124: How do you reduce the bundle size when you use Axios in a browser app?](#124-how-do-you-reduce-the-bundle-size-when-you-use-axios-in-a-browser-app)
- [125: What is the effect of Axios on tree shaking?](#125-what-is-the-effect-of-axios-on-tree-shaking)
- [126: How do you make Axios work with ES modules and CommonJS in Node.js?](#126-how-do-you-make-axios-work-with-es-modules-and-commonjs-in-nodejs)
- [127: How do you test a timeout behavior?](#127-how-do-you-test-a-timeout-behavior)
- [128: How do you handle a 429 response with the Retry-After header?](#128-how-do-you-handle-a-429-response-with-the-retry-after-header)
- [129: What is exponential backoff with jitter?](#129-what-is-exponential-backoff-with-jitter)
- [130: How do you make a request idempotent for safe retries?](#130-how-do-you-make-a-request-idempotent-for-safe-retries)
- [131: How do you log requests for tracing across services?](#131-how-do-you-log-requests-for-tracing-across-services)
- [132: What is a good way to organize error handling for many endpoints?](#132-what-is-a-good-way-to-organize-error-handling-for-many-endpoints)
- [133: How do you handle partial responses or a body that is cut off?](#133-how-do-you-handle-partial-responses-or-a-body-that-is-cut-off)
- [134: How do you get the response of a failed request from a 5xx error in a generic handler?](#134-how-do-you-get-the-response-of-a-failed-request-from-a-5xx-error-in-a-generic-handler)
- [135: How do you use Axios with a service worker?](#135-how-do-you-use-axios-with-a-service-worker)
- [136: How do you use Axios with React Query or TanStack Query?](#136-how-do-you-use-axios-with-react-query-or-tanstack-query)
- [137: How do you use Axios with a Node.js worker thread?](#137-how-do-you-use-axios-with-a-nodejs-worker-thread)
- [138: How does Axios behave with a very large JSON response?](#138-how-does-axios-behave-with-a-very-large-json-response)
- [139: What is the memory cost of responseType: 'arraybuffer'?](#139-what-is-the-memory-cost-of-responsetype-arraybuffer)
- [140: How do you parse a CSV response with Axios?](#140-how-do-you-parse-a-csv-response-with-axios)
- [141: How do you handle a redirect that changes the method from POST to GET?](#141-how-do-you-handle-a-redirect-that-changes-the-method-from-post-to-get)
- [142: What happens with the Authorization header when a redirect goes to another host?](#142-what-happens-with-the-authorization-header-when-a-redirect-goes-to-another-host)
- [143: How do you verify that Axios sends the correct body for a PATCH request?](#143-how-do-you-verify-that-axios-sends-the-correct-body-for-a-patch-request)
- [144: What is a good strategy for upgrading from Axios 0.x to 1.x?](#144-what-is-a-good-strategy-for-upgrading-from-axios-0x-to-1x)
- [145: How do you keep the Axios version safe in a large project?](#145-how-do-you-keep-the-axios-version-safe-in-a-large-project)
- [146: Why would you choose the fetch adapter over the http adapter in Node.js?](#146-why-would-you-choose-the-fetch-adapter-over-the-http-adapter-in-nodejs)
- [147: How do you design a retry policy for a payment API?](#147-how-do-you-design-a-retry-policy-for-a-payment-api)
- [148: How do you test an interceptor that refreshes a token?](#148-how-do-you-test-an-interceptor-that-refreshes-a-token)
- [149: What are the trade-offs between one shared Axios instance and per request instances?](#149-what-are-the-trade-offs-between-one-shared-axios-instance-and-per-request-instances)
- [150: How would you explain Axios to a team that uses fetch everywhere?](#150-how-would-you-explain-axios-to-a-team-that-uses-fetch-everywhere)

---

# Easy Questions (1-50)

## 1: What is Axios?

Axios is a promise based HTTP client. It works in the browser and in Node.js with one API. You send a request with a method such as `axios.get` or `axios.post`, and you get back a promise that resolves to a response object.

## 2: How do you install Axios?

Run `npm install axios` in your project. You can also load it from a CDN in the browser, but npm is the usual way in a Node.js or bundled front end project.

```bash
npm install axios
```

## 3: How do you make a GET request with Axios?

Call `axios.get` with the URL. The response data is in `response.data`.

```js
import axios from "axios";

const response = await axios.get(
  "https://jsonplaceholder.typicode.com/users/1",
);
console.log(response.data.name);
```

## 4: How do you make a POST request with Axios?

Call `axios.post` with the URL and the body as the second argument. Axios turns plain objects into JSON and sets the `Content-Type` header for you.

```js
const response = await axios.post("https://example.com/api/users", {
  name: "Maya",
  role: "editor",
});
console.log(response.status);
```

## 5: What are the HTTP method shortcuts in Axios?

Axios has methods for the common verbs: `axios.get`, `axios.post`, `axios.put`, `axios.patch`, `axios.delete`, `axios.head` and `axios.options`. For any other verb, or for a full config object, use `axios.request`.

## 6: What does a response object contain?

The response has these main fields: `data` (the parsed body), `status` (the HTTP status code), `statusText`, `headers`, `config` (the request config that was used) and `request` (the underlying request object).

## 7: What does the data field hold for a JSON response?

For a JSON response, `response.data` is already parsed into a JavaScript object or array. You do not need to call `JSON.parse` yourself.

## 8: Does Axios throw an error for a 404 or 500 response?

Yes. By default, Axios rejects the promise for any status code outside the 2xx range. You catch these in a `try` and `catch` block or with `.catch()`.

```js
try {
  await axios.get("https://example.com/missing");
} catch (error) {
  console.log(error.response.status); // 404
}
```

## 9: How do you pass query parameters with Axios?

Use the `params` option. Axios adds them to the URL as a query string and encodes them for you.

```js
const response = await axios.get("https://example.com/api/search", {
  params: { q: "axios", page: 2 },
});
// Requests https://example.com/api/search?q=axios&page=2
```

## 10: How do you set request headers in Axios?

Pass a `headers` object in the config. You can set headers for one request, or set default headers on `axios.defaults.headers`.

```js
await axios.get("https://example.com/api/me", {
  headers: { Authorization: `Bearer ${token}` },
});
```

## 11: What is the default timeout in Axios?

The default `timeout` is `0`, which means Axios waits without a time limit in most setups. Set a value in milliseconds to stop waiting after that time.

```js
await axios.get("https://example.com/api/slow", { timeout: 5000 });
```

## 12: What is the baseURL option?

`baseURL` is a prefix that Axios adds to relative URLs. It keeps your code short when many requests go to the same server.

```js
const response = await axios.get("/users", {
  baseURL: "https://example.com/api",
});
// Requests https://example.com/api/users
```

## 13: What does axios.create do?

`axios.create` makes a new Axios instance with its own defaults, such as `baseURL`, `headers` and `timeout`. The new instance does not change the global `axios` defaults.

```js
const api = axios.create({
  baseURL: "https://example.com/api",
  timeout: 5000,
});

const response = await api.get("/users");
```

## 14: How do you set default values for all requests?

Change `axios.defaults`. For example, `axios.defaults.baseURL = 'https://example.com/api'` applies to every request made with the global `axios` object after that line runs.

## 15: What is the difference between axios.defaults and an instance created with axios.create?

`axios.defaults` changes the shared settings for the global `axios` object, and every module that imports it sees the change. An instance from `axios.create` keeps its own settings, so you can use one instance for one API and another instance for a different API.

## 16: How do you send JSON data with a PUT request?

Use `axios.put` with the URL and the object to send. Axios serializes it to JSON.

```js
await axios.put("https://example.com/api/users/7", { role: "admin" });
```

## 17: How do you delete a resource with Axios?

Call `axios.delete` with the URL. You can also pass a config object, for example to add headers.

```js
await axios.delete("https://example.com/api/users/7", {
  headers: { Authorization: `Bearer ${token}` },
});
```

## 18: How do you read a single header from a response?

Use `response.headers`. Header names are lowercase in Node.js, so use `response.headers['content-type']`.

## 19: What is axios.isAxiosError?

`axios.isAxiosError(value)` returns `true` when the value is an error thrown by Axios. Use it in a `catch` block before you read fields such as `error.response`.

```js
try {
  await axios.get(url);
} catch (error) {
  if (axios.isAxiosError(error)) {
    console.log(error.response?.status);
  }
}
```

## 20: What is an AxiosError?

An `AxiosError` is the error object that Axios throws for failed requests. It has fields such as `message`, `code`, `config`, `request` and `response`, where `response` is set only when the server replied.

## 21: What does error.response contain?

When the server sends a reply with a status outside the 2xx range, `error.response` holds the same fields as a normal response: `data`, `status`, `headers` and `config`.

## 22: What is error.request used for?

`error.request` is set when the request was sent but no response came back, for example when the server is down or the network failed. In that case `error.response` is `undefined`.

## 23: What is the error.code property?

`error.code` is a short string that says what kind of failure happened. Examples are `ERR_BAD_REQUEST` for 4xx responses, `ERR_BAD_RESPONSE` for 5xx responses, `ERR_NETWORK` for network failures and `ECONNABORTED` or `ETIMEDOUT` for timeouts.

## 24: How do you check that a request was cancelled?

Check `error.code === 'ERR_CANCELED'` or use `axios.isCancel(error)`. Both work with `AbortController` cancellation and with the older `CancelToken` method.

## 25: What does response.config show?

It shows the final configuration used for that request. This includes the merged defaults, the URL, the method, the headers and the data that was sent. It is useful when you debug why a request looks wrong.

## 26: How do you read the status code of an error?

Use `error.response?.status`. The optional chaining operator avoids a crash when the error has no response, for example on a network failure.

## 27: What is the default content type for a JSON body?

When you pass a plain object as the body, Axios sets `Content-Type` to `application/json`. You can always set the header yourself in the `headers` option if the server needs something else.

## 28: How do you send form data as a URL encoded string?

Use `URLSearchParams` for the body. Axios sends it as `application/x-www-form-urlencoded`.

```js
const body = new URLSearchParams({ username: "maya", remember: "true" });
await axios.post("https://example.com/login", body);
```

## 29: How do you upload a file with Axios?

Build a `FormData` object, add the file to it and pass the object as the body. In the browser, the file comes from an input element. Axios sets the multipart header with the boundary for you.

```js
const form = new FormData();
form.append("avatar", fileInput.files[0]);
await axios.post("https://example.com/api/avatar", form);
```

## 30: What does responseType do?

`responseType` tells Axios how to read the response body. The default is `'json'`. Other values include `'text'`, `'arraybuffer'`, `'blob'` and `'stream'`.

## 31: How do you download a file as a Blob in the browser?

Set `responseType: 'blob'`, then create an object URL from `response.data`.

```js
const response = await axios.get("/files/report.pdf", { responseType: "blob" });
const url = URL.createObjectURL(response.data);
```

## 32: How do you read a response as text?

Set `responseType: 'text'`. Axios then gives you the body as a string in `response.data`, with no JSON parsing.

## 33: What is the validateStatus option?

`validateStatus` is a function that decides whether a status code counts as success. By default it accepts 2xx codes. You can change it so that, for example, a 404 resolves instead of rejecting.

```js
const response = await axios.get(url, {
  validateStatus: (status) => status < 500,
});
```

## 34: How do you find out what version of Axios you are running?

Read the `VERSION` property, which is `axios.VERSION`. It holds a string such as `'1.x.x'`.

## 35: What is the HttpStatusCode object?

It is a named set of status codes that Axios exports. For example, `axios.HttpStatusCode.NotFound` is `404`. It makes status checks easier to read than plain numbers.

## 36: Can Axios run in the browser and in Node.js with the same code?

Yes. The same import and calls work in both places. Axios picks the adapter for the runtime, so the browser uses XHR or fetch and Node.js uses the built in `http` module.

## 37: What is an adapter in Axios?

An adapter is the part of Axios that sends the request and returns the response. Axios 1.x ships with `xhr`, `http` and `fetch` adapters. You choose one with the `adapter` option.

## 38: What is the fetch adapter?

The `fetch` adapter sends requests with the `fetch` function that the runtime provides. It was added in Axios 1.7. You enable it with `adapter: 'fetch'` or let Axios try the adapters in order.

## 39: How do you choose the adapter for one request?

Set the `adapter` option to a name or a list of names. A list tells Axios to try each adapter in order until one is available.

```js
await axios.get(url, { adapter: ["xhr", "http", "fetch"] });
```

## 40: What does axios.get return if you do not await it?

It returns a promise. The request starts right away, but the code after the call does not wait for the response. Use `await` or `.then()` to get the result.

## 41: How do you call several requests at the same time?

Use `Promise.all` with an array of axios calls. The array waits for all requests to finish, and it rejects as soon as one request fails.

```js
const [users, posts] = await Promise.all([
  axios.get("/api/users"),
  axios.get("/api/posts"),
]);
```

## 42: What is the transformResponse option?

`transformResponse` is a function or an array of functions that change the response data before your code sees it. The default function parses JSON strings. You can override it to read a custom format.

## 43: What is the transformRequest option?

`transformRequest` is a function that changes the request body before Axios sends it. It is useful when the server needs a format other than JSON, such as XML.

## 44: Does Axios send cookies to other domains by default?

No. Browsers send cookies for cross origin requests only when you set `withCredentials: true`, and the server must also allow credentials in its CORS headers.

## 45: What does withCredentials do?

It tells the browser to send cookies and HTTP authentication with a cross origin request. It only has an effect in the browser.

```js
await axios.get("https://api.other-site.example/me", { withCredentials: true });
```

## 46: How do you use basic authentication with Axios?

Use the `auth` option with a `username` and a `password`. Axios builds the `Authorization` header for you.

```js
await axios.get("https://example.com/private", {
  auth: { username: "maya", password: "secret" },
});
```

## 47: What is the url option and can it be an absolute URL?

`url` is the path or the full address of the request. If it is an absolute URL, Axios uses it as it is and ignores `baseURL`.

## 48: How do you send a request with a custom method name?

Use `axios.request` with a `method` property. This works for verbs that do not have a shortcut, such as `QUERY` in newer Axios versions.

```js
await axios.request({
  method: "options",
  url: "/api/users",
});
```

## 49: What is the params option used for in a POST request?

It works the same way in a POST request. Axios adds the values to the query string, and the body is sent separately from the `data` option.

## 50: What is a common first mistake when using Axios?

A common mistake is to forget `await` or `.then()`, so the code reads `response` before the request has finished. Another common mistake is to read `response.data` from an error without checking whether `error.response` exists.

---

# Moderate Questions (51-100)

## 51: How do you create a reusable API client with Axios?

Use `axios.create` with the shared settings, then export the instance. Every module imports the same instance, so the base URL and the headers are set in one place.

```js
// api.js
import axios from "axios";

export const api = axios.create({
  baseURL: "https://example.com/api",
  timeout: 10000,
  headers: { Accept: "application/json" },
});
```

## 52: What is an interceptor in Axios?

An interceptor is a function that runs before a request is sent or after a response comes back. Axios has request interceptors and response interceptors. They are useful for adding auth headers, logging or changing errors in one place.

## 53: How do you add a request interceptor?

Call `instance.interceptors.request.use` with a function that receives the config and returns it. You can also pass a second function to handle errors.

```js
api.interceptors.request.use((config) => {
  const token = localStorage.getItem("token");
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

## 54: How do you add a response interceptor?

Call `instance.interceptors.response.use` with a success function and an error function. The success function gets the response and usually returns it. The error function gets the error and can return a value or throw.

```js
api.interceptors.response.use(
  (response) => response.data,
  (error) => {
    console.error(error.response?.status, error.message);
    return Promise.reject(error);
  },
);
```

## 55: Does a response interceptor have to return the response?

If the success handler returns nothing, the next `.then()` in the chain gets `undefined`. Return the response, or return a value you want the caller to get, such as `response.data`.

## 56: How do you remove an interceptor?

Save the number that `use` returns, then call `eject` with that number. This stops the interceptor from running on later requests.

```js
const id = api.interceptors.request.use(addLogging);
api.interceptors.request.eject(id);
```

## 57: What order do request interceptors run in?

Request interceptors run in the reverse order of registration. The one you added last runs first. Response interceptors run in the order you added them.

## 58: What is the runWhen option in a request interceptor?

`runWhen` is an optional function that you pass as the third argument to `use`. It gets the config and returns `true` or `false`. Axios runs the interceptor only when the function returns `true`, and this is useful for interceptors that should run only for some URLs.

```js
api.interceptors.request.use(addSignature, null, {
  runWhen: (config) => config.url.startsWith("/secure"),
});
```

## 59: How do you refresh an expired token with interceptors?

In the response error handler, check for a 401 status. Request a new token, update the stored value and retry the original request with `api(error.config)`. Mark the retry so that you do not loop forever if the refresh fails too.

## 60: Why must you guard a token refresh from running in parallel?

If several requests fail with 401 at once, each one may start its own refresh. Keep one shared refresh promise and let every failed request wait for it. This avoids extra refresh calls and race conditions.

## 61: How do you cancel a request with AbortController?

Create an `AbortController`, pass its `signal` in the config and call `controller.abort()` when you want to stop the request. The promise rejects with an error whose `code` is `ERR_CANCELED`.

```js
const controller = new AbortController();

const promise = axios.get("/api/search", { signal: controller.signal });
controller.abort();

try {
  await promise;
} catch (error) {
  if (axios.isCancel(error)) console.log("Request cancelled");
}
```

## 62: Why is CancelToken no longer recommended?

`axios.CancelToken` is deprecated. It still works in Axios 1.x, but the Fetch and web standards use `AbortController`. New code should use `signal` instead.

## 63: How do you cancel a search request when the user types again?

Keep the last `AbortController` in a variable. Before you start a new request, call `abort()` on the old controller, then create a new one.

```js
let controller;

function search(term) {
  controller?.abort();
  controller = new AbortController();
  return api.get("/search", { params: { q: term }, signal: controller.signal });
}
```

## 64: What does a timeout error look like?

When the `timeout` value passes, Axios rejects with an `AxiosError`. Its `code` is `ECONNABORTED` or `ETIMEDOUT`, depending on the runtime and the `transitional.clarifyTimeoutError` setting. Check `error.code` instead of the message text.

## 65: How do you retry a failed request?

Axios has no built in retry for normal requests. You can write a response interceptor that counts attempts in `error.config` and calls the instance again. Add a short delay between attempts and retry only on errors that are likely to go away, such as network errors and 503 responses.

```js
api.interceptors.response.use(undefined, async (error) => {
  const config = error.config;
  config.retryCount = (config.retryCount ?? 0) + 1;
  const retriable = !error.response || error.response.status === 503;
  if (!retriable || config.retryCount > 3) throw error;
  await new Promise((resolve) =>
    setTimeout(resolve, 2 ** config.retryCount * 200),
  );
  return api(config);
});
```

## 66: Should you retry a POST request?

Be careful. A POST can create a record each time it runs. Retry only when the server supports idempotency keys or when you know the call is safe to run twice.

## 67: What is the paramsSerializer option?

`paramsSerializer` controls how the `params` object becomes a query string. Use it when your server expects arrays in a different format, such as `ids=1&ids=2` instead of `ids[]=1&ids[]=2`.

```js
import qs from "qs";

await api.get("/items", {
  params: { ids: [1, 2] },
  paramsSerializer: (params) => qs.stringify(params, { arrayFormat: "repeat" }),
});
```

## 68: How do you send a request with an array in the query string?

By default Axios writes arrays with brackets, for example `ids[]=1&ids[]=2`. Use `paramsSerializer` with a library such as `qs`, or build the string yourself with `URLSearchParams`, when the server wants another format.

## 69: How do you track upload progress?

Use the `onUploadProgress` option. It receives a `ProgressEvent` with `loaded` and `total` values. This works in the browser with XHR. Node.js support is limited, so check the docs for your version.

```js
await api.post("/upload", form, {
  onUploadProgress: (event) => {
    const percent = Math.round((event.loaded * 100) / event.total);
    console.log(`${percent}%`);
  },
});
```

## 70: How do you track download progress?

Use `onDownloadProgress` in the same way. It gives you the bytes received so far, which is useful for large files.

## 71: How do you stream a response in Node.js?

Set `responseType: 'stream'`. Axios then gives you a readable stream in `response.data`. You can pipe it into a file or another writable stream.

```js
import fs from "node:fs";
import { pipeline } from "node:stream/promises";

const response = await axios.get(fileUrl, { responseType: "stream" });
await pipeline(response.data, fs.createWriteStream("./file.zip"));
```

## 72: What is the maxContentLength option?

It limits the size of the response body in bytes for the Node.js adapter. If the body is bigger, Axios rejects the request. Use it to protect your process from very large responses.

## 73: What is the maxBodyLength option?

It limits the size of the request body in bytes for the Node.js adapter. It is the request side version of `maxContentLength`.

## 74: How do you use an HTTP proxy with Axios in Node.js?

Set the `proxy` option with `protocol`, `host` and `port`. You can also set `proxy: false` to skip proxy settings from environment variables.

```js
await axios.get(url, {
  proxy: { protocol: "http", host: "127.0.0.1", port: 8080 },
});
```

## 75: How do you limit redirects?

Use `maxRedirects`. The default in Node.js is 21. Set it to `0` to stop Axios from following redirects, so you get the 3xx response back.

## 76: How do you handle a TLS certificate that is self signed in Node.js?

You can pass an `https.Agent` with `rejectUnauthorized: false` in the `httpsAgent` option. Do this only for local development. In production, add the certificate to your trust store.

```js
import https from "node:https";

const agent = new https.Agent({ rejectUnauthorized: false });
await axios.get("https://localhost:8443/api", { httpsAgent: agent });
```

## 77: How do you set a custom agent for keep alive connections?

Create an `http.Agent` or `https.Agent` with `keepAlive: true` and pass it in `httpAgent` or `httpsAgent`. This reuses connections between requests and can make many small calls faster.

## 78: What does decompress do?

In Node.js, `decompress` tells Axios whether to decompress responses with gzip, deflate or brotli. It is on by default. Turn it off only when you need the raw bytes.

## 79: What does the xsrfCookieName and xsrfHeaderName pair do?

In the browser, Axios reads a cookie with the name in `xsrfCookieName` and sends its value in the header named in `xsrfHeaderName`. This is the usual CSRF protection pattern for APIs that use cookies.

## 80: What does withXSRFToken do?

It tells Axios to send the XSRF header on cross origin requests too. Use it with `withCredentials` when the API is on another domain.

## 81: How do you type the response data in TypeScript?

Pass the types as generics, for example `axios.get<User>(url)`. The return type becomes `Promise<AxiosResponse<User>>`, so `response.data` has the type `User`. This only checks types at build time.

## 82: How do you mock Axios in unit tests?

You can mock the instance with a library such as `msw` at the network level, which is the most realistic choice. For a simple case, use `vi.mock` or `jest.mock` on your API module and return fake responses from it.

## 83: Why is msw a good choice for testing Axios?

`msw` catches the real HTTP call at the network layer, so your Axios config, interceptors and error handling all run. It works in Node.js and in the browser.

## 84: How do you set a default header that only applies to one instance?

Pass it in `axios.create` with the `headers` option, or set it later on `instance.defaults.headers.common`. The global `axios` object is not changed.

## 85: What is the difference between headers.common and headers.get?

`headers.common` applies to every method. Method specific keys such as `headers.post` or `headers.get` apply only to that method. Use them when a header is needed for one verb only.

## 86: What is the AxiosHeaders class?

`AxiosHeaders` is the class that Axios uses for headers in version 1.x. It has methods such as `set`, `get`, `has` and `delete`. It normalizes names, so `content-type` and `Content-Type` refer to the same header.

## 87: How do you read the content type header from a response?

Use `response.headers.get('content-type')` if the value is an `AxiosHeaders` object. Plain objects also work with bracket access, such as `response.headers['content-type']`.

## 88: What does transitional.silentJSONParsing do?

It controls whether Axios throws when it cannot parse a JSON response. When it is `true`, the parse error is ignored and the body stays as a string. The default is `true`.

## 89: What does transitional.forcedJSONParsing do?

When it is `true`, Axios tries to parse a response as JSON even when the response has no JSON content type. It is on by default. Set it to `false` if a server returns text that looks like JSON and you need the raw string.

## 90: What is the axios.all function and should you use it?

`axios.all` and `axios.spread` were helpers for running many requests. They are deprecated. Use `Promise.all` and array destructuring instead.

## 91: How do you handle a partial failure with several requests?

Use `Promise.allSettled` instead of `Promise.all`. It waits for every request and gives you the status of each one, so one failed request does not hide the others.

```js
const results = await Promise.allSettled([
  api.get("/users"),
  api.get("/posts"),
]);
```

## 92: How do you turn an AxiosError into a message for the user?

Check `error.response?.data?.message` first, then fall back to `error.message`. Keep the messages short and do not show raw server errors to end users.

## 93: What is error.toJSON()?

`AxiosError` has a `toJSON` method that returns a plain object with the message, the name, the code, the status and other fields. It is useful when you log an error or send it to a monitoring service.

## 94: How do you create your own error class based on AxiosError?

You can call `AxiosError.from(error, code, config, request, response)` to wrap a plain error in an `AxiosError`. This keeps the shape the same for code that checks `isAxiosError`.

## 95: How do you run the same request on the server and the client in one app?

Use one Axios instance per environment. On the server, set the base URL to the internal address and forward cookies. In the browser, set the base URL to a relative path. Keep the rest of the code the same.

## 96: How do you forward cookies from an incoming request in a server side call?

Read the `cookie` header from the incoming request and pass it in the `headers` option of your outgoing Axios call. This lets the API see the same user session.

```js
await api.get("/me", {
  headers: { cookie: incomingRequest.headers.cookie },
});
```

## 97: How do you convert a plain object to FormData?

Use `axios.toFormData(object)`. It builds a `FormData` object with the keys and values of the object. Nested objects and arrays are handled according to the options you pass.

## 98: What does axios.formToJSON do?

It turns a `FormData` object into a plain object. It is the reverse of `axios.toFormData`.

## 99: How do you use Axios with the Fetch API style of options?

Axios 1.7 and later can pass fetch specific options, such as `credentials` or `cache`, with the `fetchOptions` config key when the fetch adapter is used.

```js
await axios.get("/api/data", {
  adapter: "fetch",
  fetchOptions: { cache: "no-store" },
});
```

## 100: How do you pick between the global Axios object and an instance in a large app?

Use the global object only for quick scripts. In a large app, create instances for each backend or each auth model, and export them from one module. This keeps the settings clear and makes tests easier.

---

# Advanced Questions (101-150)

## 101: How does Axios pick an adapter in Node.js and in the browser?

Axios reads the `adapter` option and tries each name in order. The default list is `['xhr', 'http', 'fetch']`. In the browser the `xhr` adapter is used when `XMLHttpRequest` exists. In Node.js the `http` adapter is used. If a name cannot run in the current runtime, Axios moves to the next one.

## 102: How would you write a custom adapter?

An adapter is a function that takes the config and returns a promise with a response object. Your function must build the response with `data`, `status`, `statusText`, `headers` and `config`, and it must reject with an `AxiosError` for failures. You then pass it with the `adapter` option.

```js
async function myAdapter(config) {
  const res = await fetch(config.url, { method: config.method.toUpperCase() });
  return {
    data: await res.json(),
    status: res.status,
    statusText: res.statusText,
    headers: res.headers,
    config,
    request: null,
  };
}

await axios.get("/api/items", { adapter: myAdapter });
```

## 103: How do you mock the network in a test without a real server?

Pass a stub adapter in the config. It returns a fake response object, so the test runs the same Axios code path, including interceptors, without making a real call.

## 104: How does the merge of config work in Axios?

When you call an instance, Axios merges the defaults of the instance, the defaults of the global object, and the config you pass for this call. Later values win for simple keys. Headers and some objects are merged with special rules, so check `response.config` when a value looks wrong.

## 105: What does mergeConfig do?

It is a helper that merges two config objects with the same rules Axios uses internally. You can use it to build a new instance from an existing one with a few changes.

## 106: How do you design an API layer for many services?

Create one instance per service with its own `baseURL`, timeout and auth interceptor. Put shared error mapping in a single function, and wrap each endpoint in a small function that returns typed data. Keep Axios calls out of UI components, so you can change the transport later.

## 107: How do you handle a token refresh without sending the refreshed request twice?

Use a flag or a shared promise. When the first 401 arrives, store the refresh promise. Other failed requests wait on that promise, then retry with the new token. Clear the promise when the refresh ends, even when it fails.

## 108: Why can a response interceptor that retries cause an infinite loop?

If the retried request fails with the same status, the interceptor runs again and sends another retry. Store a counter or a flag on `error.config` and stop after a fixed number of attempts, so the loop ends.

## 109: How does AbortController work with a timeout?

Axios `timeout` uses its own timer. You can also combine a timer with `AbortSignal.timeout(ms)` or `AbortSignal.any([...])` and pass the result as `signal`. Both paths produce an error, so check the `code` of the error and handle both cases in your code.

## 110: How do you cancel all in flight requests when a user leaves a page?

Keep a set of controllers in a module. Each request adds its controller and removes it when it ends. On page leave, call `abort()` on every controller in the set.

## 111: What is a memory leak risk with interceptors?

Each `use` call adds an entry to the interceptor list. If you add an interceptor each time a component mounts and never eject it, the list keeps growing and the same logic runs many times per request. Eject the interceptor in the cleanup step.

## 112: How do you make a streaming request for server sent events with Axios?

Axios does not read a stream line by line in the browser. Use `fetch` with `ReadableStream`, or use the browser `EventSource` API. In Node.js, `responseType: 'stream'` gives you a stream that you can read in chunks.

## 113: How does Axios handle the Content-Length header for a stream upload in Node.js?

When the body is a stream, Node.js cannot know the length ahead of time, so the request uses chunked transfer encoding. If the server needs a length, set the header yourself, or read the stream into a buffer first.

## 114: What are the security risks of the auth option?

The `auth` option sends credentials as a base64 string in the `Authorization` header. Base64 is not encryption, so use HTTPS only. Do not put credentials in URLs, and do not log the config object because it contains the header.

## 115: Why should you avoid logging the whole config object?

The config holds headers, including tokens and cookies. A logger that prints the config can leak them. Log only the method, the URL without query secrets and the status code.

## 116: How do you protect against SSRF when a user supplies a URL to Axios on the server?

Validate the host and the protocol before the call. Resolve the hostname and block private, loopback and link local addresses. Set `maxRedirects` to a low value and check the final URL, because a redirect can send the request to an internal host.

## 117: What is the header injection risk in Axios and how do you avoid it?

If you put user input directly into a header value that contains a newline, the value can add extra headers. Newer Axios releases include fixes for header injection, but you should still validate user input before you put it into headers.

## 118: What did the Axios 1.x security fixes change about prototype pollution?

Several 1.x releases hardened Axios against prototype pollution, so untrusted keys cannot change object prototypes in the affected code paths. Keep your Axios version current, and do not merge untrusted objects into `axios.defaults` yourself.

## 119: How do you handle the Set-Cookie header in Node.js?

Node.js exposes it as an array in `response.headers['set-cookie']`. Use this array to store the cookies, or pass them on to the next request in the `cookie` header.

## 120: What does beforeRedirect do in Node.js?

It is a function that runs before Axios follows a redirect. You can read the redirect options and stop the redirect if the new host is not allowed. This is a useful hook for SSRF protection.

## 121: What is the lookup option?

In Node.js, `lookup` is a function that replaces DNS lookup for the request. You can use it to pin an address, to test with a fixed IP, or to block addresses that you do not want to contact.

## 122: How does Axios behave with HTTP keep alive and connection pools in Node.js?

By default, the Node.js `http` agent in recent versions reuses connections. You can set `maxSockets` on a custom agent to limit the number of parallel connections to one host. A limit that is too low makes requests queue up, so measure before you change it.

## 123: How do you measure the time a request takes?

Record the time before the call and after the response, or use `performance.now()`. For more detail, read timing data from the Node.js socket events or from the browser Performance API for the same URL.

## 124: How do you reduce the bundle size when you use Axios in a browser app?

Import only what you need, and use the `fetch` or `xhr` adapter that fits your target browsers. Avoid importing extra helpers such as form helpers if you do not use them. Check the output of your bundler with a size analysis tool.

## 125: What is the effect of Axios on tree shaking?

The default export is a single object, so bundlers cannot remove unused methods from it. If bundle size matters, the `fetch` API with a small wrapper may be smaller. Measure the output of your bundler before you choose.

## 126: How do you make Axios work with ES modules and CommonJS in Node.js?

Axios ships both builds. In an ES module, use `import axios from 'axios'`. In CommonJS, use `const axios = require('axios')`. If your tooling loads the wrong build, check how your bundler or Node.js resolves the package `exports` field.

## 127: How do you test a timeout behavior?

Use a local server that waits longer than the timeout, or use a stub adapter that rejects with a timeout error code. Then check that your code handles `ECONNABORTED` or `ETIMEDOUT` and shows the right message.

## 128: How do you handle a 429 response with the Retry-After header?

Read the `retry-after` header from `error.response.headers`. It can be a number of seconds or an HTTP date. Wait for that time before you retry, and do not retry faster than the server allows.

## 129: What is exponential backoff with jitter?

It is a retry strategy where the wait time doubles after each failed attempt, and a random part is added so that many clients do not retry at the same moment. Use it with a maximum number of attempts in an Axios retry interceptor.

## 130: How do you make a request idempotent for safe retries?

Send an `Idempotency-Key` header with a random value that you create once per action. The server stores the key and returns the first result for repeated requests with the same key. Your retry logic can then safely send the same request again.

## 131: How do you log requests for tracing across services?

Add a request ID header in a request interceptor, and read the same value in the response logs. Some teams use the W3C `traceparent` header for this. Keep the logging code in one place so every call gets the same behavior.

## 132: What is a good way to organize error handling for many endpoints?

Use one response error interceptor that maps status codes to app error types, such as `AuthError` or `ValidationError`. Callers then handle a small set of types, and the raw Axios details stay in one file.

## 133: How do you handle partial responses or a body that is cut off?

Check the `content-length` header against the length of the body if you need exact data, or validate the body with a schema. A network drop can leave you with a body that does not match what the server meant to send, so validate the data before you use it.

## 134: How do you get the response of a failed request from a 5xx error in a generic handler?

Read `error.response?.data` in the error handler. The server often sends a JSON body with a message or an error code. Map it to a user message, and log the status and request ID.

## 135: How do you use Axios with a service worker?

Service workers run in their own global scope, and they may not have `XMLHttpRequest`. Axios can use the `fetch` adapter there. Make sure the adapter is set to `fetch`, and handle cookies with the options the fetch API supports.

## 136: How do you use Axios with React Query or TanStack Query?

Use Axios inside the query function and return `response.data`. The library handles caching and retries, so you can turn off Axios retries for those calls. Pass the `signal` from the query context to Axios, so that a cancelled query stops the request.

```js
useQuery({
  queryKey: ["user", id],
  queryFn: ({ signal }) =>
    api.get(`/users/${id}`, { signal }).then((response) => response.data),
});
```

## 137: How do you use Axios with a Node.js worker thread?

Each worker has its own module graph, so create the Axios instance inside the worker. Do not share the same instance object between threads, since the interceptors and the defaults are not passed across the thread boundary.

## 138: How does Axios behave with a very large JSON response?

Axios reads the whole body into memory and parses it before your code runs. For very large files, use `responseType: 'stream'` and parse the data in chunks with a streaming JSON parser.

## 139: What is the memory cost of responseType: 'arraybuffer'?

The full body is kept in memory as a buffer, and the buffer can be larger than the parsed text. Use it only when you need binary data, and limit the size with `maxContentLength`.

## 140: How do you parse a CSV response with Axios?

Set `responseType: 'text'`, then parse the string with a CSV library or a small parser. This avoids the JSON parse step, and keeps the raw text for the parser.

## 141: How do you handle a redirect that changes the method from POST to GET?

Browsers and Node.js follow the HTTP spec for 301 and 302. Many clients change POST to GET for those codes, while 307 and 308 keep the method. Use 307 or 308 on the server when the body must be sent again.

## 142: What happens with the Authorization header when a redirect goes to another host?

The Node.js redirect logic that Axios uses removes sensitive headers, such as `Authorization` and `Cookie`, when a redirect goes to a different host. Do not rely on those headers reaching a new host, and test the behavior in your runtime.

## 143: How do you verify that Axios sends the correct body for a PATCH request?

Use a local test server or a request inspector. Read the request body and headers on the server side, and compare the content type and the raw bytes with what you expected.

## 144: What is a good strategy for upgrading from Axios 0.x to 1.x?

Read the migration notes in the changelog for breaking changes, then check your error handling, your custom adapters and transforms, and any code that relies on specific defaults. Upgrade in a branch and run the full test suite before you merge.

## 145: How do you keep the Axios version safe in a large project?

Pin a version range that includes security patches, run `npm audit`, and use a lockfile so that every build gets the same version. Review the changelog before you upgrade a minor version.

## 146: Why would you choose the fetch adapter over the http adapter in Node.js?

The `fetch` adapter uses the runtime fetch API, which is the same API that browsers and other runtimes use. It can be easier to share code across runtimes. The `http` adapter gives more control over sockets, agents and proxies in Node.js, so many Node.js backends still use it.

## 147: How do you design a retry policy for a payment API?

Do not retry unsafe calls without an idempotency key. Retry only network errors and 503 responses, use exponential backoff with jitter, and set a short total time limit. Log every attempt with the same request ID, and alert when retries exceed a threshold.

## 148: How do you test an interceptor that refreshes a token?

Write a test with a stub adapter that returns 401 for the first call and 200 for the retry. Check that the refresh runs once, that the retry carries the new token, and that concurrent failures wait for one refresh.

## 149: What are the trade-offs between one shared Axios instance and per request instances?

A shared instance keeps settings and interceptors in one place, and it reuses agents and connections. Per request instances give isolation, but they create more objects and may lose connection reuse. Use a shared instance for most cases, and create a new one only when a request needs different auth or a different base URL.

## 150: How would you explain Axios to a team that uses fetch everywhere?

Axios adds a few things that are useful at scale: automatic JSON handling, error objects with `response` and `code`, interceptors for shared logic, progress events, and one API in the browser and in Node.js. If the team already has its own wrapper for fetch that covers these needs, keeping fetch is a fine choice. The decision should depend on how much shared logic the app needs.
