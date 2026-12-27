# System Design with Cassandra Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 questions and answers about designing systems with Apache Cassandra: 50 easy, 50 moderate and 50 advanced. The focus is on architecture, data modeling, consistency, scaling and trade-offs rather than syntax. The answers target Apache Cassandra 5.0, which added Storage-Attached Indexes, the vector type and Accord transactions, and they note where 4.x behaves differently. Code examples use CQL and JavaScript with the `cassandra-driver` package for Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Apache Cassandra and what kind of system is it?](#1-what-is-apache-cassandra-and-what-kind-of-system-is-it)
- [2: What is a wide-column store and how does it differ from a relational database?](#2-what-is-a-wide-column-store-and-how-does-it-differ-from-a-relational-database)
- [3: When should you choose Cassandra over PostgreSQL or MongoDB?](#3-when-should-you-choose-cassandra-over-postgresql-or-mongodb)
- [4: When is Cassandra a poor fit?](#4-when-is-cassandra-a-poor-fit)
- [5: What is a keyspace and how does it relate to replication?](#5-what-is-a-keyspace-and-how-does-it-relate-to-replication)
- [6: What is a table in Cassandra and how is its data laid out?](#6-what-is-a-table-in-cassandra-and-how-is-its-data-laid-out)
- [7: What is a partition and why does it matter for design?](#7-what-is-a-partition-and-why-does-it-matter-for-design)
- [8: What is a partition key and how does Cassandra use it?](#8-what-is-a-partition-key-and-how-does-cassandra-use-it)
- [9: What is a clustering column and what does it do?](#9-what-is-a-clustering-column-and-what-does-it-do)
- [10: What is a primary key in Cassandra?](#10-what-is-a-primary-key-in-cassandra)
- [11: What is a composite partition key?](#11-what-is-a-composite-partition-key)
- [12: Why does Cassandra have no joins and what do you do instead?](#12-why-does-cassandra-have-no-joins-and-what-do-you-do-instead)
- [13: What is query-first data modeling?](#13-what-is-query-first-data-modeling)
- [14: What is denormalization in Cassandra and why is it expected?](#14-what-is-denormalization-in-cassandra-and-why-is-it-expected)
- [15: What is the token ring?](#15-what-is-the-token-ring)
- [16: What is a token and how is it computed from a partition key?](#16-what-is-a-token-and-how-is-it-computed-from-a-partition-key)
- [17: What is consistent hashing and why does Cassandra use it?](#17-what-is-consistent-hashing-and-why-does-cassandra-use-it)
- [18: What are vnodes and why use them?](#18-what-are-vnodes-and-why-use-them)
- [19: What is a replication factor?](#19-what-is-a-replication-factor)
- [20: What is the difference between SimpleStrategy and NetworkTopologyStrategy?](#20-what-is-the-difference-between-simplestrategy-and-networktopologystrategy)
- [21: What is a coordinator node?](#21-what-is-a-coordinator-node)
- [22: What is a consistency level?](#22-what-is-a-consistency-level)
- [23: What is a quorum and how is it calculated?](#23-what-is-a-quorum-and-how-is-it-calculated)
- [24: Is Cassandra eventually consistent?](#24-is-cassandra-eventually-consistent)
- [25: What is gossip and what is it used for?](#25-what-is-gossip-and-what-is-it-used-for)
- [26: What is a seed node?](#26-what-is-a-seed-node)
- [27: What is the commit log?](#27-what-is-the-commit-log)
- [28: What is a memtable?](#28-what-is-a-memtable)
- [29: What is an SSTable?](#29-what-is-an-sstable)
- [30: What is a tombstone?](#30-what-is-a-tombstone)
- [31: What is TTL and how does it relate to tombstones?](#31-what-is-ttl-and-how-does-it-relate-to-tombstones)
- [32: Are INSERT and UPDATE different in Cassandra?](#32-are-insert-and-update-different-in-cassandra)
- [33: What is a counter column and what are its limits?](#33-what-is-a-counter-column-and-what-are-its-limits)
- [34: What are collection types and why should you keep them small?](#34-what-are-collection-types-and-why-should-you-keep-them-small)
- [35: What is a user-defined type and when is it useful?](#35-what-is-a-user-defined-type-and-when-is-it-useful)
- [36: What is a static column?](#36-what-is-a-static-column)
- [37: What is nodetool?](#37-what-is-nodetool)
- [38: What is cqlsh?](#38-what-is-cqlsh)
- [39: What is CQL and how does it differ from SQL?](#39-what-is-cql-and-how-does-it-differ-from-sql)
- [40: What does ALLOW FILTERING do and why should you avoid it?](#40-what-does-allow-filtering-do-and-why-should-you-avoid-it)
- [41: What is a secondary index and why is it limited?](#41-what-is-a-secondary-index-and-why-is-it-limited)
- [42: What is a materialized view in Cassandra?](#42-what-is-a-materialized-view-in-cassandra)
- [43: What is a row-level TTL and how do you set a default for a table?](#43-what-is-a-row-level-ttl-and-how-do-you-set-a-default-for-a-table)
- [44: What is the difference between a partitioner and a snitch?](#44-what-is-the-difference-between-a-partitioner-and-a-snitch)
- [45: What are datacenters and racks in Cassandra topology?](#45-what-are-datacenters-and-racks-in-cassandra-topology)
- [46: What is hinted handoff?](#46-what-is-hinted-handoff)
- [47: What is read repair?](#47-what-is-read-repair)
- [48: What is anti-entropy repair?](#48-what-is-anti-entropy-repair)
- [49: How do you connect to Cassandra from Node.js?](#49-how-do-you-connect-to-cassandra-from-nodejs)
- [50: What is a prepared statement and why use it?](#50-what-is-a-prepared-statement-and-why-use-it)

### Moderate Questions (51-100)

- [51: How do you design a table for "get a customer's orders by date"?](#51-how-do-you-design-a-table-for-get-a-customers-orders-by-date)
- [52: How do you pick a partition key that avoids hot partitions?](#52-how-do-you-pick-a-partition-key-that-avoids-hot-partitions)
- [53: How big should a partition be?](#53-how-big-should-a-partition-be)
- [54: How do you use time bucketing for time series data?](#54-how-do-you-use-time-bucketing-for-time-series-data)
- [55: How do you model a sensor time series with the newest readings first?](#55-how-do-you-model-a-sensor-time-series-with-the-newest-readings-first)
- [56: How do you design a per-user message inbox?](#56-how-do-you-design-a-per-user-message-inbox)
- [57: How do you model chat message history for many conversations?](#57-how-do-you-model-chat-message-history-for-many-conversations)
- [58: How do you serve "last N items" efficiently?](#58-how-do-you-serve-last-n-items-efficiently)
- [59: How do you model a many-to-many relationship?](#59-how-do-you-model-a-many-to-many-relationship)
- [60: When should you use batches?](#60-when-should-you-use-batches)
- [61: What is the difference between a logged batch and an unlogged batch?](#61-what-is-the-difference-between-a-logged-batch-and-an-unlogged-batch)
- [62: How do you set a consistency level in the Node.js driver?](#62-how-do-you-set-a-consistency-level-in-the-nodejs-driver)
- [63: How do you page through a large result in the Node.js driver?](#63-how-do-you-page-through-a-large-result-in-the-nodejs-driver)
- [64: How do you choose a consistency level for a read-heavy workload with RF 3?](#64-how-do-you-choose-a-consistency-level-for-a-read-heavy-workload-with-rf-3)
- [65: Why is LOCAL_QUORUM preferred in multi-datacenter clusters?](#65-why-is-local_quorum-preferred-in-multi-datacenter-clusters)
- [66: How do quorum reads and writes give strong consistency?](#66-how-do-quorum-reads-and-writes-give-strong-consistency)
- [67: What is a lightweight transaction and what does it cost?](#67-what-is-a-lightweight-transaction-and-what-does-it-cost)
- [68: How do you enforce a unique username with Cassandra?](#68-how-do-you-enforce-a-unique-username-with-cassandra)
- [69: How do you do compare-and-set for optimistic concurrency?](#69-how-do-you-do-compare-and-set-for-optimistic-concurrency)
- [70: How do LWTs differ from Accord transactions in Cassandra 5.0?](#70-how-do-lwts-differ-from-accord-transactions-in-cassandra-50)
- [71: How does a write travel through the cluster?](#71-how-does-a-write-travel-through-the-cluster)
- [72: How does a read use bloom filters and indexes?](#72-how-does-a-read-use-bloom-filters-and-indexes)
- [73: What are the main compaction strategies?](#73-what-are-the-main-compaction-strategies)
- [74: When should you use TimeWindowCompactionStrategy?](#74-when-should-you-use-timewindowcompactionstrategy)
- [75: When should you use LeveledCompactionStrategy?](#75-when-should-you-use-leveledcompactionstrategy)
- [76: What is the Unified Compaction Strategy?](#76-what-is-the-unified-compaction-strategy)
- [77: How do tombstones hurt reads, and how do you detect them?](#77-how-do-tombstones-hurt-reads-and-how-do-you-detect-them)
- [78: How do you avoid tombstone buildup in a queue-like table?](#78-how-do-you-avoid-tombstone-buildup-in-a-queue-like-table)
- [79: What is the difference between deleting a column and deleting a row?](#79-what-is-the-difference-between-deleting-a-column-and-deleting-a-row)
- [80: What is gc_grace_seconds and how does it relate to repair?](#80-what-is-gc_grace_seconds-and-how-does-it-relate-to-repair)
- [81: How does the driver choose which node to send a request to?](#81-how-does-the-driver-choose-which-node-to-send-a-request-to)
- [82: How do you set up a multi-datacenter cluster?](#82-how-do-you-set-up-a-multi-datacenter-cluster)
- [83: How do you add a new datacenter to a running cluster?](#83-how-do-you-add-a-new-datacenter-to-a-running-cluster)
- [84: How do you add and remove nodes safely?](#84-how-do-you-add-and-remove-nodes-safely)
- [85: How often should you run repair?](#85-how-often-should-you-run-repair)
- [86: How do you back up and restore a Cassandra cluster?](#86-how-do-you-back-up-and-restore-a-cassandra-cluster)
- [87: What metrics do you watch in a Cassandra cluster?](#87-what-metrics-do-you-watch-in-a-cassandra-cluster)
- [88: How do you find a slow query?](#88-how-do-you-find-a-slow-query)
- [89: What do nodetool tablestats and tablehistograms show?](#89-what-do-nodetool-tablestats-and-tablehistograms-show)
- [90: How do you change a schema safely in a live cluster?](#90-how-do-you-change-a-schema-safely-in-a-live-cluster)
- [91: When should you add a cache in front of Cassandra?](#91-when-should-you-add-a-cache-in-front-of-cassandra)
- [92: How do you build a counter-based rate limiter or view counter?](#92-how-do-you-build-a-counter-based-rate-limiter-or-view-counter)
- [93: How do you design a user activity feed?](#93-how-do-you-design-a-user-activity-feed)
- [94: What are Storage-Attached Indexes (SAI) in Cassandra 5.0?](#94-what-are-storage-attached-indexes-sai-in-cassandra-50)
- [95: How do SAI indexes differ from legacy secondary indexes?](#95-how-do-sai-indexes-differ-from-legacy-secondary-indexes)
- [96: How do you use vector search in Cassandra 5.0?](#96-how-do-you-use-vector-search-in-cassandra-50)
- [97: How should you store large blobs?](#97-how-should-you-store-large-blobs)
- [98: How do you store JSON-like documents in Cassandra?](#98-how-do-you-store-json-like-documents-in-cassandra)
- [99: How do you connect the Node.js driver across datacenters safely?](#99-how-do-you-connect-the-nodejs-driver-across-datacenters-safely)
- [100: How do retries and speculative execution work in the driver?](#100-how-do-retries-and-speculative-execution-work-in-the-driver)

### Advanced Questions (101-150)

- [101: Walk through the write path inside one node.](#101-walk-through-the-write-path-inside-one-node)
- [102: How does a read merge data from memtables and SSTables?](#102-how-does-a-read-merge-data-from-memtables-and-sstables)
- [103: What is inside an SSTable?](#103-what-is-inside-an-sstable)
- [104: What happens on the ring when a node joins?](#104-what-happens-on-the-ring-when-a-node-joins)
- [105: How do hints, read repair and anti-entropy repair work together?](#105-how-do-hints-read-repair-and-anti-entropy-repair-work-together)
- [106: How do Merkle trees help repair?](#106-how-do-merkle-trees-help-repair)
- [107: How does Cassandra detect node failures?](#107-how-does-cassandra-detect-node-failures)
- [108: What happens when a replica fails during a QUORUM write?](#108-what-happens-when-a-replica-fails-during-a-quorum-write)
- [109: How can timestamp-based conflict resolution lose data?](#109-how-can-timestamp-based-conflict-resolution-lose-data)
- [110: What is write amplification and how do compaction strategies affect it?](#110-what-is-write-amplification-and-how-do-compaction-strategies-affect-it)
- [111: How do you size a cluster?](#111-how-do-you-size-a-cluster)
- [112: Why do wide partitions hurt, and what are the limits?](#112-why-do-wide-partitions-hurt-and-what-are-the-limits)
- [113: How do you handle a hot key, such as a celebrity account?](#113-how-do-you-handle-a-hot-key-such-as-a-celebrity-account)
- [114: How do you design multi-region active-active with local consistency?](#114-how-do-you-design-multi-region-active-active-with-local-consistency)
- [115: What happens during a network partition between datacenters?](#115-what-happens-during-a-network-partition-between-datacenters)
- [116: When should you use one large cluster and when should you use several?](#116-when-should-you-use-one-large-cluster-and-when-should-you-use-several)
- [117: How do you migrate from a relational database to Cassandra with no downtime?](#117-how-do-you-migrate-from-a-relational-database-to-cassandra-with-no-downtime)
- [118: How do you validate data during a migration?](#118-how-do-you-validate-data-during-a-migration)
- [119: How do you secure a Cassandra cluster?](#119-how-do-you-secure-a-cassandra-cluster)
- [120: How do you protect a shared cluster from noisy tenants?](#120-how-do-you-protect-a-shared-cluster-from-noisy-tenants)
- [121: What is ScyllaDB and how does it differ from Cassandra?](#121-what-is-scylladb-and-how-does-it-differ-from-cassandra)
- [122: When would you choose ScyllaDB over Cassandra?](#122-when-would-you-choose-scylladb-over-cassandra)
- [123: What does Accord add to Cassandra 5.0?](#123-what-does-accord-add-to-cassandra-50)
- [124: How do vector indexes in Cassandra compare with dedicated vector databases?](#124-how-do-vector-indexes-in-cassandra-compare-with-dedicated-vector-databases)
- [125: How does an SAI query get planned and where does it fall short?](#125-how-does-an-sai-query-get-planned-and-where-does-it-fall-short)
- [126: Design a URL shortener storage layer on Cassandra.](#126-design-a-url-shortener-storage-layer-on-cassandra)
- [127: Design a metrics store with retention and rollups.](#127-design-a-metrics-store-with-retention-and-rollups)
- [128: Design a chat inbox that handles group messages.](#128-design-a-chat-inbox-that-handles-group-messages)
- [129: Design an IoT telemetry pipeline with Cassandra and Kafka.](#129-design-an-iot-telemetry-pipeline-with-cassandra-and-kafka)
- [130: Design a session store with expiry.](#130-design-a-session-store-with-expiry)
- [131: Design a notification system with fan-out.](#131-design-a-notification-system-with-fan-out)
- [132: Design a ticket booking flow that prevents double booking.](#132-design-a-ticket-booking-flow-that-prevents-double-booking)
- [133: Design a global shopping cart with multi-datacenter access.](#133-design-a-global-shopping-cart-with-multi-datacenter-access)
- [134: Design an event store for event sourcing.](#134-design-an-event-store-for-event-sourcing)
- [135: Should you build a leaderboard on Cassandra?](#135-should-you-build-a-leaderboard-on-cassandra)
- [136: How do you handle a growing compaction backlog?](#136-how-do-you-handle-a-growing-compaction-backlog)
- [137: What happens when a disk fills up during compaction?](#137-what-happens-when-a-disk-fills-up-during-compaction)
- [138: How do you diagnose GC pauses and tune the heap?](#138-how-do-you-diagnose-gc-pauses-and-tune-the-heap)
- [139: How does clock skew affect a Cassandra cluster?](#139-how-does-clock-skew-affect-a-cassandra-cluster)
- [140: How do you run a rolling upgrade across Cassandra versions?](#140-how-do-you-run-a-rolling-upgrade-across-cassandra-versions)
- [141: What causes read and write timeouts, and how do you tune them?](#141-what-causes-read-and-write-timeouts-and-how-do-you-tune-them)
- [142: How do you plan capacity for expiring data?](#142-how-do-you-plan-capacity-for-expiring-data)
- [143: How do you recover when an entire datacenter is lost?](#143-how-do-you-recover-when-an-entire-datacenter-is-lost)
- [144: How do you design disaster recovery with an RPO and RTO?](#144-how-do-you-design-disaster-recovery-with-an-rpo-and-rto)
- [145: How do you test Cassandra failure scenarios?](#145-how-do-you-test-cassandra-failure-scenarios)
- [146: How do you choose between Cassandra, DynamoDB and ScyllaDB?](#146-how-do-you-choose-between-cassandra-dynamodb-and-scylladb)
- [147: How do you capture changes from Cassandra for downstream systems?](#147-how-do-you-capture-changes-from-cassandra-for-downstream-systems)
- [148: How do you evolve a schema shared by many services?](#148-how-do-you-evolve-a-schema-shared-by-many-services)
- [149: How do you handle GDPR deletion in Cassandra?](#149-how-do-you-handle-gdpr-deletion-in-cassandra)
- [150: How would you debug a p99 read latency spike in production?](#150-how-would-you-debug-a-p99-read-latency-spike-in-production)

---

# Easy Questions (1-50)

## 1: What is Apache Cassandra and what kind of system is it?

Apache Cassandra is a distributed, open source NoSQL database built for large write volumes and high availability. Every node in a cluster is equal (there is no primary or leader), data is spread across nodes automatically, and the cluster keeps serving requests when machines fail. It is a good fit when you need to scale writes across many machines and can accept a data model designed around known queries.

## 2: What is a wide-column store and how does it differ from a relational database?

A wide-column store groups data into partitions. Each partition is a set of rows that share a partition key, and the rows inside it are sorted by clustering columns. A row can have a different set of columns from another row in the same table, and the table has no fixed join model. A relational database normalizes data into many tables and joins them at query time. Cassandra does the opposite: you store data in the shape each query needs and accept duplicated data.

## 3: When should you choose Cassandra over PostgreSQL or MongoDB?

Choose Cassandra when you need very high write throughput, predictable latency at scale, multi-datacenter active-active replication and no single point of failure. Access patterns should be known in advance, such as "get the last 100 events for device X". PostgreSQL is a better choice for ad hoc queries, joins, complex transactions and moderate data sizes. MongoDB suits flexible documents with secondary indexes and rich querying, while Cassandra suits fixed query patterns at huge scale.

## 4: When is Cassandra a poor fit?

Cassandra is a poor fit when you need joins, aggregations across the whole dataset, ad hoc reporting, frequent changes to query patterns, strong multi-row transactions as the default, or a small dataset that a single relational instance handles easily. Teams that try to use it like a relational database usually end up with slow queries, heavy use of `ALLOW FILTERING` and operational pain.

## 5: What is a keyspace and how does it relate to replication?

A keyspace is the top-level container for tables, similar to a schema or database in other systems. Replication is configured per keyspace: you pick a replication strategy and the replication factor for each datacenter. All tables inside a keyspace share those replication settings.

```cql
CREATE KEYSPACE IF NOT EXISTS shop
WITH replication = {
  'class': 'NetworkTopologyStrategy',
  'dc_east': 3,
  'dc_west': 3
};
```

## 6: What is a table in Cassandra and how is its data laid out?

A table holds rows grouped into partitions. On disk, each partition is stored together and sorted by its clustering columns, so reading a single partition is cheap. Rows are identified by the primary key, which is the partition key plus any clustering columns. The table definition does not describe every column of every row, because only the columns a row actually uses are stored.

## 7: What is a partition and why does it matter for design?

A partition is all the rows that share the same partition key value. It is the unit of distribution, replication and locking-free reads, so Cassandra places each partition on a set of replica nodes. A query that reads one partition hits a small set of nodes. A query that spans many partitions has to contact many nodes, which is much slower. Partition size and distribution therefore drive most design decisions.

## 8: What is a partition key and how does Cassandra use it?

The partition key is the first part of the primary key, and it decides which partition a row belongs to. Cassandra hashes the partition key to a token, and the token decides which nodes store the partition. Queries must supply the full partition key (with `=` or `IN`) unless you use an index, because that is how Cassandra finds the right nodes without scanning the cluster.

## 9: What is a clustering column and what does it do?

Clustering columns come after the partition key in the primary key. They define the sort order of rows inside a partition and make range queries on those columns efficient. For example, a `clustering column` on `event_time` lets you ask for the latest events for one device without reading the rest of that device's data.

## 10: What is a primary key in Cassandra?

The primary key is the partition key plus optional clustering columns. It uniquely identifies a row. In CQL the first group of columns in `PRIMARY KEY` is the partition key, and the rest are clustering columns. The order matters: changing it changes both how data is distributed and how it is sorted.

```cql
CREATE TABLE device_readings (
  device_id uuid,
  reading_time timestamp,
  value double,
  PRIMARY KEY ((device_id), reading_time)
) WITH CLUSTERING ORDER BY (reading_time DESC);
```

## 11: What is a composite partition key?

A composite partition key uses two or more columns as the partition key. Wrap them in an extra set of parentheses so Cassandra knows which columns form the partition key and which are clustering columns. Composite keys are useful for bounding partition size, for example by splitting a device's data into one partition per device per day.

```cql
PRIMARY KEY ((device_id, day), reading_time)
```

## 12: Why does Cassandra have no joins and what do you do instead?

Joins would need data from many partitions on many nodes, which makes latency unpredictable. Cassandra pushes that cost to write time. You store the same data in multiple tables, each keyed for one query, and keep them in sync in the application or through a change data capture pipeline. Reads then touch one partition in one table.

## 13: What is query-first data modeling?

Query-first modeling starts from the list of queries the application must answer, then designs one table per query. Each table's partition key matches the equality filter of its query, and its clustering columns match the sort or range filter. This is the central design habit in Cassandra. Designing tables from entities first, as in a relational schema, is the most common mistake new teams make.

## 14: What is denormalization in Cassandra and why is it expected?

Denormalization means storing the same fact in more than one place so each read is a single-partition lookup. In Cassandra this is normal, not a smell. The costs are extra writes, more storage and the need to keep copies consistent. Teams usually accept those costs because reads at scale stay fast and predictable.

## 15: What is the token ring?

Cassandra arranges its token space as a ring. Each node owns one or more ranges of tokens on that ring. To store a row, Cassandra hashes its partition key to a token and finds the node that owns that position. The ring has no central coordinator, so any node can find the owner of any token from its own copy of the ring metadata.

## 16: What is a token and how is it computed from a partition key?

A token is a signed 64-bit number produced by a partitioner from the partition key. The default `Murmur3Partitioner` hashes the key with the Murmur3 algorithm and gives a value in the range from -2^63 to 2^63 - 1. Because the hash spreads keys evenly, data spreads evenly across nodes, as long as the partition keys themselves have enough variety.

## 17: What is consistent hashing and why does Cassandra use it?

Consistent hashing maps both keys and nodes onto the same ring, so a key belongs to the next node clockwise. When a node joins or leaves, only the ranges next to it move, instead of nearly all keys as with simple modulo hashing. Cassandra uses this to add capacity with limited data movement. Each node's share of the ring is then sized by its token ranges.

## 18: What are vnodes and why use them?

Virtual nodes split each physical node's share of the ring into many small token ranges. The `num_tokens` setting controls how many (16 is a common default in 4.x and 5.x). Vnodes make data distribution more even, let a joining node stream from many peers in parallel, and remove the need to calculate tokens by hand. The trade-off is more streaming and repair bookkeeping per node.

## 19: What is a replication factor?

The replication factor is the number of copies of each partition kept in the cluster. With replication factor 3, every partition lives on three different nodes. Replication factor is set per keyspace and per datacenter. A replication factor of 3 is the most common choice because it lets you tolerate one node failure while still reaching quorum.

## 20: What is the difference between SimpleStrategy and NetworkTopologyStrategy?

`SimpleStrategy` places replicas on consecutive nodes around the ring with no awareness of datacenters or racks. It is fine for a single-datacenter test cluster. `NetworkTopologyStrategy` takes a replication factor per datacenter and places replicas across racks where it can, so one rack failure does not lose all copies. Use `NetworkTopologyStrategy` for every production keyspace, even with one datacenter.

## 21: What is a coordinator node?

The coordinator is the node a client connects to for a request. It is not the node that owns the data. The coordinator hashes the partition key, finds the replicas, sends the read or write to them, waits for the number of responses the consistency level requires and returns the result. Any node can act as coordinator, which is why client drivers spread requests across the cluster.

## 22: What is a consistency level?

A consistency level is the number of replicas that must answer a request before Cassandra reports success. Common values are `ONE`, `QUORUM`, `LOCAL_QUORUM`, `EACH_QUORUM` and `ALL`. A lower level gives lower latency and more availability, while a higher level gives stronger consistency. The consistency level is set per request, so one application can mix levels for different queries.

## 23: What is a quorum and how is it calculated?

A quorum is a majority of replicas: `floor(RF / 2) + 1`. With replication factor 3 a quorum is 2 replicas, and with 5 it is 3. `QUORUM` is the quorum across all datacenters, and `LOCAL_QUORUM` is the quorum inside the coordinator's datacenter. With one node down in a 3-replica cluster, `QUORUM` still works, which is why it is a common default.

## 24: Is Cassandra eventually consistent?

By default, reads and writes are tunable, so a single request can be strongly consistent or eventually consistent. With a consistency level where read replicas plus write replicas exceed the replication factor, reads see the latest acknowledged write. With weaker levels, replicas may briefly disagree, and repair mechanisms bring them back in line. Stating this precisely matters in interviews: consistency is a per-query choice, not a database-wide property.

## 25: What is gossip and what is it used for?

Gossip is the peer-to-peer protocol nodes use every second to exchange state about themselves and each other, such as their status, tokens, schema version and load. It is how the cluster learns about joins, leaves and failures without a central registry. Failure detection uses the same messages, with an accrual detector that estimates how likely a peer is down.

## 26: What is a seed node?

A seed node is a node listed in the configuration that new nodes contact first to learn about the rest of the cluster. Seeds are not special after startup and do not hold extra data. You normally pick a few nodes per datacenter as seeds. Using too many seeds slows gossip, and treating seeds as the only entry point is a common misunderstanding: any running node can serve as a contact point once a node has joined.

## 27: What is the commit log?

The commit log is an append-only file on each node where every write is recorded before it is acknowledged. If the node crashes, Cassandra replays the commit log at startup to rebuild the memtables that were not yet flushed. It turns random writes into fast sequential appends. Commit log sync mode (periodic or batch) controls the trade-off between durability and latency.

## 28: What is a memtable?

A memtable is the in-memory, sorted structure that holds recent writes for a table. Writes go to the memtable after the commit log. When a memtable reaches its size limit, or when a flush is triggered, Cassandra writes it to disk as an SSTable and discards the matching commit log segments. Reads check memtables as well as SSTables, so recent data is visible immediately.

## 29: What is an SSTable?

An SSTable (sorted string table) is an immutable file on disk that holds data flushed from memtables. Each SSTable stores partitions sorted by token and rows sorted by clustering columns. Because files never change in place, updates and deletes are new records with newer timestamps, and compaction later merges files and removes old versions. Each SSTable has companion files such as a Bloom filter, an index and statistics.

## 30: What is a tombstone?

A tombstone is a marker that records a deletion. Cassandra cannot erase data from immutable SSTables right away, so a delete writes a tombstone with a timestamp. Reads merge the tombstone with older values and hide the deleted data. Tombstones remain until `gc_grace_seconds` has passed and compaction removes them. Too many tombstones in one partition slow reads a lot, which is one of the most common production problems with Cassandra.

## 31: What is TTL and how does it relate to tombstones?

TTL (time to live) sets an expiry on a cell or row so that it disappears after a given number of seconds. When the TTL passes, the data becomes a tombstone, and it is removed during compaction. TTL is useful for session data or retained events, but expired data still creates tombstones, so it needs a compaction strategy and table design that match the expiry pattern.

```cql
INSERT INTO sessions (session_id, user_id, created_at)
VALUES (uuid(), uuid(), toTimestamp(now()))
USING TTL 86400;
```

## 32: Are INSERT and UPDATE different in Cassandra?

No. Both write a row or cell with a timestamp, and both behave as upserts: if the primary key exists, the new values replace the old ones, and if it does not, a new row is created. `INSERT` can also write a whole row, while `UPDATE` changes only the named columns. Because of this, you cannot use the difference between them to detect existing rows. Use `IF NOT EXISTS` for that, with its LWT cost.

## 33: What is a counter column and what are its limits?

A counter column stores a number that you increment or decrement with `UPDATE ... SET hits = hits + 1`. Counters are useful for approximate page views or rate tracking. They are not idempotent, so retrying a failed increment can count twice, and they cannot be used in the same table as non-counter columns other than the primary key. Counter tables also cannot be inserted or deleted with a plain `INSERT`.

```cql
CREATE TABLE page_views (
  page text PRIMARY KEY,
  views counter
);

UPDATE page_views SET views = views + 1 WHERE page = '/pricing';
```

## 34: What are collection types and why should you keep them small?

Cassandra supports `list`, `set` and `map` columns. Each collection is stored as one cell inside the row, so a large collection makes the whole row large. Reading or updating it touches all its items, and map or list updates can create many tombstones. Keep collections small and bounded, such as a few dozen tags, and use clustering rows instead when the number of items can grow.

## 35: What is a user-defined type and when is it useful?

A user-defined type (UDT) is a named group of fields that you can use as a column type, including inside collections. It is useful for keeping related fields together, such as an address, without creating a separate table. UDTs are stored as a single cell, so the same size rules as collections apply. Changing a UDT in a live system needs care because it affects every table that uses it.

## 36: What is a static column?

A static column has one value per partition rather than one value per row. It is declared without being part of the clustering key and is shared by all rows in the partition. For example, a `static` column for the device name can live next to per-reading rows. Static columns avoid repeating shared data, but they are only available through queries that read the partition.

```cql
CREATE TABLE device_readings (
  device_id uuid,
  device_name text static,
  reading_time timestamp,
  value double,
  PRIMARY KEY ((device_id), reading_time)
);
```

## 37: What is nodetool?

`nodetool` is the command-line tool for operating a Cassandra node. It runs against a node's JMX interface and covers status checks (`nodetool status`), repair (`nodetool repair`), compaction (`nodetool compact`), snapshots, decommission, cluster information and table statistics (`nodetool tablestats`). Most day-to-day operations start with `nodetool`, so knowing its main subcommands is a basic expectation.

## 38: What is cqlsh?

`cqlsh` is the interactive command-line shell for CQL. It lets you create keyspaces and tables, run queries and inspect schema with `DESCRIBE`. It is handy for debugging and for one-off changes, but production applications should use a driver, not `cqlsh`. Keep credentials and TLS settings out of shell history when you use it against shared clusters.

## 39: What is CQL and how does it differ from SQL?

CQL (Cassandra Query Language) looks like SQL with `SELECT`, `INSERT`, `UPDATE` and `DELETE`, but it does not support joins, subqueries, `GROUP BY` on anything except partition or clustering columns, or arbitrary `WHERE` clauses. Every query must include the partition key with equality or `IN`, and clustering columns can be filtered only in order. CQL also has no transactions across arbitrary rows, except through LWT and Accord.

## 40: What does ALLOW FILTERING do and why should you avoid it?

`ALLOW FILTERING` lets Cassandra run a query that is not supported by the table's key design. Cassandra then reads many partitions or scans many rows and filters them, which is slow and can overload the cluster. It is acceptable for small, admin-only queries on small tables. In production, design a table or index that serves the query directly instead.

## 41: What is a secondary index and why is it limited?

A secondary index in Cassandra indexes a non-key column so you can filter by it. The legacy index implementation builds a hidden table per index and queries it on every node, which works well only for low-cardinality columns with small partitions. High-cardinality columns hit every node and perform poorly. Since Cassandra 5.0, Storage-Attached Indexes (SAI) are the recommended replacement for most of these cases.

## 42: What is a materialized view in Cassandra?

A materialized view is a table that Cassandra keeps in sync with a base table, with a different partition key. It was meant to remove the manual dual writes for query tables. In practice the implementation has had consistency and performance problems, and the community generally advises against it for production. The common alternative is to write to each query table from the application or a CDC pipeline.

## 43: What is a row-level TTL and how do you set a default for a table?

You can set a default TTL on a table with `default_time_to_live`, so every row written without its own TTL expires after that time. Individual inserts can override it with `USING TTL`. Row-level TTL is common for time-limited data such as cache-like tables, and it works best combined with time window compaction because expired data then drops off in whole SSTables.

```cql
CREATE TABLE login_attempts (
  user_id uuid,
  attempted_at timestamp,
  ip text,
  PRIMARY KEY ((user_id), attempted_at)
) WITH default_time_to_live = 604800;
```

## 44: What is the difference between a partitioner and a snitch?

The partitioner decides how a partition key becomes a token, so it decides data placement on the ring. The default is `Murmur3Partitioner`. The snitch tells Cassandra the topology of the cluster, which datacenter and rack each node belongs to, so replicas can be spread across racks and reads can prefer nearby replicas. A wrong snitch configuration is a common source of uneven replica placement.

## 45: What are datacenters and racks in Cassandra topology?

A datacenter is a group of nodes that are close together and usually replicate to each other with low latency. A rack is a group of nodes that share a failure domain, such as a power supply or a switch. Cassandra uses this information through the snitch and `NetworkTopologyStrategy` so replicas are placed in different racks and datacenters, and reads can use local replicas.

## 46: What is hinted handoff?

Hinted handoff is a short-term repair mechanism. When a replica is down during a write, the coordinator stores a hint and replays it when the replica returns. This narrows the gap for short outages without needing a full repair. Hints expire after `max_hint_window`, so a node down for longer than that needs a repair to catch up. Hints also add load while the replica is recovering.

## 47: What is read repair?

Read repair fixes stale replicas during reads. When the coordinator compares responses from several replicas and sees a difference, it sends the newest data to the stale replicas. Read repair happens for some reads automatically, depending on table settings. It helps keep frequently read data consistent, but it does not repair data that is never read, so it is not a replacement for regular repair.

## 48: What is anti-entropy repair?

Anti-entropy repair compares replicas for the data they should share and streams differences between them. You run it with `nodetool repair`, usually as a scheduled job, so that every replica eventually sees every write. It is what makes deleted data eventually go away everywhere before `gc_grace_seconds` runs out. Missing repairs for longer than that window can cause deleted data to come back.

## 49: How do you connect to Cassandra from Node.js?

The `cassandra-driver` package provides the `Client` class. Create one client per application, point it at a few contact points in the local datacenter and name that datacenter, then connect once at startup and reuse it for all requests.

```javascript
const { Client } = require("cassandra-driver");

const client = new Client({
  contactPoints: ["10.0.0.11", "10.0.0.12"],
  localDataCenter: "dc_east",
  keyspace: "shop",
});

async function start() {
  await client.connect();
}
```

## 50: What is a prepared statement and why use it?

A prepared statement is a query that the cluster parses and caches once, then reuses with bound parameters. It saves parsing work on every request and protects against injection because values are sent separately from the query text. The Node.js driver uses preparation when you pass `{ prepare: true }`. Prepared statements are the default choice for any query that runs often.

```javascript
const query = "SELECT * FROM shop.orders WHERE customer_id = ?";
const result = await client.execute(query, [customerId], { prepare: true });
```

# Moderate Questions (51-100)

## 51: How do you design a table for "get a customer's orders by date"?

Start from the query: an equality on the customer and a range or sort on the order date. Put `customer_id` in the partition key and `order_date` (with `DESC` if newest first is the common case) in the clustering columns. The query then reads one partition with a bounded range, which is fast. Add the order ID as a final clustering column so rows with the same date stay unique.

```cql
CREATE TABLE orders_by_customer (
  customer_id uuid,
  order_date date,
  order_id timeuuid,
  total decimal,
  status text,
  PRIMARY KEY ((customer_id), order_date, order_id)
) WITH CLUSTERING ORDER BY (order_date DESC, order_id DESC);
```

## 52: How do you pick a partition key that avoids hot partitions?

A good partition key has high cardinality and spreads writes evenly. Low-cardinality keys such as `country` or `status` put almost all traffic on a few partitions and therefore a few replica sets. Check the expected write rate per key, not just the number of distinct keys. If one key gets much more traffic than the rest, split it with a bucket, as described in the next questions.

## 53: How big should a partition be?

Keep partitions bounded. A common guideline is under 100 MB and under about 100,000 rows, with the number of cells kept well under the hard limit of about two billion. Large partitions slow reads, make compaction and repair heavier and can cause GC pressure. Measure with `nodetool tablehistograms` and the partition size warnings in the logs, and fix the model when partitions keep growing.

## 54: How do you use time bucketing for time series data?

Add a time bucket, such as the day or hour, to the partition key so a partition stops growing forever. The application computes the bucket from the event time and includes it in every query. Range reads across buckets become a small loop over the buckets in the requested window, which is cheap when the window is short. Choose the bucket so the typical partition holds a manageable number of rows.

```cql
CREATE TABLE sensor_readings (
  sensor_id uuid,
  day date,
  reading_time timestamp,
  value double,
  PRIMARY KEY ((sensor_id, day), reading_time)
) WITH CLUSTERING ORDER BY (reading_time DESC);
```

## 55: How do you model a sensor time series with the newest readings first?

Use a clustering column on the timestamp and set `CLUSTERING ORDER BY ... DESC`. Cassandra then stores the newest rows first in each partition, so "latest 100 readings" reads from the front of the partition with `LIMIT 100`, without scanning old data. The sort order is fixed when the table is created, so decide it up front.

## 56: How do you design a per-user message inbox?

Use a table keyed by recipient, with the message time (or a timeuuid) as the clustering column and newest first. Each message is written once per recipient, which means a group message fans out to one row per member. Read the inbox with a single-partition query and a `LIMIT`. For paging, use the last timeuuid as the cursor, or the driver's page state for simple paging.

```cql
CREATE TABLE inbox_by_user (
  user_id uuid,
  message_id timeuuid,
  sender_id uuid,
  body text,
  PRIMARY KEY ((user_id), message_id)
) WITH CLUSTERING ORDER BY (message_id DESC);
```

## 57: How do you model chat message history for many conversations?

Use the conversation ID as the partition key, combined with a time bucket for very active conversations, and the message timeuuid as the clustering column. This keeps all messages of a conversation together for fast history reads. Store a separate per-user index of conversations, such as `conversations_by_user`, so the app can list a user's chats. Avoid one partition per user for all their chats, because active users would grow huge partitions.

## 58: How do you serve "last N items" efficiently?

Make the newest items the first rows of a partition by using `DESC` clustering order, then query with `LIMIT N` on that partition. Cassandra stops reading after N rows, so the cost depends on N, not on how much history exists. Combine this with a bucket if the total history per key is unbounded, so the query reads from only the current bucket and then the previous one if it needs more.

## 59: How do you model a many-to-many relationship?

Model it as two tables that answer the two directions of the question. For example, `courses_by_student` and `students_by_course`. Each relationship is written to both tables, using a batch or the application to keep them aligned. This is the standard pattern: the duplicated data is small, and each direction is a single-partition read.

## 60: When should you use batches?

Use a batch to write several rows that must succeed or fail together, most commonly to keep two query tables in sync for the same partition. A logged batch guarantees the statements eventually apply, at the cost of a batch log write. Large batches across many partitions are an anti-pattern because they put load on one coordinator and slow everything down. They are a consistency tool, not a bulk-loading tool.

## 61: What is the difference between a logged batch and an unlogged batch?

A logged batch first writes the statements to a batch log on two other replicas, so all statements eventually apply even if the coordinator fails. An unlogged batch skips that step, which is faster but gives no atomicity across failures. Use logged batches when atomicity across rows is needed. Use unlogged batches only when all statements share one partition, because then they are applied as a single write.

```javascript
const queries = [
  {
    query:
      "INSERT INTO orders_by_customer (customer_id, order_date, order_id, total, status) VALUES (?, ?, ?, ?, ?)",
    params: [customerId, orderDate, orderId, total, "new"],
  },
  {
    query:
      "INSERT INTO orders_by_id (order_id, customer_id, total, status) VALUES (?, ?, ?, ?)",
    params: [orderId, customerId, total, "new"],
  },
];

await client.batch(queries, { prepare: true, logged: true });
```

## 62: How do you set a consistency level in the Node.js driver?

Pass the consistency in the execution options. The driver exposes the levels through `types.consistencies`. You can set a default on the client and override it per query. Use a stronger level for writes that must not be lost and a weaker level for cheap reads that can tolerate staleness.

```javascript
const { types } = require("cassandra-driver");

await client.execute(
  "UPDATE accounts SET balance = ? WHERE account_id = ?",
  [newBalance, accountId],
  { prepare: true, consistency: types.consistencies.localQuorum },
);
```

## 63: How do you page through a large result in the Node.js driver?

Use the `fetchSize` option to set the page size, then read `result.pageState` and pass it back as the `pageState` option to get the next page. When `pageState` is `null`, you have reached the end. Paging keeps memory bounded and avoids one huge response. Store the page state in your API response if you need stateless paging, and treat it as an opaque value.

```javascript
let pageState;
do {
  const result = await client.execute(
    "SELECT * FROM inbox_by_user WHERE user_id = ?",
    [userId],
    { prepare: true, fetchSize: 50, pageState },
  );
  pageState = result.pageState;
  // handle result.rows
} while (pageState);
```

## 64: How do you choose a consistency level for a read-heavy workload with RF 3?

Within one datacenter, `LOCAL_ONE` gives the lowest latency for reads that can be slightly stale, such as a product catalog. `LOCAL_QUORUM` for both reads and writes gives strong per-datacenter consistency because the read and write sets overlap. Measure the cost of each choice under load, and remember that stronger levels wait on more replicas, so tail latency grows when a replica is slow.

## 65: Why is LOCAL_QUORUM preferred in multi-datacenter clusters?

`QUORUM` counts replicas across all datacenters, so every request waits for a cross-region round trip. `LOCAL_QUORUM` counts only the coordinator's datacenter, so the request stays local and fast. Replication to the remote datacenter still happens asynchronously. Use `LOCAL_QUORUM` for most traffic and reserve `EACH_QUORUM` for rare cases that need every datacenter to agree before success.

## 66: How do quorum reads and writes give strong consistency?

If the write set and the read set always overlap, a read sees the latest acknowledged write. This holds when R + W is greater than N (the replication factor). With N = 3, using QUORUM (2) for writes and QUORUM (2) for reads gives 4, which is greater than 3, so at least one replica in the read set has the newest value. The timestamp on each cell then picks the newest version when replicas differ.

## 67: What is a lightweight transaction and what does it cost?

A lightweight transaction (LWT) is a conditional write, such as `IF NOT EXISTS` or `IF balance = ?`, that Cassandra checks with a Paxos round among replicas. It gives linearizable behavior for one partition. The cost is several extra round trips, so LWTs are several times slower than normal writes. Use them for the few operations that need a check-and-set, not for every write.

## 68: How do you enforce a unique username with Cassandra?

Write the username row with `IF NOT EXISTS`. If the result shows `[applied] = false`, the name is taken. Use a separate table keyed by username so the uniqueness check and the lookup hit the same partition. Check the `[applied]` column in every case, because a failed condition is not a database error.

```cql
INSERT INTO users_by_username (username, user_id)
VALUES ('alice', 5f1e7a2e-0c3a-4d1e-9d6b-1d8f1a2b3c4d)
IF NOT EXISTS;
```

## 69: How do you do compare-and-set for optimistic concurrency?

Store a version or a balance column and update it only when it still has the value you read. Use `UPDATE ... IF version = ?` and retry on conflict. This pattern avoids locks and works well for inventory and counters that must not go negative. Keep the condition on the same partition, because LWT conditions cannot span partitions in the classic implementation.

## 70: How do LWTs differ from Accord transactions in Cassandra 5.0?

LWTs are single-partition conditional writes built on Paxos, and each one is a separate round. Accord is the transaction protocol added in Cassandra 5.0, which allows multi-statement transactions that can span multiple partitions and tables, using `BEGIN TRANSACTION ... COMMIT TRANSACTION`. Accord is newer and has its own operational and performance characteristics, so check the current documentation and benchmark it for your workload before you rely on it.

## 71: How does a write travel through the cluster?

The client sends the write to any coordinator. The coordinator hashes the partition key, sends the mutation to all replicas (not just the number needed for the consistency level), and waits for the required acknowledgements. Each replica writes to its commit log and memtable and then acknowledges. If a replica is down, the coordinator stores a hint for it. Writes go to all replicas, so the consistency level only controls how many must answer before success.

## 72: How does a read use bloom filters and indexes?

For each SSTable, Cassandra first checks a Bloom filter kept in memory. If the filter says the partition is definitely absent, Cassandra skips that file. Otherwise it uses the partition index and summary to find the data offset. The coordinator merges the results from memtables and SSTables by timestamp. Many SSTables for one partition make reads slower, which is why compaction matters for reads.

## 73: What are the main compaction strategies?

Compaction merges SSTables to remove overwritten and expired data and to limit the number of files a read must check. `SizeTieredCompactionStrategy` (STCS) is the default and suits write-heavy tables with few updates. `LeveledCompactionStrategy` (LCS) bounds read amplification and suits update-heavy tables. `TimeWindowCompactionStrategy` (TWCS) suits time series with TTL. Cassandra 5.0 also offers the Unified Compaction Strategy (UCS), which covers many of these cases with one configuration.

## 74: When should you use TimeWindowCompactionStrategy?

Use TWCS for time series data written in time order and expired with a TTL or deleted by age. TWCS groups SSTables by a time window, such as one day, and compacts each window separately. When a window fully expires, Cassandra drops its whole SSTable without rewriting data. Avoid it for data that receives updates to old partitions, because those updates spread across windows and slow compaction.

```cql
CREATE TABLE metrics (
  metric_id uuid,
  ts timestamp,
  value double,
  PRIMARY KEY ((metric_id), ts)
) WITH CLUSTERING ORDER BY (ts DESC)
  AND compaction = {
    'class': 'TimeWindowCompactionStrategy',
    'compaction_window_unit': 'DAYS',
    'compaction_window_size': 1
  }
  AND default_time_to_live = 2592000;
```

## 75: When should you use LeveledCompactionStrategy?

Use LCS for tables with frequent updates or deletes and read latency targets that matter more than write cost. LCS keeps most partitions in one SSTable per level, so a read usually touches few files. The trade-off is heavier write amplification, because data is rewritten as it moves between levels. Do not pick it for append-only, write-heavy time series, where STCS or TWCS is cheaper.

## 76: What is the Unified Compaction Strategy?

The Unified Compaction Strategy (UCS) is the compaction strategy introduced in Cassandra 5.0 that can behave like tiered, leveled or time-window compaction depending on its scaling parameters. It sizes shards and levels from the observed data, which makes it a reasonable default for mixed workloads. Teams migrating from STCS or LCS should read the current guidance on switching strategies and test the effect on write amplification and read latency first.

## 77: How do tombstones hurt reads, and how do you detect them?

A read has to scan tombstones along with live data, so a partition with millions of deleted cells is slow to read even if few rows are alive. Cassandra logs a warning and fails the query once a read crosses `tombstone_warn_threshold` and `tombstone_failure_threshold`. Watch the `TombstoneScannedHistogram` metric and the warnings in the logs. The fix is usually to change the table design, not to tune the threshold.

## 78: How do you avoid tombstone buildup in a queue-like table?

A queue that inserts and deletes from the front of one partition builds a tombstone range that reads must skip every time. Avoid deleting from the front of a hot partition. Use time buckets so old buckets are dropped whole, or use TTL with TWCS, or switch to a table where each item has its own partition. Keep the number of live items per partition small, so the scan skips few tombstones.

## 79: What is the difference between deleting a column and deleting a row?

Deleting a row with `DELETE FROM table WHERE pk = ? AND ck = ?` writes a row tombstone that covers all its cells. Deleting only some columns writes cell tombstones for those columns. A range delete on clustering columns writes one tombstone that covers the range, which is cheaper than many row deletes. Prefer range deletes for bulk removal inside a partition, and be aware that all of these add to tombstone counts.

```cql
DELETE FROM sensor_readings
WHERE sensor_id = 2a1f7c1e-6b1d-4a3e-9c52-7f0e3d0b8a11
  AND day = '2026-12-01'
  AND reading_time < '2026-12-01 12:00:00+0000';
```

## 80: What is gc_grace_seconds and how does it relate to repair?

`gc_grace_seconds` is how long a tombstone is kept before compaction may remove it. The default is 10 days. The window exists so that every replica can receive the deletion through repair before the tombstone disappears. If a node stays away longer than the window and misses the tombstone, deleted data can come back. Set it to comfortably longer than your repair interval.

## 81: How does the driver choose which node to send a request to?

The load balancing policy inside the driver picks the coordinator. The default `DCAwareRoundRobinPolicy` prefers nodes in the local datacenter. `TokenAwarePolicy` wraps it and sends a request to a replica that owns the partition, which avoids an extra hop through a non-owner coordinator. It works only for prepared statements or when the routing key is known. Use both together for latency-sensitive services.

## 82: How do you set up a multi-datacenter cluster?

Set each node's snitch so it reports its datacenter and rack, usually `GossipingPropertyFileSnitch`. Create keyspaces with `NetworkTopologyStrategy` and a replication factor per datacenter. Start the new datacenter's nodes with the existing cluster's seeds, let them join, then run `nodetool rebuild` in the new datacenter to stream data from an existing one. Point clients at the local datacenter and set `localDataCenter` in the driver.

## 83: How do you add a new datacenter to a running cluster?

First update the keyspace to add the new datacenter with a replication factor, so writes start going there. Bring up the new nodes and let them join. Then run `nodetool rebuild -- <existing-dc>` on each new node so it streams its share of the data from an existing datacenter. Only after rebuild finishes should you move reads to the new datacenter. Skipping the rebuild step gives empty replicas that return stale or missing data.

## 84: How do you add and remove nodes safely?

Add nodes one at a time, and wait until each one reports `UN` (up and normal) in `nodetool status` before starting the next. Bootstrap streams data to the new node automatically. To remove a healthy node, run `nodetool decommission` on it so it streams its data away first. Use `nodetool removenode` only for dead nodes, because it does not give the data a clean hand-off. Always check disk and network headroom before each operation.

## 85: How often should you run repair?

Run repair often enough that every replica gets every deletion within `gc_grace_seconds`, which is usually weekly for most clusters. Tools such as Reaper schedule repairs across the cluster in small pieces so they do not overload nodes. Use incremental repair where your version and workload support it. Repair is a background maintenance job, so monitor how long it takes and keep it from overlapping with heavy compaction.

## 86: How do you back up and restore a Cassandra cluster?

Take snapshots with `nodetool snapshot` on each node, which creates hard links to the current SSTables and costs almost no time. Enable incremental backups to capture new SSTables as they are flushed. Copy snapshots off the node to object storage. To restore, rebuild the schema, load SSTables into the right node directories and run `nodetool refresh` or a bulk loader. Test the restore on a real cluster, because a backup you have never restored is not proven.

## 87: What metrics do you watch in a Cassandra cluster?

Watch read and write latency (p99 and p999), pending and completed compactions, the number of SSTables per read, tombstones scanned per read, dropped messages (`MUTATION`, `READ`), hinted handoff backlog, heap and GC pauses, disk usage and repair status. Alert on rising dropped messages and compaction backlog first, because they often come before latency problems show up for users.

## 88: How do you find a slow query?

Start with the table metrics: `nodetool tablehistograms` shows partition size, cells per read and SSTables per read for each table. Check the driver and server logs for tombstone and large partition warnings. Use `TRACING ON` in `cqlsh` for a single query to see each step and the time it took. Most slow queries turn out to be large partitions, many SSTables or many tombstones, so check those before tuning anything else.

## 89: What do nodetool tablestats and tablehistograms show?

`nodetool tablestats` (formerly `cfstats`) shows per-table numbers: read and write counts and latency, SSTable count, live and total disk space, and memtable use. `nodetool tablehistograms` shows distributions for one table: partition size, cell count and the number of SSTables and tombstones touched per read. Use the stats to spot a table that is growing too fast, and the histograms to spot partitions that are too large.

## 90: How do you change a schema safely in a live cluster?

Schema changes propagate through gossip and need schema agreement across the cluster. Make one change at a time, check `nodetool describecluster` for schema agreement, and avoid changing a partition key or clustering order, because Cassandra cannot change them in place. For those, create a new table, dual-write, backfill and switch reads. Keep schema changes in version control and apply them through a migration tool.

## 91: When should you add a cache in front of Cassandra?

Cassandra is fast for single-partition reads, but a hot key read thousands of times a second still costs replica time and network hops. Add a cache such as Redis for data that is read far more often than it changes and can be stale for a short period. Keep Cassandra as the system of record, and set cache TTLs that match how long staleness is acceptable. A cache does not fix a bad partition key, so solve that first.

## 92: How do you build a counter-based rate limiter or view counter?

For approximate counts, use a counter table keyed by the item and a time bucket, and increment with `UPDATE ... SET count = count + 1`. Counter increments are not idempotent, so a retried increment can count twice, which is acceptable for analytics and not for billing. For rate limiting, a fixed window per bucket is simple, but a token bucket is more accurate and usually lives in Redis, where atomic scripts are easier to write.

## 93: How do you design a user activity feed?

Choose between fan-out on write and fan-out on read. Fan-out on write copies each post into every follower's feed table when it is created. Reads are one partition query, but writes scale with the number of followers, so use it when most users have few followers. Fan-out on read stores posts once and merges followees' posts at read time, which suits accounts with huge follower counts. Many systems combine both.

## 94: What are Storage-Attached Indexes (SAI) in Cassandra 5.0?

SAI is the index implementation introduced in Cassandra 5.0. It stores index data alongside each SSTable, so it is built and dropped per SSTable and scales far better than the legacy secondary index. You can create it on regular, clustering and collection columns, and combine several SAI indexes in one query. SAI supports range and equality filters, and it is the current recommended way to filter on non-key columns.

```cql
CREATE TABLE users (
  user_id uuid PRIMARY KEY,
  email text,
  country text,
  signup_date date
);

CREATE CUSTOM INDEX users_country_sai ON users (country) USING 'StorageAttachedIndex';
CREATE CUSTOM INDEX users_signup_sai ON users (signup_date) USING 'StorageAttachedIndex';

SELECT * FROM users WHERE country = 'GE' AND signup_date > '2026-01-01';
```

## 95: How do SAI indexes differ from legacy secondary indexes?

Legacy secondary indexes store index entries in a hidden table, and a query fans out to every node, which hurts on large clusters. SAI indexes live with each SSTable and are queried in the same way, so their cost is closer to the cost of reading data. SAI also supports more query types and combines indexes better. Even so, SAI does not replace good key design. Queries that return huge result sets or touch most partitions still need a table designed for them.

## 96: How do you use vector search in Cassandra 5.0?

Cassandra 5.0 added a `vector<float, N>` column type and an SAI index that supports approximate nearest neighbor search. You store an embedding per row, create an SAI index on the vector column with the similarity function you need, and query with `ORDER BY ... ANN OF` a query vector plus `LIMIT`. This lets you keep vectors next to the operational data. Check the current documentation for the exact syntax and supported similarity functions, since they have changed across releases.

```cql
CREATE TABLE products (
  product_id uuid PRIMARY KEY,
  name text,
  embedding vector<float, 384>
);

CREATE CUSTOM INDEX products_embedding_idx ON products (embedding)
  USING 'StorageAttachedIndex'
  WITH OPTIONS = { 'similarity_function': 'COSINE' };

SELECT name FROM products ORDER BY embedding ANN OF ? LIMIT 10;
```

## 97: How should you store large blobs?

Avoid storing large files in Cassandra. Big cells make partitions large, slow compaction and raise memory use during reads. Put the file in object storage such as S3, store the object key and metadata in Cassandra, and serve the file from object storage. If you must store small binary values, keep them well under a few megabytes and in their own table so they do not share partitions with hot data.

## 98: How do you store JSON-like documents in Cassandra?

You can use a UDT for a fixed set of fields, a `map<text, text>` for a small set of flexible attributes, or a `text` column that holds JSON for data that is read and written as a whole. UDTs and maps keep fields queryable and typed, but they have size limits and cannot be indexed as deeply as document stores. Pick the shape based on which fields you need to filter on, because filtering on JSON text is not practical.

## 99: How do you connect the Node.js driver across datacenters safely?

Configure the local datacenter name, a few contact points from that datacenter and the keyspace. Use the default load balancing policy, which keeps traffic local, and set the consistency level to a local level. Pass TLS and credentials through the driver options. Do not list contact points from every datacenter unless you need failover, because that makes startup and failover slower to reason about.

```javascript
const client = new Client({
  contactPoints: ["10.1.0.11", "10.1.0.12"],
  localDataCenter: "dc_east",
  keyspace: "shop",
  credentials: {
    username: process.env.CASSANDRA_USER,
    password: process.env.CASSANDRA_PASSWORD,
  },
});
```

## 100: How do retries and speculative execution work in the driver?

Retry policies decide whether to resend a failed request, for example after a timeout on a read. Retrying a non-idempotent write can duplicate it, so mark idempotent statements with `{ isIdempotent: true }` before the driver retries them. Speculative execution sends the same request to a second coordinator after a delay, which cuts tail latency for reads. Use it only for idempotent reads, because it doubles the load for the requests it duplicates.

# Advanced Questions (101-150)

## 101: Walk through the write path inside one node.

A mutation arrives at the replica. Cassandra appends it to the commit log for durability, then applies it to the memtable for the table, which is a sorted in-memory structure. The write is acknowledged once the commit log sync rule is met. When the memtable fills or a flush is triggered, Cassandra writes it out as a new immutable SSTable and retires the commit log segments that no longer hold unflushed data. Nothing is updated in place, so the write path does only sequential I/O, which is why write throughput stays high.

## 102: How does a read merge data from memtables and SSTables?

The replica collects the partition's cells from the memtable and from every SSTable that might hold it, filtered by Bloom filters and the partition index. Each cell carries a write timestamp, and for each column the newest timestamp wins. Tombstones and TTL expiry are applied in the same merge, so deleted values are hidden. The merged result is returned to the coordinator, which then compares replicas and triggers read repair if they disagree.

## 103: What is inside an SSTable?

An SSTable is a set of component files that share a generation number. The data file holds partitions sorted by token. The partition index maps partition keys to offsets, and a summary of that index is kept in memory to speed up lookups. The Bloom filter file answers "might this partition exist here" quickly. Statistics and compression metadata describe the file, and the table format determines how rows and their indexes are laid out. Newer formats such as the trie-indexed format reduce memory use for these indexes.

## 104: What happens on the ring when a node joins?

The new node picks tokens, either its own vnode tokens or ones assigned by the allocation algorithm, and announces them through gossip. Existing replicas then stream the ranges the new node will own. Streaming runs in parallel from many peers, and the node is in a joining state until the stream completes. Clients are not sent to the node until it is fully normal. Because ranges move in pieces, the impact on each source node stays small.

## 105: How do hints, read repair and anti-entropy repair work together?

Hints handle short outages by replaying missed writes. Read repair fixes differences that the coordinator notices while serving a read. Anti-entropy repair compares whole token ranges and streams the differences. Each covers a different window: hints cover minutes or hours, read repair covers hot data, and repair covers everything, including data that is never read. Together they converge replicas, but only regular repair guarantees that every deletion reaches every replica before its tombstone expires.

## 106: How do Merkle trees help repair?

During repair, each replica builds a Merkle tree over a token range, where each leaf hashes a small slice of partitions. The trees from the replicas are compared from the top down, so only mismatched branches are examined further. Differing slices are then streamed between replicas. This keeps the amount of data sent proportional to the actual differences rather than the size of the range, which is what makes repair practical on large clusters.

## 107: How does Cassandra detect node failures?

Gossip carries heartbeats between nodes, and each node runs a failure detector that uses the phi accrual method. Instead of a fixed timeout, it estimates how unusual the time since the last heartbeat is, based on the history of heartbeats from that peer. When phi crosses the `phi_convict_threshold`, the node is marked down, and coordinators stop sending it requests. Tuning the threshold trades faster detection against false positives under network jitter or GC pauses.

## 108: What happens when a replica fails during a QUORUM write?

With replication factor 3 and QUORUM, the coordinator sends the write to all three replicas and needs two acknowledgements. If one replica is down, the other two still acknowledge and the write succeeds, and a hint is stored for the missing one. If two replicas are down, the write fails with a timeout or unavailable error, and the client does not know whether the write was applied on the one replica that answered. The safe response is to retry with the same timestamp or make the operation idempotent.

## 109: How can timestamp-based conflict resolution lose data?

Cassandra resolves conflicts by comparing write timestamps, and the newest one wins, so the timestamps come from the coordinator or the client. If a node's clock runs ahead, its writes can overwrite newer writes from other nodes even though they happened earlier. Concurrent updates to the same cell are therefore decided by clock order, not by causal order. Keep clocks synchronized with NTP or chrony, let the driver set client timestamps consistently, and design updates so that concurrent writes to one cell are rare or harmless.

## 110: What is write amplification and how do compaction strategies affect it?

Write amplification is the number of bytes written to disk for each byte the application writes. Compaction rewrites data, so the amplification depends on how often data is merged. LCS has the highest write amplification because data moves through levels, but it keeps read amplification low. STCS has lower write amplification but more SSTables per read. TWCS writes each window once and drops whole files, so it is cheapest for expiring time series. Pick a strategy from the read and write ratio, then check the disk and CPU cost in production.

## 111: How do you size a cluster?

Start from the workload: writes and reads per second, average and peak row sizes, and the retention period. Multiply the data size by the replication factor, add headroom for compaction (often 50 percent free space for STCS, less for LCS and UCS), and add room for growth. Then check throughput per node with a benchmark such as `cassandra-stress` or a load test with the real schema. Size for the larger of the storage and throughput estimates, and keep each node at a data size that repair and streaming can handle within your maintenance window.

## 112: Why do wide partitions hurt, and what are the limits?

A wide partition holds many rows or cells. Reads of part of it must still seek through its index and possibly many SSTables. Compaction and repair must process it as one unit, so a single huge partition can stall the work for a whole token range. The hard limits are large (about two billion cells per partition), but the practical limits are much smaller. Use time buckets, composite keys or sharding to keep partitions at a size that compaction and repair handle quickly.

## 113: How do you handle a hot key, such as a celebrity account?

Split the hot key into several partitions by adding a bucket or a random suffix, for example `user_id` plus a shard number from 0 to 9. Writes pick a shard at random or by hash, and reads fan out to all shards and merge the results. This spreads the load across more replicas. Cache the hot reads in front of Cassandra, since sharding writes makes reads more expensive and a cache removes much of that cost.

## 114: How do you design multi-region active-active with local consistency?

Deploy at least three replicas per region in a keyspace with `NetworkTopologyStrategy`. Route each user to the nearest region and use `LOCAL_QUORUM` for reads and writes so requests never wait on another region. Replication to other regions is asynchronous, so a user who moves regions can briefly see older data. Handle conflicts with timestamps and idempotent writes, and make sure failover between regions does not send traffic to a region that has not caught up.

## 115: What happens during a network partition between datacenters?

Each datacenter keeps serving requests with `LOCAL_*` consistency levels, since its replicas are still reachable. Writes destined for the other side are stored as hints, which pile up until the link recovers and may exceed the hint window. Reads that use `EACH_QUORUM` or `QUORUM` across datacenters fail. When the partition heals, the replicas converge through hints and repair. Plan for the hint backlog, alert on it and run repair after long partitions.

## 116: When should you use one large cluster and when should you use several?

One large cluster is simpler to operate and gives one place for shared data, but a failure of the cluster's control plane, a bad schema change or a bad deploy affects everything. Several clusters isolate workloads and blast radius, and they let teams choose versions and settings per service. The cost is more operations and more capacity planning. Many teams use one cluster per product area or per isolation boundary, and keep the same tooling across all of them.

## 117: How do you migrate from a relational database to Cassandra with no downtime?

Design the new tables around the queries first. Start dual writes: every write goes to the old database and to Cassandra, with a feature flag to switch. Backfill history from the old database in batches, using timestamps so newer dual writes win. Compare the two for a sample of keys, then move reads to Cassandra behind a flag, starting with a small percentage. Keep the old database as a fallback until reads have been stable for long enough.

## 118: How do you validate data during a migration?

Build a verifier job that reads the same keys from both systems and compares the results. Run it on a sample first, then on everything, and track mismatches by table and by age of the data. Keep a dead-letter queue for failed dual writes and replay it. Fix the cause of each mismatch class, not just the rows, and only cut reads over when the mismatch rate stays at zero for an agreed period.

## 119: How do you secure a Cassandra cluster?

Enable authentication with `PasswordAuthenticator` or an external provider, and create named roles instead of sharing the default `cassandra` account. Grant the least privilege with `GRANT SELECT ON KEYSPACE ...`. Turn on client-to-node and node-to-node TLS, and require client certificates where possible. Restrict JMX and the CQL port to the network that needs them, encrypt backups, and audit role and schema changes. Rotate passwords and certificates on a schedule.

```cql
CREATE ROLE orders_service WITH PASSWORD = '<generated-secret>' AND LOGIN = true;
GRANT SELECT ON KEYSPACE shop TO orders_service;
GRANT MODIFY ON KEYSPACE shop TO orders_service;
```

## 120: How do you protect a shared cluster from noisy tenants?

Give each service its own keyspace and role, and set resource limits where you can. Set client-side timeouts and concurrency limits so one service cannot exhaust the driver's connection pool. Watch per-table latency and throughput to find the caller behind a spike. Review the data model for unbounded reads, and reject queries that use `ALLOW FILTERING` in production. Quotas and rate limits at the API layer protect the cluster before a bad client reaches it.

## 121: What is ScyllaDB and how does it differ from Cassandra?

ScyllaDB is a wire-compatible reimplementation of Cassandra written in C++. It uses a shard-per-core design with a seastar-based runtime, which avoids locks and Java garbage collection. It supports the CQL protocol and most of the data model, so many Cassandra drivers and schemas work with little change. Its operational model differs in places, such as its own tuning, compaction options and feature set, so check compatibility for each feature you use.

## 122: When would you choose ScyllaDB over Cassandra?

Choose ScyllaDB when tail latency matters a lot and you want to get more throughput from fewer nodes, because its per-core design avoids many JVM pauses. It also suits teams that want a managed or commercial option with support for specific features. Stay with Apache Cassandra when you need its exact feature set, a broader open source community, or the newest Cassandra features that ScyllaDB does not yet offer. Benchmark with your own schema and data size before deciding.

## 123: What does Accord add to Cassandra 5.0?

Accord is the transaction protocol that Cassandra 5.0 introduced for multi-statement transactions across partitions and tables. It uses a consensus approach that tracks dependencies between transactions, so a transaction can read and write several keys with strict serializable semantics. Use it for workflows such as moving a balance between two accounts or claiming a seat with several related updates. Its cost is higher than a single write, so keep transactions short and touch as few partitions as possible.

## 124: How do vector indexes in Cassandra compare with dedicated vector databases?

Cassandra's vector support is attractive when the vectors belong to rows that already live in Cassandra, because you can filter on other columns and avoid a second system. Dedicated vector databases usually offer more index types, richer filtering, better tuning and higher recall at very large scale. The trade-off is operational: one system to run and back up versus a specialized system that must stay in sync. Measure recall and latency on your own embeddings, with the filters your app uses, before choosing.

## 125: How does an SAI query get planned and where does it fall short?

For a query with several SAI predicates, Cassandra estimates the selectivity of each index from its statistics, then runs the most selective index first and filters the rest. Each index works on the SSTables of the replica, so the cost grows with the number of SSTables and matching rows. SAI falls short when a predicate matches most rows, when a query lacks a partition key and fans out to every node, or when result sets are large. Check the query with tracing and keep limits on result size.

## 126: Design a URL shortener storage layer on Cassandra.

Store one row per short code in a table keyed by the short code, which makes redirects a single-partition read. Use `IF NOT EXISTS` when creating a code to avoid collisions, or generate random codes with enough entropy that collisions are negligible and retry on conflict. Add a second table keyed by user ID for "my links" listings. Set a default TTL for temporary links, and put a cache such as Redis in front of the redirect path, since redirects are read-heavy.

```cql
CREATE TABLE short_urls (
  code text PRIMARY KEY,
  target_url text,
  owner_id uuid,
  created_at timestamp
);

INSERT INTO short_urls (code, target_url, owner_id, created_at)
VALUES ('a8Fq2k', 'https://example.com/long/path', 5f1e7a2e-0c3a-4d1e-9d6b-1d8f1a2b3c4d, toTimestamp(now()))
IF NOT EXISTS;
```

## 127: Design a metrics store with retention and rollups.

Write raw points into a table keyed by metric ID and time bucket, with TWCS and a default TTL for the raw retention period, such as 7 days. Run a rollup job that aggregates minutes into hours and days, and writes each level to its own table with its own retention. Queries choose the table that matches the requested time range and resolution. Size partitions with the bucket, and keep the rollup jobs idempotent so reruns overwrite instead of double counting.

## 128: Design a chat inbox that handles group messages.

Store each conversation's messages in a table keyed by conversation ID and a time bucket, with the message timeuuid as the clustering column, so history reads are efficient. Keep a per-user inbox table that holds a pointer to each conversation with its latest message time, and update it on each send. Group sends write to the shared conversation table once, not once per member. Read receipts go into a separate table so that writes to them do not touch message partitions. Use the driver's paging for history scroll.

## 129: Design an IoT telemetry pipeline with Cassandra and Kafka.

Devices publish to Kafka, partitioned by device ID so each device's events stay in order. A consumer group writes to Cassandra in batches of single-partition writes, using the device ID and a daily bucket as the key. Use `LOCAL_QUORUM` for writes and a TWCS table with TTL for raw data. Store the Kafka offset with the data or commit it after a successful write, so restarts replay safely, and make writes idempotent by using the event ID and timestamp as the key. Monitor consumer lag and write latency together.

## 130: Design a session store with expiry.

Store each session in a table keyed by the session token, with the user ID and expiry in the row. Set the TTL on each insert so Cassandra removes expired sessions automatically. Sessions are read on almost every request, so put a cache in front of the table and keep the TTL there too. Use `LOCAL_QUORUM` so a login is visible in the local datacenter immediately. Avoid storing one large partition per user for all sessions, which would grow and create tombstones on logout.

## 131: Design a notification system with fan-out.

Write a notification for each recipient into a per-user inbox table, keyed by user and time with newest first, and read it with a single partition query. For broadcast campaigns, write the campaign once and fan out in a background job that writes each recipient's pointer in batches, rate-limited to protect the cluster. Track read state per user in a separate table so unread counts do not rewrite notifications. Use a TTL for old notifications.

## 132: Design a ticket booking flow that prevents double booking.

Model each seat as a row keyed by event and seat number, with a status column. Book with an LWT such as `UPDATE seats SET status = 'held', holder = ? WHERE event_id = ? AND seat = ? IF status = 'free'`, and check the `[applied]` result. Use a hold with a TTL so unpaid holds release automatically. When the booking involves several seats, use Accord transactions in Cassandra 5.0 for an all-or-nothing update, or design a single seat-group row that is booked atomically with one LWT.

## 133: Design a global shopping cart with multi-datacenter access.

Key the cart by user ID so one partition holds the whole cart and reads stay fast. Use `LOCAL_QUORUM` in the user's home region, and accept that concurrent edits from two regions can conflict. Store each line item as a clustering row keyed by product ID, so two edits to different products merge cleanly, and use a timestamp per row to resolve edits to the same product. Set a TTL for abandoned carts. Check out with an LWT or an Accord transaction that reserves the stock.

## 134: Design an event store for event sourcing.

Store events in a table keyed by aggregate ID, with the sequence number as the clustering column, so loading an aggregate is one partition read in order. Append events with `IF NOT EXISTS` on the sequence number to enforce optimistic concurrency per aggregate. Store snapshots in a separate table every N events, so rebuilding an aggregate reads the snapshot and the events after it. Use time buckets only for very long-lived aggregates, and publish events to Kafka from the store through change data capture.

```cql
CREATE TABLE events (
  aggregate_id uuid,
  seq bigint,
  event_type text,
  payload blob,
  occurred_at timestamp,
  PRIMARY KEY ((aggregate_id), seq)
);

INSERT INTO events (aggregate_id, seq, event_type, payload, occurred_at)
VALUES (?, ?, ?, ?, toTimestamp(now()))
IF NOT EXISTS;
```

## 135: Should you build a leaderboard on Cassandra?

Usually not. A leaderboard needs ordering by score across all players, and a Cassandra table ordered by score would put every update in one partition, which creates a hot spot. Use Redis sorted sets for live rankings. If you need history, store score events in Cassandra keyed by player and time, and rebuild rankings from a rollup. This is a good example of a case where Cassandra is the wrong primary tool.

## 136: How do you handle a growing compaction backlog?

First find where the backlog comes from: a write burst, too few compaction threads, a slow disk, or the wrong strategy for the table. Check `nodetool compactionstats` and the pending tasks count. Raise compaction throughput or concurrent compactors only if the disk has spare bandwidth. If one table is the cause, change its compaction strategy, reduce TTL churn or move it to TWCS. Reduce the write rate temporarily if the cluster cannot keep up, because a long backlog slows reads and raises disk use.

## 137: What happens when a disk fills up during compaction?

Compaction needs free space to write new SSTables before it deletes the old ones, so a nearly full disk can stop compaction and then reads and writes. Keep headroom: plan for compaction to need up to the size of the largest tables, or about half of the disk for STCS. Alert well before the disk is full. If it fills, add disk or move data to a new node, and remove snapshots that are no longer needed. Do not try to delete SSTables by hand while the node is running.

## 138: How do you diagnose GC pauses and tune the heap?

Enable GC logs and look for long pauses that line up with latency spikes and dropped messages. Large partitions, big result sets and heavy tombstone scans all create garbage, so fix those first. Use G1 with a heap size that leaves memory for the page cache, which Cassandra relies on for reads. Newer versions have options for ZGC or Shenandoah, but test them under your own load before switching. Avoid very large heaps, since long pauses get worse with heap size.

## 139: How does clock skew affect a Cassandra cluster?

Clock skew affects timestamp-based conflict resolution, since the newest timestamp wins. It also affects TTL, because expiry is computed from the clock on the writing node, and it affects gossip and failure detection in edge cases. Run NTP or chrony on all nodes and clients, monitor offset, and alert on drift. If you see writes disappearing, check clock offsets on the writers first.

## 140: How do you run a rolling upgrade across Cassandra versions?

Read the upgrade notes for every version you pass, since some need an intermediate step or an SSTable format change. Upgrade one node at a time, waiting for it to show `UN` and for `nodetool describecluster` to report a single schema version. Run `upgradesstables` after the binary upgrade if the format changed, and do it in a controlled window because it rewrites data. Keep the old version available for rollback until the whole cluster is stable.

## 141: What causes read and write timeouts, and how do you tune them?

Timeouts come from slow replicas, large partitions, overloaded coordinators, GC pauses or network issues. The server-side settings `read_request_timeout` and `write_request_timeout` control how long a coordinator waits, and the driver has its own client-side timeout. Raising timeouts hides the problem without fixing it, so tune only after finding the cause. Use speculative execution for idempotent reads and make sure client timeouts are larger than the server timeouts, so the server's error reaches the caller first.

## 142: How do you plan capacity for expiring data?

Expiring data has a fixed retention, so the steady-state size is the write rate times the retention period, times the replication factor. Use TWCS so expired windows drop as whole files and disk does not grow with old tombstones. Add headroom for the time between expiry and the compaction that removes the data. Check the size after a full retention cycle, because the first weeks always look smaller than the steady state.

## 143: How do you recover when an entire datacenter is lost?

Confirm the loss is real and not a network partition, then move traffic to the surviving datacenter with the local consistency level set to that datacenter. Make sure the surviving datacenter has enough capacity for the full load. Once the lost datacenter is repaired or rebuilt, run `nodetool rebuild` for the new nodes and repair the tables that were written during the outage. Keep runbooks for this, and test them on a schedule, because the first time should not be an incident.

## 144: How do you design disaster recovery with an RPO and RTO?

Set the recovery point objective (RPO) and recovery time objective (RTO) with the business first. An RPO of a few seconds needs cross-region replication, and an RTO of minutes needs a warm standby cluster with traffic failover. Backups with snapshots are cheap but give an RPO of hours. Combine replication for fast recovery with off-cluster backups to protect against logical mistakes such as deleted rows, which replication copies everywhere.

## 145: How do you test Cassandra failure scenarios?

Start with a staging cluster of the same topology and run controlled failures: stop a node, partition a datacenter with network rules, fill a disk to a set level and inject latency on one replica. Check the application's behavior with each consistency level and the driver's retry policy. Record the observed errors and latency, and compare them with the expected results. Run the same tests before major upgrades or topology changes.

## 146: How do you choose between Cassandra, DynamoDB and ScyllaDB?

Start from the access patterns and the operating model. DynamoDB is fully managed on AWS, with a pricing model based on requests and capacity, and it fits teams that want no cluster operations and are already on AWS. Cassandra fits teams that need multi-cloud or on-premises deployment and full control over the data layer. ScyllaDB fits teams that need Cassandra's model with lower tail latency and fewer nodes. The data modeling is similar across all three, so the decision is mostly about operations, cost and where the system runs.

## 147: How do you capture changes from Cassandra for downstream systems?

Use Cassandra's change data capture (CDC) feature, or the change feed of a tool such as Debezium's Cassandra connector, to read the commit log and publish row changes to Kafka. CDC adds I/O and must be planned, since the commit log segments hold the data until they are read. For many systems, it is simpler to publish events from the application after each write, within the same unit of work or through an outbox table. Choose based on how strong the delivery guarantees need to be.

## 148: How do you evolve a schema shared by many services?

Treat the schema as a contract. Add columns instead of renaming or changing types, since changing a type can break reads from old nodes and clients. Never change the primary key of a live table, and create a new table for that change. Put the schema in version control, roll changes out in order with feature flags, and make readers tolerant of missing columns. Review each change against the query list of every consuming service before merging it.

## 149: How do you handle GDPR deletion in Cassandra?

Find every table that holds the person's data, which means mapping the data model, not just the main user table. Delete by the partition key where possible, since that is efficient and creates one tombstone range per table. Use a deletion job that runs across all tables and records completion, and make it idempotent. Remember that backups and snapshots hold copies until they expire, so set a backup retention policy that supports the deletion deadline, and document it for auditors.

## 150: How would you debug a p99 read latency spike in production?

Start by checking whether the spike is limited to one table, one node or one datacenter, using driver metrics and `nodetool tablestats`. Look at the partition size, SSTables per read and tombstones scanned with `nodetool tablehistograms`. Check GC pauses, dropped reads and compaction backlog on the affected nodes. Run `TRACING ON` for a slow query to see which step takes the time. Then decide whether the cause is the data model, a hot partition, a node problem or a load change, and fix that cause rather than raising timeouts.
