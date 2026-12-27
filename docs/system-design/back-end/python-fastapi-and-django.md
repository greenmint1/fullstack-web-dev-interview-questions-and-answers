# System Design with Python (FastAPI and Django) Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 questions on designing and scaling real systems with Python, using FastAPI and Django: 50 easy, 50 moderate and 50 advanced. The answers target Python 3.14, Django 6.1 (with notes on the 5.2 LTS and upcoming 6.2 LTS releases), and current FastAPI with Uvicorn and Gunicorn. Free-threaded Python is covered as an optional build, since it is officially supported in 3.14 but not the default.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What trade-offs does Python bring to a back-end system design?](#1-what-trade-offs-does-python-bring-to-a-back-end-system-design)
- [2: What is the GIL and why does it exist?](#2-what-is-the-gil-and-why-does-it-exist)
- [3: How does the GIL affect CPU-bound and I/O-bound work in a web service?](#3-how-does-the-gil-affect-cpu-bound-and-io-bound-work-in-a-web-service)
- [4: What is the difference between WSGI and ASGI?](#4-what-is-the-difference-between-wsgi-and-asgi)
- [5: What is the difference between a synchronous and an asynchronous request handler in FastAPI?](#5-what-is-the-difference-between-a-synchronous-and-an-asynchronous-request-handler-in-fastapi)
- [6: When should you use def and when should you use async def in a FastAPI path operation?](#6-when-should-you-use-def-and-when-should-you-use-async-def-in-a-fastapi-path-operation)
- [7: What does Django do with an async view that calls synchronous code?](#7-what-does-django-do-with-an-async-view-that-calls-synchronous-code)
- [8: What is a worker process, and why do Python web servers run several?](#8-what-is-a-worker-process-and-why-do-python-web-servers-run-several)
- [9: What is the role of Gunicorn in a Python deployment?](#9-what-is-the-role-of-gunicorn-in-a-python-deployment)
- [10: What is the role of Uvicorn?](#10-what-is-the-role-of-uvicorn)
- [11: What is the difference between a Django project and a Django app, and why does it matter for structure?](#11-what-is-the-difference-between-a-django-project-and-a-django-app-and-why-does-it-matter-for-structure)
- [12: How does FastAPI dependency injection differ from Django middleware?](#12-how-does-fastapi-dependency-injection-differ-from-django-middleware)
- [13: What is a modular monolith?](#13-what-is-a-modular-monolith)
- [14: What are the main reasons to split a monolith into services?](#14-what-are-the-main-reasons-to-split-a-monolith-into-services)
- [15: What is a Pydantic model and what role does it play at an API boundary?](#15-what-is-a-pydantic-model-and-what-role-does-it-play-at-an-api-boundary)
- [16: How does FastAPI use type hints to generate OpenAPI docs?](#16-how-does-fastapi-use-type-hints-to-generate-openapi-docs)
- [17: What is API versioning and what are the common strategies?](#17-what-is-api-versioning-and-what-are-the-common-strategies)
- [18: What is a stateless service and why does it matter for Python web apps?](#18-what-is-a-stateless-service-and-why-does-it-matter-for-python-web-apps)
- [19: Where should session state live when you run several workers?](#19-where-should-session-state-live-when-you-run-several-workers)
- [20: What is connection pooling and why does it matter for Python web apps?](#20-what-is-connection-pooling-and-why-does-it-matter-for-python-web-apps)
- [21: What is a cache, and what cache layers exist in a Django or FastAPI stack?](#21-what-is-a-cache-and-what-cache-layers-exist-in-a-django-or-fastapi-stack)
- [22: What is the cache-aside pattern?](#22-what-is-the-cache-aside-pattern)
- [23: What is a background job and when should work move out of the request?](#23-what-is-a-background-job-and-when-should-work-move-out-of-the-request)
- [24: What is the difference between Celery, RQ and Dramatiq at a high level?](#24-what-is-the-difference-between-celery-rq-and-dramatiq-at-a-high-level)
- [25: What is an idempotent task?](#25-what-is-an-idempotent-task)
- [26: What is a WebSocket and how does it differ from HTTP polling?](#26-what-is-a-websocket-and-how-does-it-differ-from-http-polling)
- [27: What is Django Channels?](#27-what-is-django-channels)
- [28: What is observability and what are its three pillars?](#28-what-is-observability-and-what-are-its-three-pillars)
- [29: What is structured logging and why use it?](#29-what-is-structured-logging-and-why-use-it)
- [30: What is a health check, and what is the difference between liveness and readiness?](#30-what-is-a-health-check-and-what-is-the-difference-between-liveness-and-readiness)
- [31: How do you configure Django settings for different environments?](#31-how-do-you-configure-django-settings-for-different-environments)
- [32: What does a 12-factor approach to configuration mean for FastAPI and Django?](#32-what-does-a-12-factor-approach-to-configuration-mean-for-fastapi-and-django)
- [33: What is the role of a reverse proxy in front of Gunicorn or Uvicorn?](#33-what-is-the-role-of-a-reverse-proxy-in-front-of-gunicorn-or-uvicorn)
- [34: What does horizontal scaling mean for a Python API?](#34-what-does-horizontal-scaling-mean-for-a-python-api)
- [35: What is vertical scaling and when is it the right first step?](#35-what-is-vertical-scaling-and-when-is-it-the-right-first-step)
- [36: What is a multi-tenant SaaS application?](#36-what-is-a-multi-tenant-saas-application)
- [37: What are the common tenancy models for a database?](#37-what-are-the-common-tenancy-models-for-a-database)
- [38: What is the Django ORM and what does it do with a QuerySet?](#38-what-is-the-django-orm-and-what-does-it-do-with-a-queryset)
- [39: What is lazy evaluation of QuerySets?](#39-what-is-lazy-evaluation-of-querysets)
- [40: What is the N+1 query problem?](#40-what-is-the-n1-query-problem)
- [41: Why should migrations run as a separate deploy step?](#41-why-should-migrations-run-as-a-separate-deploy-step)
- [42: What is rate limiting and where should it live?](#42-what-is-rate-limiting-and-where-should-it-live)
- [43: What is an ML model serving API?](#43-what-is-an-ml-model-serving-api)
- [44: Why do Python services need explicit timeouts for outbound calls?](#44-why-do-python-services-need-explicit-timeouts-for-outbound-calls)
- [45: What is the difference between a process and a thread in Python?](#45-what-is-the-difference-between-a-process-and-a-thread-in-python)
- [46: What is the asyncio event loop?](#46-what-is-the-asyncio-event-loop)
- [47: What is backpressure and why does it matter for Python services?](#47-what-is-backpressure-and-why-does-it-matter-for-python-services)
- [48: What does a CDN do for a Django site?](#48-what-does-a-cdn-do-for-a-django-site)
- [49: What is the role of a message broker in background work?](#49-what-is-the-role-of-a-message-broker-in-background-work)
- [50: What is eventual consistency and where does it show up in Python back-ends?](#50-what-is-eventual-consistency-and-where-does-it-show-up-in-python-back-ends)

### Moderate Questions (51-100)

- [51: How do you choose the number of workers for a container running Gunicorn or Uvicorn?](#51-how-do-you-choose-the-number-of-workers-for-a-container-running-gunicorn-or-uvicorn)
- [52: How do sync workers and async workers differ in concurrency?](#52-how-do-sync-workers-and-async-workers-differ-in-concurrency)
- [53: How do you run FastAPI in production with Gunicorn today?](#53-how-do-you-run-fastapi-in-production-with-gunicorn-today)
- [54: How do you handle graceful shutdown and worker timeouts?](#54-how-do-you-handle-graceful-shutdown-and-worker-timeouts)
- [55: How do max requests and worker recycling help with memory growth?](#55-how-do-max-requests-and-worker-recycling-help-with-memory-growth)
- [56: When would you use threads inside a Gunicorn sync worker?](#56-when-would-you-use-threads-inside-a-gunicorn-sync-worker)
- [57: How does the GIL affect threads in a Django app doing CPU work?](#57-how-does-the-gil-affect-threads-in-a-django-app-doing-cpu-work)
- [58: How do you offload CPU-bound work from a FastAPI endpoint?](#58-how-do-you-offload-cpu-bound-work-from-a-fastapi-endpoint)
- [59: What is a process pool executor and when do you use it?](#59-what-is-a-process-pool-executor-and-when-do-you-use-it)
- [60: What blocks the event loop in FastAPI and how do you find it?](#60-what-blocks-the-event-loop-in-fastapi-and-how-do-you-find-it)
- [61: How do you avoid blocking calls in async Django views?](#61-how-do-you-avoid-blocking-calls-in-async-django-views)
- [62: How does the Django ORM behave in async views?](#62-how-does-the-django-orm-behave-in-async-views)
- [63: How do you fix N+1 queries with select_related and prefetch_related?](#63-how-do-you-fix-n1-queries-with-select_related-and-prefetch_related)
- [64: When do you use Prefetch objects with a filtered queryset?](#64-when-do-you-use-prefetch-objects-with-a-filtered-queryset)
- [65: How do you find N+1 queries in development and CI?](#65-how-do-you-find-n1-queries-in-development-and-ci)
- [66: How do only, defer and values reduce payload and query cost?](#66-how-do-only-defer-and-values-reduce-payload-and-query-cost)
- [67: How do bulk_create, bulk_update and iterator help large workloads?](#67-how-do-bulk_create-bulk_update-and-iterator-help-large-workloads)
- [68: How do you set transaction boundaries with atomic()?](#68-how-do-you-set-transaction-boundaries-with-atomic)
- [69: How do you prevent lost updates with select_for_update?](#69-how-do-you-prevent-lost-updates-with-select_for_update)
- [70: How does connection pooling work with Django and Gunicorn workers?](#70-how-does-connection-pooling-work-with-django-and-gunicorn-workers)
- [71: How do you pool connections in FastAPI with SQLAlchemy?](#71-how-do-you-pool-connections-in-fastapi-with-sqlalchemy)
- [72: What role does PgBouncer play and which pool mode do you choose?](#72-what-role-does-pgbouncer-play-and-which-pool-mode-do-you-choose)
- [73: How do CONN_MAX_AGE and CONN_HEALTH_CHECKS work in Django?](#73-how-do-conn_max_age-and-conn_health_checks-work-in-django)
- [74: How do you cache a Django view or a template fragment?](#74-how-do-you-cache-a-django-view-or-a-template-fragment)
- [75: How do you use Django's low-level cache API safely?](#75-how-do-you-use-djangos-low-level-cache-api-safely)
- [76: How do you cache results in FastAPI with Redis?](#76-how-do-you-cache-results-in-fastapi-with-redis)
- [77: How do you invalidate caches reliably?](#77-how-do-you-invalidate-caches-reliably)
- [78: What is a cache stampede and how do you prevent it?](#78-what-is-a-cache-stampede-and-how-do-you-prevent-it)
- [79: How do you set up Celery with Django and why does it need its own worker?](#79-how-do-you-set-up-celery-with-django-and-why-does-it-need-its-own-worker)
- [80: How do you design idempotent Celery tasks with retries?](#80-how-do-you-design-idempotent-celery-tasks-with-retries)
- [81: How do you choose between Celery, RQ and Dramatiq for a project?](#81-how-do-you-choose-between-celery-rq-and-dramatiq-for-a-project)
- [82: How do you run scheduled jobs in a Python system?](#82-how-do-you-run-scheduled-jobs-in-a-python-system)
- [83: Why should background tasks receive IDs instead of full objects?](#83-why-should-background-tasks-receive-ids-instead-of-full-objects)
- [84: How do you build a WebSocket chat with Django Channels?](#84-how-do-you-build-a-websocket-chat-with-django-channels)
- [85: How do you scale Django Channels across several servers?](#85-how-do-you-scale-django-channels-across-several-servers)
- [86: How do you implement WebSockets in FastAPI and authenticate them?](#86-how-do-you-implement-websockets-in-fastapi-and-authenticate-them)
- [87: How do you handle authentication in a FastAPI dependency chain?](#87-how-do-you-handle-authentication-in-a-fastapi-dependency-chain)
- [88: How do you structure a large FastAPI project?](#88-how-do-you-structure-a-large-fastapi-project)
- [89: How do you structure a large Django project with apps and domains?](#89-how-do-you-structure-a-large-django-project-with-apps-and-domains)
- [90: When do you split a Django monolith into services, and what stays together?](#90-when-do-you-split-a-django-monolith-into-services-and-what-stays-together)
- [91: How do you use Pydantic for request and response validation with separate schemas?](#91-how-do-you-use-pydantic-for-request-and-response-validation-with-separate-schemas)
- [92: How do you validate configuration with pydantic-settings?](#92-how-do-you-validate-configuration-with-pydantic-settings)
- [93: How do you version a FastAPI API with routers?](#93-how-do-you-version-a-fastapi-api-with-routers)
- [94: How do you version a Django REST API?](#94-how-do-you-version-a-django-rest-api)
- [95: How do you add request IDs and structured logs in both frameworks?](#95-how-do-you-add-request-ids-and-structured-logs-in-both-frameworks)
- [96: How do you instrument FastAPI and Django with OpenTelemetry?](#96-how-do-you-instrument-fastapi-and-django-with-opentelemetry)
- [97: How do you containerize a Python API for production?](#97-how-do-you-containerize-a-python-api-for-production)
- [98: How do you run migrations safely during a rolling deploy?](#98-how-do-you-run-migrations-safely-during-a-rolling-deploy)
- [99: How do you serve static files in Django in production?](#99-how-do-you-serve-static-files-in-django-in-production)
- [100: How do you debug a slow endpoint in a Python API?](#100-how-do-you-debug-a-slow-endpoint-in-a-python-api)

### Advanced Questions (101-150)

- [101: What changes for the GIL in free-threaded Python 3.13 and 3.14?](#101-what-changes-for-the-gil-in-free-threaded-python-313-and-314)
- [102: What must you check before running a web app on the free-threaded build?](#102-what-must-you-check-before-running-a-web-app-on-the-free-threaded-build)
- [103: How does the ASGI lifespan protocol interact with worker startup?](#103-how-does-the-asgi-lifespan-protocol-interact-with-worker-startup)
- [104: How does an ASGI server handle concurrency inside one process?](#104-how-does-an-asgi-server-handle-concurrency-inside-one-process)
- [105: How would you design an ML model serving API for production?](#105-how-would-you-design-an-ml-model-serving-api-for-production)
- [106: How does dynamic micro-batching work for model inference?](#106-how-does-dynamic-micro-batching-work-for-model-inference)
- [107: How do you keep model weights in memory across requests, and what does preload do?](#107-how-do-you-keep-model-weights-in-memory-across-requests-and-what-does-preload-do)
- [108: How would you design a multi-tenant SaaS on Django?](#108-how-would-you-design-a-multi-tenant-saas-on-django)
- [109: How do you enforce tenant isolation at the ORM layer?](#109-how-do-you-enforce-tenant-isolation-at-the-orm-layer)
- [110: How do you prevent cross-tenant leaks in caches and background tasks?](#110-how-do-you-prevent-cross-tenant-leaks-in-caches-and-background-tasks)
- [111: How do you scale a Django app for read-heavy traffic?](#111-how-do-you-scale-a-django-app-for-read-heavy-traffic)
- [112: How does Django's database router work with replicas and replication lag?](#112-how-does-djangos-database-router-work-with-replicas-and-replication-lag)
- [113: How do you handle long-running requests and timeouts end to end?](#113-how-do-you-handle-long-running-requests-and-timeouts-end-to-end)
- [114: How do you design exactly-once-like processing for background jobs?](#114-how-do-you-design-exactly-once-like-processing-for-background-jobs)
- [115: What failure modes appear when the Celery broker or result backend goes down?](#115-what-failure-modes-appear-when-the-celery-broker-or-result-backend-goes-down)
- [116: How do prefetch and acks_late affect job loss in Celery?](#116-how-do-prefetch-and-acks_late-affect-job-loss-in-celery)
- [117: How do you handle a thundering herd after a cache flush or deploy?](#117-how-do-you-handle-a-thundering-herd-after-a-cache-flush-or-deploy)
- [118: How does connection pool exhaustion show up, and how do you diagnose it?](#118-how-does-connection-pool-exhaustion-show-up-and-how-do-you-diagnose-it)
- [119: What happens to database connections across forks?](#119-what-happens-to-database-connections-across-forks)
- [120: How do copy-on-write and reference counting affect preloaded workers?](#120-how-do-copy-on-write-and-reference-counting-affect-preloaded-workers)
- [121: How do you profile a production Python service with low overhead?](#121-how-do-you-profile-a-production-python-service-with-low-overhead)
- [122: How does asyncio's debug mode detect blocking code, and how do you tune it?](#122-how-does-asyncios-debug-mode-detect-blocking-code-and-how-do-you-tune-it)
- [123: How do you secure a FastAPI or Django API with authentication, authorization and input limits?](#123-how-do-you-secure-a-fastapi-or-django-api-with-authentication-authorization-and-input-limits)
- [124: What are the common Django security settings for production?](#124-what-are-the-common-django-security-settings-for-production)
- [125: What are the risks of pickle in caches and task queues?](#125-what-are-the-risks-of-pickle-in-caches-and-task-queues)
- [126: How do you prevent SSRF and mass assignment in Python APIs?](#126-how-do-you-prevent-ssrf-and-mass-assignment-in-python-apis)
- [127: How do you handle large file uploads without blocking workers?](#127-how-do-you-handle-large-file-uploads-without-blocking-workers)
- [128: How do you design rate limiting across multiple instances?](#128-how-do-you-design-rate-limiting-across-multiple-instances)
- [129: How do you design zero-downtime deployments for Gunicorn or Uvicorn?](#129-how-do-you-design-zero-downtime-deployments-for-gunicorn-or-uvicorn)
- [130: How do Kubernetes probes and graceful shutdown interact with Python workers?](#130-how-do-kubernetes-probes-and-graceful-shutdown-interact-with-python-workers)
- [131: How do you size and autoscale Python workers using queue depth?](#131-how-do-you-size-and-autoscale-python-workers-using-queue-depth)
- [132: How would you design a Django checkout system for high traffic with payments?](#132-how-would-you-design-a-django-checkout-system-for-high-traffic-with-payments)
- [133: How does the transactional outbox pattern work in Django?](#133-how-does-the-transactional-outbox-pattern-work-in-django)
- [134: How do you use the Django async ORM safely, and what is still missing?](#134-how-do-you-use-the-django-async-orm-safely-and-what-is-still-missing)
- [135: How do FastAPI dependency scopes and yield dependencies behave?](#135-how-do-fastapi-dependency-scopes-and-yield-dependencies-behave)
- [136: What should you consider when migrating from Pydantic v1 to v2?](#136-what-should-you-consider-when-migrating-from-pydantic-v1-to-v2)
- [137: How does Pydantic validate and serialize data, and where does it cost CPU?](#137-how-does-pydantic-validate-and-serialize-data-and-where-does-it-cost-cpu)
- [138: How do you build a retrying, rate-limited outbound HTTP client in Python?](#138-how-do-you-build-a-retrying-rate-limited-outbound-http-client-in-python)
- [139: How do you run migrations on large tables without locking the app?](#139-how-do-you-run-migrations-on-large-tables-without-locking-the-app)
- [140: How do you choose between REST, gRPC and WebSockets for internal Python services?](#140-how-do-you-choose-between-rest-grpc-and-websockets-for-internal-python-services)
- [141: How would you design a real-time dashboard that streams updates?](#141-how-would-you-design-a-real-time-dashboard-that-streams-updates)
- [142: How do you handle clock skew, time zones and scheduling bugs in distributed Python systems?](#142-how-do-you-handle-clock-skew-time-zones-and-scheduling-bugs-in-distributed-python-systems)
- [143: How do you test concurrency-sensitive code in Python web apps?](#143-how-do-you-test-concurrency-sensitive-code-in-python-web-apps)
- [144: How do you run a feature-flagged canary rollout for a Python service?](#144-how-do-you-run-a-feature-flagged-canary-rollout-for-a-python-service)
- [145: How do you move a CPU hotspot out of a Python monolith?](#145-how-do-you-move-a-cpu-hotspot-out-of-a-python-monolith)
- [146: Scenario: the API p99 latency spikes after a deploy. How do you investigate?](#146-scenario-the-api-p99-latency-spikes-after-a-deploy-how-do-you-investigate)
- [147: Scenario: a FastAPI service's memory grows steadily under load. How do you diagnose it?](#147-scenario-a-fastapi-services-memory-grows-steadily-under-load-how-do-you-diagnose-it)
- [148: Scenario: a Celery queue backlog grows at peak time. How do you respond?](#148-scenario-a-celery-queue-backlog-grows-at-peak-time-how-do-you-respond)
- [149: Scenario: design a multi-region read path for a Django SaaS with data residency rules.](#149-scenario-design-a-multi-region-read-path-for-a-django-saas-with-data-residency-rules)
- [150: Scenario review: what would you change in a Python system design to handle ten times the traffic?](#150-scenario-review-what-would-you-change-in-a-python-system-design-to-handle-ten-times-the-traffic)

---

# Easy Questions (1-50)

## 1: What trade-offs does Python bring to a back-end system design?

Python gives you fast development, a large library ecosystem, and strong data and ML tooling. The costs are slower raw CPU speed than compiled languages, the GIL limits true parallel threads in the default build, and memory use per process is higher. Most teams handle this by keeping the API layer in Python, scaling with processes, and moving hot CPU paths to native code, a separate service, or a background worker.

## 2: What is the GIL and why does it exist?

The Global Interpreter Lock is a mutex in CPython that lets only one thread run Python bytecode at a time in a process. It exists because CPython's memory management, mainly reference counting, is not thread-safe without it, and removing it early would have slowed single-threaded code and broken many C extensions. Threads still help for I/O, because the lock is released while waiting on sockets and files.

## 3: How does the GIL affect CPU-bound and I/O-bound work in a web service?

For I/O-bound work such as database queries, HTTP calls and file reads, the GIL is mostly not the bottleneck, because threads and the event loop spend most of their time waiting. For CPU-bound work such as image resizing, large JSON transforms or model inference on the CPU, threads in one process do not run in parallel. You scale CPU-bound work with more processes, a process pool, or a worker queue.

## 4: What is the difference between WSGI and ASGI?

WSGI is the older synchronous interface between a Python web app and a server. Each request occupies a worker until it finishes, so long waits tie up workers. ASGI is the async successor. It supports async handlers, long-lived connections such as WebSockets, and server-sent events on the same interface. Django supports both, and FastAPI runs on ASGI through Starlette.

## 5: What is the difference between a synchronous and an asynchronous request handler in FastAPI?

A handler defined with `def` runs in a worker thread from FastAPI's thread pool, so blocking code does not stall the event loop. A handler defined with `async def` runs on the event loop and must only call non-blocking code, or it blocks every other request in that process. Use `async def` when every call inside is awaitable, and `def` when you call a blocking library such as a synchronous database driver.

## 6: When should you use def and when should you use async def in a FastAPI path operation?

Use `async def` with an async client such as `httpx.AsyncClient`, `asyncpg`, or an async SQLAlchemy session. Use plain `def` when you use a synchronous ORM or driver, because FastAPI runs it in a thread pool and keeps the loop free. Mixing the two is common, and the real rule is simple: never call a blocking function inside `async def`.

```python
import time
from fastapi import FastAPI

app = FastAPI()

@app.get("/slow-sync")
def slow_sync():
    time.sleep(1)  # runs in the thread pool, loop stays free
    return {"ok": True}

@app.get("/bad-async")
async def bad_async():
    time.sleep(1)  # blocks the event loop for every request
    return {"ok": True}
```

## 7: What does Django do with an async view that calls synchronous code?

Django's async views run on the event loop. If the view calls a synchronous ORM method directly, Django raises `SynchronousOnlyOperation` to stop you from blocking the loop. You can wrap sync code with `sync_to_async` to run it in a thread, or use the async ORM methods such as `aget`, `acreate` and `asave`. Django also has `async_to_sync` for the reverse case, calling async code from a sync view.

## 8: What is a worker process, and why do Python web servers run several?

A worker is a separate OS process that runs its own copy of your app and its own interpreter. Because each process has its own GIL, several workers let you use several CPU cores for request handling. Each worker also gives you fault isolation: a crash in one process does not take down the others. The cost is memory, since every worker loads the app and its dependencies.

## 9: What is the role of Gunicorn in a Python deployment?

Gunicorn is a process manager for WSGI and, with a worker class, ASGI apps. It starts a master process, forks worker processes, restarts crashed workers, and handles graceful reloads. For Django, it is the usual production server behind a reverse proxy. For FastAPI, it runs Uvicorn worker classes so you get process management plus async request handling.

## 10: What is the role of Uvicorn?

Uvicorn is an ASGI server built on uvloop and httptools when those are installed. It handles HTTP/1.1, WebSockets and the ASGI lifespan protocol. FastAPI's development command `fastapi dev` uses it, and production setups run it either directly with `--workers` or under Gunicorn as a process manager.

## 11: What is the difference between a Django project and a Django app, and why does it matter for structure?

A project is the settings, URL root and deployment entry point. An app is a package with its own models, views, migrations and tests, such as `billing` or `accounts`. The structure matters because apps are the natural unit for boundaries. A clean project keeps apps focused on one domain, with explicit imports between them, so you can later split an app into its own service if needed.

## 12: How does FastAPI dependency injection differ from Django middleware?

FastAPI dependencies are functions declared in the signature of a route, such as `user = Depends(get_current_user)`. They run per request, can be shared across routes, and can be overridden in tests. Django middleware wraps every request globally, in a fixed order defined in settings. Use middleware for cross-cutting work such as sessions, security headers or request IDs, and dependencies for per-route inputs such as the current user or a database session.

## 13: What is a modular monolith?

A modular monolith is one deployable application split into modules with strict boundaries. Each module owns its models, service layer and public interface, and other modules call only that interface. You get simple deployment and transactions, while keeping the option to extract a module into a service later. In Django, each app is a natural module. In FastAPI, each package with its own routers and services plays the same role.

## 14: What are the main reasons to split a monolith into services?

Teams split a monolith when different parts need to scale or release independently, when a module has very different load or reliability needs, or when separate teams need to own their code and deployments. Splitting also adds network calls, partial failures, distributed data and more operations work. Most Python teams should first split out a clear hot spot, such as ML inference or PDF generation, and keep the rest as one application.

## 15: What is a Pydantic model and what role does it play at an API boundary?

A Pydantic model is a class with typed fields that validates and parses input data. At an API boundary, it checks incoming JSON, converts types, applies constraints, and produces a clean Python object. FastAPI uses Pydantic models for request bodies and response schemas. The result is a clear contract: bad input is rejected with a 422 response before your business logic runs.

## 16: How does FastAPI use type hints to generate OpenAPI docs?

FastAPI reads the function signature, the path and query parameters, the request body models and the `response_model` at startup. It builds an OpenAPI schema from them and serves interactive docs at `/docs` and the raw schema at `/openapi.json`. Because the schema comes from the code, documentation and validation stay in sync, which matters when other teams or generated clients depend on the API.

## 17: What is API versioning and what are the common strategies?

API versioning lets you change a contract without breaking existing clients. The common strategies are a version in the URL path (`/v1/orders`), a version in a custom header, and a media type version in the Accept header. URL versioning is the easiest to route, cache and debug, so most teams choose it. The main rule is to version when a change breaks clients, and to keep old versions alive for a published deprecation window.

## 18: What is a stateless service and why does it matter for Python web apps?

A stateless service keeps no request state in its own memory between requests. Any instance can serve any request because the state lives in a database, cache, or token. This matters for Python because you run several worker processes and several containers, and a request may land on any of them. Session data in process memory would be lost or inconsistent across workers.

## 19: Where should session state live when you run several workers?

Store sessions in a shared backend such as the database, Redis, or signed cookies. Django defaults to database-backed sessions, and you can switch to a cache-backed session engine with Redis. For FastAPI, use signed JWTs or opaque session tokens that map to a Redis or database record. Avoid module-level dicts for sessions, because each worker process has its own copy.

## 20: What is connection pooling and why does it matter for Python web apps?

A connection pool keeps a set of open database connections and hands them to requests as needed, instead of opening a new TCP and TLS connection each time. Opening connections is slow and the database has a hard limit on them. In a Python app, each worker process has its own pool, so the total number of connections is workers multiplied by pool size, which must stay under the database limit.

## 21: What is a cache, and what cache layers exist in a Django or FastAPI stack?

A cache stores the result of expensive work so later requests can reuse it. Common layers are the browser and CDN for HTTP responses, the reverse proxy, an in-process cache, a shared cache such as Redis or Memcached, and the database's own buffer cache. Django has a built-in cache framework with a Redis backend, and FastAPI usually uses a Redis client or a library such as `fastapi-cache2`.

## 22: What is the cache-aside pattern?

In cache-aside, the application checks the cache first. On a miss, it loads the data from the database, writes it to the cache with a TTL, and returns it. On writes, the application updates the database and deletes or updates the cache key. It is simple and common, and the main risk is a short window where the cache holds stale data after a write.

## 23: What is a background job and when should work move out of the request?

A background job is work that runs after the response is sent, or outside the request cycle entirely. Move work out of the request when it is slow, depends on third-party services, can fail and retry, or is not needed for the user's immediate response. Examples are sending email, generating reports, resizing images and calling an ML model for batch scoring.

## 24: What is the difference between Celery, RQ and Dramatiq at a high level?

Celery is the most feature-rich option, with scheduling through Celery Beat, complex workflows, many brokers and a large ecosystem. RQ is simpler, Redis-only, and easy to understand, which suits small to medium workloads. Dramatiq is a lean, reliable worker with good defaults for retries and message acknowledgement, and it also supports RabbitMQ and Redis. Pick based on scheduling, broker and operational needs rather than popularity.

## 25: What is an idempotent task?

An idempotent task produces the same result when it runs more than once with the same input. Queues usually deliver jobs at least once, so a worker may run the same job twice after a crash or timeout. You make tasks idempotent by using unique keys for side effects, checking whether work is already done, and writing results with upserts or conditional updates.

## 26: What is a WebSocket and how does it differ from HTTP polling?

A WebSocket is a persistent, two-way connection over a single TCP connection after an HTTP upgrade handshake. The server can push messages without the client asking. HTTP polling repeats full requests on a timer, which wastes bandwidth and adds latency. WebSockets suit chat, live dashboards and collaborative editing, but each open connection holds server resources.

## 27: What is Django Channels?

Django Channels extends Django to handle WebSockets and other long-lived protocols through ASGI. It adds consumers, which are classes that handle connect, receive and disconnect events, and a channel layer, usually backed by Redis, that lets consumers on different servers send messages to each other. Channels keeps your Django models, auth and admin, so it fits apps that already use Django.

## 28: What is observability and what are its three pillars?

Observability is the ability to understand what a running system is doing from the data it emits. The three pillars are logs (discrete events with context), metrics (numeric time series such as request rate, latency and error rate), and traces (the path of one request across services and components). Good systems link the three with request IDs and trace IDs, so an engineer can move from an alert to the failing request.

## 29: What is structured logging and why use it?

Structured logging writes each log line as a machine-readable record, usually JSON, with fixed fields such as level, timestamp, request ID, user ID and duration. It makes logs searchable and filterable in tools such as Loki, Elasticsearch or Datadog. Plain text logs force you to parse strings with regular expressions, which breaks when someone changes a message format.

## 30: What is a health check, and what is the difference between liveness and readiness?

A health check is an endpoint that reports the state of a service. A liveness check answers whether the process is stuck and should be restarted. A readiness check answers whether the instance can take traffic right now, for example after the database connection and model weights are loaded. Keep liveness cheap and independent of dependencies, so a database outage does not restart every pod.

## 31: How do you configure Django settings for different environments?

Keep shared defaults in one settings module, and load environment-specific values from environment variables. Some teams use separate modules such as `settings/dev.py` and `settings/prod.py`, and select one with `DJANGO_SETTINGS_MODULE`. Secrets such as `SECRET_KEY` and database passwords should come from the environment or a secrets manager, never from the repository.

## 32: What does a 12-factor approach to configuration mean for FastAPI and Django?

The 12-factor app rule is that config lives in the environment, not in code. Both frameworks can follow it by reading values such as database URLs, cache URLs, debug flags and allowed hosts from environment variables. For FastAPI, `pydantic-settings` loads and validates these values into one typed object at startup, so a missing variable fails fast.

## 33: What is the role of a reverse proxy in front of Gunicorn or Uvicorn?

A reverse proxy such as Nginx, Caddy, or a cloud load balancer terminates TLS, serves static files, buffers slow clients, enforces request size and timeout limits, and forwards traffic to app workers. Python servers are not built to face slow clients or the public internet directly, so the proxy protects the workers from slowloris-style attacks and large uploads.

## 34: What does horizontal scaling mean for a Python API?

Horizontal scaling means running more copies of the service and spreading traffic across them. For a Python API, each copy is a container with a fixed number of worker processes. This works best when the service is stateless, so any instance can handle any request. The load balancer and the shared database or cache must also scale, or they become the bottleneck.

## 35: What is vertical scaling and when is it the right first step?

Vertical scaling means giving one machine more CPU, memory or faster disks. It is the right first step when the app is small, the bottleneck is clear, and a bigger instance is cheaper than engineering time. For Python, it also helps when you need more memory for model weights or caches. The limit is that one machine has a ceiling and is still a single point of failure.

## 36: What is a multi-tenant SaaS application?

A multi-tenant SaaS application serves many customers, called tenants, from one shared deployment. Each tenant's data must stay isolated, while the code, infrastructure and operations are shared. This lowers cost per customer and simplifies upgrades. The main design work is deciding how to isolate data and how to keep one noisy tenant from slowing down the others.

## 37: What are the common tenancy models for a database?

There are three common models. A shared schema with a tenant ID column on every table is cheapest and simplest to run. A schema per tenant gives stronger isolation and easier per-tenant restores, but many schemas make migrations slower. A database per tenant gives the strongest isolation and cost tracking, but it has the highest operational overhead. Most products start with a shared schema and add isolation for large customers.

## 38: What is the Django ORM and what does it do with a QuerySet?

The Django ORM maps Python model classes to database tables and lets you query them with Python code instead of raw SQL. A QuerySet describes a query: you can filter, order and annotate it, and Django turns it into SQL when you iterate it, slice it, or call a method such as `count()` or `first()`. Understanding when SQL runs is the key to avoiding performance surprises.

## 39: What is lazy evaluation of QuerySets?

A QuerySet does not hit the database when you create or chain it. It runs the query the first time you evaluate it, for example in a loop, a `list()` call, or a template. It then caches the result on that QuerySet object. This lets you build complex queries cheaply, but it also means that reusing the same QuerySet in several places can trigger one query, and creating new ones in a loop can trigger many.

## 40: What is the N+1 query problem?

N+1 happens when code runs one query to fetch a list of parent rows and then one extra query for each row to fetch a related object. For 100 orders that each need their customer, you run 101 queries instead of 2. It is slow because each round trip adds network and database overhead. In Django, the usual fix is `select_related` or `prefetch_related` on the first query.

## 41: Why should migrations run as a separate deploy step?

Migrations change the schema, and the new code may need that change before it starts, or the old code may still run while the change applies. Running migrations inside every app process can race when several workers or pods start at once. A dedicated migration job runs once per deploy, reports failures clearly, and lets you control the order between schema changes and code rollout.

## 42: What is rate limiting and where should it live?

Rate limiting caps how many requests a client can make in a time window, to protect the service and control cost. It can live at the edge, such as a CDN or API gateway, in the reverse proxy, or in the app with a shared store such as Redis. Edge limits protect against floods cheaply, while app-level limits can use the user or tenant ID, which the edge may not know.

## 43: What is an ML model serving API?

An ML model serving API exposes a trained model over HTTP so other services can request predictions. It loads the model at startup, validates inputs with a schema, runs inference, and returns predictions with a version ID. Serving differs from a normal API because inference can be slow, memory heavy and sensitive to batch size, so the design focuses on warm loading, resource limits and safe rollouts.

## 44: Why do Python services need explicit timeouts for outbound calls?

Without a timeout, a call to a slow dependency can hang a worker indefinitely, and enough hung workers take the whole service down. Set a connect timeout and a read timeout on every HTTP client, and a timeout on database queries. `httpx` and `requests` both support timeouts, and `requests` has no default timeout, so it is easy to forget.

## 45: What is the difference between a process and a thread in Python?

A process has its own memory space, its own interpreter and its own GIL. A thread shares memory with other threads in the same process but runs under the same GIL in CPython. Processes give you real parallel CPU work and fault isolation at the cost of memory. Threads are cheap and suit blocking I/O, but they do not parallelize pure Python code in the default build.

## 46: What is the asyncio event loop?

The event loop is the scheduler that runs coroutines in one thread. When a coroutine awaits I/O, the loop switches to another ready task. This handles thousands of open connections in one process, as long as no task blocks the loop. In FastAPI and Uvicorn, every async request runs on this loop, so one blocking call slows all requests on that process.

## 47: What is backpressure and why does it matter for Python services?

Backpressure is a way for a slow consumer to slow down its producers instead of being overwhelmed. In a web service, it appears as bounded queues, limited concurrency, and clear 429 or 503 responses when the service is full. Without it, requests pile up in memory, latency explodes and workers run out of memory. Set explicit limits on worker counts, queue sizes and connection pools.

## 48: What does a CDN do for a Django site?

A CDN caches static files and cacheable HTML or API responses close to users. For a Django site, it serves CSS, JavaScript and images from edge locations, which reduces load on your Python workers. It also reduces latency for users far from your origin. Use `Cache-Control` headers so the CDN knows what is safe to cache, and avoid caching responses that contain user-specific data.

## 49: What is the role of a message broker in background work?

A message broker stores jobs between the process that creates them and the workers that run them. Common brokers are Redis, RabbitMQ and Amazon SQS. The broker decouples producers from consumers, lets you scale workers separately, and buffers spikes. It also introduces new failure modes, such as lost messages, duplicate delivery and a backlog that grows without alerts.

## 50: What is eventual consistency and where does it show up in Python back-ends?

Eventual consistency means that copies of data may disagree for a short time but converge later. It shows up with read replicas, caches, search indexes and events sent to other services. A user may update a profile and see the old value briefly on another page. Designing for it means deciding which reads must be fresh, using read-after-write routing for those, and accepting delay elsewhere.

# Moderate Questions (51-100)

## 51: How do you choose the number of workers for a container running Gunicorn or Uvicorn?

Start from the CPU limit of the container, not the host. A common starting point for CPU-bound Django work is one worker per CPU core, plus one spare. For async FastAPI workers, fewer processes with more concurrency often works better, because each process can wait on many I/O calls at once. Then load test, and watch memory, since each worker holds its own copy of the app and any loaded models.

## 52: How do sync workers and async workers differ in concurrency?

A sync Gunicorn worker handles one request at a time, so concurrency equals the number of workers. Gunicorn's `gthread` worker adds threads per process, which helps blocking I/O. An async worker handles many requests per process on an event loop, so one worker can keep many connections open while they wait on I/O. Async workers do not help CPU-bound code, and a blocking call in them stalls every request in that worker.

## 53: How do you run FastAPI in production with Gunicorn today?

Install Gunicorn and the `uvicorn-worker` package, then start the app with the worker class. A typical command is `gunicorn app.main:app -k uvicorn_worker.UvicornWorker --workers 4 --bind 0.0.0.0:8000`. The Uvicorn project deprecated the old `uvicorn.workers.UvicornWorker` class in favor of the separate package, so new projects should use `uvicorn-worker`. Check the current Uvicorn docs before you copy an older command.

## 54: How do you handle graceful shutdown and worker timeouts?

On a deploy or scale-down, the process manager sends a termination signal. Gunicorn stops accepting new connections and waits for in-flight requests up to `graceful_timeout`, then kills the worker. Set `timeout` high enough for your slowest legitimate request, and keep it below the load balancer's idle timeout. Make background tasks and streaming responses handle shutdown too, so they do not lose data when a pod exits.

## 55: How do max requests and worker recycling help with memory growth?

Gunicorn's `max_requests` and `max_requests_jitter` restart a worker after a set number of requests. The jitter spreads restarts so workers do not all recycle at once. This hides slow memory growth caused by leaks or fragmentation in long-running processes. It is a mitigation, not a fix, so you should still find and remove the leak, and watch for the cost of restarts during traffic spikes.

## 56: When would you use threads inside a Gunicorn sync worker?

Use the `gthread` worker class when your Django views spend most of their time waiting on I/O, such as calling a payment API, and you want more concurrency without more processes. Threads share memory, so the process uses less RAM than extra workers. They do not speed up CPU-bound code because of the GIL. Also check that your libraries are thread-safe, since shared module-level state can break under threads.

## 57: How does the GIL affect threads in a Django app doing CPU work?

In the default build, only one thread runs Python bytecode at a time, so a CPU-heavy view running in four threads takes about as long as one thread would, plus switching overhead. You see no gain and sometimes a loss in response time for other requests. Move CPU work into a separate worker process or task queue, or use native libraries that release the GIL while they compute.

## 58: How do you offload CPU-bound work from a FastAPI endpoint?

Send the work to a background job queue and return a job ID, then let the client poll or receive a WebSocket message when it is done. For short CPU tasks that must finish in the request, use `asyncio` with `loop.run_in_executor` and a `ProcessPoolExecutor`, so the work runs in another process. Keep the pool size bounded, because each process has its own memory cost.

```python
import asyncio
from concurrent.futures import ProcessPoolExecutor
from fastapi import FastAPI

app = FastAPI()
pool = ProcessPoolExecutor(max_workers=4)

def heavy_compute(n: int) -> int:
    return sum(i * i for i in range(n))

@app.get("/compute/{n}")
async def compute(n: int):
    loop = asyncio.get_running_loop()
    result = await loop.run_in_executor(pool, heavy_compute, n)
    return {"result": result}
```

## 59: What is a process pool executor and when do you use it?

A process pool executor is a set of worker processes that run functions you submit, returning futures for the results. It is the standard way to run CPU-bound Python code in parallel without the GIL limit. The function and its arguments must be picklable, and each call pays serialization cost. Use it for short, independent computations, and use a real job queue for work that takes minutes or must survive a restart.

## 60: What blocks the event loop in FastAPI and how do you find it?

Common blockers are synchronous HTTP clients, synchronous database drivers, file I/O, `time.sleep`, large JSON parsing and CPU loops inside `async def` handlers. To find them, enable asyncio debug mode, which logs callbacks that take longer than 100 ms by default. You can also watch the event loop lag metric, or use a sampling profiler on a staging instance under load.

## 61: How do you avoid blocking calls in async Django views?

Use async-native libraries such as `httpx.AsyncClient` for HTTP and the async ORM methods such as `aget`, `acreate`, and async iteration with `async for`. For sync-only code, wrap it with `sync_to_async(..., thread_sensitive=True)` so it runs in a thread. Keep the view thin, and move heavy work to a background job. Test under load, because a single blocking call can look fine in a unit test.

## 62: How does the Django ORM behave in async views?

Django 4.1 and later have async versions of many QuerySet methods, such as `aget`, `acount`, `afirst` and `acreate`, and async iteration with `async for`. Each query still runs in a thread under the hood, because the database driver used by Django is synchronous. This keeps the event loop free but does not make the database itself faster. Also check the ORM's async coverage for each release, because some operations still need `sync_to_async`.

## 63: How do you fix N+1 queries with select_related and prefetch_related?

Use `select_related` for forward foreign keys and one-to-one relations, which Django implements with a SQL JOIN in the same query. Use `prefetch_related` for reverse foreign keys and many-to-many relations, which runs one extra query per relation and joins the results in Python. The choice matters because `select_related` on a many relation would multiply rows.

```python
orders = Order.objects.select_related("customer").prefetch_related("items__product")
for order in orders:
    print(order.customer.email)            # no extra query
    for item in order.items.all():        # no extra query per order
        print(item.product.name)
```

## 64: When do you use Prefetch objects with a filtered queryset?

Use `Prefetch` when you need only part of the related rows, or need to attach a custom queryset with ordering or annotations. For example, you might load only active invoices or the latest three comments. Pass a `Prefetch` with a `queryset` and a `to_attr` name, so the result is stored in a list you can read without another query.

```python
from django.db.models import Prefetch

authors = Author.objects.prefetch_related(
    Prefetch(
        "book_set",
        queryset=Book.objects.filter(published=True).order_by("-year"),
        to_attr="published_books",
    )
)
```

## 65: How do you find N+1 queries in development and CI?

Use Django Debug Toolbar's SQL panel locally to see query counts per request. In tests, wrap the code in `assertNumQueries` or `CaptureQueriesContext` so an unexpected extra query fails the test. Some teams also log warnings in development when a request runs more than a set number of queries. Catching N+1 early is cheaper than finding it in production dashboards.

## 66: How do only, defer and values reduce payload and query cost?

`only()` loads a named set of fields and defers the rest, which cuts memory and data transfer for wide tables. `defer()` does the reverse, skipping large fields such as text or JSON blobs you do not need. `values()` and `values_list()` return dictionaries or tuples instead of model instances, which is faster for read-only API responses. Accessing a deferred field later costs an extra query, so check your access patterns.

## 67: How do bulk_create, bulk_update and iterator help large workloads?

`bulk_create` and `bulk_update` send many rows in batches, which is much faster than saving one object at a time. Use `batch_size` to control the size of each statement. `iterator()` streams rows from the database cursor instead of loading the whole result into memory, which helps for large exports. Note that bulk methods skip `save()` and signals, so run any side effects yourself.

## 68: How do you set transaction boundaries with atomic()?

`transaction.atomic()` wraps a block in a transaction, committing at the end or rolling back on an exception. Put it around the minimal set of writes that must succeed together, not around external HTTP calls, because the database transaction would stay open during the network wait. Nested `atomic()` blocks create savepoints. Use `on_commit()` to send messages or enqueue jobs only after the transaction succeeds.

## 69: How do you prevent lost updates with select_for_update?

`select_for_update()` locks the selected rows until the transaction ends, so another transaction cannot change them in between. Use it inside `atomic()` when you read a value, compute a new one, and write it back, such as a stock count or a wallet balance. It serializes those writes, so keep the locked section short. For high contention, consider a conditional update with `F()` expressions instead.

```python
from django.db import transaction

with transaction.atomic():
    item = Stock.objects.select_for_update().get(sku=sku)
    if item.quantity < qty:
        raise ValueError("not enough stock")
    item.quantity -= qty
    item.save(update_fields=["quantity"])
```

## 70: How does connection pooling work with Django and Gunicorn workers?

Django opens one database connection per thread or per process, and `CONN_MAX_AGE` controls how long it keeps that connection open between requests. Each Gunicorn worker has its own connection, so total connections equal workers multiplied by threads. Django does not provide a built-in pool, so teams use a pooler such as PgBouncer in front of PostgreSQL. Make sure the total never exceeds the database's connection limit.

## 71: How do you pool connections in FastAPI with SQLAlchemy?

Create one async engine per process at startup with `create_async_engine`, and set `pool_size`, `max_overflow` and `pool_pre_ping`. SQLAlchemy's pool is per process, so the total connections equal workers times the pool size plus overflow. Dispose of the engine in the lifespan shutdown. Open sessions per request through a dependency, so each request returns its connection when it ends.

## 72: What role does PgBouncer play and which pool mode do you choose?

PgBouncer is a lightweight proxy that multiplexes many client connections over a few real PostgreSQL connections. In transaction mode, a server connection is returned to the pool after each transaction, which allows many more clients. The trade-off is that session features such as session-level prepared statements, advisory locks and `SET` values do not persist across transactions. Check your driver and ORM settings before you pick this mode.

## 73: How do CONN_MAX_AGE and CONN_HEALTH_CHECKS work in Django?

`CONN_MAX_AGE` sets how many seconds a persistent connection can be reused before Django closes it. Set it to a value such as 60 to avoid the cost of reconnecting on every request. `CONN_HEALTH_CHECKS` tells Django to check that a reused connection is still alive before a request uses it, which helps after a database failover or a proxy restart. Setting `CONN_MAX_AGE` to `None` keeps the connection open forever, which is risky with proxies that drop idle connections.

## 74: How do you cache a Django view or a template fragment?

Use the `cache_page` decorator or the `cache_control` helpers for whole views, and the `{% cache %}` template tag for a fragment. Vary the cache by the inputs that change the output, such as query parameters, language or tenant, with `vary_on_headers` or a custom key. Never cache a response that contains one user's private data unless the key includes that user.

## 75: How do you use Django's low-level cache API safely?

Use `cache.get`, `cache.set` and `cache.delete` with explicit TTLs and clear key names that include the version and tenant. `cache.get_or_set` computes a value on a miss. Keep values small and serializable, and avoid caching querysets, because they carry a database connection and get evaluated later. Test the behavior when the cache is down, so the app degrades instead of failing every request.

## 76: How do you cache results in FastAPI with Redis?

Use an async Redis client, such as `redis.asyncio`, created once in the lifespan and shared through a dependency. Store JSON strings with an expiry, using a key built from the endpoint and its parameters. A small cache decorator or middleware can wrap the logic, but keep it explicit for endpoints that depend on the user, since the key must include who is asking.

## 77: How do you invalidate caches reliably?

Delete or overwrite the cache key in the same code path that changes the source data, ideally after the transaction commits, so another request cannot reload old data into the cache. Use short TTLs as a safety net. For many related keys, use a version number in the key prefix and bump the version to invalidate a whole group at once. Event-driven invalidation with a message after commit scales better across services.

## 78: What is a cache stampede and how do you prevent it?

A cache stampede happens when a popular key expires and many requests miss at once, all querying the database for the same value. To prevent it, use a lock so only one request recomputes the value while others wait or receive a slightly stale copy. You can also add random jitter to TTLs so keys do not expire together, or refresh hot keys in the background before they expire.

## 79: How do you set up Celery with Django and why does it need its own worker?

Create a Celery app in a `celery.py` module, load settings from the Django settings with a `CELERY_` prefix, and call `autodiscover_tasks`. The worker runs as a separate process or container with the same code, started with the `celery worker` command. It needs its own process because it consumes jobs from a broker, and mixing it into the web process would couple scaling and memory use. The web process only publishes tasks.

## 80: How do you design idempotent Celery tasks with retries?

Use `autoretry_for`, `retry_backoff` and `max_retries` for transient errors, and make the task safe to run twice. Store an idempotency key, such as an order ID plus an operation name, and check it before side effects. Use database upserts for writes and external API idempotency keys where the provider supports them. Retry only errors that can succeed later, and send the rest to a dead letter store for review.

## 81: How do you choose between Celery, RQ and Dramatiq for a project?

Choose Celery when you need periodic tasks, complex chains and groups, multiple brokers, or a large team familiar with it. Choose RQ when you already run Redis, want very simple code, and have modest needs. Choose Dramatiq when you want strong defaults for retries and acknowledgement with a smaller API. Test the chosen library with your broker under failure, because the default behavior around acknowledgement and redelivery varies.

## 82: How do you run scheduled jobs in a Python system?

Use Celery Beat for schedules that belong to the application, or a Kubernetes CronJob or cloud scheduler for jobs that run as separate containers. Make sure only one scheduler runs at a time, since two beat processes will enqueue duplicate jobs. Keep scheduled tasks idempotent and record the last successful run, so a missed or repeated tick does no harm.

## 83: Why should background tasks receive IDs instead of full objects?

Passing a full object serializes its state at enqueue time, which may be stale when the job runs. It also makes the payload large and can leak sensitive fields into the broker. Pass the primary key, load the object inside the task, and act on the current state. Check the state again before the side effect, since the record may have changed or been deleted while the job waited.

## 84: How do you build a WebSocket chat with Django Channels?

Define a consumer class that extends `AsyncWebsocketConsumer`, implement `connect`, `receive` and `disconnect`, and join a group named after the room. Route WebSocket paths in an ASGI routing module, and serve the app with an ASGI server such as Daphne or Uvicorn. Authenticate in `connect` by reading the scope user from Django's auth middleware, and close the connection if the user is not allowed in the room.

## 85: How do you scale Django Channels across several servers?

Configure a channel layer backed by Redis, so a message sent by a consumer on one server reaches group members on every server. Each server keeps its own WebSocket connections, so you need sticky routing only if you store state in memory. Watch Redis memory and throughput, because every message passes through it, and set expiry on channel layer capacity to avoid unbounded queues.

## 86: How do you implement WebSockets in FastAPI and authenticate them?

Declare a route with `@app.websocket("/ws")` and a `WebSocket` parameter, call `await websocket.accept()`, then loop on `receive_text` or `receive_json`. Browsers cannot set custom headers on WebSocket handshakes, so pass a short-lived token in the query string or read the cookie during the handshake. Validate the token before accepting, and close with an error code when it fails.

```python
from fastapi import FastAPI, WebSocket, WebSocketException, status

app = FastAPI()

@app.websocket("/ws")
async def ws(websocket: WebSocket, token: str | None = None):
    if not token or not is_valid_token(token):   # your own check
        raise WebSocketException(code=status.WS_1008_POLICY_VIOLATION)
    await websocket.accept()
    while True:
        message = await websocket.receive_text()
        await websocket.send_text(f"echo: {message}")
```

## 87: How do you handle authentication in a FastAPI dependency chain?

Write a dependency that reads the bearer token, verifies it and returns the current user, then depend on it in routes that need auth. Stack dependencies for narrower checks, such as `require_role("admin")`, which itself depends on the current user. FastAPI caches a dependency result within one request, so the token is verified once. Keep the check in one module, so a change to token rules happens in one place.

## 88: How do you structure a large FastAPI project?

Group code by domain rather than by layer. A common layout has one package per domain, each with its own `router.py`, `schemas.py` for Pydantic models, `services.py` for business logic, and `repository.py` for data access. A top-level `main.py` creates the app and includes routers, and a `core` package holds settings, database setup and shared dependencies. Keep routers thin, so tests can call services directly.

## 89: How do you structure a large Django project with apps and domains?

Create one Django app per business domain, such as `accounts`, `billing` and `catalog`, and keep each app's models, services and views inside it. Put shared utilities in a `common` app with no domain logic. Use a `services.py` module for business rules, so views and tasks call the same code. Keep imports one way between apps, and avoid circular imports by moving shared types into the lower-level app.

## 90: When do you split a Django monolith into services, and what stays together?

Split when a domain has its own scaling, release cadence or team, and when its data can be owned by one service. Keep together the data that must change in one transaction, such as an order and its line items. Move the boundary behind an API or events, and replace joins across the boundary with calls or local copies of reference data. Extract one service at a time, and keep the monolith running while you move traffic.

## 91: How do you use Pydantic for request and response validation with separate schemas?

Use separate models for input, output and storage, such as `UserCreate`, `UserRead` and the ORM model. The input model rejects unknown or read-only fields, and the output model hides secrets such as password hashes. FastAPI's `response_model` filters the output. Keeping them separate lets you change the database shape without breaking the public API.

```python
from pydantic import BaseModel, ConfigDict, EmailStr

class UserCreate(BaseModel):
    model_config = ConfigDict(extra="forbid")
    email: EmailStr
    password: str

class UserRead(BaseModel):
    id: int
    email: EmailStr
```

## 92: How do you validate configuration with pydantic-settings?

Create a `BaseSettings` subclass with typed fields, such as `database_url: str` and `debug: bool = False`. It reads environment variables and an optional `.env` file, converts types, and raises a validation error at startup when a required value is missing. Create the settings object once and inject it through a dependency, so tests can override it. This catches broken deployments before they receive traffic.

## 93: How do you version a FastAPI API with routers?

Create one `APIRouter` per version, such as `api_v1` and `api_v2`, with its own prefix like `/v1` and `/v2`. Include each router in the app, and reuse services underneath so you do not copy business logic. Keep v1 schemas frozen once published, and add new fields only in a compatible way. Mark old routes as deprecated in OpenAPI and log their usage, so you know when clients have moved.

## 94: How do you version a Django REST API?

Django REST Framework supports versioning by URL path, query parameter, Accept header or request header through its versioning classes. URL path versioning is easiest to route and document. Keep one set of services behind two serializer or view layers, and use a version check in the serializer when behavior differs. Set a sunset date and track traffic per version before removing an old one.

## 95: How do you add request IDs and structured logs in both frameworks?

Generate or read an `X-Request-ID` header in middleware, store it in a context variable, and add it to every log record. In Django, a middleware class does this, and a logging filter adds the value to each record. In FastAPI, use a pure ASGI middleware or a library such as `asgi-correlation-id`. Return the same ID in the response header so support tickets can be traced back to logs.

## 96: How do you instrument FastAPI and Django with OpenTelemetry?

Install the OpenTelemetry SDK and the instrumentation packages for your framework, database driver and HTTP client, then configure an exporter to an OpenTelemetry Collector. For FastAPI, `opentelemetry-instrumentation-fastapi` wraps the app. For Django, `opentelemetry-instrumentation-django` traces views, and the database and Redis instrumentations add spans for queries and cache calls. Set the service name and environment as resource attributes, so traces are easy to filter.

## 97: How do you containerize a Python API for production?

Use a slim base image with a pinned Python version, a multi-stage build that installs dependencies in a builder stage, and a non-root user in the final image. Copy only the app code and the installed packages, set `PYTHONUNBUFFERED=1` for logs, and run the server with exec form so it receives signals. Put dependency installation before the code copy so Docker caches the layer. Keep secrets out of the image.

## 98: How do you run migrations safely during a rolling deploy?

Use expand and contract changes. First add new nullable columns or tables that old code ignores, deploy code that writes both, backfill, switch reads, and only then drop old columns in a later release. Avoid long locking operations such as adding a column with a volatile default on a large table, and build indexes concurrently on PostgreSQL. Run migrations as a separate job before the new pods start receiving traffic.

## 99: How do you serve static files in Django in production?

Set `STATIC_ROOT`, run `collectstatic` during the image build, and serve the files from the reverse proxy or a CDN, not from Django. Use `ManifestStaticFilesStorage` or a storage backend that adds content hashes to file names, so browsers and CDNs can cache files for a long time. Uploaded media should go to object storage such as S3, with signed URLs for private files.

## 100: How do you debug a slow endpoint in a Python API?

Start with metrics and traces to see whether time goes to the database, an outbound call, serialization or the event loop. Then reproduce the request with production-like data and profile it with `py-spy` or `cProfile`, and check query counts with the ORM logs. Look for N+1 queries, missing indexes, large payloads and blocking calls in async code. Fix the largest contributor first, then measure again to confirm the gain.

# Advanced Questions (101-150)

## 101: What changes for the GIL in free-threaded Python 3.13 and 3.14?

Free-threaded builds, marked with a `t` suffix such as `python3.14t`, run without the GIL, so threads can run Python code in parallel inside one process. Python 3.13 shipped this as experimental, and PEP 779 made it officially supported in 3.14, though still optional and not the default build. The gains show up for CPU-bound threaded work. The cost is some single-thread slowdown and extra locking inside the runtime, and C extensions must be built and tested for it.

## 102: What must you check before running a web app on the free-threaded build?

Confirm that every compiled dependency ships a wheel for the `t` ABI, or that it builds from source, since a missing wheel means a failed install or a fallback to a slower path. Check that your own code and libraries do not rely on the GIL for atomic operations on shared state, such as module-level counters or dict updates from several threads. Load test with the same worker model you use in production, and compare memory and latency with the default build before you switch.

## 103: How does the ASGI lifespan protocol interact with worker startup?

The lifespan protocol lets an app run code once per server process, before it accepts requests and after it stops. FastAPI exposes it through a `lifespan` context manager, where you open database pools, load model weights, and close them on shutdown. Each worker process runs its own lifespan, so startup cost and memory are multiplied by the number of workers. Health checks should report ready only after the lifespan finishes.

## 104: How does an ASGI server handle concurrency inside one process?

An ASGI server such as Uvicorn runs one event loop per process, and each connection becomes a task on it. Concurrency comes from tasks waiting on I/O, so one process can hold thousands of open connections. CPU-bound code and blocking calls hold the loop and delay every other task. Scale CPU use with processes, and keep the loop free with async drivers, bounded thread pools for sync calls, and timeouts on each await.

## 105: How would you design an ML model serving API for production?

Load the model once per worker in the lifespan, validate inputs with Pydantic, and run inference in a bounded executor or on a dedicated model server such as Triton, TorchServe or KServe. Put model version and feature schema in each response, and keep a separate health check that reports readiness only after warm-up. Use batching for throughput, set request timeouts, and route traffic through a gateway that supports canary or shadow deployments. Store model artifacts in a registry, not inside the image when they change often.

## 106: How does dynamic micro-batching work for model inference?

Micro-batching collects requests that arrive within a short window, for example 5 to 10 ms, or until a maximum batch size, then runs one forward pass for the group. This raises GPU utilization because matrix operations work better on larger batches. In Python, you can use an asyncio queue and a background task that drains it, with each request holding a future for its own result. Tune the window against your latency budget, and handle a failed batch by retrying items individually.

## 107: How do you keep model weights in memory across requests, and what does preload do?

Load weights once per worker in the lifespan, not inside each request, and keep them on the right device. Gunicorn's `--preload` option imports the app in the master before forking, so workers share memory pages copy-on-write until something writes to them. Python reference counting touches objects and can break that sharing, so large NumPy or tensor arrays are the most likely to stay shared. Measure resident memory per worker, because preloading can also hide errors until a worker forks.

## 108: How would you design a multi-tenant SaaS on Django?

Start with a shared schema and a `tenant` foreign key on tenant-owned models, plus a per-request tenant resolved from the subdomain or the token. Add a tenant-aware manager or queryset so every query filters by tenant by default. Put tenant-scoped caches, file paths and background job arguments behind the same rule. Offer schema-per-tenant or database-per-tenant for large or regulated customers, and design the routing layer so moving a tenant later is a data migration, not a rewrite.

## 109: How do you enforce tenant isolation at the ORM layer?

Create a base model with a required `tenant` field and a custom manager whose `get_queryset` filters on the current tenant, read from a context variable set by middleware. Use a `save` override or default value to fill the tenant on create, so code cannot forget it. Add database-level protection too, such as PostgreSQL row-level security with a session variable, because application filters can be bypassed by raw SQL or a missed manager. Test cross-tenant access explicitly.

## 110: How do you prevent cross-tenant leaks in caches and background tasks?

Include the tenant ID in every cache key and in the namespace of any shared store, and never cache a response without that scope. Pass the tenant ID as an explicit argument to each background task, and set the tenant context inside the worker before any query runs, since the worker has no request context. Log the tenant with each job, and add tests where two tenants share an object ID to catch missing filters.

## 111: How do you scale a Django app for read-heavy traffic?

Add read replicas and route read queries to them using a database router, and use caches for hot, rarely changing data. Use connection poolers in front of each database, and move expensive reports to a replica or an analytics store. Add indexes based on query plans, and keep the write path small. Watch replication lag, because a read right after a write can return old data.

## 112: How does Django's database router work with replicas and replication lag?

A database router is a class with `db_for_read`, `db_for_write` and `allow_relation` methods. Django calls it to pick the database alias for each query. A router can send reads to a replica and writes to the primary. Replication lag means a user may not see their own write on the replica, so route reads that must be fresh to the primary, or use `using("default")` for those queries. Some teams pin a user to the primary for a few seconds after a write.

## 113: How do you handle long-running requests and timeouts end to end?

Each layer needs its own timeout, in a sensible order: the database statement timeout, the outbound HTTP client timeout, the Gunicorn or Uvicorn worker timeout, then the proxy and load balancer timeout, from the innermost outward. The outer limit must be larger than the inner ones, so the app can return its own error before the proxy cuts the connection. For work that takes minutes, return a job ID and poll, rather than holding a request open.

## 114: How do you design exactly-once-like processing for background jobs?

Exactly-once delivery is not available in most brokers, so build effectively-once processing. Give each job a unique ID, record it in the same database transaction as the side effect, and skip work that already has a record. Make external calls with idempotency keys, and check a state field before acting. Accept at-least-once delivery from the broker, and make every consumer safe to repeat.

## 115: What failure modes appear when the Celery broker or result backend goes down?

If the broker is down, the web process cannot enqueue, so requests that create jobs fail or need a fallback, such as an outbox table that a relay drains later. If the result backend is down, tasks may run but callers cannot read results, so avoid waiting on results in request handlers. Workers may also lose connections and reconnect with duplicated or stuck jobs. Use broker-side persistence, monitor queue depth and worker heartbeats, and set retry limits.

## 116: How do prefetch and acks_late affect job loss in Celery?

By default, a worker acknowledges a message before it runs the task, so a crash during the task loses the job. Setting `task_acks_late` acknowledges after the task finishes, so a crash causes redelivery. The worker also prefetches messages, so a high prefetch multiplier can hold many jobs in one worker's memory. Pair `acks_late` with idempotent tasks, since redelivery can run the same job twice, and use a lower prefetch for long jobs.

## 117: How do you handle a thundering herd after a cache flush or deploy?

When many keys expire together or the cache is empty, all requests hit the database at once. Prevent it by staggering TTLs with jitter, warming the cache before switching traffic, and using request coalescing so one request computes while others wait. Add rate limits and a circuit breaker on the database path, and serve stale values during recomputation when the business allows it. Test the cold-start path before a deploy.

## 118: How does connection pool exhaustion show up, and how do you diagnose it?

It shows up as requests that wait a long time and then fail with a timeout while acquiring a connection, and CPU stays low. Check the pool metrics, such as checked-out connections and waiters, and check the database's active connection count and long-running transactions. Common causes are a leaked session that never closes, a transaction left open during an external call, or too many workers for the database limit. Fix the leak, shorten transactions, and size pools from the database's capacity.

## 119: What happens to database connections across forks?

A connection opened in a parent process and inherited by a forked child is shared at the socket level, and two processes writing to it corrupt the protocol. Open database connections and create pools after the fork, in each worker's startup or lifespan. This matters when Gunicorn preloads the app, because module-level engines created at import time exist in the master and get copied. Django handles its own connections per process, but custom engines need care.

## 120: How do copy-on-write and reference counting affect preloaded workers?

After a fork, parent and child share memory pages until one writes to them. Python updates a reference count every time it touches an object, which writes to the object's page and forces a private copy. So a preloaded app with many Python objects, such as large dicts or lists of small objects, may end up with most pages copied anyway. Use arrays, NumPy buffers or `gc.freeze()` after import to keep large data shared, and measure with per-process RSS and proportional set size.

## 121: How do you profile a production Python service with low overhead?

Use a sampling profiler such as `py-spy` that attaches to a running process without code changes and has low overhead. Sample for a short window during a real traffic pattern, and export a flame graph. Pair it with continuous profiling tools, such as Pyroscope or Datadog profiler, for trends over time. Avoid `cProfile` on production traffic, because its tracing adds significant overhead.

## 122: How does asyncio's debug mode detect blocking code, and how do you tune it?

With debug mode enabled, asyncio logs callbacks and coroutine steps that take longer than the slow callback threshold, which defaults to 100 ms. You can set the threshold with `loop.slow_callback_duration`. Debug mode also adds overhead, so use it in staging or for targeted investigation, not on every production process. For always-on detection, export event loop lag as a metric and alert on its p99.

## 123: How do you secure a FastAPI or Django API with authentication, authorization and input limits?

Authenticate with short-lived tokens or sessions, and verify them on every request. Authorize per object, not only per route, so a user can change only their own records, and enforce tenant checks in the query. Limit request body size at the proxy and in the framework, validate all input with strict schemas, and cap pagination sizes. Log auth failures and rate limit login and token endpoints.

## 124: What are the common Django security settings for production?

Set `DEBUG = False`, a strong `SECRET_KEY` from the environment, and an explicit `ALLOWED_HOSTS`. Turn on `SECURE_SSL_REDIRECT`, `SESSION_COOKIE_SECURE`, `CSRF_COOKIE_SECURE`, and HSTS through `SECURE_HSTS_SECONDS`. Keep `SECURE_PROXY_SSL_HEADER` correct behind a proxy, and rely on Django's `check --deploy` command to list gaps. Also keep CSRF protection on for session-authenticated forms, and set `CSRF_TRUSTED_ORIGINS` for the front-end domains.

## 125: What are the risks of pickle in caches and task queues?

Pickle can run arbitrary code when it loads data, so anyone who can write to your cache or queue can execute code in your workers. Celery defaults to JSON, and Django's cache serializers default to pickle, which is a risk if the Redis instance is shared or exposed. Use JSON serializers, restrict network access to Redis and the broker, and enable authentication and TLS. Never accept pickled payloads from clients.

## 126: How do you prevent SSRF and mass assignment in Python APIs?

For SSRF, do not fetch user-supplied URLs directly. Resolve the host, block private and link-local ranges, allow only specific schemes and ports, and disable redirects or re-check each hop. For mass assignment, never pass the request body straight into a model. Use a Pydantic schema or a serializer with an explicit allowlist of writable fields, and keep fields such as `is_admin`, `tenant_id` and `balance` out of it.

## 127: How do you handle large file uploads without blocking workers?

Stream uploads directly to object storage with presigned URLs, so the bytes never pass through the Python worker. The client uploads to storage, then calls the API to register the file, which enqueues processing. If the app must receive the bytes, use streaming reads with a size limit, and avoid loading the whole file into memory. Scan and process files in a background job, and check content type on the server, not from the file name.

## 128: How do you design rate limiting across multiple instances?

Keep counters in a shared store, usually Redis, so every instance sees the same count. Use a fixed or sliding window with an atomic increment and expiry, such as a Lua script or a sorted set. Key the limit by user, tenant, API key or IP, depending on the threat. Accept a small error margin for speed, and decide what happens if the store is down, fail open for availability or fail closed for protection.

## 129: How do you design zero-downtime deployments for Gunicorn or Uvicorn?

Run new containers alongside old ones, wait for readiness, shift traffic at the load balancer, then drain the old instances. Gunicorn supports graceful reload with `SIGHUP`, which starts new workers before stopping old ones. Keep the schema backward compatible during the overlap, and make both versions of the code work with the same database and queue messages. Set `graceful_timeout` so long requests finish during drain.

## 130: How do Kubernetes probes and graceful shutdown interact with Python workers?

On pod deletion, Kubernetes sends SIGTERM, waits for `terminationGracePeriodSeconds`, then sends SIGKILL. The process manager must forward the signal to workers, and the app must stop accepting new work. A readiness probe that fails during shutdown removes the pod from the service before the drain, which prevents new requests. Set the grace period above the longest request or job, and remember that a `preStop` sleep is a common way to wait for the load balancer to update.

## 131: How do you size and autoscale Python workers using queue depth?

Measure the average job duration and the arrival rate, then calculate the workers needed to keep the backlog from growing. Scale on queue length or the age of the oldest message rather than CPU, since CPU stays low when workers wait on I/O. Set a minimum to avoid cold starts and a maximum that the database can handle. Autoscale slowly on scale-down, so a burst does not cause flapping.

## 132: How would you design a Django checkout system for high traffic with payments?

Keep the checkout write path short: validate the cart, reserve stock with a conditional update inside a transaction, and create an order in a pending state with a unique idempotency key from the client. Call the payment provider with its idempotency key, and handle the result through a webhook that verifies the signature and updates the order once. Use a queue for emails, fulfillment and analytics. Monitor failed payments and reconcile orders with the provider daily.

## 133: How does the transactional outbox pattern work in Django?

Write the business change and an outbox row in the same database transaction, so either both are saved or neither is. A separate relay process reads unsent outbox rows, publishes them to the broker or the next service, and marks them sent. The relay can retry safely because consumers deduplicate by event ID. In Django, use a model for the outbox, `transaction.atomic()` around the write, and a management command or Celery beat task as the relay.

```python
from django.db import transaction

def place_order(cart):
    with transaction.atomic():
        order = Order.objects.create(customer=cart.customer, status="pending")
        OutboxEvent.objects.create(
            event_type="order.placed",
            payload={"order_id": order.id},
        )
    return order
```

## 134: How do you use the Django async ORM safely, and what is still missing?

Use async methods for simple reads and writes inside async views, and keep transactions in sync code, because `atomic()` and `select_for_update` need the connection to stay on one thread. Avoid lazy relation access in async code, such as `order.customer` without a prefetch, since it triggers a sync query and raises an error. Check the Django release notes for coverage, since not every ORM method has an async version. For heavy use, keep the ORM in sync views and run them under an ASGI server with enough threads.

## 135: How do FastAPI dependency scopes and yield dependencies behave?

A dependency with `yield` runs setup before the route and teardown after the response is sent, which suits database sessions and file handles. FastAPI caches a dependency per request, so two routes in one request share one session. Recent versions run teardown in a defined order, and exceptions raised inside the route reach the dependency's `except` block. Avoid doing slow work in teardown, since it delays the response close.

## 136: What should you consider when migrating from Pydantic v1 to v2?

Pydantic v2 uses a Rust core and is much faster for validation and serialization, but many APIs changed. `validator` became `field_validator`, `Config` became `model_config`, `.dict()` became `model_dump()`, and `parse_obj` became `model_validate`. Strictness rules and coercion differ in edge cases, so compare outputs on real payloads. Run both versions behind a flag or with a contract test suite before you cut over, and check that FastAPI and other libraries support the version you pick.

## 137: How does Pydantic validate and serialize data, and where does it cost CPU?

Pydantic builds a validator from each model's type hints, and the Rust core runs that validator over the input. Costs come from large nested structures, many small models in lists, custom Python validators, and serializing big responses with `model_dump` in Python mode. Use `TypeAdapter` for repeated checks on plain types, avoid per-field Python callbacks in hot paths, and benchmark your response models, since response validation runs on every request.

## 138: How do you build a retrying, rate-limited outbound HTTP client in Python?

Create one `httpx.AsyncClient` per process with a connection limit and explicit timeouts, and reuse it across requests. Retry only idempotent methods, or send an idempotency key for others, and use exponential backoff with jitter for 429 and 5xx responses. Respect `Retry-After` headers. Add a circuit breaker so a failing dependency stops receiving calls for a cool-down period. Count and log retries, since they can multiply load during an outage.

## 139: How do you run migrations on large tables without locking the app?

Avoid operations that rewrite the table or hold an exclusive lock for long periods. On PostgreSQL, create indexes with `CREATE INDEX CONCURRENTLY`, which Django supports through `AddIndexConcurrently` in a migration with `atomic = False`. Add columns as nullable, backfill in small batches, then add constraints with `NOT VALID` followed by `VALIDATE`. Set a `lock_timeout` so a migration fails fast rather than queueing behind traffic and blocking everything.

## 140: How do you choose between REST, gRPC and WebSockets for internal Python services?

REST over HTTP/JSON is the default for public and cross-team APIs because it is easy to debug and cache. gRPC with protobuf suits internal calls with many requests, strict contracts and streaming, and Python support is good through `grpcio`. WebSockets suit server-to-client push or two-way messages. Pick the simplest option that meets the latency, contract and client needs, and avoid mixing all three in one small service.

## 141: How would you design a real-time dashboard that streams updates?

Decide the direction first. For server-to-browser updates only, server-sent events are simple, work over HTTP, and reconnect automatically. For two-way interaction, use WebSockets with Django Channels or FastAPI. Publish events from the background workers to a broker or Redis pub/sub, and have the web processes fan them out to connected clients. Send sequence numbers so a reconnecting client can ask for missed updates, and limit the number of open connections per user.

## 142: How do you handle clock skew, time zones and scheduling bugs in distributed Python systems?

Store timestamps in UTC with time zone awareness, and use `timezone.now()` in Django, which returns an aware value when `USE_TZ` is on. Do not compare timestamps from different machines as if the clocks agree, since skew can reorder events. Use database-generated timestamps or monotonic sequence numbers for ordering. For scheduled jobs, store the intended run time and handle daylight saving transitions explicitly.

## 143: How do you test concurrency-sensitive code in Python web apps?

Write tests that run many requests at once against a real database, not only unit tests with mocks. Use `pytest-asyncio` or `httpx.AsyncClient` with the ASGI app for async tests, and a thread pool or multiple clients for races. Assert on final database state, such as stock never going negative, and run tests repeatedly in CI. For specific interleavings, use explicit locks or barriers in the test to force the order.

## 144: How do you run a feature-flagged canary rollout for a Python service?

Ship the code dark behind a flag that can be set per user, tenant or percentage. Roll the change to a small slice of traffic, compare error rate and latency with the control group, and widen the slice if the numbers hold. Keep the flag evaluation cheap and cached, and make sure old and new code paths both work during the rollout. Define rollback as turning off the flag, and remove the flag after the rollout completes.

## 145: How do you move a CPU hotspot out of a Python monolith?

Measure first, and confirm that the hot function is the real cost. Options include a faster library that uses native code, NumPy or Polars for vector work, Cython or a Rust extension through PyO3 for tight loops, or a separate service in Go or Rust behind an API. Keep the interface narrow and version it, and make the call from Python with a timeout and a fallback. Compare the total cost, including the operations of a new service, against the gain.

## 146: Scenario: the API p99 latency spikes after a deploy. How do you investigate?

First compare the time of the spike with the deploy and check whether it is one endpoint or all of them. Look at traces and query counts for the slow endpoint, since a new ORM query or a missing `prefetch_related` is a common cause. Check worker metrics for event loop lag, a change in worker count, and memory use that could trigger restarts. If the cause is clear and the risk is high, roll back first, then fix the root cause on a branch and load test it before the next release.

## 147: Scenario: a FastAPI service's memory grows steadily under load. How do you diagnose it?

Confirm the growth per worker with RSS over time, and check that it returns to a baseline after traffic drops. Take heap snapshots with `tracemalloc` on a staging instance under similar load, and compare snapshots to find the allocating line. Common causes are caches without size limits, global lists that collect request data, unclosed clients or sessions, and background tasks that hold references. Set cache limits and TTLs, and use worker recycling only as a temporary guard.

## 148: Scenario: a Celery queue backlog grows at peak time. How do you respond?

First check whether the workers are running, healthy and consuming from the right queue, then check their error rate and job duration. If the backlog is real, add workers or raise concurrency for the queue, provided the database and external APIs can take the extra load. Prioritize by splitting queues, so urgent jobs do not wait behind bulk jobs. Afterward, fix the cause, such as slow tasks, a dependency that rate limits, or retries that multiply work, and add an alert on queue age.

## 149: Scenario: design a multi-region read path for a Django SaaS with data residency rules.

Keep each tenant's primary data in its home region, and route that tenant's requests there by the subdomain or a region-aware DNS record. Use read replicas within the region for scale, and keep caches and logs in the same region to meet residency rules. Replicate only the data that the rules allow to leave the region, such as aggregated metrics. Avoid cross-region calls in the request path, and build a tested process for moving a tenant between regions.

## 150: Scenario review: what would you change in a Python system design to handle ten times the traffic?

Start by measuring where the current limit is, since adding machines helps only when the bottleneck is the app itself. Make the app stateless, move sessions and caches to shared stores, and add connection poolers so the database sees far fewer connections. Shift heavy or slow work to queues, add read replicas and caching for hot reads, and set rate limits and backpressure at the edge. Then load test each change, and set alerts and capacity plans so growth does not outpace the database.
