# System Design with NestJS Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It treats NestJS as a system design tool, covering module boundaries, layered and clean architecture, microservice transports, queues, caching, multi-tenancy, scaling and migration from a monolith. The answers target NestJS 12, the current major release at the time of writing, with TypeScript examples.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a modular monolith in NestJS and why start there?](#1-what-is-a-modular-monolith-in-nestjs-and-why-start-there)
- [2: How does a NestJS module organize a bounded feature?](#2-how-does-a-nestjs-module-organize-a-bounded-feature)
- [3: What is the role of the root AppModule?](#3-what-is-the-role-of-the-root-appmodule)
- [4: What are providers and how does Nest's dependency injection container resolve them?](#4-what-are-providers-and-how-does-nests-dependency-injection-container-resolve-them)
- [5: Why is constructor injection preferred over property injection in NestJS?](#5-why-is-constructor-injection-preferred-over-property-injection-in-nestjs)
- [6: What does the exports array of a module control?](#6-what-does-the-exports-array-of-a-module-control)
- [7: What is the difference between imports and providers in a module?](#7-what-is-the-difference-between-imports-and-providers-in-a-module)
- [8: What does @Global() do and when is it a bad idea?](#8-what-does-global-do-and-when-is-it-a-bad-idea)
- [9: What is the difference between a singleton and a request-scoped provider?](#9-what-is-the-difference-between-a-singleton-and-a-request-scoped-provider)
- [10: What is the responsibility of a controller versus a service?](#10-what-is-the-responsibility-of-a-controller-versus-a-service)
- [11: What is a layered architecture in a Nest app?](#11-what-is-a-layered-architecture-in-a-nest-app)
- [12: What is a DTO and why should input be validated at the edge?](#12-what-is-a-dto-and-why-should-input-be-validated-at-the-edge)
- [13: What is the order of middleware, guards, interceptors, pipes and filters in the request lifecycle?](#13-what-is-the-order-of-middleware-guards-interceptors-pipes-and-filters-in-the-request-lifecycle)
- [14: What is an exception filter used for in system design?](#14-what-is-an-exception-filter-used-for-in-system-design)
- [15: How do pipes differ from guards?](#15-how-do-pipes-differ-from-guards)
- [16: What is ValidationPipe and where should you configure it?](#16-what-is-validationpipe-and-where-should-you-configure-it)
- [17: What is a dynamic module and when would you create one?](#17-what-is-a-dynamic-module-and-when-would-you-create-one)
- [18: What is the difference between forRoot and forRootAsync?](#18-what-is-the-difference-between-forroot-and-forrootasync)
- [19: What is the ConfigModule and why load environment variables once at startup?](#19-what-is-the-configmodule-and-why-load-environment-variables-once-at-startup)
- [20: Why does a service need a health check endpoint, and what does Terminus provide?](#20-why-does-a-service-need-a-health-check-endpoint-and-what-does-terminus-provide)
- [21: What is an API gateway in the context of Nest services?](#21-what-is-an-api-gateway-in-the-context-of-nest-services)
- [22: What are microservices in NestJS, and how do they differ from a monolith deployment?](#22-what-are-microservices-in-nestjs-and-how-do-they-differ-from-a-monolith-deployment)
- [23: What is a transport in NestJS microservices?](#23-what-is-a-transport-in-nestjs-microservices)
- [24: What is the difference between message patterns and event patterns?](#24-what-is-the-difference-between-message-patterns-and-event-patterns)
- [25: What is the difference between synchronous request-response and asynchronous messaging?](#25-what-is-the-difference-between-synchronous-request-response-and-asynchronous-messaging)
- [26: What is idempotency, and why does it matter for APIs built in NestJS?](#26-what-is-idempotency-and-why-does-it-matter-for-apis-built-in-nestjs)
- [27: What is a queue used for in a Nest back end?](#27-what-is-a-queue-used-for-in-a-nest-back-end)
- [28: What is caching, and where would you add it in a Nest request path?](#28-what-is-caching-and-where-would-you-add-it-in-a-nest-request-path)
- [29: What is rate limiting, and how does the throttler fit in?](#29-what-is-rate-limiting-and-how-does-the-throttler-fit-in)
- [30: What is the difference between horizontal and vertical scaling for a Nest app?](#30-what-is-the-difference-between-horizontal-and-vertical-scaling-for-a-nest-app)
- [31: Why must a Nest HTTP server be stateless to scale horizontally?](#31-why-must-a-nest-http-server-be-stateless-to-scale-horizontally)
- [32: What is graceful shutdown, and how do you enable it in Nest?](#32-what-is-graceful-shutdown-and-how-do-you-enable-it-in-nest)
- [33: What does a production Dockerfile for a Nest app look like?](#33-what-does-a-production-dockerfile-for-a-nest-app-look-like)
- [34: Why use structured logs in a Nest service?](#34-why-use-structured-logs-in-a-nest-service)
- [35: How do you replace the default Logger in Nest?](#35-how-do-you-replace-the-default-logger-in-nest)
- [36: What role does OpenAPI documentation play in system design?](#36-what-role-does-openapi-documentation-play-in-system-design)
- [37: What does the CQRS pattern separate, and when is it overkill?](#37-what-does-the-cqrs-pattern-separate-and-when-is-it-overkill)
- [38: What is the application service or use case layer in clean architecture?](#38-what-is-the-application-service-or-use-case-layer-in-clean-architecture)
- [39: What is a repository in a Nest application?](#39-what-is-a-repository-in-a-nest-application)
- [40: What is the difference between a domain entity and an ORM model?](#40-what-is-the-difference-between-a-domain-entity-and-an-orm-model)
- [41: How do Nest apps handle different configurations for development, staging and production?](#41-how-do-nest-apps-handle-different-configurations-for-development-staging-and-production)
- [42: Why does blocking the event loop hurt a Nest server?](#42-why-does-blocking-the-event-loop-hurt-a-nest-server)
- [43: Why should background workers run as separate processes from the HTTP API?](#43-why-should-background-workers-run-as-separate-processes-from-the-http-api)
- [44: Why does the database connection pool matter when you scale Nest instances?](#44-why-does-the-database-connection-pool-matter-when-you-scale-nest-instances)
- [45: What is backpressure, and where does it show up in a Nest system?](#45-what-is-backpressure-and-where-does-it-show-up-in-a-nest-system)
- [46: Why set timeouts on outbound calls from a Nest service?](#46-why-set-timeouts-on-outbound-calls-from-a-nest-service)
- [47: What is a retry, and why must it be paired with idempotency?](#47-what-is-a-retry-and-why-must-it-be-paired-with-idempotency)
- [48: What does the Nest CLI contribute to a team workflow?](#48-what-does-the-nest-cli-contribute-to-a-team-workflow)
- [49: What is the difference between synchronous and asynchronous service communication for a Nest system?](#49-what-is-the-difference-between-synchronous-and-asynchronous-service-communication-for-a-nest-system)
- [50: What is a bounded context, and how does it map to a Nest module?](#50-what-is-a-bounded-context-and-how-does-it-map-to-a-nest-module)

### Moderate Questions (51-100)

- [51: How do you enforce module boundaries so one module cannot reach into another's internals?](#51-how-do-you-enforce-module-boundaries-so-one-module-cannot-reach-into-anothers-internals)
- [52: How do you design a module's public API?](#52-how-do-you-design-a-modules-public-api)
- [53: How do you use dependency inversion with an injection token for a repository interface?](#53-how-do-you-use-dependency-inversion-with-an-injection-token-for-a-repository-interface)
- [54: How do you structure a hexagonal (ports and adapters) module in Nest?](#54-how-do-you-structure-a-hexagonal-ports-and-adapters-module-in-nest)
- [55: How do you organize clean architecture folders in a Nest feature?](#55-how-do-you-organize-clean-architecture-folders-in-a-nest-feature)
- [56: When does a Nest app need CQRS, and what does the CQRS module model?](#56-when-does-a-nest-app-need-cqrs-and-what-does-the-cqrs-module-model)
- [57: How do you dispatch a command and get a result with the CQRS module?](#57-how-do-you-dispatch-a-command-and-get-a-result-with-the-cqrs-module)
- [58: How do you publish domain events with the CQRS EventBus?](#58-how-do-you-publish-domain-events-with-the-cqrs-eventbus)
- [59: How do you set up a hybrid app with HTTP and a microservice transport in the same process?](#59-how-do-you-set-up-a-hybrid-app-with-http-and-a-microservice-transport-in-the-same-process)
- [60: How do you connect Nest services over TCP, and what are its limits?](#60-how-do-you-connect-nest-services-over-tcp-and-what-are-its-limits)
- [61: How do you use the Redis transport, and what delivery guarantees does it give?](#61-how-do-you-use-the-redis-transport-and-what-delivery-guarantees-does-it-give)
- [62: How do you use the NATS transport, and when is it a good fit?](#62-how-do-you-use-the-nats-transport-and-when-is-it-a-good-fit)
- [63: How do you use Kafka with Nest, and how do consumer groups work?](#63-how-do-you-use-kafka-with-nest-and-how-do-consumer-groups-work)
- [64: How do you use RabbitMQ with Nest, and what is the acknowledgement model?](#64-how-do-you-use-rabbitmq-with-nest-and-what-is-the-acknowledgement-model)
- [65: How do you use gRPC with Nest, and how does it fit with .proto files?](#65-how-do-you-use-grpc-with-nest-and-how-does-it-fit-with-proto-files)
- [66: How do you choose between gRPC and REST for internal service calls?](#66-how-do-you-choose-between-grpc-and-rest-for-internal-service-calls)
- [67: How do you build an API gateway in Nest that proxies to services?](#67-how-do-you-build-an-api-gateway-in-nest-that-proxies-to-services)
- [68: Where should authentication happen in a system with a gateway and several services?](#68-where-should-authentication-happen-in-a-system-with-a-gateway-and-several-services)
- [69: How do guards work, and how do you attach role checks with metadata?](#69-how-do-guards-work-and-how-do-you-attach-role-checks-with-metadata)
- [70: How do interceptors help with cross-cutting concerns?](#70-how-do-interceptors-help-with-cross-cutting-concerns)
- [71: How do you add a request ID and propagate it across services?](#71-how-do-you-add-a-request-id-and-propagate-it-across-services)
- [72: How do you add a background queue with @nestjs/bullmq?](#72-how-do-you-add-a-background-queue-with-nestjsbullmq)
- [73: How do you make BullMQ jobs idempotent and handle retries with backoff?](#73-how-do-you-make-bullmq-jobs-idempotent-and-handle-retries-with-backoff)
- [74: How do you handle failed jobs in BullMQ?](#74-how-do-you-handle-failed-jobs-in-bullmq)
- [75: How do you use the cache module with Redis?](#75-how-do-you-use-the-cache-module-with-redis)
- [76: What cache invalidation strategies work well with Nest and Redis?](#76-what-cache-invalidation-strategies-work-well-with-nest-and-redis)
- [77: How do you structure configuration per environment with ConfigModule and schema validation?](#77-how-do-you-structure-configuration-per-environment-with-configmodule-and-schema-validation)
- [78: How do you validate environment variables at startup and fail fast?](#78-how-do-you-validate-environment-variables-at-startup-and-fail-fast)
- [79: How do you implement multi-tenancy in a Nest app?](#79-how-do-you-implement-multi-tenancy-in-a-nest-app)
- [80: How do you pass tenant context through the app without leaking it between requests?](#80-how-do-you-pass-tenant-context-through-the-app-without-leaking-it-between-requests)
- [81: How do you write unit tests for a Nest service?](#81-how-do-you-write-unit-tests-for-a-nest-service)
- [82: How do you write integration tests for a Nest app with a real database?](#82-how-do-you-write-integration-tests-for-a-nest-app-with-a-real-database)
- [83: What does a testing strategy look like for a modular monolith?](#83-what-does-a-testing-strategy-look-like-for-a-modular-monolith)
- [84: How do you test microservice consumers and producers?](#84-how-do-you-test-microservice-consumers-and-producers)
- [85: How do you run database migrations safely in a Nest deployment?](#85-how-do-you-run-database-migrations-safely-in-a-nest-deployment)
- [86: How do you deploy a Nest app behind a load balancer with health checks?](#86-how-do-you-deploy-a-nest-app-behind-a-load-balancer-with-health-checks)
- [87: How do you handle long-running work so HTTP requests do not time out?](#87-how-do-you-handle-long-running-work-so-http-requests-do-not-time-out)
- [88: How do you implement the outbox pattern in a Nest service?](#88-how-do-you-implement-the-outbox-pattern-in-a-nest-service)
- [89: How do you implement a saga in Nest for a multi-service workflow?](#89-how-do-you-implement-a-saga-in-nest-for-a-multi-service-workflow)
- [90: How do you debug a slow Nest endpoint in production?](#90-how-do-you-debug-a-slow-nest-endpoint-in-production)
- [91: How do you detect and handle a memory leak in a Nest service?](#91-how-do-you-detect-and-handle-a-memory-leak-in-a-nest-service)
- [92: How do you choose the data access layer for a Nest service?](#92-how-do-you-choose-the-data-access-layer-for-a-nest-service)
- [93: How do you version an API in Nest?](#93-how-do-you-version-an-api-in-nest)
- [94: How do you handle file uploads in a Nest service design?](#94-how-do-you-handle-file-uploads-in-a-nest-service-design)
- [95: How do you use WebSocket gateways in Nest and scale them across instances?](#95-how-do-you-use-websocket-gateways-in-nest-and-scale-them-across-instances)
- [96: How do you run scheduled jobs in Nest without running them on every replica?](#96-how-do-you-run-scheduled-jobs-in-nest-without-running-them-on-every-replica)
- [97: How do you structure error handling with a global exception filter?](#97-how-do-you-structure-error-handling-with-a-global-exception-filter)
- [98: What does request-scoped injection cost, and when is it worth it?](#98-what-does-request-scoped-injection-cost-and-when-is-it-worth-it)
- [99: How do you add observability with OpenTelemetry to a Nest app?](#99-how-do-you-add-observability-with-opentelemetry-to-a-nest-app)
- [100: How do you implement pagination in a Nest API for large collections?](#100-how-do-you-implement-pagination-in-a-nest-api-for-large-collections)

### Advanced Questions (101-150)

- [101: How does Nest's DI container resolve providers, and how do you break a dependency cycle?](#101-how-does-nests-di-container-resolve-providers-and-how-do-you-break-a-dependency-cycle)
- [102: How do forwardRef and circular module imports work, and when should you avoid them?](#102-how-do-forwardref-and-circular-module-imports-work-and-when-should-you-avoid-them)
- [103: What does the request lifecycle order imply for system design?](#103-what-does-the-request-lifecycle-order-imply-for-system-design)
- [104: How does the choice between the Express and Fastify adapters affect a design?](#104-how-does-the-choice-between-the-express-and-fastify-adapters-affect-a-design)
- [105: What is the performance cost of request-scoped providers, and how do you avoid scope bubbling?](#105-what-is-the-performance-cost-of-request-scoped-providers-and-how-do-you-avoid-scope-bubbling)
- [106: How do you design a multi-tenant system to isolate noisy neighbors?](#106-how-do-you-design-a-multi-tenant-system-to-isolate-noisy-neighbors)
- [107: How do you design for at-least-once versus exactly-once delivery with message transports?](#107-how-do-you-design-for-at-least-once-versus-exactly-once-delivery-with-message-transports)
- [108: How do you handle poison messages and dead letter queues across transports?](#108-how-do-you-handle-poison-messages-and-dead-letter-queues-across-transports)
- [109: How do you handle ordering when consuming Kafka partitions in Nest?](#109-how-do-you-handle-ordering-when-consuming-kafka-partitions-in-nest)
- [110: How do you size and tune BullMQ concurrency and rate limits?](#110-how-do-you-size-and-tune-bullmq-concurrency-and-rate-limits)
- [111: How do you design a rate limiter that works across multiple Nest instances?](#111-how-do-you-design-a-rate-limiter-that-works-across-multiple-nest-instances)
- [112: How do you protect a service from a thundering herd when a cache entry expires?](#112-how-do-you-protect-a-service-from-a-thundering-herd-when-a-cache-entry-expires)
- [113: How do you handle partial failures in a chain of microservice calls?](#113-how-do-you-handle-partial-failures-in-a-chain-of-microservice-calls)
- [114: How do you implement a circuit breaker around a Nest client?](#114-how-do-you-implement-a-circuit-breaker-around-a-nest-client)
- [115: How do you design authentication and authorization across services?](#115-how-do-you-design-authentication-and-authorization-across-services)
- [116: How do you prevent injection and mass assignment in a Nest API design?](#116-how-do-you-prevent-injection-and-mass-assignment-in-a-nest-api-design)
- [117: How do you secure microservice transports?](#117-how-do-you-secure-microservice-transports)
- [118: How do you handle secrets in a Nest deployment?](#118-how-do-you-handle-secrets-in-a-nest-deployment)
- [119: How do you achieve zero-downtime deployments for a Nest app with long-lived connections?](#119-how-do-you-achieve-zero-downtime-deployments-for-a-nest-app-with-long-lived-connections)
- [120: How do you run a Nest app on Kubernetes?](#120-how-do-you-run-a-nest-app-on-kubernetes)
- [121: What does the graceful shutdown sequence look like across HTTP, microservices and queues?](#121-what-does-the-graceful-shutdown-sequence-look-like-across-http-microservices-and-queues)
- [122: How do you handle CPU-bound work and event loop blocking in a Nest service?](#122-how-do-you-handle-cpu-bound-work-and-event-loop-blocking-in-a-nest-service)
- [123: How do you scale a Nest API to very high request volumes, and where do the bottlenecks appear in order?](#123-how-do-you-scale-a-nest-api-to-very-high-request-volumes-and-where-do-the-bottlenecks-appear-in-order)
- [124: How do you split a modular monolith into services safely?](#124-how-do-you-split-a-modular-monolith-into-services-safely)
- [125: What are the strangler fig and branch by abstraction patterns for a Nest migration?](#125-what-are-the-strangler-fig-and-branch-by-abstraction-patterns-for-a-nest-migration)
- [126: How do you keep data ownership clean when extracting a module into a service?](#126-how-do-you-keep-data-ownership-clean-when-extracting-a-module-into-a-service)
- [127: How do you handle transactions across services, and when do you accept eventual consistency?](#127-how-do-you-handle-transactions-across-services-and-when-do-you-accept-eventual-consistency)
- [128: How do you share code and contracts between Nest services without creating a shared-database trap?](#128-how-do-you-share-code-and-contracts-between-nest-services-without-creating-a-shared-database-trap)
- [129: How do you version and evolve message contracts across Kafka or gRPC consumers?](#129-how-do-you-version-and-evolve-message-contracts-across-kafka-or-grpc-consumers)
- [130: How do you avoid N+1 queries when designing data access for a Nest API?](#130-how-do-you-avoid-n1-queries-when-designing-data-access-for-a-nest-api)
- [131: How do you design caching layers, and what are the consistency trade-offs?](#131-how-do-you-design-caching-layers-and-what-are-the-consistency-trade-offs)
- [132: How do you handle read-after-write consistency with CQRS read models?](#132-how-do-you-handle-read-after-write-consistency-with-cqrs-read-models)
- [133: Scenario: design a notification service in Nest that sends email, SMS and push.](#133-scenario-design-a-notification-service-in-nest-that-sends-email-sms-and-push)
- [134: Scenario: design an order checkout flow across inventory, payment and shipping services in Nest.](#134-scenario-design-an-order-checkout-flow-across-inventory-payment-and-shipping-services-in-nest)
- [135: Scenario: design a file processing pipeline with uploads, scanning and transformation.](#135-scenario-design-a-file-processing-pipeline-with-uploads-scanning-and-transformation)
- [136: Scenario: design a real-time chat system with Nest gateways for 100k connections.](#136-scenario-design-a-real-time-chat-system-with-nest-gateways-for-100k-connections)
- [137: Scenario: design a multi-tenant SaaS billing service in Nest.](#137-scenario-design-a-multi-tenant-saas-billing-service-in-nest)
- [138: Scenario: design an audit log service for a Nest monolith.](#138-scenario-design-an-audit-log-service-for-a-nest-monolith)
- [139: Scenario: design a search indexing pipeline driven by domain events.](#139-scenario-design-a-search-indexing-pipeline-driven-by-domain-events)
- [140: Scenario: design a public API with per-key quotas and usage metering.](#140-scenario-design-a-public-api-with-per-key-quotas-and-usage-metering)
- [141: Scenario: design a job scheduler that runs a report once across 20 replicas.](#141-scenario-design-a-job-scheduler-that-runs-a-report-once-across-20-replicas)
- [142: How do you do a root cause analysis for an outage caused by a message backlog?](#142-how-do-you-do-a-root-cause-analysis-for-an-outage-caused-by-a-message-backlog)
- [143: How do you handle memory growth from a leaked listener or subscription in a long-running Nest service?](#143-how-do-you-handle-memory-growth-from-a-leaked-listener-or-subscription-in-a-long-running-nest-service)
- [144: How do you design a feature flag system for a Nest monolith?](#144-how-do-you-design-a-feature-flag-system-for-a-nest-monolith)
- [145: How do you handle time zones, clocks and ID generation across Nest services?](#145-how-do-you-handle-time-zones-clocks-and-id-generation-across-nest-services)
- [146: How do you choose between a monolith, a modular monolith and microservices for a team?](#146-how-do-you-choose-between-a-monolith-a-modular-monolith-and-microservices-for-a-team)
- [147: How do you measure the health of a Nest system?](#147-how-do-you-measure-the-health-of-a-nest-system)
- [148: How do you test a Nest system for failure, not only for correct behavior?](#148-how-do-you-test-a-nest-system-for-failure-not-only-for-correct-behavior)
- [149: How do you plan capacity and cost for a Nest system on a cloud platform?](#149-how-do-you-plan-capacity-and-cost-for-a-nest-system-on-a-cloud-platform)
- [150: What are the most common system design mistakes teams make with NestJS?](#150-what-are-the-most-common-system-design-mistakes-teams-make-with-nestjs)

---

# Easy Questions (1-50)

## 1: What is a modular monolith in NestJS and why start there?

A modular monolith is one deployable application split into modules with clear boundaries, each owning its own data and public API. NestJS fits this shape well because its module system gives you the boundaries for free. Most teams should start here: you get simple deployment, transactions across features and easy refactoring, and you can extract a module into a service later if one part needs to scale or ship independently.

## 2: How does a NestJS module organize a bounded feature?

A module is a class decorated with `@Module()` that groups controllers, providers and the other modules it needs. A good feature module (for example `billing`) holds everything about billing: its controllers, services, repositories and DTOs. Other features only talk to it through the providers it exports, so the module behaves like a small library with a public API.

```typescript
import { Module } from "@nestjs/common";
import { BillingController } from "./billing.controller";
import { BillingService } from "./billing.service";

@Module({
  controllers: [BillingController],
  providers: [BillingService],
  exports: [BillingService],
})
export class BillingModule {}
```

## 3: What is the role of the root AppModule?

The root module is the composition root of the application. It imports feature modules and global infrastructure such as configuration, logging, database and queue modules, and it is the only place where those pieces are wired together. Keeping it thin makes the system easy to read: you can see every feature and every external dependency in one file, and you can swap infrastructure in tests by building a different root module.

## 4: What are providers and how does Nest's dependency injection container resolve them?

A provider is any class or value that Nest can inject, typically a service, repository or factory. When the app starts, Nest reads the constructor parameter types from metadata emitted by TypeScript (`emitDecoratorMetadata`), finds the matching provider in the module scope, and builds the graph once. A missing provider causes a startup error, which is a useful property: wiring mistakes show up before the server accepts traffic.

## 5: Why is constructor injection preferred over property injection in NestJS?

Constructor injection makes dependencies explicit, so a class's requirements are visible in its signature and easy to replace in tests. Property injection with `@Inject()` on a field hides the dependency and can produce `undefined` if you read it during construction. Constructor injection also works naturally with `Test.createTestingModule` where you pass mocks as providers.

## 6: What does the exports array of a module control?

`exports` decides which providers are visible to modules that import this one. Anything not listed stays private to the module, even if it is registered in `providers`. This is the main tool for keeping boundaries strict in a modular monolith: export the service that other features may call and keep repositories and internal helpers private.

## 7: What is the difference between imports and providers in a module?

`providers` lists the services this module creates and owns. `imports` lists other modules whose exported providers this module wants to use. A common mistake is putting a service in `providers` of two modules, which creates two separate instances. Importing the module that exports the service gives you one shared instance instead.

## 8: What does @Global() do and when is it a bad idea?

`@Global()` makes a module's exports available everywhere without importing it. It suits true cross-cutting infrastructure such as configuration, logging or a database connection. Using it for feature services hides dependencies, makes module boundaries meaningless and turns the module graph into a tangle that is hard to reason about or split later.

## 9: What is the difference between a singleton and a request-scoped provider?

By default every provider is a singleton: Nest creates one instance per application and shares it. A provider with `Scope.REQUEST` gets a new instance for each incoming request, which is useful for per-request context such as the current tenant or user. Request scope has a runtime cost and spreads to every class that depends on it, so use it deliberately.

## 10: What is the responsibility of a controller versus a service?

A controller translates the transport layer into application calls: it reads route params, body and headers, validates input through pipes and returns a response. A service holds the business logic and knows nothing about HTTP. Keeping that split means the same service can be called from an HTTP controller, a queue processor or a microservice handler without change.

## 11: What is a layered architecture in a Nest app?

Layered architecture separates the app into presentation (controllers, gateways), application (use cases or services that orchestrate work), domain (business rules) and infrastructure (database, queues, external APIs). Dependencies point downward, so controllers call services and services call repositories, never the reverse. In Nest this maps to folders inside each feature module and to providers that are injected through interfaces when you need to swap infrastructure.

## 12: What is a DTO and why should input be validated at the edge?

A data transfer object describes the shape of data crossing a boundary, such as an HTTP body or a message payload. Validating at the edge stops malformed data before it reaches business logic, which keeps services simpler and makes errors predictable for clients. In Nest, DTO classes decorated with `class-validator` rules plus a global `ValidationPipe` do this work.

## 13: What is the order of middleware, guards, interceptors, pipes and filters in the request lifecycle?

A request passes through middleware first, then guards, then interceptors on the way in, then pipes that validate and transform parameters, then the route handler. Interceptors also wrap the response on the way out. If anything throws, exception filters turn the error into a response. Knowing this order tells you where to put each concern: authentication in guards, validation in pipes, response shaping in interceptors.

## 14: What is an exception filter used for in system design?

An exception filter catches errors thrown anywhere in the request path and converts them into a consistent response. That is where you map domain errors to HTTP status codes, hide stack traces in production and attach a request ID. A single global filter gives every service in the system the same error contract, which clients and dashboards depend on.

## 15: How do pipes differ from guards?

Guards answer one question: should this request reach the handler at all? Pipes answer a different one: is the input valid and in the form the handler expects? Guards run before pipes, so an unauthorized request is rejected before any validation work happens. Keeping these roles apart makes authorization logic reusable and validation logic testable on its own.

## 16: What is ValidationPipe and where should you configure it?

`ValidationPipe` validates incoming payloads against DTO classes using `class-validator` and transforms them into class instances. Register it once globally in `main.ts` or in a provider with `APP_PIPE`, so every route gets the same behavior. Options such as `whitelist` strip unknown properties and `forbidNonWhitelisted` rejects them, which protects against mass assignment.

```typescript
import { NestFactory } from "@nestjs/core";
import { ValidationPipe } from "@nestjs/common";
import { AppModule } from "./app.module";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    }),
  );
  await app.listen(3000);
}
bootstrap();
```

## 17: What is a dynamic module and when would you create one?

A dynamic module is a module whose providers depend on configuration passed when it is imported, typically through a static method such as `forRoot` or `register`. You use one when a reusable module, such as a database client or a mail sender, needs options from the application. Dynamic modules let one codebase set up the same infrastructure differently for each environment or for each tenant.

## 18: What is the difference between forRoot and forRootAsync?

`forRoot` takes plain options that are known when the module file is evaluated. `forRootAsync` takes a factory that can inject other providers, such as `ConfigService`, so the options can depend on runtime configuration. Use `forRootAsync` whenever the configuration comes from environment variables or a secrets store, because the values are not available at import time.

## 19: What is the ConfigModule and why load environment variables once at startup?

`@nestjs/config` reads environment variables, optionally from `.env` files, and exposes them through `ConfigService`. Loading once at startup and validating the result means the process fails fast when a required setting is missing, instead of failing later on the first request that needs it. Reading `process.env` directly all over the code makes configuration hard to test and easy to get wrong.

## 20: Why does a service need a health check endpoint, and what does Terminus provide?

Load balancers, orchestrators and uptime monitors call health endpoints to decide whether an instance should receive traffic or be restarted. `@nestjs/terminus` provides a `HealthCheckService` and indicators for things like database connectivity and memory use. Separate liveness (the process is alive) from readiness (dependencies are reachable), because restarting a pod whose database is down rarely helps.

## 21: What is an API gateway in the context of Nest services?

An API gateway is the single entry point that clients call, and it routes requests to the right internal service. It typically handles TLS termination, authentication, rate limiting and request logging, so each downstream service does not repeat that work. In a Nest system the gateway is usually a Nest HTTP app that calls internal services over HTTP, gRPC or a message transport.

## 22: What are microservices in NestJS, and how do they differ from a monolith deployment?

A Nest microservice is an application created with `NestFactory.createMicroservice` that receives messages over a transport instead of HTTP. Each microservice has its own process, its own deployment and ideally its own database. The benefit is independent scaling and release cadence. The cost is network calls, partial failures and harder transactions, so you split only when the team or the load justifies it.

## 23: What is a transport in NestJS microservices?

A transport is the wire protocol that carries messages between Nest microservices and their clients. Nest ships transporters for TCP, Redis, NATS, Kafka, RabbitMQ, gRPC and MQTT. The choice affects delivery guarantees, ordering, throughput and operational cost, so it is a system design decision, not only a coding detail.

## 24: What is the difference between message patterns and event patterns?

A message pattern is request-response: the caller sends a message and waits for a reply, usually through `client.send()` and `@MessagePattern()`. An event pattern is fire-and-forget: the producer emits an event with `client.emit()` and `@EventPattern()` handles it, with no reply. Use messages when the caller needs an answer, and events when other services only need to react to something that already happened.

```typescript
// Producer side
this.client.send<Invoice>('billing.create-invoice', dto); // request-response, returns Observable
this.client.emit('order.placed', { orderId }); // event, no reply

// Consumer side
@MessagePattern('billing.create-invoice')
createInvoice(@Payload() dto: CreateInvoiceDto) { /* ... */ }

@EventPattern('order.placed')
handleOrderPlaced(@Payload() data: { orderId: string }) { /* ... */ }
```

## 25: What is the difference between synchronous request-response and asynchronous messaging?

In synchronous communication the caller waits, so a slow or failing downstream service slows or breaks the caller. Asynchronous messaging puts a broker between them, so the producer can finish its work and move on while consumers catch up. Async improves resilience and absorbs spikes, but it adds eventual consistency, duplicate delivery risk and the need to observe queue depth.

## 26: What is idempotency, and why does it matter for APIs built in NestJS?

An operation is idempotent when running it twice has the same effect as running it once. Clients retry after timeouts, load balancers retry after resets and message brokers redeliver, so any state-changing endpoint or consumer can see the same request twice. Make writes idempotent with a client-supplied key stored alongside the result, or with a unique constraint on a business identifier.

## 27: What is a queue used for in a Nest back end?

A queue holds work that should happen later or somewhere else, such as sending emails, generating PDFs or calling a slow third party. The HTTP handler enqueues a job and returns `202 Accepted`, and a worker processes it. This keeps request latency low, smooths traffic spikes and lets you scale workers independently of the API.

## 28: What is caching, and where would you add it in a Nest request path?

A cache stores the result of expensive work so the next request can skip it. In Nest you can cache at the HTTP layer with an interceptor, inside services around repository calls, or in front of an external API. Cache the data that is read often and changes rarely, and decide up front how long a stale value is acceptable.

## 29: What is rate limiting, and how does the throttler fit in?

Rate limiting caps how many requests a client can make in a time window, which protects the service from abuse and accidental floods. The `@nestjs/throttler` package provides a `ThrottlerModule` and a guard that applies the limit per client key, by default the IP address. For a fleet of instances, the counters must live in a shared store such as Redis, or each instance enforces its own limit.

## 30: What is the difference between horizontal and vertical scaling for a Nest app?

Vertical scaling gives one instance more CPU and memory. Horizontal scaling runs more instances behind a load balancer. Node.js runs one event loop per process, so a single Nest process uses one CPU core for JavaScript; horizontal scaling (one process per core or per container) is usually the path to throughput.

## 31: Why must a Nest HTTP server be stateless to scale horizontally?

If an instance keeps session data, job state or caches only in memory, a request routed to another instance will miss that state. Stateless instances can be added, removed and restarted freely. Move sessions to a shared store such as Redis, keep uploads in object storage, and treat in-process caches as an optimization that can be empty at any time.

## 32: What is graceful shutdown, and how do you enable it in Nest?

Graceful shutdown lets an instance finish in-flight requests and close connections before it exits, which avoids dropped requests during deploys and scale-downs. Call `app.enableShutdownHooks()` so Nest listens for `SIGTERM` and `SIGINT`, then use the lifecycle hooks `onModuleDestroy`, `beforeApplicationShutdown` and `onApplicationShutdown` to close queues, consumers and database pools.

```typescript
const app = await NestFactory.create(AppModule);
app.enableShutdownHooks();
await app.listen(3000);
```

## 33: What does a production Dockerfile for a Nest app look like?

A good image uses a multi-stage build: install all dependencies and run `nest build` in a builder stage, then copy only `dist`, the production `node_modules` and `package.json` into a slim runtime image. Run as a non-root user, set `NODE_ENV=production`, and start the app with `node dist/main.js` directly rather than through `npm start`, so signals reach the Node process and graceful shutdown works.

## 34: Why use structured logs in a Nest service?

Structured logs are JSON objects with fixed fields such as level, timestamp, request ID, tenant and duration. They can be indexed and queried in log platforms, which makes incidents easier to trace across services. Plain text lines are fine for local development, but production logs should be machine-readable, and secrets and personal data should be redacted before they are written.

## 35: How do you replace the default Logger in Nest?

Nest uses its own `Logger` class by default. You can pass a custom logger to `NestFactory.create(AppModule, { logger })`, or implement `LoggerService` and plug in a library such as `pino` through a wrapper. Doing this at bootstrap means every framework message and every application log goes through the same pipeline.

## 36: What role does OpenAPI documentation play in system design?

OpenAPI documentation is a machine-readable contract for an HTTP API. The `@nestjs/swagger` package generates it from decorators and DTO classes, which keeps the docs close to the code. Teams use the generated spec to generate clients, run contract tests and review API changes, so it becomes part of how services agree on interfaces.

## 37: What does the CQRS pattern separate, and when is it overkill?

CQRS separates write operations (commands that change state) from read operations (queries that return data), often with different models and storage. It helps when reads and writes have very different shapes or scale, or when the domain has rich rules. For simple CRUD features, a plain service with a repository is simpler and should be the default.

## 38: What is the application service or use case layer in clean architecture?

A use case is one application-level action, such as "place order" or "cancel subscription". It loads domain objects, applies rules, saves results and publishes events. Keeping use cases in their own classes, separate from controllers and from ORM code, makes business flows testable without HTTP or a database and lets the same flow run from an API, a queue or a scheduled job.

## 39: What is a repository in a Nest application?

A repository is an abstraction over data storage that exposes domain-oriented methods such as `findOrdersByCustomer` instead of raw queries. In Nest you define it as an interface, then provide a concrete implementation for TypeORM, Prisma or another ORM. Services depend on the interface, so tests can swap in an in-memory version.

## 40: What is the difference between a domain entity and an ORM model?

A domain entity holds business state and rules, such as "an order cannot ship before it is paid". An ORM model is a persistence shape tied to tables and columns. Mixing them is convenient at first but makes business rules depend on database details. Many teams map between the two in the repository, which costs some code but keeps the domain portable.

## 41: How do Nest apps handle different configurations for development, staging and production?

Keep one codebase and vary behavior through environment variables, validated at startup with a schema, and load per-environment files only for defaults. Never bake secrets into images or commit `.env` files with real values. Each environment gets its own database, queues and third-party keys, and the same image should run in all of them, so only configuration changes between environments.

## 42: Why does blocking the event loop hurt a Nest server?

Node.js runs JavaScript on one thread, so a long synchronous loop, such as parsing a huge JSON file or hashing in a tight loop, stops every other request on that process. Health checks may also time out, and the load balancer may pull the instance. Keep request handlers short, move CPU-heavy work to worker threads or a queue, and monitor event loop lag.

## 43: Why should background workers run as separate processes from the HTTP API?

A worker that processes queue jobs can be CPU-heavy, memory-heavy or slow, and mixing it into the API process lets it hurt request latency. Running workers as separate deployments lets you scale each role on its own metric, such as queue depth for workers and request rate for the API. Nest supports this by creating an application context from the same modules without listening on a port.

```typescript
import { NestFactory } from "@nestjs/core";
import { WorkerModule } from "./worker.module";

async function bootstrap() {
  const app = await NestFactory.createApplicationContext(WorkerModule);
  app.enableShutdownHooks();
}
bootstrap();
```

## 44: Why does the database connection pool matter when you scale Nest instances?

Each instance opens its own pool, so ten instances with a pool of 20 connections open 200 connections to the database. Databases have hard connection limits and each connection costs memory. Size each pool deliberately, put a pooler such as PgBouncer or RDS Proxy in front of Postgres when instance counts grow, and count workers as well as API instances.

## 45: What is backpressure, and where does it show up in a Nest system?

Backpressure is the signal that tells a producer to slow down when a consumer cannot keep up. Without it, queues grow without bound and memory runs out. In a Nest system it appears as bounded queues, concurrency limits on workers, `429` responses from the API and streams that pause when the writer is slow.

## 46: Why set timeouts on outbound calls from a Nest service?

Without a timeout, a call to a hung dependency holds a request handler, a socket and often a database connection until the client gives up. Set explicit timeouts on HTTP clients, gRPC calls and database queries, and make sure they are shorter than the timeout your own clients expect. Timeouts turn a slow dependency into a fast, visible failure that can be retried or degraded.

## 47: What is a retry, and why must it be paired with idempotency?

A retry repeats a failed call, which helps with transient errors such as network resets or brief overloads. The danger is that the first attempt might have succeeded even though the caller saw a failure, so a retry can charge a card twice. Retry only operations that are idempotent, use exponential backoff with jitter, and cap the number of attempts.

## 48: What does the Nest CLI contribute to a team workflow?

The `nest` CLI generates modules, controllers, services and resources with the expected file layout, and it builds and runs projects with the right compiler settings. In a team it keeps the module structure consistent, which matters more as the codebase grows. Using `nest generate` for new features also makes it obvious where a feature's boundary begins.

## 49: What is the difference between synchronous and asynchronous service communication for a Nest system?

Synchronous calls, such as HTTP or gRPC, give the caller an immediate answer but couple its availability to the callee. Asynchronous messages decouple timing and failure, but the caller only gets an acknowledgment that the message was accepted, and the outcome arrives later. Choose synchronous calls for queries and checks the caller needs now, and asynchronous events for side effects.

## 50: What is a bounded context, and how does it map to a Nest module?

A bounded context is a part of the business with its own language, rules and data. The best Nest module boundaries follow bounded contexts, so the `billing` module owns invoices and payment rules while `catalog` owns products. Naming and boundaries become stable, and the module becomes a natural candidate for extraction into a service if needed.

# Moderate Questions (51-100)

## 51: How do you enforce module boundaries so one module cannot reach into another's internals?

Nest does not stop a file in one module from importing a file from another module, so the rule has to come from convention and tooling. Expose only the module's public service and types through an `index.ts` barrel, and export only what other modules should call. Then add a lint rule such as `eslint-plugin-boundaries` or `@nx/enforce-module-boundaries` that fails the build when code imports from a path outside the public surface.

## 52: How do you design a module's public API?

Treat the module like a package. Export the service interface, the command and query types and the event classes from one entry file, and keep entities, repositories and helpers private. Other modules then depend on stable types instead of internal classes, so you can change the inside of billing without touching checkout.

## 53: How do you use dependency inversion with an injection token for a repository interface?

Define an abstract contract, then bind an implementation to a token in the module. A token can be a class, a string or a symbol. Using a symbol avoids name collisions and keeps the interface type-only at runtime.

```typescript
// orders.repository.ts
export interface OrdersRepository {
  save(order: Order): Promise<void>;
  findById(id: string): Promise<Order | null>;
}
export const ORDERS_REPOSITORY = Symbol('ORDERS_REPOSITORY');

// orders.module.ts
@Module({
  providers: [
    OrdersService,
    { provide: ORDERS_REPOSITORY, useClass: TypeOrmOrdersRepository },
  ],
  exports: [OrdersService],
})
export class OrdersModule {}

// orders.service.ts
constructor(@Inject(ORDERS_REPOSITORY) private readonly orders: OrdersRepository) {}
```

## 54: How do you structure a hexagonal (ports and adapters) module in Nest?

The domain and application code sit in the center and define ports, which are interfaces for things they need (storage, payments, email) or offer (use cases). Adapters live at the edge: HTTP controllers and queue consumers drive the use cases, and infrastructure classes implement the outbound ports. In Nest, the ports are injection tokens, the adapters are providers, and the wiring happens in the module file.

## 55: How do you organize clean architecture folders in a Nest feature?

A common layout for one feature is `domain/` (entities and rules, no framework imports), `application/` (use cases and ports), `infrastructure/` (ORM repositories, external clients) and `interface/` (controllers, DTOs, gateways). The rule to enforce is that `domain` imports nothing from Nest, TypeORM or HTTP. Keeping the framework out of the center makes the core testable with plain unit tests.

## 56: When does a Nest app need CQRS, and what does the CQRS module model?

Reach for the `@nestjs/cqrs` module when commands and queries have clearly different models, when reads need a denormalized view, or when many side effects follow one write. It models three things: commands (intent to change state), queries (requests for data) and events (facts that already happened). Each has a bus and handlers, so features stay decoupled from each other.

## 57: How do you dispatch a command and get a result with the CQRS module?

Inject `CommandBus`, send a command object and await the result. The handler class is decorated with `@CommandHandler` and implements `ICommandHandler`. Returning an identifier from the handler is a common pattern, because the controller then knows what to return to the client.

```typescript
export class PlaceOrderCommand {
  constructor(
    public readonly customerId: string,
    public readonly sku: string,
  ) {}
}

@CommandHandler(PlaceOrderCommand)
export class PlaceOrderHandler implements ICommandHandler<
  PlaceOrderCommand,
  string
> {
  constructor(private readonly orders: OrdersRepository) {}

  async execute(cmd: PlaceOrderCommand): Promise<string> {
    const order = Order.place(cmd.customerId, cmd.sku);
    await this.orders.save(order);
    return order.id;
  }
}

// controller
const id = await this.commandBus.execute<PlaceOrderCommand, string>(
  new PlaceOrderCommand(dto.customerId, dto.sku),
);
```

## 58: How do you publish domain events with the CQRS EventBus?

After a state change, the handler or the aggregate publishes an event through `EventBus`, and one or more `@EventsHandler` classes react to it. Event handlers run in the same process, so a failing handler does not undo the command that already committed. Make handlers idempotent, and send slow or unreliable side effects through a queue instead of doing them inline.

## 59: How do you set up a hybrid app with HTTP and a microservice transport in the same process?

A hybrid app is one Nest application that listens for HTTP and also accepts messages from a transport. Call `connectMicroservice` on the HTTP app, then `startAllMicroservices`, then `listen`. This is useful during a migration, when one process serves an existing REST API and also handles events from a new broker.

```typescript
import { NestFactory } from "@nestjs/core";
import { MicroserviceOptions, Transport } from "@nestjs/microservices";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.connectMicroservice<MicroserviceOptions>({
    transport: Transport.TCP,
    options: { host: "0.0.0.0", port: 4001 },
  });
  await app.startAllMicroservices();
  await app.listen(3000);
}
bootstrap();
```

## 60: How do you connect Nest services over TCP, and what are its limits?

The TCP transport is built into Nest and needs no broker, so it is the quickest way to try service-to-service messaging in development. The client uses `ClientsModule.register` with the host and port of the target. Its limits are that there is no persistence, no built-in load balancing across many instances, and no retry if the consumer is down, so it suits internal, low-stakes calls or local setups.

## 61: How do you use the Redis transport, and what delivery guarantees does it give?

The Redis transport uses Redis pub/sub, so it is simple to run if Redis is already in the stack. Pub/sub delivers a message only to subscribers connected at that moment, so a consumer that is down misses events. Use it for notifications that can be lost or re-derived, and use Redis Streams or a real broker when you need durable delivery.

## 62: How do you use the NATS transport, and when is it a good fit?

NATS is a lightweight messaging system with low latency and easy clustering. Nest's NATS transport connects with a list of server URLs and supports the same message and event patterns as other transports. Core NATS is at-most-once, so it fits fast internal messaging, and JetStream adds persistence and replay when you need them.

## 63: How do you use Kafka with Nest, and how do consumer groups work?

Kafka stores events in ordered partitions, and a consumer group shares the partitions among its members. Configure the Kafka transport with brokers and a `consumer.groupId`, and the messages for a partition arrive in order to one consumer in the group. Choose the message key carefully, because all events with the same key land in the same partition and keep their order.

```typescript
app.connectMicroservice<MicroserviceOptions>({
  transport: Transport.KAFKA,
  options: {
    client: { brokers: ["kafka-1:9092", "kafka-2:9092"], clientId: "billing" },
    consumer: { groupId: "billing-consumers" },
  },
});
```

## 64: How do you use RabbitMQ with Nest, and what is the acknowledgement model?

The RabbitMQ transport (`Transport.RMQ`) publishes to queues and routes messages to consumers. With `noAck: false`, the consumer must acknowledge each message after successful processing, and unacknowledged messages are redelivered if the consumer dies. Use `RmqContext` in the handler to reach the channel and message, and acknowledge only after the side effect has committed.

```typescript
@EventPattern('invoice.requested')
async handle(@Payload() data: InvoiceDto, @Ctx() ctx: RmqContext) {
  await this.billing.issue(data);
  const channel = ctx.getChannelRef();
  channel.ack(ctx.getMessage());
}
```

## 65: How do you use gRPC with Nest, and how does it fit with .proto files?

The gRPC transport builds a service from a `.proto` file that defines messages and services, so the contract is shared by all languages. Configure the server with `Transport.GRPC`, `package` and `protoPath`, then implement methods with `@GrpcMethod`. Clients use `ClientGrpc` from the generated service definition, which gives strong typing across services.

## 66: How do you choose between gRPC and REST for internal service calls?

gRPC uses HTTP/2, binary Protocol Buffers and generated clients, which gives lower overhead and a strict contract. REST over JSON is easier to debug with curl, works with any client and is easier for external partners. A reasonable split is gRPC for high-volume internal calls that benefit from streaming and strict types, and REST for public APIs and browser clients.

## 67: How do you build an API gateway in Nest that proxies to services?

Create a Nest HTTP app that registers clients for each downstream service, then exposes routes that forward or compose calls. Keep routing logic thin: the gateway handles authentication, rate limiting, request IDs and response aggregation, and leaves business rules to the services. Avoid putting domain logic in the gateway, or it becomes a distributed monolith that every team has to change.

## 68: Where should authentication happen in a system with a gateway and several services?

Verify the user's identity once at the gateway, then pass a signed token or claims to downstream services. Each service still checks authorization for its own resources, because a gateway cannot know every ownership rule. For service-to-service calls, use separate credentials such as mTLS or service tokens, so an internal caller is not treated as an end user.

## 69: How do guards work, and how do you attach role checks with metadata?

A guard implements `CanActivate` and returns true or false, or throws, to decide whether the request continues. You attach role metadata to a handler with `SetMetadata` or a custom decorator, then read it in the guard through `Reflector`. This keeps the authorization rule in one place and the route declarations readable.

```typescript
export const ROLES_KEY = "roles";
export const Roles = (...roles: string[]) => SetMetadata(ROLES_KEY, roles);

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private readonly reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const required = this.reflector.getAllAndOverride<string[]>(ROLES_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);
    if (!required) return true;
    const { user } = context.switchToHttp().getRequest();
    return required.some((role) => user?.roles?.includes(role));
  }
}
```

## 70: How do interceptors help with cross-cutting concerns?

An interceptor wraps the handler, so it can measure duration, map the response shape, add headers or cache results. Because it runs around the handler, one class covers every route it is applied to. Use interceptors for timing, response envelopes and caching, and keep business decisions out of them.

## 71: How do you add a request ID and propagate it across services?

Read an incoming `x-request-id` header or generate a UUID in a middleware or interceptor, store it in `AsyncLocalStorage` so any code can read it, and add it to every log line and outgoing request. Pass the same value in message headers or gRPC metadata so a single user action can be traced across services. This is the cheapest debugging tool a distributed system can have.

## 72: How do you add a background queue with @nestjs/bullmq?

Register the Redis connection with `BullModule.forRoot`, declare queues with `BullModule.registerQueue`, and inject a `Queue` with `@InjectQueue`. Producers call `queue.add` with a job name and payload, and a class extending `WorkerHost` with `@Processor` handles the jobs. The API returns quickly, and workers can run in a separate process with their own concurrency settings.

```typescript
@Module({
  imports: [
    BullModule.forRoot({ connection: { host: "redis", port: 6379 } }),
    BullModule.registerQueue({ name: "emails" }),
  ],
})
export class MailModule {}

@Processor("emails")
export class EmailProcessor extends WorkerHost {
  constructor(private readonly mailer: MailerService) {
    super();
  }

  async process(job: Job<{ to: string; body: string }>) {
    await this.mailer.send(job.data.to, job.data.body);
  }
}
```

## 73: How do you make BullMQ jobs idempotent and handle retries with backoff?

Pass `attempts` and a `backoff` option when adding a job, such as exponential backoff, so transient failures wait longer before each retry. Because a job can run more than once after a crash, the handler must be idempotent: store a processed key in the database, or use a deterministic job ID so duplicates are rejected. Throw an error to trigger a retry, and return normally only when the work is truly done.

## 74: How do you handle failed jobs in BullMQ?

Jobs that exhaust their attempts move to a failed set, where you can inspect the reason and re-run them. Set `removeOnFail` with a retention limit so Redis does not grow forever, and alert when the failed count rises. For jobs that need a human or a separate fix, move the payload into a dead letter queue with the error attached.

## 75: How do you use the cache module with Redis?

The cache module from `@nestjs/cache-manager` provides a `CACHE_MANAGER` token you inject into services. Configure a Redis store in the module options so the cache is shared by all instances. Use keys that include the tenant and version, such as `tenant:42:product:9:v2`, so different users and schema changes never read each other's entries.

## 76: What cache invalidation strategies work well with Nest and Redis?

The two common options are time-based expiry (TTL) and explicit invalidation when the source changes. TTLs are simple and bound how stale data can get, so they are the default. Explicit invalidation, such as deleting `product:9` after an update, gives fresher reads but needs every write path to know about the cache. Combine them: a TTL as a safety net plus deletes in the write path.

## 77: How do you structure configuration per environment with ConfigModule and schema validation?

Load the environment once with `ConfigModule.forRoot`, validate it with a schema, and expose typed sections through small factories, such as `database` or `queue`. Services read `ConfigService` or typed config objects, never `process.env`. Defaults belong in code only for safe values, and secrets are injected by the platform, not stored in the repository.

## 78: How do you validate environment variables at startup and fail fast?

Pass a `validate` function to `ConfigModule.forRoot`. It receives the raw environment and returns a typed object or throws. A bad or missing value stops the process before it starts listening, so a broken deploy fails in the rollout rather than during traffic.

```typescript
import { plainToInstance } from "class-transformer";
import { IsNumber, IsString, validateSync } from "class-validator";

class EnvVars {
  @IsString() DATABASE_URL: string;
  @IsNumber() PORT: number;
}

export function validateEnv(config: Record<string, unknown>) {
  const env = plainToInstance(EnvVars, config, {
    enableImplicitConversion: true,
  });
  const errors = validateSync(env);
  if (errors.length) throw new Error(errors.toString());
  return env;
}

ConfigModule.forRoot({ isGlobal: true, validate: validateEnv });
```

## 79: How do you implement multi-tenancy in a Nest app?

Decide the isolation model first. A shared database with a `tenant_id` column on every table is cheapest but relies on every query filtering correctly. A schema per tenant or a database per tenant isolates data better and costs more to operate. In Nest, resolve the tenant from the host or a token in a guard, then pass it to repositories, so the filter is applied in one place.

## 80: How do you pass tenant context through the app without leaking it between requests?

Store the tenant in `AsyncLocalStorage` set by a middleware or interceptor for the duration of one request. This avoids request-scoped providers, which spread to every dependent class and slow the app. Read the tenant only through one accessor, and add an integration test that two concurrent requests for different tenants never see each other's data.

```typescript
import { AsyncLocalStorage } from "node:async_hooks";

export const tenantStorage = new AsyncLocalStorage<{ tenantId: string }>();

@Injectable()
export class TenantMiddleware implements NestMiddleware {
  use(req: Request, _res: Response, next: NextFunction) {
    const tenantId = String(req.headers["x-tenant-id"] ?? "");
    tenantStorage.run({ tenantId }, () => next());
  }
}
```

## 81: How do you write unit tests for a Nest service?

Use `Test.createTestingModule` with the service under test and mock providers for its dependencies, then call the methods directly. Unit tests should not start the HTTP server or touch a database, so they stay fast and focused on business rules. Build the mocks from the repository interface, so a change to that contract breaks the test at compile time.

```typescript
const repo: jest.Mocked<OrdersRepository> = {
  save: jest.fn(),
  findById: jest.fn(),
};

const moduleRef = await Test.createTestingModule({
  providers: [OrdersService, { provide: ORDERS_REPOSITORY, useValue: repo }],
}).compile();

const service = moduleRef.get(OrdersService);
```

## 82: How do you write integration tests for a Nest app with a real database?

Start the app with `app.createNestApplication()` in the test, call endpoints with `supertest`, and run against a real database in a container, such as Postgres from Testcontainers. Reset state between tests with transactions or truncation. These tests catch problems that mocks hide, such as wrong SQL, missing migrations and validation mismatches.

```typescript
const app = moduleRef.createNestApplication();
app.useGlobalPipes(new ValidationPipe({ whitelist: true }));
await app.init();

await request(app.getHttpServer())
  .post("/orders")
  .send({ customerId: "c1", sku: "A-1" })
  .expect(201);
```

## 83: What does a testing strategy look like for a modular monolith?

Most tests should be unit tests of use cases and domain rules, a smaller layer of integration tests per module against a real database, and a few end-to-end tests that cover the critical user flows through HTTP. Keep the pyramid shape, because end-to-end tests are slow and flaky. Each module's tests should only use its public API, which also verifies the boundaries.

## 84: How do you test microservice consumers and producers?

For consumers, call the handler method directly with a payload and check the side effects, which is a unit-level test. For the transport itself, start the microservice in a test with the same transport in a test container and send a message through a `ClientProxy`. For producers, assert that the right pattern and payload are emitted, and keep a contract test for the message shape shared by both sides.

## 85: How do you run database migrations safely in a Nest deployment?

Run migrations as a separate step in the deployment pipeline, before the new code receives traffic, instead of at app startup, where every replica would race to run them. Use expand and contract changes: add new columns or tables first, deploy code that writes both, backfill, then remove the old structure in a later release. That keeps the previous version of the app working during a rolling deploy.

## 86: How do you deploy a Nest app behind a load balancer with health checks?

Expose a readiness endpoint that checks the dependencies the instance needs and a liveness endpoint that only checks the process. Point the load balancer at readiness, so instances that cannot serve traffic receive none. Combine this with graceful shutdown and a rolling deploy strategy, so each new instance is ready before an old one stops.

## 87: How do you handle long-running work so HTTP requests do not time out?

Return `202 Accepted` with a job ID, do the work in a queue worker, and let the client poll a status endpoint or receive a webhook or WebSocket message when it finishes. Store the job state in the database so a client can check it after a restart. Avoid keeping an HTTP connection open for work that takes more than a few seconds, because proxies and clients will time out first.

## 88: How do you implement the outbox pattern in a Nest service?

When a business change and an event must both happen, write the event into an `outbox` table in the same database transaction as the change. A separate relay process reads unsent rows, publishes them to the broker and marks them sent. Because both writes commit together, you never publish an event for a change that was rolled back, and you never lose one that was committed.

```typescript
await this.dataSource.transaction(async (tx) => {
  await tx.getRepository(Order).save(order);
  await tx.getRepository(OutboxEvent).save({
    type: "order.placed",
    payload: { orderId: order.id },
  });
});
```

## 89: How do you implement a saga in Nest for a multi-service workflow?

A saga breaks one business transaction into local steps, each in one service, and defines a compensating action for each step. In an orchestrated saga, one coordinator service (often a use case with a state record) calls each step and runs the compensations in reverse if a later step fails. Keep the saga state in the database so the coordinator can resume after a crash, and make every step and compensation idempotent.

## 90: How do you debug a slow Nest endpoint in production?

Start with the request timeline: trace spans from OpenTelemetry show time spent in the handler, database and downstream calls. Check slow query logs and connection pool wait time, since pool exhaustion often looks like slow handlers. If the whole process is slow, measure event loop delay with `monitorEventLoopDelay` from `node:perf_hooks` to find blocking code.

## 91: How do you detect and handle a memory leak in a Nest service?

Look for memory that rises across garbage collection cycles and does not fall after load drops. Common causes are unbounded in-memory caches or maps, listeners added on every request, and subscriptions that are never closed. Take heap snapshots with the inspector or a tool such as `clinic`, compare them under load, and fix the growing structure rather than only raising the memory limit.

## 92: How do you choose the data access layer for a Nest service?

The ORM choice matters less than the boundary around it. TypeORM and Prisma both work well with Nest, and Drizzle suits teams that want SQL close to the surface. Pick the one your team can operate, hide it behind repositories, and test repositories against a real database. Changing the ORM later is much easier when services never import ORM types directly.

## 93: How do you version an API in Nest?

Nest supports URI, header and media type versioning through `app.enableVersioning`. URI versioning (`/v1/orders`) is the most visible and easiest to route at a gateway. Whatever you choose, keep breaking changes out of the existing version, add new fields as optional, and remove old versions only after clients have migrated.

```typescript
app.enableVersioning({ type: VersioningType.URI, defaultVersion: "1" });
```

## 94: How do you handle file uploads in a Nest service design?

Streaming uploads through the API server ties up memory and connections and makes scaling harder. A common design is to return a presigned URL for object storage, let the client upload directly, then receive a webhook or event when the file is stored. When the server must accept the file, use `FileInterceptor` with a size limit and stream the data to storage instead of keeping it in memory.

## 95: How do you use WebSocket gateways in Nest and scale them across instances?

A `@WebSocketGateway` class handles connections and messages with `@SubscribeMessage`. Each instance only knows the sockets connected to it, so a message sent on one instance must reach clients on others. Use a shared adapter, such as the Socket.IO Redis adapter, so broadcasts fan out through Redis to every instance.

## 96: How do you run scheduled jobs in Nest without running them on every replica?

`@nestjs/schedule` with `@Cron` runs in every process, so ten replicas run the same report ten times. Either run schedules in a single dedicated worker deployment, or use a distributed lock in Redis before the job body runs. A queue scheduler in BullMQ is another option, because the queue ensures one job is picked up per scheduled run.

## 97: How do you structure error handling with a global exception filter?

Throw domain errors from services, map them to HTTP responses in one exception filter, and return a fixed error shape such as `code`, `message`, `requestId` and `details`. Clients can then branch on `code` rather than parse messages. Log server errors with the stack trace and return only the safe message to the caller.

## 98: What does request-scoped injection cost, and when is it worth it?

A request-scoped provider is instantiated per request, and every provider that injects it becomes request-scoped too, which is called scope bubbling. The result is extra allocation and slower dispatch on hot paths. Use it for small amounts of per-request state that cannot be passed as arguments, and consider `AsyncLocalStorage` when the context is only read in a few places.

## 99: How do you add observability with OpenTelemetry to a Nest app?

Start the OpenTelemetry SDK with auto-instrumentation before Nest is imported, so HTTP, database and client calls are instrumented automatically. Export traces and metrics to a collector, and add custom spans around expensive use cases. Correlate traces with logs through the trace ID, so an alert can lead directly to the relevant request.

## 100: How do you implement pagination in a Nest API for large collections?

Offset pagination (`page` and `limit`) is simple, but deep pages get slower and rows can shift between requests. Cursor pagination, which passes the last seen sort key, stays fast and stable for large, changing lists. Cap the page size on the server, validate it in a DTO, and document the response envelope with the next cursor.

# Advanced Questions (101-150)

## 101: How does Nest's DI container resolve providers, and how do you break a dependency cycle?

Nest builds a graph of providers per module at startup, resolving each constructor's parameter tokens and instantiating providers in dependency order. A cycle, where A needs B and B needs A, cannot be built in that order and fails at startup with an error. The real fix is to move the shared logic into a third provider, or to replace one direct call with an event, rather than to hide the cycle.

## 102: How do forwardRef and circular module imports work, and when should you avoid them?

`forwardRef` lets two modules import each other, or lets two providers depend on each other, by deferring the reference until both classes are defined. It fixes the load-order problem for files that import each other, but it also means the module graph has a cycle. Treat it as a smell: a cycle usually means two features should be one module, or the dependency should go through an event.

## 103: What does the request lifecycle order imply for system design?

Middleware runs first, then guards, then interceptors before the handler, then pipes, then the handler, then the interceptors on the way out, and exception filters on errors. This means a guard can reject a request before any validation or interceptor cost, and a body parsing middleware runs before anything that reads the body. Design rate limiting and authentication to sit early, and expensive transforms late, so rejected requests cost the least.

## 104: How does the choice between the Express and Fastify adapters affect a design?

Both adapters run the same Nest code, but the underlying HTTP layer differs in throughput, plugin ecosystem and middleware compatibility. Fastify is often faster for JSON-heavy APIs, while Express has the larger ecosystem of middleware. Switching later is possible but touches code that uses platform-specific request and response objects, so keep those types out of services and decide early.

## 105: What is the performance cost of request-scoped providers, and how do you avoid scope bubbling?

Each request creates new instances of the scoped provider and every provider that depends on it, which adds allocation, garbage collection pressure and latency on hot routes. Scope bubbling is the spread of this cost up the graph until most of the app is request-scoped. Avoid it by keeping request context in function arguments or `AsyncLocalStorage`, and by keeping scoped providers at the edge.

## 106: How do you design a multi-tenant system to isolate noisy neighbors?

Give each tenant limits on request rate, concurrent jobs and queue share, so one tenant cannot consume the whole system. In practice this means per-tenant rate limit keys, separate queues or priority classes for large tenants, and database quotas or separate pools for the biggest customers. Measure usage per tenant, because you cannot isolate what you do not observe.

## 107: How do you design for at-least-once versus exactly-once delivery with message transports?

Most brokers, including Kafka, RabbitMQ and BullMQ, guarantee at-least-once delivery, so a consumer must handle duplicates. Exactly-once effects are achieved by combining at-least-once delivery with idempotent handlers, such as recording processed message IDs in the same transaction as the side effect. True exactly-once processing across a broker and a database usually reduces to this pattern rather than a broker setting.

## 108: How do you handle poison messages and dead letter queues across transports?

A poison message fails every time it is processed and blocks or loops the queue. Set a maximum number of attempts, then move the message to a dead letter queue with the error and the original metadata. RabbitMQ supports dead letter exchanges natively, Kafka usually uses a separate retry or DLQ topic written by the consumer, and BullMQ moves exhausted jobs to a failed set.

## 109: How do you handle ordering when consuming Kafka partitions in Nest?

Kafka only orders messages within a partition, and a consumer processes one partition's messages in sequence. Set the message key to the entity that needs ordering, such as the order ID, so related events share a partition. Handle concurrency at the partition level, because processing messages from the same key in parallel breaks the order even if the broker preserved it.

## 110: How do you size and tune BullMQ concurrency and rate limits?

The worker `concurrency` option sets how many jobs one process runs at once, and total throughput is concurrency times the number of workers, capped by downstream limits. Use the queue rate limiter for APIs with quotas, so you do not get banned by the third party. Measure job duration and database pool usage before raising concurrency, because more parallel jobs can exhaust connections and slow the whole system.

## 111: How do you design a rate limiter that works across multiple Nest instances?

An in-memory counter gives each instance its own limit, so a client that hits different instances gets more requests than allowed. Store counters in Redis with an atomic increment and expiry, or use a sliding window algorithm to smooth bursts. Decide what happens when Redis is down: fail open to protect availability, or fail closed to protect the backend, and document the choice.

## 112: How do you protect a service from a thundering herd when a cache entry expires?

When a hot key expires, many requests miss at once and all hit the database. Mitigate with request coalescing, where one request computes the value while others wait for it, or with early refresh, where a background job renews the value before it expires. Adding a small random jitter to TTLs prevents many keys from expiring together.

## 113: How do you handle partial failures in a chain of microservice calls?

Set a timeout on each call, retry only idempotent calls with a bounded budget, and degrade gracefully when an optional dependency is down. For example, the product page can show prices without recommendations if the recommendation service fails. Track the deadline across the whole chain, so a caller does not wait longer than its own client is willing to wait.

## 114: How do you implement a circuit breaker around a Nest client?

A circuit breaker counts recent failures for a dependency and, above a threshold, fails calls immediately for a cooldown period instead of waiting for timeouts. After the cooldown it lets a few trial calls through. Libraries such as `opossum` implement this, and you wrap the client call with it, so the rest of the service sees a fast, explicit error and can fall back.

## 115: How do you design authentication and authorization across services?

Authenticate users at the edge with short-lived tokens, such as JWTs signed by an identity provider, and verify signatures locally in each service. Authorization rules for resources belong in the service that owns the data, using scopes or roles from the token and checks against the resource. Service-to-service calls use their own identity, for example mTLS or workload tokens, so you can tell who is calling and limit what each caller can do.

## 116: How do you prevent injection and mass assignment in a Nest API design?

Validate every input with a DTO and a global `ValidationPipe` using `whitelist` and `forbidNonWhitelisted`, so unexpected fields are rejected rather than copied into entities. Use parameterized queries or the ORM's query builder rather than string concatenation for SQL. Never pass a request body directly into an update call, because a client could set `role` or `tenantId`.

```typescript
export class UpdateProfileDto {
  @IsOptional() @IsString() @MaxLength(80) displayName?: string;
  @IsOptional() @IsEmail() email?: string;
  // role and tenantId are not listed, so they are rejected by whitelist
}
```

## 117: How do you secure microservice transports?

Treat the broker or TCP port as an internal network asset: restrict access with network policies or security groups, enable TLS between services and the broker, and authenticate clients with credentials scoped to the topics or queues they need. A message can carry a signed token for the original user when the consumer must check permissions. Never assume the internal network is trusted.

## 118: How do you handle secrets in a Nest deployment?

Keep secrets out of the image and the repository, inject them at runtime from a secrets manager or the platform's secret store, and read them through `ConfigService`. Rotate them on a schedule and design the app to reload or restart when a secret changes. Log only the fact that a secret was used, never its value.

## 119: How do you achieve zero-downtime deployments for a Nest app with long-lived connections?

WebSocket and streaming connections do not end when a new version starts, so an instance must drain them before exiting. On `SIGTERM`, stop accepting new connections, send clients a reconnect hint, wait for in-flight work up to a deadline, then exit. Clients need automatic reconnect with backoff so reconnection spreads out across the new instances.

## 120: How do you run a Nest app on Kubernetes?

Set liveness and readiness probes that point at the health endpoints, use `enableShutdownHooks` and a `terminationGracePeriodSeconds` long enough for draining, and set CPU and memory requests so the scheduler places pods correctly. Scale with the Horizontal Pod Autoscaler on CPU or on a custom metric such as queue depth for workers. Run API and worker deployments separately, so each scales on its own signal.

## 121: What does the graceful shutdown sequence look like across HTTP, microservices and queues?

On `SIGTERM`, the order matters: stop accepting new HTTP requests, stop consuming new messages and jobs, let in-flight handlers finish, then close the database pools and broker connections. Nest calls the lifecycle hooks in that spirit, with `onModuleDestroy` first and `onApplicationShutdown` last. Unacknowledged messages and unfinished jobs should be redelivered to another instance, so the shutdown path must not acknowledge work it did not finish.

## 122: How do you handle CPU-bound work and event loop blocking in a Nest service?

Keep the event loop free by moving heavy computation to worker threads, a separate worker process or a queue, and by using streaming parsers for large payloads. Use the `worker_threads` module for CPU work that must stay in the same deployment, and measure event loop delay to confirm the change helped. Hashing passwords with native bindings or offloading image work are typical examples.

## 123: How do you scale a Nest API to very high request volumes, and where do the bottlenecks appear in order?

The first bottlenecks are usually database connections, then slow queries and missing indexes, then the number of instances per core, then shared dependencies such as Redis or a third-party API. Fix them in that rough order: add caching and indexes, batch and paginate queries, add read replicas, and then shard or split services. Measure each step with load tests against a production-like environment, because intuition about the bottleneck is often wrong.

## 124: How do you split a modular monolith into services safely?

Start with a module that has clear boundaries, few synchronous dependencies and its own data. Put an interface in front of it inside the monolith, move the implementation behind a network call, and route traffic through a feature flag. Migrate the data once the service is stable, then remove the old code. Doing it in small steps keeps each release reversible.

## 125: What are the strangler fig and branch by abstraction patterns for a Nest migration?

The strangler fig pattern routes requests for a feature to the new service one route at a time, while the old system keeps serving the rest, until nothing is left in the old system. Branch by abstraction introduces an interface in the monolith, moves callers to it, then swaps the implementation behind it. Both patterns avoid a risky big-bang rewrite, and both need a routing layer or interface that can switch implementations per request.

## 126: How do you keep data ownership clean when extracting a module into a service?

Each service must own its tables, and other services get data through the API or events, never by querying the tables directly. Before extraction, find every cross-module join and replace it with a call or a replicated read model. Without this step you get a distributed monolith, where services share a database and must deploy together.

## 127: How do you handle transactions across services, and when do you accept eventual consistency?

A database transaction cannot span two services, so you choose between a saga with compensations, an outbox with events, or accepting that data will converge later. Accept eventual consistency where a short delay is harmless, such as a dashboard count or a search index. Keep strong consistency inside one service's boundary, because that is where invariants such as "stock cannot go negative" are cheapest to enforce.

## 128: How do you share code and contracts between Nest services without creating a shared-database trap?

Share contracts, not internals: publish message schemas, `.proto` files or an OpenAPI spec as versioned artifacts, and generate clients from them. A small shared library for types and utilities is fine, but it must not contain entities or repositories, because then services are coupled through the schema. The shared database is the trap to avoid, since it couples every deploy to every migration.

## 129: How do you version and evolve message contracts across Kafka or gRPC consumers?

Make changes backward compatible: add optional fields, never reuse field numbers in protobuf, and never change the meaning of an existing field. For breaking changes, publish a new event type or topic version and run both for a period while consumers migrate. Schema registries, such as the one for Avro or Protobuf in Kafka, enforce these rules at publish time.

## 130: How do you avoid N+1 queries when designing data access for a Nest API?

An N+1 query loads a list, then issues one query per item for a related field. Fix it by loading related data in one query with a join or an `IN` clause, or with a DataLoader-style batch loader when the access pattern comes from GraphQL resolvers. Log query counts per request in development and add a test that fails when a list endpoint exceeds a fixed number of queries.

## 131: How do you design caching layers, and what are the consistency trade-offs?

An in-process cache is the fastest but is separate per instance, so instances disagree after a write. A shared Redis cache is consistent across instances but adds a network hop. Many systems use both, with a short local TTL in front of Redis, and accept that a value can be stale for up to the local TTL. Document the staleness bound for each cached value so product teams know what to expect.

## 132: How do you handle read-after-write consistency with CQRS read models?

A read model updated from events lags behind the write, so a user who saves a change may not see it on the next request. Options are to return the written data in the command response, to have the client read from the write model for a short period, or to wait for the projection to catch up using a version number. Choose based on what the user will notice, not on a general rule.

## 133: Scenario: design a notification service in Nest that sends email, SMS and push.

Put requests on a queue (BullMQ or a broker topic) and have one worker per channel, so a slow SMS provider does not block email. Store a notification record with a status and an idempotency key, and let the worker update it on each attempt. Add per-user preferences and quiet hours in the decision step, rate limit each channel, and send failures to a dead letter queue for review.

## 134: Scenario: design an order checkout flow across inventory, payment and shipping services in Nest.

Use a saga orchestrated by the order service: reserve inventory, charge payment, then create a shipment, with a compensation for each step (release stock, refund, cancel shipment). Persist the saga state so a crash resumes instead of double charging, and pass a payment idempotency key to the payment provider. The checkout endpoint returns an order ID right away and the client polls for the final state.

## 135: Scenario: design a file processing pipeline with uploads, scanning and transformation.

The client uploads to object storage through a presigned URL, and an event triggers a workflow: scan, transform, then store the result. Each stage is a queue consumer that can scale independently, and each job records its state against the file ID. Failed stages retry with backoff, and a file that fails repeatedly is marked for review rather than blocking the queue.

## 136: Scenario: design a real-time chat system with Nest gateways for 100k connections.

Spread connections across many gateway instances behind a load balancer with sticky sessions or a protocol that supports reconnection. Use a Redis or NATS pub/sub adapter so a message published on one instance reaches rooms on all others. Store messages in a database, not in memory, and plan for reconnect storms with jittered backoff in clients and enough file descriptors and memory per instance.

## 137: Scenario: design a multi-tenant SaaS billing service in Nest.

Model subscriptions, plans and invoices per tenant, and drive charges from a scheduled job that enqueues one job per due subscription, so retries are per invoice. Payment provider webhooks update invoice state and must be verified and idempotent. Keep money as integers in the smallest currency unit, record every state change in an append-only ledger, and reconcile the ledger against the provider every day.

## 138: Scenario: design an audit log service for a Nest monolith.

Record who did what, when and to which resource, with the request ID and before and after values, in an append-only table or a log store. Write audit events through the outbox or in the same transaction as the change, so an action cannot happen without a record. Make the log tamper-evident with hash chaining or separate write permissions, and set retention rules that match compliance needs.

## 139: Scenario: design a search indexing pipeline driven by domain events.

Each domain event (product created, price changed) is published by the owning module through the outbox, and a consumer updates the search index. Index updates must be idempotent and use the entity version, so an old event does not overwrite a newer document. Provide a full re-index job that reads from the source of truth for recovery, because event streams will eventually lose or reorder something.

## 140: Scenario: design a public API with per-key quotas and usage metering.

Issue API keys hashed in the database, authenticate them at the gateway and look up the plan and quota by key. Count usage in Redis with atomic increments per key and window, enforce the quota in the same path, and write usage batches to the database asynchronously for billing. Return rate limit headers so clients can back off before they are blocked.

## 141: Scenario: design a job scheduler that runs a report once across 20 replicas.

Each replica runs the same cron expression, so the job needs a single owner. Use a distributed lock in Redis with a TTL longer than the job's expected run time and a unique run ID, or use a queue scheduler that creates one job per run. The job must still be idempotent, because a lock can expire during a slow run and another replica may start it.

## 142: How do you do a root cause analysis for an outage caused by a message backlog?

Start by separating the cause from the symptom: check queue depth over time, consumer count, error rates and the downstream dependency's latency. A backlog often starts when one consumer slows down, a poison message blocks retries, or a downstream API rate limits. Fix the trigger, add an alert on the age of the oldest message rather than only queue length, and add a runbook for draining or replaying the backlog safely.

## 143: How do you handle memory growth from a leaked listener or subscription in a long-running Nest service?

Each listener or subscription that is added per request and never removed keeps its closure and everything it references alive. Find the leaked objects with heap snapshots, then remove listeners in `onModuleDestroy` or in a `finally` block, and make sure Redis or broker subscriptions are closed. Prefer one long-lived subscriber that dispatches to handlers over a new subscriber per request.

## 144: How do you design a feature flag system for a Nest monolith?

Store flags in a configuration service or a flag provider, evaluate them through one injectable service, and expose them to code through a decorator or guard for routes. Flags should default to off, and rollouts should be by percentage or tenant, with a kill switch that works without a deploy. Remove flags after the rollout, because old flags become hidden branches that nobody tests.

## 145: How do you handle time zones, clocks and ID generation across Nest services?

Store timestamps in UTC with a timezone-aware column type, and convert to the user's zone only at the presentation layer. Generate IDs that sort by creation time, such as UUIDv7 or ULIDs, so index locality stays good; random UUIDv4 values fragment B-tree indexes on large tables. Do not trust client clocks for ordering, and use database or server time for anything that must be consistent across instances.

## 146: How do you choose between a monolith, a modular monolith and microservices for a team?

Count the teams and the release conflicts before counting the services. A small team with one product should run a modular monolith, because the cost of network calls and separate deploys is high. Microservices pay off when several teams need independent release cadence, parts of the system need very different scaling, or compliance requires isolation. Moving to services is reversible only if the boundaries were clean from the start.

## 147: How do you measure the health of a Nest system?

Use the four golden signals (latency, traffic, errors and saturation) for each service and each queue, plus queue age for asynchronous work. Define SLIs such as the share of requests under 300 ms and the share of jobs finished within 5 minutes, then set SLOs and alert on the burn rate of the error budget rather than on single spikes. Dashboards should start from user-visible symptoms and drill down to the service that caused them.

## 148: How do you test a Nest system for failure, not only for correct behavior?

Inject failures in a test or staging environment: stop a broker or a Redis instance, add latency to a downstream API, kill a worker mid-job and return errors from a payment mock. Check that timeouts fire, retries stop, circuit breakers open, messages are redelivered and no duplicate charge happens. Automating these experiments in a staging pipeline catches regressions that unit tests cannot.

## 149: How do you plan capacity and cost for a Nest system on a cloud platform?

Measure requests per second, CPU and memory per request, database connections and queue throughput under a realistic load, then calculate the instance count needed for peak traffic with headroom. Cost usually comes from idle capacity, data transfer and managed services such as the broker or the database, so review them monthly. Set autoscaling limits, and check that the scaling signal reacts fast enough for the traffic spikes you see.

## 150: What are the most common system design mistakes teams make with NestJS?

The most common mistake is treating modules as folders, so every feature imports every other feature through shared services and entities. Other frequent problems are putting business logic in controllers or guards, using `@Global` for everything, splitting into microservices before the boundaries are clear, sharing a database between services, retrying non-idempotent calls, and running scheduled jobs on every replica. Each of these is cheap to avoid early and expensive to fix after the system grows.
