# Database Sharding and Replication Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions on database replication and sharding: 50 easy, 50 moderate and 50 advanced. The concepts apply to PostgreSQL, MySQL and MongoDB, and the answers target PostgreSQL 18, MySQL 8.4 LTS and MongoDB 8.0. Code examples use Node.js with the `pg`, `mysql2` and `mongodb` packages.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is database replication?](#1-what-is-database-replication)
- [2: What is database sharding?](#2-what-is-database-sharding)
- [3: How is replication different from sharding?](#3-how-is-replication-different-from-sharding)
- [4: What is a primary node?](#4-what-is-a-primary-node)
- [5: What is a replica node?](#5-what-is-a-replica-node)
- [6: What is replication lag?](#6-what-is-replication-lag)
- [7: What is a read replica?](#7-what-is-a-read-replica)
- [8: What is synchronous replication?](#8-what-is-synchronous-replication)
- [9: What is asynchronous replication?](#9-what-is-asynchronous-replication)
- [10: What is a failover?](#10-what-is-a-failover)
- [11: What is a standby server in PostgreSQL?](#11-what-is-a-standby-server-in-postgresql)
- [12: What is the binary log in MySQL?](#12-what-is-the-binary-log-in-mysql)
- [13: What is a GTID in MySQL?](#13-what-is-a-gtid-in-mysql)
- [14: What is the oplog in MongoDB?](#14-what-is-the-oplog-in-mongodb)
- [15: What is a replica set in MongoDB?](#15-what-is-a-replica-set-in-mongodb)
- [16: What happens when a MongoDB primary goes down?](#16-what-happens-when-a-mongodb-primary-goes-down)
- [17: What is a read preference in MongoDB?](#17-what-is-a-read-preference-in-mongodb)
- [18: What is a shard key?](#18-what-is-a-shard-key)
- [19: What makes a good shard key?](#19-what-makes-a-good-shard-key)
- [20: What is a chunk in MongoDB?](#20-what-is-a-chunk-in-mongodb)
- [21: What are the parts of a MongoDB sharded cluster?](#21-what-are-the-parts-of-a-mongodb-sharded-cluster)
- [22: What is mongos?](#22-what-is-mongos)
- [23: What is a hot shard?](#23-what-is-a-hot-shard)
- [24: What is hash-based sharding?](#24-what-is-hash-based-sharding)
- [25: What is range-based sharding?](#25-what-is-range-based-sharding)
- [26: What is a scatter-gather query?](#26-what-is-a-scatter-gather-query)
- [27: What is a cross-shard join?](#27-what-is-a-cross-shard-join)
- [28: What is a replication slot in PostgreSQL?](#28-what-is-a-replication-slot-in-postgresql)
- [29: What is the write-ahead log in PostgreSQL?](#29-what-is-the-write-ahead-log-in-postgresql)
- [30: What is logical replication in PostgreSQL?](#30-what-is-logical-replication-in-postgresql)
- [31: What are publications and subscriptions in PostgreSQL?](#31-what-are-publications-and-subscriptions-in-postgresql)
- [32: What is eventual consistency?](#32-what-is-eventual-consistency)
- [33: What is read-your-writes consistency?](#33-what-is-read-your-writes-consistency)
- [34: What is split brain?](#34-what-is-split-brain)
- [35: What is a quorum?](#35-what-is-a-quorum)
- [36: Is a replica a backup?](#36-is-a-replica-a-backup)
- [37: What is a shard?](#37-what-is-a-shard)
- [38: What is the difference between a primary key and a shard key?](#38-what-is-the-difference-between-a-primary-key-and-a-shard-key)
- [39: What is a secondary in MongoDB?](#39-what-is-a-secondary-in-mongodb)
- [40: How does a Node.js app send reads and writes to different servers?](#40-how-does-a-nodejs-app-send-reads-and-writes-to-different-servers)
- [41: Why does connection pooling matter with many replicas or shards?](#41-why-does-connection-pooling-matter-with-many-replicas-or-shards)
- [42: What is a read-only transaction?](#42-what-is-a-read-only-transaction)
- [43: What is rebalancing in a sharded system?](#43-what-is-rebalancing-in-a-sharded-system)
- [44: What is a partition in PostgreSQL?](#44-what-is-a-partition-in-postgresql)
- [45: How is vertical scaling different from sharding?](#45-how-is-vertical-scaling-different-from-sharding)
- [46: What is a replication factor?](#46-what-is-a-replication-factor)
- [47: What is tenant-based sharding?](#47-what-is-tenant-based-sharding)
- [48: What is the config server in MongoDB?](#48-what-is-the-config-server-in-mongodb)
- [49: What is semi-synchronous replication in MySQL?](#49-what-is-semi-synchronous-replication-in-mysql)
- [50: What is promotion of a replica?](#50-what-is-promotion-of-a-replica)

### Moderate Questions (51-100)

- [51: How do you send writes to the primary and reads to a replica in Node.js with pg?](#51-how-do-you-send-writes-to-the-primary-and-reads-to-a-replica-in-nodejs-with-pg)
- [52: How do you set up separate read and write pools with mysql2?](#52-how-do-you-set-up-separate-read-and-write-pools-with-mysql2)
- [53: How do you set the read preference in the MongoDB Node.js driver?](#53-how-do-you-set-the-read-preference-in-the-mongodb-nodejs-driver)
- [54: What is the risk of reading from a secondary in MongoDB?](#54-what-is-the-risk-of-reading-from-a-secondary-in-mongodb)
- [55: How do you keep read-your-writes behavior when you use replicas?](#55-how-do-you-keep-read-your-writes-behavior-when-you-use-replicas)
- [56: How do synchronous_commit and synchronous_standby_names work in PostgreSQL?](#56-how-do-synchronous_commit-and-synchronous_standby_names-work-in-postgresql)
- [57: How do you check replication lag in PostgreSQL?](#57-how-do-you-check-replication-lag-in-postgresql)
- [58: How do you check replication status in MySQL?](#58-how-do-you-check-replication-status-in-mysql)
- [59: How do you configure a MySQL replica to use GTID auto-positioning?](#59-how-do-you-configure-a-mysql-replica-to-use-gtid-auto-positioning)
- [60: What does writeConcern w majority do in MongoDB?](#60-what-does-writeconcern-w-majority-do-in-mongodb)
- [61: What is readConcern and how does it relate to replicas?](#61-what-is-readconcern-and-how-does-it-relate-to-replicas)
- [62: How do you choose a shard key for a multi-tenant SaaS app?](#62-how-do-you-choose-a-shard-key-for-a-multi-tenant-saas-app)
- [63: How do you shard a collection in MongoDB?](#63-how-do-you-shard-a-collection-in-mongodb)
- [64: When is a compound shard key useful?](#64-when-is-a-compound-shard-key-useful)
- [65: How does a hashed shard key handle range queries?](#65-how-does-a-hashed-shard-key-handle-range-queries)
- [66: How do you create hash partitions in PostgreSQL?](#66-how-do-you-create-hash-partitions-in-postgresql)
- [67: What is Citus and how does it shard PostgreSQL?](#67-what-is-citus-and-how-does-it-shard-postgresql)
- [68: How does Vitess shard MySQL?](#68-how-does-vitess-shard-mysql)
- [69: How does a Node.js app pick the right shard for a request?](#69-how-does-a-nodejs-app-pick-the-right-shard-for-a-request)
- [70: How do you keep a lookup table for shard routing?](#70-how-do-you-keep-a-lookup-table-for-shard-routing)
- [71: Why is modulo hashing a problem when you add shards?](#71-why-is-modulo-hashing-a-problem-when-you-add-shards)
- [72: How does consistent hashing work?](#72-how-does-consistent-hashing-work)
- [73: How do you generate IDs that are unique across shards?](#73-how-do-you-generate-ids-that-are-unique-across-shards)
- [74: How should a Node.js app handle a failover?](#74-how-should-a-nodejs-app-handle-a-failover)
- [75: What is a replication conflict on a PostgreSQL hot standby?](#75-what-is-a-replication-conflict-on-a-postgresql-hot-standby)
- [76: How do you start a three-member MongoDB replica set?](#76-how-do-you-start-a-three-member-mongodb-replica-set)
- [77: When would you use a delayed or hidden MongoDB member?](#77-when-would-you-use-a-delayed-or-hidden-mongodb-member)
- [78: What does read_only and super_read_only do in MySQL replicas?](#78-what-does-read_only-and-super_read_only-do-in-mysql-replicas)
- [79: How do you reshard a MongoDB collection in version 8.0 or later?](#79-how-do-you-reshard-a-mongodb-collection-in-version-80-or-later)
- [80: How does a unique index work on a sharded MongoDB collection?](#80-how-does-a-unique-index-work-on-a-sharded-mongodb-collection)
- [81: Where do transactions run in a replicated database?](#81-where-do-transactions-run-in-a-replicated-database)
- [82: How do you monitor shard balance in MongoDB?](#82-how-do-you-monitor-shard-balance-in-mongodb)
- [83: How do you use change streams with a replica set in Node.js?](#83-how-do-you-use-change-streams-with-a-replica-set-in-nodejs)
- [84: How does logical replication help with zero-downtime migrations?](#84-how-does-logical-replication-help-with-zero-downtime-migrations)
- [85: How do you publish only some columns with PostgreSQL logical replication?](#85-how-do-you-publish-only-some-columns-with-postgresql-logical-replication)
- [86: How do you add a read replica for reports without slowing the primary?](#86-how-do-you-add-a-read-replica-for-reports-without-slowing-the-primary)
- [87: How does Patroni help with PostgreSQL high availability?](#87-how-does-patroni-help-with-postgresql-high-availability)
- [88: How do you roll out schema changes across shards?](#88-how-do-you-roll-out-schema-changes-across-shards)
- [89: How do you check that a MySQL replica has caught up before a read?](#89-how-do-you-check-that-a-mysql-replica-has-caught-up-before-a-read)
- [90: How do you pick between a hashed and a ranged shard key for time-series data?](#90-how-do-you-pick-between-a-hashed-and-a-ranged-shard-key-for-time-series-data)
- [91: Why is an ever-increasing shard key a problem?](#91-why-is-an-ever-increasing-shard-key-a-problem)
- [92: What is the MongoDB balancer?](#92-what-is-the-mongodb-balancer)
- [93: What is a jumbo chunk?](#93-what-is-a-jumbo-chunk)
- [94: How do you back up a replicated PostgreSQL cluster?](#94-how-do-you-back-up-a-replicated-postgresql-cluster)
- [95: How do you test that your app survives a primary failure?](#95-how-do-you-test-that-your-app-survives-a-primary-failure)
- [96: What is a read preference tag set in MongoDB?](#96-what-is-a-read-preference-tag-set-in-mongodb)
- [97: How does a Node.js app route reads across regions?](#97-how-does-a-nodejs-app-route-reads-across-regions)
- [98: How do you use a multi-document transaction across shards in MongoDB?](#98-how-do-you-use-a-multi-document-transaction-across-shards-in-mongodb)
- [99: How do you size a replica set for a read-heavy app?](#99-how-do-you-size-a-replica-set-for-a-read-heavy-app)
- [100: What should you watch in production for a replicated database?](#100-what-should-you-watch-in-production-for-a-replicated-database)

### Advanced Questions (101-150)

- [101: How does PostgreSQL streaming replication work internally?](#101-how-does-postgresql-streaming-replication-work-internally)
- [102: How does MySQL semi-synchronous replication work?](#102-how-does-mysql-semi-synchronous-replication-work)
- [103: How does MySQL Group Replication reach agreement?](#103-how-does-mysql-group-replication-reach-agreement)
- [104: How does MongoDB decide that a write is committed on a majority?](#104-how-does-mongodb-decide-that-a-write-is-committed-on-a-majority)
- [105: How does the MongoDB election protocol pick a new primary?](#105-how-does-the-mongodb-election-protocol-pick-a-new-primary)
- [106: What happens to unreplicated writes after a MongoDB failover?](#106-what-happens-to-unreplicated-writes-after-a-mongodb-failover)
- [107: How do you check whether a MongoDB query is targeted or broadcast?](#107-how-do-you-check-whether-a-mongodb-query-is-targeted-or-broadcast)
- [108: How do you design shard keys to avoid scatter-gather in a multi-tenant SaaS?](#108-how-do-you-design-shard-keys-to-avoid-scatter-gather-in-a-multi-tenant-saas)
- [109: How does Vitess move data during a shard split?](#109-how-does-vitess-move-data-during-a-shard-split)
- [110: How do you migrate data between shards without downtime?](#110-how-do-you-migrate-data-between-shards-without-downtime)
- [111: How do you handle a transaction that spans two shards?](#111-how-do-you-handle-a-transaction-that-spans-two-shards)
- [112: How do you write a saga in Node.js for a cross-shard order?](#112-how-do-you-write-a-saga-in-nodejs-for-a-cross-shard-order)
- [113: How do you make cross-shard writes idempotent?](#113-how-do-you-make-cross-shard-writes-idempotent)
- [114: How do you enforce a global unique value across shards?](#114-how-do-you-enforce-a-global-unique-value-across-shards)
- [115: How do you generate globally unique and roughly sorted IDs?](#115-how-do-you-generate-globally-unique-and-roughly-sorted-ids)
- [116: How does directory-based sharding work?](#116-how-does-directory-based-sharding-work)
- [117: How do you avoid PostgreSQL standby queries being canceled by replay?](#117-how-do-you-avoid-postgresql-standby-queries-being-canceled-by-replay)
- [118: How do you get causal consistency in MongoDB?](#118-how-do-you-get-causal-consistency-in-mongodb)
- [119: What is logical decoding in PostgreSQL?](#119-what-is-logical-decoding-in-postgresql)
- [120: How do you use change streams for cache invalidation in Node.js?](#120-how-do-you-use-change-streams-for-cache-invalidation-in-nodejs)
- [121: How does the MySQL binlog format affect replication?](#121-how-does-the-mysql-binlog-format-affect-replication)
- [122: How does MySQL parallel replication work?](#122-how-does-mysql-parallel-replication-work)
- [123: How do you detect data drift between a primary and its replicas?](#123-how-do-you-detect-data-drift-between-a-primary-and-its-replicas)
- [124: How would you design replication for a region outage?](#124-how-would-you-design-replication-for-a-region-outage)
- [125: What are the risks of multi-primary writes?](#125-what-are-the-risks-of-multi-primary-writes)
- [126: How does fencing prevent a stale primary from accepting writes?](#126-how-does-fencing-prevent-a-stale-primary-from-accepting-writes)
- [127: How do you decide when to split a shard?](#127-how-do-you-decide-when-to-split-a-shard)
- [128: How do you handle queries that do not include the shard key in MongoDB?](#128-how-do-you-handle-queries-that-do-not-include-the-shard-key-in-mongodb)
- [129: How does MongoDB handle transactions that span several shards?](#129-how-does-mongodb-handle-transactions-that-span-several-shards)
- [130: How do isolation levels and replicas interact in PostgreSQL?](#130-how-do-isolation-levels-and-replicas-interact-in-postgresql)
- [131: How would you plan read scaling for a Node.js app at 10,000 requests per second?](#131-how-would-you-plan-read-scaling-for-a-nodejs-app-at-10000-requests-per-second)
- [132: How do you handle hot keys, such as a celebrity account, in a sharded system?](#132-how-do-you-handle-hot-keys-such-as-a-celebrity-account-in-a-sharded-system)
- [133: How do you test a sharding strategy before production?](#133-how-do-you-test-a-sharding-strategy-before-production)
- [134: How do you upgrade a PostgreSQL major version with logical replication?](#134-how-do-you-upgrade-a-postgresql-major-version-with-logical-replication)
- [135: How do semi-synchronous and asynchronous replication differ for data loss?](#135-how-do-semi-synchronous-and-asynchronous-replication-differ-for-data-loss)
- [136: What are RPO and RTO, and how do replicas affect them?](#136-what-are-rpo-and-rto-and-how-do-replicas-affect-them)
- [137: How does Patroni handle an old primary that rejoins after a failover?](#137-how-does-patroni-handle-an-old-primary-that-rejoins-after-a-failover)
- [138: What does pg_rewind do after a failover?](#138-what-does-pg_rewind-do-after-a-failover)
- [139: How do you prevent stale reads after a replica is promoted?](#139-how-do-you-prevent-stale-reads-after-a-replica-is-promoted)
- [140: How do ProxySQL or MySQL Router route read and write traffic?](#140-how-do-proxysql-or-mysql-router-route-read-and-write-traffic)
- [141: How do you handle an unknown commit outcome after a failover?](#141-how-do-you-handle-an-unknown-commit-outcome-after-a-failover)
- [142: What are retryable writes in MongoDB?](#142-what-are-retryable-writes-in-mongodb)
- [143: How do you combine sharding with TTL data in MongoDB?](#143-how-do-you-combine-sharding-with-ttl-data-in-mongodb)
- [144: How do you secure replication traffic?](#144-how-do-you-secure-replication-traffic)
- [145: How does Citus handle reference tables and distributed queries?](#145-how-does-citus-handle-reference-tables-and-distributed-queries)
- [146: How would you design sharding for an e-commerce app?](#146-how-would-you-design-sharding-for-an-e-commerce-app)
- [147: How do you reshard a MongoDB collection to fix a bad shard key?](#147-how-do-you-reshard-a-mongodb-collection-to-fix-a-bad-shard-key)
- [148: How does the MongoDB config server replica set keep metadata safe?](#148-how-does-the-mongodb-config-server-replica-set-keep-metadata-safe)
- [149: What are the limits of automatic failover with only two nodes?](#149-what-are-the-limits-of-automatic-failover-with-only-two-nodes)
- [150: When would you choose read replicas and vertical scaling over sharding?](#150-when-would-you-choose-read-replicas-and-vertical-scaling-over-sharding)

---

# Easy Questions (1-50)

## 1: What is database replication?

Database replication means keeping copies of the same data on more than one server. Changes made on one server are sent to the others. Replication helps with availability, because another copy can take over if one server fails. It also helps with read load, because the copies can serve read queries.

## 2: What is database sharding?

Sharding splits one large dataset into smaller parts called shards. Each shard is stored on a different server and holds only a subset of the rows or documents. Sharding helps when one server cannot hold all the data or handle all the writes.

## 3: How is replication different from sharding?

Replication copies the same full dataset to several servers. Sharding divides the dataset so each server holds a different part. Replication mainly helps with availability and read capacity. Sharding mainly helps with storage size and write capacity. Large systems often use both together.

## 4: What is a primary node?

The primary node is the server that accepts writes. In a replicated setup, all writes go to the primary, and the primary sends its changes to the other nodes. Some systems call it the leader or the source.

## 5: What is a replica node?

A replica is a server that copies the data from the primary. Replicas apply the same changes in the same order as the primary. Most replicas are read only, so they serve read queries and wait to take over if the primary fails. Some systems call them followers, secondaries or standbys.

## 6: What is replication lag?

Replication lag is the delay between a change being committed on the primary and that change being visible on a replica. The lag is usually small, but it can grow when the network is slow or the replica is busy. A read from a lagging replica can return old data.

## 7: What is a read replica?

A read replica is a replica that the application uses only for read queries. Reads that do not need the latest data can go to the replica to reduce the load on the primary. Reports and analytics queries are common examples. Writes still go to the primary.

## 8: What is synchronous replication?

With synchronous replication, the primary waits until at least one replica confirms it received the change before it reports the commit as successful. This means a committed change exists on more than one server. The cost is higher write latency, and a slow replica can slow down every write.

## 9: What is asynchronous replication?

With asynchronous replication, the primary commits the change and does not wait for the replicas. Writes are fast, but a replica can be behind the primary. If the primary fails before a change reaches a replica, that change can be lost.

## 10: What is a failover?

A failover is the process of replacing a failed primary with a healthy replica. The system detects the failure, picks a replica, promotes it to primary and sends traffic to it. The application may see some errors or a short pause during this process.

## 11: What is a standby server in PostgreSQL?

A standby is a PostgreSQL server that replays the write-ahead log from a primary. A hot standby also accepts read-only queries while it replays changes. A standby can be promoted to a primary if the original primary fails.

## 12: What is the binary log in MySQL?

The binary log, often called the binlog, records every change that modifies data. Replicas read the binlog from the source and apply the same changes. The binlog is also used for point-in-time recovery from backups.

## 13: What is a GTID in MySQL?

A GTID, or global transaction identifier, is a unique ID given to each transaction on a MySQL server. It has the form source UUID and a sequence number. GTIDs make it easier for a replica to find where it stopped, because it can ask for the transactions it has not seen yet.

## 14: What is the oplog in MongoDB?

The oplog is a capped collection in the local database that stores the operations applied to the primary. Secondary members copy the oplog and apply the same operations. The oplog size controls how far back a secondary can fall behind and still catch up.

## 15: What is a replica set in MongoDB?

A replica set is a group of MongoDB servers that hold the same data. It has one primary and one or more secondaries. If the primary goes down, the remaining members elect a new primary. A replica set is the basic unit of replication in MongoDB.

## 16: What happens when a MongoDB primary goes down?

The secondaries stop receiving data from the old primary and start an election. The member that wins becomes the new primary. Writes fail or wait during the election, so the driver usually retries them when it can. The whole process often takes a few seconds.

## 17: What is a read preference in MongoDB?

A read preference tells the driver which members of a replica set can serve reads. The values include primary, primaryPreferred, secondary, secondaryPreferred and nearest. The default is primary, so reads only go to the primary unless the application changes it.

## 18: What is a shard key?

A shard key is the field or fields MongoDB uses to decide which shard holds a document. Each sharded collection has one shard key. Queries that include the shard key can go to a small set of shards, which is faster than checking every shard.

## 19: What makes a good shard key?

A good shard key has high cardinality, so it has many distinct values. It spreads writes evenly across shards and appears in common queries. It should also avoid values that always grow, like a timestamp alone, because they send all new writes to one shard.

## 20: What is a chunk in MongoDB?

A chunk is a contiguous range of shard key values. MongoDB splits a sharded collection into chunks and assigns them to shards. The balancer moves chunks between shards to keep the data spread out evenly.

## 21: What are the parts of a MongoDB sharded cluster?

A sharded cluster has three main parts. Shards hold the data, and each shard is usually a replica set. Config servers store the metadata that maps shard key ranges to shards. Query routers, called mongos, receive client requests and send them to the right shards.

## 22: What is mongos?

Mongos is the query router for a MongoDB sharded cluster. Applications connect to mongos instead of connecting directly to shards. Mongos reads the cluster metadata from the config servers and sends each operation to the right shard or shards.

## 23: What is a hot shard?

A hot shard is a shard that gets much more traffic or data than the others. This happens when the shard key sends most reads or writes to one place. A hot shard can become a bottleneck even when the rest of the cluster is idle.

## 24: What is hash-based sharding?

Hash-based sharding applies a hash function to the shard key and uses the hash value to pick a shard. The hash spreads values evenly, which avoids hot spots from ordered values. The trade-off is that range queries on the original key become slower, because the matching rows can be on any shard.

## 25: What is range-based sharding?

Range-based sharding assigns contiguous ranges of shard key values to each shard. For example, customers with IDs 1 to 1,000,000 go to shard A. Range queries are efficient because related values sit together. The risk is that new values, like recent dates, may all go to one shard.

## 26: What is a scatter-gather query?

A scatter-gather query is a query that has to run on every shard because it does not include the shard key. The router sends the query to all shards, collects the partial results and merges them. These queries are slower as the number of shards grows.

## 27: What is a cross-shard join?

A cross-shard join combines rows that live on different shards. Most sharded databases do not run these joins well, because the data has to move between servers. The usual fix is to design the shard key so related rows stay on the same shard.

## 28: What is a replication slot in PostgreSQL?

A replication slot is a record on the primary that tracks how far a standby has read the WAL. The primary keeps WAL files until every slot has consumed them. This means a slot that is never used can make the disk fill up.

## 29: What is the write-ahead log in PostgreSQL?

The write-ahead log, or WAL, is a log of every change to the data files. PostgreSQL writes the change to the WAL before it changes the table data. Streaming replication and point-in-time recovery both use the WAL.

## 30: What is logical replication in PostgreSQL?

Logical replication sends row-level changes, such as inserts, updates and deletes, instead of raw WAL bytes. It can copy only some tables and works across different major versions. It is often used for zero-downtime upgrades and for moving data between systems.

## 31: What are publications and subscriptions in PostgreSQL?

A publication is a set of tables on the source server whose changes are published. A subscription runs on the target server and connects to a publication to receive its changes. Both are created with SQL statements, such as CREATE PUBLICATION and CREATE SUBSCRIPTION.

## 32: What is eventual consistency?

Eventual consistency means that if no new writes happen, all replicas will eventually hold the same data. For a short time after a write, some reads may return old values. Many replicated systems use this model because it keeps latency low.

## 33: What is read-your-writes consistency?

Read-your-writes means a user always sees the changes they made, even if the reads go to a replica. Without this guarantee, a user can save a profile change and then see the old value on the next page. Applications often solve it by reading from the primary for a short time after a write.

## 34: What is split brain?

Split brain happens when a network problem splits a cluster into two groups, and each group thinks it is the primary. Both sides accept writes, and the data then diverges. Quorum rules and fencing are used to prevent it.

## 35: What is a quorum?

A quorum is the minimum number of nodes that must agree before a decision is made. In a group of five nodes, a quorum is three. Quorum makes sure only one side of a network split can elect a leader or accept writes.

## 36: Is a replica a backup?

No. A replica copies every change, including a bad delete or a bad migration. If someone drops a table on the primary, the replica drops it too. Backups are separate copies taken at known points in time, and they are needed for recovery.

## 37: What is a shard?

A shard is one part of a sharded dataset. It is usually stored on its own server or replica set. Each shard holds a different subset of the data, and together the shards hold the full dataset.

## 38: What is the difference between a primary key and a shard key?

A primary key uniquely identifies each row or document in a table. A shard key decides which shard stores the row. The two can be the same field, but they do not have to be. In MongoDB, the shard key does not have to be unique, although the _id field is always unique.

## 39: What is a secondary in MongoDB?

A secondary is a replica set member that copies the primary's oplog and applies the same operations. By default, secondaries do not serve reads, but the read preference setting can allow them to. A secondary can become the primary after an election.

## 40: How does a Node.js app send reads and writes to different servers?

The app creates two connection pools, one for the primary and one for the replicas. Write queries use the primary pool, and read queries use the replica pool. The app chooses the pool in its data access layer, so the rest of the code does not need to know which server is used.

## 41: Why does connection pooling matter with many replicas or shards?

Each server has a limit on open connections, and every connection uses memory. If each app process opens a new connection for each query, the database can run out of connections quickly. A pool reuses a fixed number of connections per server, so the load stays controlled as the number of servers grows.

## 42: What is a read-only transaction?

A read-only transaction tells the database that the transaction will not change data. In PostgreSQL, you can start one with SET TRANSACTION READ ONLY. The database can then reject accidental writes, and it can run the read on a replica.

## 43: What is rebalancing in a sharded system?

Rebalancing moves data from one shard to another so the shards hold similar amounts of data or traffic. It is needed after adding a new shard or when one shard grows faster than the others. Good rebalancing moves data in small steps, so the system stays online.

## 44: What is a partition in PostgreSQL?

A partition is a piece of a large table that PostgreSQL stores as its own table, under one parent table. Declarative partitioning can split data by range, list or hash. Partitions live on the same server, so they are different from shards, which live on different servers.

## 45: How is vertical scaling different from sharding?

Vertical scaling means moving the database to a bigger server with more CPU, memory and disk. Sharding means adding more servers and splitting the data across them. Vertical scaling is simpler, but it has a size limit. Sharding removes that limit, but it adds complexity to queries and operations.

## 46: What is a replication factor?

The replication factor is the number of copies of each piece of data. A replication factor of three means the data is stored on three servers. Higher values improve durability and read capacity, but they also raise storage and write costs.

## 47: What is tenant-based sharding?

Tenant-based sharding puts all the data for one customer, or tenant, on the same shard. This keeps each customer's queries simple and makes it easy to move or delete one customer. The downside is that a very large tenant can become a hot spot.

## 48: What is the config server in MongoDB?

The config server stores the metadata for a sharded cluster. This includes which chunks exist and which shard holds each one. Mongos reads this metadata to route queries. In production, config servers run as a replica set called a CSRS.

## 49: What is semi-synchronous replication in MySQL?

Semi-synchronous replication is a MySQL plugin where the source waits for at least one replica to receive the transaction before it returns success. It is a middle ground between fully asynchronous and fully synchronous replication. It reduces the risk of losing committed data after a crash.

## 50: What is promotion of a replica?

Promotion turns a replica into a primary that accepts writes. It is done during a failover or a planned switchover. After promotion, the other replicas must be pointed at the new primary, and the old primary must be fenced or rebuilt before it rejoins.

# Moderate Questions (51-100)

## 51: How do you send writes to the primary and reads to a replica in Node.js with pg?

Create two pools with the pg package, one for the primary and one for the replica. Use the write pool for INSERT, UPDATE and DELETE statements, and the read pool for SELECT statements that can tolerate some lag. Wrap the two pools in a small helper so the rest of the code calls one function.

```javascript
const { Pool } = require("pg");

const primary = new Pool({ host: "db-primary", database: "app", max: 10 });
const replica = new Pool({ host: "db-replica", database: "app", max: 20 });

async function query(text, params, { write = false } = {}) {
  const pool = write ? primary : replica;
  const result = await pool.query(text, params);
  return result.rows;
}

// Example usage
await query("UPDATE users SET name = $1 WHERE id = $2", ["Ana", 42], {
  write: true,
});
const users = await query("SELECT id, name FROM users LIMIT 10");
```

## 52: How do you set up separate read and write pools with mysql2?

Use mysql2/promise to create one pool for the source and one for the replicas. Pick the pool based on the type of query, the same way as with pg. If you have several replicas, you can keep a list and pick one at random for each read.

```javascript
const mysql = require("mysql2/promise");

const writePool = mysql.createPool({
  host: "mysql-source",
  user: "app",
  password: process.env.DB_PASS,
  database: "app",
  connectionLimit: 10,
});
const readPools = ["mysql-replica-1", "mysql-replica-2"].map((host) =>
  mysql.createPool({
    host,
    user: "app",
    password: process.env.DB_PASS,
    database: "app",
    connectionLimit: 20,
  }),
);

async function readQuery(sql, params) {
  const pool = readPools[Math.floor(Math.random() * readPools.length)];
  const [rows] = await pool.query(sql, params);
  return rows;
}
```

## 53: How do you set the read preference in the MongoDB Node.js driver?

You can set the read preference in the connection string or in the MongoClient options. The driver also lets you set it per query or per collection. Setting it in the client options is the simplest way to apply one default for the whole app.

```javascript
const { MongoClient } = require("mongodb");

const uri =
  "mongodb://mongo1:27017,mongo2:27017,mongo3:27017/app?replicaSet=rs0";
const client = new MongoClient(uri, {
  readPreference: "secondaryPreferred",
  writeConcern: { w: "majority" },
});
await client.connect();

// Override the default for a single query
const orders = await client
  .db("app")
  .collection("orders")
  .find({ status: "open" }, { readPreference: "primary" })
  .toArray();
```

## 54: What is the risk of reading from a secondary in MongoDB?

A secondary can lag behind the primary, so a read can return old data. Reads from a secondary can also miss a write the same user made a moment earlier. For data like account balances or inventory counts, reads should usually go to the primary.

## 55: How do you keep read-your-writes behavior when you use replicas?

One approach is to read from the primary for a short window after a user writes, such as five seconds. Another is to track the log position of the write and only read from a replica that has reached that position. The second approach is more precise but needs more code and monitoring.

## 56: How do synchronous_commit and synchronous_standby_names work in PostgreSQL?

synchronous_standby_names lists the standbys that the primary waits for. synchronous_commit controls how long the primary waits, for example on for a flush to the standby's disk, or remote_apply for the standby to replay the change. You can set both in postgresql.conf or with ALTER SYSTEM.

```sql
ALTER SYSTEM SET synchronous_standby_names = 'FIRST 1 (standby1, standby2)';
ALTER SYSTEM SET synchronous_commit = 'on';
SELECT pg_reload_conf();
```

## 57: How do you check replication lag in PostgreSQL?

On the primary, query the pg_stat_replication view. Its write_lag, flush_lag and replay_lag columns show how far each standby is behind. You can also compare pg_current_wal_lsn() on the primary with pg_last_wal_replay_lsn() on the standby.

```javascript
const { Pool } = require("pg");

const primary = new Pool({ host: "db-primary", database: "postgres" });
const { rows } = await primary.query(`
  SELECT application_name, state, sync_state, replay_lag
  FROM pg_stat_replication
`);
console.log(rows);
```

## 58: How do you check replication status in MySQL?

Run SHOW REPLICA STATUS on the replica. The output includes the source host, the IO and SQL thread states, and the last error. Seconds_Behind_Source shows the estimated lag, but it can be misleading when the replica is stopped, so compare GTID sets when you need an exact answer.

```javascript
const mysql = require("mysql2/promise");

const conn = await mysql.createConnection({
  host: "mysql-replica",
  user: "monitor",
  password: process.env.MON_PASS,
});
const [rows] = await conn.query("SHOW REPLICA STATUS");
console.log(
  rows[0].Replica_IO_Running,
  rows[0].Replica_SQL_Running,
  rows[0].Seconds_Behind_Source,
);
await conn.end();
```

## 59: How do you configure a MySQL replica to use GTID auto-positioning?

Enable GTIDs on both servers with gtid_mode and enforce_gtid_consistency. On the replica, use CHANGE REPLICATION SOURCE TO with SOURCE_AUTO_POSITION set to 1, then start the replica. The replica then asks the source for every transaction whose GTID it has not seen.

```sql
CHANGE REPLICATION SOURCE TO
  SOURCE_HOST = 'mysql-source',
  SOURCE_USER = 'repl',
  SOURCE_PASSWORD = 'secret',
  SOURCE_AUTO_POSITION = 1;
START REPLICA;
```

## 60: What does writeConcern w majority do in MongoDB?

The w option sets how many members must acknowledge a write before the driver gets a success result. Setting w to majority means most voting members have the write, so it will survive a failover. It costs some latency, but it is the usual choice for important data.

```javascript
await orders.insertOne(
  { customerId: 7, total: 120 },
  { writeConcern: { w: "majority", wtimeoutMS: 5000 } },
);
```

## 61: What is readConcern and how does it relate to replicas?

readConcern sets how durable the data returned by a read must be. The majority level returns only data that has been written to a majority of members, so it will not be rolled back after a failover. The local level, which is the default, can return data that a failover later removes.

```javascript
const docs = await orders
  .find({ customerId: 7 }, { readConcern: { level: "majority" } })
  .toArray();
```

## 62: How do you choose a shard key for a multi-tenant SaaS app?

Start with the tenant ID, because most queries are scoped to one tenant. If one tenant is very large, combine the tenant ID with another field, such as a document ID, so that tenant can spread across shards. Check that the common queries include the shard key, so they do not become scatter-gather queries.

## 63: How do you shard a collection in MongoDB?

First enable sharding for the database, then shard the collection with a shard key. A hashed key spreads writes evenly, and a ranged key helps range queries. Run these commands in mongosh while connected to mongos.

```javascript
// Run in mongosh, connected to mongos
sh.enableSharding("app");
sh.shardCollection("app.orders", { customerId: "hashed" });
sh.status();
```

## 64: When is a compound shard key useful?

A compound shard key uses two or more fields, such as tenant ID and created date. It helps when one field alone has too few distinct values or creates a hot spot. The leading field should be the one most queries filter on, because MongoDB uses it to route queries.

## 65: How does a hashed shard key handle range queries?

A hashed key scrambles the values, so neighboring values land on different shards. A range query on the hashed field must therefore go to every shard. For ranges, use a ranged shard key, or keep a separate index for the range field.

## 66: How do you create hash partitions in PostgreSQL?

Use PARTITION BY HASH on the table, then create one partition per remainder. Each partition is a normal table on the same server. This is useful for spreading a very large table across storage or for maintenance, but it does not add more servers.

```sql
CREATE TABLE events (
  id bigint NOT NULL,
  user_id bigint NOT NULL,
  payload jsonb
) PARTITION BY HASH (user_id);

CREATE TABLE events_p0 PARTITION OF events FOR VALUES WITH (MODULUS 4, REMAINDER 0);
CREATE TABLE events_p1 PARTITION OF events FOR VALUES WITH (MODULUS 4, REMAINDER 1);
CREATE TABLE events_p2 PARTITION OF events FOR VALUES WITH (MODULUS 4, REMAINDER 2);
CREATE TABLE events_p3 PARTITION OF events FOR VALUES WITH (MODULUS 4, REMAINDER 3);
```

## 67: What is Citus and how does it shard PostgreSQL?

Citus is a PostgreSQL extension that distributes tables across several worker nodes. You pick a distribution column, and Citus places rows with the same value on the same shard. Tables that are used in joins on every node can be made reference tables, which are copied to all nodes.

## 68: How does Vitess shard MySQL?

Vitess is a database clustering system that sits in front of MySQL servers. It uses a VSchema to describe how tables are split into keyspaces and shards. VTGate receives queries from the app and routes them to the right VTTablet, which manages each MySQL instance.

## 69: How does a Node.js app pick the right shard for a request?

The app takes the shard key, computes a shard number or looks up the shard ID, and opens a connection to that shard. The routing code must be the same in every service, or the same key will be read from the wrong shard. Keep the routing function in one shared module.

```javascript
const crypto = require("node:crypto");

const SHARDS = ["shard-0", "shard-1", "shard-2", "shard-3"];

function shardFor(tenantId) {
  const hash = crypto.createHash("sha256").update(String(tenantId)).digest();
  const n = hash.readUInt32BE(0);
  return SHARDS[n % SHARDS.length];
}

console.log(shardFor("tenant-42")); // always the same shard for this tenant
```

## 70: How do you keep a lookup table for shard routing?

A lookup table maps each tenant or key to a shard ID. It gives you full control over placement, so you can move one tenant without moving others. The table itself must be fast and highly available, because every request reads it. Many teams cache it in memory with a short time-to-live.

```javascript
const { Pool } = require("pg");

const directory = new Pool({ host: "directory-db", database: "routing" });
const shardPools = {
  "shard-0": new Pool({ host: "shard-0-db", database: "app" }),
  "shard-1": new Pool({ host: "shard-1-db", database: "app" }),
};
const cache = new Map();

async function poolFor(tenantId) {
  if (!cache.has(tenantId)) {
    const { rows } = await directory.query(
      "SELECT shard FROM tenant_shard WHERE tenant_id = $1",
      [tenantId],
    );
    cache.set(tenantId, rows[0].shard);
  }
  return shardPools[cache.get(tenantId)];
}
```

## 71: Why is modulo hashing a problem when you add shards?

With hash % N, changing N moves most keys to different shards. That means a large share of the data must be copied when you add one server. Consistent hashing or a lookup table avoids most of that movement.

## 72: How does consistent hashing work?

Each shard gets several points on a ring of hash values. A key is hashed onto the ring and belongs to the next shard point clockwise. When you add a shard, only the keys between it and its neighbor move. Virtual nodes give each shard several points so the load stays balanced.

## 73: How do you generate IDs that are unique across shards?

Use an ID scheme that includes a timestamp, a shard number and a sequence number, such as a Snowflake-style ID. Each shard can then create IDs without asking a central service, and the IDs stay unique. Sorting by ID is roughly the same as sorting by creation time.

```javascript
let lastMs = 0;
let seq = 0;

function nextId(shardId) {
  const now = Date.now();
  if (now === lastMs) {
    seq = (seq + 1) & 0xfff;
  } else {
    seq = 0;
    lastMs = now;
  }
  // 41 bits of time, 10 bits of shard, 12 bits of sequence
  return (BigInt(now) << 22n) | (BigInt(shardId & 0x3ff) << 12n) | BigInt(seq);
}

console.log(nextId(3).toString());
```

This simple version does not handle clock moves backward or more than 4096 IDs in one millisecond on the same process, so production code should use a tested library.

## 74: How should a Node.js app handle a failover?

During a failover, connections to the old primary fail, and writes can return errors for a few seconds. The app should close broken connections from the pool, retry reads, and retry writes only when it is safe. The driver or pool often reconnects on its own, so the app mainly needs timeouts and retry limits.

## 75: What is a replication conflict on a PostgreSQL hot standby?

A conflict happens when the standby needs to replay a change that would remove rows a long query on the standby is still reading. PostgreSQL either cancels the query or delays replay. The settings max_standby_streaming_delay and hot_standby_feedback control this trade-off.

## 76: How do you start a three-member MongoDB replica set?

Start three mongod processes with the same replica set name, then run rs.initiate once on one member with the list of members. After that, the members elect a primary on their own. Use rs.status to check the state of each member.

```javascript
// Run in mongosh, connected to the first member
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "mongo1:27017" },
    { _id: 1, host: "mongo2:27017" },
    { _id: 2, host: "mongo3:27017" },
  ],
});
rs.status().members.map((m) => `${m.name} ${m.stateStr}`);
```

## 77: When would you use a delayed or hidden MongoDB member?

A delayed member applies the oplog a fixed time behind the primary, such as one hour. It gives you a way to recover from a bad write made by mistake. A hidden member is not shown to drivers, so it never receives application reads. Hidden members are often used for analytics or backups.

## 78: What does read_only and super_read_only do in MySQL replicas?

read_only stops users without special privileges from writing to the replica. super_read_only also stops users with the SUPER privilege, which is needed to make the replica fully protected from accidental writes. Replication threads are still allowed to apply changes. Set them in the replica configuration so a restart does not allow writes by mistake.

## 79: How do you reshard a MongoDB collection in version 8.0 or later?

Since MongoDB 8.0, you can reshard a collection onto the same shard key with forceRedistribution. This spreads the data across new shards or zones without changing the key. Turn off the balancer before you start, and plan for brief write blocking when the operation finishes.

```javascript
// Run in mongosh, connected to mongos
sh.stopBalancer();
db.adminCommand({
  reshardCollection: "app.orders",
  key: { customerId: 1 },
  forceRedistribution: true,
});
```

## 80: How does a unique index work on a sharded MongoDB collection?

A unique index on a sharded collection must include the shard key. Each shard only knows about its own documents, so MongoDB cannot enforce a unique value across shards unless the shard key is part of the index. A unique field that is not in the shard key needs a different design, such as a lookup collection.

## 81: Where do transactions run in a replicated database?

Writes in a transaction must go to the primary, because only the primary accepts writes. Reads inside a transaction should also use the primary so the transaction sees a consistent view. Most drivers handle this automatically, but you should check that the session does not use a secondary read preference.

## 82: How do you monitor shard balance in MongoDB?

Use sh.status to see the chunks on each shard and whether the balancer is running. Use collection.getShardDistribution in mongosh to see how much data each shard holds. If one shard has much more data than the others, check the shard key and the balancer.

## 83: How do you use change streams with a replica set in Node.js?

Change streams read the oplog through the driver, so they need a replica set or a sharded cluster. They are useful for cache invalidation, search index updates and sending events to other services. The app should store the resume token, so it can restart from the last event it processed.

```javascript
const { MongoClient } = require("mongodb");

const client = new MongoClient(process.env.MONGO_URI);
await client.connect();
const orders = client.db("app").collection("orders");

const stream = orders.watch([{ $match: { operationType: "insert" } }]);
for await (const change of stream) {
  console.log("new order", change.fullDocument._id);
}
```

## 84: How does logical replication help with zero-downtime migrations?

You can copy the existing data to the new server with logical replication, then keep the two in sync while the app still uses the old server. When the new server has caught up, you switch the app to it, with a short write pause. This avoids a long dump-and-restore window.

## 85: How do you publish only some columns with PostgreSQL logical replication?

Since PostgreSQL 15, a publication can list the columns to send for a table. This hides sensitive columns from subscribers and reduces the data sent over the network. Columns that are not listed are not replicated, so the subscriber table must still have the columns it needs.

```sql
CREATE PUBLICATION orders_public FOR TABLE orders (id, customer_id, status, total);
```

## 86: How do you add a read replica for reports without slowing the primary?

Create a new replica from a base backup, then point the reporting jobs to it. Keep reporting queries short and use a separate connection pool with its own limits. Watch the replica's lag, because long reports can delay replay when hot_standby_feedback is on.

## 87: How does Patroni help with PostgreSQL high availability?

Patroni runs next to each PostgreSQL server and stores the cluster state in a distributed store, such as etcd or Consul. The node that holds the leader key is the primary. If the leader stops renewing its key, Patroni promotes a standby and updates the key, so clients can find the new primary.

## 88: How do you roll out schema changes across shards?

Apply the change to one shard first, check that the app works, then apply it to the rest in small batches. Make changes backward compatible, such as adding a nullable column before the code uses it. Keep a record of which shards have the change, so deployments do not run against mixed schemas for long.

## 89: How do you check that a MySQL replica has caught up before a read?

Compare the replica's executed GTID set with the GTID of the write. The replica must include that GTID before the read is safe. The check is cheap, so you can run it before a read that must see a recent write.

```javascript
const mysql = require("mysql2/promise");

async function replicaHasGtid(replicaConn, gtid) {
  const [rows] = await replicaConn.query(
    "SELECT GTID_SUBSET(?, @@GLOBAL.gtid_executed) AS caught_up",
    [gtid],
  );
  return rows[0].caught_up === 1;
}
```

## 90: How do you pick between a hashed and a ranged shard key for time-series data?

A ranged key on time keeps recent data together, which helps queries over time windows. But all new writes go to the shard that holds the latest range, which can become a hot spot. A common fix is a compound key, such as device ID and time, so writes spread across devices and each device's data stays in order.

## 91: Why is an ever-increasing shard key a problem?

If every new document has a larger key, all new inserts go to the last chunk. That shard does all the write work while the others sit idle. Hashing the key, or putting a field with many values first, spreads the inserts.

## 92: What is the MongoDB balancer?

The balancer is a background process that moves chunks between shards to keep the data even. You can check it with sh.getBalancerState and pause it with sh.stopBalancer. Pause it during maintenance or large bulk loads, and turn it back on after.

## 93: What is a jumbo chunk?

A jumbo chunk is a chunk that cannot be split or moved because it is too large or all of its documents share one shard key value. The balancer skips it, so the shard can stay uneven. Fixing it usually means changing the shard key or resharding the data.

## 94: How do you back up a replicated PostgreSQL cluster?

Take a base backup from a standby with pg_basebackup, and keep archived WAL files so you can restore to a point in time. Use the -R option to write the standby configuration automatically. Test restores on a regular schedule, because a backup you have not restored is not proven to work.

## 95: How do you test that your app survives a primary failure?

Run a failover test in a staging environment. Stop or isolate the primary, then check that the app reconnects, retries safe operations and reports clear errors. Measure how long the writes are unavailable, and compare that with your target.

## 96: What is a read preference tag set in MongoDB?

Tag sets let you route reads to replica set members with specific tags, such as a region or a hardware class. For example, a reporting service can read only from members tagged analytics. Tags are set in the replica set configuration and passed through the read preference.

## 97: How does a Node.js app route reads across regions?

The app picks the closest read replica for each request, based on the region of the user or the server. Writes still go to the single primary region unless the design supports multiple writers. Latency is lower for reads, but a user far from the primary can still see slow writes.

## 98: How do you use a multi-document transaction across shards in MongoDB?

Start a session and run the operations in a transaction. MongoDB supports multi-document transactions across shards, but they cost more than single-shard transactions. Keep them short and touch as few shards as possible.

```javascript
const session = client.startSession();
try {
  await session.withTransaction(async () => {
    await accounts.updateOne(
      { _id: "a" },
      { $inc: { balance: -50 } },
      { session },
    );
    await accounts.updateOne(
      { _id: "b" },
      { $inc: { balance: 50 } },
      { session },
    );
  });
} finally {
  await session.endSession();
}
```

## 99: How do you size a replica set for a read-heavy app?

Start with the read rate per second and the work each query takes on a single server. Add replicas until the total read capacity is above the peak load with some margin. Keep at least three voting members for elections, and remember that each extra replica adds replication work for the primary.

## 100: What should you watch in production for a replicated database?

Watch replication lag, the number of connections, the time for failover and disk use for the WAL or binlog. Alert when a replica falls behind, when a replication slot stops moving, or when the primary has no standby. These problems often show up before users notice errors.

# Advanced Questions (101-150)

## 101: How does PostgreSQL streaming replication work internally?

The primary writes every change to WAL segments before it writes the data files. A walsender process on the primary streams WAL records to a walreceiver on the standby. The standby writes the records to its own WAL and replays them in the same order, so its data files match the primary.

## 102: How does MySQL semi-synchronous replication work?

After the source writes a transaction to its binlog, it waits for an acknowledgment from one replica that the transaction was received and written to the relay log. The source then returns success to the client. If no replica answers within the timeout, the source falls back to asynchronous mode, which can lose data if the source fails.

## 103: How does MySQL Group Replication reach agreement?

Group Replication uses a Paxos-style protocol to send each transaction to all members in the same total order. Each member certifies the transaction against the others, so conflicting writes are rejected. A transaction commits when a majority of the group has agreed, which lets the group keep running after a single member fails.

## 104: How does MongoDB decide that a write is committed on a majority?

The primary tracks the optime that each secondary has replicated. The majority commit point is the newest optime that a majority of voting members have. Writes at or before that point can be read with readConcern majority, and they will not be rolled back after a failover.

## 105: How does the MongoDB election protocol pick a new primary?

After the primary stops responding, a secondary becomes a candidate and asks the other members for votes. The protocol uses terms and the optime of each member, so a candidate with older data cannot win. A candidate needs a majority of votes, and the election uses randomized timeouts to avoid ties.

## 106: What happens to unreplicated writes after a MongoDB failover?

Writes that the old primary accepted but did not replicate to a majority are rolled back when the old primary rejoins. MongoDB saves the rolled-back documents in a rollback directory on that server. The application can avoid losing these writes by using write concern majority for important data.

## 107: How do you check whether a MongoDB query is targeted or broadcast?

Use explain on the query and read the winning plan. A targeted query names the shards it needs, while a broadcast query lists all shards. Check the executionStats for the number of documents examined, because a broadcast query often examines far more data than it returns.

```javascript
const plan = await orders.find({ customerId: 7 }).explain("executionStats");

console.log(plan.queryPlanner.winningPlan);
console.log(plan.executionStats.totalDocsExamined);
```

## 108: How do you design shard keys to avoid scatter-gather in a multi-tenant SaaS?

Put the tenant ID first in every shard key, and make sure every query filters on it. Then each tenant's queries go to one shard or a small set of shards. Shared reference data can be kept in a separate collection or copied to each shard, so it does not need a scatter query.

## 109: How does Vitess move data during a shard split?

Vitess uses VReplication to copy rows to the new shards while the source shard keeps serving traffic. It keeps the new shards in sync by reading the binlog. When they are caught up, Vitess briefly stops writes, switches traffic to the new shards and then removes the old copy.

## 110: How do you migrate data between shards without downtime?

Use a dual-write phase, where the app writes to both the old and new locations. Backfill the older rows in small batches, and check the new copy with a comparison job. When the copies match, switch reads to the new location, then stop writing to the old one.

## 111: How do you handle a transaction that spans two shards?

Two-phase commit can coordinate the change across shards, but it locks resources and can block when the coordinator fails. Most teams avoid it for high-traffic paths. A saga is a common alternative: each step commits on its own shard, and a compensating step undoes earlier steps if a later step fails.

## 112: How do you write a saga in Node.js for a cross-shard order?

Run each step as a separate operation, and record the progress. If a step fails, run the compensating actions for the steps that already succeeded, in reverse order. A workflow engine or a durable queue is safer than in-memory code, because the process can crash in the middle.

```javascript
async function placeOrder(order, steps) {
  const done = [];
  try {
    for (const step of steps) {
      await step.run(order);
      done.push(step);
    }
  } catch (err) {
    for (const step of done.reverse()) {
      await step.compensate(order);
    }
    throw err;
  }
}
```

## 113: How do you make cross-shard writes idempotent?

Give each request a unique idempotency key and store it with the result. Before running a write, check whether the key was already processed, and return the stored result if it was. This makes it safe to retry after a timeout, because the second attempt does not create a duplicate.

```javascript
async function chargeOnce(pool, key, amount) {
  const { rows } = await pool.query(
    "INSERT INTO payments (idempotency_key, amount) VALUES ($1, $2) ON CONFLICT (idempotency_key) DO NOTHING RETURNING id",
    [key, amount],
  );
  return rows.length > 0 ? "created" : "already processed";
}
```

## 114: How do you enforce a global unique value across shards?

Use a separate lookup table or service that holds every unique value and its owner. The write first claims the value in that table, then writes the row to its shard. A unique constraint in the lookup store enforces the rule, so two shards cannot take the same value.

## 115: How do you generate globally unique and roughly sorted IDs?

Use a time-based ID, such as UUIDv7 or a Snowflake-style ID with a shard or worker part. The time part keeps IDs roughly sorted, which helps index locality. The worker part keeps IDs unique without coordination. Choose a format that the database stores efficiently, such as a bigint for Snowflake IDs.

## 116: How does directory-based sharding work?

A directory service stores a map from each key or key range to a shard. The app asks the directory where a key lives, then talks to that shard. This gives you full control, and moving a key only needs a directory update. The directory becomes a critical dependency, so it needs replication and caching.

## 117: How do you avoid PostgreSQL standby queries being canceled by replay?

Set hot_standby_feedback on the standby so it tells the primary about its oldest running query. The primary then avoids vacuuming rows that the standby still needs. The cost is that the primary can grow bloated if a standby runs very long queries.

## 118: How do you get causal consistency in MongoDB?

Use a causally consistent session. The session tracks the operation time of each write, and later reads through the same session wait until the replica has reached that time. This gives read-your-writes and monotonic reads across members, without always reading from the primary.

```javascript
const session = client.startSession({ causalConsistency: true });
try {
  await orders.insertOne({ _id: "o1", total: 10 }, { session });
  const doc = await orders.findOne(
    { _id: "o1" },
    { session, readPreference: "secondary" },
  );
  console.log(doc);
} finally {
  await session.endSession();
}
```

## 119: What is logical decoding in PostgreSQL?

Logical decoding turns the WAL into a stream of row changes that a plugin can format. Output plugins such as pgoutput, used by logical replication, produce the change events. Logical decoding is the base for many change data capture tools that send changes to queues or search systems.

## 120: How do you use change streams for cache invalidation in Node.js?

Open a change stream on the collection and delete the matching cache keys when a change arrives. Keep the resume token, so a restart does not skip events. Also set a time-to-live on the cache entries, so a missed event does not keep stale data forever.

## 121: How does the MySQL binlog format affect replication?

STATEMENT logs the SQL text, which can replicate different results when the statement uses non-deterministic functions. ROW logs the actual changed rows, which is more accurate and is the default in current versions. MIXED switches between the two. Most modern systems use ROW.

## 122: How does MySQL parallel replication work?

Replicas can apply transactions in parallel when the source marks them as independent. The replica_parallel_workers setting controls how many workers run. Parallel replay is faster, but it needs careful testing, because the order of commits can differ from the source.

## 123: How do you detect data drift between a primary and its replicas?

Run a checksum tool, such as pt-table-checksum from Percona, which computes checksums in chunks on the source and replicas. Differences show where the data no longer matches. Fix the drift with a targeted sync, and find the cause, such as a statement that is not safe for replication.

## 124: How would you design replication for a region outage?

Run replicas in at least two regions, and use a primary in one region with a standby in another. Use asynchronous replication across regions to keep write latency low, and accept a small risk of data loss. Practice a regional failover, and set a clear recovery time and recovery point goal.

## 125: What are the risks of multi-primary writes?

Two primaries can accept conflicting writes to the same row, and the conflict must be resolved later. Resolution rules, such as last write wins, can silently lose data. Multi-primary setups work best when the data can be partitioned by region or owner, so conflicts are rare.

## 126: How does fencing prevent a stale primary from accepting writes?

Fencing makes sure the old primary cannot accept writes after a new primary is chosen. It can use a leader lease, a lock in a consensus store, or a shutdown command sent to the old node. Without fencing, a node that was briefly cut off can keep accepting writes and cause split brain.

## 127: How do you decide when to split a shard?

Track the data size, write rate and CPU of each shard, and split when one stays close to its limit. Split at a key boundary that cuts the load in half, based on real traffic, not guesses. Plan the split in advance, because it takes time to copy the data and check it.

## 128: How do you handle queries that do not include the shard key in MongoDB?

You can add a second collection that maps the other field to the shard key, which is a manual secondary index. You can also accept a scatter query for rare admin tasks, and run it against a read replica. For frequent queries, the better fix is often a different shard key.

## 129: How does MongoDB handle transactions that span several shards?

The transaction coordinator on each shard tracks the transaction, and one shard is chosen to commit it. Each shard holds locks and snapshots for the transaction, which uses more memory and time. Keep these transactions short, and check that the operations really need to be atomic.

## 130: How do isolation levels and replicas interact in PostgreSQL?

Each transaction on a hot standby sees a snapshot of the data at the replay point. Reads on the standby cannot see changes that have not been replayed yet. Isolation levels still apply, but the snapshot is only as new as the replay position, so lag shows up as stale data.

## 131: How would you plan read scaling for a Node.js app at 10,000 requests per second?

Measure the reads that can tolerate lag, and move those to replicas first. Cache hot results in Redis with short expiry. Use connection pools sized to each database's limits, and add replicas until the load per server is comfortable. Track lag so the app can fall back to the primary when a replica is too far behind.

## 132: How do you handle hot keys, such as a celebrity account, in a sharded system?

A hot key sends most of its traffic to one shard, even when the rest of the shards are idle. You can cache the value in memory, split the key into several sub-keys, or use key salting so writes spread across several rows. Reads then combine the sub-keys, which is extra work but spreads the load.

## 133: How do you test a sharding strategy before production?

Load a copy of production-like data into a test cluster with the same shard count. Run the real query patterns and check which queries are targeted and which are broadcast. Simulate adding a shard and measure how much data moves and how long it takes.

## 134: How do you upgrade a PostgreSQL major version with logical replication?

Set up a new server on the new version, and create a publication on the old server. Create a subscription on the new server, wait for the initial copy to finish, and let the lag reach near zero. Then stop writes briefly, check the sequences, and switch the app to the new server.

## 135: How do semi-synchronous and asynchronous replication differ for data loss?

With asynchronous replication, the recovery point objective can be seconds or more, because committed writes may not have reached a replica. With semi-synchronous or synchronous replication, a committed write is on at least one other server, so a single-node failure loses nothing. The trade-off is higher write latency.

## 136: What are RPO and RTO, and how do replicas affect them?

The recovery point objective, or RPO, is the amount of data you can afford to lose. The recovery time objective, or RTO, is how long the service can be down. Synchronous replicas and automatic failover lower both numbers, while backups and manual failover usually raise them.

## 137: How does Patroni handle an old primary that rejoins after a failover?

When the old primary comes back, Patroni sees that it is no longer the leader and starts it as a standby. If the old primary has timeline changes that the new primary does not have, pg_rewind can rewind its data to the point where the histories split. Then it starts replicating from the new primary.

## 138: What does pg_rewind do after a failover?

pg_rewind resets the data directory of an old primary to the point where it diverged from the new primary. It reads the WAL and copies only the changed blocks, which is faster than a full base backup. The cluster must have wal_log_hints or data checksums enabled for pg_rewind to work.

## 139: How do you prevent stale reads after a replica is promoted?

Fence the old primary so it cannot accept writes, then point the app to the new primary through a single endpoint or a proxy. Clients should drop connections to the old node and retry against the new one. Without these steps, some clients may keep reading from a node that no longer holds the latest data.

## 140: How do ProxySQL or MySQL Router route read and write traffic?

These proxies sit between the app and the MySQL servers. ProxySQL uses query rules to send SELECT statements to replicas and other statements to the source. MySQL Router routes connections to the right instance based on the cluster metadata. The app connects to one address, and the proxy handles the routing.

## 141: How do you handle an unknown commit outcome after a failover?

A timeout or lost connection does not always mean the write failed. The write may have committed just before the failure. The safe approach is to use idempotency keys or a unique token in the row, then check whether it exists before retrying.

## 142: What are retryable writes in MongoDB?

Retryable writes let the driver retry some write operations once after a network error or a failover, without the app seeing an error. The driver adds a transaction number, so the server can tell whether the write already ran. The option is on by default in current drivers, and it covers single-document writes and some multi-document operations.

## 143: How do you combine sharding with TTL data in MongoDB?

A TTL index removes old documents in the background, and it runs on each shard. Choose a shard key that keeps recent data spread out and makes the delete work even across shards. Check that the TTL deletes do not create a hot spot on one shard.

## 144: How do you secure replication traffic?

Use TLS between members, and require authentication for replication users. In PostgreSQL, limit replication connections in pg_hba.conf to the standby addresses. In MongoDB, use keyfile or x.509 authentication for members. Keep the replication credentials separate from application credentials.

## 145: How does Citus handle reference tables and distributed queries?

A reference table is copied to every worker, so joins with it are local on each node. A distributed table is split by its distribution column. Queries that filter on the distribution column go to one worker, while others run on all workers and merge the results. Choosing the right distribution column is the main design decision.

## 146: How would you design sharding for an e-commerce app?

Shard orders and carts by customer ID, since most reads are for one customer's data. Keep product catalog data in a shared store or replicate it, because it is read by many users and changes less often. Use a search engine for product search instead of cross-shard queries, and plan how inventory updates stay correct across shards.

## 147: How do you reshard a MongoDB collection to fix a bad shard key?

Use reshardCollection with the new shard key, so MongoDB copies the data into the new layout. Plan for the extra disk space the copy needs, and stop the balancer during the operation. Test on a copy of the data first, because the operation can block writes briefly at the end.

## 148: How does the MongoDB config server replica set keep metadata safe?

The config servers run as a replica set, so the cluster metadata is copied to several members. If the config primary fails, the other members elect a new one, and the routers keep working with the metadata they already have. Losing the config set blocks metadata changes, so it needs the same care as a data replica set.

## 149: What are the limits of automatic failover with only two nodes?

With two nodes, a network split leaves each side with one vote, so neither side has a majority. An automatic failover can then cause split brain, or it can block. A third voting node, such as an arbiter or a small witness server, gives the cluster a majority and makes failover safe.

## 150: When would you choose read replicas and vertical scaling over sharding?

Choose these first when the data fits on one large server and the problem is read load or a growing server. They keep queries simple, transactions work normally and operations stay easier. Sharding is worth the extra complexity only when the data or the write rate is more than one server can handle, or when a single node's limits block growth.
