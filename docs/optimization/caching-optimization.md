# Caching Optimization Interview Questions and Answers

_Last updated: December 7, 2026_

This file has 150 questions about caching for performance and cost: 50 easy, 50 moderate and 50 advanced. The focus is on how caching makes pages and APIs faster, how much load it removes from the origin, and how to keep caches fresh without losing those gains. Examples use JavaScript and Node.js, with current Express, node-redis (v4 and later) and Cache Storage APIs.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is caching and why does it make an app faster?](#1-what-is-caching-and-why-does-it-make-an-app-faster)
- [2: What is a cache hit and what is a cache miss?](#2-what-is-a-cache-hit-and-what-is-a-cache-miss)
- [3: What is a cache hit ratio?](#3-what-is-a-cache-hit-ratio)
- [4: What is a TTL in caching?](#4-what-is-a-ttl-in-caching)
- [5: Where can caching happen in a web request?](#5-where-can-caching-happen-in-a-web-request)
- [6: What is the browser HTTP cache?](#6-what-is-the-browser-http-cache)
- [7: What does the Cache-Control header do?](#7-what-does-the-cache-control-header-do)
- [8: What does max-age mean in Cache-Control?](#8-what-does-max-age-mean-in-cache-control)
- [9: What is the difference between no-cache and no-store?](#9-what-is-the-difference-between-no-cache-and-no-store)
- [10: What is an ETag?](#10-what-is-an-etag)
- [11: What is the Last-Modified header used for?](#11-what-is-the-last-modified-header-used-for)
- [12: What is a 304 Not Modified response?](#12-what-is-a-304-not-modified-response)
- [13: Why should static assets with hashed file names get long cache times?](#13-why-should-static-assets-with-hashed-file-names-get-long-cache-times)
- [14: What does the immutable directive do?](#14-what-does-the-immutable-directive-do)
- [15: What is the difference between public and private cache?](#15-what-is-the-difference-between-public-and-private-cache)
- [16: What is a CDN and how does caching help it?](#16-what-is-a-cdn-and-how-does-caching-help-it)
- [17: What is a cache key?](#17-what-is-a-cache-key)
- [18: How do query strings affect caching?](#18-how-do-query-strings-affect-caching)
- [19: What is the Vary header?](#19-what-is-the-vary-header)
- [20: Why do cookies make caching harder?](#20-why-do-cookies-make-caching-harder)
- [21: What is server-side caching in a Node.js app?](#21-what-is-server-side-caching-in-a-nodejs-app)
- [22: How can a plain JavaScript Map be used as a cache?](#22-how-can-a-plain-javascript-map-be-used-as-a-cache)
- [23: What is an LRU cache?](#23-what-is-an-lru-cache)
- [24: How would you add a size limit and TTL to an in-memory cache in Node.js?](#24-how-would-you-add-a-size-limit-and-ttl-to-an-in-memory-cache-in-nodejs)
- [25: What is Redis and why is it used as a cache?](#25-what-is-redis-and-why-is-it-used-as-a-cache)
- [26: How do you store and read a value in Redis from Node.js?](#26-how-do-you-store-and-read-a-value-in-redis-from-nodejs)
- [27: Why should you create one Redis client and reuse it?](#27-why-should-you-create-one-redis-client-and-reuse-it)
- [28: What is the write-through caching pattern?](#28-what-is-the-write-through-caching-pattern)
- [29: What is the write-behind caching pattern?](#29-what-is-the-write-behind-caching-pattern)
- [30: What is the cache-aside pattern?](#30-what-is-the-cache-aside-pattern)
- [31: How would you write a cache-aside read in Node.js?](#31-how-would-you-write-a-cache-aside-read-in-nodejs)
- [32: Why is cache invalidation considered hard?](#32-why-is-cache-invalidation-considered-hard)
- [33: What are the main ways to keep a cache fresh?](#33-what-are-the-main-ways-to-keep-a-cache-fresh)
- [34: What is a versioned cache key?](#34-what-is-a-versioned-cache-key)
- [35: How do you delete a cache key in Redis?](#35-how-do-you-delete-a-cache-key-in-redis)
- [36: Why is KEYS a bad command to use on a production Redis server?](#36-why-is-keys-a-bad-command-to-use-on-a-production-redis-server)
- [37: What is the difference between GET and MGET in Redis?](#37-what-is-the-difference-between-get-and-mget-in-redis)
- [38: What does a CDN purge do?](#38-what-does-a-cdn-purge-do)
- [39: Why should cache TTLs match how often data changes?](#39-why-should-cache-ttls-match-how-often-data-changes)
- [40: What is a cache warm-up?](#40-what-is-a-cache-warm-up)
- [41: What is a cold cache?](#41-what-is-a-cold-cache)
- [42: How can gzip or Brotli compression improve caching?](#42-how-can-gzip-or-brotli-compression-improve-caching)
- [43: What is the cost of storing large objects in Redis?](#43-what-is-the-cost-of-storing-large-objects-in-redis)
- [44: How do you serialize data for a Redis cache?](#44-how-do-you-serialize-data-for-a-redis-cache)
- [45: Should you cache entire HTML pages or only data?](#45-should-you-cache-entire-html-pages-or-only-data)
- [46: What is cache stampede or thundering herd in simple terms?](#46-what-is-cache-stampede-or-thundering-herd-in-simple-terms)
- [47: How does caching reduce cost in a cloud setup?](#47-how-does-caching-reduce-cost-in-a-cloud-setup)
- [48: What is the difference between a browser cache and an app cache?](#48-what-is-the-difference-between-a-browser-cache-and-an-app-cache)
- [49: What is a service worker in relation to caching?](#49-what-is-a-service-worker-in-relation-to-caching)
- [50: What is the Cache Storage API?](#50-what-is-the-cache-storage-api)

### Moderate Questions (51-100)

- [51: What happens with cache-aside when the data is updated?](#51-what-happens-with-cache-aside-when-the-data-is-updated)
- [52: Why is deleting the cache key better than updating it on write?](#52-why-is-deleting-the-cache-key-better-than-updating-it-on-write)
- [53: What is a race condition in cache-aside, and how do you reduce it?](#53-what-is-a-race-condition-in-cache-aside-and-how-do-you-reduce-it)
- [54: What is read-through caching?](#54-what-is-read-through-caching)
- [55: How do you build a simple read-through wrapper in Node.js?](#55-how-do-you-build-a-simple-read-through-wrapper-in-nodejs)
- [56: What is stale-while-revalidate?](#56-what-is-stale-while-revalidate)
- [57: What is stale-if-error?](#57-what-is-stale-if-error)
- [58: What is a cache stampede and how does single-flight help?](#58-what-is-a-cache-stampede-and-how-does-single-flight-help)
- [59: How do you implement single-flight in Node.js?](#59-how-do-you-implement-single-flight-in-nodejs)
- [60: Why does single-flight not solve the stampede across several app servers?](#60-why-does-single-flight-not-solve-the-stampede-across-several-app-servers)
- [61: How do you use a Redis lock to prevent a stampede across servers?](#61-how-do-you-use-a-redis-lock-to-prevent-a-stampede-across-servers)
- [62: Why is the release step of a Redis lock tricky?](#62-why-is-the-release-step-of-a-redis-lock-tricky)
- [63: What is probabilistic early expiration?](#63-what-is-probabilistic-early-expiration)
- [64: How is probabilistic early expiration coded?](#64-how-is-probabilistic-early-expiration-coded)
- [65: What is TTL jitter and why use it?](#65-what-is-ttl-jitter-and-why-use-it)
- [66: What is negative caching?](#66-what-is-negative-caching)
- [67: How do you cache a null result without confusing it with a miss?](#67-how-do-you-cache-a-null-result-without-confusing-it-with-a-miss)
- [68: What is a hot key?](#68-what-is-a-hot-key)
- [69: How can you handle hot keys with an in-process cache?](#69-how-can-you-handle-hot-keys-with-an-in-process-cache)
- [70: What is a multi-level cache?](#70-what-is-a-multi-level-cache)
- [71: How do you invalidate an in-process cache across many servers?](#71-how-do-you-invalidate-an-in-process-cache-across-many-servers)
- [72: How do you design good cache keys?](#72-how-do-you-design-good-cache-keys)
- [73: What is the risk of putting user-specific data into a shared cache key?](#73-what-is-the-risk-of-putting-user-specific-data-into-a-shared-cache-key)
- [74: What is a Vary explosion?](#74-what-is-a-vary-explosion)
- [75: Why should you cache a response with Cache-Control private for a single user?](#75-why-should-you-cache-a-response-with-cache-control-private-for-a-single-user)
- [76: What is an ETag weak validator and when is it used?](#76-what-is-an-etag-weak-validator-and-when-is-it-used)
- [77: How do you set Cache-Control on an Express route?](#77-how-do-you-set-cache-control-on-an-express-route)
- [78: Why does caching an API response with ETag save bandwidth but not a round trip?](#78-why-does-caching-an-api-response-with-etag-save-bandwidth-but-not-a-round-trip)
- [79: How do you make an Express endpoint compute an ETag from its data?](#79-how-do-you-make-an-express-endpoint-compute-an-etag-from-its-data)
- [80: What is the difference between max-age and s-maxage?](#80-what-is-the-difference-between-max-age-and-s-maxage)
- [81: What is a surrogate key in CDN caching?](#81-what-is-a-surrogate-key-in-cdn-caching)
- [82: What is the difference between a service worker cache-first and network-first strategy?](#82-what-is-the-difference-between-a-service-worker-cache-first-and-network-first-strategy)
- [83: How do you write a cache-first service worker fetch handler?](#83-how-do-you-write-a-cache-first-service-worker-fetch-handler)
- [84: How do you write a stale-while-revalidate service worker handler?](#84-how-do-you-write-a-stale-while-revalidate-service-worker-handler)
- [85: Why must a service worker clone a response before putting it in the cache?](#85-why-must-a-service-worker-clone-a-response-before-putting-it-in-the-cache)
- [86: What is precaching in a service worker?](#86-what-is-precaching-in-a-service-worker)
- [87: Why can a service worker update be slow to reach users?](#87-why-can-a-service-worker-update-be-slow-to-reach-users)
- [88: How should you clean up old caches in a service worker?](#88-how-should-you-clean-up-old-caches-in-a-service-worker)
- [89: What are the storage limits for Cache Storage?](#89-what-are-the-storage-limits-for-cache-storage)
- [90: How do you memoize an async function in Node.js without caching rejected promises?](#90-how-do-you-memoize-an-async-function-in-nodejs-without-caching-rejected-promises)
- [91: What is a memory leak risk with an in-process cache?](#91-what-is-a-memory-leak-risk-with-an-in-process-cache)
- [92: How does a large in-memory cache affect garbage collection in Node.js?](#92-how-does-a-large-in-memory-cache-affect-garbage-collection-in-nodejs)
- [93: How do you cache results of a database query in Redis without caching stale data after a write?](#93-how-do-you-cache-results-of-a-database-query-in-redis-without-caching-stale-data-after-a-write)
- [94: Why is caching in the application better than caching in a database for some reads?](#94-why-is-caching-in-the-application-better-than-caching-in-a-database-for-some-reads)
- [95: What is the difference between using Redis for caching and using it as a database?](#95-what-is-the-difference-between-using-redis-for-caching-and-using-it-as-a-database)
- [96: How do you choose between Redis eviction policies?](#96-how-do-you-choose-between-redis-eviction-policies)
- [97: How do you check the cache hit ratio in Redis?](#97-how-do-you-check-the-cache-hit-ratio-in-redis)
- [98: What is a cache hit ratio dashboard and what should it show?](#98-what-is-a-cache-hit-ratio-dashboard-and-what-should-it-show)
- [99: How do you reduce the cost of Redis round trips when loading many keys?](#99-how-do-you-reduce-the-cost-of-redis-round-trips-when-loading-many-keys)
- [100: How do you make cache calls fail fast so a slow cache does not slow the whole app?](#100-how-do-you-make-cache-calls-fail-fast-so-a-slow-cache-does-not-slow-the-whole-app)

### Advanced Questions (101-150)

- [101: How do you calculate the average latency with a cache?](#101-how-do-you-calculate-the-average-latency-with-a-cache)
- [102: Why does the hit ratio matter more than the average cache speed?](#102-why-does-the-hit-ratio-matter-more-than-the-average-cache-speed)
- [103: How does a cache reduce database load in numbers?](#103-how-does-a-cache-reduce-database-load-in-numbers)
- [104: What is the working set and why does it matter for cache size?](#104-what-is-the-working-set-and-why-does-it-matter-for-cache-size)
- [105: What is Zipf's law and how does it apply to caching?](#105-what-is-zipfs-law-and-how-does-it-apply-to-caching)
- [106: What is the difference between LRU and LFU?](#106-what-is-the-difference-between-lru-and-lfu)
- [107: What is TinyLFU and why do modern caches use it?](#107-what-is-tinylfu-and-why-do-modern-caches-use-it)
- [108: What is scan resistance in a cache?](#108-what-is-scan-resistance-in-a-cache)
- [109: How would you size a Redis cache for a target hit ratio?](#109-how-would-you-size-a-redis-cache-for-a-target-hit-ratio)
- [110: How do you estimate the memory needed for a Redis cache?](#110-how-do-you-estimate-the-memory-needed-for-a-redis-cache)
- [111: What is a big key in Redis and why is it a problem?](#111-what-is-a-big-key-in-redis-and-why-is-it-a-problem)
- [112: How do you find big keys in a running Redis?](#112-how-do-you-find-big-keys-in-a-running-redis)
- [113: What is a Redis hash slot and why does it matter for cache clusters?](#113-what-is-a-redis-hash-slot-and-why-does-it-matter-for-cache-clusters)
- [114: Why does a hash tag help and what is its risk?](#114-why-does-a-hash-tag-help-and-what-is-its-risk)
- [115: How does Redis read scaling work with replicas, and what is the cache risk?](#115-how-does-redis-read-scaling-work-with-replicas-and-what-is-the-cache-risk)
- [116: How should you think about replication lag for cache invalidation?](#116-how-should-you-think-about-replication-lag-for-cache-invalidation)
- [117: How does caching interact with a CDN's origin shield?](#117-how-does-caching-interact-with-a-cdns-origin-shield)
- [118: What is request collapsing at the CDN?](#118-what-is-request-collapsing-at-the-cdn)
- [119: What is the risk of a cache purge storm?](#119-what-is-the-risk-of-a-cache-purge-storm)
- [120: How do you protect the origin from a cache outage?](#120-how-do-you-protect-the-origin-from-a-cache-outage)
- [121: How does a cache affect the p99 latency of an app?](#121-how-does-a-cache-affect-the-p99-latency-of-an-app)
- [122: How do you measure the real benefit of a cache?](#122-how-do-you-measure-the-real-benefit-of-a-cache)
- [123: Why can a cache make a fast endpoint slower?](#123-why-can-a-cache-make-a-fast-endpoint-slower)
- [124: How do you design a cache key for a multi-tenant SaaS app?](#124-how-do-you-design-a-cache-key-for-a-multi-tenant-saas-app)
- [125: What is noisy neighbor risk in a shared cache?](#125-what-is-noisy-neighbor-risk-in-a-shared-cache)
- [126: How does a cache eviction storm happen?](#126-how-does-a-cache-eviction-storm-happen)
- [127: How do you protect against cache penetration attacks?](#127-how-do-you-protect-against-cache-penetration-attacks)
- [128: How does a Bloom filter help a cache?](#128-how-does-a-bloom-filter-help-a-cache)
- [129: What is cache poisoning in HTTP caching?](#129-what-is-cache-poisoning-in-http-caching)
- [130: Why is an unkeyed input a security and performance risk?](#130-why-is-an-unkeyed-input-a-security-and-performance-risk)
- [131: How do you handle cache consistency across regions?](#131-how-do-you-handle-cache-consistency-across-regions)
- [132: How do you choose between strong and eventual consistency for cached data?](#132-how-do-you-choose-between-strong-and-eventual-consistency-for-cached-data)
- [133: What is cache versioning with a generation counter, and how does it scale?](#133-what-is-cache-versioning-with-a-generation-counter-and-how-does-it-scale)
- [134: What is the cost of fine-grained invalidation with many dependent keys?](#134-what-is-the-cost-of-fine-grained-invalidation-with-many-dependent-keys)
- [135: How does cache warming scale for a large site?](#135-how-does-cache-warming-scale-for-a-large-site)
- [136: How do you avoid a stampede when many cache keys expire at the same time?](#136-how-do-you-avoid-a-stampede-when-many-cache-keys-expire-at-the-same-time)
- [137: What is a background refresh cache and when would you use it?](#137-what-is-a-background-refresh-cache-and-when-would-you-use-it)
- [138: How do you use Next.js style incremental static regeneration as a caching model?](#138-how-do-you-use-nextjs-style-incremental-static-regeneration-as-a-caching-model)
- [139: What is a cache-control strategy for a page with both shared and personal parts?](#139-what-is-a-cache-control-strategy-for-a-page-with-both-shared-and-personal-parts)
- [140: How does compression tradeoff change with cache size and CPU cost?](#140-how-does-compression-tradeoff-change-with-cache-size-and-cpu-cost)
- [141: What is a cache admission policy and why not admit every value?](#141-what-is-a-cache-admission-policy-and-why-not-admit-every-value)
- [142: What is the cost model for choosing between an app cache and Redis?](#142-what-is-the-cost-model-for-choosing-between-an-app-cache-and-redis)
- [143: How would you benchmark a cache policy change safely?](#143-how-would-you-benchmark-a-cache-policy-change-safely)
- [144: What metrics would you alert on for a production cache?](#144-what-metrics-would-you-alert-on-for-a-production-cache)
- [145: How does a deploy change cache behavior?](#145-how-does-a-deploy-change-cache-behavior)
- [146: How do you handle a cache schema change without a full flush?](#146-how-do-you-handle-a-cache-schema-change-without-a-full-flush)
- [147: What is the cost of JSON serialization on the hot path?](#147-what-is-the-cost-of-json-serialization-on-the-hot-path)
- [148: How does caching interact with garbage collection and memory fragmentation in Redis?](#148-how-does-caching-interact-with-garbage-collection-and-memory-fragmentation-in-redis)
- [149: How do you design a fallback when the cache and the database are both slow?](#149-how-do-you-design-a-fallback-when-the-cache-and-the-database-are-both-slow)
- [150: How would you explain caching strategy for a high-traffic product page to a team?](#150-how-would-you-explain-caching-strategy-for-a-high-traffic-product-page-to-a-team)

---

# Easy Questions (1-50)

## 1: What is caching and why does it make an app faster?

A cache keeps a copy of data that is slow to produce, such as a database query result or a rendered page, in a place that is faster to read. The next request reads the copy instead of doing the slow work again. Caching helps most when the same data is requested many times and changes rarely.

## 2: What is a cache hit and what is a cache miss?

A cache hit means the requested data was found in the cache, so the slow source was not touched. A cache miss means the data was not there, so the app must fetch it from the origin, usually a database or an API, and often store it for next time.

## 3: What is a cache hit ratio?

The hit ratio is the number of hits divided by the total number of lookups. If 900 of 1,000 requests are served from the cache, the hit ratio is 90 percent. A higher ratio means fewer trips to the origin, which lowers latency, server load and cost.

## 4: What is a TTL in caching?

TTL stands for time to live. It is how long a cached value is considered fresh. After the TTL passes, the entry expires and the next request must load a new value. Short TTLs keep data fresh but lower the hit ratio. Long TTLs raise the hit ratio but can serve old data.

## 5: Where can caching happen in a web request?

Caching can happen in many places along the path: the browser, a CDN edge node, a reverse proxy such as Nginx, the application process memory, a shared cache such as Redis, and the database itself with its buffer pool. Each layer removes a different kind of work, and the closest layer to the user is usually the fastest.

## 6: What is the browser HTTP cache?

The browser HTTP cache stores responses such as scripts, styles, images and API responses on the user's device. When the response is still fresh, the browser uses it without sending any request to the server. This removes network time completely for that resource.

## 7: What does the Cache-Control header do?

Cache-Control is a response header that tells browsers, proxies and CDNs whether they may store a response and for how long. For example, `Cache-Control: public, max-age=300` lets any cache keep the response for 300 seconds. It is the main tool for controlling HTTP caching.

## 8: What does max-age mean in Cache-Control?

max-age sets the number of seconds a response can be reused without checking with the server again. `max-age=0` means the response is stale right away, so the browser must revalidate it before use. max-age is counted from the time the response was received.

## 9: What is the difference between no-cache and no-store?

no-cache lets the browser store the response, but it must check with the server before every reuse. no-store tells caches not to save the response at all. Use no-store for sensitive data such as bank pages. Use no-cache when you want the speed of a check instead of a full download on every request.

## 10: What is an ETag?

An ETag is a version identifier that the server sends with a response, often a hash of the body. On the next request, the browser sends it back in an If-None-Match header. If the content has not changed, the server replies with 304 Not Modified and no body, which saves bandwidth.

## 11: What is the Last-Modified header used for?

Last-Modified gives the date when the resource last changed. The browser sends it back in If-Modified-Since on the next request. If the file is unchanged, the server responds with 304. It is a simpler form of revalidation than ETag, but it only has one-second precision.

## 12: What is a 304 Not Modified response?

A 304 response means the cached copy is still valid. The server sends only headers, not the body. The browser then uses its stored copy. This saves bandwidth and time, but the browser still made a network round trip, so it is slower than a fresh cache hit.

## 13: Why should static assets with hashed file names get long cache times?

A file name with a content hash, such as app.3f9a1c.js, changes whenever the content changes. Because the URL changes, old copies can never be wrongly reused. This makes it safe to use a long max-age, such as one year, together with the immutable directive.

## 14: What does the immutable directive do?

immutable tells the browser that the response will not change during its freshness period. The browser then does not send a revalidation request when the user reloads the page. It is useful only for URLs that never change, like hashed assets.

## 15: What is the difference between public and private cache?

public means any cache, including shared CDN and proxy caches, may store the response. private means only the user's own browser may store it. Use private for responses that contain data specific to one user, so a shared cache does not serve it to someone else.

## 16: What is a CDN and how does caching help it?

A CDN is a network of servers placed close to users around the world. It stores copies of responses at edge locations. A user in Berlin gets a file from a nearby edge instead of a server in another continent. This cuts latency and takes most of the load off the origin server.

## 17: What is a cache key?

A cache key is the value a cache uses to find an entry. For a simple HTTP response, it is usually the method plus the full URL. Two requests with the same cache key can get the same stored response. A poor key choice causes either wrong data or a low hit ratio.

## 18: How do query strings affect caching?

Most caches treat each unique query string as a different URL. So /products?page=2 and /products?page=3 are cached separately. Tracking parameters such as utm_source can create many useless copies of the same page. Remove or ignore such parameters where the cache allows it to raise the hit ratio.

## 19: What is the Vary header?

Vary lists the request headers that affect the response, such as Accept-Encoding or Accept-Language. A cache stores a separate copy for each combination of those header values. Without Vary, a cache may serve a gzip response to a client that cannot read it, or a French page to an English user.

## 20: Why do cookies make caching harder?

Many caches skip shared caching when a request has cookies, because the response may depend on the user. Adding a cookie-based value, such as a session id, to a page can make the whole page uncacheable at the CDN. Keep personal data out of pages that should be shared and cached.

## 21: What is server-side caching in a Node.js app?

Server-side caching means the app stores results in its own memory or in an external store like Redis. For example, the app can save the result of an expensive function for 60 seconds. The next call returns the stored value without running the function again.

## 22: How can a plain JavaScript Map be used as a cache?

A Map can store key and value pairs in memory with fast lookups. You check for the key, return the value if it exists, and compute and store it if not. A plain Map has no size limit or expiry, so it can grow until the process runs out of memory. Use it only for small, fixed sets of keys.

## 23: What is an LRU cache?

LRU means least recently used. An LRU cache has a maximum size. When it is full, it removes the entry that was used longest ago to make room for a new one. It is a common and simple eviction policy because recently used data is often needed again soon.

## 24: How would you add a size limit and TTL to an in-memory cache in Node.js?

You can use the lru-cache package, which supports both a maximum item count and a time to live. Here is a short example.

```js
import { LRUCache } from "lru-cache";

const cache = new LRUCache({
  max: 500, // keep at most 500 entries
  ttl: 1000 * 60, // each entry lives for 60 seconds
});

cache.set("user:42", { name: "Ana" });
console.log(cache.get("user:42")); // { name: 'Ana' }
```

## 25: What is Redis and why is it used as a cache?

Redis is an in-memory data store that reads and writes in microseconds to a few milliseconds over the network. It supports TTLs on keys and many data types. Many apps place Redis between the app servers and the database, so several app instances can share one cache.

## 26: How do you store and read a value in Redis from Node.js?

With node-redis version 4 or later, you connect once and reuse the client. Use SET with the EX option for a TTL in seconds, and GET to read it. GET returns null when the key does not exist or has expired.

```js
import { createClient } from "redis";

const redis = createClient({ url: "redis://localhost:6379" });
await redis.connect();

await redis.set("product:1", JSON.stringify({ id: 1, price: 20 }), { EX: 300 });
const raw = await redis.get("product:1");
const product = raw === null ? null : JSON.parse(raw);
```

## 27: Why should you create one Redis client and reuse it?

Opening a new connection costs time and uses server resources. A single long-lived client, or a connection pool, keeps each request fast. Creating a client per request adds a TCP and possibly TLS handshake to every cache lookup, which can be slower than the database call you wanted to avoid.

## 28: What is the write-through caching pattern?

In write-through, every write goes to the cache and the database at the same time, and the write finishes only when both are done. Reads are then fast and usually fresh. The cost is that every write is slower, and rarely read data also fills the cache.

## 29: What is the write-behind caching pattern?

Write-behind writes to the cache first and saves to the database later, often in batches. Writes are very fast. The risk is data loss if the cache fails before the data reaches the database. It fits counters and logs better than payments or orders.

## 30: What is the cache-aside pattern?

In cache-aside, the application owns the cache. On a read, it checks the cache first. On a miss, it loads from the database, stores the result in the cache, and returns it. On a write, it updates the database and then removes or refreshes the cache entry. It is the most common pattern because only data that is actually read gets cached.

## 31: How would you write a cache-aside read in Node.js?

The code checks Redis, returns the value if found, and otherwise loads it from the database and stores it with a TTL. The db object below stands in for any data access layer.

```js
async function getProduct(id) {
  const key = `product:v1:${id}`;

  const cached = await redis.get(key);
  if (cached !== null) {
    return JSON.parse(cached);
  }

  const product = await db.products.findById(id);
  if (product) {
    await redis.set(key, JSON.stringify(product), { EX: 300 });
  }
  return product;
}
```

## 32: Why is cache invalidation considered hard?

The cache holds a copy, so every change in the source must reach every copy. Missed updates cause stale data, and invalidating too often wipes out the speed gain. Problems also appear with concurrent writes, failed deletes and multiple cache layers. This is why the saying goes that cache invalidation is one of the two hard problems in computer science.

## 33: What are the main ways to keep a cache fresh?

The main ways are TTL expiry, explicit deletion on write, updating the cached value on write, and versioned keys. Many systems combine them, for example a short TTL as a safety net plus deletion on write for the important paths.

## 34: What is a versioned cache key?

A versioned key includes a version number or a timestamp, such as product:v3:42. To invalidate, you increase the version in the code or in a stored counter. Old entries are never read again and expire on their own. This avoids deleting many keys one by one.

## 35: How do you delete a cache key in Redis?

Use DEL or UNLINK with the key name. In node-redis, `await redis.del('product:1')` works. UNLINK removes the key in a background thread, so it is better for large values because it does not block the Redis server while freeing memory.

## 36: Why is KEYS a bad command to use on a production Redis server?

KEYS scans every key in the database in a single blocking call. On a large dataset it can freeze Redis for a long time, and every other client waits. To find keys by pattern, use SCAN, which returns keys in small batches and does not block.

## 37: What is the difference between GET and MGET in Redis?

GET reads one key per round trip. MGET reads many keys in a single command and returns an array with null for each missing key. Fetching 100 keys with MGET costs one network round trip, which is much faster than 100 separate GET calls.

## 38: What does a CDN purge do?

A purge asks CDN edge servers to remove a cached response before its TTL ends. The next request then goes to the origin and gets fresh content. Purges take some time to reach every edge location, so they are not instant worldwide.

## 39: Why should cache TTLs match how often data changes?

Data that changes every few seconds, like stock prices, needs a short TTL or active invalidation. Data that changes once a month, like a country list, can be cached for hours or days. A TTL that is too long shows stale data, and a TTL that is too short sends too much traffic to the origin.

## 40: What is a cache warm-up?

Cache warm-up means loading likely-needed data into the cache before users request it. Teams do this after a deploy or a Redis restart, so the first users do not all hit a cold cache. It can be done by a script that reads the top products or pages.

## 41: What is a cold cache?

A cold cache is an empty or nearly empty cache, for example after a restart or a deploy. Every request is a miss, so the origin receives the full load. Response times and database load are high until the cache fills up. Planning for this is part of capacity planning.

## 42: How can gzip or Brotli compression improve caching?

Compression reduces the bytes stored in the cache and sent over the network. A CDN or reverse proxy can store the compressed version and send it directly. Brotli usually gives smaller files than gzip for text, but it costs more CPU to compress, so static assets are often compressed once at build time.

## 43: What is the cost of storing large objects in Redis?

Large values use a lot of memory and take longer to transfer, which adds latency to each read. Very large values can also block the Redis server while they are read or deleted. Storing only the fields the page needs keeps cache reads fast and memory use low.

## 44: How do you serialize data for a Redis cache?

Most code uses JSON.stringify and JSON.parse. JSON is easy to read and works with most languages, but parsing large objects takes CPU time. Binary formats such as MessagePack can be smaller and faster, but they add a dependency and are harder to inspect.

## 45: Should you cache entire HTML pages or only data?

Both can work. Caching whole HTML pages at the CDN gives the biggest speed gain for public pages. Caching data, such as product records or query results, is more flexible because the same data can feed different pages. Personal pages usually cache only the shared data and render the user-specific parts per request.

## 46: What is cache stampede or thundering herd in simple terms?

A stampede happens when a popular cache entry expires and many requests miss at once. All of them query the database for the same value at the same time. This can overload the database. Simple fixes include request coalescing and staggering TTLs, which are covered later in this file.

## 47: How does caching reduce cost in a cloud setup?

Each cache hit is a request the database, API or compute layer does not need to handle. This can let you run smaller database instances or fewer app servers. CDN caching also lowers the outbound data transfer bill, because the edge serves the bytes.

## 48: What is the difference between a browser cache and an app cache?

The browser cache lives on the user's device and serves HTTP responses. An app cache lives on the server, either in process memory or in a shared store like Redis, and serves data to the app's own code. They work together: the browser cache removes requests entirely, and the app cache makes the requests that remain faster.

## 49: What is a service worker in relation to caching?

A service worker is a script that runs in the background of the browser, separate from the page. It can intercept network requests from the page and answer them from a cache. This lets an app load quickly and even work offline, because the service worker controls how each request is handled.

## 50: What is the Cache Storage API?

Cache Storage is a browser API that stores request and response pairs. Service workers use it, and the page can use it too. Access is async and the entries are not removed by the browser's normal HTTP cache rules. You open a named cache with caches.open and read or write entries with match, put and delete.

# Moderate Questions (51-100)

## 51: What happens with cache-aside when the data is updated?

On a write, the code updates the database first and then deletes the cache key. The next read misses and loads the new value. Deleting is usually safer than writing the new value into the cache, because two concurrent writers could store values in the wrong order and leave old data in the cache.

## 52: Why is deleting the cache key better than updating it on write?

If two requests update the same record at nearly the same time, the cache can end up with the older value when the writes arrive out of order. A delete forces the next reader to load the current value from the database. It is simpler and avoids that race, at the cost of one extra miss after each write.

## 53: What is a race condition in cache-aside, and how do you reduce it?

A reader can load an old value from the database, then a writer updates the database and deletes the cache key, and then the reader writes the old value back into the cache. The stale value then stays until its TTL ends. Short TTLs limit the damage. Some teams also delete the key a second time after a short delay.

## 54: What is read-through caching?

Read-through looks like cache-aside from the caller's point of view, but the cache layer itself loads missing data. The app asks the cache for a key, and the cache calls a loader function on a miss. Libraries such as Caffeine in Java support this, and you can build the same idea in Node.js with a small wrapper around the loader.

## 55: How do you build a simple read-through wrapper in Node.js?

The wrapper takes a key, a loader and a TTL. It checks Redis, calls the loader on a miss, and stores the result. Keeping this in one function means every call site gets the same caching rules.

```js
async function readThrough(key, ttlSeconds, loader) {
  const hit = await redis.get(key);
  if (hit !== null) return JSON.parse(hit);

  const value = await loader();
  if (value !== undefined && value !== null) {
    await redis.set(key, JSON.stringify(value), { EX: ttlSeconds });
  }
  return value;
}

const user = await readThrough(`user:v1:${id}`, 120, () =>
  db.users.findById(id),
);
```

## 56: What is stale-while-revalidate?

It is a Cache-Control extension, defined in RFC 5861, that lets a cache return a stale response right away while it fetches a fresh copy in the background. The user gets a fast answer, and the next request gets the new data. For example, `max-age=60, stale-while-revalidate=300` allows a stale reply for up to five minutes after the first minute.

## 57: What is stale-if-error?

stale-if-error is a Cache-Control directive that lets a cache serve a stale response when the origin returns an error or cannot be reached. It keeps the site up during short outages. The directive gives a time window, so old data is not served forever.

## 58: What is a cache stampede and how does single-flight help?

Single-flight, also called request coalescing, makes concurrent calls for the same key share one in-flight load. The first caller starts the database query, and other callers wait for the same promise. This turns many database queries into one. It works inside one process, and extra work is needed to share it across processes.

## 59: How do you implement single-flight in Node.js?

Keep a Map of promises keyed by the cache key. If a promise is already in the Map, return it. If not, start the loader, store its promise, and remove it when it settles.

```js
const inFlight = new Map();

function coalesce(key, loader) {
  if (inFlight.has(key)) {
    return inFlight.get(key);
  }
  const promise = loader().finally(() => inFlight.delete(key));
  inFlight.set(key, promise);
  return promise;
}

const report = await coalesce("report:daily", () => buildDailyReport());
```

## 60: Why does single-flight not solve the stampede across several app servers?

The Map lives in one Node.js process, so each server still runs its own loader when the key expires. With 20 servers, you may still get 20 database queries. To cover all servers, you need a shared lock in Redis or a single refresher process.

## 61: How do you use a Redis lock to prevent a stampede across servers?

Use SET with NX and PX. NX makes the command succeed only if the key does not exist. PX gives the lock a timeout, so a crashed process does not hold it forever. The winner loads the value and writes the cache. The others wait briefly and read the cache again.

```js
import { randomUUID } from "node:crypto";

async function loadWithLock(key, loader) {
  const lockKey = `lock:${key}`;
  const token = randomUUID();

  const acquired = await redis.set(lockKey, token, { NX: true, PX: 5000 });
  if (acquired === "OK") {
    try {
      const value = await loader();
      await redis.set(key, JSON.stringify(value), { EX: 300 });
      return value;
    } finally {
      // release only if we still own the lock (use a Lua script for a strict check)
      if ((await redis.get(lockKey)) === token) await redis.del(lockKey);
    }
  }

  // another server is loading the value, so wait a little and read the cache
  await new Promise((r) => setTimeout(r, 100));
  const hit = await redis.get(key);
  return hit === null ? loader() : JSON.parse(hit);
}
```

## 62: Why is the release step of a Redis lock tricky?

Between the GET that checks the token and the DEL, the lock can expire and another process can take it. The DEL then removes that process's lock. A Lua script runs the check and the delete as one atomic step in Redis. Without it, the lock is only safe when the work finishes well inside the timeout.

## 63: What is probabilistic early expiration?

It is a way to refresh a cache entry before it expires, with more chance as the expiry gets close. Each reader has a small chance to recompute the value early, so one request refreshes it while others still get the cached copy. This spreads the refresh out and avoids a stampede at the exact expiry moment.

## 64: How is probabilistic early expiration coded?

This is the XFetch approach. Store the expiry time and the time the last recompute took. A reader recomputes when a random value, scaled by the recompute time, pushes the current time past the expiry.

```js
function shouldRefreshEarly(expiresAt, recomputeMs, beta = 1) {
  // Math.log of a value in (0, 1] is zero or negative, so the offset is positive
  const offset = recomputeMs * beta * -Math.log(1 - Math.random());
  return Date.now() + offset >= expiresAt;
}
```

Raising beta makes early refreshes more likely. Teams tune it with load tests.

## 65: What is TTL jitter and why use it?

TTL jitter adds a small random amount to each TTL, for example 300 seconds plus up to 60 seconds. Many keys written at the same time then expire at different moments instead of all at once. This avoids a wave of misses and database queries at the same second.

```js
const ttl = 300 + Math.floor(Math.random() * 60);
await redis.set(key, value, { EX: ttl });
```

## 66: What is negative caching?

Negative caching stores the fact that something does not exist, for example a user id that returns no row. The next request for the same missing id is answered from the cache. This protects the database from repeated lookups for missing data, which can happen during attacks or bugs. Use a short TTL for negative entries, so new records appear quickly.

## 67: How do you cache a null result without confusing it with a miss?

In Redis, GET returns null for a missing key, so a stored null value is hard to tell apart. Store a sentinel value, such as the string "none" or a JSON object like {"found": false}. Then check for the sentinel before treating the result as a hit. A JSON wrapper is the clearest option.

## 68: What is a hot key?

A hot key is a cache key that receives a very large share of the traffic, such as a homepage banner or a popular product. A single Redis node that holds it can become a bottleneck, even when the rest of the cluster is idle. Fixes include copying the value to several keys with a suffix, or caching it in each app process for a few seconds.

## 69: How can you handle hot keys with an in-process cache?

Put a tiny cache with a short TTL in each Node.js process, for example one to five seconds. Most reads for the hot key never reach Redis. The data can be a few seconds stale, which is often acceptable for banners or counts.

## 70: What is a multi-level cache?

A multi-level cache has more than one layer, for example a small in-memory cache in each app process as level 1 and Redis as level 2. A read checks level 1 first, then level 2, then the database. Each hit fills the layers above it. The main challenge is invalidation, because a change must clear every level.

## 71: How do you invalidate an in-process cache across many servers?

Use a message channel such as Redis Pub/Sub. When a record changes, the writer publishes its key. Every app process subscribes and deletes that key from its local cache. Messages are not stored, so a process that was offline misses them, which is why a short local TTL is still needed.

```js
const sub = redis.duplicate();
await sub.connect();

await sub.subscribe("cache:invalidate", (key) => {
  localCache.delete(key);
});

// writer side
await redis.publish("cache:invalidate", "product:v1:42");
```

## 72: How do you design good cache keys?

A good key includes every input that changes the value and nothing else. Include an object type and id, a version, and parameters such as locale or currency when they change the output. Use a consistent format, such as colon-separated parts. Sort query parameters so that ?a=1&b=2 and ?b=2&a=1 produce one key.

## 73: What is the risk of putting user-specific data into a shared cache key?

If the key omits the user id, one user can read another user's data from the cache. This is a security bug, not just a stale-data bug. Include the user or tenant id in the key, or do not cache the response in a shared store at all.

## 74: What is a Vary explosion?

A Vary explosion happens when a response varies on a header with many values, such as User-Agent or Cookie. Each unique value creates a separate cached copy, so the hit ratio falls and memory use grows. Vary only on headers that truly change the response, and normalize values where possible.

## 75: Why should you cache a response with Cache-Control private for a single user?

private limits storage to the user's browser, so a CDN will not share the response with others. It lets the browser reuse a personal API response, such as a dashboard summary, for its max-age. Combine it with a short max-age, and do not use it for data that other users might see.

## 76: What is an ETag weak validator and when is it used?

A weak ETag, written with a W/ prefix, means the content is semantically the same even if the bytes differ slightly, such as after a change in whitespace. Express adds weak ETags by default. A strong ETag means the bytes are identical, which is needed for byte-range requests and some caching rules.

## 77: How do you set Cache-Control on an Express route?

Use res.set or res.setHeader before sending the response. Set a shorter max-age for data that changes often. Set a long max-age with immutable for hashed files. The header applies to every cache that reads it, including the browser.

```js
import express from "express";

const app = express();

app.get("/api/products", (req, res) => {
  res.set("Cache-Control", "public, max-age=60, stale-while-revalidate=300");
  res.json(getProducts());
});

app.use(
  "/assets",
  express.static("dist/assets", {
    immutable: true,
    maxAge: "1y",
  }),
);
```

## 78: Why does caching an API response with ETag save bandwidth but not a round trip?

The browser still sends a request to check whether the data changed, so the network round trip remains. The server may skip computing the body, and the reply is only headers. To remove the round trip, the response needs a max-age that is still fresh. ETag saves bytes and server work, while max-age saves the request itself.

## 79: How do you make an Express endpoint compute an ETag from its data?

Express computes one for res.send and res.json. For control, you can compute a hash yourself and check If-None-Match. Calling res.status(304).end() is how you reply with Not Modified when the tag matches. Express also handles this check for you when the ETag setting is on.

```js
import { createHash } from "node:crypto";

app.get("/api/settings", (req, res) => {
  const body = JSON.stringify(getSettings());
  const etag = `"${createHash("sha1").update(body).digest("hex")}"`;

  res.set("ETag", etag);
  res.set("Cache-Control", "no-cache");
  if (req.get("If-None-Match") === etag) {
    return res.status(304).end();
  }
  res.type("json").send(body);
});
```

## 80: What is the difference between max-age and s-maxage?

max-age applies to all caches, including the browser. s-maxage applies only to shared caches such as CDNs and proxies, and overrides max-age for them. It is useful when you want the CDN to hold a page for an hour but the browser to revalidate after one minute.

## 81: What is a surrogate key in CDN caching?

A surrogate key is a tag that the origin attaches to a response, such as product-42 or category-shoes. The CDN indexes responses by these tags. When product 42 changes, you purge only the tag product-42 and not the whole site. Fastly and some other CDNs support this with their own headers.

## 82: What is the difference between a service worker cache-first and network-first strategy?

Cache-first answers from the cache when there is an entry, and goes to the network only on a miss. It is fast and works offline, but the content may be old. Network-first tries the network first and falls back to the cache on failure. It gives fresh data when online, but is slow on bad connections.

## 83: How do you write a cache-first service worker fetch handler?

The handler calls caches.match, and if it finds a response, it returns that. Otherwise it fetches from the network. Calling respondWith makes the browser wait for the promise.

```js
self.addEventListener("fetch", (event) => {
  if (event.request.method !== "GET") return;

  event.respondWith(
    caches.match(event.request).then((hit) => hit || fetch(event.request)),
  );
});
```

## 84: How do you write a stale-while-revalidate service worker handler?

Return the cached response if one exists, and update the cache from the network in the background. The next request then gets the newer copy. Clone the response before storing it, because a response body can be read only once.

```js
self.addEventListener("fetch", (event) => {
  if (event.request.method !== "GET") return;

  event.respondWith(
    caches.open("runtime-v1").then(async (cache) => {
      const cached = await cache.match(event.request);
      const network = fetch(event.request)
        .then((res) => {
          if (res.ok) cache.put(event.request, res.clone());
          return res;
        })
        .catch(() => cached);
      return cached || network;
    }),
  );
});
```

## 85: Why must a service worker clone a response before putting it in the cache?

A Response body is a stream, and reading it once consumes it. If you put the original in the cache, the page cannot read it. Calling clone makes a second copy, so one goes to the page and one goes to the cache.

## 86: What is precaching in a service worker?

Precaching stores a fixed list of files, usually the app shell with its JavaScript, CSS and icons, during the install step. Later requests for these files can be answered from the cache without going to the network. Tools such as Workbox generate this list from the build output.

## 87: Why can a service worker update be slow to reach users?

A new service worker waits until all tabs using the old one are closed, unless it calls skipWaiting. This means users may keep old assets for a long time. Teams often use skipWaiting with clients.claim or prompt the user to reload, so new code and new caches take effect.

## 88: How should you clean up old caches in a service worker?

Give each cache a version name, such as runtime-v2. In the activate event, delete caches whose names are not in the current list. This keeps storage use down and avoids serving old assets after a deploy.

```js
self.addEventListener("activate", (event) => {
  const keep = ["precache-v2", "runtime-v2"];
  event.waitUntil(
    caches
      .keys()
      .then((names) =>
        Promise.all(
          names.filter((n) => !keep.includes(n)).map((n) => caches.delete(n)),
        ),
      ),
  );
});
```

## 89: What are the storage limits for Cache Storage?

Browsers set a quota for each origin, and it depends on free disk space and the browser. Cache Storage is counted in that quota, and the browser can evict data when storage is low. Use navigator.storage.estimate to check usage, and cap the number of entries you keep, for example with a simple trim function.

## 90: How do you memoize an async function in Node.js without caching rejected promises?

Store the promise, not the value, so concurrent callers share it. If the promise rejects, remove it from the cache so the next call tries again. Otherwise one failure would be stuck in the cache until the TTL ends.

```js
const memo = new Map();

function memoAsync(key, fn) {
  if (memo.has(key)) return memo.get(key);
  const p = fn().catch((err) => {
    memo.delete(key);
    throw err;
  });
  memo.set(key, p);
  return p;
}
```

## 91: What is a memory leak risk with an in-process cache?

A Map or plain object with no limit keeps every key it ever saw, so memory grows until the process crashes or the garbage collector runs very often. Use a bounded cache like an LRU, set a TTL, and watch process.memoryUsage().heapUsed in production.

## 92: How does a large in-memory cache affect garbage collection in Node.js?

A large heap with many small objects takes longer for the garbage collector to scan, which can pause the event loop. Storing data as strings or Buffers can reduce object count. Keep the cache small enough that the heap stays well below the limit set by the --max-old-space-size flag.

## 93: How do you cache results of a database query in Redis without caching stale data after a write?

Use a key that a write can clear, such as a version number for the table or the user. Store the query results under a key that includes that version. A write increments the version, so the next read builds a new key. Old keys expire on their own.

## 94: Why is caching in the application better than caching in a database for some reads?

An app cache avoids the network trip to the database and the query planning cost. It can store the exact object the page needs, not raw rows. The trade-off is that each app instance has its own copy unless you use a shared store. The database query cache has been removed from MySQL 8.0, so application-level caching is the common approach now.

## 95: What is the difference between using Redis for caching and using it as a database?

A cache can lose data, and the app must be able to rebuild it from the real source. A database must keep data safe. Redis can persist data with RDB or AOF, but its main design goal here is speed. Treat cache entries as disposable so a Redis restart is only a performance problem and not a data loss event.

## 96: How do you choose between Redis eviction policies?

When Redis reaches its maxmemory limit, the maxmemory-policy setting decides what to remove. allkeys-lru and allkeys-lfu fit a pure cache where every key can go. volatile-lru and volatile-ttl only remove keys with a TTL, which fits mixed use. noeviction returns errors on writes, which is wrong for most caches.

```js
await redis.configSet("maxmemory-policy", "allkeys-lfu");
```

Setting this in redis.conf is more common in production than running it from code.

## 97: How do you check the cache hit ratio in Redis?

Run INFO stats and read keyspace_hits and keyspace_misses. The hit ratio is hits divided by the sum of hits and misses. Track this over time, because a drop often means a deploy changed key names or TTLs.

```js
const info = await redis.info("stats");
const hits = Number(info.match(/keyspace_hits:(\d+)/)[1]);
const misses = Number(info.match(/keyspace_misses:(\d+)/)[1]);
const ratio = hits / (hits + misses);
```

## 98: What is a cache hit ratio dashboard and what should it show?

It should show hit ratio per cache layer and per key group, latency of cache calls, eviction count, and memory use. Per-group numbers help you see which data is worth caching. A single overall number can hide a cache that is useless for one endpoint.

## 99: How do you reduce the cost of Redis round trips when loading many keys?

Batch them with MGET, or use a pipeline or multi command that sends many commands in one network write. Each round trip adds latency, so batching can cut a 100-key load from 100 round trips to one. Keep batches reasonable in size so one huge reply does not block Redis for too long.

## 100: How do you make cache calls fail fast so a slow cache does not slow the whole app?

Set a short timeout on each cache call and treat a timeout as a miss. Without a timeout, a stalled Redis can hang every request. Some teams also use a circuit breaker, which skips the cache for a short time after repeated failures.

# Advanced Questions (101-150)

## 101: How do you calculate the average latency with a cache?

Use a weighted average. If the hit ratio is h, the cache hit time is Tc, and the miss path costs Tc plus Tdb, the average is Tc + (1 - h) x Tdb. For example, with h = 0.9, Tc = 1 ms and Tdb = 50 ms, the average is 1 + 0.1 x 50 = 6 ms. Going from 90 to 95 percent hit ratio cuts that to 3.5 ms, which shows why small gains in the ratio matter.

## 102: Why does the hit ratio matter more than the average cache speed?

Cache speed is usually small and similar across hits. A miss costs far more, so the hit ratio sets most of the average latency and most of the database load. A cache that is twice as fast but has a 50 percent hit ratio can help less than a slower cache with 95 percent.

## 103: How does a cache reduce database load in numbers?

The database load equals the request rate times (1 - hit ratio). If 10,000 requests per second hit an endpoint with a 99 percent hit ratio, the database sees about 100 queries per second. Moving the ratio to 99.9 percent cuts that to 10. This is the reason a small change in the ratio can change instance sizes.

## 104: What is the working set and why does it matter for cache size?

The working set is the set of keys that are read often within a time window. A cache needs to hold the working set to get a high hit ratio. If the working set is 2 GB and the cache is 1 GB, an LRU cache keeps evicting entries that are needed soon, and the hit ratio drops sharply.

## 105: What is Zipf's law and how does it apply to caching?

Zipf's law says that a few items get most of the requests, and the rest get a long tail of few requests. Real traffic on products, articles and users often follows this pattern. A small cache can hold most of the hot items and still give a high hit ratio, because the tail adds little to the total.

## 106: What is the difference between LRU and LFU?

LRU evicts the item that was used least recently. LFU evicts the item that was used least often. LFU protects popular items from being pushed out by a short burst of one-time reads. LRU adapts faster when popularity changes. Redis offers both through allkeys-lru and allkeys-lfu.

## 107: What is TinyLFU and why do modern caches use it?

TinyLFU is an admission policy. It keeps a small, approximate frequency count for keys, using a compact sketch of counters. When the cache is full, a new key is admitted only if its estimated frequency is higher than the victim's. This stops one-off scans from flushing useful entries. Caffeine, a Java cache, uses a variant called W-TinyLFU.

## 108: What is scan resistance in a cache?

Scan resistance means a large sequential read, such as a report that touches every row once, does not destroy the hot set. A plain LRU fails here, because every new item goes to the front and pushes out hot items. Admission policies and segmented LRU designs handle scans better.

## 109: How would you size a Redis cache for a target hit ratio?

Measure the access distribution over a realistic window, then simulate or test how the hit ratio changes with cache size. Plot the curve and pick the point where extra memory gives little gain. Include key size, value size and Redis overhead per key, because memory use is higher than the raw payload size.

## 110: How do you estimate the memory needed for a Redis cache?

Multiply the number of keys by the average size of key plus value plus per-key overhead, then add headroom. Redis stores each key with a dictionary entry and an object header, so small values have a large overhead. Test with real data using MEMORY USAGE on sample keys, and leave room for fragmentation and replication buffers.

## 111: What is a big key in Redis and why is it a problem?

A big key is a single key with a huge value, such as a list with a million items or a 50 MB JSON string. Reads and deletes of big keys block the single Redis thread, which increases latency for every client. Split big values into smaller keys, use paging, or use UNLINK for deletion.

## 112: How do you find big keys in a running Redis?

Run redis-cli with the --bigkeys option, which scans the keyspace in small steps and reports the largest key of each type. It is safer than KEYS. On a large production server, run it during low traffic because it still adds load.

## 113: What is a Redis hash slot and why does it matter for cache clusters?

Redis Cluster splits the keyspace into 16384 hash slots, and each slot belongs to one node. A key goes to the slot given by a CRC16 hash of its name. Multi-key commands work only when all keys are in the same slot, so related keys need a hash tag, such as {user:42}:profile and {user:42}:cart.

## 114: Why does a hash tag help and what is its risk?

A hash tag makes related keys land on the same node, so MGET and transactions work. The risk is that all keys with the same tag share one node, so a very popular tag can become a hot node. Use tags for keys that are always read together, and keep their total size modest.

## 115: How does Redis read scaling work with replicas, and what is the cache risk?

Replicas copy data from the primary and can serve reads. This spreads read traffic across nodes. The risk is replication lag. A value written to the primary can be stale on a replica for a short time. For cache use this is usually acceptable, but a read right after a write may return the old value.

## 116: How should you think about replication lag for cache invalidation?

If you delete a key on the primary and read from a lagging replica, the replica may still have the old value and write it back to the cache. Read the key from the primary after a write, or accept a short window of stale data and bound it with TTL. Test this path under load, because it looks correct in small tests.

## 117: How does caching interact with a CDN's origin shield?

An origin shield is a single CDN location that collects misses from all other edge locations before contacting the origin. It means the origin sees one request per key instead of one per edge. This lowers origin load and protects it during a purge or a sudden traffic spike, at the cost of a little extra latency for misses.

## 118: What is request collapsing at the CDN?

Request collapsing means the CDN sends one request to the origin for many simultaneous misses of the same URL, and holds the others until the first response arrives. It is similar to single-flight in the app, but it works across all edge servers in the region. Not every CDN offers it, and some need a setting to turn it on.

## 119: What is the risk of a cache purge storm?

A purge storm happens when many keys or a large tag are purged at once, for example after a site-wide price change. All next requests become misses and hit the origin together. Spread purges over time, purge by tag, or let stale-while-revalidate serve old content while the new one is fetched.

## 120: How do you protect the origin from a cache outage?

When Redis or the CDN is down, requests fall through to the origin, which can be too weak to handle full traffic. Plan a load limit, a queue or a degraded mode such as serving stale data from memory. Add rate limits and circuit breakers so the origin fails in a controlled way instead of collapsing.

## 121: How does a cache affect the p99 latency of an app?

A cache usually improves p50 much more than p99. The slowest requests are often misses that hit cold keys, stampedes, or big values. Measure p99 separately for hits and misses, and watch the miss path closely. Fixing the miss path often helps the tail more than adding more cache.

## 122: How do you measure the real benefit of a cache?

Compare the same endpoint with the cache on and off, using the same load and data, and look at p50, p95, p99, origin requests and cost. A cache can add serialization time and network time to hits, so a small or cold cache may make the app slower. Run an A/B test or a load test before you claim the speed gain.

## 123: Why can a cache make a fast endpoint slower?

A Redis call costs a network round trip and a JSON parse. If the database query is already fast, indexed and cached by the database buffer pool, the cache may cost more than it saves. Check the cost of the original path first, and cache only what is slow to produce or large to build.

## 124: How do you design a cache key for a multi-tenant SaaS app?

Put the tenant id at the start of every key, such as tenant:acme:product:42. This prevents data mixing and makes it possible to purge or inspect one tenant. Watch for big tenants that take a large share of memory, and consider separate Redis databases or clusters for them.

## 125: What is noisy neighbor risk in a shared cache?

Several tenants or features share one Redis instance. One heavy writer can fill memory and cause evictions that hurt everyone else. Set per-tenant quotas in the app, separate critical data from bulk data into different instances, and monitor eviction counts per key prefix.

## 126: How does a cache eviction storm happen?

When memory is full, Redis evicts keys to make room. If a large batch of keys is written at once, such as after a bulk import, many useful keys can be evicted together. The hit ratio then drops, the database load jumps, and more keys are written, which can keep the loop going.

## 127: How do you protect against cache penetration attacks?

Cache penetration happens when many requests ask for ids that do not exist, so every request misses and goes to the database. Negative caching helps for repeated ids. A Bloom filter that stores all valid ids can reject unknown ids before any database call. Rate limiting by client and validating ids early also help.

## 128: How does a Bloom filter help a cache?

A Bloom filter is a compact structure that says either "definitely not in the set" or "maybe in the set." It uses little memory compared with a full set of keys. Checking it before the cache or database rejects most unknown keys at almost no cost. False positives mean a few extra lookups, but never wrong answers for missing items.

## 129: What is cache poisoning in HTTP caching?

Cache poisoning happens when an attacker makes a shared cache store a harmful response for a normal URL. It often uses an unkeyed header, such as X-Forwarded-Host, that changes the response but is not part of the cache key. The fix is to include the header in Vary or to stop the app from reading it when building the response.

## 130: Why is an unkeyed input a security and performance risk?

If the response depends on a header or cookie that is not in the cache key, one client can change the output for everyone. That is a bug that can also reduce the hit ratio when the header varies. Find every input the response uses and either key on it, strip it, or stop caching the response.

## 131: How do you handle cache consistency across regions?

Each region can run its own cache for speed, and writes go to one primary region. Invalidation messages then travel between regions through a queue or replication. Expect a short window of stale reads in other regions. Use versioned keys or TTLs to bound that window, and state the expected staleness in the design.

## 132: How do you choose between strong and eventual consistency for cached data?

Strong consistency is needed for things like account balance checks, where stale reads cause harm. Eventual consistency is fine for product descriptions, counters or feed items. Cache the eventually consistent data aggressively and read the critical data directly from the source or from the primary, so the speed gain does not break correctness.

## 133: What is cache versioning with a generation counter, and how does it scale?

A generation counter is one Redis key per entity group, such as gen:products. Each cache key includes the current generation. Clearing a whole group is one INCR, and old keys expire by TTL. The extra cost is one extra GET per request, which can be cached briefly in the app. It scales well for group invalidation and is simple to reason about.

```js
async function cacheKeyForList(name, params) {
  const gen = (await redis.get(`gen:${name}`)) ?? "0";
  return `list:${name}:${gen}:${JSON.stringify(params)}`;
}

await redis.incr("gen:products"); // invalidates every products list at once
```

## 134: What is the cost of fine-grained invalidation with many dependent keys?

Each change may need to delete every key that depends on the record, such as the product page, category list, search index and homepage block. Tracking these dependencies takes memory and code. Missing one causes stale data. Coarser invalidation, such as group versions or short TTLs, costs more misses but is easier to keep correct.

## 135: How does cache warming scale for a large site?

Warming a full dataset may take hours and load the database heavily. Warm only the top keys by traffic from logs, and warm in batches with a rate limit. Do it on a canary instance or one region first. Run warming as a background job that does not block the deploy.

## 136: How do you avoid a stampede when many cache keys expire at the same time?

Stagger the expiry with TTL jitter, use probabilistic early refresh for hot keys, and run a background refresher for the most important keys. A refresher keeps the value fresh before it expires, so the expiry event never reaches users. It needs a list of keys and a schedule, which adds operational work.

## 137: What is a background refresh cache and when would you use it?

A background refresh cache rebuilds an entry on a timer, before the TTL ends, and users always read the stored copy. It suits data that is expensive to build and read often, such as a dashboard or a leaderboard. The downside is that work happens even when no one asks for the data, so it is wasteful for rare keys.

## 138: How do you use Next.js style incremental static regeneration as a caching model?

Incremental static regeneration serves a prebuilt page and rebuilds it in the background after a set time or when a tag is revalidated. This is stale-while-revalidate applied to whole pages. It gives static speed and fresh content. Test the revalidation path, because a slow rebuild can leave users with old pages for a long time.

## 139: What is a cache-control strategy for a page with both shared and personal parts?

Cache the shared shell at the CDN with s-maxage, and load the personal part with a separate request that uses private, no-store or a short max-age. The edge then serves the same HTML to everyone, and only the small personal data goes to the origin. Keep the personal data out of the cached HTML, or the cache may leak it.

## 140: How does compression tradeoff change with cache size and CPU cost?

Compressing a response once and storing the compressed bytes saves CPU on each hit and saves bandwidth. The cost is a higher compression time on the first build, and a larger CPU load if compression runs for each miss. Use a fast level for dynamic content and a high level for static assets compressed at build time. Measure the ratio gain against the CPU cost.

## 141: What is a cache admission policy and why not admit every value?

An admission policy decides whether a new value is worth storing. Admitting every value causes churn, where new entries evict useful ones before they are read again. A simple rule is to admit only keys seen twice, or keys with a minimum cost to build. This keeps the hit ratio high with less memory.

## 142: What is the cost model for choosing between an app cache and Redis?

An in-process cache has the lowest read latency and no network cost, but each process has its own copy and memory limit. Redis adds a network hop and a shared copy with a single memory pool. The right choice depends on data size, number of processes, how often data changes and how much stale data you accept. Many systems use both.

## 143: How would you benchmark a cache policy change safely?

Replay real request logs against a staging environment, or use a shadow mode that runs the new policy alongside the old one without serving its results. Compare hit ratio, origin load, p99 and memory. Roll out the change to a small share of traffic first. Keep a fast rollback switch, such as a feature flag.

## 144: What metrics would you alert on for a production cache?

Alert on a sudden drop in hit ratio, a rise in evictions, a rise in miss latency, Redis memory near the limit, connection errors, and origin request rate going up. A drop in hit ratio often comes before a database incident, so it is an early warning. Set alerts per cache group, because a global number can hide a broken endpoint.

## 145: How does a deploy change cache behavior?

A deploy that changes key names, serialization format, or the shape of cached objects can make every key a miss, which is a cold cache. It can also leave old keys that the new code cannot read, which may cause errors. Use versioned keys, handle old formats for one release, and plan a warm-up or a staged rollout.

## 146: How do you handle a cache schema change without a full flush?

Write the new format under a new key version, such as v2, while the old code reads v1. Once all instances run the new code, stop reading v1 and let it expire. This avoids a cold cache and avoids crashes from reading the old shape. It requires the code to support both versions for a short period.

## 147: What is the cost of JSON serialization on the hot path?

JSON.stringify and JSON.parse run on the CPU of the app process, and large objects can take milliseconds. On a busy endpoint this can use a noticeable share of CPU and add latency that the cache was supposed to remove. Store only the fields needed, use a faster format if the profile shows it matters, and measure with a profiler instead of guessing.

## 148: How does caching interact with garbage collection and memory fragmentation in Redis?

Redis allocates and frees memory for each value. Over time this can leave gaps, which the allocator may not return to the system, so used memory looks higher than the data size. Active defragmentation can reduce this on supported builds. Keep values of similar size and avoid constant churn of huge values to reduce fragmentation.

## 149: How do you design a fallback when the cache and the database are both slow?

Put a timeout on each dependency, use stale values from the cache when the database is slow, and return a clear partial response when no stale value exists. Stale-if-error and stale-while-revalidate handle some of this at the HTTP level. Load shedding protects the rest, so the system stays responsive instead of queueing requests until everything fails.

## 150: How would you explain caching strategy for a high-traffic product page to a team?

Start with the request path and the traffic mix. Cache the public shell at the CDN with s-maxage and stale-while-revalidate. Cache product data in Redis with cache-aside, versioned keys, TTL jitter and single-flight. Keep personal parts out of shared caches. Track hit ratio, origin load and p99 per layer, and document the staleness each layer allows, so the team knows the trade-offs before an incident forces the question.
