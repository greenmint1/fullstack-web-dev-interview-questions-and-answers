# System Design with Redis Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 interview questions and answers about designing systems with Redis: 50 easy, 50 moderate and 50 advanced. The focus is on where Redis fits in an architecture, how to scale it and which trade-offs to make, not on basic syntax. The answers target the Redis 8.x line, and they note where Valkey, the BSD-licensed fork, behaves differently. Code examples use JavaScript and Node.js with the `redis` client (node-redis v4 or later).

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What role does Redis usually play in a system design?](#1-what-role-does-redis-usually-play-in-a-system-design)
- [2: How does Redis differ from a relational database in where data lives?](#2-how-does-redis-differ-from-a-relational-database-in-where-data-lives)
- [3: Why is Redis so fast?](#3-why-is-redis-so-fast)
- [4: What does the single-threaded command model mean for system design?](#4-what-does-the-single-threaded-command-model-mean-for-system-design)
- [5: Which data structures does Redis offer, and what is each good for?](#5-which-data-structures-does-redis-offer-and-what-is-each-good-for)
- [6: How should keys be named in a shared Redis instance?](#6-how-should-keys-be-named-in-a-shared-redis-instance)
- [7: What is a TTL, and why do systems set one on keys?](#7-what-is-a-ttl-and-why-do-systems-set-one-on-keys)
- [8: How do you set and change expiration on a key?](#8-how-do-you-set-and-change-expiration-on-a-key)
- [9: What is the cache-aside pattern?](#9-what-is-the-cache-aside-pattern)
- [10: What is a read-through cache?](#10-what-is-a-read-through-cache)
- [11: What is a write-through cache?](#11-what-is-a-write-through-cache)
- [12: What is a write-behind cache, and what is its main risk?](#12-what-is-a-write-behind-cache-and-what-is-its-main-risk)
- [13: What is a cache hit ratio, and why does it matter?](#13-what-is-a-cache-hit-ratio-and-why-does-it-matter)
- [14: Why do teams put Redis in front of a database?](#14-why-do-teams-put-redis-in-front-of-a-database)
- [15: What is the difference between using Redis as a cache and as a primary data store?](#15-what-is-the-difference-between-using-redis-as-a-cache-and-as-a-primary-data-store)
- [16: What does persistence mean in Redis at a high level?](#16-what-does-persistence-mean-in-redis-at-a-high-level)
- [17: What is maxmemory, and what happens when memory is full?](#17-what-is-maxmemory-and-what-happens-when-memory-is-full)
- [18: When should a value be stored as a hash instead of a string?](#18-when-should-a-value-be-stored-as-a-hash-instead-of-a-string)
- [19: What is a Redis set, and where does it fit in a design?](#19-what-is-a-redis-set-and-where-does-it-fit-in-a-design)
- [20: Why are sorted sets used for leaderboards?](#20-why-are-sorted-sets-used-for-leaderboards)
- [21: When would you use a list as a queue?](#21-when-would-you-use-a-list-as-a-queue)
- [22: What is pub/sub in Redis?](#22-what-is-pubsub-in-redis)
- [23: What is a Redis stream?](#23-what-is-a-redis-stream)
- [24: Why are atomic counters useful in Redis?](#24-why-are-atomic-counters-useful-in-redis)
- [25: What is a Lua script in Redis, and why would you use one?](#25-what-is-a-lua-script-in-redis-and-why-would-you-use-one)
- [26: What does MULTI and EXEC guarantee, and what does it not?](#26-what-does-multi-and-exec-guarantee-and-what-does-it-not)
- [27: What are the main Redis deployment topologies?](#27-what-are-the-main-redis-deployment-topologies)
- [28: What does a Redis replica do?](#28-what-does-a-redis-replica-do)
- [29: What is Redis Sentinel at a high level?](#29-what-is-redis-sentinel-at-a-high-level)
- [30: What is Redis Cluster, and how does it split data?](#30-what-is-redis-cluster-and-how-does-it-split-data)
- [31: What is a hash slot?](#31-what-is-a-hash-slot)
- [32: What is the difference between vertical and horizontal scaling for Redis?](#32-what-is-the-difference-between-vertical-and-horizontal-scaling-for-redis)
- [33: How do you reason about latency with Redis?](#33-how-do-you-reason-about-latency-with-redis)
- [34: Why does a connection pool matter for Redis clients?](#34-why-does-a-connection-pool-matter-for-redis-clients)
- [35: What is pipelining, and when does it help?](#35-what-is-pipelining-and-when-does-it-help)
- [36: What are bitmaps in Redis, and when would you use them?](#36-what-are-bitmaps-in-redis-and-when-would-you-use-them)
- [37: When should you use a HyperLogLog instead of a set?](#37-when-should-you-use-a-hyperloglog-instead-of-a-set)
- [38: How does Redis differ from Memcached?](#38-how-does-redis-differ-from-memcached)
- [39: What is Valkey, and how does it relate to Redis?](#39-what-is-valkey-and-how-does-it-relate-to-redis)
- [40: How does the Redis license affect a team's choice?](#40-how-does-the-redis-license-affect-a-teams-choice)
- [41: What durability does Redis give by default?](#41-what-durability-does-redis-give-by-default)
- [42: What is an eviction policy?](#42-what-is-an-eviction-policy)
- [43: How do you choose between node-redis and ioredis for Node.js?](#43-how-do-you-choose-between-node-redis-and-ioredis-for-nodejs)
- [44: What are keyspace notifications?](#44-what-are-keyspace-notifications)
- [45: What are Redis modules?](#45-what-are-redis-modules)
- [46: What is the difference between DEL and UNLINK?](#46-what-is-the-difference-between-del-and-unlink)
- [47: Why should you avoid KEYS in production?](#47-why-should-you-avoid-keys-in-production)
- [48: Why is Redis a common choice for session storage?](#48-why-is-redis-a-common-choice-for-session-storage)
- [49: What are the common managed Redis options?](#49-what-are-the-common-managed-redis-options)
- [50: How does Redis differ from a message broker such as Kafka?](#50-how-does-redis-differ-from-a-message-broker-such-as-kafka)

### Moderate Questions (51-100)

- [51: How do you choose a TTL for a cache entry?](#51-how-do-you-choose-a-ttl-for-a-cache-entry)
- [52: How do you invalidate cache entries when the source data changes?](#52-how-do-you-invalidate-cache-entries-when-the-source-data-changes)
- [53: What is the trade-off between deleting a cache key and updating it on write?](#53-what-is-the-trade-off-between-deleting-a-cache-key-and-updating-it-on-write)
- [54: What is a cache stampede, and how do you prevent it?](#54-what-is-a-cache-stampede-and-how-do-you-prevent-it)
- [55: What are cache penetration, cache breakdown and cache avalanche?](#55-what-are-cache-penetration-cache-breakdown-and-cache-avalanche)
- [56: How do you cache null results safely?](#56-how-do-you-cache-null-results-safely)
- [57: How does TTL jitter help?](#57-how-does-ttl-jitter-help)
- [58: How do you implement a single-flight lock for cache rebuilds?](#58-how-do-you-implement-a-single-flight-lock-for-cache-rebuilds)
- [59: How does stale-while-revalidate work with Redis?](#59-how-does-stale-while-revalidate-work-with-redis)
- [60: How do you version cache keys?](#60-how-do-you-version-cache-keys)
- [61: How do you build a fixed window rate limiter with Redis?](#61-how-do-you-build-a-fixed-window-rate-limiter-with-redis)
- [62: What is the weakness of fixed window rate limiting, and how does a sliding window fix it?](#62-what-is-the-weakness-of-fixed-window-rate-limiting-and-how-does-a-sliding-window-fix-it)
- [63: How do you implement a sliding window rate limiter with a sorted set?](#63-how-do-you-implement-a-sliding-window-rate-limiter-with-a-sorted-set)
- [64: How do you implement a token bucket in Redis?](#64-how-do-you-implement-a-token-bucket-in-redis)
- [65: How do you enforce a rate limit across many app instances?](#65-how-do-you-enforce-a-rate-limit-across-many-app-instances)
- [66: How do you acquire a distributed lock in Redis?](#66-how-do-you-acquire-a-distributed-lock-in-redis)
- [67: How do you release a Redis lock safely?](#67-how-do-you-release-a-redis-lock-safely)
- [68: What is a fencing token, and why does a lock need one?](#68-what-is-a-fencing-token-and-why-does-a-lock-need-one)
- [69: What is Redlock, and what are the criticisms?](#69-what-is-redlock-and-what-are-the-criticisms)
- [70: When should you not use Redis for a lock?](#70-when-should-you-not-use-redis-for-a-lock)
- [71: How do you store sessions in Redis?](#71-how-do-you-store-sessions-in-redis)
- [72: How do you implement sliding session expiration?](#72-how-do-you-implement-sliding-session-expiration)
- [73: How do you build a leaderboard with sorted sets?](#73-how-do-you-build-a-leaderboard-with-sorted-sets)
- [74: How do you handle ties in a leaderboard?](#74-how-do-you-handle-ties-in-a-leaderboard)
- [75: How do pub/sub and real-time features fit together, and what delivery guarantees exist?](#75-how-do-pubsub-and-real-time-features-fit-together-and-what-delivery-guarantees-exist)
- [76: When do you pick pub/sub and when do you pick Streams?](#76-when-do-you-pick-pubsub-and-when-do-you-pick-streams)
- [77: How do consumer groups work in Streams, and how do you handle failed messages?](#77-how-do-consumer-groups-work-in-streams-and-how-do-you-handle-failed-messages)
- [78: How do you build a reliable queue with lists?](#78-how-do-you-build-a-reliable-queue-with-lists)
- [79: How do job queue libraries use Redis?](#79-how-do-job-queue-libraries-use-redis)
- [80: How do you schedule delayed jobs with Redis?](#80-how-do-you-schedule-delayed-jobs-with-redis)
- [81: How do you do geospatial lookups in Redis?](#81-how-do-you-do-geospatial-lookups-in-redis)
- [82: How would you handle frequent location updates for moving drivers?](#82-how-would-you-handle-frequent-location-updates-for-moving-drivers)
- [83: How do you count unique visitors with HyperLogLog?](#83-how-do-you-count-unique-visitors-with-hyperloglog)
- [84: How do you track daily active users with bitmaps?](#84-how-do-you-track-daily-active-users-with-bitmaps)
- [85: How do you use pub/sub to invalidate a local cache?](#85-how-do-you-use-pubsub-to-invalidate-a-local-cache)
- [86: What are the risks of using Redis as a write-behind buffer?](#86-what-are-the-risks-of-using-redis-as-a-write-behind-buffer)
- [87: How does hash field expiration work?](#87-how-does-hash-field-expiration-work)
- [88: When does pipelining help the most?](#88-when-does-pipelining-help-the-most)
- [89: How do you choose between MULTI/EXEC and a Lua script?](#89-how-do-you-choose-between-multiexec-and-a-lua-script)
- [90: What problems do big keys cause, and how do you find them?](#90-what-problems-do-big-keys-cause-and-how-do-you-find-them)
- [91: What is a hot key, and how do you handle it?](#91-what-is-a-hot-key-and-how-do-you-handle-it)
- [92: How do you diagnose high latency in Redis?](#92-how-do-you-diagnose-high-latency-in-redis)
- [93: How do you find out how much memory a key uses?](#93-how-do-you-find-out-how-much-memory-a-key-uses)
- [94: Why is MONITOR dangerous in production?](#94-why-is-monitor-dangerous-in-production)
- [95: How should a Node.js app handle Redis connection errors and reconnection?](#95-how-should-a-nodejs-app-handle-redis-connection-errors-and-reconnection)
- [96: How do you set timeouts and retries for Redis calls?](#96-how-do-you-set-timeouts-and-retries-for-redis-calls)
- [97: How do you keep a Redis cache consistent with the database?](#97-how-do-you-keep-a-redis-cache-consistent-with-the-database)
- [98: How do you handle distributed counters at high write rates?](#98-how-do-you-handle-distributed-counters-at-high-write-rates)
- [99: When would you add vector search to a Redis-based system?](#99-when-would-you-add-vector-search-to-a-redis-based-system)
- [100: How do you test code that depends on Redis?](#100-how-do-you-test-code-that-depends-on-redis)

### Advanced Questions (101-150)

- [101: Design a caching layer for a product catalog that gets 50,000 reads per second.](#101-design-a-caching-layer-for-a-product-catalog-that-gets-50000-reads-per-second)
- [102: Design a rate limiter for a public API that runs in several regions.](#102-design-a-rate-limiter-for-a-public-api-that-runs-in-several-regions)
- [103: Design a real-time leaderboard for 10 million players.](#103-design-a-real-time-leaderboard-for-10-million-players)
- [104: Design notification fan-out with Redis Streams.](#104-design-notification-fan-out-with-redis-streams)
- [105: Design a session store that survives a regional failure.](#105-design-a-session-store-that-survives-a-regional-failure)
- [106: How does RDB persistence work, and what does it cost?](#106-how-does-rdb-persistence-work-and-what-does-it-cost)
- [107: How does AOF persistence work, and what are the fsync options?](#107-how-does-aof-persistence-work-and-what-are-the-fsync-options)
- [108: How does AOF rewrite work, and what changed with multi-part AOF?](#108-how-does-aof-rewrite-work-and-what-changed-with-multi-part-aof)
- [109: How do you choose between RDB, AOF or both?](#109-how-do-you-choose-between-rdb-aof-or-both)
- [110: How does replication work, including partial resync?](#110-how-does-replication-work-including-partial-resync)
- [111: What data loss can happen with asynchronous replication?](#111-what-data-loss-can-happen-with-asynchronous-replication)
- [112: What does WAIT do, and what does it not guarantee?](#112-what-does-wait-do-and-what-does-it-not-guarantee)
- [113: How does Sentinel decide that a primary is down, and what happens next?](#113-how-does-sentinel-decide-that-a-primary-is-down-and-what-happens-next)
- [114: What split-brain risks exist with Sentinel, and how do you reduce them?](#114-what-split-brain-risks-exist-with-sentinel-and-how-do-you-reduce-them)
- [115: How does Redis Cluster assign keys to nodes?](#115-how-does-redis-cluster-assign-keys-to-nodes)
- [116: How do hash tags work, and what do they cost?](#116-how-do-hash-tags-work-and-what-do-they-cost)
- [117: How do MOVED and ASK redirections work?](#117-how-do-moved-and-ask-redirections-work)
- [118: What risks come with resharding a Redis Cluster?](#118-what-risks-come-with-resharding-a-redis-cluster)
- [119: What is CROSSSLOT, and how do you design around it?](#119-what-is-crossslot-and-how-do-you-design-around-it)
- [120: How does failover work in Redis Cluster?](#120-how-does-failover-work-in-redis-cluster)
- [121: What happens to acknowledged writes during a partition in Redis Cluster?](#121-what-happens-to-acknowledged-writes-during-a-partition-in-redis-cluster)
- [122: How do the eviction policies differ in practice?](#122-how-do-the-eviction-policies-differ-in-practice)
- [123: How does Redis account for memory, and why do used and RSS differ?](#123-how-does-redis-account-for-memory-and-why-do-used-and-rss-differ)
- [124: How does Redis use threads, and what do I/O threads change?](#124-how-does-redis-use-threads-and-what-do-io-threads-change)
- [125: How do compact encodings affect memory and performance?](#125-how-do-compact-encodings-affect-memory-and-performance)
- [126: How do you migrate from a single node to Redis Cluster with no downtime?](#126-how-do-you-migrate-from-a-single-node-to-redis-cluster-with-no-downtime)
- [127: How do you secure a Redis deployment?](#127-how-do-you-secure-a-redis-deployment)
- [128: How do ACLs work in Redis?](#128-how-do-acls-work-in-redis)
- [129: What are the risks of Lua scripts, and what are Redis Functions?](#129-what-are-the-risks-of-lua-scripts-and-what-are-redis-functions)
- [130: What happens to the application when Redis is down?](#130-what-happens-to-the-application-when-redis-is-down)
- [131: How do you avoid a thundering reconnection after a failover?](#131-how-do-you-avoid-a-thundering-reconnection-after-a-failover)
- [132: A p99 latency spike happens every few minutes. How do you diagnose it?](#132-a-p99-latency-spike-happens-every-few-minutes-how-do-you-diagnose-it)
- [133: Memory on a Redis node grows without limit in production. What do you check?](#133-memory-on-a-redis-node-grows-without-limit-in-production-what-do-you-check)
- [134: A single hot key gets 100,000 reads per second. How do you handle it?](#134-a-single-hot-key-gets-100000-reads-per-second-how-do-you-handle-it)
- [135: After moving to Cluster, a command fails with CROSSSLOT. What do you do?](#135-after-moving-to-cluster-a-command-fails-with-crossslot-what-do-you-do)
- [136: Replica lag keeps growing. Why, and what do you do?](#136-replica-lag-keeps-growing-why-and-what-do-you-do)
- [137: How do you run Redis across multiple regions?](#137-how-do-you-run-redis-across-multiple-regions)
- [138: How would you design a presence system for 5 million concurrent users?](#138-how-would-you-design-a-presence-system-for-5-million-concurrent-users)
- [139: How would you design a ride-sharing location service across many cities?](#139-how-would-you-design-a-ride-sharing-location-service-across-many-cities)
- [140: How do you design idempotent consumers for Streams that may redeliver messages?](#140-how-do-you-design-idempotent-consumers-for-streams-that-may-redeliver-messages)
- [141: How do you control the size of a stream?](#141-how-do-you-control-the-size-of-a-stream)
- [142: How do you design a multi-tenant Redis setup?](#142-how-do-you-design-a-multi-tenant-redis-setup)
- [143: How do you change the format of cached values in a live system?](#143-how-do-you-change-the-format-of-cached-values-in-a-live-system)
- [144: A bulk DEL or FLUSHALL ran against production. How do you prevent it and recover?](#144-a-bulk-del-or-flushall-ran-against-production-how-do-you-prevent-it-and-recover)
- [145: How do you monitor Redis in production?](#145-how-do-you-monitor-redis-in-production)
- [146: Design the caching, rate limiting and session architecture for a Node.js e-commerce site.](#146-design-the-caching-rate-limiting-and-session-architecture-for-a-nodejs-e-commerce-site)
- [147: What would you check before choosing Redis for a new feature?](#147-what-would-you-check-before-choosing-redis-for-a-new-feature)
- [148: What is the right way to compare Redis and Valkey for a new system?](#148-what-is-the-right-way-to-compare-redis-and-valkey-for-a-new-system)
- [149: What trade-offs does a design make when it uses Redis as the source of truth for some data?](#149-what-trade-offs-does-a-design-make-when-it-uses-redis-as-the-source-of-truth-for-some-data)
- [150: How would you explain the failure modes of a Redis-backed system in an interview?](#150-how-would-you-explain-the-failure-modes-of-a-redis-backed-system-in-an-interview)

---

# Easy Questions (1-50)

## 1: What role does Redis usually play in a system design?

Redis is an in-memory data store that is used as a fast helper next to the main database. Teams use it for caching, sessions, counters, rate limits, locks, queues and real-time features. Because it keeps data in RAM, reads and writes take well under a millisecond on a healthy node, which lets the primary database handle less load.

## 2: How does Redis differ from a relational database in where data lives?

A relational database stores data on disk and keeps only a part of it in memory through a buffer pool. Redis keeps the whole dataset in memory and writes to disk only for durability. This makes Redis much faster for simple reads and writes, but the dataset is limited by the RAM of the machines you run it on.

## 3: Why is Redis so fast?

Most of the speed comes from keeping data in memory and using simple, purpose-built data structures. Commands are small and run against in-memory structures without query planning or disk seeks. Network round trips are often the slowest part, so clients batch commands with pipelining to reduce them.

## 4: What does the single-threaded command model mean for system design?

Redis runs command execution on one main thread, so each command runs to completion and no other command interleaves with it. This gives you atomic single commands without locks. The downside is that one slow command, such as a large KEYS scan or a huge sorted set operation, delays every other client. Since Redis 6, network I/O can use extra threads, but command execution stays single-threaded.

## 5: Which data structures does Redis offer, and what is each good for?

Redis offers strings, hashes, lists, sets, sorted sets, streams, bitmaps, HyperLogLogs, geospatial indexes and vector sets. Strings suit simple values and counters. Hashes suit objects with fields. Sorted sets suit rankings and time-ordered indexes. Streams suit event logs with consumer groups. Choosing the right structure often removes the need for extra application code or extra queries.

## 6: How should keys be named in a shared Redis instance?

Keys should use a consistent, colon-separated naming scheme that includes the application, the entity and the identifier, such as `shop:product:42`. A clear scheme makes it easy to find keys with SCAN, to set policies per prefix and to debug production problems. Include a version when the value format may change, so old and new code do not read each other's data.

## 7: What is a TTL, and why do systems set one on keys?

A TTL (time to live) is a lifetime after which Redis deletes a key automatically. Systems set TTLs on cache entries, sessions and temporary tokens so that memory does not grow without limit and stale data disappears. Redis removes expired keys lazily when they are accessed and also through a background sampling process.

## 8: How do you set and change expiration on a key?

You can set an expiration when you write a key or add one later. The EX and PX options on SET set a lifetime in seconds or milliseconds, and EXPIRE and PEXPIRE add one to an existing key. PERSIST removes the expiration. Note that a plain SET without an expiration option clears any TTL the key had before.

```javascript
import { createClient } from "redis";

const client = createClient({ url: process.env.REDIS_URL });
await client.connect();

await client.set("session:abc", "user-1", { EX: 1800 }); // expires in 30 minutes
await client.expire("session:abc", 3600); // extend to one hour
```

## 9: What is the cache-aside pattern?

In cache-aside, the application checks Redis first. On a miss, it reads the database, stores the result in Redis with a TTL and returns it. On writes, the application updates the database and invalidates or updates the cache key. It is the most common pattern because the cache only holds data that was actually requested, and a Redis outage degrades to slower database reads.

## 10: What is a read-through cache?

A read-through cache is a layer that sits between the application and the data source. On a miss, the layer loads the value from the source itself and stores it, so the application only talks to the cache. Redis can be used this way through a library or a gateway, but most application teams implement it as cache-aside in their own code because it is easier to reason about.

## 11: What is a write-through cache?

In a write-through cache, every write goes to the cache and the database in the same operation before the write is considered done. This keeps the cache fresh and avoids stale reads after writes. The cost is higher write latency, and a failure between the two writes can leave them out of sync unless you handle retries.

## 12: What is a write-behind cache, and what is its main risk?

A write-behind (write-back) cache accepts writes into Redis and flushes them to the database later, often in batches. It gives fast writes and fewer database calls. The main risk is data loss: if Redis fails before the flush, the accepted writes are gone. Use it only when losing a short window of writes is acceptable, and add persistence and retries to reduce the risk.

## 13: What is a cache hit ratio, and why does it matter?

The hit ratio is the share of reads served from the cache. A high ratio means most requests skip the database, which lowers latency and cost. You read it from the keyspace_hits and keyspace_misses fields in the INFO stats section. A low ratio often means the TTLs are too short, the keys are wrong, or the working set does not fit in memory.

## 14: Why do teams put Redis in front of a database?

Databases spend most of their capacity on repeated reads of the same data. Redis answers those reads from memory, which cuts query load, lowers p99 latency and lets the database scale for writes and less frequent queries. It also absorbs traffic spikes for hot data. The database remains the source of truth.

## 15: What is the difference between using Redis as a cache and as a primary data store?

As a cache, Redis holds copies of data that can be rebuilt from another source, so losing it only costs performance. As a primary store, Redis holds data that exists nowhere else, so you must design for persistence, replication and backups. Many teams start with a cache and find that a primary store needs much more care around durability and failover.

## 16: What does persistence mean in Redis at a high level?

Persistence means Redis writes its data to disk so it can restart with the same data. Redis offers two mechanisms: RDB snapshots, which save the full dataset at intervals, and AOF, which logs each write. You choose between them based on how much data loss you can accept and how fast restarts must be.

## 17: What is maxmemory, and what happens when memory is full?

maxmemory sets the limit on how much memory Redis may use for data. When it is reached, Redis follows the configured eviction policy. With the default noeviction policy, Redis returns errors for write commands that need more memory, while reads still work. Set maxmemory below the machine's RAM so the operating system and the fork used for snapshots have room.

## 18: When should a value be stored as a hash instead of a string?

Store an object as a string when the whole object is always read and written together, for example as JSON. Store it as a hash when you often read or update single fields, because HGET and HSET touch only the field you need and avoid rewriting the whole value. Hashes also let you set expiration per field in newer versions.

## 19: What is a Redis set, and where does it fit in a design?

A set is an unordered collection of unique strings. It fits tasks such as tracking which users are online, storing tags on an item, or checking membership quickly with SISMEMBER. Set operations such as SINTER and SUNION compute overlaps between groups, but they can be expensive on large sets, so use them with care.

## 20: Why are sorted sets used for leaderboards?

A sorted set keeps unique members ordered by a numeric score. Adding a point or updating a score is O(log N), and fetching a rank or a page of the top players is fast even with millions of members. This makes sorted sets the standard choice for leaderboards, priority queues and time-ordered indexes.

## 21: When would you use a list as a queue?

A list supports fast push and pop at both ends, so a producer can LPUSH jobs and a worker can RPOP them. Lists are simple and fast for basic queues. For a reliable queue that must survive worker crashes, use LMOVE or BLMOVE, which moves a job to a processing list atomically, or use Streams with consumer groups.

## 22: What is pub/sub in Redis?

Pub/sub lets publishers send messages to a channel and subscribers receive them in real time. Messages are not stored. A subscriber that is offline or disconnected misses the messages sent while it was gone. Pub/sub fits notifications and cache invalidation signals, where missing a message is acceptable or where the system can recover on its own.

## 23: What is a Redis stream?

A stream is an append-only log of entries with IDs, where each entry holds field-value pairs. Consumers read with XREAD, or with consumer groups through XREADGROUP, which tracks which entries each consumer has received and acknowledged. Streams are durable in memory until trimmed and let you replay history, which pub/sub does not.

## 24: Why are atomic counters useful in Redis?

INCR and INCRBY increase a number atomically, even when many application instances update it at the same time. This makes Redis a good place for page view counts, inventory reservations and rate limit counters. Because the increment is atomic on the server, you avoid the read-modify-write race that happens when the application reads, adds and writes back a value.

## 25: What is a Lua script in Redis, and why would you use one?

A Lua script is a small program that Redis runs on the server as one atomic operation. It is useful when several commands must succeed or fail together and must not be interleaved with other clients. Scripts reduce round trips and keep logic close to the data. Keep them short, because a long script blocks every other client while it runs.

## 26: What does MULTI and EXEC guarantee, and what does it not?

MULTI starts a transaction, EXEC runs the queued commands together, and no other client's commands run in between. If a command fails at runtime, the others still run, because Redis does not roll back. Commands that fail when queued, such as a syntax error, cause EXEC to abort. MULTI/EXEC is not a rollback mechanism, so do not treat it like a relational transaction.

## 27: What are the main Redis deployment topologies?

The simplest topology is a standalone node, which is fine for development and for caches that can be rebuilt. A primary with one or more replicas adds read scaling and failover, usually managed by Sentinel. Redis Cluster splits the keyspace across several primaries so that both memory and write throughput scale out. Each step adds operational complexity.

## 28: What does a Redis replica do?

A replica copies the data from a primary and applies its writes in the same order. Replicas let you serve read traffic from more machines and act as standby copies that can be promoted if the primary fails. Replication is asynchronous by default, so a replica can be a little behind the primary at any moment.

## 29: What is Redis Sentinel at a high level?

Sentinel is a set of separate processes that monitor a primary and its replicas, detect failures and promote a replica when the primary is down. Clients ask Sentinel where the current primary is. Sentinel needs a quorum of sentinels to agree that the primary is down, so you normally run three or more sentinels on separate machines.

## 30: What is Redis Cluster, and how does it split data?

Redis Cluster shards the keyspace across multiple primaries, each owning a set of hash slots. Each primary can have replicas that take over on failure. Clients send commands to the node that owns the key, and the cluster redirects clients when slots move. It scales memory and write throughput beyond one machine.

## 31: What is a hash slot?

A hash slot is one of 16,384 buckets that Redis Cluster uses to place keys. A key's slot is computed as CRC16 of the key modulo 16384, unless the key contains a hash tag. Each primary owns a range of slots, and moving a slot to another node is how the cluster reshards. The slot is the unit of data movement.

## 32: What is the difference between vertical and horizontal scaling for Redis?

Vertical scaling gives a single node more RAM and CPU. It is simple, but one node has a practical memory ceiling, and a larger instance makes forks for snapshots and failovers slower. Horizontal scaling adds nodes through replicas for reads or through Cluster for data and write volume. Most teams scale up first and scale out when a single node no longer fits.

## 33: How do you reason about latency with Redis?

Latency has several parts: the network round trip, the time the client waits in its own queue, and the time the server spends on the command. Most Redis commands take microseconds on the server, so a slow response usually points to network distance, a slow command, a blocked event loop or a saturated connection pool. Measure at each layer before changing the design.

## 34: Why does a connection pool matter for Redis clients?

Opening a connection costs a TCP handshake and possibly TLS and authentication, so clients reuse connections. A pool limits how many connections each application instance opens, which protects Redis from connection storms. Too small a pool causes requests to queue in the app. Too large a pool multiplies connections across many instances and can exhaust the server's maxclients limit.

## 35: What is pipelining, and when does it help?

Pipelining sends several commands in one batch and reads all the replies together, which removes a network round trip per command. It helps when one request needs many independent reads or writes, such as loading 50 cached product records. It does not make commands atomic. Use MULTI or a Lua script when the commands must run as one unit.

## 36: What are bitmaps in Redis, and when would you use them?

A bitmap is a string treated as an array of bits, addressed by offset, with commands such as SETBIT, GETBIT and BITCOUNT. Each user can be represented by one bit, so a daily active user set for a million users takes about 125 KB. Bitmaps are useful for flags, daily activity and presence over a fixed range of user IDs.

## 37: When should you use a HyperLogLog instead of a set?

A set gives exact counts, but its memory grows with every unique member. A HyperLogLog estimates the number of unique items with a fixed size of about 12 KB and a standard error near 0.81 percent. Use it for unique visitor counts where an approximate answer is fine. Use a set when you need exact membership or need to list the members.

## 38: How does Redis differ from Memcached?

Both are in-memory stores used for caching. Memcached stores simple key-value strings with multithreaded I/O and no persistence. Redis offers rich data structures, persistence, replication, pub/sub, Lua scripting and clustering. Teams pick Redis when they need more than plain caching, and Memcached when they only need a very simple, multithreaded cache.

## 39: What is Valkey, and how does it relate to Redis?

Valkey is a community fork of Redis 7.2 that began in 2024, after Redis changed its license for later versions. It is maintained under the Linux Foundation and released under the BSD 3-Clause license. Valkey keeps the same protocol and most commands, so clients work with both. The two projects have since diverged in features and release schedules.

## 40: How does the Redis license affect a team's choice?

Redis 7.4 and later were offered under the source-available RSALv2 and SSPLv1 licenses, which restrict some hosted-service uses. Redis 8.0 added the AGPLv3 license, so the project is open source again, with the other licenses still offered. Valkey stays under BSD. A team should check the license terms for its use case, especially if it offers Redis-based features as a service to others.

## 41: What durability does Redis give by default?

By default, Redis keeps data in memory and writes to disk using RDB snapshots at configured intervals. A crash can lose everything written since the last snapshot. Replication adds copies on other machines, but it is asynchronous, so acknowledged writes can still be lost during a failover. Durability needs to be set up on purpose, through AOF, replicas or both.

## 42: What is an eviction policy?

An eviction policy decides which keys Redis removes when it reaches maxmemory. Policies include noeviction, which rejects writes, and LRU, LFU and random policies that delete keys either with or without an expiration set. A cache usually uses an allkeys policy, while mixed workloads that store some data without TTLs use volatile policies to protect that data.

## 43: How do you choose between node-redis and ioredis for Node.js?

Both are mature clients. node-redis is the official client, with promise-based methods, built-in support for modules and a command API close to the Redis docs. ioredis has a long history, a rich set of options for clustering and Sentinel, and a chainable style. Pick one, use it consistently and check that it supports the topology and features you need, such as Cluster or Sentinel.

```javascript
import { createClient } from "redis";

const client = createClient({
  url: process.env.REDIS_URL,
  socket: { reconnectStrategy: (retries) => Math.min(retries * 100, 3000) },
});

client.on("error", (err) => console.error("Redis error", err));
await client.connect();
```

## 44: What are keyspace notifications?

Keyspace notifications publish events on pub/sub channels when keys change, such as set, expired or deleted. They must be enabled with the notify-keyspace-events setting. They are useful for reacting to expirations, but they are not guaranteed delivery, and enabling many event types adds overhead. Do not build critical workflows on them without a backup check.

## 45: What are Redis modules?

Modules extend Redis with new commands and data types. Examples include RediSearch for full-text and vector search, RedisJSON for JSON documents and RedisTimeSeries for time series. Some of these were bundled with Redis Stack, and newer Redis 8 releases include several of them in the core distribution. Check which modules your hosting and licensing setup supports before depending on one.

## 46: What is the difference between DEL and UNLINK?

DEL removes keys synchronously, so freeing a very large value blocks the server while memory is released. UNLINK removes the key from the keyspace immediately and frees the memory in a background thread. Use UNLINK when deleting large collections, and DEL for small keys where the difference is negligible.

## 47: Why should you avoid KEYS in production?

KEYS walks the whole keyspace in one command and blocks the server until it finishes. On a large instance this can stall every client for seconds. Use SCAN instead, which iterates in small batches with a cursor and can be paused between calls. Note that SCAN can return a key more than once, so the application must handle duplicates.

## 48: Why is Redis a common choice for session storage?

Sessions are read on almost every request, need a fast lookup by session ID and have a natural expiration. Redis gives all these features, and any app instance can read the same session. Store only the data the app needs, set a TTL on every session, and use a secure cookie with an ID that refers to the session in Redis.

## 49: What are the common managed Redis options?

Cloud providers offer managed Redis and Valkey services, such as Amazon ElastiCache and Google Memorystore, as well as Redis Cloud from Redis itself. Managed services handle patching, backups, failover and scaling for a fee. Self-hosting gives more control and lower cost at scale but requires running Sentinel or Cluster yourself. Check the feature set and version of each service, because they lag behind the open source releases.

## 50: How does Redis differ from a message broker such as Kafka?

Redis is an in-memory data store that can also carry messages through pub/sub and Streams. Kafka is a distributed log built for very large event volumes, long retention on disk and high throughput across many consumers and partitions. Use Redis for lightweight, low-latency messaging with a modest retention window. Use Kafka when you need durable, long-lived event logs and large-scale replay.

# Moderate Questions (51-100)

## 51: How do you choose a TTL for a cache entry?

Start from how stale the data can be before users notice or the business is harmed. A product price shown to users might tolerate a few minutes, while a currency rate might need seconds. Also consider how often the data changes and how expensive it is to rebuild. Measure the hit ratio and the database load after changes, and adjust the TTL from real numbers rather than guesses.

## 52: How do you invalidate cache entries when the source data changes?

The most reliable approach is to delete the cache key in the same code path that writes the database, after the write succeeds. Use TTLs as a backstop, so a missed invalidation does not keep stale data forever. For many dependent keys, track them with a set or use a version number in the key, so one change makes all old keys unreachable.

```javascript
async function updateProduct(client, db, id, changes) {
  await db.products.update(id, changes); // write the source of truth first
  await client.del(`product:${id}`); // then invalidate the cache entry
}
```

## 53: What is the trade-off between deleting a cache key and updating it on write?

Deleting is simpler and safer, because the next read rebuilds the value from the source of truth. The cost is one extra miss after each write. Updating the key keeps reads fast, but it can race with other writers and can write a value that was computed from older data. Most systems delete on write and rely on cache-aside reads to refill the key.

## 54: What is a cache stampede, and how do you prevent it?

A cache stampede happens when a popular key expires and many requests miss at the same moment, so they all query the database for the same value. To prevent it, let only one request rebuild the value using a short lock with SET NX, have other requests wait briefly or serve a stale value, or refresh the key early before it expires.

## 55: What are cache penetration, cache breakdown and cache avalanche?

Cache penetration happens when requests ask for keys that do not exist, so every request reaches the database. Cache breakdown is a stampede on one hot key that just expired. Cache avalanche is many keys expiring together or Redis going down, which overloads the database. Each needs a different fix: validate input or cache nulls for penetration, use locks for breakdown, and add TTL jitter and high availability for avalanche.

## 56: How do you cache null results safely?

When a lookup finds nothing, store a marker value with a short TTL, such as a sentinel string, so that repeated requests for the missing item do not reach the database. The TTL must be short, so that the item can appear soon after it is created. Use a separate, clearly named marker value, and never treat it as real data.

## 57: How does TTL jitter help?

If many keys are written with the same TTL in the same batch, they all expire at the same moment and cause a spike of misses. Adding a random amount to each TTL spreads the expirations over time. For example, use a base of 300 seconds plus a random value up to 60 seconds. This simple change often removes periodic database spikes.

```javascript
function ttlWithJitter(baseSeconds, jitterSeconds = 60) {
  return baseSeconds + Math.floor(Math.random() * jitterSeconds);
}

await client.set("product:42", JSON.stringify(product), {
  EX: ttlWithJitter(300),
});
```

## 58: How do you implement a single-flight lock for cache rebuilds?

Try to acquire a short lock key with SET NX PX. The request that gets the lock loads the value and writes the cache. Requests that do not get the lock wait briefly and read the cache again, or fall back to a stale copy. The lock needs a TTL so a crashed rebuilder does not block others forever. Keep the lock time short and make the rebuild itself idempotent.

## 59: How does stale-while-revalidate work with Redis?

Store the value with two timestamps or two keys: a soft expiry that marks the value as stale, and a hard TTL that removes it. When a request finds a stale value, it returns it right away and starts one background refresh with a lock. Users get fast responses and the data catches up shortly after. This suits data where a few seconds of staleness is acceptable.

## 60: How do you version cache keys?

Include a schema or version number in the key, such as `v3:product:42`, so a deploy that changes the cached format does not read old values that the new code cannot parse. Old keys expire on their own through their TTLs. Bump the version when the format changes, and monitor the memory used by the old version during the rollout.

## 61: How do you build a fixed window rate limiter with Redis?

For each client and time window, increment a counter with INCR and set its expiration with EXPIRE when the counter is first created. If the count is above the limit, reject the request. The window key includes the current window number, for example the minute, so the counter resets naturally. Set the TTL in the same atomic step to avoid counters with no expiration.

```javascript
async function allowFixedWindow(client, userId, limit, windowSeconds) {
  const window = Math.floor(Date.now() / 1000 / windowSeconds);
  const key = `rl:fixed:${userId}:${window}`;
  const count = await client.incr(key);
  if (count === 1) await client.expire(key, windowSeconds);
  return count <= limit;
}
```

## 62: What is the weakness of fixed window rate limiting, and how does a sliding window fix it?

A fixed window allows a burst at the boundary: a client can send the full limit at the end of one window and the full limit at the start of the next, which doubles the rate for a short time. A sliding window log counts requests in the last N seconds, so the limit applies to any rolling period. It costs more memory, since it keeps each request timestamp.

## 63: How do you implement a sliding window rate limiter with a sorted set?

Store each request timestamp as a member with the timestamp as the score in a sorted set. Before counting, remove entries older than the window with ZREMRANGEBYSCORE, add the new request and count the remaining members with ZCARD. Run these steps in a MULTI block or a Lua script so that concurrent requests do not race. Use a unique member per request, such as the timestamp plus a random suffix.

```javascript
async function allowSlidingWindow(client, userId, limit, windowMs) {
  const key = `rl:slide:${userId}`;
  const now = Date.now();
  const results = await client
    .multi()
    .zRemRangeByScore(key, 0, now - windowMs)
    .zAdd(key, [{ score: now, value: `${now}:${Math.random()}` }])
    .zCard(key)
    .pExpire(key, windowMs)
    .exec();
  const count = results[2];
  return count <= limit;
}
```

## 64: How do you implement a token bucket in Redis?

A token bucket stores the number of tokens and the last refill time for each client. On each request, a Lua script computes how many tokens to add based on the elapsed time, caps the total at the bucket size, and takes one token if one is available. Doing this in a script keeps the read, the update and the decision atomic. Token buckets allow short bursts while holding a steady average rate.

## 65: How do you enforce a rate limit across many app instances?

Put the counter in Redis rather than in each app process, so all instances share the same count. Use atomic commands or a Lua script so that concurrent requests cannot both pass when only one slot is left. Decide what happens if Redis is unavailable, because a rate limiter that fails closed can block all traffic and one that fails open can allow abuse.

## 66: How do you acquire a distributed lock in Redis?

Use SET with NX and PX: SET lock:key token NX PX 10000. NX makes the command succeed only if the key does not exist, and PX sets a TTL so the lock expires if the holder dies. The value should be a random token that identifies the holder. Without NX the set would overwrite another holder's lock.

```javascript
import { randomUUID } from "node:crypto";

async function acquireLock(client, name, ttlMs) {
  const token = randomUUID();
  const ok = await client.set(`lock:${name}`, token, { NX: true, PX: ttlMs });
  return ok === "OK" ? token : null;
}
```

## 67: How do you release a Redis lock safely?

Release the lock only if it still holds your token. A plain DEL can remove a lock that expired and was taken by another client. Use a Lua script that compares the stored value with your token and deletes the key only when they match. The check and the delete must be in one script so they are atomic.

```javascript
const RELEASE_SCRIPT = `
if redis.call('get', KEYS[1]) == ARGV[1] then
  return redis.call('del', KEYS[1])
else
  return 0
end`;

async function releaseLock(client, name, token) {
  return client.eval(RELEASE_SCRIPT, {
    keys: [`lock:${name}`],
    arguments: [token],
  });
}
```

## 68: What is a fencing token, and why does a lock need one?

A fencing token is a number that increases every time a lock is granted. The holder sends it with each write to the storage system, and the storage rejects writes with a token older than the newest one it has seen. This protects against a client that paused, lost its lock to a timeout and then wrote stale data. Redis locks alone cannot stop that, because the storage does not know the lock expired.

## 69: What is Redlock, and what are the criticisms?

Redlock is an algorithm that acquires the same lock on a majority of several independent Redis primaries. Martin Kleppmann and others argued that it assumes bounded network delays and clock behavior that real systems do not have, so it can grant the same lock to two clients. The discussion showed that lock safety with timing assumptions needs fencing tokens. Many teams use a single Redis instance or a managed lock service for efficiency locks and reserve stronger systems for correctness.

## 70: When should you not use Redis for a lock?

Do not use a Redis lock when a duplicate execution would cause money loss, legal problems or corrupted state, unless you also have fencing or idempotent writes in the storage. Redis locks suit cases where a rare double run is harmless, such as sending a digest email twice or refreshing a cache. For strict mutual exclusion, use a database row lock, a transaction or a consensus-based coordination service.

## 71: How do you store sessions in Redis?

Store a session under a random, unguessable ID, and keep only the data the app needs, such as user ID, roles and a CSRF token. Set a TTL when the session is created and refresh it on activity. Serialize with a stable format and keep the value small, so that session reads do not become a hot spot. The browser cookie holds only the session ID, with HttpOnly, Secure and SameSite flags.

## 72: How do you implement sliding session expiration?

On each authenticated request, call EXPIRE or PEXPIRE on the session key to extend its lifetime. To reduce write load, refresh the TTL only when the remaining time falls below a threshold, not on every request. Also set an absolute maximum lifetime, so a session cannot stay alive forever through constant use. Combine both limits in the session logic.

## 73: How do you build a leaderboard with sorted sets?

Use ZADD with the player's score as the score and the player ID as the member. ZINCRBY updates a score atomically. To show the top players, use ZREVRANGE or ZRANGE with the REV option and scores, and to show one player's position, use ZREVRANK. Pagination uses the index range, so a page of 50 results costs the same at any depth.

```javascript
await client.zAdd("leaderboard:weekly", [{ score: 1200, value: "player:7" }]);
await client.zIncrBy("leaderboard:weekly", 35, "player:7");

const top10 = await client.zRangeWithScores("leaderboard:weekly", 0, 9, {
  REV: true,
});
const rank = await client.zRevRank("leaderboard:weekly", "player:7"); // 0-based
```

## 74: How do you handle ties in a leaderboard?

Sorted sets order equal scores by member name in lexicographic order, which may not match your business rule. A common approach is to encode a tiebreaker into the score, such as the points multiplied by a large factor plus a value that represents the time the score was reached, earlier times ranking higher. Keep the encoding within the precision of a double, which is 53 bits of integer range, and document the rule.

## 75: How do pub/sub and real-time features fit together, and what delivery guarantees exist?

Pub/sub is fire-and-forget. A message goes to the subscribers connected at that moment, and nothing is stored or resent. This works for presence updates, live dashboards and typing indicators, where the next update fixes a missed one. For messages that must not be lost, store them in a stream or a database and use pub/sub only to notify that new data is ready.

## 76: When do you pick pub/sub and when do you pick Streams?

Pick pub/sub for transient signals where every connected subscriber should get the message now and a missed message does not matter, such as cache invalidation hints or live presence. Pick Streams when messages must be stored, processed by a group of workers, retried after failure or replayed later. Streams cost memory until trimmed, so set a retention limit that matches the recovery window you need.

## 77: How do consumer groups work in Streams, and how do you handle failed messages?

A consumer group gives each entry to one consumer in the group, and XREADGROUP tracks which entries are pending for each consumer. A consumer calls XACK after it finishes a message. If a consumer crashes, its pending messages stay unacknowledged, and another consumer can claim them with XAUTOCLAIM after an idle timeout. Count deliveries and move repeatedly failing messages to a dead letter stream.

```javascript
await client
  .xGroupCreate("orders", "billing", "0", { MKSTREAM: true })
  .catch(() => {});

const batch = await client.xReadGroup(
  "billing",
  "worker-1",
  [{ key: "orders", id: ">" }],
  {
    COUNT: 10,
    BLOCK: 5000,
  },
);

for (const stream of batch ?? []) {
  for (const { id, message } of stream.messages) {
    await handleOrder(message);
    await client.xAck("orders", "billing", id);
  }
}
```

## 78: How do you build a reliable queue with lists?

Use LMOVE or BLMOVE to move a job from the ready list to a processing list in one atomic step. The worker processes the job and then removes it from the processing list with LREM. If the worker crashes, a recovery job moves items that have been in the processing list too long back to the ready list. Keep the job ID and attempt count in the job data so retries stay safe.

## 79: How do job queue libraries use Redis?

Libraries such as BullMQ store each job as a hash, put its ID in lists or sorted sets for ready, delayed and active states, and use Lua scripts so state changes are atomic. Workers take jobs with blocking commands and renew locks while processing. They handle retries, backoff, rate limits and concurrency. Using a library avoids many edge cases of hand-built queues, but you still need to understand Redis memory use and persistence for the queue data.

## 80: How do you schedule delayed jobs with Redis?

Store each job ID in a sorted set with the due time, in milliseconds, as the score. A worker polls for entries whose score is less than or equal to the current time with ZRANGEBYSCORE. To claim them, it removes each entry with ZREM and pushes the job to the ready queue only if ZREM returned 1. Doing the read and the claim in a Lua script avoids two workers running the same job.

## 81: How do you do geospatial lookups in Redis?

Store each point with GEOADD using a longitude, latitude and member name. Find nearby members with GEOSEARCH, giving a center point or member and a radius or box, and ask for distances and coordinates in the result. Redis stores the points in a sorted set using a geohash score, so the index is compact and searches are fast for typical city-sized radii.

```javascript
await client.geoAdd("drivers:berlin", [
  { longitude: 13.405, latitude: 52.52, member: "driver:1" },
  { longitude: 13.41, latitude: 52.53, member: "driver:2" },
]);

const nearby = await client.geoSearchWith(
  "drivers:berlin",
  { longitude: 13.4, latitude: 52.52 },
  { radius: 2, unit: "km" },
  ["WITHDIST"],
  { SORT: "ASC", COUNT: 10 },
);
```

## 82: How would you handle frequent location updates for moving drivers?

Each update is a GEOADD on the existing key, which replaces the position for that member. The write rate can be high, so shard the index by city or region to spread the load and keep each key small. Store only the latest position in Redis and send the history to a time series store or a log. Sorted set members have no TTL of their own, so track a last-seen time for each driver in a separate sorted set and periodically remove drivers whose last update is too old with ZREM.

## 83: How do you count unique visitors with HyperLogLog?

Call PFADD with the visitor ID for each event and PFCOUNT to read the estimate. You can merge daily HyperLogLogs with PFMERGE to get a weekly unique count without storing every visitor. The estimate is within about 0.81 percent of the true count on average, and the memory is fixed. Do not use it when a billing or compliance number must be exact.

## 84: How do you track daily active users with bitmaps?

Map each user to a numeric ID and keep one bitmap per day, with SETBIT setting the bit for each active user. BITCOUNT gives the daily active count. BITOP AND or BITOP OR across several days gives users active on every day or on any day. This only works when user IDs are dense integers, and sparse IDs waste memory.

## 85: How do you use pub/sub to invalidate a local cache?

Keep a small in-process cache in each app instance and publish a message to a channel whenever a shared value changes. Each instance subscribes and drops the matching local entry. Because pub/sub does not store messages, an instance that restarts or reconnects should clear its local cache, and entries should still have a short TTL as a backstop.

## 86: What are the risks of using Redis as a write-behind buffer?

Writes live only in Redis until the flush, so a crash, failover or eviction can lose them. A failed flush can also leave the database inconsistent if the worker does not track which writes are done. Mitigate with AOF persistence set to every second or always, replicas, idempotent database writes and a dead letter path. Do not put eviction on keys that hold unflushed writes.

## 87: How does hash field expiration work?

Redis 7.4 added per-field expiration for hashes, with commands such as HEXPIRE, HTTL and HPERSIST. This lets one hash hold several items with their own lifetimes, such as a user with a session token and a cart that expire at different times. Redis 8 added HGETEX, HSETEX and HGETDEL to set or read fields with expiration in one command. Check the server version before you rely on these commands.

## 88: When does pipelining help the most?

Pipelining helps most when the application makes many small, independent calls and the network round trip dominates the latency. Loading a page that needs 30 keys is much faster with one pipeline than with 30 sequential calls. Keep batches moderate, such as a few hundred commands, so that reply buffers stay small and one slow reply does not delay all others.

```javascript
const keys = ["product:1", "product:2", "product:3"];
const multi = client.multi();
for (const key of keys) multi.get(key);
const values = await multi.exec();
```

## 89: How do you choose between MULTI/EXEC and a Lua script?

MULTI/EXEC queues commands and runs them together, but it cannot use the result of one command to decide the next one. A Lua script can read values, branch on them and write, all atomically on the server. Use MULTI for simple batches of writes, and a Lua script or a Redis function when the logic depends on data read during the same operation. Keep scripts short and deterministic.

## 90: What problems do big keys cause, and how do you find them?

A key with millions of members or a huge string blocks the server while it is read or deleted, uses memory unevenly across cluster nodes and slows replication. Find large keys with redis-cli --bigkeys, which samples the keyspace, or with MEMORY USAGE on specific keys. Fix them by splitting collections into buckets, paginating reads with HSCAN or SSCAN, and deleting with UNLINK.

## 91: What is a hot key, and how do you handle it?

A hot key is one key that receives a disproportionate share of requests, such as a global configuration or a viral product. In Cluster, all traffic for that key hits one primary, so it becomes a bottleneck regardless of cluster size. Handle it by caching it in the application for a short time, by replicating it under several suffixed keys and reading a random one, or by moving reads to replicas.

```javascript
const SHARDS = 8;

async function getHotValue(client, base) {
  const shard = Math.floor(Math.random() * SHARDS);
  return client.get(`${base}:shard:${shard}`);
}
```

## 92: How do you diagnose high latency in Redis?

Start with SLOWLOG GET to see commands above the threshold, LATENCY LATEST and LATENCY DOCTOR to find spikes by event, and INFO to check connected clients, blocked clients and memory. Look for big keys, expensive commands such as KEYS or large SMEMBERS, forks during snapshots, swapping at the operating system level and network delays between the app and Redis.

## 93: How do you find out how much memory a key uses?

MEMORY USAGE key returns the bytes used by one key, including its overhead. INFO memory shows the total used memory, the RSS reported by the operating system and the fragmentation ratio. For a sample of keys, combine SCAN with MEMORY USAGE in a script run off-peak, and avoid running it against the full keyspace at once.

## 94: Why is MONITOR dangerous in production?

MONITOR streams every command the server processes to the client. This adds a lot of overhead and can reduce throughput noticeably on a busy node, and the output may contain sensitive values. Use it briefly on a staging copy or a single replica for debugging, and prefer SLOWLOG, INFO and application-level logs for everyday diagnosis.

## 95: How should a Node.js app handle Redis connection errors and reconnection?

The client should reconnect with a backoff, so a restart of Redis does not trigger a storm of attempts. Register an error listener, since an unhandled error event can crash the process. Requests issued while the connection is down should fail fast or fall back to the database, depending on the feature. Queue depth must be bounded, so memory does not grow while Redis is unavailable.

## 96: How do you set timeouts and retries for Redis calls?

Set a short command timeout, usually a few hundred milliseconds for interactive requests, so that slow Redis calls do not hold up the whole request. Retry only idempotent operations, and use exponential backoff with jitter, with a small retry limit. Retries multiply load during an incident, so many teams cap retries across the whole service with a circuit breaker.

## 97: How do you keep a Redis cache consistent with the database?

Writing to the cache and the database in the app is prone to races and missed invalidations. A more reliable design publishes database changes from the change log, such as a Postgres logical replication stream or a CDC tool like Debezium, and a consumer deletes the matching cache keys. Pair it with TTLs, so a missed event causes only temporary staleness.

## 98: How do you handle distributed counters at high write rates?

A single counter key receives every increment, so it can become a hot key. Increment local counters in each process and flush them to Redis in batches with INCRBY every few seconds. For exact totals this adds delay, so read the totals with that lag in mind. For very high rates, split the counter into several keys and sum them on read.

## 99: When would you add vector search to a Redis-based system?

Add it when users search by meaning, such as similar products or support articles, and keyword matching is not enough. Redis 8 includes vector sets as a beta type, and the RediSearch module adds vector fields with indexes for filtering by other attributes. Store the embeddings near the source data, keep the index small, and measure recall and latency before choosing the approach.

## 100: How do you test code that depends on Redis?

Run a real Redis in tests, using a Docker container or a locally installed server, so that commands, TTLs and Lua scripts behave as they do in production. Use a separate database number or a unique key prefix per test run, and flush only that test namespace. Mocks are useful for unit tests of logic, but they miss behavior such as atomicity, expiration and error replies.

# Advanced Questions (101-150)

## 101: Design a caching layer for a product catalog that gets 50,000 reads per second.

Put the read path behind cache-aside with a key per product and per listing page, using a versioned prefix. Use TTLs with jitter, locks for rebuilds on hot keys and a short local cache in each app instance for the most popular items. Invalidate on catalog writes through a change event, and keep a fallback to the database when Redis is down. Size the cluster from the working set, not the whole catalog, and measure hit ratio, p99 latency and database load per key group.

## 102: Design a rate limiter for a public API that runs in several regions.

Use a per-region counter so that the hot path does not cross regions, and accept that a client can exceed the global limit by a small margin during a sync window. Each region shares its usage with the others on a short interval through a stream or a replicated store. Pick a token bucket for bursts and a sliding window for strict fairness. Decide which limits are strict, such as billing quotas, and which are soft, such as abuse protection, because strict limits need a single source of truth.

## 103: Design a real-time leaderboard for 10 million players.

Use one sorted set per season or region, so each key stays a manageable size, and shard large boards into buckets by score range. Batch score updates from game servers and apply them with ZINCRBY in pipelines. Show the top 100 from a cached snapshot refreshed every few seconds, and let players query their own rank directly. Plan for a sorted set of 10 million members to use a lot of memory, and test the memory footprint before choosing the layout.

## 104: Design notification fan-out with Redis Streams.

Write each event once to a stream, and have per-channel consumer groups for email, push and in-app delivery. Each group processes entries independently, so a slow channel does not delay the others. Use XAUTOCLAIM for stuck messages, a dead letter stream for poison messages and an idempotency key per notification and recipient. Trim the stream by time or length to match the replay window that the business needs.

## 105: Design a session store that survives a regional failure.

Use a primary in one region with asynchronous replication to a standby region, and accept that the last few seconds of session writes can be lost on failover. Keep sessions small and reconstructable, so a lost update forces a re-login rather than corrupt data. Use a managed service with cross-region replication, or an active-active offering if the business needs writes in both regions. Make the failover path tested, and define in advance whether users are logged out or allowed through with a fresh session.

## 106: How does RDB persistence work, and what does it cost?

RDB saves a point-in-time snapshot of the dataset to a file. Redis forks the process, and the child writes the snapshot while the parent keeps serving clients. Pages that the parent changes after the fork are copied, so memory use can grow during a snapshot, especially on write-heavy nodes. The fork itself can pause the server on very large instances, so keep the dataset per node within a size the snapshot can handle.

## 107: How does AOF persistence work, and what are the fsync options?

AOF logs each write command to a file, which Redis replays on restart. The appendfsync setting controls how often the log is flushed to disk. The always option is the safest and slowest, everysec flushes once per second and can lose about one second of writes, and no leaves flushing to the operating system. Most production setups use everysec for a good balance of durability and speed.

## 108: How does AOF rewrite work, and what changed with multi-part AOF?

Over time the log grows, so Redis rewrites it into a compact form that reflects the current data. Since Redis 7.0, the AOF is split into a base file and incremental files, listed in a manifest. The rewrite creates a new base, and the old files are removed after the switch. This reduces the disk space needed during a rewrite and makes recovery more predictable.

## 109: How do you choose between RDB, AOF or both?

RDB gives compact backups and fast restarts with some data loss risk between snapshots. AOF gives smaller windows of data loss but larger files and slower restarts. Using both gives the snapshot for fast recovery and the log for recent writes. For a cache, persistence may not be needed at all. For a primary store, enable AOF and keep regular RDB backups copied off the machine.

## 110: How does replication work, including partial resync?

A replica connects to the primary and asks for a full sync, which means the primary creates an RDB snapshot and sends it, followed by a stream of new writes. The primary keeps a replication backlog, a buffer of recent writes. If a replica disconnects briefly, PSYNC lets it resume from its offset if the backlog still has the missing writes. A longer outage forces a full resync, which can be expensive.

## 111: What data loss can happen with asynchronous replication?

The primary acknowledges a write to the client before the replica has it. If the primary fails and a replica is promoted, the writes that the replica did not receive are lost, even though the client saw success. The window is the replication lag at the time of the failure. Limit it by watching replica lag, setting min-replicas-to-write and accepting that the guarantee is still not strict.

## 112: What does WAIT do, and what does it not guarantee?

WAIT numreplicas timeout blocks the client until the given number of replicas have acknowledged all of its previous writes, or the timeout expires. It returns the number of replicas that confirmed. It reduces the window of loss for a specific critical write. It does not make the write durable across a failover, because a sentinel or cluster can still promote a replica that did not confirm, and WAIT does not roll back the primary.

## 113: How does Sentinel decide that a primary is down, and what happens next?

Each sentinel marks the primary as subjectively down (SDOWN) when it gets no valid reply within the configured timeout. When a quorum of sentinels agree, the primary is objectively down (ODOWN). A sentinel leader is then elected by majority, and it selects the best replica, promotes it, reconfigures the other replicas to follow it and tells clients the new address. Failover takes at least the configured timeout, so tune it against your recovery goals.

## 114: What split-brain risks exist with Sentinel, and how do you reduce them?

If the primary is isolated from the sentinels and clients but keeps running, clients on its side can keep writing while a new primary is elected elsewhere. When the partition heals, the old primary's writes are discarded, so data is lost. Reduce the risk by placing sentinels in at least three failure domains, setting min-replicas-to-write and min-replicas-max-lag so an isolated primary stops accepting writes, and making clients handle connection loss gracefully.

## 115: How does Redis Cluster assign keys to nodes?

The cluster has 16,384 hash slots. A key's slot is CRC16 of the key modulo 16384, and each primary owns a set of slots. The client keeps a slot map and sends each command to the owner. When slots are moved, the nodes answer with redirections, so clients update their maps. Adding nodes means moving some slots, not rehashing all the keys.

## 116: How do hash tags work, and what do they cost?

A hash tag is a part of the key inside braces, such as user:{42}:cart and user:{42}:profile. Redis computes the slot from only the text inside the braces, so both keys land on the same node. This allows multi-key operations and transactions across them. The cost is that all those keys share one node, so a large tag group can become a hot spot, and the tag must be chosen so the groups stay balanced.

## 117: How do MOVED and ASK redirections work?

MOVED means the slot is permanently owned by another node, and the client should update its slot map and retry there. ASK means the slot is being migrated and this specific key has already moved, so the client sends an ASKING command and retries on the target node without updating its map. Good cluster clients handle both automatically, and a high rate of redirections usually means the slot map is stale or resharding is ongoing.

## 118: What risks come with resharding a Redis Cluster?

Resharding moves slots with MIGRATE, one key at a time, and during the move the source and target both serve parts of the slot. Large keys make migration slow and can block the source node while they move. Clients may see extra latency and redirections. Move slots in small batches off-peak, watch for big keys first and monitor for timeouts and errors during the process.

## 119: What is CROSSSLOT, and how do you design around it?

Cluster rejects a command that touches keys in different slots, such as MGET across unrelated keys or a transaction across two keys in different slots. The error is CROSSSLOT. Design around it with hash tags for keys that must be used together, by splitting the work into separate commands on each key, or by keeping related data in one key, such as a hash. Avoid tags that put too much data on one node.

## 120: How does failover work in Redis Cluster?

Each primary has replicas that send heartbeats to the other nodes over the cluster bus. If a primary is unreachable for longer than cluster-node-timeout, other primaries mark it as failing and a majority of primaries must agree. A replica of that primary then requests votes with a higher configuration epoch and is promoted. Clients are redirected to the new primary once the slot ownership updates spread through the cluster.

## 121: What happens to acknowledged writes during a partition in Redis Cluster?

Replication is asynchronous, so a primary can acknowledge a write that its replicas have not received. If the primary is partitioned from the majority and a replica is promoted, the writes on the old primary are lost when it rejoins. The cluster also keeps accepting writes on the minority side for up to the node timeout. Set cluster-node-timeout with this in mind and use WAIT for writes that must survive failover.

## 122: How do the eviction policies differ in practice?

allkeys-lru and allkeys-lfu evict any key, which suits a pure cache. volatile policies evict only keys that have a TTL, which protects keys without expiration. LRU favors recently used keys, while LFU keeps keys that are used often over time, which handles scan traffic better. Redis samples a small set of keys rather than tracking the exact order, so the maxmemory-samples setting trades accuracy for CPU.

## 123: How does Redis account for memory, and why do used and RSS differ?

used_memory counts the memory Redis allocates for data and internal structures. RSS is the memory the operating system reports for the process, which includes allocator fragmentation and pages used by forks. The mem_fragmentation_ratio shows the gap. A ratio well above 1.5 means fragmentation wastes memory, and a ratio below 1 can mean the process is swapping. Plan capacity with the RSS and a margin for forks.

## 124: How does Redis use threads, and what do I/O threads change?

Command execution remains on one main thread. Since Redis 6, optional I/O threads handle reading and writing client sockets, and the io-threads setting controls how many. This helps when network I/O is the bottleneck on a machine with many cores. It does not speed up a single slow command, and a single large command still blocks other clients.

## 125: How do compact encodings affect memory and performance?

Small hashes, lists, sets and sorted sets use compact encodings such as listpack, which store elements contiguously in memory. They use much less memory than hash tables or skip lists. Once a collection passes a size or value threshold, Redis converts it to the full encoding. Tune the thresholds, such as hash-max-listpack-entries, only after measuring, because the conversion can cause a sudden memory increase.

## 126: How do you migrate from a single node to Redis Cluster with no downtime?

Start by checking the keys for multi-key commands, Lua scripts and transactions that span keys, because those must be rewritten or grouped with hash tags. Then use a cluster-aware client, add the new nodes, and move the data with a migration tool or by replicating the single node into the cluster. Cut over the application after the data has caught up, and keep a rollback path. Test the same steps on a copy of production data first.

## 127: How do you secure a Redis deployment?

Do not expose Redis to the internet. Bind it to private interfaces, keep protected mode on, require authentication with ACL users and passwords, enable TLS for traffic that crosses networks and restrict access with firewall rules or security groups. Rename or disable dangerous commands through ACLs, such as FLUSHALL, CONFIG and KEYS, for application users. Keep the server version patched.

## 128: How do ACLs work in Redis?

Each ACL user has a password, a set of allowed commands or categories and a set of key patterns it may access. A user for the web app might allow GET and SET on app keys only, while an admin user has full access. ACL rules are set with ACL SETUSER and stored in the server or in an ACL file. Give each service its own user, so a leaked credential has a limited blast radius.

## 129: What are the risks of Lua scripts, and what are Redis Functions?

A Lua script runs atomically, so a long or looping script blocks the whole server, and clients see no responses until it ends. SCRIPT KILL can stop a script that has not written anything, but not one that has. Redis Functions, added in Redis 7.0, are libraries that are loaded into the server and called by name with FCALL. They are easier to version and manage than ad hoc scripts sent by clients, but they still must be short.

## 130: What happens to the application when Redis is down?

The answer depends on the feature. A cache can fail open, so the app reads from the database, but the database must be able to take the extra load. A rate limiter may fail open to avoid blocking users, or fail closed to protect the backend, depending on the risk. Sessions often fail closed, because the app cannot verify the user. Decide per feature, write down the decision and test it with Redis turned off.

## 131: How do you avoid a thundering reconnection after a failover?

When a failover happens, every app instance reconnects and retries at once, which can overload the new primary. Use reconnection backoff with jitter in every client, cap the number of concurrent reconnect attempts and warm the cache gradually instead of restoring all traffic at once. Check that the clients follow the Sentinel or cluster topology change rather than caching the old address.

## 132: A p99 latency spike happens every few minutes. How do you diagnose it?

Check whether the spikes line up with RDB snapshots or AOF rewrites, since the fork and copy-on-write work can pause the server on large instances. Look at SLOWLOG and LATENCY DOCTOR for expensive commands, big key deletions or expiry storms. Check transparent huge pages, which can slow forks and memory access, and set it to madvise or never on the host. Correlate the timestamps with cron jobs, deploys and cache TTL boundaries before changing the design.

## 133: Memory on a Redis node grows without limit in production. What do you check?

Confirm maxmemory is set and the eviction policy fits the use case, since noeviction means writes will fail rather than memory dropping. Find which key prefixes use the most memory with sampling and MEMORY USAGE, and check for keys without TTLs that should have them. Look for a growing stream, a list or a sorted set that is never trimmed, and for a client bug that writes unique keys per request. Also check the fragmentation ratio and the size of the fork's copy-on-write memory.

## 134: A single hot key gets 100,000 reads per second. How do you handle it?

First confirm it is one key with redis-cli --hotkeys, which needs an LFU eviction policy, or with monitoring on the top keys. Serve it from a local in-process cache with a very short TTL, so most reads never reach Redis. If it still overloads a node, replicate the value across several suffixed keys or spread the reads to replicas. Also ask whether the data could be pushed to the clients or served from a CDN.

## 135: After moving to Cluster, a command fails with CROSSSLOT. What do you do?

Find the command that uses keys in different slots, which the error message names. For a multi-key read, use separate commands per key or group the keys in the application. For a transaction or script that needs several keys, put them under one hash tag, after checking that the tag does not overload one node. Test the affected endpoints with a cluster locally, because a standalone test server hides this error.

## 136: Replica lag keeps growing. Why, and what do you do?

Replicas fall behind when the primary's write rate exceeds the replica's apply rate, when the network between them is slow or when a big key or slow command blocks replay. Check INFO replication for the offset difference and the link state, and check the replica's CPU and disk. Reduce write volume, split large keys, move reads off the replica if it is overloaded and reconsider the replica's size or placement.

## 137: How do you run Redis across multiple regions?

There are three common designs. Asynchronous replication from one primary region to others gives read locality and disaster recovery, with the primary still handling writes. Active-active systems such as Redis Enterprise's CRDT-based replication allow writes in each region and merge them with conflict rules. Application-level replication publishes changes through a log and lets each region maintain its own data. Choose based on how much write locality and conflict handling the data needs.

## 138: How would you design a presence system for 5 million concurrent users?

Store each user's last heartbeat in a sorted set or a hash, sharded by user ID across several Redis nodes, and update it with a cheap command on each heartbeat. Mark users offline when their score is older than a threshold, using a background sweeper that reads in batches with ZRANGEBYSCORE. Publish presence changes only for users who have subscribers, to save fan-out. Reads for a friend list should use a pipeline and cache results for a few seconds.

## 139: How would you design a ride-sharing location service across many cities?

Shard by city or geographic cell, so that each key holds a bounded number of drivers and queries touch one or a few shards. Use GEOADD for position updates and GEOSEARCH for nearby lookups, with a short sliding window of last-seen times to remove stale drivers. Keep the location write path independent from the trip matching path. Plan for cell boundaries, where a search near the border must query neighboring cells.

## 140: How do you design idempotent consumers for Streams that may redeliver messages?

Streams give at-least-once delivery, so a message can be processed twice after a crash between processing and XACK. Store an idempotency key for each message in the database or in Redis with SET NX and a TTL that covers the retry window. Make the side effect and the idempotency record commit together where possible. The consumer must treat a repeated message as a no-op.

## 141: How do you control the size of a stream?

Trim on write with XADD MAXLEN ~ to keep an approximate length, which is cheap because Redis trims whole macro nodes. Use MINID to trim by message ID for time-based retention. Keep the retention long enough to cover the slowest consumer and the recovery window, and watch the pending entries list, since entries that are never acknowledged keep consumer group state alive until they are claimed or removed. Monitor XINFO STREAM and XINFO GROUPS for lag.

## 142: How do you design a multi-tenant Redis setup?

Options range from one instance per tenant, which gives strong isolation and high cost, to one shared instance with key prefixes and ACL users per tenant, which is cheap but shares fate. A middle option is a shared cluster with hash tags per tenant, so each tenant's keys stay together. Enforce key prefixes in the client library, set per-tenant memory limits through monitoring and use ACLs so one tenant cannot read another's keys.

## 143: How do you change the format of cached values in a live system?

Use a versioned key prefix, so the new code writes v2 keys while the old code keeps reading v1. Run both writes during the rollout if the source changes, and let the old keys expire through their TTLs. Once no old instances remain, stop writing the old version. Avoid a flush-all, because it causes a stampede on the database.

## 144: A bulk DEL or FLUSHALL ran against production. How do you prevent it and recover?

Prevention starts with ACLs, so application users cannot run FLUSHALL or FLUSHDB, and with a review step for scripts that delete keys in bulk. Use UNLINK and SCAN-based deletion in batches, and rate limit it. Recovery depends on persistence: restore from the latest RDB or AOF on a new instance, then replay what can be recovered from the source of truth. Afterwards, rebuild the cache slowly to avoid a stampede on the database.

## 145: How do you monitor Redis in production?

Export metrics from INFO with a Prometheus exporter or the managed service's metrics. Track memory use against maxmemory, the hit ratio, connected clients, blocked clients, evicted keys, rejected connections, replication lag, fork time, latency and slow log entries. Alert on sustained high latency, low hit ratio and replication lag, not on single spikes. Keep a dashboard per cluster and link alerts to a runbook for failover and memory pressure.

## 146: Design the caching, rate limiting and session architecture for a Node.js e-commerce site.

Use a shared Redis deployment with separate key prefixes or databases for sessions, cache and rate limits, or separate clusters if their failure modes differ. Sessions are stored with TTLs and fail closed, the catalog cache uses cache-aside with jitter and locks, and rate limits use a token bucket with a fail-open policy for browsing and a stricter policy for checkout. Replicate the cluster across zones, and use Sentinel or a managed failover. The main failure modes are a stampede after a cache flush, a hot product during a sale, a memory spike from unbounded keys and a split brain during failover.

## 147: What would you check before choosing Redis for a new feature?

Start with the data: how large it is, how long it must live and whether losing it is acceptable. Then check the access pattern, the required latency, the write rate and whether the feature needs transactions across keys. Decide on the topology and persistence, the license and hosting model and the failure behavior. If the feature needs strong consistency, complex queries or large storage, a database or a stream system may fit better.

## 148: What is the right way to compare Redis and Valkey for a new system?

Both share the protocol and most commands, so clients work with either. Compare their current features, the modules you need, the release and security patch schedule, managed service support and the license terms that apply to your use. Test your workload on the version you plan to run, because performance and feature differences grow over time. Keep the client and the connection code abstracted, so switching later is a configuration change.

## 149: What trade-offs does a design make when it uses Redis as the source of truth for some data?

You gain speed and simple data structures, but you take on the work of backups, replication, failover testing and memory planning that a database would handle. Data size is limited by memory and cost grows with it. Write durability depends on configuration, so you must choose and test AOF or replication settings. Many teams keep a copy of the data in a database and use Redis as the fast read and write layer.

## 150: How would you explain the failure modes of a Redis-backed system in an interview?

Walk through each component and what happens when it fails. A cache outage increases database load, so the design needs limits and a stampede plan. A primary failure can lose recent writes if replication is asynchronous, so the design states its recovery point. A partition can cause split brain, so writes stop on the minority side. A hot key, a big key or an unbounded keyspace can overload one node, so the design includes monitoring and limits. Naming these failures with the mitigation for each one shows that the design was thought through.
