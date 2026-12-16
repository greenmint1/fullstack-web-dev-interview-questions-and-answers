# Databricks Data Pipelines (Lakeflow) Interview Questions and Answers

_Last updated: December 16, 2026_

This file has 150 interview questions and answers on building data pipelines on Databricks: 50 easy, 50 moderate and 50 advanced. The answers target the current Lakeflow stack as of late 2026: Lakeflow Connect, Lakeflow Declarative Pipelines (formerly Delta Live Tables), Lakeflow Jobs (formerly Workflows) and Structured Streaming with Auto Loader. Code is mostly SQL and PySpark, with Node.js where an application talks to Databricks.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Databricks?](#1-what-is-databricks)
- [2: What is the medallion architecture?](#2-what-is-the-medallion-architecture)
- [3: What do the bronze, silver and gold layers contain?](#3-what-do-the-bronze-silver-and-gold-layers-contain)
- [4: What is Lakeflow and what are its three components?](#4-what-is-lakeflow-and-what-are-its-three-components)
- [5: What is Lakeflow Connect?](#5-what-is-lakeflow-connect)
- [6: What is Lakeflow Declarative Pipelines and what was it called before?](#6-what-is-lakeflow-declarative-pipelines-and-what-was-it-called-before)
- [7: What is Lakeflow Jobs and what was it called before?](#7-what-is-lakeflow-jobs-and-what-was-it-called-before)
- [8: What is Structured Streaming?](#8-what-is-structured-streaming)
- [9: What is a micro-batch in Structured Streaming?](#9-what-is-a-micro-batch-in-structured-streaming)
- [10: What is a checkpoint in Structured Streaming?](#10-what-is-a-checkpoint-in-structured-streaming)
- [11: What is Auto Loader?](#11-what-is-auto-loader)
- [12: What does the cloudFiles format option do in Auto Loader?](#12-what-does-the-cloudfiles-format-option-do-in-auto-loader)
- [13: What is the schema location in Auto Loader?](#13-what-is-the-schema-location-in-auto-loader)
- [14: What is COPY INTO and when do you use it?](#14-what-is-copy-into-and-when-do-you-use-it)
- [15: What is a streaming table?](#15-what-is-a-streaming-table)
- [16: What is a materialized view in Lakeflow Declarative Pipelines?](#16-what-is-a-materialized-view-in-lakeflow-declarative-pipelines)
- [17: How does a streaming table differ from a materialized view?](#17-how-does-a-streaming-table-differ-from-a-materialized-view)
- [18: What is a trigger in Structured Streaming?](#18-what-is-a-trigger-in-structured-streaming)
- [19: What does the availableNow trigger do?](#19-what-does-the-availablenow-trigger-do)
- [20: What is a task in a Lakeflow Job?](#20-what-is-a-task-in-a-lakeflow-job)
- [21: How do task dependencies work in a Lakeflow Job?](#21-how-do-task-dependencies-work-in-a-lakeflow-job)
- [22: How do you pass a parameter to a Lakeflow Job?](#22-how-do-you-pass-a-parameter-to-a-lakeflow-job)
- [23: What is the difference between a job run and a task run?](#23-what-is-the-difference-between-a-job-run-and-a-task-run)
- [24: What is a scheduled trigger in Lakeflow Jobs?](#24-what-is-a-scheduled-trigger-in-lakeflow-jobs)
- [25: What is an expectation in Lakeflow Declarative Pipelines?](#25-what-is-an-expectation-in-lakeflow-declarative-pipelines)
- [26: What does the expect or drop rule do?](#26-what-does-the-expect-or-drop-rule-do)
- [27: What does the expect or fail rule do?](#27-what-does-the-expect-or-fail-rule-do)
- [28: What is a pipeline update?](#28-what-is-a-pipeline-update)
- [29: What is the difference between development mode and production mode in a pipeline?](#29-what-is-the-difference-between-development-mode-and-production-mode-in-a-pipeline)
- [30: What are readStream and writeStream?](#30-what-are-readstream-and-writestream)
- [31: What is the difference between a batch read and a streaming read?](#31-what-is-the-difference-between-a-batch-read-and-a-streaming-read)
- [32: What is a landing zone in a data lake?](#32-what-is-a-landing-zone-in-a-data-lake)
- [33: What is change data capture (CDC)?](#33-what-is-change-data-capture-cdc)
- [34: What is the difference between a full load and an incremental load?](#34-what-is-the-difference-between-a-full-load-and-an-incremental-load)
- [35: What is idempotency in a data pipeline?](#35-what-is-idempotency-in-a-data-pipeline)
- [36: What is a backfill?](#36-what-is-a-backfill)
- [37: What is an append-only ingestion?](#37-what-is-an-append-only-ingestion)
- [38: What does schema inference do?](#38-what-does-schema-inference-do)
- [39: What is schema evolution?](#39-what-is-schema-evolution)
- [40: What is a rescued data column?](#40-what-is-a-rescued-data-column)
- [41: What is the difference between a task and a job?](#41-what-is-the-difference-between-a-task-and-a-job)
- [42: What is a retry in Lakeflow Jobs?](#42-what-is-a-retry-in-lakeflow-jobs)
- [43: What is serverless compute for Lakeflow pipelines and jobs?](#43-what-is-serverless-compute-for-lakeflow-pipelines-and-jobs)
- [44: How do you monitor job runs in the Lakeflow Jobs UI?](#44-how-do-you-monitor-job-runs-in-the-lakeflow-jobs-ui)
- [45: What is the event log of a Lakeflow Declarative Pipeline?](#45-what-is-the-event-log-of-a-lakeflow-declarative-pipeline)
- [46: What is an ingestion gateway in Lakeflow Connect?](#46-what-is-an-ingestion-gateway-in-lakeflow-connect)
- [47: What is a slowly changing dimension of type 1?](#47-what-is-a-slowly-changing-dimension-of-type-1)
- [48: What is a slowly changing dimension of type 2?](#48-what-is-a-slowly-changing-dimension-of-type-2)
- [49: What does the SEQUENCE BY clause do in AUTO CDC?](#49-what-does-the-sequence-by-clause-do-in-auto-cdc)
- [50: How does a Structured Streaming query differ from a Lakeflow Declarative Pipeline?](#50-how-does-a-structured-streaming-query-differ-from-a-lakeflow-declarative-pipeline)

### Moderate Questions (51-100)

- [51: How do you define a bronze streaming table that ingests files with Auto Loader in SQL?](#51-how-do-you-define-a-bronze-streaming-table-that-ingests-files-with-auto-loader-in-sql)
- [52: How do you write the same Auto Loader ingestion in Python with pyspark.pipelines?](#52-how-do-you-write-the-same-auto-loader-ingestion-in-python-with-pysparkpipelines)
- [53: How does a downstream table read incrementally from a streaming table?](#53-how-does-a-downstream-table-read-incrementally-from-a-streaming-table)
- [54: How do you build a silver table that removes duplicate bronze records?](#54-how-do-you-build-a-silver-table-that-removes-duplicate-bronze-records)
- [55: How do you build a gold aggregate with a materialized view?](#55-how-do-you-build-a-gold-aggregate-with-a-materialized-view)
- [56: How do you load several sources into one streaming table with multiple flows?](#56-how-do-you-load-several-sources-into-one-streaming-table-with-multiple-flows)
- [57: How do you route failed rows to a quarantine table?](#57-how-do-you-route-failed-rows-to-a-quarantine-table)
- [58: How do you apply inserts, updates and deletes from a CDC feed with AUTO CDC INTO?](#58-how-do-you-apply-inserts-updates-and-deletes-from-a-cdc-feed-with-auto-cdc-into)
- [59: What does the KEYS clause define in AUTO CDC?](#59-what-does-the-keys-clause-define-in-auto-cdc)
- [60: How do you apply deletes from a CDC feed?](#60-how-do-you-apply-deletes-from-a-cdc-feed)
- [61: How do you keep history with SCD type 2 in AUTO CDC?](#61-how-do-you-keep-history-with-scd-type-2-in-auto-cdc)
- [62: How do you handle out-of-order CDC events?](#62-how-do-you-handle-out-of-order-cdc-events)
- [63: How do you process a periodic full snapshot source with create_auto_cdc_from_snapshot_flow?](#63-how-do-you-process-a-periodic-full-snapshot-source-with-create_auto_cdc_from_snapshot_flow)
- [64: What does cloudFiles.schemaEvolutionMode control and which values exist?](#64-what-does-cloudfilesschemaevolutionmode-control-and-which-values-exist)
- [65: How do you choose between directory listing and file notification in Auto Loader?](#65-how-do-you-choose-between-directory-listing-and-file-notification-in-auto-loader)
- [66: When should you use cloudFiles.useManagedFileEvents?](#66-when-should-you-use-cloudfilesusemanagedfileevents)
- [67: How do you ingest JSON with schema hints?](#67-how-do-you-ingest-json-with-schema-hints)
- [68: How does cloudFiles.maxFilesPerTrigger control batch size?](#68-how-does-cloudfilesmaxfilespertrigger-control-batch-size)
- [69: How does COPY INTO avoid loading the same file twice?](#69-how-does-copy-into-avoid-loading-the-same-file-twice)
- [70: How do you use FORMAT_OPTIONS and COPY_OPTIONS with COPY INTO?](#70-how-do-you-use-format_options-and-copy_options-with-copy-into)
- [71: When would you pick COPY INTO over Auto Loader?](#71-when-would-you-pick-copy-into-over-auto-loader)
- [72: How does a managed database connector in Lakeflow Connect capture changes?](#72-how-does-a-managed-database-connector-in-lakeflow-connect-capture-changes)
- [73: What does the ingestion gateway do and what does it cost when idle?](#73-what-does-the-ingestion-gateway-do-and-what-does-it-cost-when-idle)
- [74: How do SaaS connectors differ from database connectors in Lakeflow Connect?](#74-how-do-saas-connectors-differ-from-database-connectors-in-lakeflow-connect)
- [75: How does availableNow differ from processingTime?](#75-how-does-availablenow-differ-from-processingtime)
- [76: Why is Trigger.Once deprecated and what replaces it?](#76-why-is-triggeronce-deprecated-and-what-replaces-it)
- [77: What is foreachBatch and why would you use it?](#77-what-is-foreachbatch-and-why-would-you-use-it)
- [78: How do you make a foreachBatch sink idempotent?](#78-how-do-you-make-a-foreachbatch-sink-idempotent)
- [79: What is a watermark and how does withWatermark bound state?](#79-what-is-a-watermark-and-how-does-withwatermark-bound-state)
- [80: How are late events handled with a watermark?](#80-how-are-late-events-handled-with-a-watermark)
- [81: What is a stateful operation in Structured Streaming?](#81-what-is-a-stateful-operation-in-structured-streaming)
- [82: How do tumbling and sliding windows differ in a streaming aggregation?](#82-how-do-tumbling-and-sliding-windows-differ-in-a-streaming-aggregation)
- [83: How do you configure retries on a Lakeflow Job task?](#83-how-do-you-configure-retries-on-a-lakeflow-job-task)
- [84: How do you pass values between tasks with task values?](#84-how-do-you-pass-values-between-tasks-with-task-values)
- [85: How do dynamic value references work in Lakeflow Jobs?](#85-how-do-dynamic-value-references-work-in-lakeflow-jobs)
- [86: How do you use run-if conditions to run a cleanup task after a failure?](#86-how-do-you-use-run-if-conditions-to-run-a-cleanup-task-after-a-failure)
- [87: How does a for each task work in Lakeflow Jobs?](#87-how-does-a-for-each-task-work-in-lakeflow-jobs)
- [88: What trigger types can start a Lakeflow Job?](#88-what-trigger-types-can-start-a-lakeflow-job)
- [89: How does a file arrival trigger work?](#89-how-does-a-file-arrival-trigger-work)
- [90: How does a table update trigger work?](#90-how-does-a-table-update-trigger-work)
- [91: How do you run a Lakeflow Declarative Pipeline as a task in a job?](#91-how-do-you-run-a-lakeflow-declarative-pipeline-as-a-task-in-a-job)
- [92: How do you repair a failed job run?](#92-how-do-you-repair-a-failed-job-run)
- [93: How do you use an expectation in warn mode and monitor its violations?](#93-how-do-you-use-an-expectation-in-warn-mode-and-monitor-its-violations)
- [94: How do you read data quality metrics from the pipeline event log?](#94-how-do-you-read-data-quality-metrics-from-the-pipeline-event-log)
- [95: How do you backfill a gold table after a logic change?](#95-how-do-you-backfill-a-gold-table-after-a-logic-change)
- [96: How do you handle a new column in a bronze source without stopping the pipeline?](#96-how-do-you-handle-a-new-column-in-a-bronze-source-without-stopping-the-pipeline)
- [97: When do you run a full refresh on a pipeline and what are the risks?](#97-when-do-you-run-a-full-refresh-on-a-pipeline-and-what-are-the-risks)
- [98: How do you parameterize a pipeline across dev and prod?](#98-how-do-you-parameterize-a-pipeline-across-dev-and-prod)
- [99: How do you get alerted when a job run fails?](#99-how-do-you-get-alerted-when-a-job-run-fails)
- [100: How does a streaming update differ between development and production?](#100-how-does-a-streaming-update-differ-between-development-and-production)

### Advanced Questions (101-150)

- [101: How does exactly-once processing work in Structured Streaming with checkpoints and idempotent sinks?](#101-how-does-exactly-once-processing-work-in-structured-streaming-with-checkpoints-and-idempotent-sinks)
- [102: What happens to state when a stream restarts from a checkpoint?](#102-what-happens-to-state-when-a-stream-restarts-from-a-checkpoint)
- [103: What breaks when you change the query logic or the checkpoint location of a running stream?](#103-what-breaks-when-you-change-the-query-logic-or-the-checkpoint-location-of-a-running-stream)
- [104: How do you evolve the schema of a stateful streaming query safely?](#104-how-do-you-evolve-the-schema-of-a-stateful-streaming-query-safely)
- [105: How does Structured Streaming handle late data, and what does keeping state for late data cost?](#105-how-does-structured-streaming-handle-late-data-and-what-does-keeping-state-for-late-data-cost)
- [106: How would you design an exactly-once pipeline from Kafka into a Delta table?](#106-how-would-you-design-an-exactly-once-pipeline-from-kafka-into-a-delta-table)
- [107: How does Auto Loader track which files it has already processed?](#107-how-does-auto-loader-track-which-files-it-has-already-processed)
- [108: How do you handle a landing zone with millions of small files?](#108-how-do-you-handle-a-landing-zone-with-millions-of-small-files)
- [109: How do you move a large bucket from directory listing to managed file events?](#109-how-do-you-move-a-large-bucket-from-directory-listing-to-managed-file-events)
- [110: How do you design a CDC pipeline that handles duplicate and out-of-order events?](#110-how-do-you-design-a-cdc-pipeline-that-handles-duplicate-and-out-of-order-events)
- [111: How do you handle a source that deletes rows without delete markers?](#111-how-do-you-handle-a-source-that-deletes-rows-without-delete-markers)
- [112: How do tombstones and garbage collection work for SCD type 2 in AUTO CDC?](#112-how-do-tombstones-and-garbage-collection-work-for-scd-type-2-in-auto-cdc)
- [113: How do you handle a schema change in a CDC source table while the pipeline runs?](#113-how-do-you-handle-a-schema-change-in-a-cdc-source-table-while-the-pipeline-runs)
- [114: How do you run a backfill without disrupting the live pipeline?](#114-how-do-you-run-a-backfill-without-disrupting-the-live-pipeline)
- [115: How do you choose between a full refresh and a selective refresh to reprocess history?](#115-how-do-you-choose-between-a-full-refresh-and-a-selective-refresh-to-reprocess-history)
- [116: How would you design data quality across bronze, silver and gold with quarantine, metrics and alerts?](#116-how-would-you-design-data-quality-across-bronze-silver-and-gold-with-quarantine-metrics-and-alerts)
- [117: How do expectations behave for streaming tables and materialized views during an update?](#117-how-do-expectations-behave-for-streaming-tables-and-materialized-views-during-an-update)
- [118: How do you choose between a streaming table and a materialized view for a gold layer?](#118-how-do-you-choose-between-a-streaming-table-and-a-materialized-view-for-a-gold-layer)
- [119: How does incremental refresh of a materialized view work, and when does it fall back to a full recompute?](#119-how-does-incremental-refresh-of-a-materialized-view-work-and-when-does-it-fall-back-to-a-full-recompute)
- [120: How do you split a multi-hop pipeline into failure domains to limit blast radius?](#120-how-do-you-split-a-multi-hop-pipeline-into-failure-domains-to-limit-blast-radius)
- [121: How do you handle a poison record that repeatedly fails a streaming pipeline?](#121-how-do-you-handle-a-poison-record-that-repeatedly-fails-a-streaming-pipeline)
- [122: How do you use the pipeline event log to diagnose a slow update?](#122-how-do-you-use-the-pipeline-event-log-to-diagnose-a-slow-update)
- [123: How do you tune trigger intervals and batch sizes for cost versus latency?](#123-how-do-you-tune-trigger-intervals-and-batch-sizes-for-cost-versus-latency)
- [124: How do you choose between scheduled triggered runs and continuous or real-time modes?](#124-how-do-you-choose-between-scheduled-triggered-runs-and-continuous-or-real-time-modes)
- [125: How do you design a job DAG for dependent ingestion and transformation that supports partial reruns?](#125-how-do-you-design-a-job-dag-for-dependent-ingestion-and-transformation-that-supports-partial-reruns)
- [126: How do you make a job retry safe when a task is not idempotent?](#126-how-do-you-make-a-job-retry-safe-when-a-task-is-not-idempotent)
- [127: How do you escalate failure notifications for a critical pipeline?](#127-how-do-you-escalate-failure-notifications-for-a-critical-pipeline)
- [128: How do you plan disaster recovery for streaming checkpoints and pipeline state?](#128-how-do-you-plan-disaster-recovery-for-streaming-checkpoints-and-pipeline-state)
- [129: How do you handle credentials and access to external storage for ingestion, without exposing keys?](#129-how-do-you-handle-credentials-and-access-to-external-storage-for-ingestion-without-exposing-keys)
- [130: How do you test pipeline transformations before deploying them?](#130-how-do-you-test-pipeline-transformations-before-deploying-them)
- [131: How do you handle late-arriving events that change a daily gold table for an earlier date?](#131-how-do-you-handle-late-arriving-events-that-change-a-daily-gold-table-for-an-earlier-date)
- [132: How do you build a type 2 dimension and join facts to the correct version?](#132-how-do-you-build-a-type-2-dimension-and-join-facts-to-the-correct-version)
- [133: How do you deduplicate a stream when the key space is unbounded?](#133-how-do-you-deduplicate-a-stream-when-the-key-space-is-unbounded)
- [134: How do you bound state in a stream-stream join?](#134-how-do-you-bound-state-in-a-stream-stream-join)
- [135: What are the trade-offs between stream-stream joins and stream-static joins?](#135-what-are-the-trade-offs-between-stream-stream-joins-and-stream-static-joins)
- [136: How do you design a streaming pipeline that meets a sub-minute latency target?](#136-how-do-you-design-a-streaming-pipeline-that-meets-a-sub-minute-latency-target)
- [137: How do you observe lag and throughput for a streaming query?](#137-how-do-you-observe-lag-and-throughput-for-a-streaming-query)
- [138: How do you handle schema drift from SaaS sources ingested with Lakeflow Connect?](#138-how-do-you-handle-schema-drift-from-saas-sources-ingested-with-lakeflow-connect)
- [139: How would you migrate a legacy Spark job that uses foreachBatch and manual checkpoints to a Lakeflow Declarative Pipeline?](#139-how-would-you-migrate-a-legacy-spark-job-that-uses-foreachbatch-and-manual-checkpoints-to-a-lakeflow-declarative-pipeline)
- [140: How do you handle a CDC source that emits an update before its insert?](#140-how-do-you-handle-a-cdc-source-that-emits-an-update-before-its-insert)
- [141: How do you route failed records to a dead-letter table in a batch pipeline?](#141-how-do-you-route-failed-records-to-a-dead-letter-table-in-a-batch-pipeline)
- [142: How do you version and roll back a pipeline change?](#142-how-do-you-version-and-roll-back-a-pipeline-change)
- [143: Why are overlapping job runs dangerous, and how do you prevent them?](#143-why-are-overlapping-job-runs-dangerous-and-how-do-you-prevent-them)
- [144: How do you prevent two runs from writing the same target table at once?](#144-how-do-you-prevent-two-runs-from-writing-the-same-target-table-at-once)
- [145: How do you design an idempotent upsert for a batch silver layer?](#145-how-do-you-design-an-idempotent-upsert-for-a-batch-silver-layer)
- [146: How do you handle a CDC delete that arrives after a re-insert of the same key?](#146-how-do-you-handle-a-cdc-delete-that-arrives-after-a-re-insert-of-the-same-key)
- [147: How do you choose clustering keys for a gold table with a known query pattern?](#147-how-do-you-choose-clustering-keys-for-a-gold-table-with-a-known-query-pattern)
- [148: How do you compare the cost of an always-on ingestion gateway with triggered jobs?](#148-how-do-you-compare-the-cost-of-an-always-on-ingestion-gateway-with-triggered-jobs)
- [149: A pipeline update fails halfway through. What do you check, in what order?](#149-a-pipeline-update-fails-halfway-through-what-do-you-check-in-what-order)
- [150: How would you design near real-time ingestion from a SaaS CRM with weekly schema changes and audit requirements?](#150-how-would-you-design-near-real-time-ingestion-from-a-saas-crm-with-weekly-schema-changes-and-audit-requirements)

---

# Easy Questions (1-50)

## 1: What is Databricks?

Databricks is a cloud data and AI platform built on Apache Spark and Delta Lake, and it runs on AWS, Azure and Google Cloud. It uses a lakehouse design, where data stays in open table formats on cloud object storage instead of being copied into a separate warehouse. Data engineers, analysts and data scientists work in the same workspace with notebooks, SQL, pipelines and jobs. The company was founded by the original creators of Apache Spark.

## 2: What is the medallion architecture?

The medallion architecture is a data design pattern that organizes tables into layers of increasing quality: bronze, silver and gold. Each pipeline step reads from one layer and writes to the next, cleaning, validating or aggregating the data along the way. Keeping the raw data in bronze makes it possible to reprocess history when logic changes, and consumers can rely on the curated gold tables. The pattern is a general design approach, and Databricks uses it heavily in its documentation and examples.

## 3: What do the bronze, silver and gold layers contain?

The bronze layer holds raw data as it arrived from the source, with little or no change, plus ingestion metadata such as load time or source file name. The silver layer holds validated and cleaned data, with types fixed, duplicates removed and records from several sources conformed to one structure. The gold layer holds business-ready tables, such as aggregated metrics, reporting tables and feature tables that dashboards and applications query directly.

```sql
-- silver: typed and filtered version of the bronze table
CREATE OR REFRESH STREAMING TABLE silver_orders
AS SELECT CAST(order_id AS BIGINT) AS order_id,
          CAST(amount AS DECIMAL(10, 2)) AS amount,
          to_timestamp(order_ts) AS order_ts
FROM STREAM(bronze_orders)
WHERE order_id IS NOT NULL;
```

## 4: What is Lakeflow and what are its three components?

Lakeflow is the Databricks solution for building data pipelines end to end, covering ingestion, transformation and orchestration. Its three components are Lakeflow Connect, which ingests data from databases and SaaS applications, Lakeflow Declarative Pipelines, which defines and runs transformation pipelines, and Lakeflow Jobs, which schedules and orchestrates tasks. Together they let a team move data from source systems to curated tables inside one platform.

## 5: What is Lakeflow Connect?

Lakeflow Connect is a set of managed connectors that copy data from source systems into tables in Databricks, so you do not write the extraction code yourself. Database connectors, for SQL Server, PostgreSQL, MySQL and Oracle, read changes using change data capture through an ingestion gateway that runs continuously, so it incurs cost even when idle. SaaS connectors, for applications such as Salesforce, Workday, ServiceNow and HubSpot, read data incrementally and run as a task in a Lakeflow Job.

## 6: What is Lakeflow Declarative Pipelines and what was it called before?

Lakeflow Declarative Pipelines is a framework where you declare the tables and views you want, written in SQL or Python, and Databricks works out the dependencies, runs the updates and handles retries. It was previously called Delta Live Tables, and the Python module was named dlt. The open source version is Spark Declarative Pipelines, which uses the pyspark.pipelines module.

```python
from pyspark import pipelines as dp

@dp.table
def silver_orders():
    return spark.readStream.table("bronze_orders").where("order_id IS NOT NULL")
```

## 7: What is Lakeflow Jobs and what was it called before?

Lakeflow Jobs is the orchestration service in Databricks for running tasks on a schedule, on an event, or on demand. A job can run notebooks, SQL, Python scripts, pipelines and dbt projects, and it can order them with dependencies and control flow. It was previously called Databricks Workflows.

## 8: What is Structured Streaming?

Structured Streaming is the stream processing API in Apache Spark, built on the same DataFrame and SQL engine as batch processing. It treats a stream as an unbounded table that grows as new data arrives, so you write the query once and Spark applies it to new rows incrementally. With replayable sources, checkpoints and sinks such as Delta tables, it gives end-to-end exactly-once results.

```python
df = spark.readStream.table("bronze_orders")
query = (df.writeStream
    .option("checkpointLocation", "/Volumes/main/chk/silver_orders")
    .toTable("silver_orders"))
```

## 9: What is a micro-batch in Structured Streaming?

A micro-batch is the default execution model in Structured Streaming. Spark reads the new data that arrived since the last completed batch, runs the query on that small set of rows, writes the results, and then records its progress before starting the next batch. Because each batch is short, latency is typically in seconds. Batches start as soon as the previous one finishes, unless a trigger sets a fixed interval.

## 10: What is a checkpoint in Structured Streaming?

A checkpoint is a directory where a streaming query saves its progress, including the source offsets it has processed, the state of stateful operations and a commit log. When the query restarts, it resumes from the checkpoint, which prevents reprocessing already committed data. Each query needs its own checkpoint location, and some changes to the query logic require a new checkpoint.

```python
(df.writeStream
    .option("checkpointLocation", "/Volumes/main/chk/orders")
    .toTable("bronze_orders"))
```

## 11: What is Auto Loader?

Auto Loader is a Databricks feature for incrementally ingesting new files from cloud object storage, such as S3, ADLS or Google Cloud Storage, into tables. You use it through the cloudFiles source in Structured Streaming, and it keeps track of which files it has already processed. It can also infer the schema and handle schema changes over time, which makes it a good fit for large or growing file landing zones.

```python
df = (spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "json")
    .option("cloudFiles.schemaLocation", "/Volumes/main/raw/_schemas/orders")
    .load("/Volumes/main/raw/orders"))
```

## 12: What does the cloudFiles format option do in Auto Loader?

The cloudFiles.format option tells Auto Loader the file format of the source data, such as json, csv, parquet or avro. The Spark format is always cloudFiles, and this option names the underlying file type that Auto Loader reads. It is required, and all files in the monitored directory are expected to share that format.

## 13: What is the schema location in Auto Loader?

The schema location, set with cloudFiles.schemaLocation, is a path where Auto Loader stores the inferred schema and its change history. It is required when Auto Loader infers the schema, and it lets the stream reuse the same schema after a restart and detect new columns. Each source should have its own schema location. The cloudFiles.schemaEvolutionMode option controls what happens when new columns appear, with values such as addNewColumns, none, rescue and failOnNewColumns.

## 14: What is COPY INTO and when do you use it?

COPY INTO is a SQL command that loads files from a storage location into an existing Delta table. It records which files it has loaded, so running it again does not load the same files twice. Use it for simpler batch loads, for SQL-only workflows, or for smaller sets of files. For large volumes of files, continuous ingestion, or automatic schema evolution, Auto Loader is usually the better choice.

```sql
CREATE TABLE IF NOT EXISTS main.bronze.orders;

COPY INTO main.bronze.orders
FROM '/Volumes/main/raw/orders'
FILEFORMAT = JSON
COPY_OPTIONS ('mergeSchema' = 'true');
```

## 15: What is a streaming table?

A streaming table is a Delta table that is updated incrementally by a streaming query, so each run processes only the rows that arrived since the previous run. In Lakeflow Declarative Pipelines you create one with CREATE OR REFRESH STREAMING TABLE, or with a streaming read in a Python @dp.table function. Streaming tables suit ingestion and bronze or silver transformations on append-only sources.

## 16: What is a materialized view in Lakeflow Declarative Pipelines?

A materialized view is a Delta table that stores the result of a query, and the pipeline keeps it up to date when its sources change. Databricks decides how to refresh it, and it can recompute the result incrementally when that is possible. Materialized views suit aggregations, joins and business-ready tables, which are typically the gold layer.

```sql
CREATE OR REFRESH MATERIALIZED VIEW gold_daily_sales
AS SELECT order_date, SUM(amount) AS total_sales
FROM silver_orders
GROUP BY order_date;
```

## 17: How does a streaming table differ from a materialized view?

A streaming table processes its input as a stream, reading only new rows since the last update, and it is designed for append-only sources. A materialized view is defined by a query over its sources, and the pipeline keeps the stored result matching that query, which can include aggregations and joins and can handle changes in the sources. In SQL, a streaming table reads its source with FROM STREAM(...), while a materialized view reads its source with a normal query.

```sql
CREATE OR REFRESH STREAMING TABLE silver_orders
AS SELECT * FROM STREAM(bronze_orders);

CREATE OR REFRESH MATERIALIZED VIEW gold_sales_by_region
AS SELECT region, SUM(amount) AS total
FROM silver_orders
GROUP BY region;
```

## 18: What is a trigger in Structured Streaming?

A trigger controls when Structured Streaming starts each micro-batch. With no trigger set, a new batch starts as soon as the previous one finishes. A processingTime trigger runs batches at a fixed interval, and an availableNow trigger processes all the data that is available and then stops.

```python
query = (df.writeStream
    .trigger(processingTime="1 minute")
    .option("checkpointLocation", "/Volumes/main/chk/orders")
    .toTable("bronze_orders"))
```

## 19: What does the availableNow trigger do?

The availableNow trigger processes all the data that is available when the run starts, in one or more batches, and then stops the query. It keeps the incremental progress tracking of a stream, so each run picks up only new data, which makes it a good fit for scheduled batch-style jobs. It replaces Trigger.Once, which is deprecated.

```python
(spark.readStream.table("bronze_orders")
    .writeStream
    .trigger(availableNow=True)
    .option("checkpointLocation", "/Volumes/main/chk/silver_orders")
    .toTable("silver_orders")
    .awaitTermination())
```

## 20: What is a task in a Lakeflow Job?

A task is a single unit of work inside a Lakeflow Job. Task types include notebook, SQL, Python script, pipeline, dbt, and control-flow tasks such as for each and if/else. Each task has its own settings for parameters, retries, timeouts and compute.

## 21: How do task dependencies work in a Lakeflow Job?

Tasks in a job form a directed acyclic graph, and you define the edges by making one task depend on another in the UI or in the job configuration. By default, a task runs only after all of its upstream tasks succeed. The run-if condition changes that rule, with options such as All succeeded (the default), At least one succeeded, None failed, All done, At least one failed and All failed. This lets you, for example, run a cleanup or alert task even when an upstream task fails.

## 22: How do you pass a parameter to a Lakeflow Job?

You can pass a value to a job through job parameters, which are key-value pairs defined on the job and available to its tasks through dynamic value references such as {{job.parameters.env}}. You can also pass a value from one task to a later task using task values. In a notebook, the upstream task calls dbutils.jobs.taskValues.set, and the downstream task calls dbutils.jobs.taskValues.get.

```python
# upstream notebook task
dbutils.jobs.taskValues.set(key="row_count", value=1520)

# downstream task
count = dbutils.jobs.taskValues.get(taskKey="ingest", key="row_count", default=0)
```

## 23: What is the difference between a job run and a task run?

A job run is one execution of the whole job, identified by its own run ID, and it has an overall status. A task run is the execution of one task inside that job run, with its own run ID, start and end times, logs, output and status. A job run therefore contains one task run for each task it executes, and if you repair a failed run, only the failed tasks and their dependents run again.

## 24: What is a scheduled trigger in Lakeflow Jobs?

A scheduled trigger starts a job automatically at times you define, either with a cron expression in Quartz syntax, which can include a time zone, or with a simple interval. For example, the Quartz expression 0 0 6 * * ? runs the job every day at 06:00. Other trigger types include file arrival, table update and continuous runs.

## 25: What is an expectation in Lakeflow Declarative Pipelines?

An expectation is a named data quality rule, written as a boolean SQL expression, that Lakeflow Declarative Pipelines checks against every row of a table or flow. Without an action clause, a violated row is kept and the violation is recorded in the pipeline metrics. ON VIOLATION DROP ROW removes the failing rows, and ON VIOLATION FAIL UPDATE stops the update when a row violates the rule.

```sql
CREATE OR REFRESH STREAMING TABLE silver_orders (
  CONSTRAINT positive_amount EXPECT (amount > 0) ON VIOLATION DROP ROW,
  CONSTRAINT has_customer EXPECT (customer_id IS NOT NULL) ON VIOLATION FAIL UPDATE
)
AS SELECT * FROM STREAM(bronze_orders);
```

## 26: What does the expect or drop rule do?

An expectation is a data quality rule attached to a table in a Lakeflow Declarative Pipeline. With ON VIOLATION DROP ROW, the pipeline discards any row that fails the condition, and the rest of the update continues. Dropped rows are counted as metrics in the pipeline event log, so you can see how much data was removed. Without an ON VIOLATION clause, the rule only records violations and keeps the rows.

```sql
CREATE OR REFRESH STREAMING TABLE orders_clean (
  CONSTRAINT valid_order_id EXPECT (order_id IS NOT NULL) ON VIOLATION DROP ROW,
  CONSTRAINT positive_amount EXPECT (amount > 0) ON VIOLATION DROP ROW
)
AS SELECT order_id, amount FROM STREAM(orders_raw);
```

## 27: What does the expect or fail rule do?

An expect or fail rule is a data quality check that stops the pipeline update when a row violates the condition. The clause is ON VIOLATION FAIL UPDATE, and it is useful when bad data must never reach downstream tables. When the check fails, the update is marked as failed, so the problem shows up immediately in the run status and the event log. Use it for hard requirements, and use drop or warn rules for data you can tolerate losing.

```sql
CREATE OR REFRESH STREAMING TABLE payments_clean (
  CONSTRAINT payment_has_customer EXPECT (customer_id IS NOT NULL) ON VIOLATION FAIL UPDATE
)
AS SELECT payment_id, customer_id, amount FROM STREAM(payments_raw);
```

## 28: What is a pipeline update?

A pipeline update is a single execution of a Lakeflow Declarative Pipeline that computes the results of its tables and flows. An update can be started manually, by a schedule, or by a Lakeflow Jobs task that runs the pipeline. Each update processes new data for streaming tables and recomputes materialized views, and a full refresh option recomputes streaming tables from the beginning of their sources. The status of each update, along with its events and metrics, is recorded in the event log.

## 29: What is the difference between development mode and production mode in a pipeline?

Development mode is meant for building and debugging a pipeline. It reuses compute between updates so that iterations start faster, and it does not automatically retry failed updates, so errors surface sooner. Production mode is meant for scheduled, reliable runs, where the pipeline recovers from transient failures with retries and restarts compute when needed. You switch between the two in the pipeline settings, and most teams develop in development mode and deploy in production mode.

## 30: What are readStream and writeStream?

In Spark Structured Streaming, spark.readStream creates a streaming source that reads only new data as it arrives, and DataFrame.writeStream creates a streaming sink that writes the results. The checkpoint location stores the progress of the query, so a restart resumes where it stopped without reprocessing or skipping data. Calling toTable or start on the writer begins the query, which then runs until it is stopped or, with a trigger, until its work is done.

```python
stream_df = spark.readStream.table("bronze_orders")

query = (stream_df.writeStream
    .option("checkpointLocation", "/checkpoints/silver_orders")
    .toTable("silver_orders"))
```

## 31: What is the difference between a batch read and a streaming read?

A batch read takes a fixed snapshot of the data at the moment it runs, and the job finishes when that snapshot is processed. A streaming read keeps track of what it has already processed and picks up only new data on each run or as data arrives. Batch reads are simpler and suit data that changes rarely, while streaming reads suit continuous ingestion and low latency needs. Both are available in PySpark through spark.read for batch and spark.readStream for streaming.

```python
batch_df = spark.read.table("bronze_orders")
stream_df = spark.readStream.table("bronze_orders")
```

## 32: What is a landing zone in a data lake?

A landing zone is the storage location where source data arrives in its raw form before any processing. It is usually a folder or path in cloud object storage, and each source system writes its files there, such as JSON, CSV, or Parquet exports. Pipelines read from the landing zone, typically into a bronze layer, so the original files are kept for reprocessing and auditing. Keeping raw data in a landing zone decouples the producers of data from the consumers.

## 33: What is change data capture (CDC)?

Change data capture is a technique for identifying and capturing the rows that were inserted, updated, or deleted in a source system since the last capture. CDC can read the source database transaction log, use triggers, or compare timestamp columns, depending on the system. Instead of copying an entire table every time, a pipeline applies only the captured changes to its target. Lakeflow Connect managed database connectors use CDC to replicate changes from sources such as SQL Server, PostgreSQL, and MySQL.

## 34: What is the difference between a full load and an incremental load?

A full load reads and writes the entire source dataset on every run, which is simple and always consistent but costly for large tables. An incremental load reads only the rows that are new or changed since the previous run, usually tracked with a watermark such as a timestamp or an ID, or with CDC. Incremental loads are faster and cheaper, but they need reliable change tracking and extra care when rows are deleted. Many pipelines start with a full load for the initial copy and then switch to incremental loads.

## 35: What is idempotency in a data pipeline?

A pipeline is idempotent when running it again with the same input produces the same result as running it once, without duplicate rows. This matters because retries and reruns happen after failures, and a non-idempotent job would double count data. Common techniques are writing with a MERGE on a business key, overwriting a whole partition instead of appending to it, and using checkpoints so that a streaming query does not reprocess data it already handled. Lakeflow Declarative Pipelines and Auto Loader handle much of this for you when you use their standard patterns.

## 36: What is a backfill?

A backfill is the reprocessing of historical data for a past period, so that a table reflects logic or data that was missing or wrong before. Teams run backfills after fixing a bug in transformation logic, adding a new column that must be populated for old records, or onboarding a new source with existing history. A backfill must be planned carefully, because it can overwrite current results and compete with regular runs for compute. In a pipeline, a full refresh or a targeted rerun of a date range is a common way to perform one.

## 37: What is an append-only ingestion?

An append-only ingestion adds new rows to a target table and never updates or deletes existing rows. It fits event data and logs, where each record is an immutable fact, such as a click or a sensor reading. In a Lakeflow Declarative Pipeline, you can write several sources into one target table with append flows, so each source appends its new rows. If the source can change or delete records, an append-only design is not enough, and a CDC flow should be used instead.

```python
from pyspark import pipelines as dp

dp.create_streaming_table("events_silver")

@dp.append_flow(target="events_silver")
def events_from_web():
    return spark.readStream.table("bronze_web_events")
```

## 38: What does schema inference do?

Schema inference lets Auto Loader detect the columns and data types of the files it reads, without you writing the schema by hand. It samples the incoming files, stores the inferred schema in the location set by cloudFiles.schemaLocation, and reuses it on later runs. By default, JSON and CSV columns are inferred as strings unless cloudFiles.inferColumnTypes is set to true. Schema hints let you fix the type of specific columns while inference handles the rest.

```python
orders = (spark.readStream.format("cloudFiles")
    .option("cloudFiles.format", "json")
    .option("cloudFiles.schemaLocation", "/checkpoints/orders_schema")
    .option("cloudFiles.inferColumnTypes", "true")
    .option("cloudFiles.schemaHints", "order_id BIGINT, amount DECIMAL(10,2)")
    .load("/landing/orders"))
```

## 39: What is schema evolution?

Schema evolution is how a pipeline handles changes to the structure of incoming data over time, such as new columns or changed types. In Auto Loader, cloudFiles.schemaEvolutionMode controls the behavior, with the values addNewColumns, rescue, failOnNewColumns, and none. With addNewColumns, the stream fails when it sees a new column, saves the updated schema, and continues when restarted, while rescue keeps unexpected data in the rescued data column instead. Choosing the mode is a trade-off between automatic adaptation and strict control over the table schema.

## 40: What is a rescued data column?

The rescued data column is a column that Auto Loader adds to hold data it could not place into the expected schema. Values end up there when a file contains an unexpected column, a value whose type does not match, or a column whose name differs in case from the schema. The column is named _rescued_data by default, and it lets you keep the raw information without losing records. You can query it later to find the bad records and decide whether to fix the schema or the source.

## 41: What is the difference between a task and a job?

A job is a scheduled or triggered workflow in Lakeflow Jobs that groups one or more tasks and controls how they run. A task is a single unit of work inside a job, such as a notebook, a SQL query, a Python script, a pipeline update, or a dbt run. Tasks can depend on each other, so the job runs them in a defined order as a graph. Think of the job as the workflow and each task as one step in it.

## 42: What is a retry in Lakeflow Jobs?

A retry is an automatic rerun of a task that failed, configured in the task settings with a maximum number of retries and the wait time between attempts. Retries help with transient problems such as a temporary network issue or a briefly unavailable source. If the task still fails after its retries, the run fails, and you can use a repair run to rerun only the failed tasks and the tasks that depend on them. Run-if conditions can then decide whether downstream tasks run after a failure.

## 43: What is serverless compute for Lakeflow pipelines and jobs?

Serverless compute is a mode where Databricks manages the compute resources for pipelines and jobs, so you do not configure or size clusters yourself. It starts quickly, scales with the workload, and is billed for the resources used during runs. The goal is to reduce the time spent on infrastructure settings and avoid paying for idle clusters. Availability and features can change over time, so check the current documentation for your workspace.

## 44: How do you monitor job runs in the Lakeflow Jobs UI?

Open the job and use its Runs view to see each run with its status, start time, duration, and trigger. Selecting a run shows the task graph, so you can see which task succeeded, failed, or was skipped, and open a task to read its output and error logs. You can filter runs by status or time period to find recent failures. For ongoing monitoring, configure notifications for failures and success so that the team hears about problems without checking the UI.

## 45: What is the event log of a Lakeflow Declarative Pipeline?

The event log is a record of everything that happens in a pipeline, stored as a queryable table. It includes update status, flow progress, data quality expectation results with counts of passed and failed rows, errors, and the lineage between datasets. You use it to debug failed updates, track data quality over time, and confirm what each update processed. Where the event log is stored is set in the pipeline settings.

## 46: What is an ingestion gateway in Lakeflow Connect?

An ingestion gateway is the component of a managed database connector in Lakeflow Connect that extracts change data from the source database. It reads the source's change feed continuously and stages the changes so that an ingestion pipeline can load them into Databricks tables. Because the gateway runs continuously, it keeps consuming compute and billing even when no changes arrive. For that reason, you should review its compute settings and understand that it is an always-on part of the connector.

## 47: What is a slowly changing dimension of type 1?

A slowly changing dimension of type 1 keeps only the latest version of each record. When a source value changes, the old value is overwritten, so the table holds no history for that column. This suits attributes where history does not matter, such as correcting a misspelled name. In Lakeflow Declarative Pipelines, you create the target table and then add an AUTO CDC flow with STORED AS SCD TYPE 1.

```sql
CREATE OR REFRESH STREAMING TABLE customers_dim;

CREATE FLOW customers_flow AS AUTO CDC INTO customers_dim
FROM STREAM(customer_changes)
KEYS (customer_id)
SEQUENCE BY change_ts
STORED AS SCD TYPE 1;
```

## 48: What is a slowly changing dimension of type 2?

A slowly changing dimension of type 2 keeps the full history of a record by adding a new row for each version instead of overwriting. Each row carries start and end times, and the current version is the one without an end time, so you can see what a value was at any past point. This is the right choice when analysis depends on historical attributes, such as the customer's region at the time of an order. In Lakeflow Declarative Pipelines, the same AUTO CDC flow is used with STORED AS SCD TYPE 2, and the start and end columns are managed for you.

```sql
CREATE OR REFRESH STREAMING TABLE customers_history;

CREATE FLOW customers_history_flow AS AUTO CDC INTO customers_history
FROM STREAM(customer_changes)
KEYS (customer_id)
SEQUENCE BY change_ts
STORED AS SCD TYPE 2;
```

## 49: What does the SEQUENCE BY clause do in AUTO CDC?

The SEQUENCE BY clause names the column that defines the order of changes for each key, usually a timestamp or a version number. When several change records arrive for the same key, possibly out of order, the pipeline applies them in sequence order so the newest state wins. Without it, a late-arriving older update could overwrite a newer value. The column must have a sortable type, and it should reflect when the change happened in the source.

```sql
CREATE FLOW customers_flow AS AUTO CDC INTO customers_dim
FROM STREAM(customer_changes)
KEYS (customer_id)
SEQUENCE BY change_ts
STORED AS SCD TYPE 1;
```

## 50: How does a Structured Streaming query differ from a Lakeflow Declarative Pipeline?

A Structured Streaming query is a single streaming job that you write and operate yourself, including its checkpoint, trigger, error handling, and the order in which it runs relative to other queries. A Lakeflow Declarative Pipeline is a set of declared datasets and flows, and the framework builds the dependency graph and manages checkpoints, retries, and orchestration for you. Pipelines also add built-in data quality expectations, the event log, and incremental processing across all tables. Pipelines run on Structured Streaming underneath, so the concepts carry over, but the pipeline removes most of the operational code.

```python
from pyspark import pipelines as dp

@dp.table
def orders_silver():
    return spark.readStream.table("bronze_orders")
```

# Moderate Questions (51-100)

## 51: How do you define a bronze streaming table that ingests files with Auto Loader in SQL?

Create a streaming table whose source is read_files wrapped in STREAM. When read_files runs inside a streaming table, Databricks uses Auto Loader, so each update picks up only the files that arrived since the last run. Bronze keeps the raw data close to the source, so put format and reader options here and leave business logic for silver.

```sql
CREATE OR REFRESH STREAMING TABLE bronze_orders
AS SELECT *
FROM STREAM read_files(
  '/Volumes/main/raw/orders/',
  format => 'json'
);
```

## 52: How do you write the same Auto Loader ingestion in Python with pyspark.pipelines?

Import pipelines from pyspark and decorate a function with dp.table. The function returns a streaming DataFrame built with the cloudFiles source, and the pipeline runtime manages the target table. The schemaLocation option is where Auto Loader stores the inferred schema, so it must be a path that persists between runs.

```python
from pyspark import pipelines as dp

@dp.table(name="bronze_orders")
def bronze_orders():
    return (
        spark.readStream.format("cloudFiles")
        .option("cloudFiles.format", "json")
        .option("cloudFiles.schemaLocation", "/Volumes/main/raw/_schemas/orders")
        .load("/Volumes/main/raw/orders/")
    )
```

## 53: How does a downstream table read incrementally from a streaming table?

A downstream table reads the upstream streaming table as a stream, so it only processes new rows appended since its last update. In SQL you wrap the upstream name in STREAM(). In Python you use spark.readStream.table with the upstream name. Reading the upstream table in batch mode would instead reprocess all of its rows on each run.

```sql
CREATE OR REFRESH STREAMING TABLE silver_orders
AS SELECT order_id, customer_id, amount, event_time
FROM STREAM(bronze_orders);
```

## 54: How do you build a silver table that removes duplicate bronze records?

Read the bronze table as a stream and call dropDuplicatesWithinWatermark on the business key. A streaming deduplication must bound its state, so you set a watermark on the event time column and the duplicates are only detected within that window. A plain DISTINCT over an unbounded stream keeps growing state, so avoid it for this purpose.

```python
from pyspark import pipelines as dp

@dp.table(name="silver_orders")
def silver_orders():
    return (
        spark.readStream.table("bronze_orders")
        .withWatermark("event_time", "1 hour")
        .dropDuplicatesWithinWatermark(["order_id"])
    )
```

## 55: How do you build a gold aggregate with a materialized view?

Declare a materialized view with CREATE OR REFRESH MATERIALIZED VIEW and write the aggregate as a normal SELECT. The view is recomputed or incrementally refreshed by the pipeline, so it fits gold tables that serve reports and dashboards. Keep the aggregate on silver data so gold stays business-ready and easy to query.

```sql
CREATE OR REFRESH MATERIALIZED VIEW gold_daily_revenue
AS SELECT
  order_date,
  SUM(amount) AS revenue
FROM silver_orders
GROUP BY order_date;
```

## 56: How do you load several sources into one streaming table with multiple flows?

Create the target streaming table once, then add one append flow per source. Each flow appends its own rows into the same target, so new sources can be added without changing the others. This suits the case where several directories or feeds share one schema.

```sql
CREATE OR REFRESH STREAMING TABLE all_events;

CREATE FLOW web_events_flow
AS INSERT INTO all_events
SELECT * FROM STREAM read_files('/Volumes/main/raw/web/', format => 'json');

CREATE FLOW app_events_flow
AS INSERT INTO all_events
SELECT * FROM STREAM read_files('/Volumes/main/raw/app/', format => 'json');
```

In Python, the equivalent is one dp.create_streaming_table call plus one @dp.append_flow(target="all_events") function per source.

## 57: How do you route failed rows to a quarantine table?

Put expectations on the silver table with ON VIOLATION DROP ROW so that bad rows are removed from the clean output. Expectations do not hand you the dropped rows, so write a separate quarantine table that selects the rows failing the same rules. Keep the two sets of conditions identical so every bad row lands in quarantine exactly once.

```sql
CREATE OR REFRESH STREAMING TABLE silver_orders (
  CONSTRAINT order_id_present EXPECT (order_id IS NOT NULL) ON VIOLATION DROP ROW,
  CONSTRAINT amount_positive EXPECT (amount > 0) ON VIOLATION DROP ROW
)
AS SELECT order_id, customer_id, amount, event_time
FROM STREAM(bronze_orders);

CREATE OR REFRESH STREAMING TABLE quarantine_orders
AS SELECT order_id, customer_id, amount, event_time
FROM STREAM(bronze_orders)
WHERE order_id IS NULL OR amount IS NULL OR amount <= 0;
```

## 58: How do you apply inserts, updates and deletes from a CDC feed with AUTO CDC INTO?

Create the target streaming table, then add a flow that uses AUTO CDC INTO to read the change feed. The flow matches each change to a target row by the keys and applies it as an upsert, so you do not write a MERGE yourself. The SEQUENCE BY column tells the pipeline the order of changes for each key.

```sql
CREATE OR REFRESH STREAMING TABLE customers;

CREATE FLOW customers_cdc_flow
AS AUTO CDC INTO customers
FROM STREAM(customers_cdc_source)
KEYS (customer_id)
SEQUENCE BY change_ts
STORED AS SCD TYPE 1;
```

## 59: What does the KEYS clause define in AUTO CDC?

KEYS names the column or columns that uniquely identify a row in the target table. The pipeline uses them to decide whether an incoming change is a new row to insert or an existing row to update or delete. Composite keys are allowed when no single column is unique.

```sql
KEYS (customer_id, address_type)
```

## 60: How do you apply deletes from a CDC feed?

Add an APPLY AS DELETE WHEN clause with a condition that identifies delete events in the feed. Rows matching that condition remove the matching key from the target instead of upserting it. The clause goes before SEQUENCE BY in the flow definition, as the SQL grammar requires.

```sql
CREATE FLOW customers_cdc_flow
AS AUTO CDC INTO customers
FROM STREAM(customers_cdc_source)
KEYS (customer_id)
APPLY AS DELETE WHEN operation = 'DELETE'
SEQUENCE BY change_ts
STORED AS SCD TYPE 1;
```

## 61: How do you keep history with SCD type 2 in AUTO CDC?

Set STORED AS SCD TYPE 2 on the AUTO CDC flow. Instead of overwriting a row, the pipeline closes the current version and inserts a new one, and it adds start and end timestamp columns that mark each version's validity. Use a target that is meant to hold history, because the table grows with every change.

```sql
CREATE OR REFRESH STREAMING TABLE customers_history;

CREATE FLOW customers_history_flow
AS AUTO CDC INTO customers_history
FROM STREAM(customers_cdc_source)
KEYS (customer_id)
SEQUENCE BY change_ts
STORED AS SCD TYPE 2;
```

## 62: How do you handle out-of-order CDC events?

Set SEQUENCE BY to a column that reflects the true order of changes, such as a commit timestamp or a log sequence number, not the time the record arrived. The pipeline compares sequence values per key and ignores a change that is older than the version it already applied. When one column is not enough to order events, pass a struct of columns so ties are broken by the second field.

```sql
SEQUENCE BY STRUCT(change_ts, change_seq)
```

## 63: How do you process a periodic full snapshot source with create_auto_cdc_from_snapshot_flow?

Use dp.create_auto_cdc_from_snapshot_flow when the source delivers complete copies of the table at intervals instead of a change feed. The source is a function that receives the last processed snapshot version and returns the next DataFrame with its version, or None when no new snapshot exists. The pipeline compares each snapshot with the target by key, so rows missing from a newer snapshot are treated as deletes.

```python
from pyspark import pipelines as dp

dp.create_streaming_table("customers")

def next_snapshot(latest_version):
    next_version = 1 if latest_version is None else latest_version + 1
    if next_version > latest_available_version():  # your own lookup of published snapshots
        return None
    df = spark.read.table(f"main.raw.customers_snapshot_v{next_version}")
    return df, next_version

dp.create_auto_cdc_from_snapshot_flow(
    target="customers",
    source=next_snapshot,
    keys=["customer_id"],
    stored_as_scd_type=1,
)
```

## 64: What does cloudFiles.schemaEvolutionMode control and which values exist?

It controls what Auto Loader does when incoming files contain columns that are not in the known schema. The values are addNewColumns, none, rescue and failOnNewColumns. addNewColumns adds the new columns to the schema and the stream stops once so you can restart it, none ignores new columns and keeps the original schema, rescue keeps the schema fixed and stores unexpected data in a rescued column, and failOnNewColumns stops the stream until the schema is updated. addNewColumns is the default when you do not supply a schema.

```python
.option("cloudFiles.schemaEvolutionMode", "rescue")
```

## 65: How do you choose between directory listing and file notification in Auto Loader?

Directory listing is the default and needs no extra cloud setup, because Auto Loader scans the input directory to find new files. It works well for moderate volumes, but listing a very large directory gets slow and costly. File notification, enabled with cloudFiles.useNotifications set to true, uses cloud event services to report new files, so it scales to large directories and gives lower latency at high file counts, at the cost of extra permissions and setup.

```python
.option("cloudFiles.useNotifications", "true")
```

## 66: When should you use cloudFiles.useManagedFileEvents?

Use it when the source is governed by Unity Catalog and file events are enabled on that location. Databricks then tracks new file arrivals for you, so Auto Loader does not need you to create its own queues and event subscriptions. It is the simpler choice for large Unity Catalog sources, and the setup details are in the Unity Catalog documentation.

```python
spark.readStream.format("cloudFiles")
  .option("cloudFiles.format", "parquet")
  .option("cloudFiles.useManagedFileEvents", "true")
  .option("cloudFiles.schemaLocation", "/Volumes/main/raw/_schemas/sales")
  .load("/Volumes/main/raw/sales/")
```

## 67: How do you ingest JSON with schema hints?

Pass cloudFiles.schemaHints with the types you want for specific columns. Auto Loader still infers the rest of the schema from the data, so you only pin the columns that inference would get wrong, such as IDs read as strings or amounts read as doubles. A schemaLocation is still required so the inferred schema is stored between runs.

```python
from pyspark import pipelines as dp

@dp.table(name="bronze_events")
def bronze_events():
    return (
        spark.readStream.format("cloudFiles")
        .option("cloudFiles.format", "json")
        .option("cloudFiles.schemaLocation", "/Volumes/main/raw/_schemas/events")
        .option("cloudFiles.schemaHints", "event_id BIGINT, amount DECIMAL(10,2), created_at TIMESTAMP")
        .load("/Volumes/main/raw/events/")
    )
```

## 68: How does cloudFiles.maxFilesPerTrigger control batch size?

It sets an upper limit on how many new files Auto Loader takes into one micro-batch. When a large backlog arrives, the files are split across several batches instead of one very large batch, which keeps memory use and run time predictable. Lower values suit backfills on small clusters, and higher values suit steady, small arrivals.

```python
.option("cloudFiles.maxFilesPerTrigger", 500)
```

## 69: How does COPY INTO avoid loading the same file twice?

COPY INTO records which source files it has already loaded into the target table. When you run the same statement again, files that are already recorded are skipped, so re-running a scheduled load is safe. A file that changed after it was loaded is also skipped unless you force a reload with the force copy option.

```sql
COPY INTO main.bronze.orders
FROM '/Volumes/main/raw/orders/'
FILEFORMAT = JSON;
```

## 70: How do you use FORMAT_OPTIONS and COPY_OPTIONS with COPY INTO?

FORMAT_OPTIONS controls how the source files are read, such as header rows and schema inference for CSV. COPY_OPTIONS controls how the load behaves, such as merging new columns into the target schema or forcing files to be reloaded. Each takes a list of key and value pairs, and both are placed after FILEFORMAT.

```sql
COPY INTO main.bronze.orders
FROM '/Volumes/main/raw/orders/'
FILEFORMAT = CSV
FORMAT_OPTIONS ('header' = 'true', 'inferSchema' = 'true')
COPY_OPTIONS ('mergeSchema' = 'true');
```

## 71: When would you pick COPY INTO over Auto Loader?

Pick COPY INTO for batch-style loads from a directory that holds a modest number of files, especially when a scheduled SQL statement is all you need. Its file tracking is simple, and you can re-run it safely without extra setup. Pick Auto Loader for large or continuously growing file volumes, frequent incremental arrivals, and schema evolution at scale, which is why Databricks generally recommends it for new ingestion pipelines.

## 72: How does a managed database connector in Lakeflow Connect capture changes?

Managed database connectors read the source database's change log rather than querying the tables again and again. The connector uses change data capture for sources such as SQL Server, PostgreSQL, MySQL and Oracle, and it applies the captured inserts, updates and deletes to the Databricks tables. Because only changes are read, the source database carries less load than with full reloads.

## 73: What does the ingestion gateway do and what does it cost when idle?

The ingestion gateway is the component that connects to the source database, reads its change data, and stages those changes for the ingestion pipeline. It runs continuously so changes are picked up soon after they happen, which means it keeps consuming compute even when there are no new changes. For this reason, an idle gateway still bills, so pause or stop it when the connector is not needed and check the cost before you leave it running.

## 74: How do SaaS connectors differ from database connectors in Lakeflow Connect?

SaaS connectors pull data from application APIs, such as Salesforce, Workday, ServiceNow and HubSpot, instead of reading a database change log. They use incremental reads that fetch only records changed since the last run, based on a cursor such as a last-modified field. They run as a task in a Lakeflow Job on a schedule, so there is no always-on gateway, and their speed is limited by the API rate limits of the source.

## 75: How does availableNow differ from processingTime?

With availableNow, the stream processes all data that is available when the run starts, in one or more batches, and then stops. This behaves like a scheduled batch job while keeping streaming checkpoints. With processingTime, the stream runs micro-batches at a fixed interval and keeps running between them, which suits low-latency pipelines. Trigger.Once is deprecated, so use availableNow for the same run-to-completion behavior.

```python
query = (
    spark.readStream.table("bronze_orders")
    .writeStream
    .option("checkpointLocation", "/Volumes/main/checkpoints/silver_orders")
    .trigger(availableNow=True)
    .toTable("silver_orders_stream")
)
```

## 76: Why is Trigger.Once deprecated and what replaces it?

Trigger.Once processed everything available in a single micro-batch, which could be very large after a long pause and could run out of memory or take a long time before any progress was visible. The replacement, trigger(availableNow=True), processes all data that is available at start time in several batches, and it respects source limits such as cloudFiles.maxFilesPerTrigger. It keeps the same batch-style "run and stop" behavior, so existing jobs usually only need the trigger changed.

```python
(df.writeStream
   .trigger(availableNow=True)
   .option("checkpointLocation", "/chk/orders")
   .toTable("bronze.orders"))
```

## 77: What is foreachBatch and why would you use it?

foreachBatch takes a function that Structured Streaming calls once per micro-batch with a regular batch DataFrame and a batch ID. This lets you use batch-only operations that streaming sinks do not offer, such as MERGE into a Delta table, writes to several targets, or JDBC writes. It is the usual choice when a streaming upsert needs the full MERGE logic.

```python
def upsert_batch(batch_df, batch_id):
    batch_df.createOrReplaceTempView("updates")
    spark = batch_df.sparkSession
    spark.sql("""
        MERGE INTO silver.customers t
        USING updates s ON t.id = s.id
        WHEN MATCHED THEN UPDATE SET *
        WHEN NOT MATCHED THEN INSERT *
    """)

(stream_df.writeStream
   .foreachBatch(upsert_batch)
   .option("checkpointLocation", "/chk/customers")
   .start())
```

## 78: How do you make a foreachBatch sink idempotent?

A batch can be re-run after a failure, because the checkpoint only records a batch as complete after the function returns. The function must therefore produce the same result when it sees the same rows twice. The usual way is to write with a MERGE keyed on a business key, so a replayed row updates the same target row instead of adding a copy. You can also drop duplicates inside the batch first and, for sinks without a key, record the batch ID in the target and skip batches already recorded.

## 79: What is a watermark and how does withWatermark bound state?

A watermark is the engine's estimate of how late events can arrive, computed as the maximum event time seen so far minus the threshold you set. withWatermark("event_time", "10 minutes") tells Spark that events more than 10 minutes behind the latest event time may be ignored. Once the watermark passes a window or key, Spark can drop the state for it, which keeps the state store from growing without limit.

```python
from pyspark.sql.functions import window

counts = (events
  .withWatermark("event_time", "10 minutes")
  .groupBy(window("event_time", "5 minutes"), "device_id")
  .count())
```

## 80: How are late events handled with a watermark?

An event that arrives late but is still later than the watermark is aggregated normally, and it updates the state for its window. An event that is older than the current watermark is dropped and does not change any result. In append output mode, a window's result is emitted only after the watermark passes the end of that window, so late data within the threshold changes the output only before that point.

## 81: What is a stateful operation in Structured Streaming?

A stateful operation is one whose result depends on data from earlier micro-batches, so Spark must keep intermediate state between batches. Examples include aggregations over time windows, dropDuplicates, stream-stream joins, and flatMapGroupsWithState. The state lives in a state store that is saved under the checkpoint location, so restarts resume from the same state.

## 82: How do tumbling and sliding windows differ in a streaming aggregation?

A tumbling window has a fixed length and the windows do not overlap, so each event belongs to exactly one window. A sliding window has a length and a slide interval, and when the slide is shorter than the length the windows overlap, so each event belongs to several windows. Sliding windows give smoother trends at the cost of more state and more output rows.

```python
from pyspark.sql.functions import window

tumbling = events.groupBy(window("event_time", "10 minutes"), "device_id").count()
sliding = events.groupBy(window("event_time", "10 minutes", "5 minutes"), "device_id").count()
```

## 83: How do you configure retries on a Lakeflow Job task?

Each task in a Lakeflow Job has retry settings, where you set a maximum number of retries and the minimum interval between attempts. In the UI these are in the task's settings, and in the Jobs API they are fields on the task. A retry runs the whole task again, so the task should be idempotent, otherwise a retry can duplicate output.

```json
{
  "task_key": "load_orders",
  "max_retries": 3,
  "min_retry_interval_millis": 60000,
  "retry_on_timeout": false
}
```

## 84: How do you pass values between tasks with task values?

An upstream task publishes a small value with dbutils.jobs.taskValues.set, and a downstream task reads it with dbutils.jobs.taskValues.get and the upstream task key. Use task values for small items such as a row count, a file list, or a status flag, and keep large data in tables or files. The get call takes a default that is returned when the upstream task did not set the key.

```python
# In upstream task "ingest"
dbutils.jobs.taskValues.set(key="row_count", value=row_count)

# In downstream task "validate"
n = dbutils.jobs.taskValues.get(taskKey="ingest", key="row_count", default=0)
```

## 85: How do dynamic value references work in Lakeflow Jobs?

Dynamic value references are placeholders in double braces, such as {{job.run_id}} or {{job.parameters.run_date}}, that Lakeflow Jobs replaces with the actual value when the task starts. They let you pass run-specific information like the run ID or a job-level parameter into a task's parameters without editing code. Check the current Jobs documentation for the exact reference form when you need to read a task value this way, since the names may change between releases.

```json
{
  "base_parameters": {
    "run_id": "{{job.run_id}}",
    "run_date": "{{job.parameters.run_date}}"
  }
}
```

## 86: How do you use run-if conditions to run a cleanup task after a failure?

Each task has a run-if condition that decides when it starts, based on the state of the tasks it depends on. For a cleanup task that must run even when an upstream task fails, set the condition to "At least one failed" or "All done" instead of the default "All succeeded". The cleanup task then runs after the upstream tasks finish, whether they passed or not, and it can check the outcome itself if needed.

```json
{
  "task_key": "cleanup",
  "depends_on": [{ "task_key": "load_orders" }, { "task_key": "transform" }],
  "run_if": "AT_LEAST_ONE_FAILED"
}
```

## 87: How does a for each task work in Lakeflow Jobs?

A for each task takes a list of inputs as a JSON array and runs one nested task for each item, which lets you fan out over files, tables, or partitions. Each nested run receives its item through the {{input}} reference, and the concurrency setting limits how many iterations run at once. The task finishes when all iterations complete, and a failed iteration counts as a failed task.

```json
{
  "task_key": "process_files",
  "for_each_task": {
    "inputs": "[\"a.csv\", \"b.csv\", \"c.csv\"]",
    "concurrency": 4,
    "task": {
      "task_key": "process_one",
      "notebook_task": {
        "notebook_path": "/Workspace/etl/process_one",
        "base_parameters": { "file": "{{input}}" }
      }
    }
  }
}
```

## 88: What trigger types can start a Lakeflow Job?

A job can be started manually, from the UI or the Jobs API, or automatically by a trigger. The automatic trigger types are scheduled runs that use a cron expression, file arrival triggers that start when new files land in a monitored location, table update triggers that start when a monitored table changes, and continuous jobs that keep one run active and restart it when it stops. Choose the trigger that matches how the data arrives.

## 89: How does a file arrival trigger work?

A file arrival trigger watches a storage location, such as a cloud path or a volume, and starts a job run when new files appear there. The check runs on a schedule, so the job does not start the instant a file lands, and settings such as the minimum time between runs and the wait after the last arrival limit how often it fires. It suits pipelines that read landed files in batches rather than per file.

## 90: How does a table update trigger work?

A table update trigger watches one or more tables and starts a job run after one of them changes. Like file arrival triggers, it uses a minimum interval between runs and a wait time after the last change, so a burst of writes causes one run rather than many. It is useful for chaining a downstream job to upstream table updates without a fixed schedule.

## 91: How do you run a Lakeflow Declarative Pipeline as a task in a job?

Add a task of type Pipeline to the job and select the pipeline it should run. The job then starts a pipeline update when the task runs, and it waits for the update to finish before moving on to dependent tasks. This lets you order the pipeline with other steps such as notebook checks, SQL tasks, or notifications, and the job's run-if and retry settings apply to the pipeline task.

## 92: How do you repair a failed job run?

Use Repair run on the failed run in the Jobs UI, or call the repair endpoint of the Jobs API with the run ID and the tasks to re-run. A repair re-runs only the failed tasks and the tasks that depend on them, and it reuses the results of tasks that already succeeded. You can also pass changed parameters for the repair, which is useful when the failure came from bad input rather than a code bug.

## 93: How do you use an expectation in warn mode and monitor its violations?

An expectation with no ON VIOLATION clause is in warn mode, so rows that break it are kept in the target and the violation is counted. Use this mode when you want to see how often the data is bad before deciding whether to drop or fail on it. The counts are then read from the pipeline's event log, as covered in the next question.

```sql
CREATE OR REFRESH STREAMING TABLE silver_orders (
  CONSTRAINT positive_amount EXPECT (amount > 0)
)
AS SELECT * FROM STREAM(bronze_orders);
```

## 94: How do you read data quality metrics from the pipeline event log?

Each pipeline writes an event log that records updates, flow progress, and data quality results. Query the event log table for flow progress events and read the expectations section of the details, which lists each expectation with its passed and failed record counts. Use the table name configured for the event log in the pipeline settings, and build a dashboard or alert on the failed counts over time.

```sql
SELECT timestamp,
       origin.flow_name,
       details:flow_progress.data_quality.expectations
FROM <event_log_table>
WHERE event_type = 'flow_progress'
  AND details:flow_progress.data_quality.expectations IS NOT NULL;
```

## 95: How do you backfill a gold table after a logic change?

For a gold materialized view, a refresh recomputes the view from its sources, so a logic change is applied to all historical data when the pipeline updates. For a streaming table, a plain update only processes new data, so you run a full refresh of that table or a selected refresh of the affected tables to reprocess the history. Confirm that the source data for the full history is still available before you start, because a backfill cannot recover data the source has already dropped.

## 96: How do you handle a new column in a bronze source without stopping the pipeline?

Set the Auto Loader schema evolution mode to addNewColumns on the bronze read. When a file with a new column arrives, the stream stops once, records the new column in the schema location, and then restarts with the updated schema, and the pipeline's retry handles that restart. The target table gets the new column, so downstream steps keep running without manual changes. The rescue mode is an alternative when you want unknown fields kept in a rescued data column until you decide how to handle them.

```python
from pyspark import pipelines as dp

@dp.table(name="bronze_orders")
def bronze_orders():
    return (spark.readStream.format("cloudFiles")
        .option("cloudFiles.format", "json")
        .option("cloudFiles.schemaLocation", "/path/to/schemas/orders")
        .option("cloudFiles.schemaEvolutionMode", "addNewColumns")
        .load("/path/to/landing/orders"))
```

## 97: When do you run a full refresh on a pipeline and what are the risks?

A full refresh is needed when the stored state no longer matches the logic, for example after a change that an incremental update cannot apply, or after state has been damaged. It reprocesses all the source data for the affected tables, so it costs compute time and can run for a long time. The risks are that the source may no longer hold the full history, such as a message queue with short retention, that downstream consumers see different data while it runs, and that the cost can be high for large tables.

## 98: How do you parameterize a pipeline across dev and prod?

Set the catalog, schema, and source paths per environment in the pipeline configuration, and read the custom keys inside the pipeline code. Keep the code identical between environments so that only the configuration differs. Packaging the pipeline and its per-environment settings with Databricks Asset Bundles is the usual way to deploy it, but that is a separate topic.

```python
from pyspark import pipelines as dp

source_path = spark.conf.get("source_path")

@dp.table(name="bronze_orders")
def bronze_orders():
    return spark.readStream.format("cloudFiles").option("cloudFiles.format", "json").load(source_path)
```

## 99: How do you get alerted when a job run fails?

Add email or system notifications to the job's notification settings and choose the failure event, so the job sends a message when a run fails. System notification destinations, such as a webhook or a chat channel, can be attached in the same place when you want alerts in a team tool. For tasks that need special handling, a cleanup task with a run-if condition can also send a message on failure.

## 100: How does a streaming update differ between development and production?

Development mode keeps the compute running between updates and does not restart it for each run, which makes iteration faster. Production mode starts fresh compute for each update, shuts it down after the update, and retries transient failures automatically, which saves cost and improves reliability. The data results are the same in both modes, so test logic in development and rely on production settings for scheduled runs.

# Advanced Questions (101-150)

## 101: How does exactly-once processing work in Structured Streaming with checkpoints and idempotent sinks?

Exactly-once means each input record affects the sink once, even though processing can run more than once after a failure. Before each micro-batch runs, Spark writes the planned offset range to the checkpoint's offset log, and after the sink commits, it writes a marker to the commit log. On restart, Spark reads the logs and replays any planned batch that was never committed, so the same records are read again. The sink has to absorb that replay. A Delta sink commits each micro-batch as one atomic transaction, and a foreachBatch sink can skip work it already did by checking the batch ID or by writing with a deterministic key and merging. The source must be replayable, such as Kafka with stored offsets or Auto Loader files, because a source that cannot re-read the lost range cannot give this guarantee. Exactly-once is therefore the combination of replayable sources, checkpointed offsets and state, and a transactional or idempotent sink, not a single setting.

## 102: What happens to state when a stream restarts from a checkpoint?

On restart the query reloads its state from the checkpoint instead of recomputing from the beginning of the source. Stateful operators such as aggregations, deduplication, stream-stream joins and arbitrary stateful processing keep intermediate data in a state store, and the checkpoint holds versioned changes plus periodic snapshots of that store. Spark restores the state version that matches the last committed batch, then reprocesses the uncommitted batch so that the state advances exactly once. The watermark is saved as part of the query progress, so the late-data cutoff resumes where it stopped. If state files in the checkpoint are missing or corrupted, that checkpoint cannot be recovered, and the usual fix is a new checkpoint plus a backfill from the source, provided the source still retains the data. Large state stores make restarts slower, so state size is worth monitoring.

## 103: What breaks when you change the query logic or the checkpoint location of a running stream?

Changing the checkpoint location makes Spark treat the query as new. It has no offsets or state, so it starts from the configured starting position, which is often the latest data, and the old state and results are not carried over. Changing the query logic is riskier because Spark checks that the saved offsets and state match the new plan. Adding or removing simple stateless transformations is usually compatible, but changing a stateful operator's type, its grouping keys, its window definition, or the shuffle partition count of a stateful query can make the restart fail or read incompatible state. Some changes are allowed with a state migration path in newer versions, so check the current compatibility rules for your operator before rolling out. A safe approach is to test the change against a copy of the checkpoint, keep the old checkpoint until the new query is verified, and plan a backfill for any history the new checkpoint will miss.

## 104: How do you evolve the schema of a stateful streaming query safely?

The schema of state rows is saved in the checkpoint, so evolving a stateful query is harder than evolving a stateless one. The safest changes are additive and sit downstream of the state, for example a new column added to a Delta sink that is not part of the state key or the aggregation. Changes to the state key, the aggregate definition or the window are usually not compatible with the existing state, so they call for a new checkpoint and a backfill, or for a state migration that your Spark or Databricks version supports for that operator. Keep the source schema stable by declaring it explicitly in Auto Loader with schema hints or a schema, instead of inferring it on every restart. Test the change against a copy of production state, measure the restart time, and run old and new versions side by side during cutover only when the sink is idempotent. Document which columns form the state key, because changing them is almost never compatible.

## 105: How does Structured Streaming handle late data, and what does keeping state for late data cost?

A watermark tells Spark how long to wait for late events before it treats a window as closed. You set it with withWatermark on the event-time column, and Spark drops state for windows that are older than the maximum observed event time minus the threshold. Records that arrive after the watermark are discarded by stateful operators, so the threshold is a trade-off between completeness and cost. Keeping state for late data uses memory or disk in the state store, and the cost grows with the number of open windows and keys, and it also increases checkpoint size and restart time. Output mode matters as well: append mode emits a window once the watermark passes it, while update mode emits partial results as they change. A common practice is to set the threshold from the business tolerance for lateness, and to reprocess the rare very late events in a batch job or a correction table.

```python
from pyspark.sql import functions as F

counts = (
    spark.readStream.table("main.bronze.device_events")
    .withWatermark("event_time", "2 hours")
    .groupBy(F.window("event_time", "5 minutes"), "device_id")
    .count()
)
```

## 106: How would you design an exactly-once pipeline from Kafka into a Delta table?

Read Kafka with Structured Streaming and let Spark track the offsets in the checkpoint, not in a consumer group, so the offsets and the Delta commits move together. Parse the value with from_json against an explicit schema, and send rows that fail parsing to a quarantine path instead of dropping them silently. Deduplicate on a business key with a bounded watermark, so the state stays finite. Write to a Delta table with a checkpoint on a Volume or cloud path, which gives each micro-batch one transactional commit. Choose a starting position only on the first run, because changing it later requires a new checkpoint. Monitor consumer lag and watermark progress, and if Kafka retention is shorter than the time needed to recover, a long outage can cause data loss, so align retention with your recovery objective.

```python
from pyspark.sql import functions as F
from pyspark.sql.types import StructType, StructField, StringType, LongType

schema = StructType([
    StructField("order_id", StringType()),
    StructField("user_id", StringType()),
    StructField("amount", LongType()),
    StructField("event_time", StringType()),
])

raw = (
    spark.readStream.format("kafka")
    .option("kafka.bootstrap.servers", "broker:9092")
    .option("subscribe", "orders")
    .option("startingOffsets", "earliest")
    .load()
)

orders = (
    raw.select(F.from_json(F.col("value").cast("string"), schema).alias("o"))
    .select("o.*")
    .withColumn("event_time", F.to_timestamp("event_time"))
    .withWatermark("event_time", "1 hour")
    .dropDuplicatesWithinWatermark(["order_id"])
)

(orders.writeStream
    .format("delta")
    .outputMode("append")
    .option("checkpointLocation", "/Volumes/main/ops/checkpoints/orders")
    .toTable("main.sales.orders_silver"))
```

## 107: How does Auto Loader track which files it has already processed?

Auto Loader records the files it has discovered and ingested in state kept under the stream's checkpoint, so a restart skips files it already handled and picks up new ones. In directory listing mode, it lists the input path and compares the listing against the stored file state, and in file notification mode, it reads new file events from a queue and records them in the same way. Each file is recorded once it has been committed to the target, which is what makes restarts safe. The file state is pruned after a retention window, so a file that lands much later than that window can be missed or handled in an unexpected way, and that is worth checking for backfilled landing zones. Overwriting a file under the same name does not reprocess it unless the overwrite handling option is set, so producers should write immutable, uniquely named files.

```python
(spark.readStream.format("cloudFiles")
    .option("cloudFiles.format", "json")
    .option("cloudFiles.schemaLocation", "/Volumes/main/raw/_schemas/orders")
    .load("/Volumes/main/raw/orders"))
```

## 108: How do you handle a landing zone with millions of small files?

The cost is mostly in file discovery and per-file overhead, not in the data itself, so the first fix is to reduce the number of files at the source. Ask producers to write larger, time-partitioned files, or add an upstream compaction step before the landing zone. On the ingestion side, use file notification or managed file events instead of full directory listing, so discovery does not scan the whole path on every trigger. Bound each batch with cloudFiles.maxFilesPerTrigger or cloudFiles.maxBytesPerTrigger, so a large backlog is processed in steady chunks. Run with a scheduled trigger such as availableNow for catch-up loads, which lets the cluster process the backlog and then stop. Avoid partitioning the target table on a high-cardinality column, because that creates many small files on the write side as well.

## 109: How do you move a large bucket from directory listing to managed file events?

Managed file events need Unity Catalog, an external location for the bucket, and file events enabled on that location. Once those are in place, you add cloudFiles.useManagedFileEvents set to true to the Auto Loader options and remove any notification options, because the two cannot be combined. Managed file events use one queue per external location, which scales much better than one queue per stream when many streams read the same bucket. Before cutover, confirm with a test stream whether the existing checkpoint can be reused, because discovery state built with directory listing may not carry over cleanly. If the checkpoint cannot be reused, a new checkpoint re-ingests everything, so plan a controlled backfill, and run the old and new streams briefly in parallel only when the target write is idempotent. After cutover, watch for a period to confirm that the file counts match what the producer wrote.

```python
(spark.readStream.format("cloudFiles")
    .option("cloudFiles.format", "parquet")
    .option("cloudFiles.useManagedFileEvents", "true")
    .option("cloudFiles.schemaLocation", "/Volumes/main/raw/_schemas/events")
    .load("s3://raw-bucket/events/"))
```

## 110: How do you design a CDC pipeline that handles duplicate and out-of-order events?

The core rule is that the ordering must come from the source, not from arrival time. Use a monotonic sequence such as a commit timestamp, log sequence number, or version column as the SEQUENCE BY column, so AUTO CDC applies the newest change per key regardless of arrival order. Duplicates are harmless with this design, because replaying the same change with the same sequence produces the same row. Use KEYS to identify the business key, and APPLY AS DELETE WHEN to handle deletes that the source marks explicitly. If the sequence can tie for the same key, add a tiebreaker column so the result is deterministic. Choose SCD type 1 when only the current state matters, and SCD type 2 when history is needed for analysis or audit.

```sql
CREATE OR REFRESH STREAMING TABLE customers_silver;

CREATE FLOW customers_cdc AS AUTO CDC INTO customers_silver
FROM STREAM(customers_bronze)
KEYS (customer_id)
APPLY AS DELETE WHEN operation = 'DELETE'
SEQUENCE BY change_seq
STORED AS SCD TYPE 1;
```

## 111: How do you handle a source that deletes rows without delete markers?

When the source drops rows silently, a change feed cannot show the delete, so you need to compare states instead. One approach is to take periodic full snapshots of the source and treat keys that disappeared between snapshots as deleted, which Lakeflow supports through snapshot-based AUTO CDC flows. Give each snapshot a sequence value that reflects when it was taken, so the deletes order correctly against other changes. Guard the process carefully, because a partial or failed snapshot looks exactly like a mass delete. Use row count checks or expectations on the snapshot, and fail the update if the count drops more than a threshold you agree on with the source owner. If the source cannot provide full snapshots, a soft-delete column or an outbox table on the source side is usually a better contract than inferring deletes downstream.

## 112: How do tombstones and garbage collection work for SCD type 2 in AUTO CDC?

With SCD type 2, a delete closes the current version of a key by setting its end timestamp, and the old versions stay as history, so the table records what was known and when. With SCD type 1, a delete leaves a tombstone so that an older update arriving later cannot bring the deleted row back. Tombstones are needed only for the period in which out-of-order events can still arrive, so AUTO CDC removes them after a retention threshold that you can configure. After that threshold, an event that is older than the delete but arrives late can reinsert the key, which is why the threshold should be longer than your realistic maximum delay. Garbage collection only removes the protection record, not the history rows, so compliance needs should be checked separately. Querying the history uses the generated start and end columns.

```sql
SELECT customer_id, name, __START_AT, __END_AT
FROM customers_history
WHERE customer_id = 42
ORDER BY __START_AT;
```

## 113: How do you handle a schema change in a CDC source table while the pipeline runs?

Additive changes, such as a new nullable column, are the easy case, and schema evolution on the target lets the pipeline pick them up without a restart. Renames, dropped columns and narrowing type changes are breaking, because the streaming read cannot reconcile the old and new schemas on its own. For these changes, keep a schema contract with the source owner, announce the change window, and use a schema tracking location where the source format supports it, so the stream can record and resolve the change instead of failing unpredictably. Make the target the stable interface by mapping source columns explicitly in the CDC flow, so an unexpected upstream column does not reach the gold layer. Test the change on a copy of the pipeline first, and keep the sequence column unchanged, because a changed ordering column can break the ordering guarantees of AUTO CDC.

## 114: How do you run a backfill without disrupting the live pipeline?

Run the backfill as a separate job or pipeline with its own checkpoint, so the live stream's offsets and state are never touched. Write it to a staging table or directly into the target through a one-time append flow, and throttle it with batch size limits so it does not starve the live pipeline of compute. For a CDC target, the backfill events carry their original sequence values, so the newer live changes win for any key they both touch, which makes the merge order safe. Run it during a quieter window, and use row counts, checksums on key columns, and spot checks against the source before you promote the results. Avoid a full refresh of the live table to fix a historical gap, because that resets its checkpoint and reprocesses everything from the source. Once the backfill is validated, remove the temporary flow or pipeline so that it does not run again by accident.

## 115: How do you choose between a full refresh and a selective refresh to reprocess history?

A full refresh resets the target's checkpoint or recomputes a materialized view, then reads the source from the beginning. It is the right choice when the transformation logic changed upstream, when state or checkpoint data is suspect, or when every downstream table depends on the change. Its cost is that the source must still retain the full history, so Kafka retention or the lifetime of landing files can make a full refresh impossible. A selective refresh rebuilds only the tables you choose, which is cheaper and less risky when the fix is confined to one table. The trade-off is consistency, because a table refreshed in isolation can disagree with its downstream tables until they are refreshed too. Plan the order explicitly, refresh upstream first, and check row counts and key distributions in the affected tables before you let consumers see the results.

## 116: How would you design data quality across bronze, silver and gold with quarantine, metrics and alerts?

Keep bronze close to the raw data, with a rescued data column and only light checks that record metrics, so ingestion never stops for data problems alone. Enforce the business rules in silver with expectations, using DROP ROW for rows you can safely exclude and FAIL UPDATE for conditions that invalidate the whole batch. Because DROP ROW discards rows, add a separate quarantine table that stores the rows the rules rejected, so that they can be inspected and reprocessed later. In gold, check reconciliation with silver, such as totals and row counts per day, and check freshness. Metrics come from the pipeline event log, and you can route alerts through Lakeflow Jobs or your monitoring tool when a quality threshold is crossed. Keep the rules versioned with the pipeline code, so a change to a rule is reviewed like any other code change.

```sql
CREATE OR REFRESH STREAMING TABLE orders_silver (
  CONSTRAINT valid_amount EXPECT (amount >= 0) ON VIOLATION DROP ROW,
  CONSTRAINT valid_order_id EXPECT (order_id IS NOT NULL) ON VIOLATION FAIL UPDATE
)
AS SELECT * FROM STREAM(orders_bronze);

CREATE OR REFRESH STREAMING TABLE orders_quarantine
AS SELECT * FROM STREAM(orders_bronze)
WHERE amount < 0 OR amount IS NULL OR order_id IS NULL;
```

## 117: How do expectations behave for streaming tables and materialized views during an update?

For a streaming table, expectations are evaluated on the rows as each micro-batch is processed, so a batch that already committed keeps its rows even if a later batch fails an expectation. With DROP ROW, the failing rows are removed from that target, and the metrics for each flow record how many rows were dropped. With FAIL UPDATE, the update stops, and the rows committed by earlier batches remain, so the table can be in a partially updated state that you need to understand before you query it. For a materialized view, expectations apply to the result of the query for that refresh, so a failure means the refresh did not produce a valid result and the previous data stays in place. A rule added later applies to new data only, so reprocessing old rows requires a full refresh. Warn-only expectations record metrics without changing the data, which makes them useful for testing new rules before enforcing them.

## 118: How do you choose between a streaming table and a materialized view for a gold layer?

A streaming table fits gold outputs that are append-only or driven by an event stream, such as clickstream counts that are never revised after they are written, because it processes only new data and keeps latency low. A materialized view fits aggregates and joins where earlier results can change when a dimension or a late record changes, because the engine recomputes or incrementally updates the result to match the query. Many gold tables are materialized views for this reason, since a streaming table with append semantics cannot correct past results without CDC logic. The trade-off is between freshness and cost, with streaming tables cheap per update and materialized views depending on how much of the result can be refreshed incrementally. Consider the consumers too, because dashboards that need consistent totals usually prefer materialized views, and event-driven products that need low latency usually prefer streaming tables. Decide per table, and document the reason so that future maintainers do not swap them without understanding the consequences.

## 119: How does incremental refresh of a materialized view work, and when does it fall back to a full recompute?

For an incremental refresh, the engine uses change tracking on the Delta source tables to find the rows that changed since the last refresh, then recomputes only the parts of the result that those rows affect. It falls back to a full recompute when the query uses constructs that cannot be maintained incrementally, when a source does not provide the change tracking that the engine needs, or when a change upstream breaks the assumptions the incremental plan depends on. A full recompute can also be chosen when the engine estimates that it is cheaper than the incremental plan. You can check which refresh type a run used in the pipeline event log, and a sudden switch to full refresh is worth investigating because it often means cost and runtime have jumped. To stay incremental, keep queries simple and deterministic, avoid non-deterministic functions, and use sources that support change tracking. Test the query on a realistic data volume before relying on incremental behavior in production.

## 120: How do you split a multi-hop pipeline into failure domains to limit blast radius?

A failure domain is a set of tables that succeed or fail together, so the goal is to put tables with different owners, SLAs and risk levels in separate pipelines. A typical split is one pipeline for ingestion from each source, then separate pipelines for each business domain that consumes the published bronze or silver tables. Each pipeline has its own checkpoints, compute and retry behavior, so a bad record or an outage in one domain does not block the others. Downstream pipelines read published Delta tables, and Lakeflow Jobs connects them with dependencies so that a failed upstream run stops only the affected branch. The trade-off is more operational overhead and extra latency between pipelines, so do not split further than your ownership and SLA boundaries require. Document which tables each pipeline owns, because unclear ownership is what turns a small failure into a wide one.

## 121: How do you handle a poison record that repeatedly fails a streaming pipeline?

A poison record is one that makes the same micro-batch fail on every retry, and Structured Streaming will not skip it on its own. Start by reading the error and the event log to identify the offending record, since the failing batch usually points to one offset or file. Prevent the problem at the parsing stage by reading defensively, for example with a permissive parse that keeps the raw value, so the record reaches a quarantine table instead of failing the query. Use expectations or a filter to route rows that break business rules to quarantine, and keep the original payload so that someone can fix and replay it. Editing checkpoint offsets to skip a record is possible, but it is a last resort, because it drops data silently unless you record what was skipped. If the failure is a code bug rather than bad data, fix the code and restart from the same checkpoint, provided the change is compatible with the existing state.

## 122: How do you use the pipeline event log to diagnose a slow update?

The pipeline event log records per-update and per-flow events, including progress, durations, input and output row counts, and retries, so start by finding the slowest flow in the latest update. Compare its input volume and processing time with previous updates, because a flow that is slow only on large days points to a data volume problem, while one that is slow every time points to a query or configuration problem. Look at the backlog and the batch sizes, since a growing backlog means the pipeline cannot keep up with its trigger, and a very large batch can spend most of its time in one shuffle. For streaming flows, check state size and watermark progress, because a growing state store slows every batch. Finally, check whether the update waited for compute to start or scale, because cluster wait time is a common cause of slow runs that has nothing to do with the query itself. Record the findings, then change one thing at a time and compare the event log again.

## 123: How do you tune trigger intervals and batch sizes for cost versus latency?

The trigger interval sets the trade-off between latency and per-batch overhead. A short processing-time interval gives fresher data but starts more batches, which means more small writes and more overhead per record, while a longer interval gives larger batches and fewer files at the cost of latency. For a backlog or a job that only needs to run on a schedule, availableNow processes everything available and then stops, which keeps the cost to the duration of the work. Batch size limits such as maxFilesPerTrigger for Auto Loader and maxOffsetsPerTrigger for Kafka keep each batch within what the cluster can handle, which protects latency during spikes. Measure the batch duration and input rate in the event log, and set the interval so that the batch duration stays well below the interval itself, with headroom for spikes. Revisit these settings after volume changes, because a setting that was right at launch can become too small or too large a year later.

```python
query = (
    events.writeStream
    .trigger(processingTime="5 minutes")
    .option("checkpointLocation", "/Volumes/main/ops/checkpoints/events")
    .toTable("main.sales.events_silver")
)
```

## 124: How do you choose between scheduled triggered runs and continuous or real-time modes?

Scheduled triggered runs are the default choice when the latency requirement is minutes to hours, since the compute runs only when the update is due and the cost is predictable. A triggered run with availableNow also handles catch-up well after an outage, because it works through the backlog and then shuts down. A continuous pipeline keeps the compute running, which costs more but gives latency measured in seconds, and it suits sources that arrive all day with a strict freshness target. Real-time mode is for workloads that need very low latency on supported patterns, and it has its own requirements and cost profile, so verify the current limits before committing. The continuous processing trigger for Structured Streaming is not supported, so latency needs below the scheduled interval must go through pipeline continuous mode or real-time mode. Decide from the latency target, the arrival pattern of the source, and the budget, and revisit the choice when any of those change.

## 125: How do you design a job DAG for dependent ingestion and transformation that supports partial reruns?

Model each stage as a task in a Lakeflow Jobs graph, with dependencies that match the real data dependencies, so that ingestion runs before the transformations that read its output. Use run-if conditions for tasks that must still run after an upstream failure, such as a notification or a cleanup step, and keep the transformation tasks behind the normal success condition. Set retries on tasks that call external systems, and keep each task idempotent so that a retry or a repair run does not duplicate data. A repair run reruns only the failed tasks and their dependents, which is the mechanism for partial reruns, so make sure the outputs of completed tasks are stable and safe to reuse. For partitioned work, a for each task can process partitions in parallel, and max concurrent runs prevents two runs from writing the same tables at the same time. Keep the DAG shallow where possible, because every extra stage adds scheduling delay and one more place to debug.

## 126: How do you make a job retry safe when a task is not idempotent?

Lakeflow Jobs retries re-run the whole task, so a retry can repeat side effects that already happened, such as an insert into an external system or a call to a payment API. I make the side effect idempotent by writing a run key (job run ID plus task key) to a control table before and after the effect, and the task checks that key on start and skips work already recorded as committed. For writes to Delta tables, I stage the results first and publish them in one atomic step with a MERGE on a business key, so a second attempt produces the same final rows. For external APIs, I pass an idempotency key that the provider honors, and I only enable task retries for steps where that guarantee holds. Retries stay limited (a small max retry count with a sensible minimum interval), and anything that cannot be made safe gets no automatic retry and goes to a repair run after a person checks it.

## 127: How do you escalate failure notifications for a critical pipeline?

Escalation should follow severity and time, not fire one alert per failure. I configure job-level failure notifications to a team channel, and add a webhook notification destination (such as an incident management tool) for the critical job only. A final notification task with a run-if condition of at least one failed reports the status of the whole run, and a duration warning catches runs that are slow but not failed. If the job still fails after its retries, or the data is still stale past the freshness SLA, a separate monitor job checks job run history or the pipeline event log and pages the on-call engineer. The notification text includes the owner, the runbook link and the SLA, so the responder knows what to do without asking.

## 128: How do you plan disaster recovery for streaming checkpoints and pipeline state?

Checkpoints hold source offsets and operator state, so losing them means either reprocessing from the source or losing exactly-once guarantees, and this is the main recovery risk. I keep checkpoint locations on durable cloud storage in the same account as the data, never on local disk, and I use the storage provider's replication or versioning for the checkpoint path so a bucket or region loss is survivable. Source retention must exceed the recovery time objective, because if a checkpoint is lost and the source has already expired those offsets, the only option is a full reprocess. I copy checkpoints only while the query is stopped, since a copy taken mid-batch can be inconsistent, and the sink must be idempotent so a replayed batch does not duplicate rows. I rehearse the restore on a non-production copy at least quarterly and record the steps, including which tables to fully refresh if the state cannot be recovered. For managed pipelines, the platform handles state, so the DR plan focuses on source retention and the ability to rebuild with a full refresh.

## 129: How do you handle credentials and access to external storage for ingestion, without exposing keys?

I avoid putting keys in notebooks, job parameters or code, and rely on identity and governed access instead. For cloud storage, I use Unity Catalog storage credentials and external locations, so the pipeline reads files through a governed object rather than an access key, and the service principal that runs the job gets only the read permission it needs. For SaaS and database sources, the connection object holds the secret, and I use a service principal with OAuth or a scoped token where the connector supports it. When a raw secret is unavoidable, I store it in a secret scope and read it at runtime with dbutils.secrets.get, never printing or logging the value. I rotate secrets on a schedule and use audit logs to confirm which principal accessed which location. The exact connection setup depends on the connector, so I check its current docs before writing the runbook.

## 130: How do you test pipeline transformations before deploying them?

I split transformations into plain functions that take and return DataFrames, so they can be unit tested without the pipeline runtime. The tests run with pytest against small hand-written inputs that cover nulls, duplicates, late events and bad types, and they run in CI on every pull request. For SQL-defined tables, I write assertions as queries that return zero rows when the data is correct, and I run them after a development update against a separate dev schema. Expectations act as the production contract, so each rule that matters is tested with a known bad row to confirm it drops or fails as intended. Before promotion, I run the pipeline in development mode against a copy of recent data, compare row counts and key totals with the current production table, and review the differences. Only after those checks pass do I deploy the change.

## 131: How do you handle late-arriving events that change a daily gold table for an earlier date?

Late events mean a daily table is not final when the day closes, so I define a lateness window (for example, 3 days) and treat dates inside it as reopenable. Streaming ingestion with a watermark drops events that arrive after the window, so for those dates I rebuild the affected partitions in a batch step that recomputes the aggregate from silver and replaces only those dates. Replacing partitions keeps the write idempotent, so rerunning the rebuild does not double count. Dates older than the window are closed, and any event that arrives after that is written to a corrections table and reviewed instead of silently changing the gold table. Each row carries a load timestamp, so a changed number can be explained to consumers.

```python
from datetime import date, timedelta
from pyspark.sql import functions as F

cutoff = (date.today() - timedelta(days=3)).isoformat()
rebuilt = (spark.table("silver.orders")
           .where(F.col("event_date") >= cutoff)
           .groupBy("event_date", "region")
           .agg(F.sum("amount").alias("revenue")))
(rebuilt.write.format("delta").mode("overwrite")
        .option("replaceWhere", f"event_date >= '{cutoff}'")
        .saveAsTable("gold.daily_revenue"))
```

## 132: How do you build a type 2 dimension and join facts to the correct version?

I build the dimension with AUTO CDC, which keeps one row per version with validity columns, so the history is maintained by the pipeline rather than by hand-written MERGE logic. The sequence column must be the source change time or a monotonic version, not the ingestion time, so that out-of-order updates land in the right order. Facts join on the event timestamp falling inside the version's validity range, which returns the attributes as they were when the event happened. Current rows have a null end time, so the join condition has to handle that explicitly.

```sql
CREATE OR REFRESH STREAMING TABLE gold.dim_customer;

CREATE FLOW dim_customer_scd2 AS AUTO CDC INTO gold.dim_customer
FROM STREAM(silver.customers)
KEYS (customer_id)
SEQUENCE BY updated_at
STORED AS SCD TYPE 2;

SELECT f.order_id, d.segment
FROM silver.orders f
JOIN gold.dim_customer d
  ON f.customer_id = d.customer_id
 AND f.order_ts >= d.__START_AT
 AND (d.__END_AT IS NULL OR f.order_ts < d.__END_AT);
```

## 133: How do you deduplicate a stream when the key space is unbounded?

Without a bound, deduplication state keeps every key ever seen, so memory grows with the key space and never shrinks. I bound it with a watermark on the event time, so Spark can drop keys older than the window. Deduplication only catches duplicates that arrive within that window, so I choose the window from the measured maximum delay of the source and document it. Duplicates that arrive after the watermark pass through, so the sink must still be idempotent, for example a MERGE keyed on the event ID. When the requirement is "latest version per key" rather than "first event per key", I use a keyed upsert in a pipeline with a sequence column instead of streaming deduplication.

```python
deduped = (events
           .withWatermark("event_time", "2 hours")
           .dropDuplicatesWithinWatermark(["event_id"]))
```

## 134: How do you bound state in a stream-stream join?

A stream-stream join buffers rows from both sides until a match arrives or the watermark passes, so state is unbounded unless both inputs have watermarks and the join condition includes a time range. The time-range condition, such as a payment occurring within 20 minutes after the order, tells Spark when a row can never match again so it can be evicted. Outer joins need the watermarks too, because unmatched rows are emitted only when the watermark closes the window. I size each watermark from the measured lateness of that side, since a small value drops legitimate late matches and a large one holds more state. I monitor state memory and state row counts in query progress, and I alert when state grows steadily, which usually means a missing time bound.

## 135: What are the trade-offs between stream-stream joins and stream-static joins?

A stream-stream join is symmetric, so both sides are incremental and a match can happen whenever the late row arrives. It is expensive, because both sides hold state, the join needs watermarks, and rows that arrive after the watermark are dropped. A stream-static join is cheap, because the static side is re-read as a snapshot on each micro-batch and no state is kept for it. Its weakness is that a later change to the dimension does not correct facts already written, and the static side should be small enough to read quickly on every batch. I choose stream-static when the dimension changes slowly and corrections are acceptable, and stream-stream when both sides are events that must match each other in time.

## 136: How do you design a streaming pipeline that meets a sub-minute latency target?

Sub-minute latency is a property of the whole path, not one setting, so I measure end to end from the event timestamp at the source to the moment the row is queryable. I keep the number of stateful stages and hops small, since each hop adds batch overhead and each shuffle adds delay. Databricks offers a real-time mode for Structured Streaming for certain query shapes and sources, so I check the current supported operators, sinks and triggers before committing to a design. If the query shape is not supported, I fall back to a short micro-batch trigger with a fast source such as a message bus, and I accept the cost of continuous compute. I alert on the p95 end-to-end latency rather than the average, and I test with production-like volume, because latency often breaks under load first.

## 137: How do you observe lag and throughput for a streaming query?

I read the progress of each active query, which reports input and processed rows per second, batch duration and the source offsets. Lag is the gap between the latest available offset and the last committed one, so I compare those two per source on every batch. A query where processed rows per second stays below the input rate is falling behind, and that sustained trend is the signal I alert on, rather than a single slow batch. For pipelines, the pipeline event log records flow progress and expectation results, and a monitoring job queries it. I send these metrics to a dashboard and keep a history table, so I can see trends rather than only the current state.

```python
for q in spark.streams.active:
    p = q.lastProgress
    if p:
        print(q.name, p["inputRowsPerSecond"], p["processedRowsPerSecond"])
```

## 138: How do you handle schema drift from SaaS sources ingested with Lakeflow Connect?

SaaS sources change over time, and incremental reads pick up new rows but do not always handle a schema change the way a downstream table expects. I let bronze accept new columns through schema evolution, so ingestion does not stop when the vendor adds a field, and I record the schema version with each load. Silver and gold select explicit columns, so an added field is ignored until someone decides to expose it, and a removed or retyped field fails a contract check rather than silently producing nulls. I run a drift check after each sync that compares the source schema with the last known schema and notifies the owner. Connector behavior differs by vendor and by type of change, so I confirm the current handling for each source in its documentation before relying on it.

## 139: How would you migrate a legacy Spark job that uses foreachBatch and manual checkpoints to a Lakeflow Declarative Pipeline?

I map each part of the legacy job to its declarative equivalent before writing code. Parsing and reshaping steps become table or materialized view definitions, the foreachBatch merge becomes an AUTO CDC flow keyed on the business key, and manual checkpoint paths are removed because the pipeline manages its own state. Side effects inside foreachBatch, such as calls to external APIs or writes to non-table sinks, do not fit the table-based model, so I move them into a downstream Lakeflow Jobs task. I run the old and new versions side by side on a copy of the source, compare the target tables row by row, and keep the old job disabled but available until the results match over a full business cycle. The cutover uses a full refresh of the new pipeline on a clean target, because reusing old checkpoint state would mix the two implementations.

## 140: How do you handle a CDC source that emits an update before its insert?

In an AUTO CDC flow, changes are ordered by the sequence column rather than by arrival, so the change with the highest sequence value wins regardless of the order it was received. The key requirement is a sequence value that reflects the source commit order, such as a log position or a precise modified timestamp, because ties or ingestion-time sequences make the result depend on arrival. Updates behave as upserts, so a row is created if it does not exist yet, and a later insert with an older sequence value is discarded for SCD type 1. For partial updates, I use the ignore-null-updates option so that a null in the change does not overwrite a good value. I test this case explicitly with a fixture that delivers the update first, because it is the easiest order to get wrong.

## 141: How do you route failed records to a dead-letter table in a batch pipeline?

Expectations with ON VIOLATION DROP ROW remove bad rows from the target silently, so they are a poor dead-letter mechanism when the bad rows need review. I split the rows once instead, into a valid table that feeds silver and a quarantine table that stores the full raw record, the rule that failed, the source file or batch and the time. After a fix, the quarantine table is reprocessed so the rows are recovered rather than lost. I count quarantined rows per run and alert when the rate exceeds a threshold, because a sudden spike usually means a broken upstream change. Expectations still guard the valid path for the rules I want enforced, while the quarantine table keeps evidence for everything else.

```sql
CREATE OR REFRESH MATERIALIZED VIEW silver.orders_valid AS
SELECT * FROM bronze.orders
WHERE order_id IS NOT NULL AND amount IS NOT NULL AND amount >= 0;

CREATE OR REFRESH MATERIALIZED VIEW quarantine.orders_failed AS
SELECT *, 'failed_order_rules' AS reason
FROM bronze.orders
WHERE NOT (order_id IS NOT NULL AND amount IS NOT NULL AND amount >= 0);
```

## 142: How do you version and roll back a pipeline change?

I keep all pipeline and job definitions in Git, change them through pull requests, and deploy from a tagged commit, so every running version maps to a known revision. Rolling back code means redeploying the previous tag, which is fast when the change did not touch table schemas or data. Data rollback is harder: for Delta tables I can restore an earlier version with RESTORE, but only on tables I own and after checking what downstream consumers have already read. Schema-changing or destructive edits are the risky cases, so I stage them behind a new table name, backfill it and switch consumers over, which keeps the old table as the rollback path. Each release note records the previous tag, the restore steps and who approves a rollback.

## 143: Why are overlapping job runs dangerous, and how do you prevent them?

Two runs of the same job can read the same input, process it twice and then write in an order that leaves the target duplicated or inconsistent, especially when a slow run overlaps the next scheduled one. Checkpoints can also conflict if two queries share one location, and a long run can overwrite the work of a shorter one. I prevent this by setting the job's maximum concurrent runs to 1 and choosing the policy for a scheduled run that finds the previous run still active, usually skip or queue, rather than starting a second copy. A pipeline runs one update at a time, so the remaining risk is another writer to the same table. I also make each run safe to rerun, so an accidental overlap wastes a run instead of corrupting data, and I alert when a run is still active past its expected duration.

## 144: How do you prevent two runs from writing the same target table at once?

Writers conflict when they touch the same files or partitions, so I give each target table exactly one owner, either one pipeline or one job, and other consumers only read from it. When a second writer is unavoidable, I have it write to its own staging table and let a single publisher merge the results, which removes the race. I add a lease row in a control table, and a run aborts if the lease is held and has not expired. Because Delta has no native row lock, the lease is a best-effort guard, so the single owner rule is the real protection. Delta also fails one of two conflicting writers, so the job must retry safely when that happens, as described in question 126.

## 145: How do you design an idempotent upsert for a batch silver layer?

A silver upsert is idempotent when the same input batch produces the same final state no matter how many times it runs. I first deduplicate the source batch to one row per business key, choosing the latest by a source timestamp with a deterministic tie breaker, so the MERGE never sees two candidates for one target row. The MERGE then updates only when the incoming version is newer, so replaying an older batch changes nothing. I record the batch ID in a control table so a run can detect that a batch was already applied and skip it. The tie breaker must be deterministic, because a random choice among duplicates makes reruns produce different results.

```sql
MERGE INTO silver.orders AS t
USING (
  SELECT * FROM (
    SELECT *, row_number() OVER (
      PARTITION BY order_id ORDER BY source_ts DESC, source_id DESC) AS rn
    FROM bronze_batch
  ) WHERE rn = 1
) AS s
ON t.order_id = s.order_id
WHEN MATCHED AND s.source_ts > t.source_ts THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;
```

## 146: How do you handle a CDC delete that arrives after a re-insert of the same key?

Ordering must come from the sequence value, not from arrival, so the delete and the re-insert are compared by their position in the change history. If the delete has a lower sequence value than the re-insert, the re-insert wins and the delete is stale, which a sequence-based AUTO CDC flow handles when deletes are declared with APPLY AS DELETE WHEN. The danger is an old delete arriving after the pipeline has dropped the record of the newer version, because then it can no longer be compared and might remove a valid row. I keep delete tombstones for longer than the maximum expected delay in the source, so late deletes are still compared against the newest version. I test this with the re-insert delivered first and the delete delivered later, and assert that the key still exists.

```sql
CREATE OR REFRESH STREAMING TABLE silver.customers;

CREATE FLOW customers_cdc AS AUTO CDC INTO silver.customers
FROM STREAM(bronze.customer_changes)
KEYS (customer_id)
APPLY AS DELETE WHEN operation = 'DELETE'
SEQUENCE BY change_seq
STORED AS SCD TYPE 1;
```

## 147: How do you choose clustering keys for a gold table with a known query pattern?

I start from the query pattern and choose clustering keys that match the columns most often used in filters and joins, ranked by how selective and how frequently filtered they are. Liquid clustering on a Delta table is the current approach, and I keep the key list short, usually one to four columns, because each extra key dilutes the benefit. Partitioning is a poor fit for high-cardinality or evolving keys, so I avoid partitioning a small gold table on a column that will change. I verify the choice with query history, comparing files scanned and run time before and after, rather than trusting intuition. I revisit the keys when the access pattern changes, since the workload can outgrow the original choice.

```sql
CREATE TABLE IF NOT EXISTS gold.sales_daily (
  region STRING,
  sale_date DATE,
  product_id BIGINT,
  revenue DECIMAL(18, 2)
)
CLUSTER BY (region, sale_date);
```

## 148: How do you compare the cost of an always-on ingestion gateway with triggered jobs?

An always-on gateway costs money whether or not data changes, because the compute that holds the connection runs continuously, so its cost is roughly fixed per hour. Triggered jobs cost per run, including startup time and the data each run reads, so they are cheaper when runs are infrequent or volumes are small. The break-even point depends on how often a triggered job would have to run to meet the freshness target, multiplied by the run duration, compared with the hours the gateway runs each day. A gateway is usually justified for database sources that need low-latency change capture, while a SaaS source polled on a schedule usually fits a triggered job. I compare both using the current pricing for the chosen compute and a week of measured run times, because averages hide the peaks.

## 149: A pipeline update fails halfway through. What do you check, in what order?

I start with the pipeline event log for the failed update, because it shows the first error and the flow where it happened, and the first error matters more than the cascade that follows. Next I classify it as a data problem (expectation failure, cast error, schema change) or an infrastructure problem (out of memory, permissions, source unavailable), since the fix differs for each. Then I check which tables committed, since each Delta commit is atomic, and compare that with the downstream tables that depend on the failed flow. After that I check the source state and any checkpoint or pipeline state involved, to confirm the source offsets still line up with what was committed. Once the root cause is clear I fix it and rerun the update so it resumes from recorded state, using a full refresh only when that state is damaged. Finally I confirm downstream freshness and row counts against expected values before closing the incident.

## 150: How would you design near real-time ingestion from a SaaS CRM with weekly schema changes and audit requirements?

I would use a Lakeflow Connect SaaS connector that reads incrementally by the vendor's last-modified field, scheduled every few minutes rather than always on, which meets near real-time at lower cost. The bronze layer keeps raw records with load metadata such as run ID, extraction time and schema version, so the source history can be replayed and audited. Silver applies changes with AUTO CDC keyed on the CRM record ID and sequenced by the vendor's modification timestamp, so out-of-order updates resolve correctly. Because schema changes arrive weekly, new fields are accepted in bronze automatically, but exposing them in silver goes through a reviewed change, and a contract test fails the run if an expected field disappears or changes type. For audit, I keep an append-only run log that records row counts, watermarks and the approver of each schema change, and I restrict access to personal fields with governed permissions. The schedule, freshness SLA and alert thresholds are documented so the audit trail matches what the pipeline actually promises.
