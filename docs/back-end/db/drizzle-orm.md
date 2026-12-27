# Drizzle ORM Interview Questions and Answers

_Last updated: December 9, 2026_

150 Drizzle ORM interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced.

The answers target drizzle-orm 0.45 (the latest stable release on npm) and drizzle-kit 0.31. The 1.0 release candidate (1.0.0-rc.6) is mentioned where it changes something. Code examples use JavaScript (ES modules) with PostgreSQL unless a question says otherwise.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Drizzle ORM?](#1-what-is-drizzle-orm)
- [2: What makes Drizzle a SQL-like ORM?](#2-what-makes-drizzle-a-sql-like-orm)
- [3: Which databases does Drizzle support?](#3-which-databases-does-drizzle-support)
- [4: How do you install Drizzle ORM and drizzle-kit?](#4-how-do-you-install-drizzle-orm-and-drizzle-kit)
- [5: What is the difference between drizzle-orm and drizzle-kit?](#5-what-is-the-difference-between-drizzle-orm-and-drizzle-kit)
- [6: How do you connect to a PostgreSQL database with Drizzle?](#6-how-do-you-connect-to-a-postgresql-database-with-drizzle)
- [7: What is a Drizzle schema?](#7-what-is-a-drizzle-schema)
- [8: How do you define a table in PostgreSQL with Drizzle?](#8-how-do-you-define-a-table-in-postgresql-with-drizzle)
- [9: Which column types does pg-core provide?](#9-which-column-types-does-pg-core-provide)
- [10: What does primaryKey() do on a column?](#10-what-does-primarykey-do-on-a-column)
- [11: How do you create an auto-increment id column?](#11-how-do-you-create-an-auto-increment-id-column)
- [12: What does notNull() do?](#12-what-does-notnull-do)
- [13: How do you set a default value on a column?](#13-how-do-you-set-a-default-value-on-a-column)
- [14: What is the difference between default() and $defaultFn()?](#14-what-is-the-difference-between-default-and-defaultfn)
- [15: How do you add a unique constraint to a column?](#15-how-do-you-add-a-unique-constraint-to-a-column)
- [16: How do you create a foreign key in Drizzle?](#16-how-do-you-create-a-foreign-key-in-drizzle)
- [17: What does $onUpdate() do?](#17-what-does-onupdate-do)
- [18: How do you select all rows from a table?](#18-how-do-you-select-all-rows-from-a-table)
- [19: How do you select only some columns?](#19-how-do-you-select-only-some-columns)
- [20: How do you filter rows with where()?](#20-how-do-you-filter-rows-with-where)
- [21: Which comparison helpers does drizzle-orm export?](#21-which-comparison-helpers-does-drizzle-orm-export)
- [22: How do you insert one row?](#22-how-do-you-insert-one-row)
- [23: How do you insert many rows at once?](#23-how-do-you-insert-many-rows-at-once)
- [24: How do you get inserted rows back with returning()?](#24-how-do-you-get-inserted-rows-back-with-returning)
- [25: How do you update rows?](#25-how-do-you-update-rows)
- [26: How do you delete rows?](#26-how-do-you-delete-rows)
- [27: What does the sql template tag do?](#27-what-does-the-sql-template-tag-do)
- [28: How do you sort results and paginate with limit and offset?](#28-how-do-you-sort-results-and-paginate-with-limit-and-offset)
- [29: How do you count rows?](#29-how-do-you-count-rows)
- [30: What shape do results have when you join tables?](#30-what-shape-do-results-have-when-you-join-tables)
- [31: How do you do a left join?](#31-how-do-you-do-a-left-join)
- [32: What is the drizzle.config file used for?](#32-what-is-the-drizzleconfig-file-used-for)
- [33: What do drizzle-kit generate and migrate do?](#33-what-do-drizzle-kit-generate-and-migrate-do)
- [34: What does drizzle-kit push do?](#34-what-does-drizzle-kit-push-do)
- [35: What does drizzle-kit studio do?](#35-what-does-drizzle-kit-studio-do)
- [36: What are $inferSelect and $inferInsert?](#36-what-are-inferselect-and-inferinsert)
- [37: How do you check for NULL values?](#37-how-do-you-check-for-null-values)
- [38: How do you add an index to a table?](#38-how-do-you-add-an-index-to-a-table)
- [39: What is a view in Drizzle?](#39-what-is-a-view-in-drizzle)
- [40: How do you define a table in MySQL?](#40-how-do-you-define-a-table-in-mysql)
- [41: How do you define a table in SQLite?](#41-how-do-you-define-a-table-in-sqlite)
- [42: How do you store timestamps as JavaScript Date objects?](#42-how-do-you-store-timestamps-as-javascript-date-objects)
- [43: What is a pgEnum?](#43-what-is-a-pgenum)
- [44: How do you run raw SQL with db.execute()?](#44-how-do-you-run-raw-sql-with-dbexecute)
- [45: What is a transaction and how do you run one in Drizzle?](#45-what-is-a-transaction-and-how-do-you-run-one-in-drizzle)
- [46: What is the relational query API?](#46-what-is-the-relational-query-api)
- [47: How do you check whether a value is in a list?](#47-how-do-you-check-whether-a-value-is-in-a-list)
- [48: What is the difference between findMany and select()?](#48-what-is-the-difference-between-findmany-and-select)
- [49: What is the difference between like and ilike?](#49-what-is-the-difference-between-like-and-ilike)
- [50: Why does a MySQL insert not return the inserted rows?](#50-why-does-a-mysql-insert-not-return-the-inserted-rows)

### Moderate Questions (51-100)

- [51: How do you load related rows with the relational API?](#51-how-do-you-load-related-rows-with-the-relational-api)
- [52: How do you pick columns in a relational query?](#52-how-do-you-pick-columns-in-a-relational-query)
- [53: How do you filter related rows in a relational query?](#53-how-do-you-filter-related-rows-in-a-relational-query)
- [54: How do you define a one-to-many relation for the relational API?](#54-how-do-you-define-a-one-to-many-relation-for-the-relational-api)
- [55: How do you model a many-to-many relation?](#55-how-do-you-model-a-many-to-many-relation)
- [56: How do you do an upsert in PostgreSQL?](#56-how-do-you-do-an-upsert-in-postgresql)
- [57: How do you do an upsert in MySQL?](#57-how-do-you-do-an-upsert-in-mysql)
- [58: How do you roll back a transaction on purpose?](#58-how-do-you-roll-back-a-transaction-on-purpose)
- [59: Can you nest transactions in Drizzle?](#59-can-you-nest-transactions-in-drizzle)
- [60: What is db.batch() and when do you use it?](#60-what-is-dbbatch-and-when-do-you-use-it)
- [61: What does $dynamic() do?](#61-what-does-dynamic-do)
- [62: How do you use a prepared statement?](#62-how-do-you-use-a-prepared-statement)
- [63: How do you use snake_case column names in the database with camelCase in JavaScript?](#63-how-do-you-use-snake_case-column-names-in-the-database-with-camelcase-in-javascript)
- [64: How do you run migrations from code instead of the CLI?](#64-how-do-you-run-migrations-from-code-instead-of-the-cli)
- [65: What is inside the migrations output folder?](#65-what-is-inside-the-migrations-output-folder)
- [66: What does drizzle-kit check do?](#66-what-does-drizzle-kit-check-do)
- [67: What does drizzle-kit pull do?](#67-what-does-drizzle-kit-pull-do)
- [68: How do you use more than one PostgreSQL schema?](#68-how-do-you-use-more-than-one-postgresql-schema)
- [69: How do you create a generated column?](#69-how-do-you-create-a-generated-column)
- [70: How do you store and query JSON data?](#70-how-do-you-store-and-query-json-data)
- [71: How do you make an index or unique constraint on several columns?](#71-how-do-you-make-an-index-or-unique-constraint-on-several-columns)
- [72: How do you add a check constraint?](#72-how-do-you-add-a-check-constraint)
- [73: How do you set a cascade delete on a foreign key?](#73-how-do-you-set-a-cascade-delete-on-a-foreign-key)
- [74: How do you paginate with a cursor instead of offset?](#74-how-do-you-paginate-with-a-cursor-instead-of-offset)
- [75: How do you group rows and filter the groups?](#75-how-do-you-group-rows-and-filter-the-groups)
- [76: How do you use a subquery in Drizzle?](#76-how-do-you-use-a-subquery-in-drizzle)
- [77: How do you combine two queries with UNION?](#77-how-do-you-combine-two-queries-with-union)
- [78: How do you check that a related row exists?](#78-how-do-you-check-that-a-related-row-exists)
- [79: How do you filter a range of values?](#79-how-do-you-filter-a-range-of-values)
- [80: What does sql.raw() do, and why is it risky?](#80-what-does-sqlraw-do-and-why-is-it-risky)
- [81: Is Drizzle safe from SQL injection?](#81-is-drizzle-safe-from-sql-injection)
- [82: How do you validate input with Drizzle schemas?](#82-how-do-you-validate-input-with-drizzle-schemas)
- [83: How do you seed a database with test data?](#83-how-do-you-seed-a-database-with-test-data)
- [84: How do you write integration tests against a real database?](#84-how-do-you-write-integration-tests-against-a-real-database)
- [85: How should you share one Drizzle instance in a Node.js app?](#85-how-should-you-share-one-drizzle-instance-in-a-nodejs-app)
- [86: How do you use Drizzle with Neon?](#86-how-do-you-use-drizzle-with-neon)
- [87: How do you use Drizzle with Cloudflare D1?](#87-how-do-you-use-drizzle-with-cloudflare-d1)
- [88: How do you use Drizzle with Turso or libSQL?](#88-how-do-you-use-drizzle-with-turso-or-libsql)
- [89: How do you log the SQL that Drizzle runs?](#89-how-do-you-log-the-sql-that-drizzle-runs)
- [90: How do you use sum and avg?](#90-how-do-you-use-sum-and-avg)
- [91: How do you store money values?](#91-how-do-you-store-money-values)
- [92: How do you store timestamps with a timezone in PostgreSQL?](#92-how-do-you-store-timestamps-with-a-timezone-in-postgresql)
- [93: How do you read the changed rows after an update?](#93-how-do-you-read-the-changed-rows-after-an-update)
- [94: How do you return deleted rows?](#94-how-do-you-return-deleted-rows)
- [95: How do you organize database code in an Express app?](#95-how-do-you-organize-database-code-in-an-express-app)
- [96: When would you pick Drizzle over Prisma?](#96-when-would-you-pick-drizzle-over-prisma)
- [97: What does and() do with undefined conditions?](#97-what-does-and-do-with-undefined-conditions)
- [98: When should you use db.query instead of db.select()?](#98-when-should-you-use-dbquery-instead-of-dbselect)
- [99: Is it safe to run Drizzle Studio in production?](#99-is-it-safe-to-run-drizzle-studio-in-production)
- [100: How do you lay out a typical Drizzle project?](#100-how-do-you-lay-out-a-typical-drizzle-project)

### Advanced Questions (101-150)

- [101: How does Drizzle turn a query into SQL without an engine?](#101-how-does-drizzle-turn-a-query-into-sql-without-an-engine)
- [102: How does drizzle-kit decide what changed?](#102-how-does-drizzle-kit-decide-what-changed)
- [103: Why are the snapshot files important when merging git branches?](#103-why-are-the-snapshot-files-important-when-merging-git-branches)
- [104: How does Drizzle know which migrations were already applied?](#104-how-does-drizzle-know-which-migrations-were-already-applied)
- [105: How do you handle a migration conflict in a team?](#105-how-do-you-handle-a-migration-conflict-in-a-team)
- [106: How do you make a schema change with no downtime?](#106-how-do-you-make-a-schema-change-with-no-downtime)
- [107: How does the pool size affect performance?](#107-how-does-the-pool-size-affect-performance)
- [108: Why do serverless functions run out of database connections?](#108-why-do-serverless-functions-run-out-of-database-connections)
- [109: How do you send reads to a read replica?](#109-how-do-you-send-reads-to-a-read-replica)
- [110: What is the N+1 query problem with Drizzle?](#110-what-is-the-n1-query-problem-with-drizzle)
- [111: How does the relational API fetch nested data?](#111-how-does-the-relational-api-fetch-nested-data)
- [112: What is the cost of prepared statements?](#112-what-is-the-cost-of-prepared-statements)
- [113: How do you set a transaction isolation level?](#113-how-do-you-set-a-transaction-isolation-level)
- [114: How do you handle deadlocks and serialization errors?](#114-how-do-you-handle-deadlocks-and-serialization-errors)
- [115: How do you use optimistic locking with Drizzle?](#115-how-do-you-use-optimistic-locking-with-drizzle)
- [116: How do you do soft deletes?](#116-how-do-you-do-soft-deletes)
- [117: How do you design a multi-tenant schema?](#117-how-do-you-design-a-multi-tenant-schema)
- [118: How do you use Row Level Security with Drizzle?](#118-how-do-you-use-row-level-security-with-drizzle)
- [119: How do you query JSON fields and arrays efficiently?](#119-how-do-you-query-json-fields-and-arrays-efficiently)
- [120: How do you add full text search with Drizzle?](#120-how-do-you-add-full-text-search-with-drizzle)
- [121: How does Drizzle keep types in sync with the database?](#121-how-does-drizzle-keep-types-in-sync-with-the-database)
- [122: How do you insert a large amount of data quickly?](#122-how-do-you-insert-a-large-amount-of-data-quickly)
- [123: How do you debug a slow query?](#123-how-do-you-debug-a-slow-query)
- [124: Why do PostgreSQL timestamps and time zones confuse people?](#124-why-do-postgresql-timestamps-and-time-zones-confuse-people)
- [125: What is a custom column type?](#125-what-is-a-custom-column-type)
- [126: How do you roll back a migration in Drizzle?](#126-how-do-you-roll-back-a-migration-in-drizzle)
- [127: How do you run migrations in a CI/CD pipeline?](#127-how-do-you-run-migrations-in-a-cicd-pipeline)
- [128: What goes wrong when every app instance runs migrations on startup?](#128-what-goes-wrong-when-every-app-instance-runs-migrations-on-startup)
- [129: How do you add a custom SQL migration?](#129-how-do-you-add-a-custom-sql-migration)
- [130: How do you create an index on a large table without blocking writes?](#130-how-do-you-create-an-index-on-a-large-table-without-blocking-writes)
- [131: How do you change a column type on a table with many rows?](#131-how-do-you-change-a-column-type-on-a-table-with-many-rows)
- [132: What limits does Drizzle have on edge runtimes?](#132-what-limits-does-drizzle-have-on-edge-runtimes)
- [133: Can you use LISTEN and NOTIFY with Drizzle?](#133-can-you-use-listen-and-notify-with-drizzle)
- [134: How do you paginate on two columns, such as created_at and id?](#134-how-do-you-paginate-on-two-columns-such-as-created_at-and-id)
- [135: How do you limit the page size for public endpoints?](#135-how-do-you-limit-the-page-size-for-public-endpoints)
- [136: How do you choose between serial, identity and UUID primary keys?](#136-how-do-you-choose-between-serial-identity-and-uuid-primary-keys)
- [137: How do you model a polymorphic relation, such as comments on many types?](#137-how-do-you-model-a-polymorphic-relation-such-as-comments-on-many-types)
- [138: How do you keep an audit log of changes?](#138-how-do-you-keep-an-audit-log-of-changes)
- [139: What should you check before you move to Drizzle v1?](#139-what-should-you-check-before-you-move-to-drizzle-v1)
- [140: A deploy locked a big table for minutes. What do you do?](#140-a-deploy-locked-a-big-table-for-minutes-what-do-you-do)
- [141: How do you list millions of rows quickly?](#141-how-do-you-list-millions-of-rows-quickly)
- [142: How do you handle database credentials safely?](#142-how-do-you-handle-database-credentials-safely)
- [143: Is a repository layer on top of Drizzle worth it?](#143-is-a-repository-layer-on-top-of-drizzle-worth-it)
- [144: Why should you not call external APIs inside a transaction?](#144-why-should-you-not-call-external-apis-inside-a-transaction)
- [145: How do you make writes idempotent?](#145-how-do-you-make-writes-idempotent)
- [146: How do you run a bulk update with different values per row?](#146-how-do-you-run-a-bulk-update-with-different-values-per-row)
- [147: How do you change a PostgreSQL enum after it is created?](#147-how-do-you-change-a-postgresql-enum-after-it-is-created)
- [148: Why do bigint columns come back as strings or BigInt values?](#148-why-do-bigint-columns-come-back-as-strings-or-bigint-values)
- [149: How do you test migrations before they reach production?](#149-how-do-you-test-migrations-before-they-reach-production)
- [150: When should you not use Drizzle?](#150-when-should-you-not-use-drizzle)

---

# Easy Questions (1-50)

## 1: What is Drizzle ORM?

Drizzle ORM is a TypeScript and JavaScript ORM for SQL databases. You describe your tables in code, and Drizzle gives you a query builder that looks close to SQL. It does not use a separate query engine, so the SQL is built in JavaScript and sent to the database driver you picked.

## 2: What makes Drizzle a SQL-like ORM?

Drizzle keeps the SQL idea in its API. You write `select`, `from`, `where` and `join` calls, and each one maps to a SQL clause. You can still see exactly what SQL will run by calling `toSQL()` on a query. This makes it easy to predict the output of a query.

## 3: Which databases does Drizzle support?

Drizzle supports PostgreSQL, MySQL, SQLite and SingleStore. It also has drivers for many hosted services, such as Neon, Supabase, PlanetScale, Turso (libSQL), Cloudflare D1 and AWS Aurora Data API. The driver you import decides which dialect your queries use.

## 4: How do you install Drizzle ORM and drizzle-kit?

You install the runtime library and the CLI as two packages. Use the database driver you need too.

```bash
npm install drizzle-orm pg
npm install -D drizzle-kit
```

The `drizzle-orm` package is used in your app code. The `drizzle-kit` package is a dev dependency used for migrations and tooling.

## 5: What is the difference between drizzle-orm and drizzle-kit?

`drizzle-orm` is the runtime library. Your app imports it to build and run queries. `drizzle-kit` is the command line tool. It reads your schema files, generates SQL migration files, applies them, and opens Drizzle Studio. It is not needed at runtime in production.

## 6: How do you connect to a PostgreSQL database with Drizzle?

You create a driver client and pass it to `drizzle()`. Using the `node-postgres` driver, you can pass a connection string.

```js
import { drizzle } from "drizzle-orm/node-postgres";

const db = drizzle(process.env.DATABASE_URL);
```

If you already have a `pg` Pool, pass the pool instead. This lets you control pool size and timeouts.

## 7: What is a Drizzle schema?

A Drizzle schema is a set of JavaScript objects that describe your tables, columns, indexes and relations. Drizzle reads these objects to type your queries and to generate migrations. The schema is the source of truth for your database layout in the project.

## 8: How do you define a table in PostgreSQL with Drizzle?

You use `pgTable()` from `drizzle-orm/pg-core`. The first argument is the table name, and the second is an object of columns.

```js
import { pgTable, serial, text, varchar } from "drizzle-orm/pg-core";

export const users = pgTable("users", {
  id: serial("id").primaryKey(),
  name: text("name").notNull(),
  email: varchar("email", { length: 255 }).notNull(),
});
```

## 9: Which column types does pg-core provide?

pg-core has functions for common PostgreSQL types. The main ones are `integer`, `bigint`, `serial`, `text`, `varchar`, `boolean`, `real`, `doublePrecision`, `numeric`, `date`, `timestamp`, `json`, `jsonb`, `uuid` and `pgEnum`. Each function takes the column name as its first argument.

## 10: What does primaryKey() do on a column?

`primaryKey()` marks a column as the table's primary key. When you call it on a column, Drizzle adds the matching `PRIMARY KEY` constraint in the generated migration. You can also set a composite key with a table-level helper.

## 11: How do you create an auto-increment id column?

For PostgreSQL, use `serial` or `integer().generatedAlwaysAsIdentity()` for an identity column. Identity columns are the newer option and are the standard way in current PostgreSQL. Example:

```js
import { pgTable, integer, text } from "drizzle-orm/pg-core";

export const posts = pgTable("posts", {
  id: integer("id").primaryKey().generatedAlwaysAsIdentity(),
  title: text("title").notNull(),
});
```

## 12: What does notNull() do?

`notNull()` makes the column required. The database rejects an insert or update that sets the column to `NULL`. Drizzle also uses this to decide the inferred insert type, so a `notNull()` column without a default must be sent on every insert.

## 13: How do you set a default value on a column?

Use `.default()` with a plain value, or `.defaultNow()` for timestamps. The default is written in the database schema, so it applies to inserts from any client, not only from Drizzle.

```js
import { pgTable, serial, boolean, timestamp } from "drizzle-orm/pg-core";

export const tasks = pgTable("tasks", {
  id: serial("id").primaryKey(),
  done: boolean("done").notNull().default(false),
  createdAt: timestamp("created_at").defaultNow().notNull(),
});
```

## 14: What is the difference between default() and $defaultFn()?

`default()` sets a fixed default value that lives in the database. `$defaultFn()` takes a JavaScript function, and Drizzle calls it on each insert to create the value, such as a UUID. Because it runs in your app, it is not stored as a database default.

```js
import { uuid, text, pgTable } from "drizzle-orm/pg-core";
import { randomUUID } from "node:crypto";

export const sessions = pgTable("sessions", {
  id: uuid("id")
    .primaryKey()
    .$defaultFn(() => randomUUID()),
  token: text("token").notNull(),
});
```

## 15: How do you add a unique constraint to a column?

Call `.unique()` on the column. For a constraint across several columns, use the `unique()` helper in the table's extra config. Drizzle writes the constraint into the migration file.

## 16: How do you create a foreign key in Drizzle?

Use `.references()` on the column. It takes a function that returns the target column, so the reference is resolved lazily.

```js
import { pgTable, serial, integer, text } from "drizzle-orm/pg-core";
import { users } from "./users.js";

export const posts = pgTable("posts", {
  id: serial("id").primaryKey(),
  authorId: integer("author_id").references(() => users.id),
  title: text("title").notNull(),
});
```

## 17: What does $onUpdate() do?

`$onUpdate()` takes a function that Drizzle calls when an update runs through Drizzle. It is often used to set an `updated_at` timestamp. It runs in your app code, so updates made with raw SQL outside Drizzle will not set it.

## 18: How do you select all rows from a table?

Call `db.select().from(table)`. The query is awaited and returns an array of plain objects. Each object has one key per column.

```js
import { users } from "./schema.js";

const allUsers = await db.select().from(users);
```

## 19: How do you select only some columns?

Pass an object to `select()`. Each key is the name you want in the result, and each value is a column.

```js
const emails = await db
  .select({ id: users.id, email: users.email })
  .from(users);
```

## 20: How do you filter rows with where()?

Pass a condition to `where()`. Conditions come from helper functions such as `eq`, `ne`, `gt`, `lt` and `like`, which you import from `drizzle-orm`.

```js
import { eq } from "drizzle-orm";

const [user] = await db
  .select()
  .from(users)
  .where(eq(users.email, "ana@example.com"));
```

## 21: Which comparison helpers does drizzle-orm export?

The common helpers are `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `like`, `ilike` (PostgreSQL only), `inArray`, `notInArray`, `isNull`, `isNotNull`, `between`, `and`, `or` and `not`. Each one returns an SQL condition object that you pass to `where()`.

## 22: How do you insert one row?

Use `db.insert(table).values({...})`. The object keys must match column names in the schema. Await the call to run the insert.

```js
await db.insert(users).values({ name: "Ana", email: "ana@example.com" });
```

## 23: How do you insert many rows at once?

Pass an array to `values()`. Drizzle builds one `INSERT` statement with several value rows, which is faster than a loop of single inserts.

```js
await db.insert(users).values([
  { name: "Ana", email: "ana@example.com" },
  { name: "Ben", email: "ben@example.com" },
]);
```

## 24: How do you get inserted rows back with returning()?

Chain `.returning()` after `values()`. In PostgreSQL and SQLite, it returns the inserted rows, so you can read generated ids and defaults without a second query.

```js
const [created] = await db
  .insert(users)
  .values({ name: "Ana", email: "ana@example.com" })
  .returning();

console.log(created.id);
```

## 25: How do you update rows?

Use `db.update(table).set({...}).where(...)`. Without a `where()`, the update touches every row in the table, so always add a condition unless you mean to change all rows.

```js
import { eq } from "drizzle-orm";

await db.update(users).set({ name: "Anna" }).where(eq(users.id, 1));
```

## 26: How do you delete rows?

Use `db.delete(table).where(...)`. Like update, a delete with no `where()` removes every row, so add a condition unless that is what you want.

```js
import { eq } from "drizzle-orm";

await db.delete(users).where(eq(users.id, 1));
```

## 27: What does the sql template tag do?

`sql` is a tagged template from `drizzle-orm`. It lets you write a piece of raw SQL and still pass values into it. The values are sent as parameters, so they are escaped by the driver.

```js
import { sql, eq } from "drizzle-orm";

const id = 5;
await db
  .select()
  .from(users)
  .where(sql`${users.id} = ${id}`);
```

## 28: How do you sort results and paginate with limit and offset?

Use `orderBy()`, `limit()` and `offset()` on the query. `orderBy()` takes a column, and you can call `asc()` or `desc()` on it to pick the direction.

```js
import { asc, desc } from "drizzle-orm";

const page = await db
  .select()
  .from(users)
  .orderBy(desc(users.id))
  .limit(20)
  .offset(40);
```

## 29: How do you count rows?

Import `count` from `drizzle-orm` and select it into a named field. The result is one row with the count.

```js
import { count } from "drizzle-orm";

const [{ total }] = await db.select({ total: count() }).from(users);
```

## 30: What shape do results have when you join tables?

When you select from several tables without a field map, each result row is an object keyed by table name. Each value holds that table's columns. This keeps columns with the same name, such as `id`, from clashing.

```js
const rows = await db
  .select()
  .from(users)
  .innerJoin(posts, eq(posts.authorId, users.id));

// rows[0] looks like { users: { id, name, ... }, posts: { id, title, ... } }
```

## 31: How do you do a left join?

Use `leftJoin()` with the table to join and an `on` condition. Rows on the left side are kept even when no match exists on the right, and the right-side columns come back as `null`.

```js
const rows = await db
  .select({ name: users.name, title: posts.title })
  .from(users)
  .leftJoin(posts, eq(posts.authorId, users.id));
```

## 32: What is the drizzle.config file used for?

It tells drizzle-kit which dialect you use, where the schema files are, where to write migrations and how to connect to the database. drizzle-kit reads it when you run commands such as `generate`, `migrate` and `studio`.

```js
import { defineConfig } from "drizzle-kit";

export default defineConfig({
  dialect: "postgresql",
  schema: "./src/db/schema.js",
  out: "./drizzle",
  dbCredentials: { url: process.env.DATABASE_URL },
});
```

## 33: What do drizzle-kit generate and migrate do?

`generate` compares your schema files with the last saved snapshot and writes a new SQL migration file to the `out` folder. It does not change the database. `migrate` applies the migration files that the database has not run yet.

```bash
npx drizzle-kit generate
npx drizzle-kit migrate
```

## 34: What does drizzle-kit push do?

`push` makes the database match your schema directly, without writing migration files. It is fast, which makes it handy for local prototyping. It is not meant for production, because it leaves no history of changes to review or roll back.

```bash
npx drizzle-kit push
```

## 35: What does drizzle-kit studio do?

`studio` opens Drizzle Studio, a web tool that lets you browse tables and edit rows. It uses the database URL from your config. The default port is 4983, and you can change it with the `--port` flag.

```bash
npx drizzle-kit studio --port 4984
```

## 36: What are $inferSelect and $inferInsert?

They are type helpers on a table, such as `users.$inferSelect`. In TypeScript they give the type of a row you read and the type of a row you insert. In plain JavaScript they only exist as types, so they have no runtime effect. They are still useful to know when you read TypeScript code that uses Drizzle.

## 37: How do you check for NULL values?

Use `isNull()` or `isNotNull()`. Do not compare with `eq(column, null)`, because SQL does not treat `NULL` as equal to anything, and that comparison will match no rows.

```js
import { isNull } from "drizzle-orm";

const noEmail = await db.select().from(users).where(isNull(users.email));
```

## 38: How do you add an index to a table?

Pass a third argument to `pgTable()`. It is a function that returns the indexes. Use `index()` to make a normal index and `uniqueIndex()` for a unique one.

```js
import { pgTable, serial, text, index } from "drizzle-orm/pg-core";

export const users = pgTable(
  "users",
  {
    id: serial("id").primaryKey(),
    email: text("email").notNull(),
  },
  (table) => [index("users_email_idx").on(table.email)],
);
```

## 39: What is a view in Drizzle?

A view is a saved query with a name, which you can select from like a table. Drizzle has helpers such as `pgView()` that let you define one in code. drizzle-kit includes the view in the migration, so the database gets it too.

## 40: How do you define a table in MySQL?

Use `mysqlTable()` from `drizzle-orm/mysql-core`. It works like `pgTable()`, but it uses MySQL column helpers such as `int`, `varchar` and `serial`.

```js
import { mysqlTable, serial, varchar } from "drizzle-orm/mysql-core";

export const users = mysqlTable("users", {
  id: serial("id").primaryKey(),
  email: varchar("email", { length: 255 }).notNull(),
});
```

## 41: How do you define a table in SQLite?

Use `sqliteTable()` from `drizzle-orm/sqlite-core`. SQLite has few column types, so Drizzle maps booleans and dates to integers and uses a `mode` option to convert them.

```js
import { sqliteTable, integer, text } from "drizzle-orm/sqlite-core";

export const users = sqliteTable("users", {
  id: integer("id").primaryKey({ autoIncrement: true }),
  name: text("name").notNull(),
});
```

## 42: How do you store timestamps as JavaScript Date objects?

Use `timestamp()` in PostgreSQL with `mode: 'date'`, which is the default for `timestamp()`. The driver then returns a `Date` for each value. With `mode: 'string'`, you get the value as a string instead.

```js
import { pgTable, serial, timestamp } from "drizzle-orm/pg-core";

export const events = pgTable("events", {
  id: serial("id").primaryKey(),
  startsAt: timestamp("starts_at", { mode: "date" }).notNull(),
});
```

## 43: What is a pgEnum?

`pgEnum()` creates a PostgreSQL enum type with a fixed list of values. You then use it as a column type. drizzle-kit creates the enum type in the migration.

```js
import { pgEnum, pgTable, serial } from "drizzle-orm/pg-core";

export const roleEnum = pgEnum("role", ["admin", "member", "guest"]);

export const members = pgTable("members", {
  id: serial("id").primaryKey(),
  role: roleEnum("role").notNull().default("member"),
});
```

## 44: How do you run raw SQL with db.execute()?

Pass an `sql` tagged template to `db.execute()`. Use it for SQL that the query builder does not cover. The return value depends on the driver. With `node-postgres`, the rows are on `result.rows`.

```js
import { sql } from "drizzle-orm";

const result = await db.execute(sql`select now() as now`);
console.log(result.rows[0].now);
```

## 45: What is a transaction and how do you run one in Drizzle?

A transaction groups several queries so they succeed or fail together. You call `db.transaction()` with an async callback. The callback gets a `tx` object, and you run queries on `tx` instead of `db`. If the callback throws, the changes roll back.

```js
await db.transaction(async (tx) => {
  await tx.update(accounts).set({ balance: 50 }).where(eq(accounts.id, 1));
  await tx.update(accounts).set({ balance: 150 }).where(eq(accounts.id, 2));
});
```

## 46: What is the relational query API?

It is the `db.query` object. It lets you fetch a table and its related rows in one call, using relations you define. To use it, pass your schema to `drizzle()`. Each table name is a key on `db.query`.

```js
import * as schema from "./schema.js";

const db = drizzle(process.env.DATABASE_URL, { schema });
const users = await db.query.users.findMany();
```

## 47: How do you check whether a value is in a list?

Use `inArray()` with the column and an array. Drizzle builds an `IN (...)` clause. An empty array is a special case, so check the list length first if it can be empty.

```js
import { inArray } from "drizzle-orm";

const selected = await db
  .select()
  .from(users)
  .where(inArray(users.id, [1, 2, 3]));
```

## 48: What is the difference between findMany and select()?

`db.select()` is the core query builder. You pick columns, joins and conditions yourself. `db.query.<table>.findMany()` is the relational API. It returns nested related rows based on your relations and uses an object-style options argument, which is shorter for loading related data.

## 49: What is the difference between like and ilike?

`like()` matches a pattern in a case sensitive way on PostgreSQL. `ilike()` does the same match without case sensitivity. `ilike()` is only available for PostgreSQL. MySQL and SQLite use `like()` for both cases, depending on their collation.

## 50: Why does a MySQL insert not return the inserted rows?

MySQL does not support `RETURNING`, so `.returning()` is not available for MySQL. After the insert, the driver gives you a result header that includes the new auto-increment id in `insertId`. You then run a second select if you need the full row.

# Moderate Questions (51-100)

## 51: How do you load related rows with the relational API?

Use the `with` option in `findMany()` or `findFirst()`. Each key in `with` is a relation name defined in your schema, and Drizzle returns the related rows as nested arrays or objects.

```js
const usersWithPosts = await db.query.users.findMany({
  with: { posts: true },
});
```

## 52: How do you pick columns in a relational query?

Use `columns` to include or exclude fields. You can set it on the top table and on each `with` entry. Set a column to `true` to include it, or to `false` to remove it.

```js
const result = await db.query.users.findMany({
  columns: { id: true, name: true },
  with: { posts: { columns: { title: true } } },
});
```

## 53: How do you filter related rows in a relational query?

Put a `where` option inside the `with` entry. You can also add `orderBy` and `limit` there. The filter applies to the related rows only, not to the parent rows.

```js
import { eq } from "drizzle-orm";

const result = await db.query.users.findMany({
  with: {
    posts: { where: eq(posts.published, true), limit: 5 },
  },
});
```

## 54: How do you define a one-to-many relation for the relational API?

Use `relations()` from `drizzle-orm`, one call per table. A one-to-many relation goes on the parent table with `many()`. The child table has a matching `one()` relation that points to the foreign key field.

```js
import { relations } from "drizzle-orm";
import { users, posts } from "./tables.js";

export const usersRelations = relations(users, ({ many }) => ({
  posts: many(posts),
}));

export const postsRelations = relations(posts, ({ one }) => ({
  author: one(users, { fields: [posts.authorId], references: [users.id] }),
}));
```

## 55: How do you model a many-to-many relation?

Create a join table with two foreign keys, and make its primary key the pair of both ids. Then define `many()` on both main tables that point to the join table, and `one()` on the join table back to each main table.

```js
import { pgTable, integer, primaryKey } from "drizzle-orm/pg-core";

export const postTags = pgTable(
  "post_tags",
  {
    postId: integer("post_id")
      .notNull()
      .references(() => posts.id),
    tagId: integer("tag_id")
      .notNull()
      .references(() => tags.id),
  },
  (t) => [primaryKey({ columns: [t.postId, t.tagId] })],
);
```

## 56: How do you do an upsert in PostgreSQL?

Use `insert()` with `onConflictDoUpdate()`. Set `target` to the unique column or columns, and set `set` to the values to write when the row already exists. Use `excluded` to refer to the values you tried to insert.

```js
import { sql } from "drizzle-orm";

await db
  .insert(users)
  .values({ email: "ana@example.com", name: "Ana" })
  .onConflictDoUpdate({
    target: users.email,
    set: { name: sql`excluded.name` },
  });
```

## 57: How do you do an upsert in MySQL?

MySQL uses `onDuplicateKeyUpdate()`. It works on any unique key, so you do not pass a target. Put the values you want to update in `set`.

```js
await db
  .insert(users)
  .values({ email: "ana@example.com", name: "Ana" })
  .onDuplicateKeyUpdate({ set: { name: "Ana" } });
```

## 58: How do you roll back a transaction on purpose?

Throw an error inside the callback, or call `tx.rollback()`. The rollback runs and the error goes up to your code. Use `tx.rollback()` when you want an explicit stop with a clear reason.

```js
await db.transaction(async (tx) => {
  const [acct] = await tx.select().from(accounts).where(eq(accounts.id, 1));
  if (acct.balance < 100) {
    tx.rollback();
  }
  await tx
    .update(accounts)
    .set({ balance: acct.balance - 100 })
    .where(eq(accounts.id, 1));
});
```

## 59: Can you nest transactions in Drizzle?

Yes, but the inner call does not start a new database transaction. Drizzle uses savepoints for nested `tx.transaction()` calls. A rollback in the inner block undoes only the work since that savepoint, while the outer block can keep going.

## 60: What is db.batch() and when do you use it?

`db.batch()` sends several queries as one unit, in one round trip. It is supported on drivers such as Cloudflare D1, Turso and Neon HTTP, which do not keep a session open for a normal transaction. The queries run in order and succeed or fail as a group.

```js
await db.batch([
  db.insert(users).values({ name: "Ana", email: "ana@example.com" }),
  db.insert(users).values({ name: "Ben", email: "ben@example.com" }),
]);
```

## 61: What does $dynamic() do?

`$dynamic()` lets you add query parts after the query is built, such as an extra `where` or `limit`. It is useful for search screens, where filters are optional. Without it, TypeScript does not allow you to change a query's shape after certain calls.

```js
import { and, eq, gte } from "drizzle-orm";

function findUsers({ name, minId }) {
  const conditions = [];
  if (name) conditions.push(eq(users.name, name));
  if (minId) conditions.push(gte(users.id, minId));

  return db
    .select()
    .from(users)
    .where(and(...conditions))
    .$dynamic();
}
```

## 62: How do you use a prepared statement?

Call `.prepare()` on a query and use `placeholder()` for the values that change. Each call to `execute()` passes the real values. The database can then reuse the query plan, which helps with a query that runs often.

```js
import { eq, placeholder } from "drizzle-orm";

const findUserById = db
  .select()
  .from(users)
  .where(eq(users.id, placeholder("id")))
  .prepare("find_user_by_id");

const user = await findUserById.execute({ id: 7 });
```

## 63: How do you use snake_case column names in the database with camelCase in JavaScript?

Set `casing: 'snake_case'` in the `drizzle()` options. Then a JavaScript key such as `createdAt` maps to a `created_at` column, without writing the database name for every field.

```js
const db = drizzle(process.env.DATABASE_URL, { casing: "snake_case" });
```

## 64: How do you run migrations from code instead of the CLI?

Import `migrate` from the driver's migrator path, such as `drizzle-orm/node-postgres/migrator`. Pass the db and the migrations folder. This is useful when the app runs migrations on startup, but in a team many people prefer a separate migration step.

```js
import { migrate } from "drizzle-orm/node-postgres/migrator";

await migrate(db, { migrationsFolder: "./drizzle" });
```

## 65: What is inside the migrations output folder?

The `out` folder holds a `meta` folder with `_journal.json`, which lists the migrations in order, and one snapshot file for each generated migration. It also holds the SQL files themselves. You commit all of these to git, because drizzle-kit needs them to decide what changed next time.

## 66: What does drizzle-kit check do?

`check` reads the migration folder and looks for problems, such as snapshots that do not match, migrations that were edited by hand, or two branches that created the same migration number. Run it in CI to catch problems before they reach a shared branch.

```bash
npx drizzle-kit check
```

## 67: What does drizzle-kit pull do?

`pull` reads an existing database and writes Drizzle schema files for it. It is useful when a database was created before you used Drizzle. Review the output after running it, because the generated names and types may need small changes.

```bash
npx drizzle-kit pull
```

## 68: How do you use more than one PostgreSQL schema?

Create a schema object with `pgSchema()`, then define tables on it with its `table()` method. This keeps tables in a named namespace, such as `auth`, instead of `public`.

```js
import { pgSchema, serial, text } from "drizzle-orm/pg-core";

export const auth = pgSchema("auth");

export const accounts = auth.table("accounts", {
  id: serial("id").primaryKey(),
  email: text("email").notNull(),
});
```

## 69: How do you create a generated column?

Use `generatedAlwaysAs()` with a `sql` expression. The database computes the value from other columns. You cannot insert or update the column yourself.

```js
import { sql } from "drizzle-orm";
import { pgTable, serial, integer } from "drizzle-orm/pg-core";

export const lines = pgTable("lines", {
  id: serial("id").primaryKey(),
  qty: integer("qty").notNull(),
  price: integer("price").notNull(),
  total: integer("total").generatedAlwaysAs(sql`qty * price`),
});
```

## 70: How do you store and query JSON data?

Use `jsonb()` for the column. In JavaScript, you insert an ordinary object, and the driver converts it to JSON. To read a field inside the JSON, use a `sql` expression with the `->>` operator.

```js
import { sql } from "drizzle-orm";

const rows = await db
  .select()
  .from(profiles)
  .where(sql`${profiles.settings} ->> 'theme' = 'dark'`);
```

## 71: How do you make an index or unique constraint on several columns?

Pass several columns to `index()` or `unique()` in the table's extra config, then call `.on()` with the columns. The order of the columns matters for an index, because the database uses the first column to narrow the search.

```js
import { index, unique } from "drizzle-orm/pg-core";

(t) => [
  index("orders_user_date_idx").on(t.userId, t.createdAt),
  unique("orders_user_ref_uq").on(t.userId, t.reference),
];
```

## 72: How do you add a check constraint?

Use `check()` in the table's extra config. Give it a name and a `sql` condition. The database rejects any row that fails the condition.

```js
import { check, pgTable, integer, serial } from "drizzle-orm/pg-core";
import { sql } from "drizzle-orm";

export const items = pgTable(
  "items",
  {
    id: serial("id").primaryKey(),
    price: integer("price").notNull(),
  },
  (t) => [check("price_positive", sql`${t.price} >= 0`)],
);
```

## 73: How do you set a cascade delete on a foreign key?

Pass `onDelete` to `references()`. With `'cascade'`, deleting the parent row also deletes its child rows. Other options include `'set null'` and `'restrict'`.

```js
authorId: integer('author_id').references(() => users.id, { onDelete: 'cascade' }),
```

## 74: How do you paginate with a cursor instead of offset?

Keep the last id from the previous page, and filter with `gt()` for the next page. This stays fast on large tables, because the database does not need to skip past rows the way `offset` does.

```js
import { gt, asc } from "drizzle-orm";

const nextPage = await db
  .select()
  .from(posts)
  .where(gt(posts.id, lastSeenId))
  .orderBy(asc(posts.id))
  .limit(20);
```

## 75: How do you group rows and filter the groups?

Use `groupBy()` for the grouping, and `having()` to filter the groups after the aggregate runs. `where()` runs before grouping, so it cannot filter on an aggregate such as a count.

```js
import { count, gt } from "drizzle-orm";

const busyAuthors = await db
  .select({ authorId: posts.authorId, total: count() })
  .from(posts)
  .groupBy(posts.authorId)
  .having(gt(count(), 5));
```

## 76: How do you use a subquery in Drizzle?

Call `.as()` on a select to give it an alias. You can then select from the alias or use it in a join. Drizzle wraps it as a subquery in the SQL.

```js
import { eq, count } from "drizzle-orm";

const postCounts = db
  .select({ authorId: posts.authorId, total: count().as("total") })
  .from(posts)
  .groupBy(posts.authorId)
  .as("post_counts");

const rows = await db
  .select({ name: users.name, total: postCounts.total })
  .from(users)
  .leftJoin(postCounts, eq(postCounts.authorId, users.id));
```

## 77: How do you combine two queries with UNION?

Use `union()` in `pg-core`, `mysql-core` or `sqlite-core`. Each query must return the same number of columns with compatible types. `unionAll()` keeps duplicate rows, and `union()` removes them.

```js
import { union } from "drizzle-orm/pg-core";

const everyone = await union(
  db.select({ id: admins.id }).from(admins),
  db.select({ id: members.id }).from(members),
);
```

## 78: How do you check that a related row exists?

Use `exists()` with a subquery, or `notExists()` for the opposite. It is useful when you only need to know whether a match is there, and you do not need the matched data.

```js
import { exists, eq } from "drizzle-orm";

const usersWithPosts = await db
  .select()
  .from(users)
  .where(exists(db.select().from(posts).where(eq(posts.authorId, users.id))));
```

## 79: How do you filter a range of values?

Use `between(column, low, high)`. It includes both ends of the range. It is the same as writing `gte` and `lte` together.

```js
import { between } from "drizzle-orm";

const recent = await db
  .select()
  .from(posts)
  .where(between(posts.id, 100, 200));
```

## 80: What does sql.raw() do, and why is it risky?

`sql.raw()` puts a string into the query as it is, with no parameters and no escaping. It is only safe for fixed strings that your code controls, such as a column name picked from a list. If you pass user input into it, you open the door to SQL injection.

## 81: Is Drizzle safe from SQL injection?

Yes, when you use the query builder or the `sql` tag with values. Those values go to the driver as parameters. The risk comes from `sql.raw()` and from building SQL strings by hand with user input. Keep user input as values, and validate any value that becomes part of a column or table name.

## 82: How do you validate input with Drizzle schemas?

The `drizzle-zod` package builds Zod schemas from your tables. `createInsertSchema()` and `createSelectSchema()` return schemas that match each column's type and nullability. You can then check request bodies before the insert.

```js
import { createInsertSchema } from "drizzle-zod";
import { users } from "./schema.js";

const insertUser = createInsertSchema(users);
const data = insertUser.parse(req.body);
await db.insert(users).values(data);
```

## 83: How do you seed a database with test data?

You can write a seed script that inserts rows with the normal Drizzle API, and run it with Node.js. The `drizzle-seed` package can also generate realistic rows from your schema. Keep seed scripts out of production runs, and make them safe to rerun, for example by clearing the tables first in a dev database.

## 84: How do you write integration tests against a real database?

Start a test database, run the migrations in a `beforeAll` hook, and clean the tables between tests. Real database tests catch problems that mocks miss, such as constraints and SQL errors. Use a separate database URL so tests never touch real data.

## 85: How should you share one Drizzle instance in a Node.js app?

Create the pool and the `db` object once at startup, then import the same `db` in every module. Each `drizzle()` call with a new pool opens new connections, so creating one per request wastes connections and can exhaust the database limit.

```js
import pg from "pg";
import { drizzle } from "drizzle-orm/node-postgres";

const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,
});
export const db = drizzle(pool);
```

## 86: How do you use Drizzle with Neon?

Use the `neon-http` or `neon-serverless` driver from `drizzle-orm/neon-http` or `drizzle-orm/neon-serverless`. The HTTP driver suits short serverless requests, and the serverless driver supports transactions over a WebSocket connection.

```js
import { neon } from "@neondatabase/serverless";
import { drizzle } from "drizzle-orm/neon-http";

const sql = neon(process.env.DATABASE_URL);
const db = drizzle({ client: sql });
```

## 87: How do you use Drizzle with Cloudflare D1?

Import the `d1` driver from `drizzle-orm/d1` and pass the D1 binding from the Worker environment. D1 is SQLite, so use `sqliteTable()` for the schema, and use `db.batch()` for groups of writes.

```js
import { drizzle } from "drizzle-orm/d1";

export default {
  async fetch(request, env) {
    const db = drizzle(env.DB);
    const users = await db.select().from(usersTable);
    return Response.json(users);
  },
};
```

## 88: How do you use Drizzle with Turso or libSQL?

Use the `libsql` driver from `drizzle-orm/libsql`. Create the client with `@libsql/client`, which takes a URL and an auth token, then pass the client to `drizzle()`.

```js
import { createClient } from "@libsql/client";
import { drizzle } from "drizzle-orm/libsql";

const client = createClient({
  url: process.env.TURSO_URL,
  authToken: process.env.TURSO_TOKEN,
});
const db = drizzle({ client });
```

## 89: How do you log the SQL that Drizzle runs?

Pass `logger: true` to `drizzle()`. Every query prints its SQL and parameters. For more control, pass a custom logger object with a `logQuery()` method, so you can send the output to your normal logging setup.

```js
const db = drizzle(process.env.DATABASE_URL, { logger: true });
```

## 90: How do you use sum and avg?

Import `sum` and `avg` from `drizzle-orm`, and select them as named fields. Keep in mind that `sum()` and `avg()` return a string on PostgreSQL for some numeric types, so convert the value before doing math with it.

```js
import { sum, avg } from "drizzle-orm";

const [stats] = await db
  .select({ revenue: sum(orders.total), average: avg(orders.total) })
  .from(orders);

const revenue = Number(stats.revenue);
```

## 91: How do you store money values?

Do not store money in a floating point column. Use `numeric()` in PostgreSQL with a precision and scale, such as `numeric('amount', { precision: 12, scale: 2 })`. Or store the value in the smallest unit, such as cents, in an `integer()` column. Choose one approach and use it across the app.

## 92: How do you store timestamps with a timezone in PostgreSQL?

Pass `withTimezone: true` to `timestamp()`. PostgreSQL then stores the instant in UTC and returns it with its offset. Store and read in UTC, and convert to the user's timezone only when you show the value.

```js
import { timestamp } from "drizzle-orm/pg-core";

const createdAt = timestamp("created_at", { withTimezone: true })
  .defaultNow()
  .notNull();
```

## 93: How do you read the changed rows after an update?

Chain `.returning()` after `.set()` and `.where()`. In PostgreSQL and SQLite, the result is the updated rows, so you do not need a second select.

```js
const [updated] = await db
  .update(users)
  .set({ name: "Anna" })
  .where(eq(users.id, 1))
  .returning();
```

## 94: How do you return deleted rows?

Use `.returning()` after `.delete()`. It returns the rows that were removed, which helps when you need to log them or send them to another service.

```js
const removed = await db
  .delete(users)
  .where(eq(users.id, 1))
  .returning({ id: users.id });
```

## 95: How do you organize database code in an Express app?

Keep the schema, the `db` instance and the queries in their own folder, such as `src/db/`. Route handlers call functions from that folder instead of building queries inline. This keeps HTTP code small, and it makes queries easy to test on their own.

## 96: When would you pick Drizzle over Prisma?

Drizzle is a good pick when you want SQL that is close to the query, a small runtime with no separate engine, and good control over the output SQL. Prisma is a good pick when you want a larger tool with its own schema language, a managed workflow and strong defaults for common cases. Both work well, so the team's comfort with SQL is often the deciding factor.

## 97: What does and() do with undefined conditions?

`and()` and `or()` skip `undefined` values, so you can pass an optional condition without an `if` check. If every condition is `undefined`, the result is no condition at all, and the query runs without a filter. This is handy with `$dynamic()` and optional query parameters.

## 98: When should you use db.query instead of db.select()?

Use `db.query` when you want related rows in nested form, such as a user with a list of posts. Use `db.select()` when you need joins with custom columns, aggregates, unions or subqueries. Both can read the same tables, so you can pick per query.

## 99: Is it safe to run Drizzle Studio in production?

No. Drizzle Studio gives full read and write access to the database through a browser tool. Run it on your own machine against a development database, and never expose its port to the internet.

## 100: How do you lay out a typical Drizzle project?

A common layout is `src/db/schema.js` for the tables and relations, `src/db/index.js` for the `db` instance, a `drizzle.config.js` in the project root, and a `drizzle/` folder for migration files. Keep the migrations folder in git. Put query helpers in the modules that use them, so each part of the app owns its own data access.

# Advanced Questions (101-150)

## 101: How does Drizzle turn a query into SQL without an engine?

Drizzle builds each query as a tree of SQL objects in JavaScript. When you call `toSQL()` or await the query, it walks the tree and produces a SQL string plus a list of parameters. The driver then sends that to the database. No separate binary runs between your app and the driver, which keeps the install small and makes the output easy to inspect.

## 102: How does drizzle-kit decide what changed?

drizzle-kit saves a snapshot of the whole schema each time you run `generate`. On the next run, it compares the current schema with the last snapshot and writes SQL for the differences. Because the snapshot is the baseline, a missing or edited snapshot leads to a wrong diff.

## 103: Why are the snapshot files important when merging git branches?

Two branches that both run `generate` each create a new snapshot based on the same parent. When the branches merge, the migration numbers and snapshot chain can conflict. The fix is to regenerate on one branch after the merge, so there is one linear chain of snapshots, then keep the SQL that matches the final schema.

## 104: How does Drizzle know which migrations were already applied?

The `migrate` step keeps a table, usually `__drizzle_migrations`, with a hash and a timestamp for each applied migration. On each run, it compares the files in the migrations folder with that table. It only runs the new ones, in journal order.

## 105: How do you handle a migration conflict in a team?

Pull the latest changes first, then regenerate your migration on top of the latest snapshot. Delete your own migration files that were not applied, and keep the others. Run `check` after the merge to confirm the chain is valid. Agree on one owner for migrations in busy repos, so two people do not change the schema at the same time.

## 106: How do you make a schema change with no downtime?

Use the expand and contract pattern. First add the new column or table in a way that old code can ignore, such as a nullable column. Deploy code that writes to both places, backfill the data, switch reads to the new column, and remove the old column in a later release. Each step is a separate migration.

## 107: How does the pool size affect performance?

A pool keeps a fixed number of open connections. Too few connections make requests wait in a queue, and too many put load on the database and use its memory. Set `max` based on what the database can handle, and set it per process. For example, 10 processes with a `max` of 10 open up to 100 connections.

## 108: Why do serverless functions run out of database connections?

Each function instance can open its own pool, and many instances can run at once. The total number of connections grows fast. Use an HTTP driver such as Neon HTTP, a connection pooler such as PgBouncer, or the database's built-in pooler. Keep the pool size small inside each function.

## 109: How do you send reads to a read replica?

Use `withReplicas()` from `drizzle-orm/pg-core`. You pass the primary database and one or more replica databases. Reads go to a replica, and writes go to the primary. Be aware of replication lag, because a read right after a write may not show the new row yet.

```js
import { withReplicas } from "drizzle-orm/pg-core";

export const db = withReplicas(primaryDb, [replicaDb1, replicaDb2]);
```

## 110: What is the N+1 query problem with Drizzle?

It happens when you load a list of parents, then run one query per parent to load its children. With 100 parents, that is 101 queries. Avoid it by using `with` in the relational API, or by using a join in the core select. The relational API usually runs one query that returns the nested data.

## 111: How does the relational API fetch nested data?

It builds one SQL query that returns the nested rows, instead of running one query per relation. On PostgreSQL it uses subqueries and JSON functions to shape the result. You can read the generated SQL with `toSQL()` to check how many joins and subqueries it adds for a deep `with` tree.

## 112: What is the cost of prepared statements?

A prepared statement saves parse and plan work for each run of the query. The cost is that the database keeps the plan in memory, and a plan can be bad for some parameter values. Use prepared statements for hot queries with steady shapes, and skip them for queries that change a lot.

## 113: How do you set a transaction isolation level?

Pass an `isolationLevel` option to `db.transaction()`. On PostgreSQL, the values include `read committed`, `repeatable read` and `serializable`. Use a stronger level when reads must match across the whole transaction, and accept more retries and failures as the trade-off.

```js
await db.transaction(
  async (tx) => {
    // work here
  },
  { isolationLevel: "serializable" },
);
```

## 114: How do you handle deadlocks and serialization errors?

Catch the error that the database raises for a deadlock or a serialization failure. Retry the whole transaction, with a short random delay and a fixed limit on retries. Retrying only one query is wrong, because the rest of the transaction has already run on stale data.

## 115: How do you use optimistic locking with Drizzle?

Add a `version` integer column. When you read a row, keep its version. The update checks the version in the `where` clause, and sets the version plus one. If no row was changed, another request won the race, so you tell the user to reload.

```js
const [row] = await db
  .update(docs)
  .set({ body: newBody, version: current.version + 1 })
  .where(and(eq(docs.id, current.id), eq(docs.version, current.version)))
  .returning();

if (!row) throw new Error("The document changed. Reload and try again.");
```

## 116: How do you do soft deletes?

Add a nullable `deletedAt` timestamp column. Instead of a delete, set the value to the current time. Every read query then adds `isNull(table.deletedAt)`. A view or a shared helper can hold that filter, so the rule lives in one place.

## 117: How do you design a multi-tenant schema?

There are three common choices. You can use one database per tenant, one schema per tenant with `pgSchema()`, or one shared table with a `tenantId` column. Shared tables are the simplest to run, but every query must filter by tenant, and a missed filter leaks data. Add an index that starts with the tenant column.

## 118: How do you use Row Level Security with Drizzle?

Drizzle can declare policies with `pgPolicy()` and roles with `pgRole()` in `drizzle-orm/pg-core`, so the policy goes into the migration. The database then checks each row against the policy for the current role. Set the role and user in each request, for example with `set_config`, and test the policy with a non-owner role, because table owners bypass RLS by default.

## 119: How do you query JSON fields and arrays efficiently?

Use the JSON operators inside `sql` and add an index for the paths you filter on. In PostgreSQL, a GIN index works well with `jsonb` containment checks such as `@>`. Keep the most important fields as normal columns, so you do not need to index deep JSON paths.

## 120: How do you add full text search with Drizzle?

Create a `tsvector` expression with `to_tsvector()`, and add a GIN index on it. In queries, compare it with `plainto_tsquery()` using the `@@` operator. Drizzle does not have a full text helper, so you write this part with `sql` and keep it in a migration.

## 121: How does Drizzle keep types in sync with the database?

The types come from the TypeScript schema, not from a live database. When the schema and the database drift apart, the types are wrong without any error. Run `drizzle-kit check` and `drizzle-kit pull` in CI or during debugging to compare the database with the code.

## 122: How do you insert a large amount of data quickly?

Insert in chunks, such as 1,000 rows per statement, and run the chunks in one transaction if they must succeed together. For very large loads, PostgreSQL's `COPY` command is much faster, and you can run it through the raw `pg` client or `db.execute()`.

```js
const chunkSize = 1000;
for (let i = 0; i < rows.length; i += chunkSize) {
  await db.insert(users).values(rows.slice(i, i + chunkSize));
}
```

## 123: How do you debug a slow query?

Start with `toSQL()` to see the exact SQL and parameters. Run that SQL in a database shell with `EXPLAIN (ANALYZE, BUFFERS)` in PostgreSQL to see the plan and the real timings. Then add or change an index, and run the plan again to confirm the change helped.

```js
const { sql, params } = db
  .select()
  .from(orders)
  .where(eq(orders.userId, 1))
  .toSQL();
console.log(sql, params);
```

## 124: Why do PostgreSQL timestamps and time zones confuse people?

A `timestamp` column without a time zone stores the wall clock time, with no offset. A `timestamptz` stores an absolute moment. Mixing them causes wrong results when the server, the app and the user are in different zones. Pick `withTimezone: true` for event times, and keep the Node.js process in UTC.

## 125: What is a custom column type?

`customType()` lets you define a column the built-in helpers do not cover. You give it a `dataType()` that returns the SQL type name, and optional functions to convert values to and from the database. It is useful for types such as `citext` or a value object that you store as text.

```js
import { customType } from "drizzle-orm/pg-core";

const bytea = customType({
  dataType() {
    return "bytea";
  },
});
```

## 126: How do you roll back a migration in Drizzle?

drizzle-kit does not generate down migrations. The usual fix is a new forward migration that undoes the change, which keeps the history honest. For an urgent case, you can run a hand-written SQL statement, but then the snapshot and the database no longer match, so record the change in a new migration soon after.

## 127: How do you run migrations in a CI/CD pipeline?

Run `drizzle-kit migrate` (or the programmatic `migrate()`) as its own step before the new app version starts. Use a single job that holds a lock, so two deploys cannot run it at once. If the migration fails, stop the deploy, and do not start the new app against a half-changed schema.

## 128: What goes wrong when every app instance runs migrations on startup?

If ten instances start together, they all try to apply the same migration. Some will fail on the duplicate work, and some may leave the schema in an odd state. Run migrations from one job, and keep app startup free of schema changes.

## 129: How do you add a custom SQL migration?

Run `drizzle-kit generate --custom` with a name. It creates an empty migration file in the folder, and you write the SQL yourself. Drizzle still records it in the journal and runs it in order, so use it for data backfills or statements that the schema cannot express.

```bash
npx drizzle-kit generate --custom --name=backfill_user_status
```

## 130: How do you create an index on a large table without blocking writes?

Use `CREATE INDEX CONCURRENTLY` in PostgreSQL. It does not block writes, but it cannot run inside a transaction block. Check how your migration runner wraps each file, and put this statement in a file that runs outside a transaction, or run it by hand during a quiet window.

```sql
CREATE INDEX CONCURRENTLY orders_user_idx ON orders (user_id);
```

## 131: How do you change a column type on a table with many rows?

A type change can rewrite the whole table and lock it. Add a new column with the new type, copy the data in batches, switch the app to the new column, and drop the old one in a later release. This takes more steps, but the table stays usable during the change.

## 132: What limits does Drizzle have on edge runtimes?

Edge runtimes often cannot open raw TCP sockets, so you need an HTTP or WebSocket driver, such as Neon HTTP, D1, libSQL or a serverless driver. Some drivers do not support interactive transactions, so you use `db.batch()` instead. Check the driver docs for each feature before you rely on it.

## 133: Can you use LISTEN and NOTIFY with Drizzle?

Drizzle does not expose a LISTEN API. You open a separate `pg` client for listening, and keep it out of the pool, because a connection that waits for notifications is busy. Drizzle handles the queries, and the raw client handles the notifications.

## 134: How do you paginate on two columns, such as created_at and id?

Sort by both columns, and use a composite cursor with the last values. The filter needs an OR to handle ties on the first column. Without the id tie-breaker, rows with the same timestamp can be skipped or repeated across pages.

```js
import { and, or, eq, lt, desc } from "drizzle-orm";

const rows = await db
  .select()
  .from(posts)
  .where(
    or(
      lt(posts.createdAt, cursor.createdAt),
      and(eq(posts.createdAt, cursor.createdAt), lt(posts.id, cursor.id)),
    ),
  )
  .orderBy(desc(posts.createdAt), desc(posts.id))
  .limit(20);
```

## 135: How do you limit the page size for public endpoints?

Set a maximum on the `limit` value, and reject or cap larger numbers before they reach the query. Without a cap, one request can ask for millions of rows and tie up the database and the Node.js process.

## 136: How do you choose between serial, identity and UUID primary keys?

Identity and serial keys are small, fast and sorted, but they reveal row counts and are hard to merge across databases. UUIDs avoid those issues and work well across services, but random UUIDs fragment indexes. If you use UUIDs, prefer a time-ordered version, and generate it in the app with `$defaultFn()` or in the database.

## 137: How do you model a polymorphic relation, such as comments on many types?

One option is a join table per parent type, which keeps foreign keys real. Another is a `commentable_type` and `commentable_id` pair, which is flexible but cannot use a foreign key. Pick the foreign key version when integrity matters, and document the trade-off for the other one.

## 138: How do you keep an audit log of changes?

Write audit rows in the same transaction as the change, so the log and the data always agree. Alternatively, use a database trigger that writes to an audit table, which also catches changes made outside the app. Keep audit tables append-only, and grant the app only insert rights on them.

## 139: What should you check before you move to Drizzle v1?

Read the official migration guide for the release candidate, since the v1 line changes the relational query API and some driver behavior. Test your queries against a real database, check each driver you use, and upgrade drizzle-orm and drizzle-kit together so the generated SQL and runtime match. Pin exact versions while testing, because the release candidate can change before the final release.

## 140: A deploy locked a big table for minutes. What do you do?

First, stop the deploy and see which statement holds the lock, using the `pg_stat_activity` view. If it is a migration, cancel it and roll forward with a safer plan, such as a concurrent index or a batched backfill. Afterward, add a check to CI that flags migrations that rewrite large tables.

## 141: How do you list millions of rows quickly?

Use keyset pagination with an index that matches the sort order, rather than `offset`. Limit each page, and avoid counting the whole table on every request. If the total is needed, cache it or compute it in the background.

## 142: How do you handle database credentials safely?

Read the connection string from an environment variable or a secret manager, and never commit it to git. Give the app a database user with only the rights it needs, so it cannot drop tables. Rotate the password on a schedule, and use separate users for migrations and for the app when possible.

## 143: Is a repository layer on top of Drizzle worth it?

It depends on the app. A repository gives one place to change queries and makes some tests easier, but it can also hide useful SQL and add code that only forwards calls. For small apps, plain query functions near the schema are often enough. For large apps with many shared queries, a thin repository can help.

## 144: Why should you not call external APIs inside a transaction?

A transaction holds locks and a connection while it waits. If the external call is slow, other requests queue behind it. If the call fails after the commit, the work is out of sync. Do the external call before or after the transaction, and use an outbox table when both must agree.

## 145: How do you make writes idempotent?

Give each request a unique key, store it in a column with a unique constraint, and use `onConflictDoNothing()` on retry. The second attempt does nothing, so a repeated request does not create a duplicate row. Return the saved result on the repeat, so the client gets the same response.

```js
await db
  .insert(payments)
  .values({ idempotencyKey: key, amount: 500 })
  .onConflictDoNothing({ target: payments.idempotencyKey });
```

## 146: How do you run a bulk update with different values per row?

Build a `CASE` expression with `sql`, or update from a `VALUES` list in raw SQL. Drizzle does not have a bulk update helper, so keep the values as parameters. For a small number of rows, a loop inside a transaction is simpler and often fast enough.

## 147: How do you change a PostgreSQL enum after it is created?

Adding a value is supported by `ALTER TYPE ... ADD VALUE`. Removing or renaming a value is hard in PostgreSQL, because it needs a new type, a column change and a swap. Drizzle will generate the add case for you, and you can write the rest as a custom migration.

## 148: Why do bigint columns come back as strings or BigInt values?

JavaScript numbers are not exact above 2^53, so Drizzle returns `bigint()` values as BigInt unless you choose `mode: 'number'`. Pick `mode: 'number'` only when the values stay in the safe range. Otherwise, keep BigInt in the app or send the value as a string in JSON.

```js
import { bigint } from "drizzle-orm/pg-core";

const views = bigint("views", { mode: "number" });
```

## 149: How do you test migrations before they reach production?

Run them against an empty database in CI, then against a copy of production data with a similar size. Check the timing, the locks and the final schema with `drizzle-kit check`. If a migration is slow on the copy, fix it before the deploy, not after.

## 150: When should you not use Drizzle?

Drizzle is a thin layer over SQL, so it is less useful when the work is mostly custom reporting, heavy use of vendor-specific functions, or stored procedures. In those cases, raw SQL in migrations and a small query helper can be clearer. You can also mix the two in one project, because Drizzle lets you drop to `sql` at any point.
