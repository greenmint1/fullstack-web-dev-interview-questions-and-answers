# TypeORM Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 TypeORM interview questions and answers: 50 easy, 50 moderate and 50 advanced. The answers target TypeORM 1.x (the `typeorm` package, version 1.1.x, which is the current latest release on npm). They use the DataSource API, because the old Connection API was removed in 1.0. Entity examples use TypeScript decorators, since TypeORM relies on them, and the other examples use JavaScript and Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is TypeORM?](#1-what-is-typeorm)
- [2: How do you install TypeORM?](#2-how-do-you-install-typeorm)
- [3: What is an entity in TypeORM?](#3-what-is-an-entity-in-typeorm)
- [4: How do you define a simple entity?](#4-how-do-you-define-a-simple-entity)
- [5: What does the @Entity decorator do?](#5-what-does-the-entity-decorator-do)
- [6: What does @PrimaryGeneratedColumn do?](#6-what-does-primarygeneratedcolumn-do)
- [7: What does @Column do?](#7-what-does-column-do)
- [8: What is the difference between @Column and @PrimaryColumn?](#8-what-is-the-difference-between-column-and-primarycolumn)
- [9: What is a DataSource?](#9-what-is-a-datasource)
- [10: How do you create and connect a DataSource?](#10-how-do-you-create-and-connect-a-datasource)
- [11: What do initialize() and destroy() do?](#11-what-do-initialize-and-destroy-do)
- [12: What was the Connection API and what replaced it?](#12-what-was-the-connection-api-and-what-replaced-it)
- [13: What is a repository?](#13-what-is-a-repository)
- [14: How do you get a repository?](#14-how-do-you-get-a-repository)
- [15: What is the EntityManager?](#15-what-is-the-entitymanager)
- [16: How do you save a new row?](#16-how-do-you-save-a-new-row)
- [17: What is the difference between create() and save()?](#17-what-is-the-difference-between-create-and-save)
- [18: How do you get all rows from a table?](#18-how-do-you-get-all-rows-from-a-table)
- [19: How do you get one row by its id?](#19-how-do-you-get-one-row-by-its-id)
- [20: What is the difference between find(), findOne() and findOneBy()?](#20-what-is-the-difference-between-find-findone-and-findoneby)
- [21: What is the difference between findOne() and findOneOrFail()?](#21-what-is-the-difference-between-findone-and-findoneorfail)
- [22: How do you filter rows with a where condition?](#22-how-do-you-filter-rows-with-a-where-condition)
- [23: What is FindOptionsWhere?](#23-what-is-findoptionswhere)
- [24: How do you sort results?](#24-how-do-you-sort-results)
- [25: How do you limit and page results?](#25-how-do-you-limit-and-page-results)
- [26: How do you update a row?](#26-how-do-you-update-a-row)
- [27: How do you delete a row?](#27-how-do-you-delete-a-row)
- [28: What is the difference between delete() and remove()?](#28-what-is-the-difference-between-delete-and-remove)
- [29: What does synchronize do?](#29-what-does-synchronize-do)
- [30: What is a migration?](#30-what-is-a-migration)
- [31: What are @CreateDateColumn and @UpdateDateColumn?](#31-what-are-createdatecolumn-and-updatedatecolumn)
- [32: What does the @Index decorator do?](#32-what-does-the-index-decorator-do)
- [33: What do nullable and default do in @Column?](#33-what-do-nullable-and-default-do-in-column)
- [34: What does @Unique do?](#34-what-does-unique-do)
- [35: What is the difference between count() and findAndCount()?](#35-what-is-the-difference-between-count-and-findandcount)
- [36: What are the common find operators?](#36-what-are-the-common-find-operators)
- [37: What is @ManyToOne?](#37-what-is-manytoone)
- [38: What is @OneToMany?](#38-what-is-onetomany)
- [39: What is a one-to-one relation?](#39-what-is-a-one-to-one-relation)
- [40: What is a many-to-many relation?](#40-what-is-a-many-to-many-relation)
- [41: What is a join table?](#41-what-is-a-join-table)
- [42: How do you load a relation?](#42-how-do-you-load-a-relation)
- [43: What is eager loading?](#43-what-is-eager-loading)
- [44: How do you run a raw SQL query?](#44-how-do-you-run-a-raw-sql-query)
- [45: What is the QueryBuilder?](#45-what-is-the-querybuilder)
- [46: How do you start a query builder?](#46-how-do-you-start-a-query-builder)
- [47: What is the difference between getOne(), getMany() and getRawMany()?](#47-what-is-the-difference-between-getone-getmany-and-getrawmany)
- [48: What is the @BeforeInsert listener?](#48-what-is-the-beforeinsert-listener)
- [49: How do you use a UUID as a primary key?](#49-how-do-you-use-a-uuid-as-a-primary-key)
- [50: How do you tell TypeORM which entities to load?](#50-how-do-you-tell-typeorm-which-entities-to-load)

### Moderate Questions (51-100)

- [51: How do you set the connection pool size?](#51-how-do-you-set-the-connection-pool-size)
- [52: How do you run migrations from the CLI?](#52-how-do-you-run-migrations-from-the-cli)
- [53: How do you generate a migration from entity changes?](#53-how-do-you-generate-a-migration-from-entity-changes)
- [54: How do you create an empty migration?](#54-how-do-you-create-an-empty-migration)
- [55: How do you revert the last migration?](#55-how-do-you-revert-the-last-migration)
- [56: How do you run migrations when the app starts?](#56-how-do-you-run-migrations-when-the-app-starts)
- [57: Why is synchronize risky in production?](#57-why-is-synchronize-risky-in-production)
- [58: How do you run a transaction with the DataSource?](#58-how-do-you-run-a-transaction-with-the-datasource)
- [59: Why must you use the manager passed to the transaction callback?](#59-why-must-you-use-the-manager-passed-to-the-transaction-callback)
- [60: How do you control a transaction with a QueryRunner?](#60-how-do-you-control-a-transaction-with-a-queryrunner)
- [61: How do you set the isolation level for a transaction?](#61-how-do-you-set-the-isolation-level-for-a-transaction)
- [62: How do you join a relation in a query builder?](#62-how-do-you-join-a-relation-in-a-query-builder)
- [63: How do you add parameters to a where clause?](#63-how-do-you-add-parameters-to-a-where-clause)
- [64: What is Brackets and when do you use it?](#64-what-is-brackets-and-when-do-you-use-it)
- [65: How do you select only some columns?](#65-how-do-you-select-only-some-columns)
- [66: How do you count rows that match a condition?](#66-how-do-you-count-rows-that-match-a-condition)
- [67: How do you do an upsert?](#67-how-do-you-do-an-upsert)
- [68: How do you increase a number column?](#68-how-do-you-increase-a-number-column)
- [69: How does soft delete work?](#69-how-does-soft-delete-work)
- [70: How do you load nested relations?](#70-how-do-you-load-nested-relations)
- [71: What does cascade do in a relation?](#71-what-does-cascade-do-in-a-relation)
- [72: What is the difference between cascade and onDelete CASCADE?](#72-what-is-the-difference-between-cascade-and-ondelete-cascade)
- [73: How do you create a self-referencing relation?](#73-how-do-you-create-a-self-referencing-relation)
- [74: What is EntitySchema?](#74-what-is-entityschema)
- [75: How do you write an entity subscriber?](#75-how-do-you-write-an-entity-subscriber)
- [76: What are entity listeners and how are they different from subscribers?](#76-what-are-entity-listeners-and-how-are-they-different-from-subscribers)
- [77: What is optimistic locking?](#77-what-is-optimistic-locking)
- [78: What is pessimistic locking?](#78-what-is-pessimistic-locking)
- [79: How do you turn on query logging?](#79-how-do-you-turn-on-query-logging)
- [80: How do you build a paged list with a total count?](#80-how-do-you-build-a-paged-list-with-a-total-count)
- [81: Why is a raw SQL query with user input dangerous?](#81-why-is-a-raw-sql-query-with-user-input-dangerous)
- [82: How do you handle a unique constraint error?](#82-how-do-you-handle-a-unique-constraint-error)
- [83: How do you handle EntityNotFoundError?](#83-how-do-you-handle-entitynotfounderror)
- [84: How do you define an enum column?](#84-how-do-you-define-an-enum-column)
- [85: How do you store JSON data?](#85-how-do-you-store-json-data)
- [86: What are simple-array and simple-json column types?](#86-what-are-simple-array-and-simple-json-column-types)
- [87: How do you connect with a connection string?](#87-how-do-you-connect-with-a-connection-string)
- [88: How do you use more than one database?](#88-how-do-you-use-more-than-one-database)
- [89: What is replication in TypeORM?](#89-what-is-replication-in-typeorm)
- [90: How do you define a column with a different name in the database?](#90-how-do-you-define-a-column-with-a-different-name-in-the-database)
- [91: How do you use the CLI to find your DataSource file?](#91-how-do-you-use-the-cli-to-find-your-datasource-file)
- [92: How do you write tests against a database?](#92-how-do-you-write-tests-against-a-database)
- [93: What is the difference between insert() and save()?](#93-what-is-the-difference-between-insert-and-save)
- [94: How do you use the EntityManager directly?](#94-how-do-you-use-the-entitymanager-directly)
- [95: What does relationLoadStrategy do?](#95-what-does-relationloadstrategy-do)
- [96: How do you use a custom naming strategy?](#96-how-do-you-use-a-custom-naming-strategy)
- [97: How do you store dates with a time zone?](#97-how-do-you-store-dates-with-a-time-zone)
- [98: How do you use an embedded object in an entity?](#98-how-do-you-use-an-embedded-object-in-an-entity)
- [99: How do you hide a column from normal reads?](#99-how-do-you-hide-a-column-from-normal-reads)
- [100: How do you handle a boolean that is used as a filter in a big table?](#100-how-do-you-handle-a-boolean-that-is-used-as-a-filter-in-a-big-table)

### Advanced Questions (101-150)

- [101: How do decorators and reflect-metadata work together in TypeORM?](#101-how-do-decorators-and-reflect-metadata-work-together-in-typeorm)
- [102: What is the difference between Active Record and Data Mapper in TypeORM?](#102-what-is-the-difference-between-active-record-and-data-mapper-in-typeorm)
- [103: What happens during initialize()?](#103-what-happens-during-initialize)
- [104: How does save() decide between an INSERT and an UPDATE?](#104-how-does-save-decide-between-an-insert-and-an-update)
- [105: How do you avoid the N+1 query problem?](#105-how-do-you-avoid-the-n1-query-problem)
- [106: When does relationLoadStrategy "query" help?](#106-when-does-relationloadstrategy-query-help)
- [107: How do you tune the connection pool for production?](#107-how-do-you-tune-the-connection-pool-for-production)
- [108: How do you keep work inside one transaction across many functions?](#108-how-do-you-keep-work-inside-one-transaction-across-many-functions)
- [109: What are the pitfalls of pessimistic locks?](#109-what-are-the-pitfalls-of-pessimistic-locks)
- [110: How does optimistic locking handle conflicts?](#110-how-does-optimistic-locking-handle-conflicts)
- [111: How do you write zero-downtime migrations?](#111-how-do-you-write-zero-downtime-migrations)
- [112: What should you check in a generated migration?](#112-what-should-you-check-in-a-generated-migration)
- [113: How do you find schema drift between entities and the database?](#113-how-do-you-find-schema-drift-between-entities-and-the-database)
- [114: How does replication mode work with a QueryRunner?](#114-how-does-replication-mode-work-with-a-queryrunner)
- [115: How do you safely accept sort and filter input from users?](#115-how-do-you-safely-accept-sort-and-filter-input-from-users)
- [116: What are the risks of Raw in a where clause?](#116-what-are-the-risks-of-raw-in-a-where-clause)
- [117: How do you insert many rows efficiently?](#117-how-do-you-insert-many-rows-efficiently)
- [118: How do you stream large result sets?](#118-how-do-you-stream-large-result-sets)
- [119: How do you build an audit log with subscribers?](#119-how-do-you-build-an-audit-log-with-subscribers)
- [120: How do you prevent eager loading from slowing down queries?](#120-how-do-you-prevent-eager-loading-from-slowing-down-queries)
- [121: How do you run a health check on the database?](#121-how-do-you-run-a-health-check-on-the-database)
- [122: How do you shut down the app cleanly?](#122-how-do-you-shut-down-the-app-cleanly)
- [123: How do you retry a transaction after a deadlock?](#123-how-do-you-retry-a-transaction-after-a-deadlock)
- [124: How do you find slow queries in TypeORM?](#124-how-do-you-find-slow-queries-in-typeorm)
- [125: How do you write a custom logger?](#125-how-do-you-write-a-custom-logger)
- [126: How do you use a subquery in a query builder?](#126-how-do-you-use-a-subquery-in-a-query-builder)
- [127: How do you query inside a JSON column?](#127-how-do-you-query-inside-a-json-column)
- [128: What is the difference between timestamp and timestamptz for an app?](#128-what-is-the-difference-between-timestamp-and-timestamptz-for-an-app)
- [129: How does single table inheritance work?](#129-how-does-single-table-inheritance-work)
- [130: What is a tree entity?](#130-what-is-a-tree-entity)
- [131: What is a view entity?](#131-what-is-a-view-entity)
- [132: How do you design a multi-tenant schema with TypeORM?](#132-how-do-you-design-a-multi-tenant-schema-with-typeorm)
- [133: How does the query cache work?](#133-how-does-the-query-cache-work)
- [134: How do you use TypeORM in a serverless function?](#134-how-do-you-use-typeorm-in-a-serverless-function)
- [135: What changed for findByIds in TypeORM 1.0?](#135-what-changed-for-findbyids-in-typeorm-10)
- [136: What is the stricter where handling in 1.0?](#136-what-is-the-stricter-where-handling-in-10)
- [137: What is a good way to find the SQL that TypeORM runs?](#137-what-is-a-good-way-to-find-the-sql-that-typeorm-runs)
- [138: When would you pick a query builder over find options?](#138-when-would-you-pick-a-query-builder-over-find-options)
- [139: How do you handle a race condition when two requests create the same row?](#139-how-do-you-handle-a-race-condition-when-two-requests-create-the-same-row)
- [140: How do you handle a bulk update where each row gets a different value?](#140-how-do-you-handle-a-bulk-update-where-each-row-gets-a-different-value)
- [141: How do you keep secrets out of entity responses?](#141-how-do-you-keep-secrets-out-of-entity-responses)
- [142: What are the pitfalls of changing a PostgreSQL enum in a migration?](#142-what-are-the-pitfalls-of-changing-a-postgresql-enum-in-a-migration)
- [143: How do you design indexes for a list page?](#143-how-do-you-design-indexes-for-a-list-page)
- [144: What is a partial index and how do you define one?](#144-what-is-a-partial-index-and-how-do-you-define-one)
- [145: How does TypeORM handle transactions that call other transactions?](#145-how-does-typeorm-handle-transactions-that-call-other-transactions)
- [146: Why can take and joins give the wrong page size?](#146-why-can-take-and-joins-give-the-wrong-page-size)
- [147: How do you test the migrations themselves?](#147-how-do-you-test-the-migrations-themselves)
- [148: How do you handle a transaction that holds a connection for a long time?](#148-how-do-you-handle-a-transaction-that-holds-a-connection-for-a-long-time)
- [149: How do you build a repository layer that is easy to test?](#149-how-do-you-build-a-repository-layer-that-is-easy-to-test)
- [150: When would you choose TypeORM over another Node.js ORM for a new project?](#150-when-would-you-choose-typeorm-over-another-nodejs-orm-for-a-new-project)

---

# Easy Questions (1-50)

## 1: What is TypeORM?

TypeORM is an object-relational mapper (ORM) for Node.js and TypeScript. It lets you describe your tables as classes (entities) and work with rows as objects. It supports several databases, including PostgreSQL, MySQL, MariaDB, SQLite, SQL Server, Oracle, CockroachDB and MongoDB. It also has a query builder for SQL that is hard to write with plain objects.

## 2: How do you install TypeORM?

Install the package, the `reflect-metadata` shim and the driver for your database. For PostgreSQL that is the `pg` package.

```bash
npm install typeorm reflect-metadata pg
```

TypeORM 1.x needs Node.js 20.19 or newer (or 22.13 or newer, or 24.11 or newer).

## 3: What is an entity in TypeORM?

An entity is a class that maps to a database table. Each property of the class maps to a column. Each instance of the class maps to one row. You mark the class with the `@Entity()` decorator so TypeORM knows about it.

## 4: How do you define a simple entity?

This example uses TypeScript decorators. Enable `experimentalDecorators` and `emitDecoratorMetadata` in your `tsconfig.json`.

```typescript
import { Entity, PrimaryGeneratedColumn, Column } from "typeorm";

@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  firstName: string;

  @Column({ unique: true })
  email: string;
}
```

## 5: What does the @Entity decorator do?

`@Entity()` marks a class as a table mapping. By default, the table name is based on the class name, so `User` maps to a table named `user`. You can pass a name to set the table name yourself, for example `@Entity("users")`. You can also pass an options object.

## 6: What does @PrimaryGeneratedColumn do?

It marks a property as the primary key and asks the database to generate its value. By default it creates an auto-increment integer. You can also ask for a UUID with `@PrimaryGeneratedColumn("uuid")`.

## 7: What does @Column do?

`@Column()` maps a property to a table column. TypeORM guesses the database type from the TypeScript type, such as `string` to a text type and `number` to an integer. You can set the type explicitly, for example `@Column("varchar", { length: 100 })` or `@Column({ type: "numeric", precision: 10, scale: 2 })`.

## 8: What is the difference between @Column and @PrimaryColumn?

Both map a property to a column. `@PrimaryColumn()` marks the column as the primary key, but it does not generate the value. You must set the value yourself before you save. `@PrimaryGeneratedColumn()` marks the primary key and lets the database generate the value.

## 9: What is a DataSource?

A DataSource holds the connection settings for one database. It owns the connection pool, the list of entities and the settings for migrations and logging. In TypeORM 1.x you create one DataSource per database and use it to get repositories, run queries and start transactions.

## 10: How do you create and connect a DataSource?

Create the DataSource with its options, then call `initialize()`. This example uses PostgreSQL.

```typescript
import "reflect-metadata";
import { DataSource } from "typeorm";
import { User } from "./entities/User";

export const AppDataSource = new DataSource({
  type: "postgres",
  host: "localhost",
  port: 5432,
  username: "app",
  password: "secret",
  database: "shop",
  entities: [User],
  synchronize: false,
  logging: false,
});

await AppDataSource.initialize();
```

## 11: What do initialize() and destroy() do?

`initialize()` connects to the database, loads the entity metadata and runs the migrations if you asked for that. It returns a promise that resolves to the DataSource. `destroy()` closes the connection pool. Call it when the app shuts down, so the process can exit cleanly.

## 12: What was the Connection API and what replaced it?

Older versions of TypeORM used a `Connection` class and `createConnection()`. Connection was deprecated in 0.3 and removed in 1.0. The DataSource class replaces it. You create it with `new DataSource(options)` and call `initialize()`. The `ConnectionOptions` type was renamed to `DataSourceOptions`.

## 13: What is a repository?

A repository is an object that gives you methods for one entity, such as `find`, `save`, `delete` and `count`. You get it from the DataSource, and each repository works with one entity class. The repository methods run SQL behind the scenes.

## 14: How do you get a repository?

Call `getRepository()` on the DataSource and pass the entity class.

```javascript
const userRepository = AppDataSource.getRepository(User);
```

## 15: What is the EntityManager?

The EntityManager works with any entity, not just one. It has the same methods as a repository, but you pass the entity class to each call. You can get it with `dataSource.manager`. Transactions give you a transactional EntityManager so that all of its calls run in the same transaction.

## 16: How do you save a new row?

Create an entity object, then pass it to `save()`. The method returns the saved object with generated values, such as the id, filled in.

```javascript
const user = userRepository.create({
  firstName: "Ana",
  email: "ana@example.com",
});
const saved = await userRepository.save(user);
console.log(saved.id);
```

## 17: What is the difference between create() and save()?

`create()` builds a new entity object from plain data. It does not write anything to the database. `save()` writes the entity to the database. It runs an INSERT when the entity is new and an UPDATE when the entity already has a primary key that exists.

## 18: How do you get all rows from a table?

Call `find()` with no options.

```javascript
const users = await userRepository.find();
```

## 19: How do you get one row by its id?

Use `findOneBy()` with a where object.

```javascript
const user = await userRepository.findOneBy({ id: 1 });
// user is null when no row matches
```

## 20: What is the difference between find(), findOne() and findOneBy()?

`find()` returns an array of all rows that match the options. `findOne()` takes an options object and returns the first matching row or `null`. `findOneBy()` takes only a where condition and returns the first match or `null`. Use `findOneBy()` for simple lookups because it is shorter.

## 21: What is the difference between findOne() and findOneOrFail()?

Both return the first matching row. `findOne()` returns `null` when nothing matches. `findOneOrFail()` throws an `EntityNotFoundError` when nothing matches. Use `findOneOrFail()` when a missing row is an error in your code.

## 22: How do you filter rows with a where condition?

Pass a `where` object with the column names as keys. Several keys in one object are joined with AND.

```javascript
const adults = await userRepository.find({
  where: { active: true, role: "admin" },
});
```

## 23: What is FindOptionsWhere?

It is the TypeScript type for the `where` object in find methods. It checks the column names and the value types against your entity. When you pass an array of objects to `where`, the conditions are joined with OR.

## 24: How do you sort results?

Use the `order` option with the column name and `"ASC"` or `"DESC"`.

```javascript
const newest = await userRepository.find({
  order: { createdAt: "DESC" },
});
```

## 25: How do you limit and page results?

Use `take` for the page size and `skip` for the offset.

```javascript
const page = 2;
const pageSize = 20;
const users = await userRepository.find({
  order: { id: "ASC" },
  take: pageSize,
  skip: (page - 1) * pageSize,
});
```

## 26: How do you update a row?

You can load the row, change its properties and call `save()`. You can also call `update()` with a criteria and an object of new values. The `update()` call runs one UPDATE and does not load the entity.

```javascript
await userRepository.update({ id: 1 }, { firstName: "Anna" });
```

## 27: How do you delete a row?

Call `delete()` with a criteria, or call `remove()` with an entity object.

```javascript
await userRepository.delete({ id: 1 });
```

## 28: What is the difference between delete() and remove()?

`delete()` runs a DELETE with a criteria. It does not load the rows first, and it does not run entity listeners or cascades. `remove()` takes an entity or an array of entities, and it runs listeners and cascade deletes. Use `remove()` when you need those behaviors.

## 29: What does synchronize do?

When `synchronize: true` is set, TypeORM compares your entities with the database schema on startup and changes the tables to match. This is handy for local development and tests. It can drop or change columns with data in them, so most teams turn it off in production and use migrations instead.

## 30: What is a migration?

A migration is a file that holds the schema change steps, with an `up` method to apply the change and a `down` method to undo it. Migrations are stored in order and TypeORM records which ones have run in a table. They let you change the database schema in a controlled way across all environments.

## 31: What are @CreateDateColumn and @UpdateDateColumn?

They fill a date column automatically. `@CreateDateColumn()` sets the value when the row is first inserted. `@UpdateDateColumn()` sets the value every time the row is updated. You do not have to set these values yourself.

```typescript
@CreateDateColumn()
createdAt: Date;

@UpdateDateColumn()
updatedAt: Date;
```

## 32: What does the @Index decorator do?

`@Index()` creates a database index on one or more columns. An index makes reads on those columns faster, but it slows down writes and uses more disk space. You can put it on a property or on the class with a list of column names.

## 33: What do nullable and default do in @Column?

`nullable: true` allows the column to hold `NULL`. By default, columns do not allow `NULL`. `default` sets the value the database uses when you do not give one.

```typescript
@Column({ nullable: true })
middleName: string;

@Column({ default: true })
active: boolean;
```

## 34: What does @Unique do?

`@Unique()` adds a unique constraint to the table. The database then rejects two rows with the same value in that column or set of columns. You can put it on a property with `unique: true` or on the class with a name and a list of columns.

## 35: What is the difference between count() and findAndCount()?

`count()` returns only the number of rows that match. `findAndCount()` returns a tuple with the rows for the current page and the total count. Use `findAndCount()` when you build a paged list and need the total for page links.

```javascript
const [users, total] = await userRepository.findAndCount({
  take: 10,
  skip: 0,
});
```

## 36: What are the common find operators?

Operators are functions that you put in a where value. `In([...])` matches any value in a list. `Like("%abc%")` does a SQL LIKE match. `ILike` does a case-insensitive match in PostgreSQL. `MoreThan(5)`, `LessThan(5)` and `Between(1, 10)` compare numbers and dates. `Not(value)` negates a value, and `IsNull()` checks for NULL. All of them come from the `typeorm` package.

```javascript
import { In, MoreThan } from "typeorm";

const users = await userRepository.find({
  where: { id: In([1, 2, 3]), age: MoreThan(18) },
});
```

## 37: What is @ManyToOne?

`@ManyToOne()` defines the side of a relation that holds the foreign key. Many rows in this table point to one row in another table. For example, many posts belong to one user. The column with the foreign key is created for you.

```typescript
@Entity()
export class Post {
  @PrimaryGeneratedColumn()
  id: number;

  @ManyToOne(() => User, (user) => user.posts)
  author: User;
}
```

## 38: What is @OneToMany?

`@OneToMany()` is the other side of a `@ManyToOne` relation. It does not create a column. It lets you read the related rows from the parent entity. It always needs an inverse side that points back with a `@ManyToOne`.

```typescript
@Entity()
export class User {
  // ...columns

  @OneToMany(() => Post, (post) => post.author)
  posts: Post[];
}
```

## 39: What is a one-to-one relation?

A one-to-one relation links one row to exactly one row in another table. You use `@OneToOne()` and add `@JoinColumn()` on the side that holds the foreign key. A common example is a user and a user profile.

## 40: What is a many-to-many relation?

A many-to-many relation links many rows on each side. For example, posts can have many tags and tags can be on many posts. You define it with `@ManyToMany()` on both sides and `@JoinTable()` on one side. TypeORM creates the join table for you.

## 41: What is a join table?

A join table is a table that stores the pairs of ids for a many-to-many relation. Its name and columns are set by `@JoinTable()`. TypeORM creates it during a migration or synchronize run. You do not write its entity class yourself.

## 42: How do you load a relation?

Pass the relation name in the `relations` option of a find call. TypeORM then runs the joins or extra queries and fills the property.

```javascript
const posts = await postRepository.find({
  relations: { author: true },
});
```

## 43: What is eager loading?

Eager loading means a relation is always loaded when you load the entity. You turn it on with `eager: true` on the relation decorator. It is easy to use, but it can load much more data than you need, so many teams prefer to load relations only when they ask for them.

```typescript
@ManyToOne(() => User, { eager: true })
author: User;
```

## 44: How do you run a raw SQL query?

Call `query()` on the DataSource. Pass the SQL string and an array of parameters. Use the placeholder style of your driver. PostgreSQL uses `$1`, `$2` and so on, while MySQL uses `?`.

```javascript
const rows = await AppDataSource.query(
  "SELECT id, email FROM users WHERE active = $1",
  [true],
);
```

## 45: What is the QueryBuilder?

The QueryBuilder is an object that builds SQL with method calls such as `select`, `where`, `leftJoin` and `orderBy`. It is useful when find options are not enough, for example for joins with conditions or complex filters. It keeps the values as parameters, which protects against SQL injection.

## 46: How do you start a query builder?

Call `createQueryBuilder()` on the repository and give it an alias for the main table.

```javascript
const users = await userRepository
  .createQueryBuilder("user")
  .where("user.active = :active", { active: true })
  .orderBy("user.id", "ASC")
  .getMany();
```

## 47: What is the difference between getOne(), getMany() and getRawMany()?

`getOne()` runs the query and returns one entity or `null`. `getMany()` returns an array of entities. `getRawMany()` returns plain objects with the selected columns and does not map them to entities. Use `getRawMany()` for totals and group-by results.

## 48: What is the @BeforeInsert listener?

It is a method decorator that runs before TypeORM inserts an entity. It is useful for small tasks such as lower-casing an email before it is saved. The method runs on the entity object, so it can change the values.

```typescript
@Entity()
export class User {
  @Column()
  email: string;

  @BeforeInsert()
  normalizeEmail() {
    this.email = this.email.trim().toLowerCase();
  }
}
```

## 49: How do you use a UUID as a primary key?

Use `@PrimaryGeneratedColumn("uuid")`. The database or TypeORM creates a new UUID for each new row. UUIDs are unique across tables and tools, so they are useful when ids come from more than one place.

## 50: How do you tell TypeORM which entities to load?

List the entity classes in the `entities` option of the DataSource. You can also pass a glob string such as `"dist/entities/*.js"`, which lets TypeORM load every matching file. A class that is not in the list is unknown to TypeORM, and calls for it fail with a metadata error.

# Moderate Questions (51-100)

## 51: How do you set the connection pool size?

For PostgreSQL, TypeORM passes the `extra` option to the `pg` Pool, so `max` sets the pool size. The default is 10 in `pg`.

```javascript
const AppDataSource = new DataSource({
  type: "postgres",
  url: process.env.DATABASE_URL,
  entities: [User],
  extra: {
    max: 10,
    idleTimeoutMillis: 30000,
  },
});
```

## 52: How do you run migrations from the CLI?

Use `migration:run` and point the CLI at the file that exports your DataSource with `-d`. This example uses the TypeScript build output.

```bash
npx typeorm migration:run -d ./dist/data-source.js
```

## 53: How do you generate a migration from entity changes?

Use `migration:generate` with a path. TypeORM compares the entities with the current database and writes the SQL needed to match them. Read the generated file before you run it, because the SQL can drop columns or rename them in a way you did not intend.

```bash
npx typeorm migration:generate ./src/migrations/AddUserPhone -d ./src/data-source.ts
```

## 54: How do you create an empty migration?

Use `migration:create` when you want to write the SQL by hand, for example to move data or add an index in a special way.

```bash
npx typeorm migration:create ./src/migrations/BackfillEmails
```

## 55: How do you revert the last migration?

Use `migration:revert`. It runs the `down` method of the last migration that was applied. Run it against a copy of the database before you rely on it in production.

```bash
npx typeorm migration:revert -d ./dist/data-source.js
```

## 56: How do you run migrations when the app starts?

Set `migrationsRun: true` in the DataSource options. TypeORM then applies all pending migrations during `initialize()`. Many teams prefer running migrations as a separate deploy step, because a failed migration should stop the deploy before the new code starts.

## 57: Why is synchronize risky in production?

With `synchronize: true`, TypeORM changes the schema to match the entity classes on every start. A rename looks like a drop and a create to TypeORM, so the data in that column is lost. A small change to a class can also cause a table rebuild. For production, keep `synchronize: false` and use migrations.

## 58: How do you run a transaction with the DataSource?

Call `dataSource.transaction()` with a callback. The callback gets a transactional EntityManager. If the callback throws, TypeORM rolls back. If it returns, TypeORM commits.

```javascript
await AppDataSource.transaction(async (manager) => {
  const from = await manager.findOneBy(Account, { id: fromId });
  const to = await manager.findOneBy(Account, { id: toId });
  from.balance -= amount;
  to.balance += amount;
  await manager.save([from, to]);
});
```

## 59: Why must you use the manager passed to the transaction callback?

The manager from the callback is tied to the transaction's connection. If you call `AppDataSource.getRepository(Account)` inside the callback, that query runs on another connection from the pool. It is outside the transaction, so it does not see the uncommitted changes and it is not rolled back.

## 60: How do you control a transaction with a QueryRunner?

Create a QueryRunner, connect it, start the transaction and then commit or roll back. Always release it in a `finally` block, so the connection goes back to the pool.

```javascript
const queryRunner = AppDataSource.createQueryRunner();
await queryRunner.connect();
await queryRunner.startTransaction();
try {
  await queryRunner.manager.save(User, { email: "a@example.com" });
  await queryRunner.commitTransaction();
} catch (err) {
  await queryRunner.rollbackTransaction();
  throw err;
} finally {
  await queryRunner.release();
}
```

## 61: How do you set the isolation level for a transaction?

Pass the level as the first argument to `transaction()`. The levels include `"READ UNCOMMITTED"`, `"READ COMMITTED"`, `"REPEATABLE READ"` and `"SERIALIZABLE"`. The exact list depends on the database.

```javascript
await AppDataSource.transaction("SERIALIZABLE", async (manager) => {
  // work that must see a consistent view
});
```

## 62: How do you join a relation in a query builder?

Use `leftJoinAndSelect` to join the relation and select its columns in one query. Use `leftJoin` when you only need the join for a filter.

```javascript
const posts = await postRepository
  .createQueryBuilder("post")
  .leftJoinAndSelect("post.author", "author")
  .where("author.active = :active", { active: true })
  .getMany();
```

## 63: How do you add parameters to a where clause?

Use a named parameter like `:name` in the string and pass the value in the second argument of `where` or `andWhere`. Never put user input into the string directly.

```javascript
const users = await userRepository
  .createQueryBuilder("user")
  .where("user.email = :email", { email: req.query.email })
  .andWhere("user.age > :minAge", { minAge: 18 })
  .getMany();
```

## 64: What is Brackets and when do you use it?

`Brackets` groups conditions with parentheses. You need it when you mix AND and OR, and the order matters.

```javascript
import { Brackets } from "typeorm";

const posts = await postRepository
  .createQueryBuilder("post")
  .where("post.published = :published", { published: true })
  .andWhere(
    new Brackets((qb) => {
      qb.where("post.title LIKE :q", { q: "%sql%" }).orWhere(
        "post.body LIKE :q",
        { q: "%sql%" },
      );
    }),
  )
  .getMany();
```

## 65: How do you select only some columns?

Use the `select` option in a find call. Only the listed columns are read. You can also use `select()` or `addSelect()` in a query builder.

```javascript
const users = await userRepository.find({
  select: { id: true, email: true },
});
```

## 66: How do you count rows that match a condition?

Use `count()` with a `where` option. It runs a COUNT query and does not load the rows.

```javascript
const activeCount = await userRepository.count({
  where: { active: true },
});
```

## 67: How do you do an upsert?

Use `upsert()` with the rows and the column names of the unique key. TypeORM runs an INSERT ... ON CONFLICT (PostgreSQL) or the equivalent for your database.

```javascript
await userRepository.upsert(
  { email: "ana@example.com", firstName: "Ana" },
  { conflictPaths: ["email"] },
);
```

## 68: How do you increase a number column?

Use `increment()` or `decrement()`. They run one UPDATE that adds or subtracts the value in the database. This avoids a race condition that you can get when you read the value, add to it and save it.

```javascript
await productRepository.increment({ id: 7 }, "stock", 1);
```

## 69: How does soft delete work?

Add a column with `@DeleteDateColumn()`. When you call `softDelete()` or `softRemove()`, TypeORM sets the date instead of deleting the row. Normal find calls skip the soft-deleted rows. Use `withDeleted: true` to include them, and `restore()` to bring a row back.

```typescript
@DeleteDateColumn()
deletedAt: Date;
```

```javascript
await userRepository.softDelete({ id: 3 });
const all = await userRepository.find({ withDeleted: true });
```

## 70: How do you load nested relations?

Pass an object with the nested names in the `relations` option. You can also use a dot string in the query builder.

```javascript
const posts = await postRepository.find({
  relations: { author: { company: true }, comments: true },
});
```

## 71: What does cascade do in a relation?

`cascade: true` tells TypeORM to save or remove the related entities when you save or remove the parent. You can limit it to `["insert", "update"]`. Cascade is handy for saving a parent with new children in one call. It does not change the database schema.

```typescript
@OneToMany(() => Comment, (comment) => comment.post, { cascade: ["insert", "update"] })
comments: Comment[];
```

## 72: What is the difference between cascade and onDelete CASCADE?

`cascade` is done by TypeORM in your code, and it runs when you call `save()` or `remove()`. `onDelete: "CASCADE"` is a foreign key rule in the database, and it runs for any delete, even one made outside TypeORM. Use the database rule when you need the data to stay consistent no matter which tool changes it.

## 73: How do you create a self-referencing relation?

Point a `@ManyToOne` relation back to the same entity. A common example is a category with a parent category. The inverse side is a `@OneToMany` on the same class.

```typescript
@Entity()
export class Category {
  @PrimaryGeneratedColumn()
  id: number;

  @ManyToOne(() => Category, (category) => category.children, {
    nullable: true,
  })
  parent: Category | null;

  @OneToMany(() => Category, (category) => category.parent)
  children: Category[];
}
```

## 74: What is EntitySchema?

`EntitySchema` lets you define an entity with a plain object instead of decorators. It is useful in plain JavaScript projects, because JavaScript does not have decorators in the same form. The schema is then passed to the `entities` option like a class.

```javascript
import { EntitySchema } from "typeorm";

export const Product = new EntitySchema({
  name: "Product",
  columns: {
    id: { type: Number, primary: true, generated: true },
    name: { type: String },
    price: { type: "numeric", precision: 10, scale: 2 },
  },
});
```

## 75: How do you write an entity subscriber?

A subscriber is a class that implements `EntitySubscriberInterface`. It has hooks such as `afterInsert` and `beforeUpdate`. Register it with the `subscribers` option of the DataSource.

```javascript
export class UserSubscriber {
  listenTo() {
    return User;
  }

  afterInsert(event) {
    console.log("User created", event.entity.id);
  }
}
```

## 76: What are entity listeners and how are they different from subscribers?

Listeners are methods on the entity class, marked with decorators such as `@BeforeInsert` or `@AfterLoad`. Subscribers are separate classes that see events for one or many entities. Use listeners for logic that belongs to one entity. Use subscribers for logic shared across entities, such as audit logs.

## 77: What is optimistic locking?

Add a `@VersionColumn()` to the entity. TypeORM increments the number on each update and checks that the version you read is still the current one. If another request changed the row first, the update fails with an `OptimisticLockVersionMismatchError`.

```typescript
@VersionColumn()
version: number;
```

## 78: What is pessimistic locking?

Pessimistic locking locks the row in the database until the transaction ends. You use `setLock("pessimistic_write")` in a query builder inside a transaction. Other transactions that want the row wait for the lock.

```javascript
await AppDataSource.transaction(async (manager) => {
  const account = await manager
    .createQueryBuilder(Account, "account")
    .setLock("pessimistic_write")
    .where("account.id = :id", { id: 1 })
    .getOne();
  account.balance -= 10;
  await manager.save(account);
});
```

## 79: How do you turn on query logging?

Set the `logging` option. Use `true` for all queries, or an array such as `["query", "error", "schema"]`. You can also pass `maxQueryExecutionTime` to log slow queries.

```javascript
const AppDataSource = new DataSource({
  type: "postgres",
  url: process.env.DATABASE_URL,
  entities: [User],
  logging: ["query", "error"],
  maxQueryExecutionTime: 500,
});
```

## 80: How do you build a paged list with a total count?

Use `findAndCount()` with `take` and `skip`. Return the rows and the total together so the client can show page numbers.

```javascript
async function listUsers(page, pageSize) {
  const [items, total] = await userRepository.findAndCount({
    order: { id: "ASC" },
    take: pageSize,
    skip: (page - 1) * pageSize,
  });
  return { items, total, pages: Math.ceil(total / pageSize) };
}
```

## 81: Why is a raw SQL query with user input dangerous?

If you build the SQL string with template literals or string concatenation, a user can change the query. This is SQL injection. Always pass user values as parameters.

```javascript
// Unsafe
await AppDataSource.query(`SELECT * FROM users WHERE email = '${email}'`);

// Safe
await AppDataSource.query("SELECT * FROM users WHERE email = $1", [email]);
```

## 82: How do you handle a unique constraint error?

The driver throws a `QueryFailedError` that holds the database error. In PostgreSQL, the code for a unique violation is `23505`. You can check it and return a clear message to the client.

```javascript
import { QueryFailedError } from "typeorm";

try {
  await userRepository.save(user);
} catch (err) {
  if (err instanceof QueryFailedError && err.driverError.code === "23505") {
    throw new Error("Email is already in use");
  }
  throw err;
}
```

## 83: How do you handle EntityNotFoundError?

Catch the error from `findOneOrFail()` and map it to the right response. Check the class with `instanceof`, so other errors still bubble up.

```javascript
import { EntityNotFoundError } from "typeorm";

try {
  const user = await userRepository.findOneOrFail({ where: { id } });
  return user;
} catch (err) {
  if (err instanceof EntityNotFoundError) return null;
  throw err;
}
```

## 84: How do you define an enum column?

Use `enum` with a TypeScript enum or an array of strings. On PostgreSQL, TypeORM creates a database enum type.

```typescript
export enum Role {
  Admin = "admin",
  Member = "member",
}

@Column({ type: "enum", enum: Role, default: Role.Member })
role: Role;
```

## 85: How do you store JSON data?

Use a `jsonb` column on PostgreSQL or `json` on MySQL. TypeORM reads and writes it as a JavaScript object. For PostgreSQL, `jsonb` is usually the better choice because it can be indexed and queried.

```typescript
@Column({ type: "jsonb", nullable: true })
settings: Record<string, unknown> | null;
```

## 86: What are simple-array and simple-json column types?

`simple-array` stores an array of strings as one comma-separated text column. `simple-json` stores any value as a JSON string in a text column. They work in every database, including SQLite. They are not good for searching, so use a real table or a `jsonb` column when you need queries on the values.

## 87: How do you connect with a connection string?

Pass the `url` option. TypeORM reads the driver details from the URL, but you still set `type` and any extra options yourself.

```javascript
const AppDataSource = new DataSource({
  type: "postgres",
  url: process.env.DATABASE_URL,
  entities: [User],
  synchronize: false,
});
```

## 88: How do you use more than one database?

Create one DataSource for each database. Give each one its own entity list and migrations folder. Get repositories from the DataSource that owns the entity. Do not share one entity class between two DataSources unless both databases have the same table.

## 89: What is replication in TypeORM?

Replication lets you send writes to a master database and reads to one or more replicas. You set the `replication` option with a `master` config and a `slaves` list. For a single read or write, you can create a QueryRunner with `createQueryRunner("master")` to force a master read.

## 90: How do you define a column with a different name in the database?

Pass the `name` option to `@Column()`. The property keeps its name in TypeScript, and the database column has the name you set.

```typescript
@Column({ name: "first_name" })
firstName: string;
```

## 91: How do you use the CLI to find your DataSource file?

The CLI loads the file you give with `-d` and reads the default export or the named export that is a DataSource. The file must export the DataSource object, not a function that makes one. Keep this file separate from your app startup code if your app has side effects on import.

## 92: How do you write tests against a database?

Use a real database in a container, or use SQLite in memory with the `better-sqlite3` driver for fast tests. Create a separate DataSource in each test file, call `initialize()` before the tests and `destroy()` after them. SQLite does not support every type or query that PostgreSQL does, so run the main tests on the same database as production.

```javascript
import { DataSource } from "typeorm";

const TestDataSource = new DataSource({
  type: "better-sqlite3",
  database: ":memory:",
  entities: [User],
  synchronize: true,
});
```

## 93: What is the difference between insert() and save()?

`insert()` runs one INSERT and does not check whether the row exists. It does not run cascades or listeners. `save()` first loads the row by its primary key. It runs an INSERT if the row is missing and an UPDATE if it exists, and it runs listeners and cascades. Use `insert()` for bulk loads where you know the rows are new.

## 94: How do you use the EntityManager directly?

Use `dataSource.manager`, or the manager from a transaction. It has the same methods as a repository, but each call takes the entity class as the first argument.

```javascript
const user = await AppDataSource.manager.findOneBy(User, { id: 1 });
```

## 95: What does relationLoadStrategy do?

It sets how TypeORM loads relations in a find call. `"join"` uses one query with joins. `"query"` runs a separate query for each relation and joins the results in code. The default is `"join"`. Use `"query"` when a join creates too many rows or when you use `take` with joins and want simpler SQL.

```javascript
const posts = await postRepository.find({
  relations: { author: true },
  relationLoadStrategy: "query",
});
```

## 96: How do you use a custom naming strategy?

Create a class that extends `DefaultNamingStrategy` and override the methods you need, such as `tableName` or `columnName`. Pass an instance to the `namingStrategy` option. This is how teams switch the whole project to snake_case names.

```javascript
import { DefaultNamingStrategy } from "typeorm";

class SnakeNamingStrategy extends DefaultNamingStrategy {
  columnName(propertyName, customName, embeddedPrefixes) {
    return (
      customName ?? propertyName.replace(/[A-Z]/g, (c) => "_" + c.toLowerCase())
    );
  }
}
```

## 97: How do you store dates with a time zone?

Use `timestamptz` in PostgreSQL. It stores the time as UTC and converts it on read. A `timestamp` column without a time zone stores the value as it is, which causes bugs when servers run in different zones. Set the column type in `@Column({ type: "timestamptz" })`.

## 98: How do you use an embedded object in an entity?

Use a class with columns and put it on the entity with `@Column(() => Address)`. Its columns become part of the same table, and the property names are prefixed with the parent property name.

```typescript
export class Address {
  @Column()
  street: string;

  @Column()
  city: string;
}

@Entity()
export class Customer {
  @PrimaryGeneratedColumn()
  id: number;

  @Column(() => Address)
  address: Address;
}
```

## 99: How do you hide a column from normal reads?

Set `select: false` on the column. The column is then left out of find results unless you add it with the `select` option. This is useful for password hashes.

```typescript
@Column({ select: false })
passwordHash: string;
```

```javascript
const user = await userRepository.findOne({
  where: { id: 1 },
  select: { id: true, email: true, passwordHash: true },
});
```

## 100: How do you handle a boolean that is used as a filter in a big table?

Add an index on the column with `@Index()`. A plain index on a boolean is often not very selective, so a partial index may be better. In PostgreSQL, you can add a `where` condition to the index in the migration, for example to index only the rows where `active = true`.

# Advanced Questions (101-150)

## 101: How do decorators and reflect-metadata work together in TypeORM?

Decorators run when the class is defined and store metadata in a global registry. TypeScript emits the property types when `emitDecoratorMetadata` is on, and `reflect-metadata` makes them readable at runtime. When you call `initialize()`, TypeORM reads that registry and builds the entity metadata. If the `reflect-metadata` import is missing, the types can be wrong and the mapping fails in subtle ways.

## 102: What is the difference between Active Record and Data Mapper in TypeORM?

In Active Record, the entity class has methods such as `save()` and `find()` and knows how to store itself. In Data Mapper, the entity is a plain class and a repository or manager does the work. TypeORM supports both. The repository style is Data Mapper, and a class that extends `BaseEntity` gives you the Active Record style. Data Mapper is easier to test, because the entity does not depend on a live connection.

## 103: What happens during initialize()?

TypeORM loads the entity metadata from the decorators and the `entities` list, and it checks the relations. It then opens the connection pool and runs the driver setup. If `migrationsRun` is set, it runs pending migrations. If `synchronize` is set, it compares the schema and changes it. Errors in the metadata, such as a missing inverse side or a bad type, show up here, not at the first query.

## 104: How does save() decide between an INSERT and an UPDATE?

`save()` reads the primary key of the entity. If the key is missing, it inserts. If the key is present, it loads the current row from the database, compares the properties with the values you passed, and runs an UPDATE only for the changed columns. This loads extra data, so `update()` or a query builder update is faster when you already know the change.

## 105: How do you avoid the N+1 query problem?

N+1 happens when you load a list and then run one query per row to load a relation. Load the relation with the list query by using `relations`, or with a `leftJoinAndSelect` in a query builder. For a list of ids, use `In()` to fetch all related rows in one query and then group them in code.

```javascript
const posts = await postRepository.find({
  take: 20,
  relations: { author: true },
});
```

## 106: When does relationLoadStrategy "query" help?

With `"join"`, a list of parents with many children can produce a row for every child, and the parent data repeats. TypeORM then has to group the rows. With `"query"`, TypeORM runs one query for the parents and one query for each relation with an IN list. This can be faster for large one-to-many lists because the parent rows are not repeated. Measure both on your data.

## 107: How do you tune the connection pool for production?

Pick the pool size from the database limit and the number of app instances. The total of all pools must stay under the database's connection limit. For PostgreSQL, set `extra.max` and `extra.idleTimeoutMillis`, and handle the timeouts on the app side. A pool that is too big slows the database down, because every open connection uses memory and CPU. A pool that is too small makes requests wait for a free connection.

## 108: How do you keep work inside one transaction across many functions?

Pass the transactional EntityManager as a parameter to every function that runs queries. Avoid using the global DataSource inside those functions, because those calls use other connections. Some teams use `AsyncLocalStorage` to store the manager for the request, so code deep in the call stack can get it without passing it on every call. That works, but it hides the dependency, so test it well.

## 109: What are the pitfalls of pessimistic locks?

A lock must be taken inside a transaction, or it is released at once. Locks can cause deadlocks when two transactions lock rows in a different order, so always lock rows in the same order. Keep transactions short, because a long lock blocks other requests and can exhaust the pool. Use `setLock("pessimistic_write", ...)` only on the rows you need, and add a lock timeout in the database.

## 110: How does optimistic locking handle conflicts?

The `@VersionColumn` value is part of the WHERE clause of the UPDATE. If another request changed the row first, the UPDATE matches no row and TypeORM throws `OptimisticLockVersionMismatchError`. The app should reload the row, show the user the new state or merge the change, and try again. This works well for forms where conflicts are rare and locks would slow every request.

## 111: How do you write zero-downtime migrations?

Use the expand and contract pattern. First add the new column or table as nullable, deploy code that writes to both the old and new fields, and backfill the data in a batch job. Then switch the reads, and drop the old column in a later release. Avoid steps that lock big tables in one go, such as adding a non-null column with a default on a large table in older PostgreSQL versions.

## 112: What should you check in a generated migration?

Read the SQL for drops and renames. TypeORM can read a rename as a drop and a create, which deletes data. Check the indexes and foreign keys, because they can lock tables while they are built. Check the `down` method too, since it is used for reverts. Run the migration on a copy of production data before you deploy it.

## 113: How do you find schema drift between entities and the database?

Run the migration generator in a clean environment. If it produces changes when no entity changed, the database differs from the entities. Common causes are manual changes in the database, a second app that uses the same tables, or a naming strategy that changed. Fix the drift with a migration that matches the real state, not by turning on synchronize.

## 114: How does replication mode work with a QueryRunner?

`createQueryRunner(mode)` takes `"master"` or `"slave"`. TypeORM sends reads to a replica by default, and writes to the master. Transactions always use the master. For a read that must see a write just made, create the QueryRunner with `"master"`, because a replica can lag behind the master.

## 115: How do you safely accept sort and filter input from users?

Do not pass the user's string straight into `order` or into a raw `where`. Map the allowed sort names to a whitelist of columns and directions, and reject anything else. Put filter values in parameters. The find options check column names against the entity, but raw SQL pieces are not checked, so keep them in the code and not in the request.

```javascript
const sortable = { createdAt: true, email: true };
const field = sortable[req.query.sort] ? req.query.sort : "createdAt";
const dir = req.query.dir === "asc" ? "ASC" : "DESC";
const users = await userRepository.find({ order: { [field]: dir } });
```

## 116: What are the risks of Raw in a where clause?

`Raw` puts the text you give directly into the SQL. It is safe only when the text is fixed in your code. If you build the text from user input, you get SQL injection. `Raw` also skips the type checks that normal where values get. Keep `Raw` for fixed SQL expressions, and put the values in parameters.

## 117: How do you insert many rows efficiently?

Use `insert()` with an array of rows, and split very large arrays into chunks, such as 500 or 1000 rows per statement. A single huge statement can exceed the parameter limit of the driver. Run the chunks in one transaction if you need all-or-nothing behavior. For very large loads, use the database bulk tools outside TypeORM.

```javascript
async function insertInChunks(rows, size = 500) {
  for (let i = 0; i < rows.length; i += size) {
    await userRepository.insert(rows.slice(i, i + size));
  }
}
```

## 118: How do you stream large result sets?

Use `stream()` on a query builder. It returns a readable stream of raw rows, so you do not hold the whole result in memory. Process rows as they arrive and close the stream when you are done. Streams keep a database connection busy until they finish, so do not do slow network work for each row while the stream is open.

## 119: How do you build an audit log with subscribers?

Write a subscriber that listens to `afterInsert`, `afterUpdate` and `afterRemove`. In each hook, write a row to an audit table with the entity name, the id and the changed values. Run the audit write on the same manager as the event, which is `event.manager`, so it is part of the same transaction. If the audit write fails, the business change rolls back, which is usually what you want.

## 120: How do you prevent eager loading from slowing down queries?

Turn off `eager` on relations that are not needed on every read. Load the relation only where it is used. Check the SQL that runs with `getQuery()` or the logger, so you can see every join and extra query. A list endpoint that loads the author of each post for no reason is a common source of slow queries.

## 121: How do you run a health check on the database?

Check `dataSource.isInitialized` and run a tiny query such as `SELECT 1`. Use a short timeout so a stuck database does not hang the health endpoint. Return an error status when the query fails, so the load balancer can take the instance out of rotation.

```javascript
app.get("/health", async (req, res) => {
  try {
    await AppDataSource.query("SELECT 1");
    res.json({ status: "ok" });
  } catch (err) {
    res.status(503).json({ status: "down" });
  }
});
```

## 122: How do you shut down the app cleanly?

Stop accepting new requests, wait for the running requests to finish, and then call `dataSource.destroy()`. Handle `SIGTERM` for container stops. If you call `destroy()` while queries are still running, those queries can fail. Set a time limit for the shutdown, so the process still exits if a request hangs.

```javascript
process.on("SIGTERM", async () => {
  server.close();
  await AppDataSource.destroy();
  process.exit(0);
});
```

## 123: How do you retry a transaction after a deadlock?

Check the database error code. In PostgreSQL, deadlocks use `40P01` and serialization failures use `40001`. Retry the whole transaction callback a few times with a short random delay. Do not retry only the failing query, because the earlier steps in the transaction are already rolled back.

```javascript
async function withRetry(fn, attempts = 3) {
  for (let i = 1; ; i++) {
    try {
      return await AppDataSource.transaction(fn);
    } catch (err) {
      const retryable =
        err.driverError && ["40P01", "40001"].includes(err.driverError.code);
      if (!retryable || i >= attempts) throw err;
      await new Promise((r) => setTimeout(r, 50 * i));
    }
  }
}
```

## 124: How do you find slow queries in TypeORM?

Set `maxQueryExecutionTime` so TypeORM logs queries over the limit. For more control, write a custom logger that implements the `Logger` interface and send the events to your monitoring tool. Also check the database's own slow query log, because it shows the plan and the time spent waiting on locks.

## 125: How do you write a custom logger?

Create a class with the `Logger` methods, such as `logQuery`, `logQueryError` and `logQuerySlow`. Pass an instance to the `logger` option of the DataSource. The methods get the SQL and the parameters, so you can add the request id and send the data to a log service. Remove the parameter values from logs when they hold personal data.

## 126: How do you use a subquery in a query builder?

Build the inner query with a new query builder and call `getQuery()` on it. Use the text in a `where` clause with `IN` or `EXISTS`, and set the parameters of the inner query on the outer one with `setParameters()`.

```javascript
const sub = postRepository
  .createQueryBuilder("p")
  .select("p.authorId")
  .where("p.published = :pub", { pub: true });

const users = await userRepository
  .createQueryBuilder("u")
  .where(`u.id IN (${sub.getQuery()})`)
  .setParameters({ pub: true })
  .getMany();
```

## 127: How do you query inside a JSON column?

On PostgreSQL, use the `->>` operator in a raw where clause with a parameter for the value. Add a GIN index on the `jsonb` column if the queries are common. Keep the JSON paths fixed in your code, and pass the values as parameters.

```javascript
const users = await userRepository
  .createQueryBuilder("u")
  .where("u.settings ->> 'theme' = :theme", { theme: "dark" })
  .getMany();
```

## 128: What is the difference between timestamp and timestamptz for an app?

`timestamptz` stores an absolute point in time. PostgreSQL converts the input to UTC and returns it in the session time zone. `timestamp` stores the wall-clock value without any zone, so a date saved on one server can read back wrong on another. For most apps, use `timestamptz` and keep the app in UTC.

## 129: How does single table inheritance work?

Use `@TableInheritance({ column: { type: "varchar", name: "type" } })` on the base class and `@ChildEntity("name")` on each child. All children share one table, and the discriminator column tells TypeORM which class to build. The columns of every child are in the table, so children must allow `NULL` for columns that only some of them use.

## 130: What is a tree entity?

A tree entity stores hierarchy data, such as categories. You mark it with `@Tree()` and a strategy. The closure table strategy keeps a second table with every ancestor and descendant pair, which makes reads fast. The materialized path strategy stores the path as text. Choose based on how often the tree changes and how often you read whole branches.

## 131: What is a view entity?

`@ViewEntity()` maps a class to a database view. You give it a query with `expression`, and TypeORM reads from the view like a table. Views are read-only in practice, so use them for reports and joins that you read often. The view must be created in a migration, and TypeORM does not write the query for you.

## 132: How do you design a multi-tenant schema with TypeORM?

There are three common designs. One database per tenant is the most isolated and the most work to run. One schema per tenant uses the same database and a different schema name per tenant. A shared table with a tenant id column is the cheapest. With the shared table, add the tenant id to every query and to a composite index, and test that a query cannot read another tenant's rows.

## 133: How does the query cache work?

Set the `cache` option on the DataSource or pass `cache` to a find call. TypeORM stores the result of the query in a cache, such as the database table or Redis. The cache has to be cleared when data changes, or it must expire after a time limit. Caching the wrong queries can serve stale data, so cache only data that can be a little old.

## 134: How do you use TypeORM in a serverless function?

Create the DataSource once outside the handler, so warm invocations reuse the connection. Keep the pool small, because each instance has its own pool and many instances can exhaust the database. Use a connection pooler such as PgBouncer in front of PostgreSQL. Call `destroy()` only when the platform shuts the instance down.

```javascript
let dataSource;

export async function handler(event) {
  if (!dataSource || !dataSource.isInitialized) {
    dataSource = await new DataSource(options).initialize();
  }
  return dataSource.getRepository(User).findOneBy({ id: event.id });
}
```

## 135: What changed for findByIds in TypeORM 1.0?

The `findByIds` and `findOneById` methods were removed in 1.0. Use `find()` or `findBy()` with an `In()` operator instead. This is one of the changes that the 1.0 codemod can miss when the code has no type annotations, so search for the old names after the upgrade.

```javascript
const users = await userRepository.findBy({ id: In([1, 2, 3]) });
```

## 136: What is the stricter where handling in 1.0?

In 0.3, some invalid values in a where object were ignored, and a filter could match more rows than you meant. In 1.0, these invalid values throw an error. This is a behavior change, not a compile error, so tests with bad data may start failing. Review the places where you pass `undefined` or empty objects to a where clause, because those can now fail or match a different set.

## 137: What is a good way to find the SQL that TypeORM runs?

Use `getQuery()` on a query builder to see the SQL without running it. Use the `logging` option to log every statement with its parameters during a test. For production, look at the slow query log of the database and the `EXPLAIN ANALYZE` output for the same SQL. Do not log parameters that hold secrets.

## 138: When would you pick a query builder over find options?

Find options are short and safe for simple filters, sorts and relations. Use the query builder when you need joins with conditions, subqueries, grouping, aggregates, or a custom select. Use a raw query for database features that TypeORM does not wrap, but keep the values in parameters. Mixing styles in one module is fine when each piece is easy to read.

## 139: How do you handle a race condition when two requests create the same row?

Add a unique constraint in the database, because a check in code is not enough. When the insert fails with a unique violation, read the existing row and return it, or return a conflict error. Do not rely on a `findOneBy()` followed by a `save()`, since another request can insert between the two calls.

## 140: How do you handle a bulk update where each row gets a different value?

Doing one UPDATE per row is slow. Use an UPDATE ... FROM with a VALUES list in PostgreSQL, or a raw query that updates from a temporary table. Pass the values as parameters, and split the work into batches. Run the batches in a transaction if the change must be all-or-nothing.

## 141: How do you keep secrets out of entity responses?

Use `select: false` on secret columns, such as password hashes and tokens. Do not return entities straight from the API. Map them to a response object or use a serializer such as `class-transformer` with `@Exclude()`. This protects you from new columns that appear in the entity later.

## 142: What are the pitfalls of changing a PostgreSQL enum in a migration?

PostgreSQL enums are types, and TypeORM creates and changes them in migrations. Removing a value is not supported directly, so you must create a new type, convert the column and drop the old type. Adding a value inside a transaction has limits in older PostgreSQL versions. For data that changes often, a text column with a check constraint or a lookup table can be easier to change.

## 143: How do you design indexes for a list page?

Look at the where and order clauses together. A composite index on the filter columns followed by the sort column is often the best fit for the query. Use `@Index(["tenantId", "createdAt"])` on the class. Check the plan with `EXPLAIN ANALYZE`, because a good index for one query can be ignored by the planner for another.

## 144: What is a partial index and how do you define one?

A partial index covers only the rows that match a condition. It is smaller and faster for queries that always use that condition. In TypeORM, you can pass a `where` option to `@Index()` for PostgreSQL. The index is created by the migration. Check that the query uses the same condition, or the planner will skip the index.

## 145: How does TypeORM handle transactions that call other transactions?

A call to `transaction()` on the global DataSource inside another transaction starts a new connection and a new transaction, so it does not share the outer work. Pass the outer manager into the inner function instead, and use it there. That keeps all the work in one transaction, which is usually what you want.

## 146: Why can take and joins give the wrong page size?

When you join a one-to-many relation and use `take`, the row count from the join is not the same as the number of parent rows. TypeORM handles this for `find()` by running a distinct subquery for the parent ids first. A raw query with `LIMIT` on the joined rows returns fewer parents than you expect. Use `find()` with `take` or `getManyAndCount()` for paging with joins, and check the results with a test that has more children than the page size.

## 147: How do you test the migrations themselves?

Run the migrations on an empty database in a test container, then run the `down` methods back to the start. Check that the schema after `up` matches the entities by generating a migration and expecting it to be empty. Also run the migrations on a copy of production data to catch long-running changes and type conversions that fail on real values.

## 148: How do you handle a transaction that holds a connection for a long time?

A long transaction holds a pool connection and can block other rows. Move slow work, such as calling an external API, out of the transaction. Load the data you need first, do the work outside, and open a short transaction to write the result. Set a statement timeout in the database to stop queries that run too long.

## 149: How do you build a repository layer that is easy to test?

Keep the TypeORM calls in repository classes or functions that take a DataSource or manager as a parameter. The service code calls those functions and does not import the DataSource directly. In tests, pass a DataSource that uses SQLite or a test container. This keeps the business logic separate and makes the database easy to replace.

## 150: When would you choose TypeORM over another Node.js ORM for a new project?

TypeORM fits a project that uses TypeScript decorators, wants the Data Mapper style, and needs many database types or the entity model. Prisma is a good choice when you want a generated typed client and a schema file. Sequelize is a good fit for a large existing project already built on it. Pick the tool your team can operate, measure the query patterns early, and keep raw SQL available for the hard cases.
