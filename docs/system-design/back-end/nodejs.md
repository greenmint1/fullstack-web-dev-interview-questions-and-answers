# System Design with Node.js Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It covers how to architect, scale and make trade-offs with Node.js in real systems, from the event loop and worker threads to caching, resilience, deployments and case studies. The answers target Node.js 26, the current LTS line at the time of writing, and version-specific behavior is called out where it matters. Code examples are in JavaScript.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Node.js, and why does it matter for system design?](#1-what-is-nodejs-and-why-does-it-matter-for-system-design)
- [2: What is the event loop?](#2-what-is-the-event-loop)
- [3: What are the phases of the event loop?](#3-what-are-the-phases-of-the-event-loop)
- [4: How does a single Node.js process handle many concurrent connections?](#4-how-does-a-single-nodejs-process-handle-many-concurrent-connections)
- [5: What does non-blocking I/O mean for architecture?](#5-what-does-non-blocking-io-mean-for-architecture)
- [6: What is the difference between I/O-bound and CPU-bound work in Node.js?](#6-what-is-the-difference-between-io-bound-and-cpu-bound-work-in-nodejs)
- [7: Why does one slow synchronous function stall every request?](#7-why-does-one-slow-synchronous-function-stall-every-request)
- [8: What is a service-level objective (SLO), and how does it guide capacity decisions?](#8-what-is-a-service-level-objective-slo-and-how-does-it-guide-capacity-decisions)
- [9: What is libuv and what is its role in Node.js?](#9-what-is-libuv-and-what-is-its-role-in-nodejs)
- [10: What is the thread pool in Node.js and which work goes there?](#10-what-is-the-thread-pool-in-nodejs-and-which-work-goes-there)
- [11: What is a stateless service and why do Node.js APIs aim to be stateless?](#11-what-is-a-stateless-service-and-why-do-nodejs-apis-aim-to-be-stateless)
- [12: Where should session state live when you run several Node.js instances?](#12-where-should-session-state-live-when-you-run-several-nodejs-instances)
- [13: What is horizontal scaling and how does it apply to a Node.js API?](#13-what-is-horizontal-scaling-and-how-does-it-apply-to-a-nodejs-api)
- [14: What is vertical scaling and when does it make sense for Node.js?](#14-what-is-vertical-scaling-and-when-does-it-make-sense-for-nodejs)
- [15: What is a load balancer and what does it do for Node.js services?](#15-what-is-a-load-balancer-and-what-does-it-do-for-nodejs-services)
- [16: What is a reverse proxy and how does it differ from a load balancer?](#16-what-is-a-reverse-proxy-and-how-does-it-differ-from-a-load-balancer)
- [17: Why do teams put Nginx or a cloud load balancer in front of Node.js?](#17-why-do-teams-put-nginx-or-a-cloud-load-balancer-in-front-of-nodejs)
- [18: What is the difference between a monolith and microservices in Node.js?](#18-what-is-the-difference-between-a-monolith-and-microservices-in-nodejs)
- [19: What is a Backend for Frontend (BFF)?](#19-what-is-a-backend-for-frontend-bff)
- [20: What is an API gateway?](#20-what-is-an-api-gateway)
- [21: What is a stream in Node.js and why do streams matter at scale?](#21-what-is-a-stream-in-nodejs-and-why-do-streams-matter-at-scale)
- [22: What is backpressure?](#22-what-is-backpressure)
- [23: What is a connection pool and what does it protect?](#23-what-is-a-connection-pool-and-what-does-it-protect)
- [24: What are the layers of caching a Node.js service can use?](#24-what-are-the-layers-of-caching-a-nodejs-service-can-use)
- [25: What is the difference between cache-aside and read-through caching?](#25-what-is-the-difference-between-cache-aside-and-read-through-caching)
- [26: What is a TTL and how do you pick one?](#26-what-is-a-ttl-and-how-do-you-pick-one)
- [27: When do you use WebSockets instead of plain HTTP?](#27-when-do-you-use-websockets-instead-of-plain-http)
- [28: What is Server-Sent Events and how does it differ from WebSockets?](#28-what-is-server-sent-events-and-how-does-it-differ-from-websockets)
- [29: What is graceful shutdown?](#29-what-is-graceful-shutdown)
- [30: What are liveness and readiness probes, and why does a Node.js service need both?](#30-what-are-liveness-and-readiness-probes-and-why-does-a-nodejs-service-need-both)
- [31: Why must every outbound call have a timeout?](#31-why-must-every-outbound-call-have-a-timeout)
- [32: When is a retry safe?](#32-when-is-a-retry-safe)
- [33: What is a circuit breaker?](#33-what-is-a-circuit-breaker)
- [34: What is idempotency and why does it matter for retries?](#34-what-is-idempotency-and-why-does-it-matter-for-retries)
- [35: What is rate limiting?](#35-what-is-rate-limiting)
- [36: How do the token bucket and fixed window rate limiting algorithms differ?](#36-how-do-the-token-bucket-and-fixed-window-rate-limiting-algorithms-differ)
- [37: What is the difference between concurrency and parallelism in Node.js?](#37-what-is-the-difference-between-concurrency-and-parallelism-in-nodejs)
- [38: What is a worker thread?](#38-what-is-a-worker-thread)
- [39: What is the cluster module?](#39-what-is-the-cluster-module)
- [40: What is a message queue and why put one in front of a Node.js consumer?](#40-what-is-a-message-queue-and-why-put-one-in-front-of-a-nodejs-consumer)
- [41: What is the difference between a job queue and a pub/sub channel?](#41-what-is-the-difference-between-a-job-queue-and-a-pubsub-channel)
- [42: What is eventual consistency and how does it show up in Node.js apps?](#42-what-is-eventual-consistency-and-how-does-it-show-up-in-nodejs-apps)
- [43: What is the twelve-factor app approach and how does it help Node.js deployments?](#43-what-is-the-twelve-factor-app-approach-and-how-does-it-help-nodejs-deployments)
- [44: Why should a Node.js service write logs to stdout?](#44-why-should-a-nodejs-service-write-logs-to-stdout)
- [45: What are the three pillars of observability?](#45-what-are-the-three-pillars-of-observability)
- [46: What is the difference between the heap and the resident set size (RSS)?](#46-what-is-the-difference-between-the-heap-and-the-resident-set-size-rss)
- [47: What is a memory leak in Node.js?](#47-what-is-a-memory-leak-in-nodejs)
- [48: What does a CDN do for a Node.js application?](#48-what-does-a-cdn-do-for-a-nodejs-application)
- [49: When should a Node.js app use a database read replica?](#49-when-should-a-nodejs-app-use-a-database-read-replica)
- [50: What is a hot path, and why do you optimize it first?](#50-what-is-a-hot-path-and-why-do-you-optimize-it-first)

### Moderate Questions (51-100)

- [51: How many Node.js processes should one container run?](#51-how-many-nodejs-processes-should-one-container-run)
- [52: How does the cluster module distribute incoming connections between workers?](#52-how-does-the-cluster-module-distribute-incoming-connections-between-workers)
- [53: When should you use worker threads instead of cluster?](#53-when-should-you-use-worker-threads-instead-of-cluster)
- [54: How do you pass data between the main thread and a worker thread?](#54-how-do-you-pass-data-between-the-main-thread-and-a-worker-thread)
- [55: How do you size a worker pool?](#55-how-do-you-size-a-worker-pool)
- [56: How do you move image resizing or PDF generation off the event loop?](#56-how-do-you-move-image-resizing-or-pdf-generation-off-the-event-loop)
- [57: When would you use SharedArrayBuffer in Node.js?](#57-when-would-you-use-sharedarraybuffer-in-nodejs)
- [58: Why do sticky sessions make scaling harder, and what is the alternative?](#58-why-do-sticky-sessions-make-scaling-harder-and-what-is-the-alternative)
- [59: What does a shared session store in Redis look like, and what happens when Redis is down?](#59-what-does-a-shared-session-store-in-redis-look-like-and-what-happens-when-redis-is-down)
- [60: How do you build a WebSocket server with the ws library, including heartbeats and dead connection cleanup?](#60-how-do-you-build-a-websocket-server-with-the-ws-library-including-heartbeats-and-dead-connection-cleanup)
- [61: How does Redis pub/sub help broadcast messages across Node.js instances?](#61-how-does-redis-pubsub-help-broadcast-messages-across-nodejs-instances)
- [62: How do you design a chat server in Node.js?](#62-how-do-you-design-a-chat-server-in-nodejs)
- [63: How do you design a file upload service in Node.js?](#63-how-do-you-design-a-file-upload-service-in-nodejs)
- [64: How do you stream a large upload to object storage without buffering it in memory?](#64-how-do-you-stream-a-large-upload-to-object-storage-without-buffering-it-in-memory)
- [65: How do you implement rate limiting middleware in Express or Fastify?](#65-how-do-you-implement-rate-limiting-middleware-in-express-or-fastify)
- [66: How do you handle errors in a stream pipeline with stream.pipeline?](#66-how-do-you-handle-errors-in-a-stream-pipeline-with-streampipeline)
- [67: How do you consume a Readable with async iteration?](#67-how-do-you-consume-a-readable-with-async-iteration)
- [68: How do you write a Transform stream for processing data?](#68-how-do-you-write-a-transform-stream-for-processing-data)
- [69: How do you tune highWaterMark for a stream?](#69-how-do-you-tune-highwatermark-for-a-stream)
- [70: How do you stop a long-running request when the client disconnects?](#70-how-do-you-stop-a-long-running-request-when-the-client-disconnects)
- [71: How do you implement graceful shutdown for an HTTP server with open keep-alive connections?](#71-how-do-you-implement-graceful-shutdown-for-an-http-server-with-open-keep-alive-connections)
- [72: How do you handle SIGTERM in Kubernetes with a preStop hook and a drain period?](#72-how-do-you-handle-sigterm-in-kubernetes-with-a-prestop-hook-and-a-drain-period)
- [73: How do you size a database connection pool for a Node.js service?](#73-how-do-you-size-a-database-connection-pool-for-a-nodejs-service)
- [74: What happens when you open more connections than the database allows, and how do you prevent it?](#74-what-happens-when-you-open-more-connections-than-the-database-allows-and-how-do-you-prevent-it)
- [75: How do you configure keep-alive for outbound HTTP calls?](#75-how-do-you-configure-keep-alive-for-outbound-http-calls)
- [76: How do you limit concurrent outbound requests to a downstream service?](#76-how-do-you-limit-concurrent-outbound-requests-to-a-downstream-service)
- [77: How do you set a timeout for fetch?](#77-how-do-you-set-a-timeout-for-fetch)
- [78: How do you implement retries with exponential backoff and jitter?](#78-how-do-you-implement-retries-with-exponential-backoff-and-jitter)
- [79: How do you implement a circuit breaker in Node.js?](#79-how-do-you-implement-a-circuit-breaker-in-nodejs)
- [80: How do you protect a cache from a stampede when a popular key expires?](#80-how-do-you-protect-a-cache-from-a-stampede-when-a-popular-key-expires)
- [81: How do you implement cache-aside with Redis in Node.js?](#81-how-do-you-implement-cache-aside-with-redis-in-nodejs)
- [82: How do you invalidate a cache safely?](#82-how-do-you-invalidate-a-cache-safely)
- [83: What are write-through and write-behind caching, and when do you use them?](#83-what-are-write-through-and-write-behind-caching-and-when-do-you-use-them)
- [84: How do you use Cache-Control and ETag headers in a Node.js API?](#84-how-do-you-use-cache-control-and-etag-headers-in-a-nodejs-api)
- [85: How do you implement a BFF that aggregates several downstream services?](#85-how-do-you-implement-a-bff-that-aggregates-several-downstream-services)
- [86: How do you run an API gateway in front of Node.js microservices?](#86-how-do-you-run-an-api-gateway-in-front-of-nodejs-microservices)
- [87: How do you propagate request IDs and trace context across services?](#87-how-do-you-propagate-request-ids-and-trace-context-across-services)
- [88: How does AsyncLocalStorage carry request context through async code?](#88-how-does-asynclocalstorage-carry-request-context-through-async-code)
- [89: How do you handle consumer lag and growing backlogs in a Node.js queue consumer?](#89-how-do-you-handle-consumer-lag-and-growing-backlogs-in-a-nodejs-queue-consumer)
- [90: How do you make a message consumer idempotent?](#90-how-do-you-make-a-message-consumer-idempotent)
- [91: What is a dead-letter queue, and how do Node.js workers use one?](#91-what-is-a-dead-letter-queue-and-how-do-nodejs-workers-use-one)
- [92: Why is a Node.js process slow when its CPU usage is low?](#92-why-is-a-nodejs-process-slow-when-its-cpu-usage-is-low)
- [93: How do you find an event loop block in production?](#93-how-do-you-find-an-event-loop-block-in-production)
- [94: How do you find a memory leak with heap snapshots?](#94-how-do-you-find-a-memory-leak-with-heap-snapshots)
- [95: How do you read a CPU profile or flame graph from a Node.js process?](#95-how-do-you-read-a-cpu-profile-or-flame-graph-from-a-nodejs-process)
- [96: How do you set memory limits for a Node.js process in a container?](#96-how-do-you-set-memory-limits-for-a-nodejs-process-in-a-container)
- [97: How do you handle unhandled rejections and uncaught exceptions in a service?](#97-how-do-you-handle-unhandled-rejections-and-uncaught-exceptions-in-a-service)
- [98: How do you structure a Node.js app so its services can be tested in isolation?](#98-how-do-you-structure-a-nodejs-app-so-its-services-can-be-tested-in-isolation)
- [99: How do you decide between a monolith and microservices for a team of a given size?](#99-how-do-you-decide-between-a-monolith-and-microservices-for-a-team-of-a-given-size)
- [100: How do you share code and types between Node.js services without creating a shared-library trap?](#100-how-do-you-share-code-and-types-between-nodejs-services-without-creating-a-shared-library-trap)

### Advanced Questions (101-150)

- [101: How does the V8 garbage collector affect latency in a Node.js service?](#101-how-does-the-v8-garbage-collector-affect-latency-in-a-nodejs-service)
- [102: How does the Node.js heap limit (max-old-space-size) affect a service?](#102-how-does-the-nodejs-heap-limit-max-old-space-size-affect-a-service)
- [103: What is external memory, and why do Buffers matter for memory use?](#103-what-is-external-memory-and-why-do-buffers-matter-for-memory-use)
- [104: How does a Node.js service behave during a sudden traffic spike, and what limits it?](#104-how-does-a-nodejs-service-behave-during-a-sudden-traffic-spike-and-what-limits-it)
- [105: How do you load test a Node.js service and read the results?](#105-how-do-you-load-test-a-nodejs-service-and-read-the-results)
- [106: How does Little's Law help size a Node.js service?](#106-how-does-littles-law-help-size-a-nodejs-service)
- [107: Why does an unbounded in-memory queue cause outages?](#107-why-does-an-unbounded-in-memory-queue-cause-outages)
- [108: How do you apply load shedding to a Node.js API?](#108-how-do-you-apply-load-shedding-to-a-nodejs-api)
- [109: How do you design a rate limiter that stays accurate across many instances?](#109-how-do-you-design-a-rate-limiter-that-stays-accurate-across-many-instances)
- [110: What are the failure modes of a sliding window rate limiter built on Redis?](#110-what-are-the-failure-modes-of-a-sliding-window-rate-limiter-built-on-redis)
- [111: How do you return rate limit information to clients with 429 and Retry-After?](#111-how-do-you-return-rate-limit-information-to-clients-with-429-and-retry-after)
- [112: How do you prevent a retry storm?](#112-how-do-you-prevent-a-retry-storm)
- [113: How do you handle partial failures when a BFF calls several services?](#113-how-do-you-handle-partial-failures-when-a-bff-calls-several-services)
- [114: How do you design a timeout budget across a chain of services?](#114-how-do-you-design-a-timeout-budget-across-a-chain-of-services)
- [115: How do you handle a slow dependency that holds connections open?](#115-how-do-you-handle-a-slow-dependency-that-holds-connections-open)
- [116: What is the bulkhead pattern and how do you apply it in Node.js?](#116-what-is-the-bulkhead-pattern-and-how-do-you-apply-it-in-nodejs)
- [117: How do you design a chat server that scales to hundreds of thousands of connections?](#117-how-do-you-design-a-chat-server-that-scales-to-hundreds-of-thousands-of-connections)
- [118: How do you guarantee message ordering and delivery in a chat system?](#118-how-do-you-guarantee-message-ordering-and-delivery-in-a-chat-system)
- [119: How do you design a file upload service that supports resumable uploads?](#119-how-do-you-design-a-file-upload-service-that-supports-resumable-uploads)
- [120: How do you secure a file upload service?](#120-how-do-you-secure-a-file-upload-service)
- [121: How do you design a public API with API keys and per-plan quotas?](#121-how-do-you-design-a-public-api-with-api-keys-and-per-plan-quotas)
- [122: How do you handle backpressure end to end, from the client to the database?](#122-how-do-you-handle-backpressure-end-to-end-from-the-client-to-the-database)
- [123: How do Node.js stream buffers work internally?](#123-how-do-nodejs-stream-buffers-work-internally)
- [124: How does the Node.js HTTP server manage keep-alive connections and sockets?](#124-how-does-the-nodejs-http-server-manage-keep-alive-connections-and-sockets)
- [125: How do you defend a Node.js server against slow clients?](#125-how-do-you-defend-a-nodejs-server-against-slow-clients)
- [126: How do you protect Node.js against ReDoS and other event-loop-blocking inputs?](#126-how-do-you-protect-nodejs-against-redos-and-other-event-loop-blocking-inputs)
- [127: How do you secure service-to-service communication in a Node.js architecture?](#127-how-do-you-secure-service-to-service-communication-in-a-nodejs-architecture)
- [128: How do you handle secrets and configuration in a containerized Node.js service?](#128-how-do-you-handle-secrets-and-configuration-in-a-containerized-nodejs-service)
- [129: How do you run database migrations safely during rolling deployments?](#129-how-do-you-run-database-migrations-safely-during-rolling-deployments)
- [130: How do you design zero-downtime deployments for a Node.js service?](#130-how-do-you-design-zero-downtime-deployments-for-a-nodejs-service)
- [131: How do you restart cluster workers without dropping requests?](#131-how-do-you-restart-cluster-workers-without-dropping-requests)
- [132: How do you design a multi-region deployment for a Node.js service?](#132-how-do-you-design-a-multi-region-deployment-for-a-nodejs-service)
- [133: How does clock skew break time-based logic in distributed Node.js services?](#133-how-does-clock-skew-break-time-based-logic-in-distributed-nodejs-services)
- [134: How do you design a job scheduler that avoids double execution across instances?](#134-how-do-you-design-a-job-scheduler-that-avoids-double-execution-across-instances)
- [135: What are the trade-offs between serverless functions and long-running Node.js servers?](#135-what-are-the-trade-offs-between-serverless-functions-and-long-running-nodejs-servers)
- [136: How do WebSocket connections affect autoscaling and deployments?](#136-how-do-websocket-connections-affect-autoscaling-and-deployments)
- [137: How do you find a memory leak that only appears under load?](#137-how-do-you-find-a-memory-leak-that-only-appears-under-load)
- [138: How do you test resilience with fault injection in a Node.js system?](#138-how-do-you-test-resilience-with-fault-injection-in-a-nodejs-system)
- [139: How do you choose between REST, gRPC and GraphQL for Node.js services?](#139-how-do-you-choose-between-rest-grpc-and-graphql-for-nodejs-services)
- [140: How does GraphQL affect the event loop, and how do you protect it?](#140-how-does-graphql-affect-the-event-loop-and-how-do-you-protect-it)
- [141: How do you design an idempotent order or payment API in Node.js?](#141-how-do-you-design-an-idempotent-order-or-payment-api-in-nodejs)
- [142: How would you design a real-time notification system?](#142-how-would-you-design-a-real-time-notification-system)
- [143: How do you design a Node.js service that processes millions of events per day?](#143-how-do-you-design-a-nodejs-service-that-processes-millions-of-events-per-day)
- [144: How do you handle schema evolution for events shared between Node.js services?](#144-how-do-you-handle-schema-evolution-for-events-shared-between-nodejs-services)
- [145: How do you handle distributed transactions across Node.js microservices with sagas?](#145-how-do-you-handle-distributed-transactions-across-nodejs-microservices-with-sagas)
- [146: What are the trade-offs of scaling a Node.js deployment on CPU versus custom metrics in an HPA?](#146-what-are-the-trade-offs-of-scaling-a-nodejs-deployment-on-cpu-versus-custom-metrics-in-an-hpa)
- [147: How do you diagnose a sudden latency spike across a Node.js fleet?](#147-how-do-you-diagnose-a-sudden-latency-spike-across-a-nodejs-fleet)
- [148: How do you design observability (metrics, traces and logs) for a Node.js system?](#148-how-do-you-design-observability-metrics-traces-and-logs-for-a-nodejs-system)
- [149: How would you migrate a Node.js monolith to microservices without a big-bang rewrite?](#149-how-would-you-migrate-a-nodejs-monolith-to-microservices-without-a-big-bang-rewrite)
- [150: How would you design a read-heavy URL shortener in Node.js end to end?](#150-how-would-you-design-a-read-heavy-url-shortener-in-nodejs-end-to-end)

---

# Easy Questions (1-50)

## 1: What is Node.js, and why does it matter for system design?

Node.js is a JavaScript runtime built on the V8 engine, with libuv providing the event loop and async I/O. For system design, the key property is that one process runs your JavaScript on a single main thread but handles many I/O operations at the same time. That makes Node.js a good fit for API servers, real-time gateways and BFFs, which spend most of their time waiting on databases, caches and other services. Its weak spot is CPU-heavy work, so that work needs to be placed deliberately in the architecture.

## 2: What is the event loop?

The event loop is the loop that runs your JavaScript callbacks. Your code runs on one thread. When an async operation such as a socket read or a database query finishes, its callback is queued, and the loop runs it once the current code has returned. While a callback runs, no other JavaScript runs in that process, which is why a slow callback delays every other request.

## 3: What are the phases of the event loop?

The loop cycles through timers, pending callbacks, idle and prepare, poll, check (setImmediate callbacks) and close callbacks. The poll phase is where most I/O callbacks run and where the loop waits for new events. Between phases, process.nextTick and resolved promise callbacks run before the loop moves on. Knowing this explains why a long synchronous task delays timers and I/O callbacks alike.

## 4: How does a single Node.js process handle many concurrent connections?

An idle socket costs memory but almost no CPU, so one process can keep tens of thousands of connections open. Each request is a chain of async steps, and while one step waits for a database, the loop serves other requests. The real limits are memory, file descriptors, the CPU cost of each request and the capacity of downstream systems. Open connection count alone rarely decides capacity.

## 5: What does non-blocking I/O mean for architecture?

Non-blocking I/O means a call starts an operation and returns right away, and the result arrives later as a callback or a promise. For architecture, this lets one instance wait on many slow downstream calls without a thread per request. It also means every wait in the request path needs a deadline, and synchronous calls such as fs.readFileSync or heavy crypto.pbkdf2Sync should stay out of request handlers.

## 6: What is the difference between I/O-bound and CPU-bound work in Node.js?

I/O-bound work spends its time waiting for the network, disk or a database. CPU-bound work spends its time computing, for example parsing a very large JSON payload, resizing images, compressing data or hashing passwords. Node.js handles I/O-bound work well in one process. CPU-bound work blocks everything else on that process, so it needs worker threads, a separate service or a queue. Measure before deciding which one a path is.

## 7: Why does one slow synchronous function stall every request?

Node.js runs JavaScript callbacks one at a time on the main thread. If one function takes 200 ms of CPU, every request on that process waits up to 200 ms, including health checks. A common sign is latency spikes on endpoints that do nothing expensive. A large JSON.parse, a backtracking regular expression or a loop over a huge array can each cause this.

## 8: What is a service-level objective (SLO), and how does it guide capacity decisions?

An SLO is a target for a service measure, for example "99% of requests finish within 300 ms over 30 days". It tells you how many instances to run, what timeouts make sense and how much headroom to keep. The error budget that follows from the SLO helps teams decide when to spend time on reliability work instead of new features.

## 9: What is libuv and what is its role in Node.js?

libuv is the C library that Node.js uses for the event loop, async file and network I/O, timers, child processes and the thread pool. It hides the differences between epoll, kqueue and IOCP on each operating system. For design, it explains why I/O scales well inside one process, and why some operations use threads underneath while your JavaScript still runs on one thread.

## 10: What is the thread pool in Node.js and which work goes there?

libuv keeps a thread pool, with 4 threads by default. It runs some file system calls, dns.lookup, zlib compression and some crypto functions such as scrypt, pbkdf2 and randomBytes. Network sockets do not use it. If a service runs many of these operations, the pool becomes a queue. You can raise its size with the UV_THREADPOOL_SIZE environment variable (up to 1024), but more threads only help when the work is blocking and the CPU has spare cores.

## 11: What is a stateless service and why do Node.js APIs aim to be stateless?

A stateless service keeps no per-user data in process memory between requests, so any instance can serve any request. In-memory state such as maps, caches and session objects disappears when a process restarts or scales in. Stateless instances can be added and removed behind a load balancer, rolled during deployments and replaced after a crash without losing user sessions.

## 12: Where should session state live when you run several Node.js instances?

Store sessions in an external store such as Redis, in a database, or in signed tokens. A signed token like a JWT needs care with revocation, because the server cannot easily cancel a token it has already issued. For short-lived sessions that need fast lookups and revocation, Redis is a common choice. The instance only holds a copy of the session while it handles a request.

## 13: What is horizontal scaling and how does it apply to a Node.js API?

Horizontal scaling means running more copies of the service and spreading the load across them. It is the main scaling path for Node.js, because a single JavaScript thread uses one core. It needs stateless request handlers, shared stores for state, coordination for background jobs and a load balancer with health checks. Once those are in place, adding instances is usually a configuration change.

## 14: What is vertical scaling and when does it make sense for Node.js?

Vertical scaling means giving one machine more CPU and memory. For Node.js it helps only if the process can use the extra cores, which requires running several processes or threads, because one JavaScript thread stays fixed. It makes sense when one process is memory-bound because of large in-memory data, when a database shares the box, or as a short-term fix. It has a hard ceiling and makes one machine a single point of failure.

## 15: What is a load balancer and what does it do for Node.js services?

A load balancer spreads incoming connections or requests across several instances. It usually runs health checks and stops sending traffic to failed instances. It may also terminate TLS and route by path or host. Connection-level behavior matters for Node.js: WebSockets and long-lived connections need sticky or long-timeout settings, and instances need time to drain during deployments.

## 16: What is a reverse proxy and how does it differ from a load balancer?

A reverse proxy sits in front of backend servers and forwards requests to them on behalf of clients. It can cache responses, compress them, terminate TLS, buffer slow clients and rewrite paths. A load balancer is a reverse proxy whose main job is to spread traffic across a pool of servers. Products such as Nginx and many cloud load balancers do both, so the two terms overlap in practice.

## 17: Why do teams put Nginx or a cloud load balancer in front of Node.js?

Node's HTTP server handles application logic well, but it is not designed to be the edge for slow clients, TLS termination at scale, static files and request buffering. A proxy in front handles those jobs, shields the process from slow or malicious clients and can add rate limits and compression. This keeps the Node.js process focused on application work. Simple internal services can still run without a proxy.

## 18: What is the difference between a monolith and microservices in Node.js?

A monolith is one deployable application. Microservices split the system into separately deployed services, each owning its own data. A Node.js monolith is simple to build, test and run, and one process can serve the whole app. Microservices let teams deploy and scale parts independently, but they add network calls, versioning, distributed tracing and operational work. A well-structured modular monolith is often the right starting point.

## 19: What is a Backend for Frontend (BFF)?

A Backend for Frontend is a small server, owned by the frontend team, that exposes an API shaped for one client such as the web app or the mobile app. It calls several downstream services, combines and trims their responses, and handles client-specific concerns like pagination or field selection. Node.js suits this role well because BFFs mostly fan out I/O calls and reshape JSON.

## 20: What is an API gateway?

An API gateway is the single entry point for many backend services. It typically handles routing, authentication checks, rate limits, TLS, request logging and sometimes response caching. Business logic should stay in the services, not in the gateway. Managed options include AWS API Gateway and Kong, and small teams sometimes build a thin Node.js gateway on top of a proxy library.

## 21: What is a stream in Node.js and why do streams matter at scale?

A stream processes data in chunks as it arrives instead of loading all of it into memory. Node.js has readable, writable, duplex and transform streams, and they are used for files, HTTP bodies, sockets and compression. At scale, streams keep memory use flat. A 2 GB upload handled as a stream uses a few chunks of memory, while buffering it would need 2 GB per request.

## 22: What is backpressure?

Backpressure is the signal that a consumer is slower than the producer. A writable stream's write() returns false when its internal buffer is full, and the producer should wait for the "drain" event before writing more. Ignoring this signal makes memory grow until the process runs out of it. stream.pipeline and pipe handle the signal for you.

```js
const { once } = require("node:events");

async function writeAll(writable, chunks) {
  for (const chunk of chunks) {
    if (!writable.write(chunk)) {
      await once(writable, "drain");
    }
  }
}
```

## 23: What is a connection pool and what does it protect?

A connection pool keeps a set of open connections to a database or service and reuses them. Opening a new connection costs a TCP handshake, TLS negotiation and authentication, which can take tens of milliseconds. The pool also caps the total number of connections, so the database is not overwhelmed, and it queues callers when every connection is busy.

```js
const { Pool } = require("pg");

const pool = new Pool({
  max: 10,
  idleTimeoutMillis: 30_000,
  connectionTimeoutMillis: 2_000,
});
```

## 24: What are the layers of caching a Node.js service can use?

The common layers are browser and CDN caches controlled by HTTP headers, a reverse proxy cache, an in-process memory cache, a shared cache such as Redis or Memcached, and database-side caches or materialized views. Layers closer to the user are faster but less shared and harder to invalidate. Choose the layer for each kind of data based on how fresh it must be and how expensive it is to rebuild.

## 25: What is the difference between cache-aside and read-through caching?

In cache-aside, the application checks the cache first, and on a miss it reads the database and writes the result to the cache. In read-through, the cache itself loads missing values from the source, so the application only talks to the cache. Cache-aside is the most common pattern in Node.js because it works with any Redis client and keeps the logic visible in the code.

## 26: What is a TTL and how do you pick one?

A TTL (time to live) is how long a cached entry can be served before it expires. Pick it from three things: how stale the data is allowed to be, how expensive the value is to rebuild, and how often the value changes. Prices or stock levels need short TTLs, while category lists can live much longer. Add a little random jitter to TTLs so that many keys do not expire at the same moment.

## 27: When do you use WebSockets instead of plain HTTP?

Use WebSockets when both sides need to send messages at any time with low latency, such as chat, collaborative editing, live dashboards or multiplayer games. Plain HTTP is simpler and fits request and response work. It is also easier to cache, load balance and retry. A WebSocket keeps one open connection per client, which changes how you scale and deploy the service.

## 28: What is Server-Sent Events and how does it differ from WebSockets?

Server-Sent Events (SSE) is a one-way stream from the server to the browser over plain HTTP. The browser reconnects automatically and can resume from the last event ID. WebSockets are two-way and can carry binary data. SSE is a good fit for notifications, progress updates and live feeds, and it passes through most proxies and load balancers without special setup.

## 29: What is graceful shutdown?

Graceful shutdown means a process stops accepting new work, finishes the requests and jobs it has in progress, closes its connections and then exits. Orchestrators send SIGTERM before they force-kill a process with SIGKILL, and this window is what graceful shutdown uses. Without it, every deployment or scale-in causes failed requests. The usual order is to fail readiness, stop the server, drain jobs, close pools and exit.

## 30: What are liveness and readiness probes, and why does a Node.js service need both?

A liveness probe asks whether the process is stuck, and it should fail only when a restart would help. A readiness probe asks whether the instance can take traffic now, and it should fail during startup, during shutdown or when a required dependency is down. Mixing the two causes restart loops, for example when a slow database makes liveness fail and the pod restarts again and again. Give each its own endpoint and keep both cheap.

```js
let ready = false;

app.get("/healthz", (req, res) => res.sendStatus(200));
app.get("/readyz", (req, res) => res.sendStatus(ready ? 200 : 503));
```

## 31: Why must every outbound call have a timeout?

Without a timeout, a call to a dead service holds a socket, a pool slot and a request handler forever. Under load these pile up and take the whole service down, even though only one dependency failed. Set a timeout on every HTTP call, database query and queue operation, and keep it shorter than the caller's own deadline. Note that the timeout option on http.request applies to socket inactivity, not to the total time of the call.

```js
const res = await fetch("https://inventory.internal/items/42", {
  signal: AbortSignal.timeout(2_000),
});
```

## 32: When is a retry safe?

A retry repeats a call that failed. It is safe when the operation is idempotent, such as a GET, a PUT or a DELETE, or a POST that carries an idempotency key. It is also safe when the request never reached the server, for example a connection refused error. Retry only transient failures such as timeouts, 503 and 429 responses, use exponential backoff and cap the number of attempts. Retrying a POST after a timeout without a key can charge a customer twice.

## 33: What is a circuit breaker?

A circuit breaker wraps a call to a dependency and counts failures. When the failure rate passes a threshold, the breaker opens and fails calls immediately for a cooldown period, without contacting the dependency. After the cooldown it lets a few trial calls through (half-open), and it closes again if they succeed. This stops your service from piling load onto one that is struggling and frees your own resources. The opossum package is a common Node.js implementation.

## 34: What is idempotency and why does it matter for retries?

An operation is idempotent when running it twice has the same effect as running it once. Retries are only safe when the operation is idempotent. For non-idempotent operations such as creating an order, the client sends an Idempotency-Key header. The server stores the result under that key, so a repeated request returns the stored response instead of creating a second order.

## 35: What is rate limiting?

Rate limiting caps how many requests a client can make in a given time window. It protects services from abuse, runaway clients and accidental overload, and it lets an API enforce plan limits. When a client goes over the limit, respond with 429 Too Many Requests and a Retry-After header. The key you limit by matters: a user, an API key, an IP address or a tenant each give different behavior.

## 36: How do the token bucket and fixed window rate limiting algorithms differ?

A fixed window counts requests in calendar-aligned windows, such as one minute. It is cheap, but a client can send up to twice the limit by bursting across a window boundary. A token bucket holds up to N tokens and refills at a steady rate, so it allows short bursts while keeping the average rate under control. A sliding window smooths the boundary problem, at a higher cost in storage or computation.

## 37: What is the difference between concurrency and parallelism in Node.js?

Concurrency means making progress on many tasks by interleaving them. Node.js does this well with async I/O on a single thread. Parallelism means running tasks at the same moment on several cores. By default Node.js gets concurrency from its event loop, and it gets parallelism through the cluster module, worker threads or several separate processes.

## 38: What is a worker thread?

A worker thread runs JavaScript in a separate thread with its own V8 isolate, inside the same process. Workers do not share JavaScript objects with the main thread. Messages are copied with the structured clone algorithm, or transferred, or shared through SharedArrayBuffer. Worker threads are for CPU-heavy work such as hashing, compression or large parsing jobs that would otherwise block the event loop.

## 39: What is the cluster module?

The cluster module starts several Node.js processes that share one server port. The primary process distributes incoming connections among the workers, so one machine can use all of its cores. Each worker is a separate process with its own memory, so in-memory state is not shared between them. In containers, many teams run one process per container and let the orchestrator handle the scaling.

## 40: What is a message queue and why put one in front of a Node.js consumer?

A message queue holds messages from producers until a consumer processes them. It decouples the API from slow work such as sending emails or generating thumbnails. The API can answer quickly, the queue absorbs traffic spikes and the consumers work at their own pace with retries. Common options are RabbitMQ, Amazon SQS, Kafka, Redis Streams and BullMQ.

## 41: What is the difference between a job queue and a pub/sub channel?

A job queue delivers each message to one worker, which processes it once, with retries if it fails. A pub/sub channel delivers each message to every subscriber, and each subscriber reacts to it independently. Use a job queue to get a task done and pub/sub to notify several interested services. Some systems combine them, for example Kafka with one consumer group per job type and one topic that many groups read.

## 42: What is eventual consistency and how does it show up in Node.js apps?

Eventual consistency means that replicas, caches or search indexes may lag behind the source for a short time, but they converge. In Node.js apps it appears when a read right after a write returns the old value, because it came from a cache, a read replica or a search index. Design for it by showing pending states, using version numbers and avoiding immediate reads from lagging stores after a write.

## 43: What is the twelve-factor app approach and how does it help Node.js deployments?

The twelve-factor approach is a set of rules for cloud applications. The main ones are: keep config in environment variables, run stateless processes, treat logs as event streams, treat backing services as attached resources, start and stop quickly and keep development and production alike. For Node.js this means reading process.env at startup, not writing files to local disk and handling SIGTERM.

## 44: Why should a Node.js service write logs to stdout?

Writing logs to stdout lets the platform collect them without the application knowing where they go. Use a structured logger such as pino, which writes JSON lines that are fast to write and easy to filter. Avoid writing log files inside containers, because they disappear on restart and can fill the disk.

## 45: What are the three pillars of observability?

The three pillars are logs, which record discrete events with context, metrics, which are numeric time series such as request rate, error rate, latency and event loop lag, and traces, which follow one request across services. Together they answer what is wrong, how many users it affects and where the time goes. Some teams add profiles as a fourth signal.

## 46: What is the difference between the heap and the resident set size (RSS)?

The heap is the memory V8 manages for JavaScript objects. The resident set size is the total physical memory the operating system assigns to the process. RSS also includes native memory, Buffers, code and thread stacks, so it can grow while the heap stays flat. process.memoryUsage() reports rss, heapUsed, heapTotal and external, and it is worth watching all of them.

## 47: What is a memory leak in Node.js?

A memory leak is memory that stays referenced after the program no longer needs it, so the garbage collector cannot free it. Common causes in Node.js are unbounded in-memory caches, event listeners added per request and never removed, closures that keep large objects alive, timers that are never cleared and arrays of pending work that grow without limit. The sign is heap usage that keeps rising over time.

## 48: What does a CDN do for a Node.js application?

A CDN caches responses at edge locations close to users. For a Node.js application it serves static assets, cacheable pages and API responses that carry suitable Cache-Control headers. That cuts latency, reduces load on the origin and absorbs some attack traffic. Personalized responses need careful cache keys, or they should not be cached at all.

## 49: When should a Node.js app use a database read replica?

Use a read replica when reads far outnumber writes and some staleness is acceptable, such as for product listings or reports. Do not send reads to a replica right after a user writes data, because the replica may not have the change yet. Route queries by their type, and monitor replication lag as a metric so you know how stale the replica is.

## 50: What is a hot path, and why do you optimize it first?

The hot path is the code that runs on almost every request, or inside a tight loop, so it dominates latency and CPU use. Optimizing it pays back the most. Find it with profiles and request metrics rather than guessing. A small cost in middleware that runs on every request can matter more than a large cost in an endpoint that is rarely called.

# Moderate Questions (51-100)

## 51: How many Node.js processes should one container run?

Usually one. A single process per container lets the orchestrator scale, restart and health-check each unit cleanly, and it keeps resource limits easy to reason about. Running several processes in one container, with cluster for example, makes sense when you cannot run more containers, or when the platform only gives you one large machine. In that case, set the process count from the container's CPU limit, not the host's core count, because containers often see every host CPU.

## 52: How does the cluster module distribute incoming connections between workers?

On most platforms the primary process accepts connections and hands them to workers in round-robin order. This is the SCHED_RR policy, and it is the default on everything except Windows. You can switch to SCHED_NONE, where the operating system decides which worker wakes up. The policy must be set before the first fork.

```js
const cluster = require("node:cluster");
const http = require("node:http");
const os = require("node:os");

if (cluster.isPrimary) {
  for (let i = 0; i < os.availableParallelism(); i++) cluster.fork();
  cluster.on("exit", (worker) => {
    console.warn(`worker ${worker.process.pid} exited, starting a new one`);
    cluster.fork();
  });
} else {
  http
    .createServer((req, res) => res.end(`handled by ${process.pid}`))
    .listen(3000);
}
```

Note that the restart loop above has no backoff. A worker that crashes at startup will be forked again and again, so add a delay or a crash budget in real code.

## 53: When should you use worker threads instead of cluster?

Use cluster to scale HTTP serving across cores. Each worker is a full process with its own memory, so a crash is isolated, but the processes cannot share JavaScript objects. Use worker threads to move one specific computation off the event loop of a process that is otherwise fine. Worker threads are cheaper to start than processes and can share memory through SharedArrayBuffer, but they run inside one process, so one bad native module can still take the whole process down.

## 54: How do you pass data between the main thread and a worker thread?

Messages travel through postMessage and are copied with the structured clone algorithm. Large binary data can be transferred instead, which moves ownership of an ArrayBuffer without copying it, after which the sender can no longer use it. Initial data can be passed with the workerData option when the worker is created.

```js
const { Worker } = require("node:worker_threads");

const worker = new Worker("./hash-worker.js", { workerData: { rounds: 10 } });

worker.postMessage({ id: 1, password: "example" });
worker.on("message", (result) => console.log(result));
worker.on("error", (err) => console.error("worker failed", err));
```

## 55: How do you size a worker pool?

Use a fixed pool of workers, sized to the cores you can spare after the main thread and other processes take theirs. Put a bounded queue in front of the pool, and reject or shed work when the queue is full rather than letting it grow. Do not create a worker per task, because starting one costs time and memory. The piscina package is a common pool implementation for Node.js. Measure throughput and p99 latency to find the right size.

## 56: How do you move image resizing or PDF generation off the event loop?

There are three common options. First, run the work in a worker pool inside the same service, which is the simplest. Second, store the uploaded file in object storage, put a job on a queue and let a separate worker service do the processing, which scales independently of the API. Third, use a managed service for the conversion. In the queue option, the client gets a job ID and checks the status, or receives a notification when the result is ready. The API stays fast and answers within milliseconds.

## 57: When would you use SharedArrayBuffer in Node.js?

SharedArrayBuffer gives several threads access to the same memory, and Atomics coordinates the reads and writes. It helps when workers need to share a large lookup table, a counter or a ring buffer without copying data through messages. Most services do not need it, because message passing is simpler and fast enough. Use it when profiling shows that copying is the bottleneck.

```js
const shared = new SharedArrayBuffer(4);
const counter = new Int32Array(shared);

Atomics.add(counter, 0, 1);
console.log(Atomics.load(counter, 0));
```

## 58: Why do sticky sessions make scaling harder, and what is the alternative?

A sticky session pins a client to one instance, usually with a cookie or an IP hash. This causes uneven load when a few clients are heavy, and it loses the client's state when that instance restarts or is removed. It also makes deployments slower, because drained instances still hold users. The alternative is to keep state in a shared store, or in signed tokens, so any instance can serve any request. Stickiness is still a reasonable short-term tool, for example for in-memory WebSocket rooms.

## 59: What does a shared session store in Redis look like, and what happens when Redis is down?

Each session gets a random ID that the client stores in a cookie. The server stores the session data in Redis under that ID with a TTL, and it refreshes the TTL on activity. When Redis is down, the service has to choose a policy. It can fail closed and return 503 for session-dependent routes, which is safe but reduces availability, or fail open and treat the user as logged out, which keeps public pages working. Run Redis with a replica and automatic failover, and set short client timeouts so a Redis problem does not hold up every request.

## 60: How do you build a WebSocket server with the ws library, including heartbeats and dead connection cleanup?

The ws library exposes a WebSocketServer class. Connections that vanish without a clean close, such as a phone that loses signal, stay in the server's list. A heartbeat fixes this: the server pings each client on an interval, and any client that did not answer the previous ping is terminated.

```js
const { WebSocketServer } = require("ws");

const wss = new WebSocketServer({ port: 8080 });

wss.on("connection", (ws) => {
  ws.isAlive = true;
  ws.on("pong", () => {
    ws.isAlive = true;
  });
});

const timer = setInterval(() => {
  for (const ws of wss.clients) {
    if (!ws.isAlive) {
      ws.terminate();
      continue;
    }
    ws.isAlive = false;
    ws.ping();
  }
}, 30_000);

wss.on("close", () => clearInterval(timer));
```

## 61: How does Redis pub/sub help broadcast messages across Node.js instances?

Every instance subscribes to a shared channel. When a message arrives for a room, the sending instance publishes it, and each instance forwards it to the WebSocket clients connected to that instance. Redis pub/sub does not store messages, so a subscriber that is offline when a message is published never receives it. For durable delivery, use Redis Streams, Kafka or another log that lets consumers read from a stored position. A subscribed Redis connection can only run subscription commands, so use a separate connection for everything else.

## 62: How do you design a chat server in Node.js?

Split it into parts. A WebSocket gateway runs on several instances and keeps connections open. A message service validates messages and stores them in a database, with a sequence number per conversation so clients can order them. Fan-out goes through pub/sub so each gateway delivers messages to its own sockets. Presence (who is online) lives in Redis with a short TTL that clients refresh. Clients that reconnect ask for messages after their last seen sequence number, and a push notification queue handles users who are offline.

## 63: How do you design a file upload service in Node.js?

The most scalable design avoids sending the bytes through the API at all. The client asks the API for a presigned upload URL, uploads straight to object storage such as S3, and then notifies the API that the upload is complete. The API checks the object's size and type, records the metadata and puts a job on a queue for processing like virus scanning or thumbnails. If the API must accept the bytes itself, enforce size limits, streaming, timeouts and a temporary storage location.

## 64: How do you stream a large upload to object storage without buffering it in memory?

Pipe the incoming request body into an S3 multipart upload. The lib-storage Upload helper in the AWS SDK v3 splits a stream into parts and uploads them, so memory use stays near the part size. Set a limit on the total bytes, and abort the upload if the client disconnects, so partial uploads do not accumulate.

```js
const { S3Client } = require("@aws-sdk/client-s3");
const { Upload } = require("@aws-sdk/lib-storage");

const s3 = new S3Client({ region: "eu-west-1" });

async function storeUpload(req, key) {
  const upload = new Upload({
    client: s3,
    params: { Bucket: "uploads-bucket", Key: key, Body: req },
  });
  return upload.done();
}
```

## 65: How do you implement rate limiting middleware in Express or Fastify?

Use a maintained middleware rather than writing your own counter. In Express, express-rate-limit is the common choice. In Fastify, @fastify/rate-limit does the same job. Both keep counts in memory by default, which is accurate only for one instance. When you run several instances, plug in a shared store such as Redis, so all instances count against the same limit.

```js
const rateLimit = require("express-rate-limit");

const limiter = rateLimit({
  windowMs: 60_000,
  limit: 100,
  standardHeaders: "draft-7",
  legacyHeaders: false,
});

app.use("/api", limiter);
```

## 66: How do you handle errors in a stream pipeline with stream.pipeline?

stream.pipeline connects streams and calls back, or resolves, once they all finish. If any stream fails, it destroys every stream in the chain and reports the error. The .pipe() method does not do this: an error in a middle stream can go unhandled, and the other streams can leak file descriptors. Use the promise version from node:stream/promises inside async code.

```js
const fs = require("node:fs");
const zlib = require("node:zlib");
const { pipeline } = require("node:stream/promises");

async function compressFile(src, dest) {
  await pipeline(
    fs.createReadStream(src),
    zlib.createGzip(),
    fs.createWriteStream(dest),
  );
}
```

## 67: How do you consume a Readable with async iteration?

A readable stream can be read with for await...of. The loop respects backpressure, because the next chunk is requested only after the current one is handled. Errors are thrown inside the loop, and breaking out of the loop destroys the stream, which frees the file descriptor.

```js
const { createReadStream } = require("node:fs");

async function countLines(path) {
  let lines = 0;
  for await (const chunk of createReadStream(path, { encoding: "utf8" })) {
    lines += chunk.split("\n").length - 1;
  }
  return lines;
}
```

## 68: How do you write a Transform stream for processing data?

A Transform stream receives chunks on its writable side, changes them, and pushes the results to its readable side. The main pitfall is that chunk boundaries do not follow your data's boundaries. A chunk can end in the middle of a line or a JSON record, so the transform has to keep the leftover text and prepend it to the next chunk. Flush any leftover data in the flush callback.

```js
const { Transform } = require("node:stream");

class LineSplitter extends Transform {
  constructor() {
    super({ readableObjectMode: true });
    this.leftover = "";
  }

  _transform(chunk, encoding, callback) {
    const lines = (this.leftover + chunk.toString()).split("\n");
    this.leftover = lines.pop();
    for (const line of lines) this.push(line);
    callback();
  }

  _flush(callback) {
    if (this.leftover) this.push(this.leftover);
    callback();
  }
}
```

## 69: How do you tune highWaterMark for a stream?

highWaterMark is the size of the internal buffer, in bytes for byte streams and in objects for object-mode streams. Once the buffer is full, write() returns false and the producer pauses. The default is 16 KB for most byte streams. A larger value can improve throughput for long sequential reads or writes, at the cost of more memory per stream. A smaller value keeps memory low when many streams run at once. Change it only after measuring, because the default is usually fine.

## 70: How do you stop a long-running request when the client disconnects?

Listen for the response's close event, and abort the work when the response ends before it was finished. Pass the abort signal to every downstream call, so database queries and HTTP requests stop too. Listen on the response, not the request. In recent Node.js versions the request's close event fires when the body has been read, which is not the same as a disconnect.

```js
app.get("/report", async (req, res) => {
  const controller = new AbortController();

  res.on("close", () => {
    if (!res.writableFinished) controller.abort();
  });

  const data = await buildReport({ signal: controller.signal });
  res.json(data);
});
```

## 71: How do you implement graceful shutdown for an HTTP server with open keep-alive connections?

server.close() stops the server from accepting new connections, but idle keep-alive sockets stay open until they time out, so the process does not exit for a while. Call server.closeIdleConnections() to drop idle sockets right away. Tell busy clients to close after their current response by setting the Connection header, and call server.closeAllConnections() once a deadline passes. Exit after the server's close callback runs.

```js
let shuttingDown = false;

app.use((req, res, next) => {
  if (shuttingDown) res.setHeader("Connection", "close");
  next();
});

function shutdown() {
  shuttingDown = true;
  server.close(() => process.exit(0));
  server.closeIdleConnections();
  setTimeout(() => server.closeAllConnections(), 10_000).unref();
}

process.on("SIGTERM", shutdown);
```

## 72: How do you handle SIGTERM in Kubernetes with a preStop hook and a drain period?

Kubernetes removes the pod from Service endpoints and runs the preStop hook at about the same time it starts the shutdown, but load balancers and kube-proxy take a moment to stop routing to the pod. A short preStop sleep, for example 5 to 10 seconds, gives them time to update before the process receives SIGTERM. Set terminationGracePeriodSeconds longer than the sleep plus the time needed to finish in-flight work. Without a SIGTERM handler, Node.js exits immediately and drops active requests.

```yaml
spec:
  terminationGracePeriodSeconds: 40
  containers:
    - name: api
      lifecycle:
        preStop:
          exec:
            command: ["sleep", "8"]
```

## 73: How do you size a database connection pool for a Node.js service?

Start small and measure. Total connections are the pool max multiplied by the number of instances, and that total must stay under the database's connection limit with room for admin tools and migrations. A large pool does not speed things up. It moves the queue into the database, where connections compete for CPU and locks. Watch the time requests spend waiting for a connection, and raise the pool only when that wait is high and the database has spare capacity.

## 74: What happens when you open more connections than the database allows, and how do you prevent it?

PostgreSQL rejects new connections with a "too many clients" error once max_connections is reached. Problems usually show up during deployments, scale-outs and restarts, when many instances open their pools at once. To prevent this, cap the pool size per instance, count the total across all instances, and put a connection pooler such as PgBouncer in front of the database. Add backoff with jitter when reconnecting, so a restarted database does not get a storm of simultaneous connection attempts.

## 75: How do you configure keep-alive for outbound HTTP calls?

Reusing connections avoids a new TCP and TLS handshake on every call. Since Node.js 19, the global HTTP agent keeps connections alive by default, and fetch uses a connection pool as well. For a custom setup, create an agent with keepAlive and a socket limit.

```js
const https = require("node:https");

const agent = new https.Agent({ keepAlive: true, maxSockets: 50 });

https.get("https://api.partner.example/v1/rates", { agent }, (res) => {
  res.resume();
});
```

Keep the client's idle timeout shorter than the server's keep-alive timeout. Otherwise the client may reuse a socket that the server has just closed, which produces intermittent ECONNRESET errors.

## 76: How do you limit concurrent outbound requests to a downstream service?

A socket limit on the agent caps the connections, but requests beyond the limit wait in a queue inside the agent, which can grow without bound. For a strict limit, use a concurrency limiter such as p-limit, or write a small semaphore that rejects work when its queue is full. Pair the limit with a timeout, so a slow downstream service cannot hold queued requests forever. Choose the limit from the downstream's capacity, not from your own.

## 77: How do you set a timeout for fetch?

Pass an AbortSignal to fetch. AbortSignal.timeout(ms) returns a signal that aborts after the given time, and it covers the whole call, including reading the body. Check for a timeout error in the catch block, because the error name differs from a manual abort.

```js
async function getJson(url) {
  const res = await fetch(url, { signal: AbortSignal.timeout(3_000) });
  if (!res.ok) throw new Error(`upstream returned ${res.status}`);
  return res.json();
}
```

## 78: How do you implement retries with exponential backoff and jitter?

Wait longer after each failed attempt, and add random jitter so many clients do not retry at the same moment. Cap the total number of attempts and the maximum delay. Retry only errors that may succeed later, such as timeouts, 503 and 429 responses. Libraries such as p-retry handle this, but the logic is short enough to write directly.

```js
async function withRetry(
  fn,
  { attempts = 4, baseMs = 200, maxMs = 5_000 } = {},
) {
  for (let i = 0; ; i++) {
    try {
      return await fn();
    } catch (err) {
      if (i + 1 >= attempts || !isTransient(err)) throw err;
      const delay = Math.min(maxMs, baseMs * 2 ** i);
      await new Promise((resolve) =>
        setTimeout(resolve, Math.random() * delay),
      );
    }
  }
}
```

The `isTransient` function is your own check for retryable errors, and it should return false for client errors such as 400 and 404.

## 79: How do you implement a circuit breaker in Node.js?

A breaker tracks the outcome of recent calls to a dependency. When failures pass a threshold, it opens and rejects calls immediately. After a cooldown it allows trial calls, and it closes again on success. The opossum package implements this pattern and emits events you can log and graph. Wrap the call once, near the client, so every caller gets the same protection.

```js
const CircuitBreaker = require("opossum");

const breaker = new CircuitBreaker(callInventory, {
  timeout: 2_000,
  errorThresholdPercentage: 50,
  resetTimeout: 10_000,
});

breaker.fallback(() => ({ items: [], stale: true }));

const result = await breaker.fire("sku-42");
```

## 80: How do you protect a cache from a stampede when a popular key expires?

When a hot key expires, many requests miss at once and all hit the database. Mitigations include a per-key lock so only one request rebuilds the value while others wait briefly or get the stale value, probabilistic early refresh that recomputes before expiry, and serving stale data for a short time while a refresh runs in the background. Jitter on TTLs also spreads expirations out.

## 81: How do you implement cache-aside with Redis in Node.js?

Read from Redis first. On a miss, load from the database, store the result with a TTL and return it. Use a single shared client, and set a short command timeout so a Redis outage falls back to the database instead of hanging requests.

```js
const { createClient } = require("redis");

const redis = createClient({ url: process.env.REDIS_URL });
await redis.connect();

async function getProduct(id) {
  const key = `product:${id}`;
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);

  const product = await db.products.findById(id);
  if (product) await redis.set(key, JSON.stringify(product), { EX: 300 });
  return product;
}
```

## 82: How do you invalidate a cache safely?

The most reliable approach is to delete the cached key after the database write, and let the next read repopulate it. Writing the new value into the cache can race with a concurrent read that loaded older data. Combine deletion with a short TTL, so any race heals on its own. For data spread across many keys, use versioned keys or a key prefix that changes on update, instead of trying to find and delete every affected entry.

## 83: What are write-through and write-behind caching, and when do you use them?

In write-through caching, a write goes to the cache and to the database together before the request succeeds. Reads stay fast and the cache stays current, at the cost of slower writes. In write-behind caching, the write goes to the cache first and is saved to the database later, in batches. This makes writes very fast, but data can be lost if the cache fails before the flush. Use write-behind only for data you can rebuild or afford to lose, such as view counters.

## 84: How do you use Cache-Control and ETag headers in a Node.js API?

Cache-Control tells browsers and CDNs how long a response can be reused, for example public, max-age=60. ETag is a fingerprint of the response. The client sends it back in If-None-Match, and the server replies 304 Not Modified when nothing changed, which saves bandwidth. Express computes weak ETags for res.send and res.json by default, so a 304 path needs no extra code. Mark user-specific responses as private, or no-store, so shared caches do not serve them to other users.

## 85: How do you implement a BFF that aggregates several downstream services?

Call the downstream services in parallel with Promise.all or Promise.allSettled, set a timeout on each call, and merge the results into the shape the client needs. Use allSettled for pages that can show partial data, so one failing service does not blank the whole page. Cache the stable parts of the response, and keep the mapping code in one place, so changes in downstream APIs affect only the BFF.

## 86: How do you run an API gateway in front of Node.js microservices?

Route requests by path or host to the right service, and perform checks that every service needs, such as token validation, rate limits and request IDs, once at the edge. Keep the gateway free of business rules. Health checks should remove failing services from routing. Keep the gateway itself stateless and run several copies behind a load balancer. Managed gateways are often the right choice, and a small Node.js proxy can work for a modest number of routes.

## 87: How do you propagate request IDs and trace context across services?

Read an incoming request ID header, such as X-Request-Id, or generate one if it is missing. Pass it on every outbound call, and include it in every log line. For distributed tracing, use the W3C traceparent header, which OpenTelemetry's Node.js SDK propagates automatically for common HTTP clients. Return the request ID in the response, so a user can quote it in a support ticket.

## 88: How does AsyncLocalStorage carry request context through async code?

AsyncLocalStorage keeps a value that follows an async call chain, so you do not have to pass it through every function. Set the store at the start of a request, and read it anywhere the request's async work runs. It is the usual way to attach request IDs or user info to logs without threading arguments through the whole codebase.

```js
const { AsyncLocalStorage } = require("node:async_hooks");

const requestContext = new AsyncLocalStorage();

app.use((req, res, next) => {
  requestContext.run(
    { requestId: req.headers["x-request-id"] ?? crypto.randomUUID() },
    next,
  );
});

function log(message) {
  const ctx = requestContext.getStore();
  console.log(JSON.stringify({ msg: message, requestId: ctx?.requestId }));
}
```

## 89: How do you handle consumer lag and growing backlogs in a Node.js queue consumer?

Track consumer lag, which is the gap between the newest message and the one being processed, and alert on its growth rather than on a single slow message. Scale consumers out up to the number of partitions or the queue's parallelism limit. Raise per-consumer concurrency only when the work is I/O-bound. If the backlog keeps growing, check whether the consumer or a downstream service is the bottleneck before adding more consumers, since more consumers can overload the downstream.

## 90: How do you make a message consumer idempotent?

Messages can arrive more than once, so the consumer must recognize repeats. Store each message's unique ID in a table with a unique constraint, in the same transaction as the side effect. A duplicate then fails the insert and is skipped. For side effects outside the database, such as sending an email, record the attempt first and use the provider's idempotency key where it exists.

## 91: What is a dead-letter queue, and how do Node.js workers use one?

A dead-letter queue (DLQ) receives messages that failed too many times, so they stop blocking the main queue. The worker retries transient failures with a limited count and backoff, then moves the message to the DLQ with the error and the attempt count. Someone or some tool reviews the DLQ and replays messages after the bug is fixed. Alert on DLQ size, because a growing DLQ usually means a deployed bug.

## 92: Why is a Node.js process slow when its CPU usage is low?

The process is waiting on something else. Common causes are a connection pool that is fully used, so requests wait for a free connection, a thread pool that is busy with blocking work, a slow downstream service, DNS lookups that take a long time, or a lock in the database. Look at pool wait metrics, outbound call latency and the active handles and requests reported by the runtime. Low CPU with high latency points to waiting, not to computation.

## 93: How do you find an event loop block in production?

Measure event loop delay with perf_hooks.monitorEventLoopDelay and export it as a metric, then alert when its p99 rises. Once it is high, take a CPU profile or use the diagnostics tools in your APM to find the function that runs long. The node --cpu-prof flag and the inspector can capture profiles, but production profiling adds overhead, so take short captures. Look for synchronous file calls, large JSON parsing and regular expressions with heavy backtracking.

## 94: How do you find a memory leak with heap snapshots?

Take a heap snapshot after the service has warmed up, run the suspected workload for a while, take a second snapshot and compare them in Chrome DevTools. The comparison view shows which object types grew, and the retainers panel shows what keeps each object alive. Use the v8 module's writeHeapSnapshot, or the --heapsnapshot-signal flag, to capture snapshots from a running process. Snapshots pause the process, so take them on a single instance outside peak traffic.

## 95: How do you read a CPU profile or flame graph from a Node.js process?

A CPU profile records which function was on the stack at each sample. In a flame graph, the width of a bar shows the share of time spent in that function and everything it called. Wide bars at the top are the functions that burn CPU themselves, and wide bars lower down are their callers. Start from the widest top-level bars that belong to your code, not from framework internals, and check whether the time is in JSON, regular expressions, crypto or logging.

## 96: How do you set memory limits for a Node.js process in a container?

Give the container a memory limit, and leave headroom above the V8 heap limit, because the heap is only part of the process's memory. Node.js sizes its default heap from the available memory, and recent versions respect container limits. If the heap limit is set too high, the process can be killed by the OOM killer before V8 collects garbage. Watch RSS and heap metrics together to see the real footprint.

## 97: How do you handle unhandled rejections and uncaught exceptions in a service?

Log the error with its context, finish or fail the work that was in progress, and exit so the orchestrator restarts a clean process. Node.js exits by default on an unhandled rejection since version 15, and an uncaught exception leaves the process in an unknown state. Treat the process-level handlers as a last resort for logging and shutdown, not as a way to keep running. Fix the code path that produced the error.

```js
process.on("unhandledRejection", (reason) => {
  logger.error({ err: reason }, "unhandled rejection");
  shutdown(1);
});

process.on("uncaughtException", (err) => {
  logger.fatal({ err }, "uncaught exception");
  shutdown(1);
});
```

## 98: How do you structure a Node.js app so its services can be tested in isolation?

Separate the code that decides something from the code that talks to the outside world. Put business rules in plain functions that take their inputs as arguments, and pass dependencies such as the database client, the clock and the HTTP client into the service constructor or function. Tests can then swap in fakes, and the rules run without a network. Keep the HTTP layer thin, so most logic does not depend on the framework.

## 99: How do you decide between a monolith and microservices for a team of a given size?

Team size and independence matter more than traffic. A small team that works on one product usually moves faster with a modular monolith, because one deployment and one codebase reduce coordination. Consider splitting when several teams block each other on releases, when one part needs very different scaling or reliability, or when ownership boundaries are stable. Splitting before those signals appear adds network calls and operational work without much benefit.

## 100: How do you share code and types between Node.js services without creating a shared-library trap?

Share only stable, narrow things, such as generated API clients from an OpenAPI or protobuf contract, or small utility packages with no business logic. Version the shared package and let each service upgrade on its own schedule. Avoid a shared package that holds the domain model, because every change then forces all services to redeploy together. If two services need the same logic, copying a small amount of code is often cheaper than coupling their release cycles.

# Advanced Questions (101-150)

## 101: How does the V8 garbage collector affect latency in a Node.js service?

V8 has a young generation that is collected often in short scavenges, and an old generation that is collected less often by mark-and-sweep passes. Most GC work runs incrementally or concurrently, so pauses are usually short. Latency spikes come from a high allocation rate, large long-lived object graphs and objects that survive long enough to be promoted to the old generation. Reduce allocations in hot paths, reuse buffers where it is safe, and avoid caching huge object trees in memory. Confirm with GC traces (--trace-gc) or GC performance entries before changing code.

## 102: How does the Node.js heap limit (max-old-space-size) affect a service?

The max-old-space-size flag sets the limit for the V8 old generation, in megabytes. Node.js picks a default from the available memory. If the working set legitimately needs more memory, raising the limit lets the process run. Raising it is also a way to hide a leak until a larger outage. Set the value below the container memory limit, with headroom for native memory, Buffers and thread stacks, so the process hits its own limit and reports an error rather than being killed by the OOM killer.

## 103: What is external memory, and why do Buffers matter for memory use?

External memory is memory that V8 tracks but that lives outside the JavaScript heap, mostly the backing stores of Buffers and typed arrays. process.memoryUsage() reports it as external, and arrayBuffers counts a part of it. Heap metrics can look stable while RSS grows, because large Buffers accumulate outside the heap. Watch these numbers together. Keep Buffer use bounded by streaming, avoid building huge strings or Buffers with repeated Buffer.concat calls in a loop, and release references to big payloads as soon as they are no longer needed.

## 104: How does a Node.js service behave during a sudden traffic spike, and what limits it?

Node.js accepts connections and queues the work in the event loop, so the first symptom of a spike is rising latency rather than errors. CPU saturates, the event loop lag grows and pool queues fill. Then requests start timing out, clients retry, and the extra retries add more load. Memory use can rise with the queued work. The limits are CPU per process, the size of pools, the capacity of downstream services, file descriptors and the listen backlog. Protect the service with autoscaling that reacts early, admission control and load shedding, and bounded queues.

## 105: How do you load test a Node.js service and read the results?

Choose a tool such as k6, Artillery or autocannon, and replay realistic requests against a staging environment with production-like data and dependencies. A closed model, where a fixed number of virtual users loop, slows down when the server slows down, so it hides latency under overload. An open model, where requests arrive at a fixed rate, shows what happens when the offered load exceeds capacity. Look at p95 and p99 latency, error rate and throughput, and find the point where latency bends upward. Watch the event loop lag, pool wait and CPU while the test runs, since they explain where the limit is.

```bash
npx autocannon -c 100 -d 30 http://localhost:3000/api/items
```

## 106: How does Little's Law help size a Node.js service?

Little's Law says that the average number of requests in flight equals the arrival rate multiplied by the average time each request spends in the system. If the service gets 500 requests per second and the average response takes 200 ms, about 100 requests are in flight at any moment. The same idea sizes pools. If each request holds a database connection for 20 ms and the instance handles 200 requests per second, it needs about 4 connections on average, plus headroom for bursts. Use the numbers to set pool sizes and concurrency limits, then confirm with load tests.

## 107: Why does an unbounded in-memory queue cause outages?

If work arrives faster than it is processed, an unbounded queue grows without limit. Memory use climbs, and latency grows with the queue length. Clients time out and retry, so the service spends time on requests whose callers have already left. Eventually the process runs out of memory and crashes, which loses all the queued work at once. Bound every queue, reject new work with 503 when the bound is reached, and give queued tasks a deadline so stale work is dropped instead of processed.

## 108: How do you apply load shedding to a Node.js API?

Load shedding means rejecting some requests early, when the service is overloaded, so the rest can finish in time. Track the number of requests in flight or the event loop lag, and when it passes a threshold, answer with 503 and a Retry-After header. Keep health checks and critical endpoints outside the shedding rules, and shed low-priority traffic first. In Fastify, the @fastify/under-pressure plugin does this based on event loop delay and memory use.

```js
const MAX_IN_FLIGHT = 500;
let inFlight = 0;

app.use((req, res, next) => {
  if (inFlight >= MAX_IN_FLIGHT) {
    res.set("Retry-After", "1");
    return res.status(503).end();
  }
  inFlight++;
  res.once("close", () => {
    inFlight--;
  });
  next();
});
```

## 109: How do you design a rate limiter that stays accurate across many instances?

Keep the counters in a shared store such as Redis, and make each check atomic. A plain GET followed by SET can let concurrent requests all pass, so use INCR for a fixed window, or a Lua script for more complex rules. The shared store adds a network round trip to every request, so measure its latency. Decide what happens when the store is down: fail open to keep the API available, or fail closed to protect the backend. Approximate designs, such as local counters with periodic sync, trade accuracy for speed when exact limits are not required.

```js
async function allowRequest(redis, clientKey, limit, windowSec) {
  const bucket = Math.floor(Date.now() / 1000 / windowSec);
  const key = `rl:${clientKey}:${bucket}`;
  const count = await redis.incr(key);
  if (count === 1) await redis.expire(key, windowSec * 2);
  return count <= limit;
}
```

The INCR and EXPIRE calls are separate commands, so a crash between them leaves a key with no expiry. A Lua script or a single SET with NX and EX avoids that gap.

## 110: What are the failure modes of a sliding window rate limiter built on Redis?

A sliding log stores one sorted-set entry per request, so memory grows with the request rate and the window length. A heavy client can make one hot key that every request touches. Clock differences between application servers can make the window edges disagree, so use Redis's own time, not the local clock. A Redis failover can lose the last writes, which briefly resets counters, and a Redis outage either blocks all traffic or lets it through unchecked. Set expiry on every key so idle clients do not leak memory, and load test the limiter itself.

## 111: How do you return rate limit information to clients with 429 and Retry-After?

Respond with 429 Too Many Requests and a Retry-After header in seconds or as an HTTP date, computed from when the window resets. Many APIs also send RateLimit-Limit, RateLimit-Remaining and RateLimit-Reset headers, which follow an IETF draft and let clients slow down before they hit the limit. Document the limits and the headers, and do not reveal internal details such as the shared store or the rules of other tenants.

## 112: How do you prevent a retry storm?

A retry storm happens when many clients retry at the same time after an outage, or when every layer of a call chain retries. Three layers each retrying three times turn one failed request into 27 calls to the bottom service. Retry at one layer only, or cap retries with a budget, such as allowing retries for at most 10% of requests. Use exponential backoff with jitter, stop retrying when a circuit breaker is open, honor Retry-After, and pass the caller's deadline down so retries stop when the caller has given up.

## 113: How do you handle partial failures when a BFF calls several services?

Decide, for each piece of the response, whether it is required or optional. Call the services in parallel with Promise.allSettled, and return the parts that succeeded along with a clear signal for the parts that did not. Optional sections can fall back to cached or last known values. Only fail the whole response when a required part is missing. Give each call its own timeout, shorter than the overall budget, so one slow service cannot delay the rest.

```js
const [profile, orders, recs] = await Promise.allSettled([
  getProfile(userId),
  getOrders(userId),
  getRecommendations(userId),
]);

res.json({
  profile: profile.status === "fulfilled" ? profile.value : null,
  orders: orders.status === "fulfilled" ? orders.value : [],
  recommendations: recs.status === "fulfilled" ? recs.value : null,
  degraded: recs.status === "rejected",
});
```

## 114: How do you design a timeout budget across a chain of services?

Start with a deadline at the edge, for example two seconds for the whole request. Each hop subtracts its own overhead and passes the remaining time to the next hop, as an absolute deadline or a remaining-time header. Each call uses the smaller of its own default timeout and the remaining budget, and it fails fast when no budget is left. A parent's timeout must be longer than its child's total time, including retries, or the parent gives up while the child is still working.

```js
function callWithBudget(url, deadlineMs) {
  const remaining = deadlineMs - Date.now() - 50;
  if (remaining <= 0) throw new Error("deadline exceeded");
  return fetch(url, { signal: AbortSignal.timeout(Math.min(800, remaining)) });
}
```

## 115: How do you handle a slow dependency that holds connections open?

A slow dependency is harder to survive than a dead one, because its requests stay open for a long time. They hold request handlers, sockets and pool connections, so the service stalls even though its CPU is idle. Set short timeouts, cap the number of concurrent calls to that dependency, and add a circuit breaker that opens on high latency as well as errors. Serve cached or degraded responses while it is unhealthy. Track latency and in-flight count per dependency, so you can see which one is holding the service.

## 116: What is the bulkhead pattern and how do you apply it in Node.js?

The bulkhead pattern isolates resources, so that one failing part cannot exhaust the resources the others need. The name comes from the compartments of a ship. In Node.js, give each dependency its own connection pool, its own concurrency limit or its own worker pool. A slow search service then fills only its own limit, and checkout keeps working. The idea also applies per tenant, so one heavy customer cannot use every slot.

```js
function bulkhead(limit) {
  let active = 0;
  return async function run(fn) {
    if (active >= limit) throw new Error("bulkhead full");
    active++;
    try {
      return await fn();
    } finally {
      active--;
    }
  };
}

const searchBulkhead = bulkhead(20);
const result = await searchBulkhead(() => searchClient.query(term));
```

## 117: How do you design a chat server that scales to hundreds of thousands of connections?

Each open WebSocket uses memory and a file descriptor, so spread connections across many instances behind a load balancer, and raise the file descriptor limit on each host. Keep per-connection work small. Use one shared timer for heartbeats instead of one timer per socket, and batch fan-out so that a message to a large room is written in groups. Route messages through pub/sub or a shard map that tells each gateway which rooms it must deliver. Clients should reconnect with jittered backoff, so a gateway restart does not cause a connection storm.

## 118: How do you guarantee message ordering and delivery in a chat system?

Assign a sequence number per conversation at a single point of writing, such as a partition keyed by conversation ID. Clients display messages in sequence order and drop duplicates by a client-generated message ID. Delivery is usually at-least-once: the server retries until the client acknowledges, and the client dedupes. Exactly-once delivery is expensive and rarely needed, because idempotent handling gives the same user-visible result. When a client reconnects, it asks for everything after its last seen sequence number.

## 119: How do you design a file upload service that supports resumable uploads?

Split the file into parts that upload independently. Object storage multipart uploads do this natively: the client uploads each part, and the server records which parts completed. After a network failure, the client asks which parts are already stored and uploads only the rest. The tus protocol offers a standard for the same idea over HTTP. Add a checksum per part so corrupted parts are detected, and set a lifecycle rule that deletes incomplete uploads after a few days.

## 120: How do you secure a file upload service?

Check the real file type from its content, not from the file extension or the Content-Type header, which the client controls. Enforce a maximum size at the proxy and again in the application. Generate storage keys instead of using client file names, which blocks path traversal. Serve user files from a separate domain, with Content-Disposition set to attachment for anything that could run in a browser, so a malicious file cannot run scripts in your origin. Scan files for malware, remove metadata such as EXIF location data, and run image processing in a worker with limits on pixels and time, to stop decompression bombs.

## 121: How do you design a public API with API keys and per-plan quotas?

Issue keys with a random high-entropy value and store only a hash of it, so a database leak does not expose working keys. Show the key once, and give keys a visible prefix so leaked keys can be found in code scanners. Look up the key by its hash using an index, and attach its plan and scopes to the request. Enforce per-key rate limits and monthly quotas, and record usage asynchronously in batches, so the API does not write to the database on every request. Support key rotation with an overlap period.

## 122: How do you handle backpressure end to end, from the client to the database?

Each hop has to respect the slower side. The client limits in-flight uploads or requests. The server pipes streams with pipeline, so a slow writer pauses the reader. Database exports read rows through a cursor or a query stream instead of loading the full result set. Each layer caps its concurrency and bounds its queues. When pressure keeps building, the service rejects new work early with 503 or 429, instead of letting memory and latency grow.

## 123: How do Node.js stream buffers work internally?

A readable stream keeps an internal buffer, tracked in its state object. In flowing mode, data events fire as chunks arrive, and the stream pauses when its buffer passes the high water mark. In paused mode, the consumer calls read() when it is ready. A writable stream keeps a queue of pending writes and processes them one at a time through the _write method. write() returns false once the buffered length reaches the high water mark. In object mode the limit counts objects, not bytes, so a small object can hold a large amount of memory. Knowing this helps you debug memory growth in pipelines.

## 124: How does the Node.js HTTP server manage keep-alive connections and sockets?

The HTTP server parses requests as they arrive and can reuse a socket for several requests. The keepAliveTimeout setting, 5 seconds by default, controls how long an idle socket stays open. The headersTimeout and requestTimeout settings guard against clients that send data too slowly. The server's keep-alive timeout should be longer than the idle timeout of the load balancer in front of it. Otherwise the load balancer may reuse a socket that Node.js has just closed, and users see intermittent 502 errors. The AWS Application Load Balancer, for example, uses a 60 second idle timeout by default.

## 125: How do you defend a Node.js server against slow clients?

Slow clients can hold sockets open by sending headers one byte at a time, which is known as a slowloris attack, or by reading responses very slowly. Node.js applies headersTimeout and requestTimeout to incoming requests, so tune them rather than turning them off. Put a reverse proxy or load balancer in front to buffer requests and limit connections per IP. For responses, respect backpressure and abort a response when the client stops reading for too long. Limit the size of request bodies and headers, and cap the number of open connections.

## 126: How do you protect Node.js against ReDoS and other event-loop-blocking inputs?

ReDoS happens when a regular expression with nested or overlapping quantifiers takes exponential time on a crafted input, and the event loop is blocked for the whole time. Avoid patterns such as (a+)+ and overlapping alternations in code that handles user input. Cap the input length before running any regex, and test each pattern with a worst-case string. If you need untrusted patterns or strict guarantees, use a linear-time engine such as the RE2 bindings. The same caution applies to very large JSON bodies and to string operations repeated over user data.

## 127: How do you secure service-to-service communication in a Node.js architecture?

Do not trust the internal network. Authenticate every call with short-lived credentials, such as workload identity or OAuth client credentials, and check the audience and scopes on each request. Encrypt traffic with mutual TLS, either through a service mesh or in the application, so both sides prove their identity. Restrict network paths so that only the services that need a dependency can reach it. When a user's request triggers a downstream call, exchange the user's token for a narrower one instead of forwarding the original token.

## 128: How do you handle secrets and configuration in a containerized Node.js service?

Keep secrets out of images and source control. Load them at runtime from a secrets manager such as AWS Secrets Manager or HashiCorp Vault, or from files mounted by the orchestrator. Validate all configuration at startup against a schema, and exit with a clear message when a value is missing or malformed, so problems show up in the deployment and not at the first request. Never log secret values, and use separate secrets for each environment so a leak in staging does not reach production.

```js
const { z } = require("zod");

const env = z
  .object({
    DATABASE_URL: z.string().min(1),
    PORT: z.coerce.number().default(3000),
  })
  .parse(process.env);
```

## 129: How do you run database migrations safely during rolling deployments?

During a rolling deployment, the old and new versions of the app run at the same time, so the schema must work with both. Use the expand and contract pattern. First add new columns as nullable, and deploy code that reads and writes both shapes. Backfill the data, switch reads to the new shape, and drop the old column in a later release. Run migrations as a separate step before the rollout instead of on app startup, because many instances starting at once would race each other. In PostgreSQL, build indexes with CREATE INDEX CONCURRENTLY to avoid locking writes.

## 130: How do you design zero-downtime deployments for a Node.js service?

Combine several mechanisms. Run enough replicas that losing one does not hurt capacity, and roll out with a readiness probe that gates traffic to new instances. Handle SIGTERM with graceful shutdown and a preStop delay so old instances drain. Keep the API and the events backward compatible between versions, so old and new code can coexist. For risky changes, use a canary, meaning a small share of traffic goes to the new version first, and set automatic rollback when the error rate or latency rises. Feature flags let you turn off a new behavior without a redeploy.

## 131: How do you restart cluster workers without dropping requests?

Restart them one at a time. Fork the replacement first, wait until it is listening, then ask the old worker to disconnect. A disconnected worker closes its servers, finishes the requests it already has and exits. Give it a deadline, and kill it if it does not exit in time. Doing it in this order keeps capacity up during the restart.

```js
const cluster = require("node:cluster");

function rollingRestart() {
  const old = Object.values(cluster.workers);
  let i = 0;

  const next = () => {
    if (i >= old.length) return;
    const worker = old[i++];
    const replacement = cluster.fork();
    replacement.once("listening", () => {
      worker.disconnect();
      setTimeout(() => worker.kill(), 10_000).unref();
      next();
    });
  };

  next();
}
```

## 132: How do you design a multi-region deployment for a Node.js service?

Choose between active-passive, where one region serves traffic and another stands by, and active-active, where every region serves users. Route each user to the nearest healthy region with geo DNS or anycast routing. Each region needs its own caches and connection pools, and it should read from a local replica. Writes are the hard part: decide which region owns each piece of data, how replication lag is handled and how conflicts are resolved. Calls between regions add tens to hundreds of milliseconds, so set timeouts with that in mind. Test failover regularly, because an untested failover usually fails.

## 133: How does clock skew break time-based logic in distributed Node.js services?

Clocks on different machines drift apart, so logic that compares timestamps from different hosts can be wrong. Token expiry, lock leases, last-write-wins merges and scheduled jobs can all misbehave. Measure durations with a monotonic clock, such as performance.now(), which does not jump when the system clock changes. Order events with sequence numbers or database-generated timestamps, not with local clocks. Allow a small leeway when validating JWT expiry, and run NTP or chrony on the hosts. For distributed locks, use fencing tokens so that a process that paused for too long cannot overwrite the work of the process that took over.

## 134: How do you design a job scheduler that avoids double execution across instances?

Every instance runs the same scheduler, so the job must be claimed before it runs. A database row with a lease, a PostgreSQL advisory lock taken with pg_try_advisory_lock, or a Redis lock with a TTL all work. Renew the lease while the job runs, so a long job does not lose its lock midway. Another option is to run the schedule from one place, such as a Kubernetes CronJob with concurrencyPolicy set to Forbid. Whatever the mechanism, make the job idempotent, because a lock can still expire or be lost during a network partition.

## 135: What are the trade-offs between serverless functions and long-running Node.js servers?

Serverless functions scale to zero, bill per execution and need no server management. They suit spiky or rare traffic and background tasks. Their costs are cold starts, execution time limits, no memory shared between requests and connection limits to the database, which usually calls for a connection proxy. Long-running servers have predictable latency, can keep caches and connections warm and support WebSockets naturally. They cost money while idle and need capacity planning and patching. Choose by traffic shape and latency needs, and do not be afraid to mix the two.

## 136: How do WebSocket connections affect autoscaling and deployments?

Long-lived connections change the rules. CPU-based autoscaling does not see how many clients an instance holds, so scale on connection count or event loop lag instead. A new instance receives connections only as clients reconnect, which can leave the fleet unbalanced. When an instance is removed or redeployed, its clients must reconnect. Send a close frame with a restart code such as 1012 so clients reconnect with jittered backoff, and roll deployments in small batches so reconnects do not arrive all at once.

## 137: How do you find a memory leak that only appears under load?

Leaks that depend on concurrency often sit in code that runs once per request and is not cleaned up on the error paths. Common examples are a map of pending requests that is not cleared when a request times out, a listener added per request, a connection that is not released when a query throws and a retry queue that keeps failed jobs. Reproduce with a load test while recording heapUsed over time, and take heap snapshots at intervals. Compare the objects that grow with the number of requests served. Fix the error paths with finally blocks and make every per-request resource have a clear owner that releases it.

## 138: How do you test resilience with fault injection in a Node.js system?

Fault injection means deliberately causing failures, such as added latency, error responses, dropped connections or killed processes, and checking that the system behaves as designed. Toxiproxy lets you put latency or resets between a service and its dependency. In Kubernetes, tools such as Chaos Mesh or LitmusChaos inject faults at the pod and network level. Test that timeouts fire, retries are bounded, circuit breakers open and fallbacks serve data. Define the steady-state metrics before the test, and set a rule to stop the experiment when user-facing errors pass a limit. Run these tests in staging first, then in controlled production exercises.

## 139: How do you choose between REST, gRPC and GraphQL for Node.js services?

REST is simple, widely understood and cacheable with HTTP tools, so it suits public APIs and most CRUD work. gRPC uses HTTP/2 and protobuf, which gives strongly typed contracts, compact messages and streaming. It fits internal service-to-service calls, and Node.js supports it through the @grpc/grpc-js package. GraphQL lets each client ask for exactly the fields it needs in one request, which fits a frontend aggregating many sources, such as a BFF. Choose by the consumers and the caching needs, not by trend.

## 140: How does GraphQL affect the event loop, and how do you protect it?

A single GraphQL query can fan out into many resolver calls, and a naive resolver makes one database call per item, which is the N+1 problem. The response can also be huge, and serializing it blocks the event loop. Protect the server with a maximum query depth, a complexity or cost limit, a timeout per request and a list of allowed operations for public clients. Use a DataLoader to batch and cache the lookups inside one request. Cap pagination sizes on every list field.

## 141: How do you design an idempotent order or payment API in Node.js?

The client sends an Idempotency-Key header with each attempt to create the order. Store the key in the database with a unique constraint, together with a hash of the request body and the status of the work. The first request inserts a record marked as in progress, and the work runs. A duplicate with the same key and the same body gets the stored response once the first request finishes, or a 409 while it is still running. The same key with a different body gets a 422, because that is a client bug. Expire keys after a set period, such as 24 hours. Payment providers also accept their own idempotency keys, so pass one through.

## 142: How would you design a real-time notification system?

Event producers publish to a durable bus such as Kafka or a managed topic service. A notification service consumes the events, applies user preferences and deduplicates them. Each channel then has its own queue and worker: in-app notifications go through a WebSocket or SSE gateway, mobile pushes go to APNs and FCM, and emails go to a mail provider. Store every notification in a database so users can read their history and offline users can catch up. Batch low-priority alerts into digests, rate-limit each user, and give every channel its own retries and dead-letter queue. Large audiences need fan-out workers that split the work into batches.

## 143: How do you design a Node.js service that processes millions of events per day?

A million events a day is about 12 events per second on average, but peaks can be many times higher, so design for the peak. Use a partitioned log such as Kafka and run consumers in a consumer group, one per partition. Consumers must be idempotent, and they should write to the database in batches rather than one row at a time. Keep memory bounded with streams and limited concurrency, and measure event loop lag under peak load. Store raw events in cheap storage for replay, and precompute the aggregates that dashboards need instead of querying raw events on each view.

## 144: How do you handle schema evolution for events shared between Node.js services?

Treat events as public contracts. Use a schema registry with Avro, Protobuf or JSON Schema, or put a version in the event type. Make only additive changes, such as new optional fields, and make consumers ignore fields they do not know. Never reuse a field name for a different meaning. When a breaking change is needed, publish the new version alongside the old one for a transition period, and use an upcaster to convert old events for consumers that need the new shape. Contract tests in CI catch breaks before they reach production.

## 145: How do you handle distributed transactions across Node.js microservices with sagas?

A saga splits a business process into local transactions, each in one service. Every step has a compensating action that undoes it, such as releasing reserved stock if the payment fails. In an orchestrated saga, a coordinator tells each service what to do. In a choreographed saga, services react to each other's events. Persist the saga's state so it can resume after a crash, give each step a timeout, and make each step idempotent. Two-phase commit across services is rarely worth its locking cost. Workflow engines such as Temporal have Node.js SDKs that manage this state for you.

## 146: What are the trade-offs of scaling a Node.js deployment on CPU versus custom metrics in an HPA?

CPU is an indirect signal for Node.js. A process uses one core for its JavaScript, so CPU can look low while the event loop is blocked or the service is waiting on I/O. Better signals include event loop utilization, in-flight requests per pod, request rate per pod or, for workers, queue depth. KEDA can scale workers on queue length. Custom metrics need an adapter, such as the Prometheus adapter, add more moving parts and can cause flapping if the metric is noisy. Set stabilization windows so the autoscaler does not scale down too fast and throw away warm capacity.

## 147: How do you diagnose a sudden latency spike across a Node.js fleet?

First decide whether the spike is global or local. A global spike points to a deployment, a configuration change, a dependency or a traffic change. A local spike points to one instance, one zone or one tenant. Line up the latency graph with deploy events, error rates, database latency, pool wait times, event loop lag and GC activity. Use traces to find which span grew. Check the cache hit rate, because a drop there sends load to the database. If one instance is the problem, drain it and inspect it. If a deploy lines up with the spike, roll back first and investigate afterward.

## 148: How do you design observability (metrics, traces and logs) for a Node.js system?

Measure each endpoint with the RED method: request rate, error rate and duration. Measure resources with the USE method: utilization, saturation and errors, which for Node.js includes event loop lag, pool wait and heap size. Write structured JSON logs that carry the request ID and trace ID, and keep debug logs behind a sampling switch. Instrument HTTP, database and outbound calls with OpenTelemetry, sample traces at a rate that fits the budget and propagate the trace context through queues. Alert on SLO burn rate rather than on raw thresholds, and keep metric labels low in cardinality so the metrics store stays affordable.

## 149: How would you migrate a Node.js monolith to microservices without a big-bang rewrite?

Use the strangler fig approach. Put a facade or gateway in front of the monolith, then extract one module at a time behind the same API. Pick modules with few dependencies and frequent changes first. Route a small share of traffic to the new service, compare results, and raise the share as confidence grows. Move data ownership with the service, using a copy, then dual writes or change data capture, then a cutover. Before extracting, make the monolith modular with clear boundaries, and invest in tests and tracing so you can see the effects of each step.

## 150: How would you design a read-heavy URL shortener in Node.js end to end?

The redirect path gets most of the traffic, often a hundred reads for each write, so keep it fast. Serve redirects from a CDN or edge cache, with a Redis layer behind it and a key-value store such as DynamoDB or PostgreSQL as the source. Generate codes from a counter range that each instance reserves, encoded in base62, which avoids collisions without a lookup on every create. Choose 302 for redirects if you want every click to reach your servers for analytics, and 301 if you want browsers to cache them. Record clicks through a queue so analytics never slows a redirect. Rate-limit the create endpoint, scan links for abuse, and run stateless API instances behind a load balancer.
