# System Design with Go Interview Questions and Answers

_Last updated: December 13, 2026_

This file covers 150 system design questions about Go: 50 easy, 50 moderate and 50 advanced. The easy questions cover core concepts such as goroutines, channels, context and the HTTP server, the moderate questions cover patterns, integrations and trade-offs, and the advanced questions cover scale, runtime internals, failure modes and design scenarios. The answers target Go 1.27, the release from August 2026, and note where a feature is newer than Go 1.22.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What does system design with Go mean, and why pick Go for a backend service?](#1-what-does-system-design-with-go-mean-and-why-pick-go-for-a-backend-service)
- [2: What are goroutines and how are they different from OS threads?](#2-what-are-goroutines-and-how-are-they-different-from-os-threads)
- [3: How does the Go scheduler map goroutines onto OS threads?](#3-how-does-the-go-scheduler-map-goroutines-onto-os-threads)
- [4: What is GOMAXPROCS and when should you change it?](#4-what-is-gomaxprocs-and-when-should-you-change-it)
- [5: What is a channel and what are buffered and unbuffered channels?](#5-what-is-a-channel-and-what-are-buffered-and-unbuffered-channels)
- [6: What does a select statement do in a service?](#6-what-does-a-select-statement-do-in-a-service)
- [7: When do you use a channel and when do you use a mutex?](#7-when-do-you-use-a-channel-and-when-do-you-use-a-mutex)
- [8: What is sync.WaitGroup used for?](#8-what-is-syncwaitgroup-used-for)
- [9: What is context.Context and why should it be the first argument of request functions?](#9-what-is-contextcontext-and-why-should-it-be-the-first-argument-of-request-functions)
- [10: How do you pass a deadline or timeout with context?](#10-how-do-you-pass-a-deadline-or-timeout-with-context)
- [11: What is a worker pool and why would you build one?](#11-what-is-a-worker-pool-and-why-would-you-build-one)
- [12: What does the net/http server do for each connection and request?](#12-what-does-the-nethttp-server-do-for-each-connection-and-request)
- [13: Why should you set timeouts on http.Server?](#13-why-should-you-set-timeouts-on-httpserver)
- [14: How does graceful shutdown work with http.Server.Shutdown?](#14-how-does-graceful-shutdown-work-with-httpservershutdown)
- [15: What is database/sql and what does sql.DB represent?](#15-what-is-databasesql-and-what-does-sqldb-represent)
- [16: What do SetMaxOpenConns, SetMaxIdleConns and SetConnMaxLifetime control?](#16-what-do-setmaxopenconns-setmaxidleconns-and-setconnmaxlifetime-control)
- [17: What is errgroup and when do you use it?](#17-what-is-errgroup-and-when-do-you-use-it)
- [18: What is backpressure and how do you apply it in Go?](#18-what-is-backpressure-and-how-do-you-apply-it-in-go)
- [19: What is a rate limiter and what does golang.org/x/time/rate provide?](#19-what-is-a-rate-limiter-and-what-does-golangorgxtimerate-provide)
- [20: What is gRPC and how does it fit into Go services?](#20-what-is-grpc-and-how-does-it-fit-into-go-services)
- [21: What is GOGC?](#21-what-is-gogc)
- [22: What is GOMEMLIMIT?](#22-what-is-gomemlimit)
- [23: What is pprof and what can it profile?](#23-what-is-pprof-and-what-can-it-profile)
- [24: How do you lay out a Go module for a single service?](#24-how-do-you-lay-out-a-go-module-for-a-single-service)
- [25: What is the difference between a package and a module in Go?](#25-what-is-the-difference-between-a-package-and-a-module-in-go)
- [26: What are the cmd and internal directories for?](#26-what-are-the-cmd-and-internal-directories-for)
- [27: What is a data race and how do you detect one?](#27-what-is-a-data-race-and-how-do-you-detect-one)
- [28: What is a goroutine leak and how do you spot one?](#28-what-is-a-goroutine-leak-and-how-do-you-spot-one)
- [29: Why do Go binaries matter for deployment?](#29-why-do-go-binaries-matter-for-deployment)
- [30: Why are Go container images small?](#30-why-are-go-container-images-small)
- [31: What are health checks and readiness probes in a Go service?](#31-what-are-health-checks-and-readiness-probes-in-a-go-service)
- [32: What is structured logging and how does log/slog help?](#32-what-is-structured-logging-and-how-does-logslog-help)
- [33: How do you use log/slog to support observability?](#33-how-do-you-use-logslog-to-support-observability)
- [34: What is an idempotency key and why do APIs need one?](#34-what-is-an-idempotency-key-and-why-do-apis-need-one)
- [35: How does a Go service work behind a load balancer?](#35-how-does-a-go-service-work-behind-a-load-balancer)
- [36: What is httputil.ReverseProxy?](#36-what-is-httputilreverseproxy)
- [37: Where does Go fit when working with message queues?](#37-where-does-go-fit-when-working-with-message-queues)
- [38: What is a circuit breaker and when do you add one?](#38-what-is-a-circuit-breaker-and-when-do-you-add-one)
- [39: What is retry with exponential backoff and jitter?](#39-what-is-retry-with-exponential-backoff-and-jitter)
- [40: What is the difference between horizontal and vertical scaling for a Go service?](#40-what-is-the-difference-between-horizontal-and-vertical-scaling-for-a-go-service)
- [41: Why should Go services be stateless and where should state live?](#41-why-should-go-services-be-stateless-and-where-should-state-live)
- [42: How does context cancellation propagate across goroutines?](#42-how-does-context-cancellation-propagate-across-goroutines)
- [43: What are fan-out and fan-in?](#43-what-are-fan-out-and-fan-in)
- [44: What is the difference between concurrency and parallelism in Go?](#44-what-is-the-difference-between-concurrency-and-parallelism-in-go)
- [45: What is the zero value of sync.Mutex and why is it useful?](#45-what-is-the-zero-value-of-syncmutex-and-why-is-it-useful)
- [46: What is sync.Once and when is it used?](#46-what-is-synconce-and-when-is-it-used)
- [47: What is a pipeline in Go?](#47-what-is-a-pipeline-in-go)
- [48: What is the slow consumer problem with channels?](#48-what-is-the-slow-consumer-problem-with-channels)
- [49: How should you use timers and tickers in long-running services?](#49-how-should-you-use-timers-and-tickers-in-long-running-services)
- [50: How does an in-process cache differ from an external cache like Redis?](#50-how-does-an-in-process-cache-differ-from-an-external-cache-like-redis)

### Moderate Questions (51-100)

- [51: How do you build a worker pool with a bounded queue and a clean stop?](#51-how-do-you-build-a-worker-pool-with-a-bounded-queue-and-a-clean-stop)
- [52: How do you choose the size of a worker pool?](#52-how-do-you-choose-the-size-of-a-worker-pool)
- [53: How do you rate limit requests per client in Go?](#53-how-do-you-rate-limit-requests-per-client-in-go)
- [54: What is the difference between a token bucket and a leaky bucket?](#54-what-is-the-difference-between-a-token-bucket-and-a-leaky-bucket)
- [55: How do you add a request timeout middleware?](#55-how-do-you-add-a-request-timeout-middleware)
- [56: How do you propagate request IDs and trace context through middleware?](#56-how-do-you-propagate-request-ids-and-trace-context-through-middleware)
- [57: How do you write HTTP middleware in Go?](#57-how-do-you-write-http-middleware-in-go)
- [58: How do you handle SIGTERM for graceful shutdown?](#58-how-do-you-handle-sigterm-for-graceful-shutdown)
- [59: How do you finish in-flight work during shutdown in a queue consumer?](#59-how-do-you-finish-in-flight-work-during-shutdown-in-a-queue-consumer)
- [60: How do you size database connection pools when you run many replicas?](#60-how-do-you-size-database-connection-pools-when-you-run-many-replicas)
- [61: How do you use context with database queries?](#61-how-do-you-use-context-with-database-queries)
- [62: How do you avoid N+1 queries in Go services?](#62-how-do-you-avoid-n1-queries-in-go-services)
- [63: How do you run transactions safely with database/sql?](#63-how-do-you-run-transactions-safely-with-databasesql)
- [64: Why do prepared statements matter with a connection pool?](#64-why-do-prepared-statements-matter-with-a-connection-pool)
- [65: How do you build a gRPC server with interceptors?](#65-how-do-you-build-a-grpc-server-with-interceptors)
- [66: How do gRPC deadlines propagate?](#66-how-do-grpc-deadlines-propagate)
- [67: How does gRPC streaming differ from unary calls?](#67-how-does-grpc-streaming-differ-from-unary-calls)
- [68: How do you return errors across gRPC?](#68-how-do-you-return-errors-across-grpc)
- [69: How do you make service-to-service calls with retries safely?](#69-how-do-you-make-service-to-service-calls-with-retries-safely)
- [70: Why should you reuse an http.Client instead of creating one per request?](#70-why-should-you-reuse-an-httpclient-instead-of-creating-one-per-request)
- [71: How do you tune http.Transport for an upstream service?](#71-how-do-you-tune-httptransport-for-an-upstream-service)
- [72: What happens when you forget to close an HTTP response body?](#72-what-happens-when-you-forget-to-close-an-http-response-body)
- [73: How do you aggregate several upstream calls for one request?](#73-how-do-you-aggregate-several-upstream-calls-for-one-request)
- [74: How do you limit concurrency in errgroup?](#74-how-do-you-limit-concurrency-in-errgroup)
- [75: How do you build a job queue on a database table?](#75-how-do-you-build-a-job-queue-on-a-database-table)
- [76: How do you consume from Kafka or NATS in Go while keeping order?](#76-how-do-you-consume-from-kafka-or-nats-in-go-while-keeping-order)
- [77: How do you design a reverse proxy with timeouts and buffering?](#77-how-do-you-design-a-reverse-proxy-with-timeouts-and-buffering)
- [78: What is sync.Pool and when does it help?](#78-what-is-syncpool-and-when-does-it-help)
- [79: How do you reduce allocations in a hot path?](#79-how-do-you-reduce-allocations-in-a-hot-path)
- [80: How do you read a CPU profile to find a bottleneck?](#80-how-do-you-read-a-cpu-profile-to-find-a-bottleneck)
- [81: How do you diagnose heap growth with heap profiles?](#81-how-do-you-diagnose-heap-growth-with-heap-profiles)
- [82: How do you read a goroutine dump?](#82-how-do-you-read-a-goroutine-dump)
- [83: How do you use the execution tracer?](#83-how-do-you-use-the-execution-tracer)
- [84: How do you test concurrent code?](#84-how-do-you-test-concurrent-code)
- [85: How do you load configuration in a Go service?](#85-how-do-you-load-configuration-in-a-go-service)
- [86: How do you avoid import cycles in a large Go service?](#86-how-do-you-avoid-import-cycles-in-a-large-go-service)
- [87: Why define interfaces on the consumer side?](#87-why-define-interfaces-on-the-consumer-side)
- [88: How do you design a storage abstraction for testing?](#88-how-do-you-design-a-storage-abstraction-for-testing)
- [89: When is sync/atomic enough without a mutex?](#89-when-is-syncatomic-enough-without-a-mutex)
- [90: How do you implement a cache with a TTL and singleflight?](#90-how-do-you-implement-a-cache-with-a-ttl-and-singleflight)
- [91: How do you prevent cache stampedes?](#91-how-do-you-prevent-cache-stampedes)
- [92: When do you use in-process channels versus a message broker?](#92-when-do-you-use-in-process-channels-versus-a-message-broker)
- [93: How do you handle time and clocks in distributed Go services?](#93-how-do-you-handle-time-and-clocks-in-distributed-go-services)
- [94: How do you implement JWT authentication middleware safely?](#94-how-do-you-implement-jwt-authentication-middleware-safely)
- [95: How do you set a memory limit for a container with GOMEMLIMIT?](#95-how-do-you-set-a-memory-limit-for-a-container-with-gomemlimit)
- [96: How do you choose between Go and Node.js for an I/O heavy API?](#96-how-do-you-choose-between-go-and-nodejs-for-an-io-heavy-api)
- [97: How do CPU-bound and I/O-bound work differ between Go and Node.js?](#97-how-do-cpu-bound-and-io-bound-work-differ-between-go-and-nodejs)
- [98: How does Go compare with Node.js for real-time WebSocket servers?](#98-how-does-go-compare-with-nodejs-for-real-time-websocket-servers)
- [99: How do you run database migrations in a Go service deployment?](#99-how-do-you-run-database-migrations-in-a-go-service-deployment)
- [100: How do you version a REST or gRPC API in Go?](#100-how-do-you-version-a-rest-or-grpc-api-in-go)

### Advanced Questions (101-150)

- [101: How would you design a URL shortener in Go?](#101-how-would-you-design-a-url-shortener-in-go)
- [102: How do you generate short codes without collisions across instances?](#102-how-do-you-generate-short-codes-without-collisions-across-instances)
- [103: How do you keep redirect latency low for a URL shortener at scale?](#103-how-do-you-keep-redirect-latency-low-for-a-url-shortener-at-scale)
- [104: How would you design a real-time bidding service in Go?](#104-how-would-you-design-a-real-time-bidding-service-in-go)
- [105: How do you meet a tight p99 deadline on a bidding path?](#105-how-do-you-meet-a-tight-p99-deadline-on-a-bidding-path)
- [106: How do you avoid GC pauses and allocation churn in a bidding hot path?](#106-how-do-you-avoid-gc-pauses-and-allocation-churn-in-a-bidding-hot-path)
- [107: How would you design a rate limiter shared across instances?](#107-how-would-you-design-a-rate-limiter-shared-across-instances)
- [108: How would you design a reverse proxy or API gateway for 100k connections?](#108-how-would-you-design-a-reverse-proxy-or-api-gateway-for-100k-connections)
- [109: How does the Go runtime handle many idle connections?](#109-how-does-the-go-runtime-handle-many-idle-connections)
- [110: How do you protect a Go server from slow-client attacks?](#110-how-do-you-protect-a-go-server-from-slow-client-attacks)
- [111: What goes wrong when a goroutine blocks forever on a channel?](#111-what-goes-wrong-when-a-goroutine-blocks-forever-on-a-channel)
- [112: How do you avoid deadlocks with locks and channels?](#112-how-do-you-avoid-deadlocks-with-locks-and-channels)
- [113: What is false sharing and why does it matter in Go?](#113-what-is-false-sharing-and-why-does-it-matter-in-go)
- [114: What does the Go memory model guarantee for channels and mutexes?](#114-what-does-the-go-memory-model-guarantee-for-channels-and-mutexes)
- [115: How does the Go garbage collector work?](#115-how-does-the-go-garbage-collector-work)
- [116: How do GOGC and GOMEMLIMIT interact in containers?](#116-how-do-gogc-and-gomemlimit-interact-in-containers)
- [117: How do you diagnose a memory leak in production?](#117-how-do-you-diagnose-a-memory-leak-in-production)
- [118: What are the trade-offs of many goroutines versus a fixed worker pool?](#118-what-are-the-trade-offs-of-many-goroutines-versus-a-fixed-worker-pool)
- [119: How do you design backpressure through a pipeline of stages?](#119-how-do-you-design-backpressure-through-a-pipeline-of-stages)
- [120: How do you shed load in a Go service?](#120-how-do-you-shed-load-in-a-go-service)
- [121: How would you design a multi-region deployment for a Go service with state?](#121-how-would-you-design-a-multi-region-deployment-for-a-go-service-with-state)
- [122: How do you stop user input from causing goroutine explosions?](#122-how-do-you-stop-user-input-from-causing-goroutine-explosions)
- [123: How do you handle partial failures in a fan-out call with hedged requests?](#123-how-do-you-handle-partial-failures-in-a-fan-out-call-with-hedged-requests)
- [124: How does cgo affect Go builds and performance?](#124-how-does-cgo-affect-go-builds-and-performance)
- [125: How do you secure a Go HTTP service?](#125-how-do-you-secure-a-go-http-service)
- [126: How do you prevent SQL injection with database/sql?](#126-how-do-you-prevent-sql-injection-with-databasesql)
- [127: How do you handle secrets in a Go service?](#127-how-do-you-handle-secrets-in-a-go-service)
- [128: How do you design a schema and access pattern for high write throughput?](#128-how-do-you-design-a-schema-and-access-pattern-for-high-write-throughput)
- [129: How do you get exactly-once processing from a message queue in Go?](#129-how-do-you-get-exactly-once-processing-from-a-message-queue-in-go)
- [130: How do you implement a transactional outbox in Go?](#130-how-do-you-implement-a-transactional-outbox-in-go)
- [131: How do you implement a saga across services in Go?](#131-how-do-you-implement-a-saga-across-services-in-go)
- [132: What happens when the database connection pool is exhausted?](#132-what-happens-when-the-database-connection-pool-is-exhausted)
- [133: How do you tune GOMAXPROCS for containers with CPU limits?](#133-how-do-you-tune-gomaxprocs-for-containers-with-cpu-limits)
- [134: How do you run a Go service in Kubernetes with proper termination?](#134-how-do-you-run-a-go-service-in-kubernetes-with-proper-termination)
- [135: How do you decide whether to split a monolith into Go microservices?](#135-how-do-you-decide-whether-to-split-a-monolith-into-go-microservices)
- [136: How do you evolve protobuf schemas safely?](#136-how-do-you-evolve-protobuf-schemas-safely)
- [137: How does the JSON v2 change in Go 1.27 affect API services?](#137-how-does-the-json-v2-change-in-go-127-affect-api-services)
- [138: How do generic methods in Go 1.27 change library design?](#138-how-do-generic-methods-in-go-127-change-library-design)
- [139: How do you detect goroutine leaks in production with Go 1.27?](#139-how-do-you-detect-goroutine-leaks-in-production-with-go-127)
- [140: How would you design a cron-style job scheduler across many instances without double runs?](#140-how-would-you-design-a-cron-style-job-scheduler-across-many-instances-without-double-runs)
- [141: How do clock skew and timeouts affect distributed Go services?](#141-how-do-clock-skew-and-timeouts-affect-distributed-go-services)
- [142: How do you design observability for a Go service?](#142-how-do-you-design-observability-for-a-go-service)
- [143: How do you scale long polling or server-sent events in Go?](#143-how-do-you-scale-long-polling-or-server-sent-events-in-go)
- [144: How would you design a WebSocket chat service for 100k concurrent connections?](#144-how-would-you-design-a-websocket-chat-service-for-100k-concurrent-connections)
- [145: How do you run canary and blue-green releases with database migrations?](#145-how-do-you-run-canary-and-blue-green-releases-with-database-migrations)
- [146: How would you design a log ingestion pipeline in Go?](#146-how-would-you-design-a-log-ingestion-pipeline-in-go)
- [147: How do HTTP/2 and connection reuse work behind a load balancer?](#147-how-do-http2-and-connection-reuse-work-behind-a-load-balancer)
- [148: How do you debug a production latency spike in a Go service?](#148-how-do-you-debug-a-production-latency-spike-in-a-go-service)
- [149: What failure modes appear during a deploy of a Go service, and how do you prevent them?](#149-what-failure-modes-appear-during-a-deploy-of-a-go-service-and-how-do-you-prevent-them)
- [150: How would you decide between Go and Rust for a new high-throughput component?](#150-how-would-you-decide-between-go-and-rust-for-a-new-high-throughput-component)

---

# Easy Questions (1-50)

## 1: What does system design with Go mean, and why pick Go for a backend service?

System design with Go means choosing how to split work across goroutines, processes and machines, and how the services talk to each other, using Go's features. Go is a good fit for network services because it compiles to a single static binary, starts quickly, has cheap concurrency built into the language, and ships with a production-ready HTTP server and a race detector. The trade-off is a simpler type system and fewer libraries for things like rich domain modeling, so you design more of the structure yourself.

## 2: What are goroutines and how are they different from OS threads?

A goroutine is a function running concurrently with other functions, started with the `go` keyword. Its stack starts small, around 2 KB, and grows as needed, so a program can run hundreds of thousands of them. An OS thread has a fixed stack of about 1 to 8 MB and is scheduled by the kernel, which makes thousands of threads expensive.

```go
go func(id int) {
    fmt.Println("worker", id)
}(i)
```

## 3: How does the Go scheduler map goroutines onto OS threads?

Go uses an M:N scheduler. Many goroutines (G) run on a smaller set of OS threads (M), and each thread that can run Go code holds a processor (P) with a local run queue. When a goroutine blocks on a channel, a lock or the network, the scheduler parks it and runs another goroutine on the same thread, so the thread is not wasted. Work stealing lets idle processors take goroutines from busy ones.

## 4: What is GOMAXPROCS and when should you change it?

GOMAXPROCS sets how many OS threads can execute Go code at the same time. It defaults to the number of CPUs visible to the process. Since Go 1.25, the runtime respects container CPU limits (cgroups) when it sets the default, so a pod limited to 2 CPUs on a 64-core node gets 2. You rarely need to change it; set it explicitly only when the runtime cannot see the real limit.

## 5: What is a channel and what are buffered and unbuffered channels?

A channel is a typed pipe that lets goroutines send and receive values. An unbuffered channel (`make(chan int)`) blocks the sender until a receiver is ready, so it also synchronizes the two goroutines. A buffered channel (`make(chan int, 10)`) lets up to 10 values wait in the channel before a send blocks.

```go
jobs := make(chan int, 10)
go func() {
    for j := range jobs {
        fmt.Println("job", j)
    }
}()
jobs <- 1
close(jobs)
```

## 6: What does a select statement do in a service?

`select` waits on several channel operations at once and runs the first one that is ready. If more than one is ready, it picks one at random. A common service pattern is to wait for either a result or a context cancellation, so a slow call never holds a goroutine forever.

```go
select {
case res := <-resultCh:
    return res, nil
case <-ctx.Done():
    return nil, ctx.Err()
}
```

## 7: When do you use a channel and when do you use a mutex?

Use channels to pass ownership of data or to coordinate work between goroutines, such as a pipeline or a job queue. Use a `sync.Mutex` to guard shared state that several goroutines read and write, such as a map of cached values or a counter. The Go proverb is to share memory by communicating, but a mutex is often simpler and faster for plain shared state.

## 8: What is sync.WaitGroup used for?

A `sync.WaitGroup` waits until a set of goroutines finishes. You call `Add` before starting each goroutine, `Done` when it ends, and `Wait` to block until the counter reaches zero. Since Go 1.25 you can also use `wg.Go(func() { ... })`, which calls `Add` and `Done` for you.

```go
var wg sync.WaitGroup
for _, url := range urls {
    wg.Go(func() {
        fetch(url)
    })
}
wg.Wait()
```

## 9: What is context.Context and why should it be the first argument of request functions?

`context.Context` carries a cancellation signal, a deadline and request-scoped values across API boundaries and goroutines. Passing it as the first argument makes cancellation flow from the request into the database call, the outgoing HTTP call and every goroutine started for that request. Go convention is to name it `ctx` and never store it in a struct field.

## 10: How do you pass a deadline or timeout with context?

Use `context.WithTimeout` for a duration or `context.WithDeadline` for a fixed time. Always call the returned `cancel` function, usually with `defer`, so the timer and resources are released early when the work finishes.

```go
ctx, cancel := context.WithTimeout(r.Context(), 2*time.Second)
defer cancel()

rows, err := db.QueryContext(ctx, "SELECT id FROM users LIMIT 10")
```

## 11: What is a worker pool and why would you build one?

A worker pool is a fixed number of goroutines that read jobs from a shared channel and process them. It caps concurrency, so a burst of requests cannot start unlimited work, exhaust database connections or run the process out of memory. Each worker runs the same loop until the channel closes or the context is cancelled.

## 12: What does the net/http server do for each connection and request?

The `http.Server` accepts a connection and starts one goroutine per connection. That goroutine reads requests one at a time for HTTP/1.1, or many at once for HTTP/2, and calls your handler for each request in its own goroutine. This model is why a blocked handler only holds its own goroutine, but it also means that unlimited connections can use unlimited goroutines unless you add limits at the edge.

## 13: Why should you set timeouts on http.Server?

The zero value of `http.Server` has no timeouts, so a slow or malicious client can hold a connection open indefinitely. Set `ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout` and `IdleTimeout` to bound each phase. `ReadHeaderTimeout` is the most important one, because it stops slowloris-style attacks that send headers one byte at a time.

```go
srv := &http.Server{
    Addr:              ":8080",
    Handler:           mux,
    ReadHeaderTimeout: 5 * time.Second,
    ReadTimeout:       15 * time.Second,
    WriteTimeout:      30 * time.Second,
    IdleTimeout:       60 * time.Second,
}
```

## 14: How does graceful shutdown work with http.Server.Shutdown?

`Shutdown(ctx)` closes the listeners, stops accepting new connections and waits for active requests to finish. If the context expires first, it returns the context error, and you can then call `Close` to force the rest closed. Call it from the signal handler, after `ListenAndServe` returns `http.ErrServerClosed`.

## 15: What is database/sql and what does sql.DB represent?

`database/sql` is the standard library interface for SQL databases. You pick a driver, such as `github.com/jackc/pgx/v5/stdlib` for PostgreSQL, and open a handle with `sql.Open`. The `*sql.DB` value is not one connection. It is a pool that is safe for concurrent use, and it opens and reuses connections as queries run, so you create it once at startup and share it.

## 16: What do SetMaxOpenConns, SetMaxIdleConns and SetConnMaxLifetime control?

`SetMaxOpenConns` caps the total number of connections the pool opens to the database. `SetMaxIdleConns` sets how many idle connections stay open for reuse. `SetConnMaxLifetime` closes connections after a set age, which helps when a load balancer or a database failover drops old connections. Without a cap on open connections, a traffic spike can open more connections than the database allows.

```go
db.SetMaxOpenConns(25)
db.SetMaxIdleConns(25)
db.SetConnMaxLifetime(30 * time.Minute)
db.SetConnMaxIdleTime(5 * time.Minute)
```

## 17: What is errgroup and when do you use it?

`errgroup.Group` from `golang.org/x/sync/errgroup` runs a set of goroutines and returns the first non-nil error. Its `WithContext` variant cancels a shared context as soon as one goroutine fails, so the others can stop early. Use it for fan-out work such as calling three upstream services for one request.

```go
g, ctx := errgroup.WithContext(ctx)
g.Go(func() error { return fetchUser(ctx, id) })
g.Go(func() error { return fetchOrders(ctx, id) })
if err := g.Wait(); err != nil {
    return err
}
```

## 18: What is backpressure and how do you apply it in Go?

Backpressure means a slow consumer slows down the producer, instead of letting work pile up in memory. In Go, a bounded channel gives you this for free: once the buffer is full, a send blocks. For HTTP, you can return `429 Too Many Requests` or `503 Service Unavailable` when a queue is full, so the caller learns to slow down.

## 19: What is a rate limiter and what does golang.org/x/time/rate provide?

A rate limiter caps how many operations run in a time window, such as 100 requests per second per client. The `golang.org/x/time/rate` package provides a token bucket limiter, `rate.NewLimiter(rate.Limit(10), 20)`, which allows 10 events per second with bursts up to 20. Call `Allow()` to check without waiting, or `Wait(ctx)` to block until a token is free.

## 20: What is gRPC and how does it fit into Go services?

gRPC is a remote procedure call framework that runs over HTTP/2 and uses Protocol Buffers for messages. You describe the service in a `.proto` file and generate Go code with `protoc` and the Go plugins. Go services use the `google.golang.org/grpc` package for both the server and the client, and gRPC is a good choice for internal service-to-service calls where you want typed contracts and streaming.

## 21: What is GOGC?

GOGC controls how much the heap may grow before the garbage collector runs. The default is 100, which means a new collection starts when the heap has grown 100 percent over the live heap after the last collection. Lower values collect more often and use less memory, while higher values trade memory for less GC work.

## 22: What is GOMEMLIMIT?

GOMEMLIMIT sets a soft limit on the total memory the Go runtime uses, such as `GOMEMLIMIT=900MiB`. When the process gets close to the limit, the garbage collector runs more often to stay under it. It is a soft limit, so the program can still exceed it if live memory is larger than the limit. Set it a little below your container memory limit to avoid out-of-memory kills.

## 23: What is pprof and what can it profile?

`pprof` is the profiling tool in the `runtime/pprof` and `net/http/pprof` packages. It can profile CPU time, heap allocations, goroutine stacks, blocking on mutexes and channels, and mutex contention. Import `net/http/pprof` on a separate, internal port, then inspect the data with `go tool pprof`, for example `go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30`.

## 24: How do you lay out a Go module for a single service?

Keep one `go.mod` at the repository root, put the entry point in `cmd/<service-name>/main.go`, and keep the rest of the code in packages under `internal/`. A small service can use packages such as `internal/http`, `internal/store` and `internal/config`. Keep `main.go` short: it reads config, wires dependencies together and starts the server.

## 25: What is the difference between a package and a module in Go?

A package is a directory of `.go` files that share one `package` name and are compiled together. A module is a collection of packages that share one `go.mod` file, a module path such as `example.com/shop`, and a version. You import packages by their path inside the module, such as `example.com/shop/internal/store`, and you publish or version the whole module as one unit.

## 26: What are the cmd and internal directories for?

The `cmd` directory holds one folder per binary, so a repository can build an API server, a worker and a migration tool from the same module. The `internal` directory is enforced by the compiler: packages under `internal/` can only be imported by code in the parent tree. Use it to keep implementation details private without publishing them as a public API.

## 27: What is a data race and how do you detect one?

A data race happens when two goroutines access the same memory at the same time and at least one access is a write, with no synchronization between them. Go's race detector finds these at runtime. Run tests with `go test -race ./...` and run the service under load in staging with `go run -race` or a race-enabled build. The detector only reports races that actually execute, so it needs realistic test traffic.

## 28: What is a goroutine leak and how do you spot one?

A goroutine leak happens when a goroutine waits forever, usually on a channel send or receive that nothing will ever complete. Each leaked goroutine keeps its stack and everything it references alive, so memory grows slowly over days. Spot it by watching the goroutine count as a metric and by taking a goroutine profile with pprof, which groups goroutines by the line where they are blocked.

## 29: Why do Go binaries matter for deployment?

Go compiles to a native binary that bundles the runtime and most dependencies. By default, the `net` and `os/user` packages use pure Go implementations, so `CGO_ENABLED=0 go build` produces a static binary with no libc dependency. You can copy that one file into a minimal image, which makes deploys fast and reduces the attack surface.

## 30: Why are Go container images small?

A static Go binary needs no interpreter, package manager or runtime installed in the image. A multi-stage Dockerfile builds the binary in a golang image, then copies only the binary into `scratch` or `gcr.io/distroless/static`, which often gives an image of 10 to 20 MB. Smaller images pull faster, have fewer CVEs to patch and start quicker.

## 31: What are health checks and readiness probes in a Go service?

A liveness check tells the orchestrator that the process is running and should not be restarted. A readiness check tells the load balancer whether the instance can take traffic, which should include a database ping with a short timeout. Keep the liveness handler simple, because a slow dependency should not cause restarts. Expose both on separate paths such as `/healthz` and `/readyz`.

## 32: What is structured logging and how does log/slog help?

Structured logging writes each log line as key-value pairs, usually JSON, so log systems can filter and aggregate by field. The `log/slog` package, added in Go 1.21, provides a standard API with levels and handlers. Use `slog.New(slog.NewJSONHandler(os.Stdout, nil))` in production and attach request fields with `logger.With`.

## 33: How do you use log/slog to support observability?

Create a logger once at startup, add common fields such as service name and version, and pass a child logger with request fields into each request. Log the request ID, user ID and error on every failure, but keep the message text stable so you can search for it. Pair logs with metrics and traces, because logs explain one event while metrics show the trend.

```go
logger := slog.New(slog.NewJSONHandler(os.Stdout, nil)).With("service", "orders")
logger.Info("order created", "order_id", id, "latency_ms", ms)
```

## 34: What is an idempotency key and why do APIs need one?

An idempotency key is a unique value a client sends with a request so the server can recognize a retry of the same operation. Clients retry after timeouts, so without a key a payment or order can be created twice. The server stores the key with the result for a period, and returns the stored result when the same key arrives again.

## 35: How does a Go service work behind a load balancer?

A load balancer spreads requests across several instances of the same service. Go services work well behind one because they are stateless, so any instance can handle any request. Make sure the server responds to health checks quickly, honors `Shutdown` so it drains connections on deploys, and reads the client IP from the `X-Forwarded-For` header only when the load balancer is trusted.

## 36: What is httputil.ReverseProxy?

`net/http/httputil.ReverseProxy` is a standard library reverse proxy. You give it a target URL and it forwards requests, streams the response back and handles hop-by-hop headers. Set its `Transport` with timeouts and a connection limit, and use the `Rewrite` function to change the request before it is sent.

```go
target, _ := url.Parse("http://inventory:8080")
proxy := httputil.NewSingleHostReverseProxy(target)
http.Handle("/inventory/", http.StripPrefix("/inventory", proxy))
```

## 37: Where does Go fit when working with message queues?

Go services often act as producers that publish events or as consumers that read them. A consumer usually runs a worker pool that pulls messages, processes each one under a context with a timeout, and acknowledges it only after the work is saved. Clients for brokers such as Kafka, NATS and RabbitMQ are available as Go libraries, and the consumer loop is the part you design for failures.

## 38: What is a circuit breaker and when do you add one?

A circuit breaker stops calls to a dependency that is failing, so the caller fails fast instead of waiting on timeouts. It has three states: closed (calls pass), open (calls fail immediately) and half-open (a few trial calls test recovery). Add one around calls to services that can slow down or fail, and pair it with a timeout. Libraries such as `github.com/sony/gobreaker` provide a ready implementation.

## 39: What is retry with exponential backoff and jitter?

A retry with exponential backoff waits longer after each failed attempt, such as 100 ms, 200 ms, 400 ms. Jitter adds a random amount to each wait so many clients do not retry at the same moment and overload the dependency again. Retry only errors that are safe to repeat, such as timeouts and 503 responses, and cap the total number of attempts.

## 40: What is the difference between horizontal and vertical scaling for a Go service?

Vertical scaling gives one instance more CPU and memory, which Go handles well because the scheduler uses all available cores. Horizontal scaling runs more instances behind a load balancer, which adds fault tolerance and lets you scale past the largest machine. Most Go services start vertical and move to horizontal when they need redundancy or more capacity than one machine provides.

## 41: Why should Go services be stateless and where should state live?

A stateless service keeps no request data in its memory between requests, so any instance can serve any call and instances can be added, removed or restarted freely. State belongs in a database, a cache such as Redis, or an object store. A small amount of in-process state, such as a connection pool or a config snapshot, is fine as long as losing it does not lose data.

## 42: How does context cancellation propagate across goroutines?

When a parent context is cancelled, every context derived from it is cancelled too, and each one closes its `Done` channel. Goroutines that select on `ctx.Done()` or pass the context to a library call see the cancellation and return. Cancellation is cooperative, so a goroutine that ignores its context keeps running until it finishes its own work.

## 43: What are fan-out and fan-in?

Fan-out starts several goroutines that read from the same input channel, so the work runs in parallel. Fan-in merges the output of those goroutines back into one channel. Together they form a common parallel pipeline, such as reading thousands of URLs with 10 workers and collecting the results in one place.

## 44: What is the difference between concurrency and parallelism in Go?

Concurrency is about structuring a program as many independent tasks that can make progress, and parallelism is about running those tasks at the same instant on several cores. Go gives you concurrency with goroutines and channels, and parallelism comes from running on multiple cores with GOMAXPROCS above 1. A single-core program can still be concurrent.

## 45: What is the zero value of sync.Mutex and why is it useful?

The zero value of `sync.Mutex` is an unlocked mutex, so you can declare `var mu sync.Mutex` inside a struct and use it without a constructor. This makes it easy to embed a lock next to the data it guards. Never copy a struct that contains a mutex after first use, because `go vet` will flag the copy and the copied lock will not match the original.

## 46: What is sync.Once and when is it used?

`sync.Once` runs a function exactly once, even when many goroutines call `Do` at the same time. Other callers wait until the first call finishes. It is a good fit for lazy initialization of a shared client, such as opening a database handle the first time a handler needs it.

## 47: What is a pipeline in Go?

A pipeline is a chain of stages connected by channels, where each stage reads from its input channel, does work and sends to its output channel. Each stage runs in its own goroutine and closes its output when its input is exhausted. Pipelines keep memory bounded when each channel has a small buffer, because a slow stage slows all earlier stages.

## 48: What is the slow consumer problem with channels?

A slow consumer can make a producer block, and if the channel is unbounded or the producer uses a large buffer, memory grows with the backlog. The usual fix is a bounded channel, a timeout on the send with `select`, or dropping work that is no longer useful. Decide which of these a service should do before the queue fills, not after.

## 49: How should you use timers and tickers in long-running services?

`time.NewTicker` fires repeatedly, and you must call `Stop` when you are done or it leaks. `time.NewTimer` fires once. In a loop, avoid `time.After` in a hot path because each call creates a timer that is only released when it fires. Put the ticker in a goroutine that also selects on `ctx.Done()`, so it exits with the service.

```go
ticker := time.NewTicker(10 * time.Second)
defer ticker.Stop()
for {
    select {
    case <-ticker.C:
        flushMetrics()
    case <-ctx.Done():
        return
    }
}
```

## 50: How does an in-process cache differ from an external cache like Redis?

An in-process cache, such as a map with a mutex or a library like `github.com/dgraph-io/ristretto`, is the fastest option because a lookup is a memory access with no network hop. Its drawback is that each instance has its own copy, so caches can disagree and a deploy empties them. An external cache like Redis is shared by all instances and survives restarts, at the cost of a network call per lookup.

# Moderate Questions (51-100)

## 51: How do you build a worker pool with a bounded queue and a clean stop?

Create a buffered job channel with a fixed size, start N workers that range over it, and have each worker exit when the channel closes or the context is done. Submit work with a `select` that also watches the context, so producers do not block forever during shutdown. Close the job channel from the producer side only, after all submissions finish, and wait for the workers with a `sync.WaitGroup`.

```go
func runPool(ctx context.Context, n int, jobs <-chan Job) {
    var wg sync.WaitGroup
    for i := 0; i < n; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for {
                select {
                case j, ok := <-jobs:
                    if !ok {
                        return
                    }
                    handle(ctx, j)
                case <-ctx.Done():
                    return
                }
            }
        }()
    }
    wg.Wait()
}
```

## 52: How do you choose the size of a worker pool?

For CPU-bound work, start near GOMAXPROCS, because more workers only add scheduling overhead. For I/O-bound work, such as calls to a database or an upstream API, the right size depends on the downstream limit, so size it from the connection pool or the rate the dependency can accept. Measure throughput and p99 latency at a few sizes under realistic load, then pick the smallest size that reaches your target.

## 53: How do you rate limit requests per client in Go?

Keep a map from client key (API key or IP address) to a `*rate.Limiter`, guarded by a mutex or a `sync.Map`, and remove idle entries with a background sweep so the map does not grow forever. Check each request with `limiter.Allow()` in middleware and return `429` with a `Retry-After` header when it fails. For a limit shared across instances, use a central store instead.

```go
func limit(next http.Handler) http.Handler {
    var mu sync.Mutex
    limiters := map[string]*rate.Limiter{}
    get := func(key string) *rate.Limiter {
        mu.Lock()
        defer mu.Unlock()
        l, ok := limiters[key]
        if !ok {
            l = rate.NewLimiter(rate.Limit(20), 40)
            limiters[key] = l
        }
        return l
    }
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        if !get(r.RemoteAddr).Allow() {
            http.Error(w, "too many requests", http.StatusTooManyRequests)
            return
        }
        next.ServeHTTP(w, r)
    })
}
```

## 54: What is the difference between a token bucket and a leaky bucket?

A token bucket adds tokens at a steady rate up to a maximum size, and each request spends one token, so it allows short bursts up to the bucket size. A leaky bucket processes requests at a fixed output rate and queues the rest, which smooths traffic but adds latency. Most HTTP APIs use a token bucket because clients often send bursts and can tolerate them.

## 55: How do you add a request timeout middleware?

Wrap the handler with a function that creates a context with a timeout, replaces the request's context and calls the next handler. Handlers and downstream calls must read `r.Context()` for the timeout to take effect. The standard library `http.TimeoutHandler` does this too, but it buffers the response, so it can be expensive for large or streamed bodies.

```go
func timeout(d time.Duration, next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        ctx, cancel := context.WithTimeout(r.Context(), d)
        defer cancel()
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

## 56: How do you propagate request IDs and trace context through middleware?

Read an incoming request ID header such as `X-Request-Id`, or generate one if it is missing, and store it in the context with a private key type. Add it to every log line and to outgoing request headers. For distributed tracing, use OpenTelemetry's `otelhttp` wrapper, which reads the `traceparent` header and creates spans for each request automatically.

## 57: How do you write HTTP middleware in Go?

Middleware is a function that takes an `http.Handler` and returns an `http.Handler`. It runs code before calling `next.ServeHTTP` and sometimes after. Chain middleware so the outermost one runs first, for example logging, then recovery, then auth, then the handler. Keep each middleware focused on one concern so it is easy to test.

## 58: How do you handle SIGTERM for graceful shutdown?

Use `signal.NotifyContext` to create a context that is cancelled on `SIGINT` or `SIGTERM`. Start the server in a goroutine, wait on the context, then call `srv.Shutdown` with a new timeout context, such as 20 seconds. Kubernetes sends SIGTERM and then SIGKILL after the grace period, so the shutdown timeout must be shorter than the pod's `terminationGracePeriodSeconds`.

```go
ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
defer stop()

go func() {
    if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
        log.Fatal(err)
    }
}()

<-ctx.Done()
shutdownCtx, cancel := context.WithTimeout(context.Background(), 20*time.Second)
defer cancel()
_ = srv.Shutdown(shutdownCtx)
```

## 59: How do you finish in-flight work during shutdown in a queue consumer?

Stop taking new messages first by cancelling the consumer's context, then wait for the workers already processing a job to finish, using a `WaitGroup` with a deadline. Acknowledge a message only after its work is saved, so a message that was not finished is redelivered. If the deadline passes, exit and let the broker redeliver the unfinished work.

## 60: How do you size database connection pools when you run many replicas?

Total connections are the number of replicas times `SetMaxOpenConns`, so a 20-pod deployment with a limit of 25 can open 500 connections. Check that total against the database's `max_connections` and reserve room for migrations and admin tools. If the total is too high, lower the per-instance limit or put a pooler such as PgBouncer in front of the database.

## 61: How do you use context with database queries?

Use the `Context` variants of database methods, such as `QueryContext`, `QueryRowContext` and `ExecContext`. When the context is cancelled, the driver stops waiting for the result and, for drivers that support it, cancels the query on the server. Without these methods, a request that times out still keeps a connection busy until the query finishes.

## 62: How do you avoid N+1 queries in Go services?

An N+1 query runs one query to load a list and then one query per item to load a related row. Fix it by loading the related rows in one query with `WHERE id IN (...)` or a join, then matching them in memory. Count the queries per request in tests or traces, because the ORM-free style of `database/sql` makes the extra queries easy to miss.

## 63: How do you run transactions safely with database/sql?

Begin with `db.BeginTx(ctx, nil)`, defer `tx.Rollback()` so a failed path always releases the connection, and call `tx.Commit()` at the end. A rollback after a successful commit returns `sql.ErrTxDone`, which you can ignore. Keep transactions short and do not call external services inside them, because they hold locks and a connection the whole time.

```go
tx, err := db.BeginTx(ctx, nil)
if err != nil {
    return err
}
defer tx.Rollback()

if _, err := tx.ExecContext(ctx, "UPDATE accounts SET balance = balance - $1 WHERE id = $2", amt, from); err != nil {
    return err
}
return tx.Commit()
```

## 64: Why do prepared statements matter with a connection pool?

A prepared statement is parsed and planned once by the database, then run many times with different parameters. With `database/sql`, `db.Prepare` prepares the statement on one connection, and the pool may need to prepare it again on other connections. Many services get the same benefit by using parameterized queries, which drivers such as pgx cache by default.

## 65: How do you build a gRPC server with interceptors?

Create the server with `grpc.NewServer` and pass `grpc.ChainUnaryInterceptor` for shared logic such as auth, logging and metrics. An interceptor has the same role as HTTP middleware: it wraps each call and can read metadata, check deadlines and record latency. Register your generated service implementation with the `Register` function that protoc generates.

## 66: How do gRPC deadlines propagate?

A gRPC client sets a deadline with `context.WithTimeout`, and the deadline is sent in the request headers. The server sees it through the incoming context, so each downstream call can use the remaining time instead of a fresh timeout. Always set a deadline on client calls, because gRPC calls without one can wait forever.

## 67: How does gRPC streaming differ from unary calls?

A unary call sends one request and gets one response, like a normal function call. Server streaming returns many responses for one request, client streaming takes many requests and returns one response, and bidirectional streaming runs both ways at once. Use streams for large result sets, live feeds or long-lived sessions, and use unary calls for ordinary request and response work.

## 68: How do you return errors across gRPC?

Return errors built with `status.Error(codes.NotFound, "order not found")` from the `google.golang.org/grpc/status` package. Clients read the code with `status.Code(err)` and map it to their own behavior, such as retrying on `codes.Unavailable`. Do not send raw internal error text to clients, because it can leak details about the system.

## 69: How do you make service-to-service calls with retries safely?

Only retry calls that are safe to repeat, such as reads or writes that carry an idempotency key. Use a retry policy with a small attempt count, exponential backoff with jitter, and a total time limit that fits inside the caller's deadline. gRPC supports built-in retry policies in the service config, which avoids writing the loop yourself.

## 70: Why should you reuse an http.Client instead of creating one per request?

An `http.Client` holds a `Transport`, and the transport holds the pool of keep-alive connections. Creating a new client per request means a new pool and a new TCP and TLS handshake for each call. Create one client at startup, set its `Timeout`, and share it across goroutines, which is safe.

## 71: How do you tune http.Transport for an upstream service?

By default `MaxIdleConnsPerHost` is 2, which is low for a service that makes many concurrent calls to one host, so connections are closed and reopened under load. Raise it to match your concurrency, set `IdleConnTimeout`, and set `MaxConnsPerHost` to cap connections to a fragile upstream. Clone the default transport so you keep its proxy and dial settings.

```go
t := http.DefaultTransport.(*http.Transport).Clone()
t.MaxIdleConnsPerHost = 100
t.MaxConnsPerHost = 200
t.IdleConnTimeout = 90 * time.Second
client := &http.Client{Transport: t, Timeout: 5 * time.Second}
```

## 72: What happens when you forget to close an HTTP response body?

The connection stays allocated and cannot return to the pool, so the transport opens new connections until it hits limits or the process runs out of file descriptors. Always close `resp.Body`, usually with `defer resp.Body.Close()`, and read it to the end when you want to reuse the connection. Linters such as `bodyclose` catch the common mistake.

## 73: How do you aggregate several upstream calls for one request?

Use `errgroup.WithContext` so the calls run in parallel and the request context is shared. Each goroutine writes its result into its own variable or a slot in a slice, which avoids locking. If one call fails and the others are optional, let that goroutine return nil and record the failure, so the whole response does not fail.

## 74: How do you limit concurrency in errgroup?

Call `g.SetLimit(n)` before starting goroutines. Calls to `g.Go` then block until a slot is free, which gives you a bounded fan-out without a manual semaphore. Use this when a list of 10,000 items must be processed without opening 10,000 concurrent requests.

## 75: How do you build a job queue on a database table?

Create a table with columns for the payload, status, attempts, run-at time and a lock column. Workers claim jobs with `SELECT ... FOR UPDATE SKIP LOCKED` inside a transaction, which lets many workers pull from the table without waiting on each other. Mark the job done in the same transaction as its result, and move jobs that exceed the attempt limit to a dead-letter status.

## 76: How do you consume from Kafka or NATS in Go while keeping order?

Ordering is kept per partition or per subject, so route all events for one key to one consumer. Within a consumer, process messages for a key one at a time, either in a single goroutine per partition or by hashing the key onto a fixed set of worker channels. Commit the offset only after the message is handled, and accept that a crash can replay the last few messages.

## 77: How do you design a reverse proxy with timeouts and buffering?

Set separate timeouts on the proxy's `Transport`, such as dial, TLS handshake and response header, and pass the client's context so a client disconnect cancels the upstream call. Set `FlushInterval` to a negative value only for streaming responses, because the default buffering is faster for normal bodies. Limit the request body size with `http.MaxBytesReader` before forwarding it.

## 78: What is sync.Pool and when does it help?

`sync.Pool` caches temporary objects, such as byte buffers, so hot code paths can reuse them instead of allocating new ones. Objects in the pool can be dropped at any garbage collection, so it is never a place to store state you need later. Use it only after a profile shows allocation as a cost, and reset the object before putting it back.

```go
var bufPool = sync.Pool{New: func() any { return new(bytes.Buffer) }}

func render(v any) ([]byte, error) {
    buf := bufPool.Get().(*bytes.Buffer)
    defer func() {
        buf.Reset()
        bufPool.Put(buf)
    }()
    if err := json.NewEncoder(buf).Encode(v); err != nil {
        return nil, err
    }
    return bytes.Clone(buf.Bytes()), nil
}
```

## 79: How do you reduce allocations in a hot path?

Start with a benchmark and `go test -bench . -benchmem` to get allocations per operation. Pre-size slices and maps with `make` when the size is known, avoid converting between `string` and `[]byte` in loops, and pass small structs by value instead of boxing them into `interface{}`. Check escape analysis with `go build -gcflags=-m` to see which values move to the heap.

## 80: How do you read a CPU profile to find a bottleneck?

Capture 30 seconds of CPU samples from a running process, then open the profile with `go tool pprof -http=:8081 cpu.out`. The flame graph shows where time goes, and the top view with `-top` lists functions by flat and cumulative time. Look for functions with high flat time, which is work done in that function, and then check callers for the reason it runs so often.

## 81: How do you diagnose heap growth with heap profiles?

Take heap profiles at two times and compare them, using `go tool pprof -base old.pb.gz new.pb.gz`. Use `inuse_space` to find memory held now, and `alloc_space` to find code that allocates a lot even if the memory is freed quickly. A steady rise in `inuse_space` between profiles points to a leak, such as a cache with no eviction.

## 82: How do you read a goroutine dump?

Open the goroutine profile at `/debug/pprof/goroutine?debug=2` to see every goroutine and the line where it is blocked. Group the output by the top frame: thousands of goroutines blocked on the same channel receive or lock point to a leak or a missing consumer. Include the goroutine count in your metrics so you see the trend before it causes an outage.

## 83: How do you use the execution tracer?

The tracer records scheduler events, goroutine states, garbage collection and syscalls over a short window. Capture it from `/debug/pprof/trace?seconds=5` and open it with `go tool trace trace.out`. Use it when latency spikes but CPU and memory look normal, because the trace shows goroutines waiting for the scheduler, for a lock or for the network.

## 84: How do you test concurrent code?

Run tests with `go test -race` so the detector checks every test that touches shared state. Write tests that use many goroutines and check the final state, and use `testing/synctest` for tests that depend on timers, since it runs time deterministically. Avoid `time.Sleep` in tests, because it makes them slow and flaky.

## 85: How do you load configuration in a Go service?

Read configuration once at startup from environment variables, with flags for values that operators change at run time. Parse it into a typed struct, validate required values and fail fast with a clear error when one is missing. Pass the struct to the components that need it instead of reading environment variables deep in the code, so tests can supply their own values.

## 86: How do you avoid import cycles in a large Go service?

An import cycle happens when package A imports B and B imports A. Break it by moving the shared types into a third package, or by defining an interface in the package that uses it, so the implementation package does not need to import the caller. Layers should point in one direction: handlers depend on services, services depend on stores, and stores depend on nothing above them.

## 87: Why define interfaces on the consumer side?

Go interfaces are satisfied implicitly, so the package that needs a behavior can declare the small interface it uses, and any type with those methods works. This keeps interfaces small, such as one method for a `Save` call, and makes fakes in tests easy to write. Avoid defining large interfaces next to the implementation, because callers then depend on methods they never use.

## 88: How do you design a storage abstraction for testing?

Define an interface for the storage operations the service needs, implement it with `database/sql` in production, and write an in-memory fake for unit tests. Keep the interface close to the business logic and use the same behavior tests against both the fake and a real database in an integration test run. This catches cases where the fake behaves differently from the real store.

## 89: When is sync/atomic enough without a mutex?

Atomic operations such as `atomic.Int64.Add` and `atomic.Pointer[T].Store` are enough for a single counter or a single value that is replaced as a whole. Use a mutex when several fields must change together or when you need to check and update in one step with more logic. Measure before deciding, because a mutex is fast when there is little contention.

## 90: How do you implement a cache with a TTL and singleflight?

Store each value with an expiry time and check the expiry on read, or use a library such as `github.com/jellydator/ttlcache`. Wrap the loader with `singleflight.Group` from `golang.org/x/sync/singleflight`, so concurrent misses for the same key run one load and share the result. Singleflight stops duplicate calls, but it does not replace an expiry policy.

```go
var group singleflight.Group

func getUser(ctx context.Context, id string) (User, error) {
    v, err, _ := group.Do(id, func() (any, error) {
        return loadUser(ctx, id)
    })
    if err != nil {
        return User{}, err
    }
    return v.(User), nil
}
```

## 91: How do you prevent cache stampedes?

A stampede happens when a popular key expires and many requests reload it at once. Singleflight collapses the loads within one process, and a small random offset on each TTL spreads expiry across keys. For a very hot key, refresh it in the background before it expires, so requests always see a value.

## 92: When do you use in-process channels versus a message broker?

Channels are right for coordination inside one process, such as a pipeline or a local worker pool, because they are fast and need no infrastructure. A broker such as Kafka, NATS or RabbitMQ is right when work must cross processes, survive a restart, or be shared by several services. If a crash would lose work you care about, use the broker.

## 93: How do you handle time and clocks in distributed Go services?

Use `time.Now()` for measuring durations within a process, because it includes a monotonic clock reading that does not jump. Store timestamps in UTC, using `time.Time` values with `UTC()` before saving, and never compare wall-clock times across machines for ordering. For ordering events across services, use a sequence number or a logical clock instead of timestamps.

## 94: How do you implement JWT authentication middleware safely?

Parse the token with a library such as `github.com/golang-jwt/jwt/v5`, and pass the expected signing method and audience explicitly so a token cannot pick a weaker algorithm. Check the expiry, issuer and audience claims, then store the claims in the request context. Keep signing keys out of the code and load them from a secret store.

## 95: How do you set a memory limit for a container with GOMEMLIMIT?

Set `GOMEMLIMIT` to about 90 percent of the container memory limit, so the runtime starts collecting before the kernel kills the process. In Kubernetes you can pass the value through the environment, or read the limit with a library such as `github.com/KimMachineGun/automemlimit` at startup. Combine it with `GOGC=off` only if the live heap always fits the limit, because otherwise the process can thrash.

## 96: How do you choose between Go and Node.js for an I/O heavy API?

Both handle many concurrent I/O waits well. Node.js runs a single event loop per process, so CPU work blocks other requests, and you scale it with several processes. Go runs goroutines across all cores with no event loop to block, and it compiles to a static binary, so it is often the better choice when CPU work, memory use or tail latency matter. Node.js fits well when the team, the npm ecosystem or a shared TypeScript codebase is the deciding factor.

## 97: How do CPU-bound and I/O-bound work differ between Go and Node.js?

In Go, a CPU-heavy goroutine runs in parallel with others on other cores, so a long computation does not stop unrelated requests. In Node.js, the same computation blocks the event loop of its process unless you move it to a worker thread or a child process. For I/O-bound work both models are efficient, so the difference shows up mostly under CPU load.

## 98: How does Go compare with Node.js for real-time WebSocket servers?

Go handles many open connections cheaply because each one costs a goroutine with a small stack, and the scheduler wakes the right goroutine when data arrives. Node.js also handles many sockets well, but a busy handler can delay all of them. For a chat or push service with heavy fan-out, Go gives predictable latency and memory use, while Node.js is simpler when the team already runs it.

## 99: How do you run database migrations in a Go service deployment?

Run migrations as a separate step before the new version starts, not inside the server's startup, so many replicas do not race to change the schema. Use a tool such as `github.com/golang-migrate/migrate` or `goose`, and keep migrations backward compatible so the old version still works during a rolling deploy. Hold a lock during migration so only one runner applies changes.

## 100: How do you version a REST or gRPC API in Go?

For REST, put the version in the path, such as `/v1/orders`, and route each version to its own handler package so old clients keep working. For gRPC, use a new package name in the proto file, such as `shop.v2`, and serve both versions from one server during the transition. Add new fields as optional and never reuse a field number, so older clients still parse the messages.

# Advanced Questions (101-150)

## 101: How would you design a URL shortener in Go?

Split it into a write path that creates short codes, a read path that redirects, and an analytics path that records clicks asynchronously. The read path is the hot one, so it should be a stateless Go service that reads from a cache such as Redis, falls back to a database such as PostgreSQL, and returns `301` or `302` with the target URL. Clicks go to a queue, so a redirect never waits on analytics writes.

## 102: How do you generate short codes without collisions across instances?

Use a database sequence or a range allocator, where each instance requests a block of IDs, such as 1000 at a time, and encodes each ID in base 62. This avoids collisions without a lock on every write. Random codes are simpler but need a unique constraint and a retry on conflict, and their collision rate grows as the table fills.

```go
const alphabet = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"

func encode(n uint64) string {
    if n == 0 {
        return "0"
    }
    var out []byte
    for n > 0 {
        out = append([]byte{alphabet[n%62]}, out...)
        n /= 62
    }
    return string(out)
}
```

## 103: How do you keep redirect latency low for a URL shortener at scale?

Cache the full mapping from code to target with a long TTL, because links rarely change, and use an in-process cache in front of Redis for the hottest codes. Serve redirects from a small, stateless fleet behind a load balancer with keep-alive enabled. Measure p99 separately from p50, because the database fallback on a cache miss drives the tail.

## 104: How would you design a real-time bidding service in Go?

A bidding service receives a bid request from an exchange, must reply within a fixed budget (often around 100 ms for the whole exchange round trip), and selects an ad from a set of candidates. Design the request path to fetch user features and campaign budgets from in-memory or nearby caches, score candidates in a bounded loop, and return a response even when a dependency is slow. Budget and spend counters are updated asynchronously, because the bid path cannot wait on them.

## 105: How do you meet a tight p99 deadline on a bidding path?

Give every dependency its own timeout inside the overall deadline, and return the best candidate found so far when time runs out. Keep the connection pools warm, avoid per-request client creation, and limit the number of candidates scored. Use hedged reads to a second replica for slow cache calls only when the extra load is affordable.

## 106: How do you avoid GC pauses and allocation churn in a bidding hot path?

Pool buffers with `sync.Pool`, reuse request structs, and parse JSON into preallocated structs instead of maps. Check the allocation rate with `go test -benchmem` and `pprof` heap profiles, and set `GOMEMLIMIT` to keep the heap in a predictable range. Go's GC is concurrent and its pauses are typically sub-millisecond, so reducing allocations mainly lowers CPU spent on collection and keeps tail latency steady.

## 107: How would you design a rate limiter shared across instances?

Use a central store, such as Redis with a Lua script or the `INCR` and `EXPIRE` commands, to keep a counter per key and window. A sliding window log is accurate but stores every request, so most services use a sliding window counter or a token bucket stored per key. Accept that a central store adds a network hop, and fall back to a local limiter when the store is unreachable so the service fails open or closed on purpose.

## 108: How would you design a reverse proxy or API gateway for 100k connections?

Use `net/http` with a tuned `Server`, set `MaxHeaderBytes` and body limits, and enforce timeouts on every phase. Keep the proxy stateless and route with a config snapshot that updates atomically through an `atomic.Pointer`. Scale it horizontally behind a layer 4 load balancer, and expect the file descriptor limit (`ulimit -n`) and the kernel's accept queue to be limits you must raise.

## 109: How does the Go runtime handle many idle connections?

Each network socket is registered with the runtime's netpoller, which uses epoll on Linux, kqueue on macOS and IOCP on Windows. A goroutine waiting on a read parks without holding an OS thread, and the poller wakes it when data arrives. This is why idle connections cost memory for a goroutine stack, which is small, rather than a thread.

## 110: How do you protect a Go server from slow-client attacks?

Set `ReadHeaderTimeout` so that slow headers fail quickly, and set `ReadTimeout` and `WriteTimeout` for bodies and responses. Put a cap on concurrent connections at the load balancer or with a listener wrapper, and limit header size with `MaxHeaderBytes`. For slow readers of large responses, keep `WriteTimeout` tied to the response size so one slow client cannot hold a goroutine indefinitely.

## 111: What goes wrong when a goroutine blocks forever on a channel?

The goroutine and everything it references stay in memory, and the leak builds up over time. A common case is a sender that waits for a receiver that returned early because of an error. Prevent it by sending with a `select` on `ctx.Done()`, making results channels buffered to the number of senders, or by making sure every goroutine has a clear exit path.

## 112: How do you avoid deadlocks with locks and channels?

Acquire multiple locks in one fixed global order, and never hold a lock while sending on a channel or calling code you do not control. Avoid a goroutine that sends and waits for a reply on the same unbuffered channel without a second goroutine. When the runtime finds every goroutine blocked, it panics with "all goroutines are asleep", which helps in tests but not in production, so prevent the cycle in design.

## 113: What is false sharing and why does it matter in Go?

False sharing happens when two goroutines on different CPU cores write to different variables that share one cache line, which forces the cores to keep passing the line back and forth. In Go this shows up with adjacent counters in a struct or slice updated by many goroutines. Fix it by padding each counter to a cache line size, such as 64 bytes, or by keeping per-goroutine counters and combining them when read.

## 114: What does the Go memory model guarantee for channels and mutexes?

The memory model defines happens-before. A send on a channel happens before the matching receive completes, and the close of a channel happens before a receive that returns because of the close. For a mutex, an `Unlock` happens before a later `Lock` on the same mutex. Code that reads shared data without one of these links has no guarantee about what it sees, even if it appears to work.

## 115: How does the Go garbage collector work?

The collector is concurrent and mostly non-moving. It uses a tri-color mark and sweep algorithm: it marks live objects starting from roots such as goroutine stacks and globals, while the program keeps running, then sweeps unmarked memory. It uses short stop-the-world phases to start and finish a cycle, and write barriers keep the marking correct while the program runs.

## 116: How do GOGC and GOMEMLIMIT interact in containers?

GOGC sets growth relative to the live heap, and GOMEMLIMIT sets a ceiling on total runtime memory. When both are set, the runtime collects when the heap reaches the GOGC target and also when total memory nears the limit, whichever comes first. A common setup is `GOGC=100` with a memory limit of about 90 percent of the container, which gives normal collection speed and protection against OOM kills.

## 117: How do you diagnose a memory leak in production?

Expose heap profiles and runtime metrics, such as `/debug/pprof/heap` and the `runtime/metrics` package, and export live heap size and goroutine count to your monitoring system. Take two heap profiles an hour apart and compare `inuse_space` to see which allocation sites grow. Check for unbounded maps, caches without eviction, goroutines that never exit and slices that keep references to large buffers.

## 118: What are the trade-offs of many goroutines versus a fixed worker pool?

Spawning a goroutine per item is simple, and it can be fine for thousands of items, because the scheduler handles them well. At scale, unbounded spawning lets a burst of input consume memory, open connections and overload downstream services. A fixed pool or `errgroup.SetLimit` puts a ceiling on resource use, so the design degrades in a controlled way.

## 119: How do you design backpressure through a pipeline of stages?

Give each stage a bounded input channel, so a slow stage fills its input and blocks the stage before it. Make the first stage reject or delay new work when its channel is full, usually by returning `429` or `503` to the caller. Watch the length of each channel as a metric, because a channel that stays full shows which stage is the bottleneck.

## 120: How do you shed load in a Go service?

Load shedding rejects work early when the service is overloaded, so the requests it accepts can finish on time. Use signals such as queue length, in-flight request count, or the p99 latency over a short window, and reject low-priority requests first. Return `503` with a `Retry-After` header, and make sure the shed check runs before expensive work such as parsing a large body.

## 121: How would you design a multi-region deployment for a Go service with state?

Keep the service stateless and run it in each region, then decide where the data lives. A single primary database with read replicas is simple but adds cross-region latency for writes. Multi-primary designs need conflict resolution, such as last-write-wins with hybrid clocks or CRDTs, and the choice should follow from how much stale data the business can accept.

## 122: How do you stop user input from causing goroutine explosions?

Never start a goroutine per item of a list that a user controls without a limit, such as a bulk request with 100,000 entries. Cap the request size, cap the number of items per request, and process the items with a bounded pool. Reject requests that ask for more work than the service allows, instead of queuing them in memory.

## 123: How do you handle partial failures in a fan-out call with hedged requests?

A hedged request sends a second copy of a slow request to another replica after a delay, such as the p95 latency, and takes whichever answer returns first. Cancel the slower request through its context so the extra work stops. Hedging cuts tail latency, but it adds load, so use it only for idempotent reads and set a budget that caps the share of extra requests.

## 124: How does cgo affect Go builds and performance?

Enabling cgo with `CGO_ENABLED=1` lets Go call C libraries, but it links against libc, makes cross-compilation harder and slows each cgo call because it crosses the runtime boundary. The binary is no longer fully static, so it needs a compatible C runtime in the image. Disable cgo unless a library you need, such as some SQLite drivers, has no pure Go alternative.

## 125: How do you secure a Go HTTP service?

Terminate TLS with a `tls.Config` that sets `MinVersion` to `tls.VersionTLS12` or higher, and set the server timeouts and `MaxHeaderBytes`. Validate every input with explicit checks and size limits, and add security headers such as `Content-Security-Policy` in middleware. Run the service as a non-root user in a minimal image, and keep dependencies updated with `govulncheck`, which reports the vulnerable functions your code actually calls.

## 126: How do you prevent SQL injection with database/sql?

Never build queries by joining user input into the SQL string. Pass values as placeholders, such as `$1` for PostgreSQL or `?` for MySQL, and the driver sends them separately from the query text. Placeholders only work for values, so for dynamic column or table names, check the input against an allow list first.

```go
rows, err := db.QueryContext(ctx, "SELECT id, name FROM users WHERE email = $1", email)
```

## 127: How do you handle secrets in a Go service?

Keep secrets out of the source code, the binary and the image, and load them at startup from a secret manager or from environment variables injected by the orchestrator. Never log them, and redact them in config dumps. Support rotation by reloading the secret on a timer or on a signal, and keep both the old and the new value valid during the change.

## 128: How do you design a schema and access pattern for high write throughput?

Batch inserts with a single multi-row `INSERT` or the driver's `CopyFrom` for PostgreSQL, and keep transactions short. Use append-only tables where possible, index only the queries you run, and partition large tables by time. Write from a bounded worker pool with a connection cap so the database sees steady load instead of spikes.

## 129: How do you get exactly-once processing from a message queue in Go?

True exactly-once delivery across a broker and a database is not possible to guarantee directly. Use at-least-once delivery and make the consumer idempotent: store the message ID with the result in one transaction, and skip messages whose ID is already recorded. This gives the effect of exactly-once for the database write.

## 130: How do you implement a transactional outbox in Go?

Write the business change and an outbox row in the same database transaction, so both commit or neither does. A separate relay process reads unsent outbox rows, publishes them to the broker, and marks them sent after the broker confirms. Consumers must handle duplicates, because the relay can publish a row twice after a crash.

## 131: How do you implement a saga across services in Go?

A saga splits a business transaction into steps, and each step has a compensating action that undoes it if a later step fails. Store the saga state in a database table so a crashed coordinator can resume, and make each step and each compensation idempotent. Use an orchestrator that calls each service in order when you want one place to track progress, or choreography through events when services should react on their own.

## 132: What happens when the database connection pool is exhausted?

Calls to `db.QueryContext` wait for a free connection until their context ends, so requests pile up and their goroutines hold memory. Set a short timeout on acquiring a connection by passing a context with a deadline, and return `503` when it expires. Watch `db.Stats()` for `WaitCount` and `WaitDuration` to spot pool pressure before it causes timeouts.

```go
stats := db.Stats()
log.Printf("db in use=%d waits=%d wait_time=%s", stats.InUse, stats.WaitCount, stats.WaitDuration)
```

## 133: How do you tune GOMAXPROCS for containers with CPU limits?

Since Go 1.25 the runtime reads the cgroup CPU limit and sets GOMAXPROCS to match it, so a pod with a 2-CPU limit runs two threads of Go code. Older versions use the node's CPU count, which causes throttling when the process runs more threads than its quota allows. If you run an older toolchain, use a library such as `go.uber.org/automaxprocs` to set the value at startup.

## 134: How do you run a Go service in Kubernetes with proper termination?

Kubernetes sends SIGTERM, then waits `terminationGracePeriodSeconds` before SIGKILL. Handle SIGTERM by failing the readiness check and waiting a few seconds so the endpoint is removed from load balancers, then call `Shutdown`. A `preStop` hook with a short sleep is a common way to give the endpoint removal time to finish before the signal arrives.

## 135: How do you decide whether to split a monolith into Go microservices?

Split when a boundary has its own data, its own release cadence, or its own scaling needs, not because a folder looks large. Each new service adds a network hop, a deployment pipeline, a schema to version and a failure mode to handle. Start with a modular monolith with clear packages, and extract a service only when the boundary has proven itself.

## 136: How do you evolve protobuf schemas safely?

Never change the meaning of a field number or reuse a number after removing a field, and mark removed numbers and names with `reserved` so no one reuses them. Add new fields as optional, so older readers ignore them and newer readers see a default when the field is missing. Check compatibility in CI with a tool such as `buf breaking`.

## 137: How does the JSON v2 change in Go 1.27 affect API services?

Go 1.27 backs `encoding/json` with the v2 implementation, which unmarshals faster and rejects invalid UTF-8 and duplicate object names. Services that relied on the old lenient behavior may start returning errors on malformed input, so test with real traffic samples before upgrading. The v1 API still works, and you can use the `encoding/json/v2` package in new code, or set `GOEXPERIMENT=nojsonv2` at build time while you migrate.

## 138: How do generic methods in Go 1.27 change library design?

Go 1.27 lets a method declare its own type parameters, so a type such as a `Store` can offer a generic `Get` method without requiring the whole type to be generic. This keeps the type parameters local to the methods that need them. Interface methods still cannot declare type parameters, so an interface that needs generic behavior must stay concrete or use a generic function that takes the interface.

## 139: How do you detect goroutine leaks in production with Go 1.27?

Go 1.27 makes the `goroutineleak` profile generally available through `runtime/pprof` and the `/debug/pprof/goroutineleak` endpoint. It reports goroutines that are blocked on channels or locks that no live goroutine can reach, which is a sharper signal than a rising goroutine count. Collect it on a schedule in staging and in a canary, and alert on growth between collections.

## 140: How would you design a cron-style job scheduler across many instances without double runs?

Store each job's next run time in a database table and let every instance poll for due jobs with `SELECT ... FOR UPDATE SKIP LOCKED`, so only one instance claims each run. Set a lease with an expiry on the claimed row so a crashed worker releases the job. Keep the run itself idempotent, because a lease can expire while the first worker is still running.

## 141: How do clock skew and timeouts affect distributed Go services?

Clock skew makes timestamps from different machines disagree, so token expiry checks and lease expiry can fire early or late. Allow a small leeway, such as 30 seconds, on time-based checks, and use monotonic durations inside one process. Use a single clock source such as NTP on every host and avoid making correctness depend on timestamps from another machine.

## 142: How do you design observability for a Go service?

Expose metrics with Prometheus client libraries, such as request count, error count and a latency histogram per route. Emit traces with OpenTelemetry, which propagates context through `context.Context` and HTTP or gRPC headers, and send logs with `log/slog` including the trace ID. Alert on symptoms such as p99 latency and error rate, and use the other signals to find the cause.

## 143: How do you scale long polling or server-sent events in Go?

Each waiting client holds a request and a goroutine, which is cheap in Go, but it also holds a file descriptor and a connection. Set a maximum wait time, send periodic keep-alive comments, and use a fan-out from one source to many subscribers with a hub goroutine. Plan for the file descriptor limit and for load balancers that close idle connections.

## 144: How would you design a WebSocket chat service for 100k concurrent connections?

Run one goroutine pair per connection, one for reading and one for writing, with a bounded send buffer per client. Route messages through a hub or a broker such as Redis pub/sub, so instances can deliver messages to clients connected elsewhere. Drop or disconnect slow clients whose buffers fill, because one slow reader must not block the hub.

## 145: How do you run canary and blue-green releases with database migrations?

Make every migration backward compatible, so the old and new versions both work against the same schema during the rollout. Use expand and contract: add new columns first, deploy code that writes both, backfill, switch reads, then remove the old column in a later release. Shift traffic gradually with a canary that watches error rate and latency before the rest of the fleet moves.

## 146: How would you design a log ingestion pipeline in Go?

Accept logs over HTTP or a socket, parse them in a bounded worker pool, and batch them into groups of a few hundred records or a short time window. Send batches to the storage backend with retries and backoff, and return backpressure to the agent when the in-memory queue is full. If the backend stays down, spill batches to local disk with a size cap, so the pipeline degrades without losing the newest data.

## 147: How do HTTP/2 and connection reuse work behind a load balancer?

HTTP/2 multiplexes many requests over one TCP connection, so a single client connection can send heavy traffic to one backend instance. A load balancer that routes per connection can therefore send uneven load, and a backend that restarts drops many streams at once. Use request-level load balancing where possible, set `GOAWAY` drain on shutdown, and keep the server's `IdleTimeout` in step with the balancer's idle timeout.

## 148: How do you debug a production latency spike in a Go service?

Start with the metrics to find which route and which dependency changed, then check the error rate and the number of in-flight requests. Capture a CPU profile and an execution trace during the spike, and compare them with a profile from a normal period. Check the database pool wait time, GC pauses in `runtime/metrics` and goroutine counts, because a spike is often a queue that formed behind one slow dependency.

## 149: What failure modes appear during a deploy of a Go service, and how do you prevent them?

The common ones are dropped in-flight requests, a readiness check that passes too early, and a new version that cannot read the old schema. Prevent them with graceful shutdown and a short drain before exit, a readiness check that waits for the database and caches, and backward-compatible migrations. Watch error rate and latency during the rollout, and keep a fast rollback path that does not require a schema change.

## 150: How would you decide between Go and Rust for a new high-throughput component?

Choose Go when the team needs fast delivery, a garbage collected runtime is acceptable, and the component is mostly network and I/O work with moderate CPU use. Choose Rust when the component needs fine control over memory layout, predictable latency without GC pauses, or heavy CPU work in tight loops. Measure a prototype under production-like load before deciding, because the cost of developer time usually matters more than raw speed for a service that is not the bottleneck.
