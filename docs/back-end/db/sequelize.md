# Sequelize Interview Questions and Answers

_Last updated: December 2, 2026_

This file has 180 Sequelize interview questions and answers: 60 easy, 60 moderate and 60 advanced. The answers target Sequelize v6 (the `sequelize` package, 6.37.x), which is the current stable line. Sequelize v7 (`@sequelize/core`) is still in alpha, so it is only mentioned where the differences matter.

## Table of Contents

- [Easy Questions (1-60)](#easy-questions-1-60)
- [Moderate Questions (61-120)](#moderate-questions-61-120)
- [Advanced Questions (121-180)](#advanced-questions-121-180)

### Easy Questions (1-60)

- [1: What is Sequelize?](#1-what-is-sequelize)
- [2: How do you install Sequelize?](#2-how-do-you-install-sequelize)
- [3: How do you connect to a database with Sequelize?](#3-how-do-you-connect-to-a-database-with-sequelize)
- [4: How do you check that the connection works?](#4-how-do-you-check-that-the-connection-works)
- [5: What is a model in Sequelize?](#5-what-is-a-model-in-sequelize)
- [6: What are the two ways to define a model?](#6-what-are-the-two-ways-to-define-a-model)
- [7: What is DataTypes and which types are used most?](#7-what-is-datatypes-and-which-types-are-used-most)
- [8: What columns does Sequelize add to a model by default?](#8-what-columns-does-sequelize-add-to-a-model-by-default)
- [9: How does Sequelize pick the table name?](#9-how-does-sequelize-pick-the-table-name)
- [10: What does sync() do?](#10-what-does-sync-do)
- [11: How do you insert a row?](#11-how-do-you-insert-a-row)
- [12: What is the difference between build() and create()?](#12-what-is-the-difference-between-build-and-create)
- [13: How do you get all rows from a table?](#13-how-do-you-get-all-rows-from-a-table)
- [14: What is the difference between findOne(), findByPk() and findAll()?](#14-what-is-the-difference-between-findone-findbypk-and-findall)
- [15: How do you filter rows with where?](#15-how-do-you-filter-rows-with-where)
- [16: What is Op and how do you use it?](#16-what-is-op-and-how-do-you-use-it)
- [17: How do you select only some columns?](#17-how-do-you-select-only-some-columns)
- [18: How do you sort results?](#18-how-do-you-sort-results)
- [19: How do you paginate results?](#19-how-do-you-paginate-results)
- [20: What does findAndCountAll() return?](#20-what-does-findandcountall-return)
- [21: How do you update a single instance?](#21-how-do-you-update-a-single-instance)
- [22: How do you update many rows at once?](#22-how-do-you-update-many-rows-at-once)
- [23: How do you delete rows?](#23-how-do-you-delete-rows)
- [24: What does findOrCreate() do?](#24-what-does-findorcreate-do)
- [25: What does upsert() do?](#25-what-does-upsert-do)
- [26: How do you insert many rows at once?](#26-how-do-you-insert-many-rows-at-once)
- [27: How do you count rows?](#27-how-do-you-count-rows)
- [28: How do you get max, min or sum of a column?](#28-how-do-you-get-max-min-or-sum-of-a-column)
- [29: How do you increment or decrement a value?](#29-how-do-you-increment-or-decrement-a-value)
- [30: What do allowNull and defaultValue do?](#30-what-do-allownull-and-defaultvalue-do)
- [31: How do you make a column unique?](#31-how-do-you-make-a-column-unique)
- [32: How do validations work in Sequelize?](#32-how-do-validations-work-in-sequelize)
- [33: What is the difference between a validation and a constraint?](#33-what-is-the-difference-between-a-validation-and-a-constraint)
- [34: What association types does Sequelize have?](#34-what-association-types-does-sequelize-have)
- [35: How do you set up a one-to-many association?](#35-how-do-you-set-up-a-one-to-many-association)
- [36: How do you set up a many-to-many association?](#36-how-do-you-set-up-a-many-to-many-association)
- [37: What is the difference between hasOne and belongsTo?](#37-what-is-the-difference-between-hasone-and-belongsto)
- [38: What is eager loading?](#38-what-is-eager-loading)
- [39: What is lazy loading?](#39-what-is-lazy-loading)
- [40: What methods does an association add to instances?](#40-what-methods-does-an-association-add-to-instances)
- [41: What is the as option on associations?](#41-what-is-the-as-option-on-associations)
- [42: What are migrations and why use them?](#42-what-are-migrations-and-why-use-them)
- [43: What is sequelize-cli?](#43-what-is-sequelize-cli)
- [44: What does a migration file look like?](#44-what-does-a-migration-file-look-like)
- [45: What are seeders?](#45-what-are-seeders)
- [46: How do you run a raw SQL query?](#46-how-do-you-run-a-raw-sql-query)
- [47: How do you get a plain object from a model instance?](#47-how-do-you-get-a-plain-object-from-a-model-instance)
- [48: What does raw: true do?](#48-what-does-raw-true-do)
- [49: What is a paranoid model?](#49-what-is-a-paranoid-model)
- [50: What does the underscored option do?](#50-what-does-the-underscored-option-do)
- [51: How do you map an attribute to a different column name?](#51-how-do-you-map-an-attribute-to-a-different-column-name)
- [52: What are getters and setters on attributes?](#52-what-are-getters-and-setters-on-attributes)
- [53: What is a VIRTUAL attribute?](#53-what-is-a-virtual-attribute)
- [54: How do you use ENUM?](#54-how-do-you-use-enum)
- [55: How do you use a UUID primary key?](#55-how-do-you-use-a-uuid-primary-key)
- [56: How do you see the SQL that Sequelize runs?](#56-how-do-you-see-the-sql-that-sequelize-runs)
- [57: What is a transaction and how do you start one?](#57-what-is-a-transaction-and-how-do-you-start-one)
- [58: What are sequelize.fn, sequelize.col and sequelize.literal?](#58-what-are-sequelizefn-sequelizecol-and-sequelizeliteral)
- [59: How do you reload an instance from the database?](#59-how-do-you-reload-an-instance-from-the-database)
- [60: How do you close the Sequelize connection?](#60-how-do-you-close-the-sequelize-connection)

### Moderate Questions (61-120)

- [61: What is the difference between managed and unmanaged transactions?](#61-what-is-the-difference-between-managed-and-unmanaged-transactions)
- [62: How can you avoid passing the transaction to every query?](#62-how-can-you-avoid-passing-the-transaction-to-every-query)
- [63: How do you set the isolation level of a transaction?](#63-how-do-you-set-the-isolation-level-of-a-transaction)
- [64: What are hooks in Sequelize?](#64-what-are-hooks-in-sequelize)
- [65: What is the order of hooks when you create a record?](#65-what-is-the-order-of-hooks-when-you-create-a-record)
- [66: Why don't my beforeUpdate hooks run when I call Model.update()?](#66-why-dont-my-beforeupdate-hooks-run-when-i-call-modelupdate)
- [67: What are scopes?](#67-what-are-scopes)
- [68: What is a default scope and how do you skip it?](#68-what-is-a-default-scope-and-how-do-you-skip-it)
- [69: What does required do in an include?](#69-what-does-required-do-in-an-include)
- [70: How do you filter by a column of an included model?](#70-how-do-you-filter-by-a-column-of-an-included-model)
- [71: How do you load nested associations?](#71-how-do-you-load-nested-associations)
- [72: How do you sort by a column of an included model?](#72-how-do-you-sort-by-a-column-of-an-included-model)
- [73: How do you hide join table columns in a many-to-many include?](#73-how-do-you-hide-join-table-columns-in-a-many-to-many-include)
- [74: How do you add extra columns to a many-to-many join table?](#74-how-do-you-add-extra-columns-to-a-many-to-many-join-table)
- [75: What is a super many-to-many association?](#75-what-is-a-super-many-to-many-association)
- [76: How do you set onDelete and onUpdate on a foreign key?](#76-how-do-you-set-ondelete-and-onupdate-on-a-foreign-key)
- [77: What does constraints: false do on an association?](#77-what-does-constraints-false-do-on-an-association)
- [78: How do you add indexes to a model?](#78-how-do-you-add-indexes-to-a-model)
- [79: How do you write a custom validator?](#79-how-do-you-write-a-custom-validator)
- [80: How do you handle a ValidationError?](#80-how-do-you-handle-a-validationerror)
- [81: What error classes does Sequelize throw?](#81-what-error-classes-does-sequelize-throw)
- [82: What is rejectOnEmpty?](#82-what-is-rejectonempty)
- [83: How do you add a column with a migration?](#83-how-do-you-add-a-column-with-a-migration)
- [84: How do you run a migration inside a transaction?](#84-how-do-you-run-a-migration-inside-a-transaction)
- [85: How do you undo migrations?](#85-how-do-you-undo-migrations)
- [86: Are seeders tracked like migrations?](#86-are-seeders-tracked-like-migrations)
- [87: What is the .sequelizerc file?](#87-what-is-the-sequelizerc-file)
- [88: Why does findAndCountAll return a wrong count with includes?](#88-why-does-findandcountall-return-a-wrong-count-with-includes)
- [89: What does nest: true do?](#89-what-does-nest-true-do)
- [90: What is the difference between replacements and bind parameters?](#90-what-is-the-difference-between-replacements-and-bind-parameters)
- [91: What is QueryTypes used for?](#91-what-is-querytypes-used-for)
- [92: How do you write a GROUP BY query with Sequelize?](#92-how-do-you-write-a-group-by-query-with-sequelize)
- [93: How do you write a case-insensitive search?](#93-how-do-you-write-a-case-insensitive-search)
- [94: How do you combine AND and OR conditions?](#94-how-do-you-combine-and-and-or-conditions)
- [95: How do you query a JSON or JSONB column?](#95-how-do-you-query-a-json-or-jsonb-column)
- [96: How do you build a polymorphic association?](#96-how-do-you-build-a-polymorphic-association)
- [97: How do you define a self-referencing association?](#97-how-do-you-define-a-self-referencing-association)
- [98: How do you use Sequelize with TypeScript?](#98-how-do-you-use-sequelize-with-typescript)
- [99: How is a Sequelize project usually organized with Express?](#99-how-is-a-sequelize-project-usually-organized-with-express)
- [100: How do you configure the connection pool?](#100-how-do-you-configure-the-connection-pool)
- [101: How do you load config per environment?](#101-how-do-you-load-config-per-environment)
- [102: What is optimistic locking and how do you turn it on?](#102-what-is-optimistic-locking-and-how-do-you-turn-it-on)
- [103: What does the returning option do?](#103-what-does-the-returning-option-do)
- [104: How do you limit which fields can be set from user input?](#104-how-do-you-limit-which-fields-can-be-set-from-user-input)
- [105: How do you check which fields changed on an instance?](#105-how-do-you-check-which-fields-changed-on-an-instance)
- [106: How do you test code that uses Sequelize?](#106-how-do-you-test-code-that-uses-sequelize)
- [107: How does the timezone option work?](#107-how-does-the-timezone-option-work)
- [108: How do you use DATEONLY and what does it return?](#108-how-do-you-use-dateonly-and-what-does-it-return)
- [109: How do you reuse logic across models?](#109-how-do-you-reuse-logic-across-models)
- [110: How do scopes work with included models?](#110-how-do-scopes-work-with-included-models)
- [111: How does Sequelize compare to Prisma and TypeORM?](#111-how-does-sequelize-compare-to-prisma-and-typeorm)
- [112: How do you include all associations at once?](#112-how-do-you-include-all-associations-at-once)
- [113: How do you save only some fields of an instance?](#113-how-do-you-save-only-some-fields-of-an-instance)
- [114: How do you get the SQL that a query would run without running it?](#114-how-do-you-get-the-sql-that-a-query-would-run-without-running-it)
- [115: How do you get distinct values of a column?](#115-how-do-you-get-distinct-values-of-a-column)
- [116: How do you work with Postgres ARRAY columns?](#116-how-do-you-work-with-postgres-array-columns)
- [117: How do you change a column type safely with a migration?](#117-how-do-you-change-a-column-type-safely-with-a-migration)
- [118: How do you run hooks on children when a parent is deleted with CASCADE?](#118-how-do-you-run-hooks-on-children-when-a-parent-is-deleted-with-cascade)
- [119: What does instance.isNewRecord mean?](#119-what-does-instanceisnewrecord-mean)
- [120: How do you use Sequelize with a different schema in Postgres?](#120-how-do-you-use-sequelize-with-a-different-schema-in-postgres)

### Advanced Questions (121-180)

- [121: What is the N+1 problem and how do you fix it in Sequelize?](#121-what-is-the-n1-problem-and-how-do-you-fix-it-in-sequelize)
- [122: What does separate: true do and when should you use it?](#122-what-does-separate-true-do-and-when-should-you-use-it)
- [123: Why does Sequelize generate a subquery when you use limit with includes?](#123-why-does-sequelize-generate-a-subquery-when-you-use-limit-with-includes)
- [124: What does subQuery: false do and what is the risk?](#124-what-does-subquery-false-do-and-what-is-the-risk)
- [125: How do Model, QueryInterface and QueryGenerator fit together inside Sequelize?](#125-how-do-model-queryinterface-and-querygenerator-fit-together-inside-sequelize)
- [126: What happens when the connection pool runs out?](#126-what-happens-when-the-connection-pool-runs-out)
- [127: How do you size the connection pool across many processes?](#127-how-do-you-size-the-connection-pool-across-many-processes)
- [128: How do you set up read replicas with Sequelize?](#128-how-do-you-set-up-read-replicas-with-sequelize)
- [129: How do you handle deadlocks and serialization failures?](#129-how-do-you-handle-deadlocks-and-serialization-failures)
- [130: How do you lock rows with SELECT FOR UPDATE?](#130-how-do-you-lock-rows-with-select-for-update)
- [131: How do you build a job queue table with SKIP LOCKED?](#131-how-do-you-build-a-job-queue-table-with-skip-locked)
- [132: When should you use pessimistic locking and when optimistic locking?](#132-when-should-you-use-pessimistic-locking-and-when-optimistic-locking)
- [133: Where can SQL injection still happen in a Sequelize app?](#133-where-can-sql-injection-still-happen-in-a-sequelize-app)
- [134: Why is passing req.body or req.query straight into Sequelize dangerous?](#134-why-is-passing-reqbody-or-reqquery-straight-into-sequelize-dangerous)
- [135: Why did Sequelize switch from string operators to symbol operators?](#135-why-did-sequelize-switch-from-string-operators-to-symbol-operators)
- [136: How do you insert or update many rows efficiently?](#136-how-do-you-insert-or-update-many-rows-efficiently)
- [137: How do you process millions of rows without running out of memory?](#137-how-do-you-process-millions-of-rows-without-running-out-of-memory)
- [138: Why is OFFSET pagination slow on large tables?](#138-why-is-offset-pagination-slow-on-large-tables)
- [139: How do you run code only after a transaction commits?](#139-how-do-you-run-code-only-after-a-transaction-commits)
- [140: What problems can hooks cause in a large codebase?](#140-what-problems-can-hooks-cause-in-a-large-codebase)
- [141: How does paranoid mode interact with unique indexes?](#141-how-does-paranoid-mode-interact-with-unique-indexes)
- [142: How does paranoid mode work with includes?](#142-how-does-paranoid-mode-work-with-includes)
- [143: How do you change the schema with zero downtime?](#143-how-do-you-change-the-schema-with-zero-downtime)
- [144: How do you run migrations from code instead of the CLI?](#144-how-do-you-run-migrations-from-code-instead-of-the-cli)
- [145: What can go wrong if migrations run at app startup in many instances?](#145-what-can-go-wrong-if-migrations-run-at-app-startup-in-many-instances)
- [146: Why should you not use sync({ alter: true }) in production?](#146-why-should-you-not-use-sync-alter-true--in-production)
- [147: What changes in Sequelize v7?](#147-what-changes-in-sequelize-v7)
- [148: Why are BIGINT and DECIMAL values returned as strings?](#148-why-are-bigint-and-decimal-values-returned-as-strings)
- [149: What time zone problems can happen with Sequelize?](#149-what-time-zone-problems-can-happen-with-sequelize)
- [150: How do you index and query JSONB well in Postgres?](#150-how-do-you-index-and-query-jsonb-well-in-postgres)
- [151: How does upsert decide which row to update?](#151-how-does-upsert-decide-which-row-to-update)
- [152: Why can findOrCreate still create duplicates or fail?](#152-why-can-findorcreate-still-create-duplicates-or-fail)
- [153: What is minifyAliases and when do you need it?](#153-what-is-minifyaliases-and-when-do-you-need-it)
- [154: How do you design multi-tenancy with Sequelize?](#154-how-do-you-design-multi-tenancy-with-sequelize)
- [155: How do you use Sequelize in AWS Lambda?](#155-how-do-you-use-sequelize-in-aws-lambda)
- [156: How do you find out why a Sequelize query is slow?](#156-how-do-you-find-out-why-a-sequelize-query-is-slow)
- [157: Does Sequelize create indexes for foreign keys?](#157-does-sequelize-create-indexes-for-foreign-keys)
- [158: How do you avoid pulling too much data with includes?](#158-how-do-you-avoid-pulling-too-much-data-with-includes)
- [159: Why is building model instances expensive and when should you skip it?](#159-why-is-building-model-instances-expensive-and-when-should-you-skip-it)
- [160: How do you handle long-running transactions safely?](#160-how-do-you-handle-long-running-transactions-safely)
- [161: What are savepoints and how do nested transactions work?](#161-what-are-savepoints-and-how-do-nested-transactions-work)
- [162: What is the retry option on the Sequelize constructor?](#162-what-is-the-retry-option-on-the-sequelize-constructor)
- [163: How do you keep a counter in sync, like a comment count on a post?](#163-how-do-you-keep-a-counter-in-sync-like-a-comment-count-on-a-post)
- [164: When are database triggers better than Sequelize hooks?](#164-when-are-database-triggers-better-than-sequelize-hooks)
- [165: How do you query tree or hierarchical data?](#165-how-do-you-query-tree-or-hierarchical-data)
- [166: How do you set up composite primary keys?](#166-how-do-you-set-up-composite-primary-keys)
- [167: Should defaults live in the model or in the database?](#167-should-defaults-live-in-the-model-or-in-the-database)
- [168: Why do TypeScript class fields break Sequelize models?](#168-why-do-typescript-class-fields-break-sequelize-models)
- [169: How do you write fast, isolated tests against a real database?](#169-how-do-you-write-fast-isolated-tests-against-a-real-database)
- [170: How do you shut down a Sequelize app gracefully?](#170-how-do-you-shut-down-a-sequelize-app-gracefully)
- [171: How do you add your own data type or behavior for a column?](#171-how-do-you-add-your-own-data-type-or-behavior-for-a-column)
- [172: How would you debug data that looks wrong after an include?](#172-how-would-you-debug-data-that-looks-wrong-after-an-include)
- [173: How do you handle circular foreign keys between two tables?](#173-how-do-you-handle-circular-foreign-keys-between-two-tables)
- [174: How do you keep an audit trail of changes?](#174-how-do-you-keep-an-audit-trail-of-changes)
- [175: A findAll with several hasMany includes is very slow. What do you do?](#175-a-findall-with-several-hasmany-includes-is-very-slow-what-do-you-do)
- [176: Two users buy the last item at the same time. How do you stop overselling?](#176-two-users-buy-the-last-item-at-the-same-time-how-do-you-stop-overselling)
- [177: An API sometimes hangs and then returns ConnectionAcquireTimeoutError. How do you investigate?](#177-an-api-sometimes-hangs-and-then-returns-connectionacquiretimeouterror-how-do-you-investigate)
- [178: How do you move a large Sequelize codebase from v6 to v7 later?](#178-how-do-you-move-a-large-sequelize-codebase-from-v6-to-v7-later)
- [179: How do you handle a migration that must transform data in a huge table?](#179-how-do-you-handle-a-migration-that-must-transform-data-in-a-huge-table)
- [180: When would you not use Sequelize, or skip the ORM for part of an app?](#180-when-would-you-not-use-sequelize-or-skip-the-orm-for-part-of-an-app)

---

# Easy Questions (1-60)

## 1: What is Sequelize?

Sequelize is an ORM (Object Relational Mapper) for Node.js. It lets you work with SQL databases using JavaScript classes and objects instead of writing raw SQL for every query.

Version 6 supports PostgreSQL, MySQL, MariaDB, SQLite, Microsoft SQL Server, Oracle, Db2 and Snowflake. You get models, associations, validations, transactions, hooks and migrations in one library.

## 2: How do you install Sequelize?

You install the `sequelize` package plus the driver for your database.

```bash
npm install sequelize

# then one driver
npm install pg pg-hstore   # PostgreSQL
npm install mysql2         # MySQL
npm install mariadb        # MariaDB
npm install sqlite3        # SQLite
npm install tedious        # SQL Server
```

Sequelize does not ship the drivers itself, so if you forget the driver you get an error like "Please install pg package manually".

## 3: How do you connect to a database with Sequelize?

You create a `Sequelize` instance. You can pass the parts one by one or a connection URI.

```js
const { Sequelize } = require("sequelize");

// separate parameters
const sequelize = new Sequelize("shop", "app_user", "secret", {
  host: "localhost",
  port: 5432,
  dialect: "postgres",
});

// or a URI
const sequelize2 = new Sequelize(
  "postgres://app_user:secret@localhost:5432/shop",
);
```

Usually you create one instance per database and share it across the whole app.

## 4: How do you check that the connection works?

Call `sequelize.authenticate()`. It runs a simple query (like `SELECT 1+1`) and throws if the database can't be reached or the login is wrong.

```js
try {
  await sequelize.authenticate();
  console.log("Connected");
} catch (err) {
  console.error("Unable to connect:", err);
}
```

Creating the `Sequelize` instance alone does not open a connection. Connections are opened lazily on the first query.

## 5: What is a model in Sequelize?

A model is a class that represents a table. Each model knows the table name, the columns, their types and rules. An instance of the model represents one row.

You use the model to run queries (`User.findAll()`), and the instances to read or change a single row (`user.name = 'Ann'; await user.save()`).

## 6: What are the two ways to define a model?

You can use `sequelize.define()` or extend the `Model` class and call `init()`. Both produce the same thing.

```js
const { Sequelize, DataTypes, Model } = require("sequelize");
const sequelize = new Sequelize("sqlite::memory:");

// 1. define
const User = sequelize.define("User", {
  name: { type: DataTypes.STRING, allowNull: false },
});

// 2. class + init
class Product extends Model {}
Product.init(
  { title: DataTypes.STRING, price: DataTypes.DECIMAL(10, 2) },
  { sequelize, modelName: "Product" },
);
```

The class style is handy when you want to add your own static or instance methods.

## 7: What is DataTypes and which types are used most?

`DataTypes` holds the column types you use in model definitions. Sequelize maps each one to the right SQL type for your dialect.

Common ones:

- `STRING` (VARCHAR(255) by default), `TEXT`
- `INTEGER`, `BIGINT`, `FLOAT`, `DOUBLE`, `DECIMAL(p, s)`
- `BOOLEAN`
- `DATE` (date and time), `DATEONLY`
- `UUID`, `ENUM`, `JSON`, `JSONB` (Postgres), `ARRAY` (Postgres)
- `BLOB`
- `VIRTUAL` (not stored in the table)

## 8: What columns does Sequelize add to a model by default?

If you don't define a primary key, Sequelize adds an `id` column (`INTEGER`, auto increment, primary key). It also adds `createdAt` and `updatedAt` because `timestamps` is `true` by default.

Sequelize fills `createdAt` on insert and updates `updatedAt` on every save. You can turn them off or rename them:

```js
sequelize.define(
  "Log",
  { message: DataTypes.TEXT },
  {
    timestamps: false,
  },
);

sequelize.define(
  "Post",
  { title: DataTypes.STRING },
  {
    createdAt: "created_on",
    updatedAt: false,
  },
);
```

## 9: How does Sequelize pick the table name?

By default it takes the model name and makes it plural. A model called `User` maps to a table called `Users`, and `Person` maps to `People`.

You can change that:

```js
// keep the model name as is
sequelize.define("User", {}, { freezeTableName: true }); // table "User"

// or set the name directly
sequelize.define("User", {}, { tableName: "app_users" });
```

## 10: What does sync() do?

`sync()` creates tables for your models if they don't exist yet. It looks at the model definitions and runs `CREATE TABLE IF NOT EXISTS`.

```js
await sequelize.sync(); // create missing tables
await sequelize.sync({ force: true }); // drop and recreate all tables
await sequelize.sync({ alter: true }); // try to change tables to match models
await User.sync(); // only one model
```

`force` deletes data, and `alter` can drop columns. Both are fine for local development and tests, but in production you should use migrations instead.

## 11: How do you insert a row?

Use `Model.create()`. It builds the instance, runs validations and saves it in one step.

```js
const user = await User.create({ name: "Ann", email: "ann@example.com" });
console.log(user.id);
```

The returned object is a model instance with the generated `id`, `createdAt` and `updatedAt` filled in.

## 12: What is the difference between build() and create()?

`build()` only creates an instance in memory. Nothing is sent to the database until you call `save()`. `create()` does `build()` plus `save()` in one call.

```js
const user = User.build({ name: "Bob" });
user.email = "bob@example.com";
await user.save(); // INSERT happens here
```

`build()` is useful when you want to set more fields or check something before saving.

## 13: How do you get all rows from a table?

Use `Model.findAll()`. Without options it runs `SELECT * FROM "Users"` and returns an array of instances.

```js
const users = await User.findAll();
```

If no rows match, you get an empty array, not `null`.

## 14: What is the difference between findOne(), findByPk() and findAll()?

- `findAll()` returns an array of all rows that match.
- `findOne()` returns the first row that matches, or `null`.
- `findByPk()` looks up one row by primary key, or returns `null`.

```js
const all = await User.findAll({ where: { active: true } });
const one = await User.findOne({ where: { email: "ann@example.com" } });
const byId = await User.findByPk(42);
```

## 15: How do you filter rows with where?

You pass a `where` object. Keys are columns and values are what they must equal. Several keys are joined with `AND`.

```js
const users = await User.findAll({
  where: { active: true, role: "admin" },
});
// WHERE "active" = true AND "role" = 'admin'
```

If a value is an array, Sequelize uses `IN`: `where: { id: [1, 2, 3] }`. If it is `null`, it uses `IS NULL`.

## 16: What is Op and how do you use it?

`Op` holds operator symbols for conditions other than equality. You import it from `sequelize`.

```js
const { Op } = require("sequelize");

await Product.findAll({
  where: {
    price: { [Op.gte]: 10, [Op.lt]: 100 },
    title: { [Op.like]: "%phone%" },
    status: { [Op.ne]: "archived" },
    [Op.or]: [{ stock: { [Op.gt]: 0 } }, { preorder: true }],
  },
});
```

Common ones are `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `in`, `notIn`, `like`, `iLike` (Postgres), `between`, `is`, `not`, `and` and `or`.

## 17: How do you select only some columns?

Use the `attributes` option.

```js
// only these columns
await User.findAll({ attributes: ["id", "name"] });

// rename a column
await User.findAll({ attributes: ["id", ["name", "fullName"]] });

// everything except some columns
await User.findAll({ attributes: { exclude: ["password"] } });
```

## 18: How do you sort results?

Use `order`, which is an array of `[column, direction]` pairs.

```js
await Post.findAll({
  order: [
    ["createdAt", "DESC"],
    ["title", "ASC"],
  ],
});
```

## 19: How do you paginate results?

Use `limit` and `offset`.

```js
const page = 3;
const pageSize = 20;

const posts = await Post.findAll({
  order: [["id", "ASC"]],
  limit: pageSize,
  offset: (page - 1) * pageSize,
});
```

Always add an `order`, otherwise the database can return rows in any order and pages may overlap.

## 20: What does findAndCountAll() return?

It runs a `COUNT` query and a `SELECT` query and returns both results as `{ count, rows }`. It is made for pagination, where you need one page of rows and the total number.

```js
const { count, rows } = await Post.findAndCountAll({
  where: { published: true },
  limit: 20,
  offset: 0,
});
```

## 21: How do you update a single instance?

Change its fields and call `save()`, or call `update()` on the instance.

```js
const user = await User.findByPk(1);

user.name = "Ann Smith";
await user.save();

// or
await user.update({ name: "Ann Smith" });
```

`save()` only sends the fields that changed. If nothing changed, it does not run a query.

## 22: How do you update many rows at once?

Use the static `Model.update()` with a `where`. It runs one `UPDATE` query and does not load the rows.

```js
const [affected] = await User.update(
  { active: false },
  { where: { lastLoginAt: { [Op.lt]: new Date("2025-01-01") } } },
);
console.log(`${affected} users deactivated`);
```

It returns an array whose first item is the number of changed rows.

## 23: How do you delete rows?

Call `destroy()` on an instance, or `Model.destroy()` with a `where`.

```js
const user = await User.findByPk(5);
await user.destroy();

await Session.destroy({ where: { expiresAt: { [Op.lt]: new Date() } } });
```

`Model.destroy()` without a `where` is refused unless you pass `truncate: true` or `where: {}`, which protects you from deleting a whole table by accident.

## 24: What does findOrCreate() do?

It looks for a row matching `where`. If none exists, it creates one using `where` plus `defaults`. It returns `[instance, created]`.

```js
const [tag, created] = await Tag.findOrCreate({
  where: { name: "node" },
  defaults: { color: "green" },
});

if (created) console.log("New tag");
```

It runs inside a transaction to make the find and insert safer, but you still want a unique index on the column to fully avoid duplicates.

## 25: What does upsert() do?

`upsert()` inserts a row, or updates it if a row with the same primary key or unique key already exists. It uses native SQL like `INSERT ... ON CONFLICT` in Postgres or `ON DUPLICATE KEY UPDATE` in MySQL.

```js
const [setting, created] = await Setting.upsert({
  userId: 1,
  key: "theme",
  value: "dark",
});
```

The `created` flag is `null` on dialects that can't tell whether the row was inserted or updated.

## 26: How do you insert many rows at once?

Use `bulkCreate()`. It sends one `INSERT` with many value rows, which is much faster than calling `create()` in a loop.

```js
await Product.bulkCreate([
  { title: "Pen", price: 1.5 },
  { title: "Notebook", price: 3 },
]);
```

By default it does not run per-row validations. Pass `validate: true` if you need them.

## 27: How do you count rows?

Use `Model.count()`.

```js
const total = await User.count();
const admins = await User.count({ where: { role: "admin" } });
```

## 28: How do you get max, min or sum of a column?

Sequelize has `max()`, `min()` and `sum()` helpers.

```js
const highest = await Product.max("price");
const lowest = await Product.min("price", { where: { active: true } });
const stock = await Product.sum("stock");
```

For anything more complex, use `attributes` with `sequelize.fn()` and `group`.

## 29: How do you increment or decrement a value?

Use `increment()` and `decrement()`. They run `SET column = column + n` in SQL, so they don't overwrite changes made by other requests.

```js
await post.increment("views");
await post.increment({ likes: 2, views: 1 });
await Product.decrement("stock", { by: 3, where: { id: 10 } });
```

This is safer than reading the value, adding one in JavaScript and saving it back.

## 30: What do allowNull and defaultValue do?

`allowNull: false` adds a `NOT NULL` constraint and makes Sequelize throw a validation error if the value is `null`. `defaultValue` is used when you don't pass the field on create.

```js
sequelize.define("Task", {
  title: { type: DataTypes.STRING, allowNull: false },
  done: { type: DataTypes.BOOLEAN, defaultValue: false },
  dueAt: { type: DataTypes.DATE, defaultValue: DataTypes.NOW },
});
```

`allowNull` is `true` by default.

## 31: How do you make a column unique?

Add `unique: true` to the attribute. This creates a unique constraint when the table is created by `sync()` or a migration.

```js
email: { type: DataTypes.STRING, unique: true },
```

You can also give the constraint a name, or share a name between columns to make a composite unique key: `unique: 'user_slug'`.

## 32: How do validations work in Sequelize?

You add a `validate` object to an attribute. Sequelize runs the checks in JavaScript before `create()`, `save()` or `update()` and throws a `ValidationError` if any fail.

```js
sequelize.define("User", {
  email: {
    type: DataTypes.STRING,
    validate: { isEmail: true },
  },
  age: {
    type: DataTypes.INTEGER,
    validate: { min: 0, max: 130 },
  },
  username: {
    type: DataTypes.STRING,
    validate: { len: [3, 30], isAlphanumeric: true },
  },
});
```

Validations never run on raw queries. Static `Model.update()` checks only the fields you pass, and `bulkCreate()` skips them unless you pass `validate: true`.

## 33: What is the difference between a validation and a constraint?

A validation runs in Node.js before the query is sent (for example `isEmail`). A constraint lives in the database and is checked by the database itself (for example `NOT NULL`, `UNIQUE`, foreign keys).

Validations give nicer error messages and can check anything you can write in JavaScript. Constraints can't be skipped by other code or raw SQL. In practice you use both: constraints for data safety and validations for user friendly errors.

## 34: What association types does Sequelize have?

There are four:

- `hasOne`: one to one, the foreign key is on the other table.
- `belongsTo`: one to one or many to one, the foreign key is on this table.
- `hasMany`: one to many, the foreign key is on the other table.
- `belongsToMany`: many to many, through a join table.

They are usually used in pairs, for example `User.hasMany(Post)` together with `Post.belongsTo(User)`.

## 35: How do you set up a one-to-many association?

Call `hasMany` on the parent and `belongsTo` on the child.

```js
User.hasMany(Post, { foreignKey: "userId" });
Post.belongsTo(User, { foreignKey: "userId" });
```

This adds a `userId` column to `Posts` (if you use `sync()`), and gives you methods like `user.getPosts()` and `post.getUser()`.

## 36: How do you set up a many-to-many association?

Use `belongsToMany` on both sides with the same `through` table.

```js
Student.belongsToMany(Course, { through: "Enrollments" });
Course.belongsToMany(Student, { through: "Enrollments" });
```

Sequelize creates (or expects) an `Enrollments` table with `StudentId` and `CourseId`. If the join table needs extra columns, define it as its own model and pass the model to `through`.

## 37: What is the difference between hasOne and belongsTo?

Both describe a one-to-one link. The difference is where the foreign key lives.

- `User.hasOne(Profile)` puts `UserId` on the `Profiles` table.
- `Profile.belongsTo(User)` also puts `UserId` on the `Profiles` table.

So the model that holds the foreign key uses `belongsTo`, and the other side uses `hasOne`. You normally define both so you can navigate either way.

## 38: What is eager loading?

Eager loading means loading a model together with its related models in the same query, using a SQL `JOIN`. You do it with the `include` option.

```js
const users = await User.findAll({
  include: [{ model: Post }],
});

users[0].Posts; // array of posts
```

This avoids running one extra query per row later.

## 39: What is lazy loading?

Lazy loading means you load the related data later, only when you need it, by calling the getter that the association added.

```js
const user = await User.findByPk(1);
const posts = await user.getPosts(); // second query
```

It's simple, but if you do it in a loop over many rows you end up with many queries (the N+1 problem).

## 40: What methods does an association add to instances?

Each association adds helper methods. For `User.hasMany(Post)` you get:

- `user.getPosts()`, `user.countPosts()`, `user.hasPost(post)`
- `user.setPosts([...])`, `user.addPost(post)`, `user.addPosts([...])`
- `user.removePost(post)`, `user.createPost({...})`

For `belongsTo` and `hasOne` you get `getX()`, `setX()` and `createX()`. If you set an alias with `as`, the method names use the alias.

## 41: What is the as option on associations?

`as` gives the association an alias. It changes the property name on loaded data and the names of the helper methods. You need it when two associations point to the same model.

```js
Message.belongsTo(User, { as: "sender", foreignKey: "senderId" });
Message.belongsTo(User, { as: "receiver", foreignKey: "receiverId" });

const msg = await Message.findByPk(1, {
  include: [{ model: User, as: "sender" }],
});
msg.sender.name;
```

When you include an aliased association, you must use the same `as` in the `include`.

## 42: What are migrations and why use them?

Migrations are files that describe changes to the database schema step by step, for example "create table users" or "add column phone". Each one has an `up` function to apply the change and a `down` function to undo it.

They let every developer and every environment get the same schema in the same order, and the history lives in git. Sequelize tracks which migrations ran in a table called `SequelizeMeta`.

## 43: What is sequelize-cli?

`sequelize-cli` is the command line tool for Sequelize. It creates project folders, generates model and migration files, and runs migrations and seeders.

```bash
npm install --save-dev sequelize-cli
npx sequelize-cli init
npx sequelize-cli model:generate --name User --attributes name:string,email:string
npx sequelize-cli db:migrate
npx sequelize-cli db:migrate:undo
```

`init` creates `config/`, `models/`, `migrations/` and `seeders/` folders.

## 44: What does a migration file look like?

It exports `up` and `down` functions. Both receive `queryInterface` and the `Sequelize` object.

```js
"use strict";

module.exports = {
  async up(queryInterface, Sequelize) {
    await queryInterface.createTable("Users", {
      id: { type: Sequelize.INTEGER, primaryKey: true, autoIncrement: true },
      email: { type: Sequelize.STRING, allowNull: false, unique: true },
      createdAt: { type: Sequelize.DATE, allowNull: false },
      updatedAt: { type: Sequelize.DATE, allowNull: false },
    });
  },

  async down(queryInterface) {
    await queryInterface.dropTable("Users");
  },
};
```

## 45: What are seeders?

Seeders are files that insert starting or demo data, like an admin user or a list of countries. They have the same `up` and `down` shape as migrations.

```bash
npx sequelize-cli seed:generate --name demo-users
npx sequelize-cli db:seed:all
npx sequelize-cli db:seed:undo:all
```

```js
module.exports = {
  async up(queryInterface) {
    await queryInterface.bulkInsert("Users", [
      {
        email: "admin@example.com",
        createdAt: new Date(),
        updatedAt: new Date(),
      },
    ]);
  },
  async down(queryInterface) {
    await queryInterface.bulkDelete("Users", { email: "admin@example.com" });
  },
};
```

## 46: How do you run a raw SQL query?

Use `sequelize.query()`. Pass `type: QueryTypes.SELECT` if you just want the rows back.

```js
const { QueryTypes } = require("sequelize");

const rows = await sequelize.query(
  'SELECT id, email FROM "Users" WHERE role = :role',
  { replacements: { role: "admin" }, type: QueryTypes.SELECT },
);
```

Never put user input into the SQL string with template literals. Use `replacements` or `bind` instead.

## 47: How do you get a plain object from a model instance?

Use `instance.get({ plain: true })` or `instance.toJSON()`. Both return a plain object with the data, without the Sequelize helpers.

```js
const user = await User.findByPk(1);
const data = user.get({ plain: true });
```

For queries, you can pass `raw: true` to get plain objects straight away.

## 48: What does raw: true do?

It tells Sequelize not to build model instances and to return plain objects from the database driver. This is faster and uses less memory.

```js
const users = await User.findAll({ raw: true });
```

The downside is that you lose instance methods like `save()`, getters, and nicely nested includes (included fields come back as flat keys like `'Posts.title'` unless you also pass `nest: true`).

## 49: What is a paranoid model?

A paranoid model does soft deletes. Instead of removing the row, `destroy()` sets a `deletedAt` timestamp, and normal queries skip rows that have it.

```js
const Post = sequelize.define(
  "Post",
  { title: DataTypes.STRING },
  {
    paranoid: true, // needs timestamps: true
  },
);

await post.destroy(); // sets deletedAt
await Post.findAll({ paranoid: false }); // include deleted rows
await post.restore(); // clears deletedAt
await post.destroy({ force: true }); // real DELETE
```

## 50: What does the underscored option do?

`underscored: true` makes Sequelize use snake_case column names for auto generated fields, like `created_at`, `updated_at` and foreign keys like `user_id`. Your JavaScript attribute names stay camelCase.

```js
sequelize.define(
  "Order",
  { totalPrice: DataTypes.DECIMAL },
  {
    underscored: true,
  },
);
// column "total_price", attribute "totalPrice"
```

It is useful when your team or DBA wants snake_case in the database.

## 51: How do you map an attribute to a different column name?

Use the `field` option on the attribute.

```js
sequelize.define("User", {
  firstName: { type: DataTypes.STRING, field: "first_name" },
});
```

In your code you use `firstName`, and Sequelize uses `first_name` in SQL.

## 52: What are getters and setters on attributes?

A getter changes how a value is read, and a setter changes how it is stored. You define them with `get()` and `set()` on the attribute.

```js
sequelize.define("User", {
  username: {
    type: DataTypes.STRING,
    get() {
      const raw = this.getDataValue("username");
      return raw ? raw.toUpperCase() : null;
    },
  },
  email: {
    type: DataTypes.STRING,
    set(value) {
      this.setDataValue("email", value.trim().toLowerCase());
    },
  },
});
```

Inside them use `getDataValue` and `setDataValue`, not `this.username`, or you get an endless loop.

## 53: What is a VIRTUAL attribute?

A `VIRTUAL` attribute exists on the model but not in the table. It is usually computed from other fields.

```js
sequelize.define("User", {
  firstName: DataTypes.STRING,
  lastName: DataTypes.STRING,
  fullName: {
    type: DataTypes.VIRTUAL,
    get() {
      return `${this.firstName} ${this.lastName}`;
    },
  },
});
```

You can't filter or sort by a virtual attribute in SQL, because the column does not exist.

## 54: How do you use ENUM?

`DataTypes.ENUM` limits a column to a list of values. In Postgres it creates a real enum type. In MySQL it uses the `ENUM` column type.

```js
sequelize.define("Order", {
  status: {
    type: DataTypes.ENUM("pending", "paid", "shipped"),
    defaultValue: "pending",
  },
});
```

Adding new values later needs a migration, and in Postgres it means changing the enum type, which is more work than changing a plain string column.

## 55: How do you use a UUID primary key?

Set the type to `UUID` and the default to `UUIDV4`. Sequelize generates the UUID in Node.js when you create a row.

```js
sequelize.define("Invoice", {
  id: {
    type: DataTypes.UUID,
    defaultValue: DataTypes.UUIDV4,
    primaryKey: true,
  },
});
```

UUIDs are good when IDs should not be guessable or when rows are created in many places.

## 56: How do you see the SQL that Sequelize runs?

By default Sequelize logs every query with `console.log`. You control it with the `logging` option.

```js
const sequelize = new Sequelize(url, {
  logging: (sql) => logger.debug(sql), // your own logger
});

// turn off
const quiet = new Sequelize(url, { logging: false });

// one query only
await User.findAll({ logging: console.log });
```

## 57: What is a transaction and how do you start one?

A transaction groups queries so they all succeed or all fail. The easiest way is a managed transaction: pass a callback to `sequelize.transaction()`. If the callback throws, Sequelize rolls back. Otherwise it commits.

```js
await sequelize.transaction(async (t) => {
  const order = await Order.create({ userId: 1 }, { transaction: t });
  await Product.decrement("stock", { by: 1, where: { id: 7 }, transaction: t });
  return order;
});
```

You must pass `{ transaction: t }` to every query that should be part of it.

## 58: What are sequelize.fn, sequelize.col and sequelize.literal?

They let you use SQL pieces inside Sequelize queries.

- `fn('NAME', ...args)` calls a SQL function.
- `col('name')` refers to a column, escaped as an identifier.
- `literal('raw sql')` inserts raw SQL as it is, with no escaping.

```js
const { fn, col, literal } = require("sequelize");

await Order.findAll({
  attributes: ["userId", [fn("COUNT", col("id")), "orderCount"]],
  group: ["userId"],
});

await Post.findAll({ order: [[literal("random()"), "ASC"]] });
```

Be careful with `literal()`: never put user input in it.

## 59: How do you reload an instance from the database?

Call `instance.reload()`. It runs a select by primary key and refreshes all fields in the instance.

```js
await Product.increment("stock", { where: { id: product.id } });
await product.reload();
console.log(product.stock); // fresh value
```

This is useful after static updates, triggers, or changes made by other code.

## 60: How do you close the Sequelize connection?

Call `sequelize.close()`. It closes all connections in the pool. After that, the instance can't run queries anymore.

```js
process.on("SIGTERM", async () => {
  await sequelize.close();
  process.exit(0);
});
```

You usually need it in scripts, tests and graceful shutdown. A long running web server keeps the pool open the whole time.

# Moderate Questions (61-120)

## 61: What is the difference between managed and unmanaged transactions?

In a managed transaction you pass a callback, and Sequelize commits when the callback finishes or rolls back when it throws. In an unmanaged transaction you call `commit()` and `rollback()` yourself.

```js
// unmanaged
const t = await sequelize.transaction();
try {
  await User.create({ name: "Ann" }, { transaction: t });
  await Account.create({ userId: 1 }, { transaction: t });
  await t.commit();
} catch (err) {
  await t.rollback();
  throw err;
}
```

Managed transactions are harder to get wrong, so prefer them. Use unmanaged ones only when the commit point has to be decided across different parts of the code.

## 62: How can you avoid passing the transaction to every query?

In v6 you can turn on CLS (continuation local storage) with the `cls-hooked` package. After that, queries inside a managed transaction callback pick up the transaction on their own.

```js
const cls = require("cls-hooked");
const { Sequelize } = require("sequelize");

const namespace = cls.createNamespace("app");
Sequelize.useCLS(namespace); // must run before new Sequelize()

const sequelize = new Sequelize(url);

await sequelize.transaction(async () => {
  await User.create({ name: "Ann" }); // uses the transaction
});
```

In v7 this works out of the box with Node's `AsyncLocalStorage`, so `cls-hooked` is not needed.

## 63: How do you set the isolation level of a transaction?

Pass `isolationLevel` when you start the transaction. The values are in `Transaction.ISOLATION_LEVELS`.

```js
const { Transaction } = require("sequelize");

await sequelize.transaction(
  { isolationLevel: Transaction.ISOLATION_LEVELS.SERIALIZABLE },
  async (t) => {
    // queries with { transaction: t }
  },
);
```

The levels are `READ_UNCOMMITTED`, `READ_COMMITTED`, `REPEATABLE_READ` and `SERIALIZABLE`. You can also set a default for all transactions with the `isolationLevel` option on the `Sequelize` constructor.

## 64: What are hooks in Sequelize?

Hooks (also called lifecycle events) are functions that run before or after certain actions, like create, update, destroy, validate or find. They are useful for things like hashing a password or filling a slug.

```js
User.beforeCreate(async (user) => {
  user.password = await bcrypt.hash(user.password, 10);
});

// or in the model options
sequelize.define(
  "User",
  {/* ... */},
  {
    hooks: {
      beforeValidate(user) {
        user.email = user.email?.toLowerCase();
      },
    },
  },
);
```

## 65: What is the order of hooks when you create a record?

For `create()` the main hooks run in this order:

1. `beforeValidate`
2. `afterValidate` (or `validationFailed` if it fails)
3. `beforeCreate`
4. `beforeSave`
5. the `INSERT` query
6. `afterCreate`
7. `afterSave`

For updates it's the same with `beforeUpdate` and `afterUpdate` in place of the create hooks. `beforeSave` and `afterSave` run for both.

## 66: Why don't my beforeUpdate hooks run when I call Model.update()?

Static methods like `Model.update()` and `Model.destroy()` run bulk hooks (`beforeBulkUpdate`, `beforeBulkDestroy`) and not the per-instance hooks. That is because they run one SQL query without loading the rows.

If you need the per-instance hooks, pass `individualHooks: true`:

```js
await User.update(
  { status: "banned" },
  { where: { spamScore: { [Op.gt]: 90 } }, individualHooks: true },
);
```

With that option Sequelize first loads all matching rows into memory and runs the hooks for each one, so it is slower on big tables.

## 67: What are scopes?

Scopes are named query options you define once on the model and reuse. They can hold `where`, `include`, `attributes`, `order` and so on.

```js
const Post = sequelize.define(
  "Post",
  {/* ... */},
  {
    scopes: {
      published: { where: { published: true } },
      recent: { order: [["createdAt", "DESC"]], limit: 10 },
      byAuthor(authorId) {
        return { where: { authorId } };
      },
    },
  },
);

await Post.scope("published", "recent").findAll();
await Post.scope({ method: ["byAuthor", 5] }).findAll();
```

## 68: What is a default scope and how do you skip it?

The `defaultScope` is applied to every query on the model. A common use is hiding sensitive columns or hiding inactive rows.

```js
const User = sequelize.define('User', { /* ... */ }, {
  defaultScope: { attributes: { exclude: ['password'] } },
  scopes: { withPassword: { attributes: { include: ['password'] } } },
});

await User.findAll();                          // no password
await User.scope('withPassword').findOne(...); // password included
await User.unscoped().findAll();               // no scopes at all
```

Be aware that the default scope also applies when the model is included in another query, which can surprise people.

## 69: What does required do in an include?

`required: true` turns the join into an `INNER JOIN`, so only parent rows that have at least one matching child are returned. `required: false` uses a `LEFT OUTER JOIN`, which keeps parents without children.

```js
// only users who have at least one post
await User.findAll({ include: [{ model: Post, required: true }] });
```

If you add a `where` to an include, `required` becomes `true` by default. Set `required: false` if you want to filter the children but still keep all parents.

## 70: How do you filter by a column of an included model?

You can put a `where` inside the include, or refer to the joined column from the top level `where` with the `$alias.column$` syntax.

```js
// filter children (and, by default, parents too)
await User.findAll({
  include: [{ model: Post, where: { published: true } }],
});

// filter parents by a child column, keep the LEFT JOIN
await User.findAll({
  where: { "$Posts.title$": { [Op.iLike]: "%sequelize%" } },
  include: [{ model: Post, required: false }],
});
```

## 71: How do you load nested associations?

Put an `include` inside another `include`.

```js
const users = await User.findAll({
  include: [
    {
      model: Post,
      include: [{ model: Comment, include: [User] }],
    },
  ],
});
```

Every level adds more joins and more rows to the result, so deep nesting can get slow. See also `separate: true` for `hasMany`.

## 72: How do you sort by a column of an included model?

Put the model (and alias if any) in the `order` array before the column name.

```js
await User.findAll({
  include: [{ model: Post, as: "posts" }],
  order: [
    ["name", "ASC"],
    [{ model: Post, as: "posts" }, "createdAt", "DESC"],
  ],
});
```

## 73: How do you hide join table columns in a many-to-many include?

By default, included `belongsToMany` rows carry the join table data. Pass `through: { attributes: [] }` to drop it.

```js
await Student.findAll({
  include: [{ model: Course, through: { attributes: [] } }],
});
```

You can also list only the join columns you want, like `through: { attributes: ['grade'] }`.

## 74: How do you add extra columns to a many-to-many join table?

Define the join table as its own model and pass that model to `through`.

```js
const Enrollment = sequelize.define("Enrollment", {
  grade: DataTypes.STRING,
  enrolledAt: { type: DataTypes.DATE, defaultValue: DataTypes.NOW },
});

Student.belongsToMany(Course, { through: Enrollment });
Course.belongsToMany(Student, { through: Enrollment });

await student.addCourse(course, { through: { grade: "A" } });
```

## 75: What is a super many-to-many association?

It means you define both `belongsToMany` between the two models and `hasMany`/`belongsTo` between each model and the join model. Then you can query in either style: straight from `Student` to `Course`, or through `Enrollment`.

```js
Student.belongsToMany(Course, { through: Enrollment });
Course.belongsToMany(Student, { through: Enrollment });
Student.hasMany(Enrollment);
Enrollment.belongsTo(Student);
Course.hasMany(Enrollment);
Enrollment.belongsTo(Course);

await Enrollment.findAll({ include: [Student, Course], where: { grade: "A" } });
```

## 76: How do you set onDelete and onUpdate on a foreign key?

Pass them as options on the association. Allowed values are `CASCADE`, `SET NULL`, `RESTRICT`, `NO ACTION` and `SET DEFAULT`.

```js
User.hasMany(Post, { foreignKey: "userId", onDelete: "CASCADE" });
Post.belongsTo(User, { foreignKey: "userId" });
```

In v6 the defaults are usually `SET NULL` for delete and `CASCADE` for update, and many-to-many join tables use `CASCADE` for both. Set them explicitly so nobody has to guess. These only matter if the database constraint is actually created, by `sync()` or by your migration.

## 77: What does constraints: false do on an association?

It tells Sequelize not to create a foreign key constraint for that association. The helper methods and includes still work, but the database will not check that the referenced row exists.

You use it for polymorphic associations (where one column points to different tables), for circular references between tables, or when the tables are in different databases.

## 78: How do you add indexes to a model?

Use the `indexes` option in the model options.

```js
sequelize.define(
  "User",
  {/* ... */},
  {
    indexes: [
      { unique: true, fields: ["email"] },
      { fields: ["lastName", "firstName"] },
      { fields: ["createdAt"], name: "users_created_at_idx" },
      {
        fields: ["email"],
        where: { deletedAt: null },
        unique: true,
        name: "users_email_active",
      },
    ],
  },
);
```

These are created by `sync()`. With migrations, use `queryInterface.addIndex()` instead.

## 79: How do you write a custom validator?

Add a function to the `validate` object. Throw an error to fail. Model wide validators go in the model options and can check several fields together.

```js
sequelize.define(
  "Event",
  {
    startsAt: DataTypes.DATE,
    endsAt: DataTypes.DATE,
    code: {
      type: DataTypes.STRING,
      validate: {
        startsWithEv(value) {
          if (!value.startsWith("EV-"))
            throw new Error("Code must start with EV-");
        },
      },
    },
  },
  {
    validate: {
      endsAfterStart() {
        if (this.endsAt <= this.startsAt)
          throw new Error("endsAt must be after startsAt");
      },
    },
  },
);
```

Validators can also be `async`.

## 80: How do you handle a ValidationError?

Catch it and read the `errors` array. Each item has `message`, `path` (the field) and `value`.

```js
const { ValidationError, UniqueConstraintError } = require("sequelize");

try {
  await User.create(req.body);
} catch (err) {
  if (err instanceof UniqueConstraintError) {
    return res.status(409).json({ error: "Email already taken" });
  }
  if (err instanceof ValidationError) {
    return res.status(400).json({
      errors: err.errors.map((e) => ({ field: e.path, message: e.message })),
    });
  }
  throw err;
}
```

`UniqueConstraintError` is a subclass of `ValidationError`, so check it first.

## 81: What error classes does Sequelize throw?

The common ones:

- `ValidationError`: a model validation failed.
- `UniqueConstraintError`: the database rejected a duplicate value.
- `ForeignKeyConstraintError`: a referenced row is missing or still in use.
- `DatabaseError`: any other SQL error. The driver error is in `err.parent` (or `err.original`).
- `ConnectionError` and its subclasses, like `ConnectionRefusedError`.
- `TimeoutError`: for example a lock wait timeout.
- `OptimisticLockError`: a version check failed.
- `EmptyResultError`: when `rejectOnEmpty` is set and nothing was found.

## 82: What is rejectOnEmpty?

It makes `findOne()` or `findByPk()` throw an `EmptyResultError` instead of returning `null` when no row is found.

```js
const user = await User.findByPk(id, { rejectOnEmpty: true });
```

You can also pass your own error, like `rejectOnEmpty: new NotFoundError('User not found')`. It saves you from writing `if (!user)` checks everywhere.

## 83: How do you add a column with a migration?

Use `queryInterface.addColumn()` in `up` and `removeColumn()` in `down`.

```js
module.exports = {
  async up(queryInterface, Sequelize) {
    await queryInterface.addColumn("Users", "phone", {
      type: Sequelize.STRING(30),
      allowNull: true,
    });
  },
  async down(queryInterface) {
    await queryInterface.removeColumn("Users", "phone");
  },
};
```

Other helpers include `changeColumn`, `renameColumn`, `addIndex`, `removeIndex`, `addConstraint` and `removeConstraint`.

## 84: How do you run a migration inside a transaction?

Start a transaction from `queryInterface.sequelize` and pass it to each call. If one step fails, the whole migration is rolled back (on databases that support transactional DDL, like Postgres).

```js
module.exports = {
  async up(queryInterface, Sequelize) {
    await queryInterface.sequelize.transaction(async (transaction) => {
      await queryInterface.addColumn(
        "Orders",
        "currency",
        {
          type: Sequelize.STRING(3),
          allowNull: false,
          defaultValue: "USD",
        },
        { transaction },
      );
      await queryInterface.addIndex("Orders", ["currency"], { transaction });
    });
  },
  async down(queryInterface) {
    await queryInterface.sequelize.transaction(async (transaction) => {
      await queryInterface.removeIndex("Orders", ["currency"], { transaction });
      await queryInterface.removeColumn("Orders", "currency", { transaction });
    });
  },
};
```

MySQL commits DDL statements right away, so there a failed migration can leave a half applied state.

## 85: How do you undo migrations?

```bash
npx sequelize-cli db:migrate:undo                      # last one
npx sequelize-cli db:migrate:undo:all                  # all of them
npx sequelize-cli db:migrate:undo:all --to 20250101000000-create-users.js
npx sequelize-cli db:migrate:status                    # what ran and what didn't
```

Undo runs the `down` function and removes the row from `SequelizeMeta`. That's why `down` should really reverse `up`.

## 86: Are seeders tracked like migrations?

Not by default. The CLI does not remember which seeders ran, so `db:seed:all` runs all of them every time. You can turn tracking on in the config:

```json
{
  "development": {
    "dialect": "postgres",
    "seederStorage": "sequelize",
    "seederStorageTableName": "SequelizeData"
  }
}
```

With that, executed seeders are stored in the table and skipped next time.

## 87: What is the .sequelizerc file?

It is a config file for `sequelize-cli` in the project root. You use it to tell the CLI where your config, models, migrations and seeders live.

```js
// .sequelizerc
const path = require("path");

module.exports = {
  config: path.resolve("src/db", "config.js"),
  "models-path": path.resolve("src/db", "models"),
  "migrations-path": path.resolve("src/db", "migrations"),
  "seeders-path": path.resolve("src/db", "seeders"),
};
```

Using a `.js` config lets you read values from environment variables instead of hardcoding passwords in JSON.

## 88: Why does findAndCountAll return a wrong count with includes?

With a `hasMany` include, the joined query returns one row per child, so `COUNT(*)` counts children, not parents. Pass `distinct: true` so Sequelize counts distinct primary keys.

```js
const { count, rows } = await User.findAndCountAll({
  include: [{ model: Post }],
  distinct: true,
  limit: 10,
});
```

You can also pass `col` to choose the column used in the distinct count.

## 89: What does nest: true do?

When used with `raw: true`, it turns flat keys like `'User.name'` into nested objects. That makes raw results with includes easier to use.

```js
const posts = await Post.findAll({
  include: [{ model: User, attributes: ["name"] }],
  raw: true,
  nest: true,
});
// posts[0].User.name instead of posts[0]['User.name']
```

## 90: What is the difference between replacements and bind parameters?

Both protect raw queries from SQL injection, but they work differently.

- `replacements` are escaped by Sequelize and put into the SQL string before it is sent. They use `?` or `:name`.
- `bind` parameters are sent to the database separately from the SQL. They use `$1` or `$name`.

```js
await sequelize.query('SELECT * FROM "Users" WHERE email = :email', {
  replacements: { email },
  type: QueryTypes.SELECT,
});

await sequelize.query('SELECT * FROM "Users" WHERE email = $email', {
  bind: { email },
  type: QueryTypes.SELECT,
});
```

Bind parameters are usually preferred, since the database never parses the values as SQL. Replacements can do things bind can't, like expanding an array for `IN (:ids)`.

## 91: What is QueryTypes used for?

It tells `sequelize.query()` what kind of query you run, so it can shape the result. Without it, you get `[results, metadata]`.

```js
const rows = await sequelize.query("SELECT 1 AS n", {
  type: QueryTypes.SELECT,
});
// [{ n: 1 }]

const [rows2, meta] = await sequelize.query("SELECT 1 AS n");
```

Other types include `INSERT`, `UPDATE`, `DELETE`, `BULKUPDATE` and `RAW`. You can also pass `model: User` and `mapToModel: true` to get model instances back.

## 92: How do you write a GROUP BY query with Sequelize?

Use `attributes` with `fn`, plus `group`.

```js
const { fn, col, literal } = require("sequelize");

const stats = await Order.findAll({
  attributes: [
    "status",
    [fn("COUNT", col("id")), "count"],
    [fn("SUM", col("total")), "revenue"],
  ],
  group: ["status"],
  having: literal("COUNT(id) > 10"),
  raw: true,
});
```

Aggregated values come back as strings in some dialects (like `COUNT` in Postgres), so convert them with `Number()`.

## 93: How do you write a case-insensitive search?

In Postgres use `Op.iLike`. In other dialects, compare the lowercased column with `sequelize.where()`.

```js
// Postgres
await User.findAll({ where: { name: { [Op.iLike]: `%${term}%` } } });

// any dialect
const { where, fn, col } = require("sequelize");
await User.findAll({
  where: where(fn("LOWER", col("name")), {
    [Op.like]: `%${term.toLowerCase()}%`,
  }),
});
```

MySQL with the default collation is already case-insensitive for `LIKE`.

## 94: How do you combine AND and OR conditions?

Use `Op.and` and `Op.or` with arrays of conditions. They can be nested.

```js
await Product.findAll({
  where: {
    active: true,
    [Op.or]: [
      { category: "books" },
      {
        [Op.and]: [{ category: "toys" }, { price: { [Op.lt]: 20 } }],
      },
    ],
  },
});
// active = true AND (category = 'books' OR (category = 'toys' AND price < 20))
```

## 95: How do you query a JSON or JSONB column?

In Postgres, MySQL and SQLite you can use nested objects or the dotted path in `where`.

```js
const Event = sequelize.define("Event", { meta: DataTypes.JSONB });

await Event.findAll({ where: { meta: { device: { os: "ios" } } } });
await Event.findAll({ where: { "meta.device.os": "ios" } });

// Postgres JSONB contains
await Event.findAll({ where: { meta: { [Op.contains]: { beta: true } } } });
```

For frequent JSON lookups, add an index (for example a GIN index in Postgres), or move the field into a normal column.

## 96: How do you build a polymorphic association?

Sequelize has no built-in polymorphic type, but you can build one with `constraints: false` and the `scope` option on the association.

```js
Image.hasMany(Comment, {
  foreignKey: "commentableId",
  constraints: false,
  scope: { commentableType: "image" },
});
Video.hasMany(Comment, {
  foreignKey: "commentableId",
  constraints: false,
  scope: { commentableType: "video" },
});
Comment.belongsTo(Image, { foreignKey: "commentableId", constraints: false });
Comment.belongsTo(Video, { foreignKey: "commentableId", constraints: false });

await image.createComment({ text: "Nice" }); // commentableType = 'image'
```

The downside is that the database can't enforce the foreign key, so you must clean up orphans yourself.

## 97: How do you define a self-referencing association?

Point a model at itself and give the association an alias.

```js
// tree of categories
Category.hasMany(Category, { as: "children", foreignKey: "parentId" });
Category.belongsTo(Category, { as: "parent", foreignKey: "parentId" });

// followers
User.belongsToMany(User, {
  as: "followers",
  through: "Follows",
  foreignKey: "followingId",
  otherKey: "followerId",
});
User.belongsToMany(User, {
  as: "following",
  through: "Follows",
  foreignKey: "followerId",
  otherKey: "followingId",
});
```

## 98: How do you use Sequelize with TypeScript?

Extend `Model` with `InferAttributes` and `InferCreationAttributes`, and use `declare` for fields so TypeScript does not create class fields that hide Sequelize's getters.

```ts
import {
  Model,
  DataTypes,
  InferAttributes,
  InferCreationAttributes,
  CreationOptional,
} from "sequelize";

class User extends Model<InferAttributes<User>, InferCreationAttributes<User>> {
  declare id: CreationOptional<number>;
  declare email: string;
  declare createdAt: CreationOptional<Date>;
  declare updatedAt: CreationOptional<Date>;
}

User.init(
  {
    id: { type: DataTypes.INTEGER, autoIncrement: true, primaryKey: true },
    email: { type: DataTypes.STRING, allowNull: false },
    createdAt: DataTypes.DATE,
    updatedAt: DataTypes.DATE,
  },
  { sequelize, tableName: "users" },
);
```

`CreationOptional` marks fields you don't need to pass to `create()`.

## 99: How is a Sequelize project usually organized with Express?

A common setup is one `models/index.js` that creates the `Sequelize` instance, loads each model file, then calls an `associate` function on each model. Route handlers import the models from there.

```js
// models/index.js
const { Sequelize } = require("sequelize");
const sequelize = new Sequelize(process.env.DATABASE_URL, { logging: false });

const db = {
  User: require("./user")(sequelize),
  Post: require("./post")(sequelize),
};

Object.values(db).forEach((model) => model.associate?.(db));

module.exports = { sequelize, ...db };
```

```js
// routes/users.js
const { User } = require("../models");

router.get("/:id", async (req, res) => {
  const user = await User.findByPk(req.params.id);
  if (!user) return res.sendStatus(404);
  res.json(user);
});
```

Associations are set up after all models are loaded, because they need both models to exist.

## 100: How do you configure the connection pool?

Pass a `pool` object to the constructor.

```js
const sequelize = new Sequelize(url, {
  pool: {
    max: 10, // most connections at once
    min: 0, // fewest kept open
    acquire: 30000, // ms to wait for a free connection before error
    idle: 10000, // ms a connection can sit unused before it is closed
  },
});
```

The defaults are `max: 5`, `min: 0`, `acquire: 60000` and `idle: 10000`. Every app process has its own pool, so the total number of connections is `max` times the number of processes.

## 101: How do you load config per environment?

The CLI reads `config/config.js` (or `.json`) and picks the block that matches `NODE_ENV`. In a JS config you can read values from environment variables.

```js
// config/config.js
module.exports = {
  development: {
    url: process.env.DATABASE_URL || "postgres://localhost:5432/app_dev",
    dialect: "postgres",
  },
  test: { dialect: "sqlite", storage: ":memory:", logging: false },
  production: {
    use_env_variable: "DATABASE_URL",
    dialect: "postgres",
    dialectOptions: { ssl: { require: true } },
  },
};
```

## 102: What is optimistic locking and how do you turn it on?

Optimistic locking stops one update from silently overwriting another. With `version: true`, Sequelize adds a `version` column, adds `WHERE version = x` to updates, and bumps it on every save. If the row was changed in between, the update hits zero rows and Sequelize throws an `OptimisticLockError`.

```js
const Doc = sequelize.define(
  "Doc",
  { body: DataTypes.TEXT },
  { version: true },
);

const a = await Doc.findByPk(1);
const b = await Doc.findByPk(1);
a.body = "first";
await a.save(); // ok, version 0 -> 1
b.body = "second";
await b.save(); // throws OptimisticLockError
```

## 103: What does the returning option do?

In Postgres (and some other dialects), `returning: true` makes `Model.update()` and `Model.destroy()` return the changed rows, not just the count.

```js
const [count, rows] = await User.update(
  { active: false },
  { where: { role: "guest" }, returning: true },
);
```

You can pass an array of column names to return only those.

## 104: How do you limit which fields can be set from user input?

Use the `fields` option on `create()`, `update()` and `save()`. Only the listed fields are written, even if the input has more.

```js
await User.create(req.body, { fields: ["name", "email"] });

await user.update(req.body, { fields: ["name"] });
```

This stops users from setting things like `role` or `isAdmin` by adding them to the request body.

## 105: How do you check which fields changed on an instance?

Use `changed()` and `previous()`.

```js
const user = await User.findByPk(1);
user.email = "new@example.com";

user.changed(); // ['email']
user.changed("email"); // true
user.previous("email"); // old value
```

This is handy in hooks, for example to rehash the password only when it actually changed.

## 106: How do you test code that uses Sequelize?

There are two common ways:

- Use SQLite in memory for fast tests. It's quick, but SQLite behaves differently from Postgres or MySQL, so some bugs only show up in production.
- Use the same database as production (for example in Docker) and reset it between tests with `sync({ force: true })`, truncating tables, or wrapping each test in a transaction that is rolled back.

```js
const sequelize = new Sequelize("sqlite::memory:", { logging: false });

beforeEach(async () => {
  await sequelize.sync({ force: true });
});

afterAll(() => sequelize.close());
```

## 107: How does the timezone option work?

`timezone` tells Sequelize which offset to use when it writes and reads dates from the database. The default is `'+00:00'` (UTC).

```js
const sequelize = new Sequelize(url, { timezone: "+00:00" });
```

The best practice is to keep the database, the server and Sequelize all in UTC, and convert to local time only when you show it to the user. In Postgres use `TIMESTAMP WITH TIME ZONE`, which is what `DataTypes.DATE` creates.

## 108: How do you use DATEONLY and what does it return?

`DataTypes.DATEONLY` stores a date without time (`DATE` in SQL). Sequelize returns it as a string like `'2026-12-02'`, not as a `Date` object.

```js
const Holiday = sequelize.define("Holiday", { day: DataTypes.DATEONLY });
await Holiday.create({ day: "2026-12-25" });
```

That avoids time zone shifts that happen when a JavaScript `Date` is involved.

## 109: How do you reuse logic across models?

Common options:

- Static methods on the model class for queries.
- Instance methods for actions on one row.
- Scopes for reusable query options.
- Global hooks or the `define` constructor option for settings shared by all models.

```js
class Order extends Model {
  static findPaid() {
    return this.findAll({ where: { status: "paid" } });
  }
  markShipped() {
    return this.update({ status: "shipped", shippedAt: new Date() });
  }
}

const sequelize = new Sequelize(url, {
  define: { underscored: true, paranoid: true },
});
```

## 110: How do scopes work with included models?

When you include a model, its `defaultScope` is applied to the include. You can also pick a named scope for an include by calling `scope()` on the model in the `include`.

```js
await User.findAll({
  include: [{ model: Post.scope("published"), as: "posts" }],
});
```

To skip the default scope of an included model, include `Post.unscoped()`.

## 111: How does Sequelize compare to Prisma and TypeORM?

- Sequelize is mature, written in JavaScript, and uses model classes with a lot of runtime options. It has many users and many old tutorials. Its TypeScript support works but needs more manual typing.
- Prisma uses a schema file and generates a fully typed client. It has strong types and a clean API, but less freedom for unusual SQL and its own migration tool.
- TypeORM uses TypeScript decorators and supports both Active Record and Data Mapper styles. It feels close to Hibernate or Entity Framework.

Sequelize is a good fit for existing JavaScript projects, or when you want a classic ORM with hooks and scopes.

## 112: How do you include all associations at once?

Use `include: { all: true }`. Add `nested: true` to also load associations of associations.

```js
await User.findByPk(1, { include: { all: true } });
await User.findByPk(1, { include: { all: true, nested: true } });
```

This is handy for debugging, but in real code list the includes you need. Loading everything can pull far more data than expected.

## 113: How do you save only some fields of an instance?

Pass `fields` to `save()`. Only those fields are written, even if others were changed too.

```js
user.name = "New name";
user.role = "admin";
await user.save({ fields: ["name"] }); // role is not saved
```

## 114: How do you get the SQL that a query would run without running it?

Sequelize has no public "to SQL" method in v6 for finders. The usual ways are:

- Use the `logging` option on that call to see the SQL as it runs.
- Use `benchmark: true` together with logging to also see how long it took.

```js
await User.findAll({
  where: { active: true },
  logging: (sql, timing) => console.log(sql, `${timing}ms`),
  benchmark: true,
});
```

For a dry run in a test, you can run the query inside a transaction and roll it back.

## 115: How do you get distinct values of a column?

Use `fn('DISTINCT', ...)` in `attributes`, or `group`.

```js
const { fn, col } = require("sequelize");

const cities = await User.findAll({
  attributes: [[fn("DISTINCT", col("city")), "city"]],
  raw: true,
});

// or
await User.findAll({ attributes: ["city"], group: ["city"], raw: true });
```

## 116: How do you work with Postgres ARRAY columns?

Use `DataTypes.ARRAY(type)` and query with `Op.contains`, `Op.overlap` or `Op.contained`.

```js
const Article = sequelize.define("Article", {
  tags: DataTypes.ARRAY(DataTypes.STRING),
});

await Article.findAll({ where: { tags: { [Op.contains]: ["node"] } } });
await Article.findAll({ where: { tags: { [Op.overlap]: ["node", "sql"] } } });
```

`ARRAY` only exists in Postgres. For other databases you'd use a join table or JSON.

## 117: How do you change a column type safely with a migration?

Use `changeColumn` and give the full new definition, since it replaces the whole column definition, not just the type.

```js
module.exports = {
  async up(queryInterface, Sequelize) {
    await queryInterface.changeColumn("Products", "price", {
      type: Sequelize.DECIMAL(12, 2),
      allowNull: false,
    });
  },
  async down(queryInterface, Sequelize) {
    await queryInterface.changeColumn("Products", "price", {
      type: Sequelize.FLOAT,
      allowNull: false,
    });
  },
};
```

If you forget `allowNull: false`, the column becomes nullable. For type changes that the database can't cast on its own, add a new column, copy the data, and drop the old one.

## 118: How do you run hooks on children when a parent is deleted with CASCADE?

By default `onDelete: 'CASCADE'` is done by the database, so Sequelize never sees the child rows and their hooks don't run. Set `hooks: true` on the association to make Sequelize load and delete the children itself.

```js
User.hasMany(Post, { onDelete: "CASCADE", hooks: true });
```

This is slower, because each child is loaded and deleted one by one, so only use it when the child hooks really matter.

## 119: What does instance.isNewRecord mean?

It is `true` for an instance that was built but not saved yet, and `false` once it's been saved or when it was loaded from the database. `save()` uses it to decide between `INSERT` and `UPDATE`.

```js
const u = User.build({ name: "Ann" });
u.isNewRecord; // true
await u.save();
u.isNewRecord; // false
```

## 120: How do you use Sequelize with a different schema in Postgres?

Set `schema` on the model options, or call `Model.schema()` to get a copy of the model bound to another schema.

```js
const Report = sequelize.define("Report", {/* ... */}, { schema: "analytics" });

const TenantUser = User.schema("tenant_42");
await TenantUser.findAll();
```

You can also set `searchPath` in `dialectOptions` or per query in Postgres, but `schema` is clearer.

# Advanced Questions (121-180)

## 121: What is the N+1 problem and how do you fix it in Sequelize?

N+1 happens when you load a list of N rows with one query and then run one more query for each row to get related data. For 100 users that's 101 queries.

```js
// bad: 1 + N queries
const users = await User.findAll();
for (const u of users) {
  u.posts = await u.getPosts();
}

// good: 1 query with a JOIN
const users2 = await User.findAll({ include: [{ model: Post, as: "posts" }] });

// also good: 2 queries, no row explosion
const users3 = await User.findAll({
  include: [{ model: Post, as: "posts", separate: true }],
});
```

To find N+1 issues, turn on query logging in development and look for the same query repeated with different IDs.

## 122: What does separate: true do and when should you use it?

`separate: true` (only for `hasMany`) loads the children in a second query with `WHERE parentId IN (...)` instead of joining them. Sequelize then attaches them to the parents in memory.

```js
await User.findAll({
  limit: 20,
  include: [
    {
      model: Post,
      as: "posts",
      separate: true,
      order: [["createdAt", "DESC"]],
    },
  ],
});
```

Use it when a parent has many children and the JOIN would multiply rows, or when you combine `limit` on the parent with `hasMany` includes. Each separate include adds one query, so it is a trade between one big query and a few smaller ones.

## 123: Why does Sequelize generate a subquery when you use limit with includes?

With a `hasMany` include, the JOIN returns one row per child. If Sequelize just added `LIMIT 10` to that query, you would get 10 joined rows, not 10 parents. So it wraps the parent query in a subquery with the `LIMIT`, and joins the children outside it.

That subquery can be slow, and a `where` on an included model can end up in the wrong place. Your options:

- `separate: true` on the `hasMany` include.
- `subQuery: false` when you know the include doesn't multiply rows (for example `belongsTo` only), or when you accept the limit applying to joined rows.
- Two queries by hand: first get parent IDs with the limit, then load them with includes.

## 124: What does subQuery: false do and what is the risk?

It tells Sequelize to put `LIMIT` and `OFFSET` on the main joined query and not wrap the parent in a subquery.

```js
await Post.findAll({
  include: [{ model: User, as: "author" }], // belongsTo, one row per post
  limit: 20,
  subQuery: false,
});
```

For `belongsTo` and `hasOne` includes it's safe and often faster. With `hasMany` the limit applies to joined rows, so you may get fewer parents than asked and parents with only some of their children. Use it only when you understand the row shape.

## 125: How do Model, QueryInterface and QueryGenerator fit together inside Sequelize?

- `Model` methods (`findAll`, `create`, ...) prepare options, run hooks and validations, and turn results into instances.
- `QueryInterface` is the layer that runs operations like select, insert, createTable or addColumn. It is also what migrations get.
- `QueryGenerator` (one per dialect) builds the actual SQL string for each operation.
- The dialect's `ConnectionManager` gets a connection from the pool and the `Query` class runs the SQL through the driver and formats the result.

Knowing this helps when debugging. If the SQL is wrong, the issue is in options or the generator. If the result shape is wrong, it is in the query formatting or `raw`/`nest` options.

## 126: What happens when the connection pool runs out?

When all `max` connections are busy, new queries wait in a queue. If one can't get a connection within `pool.acquire` ms, Sequelize throws `ConnectionAcquireTimeoutError`.

Common causes:

- Unmanaged transactions that never commit or roll back, which keeps the connection busy forever.
- Queries inside a transaction that forget `{ transaction: t }`. They need a second connection, and with a small pool they can wait on themselves (a deadlock inside the pool).
- Slow queries or long external calls (HTTP, email) inside a transaction.
- A pool that's too small for the traffic.

Fix the leak first. Making the pool bigger only hides the problem and can overload the database.

## 127: How do you size the connection pool across many processes?

Each Node.js process (each cluster worker, container or Lambda) has its own pool. The total possible connections is `pool.max × number of processes`, and that must stay below the database's `max_connections`, minus room for admin tools and migrations.

For example, Postgres with `max_connections = 200`, 20 containers and `max: 10` gives 200 connections, which is already at the limit. In that case lower `max`, or put a pooler like PgBouncer or RDS Proxy in front of the database. Bigger pools are not always faster, since the database itself has limited CPU.

## 128: How do you set up read replicas with Sequelize?

Use the `replication` option. Sequelize sends writes to the `write` server and spreads reads across the `read` servers.

```js
const sequelize = new Sequelize("app", null, null, {
  dialect: "postgres",
  port: 5432,
  replication: {
    read: [
      {
        host: "replica-1.internal",
        username: "reader",
        password: process.env.RO_PW,
      },
      {
        host: "replica-2.internal",
        username: "reader",
        password: process.env.RO_PW,
      },
    ],
    write: {
      host: "primary.internal",
      username: "writer",
      password: process.env.RW_PW,
    },
  },
  pool: { max: 10 },
});
```

Queries inside a transaction always go to the write server. Watch out for replication lag: a read right after a write can return old data. For "read your own writes", run that read in a transaction or with `useMaster: true`.

## 129: How do you handle deadlocks and serialization failures?

Under heavy concurrency the database can abort a transaction with a deadlock error, or a serialization error at `SERIALIZABLE` or `REPEATABLE READ`. The right fix is to retry the whole transaction.

```js
async function withRetry(fn, attempts = 3) {
  for (let i = 1; ; i++) {
    try {
      return await sequelize.transaction(fn);
    } catch (err) {
      const code = err.parent?.code; // Postgres: 40P01 deadlock, 40001 serialization
      if (i < attempts && (code === "40P01" || code === "40001")) {
        await new Promise((r) => setTimeout(r, 50 * i));
        continue;
      }
      throw err;
    }
  }
}
```

To have fewer deadlocks in the first place, lock rows in the same order everywhere (for example by ID) and keep transactions short.

## 130: How do you lock rows with SELECT FOR UPDATE?

Pass `lock` together with a transaction. Other transactions that try to lock the same rows wait until yours finishes.

```js
await sequelize.transaction(async (t) => {
  const account = await Account.findByPk(id, {
    transaction: t,
    lock: t.LOCK.UPDATE,
  });
  account.balance -= amount;
  await account.save({ transaction: t });
});
```

There is also `t.LOCK.SHARE`, and in Postgres `t.LOCK.KEY_SHARE` and `t.LOCK.NO_KEY_UPDATE`. A lock without a transaction is pointless, because the lock is released right after the query.

## 131: How do you build a job queue table with SKIP LOCKED?

`skipLocked: true` makes the select skip rows that other transactions have already locked. Many workers can then pick jobs from one table without blocking each other.

```js
await sequelize.transaction(async (t) => {
  const jobs = await Job.findAll({
    where: { status: "pending" },
    order: [["id", "ASC"]],
    limit: 10,
    lock: t.LOCK.UPDATE,
    skipLocked: true,
    transaction: t,
  });

  for (const job of jobs) {
    await processJob(job);
    await job.update({ status: "done" }, { transaction: t });
  }
});
```

This works in Postgres and MySQL 8+. If processing is slow, mark the jobs as "running" in a short transaction and do the work outside it.

## 132: When should you use pessimistic locking and when optimistic locking?

- Pessimistic locking (`lock: t.LOCK.UPDATE`) blocks other writers while you work. It is good for hot rows with a lot of conflicts, like account balances or stock counts, where retrying is costly.
- Optimistic locking (`version: true`) doesn't block anyone. It checks at save time and fails if someone else changed the row. It is good when conflicts are rare, like editing a profile or a document in a UI.

Optimistic locking is easier on the database but needs retry or "reload and show conflict" logic in your app.

## 133: Where can SQL injection still happen in a Sequelize app?

Normal finder options are escaped, but there are holes:

- `sequelize.literal()` with user input.
- Raw `sequelize.query()` with string concatenation.
- Passing user input as a column or direction in `order`, `attributes` or `group` without checking it.
- Passing a whole `req.query` object as `where`, which lets users send operators.

```js
// bad
await Post.findAll({ order: literal(req.query.sort) });

// good: allow list
const sortable = { newest: [["createdAt", "DESC"]], title: [["title", "ASC"]] };
await Post.findAll({ order: sortable[req.query.sort] ?? sortable.newest });
```

Keep Sequelize updated too, since injection bugs have been found and fixed in v6 releases over the years.

## 134: Why is passing req.body or req.query straight into Sequelize dangerous?

There are two different problems:

- Mass assignment: `User.create(req.body)` lets a user set any column, like `role: 'admin'`. Fix it with `fields` or by picking fields yourself.
- Query injection: `User.findAll({ where: req.query })` lets a client send nested objects. Sequelize only accepts operators as symbols (`Op.gt`), so a string key like `"$gt"` is not treated as an operator in v6 by default. But a client can still query any column, including ones like `passwordResetToken`.

Always build `where` from known, validated fields. A schema validator like Zod or Joi in front of the handler helps a lot.

## 135: Why did Sequelize switch from string operators to symbol operators?

Old versions allowed operators as strings like `$gt`. If you passed user JSON into `where`, an attacker could send `{ "password": { "$ne": "" } }` and change the meaning of the query.

Since v5, operators are `Symbol`s (`Op.gt`). JSON from a request can't contain symbols, so user input can't sneak in operators. String aliases can still be turned on with `operatorsAliases`, but that brings the old risk back and should be avoided.

## 136: How do you insert or update many rows efficiently?

Use `bulkCreate` with `updateOnDuplicate` (MySQL, MariaDB, SQLite, Postgres) or `ignoreDuplicates`.

```js
await Product.bulkCreate(rows, {
  updateOnDuplicate: ["price", "stock", "updatedAt"],
  // Postgres/SQLite: which unique columns define a conflict
  conflictAttributes: ["sku"],
});
```

Split very large arrays into chunks (for example 1,000 rows each), since one huge statement can hit parameter limits or packet size limits. Remember that `bulkCreate` does not run per-row hooks or validations unless you pass `individualHooks` or `validate`.

## 137: How do you process millions of rows without running out of memory?

Don't load them all with one `findAll()`. Read them in batches with keyset pagination, using the last seen ID.

```js
async function eachBatch(batchSize, handler) {
  let lastId = 0;
  for (;;) {
    const rows = await Event.findAll({
      where: { id: { [Op.gt]: lastId } },
      order: [["id", "ASC"]],
      limit: batchSize,
      raw: true,
    });
    if (rows.length === 0) break;
    await handler(rows);
    lastId = rows[rows.length - 1].id;
  }
}
```

Keyset pagination stays fast on deep pages, unlike `OFFSET`, which has to skip all earlier rows. `raw: true` also saves a lot of memory. If you need a true stream, use the driver (for example `pg-query-stream`) directly.

## 138: Why is OFFSET pagination slow on large tables?

For `OFFSET 100000 LIMIT 20`, the database still has to find and throw away the first 100,000 rows. The deeper the page, the slower it gets. Also, if rows are added while a user pages, items can show up twice or get skipped.

Keyset (cursor) pagination fixes both. You remember the sort key of the last row and ask for rows after it:

```js
await Post.findAll({
  where: {
    [Op.or]: [
      { createdAt: { [Op.lt]: cursor.createdAt } },
      { createdAt: cursor.createdAt, id: { [Op.lt]: cursor.id } },
    ],
  },
  order: [
    ["createdAt", "DESC"],
    ["id", "DESC"],
  ],
  limit: 20,
});
```

You need an index on `(createdAt, id)` for this to be fast.

## 139: How do you run code only after a transaction commits?

Use `t.afterCommit()`. It's the right place for side effects like sending an email or publishing an event, because if the transaction rolls back, the callback never runs.

```js
await sequelize.transaction(async (t) => {
  const order = await Order.create(data, { transaction: t });
  t.afterCommit(() => queue.add("send-receipt", { orderId: order.id }));
});
```

Inside a hook you can use `options.transaction.afterCommit(...)`, but check that `options.transaction` exists first. For strong guarantees (the event must never be lost), use the outbox pattern: write the event to a table in the same transaction and publish it from there.

## 140: What problems can hooks cause in a large codebase?

- They are hidden. Someone reading `User.create()` doesn't see that it also sends an email.
- They don't run for bulk methods or raw queries unless you ask for it, so behavior differs by how the code was called.
- A hook that does external calls slows every write and can fail the write.
- A hook that runs queries must pass `options.transaction`, or it runs outside the transaction and can even wait on a lock held by that transaction.

```js
User.afterCreate(async (user, options) => {
  await AuditLog.create(
    { action: "user.created", userId: user.id },
    { transaction: options.transaction },
  );
});
```

Keep hooks small and limited to data shaping, and put business workflows in services where they can be seen.

## 141: How does paranoid mode interact with unique indexes?

With soft deletes the deleted row is still in the table. If `email` is unique, a user who deleted their account can't sign up again with the same email, because the old row still holds it.

Common fixes:

- A partial unique index that only covers rows with `deletedAt IS NULL` (Postgres, SQLite).
- A unique index on `(email, deletedAt)`. This doesn't fully work in Postgres, since `NULL`s are not equal to each other, so two active rows could exist.
- Changing the email on delete, like appending the ID.

```js
await queryInterface.addIndex("Users", ["email"], {
  unique: true,
  where: { deletedAt: null },
  name: "users_email_active_unique",
});
```

## 142: How does paranoid mode work with includes?

Included paranoid models also get `deletedAt IS NULL` in their join condition, so soft deleted children are hidden. If you want them, set `paranoid: false` on that include.

```js
await User.findAll({
  include: [{ model: Post, as: "posts", paranoid: false }],
});
```

Raw queries and database `CASCADE` don't know about paranoid mode. A database cascade won't fire on soft delete, because a soft delete is an `UPDATE`, not a `DELETE`.

## 143: How do you change the schema with zero downtime?

The usual approach is "expand and contract", where old and new code can both run against the schema at each step.

1. Expand: add new columns or tables as nullable or with a default. Don't rename or drop anything yet.
2. Deploy code that writes to both old and new places and reads from the old one.
3. Backfill old rows in batches.
4. Deploy code that reads from the new place.
5. Contract: drop the old column in a later migration.

Other tips for Postgres: create indexes with `concurrently: true` in `addIndex` (outside a transaction), add `NOT NULL` only after backfill, and watch for migrations that rewrite the whole table or take long locks.

## 144: How do you run migrations from code instead of the CLI?

Use Umzug, the library that `sequelize-cli` uses under the hood. This is handy for running migrations at app start, in tests, or with TypeScript migrations.

```js
const { Umzug, SequelizeStorage } = require("umzug");

const umzug = new Umzug({
  migrations: { glob: "migrations/*.js" },
  context: sequelize.getQueryInterface(),
  storage: new SequelizeStorage({ sequelize }),
  logger: console,
});

await umzug.up();
```

With the Umzug v3 API, migration functions get `{ context }` and not `(queryInterface, Sequelize)`, so the files look slightly different from CLI ones unless you write a resolver for them.

## 145: What can go wrong if migrations run at app startup in many instances?

If 10 containers start at once and each runs migrations, they can all try to apply the same migration at the same time. You can get duplicate errors, half applied changes, or locked tables.

Safer options:

- Run migrations as a separate step in the deploy pipeline before the new app version starts.
- If they must run at startup, take a lock first, like a Postgres advisory lock (`SELECT pg_advisory_lock(12345)`), so only one instance runs them.

## 146: Why should you not use sync({ alter: true }) in production?

`alter` compares models with the table and runs `ALTER TABLE` to make them match. It can drop columns, change types and lose data, and it doesn't know about renames (a rename looks like "drop old column, add new one"). It also gives you no history, no review step and no rollback.

Migrations are reviewed in code, run in a fixed order, and can be tested before production. Use `sync` only for local prototyping and tests.

## 147: What changes in Sequelize v7?

v7 is still in alpha at the time of writing, but the main changes are:

- New package name `@sequelize/core`, and each dialect has its own package like `@sequelize/postgres`.
- The constructor takes a dialect class: `new Sequelize({ dialect: PostgresDialect, ... })`.
- TypeScript first, with decorators to define models (`@Attribute`, `@PrimaryKey`, `@NotNull`, and so on).
- Transactions use `AsyncLocalStorage` by default, so you don't need `cls-hooked`.
- Many deprecated options and behaviors were removed, and supported Node.js and database versions were raised.

For production apps today, v6 is still the safe choice.

## 148: Why are BIGINT and DECIMAL values returned as strings?

JavaScript numbers can't safely hold integers above `2^53 - 1` or decimals without rounding. So drivers like `pg` return `BIGINT` (int8) and `DECIMAL`/`NUMERIC` as strings to avoid silent precision loss. `COUNT()` in Postgres is also a `BIGINT`, so it comes back as a string.

Options:

- Keep strings for money and use a decimal library (`decimal.js`, `big.js`).
- Convert with `Number()` when you know the values are small.
- In Postgres you can tell `pg` to parse int8 as a number with `pg.types.setTypeParser(20, Number)`, but only if values stay below `2^53`.

Never use `FLOAT` for money.

## 149: What time zone problems can happen with Sequelize?

- `DataTypes.DATE` in MySQL is `DATETIME`, which has no zone. Sequelize converts using the `timezone` option, so if apps use different settings, the same row reads as different times.
- In Postgres `DATE` is `TIMESTAMP WITH TIME ZONE`, which is safer.
- Raw queries skip Sequelize's conversion.
- `DATEONLY` comes back as a string, and turning it into a `Date` in a non-UTC server can move it to the previous day.

Keep everything in UTC, use `TIMESTAMPTZ` in Postgres, and only convert for display.

## 150: How do you index and query JSONB well in Postgres?

Use a GIN index for containment queries, and an expression index for one hot key.

```js
// migration
await queryInterface.addIndex("Events", ["meta"], {
  using: "gin",
  operator: "jsonb_path_ops",
  name: "events_meta_gin",
});
await queryInterface.sequelize.query(
  `CREATE INDEX events_meta_type_idx ON "Events" ((meta->>'type'))`,
);

// query that can use the GIN index
await Event.findAll({ where: { meta: { [Op.contains]: { type: "click" } } } });
```

If you filter or sort on a JSON field all the time, it should probably be a real column.

## 151: How does upsert decide which row to update?

It relies on the database's conflict handling, so it needs a primary key or unique constraint on the columns you send. In Postgres and SQLite it builds `INSERT ... ON CONFLICT (cols) DO UPDATE`. By default it uses the primary key or the unique keys it finds on the model, and you can choose with `conflictFields`.

```js
await Setting.upsert(
  { userId: 1, key: "theme", value: "dark" },
  { conflictFields: ["userId", "key"] },
);
```

If no matching unique index exists in the database, Postgres throws "there is no unique or exclusion constraint matching the ON CONFLICT specification". Also, `upsert` runs `beforeUpsert`/`afterUpsert` hooks, not the create or update hooks.

## 152: Why can findOrCreate still create duplicates or fail?

`findOrCreate` does a select and then an insert inside a transaction. Under default isolation, two requests can both see "no row" and both try to insert. Without a unique index you get duplicates. With a unique index the second insert fails, and Sequelize may throw a `UniqueConstraintError`.

Safer patterns:

- Always have a unique index on the lookup columns.
- Use `upsert` or `bulkCreate` with `ignoreDuplicates`, then select.
- Catch `UniqueConstraintError` and retry the find.

`findCreateFind` is another built-in option. It tries find, then create, then find again on conflict, and doesn't open its own transaction.

## 153: What is minifyAliases and when do you need it?

When you nest includes, Sequelize builds column aliases like `posts->comments->author.name`. Postgres cuts identifiers at 63 characters, so long aliases get truncated and can collide, which gives wrong or missing data.

`minifyAliases: true` (in the constructor or per query) replaces long aliases with short ones like `_0`, `_1` and maps them back when reading results.

```js
const sequelize = new Sequelize(url, { minifyAliases: true });
```

Keeping association aliases short also helps.

## 154: How do you design multi-tenancy with Sequelize?

Three common models:

- Shared tables with a `tenantId` column. Simplest to run. Every query must filter by tenant, so put it in a scope and add `tenantId` to indexes. Postgres row level security can add a safety net.
- Schema per tenant (Postgres). Use `Model.schema(tenantSchema)` or set `search_path` per request. Better isolation, but migrations must run for each schema.
- Database per tenant. Strongest isolation. You need one `Sequelize` instance (and pool) per tenant, so connection count and migrations become the hard part.

```js
function forTenant(tenantId) {
  return Invoice.scope({ method: ["tenant", tenantId] });
}
```

The main risk in the shared model is one missing filter leaking data between tenants, so test that path well.

## 155: How do you use Sequelize in AWS Lambda?

Each Lambda container keeps its own pool, and frozen containers keep connections open on the database. The Sequelize docs suggest:

- Create the `Sequelize` instance outside the handler so warm calls reuse it.
- Use a tiny pool, for example `max: 2`, `min: 0`, `idle: 0`, `acquire: 3000`, and `evict` equal to the function timeout.
- Connections can die while the container is frozen. The docs show a pattern where each call starts with `sequelize.connectionManager.initPools()` and ends with `await sequelize.connectionManager.close()`, so no connection is left open between calls.

```js
let sequelize;

exports.handler = async (event) => {
  if (!sequelize) {
    sequelize = new Sequelize(process.env.DATABASE_URL, {
      pool: { max: 2, min: 0, idle: 0, acquire: 3000, evict: 30000 },
    });
  }
  // handle the request
};
```

With many parallel Lambdas, put RDS Proxy or PgBouncer in front of the database.

## 156: How do you find out why a Sequelize query is slow?

1. Log queries with `benchmark: true` to see their time.
2. Copy the SQL and run `EXPLAIN ANALYZE` in the database.
3. Look for full table scans, missing indexes on foreign keys and filters, huge row counts from joins, and subqueries caused by `limit` with includes.
4. Check what Sequelize fetches: select only needed columns, use `raw: true` for read-only lists, and use `separate: true` or split queries for big `hasMany` joins.

```js
const sequelize = new Sequelize(url, {
  benchmark: true,
  logging: (sql, ms) => {
    if (ms > 200) logger.warn({ ms, sql }, "slow query");
  },
});
```

Sometimes the fastest fix is a hand-written raw query for one hot endpoint.

## 157: Does Sequelize create indexes for foreign keys?

No. Associations create foreign key constraints (with `sync()`), but Postgres doesn't index the foreign key column on its own. MySQL InnoDB does create one if needed.

Without an index, `include` joins and `getPosts()` scan the whole child table, and deleting a parent with `CASCADE` can be very slow. Add indexes on foreign key columns in your migrations:

```js
await queryInterface.addIndex("Posts", ["userId"]);
```

## 158: How do you avoid pulling too much data with includes?

- Set `attributes` on each include, and use `through: { attributes: [] }` for join tables.
- Avoid `include: { all: true }`.
- Don't include a big `hasMany` just to count it. Use a subquery with `literal` or a separate `count()`.

```js
await User.findAll({
  attributes: {
    include: [
      [
        literal(
          '(SELECT COUNT(*) FROM "Posts" p WHERE p."userId" = "User"."id")',
        ),
        "postCount",
      ],
    ],
  },
});
```

- Use `raw: true, nest: true` for read-only API responses to skip building instances.

## 159: Why is building model instances expensive and when should you skip it?

For every row Sequelize creates an object, copies data values, sets up getters and tracks changes. With includes it also has to group joined rows into nested objects. For a few rows this cost is small, but for 50,000 rows it can use a lot of CPU and memory and block the event loop.

For read-only lists, reports and exports, use `raw: true` (with `nest: true` if you include models), or `sequelize.query()` with `QueryTypes.SELECT`. Keep instances for code that changes and saves data.

## 160: How do you handle long-running transactions safely?

Long transactions hold locks and connections and, in Postgres, stop vacuum from cleaning up old rows. Rules of thumb:

- Never call external APIs, send email or wait on users inside a transaction.
- Read and prepare data outside, then open a short transaction just for the writes.
- Set a statement timeout in the database, for example `dialectOptions: { statement_timeout: 5000 }` for Postgres, so a stuck query doesn't hold a lock forever.
- Monitor connections that are "idle in transaction", which usually means an unmanaged transaction was never closed.

## 161: What are savepoints and how do nested transactions work?

A savepoint is a marker inside a transaction that you can roll back to without losing the whole transaction. In Sequelize, starting a transaction while passing a parent one creates a savepoint.

```js
await sequelize.transaction(async (t) => {
  await Order.create(data, { transaction: t });

  try {
    await sequelize.transaction({ transaction: t }, async (sp) => {
      await LoyaltyPoints.create(points, { transaction: sp });
    });
  } catch (err) {
    // only the savepoint is rolled back, the order stays
  }
});
```

The savepoint must be finished before the outer transaction commits. If the outer one rolls back, everything inside it is rolled back too.

## 162: What is the retry option on the Sequelize constructor?

Sequelize can retry queries that fail with certain errors. You set `retry.max` and `retry.match` (a list of error classes, names or regexes).

```js
const { ConnectionError, TimeoutError } = require("sequelize");

const sequelize = new Sequelize(url, {
  retry: {
    max: 3,
    match: [ConnectionError, TimeoutError, /SQLITE_BUSY/],
  },
});
```

Be careful: retrying single queries inside a transaction rarely makes sense, because after an error the transaction is usually aborted. Retrying non-idempotent writes can also create duplicates. For deadlocks, retry the whole transaction instead.

## 163: How do you keep a counter in sync, like a comment count on a post?

Options, from simplest:

- Count on read with `COUNT(*)` and an index. Always correct, can be slow at scale.
- Keep a `commentCount` column and update it with `increment`/`decrement` in the same transaction as the insert or delete.
- Use a database trigger, which also catches raw SQL and other apps.

```js
await sequelize.transaction(async (t) => {
  await Comment.create({ postId, body }, { transaction: t });
  await Post.increment("commentCount", {
    where: { id: postId },
    transaction: t,
  });
});
```

Use `increment` (SQL `count + 1`), not read-modify-write, or concurrent requests will lose updates. Hooks for this are fragile because bulk operations skip them by default.

## 164: When are database triggers better than Sequelize hooks?

Hooks only run when the write goes through Sequelize model methods. Raw queries, bulk methods without `individualHooks`, migrations, other services and manual SQL all skip them.

Triggers run inside the database for every write, so they're better for rules that must always hold, like audit tables, `updatedAt` columns, or denormalized counters. Hooks are better for app logic that needs Node.js code or other services. The cost of triggers is that the logic is less visible to JavaScript developers and needs migrations to change.

## 165: How do you query tree or hierarchical data?

Sequelize can nest a fixed number of levels with includes, but for a tree of any depth use a recursive CTE with a raw query.

```js
const rows = await sequelize.query(
  `WITH RECURSIVE tree AS (
     SELECT id, name, "parentId", 0 AS depth FROM "Categories" WHERE id = :rootId
     UNION ALL
     SELECT c.id, c.name, c."parentId", t.depth + 1
     FROM "Categories" c JOIN tree t ON c."parentId" = t.id
   )
   SELECT * FROM tree ORDER BY depth`,
  { replacements: { rootId }, type: QueryTypes.SELECT },
);
```

For read-heavy trees, you can also store a materialized path (like `/1/4/9/`) or use Postgres `ltree`.

## 166: How do you set up composite primary keys?

Mark more than one attribute with `primaryKey: true`. Sequelize won't add the default `id`.

```js
const OrderItem = sequelize.define("OrderItem", {
  orderId: { type: DataTypes.INTEGER, primaryKey: true },
  productId: { type: DataTypes.INTEGER, primaryKey: true },
  quantity: DataTypes.INTEGER,
});

await OrderItem.findOne({ where: { orderId: 1, productId: 9 } });
```

`findByPk` only works with a single primary key, so use `findOne` with both columns. Associations that point to a composite key are not well supported in v6, so many teams add a surrogate `id` and a unique index on the pair.

## 167: Should defaults live in the model or in the database?

`defaultValue` in a model is applied by Sequelize in JavaScript, so it doesn't help raw SQL, other services or migrations that insert data. A database default (`DEFAULT now()`, `gen_random_uuid()`) works for every writer.

A good rule: set the default in the migration so the database owns it, and mirror it in the model so instances have the value before saving. One catch: for database-only defaults, Sequelize may not know the value after `create()` unless the dialect supports `RETURNING`, so you might need `reload()`.

## 168: Why do TypeScript class fields break Sequelize models?

Sequelize defines getters and setters for attributes on the model prototype. If you write `public name!: string;` as a class field, and your build uses `useDefineForClassFields` (the default for modern targets), the class field is created on each instance and hides the getter. Then `user.name` is `undefined` and setting it doesn't mark the field as changed.

The fix is to use `declare`, which only adds a type and emits no code:

```ts
class User extends Model<InferAttributes<User>, InferCreationAttributes<User>> {
  declare name: string;
}
```

## 169: How do you write fast, isolated tests against a real database?

One idea is to wrap each test in a transaction and roll it back. In v6 that only works if the code under test picks up the transaction, which means CLS and running the test inside the transaction's context. That gets tricky fast.

A simpler and very reliable option is truncating all tables between tests:

```js
afterEach(async () => {
  await sequelize.truncate({ cascade: true, restartIdentity: true });
});
```

Also run tests against the same database engine and version as production, for example in Docker, so dialect differences don't hide bugs.

## 170: How do you shut down a Sequelize app gracefully?

On `SIGTERM`, stop accepting new requests, wait for running requests to finish, then close the pool.

```js
const server = app.listen(3000);

process.on("SIGTERM", () => {
  server.close(async () => {
    await sequelize.close();
    process.exit(0);
  });
});
```

If you close the pool first, in-flight requests fail with "ConnectionManager.getConnection was called after the connection manager was closed". In Kubernetes, also make sure the termination grace period is long enough for slow requests.

## 171: How do you add your own data type or behavior for a column?

The simplest way is a getter and setter on a standard type. For example, store money as integer cents but expose it as a decimal string.

```js
sequelize.define("Payment", {
  amount: {
    type: DataTypes.INTEGER, // cents
    get() {
      const cents = this.getDataValue("amount");
      return cents == null ? null : (cents / 100).toFixed(2);
    },
    set(value) {
      this.setDataValue("amount", Math.round(Number(value) * 100));
    },
  },
});
```

Fully custom `DataTypes` classes are possible in v6 by extending `DataTypes.ABSTRACT`, but they rely on internal APIs that change between versions, so getters and setters are usually the better choice.

## 172: How would you debug data that looks wrong after an include?

Check these in order:

1. Turn on logging and read the generated SQL. Look at the JOIN conditions and where `WHERE` and `LIMIT` ended up.
2. Check that the alias in `include` matches the association's `as`. A wrong alias throws, but a wrong association can still match.
3. Look for a `defaultScope` on the included model that adds filters.
4. Check for paranoid models hiding soft deleted children.
5. Look for long alias names that Postgres truncated (fix with `minifyAliases`).
6. Check if `raw: true` without `nest: true` flattened the results.

Running the logged SQL directly in a database client usually shows the problem quickly.

## 173: How do you handle circular foreign keys between two tables?

Example: `User` belongs to a `Team`, and `Team` has an `ownerId` that points to a `User`. With constraints on both, `sync()` can't decide which table to create first, and inserts need both rows to exist.

Fixes:

- Set `constraints: false` on one side and add that constraint in a later migration.
- Make one of the foreign keys nullable, insert the first row, then update it with the second row's ID in the same transaction.
- In Postgres, make the constraint `DEFERRABLE INITIALLY DEFERRED` so it's checked only at commit.

## 174: How do you keep an audit trail of changes?

A common approach is an `afterUpdate` and `afterDestroy` hook that writes to an audit table, using `changed()` and `previous()` to see what changed.

```js
Order.afterUpdate(async (order, options) => {
  const changes = {};
  for (const key of order.changed() || []) {
    changes[key] = { from: order.previous(key), to: order.get(key) };
  }
  await AuditLog.create(
    { table: "Orders", rowId: order.id, changes, userId: options.userId },
    { transaction: options.transaction },
  );
});

await order.update({ status: "paid" }, { userId: req.user.id });
```

Remember bulk updates skip this unless `individualHooks: true`. If the audit must catch every change, including raw SQL, use database triggers instead.

## 175: A findAll with several hasMany includes is very slow. What do you do?

Joining two `hasMany` associations creates a cartesian product. A user with 50 posts and 200 comments returns 10,000 rows, which Sequelize then has to group back into objects.

Fixes:

- Use `separate: true` on each `hasMany`, so each is its own `IN (...)` query.
- Only include what the endpoint needs and limit `attributes`.
- Paginate the parents.
- Load children in separate requests in the API if the client doesn't need everything at once.

After the change, check with `EXPLAIN ANALYZE` and compare query times in the logs.

## 176: Two users buy the last item at the same time. How do you stop overselling?

Make the stock check and the decrement atomic. Two good options:

```js
// 1. conditional update: only succeeds if stock is still there
await sequelize.transaction(async (t) => {
  const [count] = await Product.update(
    { stock: literal("stock - 1") },
    { where: { id: productId, stock: { [Op.gt]: 0 } }, transaction: t },
  );
  if (count === 0) throw new Error("Out of stock");
  await Order.create({ productId, userId }, { transaction: t });
});

// 2. lock the row first
await sequelize.transaction(async (t) => {
  const p = await Product.findByPk(productId, {
    lock: t.LOCK.UPDATE,
    transaction: t,
  });
  if (p.stock < 1) throw new Error("Out of stock");
  await p.decrement("stock", { transaction: t });
  await Order.create({ productId, userId }, { transaction: t });
});
```

A database `CHECK (stock >= 0)` constraint adds a last line of defense.

## 177: An API sometimes hangs and then returns ConnectionAcquireTimeoutError. How do you investigate?

1. Look in the database for sessions that are "idle in transaction" (in Postgres, `pg_stat_activity`). They point to transactions that were opened and never closed.
2. Search the code for unmanaged `sequelize.transaction()` calls where an error path skips `rollback()`.
3. Look for queries inside a managed transaction callback that are missing `{ transaction: t }`. With a small pool they wait for a connection that the transaction itself holds.
4. Check for slow external calls inside transactions.
5. Compare `pool.max` and the number of instances with the database's connection limit.

Turning on CLS (or moving to v7) removes the "forgot to pass the transaction" class of bugs.

## 178: How do you move a large Sequelize codebase from v6 to v7 later?

- Wait for v7 to be stable and check the official upgrade guide.
- First clean up deprecation warnings in v6, since many removed features are already deprecated there.
- Remove `operatorsAliases`, string operators and `cls-hooked` setup.
- Switch imports to `@sequelize/core` and install the dialect package.
- Run the full test suite against a real database, and pay attention to association options, default scopes and raw query results, where behavior changed.

Doing it one service or module at a time is easier than a big switch.

## 179: How do you handle a migration that must transform data in a huge table?

Don't load the whole table into Node.js inside one migration. Instead:

- Do the transform in SQL when possible (`UPDATE ... SET new_col = ...`), which runs inside the database.
- For a big table, update in batches by ID range, with each batch in its own short transaction, so locks stay short and replication doesn't fall far behind.
- Separate schema changes (fast) from the data backfill (slow). The backfill can be a script or job you can pause and resume, not a migration that blocks the deploy.

```js
const maxId = await User.max("id");

for (let lastId = 0; lastId < maxId; lastId += 5000) {
  await sequelize.query(
    `UPDATE "Users" SET "emailLower" = LOWER(email)
     WHERE id > :lastId AND id <= :lastId + 5000`,
    { replacements: { lastId } },
  );
}
```

## 180: When would you not use Sequelize, or skip the ORM for part of an app?

Sequelize is a good fit for CRUD apps, admin panels and business logic with clear relations. It is a weaker fit for:

- Heavy reporting with window functions, CTEs and complex aggregates. Raw SQL or a query builder like Knex is clearer.
- Very hot paths where every millisecond counts and instance building is too costly.
- Bulk data pipelines, which are better done with COPY, streams or database tools.
- Projects that want strict compile-time types for every query, where Prisma, Drizzle or Kysely may fit better.

Mixing is fine: use models for most of the app and `sequelize.query()` for the few queries where SQL is simply the better tool.
