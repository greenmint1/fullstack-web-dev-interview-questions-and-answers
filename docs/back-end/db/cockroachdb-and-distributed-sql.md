# CockroachDB and Distributed SQL Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about CockroachDB and distributed SQL: 50 easy, 50 moderate and 50 advanced. The answers target CockroachDB 26.x and use the PostgreSQL wire protocol, so the Node.js examples use the `pg` (node-postgres) driver. A few answers compare CockroachDB with YugabyteDB, Google Cloud Spanner and TiDB.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is CockroachDB?](#1-what-is-cockroachdb)
- [2: What is distributed SQL?](#2-what-is-distributed-sql)
- [3: Is CockroachDB compatible with PostgreSQL?](#3-is-cockroachdb-compatible-with-postgresql)
- [4: How do you connect to CockroachDB from Node.js with the pg driver?](#4-how-do-you-connect-to-cockroachdb-from-nodejs-with-the-pg-driver)
- [5: What ports does a CockroachDB node use?](#5-what-ports-does-a-cockroachdb-node-use)
- [6: What is a node in a CockroachDB cluster?](#6-what-is-a-node-in-a-cockroachdb-cluster)
- [7: What is a range in CockroachDB?](#7-what-is-a-range-in-cockroachdb)
- [8: What is the default size of a range?](#8-what-is-the-default-size-of-a-range)
- [9: What is the replication factor?](#9-what-is-the-replication-factor)
- [10: What is Raft consensus?](#10-what-is-raft-consensus)
- [11: What is a leaseholder?](#11-what-is-a-leaseholder)
- [12: What is a gateway node?](#12-what-is-a-gateway-node)
- [13: How do you start a single node for local development?](#13-how-do-you-start-a-single-node-for-local-development)
- [14: What is cockroach demo for?](#14-what-is-cockroach-demo-for)
- [15: How do you open a SQL shell against a running cluster?](#15-how-do-you-open-a-sql-shell-against-a-running-cluster)
- [16: Why are SERIAL primary keys a poor choice in a distributed database?](#16-why-are-serial-primary-keys-a-poor-choice-in-a-distributed-database)
- [17: How do you create a table with a UUID primary key?](#17-how-do-you-create-a-table-with-a-uuid-primary-key)
- [18: What does UPSERT do?](#18-what-does-upsert-do)
- [19: How does INSERT ON CONFLICT work?](#19-how-does-insert-on-conflict-work)
- [20: What isolation level does CockroachDB use by default?](#20-what-isolation-level-does-cockroachdb-use-by-default)
- [21: How do you see how a table was created?](#21-how-do-you-see-how-a-table-was-created)
- [22: How do you see where the data of a table lives?](#22-how-do-you-see-where-the-data-of-a-table-lives)
- [23: What can you do in the DB Console?](#23-what-can-you-do-in-the-db-console)
- [24: What is CockroachDB Cloud?](#24-what-is-cockroachdb-cloud)
- [25: What happens when a node goes down?](#25-what-happens-when-a-node-goes-down)
- [26: Which data types does CockroachDB support?](#26-which-data-types-does-cockroachdb-support)
- [27: How do you store and query JSON in CockroachDB?](#27-how-do-you-store-and-query-json-in-cockroachdb)
- [28: How do you run a transaction with the pg driver?](#28-how-do-you-run-a-transaction-with-the-pg-driver)
- [29: What is a connection pool and why use one with pg?](#29-what-is-a-connection-pool-and-why-use-one-with-pg)
- [30: Why must you release a client back to the pool?](#30-why-must-you-release-a-client-back-to-the-pool)
- [31: How do you pass values into a query safely?](#31-how-do-you-pass-values-into-a-query-safely)
- [32: What does EXPLAIN show?](#32-what-does-explain-show)
- [33: What does EXPLAIN ANALYZE add?](#33-what-does-explain-analyze-add)
- [34: How do you create an index?](#34-how-do-you-create-an-index)
- [35: What is a unique index?](#35-what-is-a-unique-index)
- [36: Does every table need a primary key?](#36-does-every-table-need-a-primary-key)
- [37: Are foreign keys enforced in CockroachDB?](#37-are-foreign-keys-enforced-in-cockroachdb)
- [38: How do CHECK constraints work?](#38-how-do-check-constraints-work)
- [39: What is the difference between TIMESTAMP and TIMESTAMPTZ?](#39-what-is-the-difference-between-timestamp-and-timestamptz)
- [40: Is a STRING column limited in length?](#40-is-a-string-column-limited-in-length)
- [41: What does DROP TABLE do?](#41-what-does-drop-table-do)
- [42: What is a schema in CockroachDB?](#42-what-is-a-schema-in-cockroachdb)
- [43: How do you list databases and tables?](#43-how-do-you-list-databases-and-tables)
- [44: How do you run a SQL file against a cluster?](#44-how-do-you-run-a-sql-file-against-a-cluster)
- [45: How do you create and use a sequence?](#45-how-do-you-create-and-use-a-sequence)
- [46: What is a problem with LIMIT and OFFSET for paging?](#46-what-is-a-problem-with-limit-and-offset-for-paging)
- [47: What is the difference between DELETE and TRUNCATE?](#47-what-is-the-difference-between-delete-and-truncate)
- [48: What is a transaction?](#48-what-is-a-transaction)
- [49: What does ACID mean?](#49-what-does-acid-mean)
- [50: What do the rows and rowCount properties mean in pg results?](#50-what-do-the-rows-and-rowcount-properties-mean-in-pg-results)

### Moderate Questions (51-100)

- [51: What is a transaction retry error?](#51-what-is-a-transaction-retry-error)
- [52: Why does a transaction need a retry loop in CockroachDB?](#52-why-does-a-transaction-need-a-retry-loop-in-cockroachdb)
- [53: How do you write a retry loop with the pg driver?](#53-how-do-you-write-a-retry-loop-with-the-pg-driver)
- [54: Why does the pg driver expose the SQLSTATE as err.code?](#54-why-does-the-pg-driver-expose-the-sqlstate-as-errcode)
- [55: Should the retry loop include the COMMIT?](#55-should-the-retry-loop-include-the-commit)
- [56: What should the retried function avoid?](#56-what-should-the-retried-function-avoid)
- [57: How long should a transaction be?](#57-how-long-should-a-transaction-be)
- [58: How do you stop a retry loop from running forever?](#58-how-do-you-stop-a-retry-loop-from-running-forever)
- [59: What is a hotspot and how do you spot one?](#59-what-is-a-hotspot-and-how-do-you-spot-one)
- [60: How do you avoid a hotspot with a sequential key?](#60-how-do-you-avoid-a-hotspot-with-a-sequential-key)
- [61: What is a hash-sharded index?](#61-what-is-a-hash-sharded-index)
- [62: How do you use SELECT FOR UPDATE with pg?](#62-how-do-you-use-select-for-update-with-pg)
- [63: Does SELECT FOR UPDATE remove the need for retries?](#63-does-select-for-update-remove-the-need-for-retries)
- [64: What does AS OF SYSTEM TIME do?](#64-what-does-as-of-system-time-do)
- [65: What are follower reads?](#65-what-are-follower-reads)
- [66: How do you set a transaction priority?](#66-how-do-you-set-a-transaction-priority)
- [67: What is the difference between READ COMMITTED and SERIALIZABLE in CockroachDB?](#67-what-is-the-difference-between-read-committed-and-serializable-in-cockroachdb)
- [68: How do you set a session to READ COMMITTED?](#68-how-do-you-set-a-session-to-read-committed)
- [69: What is a write skew anomaly?](#69-what-is-a-write-skew-anomaly)
- [70: What is the difference between a unique constraint and a check in code?](#70-what-is-the-difference-between-a-unique-constraint-and-a-check-in-code)
- [71: How do you insert many rows quickly?](#71-how-do-you-insert-many-rows-quickly)
- [72: What is the COPY command used for?](#72-what-is-the-copy-command-used-for)
- [73: How do you import a CSV file into CockroachDB?](#73-how-do-you-import-a-csv-file-into-cockroachdb)
- [74: What are changefeeds?](#74-what-are-changefeeds)
- [75: How do you see running jobs?](#75-how-do-you-see-running-jobs)
- [76: How do you back up a CockroachDB cluster?](#76-how-do-you-back-up-a-cockroachdb-cluster)
- [77: What is a point-in-time restore?](#77-what-is-a-point-in-time-restore)
- [78: How do you read the cluster health from SQL?](#78-how-do-you-read-the-cluster-health-from-sql)
- [79: What is the difference between a single-region and a multi-region deployment?](#79-what-is-the-difference-between-a-single-region-and-a-multi-region-deployment)
- [80: How do you tag nodes with their region?](#80-how-do-you-tag-nodes-with-their-region)
- [81: What is a multi-region database?](#81-what-is-a-multi-region-database)
- [82: What is REGIONAL BY ROW?](#82-what-is-regional-by-row)
- [83: What is GLOBAL table locality?](#83-what-is-global-table-locality)
- [84: What is REGIONAL table locality?](#84-what-is-regional-table-locality)
- [85: What does SURVIVE REGION FAILURE mean?](#85-what-does-survive-region-failure-mean)
- [86: What does SURVIVE ZONE FAILURE mean?](#86-what-does-survive-zone-failure-mean)
- [87: How do you check the locality of a table?](#87-how-do-you-check-the-locality-of-a-table)
- [88: How do zone configurations control replica placement?](#88-how-do-zone-configurations-control-replica-placement)
- [89: What is a placement restriction?](#89-what-is-a-placement-restriction)
- [90: How do you connect to a cluster from Node.js with TLS?](#90-how-do-you-connect-to-a-cluster-from-nodejs-with-tls)
- [91: How do you create a SQL user with a password?](#91-how-do-you-create-a-sql-user-with-a-password)
- [92: What are roles in CockroachDB?](#92-what-are-roles-in-cockroachdb)
- [93: How do you set the connection pool size in Node.js?](#93-how-do-you-set-the-connection-pool-size-in-nodejs)
- [94: Why does a long-running query hurt a busy cluster?](#94-why-does-a-long-running-query-hurt-a-busy-cluster)
- [95: What is a statement timeout?](#95-what-is-a-statement-timeout)
- [96: How do you find slow queries?](#96-how-do-you-find-slow-queries)
- [97: What is a schema change in CockroachDB?](#97-what-is-a-schema-change-in-cockroachdb)
- [98: Can you add a column without locking the table?](#98-can-you-add-a-column-without-locking-the-table)
- [99: How do you rename a table or column?](#99-how-do-you-rename-a-table-or-column)
- [100: How do you test code that uses CockroachDB?](#100-how-do-you-test-code-that-uses-cockroachdb)

### Advanced Questions (101-150)

- [101: How does CockroachDB achieve serializable transactions without a central lock manager?](#101-how-does-cockroachdb-achieve-serializable-transactions-without-a-central-lock-manager)
- [102: What is a hybrid logical clock?](#102-what-is-a-hybrid-logical-clock)
- [103: What is the max clock offset setting?](#103-what-is-the-max-clock-offset-setting)
- [104: What is a write intent?](#104-what-is-a-write-intent)
- [105: What is a transaction record?](#105-what-is-a-transaction-record)
- [106: What is a parallel commit?](#106-what-is-a-parallel-commit)
- [107: What is a timestamp push?](#107-what-is-a-timestamp-push)
- [108: What is the difference between a read refresh and a restart?](#108-what-is-the-difference-between-a-read-refresh-and-a-restart)
- [109: What are the common transaction retry error types?](#109-what-are-the-common-transaction-retry-error-types)
- [110: How does the SAVEPOINT cockroach_restart pattern work?](#110-how-does-the-savepoint-cockroach_restart-pattern-work)
- [111: How does CockroachDB decide where a range's leaseholder should be?](#111-how-does-cockroachdb-decide-where-a-ranges-leaseholder-should-be)
- [112: What is a lease preference?](#112-what-is-a-lease-preference)
- [113: How does a range split happen?](#113-how-does-a-range-split-happen)
- [114: What is range merging?](#114-what-is-range-merging)
- [115: What is the rebalancing process?](#115-what-is-the-rebalancing-process)
- [116: What is a store in CockroachDB?](#116-what-is-a-store-in-cockroachdb)
- [117: What storage engine does CockroachDB use?](#117-what-storage-engine-does-cockroachdb-use)
- [118: What is MVCC in CockroachDB?](#118-what-is-mvcc-in-cockroachdb)
- [119: What is the GC TTL?](#119-what-is-the-gc-ttl)
- [120: How does a distributed query get planned?](#120-how-does-a-distributed-query-get-planned)
- [121: What are table statistics and why do they matter?](#121-what-are-table-statistics-and-why-do-they-matter)
- [122: How does a distributed join work?](#122-how-does-a-distributed-join-work)
- [123: What is vectorized execution?](#123-what-is-vectorized-execution)
- [124: How does CockroachDB handle a network partition?](#124-how-does-cockroachdb-handle-a-network-partition)
- [125: What is the trade-off in the CAP theorem for CockroachDB?](#125-what-is-the-trade-off-in-the-cap-theorem-for-cockroachdb)
- [126: How does Google Cloud Spanner keep time across regions?](#126-how-does-google-cloud-spanner-keep-time-across-regions)
- [127: How does CockroachDB compare with Spanner on clocks?](#127-how-does-cockroachdb-compare-with-spanner-on-clocks)
- [128: How does YugabyteDB compare with CockroachDB?](#128-how-does-yugabytedb-compare-with-cockroachdb)
- [129: How does TiDB compare with CockroachDB?](#129-how-does-tidb-compare-with-cockroachdb)
- [130: Which should you pick if your app already uses PostgreSQL?](#130-which-should-you-pick-if-your-app-already-uses-postgresql)
- [131: Which should you pick if your app uses MySQL?](#131-which-should-you-pick-if-your-app-uses-mysql)
- [132: How do Node.js transactions differ across Spanner, CockroachDB and PostgreSQL?](#132-how-do-nodejs-transactions-differ-across-spanner-cockroachdb-and-postgresql)
- [133: Why can a retry cause duplicate side effects?](#133-why-can-a-retry-cause-duplicate-side-effects)
- [134: How do you make a write idempotent with an idempotency key?](#134-how-do-you-make-a-write-idempotent-with-an-idempotency-key)
- [135: How do you handle the 40001 error when the transaction is inside a larger job?](#135-how-do-you-handle-the-40001-error-when-the-transaction-is-inside-a-larger-job)
- [136: How do you handle connection errors separately from retry errors?](#136-how-do-you-handle-connection-errors-separately-from-retry-errors)
- [137: Why must the retry delay be random?](#137-why-must-the-retry-delay-be-random)
- [138: How does load balancing across nodes work for a pg client?](#138-how-does-load-balancing-across-nodes-work-for-a-pg-client)
- [139: How do you use a connection string with several hosts?](#139-how-do-you-use-a-connection-string-with-several-hosts)
- [140: How would you design a bank transfer across two regions?](#140-how-would-you-design-a-bank-transfer-across-two-regions)
- [141: How would you design a schema for a multi-tenant SaaS app on CockroachDB?](#141-how-would-you-design-a-schema-for-a-multi-tenant-saas-app-on-cockroachdb)
- [142: How do you handle a schema migration safely in production?](#142-how-do-you-handle-a-schema-migration-safely-in-production)
- [143: How do you find out which queries cause retries?](#143-how-do-you-find-out-which-queries-cause-retries)
- [144: How do you prevent a stale read after a write?](#144-how-do-you-prevent-a-stale-read-after-a-write)
- [145: What does the CockroachDB cluster do when a disk fills up?](#145-what-does-the-cockroachdb-cluster-do-when-a-disk-fills-up)
- [146: How do you upgrade a CockroachDB cluster without downtime?](#146-how-do-you-upgrade-a-cockroachdb-cluster-without-downtime)
- [147: What should you check before you finalize an upgrade?](#147-what-should-you-check-before-you-finalize-an-upgrade)
- [148: How do you tune the cost of cross-region writes?](#148-how-do-you-tune-the-cost-of-cross-region-writes)
- [149: What is the biggest design mistake people make with distributed SQL?](#149-what-is-the-biggest-design-mistake-people-make-with-distributed-sql)
- [150: How would you explain CockroachDB trade-offs to a team that only knows PostgreSQL?](#150-how-would-you-explain-cockroachdb-trade-offs-to-a-team-that-only-knows-postgresql)

---

# Easy Questions (1-50)

## 1: What is CockroachDB?

CockroachDB is a distributed SQL database. It spreads your data across many nodes, keeps copies of it on several of them, and still lets you use normal SQL with transactions. It is built to keep running when machines, disks or whole zones fail, and to scale out by adding more nodes instead of buying a bigger server.

## 2: What is distributed SQL?

Distributed SQL is a relational database that runs on a cluster of machines but looks like one normal database to the application. You still get tables, SQL, joins and ACID transactions. The database handles splitting data, replicating it and routing queries behind the scenes.

## 3: Is CockroachDB compatible with PostgreSQL?

CockroachDB speaks the PostgreSQL wire protocol and most of the PostgreSQL SQL syntax. This means most PostgreSQL drivers, such as `pg` for Node.js, can connect to it. It is not a full copy of PostgreSQL, though. Some extensions, stored procedure features and system catalog details are different or missing, so you should test your queries before moving an app over.

## 4: How do you connect to CockroachDB from Node.js with the pg driver?

Install the driver with `npm install pg`, then create a pool using a connection URL. CockroachDB uses port 26257 by default.

```js
const { Pool } = require("pg");

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  // Example: postgresql://app_user@localhost:26257/bank?sslmode=verify-full
});

async function main() {
  const { rows } = await pool.query("SELECT version()");
  console.log(rows[0]);
  await pool.end();
}

main().catch(console.error);
```

## 5: What ports does a CockroachDB node use?

By default, a node listens on port 26257 for SQL connections and inter-node traffic. The DB Console, the web UI for the cluster, is on port 8080. You can change these with the `--listen-addr` and `--http-addr` flags when you start a node.

## 6: What is a node in a CockroachDB cluster?

A node is one running instance of the `cockroach` process. Each node stores some of the data on its local disks, takes part in replication, and can accept SQL connections. A cluster is a group of nodes that work together as one database.

## 7: What is a range in CockroachDB?

CockroachDB sorts the key-value data of your tables into ranges. A range is a contiguous slice of the key space. When a range gets too big or too busy, CockroachDB splits it. Ranges are the unit that gets replicated and moved between nodes.

## 8: What is the default size of a range?

The default target range size is 512 MiB. When a range grows past the maximum, CockroachDB splits it into two smaller ranges. You rarely need to change this, but the value can be set through cluster settings if your workload needs it.

## 9: What is the replication factor?

The replication factor is the number of copies CockroachDB keeps of each range. The default is 3. With three copies, the cluster can lose one copy of any range and still have a majority to serve reads and writes.

## 10: What is Raft consensus?

Raft is the algorithm CockroachDB uses to keep the copies of a range in agreement. One replica is the leader for the range. A write is only committed after a majority of replicas have stored it. If the leader fails, the other replicas elect a new leader.

## 11: What is a leaseholder?

The leaseholder is the replica that serves reads for a range, and it is the one that coordinates writes. Leases are separate from Raft leadership in most cases. When a lease holder goes down, another replica takes over the lease so the range keeps serving requests.

## 12: What is a gateway node?

The gateway node is the node your application connects to. It receives the SQL statement, plans it, and sends the work to the nodes that hold the data. Any node can be a gateway, so a load balancer in front of the cluster is a common setup.

## 13: How do you start a single node for local development?

Use `cockroach start-single-node`. It starts one node with replication set to 1, so it is fast for local work but gives no fault tolerance. For a real cluster you start several nodes with `cockroach start` and then run `cockroach init` once.

```bash
cockroach start-single-node --insecure --listen-addr=localhost:26257 --http-addr=localhost:8080
```

## 14: What is cockroach demo for?

`cockroach demo` starts a temporary in-memory cluster with sample data and opens a SQL shell. It is useful for trying out SQL and features quickly. The data is lost when you exit, so it is not for real work.

## 15: How do you open a SQL shell against a running cluster?

Run `cockroach sql` with a connection URL. The shell accepts normal SQL and a few CockroachDB-specific commands.

```bash
cockroach sql --url "postgresql://root@localhost:26257/defaultdb?sslmode=disable"
```

## 16: Why are SERIAL primary keys a poor choice in a distributed database?

A SERIAL column uses a sequence-like default. Sequential keys all land at the end of the same range, so one node gets all the write traffic. This creates a hotspot. A UUID key from `gen_random_uuid()` spreads inserts across the key space, so the load is shared.

## 17: How do you create a table with a UUID primary key?

Use the UUID type with `gen_random_uuid()` as the default. Each row gets a random ID without a sequence.

```sql
CREATE TABLE accounts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_name STRING NOT NULL,
  balance DECIMAL(12, 2) NOT NULL DEFAULT 0
);
```

## 18: What does UPSERT do?

`UPSERT` inserts a row, or replaces the existing row if the primary key already exists. It is shorter than writing an `INSERT ON CONFLICT` clause when you want a full replacement. Because it replaces the whole row, columns you leave out get their default value, which may not be what you want.

## 19: How does INSERT ON CONFLICT work?

It inserts a row, and if a unique constraint would be broken, it runs an update or does nothing instead. This is the standard PostgreSQL syntax, and CockroachDB supports it.

```sql
INSERT INTO accounts (id, owner_name, balance)
VALUES ('5f0c7a7e-8a1b-4b7e-9c2a-1a2b3c4d5e6f', 'Ana', 100)
ON CONFLICT (id) DO UPDATE SET balance = excluded.balance;
```

## 20: What isolation level does CockroachDB use by default?

The default isolation level is SERIALIZABLE, which is the strongest standard level. Transactions behave as if they ran one after another, even when they run in parallel on different nodes. CockroachDB can also run READ COMMITTED transactions, which is opt-in, and that level is weaker.

## 21: How do you see how a table was created?

Run `SHOW CREATE TABLE`. It prints the full table definition, including columns, indexes, constraints and some storage settings. This is useful when you want to copy a table definition or check what a migration did.

```sql
SHOW CREATE TABLE accounts;
```

## 22: How do you see where the data of a table lives?

Use `SHOW RANGES FROM TABLE`. It lists each range of the table, its start and end keys, the replicas and the leaseholder. This helps you check whether data is spread across nodes or sitting on a hot spot.

```sql
SHOW RANGES FROM TABLE accounts;
```

## 23: What can you do in the DB Console?

The DB Console is the web UI on port 8080. You can see cluster health, node status, storage usage, SQL query statistics, running jobs and the list of databases and tables. Admins also use it to check replication and see whether nodes are live or down.

## 24: What is CockroachDB Cloud?

CockroachDB Cloud is the managed service from Cockroach Labs. It runs clusters for you, handles upgrades and backups, and offers plans with different levels of control. The same SQL and drivers work on Cloud and on a self-managed cluster, so apps can move between them.

## 25: What happens when a node goes down?

The other replicas of its ranges still have a majority, so they keep serving. If the node held a leaseholder or Raft leader, the remaining replicas elect a new one, usually within a few seconds. Clients may see a short pause or a retryable error during that time, but the cluster keeps running.

## 26: Which data types does CockroachDB support?

CockroachDB supports common SQL types such as `INT`, `DECIMAL`, `FLOAT`, `BOOL`, `STRING`, `BYTES`, `DATE`, `TIMESTAMP`, `TIMESTAMPTZ`, `UUID`, `JSONB`, `INTERVAL` and arrays. `STRING` is the usual text type, and `TEXT` is an alias for it. For money, use `DECIMAL` instead of `FLOAT`, because floats cannot store decimal values exactly.

## 27: How do you store and query JSON in CockroachDB?

Use the `JSONB` type. You can read fields with the `->` and `->>` operators, and filter on them in a `WHERE` clause. An inverted index on the column helps those filters.

```js
const { rows } = await pool.query(
  "SELECT id, profile->>'email' AS email FROM users WHERE profile->'address'->>'city' = $1",
  ["Tbilisi"],
);
```

## 28: How do you run a transaction with the pg driver?

Get a single client from the pool, run `BEGIN`, run your statements on that same client, then run `COMMIT`. If something fails, run `ROLLBACK`. All statements in a transaction must use the same client, because the pool may give a different connection for each `pool.query` call.

```js
const client = await pool.connect();
try {
  await client.query("BEGIN");
  await client.query(
    "UPDATE accounts SET balance = balance - 50 WHERE id = $1",
    [fromId],
  );
  await client.query(
    "UPDATE accounts SET balance = balance + 50 WHERE id = $1",
    [toId],
  );
  await client.query("COMMIT");
} catch (err) {
  await client.query("ROLLBACK");
  throw err;
} finally {
  client.release();
}
```

## 29: What is a connection pool and why use one with pg?

A pool keeps a set of open connections and lends them to your code when needed. Opening a new connection for each query is slow because of the TLS handshake and authentication. The `Pool` class from `pg` manages this for you, and it closes idle connections after a timeout.

## 30: Why must you release a client back to the pool?

When you call `pool.connect()`, the client is taken out of the pool. If you do not call `client.release()`, the connection is never returned. The pool then runs out of connections and your app hangs. Always release in a `finally` block so it happens even when an error is thrown.

## 31: How do you pass values into a query safely?

Use parameter placeholders such as `$1`, `$2` and pass the values as an array. The driver sends the values separately from the SQL text, so user input cannot change the query. Never build SQL by joining strings with user input.

```js
await pool.query("SELECT * FROM accounts WHERE owner_name = $1", [
  req.query.name,
]);
```

## 32: What does EXPLAIN show?

`EXPLAIN` shows the query plan that CockroachDB would use, without running the query. It shows the operators, the order of joins and which indexes are used. It is the first tool to use when a query is slower than expected.

```sql
EXPLAIN SELECT * FROM accounts WHERE owner_name = 'Ana';
```

## 33: What does EXPLAIN ANALYZE add?

`EXPLAIN ANALYZE` runs the query and shows the real timing, row counts and the number of ranges or nodes touched. Use it to compare what the planner expected with what actually happened. Because it runs the statement, use it carefully with writes.

## 34: How do you create an index?

Use `CREATE INDEX`. Put the columns you filter or sort on in the index. CockroachDB also stores the primary key in every index, so a secondary index can return the full row without a second lookup for many queries.

```sql
CREATE INDEX accounts_owner_idx ON accounts (owner_name);
```

## 35: What is a unique index?

A unique index makes sure each value appears at most once in the indexed column or columns. Trying to insert a duplicate returns an error with SQLSTATE `23505`. Use it for things like email addresses or usernames.

```sql
CREATE UNIQUE INDEX users_email_idx ON users (email);
```

## 36: Does every table need a primary key?

No, but you should always define one. If you do not, CockroachDB adds a hidden `rowid` column as the key. Hidden keys are hard to use in queries and make it harder to design good indexes. An explicit primary key is clearer and usually better.

## 37: Are foreign keys enforced in CockroachDB?

Yes. A foreign key stops you from inserting a child row that points to a missing parent, and it stops you from deleting a parent that still has children, unless you set an action such as `ON DELETE CASCADE`. The checks run as part of the transaction.

## 38: How do CHECK constraints work?

A `CHECK` constraint tests each row against a boolean expression. The row is rejected if the expression is false. Use it for simple rules such as a balance that cannot be negative.

```sql
ALTER TABLE accounts ADD CONSTRAINT balance_not_negative CHECK (balance >= 0);
```

## 39: What is the difference between TIMESTAMP and TIMESTAMPTZ?

`TIMESTAMP` stores a date and time with no time zone. `TIMESTAMPTZ` stores an absolute point in time, and the session time zone is used when it is shown or entered. For events across regions, use `TIMESTAMPTZ`.

## 40: Is a STRING column limited in length?

A plain `STRING` has no length limit by default. You can add one with `STRING(n)`, and CockroachDB then rejects longer values. Strings are stored as UTF-8, so the storage size depends on the characters you use.

## 41: What does DROP TABLE do?

`DROP TABLE` removes the table and its data. The data is removed for good once the garbage collection window passes, so take a backup before you drop anything important.

## 42: What is a schema in CockroachDB?

A schema is a namespace inside a database. A database can contain several schemas, and each schema can hold its own tables. The default schema is `public`. Schemas help you group tables by team or feature inside one database.

## 43: How do you list databases and tables?

Use `SHOW DATABASES` and `SHOW TABLES`. In a database with several schemas, you can add `FROM` and a schema name to see the tables of one schema.

```sql
SHOW DATABASES;
SHOW TABLES;
```

## 44: How do you run a SQL file against a cluster?

Use `cockroach sql` with the `--file` flag. The file can hold many statements separated by semicolons. This is handy for schema setup scripts, but migrations are usually better run by a migration tool that tracks what was applied.

```bash
cockroach sql --url "$DATABASE_URL" --file ./schema.sql
```

## 45: How do you create and use a sequence?

Create the sequence with `CREATE SEQUENCE`, then call `nextval` to get the next number. Sequences are not transactional in the way normal rows are, and values can be skipped if a transaction rolls back. Do not rely on sequences for gap-free numbering such as invoice numbers.

```sql
CREATE SEQUENCE invoice_seq;
SELECT nextval('invoice_seq');
```

## 46: What is a problem with LIMIT and OFFSET for paging?

With a large `OFFSET`, the database still reads and throws away all the skipped rows. Deep pages get slower and slower. A better approach for big tables is keyset paging, where you filter on the last key you saw, such as `WHERE id > $1 ORDER BY id LIMIT 50`.

## 47: What is the difference between DELETE and TRUNCATE?

`DELETE` removes rows that match a `WHERE` clause, and it runs inside a transaction you can roll back. `TRUNCATE` removes all rows from a table in one step and is not undone by a rollback. Use it only when you really want the whole table cleared.

## 48: What is a transaction?

A transaction is a group of statements that succeed or fail together. Either all changes are saved with `COMMIT`, or none are saved after a `ROLLBACK`. Transactions protect data when several changes must stay consistent, such as moving money between two accounts.

## 49: What does ACID mean?

ACID stands for atomicity, consistency, isolation and durability. Atomicity means a transaction is all or nothing. Consistency means rules such as constraints still hold. Isolation means concurrent transactions do not see each other's partial work. Durability means committed data survives crashes.

## 50: What do the rows and rowCount properties mean in pg results?

`result.rows` is an array of row objects, one per returned row. `result.rowCount` is the number of rows returned or affected by the statement. For an `UPDATE` or `DELETE`, `rowCount` tells you how many rows changed, which is useful for checking that an update hit a row.

# Moderate Questions (51-100)

## 51: What is a transaction retry error?

A retry error means CockroachDB could not finish your transaction without breaking serializable isolation. It happens when another transaction touched the same data at the same time. The error uses SQLSTATE `40001`, and the message starts with "restart transaction". The fix is to run the whole transaction again from the beginning.

## 52: Why does a transaction need a retry loop in CockroachDB?

Under SERIALIZABLE isolation, two transactions that conflict cannot both commit as they are. One of them has to restart. CockroachDB often retries on its own, but when it cannot, it returns the 40001 error to the client. Your app must catch that error and run the transaction again.

## 53: How do you write a retry loop with the pg driver?

Wrap the whole transaction, including the `BEGIN` and `COMMIT`, in a function. If the error code is `40001`, wait a short random backoff and try again. Other errors are thrown right away. Use a fresh client for each attempt.

```js
const { Pool } = require("pg");
const pool = new Pool({ connectionString: process.env.DATABASE_URL });

async function withRetry(work, maxRetries = 5) {
  for (let attempt = 0; ; attempt++) {
    const client = await pool.connect();
    try {
      await client.query("BEGIN");
      const result = await work(client);
      await client.query("COMMIT");
      return result;
    } catch (err) {
      await client.query("ROLLBACK").catch(() => {});
      if (err.code === "40001" && attempt < maxRetries) {
        const base = 2 ** attempt * 50;
        await new Promise((resolve) =>
          setTimeout(resolve, Math.random() * base),
        );
        continue;
      }
      throw err;
    } finally {
      client.release();
    }
  }
}
```

## 54: Why does the pg driver expose the SQLSTATE as err.code?

PostgreSQL error responses include a five-character SQLSTATE code. The `pg` driver copies it onto the thrown error as the `code` property, as a string. So a check such as `err.code === '40001'` works for retry logic, and you can also match on other codes such as `23505` for unique violations.

## 55: Should the retry loop include the COMMIT?

Yes. A COMMIT can also fail with a retry error, especially when the transaction has been pushed by a conflict. If the retry wraps only the statements before COMMIT, a commit-time 40001 error would escape to the caller. Keeping BEGIN, the work and COMMIT inside one retried function avoids that gap.

## 56: What should the retried function avoid?

The function may run several times, so it must not have side effects that happen only once. Do not send emails, charge cards or publish events inside it. Do those after the transaction commits. Also keep the function free of logic that depends on earlier attempts.

## 57: How long should a transaction be?

Keep transactions short. Long transactions hold locks and are more likely to conflict, which causes more retries. Do reads and calculations you can do outside the transaction, then open a short transaction for the writes.

## 58: How do you stop a retry loop from running forever?

Use a maximum number of attempts, and use exponential backoff with jitter between them. When the limit is reached, throw the last error so the caller can respond. Also log retries, because a high retry rate points to a hotspot or a design problem.

## 59: What is a hotspot and how do you spot one?

A hotspot is a range that gets much more traffic than others. Sequential keys, timestamps as primary keys and a single popular row are common causes. The DB Console shows hot ranges and query load per node, and `SHOW RANGES` helps you find where the traffic lands.

## 60: How do you avoid a hotspot with a sequential key?

Use a random key such as a UUID, or use a hash-sharded index. A hash-sharded index adds a hidden hash bucket column in front of the key, so sequential values spread across several ranges.

```sql
CREATE INDEX events_created_idx ON events (created_at) USING HASH;
```

## 61: What is a hash-sharded index?

It is an index where CockroachDB computes a hash of the key columns and stores the index in a set of buckets. This spreads writes across the cluster. The trade-off is that range scans on the original column become less efficient, because rows are no longer stored in order.

## 62: How do you use SELECT FOR UPDATE with pg?

`SELECT ... FOR UPDATE` locks the selected rows until the transaction ends. Use it when you read a value, make a decision in your app, then write it back, such as checking a balance before a withdrawal. Run it inside a transaction, on the same client.

```js
await client.query("SELECT balance FROM accounts WHERE id = $1 FOR UPDATE", [
  id,
]);
```

## 63: Does SELECT FOR UPDATE remove the need for retries?

No. It reduces conflicts for the rows you lock, but the transaction can still get a retry error, for example when a lock wait or a timestamp push happens. Keep the retry loop even when you use locks.

## 64: What does AS OF SYSTEM TIME do?

It reads data as it was at an earlier timestamp. Reads from the past do not need to wait on recent writes, so they are cheaper and can run on any replica. It is useful for reports and analytics that can accept data a few seconds old.

```sql
SELECT count(*) FROM orders AS OF SYSTEM TIME '-10s';
```

## 65: What are follower reads?

Follower reads let a query be served by a non-leaseholder replica when the data is old enough. Using `AS OF SYSTEM TIME` with a slightly old timestamp is the usual way to get this. It lowers latency for readers in a region far from the leaseholder, at the cost of slightly stale data.

## 66: How do you set a transaction priority?

You can set `HIGH`, `NORMAL` or `LOW` priority for a transaction. High priority transactions win conflicts more often. Use it sparingly for critical writes, because low priority work can then be pushed back over and over.

```sql
SET TRANSACTION PRIORITY HIGH;
```

## 67: What is the difference between READ COMMITTED and SERIALIZABLE in CockroachDB?

SERIALIZABLE is the default and gives the strongest guarantees. READ COMMITTED lets each statement see the latest committed data and avoids some retry errors, but it allows some anomalies that SERIALIZABLE does not. Older releases needed a cluster setting before READ COMMITTED could be used, and recent releases allow it by default. Check the docs for your version.

## 68: How do you set a session to READ COMMITTED?

Run `SET default_transaction_isolation` for the session, or set it on the database or role. You can also start one transaction with `BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED`. Changing the setting for a single transaction does not change the default for other transactions.

```sql
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

## 69: What is a write skew anomaly?

Write skew happens when two transactions read overlapping data, each makes a decision based on what it read, and each writes a different row. Both commit, but the result breaks a rule that neither broke alone. SERIALIZABLE prevents write skew, which is one reason it is the default.

## 70: What is the difference between a unique constraint and a check in code?

A unique constraint is enforced by the database for every row, even when many app servers write at once. A check in app code can race with other writers. Put rules that must always hold into constraints, and use app-level checks only for messages to users.

## 71: How do you insert many rows quickly?

Use a single multi-row `INSERT` with many value tuples, or use `UNNEST` with arrays. Batch several hundred rows per statement instead of sending one statement per row. Keep each batch in one transaction, and use the retry wrapper around it.

```sql
INSERT INTO events (id, kind) VALUES
  (gen_random_uuid(), 'click'),
  (gen_random_uuid(), 'view');
```

## 72: What is the COPY command used for?

`COPY FROM STDIN` loads data from a stream in one fast operation, and CockroachDB supports it for bulk loads. In Node.js you can use the `pg-copy-streams` package to stream CSV data into a table. It is faster than many single inserts for large imports.

## 73: How do you import a CSV file into CockroachDB?

You can use `IMPORT INTO` for CSV and other formats, which is designed for large loads. It runs as a job that you can check in the DB Console or with `SHOW JOBS`. For a small file, `COPY` or batched inserts are also fine.

```sql
IMPORT INTO customers (id, name, email)
  CSV DATA ('nodelocal://1/customers.csv')
  WITH skip = '1';
```

## 74: What are changefeeds?

Changefeeds stream row changes from a table to a sink such as Kafka, a cloud storage bucket or a webhook. They are created with `CREATE CHANGEFEED`. They are useful for search indexes, caches and event-driven apps. Which sinks and options you can use depends on your license and plan, so check the docs for your version.

## 75: How do you see running jobs?

Run `SHOW JOBS` in SQL or open the Jobs page in the DB Console. Jobs include backups, restores, imports, schema changes and changefeeds. A job's status shows whether it is running, paused, failed or succeeded.

```sql
SHOW JOBS;
```

## 76: How do you back up a CockroachDB cluster?

Use `BACKUP` with a destination such as a cloud storage URL, and `RESTORE` to bring the data back. Full backups can be followed by incremental backups. Backups run as jobs, and you should test restores regularly, because a backup you have never restored is not proven.

```sql
BACKUP INTO 's3://my-bucket/crdb?AUTH=implicit' AS OF SYSTEM TIME '-10s';
```

## 77: What is a point-in-time restore?

It means restoring the data as it was at a chosen moment, using full and incremental backups plus revision history. CockroachDB supports restoring to a timestamp with the `AS OF SYSTEM TIME` option, which is useful after a bad delete. Backups must keep revision history for this to work.

## 78: How do you read the cluster health from SQL?

Use the built-in system views and `SHOW` commands. The DB Console is the main place for health, but automated checks often call the HTTP health endpoint on each node, such as `/health`, from a load balancer or monitoring tool.

## 79: What is the difference between a single-region and a multi-region deployment?

A single-region cluster keeps all nodes close together, so latency is low, but a regional outage stops the service. A multi-region deployment spreads nodes across regions, so the database can survive a regional failure. The cost is higher write latency, because a commit may need replicas in other regions.

## 80: How do you tag nodes with their region?

Start each node with a `--locality` flag. The locality holds key-value tiers such as region and zone. CockroachDB uses these tags to place replicas and to plan queries.

```bash
cockroach start --locality=region=us-east1,zone=us-east1-b --join=node1:26257
```

## 81: What is a multi-region database?

It is a database with regions added to it, so that tables can be placed according to the region of their rows. You add regions with `ALTER DATABASE ... ADD REGION`. The database then has a primary region, and tables can choose their own locality.

```sql
ALTER DATABASE bank ADD REGION 'europe-west1';
```

## 82: What is REGIONAL BY ROW?

It is a table locality where each row is stored in the region named in a hidden or explicit region column. Rows that users write from their home region stay close to them, which keeps reads and writes fast. It is a good fit for user data that belongs to one region.

## 83: What is GLOBAL table locality?

A GLOBAL table is read quickly from every region, at the cost of slower writes. It suits small reference tables, such as currency codes or product settings, that change rarely and are read everywhere.

## 84: What is REGIONAL table locality?

A REGIONAL table keeps its data in one home region. Queries from that region are fast, and queries from other regions travel further. It suits data that belongs to a single region, such as a regional inventory table.

## 85: What does SURVIVE REGION FAILURE mean?

It is a survival goal for a multi-region database. When you set it, CockroachDB keeps enough replicas in other regions so the database can keep serving after a whole region goes down. It usually costs more replicas and slower writes than surviving only a zone failure.

```sql
ALTER DATABASE bank SURVIVE REGION FAILURE;
```

## 86: What does SURVIVE ZONE FAILURE mean?

It is the default survival goal. The database keeps serving if one availability zone fails, as long as the replicas are spread across zones. It does not protect against the loss of a whole region, so use it when all data can live in one region.

## 87: How do you check the locality of a table?

Run `SHOW CREATE TABLE` or query the database and table details with `SHOW REGIONS`. The output shows the table's locality setting and the region of each row when it is regional by row.

```sql
SHOW REGIONS FROM DATABASE bank;
```

## 88: How do zone configurations control replica placement?

Zone configurations set how many replicas exist, which constraints apply and where leases should prefer to live. You set them with `ALTER TABLE ... CONFIGURE ZONE` or at the database level. Use them when you need replicas in specific regions, such as for data residency rules.

```sql
ALTER TABLE orders CONFIGURE ZONE USING num_replicas = 5;
```

## 89: What is a placement restriction?

A placement restriction limits where a database's replicas may live. With a restricted placement, replicas stay in the regions you list, which helps with data residency rules. The trade-off is that the database cannot use regions outside that list for survival.

## 90: How do you connect to a cluster from Node.js with TLS?

Use a connection URL with `sslmode=verify-full` and the root certificate path. Pass the certificate to `pg` through the `ssl` option. This check makes sure the server is the one you expect, which matters for any production cluster.

```js
const fs = require("fs");
const { Pool } = require("pg");

const pool = new Pool({
  host: "db.example.internal",
  port: 26257,
  user: "app_user",
  database: "bank",
  ssl: {
    ca: fs.readFileSync("/etc/certs/ca.crt").toString(),
    rejectUnauthorized: true,
  },
});
```

## 91: How do you create a SQL user with a password?

Use `CREATE USER` with a password, then grant the right privileges on the database. Limit each app to the tables it needs. Avoid using the `root` user from application code.

```sql
CREATE USER app_user WITH PASSWORD 'use-a-long-random-secret';
GRANT SELECT, INSERT, UPDATE ON TABLE accounts TO app_user;
```

## 92: What are roles in CockroachDB?

A role is a named group that holds privileges. You grant privileges to roles, then add users to them. This keeps permissions easier to manage than granting each user one by one.

## 93: How do you set the connection pool size in Node.js?

Set the `max` option on the `Pool`. The right number depends on your app and the cluster, but a small pool per app instance is usually best. Too many connections waste memory on the cluster and slow down every query.

```js
const pool = new Pool({ connectionString: process.env.DATABASE_URL, max: 10 });
```

## 94: Why does a long-running query hurt a busy cluster?

It holds locks and uses CPU and memory on the nodes that serve it, which slows other traffic. Set statement timeouts so runaway queries stop, and run heavy reports on a read replica or with `AS OF SYSTEM TIME`.

```sql
SET statement_timeout = '5s';
```

## 95: What is a statement timeout?

It is a limit on how long one statement may run. When the limit is reached, CockroachDB cancels the statement. You can set it per session, per database or per role, which protects the cluster from slow queries that do not end.

## 96: How do you find slow queries?

Use the Statements page in the DB Console, which shows statement statistics such as latency and execution count. You can also query the statement statistics views in SQL. Look at the top queries by total time, not only the slowest single run.

## 97: What is a schema change in CockroachDB?

It is a change to the table structure, such as adding a column or an index. CockroachDB runs most schema changes online, so reads and writes keep working while the change runs. Large changes run as jobs that you can watch with `SHOW JOBS`.

## 98: Can you add a column without locking the table?

In most cases, yes. Adding a nullable column or a column with a constant default is fast and online. Backfilling data for a new column or building a large index takes longer, so run those in off-peak hours and watch the job status.

```sql
ALTER TABLE accounts ADD COLUMN status STRING NULL;
```

## 99: How do you rename a table or column?

Use `ALTER TABLE ... RENAME TO` for tables and `ALTER TABLE ... RENAME COLUMN` for columns. Renames are quick metadata changes, but app code that uses the old name will break as soon as the change is applied. Deploy the code change and the rename in a safe order.

```sql
ALTER TABLE accounts RENAME COLUMN owner_name TO holder_name;
```

## 100: How do you test code that uses CockroachDB?

Run a local single node with `cockroach start-single-node` or `cockroach demo` in your test setup. Run your test suite against it, create the schema in each test run and use the same retry wrapper the app uses. Testing with a real CockroachDB catches differences that a mock or another database would hide.

# Advanced Questions (101-150)

## 101: How does CockroachDB achieve serializable transactions without a central lock manager?

It uses hybrid logical clocks (HLC) to order transactions, and each transaction gets a timestamp. Writes are intents that other transactions can see and resolve. If a reader meets a write with a newer timestamp, the transaction may be pushed to a later timestamp or restarted. This gives serializable results without one global lock service.

## 102: What is a hybrid logical clock?

An HLC combines the physical wall clock with a logical counter. It keeps timestamps close to real time and still increases even when clocks on different nodes disagree slightly. CockroachDB uses it to order events across nodes without the special hardware that Spanner uses.

## 103: What is the max clock offset setting?

It is the maximum difference CockroachDB allows between clocks on different nodes. If a node sees a clock that is further away than this limit, it shuts itself down to protect correctness. Keep clocks synchronized with NTP or a similar service, and do not raise this value to hide clock problems.

## 104: What is a write intent?

A write intent is a provisional value that a transaction writes before it commits. Other transactions that read the key see the intent and check the status of the writing transaction. Once the transaction commits, the intents are resolved into committed values.

## 105: What is a transaction record?

The transaction record is a small row stored with the transaction's anchor key. It holds the status (pending, committed or aborted) and the timestamp. The commit point is when this record moves to committed, and intents that point at it are resolved after that.

## 106: What is a parallel commit?

Parallel commit lets a transaction report success before all its intents are written. It writes the transaction record as STAGING with the list of in-flight writes, then waits for those writes to finish. If all of them succeed, the transaction is committed. This cuts one round trip of latency from many commits.

## 107: What is a timestamp push?

A push happens when a transaction finds a conflicting intent or a read at a newer timestamp. The conflicting transaction may be told to move its timestamp forward so the two can order correctly. When the push cannot make the order valid, the transaction restarts and returns a retry error.

## 108: What is the difference between a read refresh and a restart?

A read refresh checks that the values a transaction already read have not changed when its timestamp moves forward. If they have not changed, the transaction continues without a retry error. If they changed, the transaction must restart. Refreshes are why many conflicts resolve without the app noticing.

## 109: What are the common transaction retry error types?

Examples include `RETRY_WRITE_TOO_OLD`, `RETRY_SERIALIZABLE` and `RETRY_ASYNC_WRITE_FAILURE`. The reference page in the docs describes each one. All of them use SQLSTATE 40001, so the same retry wrapper handles them, but the reason helps you tune the schema and access pattern.

## 110: How does the SAVEPOINT cockroach_restart pattern work?

It is an older client-side retry protocol. The app sets a savepoint named `cockroach_restart` at the start of the transaction, and on a 40001 error it rolls back to that savepoint and reruns the statements. It is still supported for compatibility, but the simple whole-transaction retry loop is clearer and works with most drivers.

## 111: How does CockroachDB decide where a range's leaseholder should be?

The allocator looks at lease preferences, locality and where most reads and writes come from. A lease moves toward the region or node that serves the most traffic when your settings allow it. You can set lease preferences with zone configurations to keep leases in a home region.

## 112: What is a lease preference?

It is a zone configuration setting that asks CockroachDB to place leases on nodes that match a locality, such as a region. It affects where reads and writes are served from, not where replicas are stored. Use it together with replica constraints when you care about latency.

## 113: How does a range split happen?

When a range grows past the size limit or gets heavy load, CockroachDB picks a split key near the middle or at a load-based point. It then creates two ranges with a Raft-managed operation. Splits happen online, so the table keeps serving reads and writes during the process.

## 114: What is range merging?

When adjacent ranges become small, CockroachDB merges them back together. This keeps the number of ranges manageable, because too many small ranges add overhead to every query and every heartbeat. The merge is also done online.

## 115: What is the rebalancing process?

The allocator moves replicas and leases from busy or full nodes to nodes with spare capacity, based on store load and locality. Rebalancing is automatic. After you add nodes, the cluster slowly moves data onto them, and you can watch the progress in the DB Console.

## 116: What is a store in CockroachDB?

A store is the storage engine on one disk. A node can have several stores, one per disk. Each store holds replicas, and the allocator balances load across stores as well as nodes. The storage engine is Pebble, a Go key-value store.

## 117: What storage engine does CockroachDB use?

CockroachDB uses Pebble, a key-value store written in Go. It is an LSM-tree engine that was built for CockroachDB's workload. Earlier versions used RocksDB, and the switch is internal, so you do not need to change your SQL or Node.js code.

## 118: What is MVCC in CockroachDB?

Multi-version concurrency control keeps several versions of each key, each with a timestamp. Readers see the version that matches their timestamp, so they do not block writers. Old versions are removed by garbage collection after the GC TTL, which is set per table or database.

## 119: What is the GC TTL?

It is how long CockroachDB keeps old MVCC versions of data before garbage collection removes them. The default is 25 hours. A longer TTL allows older `AS OF SYSTEM TIME` reads and restores, but it uses more disk space.

```sql
ALTER TABLE accounts CONFIGURE ZONE USING gc.ttlseconds = 90000;
```

## 120: How does a distributed query get planned?

The gateway node builds a logical plan using table statistics. It decides which joins to use, where to push filters, and where to run each part of the query. Parts of the plan run on the nodes that hold the data, and the results are sent back to the gateway.

## 121: What are table statistics and why do they matter?

Statistics describe row counts, distinct values and histograms for columns. The optimizer uses them to choose join orders and index scans. CockroachDB creates statistics automatically, and stale statistics can lead to slow plans, so check `SHOW STATISTICS` when a query changes behavior.

```sql
SHOW STATISTICS FOR TABLE accounts;
```

## 122: How does a distributed join work?

The planner can choose a hash join, a merge join or a lookup join. The data may be shipped between nodes or the join may run where one side of the data lives. Joins that match the primary key of one table can be much cheaper than joins that need a full scan.

## 123: What is vectorized execution?

It is a way of running operators on batches of values instead of one row at a time. CockroachDB uses vectorized execution for many operators, which reduces CPU time for large scans and aggregates. You rarely need to turn it on or off, but `EXPLAIN` shows which operators run.

## 124: How does CockroachDB handle a network partition?

A node that cannot reach a majority of a range's replicas cannot commit writes to that range. The majority side keeps serving, so the system chooses consistency over availability for that range. Clients on the minority side get errors until the partition heals.

## 125: What is the trade-off in the CAP theorem for CockroachDB?

During a network partition, CockroachDB favors consistency. Ranges without a majority stop accepting writes. In normal operation, it stays available as long as a majority of each range is reachable, so the CAP trade-off applies only to the partitioned part of the cluster.

## 126: How does Google Cloud Spanner keep time across regions?

Spanner uses TrueTime, a clock API backed by GPS receivers and atomic clocks. TrueTime returns an interval with an uncertainty bound, and Spanner waits out that bound on commit. This gives external consistency with fewer assumptions about clocks, at the cost of special hardware that Google runs.

## 127: How does CockroachDB compare with Spanner on clocks?

CockroachDB uses hybrid logical clocks on commodity hardware, so you can run it on your own servers or any cloud. Spanner needs TrueTime, which Google provides. CockroachDB has to handle clock skew with the max offset setting and the uncertainty interval, while Spanner handles it with its clock API.

## 128: How does YugabyteDB compare with CockroachDB?

YugabyteDB also offers a PostgreSQL-compatible API (YSQL) and uses Raft replication over sharded data. Its query layer reuses more of PostgreSQL's code. It also has YCQL, a Cassandra-like API, so the two products differ in what they offer around the core database. Both are good choices for PostgreSQL apps, so compare features, licensing and operations for your case.

## 129: How does TiDB compare with CockroachDB?

TiDB is MySQL-compatible, so MySQL drivers like `mysql2` work with it. Its storage layer is TiKV, coordinated by a placement driver called PD, and it adds TiFlash for columnar analytics. Its default isolation is snapshot-style repeatable read with optimistic or pessimistic transaction modes, not the SERIALIZABLE default of CockroachDB.

## 130: Which should you pick if your app already uses PostgreSQL?

CockroachDB and YugabyteDB are the usual choices, because the `pg` driver and most PostgreSQL SQL carry over. Check the SQL features you rely on, such as extensions, stored procedures and specific functions, because support differs. A small proof of concept with your real queries is the best test.

## 131: Which should you pick if your app uses MySQL?

TiDB is the closest match, since it speaks the MySQL protocol. You can point a `mysql2` pool at it and keep most queries. Check the differences in SQL modes and isolation behavior before you move, because CockroachDB's PostgreSQL-style SQL would need query changes.

## 132: How do Node.js transactions differ across Spanner, CockroachDB and PostgreSQL?

With PostgreSQL and CockroachDB you manage BEGIN and COMMIT yourself, and retry on error code 40001 in CockroachDB. With Spanner's Node.js client, `database.runTransaction` retries aborted transactions for you, and your function must be safe to run again. Each system needs the same kind of care: keep transactions short and make the work safe to repeat.

## 133: Why can a retry cause duplicate side effects?

The retry reruns your whole function, so anything the function did outside the database happens again. An HTTP call that charges a card, or a message sent to a queue, can run twice. Move those actions after the commit, or use an idempotency key so repeated calls are harmless.

## 134: How do you make a write idempotent with an idempotency key?

Store a unique key with the write, such as a request ID from the client, and add a unique constraint on it. If a retry tries to insert the same key again, the unique constraint returns error 23505, and you can treat that as success. This makes retries and client retries safe.

```js
await client.query(
  "INSERT INTO payments (request_id, account_id, amount) VALUES ($1, $2, $3)",
  [requestId, accountId, amount],
);
```

## 135: How do you handle the 40001 error when the transaction is inside a larger job?

Keep the retry at the level of the smallest unit of work that can run again safely. If a job processes many rows, retry each batch instead of the full job. A failure then reruns only that batch, and the idempotency rules still hold for each one.

## 136: How do you handle connection errors separately from retry errors?

Connection errors, such as a dropped socket or a failed handshake, are not the same as serialization errors. Retry them only if the statement is safe to rerun, usually with a new client from the pool. A typical design checks `err.code === '40001'` for transaction retries and a short list of network error codes for connection retries.

## 137: Why must the retry delay be random?

If many clients retry at the same moment, they keep colliding and retrying together. A random delay, called jitter, spreads retries out and lowers contention. Combine it with exponential backoff so each attempt waits longer than the one before.

## 138: How does load balancing across nodes work for a pg client?

The pg driver connects to one address, so you need a load balancer or a DNS name that points to several nodes. The CockroachDB docs suggest a load balancer in front of the nodes. Any node can serve as the gateway, so the balancer only needs to spread connections, not know about data placement.

## 139: How do you use a connection string with several hosts?

A pg pool connects to the host named in its settings, so the usual setup is one load balancer or service name in the URL. If you need failover, let the balancer handle node failures, and keep retries in the app for transient errors.

## 140: How would you design a bank transfer across two regions?

Put each account in a REGIONAL BY ROW table, keep the transfer inside one transaction, and use the retry wrapper. Use SERIALIZABLE isolation so balances stay correct. Accept that a transfer between far regions will be slower, and show a pending state to the user if your product needs quick feedback.

## 141: How would you design a schema for a multi-tenant SaaS app on CockroachDB?

Add a `tenant_id` column to tenant tables and make it part of the primary key, such as `(tenant_id, id)`. This keeps each tenant's rows together and makes tenant queries fast. Add row-level permissions in the app or use separate schemas for isolation, and index the tenant column first in every query.

## 142: How do you handle a schema migration safely in production?

Use a migration tool that records applied changes, and make each change backward compatible. Add the new column first, deploy code that writes both, backfill in batches, then switch reads and drop the old column later. Run big index builds in off-peak hours and watch `SHOW JOBS`.

## 143: How do you find out which queries cause retries?

Look at the statement statistics in the DB Console, which show retry counts for statements. You can also log the 40001 errors in your app with the statement name. Then fix the hot rows or long transactions behind them, instead of only raising the retry limit.

## 144: How do you prevent a stale read after a write?

Read from the leaseholder without `AS OF SYSTEM TIME` after a write, so you see your own committed change. Use follower reads only for data that can be a few seconds old, such as dashboards or search pages. Mixing the two in one user flow is a common source of bugs.

## 145: What does the CockroachDB cluster do when a disk fills up?

Nodes with full disks stop accepting new replicas, and the allocator moves data away from them. Set alerts on disk usage well before the limit. A full disk can make writes fail on that store, so keep headroom for compaction and for rebalancing.

## 146: How do you upgrade a CockroachDB cluster without downtime?

Use a rolling upgrade, one node at a time, and check the version compatibility rules in the release notes first. Finalize the upgrade only after every node runs the new binary. Take a backup before you start, and test the upgrade on a staging cluster that matches production.

## 147: What should you check before you finalize an upgrade?

Check that all nodes are live and healthy, that replicas are fully replicated, and that no jobs are stuck. Also confirm your app works with the new version in staging, because a finalized upgrade is hard to roll back. The release notes list the steps for your version.

## 148: How do you tune the cost of cross-region writes?

Keep each write's data in one home region where possible, use REGIONAL BY ROW for user data and GLOBAL only for small rarely changing tables. Choose the survival goal you really need, since SURVIVE REGION FAILURE costs more. Measure commit latency in each region before you set the design.

## 149: What is the biggest design mistake people make with distributed SQL?

Treating it like a single-server database. Common mistakes include sequential primary keys, long transactions that hold locks, retry loops that are missing or unsafe, and cross-region joins on hot tables. Designing keys, transaction size and locality up front avoids most of the later pain.

## 150: How would you explain CockroachDB trade-offs to a team that only knows PostgreSQL?

Say that the SQL and drivers look the same, but data is split across nodes and every transaction can be restarted. Teams must keep transactions short, write retry-safe code, pick UUID keys and think about regions. In return, the cluster survives node and zone failures and can grow by adding nodes, with less manual sharding.
