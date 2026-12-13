# System Design with GraphQL Interview Questions and Answers

_Last updated: December 13, 2026_

150 system design questions with answers about GraphQL, split into three levels: 50 easy, 50 moderate and 50 advanced. The easy questions cover the core ideas as they apply to a GraphQL service, the moderate ones cover practical patterns such as DataLoader, pagination, federation and caching, and the advanced ones cover scale, security, failure modes and "design X" scenarios. The answers target the GraphQL specification (October 2021 edition), `graphql` 16 for JavaScript, Apollo Server 4, Apollo Federation 2 and `graphql-ws`, with notes on other tools such as graphql-yoga, GraphQL Mesh and GraphQL Hive where they matter.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What problem does GraphQL solve compared with a set of fixed REST endpoints?](#1-what-problem-does-graphql-solve-compared-with-a-set-of-fixed-rest-endpoints)
- [2: What are the root operation types, and how should a system design use them?](#2-what-are-the-root-operation-types-and-how-should-a-system-design-use-them)
- [3: How does a GraphQL server execute a request?](#3-how-does-a-graphql-server-execute-a-request)
- [4: What is the difference between schema-first and code-first development?](#4-what-is-the-difference-between-schema-first-and-code-first-development)
- [5: How do you design a schema around a product domain instead of around database tables?](#5-how-do-you-design-a-schema-around-a-product-domain-instead-of-around-database-tables)
- [6: How do you model relationships between object types?](#6-how-do-you-model-relationships-between-object-types)
- [7: What is the difference between a nullable and a non-null field, and why does it matter for design?](#7-what-is-the-difference-between-a-nullable-and-a-non-null-field-and-why-does-it-matter-for-design)
- [8: What are input types, and why should mutations use them?](#8-what-are-input-types-and-why-should-mutations-use-them)
- [9: What are enums, and when do they cause trouble?](#9-what-are-enums-and-when-do-they-cause-trouble)
- [10: When would you use an interface or a union in a feed or search result?](#10-when-would-you-use-an-interface-or-a-union-in-a-feed-or-search-result)
- [11: What is a resolver, and what does it receive?](#11-what-is-a-resolver-and-what-does-it-receive)
- [12: What is the request lifecycle at a high level?](#12-what-is-the-request-lifecycle-at-a-high-level)
- [13: Why do GraphQL APIs usually expose a single HTTP endpoint, and what does that cost?](#13-why-do-graphql-apis-usually-expose-a-single-http-endpoint-and-what-does-that-cost)
- [14: What does the GraphQL over HTTP specification say about requests and responses?](#14-what-does-the-graphql-over-http-specification-say-about-requests-and-responses)
- [15: Why should clients use variables instead of putting values into the query string?](#15-why-should-clients-use-variables-instead-of-putting-values-into-the-query-string)
- [16: How do partial data and the errors array work in a response?](#16-how-do-partial-data-and-the-errors-array-work-in-a-response)
- [17: What are custom scalars, and where do they fit?](#17-what-are-custom-scalars-and-where-do-they-fit)
- [18: What is introspection, and when should it be disabled?](#18-what-is-introspection-and-when-should-it-be-disabled)
- [19: How does GraphQL compare with REST on over-fetching and under-fetching?](#19-how-does-graphql-compare-with-rest-on-over-fetching-and-under-fetching)
- [20: What role does the schema play as a contract?](#20-what-role-does-the-schema-play-as-a-contract)
- [21: What is a field alias, and why do systems use it?](#21-what-is-a-field-alias-and-why-do-systems-use-it)
- [22: What are fragments, and how do they help the client architecture?](#22-what-are-fragments-and-how-do-they-help-the-client-architecture)
- [23: How does the @deprecated directive fit into schema evolution?](#23-how-does-the-deprecated-directive-fit-into-schema-evolution)
- [24: What do the @skip and @include directives do?](#24-what-do-the-skip-and-include-directives-do)
- [25: How should mutations be designed for safe retries?](#25-how-should-mutations-be-designed-for-safe-retries)
- [26: How does a subscription work at the transport level?](#26-how-does-a-subscription-work-at-the-transport-level)
- [27: What is an execution context, and why does it matter?](#27-what-is-an-execution-context-and-why-does-it-matter)
- [28: What belongs in the context object?](#28-what-belongs-in-the-context-object)
- [29: Where does GraphQL fit in a microservice architecture?](#29-where-does-graphql-fit-in-a-microservice-architecture)
- [30: How do GraphQL and gRPC differ?](#30-how-do-graphql-and-grpc-differ)
- [31: Why does a list field need pagination?](#31-why-does-a-list-field-need-pagination)
- [32: What is the difference between offset-based and cursor-based pagination?](#32-what-is-the-difference-between-offset-based-and-cursor-based-pagination)
- [33: What is the Relay connection specification?](#33-what-is-the-relay-connection-specification)
- [34: What is a persisted query?](#34-what-is-a-persisted-query)
- [35: How do file uploads work in GraphQL?](#35-how-do-file-uploads-work-in-graphql)
- [36: Should GraphiQL or a similar explorer ship to production?](#36-should-graphiql-or-a-similar-explorer-ship-to-production)
- [37: What is the Node interface and why do systems use it?](#37-what-is-the-node-interface-and-why-do-systems-use-it)
- [38: What is the difference between query depth and query complexity?](#38-what-is-the-difference-between-query-depth-and-query-complexity)
- [39: How does a GraphQL server library differ from a GraphQL client?](#39-how-does-a-graphql-server-library-differ-from-a-graphql-client)
- [40: How do GraphQL APIs handle versioning?](#40-how-do-graphql-apis-handle-versioning)
- [41: What is a batched HTTP request?](#41-what-is-a-batched-http-request)
- [42: What is the typename field, and why do clients ask for it?](#42-what-is-the-typename-field-and-why-do-clients-ask-for-it)
- [43: How do authentication and authorization apply to a GraphQL request?](#43-how-do-authentication-and-authorization-apply-to-a-graphql-request)
- [44: Why does GET support for queries matter?](#44-why-does-get-support-for-queries-matter)
- [45: What does the default resolver do?](#45-what-does-the-default-resolver-do)
- [46: Why should operations have names?](#46-why-should-operations-have-names)
- [47: Are mutations in a single request run in order?](#47-are-mutations-in-a-single-request-run-in-order)
- [48: What is the main cost of GraphQL in a team's system design?](#48-what-is-the-main-cost-of-graphql-in-a-teams-system-design)
- [49: What is the difference between a mutation's return value and a query's?](#49-what-is-the-difference-between-a-mutations-return-value-and-a-querys)
- [50: When is GraphQL a poor fit for a system?](#50-when-is-graphql-a-poor-fit-for-a-system)

### Moderate Questions (51-100)

- [51: How should a mutation payload be designed?](#51-how-should-a-mutation-payload-be-designed)
- [52: What are the trade-offs between union result types and the errors array?](#52-what-are-the-trade-offs-between-union-result-types-and-the-errors-array)
- [53: What is the N+1 problem in GraphQL resolvers?](#53-what-is-the-n1-problem-in-graphql-resolvers)
- [54: How does DataLoader fix N+1?](#54-how-does-dataloader-fix-n1)
- [55: Why should DataLoader instances be created per request?](#55-why-should-dataloader-instances-be-created-per-request)
- [56: What rules does a DataLoader batch function have to follow?](#56-what-rules-does-a-dataloader-batch-function-have-to-follow)
- [57: What can go wrong when DataLoader caching meets mutations?](#57-what-can-go-wrong-when-dataloader-caching-meets-mutations)
- [58: How do you implement a cursor-based connection in a resolver?](#58-how-do-you-implement-a-cursor-based-connection-in-a-resolver)
- [59: How should cursors be encoded and validated?](#59-how-should-cursors-be-encoded-and-validated)
- [60: Why is keyset pagination better than offset in SQL for connections?](#60-why-is-keyset-pagination-better-than-offset-in-sql-for-connections)
- [61: How do you keep a feed stable when new items keep arriving?](#61-how-do-you-keep-a-feed-stable-when-new-items-keep-arriving)
- [62: How do REST and GraphQL compare for a public API?](#62-how-do-rest-and-graphql-compare-for-a-public-api)
- [63: When would you pick gRPC over GraphQL for internal traffic?](#63-when-would-you-pick-grpc-over-graphql-for-internal-traffic)
- [64: How does the Backend-for-Frontend pattern work with GraphQL?](#64-how-does-the-backend-for-frontend-pattern-work-with-graphql)
- [65: What is Apollo Federation 2, and what problem does it solve?](#65-what-is-apollo-federation-2-and-what-problem-does-it-solve)
- [66: What are subgraphs, the supergraph, and the router?](#66-what-are-subgraphs-the-supergraph-and-the-router)
- [67: What does the @key directive do in federation?](#67-what-does-the-key-directive-do-in-federation)
- [68: What is __resolveReference in federation?](#68-what-is-__resolvereference-in-federation)
- [69: How do Apollo Federation, schema stitching and GraphQL Mesh differ?](#69-how-do-apollo-federation-schema-stitching-and-graphql-mesh-differ)
- [70: When is GraphQL Mesh a good choice?](#70-when-is-graphql-mesh-a-good-choice)
- [71: What do GraphQL Hive and similar schema registries provide?](#71-what-do-graphql-hive-and-similar-schema-registries-provide)
- [72: What is the role of the router compared with a plain gateway?](#72-what-is-the-role-of-the-router-compared-with-a-plain-gateway)
- [73: How do you check for breaking schema changes in CI?](#73-how-do-you-check-for-breaking-schema-changes-in-ci)
- [74: How do you split ownership of a supergraph across teams?](#74-how-do-you-split-ownership-of-a-supergraph-across-teams)
- [75: What does the @shareable directive do, and when do you need it?](#75-what-does-the-shareable-directive-do-and-when-do-you-need-it)
- [76: What do @requires and @provides do in federation?](#76-what-do-requires-and-provides-do-in-federation)
- [77: What is the difference between persisted queries and stored operations?](#77-what-is-the-difference-between-persisted-queries-and-stored-operations)
- [78: How does CDN caching work with GraphQL?](#78-how-does-cdn-caching-work-with-graphql)
- [79: What is a normalized client cache?](#79-what-is-a-normalized-client-cache)
- [80: How do cache hints work on the server?](#80-how-do-cache-hints-work-on-the-server)
- [81: How do you cache resolver results in Redis?](#81-how-do-you-cache-resolver-results-in-redis)
- [82: How do you invalidate cached GraphQL responses?](#82-how-do-you-invalidate-cached-graphql-responses)
- [83: How is query cost analysis done?](#83-how-is-query-cost-analysis-done)
- [84: How do you limit query depth with a validation rule?](#84-how-do-you-limit-query-depth-with-a-validation-rule)
- [85: How do you rate limit by query cost instead of by request count?](#85-how-do-you-rate-limit-by-query-cost-instead-of-by-request-count)
- [86: How can aliases and field duplication be abused, and how do you limit it?](#86-how-can-aliases-and-field-duplication-be-abused-and-how-do-you-limit-it)
- [87: How do you implement authentication and authorization in resolvers?](#87-how-do-you-implement-authentication-and-authorization-in-resolvers)
- [88: How do you do field-level authorization without leaking data through errors?](#88-how-do-you-do-field-level-authorization-without-leaking-data-through-errors)
- [89: What is the difference between authenticating at the gateway and authorizing in subgraphs?](#89-what-is-the-difference-between-authenticating-at-the-gateway-and-authorizing-in-subgraphs)
- [90: How do you propagate auth context from the router to the subgraphs?](#90-how-do-you-propagate-auth-context-from-the-router-to-the-subgraphs)
- [91: How should errors be classified in a resolver?](#91-how-should-errors-be-classified-in-a-resolver)
- [92: How do you add logging and tracing to a GraphQL service?](#92-how-do-you-add-logging-and-tracing-to-a-graphql-service)
- [93: Why does naming operations help observability?](#93-why-does-naming-operations-help-observability)
- [94: How do you debug a slow GraphQL query?](#94-how-do-you-debug-a-slow-graphql-query)
- [95: What is a safe pattern for schema evolution?](#95-what-is-a-safe-pattern-for-schema-evolution)
- [96: How do usage metrics help decide when to remove a deprecated field?](#96-how-do-usage-metrics-help-decide-when-to-remove-a-deprecated-field)
- [97: How do you test resolvers and schemas?](#97-how-do-you-test-resolvers-and-schemas)
- [98: How do you handle timeouts for resolvers and upstream calls?](#98-how-do-you-handle-timeouts-for-resolvers-and-upstream-calls)
- [99: How do you update the client cache after a mutation?](#99-how-do-you-update-the-client-cache-after-a-mutation)
- [100: What are @defer and @stream, and when do you use them?](#100-what-are-defer-and-stream-and-when-do-you-use-them)

### Advanced Questions (101-150)

- [101: How does the execution engine run fields concurrently?](#101-how-does-the-execution-engine-run-fields-concurrently)
- [102: Why is validation cheaper than execution, and what does that mean for defense?](#102-why-is-validation-cheaper-than-execution-and-what-does-that-mean-for-defense)
- [103: How does a server handle a document with several operations?](#103-how-does-a-server-handle-a-document-with-several-operations)
- [104: What are the trade-offs of HTTP batching versus one operation per request?](#104-what-are-the-trade-offs-of-http-batching-versus-one-operation-per-request)
- [105: How does a federation query planner split an operation?](#105-how-does-a-federation-query-planner-split-an-operation)
- [106: How do you avoid waterfalls in federated queries?](#106-how-do-you-avoid-waterfalls-in-federated-queries)
- [107: How do you design entity resolution at scale?](#107-how-do-you-design-entity-resolution-at-scale)
- [108: What are the failure modes of federation?](#108-what-are-the-failure-modes-of-federation)
- [109: How do you scale subscriptions across many server instances?](#109-how-do-you-scale-subscriptions-across-many-server-instances)
- [110: How do you authenticate a WebSocket subscription?](#110-how-do-you-authenticate-a-websocket-subscription)
- [111: What are the cost and backpressure concerns with subscriptions?](#111-what-are-the-cost-and-backpressure-concerns-with-subscriptions)
- [112: How do you choose between subscriptions, polling and Server-Sent Events for a live feed?](#112-how-do-you-choose-between-subscriptions-polling-and-server-sent-events-for-a-live-feed)
- [113: How would you design a gateway for hundreds of backend services?](#113-how-would-you-design-a-gateway-for-hundreds-of-backend-services)
- [114: How do you run GraphQL in several regions?](#114-how-do-you-run-graphql-in-several-regions)
- [115: What layers protect against a denial-of-service through expensive queries?](#115-what-layers-protect-against-a-denial-of-service-through-expensive-queries)
- [116: How do you turn off introspection and field suggestions in production?](#116-how-do-you-turn-off-introspection-and-field-suggestions-in-production)
- [117: What are the main security risks specific to GraphQL?](#117-what-are-the-main-security-risks-specific-to-graphql)
- [118: How do you prevent brute force through batched mutations or aliases?](#118-how-do-you-prevent-brute-force-through-batched-mutations-or-aliases)
- [119: How do you handle nested mutations and N+1 writes?](#119-how-do-you-handle-nested-mutations-and-n1-writes)
- [120: How do you keep a write consistent across several subgraphs?](#120-how-do-you-keep-a-write-consistent-across-several-subgraphs)
- [121: How do idempotency keys work for GraphQL mutations?](#121-how-do-idempotency-keys-work-for-graphql-mutations)
- [122: What causes memory growth in a long-lived GraphQL server?](#122-what-causes-memory-growth-in-a-long-lived-graphql-server)
- [123: How do you keep Node.js resolvers from blocking the event loop?](#123-how-do-you-keep-nodejs-resolvers-from-blocking-the-event-loop)
- [124: How do you return large lists without exhausting memory?](#124-how-do-you-return-large-lists-without-exhausting-memory)
- [125: How do you compress GraphQL responses?](#125-how-do-you-compress-graphql-responses)
- [126: Design a GraphQL schema for an e-commerce product catalog.](#126-design-a-graphql-schema-for-an-e-commerce-product-catalog)
- [127: Design a GraphQL graph for a social feed.](#127-design-a-graphql-graph-for-a-social-feed)
- [128: How would you design a search API with facets in GraphQL?](#128-how-would-you-design-a-search-api-with-facets-in-graphql)
- [129: How do you handle breaking changes across a supergraph?](#129-how-do-you-handle-breaking-changes-across-a-supergraph)
- [130: How do you migrate a REST API to GraphQL incrementally?](#130-how-do-you-migrate-a-rest-api-to-graphql-incrementally)
- [131: How do you handle schema changes when mobile clients run old app versions?](#131-how-do-you-handle-schema-changes-when-mobile-clients-run-old-app-versions)
- [132: How do you authorize federated entities across subgraphs?](#132-how-do-you-authorize-federated-entities-across-subgraphs)
- [133: How do you keep DataLoader caches correct inside async code?](#133-how-do-you-keep-dataloader-caches-correct-inside-async-code)
- [134: Why is caching an authorized GraphQL response on a CDN dangerous?](#134-why-is-caching-an-authorized-graphql-response-on-a-cdn-dangerous)
- [135: How do you measure GraphQL performance against an SLO?](#135-how-do-you-measure-graphql-performance-against-an-slo)
- [136: How do you handle error observability without leaking internals to clients?](#136-how-do-you-handle-error-observability-without-leaking-internals-to-clients)
- [137: How do you make a GraphQL gateway resilient?](#137-how-do-you-make-a-graphql-gateway-resilient)
- [138: How do you cancel long-running GraphQL operations?](#138-how-do-you-cancel-long-running-graphql-operations)
- [139: How do you design custom directives for policies?](#139-how-do-you-design-custom-directives-for-policies)
- [140: How would you design a multi-tenant GraphQL API?](#140-how-would-you-design-a-multi-tenant-graphql-api)
- [141: How do you handle time zones, locales and currencies in schema design?](#141-how-do-you-handle-time-zones-locales-and-currencies-in-schema-design)
- [142: How do you design filtering and sorting for admin tables?](#142-how-do-you-design-filtering-and-sorting-for-admin-tables)
- [143: What are the risks of exposing internal ids, and how do you design global ids?](#143-what-are-the-risks-of-exposing-internal-ids-and-how-do-you-design-global-ids)
- [144: How do you organize a schema with thousands of types?](#144-how-do-you-organize-a-schema-with-thousands-of-types)
- [145: How do you avoid N+1 for counts in connections?](#145-how-do-you-avoid-n1-for-counts-in-connections)
- [146: How do you debug a p99 latency spike right after a deploy?](#146-how-do-you-debug-a-p99-latency-spike-right-after-a-deploy)
- [147: How do you run GraphQL on serverless functions?](#147-how-do-you-run-graphql-on-serverless-functions)
- [148: How would you design a GraphQL API for offline-first mobile clients?](#148-how-would-you-design-a-graphql-api-for-offline-first-mobile-clients)
- [149: What are the common anti-patterns in GraphQL system design?](#149-what-are-the-common-anti-patterns-in-graphql-system-design)
- [150: Design a GraphQL API for a booking system that needs strong consistency.](#150-design-a-graphql-api-for-a-booking-system-that-needs-strong-consistency)

---

# Easy Questions (1-50)

## 1: What problem does GraphQL solve compared with a set of fixed REST endpoints?

In a REST design, the server decides what each endpoint returns, so a screen that needs a user, their last orders and their wishlist often makes three calls and receives fields it never shows. GraphQL moves that decision to the client: one typed schema describes everything the API can return, and each client asks for the exact shape it needs in a single request. The design work shifts from "which endpoints do we expose" to "what graph of types do we model, and who is allowed to walk it".

## 2: What are the root operation types, and how should a system design use them?

GraphQL has three root types: `Query` for reads, `Mutation` for writes and `Subscription` for server-pushed events. Their names are conventions, but tooling and clients expect them. In a system design, keep the root types as thin entry points that delegate to domain services, and treat them as the public surface of each domain rather than as a place for business logic.

```graphql
type Query {
  product(id: ID!): Product
  searchProducts(
    filter: ProductFilter
    first: Int
    after: String
  ): ProductConnection!
}

type Mutation {
  addToCart(input: AddToCartInput!): AddToCartPayload!
}

type Subscription {
  orderStatusChanged(orderId: ID!): Order!
}
```

## 3: How does a GraphQL server execute a request?

The server parses the query text into an AST, validates it against the schema, coerces the variables, and then executes the selection set. Execution walks the fields, calls a resolver for each one, and assembles the result object. Resolvers for sibling fields run concurrently, and nested fields run once their parent has a value. Because execution follows the query shape, the server only does work for fields the client asked for.

## 4: What is the difference between schema-first and code-first development?

Schema-first means you write the SDL by hand and then bind resolvers to it. Code-first means you build the schema from classes, decorators or builder functions in your language and generate the SDL from them. Schema-first gives a readable contract that product and frontend teams can review before any code exists, which suits a system design discussion. Code-first keeps types and implementation in one place and reduces drift, which suits a team that already lives in one language.

## 5: How do you design a schema around a product domain instead of around database tables?

Start from the questions the clients ask, such as "show a product with its price in my currency and its stock in my warehouse", and model the nouns and relationships those questions use. A table-shaped schema exposes join tables and foreign key names, which leaks storage decisions to every client. Name types after business concepts (`Product`, `Variant`, `Order`), hide internal ids behind stable global ids, and put computed or cross-domain fields where the domain owns the data.

## 6: How do you model relationships between object types?

A relationship is a field that returns another object type, such as `Order.customer: Customer` or `Product.reviews: ReviewConnection!`. Use a plain field when the list is small and bounded, and use a connection when the list can grow. Avoid returning raw foreign key ids for relationships, because that pushes an extra round trip onto every client and makes the graph less useful.

## 7: What is the difference between a nullable and a non-null field, and why does it matter for design?

A field marked with `!` promises a value, and a nullable field may return `null`. When a non-null field fails, the error bubbles up to the nearest nullable parent, which can null out a large part of the response. Mark fields non-null only when the value is always present in the domain, such as an `id`, and keep fields that depend on other services or may be missing nullable so one failing dependency does not erase the whole object.

## 8: What are input types, and why should mutations use them?

An input type is a named set of fields that can be passed as an argument, and it cannot contain object types or interfaces. Mutations should take one input object, such as `addToCart(input: AddToCartInput!)`, instead of many scalar arguments. This keeps the signature stable when fields are added, makes the input reusable in client code, and gives you one place to attach validation.

```graphql
input AddToCartInput {
  cartId: ID!
  variantId: ID!
  quantity: Int! = 1
}
```

## 9: What are enums, and when do they cause trouble?

Enums list a closed set of values, such as `OrderStatus { PENDING PAID SHIPPED }`. They document the domain well, but they are a breaking change for clients when a new value appears in an output, because old clients built with exhaustive switches may crash or misbehave. Keep enums for values that really are fixed, and prefer a string or a type with a `code` field for lists that business teams often extend.

## 10: When would you use an interface or a union in a feed or search result?

An interface declares fields that several object types share, such as `Node` with an `id`, and a union groups types that have little in common, such as `SearchResult = Product | Article | Brand`. Use a union for heterogeneous search results and mixed feed items, and use an interface when clients need shared fields without knowing the concrete type. Clients select concrete fields with inline fragments such as `... on Product { price }`.

```graphql
union SearchResult = Product | Article | Brand

type Query {
  search(text: String!): [SearchResult!]!
}
```

## 11: What is a resolver, and what does it receive?

A resolver is the function that produces the value of one field. Its standard signature is `(parent, args, context, info)`. `parent` is the value returned by the parent field, `args` are the field arguments after coercion, `context` is per-request state such as the user and loaders, and `info` describes the field and the query selection. Keeping resolvers small and delegating to domain services keeps the GraphQL layer thin.

## 12: What is the request lifecycle at a high level?

Each request goes through parsing, validation, variable coercion, execution and response formatting. Parsing and validation depend only on the query text and the schema, so servers can cache them by operation text. Validation rejects unknown fields, wrong argument types and many other problems before any resolver runs. This is also where depth and complexity rules are normally enforced, which makes it the right place for protection against abusive queries.

## 13: Why do GraphQL APIs usually expose a single HTTP endpoint, and what does that cost?

Clients send every operation to one URL, usually `POST /graphql`, so the path no longer identifies the resource. That simplifies routing and lets one schema serve everything, but it breaks the default HTTP caching that REST gets from URLs and `GET` requests. Caching then has to happen at the application layer, through persisted queries, GET requests for queries, or normalized client caches.

## 14: What does the GraphQL over HTTP specification say about requests and responses?

The specification describes a request as a JSON body with `query`, optional `operationName`, and optional `variables`, sent with `POST` and a JSON content type. A response is a JSON object with a `data` key and an optional `errors` array. The spec also defines `GET` for queries and a status code policy, so clients and gateways can reason about the response without knowing your schema.

## 15: Why should clients use variables instead of putting values into the query string?

Variables keep the query text constant, so the server can cache its parse and validation results and the operation can be persisted or identified by a hash. String interpolation also invites injection bugs, where user input changes the structure of the query. Pass values as variables, and the server validates them against the declared types.

```js
const query = `
  query Product($id: ID!) {
    product(id: $id) { id name price }
  }
`;

const res = await fetch("https://api.example.com/graphql", {
  method: "POST",
  headers: { "content-type": "application/json" },
  body: JSON.stringify({ query, variables: { id: "prod_42" } }),
});
```

## 16: How do partial data and the errors array work in a response?

When a resolver throws, GraphQL records the error with its path in the `errors` array and sets that field to `null`, or bubbles the null upward if the field is non-null. Other fields still return values, so a response can contain both `data` and `errors`. Clients must handle partial success instead of treating any error as a total failure, and the design should decide which fields are allowed to fail independently.

## 17: What are custom scalars, and where do they fit?

Scalars are leaf types. Besides `Int`, `Float`, `String`, `Boolean` and `ID`, you can define custom scalars such as `DateTime`, `Money` or `URL`. Each custom scalar needs a serialize and parse implementation so that values are validated the same way everywhere. Use them for values with a clear format, and document the wire format, such as ISO 8601 for `DateTime`.

```graphql
scalar DateTime

type Order {
  id: ID!
  placedAt: DateTime!
}
```

## 18: What is introspection, and when should it be disabled?

Introspection lets clients ask the schema what types and fields exist. It powers tools like GraphiQL, code generators and linters, so it is valuable during development and for internal APIs. For a public API, you may still expose it on purpose because it doubles as documentation, but many teams turn it off in production for internal or sensitive APIs to reduce what an attacker can learn about hidden fields.

## 19: How does GraphQL compare with REST on over-fetching and under-fetching?

REST tends to over-fetch, because an endpoint returns a fixed payload that the client may only partly use, and to under-fetch, because a screen needs several resources that need several requests. GraphQL lets the client name its fields and nested relationships in one request, which fixes both problems for read-heavy clients. The cost is that the server has to guard against expensive queries and cannot rely on simple URL-based caching.

## 20: What role does the schema play as a contract?

The schema is the typed contract between server and clients. Clients can be generated and validated against it, and the server can reject invalid operations before execution. Treat the schema as a product artifact: it should be reviewed, versioned and checked for breaking changes, because a removed field can break clients that you cannot see.

## 21: What is a field alias, and why do systems use it?

An alias renames a field in the response, which lets a single query fetch the same field with different arguments. For example, `small: avatar(size: 32)` and `large: avatar(size: 256)` return two values under different keys. Aliases are useful in dashboards and comparison views, and they are also a common way to make a query expensive, which is why cost analysis has to count aliased fields.

## 22: What are fragments, and how do they help the client architecture?

A fragment is a reusable selection set tied to a type. Components can declare the fields they need in their own fragment, and a parent query spreads those fragments in. This lets each UI component own its data requirements, which is the basis of the colocated data pattern used by Relay and many Apollo Client setups.

```graphql
fragment ProductCard on Product {
  id
  name
  price {
    amount
    currency
  }
}

query Shop {
  featured {
    ...ProductCard
  }
}
```

## 23: How does the @deprecated directive fit into schema evolution?

`@deprecated(reason: "Use priceV2")` marks a field or enum value as obsolete without removing it. Tools show the warning in editors and in GraphiQL, and usage reports can show who still uses the field. Deprecation is the first step in a removal cycle: announce it, measure usage, notify the clients still using it, and only then remove the field.

```graphql
type Product {
  price: Int @deprecated(reason: "Use priceV2, which includes currency.")
  priceV2: Money!
}
```

## 24: What do the @skip and @include directives do?

They are built-in directives that conditionally include a field based on a boolean variable. `@include(if: $withReviews)` returns the field only when the variable is true, and `@skip(if: $compact)` does the opposite. They let one operation serve several views, though a simpler design is often to write separate fragments and let the client choose which to spread.

## 25: How should mutations be designed for safe retries?

GraphQL mutations are ordinary HTTP `POST` requests, so a network retry can run the write twice. Design mutations that accept a client-generated idempotency key, or that are naturally idempotent, such as "set quantity to 3" instead of "add 1". Mutations on one request run one after another in the order written, but that order does not protect against retries from the client.

## 26: How does a subscription work at the transport level?

A subscription is a long-lived operation. The client opens a connection, usually a WebSocket with the `graphql-transport-ws` subprotocol implemented by the `graphql-ws` package, or Server-Sent Events, and the server sends a `next` message each time the event fires. The server needs a pub/sub source to know when an event happened, so subscriptions are as much a messaging design as a GraphQL feature.

## 27: What is an execution context, and why does it matter?

The execution context is the set of request-scoped data the engine carries while it runs one operation, such as variables, the schema, the root value and the errors collected so far. Your server library wraps this with your own per-request context. Anything that must not leak between requests, such as the current user or a DataLoader instance, belongs in the per-request context, not in module-level variables.

## 28: What belongs in the context object?

The context usually holds the authenticated user or session, a request id for tracing, the database or service clients scoped to the request, and per-request DataLoader instances. Keep it free of expensive objects that are created for the whole process. Build it once per HTTP request so that authorization data and caches never cross tenants.

```js
import { ApolloServer } from "@apollo/server";
import { startStandaloneServer } from "@apollo/server/standalone";
import DataLoader from "dataloader";

const server = new ApolloServer({ typeDefs, resolvers });

await startStandaloneServer(server, {
  context: async ({ req }) => ({
    user: await verifyToken(req.headers.authorization),
    loaders: { user: new DataLoader(loadUsersByIds) },
  }),
});
```

## 29: Where does GraphQL fit in a microservice architecture?

GraphQL is most often placed in front of services as an API layer, either as a single gateway or as a Backend-for-Frontend per client type. The layer owns the client-facing schema and calls internal services with REST, gRPC or messaging. It should not become a place where business rules live, because that makes the gateway a bottleneck that every team has to change.

## 30: How do GraphQL and gRPC differ?

GraphQL is designed for flexible reads by clients over HTTP and uses a JSON response shaped by the query. gRPC uses Protocol Buffers over HTTP/2, has generated strongly typed stubs, supports streaming in four modes, and is a better fit for internal service-to-service calls where performance and fixed contracts matter. Many systems use gRPC between services and GraphQL at the edge.

## 31: Why does a list field need pagination?

A list with no limit can grow to millions of rows, which makes the response slow, memory heavy and expensive to compute. Pagination lets the client ask for a page at a time and continue from where it stopped. Designing it into the schema from the start is much cheaper than adding it later, because changing a plain list to a paginated one is a breaking change.

## 32: What is the difference between offset-based and cursor-based pagination?

Offset pagination takes `limit` and `offset` arguments. It is simple, but it skips or repeats items when rows are inserted or deleted between pages, and deep offsets get slower in SQL. Cursor pagination takes an opaque position marker, so each page continues after a known item. Cursor pagination is the better default for feeds and any list that changes often.

## 33: What is the Relay connection specification?

The Relay connection specification is a common pattern for cursor pagination. A connection type has `edges`, each with a `cursor` and a `node`, and a `pageInfo` object with `hasNextPage`, `hasPreviousPage`, `startCursor` and `endCursor`. It is a convention, not a GraphQL built-in, but many clients and tools assume it, so following it reduces friction.

```graphql
type ProductConnection {
  edges: [ProductEdge!]!
  pageInfo: PageInfo!
  totalCount: Int
}

type ProductEdge {
  cursor: String!
  node: Product!
}

type PageInfo {
  hasNextPage: Boolean!
  hasPreviousPage: Boolean!
  startCursor: String
  endCursor: String
}
```

## 34: What is a persisted query?

A persisted query is an operation stored on the server under an id, usually a SHA-256 hash of the query text. The client sends only the id and the variables, which shrinks request size, enables GET-based caching, and lets the server reject any operation that was not registered. Automatic persisted queries (APQ) register operations on first use, while stored operations are generated at build time and deployed with the server.

## 35: How do file uploads work in GraphQL?

The GraphQL spec does not define uploads, so most servers use the GraphQL multipart request specification. The client sends a `multipart/form-data` request where the operation refers to a file variable, and the server streams the file to storage. For large files, a better design is often to request a presigned upload URL through a mutation and upload directly to object storage, which keeps the GraphQL tier out of the data path.

## 36: Should GraphiQL or a similar explorer ship to production?

GraphiQL is a browser IDE for exploring a schema and running operations. It is useful for internal tools and for public APIs that want developer adoption, but in production it can be a path for ad hoc expensive queries and it reveals the schema. Many teams disable it or put it behind authentication, and they rely on persisted queries and client-side tooling for normal traffic.

## 37: What is the Node interface and why do systems use it?

The Relay Node interface is an interface with a single `id: ID!` field and a root `node(id: ID!): Node` query. It gives every object a global id that the client can refetch without knowing its type. This is useful for caches, deep links and generic refetch logic, and the id encodes the type name so the server can route the lookup.

## 38: What is the difference between query depth and query complexity?

Depth counts how many levels of nested selections an operation has, such as `user { orders { items { product } } }` at depth four. Complexity is a weighted score that estimates the work an operation will cause, such as the number of list items multiplied by child costs. Depth is simple to enforce, while complexity catches wide queries and list multiplication that depth alone misses.

## 39: How does a GraphQL server library differ from a GraphQL client?

A server library, such as Apollo Server or graphql-yoga, implements parsing, validation, execution and HTTP handling on top of the `graphql` reference implementation for JavaScript. A client library, such as Apollo Client, urql or Relay, sends operations, parses responses, manages a cache and exposes hooks to components. The schema is the shared contract between them.

## 40: How do GraphQL APIs handle versioning?

The common approach is to avoid versions entirely. You add fields and types, which is non-breaking, deprecate fields that should go, and remove them after usage drops to zero. A new major version is only used when the change is too large to evolve in place, and it usually means a separate endpoint or a new schema that runs beside the old one.

## 41: What is a batched HTTP request?

A batched request sends several operations in one HTTP body, usually as a JSON array, and receives an array of results. It reduces round trips for clients that fire many small operations at once. Batching can also bypass per-request rate limits and make a single request expensive, so most teams limit the batch size and count each operation separately.

## 42: What is the typename field, and why do clients ask for it?

Every object in a GraphQL response can be asked for its concrete type name with the built-in `__typename` field. Clients use it to tell apart members of a union or interface and to normalize data in a client cache. It is cheap and resolves without a resolver, so most client libraries add it automatically.

## 43: How do authentication and authorization apply to a GraphQL request?

Authentication identifies the caller, usually by verifying a token once when building the context. Authorization decides what the caller may read or change, and in GraphQL that usually happens per field or per object inside resolvers or in directives. Keep the HTTP endpoint open enough for the schema to exist, and enforce access in the resolver layer where each field can be checked.

## 44: Why does GET support for queries matter?

A query sent as a `GET` request with the operation in the query string can be cached by browsers, CDNs and reverse proxies that key on the URL. Mutations must still use `POST`, because caches and browsers may replay `GET` requests. Using GET with persisted queries is the usual way to get edge caching for public, non-personalized reads.

## 45: What does the default resolver do?

When a field has no resolver, the engine reads the property with the same name from the parent value, such as `parent.name` for a `name` field. This is why simple objects from a database need no resolver code. The default is a convenience, and it also means that anything present on the parent object, including fields you did not mean to expose, can be reached if the schema lists it.

## 46: Why should operations have names?

A named operation, such as `query ProductPage($id: ID!)`, shows up in logs, traces, metrics and error reports. Anonymous operations are hard to group, so the same slow page can look like many unrelated requests. Name every operation, and use the name as a dimension in dashboards and rate limits.

## 47: Are mutations in a single request run in order?

Yes. The spec says that when a document contains several root mutation fields, they run serially in the order written, while query fields may run in parallel. This makes it possible to chain writes in one request, but it also means a failure in the middle leaves earlier writes committed unless your resolvers use transactions. Serial order is about execution, not about atomicity.

## 48: What is the main cost of GraphQL in a team's system design?

The main costs are the server-side work that GraphQL makes possible, such as unbounded queries, N+1 database access, caching that is harder to do at the HTTP layer, and a larger surface for authorization bugs. Teams also pay in tooling, since they need schema checks, operation tracking and persisted queries to run it safely. These costs are manageable, but they should be counted before choosing the technology.

## 49: What is the difference between a mutation's return value and a query's?

A mutation returns the data the client needs to update its view, usually the changed object, so the client does not have to query again. Good mutation payloads also include a list of user errors. Query fields are read-only and should never have side effects, because clients, caches and retries assume that reads are safe to repeat.

## 50: When is GraphQL a poor fit for a system?

GraphQL is a poor fit for simple CRUD APIs with a few clients, for file-heavy workloads, for streaming bulk data, and for internal service-to-service calls where a fixed RPC contract is enough. It is also a poor choice when a team cannot invest in query limits, schema governance and observability. In those cases REST or gRPC with clear endpoints is simpler and cheaper to operate.

# Moderate Questions (51-100)

## 51: How should a mutation payload be designed?

A good payload returns the changed object so the client can update its cache, plus a field for user-facing errors that the client can show next to the form. Business rule failures, such as "coupon expired", belong in that payload, while unexpected failures should go to the top-level `errors` array. This keeps the expected outcomes typed and visible in the schema.

```graphql
type ApplyCouponPayload {
  cart: Cart
  userErrors: [UserError!]!
}

type UserError {
  field: [String!]
  message: String!
}
```

## 52: What are the trade-offs between union result types and the errors array?

Union result types, such as `union CheckoutResult = Order | PaymentDeclined | OutOfStock`, make every expected outcome explicit in the schema, so clients must handle each one. The errors array is untyped, so clients usually match on message text or an `extensions.code`. Use unions for outcomes that the business expects and must branch on, and use the errors array for infrastructure or validation failures that the client mostly reports.

## 53: What is the N+1 problem in GraphQL resolvers?

It happens when a list resolver returns N parents and each child resolver then runs its own query, which means one query for the list plus N queries for the children. A query for 100 orders with their customers can issue 101 database calls. The problem comes from the resolver model, not the query language, because each field is resolved independently without knowing about its siblings.

## 54: How does DataLoader fix N+1?

DataLoader collects all the keys that are requested during one tick of the event loop, calls a batch function once with the array of keys, and then resolves each individual `load` call with its own value. It also caches results per instance, so repeated loads of the same key return the same promise. The result is one query per relationship per level instead of one per parent.

```js
import DataLoader from "dataloader";

const customerLoader = new DataLoader(async (ids) => {
  const rows = await db.customers.findMany({ where: { id: { in: ids } } });
  const byId = new Map(rows.map((r) => [r.id, r]));
  return ids.map((id) => byId.get(id) ?? new Error(`No customer ${id}`));
});

const resolvers = {
  Order: {
    customer: (order, _args, ctx) =>
      ctx.loaders.customer.load(order.customerId),
  },
};
```

## 55: Why should DataLoader instances be created per request?

A DataLoader caches results for the life of the instance. If you share one across requests, a user can read values cached from another request, and stale data stays around until the process restarts. Creating loaders in the context function gives each request a fresh cache and keeps authorization decisions from leaking between users.

## 56: What rules does a DataLoader batch function have to follow?

The batch function must return an array of the same length as the keys, in the same order, and it must not return a value for a key that was not requested. Return an `Error` instance for a key that failed so only that key rejects instead of the whole batch. If the lengths differ, DataLoader rejects every key in the batch, which is a common source of confusing bugs.

## 57: What can go wrong when DataLoader caching meets mutations?

A mutation can change data that a loader already cached earlier in the same request. A later read in that request may then return the old value. Clear the affected keys with `loader.clear(key)` or `loader.clearAll()` after a write, or create a fresh loader for the next step of a multi-step operation.

## 58: How do you implement a cursor-based connection in a resolver?

The resolver receives `first`, `after`, `last` and `before`, decodes the cursor into a position, and asks the data source for `first + 1` rows after that position. The extra row tells you whether another page exists. It then builds the edges with encoded cursors and fills `pageInfo`.

```js
const Query = {
  products: async (_root, { first = 20, after }, { db }) => {
    const afterId = after ? decodeCursor(after) : null;
    const rows = await db.products.findMany({
      where: afterId ? { id: { gt: afterId } } : undefined,
      orderBy: { id: "asc" },
      take: first + 1,
    });
    const hasNextPage = rows.length > first;
    const page = rows.slice(0, first);
    return {
      edges: page.map((p) => ({ cursor: encodeCursor(p.id), node: p })),
      pageInfo: {
        hasNextPage,
        hasPreviousPage: afterId !== null,
        startCursor: page[0] ? encodeCursor(page[0].id) : null,
        endCursor: page.at(-1) ? encodeCursor(page.at(-1).id) : null,
      },
    };
  },
};

const encodeCursor = (id) => Buffer.from(`product:${id}`).toString("base64url");
const decodeCursor = (c) =>
  Buffer.from(c, "base64url").toString().split(":")[1];
```

## 59: How should cursors be encoded and validated?

Treat cursors as opaque strings that the client never parses or builds. Encode the sort key, not the row offset, and include enough to make the sort stable, such as the timestamp plus the id. Validate the decoded value and return a clear error for a malformed cursor, so a tampered cursor cannot trigger a full table scan.

## 60: Why is keyset pagination better than offset in SQL for connections?

Keyset pagination filters with `WHERE (created_at, id) < (?, ?)` and reads an index, so each page costs roughly the same no matter how deep it is. An offset query has to read and discard all the skipped rows. Keyset also stays stable when rows are inserted before the cursor, which matters for feeds and logs.

## 61: How do you keep a feed stable when new items keep arriving?

Sort by a monotonic key, such as a server-assigned timestamp and id, and paginate backwards or forwards from a cursor rather than from the top of the list. New items inserted at the top then do not shift the pages the client already has. Clients that want fresh items should query the newest page again and merge by id, instead of re-reading everything.

## 62: How do REST and GraphQL compare for a public API?

REST is easier to cache, easier to rate limit by endpoint, understood by almost every tool, and easier for third parties to adopt without a schema. GraphQL gives clients flexibility and a typed schema, which helps when many client types need different shapes. For a small public API with stable resources, REST is often the better choice, and GraphQL pays off when the client shape changes often.

## 63: When would you pick gRPC over GraphQL for internal traffic?

Choose gRPC for service-to-service calls that need low latency, strongly typed generated clients, streaming between services, or backpressure. GraphQL fits the edge, where clients need flexible reads. Mixing them is common: the GraphQL layer calls gRPC services for data and returns the shapes that the UI needs.

## 64: How does the Backend-for-Frontend pattern work with GraphQL?

A BFF is a thin API owned by one client team, such as the web app or the mobile app, that exposes a schema tuned for that client. It can aggregate data from several services and handle client-specific concerns like caching and feature flags. The trade-off is duplicated logic across BFFs, which is why many teams share a common domain layer under them.

## 65: What is Apollo Federation 2, and what problem does it solve?

Apollo Federation lets several teams own parts of one graph. Each team runs a subgraph, which is a GraphQL service with its own schema and types, and a router combines them into one supergraph that clients query. It solves the problem of a single monolithic schema owned by one team, while keeping one public API for clients.

## 66: What are subgraphs, the supergraph, and the router?

A subgraph is one team's service with its schema, written with federation directives. The supergraph is the composed schema that combines all subgraphs, produced by a composition step during build or in CI. The router, such as the Apollo Router, is the runtime that receives client operations, plans how to split them across subgraphs, calls them and merges the responses.

## 67: What does the @key directive do in federation?

`@key` marks a type as an entity, meaning it can be referenced and extended from other subgraphs using the given fields as its identity. A `Product` owned by the catalog subgraph can be extended by the reviews subgraph with its own `reviews` field. The router uses the key to fetch the entity from the owning subgraph when another subgraph needs it.

```graphql
# Catalog subgraph
type Product @key(fields: "id") {
  id: ID!
  name: String!
}

# Reviews subgraph
type Product @key(fields: "id") {
  id: ID!
  reviews: [Review!]!
}
```

## 68: What is __resolveReference in federation?

`__resolveReference` is the entity resolver that a subgraph implements so that other subgraphs can ask for an entity by its key. The router sends a representation such as `{ __typename: "Product", id: "42" }`, and the subgraph loads and returns the object. In Apollo Server this is a resolver on the entity type, and it should use a DataLoader so that many representations are loaded in one batch.

```js
const resolvers = {
  Product: {
    __resolveReference(ref, ctx) {
      return ctx.loaders.product.load(ref.id);
    },
  },
};
```

## 69: How do Apollo Federation, schema stitching and GraphQL Mesh differ?

Schema stitching merges several schemas inside one gateway process by writing glue code, which gets fragile as schemas grow. Federation keeps the ownership in each subgraph and uses declared keys and directives, so composition is checked at build time. GraphQL Mesh is a different tool: it generates a GraphQL schema from existing REST, gRPC, OpenAPI or database sources, which is useful when you cannot change the source services.

## 70: When is GraphQL Mesh a good choice?

Mesh fits when you want a GraphQL layer over services you do not own, such as a legacy REST API or a set of OpenAPI specs, without rewriting them. It generates a schema and resolvers from the source descriptions, and it can add caching and transforms. For a graph owned by your own teams, federation gives stronger ownership and tooling, so Mesh is usually an adapter at the edge of the system.

## 71: What do GraphQL Hive and similar schema registries provide?

GraphQL Hive is an open-source schema registry and observability tool. It stores schema versions, runs checks in CI for breaking changes and composition errors, and collects operation usage so you can see which clients use which fields. The usage data is what makes deprecation decisions safe, because you can see whether a removed field is still requested.

## 72: What is the role of the router compared with a plain gateway?

A plain gateway usually proxies requests to a few backends with routing rules and some middleware. A federation router reads a composed supergraph, plans each operation across subgraphs, runs entity fetches in parallel and batches them, and handles the merge. It is a query planner and executor, so it can offer features like one place for auth, tracing and caching across all subgraphs.

## 73: How do you check for breaking schema changes in CI?

Run a check on every pull request that compares the proposed schema with the schema currently in production or with the latest registered version. Removing or renaming a field, changing a type to an incompatible one, or making an input field required are breaking. Tools like Hive, Apollo's schema checks in GraphOS, and the `graphql-inspector` package can report these, and the check should fail the build with a clear list of changes.

## 74: How do you split ownership of a supergraph across teams?

Each team owns one or more subgraphs and the types it defines, with entities shared through keys. Shared value types should be defined by one owner and marked as shared only where they must be identical everywhere. Give each team a review path for changes to the shared parts of the schema, and keep the composition check in CI so no team can break the supergraph.

## 75: What does the @shareable directive do, and when do you need it?

Federation 2 requires a field that is defined in more than one subgraph to be marked `@shareable`, which tells composition that the duplicate definitions resolve to the same value. You need it for value types, such as an `Address` type that two subgraphs both return. Without it, composition fails, which is intentional because two teams defining the same field with different logic is a design mistake.

```graphql
type Address @shareable {
  street: String!
  city: String!
}
```

## 76: What do @requires and @provides do in federation?

`@requires` tells the router that a subgraph needs some fields from another subgraph before it can resolve one of its own fields, such as a shipping cost that depends on a product weight owned elsewhere. `@provides` tells the router that a subgraph can return certain nested fields directly when it is reached through a particular field, which avoids an extra entity fetch. Both reduce round trips, but each one couples subgraphs, so use them sparingly and check the query plans.

```graphql
type Product @key(fields: "id") {
  id: ID!
  weightGrams: Int @external
  shippingEstimate: Money! @requires(fields: "weightGrams")
}
```

## 77: What is the difference between persisted queries and stored operations?

Automatic persisted queries (APQ) let the client send a hash first, and the server looks it up in a cache. If the server misses, the client sends the full text once and the server stores it. Stored operations are a build-time list of approved operations that is deployed with the server, so only known operations ever run. Stored operations are stricter and safer, while APQ is simpler to adopt.

## 78: How does CDN caching work with GraphQL?

CDNs cache by URL and method, so a persisted query sent as a `GET` with its hash and variables in the query string becomes a cacheable URL. The response needs `Cache-Control` headers from the server, and those headers should be computed from the least cacheable field in the response. Personalized responses must be marked private or not cached at all, or one user's data can be served to another.

## 79: What is a normalized client cache?

A normalized cache stores each entity once, keyed by type and id, such as `Product:42`, and keeps query results as references to those entries. When a mutation returns a product, every screen that shows it updates. Apollo Client's `InMemoryCache` normalizes objects that have `__typename` and `id` by default, and `typePolicies` lets you set custom keys or merge functions for paginated fields.

```js
import { InMemoryCache } from "@apollo/client";

const cache = new InMemoryCache({
  typePolicies: {
    Query: {
      fields: {
        products: {
          keyArgs: ["filter"],
          merge(existing = { edges: [] }, incoming) {
            return {
              ...incoming,
              edges: [...existing.edges, ...incoming.edges],
            };
          },
        },
      },
    },
  },
});
```

## 80: How do cache hints work on the server?

Cache hints tell the server how long a field or type may be cached. In Apollo Server you add a `@cacheControl(maxAge: 60)` directive to a field or type, and the server computes the overall `Cache-Control` header from the hints of every field in the response. The overall value is the minimum of the parts, so one private field makes the whole response private.

## 81: How do you cache resolver results in Redis?

Cache at the service layer with a key that includes every argument that changes the result, such as `products:v2:category=shoes:locale=de:first=20:after=abc`. Store the value with a TTL and a version prefix so you can invalidate a whole family at once. Cache the domain data, not the authorized view, unless the key also includes the caller's permission scope.

## 82: How do you invalidate cached GraphQL responses?

Invalidate on write, by publishing an event when the source data changes and deleting the keys or bumping the version for the affected entities. Prefer tag-based or entity-based invalidation over trying to predict every query string that might contain an entity. Accept short TTLs for data that is hard to invalidate, such as aggregate counts, and state that staleness in the API docs.

## 83: How is query cost analysis done?

The server assigns a cost to each field, usually 1 for scalars and a higher value for expensive resolvers, and multiplies child costs by list sizes from the arguments, such as `first: 50`. It sums the total before execution and rejects operations over a budget. Costs can come from schema directives, such as `@cost`, or from a validation rule in a library like `graphql-query-complexity`.

## 84: How do you limit query depth with a validation rule?

Add a validation rule that walks the operation's selection sets and rejects any path deeper than a limit, such as 10. The rule runs during validation, so the server stops before executing anything. The `graphql-depth-limit` package provides this, and you pass it in the `validationRules` option of your server, or add it through a plugin.

```js
import depthLimit from "graphql-depth-limit";

const server = new ApolloServer({
  typeDefs,
  resolvers,
  validationRules: [depthLimit(10)],
});
```

## 85: How do you rate limit by query cost instead of by request count?

Compute the cost during validation or just before execution, then subtract it from the caller's budget in a shared store such as Redis, using a token bucket or a sliding window. One expensive query should consume many tokens and a simple query only one. Return the remaining budget in headers or extensions so clients can back off, and apply a separate limit to batches and aliases.

## 86: How can aliases and field duplication be abused, and how do you limit it?

An attacker can repeat the same expensive field hundreds of times with different aliases, such as `a1: search(q: "x") a2: search(q: "x")`, and the server runs each one. Depth limits do not catch this, because the nesting is shallow. Count aliased fields in the cost model, cap the number of root fields per operation, and deduplicate or limit expensive field arguments.

## 87: How do you implement authentication and authorization in resolvers?

Verify the token once in the context builder and attach the user to the context. In each resolver that exposes protected data, check the user's permission against the object before returning it, usually through a helper such as `requireRole(ctx, 'admin')` or a policy function that takes the user and the record. Keep the rule next to the data so it cannot be skipped by a new query path.

```js
const resolvers = {
  Query: {
    order: async (_root, { id }, ctx) => {
      const order = await ctx.services.orders.findById(id);
      if (!order) return null;
      if (
        order.customerId !== ctx.user?.id &&
        !ctx.user?.roles.includes("support")
      ) {
        return null;
      }
      return order;
    },
  },
};
```

## 88: How do you do field-level authorization without leaking data through errors?

Return the same response for "not found" and "not allowed" when revealing the difference would leak existence, such as returning `null` for another user's order. Do not put internal details, record counts or field names in error messages. Put the check in the resolver for the field, and use a generic error code like `FORBIDDEN` for fields the client may ask for but not see.

## 89: What is the difference between authenticating at the gateway and authorizing in subgraphs?

The gateway can verify tokens and reject unauthenticated requests early, and it can forward verified claims as headers. Authorization needs domain knowledge, such as "is this user a member of this order's team", so it belongs in the subgraph that owns the data. Trust the forwarded claims only over an internal network with mutual TLS or signed headers, so a client cannot forge them.

## 90: How do you propagate auth context from the router to the subgraphs?

Have the router verify the token and forward a small set of claims, such as user id, tenant and scopes, as headers or as a signed token to each subgraph. Subgraphs read those headers into their context. Strip any incoming headers with the same names at the edge so a client cannot inject them, and never forward the raw client token unless the subgraph needs to call other services as the user.

## 91: How should errors be classified in a resolver?

Use `extensions.code` to classify errors, for example `UNAUTHENTICATED`, `FORBIDDEN`, `NOT_FOUND`, `BAD_USER_INPUT` or `INTERNAL_SERVER_ERROR`. Throw a `GraphQLError` with that code for expected failures, so clients can branch on the code and not on the message. Let unexpected exceptions surface as internal errors with the details hidden from clients.

```js
import { GraphQLError } from "graphql";

throw new GraphQLError("Coupon has expired", {
  extensions: { code: "BAD_USER_INPUT", field: "code" },
});
```

## 92: How do you add logging and tracing to a GraphQL service?

Attach a request id and the operation name to every log line, and create one span per request and one per resolver or data call using OpenTelemetry. Record the operation name, variables' shape without secrets, error codes and duration as metrics. Many server libraries have plugins or hooks for this, and the traces show the N+1 pattern clearly when child spans repeat.

## 93: Why does naming operations help observability?

Named operations let you group metrics and traces by business action, such as `ProductPage` or `CheckoutSubmit`, and set latency targets and rate limits per operation. Without names, every request appears as anonymous and the dashboard cannot say which screen is slow. Enforce names in linting or a validation rule in production.

## 94: How do you debug a slow GraphQL query?

Start with the trace for one slow request and find the resolver spans with the largest durations or the most repeated child calls. A repeated child query usually means N+1, and a long single span usually means a slow data call or a missing index. Then check the query's cost and the list sizes, since a query that asks for 100 items at three levels may be the real problem.

## 95: What is a safe pattern for schema evolution?

Only make additive changes in place, such as adding fields, optional arguments and new types. To change a field, add a new one with a better name, deprecate the old one with a reason, measure usage, and remove it once clients stop asking for it. Avoid changing a field's type or making an input field required, since those break existing clients.

## 96: How do usage metrics help decide when to remove a deprecated field?

Usage data shows which clients request the deprecated field and how often, which lets you contact those teams with specific evidence. Removing a field with zero recent use is safe, while removing a field with active use breaks someone. Keep the deprecation window long enough to cover slow release cycles, especially for mobile clients that run old app versions.

## 97: How do you test resolvers and schemas?

Test resolvers as functions by passing in a fake context with stubbed services, which is fast and focused on logic. Test the schema and the full stack with an integration test that runs the real server and sends operations, using a test database. Add a snapshot or contract test for the SDL, so any change to the public schema shows up in review.

## 98: How do you handle timeouts for resolvers and upstream calls?

Give every upstream call its own timeout and pass an `AbortSignal` from the request into the calls, so work stops when the client disconnects or the request budget runs out. Set a total budget for the operation and fail the field, not the whole response, when one dependency is slow. Make the timeouts shorter than the router or gateway timeout, so the failure is reported as a GraphQL error and not as a gateway error.

## 99: How do you update the client cache after a mutation?

Return the changed entity from the mutation so the normalized cache updates automatically. For list changes, such as adding an item to a list, either refetch the list or use the `update` callback to write the new edge into the cache. For optimistic UI, pass an `optimisticResponse` that has the same shape as the real payload, and let the cache roll back if the mutation fails.

## 100: What are @defer and @stream, and when do you use them?

`@defer` lets the server send part of a response first and the rest later, such as a product page that renders its price immediately and loads reviews in a second chunk. `@stream` does the same for list items. Both are part of the incremental delivery work in the GraphQL spec, so check which servers and clients support them before you design around them. They help latency for slow fields, but they add complexity for clients and caches.

```graphql
query ProductPage($id: ID!) {
  product(id: $id) {
    id
    name
    price {
      amount
      currency
    }
    ... @defer(label: "reviews") {
      reviews(first: 5) {
        edges {
          node {
            id
            rating
          }
        }
      }
    }
  }
}
```

# Advanced Questions (101-150)

## 101: How does the execution engine run fields concurrently?

The reference engine resolves the fields of one selection set in parallel, which in JavaScript means it starts every resolver and awaits the promises it gets back. Object fields under one parent are independent, so a slow sibling does not block a fast one. The response is still assembled in the order of the query, and an error in one branch only affects that branch, which is why partial responses are possible.

## 102: Why is validation cheaper than execution, and what does that mean for defense?

Validation runs on the AST and the schema and never calls a resolver, so it costs CPU in proportion to the query size, not to the data. That makes it the right place for cheap, strict checks such as depth, alias count and cost estimates, which can reject abusive operations before any database call. Execution cost depends on the data, so execution-time limits such as timeouts and per-field budgets are still needed.

## 103: How does a server handle a document with several operations?

A document can contain several named operations, and the request's `operationName` picks which one runs. If the document has several operations and no `operationName`, the server rejects the request. Each operation is validated as part of the whole document, so an invalid operation fails the request even when it is not the one selected.

## 104: What are the trade-offs of HTTP batching versus one operation per request?

Batching reduces HTTP overhead and lets a server share work across operations, such as one DataLoader batch. On the other hand, one slow operation holds up the whole batch response, a single failed transport request loses every operation, and per-request rate limits can be bypassed unless each operation is counted. Most systems allow batching with a small maximum size and per-operation limits.

## 105: How does a federation query planner split an operation?

The router builds a plan from the supergraph, which says which subgraph owns each field and where entities can be fetched. It produces a tree of fetch steps: root fields go to their owning subgraphs in parallel, and fields that another subgraph owns are fetched by entity representations after their parent is known. The plan is cached per operation, so the cost is paid once for each persisted query.

## 106: How do you avoid waterfalls in federated queries?

A waterfall happens when the planner must wait for one subgraph before it can call the next, for example product, then inventory, then price. Reduce the depth of cross-subgraph dependencies by putting commonly queried fields on the entity's owner, and use `@provides` where the extra fetch is avoidable. Check the query plans for common operations, since a plan that looks fine for one field may chain five fetches for a full page.

## 107: How do you design entity resolution at scale?

Every subgraph should implement its entity resolver with batching, so ten thousand representations become a few batched database calls. Keep keys small and stable, such as a single id, and avoid composite keys that include mutable fields. Cache hot entities at the router or in a shared cache, and monitor the number of representations per request, since a planner that fans out to a large list can overload a subgraph.

## 108: What are the failure modes of federation?

If one subgraph is down, the router can return partial data for the fields that resolved and an error for the rest, if the affected fields are nullable. A slow subgraph increases latency for every operation that touches it, which can exhaust router connections. Protect against this with timeouts per subgraph, circuit breakers, and fields that are nullable where the dependency is not essential.

## 109: How do you scale subscriptions across many server instances?

A subscription connection is held by one instance, but the event that triggers it can be published on any instance. Use a shared pub/sub bus, such as Redis pub/sub, Kafka or a managed service, and have each instance subscribe to the topics its connected clients need. Each subscriber then filters the event by the client's arguments, so the bus carries events, not per-client streams.

## 110: How do you authenticate a WebSocket subscription?

Browsers cannot set headers on a WebSocket handshake, so send the token in the `connectionParams` of the `graphql-ws` client and verify it in the server's `onConnect` hook. Store the user on the connection context, and check authorization on each subscription's resolver, since a valid connection does not mean access to every topic. Reject the connection when the token is invalid, and set a maximum connection lifetime so revoked tokens do not stay valid for a day.

```js
import { useServer } from "graphql-ws/use/ws";
import { WebSocketServer } from "ws";

const wss = new WebSocketServer({ port: 4001 });

useServer(
  {
    schema,
    onConnect: async (ctx) => {
      const user = await verifyToken(ctx.connectionParams?.token);
      if (!user) return false;
      ctx.user = user;
      return true;
    },
  },
  wss,
);
```

## 111: What are the cost and backpressure concerns with subscriptions?

Each open subscription holds memory, a socket and often a database or pub/sub listener, so a few hundred thousand clients need careful capacity planning. A slow client can fill its send buffer, so the server must drop or disconnect it rather than queue unboundedly. Limit the number of subscriptions per user, and throttle high-frequency events by sampling or coalescing updates.

## 112: How do you choose between subscriptions, polling and Server-Sent Events for a live feed?

Polling is the simplest and works through any proxy, but it wastes requests when nothing changes and adds latency equal to the interval. Server-Sent Events are one-way and work over plain HTTP, which suits a feed where the server pushes updates. WebSocket subscriptions suit bidirectional or per-operation live queries. Pick the simplest option that meets the latency target, and measure the number of open connections it creates.

## 113: How would you design a gateway for hundreds of backend services?

Split the graph by domain, with each team owning subgraphs and entities that match its business area. Put the router behind a load balancer that scales horizontally, and keep the router stateless apart from its cached query plans. Use a schema registry and composition checks in CI to block breaking changes, and publish the supergraph to all routers through a managed control plane. Give each team an operational runbook for its subgraph, since most incidents will sit in one subgraph.

## 114: How do you run GraphQL in several regions?

Run the router in each region close to its users, and route each request to the nearest healthy region. Subgraphs that own data need a clear home region or a replicated store with defined consistency, because a subgraph in one region called from another adds latency to every entity fetch. Cache public reads at the edge and keep writes in the owning region, and test failover of each subgraph separately.

## 115: What layers protect against a denial-of-service through expensive queries?

Combine several limits: a maximum request body size, a depth limit, a cost limit with per-user budgets, alias and root field limits, a timeout on the whole operation, and a persisted-query mode that rejects unknown operations. Each layer catches a different attack, and cost alone does not stop a cheap-looking query that triggers a slow resolver. Monitor the rejections as a signal for abuse.

## 116: How do you turn off introspection and field suggestions in production?

Disable introspection through the server option, for example `introspection: false` in Apollo Server 4, or with a validation rule such as `NoSchemaIntrospectionCustomRule` from the `graphql` package. Field suggestions, such as "Did you mean customerName?", reveal schema names even when introspection is off, so disable them as well when the schema is sensitive. Remember that hiding the schema is defense in depth, not authorization, because a known field name can still be guessed from client code.

## 117: What are the main security risks specific to GraphQL?

Common risks include broken object-level authorization, where a client changes an id to read another user's object, expensive queries that cause denial of service, and batching or aliases that bypass per-request rate limits. Verbose errors can leak stack traces and internal ids, and an introspection-enabled schema shows hidden fields. Each risk needs a control in the resolver, the validation step or the gateway, and none of them is solved by the transport alone.

## 118: How do you prevent brute force through batched mutations or aliases?

A single request can contain many `login` aliases, so a per-request rate limit counts it as one attempt. Count each mutation field as one attempt in the rate limiter, cap the number of root mutation fields per operation, and apply the limit per account and per IP. Use a separate, stricter limit on authentication mutations, and add lockout or a delay after repeated failures.

## 119: How do you handle nested mutations and N+1 writes?

A nested input can create many child rows, such as an order with 200 lines, and naive resolvers issue one insert per line. Put the write in a service method that takes the whole input and does one batch insert inside a transaction, instead of letting each nested field resolver write on its own. Resolvers should read, while writes flow through a single command that owns the transaction.

## 120: How do you keep a write consistent across several subgraphs?

GraphQL does not provide transactions across services, so use a saga: the mutation starts a workflow, each step calls one service and has a compensating action, and the workflow state is persisted. The mutation can return a pending status and let the client observe progress through a query or a subscription. Design the operation so that a partial failure is visible and repairable, instead of pretending the write is atomic.

## 121: How do idempotency keys work for GraphQL mutations?

The client sends a unique key in an input field, such as `idempotencyKey`, or in a header that the server maps to the mutation. The server stores the key with the result in a table that has a unique constraint, and a retry with the same key returns the stored result instead of repeating the work. Keys should expire after a window, and the server should reject a reused key with different input.

## 122: What causes memory growth in a long-lived GraphQL server?

Common causes are a module-level cache with no size limit, DataLoader instances shared across requests, unbounded per-connection state for subscriptions, and large parsed documents kept in an unbounded persisted query cache. Closures that capture the request context also keep memory alive if they are stored globally. Use size-bounded LRU caches, check heap snapshots under load, and watch the heap metric after each deploy.

## 123: How do you keep Node.js resolvers from blocking the event loop?

A resolver that does CPU-heavy work, such as a large JSON transform, a regex on big strings or a synchronous crypto call, blocks every other request on that process. Move heavy work to a worker thread or a separate service, stream large data instead of building it in memory, and set limits on the input size. Measure event loop lag and alert on it, since a single slow resolver can look like a general outage.

## 124: How do you return large lists without exhausting memory?

Paginate with connections so each response is bounded, and use `@stream` where the client supports incremental delivery. For exports of millions of rows, do not return them through GraphQL at all: create an export job with a mutation and let the client download the file from object storage, or stream a REST endpoint next to the graph. The GraphQL layer should serve interactive reads, not bulk transfer.

## 125: How do you compress GraphQL responses?

Use HTTP compression such as gzip or Brotli at the gateway or CDN, which handles repetitive JSON well. Keep response size down at the source by requesting only the needed fields, using short but stable field names in public APIs where it matters, and avoiding duplicated objects, since the same entity repeated in a list is serialized every time. Measure compressed size per operation before optimizing field names, because compression often removes most of the gain.

## 126: Design a GraphQL schema for an e-commerce product catalog.

Model `Product` as the stable entity with a `Variant` list, because the purchasable unit is the variant with its own sku, price and stock. Price and availability depend on the market and warehouse, so take a `context` input (country, currency, fulfillment region) on the fields that vary, and return `Money` objects. Use a `ProductConnection` for category and search results with a filter input, and keep inventory in its own subgraph that the catalog references by variant id.

```graphql
type Product @key(fields: "id") {
  id: ID!
  title: String!
  variants: [Variant!]!
  price(context: PriceContext!): PriceRange!
}

type Variant @key(fields: "id") {
  id: ID!
  sku: String!
  options: [VariantOption!]!
  availability(warehouseId: ID): Availability!
}
```

Explain where the trade-offs are: the price call fans out to pricing rules, so cache it per market, and availability is a read that goes stale quickly, so return a timestamp with it.

## 127: Design a GraphQL graph for a social feed.

The core types are `User`, `Post`, `Comment` and `Reaction`, with a `Feed` that is a connection of `FeedItem` union members. Serve the home feed through a cursor connection sorted by a fan-out or fan-in timestamp, and use keyset pagination on `(createdAt, id)`. Likes and follower counts are denormalized counters, so expose them as fields that read a counter store instead of counting rows on every request.

```graphql
type Query {
  feed(first: Int = 20, after: String): FeedConnection!
}

type FeedConnection {
  edges: [FeedEdge!]!
  pageInfo: PageInfo!
}

type FeedEdge {
  cursor: String!
  node: FeedItem!
}

union FeedItem = Post | Repost | Announcement
```

The hard parts are the fan-out of writes for popular accounts, privacy checks on each post in the feed, and caching a feed that is different for every user. Make the feed private-cached and assemble the authorized view per request.

## 128: How would you design a search API with facets in GraphQL?

Put the query text and filters in one input object, and return a result type with `hits: ProductConnection!`, `facets: [Facet!]!` and a total count that states whether it is exact or estimated. Facets are a separate field resolved from the search engine's aggregation, so clients that do not need them do not pay for them. Avoid a generic `JSON` scalar for facets, because it removes the typed contract clients depend on.

## 129: How do you handle breaking changes across a supergraph?

Use schema checks in CI for every subgraph change against the composed supergraph and the schemas in production, and block merges that break clients. For a change that must break, introduce a new field or type, migrate clients, then remove the old one using usage data. Where a rename crosses team boundaries, use `@override` to move ownership of a field from one subgraph to another in steps, so both owners can be deployed independently.

## 130: How do you migrate a REST API to GraphQL incrementally?

Use the strangler fig pattern: put a GraphQL gateway in front of the REST API, and expose the first few types by calling the existing endpoints from resolvers. New clients use GraphQL, old clients keep using REST, and each new resource moves its data source to the owning service over time. Measure latency per resolver against the REST baseline, because the extra hop from the gateway adds cost that must be paid for by the flexibility you gain.

## 131: How do you handle schema changes when mobile clients run old app versions?

Assume that old versions will call the API for years. Never remove a field or enum value that an older release uses, even if the web app has moved on, until usage shows that the version has been retired. Make new fields optional with defaults, and keep enum values that older clients might receive as a fallback. Use persisted queries with version tags so you can see which app versions send which operations.

## 132: How do you authorize federated entities across subgraphs?

Each subgraph enforces access to the fields it owns, using the claims the router forwards. For an entity that another subgraph extends, the owning subgraph still decides whether the entity is visible, and the extending subgraph should not return data for an object the user cannot see. Avoid putting the same policy in every subgraph; instead, share a policy library and a common claims format, and test it with contract tests across subgraphs.

## 133: How do you keep DataLoader caches correct inside async code?

A loader is tied to the request, so you must pass the request's loader set through the context rather than a global variable. In Node.js, `AsyncLocalStorage` can carry the request scope into code that does not receive the context, such as a helper deep in a service. Be careful with background work started by a request, since it can outlive the request and keep a loader cache alive, and it must not reuse request-scoped data after the response is sent.

## 134: Why is caching an authorized GraphQL response on a CDN dangerous?

A CDN keyed by URL does not know that the response depends on the user's token, so the first user's private response can be served to the next visitor. Mark every personalized response `private` or `no-store`, use the Vary header only when you understand the consequences, and cache only public operations at the edge. The safe design separates public reads, which are cacheable, from personal reads, which go through the origin.

## 135: How do you measure GraphQL performance against an SLO?

Define SLOs per operation name, such as p95 latency under 400 ms for `ProductPage`, and an error budget that counts only errors the client should not see. Record latency at the router and in each subgraph, plus the rate of partial responses and the rate of rejected operations. Alert on the SLO, and use traces to find the subgraph responsible when the budget burns.

## 136: How do you handle error observability without leaking internals to clients?

Log the full exception, the stack, the operation name and the request id on the server, and return a generic `INTERNAL_SERVER_ERROR` message with the request id to the client. Expected errors, such as validation failures, should be logged at a lower level and not paged on. Mask the messages of unknown errors in production, and keep the detailed ones in traces where engineers can see them.

## 137: How do you make a GraphQL gateway resilient?

Set a timeout for every subgraph call and a total budget for each operation, and limit concurrency per subgraph so one slow service cannot take the whole router. Add a circuit breaker that stops calling a subgraph after repeated failures, and return partial data for nullable fields. Retry only idempotent reads, and cap retries so they do not multiply load during an outage.

## 138: How do you cancel long-running GraphQL operations?

When the client disconnects or the operation's deadline passes, the server should abort the work. Pass an `AbortSignal` through the context into data calls, and check it between steps of a long resolver. Without cancellation, a closed browser tab can leave database queries running for minutes, which wastes capacity during an incident.

## 139: How do you design custom directives for policies?

A custom directive, such as `@auth(requires: ADMIN)` or `@rateLimit(max: 10)`, lets you declare a policy in the schema where it is visible to tools and reviewers. The implementation wraps the field's resolver using schema transformation, such as the helpers in `@graphql-tools/utils`, and checks the policy before calling the original resolver. Keep directives few and simple, because every directive is another behavior that developers must learn to read the schema.

```graphql
directive @auth(requires: Role = USER) on FIELD_DEFINITION

enum Role {
  USER
  ADMIN
}

type Query {
  adminReport: Report @auth(requires: ADMIN)
}
```

## 140: How would you design a multi-tenant GraphQL API?

Put the tenant id in the token, derive it in the context builder, and never accept it as an argument that the client can change. Enforce tenant isolation in the data layer, for example with row-level security or a tenant filter that every query goes through, so a missed check in a resolver still cannot cross tenants. Use the same schema for all tenants, and add per-tenant limits for cost and rate so one tenant cannot starve the others.

## 141: How do you handle time zones, locales and currencies in schema design?

Store and transmit timestamps as UTC `DateTime` values in ISO 8601, and let the client format them for the user's time zone. Return money as an object with an amount and a currency code, never as a float, because floating point rounding breaks totals. Put the locale in the request header or a context argument for translated fields, and say in the schema which fields are localized.

## 142: How do you design filtering and sorting for admin tables?

Create one input type per list with typed filter fields, such as `OrderFilter { status: OrderStatus, placedAfter: DateTime, customerId: ID }`, and a sort enum such as `OrderSort { PLACED_AT_DESC, TOTAL_ASC }`. Map each sort value to an index in the database, and reject combinations that have no index instead of running a full scan. Keep the same cursor rules for every sort, and include the sort key in the cursor.

## 143: What are the risks of exposing internal ids, and how do you design global ids?

Sequential ids reveal how many records exist and make enumeration attacks easy, so authorization must never depend on an id being hard to guess. Use opaque global ids that encode the type and the id, such as a base64 string of `Order:1842`, and resolve them through the `node` query. Do not treat the encoding as security: it hides the layout from casual users, but the resolver must still check access.

## 144: How do you organize a schema with thousands of types?

Split the schema into modules by domain, with each module defining its types and resolvers in its own folder, and merge them at build time. Use the federation boundaries as the first split, so each subgraph has a manageable schema. Watch build time and schema size in CI, and remove unused types, because large schemas slow tooling and make the public API hard to learn.

## 145: How do you avoid N+1 for counts in connections?

A `totalCount` field on a connection runs a count query, and an aggregate field inside a list runs one count per parent. Batch the counts with a DataLoader keyed by parent id, so one grouped query returns counts for all parents. For expensive totals in large tables, return an estimate or make the field optional, and document which one it is.

## 146: How do you debug a p99 latency spike right after a deploy?

Compare the traces of the slow operations before and after the deploy and find the resolver or subgraph whose span duration grew. Check whether a new field was added to a popular operation, since a new nested field can multiply the cost of every request. Roll back if the change is clear, and then review the query plan and cost for the changed operation before redeploying.

## 147: How do you run GraphQL on serverless functions?

Each cold start has to build the schema and the server, so keep the schema small, build it once at module load, and avoid rebuilding it per request. Database connections need pooling through a proxy or a driver built for serverless, because each function instance opens its own pool. Serverless suits low or spiky traffic, but long subscriptions and large fan-out queries fit a long-running service better.

## 148: How would you design a GraphQL API for offline-first mobile clients?

Use a normalized client cache that persists to local storage, and queue mutations locally with client-generated ids, so writes made offline can be replayed in order. Give each mutation an idempotency key so a replay after a network failure does not create duplicates. Conflicts need a rule, such as last write wins with a version number or a server-side merge, and the mutation payload should return the authoritative version so the client can reconcile.

## 149: What are the common anti-patterns in GraphQL system design?

Common anti-patterns include exposing database tables directly, putting business logic in resolvers, returning a generic `JSON` scalar, and making every field nullable or every field non-null without thought. Others are unbounded lists without pagination, one giant shared DataLoader, mutations that do several unrelated things, and relying on the client to avoid expensive queries. Each one looks harmless early and becomes an incident once traffic grows.

## 150: Design a GraphQL API for a booking system that needs strong consistency.

Keep the booking write in one service that owns the inventory and uses a transaction or a conditional write, so two users cannot book the last seat. The GraphQL mutation `reserveSeats` takes an idempotency key and returns either the reservation or a typed failure such as `SOLD_OUT`, and it never returns a success that the database has not committed. Reads of availability can be eventually consistent and cached briefly, but the mutation result must come from the owner. Put the reservation saga's state in the schema so clients can poll or subscribe to its status, and test the double-booking race with concurrent requests before launch.
