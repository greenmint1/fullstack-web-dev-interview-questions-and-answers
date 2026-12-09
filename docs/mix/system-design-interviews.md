# System Design Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about system design: 50 easy, 50 moderate and 50 advanced. The answers cover how to approach a design round, how to estimate scale, and the common building blocks such as caches, shards, queues and rate limiters, along with classic designs like a URL shortener and a chat app. System design has no single right answer, so the answers focus on the choices, the trade-offs and the rough numbers behind a design. Code examples use JavaScript and Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is system design?](#1-what-is-system-design)
- [2: What is a system design interview testing?](#2-what-is-a-system-design-interview-testing)
- [3: What are functional and non-functional requirements?](#3-what-are-functional-and-non-functional-requirements)
- [4: Why should you ask clarifying questions before designing?](#4-why-should-you-ask-clarifying-questions-before-designing)
- [5: What is client-server architecture?](#5-what-is-client-server-architecture)
- [6: What is a load balancer and why use one?](#6-what-is-a-load-balancer-and-why-use-one)
- [7: What is the difference between horizontal and vertical scaling?](#7-what-is-the-difference-between-horizontal-and-vertical-scaling)
- [8: What is a stateless service and why does it matter for scaling?](#8-what-is-a-stateless-service-and-why-does-it-matter-for-scaling)
- [9: What is a CDN?](#9-what-is-a-cdn)
- [10: What is the difference between latency and throughput?](#10-what-is-the-difference-between-latency-and-throughput)
- [11: How is availability measured?](#11-how-is-availability-measured)
- [12: What is the difference between reliability and availability?](#12-what-is-the-difference-between-reliability-and-availability)
- [13: What is a single point of failure?](#13-what-is-a-single-point-of-failure)
- [14: What is a cache?](#14-what-is-a-cache)
- [15: What is a cache hit ratio?](#15-what-is-a-cache-hit-ratio)
- [16: What is a database index and why does it speed up reads?](#16-what-is-a-database-index-and-why-does-it-speed-up-reads)
- [17: What are the main types of NoSQL databases?](#17-what-are-the-main-types-of-nosql-databases)
- [18: What is database replication?](#18-what-is-database-replication)
- [19: What is a read replica?](#19-what-is-a-read-replica)
- [20: What is a message queue?](#20-what-is-a-message-queue)
- [21: Which HTTP methods are idempotent?](#21-which-http-methods-are-idempotent)
- [22: What is an API gateway?](#22-what-is-an-api-gateway)
- [23: What role does DNS play in a system design?](#23-what-role-does-dns-play-in-a-system-design)
- [24: What is a reverse proxy?](#24-what-is-a-reverse-proxy)
- [25: What is rate limiting?](#25-what-is-rate-limiting)
- [26: What is a back-of-the-envelope estimate and why do it?](#26-what-is-a-back-of-the-envelope-estimate-and-why-do-it)
- [27: Which latency numbers should an engineer know?](#27-which-latency-numbers-should-an-engineer-know)
- [28: How do you estimate peak QPS?](#28-how-do-you-estimate-peak-qps)
- [29: How do you estimate storage?](#29-how-do-you-estimate-storage)
- [30: How do you estimate bandwidth?](#30-how-do-you-estimate-bandwidth)
- [31: What is the difference between a monolith and microservices?](#31-what-is-the-difference-between-a-monolith-and-microservices)
- [32: What is strong consistency?](#32-what-is-strong-consistency)
- [33: What is eventual consistency?](#33-what-is-eventual-consistency)
- [34: What is a hot key?](#34-what-is-a-hot-key)
- [35: What is a sticky session?](#35-what-is-a-sticky-session)
- [36: What is a heartbeat in a distributed system?](#36-what-is-a-heartbeat-in-a-distributed-system)
- [37: What is a health check?](#37-what-is-a-health-check)
- [38: Why should every network call have a timeout?](#38-why-should-every-network-call-have-a-timeout)
- [39: What is exponential backoff?](#39-what-is-exponential-backoff)
- [40: Why do APIs use pagination?](#40-why-do-apis-use-pagination)
- [41: When should you use object storage?](#41-when-should-you-use-object-storage)
- [42: What is a webhook?](#42-what-is-a-webhook)
- [43: What is the difference between push and pull?](#43-what-is-the-difference-between-push-and-pull)
- [44: What is the difference between polling and long polling?](#44-what-is-the-difference-between-polling-and-long-polling)
- [45: Why use UUIDs as record IDs in distributed systems?](#45-why-use-uuids-as-record-ids-in-distributed-systems)
- [46: What is the CAP theorem?](#46-what-is-the-cap-theorem)
- [47: Where can user sessions be stored?](#47-where-can-user-sessions-be-stored)
- [48: What is a database connection pool?](#48-what-is-a-database-connection-pool)
- [49: What is a fan-out?](#49-what-is-a-fan-out)
- [50: What is service discovery?](#50-what-is-service-discovery)

### Moderate Questions (51-100)

- [51: How do you approach a URL shortener design?](#51-how-do-you-approach-a-url-shortener-design)
- [52: How do you generate short codes for a URL shortener?](#52-how-do-you-generate-short-codes-for-a-url-shortener)
- [53: Should a URL shortener use a 301 or a 302 redirect?](#53-should-a-url-shortener-use-a-301-or-a-302-redirect)
- [54: How do you handle custom aliases and collisions?](#54-how-do-you-handle-custom-aliases-and-collisions)
- [55: What does the data model for a URL shortener look like?](#55-what-does-the-data-model-for-a-url-shortener-look-like)
- [56: How do you scale reads in a URL shortener?](#56-how-do-you-scale-reads-in-a-url-shortener)
- [57: What is consistent hashing and why use it?](#57-what-is-consistent-hashing-and-why-use-it)
- [58: What are the main sharding strategies?](#58-what-are-the-main-sharding-strategies)
- [59: How do you pick a shard key?](#59-how-do-you-pick-a-shard-key)
- [60: What is the cache-aside pattern?](#60-what-is-the-cache-aside-pattern)
- [61: What are write-through and write-behind caching?](#61-what-are-write-through-and-write-behind-caching)
- [62: How do you handle cache invalidation?](#62-how-do-you-handle-cache-invalidation)
- [63: What is a cache stampede and how do you prevent it?](#63-what-is-a-cache-stampede-and-how-do-you-prevent-it)
- [64: How does a token bucket rate limiter work?](#64-how-does-a-token-bucket-rate-limiter-work)
- [65: How does a sliding window rate limiter work?](#65-how-does-a-sliding-window-rate-limiter-work)
- [66: Where should rate limiting live in a system?](#66-where-should-rate-limiting-live-in-a-system)
- [67: How do you build a rate limiter that works across many servers?](#67-how-do-you-build-a-rate-limiter-that-works-across-many-servers)
- [68: How do you deliver messages in a chat system?](#68-how-do-you-deliver-messages-in-a-chat-system)
- [69: How do you keep message order in a chat system?](#69-how-do-you-keep-message-order-in-a-chat-system)
- [70: How do WebSockets fit into a chat design?](#70-how-do-websockets-fit-into-a-chat-design)
- [71: How do you show online presence at scale?](#71-how-do-you-show-online-presence-at-scale)
- [72: What is fan-out on write for a news feed?](#72-what-is-fan-out-on-write-for-a-news-feed)
- [73: What is fan-out on read for a news feed?](#73-what-is-fan-out-on-read-for-a-news-feed)
- [74: What is the celebrity problem in feed design?](#74-what-is-the-celebrity-problem-in-feed-design)
- [75: How do you rank items in a news feed?](#75-how-do-you-rank-items-in-a-news-feed)
- [76: How do you model data for a chat app?](#76-how-do-you-model-data-for-a-chat-app)
- [77: How do you use a queue for background work?](#77-how-do-you-use-a-queue-for-background-work)
- [78: What is a dead letter queue?](#78-what-is-a-dead-letter-queue)
- [79: What is an idempotency key and how do you use one?](#79-what-is-an-idempotency-key-and-how-do-you-use-one)
- [80: What is the outbox pattern?](#80-what-is-the-outbox-pattern)
- [81: How do consumers avoid processing the same message twice?](#81-how-do-consumers-avoid-processing-the-same-message-twice)
- [82: How do Kafka partitions affect ordering?](#82-how-do-kafka-partitions-affect-ordering)
- [83: How do you choose between SQL and NoSQL in a design interview?](#83-how-do-you-choose-between-sql-and-nosql-in-a-design-interview)
- [84: What is leader election?](#84-what-is-leader-election)
- [85: What is a quorum in replicated systems?](#85-what-is-a-quorum-in-replicated-systems)
- [86: How do you design a file upload service?](#86-how-do-you-design-a-file-upload-service)
- [87: How do you design a notification system?](#87-how-do-you-design-a-notification-system)
- [88: What is a Bloom filter and where is it used?](#88-what-is-a-bloom-filter-and-where-is-it-used)
- [89: How do you change a database schema on a live system?](#89-how-do-you-change-a-database-schema-on-a-live-system)
- [90: How do you paginate a feed reliably?](#90-how-do-you-paginate-a-feed-reliably)
- [91: How do you design search autocomplete?](#91-how-do-you-design-search-autocomplete)
- [92: How do you design for multiple regions?](#92-how-do-you-design-for-multiple-regions)
- [93: How do you cache API responses at the edge?](#93-how-do-you-cache-api-responses-at-the-edge)
- [94: What is a circuit breaker?](#94-what-is-a-circuit-breaker)
- [95: What is bulkhead isolation?](#95-what-is-bulkhead-isolation)
- [96: How do you design for graceful degradation?](#96-how-do-you-design-for-graceful-degradation)
- [97: What is a distributed lock and what are its risks?](#97-what-is-a-distributed-lock-and-what-are-its-risks)
- [98: How do you generate unique IDs across many machines?](#98-how-do-you-generate-unique-ids-across-many-machines)
- [99: How do you run long background jobs safely?](#99-how-do-you-run-long-background-jobs-safely)
- [100: How do you load test a design before launch?](#100-how-do-you-load-test-a-design-before-launch)

### Advanced Questions (101-150)

- [101: How do you structure a 45-minute system design interview?](#101-how-do-you-structure-a-45-minute-system-design-interview)
- [102: How would you design a distributed key-value store?](#102-how-would-you-design-a-distributed-key-value-store)
- [103: How do you repair data that differs between replicas?](#103-how-do-you-repair-data-that-differs-between-replicas)
- [104: How do you resolve conflicting writes?](#104-how-do-you-resolve-conflicting-writes)
- [105: What does Raft do and why does it matter?](#105-what-does-raft-do-and-why-does-it-matter)
- [106: Can you get exactly-once processing?](#106-can-you-get-exactly-once-processing)
- [107: How do you handle a multi-step transaction across services?](#107-how-do-you-handle-a-multi-step-transaction-across-services)
- [108: How would you design a payment system's safety?](#108-how-would-you-design-a-payment-systems-safety)
- [109: How do you design a global ID service?](#109-how-do-you-design-a-global-id-service)
- [110: How would you design a web crawler?](#110-how-would-you-design-a-web-crawler)
- [111: How would you design a video streaming service?](#111-how-would-you-design-a-video-streaming-service)
- [112: How would you design a ride-sharing location service?](#112-how-would-you-design-a-ride-sharing-location-service)
- [113: How would you design a distributed cache cluster?](#113-how-would-you-design-a-distributed-cache-cluster)
- [114: How would you design a log aggregation pipeline?](#114-how-would-you-design-a-log-aggregation-pipeline)
- [115: How do you handle a hot partition in a live system?](#115-how-do-you-handle-a-hot-partition-in-a-live-system)
- [116: How do you design a feed for a very large user base with celebrities?](#116-how-do-you-design-a-feed-for-a-very-large-user-base-with-celebrities)
- [117: How would you design a distributed job scheduler?](#117-how-would-you-design-a-distributed-job-scheduler)
- [118: How do clocks and clock skew affect a distributed design?](#118-how-do-clocks-and-clock-skew-affect-a-distributed-design)
- [119: How do you design observability for a system?](#119-how-do-you-design-observability-for-a-system)
- [120: What are SLOs and error budgets?](#120-what-are-slos-and-error-budgets)
- [121: How do you prepare for a 10x traffic spike?](#121-how-do-you-prepare-for-a-10x-traffic-spike)
- [122: What are load shedding and backpressure?](#122-what-are-load-shedding-and-backpressure)
- [123: How do you design a multi-tenant SaaS data model?](#123-how-do-you-design-a-multi-tenant-saas-data-model)
- [124: How do you move from a monolith to services safely?](#124-how-do-you-move-from-a-monolith-to-services-safely)
- [125: How do you handle data retention and deletion?](#125-how-do-you-handle-data-retention-and-deletion)
- [126: How do you build a rate limiter with low latency across regions?](#126-how-do-you-build-a-rate-limiter-with-low-latency-across-regions)
- [127: How does a search indexing pipeline work?](#127-how-does-a-search-indexing-pipeline-work)
- [128: How do you handle writes in a multi-leader setup?](#128-how-do-you-handle-writes-in-a-multi-leader-setup)
- [129: How do you design for read-your-writes consistency?](#129-how-do-you-design-for-read-your-writes-consistency)
- [130: How do you design a leaderboard at scale?](#130-how-do-you-design-a-leaderboard-at-scale)
- [131: How do you design a counter that gets millions of increments per second?](#131-how-do-you-design-a-counter-that-gets-millions-of-increments-per-second)
- [132: How would you count trending topics in real time?](#132-how-would-you-count-trending-topics-in-real-time)
- [133: How do you reprocess data safely after a bug?](#133-how-do-you-reprocess-data-safely-after-a-bug)
- [134: How do you remove duplicate events in a pipeline?](#134-how-do-you-remove-duplicate-events-in-a-pipeline)
- [135: How do you choose a consistency model for each feature?](#135-how-do-you-choose-a-consistency-model-for-each-feature)
- [136: How do you stop a failure from spreading across services?](#136-how-do-you-stop-a-failure-from-spreading-across-services)
- [137: What is chaos testing and how do you run a game day?](#137-what-is-chaos-testing-and-how-do-you-run-a-game-day)
- [138: How do you deploy changes safely?](#138-how-do-you-deploy-changes-safely)
- [139: How do you handle security in a system design?](#139-how-do-you-handle-security-in-a-system-design)
- [140: How do you version a public API?](#140-how-do-you-version-a-public-api)
- [141: How would you design a real-time collaborative editor?](#141-how-would-you-design-a-real-time-collaborative-editor)
- [142: How do you estimate and design for cost?](#142-how-do-you-estimate-and-design-for-cost)
- [143: What are RTO and RPO?](#143-what-are-rto-and-rpo)
- [144: How do you design for a full region outage?](#144-how-do-you-design-for-a-full-region-outage)
- [145: How do you book a seat without selling it twice?](#145-how-do-you-book-a-seat-without-selling-it-twice)
- [146: When is event sourcing a good design, and when is it not?](#146-when-is-event-sourcing-a-good-design-and-when-is-it-not)
- [147: How do you handle schema changes in events?](#147-how-do-you-handle-schema-changes-in-events)
- [148: What do you ask the interviewer at the end of a system design round?](#148-what-do-you-ask-the-interviewer-at-the-end-of-a-system-design-round)
- [149: How do you explain trade-offs in a design answer?](#149-how-do-you-explain-trade-offs-in-a-design-answer)
- [150: How would you diagnose a p99 latency jump at 3 a.m.?](#150-how-would-you-diagnose-a-p99-latency-jump-at-3-am)

---

# Easy Questions (1-50)

## 1: What is system design?

System design is the process of deciding how the parts of a software system fit together to meet a set of goals. It covers which services and data stores to use, how they talk to each other, how data flows through them, and how the system behaves when traffic grows or a part fails. In an interview, the goal is to show clear thinking about trade-offs, not to draw one perfect diagram.

## 2: What is a system design interview testing?

Interviewers want to see how you handle a vague problem. They check whether you ask good questions, make reasonable assumptions, estimate scale, choose components with reasons, and find bottlenecks. They also watch how you communicate. A candidate who explains why they picked one database over another, and what breaks when traffic doubles, usually does better than one who draws many boxes without reasons.

## 3: What are functional and non-functional requirements?

Functional requirements describe what the system does, such as "users can post a message" or "users can search products". Non-functional requirements describe how well it does those things: latency, availability, durability, consistency, security and cost. Writing both down early helps you choose the design. A chat app that must never lose a message needs different choices from a photo gallery where a lost upload is annoying but not serious.

## 4: Why should you ask clarifying questions before designing?

Interview problems are often vague on purpose. "Design Instagram" could mean uploads only, feeds, direct messages, or all of them. Asking questions narrows the scope and shows that requirements shape the design. Ask about the users, the number of daily active users, the ratio of reads to writes, latency targets, and what is out of scope. Write the answers on the board so the rest of the interview has a clear target.

## 5: What is client-server architecture?

In client-server architecture, clients such as browsers or mobile apps send requests over a network, and servers receive those requests, do the work, and send back responses. Most web systems are built this way. The server holds the shared state and the business logic, while the client handles display and user input. Scaling usually means adding more servers that can answer the same kinds of requests.

## 6: What is a load balancer and why use one?

A load balancer sits in front of a group of servers and spreads incoming requests across them. This lets you add or remove servers without clients noticing, and it keeps one busy server from taking all the traffic. Load balancers also run health checks and stop sending traffic to servers that are down. Common methods include round robin, least connections and hashing on a client key. Cloud providers offer managed versions, such as AWS Elastic Load Balancing.

## 7: What is the difference between horizontal and vertical scaling?

Vertical scaling means giving one machine more CPU, memory or disk. It is simple and needs no code changes, but there is a hard limit, and the machine is still a single point of failure. Horizontal scaling means adding more machines and sharing the work among them. It takes more design effort, such as stateless services and data partitioning, but it can grow much further. Most large systems use both.

## 8: What is a stateless service and why does it matter for scaling?

A stateless service does not keep user data in its own memory between requests. Any copy of the service can handle any request, because the data it needs lives in a database, a cache or the request itself. This makes horizontal scaling and failover easy: if one instance dies, the load balancer sends the next request to another one. Session data and job progress should move to shared storage such as Redis or a database.

## 9: What is a CDN?

A content delivery network is a set of servers spread across many locations that keep copies of static or cacheable content, such as images, JavaScript files and video segments. Users get the content from a nearby edge server, which lowers latency and takes load off the origin server. CDNs work well for public static content. Private or fast-changing data needs more care, such as short cache times or signed URLs.

## 10: What is the difference between latency and throughput?

Latency is the time one request takes from start to finish, usually measured in milliseconds. Throughput is how many requests or how much data the system handles per second. The two are related but not the same. A system can have high throughput and still respond slowly to each request if work sits in a queue. When you state targets, give both, for example "p99 latency under 200 ms at 10,000 requests per second".

## 11: How is availability measured?

Availability is the share of time a system is up and serving requests correctly. It is often written as a number of nines. Three nines (99.9 percent) allows about 8.7 hours of downtime per year. Four nines (99.99 percent) allows about 52 minutes. Five nines allows about 5 minutes. Each extra nine costs more in redundancy and operations, so pick a target that matches what the business needs.

## 12: What is the difference between reliability and availability?

Availability asks whether the system responds right now. Reliability asks whether it keeps working correctly over time, without wrong results or lost data. A system can be available and still return wrong answers, which makes it available but not reliable. Availability comes from redundancy and failover. Reliability also depends on things like backups, safe retries, data checksums and good tests.

## 13: What is a single point of failure?

A single point of failure is any part whose failure takes the whole system down. A single database server, one load balancer or one region are common examples. To remove it, run more than one copy and make sure failover works, which means the standby takes over automatically and clients can find it. Redundancy only helps if the copies do not share a hidden weakness, such as the same power supply or the same bad deploy.

## 14: What is a cache?

A cache is a fast storage layer that keeps copies of data that is slow to fetch or expensive to compute, such as database query results or rendered pages. The app checks the cache first. A hit returns quickly, and a miss goes to the slower source and usually fills the cache. Caches cut latency and database load, but they add a second copy of the data that has to stay reasonably fresh.

## 15: What is a cache hit ratio?

The cache hit ratio is the number of cache hits divided by the total number of lookups. If 900 of 1,000 requests are found in the cache, the hit ratio is 90 percent. A high ratio means the database handles few reads. A low ratio can mean the cache is too small, the keys are too unique, or the data changes too often to be worth caching. Track it as a metric from the start.

## 16: What is a database index and why does it speed up reads?

An index is an extra data structure that lets the database find rows without reading the whole table. Most relational databases use B-tree indexes, which keep keys sorted so a lookup takes logarithmic time. Indexes speed up reads on the columns they cover, but they slow down writes and use disk space, because each insert or update must also update the index. Add indexes based on the queries you actually run.

## 17: What are the main types of NoSQL databases?

NoSQL is a broad group of databases that do not use fixed SQL tables. The main types are key-value stores such as Redis and DynamoDB, document stores such as MongoDB, wide-column stores such as Cassandra, and graph databases such as Neo4j. Each type fits a different access pattern. Key-value stores suit lookups by ID, while wide-column stores suit large write volumes spread across many nodes.

## 18: What is database replication?

Replication keeps copies of the same data on more than one server. It protects against machine failure and lets you spread read traffic across the copies. Copies can be updated synchronously, which waits for the copy to confirm before the write returns, or asynchronously, which is faster but can lose recent writes if the leader dies. Many systems use asynchronous replication and accept a small window of stale reads.

## 19: What is a read replica?

A read replica is a copy of a database that serves read queries only. The primary server takes all the writes and sends its changes to the replicas. Adding replicas helps when reads far outnumber writes, such as on product pages. The cost is replication lag: a replica may be a fraction of a second or more behind the primary, so a user who just saved something may not see it yet. Send that user's reads to the primary for a short time to avoid this.

## 20: What is a message queue?

A message queue holds messages from producers until consumers pick them up. It decouples the parts of a system, so a slow or down consumer does not block the producer, and it smooths out traffic spikes. Typical uses are sending emails, resizing images and processing orders in the background. Examples include RabbitMQ, Amazon SQS and Apache Kafka. Queues often give at-least-once delivery, so consumers must handle duplicate messages.

## 21: Which HTTP methods are idempotent?

An operation is idempotent if doing it several times has the same effect as doing it once. In HTTP, GET, PUT and DELETE are meant to be idempotent, and POST is not. Retrying a PUT that sets a user's email to a fixed value is safe. Retrying a POST that creates an order can create two orders unless you add an idempotency key. This matters because clients and proxies retry requests when they time out.

## 22: What is an API gateway?

An API gateway is a single entry point for client requests. It routes each call to the right backend service and can also handle authentication, rate limits, TLS, logging, request size limits and response caching. This keeps those concerns out of every service. The risk is that the gateway can become a bottleneck or a single point of failure, so it must run as a scaled, redundant layer.

## 23: What role does DNS play in a system design?

The Domain Name System turns names like api.example.com into IP addresses. Clients and resolvers cache DNS answers for the time set by the record's TTL. In system design, DNS points a name at a load balancer, sends users to a nearby region, and switches traffic during a failover. Because of caching, a DNS change does not reach every user at once, so plan failover with that delay in mind.

## 24: What is a reverse proxy?

A reverse proxy sits in front of servers and forwards client requests to them, hiding their addresses. It can terminate TLS, compress responses, cache static files and balance load. Nginx and HAProxy are common examples. A load balancer is often a kind of reverse proxy, so the two terms overlap. The main idea is that clients talk to the proxy and never directly to the backend machines.

## 25: What is rate limiting?

Rate limiting caps how many requests a client can make in a time window, such as 100 requests per minute per API key. It protects the system from abuse, from buggy clients and from traffic spikes that could overload it. When a client goes over the limit, the server usually responds with HTTP 429 Too Many Requests and a Retry-After header. Limits can apply per user, per IP address or per API key.

## 26: What is a back-of-the-envelope estimate and why do it?

A back-of-the-envelope estimate is a quick calculation with rough numbers to size the system: requests per second, storage, bandwidth. The goal is not precision. It is to find the right order of magnitude, such as thousands versus millions of users, because that decides whether one database is enough. Use round numbers, work in powers of ten, and say your assumptions out loud. Interviewers care more about the reasoning than the final figure.

## 27: Which latency numbers should an engineer know?

These are rough, widely quoted orders of magnitude, not exact measurements. A read from main memory takes about 100 nanoseconds. A random read from an SSD takes about 100 microseconds. A round trip inside one data center takes about 0.5 milliseconds. A round trip between the US and Europe takes roughly 100 to 150 milliseconds. Use these numbers to see why a cache hit in memory is far cheaper than a disk read or a call to another region.

## 28: How do you estimate peak QPS?

QPS means queries per second. Start with the daily active users, multiply by the actions each user takes per day, and divide by 86,400 seconds to get the average QPS. Peak traffic is often two to three times the average, depending on the product. For example, 10 million users making 10 reads a day is 100 million reads, about 1,160 per second on average, so plan for around 3,500 per second at peak.

## 29: How do you estimate storage?

Multiply the number of new records per day by the size of one record, then by the number of days you keep the data, and then by the replication factor. For example, 1 million new posts a day at 1 KB each is 1 GB per day. Over five years that is about 1.8 TB, and with three copies about 5.5 TB. Add room for indexes and metadata, which can add a noticeable share on top.

## 30: How do you estimate bandwidth?

Bandwidth is the amount of data moved per second. Multiply the QPS by the average response size. For example, 5,000 requests per second with 200 KB responses is about 1 GB per second, or 8 Gbps. This tells you whether your network links and CDN can carry the traffic. Count both directions, and remember that network speeds are often given in bits while sizes are in bytes, and 1 byte is 8 bits.

## 31: What is the difference between a monolith and microservices?

A monolith is one deployable application where all features share one codebase and one process. Microservices split the system into smaller services, each owning its own data and deploying on its own schedule. Microservices help large teams work in parallel, but they add network calls, partial failures and operational work. A monolith is often the better first choice for a small team, and it can be split later once the boundaries are clear.

## 32: What is strong consistency?

Strong consistency means that after a write completes, every read returns the new value, from any replica. The system behaves as if there is only one copy of the data. This is easier to reason about, which matters for things like bank balances, but it usually costs more latency, because the write must reach enough replicas before it is confirmed. Some systems offer it per request or per key instead of everywhere.

## 33: What is eventual consistency?

Eventual consistency means that if no new writes happen, all replicas will end up holding the same value. Until then, different readers may see old data. It is common in systems that favor speed and availability, such as like counts on a social network or DNS records. Good designs keep the stale window small and tell users when a view might be behind, for example by showing "saving" until the write is confirmed.

## 34: What is a hot key?

A hot key is a single key that gets far more traffic than the others, such as the profile of a famous person or one product in a flash sale. Since hashing sends each key to one shard or node, that node gets overloaded while others sit mostly idle. Fixes include caching the hot key in many places, splitting its writes across several keys with a random suffix, and reading from replicas.

## 35: What is a sticky session?

A sticky session, also called session affinity, makes the load balancer send all requests from one client to the same backend server. It is used when the server keeps session state in its own memory. It works, but it weakens load balancing and makes failover harder, because losing that server loses the sessions on it. Storing sessions in a shared store such as Redis is usually the better design.

## 36: What is a heartbeat in a distributed system?

A heartbeat is a small message that a node sends on a regular schedule to show it is still alive. If a monitor or a peer stops getting heartbeats for a set time, it marks the node as failed and starts recovery, such as moving the node's work to another machine. Heartbeats are used in leader election, cluster membership and service discovery. The timeout has to be long enough to avoid false alarms from slow networks or long garbage collection pauses.

## 37: What is a health check?

A health check is an endpoint or probe that reports whether a service can handle traffic. A load balancer calls it regularly and removes instances that fail. A good health check is shallow and fast, so it confirms the process can respond. Deep checks of dependencies can be useful too, but a deep check that fails when the database is slow can remove every instance at once and make an outage worse.

## 38: Why should every network call have a timeout?

A timeout stops a call from waiting forever when the other side is slow or gone. Without one, threads and connections pile up and the calling service can fail too. Choose the timeout from the latency target. For example, a user-facing request that calls an internal service might allow 300 ms for that call. Pair timeouts with retries carefully, because retries add load to a service that is already struggling.

## 39: What is exponential backoff?

Exponential backoff means waiting longer after each failed attempt, such as 100 ms, then 200 ms, then 400 ms. It gives the failing service time to recover and avoids a flood of retries. Add random jitter to each wait so that many clients do not retry at the same moment. Limit the total number of attempts, and only retry errors that might succeed, such as timeouts or 503 responses.

```javascript
async function withRetry(fn, maxAttempts = 5) {
  for (let attempt = 0; attempt < maxAttempts; attempt++) {
    try {
      return await fn();
    } catch (err) {
      if (attempt === maxAttempts - 1) throw err;
      const base = 100 * 2 ** attempt;
      const delay = Math.random() * base; // full jitter
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
}
```

## 40: Why do APIs use pagination?

Pagination splits a long list into pages so the server does not return millions of rows in one response. The client asks for one page at a time, with a page size limit such as 50 items. This keeps response time and memory use low for both sides. Cursor-based pagination, where the client sends the last item it saw, is usually better than page numbers for lists that change often.

## 41: When should you use object storage?

Object storage, such as Amazon S3 or Google Cloud Storage, keeps files as objects with a key and metadata, reached over HTTP. It is cheap, very durable and scales to huge sizes without managing disks. It suits images, videos, backups, logs and static websites. It is a poor fit for data that needs frequent small updates or low-latency transactions, which belong in a database.

## 42: What is a webhook?

A webhook is an HTTP callback. Instead of your system polling another service for changes, that service sends an HTTP POST to a URL you gave it when an event happens, such as a payment succeeding. Webhooks cut down on wasted requests. The receiver must verify the sender's signature, respond quickly, and handle duplicate or out-of-order deliveries, because senders usually retry.

## 43: What is the difference between push and pull?

In a pull model, the consumer asks for updates on its own schedule, such as a client that calls an API every 30 seconds. In a push model, the server sends updates as they happen, through WebSockets or server-sent events, for example. Pull is simple and keeps control on the client, but it wastes requests when nothing has changed. Push gives fresh data with fewer wasted calls, but it needs open connections and more state on the server.

## 44: What is the difference between polling and long polling?

Short polling asks the server on a fixed interval and gets an answer right away, even when nothing is new. Long polling holds the request open until there is new data or a timeout, and then the client asks again. Long polling gives near-real-time updates with far fewer empty responses. It still keeps one open connection per client. WebSockets fit better when traffic goes both ways and updates are frequent.

## 45: Why use UUIDs as record IDs in distributed systems?

A UUID is a 128-bit identifier that any machine can generate without asking a central service, and collisions are extremely unlikely. This is handy when many services create records at the same time. The cost is size, about 16 bytes, and fully random UUIDs (version 4) spread inserts across a B-tree index, which can slow down writes. Time-ordered UUIDs, such as version 7, reduce that problem.

## 46: What is the CAP theorem?

The CAP theorem says that when a network partition splits the nodes of a distributed data store, the store must choose between consistency, where every read sees the latest write, and availability, where every request gets a response. It does not force that choice when the network is healthy. In practice, CP systems refuse some requests during a partition, while AP systems answer with data that may be stale. Make the choice per feature, not once for the whole system.

## 47: Where can user sessions be stored?

Session data can live in server memory, in cookies signed by the server, in a database, or in a cache such as Redis. Memory is fast but ties the session to one server. Signed cookies remove server state but limit how much data fits and make revocation harder. A shared store such as Redis is the usual choice for systems with many servers, because any server can read the session and entries can expire on their own.

## 48: What is a database connection pool?

A connection pool keeps a set of open database connections ready to reuse, instead of opening a new one for every request. Opening a connection is slow, and each database can only hold so many. The pool lends a connection to a request and takes it back afterward. Size it carefully. With many app instances, the total number of connections can overload the database, so a proxy such as PgBouncer is often added in front.

## 49: What is a fan-out?

Fan-out means one incoming event causes work to be sent to many receivers. For example, when a user posts, the post goes to the feeds of all their followers. Fan-out can happen at write time, when the item is copied to each receiver's feed, or at read time, when the feed is gathered as someone asks for it. The cost grows with the number of receivers, so fan-out is a central concern in feed and notification design.

## 50: What is service discovery?

Service discovery is how a service finds the network address of the other services it needs, when instances start, stop and move. Instead of hardcoding IP addresses, services register with a registry such as Consul, etcd or the DNS built into Kubernetes, and clients look them up by name. Health checks keep the registry accurate. It is what lets an autoscaled fleet work without manual configuration.

# Moderate Questions (51-100)

## 51: How do you approach a URL shortener design?

Start with requirements: create a short link from a long URL, redirect the short link to the original, and maybe support custom aliases and expiry dates. Then estimate scale. For example, 100 million new links a month and a 100 to 1 ratio of reads to writes means about 40 writes per second and about 4,000 reads per second on average. Next, sketch the data model, the code generation, the redirect path and the cache. Spend most of your time on the redirect path, since it is the hot path.

## 52: How do you generate short codes for a URL shortener?

One common method is to give each new link a unique number from a counter or ID service, then encode that number in base 62 using the letters and digits. Seven base 62 characters cover about 3.5 trillion values, which is plenty. The code is simple, and it never collides, because every number is different. The downside is that the codes are predictable, so if privacy matters, add a random shuffle or use random codes with a collision check.

```javascript
const ALPHABET =
  "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";

function toBase62(n) {
  if (n === 0) return ALPHABET[0];
  let out = "";
  while (n > 0) {
    out = ALPHABET[n % 62] + out;
    n = Math.floor(n / 62);
  }
  return out;
}

console.log(toBase62(125)); // "21"
```

## 53: Should a URL shortener use a 301 or a 302 redirect?

A 301 response tells browsers and caches that the move is permanent, so they may skip the shortener on later visits. That takes load off your servers, but you lose click counts for those visits and cannot change the target later. A 302 response is temporary, so every visit comes back to your service. Most shorteners that count clicks use a 302 or 307, because the analytics matter more than saving a few requests.

## 54: How do you handle custom aliases and collisions?

A custom alias, such as a short link that spells a brand name, must be unique, so the write should rely on a unique constraint in the database, not a check followed by an insert. Two users can race for the same alias, and only one insert should win. Reserve some words, such as admin or api, so they cannot be taken. Return a clear 409 Conflict response when the alias is already in use.

## 55: What does the data model for a URL shortener look like?

A simple model has one table or collection keyed by the short code, with the long URL, the owner ID, the creation time, an optional expiry time and a click count. The short code is the primary key, so a redirect is one lookup by key. Click events are better stored separately, in a log or a time series store, so that counting clicks does not slow down the main table. Use a key-value store or a relational database, since the access pattern is almost always a lookup by code.

## 56: How do you scale reads in a URL shortener?

Redirects are read-heavy and the same popular links get hit again and again, so a cache works very well. Put Redis or Memcached in front of the database, with a long TTL for links that rarely change. Add a CDN or edge layer for the most popular links if latency matters across regions. Read replicas help with the rest. The database is rarely the bottleneck once the cache hit ratio is high.

## 57: What is consistent hashing and why use it?

Consistent hashing places both servers and keys on a ring of hash values. A key belongs to the first server found going clockwise from its hash. When a server is added or removed, only the keys between it and its neighbor move, so most of the cache stays in place. Plain modulo hashing, which uses hash % N, moves almost every key when N changes. Virtual nodes, meaning many ring points per server, spread the load more evenly.

```javascript
const crypto = require("node:crypto");

function hash(str) {
  return parseInt(
    crypto.createHash("md5").update(str).digest("hex").slice(0, 8),
    16,
  );
}

class HashRing {
  constructor(nodes, replicas = 100) {
    this.ring = [];
    for (const node of nodes) {
      for (let i = 0; i < replicas; i++) {
        this.ring.push({ hash: hash(`${node}#${i}`), node });
      }
    }
    this.ring.sort((a, b) => a.hash - b.hash);
  }

  getNode(key) {
    const h = hash(key);
    let lo = 0;
    let hi = this.ring.length;
    while (lo < hi) {
      const mid = (lo + hi) >>> 1;
      if (this.ring[mid].hash < h) lo = mid + 1;
      else hi = mid;
    }
    return this.ring[lo % this.ring.length].node;
  }
}

const ring = new HashRing(["cache-a", "cache-b", "cache-c"]);
console.log(ring.getNode("user:42"));
```

## 58: What are the main sharding strategies?

Range sharding splits data by ranges of the key, such as user IDs 1 to 1 million on shard 1. It makes range queries easy, but new data often lands on the last shard, which becomes hot. Hash sharding sends each key to a shard by hashing it, which spreads data evenly but makes range queries scatter across shards. Directory sharding keeps a lookup table that maps each key to a shard, which gives full control but adds a lookup step and a service to keep running.

## 59: How do you pick a shard key?

A good shard key spreads reads and writes evenly across shards and matches the most common queries, so most requests touch only one shard. A user ID is a common choice for a user-centric app, because most queries are about one user. A bad key, such as a country code in a global app, sends most traffic to one shard. Check the key against real traffic patterns and watch for a single value that gets far more load than the others.

## 60: What is the cache-aside pattern?

In cache-aside, the application owns the cache. On a read, it checks the cache first. If the value is missing, it reads from the database, stores the result in the cache with a TTL and returns it. On a write, it updates the database and then deletes the cache key, so the next read loads the fresh value. This is the most common pattern, and it works well because the cache only holds data that was actually asked for.

```javascript
async function getUser(id) {
  const cached = await redis.get(`user:${id}`);
  if (cached) return JSON.parse(cached);

  const user = await db.users.findById(id);
  if (user) {
    await redis.set(`user:${id}`, JSON.stringify(user), { EX: 300 });
  }
  return user;
}

async function updateUser(id, changes) {
  const user = await db.users.update(id, changes);
  await redis.del(`user:${id}`);
  return user;
}
```

## 61: What are write-through and write-behind caching?

Write-through writes to the cache and the database together, before the write is confirmed. Reads after a write are fast and fresh, but every write pays the cost of two stores. Write-behind, also called write-back, writes to the cache first and flushes to the database later in batches. It is faster and cuts database load, but data can be lost if the cache fails before the flush. Use write-behind only when some loss is acceptable.

## 62: How do you handle cache invalidation?

Cache invalidation is hard because a stale copy can live in many places. The usual approaches are a TTL that caps how old data can get, deleting or updating the cache key on each write, and versioned keys that change when the data changes. Keep the TTL short for data that changes often and long for data that rarely changes. For data that must be fresh, combine a TTL with explicit deletes on write, so a missed delete still expires.

## 63: What is a cache stampede and how do you prevent it?

A cache stampede happens when a popular key expires and many requests miss at once, so all of them hit the database together. Common fixes are a lock so only one request reloads the value while the others wait or get the old value, early refresh before the TTL ends, and adding a small random offset to TTLs so many keys do not expire at the same moment. Serving slightly stale data while one request refreshes the value is often the best choice.

## 64: How does a token bucket rate limiter work?

A token bucket holds up to a fixed number of tokens. Tokens are added at a steady rate, such as 10 per second. Each request takes one token, and if the bucket is empty, the request is rejected or delayed. The bucket size allows short bursts, while the refill rate sets the long-term average. This is one of the most common rate limiting methods because it is simple and allows bursts that fit real traffic.

```javascript
class TokenBucket {
  constructor(capacity, refillPerSecond) {
    this.capacity = capacity;
    this.refillPerSecond = refillPerSecond;
    this.tokens = capacity;
    this.lastRefill = Date.now();
  }

  tryTake() {
    const now = Date.now();
    const elapsedSeconds = (now - this.lastRefill) / 1000;
    this.tokens = Math.min(
      this.capacity,
      this.tokens + elapsedSeconds * this.refillPerSecond,
    );
    this.lastRefill = now;

    if (this.tokens >= 1) {
      this.tokens -= 1;
      return true;
    }
    return false;
  }
}

const bucket = new TokenBucket(10, 5); // bursts of 10, then 5 per second
console.log(bucket.tryTake());
```

## 65: How does a sliding window rate limiter work?

A fixed window counter resets at set times, so a client can send a full limit at the end of one window and another full limit at the start of the next. A sliding window avoids this by counting requests over the last N seconds from now. The sliding window log stores each request time and is exact but uses more memory. The sliding window counter estimates the count by mixing the current and previous window counts, which is cheap and accurate enough for most uses.

## 66: Where should rate limiting live in a system?

Rate limiting can run at the edge, in an API gateway, in a reverse proxy such as Nginx, or inside each service. The edge is the best place to block abuse early and save backend work. Per-user limits, which need business rules, are often better in the service or a shared store. A good design uses more than one layer: a coarse limit at the edge to stop floods and finer limits closer to the business logic.

## 67: How do you build a rate limiter that works across many servers?

If each server keeps its own counters, a client that hits different servers gets many times the limit. Move the counter to a shared store such as Redis. Each request runs an atomic operation, often a Lua script or INCR with EXPIRE, so two servers cannot both take the last token. Accept a small cost in latency for the network call, or use local counters that sync to the shared store every few hundred milliseconds if the limit can be approximate.

## 68: How do you deliver messages in a chat system?

The sender posts a message to the chat service, which stores it and then pushes it to each recipient. Online recipients receive it over an open WebSocket connection. Offline recipients get it when they next connect, or through a push notification. Each message needs an ID and a timestamp, and the client acknowledges receipt so the server can resend if an ack is missing. The database must store messages before the sender is told the send succeeded.

## 69: How do you keep message order in a chat system?

Messages in one conversation need a consistent order, so give each conversation its own sequence numbers, or use a partition or queue keyed by the conversation ID. Messages with the same key go to the same partition, which keeps them in order. Timestamps from different devices can be out of order because of clock skew, so do not rely on them alone for order. Clients can sort by the server sequence number and show gaps as a reason to fetch missing messages.

## 70: How do WebSockets fit into a chat design?

A WebSocket is a long-lived connection that lets the server push messages to a client at any time. Each chat server keeps connections for its own users. When user A messages user B, the message must reach the server that holds B's connection, so a pub/sub layer such as Redis pub/sub or a message broker is used to route it. Keep a map of which server holds each user's connection, and plan for reconnects, since mobile networks drop often.

## 71: How do you show online presence at scale?

Presence means knowing who is online. Each client sends a heartbeat every 20 to 30 seconds. The server stores the last heartbeat time with a TTL in a fast store, so a user is online while a recent heartbeat exists. Do not broadcast every change to every friend, since that floods the system for users with many contacts. Send presence updates only to people who have the chat open, or batch them, and accept that the status is approximate.

## 72: What is fan-out on write for a news feed?

With fan-out on write, when a user posts, the system copies the post ID into the feed list of every follower right away. Reading a feed is then a single fast lookup of that list. This makes reads cheap, which suits apps where people read far more than they post. The cost is heavy write work for accounts with many followers, and wasted work for followers who rarely open the app.

## 73: What is fan-out on read for a news feed?

With fan-out on read, a post is stored once with its author. When a user opens their feed, the system gathers recent posts from everyone they follow, merges them and sorts them. Writes are cheap, and there is no copying to millions of feeds. The cost is slower reads, because the work happens at request time, and it grows with the number of accounts followed. Caching the merged result helps.

## 74: What is the celebrity problem in feed design?

A celebrity with 50 million followers makes fan-out on write very expensive, since one post triggers 50 million writes. Many systems use a hybrid. Normal accounts fan out on write. Celebrity posts are stored once, and their posts are merged into each follower's feed at read time. This keeps the write cost bounded and still gives fast feeds for most users. The threshold for what counts as a celebrity is a tuning choice.

## 75: How do you rank items in a news feed?

Ranking usually starts with a candidate set of recent posts from the people a user follows. A scoring step then sorts them, using signals such as recency, the relationship with the author, the post type, and how often the user engaged with similar content. Simple feeds sort by time. Ranked feeds need a model or a score formula, and the score is often computed in batches or cached, since scoring every post for every request is too slow.

## 76: How do you model data for a chat app?

Use one table for conversations and one for members, with a row for each user in each conversation. Store messages in a messages table keyed by conversation ID and a sequence number, so a page of history is one range query. Store the last read sequence number per member to compute unread counts. For large apps, a wide-column store such as Cassandra fits well, because the main query is "give me the latest messages in this conversation".

## 77: How do you use a queue for background work?

A producer puts a job on the queue and returns to the user right away. A worker takes the job, does the work, and then acknowledges it so the queue removes it. If the worker crashes before acknowledging, the queue makes the job visible again and another worker picks it up. Keep jobs small, include the IDs they need instead of large payloads, and make the work safe to run twice.

## 78: What is a dead letter queue?

A dead letter queue holds messages that failed too many times to process. Without one, a bad message can be retried forever and block other work, or be dropped with no trace. Moving it to a separate queue keeps the main flow moving and gives someone a place to inspect and replay it after a fix. Alert on the size of the dead letter queue, because a growing one usually means a bug.

## 79: What is an idempotency key and how do you use one?

An idempotency key is a unique value the client sends with a request, such as a payment, so the server can tell a retry from a new request. The server stores the result for each key. If the same key arrives again, it returns the saved result instead of doing the work again. Store the key and the result in a shared store with an expiry, and use an atomic set-if-not-exists to avoid two copies running at once.

```javascript
const express = require("express");
const { createClient } = require("redis");

const app = express();
app.use(express.json());
const redis = createClient();
redis.connect();

app.post("/payments", async (req, res) => {
  const key = req.get("Idempotency-Key");
  if (!key) {
    return res
      .status(400)
      .json({ error: "Idempotency-Key header is required" });
  }

  const saved = await redis.get(`idem:${key}`);
  if (saved) {
    return res.status(200).json(JSON.parse(saved));
  }

  const payment = await createPayment(req.body);
  await redis.set(`idem:${key}`, JSON.stringify(payment), {
    NX: true,
    EX: 86400,
  });
  res.status(201).json(payment);
});
```

The example has a small race between the check and the save. Two identical requests that arrive at the same moment can both pass the check. For a payment system, a unique database constraint on the key is the safer guard.

## 80: What is the outbox pattern?

The outbox pattern solves a common bug. A service saves data to its database and then publishes an event to a queue. If the second step fails, the data and the event no longer match. With the outbox pattern, the service writes the event to an outbox table in the same database transaction as the data. A separate relay reads the outbox and publishes the events, then marks them sent. Consumers must still handle duplicates.

## 81: How do consumers avoid processing the same message twice?

Most queues deliver at least once, so duplicates will happen after retries or timeouts. The consumer should record each processed message ID in the same transaction as its side effect, such as a database row with a unique constraint. A second copy then fails the insert and is skipped. For actions that cannot be wrapped in a transaction, use an idempotency key on the downstream call.

## 82: How do Kafka partitions affect ordering?

Kafka keeps order only within a partition. Messages with the same key go to the same partition, so an order's events stay in sequence if the key is the order ID. Ordering across partitions is not guaranteed. More partitions allow more parallel consumers, but each partition is consumed by only one consumer in a group at a time. Choose the partition key to match the ordering you need, and pick a partition count that leaves room to grow.

## 83: How do you choose between SQL and NoSQL in a design interview?

Start from the access pattern and the data shape. If the data is related and needs joins, transactions across several tables, or flexible ad-hoc queries, a relational database such as PostgreSQL is a safe choice. If the access is mostly by a known key, the data is large, and the system needs horizontal scaling with simple queries, a key-value or wide-column store fits better. Say what you give up with each choice, and note that many systems use both.

## 84: What is leader election?

Leader election picks one node to coordinate a task, such as accepting writes or running a scheduled job. The nodes agree on a leader through a consensus system like ZooKeeper, etcd or Raft. When the leader stops sending heartbeats, the others start an election, and one becomes the new leader. The key point is that the old leader must not keep acting as leader, which is handled with lease timeouts and fencing tokens.

## 85: What is a quorum in replicated systems?

A quorum is the minimum number of replicas that must agree for a read or write to count. With N replicas, a write needs W acknowledgments and a read asks R replicas. If R + W is greater than N, every read overlaps with at least one replica that has the latest write. For example, with N = 3, W = 2 and R = 2, reads see the latest value while still tolerating one failed node.

## 86: How do you design a file upload service?

Do not send big files through the application servers. The client asks the API for a presigned upload URL, then uploads straight to object storage such as S3. Large files use multipart upload, so a failed part can be retried alone. When the upload finishes, storage sends an event, and a worker runs checks, scans the file and creates thumbnails. The database stores only the metadata and the object key.

## 87: How do you design a notification system?

Notifications come from many sources, so put them behind one service that accepts events on a queue. The service decides who should get the message, checks user preferences and quiet hours, and then routes each message to a channel such as push, email or SMS. Each channel has its own worker and retry rules, and rate limits protect providers. Store every notification so the user can see history and so you can debug delivery problems.

## 88: What is a Bloom filter and where is it used?

A Bloom filter is a compact structure that answers "is this item in the set?" It can say an item is definitely not in the set, or that it probably is. It uses far less memory than a full set, at the cost of some false positives. Systems use it to skip disk reads, for example to check whether a key might exist in an SST file before reading it, or to filter out URLs a crawler has already seen.

## 89: How do you change a database schema on a live system?

Use the expand and contract pattern. First add the new column or table in a way that old code still works. Deploy code that writes to both the old and new shapes. Backfill the old rows in small batches so the database stays responsive. Switch reads to the new shape, then stop writing the old one, and finally drop it. Each step can be rolled back, which makes the change safe.

## 90: How do you paginate a feed reliably?

Offset pagination breaks when new items arrive, because items shift between pages, so users see duplicates or miss posts. Keyset or cursor pagination fixes this. The client sends the last item it saw, such as the timestamp and ID of the last post, and the server returns the next items after that point. It is also faster on large data, because the database uses an index to jump to the cursor.

## 91: How do you design search autocomplete?

Autocomplete needs answers in a few milliseconds. A common design stores popular query prefixes in a trie or in a sorted list in a store such as Redis, with the top suggestions cached for each prefix. Counts come from a logging pipeline that updates the suggestions in batches, not on every keystroke. The client debounces requests, so a fast typist does not send a request for every letter.

## 92: How do you design for multiple regions?

Decide first whether users need data close to them, and whether writes must happen in every region. A common setup is one primary region for writes, with read replicas in other regions for nearby users. Route users by DNS or anycast to the nearest healthy region. Plan for a region failure, which means knowing the data loss you accept and how traffic moves. Cross-region calls add latency, so keep most requests inside one region.

## 93: How do you cache API responses at the edge?

Set Cache-Control headers on responses that can be shared, such as public product data with max-age=60. Use s-maxage for shared caches like a CDN, and stale-while-revalidate to serve old data while a fresh copy loads in the background. Vary the cache key only on headers that change the response, such as language. Do not cache responses that depend on a logged-in user unless the key includes that user, since mixing user data is a serious leak.

## 94: What is a circuit breaker?

A circuit breaker stops calls to a service that keeps failing, so the caller fails fast instead of waiting on timeouts. It has three states. Closed means calls go through and failures are counted. Open means calls fail right away for a set time. Half-open lets a few trial calls through, and if they succeed, the breaker closes again. This protects the caller's threads and gives the failing service room to recover.

```javascript
class CircuitBreaker {
  constructor(fn, { failureThreshold = 5, resetTimeoutMs = 10000 } = {}) {
    this.fn = fn;
    this.failureThreshold = failureThreshold;
    this.resetTimeoutMs = resetTimeoutMs;
    this.failures = 0;
    this.openedAt = null;
  }

  async call(...args) {
    if (this.openedAt !== null) {
      if (Date.now() - this.openedAt < this.resetTimeoutMs) {
        throw new Error("circuit open");
      }
      // half-open: let this one trial call through
    }

    try {
      const result = await this.fn(...args);
      this.failures = 0;
      this.openedAt = null;
      return result;
    } catch (err) {
      this.failures += 1;
      if (this.failures >= this.failureThreshold) {
        this.openedAt = Date.now();
      }
      throw err;
    }
  }
}
```

This version is simplified. A production breaker also limits how many trial calls run at once in half-open state, so use a tested library in real code.

## 95: What is bulkhead isolation?

Bulkheads split resources so one failing part cannot drain all of them. For example, give each downstream service its own connection pool or thread limit. If the recommendations service hangs, only its pool fills up, while calls to payments keep working. The name comes from ship compartments that stop a leak from sinking the whole ship. Bulkheads work well with timeouts and circuit breakers.

## 96: How do you design for graceful degradation?

Decide in advance which features can fail without breaking the core flow. A product page can hide reviews when the reviews service is down, but still show the price and the buy button. Use defaults, cached data or a simpler version of the feature. Mark the optional calls clearly in the design, set short timeouts for them, and test the degraded path, since it is rarely exercised in normal operation.

## 97: What is a distributed lock and what are its risks?

A distributed lock makes sure only one process runs a critical section at a time, across many machines. It is often built with Redis using SET key token NX PX ttl, which sets the key only if it does not exist and expires it after a time. The risks are real. A process can pause longer than the lock lasts, and then another process holds the lock while the first one still writes. Fencing tokens, which increase with each lock grant and are checked by the storage layer, close this gap.

## 98: How do you generate unique IDs across many machines?

A Snowflake-style ID packs a timestamp, a machine ID and a counter into one 64-bit number. The timestamp keeps IDs roughly sorted by time, the machine ID keeps two machines from colliding, and the counter handles many IDs in the same millisecond. Each machine needs its own machine ID, often assigned at startup. The layout below uses 41 bits for time, 10 for the machine and 12 for the counter.

```javascript
const EPOCH = 1700000000000; // custom start time in milliseconds

function makeId(timestampMs, machineId, sequence) {
  return (
    (BigInt(timestampMs - EPOCH) << 22n) |
    (BigInt(machineId) << 12n) |
    BigInt(sequence)
  );
}

console.log(makeId(Date.now(), 7, 0).toString());
```

The machine ID must be from 0 to 1023, and the sequence from 0 to 4095. If one machine uses more than 4,096 IDs in a millisecond, it has to wait for the next millisecond.

## 99: How do you run long background jobs safely?

Break a long job into small steps that can each be retried. Store the job state, such as the last completed step or the last processed ID, so a restart picks up from the right place. Use a queue or a scheduler, not a web request, to start the job. Send progress updates through a status record that the client can poll. A job that can resume is far easier to operate than one that starts over after every crash.

## 100: How do you load test a design before launch?

Write a test that matches real traffic: the same mix of reads and writes, realistic payload sizes and a ramp up to the expected peak, then a spike above it. Watch latency percentiles, error rates, queue depths and database connections, not just averages. Look for the first component that saturates. Test failures too, such as a dead cache or a slow dependency, because the behavior under failure is often what breaks first. Run tests against a staging system that is as close to production as you can make it.

# Advanced Questions (101-150)

## 101: How do you structure a 45-minute system design interview?

Spend the first 5 to 8 minutes on requirements and scope, then 3 to 5 minutes on rough estimates. Use the next 10 minutes for a high-level design with the main components and the data flow. Spend the next 15 to 20 minutes deep in one or two areas that matter most for the problem, such as the write path or the feed generation. Leave the last 5 minutes for bottlenecks, failure handling and what you would do next. Keep checking in with the interviewer, since they often steer the depth.

## 102: How would you design a distributed key-value store?

Use consistent hashing to split keys across nodes, and replicate each key to N nodes that follow it on the ring. Choose a quorum setting such as N = 3, W = 2, R = 2 to balance consistency and availability. Use hinted handoff so writes still succeed when a replica is down, and the data is sent to it later. Track versions with vector clocks or timestamps to detect conflicts. Membership and failure detection can use gossip between nodes.

## 103: How do you repair data that differs between replicas?

Two repair methods work together. Read repair fixes stale copies when a read finds different versions, by writing the newest version back to the lagging replicas. Anti-entropy runs in the background and compares replicas, often with Merkle trees, which let two nodes find the differing ranges while sending very little data. Together they keep replicas converging without a full copy of the data.

## 104: How do you resolve conflicting writes?

When two writes happen on different replicas without seeing each other, the system has a conflict. Last-write-wins keeps the write with the latest timestamp. It is simple, but it can silently drop a write, and clocks may disagree. Vector clocks detect that the writes are concurrent, so the application can merge them. Some data types, such as counters and sets, can use CRDTs, which merge without conflicts by design.

## 105: What does Raft do and why does it matter?

Raft is a consensus algorithm that lets a group of nodes agree on a shared log of changes, even when some nodes fail. One node is the leader and sends log entries to the others. A change counts as committed once a majority has stored it. If the leader fails, the nodes hold an election, and the new leader has all committed entries. Systems such as etcd and Consul use Raft, which is why it is often the answer when an interview asks how to agree on configuration.

## 106: Can you get exactly-once processing?

True exactly-once delivery across machines is not possible in general, because a message can always be sent and the acknowledgment lost. What you can get is exactly-once effects. The usual way is at-least-once delivery combined with idempotent processing, where the consumer records the message ID in the same transaction as its effect. Some platforms, such as Kafka with transactions, offer exactly-once semantics within their own boundaries, and the claim should be stated carefully.

## 107: How do you handle a multi-step transaction across services?

Each service has its own database, so one ACID transaction cannot cover them all. A saga breaks the work into local steps. For example, an order saga reserves stock, charges the card and creates a shipment. If a later step fails, the saga runs compensating actions, such as releasing the stock and refunding the card. Sagas need idempotent steps and a way to track progress.

```javascript
async function placeOrder(order) {
  const steps = [
    {
      run: () => inventory.reserve(order),
      undo: () => inventory.release(order),
    },
    { run: () => payments.charge(order), undo: () => payments.refund(order) },
    { run: () => shipping.schedule(order), undo: () => shipping.cancel(order) },
  ];

  const done = [];
  try {
    for (const step of steps) {
      await step.run();
      done.push(step);
    }
    return { status: "placed" };
  } catch (err) {
    for (const step of done.reverse()) {
      await step.undo();
    }
    return { status: "failed", reason: err.message };
  }
}
```

The compensations can fail too, so a real saga stores its progress and retries the undo steps until they succeed.

## 108: How would you design a payment system's safety?

Every payment request carries an idempotency key, and the payment record has a unique constraint on it. Money movement is recorded in a double-entry ledger, where every debit has a matching credit, so balances can be checked. A reconciliation job compares your records with the payment provider's reports each day and flags any mismatch for review. Webhooks from providers are verified by signature and processed idempotently, since they can arrive late or twice.

## 109: How do you design a global ID service?

An ID service must be fast, unique and available. Each node can get a block of IDs from a central allocator, such as a range of 1,000 at a time. Nodes then hand out IDs from their block without a network call, and a crash loses only the unused part of the block. The layout can use a timestamp and machine ID, as in Snowflake, so IDs stay roughly ordered. Decide whether IDs need to be sortable, secret or short, since those needs change the design.

## 110: How would you design a web crawler?

Start with a set of seed URLs and a URL frontier, which is a queue of pages to fetch. A fetcher downloads each page, a parser pulls out links and text, and new links go back into the frontier after a check against a seen set, often a Bloom filter for memory savings. Politeness rules limit how often the crawler hits one host, and robots.txt is respected. Prioritize pages by importance, and store the content in object storage with an index built from it.

## 111: How would you design a video streaming service?

Upload goes to object storage, then a transcoding pipeline makes several resolutions and bitrates, and splits the video into short segments. The player uses adaptive bitrate streaming, such as HLS or DASH, so it can switch quality based on bandwidth. Segments and the manifest files are served from a CDN, since most viewers request the same popular content. The metadata, such as titles and watch progress, lives in regular databases.

## 112: How would you design a ride-sharing location service?

Drivers send their location every few seconds. Store the latest position in an in-memory store, indexed by a geospatial scheme such as geohash or S2 cells, so a query for nearby drivers reads only a few cells. Writes are frequent, so partition the data by region. Matching uses the nearby drivers and a scoring step. Keep history separately, since the live index only needs the latest point for each driver.

## 113: How would you design a distributed cache cluster?

The cluster splits keys across nodes with consistent hashing, and it keeps replicas of each key so one node failure does not lose the data or cause a stampede to the database. A client library or proxy finds the right node for each key. Each node runs an eviction policy such as LRU, and it has a memory limit. Monitor the hit ratio, the memory per node and the number of connections. Adding a node moves only a share of the keys, which keeps the cluster stable during scaling.

## 114: How would you design a log aggregation pipeline?

Each service writes structured logs, and an agent on each host ships them to a queue such as Kafka. Stream processors parse, filter and enrich the logs, then write them to a search index or a column store. Old logs move to cheaper object storage. Set retention by log type, since debug logs rarely need a long life. Sampling and rate limits protect the pipeline when one service logs too much.

## 115: How do you handle a hot partition in a live system?

First confirm it is a real hot partition, not a slow query, by checking traffic per key or per shard. Short-term fixes include caching the hot key, adding read replicas and rate limiting the noisy client. A lasting fix changes the data layout, such as splitting the hot key into several sub-keys and combining them on read, or moving the hot tenant to its own shard. Build a way to move data between shards before you need it.

## 116: How do you design a feed for a very large user base with celebrities?

Use the hybrid approach. Normal accounts fan out on write into precomputed feed lists stored in a fast store, with a cap on how long each list is. Celebrity posts are stored once. At read time, the feed service merges the precomputed list with the latest posts from the celebrities that the user follows, then ranks the merged set. Cache the final feed for a short time, and let the feed be a bit stale, since users rarely notice a few seconds.

## 117: How would you design a distributed job scheduler?

A scheduler stores job definitions with a next run time, and a set of workers polls for due jobs. To avoid two workers running the same job, claim each job with an atomic update, or use a lease with a short expiry. Jobs that need to run exactly once per time slot use a unique key for each run. Missed runs after an outage need a policy, such as run once and catch up, or skip. Retries use backoff, and failed runs go to a dead letter queue.

## 118: How do clocks and clock skew affect a distributed design?

Machine clocks drift, and two machines can differ by milliseconds or more. A timestamp from one machine can look older or newer than it is. Do not use wall clock timestamps alone to order events across machines. Use logical clocks, sequence numbers from a single source, or hybrid logical clocks for ordering. Use monotonic clocks for measuring durations on one machine. Lease and expiry logic must allow for skew, with a safety margin.

## 119: How do you design observability for a system?

Collect three types of signals. Metrics, such as request rate, error rate and latency percentiles, show the health of the system over time. Logs show what happened on a specific request. Traces follow one request across services, which helps find slow hops. Use a common request ID in all three. Set alerts on user-facing symptoms, such as error budget burn, rather than on every internal metric.

## 120: What are SLOs and error budgets?

An SLO is a target for a service level, such as 99.9 percent of requests succeeding within 300 ms over 30 days. An SLI is the measured value, and an SLO is the goal set for it. The error budget is the amount of failure the SLO allows, which is 0.1 percent in this example. When the budget runs low, the team slows down feature releases and works on reliability. The budget turns a debate about risk into a clear rule.

## 121: How do you prepare for a 10x traffic spike?

Find the bottlenecks first with a load test. Scale the stateless layers with autoscaling, and warm up caches before the event, since a cold cache sends a flood to the database. Raise limits on connection pools and queues only after checking what the database can take. Set up load shedding and rate limits so the system degrades instead of failing. Prepare a runbook and make sure someone is on call.

## 122: What are load shedding and backpressure?

Backpressure is a signal from a slow component that tells the caller to slow down, such as a full queue that blocks the producer or a 429 response. Load shedding is the decision to reject some work when the system is overloaded, so the rest can finish. Shed the least important requests first, such as background syncs, and keep login and checkout working. Both keep a system alive under pressure instead of letting every request time out.

## 123: How do you design a multi-tenant SaaS data model?

Choose an isolation level. Shared tables with a tenant ID column on every row are cheap and simple, but a bug in a query can leak data, so use row-level security and tenant-scoped queries. Separate schemas per tenant give stronger isolation with more operational work. A separate database per tenant suits large or regulated customers. Put the tenant ID in every cache key and every log line, and plan how big tenants are moved between shards.

## 124: How do you move from a monolith to services safely?

Use the strangler fig pattern. Put a routing layer in front of the monolith, then move one feature at a time into a new service, sending its traffic through the router. Start with a feature that has clear boundaries and few shared tables. Keep both versions running with a way to switch back. Move the data last, and only after the new service can be the owner of it. Measure each step, and stop when the benefit no longer outweighs the cost.

## 125: How do you handle data retention and deletion?

Start by listing each data type, why you keep it and how long the law or the product needs it. Set retention rules per type, and enforce them with scheduled deletion jobs or TTLs in the store. For a right-to-erasure request, the delete must reach the primary data, the replicas, the caches, the backups within their window and the analytics copies. Log each deletion, and test the job, since a deletion that never runs is a common compliance failure.

## 126: How do you build a rate limiter with low latency across regions?

A global exact counter needs a cross-region call on every request, which is too slow. Instead, each region keeps a local bucket that gets a share of the global limit, for example 1/N of the rate. A background sync shifts unused tokens between regions every few hundred milliseconds. The limit is approximate, so the design accepts small overshoots in exchange for speed. State the trade-off clearly in the interview.

## 127: How does a search indexing pipeline work?

Documents are read from the source database through change events, not full scans. A pipeline transforms each document into indexed fields, including tokens, stems and metadata. The search engine builds an inverted index that maps each term to the documents that contain it. Updates write new segments, and merges clean up old ones. Reindexing creates a new index in the background, and an alias switch moves traffic to it without downtime.

## 128: How do you handle writes in a multi-leader setup?

Multi-leader setups let each region accept writes, which lowers latency but creates conflicts. Reduce conflicts by routing each user or record to a home region, so most writes for a record go to one leader. For shared data, pick a conflict strategy in advance, such as last-write-wins for simple fields, merge rules for sets and CRDTs for counters. Test the conflict paths, since they are rare and easy to get wrong.

## 129: How do you design for read-your-writes consistency?

A user should see their own write right away, even if other users see it later. One way is to read from the primary for a short time after a write, such as 5 seconds. Another is to send the user's session a version token with the write, and have replicas wait until they reach that version before answering. The second method keeps load on the replicas, but it needs a way to track versions per user.

## 130: How do you design a leaderboard at scale?

A Redis sorted set fits well. ZADD sets a player's score, ZINCRBY adds to it, and ZREVRANGE with a range returns the top players. Ranks come from ZREVRANK. For very large boards, split players into shards by score range or by region, and merge the top results from each shard. Cache the top 100 list, since it is read far more often than it changes.

```javascript
const { createClient } = require("redis");
const redis = createClient();
await redis.connect();

async function addScore(player, points) {
  await redis.zIncrBy("leaderboard", points, player);
}

async function topTen() {
  return redis.zRangeWithScores("leaderboard", 0, 9, { REV: true });
}
```

## 131: How do you design a counter that gets millions of increments per second?

One key with one row becomes a hot spot, because every increment locks the same row. Use sharded counters. Split the count into N sub-counters, such as 100 keys named views:0 to views:99, and pick one at random for each increment. A read sums all the sub-counters. Batch increments on the client or in a buffer and write them in groups. Accept that the total can lag a little, since exact real-time totals are rarely needed.

## 132: How would you count trending topics in real time?

Count events in short time buckets, such as one-minute buckets, and keep the last 60 buckets to form a sliding window. Storing exact counts for every topic costs a lot of memory, so use approximate structures such as a Count-Min Sketch, which uses fixed memory and can overestimate but not underestimate counts. Rank the topics by the recent score and compare against a longer baseline, so a topic that is always busy does not look like a trend.

## 133: How do you reprocess data safely after a bug?

Keep the raw events so you can rebuild derived data. Run the fixed logic into a new output table, not over the live one, and compare the two before switching. Process in batches with checkpoints so a failure does not restart everything. Make the job idempotent, so running it twice gives the same result. Plan the switch-over with a short window, and be ready to roll back to the old output.

## 134: How do you remove duplicate events in a pipeline?

Each event gets a unique ID from its producer. The pipeline keeps a set of recently seen IDs for a time window, such as 24 hours, in a fast store, and drops any event whose ID is already in the set. Exact deduplication over all time needs much more storage, so most systems limit the window and accept that very late duplicates may slip through. Downstream writes should still be idempotent for the cases the window does not cover.

## 135: How do you choose a consistency model for each feature?

Start from what breaks for the user when data is stale. A payment balance and a seat in a flight booking need strong consistency. A like count or a follower count can be eventually consistent. Most systems mix both, so the design names the consistency level for each data path. Put strong reads and writes on the core paths, and use caches and replicas for the rest. Say which failure you accept for each choice.

## 136: How do you stop a failure from spreading across services?

Set timeouts on every call and use circuit breakers to fail fast. Limit retries to a small budget, such as 10 percent of extra requests, so retries do not multiply the load on a struggling service. Use bulkheads to keep one dependency from using all the threads. Shed load when queues grow. These controls stop one slow service from pulling down its callers, which is the usual way a small outage becomes a large one.

## 137: What is chaos testing and how do you run a game day?

Chaos testing deliberately breaks parts of the system, such as killing a node, adding network delay or cutting a dependency, to see if the design holds. A game day is a planned session where the team runs one or more of these failures with a clear goal, a rollback plan and people watching. Start in staging, then move to production with small blast radius. Record what happened, fix the gaps and repeat the test later.

## 138: How do you deploy changes safely?

Use a canary release, where a small share of traffic goes to the new version first, and watch error rates and latency. If the metrics stay healthy, increase the share step by step. Blue-green deployment runs two full environments and switches traffic at once, which makes rollback easy. Feature flags separate deploy from release, so a risky feature can be turned off without a new build. Keep database changes backward compatible, so old and new code can run side by side.

## 139: How do you handle security in a system design?

Cover four areas. Authentication checks who the caller is, usually with OAuth 2.0 or OpenID Connect tokens. Authorization checks what they can do, using roles or policies at every service, not only at the edge. Encryption in transit uses TLS between all services and clients. Encryption at rest protects stored data, with keys managed by a key management service. Add audit logs for sensitive actions, and limit the blast radius with least privilege for each service account.

## 140: How do you version a public API?

Changes that break clients need a new version. Options include a version in the URL, such as /v2/orders, a version header, or a version date that the client pins. Avoid breaking changes inside a version: adding optional fields is safe, while renaming or removing fields is not. Support old versions for a published period, announce deprecations early, and track which clients still use old versions before you remove anything.

## 141: How would you design a real-time collaborative editor?

Two common approaches are operational transformation and CRDTs. Operational transformation rewrites each edit against concurrent edits so they can be applied in any order, and Google Docs uses a form of it. CRDTs give each character a stable ID so merges are safe without a central server, which suits offline work. Clients send edits over WebSockets, the server keeps the document history, and snapshots keep loading fast.

## 142: How do you estimate and design for cost?

Cost comes from compute, storage, data transfer and requests. Estimate each one from the earlier numbers, such as QPS times the cost per request, and storage times the retention period. Egress bandwidth is often the biggest surprise, so put a CDN in front of large content. Use tiered storage for cold data, and autoscale to match real traffic. Ask about the budget early, since the cheapest design and the fastest design are often different.

## 143: What are RTO and RPO?

Recovery time objective, or RTO, is how long a system can be down after a failure before it must be back. Recovery point objective, or RPO, is how much recent data you can afford to lose, measured as time. A payment system may need an RPO close to zero, which means synchronous replication. A reporting system may accept an RPO of a day, which means nightly backups. Set both per system, then design the backups and failover to meet them.

## 144: How do you design for a full region outage?

Start with the RTO and RPO for the system. Keep a copy of the data in a second region with asynchronous or synchronous replication, based on the RPO. Keep the second region warm or ready to scale, and automate the DNS or traffic switch. Test the failover on a schedule, since an untested failover often fails when it is needed. Watch for dependencies in the primary region, such as a shared identity provider or a DNS zone.

## 145: How do you book a seat without selling it twice?

Use a conditional write on the seat record, such as "set status to held where status is available and held_by is empty". Only one request can win, and the others get a clear failure. Add an expiry on the hold, so a user who leaves does not block the seat forever. Confirm the hold after payment. Relying only on a read followed by a write is unsafe, because two requests can read "available" at the same time.

## 146: When is event sourcing a good design, and when is it not?

Event sourcing stores every change as an immutable event, and the current state is built from those events. It gives a full audit trail, makes it easy to rebuild read models and supports reprocessing. The costs are real. Queries need projections, schemas of old events must be kept forever, and the team must learn new patterns. It suits domains where history matters, such as finance or inventory. It is a poor fit for simple CRUD data where history does not matter.

## 147: How do you handle schema changes in events?

Events live much longer than requests, so old and new consumers both read them. Add fields as optional and never change the meaning of a field. Include a schema version in each event, and keep a registry such as Confluent Schema Registry with compatibility rules. Upgrade consumers before producers when a change is not backward compatible. Test each change against recorded events from the past.

## 148: What do you ask the interviewer at the end of a system design round?

Ask about the parts you did not cover, such as how the real traffic looks, which failure matters most to the business, or how the team deals with on-call and deployments. These questions show judgment and help you find the weak spots in your own design. Do not ask about trivia the interviewer cannot answer quickly. A short, focused question at the end makes a good final impression.

## 149: How do you explain trade-offs in a design answer?

For each major choice, say what you picked, the other option you considered, and why you chose this one for the stated requirements. Name what you give up, such as latency, cost or consistency, and how you would detect the problem if it showed up. Interviewers reward candidates who say "this is the trade-off, and here is when I would change it". Avoid claiming a choice is best in every case.

## 150: How would you diagnose a p99 latency jump at 3 a.m.?

Start with the scope. Check which endpoints, regions and customers are affected, and whether the jump began at a deploy, a traffic change or a dependency change. Look at the dashboards for the request path, then trace a slow request to find which hop adds the time. Check the usual suspects: connection pool exhaustion, a slow query after a data change, a cache hit ratio drop, retries that multiply load, or a noisy neighbor. Roll back the last change if it lines up with the start time, and write up the findings after the incident.
