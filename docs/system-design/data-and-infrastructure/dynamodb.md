# System Design with DynamoDB Interview Questions and Answers

_Last updated: December 13, 2026_

This file contains 150 questions and answers about designing and scaling systems on Amazon DynamoDB: 50 easy, 50 moderate and 50 advanced. The easy questions cover core concepts as they apply to DynamoDB design, the moderate questions cover practical patterns, integrations and debugging, and the advanced questions cover scale, internals, failure modes, security and scenario-based design. The answers target the current DynamoDB service and the AWS SDK for JavaScript v3 (`@aws-sdk/client-dynamodb` and `@aws-sdk/lib-dynamodb`), and the code examples are in Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Amazon DynamoDB and what kind of workload is it built for?](#1-what-is-amazon-dynamodb-and-what-kind-of-workload-is-it-built-for)
- [2: What is a primary key in DynamoDB, and what are the two types?](#2-what-is-a-primary-key-in-dynamodb-and-what-are-the-two-types)
- [3: What is the difference between a partition key and a sort key?](#3-what-is-the-difference-between-a-partition-key-and-a-sort-key)
- [4: Why does DynamoDB ask you to design around access patterns instead of entities?](#4-why-does-dynamodb-ask-you-to-design-around-access-patterns-instead-of-entities)
- [5: What is a single-table design and why do teams use it?](#5-what-is-a-single-table-design-and-why-do-teams-use-it)
- [6: What is an item and what is its size limit?](#6-what-is-an-item-and-what-is-its-size-limit)
- [7: What is an attribute in DynamoDB and which data types can it hold?](#7-what-is-an-attribute-in-dynamodb-and-which-data-types-can-it-hold)
- [8: Why does DynamoDB have no joins, and how do you handle related data instead?](#8-why-does-dynamodb-have-no-joins-and-how-do-you-handle-related-data-instead)
- [9: What is a Query and how does it differ from a Scan?](#9-what-is-a-query-and-how-does-it-differ-from-a-scan)
- [10: Why should you avoid Scan in production code paths?](#10-why-should-you-avoid-scan-in-production-code-paths)
- [11: What is a Global Secondary Index (GSI) and why would you add one?](#11-what-is-a-global-secondary-index-gsi-and-why-would-you-add-one)
- [12: What is a Local Secondary Index (LSI) and how does it differ from a GSI?](#12-what-is-a-local-secondary-index-lsi-and-how-does-it-differ-from-a-gsi)
- [13: What is a projection in a secondary index and what are the options?](#13-what-is-a-projection-in-a-secondary-index-and-what-are-the-options)
- [14: What is eventual consistency versus strong consistency for reads?](#14-what-is-eventual-consistency-versus-strong-consistency-for-reads)
- [15: What is the difference between read capacity units and write capacity units?](#15-what-is-the-difference-between-read-capacity-units-and-write-capacity-units)
- [16: What does one WCU and one RCU represent in terms of item size?](#16-what-does-one-wcu-and-one-rcu-represent-in-terms-of-item-size)
- [17: What is the difference between on-demand and provisioned capacity modes?](#17-what-is-the-difference-between-on-demand-and-provisioned-capacity-modes)
- [18: What are the table classes Standard and Standard-Infrequent Access?](#18-what-are-the-table-classes-standard-and-standard-infrequent-access)
- [19: What is TTL in DynamoDB and how is it used?](#19-what-is-ttl-in-dynamodb-and-how-is-it-used)
- [20: What are DynamoDB Streams?](#20-what-are-dynamodb-streams)
- [21: What is a conditional write and why is it useful?](#21-what-is-a-conditional-write-and-why-is-it-useful)
- [22: What is a DynamoDB transaction and what is the basic limit on it?](#22-what-is-a-dynamodb-transaction-and-what-is-the-basic-limit-on-it)
- [23: What is a batch write operation and what are its limits?](#23-what-is-a-batch-write-operation-and-what-are-its-limits)
- [24: What is pagination in Query and how do LastEvaluatedKey and Limit work?](#24-what-is-pagination-in-query-and-how-do-lastevaluatedkey-and-limit-work)
- [25: What is a Global Table?](#25-what-is-a-global-table)
- [26: What is DAX?](#26-what-is-dax)
- [27: How does DynamoDB encrypt data at rest?](#27-how-does-dynamodb-encrypt-data-at-rest)
- [28: What is point-in-time recovery (PITR)?](#28-what-is-point-in-time-recovery-pitr)
- [29: Does a FilterExpression reduce the cost of a query?](#29-does-a-filterexpression-reduce-the-cost-of-a-query)
- [30: How do PutItem, UpdateItem and DeleteItem differ in how they change an item?](#30-how-do-putitem-updateitem-and-deleteitem-differ-in-how-they-change-an-item)
- [31: What is a projection expression and why use one?](#31-what-is-a-projection-expression-and-why-use-one)
- [32: What is an item collection?](#32-what-is-an-item-collection)
- [33: What is a hot partition at a basic level?](#33-what-is-a-hot-partition-at-a-basic-level)
- [34: What is the composite key naming pattern with PK and SK?](#34-what-is-the-composite-key-naming-pattern-with-pk-and-sk)
- [35: Do global secondary indexes consume the table's throughput?](#35-do-global-secondary-indexes-consume-the-tables-throughput)
- [36: What is @aws-sdk/lib-dynamodb and why use it?](#36-what-is-aws-sdklib-dynamodb-and-why-use-it)
- [37: Are GSI partition key values required to be unique?](#37-are-gsi-partition-key-values-required-to-be-unique)
- [38: What is the difference between a key attribute and a non-key attribute in an index?](#38-what-is-the-difference-between-a-key-attribute-and-a-non-key-attribute-in-an-index)
- [39: What does ReturnValues do in an update or put request?](#39-what-does-returnvalues-do-in-an-update-or-put-request)
- [40: What does ScanIndexForward do in a Query?](#40-what-does-scanindexforward-do-in-a-query)
- [41: Why use BatchGetItem instead of many GetItem calls?](#41-why-use-batchgetitem-instead-of-many-getitem-calls)
- [42: How should you explain DynamoDB versus a relational database in a system design interview?](#42-how-should-you-explain-dynamodb-versus-a-relational-database-in-a-system-design-interview)
- [43: What is a sparse index and why is it useful?](#43-what-is-a-sparse-index-and-why-is-it-useful)
- [44: What is the difference between a KeyConditionExpression and a FilterExpression?](#44-what-is-the-difference-between-a-keyconditionexpression-and-a-filterexpression)
- [45: What are reserved words, and why do expressions use ExpressionAttributeNames?](#45-what-are-reserved-words-and-why-do-expressions-use-expressionattributenames)
- [46: What must you define when creating a DynamoDB table?](#46-what-must-you-define-when-creating-a-dynamodb-table)
- [47: What is DynamoDB Local and how is it used in development?](#47-what-is-dynamodb-local-and-how-is-it-used-in-development)
- [48: How many global secondary indexes can a table have?](#48-how-many-global-secondary-indexes-can-a-table-have)
- [49: How does DynamoDB bill for storage?](#49-how-does-dynamodb-bill-for-storage)
- [50: When should you use GetItem instead of Query?](#50-when-should-you-use-getitem-instead-of-query)

### Moderate Questions (51-100)

- [51: How do you model a one-to-many relationship, such as a customer and their orders?](#51-how-do-you-model-a-one-to-many-relationship-such-as-a-customer-and-their-orders)
- [52: How do you model a many-to-many relationship?](#52-how-do-you-model-a-many-to-many-relationship)
- [53: How do you use the sort key for time-ordered data?](#53-how-do-you-use-the-sort-key-for-time-ordered-data)
- [54: How do you paginate a feed in DynamoDB, and why not use offsets?](#54-how-do-you-paginate-a-feed-in-dynamodb-and-why-not-use-offsets)
- [55: How do you use a sparse GSI for "open" items?](#55-how-do-you-use-a-sparse-gsi-for-open-items)
- [56: How do you enforce a unique attribute such as an email address?](#56-how-do-you-enforce-a-unique-attribute-such-as-an-email-address)
- [57: How do you implement optimistic locking?](#57-how-do-you-implement-optimistic-locking)
- [58: How do you implement an atomic counter?](#58-how-do-you-implement-an-atomic-counter)
- [59: How do you move money between two accounts safely?](#59-how-do-you-move-money-between-two-accounts-safely)
- [60: How do you handle a canceled transaction?](#60-how-do-you-handle-a-canceled-transaction)
- [61: When do you choose a transaction instead of a conditional write?](#61-when-do-you-choose-a-transaction-instead-of-a-conditional-write)
- [62: How do you process DynamoDB Streams with Lambda?](#62-how-do-you-process-dynamodb-streams-with-lambda)
- [63: How do you make writes idempotent?](#63-how-do-you-make-writes-idempotent)
- [64: How do you implement soft deletes?](#64-how-do-you-implement-soft-deletes)
- [65: How do you use TTL for session expiry, and what are the caveats?](#65-how-do-you-use-ttl-for-session-expiry-and-what-are-the-caveats)
- [66: How do you handle payloads larger than the 400 KB item limit?](#66-how-do-you-handle-payloads-larger-than-the-400-kb-item-limit)
- [67: How do you choose between on-demand and provisioned with auto scaling?](#67-how-do-you-choose-between-on-demand-and-provisioned-with-auto-scaling)
- [68: How do you estimate capacity for a workload?](#68-how-do-you-estimate-capacity-for-a-workload)
- [69: Why do you still pay for items removed by a FilterExpression?](#69-why-do-you-still-pay-for-items-removed-by-a-filterexpression)
- [70: How do you update a nested attribute or a list element?](#70-how-do-you-update-a-nested-attribute-or-a-list-element)
- [71: How do you handle UnprocessedItems in BatchWriteItem?](#71-how-do-you-handle-unprocesseditems-in-batchwriteitem)
- [72: How do you deal with eventual consistency in a GSI for read-after-write?](#72-how-do-you-deal-with-eventual-consistency-in-a-gsi-for-read-after-write)
- [73: How should you create the DynamoDB client in an AWS Lambda function?](#73-how-should-you-create-the-dynamodb-client-in-an-aws-lambda-function)
- [74: How do you configure retries and backoff in the SDK?](#74-how-do-you-configure-retries-and-backoff-in-the-sdk)
- [75: How do you run a parallel Scan for a batch job?](#75-how-do-you-run-a-parallel-scan-for-a-batch-job)
- [76: How do you export a table to S3 and bring data back in?](#76-how-do-you-export-a-table-to-s3-and-bring-data-back-in)
- [77: How do you add a new GSI to a live table safely?](#77-how-do-you-add-a-new-gsi-to-a-live-table-safely)
- [78: How do you send DynamoDB changes to analytics or search?](#78-how-do-you-send-dynamodb-changes-to-analytics-or-search)
- [79: How do you build a leaderboard on DynamoDB?](#79-how-do-you-build-a-leaderboard-on-dynamodb)
- [80: How do you handle a hot key for a trending item with write sharding?](#80-how-do-you-handle-a-hot-key-for-a-trending-item-with-write-sharding)
- [81: How do you design a GSI for querying by status and date?](#81-how-do-you-design-a-gsi-for-querying-by-status-and-date)
- [82: Which CloudWatch metrics should you watch for a DynamoDB table?](#82-which-cloudwatch-metrics-should-you-watch-for-a-dynamodb-table)
- [83: How do you debug throttling errors?](#83-how-do-you-debug-throttling-errors)
- [84: Why does a Query return fewer items than I expected?](#84-why-does-a-query-return-fewer-items-than-i-expected)
- [85: How do you test DynamoDB code locally?](#85-how-do-you-test-dynamodb-code-locally)
- [86: How do you debug a ValidationException?](#86-how-do-you-debug-a-validationexception)
- [87: How do you build a rate limiter on DynamoDB?](#87-how-do-you-build-a-rate-limiter-on-dynamodb)
- [88: How do you choose between DynamoDB and Aurora or PostgreSQL in practice?](#88-how-do-you-choose-between-dynamodb-and-aurora-or-postgresql-in-practice)
- [89: How do you implement a distributed lock with DynamoDB?](#89-how-do-you-implement-a-distributed-lock-with-dynamodb)
- [90: How do you store time-series data in DynamoDB?](#90-how-do-you-store-time-series-data-in-dynamodb)
- [91: How do you model a shopping cart?](#91-how-do-you-model-a-shopping-cart)
- [92: How do you keep a current-state item and an append-only history together?](#92-how-do-you-keep-a-current-state-item-and-an-append-only-history-together)
- [93: When should you use a saga instead of a DynamoDB transaction?](#93-when-should-you-use-a-saga-instead-of-a-dynamodb-transaction)
- [94: How do you use DAX in a read-heavy workload?](#94-how-do-you-use-dax-in-a-read-heavy-workload)
- [95: How do you use Global Tables for multi-Region reads and writes?](#95-how-do-you-use-global-tables-for-multi-region-reads-and-writes)
- [96: How do you back up a DynamoDB table?](#96-how-do-you-back-up-a-dynamodb-table)
- [97: How do you combine DynamoDB with OpenSearch for search?](#97-how-do-you-combine-dynamodb-with-opensearch-for-search)
- [98: How do you handle schema evolution in DynamoDB?](#98-how-do-you-handle-schema-evolution-in-dynamodb)
- [99: How do you choose GSI projections to limit cost?](#99-how-do-you-choose-gsi-projections-to-limit-cost)
- [100: Can you use DynamoDB as a queue, and when is that a bad idea?](#100-can-you-use-dynamodb-as-a-queue-and-when-is-that-a-bad-idea)

### Advanced Questions (101-150)

- [101: Design an e-commerce order system on DynamoDB.](#101-design-an-e-commerce-order-system-on-dynamodb)
- [102: Design a social feed: fan-out on write or fan-out on read?](#102-design-a-social-feed-fan-out-on-write-or-fan-out-on-read)
- [103: Design a leaderboard for millions of players.](#103-design-a-leaderboard-for-millions-of-players)
- [104: How does DynamoDB partition data internally?](#104-how-does-dynamodb-partition-data-internally)
- [105: How does adaptive capacity work, and what are its limits?](#105-how-does-adaptive-capacity-work-and-what-are-its-limits)
- [106: What is the per-partition throughput limit, and how does it shape a design?](#106-what-is-the-per-partition-throughput-limit-and-how-does-it-shape-a-design)
- [107: How do you find and fix hot partitions in production?](#107-how-do-you-find-and-fix-hot-partitions-in-production)
- [108: Compare fixed-suffix and calculated-suffix write sharding.](#108-compare-fixed-suffix-and-calculated-suffix-write-sharding)
- [109: How do you handle scatter-gather reads across shards, and what do they cost?](#109-how-do-you-handle-scatter-gather-reads-across-shards-and-what-do-they-cost)
- [110: How do you design around the 10 GB item collection limit with an LSI?](#110-how-do-you-design-around-the-10-gb-item-collection-limit-with-an-lsi)
- [111: What happens to base table writes when a GSI is throttled?](#111-what-happens-to-base-table-writes-when-a-gsi-is-throttled)
- [112: Why are GSIs eventually consistent, and how does that affect write-heavy systems?](#112-why-are-gsis-eventually-consistent-and-how-does-that-affect-write-heavy-systems)
- [113: How do transactions work internally, and what does their cost mean at scale?](#113-how-do-transactions-work-internally-and-what-does-their-cost-mean-at-scale)
- [114: What isolation and consistency guarantees do transactions give compared with single-item writes?](#114-what-isolation-and-consistency-guarantees-do-transactions-give-compared-with-single-item-writes)
- [115: How do you handle TransactionConflictException under contention?](#115-how-do-you-handle-transactionconflictexception-under-contention)
- [116: How do you use ClientRequestToken with TransactWriteItems?](#116-how-do-you-use-clientrequesttoken-with-transactwriteitems)
- [117: What ordering guarantees does DynamoDB Streams provide?](#117-what-ordering-guarantees-does-dynamodb-streams-provide)
- [118: How do you design consumers when Streams can deliver duplicates?](#118-how-do-you-design-consumers-when-streams-can-deliver-duplicates)
- [119: How do you recover when a stream consumer falls more than 24 hours behind?](#119-how-do-you-recover-when-a-stream-consumer-falls-more-than-24-hours-behind)
- [120: How do you implement the outbox pattern with DynamoDB and Streams?](#120-how-do-you-implement-the-outbox-pattern-with-dynamodb-and-streams)
- [121: How do Global Tables resolve write conflicts, and how do you design around them?](#121-how-do-global-tables-resolve-write-conflicts-and-how-do-you-design-around-them)
- [122: How do you design for replication lag in Global Tables?](#122-how-do-you-design-for-replication-lag-in-global-tables)
- [123: How does DAX work internally, and when does it not help?](#123-how-does-dax-work-internally-and-when-does-it-not-help)
- [124: How do you design for failure in a DynamoDB-backed service?](#124-how-do-you-design-for-failure-in-a-dynamodb-backed-service)
- [125: How do you optimize DynamoDB cost at scale?](#125-how-do-you-optimize-dynamodb-cost-at-scale)
- [126: How do you isolate tenants with IAM fine-grained access control?](#126-how-do-you-isolate-tenants-with-iam-fine-grained-access-control)
- [127: How do you keep DynamoDB traffic private and encrypted with your own keys?](#127-how-do-you-keep-dynamodb-traffic-private-and-encrypted-with-your-own-keys)
- [128: How do you plan recovery targets for DynamoDB data?](#128-how-do-you-plan-recovery-targets-for-dynamodb-data)
- [129: How do you migrate a table when the primary key must change?](#129-how-do-you-migrate-a-table-when-the-primary-key-must-change)
- [130: Should a multi-tenant SaaS use one shared table or a table per tenant?](#130-should-a-multi-tenant-saas-use-one-shared-table-or-a-table-per-tenant)
- [131: How do you handle high-volume counters and aggregations?](#131-how-do-you-handle-high-volume-counters-and-aggregations)
- [132: How would you build a distributed quota system across Regions?](#132-how-would-you-build-a-distributed-quota-system-across-regions)
- [133: How do you design a notification inbox or event log?](#133-how-do-you-design-a-notification-inbox-or-event-log)
- [134: How do you ingest time-series data without a hot partition on the current time?](#134-how-do-you-ingest-time-series-data-without-a-hot-partition-on-the-current-time)
- [135: When should you use GSIs and when should you use OpenSearch for filtering?](#135-when-should-you-use-gsis-and-when-should-you-use-opensearch-for-filtering)
- [136: How do you get read-your-writes across replicas and sessions?](#136-how-do-you-get-read-your-writes-across-replicas-and-sessions)
- [137: Why can pagination through a GSI show duplicates or skip items?](#137-why-can-pagination-through-a-gsi-show-duplicates-or-skip-items)
- [138: How do you design clients to handle throttling gracefully?](#138-how-do-you-design-clients-to-handle-throttling-gracefully)
- [139: A service's DynamoDB latency spiked. What do you check?](#139-a-services-dynamodb-latency-spiked-what-do-you-check)
- [140: How do you prepare a table for a flash sale spike?](#140-how-do-you-prepare-a-table-for-a-flash-sale-spike)
- [141: How do you run analytics on DynamoDB data without Scans?](#141-how-do-you-run-analytics-on-dynamodb-data-without-scans)
- [142: How do you model graph-like relationships in DynamoDB?](#142-how-do-you-model-graph-like-relationships-in-dynamodb)
- [143: How do you delete data at scale without hurting the table?](#143-how-do-you-delete-data-at-scale-without-hurting-the-table)
- [144: When should you use optimistic locking and when pessimistic locking with DynamoDB?](#144-when-should-you-use-optimistic-locking-and-when-pessimistic-locking-with-dynamodb)
- [145: How do you build an audit trail that cannot be changed?](#145-how-do-you-build-an-audit-trail-that-cannot-be-changed)
- [146: How would you store chat messages in DynamoDB?](#146-how-would-you-store-chat-messages-in-dynamodb)
- [147: How would you compare DynamoDB with a self-managed Cassandra cluster for a write-heavy system?](#147-how-would-you-compare-dynamodb-with-a-self-managed-cassandra-cluster-for-a-write-heavy-system)
- [148: How would you design a URL shortener on DynamoDB?](#148-how-would-you-design-a-url-shortener-on-dynamodb)
- [149: How would you design inventory reservation for a flash sale?](#149-how-would-you-design-inventory-reservation-for-a-flash-sale)
- [150: How do you detect and repair data that is out of step across items and GSIs?](#150-how-do-you-detect-and-repair-data-that-is-out-of-step-across-items-and-gsis)

---

# Easy Questions (1-50)

## 1: What is Amazon DynamoDB and what kind of workload is it built for?

DynamoDB is a fully managed key-value and document database from AWS. You do not manage servers, disks or replicas, and the service scales throughput up and down for you. It fits workloads with a known set of access patterns, high request volume, and a need for single-digit millisecond latency at any scale, such as carts, sessions, user profiles, IoT telemetry and order lookups. It is a poor fit for ad hoc reporting or workloads where the queries are not known up front.

## 2: What is a primary key in DynamoDB, and what are the two types?

Every table has a primary key that uniquely identifies an item. A simple primary key is a partition key alone, so every item needs a distinct value for it. A composite primary key is a partition key plus a sort key, so the pair must be unique, and many items can share the same partition key value as long as their sort keys differ. The partition key decides which storage partition holds the item, so it is the most important choice in the table design.

## 3: What is the difference between a partition key and a sort key?

The partition key is hashed to choose the physical partition where the item lives. The sort key orders the items that share the same partition key value, and it lets you query ranges with operators such as `begins_with`, `between`, `<` and `>`. A query must always specify an exact value for the partition key, and it can add a condition on the sort key. This is why a good key design puts the entity you group by in the partition key and the ordering or filtering dimension in the sort key.

## 4: Why does DynamoDB ask you to design around access patterns instead of entities?

A relational database normalizes data and lets you join tables later, but DynamoDB has no joins and it is fast only when you read by key. So you list every read and write your application makes, then shape keys and indexes so each pattern is a single Query or GetItem. Designing per entity first often leads to many round trips or expensive Scans. Writing the access pattern list before the table is the first step in every DynamoDB design review.

## 5: What is a single-table design and why do teams use it?

Single-table design stores several entity types, such as users, orders and order lines, in one table. Keys are generic (for example `PK` and `SK`) and prefixed with the entity type, like `USER#42` or `ORDER#2026-0113`. Related items share a partition key, so one Query can return a customer and their recent orders in one round trip. The trade-off is that the design is harder to read, and schema changes need careful planning, so many teams use it only when the access patterns justify it.

## 6: What is an item and what is its size limit?

An item is a single record in a table, and it is the unit of read and write. The maximum item size is 400 KB, and that limit counts attribute names as well as values. Items that need to be larger should keep their big payload in Amazon S3 and store only a pointer, such as the S3 key, in DynamoDB. Keeping items small also lowers the cost of every read and write because capacity is charged by item size.

## 7: What is an attribute in DynamoDB and which data types can it hold?

An attribute is a named value inside an item. DynamoDB is schemaless apart from the key attributes, so items in the same table can have different attributes. The scalar types are string (S), number (N), binary (B) and boolean (BOOL) and null (NULL). The document types are list (L), map (M), string set (SS), number set (NS) and binary set (BS). Numbers are stored with up to 38 digits of precision, so large integer IDs are safer as strings.

## 8: Why does DynamoDB have no joins, and how do you handle related data instead?

DynamoDB has no join operation, so related data is either stored together or fetched with the keys you already know. You can place related items under one partition key so a single Query returns them, or you can denormalize by copying the fields you need into the parent item. When neither works, you issue a second read using a key taken from the first read, or you use a secondary index. The design choice is made at write time, so a change to shared data may require updating several copies.

## 9: What is a Query and how does it differ from a Scan?

A Query reads items that share one partition key value, and it can filter the sort key with a key condition. Its cost depends on the items it reads, not on the size of the table. A Scan reads every item in a table or index, one page at a time, and it charges for all of them even when you apply a filter. Query is the normal access path in DynamoDB, and Scan is for offline jobs, small tables or one-off exports.

## 10: Why should you avoid Scan in production code paths?

A Scan reads the whole table or index, so its latency and cost grow with table size rather than with the result size. Each call returns at most 1 MB, so large tables need many paginated calls, and a filter expression does not reduce the capacity consumed. A Scan on a hot user-facing path also competes with other traffic for throughput and can throttle the application. If you find yourself scanning, the fix is usually a new key or a Global Secondary Index that matches the query.

## 11: What is a Global Secondary Index (GSI) and why would you add one?

A GSI is an index with its own partition key and optional sort key, which you can choose freely, unlike the base table. It lets you query by an attribute that is not part of the table's primary key, such as querying orders by status or customers by email. A GSI is a separate copy of the projected attributes, updated asynchronously when the base table changes. Each GSI has its own provisioned or on-demand throughput and its own cost.

## 12: What is a Local Secondary Index (LSI) and how does it differ from a GSI?

An LSI keeps the same partition key as the base table and adds a different sort key, so it gives another sort order within each partition. An LSI must be created when the table is created, and it cannot be added or removed later. LSIs support strongly consistent reads, and they share the throughput of the base table. Because of the partition key restriction, an LSI cannot query across different partition key values, which a GSI can do.

## 13: What is a projection in a secondary index and what are the options?

A projection defines which attributes are copied into an index. The three options are KEYS_ONLY (only the table and index keys), INCLUDE (the keys plus a named list of non-key attributes), and ALL (every attribute). A narrow projection keeps the index small and cheap to write, but then a query that needs other fields has to fetch them from the base table with a second read. Choosing the projection is a cost trade-off between storage, write cost and read round trips.

## 14: What is eventual consistency versus strong consistency for reads?

By default a read is eventually consistent, which means it may return data that was written a moment earlier and not yet replicated to every storage node. A read with `ConsistentRead: true` returns the most recent committed write, and it costs twice as much read capacity. Strongly consistent reads are available on the base table and on LSIs, but not on GSIs, which are always eventually consistent. Use strong reads when a user must see their own write immediately, such as after changing a password.

## 15: What is the difference between read capacity units and write capacity units?

Read capacity units (RCUs) measure reads, and write capacity units (WCUs) measure writes, so every table has a read budget and a write budget. A strongly consistent read of up to 4 KB costs 1 RCU, and an eventually consistent read of the same size costs 0.5 RCU. A standard write of up to 1 KB costs 1 WCU. Transactional reads and writes cost twice as much. Reads and writes are metered separately, so a read-heavy workload should not be sized with write units in mind.

## 16: What does one WCU and one RCU represent in terms of item size?

One WCU covers one write of an item up to 1 KB, and larger items are rounded up to the next 1 KB boundary. One RCU covers one strongly consistent read of an item up to 4 KB, rounded up in the same way. A 3.5 KB item therefore costs 4 WCU to write and 1 RCU to read strongly. Shrinking attribute names and storing large blobs elsewhere are the simplest ways to lower these costs.

## 17: What is the difference between on-demand and provisioned capacity modes?

On-demand mode charges per read and write request and scales automatically with traffic, so you do not set capacity. Provisioned mode lets you set a read and write capacity per table, and optional auto scaling adjusts it between minimum and maximum values. Provisioned mode is usually cheaper for steady, predictable traffic, and on-demand suits spiky or unknown traffic. You can switch between the two modes, but AWS limits how often you can switch back and forth.

## 18: What are the table classes Standard and Standard-Infrequent Access?

The table class sets the storage tier for a table. Standard is the default and is best for tables that are read or written often. Standard-Infrequent Access (Standard-IA) has lower storage prices and higher per-request prices, so it suits large tables that are kept for compliance or history and rarely accessed. Changing the class does not change the key design, and it is a cost decision you can make per table.

## 19: What is TTL in DynamoDB and how is it used?

Time to Live (TTL) lets you set an attribute that holds an epoch timestamp in seconds, and DynamoDB deletes items after that time passes. It is used for sessions, cache-like records, temporary tokens and event logs that should expire automatically. Deletion is done in the background and is free, and it usually happens within about 48 hours of expiry, so expired items can still be returned by reads for a while. Application code must check the expiry time itself if it needs strict cut-offs.

## 20: What are DynamoDB Streams?

DynamoDB Streams is a time-ordered log of the changes made to a table's items. Each record describes an insert, update or delete, and it can include the new image, the old image, both, or only the keys. Streams keep records for 24 hours, and they are often consumed by AWS Lambda to update search indexes, send notifications, or fan out events. Streams are the basis for most event-driven designs built on DynamoDB.

## 21: What is a conditional write and why is it useful?

A conditional write includes a ConditionExpression that DynamoDB evaluates atomically before it writes. If the condition is false, the write is rejected with a ConditionalCheckFailedException and nothing changes. Common uses are preventing overwrites with `attribute_not_exists(PK)` and enforcing optimistic locking with a version number. Conditional writes are the main tool for correctness in DynamoDB, because there are no multi-step transactions by default.

```javascript
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, PutCommand } from "@aws-sdk/lib-dynamodb";

const doc = DynamoDBDocumentClient.from(new DynamoDBClient({}));

// Create the user only if no item with this key exists yet.
await doc.send(
  new PutCommand({
    TableName: "Users",
    Item: { PK: "USER#42", SK: "PROFILE", email: "a@example.com" },
    ConditionExpression: "attribute_not_exists(PK)",
  }),
);
```

## 22: What is a DynamoDB transaction and what is the basic limit on it?

A transaction groups up to 100 actions, such as Put, Update, Delete and ConditionCheck, across one or more tables in the same account and Region. The actions succeed or fail together, and the total size of the items cannot exceed 4 MB. Transactions cost twice the normal read and write capacity. Use them when several items must change together, such as moving money between two accounts or creating an order with its line items.

## 23: What is a batch write operation and what are its limits?

BatchWriteItem puts or deletes up to 25 items in one request, and the total request size is capped at 16 MB. Batches are not atomic, and they do not support condition expressions, so some items can succeed while others fail. Failed items are returned in `UnprocessedItems`, and the caller must retry them with backoff. BatchGetItem works the same way for reads, with up to 100 keys per request.

## 24: What is pagination in Query and how do LastEvaluatedKey and Limit work?

A Query returns at most 1 MB of data per call, and a Limit parameter can reduce the number of items per page. If more items match, the response includes a `LastEvaluatedKey`, and the next call passes it as `ExclusiveStartKey` to continue. The key must be passed back exactly as returned, and an empty result page with a key is still valid, so code must loop until the key is absent. Pagination by key is stable, unlike offsets, which DynamoDB does not support.

## 25: What is a Global Table?

A Global Table is a set of replica tables in several AWS Regions that stay in sync, so an application can read and write locally in each Region. Current Global Tables use multi-Region replication with last-writer-wins conflict resolution. Replication is asynchronous, so a write in one Region can take about a second to appear in another. Global Tables suit active-active apps that need low latency for users in several regions and can tolerate that delay.

## 26: What is DAX?

DAX (DynamoDB Accelerator) is a managed, in-memory cache that sits in front of a DynamoDB table and serves reads with microsecond latency. Applications use the DAX client, which has the same API as the normal SDK, so the change is mostly in configuration. DAX runs inside a VPC in a cluster of nodes, and it is a good fit for read-heavy, eventually consistent workloads such as product catalogs. It does not help with writes, and it does not cache strongly consistent reads, which pass through to DynamoDB.

## 27: How does DynamoDB encrypt data at rest?

Encryption at rest is always on, and every table is encrypted with a key in AWS KMS. By default the table uses an AWS owned key, and you can choose an AWS managed key or a customer managed KMS key for more control over key policies and audit. Data in transit is protected with TLS when you call the API over HTTPS, which the SDK does by default. Encryption does not change how you query the table, but it does mean that losing access to a customer managed key makes the data unreadable.

## 28: What is point-in-time recovery (PITR)?

PITR is a continuous backup feature that lets you restore a table to any second within the last 35 days. You turn it on per table, and it protects against accidental deletes and bad writes that are not caught quickly. A restore creates a new table, so you have to switch the application or copy the data back. PITR does not replace on-demand backups, which are full snapshots that you keep until you delete them.

## 29: Does a FilterExpression reduce the cost of a query?

No. A FilterExpression is applied after DynamoDB reads the items, so you pay the read capacity for every item the Query examined, including items that were filtered out. Its main effect is to shrink the response size, and it also does not reduce the number of pages you need to fetch. If most items are filtered out, redesign the key or add a sort key or GSI so the filter becomes a key condition.

## 30: How do PutItem, UpdateItem and DeleteItem differ in how they change an item?

PutItem writes a complete item, and if an item with the same key exists it replaces the whole item without warning. UpdateItem changes only the attributes named in an update expression with SET, REMOVE, ADD or DELETE, and it creates the item if none exists unless a condition blocks it. DeleteItem removes the item by key and can also use a condition. Many bugs come from using PutItem to change one field, which silently erases the other attributes.

## 31: What is a projection expression and why use one?

A ProjectionExpression names the attributes that a GetItem, Query or Scan should return. It reduces the response size and the network time, but it does not reduce the read capacity, because DynamoDB still reads the whole item to compute the capacity charge. It is useful when items are large and the caller needs only a few fields. Remember that a projection expression is different from the projection of a secondary index, which decides what is stored in the index.

## 32: What is an item collection?

An item collection is all the items that share the same partition key value in a table or in a table with an LSI. For tables with an LSI, an item collection is limited to 10 GB, and a write that would push it past that limit is rejected with an ItemCollectionSizeLimitExceededException. Tables without an LSI do not have this limit, but a single partition key still lives on one partition. Item collections are the reason an LSI can cause problems for unbounded data, such as all events of a busy user.

## 33: What is a hot partition at a basic level?

A hot partition is a partition that receives far more reads or writes than the rest, so it runs out of its share of throughput while the table as a whole has plenty of capacity. The usual cause is one partition key value that gets most of the traffic, such as a celebrity account, a global counter or a current date used as a key. Because the limit is per partition, adding more table capacity does not fix a hot partition. You fix it by changing the key design.

## 34: What is the composite key naming pattern with PK and SK?

Single-table designs usually name the generic keys `PK` and `SK` and fill them with prefixed strings, such as `PK = "CUSTOMER#17"` and `SK = "ORDER#2026-12-01T10:00:00Z"`. The prefix tells you what kind of entity the item is, and it keeps different entity types from colliding in the same key space. It also lets you use `begins_with` on the sort key to read one entity type. Keep the prefix short, since the key is included in every item's size.

## 35: Do global secondary indexes consume the table's throughput?

No. Each GSI has its own read and write capacity in provisioned mode, or its own request charges in on-demand mode. Every write to the base table that touches an indexed attribute also consumes write capacity on each GSI it appears in. An under-provisioned GSI can throttle the base table, so GSI capacity must be planned with the table. This is one of the most common surprises when a table is scaled up but writes are still throttled.

## 36: What is @aws-sdk/lib-dynamodb and why use it?

The low-level `@aws-sdk/client-dynamodb` package expects attribute values in the typed DynamoDB format, such as `{ S: "abc" }`. The `@aws-sdk/lib-dynamodb` package wraps it with DynamoDBDocumentClient, which converts plain JavaScript objects to and from that format automatically. Most application code should use the document client, and you can set marshalling options such as `removeUndefinedValues` when you create it. The low-level client is still useful when you need exact control over types.

```javascript
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, GetCommand } from "@aws-sdk/lib-dynamodb";

const doc = DynamoDBDocumentClient.from(
  new DynamoDBClient({ region: "eu-west-1" }),
  {
    marshallOptions: { removeUndefinedValues: true },
  },
);

const { Item } = await doc.send(
  new GetCommand({
    TableName: "AppData",
    Key: { PK: "USER#42", SK: "PROFILE" },
  }),
);
```

## 37: Are GSI partition key values required to be unique?

No. A GSI partition key does not have to be unique, and it often should not be, because a status such as `OPEN` or a category such as `books` may match many items. The index is queried by one partition key value at a time, so many items with the same value form a result set. The risk is a hot GSI partition if one value is very common, so choose values that spread the traffic. Uniqueness is a property of the base table's primary key, not of the index.

## 38: What is the difference between a key attribute and a non-key attribute in an index?

Key attributes are the partition key and sort key of the table or the index. Non-key attributes are any other attributes, and they can only be read from an index if the index projection includes them. A GSI requires its partition key attribute to be a scalar string, number or binary type, and the sort key can be one of those types too. Items that do not have the index's key attribute are simply not written to that index.

## 39: What does ReturnValues do in an update or put request?

ReturnValues tells DynamoDB which version of the item to return after a write. The options are NONE (the default), ALL_OLD, UPDATED_OLD, ALL_NEW and UPDATED_NEW. ALL_NEW is useful to read the result of an update without a second GetItem, and ALL_OLD helps with change detection or auditing. Returning values does not change what is stored or the write capacity charged, but it does increase the response size.

## 40: What does ScanIndexForward do in a Query?

ScanIndexForward controls the direction of the results within one partition key value. The default is true, which returns items in ascending sort key order, and false returns them in descending order. Descending order with a small Limit is the usual way to get the newest items first, for example the latest messages in a chat. The direction does not change the cost of the query beyond the items it reads.

## 41: Why use BatchGetItem instead of many GetItem calls?

BatchGetItem fetches up to 100 keys in one request, which reduces network round trips and client-side overhead. It can read from several tables at once, and it returns items in no particular order, so you must match them to keys in your code. It does not provide a single consistent snapshot, and keys that were not read are returned as `UnprocessedKeys` that must be retried. Batching is faster for many small reads, but it is still billed per item read.

## 42: How should you explain DynamoDB versus a relational database in a system design interview?

I would describe DynamoDB as a key-based store that scales horizontally with predictable latency, and a relational database as a store that offers flexible queries, joins and strong transactions across many rows. DynamoDB is the better choice when the access patterns are known, the traffic is high, and the team wants minimal operations. A relational database is the better choice when reporting, ad hoc queries or complex joins matter more than extreme scale. Many real systems use both, with DynamoDB for the serving layer and a relational store or a data lake for analytics.

## 43: What is a sparse index and why is it useful?

A sparse index is a GSI that includes only the items which have its key attribute. Items without that attribute are never written to the index, so the index is small and cheap to maintain. A common example is an `isOpen` or `pendingReviewAt` attribute that exists only on items that need attention, so the GSI answers "which items are open" without scanning closed items. Sparse indexes are one of the simplest ways to cut cost and avoid hot partitions in a GSI.

## 44: What is the difference between a KeyConditionExpression and a FilterExpression?

A KeyConditionExpression selects items by the partition key and optionally a sort key condition, and DynamoDB uses it to decide which items to read. A FilterExpression runs after the read, and it removes items from the response without reducing the read cost. The partition key equality must be in the key condition, and the rest of your filter logic belongs in the sort key condition or in the design of the index. Putting a condition in the right expression is the difference between a fast query and an expensive one.

## 45: What are reserved words, and why do expressions use ExpressionAttributeNames?

DynamoDB has a list of reserved words, such as `status`, `name`, `year` and `user`, which cannot be used directly in expressions. The fix is to use a placeholder such as `#s`, define it in `ExpressionAttributeNames` as `{ "#s": "status" }`, and reference it in the expression. Values use placeholders too, such as `:open`, defined in `ExpressionAttributeValues`. Using placeholders for all names is a good habit, because it avoids errors when the schema later uses a reserved word.

## 46: What must you define when creating a DynamoDB table?

You must define the table name, the key schema (the partition key and an optional sort key), and the attribute definitions for every key attribute and index key attribute, with their types. You also choose a capacity mode, which is either on-demand or provisioned with read and write capacity values. Other attributes do not need to be declared, and each GSI is declared when the table is created or added later. Once a table exists, its primary key cannot be changed, so the key design must be settled before the table is created.

```javascript
import { DynamoDBClient, CreateTableCommand } from "@aws-sdk/client-dynamodb";

const client = new DynamoDBClient({});

await client.send(
  new CreateTableCommand({
    TableName: "AppData",
    AttributeDefinitions: [
      { AttributeName: "PK", AttributeType: "S" },
      { AttributeName: "SK", AttributeType: "S" },
    ],
    KeySchema: [
      { AttributeName: "PK", KeyType: "HASH" },
      { AttributeName: "SK", KeyType: "RANGE" },
    ],
    BillingMode: "PAY_PER_REQUEST",
  }),
);
```

## 47: What is DynamoDB Local and how is it used in development?

DynamoDB Local is a downloadable version of DynamoDB that runs on a developer machine, usually through the `amazon/dynamodb-local` Docker image. You point the SDK at it with an endpoint such as `http://localhost:8000`, so tests can create tables and run queries without touching AWS. It does not match the cloud service in every detail, such as throughput behavior and some limits, so load and capacity tests still need a real table. Keeping the local and cloud table definitions in one place avoids drift.

## 48: How many global secondary indexes can a table have?

The default quota is 20 GSIs per table, and you can request an increase through AWS Service Quotas. Each GSI adds write cost to the base table and storage cost for its projected data, so the limit is rarely the first constraint you hit. A design that needs many GSIs often indicates that the access patterns should be served by a different key design or a separate table. Check the current quota in the AWS documentation before relying on a specific number.

## 49: How does DynamoDB bill for storage?

DynamoDB bills for the storage that tables and indexes use, measured in gigabytes per month. Item size includes attribute names, and the storage of every GSI and LSI counts toward the bill, as do the backups you keep. Standard-IA lowers storage cost and raises request cost, and you can choose the table class per table. Storage is usually a smaller share of the bill than requests, but it grows with projections and long attribute names.

## 50: When should you use GetItem instead of Query?

GetItem reads exactly one item when you know its full primary key, and it is the cheapest and fastest read in DynamoDB. Query is for reading a set of items that share a partition key, or a range of sort keys. Using Query with a full key where GetItem would work is slower and no cheaper, and it returns a list you then have to unwrap. Prefer GetItem for lookups by a complete key, such as a user profile by user ID.

# Moderate Questions (51-100)

## 51: How do you model a one-to-many relationship, such as a customer and their orders?

Put the parent and its children under the same partition key, and give each child a sort key with its own prefix. For example, the customer profile is `PK = CUSTOMER#17, SK = PROFILE` and each order is `PK = CUSTOMER#17, SK = ORDER#<timestamp>`. A single Query on `PK = CUSTOMER#17` with `begins_with(SK, "ORDER#")` returns all the orders, and a Query without the prefix returns the profile and the orders together. This works well while one parent has a bounded number of children, because a single partition key holds the whole collection.

## 52: How do you model a many-to-many relationship?

The common approach is an adjacency list: each relationship is an item, and you write it twice, once under each side's partition key. For example, a student enrolled in a course has `PK = STUDENT#1, SK = COURSE#math` and `PK = COURSE#math, SK = STUDENT#1`. This lets you list the courses of a student and the students of a course with one Query each. The cost is duplicate writes, so the two items should be written in a transaction to keep them in step.

## 53: How do you use the sort key for time-ordered data?

Use a sort key that starts with a sortable timestamp, such as ISO 8601 in UTC (`2026-12-13T09:30:00Z`) or a zero-padded epoch value, so that lexicographic order matches time order. Then `between` or `begins_with` on a date prefix gives you ranges, such as all events on a given day. Avoid putting a non-sortable format like `12/13/2026` in the sort key, because the string order will be wrong. For recent-first reads, combine this with `ScanIndexForward: false` and a `Limit`.

## 54: How do you paginate a feed in DynamoDB, and why not use offsets?

Feeds are paginated by passing the `LastEvaluatedKey` from one page to the next as `ExclusiveStartKey`. This is stable when new items are added at the head of the feed, because the key marks a position rather than a count. An offset such as "skip 200" would make DynamoDB read and discard the first 200 items, which costs capacity and gives wrong pages when data changes between requests. Return the key to the client as an opaque token, which is often base64-encoded JSON.

## 55: How do you use a sparse GSI for "open" items?

Set a GSI key attribute, such as `openStatus = "OPEN"`, only on items that are open, and remove the attribute when they close. The GSI then contains only the open items, so a Query on `openStatus = "OPEN"` is cheap and fast. Use `REMOVE` in an UpdateItem call to clear the attribute, because setting it to an empty string is not allowed for index keys. Sort the GSI by a timestamp so the oldest open items come first.

## 56: How do you enforce a unique attribute such as an email address?

DynamoDB has no unique constraint on a non-key attribute, so you create a separate item that acts as a lock. Write `PK = EMAIL#a@example.com` with `attribute_not_exists(PK)` in a transaction together with the user item, so the two either both succeed or both fail. If the email already exists, the condition fails and the user is rejected. Changing the email means deleting the old lock item and writing a new one in the same transaction.

## 57: How do you implement optimistic locking?

Store a `version` number on the item and include it in the update's condition. The client reads the item, changes it, and writes with `ConditionExpression: "version = :expected"` and `SET version = version + :one`. If another writer changed the item first, the condition fails with a ConditionalCheckFailedException and the client reloads and retries. This avoids locks held across requests, at the cost of retry logic in the application.

```javascript
import { UpdateCommand } from "@aws-sdk/lib-dynamodb";

async function updateTitle(doc, id, expectedVersion, title) {
  return doc.send(
    new UpdateCommand({
      TableName: "AppData",
      Key: { PK: `ITEM#${id}`, SK: "META" },
      UpdateExpression: "SET title = :t, #v = #v + :one",
      ConditionExpression: "#v = :expected",
      ExpressionAttributeNames: { "#v": "version" },
      ExpressionAttributeValues: {
        ":t": title,
        ":one": 1,
        ":expected": expectedVersion,
      },
    }),
  );
}
```

## 58: How do you implement an atomic counter?

Use UpdateItem with `ADD` or `SET count = count + :inc`, which DynamoDB applies atomically on the server, so concurrent increments are not lost. An atomic counter does not need a read first, so it avoids the lost-update problem of a read-modify-write loop. A counter on a single item is limited by that item's partition throughput, so a very busy counter needs write sharding (see the questions on hot partitions). Counters that must never go negative can add a condition such as `count > :zero` on decrements.

## 59: How do you move money between two accounts safely?

Use TransactWriteItems with two Update actions, one that subtracts from the source account and one that adds to the destination. Add a ConditionExpression on the source, such as `balance >= :amount`, so the debit fails when the funds are missing and the whole transaction is rolled back. Give each transfer an idempotency token or a unique transfer ID stored as an item, so a retried request does not transfer the money twice. Transactions cost twice the normal capacity, which is a fair price for this correctness.

```javascript
import { TransactWriteCommand } from "@aws-sdk/lib-dynamodb";

await doc.send(
  new TransactWriteCommand({
    TransactItems: [
      {
        Update: {
          TableName: "Accounts",
          Key: { PK: "ACCOUNT#src" },
          UpdateExpression: "SET balance = balance - :amt",
          ConditionExpression: "balance >= :amt",
          ExpressionAttributeValues: { ":amt": 25 },
        },
      },
      {
        Update: {
          TableName: "Accounts",
          Key: { PK: "ACCOUNT#dst" },
          UpdateExpression: "SET balance = balance + :amt",
          ExpressionAttributeValues: { ":amt": 25 },
        },
      },
    ],
  }),
);
```

## 60: How do you handle a canceled transaction?

When a transaction fails, the SDK throws a TransactionCanceledException, and its `CancellationReasons` array has one entry per action in the same order. Each entry has a `Code`, such as `None` for actions that were fine and `ConditionalCheckFailed` for the action whose condition failed. Use this to return a precise error, such as "insufficient funds," instead of a generic failure. A TransactionConflictException is different: it means another transaction touched the same items, and it is usually safe to retry with backoff.

## 61: When do you choose a transaction instead of a conditional write?

A conditional write is enough when one item must change only if it is in a known state, because a single-item update is already atomic. A transaction is needed when several items must change together, or when a check on one item must be combined with a write to another. Transactions cost double and take longer, and they can conflict under contention, so do not use them for every write. A good rule is to start with a conditional write and move to a transaction only when two or more items must agree.

## 62: How do you process DynamoDB Streams with Lambda?

Attach the stream to a Lambda function with an event source mapping, and choose the stream view that carries what the consumer needs, usually NEW_AND_OLD_IMAGES for change detection. Lambda reads records in batches per shard, and each shard is processed in order, so changes to the same item arrive in the order they happened. Set `BisectBatchOnFunctionError`, a retry limit and an on-failure destination so one bad record does not block the shard. Use the record's `ApproximateCreationDateTime` and keys to detect stale or duplicate events.

## 63: How do you make writes idempotent?

Use a unique key for each operation, such as an order ID or a request ID that the client generates, and write it with `attribute_not_exists` so a retry does not create a second item. For updates, store the request ID on the item or in a separate marker item and check it in the condition. The client should keep the same ID when it retries. This turns at-least-once delivery from a queue or a retry loop into effectively-once results.

## 64: How do you implement soft deletes?

Keep the item and set a `deletedAt` attribute, so the data is recoverable and auditable. Reads must then filter out deleted items, and that filter should be in a key condition or a sparse GSI, not in a FilterExpression, so that it stays cheap. A sparse index on `activeUserId` works well: set the attribute only on active items, and remove it on delete. Pair soft deletes with TTL on a later date if the data must be removed for compliance.

## 65: How do you use TTL for session expiry, and what are the caveats?

Store an `expiresAt` attribute as epoch seconds, and enable TTL on that attribute. Expired items usually disappear within about two days, so reads can still return them, and the application must check `expiresAt` against the current time. Deletions by TTL appear in the table's stream as service-initiated removes, which you should ignore or handle differently from user deletes. TTL is free, but it is not a precise scheduler, so do not rely on it for exact timing.

## 66: How do you handle payloads larger than the 400 KB item limit?

Store the large payload, such as a document, an image or a long log, in Amazon S3, and keep the S3 key, a content hash and a few searchable fields in DynamoDB. Write the S3 object first, then write the DynamoDB item that refers to it, so a reader never sees a pointer to a missing object. For large lists, split the list across several items under the same partition key and join them on read. Watch the total number of items per collection, since large collections make reads slower.

## 67: How do you choose between on-demand and provisioned with auto scaling?

On-demand is simpler and fits traffic that is unpredictable, new or very spiky, because you do not have to size capacity. Provisioned with auto scaling is cheaper for steady, high-volume traffic that you can forecast, and you pay for the capacity you reserve rather than for each request. Auto scaling reacts to utilization over minutes, so it can lag a sudden spike, which may throttle requests. Measure the monthly request volume and compare the two prices before choosing, and revisit the choice when traffic changes.

## 68: How do you estimate capacity for a workload?

Start with requests per second and average item size. A write of 2.5 KB costs 3 WCU because sizes are rounded up to the next 1 KB. A strongly consistent read of 6 KB costs 2 RCU, and an eventually consistent one costs 1 RCU. Multiply by the peak requests per second, then add headroom for growth and for GSI writes, since each index adds its own cost. For example, 500 writes per second of 2.5 KB needs 1,500 WCU for the base table, and every GSI that projects the item needs about the same again.

## 69: Why do you still pay for items removed by a FilterExpression?

The filter is applied after DynamoDB reads each item, so every item in the scanned range has already consumed read capacity. The response only contains the items that match, but the cost reflects the whole read. A query that matches 5 items out of 500 costs about 100 times as much as the matches alone. If the filter is common, change the key or add an index so the matching items are the only ones read.

## 70: How do you update a nested attribute or a list element?

UpdateItem can address nested paths, such as `SET address.city = :city` for a map or `SET tags[0] = :tag` for a list element. The path must already exist for nested maps, because DynamoDB will fail if the parent map is missing, so create the map with `if_not_exists` or write it in an earlier step. To append to a list, use `SET items = list_append(items, :new)`. Use a condition to avoid overwriting an element that another writer changed.

## 71: How do you handle UnprocessedItems in BatchWriteItem?

BatchWriteItem can return some items in `UnprocessedItems` when the table or partition is throttled, and the request still succeeds. Your code must send those items again, and it should use an exponential backoff with jitter between attempts and stop after a fixed number of tries. Do not assume the batch is atomic, and do not send the same item in two concurrent batches. Persist items that still fail to a dead-letter queue so the data is not silently lost.

## 72: How do you deal with eventual consistency in a GSI for read-after-write?

A GSI is always eventually consistent, so a record you just wrote may not appear in a query on that index for a short time. For a user who expects to see their own change, read the base table with a strongly consistent GetItem, or return the written item from the write response and show it from the client cache. For a list page, accept a short lag and make the UI tolerant of it. Test the flow under load, because the lag grows when the GSI is throttled.

## 73: How should you create the DynamoDB client in an AWS Lambda function?

Create the client once, outside the handler, so warm invocations reuse the same connection and the configuration is parsed only once. The SDK v3 clients are safe to share across invocations in the same execution environment. Keep the Region in configuration, not in code, so tests can point to DynamoDB Local with a custom endpoint. Creating a new client inside every request adds latency and opens more connections than needed.

```javascript
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient } from "@aws-sdk/lib-dynamodb";

// Module scope: reused across warm invocations.
const doc = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export const handler = async (event) => {
  // use doc.send(...) here
  return { statusCode: 200 };
};
```

## 74: How do you configure retries and backoff in the SDK?

The SDK v3 retries throttling and transient errors automatically. You can set `maxAttempts` on the client, and you can set `retryMode` to `adaptive`, which adds client-side rate limiting when the service throttles. The retry mode can also come from the `AWS_RETRY_MODE` environment variable, which is convenient in Lambda. Retries hide throttling but add latency, so set a request timeout and fail fast when the request budget is small.

```javascript
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";

const client = new DynamoDBClient({
  maxAttempts: 5,
  retryMode: "adaptive",
});
```

## 75: How do you run a parallel Scan for a batch job?

A Scan can be split into segments with `TotalSegments` and `Segment`, and each worker reads one segment. The workers run in parallel, and each one paginates with `LastEvaluatedKey` inside its segment. Keep the number of segments modest, because each one consumes read capacity at the same time and can throttle the rest of the application. Run such jobs against a read replica or on-demand table, or use an export to S3 instead when the job covers the whole table.

## 76: How do you export a table to S3 and bring data back in?

Point-in-time export writes a table snapshot to an S3 bucket in DynamoDB JSON or Ion format, and it does not consume read capacity on the table. It requires PITR to be enabled, and the export reflects the table at a point in time within the PITR window. To load data back, use the import from S3 feature, which creates a new table from files in S3. Exports are good for analytics with Athena or for a full data lake, and they avoid the cost and throttling of a full Scan.

## 77: How do you add a new GSI to a live table safely?

Add the index in the console or with UpdateTable, and DynamoDB backfills it from existing items in the background. While it backfills, the index is not queryable, so do not switch reads to it until its status is ACTIVE. Start dual-writing the new attributes from the application before the index is created, so new items are included. Monitor write throttling on the new index, since the backfill consumes its capacity.

## 78: How do you send DynamoDB changes to analytics or search?

You can read the stream with a Lambda function, or enable Kinesis Data Streams for DynamoDB, which pushes change records to a Kinesis stream with longer retention. From Kinesis you can deliver the data to Amazon Data Firehose and then to S3, Redshift or OpenSearch. Use Kinesis for fan-out to several consumers or longer retention, and use Lambda for simple per-change processing. Both paths deliver records at least once, so the consumer must handle duplicates.

## 79: How do you build a leaderboard on DynamoDB?

Partition the leaderboard by a bucket, such as the game or season, and make the sort key a score that sorts in the right order, for example a zero-padded or inverted value. Then a Query with `ScanIndexForward: false` and `Limit: 10` returns the top ten players. Each player's score is one item, so a score change is an UpdateItem, and the leaderboard key can be a GSI with the player ID as the sort key for tie handling. Very large boards with frequent score changes may need sharded buckets or a dedicated store.

## 80: How do you handle a hot key for a trending item with write sharding?

Spread the writes for one logical key across N physical keys, such as `PK = VIEWS#<productId>#<n>` where `n` is a random number from 0 to N-1. Writes go to a random shard, which splits the throughput across N partitions. Reads sum the N shards with a BatchGetItem, so the read cost grows with N, and the cost is worth it only when the writes are the bottleneck. Keep N small, such as 10, and store the shard count with the item so the design can change later.

## 81: How do you design a GSI for querying by status and date?

Make the GSI partition key the status, such as `OPEN`, `SHIPPED`, or a status plus a date bucket, and make the sort key the timestamp. A Query on one status with a date range then returns the items in order, without a Scan. Be careful with a low-cardinality partition key: all items with the same status share one partition, so a status with huge volume can become hot. A common fix is a bucket such as `OPEN#2026-12` that splits the load by month.

## 82: Which CloudWatch metrics should you watch for a DynamoDB table?

The most useful metrics are ThrottledRequests, ReadThrottleEvents and WriteThrottleEvents, ConsumedReadCapacityUnits and ConsumedWriteCapacityUnits, SystemErrors, and SuccessfulRequestLatency. For GSIs, watch the same throttling metrics per index, because a throttled GSI slows the base table writes. Alarm on throttling and on the ratio of consumed to provisioned capacity, and use Contributor Insights to find the hottest keys. Latency alarms catch problems that throttling metrics miss, such as large item reads.

## 83: How do you debug throttling errors?

Start by finding which resource is throttled: the base table, a GSI, or a single hot partition key. If the table-level metric is low but the error persists, the problem is a hot key, so enable Contributor Insights and look at the most accessed keys. If the table is under-provisioned, raise capacity or switch to on-demand, and add jittered retries in the client. Throttling that happens only in bursts often means the traffic pattern, not the average, needs to change.

## 84: Why does a Query return fewer items than I expected?

A Query reads up to 1 MB per call, and a Limit or a FilterExpression can make a page return fewer items than requested even though more items remain. The response includes a `LastEvaluatedKey` in that case, so the code must keep calling until the key is gone. Assuming a short page means the end of the data is a very common bug. Check the `ScannedCount` and `Count` fields to see how many items were read and how many were returned.

## 85: How do you test DynamoDB code locally?

Run DynamoDB Local, usually in a Docker container, and point the SDK client to its endpoint in the test configuration. Create the tables in a test setup step with the same definitions as production, including the GSIs, so the queries are tested as they will run. Testcontainers for Node.js can start the container automatically for a test run. Keep a few integration tests against a real AWS table in a separate account or stack, because the local emulator differs in throughput and some details.

## 86: How do you debug a ValidationException?

ValidationException is raised when a request is malformed or does not match the table definition. The common causes are a key of the wrong type, a missing key attribute, a reserved word used without a placeholder, an empty string in a key attribute, or an expression that references a name that is not in `ExpressionAttributeNames` or `ExpressionAttributeValues`. The error message usually names the failing part, so read it fully. Test expressions in DynamoDB Local with the same definitions to catch these before deployment.

## 87: How do you build a rate limiter on DynamoDB?

Store a counter per client and per time window, such as `PK = RATE#<clientId>` with `SK = <minute>`, and increment it with an atomic `ADD` that carries a condition on the limit. If the update fails the condition, the request is rejected. Set a TTL on each window item, so old windows are cleaned up automatically. A token bucket works the same way with a `tokens` and `updatedAt` attribute updated in a conditional write, but it needs more logic, and each check adds a write cost per request.

## 88: How do you choose between DynamoDB and Aurora or PostgreSQL in practice?

Choose DynamoDB when the access patterns are stable and keyed, the traffic is high or spiky, and the team wants no servers to run. Choose PostgreSQL or Aurora when the data is highly relational, queries change often, reporting needs joins, or transactions span many tables with complex logic. Consider the cost of each model's changes: adding a query in DynamoDB may mean a new GSI and a backfill, and adding one in SQL is usually a new index. Many production systems use both, with each store doing the job it fits.

## 89: How do you implement a distributed lock with DynamoDB?

Write a lock item with a unique owner ID and an `expiresAt` attribute, using `attribute_not_exists(PK) OR expiresAt < :now` as the condition. The owner must release the lock with a conditional delete that checks its own owner ID, so it cannot release someone else's lock after its lease expired. Pick a lease length longer than the typical critical section and renew it while the work is in progress. Remember that a lease can expire while a paused client still believes it holds the lock, so critical writes should also check a fencing token.

## 90: How do you store time-series data in DynamoDB?

Partition by a device or metric ID combined with a time bucket, such as a day or a month, so one partition does not grow without limit. Make the sort key the timestamp, so a range query returns a time window for one device. Write data in batches with BatchWriteItem where possible, and set a TTL on the items to expire old raw points. Roll up older data into coarser items or move it to S3 with an export to keep queries and storage cheap.

## 91: How do you model a shopping cart?

Store the cart under a key such as `PK = CART#<userId>` with one item per product, using the product ID as the sort key. Adding an item is an UpdateItem with `SET quantity = quantity + :one`, so concurrent adds do not overwrite each other. Put a TTL on the cart items so abandoned carts are removed after a set time. Checkout copies the cart into an order within a transaction, and it checks prices and stock with conditions.

## 92: How do you keep a current-state item and an append-only history together?

Write the current state as one item, such as `PK = ORDER#1, SK = STATE`, and write each change as a separate history item, such as `PK = ORDER#1, SK = EVENT#<timestamp>#<eventId>`. Use a transaction to write both when a change happens, so the state and the history agree. A Query on the order's partition key with `begins_with(SK, "EVENT#")` returns the history in time order. History items can get a TTL or be exported to S3 when they are no longer needed.

## 93: When should you use a saga instead of a DynamoDB transaction?

A DynamoDB transaction works only inside one account and Region, and only for DynamoDB items, with a limit of 100 actions. When the steps span services, queues or several data stores, use a saga: a sequence of local transactions, each with a compensating action if a later step fails. Make each step idempotent, store the saga state in DynamoDB so it can resume after a crash, and use a timeout to trigger the compensations. Sagas are more work to build, but they fit distributed workflows that transactions cannot cover.

## 94: How do you use DAX in a read-heavy workload?

Create a DAX cluster in the same VPC as the application, and use the DAX client for reads that tolerate eventual consistency. DAX caches results from GetItem, Query and Scan, so repeated reads of hot items are served from memory. Set the item and query cache TTLs to match how stale the data may be. Keep the DynamoDB client for writes and for strongly consistent reads, which DAX does not serve from its cache.

## 95: How do you use Global Tables for multi-Region reads and writes?

Add a replica in each target Region to create a Global Table, and send each user's requests to their nearest Region. Writes replicate to the other Regions asynchronously, and conflicts are resolved with last-writer-wins based on the item timestamp. Design so that the same item is rarely written from two Regions at once, such as by routing a user's traffic to a home Region. Test failover by stopping traffic to one Region and checking that the others keep serving.

## 96: How do you back up a DynamoDB table?

Use PITR for continuous recovery within the last 35 days, and on-demand backups for full snapshots you keep for longer, such as before a risky migration. AWS Backup can schedule and centrally manage backups across services and accounts. Test the restore path, because a restore creates a new table, and the application or the Global Table settings must be updated to use it. Keep a copy in another account or Region if the data is important.

## 97: How do you combine DynamoDB with OpenSearch for search?

DynamoDB is not built for free-text search, so send change events from the stream to an OpenSearch index with a Lambda function or Kinesis. The index holds the searchable fields, and the DynamoDB item stays the source of truth. Queries go to OpenSearch and then fetch the full item by key from DynamoDB when needed. Handle deletes and out-of-order events, and plan a reindex job for schema changes.

## 98: How do you handle schema evolution in DynamoDB?

Because items in one table can have different attributes, you can add new attributes without a migration, and the code must handle items written with the old shape. Store a `schemaVersion` attribute on items so the reader knows how to interpret them. Migrate old items gradually with a background job that rewrites them, or convert them when they are read and written. Renaming a key attribute is a different case, because the key cannot change, so it needs a new table or a new item.

## 99: How do you choose GSI projections to limit cost?

Each attribute in a projection is copied into the index, so it costs storage and adds to the write cost of every base table write that touches it. Use KEYS_ONLY when the list page needs only the keys and you can fetch the rest by key, and use INCLUDE for the few attributes the list page displays. Reserve ALL for indexes that serve detail reads and where the extra cost is worth avoiding a second read. Revisit the projections when a new feature needs a new field, because adding a field to an index is a separate decision.

## 100: Can you use DynamoDB as a queue, and when is that a bad idea?

You can model a simple queue with a sort key for ordering, a status attribute and a conditional update that claims a message, and a TTL to clean up finished work. It works for low-volume, ordered work that must be stored with other application data. It is a poor choice for high-volume fan-out, long-running consumers, or exact-once delivery, because you must build the locking, visibility timeouts and retries yourself. For most messaging needs, Amazon SQS or EventBridge is simpler and cheaper.

# Advanced Questions (101-150)

## 101: Design an e-commerce order system on DynamoDB.

Start by listing the access patterns: get a customer's profile, list their orders newest first, get an order with its lines, list orders by status for the warehouse, and look up a product's stock. The base table uses `PK = CUSTOMER#<id>` with `SK = PROFILE`, `SK = ORDER#<time>#<orderId>` and `SK = ADDR#<id>` so the customer page is one Query. An order's lines are stored under `PK = ORDER#<orderId>`, and a GSI on `PK2 = STATUS#<status>` with `SK2 = <time>` serves the warehouse view, which is sparse for open orders only. Checkout writes the order, its lines and the stock decrements in one transaction with conditions that stock is above zero. Product stock lives on its own item so that a hot product is isolated, and a separate reservation flow handles flash-sale spikes.

## 102: Design a social feed: fan-out on write or fan-out on read?

With fan-out on write, each new post is copied into the timeline item of every follower, so a read is one Query on the user's timeline. This makes reads fast and writes expensive, and it fails for accounts with millions of followers, because one post becomes millions of writes. With fan-out on read, the timeline is built at read time by querying each followed account's recent posts and merging them, which keeps writes cheap but makes reads costly. Most real designs mix the two: they fan out to normal accounts on write and pull posts from celebrity accounts on read, with the timeline items capped and expired by TTL.

## 103: Design a leaderboard for millions of players.

Store the score per player in one item, and keep a separate sorted index for the top of the board. The index is sharded into buckets, such as `PK = LB#<season>#<shard>`, so that no single partition receives every score update. Each shard keeps its top scores with a sort key that encodes the score, and a top-N read queries every shard and merges the results in the application. Exact global rank for a player is expensive in DynamoDB, so the design usually accepts approximate ranks or uses a dedicated structure such as Redis sorted sets for the real-time part. Score updates should be idempotent, and writes should be throttled or batched per player.

## 104: How does DynamoDB partition data internally?

DynamoDB stores items on storage nodes grouped into partitions, and it hashes the partition key to pick a partition. A partition holds up to about 10 GB of data, and it is split when it grows past that size or when its throughput demand is too high. Each partition has a share of the table's read and write capacity, and the split keeps spreading the keys as the table grows. Because the hash decides placement, keys with similar prefixes are spread out, while a single key value always lives on one partition.

## 105: How does adaptive capacity work, and what are its limits?

Adaptive capacity lets DynamoDB move unused throughput from cold partitions to hot ones, and it can isolate a hot item onto its own partition when the table as a whole has spare capacity. It helps with skewed access patterns where a few keys receive more traffic than the rest. It cannot exceed the per-partition throughput for a single partition key value, and it does not help when the table itself is out of capacity. The right response to a hot key is still a key design change or write sharding, not reliance on adaptive capacity.

## 106: What is the per-partition throughput limit, and how does it shape a design?

Each partition supports up to 3,000 read capacity units and 1,000 write capacity units per second, and these figures are the basis of the table's capacity model. A single partition key value therefore cannot write more than about 1,000 WCU per second no matter how the table is sized. A design that needs more than that for one entity must split the entity across keys, or use a different store for the write path. These limits are a reason to keep high-volume entities spread across many partition key values.

## 107: How do you find and fix hot partitions in production?

Start with CloudWatch throttling metrics to see whether the table or only some keys are throttled. Enable Contributor Insights on the table to see the most accessed and most throttled keys, which usually points to one or two culprits. Fix the cause with write sharding for writes, caching or DAX for reads, or a change of key so the traffic spreads. After the fix, watch the throttling metrics for a full business cycle, since the hot key may move as usage changes.

## 108: Compare fixed-suffix and calculated-suffix write sharding.

A fixed-suffix scheme picks a random shard on every write, so writes spread evenly but reading one logical key means reading all shards. A calculated-suffix scheme derives the shard from the data, such as a hash of the order ID modulo N, so a read for one entity goes to one shard, and the write for that entity always lands in the same place. Calculated sharding fits per-entity reads, while fixed sharding fits counters and aggregates where the whole sum is needed. In both cases the shard count is a design parameter that is hard to change later, so pick it with the expected peak in mind.

## 109: How do you handle scatter-gather reads across shards, and what do they cost?

A scatter-gather read sends one request per shard, usually Query calls in parallel, and merges the results in the application. The read cost is the sum of the shards' costs, and latency is set by the slowest shard, so keep N small and set timeouts per request. Partial failures need a policy: return what came back and mark the result as partial, or fail the whole request. Caching the merged result for a short time is often a better fix than fanning out on every page view.

## 110: How do you design around the 10 GB item collection limit with an LSI?

The 10 GB limit applies to all items that share one partition key value when the table has an LSI, so a single unbounded collection is a risk. Either avoid the LSI and use a GSI, which has no such limit, or bound the collection with time buckets in the partition key, such as `PK = USER#42#2026-12`. Monitor the size of large collections with a background job, and alert before they approach the limit. Writes that would exceed the limit fail with ItemCollectionSizeLimitExceededException, so the failure is visible rather than silent.

## 111: What happens to base table writes when a GSI is throttled?

A GSI has its own write capacity, and if a write to the base table needs capacity on a GSI that is throttled, the base table write is throttled too. This keeps the index and the base table consistent in the sense that an index cannot fall behind silently, but it means an under-provisioned index can make the whole table look slow. Monitor the throttling metrics on every index, not only the table, and give each GSI capacity that matches its write volume. Reducing the number of attributes projected into the index also reduces the chance of this.

## 112: Why are GSIs eventually consistent, and how does that affect write-heavy systems?

Index updates are propagated asynchronously from the base table, so a GSI can lag the base table by a short time, usually well under a second under normal load. Under heavy write load or GSI throttling, the lag grows, and a query on the index can miss recent writes. For write-heavy systems, design the UI and the logic to tolerate the lag, and read from the base table when correctness matters. Pagination across a GSI during heavy writes can also show an item twice or skip one, so keep the page logic defensive.

## 113: How do transactions work internally, and what does their cost mean at scale?

DynamoDB transactions use a coordinated, two-phase protocol across the partitions that hold the items, with a transaction ledger that records the state so the outcome is consistent after failures. The extra coordination is why a transaction costs double the capacity of the same non-transactional operations. At scale, a transaction that touches many hot items adds contention and latency, so keep transactions small and on items that are rarely written together by others. Measure the cost of a transaction with the consumed capacity returned in the response, rather than guessing.

## 114: What isolation and consistency guarantees do transactions give compared with single-item writes?

A single-item write is atomic and strongly consistent for the item, and a transaction makes a set of writes atomic and isolated from other transactions on the same items. Transactional reads with TransactGetItems return a consistent snapshot of several items, which a series of GetItem calls cannot guarantee. Transactions do not give isolation from ordinary, non-transactional writes to the same items, so all writers that touch those items must use transactions. Mixing the two can create inconsistency that the transaction does not prevent.

## 115: How do you handle TransactionConflictException under contention?

A TransactionConflictException means another operation touched the same items while the transaction was in progress, so it is retryable. Retry with exponential backoff and jitter, and limit the number of attempts so a hot item does not cause a retry storm. Reduce contention by keeping transactions short, by ordering the keys consistently across writers so they do not deadlock, and by moving hot counters out of the transaction. If conflicts remain frequent on one item, that item is a design problem, not a retry problem.

## 116: How do you use ClientRequestToken with TransactWriteItems?

ClientRequestToken makes a transaction idempotent for a period, so if the client retries the same request with the same token, DynamoDB returns the result of the first attempt instead of applying it twice. The token must be unique per logical request and must be reused exactly on retries. A request with a token that was used for different content is rejected with an IdempotentParameterMismatchException. Use it for money movement and order creation, where a duplicate would be expensive.

```javascript
import { randomUUID } from "node:crypto";
import { TransactWriteCommand } from "@aws-sdk/lib-dynamodb";

// Generate the token once per logical request and reuse it on every retry.
const ClientRequestToken = randomUUID();

await doc.send(
  new TransactWriteCommand({
    ClientRequestToken,
    TransactItems: [
      {
        Put: {
          TableName: "Orders",
          Item: { PK: "ORDER#9001", SK: "META", total: 40 },
          ConditionExpression: "attribute_not_exists(PK)",
        },
      },
    ],
  }),
);
```

## 117: What ordering guarantees does DynamoDB Streams provide?

Stream records for the same item appear in the order the changes were made, because all changes to one item go to one shard in sequence. There is no ordering guarantee across different items or across shards, so a consumer that needs cross-item order must use sequence numbers or versions. Lambda processes each shard in order and runs one batch at a time per shard, which limits parallelism to the number of shards. Use the sequence number as a monotonic position when you store checkpoints.

## 118: How do you design consumers when Streams can deliver duplicates?

Stream delivery is at least once in practice, so a consumer can see the same record more than once, especially after a retry or a function timeout. Make each side effect idempotent by keying it on the stream record's sequence number or on the item key plus version, and store that marker with the effect. Writes to other systems should use upserts or conditional writes so reprocessing is harmless. Treat exactly-once as something the design achieves with idempotency, not something the stream promises.

## 119: How do you recover when a stream consumer falls more than 24 hours behind?

Stream records are retained for 24 hours, so a consumer that stops for longer loses the records it has not read. The recovery is to rebuild the derived data from the source table, usually with a full export to S3 or a Scan, and then resume the stream from the time of the export. Alarm on the Lambda iterator age or the consumer lag well before the 24-hour limit, so there is time to act. Designing the consumer to be rebuildable from the table is the real safeguard.

## 120: How do you implement the outbox pattern with DynamoDB and Streams?

Write the business item and an outbox event item in the same transaction, so the change and the event either both exist or neither does. The stream then carries the outbox records to a Lambda function, which publishes them to EventBridge, SNS or SQS. Because the stream is at least once, the publisher must be idempotent, and the event must carry a stable event ID. Consumers of the published events should also deduplicate on that ID.

## 121: How do Global Tables resolve write conflicts, and how do you design around them?

Global Tables use last-writer-wins conflict resolution, where the most recent write for an item, by its timestamp, is kept and the other write is discarded. This is simple, but a write that loses the race is silently overwritten, which can lose a counter increment or a field update. Design so that each item has a home Region, route writes for that item there, and use attribute-level updates rather than whole-item puts so unrelated fields are not lost. For data that must never be lost or overwritten, keep a separate append-only log or use a single-Region design.

## 122: How do you design for replication lag in Global Tables?

Replication between Regions is asynchronous, so a read in one Region may not show a write made in another for up to about a second. Make the user's session stick to one Region for read-after-write flows, or read the item from the Region that took the write. Put the critical checks, such as a uniqueness lock, in the Region that owns the item rather than relying on a cross-Region read. Newer multi-Region strongly consistent options exist for a limited set of Regions, so check the current availability before choosing that model.

## 123: How does DAX work internally, and when does it not help?

DAX is a write-through cache: a write goes to DynamoDB and the cache item is updated, and reads fill an item cache keyed by primary key and a query cache keyed by the request parameters. The caches have TTLs, so stale data is bounded by the TTL, and the cluster nodes are placed in a VPC for low latency. DAX does not help with write-heavy workloads, with strongly consistent reads, or with data that is read once. It also adds a cluster to operate, so measure the cache hit rate before paying for it.

## 124: How do you design for failure in a DynamoDB-backed service?

Use the SDK's retries with jitter for throttling and transient errors, and set a request timeout so a slow call does not hold a thread or a Lambda for too long. Use a circuit breaker or a fallback for the case where DynamoDB is unavailable in a Region, such as serving cached data or queuing writes. For regional outages, use Global Tables with a standby Region and a tested failover runbook, and rehearse it. Classify errors clearly: a ConditionalCheckFailedException is a business outcome, while a throttling or a 5xx is a reason to retry.

## 125: How do you optimize DynamoDB cost at scale?

Start with the biggest drivers: request volume, item size and the number of GSIs, since every write to an indexed item costs on each index. Compare on-demand and provisioned pricing with the real traffic curve, and use auto scaling for provisioned tables with steady load. Shrink items with shorter attribute names and compact encodings, store big blobs in S3, and use the Standard-IA table class for cold data. Remove unused GSIs and projections, since they are easy to forget and cost on every write.

## 126: How do you isolate tenants with IAM fine-grained access control?

In a shared table, give every item a tenant prefix in the partition key, and write an IAM policy that uses the `dynamodb:LeadingKeys` condition key to allow access only to keys starting with the caller's tenant ID. The application's identity (for example a Cognito identity or a role session tag) supplies the value through a policy variable such as `${aws:PrincipalTag/tenantId}`. Restrict attributes with `dynamodb:Attributes` when some fields must stay hidden from certain roles. This keeps isolation at the data layer, so a bug in application code cannot read another tenant's items when the policy is enforced.

## 127: How do you keep DynamoDB traffic private and encrypted with your own keys?

Create a gateway VPC endpoint for DynamoDB, so traffic from the VPC reaches the service without an internet gateway or NAT, and attach an endpoint policy that limits which tables can be used. For encryption at rest, choose a customer managed KMS key for the table, and grant the application roles `kms:Decrypt` and the related permissions in the key policy. Remember that disabling or deleting the key makes the table unreadable, so monitor key usage and protect the key with tight policies. These controls are often required by compliance programs, so document them with the table definition.

## 128: How do you plan recovery targets for DynamoDB data?

Turn the recovery point objective (how much data you can lose) and the recovery time objective (how long a restore may take) into concrete choices. PITR gives a recovery point within the last 35 days, with a restore that creates a new table, so the recovery time includes the cutover. On-demand backups and exports to S3 cover longer retention and cross-account copies. Test each restore path, because the recovery time for a large table is often much longer than teams expect.

## 129: How do you migrate a table when the primary key must change?

A primary key cannot be changed in place, so create a new table with the new key design and copy the data across. The copy can use an export and import, or a Scan with segments plus a dual-write, and the cutover happens after the new table is caught up. During the migration, dual-write from the application or from a Streams consumer so both tables stay in step, and validate counts and sample items. Keep the old table until the rollback window closes, because reverting after the cutover is the hardest part of the plan.

## 130: Should a multi-tenant SaaS use one shared table or a table per tenant?

A shared table with the tenant ID in the partition key is cheaper and simpler to operate, and it spreads many small tenants across partitions efficiently. A table per tenant gives strong isolation, separate capacity and easy per-tenant deletion, but it hits account-level quotas on table count and makes schema changes harder to roll out. Large tenants can be moved to their own table when they outgrow the shared design or need a dedicated quota. Many systems start shared and move only the largest or most regulated tenants out.

## 131: How do you handle high-volume counters and aggregations?

Do not increment a shared counter on every event, because one item becomes a hot partition. Buffer the events in the application or in a queue, then write one atomic `ADD` per batch with the summed value, which cuts the write volume by a large factor. For very high rates, write to many shards and aggregate them periodically into a summary item. Keep the raw events with a TTL if you need to recount, so the aggregate can be rebuilt after a bug.

## 132: How would you build a distributed quota system across Regions?

Each Region can enforce a quota with a local conditional counter, which gives strong enforcement inside the Region and low latency. A global quota across Regions cannot be exact with asynchronous replication, so allocate a share of the quota to each Region, or use a central Region for the decision and accept the latency. Use conditional updates with a window key and a TTL to reset counters, and treat a replication conflict as a risk to plan for. Document the accuracy you accept, because a global exact limit is not something last-writer-wins replication can guarantee.

```javascript
// Atomically take one unit of quota for a window, if the window has room.
await doc.send(
  new UpdateCommand({
    TableName: "Quota",
    Key: { PK: `CLIENT#${clientId}`, SK: `WINDOW#${windowStart}` },
    UpdateExpression: "ADD #used :one SET expiresAt = :ttl",
    ConditionExpression: "attribute_not_exists(#used) OR #used < :limit",
    ExpressionAttributeNames: { "#used": "used" },
    ExpressionAttributeValues: {
      ":one": 1,
      ":limit": 100,
      ":ttl": windowStart + 3600,
    },
  }),
);
```

## 133: How do you design a notification inbox or event log?

Store each notification under the recipient's partition key with a time-ordered sort key, such as `PK = USER#42, SK = NOTIF#<timestamp>#<id>`. A Query in descending order with a Limit returns the newest page, and a read-state update is a separate small write. Set a TTL so old notifications expire after the retention period the product needs. If the inbox must be fanned out from many sources, write the notifications from a stream consumer that deduplicates on the source event ID.

## 134: How do you ingest time-series data without a hot partition on the current time?

If the partition key is only the current day, all new writes land on one partition, so the write path is hot. Add the device or metric ID to the partition key so writes spread across many partitions for the same period, such as `PK = DEVICE#<id>#<day>`. Batch the writes with BatchWriteItem and the retry rules that come with it, and use a sort key with the timestamp for range reads. Queries across devices become scatter-gather reads, so the design should favor per-device reads.

## 135: When should you use GSIs and when should you use OpenSearch for filtering?

GSIs are good for a fixed set of known access patterns that need consistent, cheap, key-based reads. OpenSearch fits arbitrary combinations of filters, free-text search, facets and sorting by many fields, which would need many GSIs in DynamoDB. Each GSI adds write cost and a limit on the number of indexes, so a design with more than a handful of query shapes is a sign to add a search index. Keep DynamoDB as the source of truth and feed OpenSearch from the stream, with the same keys.

## 136: How do you get read-your-writes across replicas and sessions?

In a single Region, use strongly consistent GetItem for the reads that must reflect the latest write, and use the write response to show the new state. For a GSI-backed view, read the base table for the item the user just changed, or keep the change in a short-lived client cache. In a Global Table, route the user's requests to the Region where they wrote, so the read happens after local replication. Document which views are eventually consistent so the product team knows the trade-off.

## 137: Why can pagination through a GSI show duplicates or skip items?

A GSI page is a position in the index at read time, and the index changes as items are written. An item whose GSI key changes between two page requests can move from a page you already read to one you have not read yet, which causes a duplicate or a miss. Stable views need a sort key that does not change for the item, or a snapshot such as an export. For user-facing lists, accept the small inconsistency and make the UI merge by ID.

## 138: How do you design clients to handle throttling gracefully?

Use the SDK's adaptive retry mode and jittered exponential backoff, and cap the total attempts so a request does not spin for a long time. Add a retry budget on the client side, so retries stop when the share of retries grows too high, which prevents a retry storm during an incident. Put a bulkhead around the DynamoDB calls so that a slow path does not take all connections. Surface throttling to the user as a retryable error rather than a generic failure.

## 139: A service's DynamoDB latency spiked. What do you check?

First, check whether the spike is in DynamoDB itself by comparing the SuccessfulRequestLatency metric with the application latency, since the gap points to the network, the SDK or the application. Next, look at throttling events on the table and on each GSI, and at the Contributor Insights data for hot keys. Then check for a change in query shape, such as a new Scan, a larger page size, or items that grew past several hundred kilobytes. Finally, look at the client, including connection pool size, DNS and TLS handshakes, and recent deploys of the caller.

## 140: How do you prepare a table for a flash sale spike?

Measure the expected peak requests per second and item sizes, then compare the on-demand and provisioned options for that burst. If the table is provisioned, raise capacity ahead of the event and keep scaling limits and the GSIs in mind, because a throttled index slows the whole table. Make the hot paths cheap by caching reads and by sharding the stock counter or pre-allocating stock into several buckets. Run a load test against a copy of the table, and set alarms and a runbook for the event.

## 141: How do you run analytics on DynamoDB data without Scans?

Use point-in-time export to S3 for periodic full snapshots, which does not consume read capacity on the table. Use DynamoDB Streams or Kinesis Data Streams to send each change to S3 as it happens, and partition the files by date for Athena or Glue. Keep the analytics queries away from the operational table, so reporting never throttles the application. The lake gives flexible queries, while DynamoDB keeps serving the keyed reads.

## 142: How do you model graph-like relationships in DynamoDB?

For simple graphs, store each edge as an adjacency list item under both endpoints, as in the many-to-many design, and use a GSI on the reverse direction when you need to query incoming edges. This answers one-hop questions well, such as followers or group members. Multi-hop traversals, shortest paths and pattern matching are slow and awkward, and that is the point to use a graph database such as Amazon Neptune. Choose by the depth of the queries, not the shape of the data.

## 143: How do you delete data at scale without hurting the table?

Deleting many items with individual DeleteItem calls consumes write capacity and can throttle live traffic. Use TTL for data that expires by time, since TTL deletes in the background without consuming your write capacity, although the deletion can lag by about two days. For bulk removal by a condition, run a rate-limited job that queries the keys and deletes them in batches, with retries for unprocessed items. Use a soft-delete marker when other systems need to know about the removal, and let the stream carry it.

## 144: When should you use optimistic locking and when pessimistic locking with DynamoDB?

DynamoDB has no long-held row locks, so pessimistic locking means a lease item with an expiry, such as a distributed lock. Optimistic locking uses a version attribute and a conditional write, and it needs no lease and survives client crashes. Choose optimistic locking when conflicts are rare and the retry is cheap, and choose a lease when the critical section has side effects that cannot be retried, such as calling a payment provider. Pair any lease with a fencing token, so a delayed writer cannot overwrite a newer one.

## 145: How do you build an audit trail that cannot be changed?

Enable a stream on the source table and write every change record to an S3 bucket with Object Lock in compliance mode, so the objects cannot be deleted or overwritten until the retention period ends. Include the sequence number and the event time in each record, and sign or hash the batches so tampering is detectable. The audit trail is then a separate store that the application cannot write to. Keep it in a separate account with restricted permissions for the same reason.

## 146: How would you store chat messages in DynamoDB?

Partition by conversation, so `PK = CONV#<id>` holds the messages, and make the sort key a time-ordered message ID, such as a ULID or a timestamp plus a random suffix. Load the latest page with a descending Query and a Limit, and load older pages with the last key as a cursor. A large group chat can outgrow one partition over time, so bucket very long conversations by month in the partition key. Store attachments in S3, and use a GSI on the user's conversation list to show each user's inbox.

## 147: How would you compare DynamoDB with a self-managed Cassandra cluster for a write-heavy system?

DynamoDB removes the operational work of nodes, repairs, compaction and capacity planning, and it has built-in multi-AZ replication and managed backups. Cassandra gives more control over data placement, consistency tuning per query, and cost at very large scale when the team can operate the cluster well. DynamoDB pricing is per request, so it is cheaper for spiky or small workloads, and a steady and very large workload may favor the cluster. The choice depends on the team's operations capacity, the need for AWS integration, and the cost model over several years.

## 148: How would you design a URL shortener on DynamoDB?

Generate a short code that is unique and hard to guess, such as a random base62 string of 7 characters, and write the mapping with `attribute_not_exists(PK)` so a collision fails and is retried with a new code. Use `PK = URL#<code>` as the primary key, which gives a single GetItem for every redirect, and store the target, the owner and an optional expiry through TTL. Read-heavy redirects can go through DAX or a CDN cache, since the mapping rarely changes. Track clicks through a stream or a buffered counter rather than a write on every redirect.

## 149: How would you design inventory reservation for a flash sale?

Store the stock as an item per SKU, and reserve units with a conditional decrement, such as `SET stock = stock - :one` with the condition `stock >= :one`, so the stock never goes negative. For a hot SKU, split the stock into several buckets, each with its own counter, so writes do not land on one partition. A reservation is a separate item with its own TTL, so abandoned carts release their stock automatically. Checkout turns the reservation into an order in a transaction, and a background job releases expired reservations.

## 150: How do you detect and repair data that is out of step across items and GSIs?

Because writes to items, transactions and GSIs can fail partway through or be retried, some derived data will drift over time. Run a reconciliation job that scans or exports the base table, recomputes the derived items or index keys, and compares them with what is stored, and fix the differences with conditional writes. Record the reconciliation results as metrics, so drift is visible and does not accumulate silently. The better long-term fix is to make the derived data follow from a single change event, usually through the stream with idempotent consumers.
