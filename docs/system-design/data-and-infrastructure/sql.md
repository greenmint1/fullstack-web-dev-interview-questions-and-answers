# System Design with SQL Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 interview questions and answers about system design with SQL databases: 50 easy, 50 moderate and 50 advanced. It is about how to architect, scale and trade off relational databases in real systems, not about SQL syntax. The answers target PostgreSQL 17 and 18 and MySQL 8.4 LTS, and the code examples use Node.js with the `pg` driver where code is needed.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a relational database, and when should a system use one?](#1-what-is-a-relational-database-and-when-should-a-system-use-one)
- [2: How do you choose between PostgreSQL and MySQL for a new system?](#2-how-do-you-choose-between-postgresql-and-mysql-for-a-new-system)
- [3: Why does a table need a primary key, and what makes a good one?](#3-why-does-a-table-need-a-primary-key-and-what-makes-a-good-one)
- [4: Should you use a surrogate key or a natural key?](#4-should-you-use-a-surrogate-key-or-a-natural-key)
- [5: What is a foreign key, and what does it cost at scale?](#5-what-is-a-foreign-key-and-what-does-it-cost-at-scale)
- [6: What is normalization, and which normal forms matter in practice?](#6-what-is-normalization-and-which-normal-forms-matter-in-practice)
- [7: What is denormalization, and when is it a good trade-off?](#7-what-is-denormalization-and-when-is-it-a-good-trade-off)
- [8: What is an index, and how does it change read and write cost?](#8-what-is-an-index-and-how-does-it-change-read-and-write-cost)
- [9: How does a B-tree index work, and why is it the default?](#9-how-does-a-b-tree-index-work-and-why-is-it-the-default)
- [10: Why does the column order in a composite index matter?](#10-why-does-the-column-order-in-a-composite-index-matter)
- [11: What is a covering index?](#11-what-is-a-covering-index)
- [12: What is a read replica, and what problem does it solve?](#12-what-is-a-read-replica-and-what-problem-does-it-solve)
- [13: What is replication lag, and how does it show up to users?](#13-what-is-replication-lag-and-how-does-it-show-up-to-users)
- [14: What is the difference between synchronous and asynchronous replication?](#14-what-is-the-difference-between-synchronous-and-asynchronous-replication)
- [15: What is a transaction, and what does ACID mean?](#15-what-is-a-transaction-and-what-does-acid-mean)
- [16: What are the transaction isolation levels, and which one is the default?](#16-what-are-the-transaction-isolation-levels-and-which-one-is-the-default)
- [17: What is a connection pool, and why does a Node.js service need one?](#17-what-is-a-connection-pool-and-why-does-a-nodejs-service-need-one)
- [18: What is a schema migration, and why does it need a tool?](#18-what-is-a-schema-migration-and-why-does-it-need-a-tool)
- [19: What is sharding?](#19-what-is-sharding)
- [20: How does partitioning differ from sharding?](#20-how-does-partitioning-differ-from-sharding)
- [21: Why enforce a unique constraint in the database rather than in code?](#21-why-enforce-a-unique-constraint-in-the-database-rather-than-in-code)
- [22: Where does an ORM fit in a SQL-backed system design?](#22-where-does-an-orm-fit-in-a-sql-backed-system-design)
- [23: What is a view, and when is a materialized view a design tool?](#23-what-is-a-view-and-when-is-a-materialized-view-a-design-tool)
- [24: What does EXPLAIN show, and how is it different from EXPLAIN ANALYZE?](#24-what-does-explain-show-and-how-is-it-different-from-explain-analyze)
- [25: What is max_connections, and what happens when you reach it?](#25-what-is-max_connections-and-what-happens-when-you-reach-it)
- [26: What is pagination, and why does a large OFFSET become slow?](#26-what-is-pagination-and-why-does-a-large-offset-become-slow)
- [27: What is keyset (cursor) pagination?](#27-what-is-keyset-cursor-pagination)
- [28: What are the main multi-tenancy models for a SQL database?](#28-what-are-the-main-multi-tenancy-models-for-a-sql-database)
- [29: What is a deadlock, and how does the database handle it?](#29-what-is-a-deadlock-and-how-does-the-database-handle-it)
- [30: Which data types should you use for money, timestamps and IDs?](#30-which-data-types-should-you-use-for-money-timestamps-and-ids)
- [31: What is optimistic locking, and when should you use it?](#31-what-is-optimistic-locking-and-when-should-you-use-it)
- [32: What is pessimistic locking, and what does SELECT FOR UPDATE do?](#32-what-is-pessimistic-locking-and-what-does-select-for-update-do)
- [33: What is the write-ahead log (WAL), and why does it matter for design?](#33-what-is-the-write-ahead-log-wal-and-why-does-it-matter-for-design)
- [34: How do backups and point-in-time recovery work?](#34-how-do-backups-and-point-in-time-recovery-work)
- [35: How do you put a cache in front of a SQL database?](#35-how-do-you-put-a-cache-in-front-of-a-sql-database)
- [36: What is the cache-aside pattern?](#36-what-is-the-cache-aside-pattern)
- [37: What is the N+1 query problem?](#37-what-is-the-n1-query-problem)
- [38: When is a stored procedure a good design choice?](#38-when-is-a-stored-procedure-a-good-design-choice)
- [39: What is a soft delete, and what does it cost?](#39-what-is-a-soft-delete-and-what-does-it-cost)
- [40: How should you store timestamps across time zones?](#40-how-should-you-store-timestamps-across-time-zones)
- [41: What is a CHECK constraint, and when should you use one?](#41-what-is-a-check-constraint-and-when-should-you-use-one)
- [42: What is a sequence, and how do identity columns work?](#42-what-is-a-sequence-and-how-do-identity-columns-work)
- [43: Should the primary key be a bigint or a UUID?](#43-should-the-primary-key-be-a-bigint-or-a-uuid)
- [44: When should you store JSON in a relational table?](#44-when-should-you-store-json-in-a-relational-table)
- [45: When is SQL full-text search enough, and when should you use a search engine?](#45-when-is-sql-full-text-search-enough-and-when-should-you-use-a-search-engine)
- [46: What join types matter in system design?](#46-what-join-types-matter-in-system-design)
- [47: What is the difference between row-level and table-level locks?](#47-what-is-the-difference-between-row-level-and-table-level-locks)
- [48: What is eventual consistency, and how does it differ from SQL's default guarantees?](#48-what-is-eventual-consistency-and-how-does-it-differ-from-sqls-default-guarantees)
- [49: What is a lock, and why should transactions stay short?](#49-what-is-a-lock-and-why-should-transactions-stay-short)
- [50: What is a database cursor, and when should a service use one?](#50-what-is-a-database-cursor-and-when-should-a-service-use-one)

### Moderate Questions (51-100)

- [51: How would you design the schema for a URL shortener on PostgreSQL?](#51-how-would-you-design-the-schema-for-a-url-shortener-on-postgresql)
- [52: How would you model the tables for an e-commerce order?](#52-how-would-you-model-the-tables-for-an-e-commerce-order)
- [53: How do you model a many-to-many relationship, and what indexes does the join table need?](#53-how-do-you-model-a-many-to-many-relationship-and-what-indexes-does-the-join-table-need)
- [54: How do you design a double-entry ledger in SQL?](#54-how-do-you-design-a-double-entry-ledger-in-sql)
- [55: How do you design indexes for a filter with sorting?](#55-how-do-you-design-indexes-for-a-filter-with-sorting)
- [56: What is a partial index, and when should you use one?](#56-what-is-a-partial-index-and-when-should-you-use-one)
- [57: What is an expression index, and when do you need one?](#57-what-is-an-expression-index-and-when-do-you-need-one)
- [58: How do you choose between GIN and B-tree indexes in PostgreSQL?](#58-how-do-you-choose-between-gin-and-b-tree-indexes-in-postgresql)
- [59: How do you read EXPLAIN ANALYZE output to find the slow step?](#59-how-do-you-read-explain-analyze-output-to-find-the-slow-step)
- [60: Why might the planner ignore an index you created?](#60-why-might-the-planner-ignore-an-index-you-created)
- [61: How do you avoid lost updates in a Node.js API?](#61-how-do-you-avoid-lost-updates-in-a-nodejs-api)
- [62: How do you implement idempotent writes with a unique key?](#62-how-do-you-implement-idempotent-writes-with-a-unique-key)
- [63: How do you run a transaction in Node.js and retry on serialization failures?](#63-how-do-you-run-a-transaction-in-nodejs-and-retry-on-serialization-failures)
- [64: How do you build a job queue on SQL with SKIP LOCKED?](#64-how-do-you-build-a-job-queue-on-sql-with-skip-locked)
- [65: How do you implement the outbox pattern with SQL?](#65-how-do-you-implement-the-outbox-pattern-with-sql)
- [66: How do you route reads to replicas in Node.js and keep read-your-writes?](#66-how-do-you-route-reads-to-replicas-in-nodejs-and-keep-read-your-writes)
- [67: How do you size a connection pool across a Node.js cluster?](#67-how-do-you-size-a-connection-pool-across-a-nodejs-cluster)
- [68: Why use PgBouncer, and which pool mode should you pick?](#68-why-use-pgbouncer-and-which-pool-mode-should-you-pick)
- [69: How do you use a cache with SQL without causing stampedes?](#69-how-do-you-use-a-cache-with-sql-without-causing-stampedes)
- [70: How do you invalidate cached rows when the database changes?](#70-how-do-you-invalidate-cached-rows-when-the-database-changes)
- [71: How do you change a schema without downtime?](#71-how-do-you-change-a-schema-without-downtime)
- [72: How do you run a large backfill without locking the table?](#72-how-do-you-run-a-large-backfill-without-locking-the-table)
- [73: What does CREATE INDEX CONCURRENTLY do, and when should you use it?](#73-what-does-create-index-concurrently-do-and-when-should-you-use-it)
- [74: How do you tune autovacuum for a hot table?](#74-how-do-you-tune-autovacuum-for-a-hot-table)
- [75: How do you partition a large time-series table by range in PostgreSQL?](#75-how-do-you-partition-a-large-time-series-table-by-range-in-postgresql)
- [76: How do foreign keys work with partitioned tables, and how do you pick a partition key?](#76-how-do-foreign-keys-work-with-partitioned-tables-and-how-do-you-pick-a-partition-key)
- [77: How do you choose a shard key, and what goes wrong with a bad one?](#77-how-do-you-choose-a-shard-key-and-what-goes-wrong-with-a-bad-one)
- [78: How do you generate unique IDs across multiple shards?](#78-how-do-you-generate-unique-ids-across-multiple-shards)
- [79: How do you run a query across shards from Node.js?](#79-how-do-you-run-a-query-across-shards-from-nodejs)
- [80: How do you design multi-tenant isolation with row-level security in PostgreSQL?](#80-how-do-you-design-multi-tenant-isolation-with-row-level-security-in-postgresql)
- [81: How do you choose between schema-per-tenant and shared tables?](#81-how-do-you-choose-between-schema-per-tenant-and-shared-tables)
- [82: How do you move data to a new PostgreSQL server with logical replication?](#82-how-do-you-move-data-to-a-new-postgresql-server-with-logical-replication)
- [83: How do you handle replication lag when a user checks their own write?](#83-how-do-you-handle-replication-lag-when-a-user-checks-their-own-write)
- [84: How do you find and watch slow queries in PostgreSQL?](#84-how-do-you-find-and-watch-slow-queries-in-postgresql)
- [85: Serializable or repeatable read: which one should an inventory check use?](#85-serializable-or-repeatable-read-which-one-should-an-inventory-check-use)
- [86: How do you build a counter at high write rates without hot rows?](#86-how-do-you-build-a-counter-at-high-write-rates-without-hot-rows)
- [87: How do you model a tree or hierarchy in SQL?](#87-how-do-you-model-a-tree-or-hierarchy-in-sql)
- [88: How do you implement keyset pagination in a Node.js API?](#88-how-do-you-implement-keyset-pagination-in-a-nodejs-api)
- [89: When should search move from SQL to a separate search system?](#89-when-should-search-move-from-sql-to-a-separate-search-system)
- [90: How do you retain time-series data without slow deletes?](#90-how-do-you-retain-time-series-data-without-slow-deletes)
- [91: How do you store money, and what goes wrong with floating point?](#91-how-do-you-store-money-and-what-goes-wrong-with-floating-point)
- [92: How do you index and query jsonb in PostgreSQL?](#92-how-do-you-index-and-query-jsonb-in-postgresql)
- [93: How do you insert many rows efficiently from Node.js?](#93-how-do-you-insert-many-rows-efficiently-from-nodejs)
- [94: How do you design a rate-limit or quota table without contention?](#94-how-do-you-design-a-rate-limit-or-quota-table-without-contention)
- [95: How do you monitor replication lag and set failover thresholds?](#95-how-do-you-monitor-replication-lag-and-set-failover-thresholds)
- [96: How do you manage schema changes across environments and team members?](#96-how-do-you-manage-schema-changes-across-environments-and-team-members)
- [97: When do CTEs act as optimization fences?](#97-when-do-ctes-act-as-optimization-fences)
- [98: How do you diagnose a deadlock from the logs?](#98-how-do-you-diagnose-a-deadlock-from-the-logs)
- [99: What are statement_timeout and lock_timeout, and why set them?](#99-what-are-statement_timeout-and-lock_timeout-and-why-set-them)
- [100: How do you choose ON DELETE behavior for a foreign key?](#100-how-do-you-choose-on-delete-behavior-for-a-foreign-key)

### Advanced Questions (101-150)

- [101: Design a URL shortener that handles 10,000 redirects per second on PostgreSQL.](#101-design-a-url-shortener-that-handles-10000-redirects-per-second-on-postgresql)
- [102: Design the checkout flow of an e-commerce store so it never oversells stock.](#102-design-the-checkout-flow-of-an-e-commerce-store-so-it-never-oversells-stock)
- [103: Design a double-entry ledger that supports audits, reversals and a daily balance report.](#103-design-a-double-entry-ledger-that-supports-audits-reversals-and-a-daily-balance-report)
- [104: Design multi-region reads with a single write region for a SQL database.](#104-design-multi-region-reads-with-a-single-write-region-for-a-sql-database)
- [105: How would you shard a SaaS database that grows to 50,000 tenants?](#105-how-would-you-shard-a-saas-database-that-grows-to-50000-tenants)
- [106: How does MVCC work in PostgreSQL, and what does it cost?](#106-how-does-mvcc-work-in-postgresql-and-what-does-it-cost)
- [107: How does InnoDB's MVCC and gap locking affect design in MySQL?](#107-how-does-innodbs-mvcc-and-gap-locking-affect-design-in-mysql)
- [108: Which anomalies do the isolation levels prevent, and what is write skew?](#108-which-anomalies-do-the-isolation-levels-prevent-and-what-is-write-skew)
- [109: How do you run serializable transactions under heavy load?](#109-how-do-you-run-serializable-transactions-under-heavy-load)
- [110: How does PostgreSQL streaming replication work internally?](#110-how-does-postgresql-streaming-replication-work-internally)
- [111: How do you measure and plan for failover, and what can you lose?](#111-how-do-you-measure-and-plan-for-failover-and-what-can-you-lose)
- [112: How do you prevent split brain, where two nodes both accept writes?](#112-how-do-you-prevent-split-brain-where-two-nodes-both-accept-writes)
- [113: How do consensus-based SQL databases differ from a primary with replicas?](#113-how-do-consensus-based-sql-databases-differ-from-a-primary-with-replicas)
- [114: How do you upgrade a PostgreSQL major version with minimal downtime?](#114-how-do-you-upgrade-a-postgresql-major-version-with-minimal-downtime)
- [115: When should you use a distributed PostgreSQL extension such as Citus instead of app-level sharding?](#115-when-should-you-use-a-distributed-postgresql-extension-such-as-citus-instead-of-app-level-sharding)
- [116: How do you run transactions across shards: two-phase commit or sagas?](#116-how-do-you-run-transactions-across-shards-two-phase-commit-or-sagas)
- [117: How do you reshard a live database without downtime?](#117-how-do-you-reshard-a-live-database-without-downtime)
- [118: How does the working set and buffer cache drive design decisions?](#118-how-does-the-working-set-and-buffer-cache-drive-design-decisions)
- [119: How do you diagnose a plan regression after a statistics change?](#119-how-do-you-diagnose-a-plan-regression-after-a-statistics-change)
- [120: How does the planner use statistics, and when do you need ANALYZE?](#120-how-does-the-planner-use-statistics-and-when-do-you-need-analyze)
- [121: How do you handle hot partitions and skewed keys?](#121-how-do-you-handle-hot-partitions-and-skewed-keys)
- [122: What causes a connection storm, and how do you prevent it?](#122-what-causes-a-connection-storm-and-how-do-you-prevent-it)
- [123: How do you protect a database from a traffic spike?](#123-how-do-you-protect-a-database-from-a-traffic-spike)
- [124: How do you secure a SQL database used by a Node.js service?](#124-how-do-you-secure-a-sql-database-used-by-a-nodejs-service)
- [125: How do you prevent SQL injection in Node.js, and where does it still fail?](#125-how-do-you-prevent-sql-injection-in-nodejs-and-where-does-it-still-fail)
- [126: How do you handle a long-running transaction that blocks vacuum?](#126-how-do-you-handle-a-long-running-transaction-that-blocks-vacuum)
- [127: What is transaction ID wraparound, and how do you prevent it?](#127-what-is-transaction-id-wraparound-and-how-do-you-prevent-it)
- [128: How do you design a tamper-evident audit trail in SQL?](#128-how-do-you-design-a-tamper-evident-audit-trail-in-sql)
- [129: How do you delete personal data across replicas, backups and CDC streams?](#129-how-do-you-delete-personal-data-across-replicas-backups-and-cdc-streams)
- [130: How do you design an append-only event store in SQL, and what about sequence gaps?](#130-how-do-you-design-an-append-only-event-store-in-sql-and-what-about-sequence-gaps)
- [131: Why do ordering and gap-free numbering matter for invoices under concurrency?](#131-why-do-ordering-and-gap-free-numbering-matter-for-invoices-under-concurrency)
- [132: How do you stream changes from SQL into a search index or a warehouse?](#132-how-do-you-stream-changes-from-sql-into-a-search-index-or-a-warehouse)
- [133: How do you change a large MySQL table without locking it?](#133-how-do-you-change-a-large-mysql-table-without-locking-it)
- [134: How do you plan capacity for a SQL primary: IOPS, memory and connections?](#134-how-do-you-plan-capacity-for-a-sql-primary-iops-memory-and-connections)
- [135: How do you run disaster recovery drills for a SQL database?](#135-how-do-you-run-disaster-recovery-drills-for-a-sql-database)
- [136: What are the trade-offs of active-active multi-region SQL writes?](#136-what-are-the-trade-offs-of-active-active-multi-region-sql-writes)
- [137: Design a read-heavy product catalog where SQL is the source of truth.](#137-design-a-read-heavy-product-catalog-where-sql-is-the-source-of-truth)
- [138: Design a leaderboard. When is SQL enough, and when do you need Redis?](#138-design-a-leaderboard-when-is-sql-enough-and-when-do-you-need-redis)
- [139: Scenario: p99 latency doubled right after a deploy. Walk through the diagnosis.](#139-scenario-p99-latency-doubled-right-after-a-deploy-walk-through-the-diagnosis)
- [140: Scenario: replica lag grows to minutes during a bulk import. What do you do?](#140-scenario-replica-lag-grows-to-minutes-during-a-bulk-import-what-do-you-do)
- [141: Scenario: primary CPU is at 100 percent after a new feature ships. How do you respond?](#141-scenario-primary-cpu-is-at-100-percent-after-a-new-feature-ships-how-do-you-respond)
- [142: How do you build a job scheduler on SQL that runs each job exactly once?](#142-how-do-you-build-a-job-scheduler-on-sql-that-runs-each-job-exactly-once)
- [143: How do you order events across machines with clock skew?](#143-how-do-you-order-events-across-machines-with-clock-skew)
- [144: How do you run analytics rollups without hurting the transactional database?](#144-how-do-you-run-analytics-rollups-without-hurting-the-transactional-database)
- [145: PostgreSQL or MySQL for a new system? Give a trade-off answer.](#145-postgresql-or-mysql-for-a-new-system-give-a-trade-off-answer)
- [146: Design a payments ledger with exactly-once effects and daily reconciliation.](#146-design-a-payments-ledger-with-exactly-once-effects-and-daily-reconciliation)
- [147: How do you test a failover and a migration in staging so the results mean something?](#147-how-do-you-test-a-failover-and-a-migration-in-staging-so-the-results-mean-something)
- [148: How do you set retry budgets so application retries do not overload the database?](#148-how-do-you-set-retry-budgets-so-application-retries-do-not-overload-the-database)
- [149: How would you design a SQL schema for telemetry ingestion at 100,000 inserts per second?](#149-how-would-you-design-a-sql-schema-for-telemetry-ingestion-at-100000-inserts-per-second)
- [150: How would you review an existing SQL schema for scale risks before a launch?](#150-how-would-you-review-an-existing-sql-schema-for-scale-risks-before-a-launch)

---

# Easy Questions (1-50)

## 1: What is a relational database, and when should a system use one?

A relational database stores data in tables with defined columns, and rows relate to each other through keys. You query it with SQL, and it enforces constraints and ACID transactions for you. Pick one when the data has clear relationships, needs integrity rules (for example, an order must belong to a customer), or must support flexible queries across several entities. Most business systems start here and stay here for a long time.

## 2: How do you choose between PostgreSQL and MySQL for a new system?

Both are mature, open source and handle most web workloads. PostgreSQL has richer SQL features, such as window functions, JSONB with GIN indexes, partial and expression indexes, row-level security and extensions like PostGIS. MySQL with InnoDB is simple to operate, widely hosted, and has mature replication tooling. The decision usually comes down to the team's experience, the hosting options, and which features your design depends on.

## 3: Why does a table need a primary key, and what makes a good one?

A primary key uniquely identifies each row, and it is the target of foreign keys and most lookups. A good key is never null, never changes and is small enough to be cheap to store. In InnoDB, every secondary index also stores the primary key, so a wide key makes every index bigger. Do not use business data such as an email address as the key, because people change their email.

## 4: Should you use a surrogate key or a natural key?

A surrogate key is a generated value with no business meaning, such as a bigint identity column or a UUID. A natural key is a value from the domain, such as an ISO country code or a national ID number. Surrogate keys are stable, compact and easy to reference from other tables. Keep natural keys as UNIQUE constraints instead of primary keys, so the rule still holds without tying row identity to a value that may change.

## 5: What is a foreign key, and what does it cost at scale?

A foreign key makes the database check that a referenced row exists, and it blocks deletes that would leave orphan rows unless you set an ON DELETE rule. In small systems it protects data integrity for free. At scale, each insert or update on the child table costs an index lookup on the parent, and deletes on the parent can take locks on child rows. Many large systems keep foreign keys on most tables, drop them on very high-churn tables, and enforce the rule in the application instead.

## 6: What is normalization, and which normal forms matter in practice?

Normalization removes duplicated facts by splitting data into tables, so each fact is stored in one place. In practice, the important forms are first normal form (atomic values, no repeating groups), second and third normal form (non-key columns depend on the whole key and on nothing but the key), and Boyce-Codd normal form for tricky cases with overlapping candidate keys. A normalized schema makes writes safe and updates cheap, at the cost of more joins on read.

## 7: What is denormalization, and when is it a good trade-off?

Denormalization stores a copy of data in more than one place, usually to avoid a join or an aggregate on a hot read path. An orders table that stores the product name and price at the time of purchase is a common example, and it is also the correct business answer. It fits when reads far outnumber writes and the copied value changes rarely or must be kept as history. Every writer must keep the copies in sync, so each copy needs a clear owner.

## 8: What is an index, and how does it change read and write cost?

An index is an extra data structure that lets the database find rows without scanning the whole table. A lookup on an indexed column reads a few pages in a tree instead of every page of the table. Each index must also be updated on every insert, update or delete that touches its columns, so each index adds write cost and storage. Index the queries your system actually runs, not every column.

## 9: How does a B-tree index work, and why is it the default?

A B-tree keeps keys in sorted order across balanced pages, and each internal page points to child pages. The tree stays only a few levels deep even with millions of rows, so a lookup reads a handful of pages. It supports equality, range queries, ORDER BY and prefix matches on the leftmost columns, which covers most application queries. That broad coverage is why PostgreSQL and MySQL use B-trees by default.

## 10: Why does the column order in a composite index matter?

A composite index on (a, b, c) is sorted by a first, then by b within each value of a, then by c. It can serve filters on a, on a and b, or on all three, but it helps little with a filter on b alone. Put the equality-filtered columns first and the range or sort column last. An index on (tenant_id, created_at) serves "latest orders for this tenant" well.

```sql
CREATE INDEX orders_tenant_created_idx ON orders (tenant_id, created_at DESC);
```

## 11: What is a covering index?

A covering index contains every column a query needs, so the database can answer the query from the index without reading the table rows. In PostgreSQL you add extra non-key columns with INCLUDE, and the planner can use an index-only scan when the visibility map shows the pages are all visible. In InnoDB, the primary key is already part of each secondary index, so a query that needs only those columns is covered.

```sql
CREATE INDEX orders_status_incl_idx ON orders (status, created_at) INCLUDE (total_cents);
```

## 12: What is a read replica, and what problem does it solve?

A read replica is a copy of the primary database that receives changes from the primary's log and serves read-only queries. It spreads read load across more machines, which leaves the primary more capacity for writes. A replica does not add write capacity, and it does not help when the data no longer fits on one machine. Use replicas for reports, list pages and other reads that can tolerate a small delay.

## 13: What is replication lag, and how does it show up to users?

Replication lag is the delay between a commit on the primary and the moment a replica can serve that change. Under normal load it is usually milliseconds, but a big batch job or a slow replica can push it to seconds or minutes. Users see it as a profile edit that does not appear after saving, or an order that looks missing. Measure lag in seconds, and send a user's reads to the primary for a short window after their own writes.

## 14: What is the difference between synchronous and asynchronous replication?

With asynchronous replication, the primary acknowledges a commit as soon as its own log is flushed, so replicas can lag and a failover can lose the latest commits. With synchronous replication, the primary waits until at least one standby confirms the change, so a committed transaction survives the loss of the primary. The price is higher commit latency and the risk of stalls when the standby is slow or down. In PostgreSQL this is controlled by synchronous_standby_names and synchronous_commit.

## 15: What is a transaction, and what does ACID mean?

A transaction groups several statements so they succeed or fail together. ACID stands for atomicity (all or nothing), consistency (constraints hold before and after), isolation (concurrent transactions do not corrupt each other's work) and durability (a committed change survives a crash). Use a transaction for any change that spans more than one row or table, such as moving money between two accounts.

## 16: What are the transaction isolation levels, and which one is the default?

The standard levels are read uncommitted, read committed, repeatable read and serializable. PostgreSQL uses read committed by default, and its repeatable read is snapshot isolation. MySQL InnoDB uses repeatable read by default. Stronger levels prevent more anomalies but cause more blocking or more retries. Choose the lowest level that keeps your invariants, and test the logic that reads a value and then writes based on it.

## 17: What is a connection pool, and why does a Node.js service need one?

A database connection is a server process with memory and setup cost, and PostgreSQL creates one backend process per connection. A pool keeps a set of open connections and lends them to requests, so the service does not open a new connection per query. The pg package includes a Pool class for this. Keep the pool small, because more connections than the database can run in parallel make everything slower.

```js
const { Pool } = require("pg");

const pool = new Pool({ connectionString: process.env.DATABASE_URL, max: 10 });

async function getUser(id) {
  const { rows } = await pool.query(
    "SELECT id, email FROM users WHERE id = $1",
    [id],
  );
  return rows[0] ?? null;
}
```

## 18: What is a schema migration, and why does it need a tool?

A schema migration is a versioned change to the database structure, such as adding a table, column or index. Migrations keep every environment on the same schema and make changes reviewable in version control. Tools such as Prisma Migrate, Knex, node-pg-migrate or Flyway record which migrations have run and apply the rest in order. Treat migrations as code, and never edit a migration that has already run in production.

## 19: What is sharding?

Sharding splits one logical dataset across several independent database servers, and each server holds a subset of the rows. A shard key decides which server owns each row. Sharding raises write capacity and total storage beyond what one primary can handle, but it makes cross-shard joins, transactions and global unique constraints much harder. Shard only after indexing, caching, replicas and vertical scaling stop being enough.

## 20: How does partitioning differ from sharding?

Partitioning splits one table into pieces inside a single database server, such as one partition per month or per hash of the tenant ID. PostgreSQL's declarative partitioning and MySQL's PARTITION BY both do this, and the planner can skip partitions a query does not need. Sharding puts those pieces on different machines and needs a routing layer in the application or a proxy. Partitioning helps with pruning and maintenance, while sharding helps with capacity.

## 21: Why enforce a unique constraint in the database rather than in code?

Code that checks "select, then insert if not found" has a race: two requests can both see no row and both insert. A UNIQUE constraint makes the database reject the second insert, no matter how many app servers exist. Use it for emails, usernames, external IDs and idempotency keys. In PostgreSQL the violation is SQLSTATE 23505, and your service should turn it into the right response, such as a 409.

## 22: Where does an ORM fit in a SQL-backed system design?

An ORM maps tables to objects and generates SQL, which speeds up development and keeps common queries consistent. It belongs in the data access layer and does not replace schema design, indexing or transaction design. ORMs often hide N+1 queries, large selects of unused columns and wide transaction boundaries, so you still need to read the SQL they generate. Use raw SQL for reports, bulk writes and hot paths.

## 23: What is a view, and when is a materialized view a design tool?

A view is a saved query that runs each time it is read, so it hides complexity but adds no speed. A materialized view stores the query result on disk and must be refreshed, so reads are fast but can be stale. Use one for dashboards and rollups that can accept a known delay. In PostgreSQL, REFRESH MATERIALIZED VIEW CONCURRENTLY refreshes without blocking readers, but it needs a unique index on the view.

## 24: What does EXPLAIN show, and how is it different from EXPLAIN ANALYZE?

EXPLAIN shows the plan the planner chose, with estimated row counts and costs, without running the query. EXPLAIN ANALYZE runs the query and adds actual timings and row counts for each step. Compare estimated and actual rows, because a large gap usually means outdated statistics. In PostgreSQL, EXPLAIN (ANALYZE, BUFFERS) also shows how many pages came from cache. Wrap ANALYZE on writes in a transaction you roll back, since it really runs them.

## 25: What is max_connections, and what happens when you reach it?

max_connections is the server-wide limit on client connections. When the limit is reached, new clients get a "too many connections" error, and PostgreSQL keeps a few slots reserved for superusers. Raising the limit does not add capacity, because each connection uses memory and competes for CPU. Put a pool in the app and a pooler such as PgBouncer in front of the database to keep the real connection count low.

## 26: What is pagination, and why does a large OFFSET become slow?

Pagination returns results one page at a time, usually with LIMIT and OFFSET. OFFSET n makes the database read and discard the first n rows, so page 10,000 costs far more than page 1. Offset pagination can also show duplicates or skip rows when data changes between requests. It is fine for small admin tables, but feeds and large lists should use keyset pagination.

## 27: What is keyset (cursor) pagination?

Keyset pagination remembers the sort key of the last row returned and asks for the rows after it. The query filters on the indexed sort columns instead of using an offset, so every page costs about the same. Add a unique tiebreaker such as id, so the ordering is total and no row is skipped.

```sql
SELECT id, title, created_at
FROM posts
WHERE (created_at, id) < ($1, $2)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

## 28: What are the main multi-tenancy models for a SQL database?

There are three common models. A shared database with shared tables and a tenant_id column is the cheapest and easiest to run, but every query must filter by tenant. A shared database with one schema per tenant gives stronger separation, but migrations must run once per schema. A database per tenant gives the strongest isolation and simple per-customer restores, but costs the most in connections and operations. Many SaaS products mix these, grouping small tenants and moving large ones to their own database.

## 29: What is a deadlock, and how does the database handle it?

A deadlock happens when two transactions each hold a lock the other needs. The database detects the cycle, picks one transaction as the victim and aborts it with an error. PostgreSQL reports SQLSTATE 40P01, and InnoDB reports error 1213. In the design, acquire locks in a consistent order, keep transactions short and retry the aborted one.

## 30: Which data types should you use for money, timestamps and IDs?

For money, store an integer count of the smallest unit (cents) or use NUMERIC with a fixed scale, and never use floating point. For timestamps, use timestamptz in PostgreSQL, which stores an absolute instant, or DATETIME(6) in MySQL with UTC values written by the app. For IDs, use bigint identity columns inside one database, and UUIDs when IDs must be created in many places. PostgreSQL 18 adds uuidv7(), which sorts roughly by creation time and keeps index inserts well behaved.

## 31: What is optimistic locking, and when should you use it?

Optimistic locking adds a version column and an UPDATE that checks the version the client read. If another writer changed the row first, the UPDATE matches zero rows, and the app reloads and retries or reports a conflict. It holds no locks while a user thinks or while a remote call runs, so it suits forms and APIs where conflicts are rare.

```js
const { rowCount } = await pool.query(
  "UPDATE products SET stock = $1, version = version + 1 WHERE id = $2 AND version = $3",
  [newStock, id, expectedVersion],
);
if (rowCount === 0)
  throw new Error("Conflict: the product was changed by another request");
```

## 32: What is pessimistic locking, and what does SELECT FOR UPDATE do?

Pessimistic locking takes a lock when a row is read, so no other writer can change it until the transaction ends. SELECT ... FOR UPDATE locks the selected rows, and other writers and other FOR UPDATE readers wait. Use it when conflicts are common and the work after the read must be correct, such as decrementing stock. Keep the transaction short, because every waiting request holds a connection while it waits.

## 33: What is the write-ahead log (WAL), and why does it matter for design?

The write-ahead log records each change before it is applied to the data files. After a crash, the database replays the log to recover committed work. The same log feeds streaming replication to standbys and point-in-time recovery from a base backup. In MySQL, the redo log and the binary log play these roles. Watch WAL volume in PostgreSQL, because a stalled replica or archive can fill the disk.

## 34: How do backups and point-in-time recovery work?

A base backup copies the data directory at one point in time. Archived WAL segments (or binary log files in MySQL) let you replay changes from that base up to any moment, such as the second before a bad DELETE ran. The recovery point objective (RPO) is how much data you can afford to lose, and the recovery time objective (RTO) is how long a restore may take. Test restores on a schedule, because a backup you have never restored is only a hope.

## 35: How do you put a cache in front of a SQL database?

A cache stores the results of frequent reads in a faster store, such as Redis or an in-process LRU, so most reads never reach the database. The SQL database stays the source of truth, and writes always go to it first. The design choices are which keys to cache, how long entries live (TTL), and how writes evict or refresh them. Add a cache after measuring the read path, because it brings stale data and one more system to run.

## 36: What is the cache-aside pattern?

In cache-aside, the application checks the cache first. On a miss, it reads from the database, stores the result with a TTL and returns it. On writes, it updates the database and then deletes the cached key. Deleting the key, rather than writing the new value, avoids caching a stale value when two requests race. This is the most common pattern for SQL-backed systems because the database is never bypassed.

```js
async function getProduct(id) {
  const key = `product:${id}`;
  const cached = await redis.get(key); // redis is a connected node-redis client
  if (cached) return JSON.parse(cached);

  const { rows } = await pool.query("SELECT * FROM products WHERE id = $1", [
    id,
  ]);
  if (!rows[0]) return null;

  await redis.set(key, JSON.stringify(rows[0]), { EX: 300 });
  return rows[0];
}
```

## 37: What is the N+1 query problem?

N+1 happens when code runs one query to list N parent rows, then one more query for each parent to fetch its children. It works in tests with three rows and fails in production with three thousand. Fix it by fetching the children in one query with a join or an IN list, or with a batch loader. Count queries per request in development to catch it early.

```js
const { rows: orders } = await pool.query(
  "SELECT * FROM orders WHERE customer_id = $1",
  [customerId],
);
const ids = orders.map((o) => o.id);
const { rows: items } = await pool.query(
  "SELECT * FROM order_items WHERE order_id = ANY($1)",
  [ids],
);
```

## 38: When is a stored procedure a good design choice?

Stored procedures and functions run logic inside the database, which avoids round trips for multi-step work and enforces rules for every client. They fit a small set of atomic operations that many applications must perform consistently. The costs are that logic lives outside your normal code review and test habits, scaling is tied to the database host, and debugging is harder. Most Node.js services keep business logic in code and use the database for constraints and a few hot-path functions.

## 39: What is a soft delete, and what does it cost?

A soft delete sets a deleted_at timestamp instead of removing the row, so the data can be restored and audited. Every query must then filter out deleted rows, or they leak into results. Unique constraints need care too, because a deleted user's email should not block a new signup. A partial unique index solves that.

```sql
CREATE UNIQUE INDEX users_email_active_uq ON users (lower(email)) WHERE deleted_at IS NULL;
```

## 40: How should you store timestamps across time zones?

Store every instant in UTC and convert to the user's time zone only when you show it. In PostgreSQL, timestamptz stores an absolute instant, while timestamp without a zone stores a wall-clock value that is ambiguous. When you need local calendar rules, such as "every day at 9am", store the user's IANA zone name (for example, Europe/Berlin) next to the rule. Be careful with daylight saving transitions when you compute future run times.

## 41: What is a CHECK constraint, and when should you use one?

A CHECK constraint is a rule on each row that the database enforces on every insert and update, such as a non-negative price or a fixed set of status values. It keeps bad data out no matter which service writes it. Use checks for rules that depend only on the row itself. Rules that span rows or tables need foreign keys, triggers or application logic.

```sql
ALTER TABLE orders ADD CONSTRAINT orders_total_nonneg CHECK (total_cents >= 0);
```

## 42: What is a sequence, and how do identity columns work?

A sequence is a database object that hands out increasing numbers. An identity column, declared with GENERATED ALWAYS AS IDENTITY in PostgreSQL, uses a sequence behind the scenes and fills the value on insert. Sequences are fast and safe under concurrency, but they are not gapless, because rolled-back transactions still consume values. Do not rely on them alone for invoice numbers that must have no gaps.

## 43: Should the primary key be a bigint or a UUID?

A bigint identity is 8 bytes, sorts well and is cheap to index, which makes it ideal for a single database. A random UUID v4 is 16 bytes and scatters inserts across the B-tree, which causes page splits and cache misses at high write volume. UUIDv7 is time-ordered, so inserts stay close to sequential while the value remains globally unique. Use bigint for one database and UUIDv7 when clients or several shards generate IDs.

## 44: When should you store JSON in a relational table?

A jsonb column in PostgreSQL suits attributes that vary by item, such as product specifications, or an external payload you rarely query. Keep any field you filter, join or constrain as a real column. Index the paths you query with a GIN index. If most rows share one shape, use normal columns instead, because they are typed, constrained and cheaper to query.

## 45: When is SQL full-text search enough, and when should you use a search engine?

PostgreSQL has tsvector and tsquery with GIN indexes, and MySQL has FULLTEXT indexes. They handle keyword matching, stemming and ranking well for millions of documents in one database. Move to a dedicated engine such as OpenSearch or Meilisearch when you need typo tolerance, faceted search at scale, custom relevance tuning, or search load that must not hit the primary.

## 46: What join types matter in system design?

INNER JOIN returns rows that match in both tables, and LEFT JOIN keeps every row of the left table and fills the right-side columns with NULL when nothing matches. Joins are fast when the join column is indexed on the table that is probed, and the planner chooses a nested loop, hash join or merge join based on row counts. Design the schema so common joins use indexed keys, and filter large tables before joining them.

## 47: What is the difference between row-level and table-level locks?

InnoDB and PostgreSQL lock individual rows during UPDATE and DELETE, so unrelated rows stay writable. Table-level locks appear in DDL, such as ALTER TABLE, which takes a strong lock that can block reads and writes. A long DDL statement on a busy table can stall the whole application, which is why large schema changes need special handling. Rely on row locks for concurrency, and plan around table locks.

## 48: What is eventual consistency, and how does it differ from SQL's default guarantees?

Eventual consistency means that once writes stop, all copies converge to the same value, but reads in the meantime can return older data. A single SQL primary gives strong consistency to every client that reads from it. Replicas and caches bring eventual consistency back in, so a SQL-based system often mixes strong reads on the primary with eventually consistent reads elsewhere. State explicitly which reads need which guarantee.

## 49: What is a lock, and why should transactions stay short?

A lock stops other transactions from changing, and sometimes reading, a row or table while one transaction works on it. Locks are held until the transaction commits or rolls back, so a long transaction keeps others waiting. Holding a lock while calling an external API or waiting for user input is a common cause of slow requests and timeouts. Do the slow work first, then open a short transaction to write the result.

## 50: What is a database cursor, and when should a service use one?

A cursor lets a client read a large result in batches instead of loading every row into memory. In PostgreSQL, the pg-cursor package streams rows to Node.js in batches through a single connection. Use it for exports, backfills and jobs that scan millions of rows. Keep the transaction open only as long as the scan needs.

```js
const Cursor = require("pg-cursor");

const client = await pool.connect();
try {
  const cursor = client.query(new Cursor("SELECT id FROM orders ORDER BY id"));
  let rows = await cursor.read(500);
  while (rows.length > 0) {
    // process the batch here
    rows = await cursor.read(500);
  }
  await cursor.close();
} finally {
  client.release();
}
```

# Moderate Questions (51-100)

## 51: How would you design the schema for a URL shortener on PostgreSQL?

Use one table for links with a short code as the lookup key, plus the destination URL, owner, creation time and an optional expiry. The short code needs a UNIQUE index, because that is the hot path for every redirect. Generate codes from a bigint identity encoded in base62, or from random bytes, and retry on the unique violation if you use random codes. Store clicks separately and aggregate them later, so redirects do not write to the links row on every hit.

```sql
CREATE TABLE links (
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  short_code  text NOT NULL UNIQUE,
  target_url  text NOT NULL,
  owner_id    bigint NOT NULL,
  expires_at  timestamptz,
  created_at  timestamptz NOT NULL DEFAULT now()
);
```

## 52: How would you model the tables for an e-commerce order?

Split the data into orders, order_items and payments. An order stores the customer, status, currency and totals, and each order_item stores the SKU, quantity and unit price copied at purchase time, because catalog prices change later. Payments are a separate table, since one order can have several attempts, refunds and partial captures. Add a CHECK on status and foreign keys back to the customer and the order.

## 53: How do you model a many-to-many relationship, and what indexes does the join table need?

Create a join table with two foreign keys and a composite primary key made of both columns. For example, product_tags(product_id, tag_id) with PRIMARY KEY (product_id, tag_id). That primary key already serves lookups by product_id, so add a second index on (tag_id) to answer "all products with this tag". Keep extra attributes on the link, such as added_at, in the join table too.

## 54: How do you design a double-entry ledger in SQL?

Every money movement becomes a transaction with at least two postings, one debit and one credit, that sum to zero for the same currency. Accounts hold a balance only as a derived value, and postings are append-only, so history is never rewritten. Add a CHECK that the amount is positive and a direction column, and enforce the zero-sum rule in the same database transaction that writes the postings. Corrections are new reversing entries, never UPDATE or DELETE on posted rows.

## 55: How do you design indexes for a filter with sorting?

Start from the query. For a query such as "open tickets for one team, newest first", filter on the equality columns, then sort on the range or ORDER BY column, so an index on (team_id, status, created_at DESC) can satisfy both the filter and the sort without a separate sort step. Check the plan with EXPLAIN. If the index also needs to return a few columns, add them with INCLUDE. Avoid adding a second index that is just a prefix of an existing one.

## 56: What is a partial index, and when should you use one?

A partial index covers only the rows that match a WHERE clause. It is smaller and cheaper to maintain than a full index. Use one when queries always filter on a condition, such as status = 'pending', and that condition selects a small share of rows. Partial indexes also enforce uniqueness only among the matching rows.

```sql
CREATE INDEX jobs_pending_run_at_idx ON jobs (run_at) WHERE status = 'pending';
```

The query must repeat the same condition, for example WHERE status = 'pending' AND run_at <= now(), or the planner will not use the index.

## 57: What is an expression index, and when do you need one?

An expression index stores the result of a function or expression, so queries that use the same expression can use the index. A common case is case-insensitive email lookup: create an index on lower(email) and query WHERE lower(email) = lower($1). The query must use the exact same expression, or the index is ignored. Use this instead of rewriting data to lowercase in some code paths and not others.

```sql
CREATE INDEX users_email_lower_idx ON users (lower(email));
```

## 58: How do you choose between GIN and B-tree indexes in PostgreSQL?

B-tree indexes handle equality, ranges and sorting on scalar values. GIN indexes handle values that contain many elements, such as arrays, jsonb documents and tsvector full-text documents, where you ask "does this contain X". GiST suits geometric data and nearest-neighbor queries. GIN indexes are slower to update than B-trees, and the fastupdate storage option controls whether writes are batched in a pending list, which trades write speed for read cost. Measure both sides with your real write rate.

## 59: How do you read EXPLAIN ANALYZE output to find the slow step?

Read the plan from the innermost node outward and find the node with the highest actual time that is not just a child of a fast node. Compare rows estimated to rows actual, because a 1000x gap means the planner chose the wrong join or index. Look for Seq Scan on large tables with a selective filter, Sort nodes that spill to disk, and nested loops that run thousands of times. Pair the plan with BUFFERS output to see whether the cost is disk reads or CPU.

## 60: Why might the planner ignore an index you created?

The planner ignores an index when it estimates that a sequential scan is cheaper, which happens when the filter matches a large share of rows. Other causes are a type mismatch between the column and the parameter (such as comparing an integer column with a text value), a function applied to the indexed column, or a leading wildcard in LIKE. Stale statistics can also mislead it, so run ANALYZE after large loads. Do not force plans with settings in production unless you have measured the result.

## 61: How do you avoid lost updates in a Node.js API?

A lost update happens when two requests read a value, change it in memory and write it back, so one change disappears. Avoid it by making the database do the arithmetic in one statement, such as SET balance = balance - $1, or by using a version column with a conditional UPDATE. Use SELECT ... FOR UPDATE inside a transaction when the logic is more complex. Pick one approach per entity and document it.

```js
await pool.query(
  "UPDATE accounts SET balance_cents = balance_cents - $1 WHERE id = $2 AND balance_cents >= $1",
  [amount, accountId],
);
```

## 62: How do you implement idempotent writes with a unique key?

Ask the client to send an idempotency key with each write, and store it in a table with a UNIQUE constraint next to the result. When a retry arrives, the insert of the key fails, so the service returns the stored result instead of charging twice. Insert the key and the business row in the same transaction, so both commit or neither does. Expire old keys with a scheduled job.

```js
async function createPayment(key, payload) {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    await client.query(
      "INSERT INTO idempotency_keys (key, response) VALUES ($1, NULL)",
      [key],
    ); // throws 23505 on a retry
    const { rows } = await client.query(
      "INSERT INTO payments (amount_cents, currency) VALUES ($1, $2) RETURNING id",
      [payload.amountCents, payload.currency],
    );
    await client.query(
      "UPDATE idempotency_keys SET response = $1 WHERE key = $2",
      [JSON.stringify(rows[0]), key],
    );
    await client.query("COMMIT");
    return rows[0];
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release();
  }
}
```

The retry path that reads the stored response is left out for brevity.

## 63: How do you run a transaction in Node.js and retry on serialization failures?

Check out one client from the pool, run BEGIN, the statements and COMMIT on that client, and release it in a finally block. Under SERIALIZABLE or REPEATABLE READ, PostgreSQL can abort a transaction with SQLSTATE 40001 (serialization failure) or 40P01 (deadlock), and the correct response is to retry the whole transaction with a short backoff. Limit the retries, and only retry errors you know are transient.

```js
async function withTransaction(fn, retries = 3) {
  for (let attempt = 1; ; attempt++) {
    const client = await pool.connect();
    try {
      await client.query("BEGIN ISOLATION LEVEL SERIALIZABLE");
      const result = await fn(client);
      await client.query("COMMIT");
      return result;
    } catch (err) {
      await client.query("ROLLBACK");
      const retryable = err.code === "40001" || err.code === "40P01";
      if (!retryable || attempt >= retries) throw err;
      await new Promise((r) => setTimeout(r, 50 * 2 ** attempt));
    } finally {
      client.release();
    }
  }
}
```

## 64: How do you build a job queue on SQL with SKIP LOCKED?

Store jobs in a table with a status and a run_at column. Workers claim a batch with SELECT ... FOR UPDATE SKIP LOCKED, which skips rows another worker already locked, so workers never wait on each other. Mark the claimed jobs as running in the same transaction, then commit and process them. This works well up to a moderate throughput; beyond that, a dedicated queue such as SQS or Kafka is easier to scale.

```js
async function claimJobs(batchSize) {
  const { rows } = await pool.query(
    `UPDATE jobs SET status = 'running', started_at = now()
     WHERE id IN (
       SELECT id FROM jobs
       WHERE status = 'pending' AND run_at <= now()
       ORDER BY run_at
       LIMIT $1
       FOR UPDATE SKIP LOCKED
     )
     RETURNING id, payload`,
    [batchSize],
  );
  return rows;
}
```

## 65: How do you implement the outbox pattern with SQL?

When a write must also publish an event, insert the event into an outbox table in the same transaction as the business change. A separate relay reads unsent rows, publishes them to the broker, and marks them sent, so an event exists if and only if the change committed. Consumers must tolerate duplicates, because the relay can publish, crash and publish again. Polling the outbox is simple; Change Data Capture with Debezium is the next step up.

```js
async function placeOrder(order) {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    const { rows } = await client.query(
      "INSERT INTO orders (customer_id, total_cents) VALUES ($1, $2) RETURNING id",
      [order.customerId, order.totalCents],
    );
    await client.query(
      "INSERT INTO outbox (aggregate, type, payload) VALUES ($1, $2, $3)",
      ["order", "OrderPlaced", JSON.stringify({ orderId: rows[0].id })],
    );
    await client.query("COMMIT");
    return rows[0].id;
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release();
  }
}
```

## 66: How do you route reads to replicas in Node.js and keep read-your-writes?

Create two pools, one for the primary and one for the replicas, and send writes and transactions to the primary. Send ordinary reads to a replica. After a user writes, remember the time or the commit LSN in a short-lived cookie or session, and send that user's reads to the primary until the replica has caught up. In PostgreSQL, a replica can report its replay position, so you can compare it with the LSN you saved.

## 67: How do you size a connection pool across a Node.js cluster?

The total connections are the sum of the pool max across all processes, including every worker and every instance. Size the database limit for that sum, plus headroom for admin and migration jobs. A common starting point is a small pool per process, such as 5 to 10, because a database can run only as many queries in parallel as it has CPU cores. Measure wait time for a connection, and raise the pool only if waits grow while the database is not saturated.

## 68: Why use PgBouncer, and which pool mode should you pick?

PgBouncer is a lightweight proxy that sits between many clients and a PostgreSQL server, and it lets thousands of client connections share a few dozen server connections. Session mode gives a client a server connection for its whole session, which is the safest but gives the least sharing. Transaction mode returns the server connection after each transaction, which gives the most sharing but breaks session features such as session-level SET, advisory locks and prepared statements unless your driver handles them. Statement mode is rarely used.

## 69: How do you use a cache with SQL without causing stampedes?

When a hot key expires, many requests can miss at once and hit the database together, which is a cache stampede. Prevent it with a lock per key so only one request rebuilds the value while others wait or serve the stale value. Add jitter to TTLs so keys do not expire together, and refresh hot keys before they expire. Keep the rebuild query cheap, because it runs at the worst moment.

## 70: How do you invalidate cached rows when the database changes?

Invalidate on write in the application: after a successful commit, delete the keys that depend on the changed row. Do not delete before the commit, because a reader could repopulate the cache with the old value in between. For writes made outside the app, such as batch jobs or other services, use CDC or database triggers to publish changes that trigger invalidation. Keep TTLs as a safety net, so a missed invalidation heals on its own.

## 71: How do you change a schema without downtime?

Use the expand and contract pattern. First add the new column or table in a backward-compatible way, then deploy code that writes to both the old and new shape, then backfill the old rows, then switch reads to the new shape, and finally drop the old column in a later release. Each step must work with the code that is running at that moment, because deploys are not instant. Never rename a column in one step.

## 72: How do you run a large backfill without locking the table?

Process the table in small batches ordered by primary key, commit after each batch, and sleep briefly between batches to leave capacity for live traffic. Keyset ranges such as WHERE id > $last ORDER BY id LIMIT 1000 keep each batch cheap. Make the backfill idempotent and resumable by saving the last processed id. Watch replication lag while it runs, and slow down if the replicas fall behind.

```js
async function backfill(batchSize = 1000) {
  let lastId = 0;
  for (;;) {
    const { rows } = await pool.query(
      `UPDATE users SET email_lower = lower(email)
       WHERE id IN (SELECT id FROM users WHERE id > $1 AND email_lower IS NULL ORDER BY id LIMIT $2)
       RETURNING id`,
      [lastId, batchSize],
    );
    if (rows.length === 0) break;
    lastId = Math.max(...rows.map((r) => r.id));
    await new Promise((r) => setTimeout(r, 100));
  }
}
```

## 73: What does CREATE INDEX CONCURRENTLY do, and when should you use it?

A regular CREATE INDEX takes a lock that blocks writes to the table while the index builds. CREATE INDEX CONCURRENTLY builds the index while reads and writes continue, at the cost of a longer build and two table scans. Use it on any table in production. It cannot run inside a transaction block, so run it as its own migration step, and check for an INVALID index afterward if the build fails.

```sql
CREATE INDEX CONCURRENTLY orders_customer_idx ON orders (customer_id);
```

## 74: How do you tune autovacuum for a hot table?

Autovacuum removes dead row versions left by UPDATE and DELETE, and it also updates the statistics the planner uses. The default trigger scales with table size, so on a huge table it runs too rarely. Set per-table storage parameters such as autovacuum_vacuum_scale_factor to a small value and autovacuum_vacuum_cost_limit higher, so it runs more often and finishes faster. Watch for bloat with pg_stat_user_tables and do not disable autovacuum.

```sql
ALTER TABLE events SET (
  autovacuum_vacuum_scale_factor = 0.01,
  autovacuum_analyze_scale_factor = 0.005
);
```

## 75: How do you partition a large time-series table by range in PostgreSQL?

Declare the parent table with PARTITION BY RANGE on the time column, and create one partition per month or day. Queries that filter on the time column touch only the matching partitions, and old data is removed by dropping a partition, which is far faster than a large DELETE. Create future partitions ahead of time, or add a default partition so inserts never fail. Put the time column in every unique key, because PostgreSQL requires that.

```sql
CREATE TABLE events (
  id          bigint GENERATED ALWAYS AS IDENTITY,
  occurred_at timestamptz NOT NULL,
  payload     jsonb,
  PRIMARY KEY (id, occurred_at)
) PARTITION BY RANGE (occurred_at);

CREATE TABLE events_2026_12 PARTITION OF events
  FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');
```

## 76: How do foreign keys work with partitioned tables, and how do you pick a partition key?

PostgreSQL supports foreign keys from a partitioned table to a regular table, and from a regular table to a partitioned one, but a unique constraint or primary key on a partitioned table must include the partition key. Pick a partition key that appears in most queries, so the planner can prune partitions, and that spreads data evenly. Time is common for logs and events, while tenant_id often suits multi-tenant workloads, though a skewed tenant can create a hot partition. Test the key against real query patterns before you commit to it.

## 77: How do you choose a shard key, and what goes wrong with a bad one?

A shard key should be present in most queries, so each query can go to one shard, and it should spread writes and storage evenly. A key that is monotonic, such as a timestamp or an auto-increment ID, sends all new writes to the last shard, which becomes a hot spot. A low-cardinality key, such as country, puts most data in a few shards. Tenant ID or a hash of a user ID is a common choice, with the tenant or user as the unit that never spans shards.

## 78: How do you generate unique IDs across multiple shards?

Sequences on separate databases can collide, so give each shard its own range or use an ID generator that does not need coordination. A Snowflake-style ID packs a timestamp, a worker or shard ID and a per-millisecond counter into 64 bits, and it stays sortable by time. UUIDv7 gives time-ordered 128-bit IDs that any node can create. Document the clock assumptions, because two nodes with skewed clocks can still produce IDs in a surprising order.

## 79: How do you run a query across shards from Node.js?

Keep a routing function that maps a shard key to a connection pool, and send single-shard queries directly. For a query that must touch every shard, such as a global admin list, run it on each pool in parallel with Promise.all, merge the results and sort and limit them in the application. Such fan-out queries cost the sum of every shard's work, so avoid them on hot paths. Add a timeout to each one, so a single slow shard does not hang the request.

```js
const shardPools = [poolA, poolB, poolC];

async function listRecentOrdersEverywhere(limit) {
  const results = await Promise.all(
    shardPools.map((p) =>
      p.query(
        "SELECT id, created_at FROM orders ORDER BY created_at DESC LIMIT $1",
        [limit],
      ),
    ),
  );
  return results
    .flatMap((r) => r.rows)
    .sort((a, b) => b.created_at - a.created_at)
    .slice(0, limit);
}
```

## 80: How do you design multi-tenant isolation with row-level security in PostgreSQL?

Add a tenant_id column to each tenant table, enable row-level security, and create a policy that compares the column with a per-session setting. The app sets the tenant in each transaction with set_config, so every query is filtered by the database, even if the app code forgets a WHERE clause. Superusers and roles with BYPASSRLS always skip policies, and table owners skip them unless FORCE is set, so the app should connect as a normal role. Test the policy with a second tenant's data before you rely on it.

```sql
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE invoices FORCE ROW LEVEL SECURITY;

CREATE POLICY invoices_tenant ON invoices
  USING (tenant_id = current_setting('app.tenant_id')::uuid);
```

```js
async function withTenant(tenantId, fn) {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    await client.query("SELECT set_config('app.tenant_id', $1, true)", [
      tenantId,
    ]);
    const result = await fn(client);
    await client.query("COMMIT");
    return result;
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release();
  }
}
```

## 81: How do you choose between schema-per-tenant and shared tables?

Shared tables with a tenant column are simple to migrate and pool, but a bug in a query can leak data, and very large tenants can skew the table. Schema-per-tenant isolates tables by name, so a missing filter cannot match another tenant's rows, and per-tenant backups are easy. The cost is migrations that run once per schema, many catalog entries, and connection setup that changes per tenant. For hundreds of tenants, schemas are workable; for tens of thousands, shared tables with row-level security usually win.

## 82: How do you move data to a new PostgreSQL server with logical replication?

Logical replication publishes row changes for chosen tables, and a subscriber applies them. Create a publication on the source, create the matching tables on the target, and create a subscription. The initial copy runs first, then changes stream until you cut over. Tables need a primary key or replica identity for updates and deletes to replicate, and sequences are not copied, so you must set them on the new server at cutover.

```sql
-- on the source
CREATE PUBLICATION app_pub FOR ALL TABLES;

-- on the target, after the schema is created
CREATE SUBSCRIPTION app_sub
  CONNECTION 'host=old-db dbname=app user=repl password=... '
  PUBLICATION app_pub;
```

## 83: How do you handle replication lag when a user checks their own write?

A common bug is a user saves a change, reloads the page from a replica, and sees the old value. Fix it by tracking the time or the WAL position of the user's last write, and routing that user's reads to the primary until the replica passes that point. Another option is to read from the primary for a few seconds after any write. Make the window short, because every read sent to the primary adds load there.

## 84: How do you find and watch slow queries in PostgreSQL?

Enable the pg_stat_statements extension, which records call counts, total and mean time, and rows for each normalized query. Sort by total_exec_time to find the queries that cost the most overall, and by mean_exec_time to find slow individual calls. Set log_min_duration_statement to log slow queries with their parameters where allowed. In MySQL, the slow query log and Performance Schema give the same kind of view.

```sql
SELECT calls, round(total_exec_time) AS total_ms, round(mean_exec_time, 2) AS mean_ms, query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

## 85: Serializable or repeatable read: which one should an inventory check use?

For a check such as "stock is above zero, so decrement it", a read followed by a separate write is the risky part. Under repeatable read, PostgreSQL aborts the second writer with SQLSTATE 40001, so the code must retry. A conditional update, UPDATE ... SET stock = stock - 1 WHERE id = $1 AND stock > 0, is simpler: the row lock makes the second writer wait, then re-check the condition, and it works under read committed. Use SERIALIZABLE only when the rule spans several rows and no single statement can enforce it, and retry on 40001.

## 86: How do you build a counter at high write rates without hot rows?

A single counter row updated thousands of times per second serializes every write on one row lock. Spread the increments over several rows, such as one row per counter slot chosen at random, and sum them on read. Or buffer increments in memory or in a queue and flush them in one batched UPDATE every second. Accept that the value is approximate in real time if the product allows it.

```sql
CREATE TABLE page_view_slots (
  page_id bigint NOT NULL,
  slot    smallint NOT NULL,
  views   bigint NOT NULL DEFAULT 0,
  PRIMARY KEY (page_id, slot)
);

UPDATE page_view_slots SET views = views + 1
WHERE page_id = $1 AND slot = floor(random() * 16)::smallint;
```

## 87: How do you model a tree or hierarchy in SQL?

An adjacency list stores a parent_id on each row. It is easy to write, but reading a whole subtree needs a recursive query. A recursive CTE walks the tree in one statement and works well for moderate depth. A closure table stores every ancestor and descendant pair, which makes subtree reads one indexed join but costs more to update when a node moves. Choose by the read pattern: frequent subtree reads favor a closure table, and mostly writes favor the adjacency list.

```sql
WITH RECURSIVE subtree AS (
  SELECT id, parent_id, name FROM categories WHERE id = $1
  UNION ALL
  SELECT c.id, c.parent_id, c.name
  FROM categories c
  JOIN subtree s ON c.parent_id = s.id
)
SELECT * FROM subtree;
```

## 88: How do you implement keyset pagination in a Node.js API?

Return an opaque cursor that encodes the sort values of the last row, and accept it as a query parameter. Decode it, then run a query that filters on those values with the same ORDER BY and a unique tiebreaker. Keep the sort order stable and indexed, and validate the cursor, because a tampered value should produce a 400, not a SQL error. Return a next cursor only when the page is full, so clients know when to stop.

```js
async function listPosts({ cursor, limit = 20 }) {
  const values = cursor
    ? JSON.parse(Buffer.from(cursor, "base64url").toString())
    : null;
  const { rows } = values
    ? await pool.query(
        `SELECT id, created_at, title FROM posts
         WHERE (created_at, id) < ($1, $2)
         ORDER BY created_at DESC, id DESC LIMIT $3`,
        [values.createdAt, values.id, limit],
      )
    : await pool.query(
        "SELECT id, created_at, title FROM posts ORDER BY created_at DESC, id DESC LIMIT $1",
        [limit],
      );
  const last = rows[rows.length - 1];
  const nextCursor =
    rows.length === limit
      ? Buffer.from(
          JSON.stringify({ createdAt: last.created_at, id: last.id }),
        ).toString("base64url")
      : null;
  return { items: rows, nextCursor };
}
```

## 89: When should search move from SQL to a separate search system?

SQL full-text search is a good first step, but it runs on the same server as your transactional data. Move search out when query load competes with writes, when you need typo tolerance or synonyms, or when you need facets and relevance tuning that SQL handles awkwardly. Keep the database as the source of truth and feed the search index from CDC or the outbox. Plan for the index lagging behind the database, and show the result of a search as eventually consistent.

## 90: How do you retain time-series data without slow deletes?

Partition the table by time, and run retention by detaching or dropping the oldest partitions. A DELETE of millions of rows creates dead tuples, generates WAL and takes a long time, while DROP TABLE on a partition is nearly instant. Detach the partition first with ALTER TABLE ... DETACH PARTITION ... CONCURRENTLY, then archive or drop it. Schedule the job, and create the next partitions ahead of time so inserts never fail.

## 91: How do you store money, and what goes wrong with floating point?

Binary floating point cannot represent most decimal fractions exactly, so 0.1 + 0.2 does not equal 0.3, and totals drift after many operations. Store money as an integer count of the minor unit, such as cents, or as NUMERIC with a fixed scale, which PostgreSQL computes exactly. Store the currency code next to every amount, and never add amounts in different currencies. Convert to decimal strings or integers in the API, because JavaScript numbers are doubles and lose precision above 2^53.

## 92: How do you index and query jsonb in PostgreSQL?

Use jsonb rather than json, because jsonb is stored in a binary form that supports indexing and faster reads. For containment queries like WHERE attrs @> '{"color": "red"}', add a GIN index with jsonb_path_ops, which is smaller and faster for containment. For a single key that you query often, a B-tree index on an expression, such as ((attrs->>'sku')), is cheaper. Promote keys you filter on constantly to real columns.

```sql
CREATE INDEX products_attrs_gin ON products USING gin (attrs jsonb_path_ops);
CREATE INDEX products_sku_idx ON products ((attrs->>'sku'));
```

## 93: How do you insert many rows efficiently from Node.js?

A single INSERT with many VALUES tuples is much faster than one round trip per row, and it stays under the parameter limit when you batch in chunks of a few thousand values. For very large loads, COPY is fastest, and the pg-copy-streams package streams data into COPY FROM STDIN. Wrap the batches in a transaction, or commit per chunk so one failure does not roll back hours of work. Drop non-essential indexes during a huge load and rebuild them afterward.

```js
function buildInsert(rows) {
  const values = [];
  const placeholders = rows.map((row, i) => {
    values.push(row.name, row.email);
    return `($${i * 2 + 1}, $${i * 2 + 2})`;
  });
  return {
    text: `INSERT INTO users (name, email) VALUES ${placeholders.join(", ")}`,
    values,
  };
}

const q = buildInsert(chunk);
await pool.query(q.text, q.values);
```

## 94: How do you design a rate-limit or quota table without contention?

A row per user per window, updated with an upsert, is simple and correct. Use INSERT ... ON CONFLICT (user_id, window_start) DO UPDATE SET count = t.count + 1 RETURNING count, and reject the request when the count passes the limit. Contention rises when one key is very hot, so for high-traffic limits move the counter to Redis with INCR and EXPIRE, and keep the SQL table for billing-grade quotas. Pick a window size that matches the rule, such as one minute or one day.

```sql
INSERT INTO rate_counters (user_id, window_start, count)
VALUES ($1, date_trunc('minute', now()), 1)
ON CONFLICT (user_id, window_start)
DO UPDATE SET count = rate_counters.count + 1
RETURNING count;
```

## 95: How do you monitor replication lag and set failover thresholds?

On the primary, query pg_stat_replication for replay_lag, write_lag and flush_lag per standby, and on a replica, use pg_last_xact_replay_timestamp to see how old the replayed data is. Export these to your metrics system and alert when lag is above the level your RPO allows. Lag in bytes shows how far behind a replica is in WAL, and it is useful when time-based lag looks flat because nothing is being written. Decide the thresholds before an incident, because automatic failover on a lagging replica can lose data.

## 96: How do you manage schema changes across environments and team members?

Keep all migrations in the repository, numbered or timestamped, and run them in the same order in every environment. Run migrations as a separate deploy step before the new code starts, and make each one safe to run with the old code still running. Do not allow two branches to create migrations with the same number, and reorder them only before merge. Record applied migrations in a table, and check in CI that a fresh database and a migrated database have the same schema.

## 97: When do CTEs act as optimization fences?

Before PostgreSQL 12, every common table expression was materialized, which blocked the planner from pushing filters into it. Since PostgreSQL 12, a non-recursive CTE that is referenced once is inlined by default. You can force the old behavior with AS MATERIALIZED, or force inlining with AS NOT MATERIALIZED. Use a CTE for readability, and check the plan when a filter outside the CTE is not reaching the index.

```sql
WITH recent AS MATERIALIZED (
  SELECT id, customer_id FROM orders WHERE created_at > now() - interval '1 day'
)
SELECT customer_id, count(*) FROM recent GROUP BY customer_id;
```

## 98: How do you diagnose a deadlock from the logs?

PostgreSQL logs the two statements and the lock they were waiting on when it detects a deadlock, and the error is raised in one of the transactions. Find the queries in the log, then map them to the code paths that run them. Most deadlocks come from two code paths that update the same rows in a different order, so fix the order in both paths. Keep the transactions short, and make sure the retry logic logs the deadlock with enough context.

## 99: What are statement_timeout and lock_timeout, and why set them?

statement_timeout cancels any statement that runs longer than the limit, and lock_timeout cancels a statement that waits too long for a lock. Setting lock_timeout protects a migration or a DDL statement from queuing behind a long transaction and then blocking everyone else, which is a common outage cause. idle_in_transaction_session_timeout ends sessions that hold a transaction open and do nothing, which frees their locks. Set these per role or per session in the app connection, and keep migrations on a shorter lock_timeout.

```sql
ALTER ROLE app_user SET statement_timeout = '5s';
ALTER ROLE app_user SET idle_in_transaction_session_timeout = '30s';
```

For a migration session: `SET lock_timeout = '2s';` before the ALTER TABLE.

## 100: How do you choose ON DELETE behavior for a foreign key?

RESTRICT or NO ACTION blocks deleting a parent row while children exist, which is the safe default for business records such as orders. CASCADE deletes the children with the parent, which fits owned data such as line items or user settings. SET NULL keeps the child and clears the reference, which suits optional links. Choose per relationship, based on whether the child has meaning without the parent, and write the choice into the migration so it is visible.

# Advanced Questions (101-150)

## 101: Design a URL shortener that handles 10,000 redirects per second on PostgreSQL.

Keep the write path and the read path apart. Redirects are read-only lookups on short_code, so put a unique index on that column, serve the hot codes from a Redis or in-process cache with a TTL, and run several read replicas behind a load balancer. Creating links is a low-volume insert, so one primary can handle it, and the short code generator can use a bigint sequence encoded in base62 to avoid collisions. Click counts go to an append-only table or a queue, then roll up in batches. Measure the cache hit ratio and the replica lag, because a stale or missing link is the failure users see.

## 102: Design the checkout flow of an e-commerce store so it never oversells stock.

Reserve stock in the same transaction as the order, with a conditional decrement on an inventory row or a reservations table with a unique constraint per order line. Read the cart price from the catalog once and store the snapshot on the order, then charge the payment provider using an idempotency key tied to the order ID. If the payment fails or times out, a background job releases the reservation after a deadline. Use the outbox pattern to publish OrderPlaced events, so fulfillment and email services react only to committed orders.

## 103: Design a double-entry ledger that supports audits, reversals and a daily balance report.

Model journal entries and postings as append-only tables, with each entry's postings summing to zero per currency, enforced by a deferred constraint trigger that checks the sum at commit. Corrections are reversing entries that link to the original, and no row is ever updated or deleted. Balances are derived; a daily snapshot table stores the closing balance per account, and each report starts from the last snapshot. Protect the table with an append-only role, and store a hash chain of entries if auditors need tamper evidence.

## 104: Design multi-region reads with a single write region for a SQL database.

Run the primary in one region and asynchronous replicas in others, and route reads to the nearest replica by default. Each user's writes go to the primary, so you need a rule for read-your-writes, such as sending a user's reads to the primary until the replica passes the write's LSN, or for a short time window. Accept that a cross-region failover can lose the last committed transactions unless you pay for synchronous replication across regions. Write down the RPO and RTO and test the promotion runbook.

## 105: How would you shard a SaaS database that grows to 50,000 tenants?

Start with tenant ID as the shard key and assign tenants to shards through a directory table, not by a hash alone, so you can move a large tenant without rehashing everything. Group small tenants on shared shards and give very large tenants their own shard. Each shard is a primary with replicas, and a router in the app or a proxy looks up the tenant on each request and caches the mapping. Global data, such as plans and users across tenants, lives in a separate database, and migrations run on each shard with a version table that tracks progress.

## 106: How does MVCC work in PostgreSQL, and what does it cost?

Each UPDATE writes a new version of the row and marks the old one as dead for transactions that started earlier. Each row version records the transaction IDs that created and deleted it, and each transaction reads the versions visible in its snapshot, so readers never block writers. The cost is dead row versions that autovacuum must clean up, index entries that point to old versions, and table bloat when vacuum falls behind. Long transactions hold back cleanup for the whole database, which is why you keep them short.

## 107: How does InnoDB's MVCC and gap locking affect design in MySQL?

InnoDB gives consistent nonlocking reads through a snapshot, but locking reads and writes use row locks plus gap locks under REPEATABLE READ. A gap lock stops other transactions from inserting into a range of index values, which prevents phantoms, but it can block inserts across unrelated rows. A query that scans without a useful index locks many gaps and rows, so the right index is a locking concern as well as a speed concern. Under READ COMMITTED, InnoDB drops most gap locks, which many teams choose for high-concurrency workloads.

## 108: Which anomalies do the isolation levels prevent, and what is write skew?

Dirty reads, non-repeatable reads and phantom reads are the classic anomalies, and each isolation level prevents a different set of them. Write skew happens when two transactions read an overlapping set of rows, each makes a decision based on that read, and each writes a different row, so the combined result breaks a rule. A classic example is two doctors who each check that at least one doctor is on call, then both go off call. Only serializable isolation, or an explicit lock or constraint on the shared rule, prevents write skew.

```sql
-- Both sessions run this, then each updates its own row.
SELECT count(*) FROM doctors WHERE on_call = true;  -- sees 2
UPDATE doctors SET on_call = false WHERE id = $1;   -- each session updates a different row
```

## 109: How do you run serializable transactions under heavy load?

SERIALIZABLE in PostgreSQL uses predicate locks and dependency tracking, so it aborts some transactions with 40001 even when no real conflict exists. Keep each transaction small, touch as few rows and ranges as possible, and make the work idempotent so a retry is safe. Index the predicates you read, because a scan without an index takes broad predicate locks. Add a retry loop with jittered backoff, and monitor the abort rate, since a rising rate is a sign of design problems rather than bad luck.

## 110: How does PostgreSQL streaming replication work internally?

The primary streams WAL records over a replication connection to each standby, and the standby writes them to its own WAL and replays them. The walsender process on the primary tracks each standby's flush and replay positions, and the walreceiver on the standby reports them back. Replication slots keep WAL on the primary until a consumer has read it, which prevents a lagging replica from losing data, but an inactive slot can fill the disk. Monitor slot retention, not just lag.

## 111: How do you measure and plan for failover, and what can you lose?

Failover is the promotion of a replica to primary after the primary fails. With asynchronous replication, any commits the replica had not received are lost, which sets your RPO. RTO is the time to detect the failure, promote the replica, update the connection routing and warm the cache. Automated tools such as Patroni or a managed service shorten detection, but you still need to test the full path under load. Agree the RPO and RTO with the business before picking the replication mode.

## 112: How do you prevent split brain, where two nodes both accept writes?

Split brain happens when a network partition leaves the old primary running while a new primary is promoted, so writes go to both. Prevent it with a consensus-based leader election, such as etcd or Consul behind Patroni, so a node can be primary only while it holds a lease. Fence the old primary before promotion, by revoking its ability to accept connections or by using STONITH on the infrastructure. The app should connect through a virtual endpoint that moves only with the lease, not to a fixed host.

## 113: How do consensus-based SQL databases differ from a primary with replicas?

A primary with replicas uses one writer per shard and promotes a replica on failure, so failover is a managed event that can lose data if asynchronous. A consensus-based system such as CockroachDB or Spanner replicates each range of data through Raft, and a write commits once a majority of replicas agree. That gives zero data loss on single-node failure and multi-region writes, at the cost of higher commit latency, the need to think about contention on hot ranges, and a different operational model. Choose it when you need multi-region writes or very high availability for a single dataset.

## 114: How do you upgrade a PostgreSQL major version with minimal downtime?

Set up a new server on the new version, copy the schema, and create a logical replication publication on the old server and a subscription on the new one. Let the copy catch up, then check row counts and checksums on critical tables. At cutover, stop writes briefly, wait for the subscriber to reach the last change, copy the sequence values, and point the app at the new server. Keep the old server available for a rollback window, and rehearse the whole sequence on a copy of production.

## 115: When should you use a distributed PostgreSQL extension such as Citus instead of app-level sharding?

Citus adds sharding, distributed queries and reference tables to PostgreSQL, so applications keep standard SQL, joins on co-located keys and transactions within a shard. App-level sharding gives you full control and no extra extension, but every query, migration and join across shards is your code to write and maintain. Choose Citus when most queries include the distribution key and you want the database to plan distributed queries for you. Choose app-level sharding when your access patterns are simple and your team wants to own the routing.

## 116: How do you run transactions across shards: two-phase commit or sagas?

Two-phase commit has a coordinator ask every shard to prepare, then commit, which gives atomicity across shards. It holds locks during the prepare phase and blocks when the coordinator fails, so use it rarely and keep the transactions short. A saga breaks the work into local transactions, each with a compensating action for rollback, and accepts a period where the system is partly done. Most product flows fit sagas with idempotent steps, and two-phase commit suits a few critical operations with strict atomicity.

## 117: How do you reshard a live database without downtime?

Add new shards, and move tenants or key ranges to them one at a time using a copy with change capture. Copy the rows in batches, then replay changes from the source until the lag is near zero. Briefly pause writes for that tenant, let the last changes apply, update the directory table so routing points to the new shard, and resume. Keep the old copy until the new shard has passed validation, and make the routing change the only step that needs coordination.

## 118: How does the working set and buffer cache drive design decisions?

PostgreSQL uses shared_buffers plus the operating system page cache, and MySQL uses the InnoDB buffer pool. Performance is good while the hot part of the data and indexes fits in memory, and it degrades sharply when reads go to disk. Check the cache hit ratio with pg_statio_user_tables or the InnoDB buffer pool metrics. Keep indexes narrow and remove unused ones, so the working set stays small, and partition or archive cold data so that it does not evict hot pages.

## 119: How do you diagnose a plan regression after a statistics change?

Start by capturing the plan for the slow query with EXPLAIN (ANALYZE, BUFFERS) and comparing it with a plan from before the change. Check whether ANALYZE ran recently and whether the estimated and actual row counts diverge on the join or filter column. Fix the cause: raise the statistics target on that column, create extended statistics for correlated columns, or rewrite the query. Use plan pinning or hints only as a last resort, because they hide the problem.

```sql
ALTER TABLE orders ALTER COLUMN status SET STATISTICS 500;
ANALYZE orders;
CREATE STATISTICS orders_status_region (dependencies) ON status, region FROM orders;
ANALYZE orders;
```

## 120: How does the planner use statistics, and when do you need ANALYZE?

The planner estimates how many rows each condition returns using per-column statistics: most common values, histograms and the number of distinct values. It then picks the join order and access path with the lowest estimated cost. Autovacuum runs ANALYZE automatically, but after a bulk load or a big change in data distribution, the statistics can be wrong until it runs. Run ANALYZE explicitly after large loads in the same migration or job that loaded the data.

## 121: How do you handle hot partitions and skewed keys?

A skewed key, such as one customer with 40 percent of the traffic, overloads the shard or partition that owns it. Split the hot key across several sub-keys, such as customer_id plus a small suffix, and merge the results on read. Move the largest tenant to a dedicated shard, and cache its read-heavy queries. Monitor per-shard load, not only the total, because averages hide hot spots.

## 122: What causes a connection storm, and how do you prevent it?

A connection storm happens when many app instances restart or lose the database at once, and every instance opens its full pool together. Each new PostgreSQL connection costs a process fork and authentication, so the database slows down and more connections pile up. Prevent it with a pooler such as PgBouncer, a small pool per instance, jittered reconnect backoff, and a connection timeout in the app. Keep a reserved set of admin connections so you can still investigate.

## 123: How do you protect a database from a traffic spike?

Rate limit at the edge and per user, so one client cannot consume all the capacity. Put expensive or non-urgent work into a queue, and serve the most common reads from a cache. Set statement_timeout and a pool queue limit, so slow queries fail fast instead of piling up. Load test the expected peak plus headroom, and define which features to turn off first when the database approaches its limit.

## 124: How do you secure a SQL database used by a Node.js service?

Give the app a dedicated role with only the privileges it needs, such as SELECT, INSERT and UPDATE on its own tables, and never the owner role. Require TLS for every connection with sslmode=verify-full and the CA certificate, and restrict network access with security groups or private networking. Store the password in a secrets manager and rotate it. Use row-level security for tenant isolation where the app shares tables, and audit privileged actions.

```js
const pool = new Pool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: "app",
  ssl: { rejectUnauthorized: true, ca: process.env.DB_CA_CERT },
  max: 10,
});
```

## 125: How do you prevent SQL injection in Node.js, and where does it still fail?

Parameterized queries, such as pool.query with $1 placeholders, keep user input out of the SQL text, and that stops nearly all injection. Injection still happens when the app builds identifiers such as table or column names, ORDER BY clauses or LIKE patterns from user input, because placeholders cannot stand in for identifiers. Validate those against an allowlist, and map them to known SQL fragments. Also watch dynamic JSON-to-SQL builders and raw query helpers that accept strings.

```js
const SORT_COLUMNS = { created: "created_at", name: "name" };

async function listUsers(sortKey) {
  const column = SORT_COLUMNS[sortKey] ?? "created_at";
  const { rows } = await pool.query(
    `SELECT id, name FROM users ORDER BY ${column}`,
  );
  return rows;
}
```

## 126: How do you handle a long-running transaction that blocks vacuum?

A transaction open for hours holds back the oldest snapshot it needs, so vacuum cannot remove row versions newer than that snapshot. Tables grow and queries slow down across the whole database, not only on the table that was written. Find the culprit in pg_stat_activity by sorting on xact_start, then end it with pg_terminate_backend if it is safe. Prevent recurrence with idle_in_transaction_session_timeout and by keeping external calls out of transactions.

```sql
SELECT pid, usename, state, now() - xact_start AS open_for, left(query, 80) AS query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
ORDER BY xact_start
LIMIT 5;
```

## 127: What is transaction ID wraparound, and how do you prevent it?

PostgreSQL transaction IDs are 32-bit counters, and the database compares them with modular arithmetic, so old rows must be marked frozen before the counter wraps around. If autovacuum cannot freeze rows in time, PostgreSQL stops accepting writes to protect data, which is a full outage. Prevent it by keeping autovacuum healthy, avoiding long transactions, and watching the age of datfrozenxid. Alert well before the limit, and run a manual VACUUM FREEZE on the oldest tables when the age climbs.

```sql
SELECT datname, age(datfrozenxid) AS xid_age
FROM pg_database
ORDER BY xid_age DESC;
```

## 128: How do you design a tamper-evident audit trail in SQL?

Write audit rows in the same transaction as the change, using a trigger or the application, so no change exists without its record. Make the audit table append-only by revoking UPDATE and DELETE from the app role, and store the actor, the old and new values, and a timestamp from the database clock. For stronger evidence, chain each row to the hash of the previous row and periodically publish the latest hash to a system the database operators cannot edit. Keep the audit table in a separate schema with its own retention rules.

## 129: How do you delete personal data across replicas, backups and CDC streams?

Deletion in the primary is the easy part. Replicas receive it automatically, but backups keep the data until they expire, and CDC topics or search indexes keep their own copies. Put the deletion request in a durable job that removes the rows, publishes a delete event for downstream systems, and records that each system confirmed it. For backups, document the retention window, and make restores re-run pending deletions so deleted data does not come back. Crypto-shredding, where each user's data is encrypted with a key you destroy, is an option when copies are hard to find.

## 130: How do you design an append-only event store in SQL, and what about sequence gaps?

An event store table has a stream ID, a version within the stream, an event type, a JSON payload and a timestamp, with a unique constraint on (stream_id, version). That constraint gives optimistic concurrency: two writers that append the same version cannot both succeed. Global ordering across streams is harder, because a sequence value can be assigned to a transaction that commits later than one with a higher number. Readers that tail the log must handle gaps by waiting briefly or by tracking the commit order, not by assuming there are no holes.

## 131: Why do ordering and gap-free numbering matter for invoices under concurrency?

A sequence hands out numbers without waiting for the transaction to commit, so a rolled-back invoice leaves a gap, and two concurrent transactions can commit in the reverse order of their numbers. If tax rules require gap-free numbers, you cannot use a plain sequence. A safe option is a counter row locked with SELECT ... FOR UPDATE inside the invoice transaction, which serializes invoice creation and avoids gaps, at the cost of throughput. Separate the legal number from internal IDs, and make the lock short.

## 132: How do you stream changes from SQL into a search index or a warehouse?

Change Data Capture reads the database log, such as PostgreSQL logical decoding or the MySQL binlog, and publishes each row change to a stream. Debezium with Kafka is a common setup, and it gives you ordered changes per row plus a way to replay them. Consumers write to the search index or warehouse and must be idempotent, because redelivery happens after failures. Watch the replication slot, since a stopped connector keeps WAL on the primary.

## 133: How do you change a large MySQL table without locking it?

Some ALTER TABLE operations are instant or in-place in MySQL 8.4, such as adding a column at the end of a table, but many still copy the table and block writes. For those, use an online schema change tool such as gh-ost or pt-online-schema-change. These tools create a shadow table, copy rows in chunks, capture ongoing changes through the binlog or triggers, and swap the tables at the end. Test the tool on a replica first, and check the replication lag throughout the copy.

## 134: How do you plan capacity for a SQL primary: IOPS, memory and connections?

Start from the workload: queries per second, write rate, row size and the working set. Memory should hold the hot indexes and data, which sets the instance size, and IOPS must cover checkpoints, WAL writes and the random reads that miss the cache. Connections come from the number of app instances times the pool size, plus replicas and admin tools. Load test at two to three times the expected peak, and watch CPU, IO wait and cache hit ratio together, because one alone can mislead.

## 135: How do you run disaster recovery drills for a SQL database?

Schedule restores from backups into a fresh environment, and time them against the RTO. Run a point-in-time recovery to a chosen timestamp, then check row counts and a few business queries against known values. Test the failover runbook too, including DNS or endpoint changes and the application's reconnect behavior. Record every gap you find, and fix the runbook before the next drill.

## 136: What are the trade-offs of active-active multi-region SQL writes?

Active-active means two or more regions accept writes to the same dataset, which lowers write latency for distant users and survives a region outage. The cost is conflict handling: concurrent updates to the same row in two regions must be resolved, either by a consensus database that orders them, or by application rules such as last-writer-wins or merging. Unique constraints across regions need a global coordinator or a partitioning rule that gives each region its own keys. Most teams start with active-passive, and move to active-active only for data with clear regional ownership.

## 137: Design a read-heavy product catalog where SQL is the source of truth.

Store products in PostgreSQL with a unique key on the SKU and indexes for the common category and price filters. Serve product pages from a CDN or a Redis cache keyed by product ID, with a TTL and invalidation on update through the outbox. Search and faceted filters go to a search index fed by CDC, and inventory stays in the primary because it needs strong consistency. Read traffic goes to replicas, and the product page tolerates a few seconds of staleness while the cart and checkout read the primary.

## 138: Design a leaderboard. When is SQL enough, and when do you need Redis?

A leaderboard with a few thousand players and occasional updates fits in SQL with an index on the score and a query that uses ORDER BY score DESC LIMIT 100. Rank lookups for one user need a count of higher scores, which is fine with a proper index at moderate scale. At millions of players and constant score updates, a sorted set in Redis (ZADD, ZRANK, ZREVRANGE) gives fast ranks and top lists. Keep the scores in SQL as the record of truth, and rebuild the Redis set from it when needed.

```js
async function recordScore(userId, score) {
  await pool.query(
    "INSERT INTO scores (user_id, score) VALUES ($1, $2) ON CONFLICT (user_id) DO UPDATE SET score = GREATEST(scores.score, EXCLUDED.score)",
    [userId, score],
  );
  await redis.zAdd("leaderboard", { score, value: String(userId) }); // node-redis v4 API
}
```

## 139: Scenario: p99 latency doubled right after a deploy. Walk through the diagnosis.

First check whether the slowdown is in the database or the app by comparing query time with request time in the traces. Then look at pg_stat_statements for the queries whose mean time or call count changed since the deploy, and compare their plans with EXPLAIN ANALYZE. Common causes are a new query without an index, an ORM change that added N+1 queries, a larger pool that overloads the database, or a migration that changed statistics. Roll back the release if the cause is not clear within minutes, and fix forward once you know.

## 140: Scenario: replica lag grows to minutes during a bulk import. What do you do?

First confirm the lag with pg_stat_replication and check whether the replica can keep up with the write rate, because replay is single-threaded per standby in PostgreSQL. Pause or slow the import with the batch size and a sleep between batches, and move reads that need fresh data to the primary while the lag is high. If the replica is far behind, check for a long-running query on it that blocks replay, which can happen with hot standby conflicts. After the import, make sure the replica catches up before you point the read traffic back.

## 141: Scenario: primary CPU is at 100 percent after a new feature ships. How do you respond?

Find the top queries with pg_stat_activity to see what is running now, and pg_stat_statements for the cost over time. If one query is the cause, reduce its load right away by caching it, limiting its page size or disabling the feature behind a flag. Then fix it properly with an index or a rewritten query, and confirm the plan change in staging. Afterward, add a query-cost alert, a review step for queries on large tables, and a load test for the feature.

## 142: How do you build a job scheduler on SQL that runs each job exactly once?

True exactly-once delivery across systems is not possible, so aim for at-least-once execution with idempotent effects. Store jobs with a run_at time, a status and a lease expiry, claim them with SELECT ... FOR UPDATE SKIP LOCKED, and extend the lease while the worker runs. If a worker dies, the lease expires and another worker picks the job up, so the job's side effects must be idempotent, such as using a unique key per job run. Record each attempt so you can see retries and failures.

## 143: How do you order events across machines with clock skew?

Wall-clock timestamps from different machines can disagree by milliseconds or more, so they cannot give a true order across writers. Use the database's own clock for one database, since all commits go through one server, or a logical sequence per aggregate, such as the stream version in an event store. For cross-service ordering, a hybrid logical clock or a single sequencing service is needed. Document which field defines order, and never sort business events by a client-provided time alone.

## 144: How do you run analytics rollups without hurting the transactional database?

Send analytical queries to a read replica, a separate analytics database or a columnar store such as ClickHouse or BigQuery, fed by CDC. Precompute daily and hourly rollups in a batch job, store them in summary tables, and let dashboards read those tables. Set a statement timeout and a separate role for reporting, so a runaway report cannot take down the app. Accept that analytics data is delayed by the pipeline.

## 145: PostgreSQL or MySQL for a new system? Give a trade-off answer.

Both can run a large system, so the decision depends on the features you need and the team's skills. PostgreSQL is a strong pick when you need rich types, JSONB indexing, advanced constraints, row-level security, PostGIS or extensions, and its default isolation with SSI for serializable work. MySQL with InnoDB is a strong pick for simple, well-understood workloads, mature managed hosting, and a team with deep MySQL operations experience. Whichever you pick, make the decision against your access patterns and failover needs, and test them on the actual engine.

## 146: Design a payments ledger with exactly-once effects and daily reconciliation.

Use the double-entry ledger model with append-only postings, and give every payment an idempotency key that is unique in the database, so a retried request cannot post twice. Record the provider's transaction ID with a unique constraint, and treat provider webhooks as at-least-once events that are deduplicated the same way. Reconciliation is a daily job that compares the provider's settlement file with the ledger, lists mismatches by ID, and writes adjustment entries after a human review. Keep the provider's raw files as evidence, and make every adjustment traceable to a reason.

## 147: How do you test a failover and a migration in staging so the results mean something?

Staging must match production in engine version, configuration, data volume and replication topology, or the results will not transfer. Restore a recent production backup, so the migration runs against real row counts and data shapes, and measure its locks and duration. Run the failover drill with real load, and check the application's reconnect behavior, not only the database promotion. Record the timings and compare them with the RTO and the lock budget before you schedule the production change.

## 148: How do you set retry budgets so application retries do not overload the database?

Each layer that retries multiplies the load: three retries at the client, three at the API and three at the pool can turn one failure into twenty-seven attempts. Set a single retry policy per layer, with exponential backoff and jitter, and a total retry budget per request. Retry only transient errors, such as serialization failures, deadlocks and connection resets, and never retry a non-idempotent write without an idempotency key. Watch the retry rate as a metric, because a rising rate is an early warning of an outage.

## 149: How would you design a SQL schema for telemetry ingestion at 100,000 inserts per second?

Avoid per-row round trips by batching inserts through COPY or large multi-row INSERT statements from a buffer in each ingestion worker. Partition by time, keep the table narrow, use a bigint identity or a time-ordered key, and index only the query patterns you need, since every index costs on every insert. Put raw telemetry in a time-partitioned table with short retention, and roll it up into hourly summary tables for dashboards. A single PostgreSQL primary can reach that rate with careful batching, but many teams move raw telemetry to a time-series or columnar store at that scale.

## 150: How would you review an existing SQL schema for scale risks before a launch?

Start with the top twenty queries and check each one against an index with EXPLAIN, looking for sequential scans on tables that will grow. Check the primary keys and data types, the unique constraints that enforce business rules, and the foreign keys on high-churn tables. Look for unbounded lists without keyset pagination, transactions that call external services, columns that will be rewritten by migrations, and tables with no retention plan. Finish with the operational side: backups and restore tests, connection limits, monitoring for replication lag and slow queries, and a written failover plan.
