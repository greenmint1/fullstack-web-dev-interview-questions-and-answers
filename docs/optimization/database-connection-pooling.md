# Database Connection Pooling Interview Questions and Answers

_Last updated: December 9, 2026_

150 database connection pooling interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers cover why pools exist, how to size them, the pool options in `pg`, `mysql2`, the MongoDB driver, Prisma and Knex, idle timeouts and leaks, PgBouncer, Supavisor, RDS Proxy, serverless connection storms and HTTP keep-alive pools. Code examples use JavaScript with ES modules and async/await. Version notes assume PostgreSQL 16 or 17, PgBouncer 1.21 or later, node-postgres 8.x, mysql2 3.x, the MongoDB Node.js driver 6.x and Prisma 6 or 7.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a database connection pool?](#1-what-is-a-database-connection-pool)
- [2: Why is opening a new database connection expensive?](#2-why-is-opening-a-new-database-connection-expensive)
- [3: What happens when your code asks a pool for a connection?](#3-what-happens-when-your-code-asks-a-pool-for-a-connection)
- [4: What does it mean to release a connection back to the pool?](#4-what-does-it-mean-to-release-a-connection-back-to-the-pool)
- [5: What is the difference between a pool and a client in node-postgres?](#5-what-is-the-difference-between-a-pool-and-a-client-in-node-postgres)
- [6: How do you create a pool with node-postgres?](#6-how-do-you-create-a-pool-with-node-postgres)
- [7: How do you run a single query with a pool?](#7-how-do-you-run-a-single-query-with-a-pool)
- [8: Why must you release a client that came from pool.connect()?](#8-why-must-you-release-a-client-that-came-from-poolconnect)
- [9: What does the max option do in pg.Pool?](#9-what-does-the-max-option-do-in-pgpool)
- [10: What is the default max value in pg.Pool?](#10-what-is-the-default-max-value-in-pgpool)
- [11: What is idleTimeoutMillis?](#11-what-is-idletimeoutmillis)
- [12: What is connectionTimeoutMillis?](#12-what-is-connectiontimeoutmillis)
- [13: What happens when every connection is busy?](#13-what-happens-when-every-connection-is-busy)
- [14: What does pool.end() do?](#14-what-does-poolend-do)
- [15: How do you run a transaction with a pool?](#15-how-do-you-run-a-transaction-with-a-pool)
- [16: How do you create a pool with mysql2?](#16-how-do-you-create-a-pool-with-mysql2)
- [17: What does connectionLimit do in mysql2?](#17-what-does-connectionlimit-do-in-mysql2)
- [18: What do waitForConnections and queueLimit control in mysql2?](#18-what-do-waitforconnections-and-queuelimit-control-in-mysql2)
- [19: What is the difference between pool.query and pool.execute in mysql2?](#19-what-is-the-difference-between-poolquery-and-poolexecute-in-mysql2)
- [20: How do you set a pool size in the MongoDB Node.js driver?](#20-how-do-you-set-a-pool-size-in-the-mongodb-nodejs-driver)
- [21: What is minPoolSize in the MongoDB driver?](#21-what-is-minpoolsize-in-the-mongodb-driver)
- [22: What is maxIdleTimeMS in the MongoDB driver?](#22-what-is-maxidletimems-in-the-mongodb-driver)
- [23: How do you set the pool size in Prisma?](#23-how-do-you-set-the-pool-size-in-prisma)
- [24: What is pool_timeout in Prisma?](#24-what-is-pool_timeout-in-prisma)
- [25: What is max_connections in PostgreSQL?](#25-what-is-max_connections-in-postgresql)
- [26: What is a connection storm?](#26-what-is-a-connection-storm)
- [27: What is an idle connection?](#27-what-is-an-idle-connection)
- [28: What is a connection leak?](#28-what-is-a-connection-leak)
- [29: What is PgBouncer?](#29-what-is-pgbouncer)
- [30: What are the three PgBouncer pool modes?](#30-what-are-the-three-pgbouncer-pool-modes)
- [31: What is session pooling?](#31-what-is-session-pooling)
- [32: What is transaction pooling?](#32-what-is-transaction-pooling)
- [33: What is statement pooling?](#33-what-is-statement-pooling)
- [34: What is RDS Proxy?](#34-what-is-rds-proxy)
- [35: What is Supavisor?](#35-what-is-supavisor)
- [36: What is an HTTP keep-alive connection pool in Node.js?](#36-what-is-an-http-keep-alive-connection-pool-in-nodejs)
- [37: What does maxSockets do in http.Agent?](#37-what-does-maxsockets-do-in-httpagent)
- [38: Does Redis need a connection pool?](#38-does-redis-need-a-connection-pool)
- [39: What is a pool health check?](#39-what-is-a-pool-health-check)
- [40: What is pool warm-up?](#40-what-is-pool-warm-up)
- [41: Why should the total pool size stay below the database max_connections?](#41-why-should-the-total-pool-size-stay-below-the-database-max_connections)
- [42: What is a simple starting point for pool size?](#42-what-is-a-simple-starting-point-for-pool-size)
- [43: What do totalCount, idleCount and waitingCount mean in pg.Pool?](#43-what-do-totalcount-idlecount-and-waitingcount-mean-in-pgpool)
- [44: Why should you attach an error handler to a pg.Pool?](#44-why-should-you-attach-an-error-handler-to-a-pgpool)
- [45: What does the connect event on pg.Pool tell you?](#45-what-does-the-connect-event-on-pgpool-tell-you)
- [46: What is a prepared statement?](#46-what-is-a-prepared-statement)
- [47: What is a named query in node-postgres?](#47-what-is-a-named-query-in-node-postgres)
- [48: What can go wrong if you release a client during an open transaction?](#48-what-can-go-wrong-if-you-release-a-client-during-an-open-transaction)
- [49: How does connection pooling affect latency?](#49-how-does-connection-pooling-affect-latency)
- [50: What is the difference between connection pooling and connection multiplexing?](#50-what-is-the-difference-between-connection-pooling-and-connection-multiplexing)

### Moderate Questions (51-100)

- [51: How do you calculate pool size from throughput and latency?](#51-how-do-you-calculate-pool-size-from-throughput-and-latency)
- [52: Why can a bigger pool make an app slower?](#52-why-can-a-bigger-pool-make-an-app-slower)
- [53: How do you size the pool when you run many app instances?](#53-how-do-you-size-the-pool-when-you-run-many-app-instances)
- [54: How do you choose max_connections on a PostgreSQL server?](#54-how-do-you-choose-max_connections-on-a-postgresql-server)
- [55: How do you enable SSL in a pg.Pool?](#55-how-do-you-enable-ssl-in-a-pgpool)
- [56: Why set application_name in the connection?](#56-why-set-application_name-in-the-connection)
- [57: What do statement_timeout and idle_in_transaction_session_timeout do?](#57-what-do-statement_timeout-and-idle_in_transaction_session_timeout-do)
- [58: How do you set a query timeout in pg?](#58-how-do-you-set-a-query-timeout-in-pg)
- [59: What is the difference between pool wait timeout and query timeout?](#59-what-is-the-difference-between-pool-wait-timeout-and-query-timeout)
- [60: How do you handle pool exhaustion in an Express route?](#60-how-do-you-handle-pool-exhaustion-in-an-express-route)
- [61: How do you write a transaction helper for pg?](#61-how-do-you-write-a-transaction-helper-for-pg)
- [62: Why pass the error to release() in pg?](#62-why-pass-the-error-to-release-in-pg)
- [63: Which errors mean a pooled connection is dead?](#63-which-errors-mean-a-pooled-connection-is-dead)
- [64: Should you retry a query after a connection error?](#64-should-you-retry-a-query-after-a-connection-error)
- [65: What does keepAlive do in pg?](#65-what-does-keepalive-do-in-pg)
- [66: What are the idle timeout settings in mysql2?](#66-what-are-the-idle-timeout-settings-in-mysql2)
- [67: What is enableKeepAlive in mysql2?](#67-what-is-enablekeepalive-in-mysql2)
- [68: How does Prisma's connection pool work?](#68-how-does-prismas-connection-pool-work)
- [69: How do you avoid creating many PrismaClient instances?](#69-how-do-you-avoid-creating-many-prismaclient-instances)
- [70: What is error P2024 in Prisma?](#70-what-is-error-p2024-in-prisma)
- [71: How do you use Prisma with PgBouncer?](#71-how-do-you-use-prisma-with-pgbouncer)
- [72: What does maxConnecting do in the MongoDB driver?](#72-what-does-maxconnecting-do-in-the-mongodb-driver)
- [73: What is waitQueueTimeoutMS in the MongoDB driver?](#73-what-is-waitqueuetimeoutms-in-the-mongodb-driver)
- [74: How does Mongoose handle connection pools?](#74-how-does-mongoose-handle-connection-pools)
- [75: Why should one process share one database pool?](#75-why-should-one-process-share-one-database-pool)
- [76: How do you shut down a pool cleanly?](#76-how-do-you-shut-down-a-pool-cleanly)
- [77: How do pools behave when you run cluster mode or PM2?](#77-how-do-pools-behave-when-you-run-cluster-mode-or-pm2)
- [78: Why does session state break under PgBouncer transaction mode?](#78-why-does-session-state-break-under-pgbouncer-transaction-mode)
- [79: Do advisory locks work with transaction pooling?](#79-do-advisory-locks-work-with-transaction-pooling)
- [80: Does LISTEN and NOTIFY work with transaction pooling?](#80-does-listen-and-notify-work-with-transaction-pooling)
- [81: What is idle in transaction, and why is it a problem?](#81-what-is-idle-in-transaction-and-why-is-it-a-problem)
- [82: How do you see pool connections in PostgreSQL?](#82-how-do-you-see-pool-connections-in-postgresql)
- [83: Which pool metrics should you alert on?](#83-which-pool-metrics-should-you-alert-on)
- [84: How do you load test a pool?](#84-how-do-you-load-test-a-pool)
- [85: How do you handle pool size during a blue-green deploy?](#85-how-do-you-handle-pool-size-during-a-blue-green-deploy)
- [86: What is a per-role connection limit in PostgreSQL?](#86-what-is-a-per-role-connection-limit-in-postgresql)
- [87: Should read replicas have their own pool?](#87-should-read-replicas-have-their-own-pool)
- [88: How do you configure a pool in Knex?](#88-how-do-you-configure-a-pool-in-knex)
- [89: How do you configure a pool in Sequelize?](#89-how-do-you-configure-a-pool-in-sequelize)
- [90: How do you set pool limits in TypeORM for PostgreSQL?](#90-how-do-you-set-pool-limits-in-typeorm-for-postgresql)
- [91: How do you pool connections for Redis in Node.js?](#91-how-do-you-pool-connections-for-redis-in-nodejs)
- [92: How do you enable HTTP keep-alive for outgoing requests in Node.js?](#92-how-do-you-enable-http-keep-alive-for-outgoing-requests-in-nodejs)
- [93: What is undici's Pool class?](#93-what-is-undicis-pool-class)
- [94: What timeouts should an HTTP server set for keep-alive?](#94-what-timeouts-should-an-http-server-set-for-keep-alive)
- [95: Why do pools break after a database failover?](#95-why-do-pools-break-after-a-database-failover)
- [96: What does TLS cost in a pool?](#96-what-does-tls-cost-in-a-pool)
- [97: How do you test code that uses a pool?](#97-how-do-you-test-code-that-uses-a-pool)
- [98: How should a serverless function hold a pool?](#98-how-should-a-serverless-function-hold-a-pool)
- [99: What is a connection storm in serverless, and how do you limit it?](#99-what-is-a-connection-storm-in-serverless-and-how-do-you-limit-it)
- [100: How do you set the maximum concurrency for a serverless function that uses a database?](#100-how-do-you-set-the-maximum-concurrency-for-a-serverless-function-that-uses-a-database)

### Advanced Questions (101-150)

- [101: How does PgBouncer assign server connections in transaction mode?](#101-how-does-pgbouncer-assign-server-connections-in-transaction-mode)
- [102: What does max_client_conn and default_pool_size mean in PgBouncer?](#102-what-does-max_client_conn-and-default_pool_size-mean-in-pgbouncer)
- [103: What is reserve_pool_size in PgBouncer?](#103-what-is-reserve_pool_size-in-pgbouncer)
- [104: Which PgBouncer settings control the pool for each database?](#104-which-pgbouncer-settings-control-the-pool-for-each-database)
- [105: What is the PgBouncer prepared statement problem?](#105-what-is-the-pgbouncer-prepared-statement-problem)
- [106: What did PgBouncer 1.21 change for prepared statements?](#106-what-did-pgbouncer-121-change-for-prepared-statements)
- [107: What limits remain for prepared statements in PgBouncer?](#107-what-limits-remain-for-prepared-statements-in-pgbouncer)
- [108: How do you set up PgBouncer for prepared statements in Node.js?](#108-how-do-you-set-up-pgbouncer-for-prepared-statements-in-nodejs)
- [109: What is the trade-off with the node-postgres named query cache?](#109-what-is-the-trade-off-with-the-node-postgres-named-query-cache)
- [110: How do you handle a prepared statement error in a driver?](#110-how-do-you-handle-a-prepared-statement-error-in-a-driver)
- [111: What does PgBouncer's pause and resume do?](#111-what-does-pgbouncers-pause-and-resume-do)
- [112: How do you monitor PgBouncer?](#112-how-do-you-monitor-pgbouncer)
- [113: How does PgBouncer authenticate clients?](#113-how-does-pgbouncer-authenticate-clients)
- [114: Is TLS needed between the app and PgBouncer?](#114-is-tls-needed-between-the-app-and-pgbouncer)
- [115: Why can one PgBouncer be a single point of failure?](#115-why-can-one-pgbouncer-be-a-single-point-of-failure)
- [116: How does Supavisor differ from PgBouncer?](#116-how-does-supavisor-differ-from-pgbouncer)
- [117: What is the trade-off between a built-in pooler and an app-side pool?](#117-what-is-the-trade-off-between-a-built-in-pooler-and-an-app-side-pool)
- [118: How does RDS Proxy pin a connection?](#118-how-does-rds-proxy-pin-a-connection)
- [119: What are the main RDS Proxy settings?](#119-what-are-the-main-rds-proxy-settings)
- [120: Why does RDS Proxy help Lambda functions?](#120-why-does-rds-proxy-help-lambda-functions)
- [121: What happens when RDS Proxy runs out of connections?](#121-what-happens-when-rds-proxy-runs-out-of-connections)
- [122: How does Neon's connection pooling work?](#122-how-does-neons-connection-pooling-work)
- [123: What is Cloudflare Hyperdrive?](#123-what-is-cloudflare-hyperdrive)
- [124: Why do serverless HTTP database drivers exist?](#124-why-do-serverless-http-database-drivers-exist)
- [125: What is Prisma Accelerate?](#125-what-is-prisma-accelerate)
- [126: How does a thundering herd form after a restart?](#126-how-does-a-thundering-herd-form-after-a-restart)
- [127: What is backpressure in a connection pool?](#127-what-is-backpressure-in-a-connection-pool)
- [128: When should you fail fast instead of waiting in the pool queue?](#128-when-should-you-fail-fast-instead-of-waiting-in-the-pool-queue)
- [129: How does a circuit breaker help a connection pool?](#129-how-does-a-circuit-breaker-help-a-connection-pool)
- [130: How do you size a pool from measured wait time?](#130-how-do-you-size-a-pool-from-measured-wait-time)
- [131: What is the risk of a pool that is too big in a multi-tenant system?](#131-what-is-the-risk-of-a-pool-that-is-too-big-in-a-multi-tenant-system)
- [132: Why do stuck queries hide problems in pool metrics?](#132-why-do-stuck-queries-hide-problems-in-pool-metrics)
- [133: Why should you set a TCP keep-alive below the idle timeout of a firewall?](#133-why-should-you-set-a-tcp-keep-alive-below-the-idle-timeout-of-a-firewall)
- [134: How do you detect a dead connection in a pool?](#134-how-do-you-detect-a-dead-connection-in-a-pool)
- [135: What does maxUses or a maximum connection age do?](#135-what-does-maxuses-or-a-maximum-connection-age-do)
- [136: Why is each PostgreSQL connection expensive on the server?](#136-why-is-each-postgresql-connection-expensive-on-the-server)
- [137: What is superuser_reserved_connections?](#137-what-is-superuser_reserved_connections)
- [138: How does MySQL idle timeout affect pools?](#138-how-does-mysql-idle-timeout-affect-pools)
- [139: What MongoDB driver monitoring events exist for pools?](#139-what-mongodb-driver-monitoring-events-exist-for-pools)
- [140: How does the MongoDB driver handle replica set failover?](#140-how-does-the-mongodb-driver-handle-replica-set-failover)
- [141: Why is maxConnecting relevant during failover?](#141-why-is-maxconnecting-relevant-during-failover)
- [142: How does a Redis connection limit work?](#142-how-does-a-redis-connection-limit-work)
- [143: Why should blocking Redis commands use their own connection?](#143-why-should-blocking-redis-commands-use-their-own-connection)
- [144: How do you keep a Redis client from reconnecting in a loop?](#144-how-do-you-keep-a-redis-client-from-reconnecting-in-a-loop)
- [145: What metrics should a pool dashboard include?](#145-what-metrics-should-a-pool-dashboard-include)
- [146: How do you set an SLO for pool wait time?](#146-how-do-you-set-an-slo-for-pool-wait-time)
- [147: How do you find a connection leak in production?](#147-how-do-you-find-a-connection-leak-in-production)
- [148: How do you walk through an incident where the pool is exhausted?](#148-how-do-you-walk-through-an-incident-where-the-pool-is-exhausted)
- [149: How do you plan a move from direct connections to PgBouncer in transaction mode?](#149-how-do-you-plan-a-move-from-direct-connections-to-pgbouncer-in-transaction-mode)
- [150: How do you choose between an app-side pool, a server-side pooler and a managed proxy?](#150-how-do-you-choose-between-an-app-side-pool-a-server-side-pooler-and-a-managed-proxy)

---

# Easy Questions (1-50)

## 1: What is a database connection pool?

A connection pool is a set of open database connections that an application keeps ready for reuse. When code needs to run a query, it borrows a connection from the pool, uses it, and returns it. The app does not open and close a new connection for every request, which saves time and server resources.

## 2: Why is opening a new database connection expensive?

Opening a connection takes several round trips over the network. For PostgreSQL it also includes a TCP handshake, optional TLS negotiation, authentication, and the start of a new backend process on the server. This can take tens of milliseconds or more, which is often longer than the query itself.

## 3: What happens when your code asks a pool for a connection?

If an idle connection is available, the pool hands it over right away. If all connections are busy and the pool is below its maximum size, it opens a new one. If the pool is at its maximum, the request waits in a queue until a connection is released or a timeout passes.

## 4: What does it mean to release a connection back to the pool?

Releasing a connection returns it to the pool so another request can use it. The connection stays open. In `pg`, you call `client.release()` after you use a client from `pool.connect()`. If you forget, the connection stays checked out, and the pool slowly runs out of connections.

## 5: What is the difference between a pool and a client in node-postgres?

A `Client` is a single connection to PostgreSQL. A `Pool` manages many clients and hands them out as needed. For simple queries, you can call `pool.query()`, and the pool takes and releases a client for you.

## 6: How do you create a pool with node-postgres?

Create one pool per database and share it across the app.

```js
import pg from "pg";

export const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,
  idleTimeoutMillis: 30_000,
  connectionTimeoutMillis: 2_000,
});
```

## 7: How do you run a single query with a pool?

Call `pool.query()` with the SQL text and the parameters. The pool gets a client, runs the query, and releases the client when the query finishes.

```js
const { rows } = await pool.query("SELECT id, email FROM users WHERE id = $1", [
  userId,
]);
```

## 8: Why must you release a client that came from pool.connect()?

A client from `pool.connect()` is checked out until you release it. If you skip the release, that connection is never reused, and the next callers wait for a free connection. Use `try` and `finally` so the release always runs.

```js
const client = await pool.connect();
try {
  await client.query("SELECT 1");
} finally {
  client.release();
}
```

## 9: What does the max option do in pg.Pool?

`max` is the largest number of clients the pool keeps open at one time. When every client is busy, new requests wait in a queue. It limits how many connections your app opens to the database, so it is the main setting for pool size.

## 10: What is the default max value in pg.Pool?

The default `max` in node-postgres is 10. Many apps set it explicitly so the value is clear to the team and does not change with library updates.

## 11: What is idleTimeoutMillis?

It is the time a client can sit unused in the pool before the pool closes it. Closing idle clients lets the pool shrink after a traffic spike. Set it lower than any idle timeout on the server, proxy, or firewall, so the pool closes the connection first.

## 12: What is connectionTimeoutMillis?

It is how long a new connection attempt can take before it fails. In `pg`, the default is 0, which means no timeout, so a hung database can block your app. Setting a value like 2000 to 5000 makes failures visible sooner.

## 13: What happens when every connection is busy?

New requests wait in the pool's internal queue. If `connectionTimeoutMillis` is set, the wait ends with an error after that time. If it is not set, requests can wait forever, which looks like the app is hanging.

## 14: What does pool.end() do?

`pool.end()` closes all idle clients and waits for checked-out clients to be released before it closes them. Call it during shutdown, for example on `SIGTERM`, and after tests finish. Once you call it, the pool cannot be used again.

## 15: How do you run a transaction with a pool?

A transaction must use one client for every statement, so you cannot use `pool.query()` for the whole transaction. Check out a client, run `BEGIN`, the work, and `COMMIT`, and roll back on errors. Release the client in `finally`.

```js
const client = await pool.connect();
try {
  await client.query("BEGIN");
  await client.query(
    "UPDATE accounts SET balance = balance - $1 WHERE id = $2",
    [50, 1],
  );
  await client.query(
    "UPDATE accounts SET balance = balance + $1 WHERE id = $2",
    [50, 2],
  );
  await client.query("COMMIT");
} catch (err) {
  await client.query("ROLLBACK");
  throw err;
} finally {
  client.release();
}
```

## 16: How do you create a pool with mysql2?

Use `mysql2/promise` and call `createPool`. The pool hands out connections, and `pool.query` or `pool.execute` runs the SQL on one of them.

```js
import mysql from "mysql2/promise";

const pool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: "shop",
  connectionLimit: 10,
  waitForConnections: true,
  queueLimit: 0,
});

const [rows] = await pool.query("SELECT id, name FROM products LIMIT 10");
```

## 17: What does connectionLimit do in mysql2?

It sets the maximum number of connections the pool opens. The default is 10. Like `max` in `pg`, it caps how many connections your app can use at one time.

## 18: What do waitForConnections and queueLimit control in mysql2?

`waitForConnections` decides what happens when no connection is free. If it is `true`, the request waits in a queue. If it is `false`, the request fails at once. `queueLimit` is the maximum number of waiting requests. The default of 0 means no limit, so the queue can grow without bound.

## 19: What is the difference between pool.query and pool.execute in mysql2?

`pool.query` sends the SQL as text and fills in values on the client side. `pool.execute` uses server-side prepared statements, so it takes positional `?` parameters that go to the server. Use `execute` when you want the server to parse the statement once and reuse it, and use `query` for simple statements.

## 20: How do you set a pool size in the MongoDB Node.js driver?

Pass `maxPoolSize` to `MongoClient`. Each `MongoClient` has its own pool, so create one client per process and reuse it.

```js
import { MongoClient } from "mongodb";

const client = new MongoClient(process.env.MONGODB_URI, {
  maxPoolSize: 50,
  minPoolSize: 5,
  maxIdleTimeMS: 60_000,
});
await client.connect();
const db = client.db("app");
```

## 21: What is minPoolSize in the MongoDB driver?

`minPoolSize` is the number of connections the driver keeps open even when idle. This avoids a slow start after quiet periods. Keep it below `maxPoolSize`.

## 22: What is maxIdleTimeMS in the MongoDB driver?

It is the time a connection can sit idle in the pool before the driver closes it. It lets the pool shrink back to `minPoolSize` after a busy period.

## 23: How do you set the pool size in Prisma?

Use the `connection_limit` parameter in the database URL. Prisma then opens up to that many connections for the Prisma Client instance.

```
postgresql://user:password@host:5432/app?connection_limit=10&pool_timeout=20
```

## 24: What is pool_timeout in Prisma?

It is how long, in seconds, a query waits for a free connection before Prisma gives up. In Prisma 6 the default is 10 seconds. A value of 0 turns the timeout off. If the wait runs out, Prisma throws an error that says it timed out fetching a new connection from the pool.

## 25: What is max_connections in PostgreSQL?

It is the maximum number of client sessions the server accepts at one time. The default is 100. Each connection uses server memory and a backend process, so this value limits how many app pools can connect in total.

## 26: What is a connection storm?

A connection storm happens when many clients or processes open connections at the same time. This can happen after a deploy, a restart, or a spike in serverless invocations. The database hits `max_connections`, new requests fail, and retries make the problem worse.

## 27: What is an idle connection?

An idle connection is open but not running a query or holding a transaction. Idle connections in a pool are normal, but a large number of them still use server memory. Watch them in `pg_stat_activity` with `state = 'idle'`.

## 28: What is a connection leak?

A connection leak is a connection that the app takes from the pool and never returns. Common causes are a missing `release()`, an exception that skips the release, or a stream that never ends. Over time the pool runs out of free connections, and requests start to time out.

## 29: What is PgBouncer?

PgBouncer is a lightweight connection pooler for PostgreSQL. Apps connect to PgBouncer, and PgBouncer keeps a smaller set of real connections to the database. It runs as a separate process, so many app clients can share a few server connections.

## 30: What are the three PgBouncer pool modes?

- Session mode gives a client one server connection for the whole session.
- Transaction mode gives a server connection to a client only for the length of one transaction.
- Statement mode gives a server connection only for one statement, and multi-statement transactions are not allowed.

Transaction mode is the most common choice for web apps.

## 31: What is session pooling?

In session pooling, a client keeps the same server connection from connect to disconnect. It supports everything a direct connection supports, including prepared statements, `SET` variables, and advisory locks. It gives the least pooling benefit because a connection is busy as long as the client is connected.

## 32: What is transaction pooling?

In transaction pooling, a server connection is attached to a client only while a transaction runs. After `COMMIT` or `ROLLBACK`, the connection goes back to the shared pool. This lets a few server connections serve many clients. Session state such as `SET` values and temporary tables may not carry over between transactions.

## 33: What is statement pooling?

In statement pooling, PgBouncer returns the server connection after each statement. Multi-statement transactions are not allowed in this mode. It is rarely used because most apps depend on transactions.

## 34: What is RDS Proxy?

RDS Proxy is an AWS managed connection pool that sits between your app and an RDS or Aurora database. Your app connects to the proxy endpoint. The proxy keeps a pool of database connections, so Lambda functions and other short-lived clients do not open a new connection each time.

## 35: What is Supavisor?

Supavisor is the connection pooler used by Supabase. It is a multi-tenant pooler written in Elixir. It supports transaction and session modes, and Supabase exposes it on a port separate from the direct database port. Check the Supabase docs for the current ports and modes.

## 36: What is an HTTP keep-alive connection pool in Node.js?

Keep-alive lets an HTTP client reuse a TCP connection for many requests, instead of opening a new one each time. In Node.js, `http.Agent` with `keepAlive: true` keeps sockets open and reuses them. The agent's `maxSockets` option limits how many sockets it opens per host.

## 37: What does maxSockets do in http.Agent?

`maxSockets` sets the maximum number of sockets the agent opens to one host and port at the same time. Extra requests wait in a queue. The default is `Infinity`, so setting a limit protects the target service from too many parallel calls.

## 38: Does Redis need a connection pool?

Most Redis clients, such as `ioredis` and `node-redis`, send many commands over one connection. Commands are queued and answered in order, so one connection can handle a lot of traffic. A separate pool is useful for blocking commands like `BLPOP`, which hold a connection while they wait.

## 39: What is a pool health check?

A health check confirms that a connection still works before the app uses it. It can run a cheap query such as `SELECT 1` when a connection is checked out, or on a timer. Health checks catch connections broken by a restart, a failover, or a firewall that dropped an idle socket.

## 40: What is pool warm-up?

Pool warm-up opens some connections before real traffic arrives. This helps the first requests after a deploy avoid the cost of new connections. Some pools support a minimum size for this. Warm-up should be kept small, since every warm connection still counts toward `max_connections`.

## 41: Why should the total pool size stay below the database max_connections?

Other processes also need connections, such as migrations, admin tools, monitoring, backups, and other apps. PostgreSQL also reserves some slots for superusers. If your app pools use all of `max_connections`, those other processes cannot connect.

## 42: What is a simple starting point for pool size?

A common starting point is to keep the pool small, around 10 connections per instance, and measure. Adding connections past the point where the database CPU is busy usually adds queueing, not speed. Tune from measured wait time and database load, not from a guess.

## 43: What do totalCount, idleCount and waitingCount mean in pg.Pool?

`totalCount` is the number of clients the pool has open. `idleCount` is the number of clients not currently checked out. `waitingCount` is the number of requests waiting for a client. Export these as metrics to see pool pressure over time.

```js
setInterval(() => {
  console.log({
    total: pool.totalCount,
    idle: pool.idleCount,
    waiting: pool.waitingCount,
  });
}, 10_000).unref();
```

## 44: Why should you attach an error handler to a pg.Pool?

An idle client can receive an error from the server, for example when the server restarts. If the pool emits an `error` event and no listener is attached, Node.js can crash. Attach a listener so you can log the error and let the pool replace the client.

```js
pool.on("error", (err) => {
  console.error("Idle client error", err);
});
```

## 45: What does the connect event on pg.Pool tell you?

The `connect` event fires each time the pool opens a new physical connection. It is useful for debugging, because a rising number of connect events can mean connections are being closed and reopened too often.

## 46: What is a prepared statement?

A prepared statement is a SQL statement that the server parses and plans once, then runs many times with different parameters. It can reduce parse work for repeated queries. Prepared statements belong to a server connection, which matters when a pooler moves clients between connections.

## 47: What is a named query in node-postgres?

In `pg`, passing a `name` property to a query asks the server to create a named prepared statement. The name is kept on the server connection. Using the same name on another connection creates a new statement there, so names and pools need care.

```js
await pool.query({
  name: "get-user-by-id",
  text: "SELECT id, email FROM users WHERE id = $1",
  values: [42],
});
```

## 48: What can go wrong if you release a client during an open transaction?

The connection goes back to the pool with the transaction still open. The next request that uses the connection may run inside that transaction, and it may hold locks. Always finish the transaction with `COMMIT` or `ROLLBACK` before you release the client.

## 49: How does connection pooling affect latency?

Pooling removes the connection setup cost from each request, which lowers latency. But when the pool is full, requests wait in a queue, which adds latency too. A good pool keeps the wait time near zero, and you watch the wait time along with query time.

## 50: What is the difference between connection pooling and connection multiplexing?

Pooling gives each borrower a whole connection for a while, then takes it back. Multiplexing sends commands from many callers over one connection at the same time, and answers come back in order. Redis clients usually multiplex. PostgreSQL connections are not multiplexed by the server, so pooling is the usual approach there.

# Moderate Questions (51-100)

## 51: How do you calculate pool size from throughput and latency?

Use Little's law: the number of busy connections equals requests per second times the average time each request holds a connection. If the app handles 200 requests per second and each holds a connection for 20 ms, you need about 200 × 0.02 = 4 busy connections. Add headroom for spikes and slow queries, then confirm with load tests.

## 52: Why can a bigger pool make an app slower?

Each database connection competes for CPU, memory, and locks. Past the point where the server is saturated, extra connections only add context switching and lock waits. Throughput can drop while latency rises. A smaller pool often gives more work per second, because queries wait in the app's queue instead of fighting in the database.

## 53: How do you size the pool when you run many app instances?

Multiply the per-instance `max` by the number of instances and check the total against the database limit. For example, 20 instances with `max: 10` open up to 200 connections. Scale-outs and autoscaling change this total, so the limit has to hold at the maximum instance count, not the average.

## 54: How do you choose max_connections on a PostgreSQL server?

Start from the sum of all pool maxima from every app, job runner, and admin tool, then add a margin for migrations and monitoring. Keep the value modest, because each backend uses memory. If you need thousands of client connections, put a pooler such as PgBouncer in front instead of raising `max_connections`.

## 55: How do you enable SSL in a pg.Pool?

Pass an `ssl` option. For a managed database that requires TLS, set `ssl: { rejectUnauthorized: true }` and provide the CA certificate. Turning verification off is only a short-term test setting, because it allows man-in-the-middle attacks.

```js
import fs from "node:fs";
import pg from "pg";

const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  ssl: {
    rejectUnauthorized: true,
    ca: fs.readFileSync("./certs/server-ca.pem", "utf8"),
  },
});
```

## 56: Why set application_name in the connection?

`application_name` shows up in `pg_stat_activity` and in logs. It lets you tell which service, job, or instance holds each connection. Pass it in the pool config so every connection is labeled.

```js
const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  application_name: "orders-api",
});
```

## 57: What do statement_timeout and idle_in_transaction_session_timeout do?

`statement_timeout` cancels any statement that runs longer than the set time. `idle_in_transaction_session_timeout` ends sessions that sit inside an open transaction without doing work. Both stop a stuck query or a forgotten transaction from holding a pool connection forever.

## 58: How do you set a query timeout in pg?

Pass `query_timeout` to the pool, or set `statement_timeout` for each connection. `query_timeout` makes the client reject after the time passes, but the query may still run on the server. A server-side `statement_timeout` actually cancels the work, so it is usually the better guard.

```js
const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  statement_timeout: 5_000,
  query_timeout: 6_000,
});
```

## 59: What is the difference between pool wait timeout and query timeout?

A pool wait timeout limits how long a request waits for a free connection. A query timeout limits how long a running query can take. A slow query can hold a connection for a long time, so the wait timeout will fire for other requests. You need both settings.

## 60: How do you handle pool exhaustion in an Express route?

Set a `connectionTimeoutMillis` so waiting fails fast, then return a clear error such as 503. Log the pool counters. Do not let every route wait forever, because that makes the whole app stall.

```js
app.get("/users/:id", async (req, res, next) => {
  try {
    const { rows } = await pool.query(
      "SELECT id, email FROM users WHERE id = $1",
      [req.params.id],
    );
    res.json(rows[0] ?? null);
  } catch (err) {
    if (err.message.includes("timeout exceeded when trying to connect")) {
      return res.status(503).json({ error: "Database busy, try again" });
    }
    next(err);
  }
});
```

## 61: How do you write a transaction helper for pg?

Wrap the connect, begin, commit, rollback, and release steps in one function. Callers pass a callback that gets the client. This removes the chance of forgetting a rollback or a release.

```js
export async function withTransaction(pool, work) {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    const result = await work(client);
    await client.query("COMMIT");
    return result;
  } catch (err) {
    await client.query("ROLLBACK").catch(() => {});
    throw err;
  } finally {
    client.release();
  }
}
```

## 62: Why pass the error to release() in pg?

`client.release(err)` tells the pool that the client is broken. The pool then destroys it instead of reusing it. Pass `true` or an error object when a query failed because of a connection problem, so a bad connection does not go back into the pool.

```js
const client = await pool.connect();
let failed = false;
try {
  await client.query("SELECT 1");
} catch (err) {
  failed = true;
  throw err;
} finally {
  client.release(failed ? new Error("query failed") : undefined);
}
```

## 63: Which errors mean a pooled connection is dead?

Look for connection-level errors such as `ECONNRESET`, `EPIPE`, `ETIMEDOUT`, and PostgreSQL SQLSTATE codes in class 08 (connection exception), plus `57P01` (admin shutdown) and `57P02` (crash shutdown). These mean the connection should be discarded, and the operation may be safe to retry once if it is idempotent.

## 64: Should you retry a query after a connection error?

Only retry when the query is safe to run twice, such as a read or an idempotent write. Retrying a non-idempotent insert can create duplicate rows. Limit the retries, add a short backoff, and make sure the pool has dropped the broken client first.

## 65: What does keepAlive do in pg?

`keepAlive: true` turns on TCP keep-alive probes on the socket. It helps detect dead peers and keeps idle connections open through devices that drop quiet sockets. `keepAliveInitialDelayMillis` sets the delay before the first probe.

## 66: What are the idle timeout settings in mysql2?

mysql2 pools support `maxIdle`, which caps how many idle connections stay open, and `idleTimeout`, which closes connections that have been idle for that many milliseconds. Set `idleTimeout` below the server's `wait_timeout` so the pool closes the connection before MySQL does.

## 67: What is enableKeepAlive in mysql2?

It turns on TCP keep-alive on the socket, with `keepAliveInitialDelay` as the first delay. It helps stop firewalls and load balancers from dropping quiet MySQL connections. Use it with an idle timeout that is shorter than the network's idle limit.

## 68: How does Prisma's connection pool work?

Each `PrismaClient` instance has its own pool. Queries borrow connections from that pool, and the pool size is set by `connection_limit`. In Prisma 6, the default is the number of physical CPUs times 2, plus 1. Each new `PrismaClient` adds another pool, so creating clients inside a request handler can exhaust the database.

## 69: How do you avoid creating many PrismaClient instances?

Create a single `PrismaClient` at module scope and export it. In development with hot reload, store the instance on `globalThis` so each reload does not create a new pool.

```js
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis;
export const prisma = globalForPrisma.prisma ?? new PrismaClient();
if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma;
```

## 70: What is error P2024 in Prisma?

P2024 means the query waited longer than `pool_timeout` for a connection. The message says it timed out fetching a new connection from the pool. Causes include a pool that is too small, long transactions, or slow queries holding connections. Fix the cause first, and raise the limit only if the database has room.

## 71: How do you use Prisma with PgBouncer?

For PgBouncer in transaction mode, Prisma's prepared statements cause problems on older setups. Prisma documents a `pgbouncer=true` URL parameter that turns off prepared statements in its engine. Prisma also recommends a `directUrl` for migrations, since migrations need a direct connection, not a transaction-mode pooler. Check the current Prisma docs for your version.

```prisma
datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL")
  directUrl = env("DIRECT_URL")
}
```

## 72: What does maxConnecting do in the MongoDB driver?

`maxConnecting` limits how many new connections the pool can open at once. It stops a burst of requests from creating a flood of connections during a spike or a failover. Changing it is rarely needed, but it shows how the driver throttles connection setup.

## 73: What is waitQueueTimeoutMS in the MongoDB driver?

It is how long an operation waits for a free connection from the pool before it fails. Set it so requests fail fast during overload, instead of waiting until the client gives up. Check the current driver docs for the default in your version.

## 74: How does Mongoose handle connection pools?

Mongoose uses the MongoDB driver underneath, so the pool options apply. Pass `maxPoolSize` in the connect options. Mongoose opens one connection and pool for the default connection, and each extra `createConnection` call adds another pool.

```js
import mongoose from "mongoose";

await mongoose.connect(process.env.MONGODB_URI, {
  maxPoolSize: 20,
});
```

## 75: Why should one process share one database pool?

Each pool holds its own set of connections. If every module creates its own pool, the process can open many times the intended number of connections. A single shared module that exports the pool keeps the total predictable.

## 76: How do you shut down a pool cleanly?

Stop accepting new HTTP requests, wait for in-flight work to finish, call `pool.end()`, and then exit. Handle `SIGTERM` for this, because containers send it on deploys. Without this step, the process can exit with connections still checked out, which leaves the database with orphaned sessions until they time out.

```js
process.on("SIGTERM", async () => {
  server.close();
  await pool.end();
  process.exit(0);
});
```

## 77: How do pools behave when you run cluster mode or PM2?

Each worker process has its own pool, so the total connections are the per-worker `max` times the worker count. A node with 8 workers and `max: 10` opens up to 80 connections. Size the per-worker value with that multiplier in mind.

## 78: Why does session state break under PgBouncer transaction mode?

Session state such as `SET` parameters, `SET ROLE`, temporary tables, and session-level advisory locks belong to one server connection. In transaction mode, the next transaction can run on a different connection that does not have that state. Use `SET LOCAL` inside a transaction, or move these features to session mode.

## 79: Do advisory locks work with transaction pooling?

Session-level advisory locks do not work reliably, because the lock belongs to a server connection that may change between transactions. Transaction-level advisory locks (`pg_advisory_xact_lock`) are released at commit or rollback, so they fit transaction pooling.

## 80: Does LISTEN and NOTIFY work with transaction pooling?

No. `LISTEN` attaches a listener to a specific server connection, and that connection can be given to another client after the transaction ends. Use a dedicated direct connection or session-mode pool for listeners.

## 81: What is idle in transaction, and why is it a problem?

A session is idle in transaction when it has an open transaction but is not running a query. It holds locks and blocks vacuum from cleaning old rows. In a pool, it also keeps one connection busy with no work. Find these in `pg_stat_activity` where `state = 'idle in transaction'`.

## 82: How do you see pool connections in PostgreSQL?

Query `pg_stat_activity` to see each backend, its `application_name`, client address, state, and the query it last ran. Group by `application_name` and `state` to find which service holds the most idle or long-running sessions.

```sql
SELECT application_name, state, count(*)
FROM pg_stat_activity
WHERE datname = current_database()
GROUP BY application_name, state
ORDER BY count(*) DESC;
```

## 83: Which pool metrics should you alert on?

Alert on the time requests spend waiting for a connection, the number of waiting requests, the share of the pool in use, and timeout errors. A rising wait time shows up before users see errors. Query time alone does not show pool pressure.

## 84: How do you load test a pool?

Run a load tool such as k6 or autocannon at increasing request rates, and record p50, p95, and p99 for the request and for the pool wait. Find the point where wait time grows fast, and set `max` a bit below it. Repeat the test after schema or query changes.

## 85: How do you handle pool size during a blue-green deploy?

Both the old and new versions run at once, so the connection total doubles for a while. Lower each version's `max` for the overlap, or drain the old version before the new one takes full traffic. Check the database limit with both sets running.

## 86: What is a per-role connection limit in PostgreSQL?

`ALTER ROLE app_user CONNECTION LIMIT 50;` caps how many sessions one role can open at once. It stops one service from using all the server's connections. It is a guard rail that works alongside `max` in your pool.

## 87: Should read replicas have their own pool?

Yes. Each database host needs its own pool, with its own `max` and timeouts. A read pool that points to a replica keeps read traffic away from the primary. Keep the limits per host, not one number for all of them.

## 88: How do you configure a pool in Knex?

Knex passes pool options to the underlying driver. The `pool` object sets `min`, `max`, and timeout values. Knex's defaults can differ between versions, so set the values you want.

```js
import knex from "knex";

const db = knex({
  client: "pg",
  connection: process.env.DATABASE_URL,
  pool: { min: 2, max: 10, acquireTimeoutMillis: 5_000 },
});
```

## 89: How do you configure a pool in Sequelize?

Use the `pool` option with `max`, `min`, `idle`, and `acquire`. `acquire` is the longest time to wait for a connection, and `idle` is the time before an unused connection is released. Both are in milliseconds.

```js
import { Sequelize } from "sequelize";

const sequelize = new Sequelize(process.env.DATABASE_URL, {
  dialect: "postgres",
  pool: { max: 10, min: 0, idle: 10_000, acquire: 30_000 },
});
```

## 90: How do you set pool limits in TypeORM for PostgreSQL?

Pass `extra` options through to `pg`, since TypeORM hands the pool settings to the driver. Set `max` and `idleTimeoutMillis` there. Check the TypeORM docs for your version, because the option names pass straight to the driver.

```js
import { DataSource } from "typeorm";

const dataSource = new DataSource({
  type: "postgres",
  url: process.env.DATABASE_URL,
  extra: { max: 10, idleTimeoutMillis: 30_000 },
});
```

## 91: How do you pool connections for Redis in Node.js?

Use one `ioredis` or `node-redis` client per process for normal commands. For blocking commands, or for pub/sub subscribers, create a second connection. Libraries like `generic-pool` can manage a set of Redis connections when you need one per worker task.

## 92: How do you enable HTTP keep-alive for outgoing requests in Node.js?

Use an agent with `keepAlive: true`, or rely on the global `fetch` in Node.js, which uses `undici` and keeps connections alive by default. Pass a custom dispatcher when you need limits.

```js
import https from "node:https";

const agent = new https.Agent({ keepAlive: true, maxSockets: 50 });

https.get("https://api.example.com/items", { agent }, (res) => {
  res.resume();
});
```

## 93: What is undici's Pool class?

`Pool` from `undici` keeps a fixed number of HTTP connections to one origin. The `connections` option sets that number, and requests queue when all connections are busy. Use it when you need strict control over outbound connections to one service.

```js
import { Pool } from "undici";

const api = new Pool("https://api.example.com", { connections: 20 });
const { statusCode, body } = await api.request({
  path: "/items",
  method: "GET",
});
const data = await body.json();
```

## 94: What timeouts should an HTTP server set for keep-alive?

The server's keep-alive timeout should be longer than the client's pool idle timeout. If the server closes a socket that the client still thinks is open, the next request fails with a reset. Node.js sets `server.keepAliveTimeout`, and load balancers have their own idle limits, so check all of them.

## 95: Why do pools break after a database failover?

The pool keeps connections that point to the old primary. Those sockets may be dead, or they may still reach a host that is no longer the writer. DNS can also be cached by the app. Validate connections on checkout, discard them on error, and refresh DNS-based endpoints when needed.

## 96: What does TLS cost in a pool?

A new TLS handshake adds one or more round trips and some CPU work on both sides. A pool that reuses connections pays this cost once per connection instead of once per query. Keep the pool warm and avoid short-lived connections in hot paths.

## 97: How do you test code that uses a pool?

Create a test pool, run the tests, and call `pool.end()` in `afterAll`. Open handles left behind keep the test runner from exiting. For isolation, run each test file in a schema or transaction that rolls back.

```js
import { afterAll, test } from "vitest";
import { pool } from "../src/db.js";

afterAll(async () => {
  await pool.end();
});

test("reads a user", async () => {
  const { rows } = await pool.query("SELECT 1 AS ok");
  expect(rows[0].ok).toBe(1);
});
```

## 98: How should a serverless function hold a pool?

Create the pool at module scope, outside the handler. Warm invocations reuse the same module, so they reuse the pool. Set `max` to 1 or 2 per instance, because each concurrent instance gets its own pool. Close nothing per request.

## 99: What is a connection storm in serverless, and how do you limit it?

Each concurrent function instance opens its own connections. A traffic spike can start hundreds of instances, so the database sees hundreds of new connections at once. Limit concurrency with reserved concurrency, keep the per-instance pool small, and put a pooler such as RDS Proxy or PgBouncer in front.

## 100: How do you set the maximum concurrency for a serverless function that uses a database?

Divide the database's connection budget by the per-instance pool size. If the database allows 90 connections for the app and each instance uses 2, set reserved concurrency to 45 or lower. Leave room for admin and migration connections, and check the number after each change.

# Advanced Questions (101-150)

## 101: How does PgBouncer assign server connections in transaction mode?

When a client starts a transaction, PgBouncer takes an idle server connection from the pool for that database and user. It keeps the connection until the transaction ends, then returns it to the pool for any other client. A client that sends no transaction does not hold a server connection, so many idle clients cost almost nothing.

## 102: What does max_client_conn and default_pool_size mean in PgBouncer?

`max_client_conn` is the number of client connections PgBouncer accepts. `default_pool_size` is the number of server connections it opens for each database and user pair. A setup with 2000 clients and `default_pool_size = 20` runs 2000 clients on 20 real backends.

## 103: What is reserve_pool_size in PgBouncer?

`reserve_pool_size` adds extra server connections that PgBouncer can open when a client has waited longer than `reserve_pool_timeout`. It helps with short spikes. It is not a substitute for enough capacity, because extra connections still load the database.

## 104: Which PgBouncer settings control the pool for each database?

The `[databases]` section maps database names to host and port, and you can set `pool_size`, `pool_mode`, and `max_db_connections` per database. `max_db_connections` is a hard cap on server connections for that database, so it protects the server from overload.

## 105: What is the PgBouncer prepared statement problem?

Before PgBouncer 1.21, a client could not use protocol-level named prepared statements in transaction mode. A statement prepared on one server connection did not exist on the next one, so the client got an error such as `prepared statement "..." does not exist` (SQLSTATE 26000). Drivers that cache prepared statements hit this error often.

## 106: What did PgBouncer 1.21 change for prepared statements?

PgBouncer 1.21 added support for protocol-level named prepared statements in transaction and statement modes. It tracks the statements a client prepares and re-prepares them on the server connection it is given, when needed. The feature is turned on by setting `max_prepared_statements` to a value above 0.

## 107: What limits remain for prepared statements in PgBouncer?

Support is for protocol-level prepared statements, the kind that drivers send with the extended query protocol. Statements prepared with SQL `PREPARE` and run with `EXECUTE` are not tracked the same way. Also, check the PgBouncer changelog for the version you run, because later releases added handling for `DEALLOCATE` and `DISCARD ALL`.

## 108: How do you set up PgBouncer for prepared statements in Node.js?

Set `max_prepared_statements` in `pgbouncer.ini`, use a PgBouncer version that supports it, and keep the driver's named-statement cache within the server limit. Then run a test that uses the same named query many times across transactions, to confirm that no `does not exist` errors appear.

```ini
[pgbouncer]
pool_mode = transaction
max_client_conn = 2000
default_pool_size = 20
max_prepared_statements = 100
```

## 109: What is the trade-off with the node-postgres named query cache?

Each named query creates a statement on each server connection it touches. If the app uses thousands of distinct names, every server connection holds thousands of statements, which uses memory and can exceed the cache limit in PgBouncer. Use a fixed set of names, and avoid generating a new name per request.

## 110: How do you handle a prepared statement error in a driver?

Options include turning off prepared statements in the driver, using unnamed queries, using a PgBouncer version and setting that supports the protocol messages you send, or sending the traffic to a session-mode pool. Pick the option that matches your driver, your PgBouncer version and your query pattern, and test it under load.

## 111: What does PgBouncer's pause and resume do?

`PAUSE` tells PgBouncer to stop handing out server connections for a database, and it waits for active transactions to finish. `RESUME` restarts the flow. Together with a restart of the database or PgBouncer, this gives a short maintenance window without dropping client sessions that are idle.

## 112: How do you monitor PgBouncer?

Connect to the special `pgbouncer` database and run `SHOW POOLS`, `SHOW STATS`, `SHOW CLIENTS` and `SHOW SERVERS`. Watch `cl_waiting` in `SHOW POOLS`, which counts clients waiting for a server connection. A steady non-zero value means the pool is too small for the load.

```sql
-- connect with psql to the pgbouncer database, port 6432
SHOW POOLS;
SHOW STATS;
```

## 113: How does PgBouncer authenticate clients?

PgBouncer can check passwords against a `userlist.txt` file, or run an `auth_query` against the database to fetch the stored password secret. The file or query must hold secrets that match how the server stores passwords, such as SCRAM-SHA-256 secrets on a modern server. Keep the password file readable only by the PgBouncer process. Check the PgBouncer docs for the auth types your version supports.

## 114: Is TLS needed between the app and PgBouncer?

Yes, if traffic crosses a network you do not fully control. PgBouncer supports TLS on the client side and on the server side, and you set them separately. Encrypting only the PgBouncer-to-database link leaves credentials and queries exposed between the app and the pooler.

## 115: Why can one PgBouncer be a single point of failure?

All clients go through it, so if it stops, the app loses the database. Run more than one instance behind a load balancer, or use a managed pooler that handles failover. A single instance also limits how many connections your app can open in total.

## 116: How does Supavisor differ from PgBouncer?

Supavisor is designed to run many pools for many tenants, such as many projects on one shared cluster, and it scales out across nodes. It is written in Elixir. PgBouncer is a single-process C program, easy to run and widely used. Both offer transaction pooling, but support for prepared statements and other session features differs, so check each product's current docs before you choose one.

## 117: What is the trade-off between a built-in pooler and an app-side pool?

An app-side pool such as `pg.Pool` is simple, has no extra hop, and gives the app direct control over timeouts. It limits connections per instance, not in total. A server-side pooler caps the total across all instances and handles bursts from many clients, but it adds a hop and changes what session features work.

## 118: How does RDS Proxy pin a connection?

RDS Proxy normally shares database connections between clients. It pins a client to one connection when the session does something that depends on session state, such as `SET` statements or certain prepared statement uses. Pinned sessions reduce the sharing benefit, so watch the pinning metric and keep session state use low.

## 119: What are the main RDS Proxy settings?

The proxy has a maximum number of connections as a percentage of the database's `max_connections`, a borrow timeout for how long a client waits for a connection, and an idle client timeout (the default is 30 minutes). It also supports IAM authentication and secrets in AWS Secrets Manager. Check the current AWS docs for defaults.

## 120: Why does RDS Proxy help Lambda functions?

Lambda creates new execution environments during scale-out, and each one would open its own connection. RDS Proxy keeps a pool of database connections and multiplexes client connections onto them. It also keeps the database safer during a storm, because the proxy limits how many real connections are open.

## 121: What happens when RDS Proxy runs out of connections?

Requests wait for a connection until the borrow timeout is reached, then fail. The database itself is fine, but the app sees timeouts. Set the proxy's maximum percentage based on the database size, and size the borrow timeout based on the query time you expect.

## 122: How does Neon's connection pooling work?

Neon provides a pooler on a separate hostname that adds `-pooler` to the endpoint name. That pooler runs PgBouncer in transaction mode. Use the pooled host for serverless apps, and the direct host for migrations and features that need session state.

## 123: What is Cloudflare Hyperdrive?

Hyperdrive is a service that sits between Cloudflare Workers and a PostgreSQL or MySQL database. It keeps a pool of database connections close to the Workers, so each Worker request does not open a new TCP and TLS connection. It can also cache some query results. Check the Hyperdrive docs for the supported drivers and features.

## 124: Why do serverless HTTP database drivers exist?

A Worker or edge function may not hold a TCP connection across requests. Serverless HTTP drivers, such as the Neon serverless driver, send each query over HTTP or WebSocket, so no long-lived pool is needed inside the function. The cost is a higher per-query overhead, and transactions need the right API.

## 125: What is Prisma Accelerate?

Prisma Accelerate is a managed service that pools connections and caches query results. The Prisma Client talks to an HTTP endpoint, and Accelerate holds the database connections. It is useful in serverless and edge runtimes, where each function instance would otherwise open its own pool.

## 126: How does a thundering herd form after a restart?

After a restart, every instance tries to fill its pool at the same time. The database sees a spike of new connections, and some connection attempts time out and retry. Add jitter to the retries, stagger the rollout, or set `minPoolSize` and warm-up so the pool fills gradually.

## 127: What is backpressure in a connection pool?

Backpressure means the pool pushes back on callers when it is full, instead of letting work pile up. A bounded queue, short wait timeouts, and a fast 503 response to clients all count. Without backpressure, the app keeps accepting requests and memory grows until the process fails.

## 128: When should you fail fast instead of waiting in the pool queue?

Fail fast when a wait would exceed the client's own timeout, because the work will be wasted. Also fail fast on low-priority background work during an incident. Waiting makes sense for short bursts. Long waits hide overload and make recovery slower.

## 129: How does a circuit breaker help a connection pool?

A circuit breaker stops calls to the database after a run of failures, and lets a few test calls through after a delay. This gives the database room to recover and avoids filling the pool with calls that will fail. Use it around pool calls with clear fallbacks, such as cached data or a read-only response.

## 130: How do you size a pool from measured wait time?

Record the time each request spends waiting for a connection, and the time it spends with a connection checked out. If the wait time is near zero at your peak load, the pool is large enough. If the wait time grows while database CPU is low, the pool is too small. If CPU is high, add capacity to the database or reduce the query work.

## 131: What is the risk of a pool that is too big in a multi-tenant system?

One tenant with a heavy workload can use every connection and starve the others. Use per-tenant limits, separate pools for large tenants, or a pooler that enforces fair share. Track the connections per tenant so one account cannot take down the whole service.

## 132: Why do stuck queries hide problems in pool metrics?

A slow query holds a connection, so other requests wait for the pool. The pool wait metric rises, and it can look like the pool is too small. The real cause is the slow query. Check the query time and `pg_stat_activity` for long-running statements before raising the pool size.

## 133: Why should you set a TCP keep-alive below the idle timeout of a firewall?

NAT gateways and firewalls drop idle TCP flows after a set time, often without telling either side. The pool then holds a dead socket and the next query fails after a long wait. TCP keep-alive sends small probes that keep the flow active, and it lets the pool detect dead sockets sooner.

## 134: How do you detect a dead connection in a pool?

Use a query-based health check on checkout, or a periodic check, and handle `error` events on idle clients. Set `connectionTimeoutMillis` so a dead connect fails fast. Dropping the bad client with `release(err)` ensures the pool does not hand it out again.

## 135: What does maxUses or a maximum connection age do?

Some pools let you retire a connection after a number of uses or a maximum age. This spreads load across instances after a failover, and it recycles connections that accumulate state or memory. Use it when connections should move to a new endpoint or a new server.

## 136: Why is each PostgreSQL connection expensive on the server?

PostgreSQL starts one backend process per connection. Each process uses memory for its own state, and some work memory is allocated per operation. More backends mean more context switching and more memory pressure. This is why poolers and a modest `max_connections` matter.

## 137: What is superuser_reserved_connections?

It sets how many of the `max_connections` slots are reserved for superusers. The default is 3. This lets a DBA log in and fix a problem even when the app has used all the regular slots. Keep it in mind when you calculate the number of connections your app can use.

## 138: How does MySQL idle timeout affect pools?

MySQL closes a connection that has been idle longer than `wait_timeout`, or `interactive_timeout` for interactive clients. The server then sends a close, and a pool that does not notice will hand out a dead connection. Set the pool's idle timeout below `wait_timeout`, and enable TCP keep-alive.

## 139: What MongoDB driver monitoring events exist for pools?

The driver publishes connection pool monitoring (CMAP) events, such as pool created, connection created, checked out, checked in, and checkout failed. You subscribe to them to graph pool size, wait time and failures. This shows whether the pool is the bottleneck or the server is slow.

## 140: How does the MongoDB driver handle replica set failover?

The driver marks a server as unavailable when it cannot reach it, and it closes the connections to that server. Once a new primary is elected, the driver reconnects to it. Operations in flight can fail with retryable errors. Enable `retryWrites` and `retryReads` (the defaults in recent driver versions) to retry some of them safely.

## 141: Why is maxConnecting relevant during failover?

When a primary goes down, many operations need new connections at once to the new primary. `maxConnecting` limits how many connections the pool opens at the same time, which stops the new primary from getting a connection flood.

## 142: How does a Redis connection limit work?

The Redis server has a `maxclients` setting, and it rejects new connections above it. Each client also has output buffer limits, which can disconnect clients that read slowly. Many app instances with their own clients can reach `maxclients`, so count clients across the fleet.

## 143: Why should blocking Redis commands use their own connection?

A blocking command such as `BLPOP` or `XREAD BLOCK` holds the connection until data arrives or the timeout ends. Other commands on the same connection wait behind it. Use a separate connection for blocking reads, and keep the shared connection for normal commands.

## 144: How do you keep a Redis client from reconnecting in a loop?

Set a reconnect strategy with backoff and a maximum delay, and handle the `error` event. Without this, a network problem causes a tight loop of connection attempts, which loads the server and fills logs. `ioredis` and `node-redis` both let you set retry and backoff functions.

## 145: What metrics should a pool dashboard include?

Include the active and idle counts, the waiting count, the wait time percentiles, the connection creation rate, the timeout and error counts, and the query time for each route. OpenTelemetry defines database client metrics for connection usage and pending requests, which many libraries can export.

## 146: How do you set an SLO for pool wait time?

Set a target for the wait time at the 99th percentile, such as under 10 ms at peak load, and alert when it stays above that for several minutes. Tie the alert to user-facing error rates, so the team sees the impact. Pool wait is an internal metric, so it should trigger action, not just a graph.

## 147: How do you find a connection leak in production?

Track the time each connection is checked out, log the stack trace of the code that borrowed it when it stays out too long, and watch the pool's active count trend up over time. In `pg`, you can wrap `pool.connect` to record the caller. Fix the code path that skips the release, then confirm the active count returns to baseline.

## 148: How do you walk through an incident where the pool is exhausted?

First check `pg_stat_activity` for long-running queries and sessions that are idle in transaction. Then check whether a deploy or traffic change caused the spike. Stop the source, such as a bad job or a slow query, and kill the blocking sessions if needed. After recovery, add a timeout, a metric, and a test that would have caught the problem.

## 149: How do you plan a move from direct connections to PgBouncer in transaction mode?

Audit the code for session state, `LISTEN`, advisory locks, `SET` statements and prepared statements. Run the app against PgBouncer in a staging environment with the same driver settings. Roll out to a small share of traffic, watch errors and wait time, then move the rest. Keep a direct connection path for migrations.

## 150: How do you choose between an app-side pool, a server-side pooler and a managed proxy?

Start with an app-side pool sized for each instance, since it is simple and always needed. Add a server-side pooler such as PgBouncer when the total number of app instances or serverless functions would exceed the database limit. Choose a managed proxy such as RDS Proxy or a provider pooler when you want the pool run for you, and check the features you need, such as session state, prepared statements and transaction support, before you commit.
