# Apache Spark on Databricks Interview Questions and Answers

_Last updated: December 16, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target Apache Spark 4.1 as shipped in Databricks Runtime 18 LTS, and call out where Databricks Runtime 19 (Spark 4.2) differs. Code examples use PySpark and SQL, which are what Databricks users write most, with a short Node.js example where an app needs to query Databricks.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Databricks?](#1-what-is-databricks)
- [2: What is Apache Spark?](#2-what-is-apache-spark)
- [3: What is a Databricks workspace?](#3-what-is-a-databricks-workspace)
- [4: What is a Databricks notebook?](#4-what-is-a-databricks-notebook)
- [5: Which languages can you use in a Databricks notebook?](#5-which-languages-can-you-use-in-a-databricks-notebook)
- [6: What is the Spark driver?](#6-what-is-the-spark-driver)
- [7: What are Spark executors?](#7-what-are-spark-executors)
- [8: What is a SparkSession?](#8-what-is-a-sparksession)
- [9: When do you use an all-purpose cluster?](#9-when-do-you-use-an-all-purpose-cluster)
- [10: What is job compute?](#10-what-is-job-compute)
- [11: What is serverless compute in Databricks?](#11-what-is-serverless-compute-in-databricks)
- [12: What is the Databricks Runtime?](#12-what-is-the-databricks-runtime)
- [13: What is Photon?](#13-what-is-photon)
- [14: What is autoscaling in a Databricks cluster?](#14-what-is-autoscaling-in-a-databricks-cluster)
- [15: What is a DataFrame?](#15-what-is-a-dataframe)
- [16: What is an RDD and how does it relate to DataFrames?](#16-what-is-an-rdd-and-how-does-it-relate-to-dataframes)
- [17: How do you read a CSV file into a DataFrame?](#17-how-do-you-read-a-csv-file-into-a-dataframe)
- [18: How do you read a table in Databricks?](#18-how-do-you-read-a-table-in-databricks)
- [19: What is a schema in Spark and how do you define one?](#19-what-is-a-schema-in-spark-and-how-do-you-define-one)
- [20: What does schema inference cost you?](#20-what-does-schema-inference-cost-you)
- [21: What does df.show() do?](#21-what-does-dfshow-do)
- [22: What does printSchema() show?](#22-what-does-printschema-show)
- [23: How do you select and rename columns?](#23-how-do-you-select-and-rename-columns)
- [24: How do you add or change a column with withColumn?](#24-how-do-you-add-or-change-a-column-with-withcolumn)
- [25: How do you filter rows?](#25-how-do-you-filter-rows)
- [26: What is the difference between a transformation and an action?](#26-what-is-the-difference-between-a-transformation-and-an-action)
- [27: What is lazy evaluation?](#27-what-is-lazy-evaluation)
- [28: What does collect() do and why is it risky?](#28-what-does-collect-do-and-why-is-it-risky)
- [29: What does count() do?](#29-what-does-count-do)
- [30: How do you write a DataFrame to a table?](#30-how-do-you-write-a-dataframe-to-a-table)
- [31: What are the save modes in Spark?](#31-what-are-the-save-modes-in-spark)
- [32: What is a temporary view?](#32-what-is-a-temporary-view)
- [33: How do you run SQL against Spark?](#33-how-do-you-run-sql-against-spark)
- [34: What does display() do in a notebook?](#34-what-does-display-do-in-a-notebook)
- [35: What is dbutils and what can you do with it?](#35-what-is-dbutils-and-what-can-you-do-with-it)
- [36: What is a Spark partition?](#36-what-is-a-spark-partition)
- [37: What is the difference between null and an empty string in Spark?](#37-what-is-the-difference-between-null-and-an-empty-string-in-spark)
- [38: How do you handle nulls with fillna and dropna?](#38-how-do-you-handle-nulls-with-fillna-and-dropna)
- [39: How do you aggregate with groupBy?](#39-how-do-you-aggregate-with-groupby)
- [40: How do you sort rows?](#40-how-do-you-sort-rows)
- [41: How do you write an inner join in Spark?](#41-how-do-you-write-an-inner-join-in-spark)
- [42: What join types does Spark support?](#42-what-join-types-does-spark-support)
- [43: Which data types do you use most often in Spark SQL?](#43-which-data-types-do-you-use-most-often-in-spark-sql)
- [44: How do you change the type of a column?](#44-how-do-you-change-the-type-of-a-column)
- [45: What is a Databricks widget?](#45-what-is-a-databricks-widget)
- [46: What does the %run magic command do?](#46-what-does-the-run-magic-command-do)
- [47: Why use %pip in a notebook?](#47-why-use-pip-in-a-notebook)
- [48: How do you remove duplicate rows?](#48-how-do-you-remove-duplicate-rows)
- [49: What is a secret scope and how do you read a secret?](#49-what-is-a-secret-scope-and-how-do-you-read-a-secret)
- [50: How do you pass data between Spark and plain Python?](#50-how-do-you-pass-data-between-spark-and-plain-python)

### Moderate Questions (51-100)

- [51: How do partitions relate to tasks and parallelism?](#51-how-do-partitions-relate-to-tasks-and-parallelism)
- [52: What is a narrow transformation?](#52-what-is-a-narrow-transformation)
- [53: What is a wide transformation?](#53-what-is-a-wide-transformation)
- [54: What is a shuffle?](#54-what-is-a-shuffle)
- [55: What does spark.sql.shuffle.partitions control?](#55-what-does-sparksqlshufflepartitions-control)
- [56: What is the difference between repartition and coalesce?](#56-what-is-the-difference-between-repartition-and-coalesce)
- [57: What is a broadcast join?](#57-what-is-a-broadcast-join)
- [58: How do you force a broadcast join?](#58-how-do-you-force-a-broadcast-join)
- [59: What is a sort-merge join?](#59-what-is-a-sort-merge-join)
- [60: What is a shuffle hash join?](#60-what-is-a-shuffle-hash-join)
- [61: What is data skew and how do you detect it?](#61-what-is-data-skew-and-how-do-you-detect-it)
- [62: How do you handle skewed joins?](#62-how-do-you-handle-skewed-joins)
- [63: What does cache() do?](#63-what-does-cache-do)
- [64: How does persist differ from cache?](#64-how-does-persist-differ-from-cache)
- [65: When should you not cache a DataFrame?](#65-when-should-you-not-cache-a-dataframe)
- [66: What does unpersist do?](#66-what-does-unpersist-do)
- [67: How does Spark choose the number of partitions when reading files?](#67-how-does-spark-choose-the-number-of-partitions-when-reading-files)
- [68: What is the small files problem?](#68-what-is-the-small-files-problem)
- [69: How do you write a Python UDF?](#69-how-do-you-write-a-python-udf)
- [70: Why are Python UDFs slower than built-in functions?](#70-why-are-python-udfs-slower-than-built-in-functions)
- [71: What is a pandas UDF?](#71-what-is-a-pandas-udf)
- [72: What is applyInPandas?](#72-what-is-applyinpandas)
- [73: What does the Arrow setting change for Python work?](#73-what-does-the-arrow-setting-change-for-python-work)
- [74: What does the Catalyst optimizer do?](#74-what-does-the-catalyst-optimizer-do)
- [75: How do you see the query plan?](#75-how-do-you-see-the-query-plan)
- [76: What is predicate pushdown?](#76-what-is-predicate-pushdown)
- [77: What is column pruning?](#77-what-is-column-pruning)
- [78: What is adaptive query execution?](#78-what-is-adaptive-query-execution)
- [79: How does AQE coalesce shuffle partitions?](#79-how-does-aqe-coalesce-shuffle-partitions)
- [80: What is Spark Connect?](#80-what-is-spark-connect)
- [81: How does Spark Connect differ from classic Spark?](#81-how-does-spark-connect-differ-from-classic-spark)
- [82: What is the Spark UI and which tabs matter most?](#82-what-is-the-spark-ui-and-which-tabs-matter-most)
- [83: How do you find the slow stage in the Spark UI?](#83-how-do-you-find-the-slow-stage-in-the-spark-ui)
- [84: What is a stage in Spark?](#84-what-is-a-stage-in-spark)
- [85: What is the difference between a job, a stage and a task?](#85-what-is-the-difference-between-a-job-a-stage-and-a-task)
- [86: How do window functions work?](#86-how-do-window-functions-work)
- [87: How do you keep only the latest row per key?](#87-how-do-you-keep-only-the-latest-row-per-key)
- [88: How do you parse JSON columns?](#88-how-do-you-parse-json-columns)
- [89: What do explode and posexplode do?](#89-what-do-explode-and-posexplode-do)
- [90: What is the difference between union and unionByName?](#90-what-is-the-difference-between-union-and-unionbyname)
- [91: What is a broadcast variable?](#91-what-is-a-broadcast-variable)
- [92: What is an accumulator?](#92-what-is-an-accumulator)
- [93: How do you write partitioned output?](#93-how-do-you-write-partitioned-output)
- [94: Which file format should you pick for Spark output?](#94-which-file-format-should-you-pick-for-spark-output)
- [95: How does autoscaling affect cost and speed?](#95-how-does-autoscaling-affect-cost-and-speed)
- [96: When does Photon help and when does it not?](#96-when-does-photon-help-and-when-does-it-not)
- [97: How does Python differ from Scala for Spark performance?](#97-how-does-python-differ-from-scala-for-spark-performance)
- [98: How do you debug a Python exception raised on an executor?](#98-how-do-you-debug-a-python-exception-raised-on-an-executor)
- [99: What is a checkpoint in Spark?](#99-what-is-a-checkpoint-in-spark)
- [100: How do you tune the number of shuffle partitions for a big job?](#100-how-do-you-tune-the-number-of-shuffle-partitions-for-a-big-job)

### Advanced Questions (101-150)

- [101: What happens between calling a DataFrame API and the executors running code?](#101-what-happens-between-calling-a-dataframe-api-and-the-executors-running-code)
- [102: How does cost-based optimization differ from rule-based optimization?](#102-how-does-cost-based-optimization-differ-from-rule-based-optimization)
- [103: How do you collect table statistics for the optimizer?](#103-how-do-you-collect-table-statistics-for-the-optimizer)
- [104: What is whole-stage code generation?](#104-what-is-whole-stage-code-generation)
- [105: How does Tungsten memory management work?](#105-how-does-tungsten-memory-management-work)
- [106: How does Spark divide executor memory?](#106-how-does-spark-divide-executor-memory)
- [107: How do you size executors?](#107-how-do-you-size-executors)
- [108: What is spark.executor.memoryOverhead and why do jobs get killed for memory?](#108-what-is-sparkexecutormemoryoverhead-and-why-do-jobs-get-killed-for-memory)
- [109: What causes an out-of-memory error on the driver?](#109-what-causes-an-out-of-memory-error-on-the-driver)
- [110: What is dynamic partition pruning?](#110-what-is-dynamic-partition-pruning)
- [111: How does AQE switch join strategies at runtime?](#111-how-does-aqe-switch-join-strategies-at-runtime)
- [112: How does AQE handle skewed joins?](#112-how-does-aqe-handle-skewed-joins)
- [113: What is the external shuffle service and why does it matter?](#113-what-is-the-external-shuffle-service-and-why-does-it-matter)
- [114: How does dynamic allocation work?](#114-how-does-dynamic-allocation-work)
- [115: How does Photon fall back to Spark?](#115-how-does-photon-fall-back-to-spark)
- [116: How does the driver schedule tasks?](#116-how-does-the-driver-schedule-tasks)
- [117: How does Spark recover from a failed partition?](#117-how-does-spark-recover-from-a-failed-partition)
- [118: Why can a Python UDF stop predicate pushdown?](#118-why-can-a-python-udf-stop-predicate-pushdown)
- [119: How do you make a UDF safe to retry?](#119-how-do-you-make-a-udf-safe-to-retry)
- [120: How do pandas UDFs reduce per-call overhead?](#120-how-do-pandas-udfs-reduce-per-call-overhead)
- [121: How does partial aggregation help a groupBy?](#121-how-does-partial-aggregation-help-a-groupby)
- [122: How do you handle a group-by on a very high-cardinality key?](#122-how-do-you-handle-a-group-by-on-a-very-high-cardinality-key)
- [123: When does a speculative task help and when does it hurt?](#123-when-does-a-speculative-task-help-and-when-does-it-hurt)
- [124: What does serialization cost in Spark?](#124-what-does-serialization-cost-in-spark)
- [125: How do you diagnose a job that slows down after data grows tenfold?](#125-how-do-you-diagnose-a-job-that-slows-down-after-data-grows-tenfold)
- [126: How do you run PySpark code from a laptop against Databricks compute?](#126-how-do-you-run-pyspark-code-from-a-laptop-against-databricks-compute)
- [127: How do you query Databricks from a Node.js application?](#127-how-do-you-query-databricks-from-a-nodejs-application)
- [128: What changed in Spark 4.0 that can break existing code?](#128-what-changed-in-spark-40-that-can-break-existing-code)
- [129: How does ANSI mode change Spark behavior?](#129-how-does-ansi-mode-change-spark-behavior)
- [130: What is the VARIANT type and when do you use it?](#130-what-is-the-variant-type-and-when-do-you-use-it)
- [131: How does mapInPandas work for batch inference?](#131-how-does-mapinpandas-work-for-batch-inference)
- [132: How do you make a Spark overwrite idempotent?](#132-how-do-you-make-a-spark-overwrite-idempotent)
- [133: How do time zones affect timestamp results in Spark?](#133-how-do-time-zones-affect-timestamp-results-in-spark)
- [134: Why does data locality matter less for cloud object storage?](#134-why-does-data-locality-matter-less-for-cloud-object-storage)
- [135: How do you read a large JSON file efficiently and handle corrupt records?](#135-how-do-you-read-a-large-json-file-efficiently-and-handle-corrupt-records)
- [136: How do you choose between serverless and classic compute for a batch job?](#136-how-do-you-choose-between-serverless-and-classic-compute-for-a-batch-job)
- [137: A job passes in dev but runs out of memory in production. How do you investigate?](#137-a-job-passes-in-dev-but-runs-out-of-memory-in-production-how-do-you-investigate)
- [138: How would you redesign a service that calls collect on a Spark result?](#138-how-would-you-redesign-a-service-that-calls-collect-on-a-spark-result)
- [139: How do you structure PySpark transformations so they are testable?](#139-how-do-you-structure-pyspark-transformations-so-they-are-testable)
- [140: How do you diagnose a window function that is slow because of one hot partition?](#140-how-do-you-diagnose-a-window-function-that-is-slow-because-of-one-hot-partition)
- [141: What is the Python Data Source API?](#141-what-is-the-python-data-source-api)
- [142: How do string collations affect joins and comparisons?](#142-how-do-string-collations-affect-joins-and-comparisons)
- [143: What is SQL scripting in Spark SQL?](#143-what-is-sql-scripting-in-spark-sql)
- [144: How do you set Spark configuration on serverless compute?](#144-how-do-you-set-spark-configuration-on-serverless-compute)
- [145: How do you migrate a Spark 3.x job to Spark 4.x on Databricks?](#145-how-do-you-migrate-a-spark-3x-job-to-spark-4x-on-databricks)
- [146: How do you profile a Spark job before optimizing it?](#146-how-do-you-profile-a-spark-job-before-optimizing-it)
- [147: How do you reprocess late-arriving records in a batch Spark job?](#147-how-do-you-reprocess-late-arriving-records-in-a-batch-spark-job)
- [148: How do you reduce the cost of a non-equi join or a cross join?](#148-how-do-you-reduce-the-cost-of-a-non-equi-join-or-a-cross-join)
- [149: How do you manage Python library dependencies for executors?](#149-how-do-you-manage-python-library-dependencies-for-executors)
- [150: When is Spark the wrong tool?](#150-when-is-spark-the-wrong-tool)

---

# Easy Questions (1-50)

## 1: What is Databricks?

Databricks is a cloud data and AI platform built on Apache Spark. It runs on AWS, Azure and Google Cloud, and it adds managed compute, notebooks, jobs, governance through Unity Catalog and a SQL engine on top of open formats. Most teams use it to run large Spark workloads without managing clusters by hand.

## 2: What is Apache Spark?

Apache Spark is an open source engine for distributed data processing. You write a query or a program, Spark splits the work into tasks, and those tasks run in parallel across a cluster of machines. It supports batch processing, SQL, streaming and machine learning through libraries that share one engine.

## 3: What is a Databricks workspace?

A workspace is the web environment where you create and organize notebooks, jobs, pipelines, dashboards, experiments and compute. Each workspace is tied to one cloud account and region, and admins control access to it. Data access and governance are handled by Unity Catalog, which sits across workspaces.

## 4: What is a Databricks notebook?

A notebook is a document made of cells. Each cell holds code, Markdown or a SQL query, and you run cells one at a time or all together while you attach the notebook to compute. Notebooks keep results inline, which makes them good for exploration and for simple scheduled jobs.

## 5: Which languages can you use in a Databricks notebook?

A notebook has a default language, and you can run cells in other languages with magic commands. The main ones are Python, SQL, Scala and R. For example, a cell that starts with `%sql` runs SQL even if the notebook default is Python.

```sql
%sql
SELECT current_date() AS today;
```

## 6: What is the Spark driver?

The driver is the process that runs your main program, builds the query plan and schedules tasks on the executors. It also holds the SparkSession and collects results that you ask it to return. A single driver handles coordination, so large amounts of data should not flow through it.

## 7: What are Spark executors?

Executors are worker processes on the cluster nodes. Each one runs tasks in parallel using its CPU cores and memory, and it can cache data for later stages. The number of executors and the cores per executor set how much work can run at the same time.

## 8: What is a SparkSession?

A SparkSession is the entry point to Spark SQL and the DataFrame API. In a Databricks notebook it already exists as the variable `spark`, so you do not create it yourself. In a standalone Python program you build one with `SparkSession.builder`.

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("demo").getOrCreate()
```

## 9: When do you use an all-purpose cluster?

All-purpose compute is for interactive work: notebooks, exploration and ad hoc debugging. Several users can attach notebooks to the same cluster. It costs more per hour than job compute, so production pipelines should not run on it.

## 10: What is job compute?

Job compute is a cluster that Databricks creates when a job starts and removes when the job finishes. It is cheaper than all-purpose compute, and each run gets a clean environment. Scheduled production workloads normally use it.

## 11: What is serverless compute in Databricks?

Serverless compute is compute that Databricks manages for you. You do not choose instance types, and it starts quickly and scales with the workload. Notebooks and jobs use serverless compute through environment versions, which pin the client and Spark behavior so code keeps working across upgrades.

## 12: What is the Databricks Runtime?

The Databricks Runtime is the set of libraries and the Spark build that Databricks packages for each cluster. It includes Apache Spark, Delta Lake, Python, Java and many common libraries, all tested together. You pick a runtime version when you create classic compute, and LTS versions get a longer support window.

## 13: What is Photon?

Photon is the native vectorized query engine that Databricks ships. It runs parts of SQL and DataFrame work in C++ instead of the JVM, which speeds up many scans, joins and aggregations. Spark still plans the query, and Photon executes the parts it supports.

## 14: What is autoscaling in a Databricks cluster?

Autoscaling lets a cluster add workers when tasks are waiting and remove them when they sit idle. You set a minimum and a maximum number of workers. It saves cost on variable workloads, but a slow scale-up can add latency to the first stages of a job.

## 15: What is a DataFrame?

A DataFrame is a distributed table with named columns and a schema. It is the main API in Spark, available in Python, Scala, Java and R. DataFrame operations are planned by the Catalyst optimizer, so they usually run faster than the equivalent low-level RDD code.

## 16: What is an RDD and how does it relate to DataFrames?

An RDD, or Resilient Distributed Dataset, is the low-level Spark abstraction: a partitioned collection of objects with no schema. DataFrames are built on RDD-like execution but add a schema and an optimizer. Most new code should use DataFrames and SQL, and reach for RDDs only for unusual low-level control.

## 17: How do you read a CSV file into a DataFrame?

Use `spark.read` with options for the header and the schema. Setting `inferSchema` makes Spark scan the file to guess types, which is convenient but costs an extra pass. A fixed schema is faster and safer.

```python
df = (
    spark.read
    .option("header", "true")
    .option("inferSchema", "true")
    .csv("/Volumes/main/sales/raw/orders.csv")
)
```

## 18: How do you read a table in Databricks?

Use `spark.read.table` with the table name, or a plain `SELECT` in SQL. The name is usually a three-part name such as `catalog.schema.table`. Reading by name lets the optimizer use table metadata and statistics.

```python
orders = spark.read.table("main.sales.orders")
```

```sql
SELECT * FROM main.sales.orders LIMIT 10;
```

## 19: What is a schema in Spark and how do you define one?

A schema describes the column names, types and nullability of a DataFrame. You define one with `StructType` and `StructField`. A schema you write yourself avoids the cost of inference and catches type mistakes early.

```python
from pyspark.sql.types import StructType, StructField, StringType, DoubleType

schema = StructType([
    StructField("order_id", StringType(), False),
    StructField("amount", DoubleType(), True),
])
```

## 20: What does schema inference cost you?

Inference reads sample data to decide the types, and for text formats such as CSV and JSON that can mean a full scan of the input. It can also guess wrong, for example reading a numeric ID as an integer and dropping leading zeros. For production jobs, define the schema explicitly.

## 21: What does df.show() do?

`show()` prints the first rows of a DataFrame as text, 20 by default. It is an action, so Spark runs the plan to get those rows. In a notebook, `display(df)` is usually better because it renders an interactive table.

## 22: What does printSchema() show?

`printSchema()` prints the column names, data types and nullability as a tree. It reads only the schema, not the data, so it is cheap. Use it to check the result of a read or a transformation before you go further.

## 23: How do you select and rename columns?

Use `select` with column names or `col` expressions, and `alias` or `withColumnRenamed` to rename. `select` returns a new DataFrame with only the columns you list. Prefer `select` over dropping many columns one by one.

```python
from pyspark.sql import functions as F

clean = df.select(
    F.col("order_id"),
    F.col("amount").alias("order_amount"),
)
```

## 24: How do you add or change a column with withColumn?

`withColumn` adds a column or replaces one with the same name. The new value is an expression built from existing columns and functions. Chaining many `withColumn` calls is fine for a few columns, but `select` with several expressions is cleaner for many.

```python
df2 = df.withColumn("amount_with_tax", F.col("amount") * 1.2)
```

## 25: How do you filter rows?

Use `filter` or its alias `where` with a boolean column expression. Conditions combine with `&` and `|` in Python, with parentheses around each comparison. Filters push down to the data source when the source supports it, which means less data is read.

```python
recent = df.filter((F.col("amount") > 100) & (F.col("status") == "paid"))
```

## 26: What is the difference between a transformation and an action?

A transformation builds a new DataFrame from an existing one, such as `select`, `filter` or `join`, and Spark only records it in the plan. An action triggers the computation and returns a result or writes output, such as `count`, `collect` or `write`. Transformations are lazy and actions are eager.

## 27: What is lazy evaluation?

Lazy evaluation means Spark waits until an action runs before it executes anything. Until then it builds a logical plan, which lets the optimizer merge filters, prune columns and reorder work. You can chain many transformations without any cost until you call an action.

## 28: What does collect() do and why is it risky?

`collect()` brings every row of the DataFrame back to the driver as a list. On a large table this can exhaust the driver memory and crash the job. Use `limit`, `take`, `show` or a write to storage instead, and keep `collect` for small results.

## 29: What does count() do?

`count()` is an action that returns the number of rows. Spark has to run the whole plan to get the number, so it can be slow on large inputs. Avoid calling it only to check whether a DataFrame is empty. Use `df.isEmpty()` or `df.limit(1).count()` for that.

## 30: How do you write a DataFrame to a table?

Use `df.write` with a save mode, then `saveAsTable` for a table name or `save` for a path. In Databricks the most common form writes a managed table in Unity Catalog. The write runs when you call it, so it is an action.

```python
(
    df.write
    .mode("overwrite")
    .saveAsTable("main.sales.orders_clean")
)
```

## 31: What are the save modes in Spark?

The save modes are `append`, `overwrite`, `ignore` and `errorifexists`. `errorifexists` is the default and fails if the target exists. `overwrite` replaces existing data, and `ignore` quietly skips the write when the target exists.

## 32: What is a temporary view?

A temporary view gives a DataFrame a name that SQL can query within the current session. `createOrReplaceTempView` creates it, and the view disappears when the session ends. It does not copy data, so it only stores the plan.

```python
df.createOrReplaceTempView("orders_tmp")
spark.sql("SELECT COUNT(*) FROM orders_tmp").show()
```

## 33: How do you run SQL against Spark?

Call `spark.sql` with a query string. The result is a DataFrame, so you can keep chaining DataFrame operations afterward. SQL and the DataFrame API compile to the same plan, so performance is the same for equivalent queries.

## 34: What does display() do in a notebook?

`display(df)` renders a DataFrame as an interactive table, with sorting, column statistics and charts. It runs a limited number of rows for the preview rather than the full data. It is meant for notebooks, not for production code.

## 35: What is dbutils and what can you do with it?

`dbutils` is a utility object available in Databricks notebooks. It offers helpers for files (`dbutils.fs`), notebook parameters (`dbutils.widgets`), secrets (`dbutils.secrets`) and running other notebooks (`dbutils.notebook`). Use it in notebooks and jobs, and avoid relying on it in plain Python packages.

```python
files = dbutils.fs.ls("/Volumes/main/sales/raw/")
```

## 36: What is a Spark partition?

A partition is a chunk of a DataFrame that one task processes. Spark splits data into partitions when it reads files, and it creates new partitions after a shuffle. The number of partitions controls how much parallelism is possible.

## 37: What is the difference between null and an empty string in Spark?

`null` means no value, while an empty string is a real value with zero characters. Comparisons with `null` return `null`, not `false`, so `filter` drops those rows. Test for missing values with `isNull` and for empty text with a separate condition.

```python
df.filter(F.col("email").isNull() | (F.col("email") == ""))
```

## 38: How do you handle nulls with fillna and dropna?

`fillna` replaces nulls with a value you provide, optionally per column. `dropna` removes rows that contain nulls, with options to require all or any columns to be null. The `df.na` accessor exposes both.

```python
clean = df.na.fill({"amount": 0.0, "country": "unknown"}).na.drop(subset=["order_id"])
```

## 39: How do you aggregate with groupBy?

Call `groupBy` with one or more keys, then `agg` with aggregate functions such as `sum`, `count`, `avg` or `max`. Each group produces one output row. Grouping causes a shuffle, so it is one of the more expensive operations.

```python
daily = (
    df.groupBy("order_date")
    .agg(F.sum("amount").alias("revenue"), F.count("*").alias("orders"))
)
```

## 40: How do you sort rows?

Use `orderBy` or `sort` with column expressions, and add `.desc()` or `.asc()` per column. Sorting a large DataFrame requires a global shuffle, so only sort when the output needs an order. Sorting inside a window is usually enough for ranking.

```python
top = df.orderBy(F.col("amount").desc())
```

## 41: How do you write an inner join in Spark?

Call `join` with the other DataFrame, the join condition and the join type. The default type is `inner`, which keeps only rows with matches on both sides. Use explicit column conditions when the key names differ.

```python
joined = orders.join(customers, orders.customer_id == customers.id, "inner")
```

## 42: What join types does Spark support?

The common types are `inner`, `left` (left outer), `right`, `full` (full outer), `left_semi` and `left_anti`. Semi joins keep left rows that have a match, and anti joins keep left rows that do not. Choosing the right type decides which rows survive, so check nulls after outer joins.

## 43: Which data types do you use most often in Spark SQL?

The most common types are `string`, `int`, `bigint`, `double`, `decimal(p,s)`, `boolean`, `date`, `timestamp`, `array`, `map` and `struct`. Money usually belongs in `decimal`, not `double`, because binary floating point cannot store most decimal fractions exactly. Timestamps carry a time zone interpretation that depends on session settings.

## 44: How do you change the type of a column?

Use `cast` on a column, or the SQL `CAST` function. A cast that fails returns `null` in the default non-ANSI mode, and raises an error when ANSI mode is on. Check the output after a cast rather than trusting it.

```python
df = df.withColumn("amount", F.col("amount").cast("decimal(12,2)"))
```

## 45: What is a Databricks widget?

A widget is an input control at the top of a notebook, such as a text box or dropdown. You create it with `dbutils.widgets` and read its value in code. Jobs can pass values to widgets through parameters, which makes one notebook reusable.

```python
dbutils.widgets.text("run_date", "2026-12-16")
run_date = dbutils.widgets.get("run_date")
```

## 46: What does the %run magic command do?

`%run` executes another notebook inside the current one, so its functions and variables become available. It is good for sharing helper code between notebooks. For a separate result or a return value, use `dbutils.notebook.run` instead.

## 47: Why use %pip in a notebook?

`%pip install` installs Python packages into the environment of the notebook session. It keeps package versions tied to that notebook instead of the whole cluster. Run it in the first cell, and restart the Python process afterward if the package was already loaded.

## 48: How do you remove duplicate rows?

Use `distinct()` to remove rows that are identical across all columns, or `dropDuplicates` with a subset of key columns to keep one row per key. Which row survives with `dropDuplicates` is not guaranteed, so use a window function when you need the latest row.

```python
unique_orders = df.dropDuplicates(["order_id"])
```

## 49: What is a secret scope and how do you read a secret?

A secret scope is a named store for credentials, kept apart from notebook code. You read a value with `dbutils.secrets.get` and the scope and key names. Secret values are redacted in notebook output, so they are not shown in plain text.

```python
token = dbutils.secrets.get(scope="etl", key="api-token")
```

## 50: How do you pass data between Spark and plain Python?

Use `toPandas()` to bring a small DataFrame into a pandas DataFrame on the driver. Use `spark.createDataFrame` to go back. Both move all rows through the driver, so use them only for small data, and enable Arrow with `spark.sql.execution.arrow.pyspark.enabled` for faster conversion.

# Moderate Questions (51-100)

## 51: How do partitions relate to tasks and parallelism?

Each partition is processed by one task, and a task runs on one executor core. If a stage has 200 partitions and the cluster has 50 cores, Spark runs them in about four waves. Too few partitions leaves cores idle, and too many adds scheduling overhead.

## 52: What is a narrow transformation?

A narrow transformation computes each output partition from one input partition, so no data moves between executors. Examples are `select`, `filter`, `withColumn` and `map`. Narrow transformations are cheap, and Spark can chain them into one stage.

## 53: What is a wide transformation?

A wide transformation needs rows from many input partitions to produce one output partition. Examples are `groupBy`, `join` on non-broadcast tables, `distinct` and `orderBy`. Wide transformations force a shuffle, which splits a stage boundary and writes data to disk and over the network.

## 54: What is a shuffle?

A shuffle redistributes rows across the cluster so that rows with the same key land in the same partition. Each map task writes its output to local shuffle files, and reduce tasks fetch the blocks they need. Shuffles are usually the main cost of a slow Spark job.

## 55: What does spark.sql.shuffle.partitions control?

It sets the number of partitions produced by a shuffle in SQL and DataFrame operations. The default is 200. Too few partitions makes each task large and prone to spills, and too many makes many tiny tasks. With adaptive query execution enabled, Spark can merge small shuffle partitions at runtime.

## 56: What is the difference between repartition and coalesce?

`repartition(n)` does a full shuffle and produces n evenly sized partitions. `coalesce(n)` only merges existing partitions without a shuffle, so it is cheaper but can produce uneven sizes. Use `coalesce` to reduce partitions before a write, and `repartition` when you need to fix skew or raise the partition count.

```python
df.repartition(64, "country").write.mode("overwrite").parquet("/Volumes/main/sales/staging/orders")
```

## 57: What is a broadcast join?

A broadcast join sends a small table to every executor so each task can join locally, with no shuffle of the large table. Spark chooses it automatically when one side is below `spark.sql.autoBroadcastJoinThreshold`, which defaults to 10 MB. It is the fastest join when one side fits in memory.

## 58: How do you force a broadcast join?

Wrap the small DataFrame with the `broadcast` function, or add a `/*+ BROADCAST(t) */` hint in SQL. Use this when you know the table is small but Spark estimates it as large, for example after a filter that statistics do not capture.

```python
from pyspark.sql.functions import broadcast

result = big.join(broadcast(dim_country), "country_code")
```

```sql
SELECT /*+ BROADCAST(c) */ o.*, c.name
FROM orders o JOIN countries c ON o.country_code = c.code;
```

## 59: What is a sort-merge join?

A sort-merge join shuffles both sides by the join key, sorts each partition, then merges matching rows. It handles any size of input, so it is the default for large-to-large joins. Its main costs are the shuffle and the sort.

## 60: What is a shuffle hash join?

A shuffle hash join shuffles both sides by key and builds a hash table from the smaller side in each partition. It avoids the sort that sort-merge needs, but it can run out of memory if one partition is large. Spark picks it under certain size conditions and when `spark.sql.join.preferSortMergeJoin` is false.

## 61: What is data skew and how do you detect it?

Data skew means a few keys hold far more rows than the rest, so one task does most of the work. In the Spark UI, a stage with one task that runs much longer than the median, or has far more shuffle read, shows skew. You can also count rows per key with `groupBy` to confirm it.

```python
df.groupBy("customer_id").count().orderBy(F.desc("count")).show(10)
```

## 62: How do you handle skewed joins?

With adaptive query execution, Spark can split oversized partitions of a skewed join at runtime, so the skew join optimization is on by default. Manually, you can salt the hot key: add a random suffix to the large side, replicate the other side across the suffixes, join, then drop the salt. Broadcasting the smaller side also avoids the skew when it fits.

## 63: What does cache() do?

`cache()` marks a DataFrame so that Spark keeps its partitions in memory after the first time they are computed. Later actions reuse the cached data instead of recomputing the lineage. The cache is filled lazily, so it only helps after an action has run.

## 64: How does persist differ from cache?

`cache()` is shorthand for `persist()` with the default storage level. `persist` takes a storage level, such as `MEMORY_AND_DISK`, `DISK_ONLY` or `MEMORY_ONLY_SER`, so you control where the data lives. Use `persist` when the data does not fit in memory and you still want to avoid recomputation.

```python
from pyspark import StorageLevel

enriched = df.join(dim, "id").persist(StorageLevel.MEMORY_AND_DISK)
enriched.count()
```

## 65: When should you not cache a DataFrame?

Do not cache data that you use only once, because caching adds memory use and a write to the cache with no benefit. Avoid caching very large DataFrames that do not fit, since that forces evictions. Cache after expensive steps that several downstream actions need.

## 66: What does unpersist do?

`unpersist()` removes a DataFrame from the cache and frees its memory and disk blocks. Call it when you are done with a reused DataFrame, especially in long notebooks. Passing `blocking=True` waits until the blocks are removed.

## 67: How does Spark choose the number of partitions when reading files?

Spark groups file splits into partitions up to `spark.sql.files.maxPartitionBytes`, which defaults to 128 MB, and adds an open cost for each file. Many small files therefore produce many small partitions. Compacting input files or repartitioning after the read can fix a bad layout.

## 68: What is the small files problem?

Writing many small files makes later reads slow, because each file adds metadata work and a task of its own. It often comes from streaming micro-batches or from writing one file per partition value. Fix it by coalescing before the write, or by running a table maintenance command such as `OPTIMIZE` on Delta tables.

## 69: How do you write a Python UDF?

Wrap a Python function with `udf` and a return type, then use it in `select` or `withColumn`. The function runs once per row in a Python worker process. Declare the return type explicitly, because the default is string.

```python
from pyspark.sql.functions import udf
from pyspark.sql.types import IntegerType

@udf(returnType=IntegerType())
def word_count(text):
    return len(text.split()) if text else 0

df.withColumn("words", word_count("comment"))
```

## 70: Why are Python UDFs slower than built-in functions?

Each row has to move from the JVM to a Python process, get serialized and be deserialized, and the Python code runs one row at a time. Built-in functions run inside the JVM or in Photon, and the optimizer can see through them. Use built-in functions first and fall back to UDFs only when none fits.

## 71: What is a pandas UDF?

A pandas UDF, also called a vectorized UDF, processes whole batches of rows as pandas Series or DataFrames. Data moves through Apache Arrow, which is much faster than row-by-row UDFs. The main forms are Series to Series, iterator of Series, and grouped map variants.

```python
import pandas as pd
from pyspark.sql.functions import pandas_udf

@pandas_udf("double")
def fahrenheit(c: pd.Series) -> pd.Series:
    return c * 9 / 5 + 32

df.select(fahrenheit("temp_c").alias("temp_f"))
```

## 72: What is applyInPandas?

`groupBy(...).applyInPandas` runs a Python function once per group, where the function receives a pandas DataFrame with all rows of that group and returns a pandas DataFrame. It is useful for per-group models or custom logic. Each group must fit in executor memory, so very large groups can fail.

## 73: What does the Arrow setting change for Python work?

Setting `spark.sql.execution.arrow.pyspark.enabled` makes `toPandas` and `createDataFrame` use Arrow for the transfer. Pandas UDFs always use Arrow. Arrow stores columns in a binary format both sides understand, so the conversion avoids per-value pickling.

## 74: What does the Catalyst optimizer do?

Catalyst is the rule-based and cost-based optimizer inside Spark SQL. It takes the parsed query, resolves names and types, applies optimization rules such as predicate pushdown and constant folding, then picks a physical plan. You can see its work in the query plans it produces.

## 75: How do you see the query plan?

Call `explain()` on a DataFrame to print the physical plan. Use `explain("formatted")` for a readable layout with per-node details, and `explain("cost")` or `explain("extended")` for more stages of the plan. In SQL, `EXPLAIN` takes the same modes.

```python
df.filter(F.col("amount") > 100).select("order_id").explain("formatted")
```

## 76: What is predicate pushdown?

Predicate pushdown moves filters as close to the data source as possible, so the reader skips row groups or files that cannot match. For Parquet and other columnar formats, this uses min and max statistics and partition values. Filters on partition columns prune whole directories.

## 77: What is column pruning?

Column pruning removes columns that a query does not use, so the reader fetches only the needed columns from columnar files. It is automatic when the query reads a few columns out of many. Selecting `*` and dropping columns later can prevent some of this, so select what you need early.

## 78: What is adaptive query execution?

Adaptive query execution, or AQE, re-optimizes a query while it runs using statistics collected at each stage boundary. It is enabled by default in current Spark and Databricks Runtime versions. It can change the number of shuffle partitions, switch a sort-merge join to a broadcast join and split skewed partitions.

## 79: How does AQE coalesce shuffle partitions?

After a shuffle, AQE looks at the real size of each partition and merges small adjacent partitions up to an advisory size. This removes the need to guess `spark.sql.shuffle.partitions` exactly. You still set an initial value, and AQE shrinks it when the data is small.

## 80: What is Spark Connect?

Spark Connect is a client-server architecture for Spark. The client sends an unresolved logical plan over gRPC to a Spark server, and the server runs it and returns results. Clients can be thin, so they do not need the full Spark JVM or driver on the same machine.

## 81: How does Spark Connect differ from classic Spark?

In classic Spark, the client process is the driver, so user code runs inside the Spark JVM with full access to internals. With Spark Connect, the driver lives on the server, and the client only builds plans. Spark Connect limits access to some internal APIs, which makes upgrades and multi-language clients easier.

## 82: What is the Spark UI and which tabs matter most?

The Spark UI is the web interface for a running or finished application. The Jobs and Stages tabs show task timing and shuffle sizes, the SQL tab shows query plans with metrics, and the Executors tab shows memory and GC. The SQL and Stages tabs are where most performance problems show up first.

## 83: How do you find the slow stage in the Spark UI?

Open the Stages tab, sort by duration, and look for a stage with long tasks or one straggler task. Then check its shuffle read, shuffle write and spill columns. The SQL tab links each stage to its query node, which tells you which operator caused it.

## 84: What is a stage in Spark?

A stage is a set of tasks that can run without a shuffle between them. Spark splits a job into stages at each wide transformation. Each stage runs one task per partition, so the number of stages and their partitions shape the job's time.

## 85: What is the difference between a job, a stage and a task?

A job is created by one action, such as `count` or `write`. A job is split into stages at shuffle boundaries, and each stage runs one task per partition. Tasks are the smallest unit, and each one runs on one core of one executor.

## 86: How do window functions work?

A window function computes a value for each row using a set of related rows, called the window, without collapsing them as `groupBy` does. You define the window with `partitionBy`, an ordering, and optionally a frame. It is a common way to rank rows or compare a row with its neighbors.

```python
from pyspark.sql import Window

w = Window.partitionBy("customer_id").orderBy("order_ts")
df.withColumn("prev_amount", F.lag("amount").over(w))
```

## 87: How do you keep only the latest row per key?

Use `row_number` over a window partitioned by the key and ordered by the timestamp descending, then filter to row 1. This is deterministic, unlike `dropDuplicates`, which keeps an arbitrary row. It usually causes a shuffle by key.

```python
from pyspark.sql import Window

w = Window.partitionBy("order_id").orderBy(F.col("updated_at").desc())
latest = (
    df.withColumn("rn", F.row_number().over(w))
    .filter("rn = 1")
    .drop("rn")
)
```

## 88: How do you parse JSON columns?

Use `from_json` with an explicit schema to turn a JSON string column into a struct. Without a schema, the nested data stays a string. In SQL, `from_json` works the same way.

```python
from pyspark.sql.types import StructType, StructField, StringType, IntegerType

item_schema = StructType([
    StructField("sku", StringType()),
    StructField("qty", IntegerType()),
])
parsed = df.withColumn("payload", F.from_json("raw", item_schema))
```

## 89: What do explode and posexplode do?

`explode` turns an array or map column into one row per element, and `posexplode` also adds the element position. Rows with a null or empty array disappear with `explode`, so use `explode_outer` if you need to keep them. These functions are the usual way to flatten nested data.

## 90: What is the difference between union and unionByName?

`union` stacks two DataFrames by column position, so the column order must match. `unionByName` matches columns by name, and `allowMissingColumns=True` fills missing columns with nulls. Prefer `unionByName` when the sources may have different column order.

## 91: What is a broadcast variable?

A broadcast variable is a read-only value that Spark sends once to each executor, instead of with every task. It is useful for lookup tables used inside RDD functions or UDFs. For DataFrame joins, the `broadcast` function does the same job for you.

```python
lookup = spark.sparkContext.broadcast({"US": "United States", "DE": "Germany"})
```

## 92: What is an accumulator?

An accumulator is a write-only counter that tasks can add to, and the driver reads the total. It is meant for metrics such as counting bad records. Spark can run a task twice, for example after a failure, so accumulator values updated inside transformations may be counted more than once. Use them for logging only.

## 93: How do you write partitioned output?

Pass column names to `partitionBy` on the writer, which creates one folder per distinct value. Choose columns with moderate cardinality, such as a date. A high-cardinality column creates many small files and slows later reads.

```python
(
    df.write
    .partitionBy("order_date")
    .mode("append")
    .parquet("/Volumes/main/sales/curated/orders")
)
```

## 94: Which file format should you pick for Spark output?

For analytics, use a columnar format such as Parquet or a table format built on it, such as Delta Lake. CSV and JSON are fine for exchange but they are slow to read and do not carry types. Columnar formats let Spark prune columns and push down filters.

## 95: How does autoscaling affect cost and speed?

Autoscaling reduces cost when the load varies, but a cluster that scales up slowly can make short jobs slower. Set the minimum to a value that handles the first stages, and the maximum to a level the budget allows. For a known steady load, a fixed size is often cheaper and more predictable.

## 96: When does Photon help and when does it not?

Photon helps most with scans, joins, aggregations and SQL-heavy ETL on large data. It helps less with workloads dominated by Python UDFs, RDD code or small jobs where startup time matters. Check the Spark UI for Photon operators in the plan to see what ran natively.

## 97: How does Python differ from Scala for Spark performance?

Built-in DataFrame and SQL code runs the same plan in both languages, so performance is close. Python UDFs and RDD functions are much slower than Scala equivalents because data crosses into Python. Pick Python for productivity, and use built-in functions or pandas UDFs to keep the work in the JVM.

## 98: How do you debug a Python exception raised on an executor?

Open the failed task in the Spark UI and read its stack trace, which points to the line in your code. Reproduce the issue on a small sample with `limit` or `take`, so the error appears on the driver. Add the failing row's key to the error message so you can find the bad input.

## 99: What is a checkpoint in Spark?

A checkpoint writes a DataFrame or RDD to reliable storage and cuts its lineage, so a later failure does not recompute everything from the start. `df.checkpoint()` writes to the checkpoint directory, and `localCheckpoint()` stores the data on executors instead. Use it to shorten very long lineages in iterative code.

## 100: How do you tune the number of shuffle partitions for a big job?

Start from data size: aim for partitions of roughly 128 MB to 256 MB after the shuffle. Check the shuffle write size of the wide stage in the Spark UI and divide it by the target size. Keep AQE on so Spark can merge partitions, and set a fixed value only when AQE cannot help.

# Advanced Questions (101-150)

## 101: What happens between calling a DataFrame API and the executors running code?

Spark parses the API calls into an unresolved logical plan, resolves names and types against the catalog, and applies optimizer rules to get an optimized logical plan. The planner then picks physical operators, producing a physical plan. The scheduler splits that plan into stages and tasks, and executors run the tasks.

## 102: How does cost-based optimization differ from rule-based optimization?

Rule-based rules always apply the same transformation, such as pushing a filter down. Cost-based optimization compares alternatives using estimated row counts and sizes, such as the join order or the join strategy. Its estimates depend on table statistics, so stale or missing statistics lead to poor plans.

## 103: How do you collect table statistics for the optimizer?

Run `ANALYZE TABLE` with `COMPUTE STATISTICS` for the table, and add `FOR ALL COLUMNS` to gather column-level statistics. Column statistics help join ordering and filter selectivity. Recollect them after large data changes, because the optimizer does not update them on its own.

```sql
ANALYZE TABLE main.sales.orders COMPUTE STATISTICS FOR ALL COLUMNS;
```

## 104: What is whole-stage code generation?

Whole-stage code generation fuses a chain of operators in one stage into a single generated Java function. It removes virtual calls and intermediate row objects between operators, which speeds up CPU-bound stages. You can see it in plans as operators marked with a star and a stage number.

## 105: How does Tungsten memory management work?

Tungsten stores rows in a compact binary format, often in off-heap memory, and it works on raw bytes instead of Java objects. This cuts garbage collection pressure and object overhead. Operators such as sort and hash aggregate use it directly to manage their memory.

## 106: How does Spark divide executor memory?

The unified memory region is shared between execution memory, used for shuffles, joins, sorts and aggregations, and storage memory, used for cached data. Either side can borrow from the other when it is idle, and execution can evict cached blocks when it needs room. Reserved memory and user memory sit outside that region.

## 107: How do you size executors?

Pick a core count per executor that keeps the I/O and parallelism balanced, often 4 to 5 cores. Divide the node memory by the number of executors per node, leaving room for the operating system and overhead. Sizing too large a heap can make garbage collection pauses longer.

## 108: What is spark.executor.memoryOverhead and why do jobs get killed for memory?

The overhead is memory outside the JVM heap, used for Python workers, off-heap buffers, thread stacks and native libraries. When it is too small, the cluster manager kills the executor for exceeding its container limit, which Spark reports as a lost executor rather than an out-of-memory error. Raise the overhead when PySpark or native code uses a lot of memory.

## 109: What causes an out-of-memory error on the driver?

The usual causes are `collect` or `toPandas` on a large DataFrame, broadcasting a table that is too big, and a large number of task results returned to the driver. Fix them by writing results to storage, reducing the broadcast threshold, and keeping only aggregated data on the driver. Increasing driver memory only buys time.

## 110: What is dynamic partition pruning?

Dynamic partition pruning uses the result of one side of a join at runtime to skip partitions on the other side. A typical case is a fact table partitioned by date joined with a filtered dimension table, where only the matching dates are read. It applies when the join key is a partition column and the filter side is selective.

## 111: How does AQE switch join strategies at runtime?

At a shuffle boundary, AQE knows the real size of the inputs. If one side is now below the broadcast threshold, it converts a sort-merge join into a broadcast hash join and avoids shuffling the larger side. The initial plan is only a starting point.

## 112: How does AQE handle skewed joins?

AQE detects partitions that are much larger than the median in a sort-merge join. It splits them into smaller sub-partitions and replicates the matching partitions from the other side. The thresholds are set by `spark.sql.adaptive.skewJoin.skewedPartitionFactor` and `spark.sql.adaptive.skewJoin.skewedPartitionThresholdInBytes`.

## 113: What is the external shuffle service and why does it matter?

The external shuffle service keeps shuffle files served from a separate process on each node. When an executor is removed, its shuffle files stay available to other executors. It is required for dynamic allocation, because releasing an executor would otherwise lose its shuffle output.

## 114: How does dynamic allocation work?

Dynamic allocation adds executors when tasks are pending for a while and removes executors that are idle for a set time. It is controlled by `spark.dynamicAllocation.enabled` and minimum and maximum executor counts. Executors that hold cached data need extra care, since removing them can force recomputation unless their data is kept.

## 115: How does Photon fall back to Spark?

Photon supports a set of operators and expressions. When a part of a query is not supported, that part runs on Spark's JVM code, and Photon handles the rest in the same plan. Results stay correct. You can see which operators ran natively in the query plan and the SQL tab of the Spark UI.

## 116: How does the driver schedule tasks?

The DAG scheduler turns a job into stages, tracks which stages depend on which, and submits ready stages. The task scheduler sends individual tasks to executors based on data locality and available cores. Failed tasks are retried, and a failed stage can be resubmitted from its shuffle output.

## 117: How does Spark recover from a failed partition?

Spark keeps a lineage graph of how each RDD or DataFrame was built. If a partition is lost, Spark recomputes it from its parents, and it uses shuffle files or cached blocks where they still exist. Long lineages make recovery slow, which is why checkpoints exist.

## 118: Why can a Python UDF stop predicate pushdown?

The optimizer cannot look inside a Python function, so it cannot tell which rows the filter would keep. A filter placed after a UDF runs after the reader has already produced the rows, and pushing it down would change the logic. Move the filter above the UDF when its condition does not depend on the UDF output.

## 119: How do you make a UDF safe to retry?

Spark can run a task more than once, and speculative execution can run a copy of a slow task. A UDF should be a pure function of its input, without writes or calls with side effects. If it must call an external API, make the call idempotent and cache the results.

## 120: How do pandas UDFs reduce per-call overhead?

Pandas UDFs receive a batch of rows at once, so the Python function is called per batch rather than per row. Expensive setup such as loading a model can be done once per batch. The iterator form takes an iterator of batches for one partition, so setup such as loading a model runs once per partition rather than once per batch.

```python
import pandas as pd
from typing import Iterator
from pyspark.sql.functions import pandas_udf

@pandas_udf("double")
def score(batches: Iterator[pd.Series]) -> Iterator[pd.Series]:
    model = load_model()  # runs once per partition
    for batch in batches:
        yield pd.Series(model.predict(batch.values))
```

## 121: How does partial aggregation help a groupBy?

Spark runs a partial aggregate on each partition before the shuffle, so each map task sends one row per key instead of every input row. This is the map-side combine, and it is applied automatically for aggregates such as `sum` and `count`. It helps less when almost every key is unique.

## 122: How do you handle a group-by on a very high-cardinality key?

Use approximate functions such as `approx_count_distinct` when an exact count is not required. Check for skew in the largest keys and handle them separately. Write the results to a table partitioned by something coarser when downstream queries do not need per-key partitions.

## 123: When does a speculative task help and when does it hurt?

Speculative execution starts a second copy of a slow task on another executor and keeps the first copy to finish. It helps when a node is slow for hardware reasons. It hurts when the task has side effects, such as writing to an external system, or when the slowness comes from data skew, because the copy is just as slow.

## 124: What does serialization cost in Spark?

Data passed between the JVM and Python, or sent in shuffles, is serialized, and that work adds CPU time. Arrow reduces the cost for Python transfers, and the internal binary row format reduces it for JVM operators. Passing large Python objects in closures or UDF arguments adds cost that the plan does not show.

## 125: How do you diagnose a job that slows down after data grows tenfold?

Compare the stage metrics between a small and a large run: shuffle read and write, spill, and max versus median task time. A join that switched to a sort-merge join at the larger size, or a skewed key that grew faster than the rest, is the usual cause. Check the plan at both sizes and the table statistics, then fix the join strategy or the skew.

## 126: How do you run PySpark code from a laptop against Databricks compute?

Databricks Connect lets a local Python process build Spark plans and run them on remote Databricks compute. It is built on Spark Connect, so the local code only sends plans and gets results back. Configure the workspace host and authentication in your environment, then create the session.

```python
from databricks.connect import DatabricksSession

spark = DatabricksSession.builder.getOrCreate()
spark.range(5).show()
```

## 127: How do you query Databricks from a Node.js application?

Node.js apps usually query a SQL warehouse with the Databricks SQL driver instead of Spark. The driver opens a session, runs a statement and fetches the rows. Keep the host, HTTP path and token in environment variables, not in code.

```js
const { DBSQLClient } = require("@databricks/sql");

async function main() {
  const client = new DBSQLClient();
  await client.connect({
    host: process.env.DATABRICKS_SERVER_HOSTNAME,
    path: process.env.DATABRICKS_HTTP_PATH,
    token: process.env.DATABRICKS_TOKEN,
  });

  const session = await client.openSession();
  const op = await session.executeStatement("SELECT 1 AS one", {
    runAsync: true,
  });
  const rows = await op.fetchAll();
  console.log(rows);

  await op.close();
  await session.close();
  await client.close();
}

main().catch(console.error);
```

## 128: What changed in Spark 4.0 that can break existing code?

The most visible change is that ANSI SQL mode is on by default, so invalid casts and overflows raise errors instead of returning nulls or wrapping. Other changes include stricter handling of some legacy behaviors and removal of deprecated APIs. Read the migration guide for your runtime before upgrading, and test with a sample of real queries.

## 129: How does ANSI mode change Spark behavior?

With `spark.sql.ansi.enabled` set to true, Spark follows the ANSI SQL standard: an invalid cast, an arithmetic overflow or an out-of-bounds array index raises an error. Without it, Spark returns null or wraps around silently. Use `try_cast` and `try_divide` when you want the lenient result with ANSI mode on.

## 130: What is the VARIANT type and when do you use it?

VARIANT stores semi-structured data, such as JSON, in a binary form that keeps the nested values without a fixed schema. You create it with `parse_json` and read fields with `variant_get` or `try_variant_get`. It suits data whose shape varies between records, and it avoids casting every nested value to a column when you do not need to.

## 131: How does mapInPandas work for batch inference?

`mapInPandas` takes a function that receives an iterator of pandas DataFrames for a partition and yields pandas DataFrames of the same or a new schema. It runs in Python workers and lets you load a model once per partition. It is a good fit for scoring large tables without grouping.

## 132: How do you make a Spark overwrite idempotent?

Switch dynamic partition overwrite on, so a write replaces only the partitions it produces instead of the whole table. Then rerunning the same batch gives the same result. Set `spark.sql.sources.partitionOverwriteMode` to `dynamic` and write with overwrite mode.

```python
spark.conf.set("spark.sql.sources.partitionOverwriteMode", "dynamic")

(
    daily.write
    .mode("overwrite")
    .partitionBy("order_date")
    .saveAsTable("main.sales.daily_orders")
)
```

## 133: How do time zones affect timestamp results in Spark?

A timestamp in Spark is an instant, but string conversion and functions like `date_trunc` depend on the session time zone. The setting `spark.sql.session.timeZone` controls that, and it is often set to UTC in pipelines. Two jobs with different session time zones can produce different daily totals from the same data.

## 134: Why does data locality matter less for cloud object storage?

Locality means running tasks on the node that already holds the data, which saves network reads. Cloud object storage is remote for every node, so the scheduler gets little benefit from locality. Throughput then depends on parallel reads, file sizes and the number of partitions instead.

## 135: How do you read a large JSON file efficiently and handle corrupt records?

Give Spark an explicit schema so it does not scan the file to infer one. Set `multiLine` when records span lines, and pick a parse mode: `PERMISSIVE` keeps bad records in a corrupt-record column, `DROPMALFORMED` drops them, and `FAILFAST` stops on the first one.

```python
df = (
    spark.read
    .schema(order_schema)
    .option("multiLine", "false")
    .option("mode", "PERMISSIVE")
    .option("columnNameOfCorruptRecord", "_corrupt")
    .json("/Volumes/main/sales/raw/orders/")
)
```

## 136: How do you choose between serverless and classic compute for a batch job?

Serverless suits jobs that need fast startup, do not need custom cluster settings, and benefit from automatic scaling. Classic job compute suits jobs that need specific instance types, custom init scripts or particular runtime settings. Measure both on a real run, because cost depends on runtime and idle time.

## 137: A job passes in dev but runs out of memory in production. How do you investigate?

Compare the data size, the key distribution and the plan between the two environments. Look at the Spark UI for the stage that fails, check spill and max versus median task time, and see if a broadcast or a collect added data to the driver or an executor. Then size the cluster to the real data, or fix the query that multiplies rows.

## 138: How would you redesign a service that calls collect on a Spark result?

Move the work into Spark and let it write the result to a table or files, then have the service read the small aggregated output. If the service needs rows on demand, query a SQL warehouse through its API, which returns pages of results. Avoid putting the whole result into a single process.

## 139: How do you structure PySpark transformations so they are testable?

Write each transformation as a pure function that takes a DataFrame and returns a DataFrame, with no reads or writes inside it. Test it with a local SparkSession on small hand-built inputs, and keep I/O in a thin entry point. Databricks Connect or a local Spark install can run the same tests.

```python
def add_revenue(df):
    return df.withColumn("revenue", F.col("price") * F.col("qty"))

def test_add_revenue(spark):
    df = spark.createDataFrame([(2.0, 3)], "price double, qty int")
    assert add_revenue(df).collect()[0]["revenue"] == 6.0
```

## 140: How do you diagnose a window function that is slow because of one hot partition?

A window with `partitionBy` on a key sends all rows for that key to one task, so one hot key makes one long task. Check the task times for the window stage in the Spark UI and count rows per key. Fix it by adding more columns to the partition key if the logic allows, or by pre-aggregating the hot key.

## 141: What is the Python Data Source API?

The Python Data Source API, added in Spark 4.0, lets you write custom readers and writers in pure Python. You subclass a data source and a reader, and Spark calls them in parallel across partitions. It removes the need for a JVM connector when you only have a Python client for the system.

## 142: How do string collations affect joins and comparisons?

A collation decides how strings compare, for example whether case or accents matter. Spark 4.0 added collation support, so you can declare a column or expression with a collation such as `UTF8_LCASE` for case-insensitive comparison. A join on a case-insensitive column then matches rows that the default binary collation would miss.

## 143: What is SQL scripting in Spark SQL?

SQL scripting lets you write procedural logic in SQL with `BEGIN` and `END` blocks, variables declared with `DECLARE`, control flow such as `IF` and `WHILE`, and dynamic statements with `EXECUTE IMMEDIATE`. It keeps multi-step logic in one place without a notebook. Use it for orchestration logic that is easier to read in SQL than in Python.

## 144: How do you set Spark configuration on serverless compute?

Serverless compute accepts only a subset of Spark configuration properties, so you cannot set every property you could on a classic cluster. Set supported properties with `spark.conf.set` at the start of the session, and check the serverless documentation for the current list. Performance settings such as shuffle partitions may be managed for you.

## 145: How do you migrate a Spark 3.x job to Spark 4.x on Databricks?

Start with the runtime migration guide, then run the job on a test runtime with a copy of production data. Look for changed defaults such as ANSI mode, removed APIs, and different results from casts and date parsing. Compare row counts and key aggregates between the old and new outputs before switching the schedule.

## 146: How do you profile a Spark job before optimizing it?

Start from the Spark UI for the slowest run, and find the longest stage and the operator that caused it. Look at input size, shuffle size, spill and task time distribution, and the query plan. Change one thing at a time and rerun, so you can see the effect of each change.

## 147: How do you reprocess late-arriving records in a batch Spark job?

Recompute the partitions that the late records belong to, not the whole history. Read the affected date range from the source, rebuild those partitions with dynamic partition overwrite, and keep the job idempotent so reruns are safe. Keep a window of recent partitions open for reprocessing.

## 148: How do you reduce the cost of a non-equi join or a cross join?

Spark cannot hash or sort on a non-equi condition, so it often falls back to a broadcast nested loop or a cartesian product, which scales with the product of both sides. Rewrite the condition as an equi-join where possible, such as bucketing by a time window, and filter both sides first. Broadcast the smaller side only when it is small.

## 149: How do you manage Python library dependencies for executors?

Executors need the same packages as the driver, so install them for the session or job, not only on the driver machine. On Databricks, use notebook-scoped `%pip install` or the job's environment and library settings. Pin versions so every executor runs the same code, and avoid packages that need native builds on each node.

## 150: When is Spark the wrong tool?

Spark is built for large batch and streaming workloads with high per-job overhead, so it is a poor fit for small data, low-latency single-record lookups or workloads that fit on one machine. For small data, pandas or Polars is faster to start and simpler to run. For point lookups, use a key-value or relational store, and keep Spark for the large transformations.
