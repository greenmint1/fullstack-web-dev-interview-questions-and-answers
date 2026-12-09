# Mock Service Worker (MSW) Interview Questions and Answers

_Last updated: December 9, 2026_

150 Mock Service Worker (MSW) interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced.

The answers target MSW 2.x, which uses the `http`, `HttpResponse`, `graphql` and `ws` namespaces with `msw/node` and `msw/browser` entry points. MSW 3.0 has since been released with new per-protocol entry points (for example `msw/http`), so check the official migration guide before you upgrade. Code examples use JavaScript unless the question says otherwise.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Mock Service Worker (MSW)?](#1-what-is-mock-service-worker-msw)
- [2: How does MSW intercept requests in the browser?](#2-how-does-msw-intercept-requests-in-the-browser)
- [3: How does MSW intercept requests in Node.js?](#3-how-does-msw-intercept-requests-in-nodejs)
- [4: Why would you use MSW instead of mocking fetch or axios directly?](#4-why-would-you-use-msw-instead-of-mocking-fetch-or-axios-directly)
- [5: How do you install MSW?](#5-how-do-you-install-msw)
- [6: What does the msw init command do?](#6-what-does-the-msw-init-command-do)
- [7: What is a request handler in MSW?](#7-what-is-a-request-handler-in-msw)
- [8: How do you create a GET handler with http.get?](#8-how-do-you-create-a-get-handler-with-httpget)
- [9: What does HttpResponse.json do?](#9-what-does-httpresponsejson-do)
- [10: What is the difference between http and graphql in MSW?](#10-what-is-the-difference-between-http-and-graphql-in-msw)
- [11: What does setupServer do?](#11-what-does-setupserver-do)
- [12: What does setupWorker do?](#12-what-does-setupworker-do)
- [13: How do you start the mock server in a Node test?](#13-how-do-you-start-the-mock-server-in-a-node-test)
- [14: What does server.listen accept as an option?](#14-what-does-serverlisten-accept-as-an-option)
- [15: What does server.close do?](#15-what-does-serverclose-do)
- [16: What does server.resetHandlers do?](#16-what-does-serverresethandlers-do)
- [17: What does server.use do?](#17-what-does-serveruse-do)
- [18: What does onUnhandledRequest do, and what values does it accept?](#18-what-does-onunhandledrequest-do-and-what-values-does-it-accept)
- [19: How do you define path parameters in a handler?](#19-how-do-you-define-path-parameters-in-a-handler)
- [20: How do you read query parameters in a resolver?](#20-how-do-you-read-query-parameters-in-a-resolver)
- [21: How do you read a JSON request body?](#21-how-do-you-read-a-json-request-body)
- [22: How do you set the status code of a response?](#22-how-do-you-set-the-status-code-of-a-response)
- [23: How do you send response headers?](#23-how-do-you-send-response-headers)
- [24: What is the difference between HttpResponse.json and HttpResponse.text?](#24-what-is-the-difference-between-httpresponsejson-and-httpresponsetext)
- [25: How do you return an HTML or XML response?](#25-how-do-you-return-an-html-or-xml-response)
- [26: How do you match all HTTP methods on one path with http.all?](#26-how-do-you-match-all-http-methods-on-one-path-with-httpall)
- [27: How do you mock POST, PUT, PATCH and DELETE requests?](#27-how-do-you-mock-post-put-patch-and-delete-requests)
- [28: How do you add a delay to a response?](#28-how-do-you-add-a-delay-to-a-response)
- [29: How do you simulate a network error?](#29-how-do-you-simulate-a-network-error)
- [30: How do you return a 204 No Content response?](#30-how-do-you-return-a-204-no-content-response)
- [31: What does passthrough do?](#31-what-does-passthrough-do)
- [32: What does bypass do?](#32-what-does-bypass-do)
- [33: Does MSW support relative URLs?](#33-does-msw-support-relative-urls)
- [34: How do you use wildcards in a handler path?](#34-how-do-you-use-wildcards-in-a-handler-path)
- [35: What is the request object passed to a resolver?](#35-what-is-the-request-object-passed-to-a-resolver)
- [36: How do you read request headers?](#36-how-do-you-read-request-headers)
- [37: How do you read cookies in a resolver?](#37-how-do-you-read-cookies-in-a-resolver)
- [38: How do you use MSW with Vitest or Jest?](#38-how-do-you-use-msw-with-vitest-or-jest)
- [39: Where do you put the service worker file in a browser app?](#39-where-do-you-put-the-service-worker-file-in-a-browser-app)
- [40: Why must the service worker file be served from the public folder?](#40-why-must-the-service-worker-file-be-served-from-the-public-folder)
- [41: How do you start the browser worker?](#41-how-do-you-start-the-browser-worker)
- [42: What is the purpose of the mockServiceWorker.js file?](#42-what-is-the-purpose-of-the-mockserviceworkerjs-file)
- [43: How do you mock a GraphQL query?](#43-how-do-you-mock-a-graphql-query)
- [44: What is the difference between graphql.query and graphql.mutation?](#44-what-is-the-difference-between-graphqlquery-and-graphqlmutation)
- [45: What does HttpResponse.error return?](#45-what-does-httpresponseerror-return)
- [46: What happens if a resolver returns nothing?](#46-what-happens-if-a-resolver-returns-nothing)
- [47: What is the difference between server.listen and worker.start?](#47-what-is-the-difference-between-serverlisten-and-workerstart)
- [48: When should you mock an API during development?](#48-when-should-you-mock-an-api-during-development)
- [49: How do you use MSW in a plain Node.js script?](#49-how-do-you-use-msw-in-a-plain-nodejs-script)
- [50: What does worker.stop do?](#50-what-does-workerstop-do)

### Moderate Questions (51-100)

- [51: How do you organize handlers in a project?](#51-how-do-you-organize-handlers-in-a-project)
- [52: How do you override a handler for one test with server.use, and why does order matter?](#52-how-do-you-override-a-handler-for-one-test-with-serveruse-and-why-does-order-matter)
- [53: What is the difference between resetHandlers and restoreHandlers?](#53-what-is-the-difference-between-resethandlers-and-restorehandlers)
- [54: How do you make a handler respond differently on each call?](#54-how-do-you-make-a-handler-respond-differently-on-each-call)
- [55: How do you assert that the app sent a specific request body?](#55-how-do-you-assert-that-the-app-sent-a-specific-request-body)
- [56: How do you capture every request the app makes?](#56-how-do-you-capture-every-request-the-app-makes)
- [57: How do you use MSW with React Testing Library?](#57-how-do-you-use-msw-with-react-testing-library)
- [58: How do you use MSW in Storybook?](#58-how-do-you-use-msw-in-storybook)
- [59: What do server.events listeners give you?](#59-what-do-serverevents-listeners-give-you)
- [60: How do you find out which requests have no handler?](#60-how-do-you-find-out-which-requests-have-no-handler)
- [61: How do you mock a file upload?](#61-how-do-you-mock-a-file-upload)
- [62: How do you return a file download from a handler?](#62-how-do-you-return-a-file-download-from-a-handler)
- [63: How do you stream a response body?](#63-how-do-you-stream-a-response-body)
- [64: How do you mock cursor-based pagination?](#64-how-do-you-mock-cursor-based-pagination)
- [65: How do you mock an authenticated request?](#65-how-do-you-mock-an-authenticated-request)
- [66: How do you mock an expired token and a refresh call?](#66-how-do-you-mock-an-expired-token-and-a-refresh-call)
- [67: How do you toggle mocking from a developer tool in the browser?](#67-how-do-you-toggle-mocking-from-a-developer-tool-in-the-browser)
- [68: How do you return GraphQL errors?](#68-how-do-you-return-graphql-errors)
- [69: How do you return partial GraphQL data with errors?](#69-how-do-you-return-partial-graphql-data-with-errors)
- [70: How do you match a GraphQL mutation by name?](#70-how-do-you-match-a-graphql-mutation-by-name)
- [71: When would you use graphql.operation?](#71-when-would-you-use-graphqloperation)
- [72: How do you mock a WebSocket connection?](#72-how-do-you-mock-a-websocket-connection)
- [73: How do you test a WebSocket message from the app?](#73-how-do-you-test-a-websocket-message-from-the-app)
- [74: How do you mock a redirect?](#74-how-do-you-mock-a-redirect)
- [75: How do you set CORS headers on a mocked response?](#75-how-do-you-set-cors-headers-on-a-mocked-response)
- [76: How do you read a request body twice?](#76-how-do-you-read-a-request-body-twice)
- [77: How do you test a loading state?](#77-how-do-you-test-a-loading-state)
- [78: How do you keep tests fast when a handler has a delay?](#78-how-do-you-keep-tests-fast-when-a-handler-has-a-delay)
- [79: How do you give each test its own data?](#79-how-do-you-give-each-test-its-own-data)
- [80: How do you use the same handlers in the browser and in Node?](#80-how-do-you-use-the-same-handlers-in-the-browser-and-in-node)
- [81: How do you mock a server-side fetch during server rendering?](#81-how-do-you-mock-a-server-side-fetch-during-server-rendering)
- [82: How do you send a Set-Cookie header from a mock?](#82-how-do-you-send-a-set-cookie-header-from-a-mock)
- [83: How do you check the cookies a request sent?](#83-how-do-you-check-the-cookies-a-request-sent)
- [84: How do you test request cancellation?](#84-how-do-you-test-request-cancellation)
- [85: How do you return random data in a mock?](#85-how-do-you-return-random-data-in-a-mock)
- [86: How do you use MSW with TanStack Query?](#86-how-do-you-use-msw-with-tanstack-query)
- [87: How do you see which handlers are active?](#87-how-do-you-see-which-handlers-are-active)
- [88: Does MSW match query strings when it matches a handler?](#88-does-msw-match-query-strings-when-it-matches-a-handler)
- [89: How do you let static assets through in the browser?](#89-how-do-you-let-static-assets-through-in-the-browser)
- [90: How do you mock an API whose base URL comes from an environment variable?](#90-how-do-you-mock-an-api-whose-base-url-comes-from-an-environment-variable)
- [91: How do you build a small in-memory fake backend?](#91-how-do-you-build-a-small-in-memory-fake-backend)
- [92: How do you test an optimistic update that fails?](#92-how-do-you-test-an-optimistic-update-that-fails)
- [93: How do you pick a unit of mocking: MSW or the data hook?](#93-how-do-you-pick-a-unit-of-mocking-msw-or-the-data-hook)
- [94: How do you assert that a request was not made?](#94-how-do-you-assert-that-a-request-was-not-made)
- [95: How do you handle a request that has a different method but the same path?](#95-how-do-you-handle-a-request-that-has-a-different-method-but-the-same-path)
- [96: How do you check the response status in a test when fetch returns an error status?](#96-how-do-you-check-the-response-status-in-a-test-when-fetch-returns-an-error-status)
- [97: How do you pass the request body to a shared helper?](#97-how-do-you-pass-the-request-body-to-a-shared-helper)
- [98: How do you mock an endpoint that returns an empty list for some users?](#98-how-do-you-mock-an-endpoint-that-returns-an-empty-list-for-some-users)
- [99: How do you handle a slow handler that makes the test time out?](#99-how-do-you-handle-a-slow-handler-that-makes-the-test-time-out)
- [100: What are the main trade-offs of MSW in a team?](#100-what-are-the-main-trade-offs-of-msw-in-a-team)

### Advanced Questions (101-150)

- [101: How does MSW choose a handler for a request?](#101-how-does-msw-choose-a-handler-for-a-request)
- [102: How does the browser worker pass a request to the page?](#102-how-does-the-browser-worker-pass-a-request-to-the-page)
- [103: How does MSW intercept requests in Node.js internally?](#103-how-does-msw-intercept-requests-in-nodejs-internally)
- [104: Why are Fetch API Request and Response objects central to MSW 2.x?](#104-why-are-fetch-api-request-and-response-objects-central-to-msw-2x)
- [105: What is the request life cycle in MSW?](#105-what-is-the-request-life-cycle-in-msw)
- [106: How do parallel requests behave in a test?](#106-how-do-parallel-requests-behave-in-a-test)
- [107: What happens if a resolver throws an error?](#107-what-happens-if-a-resolver-throws-an-error)
- [108: What happens if a resolver never returns?](#108-what-happens-if-a-resolver-never-returns)
- [109: What does the mockServiceWorker.js version have to match?](#109-what-does-the-mockserviceworkerjs-version-have-to-match)
- [110: How do you run MSW in a production build without shipping mocks?](#110-how-do-you-run-msw-in-a-production-build-without-shipping-mocks)
- [111: Why is shipping MSW to production risky?](#111-why-is-shipping-msw-to-production-risky)
- [112: How do Content Security Policy rules affect the worker?](#112-how-do-content-security-policy-rules-affect-the-worker)
- [113: How does MSW work with jsdom-based tests?](#113-how-does-msw-work-with-jsdom-based-tests)
- [114: How do you mock XMLHttpRequest with MSW?](#114-how-do-you-mock-xmlhttprequest-with-msw)
- [115: What does onUnhandledRequest 'error' do to the request?](#115-what-does-onunhandledrequest-error-do-to-the-request)
- [116: How do you keep mocks in sync with the real API?](#116-how-do-you-keep-mocks-in-sync-with-the-real-api)
- [117: What is a contract test, and how does it relate to MSW?](#117-what-is-a-contract-test-and-how-does-it-relate-to-msw)
- [118: How do you run tests in parallel with MSW?](#118-how-do-you-run-tests-in-parallel-with-msw)
- [119: How does MSW interact with a memory leak in a long test suite?](#119-how-does-msw-interact-with-a-memory-leak-in-a-long-test-suite)
- [120: Can MSW mock gRPC or a raw TCP protocol?](#120-can-msw-mock-grpc-or-a-raw-tcp-protocol)
- [121: How does MSW compare with nock?](#121-how-does-msw-compare-with-nock)
- [122: How does MSW compare with Playwright route mocking?](#122-how-does-msw-compare-with-playwright-route-mocking)
- [123: How do you record real responses and reuse them as mocks?](#123-how-do-you-record-real-responses-and-reuse-them-as-mocks)
- [124: How do you mix real and mocked endpoints in one test?](#124-how-do-you-mix-real-and-mocked-endpoints-in-one-test)
- [125: How do you test code that depends on request timing?](#125-how-do-you-test-code-that-depends-on-request-timing)
- [126: How do you avoid a test that depends on fake timers?](#126-how-do-you-avoid-a-test-that-depends-on-fake-timers)
- [127: How do you debug a request that MSW does not intercept in the browser?](#127-how-do-you-debug-a-request-that-msw-does-not-intercept-in-the-browser)
- [128: Why might a mocked request still reach the real server in Node?](#128-why-might-a-mocked-request-still-reach-the-real-server-in-node)
- [129: Why does a relative URL fail in a Node test?](#129-why-does-a-relative-url-fail-in-a-node-test)
- [130: Why does a handler not match when the URL has a trailing slash?](#130-why-does-a-handler-not-match-when-the-url-has-a-trailing-slash)
- [131: How do you share handlers across packages in a monorepo?](#131-how-do-you-share-handlers-across-packages-in-a-monorepo)
- [132: How do you write handlers that are configurable per test?](#132-how-do-you-write-handlers-that-are-configurable-per-test)
- [133: What is the performance cost of MSW in a test suite?](#133-what-is-the-performance-cost-of-msw-in-a-test-suite)
- [134: How do you keep large fixtures from slowing tests down?](#134-how-do-you-keep-large-fixtures-from-slowing-tests-down)
- [135: What is the risk of returning the same object from many resolvers?](#135-what-is-the-risk-of-returning-the-same-object-from-many-resolvers)
- [136: How do you test a service worker that your own app also registers?](#136-how-do-you-test-a-service-worker-that-your-own-app-also-registers)
- [137: What should happen when the worker file is missing in CI?](#137-what-should-happen-when-the-worker-file-is-missing-in-ci)
- [138: How do you handle cross-origin requests to a mocked API from a development server?](#138-how-do-you-handle-cross-origin-requests-to-a-mocked-api-from-a-development-server)
- [139: How do you model an API with versioned endpoints?](#139-how-do-you-model-an-api-with-versioned-endpoints)
- [140: How do you mock a stateful workflow, such as a checkout?](#140-how-do-you-mock-a-stateful-workflow-such-as-a-checkout)
- [141: How do you make a CI run fail when MSW sees an unmocked request?](#141-how-do-you-make-a-ci-run-fail-when-msw-sees-an-unmocked-request)
- [142: What is the difference between returning undefined and passthrough?](#142-what-is-the-difference-between-returning-undefined-and-passthrough)
- [143: How do you test that a retry happens with backoff?](#143-how-do-you-test-that-a-retry-happens-with-backoff)
- [144: How do you handle a request body that is too large for a message?](#144-how-do-you-handle-a-request-body-that-is-too-large-for-a-message)
- [145: How do you test request deduplication in an app?](#145-how-do-you-test-request-deduplication-in-an-app)
- [146: How do you check that a request contains an idempotency key?](#146-how-do-you-check-that-a-request-contains-an-idempotency-key)
- [147: How do you handle a GraphQL persisted query?](#147-how-do-you-handle-a-graphql-persisted-query)
- [148: How do you deal with a flaky test that depends on the order of two mocked calls?](#148-how-do-you-deal-with-a-flaky-test-that-depends-on-the-order-of-two-mocked-calls)
- [149: When should you avoid MSW?](#149-when-should-you-avoid-msw)
- [150: How would you design the mocking strategy for a large team?](#150-how-would-you-design-the-mocking-strategy-for-a-large-team)

---

# Easy Questions (1-50)

## 1: What is Mock Service Worker (MSW)?

Mock Service Worker, usually called MSW, is an API mocking library for JavaScript. It intercepts the requests your app makes, such as `fetch` or `XMLHttpRequest` calls, and returns mocked responses that you define. Your application code stays the same, so you can develop and test the UI without a running backend.

## 2: How does MSW intercept requests in the browser?

In the browser, MSW registers a Service Worker that runs in a separate thread. The worker receives every request the page makes and checks it against your handlers. If a handler matches, the worker returns the mocked response, and if none matches, the request continues to the network.

## 3: How does MSW intercept requests in Node.js?

Node.js has no Service Worker, so MSW uses request interception through the `@mswjs/interceptors` library. It patches the built-in request modules, such as `fetch`, `http` and `https`, while your tests run. Your code keeps calling the same APIs, and MSW returns the mocked responses in place of real network traffic.

## 4: Why would you use MSW instead of mocking fetch or axios directly?

Mocking `fetch` or `axios` ties your tests to a specific client library. If you swap axios for fetch later, every mock has to change. MSW works at the network level, so the same handlers work no matter which client your code uses, and your tests exercise the real request code.

## 5: How do you install MSW?

Install it as a development dependency with npm:

```bash
npm install msw --save-dev
```

The package provides the `msw`, `msw/browser` and `msw/node` entry points, so you can import whichever one matches the environment.

## 6: What does the msw init command do?

`msw init` copies the `mockServiceWorker.js` file into a folder that the browser can serve, usually `public/`. The browser needs that file to register the Service Worker. You run it once per project:

```bash
npx msw init public/ --save
```

The `--save` flag records the worker's location in `package.json`, so you can run the command again later with the same path.

## 7: What is a request handler in MSW?

A request handler describes which requests to match and what to return for them. Each handler has a method, a path and a resolver function. The resolver receives the request details and returns a `Response`, usually built with `HttpResponse`.

## 8: How do you create a GET handler with http.get?

Pass a path and a resolver to `http.get`:

```js
import { http, HttpResponse } from "msw";

export const handlers = [
  http.get("https://api.example.com/user", () => {
    return HttpResponse.json({ id: "c7b3d8e0", firstName: "John" });
  }),
];
```

## 9: What does HttpResponse.json do?

`HttpResponse.json` creates a `Response` object with a JSON body and the `Content-Type: application/json` header. It serializes the value you pass with `JSON.stringify`. You can pass a second argument with `status` and `headers` options.

```js
HttpResponse.json({ message: "Created" }, { status: 201 });
```

## 10: What is the difference between http and graphql in MSW?

`http` matches REST-style requests by HTTP method and URL. `graphql` matches GraphQL operations by the operation name, such as a query or a mutation, so it reads the request body instead of only the URL. Both return responses built from `HttpResponse`.

## 11: What does setupServer do?

`setupServer` comes from `msw/node`. It creates a mock server that intercepts requests in Node.js, which is the usual choice for unit and integration tests. You pass it the handlers as arguments:

```js
import { setupServer } from "msw/node";
import { handlers } from "./handlers";

export const server = setupServer(...handlers);
```

## 12: What does setupWorker do?

`setupWorker` comes from `msw/browser`. It creates a worker object that registers the Service Worker in the browser, which is useful for local development and for browser-based tests. You start it with `worker.start()`.

```js
import { setupWorker } from "msw/browser";
import { handlers } from "./handlers";

export const worker = setupWorker(...handlers);
```

## 13: How do you start the mock server in a Node test?

Call `server.listen()` before the tests run, usually in a setup file. Most projects also call `server.resetHandlers()` after each test and `server.close()` after all tests finish.

```js
import { beforeAll, afterEach, afterAll } from "vitest";
import { server } from "./mocks/node";

beforeAll(() => server.listen({ onUnhandledRequest: "error" }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

## 14: What does server.listen accept as an option?

`server.listen` takes an optional object. The most common option is `onUnhandledRequest`, which controls what happens when a request has no matching handler. Other values are covered in the questions about that option.

## 15: What does server.close do?

`server.close()` stops the interception and restores the original request behavior. Call it once all tests have finished, so the test process can exit cleanly and other test files are not affected.

## 16: What does server.resetHandlers do?

`server.resetHandlers()` removes any handlers added at runtime with `server.use()` and brings the server back to the handlers passed to `setupServer`. Calling it after each test keeps one test's overrides from leaking into the next.

## 17: What does server.use do?

`server.use()` adds runtime handlers that take priority over the initial handlers. It is the usual way to change a response for a single test, such as simulating an error:

```js
import { http, HttpResponse } from "msw";

test("shows an error when the user request fails", async () => {
  server.use(
    http.get("https://api.example.com/user", () => {
      return new HttpResponse(null, { status: 500 });
    }),
  );

  // render the component and assert the error message here
});
```

## 18: What does onUnhandledRequest do, and what values does it accept?

`onUnhandledRequest` decides what MSW does with a request that no handler matches. It accepts `'warn'`, which logs a warning and lets the request through (the default), `'error'`, which logs an error and fails the request, `'bypass'`, which lets the request through silently, or a function that receives the request. Using `'error'` in tests catches requests you forgot to mock.

## 19: How do you define path parameters in a handler?

Use a colon followed by a name in the path. The resolver gets the matched values in `params`:

```js
http.get("https://api.example.com/users/:userId", ({ params }) => {
  return HttpResponse.json({ id: params.userId });
});
```

## 20: How do you read query parameters in a resolver?

The resolver receives the `request` object, and its `url` property holds the full URL. Wrap it in `URL` to read the query string:

```js
http.get("https://api.example.com/posts", ({ request }) => {
  const url = new URL(request.url);
  const page = url.searchParams.get("page") ?? "1";

  return HttpResponse.json({ page: Number(page), items: [] });
});
```

## 21: How do you read a JSON request body?

Call `await request.json()` inside the resolver. The resolver can be an async function, so you can wait for the body before you build the response.

```js
http.post("https://api.example.com/todos", async ({ request }) => {
  const todo = await request.json();

  return HttpResponse.json({ id: "todo-1", ...todo }, { status: 201 });
});
```

## 22: How do you set the status code of a response?

Pass a `status` option as the second argument to the `HttpResponse` helper. If you leave it out, the status is 200.

```js
http.get("https://api.example.com/item", () => {
  return HttpResponse.json({ error: "Not found" }, { status: 404 });
});
```

## 23: How do you send response headers?

Pass a `headers` option next to `status`. You can use a plain object or a `Headers` instance.

```js
http.get("https://api.example.com/session", () => {
  return HttpResponse.json(
    { active: true },
    { headers: { "X-Request-Id": "abc123" } },
  );
});
```

## 24: What is the difference between HttpResponse.json and HttpResponse.text?

`HttpResponse.json` serializes its argument as JSON and sets the JSON content type. `HttpResponse.text` sends a string as is and sets a plain text content type. Use `text` for plain strings and `json` for objects and arrays.

## 25: How do you return an HTML or XML response?

Use `HttpResponse.html` for HTML and `HttpResponse.xml` for XML. Both set the matching content type, so the client parses the body the same way it would a real server response.

```js
http.get("https://example.com/about", () => {
  return HttpResponse.html("<h1>About us</h1>");
});
```

## 26: How do you match all HTTP methods on one path with http.all?

`http.all` matches every HTTP method on the path. It is useful for a catch-all route, such as a CORS preflight or a shared endpoint that the test does not care about.

```js
http.all("https://api.example.com/health", () => {
  return HttpResponse.text("ok");
});
```

## 27: How do you mock POST, PUT, PATCH and DELETE requests?

Each method has its own function on `http`: `http.post`, `http.put`, `http.patch` and `http.delete`. They work the same way as `http.get`, so you pass a path and a resolver.

```js
http.delete("https://api.example.com/todos/:id", () => {
  return new HttpResponse(null, { status: 204 });
});
```

## 28: How do you add a delay to a response?

Import `delay` from `msw` and await it inside the resolver. It waits for a fixed number of milliseconds, or a random amount if you call it with no argument. Delays are useful to test loading states.

```js
import { delay, http, HttpResponse } from "msw";

http.get("https://api.example.com/user", async () => {
  await delay(1500);

  return HttpResponse.json({ id: "c7b3d8e0" });
});
```

## 29: How do you simulate a network error?

Return `HttpResponse.error()` from the resolver. The client sees a failed network request, which is different from a 500 response. Use it to test how your code handles a dropped connection.

```js
http.get("https://api.example.com/user", () => {
  return HttpResponse.error();
});
```

## 30: How do you return a 204 No Content response?

Create an empty response with `null` as the body and set the status to 204. `HttpResponse.json` is not suitable here, because it would add a body.

```js
http.delete("https://api.example.com/todos/:id", () => {
  return new HttpResponse(null, { status: 204 });
});
```

## 31: What does passthrough do?

`passthrough()` tells MSW to skip the handler and send the request to the real network. You return it from a resolver, which is handy for a single endpoint that you want to reach the real server while others are mocked.

```js
import { http, passthrough } from "msw";

http.get("https://api.example.com/config", () => {
  return passthrough();
});
```

## 32: What does bypass do?

`bypass()` creates a request that skips MSW's handlers. It takes the same arguments as `fetch`, so you call it like `fetch` but the request goes to the network even when a handler matches the URL. Use it when a handler needs to call the real endpoint it mocks, for example to forward the request with an extra header.

## 33: Does MSW support relative URLs?

Yes. In the browser, a relative path such as `/api/user` is matched against the current origin. In Node.js, the URL is resolved against a base that the environment defines, so absolute URLs are the safest choice in tests.

## 34: How do you use wildcards in a handler path?

The `*` character matches any part of the path, which is useful when the exact path does not matter:

```js
http.get("https://api.example.com/*", () => {
  return HttpResponse.json({ message: "Mocked by a wildcard" });
});
```

MSW checks handlers in the order they are listed and uses the first match, so put specific handlers before a wildcard one.

## 35: What is the request object passed to a resolver?

The resolver receives an object with `request`, which is a standard Fetch API `Request`, and `params`, which holds the path parameters. It also includes `cookies`, which holds the cookies sent with the request. Because `request` is a `Request`, you use methods such as `json()`, `text()` and `clone()` on it.

## 36: How do you read request headers?

Use `request.headers`, which works like a `Headers` object. Call `get` with the header name, and the lookup is case insensitive.

```js
http.get("https://api.example.com/profile", ({ request }) => {
  const token = request.headers.get("Authorization");

  if (!token) {
    return HttpResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  return HttpResponse.json({ name: "John" });
});
```

## 37: How do you read cookies in a resolver?

The resolver's argument includes a `cookies` object that holds the cookies sent with the request. Read a value by name:

```js
http.get("https://api.example.com/session", ({ cookies }) => {
  return HttpResponse.json({ sessionId: cookies.sessionId ?? null });
});
```

## 38: How do you use MSW with Vitest or Jest?

Create the server with `setupServer` in one module, then start it in a setup file that the test runner loads before the tests. Vitest and Jest both support `beforeAll`, `afterEach` and `afterAll` hooks, so the setup looks the same in each. Point the runner at the setup file in its config, for example with `setupFiles` in Vitest or `setupFilesAfterEnv` in Jest.

## 39: Where do you put the service worker file in a browser app?

Run `npx msw init public/` so that `mockServiceWorker.js` sits in the `public` folder. Most bundlers serve that folder from the site root, so the browser can load the file from `/mockServiceWorker.js`.

## 40: Why must the service worker file be served from the public folder?

A Service Worker can only control pages within its scope, and the scope depends on where the script is served. Placing the file at the site root lets the worker control the whole app. Serving it from a nested path would limit which pages it can intercept.

## 41: How do you start the browser worker?

Call `worker.start()` from your app's entry point, usually only in development. It returns a promise, so you can wait for it before rendering the app:

```js
import { worker } from "./mocks/browser";

async function enableMocking() {
  await worker.start({ onUnhandledRequest: "bypass" });
}

enableMocking().then(() => {
  // render the app here
});
```

## 42: What is the purpose of the mockServiceWorker.js file?

It is the Service Worker script that MSW ships. The browser registers it, and it receives every request from the page, forwards it to the MSW code running in the page, and returns the mocked response. You do not edit this file by hand, and you should regenerate it with `msw init` when you upgrade MSW.

## 43: How do you mock a GraphQL query?

Import `graphql` from `msw` and call `graphql.query` with the operation name and a resolver. The resolver receives `variables` and returns a response with a `data` field:

```js
import { graphql, HttpResponse } from "msw";

export const handlers = [
  graphql.query("GetUser", ({ variables }) => {
    return HttpResponse.json({
      data: { user: { id: variables.id, name: "John" } },
    });
  }),
];
```

## 44: What is the difference between graphql.query and graphql.mutation?

Both match GraphQL operations by name, but they match different operation types. `graphql.query` matches read operations, and `graphql.mutation` matches write operations. Use `graphql.operation` when you want a handler that matches any operation type with the given name.

## 45: What does HttpResponse.error return?

`HttpResponse.error()` makes the request fail at the network level, so the client gets a network error and not an HTTP response. It has no status code, so it is different from returning a 500.

## 46: What happens if a resolver returns nothing?

If a resolver returns nothing, MSW treats the handler as not handling the request. The request then continues as if no handler matched, which means it goes to the network. Return a response or `passthrough()` when you want a clear outcome.

## 47: What is the difference between server.listen and worker.start?

`server.listen` starts request interception in Node.js and is used with `setupServer`. `worker.start` registers the Service Worker in a browser and is used with `setupWorker`. The handlers are the same in both, but each setup function belongs to a different environment.

## 48: When should you mock an API during development?

Mock an API when the backend is not ready, is slow, costs money to call, or is unstable. Mocks also let you build screens for responses that are hard to trigger on a real server, such as rare errors or empty states. Once the real API is ready, you can remove the handler or let it pass through.

## 49: How do you use MSW in a plain Node.js script?

Create the server with `setupServer`, call `server.listen()` at the start, and call `server.close()` at the end. Any `fetch` call between those two points is handled by MSW, so the script can run without a network connection.

```js
import { setupServer } from "msw/node";
import { http, HttpResponse } from "msw";

const server = setupServer(
  http.get("https://api.example.com/status", () =>
    HttpResponse.json({ ok: true }),
  ),
);

server.listen();

const response = await fetch("https://api.example.com/status");
console.log(await response.json());

server.close();
```

## 50: What does worker.stop do?

`worker.stop()` unregisters the request interception in the browser, so requests go to the network again. It is useful when you need to switch off mocking at runtime, for example from a developer toolbar.

# Moderate Questions (51-100)

## 51: How do you organize handlers in a project?

Keep handlers in a `mocks` folder, grouped by feature or API resource, and export one array from an index file. Both the browser and the Node setup import that array, so the mocks stay in sync across tests and local development.

```js
// mocks/handlers/index.js
import { userHandlers } from "./user";
import { postHandlers } from "./posts";

export const handlers = [...userHandlers, ...postHandlers];
```

## 52: How do you override a handler for one test with server.use, and why does order matter?

`server.use` puts the new handler at the front of the list, so it wins over the default handler for the same method and path. Because of that, a test can change one response without editing the shared handlers. Call `server.resetHandlers()` after each test so the override does not leak into the next test.

## 53: What is the difference between resetHandlers and restoreHandlers?

`resetHandlers()` removes every runtime handler added with `server.use()`, so only the initial handlers remain. `restoreHandlers()` is for handlers that stopped responding after they were used once, and it makes them active again. For most test suites, call `resetHandlers()` in `afterEach` and leave `restoreHandlers()` alone.

## 54: How do you make a handler respond differently on each call?

Keep a counter in the closure and branch on it. This is the usual way to test retry logic, where the first call fails and the second succeeds:

```js
let calls = 0;

server.use(
  http.get("https://api.example.com/feed", () => {
    calls += 1;

    if (calls === 1) {
      return new HttpResponse(null, { status: 503 });
    }

    return HttpResponse.json({ items: ["first post"] });
  }),
);
```

## 55: How do you assert that the app sent a specific request body?

Read the body inside the resolver and store it in a variable the test can check. Calling `request.clone()` is not needed here, because the resolver is the only reader of the body.

```js
test("sends the new todo to the API", async () => {
  let sentBody = null;

  server.use(
    http.post("https://api.example.com/todos", async ({ request }) => {
      sentBody = await request.json();
      return HttpResponse.json({ id: "todo-1", ...sentBody }, { status: 201 });
    }),
  );

  // trigger the form submit in the UI here

  expect(sentBody).toEqual({ title: "Buy milk" });
});
```

## 56: How do you capture every request the app makes?

Listen to the `request:start` event with `server.events.on`. The listener receives an object with the `request`, so you can record each call. Register the listener inside the test, or in a setup hook that runs once per test, so listeners do not pile up across tests.

```js
const seen = [];

server.events.on("request:start", ({ request }) => {
  seen.push(`${request.method} ${request.url}`);
});
```

## 57: How do you use MSW with React Testing Library?

Start the server in the test setup file, as you would for any Node test. The component under test calls the real `fetch` or HTTP client, MSW answers the request, and the test waits for the rendered result with `findBy` queries or `waitFor`.

```js
import { render, screen } from "@testing-library/react";
import { UserCard } from "./UserCard";

test("shows the user name from the API", async () => {
  render(<UserCard userId="c7b3d8e0" />);

  expect(await screen.findByText("John")).toBeInTheDocument();
});
```

## 58: How do you use MSW in Storybook?

Stories run in the browser, so they need the browser worker. The `msw-storybook-addon` package starts the worker for you and lets each story supply its own handlers, so the story can show a loading state, an error or an empty list without changing shared mocks.

## 59: What do server.events listeners give you?

They let you observe the life cycle of each request, such as `request:start` when a request arrives and `request:unhandled` when no handler matches. Listeners are useful for logging and for finding which requests a test made without a handler. The listener receives a single object argument.

## 60: How do you find out which requests have no handler?

Use `onUnhandledRequest: 'error'` in tests, which fails the request and logs it. You can also use a function that records the request and returns nothing:

```js
server.listen({
  onUnhandledRequest(request) {
    console.error(`No handler for ${request.method} ${request.url}`);
  },
});
```

## 61: How do you mock a file upload?

Read the form data inside the resolver with `await request.formData()`. Then check the fields and the file that the client sent:

```js
http.post("https://api.example.com/avatar", async ({ request }) => {
  const formData = await request.formData();
  const file = formData.get("avatar");

  return HttpResponse.json({ name: file.name, size: file.size });
});
```

## 62: How do you return a file download from a handler?

Pass a `Blob` to the `HttpResponse` constructor and set the content type and disposition headers:

```js
http.get("https://api.example.com/report.csv", () => {
  const csv = new Blob(["id,total\n1,42\n"], { type: "text/csv" });

  return new HttpResponse(csv, {
    headers: { "Content-Disposition": 'attachment; filename="report.csv"' },
  });
});
```

## 63: How do you stream a response body?

Pass a `ReadableStream` to the `HttpResponse` constructor. The client reads the chunks as they arrive, which is how you test a streaming UI.

```js
http.get("https://api.example.com/stream", () => {
  const encoder = new TextEncoder();
  const stream = new ReadableStream({
    start(controller) {
      controller.enqueue(encoder.encode("Hello "));
      controller.enqueue(encoder.encode("world"));
      controller.close();
    },
  });

  return new HttpResponse(stream, {
    headers: { "Content-Type": "text/plain" },
  });
});
```

## 64: How do you mock cursor-based pagination?

Keep a list of items in the handler's module, and use a query parameter for the cursor. The resolver slices the list and returns the next cursor, so the test can walk every page the same way the real API works.

```js
const posts = Array.from({ length: 25 }, (_, i) => ({ id: i + 1 }));

http.get("https://api.example.com/posts", ({ request }) => {
  const url = new URL(request.url);
  const cursor = Number(url.searchParams.get("cursor") ?? 0);
  const items = posts.slice(cursor, cursor + 10);
  const nextCursor = cursor + 10 < posts.length ? cursor + 10 : null;

  return HttpResponse.json({ items, nextCursor });
});
```

## 65: How do you mock an authenticated request?

Read the `Authorization` header, check the token, and return 401 when it is missing or wrong. This lets a test confirm that the app sends the token and handles a rejected one.

```js
http.get("https://api.example.com/me", ({ request }) => {
  const token = request.headers.get("Authorization");

  if (token !== "Bearer test-token") {
    return HttpResponse.json({ message: "Unauthorized" }, { status: 401 });
  }

  return HttpResponse.json({ id: "c7b3d8e0", name: "John" });
});
```

## 66: How do you mock an expired token and a refresh call?

Use a flag or counter in the handler. The first request with the old token returns 401, the refresh endpoint returns a new token, and the retry with the new token succeeds. Test this with `server.use` so each scenario starts clean.

## 67: How do you toggle mocking from a developer tool in the browser?

Store a flag in `localStorage`, and call `worker.start()` or `worker.stop()` based on that flag at startup. Changing the flag from a toolbar and reloading the page switches between the real API and the mocks.

## 68: How do you return GraphQL errors?

A GraphQL server returns HTTP 200 with an `errors` array when an operation fails. Return the same shape from the handler:

```js
graphql.query("GetUser", () => {
  return HttpResponse.json({
    data: null,
    errors: [{ message: "User not found" }],
  });
});
```

## 69: How do you return partial GraphQL data with errors?

Return both `data` and `errors` in the same response. Many GraphQL clients keep the fields that resolved and show an error for the rest, so this lets a test check that partial rendering works.

```js
graphql.query("GetProfile", () => {
  return HttpResponse.json({
    data: { user: { id: "1", name: "John", email: null } },
    errors: [{ message: "Email is not available", path: ["user", "email"] }],
  });
});
```

## 70: How do you match a GraphQL mutation by name?

Use `graphql.mutation` with the operation name. The name is the one written after the `mutation` keyword in the document, and the resolver reads the input from `variables`:

```js
graphql.mutation("AddTodo", ({ variables }) => {
  return HttpResponse.json({
    data: { addTodo: { id: "todo-1", title: variables.title } },
  });
});
```

## 71: When would you use graphql.operation?

Use `graphql.operation` when you want one handler to answer any GraphQL operation, regardless of whether it is a query or a mutation. It is handy for a catch-all mock, or for an operation that the test should answer the same way for every type.

## 72: How do you mock a WebSocket connection?

Create a link to the socket URL with `ws.link`, then add a `connection` listener. The client argument lets you send messages to the connected app:

```js
import { ws } from "msw";

const chat = ws.link("wss://chat.example.com");

export const handlers = [
  chat.addEventListener("connection", ({ client }) => {
    client.send(JSON.stringify({ type: "welcome" }));
  }),
];
```

## 73: How do you test a WebSocket message from the app?

Listen for the `message` event on the client inside the connection listener. Check the payload, then reply with a message of your own:

```js
chat.addEventListener("connection", ({ client }) => {
  client.addEventListener("message", (event) => {
    const data = JSON.parse(event.data);

    if (data.type === "ping") {
      client.send(JSON.stringify({ type: "pong" }));
    }
  });
});
```

## 74: How do you mock a redirect?

Return a response with a 3xx status and a `Location` header. The browser follows the redirect when the request mode allows it, which is the default for `fetch` in the browser:

```js
http.get("https://app.example.com/old-page", () => {
  return new HttpResponse(null, {
    status: 302,
    headers: { Location: "https://app.example.com/new-page" },
  });
});
```

## 75: How do you set CORS headers on a mocked response?

In the browser, a mocked response to a cross-origin request is still checked by CORS rules. Add the headers your real server would send, such as `Access-Control-Allow-Origin`. Without them, the browser blocks the response even though MSW returned it.

```js
http.get("https://api.other-domain.com/data", () => {
  return HttpResponse.json(
    { value: 42 },
    { headers: { "Access-Control-Allow-Origin": "*" } },
  );
});
```

## 76: How do you read a request body twice?

A `Request` body can be read only once. Call `request.clone()` first, then read the body from the clone, and keep the original for the next read:

```js
http.post("https://api.example.com/log", async ({ request }) => {
  const copy = await request.clone().json();
  const body = await request.json();

  return HttpResponse.json({ logged: copy.event === body.event });
});
```

## 77: How do you test a loading state?

Add a `delay` in the handler for that one test with `server.use`. Assert the loading indicator while the request is pending, then wait for the content to appear.

## 78: How do you keep tests fast when a handler has a delay?

Use a short delay in the shared handlers, or skip the delay in tests that do not check loading states. Fake timers can also help, but they need care because the fetch promise may not resolve under fake timers unless you advance them.

## 79: How do you give each test its own data?

Create the data inside the test, or reset an in-memory store in `afterEach`. Shared mutable data makes one test depend on the order of the others, so each test should set up what it reads.

## 80: How do you use the same handlers in the browser and in Node?

Export the handlers from one module, then pass them to `setupWorker` in the browser code and to `setupServer` in the Node code. The only difference is the setup function and the import path.

## 81: How do you mock a server-side fetch during server rendering?

When the code runs in Node, such as during a test of a server-rendered page, use `setupServer` and start it before the render. Every `fetch` made during the render goes through MSW, so the HTML contains the mocked data.

## 82: How do you send a Set-Cookie header from a mock?

Add it to the `headers` option. The browser stores the cookie if the request and the cookie settings allow it.

```js
http.post("https://api.example.com/login", () => {
  return HttpResponse.json(
    { ok: true },
    { headers: { "Set-Cookie": "sessionId=abc123; Path=/; HttpOnly" } },
  );
});
```

## 83: How do you check the cookies a request sent?

Use the `cookies` object from the resolver's argument. It holds the cookies the request carried, so you can branch on a session cookie the way a real server would.

## 84: How do you test request cancellation?

Use `request.signal` in the resolver. Listen for its `abort` event, which fires when the client aborts the request, and record it so the test can assert that the app cancelled the call.

```js
http.get("https://api.example.com/search", ({ request }) => {
  request.signal.addEventListener("abort", () => {
    console.log("Request was aborted by the client");
  });

  return HttpResponse.json({ results: [] });
});
```

## 85: How do you return random data in a mock?

Use a library such as `@faker-js/faker` inside the resolver, so each response is different. For tests, seed the generator so the output stays the same from run to run.

## 86: How do you use MSW with TanStack Query?

MSW does not depend on the query library. Create a fresh `QueryClient` for each test so cached data does not carry over, wrap the component in a `QueryClientProvider`, and let the query call the mocked endpoint as usual.

## 87: How do you see which handlers are active?

Call `server.listHandlers()`. It returns the handler list, which helps when a test returns the wrong response and you want to check which handler matched first.

## 88: Does MSW match query strings when it matches a handler?

No. MSW matches handlers by method and path, and ignores the query string when it chooses the handler. Read the query parameters in the resolver when the response depends on them.

## 89: How do you let static assets through in the browser?

Use a handler that returns `passthrough()` for asset paths, or set `onUnhandledRequest` to a function that bypasses requests for asset URLs. Without this, the worker can intercept images or scripts that you wanted to load normally.

```js
worker.start({
  onUnhandledRequest(request, print) {
    if (request.url.endsWith(".png")) {
      return;
    }

    print.warning();
  },
});
```

## 90: How do you mock an API whose base URL comes from an environment variable?

Read the base URL once and build the handler paths from it. Use the same variable in the app code so the mock matches the URL the app calls in each environment.

```js
const baseUrl = process.env.API_BASE_URL ?? "https://api.example.com";

export const handlers = [
  http.get(`${baseUrl}/user`, () => HttpResponse.json({ id: "1" })),
];
```

## 91: How do you build a small in-memory fake backend?

Store the data in a `Map` in the mocks module and write handlers that read and update it. This gives you working create, read, update and delete calls, so the UI behaves like it would against a real server.

```js
const todos = new Map();

export const handlers = [
  http.post("https://api.example.com/todos", async ({ request }) => {
    const todo = { id: crypto.randomUUID(), ...(await request.json()) };
    todos.set(todo.id, todo);

    return HttpResponse.json(todo, { status: 201 });
  }),
  http.get("https://api.example.com/todos", () => {
    return HttpResponse.json([...todos.values()]);
  }),
];
```

## 92: How do you test an optimistic update that fails?

Let the mutation handler return an error after a delay. The UI should show the optimistic value first and then roll it back when the error arrives, so the test checks both states.

## 93: How do you pick a unit of mocking: MSW or the data hook?

Mock at the network level with MSW when you want to test the data-fetching code too, which catches bugs in headers, parsing and error handling. Mock the hook instead when the test only cares about how a component renders, because it is faster and needs no network layer.

## 94: How do you assert that a request was not made?

Count the calls inside a handler, then assert the count after the action. Pair this with a check that the request was never sent, such as clicking a disabled button and expecting the counter to stay at zero.

## 95: How do you handle a request that has a different method but the same path?

Add both handlers. MSW matches on method and path together, so `http.get` and `http.post` on the same URL do not conflict, and each one answers only its own method.

## 96: How do you check the response status in a test when fetch returns an error status?

`fetch` does not reject on 4xx or 5xx responses. It resolves with a `Response` whose `ok` property is `false`. A test that returns a 500 from MSW should check that the app reads `response.ok` or `response.status` and shows an error, because a plain `fetch` call would not throw.

## 97: How do you pass the request body to a shared helper?

Read the body once in the resolver, then pass the parsed object to a helper. The helper should not read the `Request` itself, because the body can be consumed only once.

## 98: How do you mock an endpoint that returns an empty list for some users?

Branch on a value from the request, such as a user ID in the path or a header. Return an empty array for one ID and real data for others, so the test covers the empty state and the normal state with one handler.

## 99: How do you handle a slow handler that makes the test time out?

Raise the test timeout only for that test, or reduce the delay in the mock. A timeout is a sign that a test waits for more than it needs, so check whether the delay is set for the whole suite and not just for one case.

## 100: What are the main trade-offs of MSW in a team?

MSW gives realistic tests and one set of mocks for many tools, but handlers need upkeep when the API changes, and a large mock set can hide real backend problems. Teams usually keep contract tests against the real API, and use MSW for the frontend's own tests and local development.

# Advanced Questions (101-150)

## 101: How does MSW choose a handler for a request?

MSW keeps the handlers in an ordered list and checks each one against the incoming request. It compares the method first and then the path, where the path can contain parameters and wildcards. The first handler that matches runs, so the order of the list and the position of runtime handlers from `server.use()` decide which response wins.

## 102: How does the browser worker pass a request to the page?

The Service Worker receives the `fetch` event, copies the request details into a message, and posts it to the page's MSW client through a `MessageChannel`. The client runs the handlers, builds a response, and sends it back over the same channel. The worker then returns that response to the original caller. Request bodies are copied with the message, so very large bodies cost extra time and memory.

## 103: How does MSW intercept requests in Node.js internally?

It uses `@mswjs/interceptors`, which replaces the global `fetch`, the `http` and `https` request constructors, and `XMLHttpRequest` where it exists. Each replaced function creates a Fetch API `Request` from the call, runs the MSW handlers, and turns the returned `Response` back into what the original API expects. This is why MSW works with clients such as axios, got and node-fetch, as long as they use one of the patched entry points.

## 104: Why are Fetch API Request and Response objects central to MSW 2.x?

Using the standard `Request` and `Response` classes means the resolver API matches the browser's own API, so the mock code and the app code work with the same objects. It also made the package work in browsers, Node.js and edge runtimes with one code base. The 1.x API used custom `req`, `res` and `ctx` objects, which the 2.x release removed.

## 105: What is the request life cycle in MSW?

Each intercepted request gets an ID and goes through a set of events. MSW emits `request:start` when the request arrives, then either a mocked response event when a handler answers, or `request:unhandled` when no handler matches. Listeners on `server.events` can observe these events, which helps with logging and with checking how a test behaved.

## 106: How do parallel requests behave in a test?

Each request runs its own resolver, so two requests can be in progress at the same time. If the resolvers share state, such as a counter in the module scope, the results depend on the order in which the app sends the calls. Keep shared state simple, or reset it per test, when a test sends several requests at once.

## 107: What happens if a resolver throws an error?

MSW catches the exception and answers the request with a 500 response, and it logs the error so the test output shows the cause. The client sees a normal HTTP error and not a network error, so the app should handle a 500 in the same way it would for a real server failure.

## 108: What happens if a resolver never returns?

The request stays pending until the client times out or aborts it. A resolver that awaits a promise that never settles will block the test, so always resolve delays and in-memory operations, and add a timeout to any test that waits on a mock.

## 109: What does the mockServiceWorker.js version have to match?

The worker file that `msw init` copies must match the version of the `msw` package the app uses. A mismatch can break the messages between the worker and the page, so the requests fail in ways that are hard to trace. After you upgrade MSW, run `npx msw init public/` again and commit the new file.

## 110: How do you run MSW in a production build without shipping mocks?

Put the import behind a build-time flag, and let the bundler remove the dead code. For example, check `process.env.NODE_ENV` or a dedicated variable, and use a dynamic `import()` so the mock module is not in the production bundle. Also avoid a `public/mockServiceWorker.js` file in the production output if mocks are off.

## 111: Why is shipping MSW to production risky?

If mocks run in a real user's browser, they can hide a real outage, show fake data to real users, and make bugs hard to diagnose. Even when the mocks are harmless, the worker and the handlers add weight to the page. Limit MSW to development, tests and previews that are clearly labeled.

## 112: How do Content Security Policy rules affect the worker?

The worker is a script file served from your origin, so a strict policy must allow it. In practice that means `script-src 'self'` for the worker file and `worker-src 'self'` when the policy sets that directive. If the policy blocks the worker, `worker.start()` fails and the app should not expect mocked responses.

## 113: How does MSW work with jsdom-based tests?

Older jsdom versions do not provide the Fetch API globals, such as `fetch`, `Request`, `Response` and `TextEncoder`. Copy those globals from Node into the jsdom environment in the setup file, or use a test environment that already provides them. Without them, the handlers cannot build responses.

## 114: How do you mock XMLHttpRequest with MSW?

You do not need a separate mock. MSW intercepts `XMLHttpRequest` in both the browser and Node.js, so a handler for a URL also answers requests made by older libraries that use XHR. Check that the mocked response sets the same headers the real server would, since the library may read them.

## 115: What does onUnhandledRequest 'error' do to the request?

The request is not sent to the network, MSW logs an error, and the request fails. The caller sees a failed request, which surfaces the missing handler quickly. This is the safest setting for test suites because it stops a test from calling a real service by accident.

## 116: How do you keep mocks in sync with the real API?

Generate handlers from the API's schema when possible. Tools such as Orval can produce MSW handlers from an OpenAPI document, so a schema change updates the mocks in the same step. Add contract tests against a staging server or a recorded response, so a mock that drifts from the real API fails a test.

## 117: What is a contract test, and how does it relate to MSW?

A contract test checks that the real API returns what the frontend expects, using the same response shapes the mocks use. MSW tests check the frontend's behavior against those shapes. Together they cover both sides, so a change on the server breaks a test on one side or the other.

## 118: How do you run tests in parallel with MSW?

Each test process starts its own Node server, so parallel workers do not share interception state. For browser tests, each page or test context needs its own worker, and each one loads the same handler module. Avoid module-level state that one test changes, because the other workers do not see it.

## 119: How does MSW interact with a memory leak in a long test suite?

Each `setupServer` call adds interception hooks. Create the server once per test file or per process, and call `server.close()` at the end, so hooks are not added again and again. Repeated setup and teardown can also leave listeners that keep old handlers in memory.

## 120: Can MSW mock gRPC or a raw TCP protocol?

No. MSW mocks HTTP requests, GraphQL over HTTP and WebSocket connections, which is a different set of protocols from gRPC or raw TCP. For those, use a mock server built for that protocol, or a test double at the client level.

## 121: How does MSW compare with nock?

nock patches Node's `http` and `https` modules and works best for Node code that uses those modules. MSW intercepts `fetch`, `XMLHttpRequest` and the Node request modules, and it also runs in the browser through the Service Worker. Choose nock for a Node-only backend, and MSW when the same mocks must work in the browser and in Node.

## 122: How does MSW compare with Playwright route mocking?

Playwright's `page.route` intercepts requests inside a real browser run, and it works without a worker file. MSW runs inside the app or the test process, so its handlers can use JavaScript state and the same module as the unit tests. Use Playwright routing for end-to-end checks with exact network control, and MSW when you want shared handlers across test levels.

## 123: How do you record real responses and reuse them as mocks?

Record responses from a staging API into fixture files, then load those files in handlers. This gives realistic data without a live call in each test. Refresh the recordings on a schedule, and mark the fixture files with the date they were captured, so old data does not hide an API change.

## 124: How do you mix real and mocked endpoints in one test?

Add handlers for the endpoints you want to mock, and return `passthrough()` for the ones that should reach the real server. Pick the real endpoints with care, because a passthrough request needs the real service to run during the test.

## 125: How do you test code that depends on request timing?

Use `delay` with a fixed value in the handler, and let the test control when the response resolves. A resolver can wait on a promise that the test resolves, which lets the test check the UI between the request and the response.

```js
let release;
const gate = new Promise((resolve) => {
  release = resolve;
});

server.use(
  http.get("https://api.example.com/user", async () => {
    await gate;
    return HttpResponse.json({ name: "John" });
  }),
);

// assert the loading state here, then call release() to finish the request
```

## 126: How do you avoid a test that depends on fake timers?

MSW's `delay` uses real timers, so fake timers can stall a request. Either use real timers in tests that involve MSW delays, or advance the fake clock while the request is pending. Keep the gate pattern for tests that need precise control.

## 127: How do you debug a request that MSW does not intercept in the browser?

Check that the worker is active and controls the page, which DevTools shows under Application and Service Workers. Confirm that the worker file is served from the root, and check the Network tab, where intercepted responses show "(from ServiceWorker)". Also check that the request was made after `worker.start()` resolved.

## 128: Why might a mocked request still reach the real server in Node?

The most common cause is a call that does not go through a patched entry point, such as a native module that bypasses the global `fetch`. Another cause is that `server.listen()` was called after the request, or that the request uses a URL that no handler matches while `onUnhandledRequest` is set to `'bypass'`. Check the order of setup and the logs.

## 129: Why does a relative URL fail in a Node test?

Node's `fetch` requires an absolute URL, and it throws before MSW can match a handler. Use an absolute URL in the app's config for tests, or set a base URL in the test environment. MSW matches absolute URLs, so the handler path must include the same origin.

## 130: Why does a handler not match when the URL has a trailing slash?

Path matching is exact apart from parameters and wildcards, so `/users` and `/users/` are different paths. Use the same form that the app sends, or add a second handler for the other form. This is one of the more common causes of a mock that never runs.

## 131: How do you share handlers across packages in a monorepo?

Put the handlers in a workspace package, export the handlers and the setup helpers from separate entry points, and import them in the app and in the test packages. Keep the browser and Node setup in the package, so each app calls the setup function that fits its environment.

## 132: How do you write handlers that are configurable per test?

Export a factory function that takes options, such as a status code or a list of items, and returns the handler array. The test calls the factory with the values it needs and passes the result to `server.use()`. This avoids copies of nearly identical handlers.

```js
export function userHandlers({
  status = 200,
  user = { id: "1", name: "John" },
} = {}) {
  return [
    http.get("https://api.example.com/user", () => {
      if (status !== 200) {
        return new HttpResponse(null, { status });
      }

      return HttpResponse.json(user);
    }),
  ];
}
```

## 133: What is the performance cost of MSW in a test suite?

Each intercepted request pays for message handling, `Request` and `Response` construction, and the resolver. This is small for most tests, but a suite with thousands of requests or large bodies can feel slow. Keep fixtures small, avoid heavy work in resolvers, and load big fixtures once instead of on every call.

## 134: How do you keep large fixtures from slowing tests down?

Load the JSON once at module scope, and return the same object for each request. For large responses, return a smaller slice in the handler, or stream the body. Each request still creates a new `Response`, so avoid cloning large objects inside the resolver.

## 135: What is the risk of returning the same object from many resolvers?

The shared object lives in the module for the whole test run. If a test or the app code mutates it through another reference, later tests see the change. Return a fresh copy with `structuredClone` when this matters.

```js
http.get("https://api.example.com/user", () => {
  return HttpResponse.json(structuredClone(defaultUser));
});
```

## 136: How do you test a service worker that your own app also registers?

Only one Service Worker controls a scope at a time. If the app registers its own worker and MSW registers another at the same scope, one replaces the other. Put MSW's worker at a different scope for development, or disable the app's worker when mocking is on.

## 137: What should happen when the worker file is missing in CI?

The worker cannot register, so the requests reach the network and the tests fail in confusing ways. Run `msw init` in the setup step so the file is always present, and check that the file exists before the browser tests start.

## 138: How do you handle cross-origin requests to a mocked API from a development server?

The page and the API have different origins, so the mocked response needs CORS headers or a same-origin path. A common fix is to point the app's API base URL to the same origin as the dev server and let MSW answer that path, which avoids the CORS check entirely.

## 139: How do you model an API with versioned endpoints?

Create one handler per version, with the version in the path, such as `/v1/users` and `/v2/users`. Share the fixture data, and change only the shape that differs between versions. Tests can then cover the upgrade path by calling both versions with the same user.

## 140: How do you mock a stateful workflow, such as a checkout?

Use a small state machine in the mock module. Each handler reads and changes the state, such as `cart`, `paid` or `shipped`. Reset the state in `afterEach`, so one test does not leave the workflow in a later step for the next one.

## 141: How do you make a CI run fail when MSW sees an unmocked request?

Use `onUnhandledRequest: 'error'` and add a listener for `request:unhandled` that records the request. You can fail the run in `afterAll` if the recorded list is not empty. This catches new network calls that were added without a handler.

## 142: What is the difference between returning undefined and passthrough?

Returning `undefined` means the handler does not answer, so MSW moves on to the next handler and then to the unhandled-request logic. `passthrough()` is an explicit answer that sends the request to the network. Use `passthrough()` when the request must reach the real server, and `undefined` when you want the other handlers to decide.

## 143: How do you test that a retry happens with backoff?

Count the calls in a handler, and record the time between them with `Date.now()`. Return an error for the first few calls, then a success. Assert the count and the gaps, using a small base delay to keep the test fast.

## 144: How do you handle a request body that is too large for a message?

Browser workers copy the request body through a message channel, so a very large upload is slow in tests. Mock the upload endpoint with a small body and a check on the size or type, instead of sending the full file in every test.

## 145: How do you test request deduplication in an app?

Send the same request twice from the test, or click a button twice, and count the calls in the handler. A correct deduplication layer produces one call. The handler count is the measurement, so the test does not depend on the internal cache.

## 146: How do you check that a request contains an idempotency key?

Read the header in the resolver, and store it for the test. Then assert that the same key appears on a retry, which is how a real server would detect the duplicate.

## 147: How do you handle a GraphQL persisted query?

Persisted queries send a hash instead of the full operation text. MSW reads the operation name from the request body, so `graphql.query` can match only when the client also sends `operationName`. Check the request body in a test to see which fields the client sends, and mock the hash-based request with a handler that reads the body if the name is missing.

## 148: How do you deal with a flaky test that depends on the order of two mocked calls?

Make the handlers resolve in a fixed order with gates or explicit delays, instead of relying on the timing of real delays. Then assert the order the test expects. If the app's behavior depends on the order, the test should check that order directly.

## 149: When should you avoid MSW?

Avoid it when the test must check the real network stack, such as TLS, proxies or CDN behavior, or when you need a load test. Also avoid it when the mock would hide a bug you need to find, such as a server-side validation rule. In those cases, run a real test server or a staging environment.

## 150: How would you design the mocking strategy for a large team?

Keep the handlers in one shared package with per-feature modules, generate base handlers from the API schema, and add contract tests against a staging environment. Use MSW for unit, component and integration tests, plus local development. Set `onUnhandledRequest` to `'error'` in CI, keep production free of mocks, and review handler changes in the same pull request as the API change.
