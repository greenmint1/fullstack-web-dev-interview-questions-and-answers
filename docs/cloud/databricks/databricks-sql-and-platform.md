# Databricks SQL and Platform Interview Questions and Answers

_Last updated: December 16, 2026_

This file has 150 questions on Databricks SQL and the surrounding platform: SQL warehouses, SQL syntax and scripting, query performance, connecting applications through the Node.js driver and the Statement Execution API, Databricks Apps, Lakebase, Declarative Automation Bundles, the CLI, MLflow basics, cost management and security. It has 50 easy, 50 moderate and 50 advanced questions. The answers target the Databricks platform as of late 2026, with Node.js and SQL examples.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Databricks?](#1-what-is-databricks)
- [2: What is a Databricks workspace?](#2-what-is-a-databricks-workspace)
- [3: What is a SQL warehouse?](#3-what-is-a-sql-warehouse)
- [4: What are the SQL warehouse types?](#4-what-are-the-sql-warehouse-types)
- [5: What is the difference between serverless and classic SQL warehouses?](#5-what-is-the-difference-between-serverless-and-classic-sql-warehouses)
- [6: What do warehouse sizes like 2X-Small or Medium mean?](#6-what-do-warehouse-sizes-like-2x-small-or-medium-mean)
- [7: What is a Databricks Unit (DBU)?](#7-what-is-a-databricks-unit-dbu)
- [8: What is Photon?](#8-what-is-photon)
- [9: What is the result cache in Databricks SQL?](#9-what-is-the-result-cache-in-databricks-sql)
- [10: What does the auto-stop setting do on a SQL warehouse?](#10-what-does-the-auto-stop-setting-do-on-a-sql-warehouse)
- [11: What is the Statement Execution API?](#11-what-is-the-statement-execution-api)
- [12: What is the Databricks SQL driver for Node.js?](#12-what-is-the-databricks-sql-driver-for-nodejs)
- [13: What is a personal access token?](#13-what-is-a-personal-access-token)
- [14: What is the Databricks CLI?](#14-what-is-the-databricks-cli)
- [15: What is the Databricks SDK?](#15-what-is-the-databricks-sdk)
- [16: What is a Declarative Automation Bundle?](#16-what-is-a-declarative-automation-bundle)
- [17: What is the databricks.yml file?](#17-what-is-the-databricksyml-file)
- [18: What is a Databricks App?](#18-what-is-a-databricks-app)
- [19: What is Lakebase?](#19-what-is-lakebase)
- [20: What is MLflow?](#20-what-is-mlflow)
- [21: What does MLflow tracking record?](#21-what-does-mlflow-tracking-record)
- [22: What is the Model Registry in Unity Catalog?](#22-what-is-the-model-registry-in-unity-catalog)
- [23: What is the SQL editor in Databricks?](#23-what-is-the-sql-editor-in-databricks)
- [24: What are named parameter markers in Databricks SQL?](#24-what-are-named-parameter-markers-in-databricks-sql)
- [25: What is a Git folder in Databricks?](#25-what-is-a-git-folder-in-databricks)
- [26: What is a cluster policy?](#26-what-is-a-cluster-policy)
- [27: What is a secret scope?](#27-what-is-a-secret-scope)
- [28: What is a service principal?](#28-what-is-a-service-principal)
- [29: What is a materialized view in Databricks SQL?](#29-what-is-a-materialized-view-in-databricks-sql)
- [30: What is a streaming table?](#30-what-is-a-streaming-table)
- [31: What is the query profile?](#31-what-is-the-query-profile)
- [32: What is query history?](#32-what-is-query-history)
- [33: What is a Databricks SQL alert?](#33-what-is-a-databricks-sql-alert)
- [34: What is a Unity Catalog three-level namespace?](#34-what-is-a-unity-catalog-three-level-namespace)
- [35: What is a Delta table?](#35-what-is-a-delta-table)
- [36: What is a Databricks notebook?](#36-what-is-a-databricks-notebook)
- [37: What are the main Databricks compute types?](#37-what-are-the-main-databricks-compute-types)
- [38: What is serverless compute?](#38-what-is-serverless-compute)
- [39: What is the HTTP path of a SQL warehouse?](#39-what-is-the-http-path-of-a-sql-warehouse)
- [40: What is the difference between a PAT and OAuth?](#40-what-is-the-difference-between-a-pat-and-oauth)
- [41: What is SQL scripting in Databricks?](#41-what-is-sql-scripting-in-databricks)
- [42: What is the IDENTIFIER clause?](#42-what-is-the-identifier-clause)
- [43: What is a SQL variable?](#43-what-is-a-sql-variable)
- [44: What happens when a query waits for a warehouse?](#44-what-happens-when-a-query-waits-for-a-warehouse)
- [45: What is the default catalog and schema for a session?](#45-what-is-the-default-catalog-and-schema-for-a-session)
- [46: What is a view in Databricks SQL?](#46-what-is-a-view-in-databricks-sql)
- [47: What is a temporary view?](#47-what-is-a-temporary-view)
- [48: What is Databricks Connect?](#48-what-is-databricks-connect)
- [49: What is the Databricks Terraform provider?](#49-what-is-the-databricks-terraform-provider)
- [50: What is a Databricks secret used for in an app?](#50-what-is-a-databricks-secret-used-for-in-an-app)

### Moderate Questions (51-100)

- [51: How do you size a SQL warehouse?](#51-how-do-you-size-a-sql-warehouse)
- [52: How does autoscaling work on classic and pro warehouses?](#52-how-does-autoscaling-work-on-classic-and-pro-warehouses)
- [53: How does a serverless warehouse scale and admit queries?](#53-how-does-a-serverless-warehouse-scale-and-admit-queries)
- [54: How do you choose between pro and serverless warehouses?](#54-how-do-you-choose-between-pro-and-serverless-warehouses)
- [55: When does a query get queued, and how do you reduce queueing?](#55-when-does-a-query-get-queued-and-how-do-you-reduce-queueing)
- [56: How does the result cache decide that a cached result is still valid?](#56-how-does-the-result-cache-decide-that-a-cached-result-is-still-valid)
- [57: Why can a query be slow right after a warehouse starts?](#57-why-can-a-query-be-slow-right-after-a-warehouse-starts)
- [58: How do you control who can use a SQL warehouse?](#58-how-do-you-control-who-can-use-a-sql-warehouse)
- [59: How do you pass parameters to a query?](#59-how-do-you-pass-parameters-to-a-query)
- [60: How do you write a SQL script with control flow?](#60-how-do-you-write-a-sql-script-with-control-flow)
- [61: What is the difference between a view and a materialized view?](#61-what-is-the-difference-between-a-view-and-a-materialized-view)
- [62: How do you create and refresh a materialized view?](#62-how-do-you-create-and-refresh-a-materialized-view)
- [63: How do you create and refresh a streaming table in SQL?](#63-how-do-you-create-and-refresh-a-streaming-table-in-sql)
- [64: How do you use the query profile to find a bottleneck?](#64-how-do-you-use-the-query-profile-to-find-a-bottleneck)
- [65: What does spill to disk mean in the query profile?](#65-what-does-spill-to-disk-mean-in-the-query-profile)
- [66: How do you read a query plan with EXPLAIN?](#66-how-do-you-read-a-query-plan-with-explain)
- [67: How do you connect a Node.js app to a SQL warehouse?](#67-how-do-you-connect-a-nodejs-app-to-a-sql-warehouse)
- [68: How do you run a parameterized query with the Node.js driver?](#68-how-do-you-run-a-parameterized-query-with-the-nodejs-driver)
- [69: How do you read a large result with the Node.js driver?](#69-how-do-you-read-a-large-result-with-the-nodejs-driver)
- [70: How do you call the Statement Execution API?](#70-how-do-you-call-the-statement-execution-api)
- [71: How does the Statement Execution API return large results?](#71-how-does-the-statement-execution-api-return-large-results)
- [72: How do you authenticate a Node.js service with OAuth machine-to-machine?](#72-how-do-you-authenticate-a-nodejs-service-with-oauth-machine-to-machine)
- [73: How does OAuth user-to-machine differ from machine-to-machine?](#73-how-does-oauth-user-to-machine-differ-from-machine-to-machine)
- [74: How do you connect to a SQL warehouse with JDBC or ODBC?](#74-how-do-you-connect-to-a-sql-warehouse-with-jdbc-or-odbc)
- [75: How do config profiles work in the Databricks CLI?](#75-how-do-config-profiles-work-in-the-databricks-cli)
- [76: How do the Databricks CLI and the Terraform provider differ?](#76-how-do-the-databricks-cli-and-the-terraform-provider-differ)
- [77: How do you structure a Declarative Automation Bundle project?](#77-how-do-you-structure-a-declarative-automation-bundle-project)
- [78: How do you deploy a bundle to dev and prod?](#78-how-do-you-deploy-a-bundle-to-dev-and-prod)
- [79: How do variables and targets work in databricks.yml?](#79-how-do-variables-and-targets-work-in-databricksyml)
- [80: What does a development target mode change?](#80-what-does-a-development-target-mode-change)
- [81: How do you run bundles in CI/CD with GitHub Actions?](#81-how-do-you-run-bundles-in-cicd-with-github-actions)
- [82: How do Git folders connect a workspace to a repository?](#82-how-do-git-folders-connect-a-workspace-to-a-repository)
- [83: How do you create a Databricks App and what does app.yaml do?](#83-how-do-you-create-a-databricks-app-and-what-does-appyaml-do)
- [84: How does a Databricks App connect to a SQL warehouse?](#84-how-does-a-databricks-app-connect-to-a-sql-warehouse)
- [85: How do you create a Lakebase instance and connect with Node.js?](#85-how-do-you-create-a-lakebase-instance-and-connect-with-nodejs)
- [86: How do you log an MLflow run?](#86-how-do-you-log-an-mlflow-run)
- [87: How do you register a model in Unity Catalog with MLflow?](#87-how-do-you-register-a-model-in-unity-catalog-with-mlflow)
- [88: What are model aliases and why use them over stages?](#88-what-are-model-aliases-and-why-use-them-over-stages)
- [89: How do cluster policies control cost?](#89-how-do-cluster-policies-control-cost)
- [90: What are serverless budget policies?](#90-what-are-serverless-budget-policies)
- [91: How do you query DBU usage from system tables?](#91-how-do-you-query-dbu-usage-from-system-tables)
- [92: How do you tag compute and jobs for cost allocation?](#92-how-do-you-tag-compute-and-jobs-for-cost-allocation)
- [93: How do you set a budget on Databricks spend?](#93-how-do-you-set-a-budget-on-databricks-spend)
- [94: How do you store secrets and read them?](#94-how-do-you-store-secrets-and-read-them)
- [95: What is a service principal used for in automation?](#95-what-is-a-service-principal-used-for-in-automation)
- [96: How does Private Link fit into a Databricks deployment?](#96-how-does-private-link-fit-into-a-databricks-deployment)
- [97: How do IP access lists restrict workspace access?](#97-how-do-ip-access-lists-restrict-workspace-access)
- [98: How do you find the slowest queries in a workspace?](#98-how-do-you-find-the-slowest-queries-in-a-workspace)
- [99: What is the difference between Databricks Connect and the Node.js SQL driver?](#99-what-is-the-difference-between-databricks-connect-and-the-nodejs-sql-driver)
- [100: How do you cancel a running statement?](#100-how-do-you-cancel-a-running-statement)

### Advanced Questions (101-150)

- [101: How does Photon change query execution, and when does it not help?](#101-how-does-photon-change-query-execution-and-when-does-it-not-help)
- [102: How do table statistics affect the plans SQL warehouses produce?](#102-how-do-table-statistics-affect-the-plans-sql-warehouses-produce)
- [103: What is predictive optimization, and how does it affect warehouse queries?](#103-what-is-predictive-optimization-and-how-does-it-affect-warehouse-queries)
- [104: How would you diagnose a join that spills to disk?](#104-how-would-you-diagnose-a-join-that-spills-to-disk)
- [105: How does the result cache decide that a cached result is still valid?](#105-how-does-the-result-cache-decide-that-a-cached-result-is-still-valid)
- [106: How do you design warehouses for BI users and ETL jobs?](#106-how-do-you-design-warehouses-for-bi-users-and-etl-jobs)
- [107: How do you isolate workloads across warehouses?](#107-how-do-you-isolate-workloads-across-warehouses)
- [108: What trade-offs affect cold-start latency on serverless warehouses?](#108-what-trade-offs-affect-cold-start-latency-on-serverless-warehouses)
- [109: How do you reduce DBU spend without breaking latency targets?](#109-how-do-you-reduce-dbu-spend-without-breaking-latency-targets)
- [110: How do you design a refresh strategy for materialized views?](#110-how-do-you-design-a-refresh-strategy-for-materialized-views)
- [111: When does a materialized view refresh need a full recompute?](#111-when-does-a-materialized-view-refresh-need-a-full-recompute)
- [112: How do you handle errors in SQL scripts?](#112-how-do-you-handle-errors-in-sql-scripts)
- [113: When is the Statement Execution API better than a JDBC connection for high throughput?](#113-when-is-the-statement-execution-api-better-than-a-jdbc-connection-for-high-throughput)
- [114: How do you pool connections in a Node.js service?](#114-how-do-you-pool-connections-in-a-nodejs-service)
- [115: How do you prevent SQL injection in Node.js queries to Databricks?](#115-how-do-you-prevent-sql-injection-in-nodejs-queries-to-databricks)
- [116: How do you avoid long-lived PATs in CI and services?](#116-how-do-you-avoid-long-lived-pats-in-ci-and-services)
- [117: How do you model multiple environments in one bundle?](#117-how-do-you-model-multiple-environments-in-one-bundle)
- [118: How do the development and production modes of a target differ?](#118-how-do-the-development-and-production-modes-of-a-target-differ)
- [119: How does bundle state work, and what causes drift?](#119-how-does-bundle-state-work-and-what-causes-drift)
- [120: How do you manage Terraform state for Databricks resources?](#120-how-do-you-manage-terraform-state-for-databricks-resources)
- [121: How do Databricks Apps authenticate to Databricks and to users?](#121-how-do-databricks-apps-authenticate-to-databricks-and-to-users)
- [122: How do you design a Databricks App that serves data from a SQL warehouse?](#122-how-do-you-design-a-databricks-app-that-serves-data-from-a-sql-warehouse)
- [123: How does Lakebase differ from a general-purpose Postgres instance?](#123-how-does-lakebase-differ-from-a-general-purpose-postgres-instance)
- [124: When would you use Lakebase instead of a Delta table for app data?](#124-when-would-you-use-lakebase-instead-of-a-delta-table-for-app-data)
- [125: How do you secure a Lakebase instance?](#125-how-do-you-secure-a-lakebase-instance)
- [126: What is a network connectivity configuration (NCC)?](#126-what-is-a-network-connectivity-configuration-ncc)
- [127: How do you restrict outbound traffic from serverless compute?](#127-how-do-you-restrict-outbound-traffic-from-serverless-compute)
- [128: How do customer-managed keys relate to serverless and workspace data?](#128-how-do-customer-managed-keys-relate-to-serverless-and-workspace-data)
- [129: How do you rotate PATs and service principal secrets safely?](#129-how-do-you-rotate-pats-and-service-principal-secrets-safely)
- [130: Which system tables help audit access?](#130-which-system-tables-help-audit-access)
- [131: How does cost attribution differ for serverless and classic SQL warehouses?](#131-how-does-cost-attribution-differ-for-serverless-and-classic-sql-warehouses)
- [132: How do you control spend across many teams?](#132-how-do-you-control-spend-across-many-teams)
- [133: How would you diagnose a query that got three times slower as a table grew?](#133-how-would-you-diagnose-a-query-that-got-three-times-slower-as-a-table-grew)
- [134: Why does an MLflow model signature matter at deployment?](#134-why-does-an-mlflow-model-signature-matter-at-deployment)
- [135: How do you structure CI/CD for an MLflow model with bundles?](#135-how-do-you-structure-cicd-for-an-mlflow-model-with-bundles)
- [136: How does MLflow autologging work, and when is it risky?](#136-how-does-mlflow-autologging-work-and-when-is-it-risky)
- [137: How should you choose model versions for serving consumers?](#137-how-should-you-choose-model-versions-for-serving-consumers)
- [138: When would you use the Statement Execution API for batch exports?](#138-when-would-you-use-the-statement-execution-api-for-batch-exports)
- [139: How do you export large query results efficiently?](#139-how-do-you-export-large-query-results-efficiently)
- [140: How do session time zone settings affect results?](#140-how-do-session-time-zone-settings-affect-results)
- [141: How does ANSI mode affect SQL behavior?](#141-how-does-ansi-mode-affect-sql-behavior)
- [142: How do you troubleshoot timeouts and stopped-warehouse errors in a Node.js app?](#142-how-do-you-troubleshoot-timeouts-and-stopped-warehouse-errors-in-a-nodejs-app)
- [143: What limits concurrency on a SQL warehouse?](#143-what-limits-concurrency-on-a-sql-warehouse)
- [144: How do you load test a SQL warehouse safely?](#144-how-do-you-load-test-a-sql-warehouse-safely)
- [145: How do you deploy and roll back a Databricks App through bundles?](#145-how-do-you-deploy-and-roll-back-a-databricks-app-through-bundles)
- [146: How do you monitor a Databricks App and its warehouse usage?](#146-how-do-you-monitor-a-databricks-app-and-its-warehouse-usage)
- [147: How do you design a rollback plan for a bundle deployment?](#147-how-do-you-design-a-rollback-plan-for-a-bundle-deployment)
- [148: Scenario: a dashboard query times out during month-end close. How do you triage it?](#148-scenario-a-dashboard-query-times-out-during-month-end-close-how-do-you-triage-it)
- [149: Scenario: an API needs sub-second reads for user data. Which serving path do you choose?](#149-scenario-an-api-needs-sub-second-reads-for-user-data-which-serving-path-do-you-choose)
- [150: Scenario: finance asks why compute cost doubled last month. How do you investigate?](#150-scenario-finance-asks-why-compute-cost-doubled-last-month-how-do-you-investigate)

---

# Easy Questions (1-50)

## 1: What is Databricks?

Databricks is a cloud data and AI platform built on Apache Spark and Delta Lake. It runs on AWS, Azure and Google Cloud. It covers data engineering, SQL analytics, streaming, machine learning and governance in one workspace, so teams can work on the same data without copying it between tools.

## 2: What is a Databricks workspace?

A workspace is the web environment where users open notebooks, SQL editors, jobs, Git folders, dashboards and compute. Each workspace belongs to an account, and admins control its users, groups, network settings and compute policies. Many organizations run one workspace per environment, such as dev, staging and prod.

## 3: What is a SQL warehouse?

A SQL warehouse is a compute resource for running SQL queries against tables in Databricks. Analysts use it from the SQL editor, BI tools and applications connect to it with the Node.js driver, JDBC, ODBC or the Statement Execution API. You choose its size and type, and it starts, scales and stops as needed.

## 4: What are the SQL warehouse types?

Databricks offers three types: classic, pro and serverless. Classic runs in your cloud account and has the fewest features. Pro adds more Databricks SQL features and Photon. Serverless runs in Databricks' account, starts in seconds and has the fastest scaling. Serverless is the usual choice for new workloads.

## 5: What is the difference between serverless and classic SQL warehouses?

Serverless warehouses are managed by Databricks. They start quickly, scale up in response to queued queries and bill per DBU with no idle VM cost. Classic warehouses run on VMs in your own cloud account, take longer to start and scale more slowly. Serverless also uses Intelligent Workload Management, which admits queries as hardware frees up.

## 6: What do warehouse sizes like 2X-Small or Medium mean?

The size is a T-shirt label for the amount of compute a warehouse gets per cluster. Each step up roughly doubles the compute and the DBU rate. A larger size finishes a single heavy query faster, while more clusters help with many concurrent queries. Choose the size by workload, not by habit.

## 7: What is a Databricks Unit (DBU)?

A DBU is a unit of processing capability per hour that Databricks uses for billing. The number of DBUs an hour depends on the compute type and size. You pay the Databricks DBU rate plus the cloud provider's charge for the underlying infrastructure, except for serverless, where the infrastructure cost is included in the DBU rate.

## 8: What is Photon?

Photon is Databricks' vectorized query engine, written in C++. It runs SQL and DataFrame operations faster than the standard Spark execution path on many workloads. You do not write code for it. It is enabled on SQL warehouses and serverless compute, and the query profile shows how much of a query ran in Photon.

## 9: What is the result cache in Databricks SQL?

The result cache stores the output of a query so that the same query, run again on the same data, can return the saved result without running the work again. Its scope and behavior depend on the warehouse and on whether the underlying tables changed. It makes repeated dashboard refreshes much faster.

## 10: What does the auto-stop setting do on a SQL warehouse?

Auto-stop shuts the warehouse down after a period with no running queries, so you stop paying for idle compute. The default and the minimum value depend on the warehouse type. Shorter auto-stop saves money for sporadic workloads. Longer auto-stop avoids restarts for teams that query throughout the day.

## 11: What is the Statement Execution API?

The Statement Execution API is a REST API for running SQL statements on a SQL warehouse. You send a POST to the statements endpoint with a warehouse ID and a SQL string, then read the status and results. It suits applications, scripts and services that cannot keep a JDBC or ODBC connection open.

## 12: What is the Databricks SQL driver for Node.js?

The `@databricks/sql` package is the official Node.js driver for SQL warehouses. It connects with the server hostname, the HTTP path of the warehouse and a credential. You open a client, then a session, run statements, fetch rows and close everything. It is the usual way to query Databricks from a Node.js service.

## 13: What is a personal access token?

A personal access token (PAT) is a long-lived bearer token that acts as a user and authenticates API, CLI and driver calls. You create it in user settings, and it can expire. PATs are simple to set up, but they tie access to one person and must be stored and rotated carefully. Service principals with OAuth are the better choice for production.

## 14: What is the Databricks CLI?

The Databricks CLI is a command line tool for managing workspaces, jobs, bundles, Unity Catalog objects, secrets and more. It uses the same REST APIs as the UI. The current CLI is a single binary built on the Go SDK. You configure it with a profile in `~/.databrickscfg` or with environment variables.

## 15: What is the Databricks SDK?

The Databricks SDK is a library that wraps the Databricks REST APIs for a programming language. Official SDKs exist for Python, Java, Go and other languages. The SDK handles authentication, retries and pagination so application code can call workspace APIs directly.

## 16: What is a Declarative Automation Bundle?

A Declarative Automation Bundle is a project that describes Databricks resources such as jobs, pipelines, apps and dashboards as code, plus the deployment targets for them. Databricks renamed Databricks Asset Bundles to Declarative Automation Bundles in March 2026. The rename does not change the CLI command or existing configuration. You deploy it with the Databricks CLI.

## 17: What is the databricks.yml file?

The `databricks.yml` file is the main configuration file of a bundle. It declares the bundle name, the resources to deploy, the variables and the targets, such as dev and prod. Each target can point to its own workspace and override settings. The CLI reads this file for validate, deploy and run commands.

## 18: What is a Databricks App?

A Databricks App is a web application, such as a Dash, Streamlit, Gradio or Node.js app, that runs on serverless infrastructure inside your workspace. Databricks hosts it, gives it an identity through a service principal and handles the URL and access controls. It can call Databricks resources such as SQL warehouses and Lakebase databases.

## 19: What is Lakebase?

Lakebase is Databricks' managed PostgreSQL service. It is designed for transactional and application workloads that need a Postgres database alongside the lakehouse. It separates compute from storage, can scale compute to zero and is integrated with Unity Catalog. It reached general availability on AWS and Azure in 2026 and on Google Cloud in November 2026.

## 20: What is MLflow?

MLflow is an open source platform for the machine learning lifecycle. Databricks ships a managed version inside the workspace. Its main parts are experiment tracking, a model registry and model packaging. Teams use it to record what they trained, compare runs and move model versions toward production.

## 21: What does MLflow tracking record?

MLflow tracking records a run's parameters, metrics, tags, source code version, output artifacts and the model files. Runs are grouped into experiments. You can compare runs in the UI or pull them through the API. Tracking is what lets a team reproduce and explain a model later.

## 22: What is the Model Registry in Unity Catalog?

The MLflow Model Registry in Unity Catalog stores registered models as three-level names, such as `catalog.schema.model`. Each registered model has versions, and aliases such as `champion` point to a specific version. Using Unity Catalog gives the models the same access control and lineage as tables.

## 23: What is the SQL editor in Databricks?

The SQL editor is a browser tool for writing and running SQL against a SQL warehouse. It shows results in tables, keeps query history, lets you save queries and build alerts, and provides the query profile for a run. Users pick a warehouse at the top of the editor before they run a query.

## 24: What are named parameter markers in Databricks SQL?

Named parameter markers let you write placeholders such as `:customer_id` in a SQL statement and supply their values separately. Databricks binds the values as typed parameters rather than inserting them into the text. This prevents SQL injection and lets the warehouse reuse plans. Clients pass the values through the driver or the API.

## 25: What is a Git folder in Databricks?

A Git folder is a workspace folder linked to a remote Git repository, such as GitHub or Azure DevOps. You clone the repository into it, pull and push from the UI, and switch branches. It lets notebooks, SQL files and bundle code live under version control instead of only in the workspace.

## 26: What is a cluster policy?

A cluster policy is a set of rules that limits how users can configure compute, such as allowed node types, maximum workers, auto-termination and required tags. Admins attach policies to users or groups. Policies are one of the main tools for keeping compute costs under control.

## 27: What is a secret scope?

A secret scope is a named container for secrets, such as API keys and passwords, stored in Databricks. Secrets inside a scope are read by name at run time. Scopes can be backed by Databricks or by a cloud key vault. Access to a scope is controlled with permissions.

## 28: What is a service principal?

A service principal is a non-human identity in Databricks, used by automation such as CI/CD pipelines, jobs and Databricks Apps. It has its own permissions and OAuth credentials. Using service principals avoids tying automation to a person's account and PAT.

## 29: What is a materialized view in Databricks SQL?

A materialized view is a table-like object defined by a query whose results are stored and refreshed on a schedule or on demand. Reads are fast because they read the stored result. You create one with `CREATE MATERIALIZED VIEW` and refresh it with `REFRESH MATERIALIZED VIEW`.

## 30: What is a streaming table?

A streaming table is a Delta table fed by a streaming or incremental source. In Databricks SQL you create one with `CREATE STREAMING TABLE` and it processes new data as it arrives or on each refresh. It is useful for ingesting files or tables into the lakehouse with SQL.

## 31: What is the query profile?

The query profile is a graphical view of how a query ran. It shows each stage and operator, the time spent in each, how many rows moved and how much data was read or spilled. Engineers open it from the query history to find where a slow query spends its time.

## 32: What is query history?

Query history lists the queries that ran on a SQL warehouse, with the user, duration, status, rows returned and the warehouse used. You can filter it and open the query profile for any entry. It is the first place to look when a user reports a slow or failed query.

## 33: What is a Databricks SQL alert?

A SQL alert runs a query on a schedule and sends a notification when a result meets a condition, such as a value above a threshold. Alerts send email or other notifications. They help teams find data problems without watching a dashboard.

## 34: What is a Unity Catalog three-level namespace?

Unity Catalog names data objects as `catalog.schema.table`. The catalog is the top level, the schema groups related objects and the table or view holds the data. Queries reference the full name or set a default catalog and schema for the session.

## 35: What is a Delta table?

A Delta table is a table format that stores data as Parquet files plus a transaction log. It supports ACID transactions, schema enforcement, time travel and efficient updates and deletes. Delta is the default table format on Databricks, so most tables you create in a workspace are Delta tables.

## 36: What is a Databricks notebook?

A notebook is an interactive document that mixes code cells, markdown and results. It can run Python, SQL, Scala or R, and you can use several languages in one notebook. Notebooks attach to compute, run cells in order and are often used for exploration and pipelines.

## 37: What are the main Databricks compute types?

The main types are SQL warehouses for SQL analytics, serverless compute for notebooks, jobs and pipelines, and classic all-purpose and job clusters for Spark workloads you configure yourself. Each has its own startup time, cost and configuration options. Choose the one that matches the workload.

## 38: What is serverless compute?

Serverless compute means Databricks runs and scales the infrastructure for you. You do not pick VM types or manage clusters. It is available for notebooks, jobs, pipelines and SQL warehouses, and you pay for the DBUs used. It removes most of the setup work and reduces idle time.

## 39: What is the HTTP path of a SQL warehouse?

The HTTP path identifies a SQL warehouse in the connection string, and it has the form `/sql/1.0/warehouses/<warehouse-id>`. You find it on the warehouse's connection details page. Drivers and the JDBC and ODBC connectors need both the server hostname and this path.

## 40: What is the difference between a PAT and OAuth?

A PAT is a static secret tied to a user. OAuth issues short-lived access tokens after a client authenticates with a client ID and secret (machine-to-machine) or by a user logging in through a browser (user-to-machine). OAuth is preferred for applications and automation because tokens expire and identities are clearer.

## 41: What is SQL scripting in Databricks?

SQL scripting lets you write procedural logic in SQL using `BEGIN ... END` blocks, variables, `IF`, `WHILE`, `FOR` loops and exception handlers. Scripts run on SQL warehouses and in notebooks. They help when a sequence of SQL statements needs control flow without a host language.

## 42: What is the IDENTIFIER clause?

The `IDENTIFIER` clause lets you use a string value as a table, column or other object name in SQL. It is useful when a name is parameterized. For example, `SELECT * FROM IDENTIFIER(:table_name)` reads a table whose name is supplied as a parameter. It does not accept arbitrary SQL text.

## 43: What is a SQL variable?

A SQL variable holds a value for the rest of a session or script. You declare it with `DECLARE VARIABLE` and set it with `SET VAR` or `SET VARIABLE`, then read it by name in queries. Variables help with reusable logic inside scripts and sessions.

## 44: What happens when a query waits for a warehouse?

When all clusters in a warehouse are busy, new queries wait in a queue. Serverless warehouses add capacity quickly. Classic and pro warehouses add clusters more slowly, up to the configured maximum. The queue wait appears in query history as time before execution starts.

## 45: What is the default catalog and schema for a session?

A session has a default catalog and schema, set by the warehouse or by a `USE CATALOG` and `USE SCHEMA` statement. Unqualified table names resolve against those defaults. Setting them explicitly makes queries from scripts and apps less error-prone.

## 46: What is a view in Databricks SQL?

A view is a saved query that you can read like a table. It stores the query definition, not the data, so it always reflects the current base tables. Views hide complexity, rename columns and can restrict which columns users see.

## 47: What is a temporary view?

A temporary view exists only for the current session and disappears when it ends. You create it with `CREATE TEMPORARY VIEW`. It is handy for breaking a long query into named steps without creating objects in the catalog.

## 48: What is Databricks Connect?

Databricks Connect lets an IDE or local program run Spark code on Databricks compute. The local code builds a Spark session that sends the work to a cluster or serverless compute. It is a Spark client, not a SQL driver, so for plain SQL from a Node.js service the `@databricks/sql` driver is the better fit.

## 49: What is the Databricks Terraform provider?

The Databricks Terraform provider lets you manage workspace and account resources, such as clusters, warehouses, jobs, permissions and Unity Catalog objects, as Terraform code. It is common in teams that already manage cloud infrastructure with Terraform and want one tool for everything.

## 50: What is a Databricks secret used for in an app?

A secret keeps a credential, such as an API key or a database password, out of code and config files. Apps and jobs read the secret at run time by scope and key name. Databricks Apps and bundles can reference secrets, so the value is not stored in the repository.

# Moderate Questions (51-100)

## 51: How do you size a SQL warehouse?

Start with the largest query that must meet a latency target and run it on a small size to measure its time and bytes read. Step up one size at a time until the target is met, then check the query profile for spill and idle time. For concurrency, add clusters or use serverless, instead of only increasing the size. Re-check after data volume grows.

## 52: How does autoscaling work on classic and pro warehouses?

You set a minimum and maximum number of clusters. The warehouse adds a cluster when queries queue and removes idle clusters after a short period. Scale-up is slower than on serverless, so short bursts can still wait in the queue. Keep the minimum at one for low traffic and raise the maximum for peak hours.

## 53: How does a serverless warehouse scale and admit queries?

Serverless warehouses use Intelligent Workload Management to admit queries as soon as enough hardware is free. When queries start to queue, the warehouse adds capacity quickly. Because the service manages the fleet, you set a size and a maximum scale and do not tune node counts by hand.

## 54: How do you choose between pro and serverless warehouses?

Choose serverless when startup time, bursty concurrency and low admin effort matter, and when the data is in the workspace region where serverless is available. Choose pro when you must keep compute in your own cloud account, or when a feature or network setup requires it. Check the current feature list for each type before deciding.

## 55: When does a query get queued, and how do you reduce queueing?

A query queues when the warehouse has no free capacity for it. To reduce queueing, add clusters, switch to serverless, spread workloads across warehouses, or cut the work each query does with better filters and tables. Check query history for queue time to confirm the cause.

## 56: How does the result cache decide that a cached result is still valid?

The cache keys on the exact query text and the underlying data state. If a source table changed since the result was stored, the cached result is no longer used and the query runs again. Non-deterministic functions and some session settings can prevent caching. Check the query profile to see whether a result came from the cache.

## 57: Why can a query be slow right after a warehouse starts?

After a restart, the warehouse has no warm cache for the data files, so the first run reads from cloud storage. Later runs are faster. A cold result cache also means no cached answers. Serverless reduces the restart penalty, but the first query of a session can still be slower than the same query later.

## 58: How do you control who can use a SQL warehouse?

Warehouse permissions include CAN USE, which lets users run queries, and CAN MANAGE, which lets users change size, scaling and settings. Grant CAN USE to groups rather than individuals. Grant CAN MANAGE only to the platform team. Table access is controlled separately in Unity Catalog.

## 59: How do you pass parameters to a query?

Write named markers such as `:start_date` in the SQL and pass values with the client. In the SQL editor you enter values for each marker before running. From the Node.js driver you pass a `namedParameters` object to `executeStatement`. Parameters keep values out of the SQL text and avoid injection.

## 60: How do you write a SQL script with control flow?

Wrap statements in `BEGIN` and `END`, declare variables and use `IF`, `WHILE` or `FOR` blocks. Use `DECLARE` for handlers and `SIGNAL` to raise an error. Keep scripts short and idempotent, because a failed script can leave earlier statements applied. Test each step separately first.

```sql
BEGIN
  DECLARE row_count INT;
  SET VAR row_count = (SELECT COUNT(*) FROM main.sales.orders WHERE order_date = current_date());
  IF row_count = 0 THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'No orders loaded today';
  END IF;
END;
```

## 61: What is the difference between a view and a materialized view?

A view stores only the query, so every read runs the query against the current data. A materialized view stores the computed result and refreshes it on demand or on a schedule. Use a view when freshness matters most, and a materialized view when the query is expensive and reads are frequent.

## 62: How do you create and refresh a materialized view?

Create it with `CREATE MATERIALIZED VIEW` and a `SELECT` over Delta tables. Refresh it with `REFRESH MATERIALIZED VIEW`, or schedule the refresh as part of a job or pipeline. Reads use the stored result between refreshes, so stale data is possible until the next refresh.

```sql
CREATE MATERIALIZED VIEW main.reporting.daily_revenue AS
SELECT order_date, SUM(amount) AS revenue
FROM main.sales.orders
GROUP BY order_date;

REFRESH MATERIALIZED VIEW main.reporting.daily_revenue;
```

## 63: How do you create and refresh a streaming table in SQL?

Create it with `CREATE STREAMING TABLE` and a `FROM STREAM` source or a supported ingest function. Run `REFRESH STREAMING TABLE` to process new data. Streaming tables keep state between refreshes, so they suit append-only ingestion. Use a pipeline when you need complex transformations or many dependent tables.

## 64: How do you use the query profile to find a bottleneck?

Open the query from query history and read the graph from the bottom up. Look for the node with the most time, the largest row count or any spill to disk. Check whether the scan read far more data than the query needed, which points to missing filters or poor file layout.

## 65: What does spill to disk mean in the query profile?

Spill means an operator ran out of memory and wrote intermediate data to disk. Spill makes a query slower because disk is far slower than memory. Common causes are a large join or aggregation on skewed keys. Fix it by filtering earlier, reducing the data before the join or using a larger warehouse size.

## 66: How do you read a query plan with EXPLAIN?

Run `EXPLAIN` before the statement, such as `EXPLAIN SELECT ...`, to see the logical and physical plan. Look for filters pushed down to the scan, join strategies and the number of scanned files. `EXPLAIN` shows the plan without running the query, so it is a cheap first check. Use `EXPLAIN EXTENDED` or `EXPLAIN FORMATTED` for more detail.

## 67: How do you connect a Node.js app to a SQL warehouse?

Install `@databricks/sql`, then create a client, connect with the workspace host, the warehouse HTTP path and a token, and open a session. Run statements on the session and close the session and the client when done. Read the host and path from environment variables, not from source code.

```js
const { DBSQLClient } = require("@databricks/sql");

const client = new DBSQLClient();
await client.connect({
  host: process.env.DATABRICKS_HOST,
  path: process.env.DATABRICKS_HTTP_PATH,
  token: process.env.DATABRICKS_TOKEN,
});

const session = await client.openSession();
const op = await session.executeStatement("SELECT current_user() AS me");
const rows = await op.fetchAll();
console.log(rows);

await op.close();
await session.close();
await client.close();
```

## 68: How do you run a parameterized query with the Node.js driver?

Put named markers in the SQL and pass a `namedParameters` object as the second argument to `executeStatement`. Keep value types in mind, because dates and typed values may need the driver's typed parameter helpers. Do not build the SQL string with template literals, because that reopens injection risk.

```js
const op = await session.executeStatement(
  "SELECT order_id, amount FROM main.sales.orders WHERE customer_id = :cid",
  { namedParameters: { cid: 42 } },
);
const rows = await op.fetchAll();
await op.close();
```

## 69: How do you read a large result with the Node.js driver?

Use `fetchChunk` instead of `fetchAll` so the driver returns rows in batches. Process each batch and discard it before fetching the next. Stop when the batch is empty. This keeps memory use flat for large exports and lets you stream results to a file or response.

```js
const op = await session.executeStatement("SELECT * FROM main.sales.orders");
let batch;
while ((batch = await op.fetchChunk({ maxRows: 10000 })) && batch.length > 0) {
  // write batch to a file or stream it to the client here
}
await op.close();
```

## 70: How do you call the Statement Execution API?

Send a POST to `/api/2.0/sql/statements/` with the warehouse ID and the SQL text. Set `wait_timeout` to wait up to a limit, such as `10s`. If the statement is still running, poll `GET /api/2.0/sql/statements/{statement_id}` until the state is `SUCCEEDED`, `FAILED` or `CANCELED`. Read results from the response.

```js
const res = await fetch(
  `${process.env.DATABRICKS_HOST}/api/2.0/sql/statements/`,
  {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.DATABRICKS_TOKEN}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      warehouse_id: process.env.DATABRICKS_WAREHOUSE_ID,
      statement: "SELECT 1 AS one",
      wait_timeout: "10s",
      on_wait_timeout: "CONTINUE",
    }),
  },
);
const body = await res.json();
console.log(body.status.state, body.result?.data_array);
```

## 71: How does the Statement Execution API return large results?

With `disposition` set to `INLINE`, results are returned in the response and are limited in size. For larger results, use `EXTERNAL_LINKS`, which returns presigned URLs to Arrow or JSON files in cloud storage. Those links expire, so download them soon after the statement succeeds. Chunks can also be fetched by index.

## 72: How do you authenticate a Node.js service with OAuth machine-to-machine?

Create a service principal, generate an OAuth secret for it and grant it access to the warehouse and the tables it needs. The service exchanges the client ID and secret for a short-lived access token at the workspace token endpoint. The driver supports this flow in recent versions, and the token refreshes automatically. This is the preferred approach for production services.

## 73: How does OAuth user-to-machine differ from machine-to-machine?

User-to-machine (U2M) uses a browser login as a person, so the app acts with that user's permissions. Machine-to-machine (M2M) uses a service principal's credentials with no user involved. Use U2M for command line tools and developer scripts run by people, and M2M for services and CI jobs.

## 74: How do you connect to a SQL warehouse with JDBC or ODBC?

Download the Databricks JDBC or ODBC driver, then build a connection URL with the server hostname, the HTTP path and the authentication settings. Java tools and BI products use JDBC, and Excel, Power BI desktop and other ODBC clients use ODBC. Use OAuth where the driver supports it and PATs otherwise.

## 75: How do config profiles work in the Databricks CLI?

Profiles are named sets of settings in `~/.databrickscfg`, such as host and auth type. You pick one with `--profile` or the `DATABRICKS_CONFIG_PROFILE` variable. Profiles keep dev and prod credentials apart and avoid putting tokens in shell history. `databricks auth login` can create a profile with OAuth.

## 76: How do the Databricks CLI and the Terraform provider differ?

The CLI runs commands imperatively, such as deploying a bundle or running a job, and is good for developer and CI workflows. Terraform keeps resources in a declared state file and reconciles drift over time. Many teams use bundles for application resources and Terraform for shared infrastructure such as workspaces, networks and metastores.

## 77: How do you structure a Declarative Automation Bundle project?

Keep `databricks.yml` at the root and add folders for resource definitions, source code and tests. Put shared resource files under `resources/` and include them from the root file. Define one target per environment with its own workspace and variables. Keep secrets out of the repository.

## 78: How do you deploy a bundle to dev and prod?

Run `databricks bundle validate -t dev` to check the configuration, then `databricks bundle deploy -t dev` to deploy it. Use `databricks bundle run` to start a job defined in the bundle. Repeat with `-t prod` for production, usually from CI after a review. Each target uses its own workspace and settings.

## 79: How do variables and targets work in databricks.yml?

Variables are declared under `variables` and set per target or through `--var`. Targets define a workspace host, a mode and overrides for resources. Use `${var.name}` references in resource definitions. This keeps one set of resource definitions while each target changes only the values that differ.

## 80: What does a development target mode change?

In development mode, the bundle prefixes resource names with the developer's username and pauses schedules, so developers do not collide with each other or trigger production runs. Production mode deploys names as written and keeps schedules active. Set the mode explicitly on each target.

## 81: How do you run bundles in CI/CD with GitHub Actions?

In the workflow, install the Databricks CLI, set the host and the service principal's OAuth credentials as repository secrets, then run `bundle validate`, `bundle deploy` and optionally `bundle run`. Restrict prod deploys to protected branches or environments that need approval. Use the same bundle files that developers use locally.

## 82: How do Git folders connect a workspace to a repository?

A Git folder links a workspace folder to a remote repository, and you authorize the Git provider once with a credential. Users commit, pull and switch branches from the UI. Admins can keep a shared Git folder for production code, where users pull changes but do not edit files directly.

## 83: How do you create a Databricks App and what does app.yaml do?

Create the app with the UI or the CLI, and provide a source folder that contains the code and an `app.yaml` file. The `app.yaml` file sets the start command, environment variables and resource references. Databricks builds and runs the app, and it gets a URL and a service principal identity.

## 84: How does a Databricks App connect to a SQL warehouse?

Add the SQL warehouse as an app resource so the app's service principal receives CAN USE on it. Read the warehouse path from the injected environment variable and authenticate with the app's identity. Grant the service principal only the table permissions it needs in Unity Catalog.

## 85: How do you create a Lakebase instance and connect with Node.js?

Create a Lakebase instance in the workspace from the UI or CLI, then get its connection details. Connect with any standard Postgres client, such as `pg`, using the host, database, user and an OAuth token in place of a static password. Store the connection settings in environment variables.

```js
const { Client } = require("pg");

const client = new Client({
  host: process.env.LAKEBASE_HOST,
  port: 5432,
  database: process.env.LAKEBASE_DB,
  user: process.env.LAKEBASE_USER,
  password: process.env.LAKEBASE_TOKEN,
  ssl: { rejectUnauthorized: true },
});

await client.connect();
const { rows } = await client.query("SELECT now() AS server_time");
console.log(rows[0]);
await client.end();
```

## 86: How do you log an MLflow run?

Start a run with `mlflow.start_run`, log parameters with `mlflow.log_param`, metrics with `mlflow.log_metric` and the model with a flavor function such as `mlflow.sklearn.log_model`. End the run when training finishes. Inside a Databricks notebook, runs go to the notebook's experiment automatically.

```python
import mlflow

with mlflow.start_run(run_name="baseline"):
    mlflow.log_param("max_depth", 5)
    mlflow.log_metric("rmse", 4.2)
```

## 87: How do you register a model in Unity Catalog with MLflow?

Set the registry URI to Unity Catalog with `mlflow.set_registry_uri("databricks-uc")`, then log the model with a three-level name in `registered_model_name`. Each log creates a new version. The model inherits Unity Catalog permissions and lineage.

## 88: What are model aliases and why use them over stages?

An alias is a named pointer, such as `champion`, to one model version. Code loads `models:/catalog.schema.model@champion` and the alias can move to a new version without a code change. Model stages such as Staging and Production are legacy and are not supported for models in Unity Catalog. Use aliases instead.

## 89: How do cluster policies control cost?

A policy can fix or cap values such as node type, worker count, auto-termination time and Spark versions. It can also require tags. Users then create compute only within the policy's limits. Pair policies with cost tags so each team's compute can be tracked.

## 90: What are serverless budget policies?

Budget policies attach a set of tags to serverless usage so the billing records carry the cost center or team name. Admins assign a policy to users, groups or service principals. Those tags then appear in the billing system tables, which makes chargeback reports possible without separate workspaces.

## 91: How do you query DBU usage from system tables?

Query `system.billing.usage`, which records usage quantity by SKU, workspace and time, along with tags. Join with `system.billing.list_prices` to estimate cost. Filter by `usage_date` and a tag key to see spend per team. These tables are the usual source for cost dashboards.

```sql
SELECT usage_date, sku_name, SUM(usage_quantity) AS dbus
FROM system.billing.usage
WHERE usage_date >= date_sub(current_date(), 30)
GROUP BY usage_date, sku_name
ORDER BY usage_date;
```

## 92: How do you tag compute and jobs for cost allocation?

Add custom tags to clusters, SQL warehouses, jobs and budget policies. Tags are copied into the billing usage records, so you can group spend by team, project or environment. Enforce required tags with cluster policies so that untagged compute cannot start.

## 93: How do you set a budget on Databricks spend?

Create a budget in the account console with a monthly amount and a filter on tags or workspaces. Configure alert emails at set thresholds. Budgets report against billing data and notify owners, but they do not stop usage by themselves, so pair them with policies and quotas where a hard limit matters.

## 94: How do you store secrets and read them?

Create a secret scope, put keys into it with the CLI or API and grant READ to the users or service principals that need them. At run time, read the value through the Secrets utility in notebooks or the Databricks SDK in code. Secrets are redacted in notebook output, but they must still be kept out of source control.

## 95: What is a service principal used for in automation?

A service principal gives CI pipelines, jobs and apps their own identity, with permissions limited to what they need. Its OAuth secret replaces a person's PAT. Grant it access to the workspace, warehouses and catalogs it uses, and rotate its secret on a schedule.

## 96: How does Private Link fit into a Databricks deployment?

Private Link provides private connectivity between your network and the Databricks control plane and data plane, so traffic does not cross the public internet. On AWS and Azure, you create endpoints in your VPC or VNet and register them with the workspace. Combine it with a firewall or IP access list to close public paths.

## 97: How do IP access lists restrict workspace access?

An IP access list allows or denies addresses for logins and API calls to the workspace. Entries use CIDR ranges, and you can allow a corporate network while denying others. Test the list carefully, since a wrong entry can lock out the admins who fix it.

## 98: How do you find the slowest queries in a workspace?

Query `system.query.history`, which records query text, user, warehouse, start time, execution duration and status. Group by normalized statement or user and order by duration. Combine the results with the warehouse ID to find which compute is slow and which queries drive the most time.

```sql
SELECT statement_id, executed_by, total_duration_ms, statement_text
FROM system.query.history
WHERE start_time >= current_timestamp() - INTERVAL 1 DAY
ORDER BY total_duration_ms DESC
LIMIT 20;
```

## 99: What is the difference between Databricks Connect and the Node.js SQL driver?

Databricks Connect runs Spark DataFrame code from a local program on Databricks compute, so it is for Python, Scala and Spark development. The Node.js SQL driver sends SQL text to a SQL warehouse and returns rows to a Node.js process. Use the driver for application queries and Databricks Connect for developer work on Spark code.

## 100: How do you cancel a running statement?

Call `cancel` on the operation object in the Node.js driver, or send a POST to `/api/2.0/sql/statements/{statement_id}/cancel` in the Statement Execution API. Cancellation is asynchronous, so check the state afterward. Cancel a query before retrying it, so two copies do not run at once.

# Advanced Questions (101-150)

## 101: How does Photon change query execution, and when does it not help?

Photon executes operators in native vectorized code over columnar batches, which cuts CPU time for scans, joins, aggregations and many expressions. It helps most on large scans and aggregations. It helps little when the query is dominated by waiting on storage, by a single-threaded UDF or by a plan the engine cannot push into Photon. Check the query profile to see how much of each operator ran in Photon.

## 102: How do table statistics affect the plans SQL warehouses produce?

The optimizer uses table and column statistics to choose join order, join strategy and how much data to read. Missing or stale statistics lead to poor choices, such as a broadcast of a large table. Keep statistics current on important tables, either with `ANALYZE TABLE ... COMPUTE STATISTICS` or with automatic maintenance where it is available, and recheck plans after large loads.

## 103: What is predictive optimization, and how does it affect warehouse queries?

Predictive optimization is a managed service that runs maintenance such as file compaction, clustering and statistics collection on Unity Catalog managed tables when it predicts benefit. Queries get fewer and larger files to read, and the cost of maintenance is billed separately. Teams should check which tables it covers and what it costs before relying on it for latency.

## 104: How would you diagnose a join that spills to disk?

Open the query profile and find the join node with the spill metric. Compare the sizes of the two inputs and the number of rows after the join. Common fixes are to filter or aggregate one input before the join, to remove skew on the join key, to pick a larger warehouse size for the memory, and to make sure the smaller side is small enough to broadcast when it should be.

## 105: How does the result cache decide that a cached result is still valid?

The cache stores the result under the exact query text and the state of each table it read. If any table version changed, the stored result no longer matches and the query executes again. Queries with non-deterministic functions or some session settings are not cached. Confirm by checking the query profile or query history for a cache hit.

## 106: How do you design warehouses for BI users and ETL jobs?

Separate interactive BI users from scheduled ETL and maintenance work, because long jobs can starve dashboards that need fast answers. Give each group its own warehouse with suitable size and auto-stop. Use serverless for bursty BI traffic. Track queue time and duration per warehouse to see whether the split is working.

## 107: How do you isolate workloads across warehouses?

Create one warehouse per workload class, grant CAN USE by group, and tag each warehouse for cost. Use query tags or the calling application name to trace queries to their source. Isolation limits noisy-neighbor effects and makes it easy to size, cap and bill each workload separately.

## 108: What trade-offs affect cold-start latency on serverless warehouses?

Serverless starts in seconds, but a cold start still means no warm data cache and no cached results. Keeping the warehouse running with a longer auto-stop value costs DBUs while idle. For latency-critical paths, weigh a longer auto-stop or a dedicated warm-up query against the cost. Measure the first-query latency under realistic traffic.

## 109: How do you reduce DBU spend without breaking latency targets?

Right-size the warehouse using measured latency, lower auto-stop for idle periods, move batch work off interactive warehouses and cut bytes scanned by fixing filters and table layout. Use caches for repeated reads and materialized views for expensive aggregates. Review `system.billing.usage` monthly, and set budgets so changes are visible.

## 110: How do you design a refresh strategy for materialized views?

Decide the freshness requirement first, then choose between on-demand refresh, a scheduled job and a pipeline that runs after upstream loads. Refresh after the source finishes loading, not on a fixed clock that might run early. Monitor refresh duration and cost, since a view that recomputes everything each time can cost more than the queries it replaces.

## 111: When does a materialized view refresh need a full recompute?

A refresh can update incrementally only when the defining query and its sources support it. Some aggregations, joins or non-deterministic expressions force a full recompute. Check the refresh output or the event log to see which mode ran. Rewriting the query into a supported form can cut the cost substantially.

## 112: How do you handle errors in SQL scripts?

Declare a `CONTINUE` or `EXIT` handler for the conditions you expect, then log the error and set a status variable. Use `SIGNAL` to raise custom errors with a SQLSTATE in the user-defined class. Keep each script step idempotent so a retry after a failure does not duplicate data. Test failure paths as well as the happy path.

```sql
BEGIN
  DECLARE EXIT HANDLER FOR SQLEXCEPTION
  BEGIN
    SELECT 'load failed' AS status;
    RESIGNAL;
  END;

  INSERT INTO main.sales.daily_load SELECT * FROM main.staging.orders_today;
END;
```

## 113: When is the Statement Execution API better than a JDBC connection for high throughput?

A JDBC or Node.js driver session keeps one connection and fetches results in a stream, which is efficient for a long-lived service with steady traffic. The Statement Execution API fits short, stateless calls from serverless functions or from systems that cannot keep sessions, and it handles large exports through presigned links. For many small concurrent requests, consider the cost of a session per request and the polling overhead.

## 114: How do you pool connections in a Node.js service?

Keep one `DBSQLClient` per process and open sessions from it, instead of creating a client per request. Limit the number of concurrent sessions with a small queue or semaphore, because each warehouse cluster has finite capacity. Close sessions in a `finally` block so failed requests do not leak them.

## 115: How do you prevent SQL injection in Node.js queries to Databricks?

Never concatenate user input into SQL text. Pass values through named parameter markers and the driver's `namedParameters`. Validate identifiers such as table and column names against an allowlist, and use `IDENTIFIER` for parameterized object names. Run the service with a service principal that has read-only access to the tables it needs.

## 116: How do you avoid long-lived PATs in CI and services?

Use OAuth service principal credentials, which issue short-lived tokens, for CI and services. Where your identity provider supports it, use workload identity federation so the CI runner exchanges its own short-lived OIDC token for a Databricks token, with no stored secret. Revoke any PATs that remain and set expiry on those you must keep.

## 117: How do you model multiple environments in one bundle?

Define one target per environment with its own workspace host, root path, variables and run-as identity. Use variables for names, schema prefixes and warehouse IDs that change per target. Deploy dev from developer branches and prod only from the main branch, each with its own service principal and permissions.

## 118: How do the development and production modes of a target differ?

Development mode prefixes resource names with the deploying user, pauses triggers and skips some production-only checks, so several developers can deploy without collisions. Production mode deploys exact names, keeps schedules and enforces stricter checks. Mode is a per-target setting, so pick it deliberately for each environment.

## 119: How does bundle state work, and what causes drift?

The CLI records the state of deployed resources, so later deploys update the existing objects instead of creating duplicates. Drift happens when someone edits a resource in the UI or through another tool. The next deploy overwrites those edits. Avoid manual edits in deployed environments and let the bundle be the single source of truth.

## 120: How do you manage Terraform state for Databricks resources?

Store Terraform state in a remote backend with locking, such as an object store with a lock table, and restrict who can read it, since it can hold sensitive values. Split state by environment and by team so a single apply cannot touch everything. Use a service principal with OAuth for the provider.

## 121: How do Databricks Apps authenticate to Databricks and to users?

An app runs as its own service principal, which has access only to the resources granted to the app. For user-specific data, the app can use the on-behalf-of user token that Databricks forwards with the request, so queries run with that user's permissions. Choose the identity per feature, and check which permissions each path gives.

## 122: How do you design a Databricks App that serves data from a SQL warehouse?

Put a thin server in the app that owns the warehouse connection, uses connection pooling and enforces row-level filters based on the user identity. Cache repeated responses where freshness allows. Keep the warehouse for heavy queries and avoid sending all traffic through one large warehouse. Add timeouts and clear error messages for queued or stopped warehouses.

## 123: How does Lakebase differ from a general-purpose Postgres instance?

Lakebase is managed Postgres integrated with Databricks. It separates compute from storage, can scale compute to zero, supports instant branching and point-in-time recovery, and connects to Unity Catalog for governance. A self-managed Postgres server gives you full control of extensions and configuration but needs you to run backups, failover and scaling. Check the current extension list in Lakebase before you migrate.

## 124: When would you use Lakebase instead of a Delta table for app data?

Use Lakebase for row-level reads and writes with low latency and transactional guarantees, such as user settings, shopping carts and application state. Use Delta tables for analytics, large scans and historical data. Many systems use both: the app writes to Lakebase and a pipeline copies changes to Delta for reporting.

## 125: How do you secure a Lakebase instance?

Connect with OAuth tokens or managed roles rather than shared static passwords. Grant each application a Postgres role with the least privileges it needs, and keep schema changes in a migration tool. Restrict network access with the workspace network controls and require TLS. Review audit logs and rotate any credentials that remain.

## 126: What is a network connectivity configuration (NCC)?

An NCC is a workspace-level object that defines how serverless compute connects to private resources and which network rules apply. It holds private endpoint rules and is attached to the workspace. Serverless compute uses it to reach storage or databases that sit behind private networking, without opening them to the internet.

## 127: How do you restrict outbound traffic from serverless compute?

Use serverless egress controls to define allowed destinations for serverless compute, and deny the rest. Plan rules for storage, package indexes and the APIs your code calls, then test each job after the change. Keep a record of the policy in code, so reviews can see what is allowed.

## 128: How do customer-managed keys relate to serverless and workspace data?

Customer-managed keys let you encrypt workspace-level data, such as notebooks, secrets and some service data, with keys in your own cloud key vault. Whether a given data type is covered depends on the feature and the cloud. Check the current documentation for each store, and plan key rotation and recovery before enabling it.

## 129: How do you rotate PATs and service principal secrets safely?

Create the new credential first, deploy it to the consumer, verify that calls succeed, then revoke the old one. Automate the cycle with CI or a secret manager and set a calendar reminder for manual ones. Track who created each secret, and disable any credential that has not been used in a long time.

## 130: Which system tables help audit access?

The audit-related tables in the `system` catalog, such as the access audit table, record activity by user and time, which supports auditing. Check the table names in your workspace's system schema before writing queries against them. The audit log delivered to your cloud account also records workspace and account events. Combine them to answer who read a sensitive table, from which workspace, and when, and keep an export for long-term retention.

## 131: How does cost attribution differ for serverless and classic SQL warehouses?

Classic warehouses bill DBUs for the cluster plus the cloud VM cost, which the cloud bill shows separately. Serverless bills DBUs that include the infrastructure, so the cost shows up only in Databricks billing. Tags and budget policies work for both, but the cloud cost of classic compute must be linked from the cloud account when you build a full view.

## 132: How do you control spend across many teams?

Give each team its own tags and budget policy, put compute in cluster policies with caps, and set budgets with alerts for each team's tag. Review usage per tag monthly and charge back by team. Use quotas or cluster limits for runaway workloads, and make the owners of each cost visible in the dashboards they read.

## 133: How would you diagnose a query that got three times slower as a table grew?

Compare the query profile from before and after the growth. Look for more files read, more bytes scanned, a plan change or a new spill. Check whether filters still prune data and whether statistics are current. Often the fix is a better filter, a layout change in the table or a materialized view for the repeated aggregate.

## 134: Why does an MLflow model signature matter at deployment?

A signature records the expected input and output schema of a model. It lets MLflow validate requests and catch type or column mismatches before scoring. An input example documents real inputs for testers and helps generate a valid request. Infer the signature from a sample of training data, then store it with the model version.

## 135: How do you structure CI/CD for an MLflow model with bundles?

Put the training job, evaluation job and registration step in a bundle, and deploy them to dev and prod like other resources. CI runs training and evaluation on a test set, registers the candidate as a new version and moves an alias such as `champion` only if the metrics pass a gate. Promotion is a config or alias change, not a code change.

## 136: How does MLflow autologging work, and when is it risky?

Autologging captures parameters, metrics and models from supported libraries without explicit calls. It is convenient for exploration. In production it can record too much, slow training and log sensitive values. Turn it on for each library where you need it and keep explicit logging for the runs you want to compare or promote.

## 137: How should you choose model versions for serving consumers?

Consumers should load a model by alias, such as `models:/catalog.schema.model@champion`, not by a fixed version number, so promotions do not need consumer changes. Pin the exact version in a deployment record for audit and rollback. Keep the previous version alias, such as `previous_champion`, to make rollback a one-line change.

## 138: When would you use the Statement Execution API for batch exports?

Use it when the export runs in a serverless function, a scheduled script or a system that cannot hold a driver session. Ask for `EXTERNAL_LINKS` to download large results in parallel from presigned URLs. For very large exports, a better design is to write the result to a Delta table or to cloud storage with a SQL statement and read the files directly.

## 139: How do you export large query results efficiently?

Write the result to storage inside Databricks, such as a Delta table or a volume-backed folder, and read the files from the consumer. This avoids moving rows through a single client connection. Choose columnar formats where consumers allow, and limit columns to those needed. Keep an eye on file sizes so the consumer reads in parallel.

## 140: How do session time zone settings affect results?

Timestamps and functions that depend on time zone use the session time zone. Set it explicitly with `SET TIME ZONE` or the warehouse setting, so results do not depend on the client's locale. Test daylight-saving boundaries and store timestamps in UTC where possible, converting only for display.

## 141: How does ANSI mode affect SQL behavior?

ANSI mode enables standard SQL semantics, such as strict casting that fails on invalid input, arithmetic overflow errors and stricter type rules. Older or lax queries may return NULL or wrap silently without it. Check the current default for your warehouse, and test queries after changing the mode, since a cast that used to return NULL can now fail.

## 142: How do you troubleshoot timeouts and stopped-warehouse errors in a Node.js app?

Check the warehouse state and whether it is starting, running or stopped, and read the error text from the driver. Set a statement timeout and a connection timeout, retry transient errors with backoff and treat a stopped warehouse as a start-and-wait case. Log the statement ID so the query can be found in query history.

## 143: What limits concurrency on a SQL warehouse?

Concurrency is limited by the cluster count and size, the queue, and any query limits you set. Serverless scales the capacity itself, but there are still service limits on concurrent statements. Measure the point where queue time rises sharply for a representative query mix, then size or scale the warehouse to stay below it.

## 144: How do you load test a SQL warehouse safely?

Use a copy of production-like data and a dedicated test warehouse, not the production one. Replay a realistic query mix with the same parameters, ramp the load gradually and record latency, queue time and cost. Stop the test if queue time or cost climb, and clean up the warehouse and any test tables afterward.

## 145: How do you deploy and roll back a Databricks App through bundles?

Declare the app as a bundle resource, deploy it to a target, and let CI run the deploy after tests pass. Keep the previous source version in Git so you can redeploy it. Rolling back means deploying the previous commit with the same bundle, not editing the running app in the UI. Confirm the app status after each deploy.

## 146: How do you monitor a Databricks App and its warehouse usage?

Log requests and errors from the app itself to a central logging service, and check the app's status and logs in the Databricks UI. Track warehouse queue time and query duration from system tables for the app's service principal. Set alerts for error rates and latency, and budget tags on the app's compute.

## 147: How do you design a rollback plan for a bundle deployment?

Keep each deployment reproducible from a Git commit, and make schema and data changes backward compatible or applied in a separate step. For jobs, redeploy the previous version and pause schedules that write data. Record the deployed version and keep a runbook that lists how to undo each change, including the data side.

## 148: Scenario: a dashboard query times out during month-end close. How do you triage it?

Start with query history for the failing runs, then check queue time, duration and the warehouse size and cluster count at that time. Open the query profile to see whether the time is spent in queueing, scanning, a join spill or a single slow stage. Fix the cause: scale the warehouse, split the workload, add a filter or precompute the aggregate. Set an alert for the next close.

## 149: Scenario: an API needs sub-second reads for user data. Which serving path do you choose?

A SQL warehouse is built for analytical queries, and its latency is usually too high for every API request. Put the user data in Lakebase, a managed Postgres, for point lookups and writes. Keep analytical data in Delta and copy any summaries the API needs into Lakebase. Measure p95 latency before and after to confirm the choice.

## 150: Scenario: finance asks why compute cost doubled last month. How do you investigate?

Query `system.billing.usage` by SKU, workspace and tag, and compare the two months day by day to find the jump. Check whether it came from a new warehouse, a longer auto-stop, a new scheduled job or a change in serverless usage. Then look at query history for the changed workload and decide whether to cap, move or optimize it. Report the findings with the tag breakdown and the fix.
