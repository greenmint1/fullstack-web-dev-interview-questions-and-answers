# PostgreSQL Optimization Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions about PostgreSQL performance: 50 easy, 50 moderate and 50 advanced. The answers target PostgreSQL 18, and the application code uses Node.js with the `pg` package. For generic SQL tuning ideas that apply to any database, see the [SQL optimization questions](sql.md).

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What does PostgreSQL performance tuning mean?](#1-what-does-postgresql-performance-tuning-mean)
- [2: Where do you start when a PostgreSQL application is slow?](#2-where-do-you-start-when-a-postgresql-application-is-slow)
- [3: What does EXPLAIN show?](#3-what-does-explain-show)
- [4: What is the difference between EXPLAIN and EXPLAIN ANALYZE?](#4-what-is-the-difference-between-explain-and-explain-analyze)
- [5: What do cost and rows mean in an EXPLAIN plan?](#5-what-do-cost-and-rows-mean-in-an-explain-plan)
- [6: What is a sequential scan?](#6-what-is-a-sequential-scan)
- [7: What is an index scan and a bitmap heap scan?](#7-what-is-an-index-scan-and-a-bitmap-heap-scan)
- [8: What is an index and what does it cost?](#8-what-is-an-index-and-what-does-it-cost)
- [9: How do you create an index on a live table without blocking writes?](#9-how-do-you-create-an-index-on-a-live-table-without-blocking-writes)
- [10: What is a B-tree index?](#10-what-is-a-b-tree-index)
- [11: Why does the order of columns in a composite index matter?](#11-why-does-the-order-of-columns-in-a-composite-index-matter)
- [12: What is a partial index?](#12-what-is-a-partial-index)
- [13: What is a covering index created with INCLUDE?](#13-what-is-a-covering-index-created-with-include)
- [14: What is an index-only scan?](#14-what-is-an-index-only-scan)
- [15: Why do table statistics matter for query plans?](#15-why-do-table-statistics-matter-for-query-plans)
- [16: What does pg_stat_statements do and how do you turn it on?](#16-what-does-pg_stat_statements-do-and-how-do-you-turn-it-on)
- [17: How do you find the most expensive queries with pg_stat_statements?](#17-how-do-you-find-the-most-expensive-queries-with-pg_stat_statements)
- [18: What is VACUUM and why does PostgreSQL need it?](#18-what-is-vacuum-and-why-does-postgresql-need-it)
- [19: What is autovacuum?](#19-what-is-autovacuum)
- [20: What is table bloat?](#20-what-is-table-bloat)
- [21: What is the difference between VACUUM and VACUUM FULL?](#21-what-is-the-difference-between-vacuum-and-vacuum-full)
- [22: What does a sargable condition mean?](#22-what-does-a-sargable-condition-mean)
- [23: Why does LIKE with a leading wildcard not use a normal index?](#23-why-does-like-with-a-leading-wildcard-not-use-a-normal-index)
- [24: How does ORDER BY with LIMIT use an index?](#24-how-does-order-by-with-limit-use-an-index)
- [25: What is the problem with OFFSET pagination?](#25-what-is-the-problem-with-offset-pagination)
- [26: What is a prepared statement and what does it save?](#26-what-is-a-prepared-statement-and-what-does-it-save)
- [27: What is a connection pool and why does it matter?](#27-what-is-a-connection-pool-and-why-does-it-matter)
- [28: How many connections should a pool have?](#28-how-many-connections-should-a-pool-have)
- [29: What is shared_buffers?](#29-what-is-shared_buffers)
- [30: What is work_mem?](#30-what-is-work_mem)
- [31: What is effective_cache_size?](#31-what-is-effective_cache_size)
- [32: What is the WAL and what is max_wal_size?](#32-what-is-the-wal-and-what-is-max_wal_size)
- [33: Why should transactions be kept short?](#33-why-should-transactions-be-kept-short)
- [34: What is the difference between row locks and table locks?](#34-what-is-the-difference-between-row-locks-and-table-locks)
- [35: What does SELECT FOR UPDATE do?](#35-what-does-select-for-update-do)
- [36: What does SKIP LOCKED do?](#36-what-does-skip-locked-do)
- [37: Do foreign key columns need an index?](#37-do-foreign-key-columns-need-an-index)
- [38: How do you check the size of a table and its indexes?](#38-how-do-you-check-the-size-of-a-table-and-its-indexes)
- [39: What is TOAST?](#39-what-is-toast)
- [40: Is a unique constraint the same as a unique index?](#40-is-a-unique-constraint-the-same-as-a-unique-index)
- [41: What does EXPLAIN FORMAT JSON give you?](#41-what-does-explain-format-json-give-you)
- [42: What is COPY and why is it faster for bulk loads?](#42-what-is-copy-and-why-is-it-faster-for-bulk-loads)
- [43: How do you insert many rows efficiently from Node.js?](#43-how-do-you-insert-many-rows-efficiently-from-nodejs)
- [44: What is the difference between a view and a materialized view?](#44-what-is-the-difference-between-a-view-and-a-materialized-view)
- [45: What does REFRESH MATERIALIZED VIEW CONCURRENTLY need?](#45-what-does-refresh-materialized-view-concurrently-need)
- [46: What are parallel query workers?](#46-what-are-parallel-query-workers)
- [47: What is JIT compilation?](#47-what-is-jit-compilation)
- [48: What is the difference between DELETE and TRUNCATE for performance?](#48-what-is-the-difference-between-delete-and-truncate-for-performance)
- [49: What is the difference between an in-memory sort and an external sort?](#49-what-is-the-difference-between-an-in-memory-sort-and-an-external-sort)
- [50: What is random_page_cost and why should you change it?](#50-what-is-random_page_cost-and-why-should-you-change-it)

### Moderate Questions (51-100)

- [51: Why does the gap between estimated rows and actual rows matter?](#51-why-does-the-gap-between-estimated-rows-and-actual-rows-matter)
- [52: How does PostgreSQL choose between nested loop, hash join and merge join?](#52-how-does-postgresql-choose-between-nested-loop-hash-join-and-merge-join)
- [53: What does Rows Removed by Filter mean?](#53-what-does-rows-removed-by-filter-mean)
- [54: Why might PostgreSQL ignore an index that exists?](#54-why-might-postgresql-ignore-an-index-that-exists)
- [55: How can a type mismatch stop an index from being used?](#55-how-can-a-type-mismatch-stop-an-index-from-being-used)
- [56: What is an expression index and when do you use it?](#56-what-is-an-expression-index-and-when-do-you-use-it)
- [57: How do GIN indexes work and what are they used for?](#57-how-do-gin-indexes-work-and-what-are-they-used-for)
- [58: What is the difference between jsonb_ops and jsonb_path_ops?](#58-what-is-the-difference-between-jsonb_ops-and-jsonb_path_ops)
- [59: How does pg_trgm help with ILIKE searches?](#59-how-does-pg_trgm-help-with-ilike-searches)
- [60: When should you use a GiST index?](#60-when-should-you-use-a-gist-index)
- [61: What is a BRIN index and when does it help?](#61-what-is-a-brin-index-and-when-does-it-help)
- [62: What is fillfactor and how does it help?](#62-what-is-fillfactor-and-how-does-it-help)
- [63: What is a HOT update?](#63-what-is-a-hot-update)
- [64: How do you create an index without blocking writes and confirm it worked?](#64-how-do-you-create-an-index-without-blocking-writes-and-confirm-it-worked)
- [65: How do you tune autovacuum for one busy table?](#65-how-do-you-tune-autovacuum-for-one-busy-table)
- [66: How do you measure bloat?](#66-how-do-you-measure-bloat)
- [67: What is an idle in transaction session and why is it a problem?](#67-what-is-an-idle-in-transaction-session-and-why-is-it-a-problem)
- [68: How do you find which session is blocking another?](#68-how-do-you-find-which-session-is-blocking-another)
- [69: Why set lock_timeout before running a migration?](#69-why-set-lock_timeout-before-running-a-migration)
- [70: What should you know about PgBouncer and prepared statements?](#70-what-should-you-know-about-pgbouncer-and-prepared-statements)
- [71: How do you size the pg Pool for a Node.js service?](#71-how-do-you-size-the-pg-pool-for-a-nodejs-service)
- [72: What is plan_cache_mode?](#72-what-is-plan_cache_mode)
- [73: What are extended statistics?](#73-what-are-extended-statistics)
- [74: How do you raise statistics for one column?](#74-how-do-you-raise-statistics-for-one-column)
- [75: What is table partitioning and how does pruning help?](#75-what-is-table-partitioning-and-how-does-pruning-help)
- [76: How do you choose a partition key?](#76-how-do-you-choose-a-partition-key)
- [77: How do you attach a partition without a long lock?](#77-how-do-you-attach-a-partition-without-a-long-lock)
- [78: How do you detach an old partition without blocking reads?](#78-how-do-you-detach-an-old-partition-without-blocking-reads)
- [79: Why is dropping a partition better than a big DELETE?](#79-why-is-dropping-a-partition-better-than-a-big-delete)
- [80: What is partition-wise join and aggregation?](#80-what-is-partition-wise-join-and-aggregation)
- [81: What is a read replica and what is replication lag?](#81-what-is-a-read-replica-and-what-is-replication-lag)
- [82: How do you route reads to a replica in Node.js?](#82-how-do-you-route-reads-to-a-replica-in-nodejs)
- [83: What does synchronous_commit control?](#83-what-does-synchronous_commit-control)
- [84: What is a replication slot and what is the risk?](#84-what-is-a-replication-slot-and-what-is-the-risk)
- [85: When should you use a summary table instead of a materialized view?](#85-when-should-you-use-a-summary-table-instead-of-a-materialized-view)
- [86: What does the PostgreSQL 18 skip scan change?](#86-what-does-the-postgresql-18-skip-scan-change)
- [87: Why do random UUIDs hurt index performance and what is uuidv7?](#87-why-do-random-uuids-hurt-index-performance-and-what-is-uuidv7)
- [88: What is the difference between virtual and stored generated columns in PostgreSQL 18?](#88-what-is-the-difference-between-virtual-and-stored-generated-columns-in-postgresql-18)
- [89: How does RETURNING reduce round trips?](#89-how-does-returning-reduce-round-trips)
- [90: How do you update many rows at once from Node.js?](#90-how-do-you-update-many-rows-at-once-from-nodejs)
- [91: How do you write keyset pagination for a sort on two columns?](#91-how-do-you-write-keyset-pagination-for-a-sort-on-two-columns)
- [92: How do you set a timeout for one transaction only?](#92-how-do-you-set-a-timeout-for-one-transaction-only)
- [93: What do checkpoints do and how do you tune them?](#93-what-do-checkpoints-do-and-how-do-you-tune-them)
- [94: What is wal_compression?](#94-what-is-wal_compression)
- [95: How do you make autovacuum faster on a large table?](#95-how-do-you-make-autovacuum-faster-on-a-large-table)
- [96: What do seq scans and index scans counters in pg_stat_user_tables tell you?](#96-what-do-seq-scans-and-index-scans-counters-in-pg_stat_user_tables-tell-you)
- [97: What is track_io_timing and why use it with BUFFERS?](#97-what-is-track_io_timing-and-why-use-it-with-buffers)
- [98: How does auto_explain help?](#98-how-does-auto_explain-help)
- [99: How do you index a jsonb column for fast lookups?](#99-how-do-you-index-a-jsonb-column-for-fast-lookups)
- [100: How do you set up fast full text search in PostgreSQL?](#100-how-do-you-set-up-fast-full-text-search-in-postgresql)

### Advanced Questions (101-150)

- [101: How does MVCC create dead rows?](#101-how-does-mvcc-create-dead-rows)
- [102: How does the visibility map help vacuum and index-only scans?](#102-how-does-the-visibility-map-help-vacuum-and-index-only-scans)
- [103: What is transaction ID wraparound and how do you watch for it?](#103-what-is-transaction-id-wraparound-and-how-do-you-watch-for-it)
- [104: How do freezing settings affect vacuum?](#104-how-do-freezing-settings-affect-vacuum)
- [105: How does the planner estimate the cost of a plan?](#105-how-does-the-planner-estimate-the-cost-of-a-plan)
- [106: How does the planner decide between a custom plan and a generic plan?](#106-how-does-the-planner-decide-between-a-custom-plan-and-a-generic-plan)
- [107: How do you use pg_stat_io to find I/O problems?](#107-how-do-you-use-pg_stat_io-to-find-io-problems)
- [108: What is io_method in PostgreSQL 18?](#108-what-is-io_method-in-postgresql-18)
- [109: How do full-page writes and checkpoints increase write volume?](#109-how-do-full-page-writes-and-checkpoints-increase-write-volume)
- [110: What are the trade-offs of synchronous_commit levels?](#110-what-are-the-trade-offs-of-synchronous_commit-levels)
- [111: How do lock modes conflict with each other?](#111-how-do-lock-modes-conflict-with-each-other)
- [112: Why does CREATE INDEX CONCURRENTLY wait for old transactions?](#112-why-does-create-index-concurrently-wait-for-old-transactions)
- [113: How do you build a safe job queue with SKIP LOCKED?](#113-how-do-you-build-a-safe-job-queue-with-skip-locked)
- [114: When should you use advisory locks?](#114-when-should-you-use-advisory-locks)
- [115: How do isolation levels affect performance and retries?](#115-how-do-isolation-levels-affect-performance-and-retries)
- [116: How does hash_mem_multiplier change hash joins?](#116-how-does-hash_mem_multiplier-change-hash-joins)
- [117: What stops a query from using parallel workers?](#117-what-stops-a-query-from-using-parallel-workers)
- [118: How do you rebuild a bloated index without locking writes?](#118-how-do-you-rebuild-a-bloated-index-without-locking-writes)
- [119: How do you delete millions of rows without causing bloat or lock trouble?](#119-how-do-you-delete-millions-of-rows-without-causing-bloat-or-lock-trouble)
- [120: How does runtime partition pruning work?](#120-how-does-runtime-partition-pruning-work)
- [121: How can a replica make the primary bloated?](#121-how-can-a-replica-make-the-primary-bloated)
- [122: What do logical replication slots need to be monitored?](#122-what-do-logical-replication-slots-need-to-be-monitored)
- [123: How do you size connections for many app instances?](#123-how-do-you-size-connections-for-many-app-instances)
- [124: How do indexes slow down write-heavy workloads?](#124-how-do-indexes-slow-down-write-heavy-workloads)
- [125: How do CTEs affect query planning in PostgreSQL 12 and later?](#125-how-do-ctes-affect-query-planning-in-postgresql-12-and-later)
- [126: How do bad row estimates on correlated columns happen, and how do you fix them?](#126-how-do-bad-row-estimates-on-correlated-columns-happen-and-how-do-you-fix-them)
- [127: What do join_collapse_limit and from_collapse_limit control?](#127-what-do-join_collapse_limit-and-from_collapse_limit-control)
- [128: What does Heap Fetches tell you about an index-only scan?](#128-what-does-heap-fetches-tell-you-about-an-index-only-scan)
- [129: How do shared_buffers, the OS cache and huge pages work together?](#129-how-do-shared_buffers-the-os-cache-and-huge-pages-work-together)
- [130: Why should transparent huge pages be turned off for PostgreSQL?](#130-why-should-transparent-huge-pages-be-turned-off-for-postgresql)
- [131: How do you tune autovacuum for a database with thousands of small tables?](#131-how-do-you-tune-autovacuum-for-a-database-with-thousands-of-small-tables)
- [132: How do you design a partition plan for time-series data with retention?](#132-how-do-you-design-a-partition-plan-for-time-series-data-with-retention)
- [133: What should you check when you upgrade PostgreSQL to a new major version?](#133-what-should-you-check-when-you-upgrade-postgresql-to-a-new-major-version)
- [134: How do you track query regressions over time with pg_stat_statements?](#134-how-do-you-track-query-regressions-over-time-with-pg_stat_statements)
- [135: How do you diagnose a plan that suddenly became slow?](#135-how-do-you-diagnose-a-plan-that-suddenly-became-slow)
- [136: How do wait events in pg_stat_activity help?](#136-how-do-wait-events-in-pg_stat_activity-help)
- [137: When do you move from one PostgreSQL server to sharding?](#137-when-do-you-move-from-one-postgresql-server-to-sharding)
- [138: How does TOAST compression differ between pglz and lz4?](#138-how-does-toast-compression-differ-between-pglz-and-lz4)
- [139: When should you denormalize instead of joining?](#139-when-should-you-denormalize-instead-of-joining)
- [140: How do you index a multi-tenant table with a tenant column?](#140-how-do-you-index-a-multi-tenant-table-with-a-tenant-column)
- [141: How do you keep row-level security from slowing queries?](#141-how-do-you-keep-row-level-security-from-slowing-queries)
- [142: How do you benchmark PostgreSQL correctly?](#142-how-do-you-benchmark-postgresql-correctly)
- [143: How would you diagnose a slow endpoint in production from start to finish?](#143-how-would-you-diagnose-a-slow-endpoint-in-production-from-start-to-finish)
- [144: Should you change planner settings per request in a Node.js app?](#144-should-you-change-planner-settings-per-request-in-a-nodejs-app)
- [145: Why do queries on a replica get canceled with a conflict error?](#145-why-do-queries-on-a-replica-get-canceled-with-a-conflict-error)
- [146: How should a Node.js app handle lock and serialization errors?](#146-how-should-a-nodejs-app-handle-lock-and-serialization-errors)
- [147: A table with a working endpoint became slow after the data grew tenfold. What do you check?](#147-a-table-with-a-working-endpoint-became-slow-after-the-data-grew-tenfold-what-do-you-check)
- [148: A 500 GB table gets many updates and is slowing down. What is your plan?](#148-a-500-gb-table-gets-many-updates-and-is-slowing-down-what-is-your-plan)
- [149: How do you stop deadlocks in a batch update job?](#149-how-do-you-stop-deadlocks-in-a-batch-update-job)
- [150: Which PostgreSQL 18 features are worth testing before you upgrade a production system?](#150-which-postgresql-18-features-are-worth-testing-before-you-upgrade-a-production-system)

---

# Easy Questions (1-50)

## 1: What does PostgreSQL performance tuning mean?

It means making queries return the same results in less time, with less CPU, memory and disk I/O. Most of the gains come from three places: the query itself, the indexes and statistics the planner uses, and the server settings. The usual approach is to find the slow queries first, read their plans, change one thing, and measure again.

## 2: Where do you start when a PostgreSQL application is slow?

Start with the data, not the guesses. Look at `pg_stat_statements` to find the queries that use the most total time, check `pg_stat_activity` for queries that are running or waiting right now, and then run `EXPLAIN (ANALYZE, BUFFERS)` on the worst ones. Only change server settings after you know which resource is the bottleneck.

## 3: What does EXPLAIN show?

`EXPLAIN` shows the plan the planner picked for a statement: which scan methods it uses, the join order, the join methods, sorts and aggregates. It also shows the planner's estimates of cost and row counts. It does not run the query, so it is safe for `UPDATE` and `DELETE` statements.

## 4: What is the difference between EXPLAIN and EXPLAIN ANALYZE?

`EXPLAIN` only prints the plan with estimates. `EXPLAIN ANALYZE` runs the statement and adds the real row counts and timings for each plan node. Because it runs the statement, it also performs writes. For `INSERT`, `UPDATE` or `DELETE`, wrap it in a transaction and roll back.

```javascript
const { Pool } = require("pg");
const pool = new Pool({ connectionString: process.env.DATABASE_URL });

async function explainDelete(id) {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    const res = await client.query(
      "EXPLAIN (ANALYZE, BUFFERS) DELETE FROM orders WHERE id = $1",
      [id],
    );
    console.log(res.rows.map((r) => r["QUERY PLAN"]).join("\n"));
    await client.query("ROLLBACK");
  } finally {
    client.release();
  }
}
```

## 5: What do cost and rows mean in an EXPLAIN plan?

Each node shows `cost=startup..total` and `rows=N`. The cost is in arbitrary planner units, not milliseconds, so use it only to compare alternatives for the same query. The `rows` value is the planner's estimate of how many rows the node returns. When `EXPLAIN ANALYZE` is used, the plan also shows `actual time` and `actual rows`, and a big gap between the two is a warning sign.

## 6: What is a sequential scan?

A sequential scan reads every page of the table from start to end and checks each row against the filter. It is slow for large tables when only a few rows match, but it is often the fastest choice when a query needs a large share of the rows. Seeing `Seq Scan` in a plan is not a problem by itself. It is a problem when the table is big and the filter is selective.

## 7: What is an index scan and a bitmap heap scan?

An index scan walks an index to find matching row locations and then reads each row from the table, one at a time. A bitmap heap scan first collects all matching locations from one or more indexes into a bitmap, then reads the table pages in physical order. The bitmap approach is used when many rows match, or when several indexes are combined with `AND` or `OR`.

## 8: What is an index and what does it cost?

An index is an extra data structure that stores column values in sorted or searchable form, with pointers to the matching rows. It makes reads on those columns much faster. Every index has to be updated on each `INSERT`, `UPDATE` and `DELETE` that touches its columns, so extra indexes slow down writes and use more disk and memory.

## 9: How do you create an index on a live table without blocking writes?

Use `CREATE INDEX CONCURRENTLY`. A normal `CREATE INDEX` takes a lock that blocks writes until it finishes. The concurrent form does two table scans and waits for old transactions, so it takes longer, but it lets reads and writes continue. It cannot run inside a transaction block, and if it fails it can leave an invalid index behind.

```sql
CREATE INDEX CONCURRENTLY idx_orders_customer_id ON orders (customer_id);

-- Check for an invalid index left behind by a failed build
SELECT indexrelid::regclass AS index_name
FROM pg_index
WHERE NOT indisvalid;
```

## 10: What is a B-tree index?

A B-tree is the default index type in PostgreSQL. It stores values in sorted order and supports equality, range comparisons (`<`, `<=`, `>`, `>=`, `BETWEEN`), `ORDER BY` and `IS NULL`. Most indexes you create will be B-tree indexes, so it is the one to know first.

## 11: Why does the order of columns in a composite index matter?

A B-tree composite index is sorted by the first column, then by the second column inside each value of the first, and so on. The index helps most when the query filters on the leading column or on the leading columns in order. An index on `(customer_id, created_at)` helps `WHERE customer_id = $1 ORDER BY created_at`, but it does not help a query that filters only on `created_at`.

```sql
CREATE INDEX idx_orders_customer_created ON orders (customer_id, created_at);
```

## 12: What is a partial index?

A partial index only includes the rows that match a `WHERE` condition. It is smaller and cheaper to update than a full index. It is useful when a query always filters on a condition that matches a small share of the rows, such as unprocessed jobs or active accounts. The query must include the same condition, or the planner cannot use the index.

```sql
CREATE INDEX idx_jobs_pending ON jobs (run_at) WHERE status = 'pending';
```

## 13: What is a covering index created with INCLUDE?

`INCLUDE` adds extra columns to a B-tree index that are stored in the index but not used for searching or sorting. If the index holds every column the query reads, PostgreSQL can answer it from the index alone. This works well for lookups that return a few extra fields.

```sql
CREATE INDEX idx_users_email_incl ON users (email) INCLUDE (display_name);
```

## 14: What is an index-only scan?

An index-only scan answers a query from the index without reading the table rows. It can only skip the table when the visibility map shows that all rows on the page are visible to everyone. Rows that changed recently may still need a heap check. `EXPLAIN ANALYZE` shows this with the `Heap Fetches` count.

## 15: Why do table statistics matter for query plans?

The planner uses statistics collected by `ANALYZE` to estimate how many rows a filter returns. Those estimates decide whether an index scan, a sequential scan or a certain join method is cheaper. When the statistics are stale, the planner can choose a very bad plan, even for a query that was fast yesterday.

```sql
ANALYZE orders;
```

## 16: What does pg_stat_statements do and how do you turn it on?

`pg_stat_statements` records how often each normalized query ran, and its total and average time, rows, and buffer hits and reads. It is the best starting point for finding expensive queries. It must be loaded at server start, so add it to `shared_preload_libraries` in the server config, restart, and then create the extension in the database.

```sql
-- postgresql.conf: shared_preload_libraries = 'pg_stat_statements'
-- After a restart:
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

## 17: How do you find the most expensive queries with pg_stat_statements?

Order the view by total execution time. Total time shows the queries that cost the most overall, and mean time shows the queries that are slow for each call. Both views are useful, because a fast query that runs a million times can matter more than a slow query that runs once a day.

```javascript
const { Pool } = require("pg");
const pool = new Pool({ connectionString: process.env.DATABASE_URL });

async function topQueries(limit = 10) {
  const { rows } = await pool.query(
    `SELECT left(query, 120) AS query,
            calls,
            round(total_exec_time::numeric, 1) AS total_ms,
            round(mean_exec_time::numeric, 2) AS mean_ms,
            shared_blks_read
     FROM pg_stat_statements
     ORDER BY total_exec_time DESC
     LIMIT $1`,
    [limit],
  );
  return rows;
}
```

## 18: What is VACUUM and why does PostgreSQL need it?

PostgreSQL uses MVCC, so an `UPDATE` writes a new row version and leaves the old one behind. A `DELETE` also leaves the old version in place. `VACUUM` finds these dead row versions, frees their space for reuse, updates the visibility map, and freezes old transaction IDs. Without it, tables grow and queries slow down.

## 19: What is autovacuum?

Autovacuum is a background process that runs `VACUUM` and `ANALYZE` automatically. It starts on a table when the number of dead rows passes a threshold based on a base value plus a percentage of the table size. It is on by default and should stay on. The job is to tune it for busy tables, not to turn it off.

## 20: What is table bloat?

Bloat is wasted space in a table or index. It happens when dead row versions are not removed fast enough, or when space is not reused. Bloated tables read more pages than they need, so scans get slower and caches fill up with empty space. Plain `VACUUM` marks space for reuse but usually does not shrink the file, so a bloated table can stay large.

## 21: What is the difference between VACUUM and VACUUM FULL?

`VACUUM` runs alongside normal reads and writes, and it marks freed space for reuse inside the table. `VACUUM FULL` rewrites the whole table into a new file, which returns space to the operating system, but it takes an `ACCESS EXCLUSIVE` lock that blocks all reads and writes on the table while it runs. For a table in production, a tool such as `pg_repack` is usually a safer way to remove bloat.

## 22: What does a sargable condition mean?

A sargable condition is written so that the planner can use an index on the column. A filter like `WHERE created_at >= '2026-01-01' AND created_at < '2026-02-01'` can use an index on `created_at`. The same date check written as `WHERE date(created_at) = '2026-01-01'` wraps the column in a function, so a plain index on `created_at` cannot be used.

## 23: Why does LIKE with a leading wildcard not use a normal index?

A B-tree index sorts values from the left, so it can only help a prefix search like `LIKE 'abc%'`. A pattern like `LIKE '%abc%'` has to look at every value. For that kind of search, use a trigram GIN index from the `pg_trgm` extension, which is covered later in this file.

## 24: How does ORDER BY with LIMIT use an index?

If an index matches the `ORDER BY` columns, PostgreSQL can read rows in that order and stop after the limit. This avoids sorting the whole result. The plan shows an index scan without a `Sort` node. Without a matching index, the database must sort every matching row, and that can use a lot of memory.

```sql
CREATE INDEX idx_posts_published ON posts (published_at DESC);

SELECT id, title
FROM posts
WHERE published = true
ORDER BY published_at DESC
LIMIT 20;
```

## 25: What is the problem with OFFSET pagination?

With `OFFSET 100000`, PostgreSQL still reads and discards the first 100,000 rows, so deep pages get slower as the page number grows. Keyset pagination fixes this by remembering the last value seen and filtering from there. It works best with an index that matches the sort order.

```javascript
async function nextPage(pool, lastId, lastCreatedAt, pageSize = 20) {
  const { rows } = await pool.query(
    `SELECT id, title, created_at
     FROM posts
     WHERE (created_at, id) < ($1, $2)
     ORDER BY created_at DESC, id DESC
     LIMIT $3`,
    [lastCreatedAt, lastId, pageSize],
  );
  return rows;
}
```

## 26: What is a prepared statement and what does it save?

A prepared statement is a query that the server parses once and then runs many times with different parameter values. It saves parsing work and protects against SQL injection, because values are sent separately from the SQL text. In `pg`, every call that passes parameters uses the extended protocol, and a named query is also prepared on the connection so it can be reused.

```javascript
const res = await pool.query({
  name: "find-user-by-email",
  text: "SELECT id, name FROM users WHERE email = $1",
  values: ["ada@example.com"],
});
```

## 27: What is a connection pool and why does it matter?

Opening a PostgreSQL connection is expensive, because the server starts a new backend process and does authentication. A pool keeps a set of open connections and hands them out to requests. The `pg` package has a built-in `Pool` class, so one pool per process is the usual setup. Do not create a new pool for each request.

## 28: How many connections should a pool have?

More connections do not make a database faster. Each connection uses memory, and when many queries compete for the same CPU and disk, throughput drops. A small pool, often in the range of a few connections per CPU core, usually gives the best results. The `pg` default `max` is 10, and you can set it with the `max` option.

```javascript
const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 5000,
});
```

## 29: What is shared_buffers?

`shared_buffers` is the amount of memory PostgreSQL uses for its own page cache. The default is 128MB, which is small for most servers. A common starting point on a dedicated database server is about 25% of RAM. PostgreSQL also depends on the operating system cache, so it does not need all of the RAM for this setting.

## 30: What is work_mem?

`work_mem` is the amount of memory each sort or hash operation can use before it spills to disk. A single query can use several of these at once, and each connection can run many queries, so the total memory use can be much higher than the setting suggests. Raise it for one heavy query with `SET LOCAL work_mem` in a transaction, instead of raising it for the whole server.

## 31: What is effective_cache_size?

`effective_cache_size` is a hint to the planner about how much memory is likely to be available for caching data, including the operating system cache. It does not allocate any memory. A higher value makes index scans look cheaper, which is useful on servers with lots of RAM. A common starting point is 50% to 75% of RAM.

## 32: What is the WAL and what is max_wal_size?

The write-ahead log (WAL) records every change before it is written to the data files, so a crash can be recovered. `max_wal_size` sets the amount of WAL that can build up between checkpoints. A small value makes checkpoints run often and causes many disk writes. Raising it smooths out write spikes, but it also makes crash recovery take longer.

## 33: Why should transactions be kept short?

A long transaction holds locks until it ends, and it stops vacuum from removing row versions that it might still need. A transaction that sits idle after a `BEGIN` is even worse, because it holds those locks and does no work. Keep each transaction to the minimum set of statements, and do not wait for user input or network calls inside it.

## 34: What is the difference between row locks and table locks?

Row locks are taken when a row is updated, deleted or selected with `FOR UPDATE`. Other transactions that try to change the same row wait. Table locks are taken by DDL and some maintenance commands, and a few of them block reads and writes on the whole table. Most application code only deals with row locks, but a single table lock in the wrong place can stop the whole app.

## 35: What does SELECT FOR UPDATE do?

`SELECT ... FOR UPDATE` reads a row and locks it until the transaction commits or rolls back. Other transactions that try to update or lock the same row wait. It is used to avoid lost updates when you read a value, make a decision in the app, and then write it back.

```javascript
async function reserveSeat(pool, seatId, userId) {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    const { rows } = await client.query(
      "SELECT status FROM seats WHERE id = $1 FOR UPDATE",
      [seatId],
    );
    if (rows[0]?.status !== "free") {
      await client.query("ROLLBACK");
      return false;
    }
    await client.query(
      "UPDATE seats SET status = 'taken', user_id = $2 WHERE id = $1",
      [seatId, userId],
    );
    await client.query("COMMIT");
    return true;
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release();
  }
}
```

## 36: What does SKIP LOCKED do?

`FOR UPDATE SKIP LOCKED` skips rows that another transaction has already locked, instead of waiting for them. It is the standard way to build a job queue in PostgreSQL. Each worker claims a different batch of rows, and no worker blocks another.

```sql
SELECT id, payload
FROM jobs
WHERE status = 'queued'
ORDER BY id
LIMIT 10
FOR UPDATE SKIP LOCKED;
```

## 37: Do foreign key columns need an index?

PostgreSQL does not create an index on the referencing column of a foreign key automatically. Without one, deleting or updating a row in the parent table has to scan the child table to check the reference. Joins between the two tables also run faster with an index on the foreign key column. Add one unless the table is tiny.

## 38: How do you check the size of a table and its indexes?

Use `pg_total_relation_size` for the table with its indexes and TOAST data, `pg_relation_size` for the table alone, and `pg_indexes_size` for the indexes. Wrap them in `pg_size_pretty` to make the output readable.

```sql
SELECT relname AS table_name,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size,
       pg_size_pretty(pg_relation_size(relid)) AS table_size,
       pg_size_pretty(pg_indexes_size(relid)) AS index_size
FROM pg_stat_user_tables
ORDER BY pg_total_relation_size(relid) DESC
LIMIT 10;
```

## 39: What is TOAST?

TOAST (The Oversized-Attribute Storage Technique) is how PostgreSQL stores values that are too big to fit in a normal 8KB page. Large `text`, `jsonb` and `bytea` values are compressed and moved to a separate TOAST table. Reading a row that has big values can therefore read more than the row itself, so avoid selecting large columns when you do not need them.

## 40: Is a unique constraint the same as a unique index?

A unique constraint is implemented with a unique index. Creating a `UNIQUE` constraint creates the index for you. You can also create a unique index directly, which enforces the same rule and can be used for lookups. A partial unique index can enforce uniqueness only for rows that match a condition.

## 41: What does EXPLAIN FORMAT JSON give you?

`EXPLAIN (ANALYZE, FORMAT JSON)` returns the plan as a JSON document instead of text. Tools and dashboards can parse it without guessing at the indentation. In Node.js, the output comes back as a single JSON value in the result row, so you can store it, compare plans over time, or show it in a UI.

## 42: What is COPY and why is it faster for bulk loads?

`COPY` loads or exports many rows in one command using a streamed format. It is much faster than sending one `INSERT` per row, because it avoids a round trip and a parse for every row. In Node.js, the `pg-copy-streams` package streams data into `COPY ... FROM STDIN`.

## 43: How do you insert many rows efficiently from Node.js?

A single multi-row `INSERT` or an `INSERT ... SELECT FROM unnest(...)` is much faster than one query per row. The `unnest` form sends each column as an array parameter, so the statement stays the same size no matter how many rows you insert.

```javascript
async function insertUsers(pool, users) {
  const names = users.map((u) => u.name);
  const emails = users.map((u) => u.email);
  await pool.query(
    `INSERT INTO users (name, email)
     SELECT * FROM unnest($1::text[], $2::text[])`,
    [names, emails],
  );
}
```

## 44: What is the difference between a view and a materialized view?

A view is a saved query. PostgreSQL runs the underlying query each time you read the view, so it does not store any data. A materialized view stores the result of its query on disk. Reads are fast, but the data is only as fresh as the last `REFRESH MATERIALIZED VIEW`.

## 45: What does REFRESH MATERIALIZED VIEW CONCURRENTLY need?

`REFRESH MATERIALIZED VIEW CONCURRENTLY` rebuilds the data without blocking readers. It needs a unique index on the materialized view that covers all rows, because PostgreSQL compares the old and new data by that key. Without that index, the command fails.

```sql
CREATE MATERIALIZED VIEW daily_sales AS
SELECT sale_date, sum(amount) AS total
FROM sales
GROUP BY sale_date;

CREATE UNIQUE INDEX idx_daily_sales_date ON daily_sales (sale_date);
REFRESH MATERIALIZED VIEW CONCURRENTLY daily_sales;
```

## 46: What are parallel query workers?

For some large scans, joins and aggregates, PostgreSQL starts extra background workers that process parts of the work at the same time. `max_parallel_workers_per_gather` sets how many workers one query node may use, and the default is 2. Parallel query helps analytical queries over large tables, but it does not help short lookups, and it takes memory and CPU from other queries.

## 47: What is JIT compilation?

JIT compilation turns parts of a query into machine code at run time, which speeds up very expensive expressions in long queries. It is on by default in PostgreSQL 18 when the server was built with LLVM support. For short queries, the time spent compiling can be bigger than the time saved, so the planner only uses JIT when the estimated cost is high. You can turn it off with `SET jit = off` for a session or in the config.

## 48: What is the difference between DELETE and TRUNCATE for performance?

`DELETE` removes rows one by one, writes a dead row version for each one, and leaves the space to be reclaimed by vacuum. `TRUNCATE` empties the whole table in one fast operation, and it does not leave dead rows to vacuum. `TRUNCATE` takes an `ACCESS EXCLUSIVE` lock, so it blocks other access to the table while it runs.

## 49: What is the difference between an in-memory sort and an external sort?

If the data for a sort fits in `work_mem`, PostgreSQL sorts it in memory. Otherwise it writes sorted runs to temporary files on disk and merges them. `EXPLAIN ANALYZE` shows this in the `Sort Method` line, for example `quicksort  Memory` or `external merge  Disk`. A disk sort is a hint that `work_mem` may be too small for that query.

## 50: What is random_page_cost and why should you change it?

`random_page_cost` tells the planner how expensive a random page read is compared to a sequential read. The default is 4.0, which was chosen for spinning disks. On SSD or cloud storage with fast random reads, a value around 1.1 to 1.5 is more realistic, and it makes index scans more likely to be picked. Change it only after you test the effect on your own queries.

# Moderate Questions (51-100)

## 51: Why does the gap between estimated rows and actual rows matter?

When the planner expects 10 rows and gets 500,000, it picks a plan that was built for 10 rows. A nested loop join that is fine for 10 rows can take hours for 500,000. In `EXPLAIN ANALYZE`, compare `rows=` with `actual ... rows=` on each node. A large gap usually means stale statistics, a correlated filter, or a skewed value, and the fix is usually in the statistics, not in the query.

## 52: How does PostgreSQL choose between nested loop, hash join and merge join?

A nested loop is cheap when the outer side is small and the inner side has an index. A hash join builds a hash table from the smaller side and probes it with the larger side, which works well for big unsorted inputs when there is enough `work_mem`. A merge join needs both inputs sorted on the join key, and it is useful when indexes already provide that order. The planner picks based on estimated row counts and costs, so accurate statistics are the main lever.

## 53: What does Rows Removed by Filter mean?

It is the number of rows the scan read and then threw away because they did not match the filter. A high number next to a small `actual rows` value means the scan did a lot of work for little output. An index on the filter column, or a partial index, often fixes it.

## 54: Why might PostgreSQL ignore an index that exists?

There are several common reasons. The filter might match a large share of the table, where a sequential scan is cheaper. The statistics might be out of date. The condition might wrap the column in a function, or compare it to a value of a different type. The table might be small enough that reading it all is quick. Check the plan and the statistics before you add another index.

## 55: How can a type mismatch stop an index from being used?

If a `bigint` column is compared with a text value, PostgreSQL may need to cast the column to match the other side, and then the index cannot be used. A common cause in Node.js is sending a number as a string parameter. The `pg` driver sends parameters as text by default, so an explicit cast in the SQL often helps.

```javascript
// The column is bigint. The value is a string.
// Use an explicit cast so the comparison happens on the parameter side.
const { rows } = await pool.query(
  "SELECT id, total FROM invoices WHERE customer_id = $1::bigint",
  [req.params.customerId],
);
```

## 56: What is an expression index and when do you use it?

An expression index stores the result of a function or expression, so a query that uses the same expression can use the index. It is useful for case-insensitive lookups and for values pulled out of JSON. The query must use exactly the same expression as the index definition.

```sql
CREATE INDEX idx_users_lower_email ON users (lower(email));

SELECT id FROM users WHERE lower(email) = lower($1);
```

## 57: How do GIN indexes work and what are they used for?

A GIN (Generalized Inverted Index) maps each element inside a value to the rows that contain it. It is used for `jsonb` containment (`@>`), array membership (`@>`, `&&`), and full text search with `tsvector`. GIN indexes are slower to update than B-trees, and PostgreSQL uses a pending list to batch those updates. Tuning `gin_pending_list_limit` can help with heavy write loads.

```sql
CREATE INDEX idx_products_attrs ON products USING gin (attributes jsonb_path_ops);

SELECT id FROM products WHERE attributes @> '{"color": "red"}';
```

## 58: What is the difference between jsonb_ops and jsonb_path_ops?

Both are operator classes for GIN indexes on `jsonb`. The default `jsonb_ops` supports the most operators, including key existence checks like `?`. `jsonb_path_ops` only supports containment (`@>`), but its index is usually smaller and faster for that kind of query. Pick `jsonb_path_ops` when you only search with `@>`.

## 59: How does pg_trgm help with ILIKE searches?

The `pg_trgm` extension splits text into three-character groups. A GIN or GiST index built with `gin_trgm_ops` on those groups can answer `LIKE '%term%'` and `ILIKE '%term%'` searches. It also helps with fuzzy matching by similarity. It is a good fit for search boxes over names or titles.

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_products_name_trgm ON products USING gin (name gin_trgm_ops);

SELECT id, name FROM products WHERE name ILIKE '%usb%';
```

## 60: When should you use a GiST index?

GiST is a general index framework used for range types, geometric types, `ltree`, and exclusion constraints. It is the right choice for queries like "find bookings that overlap this date range". It is also needed for exclusion constraints, which stop two rows from overlapping in a given column. Full text search can use GiST too, but GIN is usually faster for lookups.

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE room_bookings (
  room_id int NOT NULL,
  booked tstzrange NOT NULL,
  EXCLUDE USING gist (room_id WITH =, booked WITH &&)
);
```

## 61: What is a BRIN index and when does it help?

BRIN (Block Range INdex) stores the minimum and maximum value for each group of table pages. It is very small, so it suits large tables where the physical order of rows matches the column order, such as append-only event logs with a timestamp. It is useless for random values, because every page range covers the whole value range.

```sql
CREATE INDEX idx_events_created_brin ON events USING brin (created_at);
```

## 62: What is fillfactor and how does it help?

`fillfactor` controls how full PostgreSQL fills a table page during inserts. The default is 100 for tables. A lower value, such as 70 or 80, leaves room on each page for updates. That room lets an updated row stay on the same page, which allows HOT updates and reduces index changes. Lower values make the table larger, so they suit tables with many updates.

```sql
ALTER TABLE carts SET (fillfactor = 80);
```

## 63: What is a HOT update?

A HOT (Heap-Only Tuple) update writes the new row version on the same page as the old one and does not change any index. It only works when none of the indexed columns change, and when there is free space on the same page. HOT updates cut write work and vacuum work. The `pg_stat_user_tables` view shows the count in `n_tup_hot_upd`.

## 64: How do you create an index without blocking writes and confirm it worked?

Use `CREATE INDEX CONCURRENTLY`. If the command fails, PostgreSQL can leave an index marked invalid. Check `indisvalid` in `pg_index`, and if it is false, drop that index and try again. A concurrent build can also be slow on a busy table, so run it outside peak hours and watch `pg_stat_progress_create_index`.

```javascript
async function indexStatus(pool, indexName) {
  const { rows } = await pool.query(
    `SELECT i.indisvalid, i.indisready
     FROM pg_index i
     JOIN pg_class c ON c.oid = i.indexrelid
     WHERE c.relname = $1`,
    [indexName],
  );
  return rows[0];
}
```

## 65: How do you tune autovacuum for one busy table?

Autovacuum settings can be set per table with storage parameters. The default trigger is 20% of the table, which is far too late for a table with 500 million rows. Lowering `autovacuum_vacuum_scale_factor` and setting a fixed `autovacuum_vacuum_threshold` makes vacuum run more often, in smaller steps.

```sql
ALTER TABLE events SET (
  autovacuum_vacuum_scale_factor = 0.01,
  autovacuum_vacuum_threshold = 5000,
  autovacuum_analyze_scale_factor = 0.005
);
```

## 66: How do you measure bloat?

The quick check is `pg_stat_user_tables`, where `n_dead_tup` shows dead rows waiting for vacuum and `last_autovacuum` shows when vacuum last ran. For an exact number, the `pgstattuple` extension scans the table and reports free space and dead tuple space. It reads the whole table, so run it on a replica or during a quiet period.

```sql
CREATE EXTENSION IF NOT EXISTS pgstattuple;
SELECT * FROM pgstattuple('orders');
```

## 67: What is an idle in transaction session and why is it a problem?

It is a connection that started a transaction and then did nothing. It holds its locks and keeps an old snapshot, so vacuum cannot clean up rows newer than that snapshot. Application bugs such as an `await` on an external API inside a transaction cause this. Set `idle_in_transaction_session_timeout` so the server ends these sessions automatically.

```sql
ALTER DATABASE app SET idle_in_transaction_session_timeout = '30s';
```

## 68: How do you find which session is blocking another?

Use `pg_blocking_pids(pid)`, which returns the process IDs that hold a lock the given process is waiting for. Joining that with `pg_stat_activity` shows the query text of the blocker. This is the first thing to check when requests hang.

```javascript
async function blockers(pool) {
  const { rows } = await pool.query(`
    SELECT a.pid,
           a.state,
           pg_blocking_pids(a.pid) AS blocked_by,
           left(a.query, 100) AS query,
           now() - a.query_start AS running_for
    FROM pg_stat_activity a
    WHERE cardinality(pg_blocking_pids(a.pid)) > 0
  `);
  return rows;
}
```

## 69: Why set lock_timeout before running a migration?

`ALTER TABLE` takes an `ACCESS EXCLUSIVE` lock, and that lock waits behind any running query on the table. While it waits, every new query queues behind it, which can stall the whole app. Setting `lock_timeout` makes the migration give up after a short wait, so it can be retried later instead of blocking traffic.

```sql
SET lock_timeout = '3s';
ALTER TABLE orders ADD COLUMN notes text;
```

## 70: What should you know about PgBouncer and prepared statements?

PgBouncer lets many app connections share a small number of database connections. In transaction pooling mode, a client can get a different server connection for each transaction. Named prepared statements, session-level `SET` values, advisory session locks and temporary tables then break or behave oddly. Use session mode, or turn on protocol-level prepared statements in newer PgBouncer versions, and avoid session state in the app.

## 71: How do you size the pg Pool for a Node.js service?

Set `max` to a number that keeps total connections across all app instances under the server limit, leaving room for admin and replication sessions. For example, with 10 instances and `max: 10`, you open up to 100 connections. Set `connectionTimeoutMillis` so requests fail fast when the pool is exhausted, and log `pool.waitingCount` to spot pressure.

```javascript
const { Pool } = require("pg");

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,
  connectionTimeoutMillis: 3000,
  idleTimeoutMillis: 30000,
});

pool.on("error", (err) => {
  console.error("Idle client error", err);
});
```

## 72: What is plan_cache_mode?

Prepared statements can run with a custom plan built for each set of parameter values, or with a generic plan that is reused. The `plan_cache_mode` setting controls this choice. `auto` is the default and lets PostgreSQL switch to a generic plan when it is cheap enough. `force_custom_plan` helps when parameter values are very uneven, and `force_generic_plan` helps when planning time is a big share of the cost.

```sql
SET plan_cache_mode = force_custom_plan;
```

## 73: What are extended statistics?

Extended statistics teach the planner about relationships between columns. By default, PostgreSQL assumes that columns are independent, so a filter on `city` and `zip_code` gets its estimate multiplied, and the result is far too small. `CREATE STATISTICS` lets you record functional dependencies, number of distinct values and most common value combinations for those columns.

```sql
CREATE STATISTICS stat_addr_city_zip (dependencies, ndistinct)
  ON city, zip_code FROM addresses;
ANALYZE addresses;
```

## 74: How do you raise statistics for one column?

The planner keeps a sample of values for each column, and the size of that sample is set by `default_statistics_target`, which defaults to 100. For a column with a very skewed distribution, you can raise the target only for that column with `ALTER TABLE ... SET STATISTICS`, then run `ANALYZE`. This costs more time in `ANALYZE` but gives better estimates.

```sql
ALTER TABLE orders ALTER COLUMN status SET STATISTICS 500;
ANALYZE orders;
```

## 75: What is table partitioning and how does pruning help?

Partitioning splits a large table into smaller child tables by a key, such as a date range. When a query filters on the partition key, PostgreSQL skips the partitions that cannot match, and that is called partition pruning. Pruning reduces the number of pages read and the size of indexes that have to be searched. It does not help a query that does not filter on the partition key.

```sql
CREATE TABLE events (
  id bigint GENERATED ALWAYS AS IDENTITY,
  created_at timestamptz NOT NULL,
  payload jsonb
) PARTITION BY RANGE (created_at);

CREATE TABLE events_2026_01 PARTITION OF events
  FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
```

## 76: How do you choose a partition key?

Pick a column that most queries filter on, and that spreads data evenly across partitions. Time is the most common choice for logs, events and orders, because old partitions can be dropped in one step. List partitioning suits a small set of known values such as region or tenant tier. Hash partitioning spreads rows evenly when there is no natural range, but it does not help range queries.

## 77: How do you attach a partition without a long lock?

`ATTACH PARTITION` checks every row in the new table to make sure it fits the bounds. If the table already has a `CHECK` constraint that matches the bounds, PostgreSQL skips that scan. So you create the table, add a matching check constraint, load the data, and then attach it. The check constraint can be dropped afterwards.

```sql
CREATE TABLE events_2026_02 (LIKE events INCLUDING DEFAULTS);

ALTER TABLE events_2026_02 ADD CONSTRAINT events_2026_02_range
  CHECK (created_at >= '2026-02-01' AND created_at < '2026-03-01');

ALTER TABLE events ATTACH PARTITION events_2026_02
  FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');

ALTER TABLE events_2026_02 DROP CONSTRAINT events_2026_02_range;
```

## 78: How do you detach an old partition without blocking reads?

`ALTER TABLE ... DETACH PARTITION ... CONCURRENTLY` detaches the partition without taking the strongest lock on the parent table. It cannot run inside a transaction block. Once detached, the partition is a normal table, so you can archive it or drop it, which is much faster than deleting millions of rows.

```sql
ALTER TABLE events DETACH PARTITION events_2025_01 CONCURRENTLY;
DROP TABLE events_2025_01;
```

## 79: Why is dropping a partition better than a big DELETE?

A big `DELETE` writes a dead row version for every deleted row, uses WAL for each row, and leaves bloat for vacuum to clean up. Dropping a partition removes its files in one step and leaves nothing for vacuum. Retention jobs that remove old data by date should use partitions for this reason.

## 80: What is partition-wise join and aggregation?

When two partitioned tables are partitioned the same way and joined on the partition key, PostgreSQL can join matching partitions one by one instead of joining the whole tables. `enable_partitionwise_join` and `enable_partitionwise_aggregate` turn this on, and both are off by default. They help big joins and group-by queries, but they add planning time, so test them on your own workload.

## 81: What is a read replica and what is replication lag?

A read replica is a standby server that receives changes from the primary through streaming replication and can answer read-only queries. Replication lag is the delay between a commit on the primary and the moment the replica shows that change. Reads sent to a replica can return older data, so do not send a read to a replica right after a write from the same user unless the app can tolerate that.

## 82: How do you route reads to a replica in Node.js?

Create two pools, one for the primary and one for the replica, and choose one per query. Writes and reads that must see the latest data go to the primary. Analytical and list queries can go to the replica. Keep the choice in one function so the rule is easy to change.

```javascript
const { Pool } = require("pg");

const primary = new Pool({
  connectionString: process.env.PRIMARY_URL,
  max: 10,
});
const replica = new Pool({
  connectionString: process.env.REPLICA_URL,
  max: 10,
});

function readPool(options = {}) {
  return options.freshRead ? primary : replica;
}

async function listOrders(customerId) {
  const { rows } = await readPool().query(
    "SELECT id, total FROM orders WHERE customer_id = $1 ORDER BY id DESC LIMIT 50",
    [customerId],
  );
  return rows;
}
```

## 83: What does synchronous_commit control?

`synchronous_commit` decides how long a commit waits before reporting success. `on` waits for the local WAL flush, `remote_apply` waits until a synchronous standby has applied the change, and `off` returns before the WAL flush, which can lose the last few commits after a crash. It can be set per transaction, so you can keep strict durability for payments and relax it for less important events.

```javascript
async function logEvent(pool, payload) {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    await client.query("SET LOCAL synchronous_commit = 'off'");
    await client.query("INSERT INTO event_log (payload) VALUES ($1)", [
      payload,
    ]);
    await client.query("COMMIT");
  } finally {
    client.release();
  }
}
```

## 84: What is a replication slot and what is the risk?

A replication slot makes the primary keep WAL until a consumer has read it. That keeps replicas and logical decoding consumers from falling behind permanently. The risk is that an inactive slot keeps WAL forever, and the disk fills up. Monitor `pg_replication_slots`, and set `max_slot_wal_keep_size` to cap how much WAL a slot can hold.

```sql
SELECT slot_name, active,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained_wal
FROM pg_replication_slots;
```

## 85: When should you use a summary table instead of a materialized view?

A materialized view is rebuilt in full on refresh, which can be too slow for large data. A summary table updated by triggers or by the app changes only the affected rows, so it stays fresh with less work. The trade-off is more code and more risk of drift. Use a summary table for data that must be near real time, and a materialized view for reports that can be refreshed on a schedule.

## 86: What does the PostgreSQL 18 skip scan change?

Before PostgreSQL 18, a multicolumn B-tree index was mostly useful when the query filtered on the leading column. PostgreSQL 18 can use the index when the leading column has no restriction or only a few values, by skipping through its distinct values. For example, an index on `(status, created_at)` can serve `WHERE created_at >= $1` when `status` has a small number of values. Skip scan does not replace a well-designed index, and the planner only uses it when the estimates say it is worth it.

## 87: Why do random UUIDs hurt index performance and what is uuidv7?

Random UUIDs (version 4) insert at random places in a B-tree, which splits pages often and fills the cache with cold index pages. Time-ordered UUIDs (version 7) insert near the end of the index, like a sequence. PostgreSQL 18 adds the `uuidv7()` function, so you can use it as a default value with a UUID column.

```sql
CREATE TABLE tickets (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  title text NOT NULL
);
```

## 88: What is the difference between virtual and stored generated columns in PostgreSQL 18?

A stored generated column computes its value on write and keeps it on disk. A virtual generated column computes its value when it is read and stores nothing. PostgreSQL 18 added virtual generated columns, and they are now the default when you do not write `STORED`. Virtual columns save disk space and write time, but a query that reads them has to compute them each time, so add an index on a stored column when you filter on it often.

```sql
CREATE TABLE people (
  first_name text NOT NULL,
  last_name text NOT NULL,
  full_name text GENERATED ALWAYS AS (first_name || ' ' || last_name) VIRTUAL
);
```

## 89: How does RETURNING reduce round trips?

`INSERT`, `UPDATE` and `DELETE` can return the affected rows with `RETURNING`. That means you do not need a separate `SELECT` to read the generated ID or the new values. Each saved round trip matters most when the app runs in a different network zone from the database. PostgreSQL 18 also lets `RETURNING` show old values with `OLD` and new values with `NEW`.

```javascript
const { rows } = await pool.query(
  "INSERT INTO orders (customer_id, total) VALUES ($1, $2) RETURNING id, created_at",
  [customerId, total],
);
const orderId = rows[0].id;
```

## 90: How do you update many rows at once from Node.js?

Use a single `UPDATE ... FROM unnest(...)` statement with arrays of IDs and values. It is one round trip and one set of index updates, instead of one query per row. Keep batches to a few thousand rows so each transaction stays short.

```javascript
async function bulkUpdatePrices(pool, updates) {
  const ids = updates.map((u) => u.id);
  const prices = updates.map((u) => u.price);
  await pool.query(
    `UPDATE products AS p
     SET price = v.price
     FROM unnest($1::bigint[], $2::numeric[]) AS v(id, price)
     WHERE p.id = v.id`,
    [ids, prices],
  );
}
```

## 91: How do you write keyset pagination for a sort on two columns?

Use a row comparison on the same columns in the same order as the `ORDER BY`, and put an index on those columns in that order. The comparison must match the sort direction, which is why the example uses `<` for a descending sort. Break ties with the ID so that rows with the same timestamp are not skipped.

```sql
CREATE INDEX idx_articles_sort ON articles (published_at DESC, id DESC);

SELECT id, title, published_at
FROM articles
WHERE (published_at, id) < ($1, $2)
ORDER BY published_at DESC, id DESC
LIMIT 20;
```

## 92: How do you set a timeout for one transaction only?

Use `SET LOCAL` inside the transaction. It applies to the current transaction and resets on commit or rollback, so it does not leak into the next request when the connection goes back to the pool. Setting `SET statement_timeout` on a pooled connection without `LOCAL` is a common bug.

```javascript
async function withTimeout(pool, ms, work) {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    await client.query(`SET LOCAL statement_timeout = ${Number(ms)}`);
    const result = await work(client);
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

## 93: What do checkpoints do and how do you tune them?

A checkpoint writes all dirty pages in shared buffers to disk and records a safe point for crash recovery. Checkpoints that happen too often cause heavy write bursts. `max_wal_size` and `checkpoint_timeout` control how often they run, and `checkpoint_completion_target` spreads the writes out over time. The default for that target is 0.9 since PostgreSQL 14. Turn on `log_checkpoints` to see how long each checkpoint takes.

## 94: What is wal_compression?

When `wal_compression` is on, PostgreSQL compresses full-page images written to the WAL after a checkpoint. Full-page writes are a big share of WAL volume after each checkpoint, so compression can cut WAL size and replication traffic. The cost is some CPU. Measure WAL volume with `pg_stat_wal` before and after you turn it on.

## 95: How do you make autovacuum faster on a large table?

Autovacuum slows itself down with cost-based delays, so it can take days on a very big table. Raise `autovacuum_vacuum_cost_limit` for that table or lower `autovacuum_vacuum_cost_delay`. Give more workers with `autovacuum_max_workers` when many tables need work at the same time. Stronger settings use more disk I/O, so watch the impact on normal queries.

```sql
ALTER TABLE events SET (autovacuum_vacuum_cost_limit = 2000);
```

## 96: What do seq scans and index scans counters in pg_stat_user_tables tell you?

`seq_scan` and `idx_scan` count how many times each table was scanned that way since the statistics were last reset. A table with many sequential scans and a large `seq_tup_read` is a candidate for an index, if the scans come from selective filters. A table with huge `seq_scan` counts but few rows returned may just be small and fine. Look at these counts together with the slow query list, not alone.

```javascript
async function scanStats(pool) {
  const { rows } = await pool.query(`
    SELECT relname, seq_scan, seq_tup_read, idx_scan, n_live_tup
    FROM pg_stat_user_tables
    ORDER BY seq_tup_read DESC
    LIMIT 10
  `);
  return rows;
}
```

## 97: What is track_io_timing and why use it with BUFFERS?

`track_io_timing` makes PostgreSQL record how long each read and write took. With it on, `EXPLAIN (ANALYZE, BUFFERS)` shows I/O time next to the buffer counts. That tells you whether a slow query is waiting on disk or spending time on CPU. The setting adds a small overhead to every I/O, so most people leave it on, but measure first on a busy server.

## 98: How does auto_explain help?

The `auto_explain` module logs the plan of any statement that runs longer than a threshold. You do not have to run `EXPLAIN` by hand for a query that only sometimes gets slow. Set `auto_explain.log_min_duration` to a value such as `500ms`, and add `auto_explain.log_analyze` only when the extra overhead is acceptable.

```sql
-- postgresql.conf
-- shared_preload_libraries = 'pg_stat_statements,auto_explain'
-- auto_explain.log_min_duration = '500ms'
-- auto_explain.log_analyze = off
```

## 99: How do you index a jsonb column for fast lookups?

Use a GIN index for containment queries on the whole document. If you only query one key often, an expression index on that key, or a generated column with a B-tree index, is smaller and faster. Pick the approach that matches the queries you actually run.

```sql
-- Containment queries on many keys
CREATE INDEX idx_profiles_data ON profiles USING gin (data jsonb_path_ops);

-- One key that is filtered often
CREATE INDEX idx_profiles_plan ON profiles ((data->>'plan'));

SELECT id FROM profiles WHERE data->>'plan' = 'pro';
```

## 100: How do you set up fast full text search in PostgreSQL?

Store a `tsvector` built from the searchable text, keep it in a generated column, and index it with GIN. Queries then use `@@` with a `tsquery`, and the index answers them without scanning every row. Use `websearch_to_tsquery` in the app, since it accepts plain user input without raising syntax errors.

```sql
ALTER TABLE articles ADD COLUMN search tsvector
  GENERATED ALWAYS AS (
    setweight(to_tsvector('english', coalesce(title, '')), 'A') ||
    setweight(to_tsvector('english', coalesce(body, '')), 'B')
  ) STORED;

CREATE INDEX idx_articles_search ON articles USING gin (search);

SELECT id, title
FROM articles
WHERE search @@ websearch_to_tsquery('english', $1)
ORDER BY ts_rank(search, websearch_to_tsquery('english', $1)) DESC
LIMIT 20;
```

# Advanced Questions (101-150)

## 101: How does MVCC create dead rows?

Every row version has `xmin`, the transaction that created it, and `xmax`, the transaction that deleted or replaced it. An `UPDATE` marks the old version with `xmax` and inserts a new version. Readers use their snapshot to decide which version they can see, so they never block writers. The old versions stay on the page until no snapshot can see them, and then vacuum can remove them.

## 102: How does the visibility map help vacuum and index-only scans?

The visibility map keeps one bit per heap page that says all rows on the page are visible to every transaction, and one bit that says all rows are frozen. Vacuum skips pages whose all-visible bit is set, so big tables with few changes are cheap to vacuum. Index-only scans use the same bit to decide whether they can skip reading the heap for that page.

## 103: What is transaction ID wraparound and how do you watch for it?

Transaction IDs are 32-bit counters, and PostgreSQL compares them in a circle. If old rows are not frozen in time, the counter can wrap and make old rows look like they are in the future, which would hide them. Before that happens, PostgreSQL shuts down writes to protect the data. Watch the age of each database and table with `age(datfrozenxid)` and `age(relfrozenxid)`, and make sure autovacuum keeps up.

```sql
SELECT datname, age(datfrozenxid) AS xid_age
FROM pg_database
ORDER BY xid_age DESC;

SELECT relname, age(relfrozenxid) AS xid_age
FROM pg_class
WHERE relkind IN ('r', 'm')
ORDER BY xid_age DESC
LIMIT 10;
```

## 104: How do freezing settings affect vacuum?

Vacuum freezes old row versions so their transaction IDs no longer matter. `vacuum_freeze_min_age` sets how old a row must be before it is frozen, and `vacuum_freeze_table_age` decides when a normal vacuum becomes an aggressive one that scans every page. Aggressive vacuums on huge tables are expensive, so the usual fix is to freeze earlier and in smaller steps, not to delay freezing.

## 105: How does the planner estimate the cost of a plan?

The planner multiplies page and row counts by cost constants. `seq_page_cost` and `random_page_cost` price reads, and `cpu_tuple_cost`, `cpu_index_tuple_cost` and `cpu_operator_cost` price CPU work. It uses the statistics for row counts, so bad estimates make the costs wrong even when the constants are right. Changing the constants shifts the balance between index scans and sequential scans, but it does not fix wrong row estimates.

## 106: How does the planner decide between a custom plan and a generic plan?

For the first few executions of a prepared statement, PostgreSQL builds a custom plan for each set of parameter values. After that, in `auto` mode, it compares the average cost of the custom plans with the cost of a generic plan that ignores the values. If the generic plan is not much worse, it keeps using the generic plan. This avoids planning overhead, but it can keep a bad plan for a skewed value such as a status that is 99% one value.

## 107: How do you use pg_stat_io to find I/O problems?

`pg_stat_io`, added in PostgreSQL 16, breaks down reads, writes, extends and fsyncs by backend type and context. It shows whether reads come from shared buffers, the OS cache or the disk, and whether `bulkread` or `vacuum` work is causing churn. Use it together with `pg_stat_statements` and `EXPLAIN (ANALYZE, BUFFERS)` to find which workload is causing the I/O.

```javascript
async function ioByBackend(pool) {
  const { rows } = await pool.query(`
    SELECT backend_type, object, context, reads, writes, evictions
    FROM pg_stat_io
    WHERE reads > 0 OR writes > 0
    ORDER BY reads DESC
    LIMIT 15
  `);
  return rows;
}
```

## 108: What is io_method in PostgreSQL 18?

PostgreSQL 18 adds an asynchronous I/O subsystem. The `io_method` setting chooses how reads are issued: `sync` keeps the old behavior, `worker` hands I/O to background I/O worker processes, and `io_uring` uses that Linux interface where the build supports it. The `io_workers` setting controls how many worker processes run. Async I/O helps sequential scans, bitmap heap scans and vacuum the most. Test it on your own storage, because the gain depends on the disk and the kernel.

## 109: How do full-page writes and checkpoints increase write volume?

After a checkpoint, the first change to each page writes the whole 8KB page to the WAL, so the WAL can grow a lot right after each checkpoint. `full_page_writes` protects against torn pages after a crash, and it should stay on unless the storage guarantees atomic page writes. Fewer checkpoints and wal compression reduce the number of full-page images, and so does using smaller and more local updates.

## 110: What are the trade-offs of synchronous_commit levels?

`on` waits for the local flush, so a committed transaction survives a crash of the server. `remote_write` and `remote_apply` also wait for a synchronous standby, which protects against losing data when the primary fails, but adds network latency to each commit. `local` waits for the local flush even when standbys are involved, and `off` skips the wait and can lose the last few commits. Choose the level per transaction, based on what a lost commit would cost.

## 111: How do lock modes conflict with each other?

PostgreSQL has eight table-level lock modes, from `ACCESS SHARE` used by plain `SELECT`, to `ACCESS EXCLUSIVE` used by `DROP TABLE` and `VACUUM FULL`. Each mode conflicts with some of the others. `ACCESS EXCLUSIVE` conflicts with everything, including plain reads. `SHARE UPDATE EXCLUSIVE` is used by vacuum and `CREATE INDEX CONCURRENTLY`, and it lets reads and writes run. Knowing the conflict table explains why a migration blocks all traffic or only some of it.

## 112: Why does CREATE INDEX CONCURRENTLY wait for old transactions?

The concurrent build has to be sure that every transaction that could see a row sees the index too. It takes a snapshot, builds the index, then waits for all transactions that started before that snapshot to finish, and then scans again for rows changed in the meantime. A long-running transaction, including an idle one, therefore delays the end of the build. Check `pg_stat_activity` for old transactions before you start a large index build.

## 113: How do you build a safe job queue with SKIP LOCKED?

Each worker claims a batch in one transaction, marks the rows, commits, and then processes them outside the transaction. Keeping the transaction short means the queue does not hold locks during slow work. A lease column with an expiry time lets another worker take over if the first one crashes. This pattern is simpler than a separate queue service for moderate loads, but it needs a partial index on the queued status.

```javascript
async function claimJobs(pool, workerId, batchSize = 20) {
  const { rows } = await pool.query(
    `UPDATE jobs
     SET status = 'running',
         locked_by = $1,
         lease_until = now() + interval '5 minutes'
     WHERE id IN (
       SELECT id FROM jobs
       WHERE status = 'queued' OR (status = 'running' AND lease_until < now())
       ORDER BY id
       LIMIT $2
       FOR UPDATE SKIP LOCKED
     )
     RETURNING id, payload`,
    [workerId, batchSize],
  );
  return rows;
}
```

## 114: When should you use advisory locks?

Advisory locks are named locks that the application decides when to take, and PostgreSQL does not attach them to any row or table. They are useful for coordinating work that is not a row, such as running a nightly job on only one instance. `pg_try_advisory_lock` returns right away, so a second instance can skip the job. Session-level locks are released when the connection closes, and transaction-level locks are released at commit, so the transaction-level form is safer with pools.

```javascript
async function runOnce(pool, key, job) {
  const client = await pool.connect();
  try {
    const { rows } = await client.query(
      "SELECT pg_try_advisory_lock($1) AS ok",
      [key],
    );
    if (!rows[0].ok) return false;
    try {
      await job(client);
    } finally {
      await client.query("SELECT pg_advisory_unlock($1)", [key]);
    }
    return true;
  } finally {
    client.release();
  }
}
```

## 115: How do isolation levels affect performance and retries?

`READ COMMITTED` is the default, and each statement sees a fresh snapshot, so it rarely fails. `REPEATABLE READ` uses one snapshot for the whole transaction, and it can fail with a serialization error when two transactions update the same row. `SERIALIZABLE` also tracks read-write dependencies and can fail even when no row conflict happens. Stronger levels cost retries, so the app must catch error code `40001` and run the transaction again.

```javascript
async function withRetry(pool, work, attempts = 3) {
  for (let i = 1; ; i++) {
    const client = await pool.connect();
    try {
      await client.query("BEGIN ISOLATION LEVEL SERIALIZABLE");
      const result = await work(client);
      await client.query("COMMIT");
      return result;
    } catch (err) {
      await client.query("ROLLBACK").catch(() => {});
      if (err.code !== "40001" || i >= attempts) throw err;
    } finally {
      client.release();
    }
  }
}
```

## 116: How does hash_mem_multiplier change hash joins?

Hash joins and hash aggregates use `work_mem` multiplied by `hash_mem_multiplier` for their hash tables. The default multiplier is 2.0 in PostgreSQL 15 and later. Raising it helps hash-heavy queries avoid spilling to disk, but it increases the memory used by each such node. Because a single query can have several hash nodes, this setting can push total memory use up quickly on a busy server.

## 117: What stops a query from using parallel workers?

The planner will not use parallel workers when the query has parallel-unsafe functions, writes data, uses certain locking clauses, or when the setup cost looks higher than the savings. `parallel_setup_cost` and `parallel_tuple_cost` set those costs, and `min_parallel_table_scan_size` sets how big a table must be before a parallel scan is considered. A function marked `PARALLEL UNSAFE`, which is the default for new functions, blocks parallel plans for any query that calls it.

## 118: How do you rebuild a bloated index without locking writes?

`REINDEX INDEX CONCURRENTLY` builds a new copy of the index while the old one keeps serving queries, and then swaps them. It takes longer than a plain `REINDEX` and uses more disk, but it does not block reads or writes. Use it for indexes that have grown far larger than their data, and check the index size before and after.

```sql
REINDEX INDEX CONCURRENTLY idx_orders_customer_id;
```

## 119: How do you delete millions of rows without causing bloat or lock trouble?

Delete in small batches by primary key range, commit after each batch, and pause between batches so vacuum and replicas can keep up. A single huge `DELETE` holds locks for a long time, writes a lot of WAL, and leaves dead rows that bloat the table. For a whole time range, partitioning and dropping the partition is usually the better option.

```javascript
async function purgeOldEvents(pool, cutoff, batchSize = 5000) {
  let total = 0;
  for (;;) {
    const { rowCount } = await pool.query(
      `DELETE FROM events
       WHERE id IN (
         SELECT id FROM events
         WHERE created_at < $1
         ORDER BY id
         LIMIT $2
       )`,
      [cutoff, batchSize],
    );
    total += rowCount;
    if (rowCount === 0) break;
    await new Promise((resolve) => setTimeout(resolve, 100));
  }
  return total;
}
```

## 120: How does runtime partition pruning work?

Plan-time pruning removes partitions that are known from literal values when the plan is built. Runtime pruning handles values that are only known when the query runs, such as parameters of a prepared statement or the result of a join. PostgreSQL 11 and later do this at execution time, so the plan shows fewer partitions than were in the table. Look at `Subplans Removed` in `EXPLAIN ANALYZE` to confirm that pruning happened.

## 121: How can a replica make the primary bloated?

When `hot_standby_feedback` is on, the replica tells the primary the oldest snapshot it still uses, so the primary does not remove rows that the replica's long queries still need. A long report on the replica can therefore stop vacuum on the primary and grow its tables. The other option is that the replica cancels its long queries when vacuum removes needed rows. Either way, keep long queries off the replica or use a separate replica for them.

## 122: What do logical replication slots need to be monitored?

A logical replication slot tracks how far a subscriber or a decoding consumer has read. The primary keeps WAL until that point, so a stopped consumer fills the disk. `wal_level` must be `logical` for logical decoding. Check `confirmed_flush_lsn` in `pg_replication_slots`, and drop slots that are no longer used.

```sql
SELECT slot_name, plugin, active, confirmed_flush_lsn,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn)) AS lag
FROM pg_replication_slots
WHERE slot_type = 'logical';
```

## 123: How do you size connections for many app instances?

Each connection uses memory and a backend process, so many idle connections waste resources and increase lock contention. Compute the total across all instances, set `max_connections` with some margin, and put a pooler such as PgBouncer in front when the app has many instances or many short requests. Use transaction pooling for short requests and session pooling for code that needs session state. A connection storm after a restart can overload the server, so add jitter to retries.

## 124: How do indexes slow down write-heavy workloads?

Each index adds work to every insert, and to every update that changes an indexed column, unless HOT applies. Five indexes on a table that gets 10,000 inserts per second means 50,000 index insertions per second, plus the WAL for each. Remove unused indexes by checking `idx_scan` in `pg_stat_user_indexes`, and keep only the indexes that match real queries. Use fillfactor and avoid indexing columns that change often.

```sql
SELECT schemaname, relname, indexrelname, idx_scan,
       pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY pg_relation_size(indexrelid) DESC;
```

## 125: How do CTEs affect query planning in PostgreSQL 12 and later?

Before PostgreSQL 12, every `WITH` query was an optimization fence and was always materialized. Now a `WITH` query that is used once and has no side effects is inlined into the outer query, so the planner can push filters into it. `WITH x AS MATERIALIZED (...)` forces the old behavior, which helps when you want a result computed once. `WITH x AS NOT MATERIALIZED (...)` forces inlining when the default would not inline it.

## 126: How do bad row estimates on correlated columns happen, and how do you fix them?

The planner assumes that the filters on two columns are independent. If `country = 'JP'` and `currency = 'JPY'` almost always appear together, the planner multiplies the two selectivities and guesses far too few rows. The fix is extended statistics with `CREATE STATISTICS`, which record the dependency. For expressions, extended statistics can also cover an expression, and `ANALYZE` must run after the change.

## 127: What do join_collapse_limit and from_collapse_limit control?

Both limit how far the planner reorders joins and subqueries. `from_collapse_limit` controls when subqueries in `FROM` are merged into the parent query, and `join_collapse_limit` controls how many explicit `JOIN` clauses the planner may reorder. The defaults are 8. Above `geqo_threshold` (default 12 items in the FROM list), PostgreSQL uses the genetic query optimizer, which is faster to plan but may choose a worse order. Raising these limits gives the best plan for big joins at the cost of planning time.

## 128: What does Heap Fetches tell you about an index-only scan?

`Heap Fetches` is the number of table pages the index-only scan had to read to check row visibility. A high number means the visibility map is out of date, usually because the table has many recent changes that vacuum has not processed. The fix is to vacuum the table more often, or to make the query use a covering index so it reads less. A plan that looks like an index-only scan can still be slow for this reason.

## 129: How do shared_buffers, the OS cache and huge pages work together?

PostgreSQL relies on both its own buffer cache and the operating system page cache. A very large `shared_buffers` setting can leave less memory for the OS cache and for sorts, so a common rule is to stay near 25% of RAM. `huge_pages = try` asks the OS for large pages for the shared memory, which lowers page table overhead on big servers. Check `huge_pages_status` on a running server to see what was actually used.

## 130: Why should transparent huge pages be turned off for PostgreSQL?

Transparent huge pages (THP) can make the kernel compact memory in the background, which causes latency spikes. Many PostgreSQL guides recommend setting THP to `madvise` or `never` on Linux servers, and using the explicit `huge_pages` setting instead. The setting is set at the OS level, not in PostgreSQL, so it belongs in the server provisioning or the image configuration.

## 131: How do you tune autovacuum for a database with thousands of small tables?

Autovacuum starts a worker for each database on a fixed schedule, controlled by `autovacuum_naptime`, and each worker handles one table at a time. With many tables, the workers fall behind. Increase `autovacuum_max_workers` carefully, since each worker uses memory and I/O, and make sure the cost limit is large enough for them to share. Check which tables are waiting with `n_dead_tup` and the last vacuum times, and lower the scale factors for the busiest ones.

## 132: How do you design a partition plan for time-series data with retention?

Partition by a time range that matches the retention unit, usually one day, week or month. Create future partitions ahead of time with a scheduled job, and use a default partition to catch rows that do not match any range, so inserts do not fail. Put a BRIN index on the time column in each partition, and keep the usual B-tree index for lookups by device or user. Detach and drop partitions when they pass the retention limit.

```sql
CREATE TABLE sensor_readings (
  device_id bigint NOT NULL,
  recorded_at timestamptz NOT NULL,
  value double precision NOT NULL
) PARTITION BY RANGE (recorded_at);

CREATE TABLE sensor_readings_default PARTITION OF sensor_readings DEFAULT;

CREATE INDEX idx_readings_brin ON sensor_readings USING brin (recorded_at);
CREATE INDEX idx_readings_device ON sensor_readings (device_id, recorded_at);
```

## 133: What should you check when you upgrade PostgreSQL to a new major version?

Read the release notes for changed defaults and removed features, and test the application against the new version in staging. Use `pg_upgrade` for a fast in-place upgrade, which keeps the planner statistics in PostgreSQL 18, so the plans stay the same right after the upgrade. Without that, run `ANALYZE` after the upgrade. Compare the top queries from `pg_stat_statements` before and after, because a plan change is the usual cause of a performance drop.

## 134: How do you track query regressions over time with pg_stat_statements?

Each normalized query has a `queryid`, which stays the same across restarts when the query text and the database do not change. Save snapshots of `pg_stat_statements` on a schedule into a history table, then compare the mean time per call between periods. Use `pg_stat_statements_reset` to start a fresh window, and raise `pg_stat_statements.max` if the view is dropping entries on a server with many distinct queries.

```javascript
async function snapshotTopQueries(pool) {
  await pool.query(`
    INSERT INTO query_history (captured_at, queryid, calls, mean_ms)
    SELECT now(), queryid, calls, mean_exec_time
    FROM pg_stat_statements
    WHERE calls > 10
  `);
}
```

## 135: How do you diagnose a plan that suddenly became slow?

First compare the current plan with the old one. Check whether `ANALYZE` ran recently, whether row estimates in the current plan are far from the actual rows, and whether a parameter value is unusual. A new index, a changed setting, or a generic plan that replaced a custom plan are common causes. Use `auto_explain` logs or the saved plan history to compare the two versions. Pinning a plan with an extension such as `pg_hint_plan` is a last resort, because it hides the cause and must be maintained.

## 136: How do wait events in pg_stat_activity help?

`wait_event_type` and `wait_event` show what a non-idle session is waiting for, such as a lock, I/O read, WAL write or a client message. A query that spends most of its time on `Lock` waits has a locking problem, while one that waits on `IO` needs better indexes or more memory. Sampling these values every few seconds gives a quick profile of the server without any extension.

```javascript
async function waitProfile(pool) {
  const { rows } = await pool.query(`
    SELECT wait_event_type, wait_event, count(*) AS sessions
    FROM pg_stat_activity
    WHERE state = 'active' AND pid <> pg_backend_pid()
    GROUP BY wait_event_type, wait_event
    ORDER BY sessions DESC
  `);
  return rows;
}
```

## 137: When do you move from one PostgreSQL server to sharding?

Vertical scaling, indexing, partitioning, read replicas and caching solve most problems first. Sharding splits data across servers, which adds cross-shard queries, transactions and migrations as ongoing costs. Extensions such as Citus can shard a PostgreSQL cluster, but they change how queries and constraints behave. Move to sharding only when the write volume or data size cannot fit on the biggest reasonable server after the other options.

## 138: How does TOAST compression differ between pglz and lz4?

Both compress large values before they go to the TOAST table. `pglz` is the long-standing default, and `lz4` is faster to compress and decompress at a similar or slightly lower ratio. The `default_toast_compression` setting picks the method for new columns, and `ALTER TABLE ... SET COMPRESSION` changes an existing column for new values. Existing values keep their old compression until they are rewritten.

```sql
SET default_toast_compression = 'lz4';
ALTER TABLE documents ALTER COLUMN body SET COMPRESSION lz4;
```

## 139: When should you denormalize instead of joining?

A join is cheap when both sides have good indexes and the result is small. Denormalizing, by copying a value into a second table or a generated column, helps when a hot read path joins many tables for every request. The cost is that writes must update the copies, and a bug can leave them out of sync. Use constraints or triggers to keep copies correct, and measure the join cost before you change the schema.

## 140: How do you index a multi-tenant table with a tenant column?

Put `tenant_id` first in indexes that are always filtered by tenant, because every query carries it and the B-tree can narrow the search right away. Composite primary keys such as `(tenant_id, id)` fit the same pattern. For skewed tenants, a partial index or a list partition by tenant can keep one large customer from slowing down the others. Check that every common query uses the tenant column so the index is used.

```sql
CREATE INDEX idx_invoices_tenant_status ON invoices (tenant_id, status, created_at);

SELECT id, total
FROM invoices
WHERE tenant_id = $1 AND status = 'open'
ORDER BY created_at DESC
LIMIT 50;
```

## 141: How do you keep row-level security from slowing queries?

RLS policies are added to every query as filters. A policy that calls a function on each row, such as `auth.uid()`, runs that function for every row. Wrapping the call in a subquery, such as `(select auth.uid())`, lets PostgreSQL evaluate it once per statement as an init plan. Index the columns the policy checks, such as `user_id`, so the policy filter can use an index.

```sql
CREATE POLICY own_rows ON documents
  FOR SELECT
  USING (owner_id = (SELECT current_setting('app.user_id')::bigint));

CREATE INDEX idx_documents_owner ON documents (owner_id);
```

## 142: How do you benchmark PostgreSQL correctly?

Use realistic data size and distribution, because a query on 10,000 rows says little about 100 million. Warm the cache with a few runs and report the steady state, and run with the same concurrency the app sees in production. Test with prepared statements if the app uses them. `pgbench` is the built-in tool for this, and it reports transactions per second and latency percentiles. Compare plans with `EXPLAIN (ANALYZE, BUFFERS)` as well, so you know why a result changed.

## 143: How would you diagnose a slow endpoint in production from start to finish?

Start with the endpoint's logs and find which SQL statements it runs. Check `pg_stat_statements` for those statements, and `pg_stat_activity` for current waits and blockers. Run `EXPLAIN (ANALYZE, BUFFERS)` with the real parameter values on a replica or a copy of the data. Fix the cause, such as a missing index, a stale statistic, or a lock held too long, then confirm the latency change in the same metrics. Repeat the steps only if the numbers do not change.

## 144: Should you change planner settings per request in a Node.js app?

Only for a short, controlled case, such as a known report query, and only inside a transaction with `SET LOCAL`. Turning off a plan type like `enable_seqscan` for the whole app hides real problems and can make other queries worse. Use it to test a hypothesis, and fix the statistics or the index in the end. A per-request `SET` on a pooled connection without `LOCAL` can leak into other requests.

```javascript
async function reportWithSettings(pool, customerId) {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    await client.query("SET LOCAL work_mem = '256MB'");
    const { rows } = await client.query(
      "SELECT date_trunc($1, created_at) AS day, sum(total) FROM orders WHERE customer_id = $2 GROUP BY 1",
      ["day", customerId],
    );
    await client.query("COMMIT");
    return rows;
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release();
  }
}
```

## 145: Why do queries on a replica get canceled with a conflict error?

A replica must apply WAL changes, and a long query on the replica can block a change that would remove rows it still needs. After `max_standby_streaming_delay` passes, PostgreSQL cancels the query with an error such as "canceling statement due to conflict with recovery". Raising the delay keeps the query alive but increases replication lag. The better fix is to send long reports to a dedicated replica and retry the query in the app.

## 146: How should a Node.js app handle lock and serialization errors?

Some errors are normal under load and should be retried, while others should fail fast. `40001` (serialization failure) and `40P01` (deadlock detected) are safe to retry with a new transaction. `55P03` (lock not available) comes from `lock_timeout` or `NOWAIT` and can be retried with a short back-off. Other codes, such as constraint violations, are bugs and should not be retried. Check `err.code` in the `pg` error object.

```javascript
const RETRYABLE = new Set(["40001", "40P01", "55P03"]);

function isRetryable(err) {
  return RETRYABLE.has(err.code);
}
```

## 147: A table with a working endpoint became slow after the data grew tenfold. What do you check?

Look at the plan first to see whether it changed from an index scan to a sequential scan, or whether a sort started spilling to disk. Check whether the table grew bloated, which shows up as high dead tuples and a large gap between table size and live data. Check whether the statistics are current, and whether the index still fits in memory. Then consider partitioning or a summary table if the query reads a large range every time. Each change should be tested on a copy with production-sized data.

## 148: A 500 GB table gets many updates and is slowing down. What is your plan?

First measure the bloat and the vacuum lag with `pgstattuple` and `pg_stat_user_tables`. Lower the fillfactor if updates do not change indexed columns, so HOT updates can work, and tune autovacuum for that table with smaller and more frequent runs. If the table is still bloated, remove the bloat online with `pg_repack`, which rebuilds the table with only short locks. For long-term growth, partition by time and move old data into partitions that can be dropped or archived. Keep the migration reversible and rehearse it on a copy.

## 149: How do you stop deadlocks in a batch update job?

A deadlock happens when two transactions lock the same rows in a different order. Sort the keys in the batch and lock them in that order, so every transaction takes the locks the same way. Keep each batch small and commit often, so a transaction holds locks for a short time. Log the `40P01` errors, retry the batch, and check `deadlock_timeout` if waits are long before a deadlock is detected.

```javascript
async function updateBalances(pool, changes) {
  const sorted = [...changes].sort((a, b) => a.accountId - b.accountId);
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    for (const c of sorted) {
      await client.query(
        "UPDATE accounts SET balance = balance + $2 WHERE id = $1",
        [c.accountId, c.amount],
      );
    }
    await client.query("COMMIT");
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release();
  }
}
```

## 150: Which PostgreSQL 18 features are worth testing before you upgrade a production system?

Test the features that change how the database behaves, not only the syntax. Async I/O with `io_method` can change latency for scans and vacuum, so compare a benchmark with `sync` and with `worker`. The B-tree skip scan can change which indexes the planner picks, so compare the top queries before and after. Virtual generated columns are now the default, so check any column that is read in a hot query, since it is computed on each read. Also check the `EXPLAIN ANALYZE` output, which now includes buffer counts by default, and any monitoring that parses it. Use `uuidv7()` for new keys only after you check the index sizes and the insert rate on a copy of your data.
