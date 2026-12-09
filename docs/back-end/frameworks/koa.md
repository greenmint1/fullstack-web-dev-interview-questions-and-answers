# Koa Interview Questions and Answers

_Last updated: December 9, 2026_

Koa is a small, expressive web framework for Node.js from the team behind Express. This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target Koa 3 (the 3.x line, which requires Node.js 18 or newer), and they note where Koa 2 behaved differently.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Koa?](#1-what-is-koa)
- [2: What does Koa do that Express does not?](#2-what-does-koa-do-that-express-does-not)
- [3: How do you install Koa?](#3-how-do-you-install-koa)
- [4: What is the smallest possible Koa app?](#4-what-is-the-smallest-possible-koa-app)
- [5: What is middleware in Koa?](#5-what-is-middleware-in-koa)
- [6: What does the ctx object represent?](#6-what-does-the-ctx-object-represent)
- [7: What is the difference between ctx.request and ctx.req?](#7-what-is-the-difference-between-ctxrequest-and-ctxreq)
- [8: How do you set the response body in Koa?](#8-how-do-you-set-the-response-body-in-koa)
- [9: What status code does Koa send by default?](#9-what-status-code-does-koa-send-by-default)
- [10: How do you set the HTTP status code?](#10-how-do-you-set-the-http-status-code)
- [11: How do you read a query string value?](#11-how-do-you-read-a-query-string-value)
- [12: How do you read request headers?](#12-how-do-you-read-request-headers)
- [13: How do you set a response header?](#13-how-do-you-set-a-response-header)
- [14: What is ctx.path and ctx.method?](#14-what-is-ctxpath-and-ctxmethod)
- [15: How do you send a redirect?](#15-how-do-you-send-a-redirect)
- [16: How do you install and use @koa/router?](#16-how-do-you-install-and-use-koarouter)
- [17: What does router.allowedMethods do?](#17-what-does-routerallowedmethods-do)
- [18: How do you read route parameters?](#18-how-do-you-read-route-parameters)
- [19: How do you throw an HTTP error in Koa?](#19-how-do-you-throw-an-http-error-in-koa)
- [20: What does ctx.assert do?](#20-what-does-ctxassert-do)
- [21: How does Koa handle errors by default?](#21-how-does-koa-handle-errors-by-default)
- [22: How do you write a custom error handler?](#22-how-do-you-write-a-custom-error-handler)
- [23: What is the error event on the app?](#23-what-is-the-error-event-on-the-app)
- [24: What does the expose property on an error mean?](#24-what-does-the-expose-property-on-an-error-mean)
- [25: What is the next function used for?](#25-what-is-the-next-function-used-for)
- [26: What happens if you forget to await next?](#26-what-happens-if-you-forget-to-await-next)
- [27: What is the order of middleware?](#27-what-is-the-order-of-middleware)
- [28: How do you read a JSON request body?](#28-how-do-you-read-a-json-request-body)
- [29: What does ctx.request.body contain before a body parser runs?](#29-what-does-ctxrequestbody-contain-before-a-body-parser-runs)
- [30: How do you set a cookie?](#30-how-do-you-set-a-cookie)
- [31: How do you read a cookie?](#31-how-do-you-read-a-cookie)
- [32: How do you delete a cookie?](#32-how-do-you-delete-a-cookie)
- [33: What does ctx.state do?](#33-what-does-ctxstate-do)
- [34: What is app.context used for?](#34-what-is-appcontext-used-for)
- [35: How do you send a file as a download?](#35-how-do-you-send-a-file-as-a-download)
- [36: How do you send a stream as a response?](#36-how-do-you-send-a-stream-as-a-response)
- [37: What does ctx.type do?](#37-what-does-ctxtype-do)
- [38: How do you get the client IP address?](#38-how-do-you-get-the-client-ip-address)
- [39: What is the difference between ctx.ip and ctx.ips?](#39-what-is-the-difference-between-ctxip-and-ctxips)
- [40: How do you read the request protocol?](#40-how-do-you-read-the-request-protocol)
- [41: How do you start an HTTP server with Koa?](#41-how-do-you-start-an-http-server-with-koa)
- [42: What does app.callback return?](#42-what-does-appcallback-return)
- [43: How do you set the environment for a Koa app?](#43-how-do-you-set-the-environment-for-a-koa-app)
- [44: What is app.proxy?](#44-what-is-appproxy)
- [45: How do you serve static files?](#45-how-do-you-serve-static-files)
- [46: What does ctx.respond do?](#46-what-does-ctxrespond-do)
- [47: How do you check the request content type?](#47-how-do-you-check-the-request-content-type)
- [48: What does ctx.accepts do?](#48-what-does-ctxaccepts-do)
- [49: Does Koa support WebSockets?](#49-does-koa-support-websockets)
- [50: Where should you put a JSON error response for unknown routes?](#50-where-should-you-put-a-json-error-response-for-unknown-routes)

### Moderate Questions (51-100)

- [51: What changed in Koa 3 compared with Koa 2?](#51-what-changed-in-koa-3-compared-with-koa-2)
- [52: How do you migrate an old generator middleware to Koa 3?](#52-how-do-you-migrate-an-old-generator-middleware-to-koa-3)
- [53: How do you group routes with a common prefix?](#53-how-do-you-group-routes-with-a-common-prefix)
- [54: How do you nest routers in @koa/router?](#54-how-do-you-nest-routers-in-koarouter)
- [55: How do you limit the size of a JSON body?](#55-how-do-you-limit-the-size-of-a-json-body)
- [56: How do you validate request data in Koa?](#56-how-do-you-validate-request-data-in-koa)
- [57: How do you enable CORS in Koa?](#57-how-do-you-enable-cors-in-koa)
- [58: Why does middleware order matter for CORS?](#58-why-does-middleware-order-matter-for-cors)
- [59: How do you handle file uploads?](#59-how-do-you-handle-file-uploads)
- [60: How do you handle the request timeout?](#60-how-do-you-handle-the-request-timeout)
- [61: How do you add a request ID for logging?](#61-how-do-you-add-a-request-id-for-logging)
- [62: How do you log every request with timing?](#62-how-do-you-log-every-request-with-timing)
- [63: How do you use sessions in Koa?](#63-how-do-you-use-sessions-in-koa)
- [64: Why should you set app.keys?](#64-why-should-you-set-appkeys)
- [65: How do you protect routes with JWT authentication?](#65-how-do-you-protect-routes-with-jwt-authentication)
- [66: How do you mount a route that needs auth but not others?](#66-how-do-you-mount-a-route-that-needs-auth-but-not-others)
- [67: How do you apply rate limiting?](#67-how-do-you-apply-rate-limiting)
- [68: How do you compress responses?](#68-how-do-you-compress-responses)
- [69: How do you handle errors in one place for an API?](#69-how-do-you-handle-errors-in-one-place-for-an-api)
- [70: What is the difference between ctx.throw and throwing a plain Error?](#70-what-is-the-difference-between-ctxthrow-and-throwing-a-plain-error)
- [71: How do you mount a separate Koa app inside another?](#71-how-do-you-mount-a-separate-koa-app-inside-another)
- [72: How do you use environment-specific configuration?](#72-how-do-you-use-environment-specific-configuration)
- [73: How do you read a form submitted as URL encoded data?](#73-how-do-you-read-a-form-submitted-as-url-encoded-data)
- [74: How do you respond with a 304 Not Modified?](#74-how-do-you-respond-with-a-304-not-modified)
- [75: How do you set caching headers?](#75-how-do-you-set-caching-headers)
- [76: How do you test a Koa app without starting a port?](#76-how-do-you-test-a-koa-app-without-starting-a-port)
- [77: How do you run database work per request?](#77-how-do-you-run-database-work-per-request)
- [78: How do you send Server-Sent Events?](#78-how-do-you-send-server-sent-events)
- [79: How do you detect that a client disconnected?](#79-how-do-you-detect-that-a-client-disconnected)
- [80: What does ctx.state differ from ctx.app.context?](#80-what-does-ctxstate-differ-from-ctxappcontext)
- [81: How do you extend ctx.request or ctx.response?](#81-how-do-you-extend-ctxrequest-or-ctxresponse)
- [82: What does koa-mount do with the path?](#82-what-does-koa-mount-do-with-the-path)
- [83: How do you return a 204 No Content response?](#83-how-do-you-return-a-204-no-content-response)
- [84: How do you handle a file not found in a static route?](#84-how-do-you-handle-a-file-not-found-in-a-static-route)
- [85: How do you return a stream and set the length?](#85-how-do-you-return-a-stream-and-set-the-length)
- [86: What does ctx.redirect('back') do, and why does it matter?](#86-what-does-ctxredirectback-do-and-why-does-it-matter)
- [87: How do you handle CSRF protection?](#87-how-do-you-handle-csrf-protection)
- [88: How do you set security headers?](#88-how-do-you-set-security-headers)
- [89: How do you limit the number of requests in parallel?](#89-how-do-you-limit-the-number-of-requests-in-parallel)
- [90: How do you run code after the response is sent?](#90-how-do-you-run-code-after-the-response-is-sent)
- [91: What is the best place for CORS and security headers relative to logging?](#91-what-is-the-best-place-for-cors-and-security-headers-relative-to-logging)
- [92: How do you parse a query array in Koa?](#92-how-do-you-parse-a-query-array-in-koa)
- [93: How do you return a paginated response?](#93-how-do-you-return-a-paginated-response)
- [94: How do you use dependency injection in Koa?](#94-how-do-you-use-dependency-injection-in-koa)
- [95: How do you write a middleware factory?](#95-how-do-you-write-a-middleware-factory)
- [96: How do you shut down a Koa server gracefully?](#96-how-do-you-shut-down-a-koa-server-gracefully)
- [97: How do you handle uncaught exceptions in a Koa process?](#97-how-do-you-handle-uncaught-exceptions-in-a-koa-process)
- [98: How do you send a 500 error without leaking details?](#98-how-do-you-send-a-500-error-without-leaking-details)
- [99: What is the role of the app error event for logging?](#99-what-is-the-role-of-the-app-error-event-for-logging)
- [100: How do you structure a medium sized Koa project?](#100-how-do-you-structure-a-medium-sized-koa-project)

### Advanced Questions (101-150)

- [101: How does Koa's middleware stack work internally?](#101-how-does-koas-middleware-stack-work-internally)
- [102: What happens if a middleware calls next twice?](#102-what-happens-if-a-middleware-calls-next-twice)
- [103: How is a context object created for each request?](#103-how-is-a-context-object-created-for-each-request)
- [104: How are request and response getters implemented?](#104-how-are-request-and-response-getters-implemented)
- [105: Why should you avoid blocking the event loop in middleware?](#105-why-should-you-avoid-blocking-the-event-loop-in-middleware)
- [106: When should you stream a response instead of building it in memory?](#106-when-should-you-stream-a-response-instead-of-building-it-in-memory)
- [107: How do you handle backpressure with streams in Koa?](#107-how-do-you-handle-backpressure-with-streams-in-koa)
- [108: How do you handle errors that happen while a stream is sent?](#108-how-do-you-handle-errors-that-happen-while-a-stream-is-sent)
- [109: What does ctx.headerSent or ctx.res.headersSent tell you?](#109-what-does-ctxheadersent-or-ctxresheaderssent-tell-you)
- [110: How do you trust a proxy chain safely?](#110-how-do-you-trust-a-proxy-chain-safely)
- [111: What are the security risks of the ctx.ip value?](#111-what-are-the-security-risks-of-the-ctxip-value)
- [112: How does koa-static protect against path traversal?](#112-how-does-koa-static-protect-against-path-traversal)
- [113: How do you prevent prototype pollution through request bodies?](#113-how-do-you-prevent-prototype-pollution-through-request-bodies)
- [114: How do you compare secrets safely?](#114-how-do-you-compare-secrets-safely)
- [115: How do you run Koa behind a load balancer with several instances?](#115-how-do-you-run-koa-behind-a-load-balancer-with-several-instances)
- [116: What changes when you use WebSockets with several instances?](#116-what-changes-when-you-use-websockets-with-several-instances)
- [117: How do you use AsyncLocalStorage for request context?](#117-how-do-you-use-asynclocalstorage-for-request-context)
- [118: What is the cost of a long middleware chain?](#118-what-is-the-cost-of-a-long-middleware-chain)
- [119: How do you mount a middleware only for some routes in a shared app?](#119-how-do-you-mount-a-middleware-only-for-some-routes-in-a-shared-app)
- [120: How does Koa handle HEAD requests?](#120-how-does-koa-handle-head-requests)
- [121: How do you handle a response with a body and a 204 status?](#121-how-do-you-handle-a-response-with-a-body-and-a-204-status)
- [122: How do you handle an aborted request during a slow database call?](#122-how-do-you-handle-an-aborted-request-during-a-slow-database-call)
- [123: How do you design error classes for an API?](#123-how-do-you-design-error-classes-for-an-api)
- [124: How do you test middleware without HTTP?](#124-how-do-you-test-middleware-without-http)
- [125: What is a good way to support serverless deployment?](#125-what-is-a-good-way-to-support-serverless-deployment)
- [126: When would you pick Koa over Express or Fastify?](#126-when-would-you-pick-koa-over-express-or-fastify)
- [127: Why does Koa not ship with a router or body parser?](#127-why-does-koa-not-ship-with-a-router-or-body-parser)
- [128: How do you structure an app with many middleware that depend on each other?](#128-how-do-you-structure-an-app-with-many-middleware-that-depend-on-each-other)
- [129: How do you handle a slow downstream API without blocking all users?](#129-how-do-you-handle-a-slow-downstream-api-without-blocking-all-users)
- [130: How do you make retries safe in a Koa service?](#130-how-do-you-make-retries-safe-in-a-koa-service)
- [131: What is the risk of putting business logic in middleware?](#131-what-is-the-risk-of-putting-business-logic-in-middleware)
- [132: How do you design a Koa app that can be tested in parallel?](#132-how-do-you-design-a-koa-app-that-can-be-tested-in-parallel)
- [133: What is a memory leak pattern to watch for in Koa apps?](#133-what-is-a-memory-leak-pattern-to-watch-for-in-koa-apps)
- [134: How do you measure the performance of a Koa app?](#134-how-do-you-measure-the-performance-of-a-koa-app)
- [135: What is the event loop lag and why does it matter for Koa?](#135-what-is-the-event-loop-lag-and-why-does-it-matter-for-koa)
- [136: How do you avoid catastrophic regex backtracking in request validation?](#136-how-do-you-avoid-catastrophic-regex-backtracking-in-request-validation)
- [137: How do you prevent header injection through redirects?](#137-how-do-you-prevent-header-injection-through-redirects)
- [138: What is an open redirect, and how do you guard against it in Koa?](#138-what-is-an-open-redirect-and-how-do-you-guard-against-it-in-koa)
- [139: How do you handle large multipart uploads safely?](#139-how-do-you-handle-large-multipart-uploads-safely)
- [140: How do you choose between sessions in cookies and tokens in headers?](#140-how-do-you-choose-between-sessions-in-cookies-and-tokens-in-headers)
- [141: How do you rotate signing keys for signed cookies?](#141-how-do-you-rotate-signing-keys-for-signed-cookies)
- [142: What is the risk of a shared app.context object?](#142-what-is-the-risk-of-a-shared-appcontext-object)
- [143: How does a Koa error handler interact with stream errors after headers are sent?](#143-how-does-a-koa-error-handler-interact-with-stream-errors-after-headers-are-sent)
- [144: How do you add observability to a Koa service?](#144-how-do-you-add-observability-to-a-koa-service)
- [145: How do you find which middleware slowed a request?](#145-how-do-you-find-which-middleware-slowed-a-request)
- [146: How do you handle time zones and dates in API responses?](#146-how-do-you-handle-time-zones-and-dates-in-api-responses)
- [147: How do you run several Koa processes on one machine?](#147-how-do-you-run-several-koa-processes-on-one-machine)
- [148: What would you check before upgrading Koa 2 to Koa 3 in a large app?](#148-what-would-you-check-before-upgrading-koa-2-to-koa-3-in-a-large-app)
- [149: How do you design a rollout for a risky change in a Koa API?](#149-how-do-you-design-a-rollout-for-a-risky-change-in-a-koa-api)
- [150: A Koa API returns 500 errors only under load. How do you find the cause?](#150-a-koa-api-returns-500-errors-only-under-load-how-do-you-find-the-cause)

---

# Easy Questions (1-50)

## 1: What is Koa?

Koa is a minimal web framework for Node.js. It gives you a small core for handling HTTP requests and responses, and it leaves routing, body parsing and other features to separate packages. It was created by the team behind Express and uses async functions for middleware.

## 2: What does Koa do that Express does not?

Koa middleware is written with async and await, so you do not write callback-style code. Koa also does not bundle a router, body parser or static file server. Its context object wraps both the request and the response in one `ctx` value, which keeps the core API smaller than Express.

## 3: How do you install Koa?

You install Koa with npm. Koa 3 needs Node.js 18 or newer.

```bash
npm install koa
```

## 4: What is the smallest possible Koa app?

It creates an app, adds one middleware function, and starts listening on a port.

```javascript
const Koa = require("koa");

const app = new Koa();

app.use(async (ctx) => {
  ctx.body = "Hello, world";
});

app.listen(3000);
```

## 5: What is middleware in Koa?

Middleware is a function that receives the context and a `next` function. It can read the request, change the response, call `await next()` to pass control to the next middleware, and do work after the downstream middleware finishes. Every Koa app is a stack of these functions.

## 6: What does the ctx object represent?

The `ctx` object is the context for a single request. It holds the request and response as `ctx.request` and `ctx.response`, and it has shortcuts for common fields, such as `ctx.method`, `ctx.path`, `ctx.body` and `ctx.status`. A new context is created for each request.

## 7: What is the difference between ctx.request and ctx.req?

`ctx.request` is the Koa wrapper around the request. It has helpers such as `ctx.request.query` and `ctx.request.body`. `ctx.req` is the raw Node.js `IncomingMessage` object. Use `ctx.request` for most work and `ctx.req` only when you need the low-level Node API.

## 8: How do you set the response body in Koa?

You assign a value to `ctx.body`. Koa picks the content type from the value. A string becomes `text/plain` or `text/html`, an object becomes JSON, and a stream or Buffer is sent as binary data.

```javascript
app.use(async (ctx) => {
  ctx.body = { ok: true };
});
```

## 9: What status code does Koa send by default?

If you do not set a status, Koa sends 404 when you never assign a body. Once you assign `ctx.body`, the default becomes 200. You can always set the status yourself with `ctx.status`.

## 10: How do you set the HTTP status code?

Assign a number to `ctx.status`. Koa also sets the matching status text.

```javascript
app.use(async (ctx) => {
  ctx.status = 201;
  ctx.body = { created: true };
});
```

## 11: How do you read a query string value?

Use `ctx.query` for a parsed object of query parameters, or `ctx.request.query`. For repeated keys or more detailed parsing, read `ctx.querystring` or `ctx.search`.

```javascript
app.use(async (ctx) => {
  const page = ctx.query.page || "1";
  ctx.body = { page };
});
```

## 12: How do you read request headers?

Use `ctx.get('Header-Name')`, which is not case sensitive. You can also read `ctx.headers`, which is the raw header object from Node.

```javascript
app.use(async (ctx) => {
  const agent = ctx.get("User-Agent");
  ctx.body = `You are using: ${agent}`;
});
```

## 13: How do you set a response header?

Use `ctx.set(name, value)`. You can pass an object to set several headers at once.

```javascript
ctx.set("Cache-Control", "no-store");
ctx.set({ "X-Request-Id": "42", "X-Powered-By": "Koa" });
```

## 14: What is ctx.path and ctx.method?

`ctx.path` is the path part of the URL, such as `/users/12`. `ctx.method` is the HTTP method, such as `GET` or `POST`. Both are shortcuts to the matching properties on `ctx.request`.

## 15: How do you send a redirect?

Use `ctx.redirect(url)`. It sets the `Location` header and the status to 302 by default. You can set a different status before calling it.

```javascript
app.use(async (ctx) => {
  if (ctx.path === "/old") {
    ctx.status = 301;
    ctx.redirect("/new");
  }
});
```

## 16: How do you install and use @koa/router?

Koa has no built-in router, so you add `@koa/router`. You create a router, define routes on it, and then mount `router.routes()` and `router.allowedMethods()` on the app.

```javascript
const Router = require("@koa/router");

const router = new Router();

router.get("/", async (ctx) => {
  ctx.body = "Home";
});

app.use(router.routes()).use(router.allowedMethods());
```

## 17: What does router.allowedMethods do?

It answers requests with a 405 status when the path exists but the method does not match, and it answers `OPTIONS` requests with the allowed methods. Without it, unmatched methods fall through to the default 404.

## 18: How do you read route parameters?

With `@koa/router`, named segments such as `:id` appear in `ctx.params`.

```javascript
router.get("/users/:id", async (ctx) => {
  ctx.body = { id: ctx.params.id };
});
```

## 19: How do you throw an HTTP error in Koa?

Use `ctx.throw(status, message)`. It throws an error that carries the status code, and Koa's default error handler sends that status to the client.

```javascript
app.use(async (ctx) => {
  ctx.throw(404, "User not found");
});
```

## 20: What does ctx.assert do?

`ctx.assert(value, status, message)` throws an HTTP error when the value is falsy. It works like Node's `assert` but sends an HTTP status.

```javascript
app.use(async (ctx) => {
  ctx.assert(ctx.query.token, 401, "Missing token");
  ctx.body = "Welcome";
});
```

## 21: How does Koa handle errors by default?

If a middleware throws, Koa catches the error and sends a response. It uses the error's `status` or `statusCode` if present, and otherwise sends 500. For 500 errors, the default body is the generic text "Internal Server Error", so the real message stays on the server.

## 22: How do you write a custom error handler?

Use a try and catch block in a top-level middleware. This is the most common pattern because it lets you shape the response yourself.

```javascript
app.use(async (ctx, next) => {
  try {
    await next();
  } catch (err) {
    ctx.status = err.status || 500;
    ctx.body = { error: err.expose ? err.message : "Server error" };
    ctx.app.emit("error", err, ctx);
  }
});
```

## 23: What is the error event on the app?

When an error reaches the top of the middleware stack, Koa emits an `error` event on the app. You listen for it to log errors. The default handler writes to standard error unless `app.silent` is true.

```javascript
app.on("error", (err, ctx) => {
  console.error("Request failed", err.message);
});
```

## 24: What does the expose property on an error mean?

`err.expose` tells Koa whether it is safe to send the error message to the client. Errors created with `ctx.throw` for 4xx codes set `expose` to true. Errors for 5xx codes do not, so Koa hides their messages.

## 25: What is the next function used for?

`next` passes control to the next middleware in the stack. You must `await` it. Code after `await next()` runs after all downstream middleware has finished, which makes it useful for timing and logging.

```javascript
app.use(async (ctx, next) => {
  const start = Date.now();
  await next();
  ctx.set("X-Response-Time", `${Date.now() - start}ms`);
});
```

## 26: What happens if you forget to await next?

The downstream middleware may still be running when the response is sent, so the body can be missing or errors can go unhandled. Always write `await next()` in middleware that calls it.

## 27: What is the order of middleware?

Middleware runs in the order you add it with `app.use`. Each one runs until it calls `await next()`, then the next one runs. When the chain unwinds, the code after each `await next()` runs in reverse order. This is called the onion model.

## 28: How do you read a JSON request body?

Koa does not parse bodies by itself. You add `@koa/bodyparser`, and then you read `ctx.request.body`.

```javascript
const bodyParser = require("@koa/bodyparser");

app.use(bodyParser());

app.use(async (ctx) => {
  if (ctx.method === "POST") {
    ctx.body = { received: ctx.request.body };
  }
});
```

## 29: What does ctx.request.body contain before a body parser runs?

It is undefined. Koa does not set it for you. Only a body parser or your own code fills in `ctx.request.body`.

## 30: How do you set a cookie?

Use `ctx.cookies.set(name, value, options)`. Koa's cookie helper sets `httpOnly` to true by default, which keeps the cookie away from client scripts.

```javascript
ctx.cookies.set("session", "abc123", {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
  maxAge: 24 * 60 * 60 * 1000,
});
```

## 31: How do you read a cookie?

Use `ctx.cookies.get(name)`. It returns the value or undefined.

## 32: How do you delete a cookie?

Call `ctx.cookies.set(name, null)`. Koa sends an expired cookie that removes the value from the browser.

## 33: What does ctx.state do?

`ctx.state` is an object that you use to share data between middleware for one request. Authentication middleware might set `ctx.state.user`, and a later route handler can read it. It is the Koa convention for request-scoped data.

## 34: What is app.context used for?

`app.context` is the prototype for every `ctx` object. You can add shared helpers to it, such as a logger or a database helper, so every middleware can use them.

```javascript
app.context.logger = console;

app.use(async (ctx) => {
  ctx.logger.log("handling request");
  ctx.body = "ok";
});
```

## 35: How do you send a file as a download?

Use `ctx.attachment(filename)` to set the `Content-Disposition` header, then assign a stream to `ctx.body`.

```javascript
const fs = require("node:fs");

app.use(async (ctx) => {
  ctx.attachment("report.pdf");
  ctx.type = "application/pdf";
  ctx.body = fs.createReadStream("./files/report.pdf");
});
```

## 36: How do you send a stream as a response?

Assign a Node.js readable stream to `ctx.body`. Koa pipes it to the response and handles the end of the stream and errors for you.

## 37: What does ctx.type do?

It sets the `Content-Type` header. You can pass a full MIME type such as `application/json` or a short extension such as `html`.

```javascript
ctx.type = "html";
ctx.body = "<h1>Hi</h1>";
```

## 38: How do you get the client IP address?

Use `ctx.ip`. If your app runs behind a proxy, set `app.proxy = true` so Koa reads the address from `X-Forwarded-For`. Only do this when a trusted proxy sits in front of the app.

## 39: What is the difference between ctx.ip and ctx.ips?

`ctx.ip` is the client address that Koa chose. `ctx.ips` is the list of addresses from `X-Forwarded-For`, when proxy trust is on. It is empty when the request did not go through a proxy.

## 40: How do you read the request protocol?

Use `ctx.protocol`, which is `http` or `https`. With `app.proxy` enabled, Koa reads `X-Forwarded-Proto`. `ctx.secure` is a shortcut that is true when the protocol is `https`.

## 41: How do you start an HTTP server with Koa?

Call `app.listen(port)`. It creates a Node.js HTTP server with `app.callback()` and starts listening. It returns the server object, so you can close it later.

```javascript
const server = app.listen(3000, () => {
  console.log("Listening on port 3000");
});
```

## 42: What does app.callback return?

It returns a request handler function with the signature `(req, res)`. You pass it to `http.createServer` or to another server, such as an HTTPS server or a serverless adapter.

```javascript
const http = require("node:http");

http.createServer(app.callback()).listen(3000);
```

## 43: How do you set the environment for a Koa app?

Koa reads `app.env`, which defaults to the `NODE_ENV` variable or `development`. You can use it to turn on extra logging or stricter errors in production.

## 44: What is app.proxy?

It is a setting that tells Koa to trust the `X-Forwarded-*` headers from a reverse proxy. You turn it on when the app sits behind Nginx, a load balancer or a similar proxy, so `ctx.ip` and `ctx.protocol` show the real client values.

## 45: How do you serve static files?

Use the `koa-static` package. It serves files from a directory for matching paths and falls through to the next middleware when no file exists.

```javascript
const serve = require("koa-static");

app.use(serve("./public"));
```

## 46: What does ctx.respond do?

`ctx.respond` is a flag. When you set it to false, Koa does not write the response for you after the middleware finishes. Use it when you write directly to `ctx.res`, for example when you stream Server-Sent Events by hand.

## 47: How do you check the request content type?

Use `ctx.request.is(types)`. It returns the matching type or false. For example, `ctx.request.is('json')` checks whether the body is JSON.

## 48: What does ctx.accepts do?

It checks the `Accept` header and returns the best match from a list of types you support. If nothing matches, it returns false, and you can respond with 406.

```javascript
app.use(async (ctx) => {
  if (ctx.accepts("json")) {
    ctx.body = { ok: true };
  } else {
    ctx.status = 406;
  }
});
```

## 49: Does Koa support WebSockets?

Not in the core package. Koa handles HTTP requests, and WebSocket upgrades happen on the Node.js server. People usually add a library such as `ws` and attach it to the server returned by `app.listen`, so the upgrade request is handled outside the Koa middleware stack.

## 50: Where should you put a JSON error response for unknown routes?

Add a catch-all middleware after your routes. It runs when no earlier middleware sent a body, so you can set a 404 response with a JSON message.

```javascript
app.use(async (ctx) => {
  ctx.status = 404;
  ctx.body = { error: "Not found" };
});
```

# Moderate Questions (51-100)

## 51: What changed in Koa 3 compared with Koa 2?

Koa 3 requires Node.js 18 or newer and drops support for generator functions, so all middleware must be async functions. It also changes a few helpers, such as the redirect to referrer behavior and the error helpers that use http-errors v2. If you are upgrading, read the migration guide in the koajs/koa repository first.

## 52: How do you migrate an old generator middleware to Koa 3?

You change `function* (next)` to `async function (ctx, next)`, replace each `yield` with `await`, and move the context from the `this` binding to the first argument. Middleware that used `yield next` becomes `await next()`.

```javascript
// Old generator style, not supported in Koa 3
app.use(function* (next) {
  yield next;
});

// Koa 3 style
app.use(async (ctx, next) => {
  await next();
});
```

## 53: How do you group routes with a common prefix?

Create a router with a `prefix` option. Every route on that router starts with the prefix.

```javascript
const Router = require("@koa/router");

const api = new Router({ prefix: "/api/v1" });

api.get("/users", async (ctx) => {
  ctx.body = [];
});

app.use(api.routes()).use(api.allowedMethods());
```

## 54: How do you nest routers in @koa/router?

You call `router.use(childRouter.routes())` to attach a child router to a parent. The child routes combine with the parent prefix, so you can build a tree of routers for each feature.

## 55: How do you limit the size of a JSON body?

Pass a limit to the body parser. It rejects bodies over the limit with a 413 error.

```javascript
const bodyParser = require("@koa/bodyparser");

app.use(bodyParser({ jsonLimit: "1mb", formLimit: "100kb" }));
```

## 56: How do you validate request data in Koa?

Write a small middleware that checks the request with a schema library such as Zod or Joi. On failure, it throws `ctx.throw(400, ...)` or sends a 422 response with the error details. Keeping validation in middleware lets route handlers assume the data is clean.

```javascript
const { z } = require("zod");

const createUser = z.object({ name: z.string().min(1) });

function validate(schema) {
  return async (ctx, next) => {
    const result = schema.safeParse(ctx.request.body);
    if (!result.success) {
      ctx.throw(400, "Invalid input");
    }
    ctx.state.input = result.data;
    await next();
  };
}
```

## 57: How do you enable CORS in Koa?

Use the `@koa/cors` package. Place it before your routes so that preflight `OPTIONS` requests get answered.

```javascript
const cors = require("@koa/cors");

app.use(cors({ origin: "https://app.example.com", credentials: true }));
```

## 58: Why does middleware order matter for CORS?

A CORS middleware only adds headers when it runs. If it sits after a route that already sent a response, the browser sees a response without the CORS headers. Put it near the top of the stack, before routes and auth checks that might return early.

## 59: How do you handle file uploads?

Use a multipart parser such as `@koa/multer`, which wraps the multer library for Koa. The middleware stores files on disk or in memory and sets the file data on the request, so your route can read it after the middleware runs.

## 60: How do you handle the request timeout?

Koa does not set a request timeout by itself. You can set `server.timeout` on the server returned by `app.listen`, or write a middleware that races the downstream work against a timer and throws a 503 or 408 when the timer wins. Clear the timer after `await next()` returns.

## 61: How do you add a request ID for logging?

Write a middleware that reads an incoming `X-Request-Id` header or creates a new one with `crypto.randomUUID()`. Store it in `ctx.state` and send it back in a response header. Logs can then include the same ID.

```javascript
const { randomUUID } = require("node:crypto");

app.use(async (ctx, next) => {
  ctx.state.requestId = ctx.get("X-Request-Id") || randomUUID();
  ctx.set("X-Request-Id", ctx.state.requestId);
  await next();
});
```

## 62: How do you log every request with timing?

Write a middleware that records the start time, calls `await next()`, and logs the method, path, status and duration after the response is ready. Use `ctx.status` after `next` returns, because the downstream code has set it by then.

## 63: How do you use sessions in Koa?

Use a session middleware such as `koa-session`. It stores session data in a cookie or in a store you choose, and it exposes `ctx.session`. You need `app.keys` set for signed cookies, and the middleware should be placed before routes that read the session.

```javascript
const session = require("koa-session");

app.keys = ["replace-with-a-long-random-secret"];
app.use(session({ maxAge: 86400000 }, app));
```

## 64: Why should you set app.keys?

Koa uses `app.keys` to sign cookies. A signed cookie includes a hash, so the server can detect tampering. You should load the keys from an environment variable or a secret store, and rotate them when needed.

## 65: How do you protect routes with JWT authentication?

Write an auth middleware that reads the `Authorization` header, verifies the token with a library such as `jsonwebtoken`, and stores the payload in `ctx.state.user`. Throw 401 when the token is missing or invalid. Mount it only on the routes that need protection, so public routes stay open.

```javascript
const jwt = require("jsonwebtoken");

async function requireAuth(ctx, next) {
  const header = ctx.get("Authorization");
  const token = header.startsWith("Bearer ") ? header.slice(7) : null;
  if (!token) ctx.throw(401, "Missing token");
  try {
    ctx.state.user = jwt.verify(token, process.env.JWT_SECRET);
  } catch {
    ctx.throw(401, "Invalid token");
  }
  await next();
}
```

## 66: How do you mount a route that needs auth but not others?

Pass the auth middleware to a specific route or to a router that holds only protected routes. In @koa/router you can pass several middleware functions to a route, and they run in the order given.

```javascript
router.get("/profile", requireAuth, async (ctx) => {
  ctx.body = ctx.state.user;
});
```

## 67: How do you apply rate limiting?

Use a rate limiting middleware, or write one with a counter keyed by IP address and a time window. Store the counters in Redis when several app instances share the limit. Return 429 with a `Retry-After` header when the limit is reached.

## 68: How do you compress responses?

Use a compression middleware such as `@koa/compress`. It checks the `Accept-Encoding` header and compresses text responses above a size threshold. Put it before routes so it can wrap the response body.

## 69: How do you handle errors in one place for an API?

Add a top-level error middleware that catches errors, sets the status, and writes a consistent JSON shape. Every route then throws errors instead of writing its own error responses. This keeps error formats the same across the API.

## 70: What is the difference between ctx.throw and throwing a plain Error?

`ctx.throw` creates an HTTP error with a status code and an `expose` flag. A plain `Error` has no status, so Koa sends 500. Use `ctx.throw` for errors that the client should see as 4xx, and plain errors for bugs.

## 71: How do you mount a separate Koa app inside another?

Use `koa-mount`. It runs a sub-app only when the request path starts with the given prefix, and it strips the prefix from `ctx.path` while the sub-app runs.

```javascript
const mount = require("koa-mount");

app.use(mount("/admin", adminApp));
```

## 72: How do you use environment-specific configuration?

Load values from `process.env`, often with a loader such as `dotenv` in development. Read them once at startup, check that required values exist, and pass them to middleware as options. Avoid reading environment variables inside every request.

## 73: How do you read a form submitted as URL encoded data?

The same body parser handles it. `@koa/bodyparser` parses `application/x-www-form-urlencoded` into `ctx.request.body` along with JSON. The `formLimit` option controls its size.

## 74: How do you respond with a 304 Not Modified?

Set an `ETag` or `Last-Modified` header on the response, then check `ctx.fresh`, which compares those values with the request headers. If the content is fresh, set `ctx.status = 304` and leave the body empty. Koa also has `ctx.etag` and `ctx.lastModified` setters that write those headers for you.

```javascript
app.use(async (ctx) => {
  ctx.body = "stable content";
  ctx.etag = "v1";
  if (ctx.fresh) ctx.status = 304;
});
```

## 75: How do you set caching headers?

Use `ctx.set('Cache-Control', ...)` with a value that fits the route. Static assets with hashed file names can use a long `max-age`, while API responses for private data should use `no-store` or `private`.

## 76: How do you test a Koa app without starting a port?

Pass `app.callback()` to a library such as `supertest`. It creates a temporary server for each request and gives you an HTTP client for assertions. You can also use Node's built-in `node:test` runner with `supertest`.

```javascript
const request = require("supertest");

const res = await request(app.callback()).get("/").expect(200);
console.log(res.text);
```

## 77: How do you run database work per request?

Acquire a connection or client in middleware, store it in `ctx.state`, and release it in a `finally` block after `await next()`. This makes sure the connection goes back to the pool even when a route throws.

```javascript
app.use(async (ctx, next) => {
  ctx.state.db = await pool.connect();
  try {
    await next();
  } finally {
    ctx.state.db.release();
  }
});
```

## 78: How do you send Server-Sent Events?

Set the content type to `text/event-stream`, turn off caching, and keep the connection open. Set `ctx.respond = false` when you write to `ctx.res` yourself, and use `ctx.req.on('close')` to stop sending when the client leaves.

```javascript
app.use(async (ctx) => {
  ctx.set({ "Content-Type": "text/event-stream", "Cache-Control": "no-cache" });
  ctx.respond = false;
  const timer = setInterval(() => ctx.res.write("data: ping\n\n"), 1000);
  ctx.res.on("close", () => clearInterval(timer));
});
```

## 79: How do you detect that a client disconnected?

Listen for the `close` event on `ctx.res` and check whether `ctx.res.writableFinished` is false. Koa does not cancel your async code when the client leaves, so you must stop the work yourself.

## 80: What does ctx.state differ from ctx.app.context?

`ctx.state` holds data for one request. `app.context` is shared by all requests and is the prototype of every `ctx`. Put request data in `ctx.state` and reusable helpers in `app.context`.

## 81: How do you extend ctx.request or ctx.response?

Add properties to `app.request` or `app.response`. Koa uses these objects as prototypes, so the new getters appear on every request or response.

```javascript
app.response.sendError = function (status, message) {
  this.status = status;
  this.body = { error: message };
};

app.use(async (ctx) => {
  ctx.response.sendError(409, "Conflict");
});
```

## 82: What does koa-mount do with the path?

It removes the mount prefix from the path while the mounted app handles the request, and it restores the original path afterward. Inside the sub-app, `ctx.path` shows the path after the prefix.

## 83: How do you return a 204 No Content response?

Set `ctx.status = 204` and do not assign a body. Koa does not send a body for 204 responses.

## 84: How do you handle a file not found in a static route?

`koa-static` calls `next()` when no file matches, so your routes can still run. Put the static middleware before routes that should not catch file paths, and add a 404 handler at the end.

## 85: How do you return a stream and set the length?

Set the `Content-Length` header yourself when you know the size, then assign the stream to `ctx.body`. This lets clients show progress and avoids chunked encoding.

```javascript
const fs = require("node:fs");

app.use(async (ctx) => {
  const { size } = fs.statSync("./video.mp4");
  ctx.type = "video/mp4";
  ctx.set("Content-Length", String(size));
  ctx.body = fs.createReadStream("./video.mp4");
});
```

## 86: What does ctx.redirect('back') do, and why does it matter?

In Koa 2 you could pass the string `'back'` to `ctx.redirect`, and Koa sent the client to the `Referer` header. Koa 3 replaces that form with `ctx.back(fallback)`, which redirects to the referrer and uses the fallback URL when the header is missing. Pass a real URL to `ctx.redirect` in new code.

## 87: How do you handle CSRF protection?

Use a CSRF middleware that stores a token in the session and checks it on unsafe methods such as POST, PUT and DELETE. The `sameSite` cookie setting also reduces the risk. Skip checks for API calls that use token auth in the `Authorization` header, since those are not sent automatically by the browser.

## 88: How do you set security headers?

Use a helper such as `koa-helmet`. It sets headers like `Content-Security-Policy`, `X-Content-Type-Options` and `Strict-Transport-Security` in one middleware call.

## 89: How do you limit the number of requests in parallel?

Write a semaphore or use a queue library. Koa accepts many concurrent requests by default, so a slow database call can pile up work. A limit keeps the event loop and the database healthy under load.

## 90: How do you run code after the response is sent?

Koa sends the response when the outer middleware returns. For work that does not need to block the response, start it without awaiting, and catch its errors so they do not crash the process. For durable work, push it to a queue.

## 91: What is the best place for CORS and security headers relative to logging?

Put logging first so it sees every request, including those rejected by later checks. Put CORS and security headers early so they apply to error responses too. Body parsing and auth come after those.

## 92: How do you parse a query array in Koa?

Koa's `ctx.query` returns the last value for a repeated key. For arrays, use `ctx.querystring` with `URLSearchParams`, or use `ctx.request.query` with a helper that reads all values.

```javascript
app.use(async (ctx) => {
  const params = new URLSearchParams(ctx.querystring);
  ctx.body = { ids: params.getAll("id") };
});
```

## 93: How do you return a paginated response?

Read `page` and `limit` from the query, clamp them to safe values, then return the items together with the total count and links. Validate the numbers with a schema so a bad value returns 400 rather than a database error.

## 94: How do you use dependency injection in Koa?

Koa has no built-in container. Create services at startup, then attach them to `app.context` or pass them into middleware factories. A factory function such as `makeHandler(db)` returns middleware with the dependency captured, which is easy to test.

## 95: How do you write a middleware factory?

Write a function that takes options and returns an async middleware. This lets you configure the middleware per route or per app.

```javascript
function timeout(ms) {
  return async (ctx, next) => {
    ctx.set("X-Timeout", String(ms));
    await next();
  };
}

app.use(timeout(5000));
```

## 96: How do you shut down a Koa server gracefully?

Stop accepting new connections with `server.close()`, wait for in-flight requests to finish, and then close database pools. On Node 18.2 or newer, `server.closeIdleConnections()` and `server.closeAllConnections()` help close keep-alive sockets during shutdown.

```javascript
const server = app.listen(3000);

process.on("SIGTERM", () => {
  server.close(() => process.exit(0));
  server.closeIdleConnections();
});
```

## 97: How do you handle uncaught exceptions in a Koa process?

Koa catches errors inside middleware, but errors in timers or event callbacks are not in the middleware chain. Log them in `process.on('uncaughtException')` and exit, because the process may be in a bad state. Use a process manager to restart it.

## 98: How do you send a 500 error without leaking details?

Throw a plain error, or use `ctx.throw(500)` without a message. Koa hides the message of any error that is not marked `expose`, so the client only sees the generic status text. Log the full error on the server through `app.on('error')`.

## 99: What is the role of the app error event for logging?

Koa emits `error` on the app for every error that reaches the top, including those that you handle yourself with `ctx.app.emit`. A single listener gives you one place to send errors to a logging service.

## 100: How do you structure a medium sized Koa project?

Keep the app setup in one file that adds global middleware, and put routes in feature folders with their own routers. Put services, such as database access and third-party clients, in their own modules. Test middleware and services separately from the HTTP layer, and load config once at startup.

# Advanced Questions (101-150)

## 101: How does Koa's middleware stack work internally?

Koa uses `koa-compose` to turn the array of middleware into one function. Each middleware gets a `dispatch(i)` function that calls the middleware at index `i` and gives it a `next` that calls `dispatch(i + 1)`. The stack returns a promise, so the response waits until the whole chain settles.

## 102: What happens if a middleware calls next twice?

`koa-compose` detects it and rejects with the error "next() called multiple times". The second call does not run the downstream stack again, which prevents duplicate writes and double responses. Test middleware that uses retries or conditional `next` calls to make sure it calls `next` only once.

## 103: How is a context object created for each request?

`app.callback()` creates `ctx` per request with `Object.create(this.context)`. The new object uses the shared app context as its prototype and gets its own `request`, `response`, `req`, `res`, `state` and `app` fields. This keeps per-request data separate while still sharing helpers.

## 104: How are request and response getters implemented?

The `request` and `response` objects are plain objects whose prototypes are Koa's own objects. Koa defines getters such as `ctx.path` and `ctx.method` that forward to `this.req` or `this.request`. Because of this, adding a property to `app.request` shows up on every context created after that point.

## 105: Why should you avoid blocking the event loop in middleware?

Node runs all requests on one thread. A synchronous loop, such as a large `JSON.parse` or a crypto hash with the sync API, stops every other request until it finishes. Use async APIs, stream large data, and move CPU heavy work to worker threads.

## 106: When should you stream a response instead of building it in memory?

Stream when the output is large or grows over time, such as exports, logs or video. Streams let Koa send the first bytes early and keep memory use flat. Build small JSON responses in memory because they are simpler and easier to test.

## 107: How do you handle backpressure with streams in Koa?

Assign a stream to `ctx.body` and let Node pipe it. When the client reads slowly, the stream pauses and the source stops reading. If you write to `ctx.res` by hand, check the return value of `write` and wait for the `drain` event before you write more.

## 108: How do you handle errors that happen while a stream is sent?

Once headers are sent, Koa cannot change the status or the headers. An error from the stream must end the response or destroy the socket. Use `stream.pipeline` or attach an `error` listener to the source so the error is logged and the stream is closed.

## 109: What does ctx.headerSent or ctx.res.headersSent tell you?

It tells you whether the status line and headers already went out. Check it in an error handler before you set the status or body. If it is true, you can only end the response or let the connection close.

## 110: How do you trust a proxy chain safely?

Set `app.proxy = true` only when every hop in front of the app is trusted. For a known proxy list, pass a function to `app.proxy`, for example one that returns true only for your load balancer's address. Otherwise a client can send a forged `X-Forwarded-For` header and bypass IP based rate limits.

## 111: What are the security risks of the ctx.ip value?

Without proxy trust, `ctx.ip` is the socket address, which is safe. With proxy trust, a client that reaches the app without passing the proxy can fake the IP. Use the setting only with a locked down network, and never use `ctx.ip` as the only factor for authorization.

## 112: How does koa-static protect against path traversal?

The package resolves the requested path against the root directory and rejects paths that go outside it, such as `../` sequences. You still should not serve a whole project folder, because files like `.env` or source code may be inside it. Serve a dedicated `public` folder and set `hidden: false` so dotfiles stay private.

## 113: How do you prevent prototype pollution through request bodies?

Parse bodies with a library that ignores `__proto__` and `constructor` keys, and validate the shape of the object with a schema. Do not copy untrusted objects into other objects with a naive merge. Keep these checks in one shared validation middleware.

## 114: How do you compare secrets safely?

Use `crypto.timingSafeEqual` on equal length buffers when you compare tokens or signatures. A normal `===` check stops at the first different byte, which can leak timing information. Hash both values first when lengths may differ.

```javascript
const { timingSafeEqual, createHash } = require("node:crypto");

function safeEqual(a, b) {
  const x = createHash("sha256").update(a).digest();
  const y = createHash("sha256").update(b).digest();
  return timingSafeEqual(x, y);
}
```

## 115: How do you run Koa behind a load balancer with several instances?

Keep the app stateless. Store sessions in Redis or in signed cookies, put uploads in object storage, and keep rate limit counters in a shared store. Then any instance can handle any request, and you can scale out by adding instances.

## 116: What changes when you use WebSockets with several instances?

A WebSocket connection stays on one instance, so messages sent to a user must reach the instance that holds the socket. Use a pub/sub system such as Redis to fan out messages, or use sticky sessions at the load balancer if you accept the trade-offs.

## 117: How do you use AsyncLocalStorage for request context?

Wrap the `next` call in `AsyncLocalStorage.run` with a store, usually a request ID and a logger. Code deep inside services can read the store without passing `ctx` through every function. This is useful for logs but adds a small overhead, so keep the store small.

```javascript
const { AsyncLocalStorage } = require("node:async_hooks");

const als = new AsyncLocalStorage();

app.use(async (ctx, next) => {
  await als.run({ requestId: ctx.get("X-Request-Id") || "none" }, next);
});
```

## 118: What is the cost of a long middleware chain?

Each middleware adds a function call and possibly an extra promise, and that cost adds up for each request. The bigger cost is usually the work each middleware does, such as parsing bodies you do not need. Mount heavy middleware only on routes that use it.

## 119: How do you mount a middleware only for some routes in a shared app?

Use a router with its own middleware, or check `ctx.path` at the start of the middleware and call `await next()` for other paths. Routers keep the decision in the route tree, which is easier to read and test.

## 120: How does Koa handle HEAD requests?

Koa treats a HEAD request like a GET request, but it sends no body. It sets the headers that a GET would set, including `Content-Length`, when it can compute them. Your route code runs the same way for HEAD and GET.

## 121: How do you handle a response with a body and a 204 status?

A 204 response has no body by definition, so Koa drops any body you assign when the status is 204. Do not rely on a body being sent with 204. If you need data, use 200.

## 122: How do you handle an aborted request during a slow database call?

Pass an `AbortSignal` into the database call. Create the controller when the request starts and call `abort()` on the `close` event of `ctx.res`, but only if the response has not finished. This frees the database connection early. Listen on `ctx.res` rather than `ctx.req`, because Node can emit `close` on the request once its body is read.

```javascript
app.use(async (ctx, next) => {
  const controller = new AbortController();
  ctx.res.on("close", () => {
    if (!ctx.res.writableFinished) controller.abort();
  });
  ctx.state.signal = controller.signal;
  await next();
});
```

## 123: How do you design error classes for an API?

Create an error class with a status, a machine readable code and a message, and set `expose` to true for client errors. Throw it from services and let one top-level middleware map it to the JSON response. This keeps HTTP details out of the business code.

## 124: How do you test middleware without HTTP?

Call the middleware function with a fake `ctx` object and a `next` function that records calls. This tests the logic quickly. Use `supertest` with `app.callback()` for the full stack, and keep a few end to end tests for the real wiring.

## 125: What is a good way to support serverless deployment?

Export `app.callback()` through an adapter for your platform, such as an AWS Lambda adapter that converts the event into a Node request and response. Keep cold start small by loading config and clients lazily, and avoid long streams that the platform may cut off.

## 126: When would you pick Koa over Express or Fastify?

Pick Koa when you want a small core with async middleware and a clean context object, and you are happy to choose each package yourself. Express suits teams that want a large set of older middleware and examples. Fastify suits APIs that need schema based validation and very high throughput out of the box. Base the choice on team skills and the packages you need.

## 127: Why does Koa not ship with a router or body parser?

Keeping the core small lets each project choose the router and parsers it needs, and it avoids forcing old designs on new code. The trade-off is more setup and more packages to audit. Teams that want a full stack framework often pick NestJS or a similar layer on top.

## 128: How do you structure an app with many middleware that depend on each other?

Order them from outer to inner: logging and request IDs, error handling, security headers, CORS, body parsing, auth, then routes. Write each dependency as a clear rule, for example "auth needs the session", and check the order in tests. A short comment at the top of the app file helps future readers.

## 129: How do you handle a slow downstream API without blocking all users?

Set a timeout on the outgoing request, using an `AbortSignal.timeout` value or the client's own timeout option. Return a clear 504 when the timeout fires. Add a circuit breaker so repeated failures stop calls for a short time, which protects the app and the downstream service.

## 130: How do you make retries safe in a Koa service?

Only retry idempotent calls, such as GET or PUT with the same body. For POST, send an idempotency key so the downstream service can detect duplicates. Use exponential backoff with jitter, and set a maximum number of attempts.

## 131: What is the risk of putting business logic in middleware?

Middleware runs for many routes, so logic placed there is hard to find and easy to run twice or in the wrong order. Use middleware for cross cutting concerns, such as auth, logging and parsing. Keep business rules in services that route handlers call.

## 132: How do you design a Koa app that can be tested in parallel?

Avoid module level state that changes during requests, and create the app with a factory function that takes its dependencies. Tests can then build an app with fake services and run it on its own port or with `app.callback()`. This also avoids shared singletons between tests.

## 133: What is a memory leak pattern to watch for in Koa apps?

Adding listeners to long lived objects on every request, such as `process.on` or a shared event emitter, grows memory over time. Store per request work in `ctx.state` and clean up listeners on the `close` event of `ctx.res`. Heap snapshots and `--inspect` help find the cause.

## 134: How do you measure the performance of a Koa app?

Use a load tool such as `autocannon` or `k6` against a staging build with real data sizes. Watch the event loop delay with `perf_hooks.monitorEventLoopDelay`, and track p95 and p99 latency rather than averages. Change one thing at a time so you can see the effect of each change.

## 135: What is the event loop lag and why does it matter for Koa?

Event loop lag is the delay between when a timer should fire and when it does. High lag means the thread is busy with sync work, and every request waits. Koa does not add lag itself, so high lag points to your code, a large JSON call or a heavy regex.

## 136: How do you avoid catastrophic regex backtracking in request validation?

Avoid nested quantifiers such as `(a+)+` on user input, and keep input length limits in place before you run a regex. Use simple patterns or a validation library that does not backtrack in the same way. Test regex with long inputs in your test suite.

## 137: How do you prevent header injection through redirects?

Koa sets the `Location` header from the URL you pass to `ctx.redirect`. Do not pass raw user input to it. Build the target from an allow list, or accept only relative paths that start with a single slash, so attackers cannot send users to another domain.

## 138: What is an open redirect, and how do you guard against it in Koa?

An open redirect happens when a `returnTo` parameter sends users to any site after login, which phishers use. Check that the value is a path on your site, for example with `new URL(value, 'https://example.com')` and a host comparison. Reject anything else.

## 139: How do you handle large multipart uploads safely?

Set size limits per file and per request, stream uploads to disk or object storage, and reject file types you do not allow. Scan files if your use case needs it. Never trust the file name from the client, and generate your own storage name.

## 140: How do you choose between sessions in cookies and tokens in headers?

Cookie sessions are simple for browser apps and can be revoked on the server. Token headers suit mobile and API clients, but tokens are harder to revoke before they expire. Use short expiry times and refresh tokens with either method, and set cookies with `httpOnly`, `secure` and `sameSite`.

## 141: How do you rotate signing keys for signed cookies?

Koa accepts an array in `app.keys`. The first key signs new cookies, and older keys still verify existing cookies. Put the new key at the front, deploy, and remove the old key after the session lifetime passes.

## 142: What is the risk of a shared app.context object?

Every request sees the same `app.context` values, so storing per request data there leaks it between users. Put request data in `ctx.state` and keep `app.context` for read only helpers. Treat any mutable object placed there as global state.

## 143: How does a Koa error handler interact with stream errors after headers are sent?

Koa cannot send a new error response once headers have gone out. It emits the error on the app, and the response stays as it is, so the client may see a broken or truncated body. Your error handler should check `ctx.headerSent` and close the stream rather than try to set a status.

## 144: How do you add observability to a Koa service?

Add a middleware that records request count, status code and duration, and export them to Prometheus or OpenTelemetry. Create a span per request with the trace ID from incoming headers, and pass the trace context to outgoing calls. Keep the label set small so metric cardinality stays low.

## 145: How do you find which middleware slowed a request?

Time each middleware with a small wrapper that records the duration around `await next()` in development mode. Log the slow ones with their name. For production, use tracing spans per middleware with a sampling rate so the overhead stays low.

## 146: How do you handle time zones and dates in API responses?

Store and send dates in UTC as ISO 8601 strings, and let the client convert them to local time. Do not format dates on the server using the host's local time zone, because the server may run in a different region from its users.

## 147: How do you run several Koa processes on one machine?

Use the Node cluster module or a process manager such as PM2 in cluster mode. Each process runs its own copy of the app. Keep state out of process memory, and use a shared store for sessions and caches.

## 148: What would you check before upgrading Koa 2 to Koa 3 in a large app?

Confirm that the app runs on Node 18 or newer, then search the code for generator middleware and the old `'back'` redirect form. Check every third party middleware for Koa 3 support, and run the full test suite with real traffic in staging. Upgrade one service at a time and keep a rollback plan.

## 149: How do you design a rollout for a risky change in a Koa API?

Use a feature flag to switch the new behavior on for a small share of users, watch error rates and latency, and then increase the share. Keep old and new code paths running side by side until the rollout is complete. Remove the flag once the change is stable.

## 150: A Koa API returns 500 errors only under load. How do you find the cause?

Start with logs and metrics to see which routes and status codes fail. Check event loop lag, database pool wait time and memory use during the spike. Reproduce the load with a test tool against staging, take a CPU profile, and compare the results with a fix in place. Confirm the fix with the same load test before you close the issue.
