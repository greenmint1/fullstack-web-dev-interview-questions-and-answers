# System Design with MongoDB Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 interview questions and answers on designing real systems with MongoDB: 50 easy, 50 moderate and 50 advanced. The focus is on architecture, data modeling for access patterns, scaling, failure handling and trade-offs rather than syntax. The answers target MongoDB 8.0 and later. Code examples use JavaScript and Node.js with the official `mongodb` driver (v6 API).

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is MongoDB and what kind of database is it?](#1-what-is-mongodb-and-what-kind-of-database-is-it)
- [2: How is data organized in MongoDB: databases, collections and documents?](#2-how-is-data-organized-in-mongodb-databases-collections-and-documents)
- [3: Does MongoDB require a fixed schema?](#3-does-mongodb-require-a-fixed-schema)
- [4: Why should you design a MongoDB schema around access patterns?](#4-why-should-you-design-a-mongodb-schema-around-access-patterns)
- [5: What is the difference between embedding and referencing?](#5-what-is-the-difference-between-embedding-and-referencing)
- [6: When should you embed a related document?](#6-when-should-you-embed-a-related-document)
- [7: When should you reference a related document instead?](#7-when-should-you-reference-a-related-document-instead)
- [8: What is the 16 MB document size limit and how does it shape design?](#8-what-is-the-16-mb-document-size-limit-and-how-does-it-shape-design)
- [9: What is a replica set and why do production deployments use one?](#9-what-is-a-replica-set-and-why-do-production-deployments-use-one)
- [10: What do primary, secondary and arbiter members do?](#10-what-do-primary-secondary-and-arbiter-members-do)
- [11: How does a replica set elect a new primary?](#11-how-does-a-replica-set-elect-a-new-primary)
- [12: What is a write concern and why is majority the default?](#12-what-is-a-write-concern-and-why-is-majority-the-default)
- [13: What is a read preference?](#13-what-is-a-read-preference)
- [14: What is a read concern and how does it differ from a read preference?](#14-what-is-a-read-concern-and-how-does-it-differ-from-a-read-preference)
- [15: What is a sharded cluster and what problem does it solve?](#15-what-is-a-sharded-cluster-and-what-problem-does-it-solve)
- [16: What is a shard key and why does it matter?](#16-what-is-a-shard-key-and-why-does-it-matter)
- [17: What roles do mongos and config servers play in a sharded cluster?](#17-what-roles-do-mongos-and-config-servers-play-in-a-sharded-cluster)
- [18: Why do indexes matter in MongoDB system design?](#18-why-do-indexes-matter-in-mongodb-system-design)
- [19: What is a compound index and why does field order matter?](#19-what-is-a-compound-index-and-why-does-field-order-matter)
- [20: What is the ESR rule for compound indexes?](#20-what-is-the-esr-rule-for-compound-indexes)
- [21: What is a multikey index?](#21-what-is-a-multikey-index)
- [22: What is a TTL index and when would you use one?](#22-what-is-a-ttl-index-and-when-would-you-use-one)
- [23: What is a partial index?](#23-what-is-a-partial-index)
- [24: When do you need a multi-document transaction?](#24-when-do-you-need-a-multi-document-transaction)
- [25: What is a change stream?](#25-what-is-a-change-stream)
- [26: What is a time series collection?](#26-what-is-a-time-series-collection)
- [27: What does MongoDB Atlas add over a self-managed deployment?](#27-what-does-mongodb-atlas-add-over-a-self-managed-deployment)
- [28: What is the aggregation pipeline and when do you use it?](#28-what-is-the-aggregation-pipeline-and-when-do-you-use-it)
- [29: What is the oplog?](#29-what-is-the-oplog)
- [30: What is a covered query?](#30-what-is-a-covered-query)
- [31: How should you add schema validation to a collection?](#31-how-should-you-add-schema-validation-to-a-collection)
- [32: Why add a schema version field to documents?](#32-why-add-a-schema-version-field-to-documents)
- [33: What is a unique index and how does it prevent duplicates?](#33-what-is-a-unique-index-and-how-does-it-prevent-duplicates)
- [34: How does skip-based pagination compare to range-based pagination?](#34-how-does-skip-based-pagination-compare-to-range-based-pagination)
- [35: What is a capped collection?](#35-what-is-a-capped-collection)
- [36: What does the explain method tell you?](#36-what-does-the-explain-method-tell-you)
- [37: What is the journal and how does MongoDB survive a crash?](#37-what-is-the-journal-and-how-does-mongodb-survive-a-crash)
- [38: What is connection pooling in the Node.js driver and how is it sized?](#38-what-is-connection-pooling-in-the-nodejs-driver-and-how-is-it-sized)
- [39: How are one to one, one to many and many to many relationships modeled?](#39-how-are-one-to-one-one-to-many-and-many-to-many-relationships-modeled)
- [40: What is GridFS and when should you use it?](#40-what-is-gridfs-and-when-should-you-use-it)
- [41: What is a MongoDB view?](#41-what-is-a-mongodb-view)
- [42: What is a delayed replica set member used for?](#42-what-is-a-delayed-replica-set-member-used-for)
- [43: What is a hidden replica set member?](#43-what-is-a-hidden-replica-set-member)
- [44: What does a MongoDB connection string contain?](#44-what-does-a-mongodb-connection-string-contain)
- [45: What do insertOne, updateOne and deleteOne return?](#45-what-do-insertone-updateone-and-deleteone-return)
- [46: What is an upsert?](#46-what-is-an-upsert)
- [47: What is ObjectId and why is it the default key?](#47-what-is-objectid-and-why-is-it-the-default-key)
- [48: What is a projection?](#48-what-is-a-projection)
- [49: Should you put a cache in front of MongoDB?](#49-should-you-put-a-cache-in-front-of-mongodb)
- [50: What is the difference between a replica set and a backup?](#50-what-is-the-difference-between-a-replica-set-and-a-backup)

### Moderate Questions (51-100)

- [51: What is an unbounded array and why is it a risk?](#51-what-is-an-unbounded-array-and-why-is-it-a-risk)
- [52: What is the bucket pattern?](#52-what-is-the-bucket-pattern)
- [53: What is the outlier pattern?](#53-what-is-the-outlier-pattern)
- [54: What is the computed pattern?](#54-what-is-the-computed-pattern)
- [55: What is the subset pattern?](#55-what-is-the-subset-pattern)
- [56: What is the extended reference pattern?](#56-what-is-the-extended-reference-pattern)
- [57: What is the approximation pattern?](#57-what-is-the-approximation-pattern)
- [58: What is the polymorphic pattern?](#58-what-is-the-polymorphic-pattern)
- [59: What is the attribute pattern?](#59-what-is-the-attribute-pattern)
- [60: How would you model a product catalog with varying attributes?](#60-how-would-you-model-a-product-catalog-with-varying-attributes)
- [61: How would you model chat messages and conversations?](#61-how-would-you-model-chat-messages-and-conversations)
- [62: How would you model IoT sensor telemetry?](#62-how-would-you-model-iot-sensor-telemetry)
- [63: When should you use a time series collection instead of bucketing by hand?](#63-when-should-you-use-a-time-series-collection-instead-of-bucketing-by-hand)
- [64: How do you evolve a schema without downtime?](#64-how-do-you-evolve-a-schema-without-downtime)
- [65: How do you design an index for a feed sorted by date with filters?](#65-how-do-you-design-an-index-for-a-feed-sorted-by-date-with-filters)
- [66: How do you find and fix a slow query?](#66-how-do-you-find-and-fix-a-slow-query)
- [67: What is the difference between COLLSCAN and IXSCAN?](#67-what-is-the-difference-between-collscan-and-ixscan)
- [68: How do partial indexes help status-filtered workloads?](#68-how-do-partial-indexes-help-status-filtered-workloads)
- [69: What is a wildcard index and what are its trade-offs?](#69-what-is-a-wildcard-index-and-what-are-its-trade-offs)
- [70: How do you avoid over-indexing?](#70-how-do-you-avoid-over-indexing)
- [71: When is a write concern of 1 with journaling acceptable?](#71-when-is-a-write-concern-of-1-with-journaling-acceptable)
- [72: When is secondaryPreferred read preference safe and what are the risks?](#72-when-is-secondarypreferred-read-preference-safe-and-what-are-the-risks)
- [73: How do you achieve read-your-own-writes with a replica set?](#73-how-do-you-achieve-read-your-own-writes-with-a-replica-set)
- [74: How do causally consistent sessions work?](#74-how-do-causally-consistent-sessions-work)
- [75: How do you run a multi-document transaction in Node.js with retries?](#75-how-do-you-run-a-multi-document-transaction-in-nodejs-with-retries)
- [76: How do you keep transactions cheap?](#76-how-do-you-keep-transactions-cheap)
- [77: How do you feed a search index or cache from change streams?](#77-how-do-you-feed-a-search-index-or-cache-from-change-streams)
- [78: How do you resume a change stream after a restart?](#78-how-do-you-resume-a-change-stream-after-a-restart)
- [79: How does the outbox pattern work with MongoDB?](#79-how-does-the-outbox-pattern-work-with-mongodb)
- [80: When is $lookup a good idea and when is it not?](#80-when-is-lookup-a-good-idea-and-when-is-it-not)
- [81: How do you paginate large collections with keyset pagination?](#81-how-do-you-paginate-large-collections-with-keyset-pagination)
- [82: How do you expire sessions or events with TTL indexes and what are the caveats?](#82-how-do-you-expire-sessions-or-events-with-ttl-indexes-and-what-are-the-caveats)
- [83: How do you write in bulk efficiently with bulkWrite?](#83-how-do-you-write-in-bulk-efficiently-with-bulkwrite)
- [84: How do you make writes idempotent?](#84-how-do-you-make-writes-idempotent)
- [85: What is Atlas Search and how does it differ from a plain query?](#85-what-is-atlas-search-and-how-does-it-differ-from-a-plain-query)
- [86: How do you use Atlas Vector Search in a retrieval system?](#86-how-do-you-use-atlas-vector-search-in-a-retrieval-system)
- [87: How do you decide between MongoDB and PostgreSQL for a new service?](#87-how-do-you-decide-between-mongodb-and-postgresql-for-a-new-service)
- [88: How should a Node.js service configure driver timeouts and retries?](#88-how-should-a-nodejs-service-configure-driver-timeouts-and-retries)
- [89: How do Mongoose schemas affect system design?](#89-how-do-mongoose-schemas-affect-system-design)
- [90: Which metrics and logs do you watch for a MongoDB deployment?](#90-which-metrics-and-logs-do-you-watch-for-a-mongodb-deployment)
- [91: How do you size the working set and RAM?](#91-how-do-you-size-the-working-set-and-ram)
- [92: How do you diagnose replication lag?](#92-how-do-you-diagnose-replication-lag)
- [93: How do you run a large delete or archive without hurting production?](#93-how-do-you-run-a-large-delete-or-archive-without-hurting-production)
- [94: Why are unanchored regex queries expensive?](#94-why-are-unanchored-regex-queries-expensive)
- [95: How do you model soft deletes without hurting indexes?](#95-how-do-you-model-soft-deletes-without-hurting-indexes)
- [96: How do you store money values?](#96-how-do-you-store-money-values)
- [97: How do you store timestamps and time zones?](#97-how-do-you-store-timestamps-and-time-zones)
- [98: How do you choose between ObjectId, UUID and custom IDs?](#98-how-do-you-choose-between-objectid-uuid-and-custom-ids)
- [99: How do you implement optimistic concurrency with a version field?](#99-how-do-you-implement-optimistic-concurrency-with-a-version-field)
- [100: How do you enforce uniqueness across a sharded collection?](#100-how-do-you-enforce-uniqueness-across-a-sharded-collection)

### Advanced Questions (101-150)

- [101: How do you choose a shard key for an ever-increasing value?](#101-how-do-you-choose-a-shard-key-for-an-ever-increasing-value)
- [102: What is hashed sharding and what does it cost?](#102-what-is-hashed-sharding-and-what-does-it-cost)
- [103: What is zone sharding and when do you use it?](#103-what-is-zone-sharding-and-when-do-you-use-it)
- [104: What is a scatter-gather query and how do you avoid it?](#104-what-is-a-scatter-gather-query-and-how-do-you-avoid-it)
- [105: How does the balancer move chunks and when should you pause it?](#105-how-does-the-balancer-move-chunks-and-when-should-you-pause-it)
- [106: What is a jumbo chunk and how do you fix it?](#106-what-is-a-jumbo-chunk-and-how-do-you-fix-it)
- [107: How does online resharding work and what are its limits?](#107-how-does-online-resharding-work-and-what-are-its-limits)
- [108: How do you handle a hot shard caused by a viral key?](#108-how-do-you-handle-a-hot-shard-caused-by-a-viral-key)
- [109: How does the WiredTiger cache work?](#109-how-does-the-wiredtiger-cache-work)
- [110: How do checkpoints and the journal work together during recovery?](#110-how-do-checkpoints-and-the-journal-work-together-during-recovery)
- [111: What happens during a primary failover and how do drivers react?](#111-what-happens-during-a-primary-failover-and-how-do-drivers-react)
- [112: What is a rollback and how do you avoid losing acknowledged writes?](#112-what-is-a-rollback-and-how-do-you-avoid-losing-acknowledged-writes)
- [113: How do majority read and write concerns guarantee durability?](#113-how-do-majority-read-and-write-concerns-guarantee-durability)
- [114: How do transaction read and write concerns interact with snapshots?](#114-how-do-transaction-read-and-write-concerns-interact-with-snapshots)
- [115: How do you design a multi-region replica set for failover?](#115-how-do-you-design-a-multi-region-replica-set-for-failover)
- [116: How do you size the oplog for a maintenance window?](#116-how-do-you-size-the-oplog-for-a-maintenance-window)
- [117: What is the impact of initial sync on a large cluster and how do you plan for it?](#117-what-is-the-impact-of-initial-sync-on-a-large-cluster-and-how-do-you-plan-for-it)
- [118: How does the query planner choose and cache plans?](#118-how-does-the-query-planner-choose-and-cache-plans)
- [119: What security layers protect a MongoDB deployment?](#119-what-security-layers-protect-a-mongodb-deployment)
- [120: How do client-side field level encryption and queryable encryption differ?](#120-how-do-client-side-field-level-encryption-and-queryable-encryption-differ)
- [121: How do you isolate tenants: database, collection or tenant key?](#121-how-do-you-isolate-tenants-database-collection-or-tenant-key)
- [122: How do you handle right-to-erasure with embedded data and backups?](#122-how-do-you-handle-right-to-erasure-with-embedded-data-and-backups)
- [123: How do backups and point-in-time recovery work?](#123-how-do-backups-and-point-in-time-recovery-work)
- [124: How does document growth cause performance issues?](#124-how-does-document-growth-cause-performance-issues)
- [125: How do you handle WriteConflict errors in transactions?](#125-how-do-you-handle-writeconflict-errors-in-transactions)
- [126: How do you design a reliable event pipeline with change streams and idempotent consumers?](#126-how-do-you-design-a-reliable-event-pipeline-with-change-streams-and-idempotent-consumers)
- [127: How would you design a chat application's storage at scale?](#127-how-would-you-design-a-chat-applications-storage-at-scale)
- [128: How would you design a product catalog search system?](#128-how-would-you-design-a-product-catalog-search-system)
- [129: How would you design an IoT ingestion platform with retention and downsampling?](#129-how-would-you-design-an-iot-ingestion-platform-with-retention-and-downsampling)
- [130: How would you design a real-time leaderboard on MongoDB?](#130-how-would-you-design-a-real-time-leaderboard-on-mongodb)
- [131: How would you build a rate limiter or counter on MongoDB?](#131-how-would-you-build-a-rate-limiter-or-counter-on-mongodb)
- [132: How would you build a job queue on MongoDB and what fails?](#132-how-would-you-build-a-job-queue-on-mongodb-and-what-fails)
- [133: How does a network partition affect a replica set and its write concern?](#133-how-does-a-network-partition-affect-a-replica-set-and-its-write-concern)
- [134: How do you prevent stale reads from a former primary?](#134-how-do-you-prevent-stale-reads-from-a-former-primary)
- [135: How would you migrate from a relational database to MongoDB with zero downtime?](#135-how-would-you-migrate-from-a-relational-database-to-mongodb-with-zero-downtime)
- [136: How do you migrate documents lazily on a sharded cluster?](#136-how-do-you-migrate-documents-lazily-on-a-sharded-cluster)
- [137: How does the Atlas cost model influence schema design?](#137-how-does-the-atlas-cost-model-influence-schema-design)
- [138: How do you isolate analytics workloads from transactional traffic?](#138-how-do-you-isolate-analytics-workloads-from-transactional-traffic)
- [139: How does the planner handle $or and index intersection?](#139-how-does-the-planner-handle-or-and-index-intersection)
- [140: How do you tune connection pools and avoid connection storms?](#140-how-do-you-tune-connection-pools-and-avoid-connection-storms)
- [141: When should files go to GridFS versus object storage?](#141-when-should-files-go-to-gridfs-versus-object-storage)
- [142: How do you keep MongoDB as the source of truth with derived stores?](#142-how-do-you-keep-mongodb-as-the-source-of-truth-with-derived-stores)
- [143: How would you troubleshoot a sudden latency spike after a deploy?](#143-how-would-you-troubleshoot-a-sudden-latency-spike-after-a-deploy)
- [144: How would you design a globally distributed write-heavy app?](#144-how-would-you-design-a-globally-distributed-write-heavy-app)
- [145: How do cross-shard transactions work and what do they cost?](#145-how-do-cross-shard-transactions-work-and-what-do-they-cost)
- [146: What is the aggregation memory limit and how do you handle big pipelines?](#146-what-is-the-aggregation-memory-limit-and-how-do-you-handle-big-pipelines)
- [147: How do you stop unbounded queries from hurting the cluster?](#147-how-do-you-stop-unbounded-queries-from-hurting-the-cluster)
- [148: How would you design an immutable audit log in MongoDB?](#148-how-would-you-design-an-immutable-audit-log-in-mongodb)
- [149: How would you design a multi-tenant analytics dashboard on MongoDB?](#149-how-would-you-design-a-multi-tenant-analytics-dashboard-on-mongodb)
- [150: How would you design an activity feed with fan-out on write versus fan-out on read?](#150-how-would-you-design-an-activity-feed-with-fan-out-on-write-versus-fan-out-on-read)

---

# Easy Questions (1-50)

## 1: What is MongoDB and what kind of database is it?

MongoDB is a document database. It stores BSON documents (a binary form of JSON with extra types such as dates, ObjectIds and Decimal128) grouped into collections. From a system design view, it is usually chosen when the data is naturally hierarchical, the schema changes often, or the application reads whole aggregates at once. It scales out through replica sets for availability and sharding for capacity, and it supports multi-document ACID transactions when you need them.

## 2: How is data organized in MongoDB: databases, collections and documents?

A deployment holds databases, a database holds collections, and a collection holds documents. A document is a set of field and value pairs, and it can nest objects and arrays. Each document has an `_id` field that is unique within its collection. The mapping to relational concepts is rough: a collection is similar to a table, but a single document can hold data that would otherwise be spread over several joined tables.

## 3: Does MongoDB require a fixed schema?

No. The database does not enforce a schema by default, so documents in one collection can have different fields. In practice most teams want some structure, so they add JSON Schema validation on the collection and keep a version field in documents. Flexible schema helps during early product work, but it moves the responsibility for consistency from the database into the application and into migrations.

## 4: Why should you design a MongoDB schema around access patterns?

Because the cost of a query depends on how the data is laid out on disk and which indexes exist. A design that matches the reads means most requests fetch one document or one index range. The usual approach is to list the main queries and their frequency, the fields they filter and sort on, and the write rate for each entity, and then shape documents and indexes to serve those queries. Designing from entities first, as in a normalized relational model, often leads to many round trips or `$lookup` stages in hot paths.

## 5: What is the difference between embedding and referencing?

Embedding stores related data inside the parent document as a nested object or array, so one read returns everything. Referencing stores the related document in its own collection and keeps only its `_id` (or a copy of a few fields) in the parent. Embedding gives fast reads and atomic single-document updates. Referencing avoids duplication, lets the child grow without limit, and lets the child be queried on its own. The choice is a trade-off between read cost, write atomicity, duplication and document growth.

## 6: When should you embed a related document?

Embed when the child data is almost always read with the parent, when the child belongs to exactly one parent, when the number of children is bounded and small, and when the child changes together with the parent. Typical examples are a customer's shipping addresses, the line items of an order, or the settings of a device. Embedding also lets you update the parent and its children in one atomic single-document write, which removes the need for a transaction in many cases.

## 7: When should you reference a related document instead?

Reference when the child can grow without bound, when it is shared by many parents, when it is queried independently, or when it changes at a very different rate from the parent. For example, the messages in a chat room or the comments on a popular post should live in their own collection. A reference may also be the right choice when the parent is updated very often and the child is large, because rewriting a big parent document on each change is expensive.

## 8: What is the 16 MB document size limit and how does it shape design?

Each BSON document can be at most 16 MB. The limit is a hard failure: an insert or update that would exceed it returns an error. It matters most for embedding decisions, because an array that grows with each event will eventually hit the limit. Design for it by bounding arrays, moving history into a separate collection, or using the bucket pattern. Large binary files should go to GridFS or object storage rather than into documents.

## 9: What is a replica set and why do production deployments use one?

A replica set is a group of `mongod` processes that hold the same data. One member is the primary and accepts writes, and the others are secondaries that copy its oplog. If the primary fails, the remaining voting members elect a new primary, so the application can continue after an outage. Replica sets also provide the base for change streams and for transactions, and they let reads be served from secondaries. A replica set is not a backup, because a bad delete is copied to every member.

## 10: What do primary, secondary and arbiter members do?

The primary accepts all writes and serves reads by default. Secondaries replicate the primary's oplog and can serve reads when the read preference allows it. An arbiter holds no data and only votes in elections, which can make an even number of data-bearing members safe. Arbiters are rarely a good choice in new designs because they give no extra copy of the data, and a three-member replica set with three data-bearing members is usually simpler and safer.

## 11: How does a replica set elect a new primary?

When a secondary cannot reach the primary for longer than the election timeout (electionTimeoutMillis), it calls an election. Voting members vote for a candidate whose oplog is at least as up to date as their own, and a candidate needs a majority of the votes. Priority settings can make some members more likely to become primary. The election usually takes a few seconds, and during that window writes fail or wait, so the application needs retryable writes or a retry layer.

## 12: What is a write concern and why is majority the default?

A write concern tells the server how many members must acknowledge a write before it returns success. The w option sets the count, and w: "majority" requires a majority of voting members. Since MongoDB 5.0 the default write concern for most deployments is majority, which makes an acknowledged write survive a primary failover. Lower values such as w: 1 are faster but can lose the write if the primary fails before replication. The write concern is a durability choice, and it should be set per operation when the data is critical.

## 13: What is a read preference?

A read preference tells the driver which members may serve a read. The modes are primary, primaryPreferred, secondary, secondaryPreferred and nearest. The default is primary, which gives the freshest reads. Secondary modes spread read load and can lower latency for reads in other regions, but the data may be behind the primary. Read preference is a routing choice, and it is separate from read concern, which controls the consistency guarantee of the data that is returned.

## 14: What is a read concern and how does it differ from a read preference?

A read concern sets the consistency level of the data a read returns. The levels include local (the default for reads), available, majority (data acknowledged by a majority, so it will not roll back), linearizable and snapshot (used in transactions). Read preference answers "which member serves the read", and read concern answers "which data is allowed to be returned". A secondary read with readConcern majority gives durable data, but it may still be a little older than the primary.

## 15: What is a sharded cluster and what problem does it solve?

A sharded cluster splits a collection across several replica sets, called shards, so that the data and the write load are spread out. Sharding is the way to scale writes and storage beyond one replica set. Each shard holds a subset of the data, and the cluster routes queries to the right shards. Sharding adds operational complexity and makes some queries and transactions more expensive, so teams usually shard only after vertical scaling and index tuning are no longer enough.

## 16: What is a shard key and why does it matter?

The shard key is the field or set of fields that decides which shard holds each document. MongoDB divides the key space into chunks and moves chunks between shards. A good key spreads writes evenly across shards, and it lets common queries include the key so they go to one shard instead of all of them. A poor key, such as an ever-increasing timestamp, sends all new writes to one shard. The key is hard to change later, so it should be chosen with the access patterns in mind.

## 17: What roles do mongos and config servers play in a sharded cluster?

The mongos is a query router. Applications connect to mongos, and it sends each operation to the right shards using metadata it caches. Config servers store the cluster metadata, including which chunks live on which shard, and they run as a replica set. Losing the config servers stops metadata changes and routing updates, so they need the same care as any other replica set. Applications do not talk to shards or config servers directly.

## 18: Why do indexes matter in MongoDB system design?

Without an index, a query has to scan every document in the collection, and the cost grows with the data size. An index lets the query engine go straight to the matching range. Indexes are part of the design, not an afterthought, because each query pattern needs an index that supports its filter and sort. Every index also costs memory, disk space and extra work on each write, so the index set has to be planned for both reads and writes.

## 19: What is a compound index and why does field order matter?

A compound index covers several fields, for example { customerId: 1, createdAt: -1 }. The index is sorted by the first field, then by the second within each value of the first. A query can use the index for a prefix of its fields, so { customerId: 1 } queries can use it, but a query that filters only on createdAt cannot use it efficiently. Field order should follow how the queries filter and sort, which is why equality fields usually come first.

## 20: What is the ESR rule for compound indexes?

ESR stands for Equality, Sort, Range. When you build a compound index for a query, place the fields used for equality matches first, the sort fields next, and the range fields last. This order lets the engine read the matching documents in sorted order without an in-memory sort, and it narrows the scan with the range condition. The rule is a starting point, and it should be checked with explain, but it fits many common feed and list queries.

## 21: What is a multikey index?

A multikey index is created automatically when an indexed field holds an array. MongoDB adds an index entry for each element of the array, so a query for one element can use the index. Multikey indexes help with tags and similar lists, but each document can produce many index entries, and a compound multikey index can have at most one array field. Large arrays make these indexes large, so they fit best with bounded arrays.

## 22: What is a TTL index and when would you use one?

A TTL index is a single-field index on a date field with an expireAfterSeconds option. A background process deletes documents once the date is older than the given age. It suits sessions, one-time codes, cache entries and logs that should expire on their own. TTL deletion is not exact, because the background job runs about once a minute, so it should not be used for rules that need strict deletion times.

## 23: What is a partial index?

A partial index only contains the documents that match a filter expression set with partialFilterExpression. It is smaller than a full index and cheaper to maintain. It is useful when a query always filters on a rare state, such as status "pending", or when only a subset of documents needs fast access. A query can use the partial index only when its filter implies the index filter, so the query and the index filter must match closely.

## 24: When do you need a multi-document transaction?

Use a transaction when a change must touch several documents or collections and must be all-or-nothing, such as moving funds between two accounts or creating an order and decrementing stock. If the change fits in one document, a single-document update is already atomic and is cheaper. Transactions need a replica set or sharded cluster, and they have a time limit (60 seconds by default), so they are meant for short units of work rather than long batch jobs.

## 25: What is a change stream?

A change stream is an API that opens a cursor on a collection, database or deployment and delivers every insert, update, replace and delete as an event. It is built on the oplog, so it needs a replica set or sharded cluster. Change streams let services react to data changes without polling, for example to update a search index, refresh a cache or publish events to a message bus. The stream can be resumed from a resume token after a restart.

## 26: What is a time series collection?

A time series collection is a special collection type for measurements that arrive in time order, such as sensor readings or metrics. You declare a timeField, and optionally a metaField that identifies the source and a granularity hint. MongoDB stores the points in internal buckets and compresses them, which saves space and speeds up range scans over time. It supports only inserts and deletes of whole data points, so it fits append-heavy data rather than records that change often.

## 27: What does MongoDB Atlas add over a self-managed deployment?

Atlas is the managed service from MongoDB. It runs replica sets and sharded clusters across major clouds, handles upgrades, patching, backups and point-in-time restore, and provides monitoring and alerts. It also adds managed features such as Atlas Search (full-text search built on Lucene), Atlas Vector Search, Atlas Data Federation and Atlas Stream Processing. The trade-off is cost and some control over the infrastructure, in exchange for less operational work.

## 28: What is the aggregation pipeline and when do you use it?

The aggregation pipeline is a sequence of stages, such as $match, $group, $project, $sort, $lookup and $unwind, where each stage transforms the documents from the previous one. It runs on the server, so it can filter and reduce data before it reaches the application. Use it for reports, joins across collections, reshaping documents and computing summaries. A $match stage at the start of the pipeline lets the engine use indexes, so put filters early.

## 29: What is the oplog?

The oplog is a capped collection named oplog.rs in the local database. The primary writes an entry for each change, and secondaries replay those entries to stay in sync. Change streams also read from the oplog. Its size sets how far a secondary can fall behind and still catch up without a full resync, which is called the oplog window. The size is set when the replica set is created and can be changed later with a command.

## 30: What is a covered query?

A covered query is one where the index contains every field the query filters on and returns, so MongoDB answers it from the index alone without reading the documents. The explain output shows this as an index scan with no document fetch (totalDocsExamined is 0). Covered queries reduce disk reads and are very fast. To get one, include only the needed fields in the projection and exclude _id, which is in every document and is not part of the index unless you add it.

## 31: How should you add schema validation to a collection?

Use a validator with the $jsonSchema operator when you create the collection or modify it with collMod. The validator checks required fields, types, enums and ranges on insert and update. Validation runs on the server, so it protects all writers, including scripts and other services. Use validationAction "error" to reject invalid documents, or "warn" while you roll out a stricter rule. Validation does not replace good application code, but it stops bad data from entering the database.

```javascript
const { MongoClient } = require("mongodb");

const client = new MongoClient(process.env.MONGODB_URI);
const db = client.db("shop");

await db.createCollection("orders", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["customerId", "status", "createdAt"],
      properties: {
        status: { enum: ["pending", "paid", "shipped"] },
        createdAt: { bsonType: "date" },
      },
    },
  },
  validationAction: "error",
});
```

## 32: Why add a schema version field to documents?

A schemaVersion field records which shape a document was written with. When the shape changes, old and new documents can exist in the same collection, and the application can read both by checking the version. This makes gradual migration possible: the code handles every version it may find, documents are upgraded as they are touched, and a background job finishes the rest. Without a version field, you have no reliable way to tell old documents from new ones.

## 33: What is a unique index and how does it prevent duplicates?

A unique index rejects an insert or update that would give two documents the same value for the indexed field (or combination of fields). The check happens inside the storage engine, so it is safe under concurrent writes, unlike a check-then-insert in application code. Use it for natural keys such as an email address or a slug. The write fails with error code 11000, which the application should handle as a conflict rather than a crash.

## 34: How does skip-based pagination compare to range-based pagination?

Skip-based pagination uses skip(n) and limit(k). It is simple, but the server still walks past the first n documents, so the cost grows with each page, and results can shift when rows are inserted. Range-based (keyset) pagination remembers the sort value of the last item and asks for items after it, so each page costs about the same and the cursor stays stable. Use keyset pagination for feeds and any large or fast-changing collection.

## 35: What is a capped collection?

A capped collection has a fixed maximum size, and when it is full the oldest documents are overwritten automatically. Documents keep their insertion order, and inserts are fast. It fits small log buffers or recent-event windows. Capped collections do not support deletes of single documents or updates that grow a document, and they cannot be sharded. Most new designs use a TTL index or a time series collection instead.

## 36: What does the explain method tell you?

The explain method shows how the query planner ran a query. With the executionStats verbosity it reports the winning plan, the stages it used (for example IXSCAN or COLLSCAN), the number of keys and documents examined, and the number of documents returned. A large gap between documents examined and documents returned means the index is not selective enough. Explain is the main tool for checking that a query uses the index you designed.

```javascript
const plan = await db
  .collection("orders")
  .find({ customerId, status: "paid" })
  .sort({ createdAt: -1 })
  .explain("executionStats");

console.log(
  plan.executionStats.totalDocsExamined,
  plan.executionStats.nReturned,
);
```

## 37: What is the journal and how does MongoDB survive a crash?

The journal is a write-ahead log. Before a write is applied to the data files, its change is recorded in the journal, which is flushed to disk on a short interval (100 milliseconds by default) or when a write asks for j: true. After a crash, the server replays the journal from the last checkpoint to restore the data. Journaling is on by default with the WiredTiger storage engine. A write acknowledged with j: true has been flushed to the journal on the primary.

## 38: What is connection pooling in the Node.js driver and how is it sized?

The driver keeps a pool of TCP connections to each server and reuses them, so each operation does not pay the cost of a new connection. The maxPoolSize option sets the upper limit per server (100 by default), and minPoolSize keeps a few connections warm. Create one MongoClient per process and share it, because creating clients per request creates many pools. Size the pool so that the total connections across all app instances stay below what the server can handle.

## 39: How are one to one, one to many and many to many relationships modeled?

A one to one relationship is usually embedded in the parent, unless the child is large or accessed separately. A one to many relationship is embedded when the many side is small and bounded, and referenced when it can grow, with the reference stored on the many side so the parent does not grow. A many to many relationship is usually two arrays of references on each side, or a separate join collection that stores pairs, which keeps each document small and lets you index both directions.

## 40: What is GridFS and when should you use it?

GridFS is a convention for storing files larger than 16 MB by splitting them into chunks in two collections, fs.files and fs.chunks. It gives you upload and download streams in the driver and keeps the files in the same database as the rest of the data. Use it for moderate-sized files that must stay consistent with metadata. For large media, many teams prefer object storage such as S3 with a document that holds the object key, because object storage is cheaper and built for serving files.

## 41: What is a MongoDB view?

A view is a read-only collection defined by an aggregation pipeline. Queries against the view run the pipeline on the source collection each time, so the view always shows current data. Views hide internal fields, rename fields or join collections for a reporting consumer. They do not store data and they cannot be written to. For expensive reports that must be precomputed, use an on-demand materialized view built with $merge instead.

## 42: What is a delayed replica set member used for?

A delayed member applies oplog entries a fixed number of seconds behind the primary, set with slaveDelay (newer versions use secondaryDelaySecs). It cannot become primary, and its priority is set to 0. If someone runs a destructive command on the primary, the delayed member still has the data from before the command, which gives a recovery window. It is a simple safety net, but it is not a replacement for proper backups.

## 43: What is a hidden replica set member?

A hidden member is a secondary that is invisible to the driver's read preference routing, so applications never read from it. It has priority 0 so it cannot become primary. Teams use hidden members for analytics queries, reporting jobs or backups, so that heavy work does not slow down the members that serve the application. Hidden members still replicate all data, so they are a full copy that can be used for recovery checks and analysis.

## 44: What does a MongoDB connection string contain?

A connection string has the form mongodb+srv://user:password@cluster.example.net/dbname?options. The mongodb+srv scheme reads the host list and options from DNS SRV and TXT records, so the hosts can change without redeploying the app. The standard mongodb:// scheme lists the hosts explicitly. Options set the replica set name, read preference, write concern, retry behavior and TLS. Credentials should come from a secret store, not the code.

## 45: What do insertOne, updateOne and deleteOne return?

The driver returns a result object with counts rather than the document. insertOne returns acknowledged and insertedId. updateOne returns matchedCount, modifiedCount and upsertedId, so the caller can tell whether a document matched but did not change. deleteOne returns deletedCount. Checking these counts is important, because a write that matches nothing still succeeds, and a silent no-op is a common source of bugs in background jobs.

## 46: What is an upsert?

An upsert updates the matching document, or inserts a new one if no document matches, in a single operation. You enable it with the upsert option on updateOne or findOneAndUpdate. Upserts are useful for counters and "create if missing" logic. Under concurrency two upserts with the same filter can both try to insert, so a unique index on the filter fields is needed to make the second one fail instead of creating a duplicate.

## 47: What is ObjectId and why is it the default key?

An ObjectId is a 12-byte value. It holds a 4-byte timestamp, a random value per process and a counter, so IDs created by many clients are unique without coordination and sort roughly by creation time. The driver generates one for _id when the document is inserted without it. Because the values are roughly increasing, ObjectId as a shard key has the hot-spot issue discussed later, so the choice of key needs thought in sharded designs.

## 48: What is a projection?

A projection chooses which fields a query returns. Including only the needed fields reduces network transfer and memory use, and it can make a query covered when the index contains those fields. For example, find({ status: "paid" }, { projection: { total: 1, customerId: 1 } }) returns two fields plus _id. Projections also protect sensitive fields, because excluded fields never leave the database.

## 49: Should you put a cache in front of MongoDB?

Only when the data is read far more often than it changes, the latency of MongoDB reads is a real problem, and the application can tolerate stale values. A cache such as Redis adds another system to run, and it brings cache invalidation work. First try indexes, projections and read replicas. For hot, mostly static data, a cache can cut load a lot, but its keys and expiry must be designed alongside the MongoDB write path, or stale data will be served.

## 50: What is the difference between a replica set and a backup?

A replica set gives high availability: if one member fails, another takes over. It does not protect against logical errors, because a bad update or a dropped collection is replicated to every member within seconds. A backup is a copy of the data at a point in time that you can restore after a mistake, an attack or data corruption. Production systems need both, plus a tested restore process and a retention policy.

# Moderate Questions (51-100)

## 51: What is an unbounded array and why is it a risk?

An unbounded array is an array inside a document that keeps growing, such as all comments on a post or all events for a user. It causes three problems: the document approaches the 16 MB limit, every update rewrites a large document, and any index on the array becomes large with many entries. The fix is to bound the array, move the growing part to its own collection, or use the bucket or subset pattern. Always ask how large the array can get in a year, not only today.

## 52: What is the bucket pattern?

The bucket pattern groups many small records into one document, for example one document per sensor per hour that holds an array of readings. Reads fetch a few buckets instead of thousands of documents, and the index holds far fewer entries. Writes are usually upserts with $push into the current bucket, and a bucket is closed when it reaches a size or time limit. Choose the bucket size so that a bucket stays well under the 16 MB limit and so that a typical query touches only a few buckets.

```javascript
// One bucket per sensor per hour, with a deterministic _id.
const bucketId = `${sensorId}:${hourStart.toISOString()}`;

await db.collection("readings").updateOne(
  { _id: bucketId },
  {
    $push: { values: { ts: new Date(), value } },
    $inc: { count: 1 },
    $setOnInsert: { sensorId, hour: hourStart },
  },
  { upsert: true },
);
```

The deterministic _id makes the upsert create one bucket per hour, even when several writers race. Buckets that could grow too large need a cap, such as a bucket number in the _id, which the application increments when count reaches the limit.

## 53: What is the outlier pattern?

The outlier pattern handles the rare documents that break the normal shape of the data. Most users have a few followers, but a celebrity has millions. Instead of designing every document for the worst case, store a flag such as hasOverflow on the normal document, and move the extra data to overflow documents or a separate collection. The common path stays small and fast, and only the rare path pays the extra cost. The pattern protects the design from a few documents that would otherwise cause large array growth.

## 54: What is the computed pattern?

The computed pattern stores a result that would be expensive to calculate on every read, such as a total, an average or a count. The value is updated on each write, usually with $inc or $set in the same update as the change it describes. This makes reads cheap at the cost of write work and the risk of drift. To catch drift, run a periodic job that recomputes the value from the source data and reports differences.

## 55: What is the subset pattern?

The subset pattern keeps only the most frequently used part of a large related set inside the parent document. For example, a product document can hold the five most recent reviews, while all reviews live in a reviews collection. The embedded subset serves the common page view in one read, and the full set is loaded only when a user asks for more. The subset must be kept up to date when new items arrive, and it is often combined with a cap on its size.

## 56: What is the extended reference pattern?

The extended reference pattern copies a few frequently read fields from the referenced document into the parent. An order can store the customer's name and country next to the customer id. Reads then show the order without a join, and only the copied fields need to be kept in sync. Keep the list of copied fields short and choose fields that change rarely, because each copy is a duplicate that must be updated or accepted as stale.

## 57: What is the approximation pattern?

The approximation pattern stores an estimate instead of an exact value when exact precision is not needed. A view counter can be updated in batches, or a page count can be rounded. It reduces write load on hot documents because many increments are merged into one update. Use it only where users accept a small error, such as a display count. Financial balances and inventory counts need exact values and should not use this pattern.

## 58: What is the polymorphic pattern?

The polymorphic pattern stores documents of different types in one collection, with a type field that tells them apart. A content collection may hold articles, videos and polls that share common fields such as title and author and differ in others. One query can list all content, and one index can serve a shared filter. The trade-off is that fields for different types are sparse, and validation must allow each type's fields, so a discriminator field and a per-type validator are usually added.

## 59: What is the attribute pattern?

The attribute pattern turns many optional fields into an array of key and value pairs, such as attributes: [{ k: "color", v: "red" }]. A single multikey index on attributes.k and attributes.v can then serve queries on any attribute. This is useful for products with hundreds of possible attributes, where indexing every field would be too large. The cost is that queries must match on both key and value in the same array element using $elemMatch, and the values need a consistent type.

## 60: How would you model a product catalog with varying attributes?

Start with the queries. Shoppers filter by category, price and a few attributes, and product pages show all attributes for one item. Store the common fields (name, price, category, status) as regular fields with indexes. Store variable attributes with the attribute pattern, or with a polymorphic subtype per category if the sets differ a lot. Use a subset of reviews and an extended reference to the brand. Keep prices in a separate collection only if prices change far more often than product details.

## 61: How would you model chat messages and conversations?

Store conversations in one collection with the participant ids, the last message time and a small summary of the last message. Store messages in their own collection, keyed by conversation id and time, so a query for the latest 50 messages in a conversation uses one index range. Do not embed messages in the conversation, because a busy conversation would grow without limit. Add a read marker per participant to track unread counts, and shard messages by conversation id so that one conversation stays on one shard.

## 62: How would you model IoT sensor telemetry?

Each device sends readings every few seconds, so the write rate is high and the data is append-only. Store raw readings in a time series collection with the device id as metaField and the timestamp as timeField. Use a short retention window on raw data with a TTL-style rule, and keep downsampled hourly summaries in a separate collection built with an aggregation on a schedule. Queries for dashboards read the summaries, and queries for detail read the raw data for a short window.

## 63: When should you use a time series collection instead of bucketing by hand?

Use a time series collection when the data is time-stamped, mostly inserted in time order and rarely updated, and when the main queries are ranges over time for a source. The server handles bucketing, compression and index layout, so the application code is simpler. Bucketing by hand gives more control over the document shape and works with updates, but it needs custom code and more testing. For new append-heavy metrics, the built-in collection type is the default choice.

## 64: How do you evolve a schema without downtime?

Use expand and contract. First deploy code that can read both the old and new shapes, and write the new shape. Then backfill old documents in batches, either with a background job or lazily when a document is read and then rewritten. Once no document has the old shape, which you can confirm with a count query, remove the old read path in a later deploy. Track progress with the schemaVersion field so that you know when the backfill is complete.

## 65: How do you design an index for a feed sorted by date with filters?

Take a query such as "posts by followed users with status published, newest first". Apply the ESR rule: equality fields first (status), then the sort field (createdAt descending), then any range field. For a query that filters on an author list, the index could be { status: 1, authorId: 1, createdAt: -1 }, but the best order depends on selectivity, so test it with explain on realistic data. Limit the page size and use keyset pagination on createdAt and _id to keep reads consistent.

## 66: How do you find and fix a slow query?

Start with the profiler or the slow query log to find the query and its execution time. Run explain with executionStats to see the stage tree and the ratio of documents examined to returned. If the query scans, add or reorder an index that matches the filter and sort. If it fetches many documents, use a projection or a covered index. If the cost comes from a $lookup or a large sort, reshape the pipeline or precompute the result. Measure again after each change, because index changes affect writes too.

## 67: What is the difference between COLLSCAN and IXSCAN?

A COLLSCAN stage reads every document in the collection, and an IXSCAN stage reads entries from an index in index order. A FETCH stage then reads the documents that the index points to. COLLSCAN is acceptable on small collections and in rare admin tasks, but on large collections it means the query has no usable index. Seeing COLLSCAN in the plan for a hot query is almost always a sign that an index is missing or that the filter does not match the index.

## 68: How do partial indexes help status-filtered workloads?

Many workloads query a small, changing subset of documents, such as jobs with status "queued". A partial index on that subset stays small, so it fits in memory and is cheap to update. Documents that leave the subset are removed from the index automatically. The query must include the same condition, so a query with status: "queued" can use the partial index while a query for all statuses cannot. This pattern works well for work queues and inboxes.

## 69: What is a wildcard index and what are its trade-offs?

A wildcard index, created with a key such as "$**" or "attributes.$**", indexes every field that matches the pattern, including fields that are not known in advance. It helps with flexible or user-defined documents where the query fields change. The trade-offs are a larger index, extra write cost for every indexed field, and a planner that may choose it less predictably than a designed compound index. Use it for exploration or for a bounded subtree, not as a general replacement for designed indexes.

## 70: How do you avoid over-indexing?

Every index adds write cost, memory use and storage. Start with the list of real queries and index only what they need. Combine indexes with compound keys where a prefix can serve several queries. Check index usage with the $indexStats aggregation stage, and drop indexes that no query uses over a long period. Review the index set when query patterns change, and avoid adding an index just to try a query, because it is cheap to add and easy to forget.

## 71: When is a write concern of 1 with journaling acceptable?

It is acceptable for data that can be recreated or where a small loss is tolerable, such as a cache warm-up, metrics or non-critical logs. The write returns once the primary has journaled it, so it is faster than majority, but if the primary fails before replication the write is lost. Use majority for orders, payments, account changes and anything that a user has been told is saved. The right choice is made per operation, not as one global setting.

## 72: When is secondaryPreferred read preference safe and what are the risks?

It is safe for reads that can tolerate some lag, such as product listings, dashboards or search results shown to a browser. It spreads load across members and can keep reads running when the primary is busy. The risks are that a read can return data older than the latest write, that the user may not see their own change right away, and that a secondary can be far behind during a problem. Use the primary for reads that decide a business action, such as checking a balance before a payment.

## 73: How do you achieve read-your-own-writes with a replica set?

The simplest option is to read the user's own data from the primary right after they write it. Another option is a causally consistent session, where the secondary read waits until it has applied the session's last write (see the next question). Each approach trades latency for correctness. Many apps read from the primary for the user's own profile and from secondaries for public lists.

## 74: How do causally consistent sessions work?

A causally consistent session passes an operation time, a cluster time marker, with each operation in the session. When you read from a secondary within that session, the server waits until the secondary has applied writes up to the time of the last operation in the session. This gives read-your-writes and monotonic reads for one client, without forcing every read to the primary. Start one with client.startSession({ causalConsistency: true }) and pass the session to each call.

```javascript
const session = client.startSession({ causalConsistency: true });
try {
  await db
    .collection("profiles")
    .updateOne({ _id: userId }, { $set: { displayName } }, { session });
  const profile = await db
    .collection("profiles")
    .findOne({ _id: userId }, { session, readPreference: "secondary" });
  console.log(profile.displayName);
} finally {
  await session.endSession();
}
```

## 75: How do you run a multi-document transaction in Node.js with retries?

Use session.withTransaction with a callback that performs all reads and writes with that session. The driver retries the callback on transient errors, such as a write conflict or a primary step-down, so the callback must be safe to run more than once. Do not call external services with side effects inside it. Keep the transaction short, and set read and write concerns that match the business need, usually readConcern "snapshot" and writeConcern "majority".

```javascript
const session = client.startSession();
try {
  await session.withTransaction(
    async () => {
      const accounts = db.collection("accounts");
      await accounts.updateOne(
        { _id: fromId },
        { $inc: { balance: -amount } },
        { session },
      );
      await accounts.updateOne(
        { _id: toId },
        { $inc: { balance: amount } },
        { session },
      );
    },
    { writeConcern: { w: "majority" }, readConcern: { level: "snapshot" } },
  );
} finally {
  await session.endSession();
}
```

## 76: How do you keep transactions cheap?

Transactions hold locks and keep snapshots of data, so long or wide transactions slow down other writes. Keep the number of documents small, avoid reads of large collections inside the transaction, and do the slow work (calls to other services, file processing) before or after it. Use single-document atomic updates where possible, since they need no transaction. Watch the transaction metrics in monitoring, and tune the lifetime limit only as a last resort, because a long transaction usually hides a design problem.

## 77: How do you feed a search index or cache from change streams?

Open a change stream on the collection with a pipeline that filters the event types and fields you need, then process each event and update the target store. Use the full document option or post-images to get the new state, so consumers do not need a second read. Batch the updates to the search index for throughput, and ignore events that do not change the indexed fields. Handle the case where a document was deleted between the event and the update.

## 78: How do you resume a change stream after a restart?

Each event carries a resume token in its _id field. Store the token in durable storage after each event is processed, not before, so a crash replays the last event rather than skipping it. When the process restarts, open the stream with the saved token using the resumeAfter or startAfter option. If the token is older than the oplog window, the resume fails, so monitor the consumer lag and plan a full resync as a fallback.

```javascript
const stream = collection.watch([], { fullDocument: "updateLookup" });

for await (const event of stream) {
  await handle(event);
  await saveResumeToken(event._id);
}
```

## 79: How does the outbox pattern work with MongoDB?

In the outbox pattern, the service writes the business change and an event document to an outbox collection in the same transaction, or in one single-document write when the event is embedded. A separate relay reads the outbox, through a change stream or polling, publishes each event to a message broker, and marks it as sent. This avoids the gap where the database write succeeds but the event is lost, or the reverse. Consumers must still handle duplicates, because the relay may send an event twice after a crash.

## 80: When is $lookup a good idea and when is it not?

$lookup joins documents from another collection inside an aggregation. It is good for reports, back-office queries and cases where the joined collection is indexed and the number of input documents is small. It is a poor choice for hot paths that join large sets, because each input document triggers an index lookup on the other collection. If a join is on every page load, use embedding, the extended reference pattern or a precomputed view instead.

## 81: How do you paginate large collections with keyset pagination?

Sort by a unique, indexed key pair such as createdAt and _id, and remember the values of the last returned item. The next page filters for items after that pair, using $or to handle ties, and limits the result. Each page uses an index range, so the cost stays flat as the user goes deeper. Encode the cursor as an opaque string to the client, and validate it on the server. Keyset pagination does not support jumping to an arbitrary page number, which is usually acceptable for feeds.

```javascript
async function nextPage(cursor, limit = 20) {
  const filter = cursor
    ? {
        $or: [
          { createdAt: { $lt: cursor.createdAt } },
          { createdAt: cursor.createdAt, _id: { $lt: cursor._id } },
        ],
      }
    : {};
  return db
    .collection("posts")
    .find(filter)
    .sort({ createdAt: -1, _id: -1 })
    .limit(limit)
    .toArray();
}
```

## 82: How do you expire sessions or events with TTL indexes and what are the caveats?

Create a TTL index on a date field, such as expiresAt, with expireAfterSeconds set to 0 so that each document expires at the time stored in its own field. The background job deletes expired documents about once a minute, so deletion is eventually consistent. Queries can still return expired documents until the job runs, so check the expiry in the application when it matters. On a sharded cluster the TTL deletes run on each shard, so the index must exist on every shard.

## 83: How do you write in bulk efficiently with bulkWrite?

bulkWrite sends many insert, update, replace and delete operations in one round trip. Set ordered to false when the operations are independent, which lets the server process them in any order and continue after an error. Batch sizes of a few hundred to a few thousand operations usually work well, and the write concern applies to the whole batch. Check the result for errors, because an unordered batch can partly succeed. Bulk writes are not a transaction, so they are not all-or-nothing.

```javascript
const result = await db.collection("prices").bulkWrite(
  updates.map((u) => ({
    updateOne: {
      filter: { sku: u.sku },
      update: { $set: { price: u.price } },
    },
  })),
  { ordered: false },
);
console.log(result.modifiedCount);
```

## 84: How do you make writes idempotent?

A write is idempotent when running it twice gives the same final state. Use a unique key from the client, such as a request id or an event id, and store it with the result under a unique index. A second attempt with the same key hits a duplicate key error, and the application returns the stored result. For counters, store the event id in the same document as the increment, and use a conditional update so that each event is applied once. Retries from the driver, such as retryable writes, depend on this rule too.

## 85: What is Atlas Search and how does it differ from a plain query?

Atlas Search is a full-text search engine built on Apache Lucene and run as a $search stage in an aggregation. It supports relevance scoring, fuzzy matching, autocomplete, synonyms, facets and language analyzers. A plain query with a regex or $text index does simple matching and cannot rank results well. Atlas Search uses a separate search index that syncs from the collection with a small delay, so its results are eventually consistent with the source data.

## 86: How do you use Atlas Vector Search in a retrieval system?

Store an embedding array with each document, generated by an embedding model, and create an Atlas Vector Search index on that field with the right dimension count and similarity measure. Query it with a $vectorSearch stage and a query embedding, optionally with pre-filters on fields such as tenant or language. The results are the nearest documents by similarity. Combine it with keyword search for hybrid retrieval, and keep the embedding model version on each document so that re-embedding can be done in batches later.

## 87: How do you decide between MongoDB and PostgreSQL for a new service?

Choose MongoDB when the data is naturally aggregate-shaped, read as whole documents, has variable fields, needs horizontal scaling by a clear key, and the team is comfortable with its consistency model. Choose PostgreSQL when the data has many relationships that are queried in many ways, needs strict constraints and complex joins, or depends on mature tools for reporting. Both support transactions and JSON. Write down the top ten queries and the write rate, then test both with a realistic data set before deciding.

## 88: How should a Node.js service configure driver timeouts and retries?

Set serverSelectionTimeoutMS so that the app fails fast when no primary is available (30 seconds is the default, which is often too long for a request path). Set connectTimeoutMS and socketTimeoutMS to bound slow connections, and use maxTimeMS on queries that must not run long. Keep retryWrites and retryReads enabled, since they are the default. Make the request timeout in the HTTP layer shorter than the database timeouts, so that the server does not keep working for a client that has left.

```javascript
const client = new MongoClient(process.env.MONGODB_URI, {
  maxPoolSize: 50,
  serverSelectionTimeoutMS: 5000,
  socketTimeoutMS: 10000,
  retryWrites: true,
  retryReads: true,
});
```

## 89: How do Mongoose schemas affect system design?

Mongoose adds schemas, validation, middleware and population on top of the driver. It is convenient for CRUD-heavy apps, and its schema gives the team one place where the document shape is defined. The costs are an extra layer of behavior, such as implicit casting and populate calls that look like joins, and some features, like the default _id index behavior and timestamps, that are easy to forget. Model the document with the access patterns first, then decide whether the ORM layer helps or hides the query costs.

## 90: Which metrics and logs do you watch for a MongoDB deployment?

Watch operation latency, operations per second, connection count and connection churn, replication lag, oplog window, cache usage and dirty bytes, page faults, document scan ratios, lock or ticket wait time, and disk space and IOPS. Keep the slow query log on with a threshold, and alert on queries that scan many documents. Atlas provides most of these through its performance advisor, which suggests indexes. Alerts should point to a runbook, so that an on-call engineer knows the first step.

## 91: How do you size the working set and RAM?

The working set is the part of the data and indexes that the workload touches often. For good performance, it should fit in the WiredTiger cache, which by default uses about half of RAM minus one gigabyte. Measure index sizes with collStats and the cache usage metrics, and compare them with the active part of the data over a typical day. If the working set is larger than memory, reads go to disk, and the fix is more RAM, smaller documents, fewer indexes or data archiving.

## 92: How do you diagnose replication lag?

Check replSetGetStatus or the replica set dashboard to see how far each secondary is behind the primary in seconds. Common causes are a slow disk on the secondary, a heavy write burst, a long-running query that holds resources on the secondary, or a network issue. Look at the oplog window to see whether a lagging member is in danger of falling off the oplog and needing a full resync. Fix the cause first, and consider a larger oplog if bursts are normal.

## 93: How do you run a large delete or archive without hurting production?

Do it in small batches, with a query on an indexed field, a pause between batches and a limit on the batch size. Delete with a query that uses an index, so each batch does not scan the collection. Run the job at a quiet time or on a hidden secondary's data source when the design allows, and watch replication lag and latency while it runs. For moving data out, copy to an archive first, verify the count, and delete only after that. A TTL index can handle ongoing expiry without a custom job.

## 94: Why are unanchored regex queries expensive?

A regex with no fixed prefix, such as /shoe/i, cannot use an index range in the usual way, so MongoDB checks every index entry or document. A regex anchored at the start, such as /^shoe/, can use the index as a range scan on the sorted keys, but case-insensitive matches still cost more. For search over large text, use Atlas Search or a designed prefix field instead of regex. Regex is fine for small collections and admin tools.

## 95: How do you model soft deletes without hurting indexes?

Add a deletedAt field that is null for live documents. The key trick is to make every index that serves live queries a partial index on deletedAt: null, or to include deletedAt as an equality field in the compound index. Without this, deleted documents stay in every index and slow the hot path. If a user can re-create an item with the same key after deleting it, make the unique index a partial index on live documents so deleted rows do not block the key. Purge old soft-deleted rows with a scheduled job.

## 96: How do you store money values?

Store money as an integer count of the smallest unit, such as cents, with the currency code in the same document. This avoids floating point rounding errors and keeps sums exact. Decimal128 is also an option, because it stores decimal numbers exactly and supports sum and multiply in the database, but the driver and the application need to handle the type consistently. Avoid storing money as a double, and do not mix currencies in the same sum.

## 97: How do you store timestamps and time zones?

Store instants as BSON dates, which are UTC milliseconds since the epoch, and convert to a time zone only when displaying data. For events that happen on a local calendar day, such as a store opening hour, store the local date string or the time zone name alongside the instant. Use the same convention in every service, and test around daylight saving changes. BSON dates have millisecond precision, so keep this limit in mind for ordering events that happen in the same millisecond.

## 98: How do you choose between ObjectId, UUID and custom IDs?

ObjectId is generated by the driver with no coordination and sorts roughly by creation time, which helps with index locality. A random UUID version 4 spreads inserts across the index, which costs more in cache misses on large indexes but avoids hot spots as a shard key. A custom natural key, such as an order number that the business uses, is useful for lookups but may need a unique index and a generator that does not collide across services. Choose based on the access pattern and the shard key plan, and store the chosen type consistently.

## 99: How do you implement optimistic concurrency with a version field?

Store a version number in each document. When a client reads the document, it keeps the version. The update filters on the id and the version it read, and increments the version in the same update. If no document matches, another writer changed it first, and the application reloads and retries or reports a conflict. This avoids holding locks across a user's edit. Use it for documents with many readers and occasional edits, such as settings or carts.

```javascript
const res = await db
  .collection("carts")
  .updateOne(
    { _id: cartId, version: expectedVersion },
    { $set: { items: newItems }, $inc: { version: 1 } },
  );
if (res.matchedCount === 0) {
  throw new Error("Cart changed, reload and retry");
}
```

## 100: How do you enforce uniqueness across a sharded collection?

A unique index on a sharded collection must include the shard key as a prefix, because each shard checks only its own data. A unique index on a field that is not the shard key cannot be enforced across shards. For a natural key that is not the shard key, use a separate lookup collection keyed by that value, and write both documents in a transaction. Another option is to make the shard key include the unique field, which fixes the uniqueness but may change how the data spreads.

# Advanced Questions (101-150)

## 101: How do you choose a shard key for an ever-increasing value?

A key such as createdAt or an ObjectId increases over time, so all new inserts land in the chunk that holds the highest range, which is one shard. This creates a write hot spot and makes the balancer move chunks constantly. Options include a hashed shard key on the same field, which spreads inserts evenly at the cost of range queries, or a compound key that starts with a field that spreads writes, such as tenantId, followed by the time field. Choose the key by listing the write distribution and the main read filters together.

```javascript
// Compound key: writes spread by tenant, queries by tenant and time.
// The collection must already have a matching index on the key.
await client.db("admin").command({
  shardCollection: "app.events",
  key: { tenantId: 1, createdAt: 1 },
});
```

## 102: What is hashed sharding and what does it cost?

Hashed sharding stores a hash of the shard key value, so documents are spread evenly across chunks even when the raw value is sequential. It removes monotonic write hot spots and keeps the balancer quiet. The cost is that range queries on the key must go to all shards (a scatter-gather query), because adjacent values are no longer adjacent. Equality queries on the hashed key still go to one shard. Use it for high-volume writes keyed by an id that is queried by equality.

## 103: What is zone sharding and when do you use it?

Zone sharding, also called tag-aware sharding, assigns ranges of the shard key to named zones, and each zone is mapped to specific shards. Data for European customers can be kept on shards in Frankfurt, for example, to meet residency rules or to keep latency low for local users. You define a zone range for each key range with the updateZoneKeyRange admin command (sh.updateZoneKeyRange in mongosh). Zones also let you place hot or cold data on different hardware. The shard key must include the zone field as its prefix.

## 104: What is a scatter-gather query and how do you avoid it?

A scatter-gather query is sent by mongos to every shard because the filter does not include the shard key, so each shard runs the query and mongos merges the results. Latency is set by the slowest shard, and load grows with the number of shards. Avoid it by including the shard key in the main query filters, by choosing a shard key that matches the most frequent access patterns, or by keeping a denormalized copy of the data keyed differently. Explain output on mongos shows whether a query targeted one shard or many.

## 105: How does the balancer move chunks and when should you pause it?

The balancer runs in the config cluster and migrates chunks from shards with more chunks to shards with fewer. Each move copies the chunk's documents to the destination, applies the changes that happened during the copy, and then switches ownership. Moves cost I/O and network, and they can slow production traffic. Set a balancing window in the config database settings so moves run only during low traffic, and stop the balancer (sh.stopBalancer in mongosh) during large bulk loads, then start it again.

## 106: What is a jumbo chunk and how do you fix it?

A jumbo chunk is a chunk that the balancer cannot split or move because all its documents share one shard key value, or because the chunk is larger than the configured maximum and cannot be divided further. It stays on one shard, which causes imbalance and hot spots. The root cause is usually a low-cardinality shard key or a single very popular value. The fix is to choose a key with more distinct values, or to add a second field to the key, and then reshard or clear the jumbo flag after the data is fixed.

## 107: How does online resharding work and what are its limits?

Since MongoDB 5.0, reshardCollection changes the shard key of a live collection without taking it offline. The server creates a temporary collection with the new key, copies the data, applies changes that happen during the copy, and then swaps the collection. The process uses extra storage and I/O, and it can take hours on large data sets. Resharding needs enough free disk on each shard, and the operation can be monitored and aborted. It does not change the data model, so queries may still need updating after the new key is in place.

## 108: How do you handle a hot shard caused by a viral key?

A hot shard happens when one key value, such as a celebrity account or one product in a flash sale, gets most of the traffic. Sharding alone cannot split a single key value, so the fix must happen in the data or application design. Cache the hot document at the edge or in Redis, split a counter into several sub-documents and sum them on read, or use the bucket or approximation patterns to reduce write contention. Add monitoring for per-shard operation rates so the hot key is found quickly.

```javascript
// Sharded counter: spread increments across N sub-documents.
const slot = Math.floor(Math.random() * 16);
await db
  .collection("likes")
  .updateOne({ postId, slot }, { $inc: { count: 1 } }, { upsert: true });

const [{ total }] = await db
  .collection("likes")
  .aggregate([
    { $match: { postId } },
    { $group: { _id: null, total: { $sum: "$count" } } },
  ])
  .toArray();
```

## 109: How does the WiredTiger cache work?

WiredTiger is the default storage engine. It keeps recently used data and index pages in an in-memory cache, and it writes modified pages to disk at checkpoints, which run about every 60 seconds. Pages are compressed on disk, with snappy by default for data and prefix compression for indexes. When the cache is full, the engine evicts pages, and if dirty data cannot be evicted fast enough, operations slow down. Monitoring cache usage, dirty bytes and eviction rates shows whether memory is the bottleneck.

## 110: How do checkpoints and the journal work together during recovery?

A checkpoint writes a consistent snapshot of the data files to disk. The journal records every write since the last checkpoint. After a crash, the server restores the last checkpoint and replays the journal entries that came after it, so acknowledged writes with journaling are not lost. Checkpoints bound the amount of journal that must be replayed, which bounds recovery time. Slow disks lengthen both checkpoints and recovery, so storage performance is part of the availability design.

## 111: What happens during a primary failover and how do drivers react?

When the primary stops responding, the secondaries detect it after the election timeout and elect a new primary, which usually takes a few seconds. During the gap there is no primary, so writes fail or wait for server selection, and reads with a primary preference wait as well. The driver marks the old primary as unknown, retries retryable writes once against the new primary, and returns an error for writes that cannot be retried. Applications should expect a short error window, use retryable writes, and handle a duplicate key or a conflict on retry.

## 112: What is a rollback and how do you avoid losing acknowledged writes?

A rollback happens when a former primary has writes that the new primary never received, usually because they were acknowledged with a weak write concern before the failover. When the old primary rejoins, those writes are moved to a rollback folder on disk, and the data is rewritten to match the new primary. Acknowledged writes can be lost this way. Avoid it by using a write concern of majority for important data, which means the write is on a majority of members before it is acknowledged, so a failover cannot discard it.

## 113: How do majority read and write concerns guarantee durability?

A write with majority write concern returns only after a majority of voting members have it in their oplog. An election picks a member with the latest oplog, so the write stays on the new primary. A read with majority read concern returns data that has been acknowledged by a majority, so it will not be rolled back later. Together, the pair gives the application data that survives a single failover and that a read can rely on. The cost is extra latency for each write, which is usually worth it for business data.

## 114: How do transaction read and write concerns interact with snapshots?

A transaction with readConcern snapshot reads from a consistent point in time for all its operations. With majority read concern the snapshot is on majority-committed data, so the transaction does not read data that could be rolled back. The write concern of the commit decides when the transaction is acknowledged. Set both on the transaction, not on each operation, so the whole unit uses one snapshot. Longer snapshots keep more old versions in cache, so keep transactions short.

## 115: How do you design a multi-region replica set for failover?

Place voting members in at least three regions, or two regions plus a witness, so that losing one region still leaves a majority. Set priorities so that the preferred region holds the primary by default, and use tags to route reads to the nearest region. Keep the number of voting members odd and at most seven. Test regional failure in staging by stopping a region's members, and measure how long the election and driver reconnection take against the application's timeout.

## 116: How do you size the oplog for a maintenance window?

The oplog must hold enough changes to let the slowest secondary catch up after the longest expected maintenance or outage. Measure the write rate in bytes per hour from the oplog stats, then multiply it by the window you need, add headroom for bursts, and set the oplog size to that value. An oplog that is too small causes full resyncs after a restart. The oplog size can be changed on a running replica set with replSetResizeOplog, and each member can be set separately.

## 117: What is the impact of initial sync on a large cluster and how do you plan for it?

An initial sync copies all data from a healthy member to a new or empty member, then replays the oplog. On a large data set it takes hours or days and puts heavy read load on the source, so it can slow the cluster. Plan by adding a new member during low traffic, syncing from a secondary, and limiting the rate if the tools allow. Keeping a large oplog and healthy members reduces how often a full resync is needed. In Atlas, the platform handles this, but the cost and timing still matter.

## 118: How does the query planner choose and cache plans?

For each query shape, the planner tries the candidate indexes for a short trial period, then picks the plan that returns the most results with the least work. The winning plan is cached, keyed by query shape, so later queries of the same shape reuse it. The cache is cleared or re-evaluated when indexes change, when the server restarts, or when a cached plan starts to perform badly. A plan that was good for one parameter value can be poor for another, so a skewed value distribution can cause surprise slowdowns.

## 119: What security layers protect a MongoDB deployment?

Use TLS for all connections between clients, members and mongos. Enable authentication with SCRAM or x.509 certificates, and grant users the minimum roles through role-based access control. Keep the server off the public internet, using private networking, VPC peering or an IP access list. Encrypt data at rest with the storage engine encryption or the cloud provider's disk encryption, and turn on auditing for admin and sensitive operations. Keep the server updated, rotate credentials, and store secrets in a vault instead of config files.

## 120: How do client-side field level encryption and queryable encryption differ?

Client-side field level encryption (CSFLE) encrypts selected fields in the driver before data leaves the application, so the server never sees plaintext. Keys are managed by the application and a key management service, and the server cannot query encrypted fields unless the driver encrypts the query value. Queryable encryption also encrypts fields on the client, but it stores encrypted indexes that let the server answer equality and range queries without seeing plaintext. Queryable encryption is more flexible for queries, while CSFLE gives more control over the encryption and is simpler for some uses. Both add cost and need a careful key rotation plan.

## 121: How do you isolate tenants: database, collection or tenant key?

One database per tenant gives strong isolation, easy per-tenant backup and restore, and clear quotas, but it creates many namespaces, and the number of databases and collections has limits that matter at thousands of tenants. One collection per tenant with a shared database is a middle ground. A shared collection with a tenantId field is the cheapest and scales best, but it needs every query and index to include the tenant id, and a bug can leak data across tenants. Choose by the number of tenants, the regulatory needs and how much isolation the business pays for.

## 122: How do you handle right-to-erasure with embedded data and backups?

First, find every place the user's data appears: top-level documents, embedded arrays, referenced collections, search indexes and caches. Erase or pseudonymize the personal fields in each place with a tested job, and keep a record of the request. Embedded data is harder because it must be updated inside the parent with a positional or array filter update. For backups, most teams keep a documented retention window and make sure that restored data is erased again, or they keep the personal data encrypted with a per-user key that can be destroyed.

## 123: How do backups and point-in-time recovery work?

A logical backup, such as mongodump, exports documents and is simple, but it is slow on large data and is not consistent across shards unless you use the right options. A physical backup copies the data files and needs a consistent snapshot, which is what Atlas and cloud snapshots provide. Point-in-time recovery combines a base snapshot with the continuous oplog stream, so you can restore to a chosen second. Test restores on a schedule, measure the restore time, and keep backups in another region or account.

## 124: How does document growth cause performance issues?

With WiredTiger, an update rewrites the whole document, so a document that keeps growing costs more I/O and more cache space on every change. Growing arrays and fields added over time make each write heavier, and every indexed field in the document adds index work on each update. The fix is a bounded array, moving growing data to its own document, and not storing fields that are only needed by a batch job. Watch the average document size per collection and the cache dirty bytes to catch the trend early.

## 125: How do you handle WriteConflict errors in transactions?

A WriteConflict happens when two transactions try to change the same document at the same time, and the later one has to wait or fail. The driver retries the callback in withTransaction for transient errors, including write conflicts, so the callback must be idempotent and must not hold external state. Reduce conflicts by keeping transactions short, by touching documents in a consistent order across code paths, and by spreading hot counters over sub-documents. Watch the rate of transient transaction errors in monitoring, because a rising rate is a sign of contention.

## 126: How do you design a reliable event pipeline with change streams and idempotent consumers?

Change streams give an ordered feed of committed changes, so the pipeline can publish a business event for each change. Each consumer stores its resume token after processing an event, so a restart continues from the right place. Delivery is at least once, because a crash between processing and saving the token replays one event, so each consumer must be idempotent by storing the event id it has applied. Order is guaranteed within the cluster's commit order, but a consumer that handles events in parallel must still process events for one entity in sequence, for example by partitioning on the entity id.

## 127: How would you design a chat application's storage at scale?

Store conversations and messages in separate collections. Messages are sharded by conversation id, with an index on conversation id and a time or sequence field, so one conversation stays on one shard and history loads with a range read. Store a per-user read marker and an unread counter, updated with atomic operators. Presence and typing state are high-churn and short-lived, so keep them in Redis or an in-memory service, not in MongoDB. Fan out new messages to connected clients through a pub/sub layer fed by a change stream, and use TTL indexes for ephemeral data such as upload links. Plan for the hottest conversations, such as large group chats, with a bounded cache of recent messages.

## 128: How would you design a product catalog search system?

Use MongoDB as the source of truth for product documents with the attribute pattern and a version field. Create an Atlas Search index on the searchable fields, with analyzers for the languages you sell in, and query it with $search for text, facets and autocomplete. Keep price and stock in a separate collection if they change far more often than details, and read them at checkout from the primary. Cache product detail pages in a CDN or Redis, invalidated by change stream events. Measure search latency and relevance with real queries, and keep a fallback path if the search index is behind.

## 129: How would you design an IoT ingestion platform with retention and downsampling?

Devices send readings to an ingestion gateway that batches them into bulk writes to a time series collection, with the device id as the metaField. Use an unordered bulkWrite for throughput and handle late or duplicate messages with a unique event key. Downsample on a schedule: an aggregation pipeline reads the last hour of raw points and writes one summary per device per hour with $merge into a summary collection. Set retention for raw data short, using the time series expiry option, and keep summaries longer. Dashboards read summaries, and device detail views read raw data for the last few days. Watch ingest rate, lag and disk growth per shard.

## 130: How would you design a real-time leaderboard on MongoDB?

A leaderboard needs frequent score updates and fast top-N reads. MongoDB can do this with a score field, a compound index on the score in descending order with a tie-breaker, and a top-N query with limit. Under heavy write rates, scores of one player hit one document, so use the sharded counter pattern or batch the updates. For very high update rates and frequent top-N reads, Redis sorted sets are a better fit, and MongoDB can keep the durable record that the sorted set is rebuilt from. Decide based on the write rate and the freshness the product needs.

## 131: How would you build a rate limiter or counter on MongoDB?

Use one document per key and window, such as the user id plus the current minute, and increment it with findOneAndUpdate using $inc and upsert. Check the returned count against the limit in the application. A TTL index on the window end removes old counters. Because the update is atomic, concurrent requests cannot both pass the limit. The cost is a database write per request, which is fine for moderate rates but not for high-volume edge limiting, where an in-memory or Redis limiter is usually better.

```javascript
async function allowRequest(userId, limit = 100) {
  const windowStart = Math.floor(Date.now() / 60000) * 60000;
  const res = await db.collection("rate_counters").findOneAndUpdate(
    { _id: `${userId}:${windowStart}` },
    {
      $inc: { count: 1 },
      $setOnInsert: { expiresAt: new Date(windowStart + 120000) },
    },
    { upsert: true, returnDocument: "after" },
  );
  return res.count <= limit;
}
```

## 132: How would you build a job queue on MongoDB and what fails?

Store each job as a document with a status, a runAt time, an attempts count and a lease expiry. A worker claims a job with findOneAndUpdate, filtering for queued jobs whose runAt has passed, and setting status to running with a lease that expires after the expected run time. A partial index on queued jobs keeps the claim query fast. Failures to plan for are workers that crash while holding a job, which the lease expiry recovers, duplicate execution after a lease expires during a slow job, and a growing backlog when the claim index is missing. Jobs must be idempotent, and completed jobs should be moved or expired with a TTL index.

## 133: How does a network partition affect a replica set and its write concern?

If the primary is on the majority side, it keeps accepting writes with w: majority, and the minority members cannot elect a primary. If the primary is on the minority side, it steps down after it cannot reach a majority, and the majority side elects a new primary. Writes with w: majority sent to the old primary during the partition wait and time out, so the application gets an error and does not treat the write as saved. Writes with w: 1 can be acknowledged on the old primary and then rolled back when the partition heals. The design lesson is to use majority for important writes and to size timeouts so that clients fail over quickly.

## 134: How do you prevent stale reads from a former primary?

A former primary that has been partitioned does not know it has been replaced until it can reach the others. Reads from it with the local read concern can return stale data during that window. Use readConcern majority for reads that must reflect committed state, which the former primary cannot provide once it has lost its majority. Use causal consistency for reads that depend on a user's previous write. For strict linearizable reads, use the linearizable read concern on the primary, which confirms the primary's status with a majority before returning, at extra latency.

## 135: How would you migrate from a relational database to MongoDB with zero downtime?

Start by designing the documents from the access patterns and building a mapping from the old tables. Backfill existing data in batches into the new collections, verified with counts and sampled comparisons. Put the application in dual-write mode, writing to both stores, and use a change stream or CDC tool on the old database to catch any missed changes during the backfill. Switch reads to MongoDB behind a feature flag for a small percentage of traffic, compare results, and then move all reads. Finally stop writes to the old store and keep it read-only for a rollback window. Each step needs a way to roll back, and dual writes need a reconciliation job that finds mismatches.

## 136: How do you migrate documents lazily on a sharded cluster?

Use a schemaVersion field and make the read path upgrade old documents on access. When a document with an old version is read, the application transforms it and writes it back with a version filter, so concurrent updates are not lost. A background job walks the collection in batches by shard key range, using an indexed range filter, and migrates the rest at a controlled rate. Watch the count of documents at the old version and stop the old code path when it reaches zero. Avoid a single large update on a sharded collection, because it locks the work to a few chunks and produces heavy replication load.

## 137: How does the Atlas cost model influence schema design?

Atlas bills for compute, storage, IOPS on some tiers and data transfer between regions and to the internet. Large documents that are read whole cost more transfer, and an index on a large field costs storage and write I/O. Denormalized copies cost storage but can save compute through fewer joins. Fine-grained documents with many small reads are cheap per read but cost compute at high rates. Estimate the monthly cost from the read and write rates, the document sizes and the index sizes before finalizing the model, and check the cost again after a realistic load test.

## 138: How do you isolate analytics workloads from transactional traffic?

Use a hidden secondary or an analytics node in the replica set for long reports, so the scans do not compete with the primary and the serving secondaries. Atlas offers analytics nodes that take read-only workload for this purpose. Route reporting to them by a read preference tag and limit the query time with maxTimeMS. For heavy or cross-collection analysis, export the data to a warehouse with change streams or batch exports, which keeps the operational database small. Make sure the analytics copy is allowed to lag, and label the dashboards with their data freshness.

## 139: How does the planner handle $or and index intersection?

A query with $or can use one index per clause, and the planner combines the results. Each clause must have an index, or the whole query falls back to a collection scan. MongoDB can also intersect two single-field indexes for an AND query, but this is usually slower than one compound index that matches the query, so a designed compound index is the better answer. Check the plan with explain for OR-stage and AND-stage nodes. Where the planner picks poorly, reshape the query or the indexes rather than relying on hints.

## 140: How do you tune connection pools and avoid connection storms?

Each application instance opens up to maxPoolSize connections per server, so a large fleet with a big pool can exceed what the server handles. Calculate the total connections across instances and set maxPoolSize so that the total stays well below the server limit, with headroom for admin and monitoring. The maxConnecting option limits how many new connections a pool opens at once. During a deploy or a failover, many instances reconnect together, so use rolling restarts and jittered reconnect delays. Watch connection count and the rate of new connections in monitoring.

## 141: When should files go to GridFS versus object storage?

Use object storage, such as S3, for most files, because it is cheap, scales without limits, serves through CDNs and supports signed URLs. Keep metadata in MongoDB with the object key and checksum. GridFS fits when files must be written and read in the same transaction-like flow as their metadata, when the file count is modest, or when the platform does not offer object storage. GridFS stores files in the same cluster as the rest of the data, so large files add load to the database's disk and cache.

## 142: How do you keep MongoDB as the source of truth with derived stores?

Write only to MongoDB from the application and derive every other store, such as Elasticsearch, Redis or a warehouse, from change streams or an outbox. Each derived store stores the last applied resume token or version, so it can catch up after a failure. Run a periodic reconciliation job that compares counts and sampled documents, and rebuild a derived store from MongoDB when drift is found. Tell the team which store wins when they disagree, and never write to a derived store as if it were the source.

## 143: How would you troubleshoot a sudden latency spike after a deploy?

Compare the timing of the spike with the deploy and check what changed in the database. Look at the slow query log and the profiler for new query shapes, a changed filter or an index that was dropped or not yet built. Check connection counts and the connection churn, since a deploy that restarts the fleet can cause a reconnect storm. Check the cache and the lock or ticket metrics on the server, and replication lag if reads go to secondaries. Roll back the deploy if the cause is not clear within a short time, then investigate with the new version in staging.

## 144: How would you design a globally distributed write-heavy app?

Decide first which data must be globally consistent and which can be regional. Shard with a key that starts with the region or the customer's home region, and use zone sharding to keep each region's data on shards in that region, so most writes are local. Use a global cluster in Atlas or a comparable setup so reads in other regions go to local secondaries. Accept eventual consistency across regions for shared data, and use transactions only within a region. Test failover for a region, define the recovery point and recovery time targets, and document how user traffic is routed.

## 145: How do cross-shard transactions work and what do they cost?

When a transaction touches documents on more than one shard, the cluster runs a two-phase commit across those shards, with one shard coordinating. Each participating shard holds locks and snapshot state until the commit completes, so the transaction takes longer and blocks more work than a single-shard transaction. The cost grows with the number of shards involved, and a failure of a participant during the commit must be recovered by the coordinator. Design data so that the operations that must be atomic share a shard key value, and keep the number of shards per transaction low.

## 146: What is the aggregation memory limit and how do you handle big pipelines?

Each pipeline stage that buffers data, such as $sort and $group, is limited to 100 megabytes of RAM by default. Setting allowDiskUse lets those stages spill to temporary files on disk, which avoids the error but makes the stage much slower. The better fix is to filter early with $match and an index, to project only needed fields before grouping, and to precompute heavy aggregations with a scheduled $merge into a summary collection. Watch for pipelines that run on every page load, because they will cost more as the data grows.

## 147: How do you stop unbounded queries from hurting the cluster?

Set maxTimeMS on queries and aggregations, so a runaway query is stopped on the server after a limit. Enforce a maximum page size and a required indexed filter in the application's query layer, so that users cannot ask for an unbounded scan. Use the profiler and the slow query log to find queries that scan many documents, and block them in code review when they are added. Give analytics and admin tools their own connection pool or node, so they cannot consume the pool that serves users.

```javascript
const docs = await db
  .collection("orders")
  .find({ customerId }, { maxTimeMS: 2000 })
  .sort({ createdAt: -1 })
  .limit(Math.min(pageSize, 100))
  .toArray();
```

## 148: How would you design an immutable audit log in MongoDB?

MongoDB does not make data immutable on its own, so the design must combine several controls. Store audit events in an append-only collection written only by an audit service, with a role that allows inserts but not updates or deletes for the application. Chain events with a hash of the previous event so tampering is detectable, and periodically anchor the latest hash in an external store. Use a time series or regular collection with indexes on actor and time, and archive older events to write-once object storage with retention locks. Protect the cluster itself with audit logs on admin actions, because someone with admin rights could still change the data.

## 149: How would you design a multi-tenant analytics dashboard on MongoDB?

Ingest events into a time series collection per tenant group, with the tenant id in the metaField, and create indexes that match the dashboard filters. Precompute the common aggregations, such as daily totals by dimension, with a scheduled pipeline that writes results with $merge into summary collections keyed by tenant and day. Dashboard requests read the summaries, which are small and fast, and use raw data only for drill-down with a time limit. Enforce the tenant filter in a shared query layer, cache responses for a short time, and watch per-tenant query cost so that one large customer does not slow the others.

## 150: How would you design an activity feed with fan-out on write versus fan-out on read?

With fan-out on write, each new activity is copied into a feed collection for every follower when it is created. Reads are then a single indexed range query on the user's feed, which is fast, but writes are expensive for users with many followers. With fan-out on read, activities are stored once, and a feed request queries each followed user's recent activities and merges them, which keeps writes cheap but makes reads expensive for users who follow many accounts. A common design uses fan-out on write for normal accounts and fan-out on read for accounts with very many followers, merged at read time. Feed pages use keyset pagination on time and id, and the feed collection uses a TTL index to trim old entries.
