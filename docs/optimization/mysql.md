# MySQL Optimization Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers about making MySQL fast, split into three levels: 50 easy, 50 moderate and 50 advanced. They cover the InnoDB buffer pool, indexes and the clustered primary key, reading EXPLAIN and EXPLAIN ANALYZE output, the slow query log, the Performance Schema and sys schema, redo and binary logs, locking and isolation, replication, partitioning, online schema changes and server configuration.

The answers target MySQL 8.4 LTS, the current long-term support series, and note where behavior differs in the 9.x Innovation releases. Features that were removed, such as the query cache, are called out so you know what you will not find on a modern server. Application code uses Node.js with the `mysql2` package.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is InnoDB and why does it matter for performance?](#1-what-is-innodb-and-why-does-it-matter-for-performance)
- [2: What is the InnoDB buffer pool?](#2-what-is-the-innodb-buffer-pool)
- [3: How do you check the current buffer pool size and hit rate?](#3-how-do-you-check-the-current-buffer-pool-size-and-hit-rate)
- [4: What is a clustered index in InnoDB?](#4-what-is-a-clustered-index-in-innodb)
- [5: Why does the choice of primary key matter for InnoDB?](#5-why-does-the-choice-of-primary-key-matter-for-innodb)
- [6: How do secondary indexes work in InnoDB?](#6-how-do-secondary-indexes-work-in-innodb)
- [7: What is a covering index?](#7-what-is-a-covering-index)
- [8: How do you create a composite index in MySQL?](#8-how-do-you-create-a-composite-index-in-mysql)
- [9: What is the leftmost prefix rule?](#9-what-is-the-leftmost-prefix-rule)
- [10: What does EXPLAIN show?](#10-what-does-explain-show)
- [11: What do the common values of the type column in EXPLAIN mean?](#11-what-do-the-common-values-of-the-type-column-in-explain-mean)
- [12: What does Using filesort mean in EXPLAIN?](#12-what-does-using-filesort-mean-in-explain)
- [13: What does Using temporary mean in EXPLAIN?](#13-what-does-using-temporary-mean-in-explain)
- [14: What is the difference between EXPLAIN and EXPLAIN ANALYZE?](#14-what-is-the-difference-between-explain-and-explain-analyze)
- [15: How do you turn on the slow query log?](#15-how-do-you-turn-on-the-slow-query-log)
- [16: What is long_query_time?](#16-what-is-long_query_time)
- [17: What happened to the query cache in MySQL?](#17-what-happened-to-the-query-cache-in-mysql)
- [18: What is the default transaction isolation level in MySQL?](#18-what-is-the-default-transaction-isolation-level-in-mysql)
- [19: What is the difference between DATETIME and TIMESTAMP?](#19-what-is-the-difference-between-datetime-and-timestamp)
- [20: Why should you use utf8mb4 instead of utf8?](#20-why-should-you-use-utf8mb4-instead-of-utf8)
- [21: What is the default character set and collation in MySQL 8.4?](#21-what-is-the-default-character-set-and-collation-in-mysql-84)
- [22: What does SHOW PROCESSLIST show?](#22-what-does-show-processlist-show)
- [23: Why should you not use FLOAT or DOUBLE for money?](#23-why-should-you-not-use-float-or-double-for-money)
- [24: Which integer type should you use for an ID column?](#24-which-integer-type-should-you-use-for-an-id-column)
- [25: What is AUTO_INCREMENT and why can it have gaps?](#25-what-is-auto_increment-and-why-can-it-have-gaps)
- [26: What does innodb_flush_log_at_trx_commit control?](#26-what-does-innodb_flush_log_at_trx_commit-control)
- [27: What is the binary log used for?](#27-what-is-the-binary-log-used-for)
- [28: Which binary log format is the default, and why does it matter?](#28-which-binary-log-format-is-the-default-and-why-does-it-matter)
- [29: Why does a Node.js app need a connection pool?](#29-why-does-a-nodejs-app-need-a-connection-pool)
- [30: How do you pass values safely to a query in mysql2?](#30-how-do-you-pass-values-safely-to-a-query-in-mysql2)
- [31: What is the difference between pool.query and pool.execute in mysql2?](#31-what-is-the-difference-between-poolquery-and-poolexecute-in-mysql2)
- [32: What is the difference between a primary key and a unique index?](#32-what-is-the-difference-between-a-primary-key-and-a-unique-index)
- [33: Does MySQL index foreign key columns automatically?](#33-does-mysql-index-foreign-key-columns-automatically)
- [34: How do you list the indexes on a table?](#34-how-do-you-list-the-indexes-on-a-table)
- [35: What does ANALYZE TABLE do?](#35-what-does-analyze-table-do)
- [36: What does OPTIMIZE TABLE do and when should you run it?](#36-what-does-optimize-table-do-and-when-should-you-run-it)
- [37: What is a full table scan?](#37-what-is-a-full-table-scan)
- [38: Why does wrapping an indexed column in a function slow the query down?](#38-why-does-wrapping-an-indexed-column-in-a-function-slow-the-query-down)
- [39: Why does a LIKE pattern with a leading wildcard not use an index?](#39-why-does-a-like-pattern-with-a-leading-wildcard-not-use-an-index)
- [40: Why is OFFSET pagination slow on large tables?](#40-why-is-offset-pagination-slow-on-large-tables)
- [41: What is the main difference between InnoDB and MyISAM?](#41-what-is-the-main-difference-between-innodb-and-myisam)
- [42: What is a row lock in InnoDB?](#42-what-is-a-row-lock-in-innodb)
- [43: What is autocommit and how does it affect performance?](#43-what-is-autocommit-and-how-does-it-affect-performance)
- [44: What does SELECT ... FOR UPDATE do?](#44-what-does-select--for-update-do)
- [45: What is a deadlock and how does InnoDB handle it?](#45-what-is-a-deadlock-and-how-does-innodb-handle-it)
- [46: Why is COUNT(*) slow on large InnoDB tables?](#46-why-is-count-slow-on-large-innodb-tables)
- [47: What is sql_mode and why does it matter?](#47-what-is-sql_mode-and-why-does-it-matter)
- [48: What is the default max_connections value?](#48-what-is-the-default-max_connections-value)
- [49: How do you read the current value of a server variable?](#49-how-do-you-read-the-current-value-of-a-server-variable)
- [50: What is the Performance Schema?](#50-what-is-the-performance-schema)

### Moderate Questions (51-100)

- [51: How do you find the most expensive query shapes with the Performance Schema?](#51-how-do-you-find-the-most-expensive-query-shapes-with-the-performance-schema)
- [52: What is the sys schema and how is it different from the Performance Schema?](#52-what-is-the-sys-schema-and-how-is-it-different-from-the-performance-schema)
- [53: How do you find queries that scan whole tables?](#53-how-do-you-find-queries-that-scan-whole-tables)
- [54: How do you find unused and redundant indexes?](#54-how-do-you-find-unused-and-redundant-indexes)
- [55: What is an invisible index and why is it useful?](#55-what-is-an-invisible-index-and-why-is-it-useful)
- [56: What are descending indexes?](#56-what-are-descending-indexes)
- [57: What is a functional key part index?](#57-what-is-a-functional-key-part-index)
- [58: What are histograms and when do you create them?](#58-what-are-histograms-and-when-do-you-create-them)
- [59: What is index merge and why can it be a problem?](#59-what-is-index-merge-and-why-can-it-be-a-problem)
- [60: What is index condition pushdown?](#60-what-is-index-condition-pushdown)
- [61: What is multi-range read?](#61-what-is-multi-range-read)
- [62: What is the difference between EXPLAIN FORMAT=TREE and EXPLAIN FORMAT=JSON?](#62-what-is-the-difference-between-explain-formattree-and-explain-formatjson)
- [63: What is a hash join?](#63-what-is-a-hash-join)
- [64: How does the optimizer decide the join order?](#64-how-does-the-optimizer-decide-the-join-order)
- [65: What are optimizer hints?](#65-what-are-optimizer-hints)
- [66: Does MySQL merge derived tables into the outer query?](#66-does-mysql-merge-derived-tables-into-the-outer-query)
- [67: How do you turn a slow IN subquery into a join?](#67-how-do-you-turn-a-slow-in-subquery-into-a-join)
- [68: What are sort_buffer_size and join_buffer_size, and should you raise them?](#68-what-are-sort_buffer_size-and-join_buffer_size-and-should-you-raise-them)
- [69: What is tmp_table_size and max_heap_table_size?](#69-what-is-tmp_table_size-and-max_heap_table_size)
- [70: What is a good way to insert many rows?](#70-what-is-a-good-way-to-insert-many-rows)
- [71: What is INSERT ... ON DUPLICATE KEY UPDATE?](#71-what-is-insert--on-duplicate-key-update)
- [72: Why is REPLACE INTO a bad idea on busy tables?](#72-why-is-replace-into-a-bad-idea-on-busy-tables)
- [73: How do you read the InnoDB lock information?](#73-how-do-you-read-the-innodb-lock-information)
- [74: What is the difference between a gap lock and a next-key lock?](#74-what-is-the-difference-between-a-gap-lock-and-a-next-key-lock)
- [75: How does READ COMMITTED reduce locking compared with REPEATABLE READ?](#75-how-does-read-committed-reduce-locking-compared-with-repeatable-read)
- [76: What does SKIP LOCKED do?](#76-what-does-skip-locked-do)
- [77: What does NOWAIT do?](#77-what-does-nowait-do)
- [78: What is innodb_lock_wait_timeout?](#78-what-is-innodb_lock_wait_timeout)
- [79: What is innodb_deadlock_detect?](#79-what-is-innodb_deadlock_detect)
- [80: How do you find the most recent deadlock?](#80-how-do-you-find-the-most-recent-deadlock)
- [81: How do you keep deadlocks rare in application code?](#81-how-do-you-keep-deadlocks-rare-in-application-code)
- [82: What is innodb_redo_log_capacity?](#82-what-is-innodb_redo_log_capacity)
- [83: Why does the redo log size affect write performance?](#83-why-does-the-redo-log-size-affect-write-performance)
- [84: What is innodb_flush_method?](#84-what-is-innodb_flush_method)
- [85: What are buffer pool instances?](#85-what-are-buffer-pool-instances)
- [86: What is the buffer pool dump and load feature?](#86-what-is-the-buffer-pool-dump-and-load-feature)
- [87: How do you index a JSON field?](#87-how-do-you-index-a-json-field)
- [88: What is a multi-valued index?](#88-what-is-a-multi-valued-index)
- [89: How does FULLTEXT search differ from LIKE?](#89-how-does-fulltext-search-differ-from-like)
- [90: How long should a prefix index be on a long VARCHAR column?](#90-how-long-should-a-prefix-index-be-on-a-long-varchar-column)
- [91: Why should transactions be short?](#91-why-should-transactions-be-short)
- [92: Why can a read-only query open a transaction and hold back the purge?](#92-why-can-a-read-only-query-open-a-transaction-and-hold-back-the-purge)
- [93: How do you check for idle open transactions?](#93-how-do-you-check-for-idle-open-transactions)
- [94: What is the auto-increment lock mode?](#94-what-is-the-auto-increment-lock-mode)
- [95: How do you choose a connection pool size?](#95-how-do-you-choose-a-connection-pool-size)
- [96: What is wrong with calling pool.query in a loop?](#96-what-is-wrong-with-calling-poolquery-in-a-loop)
- [97: How do you read the slow query log with a tool?](#97-how-do-you-read-the-slow-query-log-with-a-tool)
- [98: What is the difference between a slow query log and the Performance Schema?](#98-what-is-the-difference-between-a-slow-query-log-and-the-performance-schema)
- [99: What is the difference between a covering index and an index used for sorting?](#99-what-is-the-difference-between-a-covering-index-and-an-index-used-for-sorting)
- [100: How do you tell whether a new index helped?](#100-how-do-you-tell-whether-a-new-index-helped)

### Advanced Questions (101-150)

- [101: How does redo logging work in InnoDB?](#101-how-does-redo-logging-work-in-innodb)
- [102: What is a checkpoint and how does it relate to the redo log?](#102-what-is-a-checkpoint-and-how-does-it-relate-to-the-redo-log)
- [103: What is the undo log and what does purge do?](#103-what-is-the-undo-log-and-what-does-purge-do)
- [104: How does MVCC give consistent reads in InnoDB?](#104-how-does-mvcc-give-consistent-reads-in-innodb)
- [105: What is the change buffer?](#105-what-is-the-change-buffer)
- [106: What is the adaptive hash index?](#106-what-is-the-adaptive-hash-index)
- [107: What is the doublewrite buffer?](#107-what-is-the-doublewrite-buffer)
- [108: How do page splits affect write performance and fragmentation?](#108-how-do-page-splits-affect-write-performance-and-fragmentation)
- [109: How do you see the size and free space of tables?](#109-how-do-you-see-the-size-and-free-space-of-tables)
- [110: How does the optimizer cost model work?](#110-how-does-the-optimizer-cost-model-work)
- [111: What are the limits of the optimizer's row estimates?](#111-what-are-the-limits-of-the-optimizers-row-estimates)
- [112: How do you design an online schema change for a large table?](#112-how-do-you-design-an-online-schema-change-for-a-large-table)
- [113: What does ALGORITHM=INSTANT actually do for a column add?](#113-what-does-algorithminstant-actually-do-for-a-column-add)
- [114: How do gh-ost and pt-online-schema-change work?](#114-how-do-gh-ost-and-pt-online-schema-change-work)
- [115: Why does a replica fall behind the source?](#115-why-does-a-replica-fall-behind-the-source)
- [116: How do parallel replicas work in MySQL 8.4?](#116-how-do-parallel-replicas-work-in-mysql-84)
- [117: What does GTID-based replication give you?](#117-what-does-gtid-based-replication-give-you)
- [118: What is semi-synchronous replication?](#118-what-is-semi-synchronous-replication)
- [119: What is Group Replication and how does flow control work?](#119-what-is-group-replication-and-how-does-flow-control-work)
- [120: How should an application handle replica lag when reading?](#120-how-should-an-application-handle-replica-lag-when-reading)
- [121: What is the clone plugin used for?](#121-what-is-the-clone-plugin-used-for)
- [122: How do you partition a table and when does it help?](#122-how-do-you-partition-a-table-and-when-does-it-help)
- [123: What rules apply to unique keys on partitioned tables?](#123-what-rules-apply-to-unique-keys-on-partitioned-tables)
- [124: What is partition pruning and how can you check it?](#124-what-is-partition-pruning-and-how-can-you-check-it)
- [125: How do you drop old data efficiently with partitions?](#125-how-do-you-drop-old-data-efficiently-with-partitions)
- [126: How should you design a query for a sharded or multi-tenant table?](#126-how-should-you-design-a-query-for-a-sharded-or-multi-tenant-table)
- [127: What is a resource group?](#127-what-is-a-resource-group)
- [128: How does the temporary table engine affect large sorts and grouping?](#128-how-does-the-temporary-table-engine-affect-large-sorts-and-grouping)
- [129: How does the filesort algorithm pick the sort method?](#129-how-does-the-filesort-algorithm-pick-the-sort-method)
- [130: What is the Performance Schema overhead and how do you control it?](#130-what-is-the-performance-schema-overhead-and-how-do-you-control-it)
- [131: How do you analyze a lock problem during an incident?](#131-how-do-you-analyze-a-lock-problem-during-an-incident)
- [132: What is the difference between a hot row and a hot index page?](#132-what-is-the-difference-between-a-hot-row-and-a-hot-index-page)
- [133: What is the difference between a lock and a latch in InnoDB?](#133-what-is-the-difference-between-a-lock-and-a-latch-in-innodb)
- [134: How do you tune innodb_io_capacity and the flushing settings?](#134-how-do-you-tune-innodb_io_capacity-and-the-flushing-settings)
- [135: How do you measure a server's read and write workload before tuning it?](#135-how-do-you-measure-a-servers-read-and-write-workload-before-tuning-it)
- [136: What is the difference between a logical backup and a physical backup?](#136-what-is-the-difference-between-a-logical-backup-and-a-physical-backup)
- [137: How do you do point-in-time recovery?](#137-how-do-you-do-point-in-time-recovery)
- [138: What changed when upgrading from MySQL 8.0 to 8.4?](#138-what-changed-when-upgrading-from-mysql-80-to-84)
- [139: Why is the mysql_native_password plugin a concern for performance and security?](#139-why-is-the-mysql_native_password-plugin-a-concern-for-performance-and-security)
- [140: Why does connection setup matter for latency and how do you reduce it?](#140-why-does-connection-setup-matter-for-latency-and-how-do-you-reduce-it)
- [141: How do you analyze a plan regression after a MySQL upgrade or statistics change?](#141-how-do-you-analyze-a-plan-regression-after-a-mysql-upgrade-or-statistics-change)
- [142: What is the role of the Performance Schema in index design?](#142-what-is-the-role-of-the-performance-schema-in-index-design)
- [143: What is the difference between a clustered index scan and a secondary index scan in cost?](#143-what-is-the-difference-between-a-clustered-index-scan-and-a-secondary-index-scan-in-cost)
- [144: What are the main settings for the binary log's durability and performance?](#144-what-are-the-main-settings-for-the-binary-logs-durability-and-performance)
- [145: How do you plan the buffer pool and memory budget for a dedicated server?](#145-how-do-you-plan-the-buffer-pool-and-memory-budget-for-a-dedicated-server)
- [146: What are the trade-offs of using a read replica to scale reads?](#146-what-are-the-trade-offs-of-using-a-read-replica-to-scale-reads)
- [147: How do you design for schema changes on a table with billions of rows?](#147-how-do-you-design-for-schema-changes-on-a-table-with-billions-of-rows)
- [148: How do you choose between MySQL features such as InnoDB Cluster, ProxySQL and MySQL Router?](#148-how-do-you-choose-between-mysql-features-such-as-innodb-cluster-proxysql-and-mysql-router)
- [149: What MySQL features were removed that older tuning guides still mention?](#149-what-mysql-features-were-removed-that-older-tuning-guides-still-mention)
- [150: How would you approach a slow MySQL system in an interview scenario?](#150-how-would-you-approach-a-slow-mysql-system-in-an-interview-scenario)

---

# Easy Questions (1-50)

## 1: What is InnoDB and why does it matter for performance?

InnoDB is the default storage engine in MySQL. It supports transactions, row-level locking, crash recovery and foreign keys. Most of the performance work in MySQL is really InnoDB work: buffer pool sizing, index layout, redo logging and lock behavior. MyISAM still exists, but new tables should use InnoDB unless there is a very specific reason not to.

## 2: What is the InnoDB buffer pool?

The buffer pool is the memory area where InnoDB caches table data and index pages. A query that finds its pages in the buffer pool avoids disk reads. It is usually the single most important memory setting on a dedicated database server, and it is controlled by `innodb_buffer_pool_size`.

## 3: How do you check the current buffer pool size and hit rate?

Read the variable with `SELECT @@innodb_buffer_pool_size;`. For the hit rate, compare the counters `Innodb_buffer_pool_read_requests` (logical reads) and `Innodb_buffer_pool_reads` (reads that went to disk) in `SHOW GLOBAL STATUS`. A hit rate far below 99 percent on a steady workload usually means the buffer pool is too small for the working set.

```sql
SHOW GLOBAL STATUS WHERE Variable_name IN (
  'Innodb_buffer_pool_read_requests',
  'Innodb_buffer_pool_reads'
);
```

## 4: What is a clustered index in InnoDB?

In InnoDB, the table data itself is stored inside the primary key index. This is called the clustered index. Rows are kept in primary key order on disk. A lookup by primary key walks the clustered index directly and reads the full row in one step.

## 5: Why does the choice of primary key matter for InnoDB?

Every secondary index stores the primary key value for each row, so a wide primary key makes every secondary index bigger. Random primary keys, such as UUIDv4 values, insert rows at random places in the clustered index. That causes page splits and a lot of wasted buffer pool space. A small, ever-increasing key such as `BIGINT UNSIGNED AUTO_INCREMENT` keeps inserts sequential and indexes compact. Time-ordered UUID variants (UUIDv7) are a reasonable alternative when you need globally unique IDs.

## 6: How do secondary indexes work in InnoDB?

A secondary index stores the indexed columns plus the primary key of each row. When a query uses a secondary index and needs other columns, InnoDB goes back to the clustered index to fetch the rest of the row. This second step is called a bookmark lookup or a table lookup, and a query that does many of them can be much slower than one that avoids them.

## 7: What is a covering index?

A covering index contains every column that a query reads, so MySQL can answer the query from the index alone without touching the clustered index. EXPLAIN shows `Using index` in the Extra column when this happens. Covering indexes are a common way to speed up read-heavy list queries.

```sql
CREATE INDEX idx_orders_user_status_total
  ON orders (user_id, status, total);

-- Can be served from the index alone
SELECT status, total FROM orders WHERE user_id = 42;
```

## 8: How do you create a composite index in MySQL?

List the columns in the order that matches your most common filters and sorts. Equality columns usually go first, and a range or sort column goes last.

```sql
CREATE INDEX idx_events_tenant_created
  ON events (tenant_id, created_at);
```

## 9: What is the leftmost prefix rule?

A composite index on `(a, b, c)` can serve lookups on `a`, on `a and b`, or on `a and b and c`. It cannot efficiently serve a lookup on `b` alone or on `c` alone. The optimizer can still use a skip scan in some cases in MySQL 8.0 and later, but you should not rely on it for queries that are important.

## 10: What does EXPLAIN show?

EXPLAIN shows the plan the optimizer chose for a statement without running it. For each table it lists the access type, the index used (`key`), the estimated rows (`rows`) and extra work such as filesorts or temporary tables (`Extra`). It is the first tool to open when a query is slow.

```sql
EXPLAIN SELECT id, email FROM users WHERE email = 'a@example.com';
```

## 11: What do the common values of the type column in EXPLAIN mean?

From best to worst, the common values are `const` and `system` (at most one row), `eq_ref` (one row per join from a unique key), `ref` (an index lookup that can match several rows), `range` (an index range scan), `index` (a full index scan) and `ALL` (a full table scan). Seeing `ALL` on a large table is a sign that an index is missing or cannot be used.

## 12: What does Using filesort mean in EXPLAIN?

It means MySQL must sort rows in memory or on disk because no index returns them in the requested order. Filesort is not always a problem, but on a large result set with a `LIMIT` it can be expensive. An index that matches the `ORDER BY` columns often removes it.

## 13: What does Using temporary mean in EXPLAIN?

It means MySQL builds an internal temporary table, usually for `GROUP BY`, `DISTINCT` or `UNION` on columns that no index covers. Temporary tables that spill from memory to disk can be slow. Add an index on the grouped columns, or reduce the rows that reach the grouping step.

## 14: What is the difference between EXPLAIN and EXPLAIN ANALYZE?

`EXPLAIN` gives estimates only. `EXPLAIN ANALYZE`, added in MySQL 8.0.18, actually runs the statement and reports the real time, the real row count and the loop count for each iterator in the plan. Because it executes the query, use it on a read query or inside a transaction you roll back. Be careful with `UPDATE` and `DELETE` statements.

```sql
EXPLAIN ANALYZE
SELECT u.id, COUNT(o.id)
FROM users u
JOIN orders o ON o.user_id = u.id
WHERE u.created_at > '2026-01-01'
GROUP BY u.id;
```

## 15: How do you turn on the slow query log?

Set `slow_query_log` to `ON` and choose a file with `slow_query_log_file`. You can do it at runtime with `SET GLOBAL`, or make it permanent in the configuration file. The log records each statement that takes longer than `long_query_time` seconds.

```sql
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 0.5;
SET GLOBAL log_queries_not_using_indexes = 'ON';
```

## 16: What is long_query_time?

`long_query_time` is the threshold in seconds that decides whether a statement goes into the slow query log. It accepts fractions, so `0.5` means half a second. The default is 10 seconds, which is too high for most web apps, so many teams lower it to around 0.5 to 1 second.

## 17: What happened to the query cache in MySQL?

The query cache stored result sets of SELECT statements in memory. It was removed in MySQL 8.0. It used a single global mutex, so it became a bottleneck on busy servers, and any write to a table invalidated every cached result for that table. If you see `query_cache_size` in an old config file, remove it. Use the application cache (for example Redis), or the buffer pool, instead.

## 18: What is the default transaction isolation level in MySQL?

InnoDB defaults to `REPEATABLE READ`. Reads inside a transaction see a consistent snapshot taken at the first read, and InnoDB uses gap and next-key locks to prevent phantom rows for locking reads and writes. You can read the current value with `SELECT @@transaction_isolation;`. The older variable `tx_isolation` was removed in MySQL 8.0.

## 19: What is the difference between DATETIME and TIMESTAMP?

`DATETIME` stores the value as written, with no time zone conversion, and covers the years 1000 to 9999. `TIMESTAMP` stores the value as UTC and converts it to the session time zone when you read it. `TIMESTAMP` stops at 2038-01-19 03:14:07 UTC. For new schemas that span long periods, `DATETIME` is usually the safer choice.

## 20: Why should you use utf8mb4 instead of utf8?

In MySQL, `utf8` is an alias for `utf8mb3`, which stores at most three bytes per character and cannot store emoji or some rare characters. `utf8mb4` supports all of Unicode. Use `utf8mb4` for new databases and tables, because it is the default in MySQL 8.0 and 8.4.

## 21: What is the default character set and collation in MySQL 8.4?

The default character set is `utf8mb4` and the default collation is `utf8mb4_0900_ai_ci`. The `0900` collations are based on the Unicode Collation Algorithm version 9.0 and are accent and case insensitive. Mixing collations in the same join or comparison can stop indexes from being used, so keep them consistent across tables.

## 22: What does SHOW PROCESSLIST show?

It lists the client connections and the statement each one is running, the time it has been in its current state and the state text. Use `SHOW FULL PROCESSLIST` to see the complete statement text. It is the quickest way to find a long-running query or a session stuck waiting on a lock.

## 23: Why should you not use FLOAT or DOUBLE for money?

`FLOAT` and `DOUBLE` are approximate binary types, so sums of decimal values can drift. Use `DECIMAL(p, s)` for money, for example `DECIMAL(12, 2)` for amounts up to ten billion with two decimal places. `DECIMAL` is exact and also indexes well.

## 24: Which integer type should you use for an ID column?

Use `BIGINT UNSIGNED` when the table could grow past about 2 billion rows, and `INT UNSIGNED` for small tables where the ceiling of about 4.2 billion is enough. Smaller integer types save space in every secondary index, which reduces buffer pool use. Choose the smallest type that will not overflow in the lifetime of the table.

## 25: What is AUTO_INCREMENT and why can it have gaps?

`AUTO_INCREMENT` gives each new row the next number in a sequence. InnoDB allocates values before the transaction commits, so a rolled back insert, a failed insert or a batch insert can leave gaps. Gaps are normal and do not hurt performance, but you should not use the sequence to count rows or to tell how many orders were placed.

## 26: What does innodb_flush_log_at_trx_commit control?

It controls how often InnoDB flushes the redo log to disk when a transaction commits. The value `1` (the default) writes and flushes at every commit, which is fully durable. The value `2` writes at each commit but flushes about once per second, so a power loss can lose about a second of commits. The value `0` writes and flushes about once per second, and a MySQL crash can also lose data. Use `1` unless you have measured a reason and accept the risk.

## 27: What is the binary log used for?

The binary log records every change to the data in order. Replicas read it to stay in sync, and point-in-time recovery replays it after you restore a backup. It is separate from the redo log. The redo log is for crash recovery inside InnoDB, and the binary log is for replication and recovery across servers.

## 28: Which binary log format is the default, and why does it matter?

Row-based logging (`binlog_format = ROW`) is the default. It records the changed row values, which makes replication safe for non-deterministic statements such as `NOW()` or `UUID()`. Statement-based logging stores the SQL text and can give different results on a replica. The `MIXED` mode switches between the two, but most teams keep `ROW`.

## 29: Why does a Node.js app need a connection pool?

Opening a MySQL connection takes network round trips and authentication work. A pool keeps a set of connections open and hands them out to requests as needed. With `mysql2`, `createPool` manages this, and a `connectionLimit` that is too high can overload the server, while one that is too low makes requests queue.

```js
const mysql = require("mysql2/promise");

const pool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  connectionLimit: 10,
  waitForConnections: true,
  queueLimit: 0,
});

module.exports = pool;
```

## 30: How do you pass values safely to a query in mysql2?

Use `?` placeholders and pass the values as an array. The driver escapes them, which prevents SQL injection. Never build the SQL string with template literals that contain user input.

```js
const pool = require("./db");

async function findUserByEmail(email) {
  const [rows] = await pool.execute(
    "SELECT id, email, created_at FROM users WHERE email = ?",
    [email],
  );
  return rows[0] ?? null;
}
```

## 31: What is the difference between pool.query and pool.execute in mysql2?

`pool.query` escapes the values in the client and sends plain text to the server. `pool.execute` uses server-side prepared statements, which the driver caches per connection. Prepared statements help when the same statement runs many times. Some placeholder positions, such as `LIMIT ?` in certain versions, behave differently with `execute`, so pass a validated integer or use `query` for those cases.

## 32: What is the difference between a primary key and a unique index?

A table can have one primary key, and it cannot contain NULL values. A table can have many unique indexes, and they can hold NULL values (MySQL allows several NULLs in a unique index). In InnoDB, the primary key is also the clustered index, so its design affects the whole table.

## 33: Does MySQL index foreign key columns automatically?

InnoDB creates an index on the referencing columns when you add a foreign key and no usable index exists. Relying on this is risky, because you may not name or tune the index. Create the index yourself, with the foreign key columns first, so you control its design.

```sql
CREATE TABLE orders (
  id BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  user_id BIGINT UNSIGNED NOT NULL,
  INDEX idx_orders_user_id (user_id),
  CONSTRAINT fk_orders_user FOREIGN KEY (user_id) REFERENCES users (id)
) ENGINE = InnoDB;
```

## 34: How do you list the indexes on a table?

Use `SHOW INDEX FROM table_name`, or query `information_schema.STATISTICS` if you want to filter the results in SQL. The output includes the column order, whether the index is unique and its cardinality estimate. Check the cardinality to see whether an index is selective.

## 35: What does ANALYZE TABLE do?

It refreshes the index statistics that the optimizer uses to estimate row counts. Stale statistics can make the optimizer pick a poor plan after a large import or delete. InnoDB also updates statistics automatically, but you can run `ANALYZE TABLE` after a bulk change.

```sql
ANALYZE TABLE orders;
```

## 36: What does OPTIMIZE TABLE do and when should you run it?

For InnoDB, `OPTIMIZE TABLE` rebuilds the table and its indexes, which reclaims space left by many deletes and updates, and it can reduce fragmentation. It locks the table while it runs for much of the work, and the rebuild uses a lot of disk space. Run it in a maintenance window, and only when you see large free space that will not be reused. It is not a routine task.

## 37: What is a full table scan?

A full table scan reads every row in the table. It is normal for small tables and for queries that need most of the rows. On a large table with a selective filter, it is a sign that a useful index is missing or that the query cannot use one.

## 38: Why does wrapping an indexed column in a function slow the query down?

When you write `WHERE YEAR(created_at) = 2026`, MySQL has to compute the function for each row, so a normal index on `created_at` cannot be used for the range lookup. Rewrite the condition as a range on the raw column.

```sql
-- Slow: the index on created_at cannot be used
SELECT id FROM orders WHERE YEAR(created_at) = 2026;

-- Fast: same result, index range scan
SELECT id FROM orders
WHERE created_at >= '2026-01-01' AND created_at < '2027-01-01';
```

## 39: Why does a LIKE pattern with a leading wildcard not use an index?

An index is sorted from left to right, so MySQL can find the start of a prefix but cannot find rows that end with a given string. `LIKE 'abc%'` can use an index range. `LIKE '%abc'` cannot. For suffix or substring search on large data, use a `FULLTEXT` index or store a reversed copy of the value.

## 40: Why is OFFSET pagination slow on large tables?

`LIMIT 100000, 20` makes MySQL read and discard the first 100,000 rows before it returns the 20 you asked for. The cost grows with the offset. Keyset pagination, which filters on the last value you saw, reads only the rows you need.

```sql
-- Keyset pagination using the primary key
SELECT id, title, created_at
FROM posts
WHERE id > ?
ORDER BY id
LIMIT 20;
```

## 41: What is the main difference between InnoDB and MyISAM?

InnoDB supports transactions, row-level locks, foreign keys and crash recovery. MyISAM has table-level locks, no transactions and no foreign keys. Under concurrent writes, MyISAM can block readers for the whole table. InnoDB is the right default for almost every workload.

## 42: What is a row lock in InnoDB?

A row lock blocks other transactions from changing a specific index record. InnoDB also takes gap locks and next-key locks to protect ranges, depending on the isolation level. Locks are held until the transaction commits or rolls back, so long transactions hold them longer.

## 43: What is autocommit and how does it affect performance?

With `autocommit = 1`, which is the default, every statement is its own transaction, and each commit has to flush the redo log. Running many small statements this way is slow. Group related statements in an explicit `START TRANSACTION` and `COMMIT`, or insert rows in batches.

## 44: What does SELECT ... FOR UPDATE do?

It is a locking read. It takes exclusive locks on the rows it reads (and index gaps under REPEATABLE READ) until the transaction ends. Use it when you read a row, decide something and write it back in the same transaction, such as checking a stock count before a sale.

```sql
START TRANSACTION;
SELECT stock FROM products WHERE id = 7 FOR UPDATE;
UPDATE products SET stock = stock - 1 WHERE id = 7;
COMMIT;
```

## 45: What is a deadlock and how does InnoDB handle it?

A deadlock happens when two transactions each wait for a lock the other holds. InnoDB detects the cycle, picks one transaction as the victim, rolls it back and returns error 1213. The application should retry the transaction. `SHOW ENGINE INNODB STATUS` shows the last deadlock.

## 46: Why is COUNT(*) slow on large InnoDB tables?

InnoDB does not keep an exact row count. It has to scan an index to count rows, and it cannot use a cached number the way MyISAM once did for simple counts. For counts used in pages or dashboards, use a covering index on a small column, or keep a counter table that the application updates.

## 47: What is sql_mode and why does it matter?

`sql_mode` controls how strict MySQL is about invalid data, division by zero, `GROUP BY` rules and other behavior. The default in MySQL 8.0 and 8.4 includes strict mode, so bad values raise errors instead of being silently changed. Keep strict mode on so that bad data does not get into indexed columns without you noticing.

## 48: What is the default max_connections value?

The default is 151 in MySQL 8.0 and 8.4. Each connection uses memory, so raising the limit is not a fix for slow queries. If clients see `Too many connections`, use a connection pool, close idle connections and check for slow queries that keep connections open longer than needed.

## 49: How do you read the current value of a server variable?

Use `SELECT @@variable_name` for one value, or `SHOW VARIABLES LIKE 'pattern'` to search by name. Add `GLOBAL` or `SESSION` to choose the scope. Some variables are dynamic and can be changed at runtime, and others need a restart.

```sql
SELECT @@global.max_connections, @@session.sql_mode;
SHOW VARIABLES LIKE 'innodb_%log%';
```

## 50: What is the Performance Schema?

The Performance Schema is a set of instrumentation tables that record how the server spends its time, such as statement timings, waits, file I/O and locks. It is enabled by default in MySQL 8.0 and 8.4. You query it with normal SELECT statements, for example `performance_schema.events_statements_summary_by_digest` to find the most expensive query shapes.

# Moderate Questions (51-100)

## 51: How do you find the most expensive query shapes with the Performance Schema?

Query `performance_schema.events_statements_summary_by_digest`. Each row groups statements that differ only in their literal values, and the table keeps counts, total time, rows examined and rows sent. Sorting by `SUM_TIMER_WAIT` shows where the server spends its time.

```sql
SELECT DIGEST_TEXT,
       COUNT_STAR,
       ROUND(SUM_TIMER_WAIT / 1e12, 2) AS total_seconds,
       SUM_ROWS_EXAMINED,
       SUM_ROWS_SENT
FROM performance_schema.events_statements_summary_by_digest
ORDER BY SUM_TIMER_WAIT DESC
LIMIT 10;
```

## 52: What is the sys schema and how is it different from the Performance Schema?

The sys schema is a set of views and procedures that sits on top of the Performance Schema and `information_schema`. The raw Performance Schema tables are detailed and hard to read, while sys views such as `sys.statement_analysis` and `sys.statements_with_full_table_scans` give answers in one query. It is installed by default in MySQL 8.0 and 8.4.

## 53: How do you find queries that scan whole tables?

Use `sys.statements_with_full_table_scans`, which lists normalized statements that did a full table scan, with the counts and the rows they examined. The same information is available from the Performance Schema digest table, and the slow query log can record statements that do not use indexes when you set `log_queries_not_using_indexes`.

## 54: How do you find unused and redundant indexes?

The sys views `sys.schema_unused_indexes` and `sys.schema_redundant_indexes` show indexes that have not been read since the server started and indexes whose columns are a prefix of another index. Each index costs write time and buffer pool memory, so removing unused ones helps. Check the usage over a full business cycle before dropping anything, because the counters reset on restart.

## 55: What is an invisible index and why is it useful?

An invisible index is maintained on every write but ignored by the optimizer. It was added in MySQL 8.0. Use it to test whether dropping an index would hurt queries. Make the index invisible, watch the workload, and drop it only if nothing gets slower. If it is needed, make it visible again without rebuilding it.

```sql
ALTER TABLE orders ALTER INDEX idx_orders_status INVISIBLE;
-- Check the workload, then:
ALTER TABLE orders DROP INDEX idx_orders_status;
-- Or bring it back:
-- ALTER TABLE orders ALTER INDEX idx_orders_status VISIBLE;
```

## 56: What are descending indexes?

MySQL 8.0 supports indexes stored in descending order for a column. Without them, a query that sorts a mix of ascending and descending columns, such as `ORDER BY a ASC, b DESC`, has to filesort. A composite index declared as `(a ASC, b DESC)` lets MySQL read the rows in the requested order.

```sql
CREATE INDEX idx_feed_user_score
  ON feed_items (user_id ASC, score DESC);
```

## 57: What is a functional key part index?

It is an index on an expression instead of a plain column, available since MySQL 8.0.13. It helps when the query filters on a computed value and you cannot change the query. Expressions must be deterministic.

```sql
CREATE INDEX idx_users_lower_email
  ON users ((LOWER(email)));

SELECT id FROM users WHERE LOWER(email) = 'a@example.com';
```

## 58: What are histograms and when do you create them?

A histogram stores the value distribution of a column that has no index, so the optimizer can estimate row counts for filters on it. It is created with `ANALYZE TABLE ... UPDATE HISTOGRAM`. Histograms help when a column is skewed, for example when 90 percent of orders have the same status. They do not replace indexes for lookups.

```sql
ANALYZE TABLE orders UPDATE HISTOGRAM ON status WITH 64 BUCKETS;
```

## 59: What is index merge and why can it be a problem?

Index merge lets the optimizer use several single-column indexes for one query and combine the results with union, intersection or sort-union. It can be faster than a full scan, but it is often slower than one good composite index. If EXPLAIN shows `index_merge`, consider adding a composite index for the query.

## 60: What is index condition pushdown?

Index condition pushdown (ICP) lets InnoDB check extra WHERE conditions against the index entry before it reads the full row from the clustered index. It is on by default and appears as `Using index condition` in EXPLAIN. It reduces the number of row reads when the index covers part of the filter.

## 61: What is multi-range read?

Multi-range read (MRR) sorts the primary keys that come from a secondary index before it reads the clustered index. The reads then happen in key order, which turns random I/O into more sequential I/O. EXPLAIN shows `Using MRR` in the Extra column when it is used.

## 62: What is the difference between EXPLAIN FORMAT=TREE and EXPLAIN FORMAT=JSON?

`FORMAT=TREE`, available since MySQL 8.0.16, prints the plan as a nested tree of iterators, so you can see the join order and the operations clearly. `FORMAT=JSON` includes more detail, such as the cost estimates and whether a condition was attached to an index. Use TREE to read a plan quickly and JSON when you need the cost numbers.

```sql
EXPLAIN FORMAT=TREE
SELECT o.id FROM orders o JOIN users u ON u.id = o.user_id
WHERE u.email = 'a@example.com';
```

## 63: What is a hash join?

MySQL 8.0.18 added hash joins. When a join has no index on the join column, MySQL builds an in-memory hash table from the smaller input and probes it with the other side. Before this, such joins used a block nested loop, which was much slower. Hash joins are used for equi-joins only, and they can spill to disk when `join_buffer_size` is too small. EXPLAIN ANALYZE shows `Hash join` in the plan.

## 64: How does the optimizer decide the join order?

The optimizer estimates the cost of many join orders using row estimates from index statistics and histograms, and it picks the cheapest. Bad estimates lead to bad join orders. Use `ANALYZE TABLE` to refresh statistics, and use `STRAIGHT_JOIN` or optimizer hints only after you have checked the plan.

## 65: What are optimizer hints?

Optimizer hints are comments placed after a statement keyword, such as `/*+ NO_INDEX(...) */` or `/*+ JOIN_ORDER(...) */`. They are a more precise tool than the older `USE INDEX` and `FORCE INDEX`, which are still supported. Hints fix a plan for one query, so they can go wrong when data changes. Prefer fixing the indexes or statistics first.

```sql
SELECT /*+ INDEX(orders idx_orders_user_id) */ id
FROM orders
WHERE user_id = 42;
```

## 66: Does MySQL merge derived tables into the outer query?

Yes, in many cases. The optimizer can merge a derived table or view into the outer query, which lets it use indexes on the base tables. When merging is not possible, for example with some aggregates or `DISTINCT`, MySQL materializes the derived table into a temporary table. Check EXPLAIN to see whether a `<derived>` row appears.

## 67: How do you turn a slow IN subquery into a join?

In older versions, a correlated subquery could run once per outer row. MySQL 8.0 has semi-join optimizations that handle most `IN` and `EXISTS` subqueries well. If a query is still slow, rewrite it as a join with `DISTINCT` or with a `GROUP BY`, and compare the EXPLAIN output and the timing.

## 68: What are sort_buffer_size and join_buffer_size, and should you raise them?

Both are per session. `sort_buffer_size` is used for filesorts, and `join_buffer_size` is used for joins that do not use an index. Raising them globally is a common mistake, because each connection can allocate them at the same time. Change them for a single session that runs a heavy report, and measure the effect.

## 69: What is tmp_table_size and max_heap_table_size?

They limit the size of in-memory temporary tables. MySQL uses the smaller of the two values for the in-memory limit. If a temporary table grows past the limit, it moves to disk. In MySQL 8.0 and 8.4, the TempTable storage engine handles most internal temporary tables, and `temptable_max_ram` limits its memory use.

## 70: What is a good way to insert many rows?

Use multi-row `INSERT` statements or `LOAD DATA INFILE` instead of one statement per row. Wrap the batch in one transaction so there is one commit. Insert in primary key order when you can, and disable secondary index work only when you rebuild the table from scratch.

```js
const pool = require("./db");

async function insertEvents(events) {
  const conn = await pool.getConnection();
  try {
    await conn.beginTransaction();
    await conn.query(
      "INSERT INTO events (tenant_id, kind, created_at) VALUES ?",
      [events.map((e) => [e.tenantId, e.kind, e.createdAt])],
    );
    await conn.commit();
  } catch (err) {
    await conn.rollback();
    throw err;
  } finally {
    conn.release();
  }
}
```

## 71: What is INSERT ... ON DUPLICATE KEY UPDATE?

It inserts a row, or if a unique key conflicts, it updates the existing row instead. It runs in one statement, so it is faster and safer than a select followed by an insert. Be careful with `AUTO_INCREMENT` gaps, since a failed insert still uses a value.

```sql
INSERT INTO page_views (page_id, day, views)
VALUES (?, ?, 1)
ON DUPLICATE KEY UPDATE views = views + 1;
```

## 72: Why is REPLACE INTO a bad idea on busy tables?

`REPLACE` deletes the existing row and inserts a new one. This fires delete triggers, changes the auto-increment value of the row, and can break foreign keys with `ON DELETE` rules. `INSERT ... ON DUPLICATE KEY UPDATE` is almost always the better choice.

## 73: How do you read the InnoDB lock information?

In MySQL 8.0 and 8.4, query `performance_schema.data_locks` to see the locks that transactions hold or wait for, and `performance_schema.data_lock_waits` to see who blocks whom. The sys view `sys.innodb_lock_waits` joins these with the waiting and blocking queries, which makes it the quickest way to find a lock chain during an incident.

```sql
SELECT waiting_query, blocking_query, wait_age
FROM sys.innodb_lock_waits;
```

## 74: What is the difference between a gap lock and a next-key lock?

A gap lock blocks inserts into a gap between index values. A next-key lock is a record lock plus the gap before it. Under REPEATABLE READ, InnoDB uses next-key locks for searches and scans, which prevents phantom rows but can block more inserts than you expect. READ COMMITTED uses record locks for most statements and takes fewer gap locks.

## 75: How does READ COMMITTED reduce locking compared with REPEATABLE READ?

Under READ COMMITTED, InnoDB releases gap locks for most statements, so concurrent inserts into a range are less likely to wait. Each statement sees the latest committed data, so a repeated read in one transaction can return different rows. Many high-write applications choose READ COMMITTED for this reason, provided they can handle the non-repeatable reads.

## 76: What does SKIP LOCKED do?

`SKIP LOCKED` makes a locking read skip rows that another transaction has already locked, instead of waiting. It is the standard way to build a job queue in MySQL, where many workers each claim a different batch of pending rows. It was added in MySQL 8.0.1, together with `NOWAIT`.

```sql
START TRANSACTION;
SELECT id, payload
FROM jobs
WHERE status = 'pending'
ORDER BY id
LIMIT 10
FOR UPDATE SKIP LOCKED;
-- mark the claimed rows as running, then COMMIT
```

## 77: What does NOWAIT do?

`NOWAIT` makes a locking read fail immediately with an error if a row is locked, instead of waiting for it. Use it when the caller prefers a fast failure to a queued request, for example in a user-facing API that should return a conflict message right away.

## 78: What is innodb_lock_wait_timeout?

It is the number of seconds a transaction waits for a row lock before it gives up with error 1205. The default is 50 seconds. A long default can hold up request threads, so lower it for user-facing paths, and keep transactions short so that waits stay rare.

## 79: What is innodb_deadlock_detect?

It is a variable that turns on automatic deadlock detection. When it is on, InnoDB finds cycles in the lock graph as soon as a waiting transaction would close one. On servers with very high concurrency on one hot row, the detection itself can use a lot of CPU, and turning it off makes the lock timeout handle deadlocks instead. Turn it off only after you have measured the problem.

## 80: How do you find the most recent deadlock?

Run `SHOW ENGINE INNODB STATUS` and read the `LATEST DETECTED DEADLOCK` section. It lists both transactions, the statements they ran, and the locks each one held and waited for. To record every deadlock, set `innodb_print_all_deadlocks` to `ON` and read the error log.

## 81: How do you keep deadlocks rare in application code?

Access rows in the same order in every transaction, keep transactions short, and create indexes so that UPDATE and DELETE statements lock only the rows they need. A statement without a useful index can lock many rows and gaps. Retry the whole transaction when MySQL returns error 1213.

```js
async function withDeadlockRetry(pool, work, attempts = 3) {
  for (let i = 1; i <= attempts; i++) {
    const conn = await pool.getConnection();
    try {
      await conn.beginTransaction();
      const result = await work(conn);
      await conn.commit();
      return result;
    } catch (err) {
      await conn.rollback();
      if (err.code !== "ER_LOCK_DEADLOCK" || i === attempts) throw err;
    } finally {
      conn.release();
    }
  }
}
```

## 82: What is innodb_redo_log_capacity?

It sets the total disk space that the redo log can use, and it replaced the older `innodb_log_file_size` and `innodb_log_files_in_group` settings in MySQL 8.0.30. A larger capacity lets InnoDB flush dirty pages less often and smooth out write spikes. It cannot be made smaller than the workload needs, and changing it at runtime is supported in recent versions.

## 83: Why does the redo log size affect write performance?

Each committed change is written to the redo log first. When the log fills up, InnoDB must flush dirty pages from the buffer pool to free space, and writes slow down while this happens. A redo log that is too small causes frequent checkpoint pressure, which shows up as write stalls. Size it so a few tens of minutes of peak writes fit.

## 84: What is innodb_flush_method?

It controls how InnoDB opens and flushes data files. On Linux, `O_DIRECT` bypasses the operating system page cache so the data is not cached twice. Without it, memory can be wasted on double caching. Choose the value your storage and hosting provider recommends, and test it because the right value depends on the disk.

## 85: What are buffer pool instances?

The buffer pool can be split into several instances (`innodb_buffer_pool_instances`), each with its own mutex. On a large buffer pool with many threads, more instances reduce contention. Each instance must be at least about 1 GB when the pool is large, so do not split a small pool. The value is set at startup.

## 86: What is the buffer pool dump and load feature?

When `innodb_buffer_pool_dump_at_shutdown` and `innodb_buffer_pool_load_at_startup` are on, InnoDB saves the list of cached page IDs at shutdown and reloads them at startup. This shortens the warm-up time after a restart, so the server does not run cold for a long time. It stores only page identifiers, not the data itself.

## 87: How do you index a JSON field?

Create a generated column that extracts the value, then index the generated column. MySQL can also index an expression on the JSON value with a functional index. Index JSON only for values you query often, because the extraction must produce a typed value.

```sql
ALTER TABLE users
  ADD COLUMN plan VARCHAR(20)
    GENERATED ALWAYS AS (profile->>'$.plan') STORED,
  ADD INDEX idx_users_plan (plan);
```

## 88: What is a multi-valued index?

A multi-valued index, added in MySQL 8.0.17, indexes each element of a JSON array, so queries such as `MEMBER OF`, `JSON_CONTAINS` or `JSON_OVERLAPS` can use it. It is useful for tags or permission lists stored as JSON. It is only for arrays and is declared with `CAST(... AS ... ARRAY)`.

```sql
ALTER TABLE articles
  ADD INDEX idx_articles_tags ((CAST(tags->'$' AS CHAR(50) ARRAY)));

SELECT id FROM articles WHERE 'mysql' MEMBER OF (tags->'$');
```

## 89: How does FULLTEXT search differ from LIKE?

A `FULLTEXT` index on InnoDB tokenizes text into words and answers `MATCH ... AGAINST` queries with relevance scoring. It is much faster than `LIKE '%word%'`, which cannot use an index. It is good for search boxes, but it does not do the same thing as a substring match, and very short or stop words are ignored by default.

```sql
ALTER TABLE articles ADD FULLTEXT INDEX ft_articles_body (body);

SELECT id, title
FROM articles
WHERE MATCH (title, body) AGAINST ('replication lag' IN NATURAL LANGUAGE MODE);
```

## 90: How long should a prefix index be on a long VARCHAR column?

A prefix index stores only the first N characters of a column, such as `KEY (url(64))`. It saves space, but it cannot be used as a covering index and cannot enforce uniqueness on the full value. Pick the shortest prefix that still gives high cardinality, which you can check with a query that compares `COUNT(DISTINCT LEFT(col, N))` with the full count.

## 91: Why should transactions be short?

A transaction holds its locks until it commits, and it keeps old row versions alive for its read view. Long transactions block other writers, increase the undo log history and slow down purge. Do network calls and slow work outside the transaction, and commit as soon as the required writes are done.

## 92: Why can a read-only query open a transaction and hold back the purge?

Under REPEATABLE READ, a consistent read keeps a read view that refers to old row versions. Purge cannot remove those versions while the view is open. An idle transaction left open by a bug or an unclosed connection can therefore grow the history list and the undo tablespace for hours.

## 93: How do you check for idle open transactions?

Query `information_schema.INNODB_TRX`, which lists each active transaction with its start time and row counts. Look for transactions older than a few seconds that are in the `RUNNING` or `LOCK WAIT` state. Set `wait_timeout` and `interactive_timeout` so that idle connections are closed.

```sql
SELECT trx_id, trx_started, trx_state, trx_mysql_thread_id
FROM information_schema.INNODB_TRX
ORDER BY trx_started
LIMIT 10;
```

## 94: What is the auto-increment lock mode?

`innodb_autoinc_lock_mode` controls how InnoDB locks the auto-increment counter during inserts. The default, `2` (interleaved), gives the best concurrency and is safe with row-based replication. Older statement-based replication setups needed the more restrictive modes. Keep the default unless you have a specific reason.

## 95: How do you choose a connection pool size?

A good starting point is a small pool, often around 10 connections per application instance, sized to the number of CPU cores on the database server. A larger pool does not help when the server is CPU bound, because the extra connections only queue inside MySQL. Multiply the pool size by the number of app instances to check that you stay under `max_connections`.

## 96: What is wrong with calling pool.query in a loop?

Each call takes a connection from the pool, runs one statement and returns it. A loop of a thousand calls adds a network round trip each time, and under load it can exhaust the pool while the loop waits. Batch the work with a single `IN (...)` list or a multi-row statement, or run the calls in parallel with a bounded concurrency limit.

## 97: How do you read the slow query log with a tool?

Use `mysqldumpslow` for a quick summary, which groups queries by pattern and sorts by total time. For deeper analysis, Percona Toolkit's `pt-query-digest` reads the log and reports the slowest and most frequent patterns with examples. You can also set `log_slow_extra` (MySQL 8.0.14 and later) to add more fields to each entry.

## 98: What is the difference between a slow query log and the Performance Schema?

The slow query log records individual statements that cross a time threshold, with their timings and sample text, and it is easy to ship to a log service. The Performance Schema aggregates all statements into digest groups, so you see the totals and averages for each query shape, including the fast ones. Use the digests to decide what to fix and the slow log to see exact examples.

## 99: What is the difference between a covering index and an index used for sorting?

A covering index includes all columns a query reads, so the query does not touch the table rows. An index used for sorting returns rows in order, so the `ORDER BY` needs no filesort. The best index for a query can be both, but each property matters for different reasons. Check EXPLAIN for `Using index` and the absence of `Using filesort` to confirm each one.

## 100: How do you tell whether a new index helped?

Run `EXPLAIN` and `EXPLAIN ANALYZE` before and after the change on production-like data, and compare the rows examined and the timings. Check the Performance Schema digest totals over a few days to see the effect on the whole workload. Also watch the write latency, because each extra index slows every insert and update.

# Advanced Questions (101-150)

## 101: How does redo logging work in InnoDB?

When a transaction changes a page, InnoDB writes the change to the redo log in memory and flushes that log at commit, according to `innodb_flush_log_at_trx_commit`. The modified data pages stay dirty in the buffer pool and are written later by background flushing. After a crash, InnoDB replays the redo records that were not yet applied to data files. This is the write-ahead logging rule: the log reaches disk before the data page does.

## 102: What is a checkpoint and how does it relate to the redo log?

A checkpoint is the log position up to which all dirty pages have been written to data files. The space in the redo log before the checkpoint can be reused. If the workload writes faster than dirty pages can be flushed, the checkpoint cannot advance, the log fills, and InnoDB throttles new writes. Watch the `Log sequence number` and `Last checkpoint at` lines in `SHOW ENGINE INNODB STATUS` to see the gap.

## 103: What is the undo log and what does purge do?

Undo logs store the previous version of each row changed by a transaction. They support rollback and MVCC consistent reads. The purge thread removes undo records that no active read view needs anymore. The history list length in `SHOW ENGINE INNODB STATUS` shows how much undo is waiting for purge, and a growing number usually points to a long-running transaction.

## 104: How does MVCC give consistent reads in InnoDB?

Each row has a transaction ID for the last change and a pointer to the older version in the undo log. A consistent read builds a read view, which lists the transactions active when the view was created. It walks the version chain until it finds a version that was committed before the view. This means readers do not block writers, and writers do not block readers, except for locking reads.

## 105: What is the change buffer?

The change buffer caches changes to secondary index pages that are not in the buffer pool. InnoDB records the insert, update or delete and merges it into the page later, when the page is read or during background work. This avoids random reads on inserts into large secondary indexes. Its size is controlled by `innodb_change_buffer_max_size`, and it helps most for write-heavy workloads with many secondary indexes.

## 106: What is the adaptive hash index?

The adaptive hash index is an in-memory hash built by InnoDB on top of the B-tree pages that a workload uses repeatedly. It speeds up equality lookups for hot pages. It can cause contention on some workloads, so you can disable it with `innodb_adaptive_hash_index` if profiling shows the mutex as a bottleneck. Measure before you change it.

## 107: What is the doublewrite buffer?

InnoDB writes each changed page to a doublewrite area before writing it to its final place. This protects against partial page writes, where a crash leaves a page half written and the redo log cannot repair it. Since MySQL 8.0.20 the doublewrite data lives in separate files in the data directory, and turning it off can leave half-written pages that crash recovery cannot repair.

## 108: How do page splits affect write performance and fragmentation?

When a row does not fit in its page, InnoDB splits the page in two, which costs I/O and leaves pages partly full. Random insert keys cause many splits across the whole index. Sequential keys fill pages to near capacity and split only at the end. Over time, deletes and random updates leave many half-empty pages, and an `OPTIMIZE TABLE` or a table rebuild can compact them.

## 109: How do you see the size and free space of tables?

Query `information_schema.TABLES` for `DATA_LENGTH`, `INDEX_LENGTH` and `DATA_FREE`. A large `DATA_FREE` on an InnoDB table means space inside the tablespace that can be reused but not returned to the operating system. Note that these numbers are estimates, and `sys.schema_table_statistics` gives a more readable view.

```sql
SELECT table_name,
       ROUND(data_length / 1024 / 1024) AS data_mb,
       ROUND(index_length / 1024 / 1024) AS index_mb,
       ROUND(data_free / 1024 / 1024) AS free_mb
FROM information_schema.TABLES
WHERE table_schema = DATABASE()
ORDER BY data_length + index_length DESC
LIMIT 10;
```

## 110: How does the optimizer cost model work?

The optimizer assigns a cost to each access method and each join order, using server cost constants and engine cost constants. The server cost constants live in `mysql.server_cost` and the engine constants in `mysql.engine_cost`. The estimated number of rows comes from index statistics and histograms. Tuning these constants is rarely needed, and it should follow measurements, not guesses.

## 111: What are the limits of the optimizer's row estimates?

Estimates assume that columns are independent and that values are spread evenly. Correlated columns, such as `country` and `currency`, can make the estimate far too low, and the optimizer then picks a nested loop join that is slow on the real data. Histograms help a single column, but not correlated pairs. Options include rewriting the query, adding a composite index, or a generated column that combines the values.

## 112: How do you design an online schema change for a large table?

First check whether the change is instant or in-place with `ALGORITHM=INSTANT` or `ALGORITHM=INPLACE`, and whether it allows concurrent DML with `LOCK=NONE`. Instant column adds are fast on any table size, and many index adds can run in place without blocking writes. For changes that need a full table copy, use a tool such as `gh-ost` or `pt-online-schema-change` on a copy, and cut over after the copy catches up.

```sql
ALTER TABLE orders
  ADD INDEX idx_orders_status_created (status, created_at),
  ALGORITHM = INPLACE, LOCK = NONE;

ALTER TABLE orders
  ADD COLUMN notes VARCHAR(255) NULL,
  ALGORITHM = INSTANT;
```

## 113: What does ALGORITHM=INSTANT actually do for a column add?

It changes only the data dictionary and does not rewrite any rows. Since MySQL 8.0.12, adding a column at the end of a table is instant. From MySQL 8.0.29, adding a column at any position, and dropping some columns, can also be instant. Existing rows get the default value when they are read. The change is recorded so that the table keeps working with older row formats.

## 114: How do gh-ost and pt-online-schema-change work?

Both create a shadow copy of the table with the new schema, copy rows into it in chunks, and capture changes made to the original during the copy. gh-ost reads changes from the binary log, so it does not add triggers to the table. pt-online-schema-change uses triggers that copy each write. At the end, both swap the tables with a short lock, after the copy is caught up.

## 115: Why does a replica fall behind the source?

Replication is applied by the replica's SQL thread (applier) in order, and a single-threaded applier can be slower than the source, which runs many transactions in parallel. Other causes are long transactions, large single statements, a slower disk on the replica and heavy reads on the replica that compete with the applier. Check `SHOW REPLICA STATUS` for `Seconds_Behind_Source`, and the applier worker status in the Performance Schema.

## 116: How do parallel replicas work in MySQL 8.4?

Parallel replication applies transactions on several worker threads. The `replica_parallel_workers` setting sets the number of workers. With `replica_parallel_type` set to `LOGICAL_CLOCK`, transactions that committed together on the source can run in parallel. The `WRITESET` dependency tracking on the source, set with `binlog_transaction_dependency_tracking`, allows more parallelism because it compares the rows each transaction changes.

## 117: What does GTID-based replication give you?

A global transaction identifier (GTID) names each transaction as `source_uuid:transaction_number`. A replica records which GTIDs it has applied, so it can reconnect to a new source after a failover without you finding a binary log position by hand. Enable it with `gtid_mode = ON` and `enforce_gtid_consistency = ON`, and use `CHANGE REPLICATION SOURCE TO ... SOURCE_AUTO_POSITION = 1`.

## 118: What is semi-synchronous replication?

With semi-synchronous replication, the source waits until at least one replica has received a transaction and written it to its relay log before it returns success to the client. This reduces the risk of losing committed data on failover, at the cost of extra latency per commit. If no replica acknowledges within `rpl_semi_sync_source_timeout`, the source falls back to asynchronous mode.

## 119: What is Group Replication and how does flow control work?

Group Replication is a plugin where a group of servers agrees on each transaction through a Paxos-based protocol before it commits. Members that fall too far behind trigger flow control, which slows the writers so that the slow member can catch up. Set `group_replication_flow_control_mode` and the certification limits to match the workload. It is the basis of InnoDB Cluster.

## 120: How should an application handle replica lag when reading?

Route reads that must see the latest write to the source, or read from a replica only when its lag is acceptable. A common pattern is to track the GTID of the last write for the user's session and wait until the replica has applied it with `WAIT_FOR_EXECUTED_GTID_SET`. Reads that can tolerate a few seconds of staleness, such as feeds or reports, can go to replicas without this step.

```sql
-- On the replica, after the client remembers the write GTID set
SELECT WAIT_FOR_EXECUTED_GTID_SET('3E11FA47-71CA-11E1-9E33-C80AA9429562:23', 1);
```

## 121: What is the clone plugin used for?

The clone plugin copies the data of a running server to another server, including the data files and the needed metadata, without stopping the source. It is much faster than a logical dump for building a new replica or a Group Replication member. Load the plugin on both servers, grant the cloning account the `BACKUP_ADMIN` privilege, and run `CLONE INSTANCE FROM` on the recipient.

## 122: How do you partition a table and when does it help?

Partitioning splits a table into pieces by a partition key, using `RANGE`, `LIST`, `HASH` or `KEY`. It helps when queries filter on the partition key, because MySQL prunes the partitions it does not need, and when old data can be removed by dropping a partition. It does not speed up queries that do not use the key, and it adds overhead to queries that touch every partition.

```sql
CREATE TABLE events (
  id BIGINT UNSIGNED NOT NULL,
  created_at DATETIME NOT NULL,
  payload JSON,
  PRIMARY KEY (id, created_at)
) ENGINE = InnoDB
PARTITION BY RANGE COLUMNS (created_at) (
  PARTITION p2026_01 VALUES LESS THAN ('2026-02-01'),
  PARTITION p2026_02 VALUES LESS THAN ('2026-03-01'),
  PARTITION pmax VALUES LESS THAN (MAXVALUE)
);
```

## 123: What rules apply to unique keys on partitioned tables?

Every unique key, including the primary key, must include all columns used in the partitioning expression. That is why the example above has `created_at` in the primary key. The partitioned table cannot use foreign keys that reference or are referenced by it, so enforce relationships in the application or in the schema design.

## 124: What is partition pruning and how can you check it?

Pruning means the optimizer reads only the partitions that can match the WHERE clause. Run a plain `EXPLAIN`, whose `partitions` column lists the partitions a query will read. A function applied to the partition key, or a condition that the optimizer cannot compare to the partition ranges, blocks pruning.

## 125: How do you drop old data efficiently with partitions?

Dropping a partition removes its data without a long DELETE, which would write a lot of undo and redo. Use `ALTER TABLE ... DROP PARTITION`. For new data, add a partition with `REORGANIZE PARTITION`, which splits the last `pmax` partition. Plan the partitions ahead of time, because a `MAXVALUE` partition can hold rows that block a reorganize until it is split.

## 126: How should you design a query for a sharded or multi-tenant table?

Put the tenant ID as the first column of the primary key or of the main composite index, so every tenant's rows sit together. Every query then filters on the tenant ID, and the index narrows the work. Avoid cross-tenant scans in the hot path, and if you outgrow one server, shard by tenant at the application level.

## 127: What is a resource group?

A resource group assigns a set of threads to a CPU set and a priority. It lets you limit how much CPU a background job, such as a reporting query or an analytics batch, can use compared with the OLTP work. Create one with `CREATE RESOURCE GROUP`, then bind sessions or statements with `SET RESOURCE GROUP` or optimizer hints. It is a CPU control, not a memory or I/O control.

## 128: How does the temporary table engine affect large sorts and grouping?

Internal temporary tables use the TempTable engine in MySQL 8.0 and 8.4. It keeps rows in memory up to `temptable_max_ram`, and beyond that it spills to a disk-based table. A query that sorts or groups millions of rows will spill, so check the `Created_tmp_disk_tables` status counter and reduce the rows early with a better index or a filter.

## 129: How does the filesort algorithm pick the sort method?

MySQL sorts either the sort key and row pointer (for small rows) or the full row data (for rows with many columns). The `max_length_for_sort_data` variable and the row size decide the method. When the sort does not fit in `sort_buffer_size`, it uses merge passes on disk. An index that returns rows in the right order is always cheaper than any filesort.

## 130: What is the Performance Schema overhead and how do you control it?

Instrumentation adds a small CPU cost to every statement and every wait. The default instrumentation set is modest, and it is fine for production in most cases. You can turn off consumers or instruments that you do not use with `UPDATE performance_schema.setup_consumers` and `setup_instruments`. Measure with and without the change before you decide, since the overhead depends on the workload.

## 131: How do you analyze a lock problem during an incident?

Start with `sys.innodb_lock_waits` to find the blocking and waiting statements. Then check `information_schema.INNODB_TRX` for the age of the blocking transaction, and `performance_schema.data_locks` for the locked index records. `SHOW ENGINE INNODB STATUS` shows the last deadlock and the lock wait graph. Kill the blocking connection only after you know what it is doing.

## 132: What is the difference between a hot row and a hot index page?

A hot row is updated by many transactions, such as a global counter, so they queue on its row lock. A hot index page is an index region that many inserts write to, such as a sequential key at the end of the B-tree, so they contend on the page latch. Move hot counters to per-shard rows, batch the updates and avoid reading and updating the same hot row in long transactions.

## 133: What is the difference between a lock and a latch in InnoDB?

A lock protects logical data (rows and gaps) for the length of a transaction, and it is visible in `data_locks`. A latch is a short-lived internal mutex or read-write lock that protects an in-memory structure such as a page, for microseconds. Latch contention shows up in `SHOW ENGINE INNODB STATUS` and in the Performance Schema wait events, and it usually points to buffer pool or hot page problems.

## 134: How do you tune innodb_io_capacity and the flushing settings?

`innodb_io_capacity` tells InnoDB how many I/O operations per second the disk can do for background work, and `innodb_io_capacity_max` sets the upper limit during bursts. Set them near the measured capability of the storage. Too low and dirty pages build up, which slows checkpoints. Too high and background flushing competes with reads. Adaptive flushing is on by default and reacts to the redo log usage.

## 135: How do you measure a server's read and write workload before tuning it?

Sample the status counters over time, such as `Com_select`, `Com_insert`, `Innodb_rows_read`, `Innodb_row_lock_waits` and `Innodb_buffer_pool_reads`. Use `sys.host_summary` and `sys.user_summary` to see load by client, and the Performance Schema digests for the query mix. Tune against the measured bottleneck, for example CPU, disk or lock waits, and not against a default value from a blog post.

## 136: What is the difference between a logical backup and a physical backup?

A logical backup, such as `mysqldump` or MySQL Shell's dump utilities, writes SQL or text files that can be loaded into any compatible server. It is slow to restore for large data. A physical backup copies the data files, for example with MySQL Enterprise Backup or Percona XtraBackup, and restores much faster, but it must match the server version and file layout.

## 137: How do you do point-in-time recovery?

Restore the last full backup, then replay the binary logs from the position or GTID set recorded in the backup up to the time you want. Use `mysqlbinlog` with `--stop-datetime` or `--stop-position` to choose the stop point. Keep binary logs long enough to cover your backup interval, which is controlled by `binlog_expire_logs_seconds` in MySQL 8.0 and 8.4.

## 138: What changed when upgrading from MySQL 8.0 to 8.4?

MySQL 8.4 is an LTS release, and it removed or disabled several features that were deprecated in 8.0. The `mysql_native_password` authentication plugin is disabled by default and must be turned on with a startup option. Replication terms moved from `master` and `slave` to `source` and `replica`. Run the upgrade checker in MySQL Shell (`util.checkForServerUpgrade()`) before you upgrade, and test your queries and clients against 8.4.

## 139: Why is the mysql_native_password plugin a concern for performance and security?

`mysql_native_password` uses an older hash and does not use the stronger password exchange in `caching_sha2_password`, which is the default since MySQL 8.0.4. The authentication cost is small, but the choice matters for security audits. Upgrade old accounts to `caching_sha2_password` and make sure the client libraries support it. The `mysql2` package supports it.

## 140: Why does connection setup matter for latency and how do you reduce it?

Each new connection performs TCP, TLS and authentication work, which can add several milliseconds to every request under load. Reuse connections with a pool, keep the pool alive with idle connection settings in your driver, and use TLS session reuse where it is supported. Also check `Connection_errors_*` counters for failed handshakes that cause retries.

## 141: How do you analyze a plan regression after a MySQL upgrade or statistics change?

Capture the EXPLAIN output and the Performance Schema digest timings before the change. Compare the plans with `EXPLAIN FORMAT=JSON` and check whether the optimizer now picks a different index or join order. Use `ANALYZE TABLE` to rebuild statistics if they are stale, and pin the older plan with an index hint only as a last resort. Keep the query test set in source control so you can reproduce the regression.

## 142: What is the role of the Performance Schema in index design?

The digest tables show which queries read many rows compared with the rows they return, which is the signal for a missing or poor index. `SUM_ROWS_EXAMINED` divided by `SUM_ROWS_SENT` near 1 means good selectivity, and a large ratio means wasted reads. Use these numbers to rank index work by the total saving, not by a single slow query.

## 143: What is the difference between a clustered index scan and a secondary index scan in cost?

A clustered index scan reads the table in primary key order, touching every row's full data. A secondary index scan reads smaller entries, but if it returns many rows, the lookups back to the clustered index can cost more than a clustered scan. The optimizer weighs this with the cost model, so a secondary index that is selective only for a small fraction of rows is the efficient case.

## 144: What are the main settings for the binary log's durability and performance?

`sync_binlog` controls how often the binary log is flushed to disk, and `1` gives the strongest guarantee. `binlog_group_commit_sync_delay` and `binlog_group_commit_sync_no_delay_count` tune how commits are grouped so that one flush serves many transactions. Use grouped commits and keep `sync_binlog = 1` with `innodb_flush_log_at_trx_commit = 1` for durable systems, and measure before you relax either.

## 145: How do you plan the buffer pool and memory budget for a dedicated server?

Give the buffer pool most of the RAM on a dedicated server, often around 70 to 80 percent, and leave room for the operating system, connections, sort and join buffers, and temporary tables. Check the memory use per connection (`sort_buffer_size`, `join_buffer_size`, `read_buffer_size`, thread stacks) multiplied by the connection count. Watch the OS for swapping, because swapping InnoDB pages is far slower than a slightly smaller buffer pool.

## 146: What are the trade-offs of using a read replica to scale reads?

A replica adds read capacity without changing the write path, but it adds replication lag, extra operational work and failover questions. Heavy reads on the replica can slow the applier, and long queries there do not block replication in the same way, but they do hold resources. Route only reads that tolerate lag, and check the lag before sending a user's reads to a replica.

## 147: How do you design for schema changes on a table with billions of rows?

Keep rows narrow, use a stable integer key, and avoid columns that you will need to change often. Use partitioning or archiving to keep the active table small. Plan changes as expand, backfill, then contract: add the new column with an instant change, backfill in small batches with a short transaction each time, switch reads and writes, then drop the old column in a later release.

```js
async function backfillBatch(pool, batchSize = 1000) {
  const [result] = await pool.execute(
    `UPDATE orders
     SET status_code = CASE status
       WHEN 'pending' THEN 1
       WHEN 'paid' THEN 2
       ELSE 0
     END
     WHERE status_code IS NULL
     LIMIT ${Number(batchSize)}`,
  );
  return result.affectedRows;
}
```

## 148: How do you choose between MySQL features such as InnoDB Cluster, ProxySQL and MySQL Router?

InnoDB Cluster combines Group Replication, MySQL Shell and MySQL Router to give automatic failover and a single entry point. MySQL Router routes application connections to the right member, and ProxySQL adds query routing, caching rules and connection multiplexing. Pick the smallest set that meets the availability and routing needs, and test failover and client behavior under load before you rely on it.

## 149: What MySQL features were removed that older tuning guides still mention?

The query cache was removed in MySQL 8.0, so `query_cache_size` and `query_cache_type` are gone. `tx_isolation` was replaced by `transaction_isolation`, and `innodb_log_file_size` was replaced by `innodb_redo_log_capacity` in 8.0.30. The `mysql_native_password` plugin was removed entirely in the 9.x Innovation line. Guides that tell you to set these values will not work on current servers and should be treated as outdated.

## 150: How would you approach a slow MySQL system in an interview scenario?

Start by confirming the problem with the slow query log, the Performance Schema digests and the application latency, so you know whether the cause is one query, a lock problem, a resource limit or a shift in traffic. Check EXPLAIN and EXPLAIN ANALYZE for the top queries, then fix indexes and query shapes before tuning server variables. Verify each change with the same measurements, and record the result, so the team can see what helped and what did not.
