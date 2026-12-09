# SQLite Interview Questions and Answers

_Last updated: December 9, 2026_

150 SQLite interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target SQLite 3.4x as it ships today, the built-in `node:sqlite` module in recent Node.js releases, the `better-sqlite3` package, WAL mode, and hosted variants such as libSQL/Turso and Cloudflare D1. Code examples use JavaScript and Node.js, plus a few SQL examples.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is SQLite?](#1-what-is-sqlite)
- [2: How is SQLite different from MySQL or PostgreSQL?](#2-how-is-sqlite-different-from-mysql-or-postgresql)
- [3: Where is SQLite used?](#3-where-is-sqlite-used)
- [4: Is SQLite a good choice for a production web app?](#4-is-sqlite-a-good-choice-for-a-production-web-app)
- [5: How do you create a database file in SQLite?](#5-how-do-you-create-a-database-file-in-sqlite)
- [6: What is the SQLite command line shell?](#6-what-is-the-sqlite-command-line-shell)
- [7: What data types does SQLite support?](#7-what-data-types-does-sqlite-support)
- [8: What is type affinity in SQLite?](#8-what-is-type-affinity-in-sqlite)
- [9: What is a STRICT table?](#9-what-is-a-strict-table)
- [10: How do you create a table in SQLite?](#10-how-do-you-create-a-table-in-sqlite)
- [11: What is an INTEGER PRIMARY KEY in SQLite?](#11-what-is-an-integer-primary-key-in-sqlite)
- [12: What is the rowid?](#12-what-is-the-rowid)
- [13: How do you insert data into SQLite?](#13-how-do-you-insert-data-into-sqlite)
- [14: How do you read data from SQLite?](#14-how-do-you-read-data-from-sqlite)
- [15: How do you update and delete rows?](#15-how-do-you-update-and-delete-rows)
- [16: What does WHERE do in a query?](#16-what-does-where-do-in-a-query)
- [17: How do ORDER BY, LIMIT and OFFSET work?](#17-how-do-order-by-limit-and-offset-work)
- [18: What is a primary key?](#18-what-is-a-primary-key)
- [19: What is a foreign key and how do you turn it on?](#19-what-is-a-foreign-key-and-how-do-you-turn-it-on)
- [20: What is a UNIQUE constraint?](#20-what-is-a-unique-constraint)
- [21: What is NOT NULL?](#21-what-is-not-null)
- [22: What is a DEFAULT value?](#22-what-is-a-default-value)
- [23: What is a CHECK constraint?](#23-what-is-a-check-constraint)
- [24: What is an index?](#24-what-is-an-index)
- [25: What is a view in SQLite?](#25-what-is-a-view-in-sqlite)
- [26: What is a transaction in SQLite?](#26-what-is-a-transaction-in-sqlite)
- [27: What does BEGIN do?](#27-what-does-begin-do)
- [28: Does SQLite support ACID?](#28-does-sqlite-support-acid)
- [29: What is a lock in SQLite?](#29-what-is-a-lock-in-sqlite)
- [30: What does "database is locked" mean?](#30-what-does-database-is-locked-mean)
- [31: What is a busy timeout?](#31-what-is-a-busy-timeout)
- [32: What is WAL mode?](#32-what-is-wal-mode)
- [33: How do you turn on WAL mode?](#33-how-do-you-turn-on-wal-mode)
- [34: What files does WAL mode create?](#34-what-files-does-wal-mode-create)
- [35: What is a checkpoint?](#35-what-is-a-checkpoint)
- [36: What is the difference between a rollback journal and WAL?](#36-what-is-the-difference-between-a-rollback-journal-and-wal)
- [37: What is PRAGMA in SQLite?](#37-what-is-pragma-in-sqlite)
- [38: What does PRAGMA table_info do?](#38-what-does-pragma-table_info-do)
- [39: What is the sqlite_master table?](#39-what-is-the-sqlite_master-table)
- [40: How do you use a parameter in a SQL query safely?](#40-how-do-you-use-a-parameter-in-a-sql-query-safely)
- [41: What is a prepared statement?](#41-what-is-a-prepared-statement)
- [42: How do you run many inserts quickly?](#42-how-do-you-run-many-inserts-quickly)
- [43: What is db.transaction in better-sqlite3?](#43-what-is-dbtransaction-in-better-sqlite3)
- [44: What is the difference between run, get and all?](#44-what-is-the-difference-between-run-get-and-all)
- [45: What is a JOIN?](#45-what-is-a-join)
- [46: What aggregate functions does SQLite have?](#46-what-aggregate-functions-does-sqlite-have)
- [47: What is the difference between WHERE and HAVING?](#47-what-is-the-difference-between-where-and-having)
- [48: What is a subquery?](#48-what-is-a-subquery)
- [49: What is a trigger?](#49-what-is-a-trigger)
- [50: How do you back up a SQLite database?](#50-how-do-you-back-up-a-sqlite-database)

### Moderate Questions (51-100)

- [51: What is the built-in node:sqlite module?](#51-what-is-the-built-in-nodesqlite-module)
- [52: Which Node.js versions have node:sqlite?](#52-which-nodejs-versions-have-nodesqlite)
- [53: What is the difference between node:sqlite and better-sqlite3?](#53-what-is-the-difference-between-nodesqlite-and-better-sqlite3)
- [54: How do you install better-sqlite3?](#54-how-do-you-install-better-sqlite3)
- [55: Is better-sqlite3 synchronous?](#55-is-better-sqlite3-synchronous)
- [56: What does db.pragma do in better-sqlite3?](#56-what-does-dbpragma-do-in-better-sqlite3)
- [57: What is a recommended set of PRAGMAs for a Node.js app?](#57-what-is-a-recommended-set-of-pragmas-for-a-nodejs-app)
- [58: How do you handle migrations in SQLite?](#58-how-do-you-handle-migrations-in-sqlite)
- [59: What does PRAGMA user_version do?](#59-what-does-pragma-user_version-do)
- [60: What is ALTER TABLE in SQLite and what can it do?](#60-what-is-alter-table-in-sqlite-and-what-can-it-do)
- [61: What is the best way to change a column type in SQLite?](#61-what-is-the-best-way-to-change-a-column-type-in-sqlite)
- [62: What is an upsert in SQLite?](#62-what-is-an-upsert-in-sqlite)
- [63: What does INSERT OR REPLACE do, and why be careful with it?](#63-what-does-insert-or-replace-do-and-why-be-careful-with-it)
- [64: What are the main differences between the Node.js SQLite clients for binding NULL?](#64-what-are-the-main-differences-between-the-nodejs-sqlite-clients-for-binding-null)
- [65: How do you read a BLOB in Node.js?](#65-how-do-you-read-a-blob-in-nodejs)
- [66: What is a generated column?](#66-what-is-a-generated-column)
- [67: What is the JSON support in SQLite?](#67-what-is-the-json-support-in-sqlite)
- [68: What is full-text search in SQLite?](#68-what-is-full-text-search-in-sqlite)
- [69: Does node:sqlite or better-sqlite3 include FTS5?](#69-does-nodesqlite-or-better-sqlite3-include-fts5)
- [70: What is a virtual table?](#70-what-is-a-virtual-table)
- [71: How do you add a custom function to SQLite from Node.js?](#71-how-do-you-add-a-custom-function-to-sqlite-from-nodejs)
- [72: What is the difference between DELETE and TRUNCATE in SQLite?](#72-what-is-the-difference-between-delete-and-truncate-in-sqlite)
- [73: What does VACUUM do?](#73-what-does-vacuum-do)
- [74: What is auto_vacuum?](#74-what-is-auto_vacuum)
- [75: What does PRAGMA optimize do?](#75-what-does-pragma-optimize-do)
- [76: What is ANALYZE?](#76-what-is-analyze)
- [77: How do you see the query plan?](#77-how-do-you-see-the-query-plan)
- [78: What is a covering index?](#78-what-is-a-covering-index)
- [79: What is a partial index?](#79-what-is-a-partial-index)
- [80: What is an expression index?](#80-what-is-an-expression-index)
- [81: How does SQLite handle foreign key actions?](#81-how-does-sqlite-handle-foreign-key-actions)
- [82: How do you check foreign key errors?](#82-how-do-you-check-foreign-key-errors)
- [83: What is the difference between a unique index and a unique constraint?](#83-what-is-the-difference-between-a-unique-index-and-a-unique-constraint)
- [84: How do you run SQLite in a Node.js web server?](#84-how-do-you-run-sqlite-in-a-nodejs-web-server)
- [85: Can multiple Node.js processes share one SQLite file?](#85-can-multiple-nodejs-processes-share-one-sqlite-file)
- [86: What is a worker thread used for with SQLite?](#86-what-is-a-worker-thread-used-for-with-sqlite)
- [87: How do you use SQLite with async/await in Node.js?](#87-how-do-you-use-sqlite-with-asyncawait-in-nodejs)
- [88: What is libSQL?](#88-what-is-libsql)
- [89: How do you use libSQL from Node.js?](#89-how-do-you-use-libsql-from-nodejs)
- [90: What is Turso?](#90-what-is-turso)
- [91: What is Cloudflare D1?](#91-what-is-cloudflare-d1)
- [92: How do you query D1 from a Worker?](#92-how-do-you-query-d1-from-a-worker)
- [93: What is db.batch in D1?](#93-what-is-dbbatch-in-d1)
- [94: How is D1 different from local SQLite?](#94-how-is-d1-different-from-local-sqlite)
- [95: What is the SQLite JSON1 extension?](#95-what-is-the-sqlite-json1-extension)
- [96: How do you handle dates and times in SQLite?](#96-how-do-you-handle-dates-and-times-in-sqlite)
- [97: What is the difference between a temporary table and a regular table?](#97-what-is-the-difference-between-a-temporary-table-and-a-regular-table)
- [98: How do you attach a second database file?](#98-how-do-you-attach-a-second-database-file)
- [99: How do you export data from SQLite to CSV?](#99-how-do-you-export-data-from-sqlite-to-csv)
- [100: What are common mistakes when using SQLite in production?](#100-what-are-common-mistakes-when-using-sqlite-in-production)

### Advanced Questions (101-150)

- [101: How does SQLite store data on disk?](#101-how-does-sqlite-store-data-on-disk)
- [102: What is the page size and why does it matter?](#102-what-is-the-page-size-and-why-does-it-matter)
- [103: What is the page cache?](#103-what-is-the-page-cache)
- [104: How does SQLite implement isolation?](#104-how-does-sqlite-implement-isolation)
- [105: What is a snapshot read in WAL mode?](#105-what-is-a-snapshot-read-in-wal-mode)
- [106: What can keep a WAL file from being checkpointed?](#106-what-can-keep-a-wal-file-from-being-checkpointed)
- [107: What does synchronous = FULL versus NORMAL versus OFF mean?](#107-what-does-synchronous--full-versus-normal-versus-off-mean)
- [108: What is the WAL-index?](#108-what-is-the-wal-index)
- [109: Why should WAL mode not be used over a network file system?](#109-why-should-wal-mode-not-be-used-over-a-network-file-system)
- [110: How does the SQLite query planner work?](#110-how-does-the-sqlite-query-planner-work)
- [111: What does the Bloom filter in SQLite do?](#111-what-does-the-bloom-filter-in-sqlite-do)
- [112: How does SQLite handle concurrency between threads in one process?](#112-how-does-sqlite-handle-concurrency-between-threads-in-one-process)
- [113: How do the WAL checkpoint modes differ?](#113-how-do-the-wal-checkpoint-modes-differ)
- [114: What is the write amplification problem with SQLite?](#114-what-is-the-write-amplification-problem-with-sqlite)
- [115: How do you design for high write throughput with SQLite?](#115-how-do-you-design-for-high-write-throughput-with-sqlite)
- [116: How do you safely run a schema migration on a live SQLite database?](#116-how-do-you-safely-run-a-schema-migration-on-a-live-sqlite-database)
- [117: What does legacy_alter_table do?](#117-what-does-legacy_alter_table-do)
- [118: How does SQLite handle schema changes while a transaction is open?](#118-how-does-sqlite-handle-schema-changes-while-a-transaction-is-open)
- [119: What is the SQLITE_BUSY error and how do you handle it?](#119-what-is-the-sqlite_busy-error-and-how-do-you-handle-it)
- [120: What is the difference between deferred and immediate transactions for a read-then-write flow?](#120-what-is-the-difference-between-deferred-and-immediate-transactions-for-a-read-then-write-flow)
- [121: How do you make a SQLite write safe with an optimistic lock?](#121-how-do-you-make-a-sqlite-write-safe-with-an-optimistic-lock)
- [122: How do you run SQLite with encryption?](#122-how-do-you-run-sqlite-with-encryption)
- [123: What is the security risk of user-defined SQL functions and loadable extensions?](#123-what-is-the-security-risk-of-user-defined-sql-functions-and-loadable-extensions)
- [124: What is SQLITE_LIMIT and why does it matter?](#124-what-is-sqlite_limit-and-why-does-it-matter)
- [125: How do you protect a SQLite file from being read by other users on the same machine?](#125-how-do-you-protect-a-sqlite-file-from-being-read-by-other-users-on-the-same-machine)
- [126: How do you test code that uses SQLite?](#126-how-do-you-test-code-that-uses-sqlite)
- [127: What is the difference between :memory: and a temp file database?](#127-what-is-the-difference-between-memory-and-a-temp-file-database)
- [128: How does SQLite handle the type of a column when you compare values?](#128-how-does-sqlite-handle-the-type-of-a-column-when-you-compare-values)
- [129: What is the collation in SQLite?](#129-what-is-the-collation-in-sqlite)
- [130: What is a window function in SQLite?](#130-what-is-a-window-function-in-sqlite)
- [131: What is a common table expression (CTE)?](#131-what-is-a-common-table-expression-cte)
- [132: What is the difference between UNION and UNION ALL?](#132-what-is-the-difference-between-union-and-union-all)
- [133: How do user-defined functions affect query performance and safety?](#133-how-do-user-defined-functions-affect-query-performance-and-safety)
- [134: How do you handle large result sets in Node.js without loading all rows?](#134-how-do-you-handle-large-result-sets-in-nodejs-without-loading-all-rows)
- [135: How do you monitor SQLite performance in a Node.js app?](#135-how-do-you-monitor-sqlite-performance-in-a-nodejs-app)
- [136: What happens when the SQLite database file is corrupted?](#136-what-happens-when-the-sqlite-database-file-is-corrupted)
- [137: How do you migrate from SQLite to PostgreSQL or MySQL?](#137-how-do-you-migrate-from-sqlite-to-postgresql-or-mysql)
- [138: When should you move off SQLite?](#138-when-should-you-move-off-sqlite)
- [139: How does SQLite compare to a key-value store like Redis?](#139-how-does-sqlite-compare-to-a-key-value-store-like-redis)
- [140: What is the role of the sqlite3 CLI in production work?](#140-what-is-the-role-of-the-sqlite3-cli-in-production-work)
- [141: How do you design a schema for SQLite in an app with many small writes?](#141-how-do-you-design-a-schema-for-sqlite-in-an-app-with-many-small-writes)
- [142: What is the difference between PRAGMA foreign_keys and deferred foreign key checks?](#142-what-is-the-difference-between-pragma-foreign_keys-and-deferred-foreign-key-checks)
- [143: How do you use SQLite with Node.js worker threads safely?](#143-how-do-you-use-sqlite-with-nodejs-worker-threads-safely)
- [144: How do large sorts and joins use memory and temp storage?](#144-how-do-large-sorts-and-joins-use-memory-and-temp-storage)
- [145: How do you run SQLite in a serverless environment?](#145-how-do-you-run-sqlite-in-a-serverless-environment)
- [146: How does the libSQL embedded replica work?](#146-how-does-the-libsql-embedded-replica-work)
- [147: What is the risk of using SQLite with a network-mounted volume in containers?](#147-what-is-the-risk-of-using-sqlite-with-a-network-mounted-volume-in-containers)
- [148: How do you handle timeouts and long transactions in a Node.js API?](#148-how-do-you-handle-timeouts-and-long-transactions-in-a-nodejs-api)
- [149: How do you design a backup and restore plan for SQLite?](#149-how-do-you-design-a-backup-and-restore-plan-for-sqlite)
- [150: What would you check first if SQLite writes are slow in production?](#150-what-would-you-check-first-if-sqlite-writes-are-slow-in-production)

---

# Easy Questions (1-50)

## 1: What is SQLite?

SQLite is a small, embedded SQL database engine. It is a C library that runs inside your application process, so there is no separate database server to install, start or manage. The whole database lives in a single file, and the library reads and writes that file directly.

## 2: How is SQLite different from MySQL or PostgreSQL?

MySQL and PostgreSQL are client-server databases. Your app connects to a running server over the network, and the server handles storage, users and connections. SQLite has no server. Your app opens a file and queries it in the same process. This makes SQLite simple to set up and fast for local reads, but it is not built for many machines writing to the same data at the same time.

## 3: Where is SQLite used?

SQLite is used in mobile apps (iOS and Android), desktop apps, browsers, embedded devices, test suites, small websites, and local caches. It is one of the most widely deployed databases in the world. Many developers also use it for prototypes, because it needs no setup.

## 4: Is SQLite a good choice for a production web app?

It can be, for the right workload. A single-server app with moderate traffic, mostly reads, and a small team often runs well on SQLite, especially with WAL mode. It is a weaker fit when many app servers need to write to the same database, or when you need features like user management, replication across regions, or very high write rates.

## 5: How do you create a database file in SQLite?

You create a database by opening a file path. If the file does not exist, SQLite creates it. With the command line tool, you can run `sqlite3 app.db`. From Node.js, you can use `new DatabaseSync('app.db')` with the built-in `node:sqlite` module, or `new Database('app.db')` with `better-sqlite3`.

```js
const { DatabaseSync } = require("node:sqlite");

const db = new DatabaseSync("app.db"); // creates app.db if it does not exist
db.close();
```

## 6: What is the SQLite command line shell?

The `sqlite3` shell is a command line tool that opens a database file and lets you run SQL. It also has dot commands for admin tasks. For example, `.tables` lists tables, `.schema` shows the table definitions, and `.quit` exits. It is useful for quick checks while you develop.

## 7: What data types does SQLite support?

SQLite stores values in five storage classes: `NULL`, `INTEGER`, `REAL`, `TEXT` and `BLOB`. Column declared types are mostly hints. SQLite uses "type affinity" to decide how to store a value. For example, a column declared as `VARCHAR(50)` gets TEXT affinity, and a column declared as `INT` gets INTEGER affinity.

## 8: What is type affinity in SQLite?

Type affinity is the preferred storage type for a column. SQLite has five affinities: TEXT, NUMERIC, INTEGER, REAL and BLOB. When you insert a value, SQLite tries to convert it to the column's affinity. This is why SQLite often accepts values that other databases would reject. If you want strict types, use `STRICT` tables (available since SQLite 3.37).

## 9: What is a STRICT table?

A `STRICT` table enforces column types. If you insert a value that cannot be converted to the declared type, SQLite returns an error. Strict tables support the types `INT`, `INTEGER`, `REAL`, `TEXT`, `BLOB` and `ANY`.

```sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  age INTEGER
) STRICT;
```

## 10: How do you create a table in SQLite?

You use `CREATE TABLE` with column names, types and constraints.

```sql
CREATE TABLE posts (
  id INTEGER PRIMARY KEY,
  title TEXT NOT NULL,
  body TEXT,
  created_at TEXT DEFAULT (datetime('now'))
);
```

## 11: What is an INTEGER PRIMARY KEY in SQLite?

A column declared exactly as `INTEGER PRIMARY KEY` becomes an alias for the internal rowid. If you do not provide a value, SQLite assigns a new unique integer automatically. This is the most common way to create an auto-increment style id. You do not need the `AUTOINCREMENT` keyword in most cases.

## 12: What is the rowid?

Every ordinary SQLite table has a hidden 64-bit integer column called `rowid`. It is unique per row and can be read with `SELECT rowid, * FROM users`. If you declare an `INTEGER PRIMARY KEY`, that column is the rowid. Tables created `WITHOUT ROWID` do not have this hidden column.

## 13: How do you insert data into SQLite?

Use `INSERT INTO` with the column list and values. Always use parameters (`?`) when values come from user input.

```js
const { DatabaseSync } = require("node:sqlite");
const db = new DatabaseSync("app.db");

const insert = db.prepare("INSERT INTO users (name, age) VALUES (?, ?)");
const result = insert.run("Ana", 31);

console.log(result.lastInsertRowid); // id of the new row
db.close();
```

## 14: How do you read data from SQLite?

Use `SELECT`. In Node.js, `prepare()` returns a statement, and you call `.all()` to get every row or `.get()` to get the first row (both `node:sqlite` and `better-sqlite3` have these methods on prepared statements).

```js
const { DatabaseSync } = require("node:sqlite");
const db = new DatabaseSync("app.db");

const rows = db.prepare("SELECT id, name FROM users WHERE age > ?").all(25);
console.log(rows); // [{ id: 1, name: 'Ana' }, ...]
db.close();
```

## 15: How do you update and delete rows?

Use `UPDATE ... SET ... WHERE` and `DELETE FROM ... WHERE`. Always include a `WHERE` clause unless you really want to change every row.

```sql
UPDATE users SET age = age + 1 WHERE id = 1;
DELETE FROM users WHERE id = 2;
```

## 16: What does WHERE do in a query?

`WHERE` filters rows before they are returned or changed. It takes a condition such as `age > 30` or `name = 'Ana'`. Combine conditions with `AND`, `OR` and `NOT`. Use parentheses when you mix `AND` and `OR`.

## 17: How do ORDER BY, LIMIT and OFFSET work?

`ORDER BY` sorts the result. `LIMIT` returns at most a number of rows, and `OFFSET` skips rows first. These are often used together for paging.

```sql
SELECT id, name FROM users ORDER BY name ASC LIMIT 10 OFFSET 20;
```

## 18: What is a primary key?

A primary key is the column (or set of columns) that uniquely identifies each row. In SQLite, a primary key can be an `INTEGER PRIMARY KEY`, or any other type with a `PRIMARY KEY` constraint. A non-integer primary key creates an index behind the scenes to enforce uniqueness.

## 19: What is a foreign key and how do you turn it on?

A foreign key links a column to a key in another table. SQLite supports foreign keys, but enforcement is off by default for backward compatibility. You must turn it on for each connection.

```sql
PRAGMA foreign_keys = ON;
```

In `node:sqlite`, foreign keys are enabled by default. In `better-sqlite3`, you need to run the `PRAGMA` yourself.

## 20: What is a UNIQUE constraint?

A `UNIQUE` constraint stops two rows from having the same value in a column (or set of columns). NULL values are treated as distinct in a UNIQUE column, so you can have several rows with NULL in that column.

## 21: What is NOT NULL?

`NOT NULL` makes a column reject NULL values. Use it for fields that must always have a value, such as an email in a users table.

## 22: What is a DEFAULT value?

`DEFAULT` sets a value for a column when an insert does not provide one. You can use a literal or an expression in parentheses.

```sql
CREATE TABLE sessions (
  id TEXT PRIMARY KEY,
  created_at TEXT DEFAULT (datetime('now'))
);
```

## 23: What is a CHECK constraint?

A `CHECK` constraint runs a condition on each row, and rejects the row if the condition is false. For example, a price column might require the value to be zero or more.

```sql
CREATE TABLE products (
  id INTEGER PRIMARY KEY,
  price REAL CHECK (price >= 0)
);
```

## 24: What is an index?

An index is a separate structure that helps SQLite find rows faster. Without an index, a query on a column must scan the whole table. An index costs some disk space and makes writes a little slower, so add indexes for columns you filter or sort on often.

```sql
CREATE INDEX idx_users_email ON users (email);
```

## 25: What is a view in SQLite?

A view is a saved `SELECT` query that you can query like a table. Views do not store data themselves. They run their underlying query each time you use them.

```sql
CREATE VIEW adult_users AS
SELECT id, name FROM users WHERE age >= 18;
```

## 26: What is a transaction in SQLite?

A transaction groups several statements so they succeed or fail together. You start one with `BEGIN`, finish it with `COMMIT`, and undo it with `ROLLBACK`. SQLite transactions are ACID, so a crash in the middle leaves the database in its last committed state.

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

## 27: What does BEGIN do?

`BEGIN` starts a transaction. By default it is a deferred transaction, which means SQLite takes locks only when it needs them. `BEGIN IMMEDIATE` takes a write lock right away, and `BEGIN EXCLUSIVE` blocks other readers too. For write-heavy code, `BEGIN IMMEDIATE` avoids some lock upgrade errors.

## 28: Does SQLite support ACID?

Yes. SQLite is fully ACID: transactions are atomic, consistent, isolated and durable. Durability depends on settings such as `synchronous`, which controls how often SQLite waits for the disk to confirm a write.

## 29: What is a lock in SQLite?

SQLite uses file-level locks. A database can have many readers at once, but only one writer can commit at a time. In the default rollback journal mode, a writer blocks readers while it commits. In WAL mode, readers and one writer can work at the same time.

## 30: What does "database is locked" mean?

This error means one connection tried to write while another connection held a lock that blocked it. It is common when several processes write to the same file, or when a transaction stays open for a long time. Fixes include keeping transactions short, using WAL mode, and setting a busy timeout.

## 31: What is a busy timeout?

A busy timeout tells SQLite to wait and retry for a set time when the database is locked, instead of failing right away. You set it with `PRAGMA busy_timeout = 5000;` (milliseconds). In `better-sqlite3`, the `timeout` option in the constructor sets this for you.

```js
const Database = require("better-sqlite3");
const db = new Database("app.db", { timeout: 5000 });
```

## 32: What is WAL mode?

WAL stands for Write-Ahead Logging. In WAL mode, SQLite writes changes to a separate `-wal` file first, and merges them back into the main file later (a checkpoint). Readers do not block the writer, and the writer does not block readers. WAL is a good default for most apps that have one server process with many reads.

## 33: How do you turn on WAL mode?

Run `PRAGMA journal_mode = WAL;`. The setting is stored in the database file, so you only need to run it once. SQLite returns the new mode as the result.

```js
const { DatabaseSync } = require("node:sqlite");
const db = new DatabaseSync("app.db");
db.exec("PRAGMA journal_mode = WAL;");
db.close();
```

## 34: What files does WAL mode create?

WAL mode uses two extra files next to the database: `app.db-wal` holds recent changes, and `app.db-shm` is a shared memory index. Both are normal and should stay next to the main file. Copy the database with a backup tool or `VACUUM INTO`, not by copying only the main file while the app runs.

## 35: What is a checkpoint?

A checkpoint copies pages from the WAL file back into the main database file. SQLite does this automatically when the WAL grows past about 1000 pages. You can also run `PRAGMA wal_checkpoint(TRUNCATE);` to force it and shrink the WAL file.

## 36: What is the difference between a rollback journal and WAL?

The rollback journal mode writes the old page content to a journal file before changing the database. Readers and writers block each other during a commit. WAL writes new pages to a separate log. Readers keep a consistent snapshot while the writer works, which gives more concurrency. WAL also needs the database file to be on a local disk, not a network share.

## 37: What is PRAGMA in SQLite?

`PRAGMA` is a SQLite-specific statement that reads or sets engine options. Examples are `PRAGMA foreign_keys = ON`, `PRAGMA journal_mode = WAL`, and `PRAGMA table_info(users)`. Some pragmas are per connection (like `foreign_keys`), and some are stored in the file (like `journal_mode`).

## 38: What does PRAGMA table_info do?

It lists the columns of a table, including their names, declared types, whether they are NOT NULL, default values and primary key position.

```sql
PRAGMA table_info(users);
```

## 39: What is the sqlite_master table?

`sqlite_master` is a system table that stores the schema of the database: tables, indexes, views and triggers, along with their `CREATE` statements. You can query it to list objects.

```sql
SELECT type, name FROM sqlite_master WHERE type = 'table';
```

## 40: How do you use a parameter in a SQL query safely?

Use a placeholder (`?`) in the SQL and pass the value separately. SQLite then treats the value as data, not as SQL code, which prevents SQL injection. Never build a query by joining strings that contain user input.

```js
// Safe
db.prepare("SELECT * FROM users WHERE email = ?").get(req.query.email);

// Unsafe: SQL injection risk
db.prepare(`SELECT * FROM users WHERE email = '${req.query.email}'`).get();
```

## 41: What is a prepared statement?

A prepared statement is a SQL statement that SQLite parses and plans once. You can then run it many times with different values. In Node.js, `db.prepare(sql)` creates it, and you call `.run()`, `.get()` or `.all()` on the result.

## 42: How do you run many inserts quickly?

Wrap them in one transaction and reuse one prepared statement. The example below uses `better-sqlite3`, which has a `transaction()` helper. Without a transaction, SQLite commits each insert separately, which is slow because each commit waits for the disk.

```js
const insert = db.prepare("INSERT INTO users (name) VALUES (?)");
const addMany = db.transaction((names) => {
  for (const name of names) insert.run(name);
});
addMany(["Ana", "Ben", "Chris"]);
```

## 43: What is db.transaction in better-sqlite3?

`db.transaction(fn)` wraps a function so that calling it runs the function inside a transaction. If the function throws, the transaction rolls back. If it returns normally, the transaction commits. It returns a new function you call like the original.

## 44: What is the difference between run, get and all?

`run()` executes a statement that changes data and returns info such as `changes` and `lastInsertRowid`. `get()` returns the first row as an object, or `undefined` if there are no rows. `all()` returns an array of every row. Use `run()` for `INSERT`, `UPDATE` and `DELETE`, `get()` for one row, and `all()` for lists.

## 45: What is a JOIN?

A JOIN combines rows from two or more tables based on a condition. `INNER JOIN` keeps only matching rows. `LEFT JOIN` keeps every row from the left table, and fills the right side with NULL when there is no match.

```sql
SELECT u.name, p.title
FROM users u
LEFT JOIN posts p ON p.user_id = u.id;
```

## 46: What aggregate functions does SQLite have?

SQLite has `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()` and `GROUP_CONCAT()`. Combine them with `GROUP BY` to get totals per group. Use `HAVING` to filter groups after aggregation.

```sql
SELECT user_id, COUNT(*) AS post_count
FROM posts
GROUP BY user_id
HAVING COUNT(*) > 5;
```

## 47: What is the difference between WHERE and HAVING?

`WHERE` filters individual rows before grouping. `HAVING` filters groups after `GROUP BY` and aggregates. You cannot use an aggregate like `COUNT(*)` in a `WHERE` clause.

## 48: What is a subquery?

A subquery is a `SELECT` inside another statement. It can appear in `WHERE`, in `FROM`, or in the select list. A subquery in `WHERE` can filter rows by a value calculated from another query.

```sql
SELECT name FROM users
WHERE id IN (SELECT user_id FROM posts WHERE title LIKE 'SQL%');
```

## 49: What is a trigger?

A trigger is SQL code that runs automatically when a row is inserted, updated or deleted. Triggers can keep an audit log or update a summary table. Use them sparingly, because they hide work that happens during a normal write.

```sql
CREATE TRIGGER users_updated
AFTER UPDATE ON users
BEGIN
  UPDATE users SET updated_at = datetime('now') WHERE id = NEW.id;
END;
```

## 50: How do you back up a SQLite database?

The safest options are the `VACUUM INTO` statement, the online backup API, or the `sqlite3` shell `.backup` command. They create a consistent copy even while the app writes. Copying the `.db` file by hand can produce a broken copy, especially in WAL mode, if writes happen during the copy.

```sql
VACUUM INTO '/backups/app-2026-12-09.db';
```

# Moderate Questions (51-100)

## 51: What is the built-in node:sqlite module?

`node:sqlite` is a SQLite client that ships inside Node.js, so you do not install a native package. You load it with `require('node:sqlite')` or `import { DatabaseSync } from 'node:sqlite'`. It exposes a synchronous API through `DatabaseSync` and `StatementSync`. In current released Node.js docs it is marked as a release candidate, so its API may still change. Check the docs for your exact Node.js version before you rely on it in production.

## 52: Which Node.js versions have node:sqlite?

It was added as an experimental module in Node.js 22.5.0. In Node.js 22.13.0 and 23.4.0 it no longer needs the `--experimental-sqlite` flag. Check the Node.js docs for your version, because the stability label has changed over time and newer nightly builds list it as stable.

## 53: What is the difference between node:sqlite and better-sqlite3?

Both are synchronous SQLite clients for Node.js. `node:sqlite` is built in, so there is no package to install and no native build step. `better-sqlite3` is a third-party npm package with a long track record, a richer API (such as `db.transaction()`, `db.pragma()` and user-defined functions), and prebuilt binaries for many platforms. Pick `node:sqlite` when you want zero dependencies and your needs are basic. Pick `better-sqlite3` when you need its extra features and are fine with a native dependency.

## 54: How do you install better-sqlite3?

Install it with npm. The package includes prebuilt binaries for common platforms, so most installs do not compile anything. If no prebuild matches your Node.js version or OS, npm builds it from source, which needs a C++ toolchain and Python.

```sh
npm install better-sqlite3
```

## 55: Is better-sqlite3 synchronous?

Yes. Its methods block the event loop until the query finishes. For short local queries this is fast and simple. For long queries, keep them short, move heavy work to a worker thread, or split the job into smaller queries.

## 56: What does db.pragma do in better-sqlite3?

`db.pragma()` runs a PRAGMA and returns the result. It is a shortcut that avoids writing `db.prepare('PRAGMA ...').get()`.

```js
const Database = require("better-sqlite3");
const db = new Database("app.db");

db.pragma("journal_mode = WAL");
db.pragma("foreign_keys = ON");
console.log(db.pragma("journal_mode", { simple: true })); // 'wal'
```

## 57: What is a recommended set of PRAGMAs for a Node.js app?

For a typical single-server app, many teams set `journal_mode = WAL`, `synchronous = NORMAL`, `foreign_keys = ON` and a `busy_timeout`. With WAL, `synchronous = NORMAL` is usually safe against app crashes. It can lose the last committed transactions after a power loss, so measure the trade-off for your data.

```js
db.pragma("journal_mode = WAL");
db.pragma("synchronous = NORMAL");
db.pragma("foreign_keys = ON");
db.pragma("busy_timeout = 5000");
```

## 58: How do you handle migrations in SQLite?

Keep numbered SQL files (for example `001-create-users.sql`), and store the current version in the database. SQLite stores a schema version in the file header, which you can read and set with `PRAGMA user_version`. Apply the files in order inside a transaction, then bump the version. Many teams use a small migration library instead.

```js
const version = db.pragma("user_version", { simple: true });
if (version < 1) {
  db.exec("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT NOT NULL);");
  db.pragma("user_version = 1");
}
```

## 59: What does PRAGMA user_version do?

`user_version` is a 32-bit integer stored in the database header that you control. SQLite does not use it itself. Apps use it to track which migration has run. Read it with `PRAGMA user_version;` and set it with `PRAGMA user_version = 2;`.

## 60: What is ALTER TABLE in SQLite and what can it do?

SQLite's `ALTER TABLE` supports renaming a table, renaming a column, adding a column, and dropping a column (since SQLite 3.35). It cannot change a column's type or constraints directly. For those changes, the usual approach is to create a new table, copy the rows, drop the old table and rename the new one, inside a transaction.

```sql
ALTER TABLE users ADD COLUMN last_login TEXT;
ALTER TABLE users RENAME COLUMN name TO full_name;
```

## 61: What is the best way to change a column type in SQLite?

Create a new table with the new definition, copy the data with `INSERT INTO new SELECT ... FROM old`, drop the old table, and rename the new table to the old name. Run this in a transaction, and turn foreign keys off during the swap if other tables reference the old table.

## 62: What is an upsert in SQLite?

An upsert inserts a row, and updates it if a unique constraint conflicts. SQLite uses `INSERT ... ON CONFLICT ... DO UPDATE`. Use `excluded` to refer to the values you tried to insert.

```sql
INSERT INTO page_views (page, views)
VALUES ('/home', 1)
ON CONFLICT (page) DO UPDATE SET views = views + 1;
```

## 63: What does INSERT OR REPLACE do, and why be careful with it?

`INSERT OR REPLACE` deletes the existing row that conflicts and inserts the new one. This means the row gets a new rowid if you did not set one, and any `ON DELETE` actions or triggers for the deleted row run. For updates that keep the row, prefer the upsert form (`ON CONFLICT DO UPDATE`).

## 64: What are the main differences between the Node.js SQLite clients for binding NULL?

In both `node:sqlite` and `better-sqlite3`, JavaScript `null` maps to SQL `NULL`, and `undefined` is not a valid bind value. Check your inputs before binding, so you do not pass `undefined` by accident.

## 65: How do you read a BLOB in Node.js?

SQLite stores binary data as a BLOB. `better-sqlite3` returns BLOB values as `Buffer` objects, and you can insert a `Buffer` directly. With `node:sqlite`, BLOB values are returned as `Uint8Array` objects.

```js
const fs = require("node:fs");
const Database = require("better-sqlite3");
const db = new Database("files.db");

db.exec("CREATE TABLE IF NOT EXISTS files (name TEXT, data BLOB)");
db.prepare("INSERT INTO files (name, data) VALUES (?, ?)").run(
  "logo.png",
  fs.readFileSync("logo.png"),
);
```

## 66: What is a generated column?

A generated column is computed from other columns. It can be `VIRTUAL` (computed on read) or `STORED` (computed on write and saved). Use it for values you query often but do not want to recalculate in each query.

```sql
CREATE TABLE line_items (
  qty INTEGER,
  unit_price REAL,
  total REAL GENERATED ALWAYS AS (qty * unit_price) STORED
);
```

## 67: What is the JSON support in SQLite?

SQLite has JSON functions built in, such as `json_extract()`, `json_set()` and `json_each()`. Store JSON in a `TEXT` column, and query fields with `json_extract(column, '$.field')`. You can also index a generated column built from a JSON path to speed up lookups.

```sql
SELECT id FROM events WHERE json_extract(payload, '$.type') = 'click';
```

## 68: What is full-text search in SQLite?

SQLite has an FTS5 extension for full-text search. You create a virtual table with `USING fts5`, insert text into it, and search with `MATCH`. It supports ranking with `bm25()` and phrase or prefix queries.

```sql
CREATE VIRTUAL TABLE docs_fts USING fts5(title, body);
SELECT title FROM docs_fts WHERE docs_fts MATCH 'wal AND checkpoint';
```

## 69: Does node:sqlite or better-sqlite3 include FTS5?

It depends on how SQLite was compiled. `better-sqlite3` bundles SQLite with FTS5 enabled. The built-in `node:sqlite` module uses the SQLite that Node.js bundles, so check that `FTS5` works on your Node.js version with a quick test query before you depend on it.

## 70: What is a virtual table?

A virtual table is a table backed by code instead of a normal B-tree file. FTS5 is one example, and the R-Tree module for spatial indexes is another. You create them with `CREATE VIRTUAL TABLE` and query them with normal SQL.

## 71: How do you add a custom function to SQLite from Node.js?

`better-sqlite3` lets you register a JavaScript function with `db.function()`. The function then runs inside SQL. Keep these functions fast, because each call crosses from SQLite into JavaScript.

```js
const Database = require("better-sqlite3");
const db = new Database("app.db");

db.function("slugify", (text) => text.toLowerCase().replace(/\s+/g, "-"));
db.prepare("SELECT slugify('Hello World') AS slug").get(); // { slug: 'hello-world' }
```

## 72: What is the difference between DELETE and TRUNCATE in SQLite?

SQLite does not have `TRUNCATE`. Use `DELETE FROM table` to remove all rows. SQLite optimizes an unqualified `DELETE` with no `WHERE` clause, so it is fast. To shrink the file after big deletes, run `VACUUM`, or enable `auto_vacuum`.

## 73: What does VACUUM do?

`VACUUM` rebuilds the database file. It removes free pages left by deletes, and can reduce the file size. It needs free disk space to make a full copy and locks the database while it runs, so run it during quiet periods.

```sql
VACUUM;
```

## 74: What is auto_vacuum?

`auto_vacuum` lets SQLite reclaim free pages on each commit, instead of keeping them in the file. You must set it before you create tables, with `PRAGMA auto_vacuum = INCREMENTAL` or `FULL`. For an existing database, run `VACUUM` after you change the setting.

## 75: What does PRAGMA optimize do?

`PRAGMA optimize` runs a light analysis on tables that the connection used, and updates the statistics that the query planner uses. The SQLite docs recommend running it before a connection closes, for long-running apps once in a while.

```js
db.pragma("optimize");
db.close();
```

## 76: What is ANALYZE?

`ANALYZE` collects statistics about the data in tables and indexes. The query planner uses those statistics to pick better indexes. Run it after large data changes, or let `PRAGMA optimize` handle it.

## 77: How do you see the query plan?

Use `EXPLAIN QUERY PLAN` before a statement. The output shows whether SQLite scans the whole table or uses an index.

```sql
EXPLAIN QUERY PLAN
SELECT * FROM users WHERE email = 'ana@example.com';
-- SEARCH users USING INDEX idx_users_email (email=?)
```

## 78: What is a covering index?

A covering index contains every column a query needs, so SQLite can answer the query from the index alone without reading the table row. You build one by adding the selected columns to the index.

```sql
CREATE INDEX idx_users_email_name ON users (email, name);
SELECT name FROM users WHERE email = ?; -- answered from the index
```

## 79: What is a partial index?

A partial index covers only the rows that match a `WHERE` condition. It is smaller and faster when you often query a small subset, such as active users.

```sql
CREATE INDEX idx_active_users ON users (email) WHERE active = 1;
```

## 80: What is an expression index?

An expression index indexes the result of an expression instead of a column. Queries must use the same expression to use it. This is useful for case-insensitive lookups.

```sql
CREATE INDEX idx_users_lower_email ON users (lower(email));
SELECT * FROM users WHERE lower(email) = ?;
```

## 81: How does SQLite handle foreign key actions?

Foreign keys support `ON DELETE` and `ON UPDATE` actions such as `CASCADE`, `SET NULL`, `RESTRICT` and `NO ACTION`. The actions run only when foreign keys are enabled for the connection.

```sql
CREATE TABLE posts (
  id INTEGER PRIMARY KEY,
  user_id INTEGER REFERENCES users (id) ON DELETE CASCADE
);
```

## 82: How do you check foreign key errors?

Run `PRAGMA foreign_key_check;` to list rows that break a foreign key. Run `PRAGMA foreign_key_list(table);` to see the foreign keys on a table.

## 83: What is the difference between a unique index and a unique constraint?

In SQLite they both enforce uniqueness, and both create an index behind the scenes. A `UNIQUE` constraint is written in the table definition. A unique index is created with `CREATE UNIQUE INDEX`, and it can also be partial or use an expression.

## 84: How do you run SQLite in a Node.js web server?

Open one connection at startup and share it across requests, because the client is synchronous and cheap to reuse. Enable WAL mode, set a busy timeout, and close the connection on shutdown. Avoid opening a new connection for every request.

```js
const Database = require("better-sqlite3");
const db = new Database(process.env.DB_PATH || "app.db");
db.pragma("journal_mode = WAL");
db.pragma("foreign_keys = ON");

process.on("SIGINT", () => {
  db.close();
  process.exit(0);
});
module.exports = db;
```

## 85: Can multiple Node.js processes share one SQLite file?

Yes, but carefully. Several processes can read the file, and SQLite locks coordinate writes. With WAL mode and a busy timeout, a small number of processes on one machine works. Do not share the file over a network filesystem, because the locks are not reliable there.

## 86: What is a worker thread used for with SQLite?

Because `better-sqlite3` is synchronous, a long query blocks the event loop. A common fix is to run database work in a `worker_threads` worker, and send messages to it. Each worker opens its own connection to the file.

## 87: How do you use SQLite with async/await in Node.js?

The `node:sqlite` and `better-sqlite3` APIs are synchronous. Wrap them in an async function if you want the call sites to look async, but that does not make the query non-blocking. For async I/O on a file-based database, use a library that runs queries on a thread pool, or use libSQL's async client.

## 88: What is libSQL?

libSQL is an open source fork of SQLite that adds features such as a server mode, remote access over HTTP and WebSockets, embedded replicas and vector search. It stays compatible with the SQLite file format and SQL. Turso is the hosted service built on libSQL.

## 89: How do you use libSQL from Node.js?

Install `@libsql/client`. You can use a local file URL, or a remote Turso URL with an auth token. The client API is async, so use `await`.

```js
import { createClient } from "@libsql/client";

const client = createClient({
  url: "file:local.db",
  // For Turso: url: 'libsql://your-db.turso.io', authToken: process.env.TURSO_TOKEN
});

const result = await client.execute({
  sql: "SELECT id, name FROM users WHERE id = ?",
  args: [1],
});
console.log(result.rows);
```

## 90: What is Turso?

Turso is a hosted database service built on libSQL. You create databases in the cloud, can use embedded replicas that sync to a local file, and connect from many regions. It is useful when you like the SQLite model but need remote access and replication.

## 91: What is Cloudflare D1?

D1 is Cloudflare's managed SQLite database. You use it from Cloudflare Workers through a binding, and you manage schema with Wrangler commands. D1 is built on SQLite, so most SQL works the same, but its limits and billing are set by Cloudflare.

## 92: How do you query D1 from a Worker?

Add a D1 binding in `wrangler.toml` (or `wrangler.jsonc`), then use `env.DB` in your handler. Use `prepare()` with `?` placeholders, then `bind()`, and run it with `first()`, `all()` or `run()`.

```js
export default {
  async fetch(request, env) {
    const { results } = await env.DB.prepare(
      "SELECT id, name FROM users WHERE active = ?",
    )
      .bind(1)
      .all();
    return Response.json(results);
  },
};
```

## 93: What is db.batch in D1?

`env.DB.batch()` runs several prepared statements in one call, as a single transaction. If one statement fails, the batch rolls back. Use it for writes that must succeed together.

```js
await env.DB.batch([
  env.DB.prepare("INSERT INTO orders (id, total) VALUES (?, ?)").bind(1, 40),
  env.DB.prepare("UPDATE stock SET qty = qty - 1 WHERE sku = ?").bind("A1"),
]);
```

## 94: How is D1 different from local SQLite?

D1 runs SQLite on Cloudflare's network, so there is no local file for your app. Writes go to a primary database, and reads can be served from replicas (with D1 Read Replication). Interactive transactions are not supported the way they are in local SQLite, so use `batch()` instead of `BEGIN` and `COMMIT` in Worker code.

## 95: What is the SQLite JSON1 extension?

JSON1 was an optional extension for JSON functions. Modern SQLite builds include the JSON functions by default, so you can use `json_extract()` and related functions without a separate build step. Check the SQLite version if a function is missing.

## 96: How do you handle dates and times in SQLite?

SQLite has no separate date type. Store dates as `TEXT` in ISO 8601 format, as `INTEGER` Unix timestamps, or as `REAL` Julian day numbers. Use the built-in date functions such as `datetime('now')` and `date(created_at, '+7 days')`. Pick one format and use it everywhere.

```sql
SELECT datetime('now');
SELECT date('2026-12-09', '+7 days'); -- 2026-12-16
```

## 97: What is the difference between a temporary table and a regular table?

A `TEMP` table exists only for the connection that created it, and it is removed when the connection closes. It lives in a separate temp database. Use it for intermediate results inside a single job.

```sql
CREATE TEMP TABLE recent_orders AS
SELECT * FROM orders WHERE created_at > date('now', '-7 days');
```

## 98: How do you attach a second database file?

Use `ATTACH DATABASE 'other.db' AS other;`. The attached file gets its own schema name, so you can query `other.table_name`. Use `DETACH DATABASE other;` to remove it. Transactions can span attached databases.

```sql
ATTACH DATABASE 'archive.db' AS archive;
SELECT COUNT(*) FROM archive.orders;
```

## 99: How do you export data from SQLite to CSV?

In the `sqlite3` shell, set the mode and output file, then run the query. In Node.js, query the rows and write them with a CSV library or your own code.

```sql
.mode csv
.headers on
.output users.csv
SELECT * FROM users;
.output stdout
```

## 100: What are common mistakes when using SQLite in production?

Common mistakes include leaving WAL mode off, forgetting `foreign_keys = ON`, opening a new connection per request, keeping transactions open while doing network calls, running several writers on a network share, and skipping backups. Each one causes slow writes, lock errors or data problems that are easy to avoid with a short setup at startup.

# Advanced Questions (101-150)

## 101: How does SQLite store data on disk?

The database file is split into fixed-size pages, usually 4096 bytes by default. Tables and indexes are B-trees made of those pages. Table B-trees are keyed by rowid, and index B-trees store the indexed columns plus the rowid. The first page holds the file header and the schema table.

## 102: What is the page size and why does it matter?

The page size is the unit of I/O and caching. You set it with `PRAGMA page_size` before the first table is created, and it can be from 512 to 65536 bytes. Larger pages can help with large rows, and smaller pages can help with many small random writes. Check the value with `PRAGMA page_size;`.

## 103: What is the page cache?

SQLite keeps recently used pages in memory. You control its size with `PRAGMA cache_size`. A negative value means a size in KiB, and a positive value means a number of pages. A larger cache reduces disk reads, at the cost of memory for each connection.

## 104: How does SQLite implement isolation?

By default, SQLite gives serializable isolation. In rollback journal mode, a writer takes an exclusive lock at commit, so readers see the old data until the commit finishes. In WAL mode, each reader works on a snapshot that starts at the time its read transaction begins. A read transaction that started earlier keeps seeing that snapshot, even while a writer commits.

## 105: What is a snapshot read in WAL mode?

A reader records the WAL end mark when its transaction starts, and reads pages from the main file or from the WAL up to that point. Writers can keep appending to the WAL without changing what the reader sees. This is why readers do not block writers in WAL mode.

## 106: What can keep a WAL file from being checkpointed?

A long-running read transaction can block a checkpoint from moving past its snapshot. The WAL keeps growing until that reader ends. Keep read transactions short, and check for stuck connections if the WAL file grows without limit.

## 107: What does synchronous = FULL versus NORMAL versus OFF mean?

`synchronous` controls when SQLite calls the operating system to flush data to disk. `FULL` syncs at each commit, which is safe even on power loss. `NORMAL` syncs less often, and in WAL mode a commit is durable against app crashes, but the last commits may be lost on power loss. `OFF` skips syncing and can corrupt the database after a crash, so avoid it for real data.

## 108: What is the WAL-index?

The WAL-index is a shared memory structure in the `-shm` file. It maps database pages to their latest version in the WAL, so readers can find pages quickly. All connections on the same host share it, which is why WAL does not work well across machines.

## 109: Why should WAL mode not be used over a network file system?

WAL relies on shared memory and file locking that work only on one host. Network file systems often do not provide the locking or shared memory behavior that WAL needs, so the database can corrupt. SQLite's docs say a database on a network file system should use a client-server database instead.

## 110: How does the SQLite query planner work?

The planner estimates the cost of many possible plans, such as which index to use and the join order. It uses table statistics from `ANALYZE` when they exist, and simple rules otherwise. You can check the chosen plan with `EXPLAIN QUERY PLAN`. When the plan is wrong, add an index, update statistics, or rewrite the query.

## 111: What does the Bloom filter in SQLite do?

SQLite can build a Bloom filter for some joins, so it can skip rows that cannot match the other side. It is an internal optimization, so you do not enable it directly. Seeing it in `EXPLAIN` output tells you the planner used it.

## 112: How does SQLite handle concurrency between threads in one process?

SQLite can run in several threading modes. The default serialized mode lets many threads share one connection safely. Multi-thread mode lets threads use different connections, and each connection must be used by only one thread at a time. Node.js has a single JavaScript thread, so the main risk comes from worker threads that open their own connections.

## 113: How do the WAL checkpoint modes differ?

`PASSIVE` checkpoints what it can without waiting. `FULL` waits for writers to finish and copies all frames. `RESTART` does `FULL` and then waits for readers to stop using the WAL, so the next write starts at the beginning. `TRUNCATE` does `RESTART` and then shrinks the WAL file to zero bytes. The default automatic checkpoint is `PASSIVE`.

## 114: What is the write amplification problem with SQLite?

Each commit writes whole pages, even if only a few bytes change. A small update to a large row or a wide index can write many kilobytes. Keep rows small, keep indexes lean, and batch small writes in one transaction to reduce the total amount of page writes.

## 115: How do you design for high write throughput with SQLite?

Use WAL mode, keep one writer connection, batch writes in transactions, use prepared statements, set `synchronous = NORMAL` after you weigh the risk, and avoid unneeded indexes. Keep transactions short, because a single writer holds the write lock during the whole transaction. In a Node.js app, a queue that serializes writes can also help.

## 116: How do you safely run a schema migration on a live SQLite database?

Take a backup first. Run the migration inside a transaction, and check `PRAGMA foreign_key_check` after. When the change needs a table rebuild, create the new table, copy rows, drop the old table and rename. Disable foreign keys before the rebuild if other tables reference the table, then run `PRAGMA foreign_key_check` and turn them back on. Test the migration on a copy of production data.

```js
db.pragma("foreign_keys = OFF");
db.transaction(() => {
  db.exec(
    "CREATE TABLE users_new (id INTEGER PRIMARY KEY, full_name TEXT NOT NULL)",
  );
  db.exec("INSERT INTO users_new (id, full_name) SELECT id, name FROM users");
  db.exec("DROP TABLE users");
  db.exec("ALTER TABLE users_new RENAME TO users");
})();
db.pragma("foreign_keys = ON");
```

## 117: What does legacy_alter_table do?

`PRAGMA legacy_alter_table` controls whether `ALTER TABLE ... RENAME` updates references in triggers and views. With the modern default, a rename also updates those references. The legacy setting is useful only when you need old behavior for tools that depend on it.

## 118: How does SQLite handle schema changes while a transaction is open?

Schema changes such as `CREATE TABLE` or `ALTER TABLE` take a write lock, so they must wait for other writers. SQLite also detects when a prepared statement's schema has changed and re-prepares it when it runs again. For long-lived prepared statements in your app, this happens without extra code.

## 119: What is the SQLITE_BUSY error and how do you handle it?

`SQLITE_BUSY` means the database is locked by another connection, and the busy timeout ran out. Handle it by keeping transactions short, using `BEGIN IMMEDIATE` for writes that read first, and retrying with backoff for background jobs. Retrying a write that did not finish is safe because the transaction rolled back.

## 120: What is the difference between deferred and immediate transactions for a read-then-write flow?

A deferred transaction takes a read lock first. If it later tries to write while another writer has committed, it fails with `SQLITE_BUSY` and cannot wait for the lock safely. An immediate transaction takes the write lock at the start, so it waits in line instead. For read-then-write flows, `BEGIN IMMEDIATE` avoids the upgrade failure.

## 121: How do you make a SQLite write safe with an optimistic lock?

Add a `version` column. Read the row, then update it only if the version has not changed. Check `changes` to see whether the update matched a row, and retry or report a conflict if it did not.

```js
const result = db
  .prepare(
    "UPDATE accounts SET balance = ?, version = version + 1 WHERE id = ? AND version = ?",
  )
  .run(newBalance, id, expectedVersion);

if (result.changes === 0) {
  throw new Error("Conflict: the row was changed by another request");
}
```

## 122: How do you run SQLite with encryption?

The standard SQLite library does not encrypt by default. SQLite Encryption Extension (SEE) is a commercial option, and SQLCipher is an open source fork of SQLite with page-level AES encryption. Standard Node.js builds of `node:sqlite` and `better-sqlite3` do not use SQLCipher, so check the build you use supports the cipher, and keep keys out of source code.

## 123: What is the security risk of user-defined SQL functions and loadable extensions?

Loadable extensions run native code with the same rights as your process. Only load extensions you trust. `better-sqlite3` only lets you load extensions when you opt in with the `allowExtension` option, so keep that off unless you need it. Also limit what SQL users can run, because SQL is code for the database.

## 124: What is SQLITE_LIMIT and why does it matter?

SQLite has compile-time and run-time limits, such as the maximum SQL length, the number of bound parameters, the expression depth and the number of columns. Long `IN (...)` lists with thousands of values can hit the parameter limit. Use a JSON array with `json_each()`, or batch the list, instead of creating huge statements.

```sql
SELECT id, name FROM users
WHERE id IN (SELECT value FROM json_each(?));
-- bind: JSON.stringify(ids)
```

## 125: How do you protect a SQLite file from being read by other users on the same machine?

Set file permissions so only the app user can read and write the database and its `-wal` and `-shm` files. Keep the directory private too, because SQLite creates the side files there. Use encryption at rest if the file contains sensitive data.

## 126: How do you test code that uses SQLite?

Use a fresh in-memory database for each test, or a temp file that you delete after the test. In `node:sqlite` and `better-sqlite3`, the special name `:memory:` opens a private in-memory database. Apply your migrations in each test, so the tests match production schema.

```js
const { DatabaseSync } = require("node:sqlite");
const db = new DatabaseSync(":memory:");
db.exec("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT NOT NULL)");
```

## 127: What is the difference between :memory: and a temp file database?

`:memory:` lives only in RAM for that one connection, and it disappears when the connection closes. Each connection to `:memory:` gets its own separate database. A temp file on disk survives across connections, and a file path is the only way to share the same data between several connections or processes.

## 128: How does SQLite handle the type of a column when you compare values?

Comparisons follow rules based on storage class. An INTEGER is less than a TEXT, and NULL is never equal to anything, including NULL. Affinity also applies when a column is compared with a literal. This is why `WHERE id = '5'` can still match an INTEGER column. Use explicit casts when you need a strict comparison.

## 129: What is the collation in SQLite?

A collation defines how text values are compared and sorted. SQLite has `BINARY` (the default), `NOCASE` and `RTRIM`. You can set a collation on a column or in a query with `COLLATE`. Use `COLLATE NOCASE` for case-insensitive matches, and make sure your index uses the same collation as the query.

```sql
SELECT * FROM users WHERE email = 'ANA@EXAMPLE.COM' COLLATE NOCASE;
```

## 130: What is a window function in SQLite?

SQLite supports window functions such as `ROW_NUMBER()`, `RANK()`, `LAG()` and `LEAD()`, and aggregates used with `OVER`. They compute values across a set of related rows without collapsing them into one row per group.

```sql
SELECT name, score,
  RANK() OVER (ORDER BY score DESC) AS place
FROM results;
```

## 131: What is a common table expression (CTE)?

A CTE is a named subquery defined with `WITH`. It makes complex queries easier to read. A `WITH RECURSIVE` CTE can walk a tree or graph, such as a category hierarchy.

```sql
WITH RECURSIVE tree(id, parent_id, depth) AS (
  SELECT id, parent_id, 0 FROM categories WHERE parent_id IS NULL
  UNION ALL
  SELECT c.id, c.parent_id, t.depth + 1
  FROM categories c JOIN tree t ON c.parent_id = t.id
)
SELECT * FROM tree;
```

## 132: What is the difference between UNION and UNION ALL?

`UNION` combines two result sets and removes duplicate rows, which costs extra work. `UNION ALL` keeps every row and is faster. Use `UNION ALL` when you know the sets do not overlap, or when duplicates are fine.

## 133: How do user-defined functions affect query performance and safety?

A user-defined function you register from JavaScript runs on the same thread as the query. It must be fast and must not throw unexpected errors, because an error stops the statement. Mark pure functions as deterministic when your library supports that option, so SQLite can cache results in some cases.

## 134: How do you handle large result sets in Node.js without loading all rows?

Use an iterator instead of `all()`. With `better-sqlite3`, `stmt.iterate()` yields rows one at a time, which keeps memory low. Iterating holds a read statement open, so finish the loop quickly, and do not run writes on the same connection in the middle of it unless you know it is safe.

```js
const stmt = db.prepare("SELECT id, payload FROM events ORDER BY id");
for (const row of stmt.iterate()) {
  handle(row);
}
```

## 135: How do you monitor SQLite performance in a Node.js app?

Log slow queries by timing each `run`, `get` and `all` call, and check `EXPLAIN QUERY PLAN` for the slow ones. Watch the WAL size, the number of busy errors, and checkpoint timing. Check the file size and free pages over time, for example with `PRAGMA page_count;` and `PRAGMA freelist_count;`.

## 136: What happens when the SQLite database file is corrupted?

SQLite can detect some corruption and returns `SQLITE_CORRUPT`. Run `PRAGMA integrity_check;` to scan the file, or `PRAGMA quick_check;` for a faster check. If the file is damaged, restore from a backup, or use `.recover` in the `sqlite3` shell to salvage data from the damaged file.

## 137: How do you migrate from SQLite to PostgreSQL or MySQL?

Export the schema and rewrite types that differ, such as `AUTOINCREMENT` and `INTEGER PRIMARY KEY`, boolean storage, and date functions. Export the data in batches with `SELECT`, and load it into the target in one transaction per batch. Check row counts and sample values after each load, and run your tests against the new database.

## 138: When should you move off SQLite?

Consider a server database when many app servers must write to the same data, when you need fine-grained user permissions, when write volume saturates one writer, or when you need cross-region replication and hot standby. Before you move, measure: a well-tuned SQLite setup handles more load than many teams expect.

## 139: How does SQLite compare to a key-value store like Redis?

SQLite is a relational database with SQL, indexes, constraints and transactions, and it stores data on disk. Redis is an in-memory key-value store, with data structures such as lists and sets, and it is often used as a cache. Use SQLite for durable relational data on one machine, and Redis for fast shared state across many servers.

## 140: What is the role of the sqlite3 CLI in production work?

The `sqlite3` shell is useful for checks, backups with `.backup`, and manual fixes during an incident. Use it carefully on a live file, because a write from the shell can block the app. Prefer read-only mode for investigation.

```sh
sqlite3 -readonly app.db "SELECT COUNT(*) FROM users;"
```

## 141: How do you design a schema for SQLite in an app with many small writes?

Keep the most frequent write path simple. Use an `INTEGER PRIMARY KEY` for fast inserts, avoid wide indexes on hot tables, and move counters or logs to a separate table so the main data is not rewritten. Batch writes in transactions, and consider a separate database file for logs that are written often.

## 142: What is the difference between PRAGMA foreign_keys and deferred foreign key checks?

`foreign_keys` turns on enforcement for the connection. A `DEFERRABLE INITIALLY DEFERRED` constraint is checked only at commit, not at each statement. This lets you insert rows in any order inside a transaction, as long as everything is valid at commit.

```sql
CREATE TABLE a (
  id INTEGER PRIMARY KEY,
  b_id INTEGER REFERENCES b (id) DEFERRABLE INITIALLY DEFERRED
);
```

## 143: How do you use SQLite with Node.js worker threads safely?

Each worker should open its own connection to the file, and run WAL mode with a busy timeout. Do not pass a connection object between threads. Send plain data in messages, and keep write transactions short so workers do not block each other. Close the connection when the worker exits.

## 144: How do large sorts and joins use memory and temp storage?

Large sorts, joins and `GROUP BY` queries can use temporary storage, and SQLite writes it to a temp file when it grows beyond the cache. You can control this with `PRAGMA temp_store` and `PRAGMA cache_size`. For very large joins, add indexes or split the query into smaller steps.

## 145: How do you run SQLite in a serverless environment?

Local files do not persist between serverless invocations, so SQLite is a poor fit for functions that need shared writes. Use a hosted SQLite service such as Turso (libSQL) or Cloudflare D1, or use an embedded replica that syncs from a remote primary. Read-only data bundled with the function can use a local SQLite file.

## 146: How does the libSQL embedded replica work?

An embedded replica is a local SQLite file that syncs from a remote libSQL primary. Reads run locally and are fast. Writes go to the primary, and the local file gets updated when the replica syncs. Check the sync guarantees in your library docs, because a read right after a write can see older data until the sync finishes.

## 147: What is the risk of using SQLite with a network-mounted volume in containers?

A container volume on a network file system, such as NFS or some cloud file shares, can break file locks and shared memory that SQLite needs. Writes may corrupt the file or fail with lock errors. Put the database on a local volume (such as a Docker named volume on the host disk), and back it up separately.

## 148: How do you handle timeouts and long transactions in a Node.js API?

Keep the transaction to database work only, and do the network calls and file I/O before or after it. Set a busy timeout. If a request must hold a transaction, put a time limit on it, and roll back if it runs too long. Long transactions hold the write lock, so every other write waits.

## 149: How do you design a backup and restore plan for SQLite?

Take regular online backups with `VACUUM INTO` or the backup API, store them off the server, and test the restore. Keep the WAL and main file together when you copy by hand, or stop writes first. Keep several generations of backups, and check the restored copy with `PRAGMA integrity_check`.

## 150: What would you check first if SQLite writes are slow in production?

Check the journal mode, and confirm WAL is on. Look for long-running transactions and busy errors. Check whether the WAL keeps growing, which suggests a stuck reader. Run `EXPLAIN QUERY PLAN` on the slow queries, look for missing indexes, and review the `synchronous` setting and the disk latency of the host.
