# MariaDB Interview Questions and Answers

_Last updated: December 9, 2026_

150 MariaDB interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target MariaDB 12.3 LTS, the latest long term support release, and mention 11.8 LTS and 11.4 LTS where the behavior differs. Node.js examples use the official `mariadb` connector (version 3.x) from npm.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is MariaDB?](#1-what-is-mariadb)
- [2: Where did MariaDB come from?](#2-where-did-mariadb-come-from)
- [3: What does the name MariaDB mean?](#3-what-does-the-name-mariadb-mean)
- [4: What is the default port of MariaDB?](#4-what-is-the-default-port-of-mariadb)
- [5: What is an LTS release in MariaDB?](#5-what-is-an-lts-release-in-mariadb)
- [6: What is the difference between a rolling release and an LTS release?](#6-what-is-the-difference-between-a-rolling-release-and-an-lts-release)
- [7: How do you start MariaDB with Docker?](#7-how-do-you-start-mariadb-with-docker)
- [8: Which command-line client do you use to connect to MariaDB?](#8-which-command-line-client-do-you-use-to-connect-to-mariadb)
- [9: What is a database in MariaDB?](#9-what-is-a-database-in-mariadb)
- [10: What is a table?](#10-what-is-a-table)
- [11: How do you create a table?](#11-how-do-you-create-a-table)
- [12: What is a primary key?](#12-what-is-a-primary-key)
- [13: What does AUTO_INCREMENT do?](#13-what-does-auto_increment-do)
- [14: What are the most common data types in MariaDB?](#14-what-are-the-most-common-data-types-in-mariadb)
- [15: What is the difference between CHAR and VARCHAR?](#15-what-is-the-difference-between-char-and-varchar)
- [16: What is the difference between DECIMAL and FLOAT?](#16-what-is-the-difference-between-decimal-and-float)
- [17: How do you insert rows into a table?](#17-how-do-you-insert-rows-into-a-table)
- [18: How do you read data from a table?](#18-how-do-you-read-data-from-a-table)
- [19: How does the WHERE clause work?](#19-how-does-the-where-clause-work)
- [20: How do you sort and limit results?](#20-how-do-you-sort-and-limit-results)
- [21: How do you update and delete rows?](#21-how-do-you-update-and-delete-rows)
- [22: What is the difference between NULL and an empty string?](#22-what-is-the-difference-between-null-and-an-empty-string)
- [23: What are aggregate functions?](#23-what-are-aggregate-functions)
- [24: How does GROUP BY work?](#24-how-does-group-by-work)
- [25: What is a JOIN?](#25-what-is-a-join)
- [26: What is an index?](#26-what-is-an-index)
- [27: How do you create an index?](#27-how-do-you-create-an-index)
- [28: What is a foreign key?](#28-what-is-a-foreign-key)
- [29: What does ON DELETE CASCADE do?](#29-what-does-on-delete-cascade-do)
- [30: What is a transaction?](#30-what-is-a-transaction)
- [31: What is autocommit?](#31-what-is-autocommit)
- [32: How do you use a transaction?](#32-how-do-you-use-a-transaction)
- [33: What is a storage engine?](#33-what-is-a-storage-engine)
- [34: Which storage engines does MariaDB have?](#34-which-storage-engines-does-mariadb-have)
- [35: What is the character set and why does it matter?](#35-what-is-the-character-set-and-why-does-it-matter)
- [36: What is a collation?](#36-what-is-a-collation)
- [37: What is the information_schema database?](#37-what-is-the-information_schema-database)
- [38: How do you see the tables in a database?](#38-how-do-you-see-the-tables-in-a-database)
- [39: How do you create a user and give privileges?](#39-how-do-you-create-a-user-and-give-privileges)
- [40: How do you back up a database?](#40-how-do-you-back-up-a-database)
- [41: What is the NOW function?](#41-what-is-the-now-function)
- [42: How do you search text with LIKE?](#42-how-do-you-search-text-with-like)
- [43: What does DISTINCT do?](#43-what-does-distinct-do)
- [44: What is a view?](#44-what-is-a-view)
- [45: What is a subquery?](#45-what-is-a-subquery)
- [46: What is the difference between DELETE and TRUNCATE?](#46-what-is-the-difference-between-delete-and-truncate)
- [47: How do you check the MariaDB version?](#47-how-do-you-check-the-mariadb-version)
- [48: How do you install the MariaDB driver for Node.js?](#48-how-do-you-install-the-mariadb-driver-for-nodejs)
- [49: How do you connect to MariaDB from Node.js?](#49-how-do-you-connect-to-mariadb-from-nodejs)
- [50: How do you pass values safely to a query in Node.js?](#50-how-do-you-pass-values-safely-to-a-query-in-nodejs)

### Moderate Questions (51-100)

- [51: What is a connection pool and why use one?](#51-what-is-a-connection-pool-and-why-use-one)
- [52: How do you create a pool with the mariadb Node.js connector?](#52-how-do-you-create-a-pool-with-the-mariadb-nodejs-connector)
- [53: Why must you release a pooled connection?](#53-why-must-you-release-a-pooled-connection)
- [54: Can you run a query directly on the pool?](#54-can-you-run-a-query-directly-on-the-pool)
- [55: How do you close the pool when the app stops?](#55-how-do-you-close-the-pool-when-the-app-stops)
- [56: What does the connectionLimit option control?](#56-what-does-the-connectionlimit-option-control)
- [57: How do you insert many rows efficiently in Node.js?](#57-how-do-you-insert-many-rows-efficiently-in-nodejs)
- [58: How do you use named placeholders?](#58-how-do-you-use-named-placeholders)
- [59: How do transactions work in Node.js with this connector?](#59-how-do-transactions-work-in-nodejs-with-this-connector)
- [60: What is the result of an INSERT in the Node.js connector?](#60-what-is-the-result-of-an-insert-in-the-nodejs-connector)
- [61: How do you get rows as arrays instead of objects?](#61-how-do-you-get-rows-as-arrays-instead-of-objects)
- [62: How do you handle duplicate key errors?](#62-how-do-you-handle-duplicate-key-errors)
- [63: What is INSERT ... ON DUPLICATE KEY UPDATE?](#63-what-is-insert--on-duplicate-key-update)
- [64: What is the difference between INSERT IGNORE and ON DUPLICATE KEY UPDATE?](#64-what-is-the-difference-between-insert-ignore-and-on-duplicate-key-update)
- [65: Why should you avoid REPLACE INTO?](#65-why-should-you-avoid-replace-into)
- [66: What is a composite index and how does the order matter?](#66-what-is-a-composite-index-and-how-does-the-order-matter)
- [67: What does EXPLAIN show?](#67-what-does-explain-show)
- [68: What is the difference between EXPLAIN and ANALYZE in MariaDB?](#68-what-is-the-difference-between-explain-and-analyze-in-mariadb)
- [69: What is the slow query log?](#69-what-is-the-slow-query-log)
- [70: What is the difference between a clustered and a secondary index in InnoDB?](#70-what-is-the-difference-between-a-clustered-and-a-secondary-index-in-innodb)
- [71: What is a covering index?](#71-what-is-a-covering-index)
- [72: What is the difference between WHERE and HAVING?](#72-what-is-the-difference-between-where-and-having)
- [73: What are window functions?](#73-what-are-window-functions)
- [74: What is a common table expression (CTE)?](#74-what-is-a-common-table-expression-cte)
- [75: How does a recursive CTE work?](#75-how-does-a-recursive-cte-work)
- [76: How does a JSON column work in MariaDB?](#76-how-does-a-json-column-work-in-mariadb)
- [77: How do you index a JSON value?](#77-how-do-you-index-a-json-value)
- [78: What is a generated column?](#78-what-is-a-generated-column)
- [79: What is a sequence in MariaDB?](#79-what-is-a-sequence-in-mariadb)
- [80: What is a system-versioned table?](#80-what-is-a-system-versioned-table)
- [81: What is the difference between a foreign key and an application-level check?](#81-what-is-the-difference-between-a-foreign-key-and-an-application-level-check)
- [82: What is a CHECK constraint?](#82-what-is-a-check-constraint)
- [83: How do you add a column to a large table with little downtime?](#83-how-do-you-add-a-column-to-a-large-table-with-little-downtime)
- [84: What is keyset pagination and why is it faster than OFFSET?](#84-what-is-keyset-pagination-and-why-is-it-faster-than-offset)
- [85: How do you handle a deadlock in Node.js?](#85-how-do-you-handle-a-deadlock-in-nodejs)
- [86: How do you keep the order of locks the same to avoid deadlocks?](#86-how-do-you-keep-the-order-of-locks-the-same-to-avoid-deadlocks)
- [87: What is the default transaction isolation level in MariaDB?](#87-what-is-the-default-transaction-isolation-level-in-mariadb)
- [88: What is the difference between READ COMMITTED and REPEATABLE READ?](#88-what-is-the-difference-between-read-committed-and-repeatable-read)
- [89: How do you lock rows for an update?](#89-how-do-you-lock-rows-for-an-update)
- [90: What is a stored procedure?](#90-what-is-a-stored-procedure)
- [91: What is a trigger?](#91-what-is-a-trigger)
- [92: What is an event in MariaDB?](#92-what-is-an-event-in-mariadb)
- [93: What is GROUP_CONCAT and what is its limit?](#93-what-is-group_concat-and-what-is-its-limit)
- [94: What is JSON_ARRAYAGG?](#94-what-is-json_arrayagg)
- [95: How does INSERT ... RETURNING work?](#95-how-does-insert--returning-work)
- [96: How do you check the current connections to the server?](#96-how-do-you-check-the-current-connections-to-the-server)
- [97: What is max_connections?](#97-what-is-max_connections)
- [98: How do you connect to MariaDB over TLS from Node.js?](#98-how-do-you-connect-to-mariadb-over-tls-from-nodejs)
- [99: What are the common causes of a slow query?](#99-what-are-the-common-causes-of-a-slow-query)
- [100: How do you change a server setting that persists after restart?](#100-how-do-you-change-a-server-setting-that-persists-after-restart)

### Advanced Questions (101-150)

- [101: How does MariaDB differ from MySQL in practice?](#101-how-does-mariadb-differ-from-mysql-in-practice)
- [102: What are the main differences in authentication between MariaDB and MySQL 8?](#102-what-are-the-main-differences-in-authentication-between-mariadb-and-mysql-8)
- [103: How does InnoDB store data internally?](#103-how-does-innodb-store-data-internally)
- [104: What is the InnoDB buffer pool?](#104-what-is-the-innodb-buffer-pool)
- [105: What is the redo log and why does it matter?](#105-what-is-the-redo-log-and-why-does-it-matter)
- [106: What is the undo log and how does MVCC use it?](#106-what-is-the-undo-log-and-how-does-mvcc-use-it)
- [107: What are gap locks and next-key locks?](#107-what-are-gap-locks-and-next-key-locks)
- [108: How do you diagnose a deadlock?](#108-how-do-you-diagnose-a-deadlock)
- [109: What is the difference between a covering index and index condition pushdown?](#109-what-is-the-difference-between-a-covering-index-and-index-condition-pushdown)
- [110: How does the optimizer choose a join method?](#110-how-does-the-optimizer-choose-a-join-method)
- [111: What are optimizer statistics and how do you refresh them?](#111-what-are-optimizer-statistics-and-how-do-you-refresh-them)
- [112: What is a Galera Cluster?](#112-what-is-a-galera-cluster)
- [113: How does Galera certification work?](#113-how-does-galera-certification-work)
- [114: Why do Galera tables need a primary key?](#114-why-do-galera-tables-need-a-primary-key)
- [115: What is flow control in Galera?](#115-what-is-flow-control-in-galera)
- [116: What is the difference between SST and IST in Galera?](#116-what-is-the-difference-between-sst-and-ist-in-galera)
- [117: What is an arbitrator in Galera and when do you need one?](#117-what-is-an-arbitrator-in-galera-and-when-do-you-need-one)
- [118: What does wsrep_sync_wait do?](#118-what-does-wsrep_sync_wait-do)
- [119: What is MaxScale?](#119-what-is-maxscale)
- [120: How do you configure read/write splitting with MaxScale?](#120-how-do-you-configure-readwrite-splitting-with-maxscale)
- [121: What is the difference between readwritesplit and readconnroute in MaxScale?](#121-what-is-the-difference-between-readwritesplit-and-readconnroute-in-maxscale)
- [122: How does MaxScale handle failover?](#122-how-does-maxscale-handle-failover)
- [123: How do you manage MaxScale at runtime?](#123-how-do-you-manage-maxscale-at-runtime)
- [124: What is GTID in MariaDB?](#124-what-is-gtid-in-mariadb)
- [125: How does semi-synchronous replication work?](#125-how-does-semi-synchronous-replication-work)
- [126: What are the binlog formats and which one should you use?](#126-what-are-the-binlog-formats-and-which-one-should-you-use)
- [127: How do you do point-in-time recovery?](#127-how-do-you-do-point-in-time-recovery)
- [128: What is parallel replication?](#128-what-is-parallel-replication)
- [129: What is multi-source replication?](#129-what-is-multi-source-replication)
- [130: What is the Aria storage engine?](#130-what-is-the-aria-storage-engine)
- [131: What is the Spider storage engine?](#131-what-is-the-spider-storage-engine)
- [132: What is ColumnStore?](#132-what-is-columnstore)
- [133: What is MyRocks?](#133-what-is-myrocks)
- [134: How do you partition a table?](#134-how-do-you-partition-a-table)
- [135: Why must the partition key be part of the primary key?](#135-why-must-the-partition-key-be-part-of-the-primary-key)
- [136: How do you tune innodb_buffer_pool_size for a server?](#136-how-do-you-tune-innodb_buffer_pool_size-for-a-server)
- [137: What does thread_handling pool-of-threads do?](#137-what-does-thread_handling-pool-of-threads-do)
- [138: How do you encrypt data at rest in MariaDB?](#138-how-do-you-encrypt-data-at-rest-in-mariadb)
- [139: What is the server_audit plugin?](#139-what-is-the-server_audit-plugin)
- [140: How do you make sure the app is safe from SQL injection in Node.js?](#140-how-do-you-make-sure-the-app-is-safe-from-sql-injection-in-nodejs)
- [141: How do you handle a deadlock or lock timeout safely in production?](#141-how-do-you-handle-a-deadlock-or-lock-timeout-safely-in-production)
- [142: What is the difference between a hot row and a hot index in InnoDB?](#142-what-is-the-difference-between-a-hot-row-and-a-hot-index-in-innodb)
- [143: How do you plan capacity for a MariaDB server?](#143-how-do-you-plan-capacity-for-a-mariadb-server)
- [144: What is a read replica and what can go wrong with it?](#144-what-is-a-read-replica-and-what-can-go-wrong-with-it)
- [145: How do you migrate a database from MySQL 8 to MariaDB?](#145-how-do-you-migrate-a-database-from-mysql-8-to-mariadb)
- [146: What is the difference between a physical and a logical backup?](#146-what-is-the-difference-between-a-physical-and-a-logical-backup)
- [147: How does mariadb-backup keep a consistent copy while the server runs?](#147-how-does-mariadb-backup-keep-a-consistent-copy-while-the-server-runs)
- [148: What is the purpose of the innodb_deadlock_detect setting?](#148-what-is-the-purpose-of-the-innodb_deadlock_detect-setting)
- [149: How do you handle schema changes on a large table with no downtime?](#149-how-do-you-handle-schema-changes-on-a-large-table-with-no-downtime)
- [150: How do you design a MariaDB setup for a high traffic Node.js app?](#150-how-do-you-design-a-mariadb-setup-for-a-high-traffic-nodejs-app)

---

# Easy Questions (1-50)

## 1: What is MariaDB?

MariaDB is an open source relational database management system (RDBMS). It uses SQL to store and query data in tables, and it is a community-driven fork of MySQL. It is available for Linux, Windows, macOS, and in Docker and Kubernetes images.

## 2: Where did MariaDB come from?

Michael "Monty" Widenius, one of the original MySQL authors, started MariaDB in 2009. The project was created after Oracle's acquisition of Sun Microsystems, which owned MySQL. The MariaDB Foundation and MariaDB plc now work on the project.

## 3: What does the name MariaDB mean?

MariaDB is named after Maria, the younger daughter of Michael Widenius. The name was chosen to sit next to MySQL, which was named after his older daughter My.

## 4: What is the default port of MariaDB?

MariaDB listens on port 3306 by default, the same port as MySQL. You can change it with the `port` option in the server configuration.

## 5: What is an LTS release in MariaDB?

An LTS (long term support) release gets security and bug fixes for a longer period than a normal release. Starting with MariaDB 12.3, the `.3` release of each major version is an LTS. MariaDB 11.8, 11.4 and 10.11 are also LTS releases that still get maintenance.

## 6: What is the difference between a rolling release and an LTS release?

A rolling release, such as 13.0 or 13.1, gets new features and short-term support. An LTS release gets only bug and security fixes for several years, so it is better for production systems that need stability.

## 7: How do you start MariaDB with Docker?

You can run the official image from Docker Hub. The example below sets the root password and maps port 3306 to the host.

```shell
docker run --name mariadb-dev \
  -e MARIADB_ROOT_PASSWORD=my-secret-pw \
  -p 3306:3306 \
  -d mariadb:12.3
```

## 8: Which command-line client do you use to connect to MariaDB?

The main client is called `mariadb`. For compatibility, the `mysql` command still works because it is installed as a link to the same client.

```shell
mariadb -u root -p -h 127.0.0.1 -P 3306
```

## 9: What is a database in MariaDB?

A database is a named container for tables, views, stored procedures and other objects. You create one with `CREATE DATABASE`, and you pick it for a session with `USE`.

```sql
CREATE DATABASE shop CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
USE shop;
```

## 10: What is a table?

A table stores rows of data in a fixed set of columns. Each column has a name and a data type. Every row is one record.

## 11: How do you create a table?

You use `CREATE TABLE` and list the columns, their types and the constraints.

```sql
CREATE TABLE customers (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE,
  full_name VARCHAR(120) NOT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

## 12: What is a primary key?

A primary key is a column or set of columns that uniquely identifies each row. A table can have only one primary key, and its columns cannot be NULL. InnoDB stores the table's rows in primary key order.

## 13: What does AUTO_INCREMENT do?

AUTO_INCREMENT gives a new integer value to a row when you insert it without a value for that column. The value is usually used for the primary key. Gaps can appear in the sequence, for example after a rolled back insert.

## 14: What are the most common data types in MariaDB?

The common types are INT for whole numbers, BIGINT for large whole numbers, DECIMAL for money, VARCHAR for text with a limit, TEXT for long text, DATETIME for date and time, and BOOLEAN, which is stored as TINYINT(1). JSON also exists, but in MariaDB it is an alias for LONGTEXT with a check that the value is valid JSON.

## 15: What is the difference between CHAR and VARCHAR?

CHAR has a fixed length and pads values with spaces. VARCHAR stores only the characters you give it, plus a length prefix. Use CHAR for values that always have the same length, such as country codes.

## 16: What is the difference between DECIMAL and FLOAT?

DECIMAL stores exact numbers, so it is the right choice for money. FLOAT and DOUBLE store approximate binary values, which can give small rounding errors.

## 17: How do you insert rows into a table?

You use `INSERT INTO` with a column list and one or more rows of values. Multi-row inserts are faster than one insert per row.

```sql
INSERT INTO customers (email, full_name)
VALUES
  ('ana@example.com', 'Ana Lopez'),
  ('ben@example.com', 'Ben Carter');
```

## 18: How do you read data from a table?

You use `SELECT` with the columns you want and a `FROM` clause. Use `*` to read all columns, but list the columns in production code.

```sql
SELECT id, email FROM customers;
```

## 19: How does the WHERE clause work?

WHERE filters rows before the result is returned. It accepts comparison operators, AND, OR, NOT, IN, BETWEEN, LIKE and IS NULL.

```sql
SELECT id, email
FROM customers
WHERE created_at >= '2026-01-01'
  AND email LIKE '%@example.com';
```

## 20: How do you sort and limit results?

Use `ORDER BY` to sort and `LIMIT` to return only some rows. `ORDER BY column DESC` sorts from the highest value to the lowest.

```sql
SELECT id, full_name
FROM customers
ORDER BY created_at DESC
LIMIT 10;
```

## 21: How do you update and delete rows?

`UPDATE` changes existing rows and `DELETE` removes them. Both should almost always have a WHERE clause, because without it they touch every row in the table.

```sql
UPDATE customers SET full_name = 'Ana Lopez-Smith' WHERE id = 1;
DELETE FROM customers WHERE id = 2;
```

## 22: What is the difference between NULL and an empty string?

NULL means the value is unknown or missing. An empty string is a real value with zero characters. Use `IS NULL` or `IS NOT NULL` to test for NULL, because `= NULL` never returns true.

## 23: What are aggregate functions?

Aggregate functions calculate one result from many rows. The common ones are COUNT, SUM, AVG, MIN and MAX.

```sql
SELECT COUNT(*) AS total_customers FROM customers;
```

## 24: How does GROUP BY work?

GROUP BY puts rows with the same value in one or more columns into a group. You then apply aggregate functions to each group. HAVING filters the groups, while WHERE filters rows before grouping.

```sql
SELECT country, COUNT(*) AS customers
FROM customers
GROUP BY country
HAVING COUNT(*) > 10;
```

## 25: What is a JOIN?

A JOIN combines rows from two or more tables based on a condition. INNER JOIN returns only the rows that match on both sides. LEFT JOIN returns all rows from the left table and NULLs for missing matches on the right.

```sql
SELECT c.full_name, o.id AS order_id
FROM customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.id;
```

## 26: What is an index?

An index is a separate data structure that lets MariaDB find rows without reading the whole table. InnoDB uses B-tree indexes by default. Indexes speed up reads but slow down writes a little, because each index must be updated too.

## 27: How do you create an index?

You use `CREATE INDEX` or define the index in `CREATE TABLE`. A unique index also stops duplicate values.

```sql
CREATE INDEX idx_orders_customer ON orders (customer_id);
CREATE UNIQUE INDEX idx_customers_email ON customers (email);
```

## 28: What is a foreign key?

A foreign key links a column in one table to the primary key or a unique key in another table. It keeps references valid, so you cannot insert an order for a customer that does not exist.

```sql
CREATE TABLE orders (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  customer_id INT UNSIGNED NOT NULL,
  total DECIMAL(10, 2) NOT NULL,
  CONSTRAINT fk_orders_customer
    FOREIGN KEY (customer_id) REFERENCES customers (id)
    ON DELETE CASCADE
);
```

## 29: What does ON DELETE CASCADE do?

When the parent row is deleted, the database also deletes the child rows that point to it. Other options are RESTRICT, NO ACTION, SET NULL and SET DEFAULT.

## 30: What is a transaction?

A transaction groups several statements into one unit of work. Either all of the statements are saved with COMMIT, or none of them are with ROLLBACK. Transactions keep data consistent when something fails halfway.

## 31: What is autocommit?

Autocommit is a session setting that is on by default. When it is on, each statement is its own transaction and is saved right away. You turn it off with `SET autocommit = 0` or start a transaction with `START TRANSACTION`.

## 32: How do you use a transaction?

You start the transaction, run the statements, then commit. If an error happens, you roll back.

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

## 33: What is a storage engine?

A storage engine decides how MariaDB stores and reads table data. Each table can use its own engine. InnoDB is the default and the right choice for most applications because it supports transactions and foreign keys.

## 34: Which storage engines does MariaDB have?

The main ones are InnoDB, Aria, MyRocks, ColumnStore, Spider, MEMORY and CONNECT. InnoDB is for general transactional work. Aria is crash-safe and is used for internal tables. ColumnStore is for analytics on large data sets.

## 35: What is the character set and why does it matter?

The character set decides which characters a column can store. Use `utf8mb4` for full Unicode, including emoji. Older `utf8` in MySQL and MariaDB is a 3-byte subset and can cause errors with emoji.

## 36: What is a collation?

A collation defines how text is compared and sorted, including whether comparisons are case-sensitive. For example, `utf8mb4_general_ci` is case-insensitive, and `utf8mb4_bin` compares exact bytes.

## 37: What is the information_schema database?

information_schema is a read-only database that holds metadata about the server, such as tables, columns, indexes and privileges. You can query it to check the structure of a schema.

```sql
SELECT column_name, data_type
FROM information_schema.columns
WHERE table_schema = 'shop' AND table_name = 'customers';
```

## 38: How do you see the tables in a database?

You run `SHOW TABLES` for the current database, or `DESCRIBE` on one table to see its columns.

```sql
SHOW TABLES;
DESCRIBE customers;
```

## 39: How do you create a user and give privileges?

You use `CREATE USER` and `GRANT`. Give each application user only the privileges it needs, and avoid using root from an app.

```sql
CREATE USER 'shop_app'@'%' IDENTIFIED BY 'a-strong-password';
GRANT SELECT, INSERT, UPDATE, DELETE ON shop.* TO 'shop_app'@'%';
FLUSH PRIVILEGES;
```

## 40: How do you back up a database?

MariaDB ships `mariadb-dump`, a logical backup tool that writes SQL statements. The `mysqldump` name also works. For large databases, physical backups with `mariadb-backup` are faster.

```shell
mariadb-dump --single-transaction --routines --triggers shop > shop.sql
```

## 41: What is the NOW function?

`NOW()` returns the current date and time of the session. `CURRENT_TIMESTAMP` is a synonym. `CURDATE()` returns only the date.

## 42: How do you search text with LIKE?

LIKE matches a pattern. The percent sign matches any number of characters, and the underscore matches one character. A pattern that starts with a percent sign cannot use a normal index, so the search reads more rows.

```sql
SELECT full_name FROM customers WHERE full_name LIKE 'Ana%';
```

## 43: What does DISTINCT do?

DISTINCT removes duplicate rows from the result. It applies to the whole selected row, so every selected column must match for two rows to be duplicates.

```sql
SELECT DISTINCT country FROM customers;
```

## 44: What is a view?

A view is a saved SELECT query that you can query like a table. Views hide complex joins and can limit which columns a user sees. A view does not store data unless it is a materialized view made another way.

```sql
CREATE VIEW active_customers AS
SELECT id, email FROM customers WHERE deleted_at IS NULL;
```

## 45: What is a subquery?

A subquery is a SELECT inside another statement. It can appear in the WHERE clause, in the FROM clause or in the select list. Correlated subqueries use values from the outer query, so they run once per outer row.

```sql
SELECT id, full_name
FROM customers
WHERE id IN (SELECT customer_id FROM orders WHERE total > 500);
```

## 46: What is the difference between DELETE and TRUNCATE?

DELETE removes rows one at a time, can use a WHERE clause and can be rolled back inside a transaction. TRUNCATE empties the whole table, resets AUTO_INCREMENT and is a DDL statement that causes an implicit commit.

## 47: How do you check the MariaDB version?

You run `SELECT VERSION()` in a SQL session. The output includes the version and sometimes a MariaDB tag, so you can tell it apart from MySQL.

```sql
SELECT VERSION();
```

## 48: How do you install the MariaDB driver for Node.js?

The official driver is the `mariadb` package on npm. It has a Promise API that you can use with async and await.

```shell
npm install mariadb
```

## 49: How do you connect to MariaDB from Node.js?

You call `createConnection` with the host, user, password and database. The function returns a Promise. Always close the connection when you finish.

```javascript
const mariadb = require("mariadb");

async function main() {
  const conn = await mariadb.createConnection({
    host: "127.0.0.1",
    port: 3306,
    user: "shop_app",
    password: process.env.DB_PASSWORD,
    database: "shop",
  });

  try {
    const rows = await conn.query("SELECT id, email FROM customers LIMIT 5");
    console.log(rows);
  } finally {
    await conn.end();
  }
}

main().catch(console.error);
```

## 50: How do you pass values safely to a query in Node.js?

Use `?` placeholders and pass the values as an array. The connector escapes each value, which stops SQL injection. Never build SQL by joining user input into the string.

```javascript
const rows = await conn.query(
  "SELECT id, email FROM customers WHERE email = ?",
  [userEmail],
);
```

# Moderate Questions (51-100)

## 51: What is a connection pool and why use one?

A connection pool keeps a set of open connections and hands them out when code needs one. Opening a new connection for every request is slow and can exhaust the server's connection limit. The pool reuses connections, so an app needs far fewer of them.

## 52: How do you create a pool with the mariadb Node.js connector?

You call `createPool` once when the app starts, then get a connection for each unit of work. The `connectionLimit` option sets the maximum number of open connections.

```javascript
const mariadb = require("mariadb");

const pool = mariadb.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: "shop",
  connectionLimit: 10,
});

module.exports = pool;
```

## 53: Why must you release a pooled connection?

A connection taken with `getConnection` is not returned to the pool until you call `release`. If you forget, the pool runs out of connections and new requests wait until they time out. Use `try` and `finally` so the release always runs.

```javascript
const pool = require("./pool");

async function countCustomers() {
  let conn;
  try {
    conn = await pool.getConnection();
    const rows = await conn.query("SELECT COUNT(*) AS total FROM customers");
    return rows[0].total;
  } finally {
    if (conn) conn.release();
  }
}
```

## 54: Can you run a query directly on the pool?

Yes. `pool.query` gets a connection, runs the statement and releases the connection for you. It is the simplest form for a single statement. Use a dedicated connection when you need several statements in one transaction.

```javascript
const rows = await pool.query("SELECT id, email FROM customers LIMIT 5");
```

## 55: How do you close the pool when the app stops?

You call `pool.end()` and await it. This closes the idle connections and stops new ones from being opened. Call it in a shutdown handler so the process exits cleanly.

```javascript
process.on("SIGTERM", async () => {
  await pool.end();
  process.exit(0);
});
```

## 56: What does the connectionLimit option control?

It sets the maximum number of connections the pool keeps open at one time. It should fit within the server's `max_connections` value, shared with all of the app instances. A common mistake is to set it higher than the server can handle.

## 57: How do you insert many rows efficiently in Node.js?

Use `batch` on a connection. It runs one prepared statement with many sets of values, which is much faster than a loop of single inserts.

```javascript
const rows = [
  ["ana@example.com", "Ana Lopez"],
  ["ben@example.com", "Ben Carter"],
];

const result = await conn.batch(
  "INSERT INTO customers (email, full_name) VALUES (?, ?)",
  rows,
);
console.log(result.affectedRows);
```

## 58: How do you use named placeholders?

Set `namedPlaceholders: true` in the connection or pool options. Then write `:name` in the SQL and pass an object with the values. This makes long queries easier to read than many question marks.

```javascript
const pool = mariadb.createPool({
  host: "127.0.0.1",
  user: "shop_app",
  password: process.env.DB_PASSWORD,
  database: "shop",
  namedPlaceholders: true,
});

const rows = await pool.query(
  "SELECT id, email FROM customers WHERE created_at >= :since AND country = :country",
  { since: "2026-01-01", country: "GE" },
);
```

## 59: How do transactions work in Node.js with this connector?

You take one connection from the pool, call `beginTransaction`, run the statements, then call `commit`. On an error, call `rollback` in the catch block and release the connection in finally.

```javascript
async function transfer(fromId, toId, amount) {
  const conn = await pool.getConnection();
  try {
    await conn.beginTransaction();
    await conn.query("UPDATE accounts SET balance = balance - ? WHERE id = ?", [
      amount,
      fromId,
    ]);
    await conn.query("UPDATE accounts SET balance = balance + ? WHERE id = ?", [
      amount,
      toId,
    ]);
    await conn.commit();
  } catch (err) {
    await conn.rollback();
    throw err;
  } finally {
    conn.release();
  }
}
```

## 60: What is the result of an INSERT in the Node.js connector?

An INSERT, UPDATE or DELETE returns an OK packet object, not an array of rows. The object has `affectedRows` and, for inserts with an AUTO_INCREMENT column, `insertId`.

```javascript
const res = await conn.query(
  "INSERT INTO customers (email, full_name) VALUES (?, ?)",
  ["cara@example.com", "Cara Dole"],
);
console.log(res.insertId, res.affectedRows);
```

## 61: How do you get rows as arrays instead of objects?

Set `rowsAsArray: true` in the options. Each row then comes back as an array of values in column order. This can save memory for large result sets, but the code is harder to read.

## 62: How do you handle duplicate key errors?

The connector throws an error with `err.code` set to `ER_DUP_ENTRY`. Check that code and return a clear message to the user. Do not rely on the text of the message, because it can change.

```javascript
try {
  await conn.query("INSERT INTO customers (email, full_name) VALUES (?, ?)", [
    email,
    name,
  ]);
} catch (err) {
  if (err.code === "ER_DUP_ENTRY") {
    throw new Error("This email is already registered");
  }
  throw err;
}
```

## 63: What is INSERT ... ON DUPLICATE KEY UPDATE?

It inserts a row, and if a unique key already has that value, it updates the existing row instead. It is useful for counters and upserts. The update part can read the values from the new row, and the row is counted as two changes in the affected rows result when it is updated.

```sql
INSERT INTO page_views (page, views)
VALUES ('/home', 1)
ON DUPLICATE KEY UPDATE views = views + 1;
```

## 64: What is the difference between INSERT IGNORE and ON DUPLICATE KEY UPDATE?

INSERT IGNORE skips the row when it causes a duplicate key or certain other errors, and it turns some errors into warnings. ON DUPLICATE KEY UPDATE changes the existing row. Use IGNORE only when you truly want to skip bad rows, because it can hide real problems.

## 65: Why should you avoid REPLACE INTO?

REPLACE deletes the old row and inserts a new one. This fires delete triggers, changes the AUTO_INCREMENT value and can break foreign keys with ON DELETE CASCADE. ON DUPLICATE KEY UPDATE is usually the safer choice.

## 66: What is a composite index and how does the order matter?

A composite index covers several columns in a fixed order. MariaDB can use it for queries that filter on the first column, or on the first and second columns, but not for queries that filter only on the second column. This is called the leftmost prefix rule.

```sql
CREATE INDEX idx_orders_status_date ON orders (status, created_at);

-- Uses the index
SELECT id FROM orders WHERE status = 'paid' AND created_at > '2026-01-01';

-- Usually cannot use the index
SELECT id FROM orders WHERE created_at > '2026-01-01';
```

## 67: What does EXPLAIN show?

EXPLAIN shows the plan the optimizer picked: the table order, the index used, the estimated rows and the extra work such as temporary tables or filesort. Use it to find queries that scan too many rows.

```sql
EXPLAIN SELECT id, email FROM customers WHERE email = 'ana@example.com';
```

## 68: What is the difference between EXPLAIN and ANALYZE in MariaDB?

EXPLAIN shows the estimated plan without running the query. `ANALYZE` runs the statement and shows the actual row counts and timings next to the estimates. Because it runs the query, use it carefully on statements that write data.

```sql
ANALYZE SELECT o.id FROM orders o JOIN customers c ON c.id = o.customer_id WHERE c.country = 'GE';
```

## 69: What is the slow query log?

The slow query log records statements that take longer than `long_query_time` seconds. It helps you find queries worth tuning. You can turn it on at runtime and check the output file.

```sql
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;
```

## 70: What is the difference between a clustered and a secondary index in InnoDB?

The clustered index is the primary key, and the table rows are stored in it. A secondary index stores the indexed columns plus the primary key value. A lookup through a secondary index needs a second step to read the row, unless the index covers the query.

## 71: What is a covering index?

A covering index contains every column that a query reads, so MariaDB can answer the query from the index alone. The EXPLAIN output shows "Using index" in that case. Covering indexes are a good way to speed up hot queries.

## 72: What is the difference between WHERE and HAVING?

WHERE filters single rows before grouping, and it cannot use aggregate functions. HAVING filters groups after aggregation, and it can use aggregate functions such as COUNT or SUM.

## 73: What are window functions?

Window functions calculate a value for each row using a set of related rows, without collapsing them like GROUP BY does. MariaDB supports them from version 10.2. Common ones are ROW_NUMBER, RANK, LAG and LEAD.

```sql
SELECT
  customer_id,
  total,
  ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY created_at DESC) AS order_rank
FROM orders;
```

## 74: What is a common table expression (CTE)?

A CTE is a named query defined with `WITH` at the start of a statement. It makes complex queries easier to read and can be used more than once in the same statement. MariaDB supports CTEs from version 10.2.

```sql
WITH paid_orders AS (
  SELECT customer_id, total FROM orders WHERE status = 'paid'
)
SELECT customer_id, SUM(total) AS lifetime_value
FROM paid_orders
GROUP BY customer_id;
```

## 75: How does a recursive CTE work?

A recursive CTE refers to itself. It starts with an anchor query, then repeats the recursive part until no new rows appear. It is used for tree data such as categories or org charts.

```sql
WITH RECURSIVE tree AS (
  SELECT id, parent_id, name, 0 AS depth FROM categories WHERE parent_id IS NULL
  UNION ALL
  SELECT c.id, c.parent_id, c.name, t.depth + 1
  FROM categories c
  JOIN tree t ON c.parent_id = t.id
)
SELECT * FROM tree;
```

## 76: How does a JSON column work in MariaDB?

A JSON column stores text that must be valid JSON. MariaDB checks the value on insert, and you query it with functions such as JSON_VALUE, JSON_QUERY and JSON_EXTRACT. Keep frequently searched fields in normal columns, and use JSON for flexible data.

```sql
CREATE TABLE events (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  payload JSON NOT NULL
);

SELECT id, JSON_VALUE(payload, '$.user.email') AS email
FROM events
WHERE JSON_VALUE(payload, '$.type') = 'signup';
```

## 77: How do you index a JSON value?

You create a generated column from the JSON path and index that column. The index then speeds up lookups by that value. MariaDB does not index inside a JSON document directly.

```sql
ALTER TABLE events
  ADD COLUMN event_type VARCHAR(40)
    AS (JSON_VALUE(payload, '$.type')) VIRTUAL,
  ADD INDEX idx_events_type (event_type);
```

## 78: What is a generated column?

A generated column gets its value from an expression on other columns in the same row. VIRTUAL columns are computed on read, and PERSISTENT (also written STORED) columns are saved on disk. You can index a generated column.

## 79: What is a sequence in MariaDB?

A sequence is a database object that returns a new number each time you ask for one. MariaDB added CREATE SEQUENCE in version 10.3. It can be shared by several tables, unlike AUTO_INCREMENT, which belongs to one column.

```sql
CREATE SEQUENCE invoice_seq START WITH 1000 INCREMENT BY 1;
SELECT NEXT VALUE FOR invoice_seq;
```

## 80: What is a system-versioned table?

A system-versioned table keeps the history of every row. Each change stores the old version with a time range. You can query the table as it looked at a past time with `FOR SYSTEM_TIME`. It is useful for audits.

```sql
CREATE TABLE prices (
  id INT PRIMARY KEY,
  amount DECIMAL(10, 2) NOT NULL
) WITH SYSTEM VERSIONING;

SELECT * FROM prices
FOR SYSTEM_TIME AS OF TIMESTAMP '2026-06-01 00:00:00';
```

## 81: What is the difference between a foreign key and an application-level check?

A foreign key is enforced by the database for every connection, so no code path can skip it. An application check can be bypassed by a script, a second service or a manual change. Use foreign keys for data that must always be valid.

## 82: What is a CHECK constraint?

A CHECK constraint tests each row against an expression and rejects rows where the expression is false. MariaDB enforces CHECK constraints from version 10.2.1 onward.

```sql
ALTER TABLE orders
  ADD CONSTRAINT chk_orders_total CHECK (total >= 0);
```

## 83: How do you add a column to a large table with little downtime?

You use online DDL. Newer MariaDB versions can add many columns without rebuilding the table. Specify `ALGORITHM` and `LOCK` in the statement so MariaDB stops with an error instead of silently locking the table.

```sql
ALTER TABLE orders
  ADD COLUMN source VARCHAR(30) NULL,
  ALGORITHM = INSTANT;
```

## 84: What is keyset pagination and why is it faster than OFFSET?

Keyset pagination asks for the rows after the last key you saw, such as the last id. OFFSET makes MariaDB read and throw away all the skipped rows, so deep pages get slower. Keyset pages use an index range and stay fast.

```javascript
const rows = await pool.query(
  "SELECT id, email FROM customers WHERE id > ? ORDER BY id LIMIT 50",
  [lastSeenId],
);
```

## 85: How do you handle a deadlock in Node.js?

A deadlock happens when two transactions wait for each other, and InnoDB rolls one of them back. The error code is `ER_LOCK_DEADLOCK`. The usual fix is to retry the whole transaction a few times, because the second try often succeeds.

```javascript
async function withRetry(fn, attempts = 3) {
  for (let i = 1; i <= attempts; i++) {
    try {
      return await fn();
    } catch (err) {
      if (err.code !== "ER_LOCK_DEADLOCK" || i === attempts) throw err;
    }
  }
}
```

## 86: How do you keep the order of locks the same to avoid deadlocks?

Always update rows in the same order, such as by ascending id, across all code paths. Keep transactions short and avoid waiting for user input inside them. Shorter transactions hold locks for less time.

## 87: What is the default transaction isolation level in MariaDB?

InnoDB uses REPEATABLE READ by default. Within one transaction, repeated plain reads see the same snapshot. You can change it for a session with `SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED`.

## 88: What is the difference between READ COMMITTED and REPEATABLE READ?

READ COMMITTED gives each statement a fresh snapshot, so a transaction can see rows that other transactions committed in between. REPEATABLE READ keeps one snapshot for the whole transaction. READ COMMITTED can reduce gap locking, which helps write-heavy workloads.

## 89: How do you lock rows for an update?

You run `SELECT ... FOR UPDATE` inside a transaction. The selected rows are locked until the transaction commits or rolls back. Other writers must wait, so this is useful for read-then-write logic such as stock counts.

```javascript
const conn = await pool.getConnection();
try {
  await conn.beginTransaction();
  const [item] = await conn.query(
    "SELECT stock FROM products WHERE id = ? FOR UPDATE",
    [productId],
  );
  if (item.stock < 1) throw new Error("Out of stock");
  await conn.query("UPDATE products SET stock = stock - 1 WHERE id = ?", [
    productId,
  ]);
  await conn.commit();
} catch (err) {
  await conn.rollback();
  throw err;
} finally {
  conn.release();
}
```

## 90: What is a stored procedure?

A stored procedure is a named block of SQL that lives on the server and is called with `CALL`. It can take parameters and use control flow such as IF and WHILE. Procedures reduce network round trips, but logic in SQL is harder to test and version than app code.

```sql
DELIMITER //
CREATE PROCEDURE add_credit(IN cust_id INT, IN amount DECIMAL(10, 2))
BEGIN
  UPDATE customers SET credit = credit + amount WHERE id = cust_id;
END //
DELIMITER ;

CALL add_credit(1, 25.00);
```

## 91: What is a trigger?

A trigger runs SQL automatically before or after an INSERT, UPDATE or DELETE on a table. Triggers are useful for audit logs but can hide behavior, so document them well.

## 92: What is an event in MariaDB?

An event is a scheduled task that the MariaDB event scheduler runs, similar to a cron job inside the database. You turn the scheduler on with `event_scheduler`, then create the event with a schedule.

```sql
SET GLOBAL event_scheduler = ON;

CREATE EVENT purge_old_sessions
  ON SCHEDULE EVERY 1 DAY
  DO DELETE FROM sessions WHERE last_seen < NOW() - INTERVAL 30 DAY;
```

## 93: What is GROUP_CONCAT and what is its limit?

GROUP_CONCAT joins values from a group into one string. The result is cut off at the `group_concat_max_len` session variable, which is 1024 bytes by default in MariaDB. Raise the value for long results.

```sql
SET SESSION group_concat_max_len = 1000000;
SELECT customer_id, GROUP_CONCAT(id ORDER BY id) AS order_ids
FROM orders
GROUP BY customer_id;
```

## 94: What is JSON_ARRAYAGG?

JSON_ARRAYAGG collects values from a group into a JSON array. It is available from MariaDB 10.5. It is an alternative to GROUP_CONCAT when you want valid JSON output.

```sql
SELECT customer_id, JSON_ARRAYAGG(total) AS totals
FROM orders
GROUP BY customer_id;
```

## 95: How does INSERT ... RETURNING work?

MariaDB 10.5 and later can return columns from rows that an INSERT just wrote. This saves a second query to read the generated id or default values. Check the version you run, because the feature is not available in older MariaDB or in MySQL.

```sql
INSERT INTO customers (email, full_name)
VALUES ('dan@example.com', 'Dan Ortiz')
RETURNING id, created_at;
```

## 96: How do you check the current connections to the server?

You use `SHOW PROCESSLIST` or query the `information_schema.PROCESSLIST` view. You can stop a runaway query with `KILL` followed by its process id.

```sql
SHOW FULL PROCESSLIST;
KILL 1234;
```

## 97: What is max_connections?

`max_connections` is the maximum number of client connections the server accepts at one time. When the limit is reached, new clients get the "Too many connections" error. Size it with the pool limits of all your app instances in mind.

## 98: How do you connect to MariaDB over TLS from Node.js?

Pass an `ssl` option with the server's CA certificate. Encrypting the connection protects passwords and data in transit, especially when the database is on another network.

```javascript
const fs = require("node:fs");
const mariadb = require("mariadb");

const pool = mariadb.createPool({
  host: "db.internal.example.com",
  user: "shop_app",
  password: process.env.DB_PASSWORD,
  database: "shop",
  ssl: {
    ca: fs.readFileSync("/etc/ssl/certs/mariadb-ca.pem"),
  },
});
```

## 99: What are the common causes of a slow query?

The usual causes are a missing index, a function on an indexed column in WHERE, reading many more rows than needed, a SELECT * that fetches large columns, and sorting without an index. Check EXPLAIN first, then add or change the index.

```sql
-- The index on created_at is not used because of the function
SELECT id FROM orders WHERE DATE(created_at) = '2026-06-01';

-- Rewritten with a range, so the index can be used
SELECT id FROM orders
WHERE created_at >= '2026-06-01' AND created_at < '2026-06-02';
```

## 100: How do you change a server setting that persists after restart?

Global settings that you change with `SET GLOBAL` last until the restart. To keep them, put the setting in a configuration file under the `[mariadb]` group, for example in `/etc/mysql/mariadb.conf.d/50-server.cnf`.

```ini
[mariadb]
innodb_buffer_pool_size = 2G
max_connections = 200
```

# Advanced Questions (101-150)

## 101: How does MariaDB differ from MySQL in practice?

Both share a common history, but they have diverged. MariaDB has its own GTID format, system-versioned tables, sequences, Aria, ColumnStore, Spider and MyRocks. MySQL 8 has its own features such as the caching_sha2_password default, the JSON binary format and InnoDB Cluster. Many SQL statements still work on both, but dumps, replication setups and auth settings need checking when you move between them.

## 102: What are the main differences in authentication between MariaDB and MySQL 8?

MariaDB uses mysql_native_password by default for user accounts, and root on Linux often uses the unix_socket plugin. MySQL 8 defaults to caching_sha2_password. MariaDB has the ed25519 plugin for stronger passwords, and the connector must support the plugin you choose. Check the auth plugin of each user before you migrate a server.

## 103: How does InnoDB store data internally?

InnoDB stores each table in a clustered B-tree keyed by the primary key, split into 16 KB pages by default. Secondary indexes point to the primary key. Changes go to the buffer pool in memory and to the redo log on disk, and pages are written back later.

## 104: What is the InnoDB buffer pool?

The buffer pool is the memory area that caches table data and index pages. It is the most important memory setting for InnoDB. A common starting point is to give it most of the RAM on a dedicated database server.

```ini
[mariadb]
innodb_buffer_pool_size = 12G
innodb_buffer_pool_instances = 8
```

## 105: What is the redo log and why does it matter?

The redo log records page changes so that committed data survives a crash. On restart, InnoDB replays it. The setting `innodb_flush_log_at_trx_commit` controls how often the log is flushed to disk. The value 1 is safest, while 2 is faster but can lose up to about a second of commits on an OS crash.

## 106: What is the undo log and how does MVCC use it?

The undo log keeps the previous versions of changed rows. A consistent read reads the version that was current when its snapshot was taken, so readers do not block writers. The undo log is also used for rollback.

## 107: What are gap locks and next-key locks?

Gap locks lock the space between index records, which stops other transactions from inserting rows into that range. Next-key locks combine a record lock and a gap lock. Under REPEATABLE READ these locks prevent phantom rows, but they can cause surprising lock waits and deadlocks.

## 108: How do you diagnose a deadlock?

Read the output of `SHOW ENGINE INNODB STATUS` for the last deadlock. It lists both transactions, the locks they hold and wait for, and the statement that was rolled back. You can also enable `innodb_print_all_deadlocks` to log every deadlock to the error log.

```sql
SHOW ENGINE INNODB STATUS\G
SET GLOBAL innodb_print_all_deadlocks = ON;
```

## 109: What is the difference between a covering index and index condition pushdown?

A covering index lets MariaDB answer the query from the index alone. Index condition pushdown moves part of the WHERE check into the storage engine, so rows that fail the check are not read from the table. Both reduce work, but in different ways.

## 110: How does the optimizer choose a join method?

MariaDB uses the index nested loop join when the inner table has a usable index. When there is no index, it uses join buffering and can build a hash join. The optimizer uses table statistics, so stale statistics can lead to a bad join order. Check the plan with `ANALYZE` on a copy of production data when you tune a query.

## 111: What are optimizer statistics and how do you refresh them?

The optimizer estimates row counts from index statistics and, when they exist, from column histograms. Run `ANALYZE TABLE` after large data changes to refresh them. Histograms help with skewed columns, such as a status column where most rows have one value.

```sql
ANALYZE TABLE orders PERSISTENT FOR ALL;
```

## 112: What is a Galera Cluster?

Galera Cluster is a synchronous multi-primary replication solution for InnoDB. Every node can accept writes, and a transaction commits only after it is certified by the cluster. MariaDB Galera Cluster is built into MariaDB Server releases from 10.1 onward, with the wsrep API as the replication layer.

## 113: How does Galera certification work?

When a transaction commits, its write set is sent to all nodes. Each node checks the write set against transactions that committed in the meantime. If two transactions changed the same row, the later one fails with a certification error. The application must retry that transaction.

## 114: Why do Galera tables need a primary key?

Galera replicates rows based on the primary key, so tables without one can cause poor performance and conflict problems. Each table should have a primary key, and InnoDB is the recommended engine for replicated data.

## 115: What is flow control in Galera?

If a node falls behind, it sends a flow control message that pauses writes on the whole cluster until it catches up. This keeps nodes close together, but a slow node can slow down every writer. Watch `wsrep_flow_control_paused` to see how often it happens.

## 116: What is the difference between SST and IST in Galera?

A State Snapshot Transfer (SST) copies the full data set to a joining node. It is slow for large data sets. An Incremental State Transfer (IST) sends only the write sets the node missed, which is much faster. The joiner uses IST when the missing changes are still in the donor's gcache.

## 117: What is an arbitrator in Galera and when do you need one?

A Galera arbitrator (garbd) is a lightweight node that takes part in quorum votes but stores no data. It helps an even-numbered cluster keep a majority after a node failure. Use an odd number of data nodes or an arbitrator, so the cluster can avoid split brain.

## 118: What does wsrep_sync_wait do?

It makes a read wait until the node has applied all transactions that the cluster had committed when the read started. This gives read-your-writes consistency when you read from a different node than the one you wrote to. The cost is extra latency on each read.

## 119: What is MaxScale?

MaxScale is a database proxy from MariaDB. It sits between the app and the database servers and can route reads and writes, monitor the servers, filter queries, and manage failover. Apps connect to MaxScale instead of to a single server.

## 120: How do you configure read/write splitting with MaxScale?

You define a server list, a monitor and a service with the readwritesplit router, then open a listener. Writes go to the primary and reads are spread across replicas. The configuration lives in `maxscale.cnf` in the MaxScale configuration directory.

```ini
[Primary]
type = server
address = 10.0.0.10
port = 3306

[Replica1]
type = server
address = 10.0.0.11
port = 3306

[Monitor]
type = monitor
module = mariadbmon
servers = Primary,Replica1
user = maxscale_monitor
password = monitor-pass
monitor_interval = 2000ms

[RW-Service]
type = service
router = readwritesplit
servers = Primary,Replica1
user = maxscale_user
password = maxscale-pass

[RW-Listener]
type = listener
service = RW-Service
protocol = MariaDBClient
port = 4006
```

## 121: What is the difference between readwritesplit and readconnroute in MaxScale?

readwritesplit reads the SQL and sends each statement to the right server, so it needs to parse queries. readconnroute decides only once per connection, based on a server type or group, so it is simpler and has less overhead. Use readconnroute for Galera clusters where every node is equal.

## 122: How does MaxScale handle failover?

The MariaDB Monitor (mariadbmon) watches the primary. If the primary fails, the monitor can promote a replica to primary and update the other replicas to follow it. Automatic failover needs careful settings, such as enough replicas and the right timeouts, to avoid promoting the wrong node.

## 123: How do you manage MaxScale at runtime?

You use `maxctrl`, the command-line tool, or its REST API. You can list servers and services, drain a server, switch the primary, and reload configuration without a restart in many cases.

```shell
maxctrl list servers
maxctrl list services
maxctrl call command mariadbmon switchover Monitor Replica1 Primary
```

## 124: What is GTID in MariaDB?

A GTID identifies a transaction as domain, server and sequence, for example 0-1-100. The gtid_domain_id value lets you run multi-source and parallel replication with clear identifiers. MariaDB GTID is not the same as the MySQL GTID format, so you cannot mix them across the two products.

## 125: How does semi-synchronous replication work?

With semi-synchronous replication, the primary waits until at least one replica has received the transaction before the commit returns to the client. This lowers the risk of data loss on failover, but it adds latency. Enable it with the semi-sync plugin on both sides.

## 126: What are the binlog formats and which one should you use?

The binlog can record statements (STATEMENT), row changes (ROW), or a mix (MIXED). ROW is the most accurate for replication, because it copies the actual row changes and avoids problems with non-deterministic functions. STATEMENT is smaller but can drift between primary and replica.

## 127: How do you do point-in-time recovery?

You restore the latest full backup, then replay the binary log from the backup position up to just before the bad event. The `mariadb-binlog` tool reads the log files and can stop at a time or position.

```shell
mariadb-binlog --stop-datetime="2026-06-01 09:15:00" mariadb-bin.000042 | mariadb -u root -p
```

## 128: What is parallel replication?

Parallel replication applies transactions on the replica in several threads. MariaDB groups transactions that committed together on the primary, so they can run at the same time on the replica. Set `slave_parallel_threads` to the number of threads you want.

## 129: What is multi-source replication?

Multi-source replication lets one replica receive changes from more than one primary. It is useful for merging data from several shards or branches into a reporting server. Each source has its own connection name in the replica settings.

## 130: What is the Aria storage engine?

Aria is a crash-safe engine that replaces MyISAM for internal use. MariaDB uses it for internal temporary tables and for some system tables. It can also be used for user tables that do not need transactions.

## 131: What is the Spider storage engine?

Spider is a storage engine that forwards queries to remote tables on other servers. It is used for sharding and for partitioning data across several MariaDB instances. It hides the sharding from the application, which only sees one table.

## 132: What is ColumnStore?

ColumnStore is a columnar storage engine for analytics. It stores each column separately, so queries that read few columns over many rows are fast. Use it for reporting on large data sets, and keep transactional work in InnoDB.

## 133: What is MyRocks?

MyRocks is a storage engine based on RocksDB, a log-structured key-value store. It compresses data well and suits write-heavy workloads. It has some limits compared to InnoDB, so check the docs for the features you need before you pick it.

## 134: How do you partition a table?

You split a large table into parts by a key, such as RANGE on a date column. MariaDB supports RANGE, LIST, HASH and KEY partitions. Queries that filter on the partition key can skip partitions that do not match, which is called partition pruning.

```sql
CREATE TABLE logs (
  id BIGINT UNSIGNED NOT NULL,
  created_at DATE NOT NULL,
  message TEXT,
  PRIMARY KEY (id, created_at)
)
PARTITION BY RANGE COLUMNS (created_at) (
  PARTITION p2025 VALUES LESS THAN ('2026-01-01'),
  PARTITION p2026 VALUES LESS THAN ('2027-01-01'),
  PARTITION pmax VALUES LESS THAN (MAXVALUE)
);
```

## 135: Why must the partition key be part of the primary key?

MariaDB needs the partition key in every unique key, including the primary key, so it can check uniqueness inside one partition. Without it, the server could not guarantee that a value is unique across all partitions. Add the partition column to the primary key when you create the table.

## 136: How do you tune innodb_buffer_pool_size for a server?

On a dedicated server, set it to a large share of RAM, such as 60 to 75 percent, and leave room for the OS, connections and temporary tables. Check the hit ratio and the free pages in `SHOW ENGINE INNODB STATUS` after a load period. Change it only when the server has room, because a large buffer pool can cause swapping.

## 137: What does thread_handling pool-of-threads do?

It changes how the server handles client threads. Instead of one thread per connection, a fixed pool of worker threads serves many connections. This helps when there are many idle or short-lived connections, but it can add latency for long queries.

## 138: How do you encrypt data at rest in MariaDB?

You load the file_key_management plugin with a key file, then enable encryption for tables with `innodb_encrypt_tables` or per table with `ENCRYPTED=YES`. MariaDB encrypts the table files and redo and undo logs, so a stolen disk does not expose the data. Keep the key file separate from the data.

## 139: What is the server_audit plugin?

server_audit is the MariaDB Audit Plugin. It logs connections, queries and table access to a file or to syslog. It helps with compliance, but it adds overhead, so filter the events you log.

## 140: How do you make sure the app is safe from SQL injection in Node.js?

Use placeholders for every value, use allow lists for column and table names, and keep `multipleStatements` off, which is the default. Give the app user the smallest set of privileges. Placeholders handle values, but they cannot protect identifiers such as column names, so check those yourself.

## 141: How do you handle a deadlock or lock timeout safely in production?

Retry only on errors that are safe to retry, such as `ER_LOCK_DEADLOCK` and `ER_LOCK_WAIT_TIMEOUT`, and only when the transaction is idempotent. Use a bounded number of retries with a short backoff. Log the error with the query and the transaction name, so you can find the hot rows.

## 142: What is the difference between a hot row and a hot index in InnoDB?

A hot row is one row that many transactions update, such as a global counter. A hot index is an index page that many inserts touch, such as an AUTO_INCREMENT primary key. Both cause lock or latch waits. Fix hot rows by batching updates, and fix hot index pages with a non-sequential key or sharding.

## 143: How do you plan capacity for a MariaDB server?

Measure the working set size, the write rate, the query rate and the connection count under real load. Size the buffer pool to hold the working set, plan the disk for the redo log and binlog, and leave room for growth. Load test with a copy of production data before you choose a server size.

## 144: What is a read replica and what can go wrong with it?

A read replica receives changes from the primary through replication and serves reads. Replication lag means the replica can return old data, so code that needs fresh data must read from the primary. A replica with a bad query or a missing index can also fall behind.

```javascript
const primaryPool = mariadb.createPool({
  host: "db-primary",
  user: "shop_app",
  password: process.env.DB_PASSWORD,
  database: "shop",
});
const replicaPool = mariadb.createPool({
  host: "db-replica",
  user: "shop_app",
  password: process.env.DB_PASSWORD,
  database: "shop",
});

async function getOrders(customerId, { freshRead = false } = {}) {
  const pool = freshRead ? primaryPool : replicaPool;
  return pool.query("SELECT id, total FROM orders WHERE customer_id = ?", [
    customerId,
  ]);
}
```

## 145: How do you migrate a database from MySQL 8 to MariaDB?

Check the incompatible features first, such as caching_sha2_password users, MySQL-only syntax, JSON type differences and GTID format. Take a logical dump, load it into MariaDB, then replay the changes or use replication if you need little downtime. Test the app on the new server before you switch.

## 146: What is the difference between a physical and a logical backup?

A logical backup, such as mariadb-dump, writes SQL statements. It is portable and easy to read, but slow to restore for large data sets. A physical backup, such as mariadb-backup, copies the data files while the server runs, so it is much faster to restore.

## 147: How does mariadb-backup keep a consistent copy while the server runs?

It copies the data files and then copies the redo log written during the copy. On prepare, it applies that log to make the copy consistent. You then restore the prepared copy to a new data directory with the server stopped.

```shell
mariadb-backup --backup --target-dir=/backups/full --user=backup --password=secret
mariadb-backup --prepare --target-dir=/backups/full
```

## 148: What is the purpose of the innodb_deadlock_detect setting?

It turns on the deadlock detector inside InnoDB. When it is off, InnoDB relies on the lock wait timeout to break deadlocks. Turning it off can help on servers with very high concurrency on one hot row, but then waits last until the timeout.

## 149: How do you handle schema changes on a large table with no downtime?

Use an online schema change approach, such as ALGORITHM and LOCK options where supported, or an external tool that copies the table in small chunks and swaps it in at the end. Test the change on a replica first, and watch replication lag during the copy. Plan a rollback path before you start.

## 150: How do you design a MariaDB setup for a high traffic Node.js app?

Use a pool per app process sized to fit the server's max_connections, keep transactions short, and use indexes that match the top queries. Send reads to replicas when stale data is acceptable, and use MaxScale or a similar proxy for routing and failover. Add Galera when you need a synchronous multi-primary cluster, and test each failure case before you go live.
