# Database Indexing and Transactions Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about database indexes, transactions, isolation levels and MVCC: 50 easy, 50 moderate and 50 advanced. Most answers use PostgreSQL and MySQL (InnoDB), and the examples use JavaScript and Node.js with the `pg` (node-postgres) and `mysql2` packages. Where a behavior differs between the two databases, the answer says so. The answers target PostgreSQL 18 and MySQL 8.4 LTS.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a database transaction?](#1-what-is-a-database-transaction)
- [2: What do the ACID properties mean?](#2-what-do-the-acid-properties-mean)
- [3: What is atomicity?](#3-what-is-atomicity)
- [4: What is consistency in ACID?](#4-what-is-consistency-in-acid)
- [5: What is isolation in ACID?](#5-what-is-isolation-in-acid)
- [6: What is durability?](#6-what-is-durability)
- [7: What is autocommit?](#7-what-is-autocommit)
- [8: How do you start, commit and roll back a transaction in SQL?](#8-how-do-you-start-commit-and-roll-back-a-transaction-in-sql)
- [9: How do you run a transaction with node-postgres?](#9-how-do-you-run-a-transaction-with-node-postgres)
- [10: Why must all queries in a transaction use the same client when you use a pool?](#10-why-must-all-queries-in-a-transaction-use-the-same-client-when-you-use-a-pool)
- [11: What is a database index?](#11-what-is-a-database-index)
- [12: What is a B-tree index?](#12-what-is-a-b-tree-index)
- [13: How do you create an index in PostgreSQL?](#13-how-do-you-create-an-index-in-postgresql)
- [14: What is a primary key, and does it create an index?](#14-what-is-a-primary-key-and-does-it-create-an-index)
- [15: What is a unique index?](#15-what-is-a-unique-index)
- [16: What is a composite index?](#16-what-is-a-composite-index)
- [17: What is the leftmost prefix rule?](#17-what-is-the-leftmost-prefix-rule)
- [18: What is a clustered index in InnoDB?](#18-what-is-a-clustered-index-in-innodb)
- [19: What is a covering index?](#19-what-is-a-covering-index)
- [20: What does EXPLAIN do?](#20-what-does-explain-do)
- [21: What is a sequential scan?](#21-what-is-a-sequential-scan)
- [22: What is the difference between an index scan and an index-only scan?](#22-what-is-the-difference-between-an-index-scan-and-an-index-only-scan)
- [23: What are the downsides of adding indexes?](#23-what-are-the-downsides-of-adding-indexes)
- [24: What is a dirty read?](#24-what-is-a-dirty-read)
- [25: What is a non-repeatable read?](#25-what-is-a-non-repeatable-read)
- [26: What is a phantom read?](#26-what-is-a-phantom-read)
- [27: What are the four SQL standard isolation levels?](#27-what-are-the-four-sql-standard-isolation-levels)
- [28: What is the default isolation level in PostgreSQL?](#28-what-is-the-default-isolation-level-in-postgresql)
- [29: What is the default isolation level in MySQL InnoDB?](#29-what-is-the-default-isolation-level-in-mysql-innodb)
- [30: What is a deadlock?](#30-what-is-a-deadlock)
- [31: What is a row lock?](#31-what-is-a-row-lock)
- [32: What is SELECT FOR UPDATE?](#32-what-is-select-for-update)
- [33: What is a lost update?](#33-what-is-a-lost-update)
- [34: What is MVCC?](#34-what-is-mvcc)
- [35: What is a rollback?](#35-what-is-a-rollback)
- [36: What is a savepoint?](#36-what-is-a-savepoint)
- [37: What is a partial index?](#37-what-is-a-partial-index)
- [38: What is a GIN index?](#38-what-is-a-gin-index)
- [39: What is a commit?](#39-what-is-a-commit)
- [40: Why is a long-running transaction a problem?](#40-why-is-a-long-running-transaction-a-problem)
- [41: What is VACUUM in PostgreSQL?](#41-what-is-vacuum-in-postgresql)
- [42: What is a dead tuple?](#42-what-is-a-dead-tuple)
- [43: Why does a function on an indexed column stop the index from being used?](#43-why-does-a-function-on-an-indexed-column-stop-the-index-from-being-used)
- [44: Can a LIKE search use an index?](#44-can-a-like-search-use-an-index)
- [45: What is the difference between a table lock and a row lock?](#45-what-is-the-difference-between-a-table-lock-and-a-row-lock)
- [46: Why does the connection pool size matter for transactions?](#46-why-does-the-connection-pool-size-matter-for-transactions)
- [47: What is a read-only transaction?](#47-what-is-a-read-only-transaction)
- [48: What error do you get when a unique constraint is violated?](#48-what-error-do-you-get-when-a-unique-constraint-is-violated)
- [49: What is an invisible index in MySQL?](#49-what-is-an-invisible-index-in-mysql)
- [50: How do you see the indexes on a table in PostgreSQL?](#50-how-do-you-see-the-indexes-on-a-table-in-postgresql)

### Moderate Questions (51-100)

- [51: How does a B-tree index make a lookup faster?](#51-how-does-a-b-tree-index-make-a-lookup-faster)
- [52: How does column order affect a composite index?](#52-how-does-column-order-affect-a-composite-index)
- [53: Why does the planner sometimes skip an index you expect it to use?](#53-why-does-the-planner-sometimes-skip-an-index-you-expect-it-to-use)
- [54: How does ANALYZE help the query planner?](#54-how-does-analyze-help-the-query-planner)
- [55: What is selectivity, and why does it matter for indexes?](#55-what-is-selectivity-and-why-does-it-matter-for-indexes)
- [56: Why is keyset pagination better than OFFSET for large tables?](#56-why-is-keyset-pagination-better-than-offset-for-large-tables)
- [57: How can an index help with ORDER BY?](#57-how-can-an-index-help-with-order-by)
- [58: How do you add an index to a busy PostgreSQL table without blocking writes?](#58-how-do-you-add-an-index-to-a-busy-postgresql-table-without-blocking-writes)
- [59: How do you change an index or column online in MySQL?](#59-how-do-you-change-an-index-or-column-online-in-mysql)
- [60: How do you enforce uniqueness only for active rows?](#60-how-do-you-enforce-uniqueness-only-for-active-rows)
- [61: What is an expression index?](#61-what-is-an-expression-index)
- [62: How do you index JSONB data in PostgreSQL?](#62-how-do-you-index-jsonb-data-in-postgresql)
- [63: How do you index full-text search in PostgreSQL?](#63-how-do-you-index-full-text-search-in-postgresql)
- [64: What is index bloat, and how do you fix it?](#64-what-is-index-bloat-and-how-do-you-fix-it)
- [65: How do you find unused indexes in PostgreSQL?](#65-how-do-you-find-unused-indexes-in-postgresql)
- [66: Why does a secondary index in InnoDB store the primary key?](#66-why-does-a-secondary-index-in-innodb-store-the-primary-key)
- [67: Why does the choice of primary key type affect index performance?](#67-why-does-the-choice-of-primary-key-type-affect-index-performance)
- [68: How do you retry a transaction that hits a deadlock in node-postgres?](#68-how-do-you-retry-a-transaction-that-hits-a-deadlock-in-node-postgres)
- [69: How do you avoid deadlocks when two transfers touch the same accounts?](#69-how-do-you-avoid-deadlocks-when-two-transfers-touch-the-same-accounts)
- [70: How do you avoid a lost update without locks?](#70-how-do-you-avoid-a-lost-update-without-locks)
- [71: What is optimistic locking?](#71-what-is-optimistic-locking)
- [72: When do you choose optimistic locking over pessimistic locking?](#72-when-do-you-choose-optimistic-locking-over-pessimistic-locking)
- [73: How does SKIP LOCKED help build a job queue?](#73-how-does-skip-locked-help-build-a-job-queue)
- [74: What do NOWAIT and lock_timeout do?](#74-what-do-nowait-and-lock_timeout-do)
- [75: How do you use a savepoint in node-postgres?](#75-how-do-you-use-a-savepoint-in-node-postgres)
- [76: How does READ COMMITTED work in PostgreSQL?](#76-how-does-read-committed-work-in-postgresql)
- [77: How does REPEATABLE READ work in PostgreSQL?](#77-how-does-repeatable-read-work-in-postgresql)
- [78: How does REPEATABLE READ work in MySQL InnoDB?](#78-how-does-repeatable-read-work-in-mysql-innodb)
- [79: What are gap locks and next-key locks in InnoDB?](#79-what-are-gap-locks-and-next-key-locks-in-innodb)
- [80: What does SERIALIZABLE do in PostgreSQL?](#80-what-does-serializable-do-in-postgresql)
- [81: How does SERIALIZABLE work in MySQL InnoDB?](#81-how-does-serializable-work-in-mysql-innodb)
- [82: What is write skew?](#82-what-is-write-skew)
- [83: Does REPEATABLE READ in PostgreSQL prevent phantom reads?](#83-does-repeatable-read-in-postgresql-prevent-phantom-reads)
- [84: How do you handle deadlocks in a busy app?](#84-how-do-you-handle-deadlocks-in-a-busy-app)
- [85: How do you find out why a deadlock happened?](#85-how-do-you-find-out-why-a-deadlock-happened)
- [86: What is the problem with idle in transaction sessions?](#86-what-is-the-problem-with-idle-in-transaction-sessions)
- [87: How do you set timeouts for queries in node-postgres?](#87-how-do-you-set-timeouts-for-queries-in-node-postgres)
- [88: How do you choose the pool size for transactions?](#88-how-do-you-choose-the-pool-size-for-transactions)
- [89: What are advisory locks?](#89-what-are-advisory-locks)
- [90: How do you set the isolation level for one transaction in node-postgres?](#90-how-do-you-set-the-isolation-level-for-one-transaction-in-node-postgres)
- [91: How do you use a read-only transaction for a report?](#91-how-do-you-use-a-read-only-transaction-for-a-report)
- [92: What is a two-phase commit?](#92-what-is-a-two-phase-commit)
- [93: How do you use a unique index to make a request safe to retry?](#93-how-do-you-use-a-unique-index-to-make-a-request-safe-to-retry)
- [94: What is the outbox pattern?](#94-what-is-the-outbox-pattern)
- [95: How do you run a transaction with mysql2?](#95-how-do-you-run-a-transaction-with-mysql2)
- [96: How do you insert a row or update it if it exists in PostgreSQL?](#96-how-do-you-insert-a-row-or-update-it-if-it-exists-in-postgresql)
- [97: How is an upsert written in MySQL?](#97-how-is-an-upsert-written-in-mysql)
- [98: How do you read the output of EXPLAIN ANALYZE?](#98-how-do-you-read-the-output-of-explain-analyze)
- [99: Why is an index on a boolean column often useless?](#99-why-is-an-index-on-a-boolean-column-often-useless)
- [100: Why should foreign key columns usually have an index?](#100-why-should-foreign-key-columns-usually-have-an-index)

### Advanced Questions (101-150)

- [101: How does PostgreSQL store row versions for MVCC?](#101-how-does-postgresql-store-row-versions-for-mvcc)
- [102: What are the visibility rules for a snapshot in PostgreSQL?](#102-what-are-the-visibility-rules-for-a-snapshot-in-postgresql)
- [103: How does InnoDB keep old versions for consistent reads?](#103-how-does-innodb-keep-old-versions-for-consistent-reads)
- [104: What is a HOT update in PostgreSQL?](#104-what-is-a-hot-update-in-postgresql)
- [105: What is transaction ID wraparound?](#105-what-is-transaction-id-wraparound)
- [106: Why does a long transaction cause table bloat in MySQL?](#106-why-does-a-long-transaction-cause-table-bloat-in-mysql)
- [107: How does the visibility map make index-only scans possible?](#107-how-does-the-visibility-map-make-index-only-scans-possible)
- [108: How does PostgreSQL make commits durable?](#108-how-does-postgresql-make-commits-durable)
- [109: What does innodb_flush_log_at_trx_commit control?](#109-what-does-innodb_flush_log_at_trx_commit-control)
- [110: How does crash recovery work in PostgreSQL?](#110-how-does-crash-recovery-work-in-postgresql)
- [111: What is the buffer pool in InnoDB?](#111-what-is-the-buffer-pool-in-innodb)
- [112: How does PostgreSQL store row locks, compared with a lock manager?](#112-how-does-postgresql-store-row-locks-compared-with-a-lock-manager)
- [113: What are predicate locks in SERIALIZABLE?](#113-what-are-predicate-locks-in-serializable)
- [114: How do random primary keys affect B-tree page splits?](#114-how-do-random-primary-keys-affect-b-tree-page-splits)
- [115: What is the fillfactor on an index?](#115-what-is-the-fillfactor-on-an-index)
- [116: When is a B-tree index a poor choice compared with other index types?](#116-when-is-a-b-tree-index-a-poor-choice-compared-with-other-index-types)
- [117: What is a BRIN index?](#117-what-is-a-brin-index)
- [118: Are hash indexes safe to use in PostgreSQL?](#118-are-hash-indexes-safe-to-use-in-postgresql)
- [119: How does INCLUDE help an index-only scan?](#119-how-does-include-help-an-index-only-scan)
- [120: How does PostgreSQL combine two indexes in one query?](#120-how-does-postgresql-combine-two-indexes-in-one-query)
- [121: Why do SSD servers need a lower random_page_cost?](#121-why-do-ssd-servers-need-a-lower-random_page_cost)
- [122: How do prepared statements affect the query plan?](#122-how-do-prepared-statements-affect-the-query-plan)
- [123: What join algorithms does PostgreSQL use, and what index helps each one?](#123-what-join-algorithms-does-postgresql-use-and-what-index-helps-each-one)
- [124: What are extended statistics?](#124-what-are-extended-statistics)
- [125: How do you make a LIKE search with a leading wildcard fast?](#125-how-do-you-make-a-like-search-with-a-leading-wildcard-fast)
- [126: How do you design indexes for a multi-tenant table?](#126-how-do-you-design-indexes-for-a-multi-tenant-table)
- [127: How does partitioning change index use?](#127-how-does-partitioning-change-index-use)
- [128: What is the main challenge with transactions across shards?](#128-what-is-the-main-challenge-with-transactions-across-shards)
- [129: When do you use a saga instead of a distributed transaction?](#129-when-do-you-use-a-saga-instead-of-a-distributed-transaction)
- [130: How do you pick an isolation level for a high-traffic app?](#130-how-do-you-pick-an-isolation-level-for-a-high-traffic-app)
- [131: Why can an INSERT cause a deadlock in MySQL?](#131-why-can-an-insert-cause-a-deadlock-in-mysql)
- [132: How do you retry a SERIALIZABLE transaction with backoff?](#132-how-do-you-retry-a-serializable-transaction-with-backoff)
- [133: How do you design a seat booking that does not sell the same seat twice?](#133-how-do-you-design-a-seat-booking-that-does-not-sell-the-same-seat-twice)
- [134: How do you avoid overselling stock with concurrent orders?](#134-how-do-you-avoid-overselling-stock-with-concurrent-orders)
- [135: What is the lock queue problem during a schema change in PostgreSQL?](#135-what-is-the-lock-queue-problem-during-a-schema-change-in-postgresql)
- [136: How do you add a foreign key to a large table without a long lock?](#136-how-do-you-add-a-foreign-key-to-a-large-table-without-a-long-lock)
- [137: Why might a read from a replica show old data?](#137-why-might-a-read-from-a-replica-show-old-data)
- [138: Why can a long query on a replica get canceled?](#138-why-can-a-long-query-on-a-replica-get-canceled)
- [139: What goes wrong when PgBouncer runs in transaction pooling mode?](#139-what-goes-wrong-when-pgbouncer-runs-in-transaction-pooling-mode)
- [140: Are sequences rolled back when a transaction fails?](#140-are-sequences-rolled-back-when-a-transaction-fails)
- [141: Why do foreign key checks take locks on the parent row?](#141-why-do-foreign-key-checks-take-locks-on-the-parent-row)
- [142: How do you find slow queries in PostgreSQL?](#142-how-do-you-find-slow-queries-in-postgresql)
- [143: How do you read a bad row estimate in EXPLAIN ANALYZE?](#143-how-do-you-read-a-bad-row-estimate-in-explain-analyze)
- [144: How do you test that a transaction is safe under concurrency?](#144-how-do-you-test-that-a-transaction-is-safe-under-concurrency)
- [145: How do you reduce lock contention on a hot counter row?](#145-how-do-you-reduce-lock-contention-on-a-hot-counter-row)
- [146: Should you use UUIDv4 or UUIDv7 for primary keys?](#146-should-you-use-uuidv4-or-uuidv7-for-primary-keys)
- [147: What does a payment double-charge bug look like, and how do you fix it?](#147-what-does-a-payment-double-charge-bug-look-like-and-how-do-you-fix-it)
- [148: How do you migrate a MySQL app to PostgreSQL without changing its behavior?](#148-how-do-you-migrate-a-mysql-app-to-postgresql-without-changing-its-behavior)
- [149: Why does an UPDATE that touches no rows still cost something?](#149-why-does-an-update-that-touches-no-rows-still-cost-something)
- [150: How do you design an inventory decrement that is safe under load?](#150-how-do-you-design-an-inventory-decrement-that-is-safe-under-load)

---

# Easy Questions (1-50)

## 1: What is a database transaction?

A transaction is a group of database statements that run as one unit. Either all of the statements take effect, or none of them do. Transactions are how a database keeps data correct when several changes must happen together, such as moving money from one account to another.

## 2: What do the ACID properties mean?

ACID stands for atomicity, consistency, isolation and durability. Atomicity means all or nothing. Consistency means a transaction moves the data from one valid state to another valid state. Isolation means concurrent transactions do not interfere with each other in unwanted ways. Durability means committed data survives a crash.

## 3: What is atomicity?

Atomicity means that every statement in a transaction is applied, or none of them are. If an error happens halfway through, the database rolls back the earlier statements. A bank transfer that debits one account but fails before crediting the other account leaves both balances unchanged.

## 4: What is consistency in ACID?

Consistency means the database moves from one valid state to another. Valid means the rules you defined still hold, such as foreign keys, unique constraints and check constraints. The database enforces these rules, but your application logic must also make sure a transaction does the right thing.

## 5: What is isolation in ACID?

Isolation controls what one transaction can see of changes made by other transactions that run at the same time. Stronger isolation prevents more anomalies, but it usually costs more locking or more retries. The isolation level is the setting that chooses this trade-off.

## 6: What is durability?

Durability means that once a commit returns successfully, the change is saved to disk and will not be lost, even if the server crashes right after. Databases do this with a write-ahead log (WAL), which is written to disk before the data pages are changed.

## 7: What is autocommit?

Autocommit means each statement runs in its own transaction, and the database commits it right away. Most client libraries turn autocommit on by default. To group several statements together, you start a transaction yourself with BEGIN, and then end it with COMMIT or ROLLBACK.

## 8: How do you start, commit and roll back a transaction in SQL?

Use BEGIN to start a transaction, COMMIT to save it, and ROLLBACK to undo it. In PostgreSQL, START TRANSACTION also works. In MySQL, START TRANSACTION is the usual form.

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

## 9: How do you run a transaction with node-postgres?

Get one client from the pool, run BEGIN, run your queries on that same client, then COMMIT. If anything throws, run ROLLBACK. Always release the client in a finally block.

```js
import pg from "pg";

const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });

async function transfer(fromId, toId, amount) {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    await client.query(
      "UPDATE accounts SET balance = balance - $1 WHERE id = $2",
      [amount, fromId],
    );
    await client.query(
      "UPDATE accounts SET balance = balance + $1 WHERE id = $2",
      [amount, toId],
    );
    await client.query("COMMIT");
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release();
  }
}
```

## 10: Why must all queries in a transaction use the same client when you use a pool?

A pool gives each call to pool.query a connection that may be different from the last one. A transaction only exists on one connection. If you run BEGIN on one connection and the UPDATE on another, the UPDATE runs outside the transaction and is committed on its own. Get one client with pool.connect(), use it for every statement in the transaction, and release it at the end.

## 11: What is a database index?

An index is a separate data structure that lets the database find rows without reading the whole table. It works like the index at the back of a book. It speeds up reads that filter or sort on the indexed columns, but it makes writes a little slower, because every index must be updated too.

## 12: What is a B-tree index?

A B-tree is a balanced tree of sorted keys. Each node holds many keys, so the tree stays shallow, usually 3 or 4 levels for millions of rows. A lookup takes a few page reads instead of a full table scan. B-tree is the default index type in PostgreSQL and MySQL InnoDB, and it works for equality checks, range checks and sorting.

## 13: How do you create an index in PostgreSQL?

Use CREATE INDEX with the table name and the columns. The name is optional, but a clear name helps later.

```sql
CREATE INDEX idx_orders_customer_id ON orders (customer_id);
```

In MySQL, the same statement works. You can also use ALTER TABLE ... ADD INDEX.

## 14: What is a primary key, and does it create an index?

A primary key uniquely identifies each row and cannot contain NULL. Both PostgreSQL and MySQL create a unique index for the primary key automatically. In InnoDB, the primary key is also the clustered index, which means the table rows are stored in the order of the primary key.

## 15: What is a unique index?

A unique index makes sure no two rows have the same value in the indexed columns. The database checks this on every insert and update. A unique constraint creates a unique index behind the scenes, so you get both the rule and the fast lookup.

## 16: What is a composite index?

A composite index covers more than one column, such as (last_name, first_name). It helps queries that filter on all of the columns, or on the first ones in the list. The column order matters, so put the columns that you filter with equals first.

## 17: What is the leftmost prefix rule?

A composite index on (a, b, c) can be used for a filter on a, on a and b, or on a, b and c. It cannot be used efficiently for a filter on b alone or on c alone. The index is sorted by a first, then by b inside each a, so a search that skips a cannot use the sort order.

## 18: What is a clustered index in InnoDB?

In InnoDB, the clustered index is the primary key index. The leaf pages of that index hold the full row. Because of this, a lookup by primary key reads the row directly. Secondary indexes store the primary key value, not a pointer to the row, so a short primary key keeps every secondary index smaller.

## 19: What is a covering index?

A covering index contains every column that a query needs, so the database can answer the query from the index alone without reading the table. In PostgreSQL, you can add extra columns with INCLUDE. Index-only scans still need the visibility map to be up to date, so run VACUUM on busy tables.

## 20: What does EXPLAIN do?

EXPLAIN shows the plan the database will use for a query, without running it. EXPLAIN ANALYZE runs the query and shows the real row counts and timings next to the estimates. Use it to check whether your index is used.

```sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 42;
```

## 21: What is a sequential scan?

A sequential scan reads every row of the table, in order, and checks each row against the filter. It is fast for small tables and for queries that return a large part of the table. For a filter that matches a few rows in a big table, a sequential scan is slow, and an index is better.

## 22: What is the difference between an index scan and an index-only scan?

An index scan uses the index to find the matching row locations, then reads each row from the table. An index-only scan reads only the index, because all the needed columns are in it. An index-only scan is faster when the visibility map says the pages have no recent changes. PostgreSQL checks row visibility, and MySQL does not use visibility maps in this way.

## 23: What are the downsides of adding indexes?

Each index takes disk space and memory. Every insert, update and delete must also update each index on the table, which slows down writes. Too many indexes also make the query planner do more work and can hide the best index. Add indexes for the queries you run often, and remove the ones you never use.

## 24: What is a dirty read?

A dirty read happens when a transaction reads data that another transaction has changed but not yet committed. If that other transaction rolls back, the first transaction has read data that never really existed. PostgreSQL never allows dirty reads, even at the lowest isolation level. MySQL InnoDB only allows them at READ UNCOMMITTED.

## 25: What is a non-repeatable read?

A non-repeatable read happens when a transaction reads the same row twice and gets different values, because another transaction changed and committed the row in between. READ COMMITTED allows this. REPEATABLE READ and stronger levels prevent it.

## 26: What is a phantom read?

A phantom read happens when a transaction runs the same query twice and gets a different set of rows, because another transaction inserted or deleted rows that match the filter and committed. The rows that already existed did not change, but new rows appeared. SERIALIZABLE prevents phantoms. In MySQL, REPEATABLE READ prevents them for locking reads too, using gap locks.

## 27: What are the four SQL standard isolation levels?

They are READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ and SERIALIZABLE. Each level allows fewer anomalies than the one before it. The standard lists which anomalies each level allows, but the actual behavior depends on the database.

## 28: What is the default isolation level in PostgreSQL?

The default is READ COMMITTED. Each statement in the transaction sees data that was committed before that statement started. You can change it for one transaction with SET TRANSACTION ISOLATION LEVEL, or for a session or the whole server with a setting.

## 29: What is the default isolation level in MySQL InnoDB?

The default is REPEATABLE READ. A consistent read in the transaction uses the snapshot taken at the first read, so repeated plain SELECT statements return the same rows. You can change the level with SET TRANSACTION ISOLATION LEVEL or with the transaction-isolation server option.

## 30: What is a deadlock?

A deadlock happens when two or more transactions each wait for a lock that the other one holds. None of them can move forward. The database detects this, picks one transaction as the victim, and rolls it back with an error. Your code should catch that error and retry the transaction.

## 31: What is a row lock?

A row lock stops other transactions from changing or locking the same row until the lock is released. It is released when the transaction commits or rolls back. Updates and deletes take row locks automatically. Other transactions can still work on other rows in the same table.

## 32: What is SELECT FOR UPDATE?

SELECT FOR UPDATE reads rows and locks them, so other transactions cannot update or lock them until your transaction ends. It is used to stop a lost update when you read a value, compute a new value in your code, and then write it back.

```js
await client.query("BEGIN");
const { rows } = await client.query(
  "SELECT balance FROM accounts WHERE id = $1 FOR UPDATE",
  [1],
);
// compute the new balance in code, then write it
await client.query("UPDATE accounts SET balance = $1 WHERE id = $2", [
  rows[0].balance - 50,
  1,
]);
await client.query("COMMIT");
```

## 33: What is a lost update?

A lost update happens when two transactions read the same value, each computes a new value, and each writes it back. The second write overwrites the first, so one change is lost. Avoid it with an atomic update such as balance = balance - 50, with SELECT FOR UPDATE, or with a version column.

## 34: What is MVCC?

MVCC means multi-version concurrency control. The database keeps more than one version of a row. When you update a row, the old version stays visible to transactions that started before the update, and the new version is visible to later transactions. Readers do not block writers, and writers do not block readers in most cases. PostgreSQL and InnoDB both use MVCC.

## 35: What is a rollback?

A rollback undoes all the changes made in the current transaction and ends it. Use ROLLBACK when an error happens or when a check fails. After a rollback, the database looks as it did before the transaction started.

## 36: What is a savepoint?

A savepoint is a named point inside a transaction. You can roll back to the savepoint without rolling back the whole transaction. This is useful when one step can fail, but the rest of the work should still be kept.

```sql
BEGIN;
INSERT INTO users (email) VALUES ('a@example.com');
SAVEPOINT before_profile;
INSERT INTO profiles (user_id) VALUES (999);
ROLLBACK TO SAVEPOINT before_profile;
COMMIT;
```

## 37: What is a partial index?

A partial index covers only the rows that match a WHERE clause. It is smaller than a full index and faster to update. For example, if most orders are archived and you only query open orders, an index on open orders is enough. PostgreSQL supports partial indexes. MySQL does not.

```sql
CREATE INDEX idx_open_orders ON orders (created_at) WHERE status = 'open';
```

## 38: What is a GIN index?

GIN stands for generalized inverted index. It is used for values that hold many items, such as arrays, JSONB documents and full-text search vectors. It maps each item to the rows that contain it. GIN lookups are fast, but writes are slower than with a B-tree.

## 39: What is a commit?

A commit makes all the changes of a transaction permanent and visible to other transactions that start after it. After COMMIT returns, the change is durable. If the server crashes before the commit is written to the log, the transaction is rolled back on restart.

## 40: Why is a long-running transaction a problem?

A long transaction keeps its locks for longer, so other transactions wait more. It also keeps old row versions alive, because the database must keep them for the snapshot. This makes tables and indexes grow, and it stops VACUUM in PostgreSQL from cleaning up. Keep transactions short, and do not wait for user input or network calls inside them.

## 41: What is VACUUM in PostgreSQL?

VACUUM removes dead row versions, which are old versions that no transaction can see anymore. It also updates the visibility map and the free space map, and it protects against transaction ID wraparound. Autovacuum runs VACUUM in the background, so you usually do not need to run it by hand.

## 42: What is a dead tuple?

In PostgreSQL, an UPDATE writes a new version of the row and marks the old version as dead once no transaction needs it. A DELETE marks the row as dead too. Dead tuples take up space until VACUUM removes them. Many dead tuples make a table bigger and slower to scan.

## 43: Why does a function on an indexed column stop the index from being used?

An index stores the raw column values. A filter such as WHERE LOWER(email) = 'a@example.com' asks for a value the index does not hold, so the database cannot search the index for it. Either rewrite the query so the column is compared on its own, or create an index on the expression.

```sql
CREATE INDEX idx_users_lower_email ON users (LOWER(email));
```

## 44: Can a LIKE search use an index?

A LIKE with a fixed prefix, such as LIKE 'abc%', can use a B-tree index, but only with the right collation. In PostgreSQL, a text index with the C collation or the text_pattern_ops operator class works for prefix search. A pattern that starts with a wildcard, such as LIKE '%abc%', cannot use a normal B-tree index. For that, use the pg_trgm extension with a GIN index.

## 45: What is the difference between a table lock and a row lock?

A table lock blocks other transactions from using the whole table, or part of its operations. A row lock only blocks other transactions from changing the same rows. Normal DML such as UPDATE takes row locks plus a light table lock. DDL such as ALTER TABLE can take a strong table lock that blocks all reads and writes.

## 46: Why does the connection pool size matter for transactions?

Each open transaction holds one connection until it ends. If all connections are busy in long transactions, new requests wait for a free connection. A pool that is too large can overload the database with too many active transactions. Keep transactions short so the pool is used well.

## 47: What is a read-only transaction?

A read-only transaction cannot write data. It is useful for reports and reads that must see one consistent view of the data. In PostgreSQL, you start it with BEGIN READ ONLY. In MySQL, use START TRANSACTION READ ONLY.

## 48: What error do you get when a unique constraint is violated?

PostgreSQL returns an error with the SQLSTATE code 23505. In node-postgres, the error object has code set to '23505'. MySQL returns ER_DUP_ENTRY with errno 1062 when using mysql2.

```js
try {
  await pool.query("INSERT INTO users (email) VALUES ($1)", ["a@example.com"]);
} catch (err) {
  if (err.code === "23505") {
    // the email already exists
  }
  throw err;
}
```

## 49: What is an invisible index in MySQL?

An invisible index is kept up to date, but the optimizer does not use it. You can use it to test what happens when an index is removed, without dropping it. If the queries get slower, make the index visible again. It was added in MySQL 8.0.

```sql
ALTER TABLE orders ALTER INDEX idx_customer INVISIBLE;
```

## 50: How do you see the indexes on a table in PostgreSQL?

Use the \d command in psql, which shows the columns, indexes and constraints. From a program, query the pg_indexes view.

```sql
SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'orders';
```

---

# Moderate Questions (51-100)

## 51: How does a B-tree index make a lookup faster?

Without an index, the database reads every row, so the cost grows with the table size. A B-tree lookup walks down a few levels of sorted pages, so the cost grows with the logarithm of the row count. A table with 10 million rows usually needs only 3 or 4 page reads to find one key through the index, plus one read to fetch the row.

## 52: How does column order affect a composite index?

Put the column that you filter with equality first, and the column that you filter with a range or sort on last. For a query such as WHERE tenant_id = 5 AND created_at > '2026-01-01' ORDER BY created_at, the index (tenant_id, created_at) works well. The index (created_at, tenant_id) cannot narrow the range by tenant first.

## 53: Why does the planner sometimes skip an index you expect it to use?

The planner chooses the plan with the lowest estimated cost. If the query returns a large share of the table, a sequential scan can be cheaper than many random reads through the index. Stale statistics, a function on the column, a type mismatch such as comparing an integer column to a text value, or a small table can also make the planner skip the index.

## 54: How does ANALYZE help the query planner?

ANALYZE collects statistics about the values in each column, such as the number of distinct values and the most common values. The planner uses these statistics to estimate how many rows a filter returns. Bad estimates lead to bad plans. PostgreSQL runs autoanalyze in the background, but you can run ANALYZE after a large data load.

```sql
ANALYZE orders;
```

## 55: What is selectivity, and why does it matter for indexes?

Selectivity is the share of rows that a filter matches. A filter that matches 0.1 percent of rows is very selective, and an index on it helps a lot. A filter on a boolean column that matches half the rows is not selective, and the planner often skips the index. Indexes help most when the filter is selective.

## 56: Why is keyset pagination better than OFFSET for large tables?

OFFSET 100000 makes the database read and skip 100000 rows before it returns the page, so later pages get slower. Keyset pagination remembers the last key from the previous page and asks for the rows after it. With an index on the sort key, each page costs about the same.

```sql
SELECT id, created_at FROM posts
WHERE (created_at, id) < ($1, $2)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

## 57: How can an index help with ORDER BY?

A B-tree index is sorted, so the database can read rows in index order and skip the sort step. This is very useful with LIMIT, because the database stops after the first rows it needs. The index must match the sort direction and columns, or be scanned in reverse. Check with EXPLAIN that there is no Sort node in the plan.

## 58: How do you add an index to a busy PostgreSQL table without blocking writes?

Use CREATE INDEX CONCURRENTLY. A normal CREATE INDEX blocks writes to the table while it runs. The concurrent form builds the index in the background, but it takes longer and cannot run inside a transaction block. If it fails, it leaves an invalid index that you must drop.

```sql
CREATE INDEX CONCURRENTLY idx_orders_status ON orders (status);
```

## 59: How do you change an index or column online in MySQL?

Use ALTER TABLE with ALGORITHM=INPLACE and LOCK=NONE, when the operation supports them. Adding a secondary index is usually an online operation in InnoDB, so reads and writes can continue. You can ask for the algorithm and lock explicitly, and MySQL returns an error if it cannot honor the request.

```sql
ALTER TABLE orders ADD INDEX idx_status (status), ALGORITHM=INPLACE, LOCK=NONE;
```

## 60: How do you enforce uniqueness only for active rows?

Use a partial unique index. It applies the unique rule only to rows that match the WHERE clause. For example, an email can be used again after the user is soft deleted, but it must be unique among active users. PostgreSQL supports this. MySQL does not support partial indexes, so you need a generated column or another approach there.

```sql
CREATE UNIQUE INDEX uniq_active_email ON users (email) WHERE deleted_at IS NULL;
```

## 61: What is an expression index?

An expression index stores the result of a function or expression for each row. The query must use the same expression to use the index. MySQL 8.0.13 and later support the same idea with functional key parts.

```sql
CREATE INDEX idx_users_lower_email ON users (LOWER(email));
SELECT id FROM users WHERE LOWER(email) = $1;
```

## 62: How do you index JSONB data in PostgreSQL?

Create a GIN index on the JSONB column. It speeds up containment checks with the @> operator. The jsonb_path_ops operator class is smaller and faster for @> only, but it does not support the ? key-exists operator.

```sql
CREATE INDEX idx_events_payload ON events USING GIN (payload jsonb_path_ops);
SELECT id FROM events WHERE payload @> '{"type": "signup"}';
```

## 63: How do you index full-text search in PostgreSQL?

Store a tsvector value for each row, or build one in an expression, and create a GIN index on it. The query uses the @@ operator with a tsquery. Store the vector in a column and update it with a trigger, or use a generated column, so the index stays in sync.

```sql
CREATE INDEX idx_articles_search ON articles USING GIN (to_tsvector('english', body));
SELECT id FROM articles WHERE to_tsvector('english', body) @@ to_tsquery('english', 'index & database');
```

## 64: What is index bloat, and how do you fix it?

Index bloat is wasted space in an index, caused by many updates and deletes that leave empty or half-empty pages. Bloated indexes are bigger and slower to read. In PostgreSQL 12 and later, REINDEX CONCURRENTLY rebuilds an index without blocking writes.

```sql
REINDEX INDEX CONCURRENTLY idx_orders_status;
```

## 65: How do you find unused indexes in PostgreSQL?

The pg_stat_user_indexes view counts how many times each index was scanned since the statistics were last reset. An index with idx_scan = 0 over a long period is a candidate for removal. Check that it is not used for a primary key, a unique constraint or a foreign key check before you drop it.

```sql
SELECT relname, indexrelname, idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY relname;
```

## 66: Why does a secondary index in InnoDB store the primary key?

A secondary index in InnoDB stores the indexed columns and the primary key value, not a pointer to the row. To read a full row through a secondary index, InnoDB uses the primary key to look up the row in the clustered index. This is why a long primary key makes every secondary index bigger.

## 67: Why does the choice of primary key type affect index performance?

In InnoDB, a random primary key, such as a UUIDv4, inserts rows at random places in the B-tree. This causes many page splits and fragmented pages. A sequential key, such as an auto-increment integer or a time-ordered UUID like UUIDv7, inserts at the end and keeps pages full. PostgreSQL 18 has a built-in uuidv7() function for time-ordered keys.

## 68: How do you retry a transaction that hits a deadlock in node-postgres?

Catch the error with the code 40P01, which is the deadlock SQLSTATE, and run the whole transaction again. Limit the number of tries and wait a short random time between tries.

```js
async function withRetry(fn, maxTries = 3) {
  for (let attempt = 1; ; attempt++) {
    try {
      return await fn();
    } catch (err) {
      const retryable = err.code === "40P01" || err.code === "40001";
      if (!retryable || attempt >= maxTries) throw err;
      await new Promise((r) =>
        setTimeout(r, 50 * attempt + Math.random() * 50),
      );
    }
  }
}
```

## 69: How do you avoid deadlocks when two transfers touch the same accounts?

Lock the rows in a fixed order, such as ascending id, in every transaction. If every transaction takes locks in the same order, no cycle can form. The transfer locks both accounts with SELECT FOR UPDATE, sorted by id, before it changes any balance.

```js
async function transferSafe(client, fromId, toId, amount) {
  const [first, second] = [fromId, toId].sort((a, b) => a - b);
  await client.query(
    "SELECT id FROM accounts WHERE id = ANY($1) ORDER BY id FOR UPDATE",
    [[first, second]],
  );
  await client.query(
    "UPDATE accounts SET balance = balance - $1 WHERE id = $2",
    [amount, fromId],
  );
  await client.query(
    "UPDATE accounts SET balance = balance + $1 WHERE id = $2",
    [amount, toId],
  );
}
```

## 70: How do you avoid a lost update without locks?

Use one atomic UPDATE that computes the new value in the database. The row is locked for the length of that statement, so two concurrent updates cannot both read the old value. Add a check in the WHERE clause when a value must not go below zero.

```sql
UPDATE accounts SET balance = balance - 50 WHERE id = 1 AND balance >= 50;
```

If the statement affects zero rows, the balance was too low.

## 71: What is optimistic locking?

Optimistic locking adds a version column to a row. You read the row with its version, and the UPDATE only applies if the version has not changed. If the update affects zero rows, another transaction changed the row first, so your code reads again and retries. No row lock is held while the user thinks or the app does work.

```sql
UPDATE products SET stock = $1, version = version + 1
WHERE id = $2 AND version = $3;
```

## 72: When do you choose optimistic locking over pessimistic locking?

Choose optimistic locking when conflicts are rare, and when the time between the read and the write is long, such as a form that a user edits. Choose pessimistic locking, which is SELECT FOR UPDATE, when conflicts are common or a retry is expensive, such as a seat or stock reservation during a sale.

## 73: How does SKIP LOCKED help build a job queue?

SKIP LOCKED tells a query to skip rows that another transaction has already locked, instead of waiting for them. Several workers can each take a different job from the same table without blocking each other.

```sql
SELECT id, payload FROM jobs
WHERE status = 'queued'
ORDER BY id
LIMIT 1
FOR UPDATE SKIP LOCKED;
```

PostgreSQL 9.5 and later and MySQL 8.0 and later support this clause.

## 74: What do NOWAIT and lock_timeout do?

NOWAIT makes a locking query fail at once if the row is locked, instead of waiting. The error code is 55P03 in PostgreSQL. lock_timeout sets a general maximum wait time for any lock in the session or transaction. In MySQL, innodb_lock_wait_timeout sets the wait time for InnoDB row locks.

```js
await client.query("SET LOCAL lock_timeout = '2s'");
```

## 75: How do you use a savepoint in node-postgres?

Run SAVEPOINT with a name, then ROLLBACK TO SAVEPOINT if the step fails, then keep going. Run RELEASE SAVEPOINT when the step succeeds and you no longer need it. All of this runs on the same client that holds the transaction.

```js
await client.query("BEGIN");
await client.query("INSERT INTO users (email) VALUES ($1)", ["a@example.com"]);
await client.query("SAVEPOINT profile");
try {
  await client.query("INSERT INTO profiles (user_id) VALUES ($1)", [999999]);
  await client.query("RELEASE SAVEPOINT profile");
} catch (err) {
  await client.query("ROLLBACK TO SAVEPOINT profile");
}
await client.query("COMMIT");
```

## 76: How does READ COMMITTED work in PostgreSQL?

Each statement in the transaction takes a new snapshot when it starts. It sees rows committed before the statement began. If another transaction commits a change between two of your statements, the second statement sees the change. Two reads in one transaction can return different values.

## 77: How does REPEATABLE READ work in PostgreSQL?

The whole transaction uses one snapshot, taken at the first query. It sees the same rows for every read. If it tries to update a row that another transaction changed and committed after its snapshot, PostgreSQL raises a serialization failure with the code 40001. The app must retry the transaction.

## 78: How does REPEATABLE READ work in MySQL InnoDB?

A consistent read uses a snapshot that is taken at the first read in the transaction. Plain SELECT statements read old versions from the undo log when needed. Locking reads, such as SELECT FOR UPDATE and UPDATE, read the latest committed version and use locks. The mix of snapshot reads and locking reads can surprise developers, so check which one your query does.

## 79: What are gap locks and next-key locks in InnoDB?

A gap lock locks the space between index records, so other transactions cannot insert a new row into that range. A next-key lock is a row lock plus the gap before it. InnoDB uses next-key locks in REPEATABLE READ for locking reads and updates, which prevents phantom rows in that range.

## 80: What does SERIALIZABLE do in PostgreSQL?

SERIALIZABLE makes the result of concurrent transactions match some one-at-a-time order. PostgreSQL uses serializable snapshot isolation, which tracks read and write dependencies without blocking most reads. When it finds a dangerous pattern, it aborts one transaction with error 40001. Your code must retry those transactions.

```js
await client.query("BEGIN ISOLATION LEVEL SERIALIZABLE");
```

## 81: How does SERIALIZABLE work in MySQL InnoDB?

In InnoDB, SERIALIZABLE turns plain SELECT statements into locking reads, which takes shared locks on the rows and gaps they read. Other transactions then wait or get a deadlock error. It is safe, but it reduces concurrency a lot, so most teams use REPEATABLE READ with explicit locks instead.

## 82: What is write skew?

Write skew happens when two transactions read the same set of rows, each checks a rule on that set, and each writes a different row. Neither write conflicts with the other on the same row, so snapshot isolation allows both. A common example is a hospital rule that at least one doctor must be on call. Two doctors go off call at the same time, and both transactions pass their check.

## 83: Does REPEATABLE READ in PostgreSQL prevent phantom reads?

Yes. Because the transaction uses a single snapshot, new rows committed by other transactions are not visible to it. It can still suffer from write skew, which SERIALIZABLE prevents.

## 84: How do you handle deadlocks in a busy app?

Keep transactions short, lock rows in a consistent order, and avoid user input or network calls inside a transaction. Add the right indexes, so the locking statements touch fewer rows. Catch the deadlock error, which is 40P01 in PostgreSQL and 1213 in MySQL, and retry the transaction.

## 85: How do you find out why a deadlock happened?

In PostgreSQL, the server log shows the processes and queries involved in each deadlock when log_lock_waits is on. In MySQL, run SHOW ENGINE INNODB STATUS, which prints the last deadlock with the locks each transaction held and waited for. Use these details to fix the order of statements in your code.

## 86: What is the problem with idle in transaction sessions?

A session that opened a transaction and then sits idle still holds its locks and its snapshot. This blocks other writers and stops VACUUM from cleaning old row versions. Often this happens when app code opens a transaction and then waits for an HTTP call. Set idle_in_transaction_session_timeout in PostgreSQL to end these sessions automatically.

## 87: How do you set timeouts for queries in node-postgres?

Set statement_timeout and lock_timeout for the session or for one transaction with SET LOCAL. SET LOCAL resets when the transaction ends, so it does not leak into the pool. You can also pass query_timeout when you create the pool.

```js
const client = await pool.connect();
try {
  await client.query("BEGIN");
  await client.query("SET LOCAL statement_timeout = '5s'");
  // queries here
  await client.query("COMMIT");
} finally {
  client.release();
}
```

## 88: How do you choose the pool size for transactions?

A common starting point is a small pool, such as 10 connections per app instance. More connections do not make the database faster once the CPU or disk is busy. Measure the time spent waiting for a connection, and tune the pool size to keep that time low. A pooler like PgBouncer helps when many app instances share one database.

## 89: What are advisory locks?

An advisory lock is a lock that your app names, not the database. PostgreSQL gives you functions such as pg_advisory_xact_lock(key), which waits for the lock and releases it when the transaction ends. Use them to stop two jobs from running the same work at the same time, when no table row is a good lock target.

```js
await client.query("BEGIN");
await client.query("SELECT pg_advisory_xact_lock($1)", [42]);
// only one transaction with key 42 runs this block at a time
await client.query("COMMIT");
```

## 90: How do you set the isolation level for one transaction in node-postgres?

Pass the level to BEGIN, or run SET TRANSACTION right after BEGIN, before any query that reads or writes data.

```js
await client.query("BEGIN ISOLATION LEVEL REPEATABLE READ");
// or
await client.query("BEGIN");
await client.query("SET TRANSACTION ISOLATION LEVEL SERIALIZABLE");
```

## 91: How do you use a read-only transaction for a report?

Start the transaction as read only. The database rejects any write in it, so a bug in the report code cannot change data. A REPEATABLE READ or SERIALIZABLE read-only transaction also gives you one consistent view across many queries.

```js
await client.query("BEGIN READ ONLY ISOLATION LEVEL REPEATABLE READ");
const totals = await client.query("SELECT SUM(amount) FROM invoices");
const counts = await client.query("SELECT COUNT(*) FROM invoices");
await client.query("COMMIT");
```

## 92: What is a two-phase commit?

Two-phase commit lets one transaction span two or more databases. In the first phase, each database prepares its part and promises it can commit. In the second phase, the coordinator tells all of them to commit. In PostgreSQL, PREPARE TRANSACTION and COMMIT PREPARED do this, but max_prepared_transactions must be greater than zero. Prepared transactions hold locks until they are finished, so they must be cleaned up.

## 93: How do you use a unique index to make a request safe to retry?

Store an idempotency key in a table with a unique index. The first request inserts the key, and a retry fails with 23505 on the same key. Your code then returns the saved result instead of charging twice. Insert the key and the work in one transaction, so both happen or neither does.

```js
async function chargeOnce(client, key, amount) {
  await client.query("BEGIN");
  try {
    await client.query(
      "INSERT INTO payments (idem_key, amount) VALUES ($1, $2)",
      [key, amount],
    );
    await client.query("COMMIT");
    return "charged";
  } catch (err) {
    await client.query("ROLLBACK");
    if (err.code === "23505") return "already charged";
    throw err;
  }
}
```

## 94: What is the outbox pattern?

The outbox pattern writes the business change and an event row to an outbox table in one transaction. A separate process reads the outbox and publishes the events, then marks them as sent. This avoids the case where the database commit succeeds but the message is never sent, or the reverse.

## 95: How do you run a transaction with mysql2?

With mysql2/promise, get a connection from the pool, call beginTransaction, run the queries on that connection, then call commit. Call rollback in the catch block, and release the connection in finally.

```js
import mysql from "mysql2/promise";

const pool = mysql.createPool({ uri: process.env.MYSQL_URL });

async function transfer(fromId, toId, amount) {
  const conn = await pool.getConnection();
  try {
    await conn.beginTransaction();
    await conn.execute(
      "UPDATE accounts SET balance = balance - ? WHERE id = ?",
      [amount, fromId],
    );
    await conn.execute(
      "UPDATE accounts SET balance = balance + ? WHERE id = ?",
      [amount, toId],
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

## 96: How do you insert a row or update it if it exists in PostgreSQL?

Use INSERT ... ON CONFLICT. DO UPDATE changes the existing row when the unique key already exists, and DO NOTHING skips the row. The statement is atomic, so you avoid a race between a SELECT and an INSERT.

```sql
INSERT INTO page_views (page, views) VALUES ($1, 1)
ON CONFLICT (page) DO UPDATE SET views = page_views.views + 1;
```

## 97: How is an upsert written in MySQL?

Use INSERT ... ON DUPLICATE KEY UPDATE. It works on any unique key or primary key. The VALUES() function in this clause is deprecated in MySQL 8.0.20 and later, so use a row alias instead.

```sql
INSERT INTO page_views (page, views) VALUES (?, 1) AS new
ON DUPLICATE KEY UPDATE views = views + new.views;
```

## 98: How do you read the output of EXPLAIN ANALYZE?

Each node in the plan shows the estimated rows and the actual rows, plus the time and the number of loops. If the estimate is far from the actual count, run ANALYZE or add statistics. With BUFFERS, the output also shows how many pages were read from the cache and from disk. Look for the node with the most time, and fix that first.

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE customer_id = 42;
```

## 99: Why is an index on a boolean column often useless?

A boolean column has only two values, so an index on it has low selectivity. If half the rows are true, a sequential scan is often cheaper. A partial index is a better choice when you only need one side. For example, an index on the rows where is_processed is false is small and helps a job that reads only unprocessed rows.

## 100: Why should foreign key columns usually have an index?

When you delete or update a row in the parent table, the database must find the child rows that point to it. Without an index on the foreign key column, it scans the whole child table. PostgreSQL does not index foreign key columns automatically, but MySQL creates an index for them when none exists.

---

# Advanced Questions (101-150)

## 101: How does PostgreSQL store row versions for MVCC?

Each row version in a table is a tuple with hidden system columns. xmin holds the ID of the transaction that created it, and xmax holds the ID of the transaction that deleted or updated it, or zero if none did. An UPDATE writes a new tuple with a new ctid and sets xmax on the old one. Each snapshot uses these IDs and the list of running transactions to decide which versions it can see.

## 102: What are the visibility rules for a snapshot in PostgreSQL?

A tuple is visible to a snapshot if its creating transaction had committed before the snapshot was taken, and its deleting transaction, if any, had not committed before the snapshot. Transactions that were running when the snapshot was taken are treated as not committed. The commit log, called pg_xact in PostgreSQL 10 and later, tells the database the final status of each transaction ID.

## 103: How does InnoDB keep old versions for consistent reads?

InnoDB updates rows in place in the clustered index. Before each change, it writes the old version to the undo log, and each row points to its last undo record through a roll pointer. A consistent read walks back through the undo records until it finds a version that was committed before its read view. A read view is the list of active transactions at the start of the read.

## 104: What is a HOT update in PostgreSQL?

A heap-only tuple update, or HOT update, is an update that does not change any indexed column, and the new row version fits on the same heap page. In that case, PostgreSQL does not add new index entries. It links the old tuple to the new one on the same page. HOT updates reduce index bloat and I/O. A lower fillfactor leaves free space on each page to make HOT updates more likely.

```sql
ALTER TABLE sessions SET (fillfactor = 80);
```

## 105: What is transaction ID wraparound?

PostgreSQL transaction IDs are 32-bit numbers. Old tuples must be marked as frozen before the counter wraps around, or old committed rows would look like they were in the future. Autovacuum freezes old tuples. If it falls behind, PostgreSQL stops accepting writes to protect the data. Watch the age of the oldest unfrozen transaction ID with the datfrozenxid column in pg_database.

## 106: Why does a long transaction cause table bloat in MySQL?

Purge can remove an undo record only when no active read view needs it. A long transaction holds an old read view, so the undo history keeps growing. The history list length metric shows how many undo records are waiting. A growing history list makes reads slower, and it can make the undo tablespace grow. Check the trx_rseg_history_len counter in information_schema.innodb_metrics.

```sql
SELECT name, count FROM information_schema.innodb_metrics WHERE name = 'trx_rseg_history_len';
```

## 107: How does the visibility map make index-only scans possible?

The visibility map keeps one bit per heap page. A set bit means every tuple on the page is visible to all transactions, so the index-only scan does not need to check the heap. VACUUM sets these bits. A table that is changed often has few set bits, so the planner uses a normal index scan more often.

## 108: How does PostgreSQL make commits durable?

Each change is written to the write-ahead log before the data page is changed. At commit, the WAL record is flushed to disk with fsync. If the server crashes, it replays the WAL from the last checkpoint. The setting synchronous_commit controls whether a commit waits for the WAL flush. Turning it off is faster, but the last few commits can be lost after a crash.

## 109: What does innodb_flush_log_at_trx_commit control?

It controls when InnoDB writes and flushes the redo log at commit. The value 1, which is the default, writes and flushes at each commit, so the data is durable. The value 2 writes at each commit but flushes once a second, so a crash of the server can lose about a second of commits. The value 0 writes and flushes once a second, and an mysqld crash can also lose commits. Group commit lets many transactions share one flush, which lowers the cost of value 1.

## 110: How does crash recovery work in PostgreSQL?

After a crash, the server reads the last checkpoint from the control file, then replays the WAL records written after it. Each record is applied only if the page on disk is older than the record. Transactions that never wrote a commit record are treated as aborted. A checkpoint writes all dirty pages to disk, so recovery only has to replay a limited amount of WAL.

## 111: What is the buffer pool in InnoDB?

The buffer pool is a cache of table and index pages in memory. Reads check the pool first, and writes change pages in the pool and log them in the redo log. A hit ratio close to 100 percent means most reads come from memory. The innodb_buffer_pool_size setting should be set to a large part of the RAM on a dedicated database server.

## 112: How does PostgreSQL store row locks, compared with a lock manager?

PostgreSQL does not keep a list of row locks in memory. The row lock is stored in the xmax field of the tuple, with a flag that says it is a lock and not a delete. A transaction that waits for a row lock waits on the transaction ID that holds it. This means row locks cost no shared memory, but many locked rows can still fill the lock table for heavy-weight locks such as table locks.

## 113: What are predicate locks in SERIALIZABLE?

Predicate locks in PostgreSQL do not block. They record which rows or index pages a serializable transaction read. When another transaction writes a row that matches one of those reads, PostgreSQL checks whether the two transactions form a dangerous cycle. If they do, one transaction is aborted. These locks are released after the transactions that could conflict are finished.

## 114: How do random primary keys affect B-tree page splits?

A random key, such as a UUIDv4, places each new row at a random leaf page. Most of these pages are full in the buffer pool, so inserts cause many page splits and random writes. The index grows bigger and its pages are half full. Time-ordered keys, such as UUIDv7 or an auto-increment ID, put new rows at the right edge of the tree and avoid most of this cost.

## 115: What is the fillfactor on an index?

Fillfactor sets how full each index page gets during a build or a split. A value of 90 leaves 10 percent of each page free for later inserts. This reduces page splits when the index grows at random positions. It costs more space, so it is useful only on indexes with many inserts in the middle.

```sql
CREATE INDEX idx_events_user ON events (user_id) WITH (fillfactor = 90);
```

## 116: When is a B-tree index a poor choice compared with other index types?

A B-tree is a good default, but it is large for very big tables with simple patterns. A BRIN index stores only the minimum and maximum values for each range of pages, so it is very small. It works well for append-only tables that are sorted by time, such as logs. A B-tree or LSM-style store is better when rows are updated and read in random places.

## 117: What is a BRIN index?

BRIN stands for block range index. It stores the minimum and maximum value for each group of pages. It is tiny compared with a B-tree, and it is useful when the column follows the physical order of the table, such as a timestamp on an insert-only table. The query checks the ranges first, then reads only the matching pages.

```sql
CREATE INDEX idx_logs_created_brin ON logs USING BRIN (created_at);
```

## 118: Are hash indexes safe to use in PostgreSQL?

Yes, since PostgreSQL 10. Earlier versions did not write hash indexes to the WAL, so they were unsafe after a crash. Hash indexes only support equality checks. A B-tree index is still the default choice, because it supports ranges and sorting too.

## 119: How does INCLUDE help an index-only scan?

INCLUDE adds columns to the leaf pages of a B-tree index, without making them part of the search key. The index can then answer a query that needs those columns, and it does not need to read the heap. The included columns do not affect the sort order of the index.

```sql
CREATE INDEX idx_orders_customer ON orders (customer_id) INCLUDE (total, status);
```

## 120: How does PostgreSQL combine two indexes in one query?

For queries with OR or with two separate conditions on different indexed columns, the planner can use a bitmap index scan. It reads each index, builds a bitmap of matching pages, combines the bitmaps with AND or OR, and then reads the heap pages in physical order. This is slower than one good composite index, but it can help when no single index covers the query.

## 121: Why do SSD servers need a lower random_page_cost?

The planner's default random_page_cost is 4.0, which assumes that random reads are four times slower than sequential reads. This is true for spinning disks. On SSDs and in cache-heavy servers, random reads are nearly as fast, so the planner undervalues indexes. A value near 1.1 often gives better plans on SSDs.

```sql
ALTER SYSTEM SET random_page_cost = 1.1;
SELECT pg_reload_conf();
```

## 122: How do prepared statements affect the query plan?

A prepared statement is planned once and reused. For the first five executions, PostgreSQL uses a custom plan for each value. After that, it may switch to a generic plan that ignores the value. A generic plan can be bad for skewed data. Check the plan with EXPLAIN EXECUTE, and use plan_cache_mode to force one kind if needed.

## 123: What join algorithms does PostgreSQL use, and what index helps each one?

A nested loop join reads each outer row and looks up the inner row by index, so it needs an index on the inner table's join column. A hash join builds a hash table of the smaller input and does not need an index. A merge join reads two sorted inputs, so it works well with indexes that return rows in join order. The planner picks based on row estimates.

## 124: What are extended statistics?

By default, the planner assumes that columns are independent. That is wrong for columns such as city and zip code, so it can underestimate the rows. CREATE STATISTICS tells the planner to track functional dependencies, distinct counts or most common value combinations across columns. Run ANALYZE after you create them.

```sql
CREATE STATISTICS stats_city_zip (dependencies) ON city, zip FROM addresses;
ANALYZE addresses;
```

## 125: How do you make a LIKE search with a leading wildcard fast?

Use the pg_trgm extension and a GIN or GiST index with the trigram operators. The trigram index breaks each string into three-character pieces, and it can answer LIKE '%term%' and ILIKE searches.

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_products_name_trgm ON products USING GIN (name gin_trgm_ops);
SELECT id, name FROM products WHERE name ILIKE '%usb%';
```

## 126: How do you design indexes for a multi-tenant table?

Put the tenant column first in each index that is used for that tenant's queries, such as (tenant_id, created_at). This keeps one tenant's rows close together in the index. For very large tenants, partition the table by tenant or by hash of the tenant, so each partition has its own indexes and vacuum work.

## 127: How does partitioning change index use?

Each partition has its own indexes, and PostgreSQL can create an index on the parent table that is applied to each partition. Partition pruning skips the partitions that cannot match the WHERE clause, so a query on one month reads only that partition. Make sure the partition key appears in the WHERE clause, or the planner scans all of them.

## 128: What is the main challenge with transactions across shards?

A transaction that touches rows on two shards needs a distributed commit. Two-phase commit adds round trips and can block when the coordinator fails, because prepared transactions hold locks. Many systems avoid cross-shard transactions by choosing a shard key that keeps related rows on one shard.

## 129: When do you use a saga instead of a distributed transaction?

A saga is a series of local transactions, each followed by a compensating action if a later step fails. For example, reserve stock, charge the card, then create a shipment. If the charge fails, the reservation is released. Sagas avoid long locks across services, but the app must handle partial states, and the compensations must be safe to run twice.

## 130: How do you pick an isolation level for a high-traffic app?

Start with READ COMMITTED in PostgreSQL or REPEATABLE READ in MySQL, because it has the least locking. Use explicit locks or atomic updates for the few places where a race would cause a wrong result. Move a single critical path to SERIALIZABLE only when you have tests and retry logic. Measure the retry and deadlock rates after each change.

## 131: Why can an INSERT cause a deadlock in MySQL?

Two transactions can each insert a row into the same gap. Each insert takes an insert intention lock, which conflicts with gap locks that the other transaction holds. If both transactions also hold gap locks from earlier reads, they wait for each other and one is rolled back. Use READ COMMITTED when your workload does not need gap locks, or lock fewer ranges with narrow queries.

## 132: How do you retry a SERIALIZABLE transaction with backoff?

Retry on 40001 and 40P01, with an exponential backoff and random jitter. Keep the whole transaction inside the retry function, including the reads, because the reads have to run again in the new transaction. Stop after a fixed number of tries and log the failure.

```js
async function serializable(pool, work, maxTries = 5) {
  for (let attempt = 1; ; attempt++) {
    const client = await pool.connect();
    try {
      await client.query("BEGIN ISOLATION LEVEL SERIALIZABLE");
      const result = await work(client);
      await client.query("COMMIT");
      return result;
    } catch (err) {
      await client.query("ROLLBACK").catch(() => {});
      const retryable = err.code === "40001" || err.code === "40P01";
      if (!retryable || attempt >= maxTries) throw err;
      const delay = 2 ** attempt * 20 + Math.random() * 50;
      await new Promise((r) => setTimeout(r, delay));
    } finally {
      client.release();
    }
  }
}
```

## 133: How do you design a seat booking that does not sell the same seat twice?

Use a unique constraint on (event_id, seat_no) for the booking table. Then two inserts for the same seat cannot both succeed, and the second one fails with 23505. This is simpler and safer than a SELECT check followed by an INSERT, because the database enforces the rule under any isolation level.

```sql
CREATE TABLE bookings (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  event_id bigint NOT NULL,
  seat_no text NOT NULL,
  user_id bigint NOT NULL,
  UNIQUE (event_id, seat_no)
);
```

## 134: How do you avoid overselling stock with concurrent orders?

Decrement the stock in one atomic UPDATE with a check in the WHERE clause, and treat zero affected rows as out of stock. This works at READ COMMITTED, because the row lock taken by the UPDATE makes the second order wait and then see the new value. Do not read the stock in one query and write it in another without a lock.

## 135: What is the lock queue problem during a schema change in PostgreSQL?

ALTER TABLE takes an ACCESS EXCLUSIVE lock, which blocks all other access. If the statement waits behind a long query, every new query on the table waits behind the ALTER. This can freeze an app. Set lock_timeout before the change, so the migration fails fast and can be retried in a quiet period.

```sql
SET lock_timeout = '3s';
ALTER TABLE orders ADD COLUMN notes text;
```

## 136: How do you add a foreign key to a large table without a long lock?

Add the constraint as NOT VALID, which checks only new rows and takes a short lock. Then run VALIDATE CONSTRAINT, which checks the existing rows and takes a weaker lock that allows reads and writes.

```sql
ALTER TABLE orders ADD CONSTRAINT orders_customer_fk
  FOREIGN KEY (customer_id) REFERENCES customers (id) NOT VALID;
ALTER TABLE orders VALIDATE CONSTRAINT orders_customer_fk;
```

## 137: Why might a read from a replica show old data?

Replication is asynchronous by default, so a replica can be behind the primary by some time. A user who writes and then reads from a replica may not see the write. Route reads that need fresh data to the primary, or wait until the replica has replayed the write position. Synchronous replication closes the gap, but it makes commits slower.

## 138: Why can a long query on a replica get canceled?

A hot standby must replay WAL changes that can remove old row versions a read still needs. If the replay waits too long, PostgreSQL cancels the query with a conflict error. Tune max_standby_streaming_delay, or use hot_standby_feedback, which tells the primary not to remove rows the replica still reads. Feedback can cause bloat on the primary.

## 139: What goes wrong when PgBouncer runs in transaction pooling mode?

In transaction mode, a server connection is given to a client only for one transaction, then returned to the pool. Session state such as SET without LOCAL, session-level advisory locks and temporary tables do not carry over to the next transaction. Use SET LOCAL, transaction-level advisory locks, and avoid session state in app code.

## 140: Are sequences rolled back when a transaction fails?

No. nextval is not transactional, so a value you took from a sequence is lost when the transaction rolls back. The sequence skips that number. Gaps are normal in sequences, so do not use them for invoice numbers that must have no gaps. Use a separate counter table with a row lock for that case.

## 141: Why do foreign key checks take locks on the parent row?

When you insert or update a child row, PostgreSQL takes a FOR KEY SHARE lock on the parent row. This stops another transaction from deleting the parent until your transaction ends. It is lighter than FOR UPDATE, so updates to non-key columns of the parent do not block child inserts.

## 142: How do you find slow queries in PostgreSQL?

Turn on the pg_stat_statements extension. It records the total time, the call count and the rows of each normalized query. Sort by total_exec_time to find the queries that use the most time overall, and by mean_exec_time to find the slowest single calls.

```sql
SELECT query, calls, mean_exec_time, total_exec_time
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

## 143: How do you read a bad row estimate in EXPLAIN ANALYZE?

Compare the rows value in the estimate with the actual rows. A difference of 10 times or more often means the planner picked a bad join order or a bad join method. Run ANALYZE on the table, check whether the filter uses a function or a cast that the statistics cannot cover, and consider an expression index or extended statistics.

## 144: How do you test that a transaction is safe under concurrency?

Write a test that starts several transactions at once, using separate clients from the pool, and checks the final state. Use a barrier, such as a promise that all clients wait on, so the statements overlap. Run the test many times, because race bugs do not show every time.

```js
async function raceTest(pool, runs = 50) {
  const results = await Promise.allSettled(
    Array.from({ length: runs }, () =>
      pool.query("UPDATE counters SET n = n + 1 WHERE id = 1"),
    ),
  );
  const failed = results.filter((r) => r.status === "rejected");
  console.log({ runs, failed: failed.length });
}
```

## 145: How do you reduce lock contention on a hot counter row?

Many transactions that update the same row run one after another. Spread the writes over several rows, such as one row per worker or shard, and sum them when you read. Another option is to batch the updates in memory and write them every few seconds. Each choice trades write speed against read cost and freshness.

## 146: Should you use UUIDv4 or UUIDv7 for primary keys?

UUIDv4 is random and spreads inserts across the index, which causes page splits and bigger indexes in InnoDB and in PostgreSQL. UUIDv7 starts with a timestamp, so new keys are close to each other in the index. Use UUIDv7 when you need globally unique IDs and good insert speed. Use a bigint identity when the IDs stay inside one database.

## 147: What does a payment double-charge bug look like, and how do you fix it?

It happens when a client retries a request after a timeout, and two requests run at once. Both read that no payment exists, and both insert one. Fix it with a unique idempotency key in the database, insert the key in the same transaction as the payment, and return the stored result on conflict. The unique index makes the database reject the second insert, even when the two requests run at the same time.

## 148: How do you migrate a MySQL app to PostgreSQL without changing its behavior?

Check the default isolation level, since MySQL uses REPEATABLE READ and PostgreSQL uses READ COMMITTED. Test locking queries, because gap locks in MySQL do not exist in PostgreSQL, and SERIALIZABLE works differently. Review the code that relies on auto-increment gaps, as well as the case-sensitivity of string comparisons and LIKE. Run the same concurrency tests on both databases before you switch.

## 149: Why does an UPDATE that touches no rows still cost something?

In PostgreSQL, an UPDATE that matches no rows still runs the query plan and takes locks on the matching index entries, if any. It writes no new row versions, so it creates no dead tuples. It still counts as a statement in the transaction and can wait on locks. Use the WHERE clause to match the exact rows, so the update does not wait on rows it does not need.

## 150: How do you design an inventory decrement that is safe under load?

Put the check and the decrement in one atomic UPDATE, so the row lock covers both. Use a short transaction, set statement_timeout, and retry on deadlock if the transaction touches more than one row. Add an index on the lookup column, and keep a ledger table of each change for audits. Test the design with a race test that runs many concurrent orders against a small stock.

```sql
UPDATE inventory
SET quantity = quantity - $2
WHERE sku = $1 AND quantity >= $2
RETURNING quantity;
```
