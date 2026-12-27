# Express and Fastify Throughput Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about Express and Fastify throughput: 50 easy, 50 moderate and 50 advanced. The answers target Express 5.x and Fastify 5.x on Node.js 20 or newer. Code examples use JavaScript and Node.js, and they use ES modules with top-level `await`.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is throughput and how is it different from latency?](#1-what-is-throughput-and-how-is-it-different-from-latency)
- [2: Why is requests per second not enough when you report a benchmark?](#2-why-is-requests-per-second-not-enough-when-you-report-a-benchmark)
- [3: What is Express?](#3-what-is-express)
- [4: What is Fastify?](#4-what-is-fastify)
- [5: Which Node.js versions do Express 5 and Fastify 5 support?](#5-which-nodejs-versions-do-express-5-and-fastify-5-support)
- [6: How do you create a minimal Express 5 server?](#6-how-do-you-create-a-minimal-express-5-server)
- [7: How do you create a minimal Fastify 5 server?](#7-how-do-you-create-a-minimal-fastify-5-server)
- [8: What is autocannon and how do you run it?](#8-what-is-autocannon-and-how-do-you-run-it)
- [9: What do the connections, duration and pipelining options control in autocannon?](#9-what-do-the-connections-duration-and-pipelining-options-control-in-autocannon)
- [10: Why should the load generator run on a different machine or different CPU cores than the server?](#10-why-should-the-load-generator-run-on-a-different-machine-or-different-cpu-cores-than-the-server)
- [11: What is middleware in Express?](#11-what-is-middleware-in-express)
- [12: What is a hook in Fastify and how does it differ from Express middleware?](#12-what-is-a-hook-in-fastify-and-how-does-it-differ-from-express-middleware)
- [13: How do you define a route with a path parameter in Express 5 and in Fastify 5?](#13-how-do-you-define-a-route-with-a-path-parameter-in-express-5-and-in-fastify-5)
- [14: What is the request lifecycle in Fastify?](#14-what-is-the-request-lifecycle-in-fastify)
- [15: What does res.json do in Express?](#15-what-does-resjson-do-in-express)
- [16: What does reply.send do in Fastify, and how does it serialize objects?](#16-what-does-replysend-do-in-fastify-and-how-does-it-serialize-objects)
- [17: What is a JSON schema in Fastify and why does it help performance?](#17-what-is-a-json-schema-in-fastify-and-why-does-it-help-performance)
- [18: What is fast-json-stringify?](#18-what-is-fast-json-stringify)
- [19: What is find-my-way?](#19-what-is-find-my-way)
- [20: How does Express 5 handle an async route handler that throws?](#20-how-does-express-5-handle-an-async-route-handler-that-throws)
- [21: What is the event loop and why does blocking it hurt throughput?](#21-what-is-the-event-loop-and-why-does-blocking-it-hurt-throughput)
- [22: What changed in route path syntax between Express 4 and Express 5?](#22-what-changed-in-route-path-syntax-between-express-4-and-express-5)
- [23: Did Express 5 change how req.query is parsed?](#23-did-express-5-change-how-reqquery-is-parsed)
- [24: What does express.json do, and what is its default size limit?](#24-what-does-expressjson-do-and-what-is-its-default-size-limit)
- [25: What is the default body size limit in Fastify?](#25-what-is-the-default-body-size-limit-in-fastify)
- [26: What is pino and why does Fastify use it?](#26-what-is-pino-and-why-does-fastify-use-it)
- [27: What does logger true do in a Fastify instance?](#27-what-does-logger-true-do-in-a-fastify-instance)
- [28: How do you compress responses in Express and in Fastify?](#28-how-do-you-compress-responses-in-express-and-in-fastify)
- [29: What is HTTP keep-alive?](#29-what-is-http-keep-alive)
- [30: What is keepAliveTimeout on a Node.js HTTP server?](#30-what-is-keepalivetimeout-on-a-nodejs-http-server)
- [31: What is headersTimeout?](#31-what-is-headerstimeout)
- [32: What is clustering in Node.js?](#32-what-is-clustering-in-nodejs)
- [33: What is PM2 and what does pm2 start with the instances option do?](#33-what-is-pm2-and-what-does-pm2-start-with-the-instances-option-do)
- [34: What is a worker thread?](#34-what-is-a-worker-thread)
- [35: What is undici?](#35-what-is-undici)
- [36: What is caching in an HTTP API and how do the Cache-Control headers help?](#36-what-is-caching-in-an-http-api-and-how-do-the-cache-control-headers-help)
- [37: What is response streaming and when should you use it?](#37-what-is-response-streaming-and-when-should-you-use-it)
- [38: Why should you profile before you optimize?](#38-why-should-you-profile-before-you-optimize)
- [39: What does node --cpu-prof do?](#39-what-does-node---cpu-prof-do)
- [40: What is clinic doctor?](#40-what-is-clinic-doctor)
- [41: What is 0x and what is a flame graph?](#41-what-is-0x-and-what-is-a-flame-graph)
- [42: What is the difference between fastify.inject and a real HTTP benchmark?](#42-what-is-the-difference-between-fastifyinject-and-a-real-http-benchmark)
- [43: Why does the cost of JSON.stringify matter for throughput?](#43-why-does-the-cost-of-jsonstringify-matter-for-throughput)
- [44: Does route order matter in Express 5 and in Fastify 5?](#44-does-route-order-matter-in-express-5-and-in-fastify-5)
- [45: How do you remove the X-Powered-By header in Express?](#45-how-do-you-remove-the-x-powered-by-header-in-express)
- [46: What does the trust proxy setting do in Express?](#46-what-does-the-trust-proxy-setting-do-in-express)
- [47: What is the difference between gzip and Brotli?](#47-what-is-the-difference-between-gzip-and-brotli)
- [48: What does app.listen return in Express?](#48-what-does-applisten-return-in-express)
- [49: What is an ETag and does Express send one by default?](#49-what-is-an-etag-and-does-express-send-one-by-default)
- [50: What is a memory leak in a server and how does it lower throughput?](#50-what-is-a-memory-leak-in-a-server-and-how-does-it-lower-throughput)

### Moderate Questions (51-100)

- [51: How do you set up a fair throughput benchmark for an Express or Fastify app?](#51-how-do-you-set-up-a-fair-throughput-benchmark-for-an-express-or-fastify-app)
- [52: Why do you need a warm-up phase before you record benchmark numbers?](#52-why-do-you-need-a-warm-up-phase-before-you-record-benchmark-numbers)
- [53: How do you run a benchmark that compares two frameworks with the same handler?](#53-how-do-you-run-a-benchmark-that-compares-two-frameworks-with-the-same-handler)
- [54: What is the cost of a middleware in Express?](#54-what-is-the-cost-of-a-middleware-in-express)
- [55: How do you mount middleware on only some routes in Express?](#55-how-do-you-mount-middleware-on-only-some-routes-in-express)
- [56: How do you scope hooks and plugins in Fastify?](#56-how-do-you-scope-hooks-and-plugins-in-fastify)
- [57: Which Fastify hooks cost the most per request?](#57-which-fastify-hooks-cost-the-most-per-request)
- [58: How does Fastify's router handle many routes compared to a naive regex list?](#58-how-does-fastifys-router-handle-many-routes-compared-to-a-naive-regex-list)
- [59: What is maxParamLength in Fastify and why does it exist?](#59-what-is-maxparamlength-in-fastify-and-why-does-it-exist)
- [60: How do you log requests in Express with pino?](#60-how-do-you-log-requests-in-express-with-pino)
- [61: What does logging cost in a throughput test?](#61-what-does-logging-cost-in-a-throughput-test)
- [62: How do you reduce logging overhead in a Fastify app?](#62-how-do-you-reduce-logging-overhead-in-a-fastify-app)
- [63: How do you redact secrets from pino logs?](#63-how-do-you-redact-secrets-from-pino-logs)
- [64: What is the difference between a transport and a plain destination in pino?](#64-what-is-the-difference-between-a-transport-and-a-plain-destination-in-pino)
- [65: Where should compression middleware sit in the stack?](#65-where-should-compression-middleware-sit-in-the-stack)
- [66: How does @fastify/compress differ from the compression middleware for Express?](#66-how-does-fastifycompress-differ-from-the-compression-middleware-for-express)
- [67: Should the compression happen in the app or in the reverse proxy?](#67-should-the-compression-happen-in-the-app-or-in-the-reverse-proxy)
- [68: How do keep-alive settings change throughput on a load balancer?](#68-how-do-keep-alive-settings-change-throughput-on-a-load-balancer)
- [69: How do you set keep-alive timeouts in Fastify 5?](#69-how-do-you-set-keep-alive-timeouts-in-fastify-5)
- [70: How do you set keep-alive timeouts in Express 5?](#70-how-do-you-set-keep-alive-timeouts-in-express-5)
- [71: What is the risk of an idle keep-alive socket race between a load balancer and a Node.js server?](#71-what-is-the-risk-of-an-idle-keep-alive-socket-race-between-a-load-balancer-and-a-nodejs-server)
- [72: How do you compile a response schema so Fastify serializes it quickly?](#72-how-do-you-compile-a-response-schema-so-fastify-serializes-it-quickly)
- [73: Does the extra field in the example above leak to the client?](#73-does-the-extra-field-in-the-example-above-leak-to-the-client)
- [74: How do you validate request bodies in Fastify and what does it cost?](#74-how-do-you-validate-request-bodies-in-fastify-and-what-does-it-cost)
- [75: Does Express have built-in request validation?](#75-does-express-have-built-in-request-validation)
- [76: How do you stream a large file from Express 5?](#76-how-do-you-stream-a-large-file-from-express-5)
- [77: How do you stream a response in Fastify 5?](#77-how-do-you-stream-a-response-in-fastify-5)
- [78: What is backpressure and why does it matter for streaming?](#78-what-is-backpressure-and-why-does-it-matter-for-streaming)
- [79: How do you set Cache-Control headers in Express?](#79-how-do-you-set-cache-control-headers-in-express)
- [80: How do you cache a response in memory in Fastify?](#80-how-do-you-cache-a-response-in-memory-in-fastify)
- [81: What is the risk of caching responses in memory across multiple processes?](#81-what-is-the-risk-of-caching-responses-in-memory-across-multiple-processes)
- [82: How does a database connection pool affect Express or Fastify throughput?](#82-how-does-a-database-connection-pool-affect-express-or-fastify-throughput)
- [83: How do you size a connection pool for a Node.js app with clustering?](#83-how-do-you-size-a-connection-pool-for-a-nodejs-app-with-clustering)
- [84: How does undici's Pool help with outbound HTTP calls?](#84-how-does-undicis-pool-help-with-outbound-http-calls)
- [85: Why should you set a global dispatcher for fetch in Node.js?](#85-why-should-you-set-a-global-dispatcher-for-fetch-in-nodejs)
- [86: What is a timeout on an outbound call and why should you set one?](#86-what-is-a-timeout-on-an-outbound-call-and-why-should-you-set-one)
- [87: How does Express handle a synchronous exception inside a route?](#87-how-does-express-handle-a-synchronous-exception-inside-a-route)
- [88: How do you write an error handler in Express 5?](#88-how-do-you-write-an-error-handler-in-express-5)
- [89: How do you handle errors in Fastify 5?](#89-how-do-you-handle-errors-in-fastify-5)
- [90: What is a 404 handler in Fastify and how is it different from Express?](#90-what-is-a-404-handler-in-fastify-and-how-is-it-different-from-express)
- [91: How do you shut down a server gracefully?](#91-how-do-you-shut-down-a-server-gracefully)
- [92: What is return503OnClosing in Fastify?](#92-what-is-return503onclosing-in-fastify)
- [93: What is @fastify/under-pressure and how does it help throughput under load?](#93-what-is-fastifyunder-pressure-and-how-does-it-help-throughput-under-load)
- [94: What is rate limiting and when does it affect throughput?](#94-what-is-rate-limiting-and-when-does-it-affect-throughput)
- [95: What is the difference between a CPU-bound and an I/O-bound request?](#95-what-is-the-difference-between-a-cpu-bound-and-an-io-bound-request)
- [96: How do you move CPU-heavy work to worker threads in Node.js?](#96-how-do-you-move-cpu-heavy-work-to-worker-threads-in-nodejs)
- [97: How do you run Fastify or Express in a Docker container for throughput?](#97-how-do-you-run-fastify-or-express-in-a-docker-container-for-throughput)
- [98: How many processes should a container run?](#98-how-many-processes-should-a-container-run)
- [99: Why does os.cpus() give the wrong number inside a container?](#99-why-does-oscpus-give-the-wrong-number-inside-a-container)
- [100: What is the difference between PM2 cluster mode and the Node.js cluster module?](#100-what-is-the-difference-between-pm2-cluster-mode-and-the-nodejs-cluster-module)

### Advanced Questions (101-150)

- [101: Why does a closed-loop benchmark understate latency under overload?](#101-why-does-a-closed-loop-benchmark-understate-latency-under-overload)
- [102: How does Little's law help you reason about throughput and concurrency?](#102-how-does-littles-law-help-you-reason-about-throughput-and-concurrency)
- [103: What is the difference between requests per second and throughput in bytes?](#103-what-is-the-difference-between-requests-per-second-and-throughput-in-bytes)
- [104: What is event loop utilization and why can it be a better scaling signal than CPU?](#104-what-is-event-loop-utilization-and-why-can-it-be-a-better-scaling-signal-than-cpu)
- [105: How do you measure event loop delay in production?](#105-how-do-you-measure-event-loop-delay-in-production)
- [106: How does Express 5 match routes internally?](#106-how-does-express-5-match-routes-internally)
- [107: Why is Express usually slower than Fastify on the same handler?](#107-why-is-express-usually-slower-than-fastify-on-the-same-handler)
- [108: What does Fastify do at startup that makes requests cheaper later?](#108-what-does-fastify-do-at-startup-that-makes-requests-cheaper-later)
- [109: What is avvio and why does load order matter?](#109-what-is-avvio-and-why-does-load-order-matter)
- [110: How does find-my-way decide between static and parametric routes?](#110-how-does-find-my-way-decide-between-static-and-parametric-routes)
- [111: What is the cost of a regular expression on a request path?](#111-what-is-the-cost-of-a-regular-expression-on-a-request-path)
- [112: How does JSON body parsing work in Fastify, and what is secure-json-parse for?](#112-how-does-json-body-parsing-work-in-fastify-and-what-is-secure-json-parse-for)
- [113: How do you stop a large JSON body from blocking the event loop?](#113-how-do-you-stop-a-large-json-body-from-blocking-the-event-loop)
- [114: What is the difference between Buffer, string and object responses in Fastify?](#114-what-is-the-difference-between-buffer-string-and-object-responses-in-fastify)
- [115: What does an onSend hook cost and when should you avoid it?](#115-what-does-an-onsend-hook-cost-and-when-should-you-avoid-it)
- [116: How do Express response helpers like res.send and res.json differ in cost?](#116-how-do-express-response-helpers-like-ressend-and-resjson-differ-in-cost)
- [117: How does the ETag calculation affect throughput in Express?](#117-how-does-the-etag-calculation-affect-throughput-in-express)
- [118: What is the cost of AsyncLocalStorage in a request path?](#118-what-is-the-cost-of-asynclocalstorage-in-a-request-path)
- [119: How do you add request-scoped context in Fastify without AsyncLocalStorage?](#119-how-do-you-add-request-scoped-context-in-fastify-without-asynclocalstorage)
- [120: How does the Node.js HTTP parser affect throughput?](#120-how-does-the-nodejs-http-parser-affect-throughput)
- [121: What is TCP_NODELAY and why does Node.js set it?](#121-what-is-tcp_nodelay-and-why-does-nodejs-set-it)
- [122: What does the backlog argument of listen do?](#122-what-does-the-backlog-argument-of-listen-do)
- [123: How does Node.js cluster balance connections between workers?](#123-how-does-nodejs-cluster-balance-connections-between-workers)
- [124: Why can round-robin cluster scheduling still produce uneven load?](#124-why-can-round-robin-cluster-scheduling-still-produce-uneven-load)
- [125: How does SO_REUSEPORT change how multiple processes share a port?](#125-how-does-so_reuseport-change-how-multiple-processes-share-a-port)
- [126: What is CFS throttling and why can it hurt latency in containers?](#126-what-is-cfs-throttling-and-why-can-it-hurt-latency-in-containers)
- [127: How many Node.js worker threads should you run?](#127-how-many-nodejs-worker-threads-should-you-run)
- [128: How do UV_THREADPOOL_SIZE and the libuv pool affect throughput?](#128-how-do-uv_threadpool_size-and-the-libuv-pool-affect-throughput)
- [129: What is the cost of dns.lookup in an outbound call path?](#129-what-is-the-cost-of-dnslookup-in-an-outbound-call-path)
- [130: How does undici's pipelining setting change throughput?](#130-how-does-undicis-pipelining-setting-change-throughput)
- [131: How do you tune the undici Agent for a service that calls many hosts?](#131-how-do-you-tune-the-undici-agent-for-a-service-that-calls-many-hosts)
- [132: How do you read a CPU profile to find the real hot path?](#132-how-do-you-read-a-cpu-profile-to-find-the-real-hot-path)
- [133: How do you use node --prof to find time spent in V8 and in native code?](#133-how-do-you-use-node---prof-to-find-time-spent-in-v8-and-in-native-code)
- [134: What are V8 deoptimizations and how do you spot them?](#134-what-are-v8-deoptimizations-and-how-do-you-spot-them)
- [135: How do you find memory pressure from garbage collection?](#135-how-do-you-find-memory-pressure-from-garbage-collection)
- [136: What does --max-semi-space-size change?](#136-what-does---max-semi-space-size-change)
- [137: How do you tell a memory leak from a normal warm-up increase?](#137-how-do-you-tell-a-memory-leak-from-a-normal-warm-up-increase)
- [138: What is head-of-line blocking in HTTP/1.1 and how do Express and Fastify cope with it?](#138-what-is-head-of-line-blocking-in-http11-and-how-do-express-and-fastify-cope-with-it)
- [139: How does Fastify's http2 option differ from a plain HTTP/1.1 server?](#139-how-does-fastifys-http2-option-differ-from-a-plain-http11-server)
- [140: How does a TLS handshake affect throughput, and how do session tickets help?](#140-how-does-a-tls-handshake-affect-throughput-and-how-do-session-tickets-help)
- [141: What is the difference between a gateway timeout and a server timeout in this stack?](#141-what-is-the-difference-between-a-gateway-timeout-and-a-server-timeout-in-this-stack)
- [142: How do you protect an Express or Fastify service from overload with load shedding?](#142-how-do-you-protect-an-express-or-fastify-service-from-overload-with-load-shedding)
- [143: What is a circuit breaker and how does it help outbound calls?](#143-what-is-a-circuit-breaker-and-how-does-it-help-outbound-calls)
- [144: How do you design a benchmark that finds the saturation point?](#144-how-do-you-design-a-benchmark-that-finds-the-saturation-point)
- [145: How do you run an autoscaling test for a Node.js service?](#145-how-do-you-run-an-autoscaling-test-for-a-nodejs-service)
- [146: How do you do a zero-downtime deploy with keep-alive connections?](#146-how-do-you-do-a-zero-downtime-deploy-with-keep-alive-connections)
- [147: How do you decide between worker threads, a separate service and more replicas for CPU-heavy work?](#147-how-do-you-decide-between-worker-threads-a-separate-service-and-more-replicas-for-cpu-heavy-work)
- [148: What is the cost of passing large objects to a worker thread?](#148-what-is-the-cost-of-passing-large-objects-to-a-worker-thread)
- [149: How do you check that a security change, such as a longer route validation, did not cost throughput?](#149-how-do-you-check-that-a-security-change-such-as-a-longer-route-validation-did-not-cost-throughput)
- [150: What would you check first when a Fastify or Express service slows down in production?](#150-what-would-you-check-first-when-a-fastify-or-express-service-slows-down-in-production)

---

# Easy Questions (1-50)

## 1: What is throughput and how is it different from latency?

Throughput is how much work a server finishes in a period of time, usually measured as requests per second. Latency is how long one request takes from start to finish. The two are related but not the same. A server can have low latency for each request and still handle few requests per second if it can only run one request at a time.

## 2: Why is requests per second not enough when you report a benchmark?

Requests per second hides how the slow requests behaved. A run that averages 10,000 requests per second may still have a p99 latency of two seconds. Report the request rate together with the latency percentiles (p50, p97.5, p99), the non-2xx count, the error count and the timeouts. Also record the Node.js version, the framework version, the machine and the exact payload.

## 3: What is Express?

Express is a minimal web framework for Node.js. It gives you routing, middleware and helpers for requests and responses on top of the built-in `node:http` module. Express 5 is the current major version. It is still a small framework, so most of its cost comes from the middleware you add.

## 4: What is Fastify?

Fastify is a web framework for Node.js that focuses on speed and low overhead. It has its own router, a hook system, schema-based validation and serialization, and a logger built on pino. Fastify 5 is the current major version and it requires Node.js 20 or newer.

## 5: Which Node.js versions do Express 5 and Fastify 5 support?

Express 5 supports Node.js 18 and newer. Fastify 5 requires Node.js 20 or newer. Check the `engines` field in each package before you pick a runtime, because an old runtime can cost you performance as well as security fixes.

## 6: How do you create a minimal Express 5 server?

Install the package with `npm install express`, then create the app and call `listen`. The `listen` method returns the underlying `http.Server`, which you need later for keep-alive settings.

```js
import express from "express";

const app = express();

app.get("/", (req, res) => {
  res.json({ ok: true });
});

const server = app.listen(3000, () => {
  console.log("Listening on port 3000");
});
```

## 7: How do you create a minimal Fastify 5 server?

Create the instance with `Fastify()`, register routes, then call `listen` with an options object. Fastify 5 requires the object form of `listen`, so `listen(3000)` is no longer valid.

```js
import Fastify from "fastify";

const app = Fastify({ logger: true });

app.get("/", async () => {
  return { ok: true };
});

await app.listen({ port: 3000, host: "0.0.0.0" });
```

## 8: What is autocannon and how do you run it?

Autocannon is an HTTP/1.1 load generator written in Node.js. You can run it from the command line with `npx autocannon`, or you can call it from code. The output shows requests per second, latency percentiles, throughput in bytes and the count of errors and timeouts.

```bash
npx autocannon -c 100 -d 20 http://localhost:3000/
```

## 9: What do the connections, duration and pipelining options control in autocannon?

The `connections` option (`-c`) sets how many concurrent sockets autocannon opens. The `duration` option (`-d`) sets how many seconds the run lasts. The `pipelining` option (`-p`) sets how many requests autocannon sends on one socket before it waits for a response, and its default is 1. Most web benchmarks should leave pipelining at 1, because real browsers and most clients do not pipeline.

## 10: Why should the load generator run on a different machine or different CPU cores than the server?

The load generator uses CPU and memory too. If both run on the same cores, they compete, and the numbers you see describe the contention rather than the server. Run the client on another host when you can. On one machine, pin each process to its own set of cores with `taskset` on Linux, and keep the client small.

## 11: What is middleware in Express?

Middleware is a function with the signature `(req, res, next)` that runs before the route handler. Express runs middleware in the order you register it. Each middleware either ends the response, calls `next()` to pass control on, or calls `next(err)` to jump to the error handlers.

```js
app.use((req, res, next) => {
  req.startTime = process.hrtime.bigint();
  next();
});
```

## 12: What is a hook in Fastify and how does it differ from Express middleware?

A hook is a function that Fastify runs at a fixed point in the request lifecycle, such as `onRequest`, `preHandler` or `onSend`. Hooks are registered on the instance or on a plugin scope, and they do not form a single chain that every request walks through. Fastify knows which hooks exist for a route, so the framework can skip the ones you did not add. Express middleware is a single chain for each path, and every middleware in that chain runs for matching requests.

## 13: How do you define a route with a path parameter in Express 5 and in Fastify 5?

In both frameworks you write the parameter with a colon. Express 5 reads it from `req.params`, and Fastify 5 reads it from `request.params`.

```js
// Express 5
app.get("/users/:id", (req, res) => {
  res.json({ id: req.params.id });
});

// Fastify 5
app.get("/users/:id", async (request) => {
  return { id: request.params.id };
});
```

## 14: What is the request lifecycle in Fastify?

A request passes through these stages in order: `onRequest`, `preParsing`, `preValidation`, `preHandler`, the route handler, `preSerialization`, `onSend` and then `onResponse`. If something fails, the `onError` hook runs. Knowing the stages helps you place work in the right spot. For example, a cheap auth check belongs in `onRequest`, before the body is parsed.

## 15: What does res.json do in Express?

The `res.json` method converts a value to JSON with `JSON.stringify`, sets the `Content-Type` header to `application/json` when it is not set yet, and sends the body. Express uses the `json replacer` and `json spaces` settings when it stringifies the value. Turn off pretty printing in production, because `json spaces` adds whitespace to every response.

## 16: What does reply.send do in Fastify, and how does it serialize objects?

The `reply.send` method sends a payload. When you return an object from an async handler, Fastify calls `reply.send` for you. If the route has a `response` schema for the status code, Fastify serializes the object with a compiled serializer. If there is no schema, it falls back to `JSON.stringify`.

## 17: What is a JSON schema in Fastify and why does it help performance?

A JSON schema describes the shape of the body, the params, the querystring or the response. Fastify compiles the schema once when the route is registered. The compiled validator checks requests quickly, and the compiled serializer writes the response without a generic traversal of the object. The gain is largest on responses with many fields.

## 18: What is fast-json-stringify?

`fast-json-stringify` is a library that builds a serializer from a JSON schema. It is the default serializer that Fastify uses for routes with a response schema. It writes the properties listed in the schema, in the order of the schema, and it skips properties that are not in the schema. That last point makes it a security feature as well as a speed feature, because stray fields such as password hashes do not leak.

## 19: What is find-my-way?

`find-my-way` is the router that Fastify uses. It is a radix tree of path segments, so a lookup walks the tree instead of testing every route with a regular expression. Lookups stay fast when you add many routes. Fastify exposes some of its limits, such as `maxParamLength`, which is 100 characters by default.

## 20: How does Express 5 handle an async route handler that throws?

Express 5 catches rejected promises and passes the error to the error-handling middleware. In Express 4 you had to wrap every async handler in a try and catch block, or use a helper package. The error handler still has four arguments, `(err, req, res, next)`.

```js
app.get("/report", async (req, res) => {
  const data = await loadReport(); // if this rejects, Express 5 calls the error handler
  res.json(data);
});
```

## 21: What is the event loop and why does blocking it hurt throughput?

The event loop runs your JavaScript callbacks on one thread. While a callback runs, no other request can get a response, not even a request that would take one millisecond. A synchronous JSON parse of a large body, a regular expression with catastrophic backtracking or a loop over a large array can stall every connection on the process. Throughput falls because the server cannot start new work during the stall.

## 22: What changed in route path syntax between Express 4 and Express 5?

Express 5 uses a newer path matcher, and some Express 4 patterns no longer work. Wildcards need a name, so `/*` becomes `/*splat`. Optional segments use braces, so `/:name?` becomes `/{:name}`. Regular expressions inside a parameter, such as `/:id(\d+)`, are no longer supported. Check every route when you upgrade, because a route that no longer matches returns 404 without an error.

```js
// Express 5
app.get("/files/*splat", (req, res) => {
  res.json({ path: req.params.splat });
});
```

## 23: Did Express 5 change how req.query is parsed?

Yes. Express 5 uses the `simple` query parser by default, which is based on Node's `querystring` module. Express 4 used the `extended` parser, which can build nested objects from keys such as `a[b]=1`. You can switch back with `app.set('query parser', 'extended')`. In Express 5, `req.query` is a getter, so assigning to it fails.

## 24: What does express.json do, and what is its default size limit?

The `express.json` middleware parses requests with a JSON body and stores the result in `req.body`. Its default `limit` is `100kb`. A larger limit lets clients send larger bodies, which costs memory and CPU, so set the limit to the largest body your API really needs.

```js
app.post("/orders", express.json({ limit: "50kb" }), (req, res) => {
  res.status(201).json({ received: req.body });
});
```

## 25: What is the default body size limit in Fastify?

Fastify's `bodyLimit` option defaults to 1 MiB, which is 1048576 bytes. A request with a larger body gets a 413 response before your handler runs. You can set `bodyLimit` on the instance or on a single route.

## 26: What is pino and why does Fastify use it?

Pino is a JSON logger for Node.js that is known for low overhead. It writes each log line as a JSON string with a small amount of work. Fastify uses pino as its default logger, so every request can produce log lines without a large cost. Pino is still not free, and the cost grows with the number of fields you add to every line.

## 27: What does logger true do in a Fastify instance?

Setting `logger: true` creates a default pino logger and logs each request and response. You can pass an options object instead, such as `{ level: 'info' }`. The logger is available as `app.log` and as `request.log`, and the request logger includes the request id.

```js
const app = Fastify({ logger: { level: "warn" } });
```

## 28: How do you compress responses in Express and in Fastify?

In Express you add the `compression` middleware from npm, and in Fastify you register the `@fastify/compress` plugin. Both compress response bodies with gzip, Brotli or deflate, based on the `Accept-Encoding` header. Compression trades CPU time for bytes, so it helps large text responses and does little for small JSON bodies.

## 29: What is HTTP keep-alive?

Keep-alive lets a client send several requests over one TCP connection instead of opening a new connection for each request. This saves the cost of the TCP and TLS handshakes. Node.js enables keep-alive by default for HTTP/1.1 clients that ask for it. Keep-alive settings decide how long idle sockets stay open.

## 30: What is keepAliveTimeout on a Node.js HTTP server?

The `keepAliveTimeout` property of `http.Server` sets how many milliseconds an idle socket stays open after a response. Its default is 5000 milliseconds. If a load balancer keeps connections open longer than your server does, the balancer can reuse a socket that the server has just closed, which causes random 502 errors.

## 31: What is headersTimeout?

The `headersTimeout` property limits how long the server waits for a client to send the complete request headers. Its default in current Node.js is 60000 milliseconds. This timer covers the header phase of a request, while `keepAliveTimeout` covers the idle time between requests on one socket. Tune them as a pair, and test the values with the same load balancer that sits in front of your app.

## 32: What is clustering in Node.js?

The `cluster` module starts several worker processes that share one server port. Node.js distributes incoming connections among the workers. Each worker has its own event loop, so a CPU-heavy request in one worker does not block the others. Clustering is one of the simplest ways to use more than one CPU core.

## 33: What is PM2 and what does pm2 start with the instances option do?

PM2 is a process manager for Node.js. Running `pm2 start server.js -i max` starts one worker for each CPU core in cluster mode. PM2 restarts crashed workers and can reload the app with no downtime. It manages processes on one host, so it does not replace a container orchestrator that runs across many hosts.

## 34: What is a worker thread?

A worker thread is a thread created with the `node:worker_threads` module. It runs JavaScript in its own V8 isolate, and it can share memory with the main thread through `SharedArrayBuffer`. Use worker threads for CPU-heavy work such as hashing or image processing, and avoid them for simple I/O, where the event loop is enough.

## 35: What is undici?

Undici is an HTTP client for Node.js that powers the global `fetch` function. It is faster than the older `node:http` client for many workloads, and it supports connection pools through its `Agent` and `Pool` classes. Undici is the right client for outbound calls when throughput matters.

```js
const response = await fetch("https://api.example.com/items");
const items = await response.json();
```

## 36: What is caching in an HTTP API and how do the Cache-Control headers help?

Caching stores a response so that later requests can skip the work of building it. The `Cache-Control` header tells clients and shared caches how long they may keep a response. A header such as `public, max-age=60` lets a CDN or browser reuse the response for 60 seconds, which removes the request from your server entirely.

## 37: What is response streaming and when should you use it?

Streaming sends a response in pieces as they become ready, so the server does not need to hold the whole body in memory. It helps with large files and with exports that read from a database cursor. Express pipes a readable stream to the response, and Fastify accepts a stream as the payload of `reply.send`.

## 38: Why should you profile before you optimize?

A profile shows where the CPU time actually goes, and that is often not where you guessed. Developers tend to tune logging or serialization while a database driver or a regular expression takes most of the time. Measure first, change one thing, then measure again with the same load and the same payload.

## 39: What does node --cpu-prof do?

The `--cpu-prof` flag writes a CPU profile file when the process exits. You open the file in Chrome DevTools or in a viewer such as speedscope to see which functions used the most time. Run the server under load while you profile, because an idle server shows almost nothing.

```bash
node --cpu-prof --cpu-prof-dir=./profiles server.js
```

## 40: What is clinic doctor?

Clinic doctor is a tool from the Clinic.js suite that runs your app under load and reports common problems. It shows event loop delay, CPU use, memory and active handles, and it suggests what kind of problem the graphs point to. It is a good first step before you dig into a flame graph.

## 41: What is 0x and what is a flame graph?

0x is a profiler for Node.js that records CPU samples and draws them as a flame graph. In a flame graph, the width of each box shows how much time that function took, and the stacks show who called it. A wide box near the top of the graph is a likely hot spot.

## 42: What is the difference between fastify.inject and a real HTTP benchmark?

The `inject` method runs a request through the Fastify router and handlers without opening a socket. It is fast and useful for unit tests and for measuring handler code in isolation. It skips the HTTP parser, the socket layer and the network, so its numbers are higher than real traffic would produce. Use autocannon against a real listening server for throughput numbers.

## 43: Why does the cost of JSON.stringify matter for throughput?

Every response that you build as an object pays for serialization. On a busy API, the response body is often the largest part of the CPU time after the database call. Smaller payloads, fewer fields and compiled serializers all reduce this cost.

## 44: Does route order matter in Express 5 and in Fastify 5?

In Express, route order matters because handlers run in the order you register them, and the first handler that ends the response wins. In Fastify, routes are matched by method and path in the router, so the order of registration does not change which handler runs for a given URL. Static routes are faster to match than routes with parameters in both frameworks.

## 45: How do you remove the X-Powered-By header in Express?

Express sends `X-Powered-By: Express` by default. You turn it off with `app.disable('x-powered-by')`. Fastify does not send this header by default, so there is nothing to disable.

```js
app.disable("x-powered-by");
```

## 46: What does the trust proxy setting do in Express?

The `trust proxy` setting tells Express which proxy addresses to trust when it reads `X-Forwarded-For`, `X-Forwarded-Proto` and related headers. Without it, `req.ip` is the proxy address, and rate limits or logs may group all users together. Set it to the number of proxy hops or to a list of trusted addresses, and do not set it to `true` on a server that faces the internet directly.

```js
app.set("trust proxy", 1);
```

## 47: What is the difference between gzip and Brotli?

Gzip and Brotli are both compression formats that browsers accept through the `Accept-Encoding` header. Brotli usually makes smaller files for text, but it costs more CPU at high quality levels. Many teams compress static assets with Brotli ahead of time and use gzip for dynamic responses, because the dynamic responses cannot be prepared in advance.

## 48: What does app.listen return in Express?

The `app.listen` method returns the `http.Server` created by `node:http`. The server object gives you access to the timeouts, the connection count and the `close` method. Many teams set `keepAliveTimeout` and `headersTimeout` on this object.

## 49: What is an ETag and does Express send one by default?

An ETag is a version string for a response body. A client sends it back in `If-None-Match`, and the server returns 304 Not Modified when the body has not changed. Express generates weak ETags for responses by default, so repeated requests can skip the body. Fastify does not create ETags by default, so you add an ETag plugin or set the header in your code if you want that behavior.

## 50: What is a memory leak in a server and how does it lower throughput?

A memory leak happens when the process keeps references to objects it no longer needs, such as a cache with no size limit or listeners added on every request. The heap grows over time, and the garbage collector runs more often and for longer. Throughput drops slowly, and the process may crash when it hits the heap limit.

# Moderate Questions (51-100)

## 51: How do you set up a fair throughput benchmark for an Express or Fastify app?

Run the server with `NODE_ENV=production` and the same Node.js version each time. Use the same payload, the same headers and the same route for every variant you compare. Run a warm-up of 10 to 30 seconds before you record numbers, then repeat each run three to five times and compare the median. Keep the client on a separate machine, and write down the hardware and the power settings.

## 52: Why do you need a warm-up phase before you record benchmark numbers?

V8 compiles hot functions with its optimizing compiler after it sees them run many times. The first seconds of a run include interpreted code, lazy compilation and empty caches. If you start recording right away, you measure the cold start instead of the steady state. A warm-up of 10 to 30 seconds usually brings the numbers close to the steady state for a small API.

## 53: How do you run a benchmark that compares two frameworks with the same handler?

Write the same handler in both frameworks, with the same JSON body and the same status code. Start each server on its own port, run autocannon against each one with the same options, and stop the first server before you start the second. Keep the logging settings equal, because a logger can change the result more than the framework does.

```js
import autocannon from "autocannon";

for (const url of ["http://localhost:3000/", "http://localhost:3001/"]) {
  const result = await autocannon({ url, connections: 100, duration: 20 });
  console.log(url, Math.round(result.requests.average), "req/s");
}
```

## 54: What is the cost of a middleware in Express?

Each middleware adds a function call, and some add allocations, such as a new object on `req` or a parsed copy of the body. A single middleware costs little, but a chain of ten middleware on every route adds up on a hot path. Measure with and without each one, and mount middleware only on the paths that need it.

## 55: How do you mount middleware on only some routes in Express?

Pass a path to `app.use`, or attach the middleware to a single route, so the other routes skip it. Express also lets you create a router with `express.Router()` and mount it under a prefix.

```js
const api = express.Router();
api.use(express.json());
api.get("/items", listItems);

app.use("/api", api);
```

## 56: How do you scope hooks and plugins in Fastify?

Fastify encapsulates plugins. A hook or decorator registered inside a plugin applies only to routes in that plugin and its children. Use `fastify-plugin` (the `fastify-plugin` npm package) when a plugin must share its decorators with the parent instance, such as a database client. Scoping reduces the number of hooks each request runs.

```js
import fp from "fastify-plugin";

export default fp(async function dbPlugin(app) {
  app.decorate("db", createPool());
});
```

## 57: Which Fastify hooks cost the most per request?

Every hook you add runs for each matching request, so the cost depends on the work inside the hook, not on the hook type. `onRequest` and `preHandler` hooks that do database calls or heavy parsing are expensive. Keep hooks small and do the expensive work only on the routes that need it.

## 58: How does Fastify's router handle many routes compared to a naive regex list?

Fastify's router, find-my-way, stores routes in a radix tree. Lookups cost time proportional to the length of the path, not to the number of routes. An Express 4 style stack of regular expressions tests each route in order, which slows down as the route count grows. Your own route count still matters less than the handlers you run.

## 59: What is maxParamLength in Fastify and why does it exist?

The `maxParamLength` option limits how long a single path parameter can be. The default is 100 characters. A longer parameter returns a 404 before your handler runs, which limits how much memory an attacker can make the router hold. Raise it only when a real route needs longer values.

## 60: How do you log requests in Express with pino?

Use the `pino-http` middleware, which logs each request and response as a JSON line. Create one pino logger and pass it to the middleware, so all log lines share the same options. Keep the number of fields small on hot routes.

```js
import express from "express";
import pino from "pino";
import pinoHttp from "pino-http";

const logger = pino({ level: "info" });
const app = express();

app.use(pinoHttp({ logger }));
```

## 61: What does logging cost in a throughput test?

Each log line has a cost for building the object, serializing it and writing it to a stream. Synchronous writes to stdout block the event loop, and that cost shows up as lower throughput. Run the same test with logs off, at the info level and at the level you use in production, so you know the price of each setting.

## 62: How do you reduce logging overhead in a Fastify app?

Set `disableRequestLogging: true` when you do not need one line per request, and log only the errors and the important events. Set the level to `warn` or `info`, and use an asynchronous destination such as `pino.destination({ sync: false })` for high volume. Avoid logging whole request bodies.

```js
import Fastify from "fastify";

const app = Fastify({
  disableRequestLogging: true,
  logger: { level: "warn" },
});
```

## 63: How do you redact secrets from pino logs?

Use the `redact` option. It takes a list of paths, and pino replaces each value at those paths with `[Redacted]`. Redaction runs during serialization, so it adds a small cost, but it protects tokens and passwords from reaching log storage.

```js
const app = Fastify({
  logger: {
    redact: ["req.headers.authorization", "req.body.password"],
  },
});
```

## 64: What is the difference between a transport and a plain destination in pino?

A plain destination writes each line to a stream in the same thread. A transport runs in a worker thread, so the parsing and the write to the target happen off the main thread. Transports are useful when the log target needs heavy work, such as a network call, but they add memory use and a small delay before lines appear.

## 65: Where should compression middleware sit in the stack?

Put compression early, before the routes that send large responses, so every route benefits. Do not compress responses that are already compressed, such as images, video or files with `Content-Encoding` set. Compression runs on the response path, so measure it under your own load. On a CPU-bound app, moving compression to a reverse proxy often gives more throughput than compressing in the app.

```js
import compression from "compression";

app.use(compression({ threshold: 1024 }));
```

## 66: How does @fastify/compress differ from the compression middleware for Express?

Both compress responses with gzip, Brotli or deflate. The Fastify plugin works with the reply stream, and it can skip payloads below a size threshold through its options. Check the plugin docs for the exact option names in the version you install, because the options have changed between releases.

## 67: Should the compression happen in the app or in the reverse proxy?

For text-heavy responses, a reverse proxy such as Nginx or a CDN can compress and cache the output, which frees the app for other work. For dynamic JSON from one origin, compressing in the app is simpler. Pick one place for each response type to avoid compressing twice, and check the `Vary: Accept-Encoding` header.

## 68: How do keep-alive settings change throughput on a load balancer?

Without keep-alive, every request pays for a new TCP connection, and with TLS it pays for a handshake as well. A load balancer that reuses connections to the app saves that cost. The app's `keepAliveTimeout` should be longer than the load balancer's idle timeout, so the app never closes a socket that the balancer still plans to reuse.

## 69: How do you set keep-alive timeouts in Fastify 5?

Pass `keepAliveTimeout` when you create the instance. Its default is 72 seconds, which is above the 60-second idle timeout of many load balancers. You can also set `connectionTimeout` and `requestTimeout`. Check the Fastify server options page for your version before you change the defaults.

```js
const app = Fastify({
  keepAliveTimeout: 72_000,
  requestTimeout: 30_000,
});
```

## 70: How do you set keep-alive timeouts in Express 5?

Express 5 hands the timeouts to the Node.js HTTP server, so you set them on the object returned by `listen`. Set `keepAliveTimeout` above the load balancer's idle timeout, and set `headersTimeout` to a value that matches your slowest expected client.

```js
const server = app.listen(3000);
server.keepAliveTimeout = 65_000;
server.headersTimeout = 66_000;
```

## 71: What is the risk of an idle keep-alive socket race between a load balancer and a Node.js server?

If the server closes an idle socket at the same moment the balancer sends a new request on it, the request fails, and the balancer returns a 502. This race happens when the server's idle timeout is shorter than the balancer's. The fix is to make the server's keep-alive timeout the longer of the two.

## 72: How do you compile a response schema so Fastify serializes it quickly?

Add a `response` key to the route options with a schema for each status code. Fastify compiles the schema when the route registers, then uses that serializer for each response. Declare only the fields the client needs, because the serializer writes what the schema lists.

```js
app.get(
  "/users/:id",
  {
    schema: {
      response: {
        200: {
          type: "object",
          properties: {
            id: { type: "string" },
            name: { type: "string" },
          },
        },
      },
    },
  },
  async (request) => {
    return { id: request.params.id, name: "Ada", passwordHash: "x" };
  },
);
```

## 73: Does the extra field in the example above leak to the client?

No. The response schema lists only `id` and `name`, so the serializer skips `passwordHash`. This filtering is a useful side effect of response schemas. It is not an access check, though, so a record that a user should never see still needs authorization in the handler.

## 74: How do you validate request bodies in Fastify and what does it cost?

Add a `body` schema to the route. Fastify compiles it with Ajv at startup and runs the validator on each request. The cost is small for simple schemas, and it lets the framework reject bad input before your handler runs.

## 75: Does Express have built-in request validation?

Express does not validate bodies or params by itself. Teams usually add a schema library such as Zod, Joi or Ajv, and write a middleware that runs the schema and returns a 400 response on failure. Compile schemas once at module load, not inside the request handler.

## 76: How do you stream a large file from Express 5?

Open a read stream and pipe it to the response, or use `stream.pipeline` so that errors close both streams. Set the `Content-Type` header yourself. Streaming keeps memory flat, because Node.js sends chunks as it reads them.

```js
import { createReadStream } from "node:fs";
import { pipeline } from "node:stream";

app.get("/export.csv", (req, res) => {
  res.type("text/csv");
  pipeline(createReadStream("./export.csv"), res, (err) => {
    if (err) console.error(err);
  });
});
```

## 77: How do you stream a response in Fastify 5?

Return or send a readable stream from the handler. Set the content type with `reply.type` first. Fastify forwards the stream to the socket, and it handles backpressure for you.

```js
import { createReadStream } from "node:fs";

app.get("/export.csv", async (request, reply) => {
  reply.type("text/csv");
  return reply.send(createReadStream("./export.csv"));
});
```

## 78: What is backpressure and why does it matter for streaming?

Backpressure is the signal a writable stream gives when its buffer is full. The writer must pause until the buffer drains. If you ignore that signal and keep writing, memory grows with the size of the unread data. Using `pipe` or `pipeline` handles backpressure for you.

## 79: How do you set Cache-Control headers in Express?

Call `res.set` or `res.setHeader` before you send the body. Use `public` for shared caches and `private` for per-user data. The `s-maxage` directive sets a separate lifetime for shared caches such as CDNs.

```js
app.get("/catalog", (req, res) => {
  res.set("Cache-Control", "public, max-age=60, s-maxage=300");
  res.json(catalog);
});
```

## 80: How do you cache a response in memory in Fastify?

Use an `onSend` hook or a plugin that stores the payload under a key, and return the stored payload for later requests. Set a size limit and a time-to-live, otherwise the cache grows without bound. For many instances, move the cache to Redis so that every process sees the same data.

## 81: What is the risk of caching responses in memory across multiple processes?

Each process has its own memory, so the same key can have different values in different workers. A user may see a fresh response on one request and a stale one on the next. Use a shared store for data that must match across processes, or accept a short time-to-live and say so in the design.

## 82: How does a database connection pool affect Express or Fastify throughput?

Each request that uses the database waits for a free connection from the pool. If the pool has ten connections and the app runs 200 requests at once, 190 requests wait in a queue. Raising the pool size helps only until the database becomes the bottleneck. Watch the queue wait time, not only the query time.

## 83: How do you size a connection pool for a Node.js app with clustering?

Multiply the pool size by the number of worker processes, because each process has its own pool. Ten workers with a pool of 20 open 200 connections to the database. Check the database's connection limit and reduce the per-process pool when you add workers.

## 84: How does undici's Pool help with outbound HTTP calls?

`Pool` keeps a set of keep-alive connections to one origin and reuses them. You create it with the origin URL and a `connections` option that sets the maximum number of sockets. Reusing sockets saves the handshake cost on every outbound call.

```js
import { Pool } from "undici";

const api = new Pool("https://api.example.com", { connections: 50 });
const { body } = await api.request({ path: "/items", method: "GET" });
const items = await body.json();
```

## 85: Why should you set a global dispatcher for fetch in Node.js?

The global `fetch` uses a shared dispatcher, and the default pool limits how many sockets it opens per origin. Use `setGlobalDispatcher` with an `Agent` to set the `connections` value once for the whole process. This keeps every outbound fetch call on the same tuned settings.

```js
import { Agent, setGlobalDispatcher } from "undici";

setGlobalDispatcher(new Agent({ connections: 100 }));
```

## 86: What is a timeout on an outbound call and why should you set one?

Without a timeout, a slow upstream service holds your request open until the socket gives up, and the open requests pile up. Set a timeout with `AbortSignal.timeout`, and return an error or a fallback quickly. Shorter timeouts keep the server's queue short when a dependency degrades.

```js
const response = await fetch("https://api.example.com/items", {
  signal: AbortSignal.timeout(2000),
});
```

## 87: How does Express handle a synchronous exception inside a route?

Express catches synchronous exceptions thrown inside a route handler or middleware, and it passes them to the error handler. Asynchronous code is the part that needed care in Express 4. With Express 5, a rejected promise is also forwarded. An exception that happens in a callback, such as a timer, is not caught and can crash the process.

## 88: How do you write an error handler in Express 5?

Define a middleware with four arguments after all routes. Set the status code, log the error and send a short body. Do not send the stack trace to the client in production.

```js
app.use((err, req, res, next) => {
  req.log?.error(err);
  if (res.headersSent) return next(err);
  res.status(err.status ?? 500).json({ error: "Internal error" });
});
```

## 89: How do you handle errors in Fastify 5?

Throw an error in an async handler, or call `reply.code(...).send(...)` with the error body. Set `setErrorHandler` on the instance to format errors in one place. Fastify logs the error through the request logger by default.

## 90: What is a 404 handler in Fastify and how is it different from Express?

Fastify has `setNotFoundHandler`, which runs for unmatched routes. Express has no separate call for this, so you add a catch-all middleware at the end of the stack. Both give you a single place for 404 responses.

## 91: How do you shut down a server gracefully?

Stop accepting new connections, let in-flight requests finish, close the database pool and then exit. In Node.js call `server.close()`, and call `server.closeIdleConnections()` so idle keep-alive sockets close. In Fastify call `app.close()`, which runs the `onClose` hooks.

```js
process.on("SIGTERM", async () => {
  await app.close();
  process.exit(0);
});
```

## 92: What is return503OnClosing in Fastify?

The `return503OnClosing` option makes Fastify answer new requests with 503 once `close` has started. Load balancers see the 503 and stop routing traffic to the instance. The option defaults to `true`, and you usually leave it on.

## 93: What is @fastify/under-pressure and how does it help throughput under load?

It is a Fastify plugin that measures event loop delay, heap use and event loop utilization. When a limit is hit, it returns a 503 response for new requests instead of queuing them. This protects the process from a backlog that would make every response slow.

```js
import underPressure from "@fastify/under-pressure";

await app.register(underPressure, {
  maxEventLoopDelay: 1000,
  maxHeapUsedBytes: 1_000_000_000,
});
```

## 94: What is rate limiting and when does it affect throughput?

Rate limiting caps how many requests a client can make in a time window. It protects the server from bursts, but the limiter itself costs memory and time for each request. If the store is remote, such as Redis, each request also makes a network call. Put the limiter at the edge or in a gateway when many services need the same limit.

## 95: What is the difference between a CPU-bound and an I/O-bound request?

A CPU-bound request spends most of its time computing, such as hashing a password or resizing an image. An I/O-bound request spends its time waiting on a database, a file or a network call. Node.js handles I/O-bound work well on one thread, but CPU-bound work blocks other requests. Solve CPU-bound work with worker threads or a separate service.

## 96: How do you move CPU-heavy work to worker threads in Node.js?

Create a worker with `new Worker` from `node:worker_threads`, send it a message, and resolve a promise when the reply arrives. For many tasks, use a pool such as Piscina so you reuse workers instead of creating one per request. Keep the messages small, because copying large objects costs time.

```js
import { fileURLToPath } from "node:url";
import { Piscina } from "piscina";

const pool = new Piscina({
  filename: fileURLToPath(new URL("./hash-worker.js", import.meta.url)),
});
const digest = await pool.run({ password: "secret" });
```

## 97: How do you run Fastify or Express in a Docker container for throughput?

Run one Node.js process per container, use a slim base image, and copy only the production dependencies. Start with `node server.js` and not `npm start`, so the process gets the signals directly. Set the CPU limit to the number of workers you run, and add `--init` or use an init process so child processes get reaped.

## 98: How many processes should a container run?

Use one process per container when the orchestrator scales by replicas, because each container maps to one CPU slice. Run several workers in one container only when the container has several CPUs and the orchestrator cannot scale fast enough. Match the number of workers to the CPU limit, not to the host core count, since the host count is often wrong inside a container.

## 99: Why does os.cpus() give the wrong number inside a container?

`os.cpus()` reports the host's CPUs, not the CPU quota that the container is allowed. If you read it to pick the number of cluster workers, you can start far too many processes. Set the count from an environment variable, or use a library that reads the cgroup quota.

## 100: What is the difference between PM2 cluster mode and the Node.js cluster module?

Both start several workers that share a port. The `cluster` module is the low-level API, and you write the supervision code yourself. PM2 adds process supervision, restarts, log handling and reloads. In containers, many teams skip PM2 and let the orchestrator restart and scale replicas.

# Advanced Questions (101-150)

## 101: Why does a closed-loop benchmark understate latency under overload?

A closed-loop tool such as autocannon sends the next request only after the previous one on the same connection returns. When the server slows down, the client slows down too, so the queue never grows as it would with real users. This is called coordinated omission. To measure latency at a fixed arrival rate, use an open-loop tool that schedules requests on a clock, such as wrk2 or Gatling, or check whether your autocannon version has a rate limit option.

## 102: How does Little's law help you reason about throughput and concurrency?

Little's law says that the average number of requests in the system equals the arrival rate times the average time each request spends in the system. If you serve 2,000 requests per second with an average latency of 50 milliseconds, about 100 requests are in flight at any moment. Use this to size connection pools, worker counts and concurrency limits from measured numbers instead of guesses.

## 103: What is the difference between requests per second and throughput in bytes?

Requests per second counts completed requests. Bytes per second counts how much data the server sends. A server that returns 1 KB responses and one that returns 1 MB responses can show the same request rate and very different network use. Report both, and report the payload size with every number.

## 104: What is event loop utilization and why can it be a better scaling signal than CPU?

Event loop utilization measures the share of time the loop is busy rather than idle waiting for I/O. You read it with `performance.eventLoopUtilization()` from `node:perf_hooks`. CPU percentage can look low while the loop is saturated by one thread, or it can look high because of garbage collection threads. A high utilization on each worker is a clearer signal that the worker cannot take more requests.

```js
import { performance } from "node:perf_hooks";

let last = performance.eventLoopUtilization();
setInterval(() => {
  const delta = performance.eventLoopUtilization(last);
  last = performance.eventLoopUtilization();
  console.log("utilization", delta.utilization.toFixed(2));
}, 5000).unref();
```

## 105: How do you measure event loop delay in production?

Use `monitorEventLoopDelay` from `node:perf_hooks`. It records a histogram of delays with a fixed sampling resolution, and you read percentiles from it with `percentile(99)`. The values are in nanoseconds. Export the p99 value as a metric and alert on it, because a rising p99 shows the loop is blocked even when average latency looks fine.

```js
import { monitorEventLoopDelay } from "node:perf_hooks";

const histogram = monitorEventLoopDelay({ resolution: 20 });
histogram.enable();

setInterval(() => {
  console.log("p99 loop delay ms", histogram.percentile(99) / 1e6);
  histogram.reset();
}, 10000).unref();
```

## 106: How does Express 5 match routes internally?

Express 5 uses the `router` package, which replaced the internal router of Express 4. Each route path compiles to a matcher through `path-to-regexp` version 8, and the router walks the layer stack in order. Each layer tests the path, then runs its handlers. This is why a long list of middleware slows down every request that reaches the end of the list.

## 107: Why is Express usually slower than Fastify on the same handler?

Express walks a stack of layers and calls each middleware through the generic `next` chain. It also builds request and response objects with extra helpers on each request, and its default JSON path uses plain `JSON.stringify`. Fastify uses a radix tree router, compiled schemas for validation and serialization, and a hook system that only runs the hooks you added. The gap depends on the handler, so measure your own handler before you decide.

## 108: What does Fastify do at startup that makes requests cheaper later?

Fastify loads plugins through `avvio`, which resolves the dependency order and the encapsulation tree before the server starts listening. It compiles route schemas with Ajv for validation and with `fast-json-stringify` for serialization. It also builds the router tree. Most of the expensive work happens once, so each request pays only the cost of running the compiled functions.

## 109: What is avvio and why does load order matter?

Avvio is the plugin loader that Fastify uses. It runs plugins in the order you register them, respecting `await` and the dependency chain, and it waits for each plugin to finish before the next one starts. Decorators and hooks are available only to plugins loaded after the one that defines them. A wrong order produces errors at boot, not slow requests, so check the boot log when you move plugins.

## 110: How does find-my-way decide between static and parametric routes?

The router stores static segments in the tree first, then tries parametric segments, and finally wildcards. A static path such as `/health` is a direct walk, while a path such as `/users/:id` must extract the parameter. Put hot routes in the static form when you can. Mixing many wildcard routes at one level makes lookup work harder.

## 111: What is the cost of a regular expression on a request path?

A regular expression on the hot path runs for each request. A simple expression is cheap, but a pattern with nested quantifiers can take exponential time on crafted input, which is a ReDoS attack that blocks the event loop. Check route constraints and validation patterns with the `safe-regex` or a similar check, and set `allowUnsafeRegex` only when you have reviewed the pattern.

## 112: How does JSON body parsing work in Fastify, and what is secure-json-parse for?

Fastify parses JSON with `secure-json-parse`, which blocks keys such as `__proto__` and `constructor` that could poison prototypes. Parsing runs in one synchronous step for the whole body, so a large body blocks the loop for the duration of the parse. The `onProtoPoisoning` and `onConstructorPoisoning` options control what happens when a bad key appears.

## 113: How do you stop a large JSON body from blocking the event loop?

Lower the body limit so large bodies never reach the parser, and reject oversized uploads early with a 413. For data that must be large, use a streaming parser or accept a binary format and parse it in a worker thread. Count the bytes as they arrive, so one client cannot force a huge parse.

## 114: What is the difference between Buffer, string and object responses in Fastify?

A `Buffer` or a string already has its bytes, so Fastify sends it without a serializer. An object needs serialization, which is the costliest of the three. For a fixed response, such as a cached JSON document, store the string or the buffer once and send it on each request.

```js
const cached = Buffer.from(JSON.stringify(catalog));

app.get("/catalog", async (request, reply) => {
  reply.type("application/json");
  return reply.send(cached);
});
```

## 115: What does an onSend hook cost and when should you avoid it?

An `onSend` hook runs for every response on the routes it covers, and it receives the payload after serialization. Any work inside it, such as parsing the payload again or adding a header by reading the body, costs CPU. Avoid transforming the payload in `onSend`. Set headers in `onRequest` or the handler, and keep the hook for changes that must see the final body.

## 116: How do Express response helpers like res.send and res.json differ in cost?

`res.json` calls `JSON.stringify`, sets headers and then calls `res.send`. `res.send` also computes an ETag for the body when the body is not a stream, and it checks the freshness headers for a 304 answer. Calling `res.end` directly skips those steps, but you then set `Content-Type` and length yourself. For hot routes with cached bodies, you can measure whether the ETag step matters before you change it.

## 117: How does the ETag calculation affect throughput in Express?

Express hashes the response body to make the ETag, so the cost grows with the body size. For large responses that change rarely, a cheap version or a stored ETag on a cached body avoids repeated hashing. You can turn ETags off with `app.set('etag', false)` on routes where clients do not benefit from them.

## 118: What is the cost of AsyncLocalStorage in a request path?

`AsyncLocalStorage` from `node:async_hooks` lets you keep a request id without passing it through every function call. It adds a small cost to each async operation, and the cost is higher for code that creates many promises. Measure it on your handler, and use it for the request id and trace context, not for large objects.

## 119: How do you add request-scoped context in Fastify without AsyncLocalStorage?

Fastify decorates the request object with `decorateRequest` and sets values in an `onRequest` hook. Each handler reads from `request` directly. This avoids the async context cost, and it keeps the data visible in the request type when you write TypeScript definitions.

## 120: How does the Node.js HTTP parser affect throughput?

Node.js uses `llhttp`, a parser written to be fast and strict. The parser runs in native code and calls back into JavaScript for each header and body chunk. Very large header sets or many small headers cost more time. Tune the header limit with `--max-http-header-size` only when a real client needs it, because a larger limit uses more memory per connection.

## 121: What is TCP_NODELAY and why does Node.js set it?

Nagle's algorithm delays small packets so the stack can batch them. Node.js enables `TCP_NODELAY` by default on sockets, which sends small writes right away. This helps request and response latency, but a server that writes many tiny chunks may send more packets than it needs. Write the response in one call when you can.

## 122: What does the backlog argument of listen do?

The backlog is the size of the queue of connections that the kernel holds before the application accepts them. A small backlog causes connection refused or reset errors during a burst. Node.js sets a default backlog of 511, and the kernel can cap it with `somaxconn`. Raise the limit only after you see the accept queue overflow in the kernel counters.

## 123: How does Node.js cluster balance connections between workers?

On most platforms the primary process accepts connections and passes the handles to the workers in round-robin order. On Windows the default is different, and the workers accept connections directly from the shared socket. You can select the policy with `cluster.schedulingPolicy` before you fork, using `cluster.SCHED_RR` or `cluster.SCHED_NONE`.

## 124: Why can round-robin cluster scheduling still produce uneven load?

Round-robin counts connections, not work. A keep-alive connection that sends heavy requests keeps one worker busy, while another worker sees light traffic. A long-running request on one worker also raises its latency. Use the event loop utilization per worker as a signal, or let the load balancer send requests by least connections.

## 125: How does SO_REUSEPORT change how multiple processes share a port?

With `SO_REUSEPORT`, several processes bind the same port, and the kernel spreads incoming connections among them. Node.js exposes the `reusePort` option on `server.listen` in recent versions, but it works only on platforms that support it. This removes the primary process from the accept path, which can help with very high connection rates.

## 126: What is CFS throttling and why can it hurt latency in containers?

The Linux Completely Fair Scheduler enforces a CPU quota per period in containers. If a process uses its full quota early in each period, the kernel pauses it until the next period. The process shows a p99 spike even when its average CPU use looks low. Check the throttling counters in the container metrics, and raise the limit or reduce the worker count when throttling is high.

## 127: How many Node.js worker threads should you run?

Run as many workers as there are CPU cores you can spare for CPU-bound work, and keep some capacity for the main thread. A worker pool larger than the core count adds context switching without more throughput. Also count the memory of each worker, since each worker has its own V8 isolate and heap.

## 128: How do UV_THREADPOOL_SIZE and the libuv pool affect throughput?

libuv runs file system calls, `dns.lookup`, some crypto functions and zlib work in a thread pool. The default size is 4 threads. If many requests run these operations at once, they queue behind the pool. Raise `UV_THREADPOOL_SIZE` when you see queueing on those calls, and remember that `dns.lookup` is used by `fetch` and most HTTP clients.

## 129: What is the cost of dns.lookup in an outbound call path?

`dns.lookup` goes through the thread pool and calls the system resolver, which may read `/etc/hosts` or ask a DNS server. Each new connection can pay that cost. Keep-alive pools reduce the number of lookups because they reuse sockets. Some teams use a DNS cache or resolve the address once and pin it, but a fixed address breaks when the backend moves.

## 130: How does undici's pipelining setting change throughput?

Pipelining sends several requests on one socket before the first response arrives. It can improve throughput on a fast link to a server that supports it, but it makes head-of-line blocking worse, because one slow response delays the rest. Most APIs keep pipelining at 1, and you raise it only after you measure the gain.

## 131: How do you tune the undici Agent for a service that calls many hosts?

Set `connections` to the per-origin socket limit, set `keepAliveTimeout` below the upstream idle timeout, and set `headersTimeout` and `bodyTimeout` for slow upstreams. Track the pool's statistics to see queued requests. A shared Agent works well for many origins because it keeps one pool per origin.

```js
import { Agent, setGlobalDispatcher } from "undici";

setGlobalDispatcher(
  new Agent({
    connections: 100,
    keepAliveTimeout: 4000,
    headersTimeout: 5000,
    bodyTimeout: 10000,
  }),
);
```

## 132: How do you read a CPU profile to find the real hot path?

Look for the widest bars in the flame graph, then follow the stack to the call site in your code. Self time shows work done inside a function, and total time includes its callees. A function with a large total time and a small self time usually delegates to something else, so open the child frames before you change anything.

## 133: How do you use node --prof to find time spent in V8 and in native code?

Run the server with `node --prof`, then run `node --prof-process isolate-*.log` to summarize the ticks. The summary separates JavaScript, C++, GC and shared library time. A large share in GC points at allocation churn, and a large share in C++ points at a native call such as crypto or zlib.

```bash
node --prof server.js
node --prof-process isolate-0x*.log > profile.txt
```

## 134: What are V8 deoptimizations and how do you spot them?

V8 optimizes a function based on the types it sees, and it discards that optimized code when a new type appears. Repeated deoptimizations slow the function back to the interpreter. Run with `--trace-deopt` to see the reasons and the functions involved. Keep the shapes of your objects stable, and avoid adding properties to objects after creation.

## 135: How do you find memory pressure from garbage collection?

Start with `--trace-gc` to see how often scavenges and mark-compact collections run and how long they pause. Frequent scavenges usually mean short-lived allocations, such as building large temporary objects per request. A growing heap after each mark-compact points at a leak. Take heap snapshots with `v8.writeHeapSnapshot()` and compare two snapshots taken under the same load.

## 136: What does --max-semi-space-size change?

The semi-space is the young generation that V8 uses for short-lived objects. A larger semi-space means fewer scavenges, and each scavenge takes longer. It can lift throughput for allocation-heavy servers, and it adds memory use. Measure p99 latency along with the request rate, because the pause time can grow.

```bash
node --max-semi-space-size=64 server.js
```

## 137: How do you tell a memory leak from a normal warm-up increase?

A warm-up raises memory during the first minutes, then the heap levels off after the caches fill. A leak keeps rising under the same steady load after several garbage collections. Take heap snapshots at the start, after warm-up and after a long run, and look for retained objects that grow in number. Run the same load test for longer to confirm the trend.

## 138: What is head-of-line blocking in HTTP/1.1 and how do Express and Fastify cope with it?

HTTP/1.1 sends responses on one connection in order, so one slow response blocks the next request on that socket. Browsers open several connections to work around it. The server cannot reorder responses on one socket. The fix is to make slow responses rare, set timeouts, and let the load balancer spread requests across connections.

## 139: How does Fastify's http2 option differ from a plain HTTP/1.1 server?

With `http2: true`, Fastify uses Node's `node:http2` server, which multiplexes many streams over one connection. Browsers only speak HTTP/2 over TLS, so you usually run it with `https` options or behind a proxy that terminates TLS. Measure the gain for your payloads, since many small responses may not benefit as much as many large ones.

## 140: How does a TLS handshake affect throughput, and how do session tickets help?

A full TLS handshake costs one or two round trips and some CPU for the key exchange. Session resumption with tickets or session IDs lets a returning client skip most of the work. Keep-alive and resumption together make TLS cost small for repeat clients. Terminate TLS at a load balancer when you can, so the Node.js process spends its CPU on your code.

## 141: What is the difference between a gateway timeout and a server timeout in this stack?

A gateway timeout happens in the proxy when the upstream does not answer in time, and the client sees a 504. A server timeout such as `requestTimeout` in Fastify or `headersTimeout` in Node.js closes the socket on the app side. Set the app timeouts a little longer than the proxy's upstream timeout, so the proxy reports the error and the app does not drop the work silently.

## 142: How do you protect an Express or Fastify service from overload with load shedding?

Count the requests in flight, and reject new ones with 503 when the count passes a limit or when the event loop delay is high. Put the check first in the request path, so the rejected requests cost little. `@fastify/under-pressure` does this for Fastify, and an Express middleware can read the same loop metrics. Pair shedding with retries that back off on the client.

## 143: What is a circuit breaker and how does it help outbound calls?

A circuit breaker counts failures from a dependency, and after a threshold it stops sending calls for a cool-down period. Requests fail fast instead of waiting for timeouts, which keeps your event loop and sockets free. After the cool-down, a few trial calls decide whether the circuit closes again. Libraries such as `opossum` implement this pattern.

## 144: How do you design a benchmark that finds the saturation point?

Start at a low request rate, step up by a fixed amount, and hold each step long enough for the metrics to settle. Record throughput, p99 latency, error rate and the event loop delay at each step. The saturation point is the last step where the latency stays within your target and the error rate stays at zero. Stop there and report that number, not only the peak.

## 145: How do you run an autoscaling test for a Node.js service?

Use a load profile that ramps up and down, and record the time each new replica takes to become ready. Scale on signals that reflect the event loop, such as utilization or request queue depth, and set the cool-down to avoid oscillation. Test the scale-down path too, because draining connections can cause errors when the orchestrator stops a pod that still has open requests.

## 146: How do you do a zero-downtime deploy with keep-alive connections?

On shutdown, mark the instance as not ready, stop accepting new connections, call `closeIdleConnections()` and wait for active requests. The load balancer should see the readiness check fail before the process exits. Set the grace period in the orchestrator longer than the longest request you allow.

## 147: How do you decide between worker threads, a separate service and more replicas for CPU-heavy work?

Worker threads fit short CPU tasks that share data with the app, such as hashing or parsing in-process. A separate service fits work with its own scaling needs, its own failure domain or a language that is better at the task. More replicas help when the handler is CPU-bound and each request is independent. Measure the queue delay and the cost of the data copy for each option before you choose.

## 148: What is the cost of passing large objects to a worker thread?

`postMessage` copies the data by default with the structured clone algorithm. A large object takes time to copy, and the main thread spends that time on the copy. Transfer an `ArrayBuffer` instead when you can, or share a `SharedArrayBuffer` for data both sides read. Keep the messages small and move the work, not the big data, when possible.

## 149: How do you check that a security change, such as a longer route validation, did not cost throughput?

Run the same benchmark before and after the change with the same payload and the same number of connections. Compare the median and p99 latency and the request rate, and repeat the runs to see the noise. Also check the event loop delay histogram. A small drop in throughput can be acceptable for a fix, but record it so the team knows the cost.

## 150: What would you check first when a Fastify or Express service slows down in production?

Check the error rate, the p99 latency and the event loop delay first, then the CPU throttling and the memory trend. Look at the connection counts to see whether keep-alive or pool queues are growing. Compare the recent deploy, the traffic mix and the upstream latency. Take a profile from one instance under the same load, and change one thing at a time while you watch the same metrics.
