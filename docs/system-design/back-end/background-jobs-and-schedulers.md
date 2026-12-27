# System Design with Background Jobs and Schedulers Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It treats background jobs and schedulers as system design topics: why work is moved out of the request path, how queues, workers, retries and schedulers behave under failure, and how to scale them. The practical examples use JavaScript and Node.js with BullMQ 5.x (Redis), pg-boss 10.x (Postgres) and the Temporal TypeScript SDK (`@temporalio/*`), so check the latest major versions before copying code.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: Why would you move work out of an HTTP request into a background job?](#1-why-would-you-move-work-out-of-an-http-request-into-a-background-job)
- [2: What is a job queue, and what are its core parts?](#2-what-is-a-job-queue-and-what-are-its-core-parts)
- [3: What is a worker, and how does it differ from the web server process?](#3-what-is-a-worker-and-how-does-it-differ-from-the-web-server-process)
- [4: What is the difference between a task queue and a message broker?](#4-what-is-the-difference-between-a-task-queue-and-a-message-broker)
- [5: How do producers and consumers stay decoupled in a job queue?](#5-how-do-producers-and-consumers-stay-decoupled-in-a-job-queue)
- [6: Why is at-least-once delivery the usual default for jobs?](#6-why-is-at-least-once-delivery-the-usual-default-for-jobs)
- [7: What is the difference between at-most-once, at-least-once and exactly-once delivery?](#7-what-is-the-difference-between-at-most-once-at-least-once-and-exactly-once-delivery)
- [8: Why should a job payload carry IDs instead of large blobs?](#8-why-should-a-job-payload-carry-ids-instead-of-large-blobs)
- [9: How does worker concurrency differ from running more worker processes?](#9-how-does-worker-concurrency-differ-from-running-more-worker-processes)
- [10: What is a visibility timeout or lock, and why do jobs need one?](#10-what-is-a-visibility-timeout-or-lock-and-why-do-jobs-need-one)
- [11: What happens to a job if the worker crashes mid-execution?](#11-what-happens-to-a-job-if-the-worker-crashes-mid-execution)
- [12: When is it safe to retry a job?](#12-when-is-it-safe-to-retry-a-job)
- [13: What is exponential backoff, and why add jitter?](#13-what-is-exponential-backoff-and-why-add-jitter)
- [14: What is idempotency in the context of a job?](#14-what-is-idempotency-in-the-context-of-a-job)
- [15: What is a dead-letter queue?](#15-what-is-a-dead-letter-queue)
- [16: What is head-of-line blocking in a FIFO job queue?](#16-what-is-head-of-line-blocking-in-a-fifo-job-queue)
- [17: What is a delayed job?](#17-what-is-a-delayed-job)
- [18: What is a repeatable or recurring job?](#18-what-is-a-repeatable-or-recurring-job)
- [19: What goes wrong when cron runs on every server in a fleet?](#19-what-goes-wrong-when-cron-runs-on-every-server-in-a-fleet)
- [20: What is leader election, and why does a scheduler need it?](#20-what-is-leader-election-and-why-does-a-scheduler-need-it)
- [21: What is a durable workflow engine, and how does it differ from a plain job queue?](#21-what-is-a-durable-workflow-engine-and-how-does-it-differ-from-a-plain-job-queue)
- [22: What is a checkpoint in a long-running job?](#22-what-is-a-checkpoint-in-a-long-running-job)
- [23: What is graceful shutdown for a worker?](#23-what-is-graceful-shutdown-for-a-worker)
- [24: Which metrics matter most for a job queue?](#24-which-metrics-matter-most-for-a-job-queue)
- [25: What is job latency compared with processing time?](#25-what-is-job-latency-compared-with-processing-time)
- [26: What is a backlog, and how do you tell a healthy one from a growing one?](#26-what-is-a-backlog-and-how-do-you-tell-a-healthy-one-from-a-growing-one)
- [27: What does durable mean for a queue, and what happens to queued jobs when the broker restarts?](#27-what-does-durable-mean-for-a-queue-and-what-happens-to-queued-jobs-when-the-broker-restarts)
- [28: What is a rate-limited job?](#28-what-is-a-rate-limited-job)
- [29: Why can one busy customer slow down everyone else's jobs?](#29-why-can-one-busy-customer-slow-down-everyone-elses-jobs)
- [30: How does a caller learn that an enqueued job has finished?](#30-how-does-a-caller-learn-that-an-enqueued-job-has-finished)
- [31: What is fan-out in job processing?](#31-what-is-fan-out-in-job-processing)
- [32: What is batching or chunking of jobs, and why use it?](#32-what-is-batching-or-chunking-of-jobs-and-why-use-it)
- [33: What is backpressure in a job system?](#33-what-is-backpressure-in-a-job-system)
- [34: What is the difference between a scheduler and a queue?](#34-what-is-the-difference-between-a-scheduler-and-a-queue)
- [35: What is a poison message?](#35-what-is-a-poison-message)
- [36: What does it mean for a job handler to be deterministic, and why does it matter?](#36-what-does-it-mean-for-a-job-handler-to-be-deterministic-and-why-does-it-matter)
- [37: What is the transactional outbox pattern?](#37-what-is-the-transactional-outbox-pattern)
- [38: How do you run a job only after a database transaction commits?](#38-how-do-you-run-a-job-only-after-a-database-transaction-commits)
- [39: Why set a job timeout?](#39-why-set-a-job-timeout)
- [40: What states does a job move through over its life?](#40-what-states-does-a-job-move-through-over-its-life)
- [41: How do you cancel a job that is already running?](#41-how-do-you-cancel-a-job-that-is-already-running)
- [42: Why should you choose job IDs deliberately?](#42-why-should-you-choose-job-ids-deliberately)
- [43: How do you handle long work in an API with 202 Accepted and polling?](#43-how-do-you-handle-long-work-in-an-api-with-202-accepted-and-polling)
- [44: What is the problem with many scheduled jobs all firing at the same second?](#44-what-is-the-problem-with-many-scheduled-jobs-all-firing-at-the-same-second)
- [45: What is a job retention policy?](#45-what-is-a-job-retention-policy)
- [46: What is the difference between a job and an attempt?](#46-what-is-the-difference-between-a-job-and-an-attempt)
- [47: What is the event loop, and why does it matter for worker jobs?](#47-what-is-the-event-loop-and-why-does-it-matter-for-worker-jobs)
- [48: What is a sandboxed processor, and when do you use one?](#48-what-is-a-sandboxed-processor-and-when-do-you-use-one)
- [49: How is queue-based load leveling different from autoscaling?](#49-how-is-queue-based-load-leveling-different-from-autoscaling)
- [50: How do you test background jobs?](#50-how-do-you-test-background-jobs)

### Moderate Questions (51-100)

- [51: How do you choose between BullMQ and pg-boss for a Node.js app?](#51-how-do-you-choose-between-bullmq-and-pg-boss-for-a-nodejs-app)
- [52: How do you set up a basic BullMQ queue, worker and job in Node.js?](#52-how-do-you-set-up-a-basic-bullmq-queue-worker-and-job-in-nodejs)
- [53: How does BullMQ use Redis to store and move jobs?](#53-how-does-bullmq-use-redis-to-store-and-move-jobs)
- [54: How do you configure retries with exponential backoff in BullMQ?](#54-how-do-you-configure-retries-with-exponential-backoff-in-bullmq)
- [55: How do you pass a custom backoff strategy to BullMQ?](#55-how-do-you-pass-a-custom-backoff-strategy-to-bullmq)
- [56: How do you run a recurring job in BullMQ with a job scheduler?](#56-how-do-you-run-a-recurring-job-in-bullmq-with-a-job-scheduler)
- [57: How does pg-boss use Postgres to queue jobs, and what role does SKIP LOCKED play?](#57-how-does-pg-boss-use-postgres-to-queue-jobs-and-what-role-does-skip-locked-play)
- [58: How do you schedule cron jobs with pg-boss?](#58-how-do-you-schedule-cron-jobs-with-pg-boss)
- [59: How do you make a job idempotent with a database unique constraint?](#59-how-do-you-make-a-job-idempotent-with-a-database-unique-constraint)
- [60: How do you handle a dead-letter queue in BullMQ or pg-boss?](#60-how-do-you-handle-a-dead-letter-queue-in-bullmq-or-pg-boss)
- [61: How do you set job priorities, and what are the trade-offs?](#61-how-do-you-set-job-priorities-and-what-are-the-trade-offs)
- [62: How do you implement per-tenant fairness with a shared queue?](#62-how-do-you-implement-per-tenant-fairness-with-a-shared-queue)
- [63: How do you use BullMQ's built-in limiter option?](#63-how-do-you-use-bullmqs-built-in-limiter-option)
- [64: How does BullMQ detect stalled jobs?](#64-how-does-bullmq-detect-stalled-jobs)
- [65: How do you design a retry policy that separates transient and permanent errors?](#65-how-do-you-design-a-retry-policy-that-separates-transient-and-permanent-errors)
- [66: How do you handle a third-party API that returns 429 with Retry-After?](#66-how-do-you-handle-a-third-party-api-that-returns-429-with-retry-after)
- [67: How do you write a Temporal workflow with activities and retries in Node.js?](#67-how-do-you-write-a-temporal-workflow-with-activities-and-retries-in-nodejs)
- [68: What are the determinism rules in Temporal workflows?](#68-what-are-the-determinism-rules-in-temporal-workflows)
- [69: How do you send a signal to a running Temporal workflow?](#69-how-do-you-send-a-signal-to-a-running-temporal-workflow)
- [70: How do you use Inngest step functions for durable steps?](#70-how-do-you-use-inngest-step-functions-for-durable-steps)
- [71: How do you model a saga with compensation in a durable workflow?](#71-how-do-you-model-a-saga-with-compensation-in-a-durable-workflow)
- [72: How do AWS Step Functions handle state and retries?](#72-how-do-aws-step-functions-handle-state-and-retries)
- [73: How would you decide whether a feature needs a durable workflow engine at all?](#73-how-would-you-decide-whether-a-feature-needs-a-durable-workflow-engine-at-all)
- [74: How do you break a long job into checkpointed chunks?](#74-how-do-you-break-a-long-job-into-checkpointed-chunks)
- [75: How do you run a cron job on several app instances so only one executes it?](#75-how-do-you-run-a-cron-job-on-several-app-instances-so-only-one-executes-it)
- [76: How do you implement leader election with Postgres advisory locks?](#76-how-do-you-implement-leader-election-with-postgres-advisory-locks)
- [77: How do you implement leader election with Redis, and what are the Redlock concerns?](#77-how-do-you-implement-leader-election-with-redis-and-what-are-the-redlock-concerns)
- [78: How do you implement graceful shutdown for a BullMQ worker in Kubernetes?](#78-how-do-you-implement-graceful-shutdown-for-a-bullmq-worker-in-kubernetes)
- [79: How do you handle SIGTERM in a pg-boss worker?](#79-how-do-you-handle-sigterm-in-a-pg-boss-worker)
- [80: How do you monitor queues with a dashboard, and what do you watch?](#80-how-do-you-monitor-queues-with-a-dashboard-and-what-do-you-watch)
- [81: How do you alert on a stuck queue?](#81-how-do-you-alert-on-a-stuck-queue)
- [82: How do you trace a request through the job it spawned?](#82-how-do-you-trace-a-request-through-the-job-it-spawned)
- [83: Why should workers run in separate processes or containers from the web app?](#83-why-should-workers-run-in-separate-processes-or-containers-from-the-web-app)
- [84: How do you scale workers with KEDA based on queue length?](#84-how-do-you-scale-workers-with-keda-based-on-queue-length)
- [85: How do you autoscale workers when the queue lives in Postgres?](#85-how-do-you-autoscale-workers-when-the-queue-lives-in-postgres)
- [86: How do you size concurrency for a worker pool?](#86-how-do-you-size-concurrency-for-a-worker-pool)
- [87: How do you process a bulk import without loading the whole file into memory?](#87-how-do-you-process-a-bulk-import-without-loading-the-whole-file-into-memory)
- [88: How do you store job results or large outputs?](#88-how-do-you-store-job-results-or-large-outputs)
- [89: How do you report job progress to the UI?](#89-how-do-you-report-job-progress-to-the-ui)
- [90: How do you run a job once a day in a specific time zone?](#90-how-do-you-run-a-job-once-a-day-in-a-specific-time-zone)
- [91: How do you handle changes in job payload shape during a deploy?](#91-how-do-you-handle-changes-in-job-payload-shape-during-a-deploy)
- [92: How do you debug a job that fails only in production?](#92-how-do-you-debug-a-job-that-fails-only-in-production)
- [93: How do you handle parent and child jobs?](#93-how-do-you-handle-parent-and-child-jobs)
- [94: How do you cancel a delayed or waiting job in BullMQ?](#94-how-do-you-cancel-a-delayed-or-waiting-job-in-bullmq)
- [95: How do you prevent duplicate jobs when a client retries an API call?](#95-how-do-you-prevent-duplicate-jobs-when-a-client-retries-an-api-call)
- [96: How do you handle clock skew with delayed jobs?](#96-how-do-you-handle-clock-skew-with-delayed-jobs)
- [97: Should you use one queue per job type or one shared queue?](#97-should-you-use-one-queue-per-job-type-or-one-shared-queue)
- [98: How do you handle Redis memory pressure from a growing queue?](#98-how-do-you-handle-redis-memory-pressure-from-a-growing-queue)
- [99: How do you send a webhook to a customer with retries?](#99-how-do-you-send-a-webhook-to-a-customer-with-retries)
- [100: How do you test a retry and backoff policy without waiting in real time?](#100-how-do-you-test-a-retry-and-backoff-policy-without-waiting-in-real-time)

### Advanced Questions (101-150)

- [101: Design a system that sends millions of emails per day.](#101-design-a-system-that-sends-millions-of-emails-per-day)
- [102: Design a video transcoding pipeline with background workers.](#102-design-a-video-transcoding-pipeline-with-background-workers)
- [103: Design a report generation system for large exports.](#103-design-a-report-generation-system-for-large-exports)
- [104: How do you get exactly-once effects from at-least-once delivery?](#104-how-do-you-get-exactly-once-effects-from-at-least-once-delivery)
- [105: How does the outbox pattern combine with a job queue for reliability?](#105-how-does-the-outbox-pattern-combine-with-a-job-queue-for-reliability)
- [106: How do you design a multi-tenant job system with noisy-neighbor protection?](#106-how-do-you-design-a-multi-tenant-job-system-with-noisy-neighbor-protection)
- [107: How do you design priority queues that avoid starvation?](#107-how-do-you-design-priority-queues-that-avoid-starvation)
- [108: What are the failure modes of a Redis-backed queue, and how do you mitigate them?](#108-what-are-the-failure-modes-of-a-redis-backed-queue-and-how-do-you-mitigate-them)
- [109: How far does Postgres-backed queuing scale, and where does it break down?](#109-how-far-does-postgres-backed-queuing-scale-and-where-does-it-break-down)
- [110: How do you replay a dead-letter queue safely?](#110-how-do-you-replay-a-dead-letter-queue-safely)
- [111: How do you design a scheduler so each tick fires once across regions?](#111-how-do-you-design-a-scheduler-so-each-tick-fires-once-across-regions)
- [112: How do you handle clock drift and time zones in distributed cron?](#112-how-do-you-handle-clock-drift-and-time-zones-in-distributed-cron)
- [113: How does Temporal persist workflow history and replay it?](#113-how-does-temporal-persist-workflow-history-and-replay-it)
- [114: How do you version workflow code that has running executions?](#114-how-do-you-version-workflow-code-that-has-running-executions)
- [115: How do you handle payloads that are too big for workflow history?](#115-how-do-you-handle-payloads-that-are-too-big-for-workflow-history)
- [116: How do you keep a job system running when the database connection pool is exhausted?](#116-how-do-you-keep-a-job-system-running-when-the-database-connection-pool-is-exhausted)
- [117: How do you design a circuit breaker around job handlers?](#117-how-do-you-design-a-circuit-breaker-around-job-handlers)
- [118: How do you control who can enqueue jobs and read queue data in a shared Redis?](#118-how-do-you-control-who-can-enqueue-jobs-and-read-queue-data-in-a-shared-redis)
- [119: What security risks come with deserializing job payloads, and how do you prevent them?](#119-what-security-risks-come-with-deserializing-job-payloads-and-how-do-you-prevent-them)
- [120: How do you isolate queues that carry data from different security zones?](#120-how-do-you-isolate-queues-that-carry-data-from-different-security-zones)
- [121: How do you give workers secrets without putting them in payloads?](#121-how-do-you-give-workers-secrets-without-putting-them-in-payloads)
- [122: How do you set retention and deletion rules for job data that contains personal data?](#122-how-do-you-set-retention-and-deletion-rules-for-job-data-that-contains-personal-data)
- [123: How do you deploy safely when jobs are in flight?](#123-how-do-you-deploy-safely-when-jobs-are-in-flight)
- [124: How do you handle a poison message that crashes the whole worker process?](#124-how-do-you-handle-a-poison-message-that-crashes-the-whole-worker-process)
- [125: How do you keep the event loop unblocked in a Node.js worker processing large payloads?](#125-how-do-you-keep-the-event-loop-unblocked-in-a-nodejs-worker-processing-large-payloads)
- [126: How do you design multi-region failover for a job system?](#126-how-do-you-design-multi-region-failover-for-a-job-system)
- [127: How do you estimate capacity with throughput, Little's law and cost?](#127-how-do-you-estimate-capacity-with-throughput-littles-law-and-cost)
- [128: How do you prevent a retry storm after a dependency outage?](#128-how-do-you-prevent-a-retry-storm-after-a-dependency-outage)
- [129: How do you design a rate limiter shared across many workers?](#129-how-do-you-design-a-rate-limiter-shared-across-many-workers)
- [130: How do you guarantee ordering per entity in a parallel queue?](#130-how-do-you-guarantee-ordering-per-entity-in-a-parallel-queue)
- [131: How do you handle a job that waits days for human approval?](#131-how-do-you-handle-a-job-that-waits-days-for-human-approval)
- [132: How does KEDA scale to zero, and what does it cost in latency?](#132-how-does-keda-scale-to-zero-and-what-does-it-cost-in-latency)
- [133: How do you measure end-to-end SLOs for background work?](#133-how-do-you-measure-end-to-end-slos-for-background-work)
- [134: How do you reconcile job state with the source of truth after a partial failure?](#134-how-do-you-reconcile-job-state-with-the-source-of-truth-after-a-partial-failure)
- [135: How do you keep a job system running through a Redis or Postgres failover?](#135-how-do-you-keep-a-job-system-running-through-a-redis-or-postgres-failover)
- [136: How do you handle jobs that outlive lock or visibility timeouts?](#136-how-do-you-handle-jobs-that-outlive-lock-or-visibility-timeouts)
- [137: Should workers be push-based or pull-based?](#137-should-workers-be-push-based-or-pull-based)
- [138: How do you run a backfill job safely in production?](#138-how-do-you-run-a-backfill-job-safely-in-production)
- [139: How do you design a scheduler for millions of user-defined schedules?](#139-how-do-you-design-a-scheduler-for-millions-of-user-defined-schedules)
- [140: How do you run a job system on spot instances cost-efficiently?](#140-how-do-you-run-a-job-system-on-spot-instances-cost-efficiently)
- [141: Scenario: a nightly report takes six hours and overlaps with itself. What do you do?](#141-scenario-a-nightly-report-takes-six-hours-and-overlaps-with-itself-what-do-you-do)
- [142: Scenario: the queue backlog grows after a deploy. How do you diagnose it?](#142-scenario-the-queue-backlog-grows-after-a-deploy-how-do-you-diagnose-it)
- [143: Scenario: a payment webhook job charged a customer twice. What went wrong and how do you fix it?](#143-scenario-a-payment-webhook-job-charged-a-customer-twice-what-went-wrong-and-how-do-you-fix-it)
- [144: Scenario: a Temporal workflow is stuck. How do you investigate?](#144-scenario-a-temporal-workflow-is-stuck-how-do-you-investigate)
- [145: Scenario: a transcoding job wrote the output to storage but the database says failed. How do you reconcile?](#145-scenario-a-transcoding-job-wrote-the-output-to-storage-but-the-database-says-failed-how-do-you-reconcile)
- [146: Scenario: a daily billing run must finish in a fixed window, but a region outage delays it. How do you design the recovery?](#146-scenario-a-daily-billing-run-must-finish-in-a-fixed-window-but-a-region-outage-delays-it-how-do-you-design-the-recovery)
- [147: Scenario: migrate a cron on one server to a distributed scheduler with no missed runs. What is the plan?](#147-scenario-migrate-a-cron-on-one-server-to-a-distributed-scheduler-with-no-missed-runs-what-is-the-plan)
- [148: Scenario: workers are at 100 percent CPU but the queue is short. What is happening?](#148-scenario-workers-are-at-100-percent-cpu-but-the-queue-is-short-what-is-happening)
- [149: Scenario: tenant A floods the queue and tenant B waits hours. How do you fix it?](#149-scenario-tenant-a-floods-the-queue-and-tenant-b-waits-hours-how-do-you-fix-it)
- [150: Design a job system for an e-commerce platform that handles order emails, invoices and inventory sync.](#150-design-a-job-system-for-an-e-commerce-platform-that-handles-order-emails-invoices-and-inventory-sync)

---

# Easy Questions (1-50)

## 1: Why would you move work out of an HTTP request into a background job?

An HTTP request should finish quickly, because the client, load balancer and proxies all have timeouts, and a slow request ties up a web worker. Work such as sending email, resizing images or calling a slow third party can take seconds or minutes and may fail for reasons the user does not need to wait for. A background job lets the API accept the request, store the intent, return a response fast, and let separate workers do the slow part with their own retries and capacity.

## 2: What is a job queue, and what are its core parts?

A job queue is a store that holds units of work until a worker takes them. The core parts are the producer that enqueues a job, the queue or broker that holds it, the worker that consumes and runs it, and the job record that carries the payload, attempt count, status and result. Most systems also add a scheduler for delayed or recurring jobs and a dead-letter store for jobs that keep failing.

## 3: What is a worker, and how does it differ from the web server process?

A worker is a process that pulls jobs from a queue and runs their handlers. It usually has no public port and does not serve HTTP. Workers are often deployed as a separate service or container so they can be scaled, restarted and given more memory or CPU independently of the API. A failure or deploy of a worker should not drop user requests.

## 4: What is the difference between a task queue and a message broker?

A task queue is built around one job being handled by one worker, with ack, retry and status tracking per job. A message broker, such as Kafka or RabbitMQ topics, is built around streams of events that many consumer groups can read at their own pace. A broker can carry tasks, but it does not give each job a state machine by default, so teams usually add that layer themselves. BullMQ and pg-boss are task queues.

## 5: How do producers and consumers stay decoupled in a job queue?

The producer only needs to know the queue name and the payload shape. It does not know how many workers exist, which code version runs the job, or when it runs. This lets you add workers, change handler code or pause processing without touching the API. The contract that matters is the payload, so keep it small, versioned and stable.

## 6: Why is at-least-once delivery the usual default for jobs?

Systems cannot easily know whether a worker finished the side effect and then crashed before it could acknowledge the job. To avoid losing work, the queue redelivers any job that was not acknowledged in time. That means a job can run twice, so handlers must be idempotent. At-least-once plus idempotent handlers is the practical way to get correct results.

## 7: What is the difference between at-most-once, at-least-once and exactly-once delivery?

At-most-once acknowledges before running, so a crash loses the job. At-least-once acknowledges after running, so a crash can cause a repeat. Exactly-once delivery of a job is not achievable across a network with a crash in the middle. What teams can achieve is exactly-once effects: at-least-once delivery combined with an idempotency key or a transactional write, so the visible result happens once.

## 8: Why should a job payload carry IDs instead of large blobs?

Queue storage is not designed for big data. Redis keeps everything in memory, and large payloads slow every queue operation and inflate backups. A job that carries an order ID or a file key can load the current state when it runs, which also avoids acting on stale data. Store the big object in object storage or the database and pass a reference.

## 9: How does worker concurrency differ from running more worker processes?

Concurrency is the number of jobs a single worker process runs at the same time, set by an option such as `concurrency` in BullMQ. Adding processes adds capacity across machines and also isolates crashes. Concurrency works well for I/O-bound jobs, such as calling APIs, because the event loop waits on sockets. CPU-bound jobs need more processes or a sandboxed processor, because one busy handler blocks the others in the same process.

```js
const { Worker } = require("bullmq");

const worker = new Worker("emails", async (job) => sendEmail(job.data), {
  connection: { host: "localhost", port: 6379 },
  concurrency: 20,
});
```

## 10: What is a visibility timeout or lock, and why do jobs need one?

When a worker takes a job, the queue must hide it from other workers, or two workers would run it at once. The queue gives the job a lock or visibility timeout. If the worker does not finish or renew the lock in time, the job becomes available again. This is the mechanism that turns a crashed worker into a retry, and it is also why long jobs must renew their lock.

## 11: What happens to a job if the worker crashes mid-execution?

The job stays locked until the lock expires, and then the queue makes it available again, possibly to another worker. The attempt counter goes up, so you can see the crash in the job history. The side effects that already happened are not rolled back, which is why the handler needs to be idempotent or resume from a checkpoint.

## 12: When is it safe to retry a job?

A retry is safe when running the handler again produces the same final state, or when the side effects are guarded by an idempotency key. Errors that are transient, such as a timeout, a 503 or a deadlock, are good retry candidates. Errors that are permanent, such as a validation failure or a 404 for a deleted record, should fail fast, because retrying them only wastes capacity.

## 13: What is exponential backoff, and why add jitter?

Exponential backoff waits longer after each failed attempt, for example 1 second, then 2, then 4, and so on, so a struggling dependency gets room to recover. Jitter adds a random amount to each delay. Without jitter, every job that failed at the same moment retries at the same moment, which creates a thundering herd that knocks the dependency down again.

## 14: What is idempotency in the context of a job?

An operation is idempotent when running it several times has the same effect as running it once. For jobs, this means that a retry or duplicate delivery does not send a second email, charge a second time or insert a second row. Common techniques are an idempotency key stored with a unique constraint, a check of the current state before acting, and using the provider's idempotency header when it has one.

## 15: What is a dead-letter queue?

A dead-letter queue, or DLQ, holds jobs that failed after all retry attempts. Instead of looping forever or silently disappearing, the failed job is moved aside with its payload, error and attempt history. Engineers can inspect it, fix the bug or data, and replay the jobs. A DLQ turns unknown failures into a visible backlog that someone owns.

## 16: What is head-of-line blocking in a FIFO job queue?

In a strict first-in, first-out queue, one slow or stuck job at the front can delay every job behind it when there is limited concurrency. A common example is a single large report sitting in front of many small password reset emails. The fix is to separate job types into different queues, add priorities, or limit how many slow jobs run at once.

## 17: What is a delayed job?

A delayed job is enqueued now but should not run until a set time. The queue holds it in a delayed state and promotes it to waiting once the time arrives. Typical uses are reminders, trial expiry checks and retry windows. Delayed jobs are not exact timers: they run at or after the time, subject to the worker being free and the scheduler's polling interval.

## 18: What is a repeatable or recurring job?

A recurring job runs again and again on a schedule, such as every five minutes or every day at 02:00. The queue or a scheduler component creates the next run after each one, or fires them from a stored rule. Recurring jobs need a stable identity, so that restarting the app does not create a second copy of the same schedule.

## 19: What goes wrong when cron runs on every server in a fleet?

If each application instance has a cron entry, a job runs once per instance. A nightly invoice run on ten servers charges customers ten times. Even with one designated server, that server becomes a single point of failure and can miss runs during a deploy. The usual fix is a scheduler that stores schedules centrally and enqueues each tick once, with a lock or leader so that only one instance acts.

## 20: What is leader election, and why does a scheduler need it?

Leader election picks one process among several to perform a task, and it must pick a new one if the leader dies. A scheduler uses it so that only the leader enqueues cron ticks. Without it, every instance fires the same tick. The leader holds a lease that expires if it stops renewing it, which lets another instance take over.

## 21: What is a durable workflow engine, and how does it differ from a plain job queue?

A job queue runs one handler per job and retries that handler from the start. A durable workflow engine, such as Temporal, AWS Step Functions or Inngest, records each step of a multi-step process, including its results and timers, so a crash resumes at the last completed step. Workflows can wait for days or for human input. The trade-off is more concepts, more infrastructure, and more rules in the code.

## 22: What is a checkpoint in a long-running job?

A checkpoint is a saved point of progress, such as the last processed row ID or the last completed chunk. When a job restarts, it reads the checkpoint and continues from there rather than from the beginning. Checkpoints must be saved in the same transaction or after the work they describe, or a crash between the two causes skipped or repeated items.

## 23: What is graceful shutdown for a worker?

When a worker gets a termination signal, such as SIGTERM from Kubernetes, it should stop taking new jobs, let active jobs finish within a time limit, release or report anything it cannot finish, and then exit. If it exits immediately, active jobs wait for their locks to expire, which delays them and may run side effects twice. Most queue libraries provide a close method for this.

## 24: Which metrics matter most for a job queue?

Track queue depth (waiting jobs), oldest job age, processing time per job type, failure rate, retry count, DLQ size and worker count. Depth alone can be misleading, because a short queue of very slow jobs can be worse than a long queue of fast ones. Age of the oldest waiting job tells you how late the system is, which is what users feel.

## 25: What is job latency compared with processing time?

Processing time is how long the handler runs. Queue latency, or wait time, is the time between enqueue and start. A system can have fast handlers and still be slow to users if the queue is backed up. When an alert fires on latency, check whether the problem is too few workers, a slow dependency that makes each job longer, or a stuck job that holds a slot.

## 26: What is a backlog, and how do you tell a healthy one from a growing one?

A backlog is the number of jobs waiting to run. A short backlog that drains between bursts is healthy. A backlog that keeps rising across a whole day means arrivals exceed capacity, and the wait time grows with it. Look at the trend and the age of the oldest job, not only the current count, because a constant backlog of two hours may be exactly what the business accepts.

## 27: What does durable mean for a queue, and what happens to queued jobs when the broker restarts?

A durable queue writes jobs to disk or to a replicated store before acknowledging the enqueue, so a restart keeps them. Postgres-backed queues get this from the database. Redis is durable only if you configure persistence, such as AOF with an appropriate fsync policy, and even then a failover can lose the last few writes. Know your broker's loss window before you promise users that a job will run.

## 28: What is a rate-limited job?

A rate-limited job is one whose execution must respect a limit on how often something happens, usually because a third-party API allows a fixed number of calls per minute. The queue or worker holds back jobs that would exceed the limit instead of sending them and getting 429 errors. Rate limiting is a property of the queue or the worker, not of the individual job.

## 29: Why can one busy customer slow down everyone else's jobs?

In a shared FIFO queue, a tenant that enqueues 500,000 jobs fills the front of the line, and small jobs from other tenants wait behind them. The system is not broken, but it is unfair. Fixing this needs per-tenant limits, separate queues for large tenants, or a scheduler that rotates between tenants when it picks the next job.

## 30: How does a caller learn that an enqueued job has finished?

The caller usually does not wait. Common patterns are polling a status endpoint that reads the job record, a webhook or push notification sent by the worker when it finishes, or a server-sent event or WebSocket update. The worker should write its result to the database before it marks the job complete, so the status endpoint never reports done for missing data.

## 31: What is fan-out in job processing?

Fan-out is when one job creates many child jobs, such as one "send newsletter" job that enqueues a job per subscriber. It spreads the work across workers, but it can flood the queue and the downstream service. Fan-out jobs should enqueue in bounded batches, use a cursor over the source data, and record how many children were created so the parent can report completion.

## 32: What is batching or chunking of jobs, and why use it?

Batching groups many small items into one job, or processes one job's items in fixed-size chunks. It reduces per-job overhead, such as Redis round trips or database transactions, and makes the provider API calls cheaper. The cost is a larger blast radius on failure, so record progress per chunk and make each chunk idempotent.

## 33: What is backpressure in a job system?

Backpressure is the signal that tells producers or upstream systems to slow down when consumers cannot keep up. A queue with no limits pushes the problem into memory and storage until something fails. Practical backpressure includes a maximum queue size that rejects or sheds new work, a producer that checks depth before enqueueing, and autoscaling so that capacity follows the load.

## 34: What is the difference between a scheduler and a queue?

A queue holds work that should run as soon as capacity is free. A scheduler decides when work should become runnable, based on a time, a cron expression or a rule, and then hands it to a queue. Many systems combine both, but the scheduler is the part that must be exactly-once per tick, while the queue is the part that must be reliable per job.

## 35: What is a poison message?

A poison message is a job whose payload always makes its handler fail, no matter how many times it runs. It burns retries, blocks progress in strict-order queues and can crash workers if the error is not caught. The defenses are a maximum attempt count that moves the job to a dead-letter queue, validation of the payload before the handler runs, and error handling that separates permanent from transient failures.

## 36: What does it mean for a job handler to be deterministic, and why does it matter?

For a plain job, deterministic means the handler's outcome depends only on its input and the stored state, not on hidden randomness or the current time in ways that change on each retry. This matters most in workflow engines, which replay code. For ordinary jobs, the practical point is that a retry should not pick a different recipient or a different amount than the first attempt.

## 37: What is the transactional outbox pattern?

The outbox pattern writes the business change and a row describing the job into the same database transaction. A separate relay reads committed outbox rows and enqueues them, then marks them as sent. This avoids the case where the database commits but the enqueue fails, or the enqueue succeeds but the transaction rolls back. The relay itself is at-least-once, so consumers still need idempotency.

## 38: How do you run a job only after a database transaction commits?

Enqueuing inside the transaction is risky, because the worker may pick up the job before the commit and find no row, or the transaction may roll back and the job still runs. Enqueue after the commit returns, or use the outbox pattern so the enqueue is driven by committed data. If you must use the first approach, have the job retry when its data is missing.

## 39: Why set a job timeout?

A handler that calls an API with no timeout can hang forever and hold a worker slot and a lock. A job timeout caps how long one attempt may run, so the job fails and can retry. The timeout should be longer than the normal p99 duration for that job type and shorter than the lock or visibility window that protects it, otherwise the job may run twice.

## 40: What states does a job move through over its life?

Most queues use states similar to waiting, delayed, active, completed and failed. Some add a waiting-children state for parent and child flows. A job moves from waiting to active when a worker takes it, back to waiting or delayed on a retry, and to completed or failed at the end. Knowing these states lets you explain a stuck job, such as one that stays active because its worker died.

## 41: How do you cancel a job that is already running?

Removing a waiting job from the queue is simple. A running job cannot be stopped safely from outside by most libraries, so you set a cancellation flag in storage that the handler checks between steps, or send an abort signal that the handler passes to its I/O calls. The handler then exits at a safe point and records that it was cancelled, rather than leaving half-written data behind.

## 42: Why should you choose job IDs deliberately?

Many queues let you set a custom job ID, and the queue will ignore a second add with the same ID while the first job exists. That is a cheap form of deduplication. A good ID is derived from the business event, such as `invoice-created-8841`, rather than a random value, so that the same event always maps to the same job. Remember that IDs stick around only as long as the job record does.

## 43: How do you handle long work in an API with 202 Accepted and polling?

The API validates the request, enqueues a job, and returns 202 Accepted with a location of a status resource. The client polls that resource or receives a webhook when the job completes. The status resource should show queued, running, succeeded or failed, plus the result URL. This keeps the API responsive and lets the client decide how often to check.

## 44: What is the problem with many scheduled jobs all firing at the same second?

If a thousand users set up a daily job at 09:00, a flood of work arrives at one instant and overloads workers and dependencies. The fix is to spread the start time with a deterministic offset per schedule, for example a hash of the user ID modulo 60 minutes, or to let the scheduler release ticks gradually. Spreading costs little, while a synchronized spike costs a lot.

## 45: What is a job retention policy?

A retention policy decides how long completed and failed job records are kept. Keeping them forever fills Redis or the database and slows queries. Dropping them too early removes the evidence you need for debugging and audits. Usually you keep failed jobs longer than completed ones, cap the count, and move anything you need for compliance into a separate store.

## 46: What is the difference between a job and an attempt?

A job is the unit of work with a stable ID, payload and final outcome. An attempt is one execution of the handler for that job. A job with three attempts ran its handler three times, and each attempt has its own start time, error and duration. Metrics and alerts should count attempts for load and jobs for outcomes, because mixing them hides retry storms.

## 47: What is the event loop, and why does it matter for worker jobs?

Node.js runs JavaScript on one main thread with an event loop that processes callbacks and I/O completions. Async I/O is cheap because the thread is free while waiting. CPU-heavy code, such as image processing or large JSON parsing, holds the thread, so the worker cannot read new jobs, renew locks or answer shutdown signals until it finishes. That is why heavy jobs need a separate process, a worker thread or an external service.

## 48: What is a sandboxed processor, and when do you use one?

A sandboxed processor runs the job handler in a separate child process, so a CPU-heavy or crashing handler cannot block or kill the main worker. BullMQ supports this by pointing the worker at a file path instead of a function. Use it for jobs that run third-party code, parse untrusted files or use a lot of CPU. The cost is process startup time and more memory per slot.

## 49: How is queue-based load leveling different from autoscaling?

Load leveling uses the queue to absorb a spike, so the work is delayed but not dropped, and workers process at a steady rate. Autoscaling adds workers when the backlog grows, so the work finishes sooner. They work together: a queue smooths short bursts, and autoscaling handles sustained growth. Autoscaling alone is slow to react, and load leveling alone lets latency grow without limit.

## 50: How do you test background jobs?

Split the handler into a pure function that takes the payload and dependencies, and test it with fakes for the database and external APIs. Test the wiring with a real queue in an integration test, using a local Redis or Postgres, to confirm that enqueue, retry and completion behave as expected. Add a test that runs the same job twice to prove idempotency, and one that forces a transient error to check the retry path.

# Moderate Questions (51-100)

## 51: How do you choose between BullMQ and pg-boss for a Node.js app?

Choose BullMQ when you already run Redis, need very high job throughput, or want rich features such as flows, rate limiters and a mature dashboard ecosystem. Choose pg-boss when Postgres is already your system of record, job volume is moderate, and you want enqueue to commit in the same transaction as your data. The deciding question is where you want the job to be durable and transactional: in Redis with its persistence settings, or in the database you already back up and monitor.

## 52: How do you set up a basic BullMQ queue, worker and job in Node.js?

Create a `Queue` to add jobs and a `Worker` to process them, both pointing at the same name and Redis connection. Keep the producer and the worker in separate processes in production. Here is a minimal pair:

```js
const { Queue, Worker } = require("bullmq");
const connection = { host: "127.0.0.1", port: 6379 };

const emails = new Queue("emails", { connection });
await emails.add("welcome", { userId: 42 }, { attempts: 5 });

new Worker(
  "emails",
  async (job) => {
    if (job.name === "welcome") await sendWelcome(job.data.userId);
  },
  { connection, concurrency: 10 },
);
```

## 53: How does BullMQ use Redis to store and move jobs?

BullMQ keeps each job as a Redis hash and moves its ID between lists and sorted sets that represent states such as waiting, active, delayed and completed. Workers use blocking commands to wait for work and Lua scripts to change states atomically. The lock is a key with a TTL that the worker renews, so a crashed worker's job becomes stalled and is recovered. Because the state lives in Redis, Redis memory and persistence settings are part of the design.

## 54: How do you configure retries with exponential backoff in BullMQ?

Set `attempts` and a `backoff` object when adding the job or set them as defaults on the queue. The built-in exponential strategy doubles the delay from a base value on each retry:

```js
await queue.add(
  "charge",
  { orderId },
  {
    attempts: 6,
    backoff: { type: "exponential", delay: 2000 },
  },
);
```

This gives retries after about 2, 4, 8, 16 and 32 seconds. Add a cap in your own strategy if you need a maximum delay, because the built-in one has no ceiling.

## 55: How do you pass a custom backoff strategy to BullMQ?

Set the job's backoff type to `custom` and provide a function on the worker's `settings.backoffStrategy`. The function receives the attempt count, the type, the error and the job, and returns the delay in milliseconds. This is where you add jitter and a maximum cap, and where you can return a longer delay for an error that carries a Retry-After value. Keep the function pure so it is easy to test.

## 56: How do you run a recurring job in BullMQ with a job scheduler?

Use `upsertJobScheduler` with a stable scheduler ID, a repeat option and a job template. Recent BullMQ 5.x releases provide this API, and it replaces the older repeatable-job calls. Because the ID is stable, calling it on every deploy updates the schedule instead of adding another one:

```js
await queue.upsertJobScheduler(
  "nightly-report",
  { pattern: "0 2 * * *", tz: "Europe/Berlin" },
  { name: "report", data: { scope: "all" } },
);
```

Check the current docs for your installed version, because the scheduler API has changed between releases.

## 57: How does pg-boss use Postgres to queue jobs, and what role does SKIP LOCKED play?

pg-boss stores jobs in tables in a dedicated schema and workers fetch them with a query that uses `FOR UPDATE SKIP LOCKED`. This lets many workers pick different rows without waiting on each other. A fetched job gets a lease, and if it is not completed before the lease expires, it returns to the queue. Because the job row lives in the same database as your data, you can enqueue inside a transaction.

## 58: How do you schedule cron jobs with pg-boss?

Create the queue, register a worker, and then call `schedule` with a cron expression, the data and an optional time zone. pg-boss stores the schedule and enqueues each tick, so the schedule survives restarts. Here is a minimal example for pg-boss 10.x:

```js
const PgBoss = require("pg-boss");
const boss = new PgBoss(process.env.DATABASE_URL);
await boss.start();
await boss.createQueue("invoice-run");
await boss.work("invoice-run", async ([job]) => runInvoices(job.data));
await boss.schedule(
  "invoice-run",
  "0 3 1 * *",
  { region: "eu" },
  { tz: "UTC" },
);
```

Confirm the option names against the version you install, because the v10 API differs from v9.

## 59: How do you make a job idempotent with a database unique constraint?

Record a key for the side effect in a table with a unique index, inside the same transaction as the effect when the effect is local. For example, insert into a `sent_emails` table with a key of `welcome:42`. If the insert hits the unique constraint, the job exits without sending. For external effects, insert the key first with a status of pending, call the provider with the same key, then mark it sent. This makes retries safe even after a crash in the middle.

## 60: How do you handle a dead-letter queue in BullMQ or pg-boss?

Neither library forces a DLQ, so you build one. In BullMQ, a failed job with no attempts left stays in the failed set, and you can listen to the worker's `failed` event and copy the payload and error into a separate DLQ queue. In pg-boss, you can use a separate queue as the dead letter and route to it in the failure path of the handler. Either way, give the DLQ its own alert, a way to view the payload and a replay script that re-enqueues the original job.

## 61: How do you set job priorities, and what are the trade-offs?

BullMQ lets you add a `priority` number to a job, where a lower value runs first. Priorities help keep urgent jobs, such as password resets, ahead of bulk exports on the same queue. The trade-offs are that high-priority work can starve low-priority jobs under sustained load, and that priority ordering is only within one queue. For strict separation, use separate queues with separate worker pools instead.

## 62: How do you implement per-tenant fairness with a shared queue?

One approach is to add the tenant ID to a per-tenant limiter or group key, and cap how many jobs each tenant can have active at once. Another is to enqueue each tenant's jobs into its own queue and have a small dispatcher pull from them in round-robin order. Both add complexity, so start with separate queues for large tenants and a per-tenant concurrency cap, then measure whether that is enough.

## 63: How do you use BullMQ's built-in limiter option?

Set a `limiter` on the worker with `max` jobs per `duration` in milliseconds. The limit applies across all workers that share the queue, because the counter is in Redis. It is the right tool when a single provider limit applies to the whole queue:

```js
new Worker("sms", handleSms, {
  connection,
  limiter: { max: 100, duration: 1000 },
});
```

For a limit that applies to one tenant or one endpoint, use a separate queue or your own token bucket keyed by that value.

## 64: How does BullMQ detect stalled jobs?

A worker renews each active job's lock on an interval. If a worker dies or blocks its event loop long enough to miss renewals, the lock expires. A periodic check finds active jobs with no lock, moves them back to waiting and counts a stall. The worker options `lockDuration`, `stalledInterval` and `maxStalledCount` control this. Jobs that stall too many times are failed, which protects the queue from a job that always kills its worker.

## 65: How do you design a retry policy that separates transient and permanent errors?

Wrap the handler so that known permanent errors, such as validation failures, not-found responses or business rule violations, throw an error type that the retry logic recognizes and stops on. Known transient errors, such as timeouts, 429s and 5xx responses, are rethrown normally to trigger backoff. Make the classification explicit in one function that tests cover, because a default of retrying everything is the most common cause of wasted capacity.

## 66: How do you handle a third-party API that returns 429 with Retry-After?

Read the `Retry-After` header, convert it to a delay and use it in the backoff strategy so the job waits at least that long. Also let the rate limiter know about the limit so most jobs never receive a 429. Add jitter on top of the server's delay so that every worker does not return at the same second. Cap the total number of attempts so a provider outage does not keep a job alive for days.

## 67: How do you write a Temporal workflow with activities and retries in Node.js?

Put side-effecting code in activities and orchestration logic in a workflow function. Workflows call activities through `proxyActivities`, which sets timeouts and a retry policy that the Temporal server enforces, so you do not write retry loops yourself:

```js
// workflows.js
import { proxyActivities } from "@temporalio/workflow";

const { chargeCard, sendReceipt } = proxyActivities({
  startToCloseTimeout: "30 seconds",
  retry: { initialInterval: "1 second", maximumAttempts: 10 },
});

export async function checkoutWorkflow(orderId) {
  await chargeCard(orderId);
  await sendReceipt(orderId);
}
```

Activities are plain async functions registered on a `Worker` from `@temporalio/worker`.

## 68: What are the determinism rules in Temporal workflows?

Workflow code is replayed from history after a restart, so it must make the same decisions each time. Do not call random number generators, read the wall clock, perform I/O or use non-deterministic iteration directly in workflow code. Use the SDK's `sleep`, `condition` and deterministic helpers, and move anything with side effects into activities. When you change workflow code while executions are running, use the SDK's patching API so old histories still replay correctly.

## 69: How do you send a signal to a running Temporal workflow?

Define a signal in the workflow file with `defineSignal`, register a handler with `setHandler`, and send the signal from a client with the workflow handle. Signals are asynchronous messages that change state without returning a value. Use them for events such as an approval, a cancellation or a new address. The workflow typically waits for them with `condition`, and it should record the signal in its state so queries can read it.

## 70: How do you use Inngest step functions for durable steps?

An Inngest function is triggered by an event and wraps each external effect in `step.run` with a stable name. Inngest stores the result of each completed step, so a retry skips finished steps and runs only the failed one. Waiting is done with `step.sleep` or `step.waitForEvent`, which does not hold a worker while waiting. The step names must stay stable between deploys, because Inngest uses them to match results.

## 71: How do you model a saga with compensation in a durable workflow?

Each forward step that has a side effect gets a matching compensation, such as refund for charge or release for reserve. The workflow records completed steps in order, and on a permanent failure it runs compensations in reverse. Compensations must be idempotent and must handle the case where the forward step's result is unknown. This is clearer in a workflow engine than in a chain of queue jobs, because the engine keeps the progress.

## 72: How do AWS Step Functions handle state and retries?

Step Functions describes a workflow as a state machine in Amazon States Language, usually with Task states that call Lambda or other AWS services. Each Task can have a `Retry` block with `ErrorEquals`, `IntervalSeconds`, `BackoffRate` and `MaxAttempts`, and a `Catch` block that routes to a failure path. The service stores the input and output of each state, so the execution history is the audit log. Standard workflows can run for up to a year, and Express workflows are for high-volume, shorter runs.

## 73: How would you decide whether a feature needs a durable workflow engine at all?

Start with the shape of the process. If it is one handler that finishes in seconds and retries from the start are safe, a queue is enough. If it has several external steps with compensations, waits for people or time, or must survive deploys mid-process, an engine pays off. Count the operational cost too: a new service, new concepts for the team and more code rules. A small feature with one retryable call should not adopt an engine just because it has retries.

## 74: How do you break a long job into checkpointed chunks?

Process the input in fixed-size chunks, and store the last completed key or offset in a progress row after each chunk commits. When the job retries, it reads the checkpoint and starts after it. Each chunk should be idempotent on its own, because the crash can happen between processing and saving progress. Enqueue the next chunk as a new job instead of looping forever, so a deploy can pick up work between chunks.

## 75: How do you run a cron job on several app instances so only one executes it?

Use a central scheduler rather than per-instance cron, or a lock that only one instance can hold at a time. With Postgres, an advisory lock taken at the start of each tick works well. With Redis, a key set with `SET NX PX` and a TTL works, with the caveats covered later. The winner runs the tick, and the others see the lock held and skip. Even with a lock, make the job idempotent for the tick, so a lock failure does not double-charge anyone.

## 76: How do you implement leader election with Postgres advisory locks?

Pick a fixed integer key for the scheduler and try to take a session-level advisory lock on it. The instance that gets the lock is the leader and runs the ticks. The others retry on an interval. The lock is released automatically when the holder's database connection closes, so a crashed leader frees the lock without any cleanup. Keep the lock on a dedicated connection, because a pooled connection can be returned to the pool while still holding the lock.

```js
const { rows } = await leaderClient.query(
  "SELECT pg_try_advisory_lock(hashtext($1)) AS ok",
  ["scheduler"],
);
const isLeader = rows[0].ok;
```

## 77: How do you implement leader election with Redis, and what are the Redlock concerns?

A common pattern is `SET key value NX PX ttl` with a random value, renewed by the holder before it expires, and released with a compare-and-delete script. This is simple and works well when a rare duplicate run is tolerable. Redlock extends the idea across several independent Redis nodes, but it depends on bounded clock drift and pauses such as garbage collection. Martin Kleppmann's critique is a good reference: if a leader pauses past its TTL and another takes over, both can act. Use fencing tokens, or make the protected work idempotent, when correctness matters.

## 78: How do you implement graceful shutdown for a BullMQ worker in Kubernetes?

On SIGTERM, call `worker.close()`, which stops fetching new jobs and waits for active ones to finish. Set `terminationGracePeriodSeconds` on the pod to more than your longest normal job. Stop the readiness probe from passing so no new traffic arrives, if the worker also serves health endpoints. If a job is still running at the deadline, Kubernetes sends SIGKILL, and the job's lock will expire so another worker can retry it. Make sure the handler is idempotent, because it may run partly twice.

```js
const shutdown = async () => {
  await worker.close();
  process.exit(0);
};
process.on("SIGTERM", shutdown);
```

## 79: How do you handle SIGTERM in a pg-boss worker?

pg-boss provides a `stop` method. With `graceful: true`, it stops polling for new jobs and waits up to a timeout for active jobs to complete before it closes the database connection. Call it from your SIGTERM handler and then exit. Choose the timeout to match the pod's grace period minus some margin, so the process does not get killed in the middle of the database cleanup.

```js
process.on("SIGTERM", async () => {
  await boss.stop({ graceful: true, timeout: 25_000 });
  process.exit(0);
});
```

## 80: How do you monitor queues with a dashboard, and what do you watch?

Use a queue dashboard such as Bull Board for BullMQ, or a query-based view for pg-boss, and export the same numbers to your metrics system. Watch waiting depth and oldest job age per queue, active count against worker capacity, failure and retry rate by job name, and DLQ size. A dashboard is good for browsing but not for alerting, so the alerts should come from the metrics system with thresholds that match each queue's expected behavior.

## 81: How do you alert on a stuck queue?

A queue is stuck when the oldest waiting job is older than the agreed latency, or when active jobs stop completing while depth keeps rising. Alert on the age of the oldest job, not the count, and on the rate of completed jobs falling to zero while workers are up. Add a heartbeat job that enqueues every minute and alerts if it is not processed within a few minutes. The heartbeat catches cases where the workers are running but not consuming.

## 82: How do you trace a request through the job it spawned?

Capture the trace context, such as the W3C traceparent, when the job is enqueued and store it in the job data or the job's options. The worker reads it and starts a new span linked to the original trace. This lets you follow one user action from the HTTP request, through the queue, to the external calls. Keep the link even when the job runs much later, and be careful not to put secrets in the trace fields.

## 83: Why should workers run in separate processes or containers from the web app?

Separate processes isolate failures, let you scale each part for its own load and avoid heavy jobs slowing the API. A CPU spike from a report generator should not raise response times for logged-in users. Deploy them from the same codebase but with different entry points, and give them separate health checks, resource limits and autoscaling rules. The database connection pool and Redis connections should be sized separately too.

## 84: How do you scale workers with KEDA based on queue length?

KEDA is a Kubernetes component that creates and scales a Deployment from external metrics. For a Redis-backed BullMQ queue, you can use the Redis lists or Redis streams scaler on the waiting list key, with a target number of jobs per replica. Set a minimum replica count above zero for latency-sensitive queues, and a maximum that the database and downstream APIs can handle. Scaling on depth reacts to backlog, so it works best for jobs that are independent of one another.

## 85: How do you autoscale workers when the queue lives in Postgres?

KEDA has a PostgreSQL scaler that runs a query you provide and scales on the returned value. The query can count waiting pg-boss jobs in its schema, filtered to the queue you care about. Check the exact table and column names for your pg-boss version, because they are internal. Use a poll interval and a cooldown period so the replica count does not flap when the backlog moves up and down.

## 86: How do you size concurrency for a worker pool?

Start from the downstream limit, not the CPU count. If a third-party API allows 20 requests per second and each call takes 200 milliseconds, you can run about 4 jobs at a time across the fleet. Then multiply by the number of worker processes, and check database pool size, because each active job often holds a connection. Load test with real job durations, then adjust and watch the error rate.

## 87: How do you process a bulk import without loading the whole file into memory?

Stream the file, parse it row by row, and group rows into chunks of a few hundred. Enqueue one job per chunk, or process chunks in a loop that saves progress after each one. Record the file's total row count and the count processed so far, so the user can see progress and an error in one chunk does not abort the rest. Keep the upload in object storage so any worker can read it.

## 88: How do you store job results or large outputs?

Keep small results, such as a status and a short summary, in the job record. For large outputs, such as a generated PDF, write the file to object storage and store the key and checksum in the database. The job's return value should be a reference. This keeps the queue store small and lets many consumers read the output without holding it in Redis.

## 89: How do you report job progress to the UI?

The worker updates a progress field on the job or writes a progress row in the database, and the UI polls it or receives it over a push channel. Progress should reflect durable work, such as the last committed chunk, so that a retry does not show progress going backward without explanation. Throttle updates to a few per second, because every update is a write.

## 90: How do you run a job once a day in a specific time zone?

Use the scheduler's time zone option instead of computing UTC offsets yourself, so that daylight saving changes are handled. Pick the zone that the business uses, such as the customer's billing zone, and store it with the schedule. Be aware of two edge cases: a local time that does not exist on the spring-forward night, and one that happens twice on the fall-back night. Document how the scheduler handles them and test both.

## 91: How do you handle changes in job payload shape during a deploy?

During a rolling deploy, old and new workers and producers run side by side, so a payload written by the new producer may reach an old worker. Make changes additive: add optional fields first, have workers accept both shapes, then remove the old shape later. Put a version number in the payload for changes that cannot be expressed as additions. Drain or wait for the old queue entries before you delete the code that reads the old format.

## 92: How do you debug a job that fails only in production?

Start from the job record: the payload, attempt history, error stack and the worker version that ran it. Reproduce with the exact payload in a staging environment, using the same dependency versions and configuration. Check for differences in data volume, time zone, feature flags and secret values. Add structured logs with the job ID on each step, so the next failure explains itself, and do not log the full payload if it holds personal data.

## 93: How do you handle parent and child jobs?

BullMQ supports flows, where a parent job waits for its children to finish before it runs. This fits a job that combines results from several fetches or a fan-out with a final report. pg-boss has no built-in flow, so you track children in a table and enqueue the parent when the count of completed children reaches the total. Either way, bound the number of children and decide what happens when one child fails permanently.

## 94: How do you cancel a delayed or waiting job in BullMQ?

Look up the job by ID and call its remove method while it is still waiting or delayed. A job in those states has not been picked up, so removing it is safe. If you used a scheduler, remove the scheduler too, or the next tick will create a new job. If the job is already active, use a cancellation flag that the handler checks, as described for running jobs.

## 95: How do you prevent duplicate jobs when a client retries an API call?

Have the client send an idempotency key with the request, and store it with a unique constraint along with the job reference. The second request finds the existing key and returns the same job ID rather than enqueueing again. Keep the key for at least as long as clients may retry, which is often 24 hours. Using the job ID as the key is a cheap way to avoid duplicates inside the queue, but it does not replace the key stored at the API boundary.

## 96: How do you handle clock skew with delayed jobs?

A delayed job's due time is set by the producer's clock, and the promotion is done by the queue's clock or the database's clock. If these disagree by seconds, jobs may run early or late. Use the server clock of the queue store when it promotes delayed jobs, keep all NTP sync on the fleet, and do not depend on sub-second accuracy. For jobs that must not run early, check the due time again inside the handler.

## 97: Should you use one queue per job type or one shared queue?

Separate queues let you set concurrency, rate limits, retention and alerts per job type, and they prevent one slow job type from blocking the others. A shared queue is simpler to operate and makes fairness across job types easier to reason about. A common approach is one queue per workload class, such as user-facing, bulk and reporting, rather than one per job name. Choose the split by who must not wait for whom.

## 98: How do you handle Redis memory pressure from a growing queue?

First cap what is kept: set retention for completed and failed jobs and avoid storing large payloads. Then check the eviction policy, because an LRU policy on a queue Redis can evict job keys and lose work. Use a dedicated Redis instance for queues with `noeviction`, and alert before memory reaches the limit. If the backlog itself is the problem, add workers or apply backpressure at the producer, rather than only adding memory.

## 99: How do you send a webhook to a customer with retries?

Store the webhook event in the database first, then enqueue a delivery job that POSTs the event with a signature header. Retry with exponential backoff and jitter on network errors and 5xx responses, and stop on 4xx responses that say the endpoint rejected the payload. Give each event a stable ID so the customer can deduplicate. After the last attempt, mark the endpoint as failing and offer a replay option, since a customer's server may be down for hours.

## 100: How do you test a retry and backoff policy without waiting in real time?

Make the delay calculation a pure function that takes the attempt number and the random source, then test it directly with a fixed random value. For the queue behavior, use fake timers in the test runner or a library clock you can advance, and assert on the scheduled delays rather than wall time. Run one integration test with a short real delay to confirm the wiring, because mocked timers can hide a bug where the delay is ignored.

# Advanced Questions (101-150)

## 101: Design a system that sends millions of emails per day.

Start with the requirements: throughput target, latency for transactional mail versus bulk campaigns, deliverability limits from the provider, and how many attempts a message may take. Split traffic into at least two queues, so a 5-million-recipient campaign never delays a password reset. Each campaign is expanded by a fan-out job that writes recipients to a table in chunks, and each chunk job sends through the provider with a per-provider rate limiter and an idempotency key derived from the campaign and recipient. Track sent, delivered, bounced and complained events from provider webhooks, suppress bounced addresses before the next send, and alert on complaint rate, because a provider can suspend the account over it. Store message status in a table partitioned by day, so that reporting does not scan the whole history, and keep the workers stateless so you can scale them with queue depth.

## 102: Design a video transcoding pipeline with background workers.

Upload goes straight to object storage using a presigned URL, so the API never handles the bytes. A storage event or the API enqueues one job per upload with the source key and a requested rendition list. The orchestrator splits the video into segments where possible, enqueues one transcode job per rendition and segment, and a final job stitches manifests and marks the asset ready. Use a workflow engine or a parent-child flow here, because the steps are long, have dependencies and need compensation for partial output. CPU-heavy encoding runs on a separate worker pool, often on GPU or spot instances, with a heartbeat that renews the job lock, since a single encode can take far longer than a default lock. Write outputs with deterministic keys so a retry overwrites rather than duplicates, and record each rendition's checksum for reconciliation.

## 103: Design a report generation system for large exports.

Reports should run as jobs with a status record, not as request handlers. The job reads data in pages from a read replica or an analytics store, writes rows to a temporary file in streaming form, and uploads the finished file to object storage. Use checkpoints every N pages so a retry resumes rather than restarting a six-hour export. Put reports on their own queue with a small concurrency cap, so they cannot starve the queues that serve users, and limit each tenant to one active export. The user receives a signed download link when the job succeeds, and the link expires on a schedule defined by the retention policy.

## 104: How do you get exactly-once effects from at-least-once delivery?

The queue delivers at least once, so the handler must make the effect happen once. For effects inside your own database, put the effect and a record of the idempotency key in the same transaction, guarded by a unique constraint. For external systems, pass an idempotency key that the provider honours, and if the provider does not support one, record an intent row first and reconcile unknown outcomes by querying the provider. The key must be derived from the business event, not generated per attempt, because a fresh key on each retry creates the duplicate you are trying to avoid.

## 105: How does the outbox pattern combine with a job queue for reliability?

The application writes the business change and an outbox row in one transaction, so both exist or neither does. A relay process reads unpublished outbox rows in order, enqueues each job, and marks the row published only after the enqueue succeeds. If the relay crashes after enqueue but before marking, the job is enqueued twice, so the handler still needs idempotency. The relay can use row locks with SKIP LOCKED to run on several instances, but ordering then needs a per-entity key. The trade-off is extra latency and a table that needs cleanup.

## 106: How do you design a multi-tenant job system with noisy-neighbor protection?

Combine three controls. Admission control limits how many jobs each tenant can enqueue per minute and rejects or delays the excess at the producer. Scheduling control caps each tenant's active jobs and rotates between tenants when choosing the next one, so no tenant holds all the workers. Resource control isolates the heaviest tenants or job types into their own queues or worker pools. Measure each tenant's queue time and share of processing, and publish those numbers to the tenant admin so they can see their own usage.

## 107: How do you design priority queues that avoid starvation?

Strict priority starves the lowest class whenever higher classes always have work. Weighted fair queuing avoids that by giving each class a share of worker slots, for example 70 percent, 20 percent and 10 percent, and letting unused slots flow to whichever class has work. Another option is aging, which raises a job's effective priority the longer it waits. Set a maximum wait per class as a service objective, and test it under a sustained high-priority load, since starvation shows up only when the queue is full.

## 108: What are the failure modes of a Redis-backed queue, and how do you mitigate them?

Redis can lose recent writes on failover when replication is asynchronous, so a job acknowledged to the producer may disappear. It can run out of memory and evict keys if the eviction policy is wrong. A slow command, such as a large KEYS scan or an expensive script, blocks every queue on that node. A network partition can make a worker and the server disagree about a lock. Mitigate with a dedicated instance, `noeviction`, managed persistence, monitoring of slow log and memory, and idempotent handlers that tolerate a lost or duplicated job. If the loss window is not acceptable, use a database-backed queue for those jobs.

## 109: How far does Postgres-backed queuing scale, and where does it break down?

For a few thousand jobs per second with careful indexes, pg-boss-style queues work well, and they gain transactional enqueue, backups and one fewer system. They break down when the job table grows large and autovacuum cannot keep up with the constant updates and deletes, when fetch queries scan many dead rows, or when enqueue traffic competes with the application's own writes on the same primary. Partitioning by state or time, tuning autovacuum for the job tables, and moving the queue to its own database are the usual fixes. Measure before you move the queue out, because the database may be fine with tuning.

## 110: How do you replay a dead-letter queue safely?

Replay should be a tool, not a button that sends everything at once. Select jobs by error class and time window, re-enqueue them in batches with a rate limit, and tag them so the replay is visible in metrics. Confirm that the fix for the original error is deployed first, and that the handlers are idempotent, because some jobs may have partly succeeded before they failed. Record who replayed what and when, and keep the DLQ entries until the replay succeeds, so a bad replay does not erase the evidence.

## 111: How do you design a scheduler so each tick fires once across regions?

Assign each schedule a single home region that owns its ticks, and replicate the schedule definition to the others so they can take over on failure. The owner records each tick in a table keyed by schedule ID and scheduled time, with a unique constraint, before enqueueing. A standby region takes over only after a lease expires, and it checks the tick table before firing a tick it is unsure about. Even then, a partition can produce a second fire, so the job's effect must be idempotent per tick.

## 112: How do you handle clock drift and time zones in distributed cron?

Compute every next run in UTC from the stored schedule and time zone, and convert to local time only for display. Use a single clock authority for scheduling decisions, such as the database's now() or a monotonic timer on the leader, and keep NTP synchronized across the fleet. Store the time zone identifier, not a fixed offset, so daylight saving rules stay correct. Test the transitions, including the skipped hour and the repeated hour, and decide whether a skipped run fires immediately, fires at the shifted time or is skipped.

## 113: How does Temporal persist workflow history and replay it?

Temporal stores an append-only history of events for each workflow execution, such as activity scheduled, activity completed and timer fired. When a worker needs to continue a workflow, it replays the history from the start, running the workflow code and matching each command against the recorded events, so it reaches the same state without re-running completed activities. This is why workflow code must be deterministic. Long histories make replay slower, which is why engines recommend continue-as-new for loops and why large data belongs in external storage.

## 114: How do you version workflow code that has running executions?

Executions that started on old code must replay against the same logic, or they fail with a non-determinism error. The SDK's patching API lets you branch on a patch marker recorded in the history, so old executions take the old path and new ones take the new path. Once no execution older than the patch remains, you can remove the old branch. Alternatively, run new executions on a new task queue with a worker that has the new code, and let old executions drain on the old worker.

## 115: How do you handle payloads that are too big for workflow history?

Each event in history has a size limit, and large histories make replay slow. Store large inputs and outputs in object storage or a database, and pass references through the workflow. Activity results should be small summaries, not full documents. For a workflow that loops over many items, process them in batches and use continue-as-new to start a fresh history with the remaining state, so the history stays bounded.

## 116: How do you keep a job system running when the database connection pool is exhausted?

First find the cause: long transactions, a leak in a handler, or too many workers each holding a pool. Give workers a pool separate from the web tier, with a size calculated from concurrency, and set a checkout timeout so a job fails fast rather than queuing forever. Use a short query timeout and a statement timeout to stop runaway queries. Where possible, let jobs release the connection while they wait on an external API, rather than holding a transaction open across the call.

## 117: How do you design a circuit breaker around job handlers?

A circuit breaker tracks failures of a dependency over a window. When the failure rate crosses a threshold, it opens, and handlers that call that dependency fail fast or pause their queue without spending retries. After a cooldown it lets a few trial calls through, and closes again if they succeed. For queues, pausing the queue or lowering its concurrency is often more effective than failing each job, because the jobs stay waiting instead of burning attempts. Make the breaker state visible in the dashboard, so an operator sees why work is paused.

## 118: How do you control who can enqueue jobs and read queue data in a shared Redis?

Treat the broker as a privileged system. Give each service its own Redis ACL user limited to the key patterns and commands it needs, and deny dangerous commands such as FLUSHALL and KEYS to application users. Restrict network access with security groups or private networking, and require TLS. Remember that job payloads often contain personal data, so anyone who can read the keys can read the data, and the queue needs the same access controls as the database.

## 119: What security risks come with deserializing job payloads, and how do you prevent them?

If a worker deserializes payloads with a format that can construct objects or run code, such as certain pickle or YAML loaders or unsafe eval-based parsing, anyone who can write to the queue can execute code on the worker. In Node.js, use JSON.parse with a schema validator, such as a library that checks types and rejects unknown fields, and never pass a payload to eval or to a dynamic require. Validate every payload at the handler boundary, even if the producer is trusted, because queues are often written to by more services than anyone remembers.

## 120: How do you isolate queues that carry data from different security zones?

Use separate queues, separate broker instances or separate databases for each zone, such as payment data versus marketing events. Apply separate credentials and network paths, so that a compromised marketing worker cannot read payment payloads. Avoid bridge jobs that copy data across zones without checks, and where a copy is needed, send only the reference and let the receiving zone fetch the data under its own permissions.

## 121: How do you give workers secrets without putting them in payloads?

Payloads are stored, logged and copied to dead-letter queues, so secrets in them leak widely. Store credentials in a secrets manager and have workers read them at startup or on demand with their own identity, such as an IAM role or workload identity. Pass only the ID of the connected account or the key of the secret. Scrub payloads and error messages before logging, and check that the DLQ viewer does not show raw values.

## 122: How do you set retention and deletion rules for job data that contains personal data?

Treat job records as personal data copies. Map each job type to a retention period that matches the business purpose, and delete or anonymize job records after that period, including failed and DLQ entries. When a user requests deletion, find their pending jobs, cancel them and purge their records from the queue, the DLQ and the job-level logs. Make sure caches and backups follow the same rule within the agreed window, and record the deletion for audit.

## 123: How do you deploy safely when jobs are in flight?

Use a graceful shutdown so old workers finish their active jobs before exit, with a grace period longer than the longest job type. Keep the job payload and handler changes backward compatible across the deploy window, as described for payload changes. For long jobs, run the new version on a separate queue or task queue, and let the old version drain. Watch the oldest job age and the failure rate during the rollout, and roll back if the new version raises either one.

## 124: How do you handle a poison message that crashes the whole worker process?

A handler that throws is handled by the library, but a handler that exits the process, runs out of memory or blocks the event loop takes its worker's other jobs down with it. Limit the damage with a sandboxed processor or a separate process per job type, so only that child dies. Track attempts in the job record and move a job to the DLQ after a fixed number of crashes, using a counter that survives the crash. Add a memory limit and a timeout to the handler, and alert on repeated worker restarts with the same job ID.

## 125: How do you keep the event loop unblocked in a Node.js worker processing large payloads?

Break CPU work into pieces and yield between them, use worker threads or a sandboxed processor for heavy computation, and stream data instead of parsing whole files in memory. Avoid synchronous functions such as large `JSON.parse` calls on multi-hundred-megabyte strings, and replace them with streaming parsers. Measure with event loop delay metrics, such as the perf_hooks histogram, so you see the blocking before users do. If the job's main cost is CPU, scale out processes rather than concurrency in one process.

## 126: How do you design multi-region failover for a job system?

Decide first what must survive a region loss: enqueued jobs, schedules, or only the results. Run queues in each region for local work, and replicate the durable store, such as a database with asynchronous cross-region replicas, while accepting the replication lag as a loss window. Make failover an explicit operation with a runbook, because automatic promotion of two regions at once causes duplicate runs. After failover, reconcile jobs that were accepted in the old region but never reached the new one, using the outbox table or the producer's logs, and make every handler idempotent so replays are safe.

## 127: How do you estimate capacity with throughput, Little's law and cost?

Little's law says the average number of jobs in the system equals the arrival rate times the average time each job spends in it. If 50 jobs arrive per second and each takes 2 seconds including queue wait, about 100 jobs are in flight, so you need around 100 concurrent slots at that load. Add headroom for bursts, and for the downstream limits that cap parallelism. Then convert slots to instances using measured per-instance concurrency, and multiply by the instance price and the hours of peak load. Re-run the estimate with the p95 durations, not averages, because tails drive the number of slots you need.

## 128: How do you prevent a retry storm after a dependency outage?

When a dependency comes back, every failed job retries on its backoff schedule, and the sudden load can knock it over again. Use jittered exponential backoff so retries spread out, cap the total attempts, and cap the number of concurrent calls to the dependency across the whole fleet. A circuit breaker holds the queue while the dependency is down, and a gradual ramp of concurrency after recovery lets it warm up. Monitor the retry count per minute so you can see a storm forming before the dependency reports errors.

## 129: How do you design a rate limiter shared across many workers?

The limiter needs one shared counter, so use Redis with an atomic script for a token bucket or sliding window, keyed by the provider or tenant. Each worker asks for a token before calling the API, and if none is available it delays the job rather than failing it. Keep the script small and measure its latency, because every job now makes a round trip. For a single queue, a built-in limiter does this for you, and a custom limiter is needed when several queues share one provider limit.

## 130: How do you guarantee ordering per entity in a parallel queue?

Global ordering throws away parallelism, so aim for ordering per entity, such as per order or per account. Route all jobs for one entity to the same sequential lane, for example by hashing the entity ID to one of N queues, or by using a per-key concurrency rule if your library has one. Each job should carry a version or sequence number, and the handler should reject or defer events that arrive out of order. Ordering still breaks on retries, so design the handler to read current state rather than trusting the order of delivery.

## 131: How do you handle a job that waits days for human approval?

Do not keep a worker slot or a lock open for days. Use a durable workflow with a wait for a signal or event, plus a timer for the deadline, as in Temporal or Inngest. The approval arrives as a signal or event, the workflow resumes, and the timer fires an escalation or expiry if nobody acts. Store the approval request in the database so the user interface can show it, and make the workflow's approve and reject actions idempotent, since a user may click twice.

## 132: How does KEDA scale to zero, and what does it cost in latency?

KEDA can scale a Deployment down to zero replicas when the queue is empty and back up when a job arrives. The first job after an idle period waits for a pod to start, pull its image and connect to the broker, which can take tens of seconds for a large image. Scale to zero suits batch queues where delay is acceptable, and a minimum of one replica suits user-facing queues. Keep the image small and the startup light, and measure cold start time so you can choose the minimum with data.

## 133: How do you measure end-to-end SLOs for background work?

Define the SLO from the user's point of view: for example, 95 percent of welcome emails sent within 60 seconds of signup. Measure from the event that created the job, not from the enqueue, so producer delay is included. Record a timestamp at creation, enqueue, start and completion, and compute the percentile per job type from those. Alert on burn rate, not on single slow jobs, and report the SLO on a dashboard that the product team can read.

## 134: How do you reconcile job state with the source of truth after a partial failure?

When a job's side effect may have happened but its status write did not, the job record and the real system disagree. Make the handler write intent before the call and the result after it, so a reconciler can find intents with no result. The reconciler then asks the external system, or checks the local table, and updates the job to match reality. Run reconciliation on a schedule, log every correction, and alert when corrections exceed a small threshold, because that usually means a handler bug.

## 135: How do you keep a job system running through a Redis or Postgres failover?

Expect a brief disconnect and a possible loss of recent writes. Use client libraries that reconnect automatically and that the team has tested against a failover. Set reasonable connection and command timeouts so a stuck connection does not block the worker forever. Make handlers idempotent and locks renewable, so jobs that were in flight during the failover can be recovered. Rehearse the failover, and check the dashboard for duplicated and lost jobs afterwards.

## 136: How do you handle jobs that outlive lock or visibility timeouts?

A lock that expires while a job still runs lets a second worker start the same job, which is the classic duplicate. The fix is to renew the lock from a heartbeat while the job makes progress, using the library's extend-lock call or an automatic renewal option. Split the job into smaller units with checkpoints, so no single unit outlives the lock. Where a renewal cannot be trusted, add a fencing token: the handler writes its token with each effect, and the store rejects writes from an older token.

## 137: Should workers be push-based or pull-based?

Pull-based workers ask the queue for work when they have capacity, which gives natural backpressure and lets each worker control its own concurrency. Most job queues work this way, such as BullMQ and pg-boss. Push-based delivery sends work to a consumer as it arrives, which is faster for low-latency event streams but can overwhelm a slow consumer unless it is paired with prefetch limits. For background jobs, pull is the default, and push fits streams where a consumer group must keep up in real time.

## 138: How do you run a backfill job safely in production?

A backfill rewrites history, so run it as a job that is idempotent per record and can resume. Process in small batches with a checkpoint, rate-limit the batches so they do not starve live traffic, and run on a separate queue. Dry-run on a copy first, compare the results, and keep the old values until the backfill is verified. Give the job a kill switch, watch the database load and error rate, and plan a rollback path that does not depend on the backfill finishing.

## 139: How do you design a scheduler for millions of user-defined schedules?

Do not create a timer per schedule. Store schedules in a table with a computed next-run time and an index on it, and have a small number of scheduler shards poll for due rows in batches. Claim rows with a lease using `FOR UPDATE SKIP LOCKED` or an equivalent, enqueue the job, and compute and store the next run in the same transaction. Spread load by hashing schedule IDs into shards, and add jitter to popular times. Keep schedule definitions versioned, so an edit does not fire the same tick twice.

## 140: How do you run a job system on spot instances cost-efficiently?

Spot instances can be reclaimed with a short notice, so design workers to handle SIGTERM within that window, as covered for graceful shutdown. Keep an on-demand baseline that guarantees the minimum throughput, and let spot capacity absorb the rest. Make jobs short or checkpointed so an interruption loses little work, and keep the queue as the source of truth so reclaimed jobs return to waiting. Mix instance types and zones to reduce interruption risk, and track the cost per job as a metric next to the latency.

## 141: Scenario: a nightly report takes six hours and overlaps with itself. What do you do?

First find out why the schedule runs before the previous run ends. The usual causes are a scheduler that enqueues ticks regardless of state, and a job whose duration grew with the data. Stop the overlap by setting a single-flight rule per report, so a new tick is skipped or queued while one is active. Then fix the duration by making the report read from a replica or a precomputed table, and by splitting it into checkpointed chunks. Add an alert for runs longer than the schedule interval.

## 142: Scenario: the queue backlog grows after a deploy. How do you diagnose it?

Compare the throughput before and after the deploy, and check whether the number of workers or their concurrency changed. Look at the job durations per type, because a slower handler reduces throughput without any error. Check the failure and retry counts, since retries occupy slots, and check the logs for new errors from the new version. If a new dependency or a changed query caused it, roll back the worker version while you fix the cause, and record the finding in the postmortem.

## 143: Scenario: a payment webhook job charged a customer twice. What went wrong and how do you fix it?

The likely cause is at-least-once delivery combined with a handler that charges without a durable idempotency key, or with a key generated per attempt. Check the job's attempt history to see whether the second charge came from a retry after a timeout where the first call had succeeded. Fix the handler to use a key derived from the order and the attempt intent, store that key before calling the provider, and reconcile unknown outcomes by querying the provider. Refund the duplicate, notify the customer if policy requires it, and add a test that replays the job with a simulated timeout.

## 144: Scenario: a Temporal workflow is stuck. How do you investigate?

Open the workflow's event history in the Temporal UI or with the CLI, and find the last completed event and the pending activity or timer. If an activity is retrying, check its last failure and its retry policy, since it may be waiting on a dependency or a bad input. If no task is being picked up, check that workers are polling the right task queue and that they are connected. If the workflow code is replaying with a non-determinism error, fix the code by adding a patch or reverting the change, then let the workflow resume.

## 145: Scenario: a transcoding job wrote the output to storage but the database says failed. How do you reconcile?

The job likely succeeded in storage and failed afterwards, either on the database write or on a timeout that hid the success. Treat storage as the source of truth for the output and check whether the object exists with the expected checksum. If it matches, mark the rendition ready in the database, and if not, rerun that rendition. Make the handler write to deterministic keys so a rerun overwrites rather than duplicates, and add a reconciliation job that compares storage and the database on a schedule.

## 146: Scenario: a daily billing run must finish in a fixed window, but a region outage delays it. How do you design the recovery?

Decide the window and the cost of missing it before the outage. Keep the billing run checkpointed per account, so the recovered run processes only what is left, and run it in a second region that can read the replicated data. Set a clear cutover rule, such as failing over after a set time without progress, and make sure the tick that fires in the new region does not duplicate work already done in the old one. Afterwards, run a reconciliation to confirm that every account was billed exactly once in the window.

## 147: Scenario: migrate a cron on one server to a distributed scheduler with no missed runs. What is the plan?

Inventory every cron entry, its schedule, its runtime environment and its side effects. Build the new scheduler and run it in shadow mode, where it computes ticks and records them without executing, and compare against the old cron for a week. Make each job idempotent and then move one job at a time, with the old cron entry disabled only after the new one has run successfully. Keep the old server for a rollback window, and track each tick's status so a missed run is visible the day it happens.

## 148: Scenario: workers are at 100 percent CPU but the queue is short. What is happening?

The workers are busy on something that is not reaching the queue, so look at what the CPU is doing. Common causes are a CPU-heavy handler, such as parsing or image work, that takes the whole core, a tight retry loop that re-enqueues instantly, or a serialization issue that makes each job expensive. Profile the worker process, check the job durations and attempt counts, and look for jobs that fail and retry without backoff. Moving the heavy work to a sandboxed processor or fixing the retry delay usually resolves it.

## 149: Scenario: tenant A floods the queue and tenant B waits hours. How do you fix it?

Short term, cap tenant A's active jobs and enqueue rate at the producer, so B's work can run. Medium term, move A to its own queue or worker pool, or use a fair scheduler that rotates between tenants. Also check whether A's jobs are slow or failing, because retries can make a small flood large. Tell A about the limits and give them a way to see their usage, and set alerts on per-tenant queue age so this is caught before B complains.

## 150: Design a job system for an e-commerce platform that handles order emails, invoices and inventory sync.

Begin with the domain events: an order placed, paid, shipped or cancelled. Write each event to an outbox in the order transaction, then relay it to a queue, so no order exists without its jobs. Give emails, invoices and inventory sync their own queues, because inventory must not wait behind marketing mail and an invoice must not be delayed by an email provider outage. Make each job idempotent: emails by order and template, invoices by order and sequence number, inventory by order and line item with a version check, so a duplicate event never double-counts stock. Use a durable workflow for the order fulfillment saga with compensation when inventory is short, add retries with jitter and a DLQ per queue, and monitor the age of the oldest inventory job closely, because stale stock counts sell items that do not exist.
