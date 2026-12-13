# System Design with REST APIs Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 interview questions and answers on designing systems around REST APIs: 50 easy, 50 moderate and 50 advanced. The easy questions cover core concepts, the moderate ones cover practical patterns and trade-offs, and the advanced ones cover scale, failure modes, security and scenario-based design. HTTP semantics follow RFC 9110 and RFC 9111, error bodies follow RFC 9457 (problem details), and code examples use Node.js with Express 5 or Fastify 5.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is REST and how is it different from RPC-style APIs?](#1-what-is-rest-and-how-is-it-different-from-rpc-style-apis)
- [2: Which REST constraints matter most in practice?](#2-which-rest-constraints-matter-most-in-practice)
- [3: How do you model resources in a REST API?](#3-how-do-you-model-resources-in-a-rest-api)
- [4: What is the difference between a collection and a singleton resource?](#4-what-is-the-difference-between-a-collection-and-a-singleton-resource)
- [5: Should URLs contain nouns or verbs?](#5-should-urls-contain-nouns-or-verbs)
- [6: When should sub-resources be nested, and when should nesting be avoided?](#6-when-should-sub-resources-be-nested-and-when-should-nesting-be-avoided)
- [7: Which HTTP methods are idempotent, and why does that matter?](#7-which-http-methods-are-idempotent-and-why-does-that-matter)
- [8: What does it mean for a method to be safe?](#8-what-does-it-mean-for-a-method-to-be-safe)
- [9: What is the difference between PUT and PATCH?](#9-what-is-the-difference-between-put-and-patch)
- [10: What is the difference between 401 and 403?](#10-what-is-the-difference-between-401-and-403)
- [11: When should an API return 200, 201, 202 or 204?](#11-when-should-an-api-return-200-201-202-or-204)
- [12: When should an API return 400, 422 or 409?](#12-when-should-an-api-return-400-422-or-409)
- [13: When should an API return 404 and when 410?](#13-when-should-an-api-return-404-and-when-410)
- [14: How should clients treat 5xx responses?](#14-how-should-clients-treat-5xx-responses)
- [15: How should an API respond when a client exceeds its rate limit?](#15-how-should-an-api-respond-when-a-client-exceeds-its-rate-limit)
- [16: What is the Location header for?](#16-what-is-the-location-header-for)
- [17: Should responses use an envelope?](#17-should-responses-use-an-envelope)
- [18: What is content negotiation?](#18-what-is-content-negotiation)
- [19: When should you use path parameters and when query parameters?](#19-when-should-you-use-path-parameters-and-when-query-parameters)
- [20: How should filtering be designed?](#20-how-should-filtering-be-designed)
- [21: How does sorting work in a REST API?](#21-how-does-sorting-work-in-a-rest-api)
- [22: Why does a list endpoint need pagination?](#22-why-does-a-list-endpoint-need-pagination)
- [23: What is HATEOAS and is it worth implementing?](#23-what-is-hateoas-and-is-it-worth-implementing)
- [24: What does statelessness mean and why does it help scaling?](#24-what-does-statelessness-mean-and-why-does-it-help-scaling)
- [25: What is the difference between a resource and a representation?](#25-what-is-the-difference-between-a-resource-and-a-representation)
- [26: How do you version an API, and why not version every change?](#26-how-do-you-version-an-api-and-why-not-version-every-change)
- [27: What is CORS and why does it matter for REST APIs?](#27-what-is-cors-and-why-does-it-matter-for-rest-apis)
- [28: What do Content-Type and Accept do in a JSON API?](#28-what-do-content-type-and-accept-do-in-a-json-api)
- [29: Why does caching matter for REST APIs, and which layers can cache responses?](#29-why-does-caching-matter-for-rest-apis-and-which-layers-can-cache-responses)
- [30: What is Last-Modified, and how does it compare with an ETag?](#30-what-is-last-modified-and-how-does-it-compare-with-an-etag)
- [31: What is the difference between authentication and authorization in an API?](#31-what-is-the-difference-between-authentication-and-authorization-in-an-api)
- [32: How should a bearer token be sent, and what should the server check?](#32-how-should-a-bearer-token-be-sent-and-what-should-the-server-check)
- [33: When is an API key appropriate, and what are its limits?](#33-when-is-an-api-key-appropriate-and-what-are-its-limits)
- [34: What role does TLS play in a REST API?](#34-what-role-does-tls-play-in-a-rest-api)
- [35: What does an API gateway do at a basic level?](#35-what-does-an-api-gateway-do-at-a-basic-level)
- [36: How do you decide resource boundaries across microservices?](#36-how-do-you-decide-resource-boundaries-across-microservices)
- [37: What is an OpenAPI document used for?](#37-what-is-an-openapi-document-used-for)
- [38: What is the difference between contract-first and code-first API design?](#38-what-is-the-difference-between-contract-first-and-code-first-api-design)
- [39: What should an error response contain at a minimum?](#39-what-should-an-error-response-contain-at-a-minimum)
- [40: Why do APIs enforce rate limits?](#40-why-do-apis-enforce-rate-limits)
- [41: When should an API respond synchronously, and when asynchronously?](#41-when-should-an-api-respond-synchronously-and-when-asynchronously)
- [42: What is a webhook at a basic level?](#42-what-is-a-webhook-at-a-basic-level)
- [43: What is a chatty API, and why does it hurt performance?](#43-what-is-a-chatty-api-and-why-does-it-hurt-performance)
- [44: What is the purpose of a request ID header?](#44-what-is-the-purpose-of-a-request-id-header)
- [45: How do HTTP keep-alive and connection reuse affect API performance?](#45-how-do-http-keep-alive-and-connection-reuse-affect-api-performance)
- [46: What naming conventions should resource URLs follow?](#46-what-naming-conventions-should-resource-urls-follow)
- [47: Why should timestamps use ISO 8601 in API payloads?](#47-why-should-timestamps-use-iso-8601-in-api-payloads)
- [48: What makes a good resource identifier?](#48-what-makes-a-good-resource-identifier)
- [49: How does the Link header help clients navigate collections?](#49-how-does-the-link-header-help-clients-navigate-collections)
- [50: What do the five HTTP status code classes signal to clients?](#50-what-do-the-five-http-status-code-classes-signal-to-clients)

### Moderate Questions (51-100)

- [51: What are the trade-offs between offset and cursor pagination?](#51-what-are-the-trade-offs-between-offset-and-cursor-pagination)
- [52: How do you implement keyset (cursor) pagination on an indexed column?](#52-how-do-you-implement-keyset-cursor-pagination-on-an-indexed-column)
- [53: How do you keep pagination stable when sort values tie?](#53-how-do-you-keep-pagination-stable-when-sort-values-tie)
- [54: How do you design an idempotency key for a POST endpoint such as creating a payment?](#54-how-do-you-design-an-idempotency-key-for-a-post-endpoint-such-as-creating-a-payment)
- [55: What should an idempotency record store, and how do you fingerprint the request body?](#55-what-should-an-idempotency-record-store-and-how-do-you-fingerprint-the-request-body)
- [56: What happens when two requests with the same idempotency key arrive at the same time?](#56-what-happens-when-two-requests-with-the-same-idempotency-key-arrive-at-the-same-time)
- [57: Which versioning strategy should you pick: path, header, media type or query parameter?](#57-which-versioning-strategy-should-you-pick-path-header-media-type-or-query-parameter)
- [58: How do you evolve an API without breaking existing clients?](#58-how-do-you-evolve-an-api-without-breaking-existing-clients)
- [59: How do the Deprecation and Sunset headers help API consumers migrate?](#59-how-do-the-deprecation-and-sunset-headers-help-api-consumers-migrate)
- [60: How do the token bucket and leaky bucket rate limiting algorithms differ?](#60-how-do-the-token-bucket-and-leaky-bucket-rate-limiting-algorithms-differ)
- [61: How do fixed window and sliding window rate limits compare?](#61-how-do-fixed-window-and-sliding-window-rate-limits-compare)
- [62: How do you build a distributed rate limiter in Node.js with Redis?](#62-how-do-you-build-a-distributed-rate-limiter-in-nodejs-with-redis)
- [63: Which rate limit headers should an API return?](#63-which-rate-limit-headers-should-an-api-return)
- [64: How does an API gateway differ from a service mesh?](#64-how-does-an-api-gateway-differ-from-a-service-mesh)
- [65: Which responsibilities belong in an API gateway, and which should stay in services?](#65-which-responsibilities-belong-in-an-api-gateway-and-which-should-stay-in-services)
- [66: What is the backend-for-frontend (BFF) pattern, and when should you use one?](#66-what-is-the-backend-for-frontend-bff-pattern-and-when-should-you-use-one)
- [67: How does a BFF differ from a generic API gateway?](#67-how-does-a-bff-differ-from-a-generic-api-gateway)
- [68: How do conditional requests with If-None-Match and If-Match work?](#68-how-do-conditional-requests-with-if-none-match-and-if-match-work)
- [69: How do the Cache-Control directives fit together?](#69-how-do-the-cache-control-directives-fit-together)
- [70: How do you cache responses that depend on the caller?](#70-how-do-you-cache-responses-that-depend-on-the-caller)
- [71: What is the Vary header, and what pitfalls come with it?](#71-what-is-the-vary-header-and-what-pitfalls-come-with-it)
- [72: How do long-running operations use 202 Accepted and a status resource?](#72-how-do-long-running-operations-use-202-accepted-and-a-status-resource)
- [73: How do you choose between polling, webhooks and server-sent events for async results?](#73-how-do-you-choose-between-polling-webhooks-and-server-sent-events-for-async-results)
- [74: How do you model job status resources so clients can tell what happened?](#74-how-do-you-model-job-status-resources-so-clients-can-tell-what-happened)
- [75: How should webhook payloads be signed, and how do you prevent replay?](#75-how-should-webhook-payloads-be-signed-and-how-do-you-prevent-replay)
- [76: How do you deliver webhooks reliably, and what do consumers need to handle?](#76-how-do-you-deliver-webhooks-reliably-and-what-do-consumers-need-to-handle)
- [77: How should a bulk endpoint report partial failures?](#77-how-should-a-bulk-endpoint-report-partial-failures)
- [78: How do you decide between atomic and non-atomic bulk operations?](#78-how-do-you-decide-between-atomic-and-non-atomic-bulk-operations)
- [79: What is RFC 9457 problem details, and what fields does it define?](#79-what-is-rfc-9457-problem-details-and-what-fields-does-it-define)
- [80: How do you map domain errors to HTTP status codes consistently?](#80-how-do-you-map-domain-errors-to-http-status-codes-consistently)
- [81: How do you report several validation errors in one response?](#81-how-do-you-report-several-validation-errors-in-one-response)
- [82: How do you design filtering without exposing an unbounded query language?](#82-how-do-you-design-filtering-without-exposing-an-unbounded-query-language)
- [83: How do sparse fieldsets and includes work, and what do they cost?](#83-how-do-sparse-fieldsets-and-includes-work-and-what-do-they-cost)
- [84: How do you let clients ask for partial responses safely?](#84-how-do-you-let-clients-ask-for-partial-responses-safely)
- [85: How do you make a POST handler idempotent in Fastify with a unique constraint?](#85-how-do-you-make-a-post-handler-idempotent-in-fastify-with-a-unique-constraint)
- [86: How do you design a PATCH endpoint that uses If-Match and returns 412?](#86-how-do-you-design-a-patch-endpoint-that-uses-if-match-and-returns-412)
- [87: What is the difference between 409 Conflict and 412 Precondition Failed?](#87-what-is-the-difference-between-409-conflict-and-412-precondition-failed)
- [88: How do compression and payload size affect API design?](#88-how-do-compression-and-payload-size-affect-api-design)
- [89: Which errors should a client retry, and how should it back off?](#89-which-errors-should-a-client-retry-and-how-should-it-back-off)
- [90: How do retries and idempotency keys work together on the client side?](#90-how-do-retries-and-idempotency-keys-work-together-on-the-client-side)
- [91: Where does a circuit breaker fit in an API that calls downstream services?](#91-where-does-a-circuit-breaker-fit-in-an-api-that-calls-downstream-services)
- [92: How do you avoid N+1 query patterns behind REST endpoints?](#92-how-do-you-avoid-n1-query-patterns-behind-rest-endpoints)
- [93: When should a search endpoint use POST instead of GET?](#93-when-should-a-search-endpoint-use-post-instead-of-get)
- [94: How do you validate requests against an OpenAPI document at runtime in Node.js?](#94-how-do-you-validate-requests-against-an-openapi-document-at-runtime-in-nodejs)
- [95: How can you detect breaking API changes in CI?](#95-how-can-you-detect-breaking-api-changes-in-ci)
- [96: How do you propagate W3C traceparent headers through REST calls?](#96-how-do-you-propagate-w3c-traceparent-headers-through-rest-calls)
- [97: Why does a gateway return 502 or 504, and how do you debug it?](#97-why-does-a-gateway-return-502-or-504-and-how-do-you-debug-it)
- [98: How do you find out why an endpoint is slow?](#98-how-do-you-find-out-why-an-endpoint-is-slow)
- [99: Should DELETE be a soft delete or a hard delete in a REST API?](#99-should-delete-be-a-soft-delete-or-a-hard-delete-in-a-rest-api)
- [100: How do you design a multi-tenant API with the tenant in the path or in the token?](#100-how-do-you-design-a-multi-tenant-api-with-the-tenant-in-the-path-or-in-the-token)

### Advanced Questions (101-150)

- [101: Design a payments API: how do charges, refunds and idempotency fit together?](#101-design-a-payments-api-how-do-charges-refunds-and-idempotency-fit-together)
- [102: Design a public developer API platform with keys, quotas, versioning and sandboxes.](#102-design-a-public-developer-api-platform-with-keys-quotas-versioning-and-sandboxes)
- [103: Design a rate limiter that works across multiple regions.](#103-design-a-rate-limiter-that-works-across-multiple-regions)
- [104: How do you paginate a table with billions of rows and constant inserts?](#104-how-do-you-paginate-a-table-with-billions-of-rows-and-constant-inserts)
- [105: How do you design a feed endpoint so clients see no duplicates or gaps under concurrent writes?](#105-how-do-you-design-a-feed-endpoint-so-clients-see-no-duplicates-or-gaps-under-concurrent-writes)
- [106: How do CDNs cache REST API responses, and how do you purge them?](#106-how-do-cdns-cache-rest-api-responses-and-how-do-you-purge-them)
- [107: What are the cache invalidation strategies for REST resources?](#107-what-are-the-cache-invalidation-strategies-for-rest-resources)
- [108: How do stale-while-revalidate and stale-if-error change failure behavior?](#108-how-do-stale-while-revalidate-and-stale-if-error-change-failure-behavior)
- [109: How do you prevent a thundering herd when a hot cache entry expires?](#109-how-do-you-prevent-a-thundering-herd-when-a-hot-cache-entry-expires)
- [110: How do HTTP/2 and HTTP/3 change API design decisions?](#110-how-do-http2-and-http3-change-api-design-decisions)
- [111: How does TLS handshake cost affect API latency, and how do you reduce it?](#111-how-does-tls-handshake-cost-affect-api-latency-and-how-do-you-reduce-it)
- [112: How do you scale an API gateway to 100,000 requests per second?](#112-how-do-you-scale-an-api-gateway-to-100000-requests-per-second)
- [113: What are the failure modes of idempotency keys, such as TTL expiry and partial failures?](#113-what-are-the-failure-modes-of-idempotency-keys-such-as-ttl-expiry-and-partial-failures)
- [114: How do you get effectively-once side effects from at-least-once delivery?](#114-how-do-you-get-effectively-once-side-effects-from-at-least-once-delivery)
- [115: How does the transactional outbox pattern connect REST writes to events and webhooks?](#115-how-does-the-transactional-outbox-pattern-connect-rest-writes-to-events-and-webhooks)
- [116: How do you run webhook delivery at scale without one bad endpoint blocking others?](#116-how-do-you-run-webhook-delivery-at-scale-without-one-bad-endpoint-blocking-others)
- [117: Can webhooks guarantee ordering, and how do consumers cope without it?](#117-can-webhooks-guarantee-ordering-and-how-do-consumers-cope-without-it)
- [118: What are the main risks in the OWASP API Security Top 10?](#118-what-are-the-main-risks-in-the-owasp-api-security-top-10)
- [119: How do you prevent broken object level authorization (BOLA) in REST endpoints?](#119-how-do-you-prevent-broken-object-level-authorization-bola-in-rest-endpoints)
- [120: How do you prevent mass assignment in Node.js REST endpoints?](#120-how-do-you-prevent-mass-assignment-in-nodejs-rest-endpoints)
- [121: What are the trade-offs between JWT and opaque tokens for REST APIs?](#121-what-are-the-trade-offs-between-jwt-and-opaque-tokens-for-rest-apis)
- [122: How should OAuth 2.0 scopes be designed for REST APIs?](#122-how-should-oauth-20-scopes-be-designed-for-rest-apis)
- [123: How do URL-accepting features create SSRF risks, and how do you mitigate them?](#123-how-do-url-accepting-features-create-ssrf-risks-and-how-do-you-mitigate-them)
- [124: How do you protect an API from oversized or deeply nested payloads?](#124-how-do-you-protect-an-api-from-oversized-or-deeply-nested-payloads)
- [125: Which API changes are breaking, and how do you handle enum and default value changes?](#125-which-api-changes-are-breaking-and-how-do-you-handle-enum-and-default-value-changes)
- [126: How does expand and contract work for renaming a field in a live API?](#126-how-does-expand-and-contract-work-for-renaming-a-field-in-a-live-api)
- [127: How do you handle idempotency and writes across multiple regions?](#127-how-do-you-handle-idempotency-and-writes-across-multiple-regions)
- [128: How do you offer read-your-writes behavior when reads go to replicas?](#128-how-do-you-offer-read-your-writes-behavior-when-reads-go-to-replicas)
- [129: When should you use database pessimistic locks instead of ETag-based optimistic concurrency?](#129-when-should-you-use-database-pessimistic-locks-instead-of-etag-based-optimistic-concurrency)
- [130: How do sagas appear behind a REST API, and how do clients see compensation?](#130-how-do-sagas-appear-behind-a-rest-api-and-how-do-clients-see-compensation)
- [131: Design a bulk import API for ten million rows.](#131-design-a-bulk-import-api-for-ten-million-rows)
- [132: How do pre-signed URLs fit into a REST design for large files?](#132-how-do-pre-signed-urls-fit-into-a-rest-design-for-large-files)
- [133: How do you define SLOs for a REST API?](#133-how-do-you-define-slos-for-a-rest-api)
- [134: How do you keep metrics per route without high cardinality?](#134-how-do-you-keep-metrics-per-route-without-high-cardinality)
- [135: How should an API degrade gracefully under partial failure?](#135-how-should-an-api-degrade-gracefully-under-partial-failure)
- [136: How do you propagate timeouts and deadlines across a chain of REST calls?](#136-how-do-you-propagate-timeouts-and-deadlines-across-a-chain-of-rest-calls)
- [137: When is REST the wrong choice compared with GraphQL or RPC?](#137-when-is-rest-the-wrong-choice-compared-with-graphql-or-rpc)
- [138: How do you design an API for mobile clients on flaky networks?](#138-how-do-you-design-an-api-for-mobile-clients-on-flaky-networks)
- [139: How do delta sync APIs work, including deletes?](#139-how-do-delta-sync-apis-work-including-deletes)
- [140: How do Node.js event loop and JSON serialization affect API throughput?](#140-how-do-nodejs-event-loop-and-json-serialization-affect-api-throughput)
- [141: When should you stream responses, and how does backpressure apply?](#141-when-should-you-stream-responses-and-how-does-backpressure-apply)
- [142: Design the trip lifecycle API for a ride-sharing app with state transitions.](#142-design-the-trip-lifecycle-api-for-a-ride-sharing-app-with-state-transitions)
- [143: Should you use custom action endpoints or state fields, and which should you choose?](#143-should-you-use-custom-action-endpoints-or-state-fields-and-which-should-you-choose)
- [144: How do you isolate noisy tenants in a multi-tenant SaaS API?](#144-how-do-you-isolate-noisy-tenants-in-a-multi-tenant-saas-api)
- [145: How do you migrate an API to a new service without breaking clients?](#145-how-do-you-migrate-an-api-to-a-new-service-without-breaking-clients)
- [146: A client creates duplicate orders on retry. How do you diagnose and fix it?](#146-a-client-creates-duplicate-orders-on-retry-how-do-you-diagnose-and-fix-it)
- [147: ETags stop matching behind a load balancer. Why, and how do you fix it?](#147-etags-stop-matching-behind-a-load-balancer-why-and-how-do-you-fix-it)
- [148: Design the REST API for a file storage service with resumable uploads and sharing.](#148-design-the-rest-api-for-a-file-storage-service-with-resumable-uploads-and-sharing)
- [149: Which transport should a real-time dashboard use: polling, SSE or WebSockets?](#149-which-transport-should-a-real-time-dashboard-use-polling-sse-or-websockets)
- [150: Review a set of endpoints such as getUser and deleteOrder: what is wrong, and how do you fix it?](#150-review-a-set-of-endpoints-such-as-getuser-and-deleteorder-what-is-wrong-and-how-do-you-fix-it)

---

# Easy Questions (1-50)

## 1: What is REST and how is it different from RPC-style APIs?

REST is an architectural style in which clients act on resources identified by URLs, using a small set of HTTP methods and standard status codes. RPC-style APIs expose operations such as `/createOrder` or `/cancelOrder` and hide the resource model behind them. REST suits systems where caches, proxies, gateways and generic tooling should understand the traffic, while RPC can be a better fit for internal, action-heavy calls. Many APIs called "REST" are really HTTP RPC, which is fine when the choice is deliberate.

## 2: Which REST constraints matter most in practice?

REST defines client-server separation, statelessness, cacheability, a uniform interface, a layered system and optional code on demand. In practice, statelessness matters most because any server instance can handle any request, which makes horizontal scaling simple. Cacheability lets responses declare whether they can be stored and reused. The uniform interface (standard methods and status codes) lets proxies and gateways behave predictably without knowing your business rules. The layered system explains why load balancers, CDNs and gateways can sit between client and server.

## 3: How do you model resources in a REST API?

Start from the domain nouns, such as customers, orders and invoices. Each resource gets an item URL (`/orders/{orderId}`), a collection URL (`/orders`) and a JSON representation. Relationships become links in the representation or sub-collections when the child only makes sense under its parent. Model around what clients read and act on, not around database tables, because the URL space is a contract that should outlive schema changes.

```http
GET /customers/42/orders?status=open HTTP/1.1
Host: api.example.com
Accept: application/json
```

## 4: What is the difference between a collection and a singleton resource?

A collection such as `/orders` supports GET for listing and POST for creating members. An item such as `/orders/{id}` supports GET, PUT or PATCH, and DELETE. A singleton is a resource that exists once per parent, such as `/users/me` or `/accounts/{id}/settings`. It has no identifier in the URL, so clients do not invent IDs, and it usually supports only GET and PUT or PATCH.

## 5: Should URLs contain nouns or verbs?

URLs should name resources, and HTTP methods should express the action. `POST /orders` creates an order and `DELETE /orders/{id}` removes one. Some state transitions do not map cleanly to a field update, such as cancelling a shipment with side effects, so an action sub-resource like `POST /orders/{id}/cancel` is acceptable. Avoid `/getOrders` or `/deleteOrder`, because they duplicate what the method already says. Use action endpoints sparingly and document them the same way everywhere.

## 6: When should sub-resources be nested, and when should nesting be avoided?

Nest a child resource when it has no meaning outside its parent and clients almost always reach it through the parent, such as `/orders/{id}/line-items`. Avoid nesting more than two levels deep, because long URLs tie clients to the hierarchy. If a child has its own identity and is queried across parents, for example all line items for one SKU, expose it at the top level and link to it from the parent.

## 7: Which HTTP methods are idempotent, and why does that matter?

RFC 9110 defines GET, HEAD, PUT, DELETE, OPTIONS and TRACE as idempotent, meaning that repeating the request leaves the server in the same state as one call did. POST is not idempotent, and PATCH is not guaranteed to be. Clients, proxies and load balancers retry after network failures, and only idempotent requests can be retried blindly. Idempotency is about the resulting state, not the response, so a second DELETE may return 404 while the state is unchanged.

## 8: What does it mean for a method to be safe?

Safe methods (GET, HEAD and OPTIONS) must not change server state from the client's point of view. Crawlers, prefetchers and caches rely on this and call safe methods freely. Putting a state change behind GET, such as `GET /orders/1/cancel`, breaks that contract, and browsers that prefetch links can trigger the cancel by accident.

## 9: What is the difference between PUT and PATCH?

PUT replaces the full representation at a URL, so fields the client leaves out are reset or cleared. PATCH applies a partial change. RFC 5789 defines PATCH but not its body format. Common choices are JSON Merge Patch (RFC 7396, `application/merge-patch+json`) and JSON Patch (RFC 6902). Merge Patch is simple, but it cannot set a value to null without that null meaning "delete the key", and it cannot address individual array items.

```http
PATCH /orders/42 HTTP/1.1
Content-Type: application/merge-patch+json

{"shippingAddress": {"city": "Tbilisi"}}
```

## 10: What is the difference between 401 and 403?

401 Unauthorized means the request has no valid authentication credentials. The response should include a `WWW-Authenticate` header. 403 Forbidden means the server knows who the caller is and refuses the action. Some APIs return 404 instead of 403 for resources the caller may not see, on purpose, so that the response does not reveal that the resource exists.

## 11: When should an API return 200, 201, 202 or 204?

Use 200 OK when the response has a body describing the result. Use 201 Created when a resource was created, and include a `Location` header that points to it. Use 202 Accepted when the work was accepted but has not finished, which is typical for asynchronous jobs. Use 204 No Content when the request succeeded and there is nothing to return, which is common for DELETE and for some PUT or PATCH calls.

## 12: When should an API return 400, 422 or 409?

400 Bad Request means the request is malformed, for example invalid JSON, a wrong type or a missing required parameter. 422 Unprocessable Content (the name used in RFC 9110) means the request is well formed but breaks a business rule, such as an end date before the start date. 409 Conflict means the request clashes with current state, such as a duplicate unique email or cancelling an order that has already shipped. Teams disagree on 400 versus 422, so pick one rule and document it.

## 13: When should an API return 404 and when 410?

404 Not Found means there is no resource at this URL right now, and it may appear later. 410 Gone means the resource existed and was removed on purpose and will not return. Using 410 tells clients and caches to stop retrying. Many APIs use 404 for both cases, and that is acceptable if the team is consistent.

## 14: How should clients treat 5xx responses?

500 is a generic server failure. 502 Bad Gateway means an upstream returned an invalid response. 503 Service Unavailable means the service is overloaded or under maintenance, and it may include `Retry-After`. 504 Gateway Timeout means an upstream did not answer in time. Clients can retry 502, 503 and 504 with backoff. Retry 500 only for idempotent requests or requests that carry an idempotency key, because the server may have finished the work before failing.

## 15: How should an API respond when a client exceeds its rate limit?

Return 429 Too Many Requests (defined in RFC 6585) and include a `Retry-After` header, given as seconds or an HTTP date. Good APIs also send rate limit fields before the limit is hit, so clients can slow down on their own. The IETF draft for RateLimit header fields defines a standard shape for these fields, though many APIs still use older `X-RateLimit-*` names.

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
Content-Type: application/problem+json
```

## 16: What is the Location header for?

The `Location` header tells the client where a resource lives. It is most often sent with 201 Created, so the client does not have to guess the new URL from the request. It also appears on 3xx redirects and, in some designs, on 202 Accepted to point at a status resource.

```http
HTTP/1.1 201 Created
Location: /orders/9f2c
```

## 17: Should responses use an envelope?

There are two options. You can return the resource directly, such as `{"id": "o_1", "status": "open"}`, or wrap it, such as `{"data": {...}, "meta": {...}}`. Direct bodies are simpler. Envelopes give metadata, such as pagination details or warnings, a place that does not mix with resource fields. Either works, but choose one and keep it everywhere, and do not change the shape without versioning the API.

## 18: What is content negotiation?

The client sends `Accept` to say which media types it can handle, such as `application/json` or `text/csv`. The server picks a representation and reports it in `Content-Type`. If it cannot produce anything the client accepts, it returns 406 Not Acceptable. The same mechanism covers `Accept-Language` and `Accept-Encoding`. Most public APIs only produce JSON, but they should still send `Content-Type: application/json; charset=utf-8` and handle `Accept` correctly.

## 19: When should you use path parameters and when query parameters?

Path parameters identify a resource, as in `/orders/42`. Query parameters change how a collection or representation is returned, for example by filtering, sorting, paginating or selecting fields. Do not put the identity of a single resource in a query string, such as `/orders?id=42`, because that is a collection search and makes routing and caching less clear.

## 20: How should filtering be designed?

Use query parameters with explicit, documented names, such as `GET /orders?status=shipped&createdAfter=2026-01-01`. Allowlist the fields the server will filter on, because every filter needs an index to stay fast. For multiple values, use a repeated parameter or a comma-separated list, such as `status=open,paid`. Decide whether unknown parameters return 400 or are ignored, and document the choice.

## 21: How does sorting work in a REST API?

A common convention is `GET /orders?sort=-createdAt,total`, where a leading minus means descending. This is widely used but not standardized, so document it. Allowlist sortable fields and back them with indexes. Always add a deterministic tiebreaker, usually the ID, because without one, paginated results can repeat or skip rows when values are equal.

## 22: Why does a list endpoint need pagination?

An unbounded collection exhausts memory, slows responses and makes clients time out. Every list endpoint needs a default page size and a hard maximum, for example a default of 20 and a maximum of 100. The response must also tell the client how to fetch the next page, either with a `next` link or a cursor. The two main strategies, offset and cursor, have different consistency and performance trade-offs.

## 23: What is HATEOAS and is it worth implementing?

Hypermedia as the Engine of Application State means responses include links or form descriptions that show which actions are available next. In theory it decouples clients from URL structure. In practice few APIs implement it fully. It is worth it for workflow-heavy APIs where the state decides which actions are allowed, and for pagination links. For most APIs, document the URLs in OpenAPI and skip full HATEOAS.

```json
{
  "id": "o_1",
  "status": "pending",
  "links": { "cancel": { "href": "/orders/o_1/cancel", "method": "POST" } }
}
```

## 24: What does statelessness mean and why does it help scaling?

Each request carries everything the server needs, including credentials, parameters and context. The server does not keep per-client session memory between requests. Any instance can therefore serve any request, so you can add instances behind a load balancer with no sticky sessions. Session data moves to a shared store such as Redis or a database, or into signed tokens. Stateless does not mean the system has no state. It means no state lives in one server's memory for one client.

## 25: What is the difference between a resource and a representation?

A resource is the abstract thing, such as order 42. A representation is one concrete serialization of its state at a point in time, such as a JSON document, a CSV export or a summary view. A client can receive different representations of the same resource through content negotiation or field selection. This matters for caching, because `ETag` and `Content-Type` describe a representation, not the resource itself.

## 26: How do you version an API, and why not version every change?

Versioning is for breaking changes only. Additive changes, such as a new optional field, usually should not bump the version. A version is a commitment to keep old behavior for a time, so each new version adds maintenance cost. Pick a scheme early, such as a major version in the path (`/v1/orders`), and publish a policy for how long old versions live. The strategies and their trade-offs come up again in the moderate section.

## 27: What is CORS and why does it matter for REST APIs?

Cross-Origin Resource Sharing is a browser mechanism that controls whether JavaScript on one origin can read responses from another. It does not protect the server, and non-browser clients ignore it. A browser sends a preflight `OPTIONS` request for calls with custom headers or methods such as PUT or DELETE, and the API must answer with `Access-Control-Allow-Origin` and related headers. Allow only the origins you trust, and do not reflect any origin back without checking it.

## 28: What do Content-Type and Accept do in a JSON API?

`Content-Type` on a request tells the server how to parse the body, so a JSON request must send `application/json`. Responses use `Content-Type` to tell clients how to parse the payload. `Accept` tells the server which formats the client can read. A server that receives a body with the wrong type should reply 415 Unsupported Media Type, and a server that cannot satisfy `Accept` should reply 406 Not Acceptable.

## 29: Why does caching matter for REST APIs, and which layers can cache responses?

Caching cuts latency, server load and cost. Responses can be cached by the browser, by shared proxies, by CDNs in front of the API, and by the API's own application cache. HTTP caching works only when responses say how they may be cached, through headers such as `Cache-Control`, `ETag` and `Last-Modified`. Without those headers, most intermediaries will not cache the response.

## 30: What is Last-Modified, and how does it compare with an ETag?

`Last-Modified` is a timestamp of when the representation last changed. A client can send it back in `If-Modified-Since` to ask whether anything changed. An `ETag` is an opaque validator, often a hash or version number, and it is compared with `If-None-Match`. ETags are more precise, because two changes within the same second look identical to a timestamp, and an ETag can reflect content rather than time. Many servers send both.

## 31: What is the difference between authentication and authorization in an API?

Authentication establishes who the caller is, for example by checking a token or password. Authorization decides what that caller may do with a specific resource. A request can pass authentication and still fail authorization, which returns 403. Keep the two checks separate in code, and run the authorization check against the specific resource every time, not just against the route.

## 32: How should a bearer token be sent, and what should the server check?

The client sends `Authorization: Bearer <token>` over TLS. The server must verify the signature (for JWTs) or look up the token (for opaque tokens), check expiry, check the audience and issuer, and confirm the scopes match the endpoint. Never accept tokens in query strings, because URLs end up in logs, proxies and browser history.

```http
GET /orders/42 HTTP/1.1
Authorization: Bearer eyJhbGciOi...
```

## 33: When is an API key appropriate, and what are its limits?

API keys identify a client application, not a user. They suit server-to-server calls, usage tracking and coarse quotas for public APIs. They are weak for user authorization, because they are long-lived and usually have no scopes or expiry. A key sent from a browser or mobile app can be extracted, so treat it as public. Store only a hash of a key on the server, let customers rotate keys, and log key usage.

## 34: What role does TLS play in a REST API?

TLS encrypts traffic between client and server, protects credentials and payloads from network observers, and lets the client verify the server's identity. Terminate TLS at a load balancer or gateway, but then secure the hop to internal services too, or accept that traffic inside the network is clear text. Enable HSTS for browser-facing APIs, and do not offer plain HTTP for endpoints that carry credentials.

## 35: What does an API gateway do at a basic level?

An API gateway is a single entry point that routes requests to backend services. It usually handles TLS termination, authentication checks, rate limiting, request logging and routing rules. Clients see one base URL, and backends can change without clients noticing. The gateway should stay thin. Business logic belongs in services, otherwise the gateway becomes a bottleneck that every team has to change.

## 36: How do you decide resource boundaries across microservices?

Group resources that change together and are owned by the same team, using domain-driven design terms such as bounded contexts. A good boundary has few synchronous calls to other boundaries for common requests. If one user action needs five services in sequence, the boundary is probably wrong. Avoid splitting by database table, because that couples clients to internal storage. Each service should own its resources and expose them through its own REST contract.

## 37: What is an OpenAPI document used for?

An OpenAPI document is a machine-readable description of an HTTP API, including its paths, methods, parameters, request and response schemas, and auth schemes. Teams use it to generate documentation, client SDKs, server stubs, mock servers and request validation. It also acts as the contract that tests and reviewers check against. The current major version is OpenAPI 3.1, which aligns schemas with JSON Schema.

## 38: What is the difference between contract-first and code-first API design?

Contract-first means writing the OpenAPI document before the code, reviewing it with consumers, and then generating or checking the implementation against it. Code-first means writing handlers and generating the document from them. Contract-first makes design review and parallel client work easier, and it reduces accidental breaking changes. Code-first is quicker for a single team with one consumer. Either can work if the document stays in sync with what the server does, and that is enforced by tests.

## 39: What should an error response contain at a minimum?

It should contain a status code that matches the HTTP semantics, a stable machine-readable code or type, a short human-readable message, and enough detail for the client to act on it. Some errors also need a request ID so support can find the logs. Keep the shape the same across all endpoints. Use the same structure for every error, because clients write one error handler, not one per endpoint. Section 79 covers RFC 9457 in detail.

## 40: Why do APIs enforce rate limits?

Rate limits protect shared capacity from one client, whether by accident such as a bug in a retry loop, or on purpose such as scraping. They also enforce fair use between tenants and tie usage to pricing plans. Limits are usually set per API key, per user or per IP address, and each has trade-offs. Per IP fails when many users sit behind one NAT, and per key fails when one key is shared by a whole company.

## 41: When should an API respond synchronously, and when asynchronously?

Respond synchronously when the work finishes in a short, predictable time, typically well under a second, and the client needs the result right away. Respond asynchronously when the work is slow, depends on external systems, or can be retried independently. The async response is a 202 with a way to check progress, such as a status resource or a webhook. Clients should be able to tell from the API docs which style each endpoint uses.

## 42: What is a webhook at a basic level?

A webhook is an HTTP callback in which the server sends a request to a URL that the client registered, when an event happens. It lets clients react to changes without polling. The sender POSTs an event payload, and the receiver answers with a 2xx to confirm receipt. Webhooks need signatures, retries and deduplication, which later questions cover in detail.

## 43: What is a chatty API, and why does it hurt performance?

A chatty API needs many small requests to render one screen or complete one task, such as one request for the user, one for the order and one per line item. Every request adds network round trips, TLS work, serialization and client code. Fix it by offering endpoints shaped for the common use cases, supporting embedding or field selection, or adding a backend-for-frontend layer. Chatty designs are often the hidden cause of slow mobile screens.

## 44: What is the purpose of a request ID header?

A request ID is a unique identifier that the client or gateway sends, or the server generates, and it is echoed in logs and responses. When a customer reports an error, the ID lets support find every log line for that request across services. Use a random ID such as a UUID, and never put personal data in it. Many APIs return it as `X-Request-Id` or in the error body.

## 45: How do HTTP keep-alive and connection reuse affect API performance?

Keep-alive lets one TCP connection carry many requests, so the client skips the TCP and TLS handshake cost for each call. This matters a lot for chatty clients and for server-to-server traffic. Clients should reuse one HTTP agent, and servers should set idle timeouts that are longer than the clients' pools expect, otherwise the client may send on a socket the server has just closed. In Node.js, the built-in `http.Agent` and `undici` both pool connections.

## 46: What naming conventions should resource URLs follow?

Use plural nouns for collections (`/orders`), lowercase letters, and hyphens for multi-word names (`/line-items`), because URLs are case-sensitive and hyphens read well. Keep names consistent across the whole API. Use the same casing for JSON fields too, and pick either camelCase or snake_case. Avoid file extensions in URLs, such as `/orders.json`, because the `Accept` header already does that job.

## 47: Why should timestamps use ISO 8601 in API payloads?

ISO 8601 and its profile RFC 3339 give a text format that every language can parse, such as `2026-12-13T09:30:00Z`. Always send UTC with a `Z` suffix or an explicit offset. Avoid Unix seconds in public APIs unless you document the unit, because seconds and milliseconds are easy to confuse. Dates without a time, such as birth dates, should use `YYYY-MM-DD` with no time zone.

## 48: What makes a good resource identifier?

A good identifier is stable, unique, opaque and hard to guess. Opaque means clients should not parse meaning from it. UUIDs or prefixed IDs such as `ord_9f2c` fit these needs. Sequential integers leak how many records exist and make enumeration easy, which is a security issue when access checks are weak. Never reuse an identifier for a different resource after deletion.

## 49: How does the Link header help clients navigate collections?

The `Link` header (RFC 8288) carries URLs with relation types, such as `rel="next"` or `rel="last"`. Clients can follow pagination links without building the URL themselves, and the server can change its URL scheme without breaking them. Many APIs put these links in the body instead, which is equally valid. Choose one approach and document it.

```http
Link: <https://api.example.com/orders?cursor=eyJpZCI6MTAwfQ>; rel="next"
```

## 50: What do the five HTTP status code classes signal to clients?

The first digit groups codes by meaning. 1xx is informational and rarely used by APIs. 2xx means success, 3xx means the client must take another step, such as following a redirect or using a cached copy. 4xx means the client made a mistake and should change the request before retrying. 5xx means the server failed, and the request may succeed later. Clients and gateways often branch on the class alone, so picking the right class matters more than the exact code in many cases.

# Moderate Questions (51-100)

## 51: What are the trade-offs between offset and cursor pagination?

Offset pagination (`?limit=20&offset=40`) is easy to build, lets clients jump to any page and shows total counts cheaply. Its problems are that the database still scans and discards the skipped rows, so deep pages get slower, and that inserts or deletes between requests shift rows, causing duplicates or gaps. Cursor pagination returns an opaque token that points to the last item seen, so each page is a bounded index seek and stays consistent as data changes. Its costs are no random page access and more work to build reverse paging. Use offset for small, mostly static admin lists, and cursors for feeds and large, changing datasets.

## 52: How do you implement keyset (cursor) pagination on an indexed column?

Sort by a unique, indexed key, usually `(createdAt, id)`, and filter for rows after the last value seen. The cursor is the encoded last row's key values. The database then does an index range scan with a fixed cost per page. Fetch one row more than the page size to know whether a next page exists.

```js
// Express 5 handler, PostgreSQL via pg
app.get("/orders", async (req, res) => {
  const limit = Math.min(Number(req.query.limit) || 20, 100);
  const cursor = req.query.cursor ? decodeCursor(req.query.cursor) : null;
  const { rows } = await pool.query(
    `SELECT id, created_at, status FROM orders
     WHERE ($1::timestamptz IS NULL OR (created_at, id) < ($1, $2))
     ORDER BY created_at DESC, id DESC
     LIMIT $3`,
    [cursor?.createdAt ?? null, cursor?.id ?? null, limit + 1],
  );
  const hasMore = rows.length > limit;
  const page = rows.slice(0, limit);
  const last = page.at(-1);
  res.json({
    data: page,
    nextCursor: hasMore ? encodeCursor(last) : null,
  });
});
```

The row-value comparison `(created_at, id) < (...)` needs a composite index on `(created_at, id)` to stay fast. The helpers `encodeCursor` and `decodeCursor` should base64url-encode JSON, and the server should reject cursors it cannot parse with a 400.

## 53: How do you keep pagination stable when sort values tie?

Ties happen when many rows share one `createdAt` value, which is common with bulk imports. If the cursor only holds `createdAt`, the next page skips rows that share the boundary value or repeats them. Add a unique tiebreaker such as the primary key to the sort and to the cursor, and make the comparison use the full tuple. Document that the sort order is total, so clients can rely on it.

## 54: How do you design an idempotency key for a POST endpoint such as creating a payment?

The client generates a unique key, typically a UUID, and sends it in an `Idempotency-Key` header. The server stores the key with the request fingerprint and the response. A retry with the same key and the same body returns the stored response without doing the work again. A retry with the same key but a different body returns 422 or 409, because the client is reusing a key wrongly. The IETF draft for the Idempotency-Key header standardizes this shape, and Stripe's API uses the same idea.

```http
POST /payments HTTP/1.1
Idempotency-Key: 7c1f2e1a-0b8e-4f0e-9a52-2a6d9f3b1c11
Content-Type: application/json

{"amount": 1500, "currency": "usd", "customerId": "cus_42"}
```

## 55: What should an idempotency record store, and how do you fingerprint the request body?

Store the key, the scope (the API key or tenant it belongs to), a hash of the normalized request, the state (in progress, completed or failed), the response status and body, and timestamps. Hash the method, path and a canonical form of the body, such as sorted JSON keys, with SHA-256. Scope keys per caller, so two customers who pick the same UUID cannot see each other's responses. Keep records for at least as long as clients might retry, often 24 hours.

## 56: What happens when two requests with the same idempotency key arrive at the same time?

Without protection, both requests run and charge the customer twice. The fix is an atomic claim: insert the key with state `in_progress` under a unique constraint, and let the second request fail the insert. The second request then returns 409 Conflict with a `Retry-After` header, or waits briefly and reads the stored result. Once the first request completes, it updates the record to completed with the response. If the first request crashes, a lease with an expiry lets a later retry take over.

## 57: Which versioning strategy should you pick: path, header, media type or query parameter?

Path versioning (`/v2/orders`) is the most visible and easiest to route, cache and document, so most public APIs use it. Header versioning (`Api-Version: 2026-01-15`) keeps URLs stable and suits date-based versions, but it is harder to test in a browser and to cache, unless `Vary` is set. Media type versioning (`Accept: application/vnd.example.v2+json`) fits the REST model most closely but confuses many developers. Query parameter versioning is rarely a good choice, because it mixes version into filtering. Pick one, document the policy, and apply it to every endpoint.

## 58: How do you evolve an API without breaking existing clients?

Make additive changes whenever possible: add optional request fields, add response fields and add new endpoints. Clients should ignore unknown fields, which is the Postel's law rule for receivers. For removals and renames, run both forms for a time (expand and contract), mark the old form deprecated, and publish a date when it stops working. Track consumers with logs or API keys so you know who still calls the old form before you remove it.

## 59: How do the Deprecation and Sunset headers help API consumers migrate?

`Sunset` (RFC 8594) gives the date on which an endpoint will stop responding. `Deprecation` tells clients that an endpoint is deprecated and when that started. The `Deprecation` header is still an IETF draft, but many APIs send it. A `Link` header with `rel="deprecation"` or `rel="successor-version"` can point to documentation or the replacement. Clients that log these headers can warn developers in advance, which is far better than an outage on the sunset date.

```http
HTTP/1.1 200 OK
Deprecation: @1767225600
Sunset: Wed, 31 Dec 2026 23:59:59 GMT
Link: <https://docs.example.com/migrate-v2>; rel="deprecation"
```

## 60: How do the token bucket and leaky bucket rate limiting algorithms differ?

A token bucket holds up to a set number of tokens and refills at a steady rate. Each request takes one token, so bursts are allowed up to the bucket size, and the average rate is the refill rate. A leaky bucket processes requests at a fixed output rate from a queue, which smooths traffic and makes bursts wait or get dropped. Most public APIs use token buckets, because they allow short bursts while still bounding the long-run rate. Leaky buckets suit downstream systems that need a constant rate.

## 61: How do fixed window and sliding window rate limits compare?

A fixed window counts requests per clock window, such as per minute. It is cheap, but a client can send the full limit at the end of one window and again at the start of the next, which doubles the effective rate across the boundary. A sliding window counter blends the current and previous window counts by their overlap, which smooths the boundary at small extra cost. A sliding log stores every timestamp, which is exact but uses memory in proportion to the request volume.

## 62: How do you build a distributed rate limiter in Node.js with Redis?

Keep the counter in Redis so every instance shares it, and make the update atomic. A Lua script runs the increment and sets the expiry in one step, so a crash cannot leave a key without a TTL. This example uses a fixed window, and the same script shape works for other algorithms.

```js
// Node.js 22+, ioredis
const LUA = `
local current = redis.call('INCR', KEYS[1])
if current == 1 then redis.call('EXPIRE', KEYS[1], ARGV[1]) end
return current`;

async function allowRequest(redis, clientId, limit, windowSec) {
  const window = Math.floor(Date.now() / 1000 / windowSec);
  const count = await redis.eval(LUA, 1, `rl:${clientId}:${window}`, windowSec);
  return { allowed: count <= limit, count };
}
```

Decide what happens when Redis is down: fail open to protect availability, or fail closed to protect the backend. Add a local in-memory fallback for short outages, and monitor how often the limiter cannot reach Redis.

## 63: Which rate limit headers should an API return?

The IETF draft for RateLimit header fields defines `RateLimit-Limit` (the quota), `RateLimit-Remaining` (what is left) and `RateLimit-Reset` (seconds until the window resets), plus a `RateLimit-Policy` field that describes the quota. Send them on every response, not only on 429, so clients can pace themselves. On 429, also send `Retry-After`. Older APIs use `X-RateLimit-Limit` and similar names, and clients often accept both during a migration.

## 64: How does an API gateway differ from a service mesh?

An API gateway sits at the edge and handles north-south traffic, meaning requests from outside clients into the system. It deals with public auth, rate limits, API keys, routing and developer-facing concerns. A service mesh, such as Istio or Linkerd, runs sidecar proxies beside each service and handles east-west traffic between services, with mutual TLS, retries, timeouts and telemetry. The two are complementary, and small systems often need only one of them.

## 65: Which responsibilities belong in an API gateway, and which should stay in services?

The gateway suits cross-cutting concerns: TLS, coarse authentication, rate limits, request size limits, CORS, routing and request logging. Business rules, data access and per-resource authorization belong in services, because only they know the domain. If the gateway starts to transform payloads per use case, it becomes a shared bottleneck that every team waits on. A useful test is whether the logic would need to change when a single service's domain changes.

## 66: What is the backend-for-frontend (BFF) pattern, and when should you use one?

A BFF is a small backend owned by one client team, such as the mobile app or the web dashboard. It calls several internal services and returns a response shaped for that screen. This removes chatty calls from the client and keeps client-specific logic out of shared services. Use a BFF when clients have very different needs, such as a mobile app that needs small payloads and a web dashboard that needs aggregates. Avoid it when one generic API already fits every client, because each BFF is one more service to run.

## 67: How does a BFF differ from a generic API gateway?

A generic gateway routes and secures requests without knowing what the response means for a particular screen. A BFF knows the client, so it can combine several calls, drop unused fields and shape the response. A gateway is usually shared across teams and owned by a platform group, while a BFF is owned by the team that builds its client. Many systems use both: the gateway as the front door and one BFF per client behind it.

## 68: How do conditional requests with If-None-Match and If-Match work?

The server sends an `ETag` with a response. The client stores it and sends it back in `If-None-Match` on the next GET. If the representation has not changed, the server returns 304 Not Modified with no body, which saves bandwidth. For writes, `If-Match` with the stored ETag makes the update conditional: the server applies it only if the resource still matches, and otherwise returns 412 Precondition Failed. Requiring `If-Match` on updates can be enforced with 428 Precondition Required.

```http
GET /orders/42 HTTP/1.1
If-None-Match: "v7"

HTTP/1.1 304 Not Modified
ETag: "v7"
```

## 69: How do the Cache-Control directives fit together?

`max-age=60` means the response is fresh for 60 seconds for any cache. `s-maxage` overrides that for shared caches such as CDNs. `public` allows shared caches to store the response, and `private` limits it to the browser. `no-cache` does not mean "do not store". It means "store, but check with the origin before each use", which works with ETags. `no-store` means never write the response to disk or any cache, and it suits sensitive data. `must-revalidate` forbids serving stale responses once they expire. Combine these to match the data's sensitivity, and do not leave default caching on for personal responses.

## 70: How do you cache responses that depend on the caller?

Mark them `Cache-Control: private` so shared caches do not store them, and let the browser cache them only if that is safe. Include a `Vary` header for any request header that changes the response, such as `Authorization` or `Accept-Language`, so caches keep separate copies. For server-side caches, key the entry by tenant and user, not only by URL. Never cache a response that contains one user's data under a key that another user can request.

## 71: What is the Vary header, and what pitfalls come with it?

`Vary` names the request headers that the response depends on, so a cache stores one variant per value. `Vary: Accept-Encoding` is common and correct for compressed responses. The pitfall is high-cardinality headers. `Vary: User-Agent` or `Vary: Cookie` splits the cache into so many variants that hit rates collapse. Another pitfall is forgetting `Vary` when the response changes with a header, which can serve Spanish content to an English client. Keep the list short and only include headers that truly change the output.

## 72: How do long-running operations use 202 Accepted and a status resource?

The client sends a request, and the server validates it, stores a job record, and returns 202 Accepted with a `Location` header pointing to a status resource. The client polls that URL until the job reaches a terminal state. When the job finishes, the status resource returns the outcome, or a link to the result. Clients should send an idempotency key with the initial request, so a retry does not start a second job.

```http
POST /exports HTTP/1.1
Idempotency-Key: 0d1e3c2a-4f5b-4a7e-8b9c-1a2b3c4d5e6f

HTTP/1.1 202 Accepted
Location: /exports/exp_81f3
Retry-After: 5
```

## 73: How do you choose between polling, webhooks and server-sent events for async results?

Polling is the simplest. It works from any client and survives firewalls, but it wastes requests if the wait is long, so use `Retry-After` and backoff. Webhooks suit server-to-server integrations, because they push a result once, but the consumer must expose a public endpoint and handle retries and duplicates. Server-sent events (SSE) fit browser dashboards that need a stream of updates over one HTTP connection and are simple to reconnect. Choose based on who consumes the result and how often it changes, and offer more than one option for public APIs.

## 74: How do you model job status resources so clients can tell what happened?

Give each job an ID and a status field with a fixed set of values, such as `queued`, `running`, `succeeded`, `failed` and `canceled`. Include timestamps, progress counts when they are known, and a `result` link on success. On failure, include a problem details object (RFC 9457) that explains the error. Keep the status values stable, because clients branch on them. Keep finished jobs for a documented retention period, so a late poll still gets an answer.

## 75: How should webhook payloads be signed, and how do you prevent replay?

Sign the body and a timestamp together with a per-endpoint secret using HMAC-SHA256, and send the result in a header. Stripe, for example, signs the timestamp and payload together. The receiver recomputes the signature with the same secret, compares it in constant time, and rejects requests with a timestamp outside a tolerance window, such as five minutes. Rotate secrets with an overlap period that accepts both the old and new secret.

```js
import crypto from "node:crypto";

function verifyWebhook(rawBody, timestamp, signature, secret) {
  if (Math.abs(Date.now() / 1000 - Number(timestamp)) > 300) return false;
  const expected = Buffer.from(
    crypto
      .createHmac("sha256", secret)
      .update(`${timestamp}.${rawBody}`)
      .digest("hex"),
  );
  const received = Buffer.from(signature);
  // timingSafeEqual throws on length mismatch, so compare lengths first
  return (
    received.length === expected.length &&
    crypto.timingSafeEqual(received, expected)
  );
}
```

## 76: How do you deliver webhooks reliably, and what do consumers need to handle?

Delivery is at least once. The sender writes each event to a durable queue or outbox in the same transaction as the data change, then retries failed deliveries with exponential backoff and jitter for hours or days. Consumers must treat events as at-least-once, so they deduplicate with the event ID and make handlers idempotent. Receivers should acknowledge quickly with a 2xx and process the event asynchronously, because a slow receiver causes timeouts and retries. After the retry budget ends, move the event to a dead-letter store and give the customer a way to replay it.

## 77: How should a bulk endpoint report partial failures?

Accept an array of items and return a result per item, in the same order, with each item's status and either its result or its problem details. The overall status is 200 when the request was processed, even if some items failed, or 207 Multi-Status if you follow the WebDAV convention, which some teams find clearer. Do not report partial failure with a single 400 on the whole batch, because clients then cannot tell which items succeeded and may resend them all. Document whether the batch is atomic.

```json
{
  "results": [
    { "index": 0, "status": 201, "id": "cust_1" },
    {
      "index": 1,
      "status": 422,
      "problem": { "title": "Invalid email", "status": 422 }
    }
  ]
}
```

## 78: How do you decide between atomic and non-atomic bulk operations?

Atomic batches succeed or fail together, which is simple to reason about, but they hold locks longer, have a higher chance of failing for one bad item, and need a size limit. Non-atomic batches process each item independently and report results per item, which scales better but leaves partial state that clients must handle. For large imports, accept the job as a 202 with a status resource and process it in chunks, then report failures in a downloadable error file. Set a maximum batch size, document it, and return 413 or 422 when it is exceeded.

## 79: What is RFC 9457 problem details, and what fields does it define?

RFC 9457 (which replaces RFC 7807) defines a standard JSON error format with the media type `application/problem+json`. The members are `type` (a URI that identifies the problem kind, defaulting to `about:blank`), `title` (a short summary that does not change per occurrence), `status` (the HTTP status code), `detail` (an explanation for this occurrence) and `instance` (a URI for this occurrence). APIs can add extension members, such as an `errors` array for validation issues. Clients can branch on `type` instead of parsing messages.

```http
HTTP/1.1 422 Unprocessable Content
Content-Type: application/problem+json

{
  "type": "https://api.example.com/problems/validation-failed",
  "title": "Validation failed",
  "status": 422,
  "detail": "Two fields are invalid.",
  "instance": "/orders/req_8a1c",
  "errors": [{ "field": "email", "message": "must be a valid address" }]
}
```

## 80: How do you map domain errors to HTTP status codes consistently?

Define a small set of domain error classes, such as `NotFound`, `Conflict`, `ValidationError`, `PermissionDenied` and `RateLimited`, and map each to one status code in a single error handler. Do not let each route pick its own status. Keep unexpected errors mapped to 500 with no internal details, and log the stack trace with the request ID. Put the mapping in a test table, so changing it requires an explicit edit.

```js
// Fastify 5 error handler
const statusByError = { NotFound: 404, Conflict: 409, ValidationError: 422 };

fastify.setErrorHandler((err, req, reply) => {
  const status = statusByError[err.name] ?? 500;
  const problem = {
    type: `https://api.example.com/problems/${err.name.toLowerCase()}`,
    title: status === 500 ? "Internal error" : err.message,
    status,
    instance: req.id,
  };
  if (status === 500) req.log.error(err);
  reply.code(status).type("application/problem+json").send(problem);
});
```

## 81: How do you report several validation errors in one response?

Collect every validation failure, not just the first, so the client can fix them in one round trip. Put them in an `errors` array with a JSON Pointer to the field (RFC 6901), such as `/shippingAddress/city`, a machine-readable code, and a human message. Fastify's schema validation returns an array on `error.validation`, and you can convert it into this shape in the error handler. Use 422 or 400 for these responses, and do not leak internal schema names.

## 82: How do you design filtering without exposing an unbounded query language?

Start with named filters for the real use cases, such as `status`, `customerId` and `createdAfter`. Each filter maps to a fixed, indexed query. A general query language, such as OData or RSQL, lets clients build expensive queries that the database cannot index, and that makes denial-of-service attacks easy. If you must offer more, allow only a fixed set of fields and operators, cap the number of conditions, and reject queries that would scan the table.

## 83: How do sparse fieldsets and includes work, and what do they cost?

Sparse fieldsets let clients request only the fields they need, such as `fields[orders]=id,status`. Includes let them embed related resources, such as `include=customer`. Both reduce payload size and round trips for mobile clients. The cost is that the server must support many response shapes, which complicates caching (the cache key must include the field list), makes OpenAPI documentation harder and can produce N+1 queries when includes are not batched. Limit the allowed includes and fields, and check each include against the rules for the caller.

## 84: How do you let clients ask for partial responses safely?

Use an explicit allowlist of selectable fields per resource, and reject unknown names with 400 instead of ignoring them silently. Never build a database projection from raw client input, because that can expose columns that the caller is not allowed to read. Always include the identifier so clients can match responses. Document which fields are always returned, and keep sensitive fields out of the allowlist entirely.

## 85: How do you make a POST handler idempotent in Fastify with a unique constraint?

Insert the idempotency key into a table with a unique constraint before doing the work. If the insert fails with a unique violation, load the existing record and return the stored response or a conflict. This example uses PostgreSQL, whose unique violation code is `23505`.

```js
fastify.post("/payments", async (req, reply) => {
  const key = req.headers["idempotency-key"];
  if (!key)
    return reply
      .code(400)
      .send({ title: "Idempotency-Key is required", status: 400 });

  const hash = requestHash(req.body);
  try {
    await db.query(
      `INSERT INTO idempotency_keys (scope, key, request_hash, state)
       VALUES ($1, $2, $3, 'in_progress')`,
      [req.user.id, key, hash],
    );
  } catch (err) {
    if (err.code !== "23505") throw err;
    const { rows } = await db.query(
      "SELECT request_hash, state, response FROM idempotency_keys WHERE scope = $1 AND key = $2",
      [req.user.id, key],
    );
    if (rows[0].request_hash !== hash)
      return reply
        .code(422)
        .send({ title: "Key reused with a different body", status: 422 });
    if (rows[0].state !== "completed")
      return reply
        .code(409)
        .header("Retry-After", 1)
        .send({ title: "Request in progress", status: 409 });
    return reply.code(rows[0].response.status).send(rows[0].response.body);
  }

  const payment = await createPayment(req.body);
  await db.query(
    `UPDATE idempotency_keys SET state = 'completed', response = $3 WHERE scope = $1 AND key = $2`,
    [req.user.id, key, { status: 201, body: payment }],
  );
  return reply
    .code(201)
    .header("Location", `/payments/${payment.id}`)
    .send(payment);
});
```

The sketch leaves out cleanup and crash recovery. Real code also needs a lease for `in_progress` rows that never finish, and the payment insert and the key update should share a transaction when they touch the same database.

## 86: How do you design a PATCH endpoint that uses If-Match and returns 412?

The client reads the resource with its ETag, then sends the PATCH with `If-Match` set to that value. The server compares the stored ETag inside the same transaction that applies the change, using a row lock or a conditional update such as `UPDATE ... WHERE id = $1 AND version = $2`. If the version differs, the server returns 412 Precondition Failed and the current ETag, so the client can re-read and retry. Without the atomic check, two requests can both pass the comparison and overwrite each other.

## 87: What is the difference between 409 Conflict and 412 Precondition Failed?

412 is a precondition check on headers, such as `If-Match` or `If-Unmodified-Since`, that failed before the server changed anything. It means the client's view of the resource is stale. 409 means the request is valid in form, but it conflicts with the current state of the resource or system, such as a duplicate name or a status transition that is not allowed. A client handles them differently: for 412 it re-reads and reapplies its change, and for 409 it usually asks the user or applies a business rule.

## 88: How do compression and payload size affect API design?

Compression with gzip or Brotli (`Content-Encoding`) can shrink JSON responses by a large margin, and it is cheap to enable at the gateway or with a plugin such as `@fastify/compress` or the Express `compression` middleware. Compress only responses above a small threshold, because very small bodies may grow. Keep payloads small in the design instead: return summaries in lists and details on item endpoints, and paginate. Set a maximum request body size, and never let compression make the response vary in ways the cache does not know about, which is why `Vary: Accept-Encoding` matters.

## 89: Which errors should a client retry, and how should it back off?

Retry network failures, 429, 502, 503 and 504, and sometimes 500, but only for idempotent requests or requests with an idempotency key. Never retry 4xx errors other than 408 and 429, because the same request will fail again. Use exponential backoff with full jitter, so many clients do not retry in lockstep, and cap the total retry time. When the response includes `Retry-After`, wait at least that long. Stop after a small number of attempts and surface the failure to the user or to a dead-letter queue.

## 90: How do retries and idempotency keys work together on the client side?

The client generates one idempotency key per logical operation, not per attempt. It stores the key with the operation, so a retry after a timeout reuses the same key, and the server returns the original result instead of creating a second record. If the client crashes between sending and recording the outcome, the key is still stored, so a restart can finish safely. Generating a new key per attempt defeats the whole mechanism.

## 91: Where does a circuit breaker fit in an API that calls downstream services?

A circuit breaker wraps calls to a dependency and tracks failures and slow responses. When the failure rate passes a threshold, it opens, and calls fail fast without touching the dependency for a cool-down period. Then it allows a few trial calls and closes if they succeed. This stops retries and timeouts from piling up and taking down the API. Return a clear 503 with `Retry-After` when the circuit is open, and serve cached or partial data when the endpoint can tolerate it.

## 92: How do you avoid N+1 query patterns behind REST endpoints?

An N+1 pattern runs one query for a list and then one query per item to fetch a related field. Fix it by loading related rows in one query with a join or an `IN` list, then mapping them in memory. In Node.js, the DataLoader pattern batches lookups within one request tick. For REST, the fix can also be in the contract: embed a child only when the common case needs it, and otherwise return IDs and let the client request details. Measure query counts per request in staging, because N+1 bugs rarely show up with small test data.

## 93: When should a search endpoint use POST instead of GET?

GET is the right choice for simple searches with a handful of parameters, because the request is cacheable, bookmarkable and safe. Use POST for a search with a large or nested query body, such as many filters combined with boolean logic, because URLs have practical length limits and query strings are logged by proxies. A POST search is not cacheable by default, and it is not idempotent unless you say so. Some teams use `POST /orders/search` and mark it as safe in the docs, but a search that only reads data should still avoid side effects.

## 94: How do you validate requests against an OpenAPI document at runtime in Node.js?

Load the OpenAPI document at startup and let the framework or a middleware check each request against it. In Express 5, `express-openapi-validator` does this for paths, parameters and bodies. Fastify validates requests with JSON Schema on each route, and the OpenAPI document can be generated from those same schemas, so the contract and the validator stay in sync. Whichever option you pick, validate responses in tests too, because a server can accept a valid request and still return a shape that breaks the contract.

## 95: How can you detect breaking API changes in CI?

Diff the OpenAPI document from the main branch against the one in the pull request, and fail the build on breaking changes. Tools such as `oasdiff` report removed endpoints, new required request fields, changed types and narrowed enums. Treat new required inputs, removed response fields and changed meanings as breaking, and treat new optional fields and new endpoints as safe. Store the approved baseline in the repo, so the diff is reviewed like any other code change.

## 96: How do you propagate W3C traceparent headers through REST calls?

The W3C Trace Context standard defines the `traceparent` header, which carries a trace ID, a parent span ID and flags. Each service reads it on the way in, creates a child span, and sends an updated `traceparent` on every outbound call. OpenTelemetry's Node.js SDK does this for `http`, `fetch` and most frameworks when it is configured at startup. Also pass a `tracestate` header if you use vendor-specific data, and make sure the gateway forwards these headers instead of dropping them.

## 97: Why does a gateway return 502 or 504, and how do you debug it?

502 means the gateway reached the upstream, but the upstream closed the connection, returned a malformed response or crashed. 504 means the upstream did not answer before the gateway timeout. Check the gateway's timeout settings against the service's own timeouts, because a service that takes 40 seconds behind a 30-second gateway timeout always produces 504s. Look at the upstream's logs for the same request ID, and watch for connection resets when the service's keep-alive timeout is shorter than the gateway's pool idle timeout.

## 98: How do you find out why an endpoint is slow?

Start with the metrics for that route: latency percentiles (p50, p95, p99), request rate and error rate, split by route template. Then trace one slow request end to end with distributed tracing, and check whether the time goes to the database, an outbound call, serialization or waiting in the event loop. In Node.js, measure event loop delay with `perf_hooks.monitorEventLoopDelay` to find CPU-bound work. Compare query counts and payload sizes against a good request, because the slow case is often a larger page or an N+1 pattern.

## 99: Should DELETE be a soft delete or a hard delete in a REST API?

The HTTP method is the same either way. DELETE should succeed once, return 204 or 200, and make the resource unavailable. A soft delete keeps the row with a `deletedAt` timestamp, which supports undo, audits and sync, and GET returns 404 or 410 for it. A hard delete frees storage and removes the data, which may be required by privacy rules. Soft deletes need filters on every query and a retention job, and the API should explain the difference in its docs, because clients may expect deleted items to show up in change feeds.

## 100: How do you design a multi-tenant API with the tenant in the path or in the token?

Putting the tenant in the path (`/tenants/{tenantId}/orders`) makes the scope explicit, easy to route, log and cache, and it suits per-tenant domains. Putting it only in the token keeps URLs short and prevents clients from naming other tenants, but every handler must derive the tenant from the token and never trust a body field. Either way, enforce tenant isolation in the data layer too, for example with row-level security or a tenant filter that every query shares. Test that a token for tenant A gets 404 for tenant B's IDs, not 403, so IDs do not leak.

# Advanced Questions (101-150)

## 101: Design a payments API: how do charges, refunds and idempotency fit together?

Model a charge as a resource with a state machine: `requires_action`, `processing`, `succeeded`, `failed`, `canceled`. Create charges with `POST /charges` and a required `Idempotency-Key`, and return 201 with a `Location` header even when processing is still pending. Refunds are a child collection, `POST /charges/{id}/refunds`, because a refund depends on a charge and can be partial, so track the total refunded and reject amounts above the remaining balance with 422. Every money field is an integer in the smallest currency unit with an explicit currency code, never a float. Each external call to the card network is made with its own idempotent reference, so a crash after the call does not double charge. Notify clients through signed webhooks and let them read the current state at any time, because webhooks can arrive late or out of order. Audit every state change, and store the raw provider response for disputes.

## 102: Design a public developer API platform with keys, quotas, versioning and sandboxes.

Start with the contract: an OpenAPI document per version, generated and tested in CI, with examples that work in the sandbox. Use one API key per application and environment, stored as a hash, with scopes for least privilege, rotation support and an audit log. Enforce quotas at the gateway with per-plan limits and burst allowances, and return rate limit headers so SDKs can back off. Run a sandbox environment with its own data and keys, so developers can test without affecting production. Version by a date or a major number, publish a deprecation policy (for example twelve months of notice), and send `Sunset` and `Deprecation` headers. Provide official SDKs generated from the OpenAPI document, but review them by hand. Track error rates per key, so you can contact customers who break your limits or who call deprecated endpoints.

## 103: Design a rate limiter that works across multiple regions.

Per-region limiters are simple and fast, but a client can send its full quota to each region at once. A global limit needs shared state, which adds latency if it is synchronous across regions. A common design gives each region a share of the global quota and rebalances the shares periodically based on observed traffic, which allows bursts to be approximate. For strict global limits, route the client's requests to a home region with a consistent hash, so one counter serves each key. Accept that limits are approximate, document it, and set the local margin so that a regional failure does not reject all traffic.

## 104: How do you paginate a table with billions of rows and constant inserts?

Use keyset pagination on a monotonic key, such as a time-ordered ID like UUIDv7 or a sequence, with a composite index that matches the sort. Offset pagination is out of the question at this scale, because the database scans every skipped row. For queries that filter on many columns, a composite index per common filter combination is needed, and the query planner must use it, so check `EXPLAIN` on production-sized data. Count totals asynchronously or return an estimate, because a `COUNT(*)` over billions of rows is slow. Bound the cursor's lifetime, since a cursor that points to deleted rows should still resume without errors.

## 105: How do you design a feed endpoint so clients see no duplicates or gaps under concurrent writes?

Items become visible in a different order than they were created, because a transaction that started earlier can commit later. A pure timestamp cursor can therefore skip an item that commits after the client has moved past its timestamp. Fix this with a watermark: only return items older than a commit horizon, such as a few seconds behind the current time, or use an append-only sequence assigned at commit time, which is visible in order. Clients should tolerate small duplicates by deduplicating on ID. Document the guarantee the feed actually gives, such as at least once, rather than promising exactly once.

## 106: How do CDNs cache REST API responses, and how do you purge them?

A CDN caches responses based on the URL, the `Vary` headers and the `Cache-Control` directives, with `s-maxage` setting the CDN lifetime separately from the browser's. Cache only safe, public GET responses, and never cache responses that depend on the user unless the CDN supports a per-user key. For purging, tag each response with the resources it contains. Fastly uses `Surrogate-Key` headers and Cloudflare uses `Cache-Tag` on plans that support it, and a write can then purge every response that carries the changed resource's tag. Purging by URL alone misses list endpoints that include the item.

## 107: What are the cache invalidation strategies for REST resources?

The main options are time-based expiry (short `max-age`), explicit purge on write (delete or update the cached copy when the resource changes), versioned keys (put a version number in the URL or cache key, and bump it on change), and validation with ETags (clients or proxies check with the origin each time). Time-based expiry is simple but serves stale data for up to its lifetime. Purge on write is accurate but needs a complete list of the affected URLs. Versioned keys avoid purges entirely and are often the most reliable choice for immutable content. Pick the strategy per resource type based on how stale the data may be.

## 108: How do stale-while-revalidate and stale-if-error change failure behavior?

`stale-while-revalidate=30` lets a cache serve an expired response immediately while it fetches a fresh copy in the background, which hides latency for most requests. `stale-if-error=600` lets a cache serve a stale copy when the origin returns an error or cannot be reached, which keeps the API readable during an outage. Both trade freshness for availability, so use them only for data that can be a few minutes old. Clients should be able to tell that a response is stale, so the cache can add a `Warning` header or the API can include an `asOf` timestamp in the body.

## 109: How do you prevent a thundering herd when a hot cache entry expires?

When a popular key expires, thousands of requests miss at once and all hit the origin, which can cause a cascading failure. Use request coalescing, so only one request per key goes to the origin while others wait for its result. Add jitter to TTLs so keys do not expire together, and use stale-while-revalidate so one request refreshes the entry while the rest get the stale copy. Protect the origin with a concurrency limit per key. For keys that are very hot, refresh them before expiry from a background job.

## 110: How do HTTP/2 and HTTP/3 change API design decisions?

HTTP/2 multiplexes many requests over one connection and compresses headers, which reduces the cost of many small calls. It makes chatty designs less painful, but it does not remove the cost of each request, so batching and sensible resource design still matter. HTTP/3 runs over QUIC, which avoids head-of-line blocking across streams and speeds up connection setup on lossy networks, which helps mobile clients. APIs usually do not need changes in their URL or method design for either protocol, but servers must handle concurrent streams, flow control and request limits. Do not use server push as a design tool, because browsers and most clients no longer support it well.

## 111: How does TLS handshake cost affect API latency, and how do you reduce it?

A new TLS connection adds one or two round trips before the first request, and on mobile networks that can be hundreds of milliseconds. Reduce it by keeping connections alive and reusing them, using TLS 1.3 with session resumption, and terminating TLS close to the user at a CDN or edge. Keep certificates chains short, and enable OCSP stapling. For server-to-server calls, pool connections in the client and size the pool to the expected concurrency, instead of opening a new connection per request.

## 112: How do you scale an API gateway to 100,000 requests per second?

Keep the gateway stateless, so it scales horizontally behind a layer 4 load balancer, and keep its per-request work small. Move shared state, such as rate limit counters, into a fast store that is sharded and replicated, and accept a small amount of approximation for local caches. Avoid body inspection or transformation on the hot path, because parsing JSON for every request is the usual bottleneck. Set timeouts and concurrency limits per upstream, so a slow service cannot consume all gateway workers. Measure the gateway's own latency separately, and autoscale on CPU and connection count together.

## 113: What are the failure modes of idempotency keys, such as TTL expiry and partial failures?

A key that expires after 24 hours turns a late retry into a second charge, so the retention window must be longer than the longest client retry window, and clients should not retry after that. A request that changes the database but crashes before saving the response leaves the key stuck in `in_progress` or, worse, lets a retry repeat the side effect. Keep side effects and the key record in one transaction when they share a database, or use the outbox pattern for external calls. Reusing a key with a different body must fail. Track how often that happens, because it usually signals a client bug.

## 114: How do you get effectively-once side effects from at-least-once delivery?

Networks and queues deliver messages at least once, so exactly-once delivery is not practical across services. The usual approach is at-least-once delivery combined with idempotent handlers. The handler records the operation ID in the same transaction as its side effect, and it skips the work when that ID already exists. For external services, pass the operation ID as their idempotency key. The result looks exactly once to the business, because the duplicated delivery does no extra work.

## 115: How does the transactional outbox pattern connect REST writes to events and webhooks?

A write often needs to change the database and publish an event, but a database commit and a message send cannot be atomic. The outbox pattern writes the event into an `outbox` table in the same transaction as the data change. A relay process reads new rows and publishes them, then marks them as sent. If the process crashes, it republishes, which is safe because consumers deduplicate. Change data capture tools, such as Debezium, can replace the polling relay. This is the most reliable way to make webhooks match what the API actually committed.

## 116: How do you run webhook delivery at scale without one bad endpoint blocking others?

Use a queue per destination or a fair scheduler, so one slow or failing endpoint does not hold up deliveries to others. Limit concurrent deliveries per endpoint, apply timeouts, and back off or pause endpoints that fail repeatedly. Track success rates per endpoint and disable an endpoint with a notice to its owner after a long failure run. Store payloads with a retention period, and let consumers replay events from a time range. Keep the sending path separate from the database, so webhook storms do not slow down the API itself.

## 117: Can webhooks guarantee ordering, and how do consumers cope without it?

Retries, parallel workers and network reordering make strict ordering across events very hard to guarantee. Most providers do not promise it. Give each event a per-resource sequence number or a timestamp, so consumers can detect out-of-order arrival. The simplest robust rule for consumers is to treat the event as a hint: when an event arrives, fetch the current resource from the API and store the state, rather than applying the event's delta. If the consumer needs ordering, it can buffer events by sequence and wait for gaps, with a timeout.

## 118: What are the main risks in the OWASP API Security Top 10?

The list covers broken object level authorization (IDs that let one user reach another user's data), broken authentication, broken object property level authorization (excessive data exposure and mass assignment), unrestricted resource consumption, broken function level authorization (admin endpoints reachable by normal users), unrestricted access to sensitive business flows, server-side request forgery, security misconfiguration, improper inventory management (forgotten old versions and shadow APIs) and unsafe consumption of third-party APIs. For system design, the big wins are per-object authorization checks, response field allowlists, resource limits, an inventory of every version and endpoint, and a clear list of external services the API trusts.

## 119: How do you prevent broken object level authorization (BOLA) in REST endpoints?

BOLA happens when a handler checks that the caller is logged in, but not that the caller owns the object in the URL. Every route that takes an ID must load the object with the caller's scope, for example `SELECT ... WHERE id = $1 AND tenant_id = $2`, and return 404 when nothing matches. Put this check in a shared function, not in each handler, and write tests that call each endpoint with another user's ID. Random UUIDs make guessing harder, but they are not a substitute for these checks.

## 120: How do you prevent mass assignment in Node.js REST endpoints?

Mass assignment happens when a handler copies the whole request body into a database update, so a client can set fields such as `role`, `balance` or `ownerId` that it should not control. Define an explicit schema for each operation and accept only those fields. In Express 5, parse the body and pick the allowed keys, or validate with a schema library such as Zod, Valibot or AJV, with `additionalProperties: false`. In Fastify, put the JSON Schema on the route so unknown properties are removed or rejected. Server-controlled fields, such as IDs and timestamps, should never come from the body.

```js
const createOrderSchema = {
  type: "object",
  additionalProperties: false,
  required: ["items"],
  properties: {
    items: { type: "array", maxItems: 100, items: { type: "object" } },
    note: { type: "string", maxLength: 500 },
  },
};
```

## 121: What are the trade-offs between JWT and opaque tokens for REST APIs?

A JWT is self-contained, so any service can verify it offline with the public key, which removes a lookup on every request. Its weakness is revocation: until it expires, it stays valid, unless you keep a deny list that every service checks. Opaque tokens are random strings that the server looks up, which makes revocation immediate and keeps claims out of the client, but it adds a lookup or introspection call on every request. Many systems use short-lived JWTs for access, opaque refresh tokens with rotation, and a small revocation cache. Always pin the accepted algorithm and check the `aud` and `iss` claims.

## 122: How should OAuth 2.0 scopes be designed for REST APIs?

Scopes should map to coarse capabilities that users understand, such as `orders:read` and `orders:write`, not to individual endpoints. Each token should carry only the scopes the client needs, which limits the damage from a leaked token. Enforce scopes at the gateway for coarse checks and in the service for per-object rules, because a scope alone never proves ownership. Keep the scope list small and stable, and add new scopes instead of overloading old ones. Use the `audience` claim to stop a token issued for one API from being accepted by another.

## 123: How do URL-accepting features create SSRF risks, and how do you mitigate them?

An API that fetches a URL on the caller's behalf, such as a webhook target, an image import or a link preview, can be tricked into requesting internal addresses like `http://169.254.169.254/` (cloud metadata) or private services. Mitigate by resolving the hostname and rejecting private, loopback and link-local addresses, then connecting to the resolved IP so DNS rebinding cannot swap it after the check. Allow only `https`, restrict ports, limit redirects and response size, and run the fetch from a network segment with no access to internal services. Validate the address on every redirect, not only the first request.

## 124: How do you protect an API from oversized or deeply nested payloads?

Set a maximum body size at the gateway and in the framework, such as `express.json({ limit: '100kb' })` in Express 5 or `bodyLimit` in Fastify, and return 413 when it is exceeded. Limit JSON nesting depth and array lengths in the schema, because a deeply nested document can exhaust the parser's stack or memory. Cap string lengths and the number of keys in objects. Apply the same limits to query strings, since a huge filter list is a payload too. Set time limits for reading the body, so a slow client cannot hold a connection open forever.

## 125: Which API changes are breaking, and how do you handle enum and default value changes?

Breaking changes include removing or renaming fields, changing a field's type or meaning, making an optional field required, tightening validation, and changing the default behavior when a parameter is missing. Adding an enum value is breaking for clients that switch over the values without a default branch, so document that clients must handle unknown values. Changing a default is breaking when clients relied on it, even though the schema did not change. Publish the rules for what counts as breaking, and make clients follow the robustness principle: accept what you can, send only what you know.

## 126: How does expand and contract work for renaming a field in a live API?

Expand and contract, also called parallel change, avoids a breaking rename. First, add the new field alongside the old one, and make writes accept either name and reads return both. Next, publish the new field in the docs and give clients a deadline to move. Track which clients still use the old field, using logs or per-key metrics. Finally, stop accepting the old field after the deadline, and only then remove it from responses. Each step is deployable and reversible, and the API never serves a response that breaks an older client.

## 127: How do you handle idempotency and writes across multiple regions?

The simplest design routes all writes for one resource to one home region, so the idempotency record and the data share one consistent store. Clients can then retry against any region, which forwards the write to the home region. If writes must be accepted locally, the idempotency key must be replicated synchronously, or two regions can accept the same key and both complete the work. A region outage then becomes a question of whether to block writes or accept them and reconcile later. Make this trade-off explicit in the API docs, because it determines what a retry can promise.

## 128: How do you offer read-your-writes behavior when reads go to replicas?

After a write, the client may read from a replica that has not received it yet, and it sees its own change missing. Options include reading from the primary for a short window after a write, sending the write's log position or version back to the client and passing it on later reads, so the replica can wait until it has caught up, or using ETags that include the version. A common pattern returns a `version` in the write response and accepts `minVersion` on reads. Document the behavior, because a response can be stale even when the status is 200.

## 129: When should you use database pessimistic locks instead of ETag-based optimistic concurrency?

Optimistic concurrency with ETags suits most REST updates, where conflicts are rare and the client can retry after a 412. It avoids holding locks while the client thinks, which matters for user interfaces and slow clients. Pessimistic locks, such as `SELECT ... FOR UPDATE`, suit high-contention updates that run quickly on the server, such as a stock counter or a seat reservation, where conflicts are frequent and retrying wastes work. Do not hold a database lock across an HTTP call to the client or an external service, because a slow caller then blocks every other writer.

## 130: How do sagas appear behind a REST API, and how do clients see compensation?

A saga splits a business operation into local steps, each with a compensating action that undoes it. For a REST API, the write returns 202 Accepted with a saga or operation ID, and the status resource shows steps such as `reserved`, `charged` and `compensating`. If a step fails, the saga runs the compensations, for example releasing inventory and refunding a charge, and the status resource moves to `failed` with a problem object explaining what was undone. Clients must not assume the operation is atomic, so the docs should describe the intermediate states and the final ones clearly.

## 131: Design a bulk import API for ten million rows.

The client first requests an upload slot with `POST /imports`, which returns a job ID and a pre-signed URL for the file, then uploads the file directly to object storage. Completing the upload triggers `POST /imports/{id}/start` or an automatic job, which returns 202 with a status resource. Workers read the file in chunks, validate each row, and write valid rows in batches with idempotent keys derived from the row's natural key, so a restarted job does not duplicate data. Progress counts appear in the status resource, and row-level errors go to a downloadable CSV or JSON report with the line numbers. The API should stay responsive during the job, so no request waits for the whole import.

## 132: How do pre-signed URLs fit into a REST design for large files?

A pre-signed URL is a time-limited, signed link that lets a client upload or download an object directly from storage, such as S3, without sending the bytes through the API. The REST API creates the file resource, checks permissions, and returns the URL, so the API keeps control over who may access what. Limit the lifetime to minutes, bind the URL to a content type and maximum size where the storage supports it, and never embed long-lived credentials. The API should issue a new URL on each read, rather than store one, because old URLs expire.

## 133: How do you define SLOs for a REST API?

An SLO is a target for a measurable signal, such as "99.9 percent of `GET /orders/{id}` requests succeed in under 300 ms over 30 days." Define them per important user journey and per route group, not one number for the whole API. Use the success definition that the client sees, so 4xx errors caused by client mistakes do not count as failures, but 5xx and timeouts do. The error budget is the allowed failure, and when it runs out, the team slows feature work. Alert on fast burn of the budget rather than on single spikes.

## 134: How do you keep metrics per route without high cardinality?

Label metrics with the route template, such as `/orders/:id`, and never with the raw path, because every order ID would create a new time series and overload the metrics store. Limit labels to small, bounded sets: method, route template, status class and region. Put user, tenant and request IDs into logs or traces, which handle high cardinality better. Some frameworks expose the matched route, so use that instead of parsing the URL yourself. Review new labels in code review, because one careless label can multiply the cost of the whole metrics system.

## 135: How should an API degrade gracefully under partial failure?

Decide per endpoint what a good partial answer looks like. A product page can show cached prices with an `asOf` time when pricing is down, and omit the recommendations section rather than fail the whole request. Return 503 with `Retry-After` when the API cannot serve anything useful, and return 200 with explicit flags for missing parts, such as `"reviews": {"status": "unavailable"}`. Set timeouts on each downstream call, so one slow dependency cannot hold every worker. Shed load early with concurrency limits and fail fast, because a fast 503 is better than a timeout after 30 seconds.

## 136: How do you propagate timeouts and deadlines across a chain of REST calls?

A client's total time budget should shrink as the request passes through services. The gateway sets a deadline, for example 2 seconds from now, and each service subtracts the time already used before calling the next one, leaving a margin for its own work. In Node.js, this means computing `deadline - Date.now()` for each outbound `fetch` and passing it as the timeout with `AbortSignal.timeout(ms)`. Without propagation, a service may spend 5 seconds on work the client has already abandoned. Pass the remaining budget in a custom header that your services agree on, because HTTP does not define a standard deadline header.

```js
async function callInventory(orderId, deadlineMs) {
  const remaining = deadlineMs - Date.now();
  if (remaining <= 0) throw new Error("deadline exceeded");
  return fetch(`http://inventory.internal/items/${orderId}`, {
    signal: AbortSignal.timeout(remaining),
  });
}
```

## 137: When is REST the wrong choice compared with GraphQL or RPC?

REST fits resource-oriented CRUD with simple caching, public audiences and clear URL-based permissions. GraphQL fits clients that need many shapes of the same graph in one round trip, such as a dashboard with flexible views, but it makes HTTP caching harder, pushes complexity into resolvers and needs query cost limits. gRPC fits internal service-to-service calls where performance, streaming and strong typing matter more than browser support. A typical mix is REST for public and partner APIs, gRPC between internal services, and GraphQL for one rich client, behind a gateway. Choose based on the clients, the caching needs and who will operate the system.

## 138: How do you design an API for mobile clients on flaky networks?

Expect requests to fail after the server has already processed them, so every write needs an idempotency key and every read needs to be retryable. Store pending writes in a local outbox on the device and send them in order when the network returns. Offer delta endpoints that return only what changed since a cursor, instead of full reloads, and use ETags to avoid downloading unchanged data. Keep payloads small, use compression, and let the app show cached data while it refreshes. Return enough status in responses that the app can tell whether a write is pending or done.

## 139: How do delta sync APIs work, including deletes?

A delta endpoint takes a cursor, such as `GET /items/changes?cursor=...`, and returns every item changed since that cursor, together with a new cursor. The cursor is usually a sequence number or a timestamp with an ID tiebreaker, and it must come from a monotonic source, such as a change log table. Deletes need tombstones, which are records that say an item was removed, because the client otherwise keeps stale rows forever. Tombstones must be kept for at least as long as the longest offline period, and clients that fall behind that window should get a full resync signal such as 410 Gone.

## 140: How do Node.js event loop and JSON serialization affect API throughput?

Node.js runs JavaScript on one thread for each process, so any long synchronous task blocks every request on that process. `JSON.stringify` on a huge object, regex backtracking on user input and large synchronous crypto calls are common causes. Measure event loop delay and move heavy work to worker threads or to separate services. Stream large responses instead of building them in memory, and use fast serializers for hot routes, such as schema-based serialization in Fastify. Run one process per CPU core with a cluster or a process manager, and let the load balancer spread requests across them.

## 141: When should you stream responses, and how does backpressure apply?

Stream when the response is large or produced gradually, such as a CSV export of millions of rows or an NDJSON feed. Streaming starts sending data quickly and keeps memory flat. Backpressure means the server pauses reading from the database when the client is slow to receive. In Node.js, use `stream.pipeline` so errors and cleanup are handled, and respect the return value of `write` or let `pipeline` manage it. Streamed responses cannot change the status code after the first byte is sent, so validate the request and fetch the first rows before writing the headers.

## 142: Design the trip lifecycle API for a ride-sharing app with state transitions.

Model a trip as a resource with a `state` field and a fixed set of states, such as `requested`, `matched`, `en_route`, `in_progress`, `completed` and `canceled`. Clients read the trip at `GET /trips/{id}` and act through sub-resource actions, such as `POST /trips/{id}/cancel` and `POST /trips/{id}/rate`. Each action checks the current state and returns 409 when the transition is not allowed, with the current state in the problem details. Actions are idempotent, so canceling twice returns the same result. Driver and rider get different views through scoped representations, and each state change emits a webhook and is stored in a history table.

## 143: Should you use custom action endpoints or state fields, and which should you choose?

Custom action endpoints, such as `POST /trips/{id}/cancel`, name the business intent and can enforce rules and side effects in one place. A state field updated through `PATCH` lets clients set any allowed state, which hides the rules inside the server and makes it hard to tell which transitions are valid. Use actions for transitions with side effects, validation or permissions that differ by role, and use PATCH for simple field changes. Keep the naming consistent, and list every action and its allowed starting states in the OpenAPI document.

## 144: How do you isolate noisy tenants in a multi-tenant SaaS API?

Noisy neighbors are tenants whose load slows everyone else. Give each tenant its own rate limit and quota, and enforce them at the gateway so one tenant's bursts never reach shared services. Use bulkheads, meaning separate connection pools, worker pools or queues for large tenants or workload classes. Track per-tenant latency and error metrics, and let large customers move to a dedicated shard or cell when their load justifies it. Return 429 with the tenant's quota headers, so the tenant can tell that it, and not the platform, hit the limit.

## 145: How do you migrate an API to a new service without breaking clients?

Use the strangler fig pattern. Put a gateway or proxy in front of the old API, route each endpoint to the new service one at a time, and keep the URLs and response shapes the same. Run shadow traffic first, where the new service receives copies of requests and its responses are compared with the old ones. When the data moves, choose one system of record and use a sync job or change data capture during the transition, so writes do not diverge. Remove the old route only after clients have stopped calling it, and keep a rollback route that can be switched back in seconds.

## 146: A client creates duplicate orders on retry. How do you diagnose and fix it?

First confirm the pattern in logs: group requests by client and by the body hash, and look for two `POST /orders` calls within a few seconds with the same content and no idempotency key, or with different keys from the same retry loop. Check whether the client's timeout is shorter than the server's processing time, which triggers retries while the first request is still running. The fix has two parts. The server must accept an idempotency key on `POST /orders` and return the original response for repeats, with a lock for requests still in progress. The client must generate the key once per order attempt and reuse it on every retry, and it must not retry the order when it cannot tell whether the first request succeeded.

## 147: ETags stop matching behind a load balancer. Why, and how do you fix it?

Each instance may generate an ETag differently, for example by hashing its own serialization, a process start time or an internal row version with different timestamps, so the same content gets different tags on different nodes. A gzip filter can also change the ETag when compression is applied on some nodes only. The fix is to derive the ETag only from the content and a stored version, so every instance computes the same value, and to use weak ETags (`W/"..."`) when byte-for-byte equality cannot be guaranteed after compression. Check that the gateway does not strip or rewrite `ETag` and `If-None-Match` headers, and that all instances have the same serialization settings.

## 148: Design the REST API for a file storage service with resumable uploads and sharing.

Model files and folders as resources, with a `files` collection, a `versions` sub-collection and a `shares` collection for links. Create an upload session with `POST /uploads` that returns an upload URL and the expected size, then send chunks with `PUT` and a `Content-Range` header, and resume by asking the server which bytes it has. Finish with `POST /uploads/{id}/complete`, which verifies a checksum and creates the file version. Shares are separate resources with their own permissions, expiry and password, so revoking one does not affect the file. Downloads go through short-lived signed URLs, and version history is kept with a retention policy that the API exposes.

## 149: Which transport should a real-time dashboard use: polling, SSE or WebSockets?

Start with the update rate and the direction of data. Polling every 5 to 15 seconds is enough for many dashboards, uses plain cached GET requests and scales well behind a CDN, though the data can lag. Server-sent events suit one-way updates from server to browser, reconnect automatically, pass through most proxies and work over HTTP/2. WebSockets suit bidirectional, low-latency interaction, but they bypass HTTP caching and need sticky routing or a pub/sub layer across instances. For most read-mostly dashboards, use SSE for pushes and fall back to polling when the stream fails, and keep the REST endpoints for the initial state.

## 150: Review a set of endpoints such as getUser and deleteOrder: what is wrong, and how do you fix it?

Common problems in such a set are verbs in the paths (`/getUser`, `/deleteOrder`), state changes behind GET, IDs in query strings for single resources, and inconsistent casing. Fix the paths to nouns with plural collections, such as `GET /users/{id}` and `DELETE /orders/{id}`, and use the methods for the action. Return 201 with a `Location` header on create, 204 on delete, and problem details for errors. Add pagination to the list endpoints, put authorization checks on every ID, and document the contract in OpenAPI. Each fix should be listed in the review with the reason and the migration plan, such as keeping the old paths until clients have moved.
