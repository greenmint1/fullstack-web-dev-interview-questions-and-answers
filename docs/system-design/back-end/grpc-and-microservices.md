# System Design with gRPC and Microservices Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It treats gRPC and microservices as system design topics, so the answers focus on how to split services, communicate between them, handle failure, scale, and make trade-offs. The protocol answers target gRPC over HTTP/2 with Protocol Buffers (proto3), and the code examples use `@grpc/grpc-js` and `@grpc/proto-loader` in Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is gRPC and why do teams use it between services?](#1-what-is-grpc-and-why-do-teams-use-it-between-services)
- [2: What is Protocol Buffers and what role does it play in gRPC?](#2-what-is-protocol-buffers-and-what-role-does-it-play-in-grpc)
- [3: What does a .proto service definition contain?](#3-what-does-a-proto-service-definition-contain)
- [4: What are the four RPC types gRPC supports?](#4-what-are-the-four-rpc-types-grpc-supports)
- [5: What is unary RPC and when is it a good default?](#5-what-is-unary-rpc-and-when-is-it-a-good-default)
- [6: What are server streaming RPCs good for?](#6-what-are-server-streaming-rpcs-good-for)
- [7: What are client streaming RPCs good for?](#7-what-are-client-streaming-rpcs-good-for)
- [8: What are bidirectional streaming RPCs and what do they cost?](#8-what-are-bidirectional-streaming-rpcs-and-what-do-they-cost)
- [9: What transport does gRPC use and why does that matter for scaling?](#9-what-transport-does-grpc-use-and-why-does-that-matter-for-scaling)
- [10: What are field numbers and why are they more important than field names?](#10-what-are-field-numbers-and-why-are-they-more-important-than-field-names)
- [11: Why should you never reuse a field number?](#11-why-should-you-never-reuse-a-field-number)
- [12: What does reserved do in a proto file?](#12-what-does-reserved-do-in-a-proto-file)
- [13: What is the difference between adding and removing a field safely?](#13-what-is-the-difference-between-adding-and-removing-a-field-safely)
- [14: What do backward and forward compatible changes mean for schema evolution?](#14-what-do-backward-and-forward-compatible-changes-mean-for-schema-evolution)
- [15: How does presence work for fields in proto3?](#15-how-does-presence-work-for-fields-in-proto3)
- [16: What is a gRPC status code and which ones matter most?](#16-what-is-a-grpc-status-code-and-which-ones-matter-most)
- [17: What is a deadline in gRPC and how do you set one in Node.js?](#17-what-is-a-deadline-in-grpc-and-how-do-you-set-one-in-nodejs)
- [18: How does cancellation work in gRPC?](#18-how-does-cancellation-work-in-grpc)
- [19: What is the difference between gRPC and REST for internal service calls?](#19-what-is-the-difference-between-grpc-and-rest-for-internal-service-calls)
- [20: What is the difference between gRPC and GraphQL?](#20-what-is-the-difference-between-grpc-and-graphql)
- [21: What is gRPC-Web and what problem does it solve?](#21-what-is-grpc-web-and-what-problem-does-it-solve)
- [22: What is Connect and how does it differ from gRPC-Web?](#22-what-is-connect-and-how-does-it-differ-from-grpc-web)
- [23: What is a stub and how does code generation help?](#23-what-is-a-stub-and-how-does-code-generation-help)
- [24: Why is a contract-first approach useful in microservices?](#24-why-is-a-contract-first-approach-useful-in-microservices)
- [25: What is a microservice and what does it cost compared to a monolith?](#25-what-is-a-microservice-and-what-does-it-cost-compared-to-a-monolith)
- [26: What is a bounded context and how does it guide service boundaries?](#26-what-is-a-bounded-context-and-how-does-it-guide-service-boundaries)
- [27: What is the difference between synchronous and asynchronous communication between services?](#27-what-is-the-difference-between-synchronous-and-asynchronous-communication-between-services)
- [28: What is service discovery and why is it needed?](#28-what-is-service-discovery-and-why-is-it-needed)
- [29: What is a service mesh and what does it add?](#29-what-is-a-service-mesh-and-what-does-it-add)
- [30: What is an API gateway and what is it responsible for?](#30-what-is-an-api-gateway-and-what-is-it-responsible-for)
- [31: What is data ownership per service and why does it matter?](#31-what-is-data-ownership-per-service-and-why-does-it-matter)
- [32: What is a distributed transaction and why are they avoided?](#32-what-is-a-distributed-transaction-and-why-are-they-avoided)
- [33: What is a saga?](#33-what-is-a-saga)
- [34: What is the transactional outbox pattern?](#34-what-is-the-transactional-outbox-pattern)
- [35: What is a circuit breaker?](#35-what-is-a-circuit-breaker)
- [36: What is a retry and when is it dangerous?](#36-what-is-a-retry-and-when-is-it-dangerous)
- [37: What is a bulkhead?](#37-what-is-a-bulkhead)
- [38: What is distributed tracing and what is a trace or span?](#38-what-is-distributed-tracing-and-what-is-a-trace-or-span)
- [39: What is idempotency and why does it matter for retries?](#39-what-is-idempotency-and-why-does-it-matter-for-retries)
- [40: What is the strangler fig pattern?](#40-what-is-the-strangler-fig-pattern)
- [41: What is a monolith and when is it the right choice?](#41-what-is-a-monolith-and-when-is-it-the-right-choice)
- [42: What is the default message size limit in gRPC and how do you change it?](#42-what-is-the-default-message-size-limit-in-grpc-and-how-do-you-change-it)
- [43: How do you define a gRPC server in Node.js with @grpc/grpc-js?](#43-how-do-you-define-a-grpc-server-in-nodejs-with-grpcgrpc-js)
- [44: How do you create a gRPC client in Node.js?](#44-how-do-you-create-a-grpc-client-in-nodejs)
- [45: What is metadata in gRPC and how is it different from message fields?](#45-what-is-metadata-in-grpc-and-how-is-it-different-from-message-fields)
- [46: What are interceptors in gRPC?](#46-what-are-interceptors-in-grpc)
- [47: What is the difference between a service and a method in a .proto file?](#47-what-is-the-difference-between-a-service-and-a-method-in-a-proto-file)
- [48: Why does service-to-service gRPC traffic need TLS?](#48-why-does-service-to-service-grpc-traffic-need-tls)
- [49: What is mTLS and how does it differ from TLS?](#49-what-is-mtls-and-how-does-it-differ-from-tls)
- [50: What is an event in an event-driven system and how does it differ from a command?](#50-what-is-an-event-in-an-event-driven-system-and-how-does-it-differ-from-a-command)

### Moderate Questions (51-100)

- [51: How do you change a field's type without breaking clients?](#51-how-do-you-change-a-fields-type-without-breaking-clients)
- [52: How do you version a gRPC API?](#52-how-do-you-version-a-grpc-api)
- [53: How do you evolve an enum safely?](#53-how-do-you-evolve-an-enum-safely)
- [54: What happens when you move a field into or out of a oneof?](#54-what-happens-when-you-move-a-field-into-or-out-of-a-oneof)
- [55: How do you choose between optional and default scalar fields?](#55-how-do-you-choose-between-optional-and-default-scalar-fields)
- [56: How do you design pagination in a gRPC API?](#56-how-do-you-design-pagination-in-a-grpc-api)
- [57: When should a gRPC method stream instead of returning a large list?](#57-when-should-a-grpc-method-stream-instead-of-returning-a-large-list)
- [58: How do you model a long-running operation in gRPC?](#58-how-do-you-model-a-long-running-operation-in-grpc)
- [59: How do you propagate deadlines across several hops?](#59-how-do-you-propagate-deadlines-across-several-hops)
- [60: Which gRPC status codes should be retried and which should not?](#60-which-grpc-status-codes-should-be-retried-and-which-should-not)
- [61: How do you configure retries in @grpc/grpc-js?](#61-how-do-you-configure-retries-in-grpcgrpc-js)
- [62: What is hedging and when is it worth it?](#62-what-is-hedging-and-when-is-it-worth-it)
- [63: Why does gRPC need special load balancing and what are the options?](#63-why-does-grpc-need-special-load-balancing-and-what-are-the-options)
- [64: How do you enable client-side round robin in @grpc/grpc-js?](#64-how-do-you-enable-client-side-round-robin-in-grpcgrpc-js)
- [65: How does xDS help gRPC load balancing and discovery?](#65-how-does-xds-help-grpc-load-balancing-and-discovery)
- [66: How do DNS-based discovery and proxy-based discovery differ for gRPC?](#66-how-do-dns-based-discovery-and-proxy-based-discovery-differ-for-grpc)
- [67: How do you expose gRPC services to browsers through Envoy?](#67-how-do-you-expose-grpc-services-to-browsers-through-envoy)
- [68: How does a REST gateway work for a gRPC service?](#68-how-does-a-rest-gateway-work-for-a-grpc-service)
- [69: How do you decide between a synchronous call and an event for a workflow step?](#69-how-do-you-decide-between-a-synchronous-call-and-an-event-for-a-workflow-step)
- [70: How do you implement an orchestration saga?](#70-how-do-you-implement-an-orchestration-saga)
- [71: How do you implement a choreography saga and what are its risks?](#71-how-do-you-implement-a-choreography-saga-and-what-are-its-risks)
- [72: How do you publish events reliably from an outbox: polling or log-based CDC?](#72-how-do-you-publish-events-reliably-from-an-outbox-polling-or-log-based-cdc)
- [73: How do consumers avoid processing the same message twice (the inbox pattern)?](#73-how-do-consumers-avoid-processing-the-same-message-twice-the-inbox-pattern)
- [74: How do you tune circuit breaker thresholds and the half-open state?](#74-how-do-you-tune-circuit-breaker-thresholds-and-the-half-open-state)
- [75: How do you combine timeouts, retries and circuit breakers in the right order?](#75-how-do-you-combine-timeouts-retries-and-circuit-breakers-in-the-right-order)
- [76: How do you keep the Node.js event loop healthy in a gRPC service?](#76-how-do-you-keep-the-nodejs-event-loop-healthy-in-a-grpc-service)
- [77: How do you propagate trace context across gRPC calls?](#77-how-do-you-propagate-trace-context-across-grpc-calls)
- [78: How do you return rich error details in gRPC?](#78-how-do-you-return-rich-error-details-in-grpc)
- [79: How do you implement health checking for gRPC services?](#79-how-do-you-implement-health-checking-for-grpc-services)
- [80: How do you shut down a gRPC server gracefully in Node.js?](#80-how-do-you-shut-down-a-grpc-server-gracefully-in-nodejs)
- [81: What are gRPC keepalive settings and when do you need them?](#81-what-are-grpc-keepalive-settings-and-when-do-you-need-them)
- [82: How do you organize shared .proto files across many repositories?](#82-how-do-you-organize-shared-proto-files-across-many-repositories)
- [83: How do you use buf to catch breaking changes?](#83-how-do-you-use-buf-to-catch-breaking-changes)
- [84: How does an API gateway handle authentication and rate limits for gRPC?](#84-how-does-an-api-gateway-handle-authentication-and-rate-limits-for-grpc)
- [85: How do you decide whether to split a monolith by data or by function first?](#85-how-do-you-decide-whether-to-split-a-monolith-by-data-or-by-function-first)
- [86: How do you build a read model that combines data from several services?](#86-how-do-you-build-a-read-model-that-combines-data-from-several-services)
- [87: What is a distributed monolith and how do you avoid it?](#87-what-is-a-distributed-monolith-and-how-do-you-avoid-it)
- [88: How do you test contracts between a consumer and a provider?](#88-how-do-you-test-contracts-between-a-consumer-and-a-provider)
- [89: How do you run a canary release of a gRPC service with a mesh?](#89-how-do-you-run-a-canary-release-of-a-grpc-service-with-a-mesh)
- [90: How do you pass authentication between services?](#90-how-do-you-pass-authentication-between-services)
- [91: How do you keep a monolith and its new service consistent during a feature-by-feature cutover?](#91-how-do-you-keep-a-monolith-and-its-new-service-consistent-during-a-feature-by-feature-cutover)
- [92: How do you migrate a table to a new service without downtime?](#92-how-do-you-migrate-a-table-to-a-new-service-without-downtime)
- [93: What is the backend-for-frontend pattern and how does it relate to gRPC?](#93-what-is-the-backend-for-frontend-pattern-and-how-does-it-relate-to-grpc)
- [94: How do you debug a slow gRPC call that crosses several services?](#94-how-do-you-debug-a-slow-grpc-call-that-crosses-several-services)
- [95: How does a gRPC client recover after a server restart?](#95-how-does-a-grpc-client-recover-after-a-server-restart)
- [96: How do you handle very large payloads in gRPC?](#96-how-do-you-handle-very-large-payloads-in-grpc)
- [97: How do you keep event ordering in a partitioned log such as Kafka?](#97-how-do-you-keep-event-ordering-in-a-partitioned-log-such-as-kafka)
- [98: What is the difference between a request ID and a correlation ID?](#98-what-is-the-difference-between-a-request-id-and-a-correlation-id)
- [99: Should business errors be status codes or fields in the response?](#99-should-business-errors-be-status-codes-or-fields-in-the-response)
- [100: How do you version event schemas used across teams?](#100-how-do-you-version-event-schemas-used-across-teams)

### Advanced Questions (101-150)

- [101: How would you design the communication layer for a platform with 200 microservices?](#101-how-would-you-design-the-communication-layer-for-a-platform-with-200-microservices)
- [102: Design the checkout flow across inventory, payment and shipping.](#102-design-the-checkout-flow-across-inventory-payment-and-shipping)
- [103: How do you handle exactly-once processing in a microservice system?](#103-how-do-you-handle-exactly-once-processing-in-a-microservice-system)
- [104: How do HTTP/2 flow control and backpressure affect gRPC streaming throughput?](#104-how-do-http2-flow-control-and-backpressure-affect-grpc-streaming-throughput)
- [105: How does head-of-line blocking affect gRPC and how does HTTP/3 change it?](#105-how-does-head-of-line-blocking-affect-grpc-and-how-does-http3-change-it)
- [106: How does @grpc/grpc-js manage channels and subchannels?](#106-how-does-grpcgrpc-js-manage-channels-and-subchannels)
- [107: How do you size connection pools and concurrent streams for gRPC?](#107-how-do-you-size-connection-pools-and-concurrent-streams-for-grpc)
- [108: What happens to in-flight RPCs during a rolling deploy, and how do you avoid dropped requests?](#108-what-happens-to-in-flight-rpcs-during-a-rolling-deploy-and-how-do-you-avoid-dropped-requests)
- [109: How do you prevent a retry storm across a call graph?](#109-how-do-you-prevent-a-retry-storm-across-a-call-graph)
- [110: How do you shed load and apply admission control in a gRPC server?](#110-how-do-you-shed-load-and-apply-admission-control-in-a-grpc-server)
- [111: What is a cascading failure and what limits it?](#111-what-is-a-cascading-failure-and-what-limits-it)
- [112: Design a real-time notification system that holds millions of gRPC streams.](#112-design-a-real-time-notification-system-that-holds-millions-of-grpc-streams)
- [113: How do you design a gRPC API for mobile clients on poor networks?](#113-how-do-you-design-a-grpc-api-for-mobile-clients-on-poor-networks)
- [114: How do you define authorization policies and workload identity across a mesh?](#114-how-do-you-define-authorization-policies-and-workload-identity-across-a-mesh)
- [115: How do you protect a gRPC service from malicious protobuf payloads?](#115-how-do-you-protect-a-grpc-service-from-malicious-protobuf-payloads)
- [116: How do you authorize each method with interceptors and a policy engine?](#116-how-do-you-authorize-each-method-with-interceptors-and-a-policy-engine)
- [117: How do you handle a call to a legacy SOAP system from a gRPC service?](#117-how-do-you-handle-a-call-to-a-legacy-soap-system-from-a-grpc-service)
- [118: How do you keep data consistent across services for reporting?](#118-how-do-you-keep-data-consistent-across-services-for-reporting)
- [119: When is event sourcing a good fit and what are its operational costs?](#119-when-is-event-sourcing-a-good-fit-and-what-are-its-operational-costs)
- [120: How do you govern a schema registry shared by many teams?](#120-how-do-you-govern-a-schema-registry-shared-by-many-teams)
- [121: How do you roll out a breaking change to a public gRPC API?](#121-how-do-you-roll-out-a-breaking-change-to-a-public-grpc-api)
- [122: How do you design idempotency keys for payment-style APIs?](#122-how-do-you-design-idempotency-keys-for-payment-style-apis)
- [123: How do you handle time in a distributed system: clock skew, deadlines and TTLs?](#123-how-do-you-handle-time-in-a-distributed-system-clock-skew-deadlines-and-ttls)
- [124: How do you observe a service mesh and its services?](#124-how-do-you-observe-a-service-mesh-and-its-services)
- [125: How do you plan capacity and cost for a microservice fleet?](#125-how-do-you-plan-capacity-and-cost-for-a-microservice-fleet)
- [126: How do you handle a poison message in an event-driven consumer?](#126-how-do-you-handle-a-poison-message-in-an-event-driven-consumer)
- [127: How do you run gRPC across multiple regions?](#127-how-do-you-run-grpc-across-multiple-regions)
- [128: How do you handle a query that needs data from many services?](#128-how-do-you-handle-a-query-that-needs-data-from-many-services)
- [129: Design the API and internals of a product catalog search service that other services call.](#129-design-the-api-and-internals-of-a-product-catalog-search-service-that-other-services-call)
- [130: Design the communication for a ride-matching service.](#130-design-the-communication-for-a-ride-matching-service)
- [131: Design a chat messaging system that uses gRPC bidirectional streams.](#131-design-a-chat-messaging-system-that-uses-grpc-bidirectional-streams)
- [132: Design a file upload and sync service using streaming.](#132-design-a-file-upload-and-sync-service-using-streaming)
- [133: Design the API for a video transcoding pipeline using asynchronous jobs.](#133-design-the-api-for-a-video-transcoding-pipeline-using-asynchronous-jobs)
- [134: How do you handle partial failure in a scatter-gather call?](#134-how-do-you-handle-partial-failure-in-a-scatter-gather-call)
- [135: How do you choose between a monolith, a modular monolith and microservices for a team of eight?](#135-how-do-you-choose-between-a-monolith-a-modular-monolith-and-microservices-for-a-team-of-eight)
- [136: How do you handle a backward-incompatible internal event in a long-lived system?](#136-how-do-you-handle-a-backward-incompatible-internal-event-in-a-long-lived-system)
- [137: What are the trade-offs between the sidecar and ambient service mesh models?](#137-what-are-the-trade-offs-between-the-sidecar-and-ambient-service-mesh-models)
- [138: How does gRPC handle connection draining during scale-down?](#138-how-does-grpc-handle-connection-draining-during-scale-down)
- [139: How do you protect a database from many replicas of a gRPC service?](#139-how-do-you-protect-a-database-from-many-replicas-of-a-grpc-service)
- [140: How do you run scheduled jobs across several services without duplicates?](#140-how-do-you-run-scheduled-jobs-across-several-services-without-duplicates)
- [141: How do you use expand and contract when several service versions share a database?](#141-how-do-you-use-expand-and-contract-when-several-service-versions-share-a-database)
- [142: How do you handle caching across service calls and invalidate it with events?](#142-how-do-you-handle-caching-across-service-calls-and-invalidate-it-with-events)
- [143: How do you design saga compensation for an action that cannot be undone?](#143-how-do-you-design-saga-compensation-for-an-action-that-cannot-be-undone)
- [144: How do you test a distributed system?](#144-how-do-you-test-a-distributed-system)
- [145: How do you handle service ownership, on-call and the cost of running many services?](#145-how-do-you-handle-service-ownership-on-call-and-the-cost-of-running-many-services)
- [146: How do you design rate limiting for a gRPC API across many instances?](#146-how-do-you-design-rate-limiting-for-a-grpc-api-across-many-instances)
- [147: How do you design an audit log across services?](#147-how-do-you-design-an-audit-log-across-services)
- [148: How do you handle a GDPR deletion request across microservices?](#148-how-do-you-handle-a-gdpr-deletion-request-across-microservices)
- [149: A service's p99 latency doubled after a deploy. How do you debug it?](#149-a-services-p99-latency-doubled-after-a-deploy-how-do-you-debug-it)
- [150: Design a multi-tenant SaaS platform where a noisy tenant must not affect others.](#150-design-a-multi-tenant-saas-platform-where-a-noisy-tenant-must-not-affect-others)

---

# Easy Questions (1-50)

## 1: What is gRPC and why do teams use it between services?

gRPC is an open source remote procedure call framework from Google. You describe your services and messages in a `.proto` file, generate client and server code, and call remote methods as if they were local functions. Teams pick it for service-to-service traffic because it has a strict, typed contract, compact binary messages, HTTP/2 multiplexing, and built-in streaming. It is less suited to public APIs that browsers or third parties call directly, where REST or GraphQL is usually easier to consume.

## 2: What is Protocol Buffers and what role does it play in gRPC?

Protocol Buffers (protobuf) is the interface definition language and binary serialization format that gRPC uses by default. The `.proto` file defines messages (data shapes) and services (RPC methods), and the protobuf compiler or a tool like `buf` generates code for each language. Messages are encoded as compact binary where each field is identified by its number, not its name. This keeps payloads small and makes it possible to evolve schemas without breaking old readers.

## 3: What does a .proto service definition contain?

A `.proto` file declares a syntax version, a package, the messages, and one or more services with their RPC methods. Each method lists a request type and a response type, and `stream` marks a streaming side. Here is a small example:

```proto
syntax = "proto3";

package orders.v1;

service OrderService {
  rpc GetOrder (GetOrderRequest) returns (Order);
  rpc WatchStatus (WatchStatusRequest) returns (stream OrderStatus);
}

message GetOrderRequest {
  string order_id = 1;
}

message WatchStatusRequest {
  string order_id = 1;
}

message Order {
  string order_id = 1;
  string customer_id = 2;
  int64 total_cents = 3;
}

message OrderStatus {
  string order_id = 1;
  string state = 2;
}
```

## 4: What are the four RPC types gRPC supports?

gRPC supports unary (one request, one response), server streaming (one request, a stream of responses), client streaming (a stream of requests, one response), and bidirectional streaming (both sides stream independently over the same call). All four run over one HTTP/2 stream per call, so the choice is about the shape of the data flow, not the transport. Most internal APIs start with unary calls and add streams only where the data is naturally a sequence or is too large for one message.

## 5: What is unary RPC and when is it a good default?

A unary RPC sends one request and waits for one response, much like a REST call. It is the easiest to reason about for retries, timeouts, error handling, and load balancing, because each call is a single request with a single status. Use it for lookups, commands, and anything with a bounded payload. Reach for streaming only when the result is large, long-lived, or produced incrementally.

## 6: What are server streaming RPCs good for?

In a server streaming RPC, the client sends one request and the server pushes many messages over time. This suits feeds, log tailing, progress updates for a long job, and exporting a large result set in chunks. The client can start processing before the server finishes. The server must respect backpressure, and both sides need to handle the stream ending with an error or a cancellation.

## 7: What are client streaming RPCs good for?

A client streaming RPC lets the client send a sequence of messages and get one response when it finishes. Typical uses are uploading a file in chunks, sending a batch of sensor readings, or ingesting events in bulk. The server can process chunks as they arrive without holding the whole payload in memory. If the upload is interrupted, the server must treat the partial data as incomplete and not commit it.

## 8: What are bidirectional streaming RPCs and what do they cost?

Bidirectional streaming gives both sides an independent stream over one call, so either side can send at any time. It fits chat, multiplayer state sync, and interactive tools. The cost is more complex state: you must handle ordering, acknowledgements, reconnects, and what happens when one side reads slower than the other. For many problems a pair of server streams or a message queue is simpler and easier to operate.

## 9: What transport does gRPC use and why does that matter for scaling?

gRPC runs on HTTP/2, which multiplexes many concurrent calls over one long-lived TCP connection. That is efficient for the server, but it changes load balancing: a layer 4 load balancer sees one connection and sends all its calls to the same backend. You need a layer 7 proxy, a service mesh, or client-side load balancing to spread requests evenly. This is the most common surprise teams hit when they move from REST to gRPC.

## 10: What are field numbers and why are they more important than field names?

Each field in a protobuf message has a number, and that number is what goes on the wire. Field names are only used in generated code and in JSON mapping, so renaming a field in the `.proto` file does not break binary compatibility as long as the number stays the same. Field numbers are therefore the real identity of a field, and they are the first thing to check when reviewing a schema change.

## 11: Why should you never reuse a field number?

If you delete a field and later assign its number to a new field with a different meaning or type, old clients and stored messages will decode the old bytes as the new field. This causes silent data corruption that is hard to trace. The safe practice is to mark removed numbers and names as `reserved`, so the compiler rejects any attempt to reuse them.

## 12: What does reserved do in a proto file?

The `reserved` keyword blocks a field number or name from being used again in the same message. You write it as `reserved 4, 7 to 9;` for numbers and `reserved "old_name";` for names. It documents the history of the message and turns a future mistake into a compile error. Use it every time you remove a field.

```proto
message Customer {
  reserved 4, 6;
  reserved "fax_number";

  string id = 1;
  string email = 2;
  string display_name = 3;
  string country_code = 5;
}
```

## 13: What is the difference between adding and removing a field safely?

Adding a new field with a new number is usually safe: old readers ignore it as an unknown field, and new readers see the default value when an old writer omits it. Removing a field is safe only if no reader still depends on it and you reserve its number. The usual rollout is to stop writing the field, wait until all readers stop reading it, and then delete it with `reserved`.

## 14: What do backward and forward compatible changes mean for schema evolution?

A backward compatible change lets new code read data written by old code. A forward compatible change lets old code read data written by new code. Adding optional fields with new numbers is both, since unknown fields are kept or skipped. Changing a field's type, renaming a message used in storage, or reusing a number breaks at least one direction. In a rolling deploy both directions matter, because old and new pods run at the same time.

## 15: How does presence work for fields in proto3?

In proto3, scalar fields have no presence by default: if the value is zero, empty, or false, it is not written to the wire, so the reader cannot tell "not set" from "set to the default." If you need to know whether a value was provided, declare the field with `optional`, which adds presence tracking, or use a message-typed field, which always tracks presence. Presence matters for partial updates, where "set to zero" and "do not touch" must mean different things.

## 16: What is a gRPC status code and which ones matter most?

Every RPC ends with a status code, separate from the HTTP status, plus an optional message and details. The codes you will meet most are `OK`, `INVALID_ARGUMENT`, `NOT_FOUND`, `ALREADY_EXISTS`, `PERMISSION_DENIED`, `UNAUTHENTICATED`, `RESOURCE_EXHAUSTED`, `FAILED_PRECONDITION`, `UNAVAILABLE`, `DEADLINE_EXCEEDED`, and `INTERNAL`. `UNAVAILABLE` usually means a transient problem that a retry might fix, while `INVALID_ARGUMENT` never will. Picking the right code is part of the contract, because callers branch on it.

## 17: What is a deadline in gRPC and how do you set one in Node.js?

A deadline is an absolute point in time by which an RPC must finish. The client sets it, and gRPC sends the remaining time to the server in the `grpc-timeout` header so every hop knows how much time is left. In `@grpc/grpc-js` you pass a `deadline` option, which accepts a timestamp in milliseconds or a `Date`.

```js
const grpc = require("@grpc/grpc-js");

const metadata = new grpc.Metadata();
const deadline = Date.now() + 2000;

client.GetOrder({ order_id: "o-1" }, metadata, { deadline }, (err, order) => {
  if (err) {
    // err.code === grpc.status.DEADLINE_EXCEEDED when the time ran out
    return console.error(err.code, err.details);
  }
  console.log(order);
});
```

## 18: How does cancellation work in gRPC?

Cancellation lets either side stop an RPC early. On the client, calling `cancel()` on the call object sends a reset to the server. On the server, the handler can listen for the `cancelled` event on the call, or check the context, and stop doing work it no longer needs, such as a database query or a downstream call. Cancellation is what stops work from piling up when users close a page or a caller times out.

## 19: What is the difference between gRPC and REST for internal service calls?

REST usually means JSON over HTTP/1.1 or HTTP/2, with resources and verbs that map to URLs and methods. gRPC uses binary protobuf over HTTP/2 with typed methods, a generated client, deadlines, cancellation, and streaming built in. For internal calls gRPC is usually smaller on the wire, faster to parse, and safer to evolve with generated types. REST wins when many different clients, including browsers and third parties, need to call the API without generated code.

## 20: What is the difference between gRPC and GraphQL?

GraphQL is a query language for a client-facing API. The client chooses which fields to fetch in one request, and a single endpoint resolves them. gRPC is an RPC system for calls between services, where each method has a fixed request and response. Use GraphQL to let frontends shape data flexibly, and gRPC for predictable service-to-service calls. It is common to have GraphQL at the edge calling gRPC services behind it.

## 21: What is gRPC-Web and what problem does it solve?

Browsers cannot send raw HTTP/2 frames with the trailers that gRPC needs, and the browser fetch API does not expose them. gRPC-Web is a modified protocol that browsers can use. It needs a proxy, such as Envoy with its gRPC-Web filter, to translate between gRPC-Web and native gRPC. It supports unary calls and server streaming, but not client or bidirectional streaming from the browser.

## 22: What is Connect and how does it differ from gRPC-Web?

Connect is an RPC protocol and set of libraries built on the same protobuf schemas. It can speak gRPC, gRPC-Web, and its own protocol, and it also supports JSON over plain HTTP/1.1 with ordinary POST requests. Because it works with standard HTTP tooling, browsers can call Connect services directly without a translating proxy in many setups. Connect is a good choice when you want gRPC-style contracts but need to serve browsers and debug with curl.

## 23: What is a stub and how does code generation help?

A stub is the client-side object that exposes the remote service's methods as local calls. Code generation reads the `.proto` file and produces the request and response classes, serializers, and client stubs for each language. This removes hand-written serialization code and keeps every client in sync with the contract. In Node.js with `@grpc/proto-loader`, the schema is loaded at runtime instead, which is convenient but gives you less compile-time checking.

## 24: Why is a contract-first approach useful in microservices?

Contract-first means you write and review the `.proto` file before writing the implementation. Teams agree on names, fields, error codes, and versioning up front, so several services can be built in parallel. The contract also becomes the thing you lint, check for breaking changes, and publish to a shared registry. This reduces the most common integration bugs, which are mismatched assumptions between teams.

## 25: What is a microservice and what does it cost compared to a monolith?

A microservice is a small service that owns one business capability, has its own data, and is deployed independently. The benefits are independent scaling, team autonomy, and smaller blast radius for changes. The costs are network calls where there used to be function calls, distributed data consistency, more deployments to run, harder debugging, and the need for tracing, discovery, and contract management. Many systems are better off as a well-structured monolith until those costs are justified.

## 26: What is a bounded context and how does it guide service boundaries?

A bounded context is a boundary inside which a domain model has one consistent meaning. A "customer" in billing (payment method, invoices) is not the same as a "customer" in shipping (addresses, delivery preferences). Each bounded context is a good candidate for one service, because its terms, rules, and data can change together. Drawing service boundaries along these lines avoids services that must change in lockstep.

## 27: What is the difference between synchronous and asynchronous communication between services?

In synchronous communication, the caller sends a request with gRPC or HTTP and waits for the answer, so the caller depends on the callee being up right now. In asynchronous communication, the caller publishes an event or message to a broker and continues, and the consumer processes it later. Synchronous calls are simpler for queries that need an answer immediately. Asynchronous messaging decouples availability and load, but it adds eventual consistency and more moving parts.

## 28: What is service discovery and why is it needed?

Service discovery is how a caller finds the current network addresses of a service it needs. In a container platform, pods come and go and their IPs change, so hard-coded addresses fail quickly. Discovery is usually done through the platform DNS (for example a Kubernetes service name), a registry such as Consul, or a control plane that pushes endpoints to proxies. Good discovery also removes unhealthy instances from rotation.

## 29: What is a service mesh and what does it add?

A service mesh moves cross-cutting networking concerns out of application code and into a layer around each service. Usually a proxy sidecar, or an ambient node-level proxy, handles mTLS between services, retries, timeouts, load balancing, traffic splitting, and telemetry. A control plane configures all the proxies centrally. The cost is extra CPU, memory, and operational complexity, so a mesh pays off mainly when you have many services and need consistent policy.

## 30: What is an API gateway and what is it responsible for?

An API gateway is the single entry point for external clients. It typically handles TLS termination, authentication, rate limiting, request routing to internal services, response shaping, and logging. It keeps clients from needing to know the internal service layout, and it lets you change that layout without breaking public contracts. A gateway should stay thin: business rules belong in services, not in the gateway.

## 31: What is data ownership per service and why does it matter?

Each service owns its data and exposes it only through its API or published events. Other services must not read its database tables directly, because that couples them to the internal schema and blocks independent changes. Shared databases are the most common reason a set of microservices turns into a distributed monolith. Ownership means the owning team decides the schema, indexes, and migrations.

## 32: What is a distributed transaction and why are they avoided?

A distributed transaction tries to commit changes across several services or databases atomically, usually with two-phase commit. It needs every participant to be available and locks resources while it waits, which hurts throughput and availability. Most microservice designs avoid it and accept eventual consistency, using sagas and idempotent operations to reach a consistent end state. Distributed transactions are still sometimes used inside a single database cluster or with systems that support XA well.

## 33: What is a saga?

A saga is a sequence of local transactions across services, where each step commits its own change and publishes the next step. If a later step fails, the saga runs compensating actions that undo earlier steps, such as refunding a payment or releasing reserved stock. Sagas trade atomicity for availability and make the intermediate states visible. Designing good compensations is the hardest part, because some actions cannot be truly undone.

## 34: What is the transactional outbox pattern?

The outbox pattern solves the problem of updating a database and publishing an event atomically. The service writes the business change and an outbox row in the same local database transaction. A separate relay reads the outbox and publishes the events to the broker, then marks them as sent. Consumers must still handle duplicates, because the relay can publish an event more than once.

## 35: What is a circuit breaker?

A circuit breaker wraps calls to a dependency and tracks recent failures. When failures pass a threshold, the breaker opens and fails calls immediately without contacting the dependency, which gives it time to recover and protects the caller's threads and connections. After a cool-down period it moves to half-open and lets a few trial calls through. If they succeed it closes again.

## 36: What is a retry and when is it dangerous?

A retry repeats a failed call, which helps with transient errors such as a dropped connection or an `UNAVAILABLE` response. It is dangerous when the call is not idempotent, because a retry can charge a card twice or create two orders. Retries also multiply load on a struggling service, since every caller retries at the same time. Retry only safe operations, use exponential backoff with jitter, and cap the number of attempts.

## 37: What is a bulkhead?

A bulkhead isolates resources so that one slow or failing dependency cannot consume all of a service's capacity. The name comes from ship compartments that stop a leak from sinking the whole ship. In practice you give each dependency its own connection pool, thread pool, or concurrency limit. When one pool fills up, only calls to that dependency fail.

## 38: What is distributed tracing and what is a trace or span?

Distributed tracing follows one user request as it crosses many services. A trace is the whole journey, identified by a trace ID, and a span is one timed operation within it, such as a gRPC call or a database query. Each span records its parent, so you can rebuild the call tree and see where time went. Trace context is passed between services in headers or metadata, and OpenTelemetry is the usual standard for producing and exporting it.

## 39: What is idempotency and why does it matter for retries?

An operation is idempotent when running it several times has the same effect as running it once. Reads and "set to this value" writes are naturally idempotent, while "add 10 to the balance" is not. Retries, duplicate messages, and timeouts where the caller does not know whether the work finished all make duplicates normal. To make a non-idempotent call safe, attach an idempotency key that the server stores with the result.

## 40: What is the strangler fig pattern?

The strangler fig pattern migrates a system gradually. You put a facade in front of the old system, route a small piece of functionality to a new service, and repeat until the old system receives no traffic and can be removed. The old code keeps working during the whole process, so there is no big-bang cutover. It works best when you can move one capability at a time along clear boundaries.

## 41: What is a monolith and when is it the right choice?

A monolith is an application deployed as one unit, with one codebase and usually one database. It is easier to develop, test, deploy, and debug, and calls between modules are cheap function calls. It is the right choice for a small team, an unclear domain, or a product that is still finding its shape. A modular monolith keeps clear internal boundaries and can be split later if the need appears.

## 42: What is the default message size limit in gRPC and how do you change it?

Most gRPC implementations limit received messages to 4 MB by default. In `@grpc/grpc-js` the receive limit is controlled by the `grpc.max_receive_message_length` channel or server option, and the send limit by `grpc.max_send_message_length`. Raising these limits lets one message carry more data, but large messages use memory on both sides and block other calls. For big files, prefer client or server streaming in chunks, or store the data elsewhere and send a reference.

```js
const server = new grpc.Server({
  "grpc.max_receive_message_length": 16 * 1024 * 1024,
});
```

## 43: How do you define a gRPC server in Node.js with @grpc/grpc-js?

You load the package definition, create a `grpc.Server`, register an implementation object with `addService`, and bind it to an address. Handlers receive a call object and a callback for unary methods. The example below loads a proto and serves a unary method.

```js
const grpc = require("@grpc/grpc-js");
const protoLoader = require("@grpc/proto-loader");

const packageDef = protoLoader.loadSync("orders.proto", {
  keepCase: true,
  longs: String,
  enums: String,
  defaults: true,
  oneofs: true,
});
const proto = grpc.loadPackageDefinition(packageDef);

const server = new grpc.Server();
server.addService(proto.orders.v1.OrderService.service, {
  GetOrder(call, callback) {
    callback(null, {
      order_id: call.request.order_id,
      customer_id: "c-1",
      total_cents: 4200,
    });
  },
});

server.bindAsync(
  "0.0.0.0:50051",
  grpc.ServerCredentials.createInsecure(),
  (err, port) => {
    if (err) throw err;
    console.log(`listening on ${port}`);
  },
);
```

## 44: How do you create a gRPC client in Node.js?

You load the same package definition, then construct the service client with the target address and channel credentials. Calls use the generated method names, with the request object, optional metadata and options, and a callback. Create one client per service and reuse it, because each client owns a channel with its connections. Insecure credentials are only for local development.

```js
const client = new proto.orders.v1.OrderService(
  "orders.internal:50051",
  grpc.credentials.createSsl(),
);
```

## 45: What is metadata in gRPC and how is it different from message fields?

Metadata is a set of key-value pairs sent as HTTP/2 headers alongside a call, outside the protobuf message. It is the right place for cross-cutting values such as auth tokens, trace context, tenant IDs, and locale, because they apply to every method and should not pollute each message type. Message fields belong to the business contract. Metadata keys ending in `-bin` carry binary values.

## 46: What are interceptors in gRPC?

Interceptors wrap every call made by a client or handled by a server, so they run code before and after each RPC. Common uses are attaching auth headers, adding trace context, logging, metrics, and mapping errors. Keeping these in interceptors avoids repeating the same code in every method. In `@grpc/grpc-js` you can pass interceptors when you construct a client or server.

## 47: What is the difference between a service and a method in a .proto file?

A service is a named group of RPC methods that together form one API surface, such as `OrderService`. A method is one remote operation inside that service, with one request type and one response type. A package is a namespace that prevents name clashes between proto files and is used in the fully qualified name, such as `orders.v1.OrderService`. Services are the unit you deploy and version, and methods are the unit you evolve.

## 48: Why does service-to-service gRPC traffic need TLS?

Traffic inside a cluster can still be read or altered by anyone with access to the network, a compromised node, or a misconfigured proxy. TLS encrypts the channel and proves the server's identity to the client. Many teams also require it for compliance, and it is much cheaper to set up from the start than to retrofit later. Certificate rotation then becomes an operational task you need to automate.

## 49: What is mTLS and how does it differ from TLS?

In regular TLS only the server presents a certificate, so the client knows who it is talking to but the server does not verify the client. In mutual TLS (mTLS) both sides present certificates and verify each other. This gives each service a cryptographic identity, which an authorization policy can use to decide which callers are allowed. Meshes often issue and rotate these certificates automatically.

## 50: What is an event in an event-driven system and how does it differ from a command?

An event states something that already happened, such as `OrderPlaced`, and the publisher does not expect a specific reply. A command asks a specific service to do something, such as `ChargeCustomer`, and expects it to be accepted or rejected. Events let many consumers react without the publisher knowing about them, which lowers coupling. Commands make the caller's intent explicit, which is easier to trace and retry.

# Moderate Questions (51-100)

## 51: How do you change a field's type without breaking clients?

You generally cannot change a field's type in place. The safe route is to add a new field with a new number and the new type, dual-write both during a transition period, migrate readers, and then retire the old field with `reserved`. A few changes are wire-compatible, such as switching between `int32` and `int64` for values that fit, but they can still change behaviour when values overflow. Treat every type change as a new field unless you have checked it carefully.

## 52: How do you version a gRPC API?

Put a version in the package name, such as `orders.v1`, and in the service name when needed. Within a version, make only backward and forward compatible changes. When a change is breaking, create `orders.v2` next to `v1`, run both for a deprecation period, and move clients over. Versioning by package keeps old and new code loadable side by side in the same process.

## 53: How do you evolve an enum safely?

In proto3, enums are open: a reader that sees a number it does not know keeps the raw value instead of failing. Add new values with new numbers and handle an unknown value explicitly in clients, usually as a fallback case. Never renumber or reuse an enum value, and reserve removed ones. Do not depend on the enum being exhaustive in old clients, because a newer server can send values they have never seen.

## 54: What happens when you move a field into or out of a oneof?

A `oneof` allows at most one of several fields to be set. Moving an existing field into a oneof is wire-compatible for readers that understand the oneof, but old readers see the fields as independent, so two values can appear together. Removing a field from a oneof can also change which value wins when several are set. Plan these changes like type changes: introduce the new shape alongside the old, then remove the old one after every reader has moved.

## 55: How do you choose between optional and default scalar fields?

Use default scalars for values that always have a meaning, such as a count that defaults to zero. Use `optional` when zero or an empty string is a valid value that must be distinguished from "not provided," such as a partial update or a filter. Message-typed fields already track presence, so you do not need `optional` for them. Document the choice in the contract, because clients rely on it to decide when to send a field.

## 56: How do you design pagination in a gRPC API?

Use cursor-based pagination: the request has a page size and an opaque page token, and the response returns the next token when more results exist. Offsets break when rows are inserted while a client is paging, and they force the database to scan skipped rows. Keep the token opaque so you can change the underlying query later, and make it expire or encode a snapshot when consistency matters.

```proto
message ListOrdersRequest {
  string customer_id = 1;
  int32 page_size = 2;
  string page_token = 3;
}

message ListOrdersResponse {
  repeated Order orders = 1;
  string next_page_token = 2;
}
```

## 57: When should a gRPC method stream instead of returning a large list?

Stream when the result is large, when the client can use early results, or when the data is produced over time. A server streaming method avoids building one huge response in memory and lets the client stop early. Unary paging is still better when clients need random access or a simple retry story. Streaming also changes timeouts: a deadline must cover the whole stream, so set it for the expected duration, not for one message.

## 58: How do you model a long-running operation in gRPC?

Do not keep a unary call open for minutes, because deadlines, proxies, and client restarts will cut it off. Instead, return an operation ID right away from a method like `StartExport`, then let clients check progress with `GetOperation` or subscribe with a server stream. The operation resource stores state, result, and error, so any replica can answer the poll. This pattern is the same one used by Google Cloud APIs.

## 59: How do you propagate deadlines across several hops?

When a service receives a call with a deadline, it should pass a deadline to each downstream call that is no later than its own remaining time, minus a small margin for its own work. Some gRPC libraries do this for you when you pass the incoming call's context along, but in @grpc/grpc-js you compute the remaining time yourself and pass it as the new deadline. Without this, a slow leaf service keeps working after the user has already gone away. Choose deadlines per call based on the caller's budget, not one global constant.

## 60: Which gRPC status codes should be retried and which should not?

`UNAVAILABLE` is the usual retryable code, because it means the request was not processed or the connection failed. `DEADLINE_EXCEEDED` may be retried only if the operation is idempotent, since the work might have finished. `RESOURCE_EXHAUSTED` can be retried after backoff if the server signals capacity pressure. Errors such as `INVALID_ARGUMENT`, `NOT_FOUND`, `PERMISSION_DENIED`, and `FAILED_PRECONDITION` should never be retried without changing the request.

## 61: How do you configure retries in @grpc/grpc-js?

You pass a service config as the `grpc.service_config` channel option. The retry policy lists the number of attempts, backoff timing, and the status codes to retry. Retries are transparent to application code, which is convenient but means you should also use idempotency keys for writes. Keep `maxAttempts` small, since the total time includes every attempt and must fit inside the deadline.

```js
const serviceConfig = {
  methodConfig: [
    {
      name: [{ service: "orders.v1.OrderService" }],
      retryPolicy: {
        maxAttempts: 3,
        initialBackoff: "0.1s",
        maxBackoff: "1s",
        backoffMultiplier: 2,
        retryableStatusCodes: ["UNAVAILABLE"],
      },
    },
  ],
};

const client = new proto.orders.v1.OrderService(
  "dns:///orders.internal:50051",
  creds,
  {
    "grpc.service_config": JSON.stringify(serviceConfig),
  },
);
```

## 62: What is hedging and when is it worth it?

Hedging sends a second copy of a slow request to another replica before the first one has failed, and uses whichever response arrives first. It cuts tail latency for read-only calls where one replica is occasionally slow. The cost is extra load, so limit hedging to a small share of traffic and only for idempotent methods. It is a poor fit for writes and for systems already near capacity.

## 63: Why does gRPC need special load balancing and what are the options?

Because HTTP/2 keeps one connection open per client-backend pair, a layer 4 load balancer spreads connections, not requests, and a few busy clients can overload a few backends. The options are a layer 7 proxy such as Envoy that balances per request, a service mesh that does the same with sidecars, or client-side balancing where the client keeps a connection to each backend and picks one per call. Each option trades operational simplicity against per-request accuracy and client complexity.

## 64: How do you enable client-side round robin in @grpc/grpc-js?

Use a DNS target so the client sees all backend addresses, and set the load balancing policy in the service config. The `round_robin` policy keeps a subchannel to each address and picks one for each call. The `pick_first` default sends everything to a single backend until it fails. Combine this with a headless Kubernetes service so DNS returns every pod IP.

```js
const client = new proto.orders.v1.OrderService(
  "dns:///orders-headless.default.svc.cluster.local:50051",
  grpc.credentials.createInsecure(),
  {
    "grpc.service_config": JSON.stringify({
      loadBalancingConfig: [{ round_robin: {} }],
    }),
  },
);
```

## 65: How does xDS help gRPC load balancing and discovery?

xDS is the family of discovery APIs that Envoy and some gRPC clients use to receive routes, clusters, and endpoints from a control plane. A gRPC client can connect to the control plane directly and receive backend endpoints, weights, and locality data as they change. This lets clients balance by health and locality without a proxy in every call path. Istio and other meshes expose xDS, so you get the same behaviour without writing your own discovery code.

## 66: How do DNS-based discovery and proxy-based discovery differ for gRPC?

With DNS, the client resolves a name to a list of addresses and balances across them, which is simple but slow to react to changes because DNS is cached and refreshed on a timer. With a proxy such as Envoy, the client sends every call to one address and the proxy knows the live endpoints and health. Proxies react faster and can balance per request, but they add a hop and another component to run.

## 67: How do you expose gRPC services to browsers through Envoy?

Enable Envoy's gRPC-Web filter, which converts browser requests into native gRPC for the upstream cluster. The route must match the gRPC service path and the cluster must use HTTP/2. Browser clients use a gRPC-Web library and the same generated code. Because gRPC-Web does not support client streaming or bidirectional streaming from the browser, design browser-facing methods around unary calls and server streams.

## 68: How does a REST gateway work for a gRPC service?

A transcoding gateway, such as grpc-gateway or the Envoy JSON transcoder, reads HTTP rules annotated in the `.proto` file and converts REST-style JSON requests into gRPC calls. The response is converted back to JSON. This gives one implementation with two front doors: gRPC for internal clients and REST for public or legacy callers. The annotations must stay in sync with the contract, and error mapping between gRPC codes and HTTP statuses needs care.

## 69: How do you decide between a synchronous call and an event for a workflow step?

Use a synchronous call when the caller needs the result to continue, such as checking whether stock is available before taking payment. Use an event when the caller only needs to announce a fact and other services can react later, such as sending a confirmation email. Ask what happens to the user if the other service is down for ten minutes. If the answer is "the request fails," use sync. If it is "the work waits," use async.

## 70: How do you implement an orchestration saga?

A central orchestrator, often a small state machine, sends commands to each participant and waits for replies. It records each step's state in its own table, so a restart can resume where it stopped. When a step fails, the orchestrator runs compensations in reverse order. Orchestration keeps the flow in one place, which is easier to test and monitor, at the cost of an extra component that must be highly available.

## 71: How do you implement a choreography saga and what are its risks?

In a choreography saga there is no coordinator. Each service listens for events, does its step, and publishes the next event, so the flow emerges from the subscriptions. It is loosely coupled and avoids a central bottleneck. The risks are that the end-to-end flow exists only in people's heads, cycles can form between handlers, and debugging a stuck order means reading logs from many services. Keep choreography for short flows with few steps.

## 72: How do you publish events reliably from an outbox: polling or log-based CDC?

A polling relay queries the outbox table on a timer, publishes unsent rows in order, and marks them sent. It is simple and works on any database, but adds load and latency. Log-based change data capture, such as Debezium reading the database write-ahead log, publishes new outbox rows with lower latency and no polling queries. CDC needs more infrastructure, so many teams start with polling and move to CDC when latency or load requires it.

## 73: How do consumers avoid processing the same message twice (the inbox pattern)?

An inbox table records the IDs of messages that were already handled. The consumer writes the message ID and its effects in one local transaction, and skips any ID it has already seen. This makes at-least-once delivery behave like exactly-once for the consumer's own database. The inbox must be pruned over time, and the message ID must come from the producer, not be generated by the consumer.

## 74: How do you tune circuit breaker thresholds and the half-open state?

Set the failure threshold on a rolling window, such as errors over the last 20 seconds, and require a minimum number of requests before opening. Otherwise a single failure at low traffic trips the breaker. Use a cool-down that is long enough for the dependency to recover, and in half-open state allow only a few trial calls so that a still-broken dependency is not flooded. Measure how often the breaker opens in production, because a breaker that flaps is a signal too.

## 75: How do you combine timeouts, retries and circuit breakers in the right order?

Apply the overall deadline first, so no part of the chain can exceed the caller's budget. Put the circuit breaker around the attempt, so every retry counts toward the breaker's failure rate and open breakers fail fast. The retry wraps the breaker, and each attempt gets a per-attempt timeout inside the overall deadline. Reversing the order, for example retrying outside a breaker that is open, wastes time and load.

## 76: How do you keep the Node.js event loop healthy in a gRPC service?

Node.js runs all JavaScript on one event loop, so a CPU-heavy handler blocks every other call on that process, including health checks. Keep handlers I/O-bound, and move heavy work such as image processing, large JSON transforms, or crypto to `worker_threads` or a separate worker pool. Measure event loop delay with `perf_hooks.monitorEventLoopDelay()` and alert on it. Scaling out with more pods helps only when each pod has headroom.

## 77: How do you propagate trace context across gRPC calls?

OpenTelemetry instrumentation puts the W3C `traceparent` (and optionally `tracestate`) value into gRPC metadata on the way out, and reads it on the way in. The receiving service continues the same trace with a new child span. You need to do this in both the client and the server interceptors, or the trace breaks at the first hop. Verify it with a test request that returns the trace ID in its logs.

## 78: How do you return rich error details in gRPC?

The standard way is the `google.rpc.Status` model, where the status code and message are accompanied by typed detail messages, such as `BadRequest` with field violations or `RetryInfo` with a suggested delay. Clients can read these details programmatically instead of parsing strings. Keep the details stable, because they are part of the public contract. Do not leak stack traces or internal identifiers into them.

## 79: How do you implement health checking for gRPC services?

The gRPC health checking protocol defines a `Check` method (and optionally `Watch` for streaming updates) under the `grpc.health.v1` service. Kubernetes and load balancers can call it to decide whether an instance receives traffic. Report `SERVING` only when the instance can actually handle requests, such as after its database connection and caches are ready. Keep liveness and readiness separate so a slow dependency does not cause restarts.

## 80: How do you shut down a gRPC server gracefully in Node.js?

On SIGTERM, first stop accepting new work, usually by failing the readiness check so the load balancer removes the pod. Then call `server.tryShutdown()`, which waits for in-flight calls to finish, and fall back to `server.forceShutdown()` after a timeout shorter than the pod's termination grace period. Close your database and other clients after the server has stopped.

```js
process.on("SIGTERM", () => {
  ready = false; // readiness check now returns NOT_SERVING
  const timer = setTimeout(() => server.forceShutdown(), 20000);
  server.tryShutdown(() => {
    clearTimeout(timer);
    process.exit(0);
  });
});
```

## 81: What are gRPC keepalive settings and when do you need them?

Keepalive pings detect dead TCP connections that would otherwise look open for minutes, which happens after a network partition or a silent NAT timeout. Clients set `grpc.keepalive_time_ms` and `grpc.keepalive_timeout_ms`, and servers must allow those pings through `grpc.http2.min_time_between_pings_ms` and related options. Too frequent pings get the connection closed with `GOAWAY`, so tune them to the network, not to the lowest value you can find.

## 82: How do you organize shared .proto files across many repositories?

Most teams keep the protos in a dedicated repository or a folder with clear ownership, versioned by package, and publish generated code as packages for each language. Consumers depend on a released version, not on a moving branch. Use a tool such as `buf` to generate code consistently and to enforce the same rules everywhere. Avoid copying proto files between repositories, because the copies drift quickly.

## 83: How do you use buf to catch breaking changes?

`buf lint` checks naming and structure rules, and `buf breaking` compares the current protos with a reference, such as the main branch or the last release, and reports wire-incompatible changes. Run both in CI so that a change that would break old clients fails before merge. Choose the breaking rule set that matches how you call the API, since `WIRE_JSON` is stricter than `WIRE`. Use the output as a review aid, not as the only check.

## 84: How does an API gateway handle authentication and rate limits for gRPC?

The gateway validates the caller's token, for example a JWT, and forwards identity to services as metadata or a verified header. Rate limits can be applied per API key, per user, or per method, using a shared counter such as Redis or a gateway-level rate limit service. Return `RESOURCE_EXHAUSTED` with a retry hint when limits trip. Services should still check authorization themselves, because the gateway is not the only path into the system.

## 85: How do you decide whether to split a monolith by data or by function first?

Splitting by function moves a capability and its endpoints into a new service, then the data follows. Splitting by data moves the tables first and makes the new service own them. Function-first works when the capability is clear and its data is mostly separate. Data-first is safer when several features share tables, because you first remove the cross-table joins and then move code. In practice, the boundary is found by looking at which tables change together.

## 86: How do you build a read model that combines data from several services?

Subscribe to events from each owning service and maintain a denormalized projection in a store built for the query, such as a search index or a reporting table. This is the query side of CQRS. The projection is eventually consistent, so the UI must tolerate a short delay. Rebuild it from the event log if a bug corrupts it, which requires events to be retained long enough.

## 87: What is a distributed monolith and how do you avoid it?

A distributed monolith has many services that must be deployed together, share a database, or call each other in long synchronous chains. It keeps the costs of microservices but none of the benefits. Avoid it by giving each service its own data, avoiding shared libraries that embed business logic, keeping call chains short, and making contracts backward compatible so teams can deploy independently. A good test is whether one team can release its service without coordinating with others.

## 88: How do you test contracts between a consumer and a provider?

Consumer-driven contract testing lets each consumer record the requests it makes and the responses it needs. The provider verifies those recorded expectations in its own build, so a change that breaks a real consumer fails the provider's pipeline. Pact is a common tool for HTTP, and the same idea applies to gRPC with recorded requests. Contract tests catch integration drift that unit tests and mocks miss.

## 89: How do you run a canary release of a gRPC service with a mesh?

Deploy the new version next to the old one, then use a traffic split rule to send a small percentage of calls to the canary. Watch error rate, latency, and saturation for both versions, using metrics labelled by version. Increase the share gradually if the canary is healthy, and roll back by changing the weight, not by redeploying. Make sure the canary's dependencies are also compatible, since a canary can break a downstream service.

## 90: How do you pass authentication between services?

Users authenticate at the edge, and the gateway or the first service issues a token that carries the identity and scopes. Internal calls can forward the user token in metadata, or exchange it for a short-lived service token with narrower scope, so that a compromised service cannot replay a long-lived user token. The receiving service validates the token, usually by checking a signature and expiry, and then authorizes the operation.

## 91: How do you keep a monolith and its new service consistent during a feature-by-feature cutover?

For the duration of the cutover, one of the two systems is the source of truth for each feature at any time. Changes made in one must reach the other through a sync job, an event, or a dual-write with reconciliation. Keep a per-feature flag so you can switch the routing back quickly. Compare results between the two systems for a while with shadow reads before you stop writing to the old one.

## 92: How do you migrate a table to a new service without downtime?

Use an expand and contract approach. First the new service reads and writes the new store while the old code keeps working. Backfill historical rows in batches, and during the backfill, apply live changes to both stores or capture them with CDC. Verify with comparison queries, switch reads, then stop writes to the old table and remove it once nothing depends on it.

## 93: What is the backend-for-frontend pattern and how does it relate to gRPC?

A backend-for-frontend (BFF) is a thin service owned by a frontend team. It calls several internal services, usually over gRPC, and returns exactly the data one UI needs. This keeps the internal contracts stable and stops browsers from making many chatty calls. The BFF should contain presentation logic and aggregation only, not core business rules.

## 94: How do you debug a slow gRPC call that crosses several services?

Start with the trace for one slow request and look for the span with the largest self time, not the largest total time. Compare the client-side span duration with the server-side span to separate network and queueing delay from handler work. Check whether deadlines were hit and whether retries happened, since a retry can hide the first failure. Then look at the dependency's own metrics, such as connection pool wait time or lock contention.

## 95: How does a gRPC client recover after a server restart?

The channel moves between states such as IDLE, CONNECTING, READY, and TRANSIENT_FAILURE, and reconnects with exponential backoff. Calls made while the channel is in transient failure fail fast with `UNAVAILABLE` or wait, depending on the wait-for-ready setting. Keep the client object alive instead of creating a new one per call, since each new client creates a new channel. Monitor connectivity state changes so you can alert on sustained failures.

## 96: How do you handle very large payloads in gRPC?

Split large data into streamed chunks for uploads and downloads, and set a clear total size limit. For very large files, or data that many services need, store the object in blob storage such as S3 and send a signed URL or an ID in the message. This keeps the RPC path fast and lets clients download with standard tools. Do not raise the message size limit to solve a design problem.

## 97: How do you keep event ordering in a partitioned log such as Kafka?

Ordering is guaranteed only within one partition, so you choose a partition key that groups events that must stay in order, such as the order ID or the account ID. Events for different keys can be processed out of order, so the consumer must not assume a global order. Set idempotent producers and careful retry settings so that a retried send does not reorder records.

## 98: What is the difference between a request ID and a correlation ID?

A request ID identifies one inbound request at one service, often generated at the edge and logged there. A correlation ID ties together all the work caused by one user action across services, and it should be passed along unchanged. In tracing systems the trace ID plays the correlation role. Log both in every service, so you can search for one request and see everything it touched.

## 99: Should business errors be status codes or fields in the response?

Use gRPC status codes for failures of the call itself, such as invalid input, missing permissions, or unavailable dependencies. For expected business outcomes that are part of normal flow, such as a payment being declined by the bank, a typed response field is often clearer and avoids confusing retry logic. Document which errors appear as status codes and which as response fields, and keep that rule the same for every method.

## 100: How do you version event schemas used across teams?

Store event schemas in a schema registry, such as Confluent Schema Registry or a Protobuf-based registry, and set a compatibility mode per topic, for example backward compatible. Producers register the schema on publish, and the registry rejects incompatible changes before messages are sent. Consumers must ignore unknown fields and tolerate new enum values. Versioned topic names, such as `order-placed.v2`, are the fallback when a change is truly breaking.

# Advanced Questions (101-150)

## 101: How would you design the communication layer for a platform with 200 microservices?

Start with a contract repository and a code generation pipeline so every service has typed clients. Use gRPC for synchronous calls with deadlines and retries defined in a shared service config, and an event broker with a schema registry for asynchronous flows. Put a mesh or a proxy layer in charge of mTLS, discovery, and per-method telemetry, and keep the API gateway for external traffic. Define ownership rules, a catalogue of services with their owners and SLOs, and a review process for breaking changes, since most failures at this scale come from coordination, not from the network.

## 102: Design the checkout flow across inventory, payment and shipping.

The checkout service starts an orchestration saga with a durable state record. It reserves stock with a command that expires automatically if the saga is abandoned, then charges the payment provider using an idempotency key derived from the order ID. If payment succeeds, shipping is requested; if shipping fails, the saga refunds the payment and releases the stock. Every command carries the order ID and a deadline, and the saga resumes from its stored state after a crash. The UI shows an order status that the saga updates, so users see pending and final states instead of a hanging spinner.

## 103: How do you handle exactly-once processing in a microservice system?

Exactly-once delivery across a network is not achievable in general, so most systems use at-least-once delivery with idempotent processing. The consumer records message IDs in the same transaction as its state change, which gives exactly-once effects inside one database. For effects on external systems, pass an idempotency key so the external system deduplicates. Kafka's transactional producers give exactly-once within Kafka, but they do not extend to a database or an email provider.

## 104: How do HTTP/2 flow control and backpressure affect gRPC streaming throughput?

HTTP/2 gives each stream and each connection a flow control window, and the receiver grants more bytes as it consumes data. If the receiver is slow, the sender stops once the window is full, which is correct backpressure. Throughput is then limited by the window size and the round-trip time, so high-latency links need larger windows to reach their bandwidth. In application code, check the return value of `write()` and wait for `drain` so you do not buffer unlimited data in memory.

## 105: How does head-of-line blocking affect gRPC and how does HTTP/3 change it?

HTTP/2 multiplexes streams over one TCP connection, so a single lost packet stalls every stream on that connection until it is retransmitted. This is head-of-line blocking at the transport layer. HTTP/3 runs over QUIC on UDP, where each stream recovers independently, so one loss delays only that stream. gRPC over HTTP/3 is still less common than over HTTP/2, so check your proxies and libraries before relying on it.

## 106: How does @grpc/grpc-js manage channels and subchannels?

A `Client` owns one channel, which represents a logical connection to a target. The channel resolves the target into addresses, and for each address it keeps a subchannel that holds a real HTTP/2 connection. The load balancing policy chooses a subchannel for each call, and the channel tracks a connectivity state that drives reconnection. Creating many clients creates many channels, each with its own connections, so share clients across requests within a process.

## 107: How do you size connection pools and concurrent streams for gRPC?

HTTP/2 servers advertise a maximum number of concurrent streams per connection, and clients queue calls beyond that limit. If you have a few long-lived connections and many concurrent streams, calls will wait in the client queue and latency will climb. Add connections or backends when the queue is non-empty, and measure queueing time separately from handler time. Remember that each connection costs memory and file descriptors on both sides, so the number of connections across a fleet multiplies quickly.

## 108: What happens to in-flight RPCs during a rolling deploy, and how do you avoid dropped requests?

During shutdown the server sends a GOAWAY frame, which tells clients not to start new streams on the connection while the existing ones finish. Combined with a readiness check that fails first, this lets new traffic go to healthy pods while old calls complete. Set the pod termination grace period longer than your longest typical call and shorter than the deadline you enforce on the client side. Calls that are not idempotent must still be retried safely, because a connection can drop after the server has done the work.

## 109: How do you prevent a retry storm across a call graph?

A retry storm happens when each layer retries, so a failure at the bottom multiplies into many times more calls. Retry at one layer only, usually the one closest to the failure, and keep attempt counts small. Use a retry budget, which limits retries to a fixed fraction of total traffic, and add jitter so that clients do not retry in sync. Circuit breakers and backpressure from the server then stop the storm before it spreads.

## 110: How do you shed load and apply admission control in a gRPC server?

Admission control rejects work early when the server is saturated, instead of letting queues grow until everything times out. Check concurrency limits or queue length before starting a handler, and return `RESOURCE_EXHAUSTED` or `UNAVAILABLE` quickly with a retry hint. Prioritize by method or by caller, so critical traffic survives overload. Shedding early keeps latency bounded and gives the autoscaler a clear signal.

## 111: What is a cascading failure and what limits it?

A cascading failure starts when one slow dependency causes its callers to back up, which then makes their callers slow, and so on until the whole system is down. Timeouts bound how long each call can hold resources, circuit breakers stop calls to a known bad dependency, bulkheads keep one pool from taking all the threads, and load shedding protects the server itself. A retry budget keeps the recovery from making things worse. Test these limits with fault injection before you rely on them.

## 112: Design a real-time notification system that holds millions of gRPC streams.

Each user device holds a server streaming RPC to a gateway tier that terminates connections and is horizontally scaled. The gateway subscribes to a pub/sub topic per user or per shard and fans out messages to the matching streams. Connection state, such as which gateway holds which user, lives in a fast store with short TTLs, and reconnects use a resume token so clients can request messages missed during an outage. Plan for millions of idle connections by tuning file descriptors, keepalives, and memory per connection, and treat delivery as at-least-once with client-side deduplication by message ID.

## 113: How do you design a gRPC API for mobile clients on poor networks?

Keep messages small and calls few, so that each round trip is worth the cost. Use gRPC-Web or Connect only where needed; native mobile clients can use HTTP/2 with compression. Set generous but bounded deadlines, and retry only idempotent calls with backoff that respects network changes. Store writes locally and send them as an idempotent queue when connectivity returns, so the user does not lose data on a dropped connection.

## 114: How do you define authorization policies and workload identity across a mesh?

Each workload gets a cryptographic identity, usually a SPIFFE ID issued by the mesh, and mTLS proves it on every connection. Authorization policies then allow or deny calls based on source identity, destination method, and sometimes request attributes such as headers. Keep policies default deny, scoped per service, and managed as code. Application-level checks, such as whether a user can view an order, still belong in the service.

## 115: How do you protect a gRPC service from malicious protobuf payloads?

Set limits on the maximum receive message size and on the size of the request body, since large messages consume memory before validation. Many protobuf parsers also cap nesting depth, but that default may not match your service, so enforce your own rules for repeated fields and string lengths in validation code. Unknown fields are kept and can be used to bloat storage if you copy messages around, so strip or cap them where they are persisted. Rate limit by caller, since a valid but huge request can be as harmful as a malicious one.

## 116: How do you authorize each method with interceptors and a policy engine?

An interceptor extracts the caller identity and the method name, then asks a policy engine such as OPA whether the caller may perform that method on the resource. Keeping the rule set outside the code lets security teams change policies without a release. Pass the resource attributes the policy needs, such as tenant and owner, from the handler, because the interceptor cannot always see them. Log every denial with the policy decision ID so audits can reconstruct the reason.

## 117: How do you handle a call to a legacy SOAP system from a gRPC service?

Wrap the SOAP service in an adapter service that exposes a gRPC interface to the rest of the platform. The adapter translates requests and responses, maps SOAP faults to gRPC status codes, and applies timeouts, retries, and circuit breaking around the slow, fragile dependency. Keep the adapter stateless and deploy it with the same observability as other services. Plan to retire the legacy system behind the adapter so the adapter does not become permanent.

## 118: How do you keep data consistent across services for reporting?

Reporting should not query operational databases across service boundaries. Instead, each service publishes its changes as events, through an outbox or CDC, and a pipeline loads them into a warehouse or lake. Reports are then consistent within the pipeline's latency, and they do not add load to the services. Make the event schemas stable and versioned, because the reporting pipeline becomes another consumer of every contract.

## 119: When is event sourcing a good fit and what are its operational costs?

Event sourcing stores the sequence of state changes as the source of truth, and the current state is derived by replaying them. It fits domains that need a full audit trail, temporal queries, or flexible rebuilding of read models, such as payments or inventory ledgers. Costs include snapshotting for long streams, careful handling of event schema changes over years, and a harder learning curve for the team. Use it for the parts of the system where history is the business value, not everywhere.

## 120: How do you govern a schema registry shared by many teams?

Assign owners for each schema or domain, and require a review for every change that touches a shared topic or contract. Set compatibility rules per subject, enforce them in CI and in the registry, and publish a deprecation policy with dates. Give teams a self-service path to create new subjects with defaults, so governance does not become a bottleneck. Track which consumers use each schema version, so you know who is affected before a removal.

## 121: How do you roll out a breaking change to a public gRPC API?

Introduce a new version of the API rather than changing the existing one, and run both side by side. Announce the deprecation with a date, emit warnings through metadata or logs when the old version is used, and give clients a migration guide and examples. Track usage per client, contact the heavy users, and only remove the old version after usage reaches an agreed threshold and the deadline has passed. Keep the cost of supporting both versions in mind when you set the timeline.

## 122: How do you design idempotency keys for payment-style APIs?

The client generates a unique key for each logical operation and sends it with every retry of that operation. The server stores the key with the request fingerprint and the final response, in the same transaction as the side effect, and returns the stored response for repeats. Keys should expire after a window that covers realistic retries, and a repeat with the same key but a different request body should be rejected. This pattern is what makes retries of a charge safe.

## 123: How do you handle time in a distributed system: clock skew, deadlines and TTLs?

Clocks on different machines drift, so never compare timestamps from two hosts as if they were exact, and do not use wall-clock time to order events across services. Deadlines in gRPC are sent as a remaining duration, which avoids most skew problems between hops, but each host still reads its own clock to enforce them. For ordering, use logical clocks, sequence numbers from the owning service, or the partition offset in a log. Use TTLs for cache and lock expiry, and allow some slack for skew.

## 124: How do you observe a service mesh and its services?

Start with the golden signals or RED metrics for each service and method: request rate, error rate, and latency histograms, labelled by method and caller. Mesh proxies provide these automatically, which gives consistent data even for services without instrumentation. Add saturation metrics such as queue length, connection pool wait time, and event loop delay in Node.js. Use traces for individual slow requests and metrics for trends, and keep label cardinality under control.

## 125: How do you plan capacity and cost for a microservice fleet?

Measure per-service load in requests per second and CPU and memory per request, then convert those into replicas with a safety margin for failures and deploys. Load test the critical paths at two to three times expected peak to find the bottleneck, which is often a database connection pool rather than CPU. Track the cost of cross-service calls, such as serialization, proxies, and logs, because chatty designs are expensive. Revisit the numbers each quarter, since traffic patterns and code change.

## 126: How do you handle a poison message in an event-driven consumer?

A poison message is an event that fails every time, so retrying it blocks the partition or queue behind it. Use a bounded retry with backoff, then move the message to a dead-letter queue with the error and the attempt count. The consumer continues with the next message, which keeps the system moving. Alert on DLQ growth, and provide a tool to inspect, fix, and replay messages once the bug is fixed.

## 127: How do you run gRPC across multiple regions?

Route clients to the nearest region with locality-aware load balancing, and keep the data for a user's requests in one home region when possible. Cross-region calls add latency that cannot be removed, so avoid putting many sequential calls across regions in one user action. Failover needs health-based routing and clear rules for which data can be served from a standby, since replicated data may be stale. Test regional failover on a schedule, not only in an incident.

## 128: How do you handle a query that needs data from many services?

A fan-out query calls each service in parallel with a shared deadline and merges the results. Partial failure is the main risk: decide whether the response can be returned without one source, and mark the missing part explicitly rather than failing the whole page. Limit the fan-out size and the number of concurrent calls, so a large request does not overload the services. If the query is common, a read model that is kept up to date by events is usually better than fan-out on every request.

## 129: Design the API and internals of a product catalog search service that other services call.

The catalog owns product data and publishes change events, and a search index is built from those events. Callers use a gRPC `Search` method with a query, filters, a page size, and a cursor, and receive results with stable IDs and a score. The service keeps the index in an engine such as OpenSearch and caches popular queries with short TTLs. Latency targets come from the caller's deadline, and the service sheds load when the index is saturated, returning a clear `RESOURCE_EXHAUSTED` status.

## 130: Design the communication for a ride-matching service.

Driver locations arrive as a high-rate stream from the driver apps, so they go to a streaming ingestion path and are stored in a geospatial index with a short TTL. Matching is a synchronous gRPC call from the trip service that asks for nearby candidate drivers with a tight deadline, and it returns a ranked list. Assignment is a command with an idempotency key, and the result is published as an event that notifies riders and drivers. If matching is slow, the trip service falls back to a wider search radius rather than blocking the rider.

## 131: Design a chat messaging system that uses gRPC bidirectional streams.

Each client keeps a bidirectional stream to a gateway, which sends new messages to the client and accepts sends from it. Messages are persisted before they are acknowledged, and every message gets a per-conversation sequence number, so clients can detect gaps after a reconnect and fetch missed messages with a cursor. Fan-out to members uses a pub/sub topic per conversation, and presence is a separate low-priority stream. Clients send a client message ID with each message so the server can deduplicate retries.

## 132: Design a file upload and sync service using streaming.

The client uploads with a client streaming RPC in chunks, and the server writes each chunk to object storage through a multipart upload, then commits the file only when the final chunk arrives. The commit writes metadata and an event that other devices receive from a server stream. Each chunk carries an offset so an interrupted upload can resume from the last confirmed offset. Checksums on each chunk and on the whole file catch corruption before the file is visible.

## 133: Design the API for a video transcoding pipeline using asynchronous jobs.

Clients call `CreateJob` with the source location and the desired renditions, and receive a job ID immediately. Workers pull jobs from a queue, transcode, and write results to storage, and they publish progress events. Clients poll `GetJob` or subscribe to a server stream of job updates, and the final status reports the output locations or a structured error. Failed jobs are retried a limited number of times, and jobs that keep failing move to a dead-letter queue with the reason.

## 134: How do you handle partial failure in a scatter-gather call?

Send all requests in parallel with one overall deadline, and collect results as they arrive. When the deadline passes, use the responses you have and mark the missing sources in the response, rather than waiting for the slowest service. Decide per source whether it is required, in which case the whole request fails, or optional, in which case the response degrades. Hedged requests to a second replica can recover slow sources before the deadline.

## 135: How do you choose between a monolith, a modular monolith and microservices for a team of eight?

For eight engineers, a modular monolith is usually the best starting point. It gives clear module boundaries, one deployment, and simple local debugging, while letting the team learn the domain. Microservices become worth it when specific parts need independent scaling, when separate teams need independent release cycles, or when a part has different reliability or security needs. Extract a service only when a boundary has proven itself inside the monolith.

## 136: How do you handle a backward-incompatible internal event in a long-lived system?

Publish the new event under a new type or topic, and run a transition period where the producer emits both versions. Consumers migrate one by one, and each one reports when it no longer reads the old version. Once no consumer depends on the old version and the retention window has passed for replays, stop producing it. Document the change in the schema registry and in the team's changelog.

## 137: What are the trade-offs between the sidecar and ambient service mesh models?

A sidecar model runs a proxy next to every workload, which gives per-pod isolation and fine-grained L7 policy, but it adds memory and CPU per pod and restarts for proxy upgrades. An ambient model moves L4 functions to a per-node component and adds L7 processing only where needed, which lowers overhead and simplifies upgrades. The ambient approach can change where failures happen and how policies are enforced, so test both paths. Choose based on your scale, your need for L7 features everywhere, and your tolerance for operating change.

## 138: How does gRPC handle connection draining during scale-down?

A server that wants to stop accepting new streams on a connection sends a `GOAWAY` frame with the last stream it processed. Clients finish the in-flight streams and open new connections for new calls, usually to another backend. Load balancers that understand this stop sending new calls to the draining backend. Scale-down is safe only when the server sends `GOAWAY` and waits for existing calls, so test it rather than assuming it.

## 139: How do you protect a database from many replicas of a gRPC service?

Multiply the connection pool size by the number of replicas and the number of pods to see the real total, and compare it with the database's connection limit. Use a connection pooler such as PgBouncer or RDS Proxy to multiplex many app connections onto fewer database connections. Set per-pod pool sizes that fit the math, and add query timeouts so that slow queries do not hold connections. Autoscaling can make this worse, so include the maximum replica count in the calculation.

## 140: How do you run scheduled jobs across several services without duplicates?

Use a scheduler service or the platform's cron mechanism, and make the job itself idempotent so a duplicate run does no harm. For a job that must run once, take a distributed lock with a lease and renew it while the job runs. Store the job's progress so that a restart resumes instead of starting over. Log each run with a run ID so you can see missed or doubled executions.

## 141: How do you use expand and contract when several service versions share a database?

Expand by adding the new columns or tables in a backward compatible way, with defaults or nullable fields, so the old code keeps working. Deploy code that writes both shapes and reads the new one when available. Backfill the data, then contract by removing the old columns once no running version uses them. Each step is a separate deploy, so you can stop at any point and roll back.

## 142: How do you handle caching across service calls and invalidate it with events?

Cache responses at the consumer with a TTL that matches how stale the data may be, and cache with keys that include the version or the tenant. When the owning service changes the data, it publishes an event that the cache consumer uses to delete or update the affected keys. Events can be lost or delayed, so the TTL remains the backstop. Avoid caching data that must be read after a write in the same user flow, or read it from the source.

## 143: How do you design saga compensation for an action that cannot be undone?

Sending an email or shipping a package cannot be reversed, so place these steps last in the saga, after all reversible steps have succeeded. If an earlier step fails, the saga never reaches the irreversible step. When an irreversible step must happen earlier, model its compensation as a corrective action, such as sending a correction notice, and make the business accept that outcome. Record the state transitions so support teams can see what was done.

## 144: How do you test a distributed system?

Test each service with contract tests and local integration tests against real dependencies in containers. For the whole system, run end-to-end tests on a small set of critical flows, and use fault injection to add latency, drop connections, and return errors from dependencies. Check that timeouts, retries, and circuit breakers behave as designed under these faults. Run the tests in a staging environment that matches production topology, since many failures depend on scale and network layout.

## 145: How do you handle service ownership, on-call and the cost of running many services?

Each service needs a named owning team, a runbook, dashboards, and an on-call rotation that is responsible for its SLOs. Track the cost of each service in engineering time and infrastructure, and retire services that no longer earn their keep. Limit the number of services one team owns, so that operations remain realistic. A service without an owner is the first sign of a distributed monolith turning into an unmanaged one.

## 146: How do you design rate limiting for a gRPC API across many instances?

A token bucket is a common algorithm: each caller gets a bucket that refills at a set rate and allows short bursts. To enforce it across instances, keep the counters in a shared store such as Redis, using atomic operations, or accept approximate limits that each instance enforces locally with its share of the quota. Apply limits per API key and per method, and return `RESOURCE_EXHAUSTED` with a retry hint. Measure the cost of the shared store, because it adds a network call to every request.

## 147: How do you design an audit log across services?

Each service records security-relevant actions, such as a permission change or a payment refund, with the actor, the target, the time, and the request ID. The audit events go to an append-only store with restricted write access, separate from the operational database. Make the events part of the contract so their schemas are versioned and reviewed. Verify the log with periodic reconciliation against the source systems.

## 148: How do you handle a GDPR deletion request across microservices?

Each service that holds personal data must delete or anonymize its part of the user's data, and the request must reach all of them reliably. Publish a deletion event with the user ID and let every owning service consume it, using an inbox to ensure the work is done once. Track completion per service and retry failures, and keep a record that the deletion was done without keeping the personal data. Backups and logs have their own retention rules, so document how they are handled.

## 149: A service's p99 latency doubled after a deploy. How do you debug it?

First check whether the change is in the deploy: compare the latency by version, and roll back if the regression is clear and the rollback is safe. Then look at the traces for slow requests, and compare the spans between the old and new versions to find which call grew. Check for new retries, changed deadlines, larger payloads, or an extra downstream call. Finally look at saturation signals such as connection pool wait, event loop delay, and garbage collection, since a latency rise often comes from a resource limit, not from the code path itself.

## 150: Design a multi-tenant SaaS platform where a noisy tenant must not affect others.

Tag every request with a tenant ID at the gateway, and carry it in metadata so that every service can enforce limits. Apply per-tenant rate limits and concurrency quotas at the edge and in the services, with separate queues for expensive work so one tenant's batch job cannot fill the shared queue. Use bulkheads for shared dependencies, and consider dedicated pools or cells for large tenants that need strict isolation. Monitor per-tenant latency and error rates, and alert on tenants whose usage changes sharply, so capacity can be added or quotas adjusted before others feel it.
