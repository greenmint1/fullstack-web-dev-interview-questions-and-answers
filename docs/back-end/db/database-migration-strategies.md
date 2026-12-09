# Database Migration Strategies Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about database migrations: 50 easy, 50 moderate and 50 advanced. It covers schema changes, the expand and contract pattern, zero-downtime releases, backfills, and tools such as Prisma Migrate, Knex, Drizzle Kit, Flyway and Liquibase. Code examples use JavaScript and Node.js, with SQL where the schema change needs it.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a database migration?](#1-what-is-a-database-migration)
- [2: Why do teams use migrations instead of changing the database by hand?](#2-why-do-teams-use-migrations-instead-of-changing-the-database-by-hand)
- [3: What is a schema migration?](#3-what-is-a-schema-migration)
- [4: What is a data migration?](#4-what-is-a-data-migration)
- [5: What is the difference between a schema migration and a data migration?](#5-what-is-the-difference-between-a-schema-migration-and-a-data-migration)
- [6: What is a migration file?](#6-what-is-a-migration-file)
- [7: What do the up and down parts of a migration mean?](#7-what-do-the-up-and-down-parts-of-a-migration-mean)
- [8: Where do migration tools store their history?](#8-where-do-migration-tools-store-their-history)
- [9: What does it mean that migrations are applied in order?](#9-what-does-it-mean-that-migrations-are-applied-in-order)
- [10: What is a pending migration?](#10-what-is-a-pending-migration)
- [11: How do you create a migration with Knex?](#11-how-do-you-create-a-migration-with-knex)
- [12: What does a basic Knex migration file look like?](#12-what-does-a-basic-knex-migration-file-look-like)
- [13: How do you apply Knex migrations?](#13-how-do-you-apply-knex-migrations)
- [14: How do you create a migration with Prisma Migrate?](#14-how-do-you-create-a-migration-with-prisma-migrate)
- [15: How do you apply Prisma migrations in production?](#15-how-do-you-apply-prisma-migrations-in-production)
- [16: What does prisma migrate reset do?](#16-what-does-prisma-migrate-reset-do)
- [17: How do you generate and apply a migration with Drizzle Kit?](#17-how-do-you-generate-and-apply-a-migration-with-drizzle-kit)
- [18: What does drizzle-kit push do?](#18-what-does-drizzle-kit-push-do)
- [19: How do you create a migration with Flyway?](#19-how-do-you-create-a-migration-with-flyway)
- [20: What is a versioned migration in Flyway?](#20-what-is-a-versioned-migration-in-flyway)
- [21: How do you create a migration with Liquibase?](#21-how-do-you-create-a-migration-with-liquibase)
- [22: How do you apply Liquibase changes?](#22-how-do-you-apply-liquibase-changes)
- [23: What is a baseline in a migration tool?](#23-what-is-a-baseline-in-a-migration-tool)
- [24: What is a checksum in migrations?](#24-what-is-a-checksum-in-migrations)
- [25: Why should you not edit a migration that has already been applied?](#25-why-should-you-not-edit-a-migration-that-has-already-been-applied)
- [26: What is idempotent migration code?](#26-what-is-idempotent-migration-code)
- [27: How do you add a column to an existing table?](#27-how-do-you-add-a-column-to-an-existing-table)
- [28: Why is a new column with a default value sometimes slow?](#28-why-is-a-new-column-with-a-default-value-sometimes-slow)
- [29: What is a foreign key constraint?](#29-what-is-a-foreign-key-constraint)
- [30: How do you add an index in a migration?](#30-how-do-you-add-an-index-in-a-migration)
- [31: What is a rollback?](#31-what-is-a-rollback)
- [32: Should you always write a down migration?](#32-should-you-always-write-a-down-migration)
- [33: What is the difference between migrate dev and migrate deploy in Prisma?](#33-what-is-the-difference-between-migrate-dev-and-migrate-deploy-in-prisma)
- [34: What is a seed file?](#34-what-is-a-seed-file)
- [35: Should seed data be in a migration?](#35-should-seed-data-be-in-a-migration)
- [36: Why do migration tools use a lock?](#36-why-do-migration-tools-use-a-lock)
- [37: Where should migrations run in a deployment?](#37-where-should-migrations-run-in-a-deployment)
- [38: Why take a backup before running a migration?](#38-why-take-a-backup-before-running-a-migration)
- [39: What is a transaction in a migration?](#39-what-is-a-transaction-in-a-migration)
- [40: Can every database run schema changes inside a transaction?](#40-can-every-database-run-schema-changes-inside-a-transaction)
- [41: What is a migration conflict in Git?](#41-what-is-a-migration-conflict-in-git)
- [42: How do you name migration files well?](#42-how-do-you-name-migration-files-well)
- [43: What is the expand and contract pattern in one sentence?](#43-what-is-the-expand-and-contract-pattern-in-one-sentence)
- [44: What is a schema drift?](#44-what-is-a-schema-drift)
- [45: How do you check which migrations have been applied with Flyway?](#45-how-do-you-check-which-migrations-have-been-applied-with-flyway)
- [46: What does a migration failure look like in a deploy?](#46-what-does-a-migration-failure-look-like-in-a-deploy)
- [47: Should you run migrations from the application code at startup?](#47-should-you-run-migrations-from-the-application-code-at-startup)
- [48: What is a migration in terms of environments?](#48-what-is-a-migration-in-terms-of-environments)
- [49: What does a create table migration usually include?](#49-what-does-a-create-table-migration-usually-include)
- [50: Why should a migration be small?](#50-why-should-a-migration-be-small)

### Moderate Questions (51-100)

- [51: What is the expand and contract pattern?](#51-what-is-the-expand-and-contract-pattern)
- [52: Why is expand and contract needed for zero-downtime deploys?](#52-why-is-expand-and-contract-needed-for-zero-downtime-deploys)
- [53: How do you rename a column with zero downtime?](#53-how-do-you-rename-a-column-with-zero-downtime)
- [54: Why do you avoid dropping a column right away?](#54-why-do-you-avoid-dropping-a-column-right-away)
- [55: What is a backfill?](#55-what-is-a-backfill)
- [56: How do you run a backfill safely on a large table?](#56-how-do-you-run-a-backfill-safely-on-a-large-table)
- [57: What is a batch update by primary key range?](#57-what-is-a-batch-update-by-primary-key-range)
- [58: Why is a single UPDATE on a huge table risky?](#58-why-is-a-single-update-on-a-huge-table-risky)
- [59: How do you write a batched backfill in Node.js with Knex?](#59-how-do-you-write-a-batched-backfill-in-nodejs-with-knex)
- [60: What is a zero-downtime migration?](#60-what-is-a-zero-downtime-migration)
- [61: What does it mean for a migration to be backward compatible?](#61-what-does-it-mean-for-a-migration-to-be-backward-compatible)
- [62: Why are new columns added as nullable first?](#62-why-are-new-columns-added-as-nullable-first)
- [63: How do you add a NOT NULL column safely to a large table?](#63-how-do-you-add-a-not-null-column-safely-to-a-large-table)
- [64: What is the NOT VALID option in PostgreSQL?](#64-what-is-the-not-valid-option-in-postgresql)
- [65: How do you add an index on a large PostgreSQL table without blocking writes?](#65-how-do-you-add-an-index-on-a-large-postgresql-table-without-blocking-writes)
- [66: What is the risk of CREATE INDEX on a busy table?](#66-what-is-the-risk-of-create-index-on-a-busy-table)
- [67: How do you change a column type safely?](#67-how-do-you-change-a-column-type-safely)
- [68: Why can changing a column type lock a table?](#68-why-can-changing-a-column-type-lock-a-table)
- [69: What is a lock timeout in a migration?](#69-what-is-a-lock-timeout-in-a-migration)
- [70: How do you set a lock timeout in a PostgreSQL migration?](#70-how-do-you-set-a-lock-timeout-in-a-postgresql-migration)
- [71: How do you handle a migration that fails halfway through a data backfill?](#71-how-do-you-handle-a-migration-that-fails-halfway-through-a-data-backfill)
- [72: What is the difference between a schema migration and a data backfill in release planning?](#72-what-is-the-difference-between-a-schema-migration-and-a-data-backfill-in-release-planning)
- [73: How do you test migrations before production?](#73-how-do-you-test-migrations-before-production)
- [74: What should a CI pipeline check for migrations?](#74-what-should-a-ci-pipeline-check-for-migrations)
- [75: How do you handle a migration that needs a long time on a large table?](#75-how-do-you-handle-a-migration-that-needs-a-long-time-on-a-large-table)
- [76: What is the risk of deploying the app before the migration?](#76-what-is-the-risk-of-deploying-the-app-before-the-migration)
- [77: What is the risk of deploying the migration before the app?](#77-what-is-the-risk-of-deploying-the-migration-before-the-app)
- [78: How do you migrate data between two tables in one database?](#78-how-do-you-migrate-data-between-two-tables-in-one-database)
- [79: How do you verify that a data migration worked?](#79-how-do-you-verify-that-a-data-migration-worked)
- [80: What is a dual write?](#80-what-is-a-dual-write)
- [81: What are the risks of dual writes?](#81-what-are-the-risks-of-dual-writes)
- [82: How does a feature flag help with migrations?](#82-how-does-a-feature-flag-help-with-migrations)
- [83: What is a shadow read?](#83-what-is-a-shadow-read)
- [84: How do you migrate a large table from MySQL to PostgreSQL?](#84-how-do-you-migrate-a-large-table-from-mysql-to-postgresql)
- [85: What is change data capture?](#85-what-is-change-data-capture)
- [86: What is a cutover?](#86-what-is-a-cutover)
- [87: How do you decide between a big bang migration and a phased migration?](#87-how-do-you-decide-between-a-big-bang-migration-and-a-phased-migration)
- [88: How do you roll back a data migration?](#88-how-do-you-roll-back-a-data-migration)
- [89: What is a migration script written in Node.js for a one-time data job?](#89-what-is-a-migration-script-written-in-nodejs-for-a-one-time-data-job)
- [90: Should one-time data scripts go in the migration folder?](#90-should-one-time-data-scripts-go-in-the-migration-folder)
- [91: How do you keep a migration tool and the app in sync for models?](#91-how-do-you-keep-a-migration-tool-and-the-app-in-sync-for-models)
- [92: How do you handle merge conflicts in Prisma migration folders?](#92-how-do-you-handle-merge-conflicts-in-prisma-migration-folders)
- [93: How do you handle a squashed migration history?](#93-how-do-you-handle-a-squashed-migration-history)
- [94: What is a migration lock timeout in CI?](#94-what-is-a-migration-lock-timeout-in-ci)
- [95: How do you run migrations in a Docker container?](#95-how-do-you-run-migrations-in-a-docker-container)
- [96: How do you pass database credentials to migrations safely?](#96-how-do-you-pass-database-credentials-to-migrations-safely)
- [97: What is a migration user?](#97-what-is-a-migration-user)
- [98: How do you handle long running migrations in a deploy pipeline?](#98-how-do-you-handle-long-running-migrations-in-a-deploy-pipeline)
- [99: What is a schema snapshot?](#99-what-is-a-schema-snapshot)
- [100: How do you choose between Flyway and Liquibase?](#100-how-do-you-choose-between-flyway-and-liquibase)

### Advanced Questions (101-150)

- [101: How do you design a migration strategy for a system with many services sharing one database?](#101-how-do-you-design-a-migration-strategy-for-a-system-with-many-services-sharing-one-database)
- [102: Why is a shared database a risk for migrations?](#102-why-is-a-shared-database-a-risk-for-migrations)
- [103: How do you make a migration safe under a rolling deploy with three app versions running?](#103-how-do-you-make-a-migration-safe-under-a-rolling-deploy-with-three-app-versions-running)
- [104: What is an online schema change tool?](#104-what-is-an-online-schema-change-tool)
- [105: How does gh-ost differ from a trigger-based online change tool?](#105-how-does-gh-ost-differ-from-a-trigger-based-online-change-tool)
- [106: What happens to foreign keys in an online table swap?](#106-what-happens-to-foreign-keys-in-an-online-table-swap)
- [107: How do you measure the impact of a large migration before running it?](#107-how-do-you-measure-the-impact-of-a-large-migration-before-running-it)
- [108: What is replication lag and why does it matter for migrations?](#108-what-is-replication-lag-and-why-does-it-matter-for-migrations)
- [109: How do you throttle a migration on a replicated database?](#109-how-do-you-throttle-a-migration-on-a-replicated-database)
- [110: What is a long running transaction and why is it bad during migrations?](#110-what-is-a-long-running-transaction-and-why-is-it-bad-during-migrations)
- [111: What is a dead tuple and how does it relate to migrations?](#111-what-is-a-dead-tuple-and-how-does-it-relate-to-migrations)
- [112: How do you backfill a column in PostgreSQL without creating a huge amount of bloat?](#112-how-do-you-backfill-a-column-in-postgresql-without-creating-a-huge-amount-of-bloat)
- [113: What is the difference between logical and physical replication for migrations?](#113-what-is-the-difference-between-logical-and-physical-replication-for-migrations)
- [114: How do you migrate a schema with logical replication?](#114-how-do-you-migrate-a-schema-with-logical-replication)
- [115: What are the failure modes of logical replication during a migration?](#115-what-are-the-failure-modes-of-logical-replication-during-a-migration)
- [116: How do you handle sequences during a database migration?](#116-how-do-you-handle-sequences-during-a-database-migration)
- [117: What is an expand contract plan for a column split?](#117-what-is-an-expand-contract-plan-for-a-column-split)
- [118: How do you handle schema changes that affect a search index?](#118-how-do-you-handle-schema-changes-that-affect-a-search-index)
- [119: How do you migrate a MongoDB collection schema with a live app?](#119-how-do-you-migrate-a-mongodb-collection-schema-with-a-live-app)
- [120: What is a versioned document pattern in a NoSQL migration?](#120-what-is-a-versioned-document-pattern-in-a-nosql-migration)
- [121: How do you design rollbacks for a release that includes a data migration?](#121-how-do-you-design-rollbacks-for-a-release-that-includes-a-data-migration)
- [122: What is a point in time recovery and how does it help with migrations?](#122-what-is-a-point-in-time-recovery-and-how-does-it-help-with-migrations)
- [123: What should a migration runbook include?](#123-what-should-a-migration-runbook-include)
- [124: How do you handle a migration that is stuck on a lock?](#124-how-do-you-handle-a-migration-that-is-stuck-on-a-lock)
- [125: How do you find which session holds a lock in PostgreSQL?](#125-how-do-you-find-which-session-holds-a-lock-in-postgresql)
- [126: How does a migration tool handle concurrent deploys on the same database?](#126-how-does-a-migration-tool-handle-concurrent-deploys-on-the-same-database)
- [127: What is the risk of a migration tool that marks a failed migration as applied?](#127-what-is-the-risk-of-a-migration-tool-that-marks-a-failed-migration-as-applied)
- [128: How do you repair a failed migration state in Flyway?](#128-how-do-you-repair-a-failed-migration-state-in-flyway)
- [129: How do you recover a failed Prisma migration in production?](#129-how-do-you-recover-a-failed-prisma-migration-in-production)
- [130: How do you handle a migration history mismatch between environments?](#130-how-do-you-handle-a-migration-history-mismatch-between-environments)
- [131: What is a schema registry in the context of migrations?](#131-what-is-a-schema-registry-in-the-context-of-migrations)
- [132: How do you migrate a Kafka consumer when the event schema changes?](#132-how-do-you-migrate-a-kafka-consumer-when-the-event-schema-changes)
- [133: How do you verify data correctness after a large migration?](#133-how-do-you-verify-data-correctness-after-a-large-migration)
- [134: What is a reconciliation job?](#134-what-is-a-reconciliation-job)
- [135: How do you handle timezone and encoding changes in a migration?](#135-how-do-you-handle-timezone-and-encoding-changes-in-a-migration)
- [136: What is a partitioned table and how does it help migrations?](#136-what-is-a-partitioned-table-and-how-does-it-help-migrations)
- [137: How do you migrate to a partitioned table in PostgreSQL?](#137-how-do-you-migrate-to-a-partitioned-table-in-postgresql)
- [138: How do you plan a migration for multi tenant databases?](#138-how-do-you-plan-a-migration-for-multi-tenant-databases)
- [139: How do you migrate thousands of tenant schemas safely?](#139-how-do-you-migrate-thousands-of-tenant-schemas-safely)
- [140: What is a schema per tenant migration risk?](#140-what-is-a-schema-per-tenant-migration-risk)
- [141: How do you decide between a migration tool and a custom SQL script?](#141-how-do-you-decide-between-a-migration-tool-and-a-custom-sql-script)
- [142: How do you handle a migration that must run without any downtime and changes a lot of data?](#142-how-do-you-handle-a-migration-that-must-run-without-any-downtime-and-changes-a-lot-of-data)
- [143: What is a cost concern in large migrations?](#143-what-is-a-cost-concern-in-large-migrations)
- [144: How do you secure the migration process?](#144-how-do-you-secure-the-migration-process)
- [145: What is the risk of SQL injection in migrations?](#145-what-is-the-risk-of-sql-injection-in-migrations)
- [146: How do you test a rollback plan?](#146-how-do-you-test-a-rollback-plan)
- [147: How do you monitor a migration while it runs?](#147-how-do-you-monitor-a-migration-while-it-runs)
- [148: How do you communicate a risky migration to the team?](#148-how-do-you-communicate-a-risky-migration-to-the-team)
- [149: How do you clean up after a migration is complete?](#149-how-do-you-clean-up-after-a-migration-is-complete)
- [150: How would you explain your migration strategy in an interview?](#150-how-would-you-explain-your-migration-strategy-in-an-interview)

---

# Easy Questions (1-50)

## 1: What is a database migration?

A database migration is a versioned change to the structure or data of a database, such as creating a table, adding a column or changing an index. Migrations are kept as files in the project, so every environment can apply the same changes in the same order. This keeps the schema in code and in sync across developer machines, staging and production.

## 2: Why do teams use migrations instead of changing the database by hand?

Manual changes are hard to repeat, hard to review and easy to forget. A migration file can be reviewed in a pull request, tested in staging and applied the same way in production. It also gives a history of how the schema got to its current state.

## 3: What is a schema migration?

A schema migration changes the shape of the database. Examples are creating a table, adding a column, renaming a column, adding an index or adding a foreign key. It changes structure, but it does not have to change the rows stored in the tables.

## 4: What is a data migration?

A data migration changes the values stored in the database. For example, you might split a full name column into first name and last name, or set a default status on old rows. Data migrations often run on large tables, so they need more care than a simple schema change.

## 5: What is the difference between a schema migration and a data migration?

A schema migration changes the structure of tables, columns, indexes and constraints. A data migration changes the rows inside those structures. Schema changes are usually fast and small, but data changes can run for hours on big tables.

## 6: What is a migration file?

A migration file is a script that describes one change to the database. It is usually named with a version or timestamp so the tool knows the order. Each file is applied once per database, and the tool records that it ran.

## 7: What do the up and down parts of a migration mean?

The up part applies the change, and the down part reverses it. For example, up might create a table and down would drop it. Not every tool asks you to write a down step, and some teams prefer to fix problems with a new forward migration instead.

## 8: Where do migration tools store their history?

Most tools create a table in the database to record which migrations have run. Knex uses a table named knex_migrations, Prisma uses _prisma_migrations, Flyway uses flyway_schema_history and Liquibase uses DATABASECHANGELOG. The tool reads this table before deciding what to run next.

## 9: What does it mean that migrations are applied in order?

Migrations run in the order given by their version or timestamp, so a later change can rely on an earlier one. If a table is created in one file, a later file can add a column to it. Running them out of order can cause errors, so tools normally refuse to skip ahead.

## 10: What is a pending migration?

A pending migration is a migration file that exists in the project but has not been recorded as applied in the target database. Migration tools list pending migrations so you can see what a deploy will change before it runs.

## 11: How do you create a migration with Knex?

You run npx knex migrate:make followed by a name, for example npx knex migrate:make create_users. Knex creates a new file in the migrations folder with a timestamp in its name. You then fill in the up and down functions in that file.

## 12: What does a basic Knex migration file look like?

A Knex migration exports an up function and a down function. Both receive the knex instance and return a promise. Here is a small example:

```js
// migrations/20261209100000_create_users.js
exports.up = async function (knex) {
  await knex.schema.createTable("users", (table) => {
    table.increments("id").primary();
    table.string("email", 255).notNullable().unique();
    table.timestamp("created_at").defaultTo(knex.fn.now());
  });
};

exports.down = async function (knex) {
  await knex.schema.dropTableIfExists("users");
};
```

## 13: How do you apply Knex migrations?

Run npx knex migrate:latest to apply every pending migration. To check what has been applied, run npx knex migrate:status. To undo the last batch, run npx knex migrate:rollback.

## 14: How do you create a migration with Prisma Migrate?

You change the schema.prisma file and run npx prisma migrate dev --name add_phone_to_users. Prisma compares the schema with the database, writes a SQL migration file, applies it and regenerates the Prisma Client. This command is meant for local development.

## 15: How do you apply Prisma migrations in production?

Run npx prisma migrate deploy in the deploy step. It applies all pending migration files from the repository and does not ask questions or reset data. You should not use prisma migrate dev in production because it can prompt for changes and may create new migrations.

## 16: What does prisma migrate reset do?

It drops the database, recreates it and applies all migrations again, then runs the seed script if one is set up. All data is lost, so it is for local development and test databases only. Never run it against a production database.

## 17: How do you generate and apply a migration with Drizzle Kit?

Drizzle Kit compares your TypeScript or JavaScript schema with the previous snapshot. Run npx drizzle-kit generate to write SQL files into the migrations folder. Then run npx drizzle-kit migrate to apply them to the database.

## 18: What does drizzle-kit push do?

The push command syncs the database directly with the current schema. It does not create migration files, so there is no history to review. Teams often use it for local prototyping, and use generate and migrate for shared and production databases.

## 19: How do you create a migration with Flyway?

Flyway uses SQL files with a version in the name, such as V1__create_users.sql or V2__add_phone_to_users.sql. The version number sets the order, and the two underscores separate the version from the description. You run flyway migrate to apply the files that have not run yet.

## 20: What is a versioned migration in Flyway?

A versioned migration has a version number, such as V3__add_index.sql, and runs exactly once. Flyway records its checksum, so a changed file that already ran causes an error. Flyway also supports repeatable migrations with an R prefix that run again when their content changes.

## 21: How do you create a migration with Liquibase?

Liquibase groups changes into changesets inside a changelog file. The changelog can be written in XML, YAML, JSON or formatted SQL. Each changeset has a unique id and author, and Liquibase runs each changeset once per database.

## 22: How do you apply Liquibase changes?

Run liquibase update with the connection settings for the target database. To see which changesets are waiting, run liquibase status. Liquibase tracks applied changesets in the DATABASECHANGELOG table.

## 23: What is a baseline in a migration tool?

A baseline marks an existing database as being at a certain version, so the tool does not try to create tables that already exist. Teams use it when they add a migration tool to a database that was already in use. Flyway has a baseline command for this, and Liquibase uses changelog sync for a similar purpose.

## 24: What is a checksum in migrations?

A checksum is a hash of a migration file's content. Tools store it when the migration runs, and compare it on later runs. If someone edits a migration that has already run, the checksum no longer matches and the tool reports an error.

## 25: Why should you not edit a migration that has already been applied?

Other databases have already run the old version, so they will never see the change. Editing a file can also break the checksum check. The safe approach is to add a new migration that makes the fix.

## 26: What is idempotent migration code?

Idempotent code gives the same result if it runs more than once. For example, creating a table only if it does not exist. Some tools guarantee each migration runs once, but idempotent SQL still helps when a script is re-run by hand.

## 27: How do you add a column to an existing table?

Use an ALTER TABLE statement. In SQL, that looks like ALTER TABLE users ADD COLUMN phone VARCHAR(20);. A new nullable column is usually fast, because the database does not need to rewrite existing rows in most modern systems.

## 28: Why is a new column with a default value sometimes slow?

On some older database versions, adding a column with a default value rewrites every row in the table. This takes time and locks the table. Newer PostgreSQL versions handle a constant default without a rewrite, but you should still check the behavior for your database version.

## 29: What is a foreign key constraint?

A foreign key links a column in one table to a key in another table. It makes sure the referenced row exists. Adding a foreign key is a schema change, and it may need a check of existing rows first.

## 30: How do you add an index in a migration?

Use CREATE INDEX in SQL, or the helper your migration tool provides. For example, in Knex you can call table.index('email') inside an alterTable callback. Large tables may need a special option so writes are not blocked while the index builds.

## 31: What is a rollback?

A rollback undoes a migration or a release so the database returns to a previous state. Some tools provide a rollback command that runs the down step. Rollbacks can lose data if the down step drops a column or table, so teams plan them carefully.

## 32: Should you always write a down migration?

Not always. A down migration is useful for changes that can be safely undone, such as adding an index. For changes that delete data, a down step cannot bring the data back, so many teams fix forward with a new migration instead.

## 33: What is the difference between migrate dev and migrate deploy in Prisma?

The dev command is for local work. It can create new migrations, prompt you and reset data when needed. The deploy command only applies migration files that already exist in the repository, and it is safe for production and CI.

## 34: What is a seed file?

A seed file inserts sample or required starter data, such as default roles or countries. Seeds are usually separate from migrations, so they can be run again in development. Some tools, such as Prisma, let you run a seed script after a reset.

## 35: Should seed data be in a migration?

Required reference data, such as a list of country codes that the app needs to start, can go in a data migration so every environment gets it. Test data and sample data should stay in a seed script, because they should not reach production.

## 36: Why do migration tools use a lock?

A lock stops two deploys from running migrations at the same time. Without it, two processes could try to create the same table or apply the same change twice. Liquibase has a lock table, and Knex and Flyway also use locks to protect against this.

## 37: Where should migrations run in a deployment?

Most teams run migrations as a separate step before the new app code starts. In a Node.js container, this might be a command such as npx knex migrate:latest in a release job. Running migrations from many app instances at once is risky, so one job should handle it.

## 38: Why take a backup before running a migration?

A migration can delete or change data by mistake. A backup or snapshot lets you restore the database if the change goes wrong. Many managed database services also let you take a snapshot right before a deploy.

## 39: What is a transaction in a migration?

A transaction groups several statements so they either all succeed or all fail. Some databases, such as PostgreSQL, can run DDL statements inside a transaction. If a statement fails, the whole migration is rolled back and the tool does not record it as applied.

## 40: Can every database run schema changes inside a transaction?

No. MySQL commits most DDL statements automatically, so a failed migration can leave the schema partly changed. PostgreSQL and SQLite handle transactional DDL better. You should know your database before you rely on rollback inside a transaction.

## 41: What is a migration conflict in Git?

A migration conflict happens when two branches both create a migration with the same version number or change the same schema file. Git may not show it as a conflict, so the tool can fail later. Teams fix it by renaming or regenerating the migration on one branch.

## 42: How do you name migration files well?

Use a short name that describes the change, such as add_phone_to_users or create_orders_table. The version or timestamp should keep the order clear. Good names make the history easy to scan in code review.

## 43: What is the expand and contract pattern in one sentence?

It adds the new schema first, moves the app and data over, and removes the old schema last. This lets old and new app versions run at the same time. You will read more about it in the moderate questions.

## 44: What is a schema drift?

Schema drift happens when the real database structure is different from what the migration files describe. It can happen when someone changes a table by hand. Tools can detect drift by comparing the database with the expected schema.

## 45: How do you check which migrations have been applied with Flyway?

Run flyway info. It prints each migration with its version, description, state and the time it was installed. It is the quickest way to see what is applied and what is pending.

## 46: What does a migration failure look like in a deploy?

The migration command exits with an error code, and the deploy stops before the new app starts. The tool usually logs the failing statement. You then fix the migration or the data, and run the tool again.

## 47: Should you run migrations from the application code at startup?

Some teams do it for small apps, but it is risky with many instances. Several instances may try to migrate at once, and a slow migration delays every startup. A separate migration job is safer for most production systems.

## 48: What is a migration in terms of environments?

Each environment, such as local, staging and production, is a separate database. The same migration files should be applied to each one in order. Staging helps you find problems before they reach production.

## 49: What does a create table migration usually include?

It defines the columns, their types, primary key, not null rules, defaults, unique constraints and timestamps. It may also create indexes and foreign keys. Keeping this in one migration makes the table easy to find later.

## 50: Why should a migration be small?

Small migrations are easier to review, test and roll back. They also lock tables for less time. If a large change fails, you lose less work, and the team can find the problem faster.

# Moderate Questions (51-100)

## 51: What is the expand and contract pattern?

Expand and contract is a way to change a schema without breaking running code. First you expand the schema by adding the new column or table, while keeping the old one. Then you move the app and the data to the new shape, and last you contract by removing the old column or table.

## 52: Why is expand and contract needed for zero-downtime deploys?

During a rolling deploy, old and new app versions run at the same time. If you rename a column in one step, the old version will fail when it reads the old name. Splitting the change into several releases keeps both versions working.

## 53: How do you rename a column with zero downtime?

Add the new column, and write to both columns from the app. Backfill the new column with the old values, then switch reads to the new column. Once no code uses the old column, drop it in a later release.

## 54: Why do you avoid dropping a column right away?

Old app instances, background workers or rollback plans may still read it. Dropping the column early causes errors in those places. Waiting one or more releases gives you time to confirm nothing uses it.

## 55: What is a backfill?

A backfill fills in values for existing rows, usually for a new column. For example, you might set a new slug column from the title of each post. Backfills can touch millions of rows, so they need batching and monitoring.

## 56: How do you run a backfill safely on a large table?

Process the rows in small batches, such as 1,000 or 10,000 at a time, and keep each transaction short. Sleep briefly between batches to limit load. Make the job resumable by tracking the last processed id, so a failure does not start over.

## 57: What is a batch update by primary key range?

It is a way to walk through a table using the primary key. You select a range of ids, update that range, then move to the next range. This avoids scanning the whole table each time and keeps locks short.

## 58: Why is a single UPDATE on a huge table risky?

It can lock many rows for a long time, fill the transaction log and slow other queries. If it fails halfway, you may have to roll back a very large transaction. Batching avoids these problems.

## 59: How do you write a batched backfill in Node.js with Knex?

You can loop over ids in chunks and update each chunk. Here is a simple example:

```js
const BATCH_SIZE = 1000;

async function backfillSlugs(knex) {
  let lastId = 0;
  while (true) {
    const rows = await knex("posts")
      .select("id", "title")
      .where("id", ">", lastId)
      .whereNull("slug")
      .orderBy("id")
      .limit(BATCH_SIZE);

    if (rows.length === 0) break;

    for (const row of rows) {
      await knex("posts")
        .where({ id: row.id })
        .update({ slug: slugify(row.title) });
    }
    lastId = rows[rows.length - 1].id;
  }
}
```

The slugify function is a helper you write yourself. The loop stops when no rows are left.

## 60: What is a zero-downtime migration?

A zero-downtime migration changes the database without stopping the app or breaking requests. The schema change is split into small steps that are safe for both old and new code. Each step is deployed separately.

## 61: What does it mean for a migration to be backward compatible?

A backward compatible change still works with the old version of the app. Adding a nullable column is backward compatible. Dropping a column that the old app reads is not.

## 62: Why are new columns added as nullable first?

A nullable column does not need values for existing rows, so the change is quick and does not break inserts from old code. After the backfill, you can add a NOT NULL constraint. This keeps the change safe in each step.

## 63: How do you add a NOT NULL column safely to a large table?

Add the column as nullable, backfill the values in batches, and make the app write values for new rows. Then add the NOT NULL constraint. In PostgreSQL, you can add a CHECK constraint as NOT VALID and validate it later, which avoids a long lock.

## 64: What is the NOT VALID option in PostgreSQL?

It lets you add a constraint, such as a foreign key or a check, without scanning the whole table while holding a strong lock. The constraint applies to new rows right away. You then run VALIDATE CONSTRAINT, which checks existing rows with a weaker lock.

## 65: How do you add an index on a large PostgreSQL table without blocking writes?

Use CREATE INDEX CONCURRENTLY. It takes longer, and it cannot run inside a transaction block. Some migration tools need a setting to skip the transaction for that migration.

## 66: What is the risk of CREATE INDEX on a busy table?

A normal CREATE INDEX blocks writes to the table while it builds. On a busy production table, this can cause timeouts and failed requests. Building the index concurrently or in an off-peak window reduces the risk.

## 67: How do you change a column type safely?

Add a new column with the new type, copy and convert the data, and switch the app to use the new column. After the old column is no longer used, remove it. Changing the type in place can rewrite the whole table and lock it.

## 68: Why can changing a column type lock a table?

Many databases must rewrite every row to convert the stored values to the new type. The table is locked while this happens. For large tables, the rewrite can take a long time and block the app.

## 69: What is a lock timeout in a migration?

A lock timeout tells the database to stop waiting for a lock after a set time. This stops a migration from queuing behind long reads and then blocking every other query. In PostgreSQL you can set lock_timeout for the session before running the migration.

## 70: How do you set a lock timeout in a PostgreSQL migration?

You can run SET lock_timeout = '5s'; before the DDL statement. If the lock cannot be obtained in five seconds, the statement fails and you can retry later. This is safer than waiting forever on a busy table.

## 71: How do you handle a migration that fails halfway through a data backfill?

Make the backfill resumable and idempotent. Track progress in a table or use a where clause that skips finished rows. Then you can run it again without duplicating or corrupting data.

## 72: What is the difference between a schema migration and a data backfill in release planning?

A schema migration changes structure, so it often must run before the new code. A backfill can run while the app is live, because it only fills in values. Many teams run backfills as a separate job after the deploy.

## 73: How do you test migrations before production?

Run them against a copy of production data or a realistic sample in staging. Measure how long they take and what locks they hold. Test the down step too, if your process uses rollbacks.

## 74: What should a CI pipeline check for migrations?

It should run the full migration set on an empty database to confirm it works from scratch. It can also check that the schema matches the models and that no migration file was edited after it ran. Some teams add a lint step that flags unsafe statements, such as a plain index creation on a large table.

## 75: How do you handle a migration that needs a long time on a large table?

Split the work into batches, run the change during a quiet period, or use a tool built for online schema changes. Before you start, estimate the time with a copy of the data. Tell the team and set up monitoring for the run.

## 76: What is the risk of deploying the app before the migration?

If the new code uses a column that does not exist yet, requests will fail. This is why the schema change usually goes first in an additive way. The new code is then deployed after the schema is ready.

## 77: What is the risk of deploying the migration before the app?

Old app code may not understand the new schema, especially if the migration renamed or removed something. This is why destructive changes wait until later releases. Additive changes are safe to run first.

## 78: How do you migrate data between two tables in one database?

Create the new table, copy rows in batches with INSERT INTO ... SELECT, and then verify the counts and values. Switch the app to the new table once the copy is complete. Keep the old table until you are sure the switch worked.

## 79: How do you verify that a data migration worked?

Compare row counts, check totals and sums, and sample random rows to compare old and new values. Write queries that find nulls or mismatches in the new column. Store the results so the team can review them.

## 80: What is a dual write?

A dual write means the app writes to both the old and new storage during the transition. This keeps both in sync while the data is copied. It adds code complexity, so the team must make sure both writes are handled and errors are logged.

## 81: What are the risks of dual writes?

If one write succeeds and the other fails, the two stores can disagree. Retries can also create duplicates if they are not idempotent. Teams usually add reconciliation jobs to find and fix these differences.

## 82: How does a feature flag help with migrations?

A feature flag lets you turn on the new read or write path for some users first. If there is a problem, you turn the flag off and go back to the old path. This makes the switch from old schema to new schema safer.

## 83: What is a shadow read?

A shadow read reads from the new schema or storage in the background and compares the result with the old one. The app still returns the old result to users. This finds differences before the switch.

## 84: How do you migrate a large table from MySQL to PostgreSQL?

Plan the schema mapping first, because types and features differ. Use a tool such as pgloader, or write an export and import job, then copy the data in batches. Keep the old database running and sync changes until the cutover.

## 85: What is change data capture?

Change data capture reads the database change log, such as the write ahead log or binlog, and streams each change to another system. It is often used to keep a new database in sync during a migration. Tools such as Debezium use this approach.

## 86: What is a cutover?

A cutover is the moment traffic moves from the old system to the new one. Teams plan it with a short freeze or a careful switch. Good cutovers have a rollback plan and a clear owner.

## 87: How do you decide between a big bang migration and a phased migration?

A big bang moves all data and traffic in one event, which is simpler but riskier. A phased migration moves part of the data or users at a time, which takes longer but reduces the impact of problems. Large or critical systems usually use phases.

## 88: How do you roll back a data migration?

If you kept the old data, switch the reads back to the old source. If you already removed the old data, you need a backup to restore it. This is why teams delay destructive steps until the new system is proven.

## 89: What is a migration script written in Node.js for a one-time data job?

It is a standalone script that connects to the database, reads rows in batches and writes the new values. It should log progress, handle errors and be safe to re-run. Many teams keep these scripts in a separate folder, not in the normal migration folder.

## 90: Should one-time data scripts go in the migration folder?

They can, if they must run in a fixed order with schema changes. For heavy or long jobs, a separate script is often better, because a migration that runs for hours can block a deploy. Keep the reason clear in the file name or comment.

## 91: How do you keep a migration tool and the app in sync for models?

For Prisma, the schema file is the source of truth, and migrate dev keeps the migration files in step with it. For Knex or Flyway, the app models are separate, so the team must update both. A test that runs the migrations against a test database catches many mismatches.

## 92: How do you handle merge conflicts in Prisma migration folders?

Prisma migrations have a timestamp and a SQL file. If two branches generated migrations, the migration history can be out of order. A common fix is to delete the newer generated migration, pull the latest main branch, and run migrate dev again to create a new one.

## 93: How do you handle a squashed migration history?

Squashing combines many old migration files into one baseline. It makes the folder smaller, but it needs a plan so existing databases do not run the old steps again. Teams usually mark the baseline as applied in each environment before they remove the old files.

## 94: What is a migration lock timeout in CI?

If a CI job waits too long for a lock held by another job, the migration can hang. Setting a timeout in the migration tool or the database connection makes failures clear. The pipeline can then retry or stop.

## 95: How do you run migrations in a Docker container?

Use a separate container or an init step that runs the migration command before the app starts. In Node.js, that might be a command such as npx knex migrate:latest. The container needs the database URL from environment variables, and it should exit with an error code on failure.

## 96: How do you pass database credentials to migrations safely?

Use environment variables or a secrets manager, not values written into code. Give the migration user only the rights it needs, such as create and alter on the target schema. Keep a separate account for the app that cannot change the schema.

## 97: What is a migration user?

A migration user is a database account that has permission to change the schema. It is separate from the app user, which should only read and write data. This limits the damage if the app is compromised.

## 98: How do you handle long running migrations in a deploy pipeline?

Set a timeout that is long enough for the expected run time, and log progress from the job. If the deploy is for a release that must wait, use an asynchronous job for the data part. Make sure the pipeline does not kill the job halfway through.

## 99: What is a schema snapshot?

A schema snapshot records the database structure at a point in time. Drizzle Kit, for example, keeps a snapshot file so it can compare the next schema change with the last one. Snapshots help tools generate the next migration correctly.

## 100: How do you choose between Flyway and Liquibase?

Flyway uses plain SQL files with simple versioned names, which many teams find easy to read. Liquibase uses changelogs in XML, YAML, JSON or SQL, and it supports more features such as rollback descriptions and database-independent change types. The choice depends on how much portability and tooling you need.

# Advanced Questions (101-150)

## 101: How do you design a migration strategy for a system with many services sharing one database?

Give each service ownership of its own tables, and avoid changes that other services read without coordination. Use versioned contracts for shared tables and announce changes early. Run migrations through one controlled pipeline so two services do not change the same table at once.

## 102: Why is a shared database a risk for migrations?

Any change can break a service you do not own. Schema changes need coordination across teams, and a single deploy can affect many apps. Splitting ownership, or putting an API in front of the data, reduces the blast radius.

## 103: How do you make a migration safe under a rolling deploy with three app versions running?

Assume the previous two versions and the new version may all read the database. Make every schema change compatible with both the old and new app. Remove old columns only after no running version uses them.

## 104: What is an online schema change tool?

An online schema change tool makes a change on a copy of the table, copies data in the background, keeps the copy in sync with triggers or binlog streams, and swaps the tables at the end. Examples include gh-ost and pt-online-schema-change for MySQL. These tools reduce long locks on big tables.

## 105: How does gh-ost differ from a trigger-based online change tool?

gh-ost reads the MySQL binary log and applies changes to the ghost table, so it does not add triggers to the original table. This reduces load and avoids trigger problems. Trigger-based tools add triggers to keep the copy in sync.

## 106: What happens to foreign keys in an online table swap?

Foreign keys can point to the old table, and some online tools cannot handle them well. You must check the tool's limits and plan for the constraint changes. In many cases, foreign keys are added after the swap.

## 107: How do you measure the impact of a large migration before running it?

Run it on a restored copy of production with similar hardware or a similar instance size. Watch lock waits, replication lag, WAL or binlog growth, CPU and I/O. Use the measurements to schedule the run and set limits.

## 108: What is replication lag and why does it matter for migrations?

Replication lag is the delay between a write on the primary database and the same write on a replica. A large migration can create many writes that replicas must apply, so the lag grows. Read replicas can then return stale data, and failover can take longer.

## 109: How do you throttle a migration on a replicated database?

Limit the batch size and wait for replicas to catch up before the next batch. Some tools pause when replication lag crosses a threshold. This keeps reads on replicas accurate and the cluster stable.

## 110: What is a long running transaction and why is it bad during migrations?

A long running transaction holds locks and prevents the database from cleaning up old row versions. In PostgreSQL, this can cause table bloat and slow vacuum. Migrations should commit in small batches to avoid this.

## 111: What is a dead tuple and how does it relate to migrations?

In PostgreSQL, an update leaves the old row version behind as a dead tuple until vacuum removes it. A backfill that updates every row creates many dead tuples. This can grow the table and slow queries, so you may need to run vacuum or tune autovacuum after a large backfill.

## 112: How do you backfill a column in PostgreSQL without creating a huge amount of bloat?

Update in batches, commit after each batch, and give autovacuum time to work. Consider writing to a new table instead of updating in place, if the change touches most rows. Check the table size and dead tuple count during the run.

## 113: What is the difference between logical and physical replication for migrations?

Physical replication copies the database blocks, so replicas must have the same schema version. Logical replication sends row changes, so it can handle different schemas on each side. Migration plans that use logical replication often add the new schema on the subscriber first.

## 114: How do you migrate a schema with logical replication?

Create the new schema on the target database. Set up a publication on the source and a subscription on the target to copy and stream changes. Once the target is in sync, you switch the app to the target and stop the replication.

## 115: What are the failure modes of logical replication during a migration?

Replication can stop if a schema change on the source is not applied on the target. Conflicts can appear if both sides accept writes. Sequences and large objects may not replicate in the same way, so you need checks for those.

## 116: How do you handle sequences during a database migration?

Sequences do not always stay in sync when data is copied. After the copy, set each sequence to the maximum id plus one, or use the database function that resets it. Otherwise, new inserts can collide with existing ids.

## 117: What is an expand contract plan for a column split?

Add the new columns, dual write them from the app, backfill from the old column in batches, and verify. Then switch reads, stop writing the old column, and drop it in a later release. Each step is deployed and checked on its own.

## 118: How do you handle schema changes that affect a search index?

Changes to the source table may require a reindex in Elasticsearch or another search store. Plan a new index with the new mapping, fill it with a backfill job, and switch the alias once it is ready. Keep the old index until the switch is confirmed.

## 119: How do you migrate a MongoDB collection schema with a live app?

MongoDB does not enforce a schema, so you write code that handles both the old and new document shapes. A background job can update documents in batches, and a version field on each document can show which shape it has. Remove the old read path after all documents are updated.

## 120: What is a versioned document pattern in a NoSQL migration?

Each document has a schemaVersion field. The app reads the version and converts the document to the current shape when needed. This lets old and new documents live side by side while the background job runs.

## 121: How do you design rollbacks for a release that includes a data migration?

Keep the old data until the new path is verified. Make the new writes reversible, for example by keeping both columns for a period. A rollback then becomes a code change, not a data restore.

## 122: What is a point in time recovery and how does it help with migrations?

Point in time recovery lets you restore a database to a moment just before a migration started. It uses the base backup and the write ahead log or binlog. Teams rely on it when a migration corrupts data that the team cannot fix by hand.

## 123: What should a migration runbook include?

It should list the steps, the expected duration, the commands, the owner and the rollback plan. It should name the checks that confirm success, such as row counts and error rates. It should also say who approves the run and when to stop.

## 124: How do you handle a migration that is stuck on a lock?

Find the blocking query with pg_stat_activity in PostgreSQL, or the process list in MySQL. Decide whether to cancel the blocker or the migration. Set lock timeouts so the next run fails fast instead of waiting.

## 125: How do you find which session holds a lock in PostgreSQL?

You can join pg_locks with pg_stat_activity, or use the pg_blocking_pids function. A query like SELECT pid, query FROM pg_stat_activity WHERE pid = ANY(pg_blocking_pids(123)); shows the blockers for process 123. Use this to see what is blocking the migration before you cancel anything.

## 126: How does a migration tool handle concurrent deploys on the same database?

Most tools take a lock row or table at the start of the run. Other runs wait or fail until the lock is released. This prevents two deploys from applying the same change at the same time.

## 127: What is the risk of a migration tool that marks a failed migration as applied?

The database and the history table disagree, and later runs skip work that was never done. Some tools record a failed migration as failed rather than applied. Teams check the history table and fix the state by hand, with care.

## 128: How do you repair a failed migration state in Flyway?

Fix the cause of the failure, then run flyway repair to remove the failed entry from the history table and update checksums where needed. Only use this after you confirm the database state. It does not undo the partial change.

## 129: How do you recover a failed Prisma migration in production?

Check the _prisma_migrations table for rows that have a failed status. Fix the database by hand or with a new migration, then mark the failed migration as resolved with npx prisma migrate resolve. Avoid running reset in production.

## 130: How do you handle a migration history mismatch between environments?

Compare the history table in each environment. If one database has a migration the repository does not have, the repository and the database are out of sync. You may need to restore the missing file, or write a new migration that fixes the state.

## 131: What is a schema registry in the context of migrations?

A schema registry stores the schema for data formats, such as Avro or Protobuf messages. It helps producers and consumers change formats in a compatible way. It is not a database migration tool, but the same backward and forward compatibility rules apply.

## 132: How do you migrate a Kafka consumer when the event schema changes?

Publish the new event version with the new fields while still sending the old fields. Update consumers first so they can read both versions. After all producers and consumers use the new format, remove the old fields.

## 133: How do you verify data correctness after a large migration?

Use checksums per partition or per key range, compare counts, and sample rows for exact matches. Run the checks while the app is live and log any drift. For financial data, reconcile totals against an independent source.

## 134: What is a reconciliation job?

A reconciliation job compares data between two stores and reports or fixes differences. It is useful during dual writes and cutovers. The job should be idempotent and safe to run many times.

## 135: How do you handle timezone and encoding changes in a migration?

Convert values with a known source timezone and character set, and test with real data that includes edge cases. Store timestamps in UTC where possible. Check that indexes and collations still behave as expected after the change.

## 136: What is a partitioned table and how does it help migrations?

A partitioned table splits one large table into smaller pieces by a key, such as date. Migrations can work on one partition at a time, and old partitions can be dropped quickly. This reduces lock time and makes backfills easier to control.

## 137: How do you migrate to a partitioned table in PostgreSQL?

Create the new partitioned table, create partitions for the date ranges you need, and copy the data in batches. Add a trigger or change the app to write to the new table during the switch. Attach or rename the tables in a short transaction at the end.

## 138: How do you plan a migration for multi tenant databases?

Decide whether each tenant has its own schema or shares tables. For schema per tenant, run the migration for each schema in a controlled loop, with retries. For shared tables, plan a backfill with tenant filters and monitor each tenant's progress.

## 139: How do you migrate thousands of tenant schemas safely?

Run the migration in waves, with a small group first. Record the result for each tenant and retry only the failed ones. Keep the tool and the app version compatible, because some tenants will be on the old schema for a while.

## 140: What is a schema per tenant migration risk?

A change may succeed for some tenants and fail for others, which leaves the system in a mixed state. The app must handle both shapes, or the team must block traffic for the affected tenants. Good tracking shows which tenants are ready.

## 141: How do you decide between a migration tool and a custom SQL script?

Use a migration tool for ordering, history, locking and repeatable deploys. A custom script may fit a one-time data job or a special case that the tool cannot handle well. Many teams use both, with the custom script run by the tool or by the release job.

## 142: How do you handle a migration that must run without any downtime and changes a lot of data?

Use expand and contract, batch the backfill, dual write during the transition, and verify the results before the switch. Add a feature flag so the switch can be reversed quickly. Run the process in staging with production sized data first.

## 143: What is a cost concern in large migrations?

Batch jobs use CPU, I/O and storage, and cloud bills can rise quickly. Replication and backups may also grow. Teams plan the run in off-peak hours and track the cost of the job.

## 144: How do you secure the migration process?

Store credentials in a secrets manager and give migrations a separate account with limited rights. Review migration files in code review, and restrict who can run production migrations. Log every run with the user or pipeline that started it.

## 145: What is the risk of SQL injection in migrations?

Migration files that build SQL from user input or from environment values can be exploited. Use parameters or fixed SQL text, and avoid string concatenation. Treat migrations as code that needs the same review as app code.

## 146: How do you test a rollback plan?

Restore a copy of the database from a backup, run the migration, then run the rollback path. Check that the app works with the old schema and the data is intact. Time the process so you know how long a real rollback would take.

## 147: How do you monitor a migration while it runs?

Track progress as rows processed per minute and total rows left. Watch database metrics such as lock waits, replication lag, error rate and latency on the app. Set alerts with a clear action for each one.

## 148: How do you communicate a risky migration to the team?

Write a short plan that says what changes, when it runs, what could go wrong and how to roll back. Share it in a review meeting and name an owner for each step. Keep the team updated during the run.

## 149: How do you clean up after a migration is complete?

Remove old columns, old tables, dual write code and feature flags that are no longer needed. Check that no service still reads the old schema. Record the cleanup in a ticket so it is not forgotten.

## 150: How would you explain your migration strategy in an interview?

Describe the tools you use, such as Prisma Migrate, Knex or Flyway, and why. Explain how you keep changes backward compatible with expand and contract, how you run backfills in batches, and how you test and monitor each step. End with how you roll back or recover when something goes wrong.
