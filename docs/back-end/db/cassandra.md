# Cassandra Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about Apache Cassandra: 50 easy, 50 moderate and 50 advanced. The answers target Apache Cassandra 5.0 and CQL. Code examples use the `cassandra-driver` package for Node.js (version 4.x).

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Apache Cassandra?](#1-what-is-apache-cassandra)
- [2: What is a wide-column store?](#2-what-is-a-wide-column-store)
- [3: What does it mean that Cassandra is masterless?](#3-what-does-it-mean-that-cassandra-is-masterless)
- [4: What is a keyspace?](#4-what-is-a-keyspace)
- [5: How is a Cassandra table different from a SQL table?](#5-how-is-a-cassandra-table-different-from-a-sql-table)
- [6: What is CQL?](#6-what-is-cql)
- [7: How do you connect to a cluster with cqlsh?](#7-how-do-you-connect-to-a-cluster-with-cqlsh)
- [8: What is a partition key?](#8-what-is-a-partition-key)
- [9: What is a clustering key?](#9-what-is-a-clustering-key)
- [10: What is a primary key in Cassandra?](#10-what-is-a-primary-key-in-cassandra)
- [11: What is a replication factor?](#11-what-is-a-replication-factor)
- [12: What is the difference between SimpleStrategy and NetworkTopologyStrategy?](#12-what-is-the-difference-between-simplestrategy-and-networktopologystrategy)
- [13: What is a datacenter and what is a rack?](#13-what-is-a-datacenter-and-what-is-a-rack)
- [14: What is a node and what is a cluster?](#14-what-is-a-node-and-what-is-a-cluster)
- [15: What is a token and the token ring?](#15-what-is-a-token-and-the-token-ring)
- [16: What are virtual nodes (vnodes)?](#16-what-are-virtual-nodes-vnodes)
- [17: What is a consistency level?](#17-what-is-a-consistency-level)
- [18: What does QUORUM mean?](#18-what-does-quorum-mean)
- [19: What is LOCAL_QUORUM and when do you use it?](#19-what-is-local_quorum-and-when-do-you-use-it)
- [20: What is the difference between ONE and ALL?](#20-what-is-the-difference-between-one-and-all)
- [21: What is the commit log?](#21-what-is-the-commit-log)
- [22: What is a memtable?](#22-what-is-a-memtable)
- [23: What is an SSTable?](#23-what-is-an-sstable)
- [24: What is compaction?](#24-what-is-compaction)
- [25: What is a tombstone?](#25-what-is-a-tombstone)
- [26: How does TTL work?](#26-how-does-ttl-work)
- [27: What is a counter column?](#27-what-is-a-counter-column)
- [28: What are the basic CQL data types?](#28-what-are-the-basic-cql-data-types)
- [29: What are collections and when should you avoid large ones?](#29-what-are-collections-and-when-should-you-avoid-large-ones)
- [30: What is the difference between uuid and timeuuid?](#30-what-is-the-difference-between-uuid-and-timeuuid)
- [31: How do you create a keyspace and a table?](#31-how-do-you-create-a-keyspace-and-a-table)
- [32: How do you insert, update and delete rows in CQL?](#32-how-do-you-insert-update-and-delete-rows-in-cql)
- [33: Is an INSERT an upsert in Cassandra?](#33-is-an-insert-an-upsert-in-cassandra)
- [34: What is a lightweight transaction?](#34-what-is-a-lightweight-transaction)
- [35: Does Cassandra support joins?](#35-does-cassandra-support-joins)
- [36: What does ALLOW FILTERING do?](#36-what-does-allow-filtering-do)
- [37: What is a secondary index?](#37-what-is-a-secondary-index)
- [38: What is the gossip protocol?](#38-what-is-the-gossip-protocol)
- [39: What is a snitch?](#39-what-is-a-snitch)
- [40: What does nodetool status show?](#40-what-does-nodetool-status-show)
- [41: What is hinted handoff?](#41-what-is-hinted-handoff)
- [42: What is read repair?](#42-what-is-read-repair)
- [43: How do you check the Cassandra version of a running node?](#43-how-do-you-check-the-cassandra-version-of-a-running-node)
- [44: What is the system keyspace?](#44-what-is-the-system-keyspace)
- [45: How do you connect to Cassandra from Node.js?](#45-how-do-you-connect-to-cassandra-from-nodejs)
- [46: How do you run a query with parameters in cassandra-driver?](#46-how-do-you-run-a-query-with-parameters-in-cassandra-driver)
- [47: What is a prepared statement?](#47-what-is-a-prepared-statement)
- [48: How do you close the connection in cassandra-driver?](#48-how-do-you-close-the-connection-in-cassandra-driver)
- [49: What is the difference between a row and a partition?](#49-what-is-the-difference-between-a-row-and-a-partition)
- [50: What does "query first" mean in Cassandra data modeling?](#50-what-does-query-first-mean-in-cassandra-data-modeling)

### Moderate Questions (51-100)

- [51: How do you choose a partition key?](#51-how-do-you-choose-a-partition-key)
- [52: Why should tables be designed around queries?](#52-why-should-tables-be-designed-around-queries)
- [53: What is denormalization and why is it common in Cassandra?](#53-what-is-denormalization-and-why-is-it-common-in-cassandra)
- [54: How do you model a one-to-many relationship?](#54-how-do-you-model-a-one-to-many-relationship)
- [55: What is a wide partition and why is it a problem?](#55-what-is-a-wide-partition-and-why-is-it-a-problem)
- [56: How do you use a time bucket in the partition key?](#56-how-do-you-use-a-time-bucket-in-the-partition-key)
- [57: How do you read a range of rows inside a partition?](#57-how-do-you-read-a-range-of-rows-inside-a-partition)
- [58: What is clustering order?](#58-what-is-clustering-order)
- [59: What is a static column?](#59-what-is-a-static-column)
- [60: How do you use a user defined type (UDT)?](#60-how-do-you-use-a-user-defined-type-udt)
- [61: Why is the IN operator on the partition key a warning sign?](#61-why-is-the-in-operator-on-the-partition-key-a-warning-sign)
- [62: How does paging work in cassandra-driver?](#62-how-does-paging-work-in-cassandra-driver)
- [63: How do you stream rows in cassandra-driver?](#63-how-do-you-stream-rows-in-cassandra-driver)
- [64: How do you run several statements in one batch in cassandra-driver?](#64-how-do-you-run-several-statements-in-one-batch-in-cassandra-driver)
- [65: What is the difference between a logged batch and an unlogged batch?](#65-what-is-the-difference-between-a-logged-batch-and-an-unlogged-batch)
- [66: When should you not use a batch?](#66-when-should-you-not-use-a-batch)
- [67: How does the write path work?](#67-how-does-the-write-path-work)
- [68: How does the read path work?](#68-how-does-the-read-path-work)
- [69: What is a bloom filter?](#69-what-is-a-bloom-filter)
- [70: What does the key cache do?](#70-what-does-the-key-cache-do)
- [71: How does NetworkTopologyStrategy use racks?](#71-how-does-networktopologystrategy-use-racks)
- [72: How do you add a new node to a cluster?](#72-how-do-you-add-a-new-node-to-a-cluster)
- [73: Why do you run nodetool repair?](#73-why-do-you-run-nodetool-repair)
- [74: What is anti-entropy repair?](#74-what-is-anti-entropy-repair)
- [75: What is a materialized view and why is it often avoided?](#75-what-is-a-materialized-view-and-why-is-it-often-avoided)
- [76: How do you create a Storage Attached Index?](#76-how-do-you-create-a-storage-attached-index)
- [77: How do you choose between SAI and the older secondary index?](#77-how-do-you-choose-between-sai-and-the-older-secondary-index)
- [78: When is a lightweight transaction worth the cost?](#78-when-is-a-lightweight-transaction-worth-the-cost)
- [79: How do you set a TTL in application code?](#79-how-do-you-set-a-ttl-in-application-code)
- [80: Why do deletes create problems in Cassandra?](#80-why-do-deletes-create-problems-in-cassandra)
- [81: How do you set the consistency level per query in Node.js?](#81-how-do-you-set-the-consistency-level-per-query-in-nodejs)
- [82: How do you handle errors like timeouts or unavailable replicas?](#82-how-do-you-handle-errors-like-timeouts-or-unavailable-replicas)
- [83: How do you retry writes safely?](#83-how-do-you-retry-writes-safely)
- [84: What do the load balancing policies do in cassandra-driver?](#84-what-do-the-load-balancing-policies-do-in-cassandra-driver)
- [85: What does localDataCenter do in the driver?](#85-what-does-localdatacenter-do-in-the-driver)
- [86: How do you change a schema safely in production?](#86-how-do-you-change-a-schema-safely-in-production)
- [87: What does nodetool cleanup do?](#87-what-does-nodetool-cleanup-do)
- [88: How do you back up Cassandra data?](#88-how-do-you-back-up-cassandra-data)
- [89: What is the difference between nodetool drain and nodetool decommission?](#89-what-is-the-difference-between-nodetool-drain-and-nodetool-decommission)
- [90: How do you monitor a Cassandra cluster?](#90-how-do-you-monitor-a-cassandra-cluster)
- [91: What are the main compaction strategies?](#91-what-are-the-main-compaction-strategies)
- [92: Why is TimeWindowCompactionStrategy used for time series?](#92-why-is-timewindowcompactionstrategy-used-for-time-series)
- [93: How do you use JSON with CQL?](#93-how-do-you-use-json-with-cql)
- [94: What are user defined functions (UDFs) and why are they risky?](#94-what-are-user-defined-functions-udfs-and-why-are-they-risky)
- [95: How do you turn on authentication in Cassandra?](#95-how-do-you-turn-on-authentication-in-cassandra)
- [96: How do you use TLS with the Node.js driver?](#96-how-do-you-use-tls-with-the-nodejs-driver)
- [97: How does role based access control work in Cassandra?](#97-how-does-role-based-access-control-work-in-cassandra)
- [98: How do you update a counter in Node.js?](#98-how-do-you-update-a-counter-in-nodejs)
- [99: How does Cassandra decide the timestamp for a write?](#99-how-does-cassandra-decide-the-timestamp-for-a-write)
- [100: What does gc_grace_seconds do?](#100-what-does-gc_grace_seconds-do)

### Advanced Questions (101-150)

- [101: How does Cassandra detect a failed node?](#101-how-does-cassandra-detect-a-failed-node)
- [102: How does the R + W > N rule work?](#102-how-does-the-r--w--n-rule-work)
- [103: What does the coordinator node do?](#103-what-does-the-coordinator-node-do)
- [104: How do vnodes and token allocation affect balance?](#104-how-do-vnodes-and-token-allocation-affect-balance)
- [105: How does the Paxos protocol work in lightweight transactions?](#105-how-does-the-paxos-protocol-work-in-lightweight-transactions)
- [106: How does Cassandra resolve write conflicts?](#106-how-does-cassandra-resolve-write-conflicts)
- [107: What risks does clock skew create?](#107-what-risks-does-clock-skew-create)
- [108: How does hinted handoff work and what are its limits?](#108-how-does-hinted-handoff-work-and-what-are-its-limits)
- [109: Why was background read repair removed?](#109-why-was-background-read-repair-removed)
- [110: What is speculative retry?](#110-what-is-speculative-retry)
- [111: What are the commit log sync modes?](#111-what-are-the-commit-log-sync-modes)
- [112: How does memtable memory get managed?](#112-how-does-memtable-memory-get-managed)
- [113: How does bloom_filter_fp_chance affect reads?](#113-how-does-bloom_filter_fp_chance-affect-reads)
- [114: How do LCS and STCS trade off write and read amplification?](#114-how-do-lcs-and-stcs-trade-off-write-and-read-amplification)
- [115: When does TimeWindowCompactionStrategy go wrong?](#115-when-does-timewindowcompactionstrategy-go-wrong)
- [116: How do large partitions affect the cluster?](#116-how-do-large-partitions-affect-the-cluster)
- [117: How do you handle a hot partition?](#117-how-do-you-handle-a-hot-partition)
- [118: How do you plan capacity for a Cassandra cluster?](#118-how-do-you-plan-capacity-for-a-cassandra-cluster)
- [119: How does the JVM setup affect Cassandra?](#119-how-does-the-jvm-setup-affect-cassandra)
- [120: How does token aware routing work in the Node.js driver?](#120-how-does-token-aware-routing-work-in-the-nodejs-driver)
- [121: How do you design for several datacenters?](#121-how-do-you-design-for-several-datacenters)
- [122: How does cross datacenter replication work?](#122-how-does-cross-datacenter-replication-work)
- [123: What is the role of seed nodes, and what mistakes are common?](#123-what-is-the-role-of-seed-nodes-and-what-mistakes-are-common)
- [124: What happens when a node bootstraps?](#124-what-happens-when-a-node-bootstraps)
- [125: How does repair use Merkle trees?](#125-how-does-repair-use-merkle-trees)
- [126: What is the difference between full repair and incremental repair?](#126-what-is-the-difference-between-full-repair-and-incremental-repair)
- [127: What is Accord in Cassandra 5.0?](#127-what-is-accord-in-cassandra-50)
- [128: What vector search support does Cassandra 5.0 have?](#128-what-vector-search-support-does-cassandra-50-have)
- [129: How do schema disagreements happen, and how do you fix them?](#129-how-do-schema-disagreements-happen-and-how-do-you-fix-them)
- [130: How do you design time series data with TTL and TWCS?](#130-how-do-you-design-time-series-data-with-ttl-and-twcs)
- [131: How do you make event writes idempotent in an event driven system?](#131-how-do-you-make-event-writes-idempotent-in-an-event-driven-system)
- [132: How do you avoid a queue anti-pattern in Cassandra?](#132-how-do-you-avoid-a-queue-anti-pattern-in-cassandra)
- [133: How do you migrate data into Cassandra from another database?](#133-how-do-you-migrate-data-into-cassandra-from-another-database)
- [134: How do you paginate an API with cassandra-driver safely?](#134-how-do-you-paginate-an-api-with-cassandra-driver-safely)
- [135: How do you change a model without downtime in a Node.js app?](#135-how-do-you-change-a-model-without-downtime-in-a-nodejs-app)
- [136: How does the driver connection pool work?](#136-how-does-the-driver-connection-pool-work)
- [137: How does a Storage Attached Index behave on high cardinality columns?](#137-how-does-a-storage-attached-index-behave-on-high-cardinality-columns)
- [138: How do you find out why a query is slow?](#138-how-do-you-find-out-why-a-query-is-slow)
- [139: What does nodetool tpstats show?](#139-what-does-nodetool-tpstats-show)
- [140: How do you handle long GC pauses in production?](#140-how-do-you-handle-long-gc-pauses-in-production)
- [141: How would you design a product catalog with category browsing?](#141-how-would-you-design-a-product-catalog-with-category-browsing)
- [142: How would you store the last 50 messages in each conversation?](#142-how-would-you-store-the-last-50-messages-in-each-conversation)
- [143: How would you handle 100,000 sensor writes per second?](#143-how-would-you-handle-100000-sensor-writes-per-second)
- [144: How would you store user sessions with an expiry?](#144-how-would-you-store-user-sessions-with-an-expiry)
- [145: How would you enforce a unique email address?](#145-how-would-you-enforce-a-unique-email-address)
- [146: What happens to QUORUM writes when one replica is down?](#146-what-happens-to-quorum-writes-when-one-replica-is-down)
- [147: How do you investigate read latency that spikes after a compaction change?](#147-how-do-you-investigate-read-latency-that-spikes-after-a-compaction-change)
- [148: What do you do when one node runs out of disk space?](#148-what-do-you-do-when-one-node-runs-out-of-disk-space)
- [149: How do you lock down a Cassandra cluster for a security audit?](#149-how-do-you-lock-down-a-cassandra-cluster-for-a-security-audit)
- [150: How do you decide between Cassandra and another database?](#150-how-do-you-decide-between-cassandra-and-another-database)

---

# Easy Questions (1-50)

## 1: What is Apache Cassandra?

Apache Cassandra is an open source, distributed NoSQL database. It is built to store very large amounts of data across many servers, with no single point of failure. It is a good fit for workloads with heavy writes, high availability needs and predictable read patterns, such as time series and activity logs.

## 2: What is a wide-column store?

A wide-column store saves data in tables where each row is identified by a partition key, and a partition can hold many rows (columns) that are stored together on disk. Rows in the same partition are kept sorted by the clustering columns. This layout makes reads that stay inside one partition very fast.

## 3: What does it mean that Cassandra is masterless?

Cassandra has no leader or master node. Every node in the cluster can accept reads and writes, and every node uses the same role. This design removes the single point of failure that a primary server would create.

## 4: What is a keyspace?

A keyspace is the top level container for tables in Cassandra. It is similar to a database in SQL systems. The keyspace also stores the replication settings for the tables inside it.

## 5: How is a Cassandra table different from a SQL table?

A Cassandra table is designed around the queries you plan to run, not around the shape of the data. You usually create one table per query pattern and store the same data more than once if needed. Cassandra tables also do not support joins, foreign keys or flexible ad hoc queries.

## 6: What is CQL?

CQL stands for Cassandra Query Language. It looks like SQL, so people who know SQL can read it quickly. CQL does not support joins or subqueries, and its SELECT statements must follow the rules of the primary key.

## 7: How do you connect to a cluster with cqlsh?

cqlsh is the command line shell for CQL. You can start it on a node with a command like the one below, and it connects to that node by default.

```bash
cqlsh 127.0.0.1 9042
```

Once connected, you can run CQL statements at the prompt, such as `DESCRIBE KEYSPACES;`.

## 8: What is a partition key?

The partition key is the first part of the primary key. Cassandra hashes the partition key to decide which nodes store the row. All rows with the same partition key are stored together in one partition.

## 9: What is a clustering key?

A clustering key is the part of the primary key that comes after the partition key. It sets the sort order of rows inside a partition. Rows with the same partition key are stored in clustering key order on disk.

## 10: What is a primary key in Cassandra?

The primary key is the partition key plus any optional clustering columns. It uniquely identifies a row. A query that filters on the full partition key is the cheapest type of read.

```sql
CREATE TABLE shop.orders_by_user (
  user_id uuid,
  order_date timestamp,
  order_id uuid,
  total decimal,
  PRIMARY KEY ((user_id), order_date, order_id)
) WITH CLUSTERING ORDER BY (order_date DESC, order_id ASC);
```

In this example, `user_id` is the partition key and `order_date` and `order_id` are clustering columns.

## 11: What is a replication factor?

The replication factor is the number of copies of each partition that Cassandra keeps in the cluster. A replication factor of 3 means three nodes store each piece of data. It is set per keyspace.

## 12: What is the difference between SimpleStrategy and NetworkTopologyStrategy?

SimpleStrategy places replicas on the next nodes in the ring. It is only suitable for a single datacenter, and it ignores racks. NetworkTopologyStrategy lets you set a replication factor for each datacenter, and it tries to put replicas on different racks. You should use NetworkTopologyStrategy for all production clusters.

```sql
CREATE KEYSPACE shop
  WITH replication = {
    'class': 'NetworkTopologyStrategy',
    'dc1': 3,
    'dc2': 3
  };
```

## 13: What is a datacenter and what is a rack?

A datacenter is a group of nodes that are close to each other and usually share a location or network. A rack is a smaller group of nodes inside a datacenter that share a power source or switch. Cassandra uses both values to spread replicas so that one failure does not remove all copies of the data.

## 14: What is a node and what is a cluster?

A node is one running Cassandra server process. A cluster is a group of nodes that work together and share the same cluster name. All nodes in a cluster share the same data model and schema.

## 15: What is a token and the token ring?

Cassandra hashes each partition key to a number called a token. Each node owns a range of tokens, and all the ranges together form a ring. To find where a row lives, Cassandra hashes its partition key and then finds the node that owns that token.

## 16: What are virtual nodes (vnodes)?

Virtual nodes split one physical node into many small token ranges. Instead of one token per node, each node owns many smaller ranges spread around the ring. Vnodes make it easier to add or remove nodes, and they spread data more evenly. The default in Cassandra 5.0 is 16 vnodes per node.

## 17: What is a consistency level?

A consistency level sets how many replicas must answer a read or acknowledge a write before the operation counts as successful. It is chosen per query. This lets you trade off speed, availability and how fresh the data is.

## 18: What does QUORUM mean?

QUORUM means a majority of all replicas across the whole cluster. For a replication factor of 3, the quorum is 2. Reads and writes that both use QUORUM give strong consistency for single partition operations.

## 19: What is LOCAL_QUORUM and when do you use it?

LOCAL_QUORUM is a majority of the replicas in the local datacenter only. It avoids waiting for replicas in other datacenters, so it is faster in multi-datacenter clusters. Most multi-datacenter applications use LOCAL_QUORUM for reads and writes.

## 20: What is the difference between ONE and ALL?

ONE means only one replica needs to respond. It is the fastest option, but it can return stale data. ALL means every replica must respond. It gives the strongest consistency, but one slow or down node makes the request fail.

## 21: What is the commit log?

The commit log is a file on disk where Cassandra appends every write before it is stored in memory. If the node crashes, Cassandra replays the commit log to recover writes that were not yet flushed to SSTables. Writes to the commit log are sequential, which keeps them fast.

## 22: What is a memtable?

A memtable is an in-memory structure that holds recent writes for a table, sorted by partition key and clustering columns. Once a memtable gets large enough, Cassandra flushes it to disk as an SSTable. Reads check memtables as well as SSTables.

## 23: What is an SSTable?

An SSTable (sorted string table) is an immutable file on disk that stores data flushed from a memtable. Because SSTables never change after they are written, Cassandra never updates data in place. Each table has many SSTables, and compaction merges them over time.

## 24: What is compaction?

Compaction merges several SSTables into fewer, larger ones. During compaction Cassandra removes old versions of rows and expired tombstones. Compaction keeps reads fast because each read has fewer files to check.

## 25: What is a tombstone?

A tombstone is a marker that says a value was deleted. Cassandra does not remove deleted data right away, because it must hide the old value on every replica. Tombstones are removed during compaction after the gc_grace_seconds period has passed. Many tombstones in one read can slow queries down a lot.

## 26: How does TTL work?

TTL (time to live) sets how many seconds a value lives before Cassandra treats it as deleted. You can set a TTL on an insert or update, or set a default TTL on the table. Expired values turn into tombstones, and compaction removes them later.

```sql
INSERT INTO shop.sessions (session_id, user_id)
VALUES (uuid(), uuid())
USING TTL 3600;
```

## 27: What is a counter column?

A counter column is a special column that holds a 64-bit signed integer. It can only be changed with increment and decrement operations. Counter tables cannot hold other non-key columns and cannot be used with INSERT.

```sql
CREATE TABLE shop.page_views (
  page text PRIMARY KEY,
  views counter
);

UPDATE shop.page_views SET views = views + 1 WHERE page = '/home';
```

## 28: What are the basic CQL data types?

Common CQL types include text, varchar, int, bigint, float, double, boolean, uuid, timeuuid, timestamp, date, blob and decimal. Collections (list, set and map) and user defined types are also available. Picking the right type helps with storage size and sort order.

## 29: What are collections and when should you avoid large ones?

Collections are list, set and map columns that hold several values in one column. They are fine for small sets of values, such as tags. Large collections make a partition heavy and slow to read and update, so keep them small or use a separate table.

## 30: What is the difference between uuid and timeuuid?

A uuid is a random 128-bit identifier. A timeuuid is a version 1 UUID that includes a timestamp, so timeuuids sort by creation time. Use timeuuid for time ordered events, and uuid when you just need a unique id.

## 31: How do you create a keyspace and a table?

You create a keyspace with a replication setting, then create tables inside it. The example below uses SimpleStrategy, which is fine for a local test but not for production.

```sql
CREATE KEYSPACE IF NOT EXISTS shop
  WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 1};

CREATE TABLE IF NOT EXISTS shop.users (
  user_id uuid PRIMARY KEY,
  email text,
  created_at timestamp
);
```

## 32: How do you insert, update and delete rows in CQL?

INSERT, UPDATE and DELETE work on rows by their full primary key. The statements look like SQL, but they always write to the partition that the key points to.

```sql
INSERT INTO shop.users (user_id, email, created_at)
VALUES (123e4567-e89b-12d3-a456-426614174000, 'ana@example.com', toTimestamp(now()));

UPDATE shop.users SET email = 'ana.new@example.com'
WHERE user_id = 123e4567-e89b-12d3-a456-426614174000;

DELETE FROM shop.users
WHERE user_id = 123e4567-e89b-12d3-a456-426614174000;
```

## 33: Is an INSERT an upsert in Cassandra?

Yes. An INSERT writes a row whether or not it already exists, and it overwrites any existing values for the same primary key. An UPDATE does the same thing. Because of this, you need IF NOT EXISTS if you want to avoid overwriting a row.

## 34: What is a lightweight transaction?

A lightweight transaction (LWT) is a conditional write that uses the IF clause, such as IF NOT EXISTS or IF email = 'x'. Cassandra checks the condition and only applies the write when it is true. LWTs use the Paxos protocol, so they are slower than normal writes.

```sql
INSERT INTO shop.users (user_id, email)
VALUES (uuid(), 'ana@example.com')
IF NOT EXISTS;
```

## 35: Does Cassandra support joins?

No, Cassandra does not support joins between tables. You handle this by storing data in the shape each query needs, which is called denormalization. Some applications join data in code after reading from two tables.

## 36: What does ALLOW FILTERING do?

ALLOW FILTERING tells Cassandra to run a query that needs to scan many partitions or filter on a column that is not part of the key. Cassandra normally rejects these queries because they can be slow and put load on the whole cluster. Avoid it in production, and model a table that matches the query instead.

## 37: What is a secondary index?

A secondary index lets you query a non-key column. The older type is the built-in secondary index, and the newer one is the Storage Attached Index (SAI). Secondary indexes work best on low cardinality columns, and they are often slower than a query table designed for that pattern.

## 38: What is the gossip protocol?

Gossip is the way nodes share information about each other. Each node picks a few other nodes every second and exchanges state, such as which nodes are up, which tokens they own and their schema version. Gossip lets the cluster find out about failures and changes without a central coordinator.

## 39: What is a snitch?

A snitch tells Cassandra the location of each node, meaning its datacenter and rack. Cassandra uses this information to route requests and place replicas. Common snitches include GossipingPropertyFileSnitch, which is the recommended choice for most production clusters.

## 40: What does nodetool status show?

nodetool status lists every node in the cluster with its state, load, token ownership, host id, datacenter and rack. The state column shows UN for up and normal, and DN for down and normal. Run it on any node to check cluster health quickly.

```bash
nodetool status
```

## 41: What is hinted handoff?

When a replica node is down during a write, the coordinator stores a hint and sends the write to that node after it comes back. Hints let the cluster stay consistent for short outages. Hints are kept for a limited time, so a long outage needs a repair.

## 42: What is read repair?

Read repair fixes out of date replicas when a read finds a difference between them. The coordinator compares the responses and sends the newest value to the stale replicas. It happens on normal reads and does not need a special job to run.

## 43: How do you check the Cassandra version of a running node?

Query the system.local table in cqlsh or with a driver. The release_version column shows the Cassandra version.

```sql
SELECT release_version FROM system.local;
```

## 44: What is the system keyspace?

The system keyspaces, such as system, system_schema and system_auth, hold metadata that Cassandra uses to run. They store things like the schema, the peers in the cluster, and roles. Application data should go in your own keyspaces, not in these.

## 45: How do you connect to Cassandra from Node.js?

Install the cassandra-driver package, create a Client with at least one contact point and the local datacenter name, and call connect. The keyspace option is optional and sets the default keyspace for the session.

```bash
npm install cassandra-driver
```

```js
const cassandra = require("cassandra-driver");

const client = new cassandra.Client({
  contactPoints: ["127.0.0.1"],
  localDataCenter: "datacenter1",
  keyspace: "shop",
});

async function main() {
  await client.connect();
  const result = await client.execute(
    "SELECT release_version FROM system.local",
  );
  console.log(result.first().release_version);
  await client.shutdown();
}

main().catch(console.error);
```

## 46: How do you run a query with parameters in cassandra-driver?

Pass the query string with ? placeholders, then pass an array of values as the second argument. The driver sends the values separately from the query text, which protects against CQL injection.

```js
const query = "SELECT email, created_at FROM shop.users WHERE user_id = ?";
const result = await client.execute(query, [userId]);
const row = result.first();
```

## 47: What is a prepared statement?

A prepared statement is a query that the server parses once and stores under an id. Later calls only send the id and the values, which saves parsing time. Set the prepare option to true in cassandra-driver to use prepared statements.

```js
const result = await client.execute(
  "SELECT email FROM shop.users WHERE user_id = ?",
  [userId],
  { prepare: true },
);
```

## 48: How do you close the connection in cassandra-driver?

Call client.shutdown(). It waits for in-flight requests to finish, then closes the connections to the cluster. Always call it when your process stops, so it does not hang.

```js
await client.shutdown();
```

## 49: What is the difference between a row and a partition?

A row is one record with a unique primary key. A partition is the group of all rows that share the same partition key. Cassandra stores and distributes data by partition, so the size of a partition matters for performance.

## 50: What does "query first" mean in Cassandra data modeling?

Query first means you list the queries your app needs before you design the tables. Each query usually gets its own table, with a partition key that matches the filter in the query. This approach works well with Cassandra, because you cannot join tables or filter freely at read time.

# Moderate Questions (51-100)

## 51: How do you choose a partition key?

A good partition key spreads data evenly across the cluster and matches the main filter of your query. Avoid keys with very few values, such as a status column, because all rows would land in a few partitions. Also avoid keys that grow without limit, because the partition would keep getting bigger.

## 52: Why should tables be designed around queries?

Cassandra only reads efficiently when the query gives the full partition key. If a table does not match the query, the read has to scan many partitions, which is slow. Designing one table per query keeps every read fast and predictable.

## 53: What is denormalization and why is it common in Cassandra?

Denormalization means storing the same data in more than one table, shaped for different queries. Since Cassandra has no joins, you write the data to each table that a query needs. Writes cost more, but reads stay fast.

## 54: How do you model a one-to-many relationship?

Put the "one" side in the partition key and the "many" side in the clustering columns. For example, a user has many orders, so the table uses user_id as the partition key and order_date with order_id as clustering columns. This lets you read all of one user's orders in one partition.

## 55: What is a wide partition and why is it a problem?

A wide partition is a partition that holds a very large number of rows or a lot of data. Wide partitions use more memory, make repairs and compaction slower, and can cause latency spikes. A common fix is to add a time bucket to the partition key so that each partition has a limited size.

## 56: How do you use a time bucket in the partition key?

You add a bucket value, such as a day or a month, to the partition key. Each bucket becomes a separate partition with a bounded number of rows. The application computes the bucket from the current time when it writes and reads.

```sql
CREATE TABLE shop.events_by_user_day (
  user_id uuid,
  day date,
  event_time timestamp,
  event_id timeuuid,
  payload text,
  PRIMARY KEY ((user_id, day), event_time, event_id)
) WITH CLUSTERING ORDER BY (event_time DESC, event_id ASC);
```

## 57: How do you read a range of rows inside a partition?

Filter on the clustering columns with range operators, but only after you filter on the full partition key. Cassandra can then read a slice of the sorted rows without scanning the whole partition.

```sql
SELECT event_time, payload
FROM shop.events_by_user_day
WHERE user_id = 123e4567-e89b-12d3-a456-426614174000
  AND day = '2026-12-01'
  AND event_time >= '2026-12-01 08:00:00'
  AND event_time < '2026-12-01 12:00:00';
```

## 58: What is clustering order?

Clustering order sets the sort direction for the clustering columns on disk. You set it in the table definition with WITH CLUSTERING ORDER BY. Matching the order to your most common query, such as newest first, avoids extra work at read time.

## 59: What is a static column?

A static column holds one value for the whole partition, not one value per row. It is declared with the STATIC keyword and must be in a table that has clustering columns. Static columns are useful for data that belongs to the partition, such as a shared title.

```sql
CREATE TABLE shop.chat_messages (
  room_id uuid,
  room_name text STATIC,
  sent_at timestamp,
  message text,
  PRIMARY KEY ((room_id), sent_at)
);
```

## 60: How do you use a user defined type (UDT)?

A UDT groups several fields into one type, which you can use as a column. You create it with CREATE TYPE, then use it in a table as a frozen value. UDTs make a model clearer, but they cannot be updated one field at a time unless the type is set up for that.

```sql
CREATE TYPE shop.address (
  street text,
  city text,
  zip text
);

CREATE TABLE shop.customers (
  customer_id uuid PRIMARY KEY,
  home frozen<address>
);
```

## 61: Why is the IN operator on the partition key a warning sign?

An IN on the partition key asks Cassandra to read several partitions in one query. A small list is fine, but a long list sends the work to many nodes and can slow the coordinator down. Many small queries sent in parallel are often faster and easier to tune.

## 62: How does paging work in cassandra-driver?

The driver returns results in pages of a set size, controlled by fetchSize. When there are more rows, the result has a pageState string. You pass that string into the next query to read the next page.

```js
let pageState;
do {
  const result = await client.execute(
    "SELECT user_id, email FROM shop.users",
    [],
    { prepare: true, fetchSize: 100, pageState },
  );
  for (const row of result.rows) {
    console.log(row.email);
  }
  pageState = result.pageState;
} while (pageState);
```

## 63: How do you stream rows in cassandra-driver?

The driver can stream rows as an async iterable, so you do not manage page state yourself. Use client.stream for this. The stream fetches pages in the background as you consume the rows.

```js
const stream = client.stream("SELECT email FROM shop.users", [], {
  prepare: true,
});
for await (const row of stream) {
  console.log(row.email);
}
```

## 64: How do you run several statements in one batch in cassandra-driver?

Call client.batch with an array of queries and their params, and set prepare to true. The driver sends all statements together. A batch is about grouping writes to the same partition, not about making a large bulk load faster.

```js
const queries = [
  {
    query:
      "INSERT INTO shop.orders_by_user (user_id, order_date, order_id, total) VALUES (?, ?, ?, ?)",
    params: [userId, new Date(), orderId, 42.5],
  },
  {
    query:
      "UPDATE shop.user_stats SET order_count = order_count + 1 WHERE user_id = ?",
    params: [userId],
  },
];

await client.batch(queries, { prepare: true });
```

## 65: What is the difference between a logged batch and an unlogged batch?

A logged batch writes the statements to a batch log first, so if the coordinator fails the rest of the batch still gets applied. It gives atomicity across partitions, but it is slower. An unlogged batch skips the batch log, so it is faster, but a failure can leave part of the batch applied.

## 66: When should you not use a batch?

Do not use a batch to write many partitions at once for speed. A batch across many partitions puts load on one coordinator and can trigger warnings. Use batches for a small group of writes to the same partition, and send other writes as separate async calls.

## 67: How does the write path work?

A write goes to a coordinator node, which sends it to all replicas for that partition. Each replica appends the write to the commit log, puts it in the memtable, and then acknowledges it. The coordinator returns success once enough replicas have acknowledged it, based on the consistency level.

## 68: How does the read path work?

The coordinator asks the replicas for the data, using the consistency level to decide how many to ask. Each replica checks its memtables and SSTables, using bloom filters and indexes to skip files that do not have the key. The coordinator merges the results by timestamp and returns the newest values.

## 69: What is a bloom filter?

A bloom filter is a probabilistic structure that tells Cassandra whether a partition key might exist in an SSTable. If the filter says no, Cassandra skips that file. It can give false positives but never false negatives, so it saves disk reads.

## 70: What does the key cache do?

The key cache stores the location of partition keys inside SSTables. With a key cache hit, Cassandra can jump straight to the right place in the file and skip the index lookup. It uses little memory and helps read latency on tables with many partitions.

## 71: How does NetworkTopologyStrategy use racks?

NetworkTopologyStrategy tries to place each replica on a different rack in the same datacenter. If the number of racks is at least the replication factor, one rack failure does not remove all replicas. Use the same number of nodes per rack when you can, so the token ranges stay even.

## 72: How do you add a new node to a cluster?

Start the new node with the same cluster name, snitch settings and seed nodes as the others. It joins the ring, streams its token ranges from the existing nodes, and then becomes a normal member. Check progress with nodetool netstats and confirm the new node shows UN in nodetool status.

## 73: Why do you run nodetool repair?

Repair makes sure all replicas hold the same data. Nodes can miss writes during outages or dropped messages, and hinted handoff does not cover everything. Running repair regularly, for example with a schedule on every node, keeps data consistent and helps prevent deleted data from coming back.

```bash
nodetool repair -pr shop
```

The -pr flag repairs only the primary token ranges of the node, so you can run it on every node in turn without repeating work.

## 74: What is anti-entropy repair?

Anti-entropy repair is the process that compares data between replicas and streams the differences. Repair uses Merkle trees to find mismatches without sending all the data. It is the general name for the mechanism that nodetool repair uses.

## 75: What is a materialized view and why is it often avoided?

A materialized view is a table that Cassandra keeps in sync with a base table, using a different primary key. It saves you from writing to two tables yourself. Many teams avoid it because it adds write overhead, has had bugs in the past, and is hard to repair, so writing the second table in application code is often simpler.

## 76: How do you create a Storage Attached Index?

Use CREATE INDEX with the sai index type on a column. SAI supports equality and range queries on many column types, and it is the recommended index type in Cassandra 5.0. It is still an index, so use it on columns with a reasonable number of values.

```sql
CREATE INDEX users_email_idx ON shop.users (email) USING 'sai';

SELECT user_id FROM shop.users WHERE email = 'ana@example.com';
```

## 77: How do you choose between SAI and the older secondary index?

Choose SAI for new work. SAI has lower storage cost, supports more query types and handles range queries better than the older built-in secondary index. The older index is mostly found in legacy schemas, so you may meet it in existing projects.

## 78: When is a lightweight transaction worth the cost?

Use an LWT when you must prevent two writes from conflicting, such as making a username unique. The Paxos round trips make an LWT several times slower than a normal write. Use LWTs only for the few operations that need them, not for every write.

## 79: How do you set a TTL in application code?

Pass the TTL as part of the statement, or set a default TTL on the table. In a Node.js app, add USING TTL to the insert statement and pass the number of seconds from your config. This keeps sessions and caches from growing forever.

```js
await client.execute(
  "INSERT INTO shop.sessions (session_id, user_id) VALUES (?, ?) USING TTL ?",
  [sessionId, userId, 1800],
  { prepare: true },
);
```

## 80: Why do deletes create problems in Cassandra?

Each delete writes a tombstone, and a read that scans many tombstones gets slow. A table that is written and deleted often, such as a queue, can build up many tombstones. Use TTL or time bucketed tables instead of frequent deletes where you can.

## 81: How do you set the consistency level per query in Node.js?

Pass a consistency value in the query options. The cassandra-driver package exposes the levels under types.consistencies. You can use a different level for each query in your app.

```js
const { types } = require("cassandra-driver");

await client.execute(
  "SELECT email FROM shop.users WHERE user_id = ?",
  [userId],
  { prepare: true, consistency: types.consistencies.localQuorum },
);
```

## 82: How do you handle errors like timeouts or unavailable replicas?

Catch the error from client.execute and check its code or type. A timeout means the coordinator did not get enough replies in time, and an unavailable error means too few replicas are up for the consistency level. Log the error with the query, and decide whether to retry or return an error to the caller.

```js
try {
  await client.execute(query, params, { prepare: true });
} catch (err) {
  console.error("Cassandra error", err.message, err.code);
  throw err;
}
```

## 83: How do you retry writes safely?

A retry is safe only when the write is idempotent, meaning running it twice gives the same result. Set the idempotent option to true for statements such as plain inserts with fixed values. Do not mark counter updates or appends as idempotent.

```js
await client.execute(
  "INSERT INTO shop.users (user_id, email) VALUES (?, ?)",
  [userId, email],
  { prepare: true, idempotent: true },
);
```

## 84: What do the load balancing policies do in cassandra-driver?

A load balancing policy decides which node gets each request. TokenAwarePolicy sends the request straight to a replica that owns the partition key, which saves a hop. DCAwareRoundRobinPolicy keeps requests in the local datacenter. The driver uses these as a child policy chain.

## 85: What does localDataCenter do in the driver?

localDataCenter names the datacenter that the driver should treat as local. The driver sends most requests to nodes in that datacenter and uses the other datacenters only as a fallback. The name must match the datacenter name in nodetool status exactly.

## 86: How do you change a schema safely in production?

Make additive changes first, such as adding a column, and deploy code that can handle both the old and new shape. Avoid dropping columns and changing types while the app still reads them. Check schema agreement after each change, because nodes can take time to learn the new schema.

## 87: What does nodetool cleanup do?

nodetool cleanup removes data from SSTables that a node no longer owns, usually after you add a new node. The old owner keeps the data until cleanup runs. Run it node by node, because it reads and rewrites data on each one.

## 88: How do you back up Cassandra data?

Take a snapshot on every node with nodetool snapshot, which creates hard links to the current SSTables without copying data. Copy the snapshot directories to backup storage, then delete old snapshots to free disk space. Also save the schema, because a snapshot does not include it.

```bash
nodetool snapshot -t nightly shop
```

## 89: What is the difference between nodetool drain and nodetool decommission?

nodetool drain stops accepting writes, flushes memtables to disk and stops the node cleanly. It is used before a restart or upgrade. nodetool decommission removes a live node from the cluster and streams its data to the other nodes.

## 90: How do you monitor a Cassandra cluster?

Use nodetool commands such as nodetool tpstats for thread pool backlog, nodetool tablestats for table size and latency, and nodetool compactionstats for compaction progress. Also export JMX metrics to a monitoring system, and alert on read and write latency, pending compactions and dropped messages.

## 91: What are the main compaction strategies?

SizeTieredCompactionStrategy (STCS) is the default and works well for write heavy tables. LeveledCompactionStrategy (LCS) reads faster and keeps space use tighter, but costs more I/O on writes. TimeWindowCompactionStrategy (TWCS) groups SSTables by time window and fits time series data.

## 92: Why is TimeWindowCompactionStrategy used for time series?

TWCS puts data from the same time window into the same SSTables. Old windows are compacted once and then left alone, so compaction does not keep rewriting old data. It works well with TTL, because whole windows of expired data can be dropped together.

```sql
CREATE TABLE shop.sensor_readings (
  sensor_id uuid,
  day date,
  reading_time timestamp,
  value double,
  PRIMARY KEY ((sensor_id, day), reading_time)
) WITH compaction = {
  'class': 'TimeWindowCompactionStrategy',
  'compaction_window_unit': 'DAYS',
  'compaction_window_size': 1
} AND default_time_to_live = 2592000;
```

## 93: How do you use JSON with CQL?

CQL supports INSERT JSON and SELECT JSON. INSERT JSON takes a JSON object and maps its keys to columns. SELECT JSON returns each row as a JSON string, which makes it easy to send rows to an API.

```sql
INSERT INTO shop.users JSON '{"user_id": "123e4567-e89b-12d3-a456-426614174000", "email": "ana@example.com"}';

SELECT JSON email FROM shop.users WHERE user_id = 123e4567-e89b-12d3-a456-426614174000;
```

## 94: What are user defined functions (UDFs) and why are they risky?

UDFs let you run custom code inside the database. Java is the usual language, and scripted UDFs such as JavaScript are deprecated. They run on the server nodes, so a slow or buggy function can hurt the whole node. Many teams keep UDFs out of production, or limit them to simple, safe functions.

## 95: How do you turn on authentication in Cassandra?

Set the authenticator to PasswordAuthenticator in cassandra.yaml and restart the nodes. Then log in as the default cassandra user, create a new superuser with a strong password, and disable or change the default one. In the driver, pass an auth provider with the user name and password.

```js
const cassandra = require("cassandra-driver");

const client = new cassandra.Client({
  contactPoints: ["10.0.0.10"],
  localDataCenter: "dc1",
  authProvider: new cassandra.auth.PlainTextAuthProvider(
    process.env.CASSANDRA_USER,
    process.env.CASSANDRA_PASSWORD,
  ),
});
```

## 96: How do you use TLS with the Node.js driver?

Turn on TLS on the nodes, then pass sslOptions to the client with the CA certificate. The driver checks the server certificate with the CA you give it. Keep the certificate paths in environment variables or a secrets store.

```js
const fs = require("fs");

const client = new cassandra.Client({
  contactPoints: ["10.0.0.10"],
  localDataCenter: "dc1",
  sslOptions: {
    ca: [fs.readFileSync(process.env.CASSANDRA_CA_PATH)],
    rejectUnauthorized: true,
  },
});
```

## 97: How does role based access control work in Cassandra?

You create roles with CREATE ROLE, grant them permissions on keyspaces or tables, and give roles to users. A role can have the login option so it works as a user. Give each app its own role with only the permissions it needs.

```sql
CREATE ROLE app_reader WITH PASSWORD = 'change-me' AND LOGIN = true;
GRANT SELECT ON KEYSPACE shop TO app_reader;
```

## 98: How do you update a counter in Node.js?

Use an UPDATE statement that adds or subtracts a value from the counter column. Do not use INSERT, and do not read the counter first and write it back, because that loses updates under concurrency.

```js
await client.execute(
  "UPDATE shop.page_views SET views = views + ? WHERE page = ?",
  [1, "/home"],
  { prepare: true },
);
```

## 99: How does Cassandra decide the timestamp for a write?

Each cell has a write timestamp, and the newest timestamp wins when two writes conflict. The client or the coordinator sets the timestamp, which is usually the current time in microseconds. Clock skew between app servers can make an older write win, so keep clocks in sync with NTP.

## 100: What does gc_grace_seconds do?

gc_grace_seconds is the time a tombstone must stay in place before compaction can remove it. The default is 10 days. The value must be longer than the time between repairs, so a replica that missed the delete does not bring the deleted data back.

# Advanced Questions (101-150)

## 101: How does Cassandra detect a failed node?

Cassandra uses gossip together with a phi accrual failure detector. The detector does not use a fixed timeout. It tracks how long heartbeats usually take from each node and computes a suspicion value (phi). When phi goes above a threshold, the node is marked down. This adapts well to networks where latency changes over time.

## 102: How does the R + W > N rule work?

If N is the replication factor, R is the number of replicas read, and W is the number of replicas written, then reads always overlap with the latest write when R + W is greater than N. For example, with N = 3, QUORUM reads (2) and QUORUM writes (2) overlap, so the read sees the newest value. This applies to a single partition, and it does not give you full transactions.

## 103: What does the coordinator node do?

The coordinator is the node that receives a client request. It finds the replicas for the partition key, sends the read or write to them, waits for enough answers for the consistency level, and then returns the result. Any node can act as a coordinator, so the client can connect to any node.

## 104: How do vnodes and token allocation affect balance?

With random vnode tokens, the data spread is uneven when the cluster is small. Cassandra 4.0 and later can allocate tokens for a node based on the replication factor, which gives a more even spread. Balanced token allocation matters most when you add many nodes at once.

## 105: How does the Paxos protocol work in lightweight transactions?

An LWT runs a Paxos round between the replicas. The coordinator asks replicas to promise a ballot, reads the current value, checks the condition, proposes the new value, and commits it. This takes several round trips, so LWTs have higher latency and more contention than normal writes.

## 106: How does Cassandra resolve write conflicts?

Cassandra resolves conflicts per cell with last write wins, based on the write timestamp. The newest timestamp wins, even if the older write arrived later. This means you should not expect a read-modify-write pattern to be safe under concurrency, and you should use LWTs or counters when the order matters.

## 107: What risks does clock skew create?

Timestamps come from the client or coordinator clocks, so a server with a clock that runs ahead can overwrite newer data. Clock skew also affects TTL expiry and LWT ordering. Run NTP or chrony on every node and app server, and monitor clock drift.

## 108: How does hinted handoff work and what are its limits?

The coordinator stores a hint for each write that a down replica missed. When the replica comes back, the hint is replayed. Hints are stored for max_hint_window (three hours by default). After that, the coordinator stops storing hints for that node, so a repair is needed to catch up.

## 109: Why was background read repair removed?

Earlier versions had read_repair_chance and dclocal_read_repair_chance settings, which repaired a random share of reads in the background. These options added load on every read and gave false confidence about consistency. Cassandra 4.0 removed them, and blocking read repair on the read path plus scheduled repair now cover the job.

## 110: What is speculative retry?

Speculative retry sends a read to another replica when the first one is slower than a set threshold, such as the 99th percentile latency. It cuts tail latency for slow nodes. It is set per table with the speculative_retry option, and it adds some extra load on the cluster.

## 111: What are the commit log sync modes?

The periodic mode fsyncs the commit log every commitlog_sync_period, and it acknowledges writes before the fsync. The batch mode waits for the fsync before acknowledging each write, which is safer but slower. Choose the mode based on how much data loss you can accept if the server loses power.

## 112: How does memtable memory get managed?

Cassandra limits the total memory that memtables can use. When memtables pass the limit, Cassandra flushes the largest ones to disk. Settings such as memtable_heap_space and memtable_offheap_space control where the memory comes from, and frequent flushes create many small SSTables that need compaction.

## 113: How does bloom_filter_fp_chance affect reads?

bloom_filter_fp_chance sets the false positive rate of the bloom filter for a table. A lower value uses more memory but means fewer unneeded disk reads. Tables with many SSTables and random reads often benefit from a lower value, and tables that are mostly written and rarely read can use a higher one.

## 114: How do LCS and STCS trade off write and read amplification?

STCS writes data fewer times, so write amplification is low, but a partition can be spread over many SSTables, which raises read amplification. LCS keeps SSTables in levels with little overlap, so reads touch fewer files, but each write is rewritten more often. Pick LCS for read heavy tables with frequent updates, and STCS for write heavy ones.

## 115: When does TimeWindowCompactionStrategy go wrong?

TWCS works well only when writes are time ordered and data expires with a TTL. Out of order writes, such as late data or manual inserts into old windows, create SSTables that span many windows, and compaction then has to rewrite them. Repairs can also cause overlap, so run repair in a way that keeps the windows clean, or use nodetool repair with the right options.

## 116: How do large partitions affect the cluster?

A large partition slows reads, because each read must load more data from disk. It also increases memory pressure, makes repairs stream big ranges and can block compaction for a long time. Cassandra logs warnings for large partitions, so check the logs and fix the data model when you see them.

## 117: How do you handle a hot partition?

A hot partition gets far more requests than the others, usually because one key is very popular. Fixes include adding a random or time based bucket to the key, caching the data in the app, or splitting the workload across several keys and merging the results in code. Measure the request rate per key before you pick a fix.

## 118: How do you plan capacity for a Cassandra cluster?

Start from the data size, multiply by the replication factor, and add headroom for compaction, which can need a lot of free disk space. Estimate the read and write rates per table, then size the nodes so they stay well below their limits. Test with a copy of your real data model, because the numbers vary a lot with partition size and query shape.

## 119: How does the JVM setup affect Cassandra?

Cassandra runs on the JVM, so heap size and garbage collection have a big effect on latency. Long GC pauses look like slow queries and can make nodes look down to the rest of the cluster. Use the heap and GC settings from the official guide for your version, and watch GC pause metrics.

## 120: How does token aware routing work in the Node.js driver?

With TokenAwarePolicy, the driver hashes the partition key of each prepared statement to a token. It then sends the request to a replica that owns that token, which avoids an extra hop through another coordinator. This works only when the driver knows the partition key, so use prepared statements with bound values for the partition key.

## 121: How do you design for several datacenters?

Use NetworkTopologyStrategy with a replication factor for each datacenter, and set localDataCenter in the driver. Use LOCAL_QUORUM for normal reads and writes so the app does not wait on a remote datacenter. Accept that cross datacenter replication is asynchronous, so a read from the other site can be behind for a short time.

## 122: How does cross datacenter replication work?

Each write goes to the replicas in every datacenter listed in the replication settings. The local coordinator sends the write to remote coordinators, which forward it to their own replicas. Replication across datacenters is asynchronous unless the write uses EACH_QUORUM, which waits on every datacenter.

## 123: What is the role of seed nodes, and what mistakes are common?

Seed nodes are contact points that new nodes use to learn about the cluster. They are not special in any other way, and they do not need to be a fixed group of nodes. A common mistake is to make every node a seed, which adds gossip load, or to list seeds in only one datacenter, which makes a new node in another site fail to join.

## 124: What happens when a node bootstraps?

The new node joins the ring with its tokens, then streams the SSTables for its token ranges from the existing replicas. Writes that happen during bootstrap go to the new node too. Once streaming is done, the node starts serving reads. If streaming fails, run nodetool bootstrap resume to continue instead of starting over.

## 125: How does repair use Merkle trees?

Each replica builds a Merkle tree, which is a hash tree over its token ranges. The replicas compare the root hashes first, then descend only into the branches that differ. Only the mismatched ranges are streamed, so repair moves much less data than a full copy.

## 126: What is the difference between full repair and incremental repair?

Full repair compares all the data in the chosen ranges every time. Incremental repair only checks SSTables that have not been repaired yet, then marks them as repaired. Incremental repair is faster on large clusters, but it needs a clear process for the repaired and unrepaired data, and you should follow the guidance for your version.

## 127: What is Accord in Cassandra 5.0?

Accord is the transaction protocol that Cassandra 5.0 adds for multi-partition and multi-table transactions. You write a transaction with BEGIN TRANSACTION and COMMIT TRANSACTION. In 5.0 this feature is marked as experimental, so check the release notes before you use it in production.

```sql
BEGIN TRANSACTION
  LET existing = (SELECT balance FROM shop.accounts WHERE account_id = ?);
  UPDATE shop.accounts SET balance = ? WHERE account_id = ?;
COMMIT TRANSACTION;
```

## 128: What vector search support does Cassandra 5.0 have?

Cassandra 5.0 adds a vector data type and approximate nearest neighbor (ANN) search. A column of type vector<float, N> stores an embedding, and an SAI index on that column lets you run an ORDER BY ... ANN OF query. This lets you store embeddings next to your normal data, but you still need to model the table and choose the dimension count carefully.

```sql
CREATE TABLE shop.products (
  product_id uuid PRIMARY KEY,
  name text,
  embedding vector<float, 3>
);

CREATE CUSTOM INDEX products_embedding_idx ON shop.products (embedding)
  USING 'StorageAttachedIndex';

SELECT name FROM shop.products
ORDER BY embedding ANN OF [0.1, 0.2, 0.3] LIMIT 5;
```

## 129: How do schema disagreements happen, and how do you fix them?

Schema changes spread through gossip, so a node that is down or partitioned can keep an old schema for a while. Two nodes can then disagree about the schema and reject queries. Check nodetool describecluster to see the schema versions, and wait for them to agree. If they do not agree after a long time, restart the node that is out of date.

## 130: How do you design time series data with TTL and TWCS?

Put a time bucket in the partition key, set a default TTL that matches the retention period, and use TWCS with a window size that matches the bucket. Writes go to the newest window, and old windows are dropped as they expire. Avoid deletes in the normal flow, because TTL expiry handles the cleanup.

## 131: How do you make event writes idempotent in an event driven system?

Give each event a stable id and use it in the primary key, so a second write of the same event overwrites the same row instead of adding a new one. For counters or appends, store the event id in a separate table and skip events that already exist. Use LWTs only when a duplicate check must be strict.

## 132: How do you avoid a queue anti-pattern in Cassandra?

A queue that deletes rows as it reads them creates many tombstones, and reads slow down as the tombstones build up. Use a table that is partitioned by time bucket, store each message once, and let the bucket age out with TTL. If you need a real queue, use a system built for that, such as a message broker.

## 133: How do you migrate data into Cassandra from another database?

Start by writing new data to both systems with a dual write, or read from the old system and write to Cassandra in a backfill job. For bulk loads, sstableloader can stream SSTables from an existing cluster or file set into a running cluster. Compare row counts and sample records before you switch reads over.

## 134: How do you paginate an API with cassandra-driver safely?

Return the pageState value to the client as an opaque token, and pass it back in the next request. Do not let the client choose a raw page state. Encrypt or sign the token if it could leak information, and set a short expiry, because the page state points into the server data.

## 135: How do you change a model without downtime in a Node.js app?

Use the expand and contract pattern. First add the new column or table, deploy code that writes to both shapes and reads from the old one, backfill the data, then switch reads to the new shape. Remove the old column only after no running code uses it.

## 136: How does the driver connection pool work?

The driver keeps a pool of connections to each node in the local datacenter, and it sends requests over a limited number of streams per connection. The pool size is controlled by the pooling options, and the driver adds or removes connections based on load. Keep the client as a singleton for each process, because each new client creates its own pool.

## 137: How does a Storage Attached Index behave on high cardinality columns?

SAI handles high cardinality columns well for equality lookups, because each index entry points to few rows. The cost comes from write overhead and the number of rows that match a common value. A column with a few very common values is still expensive, so measure the query latency before you rely on the index.

## 138: How do you find out why a query is slow?

Turn on query tracing for one query in cqlsh with TRACING ON, or ask the driver for a trace with the traceQuery option. The trace shows each step, such as the replicas contacted and the time spent in memtables and SSTables. Compare it with the table stats and make sure the query follows the partition key rules.

```sql
TRACING ON;
SELECT * FROM shop.users WHERE user_id = 123e4567-e89b-12d3-a456-426614174000;
TRACING OFF;
```

## 139: What does nodetool tpstats show?

nodetool tpstats shows the thread pools inside a node, with the number of active and pending tasks, and the number of completed tasks. It also reports dropped messages, which mean the node could not keep up with the load. A growing pending count or any dropped messages is a sign to look at the bottleneck.

## 140: How do you handle long GC pauses in production?

First confirm the pauses with the GC logs or metrics. Then check the heap size, the allocation rate and any large partitions, since big partitions create large objects. Adjust the heap and GC settings to match the official guidance for your version, and reduce the load on the node if the pauses continue.

## 141: How would you design a product catalog with category browsing?

Create one table per browse query, such as products_by_category, where the partition key is the category and a time bucket or a hash bucket keeps partitions small. Use the clustering columns for the sort order, such as price or created date. Keep the full product details in a separate table keyed by product id, and write both tables in the same app flow.

## 142: How would you store the last 50 messages in each conversation?

Use a partition key of the conversation id and clustering columns for the message time, with DESC order so the newest messages come first. Read with LIMIT 50 to get the latest page. Use a TTL or a time bucket if conversations grow very large, so partitions stay within a safe size.

```sql
CREATE TABLE shop.messages_by_conversation (
  conversation_id uuid,
  sent_at timeuuid,
  sender_id uuid,
  body text,
  PRIMARY KEY ((conversation_id), sent_at)
) WITH CLUSTERING ORDER BY (sent_at DESC);

SELECT sender_id, body FROM shop.messages_by_conversation
WHERE conversation_id = ? LIMIT 50;
```

## 143: How would you handle 100,000 sensor writes per second?

Spread the load across many nodes by using a partition key that includes the sensor id and a time bucket, so no partition becomes hot. Use TWCS and a TTL for the raw readings, and write in small batches or async calls with prepared statements. Test the cluster at the target rate with realistic data, and watch pending tasks and compaction backlog.

## 144: How would you store user sessions with an expiry?

Use a sessions table keyed by session id, and set the TTL when you write each session. Renew the TTL when the user is active by writing the session again. Use QUORUM or LOCAL_QUORUM reads if the session must be accurate across datacenters.

## 145: How would you enforce a unique email address?

Create a table keyed by email, and use an INSERT with IF NOT EXISTS to claim it. The LWT makes the check and the write atomic for that partition. Keep the user record in a separate table, and handle the case where the second write fails after the first one succeeds, for example with a cleanup job.

```js
const result = await client.execute(
  "INSERT INTO shop.users_by_email (email, user_id) VALUES (?, ?) IF NOT EXISTS",
  [email, userId],
  { prepare: true },
);
const wasApplied = result.first()["[applied]"];
```

## 146: What happens to QUORUM writes when one replica is down?

With a replication factor of 3, a QUORUM write needs 2 acknowledgments, so one replica can be down and the write still succeeds. The down replica gets a hint, and repair fixes any gap later. If two replicas are down, the coordinator returns an unavailable error, and the app should handle it.

## 147: How do you investigate read latency that spikes after a compaction change?

Check tablestats for the SSTable count per read and the read latency histogram. A new compaction strategy can change how many files a read touches, and a switch from STCS to LCS can add a lot of compaction I/O for a while. Compare before and after, and watch the pending compactions until the new layout settles.

## 148: What do you do when one node runs out of disk space?

Stop large writes to the node if you can, and free space by removing old snapshots and logs. Check whether compaction is running and whether it needs free space to finish. If the node is still short, add disk or move the node out with a decommission and let the cluster stream its data elsewhere.

## 149: How do you lock down a Cassandra cluster for a security audit?

Turn on authentication and TLS for client and internode traffic, and change or remove the default cassandra superuser. Create roles with the least privilege each app needs, and restrict network access with firewall rules so only app servers and other nodes can reach port 9042 and 7000. Keep the cassandra.yaml file and secrets out of source control, and audit the logs for failed logins.

## 150: How do you decide between Cassandra and another database?

Choose Cassandra when you need high write throughput, multi-datacenter availability and predictable reads by a known key, and you can model the data around the queries. Choose a relational database when you need joins, ad hoc queries or strong transactions across many rows. Managed options such as DynamoDB or a Cassandra compatible service can reduce operations work, so compare cost, team skill and the query needs before you decide.
