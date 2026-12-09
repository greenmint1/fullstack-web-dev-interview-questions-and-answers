# GraphQL Performance (N+1, DataLoader) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about making GraphQL servers faster, cheaper, and safer under load: 50 easy, 50 moderate, and 50 advanced. The answers target GraphQL over HTTP with graphql-js 16 (the version Apollo Server 5 supports today), DataLoader 2.2.3, Apollo Server 5.5, and GraphQL Yoga 6, with code written in JavaScript and Node.js 22 or newer.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What makes a GraphQL server slow even when each request looks small?](#1-what-makes-a-graphql-server-slow-even-when-each-request-looks-small)
- [2: What is the N+1 problem in GraphQL?](#2-what-is-the-n1-problem-in-graphql)
- [3: Why is the N+1 problem hard to see in GraphQL?](#3-why-is-the-n1-problem-hard-to-see-in-graphql)
- [4: How can you count database calls per GraphQL request?](#4-how-can-you-count-database-calls-per-graphql-request)
- [5: What is DataLoader?](#5-what-is-dataloader)
- [6: What does a DataLoader batch function have to return?](#6-what-does-a-dataloader-batch-function-have-to-return)
- [7: How do you create a basic DataLoader for users?](#7-how-do-you-create-a-basic-dataloader-for-users)
- [8: What does loader.load(key) return?](#8-what-does-loaderloadkey-return)
- [9: What does loader.loadMany(keys) do?](#9-what-does-loaderloadmanykeys-do)
- [10: How does DataLoader decide when to run a batch?](#10-how-does-dataloader-decide-when-to-run-a-batch)
- [11: What is the maxBatchSize option?](#11-what-is-the-maxbatchsize-option)
- [12: What does DataLoader cache by default?](#12-what-does-dataloader-cache-by-default)
- [13: Why should DataLoader instances be created per request?](#13-why-should-dataloader-instances-be-created-per-request)
- [14: What is the difference between a batch and a cache in DataLoader?](#14-what-is-the-difference-between-a-batch-and-a-cache-in-dataloader)
- [15: What does loader.clear(key) do?](#15-what-does-loaderclearkey-do)
- [16: What does loader.clearAll() do?](#16-what-does-loaderclearall-do)
- [17: What does loader.prime(key, value) do?](#17-what-does-loaderprimekey-value-do)
- [18: What is a resolver in GraphQL?](#18-what-is-a-resolver-in-graphql)
- [19: What is the GraphQL context, and why does it matter for performance?](#19-what-is-the-graphql-context-and-why-does-it-matter-for-performance)
- [20: What is the default HTTP method for GraphQL queries, and why does it matter?](#20-what-is-the-default-http-method-for-graphql-queries-and-why-does-it-matter)
- [21: How does GraphQL reduce over-fetching?](#21-how-does-graphql-reduce-over-fetching)
- [22: What is under-fetching, and how does GraphQL handle it?](#22-what-is-under-fetching-and-how-does-graphql-handle-it)
- [23: What is a GraphQL schema, and how does it affect performance?](#23-what-is-a-graphql-schema-and-how-does-it-affect-performance)
- [24: Why should list fields accept a limit argument?](#24-why-should-list-fields-accept-a-limit-argument)
- [25: What does "resolve" mean for a field that has no resolver?](#25-what-does-resolve-mean-for-a-field-that-has-no-resolver)
- [26: What is the difference between a query and a mutation for performance?](#26-what-is-the-difference-between-a-query-and-a-mutation-for-performance)
- [27: What is a field alias, and why can it slow a server down?](#27-what-is-a-field-alias-and-why-can-it-slow-a-server-down)
- [28: What is a fragment, and does it change the cost of a query?](#28-what-is-a-fragment-and-does-it-change-the-cost-of-a-query)
- [29: What is the typename meta field and does it cost anything?](#29-what-is-the-typename-meta-field-and-does-it-cost-anything)
- [30: What are the three GraphQL operation types?](#30-what-are-the-three-graphql-operation-types)
- [31: What is an operation name, and why is it useful for monitoring?](#31-what-is-an-operation-name-and-why-is-it-useful-for-monitoring)
- [32: What is a GraphQL variable, and why do variables help performance?](#32-what-is-a-graphql-variable-and-why-do-variables-help-performance)
- [33: What does the GraphQL validation phase do?](#33-what-does-the-graphql-validation-phase-do)
- [34: What is the execution phase?](#34-what-is-the-execution-phase)
- [35: What is a resolver chain?](#35-what-is-a-resolver-chain)
- [36: What is the default field resolver in graphql-js?](#36-what-is-the-default-field-resolver-in-graphql-js)
- [37: What is a scalar type, and why can a custom scalar be expensive?](#37-what-is-a-scalar-type-and-why-can-a-custom-scalar-be-expensive)
- [38: What is an enum, and does it affect performance?](#38-what-is-an-enum-and-does-it-affect-performance)
- [39: What is an interface or union, and what cost do they add?](#39-what-is-an-interface-or-union-and-what-cost-do-they-add)
- [40: What is the difference between query depth and query complexity?](#40-what-is-the-difference-between-query-depth-and-query-complexity)
- [41: What is a query depth limit?](#41-what-is-a-query-depth-limit)
- [42: How do you add a depth limit with Apollo Server 5?](#42-how-do-you-add-a-depth-limit-with-apollo-server-5)
- [43: What is a query cost or complexity limit?](#43-what-is-a-query-cost-or-complexity-limit)
- [44: What is the graphql-query-complexity package?](#44-what-is-the-graphql-query-complexity-package)
- [45: Why does a limit on the number of list items matter as much as depth?](#45-why-does-a-limit-on-the-number-of-list-items-matter-as-much-as-depth)
- [46: What is an alias limit?](#46-what-is-an-alias-limit)
- [47: What is a timeout for GraphQL requests, and why set one?](#47-what-is-a-timeout-for-graphql-requests-and-why-set-one)
- [48: What is the @skip and @include directive, and does it help performance?](#48-what-is-the-skip-and-include-directive-and-does-it-help-performance)
- [49: How does a GraphQL response look when one field fails?](#49-how-does-a-graphql-response-look-when-one-field-fails)
- [50: What is the difference between a GraphQL error and an HTTP error?](#50-what-is-the-difference-between-a-graphql-error-and-an-http-error)

### Moderate Questions (51-100)

- [51: How do you fix an N+1 problem with DataLoader?](#51-how-do-you-fix-an-n1-problem-with-dataloader)
- [52: Why does a DataLoader batch work only when loads start in the same window?](#52-why-does-a-dataloader-batch-work-only-when-loads-start-in-the-same-window)
- [53: What happens if a loader is awaited inside a for loop?](#53-what-happens-if-a-loader-is-awaited-inside-a-for-loop)
- [54: How do you batch a one-to-many relation like posts for each user?](#54-how-do-you-batch-a-one-to-many-relation-like-posts-for-each-user)
- [55: How do you batch a relation that has a foreign key on the child table?](#55-how-do-you-batch-a-relation-that-has-a-foreign-key-on-the-child-table)
- [56: Why should a DataLoader batch function never return results in a different order?](#56-why-should-a-dataloader-batch-function-never-return-results-in-a-different-order)
- [57: How should a DataLoader handle a missing row?](#57-how-should-a-dataloader-handle-a-missing-row)
- [58: Can a DataLoader return an Error for one key without failing the others?](#58-can-a-dataloader-return-an-error-for-one-key-without-failing-the-others)
- [59: What does the cacheKeyFn option do?](#59-what-does-the-cachekeyfn-option-do)
- [60: What is the cacheMap option?](#60-what-is-the-cachemap-option)
- [61: How do you make a DataLoader that returns a value with a TTL?](#61-how-do-you-make-a-dataloader-that-returns-a-value-with-a-ttl)
- [62: How does DataLoader interact with a shared cache like Redis?](#62-how-does-dataloader-interact-with-a-shared-cache-like-redis)
- [63: What is the difference between a loader's cache and an HTTP cache?](#63-what-is-the-difference-between-a-loaders-cache-and-an-http-cache)
- [64: What is the difference between a loader key and a GraphQL argument?](#64-what-is-the-difference-between-a-loader-key-and-a-graphql-argument)
- [65: Why can one DataLoader per argument set be a problem?](#65-why-can-one-dataloader-per-argument-set-be-a-problem)
- [66: What is a list resolver that returns a count, and how do you avoid N+1 on it?](#66-what-is-a-list-resolver-that-returns-a-count-and-how-do-you-avoid-n1-on-it)
- [67: What is denormalization, and when does it help GraphQL performance?](#67-what-is-denormalization-and-when-does-it-help-graphql-performance)
- [68: What is the prime pattern for list results?](#68-what-is-the-prime-pattern-for-list-results)
- [69: How do you test a DataLoader batch function?](#69-how-do-you-test-a-dataloader-batch-function)
- [70: What does DataLoader do with the same key loaded twice in one request?](#70-what-does-dataloader-do-with-the-same-key-loaded-twice-in-one-request)
- [71: What is the problem with clear after a mutation?](#71-what-is-the-problem-with-clear-after-a-mutation)
- [72: How do you handle a mutation that returns a list of changed items?](#72-how-do-you-handle-a-mutation-that-returns-a-list-of-changed-items)
- [73: What is the batchScheduleFn option used for?](#73-what-is-the-batchschedulefn-option-used-for)
- [74: What is a database index, and how does it affect batched queries?](#74-what-is-a-database-index-and-how-does-it-affect-batched-queries)
- [75: What is query plan caching, and why does it help GraphQL servers?](#75-what-is-query-plan-caching-and-why-does-it-help-graphql-servers)
- [76: Why is HTTP caching hard for a typical GraphQL API?](#76-why-is-http-caching-hard-for-a-typical-graphql-api)
- [77: How do persisted queries make GraphQL responses cacheable?](#77-how-do-persisted-queries-make-graphql-responses-cacheable)
- [78: What are Automatic Persisted Queries (APQ)?](#78-what-are-automatic-persisted-queries-apq)
- [79: How do APQ and a build-time allowlist differ?](#79-how-do-apq-and-a-build-time-allowlist-differ)
- [80: How do you turn on APQ in Apollo Server 5?](#80-how-do-you-turn-on-apq-in-apollo-server-5)
- [81: Why is a shared cache important for APQ across instances?](#81-why-is-a-shared-cache-important-for-apq-across-instances)
- [82: What is the security risk of APQ with a public cache?](#82-what-is-the-security-risk-of-apq-with-a-public-cache)
- [83: What is response caching in GraphQL?](#83-what-is-response-caching-in-graphql)
- [84: What is the Apollo response cache plugin?](#84-what-is-the-apollo-response-cache-plugin)
- [85: What is a cache hint?](#85-what-is-a-cache-hint)
- [86: What does scope: PRIVATE mean in a cache hint?](#86-what-does-scope-private-mean-in-a-cache-hint)
- [87: How do you set a cache hint inside a resolver?](#87-how-do-you-set-a-cache-hint-inside-a-resolver)
- [88: What happens to a response cache when a field has no cache hint?](#88-what-happens-to-a-response-cache-when-a-field-has-no-cache-hint)
- [89: How do you invalidate a GraphQL response cache?](#89-how-do-you-invalidate-a-graphql-response-cache)
- [90: Why should a response cache key include variables?](#90-why-should-a-response-cache-key-include-variables)
- [91: What is sessionIdArg in the Apollo response cache plugin?](#91-what-is-sessionidarg-in-the-apollo-response-cache-plugin)
- [92: What is the Yoga response cache plugin?](#92-what-is-the-yoga-response-cache-plugin)
- [93: Why should a session function use the authorization header and not the cookie?](#93-why-should-a-session-function-use-the-authorization-header-and-not-the-cookie)
- [94: What is the difference between a CDN cache and a server-side response cache?](#94-what-is-the-difference-between-a-cdn-cache-and-a-server-side-response-cache)
- [95: What is Apollo Server's status400ForVariableCoercionErrors option?](#95-what-is-apollo-servers-status400forvariablecoercionerrors-option)
- [96: What is tracing in GraphQL?](#96-what-is-tracing-in-graphql)
- [97: How do you trace GraphQL with OpenTelemetry?](#97-how-do-you-trace-graphql-with-opentelemetry)
- [98: What is the cost of tracing per resolver?](#98-what-is-the-cost-of-tracing-per-resolver)
- [99: What is a slow log for GraphQL?](#99-what-is-a-slow-log-for-graphql)
- [100: How do you find the slowest resolver in a request?](#100-how-do-you-find-the-slowest-resolver-in-a-request)

### Advanced Questions (101-150)

- [101: How does an advanced DataLoader setup handle different loaders that share the same batch query?](#101-how-does-an-advanced-dataloader-setup-handle-different-loaders-that-share-the-same-batch-query)
- [102: What is a selection-aware loader?](#102-what-is-a-selection-aware-loader)
- [103: Why can a DataLoader cache cause wrong results when fields differ?](#103-why-can-a-dataloader-cache-cause-wrong-results-when-fields-differ)
- [104: How do you avoid N+1 on nested lists, such as posts, comments, and authors?](#104-how-do-you-avoid-n1-on-nested-lists-such-as-posts-comments-and-authors)
- [105: What does the number of database queries look like with batched nested lists?](#105-what-does-the-number-of-database-queries-look-like-with-batched-nested-lists)
- [106: Why can a batch become a bottleneck under heavy load?](#106-why-can-a-batch-become-a-bottleneck-under-heavy-load)
- [107: What is the difference between request-level and application-level caching for GraphQL?](#107-what-is-the-difference-between-request-level-and-application-level-caching-for-graphql)
- [108: How do you cache a resolver result that depends on arguments?](#108-how-do-you-cache-a-resolver-result-that-depends-on-arguments)
- [109: What is a cache stampede, and how do you prevent it in a GraphQL resolver?](#109-what-is-a-cache-stampede-and-how-do-you-prevent-it-in-a-graphql-resolver)
- [110: How does federation split a query across services?](#110-how-does-federation-split-a-query-across-services)
- [111: What is the _entities query in Apollo Federation?](#111-what-is-the-_entities-query-in-apollo-federation)
- [112: How do you batch entity resolution in a federated subgraph?](#112-how-do-you-batch-entity-resolution-in-a-federated-subgraph)
- [113: What causes extra round trips in a federated query?](#113-what-causes-extra-round-trips-in-a-federated-query)
- [114: What are @requires and @provides used for in federation?](#114-what-are-requires-and-provides-used-for-in-federation)
- [115: How do you read a federated query plan?](#115-how-do-you-read-a-federated-query-plan)
- [116: What is @defer in GraphQL?](#116-what-is-defer-in-graphql)
- [117: What is @stream in GraphQL?](#117-what-is-stream-in-graphql)
- [118: What is the cost of incremental delivery?](#118-what-is-the-cost-of-incremental-delivery)
- [119: Why does @defer need client support?](#119-why-does-defer-need-client-support)
- [120: How does a normalized client cache help performance?](#120-how-does-a-normalized-client-cache-help-performance)
- [121: What are typePolicies and keyFields in Apollo Client?](#121-what-are-typepolicies-and-keyfields-in-apollo-client)
- [122: What is a fetch policy, and how does it affect performance?](#122-what-is-a-fetch-policy-and-how-does-it-affect-performance)
- [123: What is the risk of a long-lived client cache?](#123-what-is-the-risk-of-a-long-lived-client-cache)
- [124: How do you update the Apollo Client cache after a mutation without refetching?](#124-how-do-you-update-the-apollo-client-cache-after-a-mutation-without-refetching)
- [125: What is a GraphQL subscription, and what does it cost on the server?](#125-what-is-a-graphql-subscription-and-what-does-it-cost-on-the-server)
- [126: What Node.js and graphql-js versions does Apollo Server 5 expect?](#126-what-nodejs-and-graphql-js-versions-does-apollo-server-5-expect)
- [127: Why do duplicate graphql-js copies hurt performance and correctness?](#127-why-do-duplicate-graphql-js-copies-hurt-performance-and-correctness)
- [128: How do you stop a slow resolver from blocking the Node.js event loop?](#128-how-do-you-stop-a-slow-resolver-from-blocking-the-nodejs-event-loop)
- [129: What does a blocked event loop look like in metrics?](#129-what-does-a-blocked-event-loop-look-like-in-metrics)
- [130: How do you size a GraphQL server's database connection pool?](#130-how-do-you-size-a-graphql-servers-database-connection-pool)
- [131: How do you make a GraphQL schema pagination-friendly?](#131-how-do-you-make-a-graphql-schema-pagination-friendly)
- [132: How do you implement a connection resolver efficiently?](#132-how-do-you-implement-a-connection-resolver-efficiently)
- [133: Why are offset-based lists slow in GraphQL?](#133-why-are-offset-based-lists-slow-in-graphql)
- [134: What is the role of field-level authorization in performance?](#134-what-is-the-role-of-field-level-authorization-in-performance)
- [135: How can you rate limit GraphQL by cost instead of by request count?](#135-how-can-you-rate-limit-graphql-by-cost-instead-of-by-request-count)
- [136: What is a good way to return rate limit information to GraphQL clients?](#136-what-is-a-good-way-to-return-rate-limit-information-to-graphql-clients)
- [137: Why should the cost model be published with the schema?](#137-why-should-the-cost-model-be-published-with-the-schema)
- [138: How do you test query cost limits?](#138-how-do-you-test-query-cost-limits)
- [139: How do you load test a GraphQL API?](#139-how-do-you-load-test-a-graphql-api)
- [140: Why is a load test with one query misleading?](#140-why-is-a-load-test-with-one-query-misleading)
- [141: How do you make a GraphQL server handle more requests per second without changing the schema?](#141-how-do-you-make-a-graphql-server-handle-more-requests-per-second-without-changing-the-schema)
- [142: What is HTTP compression, and why does it matter for GraphQL responses?](#142-what-is-http-compression-and-why-does-it-matter-for-graphql-responses)
- [143: How do you handle large JSON responses in GraphQL?](#143-how-do-you-handle-large-json-responses-in-graphql)
- [144: What is the cost of custom scalars that serialize large objects?](#144-what-is-the-cost-of-custom-scalars-that-serialize-large-objects)
- [145: How do you keep a GraphQL server responsive during a database failover?](#145-how-do-you-keep-a-graphql-server-responsive-during-a-database-failover)
- [146: Scenario: a feed query takes 4 seconds at p95 and runs 400 database queries. What do you check first?](#146-scenario-a-feed-query-takes-4-seconds-at-p95-and-runs-400-database-queries-what-do-you-check-first)
- [147: Scenario: a public product catalog query is slow and mostly anonymous traffic. What is the fastest safe fix?](#147-scenario-a-public-product-catalog-query-is-slow-and-mostly-anonymous-traffic-what-is-the-fastest-safe-fix)
- [148: Scenario: after a deploy, a GraphQL query that was fast now times out. How do you find the cause?](#148-scenario-after-a-deploy-a-graphql-query-that-was-fast-now-times-out-how-do-you-find-the-cause)
- [149: Scenario: a mobile app sends many small queries on every screen. How do you reduce the round trips?](#149-scenario-a-mobile-app-sends-many-small-queries-on-every-screen-how-do-you-reduce-the-round-trips)
- [150: How do you decide which GraphQL performance fix to apply first?](#150-how-do-you-decide-which-graphql-performance-fix-to-apply-first)

---

# Easy Questions (1-50)

## 1: What makes a GraphQL server slow even when each request looks small?

A GraphQL query can ask for nested fields across many types in one request, and the server runs one resolver per field per object. A query that looks small can trigger thousands of resolver calls and database reads. Most slow GraphQL servers have one of three problems: the N+1 pattern, too much work per field, or responses that cannot be cached. Performance work starts with finding which of these applies.

## 2: What is the N+1 problem in GraphQL?

The N+1 problem happens when a list resolver loads N parent rows with one query, and then each child resolver runs its own query. For example, fetching 100 posts and then the author of each post costs 1 query for the posts and 100 queries for the authors. The cost grows with the size of the list, not with the size of the query text.

```js
const resolvers = {
  Query: {
    posts: () => db.query("SELECT * FROM posts LIMIT 100"),
  },
  Post: {
    // Runs once per post: 100 posts means 100 extra queries.
    author: (post) =>
      db.query("SELECT * FROM users WHERE id = $1", [post.author_id]),
  },
};
```

## 3: Why is the N+1 problem hard to see in GraphQL?

The resolver code looks clean because each resolver handles one field and does one simple thing. The extra queries come from the query shape that the client sends, so the same resolver can be fast for one query and slow for another. Logs and code reviews rarely show the problem. Query logging per request, or a tracing plugin that counts resolver calls, shows it quickly.

## 4: How can you count database calls per GraphQL request?

Wrap your database client or add a plugin that records each query along with the request ID. Apollo Server 5 lets you add a plugin with a `requestDidStart` hook, and you can count queries inside that request scope. Compare the count with the number of rows returned. If the count grows with the list length, you have an N+1 issue.

```js
import { ApolloServer } from "@apollo/server";

const server = new ApolloServer({
  typeDefs,
  resolvers,
  plugins: [
    {
      async requestDidStart() {
        let dbCalls = 0;
        return {
          async willSendResponse({ request }) {
            console.log(
              `${request.operationName ?? "anonymous"}: ${dbCalls} db calls`,
            );
          },
        };
      },
    },
  ],
});
```

The counter is closed over per request, so it needs a database hook to increment it. The idea is what matters here.

## 5: What is DataLoader?

DataLoader is a small utility library (version 2.2.3 is the current release) that batches and caches load calls. You give it a batch function that takes an array of keys and returns a promise of values in the same order. Calls to `load(key)` made in the same tick are collected into one batch call, so 100 author lookups become one database query.

## 6: What does a DataLoader batch function have to return?

The batch function must return a promise for an array with the same length as the keys array. Each position in the result must match the key at the same position. DataLoader matches results by index, not by key, so a missing row must be `null` or an `Error` in the right slot. If the array length is wrong, every load in the batch fails.

## 7: How do you create a basic DataLoader for users?

Create the loader with a batch function that runs one `WHERE id = ANY($1)` query, then return the rows in key order.

```js
import DataLoader from "dataloader";

export function createUserLoader(db) {
  return new DataLoader(async (ids) => {
    const { rows } = await db.query(
      "SELECT id, name, email FROM users WHERE id = ANY($1)",
      [ids],
    );
    const byId = new Map(rows.map((row) => [row.id, row]));
    return ids.map((id) => byId.get(id) ?? new Error(`User ${id} not found`));
  });
}
```

## 8: What does loader.load(key) return?

It returns a promise for the value for that key. The promise resolves when the batch that contains the key finishes. Two calls with the same key in one batch return the same promise, so the batch function never receives duplicate keys from the same batch window.

## 9: What does loader.loadMany(keys) do?

It calls `load` for each key and returns a promise for an array of the results. Entries can be `Error` objects, so check each item. Use it when a resolver already has an array of keys, for example a list of tag IDs from a parent object.

## 10: How does DataLoader decide when to run a batch?

By default, DataLoader dispatches the batch once the current round of promise jobs has finished, so all loads started in the same synchronous pass are grouped. You can change the timing with the `batchScheduleFn` option, for example to wait a few milliseconds and collect more keys. Longer delays add latency to every request, so choose the window with care.

## 11: What is the maxBatchSize option?

`maxBatchSize` caps how many keys go into one batch call. If more keys are queued, DataLoader splits them into several batches. Use it when the database has a parameter limit or when a single `IN` list would become too large.

```js
const userLoader = new DataLoader(batchUsers, { maxBatchSize: 500 });
```

## 12: What does DataLoader cache by default?

DataLoader caches the promise for each key for the lifetime of the loader instance. A second `load` call for the same key returns the cached promise and does not call the batch function again. This cache lives in memory and has no expiry, so the loader should live only as long as one request.

## 13: Why should DataLoader instances be created per request?

A loader that lives across requests keeps cached rows forever, so one user can see data loaded for another user. It can also leak memory and return stale rows after an update. Create loaders inside the context factory so each request gets fresh instances.

```js
const server = new ApolloServer({ typeDefs, resolvers });

const { url } = await startStandaloneServer(server, {
  context: async ({ req }) => ({
    loaders: {
      users: createUserLoader(db),
      posts: createPostLoader(db),
    },
    viewerId: req.headers["x-user-id"] ?? null,
  }),
});
```

## 14: What is the difference between a batch and a cache in DataLoader?

Batching groups several load calls into one backend call, so the number of trips to the database drops. Caching remembers the result for a key so repeated loads of the same key skip the backend. DataLoader does both, and you can turn off the cache with `{ cache: false }` when you want batching only.

## 15: What does loader.clear(key) do?

It removes one key from the cache. The next `load` for that key calls the batch function again. Use it after a mutation changes a row that the loader already read in the same request.

## 16: What does loader.clearAll() do?

It empties the whole cache of the loader. Use it after a mutation that changes many rows, or when you do not know which keys changed. It does not cancel batches that are already in flight.

## 17: What does loader.prime(key, value) do?

It puts a value into the cache for a key, so later `load` calls for that key skip the batch function. Use it when a parent query already fetched the full row, for example when a list query returns users with their IDs and names. Priming with an existing key does nothing, so call `clear` first if you need to replace a value.

```js
const posts = await db.query("SELECT id, title, author_id FROM posts LIMIT 50");
for (const post of posts.rows) {
  const { rows } = await db.query("SELECT * FROM users WHERE id = $1", [
    post.author_id,
  ]);
  loaders.users.prime(post.author_id, rows[0]);
}
```

## 18: What is a resolver in GraphQL?

A resolver is a function that returns the value for one field of a type. The server calls it with the parent object, the arguments, the context, and resolve info. Resolvers that return data from a database or an API are where most performance costs appear.

## 19: What is the GraphQL context, and why does it matter for performance?

The context is a plain object created once per request and passed to every resolver. It is the right place for database clients, the current user, and DataLoader instances. If you build loaders in a module-level variable instead, you lose per-request isolation and the batch window.

## 20: What is the default HTTP method for GraphQL queries, and why does it matter?

Clients often send queries as `POST` requests with a JSON body. Browsers and CDNs do not cache `POST` responses by default, so a query that only reads data cannot use HTTP caching unless the client sends it as `GET`. Persisted queries and `GET` requests are the usual ways to make read queries cacheable.

## 21: How does GraphQL reduce over-fetching?

The client lists the exact fields it needs, so the server returns only those fields. A REST endpoint often sends the whole resource, while a GraphQL query can ask for `name` and `avatarUrl` only. Less data means smaller responses and less work for serialization, but it does not remove the cost of resolving the fields that are requested.

## 22: What is under-fetching, and how does GraphQL handle it?

Under-fetching means the client needs several REST calls to build one screen. GraphQL solves this by letting one query reach through relations, such as a user, their posts, and each post's comments. The cost moves to the server, where resolvers must handle the nested reads efficiently.

## 23: What is a GraphQL schema, and how does it affect performance?

The schema describes types, fields, and relationships. Performance depends on how the schema is shaped. Fields that link to other lists, such as `user.posts.comments`, create many possible nested reads. A schema with clear list limits and well-chosen relations is easier to keep fast.

## 24: Why should list fields accept a limit argument?

If a field returns every row, a client can ask for millions of items in one request. A `first` or `limit` argument caps the work per field. Set a maximum in the resolver, not only a default, so a client cannot ask for `first: 100000`.

```js
const MAX_PAGE = 50;

const resolvers = {
  Query: {
    posts: (_parent, { first = 10 }) => {
      const limit = Math.min(first, MAX_PAGE);
      return db
        .query("SELECT * FROM posts ORDER BY id DESC LIMIT $1", [limit])
        .then((r) => r.rows);
    },
  },
};
```

## 25: What does "resolve" mean for a field that has no resolver?

When a field has no resolver, graphql-js uses the default field resolver. It reads the property with the same name from the parent object. A field with no resolver costs almost nothing, so keep plain fields as plain properties when the data is already loaded.

## 26: What is the difference between a query and a mutation for performance?

Queries read data and can run in parallel when they are at the top level. Mutations run their top-level fields one after another, in order, so they cannot be batched the same way. Keep mutation responses small and return only the fields the client needs after the write.

## 27: What is a field alias, and why can it slow a server down?

An alias gives a field a new name in the response, so the same field can be requested several times with different arguments. The server resolves each alias separately, so `a: post(id: 1)` and `b: post(id: 2)` cost two resolver calls. Aliases are useful, but a client can send hundreds of them in one query to multiply the work.

## 28: What is a fragment, and does it change the cost of a query?

A fragment is a reusable set of fields, such as `fragment UserFields on User { id name }`. It makes the query text shorter, but the server still resolves every field in the fragment for every place it appears. Fragments do not reduce resolver work.

## 29: What is the typename meta field and does it cost anything?

`__typename` is a meta field that returns the name of the object type. Clients use it for cache keys and for unions. The server resolves it with a fixed value, so it costs almost nothing. Clients should still avoid adding it to every object without a reason.

## 30: What are the three GraphQL operation types?

They are `query`, `mutation`, and `subscription`. Queries fetch data, mutations change data, and subscriptions push updates over a long-lived connection. Each type has different caching and load behavior, so monitoring by operation type helps find where the time goes.

## 31: What is an operation name, and why is it useful for monitoring?

An operation name is the label after the `query` keyword, such as `query GetFeed { ... }`. Metrics and traces group requests by operation name, which makes it possible to see that `GetFeed` is slow while `GetUser` is fine. Anonymous operations cannot be grouped this way, so name every operation in production.

## 32: What is a GraphQL variable, and why do variables help performance?

A variable is a typed value that the client sends separately from the query text. Using variables lets the server parse and validate the query once and reuse the plan for the same query shape. Inline literal values make every query text unique, which hurts caching and persisted queries.

```graphql
query GetPost($id: ID!) {
  post(id: $id) {
    id
    title
  }
}
```

## 33: What does the GraphQL validation phase do?

Validation checks that the query matches the schema, uses known fields, and follows the rules in the spec. It runs before any resolver. Validation has a cost, and very large queries can make it slow, so servers often add depth and cost checks as extra validation rules.

## 34: What is the execution phase?

Execution walks the selected fields, calls resolvers, and builds the response tree. Each object field may call a resolver, and each list item runs its child resolvers. Most of the time in a slow query is spent here, mainly in data access inside resolvers.

## 35: What is a resolver chain?

A resolver chain is the path from the root field down to a nested field, where each step depends on the result of the previous one. For example `Query.user` returns a user, and `User.posts` uses that user's ID. Long chains multiply the cost of each step when lists are involved.

## 36: What is the default field resolver in graphql-js?

It is the function that returns `parent[fieldName]`, unless the field has a custom resolver. If the parent object is a plain JavaScript object with the field, no work is needed. The default resolver also handles functions: if the property is a function, graphql-js calls it with the args and context.

## 37: What is a scalar type, and why can a custom scalar be expensive?

A scalar is a leaf value such as `String`, `Int`, or `ID`. Custom scalars such as `DateTime` or `JSON` run a serialize step on every value. A `JSON` scalar that wraps a large object can be slow to build and send, so keep large payloads as typed objects when possible.

## 38: What is an enum, and does it affect performance?

An enum is a fixed set of named values. Enum values are cheap to validate and serialize, and they make the schema easier to cache and reason about. Enums do not add meaningful cost to execution.

## 39: What is an interface or union, and what cost do they add?

An interface or union returns one of several object types, so the server must decide the concrete type for each item. graphql-js calls `resolveType` for each item, and a slow `resolveType` runs once per list item. Keep the type check cheap, for example by reading a `__typename` or a `type` column.

## 40: What is the difference between query depth and query complexity?

Depth counts how many levels of nested fields a query goes through. Complexity assigns a cost to each field and adds them up, so a list field can cost more than a scalar. Depth is easy to check and catches deep nesting. Complexity is more accurate and catches wide queries with many lists.

## 41: What is a query depth limit?

A depth limit rejects any query that nests deeper than a fixed number of levels. It stops a client from asking for `user { friends { friends { friends ... } } }` without end. A limit of 7 to 10 is common for public APIs, but the right number depends on the schema.

## 42: How do you add a depth limit with Apollo Server 5?

Pass a validation rule to the `validationRules` option. The `graphql-depth-limit` package (version 1.1.0 today) exports a function that returns a rule. Apollo Server runs the rule during validation, so a too-deep query fails before any resolver runs.

```js
import { ApolloServer } from "@apollo/server";
import depthLimit from "graphql-depth-limit";

const server = new ApolloServer({
  typeDefs,
  resolvers,
  validationRules: [depthLimit(8)],
});
```

## 43: What is a query cost or complexity limit?

It is a score for the query, computed from the fields and their list sizes, that the server compares with a maximum. The server rejects queries above the limit. Costs can be set on each field, or estimated from arguments like `first: 50`, so a list of 50 items costs 50 times the child cost.

## 44: What is the graphql-query-complexity package?

It is a package that calculates query complexity from a schema and a set of estimators. Version 2.0.0 is the current release. You define estimators for fields, such as a simple one that gives each field a cost of 1 and multiplies lists by their `first` argument, then reject the query when the total is too high.

## 45: Why does a limit on the number of list items matter as much as depth?

A query with depth 3 can still ask for `first: 10000` at each level and multiply out to millions of rows. Limit both the depth and the list sizes. Cost checks handle this case well because they multiply the list sizes into the score.

## 46: What is an alias limit?

An alias limit caps how many aliases one query can use. Without it, a client can send the same expensive field hundreds of times with different aliases. Many teams add a simple count check in a validation rule, because it is cheap to run and stops that abuse early.

## 47: What is a timeout for GraphQL requests, and why set one?

A timeout stops a request that runs too long, so one slow query cannot hold a worker for minutes. It is set at the HTTP server, at the gateway, or inside resolvers with `AbortSignal.timeout()`. A timeout protects the server, but it does not make the query faster.

## 48: What is the @skip and @include directive, and does it help performance?

`@skip(if: true)` and `@include(if: false)` remove a field from the execution. The field is not resolved, so the server saves the work. Clients can use them to turn off optional sections, such as comments, without changing the query text.

## 49: How does a GraphQL response look when one field fails?

GraphQL returns a `data` object with the fields that worked and an `errors` array with the failures. A failed nullable field becomes `null` and the rest of the response is kept. This means a slow or failing field does not always fail the whole request, but the error still counts against the request in your logs.

## 50: What is the difference between a GraphQL error and an HTTP error?

A GraphQL error is listed in the `errors` array of a response that often uses HTTP status 200. An HTTP error, such as 400 or 500, comes from the transport layer, for example a malformed JSON body. Monitoring must read both, because a 200 response can still contain serious errors.

# Moderate Questions (51-100)

## 51: How do you fix an N+1 problem with DataLoader?

Move the per-row database call into a DataLoader batch function and have the child resolver call `loader.load(parent.authorId)`. All child calls made while the list resolves are batched into one query. The resolver code changes very little, and the database sees one `WHERE id = ANY($1)` query instead of N queries.

```js
const resolvers = {
  Post: {
    author: (post, _args, { loaders }) => loaders.users.load(post.author_id),
  },
};
```

## 52: Why does a DataLoader batch work only when loads start in the same window?

The batch is closed after the current synchronous work and pending promise jobs finish. A resolver that awaits a database call before calling `load` can push the next load into a new batch. Parallel list items all reach their `load` calls at about the same time, so they land in one batch. Sequential awaits in a loop break the batch.

## 53: What happens if a loader is awaited inside a for loop?

Each iteration waits for the previous `load` to finish, so the loader sees one key at a time and batches nothing. The fix is to start all the loads first and then await them, for example with `Promise.all(ids.map((id) => loader.load(id)))`. This keeps the loads in one batch window.

```js
// Slow: one batch per key
for (const id of ids) {
  results.push(await loader.load(id));
}

// Fast: one batch for all keys
const results = await loader.loadMany(ids);
```

## 54: How do you batch a one-to-many relation like posts for each user?

A DataLoader for a one-to-many relation returns an array per key. Its batch function runs `WHERE user_id = ANY($1)`, groups the rows by `user_id`, and returns one array for each key in order. Missing keys get an empty array, not `null`, so the client gets a valid empty list.

```js
export function createPostsByUserLoader(db) {
  return new DataLoader(async (userIds) => {
    const { rows } = await db.query(
      "SELECT id, title, user_id FROM posts WHERE user_id = ANY($1) ORDER BY id",
      [userIds],
    );
    const groups = new Map(userIds.map((id) => [id, []]));
    for (const row of rows) groups.get(row.user_id).push(row);
    return userIds.map((id) => groups.get(id));
  });
}
```

## 55: How do you batch a relation that has a foreign key on the child table?

Use the parent's ID in a loader that filters the child table, as in the one-to-many example. For a many-to-many relation, join through the link table in one query: `SELECT tag_id AS key, ... FROM post_tags WHERE post_id = ANY($1)`. Return the grouped rows in the key order, so DataLoader can match them.

## 56: Why should a DataLoader batch function never return results in a different order?

DataLoader matches results by position. If the batch function returns rows in database order, the wrong user ends up attached to the wrong key. Always build a lookup map, then return `keys.map((k) => map.get(k))`. This is the most common DataLoader bug and it is easy to miss because the code still runs.

## 57: How should a DataLoader handle a missing row?

Return `null` for a key with no row, or an `Error` when the missing row is an error for the caller. The batch function must still return one value per key. If the resolver returns `null` for a non-null GraphQL field, the error bubbles up and the parent becomes `null`, so the schema nullability must match.

## 58: Can a DataLoader return an Error for one key without failing the others?

Yes. An `Error` object in the result array rejects only the promise for that key. Other keys in the same batch still resolve. If the batch function throws, every key in that batch rejects, so catch database errors per key when you can.

## 59: What does the cacheKeyFn option do?

`cacheKeyFn` maps a key to the value used for caching. It helps when keys are objects, for example `{ id, locale }`, because two equal objects are different map keys by default. The function returns a string or primitive, and the batch still receives the original key.

```js
const priceLoader = new DataLoader(batchPrices, {
  cacheKeyFn: ({ productId, currency }) => `${productId}:${currency}`,
});
```

## 60: What is the cacheMap option?

`cacheMap` replaces the default `Map` used for the cache. It must implement `get`, `set`, `delete`, and `clear`. You can use it to plug in an LRU cache so memory use stays bounded during a long request, though most per-request loaders do not need it.

## 61: How do you make a DataLoader that returns a value with a TTL?

DataLoader does not expire entries, so a TTL belongs in a separate cache layer. Put a Redis or in-process cache inside the batch function, check it for each key, and call the database only for the misses. This keeps the per-request loader simple and gives the shared cache its own rules.

## 62: How does DataLoader interact with a shared cache like Redis?

The batch function is the place to read from Redis. Use `MGET` for all missing keys, query the database for the rest, and write the results back with `SET ... EX` in a pipeline. The loader still batches calls within the request, and Redis stores the results between requests.

## 63: What is the difference between a loader's cache and an HTTP cache?

The loader cache lives only inside one request and removes duplicate reads for the same key. An HTTP cache stores whole responses between clients and servers, and it needs cache headers or a CDN. They solve different problems, and a good GraphQL setup uses both.

## 64: What is the difference between a loader key and a GraphQL argument?

A loader key is the input to one database lookup, such as a user ID. A GraphQL argument is a value the client sends, such as `first: 10` or `status: ACTIVE`. Arguments that change the query shape should be part of the loader key, or the loader should be created per argument value.

## 65: Why can one DataLoader per argument set be a problem?

If each argument combination creates a new loader, the batch window is split. For example, `posts(status: ACTIVE)` and `posts(status: DRAFT)` each get their own loader, and each batch is smaller. Put the varying value into the key instead, such as `{ userId, status }` with a `cacheKeyFn`.

## 66: What is a list resolver that returns a count, and how do you avoid N+1 on it?

A field like `post.commentCount` looks cheap but runs a `COUNT(*)` per post, which is an N+1 pattern. Batch it with a loader that runs one `GROUP BY post_id` query. Alternatively, store the count in the parent table and update it on writes.

## 67: What is denormalization, and when does it help GraphQL performance?

Denormalization stores data in a second place, such as a count column or a copied author name, so a read does not need a join or a second query. It helps when reads are much more common than writes and when the data can be a little stale. The cost is extra work on write and a risk of drift between copies.

## 68: What is the prime pattern for list results?

When a list query already returns a child object, prime the child loader with that object so nested fields skip the database. This works well for a user list where each post already includes a `user_id` and the user name is in the same join. Priming removes the N+1 without a second query.

## 69: How do you test a DataLoader batch function?

Run the loader with several keys in one tick, then assert the batch function was called once with all keys. Check that the returned array length matches the keys and that a missing key returns `null` or an `Error`. Count database calls in the test, because a batch that makes N calls still passes a value-only test.

```js
import { test } from "node:test";
import assert from "node:assert/strict";
import DataLoader from "dataloader";

test("batches keys into one call", async () => {
  let calls = 0;
  const loader = new DataLoader(async (keys) => {
    calls += 1;
    return keys.map((k) => k * 2);
  });
  const values = await Promise.all([1, 2, 3].map((k) => loader.load(k)));
  assert.deepEqual(values, [2, 4, 6]);
  assert.equal(calls, 1);
});
```

## 70: What does DataLoader do with the same key loaded twice in one request?

The second call returns the same promise as the first, so the batch function sees the key once. This is the cache working at the load level. It also means a value that changed in the database is not reread until you call `clear`, so keep loaders short-lived.

## 71: What is the problem with clear after a mutation?

A mutation can change rows that the loader already cached, so later reads in the same request return old values. Call `loader.clear(id)` for each changed key right after the write succeeds. Clear the cache only after the write is committed, or a failed transaction can leave the loader out of sync with the database.

## 72: How do you handle a mutation that returns a list of changed items?

Call `clear` for each item ID, or prime the loader with the new value returned by the mutation. Priming is usually better, because it saves a read after the write. Do both only when the mutation returns data that is not the same as the stored row.

## 73: What is the batchScheduleFn option used for?

It replaces the default scheduler, so you can decide when a batch runs. A common use is a short delay, such as 10 milliseconds, to collect keys from several sibling resolvers that run in different ticks. This raises throughput at the cost of a small added latency, so measure both.

```js
import DataLoader from "dataloader";

const loader = new DataLoader(batchUsers, {
  batchScheduleFn: (callback) => setTimeout(callback, 5),
});
```

## 74: What is a database index, and how does it affect batched queries?

An index lets the database find rows by a column without scanning the table. A batch query like `WHERE id = ANY($1)` uses the primary key index, and `WHERE user_id = ANY($1)` needs an index on `user_id`. Without the index, a batched query can still be slow, so check `EXPLAIN` for each loader query.

## 75: What is query plan caching, and why does it help GraphQL servers?

A database caches the plan for a parameterized query, so repeated calls with different values skip planning. Parameterized loader queries benefit from this because the SQL text stays the same. Dynamic SQL built from every argument combination loses the benefit.

## 76: Why is HTTP caching hard for a typical GraphQL API?

Most GraphQL clients send every query as `POST /graphql` with a JSON body. Caches and CDNs key on method and URL, and they do not cache `POST` by default. Every query can also have different variables, so the URL alone does not identify the response. This is why GraphQL caching usually needs extra work on top of HTTP.

## 77: How do persisted queries make GraphQL responses cacheable?

A persisted query replaces the full query text with an ID, usually a SHA-256 hash. The client sends `GET /graphql?id=<hash>&variables=...`, so the URL identifies the query and the CDN can cache the response. The server looks up the text by ID, so the same query shape always maps to the same URL.

## 78: What are Automatic Persisted Queries (APQ)?

APQ is a protocol where the client first sends only a hash of the query. If the server has not seen that hash, it returns a `PERSISTED_QUERY_NOT_FOUND` error, and the client sends the full text once with the hash. After that, the server stores the mapping and later requests send only the hash. Apollo Client supports this protocol through a link.

## 79: How do APQ and a build-time allowlist differ?

APQ stores query text on first use, so any client can register a query. A build-time allowlist, sometimes called persisted operations, accepts only queries that were extracted at build time. The allowlist is safer because it blocks unknown queries and stops clients from sending arbitrary expensive queries.

## 80: How do you turn on APQ in Apollo Server 5?

Apollo Server exposes APQ through the `persistedQueries` option. Pass a cache with `persistedQueries: { cache }` to store the hash mappings in a shared store such as Redis, so multiple server instances see the same registrations. Without a shared cache, each instance learns queries separately.

## 81: Why is a shared cache important for APQ across instances?

Each server process has its own memory. If instance A stores a hash and instance B receives a request with that hash, instance B returns `PERSISTED_QUERY_NOT_FOUND` and the client resends the text. This works but wastes a round trip. A Redis-backed cache removes the extra round trip and keeps hit rates high.

## 82: What is the security risk of APQ with a public cache?

APQ accepts any query text once a client registers it, so an attacker can register expensive queries and use them later. A rate limit on registration, a cost check on each query, or a build-time allowlist reduces this risk. Persisted operations with an allowlist are the strongest option.

## 83: What is response caching in GraphQL?

Response caching stores the full result of a query, keyed by the query text, variables, and user or session information. A cache hit skips validation and all resolvers. It is the biggest win for public read-heavy queries, and it works best when the response does not depend on the viewer.

## 84: What is the Apollo response cache plugin?

The `@apollo/server-plugin-response-cache` package (version 5.0.0 for Apollo Server 5) stores whole responses and sets the `Cache-Control` header. It uses cache hints from the schema to decide the max age and scope of each field. You add it to the `plugins` array of the server.

```js
import { ApolloServer } from "@apollo/server";
import responseCachePlugin from "@apollo/server-plugin-response-cache";

const server = new ApolloServer({
  typeDefs,
  resolvers,
  plugins: [responseCachePlugin()],
});
```

## 85: What is a cache hint?

A cache hint says how long a field's value can be cached and who can see it. Apollo uses the `@cacheControl` directive in the schema, for example `type Product @cacheControl(maxAge: 300) { ... }`. The response is cached for the smallest `maxAge` of all fields in the response.

## 86: What does scope: PRIVATE mean in a cache hint?

`PRIVATE` marks data that depends on the viewer, such as a user's cart. Private responses are cached only per user or session, and shared caches skip them. `PUBLIC` data can be stored by a shared cache and served to any client that sends the same query.

## 87: How do you set a cache hint inside a resolver?

Use `info.cacheControl.setCacheHint` in the resolver. This is useful when the age depends on data, such as a product with an expiry date, or when a schema directive is not enough. The hint merges with the other hints in the same response.

```js
const resolvers = {
  Query: {
    product: async (_parent, { id }, _ctx, info) => {
      info.cacheControl.setCacheHint({ maxAge: 60, scope: "PUBLIC" });
      return db.findProduct(id);
    },
  },
};
```

## 88: What happens to a response cache when a field has no cache hint?

Field defaults apply. If the server sets `defaultMaxAge` to 0, any field without a hint makes the whole response uncacheable. Setting a sensible default makes caching easier, but a default that is too long can serve stale data for fields that change often.

## 89: How do you invalidate a GraphQL response cache?

Expiry by `maxAge` is the simplest method. For faster invalidation, tag cache entries with the types or IDs they contain, then delete matching entries after a mutation. Yoga's response cache plugin supports invalidation through a mutation, and you can build the same idea on Apollo with a custom cache key.

## 90: Why should a response cache key include variables?

Two requests with the same query but different variables return different data. If the key omitted variables, the server would return the first response to every client. The cache key must contain the query, the operation name, the variables, and any session or locale data that changes the output.

## 91: What is sessionIdArg in the Apollo response cache plugin?

It names a field argument, such as a session token or user ID, that the plugin uses to separate private cache entries. It lets the plugin store per-user responses without mixing them. Without it, private data can leak between users if the cache is shared.

## 92: What is the Yoga response cache plugin?

`@graphql-yoga/plugin-response-cache` (version 4.2.0 today) adds response caching to GraphQL Yoga. You pass `useResponseCache` into the `plugins` array of `createYoga`, and you can set a `ttl` and a `session` function that gives the user identity for private results.

```js
import { createYoga } from "graphql-yoga";
import { useResponseCache } from "@graphql-yoga/plugin-response-cache";

const yoga = createYoga({
  schema,
  plugins: [
    useResponseCache({
      session: (request) => request.headers.get("authorization"),
      ttl: 30_000,
    }),
  ],
});
```

## 93: Why should a session function use the authorization header and not the cookie?

The session function must return a stable value for each user and a different value for each user. A raw bearer token works, but cache keys can end up in logs or stores, so hash the value first. Anonymous requests should get their own session value so they never share private entries with a signed-in user.

## 94: What is the difference between a CDN cache and a server-side response cache?

A CDN cache sits in front of the origin and serves responses to many clients without reaching the server. A server-side response cache runs inside the GraphQL server and skips resolvers, but it still needs the request to arrive. Use the CDN for public, cacheable GET queries and the server cache for the rest.

## 95: What is Apollo Server's status400ForVariableCoercionErrors option?

It makes Apollo Server return HTTP 400 when variables do not match the expected types, instead of a 200 with errors. Clients and proxies handle the status better, and it matches how other HTTP errors are reported. Check the Apollo Server 5 migration notes for its default in your version, because a 400 can surprise clients that expect 200.

## 96: What is tracing in GraphQL?

Tracing records the time spent in each resolver and the total time of the request. Some setups return this timing in the response `extensions`, while others export spans to a tracing backend. Tracing helps find which field is slow, but it adds overhead, so in production turn it on only for a sample of requests.

## 97: How do you trace GraphQL with OpenTelemetry?

Use the OpenTelemetry instrumentation for graphql-js, or a plugin from the server library, and send spans to a collector. Each resolver gets a span, and the request span carries the operation name. Sampling the traces keeps the cost low, and you can still find slow fields from the sampled data.

## 98: What is the cost of tracing per resolver?

Each resolver call creates timing data and possibly a span object. For short resolvers the overhead can be a noticeable part of the total time. Measure with and without tracing on the same load test, then pick a sampling rate that keeps the overhead small.

## 99: What is a slow log for GraphQL?

A slow log writes a line for each request that takes longer than a threshold, with the operation name, variables size, and duration. It is cheaper than full tracing and helps find slow operations in production. Include the operation name so the log can be grouped.

## 100: How do you find the slowest resolver in a request?

Record the start and end time of each resolver, or use a plugin that does this, then sort by duration. Look for resolvers that run many times inside one request, because a fast resolver called 1000 times can be slower than one slow call. The count matters as much as the duration.

# Advanced Questions (101-150)

## 101: How does an advanced DataLoader setup handle different loaders that share the same batch query?

Use one loader per entity and relation, but share the database client and the batch helper. Two loaders that read the same table with different columns should not run separately, because the database reads the rows twice. A common fix is one loader that selects every column the schema needs, with the column list chosen by the query's selection set.

## 102: What is a selection-aware loader?

A selection-aware loader reads the GraphQL info object to see which child fields the client asked for, then selects only those columns. It is useful for wide tables with large text or JSON columns. The trade-off is that the cache key must include the selected set, or two queries with different fields will share a row that is missing data.

## 103: Why can a DataLoader cache cause wrong results when fields differ?

A loader caches one value per key. If one resolver loads a user with only `id` and `name`, and another asks for `email` from the same key, the cached value may lack the field. Either load the full row in one loader, or use separate loaders for separate column sets.

## 104: How do you avoid N+1 on nested lists, such as posts, comments, and authors?

Give each level its own loader and let the batches stack. Posts load by user ID in one batch. Comments load by post IDs, all at once, in a second batch. Authors load by comment author IDs, in a third batch. The total queries equal the depth of the query, not the number of rows.

## 105: What does the number of database queries look like with batched nested lists?

The count is roughly the number of levels in the query, multiplied by a small constant for each relation. A query with three levels of relations can run about three to five queries no matter how many rows return. Measure the count per request and alert when it passes a threshold for a given operation.

## 106: Why can a batch become a bottleneck under heavy load?

A large batch with `ANY($1)` can scan many rows, hold a connection for a long time, and block other requests. Set `maxBatchSize` to limit it, and check the query plan for the largest batch size you expect. Batching reduces round trips, but a single huge query can still hurt p99 latency.

## 107: What is the difference between request-level and application-level caching for GraphQL?

Request-level caching, the DataLoader cache, lasts for one request and protects against duplicate reads. Application-level caching, such as Redis or an in-memory LRU, lasts across requests and needs invalidation rules. Mixing them without a clear plan leads to stale data in one layer while the other is correct.

## 108: How do you cache a resolver result that depends on arguments?

Use the arguments as part of the cache key, after normalizing them. Sort object keys, round numeric values, and drop unused arguments so equal requests share a key. Store the value with a TTL, and include a version number in the key so you can invalidate every entry by bumping the version.

## 109: What is a cache stampede, and how do you prevent it in a GraphQL resolver?

A cache stampede happens when a popular key expires and many requests miss at once, so all of them run the expensive query. Prevent it by sharing the in-flight promise for each key inside the process, or by using a lock in Redis, and by serving slightly stale data while one request refreshes the value.

```js
const inFlight = new Map();

export async function cachedFetch(key, ttlMs, fetchFn, cache) {
  const hit = await cache.get(key);
  if (hit !== undefined) return hit;

  if (!inFlight.has(key)) {
    const p = fetchFn()
      .then(async (value) => {
        await cache.set(key, value, ttlMs);
        return value;
      })
      .finally(() => inFlight.delete(key));
    inFlight.set(key, p);
  }
  return inFlight.get(key);
}
```

## 110: How does federation split a query across services?

A gateway or router reads the supergraph schema and builds a query plan. The plan sends parts of the operation to each subgraph and joins the results. Fields owned by one service are fetched from that service, and entity fields that come from another service are fetched with a follow-up request. Each subgraph runs only the fields it owns.

## 111: What is the _entities query in Apollo Federation?

When the gateway needs fields from an entity owned by another subgraph, it sends an `_entities` query with a list of representations. Each representation has the entity's key fields, such as `{ __typename: 'User', id: '1' }`. The subgraph returns one object per representation, so the gateway batches entity lookups per subgraph.

## 112: How do you batch entity resolution in a federated subgraph?

Define a `__resolveReference` function for each entity and call a DataLoader inside it. The gateway sends many representations at once, and each `__resolveReference` call adds a key to the loader. The loader turns those calls into one database query per subgraph request.

```js
import { buildSubgraphSchema } from "@apollo/subgraph";

const resolvers = {
  User: {
    __resolveReference(ref, { loaders }) {
      return loaders.users.load(ref.id);
    },
  },
};

const schema = buildSubgraphSchema({ typeDefs, resolvers });
```

## 113: What causes extra round trips in a federated query?

A query that asks for fields from three subgraphs often runs in sequence: the first subgraph returns the IDs, the second adds fields, and the third adds more. Each hop adds network latency. Reduce hops by putting commonly requested fields in the same subgraph as their entity, or by using `@requires` and `@provides` where the owning service is far away.

## 114: What are @requires and @provides used for in federation?

`@requires` tells the planner that a field needs data from another subgraph before it can resolve, so that data is fetched first. `@provides` tells the planner that a particular subgraph can return a nested field for a given path, which avoids an extra hop. Both change the query plan and should be checked in the plan output.

## 115: How do you read a federated query plan?

Use the router's query plan output, often exposed in a debug header or a dev tool, and look at the fetch tree. Each `Fetch` node names a subgraph and the fields it returns, and `Flatten` nodes show where results are merged. Long chains of sequential fetches are the place to look for latency.

## 116: What is @defer in GraphQL?

`@defer` marks a fragment as lower priority. The server sends the rest of the response first and sends the deferred fragment in a later chunk. The client gets the fast fields early, and slow fields such as recommendations arrive when they are ready.

```graphql
query ProductPage($id: ID!) {
  product(id: $id) {
    id
    name
    price
    ... @defer {
      reviews {
        rating
        text
      }
    }
  }
}
```

## 117: What is @stream in GraphQL?

`@stream` applies to list fields. The server sends the first items of the list right away and the rest in later chunks. It helps when a list is long and each item is slow to build, such as a feed of search results.

## 118: What is the cost of incremental delivery?

Each chunk adds framing and a separate response part, and the connection stays open until all chunks arrive. Many small chunks can be slower than one response, and some proxies buffer chunked responses. Measure the time to first byte and the total time, and use `@defer` only for slow fields that the user can wait for.

## 119: Why does @defer need client support?

The client must read a multipart response and merge each chunk into the cache. A client that does not understand incremental delivery receives only the first part and sees missing fields. Check that your client library supports the response format before you add `@defer` to a query.

## 120: How does a normalized client cache help performance?

A normalized cache stores each object once, keyed by type and ID, such as `User:1`. Queries that reuse the same user read it from the cache without a network call. Updates to one object appear in every query that shows it. Apollo Client's `InMemoryCache` works this way by default.

## 121: What are typePolicies and keyFields in Apollo Client?

`keyFields` tells the cache how to identify an object, for example `keyFields: ['sku']` for products that do not have an `id`. `typePolicies` is the place to set `keyFields`, merge functions for paginated lists, and read functions for computed fields. Correct keys stop the cache from storing duplicate copies of one object.

```js
import { InMemoryCache } from "@apollo/client";

const cache = new InMemoryCache({
  typePolicies: {
    Product: { keyFields: ["sku"] },
    Query: {
      fields: {
        feed: {
          keyArgs: ["type"],
          merge(existing = [], incoming) {
            return [...existing, ...incoming];
          },
        },
      },
    },
  },
});
```

## 122: What is a fetch policy, and how does it affect performance?

A fetch policy says whether a query reads the cache, the network, or both. `cache-first` skips the network when the cache has the data. `cache-and-network` shows cached data first and then refreshes. `no-cache` always goes to the network. Choosing the policy per screen balances speed and freshness.

## 123: What is the risk of a long-lived client cache?

Cached objects can become stale, and a query that reads them shows old data until a refetch. Set `keyArgs` and `merge` carefully so pagination does not mix pages, and use `refetchQueries` or cache updates after mutations. Stale data is usually more visible than slow data, so review the policy for each screen.

## 124: How do you update the Apollo Client cache after a mutation without refetching?

Return the changed fields from the mutation, with the same typename and ID, so the cache merges them into existing objects. Use the `update` function only for changes the mutation response cannot describe, such as removing an item from a list. This keeps the UI fast and avoids a second round trip.

## 125: What is a GraphQL subscription, and what does it cost on the server?

A subscription keeps a connection open and pushes results when an event happens. Each active subscription runs its selection set on every event, so one popular event can fan out to thousands of clients. Filter events early and keep the selection set small to limit the work per event.

## 126: What Node.js and graphql-js versions does Apollo Server 5 expect?

The current `@apollo/server` 5.x release needs Node.js 20 or newer and lists `graphql` 16.11 or newer as a peer dependency. The graphql-js 17 line is already published on npm, but check the peer range of the Apollo release you use before you upgrade. Matching the versions avoids duplicate copies of graphql-js in the bundle, which causes "Cannot use GraphQLSchema from another module" errors.

## 127: Why do duplicate graphql-js copies hurt performance and correctness?

Two copies of graphql-js create two schema classes, and `instanceof` checks fail across them. The server may also load twice the code into memory and start slower. Run `npm ls graphql` to find duplicates, and fix them with a single version in the lockfile or with `overrides`.

## 128: How do you stop a slow resolver from blocking the Node.js event loop?

Avoid CPU-heavy work inside resolvers, such as large JSON parsing, image processing, or big sorts in JavaScript. Move that work to a worker thread or an external service, or do it in a queue. A blocked event loop delays every request on that process, so one slow query can slow down unrelated users.

## 129: What does a blocked event loop look like in metrics?

Event loop lag rises, response times go up across all operations, and CPU stays high on one core. Node.js exposes `perf_hooks.monitorEventLoopDelay()` for this. Use it to check whether slow GraphQL requests come from database waits or from the process itself.

```js
import { monitorEventLoopDelay } from "node:perf_hooks";

const histogram = monitorEventLoopDelay({ resolution: 20 });
histogram.enable();

setInterval(() => {
  console.log("p99 event loop delay (ms):", histogram.percentile(99) / 1e6);
  histogram.reset();
}, 10_000).unref();
```

## 130: How do you size a GraphQL server's database connection pool?

Start with a pool size that matches the number of concurrent queries the database can run well, not the number of incoming requests. Each request can hold a connection for several queries, so a large pool can overload the database. Watch wait time for connections, because a long wait points to a pool that is too small or queries that hold connections too long.

## 131: How do you make a GraphQL schema pagination-friendly?

Use cursor-based connections, as in the Relay spec, with `edges`, `node`, `cursor`, and `pageInfo`. Every list takes `first` and `after`, and the resolver fetches `first + 1` rows to know if a next page exists. Keyset pagination on an indexed column keeps each page fast, even deep into a list.

## 132: How do you implement a connection resolver efficiently?

Query one extra row to set `hasNextPage`, and build each edge cursor from the sort key of the row. Avoid `COUNT(*)` on every page, because counting large tables is slow. Add a `totalCount` field only if the client needs it, and cache that count separately.

```js
async function postsConnection(db, { first = 20, after }) {
  const limit = Math.min(first, 100);
  const cursor = after ? Number(Buffer.from(after, "base64url").toString()) : 0;
  const { rows } = await db.query(
    "SELECT id, title FROM posts WHERE id > $1 ORDER BY id LIMIT $2",
    [cursor, limit + 1],
  );
  const hasNextPage = rows.length > limit;
  const page = rows.slice(0, limit);
  return {
    edges: page.map((row) => ({
      cursor: Buffer.from(String(row.id)).toString("base64url"),
      node: row,
    })),
    pageInfo: {
      hasNextPage,
      endCursor: page.length
        ? Buffer.from(String(page.at(-1).id)).toString("base64url")
        : null,
    },
  };
}
```

## 133: Why are offset-based lists slow in GraphQL?

Offset pagination makes the database skip rows, so page 500 reads all earlier rows first. The cost grows with the page number. GraphQL clients often paginate deep into feeds, so cursors that seek by an indexed key stay fast.

## 134: What is the role of field-level authorization in performance?

Authorization checks run inside resolvers, often once per object. A check that calls the database for each item creates an N+1 pattern of its own. Batch permission lookups with a DataLoader, or load the permission data with the parent query and check it in memory.

## 135: How can you rate limit GraphQL by cost instead of by request count?

Compute the query cost before execution, then deduct it from the client's budget. A client with 1000 points per minute can send many cheap queries or a few expensive ones. Return the remaining budget in a response header so clients can back off. This protects the server better than counting HTTP requests.

## 136: What is a good way to return rate limit information to GraphQL clients?

Return the cost and remaining budget as response headers, such as `X-Query-Cost` and `X-RateLimit-Remaining`, or put them in `extensions`. Clients can read them and slow down before they hit an error. Document the cost model, so clients know which fields are expensive.

## 137: Why should the cost model be published with the schema?

Clients that know which fields are expensive can avoid them or paginate with smaller page sizes. A public cost table, or cost directives in the schema, also makes the API predictable. Without it, developers learn the costs only after they hit a limit.

## 138: How do you test query cost limits?

Write a set of fixtures with deep, wide, and alias-heavy queries, then assert that each one is accepted or rejected as expected. Include a query at the exact limit and one just above it, so an off-by-one bug shows up. Run these tests in CI, because a schema change can change the cost of an old query.

## 139: How do you load test a GraphQL API?

Use a tool such as k6, autocannon, or Artillery, and send a realistic mix of operations with real variables. Replay queries taken from production logs if you can, because a test with one simple query hides the N+1 and cache problems. Track p50, p95, p99 latency, error rate, and database query counts together.

## 140: Why is a load test with one query misleading?

A single repeated query is often served from the cache or the DataLoader warm path, so the test looks fast. Real traffic has many shapes, many users, and cold caches. Use varied variables and a mix of operations to find the slow paths.

## 141: How do you make a GraphQL server handle more requests per second without changing the schema?

Use the database pool and indexes first, since they are usually the bottleneck. Turn on DataLoader across the common relations, add response caching for public queries, and enable HTTP compression for large responses. Run more Node.js processes behind a load balancer when one process is saturated by CPU.

## 142: What is HTTP compression, and why does it matter for GraphQL responses?

Compression such as gzip or Brotli shrinks the response body before it goes on the wire. GraphQL responses are JSON with repeated keys, so they usually compress well. Compression costs CPU, so skip it for small responses and enable it at the proxy when possible.

## 143: How do you handle large JSON responses in GraphQL?

Reduce the fields returned, paginate lists, and use `@defer` for slow parts. If the payload is still large, consider a dedicated REST or file endpoint for binary or huge data, and return a URL from GraphQL. Serialization of large objects blocks the event loop, so a smaller response also helps the server.

## 144: What is the cost of custom scalars that serialize large objects?

A custom scalar runs its `serialize` function for each value in the response. A JSON scalar that calls `JSON.stringify` on a big object is slow and holds the event loop. Return typed objects where possible, and keep JSON scalars for small metadata.

## 145: How do you keep a GraphQL server responsive during a database failover?

Set timeouts on database calls, so a stuck query fails fast instead of holding the request. Use a circuit breaker for each downstream service, and return partial data with errors when a non-critical field fails. This keeps the API up even when one dependency is slow.

## 146: Scenario: a feed query takes 4 seconds at p95 and runs 400 database queries. What do you check first?

Check the query shape in logs and count the queries per operation. A count near the number of posts points to an N+1 on a child relation, so add or check a DataLoader for that field. Then check the indexes on the batch columns and whether the list has a `first` limit. Re-run the same load test after each change to confirm the gain.

## 147: Scenario: a public product catalog query is slow and mostly anonymous traffic. What is the fastest safe fix?

Mark the catalog fields with cache hints or a response cache with `scope: PUBLIC` and a short TTL, then serve the query through GET with persisted query IDs so a CDN can cache it. Keep prices and stock as short-lived or private data. Test that anonymous and signed-in users get the right data.

## 148: Scenario: after a deploy, a GraphQL query that was fast now times out. How do you find the cause?

Compare the query plan, schema diff, and resolver changes from the deploy. Check whether a new field was added to a list resolver without a loader, or whether a default argument increased the list size. Roll back the deploy if the fix is not clear, and then reproduce the slow query in a staging environment with the same data volume.

## 149: Scenario: a mobile app sends many small queries on every screen. How do you reduce the round trips?

Combine the queries for each screen into one operation with fragments, or use persisted queries so the request is small. Batching HTTP requests with an array of operations is another option, but it can make one slow query hold up the whole batch. Also cache the screen data in the client with a normalized cache to avoid refetching it.

## 150: How do you decide which GraphQL performance fix to apply first?

Measure first, using p95 latency, database query count per operation, and resolver timings from traces. Fix the N+1 patterns and missing indexes before you add caches, because caches hide bugs and become harder to trust. Add response caching and persisted queries for public reads, then add cost limits and rate limits to protect the server from abuse. Re-measure after each change.
