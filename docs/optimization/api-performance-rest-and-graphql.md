# API Performance (REST and GraphQL) Interview Questions and Answers

_Last updated: December 7, 2026_

This file has 150 questions about making REST and GraphQL APIs faster, cheaper, and able to scale: 50 easy, 50 moderate, and 50 advanced. The code examples use JavaScript and Node.js 22 or newer, with Express 5, node-postgres (pg), node-redis v4 or newer, DataLoader, and PostgreSQL where SQL is shown.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What does API performance mean?](#1-what-does-api-performance-mean)
- [2: What is the difference between latency and throughput?](#2-what-is-the-difference-between-latency-and-throughput)
- [3: What are over-fetching and under-fetching in REST?](#3-what-are-over-fetching-and-under-fetching-in-rest)
- [4: Why do APIs need pagination?](#4-why-do-apis-need-pagination)
- [5: How does offset pagination work, and what is its main cost?](#5-how-does-offset-pagination-work-and-what-is-its-main-cost)
- [6: What is cursor (keyset) pagination?](#6-what-is-cursor-keyset-pagination)
- [7: What is the N+1 query problem?](#7-what-is-the-n1-query-problem)
- [8: Why does response size matter for performance?](#8-why-does-response-size-matter-for-performance)
- [9: What is HTTP response compression?](#9-what-is-http-response-compression)
- [10: What does the Cache-Control header do?](#10-what-does-the-cache-control-header-do)
- [11: What is the difference between max-age and s-maxage?](#11-what-is-the-difference-between-max-age-and-s-maxage)
- [12: What is the difference between no-cache and no-store?](#12-what-is-the-difference-between-no-cache-and-no-store)
- [13: What is an ETag?](#13-what-is-an-etag)
- [14: How does a 304 Not Modified response save time?](#14-how-does-a-304-not-modified-response-save-time)
- [15: What is the difference between Last-Modified and ETag?](#15-what-is-the-difference-between-last-modified-and-etag)
- [16: What is the Vary header, and why does it matter for caching?](#16-what-is-the-vary-header-and-why-does-it-matter-for-caching)
- [17: How does a CDN help API performance?](#17-how-does-a-cdn-help-api-performance)
- [18: Why is rate limiting a performance feature?](#18-why-is-rate-limiting-a-performance-feature)
- [19: What does a 429 response with Retry-After tell the client?](#19-what-does-a-429-response-with-retry-after-tell-the-client)
- [20: What is connection reuse, and why does it speed up APIs?](#20-what-is-connection-reuse-and-why-does-it-speed-up-apis)
- [21: How does GraphQL reduce over-fetching?](#21-how-does-graphql-reduce-over-fetching)
- [22: What is a GraphQL resolver?](#22-what-is-a-graphql-resolver)
- [23: What is DataLoader?](#23-what-is-dataloader)
- [24: Why are GraphQL queries often sent as POST, and what does that cost?](#24-why-are-graphql-queries-often-sent-as-post-and-what-does-that-cost)
- [25: What is a persisted query?](#25-what-is-a-persisted-query)
- [26: What are query depth and query complexity, and why do they matter?](#26-what-are-query-depth-and-query-complexity-and-why-do-they-matter)
- [27: Why should every list field in a GraphQL schema have a limit?](#27-why-should-every-list-field-in-a-graphql-schema-have-a-limit)
- [28: What is a batch endpoint, and when does it help?](#28-what-is-a-batch-endpoint-and-when-does-it-help)
- [29: Why should outbound HTTP calls have a timeout?](#29-why-should-outbound-http-calls-have-a-timeout)
- [30: How do you avoid a waterfall of requests?](#30-how-do-you-avoid-a-waterfall-of-requests)
- [31: Why is SELECT * slow in API queries?](#31-why-is-select--slow-in-api-queries)
- [32: How does an index speed up an API query?](#32-how-does-an-index-speed-up-an-api-query)
- [33: What is a connection pool, and what happens when it is too small or too big?](#33-what-is-a-connection-pool-and-what-happens-when-it-is-too-small-or-too-big)
- [34: What is caching in an API, and what kinds of cache are there?](#34-what-is-caching-in-an-api-and-what-kinds-of-cache-are-there)
- [35: What is a TTL, and how do you choose one?](#35-what-is-a-ttl-and-how-do-you-choose-one)
- [36: What is cache invalidation, and why is it hard?](#36-what-is-cache-invalidation-and-why-is-it-hard)
- [37: Why shouldn't you compress very small responses?](#37-why-shouldnt-you-compress-very-small-responses)
- [38: Why shouldn't you compress images and other files that are already compressed?](#38-why-shouldnt-you-compress-images-and-other-files-that-are-already-compressed)
- [39: How much does JSON serialization cost, and how do you reduce it?](#39-how-much-does-json-serialization-cost-and-how-do-you-reduce-it)
- [40: What is HTTP/2 multiplexing, and why does it matter for APIs?](#40-what-is-http2-multiplexing-and-why-does-it-matter-for-apis)
- [41: What is the Server-Timing header?](#41-what-is-the-server-timing-header)
- [42: What is the default request body size limit in Express?](#42-what-is-the-default-request-body-size-limit-in-express)
- [43: Why should a response return only the fields the client needs?](#43-why-should-a-response-return-only-the-fields-the-client-needs)
- [44: Why is a total count expensive in paginated APIs?](#44-why-is-a-total-count-expensive-in-paginated-apis)
- [45: What is a slow query log?](#45-what-is-a-slow-query-log)
- [46: How do you measure API latency correctly?](#46-how-do-you-measure-api-latency-correctly)
- [47: What is p95 latency, and why do teams track it?](#47-what-is-p95-latency-and-why-do-teams-track-it)
- [48: Why are GET responses easier to cache than POST responses?](#48-why-are-get-responses-easier-to-cache-than-post-responses)
- [49: What is head-of-line blocking?](#49-what-is-head-of-line-blocking)
- [50: What is stale-while-revalidate?](#50-what-is-stale-while-revalidate)

### Moderate Questions (51-100)

- [51: How do you build keyset pagination in Express with pg?](#51-how-do-you-build-keyset-pagination-in-express-with-pg)
- [52: How does the Link header help with pagination?](#52-how-does-the-link-header-help-with-pagination)
- [53: How do you fix an N+1 query with one IN query?](#53-how-do-you-fix-an-n1-query-with-one-in-query)
- [54: How does DataLoader batch and cache loads?](#54-how-does-dataloader-batch-and-cache-loads)
- [55: Why should you create DataLoader instances per request?](#55-why-should-you-create-dataloader-instances-per-request)
- [56: What rules must a DataLoader batch function follow?](#56-what-rules-must-a-dataloader-batch-function-follow)
- [57: How do you add ETag support to a route by hand?](#57-how-do-you-add-etag-support-to-a-route-by-hand)
- [58: How do you choose Cache-Control values for an endpoint?](#58-how-do-you-choose-cache-control-values-for-an-endpoint)
- [59: How do you use Redis as a cache-aside store in Node.js?](#59-how-do-you-use-redis-as-a-cache-aside-store-in-nodejs)
- [60: What is a cache stampede, and how do you stop it?](#60-what-is-a-cache-stampede-and-how-do-you-stop-it)
- [61: How do you invalidate many cache keys at once?](#61-how-do-you-invalidate-many-cache-keys-at-once)
- [62: How do you tune compression in Express?](#62-how-do-you-tune-compression-in-express)
- [63: How do you stream a large response instead of building it in memory?](#63-how-do-you-stream-a-large-response-instead-of-building-it-in-memory)
- [64: How do you rate limit across several API servers?](#64-how-do-you-rate-limit-across-several-api-servers)
- [65: What is the difference between a fixed window and a token bucket?](#65-what-is-the-difference-between-a-fixed-window-and-a-token-bucket)
- [66: How do you set different limits for different routes?](#66-how-do-you-set-different-limits-for-different-routes)
- [67: How do automatic persisted queries (APQ) work?](#67-how-do-automatic-persisted-queries-apq-work)
- [68: How do you make a GraphQL query cacheable at the CDN?](#68-how-do-you-make-a-graphql-query-cacheable-at-the-cdn)
- [69: How do Relay-style connections help performance?](#69-how-do-relay-style-connections-help-performance)
- [70: How do you limit the cost of a GraphQL query?](#70-how-do-you-limit-the-cost-of-a-graphql-query)
- [71: Why do GraphQL aliases create a performance risk?](#71-why-do-graphql-aliases-create-a-performance-risk)
- [72: How should a GraphQL server handle slow resolvers?](#72-how-should-a-graphql-server-handle-slow-resolvers)
- [73: How do you reuse HTTP connections when your API calls other services?](#73-how-do-you-reuse-http-connections-when-your-api-calls-other-services)
- [74: How does fan-out add tail latency?](#74-how-does-fan-out-add-tail-latency)
- [75: What are hedged requests?](#75-what-are-hedged-requests)
- [76: How do you implement field selection (?fields=) safely?](#76-how-do-you-implement-field-selection-fields-safely)
- [77: What is a read model or denormalized table, and when should you use one?](#77-what-is-a-read-model-or-denormalized-table-and-when-should-you-use-one)
- [78: When should an endpoint return 202 Accepted and run the work in the background?](#78-when-should-an-endpoint-return-202-accepted-and-run-the-work-in-the-background)
- [79: How do you avoid a retry storm?](#79-how-do-you-avoid-a-retry-storm)
- [80: What is a circuit breaker, and how does it help latency?](#80-what-is-a-circuit-breaker-and-how-does-it-help-latency)
- [81: How do you tell whether the database pool is the bottleneck?](#81-how-do-you-tell-whether-the-database-pool-is-the-bottleneck)
- [82: How do you find slow code in a running Node.js API?](#82-how-do-you-find-slow-code-in-a-running-nodejs-api)
- [83: Why can a large JSON.parse slow down every request?](#83-why-can-a-large-jsonparse-slow-down-every-request)
- [84: How do you use EXPLAIN ANALYZE to fix a slow endpoint?](#84-how-do-you-use-explain-analyze-to-fix-a-slow-endpoint)
- [85: What is a covering index, and when does it help?](#85-what-is-a-covering-index-and-when-does-it-help)
- [86: Why is a sort without a matching index slow for paginated lists?](#86-why-is-a-sort-without-a-matching-index-slow-for-paginated-lists)
- [87: What does stale-if-error do, and how does it help?](#87-what-does-stale-if-error-do-and-how-does-it-help)
- [88: How do you cache a serialized response in memory without leaking memory?](#88-how-do-you-cache-a-serialized-response-in-memory-without-leaking-memory)
- [89: How do you build a cache key from query parameters?](#89-how-do-you-build-a-cache-key-from-query-parameters)
- [90: How is a DataLoader cache different from an application cache?](#90-how-is-a-dataloader-cache-different-from-an-application-cache)
- [91: How do you insert many rows efficiently?](#91-how-do-you-insert-many-rows-efficiently)
- [92: What is an idempotency key, and why does it matter for performance?](#92-what-is-an-idempotency-key-and-why-does-it-matter-for-performance)
- [93: How should Node.js keep-alive timeouts match a load balancer?](#93-how-should-nodejs-keep-alive-timeouts-match-a-load-balancer)
- [94: Why are many small API calls slow on mobile networks?](#94-why-are-many-small-api-calls-slow-on-mobile-networks)
- [95: When should you use a materialized view?](#95-when-should-you-use-a-materialized-view)
- [96: How do you cache a response that depends on the user's role?](#96-how-do-you-cache-a-response-that-depends-on-the-users-role)
- [97: How do you choose a default page size and a maximum?](#97-how-do-you-choose-a-default-page-size-and-a-maximum)
- [98: How do you choose between Redis and an in-process cache?](#98-how-do-you-choose-between-redis-and-an-in-process-cache)
- [99: When should you choose GraphQL over REST for performance?](#99-when-should-you-choose-graphql-over-rest-for-performance)
- [100: How do you tell whether a slow endpoint is network, database, or CPU bound?](#100-how-do-you-tell-whether-a-slow-endpoint-is-network-database-or-cpu-bound)

### Advanced Questions (101-150)

- [101: How do you design cache keys for a multi-tenant API?](#101-how-do-you-design-cache-keys-for-a-multi-tenant-api)
- [102: How do surrogate keys (cache tags) help purge a CDN?](#102-how-do-surrogate-keys-cache-tags-help-purge-a-cdn)
- [103: How do GraphQL cache hints work at the field level?](#103-how-do-graphql-cache-hints-work-at-the-field-level)
- [104: What is the difference between a response cache plugin and HTTP caching?](#104-what-is-the-difference-between-a-response-cache-plugin-and-http-caching)
- [105: How do you keep DataLoader batches from breaking SQL limits?](#105-how-do-you-keep-dataloader-batches-from-breaking-sql-limits)
- [106: What performance cost do permission checks add, and how do you batch them?](#106-what-performance-cost-do-permission-checks-add-and-how-do-you-batch-them)
- [107: How do you build a field cost model from real data?](#107-how-do-you-build-a-field-cost-model-from-real-data)
- [108: How does distributed tracing find latency problems?](#108-how-does-distributed-tracing-find-latency-problems)
- [109: How do HTTP/3 and QUIC change API performance?](#109-how-do-http3-and-quic-change-api-performance)
- [110: Why is TLS 0-RTT risky for APIs, and how do you limit it?](#110-why-is-tls-0-rtt-risky-for-apis-and-how-do-you-limit-it)
- [111: How does load shedding protect latency under overload?](#111-how-does-load-shedding-protect-latency-under-overload)
- [112: How do you limit concurrent work in Node.js without a library?](#112-how-do-you-limit-concurrent-work-in-nodejs-without-a-library)
- [113: How do you run a rate limiter across many servers with Redis?](#113-how-do-you-run-a-rate-limiter-across-many-servers-with-redis)
- [114: How do you keep keyset pagination stable when rows change?](#114-how-do-you-keep-keyset-pagination-stable-when-rows-change)
- [115: Why does deep offset pagination get slower, and how do you measure it?](#115-why-does-deep-offset-pagination-get-slower-and-how-do-you-measure-it)
- [116: How do read replicas affect caching and read-after-write consistency?](#116-how-do-read-replicas-affect-caching-and-read-after-write-consistency)
- [117: How does CQRS affect API latency?](#117-how-does-cqrs-affect-api-latency)
- [118: When is write-behind caching risky?](#118-when-is-write-behind-caching-risky)
- [119: What is the trade-off between write-through and cache-aside?](#119-what-is-the-trade-off-between-write-through-and-cache-aside)
- [120: How can a cache poison responses for other users?](#120-how-can-a-cache-poison-responses-for-other-users)
- [121: How do you size an LRU cache by memory and not by item count?](#121-how-do-you-size-an-lru-cache-by-memory-and-not-by-item-count)
- [122: How do you detect and fix event loop starvation?](#122-how-do-you-detect-and-fix-event-loop-starvation)
- [123: How do you use multiple CPU cores with Node.js, and what are the limits?](#123-how-do-you-use-multiple-cpu-cores-with-nodejs-and-what-are-the-limits)
- [124: How do you speed up serialization on a very hot endpoint?](#124-how-do-you-speed-up-serialization-on-a-very-hot-endpoint)
- [125: When is a binary format such as Protocol Buffers worth it over JSON?](#125-when-is-a-binary-format-such-as-protocol-buffers-worth-it-over-json)
- [126: How do you keep compression from using too much CPU on a busy Node.js server?](#126-how-do-you-keep-compression-from-using-too-much-cpu-on-a-busy-nodejs-server)
- [127: Which Node.js HTTP server settings matter under heavy traffic?](#127-which-nodejs-http-server-settings-matter-under-heavy-traffic)
- [128: What makes serverless APIs slow to start, and how do you reduce cold starts?](#128-what-makes-serverless-apis-slow-to-start-and-how-do-you-reduce-cold-starts)
- [129: How do serverless functions exhaust database connections, and how do you fix it?](#129-how-do-serverless-functions-exhaust-database-connections-and-how-do-you-fix-it)
- [130: Why can PgBouncer break prepared statements in node-postgres?](#130-why-can-pgbouncer-break-prepared-statements-in-node-postgres)
- [131: What is the generic plan problem in PostgreSQL prepared statements?](#131-what-is-the-generic-plan-problem-in-postgresql-prepared-statements)
- [132: How do you pass a deadline through several services?](#132-how-do-you-pass-a-deadline-through-several-services)
- [133: Scenario: p99 latency jumped right after a deploy. How do you investigate?](#133-scenario-p99-latency-jumped-right-after-a-deploy-how-do-you-investigate)
- [134: Scenario: one large customer gets slow list responses, but others do not. What do you check?](#134-scenario-one-large-customer-gets-slow-list-responses-but-others-do-not-what-do-you-check)
- [135: Scenario: a GraphQL query takes 8 seconds. How do you find the cause?](#135-scenario-a-graphql-query-takes-8-seconds-how-do-you-find-the-cause)
- [136: Scenario: the cache hit ratio fell from 90 percent to 40 percent. What happened?](#136-scenario-the-cache-hit-ratio-fell-from-90-percent-to-40-percent-what-happened)
- [137: How do you load test an API so the results are useful?](#137-how-do-you-load-test-an-api-so-the-results-are-useful)
- [138: How do you set latency SLOs for an API?](#138-how-do-you-set-latency-slos-for-an-api)
- [139: How do you reduce the cost of data transfer for an API?](#139-how-do-you-reduce-the-cost-of-data-transfer-for-an-api)
- [140: How do you track the infrastructure cost of each request?](#140-how-do-you-track-the-infrastructure-cost-of-each-request)
- [141: When is a backend for frontend (BFF) a performance tool?](#141-when-is-a-backend-for-frontend-bff-a-performance-tool)
- [142: How do you paginate data that changes very often, such as a live feed?](#142-how-do-you-paginate-data-that-changes-very-often-such-as-a-live-feed)
- [143: What are server-sent events (SSE), and what are their performance costs?](#143-what-are-server-sent-events-sse-and-what-are-their-performance-costs)
- [144: How do you compare polling, SSE, and WebSockets for live updates?](#144-how-do-you-compare-polling-sse-and-websockets-for-live-updates)
- [145: How do you move large files without sending the bytes through the API?](#145-how-do-you-move-large-files-without-sending-the-bytes-through-the-api)
- [146: How does the Range header help with large downloads?](#146-how-does-the-range-header-help-with-large-downloads)
- [147: How do you avoid doing an expensive operation twice when clients retry?](#147-how-do-you-avoid-doing-an-expensive-operation-twice-when-clients-retry)
- [148: How do you measure an optimization safely?](#148-how-do-you-measure-an-optimization-safely)
- [149: What do you give up when you add caching?](#149-what-do-you-give-up-when-you-add-caching)
- [150: How would you prioritize API performance work in a large system?](#150-how-would-you-prioritize-api-performance-work-in-a-large-system)

---

# Easy Questions (1-50)

## 1: What does API performance mean?

API performance is how fast and how efficiently an API answers requests. The main measures are latency (the time from request to response), throughput (how many requests the system handles per second), payload size (the bytes sent over the network), and cost (CPU, database load, bandwidth, and third-party fees). Good performance means fast answers for users, and steady answers as traffic grows.

## 2: What is the difference between latency and throughput?

Latency is how long one request takes, usually in milliseconds. Throughput is how many requests the system finishes in a time window, such as requests per second. They are related but not the same. A single fast worker has low latency and low throughput. A busy system with long queues can have high throughput and high latency at the same time. Batching raises throughput but adds waiting time, so tuning one can hurt the other.

## 3: What are over-fetching and under-fetching in REST?

Over-fetching means the endpoint returns more fields or rows than the client needs. That wastes bytes and database work. Under-fetching means one endpoint does not return enough, so the client makes more calls. For example, GET /users/42 may return 60 fields when the screen needs 3 (over-fetching). The screen then calls /users/42/orders and /users/42/avatar (under-fetching). Both add latency and cost.

## 4: Why do APIs need pagination?

Pagination returns a large list in small pages, such as 20 or 50 items at a time. Without it, a request for "all orders" reads every row, turns them into JSON, and sends megabytes over the network. That slows the request, uses memory on both sides, and can time out. Pagination keeps response time and payload size fixed, no matter how big the table gets.

## 5: How does offset pagination work, and what is its main cost?

Offset pagination uses LIMIT and OFFSET. Page 3 with 20 items per page is LIMIT 20 OFFSET 40. It is simple, and clients can jump to any page. The cost is that the database still reads and skips every row before the offset, so later pages get slower. Offset pages can also show duplicates or skip rows when items are inserted or deleted between requests.

```sql
SELECT id, title FROM posts ORDER BY created_at DESC, id DESC LIMIT 20 OFFSET 40;
```

## 6: What is cursor (keyset) pagination?

Cursor pagination asks for the rows that come after a known position, instead of skipping a count. The cursor is usually the sort key of the last row on the previous page, such as created_at plus id. With an index on those columns, the database jumps straight to that point, so page 1,000 costs about the same as page 1. The trade-off is that clients cannot jump to an arbitrary page number.

## 7: What is the N+1 query problem?

N+1 happens when code runs one query to get a list of N items, then runs one more query for each item to get related data. For 100 posts, that is 101 queries. Each query adds a network round trip and database overhead, so the endpoint slows down as N grows. The fix is to load the related data in one query, using a JOIN or a WHERE id = ANY(...) query, or to batch the loads with DataLoader.

```js
// N+1: one query per post
const { rows: posts } = await db.query(
  "SELECT id, author_id FROM posts LIMIT 100",
);
for (const post of posts) {
  const { rows } = await db.query("SELECT id, name FROM users WHERE id = $1", [
    post.author_id,
  ]);
  post.author = rows[0];
}
```

## 8: Why does response size matter for performance?

Every byte has to be serialized on the server, sent over the network, and parsed by the client. On a slow mobile connection, a 500 KB JSON response can take seconds to download, while a 5 KB response takes a small fraction of that. Smaller payloads also use less memory and bandwidth, which lowers cloud egress costs. Size is one of the easiest things to measure and improve.

## 9: What is HTTP response compression?

Compression shrinks the response body before it is sent. The client lists what it accepts in the Accept-Encoding header, and the server replies with a Content-Encoding header such as gzip or br (Brotli). JSON compresses well, often by 70 to 90 percent. The server should set Vary: Accept-Encoding so that caches store the right copy for each client type.

## 10: What does the Cache-Control header do?

Cache-Control tells browsers, proxies, and CDNs whether they may store a response and for how long. For example, Cache-Control: public, max-age=60 lets any cache reuse the response for 60 seconds without asking the server. Caches that reuse responses cut server load and latency. A response with no Cache-Control header has no clear caching rules, so do not rely on the default.

## 11: What is the difference between max-age and s-maxage?

max-age sets how many seconds any cache, including the browser, may reuse a response. s-maxage sets the same limit for shared caches only, such as a CDN or reverse proxy, and it overrides max-age there. A common setup is Cache-Control: max-age=0, s-maxage=300. The CDN keeps the response for 5 minutes, but the browser always asks again.

## 12: What is the difference between no-cache and no-store?

no-cache does not mean "never cache." It means the cache must check with the server before it reuses a stored copy. The server can answer with 304 Not Modified, so the body is not sent again. no-store means nothing may be saved at all, not even on disk. Use no-store for sensitive data such as bank balances. Use no-cache when you want fresh data without downloading unchanged bodies again.

## 13: What is an ETag?

An ETag is a version identifier for a response, often a hash of the body. The server sends it in the ETag header. On the next request, the client sends it back in the If-None-Match header. If the content has not changed, the server replies with 304 Not Modified and no body, which saves bandwidth. Express sends weak ETags for res.send() responses by default.

## 14: How does a 304 Not Modified response save time?

A 304 response has no body, so the client skips downloading and parsing the data. The server still runs the request and compares the ETag, so the saving is on the network and the client, not on all server work. For a large catalog that rarely changes, transfer can drop to almost nothing. The client reuses the copy it already has.

## 15: What is the difference between Last-Modified and ETag?

Both are validators that let clients make conditional requests. Last-Modified is a date, and the client sends it back in If-Modified-Since. ETag is an opaque string, and the client sends it back in If-None-Match. ETag is more precise. It can catch a change within the same second, or a change that did not update the timestamp. When both are present, the server should check If-None-Match first.

## 16: What is the Vary header, and why does it matter for caching?

Vary tells caches which request headers changed the response, so they store a separate copy for each value. Vary: Accept-Encoding keeps gzip and plain copies apart. Without it, a CDN might send a gzip body to a client that cannot read gzip. Be careful with Vary: Cookie or Vary: Authorization. They split the cache into one copy per user and lower the hit rate. Use private or no-store for user-specific data instead.

## 17: How does a CDN help API performance?

A CDN is a set of servers around the world that keep copies of responses. When a response is cached at the edge, the user talks to a nearby server instead of your origin. That cuts latency and origin load. It works best for public GET responses with clear Cache-Control headers. Responses that differ for every user, or that are never reused, gain little from a CDN.

## 18: Why is rate limiting a performance feature?

Rate limiting caps how many requests one client can make in a time window. Without it, one script can use most of your CPU, database connections, or upstream quota, and slow everyone else down. Returning 429 Too Many Requests early costs far less than doing the work. It keeps latency steady for well-behaved clients.

## 19: What does a 429 response with Retry-After tell the client?

429 Too Many Requests means the client sent too many requests. The Retry-After header says how many seconds to wait before trying again, or gives a date. A good client waits that long and then retries with backoff. Without Retry-After, clients often retry right away, which adds load and makes the overload worse.

## 20: What is connection reuse, and why does it speed up APIs?

Opening a new TCP and TLS connection costs one or more round trips before the first request byte is sent. Keep-alive lets a client reuse one connection for many requests. The global fetch in Node.js uses a connection pool, so repeated requests to the same host reuse sockets. Reuse cuts latency, most of all for HTTPS, where the TLS handshake is costly.

## 21: How does GraphQL reduce over-fetching?

In GraphQL, the client lists the exact fields it wants in the query, and the server returns only those fields. One request can also fetch nested related data, which reduces under-fetching. The savings come from the client asking for less. The server still does work for every field requested, and a careless nested query can create new problems, such as N+1.

## 22: What is a GraphQL resolver?

A resolver is a function that returns the value of one field in the schema. The server calls resolvers for each requested field and passes in the parent object. For a field such as Post.author, the resolver runs once for each post in the list. If each call starts its own database query, you get the N+1 problem. Most GraphQL performance work happens in resolvers.

```js
const resolvers = {
  Post: {
    author: (post, args, ctx) => ctx.getUserById(post.authorId),
  },
};
```

## 23: What is DataLoader?

DataLoader is a small library, originally from Facebook, that batches and caches loads. When many resolvers call load(id) during the same tick of the event loop, DataLoader collects the ids and calls your batch function once with all of them. That turns many single-row queries into one query. Results are also cached by key for the life of the loader.

## 24: Why are GraphQL queries often sent as POST, and what does that cost?

Most GraphQL clients send queries as POST requests with a JSON body, so the query text is not in the URL. Browsers and CDNs do not cache POST responses by default, so these queries get no edge caching. A query sent as GET, with the query in the URL, can be cached by CDNs. The server has to allow GET for queries, and it should only do so for reads.

## 25: What is a persisted query?

A persisted query is a query the server already knows by an ID, often a SHA-256 hash of its text. The client sends the short ID instead of the full query text, which cuts request size, especially for large queries. The server can also accept only known queries, which blocks arbitrary and expensive ones. Automatic persisted queries (APQ) let the client send the hash first and the full text only on a miss.

## 26: What are query depth and query complexity, and why do they matter?

Depth is how many levels of nested fields a query asks for. Complexity is a score for the total work. Each field has a cost, and list fields multiply the cost of their children. A query such as users { posts { comments { author { posts } } } } can ask for a huge number of rows if nothing limits it. Servers reject queries above a depth or cost limit before any resolver runs.

## 27: Why should every list field in a GraphQL schema have a limit?

Without a limit, a client can ask for every row in a table through one field. A cap such as a first argument with a maximum of 100 keeps response size and database work bounded. Relay-style connections (first and after arguments) give you this and cursor paging too. The server should clamp the value even when the client asks for more.

## 28: What is a batch endpoint, and when does it help?

A batch endpoint accepts many operations in one HTTP request, such as POST /batch with a list of reads. It cuts the number of round trips, which helps when latency is high, such as on mobile networks. It has costs, though. One slow item holds up the whole response, errors are harder to report per item, and a very large batch can exceed body size limits. Keep batches small and cap the item count.

## 29: Why should outbound HTTP calls have a timeout?

Without a timeout, a slow upstream service can hold your request open for minutes. Connections, memory, and worker slots pile up, and your own API slows down too. The global fetch accepts a signal, and AbortSignal.timeout(ms) creates one that aborts after the given time. Pick the value from the upstream's p99 latency.

```js
const res = await fetch("https://api.example.com/prices", {
  signal: AbortSignal.timeout(800),
});
```

## 30: How do you avoid a waterfall of requests?

A waterfall happens when request B starts only after request A finishes, even though B does not need A's answer. Start independent calls together with Promise.all, or use Promise.allSettled when one failure should not fail the rest. The total time then becomes the slowest call instead of the sum of all the calls.

```js
const [user, orders, prefs] = await Promise.all([
  getUser(id),
  getOrders(id),
  getPreferences(id),
]);
```

## 31: Why is SELECT * slow in API queries?

SELECT * reads every column, including large text or JSON columns the endpoint never returns. It can also stop the database from using an index-only scan, because the query needs columns that are not in the index. Name the columns you need, and load big fields only in the endpoints that use them. Less data read from disk means less memory and less time.

## 32: How does an index speed up an API query?

An index is a sorted structure that lets the database find matching rows without reading the whole table. A query such as WHERE user_id = $1 ORDER BY created_at DESC LIMIT 20 is fast with an index on (user_id, created_at). Without one, the database scans the table and sorts the matches. Check plans with EXPLAIN ANALYZE, and add indexes that match your WHERE and ORDER BY columns.

## 33: What is a connection pool, and what happens when it is too small or too big?

A connection pool keeps database connections open for reuse, so each request does not pay for a new connection. The pool in node-postgres has a max option, which defaults to 10. If the pool is too small, requests wait in a queue for a free connection, and latency goes up. If it is too big, the database gets too many concurrent queries and slows down for everyone.

## 34: What is caching in an API, and what kinds of cache are there?

Caching stores a result so the next request can skip the expensive work. The common layers are the browser cache, the CDN or reverse proxy, an in-process memory cache, and a shared store such as Redis. Each layer has a different scope and speed. Use the layer closest to the user that the data allows, and be clear about who can see the stored copy.

## 35: What is a TTL, and how do you choose one?

TTL, or time to live, is how long a cached value stays valid. A short TTL, such as 30 seconds, keeps data fresh but gives a lower hit rate. A long TTL gives more hits but may serve old data. Pick the value from how fast the data changes and how wrong a stale answer can be. Product prices might need seconds, while a list of countries can use hours.

## 36: What is cache invalidation, and why is it hard?

Invalidation means removing or replacing a cached value when its source changes. It is hard because one change can affect many keys. A user's name may appear in many cached lists, and you have to find all of them. Missing one gives stale data. Many teams combine short TTLs with explicit deletes on write, so a missed delete only causes a short period of stale data.

## 37: Why shouldn't you compress very small responses?

Compression has a CPU cost and some fixed overhead. For a 200 byte response, the compressed output may be no smaller, or the saving may not matter. The compression middleware for Express has a threshold option, which defaults to 1 KB, so smaller responses are sent as they are. Set the threshold to match your typical payload size.

## 38: Why shouldn't you compress images and other files that are already compressed?

JPEG, PNG, WebP, MP4, and ZIP files already use compression, so gzip or Brotli will barely shrink them and will waste CPU. Leave these types out of response compression. Compression pays off for text formats such as JSON, HTML, CSS, and JavaScript. The compression middleware accepts a filter function so you can skip some content types.

## 39: How much does JSON serialization cost, and how do you reduce it?

JSON.stringify and JSON.parse run on the CPU for every request, so big responses take real time. Deeply nested objects cost more than flat lists of small objects. Return fewer fields, avoid sending data nobody reads, and for very hot endpoints cache the serialized string. Fastify's schema-based serializer, fast-json-stringify, is faster than the default for responses with a known shape.

## 40: What is HTTP/2 multiplexing, and why does it matter for APIs?

HTTP/2 sends many requests over one connection at the same time, as separate streams. Under HTTP/1.1, a browser opens a limited number of connections per host, so requests wait in line behind each other. HTTP/2 removes that line at the HTTP level, which helps when a page makes many small API calls. Browsers use HTTP/2 over TLS, and most CDNs and load balancers handle the upgrade for you.

## 41: What is the Server-Timing header?

Server-Timing lets the server report timings for parts of a request, such as db or cache, in a response header. Browser developer tools show these values, so you can see where time goes without a profiler. An example is Server-Timing: db;dur=42, render;dur=8. Use it in staging or behind an auth check, because it can reveal internal details.

## 42: What is the default request body size limit in Express?

express.json() defaults to a 100kb limit. A larger request gets a 413 Payload Too Large error. The limit protects memory, because the body is read and parsed before your handler runs. Raise it only on routes that need it, by passing an option to that route, for example express.json({ limit: '1mb' }).

## 43: Why should a response return only the fields the client needs?

Every extra field adds bytes, serialization time, and sometimes database work to join or compute it. A mobile list view that needs an id, a title, and a thumbnail does not need the full description or the audit fields. You can offer field selection through a query parameter such as ?fields=id,title, or make a separate endpoint for each view. Whichever you choose, check the requested names against an allowlist.

## 44: Why is a total count expensive in paginated APIs?

COUNT(*) on a large table reads many rows or index entries. If you return a total on every page request, the database repeats that work each time. For a table with tens of millions of rows, the count can take longer than the page itself. Many APIs skip the total and return a hasNextPage flag or an estimated count. Return an exact total only where users really need it.

## 45: What is a slow query log?

A slow query log records statements that take longer than a set threshold. In PostgreSQL, you set this with log_min_duration_statement, for example to 200 ms. It shows which queries behind your endpoints are slow, so you do not have to guess. Pair it with EXPLAIN ANALYZE on the slow statements to see whether the plan uses an index.

## 46: How do you measure API latency correctly?

Measure on the server and from the client, and look at percentiles, not just averages. An average hides the slow requests. The 95th and 99th percentiles (p95 and p99) show what your slowest users feel. Record latency per route, and use the route template, such as /users/:id, as the label. Using the full URL with ids in it creates too many metric series.

## 47: What is p95 latency, and why do teams track it?

p95 is the time within which 95 percent of requests finish. If p95 is 300 ms, one request in twenty takes longer. Teams track it because slow requests affect real users, and because a page that calls ten APIs will often wait for the slowest one. An average can look fine while p95 is bad.

## 48: Why are GET responses easier to cache than POST responses?

GET is defined as a safe method, meaning it should not change server state. Because of that, caches can store GET responses and reuse them, keyed by URL, as long as the headers allow it. POST is not expected to be cacheable in normal use, and most caches skip it. That is why reads should use GET and writes should use POST, PUT, PATCH, or DELETE.

## 49: What is head-of-line blocking?

Head-of-line blocking happens when one slow or lost packet holds up everything behind it. In HTTP/1.1, a slow response delays the next response on the same connection. HTTP/2 fixes this at the HTTP level but still has it at the TCP level, since one lost packet stalls all of its streams. HTTP/3 runs over QUIC, which handles each stream on its own.

## 50: What is stale-while-revalidate?

It is a Cache-Control extension that lets a cache serve a stale response right away while it fetches a fresh copy in the background. For example, Cache-Control: max-age=60, stale-while-revalidate=300 means the response is fresh for 60 seconds. For the next 300 seconds, the cache returns the old copy at once and refreshes it. Users get fast answers, and the origin sees one refresh instead of a spike of misses.

# Moderate Questions (51-100)

## 51: How do you build keyset pagination in Express with pg?

Use an index that matches the sort order, and a WHERE clause that compares against the cursor. Fetch limit + 1 rows, so you know whether another page exists without a count query. Build the next cursor from the last row you return. Real code should also handle a malformed cursor with a 400 response instead of a 500.

```js
const express = require("express");
const { Pool } = require("pg");

const app = express();
const db = new Pool({ max: 10 });

app.get("/posts", async (req, res) => {
  const limit = Math.min(Number(req.query.limit) || 20, 100);
  const cursor = req.query.cursor
    ? JSON.parse(Buffer.from(String(req.query.cursor), "base64url").toString())
    : null;

  const params = [];
  let where = "";
  if (cursor) {
    params.push(cursor.createdAt, cursor.id);
    where = "WHERE (created_at, id) < ($1, $2)";
  }
  params.push(limit + 1);

  const { rows } = await db.query(
    `SELECT id, title, created_at FROM posts ${where}
     ORDER BY created_at DESC, id DESC
     LIMIT $${params.length}`,
    params,
  );

  const hasMore = rows.length > limit;
  const page = rows.slice(0, limit);
  const last = page.at(-1);
  const nextCursor = hasMore
    ? Buffer.from(
        JSON.stringify({ createdAt: last.created_at, id: last.id }),
      ).toString("base64url")
    : null;

  res.json({ items: page, nextCursor });
});
```

An index on (created_at DESC, id DESC) makes this query fast.

## 52: How does the Link header help with pagination?

The Link header (RFC 8288) carries the URLs for the next and previous pages, so clients do not have to build them. An example is Link: <https://api.example.com/posts?cursor=abc>; rel="next". GitHub's REST API uses this format. Clients that follow links instead of building cursors can keep working when you change the paging scheme. Some APIs also put the same URLs in the JSON body.

## 53: How do you fix an N+1 query with one IN query?

Load the parent rows first, collect their foreign keys, and fetch all the related rows in one query with WHERE id = ANY($1). Then group the results in memory with a Map. This takes two queries, no matter how many rows the list has. Use it in REST list endpoints where you know the shape of the response in advance.

```js
app.get("/posts", async (req, res) => {
  const { rows: posts } = await db.query(
    "SELECT id, title, author_id FROM posts ORDER BY id DESC LIMIT 20",
  );
  const authorIds = [...new Set(posts.map((p) => p.author_id))];
  const { rows: users } = await db.query(
    "SELECT id, name FROM users WHERE id = ANY($1)",
    [authorIds],
  );
  const byId = new Map(users.map((u) => [u.id, u]));
  res.json(posts.map((p) => ({ ...p, author: byId.get(p.author_id) ?? null })));
});
```

## 54: How does DataLoader batch and cache loads?

When code calls load(key), DataLoader adds the key to a queue and schedules a batch for the end of the current event loop turn. When the batch runs, your batch function receives every key in one array. Results are cached by key for the life of the loader. A second load(key) returns the same promise, so your function does not run again for that key.

## 55: Why should you create DataLoader instances per request?

A loader's cache lives as long as the loader does. If you create one at module scope, every user shares that cache. User A could then read data that was cached while loading for user B, and the cache would grow forever. Creating loaders inside the per-request context keeps the cache short-lived and tied to one user's permissions. In Apollo Server, build the loaders in the context function.

## 56: What rules must a DataLoader batch function follow?

The batch function receives an array of keys and must return a promise for an array of the same length, in the same order. Each position in the result must match the key at the same position. For a missing row, return null or an Error for that key. Returning fewer items, or the wrong order, gives the wrong data to the wrong resolver.

```js
const DataLoader = require("dataloader");

const userLoader = new DataLoader(async (ids) => {
  const { rows } = await db.query(
    "SELECT id, name FROM users WHERE id = ANY($1)",
    [ids],
  );
  const byId = new Map(rows.map((r) => [r.id, r]));
  return ids.map((id) => byId.get(id) ?? null);
});
```

## 57: How do you add ETag support to a route by hand?

Hash the body, set the ETag header, and check req.fresh before you send the body. Express compares the client's If-None-Match value with your ETag and sets the status to 304 when they match. Express already does this for res.send() by default, but manual control helps when you build the body yourself or want a strong ETag.

```js
const crypto = require("node:crypto");

app.get("/catalog", async (req, res) => {
  const body = JSON.stringify(await loadCatalog());
  const hash = crypto.createHash("sha256").update(body).digest("base64url");
  res.set("ETag", `"${hash}"`);
  res.set("Cache-Control", "no-cache");

  if (req.fresh) {
    return res.status(304).end();
  }
  res.type("application/json").send(body);
});
```

## 58: How do you choose Cache-Control values for an endpoint?

Start from how often the data changes and who may see it. Public data that changes rarely can use public with max-age, and s-maxage for a CDN. User-specific data should use private with a short max-age. Sensitive data should use no-store. Add stale-while-revalidate where a slightly old answer is fine. Keep these rules in one middleware, not in each handler, so they stay consistent.

## 59: How do you use Redis as a cache-aside store in Node.js?

Cache-aside means the app checks the cache first. On a miss, it reads the database, stores the result with a TTL, and returns it. Use node-redis v4 or newer and call redis.connect() once at startup. Always set a TTL, so memory use stays bounded and stale keys go away on their own.

```js
const { createClient } = require("redis");

const redis = createClient({ url: process.env.REDIS_URL });
// call redis.connect() once at startup

async function getProduct(id) {
  const key = `product:${id}`;
  const cached = await redis.get(key);
  if (cached !== null) {
    return JSON.parse(cached);
  }

  const product = await loadProductFromDb(id);
  if (product) {
    await redis.set(key, JSON.stringify(product), { EX: 300 });
  }
  return product;
}
```

## 60: What is a cache stampede, and how do you stop it?

A cache stampede, or thundering herd, happens when a popular key expires and many requests miss at the same moment. All of them hit the database. Single-flight fixes this: the first request starts the load, and the rest wait on the same promise. Within one process, a Map of pending promises does the job. Across many processes, use a short Redis lock. Adding random jitter to TTLs also keeps keys from expiring together.

```js
const inFlight = new Map();

function singleFlight(key, loader) {
  if (inFlight.has(key)) {
    return inFlight.get(key);
  }
  const promise = loader().finally(() => inFlight.delete(key));
  inFlight.set(key, promise);
  return promise;
}
```

## 61: How do you invalidate many cache keys at once?

Put a version number in the key. Store a counter such as catalog:version, and build keys like catalog:v7:product:42. Bumping the counter makes every old key unreachable at once. The old keys expire by their TTL. This avoids scanning and deleting keys one by one, and it avoids the KEYS command, which blocks Redis while it runs. Keep TTLs short so old versions do not hold memory for long.

## 62: How do you tune compression in Express?

Use the compression package. Set threshold so tiny bodies are skipped, and a filter so that types that do not compress are skipped too. The compression package uses gzip. For the best ratio, let your CDN or reverse proxy compress with Brotli, and keep Node-level compression for simple setups.

```js
const compression = require("compression");

app.use(
  compression({
    threshold: 1024,
    filter: (req, res) => {
      const type = String(res.getHeader("Content-Type") || "");
      return (
        /json|text|javascript|xml/.test(type) && compression.filter(req, res)
      );
    },
  }),
);
```

## 63: How do you stream a large response instead of building it in memory?

Send rows as they come from the database, instead of loading all of them into an array. Use a cursor-based row stream, such as the pg-query-stream package, and pipe it through a Transform that writes one JSON object per line (NDJSON). Use stream.pipeline so errors and cleanup are handled. Memory use stays flat, and the client can start processing early.

```js
const { pipeline, Transform } = require("node:stream");

app.get("/export", (req, res) => {
  res.type("application/x-ndjson");
  const toLine = new Transform({
    objectMode: true,
    transform(row, _encoding, callback) {
      callback(null, `${JSON.stringify(row)}\n`);
    },
  });
  // rowStream() returns an object stream of rows, for example from pg-query-stream
  pipeline(rowStream(), toLine, res, (err) => {
    if (err) console.error("export failed", err);
  });
});
```

## 64: How do you rate limit across several API servers?

An in-memory counter only sees the requests that hit one process, so each instance would allow its own full limit. Store the counters in a shared store such as Redis. The express-rate-limit package accepts a store option, and the rate-limit-redis package provides a Redis store for it. Count by API key or user id, so every instance counts the same client.

```js
const { rateLimit } = require("express-rate-limit");
const { RedisStore } = require("rate-limit-redis");

const limiter = rateLimit({
  windowMs: 60 * 1000,
  limit: 100,
  standardHeaders: "draft-7",
  legacyHeaders: false,
  store: new RedisStore({
    sendCommand: (...args) => redis.sendCommand(args),
  }),
});

app.use("/api", limiter);
```

## 65: What is the difference between a fixed window and a token bucket?

A fixed window counts requests in set blocks, such as 100 per minute from 12:00:00 to 12:01:00. It is simple, but a client can send 100 requests at 12:00:59 and 100 more at 12:01:00. A token bucket adds tokens at a steady rate up to a maximum, and each request takes one token. Bursts are allowed but limited, so load is smoother. A fixed window needs less state to store.

## 66: How do you set different limits for different routes?

Create a separate limiter for each group of routes, and attach each one to its path. Expensive routes, such as search or export, get lower limits than cheap reads. Count by user or API key when you can, because many users may share one IP behind a NAT or proxy. In Express, set trust proxy correctly. Otherwise every request looks like it came from the proxy.

## 67: How do automatic persisted queries (APQ) work?

The client sends a hash of the query in extensions.persistedQuery, with version 1 and a sha256Hash value, and it leaves out the query text. If the server does not know the hash, it replies with the error code PERSISTED_QUERY_NOT_FOUND. The client then sends the full query along with the hash, once. The server stores it, and later requests are short. With GET requests, the short URLs can be cached.

## 68: How do you make a GraphQL query cacheable at the CDN?

Send the query as a GET request, with query, variables, and extensions in the URL. APQ keeps the URL short. The response needs Cache-Control headers based on the least cacheable field in it, which you can set with cache hints. Responses that depend on the user must be private or skip caching, and that data must never be shared through a public cache. Mutations always stay POST.

## 69: How do Relay-style connections help performance?

Connections use edges and nodes, with first, after, and pageInfo fields. The server caps first, for example at 50, so the client cannot ask for the whole table in one call. Cursors are opaque, so the server can change how it pages without breaking clients. Because the schema makes lists paged, the cost of each list stays bounded.

## 70: How do you limit the cost of a GraphQL query?

Give each field a cost, usually 1. Multiply the cost of a list field by its size argument, such as first. Add up the total, and reject the query if it goes over a budget. The graphql-query-complexity package can do this during validation. Pair it with a depth limit and a cap on aliases. Reject the query before execution, so no resolver runs.

## 71: Why do GraphQL aliases create a performance risk?

Aliases let one query ask for the same field many times under different names. A client can send a thousand aliases of one expensive field, and each alias runs its own resolver. Limit the number of aliases or the total number of fields in the validation step. Count aliased fields in your cost calculation too.

## 72: How should a GraphQL server handle slow resolvers?

Give each request a deadline, and pass an AbortSignal that carries it into fetch calls and database calls inside resolvers. Without this, one slow field keeps the whole response waiting. Set a sensible budget per field, and return an error for that field instead of holding everything. Clients can still render the parts that came back.

## 73: How do you reuse HTTP connections when your API calls other services?

Use one shared client instance rather than creating a new one for each request. The global fetch pools connections per origin, so repeated calls to the same service reuse sockets. For the older http and https modules, create an Agent with keepAlive: true, and set maxSockets so one upstream cannot open too many connections.

## 74: How does fan-out add tail latency?

When a request calls N services in parallel and waits for all of them, the response takes as long as the slowest call. If each call has a 1 percent chance of being slow, the chance that at least one of ten calls is slow is about 10 percent. That is why the p99 of a composed API is much worse than the p99 of any one service. Reduce the fan-out, cache the results, or use hedged requests for reads.

## 75: What are hedged requests?

A hedged request sends a second copy of a read to another replica after a short delay, often at the p95 latency of the first call. The first answer that arrives wins, and the slower copy is cancelled with an AbortSignal. It cuts tail latency, but it adds load. Use it only for idempotent reads, and set a budget, such as no more than 5 percent extra requests.

## 76: How do you implement field selection (?fields=) safely?

Map each allowed field name to its column with an allowlist, and build the SQL column list only from that map. Never put raw query input into SQL. Reject unknown names with a 400 response. A Map is safer than a plain object here, because a name like constructor would match a plain object's built-in property.

```js
const FIELD_COLUMNS = new Map([
  ["id", "id"],
  ["title", "title"],
  ["createdAt", "created_at"],
  ["summary", "summary"],
]);

app.get("/posts", async (req, res) => {
  const requested = String(req.query.fields ?? "id,title").split(",");
  const columns = requested.map((name) => FIELD_COLUMNS.get(name));
  if (columns.some((column) => column === undefined)) {
    return res.status(400).json({ error: "unknown field" });
  }

  const { rows } = await db.query(
    `SELECT ${columns.join(", ")} FROM posts ORDER BY id DESC LIMIT 20`,
  );
  res.json(rows);
});
```

## 77: What is a read model or denormalized table, and when should you use one?

A read model stores data in the shape a screen needs. For example, a table can hold the post, the author name, and the comment count in one row, so the endpoint reads one row instead of joining five tables. The read model is updated on write, through events, triggers, or a background job. Use it when reads are much more common than writes and the join is slow. The costs are extra storage and a sync step that can lag behind the source.

## 78: When should an endpoint return 202 Accepted and run the work in the background?

Use 202 when the work takes seconds or minutes, such as building a report or processing a video. The API queues the job, returns 202 Accepted, and gives a Location header that points to a status resource. The client polls that URL or gets a webhook when the job ends. The API stays fast, workers scale on their own, and the request does not hit a timeout.

```js
// queue is a job queue such as BullMQ
app.post("/reports", async (req, res) => {
  const job = await queue.add("build-report", req.body);
  res.status(202).set("Location", `/reports/${job.id}`).end();
});
```

## 79: How do you avoid a retry storm?

When a dependency is slow, every client retries at the same time. The extra load keeps the dependency down. Use exponential backoff with random jitter, cap the number of attempts, and retry only idempotent calls or calls that carry an idempotency key. A retry budget, such as allowing retries for no more than 10 percent of requests, keeps retries from doubling the load.

```js
async function withRetry(fn, attempts = 3) {
  for (let i = 0; i < attempts; i++) {
    try {
      return await fn();
    } catch (err) {
      if (i === attempts - 1) throw err;
      const ceiling = 100 * 2 ** i;
      await new Promise((resolve) =>
        setTimeout(resolve, Math.random() * ceiling),
      );
    }
  }
}
```

## 80: What is a circuit breaker, and how does it help latency?

A circuit breaker stops calls to a failing dependency for a short time after too many errors. Calls fail at once instead of waiting for a timeout, which frees connections and worker slots. After a cooldown, the breaker lets a few trial calls through, and it closes again when they succeed. The opossum package is one Node.js implementation. Pair the breaker with a timeout, because the breaker only sees calls that finish.

## 81: How do you tell whether the database pool is the bottleneck?

In node-postgres, pool.waitingCount shows clients waiting for a connection, pool.totalCount shows open connections, and pool.idleCount shows idle ones. If waitingCount keeps rising while database CPU is low, the pool is too small. If the database CPU is high, the pool may be too big, or the queries are slow. Time the pool.connect() call too, since long waits there show up as slow endpoints.

## 82: How do you find slow code in a running Node.js API?

Take a CPU profile with node --cpu-prof app.js. It writes a .cpuprofile file that you can open in Chrome DevTools. Measure event loop delay with perf_hooks.monitorEventLoopDelay(), and check heap growth with heap snapshots. Profile under realistic load, because one request on a laptop hides most of the problems.

```js
const { monitorEventLoopDelay } = require("node:perf_hooks");

const histogram = monitorEventLoopDelay({ resolution: 20 });
histogram.enable();

setInterval(() => {
  // values are in nanoseconds
  console.log("p99 event loop delay (ms)", histogram.percentile(99) / 1e6);
  histogram.reset();
}, 10_000);
```

## 83: Why can a large JSON.parse slow down every request?

JSON.parse is synchronous. While it runs on a 20 MB body, the event loop cannot handle any other request. Set a body size limit, avoid parsing data you do not need, and move heavy CPU work to worker_threads. Monitor event loop delay, so you can see when a parse or a serialize call is the cause.

## 84: How do you use EXPLAIN ANALYZE to fix a slow endpoint?

Run EXPLAIN (ANALYZE, BUFFERS) on the exact SQL the endpoint runs, with realistic parameter values. Look for sequential scans on big tables, estimates that differ a lot from actual row counts, and sorts that spill to disk. Then add an index that matches the WHERE and ORDER BY columns, and run the plan again to confirm the change.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, title FROM posts
WHERE author_id = 42
ORDER BY created_at DESC
LIMIT 20;

CREATE INDEX CONCURRENTLY posts_author_created_idx
  ON posts (author_id, created_at DESC);
```

## 85: What is a covering index, and when does it help?

A covering index holds every column a query reads, so PostgreSQL can answer the query from the index alone, which is an index-only scan. From PostgreSQL 11, you can add extra columns that are not part of the search key with INCLUDE. For example, CREATE INDEX ... ON posts (author_id, created_at DESC) INCLUDE (title). This helps hot list endpoints that read a few small columns. Index-only scans depend on the visibility map, so run VACUUM regularly.

## 86: Why is a sort without a matching index slow for paginated lists?

Without an index on the ORDER BY columns, the database reads every matching row, sorts them all, and then keeps the first page. The cost grows with the number of matching rows, not with the page size. With an index in the same order, the database reads only the rows it returns. Check the plan for a Sort node. If one appears on a big table, add the index.

## 87: What does stale-if-error do, and how does it help?

Cache-Control: max-age=60, stale-if-error=86400 lets a cache serve a stale copy when the origin fails, for up to the given number of seconds. Read endpoints stay up during short outages of your backend. Use it only for data that can be a little old, and check that your CDN supports it, since support varies by provider.

## 88: How do you cache a serialized response in memory without leaking memory?

Use an LRU cache with a max size and a TTL, such as lru-cache. A plain Map grows until the process runs out of memory. Store the serialized string, so a cache hit skips JSON.stringify as well as the database.

```js
const { LRUCache } = require("lru-cache");

const cache = new LRUCache({ max: 500, ttl: 60 * 1000 });

app.get("/categories", async (req, res) => {
  let body = cache.get("categories");
  if (body === undefined) {
    body = JSON.stringify(await loadCategories());
    cache.set("categories", body);
  }
  res.type("application/json").send(body);
});
```

## 89: How do you build a cache key from query parameters?

Keep only the parameters the response depends on, and sort them, so that ?a=1&b=2 and ?b=2&a=1 share one cache entry. Unknown parameters should not create new keys, because a client could fill your cache with random values. URLSearchParams can sort for you.

```js
function cacheKey(req) {
  const allowed = ["category", "page", "limit"];
  const params = new URLSearchParams();
  for (const name of allowed) {
    if (req.query[name] !== undefined) {
      params.set(name, String(req.query[name]));
    }
  }
  params.sort();
  return `${req.path}?${params.toString()}`;
}
```

## 90: How is a DataLoader cache different from an application cache?

A DataLoader cache lives for one request. It stops the same key from being loaded twice in one GraphQL operation, and it is discarded when the request ends. An application cache, such as Redis or an LRU, lives across many requests and users, so it saves work between requests. DataLoader is about batching and de-duplicating within a request. An application cache needs TTLs and invalidation.

## 91: How do you insert many rows efficiently?

Use one multi-row INSERT with placeholders, and send a batch of about 500 to 1,000 rows per statement. One round trip per batch is much faster than one per row. PostgreSQL limits a statement to 65,535 bind parameters, so keep batch size times columns under that. For very large loads, use COPY through the pg-copy-streams package.

```js
const values = rows.flatMap((row) => [row.id, row.title]);
const placeholders = rows
  .map((_, i) => `($${i * 2 + 1}, $${i * 2 + 2})`)
  .join(", ");

await db.query(`INSERT INTO posts (id, title) VALUES ${placeholders}`, values);
```

## 92: What is an idempotency key, and why does it matter for performance?

An idempotency key is a client-generated value, sent in an Idempotency-Key header, that marks a POST as one logical operation. If the client retries after a timeout, the server finds the key, returns the stored result, and does not run the work again. This prevents duplicate writes and duplicate expensive jobs. Store keys with a TTL, and lock a key while its first request is still running.

## 93: How should Node.js keep-alive timeouts match a load balancer?

If the load balancer closes idle connections after 60 seconds, and Node closes them after 5 seconds (the default), Node may close a socket while the load balancer is sending a request on it. The client then gets a 502. Set Node's keepAliveTimeout higher than the load balancer's idle timeout, and set headersTimeout a bit above that.

```js
const server = app.listen(3000);
server.keepAliveTimeout = 65_000;
server.headersTimeout = 66_000;
```

## 94: Why are many small API calls slow on mobile networks?

Each call costs at least one round trip, and mobile networks can add 100 ms or more to each one. Ten sequential calls can mean a full second of waiting before the screen renders. Fix this by reducing the number of calls: add an endpoint that returns the data a screen needs in one response, use a batch endpoint, or run the calls in parallel where they do not depend on each other.

## 95: When should you use a materialized view?

A materialized view stores the result of a query as a table that you refresh on a schedule. It suits reports and dashboards that can be a few minutes old and that run heavy joins or aggregations. REFRESH MATERIALIZED VIEW CONCURRENTLY lets reads continue during a refresh, but it needs a unique index on the view. Each refresh costs work, so pick a schedule that matches how fresh the data must be.

## 96: How do you cache a response that depends on the user's role?

Never mark it public. Put the role or the tenant into the cache key, or use Cache-Control: private so only the browser caches it. Add Vary for any header that changes the response. Check that your CDN does not ignore the Authorization or Cookie headers when it decides on a cache key, because a wrong setting can give one user another user's data.

## 97: How do you choose a default page size and a maximum?

Use a default of 20 to 50 items, and cap the maximum at around 100. Measure the payload size of a full page and the query time at the maximum, not just the default. A page that is fast with 20 rows may be slow with 100 rows if each row is large. Enforce the cap on the server, because clients will ask for more than you expect.

## 98: How do you choose between Redis and an in-process cache?

An in-process cache, such as an LRU in memory, is the fastest option, with no network hop. Its problems are that each instance keeps its own copy, and its contents are lost on restart. Redis is shared across instances and survives restarts, but every read costs a network round trip. Use in-process for small, hot, rarely changing data. Use Redis when many instances must see the same values.

## 99: When should you choose GraphQL over REST for performance?

GraphQL helps when clients need different subsets of data, and when a screen would otherwise make many REST calls. REST is simpler to cache at the HTTP level, since each URL is a cache key, and it is simpler to limit, because each route has a known cost. GraphQL moves the cost into resolvers and needs depth limits, cost limits, DataLoader, and persisted queries to stay fast. Neither style is faster by default.

## 100: How do you tell whether a slow endpoint is network, database, or CPU bound?

Break the time into parts. Use Server-Timing or tracing to time the database calls, the upstream calls, and the serialization step separately. If most of the time is in database calls, look at query plans and indexes. If it is in upstream calls, look at parallelism, caching, and timeouts. If the time is in your own code and CPU is high, profile the process. Compare the total with the event loop delay to see whether requests are waiting in line.

# Advanced Questions (101-150)

## 101: How do you design cache keys for a multi-tenant API?

Every key must include the tenant id, and a tenant's data must never be stored under a key another tenant can build. A key like tenant:42:product:7 is safe, while product:7 is not. Give each tenant its own version counter, so one tenant's bulk update does not flush everyone else's cache. Test this with two tenants that share the same resource ids.

## 102: How do surrogate keys (cache tags) help purge a CDN?

A surrogate key is a tag that the origin attaches to a response, such as Surrogate-Key: product-42 category-7. When data changes, the app asks the CDN to purge every response with that tag, instead of listing each URL. This keeps invalidation correct when one record appears on many pages. The header name and purge API depend on the CDN vendor, so check the docs for your provider.

## 103: How do GraphQL cache hints work at the field level?

Each field can say how long its value may be cached and whether it is public or private. In Apollo Server, a resolver can call info.cacheControl.setCacheHint({ maxAge: 60, scope: 'PUBLIC' }). The response's overall Cache-Control is the smallest maxAge across all fields, and it becomes private if any field is private. This lets one slow-changing field in a response not cap caching for the rest, if you mark the fast-changing ones correctly.

## 104: What is the difference between a response cache plugin and HTTP caching?

HTTP caching works in browsers, CDNs, and proxies, and it keys on the URL and headers. A response cache plugin, such as @apollo/server-plugin-response-cache, runs inside the GraphQL server and keys on the query text and variables. It can serve a full response without running resolvers. The plugin needs a shared store such as Redis when you run more than one instance, and it must still respect per-user data.

## 105: How do you keep DataLoader batches from breaking SQL limits?

A very large batch can produce an IN list or an array parameter too big for the database, and PostgreSQL caps a statement at 65,535 bind parameters. Set maxBatchSize on the DataLoader, so it splits big batches into smaller calls. Pick a size that matches your query limits and your typical list sizes. Measure before you raise it, since a huge IN list can also slow the query planner.

## 106: What performance cost do permission checks add, and how do you batch them?

Checking access per item inside a resolver often causes an N+1 problem. Each post checks whether the user can read its author, and each check is a query. Load the permission data in batches with DataLoader, keyed by user and resource type. Cache the result for the rest of the request. Do the check against the batch of ids, not one id at a time.

## 107: How do you build a field cost model from real data?

Start with a default cost for each field, then use tracing to measure the real time of each resolver under load. Give expensive resolvers higher weights, and list fields a multiplier based on the typical list size. Update the weights every few months from production traces, because costs change as the data grows. Log the cost of each query, and alert when a client sends many expensive ones.

## 108: How does distributed tracing find latency problems?

A trace follows one request across the API, the cache, the database, and other services. Each step is a span with a start time and duration. OpenTelemetry creates these spans in Node.js with an instrumentation package. Add the trace id to your logs, so you can match a slow request to its log lines. Sample traces at a rate you can afford, and keep all the slow or failed ones.

## 109: How do HTTP/3 and QUIC change API performance?

QUIC runs over UDP and combines the transport and TLS handshakes, so a new connection can start faster. Each stream is independent, so one lost packet does not stall the others, which removes TCP head-of-line blocking. The gains are biggest on lossy mobile networks. Some networks block or slow UDP, so the client falls back to HTTP/2. Measure with real user data before you assume a gain.

## 110: Why is TLS 0-RTT risky for APIs, and how do you limit it?

0-RTT lets a returning client send its first request in the first round trip, which saves time. The data can be replayed by an attacker, because the server cannot tell a replayed early request from a new one. Allow 0-RTT only for safe, idempotent requests, such as GET for public data. Reject it for POST, PUT, and DELETE. Check how your load balancer or CDN handles this flag.

## 111: How does load shedding protect latency under overload?

When a server is past its capacity, every request gets slower, and the queue grows without limit. Load shedding means the server rejects some requests early, usually with 503 Service Unavailable and a Retry-After header, so the rest finish quickly. Count the requests in progress, and reject when the count passes a limit that you measured under load. Rejecting early costs little, while queued work costs a lot.

```js
const MAX_IN_FLIGHT = 200;
let inFlight = 0;

app.use((req, res, next) => {
  if (inFlight >= MAX_IN_FLIGHT) {
    return res.status(503).set("Retry-After", "1").end();
  }
  inFlight++;
  let released = false;
  const release = () => {
    if (!released) {
      released = true;
      inFlight--;
    }
  };
  res.on("finish", release);
  res.on("close", release);
  next();
});
```

The released flag matters because both finish and close can fire for one response, and the counter must drop only once.

## 112: How do you limit concurrent work in Node.js without a library?

Keep a counter of running tasks and a queue of waiting ones. When a task finishes, start the next one. This protects a database or an upstream API from too many parallel calls. The queue should have a maximum length too, or it becomes an unbounded memory leak under load.

```js
function createLimiter(max) {
  let active = 0;
  const queue = [];

  const next = () => {
    if (active >= max || queue.length === 0) return;
    active++;
    const { task, resolve, reject } = queue.shift();
    task()
      .then(resolve, reject)
      .finally(() => {
        active--;
        next();
      });
  };

  return (task) =>
    new Promise((resolve, reject) => {
      queue.push({ task, resolve, reject });
      next();
    });
}

const limit = createLimiter(10);
const data = await limit(() => fetch(url).then((r) => r.json()));
```

## 113: How do you run a rate limiter across many servers with Redis?

A correct check must read and update the counter in one atomic step, or two servers can both read 99 and both allow the request. Use a Redis Lua script, run with EVAL or EVALSHA, that refills the bucket and takes a token in one call. For a fixed window, INCR plus EXPIRE on the first increment is common, but there is a small race between the two commands, so use MULTI or a script. Keep the script short, because Redis runs it on one thread.

## 114: How do you keep keyset pagination stable when rows change?

Make the sort key unique by adding the primary key as a tiebreaker, so no two rows share a position. The cursor stores the values of the last row, not a row count, so a deleted or inserted row does not shift the page. A new row that sorts before the cursor is simply not shown on the next page, and a new row after it appears at the top when the client refreshes. Document this behavior for clients, since it differs from offset paging.

## 115: Why does deep offset pagination get slower, and how do you measure it?

With OFFSET 100000, the database still reads and discards 100,000 rows before it returns the page. The cost grows with the offset, not with the page size. Compare EXPLAIN (ANALYZE, BUFFERS) for page 1 and for a deep page, and look at the buffers read. If the deep page reads far more buffers, switch to keyset pagination for that endpoint.

## 116: How do read replicas affect caching and read-after-write consistency?

A replica can lag behind the primary by milliseconds, or by seconds under heavy write load. A user who saves a change and then reloads may see the old value from the replica. Send reads that follow a user's own write to the primary for a short window, or track the write's log position and wait for the replica to reach it. Caches have the same issue, so invalidate on write, not only on a timer.

## 117: How does CQRS affect API latency?

CQRS splits writes and reads into different models. The read side can use a denormalized store built for fast queries, such as a table or a search index, so reads become simple lookups. The cost is eventual consistency: the read side updates after the write, sometimes with a delay. Use it where read latency matters more than instant consistency, and where the read patterns are very different from the write patterns.

## 118: When is write-behind caching risky?

Write-behind (write-back) accepts a write into the cache first and saves it to the database later, in a batch. Writes are fast and the database sees fewer writes. The risk is data loss: if the cache node crashes before the flush, the write is gone. Use it only for data you can rebuild, such as view counters or analytics events, and never for payments or orders.

## 119: What is the trade-off between write-through and cache-aside?

Write-through writes to the cache and the database in the same operation, so the cache is always fresh for that key. Writes are slower, since both stores must be updated, and a cache that is written but never read wastes memory. Cache-aside only fills the cache on a read, and it deletes keys on write. It is simpler and uses less memory, but a reader can see old data until the delete or the TTL takes effect.

## 120: How can a cache poison responses for other users?

If the cache key ignores a header or parameter that changes the response, one user's response can be stored and then served to others. For example, an app that reads a Host or X-Forwarded-Host header and builds links from it can have that value cached. Fix this by including every input that changes the response in the key or the Vary header, and by ignoring headers the app does not need.

## 121: How do you size an LRU cache by memory and not by item count?

Items can differ a lot in size, so a count limit does not bound memory. The lru-cache package lets you set maxSize and a sizeCalculation function, so the limit counts bytes. For strings, the length is an approximation. Watch the hit ratio and the process memory together. If the hit ratio is high at a small size, you can keep the cache small.

```js
const { LRUCache } = require("lru-cache");

const cache = new LRUCache({
  maxSize: 50 * 1024 * 1024,
  sizeCalculation: (value) => value.length,
  ttl: 60 * 1000,
});
```

## 122: How do you detect and fix event loop starvation?

Starvation happens when a long synchronous task blocks the event loop, so other requests wait. Detect it with monitorEventLoopDelay and alert on the p99. Fix it by splitting long loops into chunks, and yielding between chunks with setImmediate, so other requests get a turn. Move CPU-heavy work to worker_threads.

```js
function processInChunks(items, handle) {
  let index = 0;
  function run() {
    const end = Math.min(index + 500, items.length);
    for (; index < end; index++) {
      handle(items[index]);
    }
    if (index < items.length) {
      setImmediate(run);
    }
  }
  run();
}
```

## 123: How do you use multiple CPU cores with Node.js, and what are the limits?

A Node.js process runs JavaScript on one thread. The cluster module, or a process manager such as PM2, starts one worker per core, and the workers share the port. The limits are memory and state. Each worker has its own in-process cache, so caches multiply and can go stale. Move shared state to Redis or the database, and count the memory of every worker when you size the host.

```js
const cluster = require("node:cluster");
const os = require("node:os");

if (cluster.isPrimary) {
  for (let i = 0; i < os.availableParallelism(); i++) {
    cluster.fork();
  }
} else {
  require("./server");
}
```

## 124: How do you speed up serialization on a very hot endpoint?

Serialize once and reuse the result, if the data changes rarely. Use a schema-based serializer such as fast-json-stringify, which skips the generic work that JSON.stringify does for unknown shapes. Avoid building large intermediate objects just to drop fields later. Measure the endpoint with the serializer changed, because a small saving per request adds up at high traffic.

## 125: When is a binary format such as Protocol Buffers worth it over JSON?

Protocol Buffers are smaller and faster to parse than JSON, and the schema is checked at build time. They pay off for internal service-to-service calls at high volume, where gRPC is often used. JSON is easier to debug, works in browsers without tooling, and fits public APIs better. Measure the size and CPU of your real payloads first. For most public APIs, gzip or Brotli on JSON is good enough.

## 126: How do you keep compression from using too much CPU on a busy Node.js server?

Let the CDN, load balancer, or reverse proxy do the compression. Those layers can use Brotli at a level tuned for their hardware, and they often cache the compressed copy. If Node has to compress, use a low gzip level for dynamic responses, and skip compression for small or already compressed bodies. Watch the CPU share of the compression function in a profile before you decide.

## 127: Which Node.js HTTP server settings matter under heavy traffic?

Set keepAliveTimeout above the load balancer's idle timeout, as covered earlier. Keep headersTimeout a little higher than keepAliveTimeout, so slow clients do not hold sockets open too long. Raise the file descriptor limit on the host, since every socket uses one. Use server.maxConnections only as a last resort, because a hard cap turns overload into refused connections.

## 128: What makes serverless APIs slow to start, and how do you reduce cold starts?

A cold start means the platform creates a new instance and loads your code before it serves the request. Large bundles, heavy imports, and slow setup code all add time. Keep the bundle small, load only what the handler needs, and create clients such as the database pool outside the handler so warm instances reuse them. Provisioned concurrency or a minimum instance count removes most cold starts, at a price.

## 129: How do serverless functions exhaust database connections, and how do you fix it?

Each function instance opens its own connection pool. When traffic spikes, hundreds of instances can open hundreds of connections, and the database refuses new ones. Keep the pool small per instance, for example max 1 or 2. Put a connection pooler in front of the database, such as PgBouncer, or use a managed proxy such as Amazon RDS Proxy. The pooler shares a small set of real connections across all instances.

## 130: Why can PgBouncer break prepared statements in node-postgres?

In transaction pooling mode, PgBouncer gives a client a different server connection for each transaction. Named prepared statements live on one server connection, so a later statement can land on a connection that does not have them. Older PgBouncer versions do not support named prepared statements in this mode. Newer versions can track them with max_prepared_statements. Check your version, or avoid named statements with the pool.

## 131: What is the generic plan problem in PostgreSQL prepared statements?

After a few executions, PostgreSQL may switch a prepared statement to a generic plan that ignores the actual parameter values. For a column with skewed data, such as one tenant with 90 percent of rows, the generic plan can be far slower than a plan built for each value. Look at the plan with EXPLAIN ANALYZE using the real values. If the generic plan is slow, the fix is usually an index that fits the query, or a query that does not depend on the skewed value.

## 132: How do you pass a deadline through several services?

Set a deadline when the request arrives, and send it on every outgoing call. Each service computes the remaining time, and it passes the shorter timeout to its own calls. Use one clock for the deadline, such as an absolute time that all services agree on, and account for clock skew. Stop work when the deadline has passed, instead of finishing an answer nobody will read.

```js
app.use((req, res, next) => {
  const header = Number(req.get("x-deadline-ms"));
  req.deadline = header > 0 ? header : Date.now() + 2000;
  next();
});

function remainingMs(req) {
  return Math.max(0, req.deadline - Date.now());
}

const upstream = await fetch(url, {
  signal: AbortSignal.timeout(remainingMs(req)),
});
```

Treat a client-sent deadline as a hint, and cap it, so a client cannot ask for an unlimited wait.

## 133: Scenario: p99 latency jumped right after a deploy. How do you investigate?

First compare the p99 by route, to see whether it is one endpoint or all of them. Check whether the deploy changed a query, added a call inside a loop, or removed a cache. Look at the slow query log and the pool wait time. Compare the payload size of the affected route before and after the deploy. If the change is in one place, roll it back or flag it off, then fix it properly after the rollback.

## 134: Scenario: one large customer gets slow list responses, but others do not. What do you check?

Data skew is the most likely cause. Check the row count for that tenant, and run EXPLAIN ANALYZE with their tenant id. A filter that is fast for small tenants may scan a big table for a large one, because the planner picks a plan from average values. Check whether the endpoint runs a total count, and whether a missing index only shows up on the big data set. Add a composite index that starts with the tenant id, and test with that tenant's data.

## 135: Scenario: a GraphQL query takes 8 seconds. How do you find the cause?

Turn on tracing for that query, or log resolver timings, so you see which field takes the time. Check the DataLoader metrics for that request. If the number of database calls grows with the list size, there is an N+1 problem. If one upstream call is slow, look at its timeout and its p99. Check the query cost too, since a very wide query may simply be asking for too much. Add a limit or a cache for the slow field, and keep a regression test on that query.

## 136: Scenario: the cache hit ratio fell from 90 percent to 40 percent. What happened?

Start with the cache keys. A new query parameter, or a key that no longer sorts its parameters, splits one entry into many. Check whether the TTL was shortened or a Vary header was added in the last deploy. Look at evictions, since a cache that is too small for its traffic evicts hot keys. Also check for an invalidation loop, where writes delete keys so often that the cache never fills.

## 137: How do you load test an API so the results are useful?

Use a data set close to production in size, and start with a cold cache and a warm one. Ramp traffic up in steps, and use a constant arrival rate, so slow responses do not reduce the load. Measure p95 and p99, error rate, and the database and CPU use on the server. Test the real endpoints with real auth. The autocannon and k6 tools can both produce these numbers, but a result is only useful if the test matches real traffic.

## 138: How do you set latency SLOs for an API?

Set the goal per endpoint or per group of endpoints, using a percentile, such as "p95 under 300 ms for 99.9 percent of the month." Use the percentile your users feel, not the average. The error budget is the amount of failure the SLO allows. When the budget is used up, the team slows feature work and fixes performance. Review the SLO when the product or the traffic changes.

## 139: How do you reduce the cost of data transfer for an API?

Cut the payload size with compression, field selection, and smaller JSON. Cache public responses at the CDN, so the bytes leave from the edge and not from the origin. Keep services that talk to each other in the same region, since cross-region traffic is billed. Move large files to object storage and serve them through a CDN. Track egress cost per endpoint, so you can see which routes cost the most.

## 140: How do you track the infrastructure cost of each request?

Divide the monthly cost of the API compute, database, cache, and transfer by the number of requests, and track that number over time. Break it down by endpoint or tenant, using tags or request labels. A rise in cost per request can mean a query got slower, a cache stopped working, or a client started calling a heavy endpoint. Put limits or quotas on the most expensive endpoints.

## 141: When is a backend for frontend (BFF) a performance tool?

A BFF is a small API layer built for one client, such as a mobile app or a web page. It calls several internal services in parallel, merges the results, and returns only the fields that screen needs. The client makes one call instead of many, and the BFF can cache the merged result. The cost is one more hop and one more service to run, so it helps most when the client's round trips are the main delay.

## 142: How do you paginate data that changes very often, such as a live feed?

Offset pages shift when new items arrive, so clients see duplicates or gaps. Use a cursor based on a sort key, such as the timestamp and id of the last item. For new items, return a count or a flag, and let the client show a "new items" button that loads them at the top. Avoid re-sorting the whole feed on each request. Cache the first page for a few seconds, since many users ask for it at the same moment.

## 143: What are server-sent events (SSE), and what are their performance costs?

SSE keeps one HTTP response open, with Content-Type text/event-stream, and the server pushes events down it. It is simpler than WebSockets and works through standard HTTP proxies. Each open connection uses memory and a socket on the server, so count the open connections per instance. Proxies can buffer the stream and delay events. In nginx, set proxy_buffering off for the SSE route.

## 144: How do you compare polling, SSE, and WebSockets for live updates?

Polling is simple and cheap to cache. With ETags, a poll that finds no change costs only a 304 response, but the client still pays a round trip for each check. SSE pushes server-to-client events over one long response, which suits feeds and status updates. WebSockets are two-way and fit chat or collaborative editing, but they need more server work to manage. Pick the simplest one that meets the update rate and the latency you need.

## 145: How do you move large files without sending the bytes through the API?

Give the client a presigned URL for object storage, such as an S3 URL created with getSignedUrl from the AWS SDK v3 presigner package. The client uploads or downloads the file straight to storage. The API only creates a short-lived URL, so its CPU, memory, and bandwidth stay free for normal requests. Put a CDN in front of the bucket for downloads that many users repeat.

## 146: How does the Range header help with large downloads?

A client asks for part of a file with Range: bytes=0-1023. The server replies 206 Partial Content, with Content-Range: bytes 0-1023/10240, and sends only those bytes. Video players use this to seek without downloading the whole file. Interrupted downloads can resume from the last byte received. The server advertises support with Accept-Ranges: bytes.

## 147: How do you avoid doing an expensive operation twice when clients retry?

Store the result of a request under its idempotency key when it finishes, and store a lock while it runs. A second request with the same key either waits for the first one to finish, or gets the stored result. Keep the keys and results for a time window that matches your retry behavior, such as 24 hours. Without a lock, two concurrent retries can both run the expensive work.

## 148: How do you measure an optimization safely?

Make the change behind a feature flag, and roll it out to a small share of traffic. Compare p95, p99, error rate, and cost for the old and new paths at the same time, so traffic patterns do not skew the result. Set guardrails, such as an automatic rollback if errors rise. Keep the old path until the new one has run for a full traffic cycle, including the peak hour.

## 149: What do you give up when you add caching?

You give up some freshness, because a cached value can be older than the source. You add memory and cost for the cache itself. You add complexity, since keys, TTLs, and invalidation must be right, and bugs in those are hard to see. Debugging gets harder too, because two users can see different answers for the same request. Add caching where the win is large and the staleness is acceptable, and measure the hit ratio and the errors it causes.

## 150: How would you prioritize API performance work in a large system?

Start with measurement. Rank endpoints by total time spent, which is request count times average latency, not by the worst single request. Fix the quick wins first, such as missing indexes, N+1 queries, oversized payloads, and missing compression. Then add caching and limits where they fit. Architecture changes, such as read models or CQRS, come last, once the simpler fixes are done and the numbers show they are still needed.
