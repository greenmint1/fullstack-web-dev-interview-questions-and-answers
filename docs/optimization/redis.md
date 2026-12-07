# Redis Optimization Interview Questions and Answers

_Last updated: December 7, 2026_

150 Redis performance and optimization interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced.

The answers cover memory use, data structure choice, pipelining, big keys, hot keys, eviction, persistence, clustering, Lua scripts and the Node.js clients `redis` (node-redis) and `ioredis`. Code examples use JavaScript with ES modules and async/await. Version notes assume Redis 7.x and 8.x.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: Why is Redis fast?](#1-why-is-redis-fast)
- [2: Is Redis single-threaded?](#2-is-redis-single-threaded)
- [3: What is the time complexity of GET and SET?](#3-what-is-the-time-complexity-of-get-and-set)
- [4: What is the time complexity of KEYS?](#4-what-is-the-time-complexity-of-keys)
- [5: How do you iterate over keys safely in production?](#5-how-do-you-iterate-over-keys-safely-in-production)
- [6: What does the COUNT option in SCAN do?](#6-what-does-the-count-option-in-scan-do)
- [7: What is a round trip, and why does it matter?](#7-what-is-a-round-trip-and-why-does-it-matter)
- [8: What is pipelining?](#8-what-is-pipelining)
- [9: How do you pipeline commands in ioredis?](#9-how-do-you-pipeline-commands-in-ioredis)
- [10: Does pipelining make Redis transactional?](#10-does-pipelining-make-redis-transactional)
- [11: How do you send many commands at once in node-redis?](#11-how-do-you-send-many-commands-at-once-in-node-redis)
- [12: What is MGET and why use it?](#12-what-is-mget-and-why-use-it)
- [13: What is MSET used for?](#13-what-is-mset-used-for)
- [14: What is a connection pool and why do you need one?](#14-what-is-a-connection-pool-and-why-do-you-need-one)
- [15: Do you need to create a new Redis client for each request?](#15-do-you-need-to-create-a-new-redis-client-for-each-request)
- [16: What is TTL and why set one on cache keys?](#16-what-is-ttl-and-why-set-one-on-cache-keys)
- [17: How do you set a key with a TTL atomically?](#17-how-do-you-set-a-key-with-a-ttl-atomically)
- [18: Why should you avoid SET followed by EXPIRE?](#18-why-should-you-avoid-set-followed-by-expire)
- [19: What is the difference between DEL and UNLINK?](#19-what-is-the-difference-between-del-and-unlink)
- [20: What is maxmemory?](#20-what-is-maxmemory)
- [21: What are eviction policies?](#21-what-are-eviction-policies)
- [22: Which eviction policy is best for a cache?](#22-which-eviction-policy-is-best-for-a-cache)
- [23: What does noeviction do?](#23-what-does-noeviction-do)
- [24: How do you check memory use?](#24-how-do-you-check-memory-use)
- [25: How much memory does a single key use?](#25-how-much-memory-does-a-single-key-use)
- [26: What is key overhead in Redis?](#26-what-is-key-overhead-in-redis)
- [27: Why use hashes instead of many small string keys?](#27-why-use-hashes-instead-of-many-small-string-keys)
- [28: What are listpack and intset encodings?](#28-what-are-listpack-and-intset-encodings)
- [29: What config options control the compact encodings?](#29-what-config-options-control-the-compact-encodings)
- [30: What is a big key?](#30-what-is-a-big-key)
- [31: How do you find big keys?](#31-how-do-you-find-big-keys)
- [32: What is the cost of LRANGE 0 -1 on a big list?](#32-what-is-the-cost-of-lrange-0--1-on-a-big-list)
- [33: What is a sorted set good for?](#33-what-is-a-sorted-set-good-for)
- [34: Is a list or a set faster for membership checks?](#34-is-a-list-or-a-set-faster-for-membership-checks)
- [35: What is a HyperLogLog?](#35-what-is-a-hyperloglog)
- [36: What is a bitmap used for in Redis?](#36-what-is-a-bitmap-used-for-in-redis)
- [37: How do you avoid a cache stampede when a popular key expires?](#37-how-do-you-avoid-a-cache-stampede-when-a-popular-key-expires)
- [38: Why should TTL values have jitter?](#38-why-should-ttl-values-have-jitter)
- [39: What is the SLOWLOG?](#39-what-is-the-slowlog)
- [40: How do you read the SLOWLOG entries?](#40-how-do-you-read-the-slowlog-entries)
- [41: What is MONITOR and why avoid it in production?](#41-what-is-monitor-and-why-avoid-it-in-production)
- [42: What is the LATENCY command?](#42-what-is-the-latency-command)
- [43: What is redis-benchmark used for?](#43-what-is-redis-benchmark-used-for)
- [44: What is the difference between a cache hit and a cache miss?](#44-what-is-the-difference-between-a-cache-hit-and-a-cache-miss)
- [45: What is the cache-aside pattern?](#45-what-is-the-cache-aside-pattern)
- [46: Why should keys have short names?](#46-why-should-keys-have-short-names)
- [47: Why avoid storing large JSON blobs in one key?](#47-why-avoid-storing-large-json-blobs-in-one-key)
- [48: Should you compress cached values?](#48-should-you-compress-cached-values)
- [49: What are the main ways to reduce round trips?](#49-what-are-the-main-ways-to-reduce-round-trips)
- [50: What is an N+1 Redis pattern?](#50-what-is-an-n1-redis-pattern)

### Moderate Questions (51-100)

- [51: What is the difference between a pipeline and a MULTI transaction in ioredis?](#51-what-is-the-difference-between-a-pipeline-and-a-multi-transaction-in-ioredis)
- [52: How do you run a MULTI transaction in node-redis?](#52-how-do-you-run-a-multi-transaction-in-node-redis)
- [53: What is WATCH and when do you use it?](#53-what-is-watch-and-when-do-you-use-it)
- [54: How do you make a read-modify-write atomic without retries?](#54-how-do-you-make-a-read-modify-write-atomic-without-retries)
- [55: How do you call a Lua script in node-redis?](#55-how-do-you-call-a-lua-script-in-node-redis)
- [56: What is the cost of a long Lua script?](#56-what-is-the-cost-of-a-long-lua-script)
- [57: What happens when a Lua script runs too long?](#57-what-happens-when-a-lua-script-runs-too-long)
- [58: What are Redis Functions?](#58-what-are-redis-functions)
- [59: How do you choose the eviction policy for a mixed workload?](#59-how-do-you-choose-the-eviction-policy-for-a-mixed-workload)
- [60: How do you find hot keys?](#60-how-do-you-find-hot-keys)
- [61: Why is a hot key a problem in Redis?](#61-why-is-a-hot-key-a-problem-in-redis)
- [62: How can you handle a hot key?](#62-how-can-you-handle-a-hot-key)
- [63: What is client-side caching in Redis?](#63-what-is-client-side-caching-in-redis)
- [64: What is a big hash and how do you split it?](#64-what-is-a-big-hash-and-how-do-you-split-it)
- [65: How do you delete a big hash safely?](#65-how-do-you-delete-a-big-hash-safely)
- [66: What is the cost of KEYS versus SCAN in a cluster?](#66-what-is-the-cost-of-keys-versus-scan-in-a-cluster)
- [67: Why is SMEMBERS risky on a big set?](#67-why-is-smembers-risky-on-a-big-set)
- [68: How do you pick the right SCAN COUNT value?](#68-how-do-you-pick-the-right-scan-count-value)
- [69: What is RDB persistence?](#69-what-is-rdb-persistence)
- [70: What is AOF persistence?](#70-what-is-aof-persistence)
- [71: What does appendfsync always cost?](#71-what-does-appendfsync-always-cost)
- [72: Should you use RDB or AOF for performance?](#72-should-you-use-rdb-or-aof-for-performance)
- [73: Why does a forked save cause memory spikes?](#73-why-does-a-forked-save-cause-memory-spikes)
- [74: Why should you save RDB from a replica?](#74-why-should-you-save-rdb-from-a-replica)
- [75: What is replication in Redis?](#75-what-is-replication-in-redis)
- [76: What is replication lag and how do you check it?](#76-what-is-replication-lag-and-how-do-you-check-it)
- [77: What is the WAIT command used for?](#77-what-is-the-wait-command-used-for)
- [78: How do you read from replicas in Node.js?](#78-how-do-you-read-from-replicas-in-nodejs)
- [79: What is Redis Sentinel?](#79-what-is-redis-sentinel)
- [80: What is Redis Cluster?](#80-what-is-redis-cluster)
- [81: How does Redis Cluster pick the slot for a key?](#81-how-does-redis-cluster-pick-the-slot-for-a-key)
- [82: What are hash tags?](#82-what-are-hash-tags)
- [83: What is a CROSSSLOT error?](#83-what-is-a-crossslot-error)
- [84: Why is a cluster sometimes slower for multi-key commands?](#84-why-is-a-cluster-sometimes-slower-for-multi-key-commands)
- [85: How do you connect to a cluster in node-redis?](#85-how-do-you-connect-to-a-cluster-in-node-redis)
- [86: How do you connect to a cluster in ioredis?](#86-how-do-you-connect-to-a-cluster-in-ioredis)
- [87: What is a connection pool for the ioredis cluster?](#87-what-is-a-connection-pool-for-the-ioredis-cluster)
- [88: What does enableAutoPipelining do in ioredis?](#88-what-does-enableautopipelining-do-in-ioredis)
- [89: What does maxRetriesPerRequest do?](#89-what-does-maxretriesperrequest-do)
- [90: What is the offline queue in ioredis?](#90-what-is-the-offline-queue-in-ioredis)
- [91: How do you set a reconnect strategy in node-redis?](#91-how-do-you-set-a-reconnect-strategy-in-node-redis)
- [92: What is the cost of using the Redis client from many Node.js workers?](#92-what-is-the-cost-of-using-the-redis-client-from-many-nodejs-workers)
- [93: What is the effect of a slow Redis call on the Node.js event loop?](#93-what-is-the-effect-of-a-slow-redis-call-on-the-nodejs-event-loop)
- [94: Why is the pub/sub feature sensitive to slow subscribers?](#94-why-is-the-pubsub-feature-sensitive-to-slow-subscribers)
- [95: What is a Redis Stream and when is it better than pub/sub?](#95-what-is-a-redis-stream-and-when-is-it-better-than-pubsub)
- [96: How do you trim a stream to save memory?](#96-how-do-you-trim-a-stream-to-save-memory)
- [97: What is a good way to build a queue on Redis?](#97-what-is-a-good-way-to-build-a-queue-on-redis)
- [98: Why should a blocking command use its own client?](#98-why-should-a-blocking-command-use-its-own-client)
- [99: How do you avoid rate limiter hot spots?](#99-how-do-you-avoid-rate-limiter-hot-spots)
- [100: What is the most common cause of a slow Redis setup?](#100-what-is-the-most-common-cause-of-a-slow-redis-setup)

### Advanced Questions (101-150)

- [101: How does Redis run the event loop?](#101-how-does-redis-run-the-event-loop)
- [102: What do io-threads do, and what do they not do?](#102-what-do-io-threads-do-and-what-do-they-not-do)
- [103: How do you find out if Redis is CPU bound or network bound?](#103-how-do-you-find-out-if-redis-is-cpu-bound-or-network-bound)
- [104: What is copy-on-write during a fork and why does it matter?](#104-what-is-copy-on-write-during-a-fork-and-why-does-it-matter)
- [105: What is the fork latency problem?](#105-what-is-the-fork-latency-problem)
- [106: Why does transparent huge pages hurt Redis?](#106-why-does-transparent-huge-pages-hurt-redis)
- [107: What is memory fragmentation and how do you check it?](#107-what-is-memory-fragmentation-and-how-do-you-check-it)
- [108: How can you reduce fragmentation?](#108-how-can-you-reduce-fragmentation)
- [109: How does LRU eviction work in Redis?](#109-how-does-lru-eviction-work-in-redis)
- [110: How does LFU eviction differ from LRU?](#110-how-does-lfu-eviction-differ-from-lru)
- [111: What is the memory overhead of a key in Redis?](#111-what-is-the-memory-overhead-of-a-key-in-redis)
- [112: How do you estimate memory for a new workload?](#112-how-do-you-estimate-memory-for-a-new-workload)
- [113: What is the replication buffer, and why does it matter?](#113-what-is-the-replication-buffer-and-why-does-it-matter)
- [114: How do you size the replication backlog?](#114-how-do-you-size-the-replication-backlog)
- [115: What is a full resync and why is it expensive?](#115-what-is-a-full-resync-and-why-is-it-expensive)
- [116: What data can be lost during an asynchronous failover?](#116-what-data-can-be-lost-during-an-asynchronous-failover)
- [117: How does Redis Cluster handle a failover?](#117-how-does-redis-cluster-handle-a-failover)
- [118: What are MOVED and ASK replies?](#118-what-are-moved-and-ask-replies)
- [119: How do you move a slot between nodes?](#119-how-do-you-move-a-slot-between-nodes)
- [120: What happens to multi-key commands during a slot migration?](#120-what-happens-to-multi-key-commands-during-a-slot-migration)
- [121: How do you design keys to avoid a hot shard?](#121-how-do-you-design-keys-to-avoid-a-hot-shard)
- [122: What is the risk of hash tags?](#122-what-is-the-risk-of-hash-tags)
- [123: How does a Lua script behave in a cluster?](#123-how-does-a-lua-script-behave-in-a-cluster)
- [124: Why should Lua scripts declare keys in KEYS?](#124-why-should-lua-scripts-declare-keys-in-keys)
- [125: What is script caching and what are its limits?](#125-what-is-script-caching-and-what-are-its-limits)
- [126: What is the cost of EVAL with a long script text?](#126-what-is-the-cost-of-eval-with-a-long-script-text)
- [127: How do you use Lua for a sliding window limiter?](#127-how-do-you-use-lua-for-a-sliding-window-limiter)
- [128: What is the effect of a big MULTI block?](#128-what-is-the-effect-of-a-big-multi-block)
- [129: What is the output buffer limit for normal clients?](#129-what-is-the-output-buffer-limit-for-normal-clients)
- [130: How do you monitor the connected clients?](#130-how-do-you-monitor-the-connected-clients)
- [131: What is the effect of many idle connections?](#131-what-is-the-effect-of-many-idle-connections)
- [132: What is TLS overhead in Redis?](#132-what-is-tls-overhead-in-redis)
- [133: How does the node-redis client handle a connection storm after a restart?](#133-how-does-the-node-redis-client-handle-a-connection-storm-after-a-restart)
- [134: Why is INFO commandstats useful?](#134-why-is-info-commandstats-useful)
- [135: What is the effect of the expire cycle on latency?](#135-what-is-the-effect-of-the-expire-cycle-on-latency)
- [136: Why do lazy-free settings matter?](#136-why-do-lazy-free-settings-matter)
- [137: How do you think about a sorted set with millions of members?](#137-how-do-you-think-about-a-sorted-set-with-millions-of-members)
- [138: What is the cost of ZUNIONSTORE or ZINTERSTORE?](#138-what-is-the-cost-of-zunionstore-or-zinterstore)
- [139: How do you design a leaderboard for speed?](#139-how-do-you-design-a-leaderboard-for-speed)
- [140: What is the cost of hot writes to one sorted set?](#140-what-is-the-cost-of-hot-writes-to-one-sorted-set)
- [141: What is the tradeoff between one big Redis and many small ones?](#141-what-is-the-tradeoff-between-one-big-redis-and-many-small-ones)
- [142: What is memory fragmentation after a big delete?](#142-what-is-memory-fragmentation-after-a-big-delete)
- [143: How does Redis handle a big DEL in the middle of traffic?](#143-how-does-redis-handle-a-big-del-in-the-middle-of-traffic)
- [144: How do you test a Redis client change for performance?](#144-how-do-you-test-a-redis-client-change-for-performance)
- [145: What is the difference between average latency and tail latency?](#145-what-is-the-difference-between-average-latency-and-tail-latency)
- [146: How do you reduce p99 latency for Redis calls in Node.js?](#146-how-do-you-reduce-p99-latency-for-redis-calls-in-nodejs)
- [147: What is a good timeout for a Redis call?](#147-what-is-a-good-timeout-for-a-redis-call)
- [148: What is the cost of keyspace notifications?](#148-what-is-the-cost-of-keyspace-notifications)
- [149: How do you choose between Redis and a database for a counter?](#149-how-do-you-choose-between-redis-and-a-database-for-a-counter)
- [150: How would you plan a Redis performance review for a slow production app?](#150-how-would-you-plan-a-redis-performance-review-for-a-slow-production-app)

---

# Easy Questions (1-50)

## 1: Why is Redis fast?

Redis keeps the data in memory, so reads and writes do not wait for disk. It uses simple data structures with efficient encodings, and it runs commands on one main thread without locks. Most commands finish in microseconds. The network round trip is often the slowest part, so the rest of the optimization work focuses on reducing trips and keeping each command cheap.

## 2: Is Redis single-threaded?

Command execution is single-threaded, so one command runs at a time. Since Redis 6, network reads and writes can use extra I/O threads (set with `io-threads`), but commands still run on the main thread. This means one slow command blocks every other client.

## 3: What is the time complexity of GET and SET?

Both are O(1). Their cost does not grow with the number of keys in the database. The cost of a command does grow with the size of the value or the number of items it touches. For example, reading a 10 MB string costs much more than reading a 10 byte string.

## 4: What is the time complexity of KEYS?

KEYS is O(N) because it walks every key in the database. Running it in production blocks the server for the whole scan. Use SCAN instead, which returns keys in small pages.

## 5: How do you iterate over keys safely in production?

Use SCAN with a `COUNT` hint. Each call returns a cursor and a small batch of keys, and you keep calling it until the cursor is back at 0.

```js
import { createClient } from "redis";

const client = createClient({ url: "redis://localhost:6379" });
await client.connect();

for await (const key of client.scanIterator({
  MATCH: "session:*",
  COUNT: 500,
})) {
  console.log(key);
}
```

## 6: What does the COUNT option in SCAN do?

COUNT is a hint for how many keys Redis should look at per call. It is not an exact limit on the number of results. A larger COUNT means fewer round trips but a longer block per call. The default is 10, which is often too small for big databases.

## 7: What is a round trip, and why does it matter?

A round trip is one request from the client and one response from the server. Each round trip adds network latency, often around 0.1 to 1 ms inside a data center. If your code sends 1,000 commands one by one, the latency adds up to a large part of the total time even if each command takes only a few microseconds on the server.

## 8: What is pipelining?

Pipelining sends many commands in one batch without waiting for each reply. The server answers them in order. This cuts the number of round trips. It does not make a command faster, but it makes a group of commands much faster overall.

## 9: How do you pipeline commands in ioredis?

Create a pipeline, add the commands, then call `exec()`. The result is an array of `[error, result]` pairs, one per command.

```js
import Redis from "ioredis";

const redis = new Redis();
const pipeline = redis.pipeline();

for (let i = 0; i < 1000; i++) {
  pipeline.set(`item:${i}`, "value");
}

const results = await pipeline.exec();
const firstError = results.find(([err]) => err);
```

## 10: Does pipelining make Redis transactional?

No. A pipeline only batches the sending. Other clients can run commands between yours. If you need all commands to run together, use MULTI and EXEC (a transaction) or a Lua script.

## 11: How do you send many commands at once in node-redis?

Start all the commands without awaiting each one, then await them together with `Promise.all`. The client writes them to the socket in batches, so this gives you pipelining without an explicit pipeline object.

```js
const keys = Array.from({ length: 1000 }, (_, i) => `item:${i}`);
const values = await Promise.all(keys.map((key) => client.get(key)));
```

## 12: What is MGET and why use it?

MGET reads several string keys in one command. It is faster than sending one GET per key because it costs one round trip. Keep the number of keys per call reasonable, since one huge MGET still blocks the server for its full duration.

## 13: What is MSET used for?

MSET writes several string keys in one command. Like MGET, it saves round trips when you write many small values together.

## 14: What is a connection pool and why do you need one?

A connection pool keeps a set of open connections that the app reuses. Opening a TCP connection and running the handshake costs time and server resources. Creating a new connection for each request makes Redis slower and can exhaust the connection limit (the `maxclients` setting). In most Node.js apps, one shared client per process is enough. Use a pool only when you have a blocking command or a clear need for parallel connections.

## 15: Do you need to create a new Redis client for each request?

No. Create one client when the process starts and reuse it. Creating a client per request adds connection setup on every request and can leak sockets if clients are not closed.

## 16: What is TTL and why set one on cache keys?

TTL (time to live) is how long a key lives before Redis deletes it. Cache keys should have a TTL so that old data does not fill the memory. Without a TTL, the data stays until someone deletes it or Redis runs out of memory.

## 17: How do you set a key with a TTL atomically?

Use SET with the `EX` option. It sets the value and the expiry in one command, so there is no gap where the key exists without a TTL.

```js
await client.set("user:42:profile", JSON.stringify(profile), { EX: 300 });
```

## 18: Why should you avoid SET followed by EXPIRE?

It takes two commands and two round trips. If the process crashes between them, the key stays forever. SET with `EX` or `PX` is one command and is safer.

## 19: What is the difference between DEL and UNLINK?

DEL frees the memory of a key in the main thread. For a large value, that can block the server for a long time. UNLINK removes the key from the keyspace right away and frees the memory in a background thread. Use UNLINK for big keys.

```js
await client.unlink("report:huge");
```

## 20: What is maxmemory?

maxmemory is the memory limit for Redis, set in the config file or with CONFIG SET. When Redis reaches this limit, it uses the eviction policy to decide what to do. If maxmemory is 0 (no limit, the default on 64-bit builds), Redis can use all the RAM on the machine and may get killed by the operating system.

## 21: What are eviction policies?

An eviction policy decides which keys Redis removes when it reaches maxmemory. Examples are `noeviction`, `allkeys-lru`, `allkeys-lfu`, `volatile-lru`, `volatile-ttl` and `allkeys-random`. The default is `noeviction`, which returns errors on writes when memory is full.

## 22: Which eviction policy is best for a cache?

For a cache where every key can be rebuilt, use `allkeys-lru` or `allkeys-lfu`. LFU keeps keys that are used often, even if they were touched a bit less recently. Use `volatile-*` policies only when some keys have a TTL and others must never be removed.

## 23: What does noeviction do?

When memory is full, Redis rejects write commands with an error and keeps the data. This suits a primary data store, but it can break a cache if memory fills up.

## 24: How do you check memory use?

Run `INFO memory` to see total used memory, peak memory, fragmentation ratio and more. The `used_memory_human` and `mem_fragmentation_ratio` fields are the first things to check.

## 25: How much memory does a single key use?

Use `MEMORY USAGE key` to get the bytes used by one key, including overhead. The result is an estimate. It is useful for finding large keys.

```js
const bytes = await client.memoryUsage("user:42:profile");
```

## 26: What is key overhead in Redis?

Each key has overhead for its name, the value object, the TTL entry and the dictionary entry. For small values, the overhead can be bigger than the value itself. Millions of tiny keys waste a lot of memory, so grouping them into hashes can help.

## 27: Why use hashes instead of many small string keys?

A hash stores many fields under one key. Small hashes use a compact encoding (listpack), which uses much less memory than one key per field. For example, 1 million user fields in 1,000 hashes often take less memory than 1 million separate string keys.

## 28: What are listpack and intset encodings?

They are compact internal encodings. A small hash, list, sorted set or set of short values uses listpack. A set of only integers uses intset. Redis switches to the regular encoding when the collection gets bigger than a configured limit. Keep the collections small to stay in the compact form.

## 29: What config options control the compact encodings?

For hashes, `hash-max-listpack-entries` and `hash-max-listpack-value` set the limits. Similar settings exist for lists, sets and sorted sets. The defaults are good for most apps, so change them only after measuring.

## 30: What is a big key?

A big key is a key with a very large value or a collection with a huge number of items. Big keys slow down reads, deletes, replication and backups. There is no fixed size, but values over a few hundred KB or collections over tens of thousands of items are worth checking.

## 31: How do you find big keys?

Run `redis-cli --bigkeys`. It scans the keyspace with SCAN and reports the largest key of each type. It runs in production but still uses CPU, so run it during quiet hours. You can also check the sizes with `MEMORY USAGE` on the keys you suspect.

## 32: What is the cost of LRANGE 0 -1 on a big list?

It returns every item, so the cost grows with the list size. For a list of 100,000 items, the server builds one huge reply and the client parses it. Use paging with start and stop values, such as `LRANGE key 0 99`.

## 33: What is a sorted set good for?

A sorted set keeps unique members with a score. Commands such as ZADD, ZRANGE and ZRANK are O(log N). Sorted sets are good for leaderboards and time-based indexes. Use ZRANGE with a score or rank range instead of loading the whole set.

## 34: Is a list or a set faster for membership checks?

A set is faster. SISMEMBER is O(1) on average. Checking whether a value is in a list with LPOS is O(N), so it gets slow for big lists.

## 35: What is a HyperLogLog?

HyperLogLog (PFADD and PFCOUNT) estimates the number of unique items with a fixed size of about 12 KB per key. The error is around 0.81 percent. Use it for unique visitor counts when an estimate is enough. A set gives an exact count, but it uses memory for every member.

## 36: What is a bitmap used for in Redis?

Bitmaps store one bit per item in a string. You can use them for flags such as daily active users, where each bit is one user ID. SETBIT and GETBIT are O(1), and BITCOUNT counts set bits. This saves a lot of memory compared with storing a set of IDs.

## 37: How do you avoid a cache stampede when a popular key expires?

Add jitter to the TTL so keys do not expire all at once. Also, let only one request rebuild the value, using a short lock key set with `NX` and `PX`. Other requests can serve the old value or wait a little.

```js
const ok = await client.set("lock:report", "1", { NX: true, PX: 5000 });
if (ok) {
  // rebuild the cached value here
}
```

## 38: Why should TTL values have jitter?

If many keys are set at the same time with the same TTL, they all expire at the same moment. That can cause a spike of cache misses and load on the database. A random extra 5 to 10 percent of TTL spreads out the expiry times.

## 39: What is the SLOWLOG?

SLOWLOG records commands that take longer than `slowlog-log-slower-than` microseconds (10,000 by default, which is 10 ms). Run `SLOWLOG GET 10` to see the slowest recent commands. Use it to find expensive commands such as KEYS, big SMEMBERS calls or large sorts.

## 40: How do you read the SLOWLOG entries?

Each entry shows an ID, a timestamp, the duration in microseconds and the command with its arguments. Look for repeated commands with big arguments. Fix the code that sends them, not the slowlog settings.

## 41: What is MONITOR and why avoid it in production?

MONITOR streams every command the server runs to the client. This adds a lot of load and can cut throughput by a large part. Use it only for short debugging sessions. Use SLOWLOG and LATENCY for production checks.

## 42: What is the LATENCY command?

LATENCY tracks spikes in server response time. You can enable latency monitoring with `latency-monitor-threshold` and then run `LATENCY LATEST` or `LATENCY DOCTOR` to see the causes of spikes, such as fork, expire cycles or slow commands.

## 43: What is redis-benchmark used for?

redis-benchmark sends synthetic load to a Redis server to measure requests per second and latency. Use the `-P` option to test pipelined throughput. Run it on a machine close to the app, since the network changes the results a lot.

## 44: What is the difference between a cache hit and a cache miss?

A hit means the key exists and the app uses the cached value. A miss means the key is not there, so the app must load the data from the source and maybe write it back. A high hit ratio saves database work. You can see the counts in INFO stats with `keyspace_hits` and `keyspace_misses`.

## 45: What is the cache-aside pattern?

The app checks Redis first. On a miss, it reads from the database, writes the result to Redis with a TTL and returns it. It is simple and works well for read-heavy data.

```js
async function getUser(id) {
  const cached = await client.get(`user:${id}`);
  if (cached) return JSON.parse(cached);

  const user = await db.users.findById(id);
  await client.set(`user:${id}`, JSON.stringify(user), { EX: 300 });
  return user;
}
```

## 46: Why should keys have short names?

Keys are stored in memory and sent over the network with every command. A key like `user:42:profile` uses less memory and bandwidth than `application:production:users:profile:id:42`. Keep names short but clear, and use a consistent prefix pattern.

## 47: Why avoid storing large JSON blobs in one key?

A large JSON value must be read in full, parsed in full and written in full, even when the app needs one field. Store the fields you read often as separate fields in a hash, or split the object into smaller keys.

## 48: Should you compress cached values?

Compression can save memory and network bytes for large text values. It costs CPU on both the write and the read. Measure it. For small values, compression often costs more time than it saves.

## 49: What are the main ways to reduce round trips?

Use pipelining, MGET and MSET, Lua scripts for multi-step logic, and hashes for groups of fields that you read together. Also reuse connections and avoid N+1 patterns where the app sends one command per item in a loop.

## 50: What is an N+1 Redis pattern?

It happens when the app first fetches a list of IDs, then sends one GET per ID in a loop. For 500 IDs, that is 501 round trips. Fetch all the values in one MGET or in one pipeline instead.

# Moderate Questions (51-100)

## 51: What is the difference between a pipeline and a MULTI transaction in ioredis?

A pipeline only batches commands to save round trips. A MULTI transaction also runs the batch as one unit, with no other command in between. In ioredis, `redis.multi()` gives you a transaction and `redis.pipeline()` gives you a plain batch. Transactions cost a bit more, so use them only when you need the atomic part.

## 52: How do you run a MULTI transaction in node-redis?

Chain the commands on `client.multi()` and call `exec()`. The result is an array with one reply per command. If a WATCH key changed, `exec()` returns null in node-redis v4 and later.

```js
const result = await client
  .multi()
  .incr("page:views")
  .expire("page:views", 3600)
  .exec();
```

## 53: What is WATCH and when do you use it?

WATCH marks keys for optimistic locking. If another client changes a watched key before EXEC, the transaction is aborted. Retry the whole read-modify-write loop when that happens. It is fine when conflicts are rare. For busy keys, a Lua script is usually faster because it avoids retries.

## 54: How do you make a read-modify-write atomic without retries?

Put the logic in a Lua script. Redis runs the script without other commands in between. This removes the round trips for the read and the write, and it avoids WATCH retries.

## 55: How do you call a Lua script in node-redis?

Use `client.eval` with the script text, the keys and the arguments. For a script that runs often, `client.evalSha` is cheaper because it sends only the SHA1 hash after the first load.

```js
const script = `
  local current = tonumber(redis.call('GET', KEYS[1]) or '0')
  if current >= tonumber(ARGV[1]) then return 0 end
  redis.call('INCR', KEYS[1])
  return 1
`;

const allowed = await client.eval(script, {
  keys: ["quota:user:42"],
  arguments: ["10"],
});
```

## 56: What is the cost of a long Lua script?

Redis runs a script on the main thread, so no other client gets a reply until it ends. A script that loops over 1 million keys can block the server for seconds. Keep scripts short, touch only the keys you need, and avoid loops over unbounded data.

## 57: What happens when a Lua script runs too long?

After `lua-time-limit` (also called `busy-reply-threshold` in newer versions) Redis answers other clients with a BUSY error. You can stop a script that has not written data with SCRIPT KILL. If it has written data, you can only stop it with SHUTDOWN NOSAVE. This is why long scripts are risky.

## 58: What are Redis Functions?

Functions, added in Redis 7.0, are Lua libraries loaded on the server with FUNCTION LOAD. Unlike EVAL scripts, they are stored in the server and survive restarts with the data. Call them with FCALL. Use them for shared logic that many apps call.

## 59: How do you choose the eviction policy for a mixed workload?

Split the data by role. Put cache data in its own Redis instance with an LRU or LFU policy. Keep data that must not be lost, such as queues or rate limit counters, in another instance with `noeviction`. Mixing both in one instance makes the eviction hurt the critical keys.

## 60: How do you find hot keys?

Use `redis-cli --hotkeys`. It only works when the eviction policy is `allkeys-lfu` or `volatile-lfu`, because it reads the LFU counter stored on each key. Under LRU policies, use `MONITOR` for a short time or sample the access patterns in the app.

## 61: Why is a hot key a problem in Redis?

Each key lives on one shard in a cluster and is handled by one thread in the server. If one key gets a huge share of the traffic, that shard becomes the bottleneck even if the rest of the cluster is idle. Adding more nodes does not help for a single key.

## 62: How can you handle a hot key?

Use a local in-process cache for the hottest values with a short TTL. Spread the key into several copies, such as `product:42:0` to `product:42:9`, and pick one at random on read. Use client-side caching with server-assisted invalidation if your client supports it.

## 63: What is client-side caching in Redis?

Client-side caching keeps a copy of popular values in the app process. Redis 6 added server-assisted tracking with CLIENT TRACKING. Redis sends an invalidation message when a tracked key changes. This removes network trips for hot reads, but the app must handle the invalidation messages.

## 64: What is a big hash and how do you split it?

A big hash holds too many fields, such as 500,000 users in one key. Each HGETALL call returns the whole hash. Split it into buckets, for example `users:bucket:<id % 1000>`. Each bucket stays small and you read only the bucket you need.

## 65: How do you delete a big hash safely?

Do not run DEL on a huge hash. Use HSCAN to delete fields in small batches, or use UNLINK, which frees the memory in the background. Deleting in batches keeps each command short.

## 66: What is the cost of KEYS versus SCAN in a cluster?

In a cluster, SCAN runs on one node at a time, so you must scan each node. The app must iterate over the shards. KEYS on a cluster returns only the keys of the node you ask. Avoid both for normal traffic. Keep an index set for keys you need to list.

## 67: Why is SMEMBERS risky on a big set?

SMEMBERS returns every member in one reply. With millions of members, it blocks the server and uses a lot of client memory. Use SSCAN to read in pages, or keep the set small.

## 68: How do you pick the right SCAN COUNT value?

Start at 500 or 1000 and measure. Larger values cut the round trips but make each call block longer. Smaller values keep latency low but slow down the full scan. Choose a value that keeps each call under a few milliseconds.

## 69: What is RDB persistence?

RDB saves a snapshot of the dataset to a file, such as `dump.rdb`, based on rules like `save 900 1`. The save runs in a forked child process, so the main process stays responsive. The downside is that you can lose the data written since the last snapshot.

## 70: What is AOF persistence?

AOF (append only file) logs each write command. With `appendfsync everysec`, Redis calls fsync once per second, which balances durability and speed. It loses at most about one second of writes after a crash. The file grows over time, so Redis rewrites it in the background.

## 71: What does appendfsync always cost?

It calls fsync after every write. That makes each write wait for the disk, so throughput drops a lot. Use it only when you need almost no data loss and accept the slower writes.

## 72: Should you use RDB or AOF for performance?

Use RDB for backups and fast restarts with some data loss risk. Use AOF with `everysec` when you need less data loss. Using both, with `aof-use-rdb-preamble yes`, gives fast restarts and a smaller AOF. Disable persistence on pure caches to save CPU and disk I/O.

## 73: Why does a forked save cause memory spikes?

The fork uses copy-on-write. While the child writes the snapshot, pages changed by the parent are copied. If many writes happen during the save, memory use can double in the worst case. Keep enough free RAM for the save, or save from a replica.

## 74: Why should you save RDB from a replica?

The replica can create the snapshot and the primary keeps serving writes without the fork cost. This moves the CPU and memory spike away from the primary. Make sure the replica is not used for critical reads while it saves.

## 75: What is replication in Redis?

A replica copies the data from a primary. Replication is asynchronous by default, so the replica may be a little behind. Replicas let you spread read traffic and keep a standby for failover.

## 76: What is replication lag and how do you check it?

Replication lag is the time a replica is behind the primary. Check `INFO replication` and look at the offsets, or use the `master_repl_offset` and `slave_repl_offset` fields. Large lag means the replica returns stale data.

## 77: What is the WAIT command used for?

WAIT blocks the client until a number of replicas acknowledge its writes or a timeout passes. It makes replication safer but adds latency to each call. Use it only for writes that must reach replicas before you continue.

## 78: How do you read from replicas in Node.js?

ioredis supports read replicas in cluster and sentinel setups with the `scaleReads` option. For a standalone setup, create a separate client that connects to the replica. Use replicas only for data that can be a little stale.

## 79: What is Redis Sentinel?

Sentinel watches the primary and replicas. It promotes a replica when the primary fails and tells clients the new primary. It is for high availability, not for scaling data size or writes.

## 80: What is Redis Cluster?

Redis Cluster splits the data into 16,384 hash slots and spreads the slots across nodes. Each key maps to one slot, so the cluster can grow past one machine's memory and throughput.

## 81: How does Redis Cluster pick the slot for a key?

It computes CRC16 of the key modulo 16,384. You can check the slot with `CLUSTER KEYSLOT key`. Keys with the same slot live on the same node.

## 82: What are hash tags?

A hash tag is a part of the key inside curly braces, such as `user:{42}:cart` and `user:{42}:wishlist`. Only the text inside the braces is hashed. This puts related keys in the same slot, so you can use multi-key commands and transactions on them.

## 83: What is a CROSSSLOT error?

It happens when one command or transaction uses keys in different slots, such as MGET on keys in different nodes. Use hash tags so the keys share a slot, or split the work into one command per key.

## 84: Why is a cluster sometimes slower for multi-key commands?

Commands that use keys across many nodes need several round trips, one for each node. The client also has to group keys and merge the replies. Design your keys so most multi-key work stays in one slot.

## 85: How do you connect to a cluster in node-redis?

Use `createCluster` with a list of root nodes. The client learns the rest of the topology and follows moves and failovers.

```js
import { createCluster } from "redis";

const cluster = createCluster({
  rootNodes: [
    { url: "redis://10.0.0.1:6379" },
    { url: "redis://10.0.0.2:6379" },
  ],
});

await cluster.connect();
```

## 86: How do you connect to a cluster in ioredis?

Use `new Redis.Cluster` with a list of startup nodes. The client keeps a slot map and routes each command to the right node.

```js
import Redis from "ioredis";

const cluster = new Redis.Cluster([
  { host: "10.0.0.1", port: 6379 },
  { host: "10.0.0.2", port: 6379 },
]);
```

## 87: What is a connection pool for the ioredis cluster?

The cluster client keeps one connection per node. You do not need a separate pool per node. More clients in one process add connections and memory, so share one cluster client.

## 88: What does enableAutoPipelining do in ioredis?

When it is on, ioredis batches the commands that are issued in the same tick of the event loop into one pipeline. You get the speed of pipelining without writing pipeline code. It adds a small delay for the first command in each batch.

```js
const redis = new Redis({ enableAutoPipelining: true });
```

## 89: What does maxRetriesPerRequest do?

It sets how many times ioredis retries a command when the connection fails. Once the limit is reached, the command fails. A high value makes requests wait a long time during an outage, which ties up the app. Set a value that fits your timeout budget.

## 90: What is the offline queue in ioredis?

While the connection is down, ioredis queues commands in memory until it reconnects. This is handy for short blips. During a long outage the queue grows. Use `enableOfflineQueue: false` if you want commands to fail fast.

## 91: How do you set a reconnect strategy in node-redis?

Pass a `socket.reconnectStrategy` function. It receives the retry count and returns the delay in milliseconds, or an Error to stop. A capped exponential backoff keeps the app from flooding the server during an outage.

```js
const client = createClient({
  url: "redis://localhost:6379",
  socket: {
    reconnectStrategy: (retries) => Math.min(retries * 100, 3000),
  },
});
```

## 92: What is the cost of using the Redis client from many Node.js workers?

Each worker process opens its own connections. With 50 workers and a pool of 10 connections each, you open 500 connections. Check `maxclients` and the connection count in INFO clients. Reduce the number of workers or share a connection per process.

## 93: What is the effect of a slow Redis call on the Node.js event loop?

Redis calls are async, so they do not block the event loop by themselves. But a slow reply still delays that request, and a large JSON.parse on a big reply blocks the loop. Parse large values in chunks or avoid large values.

## 94: Why is the pub/sub feature sensitive to slow subscribers?

Redis keeps an output buffer for each subscriber. If a subscriber is slow, the buffer grows. When it passes `client-output-buffer-limit` for pubsub, Redis disconnects the client. Keep the subscriber work fast and move slow work to a queue.

## 95: What is a Redis Stream and when is it better than pub/sub?

A stream stores messages in a log. Consumers read with XREAD or consumer groups with XREADGROUP, and unacknowledged messages can be claimed again. Pub/sub drops messages when no subscriber is connected. Use streams when you need delivery guarantees or replay.

## 96: How do you trim a stream to save memory?

Use `MAXLEN` or `MINID` in XADD, or XTRIM with an approximate limit such as `MAXLEN ~ 100000`. The `~` lets Redis trim whole nodes, which is faster than trimming exactly.

## 97: What is a good way to build a queue on Redis?

For simple jobs, use a list with LPUSH and BRPOP, which blocks until a job arrives. For more features, use a stream with consumer groups. BRPOP blocks the connection, so use a separate client for it.

## 98: Why should a blocking command use its own client?

A blocking command such as BLPOP or XREAD with BLOCK holds the connection until data arrives. If you share that connection with other commands, those commands wait behind it. Give blocking reads a dedicated connection.

## 99: How do you avoid rate limiter hot spots?

Use a fixed or sliding window counter with INCR and EXPIRE in a Lua script, or use a token bucket script. Keep one key per limit and user. Avoid a single global key that every request updates, since it becomes a hot key.

## 100: What is the most common cause of a slow Redis setup?

The usual causes are too many round trips, big keys, O(N) commands on big collections, and eviction or swap under memory pressure. Start with SLOWLOG, LATENCY, INFO memory and the client code, then fix the commands the app sends.

# Advanced Questions (101-150)

## 101: How does Redis run the event loop?

Redis uses a single event loop built on epoll or kqueue. It reads requests, runs commands and writes replies in one thread. Background tasks such as lazy free, fsync and the child processes for saves run outside this loop. A slow command stalls every client because they share the loop.

## 102: What do io-threads do, and what do they not do?

Since Redis 6, `io-threads` lets extra threads read from and write to sockets, which helps when the network I/O is the bottleneck. They do not run commands in parallel. Turn them on only after a benchmark shows the main thread is busy with I/O, and set a number close to the CPU cores you can spare.

## 103: How do you find out if Redis is CPU bound or network bound?

Watch `INFO cpu` and the throughput numbers together with the system's network and CPU metrics. If the main thread is near 100 percent and the network is idle, you are CPU bound. If the network is near its limit with a moderate CPU, you are network bound. Pipelining helps the second case.

## 104: What is copy-on-write during a fork and why does it matter?

When Redis saves RDB or rewrites AOF, it forks a child. The OS shares the memory pages until one side writes to them. Each write by the parent copies a page. Under heavy write load, the parent's memory use can grow sharply. Monitor `INFO memory` during saves.

## 105: What is the fork latency problem?

The fork call copies the page table, which takes time proportional to the dataset size. A 20 GB dataset can stall the main thread for tens or hundreds of milliseconds. Keep datasets smaller per instance, use a modern kernel and check `latest_fork_usec` in `INFO stats`.

## 106: Why does transparent huge pages hurt Redis?

With THP enabled, the kernel may copy 2 MB pages on write instead of 4 KB pages. This increases latency and memory use during forks. Disable THP for Redis hosts, as the Redis docs advise, and check the latency warning at startup.

## 107: What is memory fragmentation and how do you check it?

Fragmentation happens when the allocator holds memory that the app no longer uses, because the freed blocks are scattered. `INFO memory` shows `mem_fragmentation_ratio`. A value well above 1.5 means a lot of wasted RSS. A value below 1 means Redis is using swap.

## 108: How can you reduce fragmentation?

Enable active defragmentation with `activedefrag yes` when you run Redis 4.0 or later with jemalloc. It moves data in the background and costs some CPU. Restarting a replica and promoting it is another way to clean up memory, but it causes a failover.

## 109: How does LRU eviction work in Redis?

Redis does not keep a full LRU list, because that would cost too much memory. It samples a few keys, controlled by `maxmemory-samples` (default 5), and evicts the oldest of the sample. Raising the sample count improves accuracy at some CPU cost.

## 110: How does LFU eviction differ from LRU?

LFU keeps a small counter per key that grows with use and decays with time. `lfu-log-factor` controls how fast the counter grows, and `lfu-decay-time` controls how fast it falls. Use LFU when some keys are very popular but are not touched in every window.

## 111: What is the memory overhead of a key in Redis?

For a simple string key, the overhead is around 50 to 90 bytes for the key object, dictionary entry and TTL entry, plus the value. The exact number depends on the Redis version and the allocator. Measure with `MEMORY USAGE` and a test dataset rather than trusting a rule of thumb.

## 112: How do you estimate memory for a new workload?

Write a sample of realistic keys to a test instance, then run `INFO memory` before and after. Multiply the per-key cost by the number of keys, then add headroom for fragmentation, the fork buffer and the replica buffer. Plan for at least 30 percent free memory on a primary.

## 113: What is the replication buffer, and why does it matter?

The primary keeps a backlog and an output buffer for each replica. A slow replica can make the output buffer grow until it hits `client-output-buffer-limit` for replicas, and then Redis disconnects it. Set the backlog large enough to allow a partial resync after a short network drop.

## 114: How do you size the replication backlog?

Set `repl-backlog-size` to hold the write traffic for the longest disconnect you want to survive. For example, 50 MB per second of writes for 60 seconds needs 3 GB. A small backlog forces a full sync, which means a big RDB transfer.

## 115: What is a full resync and why is it expensive?

A full resync sends an RDB snapshot to the replica, which needs a fork on the primary and a full transfer over the network. It can take minutes for large datasets and it adds memory pressure. Partial resync avoids this when the backlog is big enough.

## 116: What data can be lost during an asynchronous failover?

Writes the primary accepted but did not send to the replica before it failed. The new primary does not have them. Use WAIT for critical writes, accept the risk for caches, or design the app to rebuild the lost data.

## 117: How does Redis Cluster handle a failover?

Replicas vote to promote one of their own when the primary is unreachable for `cluster-node-timeout`. The new primary takes over the slots. Clients may get MOVED or ASK replies during the switch. The timeout trades detection speed against false failovers on a slow network.

## 118: What are MOVED and ASK replies?

MOVED means the key lives on another node now, and the client should update its slot map. ASK is a temporary redirect while a slot is being migrated. Good clients handle both, so the app does not see the errors. Frequent MOVED replies mean the client's slot map is stale.

## 119: How do you move a slot between nodes?

Use `CLUSTER SETSLOT` to mark the slot as importing or migrating, then `MIGRATE` to move each key in batches, then set the new owner. `redis-cli --cluster reshard` automates these steps. The migration takes time and adds load, so do it during low traffic.

## 120: What happens to multi-key commands during a slot migration?

Keys in the moving slot can be on the old or new node for a while. Multi-key commands may fail with TRYAGAIN. Retry with a short delay, or wait until the migration is done.

## 121: How do you design keys to avoid a hot shard?

Use a hash tag only when the keys must share a slot. Otherwise, spread the keys evenly, for example by hashing the user ID into the key. Avoid putting a whole tenant's data in one slot if one tenant is much bigger than others.

## 122: What is the risk of hash tags?

A big hash tag puts every key with that tag on one shard. If the tag is a common value like `{global}`, the whole cluster loses the benefit of sharding. Use tags only for small groups of related keys.

## 123: How does a Lua script behave in a cluster?

All the keys a script touches must be in the same slot. Redis rejects the script if it reads or writes a key in another slot. Declare every key in KEYS so Redis can route the script to the right node.

## 124: Why should Lua scripts declare keys in KEYS?

Redis uses the KEYS list to route the script in a cluster and to check the slot rules. Keys built inside the script from ARGV work in a standalone server, but they break in a cluster and make the script harder to reason about.

## 125: What is script caching and what are its limits?

EVAL caches the script on the server by SHA1. EVALSHA runs it by hash. The cache is kept in memory and is cleared by SCRIPT FLUSH or a restart. If the app gets a NOSCRIPT error after a restart, it should load the script again and retry. Use FUNCTION LOAD for scripts that must survive restarts.

## 126: What is the cost of EVAL with a long script text?

The client sends the whole script text on every call. For a 5 KB script sent 10,000 times per second, that is 50 MB per second of traffic. Use EVALSHA after loading the script to send only the hash.

## 127: How do you use Lua for a sliding window limiter?

Use a sorted set with the request time as the score. In one script, remove old entries with ZREMRANGEBYSCORE, count the rest with ZCARD, add the new request if there is room and set an expiry. The script runs as one unit, so no race condition happens.

## 128: What is the effect of a big MULTI block?

A large transaction holds the server for its full execution, and the client queue grows. Keep transactions small. Split big batches into chunks of a few hundred commands, and check the reply size.

## 129: What is the output buffer limit for normal clients?

Redis disconnects clients whose output buffer exceeds `client-output-buffer-limit`. For normal clients the default is 0, which means no limit, so a slow reader can use all the memory. Set a limit for pub/sub and replicas, and watch the `omem` field in CLIENT LIST for big buffers.

## 130: How do you monitor the connected clients?

Use `CLIENT LIST` for details on each connection, including the buffer sizes and the last command. Use `INFO clients` for totals such as `connected_clients` and `blocked_clients`. Track these in your monitoring tool.

## 131: What is the effect of many idle connections?

Each connection costs memory on the server. Idle connections are usually cheap, but a large number, such as 10,000 from misconfigured pools, uses noticeable memory and CPU in the connection handling. Set `timeout` for idle clients if your app is safe with that.

## 132: What is TLS overhead in Redis?

TLS adds CPU cost for the handshake and for each encrypted byte. Connection setup takes longer, so reuse connections. On a busy server, expect a drop in throughput. Use TLS for security, but measure the impact before choosing a very small instance.

## 133: How does the node-redis client handle a connection storm after a restart?

Every app process reconnects at once. Use jitter in the reconnect strategy so the processes do not hit Redis at the same moment. Also limit the number of clients per process.

## 134: Why is INFO commandstats useful?

It shows the number of calls, total time and average time per command. Look at `usec_per_call` for the commands your app uses most. It is a good way to find an expensive command without guessing.

## 135: What is the effect of the expire cycle on latency?

Redis deletes expired keys by sampling keys with TTLs in the background. If many keys expire at once, the cycle can use more CPU and cause latency spikes. Spread the TTLs with jitter and avoid huge sets of keys that all expire at the same time.

## 136: Why do lazy-free settings matter?

Settings such as `lazyfree-lazy-eviction`, `lazyfree-lazy-expire` and `lazyfree-lazy-user-del` move the freeing of big values to a background thread. This avoids long pauses when a big key is evicted, expires or is deleted. Turn them on for workloads with big values.

## 137: How do you think about a sorted set with millions of members?

ZADD and ZREM cost O(log N), so they stay fast. A range query on a big set is O(log N + M), where M is the number of returned items. Use ZRANGE with a limit and avoid ZRANGE 0 -1 on a huge set. For a leaderboard, use a score range or rank range with paging.

## 138: What is the cost of ZUNIONSTORE or ZINTERSTORE?

They read every member of each input set. Their cost grows with the size of the inputs, not the result. Run them on a schedule off the hot path, and store the result in a separate key for reads.

## 139: How do you design a leaderboard for speed?

Use a sorted set per board. Use ZADD for updates, ZREVRANK or ZRANK for the user's rank, and ZRANGE with paging for top lists. Cache the top 100 results with a short TTL when many users read it at once.

## 140: What is the cost of hot writes to one sorted set?

One key is handled by one shard and one main thread. Many writers to the same sorted set queue up. Split the board into shards by user ID or by time window, and merge the results in the app when you read.

## 141: What is the tradeoff between one big Redis and many small ones?

One big instance is simpler and gives one place for transactions and Lua. Many small instances or a cluster spread the memory and CPU, but multi-key work gets harder. Choose based on the data size, the throughput and how much cross-key logic the app needs.

## 142: What is memory fragmentation after a big delete?

Freed memory stays in the allocator, so the process RSS does not fall right away. The ratio of RSS to used memory stays high until the allocator releases pages. Active defrag or a restart of a replica can recover the memory.

## 143: How does Redis handle a big DEL in the middle of traffic?

DEL on a big key runs in the main thread and blocks while it frees the memory. Use UNLINK or the lazy free settings, and delete big collections in batches of a few thousand items.

## 144: How do you test a Redis client change for performance?

Build a load test that matches real key sizes and command mix. Compare p50, p95 and p99 latency, throughput and the CPU of Redis and the app. Run it against a replica of production data, and watch SLOWLOG and INFO commandstats during the test.

## 145: What is the difference between average latency and tail latency?

Average latency hides the slow requests. Tail latency (p99 or p99.9) shows how bad the worst requests are, and users feel that. Redis spikes from fork, big keys and slow commands show up in the tail first.

## 146: How do you reduce p99 latency for Redis calls in Node.js?

Keep the commands small, use pipelining only where it helps, avoid big replies, set timeouts on the client side and move slow work out of the request path. Also check event loop lag in Node.js, since a busy loop adds delay that looks like slow Redis.

## 147: What is a good timeout for a Redis call?

Set it from the latency budget of the request, for example 50 to 200 ms for a web request. A timeout that is too long holds on to resources during an outage. A timeout that is too short causes errors during normal spikes. Measure the p99.9 first.

## 148: What is the cost of keyspace notifications?

With `notify-keyspace-events` on, Redis publishes an event for each change. This adds CPU and pub/sub traffic for every write. Enable only the event types you need, such as expired events for cleanup.

## 149: How do you choose between Redis and a database for a counter?

Redis counters with INCR are fast and atomic, and they are a good fit for hot counters. Persist the totals to a database in batches if they must survive a Redis loss. For exact accounting, do not rely on a cache alone.

## 150: How would you plan a Redis performance review for a slow production app?

Start with the app metrics to find which endpoints are slow and which Redis calls they make. Check SLOWLOG, INFO commandstats and INFO memory on the primary and replicas. Look for big keys, O(N) commands and round trip loops. Fix the top items first, then re-run the load test and compare the p99 numbers.
