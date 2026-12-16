# Delta Lake Interview Questions and Answers

_Last updated: December 16, 2026_

This file has 150 interview questions and answers about Delta Lake: 50 easy, 50 moderate and 50 advanced. The answers target Delta Lake 4.x as shipped in Databricks, with notes where the open source project and Databricks features differ. SQL and PySpark are used for examples, with a short Node.js example for app-side access.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Delta Lake?](#1-what-is-delta-lake)
- [2: How is a Delta table physically stored on disk?](#2-how-is-a-delta-table-physically-stored-on-disk)
- [3: What is the _delta_log folder and what does it contain?](#3-what-is-the-_delta_log-folder-and-what-does-it-contain)
- [4: What is a commit in the Delta transaction log?](#4-what-is-a-commit-in-the-delta-transaction-log)
- [5: What are the ACID guarantees Delta Lake provides?](#5-what-are-the-acid-guarantees-delta-lake-provides)
- [6: How do you create a Delta table with SQL?](#6-how-do-you-create-a-delta-table-with-sql)
- [7: How do you create a Delta table from a DataFrame in PySpark?](#7-how-do-you-create-a-delta-table-from-a-dataframe-in-pyspark)
- [8: What is the difference between a managed and an external Delta table?](#8-what-is-the-difference-between-a-managed-and-an-external-delta-table)
- [9: How do you read a Delta table in PySpark and with SQL?](#9-how-do-you-read-a-delta-table-in-pyspark-and-with-sql)
- [10: How does append mode differ from overwrite mode when writing Delta?](#10-how-does-append-mode-differ-from-overwrite-mode-when-writing-delta)
- [11: What does INSERT INTO do on a Delta table versus INSERT OVERWRITE?](#11-what-does-insert-into-do-on-a-delta-table-versus-insert-overwrite)
- [12: What is the DESCRIBE HISTORY command used for?](#12-what-is-the-describe-history-command-used-for)
- [13: What is time travel in Delta Lake?](#13-what-is-time-travel-in-delta-lake)
- [14: How do you query an older version of a Delta table by version number?](#14-how-do-you-query-an-older-version-of-a-delta-table-by-version-number)
- [15: How do you query a Delta table as of a timestamp?](#15-how-do-you-query-a-delta-table-as-of-a-timestamp)
- [16: What is the @ syntax for time travel?](#16-what-is-the--syntax-for-time-travel)
- [17: What does DESCRIBE DETAIL show?](#17-what-does-describe-detail-show)
- [18: What is schema enforcement in Delta Lake?](#18-what-is-schema-enforcement-in-delta-lake)
- [19: What is schema evolution and how do you enable it on write?](#19-what-is-schema-evolution-and-how-do-you-enable-it-on-write)
- [20: What does mergeSchema do?](#20-what-does-mergeschema-do)
- [21: How do you update rows in a Delta table?](#21-how-do-you-update-rows-in-a-delta-table)
- [22: How do you delete rows from a Delta table?](#22-how-do-you-delete-rows-from-a-delta-table)
- [23: What does MERGE INTO do?](#23-what-does-merge-into-do)
- [24: What are the main clauses of MERGE?](#24-what-are-the-main-clauses-of-merge)
- [25: What is a checkpoint file in Delta Lake?](#25-what-is-a-checkpoint-file-in-delta-lake)
- [26: How often are checkpoints written by default?](#26-how-often-are-checkpoints-written-by-default)
- [27: What is VACUUM and what does it do?](#27-what-is-vacuum-and-what-does-it-do)
- [28: What is the default retention period for VACUUM?](#28-what-is-the-default-retention-period-for-vacuum)
- [29: What is OPTIMIZE used for?](#29-what-is-optimize-used-for)
- [30: What is file compaction and why does it matter?](#30-what-is-file-compaction-and-why-does-it-matter)
- [31: What is data skipping?](#31-what-is-data-skipping)
- [32: What statistics does Delta store per file?](#32-what-statistics-does-delta-store-per-file)
- [33: What is partitioning in Delta tables and when is it useful?](#33-what-is-partitioning-in-delta-tables-and-when-is-it-useful)
- [34: What is a generated column?](#34-what-is-a-generated-column)
- [35: What is an identity column?](#35-what-is-an-identity-column)
- [36: What is a CHECK constraint?](#36-what-is-a-check-constraint)
- [37: What is a NOT NULL constraint and how do you add one?](#37-what-is-a-not-null-constraint-and-how-do-you-add-one)
- [38: What is RESTORE?](#38-what-is-restore)
- [39: What is Parquet and why does Delta use it?](#39-what-is-parquet-and-why-does-delta-use-it)
- [40: What is the difference between Delta Lake and a plain data lake of Parquet files?](#40-what-is-the-difference-between-delta-lake-and-a-plain-data-lake-of-parquet-files)
- [41: What is a Delta table version?](#41-what-is-a-delta-table-version)
- [42: What is the difference between a table name and a table path?](#42-what-is-the-difference-between-a-table-name-and-a-table-path)
- [43: How do you check the current version of a Delta table?](#43-how-do-you-check-the-current-version-of-a-delta-table)
- [44: Does Delta Lake require a specific runtime?](#44-does-delta-lake-require-a-specific-runtime)
- [45: What happens if you run DELETE without a WHERE clause?](#45-what-happens-if-you-run-delete-without-a-where-clause)
- [46: What does CREATE OR REPLACE TABLE do?](#46-what-does-create-or-replace-table-do)
- [47: What are the Delta protocol reader and writer versions?](#47-what-are-the-delta-protocol-reader-and-writer-versions)
- [48: What is liquid clustering in one sentence?](#48-what-is-liquid-clustering-in-one-sentence)
- [49: How can a Node.js service read a Delta table?](#49-how-can-a-nodejs-service-read-a-delta-table)
- [50: What is the difference between a Delta table and a Delta Sharing share?](#50-what-is-the-difference-between-a-delta-table-and-a-delta-sharing-share)

### Moderate Questions (51-100)

- [51: How do you run an upsert with MERGE in PySpark?](#51-how-do-you-run-an-upsert-with-merge-in-pyspark)
- [52: How do you write an SCD Type 1 load with MERGE?](#52-how-do-you-write-an-scd-type-1-load-with-merge)
- [53: How do you write an SCD Type 2 load with MERGE?](#53-how-do-you-write-an-scd-type-2-load-with-merge)
- [54: What happens when several source rows match one target row in MERGE?](#54-what-happens-when-several-source-rows-match-one-target-row-in-merge)
- [55: How do you deduplicate source rows before a MERGE?](#55-how-do-you-deduplicate-source-rows-before-a-merge)
- [56: What is the WHEN NOT MATCHED BY SOURCE clause?](#56-what-is-the-when-not-matched-by-source-clause)
- [57: How do you add a condition to a MERGE clause?](#57-how-do-you-add-a-condition-to-a-merge-clause)
- [58: What does WITH SCHEMA EVOLUTION do in a MERGE?](#58-what-does-with-schema-evolution-do-in-a-merge)
- [59: How do you update a Delta table from values in another table?](#59-how-do-you-update-a-delta-table-from-values-in-another-table)
- [60: What is optimistic concurrency control in Delta Lake?](#60-what-is-optimistic-concurrency-control-in-delta-lake)
- [61: What isolation levels does Delta support?](#61-what-isolation-levels-does-delta-support)
- [62: Which concurrency exceptions can Delta raise?](#62-which-concurrency-exceptions-can-delta-raise)
- [63: How do you handle a ConcurrentAppendException?](#63-how-do-you-handle-a-concurrentappendexception)
- [64: How do you run two MERGE jobs into the same table?](#64-how-do-you-run-two-merge-jobs-into-the-same-table)
- [65: How does Delta keep a failed write from leaving partial data?](#65-how-does-delta-keep-a-failed-write-from-leaving-partial-data)
- [66: What is the difference between RESTORE and time travel reads?](#66-what-is-the-difference-between-restore-and-time-travel-reads)
- [67: How do you check which operation changed a table and who ran it?](#67-how-do-you-check-which-operation-changed-a-table-and-who-ran-it)
- [68: How does OPTIMIZE with a WHERE clause work?](#68-how-does-optimize-with-a-where-clause-work)
- [69: What is ZORDER BY and how do you use it?](#69-what-is-zorder-by-and-how-do-you-use-it)
- [70: How do you enable liquid clustering on a table?](#70-how-do-you-enable-liquid-clustering-on-a-table)
- [71: How does liquid clustering differ from partitioning and ZORDER?](#71-how-does-liquid-clustering-differ-from-partitioning-and-zorder)
- [72: How do you choose between partitioning and liquid clustering?](#72-how-do-you-choose-between-partitioning-and-liquid-clustering)
- [73: What are auto compaction and optimized writes?](#73-what-are-auto-compaction-and-optimized-writes)
- [74: How do you set and read table properties?](#74-how-do-you-set-and-read-table-properties)
- [75: How is VACUUM different from OPTIMIZE?](#75-how-is-vacuum-different-from-optimize)
- [76: Why should you avoid setting VACUUM retention below 7 days?](#76-why-should-you-avoid-setting-vacuum-retention-below-7-days)
- [77: How do you preview what VACUUM would delete?](#77-how-do-you-preview-what-vacuum-would-delete)
- [78: How do you turn on change data feed and read the changes?](#78-how-do-you-turn-on-change-data-feed-and-read-the-changes)
- [79: What values does _change_type have in the change data feed?](#79-what-values-does-_change_type-have-in-the-change-data-feed)
- [80: How do you rename or drop a column in a Delta table?](#80-how-do-you-rename-or-drop-a-column-in-a-delta-table)
- [81: What is column mapping and why would you use it?](#81-what-is-column-mapping-and-why-would-you-use-it)
- [82: How do you add and change columns with ALTER TABLE?](#82-how-do-you-add-and-change-columns-with-alter-table)
- [83: What is type widening in Delta Lake?](#83-what-is-type-widening-in-delta-lake)
- [84: How do CHECK constraints behave when a write violates them?](#84-how-do-check-constraints-behave-when-a-write-violates-them)
- [85: How do you check a table for a constraint or property before you rely on it?](#85-how-do-you-check-a-table-for-a-constraint-or-property-before-you-rely-on-it)
- [86: How does a Delta table work as a streaming source and sink?](#86-how-does-a-delta-table-work-as-a-streaming-source-and-sink)
- [87: What does DESCRIBE HISTORY show for a MERGE?](#87-what-does-describe-history-show-for-a-merge)
- [88: How do you restore one deleted row without rolling back the whole table?](#88-how-do-you-restore-one-deleted-row-without-rolling-back-the-whole-table)
- [89: How do you read only the rows that changed between two versions?](#89-how-do-you-read-only-the-rows-that-changed-between-two-versions)
- [90: How can a Node.js service query a Delta table?](#90-how-can-a-nodejs-service-query-a-delta-table)
- [91: What is a shallow clone and how does it differ from a deep clone?](#91-what-is-a-shallow-clone-and-how-does-it-differ-from-a-deep-clone)
- [92: How do you convert an existing Parquet folder into a Delta table?](#92-how-do-you-convert-an-existing-parquet-folder-into-a-delta-table)
- [93: Why does too many partitions hurt performance?](#93-why-does-too-many-partitions-hurt-performance)
- [94: How do you confirm that a query is skipping files?](#94-how-do-you-confirm-that-a-query-is-skipping-files)
- [95: What is the table feature protocol check?](#95-what-is-the-table-feature-protocol-check)
- [96: How do you make a Delta write idempotent?](#96-how-do-you-make-a-delta-write-idempotent)
- [97: How do you deduplicate a batch and keep the latest record?](#97-how-do-you-deduplicate-a-batch-and-keep-the-latest-record)
- [98: How do you use Delta with an UPDATE that depends on a window function?](#98-how-do-you-use-delta-with-an-update-that-depends-on-a-window-function)
- [99: How do you run Delta Lake tests on a laptop?](#99-how-do-you-run-delta-lake-tests-on-a-laptop)
- [100: How do you use MERGE safely in a nightly load job?](#100-how-do-you-use-merge-safely-in-a-nightly-load-job)

### Advanced Questions (101-150)

- [101: What actions are recorded in a Delta log entry?](#101-what-actions-are-recorded-in-a-delta-log-entry)
- [102: How does a reader reconstruct the table state?](#102-how-does-a-reader-reconstruct-the-table-state)
- [103: What is Checkpoint V2?](#103-what-is-checkpoint-v2)
- [104: How does Checkpoint V2 help concurrency?](#104-how-does-checkpoint-v2-help-concurrency)
- [105: What do the log retention and deleted file retention settings control?](#105-what-do-the-log-retention-and-deleted-file-retention-settings-control)
- [106: How do deletion vectors change DELETE, UPDATE and MERGE?](#106-how-do-deletion-vectors-change-delete-update-and-merge)
- [107: How do you enable deletion vectors and what do they cost?](#107-how-do-you-enable-deletion-vectors-and-what-do-they-cost)
- [108: Why does deletion vector purging matter for GDPR deletes?](#108-why-does-deletion-vector-purging-matter-for-gdpr-deletes)
- [109: What is row tracking?](#109-what-is-row-tracking)
- [110: How do you enable row tracking?](#110-how-do-you-enable-row-tracking)
- [111: How does data skipping decide which columns get stats?](#111-how-does-data-skipping-decide-which-columns-get-stats)
- [112: How does liquid clustering interact with stats?](#112-how-does-liquid-clustering-interact-with-stats)
- [113: How do you choose clustering keys for a multi-tenant table?](#113-how-do-you-choose-clustering-keys-for-a-multi-tenant-table)
- [114: What does Predictive Optimization do?](#114-what-does-predictive-optimization-do)
- [115: What is UniForm?](#115-what-is-uniform)
- [116: How do you enable UniForm on a Delta table?](#116-how-do-you-enable-uniform-on-a-delta-table)
- [117: What are the trade-offs of UniForm?](#117-what-are-the-trade-offs-of-uniform)
- [118: How does Delta compare with Apache Iceberg?](#118-how-does-delta-compare-with-apache-iceberg)
- [119: How does Delta compare with Apache Hudi?](#119-how-does-delta-compare-with-apache-hudi)
- [120: How do you pick between Delta, Iceberg and Hudi for a new project?](#120-how-do-you-pick-between-delta-iceberg-and-hudi-for-a-new-project)
- [121: How does Delta achieve reliable reads on object storage?](#121-how-does-delta-achieve-reliable-reads-on-object-storage)
- [122: What are catalog-managed tables?](#122-what-are-catalog-managed-tables)
- [123: How do you check whether a table needs maintenance?](#123-how-do-you-check-whether-a-table-needs-maintenance)
- [124: How do you tune the target file size for OPTIMIZE?](#124-how-do-you-tune-the-target-file-size-for-optimize)
- [125: Why can a MERGE be slow even with a small source?](#125-why-can-a-merge-be-slow-even-with-a-small-source)
- [126: What is low shuffle MERGE?](#126-what-is-low-shuffle-merge)
- [127: How does MERGE rewrite data internally?](#127-how-does-merge-rewrite-data-internally)
- [128: How do frequent small updates cause write amplification?](#128-how-do-frequent-small-updates-cause-write-amplification)
- [129: How do you design an idempotent SCD Type 2 pipeline with late data?](#129-how-do-you-design-an-idempotent-scd-type-2-pipeline-with-late-data)
- [130: What is replaceWhere and how does it differ from MERGE?](#130-what-is-replacewhere-and-how-does-it-differ-from-merge)
- [131: How do you handle a GDPR erasure request across Delta history?](#131-how-do-you-handle-a-gdpr-erasure-request-across-delta-history)
- [132: How does filter pushdown use file stats?](#132-how-does-filter-pushdown-use-file-stats)
- [133: How does Delta handle nested struct evolution?](#133-how-does-delta-handle-nested-struct-evolution)
- [134: How do you recover from a bad VACUUM that removed files you still need?](#134-how-do-you-recover-from-a-bad-vacuum-that-removed-files-you-still-need)
- [135: How do you troubleshoot a ConcurrentDeleteReadException?](#135-how-do-you-troubleshoot-a-concurrentdeletereadexception)
- [136: What causes many files to pile up, and how do you fix it?](#136-what-causes-many-files-to-pile-up-and-how-do-you-fix-it)
- [137: How does a table with millions of files behave, and what helps?](#137-how-does-a-table-with-millions-of-files-behave-and-what-helps)
- [138: How do wide tables with many columns affect Delta performance?](#138-how-do-wide-tables-with-many-columns-affect-delta-performance)
- [139: What is Delta Kernel?](#139-what-is-delta-kernel)
- [140: How do external engines read Databricks Delta tables?](#140-how-do-external-engines-read-databricks-delta-tables)
- [141: How does Delta protocol versioning keep old readers safe?](#141-how-does-delta-protocol-versioning-keep-old-readers-safe)
- [142: How do you test table health after a big change?](#142-how-do-you-test-table-health-after-a-big-change)
- [143: Scenario: a nightly MERGE fails with a concurrent modification error. How do you diagnose it?](#143-scenario-a-nightly-merge-fails-with-a-concurrent-modification-error-how-do-you-diagnose-it)
- [144: Scenario: a streaming job created tens of millions of tiny files. How do you fix it?](#144-scenario-a-streaming-job-created-tens-of-millions-of-tiny-files-how-do-you-fix-it)
- [145: Scenario: a bad MERGE corrupted a production table. What are your options?](#145-scenario-a-bad-merge-corrupted-a-production-table-what-are-your-options)
- [146: Scenario: the source system adds columns without notice. How do you handle the drift?](#146-scenario-the-source-system-adds-columns-without-notice-how-do-you-handle-the-drift)
- [147: Scenario: a dashboard shows slightly stale data after a compaction. Could Delta be the cause?](#147-scenario-a-dashboard-shows-slightly-stale-data-after-a-compaction-could-delta-be-the-cause)
- [148: Scenario: you must keep 90 days of history for audits, but storage costs are rising. What do you do?](#148-scenario-you-must-keep-90-days-of-history-for-audits-but-storage-costs-are-rising-what-do-you-do)
- [149: Scenario: you need to publish a change data feed to a downstream team. How do you design it?](#149-scenario-you-need-to-publish-a-change-data-feed-to-a-downstream-team-how-do-you-design-it)
- [150: When should you not use Delta Lake?](#150-when-should-you-not-use-delta-lake)

---

# Easy Questions (1-50)

## 1: What is Delta Lake?

Delta Lake is an open source storage layer that sits on top of cloud object storage such as S3, ADLS or GCS. It stores data as Parquet files and adds a transaction log next to them. That log gives the files ACID transactions, schema enforcement, time travel and efficient metadata handling. Databricks created it, and it is now a Linux Foundation project.

## 2: How is a Delta table physically stored on disk?

A Delta table is a folder. It holds Parquet data files, usually split by partition folders if the table is partitioned, plus a `_delta_log` folder. The data files are never edited in place. Changes add new Parquet files and record in the log which files are now part of the table.

## 3: What is the _delta_log folder and what does it contain?

The `_delta_log` folder is the transaction log. It holds numbered JSON commit files such as `00000000000000000005.json`, plus checkpoint files in Parquet format. Each commit file lists actions like adding a file, removing a file, changing metadata or recording the protocol version. Readers replay the log to find the current set of files that make up the table.

## 4: What is a commit in the Delta transaction log?

A commit is one atomic write of a new JSON file in `_delta_log`, named with the next version number. A single write job, such as an INSERT or a MERGE, produces one commit. Until the commit file exists, no reader sees the new data. Once it exists, every reader sees the whole change or none of it.

## 5: What are the ACID guarantees Delta Lake provides?

Delta gives atomicity, because a write either becomes a whole commit or does not happen. It gives consistency, because readers see a valid table state. It gives isolation, because concurrent writers are serialized or checked for conflicts. It gives durability, because committed data and the log live in durable object storage. These guarantees hold for the table even though the data sits in plain Parquet files.

## 6: How do you create a Delta table with SQL?

Use `CREATE TABLE` with the `USING DELTA` clause, or omit it on Databricks where Delta is the default format.

```sql
CREATE TABLE IF NOT EXISTS sales.orders (
  order_id BIGINT,
  customer_id BIGINT,
  amount DECIMAL(10, 2),
  order_date DATE
)
USING DELTA
PARTITIONED BY (order_date);
```

## 7: How do you create a Delta table from a DataFrame in PySpark?

Write the DataFrame with the `delta` format. Use `saveAsTable` to register it in the metastore, or `save` with a path to write it to a location.

```python
df = spark.read.table("raw.orders")

df.write.format("delta").mode("overwrite").saveAsTable("sales.orders")

# Or write to a path without registering a table name
df.write.format("delta").mode("overwrite").save("/Volumes/main/sales/raw_orders_delta")
```

## 8: What is the difference between a managed and an external Delta table?

A managed table has Databricks decide where the data lives, and dropping the table deletes the data too. An external table points at a location you choose, and dropping it only removes the metadata entry. Both are Delta tables with the same log format. Unity Catalog adds rules about which kinds are allowed, and new tables are managed by default.

## 9: How do you read a Delta table in PySpark and with SQL?

In SQL, select from the table name. In PySpark, use `spark.read.table` for a registered table, or `spark.read.format("delta").load(path)` for a path.

```python
orders = spark.read.table("sales.orders")
orders_by_path = spark.read.format("delta").load("/Volumes/main/sales/raw_orders_delta")
```

```sql
SELECT order_id, amount FROM sales.orders WHERE order_date = DATE'2026-12-01';
```

## 10: How does append mode differ from overwrite mode when writing Delta?

Append adds the new rows as new files and leaves the existing files alone. Overwrite replaces the whole table content in one commit: old files are marked removed in the log and the new files are added. Readers see either the old version or the new version, never a half-written state. Overwrite does not delete the old Parquet files right away, which is why time travel still works after it.

## 11: What does INSERT INTO do on a Delta table versus INSERT OVERWRITE?

`INSERT INTO` appends rows and creates one new commit. `INSERT OVERWRITE` replaces all rows, or only the partitions you name, in one commit. For a partitioned table, `INSERT OVERWRITE` with a partition spec replaces just those partitions, which makes it a simple way to reload a day of data.

```sql
INSERT INTO sales.orders SELECT * FROM staging.orders_today;

INSERT OVERWRITE sales.orders PARTITION (order_date = DATE'2026-12-01')
SELECT * FROM staging.orders_2026_12_01;
```

## 12: What is the DESCRIBE HISTORY command used for?

`DESCRIBE HISTORY` lists the commits of a Delta table. Each row shows the version number, timestamp, user, operation such as WRITE, MERGE or OPTIMIZE, and operation metrics such as the number of rows and files written. It is the main audit and debugging tool for a Delta table.

```sql
DESCRIBE HISTORY sales.orders;
```

## 13: What is time travel in Delta Lake?

Time travel lets you read a table as it was at an earlier version or timestamp. This works because old data files are kept until VACUUM removes them, and the log records which files belonged to each version. Typical uses are auditing, reproducing a report, and recovering from a bad write.

## 14: How do you query an older version of a Delta table by version number?

Use `VERSION AS OF` in SQL, or the `versionAsOf` option in PySpark.

```sql
SELECT * FROM sales.orders VERSION AS OF 12;
```

```python
old = spark.read.format("delta").option("versionAsOf", 12).table("sales.orders")
```

## 15: How do you query a Delta table as of a timestamp?

Use `TIMESTAMP AS OF` in SQL, or the `timestampAsOf` option in PySpark. Delta returns the latest version committed at or before that time.

```sql
SELECT * FROM sales.orders TIMESTAMP AS OF '2026-12-01 08:00:00';
```

```python
old = (spark.read.format("delta")
       .option("timestampAsOf", "2026-12-01 08:00:00")
       .table("sales.orders"))
```

## 16: What is the @ syntax for time travel?

The `@` syntax is a shorthand in the table name. `table@v12` reads version 12, and `table@20261201080000000` reads a timestamp in the form `yyyyMMddHHmmssSSS`. It works in SQL and is handy in quick queries.

```sql
SELECT * FROM sales.orders@v12;
```

## 17: What does DESCRIBE DETAIL show?

`DESCRIBE DETAIL` returns one row with table-level information: the location, the current format and protocol versions, the number of files, the total size in bytes, partition columns, clustering columns and table properties. Use it when you need the physical facts about a table rather than its history.

```sql
DESCRIBE DETAIL sales.orders;
```

## 18: What is schema enforcement in Delta Lake?

Schema enforcement rejects writes whose columns or types do not match the table schema. If a DataFrame has an extra column or a string where the table expects an integer, the write fails and nothing is committed. This stops bad data from silently changing the table layout that downstream queries depend on.

## 19: What is schema evolution and how do you enable it on write?

Schema evolution lets a write add new columns to the table schema. You turn it on for a DataFrame write with the `mergeSchema` option. Without it, a new column causes a schema mismatch error.

```python
new_df.write.format("delta") \
  .mode("append") \
  .option("mergeSchema", "true") \
  .saveAsTable("sales.orders")
```

## 20: What does mergeSchema do?

`mergeSchema` tells Delta to add columns that exist in the incoming data but not in the table, and to commit the new schema in the same transaction as the data. It only adds columns and widens types where allowed. It does not drop columns or narrow types. Use it deliberately, because an accidental extra column stays in the table history.

## 21: How do you update rows in a Delta table?

Use an `UPDATE` statement with a `WHERE` clause. Delta rewrites the affected files, or marks rows as deleted if deletion vectors are on, and commits the result in one transaction.

```sql
UPDATE sales.orders
SET amount = amount * 1.1
WHERE order_date >= DATE'2026-12-01';
```

## 22: How do you delete rows from a Delta table?

Use `DELETE FROM` with a predicate. The command rewrites the files that contain matching rows, or uses deletion vectors, and commits the change. The deleted rows still exist in older versions until VACUUM runs.

```sql
DELETE FROM sales.orders WHERE order_status = 'cancelled';
```

## 23: What does MERGE INTO do?

`MERGE INTO` compares a source dataset with a target Delta table on a join condition. For matched rows it can update or delete, and for unmatched source rows it can insert. It applies all of that in one atomic commit. It is the standard way to do upserts and change data loads.

## 24: What are the main clauses of MERGE?

A MERGE has up to three kinds of clauses. `WHEN MATCHED` handles rows that match on the join condition and usually runs an update or delete. `WHEN NOT MATCHED` handles source rows with no match in the target and usually inserts them. `WHEN NOT MATCHED BY SOURCE` handles target rows with no match in the source and can delete or update them.

```sql
MERGE INTO sales.customers AS t
USING staging.customers_updates AS s
ON t.customer_id = s.customer_id
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;
```

## 25: What is a checkpoint file in Delta Lake?

A checkpoint is a Parquet file in `_delta_log` that records the full state of the table at one version. Without checkpoints, a reader would have to replay every JSON commit since the table was created. With them, the reader loads the latest checkpoint and only replays the commits after it. Checkpoints are an optimization, not a source of truth.

## 26: How often are checkpoints written by default?

By default Delta writes a checkpoint every 10 commits. The interval is controlled by the table property `delta.checkpointInterval`. Checkpoints are written by the writer as part of a normal commit, so readers do not need any extra job to create them.

## 27: What is VACUUM and what does it do?

`VACUUM` deletes data files that are no longer referenced by any table version within the retention period. Overwritten and deleted files stay on storage so that time travel and concurrent readers keep working. VACUUM is the command that finally reclaims that space.

```sql
VACUUM sales.orders;
```

## 28: What is the default retention period for VACUUM?

The default is 7 days, which is 168 hours. VACUUM will not delete files newer than the retention threshold. Time travel beyond that window fails once the files are removed. You can change the threshold with the `RETAIN` clause, but shorter retention reduces your recovery options.

## 29: What is OPTIMIZE used for?

`OPTIMIZE` rewrites many small files into fewer, larger files, which speeds up reads because the engine opens fewer files. It is a compaction command and creates a new commit. Run it on tables that get frequent small writes, such as streaming or many small appends.

```sql
OPTIMIZE sales.orders;
```

## 30: What is file compaction and why does it matter?

Compaction merges small files into larger ones of a target size. Many small files cause slow listing, more task overhead and lower read throughput. Streaming and frequent small appends are the usual cause. `OPTIMIZE` is the Delta command that does compaction.

## 31: What is data skipping?

Data skipping lets the engine avoid opening files that cannot contain rows matching a filter. Delta stores min and max values and null counts for columns in each file's log entry. When a query filters on those columns, Delta checks the stats and skips files whose range does not match.

## 32: What statistics does Delta store per file?

For each data file, Delta records row count, and for the first columns of the table (by default the first 32 columns) it records min, max and null count. These stats are stored in the `add` action in the log. Data skipping uses them, so the columns you filter on most should be among the indexed ones.

## 33: What is partitioning in Delta tables and when is it useful?

Partitioning splits a table into folders by the values of one or more columns, such as `order_date`. A query that filters on the partition column reads only the matching folders. It helps for large tables with a clear, low-cardinality filter column. Over-partitioning, such as by user ID, creates many tiny files and hurts performance.

## 34: What is a generated column?

A generated column is a column whose value Delta computes from other columns on write. You declare it with `GENERATED ALWAYS AS`. Users cannot write to it directly. Delta uses it to fill values like a date derived from a timestamp, and it can use that derived column for partitioning.

```sql
CREATE TABLE sales.events (
  event_ts TIMESTAMP,
  event_date DATE GENERATED ALWAYS AS (CAST(event_ts AS DATE))
)
USING DELTA
PARTITIONED BY (event_date);
```

## 35: What is an identity column?

An identity column is a column that Delta fills with an automatically increasing value when rows are inserted. You declare it with `GENERATED ALWAYS AS IDENTITY` or `GENERATED BY DEFAULT AS IDENTITY`. Values are unique but not guaranteed to be gap-free, because a failed write can leave gaps.

```sql
CREATE TABLE sales.customers (
  customer_key BIGINT GENERATED ALWAYS AS IDENTITY,
  customer_id STRING,
  name STRING
)
USING DELTA;
```

## 36: What is a CHECK constraint?

A CHECK constraint is a rule that every row must satisfy. Delta rejects any write that would violate it, and the whole commit fails. You add one with `ALTER TABLE ... ADD CONSTRAINT`.

```sql
ALTER TABLE sales.orders ADD CONSTRAINT positive_amount CHECK (amount >= 0);
```

## 37: What is a NOT NULL constraint and how do you add one?

A NOT NULL constraint forbids nulls in a column. You can declare it in `CREATE TABLE`, or add it later to an existing column that has no nulls. Adding it fails if the table already contains nulls in that column.

```sql
ALTER TABLE sales.orders ALTER COLUMN customer_id SET NOT NULL;
```

## 38: What is RESTORE?

`RESTORE` rolls a table back to an earlier version or timestamp. It does not delete history. It creates a new commit that makes the table match the older state, so the bad commit stays visible in `DESCRIBE HISTORY`. It works only if the data files it needs have not been removed by VACUUM.

```sql
RESTORE TABLE sales.orders TO VERSION AS OF 12;
```

## 39: What is Parquet and why does Delta use it?

Parquet is an open, columnar file format. It stores each column together, compresses well and supports column pruning and predicate pushdown. Delta uses Parquet for the data files because it is efficient for analytics and is widely readable by other engines. The Delta log then adds the transactional layer on top.

## 40: What is the difference between Delta Lake and a plain data lake of Parquet files?

A folder of Parquet files has no transactions. Readers can see half-written data, failed jobs leave partial files, and there is no reliable way to update or delete rows. Delta adds a transaction log, ACID commits, schema checks, time travel and row-level DML. The data stays in open Parquet files.

## 41: What is a Delta table version?

A version is the number of the commit that produced the table state. Version 0 is the first commit, and each new commit increments it by one. Time travel, RESTORE and change data feed all address data by version number.

## 42: What is the difference between a table name and a table path?

A table name is an entry in a metastore, such as Unity Catalog or the Hive metastore, that points at a location. A path is the storage location itself, like an S3 or ADLS URI. The same Delta folder can be read by path with no metastore entry, or registered under a name.

## 43: How do you check the current version of a Delta table?

Look at the first row of `DESCRIBE HISTORY`, or query the history with a limit of one. The highest version number is the current one.

```sql
DESCRIBE HISTORY sales.orders LIMIT 1;
```

## 44: Does Delta Lake require a specific runtime?

Delta is an open format, so any engine that implements the Delta protocol can read and write it. Databricks Runtime includes Delta built in and adds features ahead of the open source release. Apache Spark users install the `delta-spark` package. Feature support varies by engine and version, so check the protocol and table features before you rely on one.

## 45: What happens if you run DELETE without a WHERE clause?

It deletes every row, but the table itself and its schema stay. Delta commits one delete for the whole table, and the old files remain available for time travel until VACUUM runs. Use `TRUNCATE TABLE` if you only want to empty a table, or `DROP TABLE` if you want to remove it.

## 46: What does CREATE OR REPLACE TABLE do?

It creates the table if it does not exist, or replaces it if it does. The old table is replaced in one commit, and its history continues in the new table's log. It is useful for rebuilding a table from a query in a repeatable job.

```sql
CREATE OR REPLACE TABLE sales.daily_totals AS
SELECT order_date, SUM(amount) AS total
FROM sales.orders
GROUP BY order_date;
```

## 47: What are the Delta protocol reader and writer versions?

The protocol versions tell an engine which features a table uses and whether it can read or write it. A reader that does not support a required reader feature must refuse to read the table. A writer with an older writer version must refuse to write. Newer Delta tables use table features instead of just version numbers, which lets features be opted in one at a time.

## 48: What is liquid clustering in one sentence?

Liquid clustering is a Delta layout feature that clusters data by chosen columns without fixed partition folders, and it adapts as the data changes. You set the clustering keys with `CLUSTER BY`. Then `OPTIMIZE` rearranges files around those keys.

```sql
CREATE TABLE sales.orders_clustered (
  order_id BIGINT,
  customer_id BIGINT,
  order_date DATE
)
USING DELTA
CLUSTER BY (customer_id);
```

## 49: How can a Node.js service read a Delta table?

A service usually reads through a Databricks SQL warehouse, using the `@databricks/sql` driver. The service never reads Parquet or the log directly. It sends a SQL query and gets rows back.

```javascript
const { DBSQLClient } = require("@databricks/sql");

const client = new DBSQLClient();
await client.connect({
  host: process.env.DATABRICKS_HOST,
  path: process.env.DATABRICKS_HTTP_PATH,
  authType: "access-token",
  token: process.env.DATABRICKS_TOKEN,
});

const session = await client.openSession();
const op = await session.executeStatement(
  "SELECT order_id, amount FROM sales.orders WHERE order_date = current_date()",
  { runAsync: true },
);
const rows = await op.fetchAll();
await op.close();
await session.close();
await client.close();
```

## 50: What is the difference between a Delta table and a Delta Sharing share?

A Delta table is the storage object itself, with its files and log. Delta Sharing is an open protocol that lets a provider give read-only access to tables, or a subset of them, to recipients on other platforms. The recipient does not copy the data. The provider decides which tables are shared and can revoke access.

# Moderate Questions (51-100)

## 51: How do you run an upsert with MERGE in PySpark?

Use the `DeltaTable` API from `delta.tables`. Build the merge with a join condition, then chain `whenMatchedUpdateAll` and `whenNotMatchedInsertAll`. The whole merge commits once.

```python
from delta.tables import DeltaTable

target = DeltaTable.forName(spark, "sales.customers")
updates = spark.read.table("staging.customers_updates")

(target.alias("t")
  .merge(updates.alias("s"), "t.customer_id = s.customer_id")
  .whenMatchedUpdateAll()
  .whenNotMatchedInsertAll()
  .execute())
```

## 52: How do you write an SCD Type 1 load with MERGE?

SCD Type 1 overwrites the old attribute values, so history is not kept. You merge the source into the target on the business key, update the matched rows, and insert the new ones. Only the current state is stored.

```sql
MERGE INTO dim.customer AS t
USING staging.customer_updates AS s
ON t.customer_id = s.customer_id
WHEN MATCHED AND (t.email <> s.email OR t.city <> s.city) THEN
  UPDATE SET t.email = s.email, t.city = s.city
WHEN NOT MATCHED THEN
  INSERT (customer_id, email, city) VALUES (s.customer_id, s.email, s.city);
```

## 53: How do you write an SCD Type 2 load with MERGE?

SCD Type 2 keeps history by closing the old row and inserting a new current row. A common pattern unions the source rows with a copy of the changed rows, using a null merge key. The first branch expires the old current row, and the second inserts the new version.

```sql
MERGE INTO dim.customer AS t
USING (
  -- Rows that change an existing current record, keyed for the expire step
  SELECT s.customer_id AS merge_key, s.* FROM staging.customer_updates s
  JOIN dim.customer d
    ON d.customer_id = s.customer_id AND d.is_current = true
  WHERE d.email <> s.email OR d.city <> s.city
  UNION ALL
  -- All source rows, keyed for the insert step
  SELECT NULL AS merge_key, s.* FROM staging.customer_updates s
) AS s
ON t.customer_id = s.merge_key AND t.is_current = true
WHEN MATCHED AND (t.email <> s.email OR t.city <> s.city) THEN
  UPDATE SET t.is_current = false, t.end_date = current_date()
WHEN NOT MATCHED THEN
  INSERT (customer_id, email, city, is_current, start_date, end_date)
  VALUES (s.customer_id, s.email, s.city, true, current_date(), NULL);
```

## 54: What happens when several source rows match one target row in MERGE?

Delta raises an error, because it cannot decide which source row should update the target. The fix is to deduplicate the source before the MERGE, so each key appears once. Pick the newest record by a timestamp or sequence column.

## 55: How do you deduplicate source rows before a MERGE?

Use a window function such as `ROW_NUMBER` ordered by the change timestamp, and keep row 1 per key. Put this in a view or a temporary table, then merge from it.

```sql
CREATE OR REPLACE TEMP VIEW customer_latest AS
SELECT * FROM (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY updated_at DESC) AS rn
  FROM staging.customer_updates
) WHERE rn = 1;
```

## 56: What is the WHEN NOT MATCHED BY SOURCE clause?

It handles target rows that have no matching source row. You can delete them, which is useful for full snapshot syncs where removed records should disappear, or update a flag such as `is_active`. Without it, MERGE never touches target rows that the source omits.

```sql
MERGE INTO sales.customers AS t
USING staging.customers_snapshot AS s
ON t.customer_id = s.customer_id
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *
WHEN NOT MATCHED BY SOURCE THEN UPDATE SET t.is_active = false;
```

## 57: How do you add a condition to a MERGE clause?

Add an `AND` condition after `WHEN MATCHED` or `WHEN NOT MATCHED`. Only rows that satisfy the condition take that action. Clauses are checked in order, so the first clause whose condition is true wins, and conditional delete clauses are common.

```sql
MERGE INTO sales.orders AS t
USING staging.order_changes AS s
ON t.order_id = s.order_id
WHEN MATCHED AND s.op = 'DELETE' THEN DELETE
WHEN MATCHED AND s.op = 'UPDATE' THEN UPDATE SET *
WHEN NOT MATCHED AND s.op <> 'DELETE' THEN INSERT *;
```

## 58: What does WITH SCHEMA EVOLUTION do in a MERGE?

On Databricks, `MERGE WITH SCHEMA EVOLUTION INTO` lets the merge add source columns that the target does not have. Without it, MERGE fails on the new column. The schema change is committed in the same transaction as the data.

```sql
MERGE WITH SCHEMA EVOLUTION INTO sales.customers AS t
USING staging.customers_v2 AS s
ON t.customer_id = s.customer_id
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;
```

## 59: How do you update a Delta table from values in another table?

Use `MERGE` with the other table as the source, because `UPDATE` in Delta does not support a join. Put the join key in the `ON` clause and set the target columns from the source in the matched branch.

```sql
MERGE INTO sales.orders AS t
USING pricing.price_changes AS p
ON t.product_id = p.product_id
WHEN MATCHED THEN UPDATE SET t.unit_price = p.new_price;
```

## 60: What is optimistic concurrency control in Delta Lake?

Delta lets writers work in parallel without locks. Each writer reads a version of the table, computes its change, and then tries to commit the next log version. If another writer committed first, the second writer checks whether the two changes conflict. If they do not, it retries on top of the new version. If they do, it fails with a concurrency exception.

## 61: What isolation levels does Delta support?

Delta supports `WriteSerializable` and `Serializable`. `WriteSerializable` is the default. It guarantees that the commit history is equivalent to some serial order of writes, but reads can see a snapshot that is not fully serialized with writes. `Serializable` also orders reads, at the cost of more conflicts. You set it with the table property `delta.isolationLevel`.

## 62: Which concurrency exceptions can Delta raise?

The common ones are `ConcurrentAppendException`, when another commit added files your command read; `ConcurrentDeleteReadException`, when another commit deleted files you read; `ConcurrentDeleteDeleteException`, when two commits deleted the same file; and `MetadataChangedException`, when the schema or table properties changed underneath you. A `ProtocolChangedException` happens when the protocol version changes during your write.

## 63: How do you handle a ConcurrentAppendException?

For an append-only job, the usual fix is to retry the write, because a fresh attempt reads the new version and commits cleanly. Make the job idempotent, so a retry does not duplicate rows. Partitioning or clustering the table so concurrent writers touch different files also reduces these conflicts.

## 64: How do you run two MERGE jobs into the same table?

You can run them in parallel as long as their matched rows do not overlap. Delta detects conflicts at the file level, so two merges that rewrite the same file conflict. Partition the source by key range, or cluster the table by the merge key, so each job touches separate files. Otherwise, queue the jobs.

## 65: How does Delta keep a failed write from leaving partial data?

A write first writes new Parquet files, which no reader can see because they are not in the log yet. Only when the commit JSON is written atomically does the change become visible. If a job dies before the commit, the new files are orphaned and VACUUM later removes them.

## 66: What is the difference between RESTORE and time travel reads?

A time travel read only returns old data to the caller and leaves the table unchanged. `RESTORE` changes the current table, making it match the old version by writing a new commit. Use time travel to inspect or compare history. Use RESTORE to recover the live table.

## 67: How do you check which operation changed a table and who ran it?

Query `DESCRIBE HISTORY`. Each row includes `userName`, `operation`, `operationParameters` and `operationMetrics`. Filter on the operation, such as `MERGE` or `DELETE`, to find the change you care about.

```sql
SELECT version, timestamp, userName, operation, operationMetrics
FROM (DESCRIBE HISTORY sales.orders)
WHERE operation IN ('MERGE', 'DELETE')
ORDER BY version DESC;
```

## 68: How does OPTIMIZE with a WHERE clause work?

You can limit compaction to a subset of the table, such as the most recent partition. This avoids rewriting old, stable files. It is a common way to keep OPTIMIZE costs under control on large tables.

```sql
OPTIMIZE sales.orders WHERE order_date >= DATE'2026-12-01';
```

## 69: What is ZORDER BY and how do you use it?

`ZORDER BY` is an older layout technique. It sorts data files so that rows with similar values in the chosen columns are stored together, which makes data skipping more effective. You apply it with `OPTIMIZE`. It rewrites the files that are in scope each time it runs.

```sql
OPTIMIZE sales.orders ZORDER BY (customer_id);
```

## 70: How do you enable liquid clustering on a table?

For a new table, use `CLUSTER BY` in `CREATE TABLE`. For an existing table, use `ALTER TABLE ... CLUSTER BY`. Then run `OPTIMIZE` so existing data is clustered. Liquid clustering is the recommended layout for new tables.

```sql
ALTER TABLE sales.orders CLUSTER BY (customer_id, order_date);
OPTIMIZE sales.orders;
```

## 71: How does liquid clustering differ from partitioning and ZORDER?

Partitioning creates fixed folders, and its cost grows with the number of partition values. ZORDER reorders files but needs an explicit `OPTIMIZE` with the columns each time, and it cannot be changed without rewriting. Liquid clustering keeps the clustering keys in table metadata, works incrementally, and lets you change the keys later with `ALTER TABLE`. It also does not need partition folders.

## 72: How do you choose between partitioning and liquid clustering?

Choose partitioning when you have a clear, low-cardinality column that is always filtered and you need physical isolation, such as a date column for retention or GDPR deletes. Choose liquid clustering for most other tables, especially when the filter columns are high cardinality or change over time. Avoid partitioning on a column with high cardinality, and never partition a table smaller than about 1 TB.

## 73: What are auto compaction and optimized writes?

Optimized writes make Spark write larger files directly, by shuffling data before writing so each task produces fewer, bigger files. Auto compaction runs a small OPTIMIZE after a write when many small files were produced. Both reduce the small files problem. They are controlled with table properties such as `delta.autoOptimize.optimizeWrite` and `delta.autoOptimize.autoCompact`, or the matching Spark session settings.

## 74: How do you set and read table properties?

Set them with `ALTER TABLE ... SET TBLPROPERTIES` or at creation with `TBLPROPERTIES`. Read them with `SHOW TBLPROPERTIES`. Properties control behavior such as checkpoint interval, retention and change data feed.

```sql
ALTER TABLE sales.orders SET TBLPROPERTIES (
  'delta.checkpointInterval' = '20',
  'delta.enableChangeDataFeed' = 'true'
);

SHOW TBLPROPERTIES sales.orders;
```

## 75: How is VACUUM different from OPTIMIZE?

`OPTIMIZE` combines small files into larger ones and adds a commit. It does not delete old files from storage. `VACUUM` deletes files that no table version still references and that are older than the retention threshold. Run OPTIMIZE to speed up reads, and VACUUM to free storage.

## 76: Why should you avoid setting VACUUM retention below 7 days?

Short retention can delete files that a long-running query, a streaming job or a concurrent reader still needs, causing failures. It also removes the time travel window. Delta blocks retention below the default unless you disable the safety check, which you should only do knowingly. Keep at least the default unless your recovery and compliance needs say otherwise.

## 77: How do you preview what VACUUM would delete?

Run `VACUUM ... DRY RUN`. It lists the files that would be removed and deletes nothing. Use it before changing retention or after a large delete, to check the impact.

```sql
VACUUM sales.orders DRY RUN;
```

## 78: How do you turn on change data feed and read the changes?

Enable it with the table property `delta.enableChangeDataFeed`. Then read changes between versions with the `table_changes` function or the `readChangeFeed` option. Each row carries `_change_type`, `_commit_version` and `_commit_timestamp`.

```sql
ALTER TABLE sales.orders SET TBLPROPERTIES ('delta.enableChangeDataFeed' = 'true');

SELECT * FROM table_changes('sales.orders', 5, 8);
```

```python
changes = (spark.read.format("delta")
           .option("readChangeFeed", "true")
           .option("startingVersion", 5)
           .table("sales.orders"))
```

## 79: What values does _change_type have in the change data feed?

The values are `insert`, `delete`, `update_preimage` and `update_postimage`. An update shows up as a pair: the old row values with `update_preimage`, and the new values with `update_postimage`. Filter on `_change_type` to get only the rows you need.

## 80: How do you rename or drop a column in a Delta table?

Renaming and dropping need column mapping, which is set with `delta.columnMapping.mode = 'name'`. After it is on, `ALTER TABLE ... RENAME COLUMN` and `DROP COLUMN` change only the metadata and do not rewrite the Parquet files. Without column mapping, you have to rewrite the table.

```sql
ALTER TABLE sales.orders SET TBLPROPERTIES ('delta.columnMapping.mode' = 'name');
ALTER TABLE sales.orders RENAME COLUMN amount TO order_amount;
ALTER TABLE sales.orders DROP COLUMN legacy_flag;
```

## 81: What is column mapping and why would you use it?

Column mapping gives each column a stable physical ID in the Parquet files, separate from its name. That lets you rename and drop columns safely, and it is required by some features such as UniForm for Iceberg. Turn it on before you need renames, because enabling it later is a protocol upgrade.

## 82: How do you add and change columns with ALTER TABLE?

Use `ADD COLUMNS` to add new columns, which are null for old rows. Use `ALTER COLUMN` to change comments, nullability or, with type widening, some numeric types. Other type changes need a rewrite, usually done with a CTAS or an overwrite.

```sql
ALTER TABLE sales.orders ADD COLUMNS (channel STRING COMMENT 'sales channel');
ALTER TABLE sales.orders ALTER COLUMN channel COMMENT 'web, app or store';
```

## 83: What is type widening in Delta Lake?

Type widening lets a column change to a wider compatible type, such as `INT` to `BIGINT`, without rewriting the data files. Delta records the change in the schema and reads old files with the wider type. Enable it with the `delta.enableTypeWidening` table property. It only supports certain type changes, so check the documentation for the exact list.

## 84: How do CHECK constraints behave when a write violates them?

The whole write fails, and no rows from that write are committed. Delta checks the constraint against the new rows before commit. This makes CHECK constraints a hard guarantee rather than a warning. Violations show the constraint name in the error message.

## 85: How do you check a table for a constraint or property before you rely on it?

Use `DESCRIBE DETAIL` for properties, or `SHOW TBLPROPERTIES`. For constraints, look at the table properties, where Delta stores them as `delta.constraints.<name>`. Checking the metadata first avoids assuming a rule is active when it is not.

## 86: How does a Delta table work as a streaming source and sink?

A Delta table can be read as a stream, and each new commit becomes new input for the stream. It can also be written to as a sink, where each micro-batch commits one transaction. Streaming pipelines are covered in a separate topic, so this is just the link to Delta semantics.

## 87: What does DESCRIBE HISTORY show for a MERGE?

For a MERGE, `operationMetrics` shows counts such as `numTargetRowsUpdated`, `numTargetRowsInserted`, `numTargetRowsDeleted` and `numSourceRows`. These numbers tell you what the merge did, which is useful for checking a load. A zero in the updated or inserted count on an expected load is a warning sign.

```sql
SELECT version, operationMetrics.numTargetRowsUpdated, operationMetrics.numTargetRowsInserted
FROM (DESCRIBE HISTORY sales.customers)
WHERE operation = 'MERGE';
```

## 88: How do you restore one deleted row without rolling back the whole table?

Read the old version and insert or merge only the missing row back. A full RESTORE would undo every change since that version, which is usually too much. Use a `WHERE` filter on the old read and a `MERGE` with `WHEN NOT MATCHED`.

```sql
MERGE INTO sales.orders AS t
USING (SELECT * FROM sales.orders VERSION AS OF 12 WHERE order_id = 1001) AS s
ON t.order_id = s.order_id
WHEN NOT MATCHED THEN INSERT *;
```

## 89: How do you read only the rows that changed between two versions?

Use the change data feed with a starting and ending version. This returns inserts, deletes and update pairs, so it is more precise than comparing two snapshots. The feed only covers changes made after it was enabled.

```sql
SELECT * FROM table_changes('sales.orders', 10, 15)
WHERE _change_type IN ('insert', 'update_postimage');
```

## 90: How can a Node.js service query a Delta table?

Use the same `@databricks/sql` driver as before, with a parameterized query for safety. Do not connect to the storage directly. Keep the SQL in the service so it runs on a SQL warehouse, which controls cost and access.

```javascript
const { DBSQLClient } = require("@databricks/sql");

async function recentOrders(customerId) {
  const client = new DBSQLClient();
  await client.connect({
    host: process.env.DATABRICKS_HOST,
    path: process.env.DATABRICKS_HTTP_PATH,
    authType: "access-token",
    token: process.env.DATABRICKS_TOKEN,
  });
  const session = await client.openSession();
  const op = await session.executeStatement(
    "SELECT order_id, amount FROM sales.orders WHERE customer_id = ? ORDER BY order_date DESC LIMIT 10",
    { runAsync: true, ordinalParameters: [customerId] },
  );
  const rows = await op.fetchAll();
  await op.close();
  await session.close();
  await client.close();
  return rows;
}
```

## 91: What is a shallow clone and how does it differ from a deep clone?

A shallow clone copies only the metadata and the log of a table. The new table points at the same data files as the source. A deep clone copies the data files too, so the clone is independent. Shallow clones are cheap and useful for tests, but VACUUM on the source can break them if it removes shared files.

```sql
CREATE TABLE dev.orders_test SHALLOW CLONE sales.orders;
CREATE TABLE backup.orders DEEP CLONE sales.orders;
```

## 92: How do you convert an existing Parquet folder into a Delta table?

Use `CONVERT TO DELTA`. It creates a Delta log over the existing files without rewriting the data. For partitioned data, name the partition columns so the log can record them.

```sql
CONVERT TO DELTA parquet.`/Volumes/main/landing/orders` PARTITIONED BY (order_date DATE);
```

## 93: Why does too many partitions hurt performance?

Each partition value becomes a folder with its own files. Many partitions mean many small files, so listing and planning take longer, and each task does little work. Stats are also kept per file, so tiny files give weak data skipping. Keep partitions large, usually at least about 1 GB of data each.

## 94: How do you confirm that a query is skipping files?

Run the query with `EXPLAIN` or look at the query profile in the Spark UI. The scan node shows how many files were read and how many were pruned. If the filter column is not indexed or not clustered, you will see most files read.

## 95: What is the table feature protocol check?

Delta requires an engine to support every reader or writer feature a table declares. If a table uses a feature your client lacks, the client fails with an error instead of reading wrong data. You can see the declared features in the table properties or in `DESCRIBE DETAIL`. This is why upgrading a table's features can lock out older clients.

## 96: How do you make a Delta write idempotent?

A write is idempotent when running it twice gives the same result. For streaming and batch retries, Delta supports transaction identifiers through the `txnAppId` and `txnVersion` writer options, which skip a batch that was already committed. For batch loads, use MERGE on a unique key, or `replaceWhere` for a known partition.

```python
(df.write.format("delta")
  .option("txnAppId", "orders_loader")
  .option("txnVersion", 42)
  .mode("append")
  .saveAsTable("sales.orders"))
```

## 97: How do you deduplicate a batch and keep the latest record?

Use `ROW_NUMBER` in a CTE or temporary view, then write only the rows with `rn = 1`. The same pattern works as a MERGE source. Ordering by a reliable sequence or timestamp keeps the result deterministic.

## 98: How do you use Delta with an UPDATE that depends on a window function?

`UPDATE` cannot use a window function in its `SET` clause directly. Compute the value in a subquery or CTE, then merge the result back. This is the same idea as a MERGE from a derived source.

```sql
MERGE INTO sales.orders AS t
USING (
  SELECT order_id, SUM(amount) OVER (PARTITION BY customer_id ORDER BY order_date) AS running_total
  FROM sales.orders
) AS s
ON t.order_id = s.order_id
WHEN MATCHED THEN UPDATE SET t.running_total = s.running_total;
```

## 99: How do you run Delta Lake tests on a laptop?

Install `pyspark` and the `delta-spark` package, then create a session with the Delta extensions. Write to a temporary local path. This tests your SQL and merge logic without a cluster. Behavior that depends on cloud storage or Databricks features needs an integration test.

```python
from pyspark.sql import SparkSession

spark = (SparkSession.builder
  .appName("delta-tests")
  .master("local[*]")
  .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
  .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
  .getOrCreate())
```

## 100: How do you use MERGE safely in a nightly load job?

Deduplicate the source, make the job idempotent with a batch ID, and check the row counts in `DESCRIBE HISTORY` afterward. Set the MERGE join key on a partition or clustering column to limit the scan. Keep a time travel window so a bad load can be undone with RESTORE. Alert when the counts fall outside expected bounds.

# Advanced Questions (101-150)

## 101: What actions are recorded in a Delta log entry?

Each commit file is a list of JSON actions, one per line. The main ones are `metaData` for the schema, partitioning and table properties; `protocol` for reader and writer versions and features; `add` for a new data file with its stats; `remove` for a data file that is no longer part of the table; and `commitInfo` for the operation, user and metrics. Readers apply the actions in order to rebuild the file list.

## 102: How does a reader reconstruct the table state?

The reader finds the latest checkpoint at or before the version it needs, loads its Parquet rows as the starting state, and then replays the JSON commits after it. Adds and removes are applied to get the live file set and the current metadata. The result is a snapshot, and the query scans only those files.

## 103: What is Checkpoint V2?

Checkpoint V2 is a checkpoint format that splits the state into a top-level checkpoint file plus sidecar files, all named with UUIDs. The top-level file points to the sidecars, so the checkpoint can be written in parallel and in smaller pieces. It is enabled with the `delta.checkpointPolicy` property set to `v2`. It is designed to reduce write conflicts and checkpoint cost on large tables.

## 104: How does Checkpoint V2 help concurrency?

With the older single checkpoint, a writer that needed to create a checkpoint could collide with other writers updating the same log. Sidecar files with unique names let checkpoints be written without rewriting one shared file. This means fewer conflicts on tables with many commits, and faster log replay for readers.

## 105: What do the log retention and deleted file retention settings control?

`delta.logRetentionDuration` controls how long old commit JSON and checkpoints are kept, with a default of 30 days. `delta.deletedFileRetentionDuration` controls how long removed data files are kept before VACUUM can delete them, with a default of 7 days. Time travel is limited by both, and the shorter of the two effective windows decides how far back a query can go.

## 106: How do deletion vectors change DELETE, UPDATE and MERGE?

Without deletion vectors, a DELETE rewrites every Parquet file that contains a matching row. With deletion vectors, Delta writes a small bitmap file that marks the deleted row positions in the existing file, and the data file itself is not rewritten. Reads apply the bitmap to skip those rows. This cuts write amplification for small changes to large files.

## 107: How do you enable deletion vectors and what do they cost?

Set the table property `delta.enableDeletionVectors` to `true`. Reads get a little more work, because they must apply the bitmaps. Deleted rows also stay physically in the files until a reorganization runs. Run `REORG TABLE ... APPLY (PURGE)` to rewrite those files and remove the deleted rows, and then VACUUM to delete the old files.

```sql
ALTER TABLE sales.orders SET TBLPROPERTIES ('delta.enableDeletionVectors' = 'true');
REORG TABLE sales.orders APPLY (PURGE);
VACUUM sales.orders;
```

## 108: Why does deletion vector purging matter for GDPR deletes?

A deleted row still exists in the data file and in older versions until both the purge and VACUUM have run. Erasure obligations require removing the data from storage, not just marking it deleted. A GDPR workflow should run DELETE, then REORG with PURGE, then VACUUM after the retention window, and it should record when each step finished.

## 109: What is row tracking?

Row tracking gives each row a stable row ID and a row commit version. Delta maintains these fields when rows move between files during rewrites, such as OPTIMIZE or MERGE. They make it possible to tell which rows changed in a commit without relying on file names. Downstream tools such as materialized view refresh use them to update incrementally.

## 110: How do you enable row tracking?

Set `delta.enableRowTracking` to `true`. New tables can have it at creation time. Existing tables can enable it, and the backfill assigns IDs to existing rows. The feature is recorded as a table feature in the protocol, so older clients that do not support it cannot write to the table.

## 111: How does data skipping decide which columns get stats?

By default Delta collects stats for the first 32 columns in the schema. You can change this with `delta.dataSkippingNumIndexedCols`, or name the columns explicitly with `delta.dataSkippingStatsColumns`. Long string columns are costly to index, so keep them out of the stats list unless you filter on them. Put frequently filtered columns early in the schema if you rely on the default.

## 112: How does liquid clustering interact with stats?

Clustering keys are always placed in the stats, and OPTIMIZE arranges files so each file covers a narrow range of those keys. That makes min and max values tight, so data skipping works well. If you cluster on columns that are outside the first 32, Delta still collects their stats, but check the table properties to confirm they are indexed.

## 113: How do you choose clustering keys for a multi-tenant table?

Put the tenant column first if almost every query filters on it. Add a time column next if queries also filter on a date range. Avoid high-cardinality keys that no query uses, because each extra key dilutes the clustering. Check the query patterns in a sample of logs, then test with `EXPLAIN` before and after.

## 114: What does Predictive Optimization do?

On Unity Catalog managed tables, Predictive Optimization runs OPTIMIZE, VACUUM and ANALYZE automatically based on usage and table health. It decides when maintenance pays off and skips tables where it does not. Teams that had scheduled maintenance jobs can usually remove them after it is enabled and tested. It is configured at the account or catalog level.

## 115: What is UniForm?

UniForm, short for Universal Format, writes Iceberg, and in some setups Hudi, metadata next to a Delta table, so Iceberg clients can read the same Parquet files. Delta remains the writer and source of truth, and the Iceberg metadata is generated after each commit. It lets Iceberg engines read Delta data without copying it.

## 116: How do you enable UniForm on a Delta table?

Enable column mapping and the Iceberg compatibility flag, then set the universal format property. The exact compatibility version depends on the Delta and Databricks release, so check the current documentation for your runtime.

```sql
ALTER TABLE sales.orders SET TBLPROPERTIES (
  'delta.columnMapping.mode' = 'name',
  'delta.enableIcebergCompatV2' = 'true',
  'delta.universalFormat.enabledFormats' = 'iceberg'
);
```

## 117: What are the trade-offs of UniForm?

UniForm gives you one copy of the data read by several engines, which avoids a copy pipeline. The costs are extra metadata writes on every commit, and a limited set of Delta features that are compatible with Iceberg. Features such as some deletion vector and type changes may not be readable by every Iceberg engine. Test each reader engine against your table features before you rely on it.

## 118: How does Delta compare with Apache Iceberg?

Both are open table formats with Parquet data, ACID commits and time travel. Delta keeps a JSON-based log with checkpoints and is closely tied to Spark and Databricks. Iceberg uses a tree of manifest files and snapshots, and it is designed for many engines to write to the same table. Iceberg has broad engine support, and Delta has deep Databricks integration and features such as liquid clustering.

## 119: How does Delta compare with Apache Hudi?

Hudi is built for fast upserts and incremental pulls, and it offers copy-on-write and merge-on-read table types. Delta is strongest on batch and streaming analytics with a simple log, and it has very mature MERGE and change data feed support. Hudi's record-level indexing suits high-churn key-based upserts, and Delta is simpler to operate on Databricks. Pick by workload and platform rather than by feature lists alone.

## 120: How do you pick between Delta, Iceberg and Hudi for a new project?

Start from the platform. If you are on Databricks, use Delta and enable UniForm when other engines need to read it. If many engines must write the same table and you are not tied to one vendor, Iceberg is the common choice. If you need very high-frequency record-level upserts with incremental pulls, evaluate Hudi. Test the chosen format with your real write and read patterns before committing.

## 121: How does Delta achieve reliable reads on object storage?

Delta does not rely on directory listings for correctness. The log is the source of truth, so a reader gets the file set from the log, not from listing folders. Object stores with eventual listing consistency can show stale or extra files, but they do not change what the log says is live. The commit step needs an atomic put-if-absent for the next log file, which the store or a commit coordinator must provide.

## 122: What are catalog-managed tables?

Catalog-managed tables move commit coordination to the catalog, so the catalog decides which commit wins instead of relying only on the file system. This is a way to make concurrent writes safe across engines and storage without an external lock service. It is an evolving feature, so check which engines and Delta versions support it before you adopt it.

## 123: How do you check whether a table needs maintenance?

Look at `DESCRIBE DETAIL` for `numFiles` and `sizeInBytes`, then compute the average file size. Many tiny files mean compaction is due. Check the number of versions and the size of `_delta_log`. High numbers of pending deletes suggest VACUUM is overdue.

```sql
SELECT numFiles, sizeInBytes, sizeInBytes / numFiles AS avg_file_bytes
FROM (DESCRIBE DETAIL sales.orders);
```

## 124: How do you tune the target file size for OPTIMIZE?

Delta chooses a target size based on table size, but you can set `delta.targetFileSize` to fix it. Larger files suit big scans, and smaller files suit point lookups and high-concurrency work. Measure the scan time before and after a change, because the best size depends on the query mix.

## 125: Why can a MERGE be slow even with a small source?

A MERGE must find matching target rows, so it scans every target file that could contain a match, and that scan is the usual cost. Without a good join key on a clustered or partitioned column, Delta touches most files. Rewriting many files also costs time. Add a filter on the target side with the expected key range, cluster or partition by the join key, and check the plan for the scan size.

## 126: What is low shuffle MERGE?

Low shuffle MERGE is a Databricks optimization that avoids shuffling all target rows during a MERGE. It keeps unmatched target rows in place and rewrites only the files that need change. It is on by default in recent runtimes. Its benefit is largest when the source is small relative to the target.

## 127: How does MERGE rewrite data internally?

Delta joins the source and target to find matched and unmatched rows. Files that contain matched target rows are rewritten with the updates applied, unless deletion vectors are enabled, which mark rows instead. New rows are written as new files. The whole result commits as one log entry, so a failed merge leaves the old version intact.

## 128: How do frequent small updates cause write amplification?

Each small update may rewrite a large file that holds the changed row, so a few kilobytes of change can cost gigabytes of writes. This is write amplification. Mitigations include deletion vectors, clustering by the update key so changes land in fewer files, and batching updates so each MERGE covers many rows.

## 129: How do you design an idempotent SCD Type 2 pipeline with late data?

Use a stable business key and a version timestamp from the source, not the arrival time. Deduplicate the batch first, then merge with a condition that compares timestamps, so an older late record does not overwrite a newer one. Replaying the same batch must produce the same final state. Store a batch ID to skip already loaded input when needed.

## 130: What is replaceWhere and how does it differ from MERGE?

`replaceWhere` is a write option that overwrites only the rows matching a predicate, in one atomic commit. It is simpler and cheaper than MERGE when you reload a known slice, such as a day or a partition. MERGE is for row-level upserts when keys are not aligned to a slice. Use replaceWhere when you know exactly which slice you are replacing.

```python
(new_df.write.format("delta")
  .mode("overwrite")
  .option("replaceWhere", "order_date = '2026-12-01'")
  .saveAsTable("sales.orders"))
```

## 131: How do you handle a GDPR erasure request across Delta history?

Delete the rows with DELETE or MERGE, then purge deletion vectors with REORG if they are enabled. Old versions still hold the data until VACUUM runs after the retention window. If the requirement is immediate removal from history, you must shorten retention and accept the loss of time travel, which needs an approved exception. Document each step, because deletion alone does not remove history.

## 132: How does filter pushdown use file stats?

The engine turns a filter into a check against each file's min and max. If the filter value falls outside a file's range, the file is skipped before any Parquet footer is read. Filters on expressions that are not simple column comparisons, or on columns without stats, cannot prune, so rewriting filters to be simple predicates helps.

## 133: How does Delta handle nested struct evolution?

Adding a field inside a struct is allowed with schema evolution, and old rows read the new field as null. Removing or renaming nested fields needs column mapping, the same as top-level columns. Changing a nested field's type follows the normal type rules, and narrowing types is refused. Keep nested schemas stable for downstream consumers.

## 134: How do you recover from a bad VACUUM that removed files you still need?

You cannot restore files that VACUUM has deleted from storage. The only path is to restore from a backup, a deep clone, or a source system replay. This is why retention settings and a DRY RUN before large VACUUM operations matter. Keep a backup or a deep clone for tables that cannot be rebuilt.

## 135: How do you troubleshoot a ConcurrentDeleteReadException?

The exception means a concurrent commit deleted a file your command was reading. Check `DESCRIBE HISTORY` to find the other writer's operation around that time. Common causes are an OPTIMIZE or MERGE running at the same time as a read-modify-write job. Fix it by scheduling the jobs apart, or by making the job retry on this exception. Clustering the table can reduce overlap.

## 136: What causes many files to pile up, and how do you fix it?

Frequent small appends from streaming or many parallel jobs each create files, and nothing compacts them automatically unless auto compaction or Predictive Optimization is on. Over time the table gets slow to list and plan. Fix it with OPTIMIZE on the affected partitions or with liquid clustering. Also reduce the number of writers if their output is tiny.

## 137: How does a table with millions of files behave, and what helps?

Planning cost grows with the number of files in the log and in the snapshot, so reads and writes slow down. Checkpoints help readers, but compaction and better clustering reduce the file count. Use liquid clustering so OPTIMIZE can keep files large, and check that stats are collected only on useful columns to keep the log small.

## 138: How do wide tables with many columns affect Delta performance?

Each file stores stats for indexed columns, so a wide table produces a bigger log and more metadata work. Stats on long string columns are the most expensive part. Limit the indexed columns with `delta.dataSkippingNumIndexedCols` or the explicit stats list. Parquet column pruning still helps reads that touch only a few columns.

## 139: What is Delta Kernel?

Delta Kernel is a small library that implements the Delta protocol for connectors, so engines do not each reimplement log replay. It lets other engines such as Trino or Flink read and write Delta tables with less code. It is an open source project and is part of the Delta ecosystem. Using it lowers the barrier for new engines to support Delta.

## 140: How do external engines read Databricks Delta tables?

Options include UniForm, where the table also carries Iceberg metadata for Iceberg engines, Delta Sharing for read-only access across organizations, and native Delta connectors where the engine supports them. Each option has its own feature support, so confirm which table features the reader handles. Access control belongs to the catalog that governs the table.

## 141: How does Delta protocol versioning keep old readers safe?

Every table records the minimum reader and writer versions and the features it uses. An older reader that does not understand a required feature refuses to read, instead of returning wrong results. A writer is also refused when it lacks a required writer feature. This forward-compatibility gate is what lets Delta add features without breaking old clients silently.

## 142: How do you test table health after a big change?

Check that the commit completed in `DESCRIBE HISTORY`, then compare row counts and key uniqueness with a query on the new version. Check file counts and average file size in `DESCRIBE DETAIL`. Run a sample query with EXPLAIN to confirm pruning. Keep the checks in the pipeline so failures stop downstream jobs.

```sql
SELECT COUNT(*) AS rows, COUNT(DISTINCT order_id) AS distinct_keys
FROM sales.orders;
```

## 143: Scenario: a nightly MERGE fails with a concurrent modification error. How do you diagnose it?

Look at the error class first, such as a concurrent append or delete exception. Then check `DESCRIBE HISTORY` for the other operation during the failed window. Decide whether the two writers really overlap in data. If they do, serialize the jobs or partition their input so they touch different files. If they do not, retry the failed job with backoff.

## 144: Scenario: a streaming job created tens of millions of tiny files. How do you fix it?

First stop the growth by enabling optimized writes or auto compaction on the streaming target, or by moving to liquid clustering. Then run OPTIMIZE in batches, starting with the most recent partitions, to compact the existing files. Schedule or enable Predictive Optimization for ongoing work. Check the file count afterward with DESCRIBE DETAIL.

## 145: Scenario: a bad MERGE corrupted a production table. What are your options?

Find the bad version in `DESCRIBE HISTORY`, then use RESTORE to that version if the files are still within retention. For a partial fix, read the good version with time travel and MERGE back only the wrong rows. If retention has passed, restore from a backup or deep clone. After the fix, add a data quality check to the pipeline so the next bad load is blocked.

## 146: Scenario: the source system adds columns without notice. How do you handle the drift?

Allow schema evolution only on the controlled load step, using `mergeSchema` or `WITH SCHEMA EVOLUTION`, so the table gains columns but does not lose them. Land raw data in a bronze table that keeps the full payload. Alert the owners when the schema changes, and review the new columns before downstream tables use them. Do not allow evolution on gold tables that consumers rely on.

## 147: Scenario: a dashboard shows slightly stale data after a compaction. Could Delta be the cause?

Compaction does not change the data, only the file layout, so a stale dashboard is usually caused by an older cached result, a read from an older version, or a job that has not committed yet. Check the table version the dashboard reads and the commit time in `DESCRIBE HISTORY`. Fix caching or the pipeline schedule rather than the table format.

## 148: Scenario: you must keep 90 days of history for audits, but storage costs are rising. What do you do?

Set `delta.deletedFileRetentionDuration` and `delta.logRetentionDuration` to at least 90 days so time travel covers the audit window, and rely on VACUUM to remove files older than that. Reduce waste by compacting, enabling deletion vectors for updates, and dropping unneeded columns from the table. Keep the audit log in a separate, cheaper table if you only need the summary.

## 149: Scenario: you need to publish a change data feed to a downstream team. How do you design it?

Enable the change data feed on the source table and have the downstream job read changes between versions it last processed, storing that version as a checkpoint. Use MERGE on the consumer side so reprocessing is safe. Publish a stable schema by selecting specific columns into a view, and document the `_change_type` handling so updates are not double counted.

## 150: When should you not use Delta Lake?

Delta adds overhead, so it is a poor fit for small datasets that a single database handles well. It is also a weak fit for workloads that need low-latency point lookups and high-frequency single-row writes, where an OLTP database is better. Delta does not provide multi-table transactions in the same way a relational database does. If you need those, use a database alongside the lake.
